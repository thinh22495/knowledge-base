---
title: Agent Tool Design
level: middle
domain: ai
technology: agents
tags:
  - ai
  - agents
  - tool-use
  - api-design
difficulty: 3
estimated_time: 15m
status: draft
created: 2026-05-22
updated: 2026-05-22
---

> **Scope**: Thiết kế tool: schema, description, error contract, idempotency, granularity.

# Tổng quan

Chất lượng agent ≈ chất lượng tool design. Một LLM lớn với tool xấu thua xa LLM nhỏ với tool tốt. Tool design có 5 yếu tố cần làm đúng: **schema rõ ràng, description chi tiết, error contract, idempotency, granularity hợp lý**. Middle-level engineer nắm 5 yếu tố này có thể tự design tool set cho agent production.

# Khái niệm

| Khía cạnh | Định nghĩa |
|---|---|
| **Schema** | JSON Schema mô tả input/output của tool — model dựa vào để output args đúng |
| **Description** | Text mô tả tool dùng để làm gì, khi nào dùng — model dựa vào để **chọn tool** |
| **Error contract** | Cách tool báo lỗi (exception vs error result) — quyết định model retry hay bỏ |
| **Idempotency** | Gọi nhiều lần cùng args → cùng kết quả, không side-effect dup |
| **Granularity** | Tool to (1 tool làm nhiều) hay nhỏ (nhiều tool chuyên trách) |

Liên quan: **tool_use** (cơ chế model gọi tool), **tool_choice** (force gọi tool nào), **parallel_tool_calls** (gọi song song).

# Giải thích dễ hiểu

Tool như **API endpoint cho LLM** — nhưng LLM "đọc tài liệu" theo cách rất khác con người:

- Con người đọc OpenAPI và suy ra cách dùng. LLM **chỉ dùng những gì viết trong description** — không "đọc giữa dòng".
- Con người tự handle error code. LLM cần lỗi readable, không cần parse stack trace.
- Con người nhớ context và không gọi 2 lần. LLM có thể retry tool same args.

→ Tool design cho agent = API design + viết tài liệu **cho người mới gặp lần đầu**, không có background.

# Khi nào sử dụng

Tool design rigorous khi:

- Agent có **> 3 tool** và model phải chọn.
- Tool có **side effect** (write DB, send email).
- Production env, cost/error matter.

Có thể nhẹ tay khi:

- Demo/PoC, 1 tool, không side effect.
- Tool đã có (cũ), không có quyền refactor.

# Cách hoạt động

Lifecycle 1 tool call:

```
1. Model đọc tool description + schema từ payload `tools`.
2. Model quyết: "task này dùng tool X với args Y".
3. Model output JSON: {name: "X", input: {...args}}.
4. Host validate args theo schema → execute.
5. Host trả về tool_result (text or error).
6. Model đọc result, quyết bước tiếp.
```

Model **dựa vào description** ở bước 2 (chọn tool nào). **Dựa vào schema** ở bước 3 (output args). Validation ở bước 4 là defense-in-depth — đừng tin model lúc nào cũng output đúng.

# Ví dụ cơ bản

Tool description tệ:

```json
{
  "name": "get_user",
  "description": "Get user info.",
  "input_schema": {
    "type": "object",
    "properties": {
      "id": {"type": "string"}
    }
  }
}
```

Vấn đề: `id` là gì (user_id, email, username)? Trả về structure gì? Khi nào dùng tool này thay tool khác?

Tool description tốt:

```json
{
  "name": "get_user_by_id",
  "description": "Fetch a user's profile by their internal user ID. Returns {id, email, full_name, status, created_at, role}. status is one of: 'active', 'suspended', 'pending', 'deleted'. Returns null if user not found (does NOT raise error). Use this when you have a numeric user_id; for lookup by email, use get_user_by_email instead.",
  "input_schema": {
    "type": "object",
    "properties": {
      "user_id": {
        "type": "integer",
        "description": "Internal user ID, e.g. 12345. NOT the email or username."
      }
    },
    "required": ["user_id"]
  }
}
```

Khác biệt: name cụ thể, description nêu return shape + enum values + error case + cross-reference tool khác, schema có per-field description.

# Ví dụ thực tế

Tool set cho agent customer support:

