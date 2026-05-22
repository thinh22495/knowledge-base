---
title: Contributing Guide
description: How to add and maintain notes in the knowledge base.
---

# Contributing Guide

## 1. Trước khi viết

- Đã có note tương tự chưa? Search `tags` + tên file.
- Chủ đề thuộc level nào? Xem [LEVELS.md](LEVELS.md).
- Đúng domain nào? Xem cây thư mục trong [README.md](README.md).

## 2. Workflow

```
1. Tạo branch:        note/<domain>-<topic>
2. Copy template:     .templates/<type>.md
3. Đặt tên file:      kebab-case, cụ thể         (NAMING.md)
4. Điền frontmatter:  full schema                (METADATA.md)
5. Viết nội dung:     theo cấu trúc template
6. Self-review:       checklist bên dưới
7. Commit:            Conventional Commits
8. Merge main
```

## 3. Self-review checklist

Trước khi merge:

- [ ] Frontmatter đầy đủ field bắt buộc.
- [ ] `title` trong frontmatter trùng H1.
- [ ] Level đúng theo [LEVELS.md](LEVELS.md).
- [ ] Code block có chỉ định ngôn ngữ.
- [ ] Code chạy được (đã test).
- [ ] Không link gãy.
- [ ] Không sai chính tả tên tech (`PostgreSQL` không `Postgres SQL`).
- [ ] Có ít nhất 1 mục **References** ở cuối.
- [ ] Nếu thay nội dung file cũ → update `updated:` date.
- [ ] `status` set đúng: `draft` khi mới viết, không nhảy thẳng `stable`.

## 4. Quy tắc edit note cũ

- **Sửa typo / format**: không cần đổi `status`, đổi `updated`.
- **Sửa nội dung kỹ thuật**: hạ `status` về `review`, đổi `updated`.
- **Kiến thức lỗi thời**: set `deprecated: true`, viết note mới thay thế, thêm link.
- **KHÔNG xóa** file cũ — git giữ lịch sử.

## 5. Quy tắc về AI-generated content

- Có thể dùng AI để **outline** hoặc **kiểm tra**.
- **Không** copy-paste output AI làm note.
- Viết lại bằng ngôn ngữ của mình để thực sự hiểu.
- Nếu lấy ý từ AI: ghi `source: - "ai-assisted"` trong frontmatter.

## 6. Conventional Commits

```
add(<domain>): <topic>                 # thêm note mới
update(<domain>): <topic> — <what>     # cập nhật nội dung
fix(<domain>): <topic> — <what>        # sửa lỗi/typo
refactor(<scope>): <what>              # đổi cấu trúc
docs(meta): <what>                     # đổi README/NAMING/...
chore: <what>                          # template, script, config
```

## 7. Khi nào tạo folder mới

Tạo folder tech mới khi:
- Có ≥ 3 note cùng tech.
- Tech đó là một entity riêng biệt (không phải sub-feature).

Không tạo folder cho:
- Một note duy nhất.
- Concept thuộc về tech sẵn có.

## 8. Khi nào tạo domain mới

Cân nhắc kỹ. Domain mới chỉ tạo khi:
- Không fit bất kỳ domain hiện có.
- Dự kiến có ≥ 10 note trong 6 tháng tới.
- Đã thảo luận và update [README.md](README.md) roadmap.
