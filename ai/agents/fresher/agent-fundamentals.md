---
title: AI Agent Fundamentals
level: fresher
domain: ai
technology: agents
tags:
  - ai
  - agents
  - llm
  - tool-use
  - fundamentals
difficulty: 2
estimated_time: 15m
status: draft
created: 2026-05-22
updated: 2026-05-22
---

# Tổng quan

AI Agent là một chương trình dùng **LLM làm "bộ não"** để **quyết định** hành động kế tiếp, thay vì lập trình viên hardcode toàn bộ flow. Agent chạy theo vòng lặp: *quan sát → suy nghĩ → gọi tool → đọc kết quả → lặp lại* cho đến khi xong task.

Khác với một LLM thông thường (chỉ trả lời text), agent **làm được việc**: tìm web, đọc file, gọi API, viết code, chạy SQL. Đây là lớp ứng dụng đang phát triển nhanh nhất quanh LLM kể từ 2024.

# Khái niệm

Một agent tối thiểu gồm 4 thành phần:

| Thành phần | Vai trò |
|---|---|
| **Model (LLM)** | Suy luận và quyết định bước kế tiếp. |
| **Tools** | Hàm/API mà agent có thể gọi: search, read_file, run_sql,... |
| **Loop (agentic loop)** | Vòng lặp gọi model → parse tool call → execute → feed kết quả lại. |
| **Stop condition** | Khi nào dừng: model trả lời final, max iterations, lỗi. |

Một số khái niệm hay nhầm:

- **Agent ≠ Chatbot**: chatbot chỉ trả lời; agent **thực thi**.
- **Agent ≠ Workflow cố định**: workflow là DAG do người viết; agent **tự chọn** đường đi.
- **Tool call ≠ Function call (lập trình)**: "tool call" là JSON do LLM sinh ra mô tả ý định gọi hàm — code thực thi vẫn là code của bạn.

# Giải thích dễ hiểu

Hình dung agent như **một thực tập sinh được giao việc qua chat**:

- Bạn giao: *"Tìm cho anh các PR đang mở rồi tóm tắt"*.
- Thực tập sinh không biết hết, nhưng có **đồ nghề** (GitHub CLI, terminal, browser).
- Em ấy nghĩ: *"Em sẽ dùng `gh pr list`"* → gõ lệnh → đọc kết quả → quyết định tiếp.
- Lặp lại đến khi xong → trả lời cuối cùng.

LLM thay vai thực tập sinh. Tool là `gh`, terminal, browser. Code của bạn là **cánh tay** giúp em ấy thực sự bấm enter.

# Khi nào sử dụng

Dùng agent khi:

- Task **không xác định trước** số bước (vd: research, debug, exploratory query).
- Có **nhiều tool** và LLM cần chọn tool nào.
- Input của bước sau **phụ thuộc** output của bước trước theo cách khó hardcode.

KHÔNG dùng agent khi:

- Workflow rõ ràng và tuyến tính → viết code thẳng, rẻ và predictable hơn.
- Latency-sensitive (mỗi loop tốn 1-5s) → dùng single LLM call hoặc workflow.
- Task có thể giải bằng 1 prompt + structured output.

> Rule of thumb: **prompt < workflow < agent** — chỉ leo lên bậc cao hơn khi bậc dưới không đủ.

# Cách hoạt động

Agentic loop tối giản:

```
loop:
    response = llm(messages, tools=TOOLS)
    if response.is_final_text:
        return response.text
    for tool_call in response.tool_calls:
        result = execute(tool_call)
        messages.append(tool_call)
        messages.append(result)
```

Mỗi vòng:

1. **Model nhận**: lịch sử hội thoại + tool definitions (schema JSON).
2. **Model trả về** một trong hai:
   - `text`: câu trả lời cuối → dừng.
   - `tool_use`: tên tool + arguments → cần execute.
3. **Code của bạn** chạy tool, đẩy kết quả vào `messages` dưới dạng `tool_result`.
4. Quay lại bước 1.

Toàn bộ "trí thông minh" nằm ở **system prompt + tool descriptions**. Tool tốt > prompt giỏi > model lớn.

# Ví dụ cơ bản

Agent đơn giản với 1 tool tìm thời tiết (Anthropic SDK, Python):

