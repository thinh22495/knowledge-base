---
title: Agent Architecture at Scale
level: senior
domain: ai
technology: agents
tags:
  - ai
  - agents
  - architecture
  - scaling
  - reliability
difficulty: 5
estimated_time: 15m
status: draft
created: 2026-05-22
updated: 2026-05-22
---

> **Scope**: Multi-agent orchestration, memory store, rate limit, cost control, eval pipeline, on-call playbook.

# Tổng quan

Agent ở quy mô prototype khác xa agent ở scale ngàn-triệu request/ngày. Các vấn đề lộ ra: rate limit provider, cost explosion khi history grow, memory store latency thành bottleneck, evaluation regression khi đổi model, multi-agent coordination chaos. Tài liệu này cover **architecture choices** mà senior engineer cần ra quyết định: orchestration pattern, layering memory store, rate-limit strategy, cost guardrail, eval pipeline, và on-call playbook khi có incident.

# Khái niệm

Stack điển hình agent production-scale:

```
┌─────────────────────────────────────┐
│  Client / UI                        │
└────────────┬────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│  API Gateway (auth, rate limit/IP)  │
└────────────┬────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│  Agent Orchestrator                 │
│  - Routing (which agent)            │
│  - Session state (Redis/DB)         │
│  - Multi-agent coordination         │
└────────────┬────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│  Agent Workers (autoscale)          │
│  - LLM call client (with retry)     │
│  - Tool execution                   │
│  - Memory recall (vector DB)        │
└────────────┬────────────────────────┘
             ↓
┌──────┬──────┬──────┬──────┬─────────┐
│ LLM  │ Tools│Vector│ KV   │ Audit   │
│ pool │ APIs │ DB   │ cache│ log     │
└──────┴──────┴──────┴──────┴─────────┘
```

Khái niệm cốt lõi:

- **Orchestrator**: trung tâm điều phối, không tự gọi LLM.
- **Worker**: stateless, scale ngang.
- **LLM provider pool**: nhiều API key, fallback model, vendor-agnostic.
- **Memory tier**: hot (Redis/KV) → warm (Postgres) → cold (S3, archive).
- **Cost guardrail**: pre-flight check budget + per-user/tenant quota.
- **Eval harness**: regression test mỗi PR (prompt change, model upgrade).

# Giải thích dễ hiểu

Tương tự một call center scale lớn:

- **Orchestrator** = receptionist phân route cuộc gọi tới phòng ban đúng.
- **Worker** = nhân viên xử lý case, không có "trí nhớ" giữa các cuộc gọi.
- **Memory store** = hồ sơ khách hàng — recall khi cần.
- **Rate limit** = số đường line tối đa với mỗi nhà mạng (LLM provider).
- **Cost guardrail** = budget mỗi phòng ban; vượt = alert hoặc cắt service.
- **Eval pipeline** = QA team chấm điểm random sample cuộc gọi.
- **On-call playbook** = SOP khi sự cố (nhà mạng down, trong phòng có chuyện).

# Khi nào sử dụng

Đầu tư architecture phức tạp này khi:

- **Volume**: >100k request/ngày, hoặc dự kiến tăng 10x trong 6 tháng.
- **Multi-tenant**: phục vụ nhiều khách hàng/team, cần isolation.
- **Cost-sensitive**: bill > $10k/tháng cho LLM, ROI optimization rõ.
- **Compliance/uptime**: SLA cao, cần observability + DR.

KHÔNG đầu tư khi:

- Prototype, < 1k request/ngày.
- Single tenant, single model.
- POC chứng minh value trước khi optimize.

Premature scaling = waste; under-engineering ở scale lớn = incident.

# Cách hoạt động

**1. Request routing**: orchestrator nhận request, identify intent + tenant, route đến agent type phù hợp (research / coding / support / etc.). Có thể dùng LLM classifier (cheap model) làm router.

**2. Session resumption**: orchestrator load session state từ Redis/DB nếu là tiếp tục (multi-turn). State gồm: messages, working memory, current step, pending approvals.

**3. Worker execution**: worker (stateless) chạy agent loop. Gọi LLM qua LLM client (retry, fallback). Gọi tool. Recall memory khi cần.

**4. LLM call**:
   - Check budget (per-request + per-tenant + global).
   - Pick provider/model theo policy (primary / fallback).
   - Apply prompt cache (cache_control breakpoint).
   - Retry với exponential backoff khi rate-limit (429).
   - Fallback model khi primary down.

**5. Tool execution**: validate args → check approval gate → execute → record latency/error metrics.

