---
title: What Makes an Agent
level: fresher
domain: ai
technology: agents
tags:
  - ai
  - agents
  - fundamentals
difficulty: 2
estimated_time: 15m
status: draft
created: 2026-05-22
updated: 2026-05-22
---

> **Scope**: 4 components (model+tools+loop+stop), distinguishing from chatbot/workflow.

# Tổng quan

"Agent" là từ bị lạm dụng trong AI marketing — gần như mọi sản phẩm có LLM đều tự gọi là "AI agent". Định nghĩa thực dụng nhất từ kỹ thuật: agent là **một chương trình dùng LLM tự quyết bước kế tiếp** thay vì chạy theo flow hardcode. Có 4 thành phần tối thiểu — thiếu cái nào thì không phải agent.

# Khái niệm

4 thành phần bắt buộc:

| Thành phần | Vai trò |
|---|---|
| **Model (LLM)** | Bộ não — đọc context, quyết định "làm gì tiếp" |
| **Tools** | Hàm có sẵn để model gọi (search, query DB, send email...) |
| **Loop** | Vòng lặp: gọi model → execute tool → feed result → gọi model |
| **Stop condition** | Khi nào dừng: model trả final text, max iterations, lỗi cứng |

Phân biệt nhanh:

- **Chatbot**: model → text trả lời → end. Không có loop, không có tool.
- **Workflow**: nhiều bước, nhưng thứ tự **hardcode** bởi developer. Không phải agent.
- **Agent**: thứ tự bước do model **quyết runtime**, dựa trên context và tool output.

# Giải thích dễ hiểu

So sánh 3 mô hình qua việc "đi siêu thị":

- **Chatbot**: bạn hỏi *"sữa ở đâu?"*, nó trả *"kệ B7"*. Hết.
- **Workflow**: developer định nghĩa sẵn: bước 1 đến cửa → bước 2 vào trong → bước 3 đến kệ B7. Robot làm theo chuỗi cố định.
- **Agent**: bạn nói *"mua đồ cho bữa tối"*. Robot tự quyết: vào, xem có gì còn thiếu (gọi tool `check_fridge`), đi siêu thị (tool `navigate`), tìm món (tool `search_aisle`), check ra (tool `checkout`). Số bước, thứ tự bước — do robot quyết, không hardcode.

# Khi nào sử dụng

Dùng agent khi:

- **Số bước không xác định** trước.
- **Branching phụ thuộc** output bước trước (kết quả search quyết định query tiếp theo).
- Có **nhiều tool** và model cần chọn cái phù hợp.
- Task open-ended (research, debug, exploratory).

KHÔNG dùng agent khi:

- Workflow rõ ràng, tuyến tính → hardcode rẻ hơn, predictable hơn.
- Latency-critical (<500ms target) — mỗi loop ≈ 1-5s.
- Cost-sensitive với volume cao và task đơn giản.
- Tuân thủ regulatory cần deterministic behavior.

Rule of thumb: **prompt < workflow < agent**. Chỉ leo lên bậc cao hơn khi bậc dưới không đủ.

# Cách hoạt động

Pseudocode tối giản:

```
def run_agent(user_input, tools, max_steps=10):
    messages = [{"role": "user", "content": user_input}]
    for step in range(max_steps):
        response = llm(messages, tools=tools)
        messages.append(response)

        if response.is_final_text():
            return response.text

        tool_results = []
        for call in response.tool_calls:
            result = execute(call.name, call.args)
            tool_results.append(result)
        messages.append({"role": "user", "content": tool_results})

    raise MaxStepsExceeded()
```

4 thành phần ánh xạ trực tiếp:

- `llm(...)` = **Model**
- `tools` parameter = **Tools**
- `for step in range(max_steps)` = **Loop**
- `is_final_text()` + `max_steps` + `raise` = **Stop condition**

# Ví dụ cơ bản

Một agent fresher-level đơn giản với 1 tool (Python, Anthropic SDK):

```python
import anthropic

client = anthropic.Anthropic()

tools = [{
    "name": "calculator",
    "description": "Evaluate a math expression. Input: expression string.",
    "input_schema": {
        "type": "object",
        "properties": {"expression": {"type": "string"}},
        "required": ["expression"],
    },
}]

def run_calculator(expression: str) -> str:
    # Production: KHÔNG dùng eval() trực tiếp như này.
    return str(eval(expression))

messages = [{"role": "user", "content": "Tính (123 + 456) * 7 giúp anh."}]
MAX_STEPS = 5

for _ in range(MAX_STEPS):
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

    results = []
    for block in resp.content:
        if block.type == "tool_use":
            output = run_calculator(block.input["expression"])
            results.append({
                "type": "tool_result",
                "tool_use_id": block.id,
                "content": output,
            })
    messages.append({"role": "user", "content": results})
```

4 thành phần đầy đủ: model (Claude), tool (calculator), loop (for loop), stop (end_turn hoặc MAX_STEPS).

# Ví dụ thực tế

