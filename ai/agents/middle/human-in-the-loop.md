---
title: Human-in-the-Loop
level: middle
domain: ai
technology: agents
tags:
  - ai
  - agents
  - hitl
difficulty: 3
estimated_time: 15m
status: draft
created: 2026-05-22
updated: 2026-05-22
---

> **Scope**: Approval gate, ambiguity escalation, UX patterns.

# Tổng quan

Human-in-the-loop (HITL) là pattern bắt buộc khi agent có **action không thể undo** hoặc khi cost của sai lầm cao hơn cost gọi người. Naive approach: tin LLM "tự kiềm chế" → sớm muộn cũng có incident (auto-refund $5000, gửi email nhầm, drop production table). HITL đúng cách = thiết kế gate ở **đúng điểm** + UX cho phép người duyệt nhanh + tránh "approval fatigue".

# Khái niệm

3 mode HITL phổ biến:

| Mode | Khi nào | Latency |
|---|---|---|
| **Pre-action approval** | Trước khi tool destructive chạy | Cao (chờ người) |
| **Post-action notification** | Sau khi xong, có quyền undo | Thấp |
| **Ambiguity escalation** | Khi agent không chắc, hỏi người | Trung |

Khái niệm phụ:

- **Approval gate**: checkpoint trong agent loop chờ human OK.
- **Confidence threshold**: agent tự đánh giá confidence, dưới ngưỡng → escalate.
- **Risk tier**: phân loại action theo blast radius — không phải mọi tool đều cần approval.
- **Approval fatigue**: hỏi quá nhiều → người duyệt bấm "yes" bừa.
- **Dry-run mode**: simulate action không thực thi, cho human review trước khi confirm.

# Giải thích dễ hiểu

Tương tự thực tập sinh trong công ty:

- **Mới vào**: mọi action gọi cho sếp duyệt (pre-action). Chậm nhưng an toàn.
- **Cứng tay**: làm việc thường lệ tự xử, action lớn (chi tiền >X, gửi mail khách hàng cấp cao) mới hỏi (risk-based).
- **Khi không chắc**: tự biết hỏi (escalate). Tốt hơn ra quyết định sai.
- **Sau khi làm**: report cuối ngày (post-action notification). Có thể "anh undo lại đi" nếu sai.

Agent HITL cũng vậy: thiết kế risk tier, gate ở điểm thực sự cần, dạy agent biết khi nào escalate.

# Khi nào sử dụng

HITL pre-action bắt buộc khi:

- **Tài chính**: charge thẻ, refund > $X, transfer tiền.
- **Communication ra ngoài**: gửi email/SMS cho khách, post social.
- **Destructive irreversible**: delete data, drop DB table, terminate VM.
- **Compliance / legal**: HR action, GDPR delete, sign contract.
- **High blast radius**: deploy production, rotate secret, modify access control.

Post-action notification (không gate) khi:

- Action reversible, low cost (vd: tạo draft email — có thể xóa trước khi send).
- Volume cao mà rủi ro thấp.

KHÔNG dùng HITL khi:

- Action read-only, low risk → friction không đáng.
- Volume cao + uniform action → ROI gating thấp, dùng audit log thay.

# Cách hoạt động

Pseudocode pre-action gate:

```
def execute_tool(call):
    if requires_approval(call):
        request_id = create_approval_request(
            tool=call.name,
            args=call.input,
            agent_summary=summarize_context()
        )
        notify_human(request_id)

        result = wait_for_approval(request_id, timeout=300s)
        if result.status == "approved":
            return run(call)
        elif result.status == "rejected":
            return ToolResult(
                error=True,
                content=f"Action rejected by human: {result.reason}"
            )
        else:  # timeout
            return ToolResult(error=True, content="Approval timed out")
    else:
        return run(call)
```

Key insight: model **vẫn chạy được** với rejection — đọc reason từ tool_result, retry với args khác hoặc escalate tiếp.

Async pattern (long timeout) — agent loop tạm dừng, save state, wake up khi có approval. Implement bằng workflow engine (Temporal, Step Functions) hoặc DB-backed state.

# Ví dụ cơ bản

Decorator-based gating:

