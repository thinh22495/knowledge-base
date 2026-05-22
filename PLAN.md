---
title: Generation Plan
description: Kế hoạch sinh full content cho 863 outline còn lại. File này tự đủ để một chat session mới (cold start) tiếp tục công việc.
version: 1.0
created: 2026-05-22
updated: 2026-05-22
---

# Kế hoạch sinh content cho knowledge-base

> **Dành cho Claude session mới đọc file này lần đầu**: đọc hết Section 1-5 trước khi bắt đầu. Section 5 là prompt sinh — copy đúng nguyên văn. Section 6 là workflow chạy mỗi session.

---

## 1. Bối cảnh

`d:\Code\knowledge-base` là một kho kiến thức kỹ thuật cá nhân. Cấu trúc đã hoàn chỉnh:

- **12 domain** (ai, architecture, backend, cloud, database, devops, frontend, programming, security, soft-skill, system-design, testing).
- **~84 tech-folder** × 3 level (fresher/middle/senior) = ~252 leaf folder.
- **864 file `.md`** đã được tạo: 1 file có nội dung đầy đủ (sample), 863 file còn lại là **outline**.

Mỗi outline gồm: frontmatter + 1 dòng `> Scope:` đặc tả phạm vi + 17 H1 sections với `> TODO:` gợi ý mỗi section.

**Nhiệm vụ**: convert từng outline → full content theo prompt ở Section 5, mỗi lần qua 1 session chat đến khi hết context, lưu lại tiến độ, session sau tiếp tục.

---

## 2. Trạng thái hiện tại

Trạng thái sống được track qua frontmatter `status:` trong từng file:

| Status | Ý nghĩa | Số file (snapshot 2026-05-22) |
|---|---|---|
| `outline` | Chỉ có khung + TODO | 863 |
| `draft` | Đã viết đầy đủ nội dung | 1 |
| `review` | Đã viết, cần đọc lại | 0 |
| `stable` | Đã chốt | 0 |

File đã viết xong làm reference chuẩn chất lượng: [ai/agents/fresher/agent-fundamentals.md](ai/agents/fresher/agent-fundamentals.md).

Để biết file nào còn cần xử lý → chạy lệnh PowerShell ở Section 6.2 (đếm/tìm file `status: outline`).

---

## 3. Tài liệu nền cần đọc trước khi sinh

Đọc theo thứ tự (mỗi file ngắn):

1. [README.md](README.md) — tổng quan project.
2. [LEVELS.md](LEVELS.md) — phân biệt fresher / middle / senior. **Quan trọng nhất** vì depth phải đúng level.
3. [METADATA.md](METADATA.md) — schema frontmatter, đặc biệt `status` lifecycle.
4. [NAMING.md](NAMING.md) — quy ước đặt tên (đã tuân thủ sẵn).
5. [CONTRIBUTING.md](CONTRIBUTING.md) — workflow chung.
6. [ai/agents/fresher/agent-fundamentals.md](ai/agents/fresher/agent-fundamentals.md) — **mẫu chất lượng chuẩn**, viết các file mới phải đạt chất lượng tương đương.

---

## 4. Quy tắc bất biến

- **Tiếng Việt** technical, không lý thuyết suông, không filler, không marketing.
- **17 H1 sections** đúng thứ tự ở Section 5. Không bỏ section nào kể cả khi không áp dụng — nếu không áp dụng thì viết 1-2 dòng giải thích vì sao không áp dụng.
- **Code block** phải có ngôn ngữ (` ```ts `, ` ```sql `).
- **Frontmatter giữ nguyên** mọi field (title/level/domain/technology/tags/difficulty/estimated_time/created), chỉ đổi:
  - `status: outline` → `status: draft`
  - `updated: <today>`