```python
TOOLS = [
    {
        "name": "lookup_order",
        "description": (
            "Fetch order details by order number. "
            "Returns: {order_id, status, items[], total, shipping_address, created_at}. "
            "status ∈ {pending, paid, shipped, delivered, cancelled, refunded}. "
            "Use this whenever the user references an order number. "
            "Returns {error: 'not_found'} if order doesn't exist."
        ),
        "input_schema": {
            "type": "object",
            "properties": {
                "order_number": {
                    "type": "string",
                    "description": "Order number, e.g. 'ORD-2024-12345'."
                }
            },
            "required": ["order_number"],
        },
    },
    {
        "name": "request_refund",
        "description": (
            "Initiate a refund for an order. REQUIRES manager approval for amounts > $100. "
            "Returns: {refund_id, status, estimated_processing_days}. "
            "Use ONLY after confirming refund eligibility (within return window, not already refunded). "
            "Returns {error: 'requires_approval', ...} if amount > $100 — do NOT retry, escalate to human."
        ),
        "input_schema": {
            "type": "object",
            "properties": {
                "order_id": {"type": "string"},
                "amount": {"type": "number", "description": "Amount in USD."},
                "reason": {"type": "string", "description": "Customer-provided reason."},
            },
            "required": ["order_id", "amount", "reason"],
        },
    },
    {
        "name": "escalate_to_human",
        "description": (
            "Hand off the conversation to a live agent. "
            "Use when: refund > $100, legal questions, abuse, or any case where you're unsure. "
            "Returns: {ticket_id, eta_minutes}. The conversation continues with a human."
        ),
        "input_schema": {
            "type": "object",
            "properties": {
                "reason": {"type": "string", "enum": ["refund_high_value", "legal", "abuse", "unclear", "other"]},
                "context_summary": {"type": "string", "description": "1-2 sentence summary for the human agent."},
            },
            "required": ["reason", "context_summary"],
        },
    },
]
```

Nguyên tắc thấy được: rõ ràng "khi nào dùng", "khi nào không retry", "khi escalate". Tool description định hướng behavior model.

# Best Practice

1. **Description ≥ 2-3 câu**: chức năng, return shape, khi nào dùng, edge case. ≤ 1 câu = quá ngắn.
2. **Tên tool động từ + danh từ**: `get_user`, `list_orders`, `create_invoice`. Tránh `data`, `helper`, `process`.
3. **Per-field description trong schema** — không chỉ type. Field name `id` không đủ; cần "user's internal numeric ID".
4. **Enum khi domain hẹp** — status, severity, type. Model output đúng giá trị thay vì hallucinate.
5. **Required fields explicit** — đừng để model đoán.
6. **Cross-reference tool khác** trong description — "use get_user_by_email instead if you have email".
7. **Idempotent khi có thể** — retry-safe. Side-effect tool: idempotency key.
8. **Error trong tool_result, không raise** — model retry tốt hơn với error message readable.
9. **Test tool description với LLM** — đưa cho model các task khác nhau, xem nó chọn tool đúng không.
10. **Cap tool count** — < 10 tool cho 1 agent là sweet spot; > 15 → cân nhắc multi-agent.

# Sai lầm phổ biến

| Sai lầm | Hậu quả | Cách tránh |
|---|---|---|
| Tool description 1 câu mơ hồ | Model chọn sai tool, sai args | Viết ≥ 2-3 câu, kèm example/cross-ref |
| Tool to "do_everything" | Model phải đoán mode, hay sai | Split thành nhiều tool chuyên trách |
| 30+ tool trong 1 agent | Model confuse, attention loãng | Multi-agent, hoặc tool router pattern |
| Tool raise exception thay vì trả error result | Agent loop crash, không recover | Wrap try/catch, trả {error: "msg"} dạng tool_result |
| Tool args dạng free text dài | Model bịa args | Constrain bằng enum hoặc strict schema |
| Tool dùng tên field tech jargon | Model không dùng đúng | Tên field thân thiện, có description |
| Đặt cùng tên tool với khái niệm khác trong codebase | Confusion khi debug | Naming convention rõ: `tool_get_user` vs `service_get_user` |
| Quên `is_error: true` khi tool fail | Model tưởng kết quả OK | Anthropic: set is_error flag trong tool_result |
| Tool destructive không idempotent + không có dry-run | Duplicate side effect khi retry | Idempotency key + dry-run mode |

# Performance Notes