**6. Persist + observe**: save updated state, emit traces (OTel), update cost ledger, audit log.

**7. Eval offline**: nightly cron chạy eval set, gửi report regression nếu metric drop.

# Ví dụ cơ bản

LLM client với retry + fallback:

```python
class LLMClient:
    def __init__(self):
        self.providers = [
            Provider("anthropic", model="claude-sonnet-4-6", weight=1.0),
            Provider("anthropic", model="claude-haiku-4-5", weight=0.0, fallback_for=["overloaded"]),
        ]
        self.cost_ledger = CostLedger()
        self.rate_limiter = TokenBucket(refill_per_sec=100)

    async def complete(self, *, tenant_id, messages, tools, max_tokens=4096):
        # Pre-flight budget check
        estimated_cost = estimate_cost(messages, tools, max_tokens)
        if not self.cost_ledger.has_budget(tenant_id, estimated_cost):
            raise BudgetExceeded(tenant_id)

        # Rate limit at our side (not just provider)
        await self.rate_limiter.acquire()

        for attempt in range(3):
            provider = self._pick_provider(attempt)
            try:
                resp = await provider.call(messages, tools, max_tokens)
                self.cost_ledger.record(tenant_id, actual_cost(resp))
                return resp
            except RateLimitError as e:
                wait = min(2 ** attempt, 30) + random.random()
                await asyncio.sleep(wait)
            except OverloadedError:
                continue  # try next provider
            except ProviderDownError:
                continue

        raise AgentFailure("All providers exhausted")

    def _pick_provider(self, attempt: int):
        if attempt == 0:
            return self.providers[0]
        return self.providers[1]  # fallback
```

Điểm critical: rate limit ở **client side** (không chỉ provider) để smooth burst, tránh provider chặn aggressive.

# Ví dụ thực tế

**Architecture cho agent code review SaaS** (10k PR/ngày, multi-tenant):

```
┌─ Github webhook ──────────────────┐
│  PR opened/updated                │
└──────────────┬────────────────────┘
               ↓ (HMAC verify)
┌─ Ingest service (k8s, 10 pods) ───┐
│  Validate, persist event          │
│  Push to Kafka                    │
└──────────────┬────────────────────┘
               ↓
┌─ Kafka: review-requests topic ────┐
└──────────────┬────────────────────┘
               ↓
┌─ Review workers (k8s, autoscale) ─┐
│  Consume, run agent               │
│  Concurrency cap per tenant       │
└──┬──────┬──────┬──────────────────┘
   ↓      ↓      ↓
  LLM   Vector  Github API
  pool  store   (read code, post comment)
```

Concurrency cap per tenant: enterprise plan 50 concurrent, free 5. Backpressure: nếu tenant queue > N, reject với HTTP 429, gợi ý upgrade.

LLM pool: 3 API key Anthropic, weighted round-robin. Fallback chain: Sonnet → Haiku (cheap tier). Cost ledger Postgres ghi mỗi call.

Memory: chỉ vector store cho code symbols (per repo). Không cross-session memory cho mỗi PR (mỗi PR là 1 session độc lập).

Eval: nightly chạy 200 PR đã review → compare output vs human reviewer, alert nếu accuracy drop >5%.

# Best Practice

1. **Stateless worker, stateful orchestrator** — scale worker không lo data.
2. **Idempotent tool calls** — Kafka at-least-once delivery + tool retry không gây side effect dup.
3. **LLM client là 1 service mỏng**: retry, fallback, cost track, rate limit centralized. Worker không tự handle.
4. **Cost ledger real-time**: tenant budget check pre-flight; alert khi gần ngưỡng. Audit hourly.
5. **Multi-region nếu users global** — latency LLM provider khác đáng kể. Anthropic có region option.
6. **Prompt cache là first-class citizen** — system prompt + tools fix breakpoint, monitor `cache_read_input_tokens / cache_creation_input_tokens` ratio.
7. **Eval set immutable, versioned** — diff được giữa các run.
8. **Trace mỗi step** (OTel) — span: `agent.run`, `llm.call`, `tool.execute`, `memory.recall`. Đủ để root-cause incident.
9. **On-call runbook** sẵn cho: provider down, cost spike, accuracy drop, hung session.
10. **Graceful degradation**: provider down → fallback model cheap; vector DB down → skip recall; tool down → escalate human.

# Sai lầm phổ biến