**Agent "tìm bug trong codebase"**:

Tools:
- `search_code(pattern)` — grep codebase.
- `read_file(path, start, end)` — đọc đoạn file.
- `git_log(file, limit)` — xem commit gần đây.
- `run_tests(pattern)` — chạy test relevant.

User: *"Test `test_login_redirect` đang fail intermittently, tìm xem do đâu."*

Agent có thể (model tự quyết):
1. `run_tests("test_login_redirect")` 3 lần → confirm flaky.
2. `search_code("test_login_redirect")` → tìm file test.
3. `read_file(...)` → đọc test code, thấy có `time.sleep(0.1)`.
4. `git_log("auth/login.py")` → xem có thay đổi gì gần đây.
5. Phát hiện commit thay đổi timing → kết luận flaky do race condition giữa redirect và session save.

Workflow này khó hardcode vì số bước và thứ tự phụ thuộc kết quả từng bước. Đây là sweet spot của agent.

# Best Practice

1. **Bắt đầu với 1 tool**, scale lên dần. Đa số agent đầu tay thất bại vì có quá nhiều tool mơ hồ.
2. **Tool description dài và cụ thể** — 1-2 câu chưa đủ, viết như README mini.
3. **Luôn có `max_steps`** — không bao giờ tin model tự dừng đúng lúc.
4. **Log từng step** — `step, tool_name, args, result_preview, latency_ms`. Replay được khi có sự cố.
5. **System prompt nêu rõ persona + giới hạn** — "Bạn là X, có quyền Y, KHÔNG được Z".
6. **Tool destructive cần human-in-the-loop hoặc dry-run** — không tin LLM tự kiềm chế khi có quyền `DELETE`.
7. **Cap context window** — sliding window history hoặc summary, tránh history grow vô tận.

# Sai lầm phổ biến

| Sai lầm | Hậu quả | Cách tránh |
|---|---|---|
| Không có max_steps | Infinite loop, đốt tiền | Hard limit 5-15 step, alert khi gần ngưỡng |
| Quá nhiều tool (30+) | Model nhầm lẫn | Split thành nhiều agent chuyên trách |
| Tool description mơ hồ | Agent chọn sai tool / args sai | Description chi tiết + ví dụ |
| Dump raw 10MB response vào tool_result | Token bùng nổ | Trả summary + ID, fetch chi tiết khi cần |
| Quyền tool quá rộng (rm, DROP TABLE) | Hỏng prod | Whitelist, sandbox, dry-run, human approval |
| Confuse "agent" với "chatbot" trong design doc | Stakeholder mismatch expectation | Định nghĩa rõ trong RFC trước khi build |

# Performance Notes

- **Latency tích lũy**: 1 loop ≈ 1-5s. Agent 5 step = 5-25s.
- **Token cost** scale gần `O(N²)`: mỗi turn gửi lại toàn bộ history. Turn 10 với output 500 token mỗi turn = ~25k token input.
- **Prompt caching**: giảm input cost ~90% cho system prompt + tool definitions (không đổi).
- **Parallel tool calls**: nếu tool độc lập, execute song song giảm latency đáng kể.
- **Model selection**: task đơn giản dùng Haiku tier; multi-step phức tạp cần Sonnet/Opus tier.

# Trade-off

| Mô hình | Pro | Con | Khi nào dùng |
|---|---|---|---|
| Single prompt | Rẻ, nhanh, predictable | Không action, không loop | Task 1 bước, structured output |
| Workflow (DAG) | Predictable, testable, dễ monitor | Cứng, code nhiều cho mỗi nhánh | Flow biết trước thứ tự |
| Agent | Linh hoạt, tự thích ứng | Đắt, latency cao, khó test, khó debug | Task open-ended |
| Multi-agent | Scale theo domain, isolation tốt | Orchestration phức tạp, gấp đôi cost | Sub-task có biên rõ ràng |

# Internal Mechanism

Ở mức fresher chỉ cần nắm:

- Agent loop **không phải feature của model** — nó là pattern ở host code. Model chỉ là 1 API call thuần.
- Mỗi `llm(...)` call là **stateless** — bạn phải gửi lại full history để model "nhớ".
- "Memory" của agent = array `messages` tích lũy.
- Tool use là cơ chế model output cấu trúc JSON đặc biệt, host parse và execute.
- Stop condition không có gì magic — chỉ là check `stop_reason` trong response (`end_turn` / `max_tokens` / `tool_use` / `stop_sequence`).

# Real-world Scenario

**Tình huống**: team build "agent tổng hợp tin tức" v1.

Phiên bản đầu: 1 tool `search_news`, model gọi 1-2 lần, trả tóm tắt. Hoạt động tốt.

V2 thêm `summarize_article`, `translate`, `categorize`, `save_to_db`, `send_email`, `schedule_post` — tổng 7 tool. Bug ngay:

- Model thường chọn sai tool (gọi `categorize` trước khi có article).
- Loop 15-20 step cho task lẽ ra 3 step.
- Cost 5x v1, latency 30s+.