```python
RISK_TIERS = {
    "read": [],
    "low": ["create_draft_email", "search_inventory"],
    "high": ["send_email", "process_refund", "update_user_role"],
    "critical": ["delete_user", "issue_refund_above_threshold"],
}

def requires_approval(tool_name: str, args: dict) -> bool:
    if tool_name in RISK_TIERS["critical"]:
        return True
    if tool_name == "process_refund" and args.get("amount", 0) > 100:
        return True
    return False

async def execute_with_gate(call):
    if not requires_approval(call.name, call.input):
        return await run_tool(call)

    approval = await request_human_approval({
        "tool": call.name,
        "args": call.input,
        "summary": f"Agent wants to {describe(call)}",
        "agent_session_id": context.session_id,
    })

    if approval.approved:
        return await run_tool(call)
    return ToolResult(
        is_error=True,
        content=f"Action not approved: {approval.reason}"
    )
```

# Ví dụ thực tế

**Agent refund support — production pattern**:

UX flow:
1. User: *"Tao muốn refund đơn #12345, sản phẩm bị lỗi."*
2. Agent tool calls: `get_order(12345)` → status: delivered, total: $250.
3. Agent xác định: trong return window, lý do hợp lệ.
4. Agent gọi `process_refund(order=12345, amount=250, reason="defective product")`.
5. **HITL gate kích hoạt** vì amount > $100.
6. Slack notification gửi đến #support-approvals:
   ```
   [Approval needed]
   Agent wants to refund $250 for order #12345
   Customer reason: "Product defective"
   Order delivered 5 days ago. Customer has 2 prior refunds.
   [Approve] [Reject] [Need more info]
   ```
7. Human bấm Approve trong 90 giây.
8. Agent execute refund, trả lời user: *"Refund đã được xử lý, tiền về tài khoản 3-5 ngày."*

Without HITL: agent có thể refund nhầm (LLM hallucinate return window) → tài chính mất tiền + audit issue.

# Best Practice

1. **Risk tier explicit** — định nghĩa rõ tool nào tier nào. Code-driven, không hardcode trong prompt.
2. **Approval message có context**: agent's intent, args, relevant context (order history, user info). Người duyệt cần đủ thông tin trong 5 giây.
3. **3 nút: Approve / Reject / Modify** — modify cho phép edit args trước khi run. Reject phải kèm reason.
4. **Timeout có default + escalation chain** — nếu primary approver không respond trong X phút, escalate lên người khác hoặc auto-reject.
5. **Audit log mọi approval** — ai duyệt, khi nào, args gì, kết quả. Compliance cần.
6. **UI tối ưu mobile** — approver thường on-call, dùng phone. Slack/Discord buttons tốt.
7. **Tự đo approval fatigue**: nếu rate "Approve mọi thứ không đọc" tăng → giảm số gate hoặc raise threshold.
8. **Tránh blocking agent quá lâu** — long timeout (>5 phút) cần state persistence để không mất context.

# Sai lầm phổ biến

| Sai lầm | Hậu quả | Cách tránh |
|---|---|---|
| Gate mọi tool, kể cả read | Approval fatigue → người duyệt bấm yes bừa | Chỉ gate write/destructive |
| Gate quá ít → incident lớn | Mất tiền/data, PR crisis | Risk audit định kỳ, thêm gate khi có near-miss |
| Approval message thiếu context | Người duyệt không có thông tin → bấm bừa | Bao gồm intent + args + relevant history |
| Timeout vô hạn | Agent treo, user chờ vô vọng | Default 5-15 phút, escalation chain |
| Tin model "tự kiềm chế" qua prompt only | Sớm muộn cũng incident | Gate enforcement ở code level, không trong prompt |
| Không có audit log | Compliance fail, không debug được | Log immutable mọi gate event |
| Modify mode không re-validate | Human edit args sai schema | Re-validate sau modify |
| Reject không kèm reason | Model loop retry y nguyên | Force reason field, feed lại model |

# Performance Notes

