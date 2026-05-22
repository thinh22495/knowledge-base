---
title: Agent Memory Patterns
level: middle
domain: ai
technology: agents
tags:
  - ai
  - agents
  - memory
difficulty: 4
estimated_time: 15m
status: draft
created: 2026-05-22
updated: 2026-05-22
---

> **Scope**: Conversation history mgmt, summary, vector recall, fact extraction.

# Tổng quan

LLM stateless — mọi turn phải gửi lại context. "Memory" của agent là khái niệm ở **host layer**: bạn quyết giữ gì, cắt gì, recall từ đâu. Vấn đề lớn nhất ở middle level: history grow tuyến tính theo số turn, cost grow gần `O(N²)`, latency cũng tăng theo. Không có "memory pattern" đúng cho mọi case — chọn pattern phụ thuộc tính chất task (single-session vs cross-session, ngắn vs dài, có cần audit không).

# Khái niệm

4 layer memory phổ biến trong agent production:

| Layer | Lifetime | Storage | Use case |
|---|---|---|---|
| **Working memory** | Current turn | Messages array in RAM | Context cho LLM call hiện tại |
| **Episodic memory** | Per session | Cache/Redis | History của chat session đang chạy |
| **Semantic memory** | Cross-session | Vector DB | Facts/preferences user, kiến thức học được |
| **Procedural memory** | Cross-session | Code/prompts | Workflow/skill mà agent biết làm |

Các kỹ thuật quản lý working memory:

- **Sliding window**: chỉ giữ N turn cuối.
- **Summarization**: replace turn cũ bằng summary.
- **Selective retention**: giữ turn quan trọng (user goal, decision), bỏ noise.
- **Hierarchical compaction**: nén theo nhiều tầng (gần đây giữ full, xa nén dần).

# Giải thích dễ hiểu

Tương tự con người:

- **Working memory** = bạn đang nói chuyện, vẫn nhớ câu vừa nói.
- **Episodic memory** = nhớ buổi gặp hôm qua nhưng không nhớ chi tiết từng câu.
- **Semantic memory** = bạn biết "Anh A thích trà sữa" — đã trừu tượng hóa thành fact.
- **Procedural memory** = bạn biết cách lái xe — kỹ năng đã thấm vào.

Agent giỏi cũng phải vận hành tương tự, không chỉ đẩy hết mọi thứ vào working memory rồi vỡ context window.

# Khi nào sử dụng

| Pattern | Dùng khi |
|---|---|
| **Sliding window** | Chat dài, không cần audit chi tiết quá khứ |
| **Summarization** | Cần giữ "tinh thần" cuộc trò chuyện nhưng cắt token |
| **Vector recall** | Cross-session memory, user quay lại sau vài ngày |
| **Fact extraction** | Cần truy vấn structured ("User's birthday là gì?") |
| **Full history** | Compliance/audit yêu cầu, hoặc session ngắn |

KHÔNG dùng vector memory khi: session ngắn, không có cross-session need, hoặc dữ liệu nhỏ — overkill, thêm latency và infra.

# Cách hoạt động

Pseudocode flow của agent có memory:

```
on_user_message(msg):
    # 1. Recall relevant memory
    relevant_facts = vector_search(msg, top_k=5)
    summary = load_session_summary()

    # 2. Build prompt
    system_prompt = base_prompt + summary + relevant_facts

    # 3. Working memory: sliding window
    working_msgs = recent_messages[-20:]

    # 4. Call LLM
    response = llm(system_prompt, working_msgs + [msg])

    # 5. Persist
    append_to_session(msg, response)

    # 6. Periodic: extract facts, update summary
    if session_msg_count % 10 == 0:
        new_facts = extract_facts(recent_messages[-10:])
        vector_db.upsert(new_facts)
        new_summary = summarize_with_llm(recent_messages)
        save_summary(new_summary)
```

Phần quan trọng: **3 storage path** (working msgs, summary, vector facts) hợp tác, không thay nhau.

# Ví dụ cơ bản

Sliding window đơn giản:

```python
MAX_MESSAGES = 20

def add_message(history: list, message: dict) -> list:
    history.append(message)
    if len(history) > MAX_MESSAGES:
        # Giữ system msg đầu + 19 msg cuối
        history = history[:1] + history[-(MAX_MESSAGES - 1):]
    return history
```