Fix: tách thành 3 sub-agent — `researcher` (1-2 tool), `writer` (2 tool), `publisher` (2 tool). Orchestrator gọi tuần tự. Cost giảm 60%, latency 12s, error rate giảm mạnh.

Bài học: **agent đơn lẻ với <5 tool** dễ control hơn agent ôm hết. Tools nhiều → nghĩ tách agent.

# Debug/Troubleshooting

| Triệu chứng | Khả năng do | Cách kiểm tra |
|---|---|---|
| Agent loop mãi không dừng | Tool trả thiếu thông tin, model thử lại | Log mỗi step, kiểm tra có pattern lặp |
| Agent không gọi tool dù task rõ | `tools` không pass, hoặc system prompt yếu | In payload; thêm hint "use the provided tools" |
| Agent gọi tool sai thứ tự | Tool description không nêu prerequisite | Thêm "Use this AFTER you have X" vào description |
| Cost tăng đột biến | History grow + không cache | Đo input tokens per turn; bật prompt caching |
| Response cụt ở giữa tool call | `max_tokens` quá nhỏ | Tăng `max_tokens`; kiểm tra `stop_reason == "max_tokens"` |

# Interview Questions

1. **Định nghĩa "agent" trong ngữ cảnh LLM. 4 thành phần là gì?**
   - Chương trình dùng LLM tự quyết bước kế tiếp. 4 thành phần: model, tools, loop, stop condition.

2. **Phân biệt agent với workflow và chatbot. Cho ví dụ.**
   - Chatbot = 1 lượt text. Workflow = thứ tự hardcode. Agent = thứ tự do model quyết runtime.

3. **Khi nào nên dùng agent? Khi nào tránh?**
   - Nên: task open-ended, branching theo data, nhiều tool. Tránh: flow rõ ràng, latency-critical, cost-sensitive với volume cao.

4. **Anh design agent có 10 tool, dạo này gọi sai tool nhiều. Anh debug thế nào?**
   - Kiểm tra tool description (có rõ ràng, có ví dụ không), kiểm tra system prompt, đo distribution tool nào hay sai, xem có nên split thành multi-agent.

5. **Agent loop của em không bao giờ dừng được, vì sao?**
   - Thiếu max_iterations; stop condition không check `end_turn`; tool trả lỗi nhưng không signal cho model dừng; system prompt thiếu "give up" instruction.

6. **History của agent dài lên theo từng turn, problem gì? Giải pháp?**
   - Token cost grow gần O(N²), latency tăng, có thể vượt context window. Giải pháp: sliding window, summarize history cũ, RAG memory.

# Follow-up Questions

- *Tại sao agent không tự gọi function trực tiếp mà phải qua host?* → Security boundary. Model không có quyền execute. Host code là gatekeeper.
- *Nếu scale 1000 agent đồng thời thì bottleneck ở đâu?* → Rate limit LLM provider trước tiên. Sau đó là tool latency. Giải pháp: nhiều API key, fallback model, queue.
- *Multi-agent (agent gọi agent) khác gì với 1 agent nhiều tool?* → Tách concern, mỗi agent context riêng (giảm token), nhưng tăng latency tổng + orchestration phức tạp.
- *Tool destructive (send_email, charge_card) thì sao?* → Idempotency key, human-in-the-loop approval, dry-run mode, audit log.
- *Có cách nào test agent không?* → Golden trajectories (snapshot quyết định), eval set input → expected tool sequence, LLM-as-judge cho output cuối, regression test khi đổi model.

# So sánh liên quan

| Cặp so sánh | Khác biệt cốt lõi |
|---|---|
| Agent vs Chatbot | Agent có loop + tool, chatbot không |
| Agent vs Workflow | Agent: thứ tự bước runtime. Workflow: thứ tự hardcode. |
| Agent vs RAG | RAG = retrieve 1 lần rồi answer. Agent có thể retrieve nhiều lần. Kết hợp được. |
| Agent vs Pipeline | Pipeline là chuỗi xử lý cố định. Agent có quyền nhảy bước, retry, branch. |
| Multi-agent vs Mono-agent nhiều tool | Multi-agent: isolate context. Mono nhiều tool: dễ confuse model |

# Keyword cần nhớ

`agentic loop` · `tool use` · `stop condition` · `max_iterations` · `system prompt` · `stateless API` · `messages history` · `parallel tool calls` · `prompt caching` · `multi-agent` · `human-in-the-loop`

# Tóm tắt

- Agent = **model + tools + loop + stop condition**. Thiếu 1 → không phải agent.
- Phân biệt với **chatbot** (không loop) và **workflow** (thứ tự hardcode).
- Chọn agent chỉ khi prompt và workflow không đủ — agent đắt và khó debug.
- Bắt đầu với ít tool, scale dần. >7-10 tool thường nên tách multi-agent.
- Luôn có `max_steps`, log từng step, cap history, bật prompt caching.
- "Memory" agent chính là array messages — model bản thân stateless.
