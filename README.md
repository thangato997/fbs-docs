# FBS-WEB Shared Documentation (`thangato997/fbs-docs`)

Kho tài liệu dùng chung cho cả 2 repository **Backend** (`thangato997/fbs-backend`) và **Frontend** (`thangato997/fbs-frontend`).

- **GitHub Project:** [Flight Booking System — Board](https://github.com/users/thangato997/projects/1/views/3)
- **Figma UI/UX:** [FBS-WEB Design System & Screens](https://www.figma.com/design/emtKwT5vAGs9UcCxC5DgJS/FBS-WEB-Flight-Booking-System-%E2%80%94-UI-UX--Vexere-Design-System-?m=auto&t=j2mGiuuXKrBwI1Lg-1)

---

## Mục lục Tài liệu

| Tài liệu | Nội dung | Dùng khi |
| :--- | :--- | :--- |
| [`srs-fbs-web.docx`](./srs-fbs-web.docx) | Đặc tả nghiệp vụ & yêu cầu phần mềm (SRS v1.0) | Tra cứu FR-01..37, BR-01..15, UC-01..03, NFR |
| [`database-design.md`](./database-design.md) | PostgreSQL 16 DDL (17 bảng) & JPA Entities | Làm `BE-02`, migration, kiểm tra cột & index |
| [`openapi.yaml`](./openapi.yaml) | OpenAPI 3.0.3 Contract (44 path, 92 schema) | **Contract-first**: sinh TS types, MSW mock, Swagger |
| [`wireframe-spec.md`](./wireframe-spec.md) | Luồng màn hình, input, validation (SCR-01..13, ADM-02..08) | Code UI & client-side validation |

---

## Cách dùng ở Local với AI

### Cách 1: Gắn làm Git Submodule vào `fbs-backend` và `fbs-frontend`
Chạy 1 lần trong mỗi repo (`fbs-backend` và `fbs-frontend`):
```bash
git submodule add https://github.com/thangato997/fbs-docs.git docs
git commit -m "docs: add fbs-docs submodule"
```
Khi clone mới repo code, dùng:
```bash
git clone --recurse-submodules https://github.com/thangato997/fbs-backend.git
```
Khi `fbs-docs` có cập nhật mới (ví dụ sửa `openapi.yaml`):
```bash
git submodule update --remote docs
```

### Cách 2: Clone song song cùng thư mục cha
```text
workspace/
├── fbs-backend/
├── fbs-frontend/
└── fbs-docs/
```

---

## Cách Reference vào Ticket / PR trên GitHub
- Link trực tiếp file hoặc dòng cụ thể trong issue/PR ở bất kỳ repo nào:
  - `https://github.com/thangato997/fbs-docs/blob/main/openapi.yaml`
  - `https://github.com/thangato997/fbs-docs/blob/main/database-design.md`
  - `https://github.com/thangato997/fbs-docs/blob/main/wireframe-spec.md`
- Link chéo giữa 2 repo code trong issue: `thangato997/fbs-backend#2` hoặc `thangato997/fbs-frontend#9`.
