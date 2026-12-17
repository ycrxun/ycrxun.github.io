---
title: "把 localhost 带走：用 Traefik 搭建可移动的 Gitea Pages 环境"
date: 2026-12-18T00:00:00+08:00
description: "从零搭一套放在移动硬盘里的 Docker 基础环境：无需端口，使用动态本机域名访问 Gitea 与 Pages。"
slug: portable-gitea-pages-with-traefik
draft: false
categories:
  - Programming
tags:
  - Docker
  - Traefik
  - Gitea
  - localhost
  - Pages
---

把开发环境放进移动硬盘后，目标不只是保存代码和数据库。换一台装有 Docker 的电脑，运行一次启动脚本，浏览器里的以下地址应该立刻恢复：

```text
http://gitea.localhost/
http://alice.gitea.localhost/demo/
http://alice.gitea.localhost/docs/
```

本文从空目录开始，搭建一套不依赖端口记忆、不需要为每个项目修改反向代理的本机环境。

## 最终结构

环境由五个部分组成：

```text
浏览器
  │
  ▼
Traefik :80
  ├── gitea.localhost ───────────► gitea:3000
  ├── traefik.localhost ─────────► Traefik 管理面板
  └── *.gitea.localhost ─────────► pages-gateway:8081
                                        │
                                        ▼
                                   pages:8000
                                   读取 /<owner>/<repo>/
```

Traefik 负责识别域名，网关负责把域名转换为 Pages 路径，Gitea 和 Pages 之间继续使用 Compose 内部服务名通信。

现代浏览器会把 `*.localhost` 解析到本机回环地址，因此不需要修改 hosts 或 DNS。

## 准备目录

在移动硬盘上创建一个目录：

```text
gitea-portable/
├── compose.yaml
├── .env
├── pages.env
├── pages-gateway.mjs
├── start.sh
├── stop.sh
├── backup.sh
├── gitea-config/
├── runner/
└── state/
```

准备工作只有两项：

1. 安装并启动 Docker Desktop，确认 `docker compose version` 可用。
2. 确认本机 80 端口未被其他程序占用。

所有 Web 服务都只绑定 `127.0.0.1`，不会暴露到局域网。

## 第一步：定义域名

在 `.env` 中写入公开域名和 Traefik 端口：

```dotenv
GITEA_HOSTNAME=gitea.localhost
GITEA_ROOT_URL=http://gitea.localhost/
TRAEFIK_HTTP_PORT=80
TRAEFIK_DASHBOARD_PORT=8088
```

容器之间不使用这些公网地址。Gitea 调用 Pages、Runner 调用 Gitea 时，继续使用 Compose 服务名：

```text
http://gitea:3000
http://pages:8000
http://pages-gateway:8081
```

这样移动硬盘中的服务换了宿主机，内部连接仍保持不变。

## 第二步：把 Traefik 放进同一份 Compose

Traefik 与 Gitea、Pages 放在同一个 `compose.yaml` 中。这里使用文件提供器，并把动态路由直接嵌入 Compose：

```yaml
services:
  traefik:
    image: traefik:v3.5
    restart: unless-stopped
    command:
      - --entrypoints.web.address=:80
      - --api.dashboard=true
      - --api.insecure=true
      - --providers.file.filename=/etc/traefik/dynamic.yml
    ports:
      - "127.0.0.1:${TRAEFIK_HTTP_PORT:-80}:80"
      - "127.0.0.1:${TRAEFIK_DASHBOARD_PORT:-8088}:8080"
    configs:
      - source: traefik-dynamic
        target: /etc/traefik/dynamic.yml

configs:
  traefik-dynamic:
    content: |
      http:
        routers:
          gitea:
            entryPoints: [web]
            rule: Host(`gitea.localhost`)
            service: gitea

          owner-pages:
            entryPoints: [web]
            rule: HostRegexp(`^[a-z0-9-]+\.gitea\.localhost$`)
            service: pages-gateway

          dashboard:
            entryPoints: [web]
            rule: Host(`traefik.localhost`)
            priority: 100
            service: api@internal

        services:
          gitea:
            loadBalancer:
              servers:
                - url: http://gitea:3000

          pages-gateway:
            loadBalancer:
              servers:
                - url: http://pages-gateway:8081
```