Có vấn đề: cắt cụt giữa tool_use và tool_result → API error. Fix:

```python
def trim_history_safely(history: list, max_msgs: int) -> list:
    if len(history) <= max_msgs:
        return history

    trimmed = history[-max_msgs:]
    # Đảm bảo trimmed[0] không phải tool_result mồ côi
    while trimmed and is_tool_result(trimmed[0]):
        trimmed = trimmed[1:]
    return [history[0]] + trimmed  # giữ system msg đầu
```

# Ví dụ thực tế

**Agent customer support nhớ user qua nhiều session**:

```python
class CustomerAgent:
    def __init__(self, user_id: str):
        self.user_id = user_id
        self.facts_db = VectorStore("user_facts")
        self.session = []

    async def chat(self, user_msg: str) -> str:
        # Recall
        relevant = await self.facts_db.search(
            query=user_msg,
            filter={"user_id": self.user_id},
            top_k=5,
        )
        recalled = "\n".join(f["text"] for f in relevant)

        system = f"""You are a support agent.
Known facts about user {self.user_id}:
{recalled}
"""
        # Sliding window 20 turn cuối
        msgs = self.session[-20:] + [{"role": "user", "content": user_msg}]
        resp = await llm(system=system, messages=msgs)

        self.session.append({"role": "user", "content": user_msg})
        self.session.append({"role": "assistant", "content": resp.text})

        # Periodic fact extraction
        if len(self.session) % 6 == 0:
            new_facts = await extract_facts(self.session[-6:])
            await self.facts_db.upsert(new_facts, user_id=self.user_id)

        return resp.text
```

User trở lại sau 1 tuần, agent vẫn "nhớ" preferences nhờ vector recall.

# Best Practice

1. **Giữ system message + 1 user message cuối** luôn không cắt — không cắt giữa tool_use/tool_result pair.
2. **Phân biệt 3 layer rõ ràng** trong code (working/episodic/semantic) — đừng trộn lẫn.
3. **Fact extraction async**, không block main flow. Có thể fail-soft.
4. **Vector search dùng filter user_id** (multi-tenant) — leak fact giữa user là incident lớn.
5. **Summary có version + timestamp** — debug được khi user phàn nàn "tao đâu có nói thế".
6. **Compaction trigger theo token, không theo số msg** — 1 tool_result lớn = 5k token.
7. **Cho user xem và xóa được memory** — GDPR + UX.
8. **Cache prompt** ngay sau summary block — phần đầu prompt ổn định.

# Sai lầm phổ biến

| Sai lầm | Hậu quả | Cách tránh |
|---|---|---|
| Cắt history theo số msg, không theo token | Vẫn vỡ context khi msg có tool_result lớn | Đếm token, trim theo budget |
| Cắt giữa pair tool_use/tool_result | API trả 400 | Trim aware pair, hoặc trim từ message i đầy đủ |
| Inject toàn bộ vector hits vào prompt | Token bùng nổ, model bị nhiễu | Top-k nhỏ (3-5), rerank, lọc score |
| Vector store không filter theo user | Leak data giữa user | Filter mandatory `user_id` ở query layer |
| Summary tự generate không version | Không reproduce được khi user khiếu nại | Lưu summary với hash + timestamp |
| Mất prompt cache vì insert dynamic data đầu prompt | Cost tăng vọt | Đặt dynamic content (recall, summary) SAU phần cache |
| Fact extraction sync trong main loop | Latency tăng gấp đôi | Async, fire-and-forget, retry với DLQ |

# Performance Notes

- **Token budget per turn** = working messages + system + tools + summary + recall. Phải biết tối đa mỗi phần.
- **Sliding window** rẻ nhất, không thêm LLM call.
- **Summarization** thêm 1 LLM call định kỳ — amortize qua nhiều turn.
- **Vector search**: latency ~10-50ms cho top-k, đủ rẻ inline.
- **Fact extraction**: chạy async, không cần realtime. Có thể batch.
- **Prompt caching**: nếu phần đầu prompt ổn định (system + tools + summary), bật cache giảm input cost 90%.