```python
import anthropic

client = anthropic.Anthropic()

tools = [{
    "name": "get_weather",
    "description": "Get current weather for a city.",
    "input_schema": {
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"],
    },
}]

def execute_tool(name: str, args: dict) -> str:
    if name == "get_weather":
        return f"{args['city']}: 28°C, sunny"
    raise ValueError(f"Unknown tool: {name}")

messages = [{"role": "user", "content": "Thời tiết Đà Nẵng hôm nay?"}]

while True:
    resp = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        tools=tools,
        messages=messages,
    )
    messages.append({"role": "assistant", "content": resp.content})

    if resp.stop_reason == "end_turn":
        print(resp.content[-1].text)
        break

    tool_results = []
    for block in resp.content:
        if block.type == "tool_use":
            result = execute_tool(block.name, block.input)
            tool_results.append({
                "type": "tool_result",
                "tool_use_id": block.id,
                "content": result,
            })
    messages.append({"role": "user", "content": tool_results})
```

Điểm cần để ý:

- Mọi `tool_use` trong 1 response **phải** được trả về `tool_result` ở message kế.
- `stop_reason == "end_turn"` báo model muốn dừng.
- Đừng quên giới hạn vòng lặp (`max_iterations`) — sẽ nói ở phần Sai lầm phổ biến.

# Ví dụ thực tế

Một use case production phổ biến: **agent tóm tắt log lỗi**.

Tools agent có:
- `search_logs(query, time_range)` → grep Loki/CloudWatch.
- `get_trace(trace_id)` → lấy full distributed trace.
- `get_deployment_history(service, hours)` → list deploy gần đây.

Flow thật:

1. User: *"Service `order-api` đang 5xx tăng vọt, xem giúp."*
2. Agent → `search_logs("order-api status:5xx", "1h")` → 200 dòng.
3. Agent thấy nhiều dòng cùng trace → `get_trace(<id>)` → DB timeout.
4. Agent → `get_deployment_history("order-api", 2)` → có deploy 30 phút trước.
5. Agent kết luận: *"Spike bắt đầu sau deploy v1.42. Trace cho thấy query mới `SELECT ... orders WHERE user_id = $1` thiếu index trên `user_id`. Đề xuất rollback hoặc thêm index."*

Đây là việc on-call thường làm tay 15-30 phút, agent làm trong 30 giây với 3 tool call.

# Best Practice

1. **Tool descriptions là tài liệu** — viết như viết README cho một engineer mới: tham số, ví dụ input, edge case, lỗi có thể xảy ra. LLM đọc cái này để quyết định.
2. **Tool ít nhưng tốt** > tool nhiều và mơ hồ. < 10 tool cho mỗi agent thường là đủ.
3. **Return structured + readable** từ tool (JSON đẹp, hoặc text rõ ràng). Tránh dump raw 10MB.
4. **Giới hạn iterations** (`max_steps=10` chẳng hạn) và log mỗi step.
5. **Cache** prompt và tool definitions — phần đầu prompt không đổi giữa các turn, dùng prompt caching tiết kiệm 90% chi phí input token.
6. **System prompt** phải nói rõ: agent là ai, có quyền gì, khi nào dừng, format trả lời cuối.
7. **Idempotent tools** khi có thể — agent đôi khi retry, tool không được tạo duplicate.

# Sai lầm phổ biến

| Sai lầm | Hậu quả | Cách tránh |
|---|---|---|
| Không giới hạn vòng lặp | Infinite loop, đốt tiền | `max_iterations`, alert khi gần ngưỡng |
| Tool description mơ hồ | Agent chọn sai tool / gọi sai args | Viết description chi tiết, có ví dụ |
| Dump cả file 1MB vào tool_result | Token bùng nổ, chậm, đắt | Trả về summary + ID, để agent gọi tool khác lấy chi tiết |
| Cho agent quyền nguy hiểm (`rm -rf`, `DROP TABLE`) | Hỏng production | Whitelist tool, sandbox, dry-run mode, human approval |
| Quên xử lý tool error | Agent loop hỏi lại mãi | Trả `tool_result` với `is_error: true` + message rõ ràng |
| Đưa quá nhiều tool (30+) | Model nhầm lẫn, chọn tool sai | Tách nhiều agent chuyên trách (multi-agent), hoặc tool router |
| Bỏ qua prompt caching | Chi phí gấp 5-10x | Cache system prompt và tool definitions |

