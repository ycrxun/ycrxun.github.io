---
title: "第 7 篇 · 知识库检索：从文档到证据进上下文"
description: "从解析、结构切分、BM25、向量替身和 RRF 融合，搭出一条可解释、可评测的企业检索链路。"
slug: enterprise-agent-07-rag
date: 2026-12-30T20:20:00+08:00
draft: false
categories:
    - Programming
tags:
    - RAG
    - 检索
    - BM25
    - 混合检索
series:
    - 企业 Agent 工程实战
series_order: 7
aliases:
    - enterprise-agent-05-rag
---

上一篇说上下文里最值钱的往往是企业自己的文档。这一篇就把这些文档变成能进上下文的证据。很多 RAG 演示停在“把文档切块、算 embedding、取 top 5”。真到了企业环境，切分、关键词召回和向量召回各有各的坑。先写一条能跑通的检索链路，再拆每一步的取舍。

## 写 ingest.py：文档和切块

新建 `agentlab/ingest.py`。这里只保留结构化文档和按句切块，不碰 PDF、HTML 这类复杂解析。

```python
import re
from dataclasses import dataclass, field

from .models import estimate_tokens


@dataclass
class Document:
    doc_id: str
    tenant_id: str
    title: str
    text: str
    heading: str = ""
    acl_groups: tuple = ("all-staff",)
    effective_at: str = "1970-01-01"
    stale_after: str | None = None
    trusted: bool = True


@dataclass
class Chunk:
    chunk_id: str
    doc_id: str
    tenant_id: str
    title: str
    heading: str
    text: str
    doc: Document = field(repr=False)

    @property
    def searchable_text(self):
        return f"{self.title}\n{self.heading}\n{self.text}"


def split_text(text, *, max_tokens=120, overlap_tokens=24):
    units = [part.strip() for part in re.split(r"(?<=[。！？!?；;])|\n", text) if part.strip()]
    chunks, current, current_tokens = [], [], 0
    for unit in units:
        unit_tokens = estimate_tokens(unit)
        if current and current_tokens + unit_tokens > max_tokens:
            chunks.append(" ".join(current))
            kept, kept_tokens = [], 0
            for prev in reversed(current):
                if kept_tokens + estimate_tokens(prev) > overlap_tokens:
                    break
                kept.insert(0, prev)
                kept_tokens += estimate_tokens(prev)
            current, current_tokens = kept, kept_tokens
        current.append(unit)
        current_tokens += unit_tokens
    if current:
        chunks.append(" ".join(current))
    return chunks or [""]


def chunk_document(document, *, max_tokens=120, overlap_tokens=24):
    chunks = []
    for index, piece in enumerate(split_text(document.text, max_tokens=max_tokens, overlap_tokens=overlap_tokens)):
        if not piece.strip():
            continue
        chunks.append(Chunk(
            chunk_id=f"{document.doc_id}#{index:03d}",
            doc_id=document.doc_id,
            tenant_id=document.tenant_id,
            title=document.title,
            heading=document.heading,
            text=piece,
            doc=document,
        ))
    return chunks
```

切块大小没有通用最优值。太大，一个向量混进多个主题，引用也难指到具体规则；太小，“超标需部门负责人书面审批”可能与“上海 650 元”分在不同片段，模型只取到一半。这里默认 120 token、重叠 24 token，后面的实验可以自己改。

## 写 retrieval.py：两路召回加融合

新建 `agentlab/retrieval.py`。关键词路用 BM25，语义路用确定性的哈希向量替身，最后用 RRF 把排名融合。

