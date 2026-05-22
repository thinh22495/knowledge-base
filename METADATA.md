---
title: Metadata Schema
description: Frontmatter schema for all markdown notes in the knowledge base.
---

# Metadata Schema

Mọi file `.md` chứa kiến thức (trừ `README.md`, `CONTRIBUTING.md`, các meta-doc) **phải có** frontmatter YAML ở đầu file.

## 1. Full schema

```yaml
---
title: Async Await                # required, human-readable, trùng H1
level: middle                     # required, enum: fresher | middle | senior
domain: programming               # required, tên thư mục domain
tech: csharp                      # optional, tên thư mục tech (nếu áp dụng)
tags:                             # required, ít nhất 1 tag
  - csharp
  - async
  - concurrency
difficulty: 3                     # required, 1..5
estimated_time: 10m               # required, dạng "Nm" hoặc "Nh"
status: draft                     # required, enum: draft | review | stable
created: 2026-05-22               # required, ISO date
updated: 2026-05-22               # required, ISO date
source:                           # optional, link tham khảo gốc
  - https://learn.microsoft.com/...
related:                          # optional, link tới note khác
  - "[[task-vs-thread]]"
  - "[[cancellation-token]]"
interview: true                   # optional, đánh dấu là câu hỏi phỏng vấn hay gặp
deprecated: false                 # optional, đánh dấu kiến thức đã lỗi thời
---
```

## 2. Field rules

| Field | Type | Bắt buộc | Ghi chú |
|---|---|---|---|
| `title` | string | ✅ | Trùng với H1 đầu file. |
| `level` | enum | ✅ | `fresher` / `middle` / `senior`. |
| `domain` | string | ✅ | Tên folder domain. |
| `tech` | string | ❌ | Bỏ trống nếu note thuộc về domain chung. |
| `tags` | string[] | ✅ | ≥ 1 tag, kebab-case. |
| `difficulty` | int 1–5 | ✅ | 1 = trivial, 5 = expert. |
| `estimated_time` | string | ✅ | `5m`, `15m`, `1h`, `2h`. |
| `status` | enum | ✅ | `outline` (chỉ có headings), `draft` (đã viết nội dung), `review` (cần đọc lại), `stable` (chốt). |
| `created` | date | ✅ | Không đổi sau khi tạo. |
| `updated` | date | ✅ | Cập nhật mỗi lần edit nội dung. |
| `source` | string[] | ❌ | Link tham khảo. |
| `related` | string[] | ❌ | Obsidian wiki-link `[[note-name]]`. |
| `interview` | bool | ❌ | Mặc định `false`. |
| `deprecated` | bool | ❌ | Mặc định `false`. |

## 3. Difficulty rubric

| Score | Mô tả |
|---|---|
| 1 | Khái niệm hiển nhiên, đọc 1 lần nhớ. |
| 2 | Cần ví dụ để hiểu, nhưng không phức tạp. |
| 3 | Yêu cầu hiểu bối cảnh, có nhiều biến thể. |
| 4 | Liên quan internals/trade-off, dễ sai khi áp dụng. |
| 5 | Chỉ thấm khi va chạm production, nhiều layer kiến thức. |

## 4. Estimated time rubric

Thời gian để **đọc và hiểu** (không phải để thực hành):

| Khoảng | Loại nội dung |
|---|---|
| `5m` | Quick concept, cheat-sheet. |
| `10m` | Khái niệm + ví dụ ngắn. |
| `20m` | Đào sâu, nhiều ví dụ. |
| `45m` | Architecture, case study. |
| `1h+` | Deep-dive internals, long-form. |

## 5. Status lifecycle

```
outline → draft → review → stable
                             ↓
                        deprecated
```

- `outline`: chỉ có frontmatter + headings + TODO, chưa có nội dung.
- `draft`: vừa viết, có thể sai/thiếu.
- `review`: đã xong nội dung, cần đọc lại sau 1 tuần.
- `stable`: chính xác, đầy đủ, có thể dùng để dạy/phỏng vấn.
- `deprecated`: kiến thức lỗi thời (giữ lại để tra cứu, không xóa).