# Performance Notes

- **Latency dominant**: mỗi turn LLM ≈ 1-5s. Agent 5 bước = 5-25s. **Streaming** giúp UX nhưng không giảm tổng thời gian.
- **Token cost** scale theo `O(N²)` thô: mỗi turn gửi toàn bộ history. 10 turn với output 500 token = ~25k token input ở turn cuối.
- **Prompt caching** cắt input cost ~90% khi prefix ổn định (system prompt + tools).
- **Parallel tool calls**: nếu các tool độc lập, model có thể trả nhiều `tool_use` trong 1 response — execute song song.
- **Model size matters**: tool use chính xác cần model tier khá. Haiku 4.5 ổn cho task đơn giản; Sonnet/Opus cho task nhiều bước.

# Trade-off

| Lựa chọn | Pro | Con | Khi nào dùng |
|---|---|---|---|
| Single prompt | Rẻ, nhanh, predictable | Không gọi được tool, không loop | Task 1 bước, có structured output |
| Workflow (DAG) | Predictable, dễ test, dễ monitor | Cứng, code nhiều cho mỗi nhánh | Flow biết trước |
| Agent | Linh hoạt, tự thích ứng | Đắt, latency cao, khó debug, khó test | Task open-ended |
| Multi-agent | Chia chuyên trách, scale tốt | Phối hợp phức tạp, gấp đôi latency | Task có sub-domain rõ ràng |

# Internal Mechanism

Ở mức fresher chỉ cần nắm:

- **Tool use không phải magic**: model được fine-tune để khi thấy tool definitions thì có thể output JSON theo schema (Anthropic gọi là `tool_use` block).
- **Model không gọi tool** — model chỉ **đề xuất** gọi tool. Code của bạn (host) mới thực sự execute. Đây là **ranh giới an toàn quan trọng**.
- **Stateless**: mỗi API call, model không nhớ gì — bạn phải gửi lại toàn bộ `messages`. "Memory" của agent = mảng messages tích lũy.
- **Stop reasons**: `end_turn` (model xong), `tool_use` (cần tool), `max_tokens` (cắt giữa chừng — xử lý đặc biệt), `stop_sequence`.

# Real-world Scenario

**Tình huống**: bạn build agent hỗ trợ customer trả lời câu hỏi đơn hàng. Có 3 tool: `get_order`, `get_shipment`, `refund`.

Tuần đầu chạy ổn. Tuần thứ 2, một user paste cả lịch sử chat 50 turn → bill API tăng 8x. Investigate ra:

- Mỗi turn gửi lại history → token đầu vào turn 50 = 50 × avg output ≈ rất lớn.
- Không có prompt caching → trả tiền full mỗi lần.
- `refund` không có max-amount guard → agent từng auto-refund $5000 cho 1 case edge.

Bài học:

- **Cap history** (sliding window 20 turn cuối hoặc summarize).
- **Bật prompt caching**.
- **Tool nguy hiểm phải có guard** ở code, không tin LLM tự kiềm chế.

# Debug/Troubleshooting

| Triệu chứng | Khả năng cao do | Cách check |
|---|---|---|
| Agent loop vô hạn | Tool trả về thiếu thông tin, model thử lại | Log mỗi `tool_use` + `tool_result`; set max_iterations |
| Agent không gọi tool dù task rõ | Tool description tệ, hoặc tools không được pass | Kiểm tra payload có `tools` array; thử thêm ví dụ trong system prompt |
| Tool call sai args | Schema thiếu mô tả/required | Thêm `description` cho từng param, mark `required` đúng |
| Response cụt ở giữa tool | `max_tokens` quá nhỏ | Tăng `max_tokens`; kiểm tra `stop_reason == "max_tokens"` |
| Cost tăng đột biến | History dài + không cache | Bật prompt caching, đo `cache_creation_input_tokens` |
| Agent "ảo giác" tool không tồn tại | System prompt nhắc tới tool không khai báo | Đồng bộ system prompt và `tools` array |