- **Latency** = wall-clock time chờ human. Median 30s-5min tùy team. p99 có thể giờ.
- Agent loop **blocking** while waiting → memory cho session state.
- Async pattern: dùng workflow engine để save/resume state, không cần process live.
- **Throughput approver**: 1 person ~10-20 approval/h trước fatigue. Plan capacity theo volume.
- **Notification latency** quan trọng — Slack push 1-2s; email 30s+. Critical action → push notification ưu tiên.

# Trade-off

| Approach | Pro | Con | Khi nào |
|---|---|---|---|
| Pre-action gate | An toàn nhất | Latency, friction | Action irreversible, high cost |
| Post-action notify | Latency thấp | Sai rồi mới biết | Reversible, low cost |
| Dry-run + approve | Approver thấy preview | Cần infra simulate | Action phức tạp (deploy, migration) |
| Confidence-based | Smart gating | Confidence tự đánh giá không reliable | Cần data eval threshold |
| Full automation | Fastest | Risk lớn | Action low-risk uniform |
| HITL on every action | Safest | Approval fatigue, scale kém | PoC, sensitive domain |

# Internal Mechanism

State machine của agent với HITL:

```
[run_step] → [model decides] → [tool_use detected]
                                       ↓
                              [check risk tier]
                                       ↓
                       ┌────────────────┴────────────────┐
                  [no gate]                         [gate required]
                       ↓                                  ↓
                  [run tool]                  [persist state, create request]
                       ↓                                  ↓
              [continue loop]                   [notify human → wait]
                                                          ↓
                                          ┌───────────────┼───────────────┐
                                     [approve]       [reject]        [timeout]
                                          ↓               ↓               ↓
                                    [run tool]    [error result]   [error result]
                                          ↓               ↓               ↓
                                  [continue loop]   [model retry]   [model retry/end]
```

State persistence cần thiết khi timeout dài — DB/Redis lưu `agent_state` + `pending_approvals`. Workflow engine (Temporal, Cadence, Step Functions) handle ngon hơn DIY.

# Real-world Scenario

**Tình huống**: agent operations bot có quyền terminate EC2 instance. Build trong tuần 1, deploy.

Tuần 2: model nhận task "clean up dev instances", terminate **production** instance tên gần giống. $50k revenue loss.

Root cause:
- Gate `terminate_instance` không có.
- Prompt nói "be careful with production" → không enforce code-side.
- Model không có context phân biệt dev vs prod ngoài tên.

Fix:
1. `terminate_instance` luôn require approval. KHÔNG exception.
2. Approval UI hiển thị: instance tag, env (dev/staging/prod), recent activity, người launch.
3. Critical tier (prod): require 2 approvers (4-eye principle).
4. Audit log + alert nếu prod instance bị target trong vòng 24h.

Tuần 5: agent suggest terminate prod instance lần nữa → approval gate fire → reject → safe.

Bài học: **constraint trong prompt không thay được code-side gate**. Mọi tool destructive phải có gate ở code, không tin prompt.

# Debug/Troubleshooting

| Triệu chứng | Khả năng do | Cách check |
|---|---|---|
| Agent treo > 30 phút | Approval timeout chưa fire, hoặc state mất | Check pending_approvals table; verify timeout job running |
| Approval rate "yes" 99%+ | Approval fatigue / gate quá nhiều | Audit % action thực sự cần gate; raise threshold hoặc remove gate cho low-risk |
| User phàn nàn chậm | Latency approval cao | Đo p50/p95 wait time; tăng approver hoặc giảm gate |
| Approver miss notification | Channel sai, off-hours | Multi-channel (Slack + email + SMS for critical); escalation chain |
| Sau reject, agent retry mãi | Reject reason không feed model | Đảm bảo reason → tool_result content, model đọc được |
| Audit log thiếu | Logging not transactional | Persist approval event cùng action execution trong transaction |
| Modified args sai schema | Re-validation thiếu | Validate args sau modify, return error nếu sai |

# Interview Questions

1. **Anh design agent gửi email cho customer. HITL ở đâu?**
   - Gate `send_email` tool. Pre-action: hiện email content + recipient cho approver. Modify mode để approver edit. Skip gate cho draft creation. Reject reason feed lại model.

