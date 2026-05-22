---
title: Naming Convention
description: Rules for naming files, folders, and tags in the knowledge base.
---

# Naming Convention

## 1. File naming

### Quy tắc
- **kebab-case**: chữ thường, gạch ngang.
- **Tiếng Anh** cho tên kỹ thuật.
- **Cụ thể**, mô tả đúng nội dung file.
- **Tiền tố topic** ở đầu khi cần phân biệt (`postgres-indexing.md`, `mysql-indexing.md`).
- Đuôi: `.md`.

### Đúng

```
async-await.md
docker-volume.md
postgres-indexing.md
react-hooks-lifecycle.md
kafka-consumer-group.md
solid-principles.md
jwt-vs-session.md
big-o-notation.md
clean-architecture-overview.md
```

### Sai

```
bai1.md
note.md
kien-thuc.md
react1.md
hoc-docker.md
test.md
new.md
untitled.md
```

### Khi tên có khả năng trùng giữa các tech
Thêm tiền tố tech:

```
postgres-transaction.md
mysql-transaction.md
mongodb-transaction.md
```

### Khi note là so sánh
Dùng `vs`:

```
jwt-vs-session.md
sql-vs-nosql.md
rest-vs-grpc.md
```

### Khi note là cheat-sheet
Đặt trong `cheat-sheet/` với suffix `-cheatsheet`:

```
cheat-sheet/git-cheatsheet.md
cheat-sheet/docker-cheatsheet.md
```

---

## 2. Folder naming

- **kebab-case**, chữ thường.
- Số ít cho công nghệ (`docker/`, không `dockers/`).
- Tên chính thức của tech (`postgresql/` không `postgre/`).
- Không viết tắt khó hiểu (`k8s/` chấp nhận vì là chuẩn chung).

---

## 3. Tag naming (trong frontmatter)

- kebab-case.
- Tiếng Anh.
- Số ít: `pattern` không `patterns`.
- Dùng tag tech + tag concept:

```yaml
tags:
  - csharp
  - async
  - concurrency
  - performance
```

### Bộ tag chuẩn (mở rộng dần)
- Tech: `csharp`, `typescript`, `react`, `postgres`, `docker`, `kubernetes`...
- Concept: `async`, `caching`, `indexing`, `transaction`, `auth`, `pattern`...
- Skill: `performance`, `debugging`, `optimization`, `architecture`, `trade-off`...
- Meta: `interview`, `cheat-sheet`, `pitfall`, `gotcha`.

---

## 4. Branch & commit naming

### Branch
```
note/<domain>-<topic>
fix/<domain>-<topic>
refactor/<domain>-<topic>
```

Ví dụ:
```
note/database-postgres-indexing
fix/csharp-async-await-typo
```

### Commit (Conventional Commits)
```
add(<domain>): <file-or-topic>
update(<domain>): <file> — <what changed>
fix(<domain>): <file> — <what fixed>
refactor(<domain>): <scope>
docs(meta): update README / NAMING / etc.
```

Ví dụ:
```
add(database): postgres-indexing.md
update(csharp): async-await — add cancellation pattern
fix(devops): broken link in docker-volume
docs(meta): clarify level rule for senior
```
