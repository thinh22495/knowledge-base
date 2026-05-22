---
title: system-design — Domain Overview
description: Thiết kế hệ thống quy mô lớn: load balancer, sharding, queue, cache layer...
---

# system-design

## Mục đích
Thiết kế hệ thống quy mô lớn: load balancer, sharding, queue, cache layer...

## Đối tượng
Senior, người chuẩn bị phỏng vấn system design.

## Chứa kiến thức gì
Fundamentals, case studies (Twitter, Uber...), scaling pattern, capacity planning.

## Tổ chức
Mỗi tech con chia theo level:

```
system-design/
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
