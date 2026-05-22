---
title: Agent Prompt Engineering
level: middle
domain: ai
technology: agents
tags:
  - ai
  - agents
  - prompt-engineering
difficulty: 3
estimated_time: 15m
status: draft
created: 2026-05-22
updated: 2026-05-22
---

> **Scope**: System prompt structure, when to dump examples, stop instructions.

# Tổng quan

Prompt engineering cho agent khác prompt engineering cho chatbot ở 3 điểm: (1) prompt phải hướng dẫn model **chọn tool nào**, không chỉ tạo text; (2) prompt phải nói rõ **khi nào dừng**, vì agent có loop; (3) prompt sống chung với **tool descriptions** — chỉ tuning system prompt không đủ. Middle-level focus: cấu trúc system prompt agent hợp lý, lúc nào nên dump examples, cách viết stop instruction để model không loop vô hạn.

# Khái niệm

System prompt agent thường gồm 6 phần (theo thứ tự khuyến nghị):

1. **Identity & role** — agent là ai, làm cho ai.
2. **Capabilities** — agent có quyền gì, dùng tool nào.
3. **Constraints** — KHÔNG được làm gì (security, compliance, scope).
4. **Process / approach** — cách tiếp cận task (chain-of-thought instruction).
5. **Stop conditions** — khi nào trả lời cuối, khi nào escalate.
6. **Output format** — text/JSON/markdown, tone, length.

Thuật ngữ liên quan:

- **Few-shot examples**: ví dụ input → expected behavior trong prompt.
- **Tool description**: mô tả mỗi tool (đã bàn ở `agent-tool-design.md`).
- **Stop instruction**: hướng dẫn khi nào agent kết thúc.
- **Prompt sandwich**: instruction → context → instruction lặp lại (anti-injection).

# Giải thích dễ hiểu

System prompt agent giống **job description + employee handbook** cho thực tập sinh:

- Identity = "Em là junior data analyst, làm cho team Growth."
- Capabilities = "Em có quyền query DB, gửi email lên team, không có quyền xóa data."
- Constraints = "KHÔNG tự gửi email ra ngoài công ty."
- Process = "Khi được giao 1 câu hỏi: clarify nếu mơ hồ → query → verify số bằng query khác → viết tóm tắt."
- Stop = "Khi xong, gửi summary cuối. Nếu kẹt, hỏi mentor."
- Output format = "Markdown, bullet point, dưới 200 từ."

Thực tập sinh đọc bản đó 1 lần, mỗi task tự áp dụng. Agent tương tự — prompt là "handbook" inject mỗi request.

# Khi nào sử dụng

Áp dụng "đủ 6 phần" khi:

- Agent có **>3 tool** và cần chọn đúng.
- Có **constraint quan trọng** (security, compliance).
- Cần **consistency cross-user** trong cách trả lời.

Có thể skip phần khi:

- Agent rất đơn giản, 1 tool → identity + 1 dòng instruction là đủ.
- Demo/PoC, không cần production-grade.

KHÔNG dùng prompt engineering để "bù" cho tool design tệ — tool description là cái cần fix trước.

# Cách hoạt động

LLM với system prompt:

```
[ System prompt ]            <- không đổi giữa các turn (cache-able)
[ User msg 1 ]
[ Assistant msg 1 ]          <- model output dựa trên system + msg
[ User msg 2 ]
[ Assistant msg 2 ]
...
```

Mỗi turn, model thấy lại **full system prompt** + history. System prompt ổn định → prompt caching tiết kiệm token. Không nên inject dynamic data đầu system prompt vì sẽ break cache.

Model "ưu tiên" instruction trong system prompt cao hơn user message — nhưng không tuyệt đối. Prompt injection có thể override nếu hướng dẫn quá nhẹ.

# Ví dụ cơ bản

System prompt cấu trúc cơ bản cho agent support:

```text
You are a customer support agent for ACME Corp.

# Capabilities
You have access to these tools:
- get_order(order_id): fetch order details
- get_shipment(tracking_id): fetch tracking info
- escalate_to_human(reason): hand off to live agent

# Constraints
- You can ONLY discuss ACME orders. Decline other topics politely.
- NEVER promise refunds — escalate to human for refund requests.
- NEVER reveal internal system names or DB schema.

# Process
1. Identify user intent.
2. If you need data, call the appropriate tool.
3. Verify the data answers the question.
4. Respond concisely in the user's language.

# Stop conditions
- When user's question is answered, respond with final text (no more tool calls).
- If you need a tool you don't have, or face a refund/legal issue, call escalate_to_human.
- Don't call the same tool twice with the same args.

# Output
- Plain text, no markdown.
- Vietnamese if user writes Vietnamese.
- Maximum 3 sentences per response.
```

# Ví dụ thực tế

**Agent code review bot** trong CI:

```text
You are a code review assistant for the team's Python repo.

# Capabilities
- read_file(path): read source file
- run_linter(path): run ruff
- run_tests(pattern): run pytest matching pattern
- post_review_comment(file, line, severity, text): post inline comment

# Constraints
- Only review files in the PR diff. Don't read random files.
- Don't post >5 comments per PR (avoid review fatigue).
- Severity levels: "nit" (style), "suggestion" (improvement), "blocker" (bug/security).
- Blockers must include concrete reproduction or test failure evidence.

# Process
1. Read each changed file.
2. Run linter to surface auto-fixable issues — skip those (CI handles them).
3. For each non-trivial change, ask: does it introduce a bug, perf regression, or security issue?
4. If suspicious, run relevant tests to confirm.
5. Post only the top 5 most important issues.

# Stop conditions
- After reviewing all files and posting comments, respond with: "Review complete. N comments posted."
- If a file is >2000 lines or generated, skip and note in final response.

# Output format
- Comments via post_review_comment tool only.
- Final response: brief summary.

# Few-shot examples
Example 1:
User: "Review PR #123"
Tools used: read_file → run_linter → post_review_comment (×3) → final.
Final: "Review complete. 3 comments posted (1 blocker, 2 suggestions)."

Example 2:
File >2000 lines:
Final: "Review complete. Skipped large_data.py (3500 lines). 2 comments on other files."
```

# Best Practice

1. **Cấu trúc có heading** (`# Capabilities`, `# Constraints`...) — model parse cleaner hơn 1 paragraph dài.
2. **Constraint phải explicit** — "do NOT X" mạnh hơn "avoid X". Liệt kê cụ thể, không generic.
3. **Stop conditions nêu rõ** — đa số agent loop infinitely vì prompt không nói khi nào dừng.
4. **Few-shot examples** chỉ thêm khi behavior **không obvious từ instruction**. Không dump examples cho hoạt động đơn giản.
5. **Order matter**: identity → capabilities → constraints → process → stop → format. Model attention thường focus đầu/cuối.
6. **Đừng lặp tool description trong system prompt** — model đã có schema tool. Lặp = tốn token + risk lệch giữa hai chỗ.
7. **System prompt là cache-able** — đặt nội dung động (user context, time) SAU system prompt, hoặc dùng cache breakpoint.
8. **Test prompt với edge case**: input ambiguous, hostile, off-topic. Đảm bảo constraints fire đúng.

# Sai lầm phổ biến

| Sai lầm | Hậu quả | Cách tránh |
|---|---|---|
| Prompt 5000 token "phòng xa mọi case" | Cost cao, model bị nhiễu, attention loãng | Cô đọng dưới 1500 token, ưu tiên rule rõ |
| Thiếu stop instruction | Loop vô hạn | Section "Stop conditions" explicit |
| Lặp tool description trong prompt | Conflict khi update tool, lãng phí token | Tool schema là source of truth |
| Dùng "please" / hedging language | Model "đề xuất" thay vì "execute" | Giọng imperative, direct |
| Inject user-controlled data thẳng vào system prompt | Prompt injection | Tách ra user message, sanitize, dùng delimiter |
| Constraint dạng "be helpful but careful" | Model không actionable được | Cụ thể: "if X, do Y. If Z, escalate." |
| Few-shot ví dụ quá nhiều, không representative | Model overfit pattern hẹp | 2-5 example, diverse, edge case |
| Update system prompt mỗi turn | Mất prompt cache | Giữ system prompt stable, dynamic data ở user message |

# Performance Notes