- **Token cost mỗi tool definition**: 50-300 token tùy description length. 10 tool × 200 token = 2k token mỗi turn (nếu không cache).
- **Prompt caching tool definitions**: tool definitions là phần ổn định → cache breakpoint sau tools, đạt ~90% input cost saving.
- **Tool latency tích lũy** — nếu tool 500ms × 5 lần = 2.5s + 5 LLM calls 1-3s = 7.5-17s tổng.
- **Parallel tool calls** giảm latency: tool độc lập execute song song bằng `asyncio.gather`.
- **Tool result size**: trả dữ liệu lớn vào prompt → bùng nổ token. Trả ID + summary, fetch chi tiết khi cần.

# Trade-off

| Lựa chọn | Pro | Con | Khi nào |
|---|---|---|---|
| Tool coarse-grained (1 tool nhiều việc) | Ít tool, prompt ngắn | Model phải đoán mode | Đơn giản, ít branching |
| Tool fine-grained (nhiều tool chuyên trách) | Model chọn rõ ràng | Nhiều tool, prompt dài | Production multi-step |
| Tool raise exception | Code đơn giản | Agent crash | Internal API, không user-facing |
| Tool trả error trong result | Model recover được | Code phức tạp hơn | Agent production |
| Idempotent (key-based) | Retry-safe, no dup | Cần infra (cache key) | Side-effect tool |
| Non-idempotent | Đơn giản | Risk duplicate side effect | Read-only tool |
| 1 agent nhiều tool | Đơn giản orchestration | Confuse khi >10 tool | Tool count nhỏ |
| Multi-agent | Mỗi agent few tool | Orchestration phức tạp | Tool count lớn, domain rõ |

# Internal Mechanism

Bên dưới, tool definition gửi cùng request:

```
POST /v1/messages
{
  "model": "claude-...",
  "system": "...",
  "tools": [...],          ← schema + description
  "messages": [...]
}
```

Model attention layer xử lý tools array như extra "context document". Description text được tokenize cùng và tham gia vào attention. Schema validate ở 2 nơi:

1. **Server-side** (provider) — validate cấu trúc trước khi forward.
2. **Model's internal "validator"** — tuning để output đúng schema, nhưng không 100%.

→ Always validate args ở host code sau khi nhận tool_use.

Prompt caching mechanism (Anthropic):
- Cache key = hash của prefix (system + tools + ... đến cache_control breakpoint).
- Đặt `cache_control: ephemeral` ở cuối tools array → cache toàn bộ definitions.
- Cache hit → input cost ~10% giá thường.

# Real-world Scenario

**Tình huống**: team build agent code analysis có 12 tool, accuracy 65% (đo qua eval set 100 task).

Phân tích log: model gọi sai tool 30% trường hợp. Tool hay nhầm:
- `search_code` vs `search_symbols` — đều search nhưng scope khác.
- `read_file` vs `get_file_metadata` — đều "đọc" file.

Fix:
1. Rename: `search_code_content`, `search_symbol_definitions`.
2. Thêm description: "Use search_symbol_definitions when looking for class/function definitions; use search_code_content for arbitrary text".
3. Merge `get_file_metadata` vào `read_file` với optional `metadata_only: bool` arg.

Sau fix: accuracy 88%. Bài học: **tên tool + description tránh ambiguity** là đòn bẩy lớn nhất.

V2: thêm 1 tool nguy hiểm `apply_patch(file, diff)`. Quên idempotency key → khi model retry vì timeout, patch áp 2 lần → corrupt file. Fix: thêm `idempotency_key` field, dedupe ở server side.

# Debug/Troubleshooting

| Triệu chứng | Khả năng do | Cách check |
|---|---|---|
| Model gọi sai tool 30%+ | Tool name/description không rõ, hoặc 2 tool overlap | Đo distribution tool calls trên eval set, rename/merge tool ambiguous |
| Args sai schema (missing field) | Required không khai báo, hoặc field description thiếu | Validate schema strict, thêm description per field |
| Tool raise crash agent | Exception escape khỏi handler | Wrap mọi tool trong try/catch, return error result |
| Model retry tool fail liên tục | Error message không actionable | Cải error message: "X failed because Y. Try Z." |
| Cost tăng dù logic không đổi | Tool definitions update → mất cache | Đặt cache_control sau tools array, đo cache hit |
| Tool side effect bị duplicate | Không idempotent, model retry | Thêm idempotency key, dedupe server |
| Tool result quá dài, model bị "lost" | Dump raw response | Trả summary + ID, tool fetch chi tiết riêng |

# Interview Questions

