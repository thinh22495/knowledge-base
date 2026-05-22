---
title: devops — Domain Overview
description: Operations: container, orchestration, CI/CD, Linux, networking, observability.
---

# devops

## Mục đích
Operations: container, orchestration, CI/CD, Linux, networking, observability.

## Đối tượng
DevOps, SRE, backend cần deploy.

## Chứa kiến thức gì
Docker, Kubernetes, CI/CD, Linux, networking, monitoring/logging, IaC.

## Tổ chức
Mỗi tech con chia theo level:

```
devops/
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