- **Giữ block `> **Scope**:`** ngay sau frontmatter (nó là chỉ đạo nội dung).
- **Đọc Scope của outline** để định hướng — không bịa nội dung khác Scope.
- **Level depth bắt buộc** (xem [LEVELS.md](LEVELS.md)):
  - `fresher`: khái niệm, syntax, basic usage. KHÔNG đào internals.
  - `middle`: best practice, perf, debugging, pitfall. CÓ trade-off ngắn.
  - `senior`: trade-off sâu, internals, scaling, real-world incident, architecture.
- **Mọi domain phải áp dụng rule chéo phù hợp**:
  - DB → phải nói index/execution plan/lock/transaction/perf.
  - Backend → phải nói scalability/thread/async/memory/throughput.
  - DevOps → phải nói deployment/rollback/monitoring/CI-CD/logging.
- **Interview Questions phải giống phỏng vấn thật** — có tình huống, edge case, why, trade-off. KHÔNG hỏi định nghĩa thuần.
- **Follow-up Questions** đào sâu: *"Tại sao?", "Scale lớn thì sao?", "Khi nào không nên dùng?", "Có alternative nào?"*.
- **Không xóa file**, không đổi tên, không sửa cấu trúc thư mục.

---

## 5. Generation Prompt (NGUYÊN VĂN — copy y nguyên)

> Khi sinh một file outline → full content, dùng template prompt sau. Thay 4 biến trong ngoặc nhọn bằng giá trị lấy từ frontmatter của file outline đó.

```
Bạn là Senior Software Engineer và Technical Mentor.

Hãy tạo nội dung markdown chất lượng cao cho knowledge-base kỹ thuật.

# Thông tin đầu vào

Chủ đề: {TOPIC}
Level: {LEVEL}
Domain: {DOMAIN}
Ngôn ngữ/Công nghệ: {TECHNOLOGY}

# Mục tiêu

Tạo tài liệu:
* dễ hiểu
* thực tế
* phục vụ phỏng vấn
* phục vụ ôn tập
* có chiều sâu kỹ thuật
* production-oriented

# Output format bắt buộc

(giữ frontmatter gốc, chỉ đổi status: outline → draft và cập nhật updated)

---
title: ...
level: ...
domain: ...
technology: ...
tags: ...
difficulty: ...
estimated_time: ...
status: draft
created: ...
updated: <today>
---

> **Scope**: <giữ nguyên dòng Scope của outline>

# Tổng quan

# Khái niệm

# Giải thích dễ hiểu

# Khi nào sử dụng

# Cách hoạt động

# Ví dụ cơ bản

# Ví dụ thực tế

# Best Practice

# Sai lầm phổ biến

# Performance Notes

# Trade-off

# Internal Mechanism

# Real-world Scenario

# Debug/Troubleshooting

# Interview Questions

# Follow-up Questions

# So sánh liên quan

# Keyword cần nhớ

# Tóm tắt

# Quy tắc cực kỳ quan trọng

## 1. Không viết kiểu sách giáo khoa
Phải: thực tế, ngắn gọn, dễ hiểu, có chiều sâu.

## 2. Luôn có ví dụ code nếu phù hợp
Code phải: clean, production-style, đúng best practice.

## 3. Với level senior — phải thêm:
trade-off, scaling, bottleneck, architecture, concurrency, memory/performance, real production issue.

## 4. Phải có:
lỗi thường gặp, anti-pattern, debugging guide.

## 5. Không viết lý thuyết suông — phải giải thích:
tại sao, vấn đề thực tế, hậu quả nếu dùng sai.

## 6. Nếu liên quan database — phải nói về:
index, execution plan, lock, transaction, performance.

## 7. Nếu liên quan backend — phải nói về:
scalability, thread, async, memory, throughput.

## 8. Nếu liên quan DevOps — phải nói về:
deployment, rollback, monitoring, CI/CD, logging.

## 9. Interview Questions phải giống phỏng vấn thật
Không hỏi quá lý thuyết. Phải có: tình huống, edge case, why, trade-off.

## 10. Follow-up Questions phải đào sâu
Ví dụ: "Tại sao?", "Nếu scale lớn thì sao?", "Khi nào không nên dùng?", "Có alternative nào?".

# Yêu cầu văn phong

Viết bằng tiếng Việt, technical, rõ ràng, không lan man, không marketing, không filler, tập trung thực chiến.

# Mục tiêu cuối cùng

Tài liệu phải đủ tốt để: ôn phỏng vấn, training team, làm internal wiki, dùng cho AI RAG, đọc lại sau nhiều năm vẫn có giá trị.
```