```python
import hashlib
import math
import re
from collections import Counter

from .ingest import chunk_document


_TERM_RE = re.compile(r"[\u3400-\u9fff]+|[A-Za-z0-9_]+")


def tokenize(text):
    tokens = []
    for term in _TERM_RE.findall(text.lower()):
        if re.fullmatch(r"[\u3400-\u9fff]+", term):
            if len(term) == 1:
                tokens.append(term)
            else:
                tokens.extend(term[index:index + 2] for index in range(len(term) - 1))
                if len(term) <= 4:
                    tokens.append(term)
        else:
            tokens.append(term)
    return tokens


class BM25Index:
    def __init__(self, k1=1.5, b=0.75):
        self.k1, self.b = k1, b
        self._docs, self._lengths, self._df = {}, {}, Counter()
        self._avg = 1.0

    def build(self, chunks):
        self._docs.clear(); self._lengths.clear(); self._df.clear()
        for chunk in chunks:
            counts = Counter(tokenize(chunk.searchable_text))
            self._docs[chunk.chunk_id] = counts
            self._lengths[chunk.chunk_id] = sum(counts.values())
            self._df.update(counts.keys())
        if self._lengths:
            self._avg = sum(self._lengths.values()) / len(self._lengths)

    def scores(self, query, allowed_ids=None):
        total = len(self._docs)
        out = {}
        for chunk_id, freq in self._docs.items():
            if allowed_ids is not None and chunk_id not in allowed_ids:
                continue
            length = self._lengths[chunk_id] or 1
            score = 0.0
            for term in tokenize(query):
                f = freq.get(term, 0)
                if not f:
                    continue
                df = self._df.get(term, 0)
                idf = math.log(1 + (total - df + 0.5) / (df + 0.5))
                score += idf * f * (self.k1 + 1) / (f + self.k1 * (1 - self.b + self.b * length / self._avg))
            if score > 0:
                out[chunk_id] = score
        return out


class HashingEmbedder:
    """确定性的本地向量替身，不是语义模型。"""

    def __init__(self, dimensions=512):
        self.dimensions = dimensions

    def embed(self, text):
        vector = [0.0] * self.dimensions
        for token in tokenize(text):
            digest = hashlib.blake2b(token.encode("utf-8"), digest_size=8).digest()
            number = int.from_bytes(digest, "big")
            bucket = number % self.dimensions
            sign = 1.0 if (number >> 8) & 1 else -1.0
            vector[bucket] += sign
        norm = math.sqrt(sum(value * value for value in vector))
        if norm:
            vector = [value / norm for value in vector]
        return vector

    @staticmethod
    def cosine(left, right):
        return sum(a * b for a, b in zip(left, right))


class KnowledgeBase:
    def __init__(self, documents, embedder=None):
        self.documents = {doc.doc_id: doc for doc in documents}
        self.embedder = embedder or HashingEmbedder()
        self._bm25 = BM25Index()
        self._rebuild()

    def _rebuild(self):
        self.chunks = []
        for doc in self.documents.values():
            self.chunks.extend(chunk_document(doc))
        self._bm25.build(self.chunks)
        self._vectors = {c.chunk_id: self.embedder.embed(c.searchable_text) for c in self.chunks}

    def search(self, query, *, tenant_id="acme", top_k=3):
        allowed = [c for c in self.chunks if c.tenant_id == tenant_id]
        allowed_ids = {c.chunk_id for c in allowed}
        lexical = self._bm25.scores(query, allowed_ids)
        qvec = self.embedder.embed(query)
        vectors = {c.chunk_id: self.embedder.cosine(qvec, self._vectors[c.chunk_id]) for c in allowed}

        lex_rank = sorted(lexical.items(), key=lambda item: (-item[1], item[0]))
        qterms = set(tokenize(query))
        chunk_terms = {c.chunk_id: set(tokenize(c.searchable_text)) for c in allowed}
        vec_rank = sorted(
            ((cid, score) for cid, score in vectors.items() if score >= 0.08 and qterms.intersection(chunk_terms[cid])),
            key=lambda item: (-item[1], item[0]),
        )

        rrf = {}
        for rank, (cid, _) in enumerate(lex_rank[:30], start=1):
            rrf[cid] = rrf.get(cid, 0) + 1 / (60 + rank)
        for rank, (cid, _) in enumerate(vec_rank[:30], start=1):
            rrf[cid] = rrf.get(cid, 0) + 1 / (60 + rank)

        by_id = {c.chunk_id: c for c in allowed}
        scored = []
        for cid, fused in rrf.items():
            chunk = by_id[cid]
            coverage = len(qterms.intersection(chunk_terms[cid])) / max(1, len(qterms))
            if coverage < 0.14:
                continue
            scored.append((fused + 0.04 * coverage, chunk, lexical.get(cid, 0.0), vectors.get(cid, 0.0), fused, coverage))
        scored.sort(key=lambda item: (-item[0], item[1].chunk_id))
        return [
            {
                "chunk_id": chunk.chunk_id, "doc_id": chunk.doc_id, "title": chunk.title,
                "text": chunk.text, "score": round(score, 6),
                "lexical": round(lex, 4), "vector": round(vec, 4),
                "rrf": round(fused, 6), "coverage": round(cov, 4),
            }
            for score, chunk, lex, vec, fused, cov in scored[:top_k]
        ]
```

`HashingEmbedder` 不懂同义词，摆在这里只为演示余弦相似度和融合流程。哈希碰撞可能让无关片段带上小正相似度，所以向量候选只接受与查询至少共享一个 token 的片段。接真实 embedding 时就该去掉这个限制，真实模型的跨词语义本来正是它的价值。

## 跑一次检索

`main.py` 里放三份小文档，查两个问题：

