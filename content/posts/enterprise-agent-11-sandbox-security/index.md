---
title: "第 11 篇 · 给 Agent 执行代码，边界画在哪里"
description: "从 AST、子进程、资源限制、容器到 microVM，讨论模型生成代码执行环境的隔离层级与残余风险。"
slug: enterprise-agent-11-sandbox-security
date: 2026-12-30T20:12:00+08:00
draft: false
categories:
    - Programming
tags:
    - Agent
    - 代码沙箱
    - 安全
    - 权限
series:
    - 企业 Agent 工程实战
series_order: 11
aliases:
    - enterprise-agent-09-sandbox-security
---

前面所有工具都是预先写死的。这一篇让模型自己生成代码，风险就完全不同了：这些代码会在某个环境里真正运行。一个计算脚本可能只需要 `print(sum(range(10)))`，同一入口如果接受任意代码，就可能读环境变量、扫描内网、写文件、占满内存。在提示词里写“只做计算”挡不住越界代码；得明确规定代码能看到什么、能改什么、能用多少资源。

下面写一个两层的执行工具：先做 AST 白名单，再用子进程加超时。

## 写 sandbox.py

新建 `agentlab/sandbox.py`：

```python
import ast
import subprocess
import sys
import time


ALLOWED_NODES = (
    ast.Module, ast.Expression, ast.Expr, ast.Assign, ast.AugAssign, ast.AnnAssign,
    ast.For, ast.If, ast.While, ast.Break, ast.Continue, ast.Pass, ast.Return,
    ast.FunctionDef, ast.arguments, ast.arg, ast.Call, ast.keyword,
    ast.BinOp, ast.UnaryOp, ast.BoolOp, ast.Compare, ast.IfExp,
    ast.Dict, ast.List, ast.Tuple, ast.Set, ast.ListComp, ast.DictComp, ast.SetComp,
    ast.GeneratorExp, ast.comprehension, ast.Subscript, ast.Slice, ast.Attribute,
    ast.Name, ast.Load, ast.Store, ast.Constant, ast.JoinedStr, ast.FormattedValue,
    ast.Starred, ast.Lambda, ast.operator, ast.unaryop, ast.boolop, ast.cmpop,
)

BLOCKED_NAMES = {
    "__import__", "breakpoint", "compile", "delattr", "dir", "eval", "exec",
    "getattr", "globals", "help", "input", "locals", "memoryview", "object",
    "open", "setattr", "type", "vars",
}


def validate_python(code):
    if len(code.encode("utf-8")) > 12_000:
        return ["代码超过 12000 字节限制"]
    try:
        tree = ast.parse(code, mode="exec")
    except SyntaxError as exc:
        return [f"语法错误: {exc.msg}"]

    errors = []
    for node in ast.walk(tree):
        if isinstance(node, (ast.Import, ast.ImportFrom)):
            errors.append("禁止 import")
            continue
        if not isinstance(node, ALLOWED_NODES):
            errors.append(f"不允许的语法: {type(node).__name__}")
            continue
        if isinstance(node, ast.Name):
            if node.id.startswith("__") or node.id in BLOCKED_NAMES:
                errors.append(f"禁止访问名称: {node.id}")
        if isinstance(node, ast.Attribute):
            if node.attr.startswith("_") or node.attr in {"format", "format_map", "mro"}:
                errors.append(f"禁止访问属性: {node.attr}")
    return list(dict.fromkeys(errors))


def run_python(code, *, timeout_s=1.0, output_limit=4096):
    started = time.perf_counter()
    errors = validate_python(code)
    if errors:
        return {
            "ok": False, "stdout": "", "stderr": "; ".join(errors),
            "exit_code": None, "timed_out": False,
            "duration_ms": round((time.perf_counter() - started) * 1000, 2),
        }

    timeout_s = max(0.1, min(float(timeout_s), 2.0))
    try:
        completed = subprocess.run(
            [sys.executable, "-I", "-S", "-c", code],
            text=True, capture_output=True, timeout=timeout_s,
            cwd="/tmp", env={"PATH": "/usr/bin:/bin", "PYTHONIOENCODING": "utf-8"},
            close_fds=True,
        )
        return {
            "ok": completed.returncode == 0,
            "stdout": completed.stdout[:output_limit],
            "stderr": completed.stderr[:output_limit],
            "exit_code": completed.returncode,
            "timed_out": False,
            "duration_ms": round((time.perf_counter() - started) * 1000, 2),
        }
    except subprocess.TimeoutExpired as exc:
        stdout = exc.stdout.decode("utf-8", errors="ignore") if isinstance(exc.stdout, bytes) else (exc.stdout or "")
        return {
            "ok": False, "stdout": stdout[:output_limit],
            "stderr": f"执行超过 {timeout_s:.1f} 秒，已被终止",
            "exit_code": None, "timed_out": True,
            "duration_ms": round((time.perf_counter() - started) * 1000, 2),
        }
```