这份配置不需要额外的 `traefik-dynamic.yml`。Compose 会在创建 Traefik 容器时从 `configs.content` 生成目标文件，移动到另一台电脑也不会遗漏路由文件。

不要同时添加 Docker 标签路由。既然所有服务都在同一份 Compose 里，单一文件提供器更容易排查，也不需要让 Traefik 访问 Docker Socket。

## 第三步：启动 Gitea 和 Pages

核心服务保持三个明确边界：

- `gitea` 保存仓库、用户、Actions 数据和 Gitea 状态。
- `pages` 读取仓库的 `gh-pages` 分支。
- `pages-gateway` 根据请求域名拼接 Pages 路径。

Compose 中的关键关系如下：

```yaml
services:
  gitea:
    image: gitea/gitea:1.24.6-rootless
    volumes:
      - gitea-runtime:/var/lib/gitea
      - ./gitea-config:/etc/gitea:ro
    environment:
      GITEA__server__DOMAIN: ${GITEA_HOSTNAME}
      GITEA__server__ROOT_URL: ${GITEA_ROOT_URL}
      GITEA__server__HTTP_PORT: "3000"

  pages:
    image: ghcr.io/deadnews/gitea-pages:1.1.0
    depends_on:
      gitea:
        condition: service_healthy
    env_file:
      - ./pages.env
    environment:
      GITEA_PAGES_SERVER: http://gitea:3000
      GITEA_PAGES_BRANCH: gh-pages
      GITEA_PAGES_ADDR: ":8000"

  pages-gateway:
    image: node:22-bookworm-slim
    command: ["node", "/app/pages-gateway.mjs"]
    depends_on:
      pages:
        condition: service_healthy
    volumes:
      - ./pages-gateway.mjs:/app/pages-gateway.mjs:ro
```

`pages.env` 保存 Pages 读取 Gitea 所需的 Token，不要把真实 Token 写进博客、Compose 或仓库。

## 第四步：实现动态 Pages 路径

Gitea Pages 把仓库内容放在如下路径中：

```text
/<owner>/<repo>/
```

我们希望浏览器使用：

```text
http://<owner>.gitea.localhost/<repo>/
```

Traefik 可以匹配 `*.gitea.localhost`，但核心路径重写中间件不能直接使用域名捕获值。因此，在 Compose 中加入一个小型 Node 网关：

```js
const forwardedHost = request.headers["x-forwarded-host"]
const host = String(forwardedHost ?? request.headers.host ?? "")
  .split(",")[0]
  .split(":")[0]
  .toLowerCase()

const owner = host.slice(0, -domainSuffix.length)
const upstreamPath = `/${owner}${requestUrl.pathname}${requestUrl.search}`
```

例如：

```text
浏览器请求
http://alice.gitea.localhost/demo/

网关转发
http://pages:8000/alice/demo/
```

网关还需要处理两件事：

- 将上游 `Location` 中的 `/alice/...` 前缀还原为浏览器能访问的路径。
- 为 owner 根地址配置默认仓库，例如让 `http://alice.gitea.localhost/` 跳转到 demo。

默认仓库通过环境变量配置：

```text
PAGES_DEFAULT_REPOS=alice:demo
```

新增其他 owner 或仓库时，不需要修改 Traefik；只有需要根地址默认入口时，才增加一项默认仓库配置。

## 第五步：启动并验证

启动整个环境：

```bash
docker compose up -d
docker compose ps
```

依次检查以下地址：

```bash
curl -I http://gitea.localhost/
curl -I http://alice.gitea.localhost/demo/
curl -I http://traefik.localhost/
```

预期结果：

- Gitea 返回 `200`
- demo 项目返回 `200`
- Traefik 面板返回跳转
- `docker compose ps` 中 Gitea、Pages、网关和 Traefik 均处于运行状态