| Sai lầm | Hậu quả | Cách tránh |
|---|---|---|
| Mỗi worker tự retry LLM call | Retry storm khi provider degraded | Centralized LLM client với circuit breaker |
| Không cap concurrent per tenant | 1 tenant burn quota của cả hệ | Token bucket per tenant + global |
| Session state trong process memory | Worker restart → mất session, user khó chịu | Persist state Redis/DB, worker stateless |
| Vector recall đồng bộ trong main loop | Latency tăng 50-200ms/call | Cache locally, hoặc async prefetch |
| Cost ledger eventual consistency | Tenant vượt budget vẫn run | Read-modify-write transactional cho budget check |
| Không có eval suite | Đổi model/prompt → regression không phát hiện | CI chạy eval, gate merge khi metric drop |
| Logs unbounded (full prompt + response) | Disk explosion, GDPR risk | Sample, redact PII, retention policy |
| Sync call to tools với rate-limit | Backpressure không có, agent stuck | Async + semaphore per external service |
| Prompt update không versioned | Rollback impossible khi regression | Prompt file in git, deploy như code |
| Cache key không bao gồm tenant | Cache poisoning cross-tenant | Tenant ID trong cache key |

# Performance Notes

- **Latency budget** agent multi-step: 5-30s tùy task. Optimize order: prompt cache → parallel tool calls → model tier → memory recall caching.
- **Cost breakdown** điển hình: ~70% LLM input, ~25% LLM output, ~5% infra (vector DB, compute). LLM = dominant.
- **Token efficiency**: với prompt cache, input cost = ~10% giá thường. Cache hit ratio target >80%.
- **Throughput per worker** = số request/giây 1 worker xử lý đồng thời. Limited bởi: async I/O wait time (chủ yếu LLM call), không phải CPU. 1 worker ~50-200 concurrent agent loop là khả thi.
- **Provider rate limit** = bottleneck thực tế. Anthropic Tier 4: ~80k RPM, 4M tokens/min. Plan ahead, contact sales nếu cần raise.
- **Memory store latency**: vector search <50ms cho top-k=5. Khi > 100ms → cache layer trên vector DB.

# Trade-off

| Decision | Option A | Option B | Khi chọn A | Khi chọn B |
|---|---|---|---|---|
| Multi-agent vs Mono-agent | Multi (split by domain) | Mono (one big agent) | Domain rõ ràng, tool > 15 | Tool < 7, flow đơn giản |
| Orchestrator framework | Build own | Temporal / LangGraph | Team nhỏ, control quan trọng | Workflow phức tạp, retry/timeout cần infra |
| State store | Redis (in-memory) | Postgres | Latency critical, < 1h session | Audit/compliance cần persistent |
| Vector DB | Managed (Pinecone) | Self-host (Qdrant/Milvus) | Scale nhanh, team nhỏ | Cost-sensitive ở scale, hoặc data residency |
| Model strategy | Single model (Sonnet) | Tiered (Haiku → Sonnet → Opus) | Đơn giản, predictable | Cost optimization, task variability |
| Provider strategy | Single (Anthropic) | Multi-provider | Tin tưởng vendor, integration sâu | Risk diversification, fallback resilience |
| Eval cadence | Nightly | Per-PR | Volume thay đổi chậm | Prompt/code thay đổi nhanh |
| Tracing | Sample (10%) | Full | Cost-sensitive, volume cao | Compliance, debugging mode |

# Internal Mechanism

**LLM provider rate limit & retry semantics**:

Anthropic API:
- `429 Too Many Requests` với header `retry-after`.
- Limits: RPM (request/min), TPM (token/min), output token/min — đều có giới hạn riêng.
- Tier tăng theo billing history.

Retry pattern an toàn:
```
attempt 1: immediate
attempt 2: wait retry-after (or 2s) + jitter
attempt 3: wait 4s + jitter
attempt 4: wait 8s + jitter (cap 30s)
```

**Prompt cache mechanics** (Anthropic):
- Cache breakpoint sống ~5 phút (ephemeral). 1h cache có available.
- Match prefix exact byte-by-byte từ đầu request.
- Cache write cost: ~1.25x normal. Read: ~10% normal.
- Strategy: nhiều breakpoint (max 4) cho phép cache nested prefix.

**Multi-agent coordination patterns**:
- **Sequential**: A → B → C. Đơn giản, latency cộng dồn.
- **Orchestrator-worker**: 1 orchestrator agent gọi N sub-agent qua "tool". Sub-agent có context riêng.
- **Hierarchical**: cha có subordinate, subordinate có thể spawn thêm. Cần limit depth.
- **Peer-to-peer**: agents giao tiếp trực tiếp. Khó debug, ít dùng production.