2. **Agent có 20 tool, anh gate hết hay chọn lọc?**
   - Risk tier: read = no gate; create/update reversible = optional notify; destructive/external comm/financial = gate. Mục tiêu: < 20% action cần gate, tránh fatigue.

3. **Approval timeout 5 phút nhưng approver đang off — agent xử thế nào?**
   - Escalation chain: primary → backup → on-call. Sau timeout cuối: auto-reject với note "no approver available", agent escalate hoặc inform user. KHÔNG auto-approve.

4. **Em phát hiện approver "Approve" 100% trong 1 tuần. Vấn đề?**
   - Approval fatigue. Gate quá nhiều hoặc UX không cho người duyệt thông tin để judge. Audit % thực sự cần block; refactor risk tier; A/B testing approval message format.

5. **Pre-action vs Post-action notification — chọn khi nào?**
   - Pre-action: irreversible hoặc cost cao (refund, delete, send email). Post-action: reversible với low cost (draft creation, draft tag). Bias toward pre-action khi có nghi ngờ.

6. **Agent state khi approval timeout 30 phút — implement sao để không mất context?**
   - Persist agent state (messages history, current call) vào DB/Redis. Khi approval ready, restore state và continue loop. Workflow engine (Temporal) handle suspend/resume tự nhiên.

7. **2-eye approval (cần 2 người confirm) — design thế nào?**
   - Approval request có `required_approvers: 2`. Track approvals[]. Action chỉ run khi đủ N approve. Approvers độc lập (không cùng vai). UI hiển thị "1/2 approved by Alice, waiting for second".

# Follow-up Questions

- *Tại sao không tin LLM tự reject action xấu?* → LLM dễ bị inject, dễ hallucinate justification. Constraint qua prompt = soft; gate qua code = hard. Defense-in-depth cần cả hai.
- *Scale: 1000 approval/giờ thì sao?* → Triage rules để auto-approve low-risk pattern; queue + multiple approvers; SLA tracking. Có thể train ML model assist quyết định (vẫn cần human final).
- *Có replace human bằng LLM judge không?* → Cho low-stakes: yes (LLM-as-judge). Cho high-stakes: vẫn cần human, LLM có thể hỗ trợ pre-screen.
- *Khi nào dùng confidence threshold?* → Khi model tự đánh giá được (eval set có signal calibrated). Threshold thường over-/under-estimate; cần tune.
- *UX best practice cho mobile approval?* → 1-tap action (Approve/Reject), context dưới 100 từ, link sang full detail, push notification critical priority cho action urgent.

# So sánh liên quan

| Cặp so sánh | Khác biệt cốt lõi |
|---|---|
| HITL vs Full automation | HITL có gate. Full auto rely on safe-by-design tool + audit |
| Pre-action vs Post-action | Pre = chờ approve trước. Post = run rồi notify, có thể undo |
| Confidence threshold vs Hardcoded gate | Confidence dynamic, hardcoded gate predictable. Hardcoded an toàn hơn |
| 4-eye approval vs Single approver | 4-eye giảm risk nhưng latency x2. Dùng cho critical |
| HITL vs Sandbox | HITL gate action thật. Sandbox cho agent chạy trong env an toàn |
| Approval UI in Slack vs Custom dashboard | Slack: low-friction, hay dùng. Dashboard: rich context, audit-friendly |

# Keyword cần nhớ

`approval gate` · `risk tier` · `pre-action approval` · `post-action notification` · `dry-run mode` · `confidence threshold` · `approval fatigue` · `4-eye principle` · `escalation chain` · `state persistence` · `workflow engine (Temporal)` · `audit log` · `idempotency` · `blast radius`

# Tóm tắt

- HITL bắt buộc khi action **irreversible / high cost / external-facing / financial / compliance-sensitive**.
- Gate enforcement **code-side**, không trong prompt — không tin LLM tự kiềm chế.
- 3 mode: pre-action approval, post-action notification, ambiguity escalation. Mix theo risk tier.
- Tránh **approval fatigue**: chỉ gate đúng điểm, không gate read/low-risk.
- Approval message phải có **đủ context** để judge trong 5 giây.
- Timeout có default + escalation chain; state persistence cho async pattern.
- Audit log mọi gate event, immutable, compliance-ready.