Ví dụ budget cho context 200k:
- System prompt: 2k
- Tool definitions: 3k
- Summary: 1k
- Vector recall: 2k
- Working messages (20 turn × 500 token): 10k
- Headroom: 182k cho tool_result lớn

# Trade-off

| Pattern | Cost | Complexity | Recall quality | Khi nào |
|---|---|---|---|---|
| Full history | Cao (O(N²) token) | Thấp | Hoàn hảo | Session ngắn (<20 turn) |
| Sliding window | Rẻ | Thấp | Mất context cũ | Chat dài, không cần lịch sử xa |
| Summarization | Trung bình | Trung | Tốt nếu LLM summarize ổn | Cần "tinh thần" cuộc thoại |
| Vector recall | Trung-cao | Cao | Selective, có thể miss | Cross-session, nhiều user |
| Hierarchical | Cao | Cao | Tốt nhất | Production-grade dài hạn |

# Internal Mechanism

Cách prompt cache + memory tương tác (Anthropic):

```
[ system + tools + base_persona ]   ← cache_control: ephemeral (cache 5min)
[ session_summary ]                 ← cập nhật mỗi 10 turn, BREAK CACHE
[ vector_recall ]                   ← thay đổi mỗi turn
[ working_messages ]                ← thay đổi mỗi turn
```

→ Cache break ở `session_summary`. Để giữ cache lâu hơn:

```
[ system + tools ]                  ← cache breakpoint 1 (rất ổn định)
[ session_summary ]                 ← cache breakpoint 2 (ổn định 10 turn)
[ recall + working_messages ]       ← không cache
```

Mỗi cache breakpoint là 1 "checkpoint" — Anthropic match prefix từ đầu đến từng breakpoint.

Vector DB internals (sơ lược):
- Embedding model encode text → vector (768/1536/3072 dim).
- ANN index (HNSW phổ biến nhất) cho phép top-k search O(log N).
- Filter pre-search (metadata) hay post-search ảnh hưởng recall.

# Real-world Scenario

**Tình huống**: agent therapy support, user dùng hằng ngày 3 tháng.

V1 dùng full history → ngày 30 đã vượt 100k token, cost mỗi turn $0.5+.

V2 thêm sliding window 30 turn → cost ổn nhưng user khiếu nại *"mày quên hết về tao rồi"*.

V3 thêm fact extraction + vector recall → giải quyết. Bug mới: agent tự "bịa" facts không có thật khi extract. Root cause: prompt extract không có rule "chỉ extract nếu user nói rõ ràng". Fix: stricter prompt + LLM-as-judge sanity check facts trước khi upsert.

V4 thêm summarization cuối session → cải thiện recall context dài.

Bài học:
- Khởi đầu sliding window đủ.
- Cross-session need → thêm vector recall.
- Fact extraction phải có validation, không trust LLM blindly.

# Debug/Troubleshooting

| Triệu chứng | Khả năng do | Cách check |
|---|---|---|
| Agent "quên" thông tin từ turn vừa nói | Sliding window quá nhỏ | Đếm msg trong messages array gửi đi |
| Agent "nhớ" sai (bịa fact) | Fact extraction prompt lỏng | Audit vector DB, sample 50 fact, check accuracy |
| API trả 400 "tool_use_id not matched" | Trim cắt giữa pair | Implement trim-aware pair |
| Cost tăng dù số turn giữ nguyên | Vector recall thêm token, cache break | Đo `cache_creation_input_tokens` vs `cache_read_input_tokens` |
| Recall không relevant | Embedding model sai domain, top_k quá lớn | Thử embedding model khác, thêm reranker |
| Cross-user leak | Filter user_id thiếu | Audit query, thêm test multi-tenant |
| Summary mất key info | Prompt summarize không guide đúng | Cải prompt: list rules cụ thể, ví dụ |

# Interview Questions

1. **Em đang build agent chat. User phàn nàn agent "quên" sau 30 turn. Em xử thế nào?**
   - Identify: 30 turn × avg 500 token = 15k, không phải vấn đề context window. Có thể sliding window cắt. Thêm summarization + vector recall cho cross-session, hoặc tăng window.