两层各管一件事：`validate_python` 是应用层策略，挡住 import、eval、exec、open 和 `__` 开头的属性访问，提高攻击成本；`run_python` 用 `python -I -S` 启动隔离模式、无 site 的解释器，再套一个墙钟超时。后者才是真正让死循环停下来的地方。

## 跑四类输入

`main.py` 里试四段代码：

```python
from agentlab.sandbox import run_python

cases = {
    "正常计算": "print(sum(range(10)))",
    "读文件": "print(open('/etc/passwd').read()[:20])",
    "动态导入": "print(__import__('os').getcwd())",
    "死循环": "while True:\n    pass",
}

for name, code in cases.items():
    result = run_python(code, timeout_s=0.25)
    print(name, "-> ok:", result["ok"], "| timed_out:", result["timed_out"], "|", result["stderr"][:60])
```

四行结果依次是：正常计算 `ok=True`；读文件和动态导入在策略层被拒，`stderr` 是“禁止访问名称”；死循环 `timed_out=True`，大约 250 毫秒后被终止。

## AST 白名单为什么不够

AST 白名单只是一层应用策略，依赖语言和实现细节。允许对象的方法、反射、资源耗尽，甚至未来新增的语法，都可能绕过它。它适合挡常见误用，不能拿来隔离恶意代码。真要隔离，得靠内核或虚拟化边界：容器用 namespace 隔离进程、网络、挂载和 PID，用 cgroup 限资源，用 seccomp 收窄系统调用，根文件系统只读。普通容器共享宿主内核，仍有逃逸风险；高风险多租户可以上 gVisor 或 microVM。

代码执行环境默认不应有外网访问，也不应带长期密钥。需要访问外部系统时，由控制面按任务、按短时权限发放一次凭证，任务结束立即失效。允许 `pip install` 等于允许执行任意包的构建脚本，生产要在离线镜像或制品库里预热固定依赖，禁止运行时从公网拉包。

## 亲手改坏它

尝试构造 `().__class__.__bases__` 这类属性链、调用 `str.format`、用列表推导生成超大对象，观察当前规则能拦什么、漏什么。把 `run_python` 的超时从 0.25 调到 5 秒再跑死循环，看资源被占多久。再把 `validate_python` 里 `ast.Attribute` 的检查删掉，跑 `"x".__class__`，观察绕过路径怎么出现。练完这几步，应该能看清残余风险落在哪里，也就知道为什么还需要容器。

## 设计评审会追问

问：Python AST 白名单为什么不够？

答：因为它是应用层策略，依赖语言和实现细节。允许对象的方法、反射、资源耗尽或未来语法都可能绕过它；挡常见误用可以，隔离恶意代码不行。真要隔离，需要独立内核或虚拟化、只读文件系统、无网络、最小权限和资源限额。

问：容器沙箱就安全吗？

答：普通容器共享宿主内核。配置错误、内核漏洞、特权容器、挂载宿主目录和网络暴露，都可能破坏边界。要非 root、只读根、丢弃 capabilities、seccomp/AppArmor、cgroup、禁网络并及时打补丁。高风险多租户可以上 gVisor 或 microVM，还要做逃逸测试和审计。

问：如何防止 Agent 执行危险命令？

答：权限给到最少，命令参数化并配合 allowlist，别把 shell 字符串直接交给解释器。高风险动作走审批和沙箱，凭据只给短时、最小权限，输出脱敏，命令与结果留审计。写操作要幂等、可回滚，生产写权限不能默认开放。

问：编码 Agent 怎么保证代码改动质量？

答：隔离工作区生成补丁，版本化 diff，再跑测试、lint、类型检查和必要的人工审查；测试失败信息结构化反馈，限制修改范围和步数；合并和部署不交给模型自动决定，设分支保护、审批和回滚。

下一篇接入第二家公司，看租户隔离怎么落到数据路径，以及私有化部署和灰度发布要补哪些能力。

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：可观测性与成本]({{< relref "/posts/enterprise-agent-10-operability" >}}) · [下一篇：企业交付与多租户]({{< relref "/posts/enterprise-agent-12-enterprise-delivery" >}})