1. **Anh có 10 tool, agent hay gọi sai. Debug từ đâu?**
   - Log distribution: tool nào hay bị nhầm với tool nào. Phân tích: tên overlap, description mơ hồ, capability trùng. Fix: rename, viết description rõ "use X when Y, use Z when W", merge tool overlap, hoặc split agent.

2. **Tool `delete_user(id)` được model gọi đúng args. Có cần idempotency không?**
   - Có. Network timeout/retry có thể gọi 2 lần. Idempotency key đảm bảo delete chỉ chạy 1 lần. Side-effect tool luôn cần idempotent.

3. **Tool raise exception vs return error result — chọn cái nào trong agent?**
   - Return error result trong tool_result với `is_error: true` và message readable. Model có thể đọc và decide retry/escalate. Exception sẽ crash loop hoặc cần handler đặc biệt.

4. **Khi nào tool nên coarse-grained, khi nào fine-grained?**
   - Fine-grained khi model cần chọn rõ action; coarse-grained khi action có nhiều variant đơn giản (mode flag). Quy tắc: nếu description phải dùng "if X, do Y; if Z, do W", có thể nên split.

5. **Agent có 20 tool. Strategy gì để không bị chaos?**
   - Tool router pattern (1 meta-tool select), hoặc multi-agent (chia theo domain). Đo: accuracy giảm bao nhiêu khi từ 5 → 10 → 15 tool.

6. **Tool definition tốn 3k token mỗi request. Optimize?**
   - Bật prompt caching → cost giảm 90% sau hit đầu. Cô đọng description (giữ thông tin quan trọng, bỏ filler). Split agent nếu tools không cần cùng lúc.

7. **Em design tool `get_user(id)` trả full user object 50 field. Trade-off?**
   - Tốn token mỗi call. Cân nhắc: trả lean object (5-10 field thiết yếu), thêm `fields=[...]` param. Hoặc tách `get_user_summary` vs `get_user_full`.

# Follow-up Questions

- *Khi nào tool nên trả raw vs summary?* → Raw khi caller cần dữ liệu chi tiết để xử lý tiếp; summary khi data lớn, model chỉ cần "biết". Tool có thể có 2 mode: `format=summary|full`.
- *Tool description tiếng Anh hay Việt khi user Việt?* → Tiếng Anh — model train chủ yếu English, instruction-following mạnh hơn. Output language để model auto adapt theo user.
- *Có thể auto-generate tool description từ docstring không?* → Có (ví dụ Pydantic + auto-spec), nhưng cần human review — docstring viết cho dev khác với description cho LLM.
- *Scale: 100 tool thì xử lý sao?* → Multi-agent bắt buộc. Hoặc tool retrieval (RAG cho tool description, chỉ load top-k relevant tool theo query).
- *Tool có nên có version không?* → Có khi tool dùng nhiều agent/team. `get_user_v2` cho phép migration. Anh em sẽ thấy nhiều ở MCP server design.

# So sánh liên quan

| Cặp so sánh | Khác biệt cốt lõi |
|---|---|
| Tool description vs API doc | Tool desc cho LLM (cô đọng, focus "when to use"); API doc cho dev |
| Schema validation server vs model | Server validate strict (defense). Model "validate" qua training (best-effort) |
| Tool granularity vs Service granularity | Tool follow LLM cognitive limit (~10). Service follow team/domain boundary |
| Idempotent tool vs Idempotency key in HTTP | Cùng concept; tool implement key bằng cache/DB lookup trong tool body |
| Coarse-grained tool vs Mega-prompt | Mega-prompt = nhồi mọi logic vào prompt. Coarse tool = tool nhận flexible param. Tool linh hoạt hơn |

# Keyword cần nhớ

`tool description` · `input_schema` · `JSON Schema` · `required fields` · `enum constraint` · `idempotency key` · `tool_result` · `is_error` · `parallel tool calls` · `tool_choice` · `granularity` · `tool router` · `prompt caching` · `MCP tool spec`

# Tóm tắt

- Chất lượng tool design quyết định chất lượng agent — quan trọng hơn chọn model.
- **Description ≥ 2-3 câu** mô tả: chức năng, return shape, khi nào dùng, edge case.
- Per-field description trong schema, dùng **enum** khi domain hẹp.
- Tool side-effect: **idempotent + error trong result** (không raise).
- **< 10 tool/agent** là sweet spot; nhiều hơn → multi-agent.
- Test tool description bằng eval: cho LLM các task, đo nó chọn đúng tool không.
- Prompt cache tool definitions → cost giảm 90%.