2. **Token cost của agent grow O(N²) — giải thích và đề xuất giải pháp?**
   - Mỗi turn gửi lại full history → input token tích lũy. N turn = sum(1..N) ≈ N²/2. Fix: sliding window, summarize, prompt caching.

3. **Khác biệt giữa episodic memory và semantic memory?**
   - Episodic = sự kiện thực tế trong session ("user nói X lúc Y"). Semantic = facts đã trừu tượng ("user thích trà sữa"). Semantic phù hợp cross-session recall.

4. **Vector DB recall hay miss thông tin quan trọng. Tại sao và fix sao?**
   - Embedding model không capture được semantic, top_k quá nhỏ, hoặc query không match cách store facts. Fix: hybrid (BM25 + vector), reranker, expand query, lưu fact dạng nhiều paraphrase.

5. **Nếu user request "xóa tao khỏi memory" (GDPR), em làm sao?**
   - Filter delete theo user_id từ vector DB, từ session store, từ fact log. Cần infra hỗ trợ — không dùng managed service không cho hard delete.

6. **Prompt caching ảnh hưởng đến memory pattern thế nào?**
   - Phần đầu prompt phải ổn định để cache hit. Inject summary/recall ở vị trí ổn định (hoặc sau cache breakpoint). Insert dynamic content đầu prompt → mất cache, cost tăng 5-10x.

# Follow-up Questions

- *Tại sao không lưu full history rồi để LLM tự ignore?* → Token cost grow O(N²), latency, context window vỡ. Model cũng dễ bị nhiễu khi context quá dài (lost-in-the-middle).
- *Scale 1M user concurrent, vector DB nào chọn?* → Pinecone/Weaviate/Qdrant managed nếu cost OK; pgvector nếu đã có Postgres và scale moderate; Milvus self-host nếu cần kiểm soát.
- *Có nên cho agent tự quyết "lưu gì vào memory" qua tool call không?* → Có thể, nhưng cần guardrail (validate fact trước khi upsert, cap số fact per user, audit).
- *Memory pattern khác gì khi multi-agent?* → Mỗi agent có thể có working memory riêng. Shared memory (KV/vector) cho coordination. Cần lock/version để tránh race.
- *Khi nào nên fine-tune model để "nhớ" thay vì retrieval?* — Hầu như không. Fine-tune cho preferences/style; facts/data dynamic dùng retrieval.

# So sánh liên quan

| Cặp so sánh | Khác biệt cốt lõi |
|---|---|
| Memory vs RAG | RAG = retrieval knowledge từ corpus. Memory = recall about user/session. Cùng cơ chế vector nhưng nguồn data khác |
| Sliding window vs Summarization | Window mất hoàn toàn turn xa. Summary giữ ý nhưng mất chi tiết |
| Vector recall vs SQL lookup | Vector cho semantic search. SQL cho structured exact match. Dùng cả hai tùy nhu cầu |
| Fact extraction vs Knowledge graph | Fact extraction = unstructured fact (text). KG = entity-relation structured. KG mạnh hơn nhưng phức tạp build |
| Prompt caching vs Memory | Caching ở input prompt level (token billing). Memory ở app level (logical). Bổ trợ nhau |

# Keyword cần nhớ

`working memory` · `episodic memory` · `semantic memory` · `sliding window` · `summarization` · `fact extraction` · `vector recall` · `embedding` · `HNSW` · `top-k` · `prompt caching` · `cache breakpoint` · `tool_use_id pairing` · `compaction` · `lost-in-the-middle`

# Tóm tắt

- LLM stateless — memory là vấn đề ở **host layer**, không phải tính năng model.
- 4 layer: working / episodic / semantic / procedural. Mỗi layer dùng storage khác nhau.
- 4 kỹ thuật cốt lõi: **sliding window, summarization, vector recall, fact extraction**. Phối hợp, không thay nhau.
- Cẩn thận khi trim history: không cắt giữa pair `tool_use`/`tool_result`.
- Prompt caching + memory cần thiết kế cùng: phần dynamic phải đặt sau cache breakpoint.
- Cross-session/multi-tenant: bắt buộc filter `user_id`, có khả năng GDPR delete.
- Bắt đầu đơn giản (sliding window), thêm layer khi data chứng minh cần.