Pattern debug khuyên dùng: **log từng step** dạng JSONL với `{step, model_input_tokens, tool_use, tool_result_preview, latency_ms}`. Replay được khi có incident.

# Interview Questions

1. **Phân biệt agent, workflow, single prompt — khi nào dùng cái nào?**
   - Single prompt: 1 bước, không cần action.
   - Workflow: nhiều bước nhưng biết trước thứ tự.
   - Agent: bước không biết trước, model tự quyết.

2. **Tool use hoạt động như thế nào ở mức wire protocol?**
   - Client gửi `tools` (schema JSON) + `messages`. Model trả về block `tool_use` (JSON với name + input). Client execute, gửi tiếp `tool_result` (link bằng `tool_use_id`). Lặp.

3. **Làm sao ngăn agent loop vô hạn?**
   - `max_iterations`, detect lặp tool call giống nhau, có "give up" instruction trong system prompt, circuit breaker theo cost.

4. **Tool description ảnh hưởng gì? Cho ví dụ description tốt vs tệ.**
   - Tệ: `"Get user"`. Tốt: `"Get user by ID. Returns {id, email, status}. status ∈ {active, suspended, deleted}. Returns 404 if not found. Use this when you have a user_id; for searching by email use search_users instead."`

5. **Agent của bạn cost tăng 10x sau 1 tuần production. Bạn debug thế nào?**
   - Log input/output tokens per turn. Check history length growth. Check cache hit ratio. Check có user nào abuse retry không.

6. **Khi nào KHÔNG nên dùng agent dù task có vẻ phức tạp?**
   - Khi latency critical (<500ms), khi chi phí mỗi request phải predictable, khi compliance yêu cầu deterministic.

# Follow-up Questions

- *Nếu agent cần state persistent giữa nhiều session thì làm sao?* → External memory store (vector DB cho semantic recall, KV store cho fact), inject vào system prompt mỗi session.
- *Multi-agent (agent gọi agent) khác gì với 1 agent nhiều tool?* → Tách concern, mỗi agent có context window riêng (giảm token), nhưng tăng latency và độ phức tạp orchestration.
- *Làm sao test một agent?* → Snapshot test các quyết định (golden trajectories), eval set với input → expected tool sequence, LLM-as-judge cho output cuối, regression test khi đổi model.
- *Scale 10k requests/giây thì bottleneck ở đâu?* → Rate limit của LLM provider trước tiên. Giải pháp: nhiều API key, fallback model, queue, cache aggressive.
- *Nếu tool có side-effect (gửi email, charge card) thì sao?* → Idempotency key, human-in-the-loop approval cho tool destructive, "dry-run" mode cho test.

# So sánh liên quan

| Cặp so sánh | Khác biệt cốt lõi |
|---|---|
| Agent vs RAG | RAG = retrieve trước rồi answer 1 lần. Agent = có thể retrieve nhiều lần, theo nhu cầu. Có thể kết hợp: agent với tool retrieve. |
| Agent vs Function calling | Function calling là **cơ chế** (tool use). Agent là **kiến trúc** dùng cơ chế đó trong loop. |
| Agent vs Chain (LangChain-style) | Chain = DAG cố định. Agent = LLM tự chọn bước. |
| Tool vs Plugin (ChatGPT plugin) | Cùng ý tưởng. "Tool" là thuật ngữ chung; "Plugin" gắn với hệ sinh thái cụ thể. |
| Agent vs AutoGPT | AutoGPT là một implementation agent cụ thể, nhiều tự chủ. Agent là khái niệm tổng quát, có thể giới hạn nhiều mức. |

# Keyword cần nhớ

`agentic loop` · `tool use` · `tool_use_id` · `tool_result` · `system prompt` · `stop_reason` · `max_iterations` · `prompt caching` · `parallel tool calls` · `multi-agent` · `human-in-the-loop` · `idempotency` · `golden trajectory` · `LLM-as-judge`

# Tóm tắt

- Agent = LLM + tools + loop + stop condition.
- Dùng khi task không xác định trước số bước; tránh khi flow rõ ràng (dùng workflow).
- Tool description tốt > prompt giỏi > model lớn.
- Luôn cap iterations, cap history, bật prompt caching, guard cho tool destructive.
- Debug: log từng step dạng JSONL, replay được khi có sự cố.