**State machine cho session resumption** (durable execution):
- Lưu state sau mỗi step (atomic + idempotent).
- Resume: load state, skip steps đã done (idempotency key), tiếp tục.
- Workflow engine (Temporal) abstract điều này — agent code linear, framework handle suspend/resume.

# Real-world Scenario

**Tình huống**: SaaS code review agent. 6 tháng sau launch, MAU 10k, cost LLM $80k/tháng — vượt 4x kế hoạch. CFO ép giảm 50% trong 60 ngày.

Diagnose:
- 60% cost từ tenants free-tier (chỉ 5% revenue).
- Cache hit ratio chỉ 20% — system prompt update mỗi deploy, mất cache.
- 30% PR có thay đổi > 2000 lines, agent đọc toàn bộ → token blow up.

Fix tuần 1:
- Free tier: cap 10 PR/tuần (đã có quota nhưng bug, không enforce). Đo: cost giảm 30%.

Fix tuần 2-3:
- System prompt stable hóa, deploy không thay đổi cache key. Cache hit jump lên 75%. Cost giảm thêm 25%.

Fix tuần 4-6:
- PR > 1000 lines: skip noisy files, focus diff hunks. Token usage giảm 40% cho large PR.
- Tiered model: nit-level review dùng Haiku, blocker review dùng Sonnet. 50% query → Haiku → cost giảm tiếp.

Kết quả: cost $80k → $32k (60% giảm). Accuracy giữ nguyên (validated bằng eval set).

Bài học cốt lõi:
- **Đo cost segment** (tier, action type, model) — phẳng số liệu để biết cắt đâu.
- **Prompt cache là free lunch** nếu engineer cách deploy đúng.
- **Tier model** rẻ → đắt dựa task complexity.

# Debug/Troubleshooting

| Triệu chứng | Khả năng do | Cách check | Fix |
|---|---|---|---|
| Cost spike 5x trong 24h | Cache miss, runaway loop, abuse user | Cost ledger by tenant/by hour; cache hit ratio | Identify offending tenant, throttle; fix cache breakpoint |
| Latency p99 > 60s | Provider degraded, retry storm, tool slow | OTel trace breakdown per step | Switch fallback provider; circuit breaker; tool timeout |
| Accuracy drop sau model upgrade | Behavior change subtle | Run eval suite trên model cũ vs mới | Rollback or tune prompt for new model |
| Random agent hangs forever | State not persisted, worker died | Check pending state in DB > X minutes | TTL + cleanup job; idempotent resume |
| Provider rate limit hit thường xuyên | Multiple workers cùng burst | Centralized rate limiter at orchestrator | Token bucket global; queue overflow handling |
| User complaint "agent forgot me" | Memory recall miss, session split | Check session ID continuity, vector recall logs | Fix session stickiness; reindex facts |
| Cascading failure: tool down → agent retry → LLM cost up | No circuit breaker | Tool error rate × LLM call rate correlation | Circuit breaker per tool; fallback action |
| Eval regression: 1 prompt change drop 10% | Prompt subtle interaction | Eval bisect — revert each diff segment | Revert + isolate; add unit test for regression |

# Interview Questions

1. **Design agent system cho 100M user. Đâu là first decision quan trọng nhất?**
   - Routing strategy: stateless workers + stateful orchestrator. Phân biệt session sticky vs random. Quyết định state store (Redis vs DDB) + sharding strategy. Sau đó: rate limit, cost, provider multi-region.

2. **Tenants enterprise burst gấp 10x normal trong 1 giờ — system phản ứng thế nào?**
   - Per-tenant rate limit + queue. Queue overflow: 429 với retry-after hint. Critical path: cap concurrent per tenant, không cap total. Alert ops, không auto-scale infinite (cost risk).

3. **Provider primary down hoàn toàn 30 phút — playbook?**
   - Automatic fallback đã active (multi-provider). Nếu fallback cũng dở → graceful degradation: tool calls không cần LLM (cache hit, deterministic logic). Communication: status page, in-app banner. Post-mortem: review fallback latency.

4. **Em phát hiện 1 tenant chiếm 80% cost. Hành xử thế nào?**
   - Audit: lý do (legitimate use? bug? abuse?). Nếu enterprise → đối thoại scale plan. Nếu free → throttle / pause. Tech: per-tenant cost ceiling enforcement, alert ở 80% budget.

5. **Đổi từ Sonnet sang Haiku cho 50% traffic. Risk gì? Process?**
   - Risk: accuracy drop, model behavior differ (tool calling style, instruction following). Process: shadow traffic (chạy 2 model song song, compare output, không return Haiku output user). Eval trên golden set. Canary: 5% → 20% → 50% theo dõi metric (resolution rate, escalation rate, user satisfaction).