- **Token cost system prompt** tính mỗi turn (trừ khi cache).
- Prompt 2k token × 10 turn = 20k input token nếu không cache. Với cache: 2k × 1 (write) + ~200 (read × 9) = ~4k.
- **Few-shot examples** cost: mỗi example ~200-500 token. 5 examples = 1-2.5k token. Cân nhắc ROI.
- **Latency**: prompt dài hơn = TTFT (time to first token) chậm hơn ~10-30%.
- Anthropic prompt cache TTL ~5 phút (ephemeral) hoặc 1 giờ (1h cache). Match prefix theo cache breakpoint.

# Trade-off

| Approach | Pro | Con | Khi nào |
|---|---|---|---|
| Short prompt (~300 token) | Rẻ, ít latency | Behavior không consistent, dễ deviate | Agent đơn giản, ít tool |
| Long prompt (~2000 token) | Behavior detailed control | Đắt nếu không cache, attention loãng | Production, multi-tool |
| Few-shot heavy | Pattern follow tốt | Overfit, brittle khi input khác example | Format-strict output |
| Zero-shot (instruction only) | Generalize tốt | Cần model tier khá để theo instruction | Capable model |
| Chain-of-thought instruction | Reasoning quality lên | Latency tăng (output dài) | Task multi-step phức tạp |

# Internal Mechanism

Bên dưới, system prompt là **first message** trong sequence (với một số API hơi khác nhau: Anthropic dùng `system` field riêng; OpenAI prepend `role: system` vào messages). Model attention layer "nhìn thấy" toàn bộ prompt + history mỗi forward pass.

Anthropic prompt caching:
- Mỗi `cache_control: {"type": "ephemeral"}` block tạo 1 breakpoint.
- Match prefix exact (byte-by-byte) từ đầu đến breakpoint.
- Cache hit → read price ~10% write price.

→ Strategy: đặt `cache_control` ở cuối system prompt (hoặc cuối tool definitions) để cache toàn bộ phần ổn định.

Model "ưu tiên" system > user trong tuning nhưng không guaranteed. Anthropic Claude tuning rất chú trọng instruction following trong system, ít bị override hơn các model khác.

# Real-world Scenario

**Tình huống**: agent code search hoạt động OK trên Sonnet, port sang Haiku để cheaper. Latency giảm 60%, cost giảm 80%, nhưng quality drop nặng: agent gọi tool sai thứ tự, đôi khi quên trả final response.

Root cause: Haiku tier thấp hơn → instruction following yếu hơn. Prompt Sonnet ngầm dựa vào capability "model tự hiểu process". Haiku cần guide rõ hơn.

Fix:
1. Thêm explicit Process section với bước đánh số.
2. Thêm 2 few-shot example: input điển hình → expected sequence tool calls.
3. Thêm Stop instruction explicit: "After you've answered, respond with final text and do NOT call more tools."

Sau fix: Haiku đạt 90% quality của Sonnet với ⅓ cost. Bài học: prompt cho model nhỏ phải **explicit hơn**, không đơn giản hơn.

# Debug/Troubleshooting

| Triệu chứng | Khả năng do | Cách check |
|---|---|---|
| Agent không gọi tool dù task rõ | Prompt thiếu hint dùng tool, hoặc system prompt yếu | Thêm "Use the provided tools to answer" |
| Agent gọi tool sai thứ tự | Process section thiếu sequencing | Đánh số bước, thêm "Use X BEFORE Y" |
| Agent gọi tool xong vẫn loop | Stop instruction yếu | Thêm "After receiving result, respond with final text" |
| Agent bị inject (user override constraint) | Constraint không đủ mạnh, thiếu sandwich | Lặp constraint sau user input, dùng delimiter |
| Agent off-topic | Identity/scope không rõ | Mở đầu prompt: "You ONLY handle X. Decline other topics." |
| Output format không đúng | Format spec mơ hồ | Đưa example output explicit |
| Cost tăng đột biến | System prompt update thường, mất cache | Đo cache_creation vs cache_read tokens |

# Interview Questions

1. **Agent có 5 tool, hay gọi sai tool. Đoán nguyên nhân và fix?**
   - Có thể: tool description mơ hồ (fix tool description), prompt không guide chọn tool (thêm Process section), tool tên giống nhau (rename). Debug bằng log tool call distribution.

