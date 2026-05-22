---
title: Tool Use vs Function Calling
level: fresher
domain: ai
technology: agents
tags:
  - ai
  - agents
  - tool-use
  - function-calling
difficulty: 2
estimated_time: 15m
status: draft
created: 2026-05-22
updated: 2026-05-22
---

> **Scope**: Same mechanism, different naming, wire protocol.

# Tổng quan

"Tool use" (Anthropic) và "function calling" (OpenAI) là **cùng một cơ chế** — cho phép LLM yêu cầu host code chạy một hàm bên ngoài rồi trả kết quả về để model tiếp tục suy luận. Khác biệt chủ yếu là **tên gọi, payload JSON shape, và một vài chi tiết wire protocol**. Hiểu rõ điều này tránh bị rối khi đọc tài liệu của nhiều provider khác nhau hoặc khi port code giữa SDK.

# Khái niệm

- **Tool use / Function calling**: model output JSON mô tả ý định gọi một hàm có sẵn (không tự chạy), host code execute, gửi kết quả lại model.
- **Tool definition / Function schema**: mô tả cho model biết có tool nào, tham số gì, return ra sao — thường là JSON Schema.
- **Tool call / Function call**: block trong response của model, chứa `name` + `input` (args).
- **Tool result / Function response**: message host gửi lại sau khi chạy, gắn theo `tool_use_id` (Anthropic) hoặc `tool_call_id` (OpenAI).
- **Parallel tool calls**: model trả nhiều call cùng response để execute song song.

# Giải thích dễ hiểu

Tưởng tượng bạn thuê một trợ lý qua chat. Trợ lý đó **không tự gõ lệnh** — em ấy nói: *"Anh dùng cho em `gh pr list --state open`"*. Bạn (host) chạy lệnh, copy output gửi lại. Em ấy đọc rồi suy nghĩ tiếp.

- Anthropic gọi cách giao tiếp này là **"tool use"**.
- OpenAI ban đầu gọi là **"function calling"**, sau cũng dùng từ "tool" (`tools` array).
- Google Gemini gọi là **"function calling"**.

Mọi provider hiện nay đều dùng JSON Schema để mô tả tool, chỉ khác nhau ở field name và wrapping.

# Khi nào sử dụng

Dùng tool use khi cần model:

- Truy cập **dữ liệu real-time** (giá cổ phiếu, thời tiết, DB query).
- Thực hiện **action thật** (gửi email, tạo PR, charge thẻ).
- **Tính toán chính xác** (model dở số học, đẩy qua calculator).
- **Cấu trúc hóa output** thông qua "tool" giả mục đích lấy JSON structured (alternative: JSON mode).

KHÔNG dùng khi:

- Task chỉ cần generate text thuần.
- Đã có structured output mode hỗ trợ tốt hơn (Anthropic structured output, OpenAI Response API JSON Schema).
- Latency-critical và không cần external data.

# Cách hoạt động

Flow giống nhau ở mọi provider:

```
1. Host gửi: messages + tools (schema)
2. Model trả về: tool_use block(s) — { name, input }
3. Host execute tool → tool_result
4. Host gửi tiếp: messages cũ + tool_result
5. Model có thể: trả lời cuối (text) hoặc gọi tool tiếp
6. Lặp đến khi model end_turn hoặc đạt max iterations
```

Điểm cốt lõi: **model không thực thi gì**. Nó chỉ "đề xuất" gọi tool. Host code mới là nơi thực sự chạy code — đây là ranh giới an toàn quan trọng.

# Ví dụ cơ bản

**Anthropic (tool use)**:

```python
tools = [{
    "name": "get_weather",
    "description": "Get current weather for a city.",
    "input_schema": {
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"],
    },
}]

response = client.messages.create(
    model="claude-sonnet-4-6",
    tools=tools,
    messages=[{"role": "user", "content": "Thời tiết Đà Nẵng?"}],
)
# response.content có thể chứa block type="tool_use" với name="get_weather"
```

**OpenAI (function calling — modern syntax)**:

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get current weather for a city.",
        "parameters": {
            "type": "object",
            "properties": {"city": {"type": "string"}},
            "required": ["city"],
        },
    },
}]

