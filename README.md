---
title: Knowledge Base
description: Personal long-term technical knowledge base for learning, review, and interview prep.
version: 1.0.0
---

# knowledge-base

Kho kiến thức kỹ thuật cá nhân, được thiết kế để:

- Học tập và ôn tập dài hạn (nhiều năm).
- Phục vụ phỏng vấn (fresher → senior).
- Mở rộng cho mọi domain: backend, frontend, devops, database, architecture, AI, security...
- Đọc tốt trong Obsidian/GitHub.
- Search nhanh qua tên file, tags, và metadata.
- Dùng được làm dataset cho AI/RAG sau này.

---

## 1. Cấu trúc tổng quan

```txt
knowledge-base/
├── programming/         # Ngôn ngữ lập trình
├── backend/             # Server-side, API, messaging
├── frontend/            # UI, framework client
├── database/            # SQL, NoSQL, modeling
├── architecture/        # Pattern, DDD, microservice
├── system-design/       # Thiết kế hệ thống quy mô lớn
├── devops/              # Docker, K8s, CI/CD, Linux
├── cloud/               # AWS, Azure, GCP, serverless
├── security/            # AppSec, auth, crypto
├── ai/                  # LLM, RAG, ML, agents
├── testing/             # Unit, integration, E2E, TDD
├── soft-skill/          # Giao tiếp, review, mentoring
│
├── roadmap/             # Lộ trình học theo vai trò
├── interview-mode/      # Bộ câu hỏi & flashcard phỏng vấn
├── common-mistakes/     # Lỗi/anti-pattern thường gặp
├── troubleshooting/     # Sổ tay xử lý sự cố
├── cheat-sheet/         # Tóm tắt nhanh tra cứu
├── best-practice/       # Khuyến nghị, chuẩn mực
│
├── .templates/          # Template markdown chuẩn
├── README.md
├── CONTRIBUTING.md
├── NAMING.md
├── METADATA.md
└── LEVELS.md
```

Mỗi domain technical chia tiếp theo công nghệ → theo level:

```txt
programming/
└── csharp/
    ├── fresher/
    ├── middle/
    └── senior/
```

---

## 2. Cách sử dụng

### 2.1. Học một chủ đề mới
1. Vào domain tương ứng (`backend/`, `database/`, ...).
2. Chọn công nghệ → chọn level phù hợp.
3. Đọc theo thứ tự alphabet hoặc theo `roadmap/`.

### 2.2. Ghi chú kiến thức mới
1. Copy template từ [`.templates/concept.md`](.templates/concept.md).
2. Đặt tên file theo [NAMING.md](NAMING.md).
3. Điền metadata frontmatter theo [METADATA.md](METADATA.md).
4. Lưu vào đúng domain/tech/level.

### 2.3. Ôn phỏng vấn
- Dùng `interview-mode/` cho bộ câu hỏi.
- Dùng `cheat-sheet/` để tra nhanh.
- Dùng `common-mistakes/` để tránh bẫy phỏng vấn.

### 2.4. Search
- **Theo tên file**: dùng kebab-case, từ khóa chính ở đầu (`postgres-indexing.md`).
- **Theo tag**: dùng frontmatter `tags`.
- **Theo level**: dùng frontmatter `level` hoặc thư mục.
- Obsidian: `Ctrl+O` mở file, `Ctrl+Shift+F` full-text search.

---

## 3. Naming convention

Xem chi tiết tại [NAMING.md](NAMING.md). Tóm tắt:

| ĐÚNG | SAI |
|---|---|
| `async-await.md` | `bai1.md` |
| `docker-volume.md` | `note.md` |
| `postgres-indexing.md` | `kien-thuc.md` |
| `react-hooks-lifecycle.md` | `react1.md` |

Quy tắc:
- `kebab-case`, tiếng Anh.
- Tên = chủ đề cụ thể, không generic.
- Không số thứ tự (`bai1`, `lesson2`).
- Không dấu tiếng Việt trong filename.

---

## 4. Cách viết markdown

Mỗi file phải có:

1. **Frontmatter** (YAML metadata) — xem [METADATA.md](METADATA.md).
2. **H1 title** duy nhất, trùng với `title` trong frontmatter.
3. **TL;DR** 2-4 dòng tóm tắt.
4. **Nội dung chính** chia heading rõ ràng (H2/H3).
5. **Code block** có chỉ định ngôn ngữ (` ```ts `, ` ```sql `).
6. **References** cuối file: link docs chính thức, bài đọc thêm.

Cấu trúc khuyến nghị:

```markdown
---
<frontmatter>
---

# Tiêu đề

## TL;DR
- ...

## Khái niệm
## Ví dụ
## Best practice
## Pitfalls / Common mistakes
## Interview questions
## References
```

---

## 5. Quy tắc level

Xem chi tiết tại [LEVELS.md](LEVELS.md). Tóm tắt:

| Level | Nội dung |
|---|---|
| **fresher** | Khái niệm nền tảng, syntax, basic usage, "what & how" |
| **middle** | Best practice, performance, debugging, optimization, "why" |
| **senior** | Architecture, trade-off, scaling, internal mechanism, real-world problem |

Một chủ đề có thể xuất hiện ở **cả 3 level**, mỗi level đào sâu hơn.

---

## 6. Metadata chuẩn

Mọi file `.md` (trừ README) phải có frontmatter:

```markdown
---
title: Async Await
level: middle
domain: programming
tech: csharp
tags:
  - csharp
  - async
  - concurrency
difficulty: 3
estimated_time: 10m
status: draft        # draft | review | stable
created: 2026-05-22
updated: 2026-05-22
---
```

Chi tiết: [METADATA.md](METADATA.md).

---

## 7. Contribution guide

Xem [CONTRIBUTING.md](CONTRIBUTING.md). Tóm tắt workflow:

1. Tạo branch `note/<domain>-<topic>` (vd: `note/database-postgres-indexing`).
2. Copy template từ `.templates/`.
3. Điền đầy đủ frontmatter.
4. Self-review: spelling, code chạy được, link không gãy.
5. Commit theo Conventional Commits:
   - `add(database): postgres-indexing.md`
   - `update(csharp): async-await — add cancellation pattern`
   - `fix(devops): broken link in docker-volume`
6. Merge vào `main`.

---

## 8. Roadmap mở rộng

- [ ] Hoàn thiện domain core: `programming`, `database`, `backend`, `devops`.
- [ ] Thêm `mobile/` (React Native, Flutter).
- [ ] Thêm `data-engineering/` (Spark, Kafka pipelines, dbt).
- [ ] Thêm `embedded/` nếu cần.
- [ ] Sinh index tự động từ frontmatter → `INDEX.md`.
- [ ] Script export sang dataset JSONL cho RAG.
- [ ] CI: lint markdown, validate frontmatter schema, check broken link.
- [ ] Tích hợp Obsidian graph view + Dataview queries.
- [ ] Web viewer (MkDocs / Docusaurus) cho public docs subset.

---

## 9. Triết lý

> **Viết một lần. Dùng nhiều năm.**

- Ưu tiên **chất lượng** hơn số lượng.
- Mỗi note phải trả lời được: *"6 tháng sau đọc lại có hiểu không?"*
- Không copy-paste từ internet — viết lại bằng ngôn ngữ của mình.
- Cập nhật khi kiến thức cũ sai/lỗi thời, không xóa lịch sử (dùng git).
