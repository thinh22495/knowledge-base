---
title: Level Rules
description: Quy tắc phân loại nội dung theo level fresher / middle / senior.
---

# Level Rules

Mỗi note phải được gán đúng level. Cùng một chủ đề (vd: *transaction*) có thể tồn tại ở cả 3 level — mỗi bản đào sâu hơn.

---

## 1. Fresher

**Mục tiêu**: Biết nó là gì, cú pháp ra sao, dùng cơ bản thế nào.

Nội dung điển hình:
- Định nghĩa, khái niệm nền tảng.
- Cú pháp (syntax) cơ bản.
- Ví dụ "hello world".
- Khi nào dùng (basic usage).
- Thuật ngữ chuẩn (terminology).

Câu hỏi trả lời được:
- *"X là gì?"*
- *"Viết X cơ bản như thế nào?"*
- *"X dùng để làm gì?"*

**Không** cần có:
- Phân tích performance.
- So sánh trade-off.
- Internals.

Ví dụ:
- `programming/csharp/fresher/async-await.md` — `async`/`await` là gì, viết method async ra sao.
- `database/postgresql/fresher/select-basics.md` — cú pháp `SELECT`, `WHERE`, `JOIN`.

---

## 2. Middle

**Mục tiêu**: Biết dùng đúng, viết hiệu quả, debug được, biết khi nào KHÔNG dùng.

Nội dung điển hình:
- Best practice & idiom.
- Performance considerations.
- Debugging & troubleshooting.
- Optimization patterns.
- Common pitfalls / gotchas.
- So sánh giữa các cách làm.

Câu hỏi trả lời được:
- *"Cách nào tối ưu hơn? Tại sao?"*
- *"Lỗi này do đâu? Fix sao?"*
- *"Khi nào dùng X, khi nào dùng Y?"*

Ví dụ:
- `programming/csharp/middle/async-await.md` — `ConfigureAwait(false)`, sync-over-async trap, deadlock, exception handling.
- `database/postgresql/middle/postgres-indexing.md` — B-tree vs GIN, partial index, khi nào index làm chậm.

---

## 3. Senior

**Mục tiêu**: Hiểu hệ thống, hiểu trade-off, thiết kế được giải pháp ở scale lớn.

Nội dung điển hình:
- Architecture-level decisions.
- Trade-off analysis (CAP, latency vs throughput, consistency models...).
- Scaling patterns.
- Internal mechanism (cách runtime/DB/network hoạt động bên dưới).
- Real-world problem & post-mortem.
- Migration & evolution strategy.

Câu hỏi trả lời được:
- *"Thiết kế cho 10M users thì thay đổi gì?"*
- *"Trade-off khi chọn X vs Y ở scale này?"*
- *"Bên dưới X hoạt động ra sao? Tại sao lại như vậy?"*
- *"Gặp incident kiểu này, root cause ở đâu?"*

Ví dụ:
- `programming/csharp/senior/async-await.md` — state machine generation, SynchronizationContext deep-dive, ThreadPool starvation, perf trade-off với `ValueTask`.
- `database/postgresql/senior/postgres-indexing.md` — internals B-tree page split, MVCC ảnh hưởng index, index bloat, HOT update, write amplification.

---

## 4. Quy tắc viết cross-level

- Mỗi level **không lặp lại** nội dung level dưới — giả định người đọc đã biết.
- Đầu file level cao **link ngược** về level dưới qua `related:` frontmatter.
- Một chủ đề có thể tách thành nhiều file nếu quá dài, đặt tên `<topic>-<aspect>.md`:
  - `async-await-internals.md`
  - `async-await-deadlock.md`

---

## 5. Quyết định nhanh khi không chắc

Hỏi: *"Người đọc cần biết trước gì để hiểu file này?"*

- Không cần biết gì → **fresher**.
- Cần biết cú pháp + ví dụ → **middle**.
- Cần kinh nghiệm production + nhiều khái niệm liên quan → **senior**.