**Tham khảo độ dài và chất lượng**: file mẫu `ai/agents/fresher/agent-fundamentals.md` (~280 dòng).

---

## 6. Workflow mỗi session

### 6.1. Khởi tạo session
1. Đọc file PLAN.md (file này).
2. Đọc nhanh các file ở Section 3 nếu chưa thuộc.
3. Liếc file mẫu `ai/agents/fresher/agent-fundamentals.md` để nhớ chuẩn chất lượng.

### 6.2. Tìm file outline kế tiếp
Chạy PowerShell command sau để liệt kê các file `status: outline` còn lại (theo thứ tự alphabet ổn định):

```powershell
Get-ChildItem "d:\Code\knowledge-base" -Recurse -File -Filter *.md |
  Where-Object { Select-String -Path $_.FullName -Pattern '^status: outline$' -Quiet } |
  Sort-Object FullName |
  Select-Object -First 20 |
  ForEach-Object { $_.FullName }
```

Đếm còn lại:

```powershell
(Get-ChildItem "d:\Code\knowledge-base" -Recurse -File -Filter *.md |
  Where-Object { Select-String -Path $_.FullName -Pattern '^status: outline$' -Quiet }).Count
```

### 6.3. Sinh từng file
Cho **mỗi** file outline (chọn file đầu trong danh sách trả về):

1. Đọc outline → lấy: `title`, `level`, `domain`, `technology`, `tags`, `Scope`.
2. Map vào biến của Generation Prompt (Section 5):
   - `{TOPIC}` = `title`
   - `{LEVEL}` = `level`
   - `{DOMAIN}` = `domain`
   - `{TECHNOLOGY}` = `technology`
3. Viết content theo prompt, đạt chuẩn ~200-400 dòng tùy chủ đề.
4. **Ghi đè file gốc** (cùng path) với:
   - Frontmatter giữ nguyên, chỉ đổi:
     - `status: outline` → `status: draft`
     - `updated: <today ISO>`
   - Xóa các `> TODO:` placeholder.
   - Giữ `> **Scope**:` block.
5. Sau khi ghi xong, xác nhận chuyển status trong file.

### 6.4. Nhịp độ
- Mỗi session khuyến nghị 5-10 file (tùy độ dài).
- Khi cảm thấy còn ít context: **dừng**, ghi log vào Section 8 (file này) số lượng file đã làm trong session + file dừng cuối, rồi end turn.

### 6.5. Kết thúc session
1. Update Section 7 (Progress) và Section 8 (Session log) trong file này.
2. Báo cho user:
   - Số file đã làm trong session.
   - File cuối cùng đã làm.
   - Số outline còn lại (chạy command đếm ở 6.2).

---

## 7. Progress

Tick ✅ khi domain hoàn tất (mọi file trong domain đã ở `status >= draft`).

- [ ] `ai/` (69 files — 1 đã xong)
- [ ] `architecture/` (69 files)
- [ ] `backend/` (97 files)
- [ ] `cloud/` (38 files)
- [ ] `database/` (100 files)
- [ ] `devops/` (102 files)
- [ ] `frontend/` (101 files)
- [ ] `programming/` (105 files)
- [ ] `security/` (60 files)
- [ ] `soft-skill/` (36 files)
- [ ] `system-design/` (49 files)
- [ ] `testing/` (38 files)

**Total**: 864 file (863 outline + 1 draft đã có).

> Granular checklist không cần thiết — frontmatter `status:` là source of truth. Dùng PowerShell ở 6.2 để liệt kê chính xác.

---

## 8. Session log