```python
from agentlab.ingest import Document
from agentlab.retrieval import KnowledgeBase

docs = [
    Document(doc_id="travel-2026", tenant_id="acme", title="差旅报销标准（2026）",
             heading="住宿与餐补", text="上海属于一线城市，住宿标准 650 元一晚，餐补 120 元一天。"),
    Document(doc_id="travel-2025", tenant_id="acme", title="差旅报销标准（2025）",
             heading="住宿与餐补", text="上海住宿标准 700 元一晚，餐补 100 元一天。"),
    Document(doc_id="vpn-2026", tenant_id="acme", title="VPN 故障排查（2026）",
             heading="TUN-17", text="TUN-17 表示网关分支不可达，请先检查客户端版本并重启。"),
]

kb = KnowledgeBase(docs)
for query in ["上海出差三晚住宿和餐补", "VPN TUN-17 怎么处理"]:
    print("Q:", query)
    for hit in kb.search(query, top_k=3):
        print("  ", hit["chunk_id"], hit["title"], hit["text"])
```

第一个问题会命中 `travel-2026` 和 `travel-2025`，第二个命中 `vpn-2026`。这里已经露出两个细节。

同一主题的 2025 和 2026 两份制度会一起进候选，该留哪个，是下一篇治理要解决的。带“三晚加餐补”的问题需要检索加计算。知识库只给 650 和 120 的标准，最终 2310 来自 `calc.expression`。把算术交给模型心算也能做对，但可验证性差。

## 关键词和向量各有盲区

BM25 对错误码、型号、专有名词和数字很稳。比如 `TUN-17`、`checkout_error_rate`，精确匹配就比模糊语义可靠。它怕的是同义表达：用户说“远程办公连不上”，文档却写“远程接入 VPN 故障排查”，两边词面重合可能不够。

向量模型把文本编码到向量空间，语义相近的句子距离更近，适合口语提问和书面制度的匹配。真实 embedding 也有一堆工程问题要处理：中文分词效果、领域词、长文本截断、模型版本和索引重建。本系列的哈希替身没有这些能力，拿“远程办公连不上 VPN”去查，本地替身很可能召回弱。这个结果只能说明本地实现有边界，不能拿来否定向量检索。

混合检索用 RRF 合并两路排名，每个候选得分是各路 `1 / (60 + rank)` 之和。RRF 只看排名，不要求 BM25 分数和余弦分数同尺度，简单稳当。融合分上还叠了一点查询词覆盖率，这类权重属于实验配置，生产要由评测集调，别凭感觉一路加规则。

## 亲手改坏它

把 `split_text` 的 `max_tokens` 调到 20，再建一次 `KnowledgeBase`。同一份差旅制度会被切得很碎，“住宿标准 650 元”和“餐补 120 元”可能落进不同片段，模型只取到一半。再试向量路：把阈值 `0.08` 调到 0，看哈希碰撞如何把无关候选混进排名。最后把 `top_k` 从 3 改成 1，查“上海出差三晚住宿和餐补”，只剩一条时，答案还够不够支撑计算？

## 设计评审会追问

问：为什么用混合检索，不直接用向量？

答：企业查询里同时有错误码、产品型号、政策编号这类精确词，也有口语表达。精确词、数字和长尾匹配交给 BM25 更稳，同义表达靠向量。两路召回后，再用 RRF 或权重融合并加重排，通常比单路稳。是不是真的更好，还得拿标注问题集验证。

问：chunk 大小怎么定？

答：别先拍一个固定数字，先看文档结构。问题答案单元的边界，比凑齐多少字符更重要。用标题切节，长节再滑窗，小块召回、大块补上下文。参数用 recall@k、答案正确率、上下文 token 和延迟联合调参，不追求一个固定数字。

问：向量数据库怎么选？

答：先看过滤需求和规模，别先挑索引名字。需要强 ACL、时间、租户过滤时，要确认向量索引对带过滤搜索的支持和召回损失。小规模可以直接用 Postgres + pgvector 做元数据和向量统一管理；规模大或者检索复杂，就用专用搜索引擎或向量库。索引类型如 HNSW、IVF 影响构建成本、内存、召回和延迟，要用真实数据压测。

问：如何评估检索而不是评估最终回答？

答：人工标注查询对应的相关文档或片段，算 recall@k、precision@k、MRR/NDCG，同时看无答案查询的误召回和过滤后的可召回率。最终回答成功率是端到端指标。检索命中了，模型仍可能用错证据，两者要分开看。

下一篇处理搜索分数管不了的东西：权限、时效、版本和冲突。哪怕相似度第一，不该看的、过期的和被替代的文档也不能直接进答案。

---

> 系列导航：[系列目录]({{< relref "/posts/enterprise-agent-course" >}}) · [上一篇：上下文与记忆]({{< relref "/posts/enterprise-agent-06-context-memory" >}}) · [下一篇：知识治理]({{< relref "/posts/enterprise-agent-08-governance" >}})