如果修改了内嵌的 Traefik 路由，使用下面的命令重建配置：

```bash
docker compose up -d --force-recreate traefik
```

## 第六步：新增一个 Pages 项目

新项目不需要新增反向代理：

1. 在 Gitea 中创建仓库。
2. 构建静态文件并发布到 `gh-pages` 分支。
3. 检查 Pages 路径 `/<owner>/<repo>/` 是否可读。
4. 访问 `http://<owner>.gitea.localhost/<repo>/`。
5. 把同一地址写入仓库的 Website。

部署工作流可以自动完成最后一步：

```yaml
env:
  PAGES_URL: http://alice.gitea.localhost/demo/
```

部署成功后通过 Gitea API 更新仓库：

```json
{
  "website": "http://alice.gitea.localhost/demo/"
}
```

页面内部的 Vite 资源路径应使用相对路径：

```ts
export default defineConfig({
  base: "./",
})
```

这样项目放在域名根路径下也能加载 JS、CSS 和字体。

## 第七步：让移动硬盘具备恢复能力

Compose 可以随硬盘移动，但容器内的数据还需要显式快照。

创建两个稳定命名的外部卷：

```yaml
volumes:
  gitea-runtime:
    external: true
    name: gitea-portable-gitea-runtime
  runner-runtime:
    external: true
    name: gitea-portable-runner-runtime
```

`stop.sh` 在停止写入后保存卷内容：

```bash
docker compose stop pages runner gitea traefik
```

然后将 Gitea 数据卷和 Runner 数据卷打包到 `state/`，并记录快照标识。

`start.sh` 启动时执行相反过程：

1. 检查 Docker 是否可用。
2. 比较当前卷与快照标识。
3. 需要时恢复 Gitea 和 Runner 数据卷。
4. 运行 `docker compose up -d`。

备份脚本需要包含恢复环境所需的所有文件：

- `compose.yaml`
- `.env`
- Pages Token 文件
- Pages 网关脚本
- 启动、停止和恢复脚本
- Gitea 与 Runner 配置
- 数据卷快照

判断一个文件是否属于环境，不看它的扩展名，而看缺少它以后能否完成自动恢复。

## localhost 要不要加 HTTPS

本地开发可以先使用 HTTP。浏览器会把 `*.localhost` 当作安全上下文，常见的开发能力可以直接使用。

真正的 HTTPS 仍然需要证书：

- 公共 CA 不会给 `.localhost` 签发证书。
- 自签名证书会触发警告。
- mkcert 等本地 CA 可以生成受信任证书，但每台新机器都要信任一次根证书。

如果环境需要跨机器直接启动，HTTP 的依赖最少。若后续确实需要 HTTPS，再增加 Traefik 443 入口，并把本地 CA 证书设为移动环境的一部分。

## 常见问题

### 页面返回 404

先确认仓库存在 `gh-pages` 分支，再检查路径是否采用了 `/<owner>/<repo>/` 结构。

### 所有域名一起返回 404

通常表示 Traefik 没有成功加载动态配置。查看日志：

```bash
docker logs gitea-portable-traefik-1
```

重点检查 Compose 内嵌 YAML 的正则转义。

### 域名匹配，但返回 502

检查 `pages-gateway` 是否健康，以及它能否访问 `http://pages:8000`。

### 新增项目后仍然 404

Traefik 不需要改。问题通常在 Pages 尚未生成对应分支，或部署目录缺少 `index.html`。

## 总结

这套环境的关键不是把许多容器塞进一个 Compose，而是让环境拥有稳定、可推导的规则：

- 域名描述 owner 和仓库。
- 网关把域名转换成 Pages 路径。
- Traefik 配置保存在 Compose 内部。
- 数据卷由脚本快照和恢复。

当这些关系都随移动硬盘保存后，换一台装有 Docker 的电脑、复制目录并执行启动脚本，就能重新得到同一套本机环境。