> Mỗi session sau khi xong, append 1 dòng dưới đây. Format: `YYYY-MM-DD | files_done | last_file | remaining`.

| Date | Done | Last file | Remaining |
|---|---|---|---|
| 2026-05-22 | 1 (manual demo) | `ai/agents/fresher/agent-fundamentals.md` | 863 |
| 2026-05-22 | 7 | `ai/agents/senior/agent-architecture-at-scale.md` | 856 |
|  |  |  |  |

---

## 9. Câu hỏi thường gặp

**Q: Có cần Read tất cả 6 file ở Section 3 mỗi session không?**
A: Lần đầu trong chat session thì có. Nội dung ngắn, đọc 1 lần dùng cả session.

**Q: Nếu Scope của outline quá hẹp / quá rộng so với 17 sections thì sao?**
A: Vẫn giữ đủ 17 section. Section nào không áp dụng → viết 1-2 dòng giải thích vì sao không áp dụng (vd: *"Performance Notes — chủ đề này không có aspect performance đáng kể; depth/scope ở mức conceptual."*).

**Q: Cần test code snippet không?**
A: Không bắt buộc chạy, nhưng phải syntactically valid và production-style. Không đặt biến `foo`/`bar`, dùng tên có ý nghĩa.

**Q: Có được gộp nhiều file thành 1 PR/commit không?**
A: Được. Commit theo Conventional Commits, vd: `update(database): postgres-indexing — draft full content`.

**Q: Nếu phát hiện outline sai (sai level, sai tags) khi sinh thì sao?**
A: Sửa cả frontmatter cho đúng + ghi note trong commit message. Nhưng không đổi `title` hay path file.

**Q: Có nên sinh song song nhiều file để tăng tốc?**
A: Không cần thiết. Tuần tự + chất lượng > song song + lỗi format. Tool calls có thể batch khi đọc nhiều outline cùng lúc, nhưng viết Write nên tuần tự để dễ debug.

---

## 10. Tham khảo lệnh hữu dụng

```powershell
# Tìm 1 file outline kế tiếp (đầu alphabet)
Get-ChildItem "d:\Code\knowledge-base" -Recurse -File -Filter *.md |
  Where-Object { Select-String -Path $_.FullName -Pattern '^status: outline$' -Quiet } |
  Sort-Object FullName | Select-Object -First 1 -ExpandProperty FullName

# Đếm outline còn lại theo domain
@("ai","architecture","backend","cloud","database","devops","frontend","programming","security","soft-skill","system-design","testing") |
  ForEach-Object {
    $d = $_
    $n = (Get-ChildItem "d:\Code\knowledge-base\$d" -Recurse -File -Filter *.md |
      Where-Object { Select-String -Path $_.FullName -Pattern '^status: outline$' -Quiet }).Count
    "{0,-15} {1}" -f $d, $n
  }

# Đếm tổng outline còn lại
(Get-ChildItem "d:\Code\knowledge-base" -Recurse -File -Filter *.md |
  Where-Object { Select-String -Path $_.FullName -Pattern '^status: outline$' -Quiet }).Count

# Đếm draft (đã hoàn thành)
(Get-ChildItem "d:\Code\knowledge-base" -Recurse -File -Filter *.md |
  Where-Object { Select-String -Path $_.FullName -Pattern '^status: draft$' -Quiet }).Count
```

---

## 11. Hướng dẫn cho user (khi mở chat mới)

Câu lệnh khởi động đề xuất:

> *"Đọc PLAN.md trong d:\Code\knowledge-base, sau đó tiếp tục sinh full content cho các file còn ở status: outline theo workflow Section 6. Làm 5-10 file rồi báo lại."*

Hoặc cụ thể hơn:

> *"Đọc PLAN.md. Sinh content cho 10 outline tiếp theo trong domain `database/postgresql/`."*

Hoặc theo lựa chọn ưu tiên:

> *"Đọc PLAN.md. Ưu tiên domain `backend/` và `database/` — sinh 5 file mỗi domain rồi dừng."*