6. **Tại sao prompt cache là first-class citizen ở scale?**
   - Without cache: input cost grow tuyến tính theo history × số turn. Với cache: 90% input cost saving cho phần ổn định. Ở scale $80k/tháng, cache → tiết kiệm $60k. Cần engineer prompt layout để cache stable.

7. **Multi-agent coordination — khi nào dùng và risk nào lớn nhất?**
   - Dùng khi: domain rõ ràng (research vs writer vs publisher), tools > 15, context window tăng quá lớn nếu mono. Risk: orchestration complexity, debugging (distributed agent state), latency tích lũy, cost gấp đôi nếu sub-agent dùng full LLM call.

# Follow-up Questions

- *Tại sao orchestrator stateful nhưng worker stateless?* → State (session, queue) cần consistency, không scale ngang dễ. Worker chỉ làm I/O wait — stateless scale ngang tốt.
- *Workflow engine (Temporal) thay nội bộ state machine, đáng đầu tư khi nào?* → Khi: session dài (>5 min), nhiều retry/timeout case, multi-step async, compliance audit cần. Trade-off: framework lock-in, learning curve.
- *Self-host vs API LLM ở scale lớn?* → API: faster time-to-market, no GPU ops. Self-host: cost giảm ở volume rất lớn (>$200k/tháng), data residency, lower latency. Hybrid: API cho tier cao, self-host model nhỏ cho tier thấp.
- *Cost ngân sách bị phá: ngắt agent ngay hay degrade gracefully?* → Tuỳ tenant tier. Enterprise → degrade (chuyển sang cheap model + alert sales). Free → block + show upgrade CTA.
- *Eval suite scale: 200 case đủ không?* → Tùy đa dạng domain. Rule of thumb: cover representative task type (10+) × variations (10+) = 100-500 case. Stratified sampling. Re-balance khi eval bị fit.
- *On-call rotation cho agent system khác gì on-call backend thường?* → Thêm: model behavior issues (không phải bug code), cost/budget alerts, prompt regression, content policy violation. Cần playbook riêng cho từng class.

# So sánh liên quan

| Cặp so sánh | Khác biệt cốt lõi |
|---|---|
| Multi-agent vs Microservices | Cùng nguyên tắc split-concern. Multi-agent: communication qua LLM-generated. Microservices: API explicit |
| Agent at scale vs ML serving | Agent: stateful conversation, multi-step. ML serving: stateless inference. Memory + tool layer khác biệt lớn |
| Temporal workflow vs Custom state machine | Temporal: durable execution, retry/timeout free. Custom: control sâu hơn, infra ít |
| Token bucket vs Leaky bucket cho rate limit | Token bucket cho phép burst. Leaky bucket smooth ra. LLM thường token bucket per tenant |
| Eval offline vs Online metrics | Offline: golden set, deterministic. Online: real user behavior, biased nhưng truthful. Cả hai cần |
| Prompt versioning vs Model versioning | Prompt = code (git). Model = weights (external). Couple chặt: log cả prompt version + model version trong request metadata |

# Keyword cần nhớ

`orchestrator-worker` · `stateless worker` · `LLM client / pool` · `circuit breaker` · `token bucket` · `cost ledger` · `prompt cache breakpoint` · `tiered model` · `vector store tier (hot/warm/cold)` · `eval harness` · `golden trajectory` · `Temporal / workflow engine` · `OTel tracing` · `graceful degradation` · `tenant isolation` · `idempotency key` · `provider fallback chain`

# Tóm tắt

- Architecture pattern chuẩn: **stateless worker + stateful orchestrator + centralized LLM client + tiered memory store**.
- **Rate limit ở client side**, không tin chỉ provider. Per-tenant + global token bucket.
- **Cost guardrail** real-time, pre-flight budget check + tenant ceiling. Cost ledger source of truth.
- **Prompt cache là first-class** — engineer prompt layout để cache stable, cache hit ratio target >80%.
- **Multi-agent** khi domain rõ + tool > 15. Mono-agent với <7 tool đơn giản hơn.
- **Eval pipeline** chạy CI/nightly, gate merge khi regression.
- **On-call playbook** cover: provider down, cost spike, accuracy drop, hung session. Graceful degradation > hard failure.
- Quyết định lớn ở scale: workflow engine (Temporal) vs custom; managed vs self-host vector DB; single-provider vs multi-provider — không có default đúng, depend on team & business.