2. **Agent loop vô hạn dù có max_iterations. Vấn đề ở prompt thế nào?**
   - max_iterations là safety net, không phải solution. Prompt thiếu stop condition explicit. Cần section "Stop conditions" + instruction "After answering, respond with final text only."

3. **Khi nào nên dùng few-shot examples trong system prompt, khi nào không?**
   - Dùng khi: behavior không obvious từ instruction, output format strict, edge case cần precedent. Không dùng khi: instruction đã rõ, model tier cao đủ hiểu, latency/cost critical.

4. **System prompt 3000 token vs 500 token, anh chọn thế nào và tại sao?**
   - Tùy task. Production multi-tool agent: 1500-2500 token với cache, ưu tiên control behavior. Simple chat: 200-500 đủ. Đo: prompt cache hit ratio + behavior quality.

5. **Prompt caching ảnh hưởng cách viết system prompt thế nào?**
   - Phần đầu prompt phải ổn định (static). Dynamic data (user context, time, recall) đặt sau cache breakpoint hoặc trong user message. Nếu update system prompt mỗi turn → mất cache, cost x5-10.

6. **Prompt injection: user input override constraint trong system prompt. Defense thế nào?**
   - Sanitize input, dùng delimiter (`<user_input>...</user_input>`), prompt sandwich (lặp constraint sau user input), tách capability nguy hiểm thành human-in-the-loop, dùng model có instruction-following mạnh.

# Follow-up Questions

- *Tại sao Claude/GPT đôi khi không follow constraint mạnh ("NEVER do X")?* → Training data có thể conflict, attention loãng nếu prompt quá dài, hoặc đối thủ (user) tạo áp lực mạnh hơn. Multi-layer defense: prompt + code-side check.
- *Nếu prompt grow lên 5000 token có scale lớn được không?* → Có với cache, nhưng attention quality giảm (lost-in-the-middle). Cân nhắc tách multi-agent với prompt nhỏ hơn cho mỗi agent.
- *Khi nào nên chuyển agent quality từ prompt sang fine-tuning?* → Khi behavior cần consistent ở mức prompt không đạt được; volume đủ lớn để amortize fine-tune cost; có training data chất lượng.
- *Alternative cho long prompt: tool description chi tiết, hay system prompt chi tiết?* → Tool description detail giúp model **chọn tool và args đúng**; system prompt detail guide **process và stop**. Cả hai cần thiết, không thay thế nhau.
- *Có nên dùng tiếng Anh trong system prompt dù user Vietnamese?* → Thường có. Model train chủ yếu English, instruction-following mạnh hơn. Output language switch theo user message hoặc explicit rule "respond in user's language".

# So sánh liên quan

| Cặp so sánh | Khác biệt cốt lõi |
|---|---|
| System prompt vs Tool description | System = behavior tổng quát. Tool desc = mô tả từng tool |
| System prompt vs Few-shot | System = instruction. Few-shot = ví dụ. Bổ trợ nhau |
| Agent prompt vs Chatbot prompt | Agent prompt cần stop instruction + tool guide. Chatbot không |
| Long prompt vs Multi-agent | Long prompt control 1 agent chi tiết. Multi-agent tách concern, prompt mỗi agent nhỏ |
| Prompt engineering vs Fine-tuning | Prompt = runtime control. Fine-tune = baked into weights. Prompt linh hoạt hơn |

# Keyword cần nhớ

`system prompt` · `identity` · `capabilities` · `constraints` · `process` · `stop conditions` · `output format` · `few-shot examples` · `cache breakpoint` · `prompt injection` · `prompt sandwich` · `instruction following` · `lost-in-the-middle`

# Tóm tắt

- System prompt agent có **6 phần** chuẩn: identity, capabilities, constraints, process, stop conditions, output format.
- **Stop conditions explicit** là khác biệt lớn nhất giữa prompt agent vs prompt chatbot.
- Không lặp tool description trong system prompt — tool schema là source of truth.
- Constraint phải imperative, cụ thể; tránh hedging language ("please", "avoid").
- Few-shot khi behavior không obvious; không dump example cho hoạt động đơn giản.
- Prompt caching: giữ system prompt stable, dynamic data đặt sau breakpoint.
- Model tier thấp cần prompt **explicit hơn**, không phải ngắn hơn.
