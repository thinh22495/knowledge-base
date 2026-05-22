---
title: architecture — Domain Overview
description: Pattern, paradigm và phương pháp tổ chức codebase ở cấp module/service.
---

# architecture

## Mục đích
Pattern, paradigm và phương pháp tổ chức codebase ở cấp module/service.

## Đối tượng
Mid → senior, kiến trúc sư.

## Chứa kiến thức gì
Design pattern, DDD, microservice, event-driven, clean architecture, CQRS/ES.

## Tổ chức
Mỗi tech con chia theo level:

```
architecture/
└── <tech>/
    ├── fresher/    # khái niệm, cú pháp, basic usage
    ├── middle/     # best practice, performance, debugging
    └── senior/     # architecture, trade-off, internals
```

Xem [LEVELS.md](../LEVELS.md) để biết cách phân loại.

## Quy tắc đóng góp
- Đặt note đúng tech + đúng level.
- Dùng template trong [.templates/](../.templates/).
- Tuân thủ [NAMING.md](../NAMING.md) và [METADATA.md](../METADATA.md).