response = client.chat.completions.create(
    model="gpt-4o",
    tools=tools,
    messages=[{"role": "user", "content": "Thời tiết Đà Nẵng?"}],
)
# response.choices[0].message.tool_calls chứa list call
```

Cùng một tool definition, chỉ khác wrapping (`type: "function"` và `function: {...}` của OpenAI vs flat của Anthropic).

# Ví dụ thực tế

Một customer support bot có 4 tool:

```python
tools = [
    {"name": "get_order", "description": "Get order by ID", ...},
    {"name": "get_shipment_status", "description": "Get tracking", ...},
    {"name": "request_refund", "description": "Initiate refund. Requires manager approval > $100.", ...},
    {"name": "escalate_to_human", "description": "Hand off to live agent", ...},
]
```

User hỏi: *"Đơn #12345 đâu rồi anh?"* — model gọi `get_order(12345)`, đọc status, có thể gọi tiếp `get_shipment_status(tracking_id)`, rồi trả text cho user.

Cùng code đó port sang OpenAI/Gemini chỉ cần wrap lại tool definition và đổi field đọc response — **logic agent loop giữ nguyên**.

# Best Practice

1. **Tool description là tài liệu** — viết như viết docstring cho engineer mới. Bao gồm: chức năng, params, return shape, lỗi có thể xảy ra, khi nào dùng tool này thay vì tool khác.
2. **Required field rõ ràng** trong JSON Schema — model dễ nhầm nếu schema mơ hồ.
3. **Tên tool dễ hiểu** — `get_user_by_email`, không `get_data_v2`.
4. **Trả kết quả dạng readable** — JSON đẹp hoặc text rõ. Tránh dump 10MB raw.
5. **Idempotent tool** khi có thể — model có thể retry.
6. **Wrap destructive action** bằng confirm bước (human-in-the-loop) hoặc dry-run mode.
7. **Đồng nhất naming convention** giữa các tool trong cùng agent — `get_*`, `list_*`, `create_*`, `update_*`, `delete_*`.

# Sai lầm phổ biến

| Sai lầm | Hậu quả | Cách tránh |
|---|---|---|
| Quên gửi `tool_result` cho mọi `tool_use` | API error / model loop hỏi lại | Iterate qua mọi block tool_use trong response, gửi đủ result |
| Description tool quá ngắn (`"get user"`) | Model gọi sai tool, sai args | Viết description ≥ 2-3 câu, kèm ví dụ |
| Trộn snake_case và camelCase trong schema | Model output không khớp parser | Chọn 1 convention, stick với nó |
| Dùng `tool_call_id` cho Anthropic | Lỗi parse | Anthropic dùng `tool_use_id` — chú ý khi port code |
| Bật `tool_choice="any"` mà không có max_iterations | Loop vô hạn nếu model luôn gọi tool | Đặt max_steps, hoặc dùng `tool_choice="auto"` |
| Tool trả về error nhưng không set `is_error: true` | Model tưởng kết quả thành công | Anthropic: set `is_error: true` trong tool_result |

# Performance Notes

- Mỗi tool call → thêm 1 round-trip LLM (~1-5s). Agent 5 bước = 5-25s latency.
- **Parallel tool calls** giảm latency: nếu các tool độc lập, model có thể trả nhiều `tool_use` trong 1 response. Host execute song song bằng `asyncio.gather`/`Promise.all`.
- **Prompt caching** giúp giảm input cost ~90% cho phần system prompt + tool definitions (không đổi giữa các turn).
- Token cost của tool definitions: mỗi tool ~50-200 token tùy mô tả. 10 tool định nghĩa kỹ ≈ 1k-2k token mỗi turn.

# Trade-off

| Lựa chọn | Pro | Con | Khi nào dùng |
|---|---|---|---|
| Tool use (Anthropic) | Mature, có structured output riêng, prompt caching tốt | Phải dùng SDK Anthropic | App build trên Claude |
| Function calling (OpenAI) | Lâu đời, ecosystem rộng | Schema wrapping verbose hơn | App build trên GPT |
| Function calling (Gemini) | Tích hợp Google services | Ít tài liệu hơn 2 cái trên | App build trên Vertex AI |
| Tự parse text (không dùng tool) | Không phụ thuộc model API | Brittle, không reliable | Local model không hỗ trợ tool |

# Internal Mechanism

Ở mức fresher chỉ cần biết:

- Model được fine-tune đặc biệt để khi thấy `tools` parameter thì có khả năng output JSON theo schema, dạng special block (`tool_use` của Anthropic, `tool_calls` của OpenAI).
- Phần phân tích "model nên gọi tool nào, args gì" là **học từ training data + fine-tune**, không phải logic ngoài.
- Bên dưới wire format vẫn là text — provider parse text đó thành cấu trúc rồi expose trong SDK.
- Khi host gửi `tool_result`, nó được encode thành block đặc biệt trong message tiếp, model học cách hiểu "đây là output của tool tao yêu cầu".

# Real-world Scenario

**Tình huống**: team port một agent từ OpenAI sang Anthropic để rẻ hơn.

Code OpenAI dùng `tool_calls[i].function.name` và `tool_calls[i].function.arguments` (string JSON cần parse). Port sang Anthropic: tool_use block có `name` và `input` (đã là dict, không cần parse). Thiếu chú ý đến điểm này → spent 1 ngày debug `JSONDecodeError`.

Bài học: dù **cơ chế giống nhau**, **wire format khác nhau đủ để vỡ code** nếu copy-paste. Viết abstraction layer (interface chung) thay vì hardcode 1 provider.

# Debug/Troubleshooting

| Triệu chứng | Khả năng cao do | Cách check |
|---|---|---|
| Model trả text thay vì gọi tool dù task rõ | `tools` không pass đúng, hoặc system prompt không khuyến khích | In ra payload trước khi send; thử thêm "use the provided tools" |
| Args sai format (thiếu field bắt buộc) | Schema description nghèo nàn | Thêm description chi tiết cho từng param + ví dụ |
| Lỗi `tool_use_id missing` | Quên link tool_result với tool_use ID | Iterate mọi tool_use block, gửi tool_result tương ứng |
| API trả lỗi `tool_choice invalid` | Khác cú pháp giữa Anthropic và OpenAI | Anthropic: `{"type": "auto"}`. OpenAI: `"auto"` string |
| Model gọi tool không tồn tại (hallucinate) | System prompt mention tool không khai báo | Đồng bộ system prompt với danh sách `tools` thật |

# Interview Questions

1. **Tool use và function calling khác gì nhau?**
   - Cùng cơ chế, khác vendor naming + wire format. Function calling là tên OpenAI; tool use là tên Anthropic. Cả hai đều dùng JSON Schema mô tả tool.

2. **Khi model trả `tool_use` block, ai thực sự execute hàm?**
   - Host code. Model chỉ output JSON mô tả ý định. Đây là ranh giới an toàn quan trọng — model không có quyền chạy code.

3. **Nếu model gọi 3 tool cùng response, mình xử lý sao?**
   - Execute (có thể parallel nếu độc lập), thu thập 3 kết quả, gửi tất cả `tool_result` trong 1 message tiếp theo, mỗi cái link bằng `tool_use_id`.

4. **Khi nào KHÔNG nên dùng tool use, dù model hỗ trợ?**
   - Task chỉ cần generate text/JSON thuần (dùng structured output mode tốt hơn). Latency-sensitive (mỗi tool call ~1-5s). Có thể giải bằng 1 prompt.

5. **Tool description ảnh hưởng gì đến chất lượng agent?**
   - Rất lớn. Tool description quyết định model chọn tool nào, gọi với args gì. Description tốt > prompt giỏi > model lớn. Mô tả mơ hồ → model nhầm tool / sai args.

6. **Làm sao force model gọi 1 tool cụ thể?**
   - Anthropic: `tool_choice={"type": "tool", "name": "x"}`. OpenAI: `tool_choice={"type": "function", "function": {"name": "x"}}`. Dùng khi muốn ép structured output theo schema cụ thể.

# Follow-up Questions

- *Nếu muốn agent dùng được trên cả Claude và GPT thì sao?* → Viết abstraction layer (interface), convert tool definition và parse response per-provider.
- *Tại sao parallel tool calls hữu ích?* → Giảm latency. Ví dụ cần `get_weather` + `get_news` + `get_stock` — không liên quan nhau, execute song song save ~2/3 thời gian.
- *Scale lớn (100k req/h) thì bottleneck ở đâu?* → Rate limit của provider trước tiên. Giải pháp: nhiều API key, fallback model, queue, cache aggressive cho phần system prompt + tools.
- *Có cách nào model "tự sinh tool" runtime không?* → Có (code execution tool, eval), nhưng cực kỳ nguy hiểm về security. Hạn chế tới sandbox được kiểm soát.
- *Khác biệt với MCP (Model Context Protocol) là gì?* → MCP là protocol chuẩn hóa **giữa client và tool server**, còn tool use là cách model yêu cầu host gọi tool. MCP có thể dùng để cung cấp tool cho agent một cách standardized.

# So sánh liên quan

| Cặp so sánh | Khác biệt cốt lõi |
|---|---|
| Tool use (Anthropic) vs Function calling (OpenAI) | Naming + wire format khác, cơ chế giống |
| Tool use vs Structured Output | Tool use cho action, structured output cho ép schema response |
| Tool use vs MCP | Tool use = cơ chế model-host. MCP = protocol giữa client và tool server |
| Tool use vs Plugin (ChatGPT old plugins) | Plugin = system phân phối tool có sẵn. Tool use = model-level mechanism |
| Tool use vs Code Interpreter | Code interpreter là 1 tool đặc biệt (run code trong sandbox), nằm trên tool use |

# Keyword cần nhớ

`tool_use` · `tool_result` · `tool_use_id` · `tool_call` (OpenAI) · `tool_call_id` · `tool_choice` · `parallel_tool_use` · `input_schema` · `function.parameters` · `is_error` · `stop_reason: tool_use` · `MCP`

# Tóm tắt

- Tool use (Anthropic) và function calling (OpenAI) là **cùng cơ chế**, khác naming + wire format.
- Model **không tự chạy** — chỉ output JSON, host execute.
- Tool description chất lượng cao **ảnh hưởng lớn hơn** việc chọn model.
- Parallel tool calls + prompt caching là 2 đòn bẩy perf quan trọng nhất.
- Port code giữa provider: cẩn thận wire format khác biệt (parsed dict vs JSON string, ID field name).
- Khi không cần action thực, prefer structured output mode thay vì tool use giả.
