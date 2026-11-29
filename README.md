# FBS-WEB Shared Documentation (`thangato997/fbs-docs`)

Kho tài liệu dùng chung cho cả 2 repository **Backend** (`thangato997/fbs-backend`) và **Frontend** (`thangato997/fbs-frontend`).

- **GitHub Project:** [Flight Booking System — Board](https://github.com/users/thangato997/projects/1/views/3)
- **Figma UI/UX:** [FBS-WEB Design System & Screens](https://www.figma.com/design/emtKwT5vAGs9UcCxC5DgJS/FBS-WEB-Flight-Booking-System-%E2%80%94-UI-UX--Vexere-Design-System-?m=auto&t=j2mGiuuXKrBwI1Lg-1)

---

## Mục lục Tài liệu

### Module 1 — Khai thác & Phân tích Yêu cầu
| Tài liệu | Nội dung | Dùng khi |
| :--- | :--- | :--- |
| [`user-interview.md`](./user-interview.md) | Kế hoạch phỏng vấn, 5 User Personas & Tổng hợp Insights → BR/FR | Hiểu bối cảnh người dùng, pain points & động lực tính năng |
| [`brd.md`](./brd.md) | Tài liệu Yêu cầu Nghiệp vụ (KPI/OKR, As-Is/To-Be, RACI, Pricing, Risks, Roadmap) | Căn chỉnh mục tiêu kinh doanh, phạm vi MVP & quy tắc thương mại |
| [`io-flow.md`](./io-flow.md) | Luồng Input – Process – Output & sơ đồ DFD (Mermaid) cho 6 phân hệ | Đối chiếu đầu vào, validation, xử lý backend/tích hợp & đầu ra |
| [`crud-matrix.md`](./crud-matrix.md) | Ma trận CRUD (17 bảng DB × 5 vai trò RBAC × 51 API operations) | Kiểm tra phân quyền dữ liệu, quy tắc xóa mềm & append-only |

### Module 2 — Tài liệu Chuẩn nghề (BA / SA)
| Tài liệu | Nội dung | Dùng khi |
| :--- | :--- | :--- |
| [`uml-diagrams.md`](./uml-diagrams.md) | Bộ biểu đồ UML (Use Case, Activity, Sequence, State 13 trạng thái, Class, Deployment) | Thiết kế kiến trúc, luồng tuần tự & vòng đời trạng thái |
| [`erd.md`](./erd.md) | Biểu đồ ERD (Mermaid) tổng thể 17 bảng, 5 phân hệ chi tiết & Data Dictionary | Tra cứu quan hệ FK, cardinality, index & chuẩn JSONB |
| [`use-cases.md`](./use-cases.md) | Đặc tả chi tiết 14 Use Cases (`UC-01`..`UC-14`, phủ 100% `FR-01`..`FR-37`) | Thiết kế test case (QA/UAT) & rà soát luồng chính/thay thế/ngoại lệ |
| [`srs.md`](./srs.md) / [`srs-fbs-web.docx`](./srs-fbs-web.docx) | Đặc tả nghiệp vụ & yêu cầu phần mềm (SRS v1.0 — bản Markdown & bản Word gốc) | Tra cứu FR-01..37, BR-01..15, NFR-01..05, RTM |
| [`wireframe-spec.md`](./wireframe-spec.md) & [Figma UI/UX](https://www.figma.com/design/emtKwT5vAGs9UcCxC5DgJS/FBS-WEB-Flight-Booking-System-%E2%80%94-UI-UX--Vexere-Design-System-?m=auto&t=j2mGiuuXKrBwI1Lg-1) | Luồng màn hình, input, validation (`SCR-01`..`13`, `ADM-02`..`08`) & thiết kế UI | Code giao diện UI & client-side validation |

### Tài liệu Thiết kế Kỹ thuật (Engineering Specs)
| Tài liệu | Nội dung | Dùng khi |
| :--- | :--- | :--- |
| [`database-design.md`](./database-design.md) | PostgreSQL 16 DDL (17 bảng) & Spring Boot 3.x JPA Entities | Làm `BE-02`, Flyway migration, kiểm tra cột & index |
| [`openapi.yaml`](./openapi.yaml) | OpenAPI 3.0.3 Contract (48 path, 51 operations, 97 schema) | **Contract-first**: sinh TS types, MSW mock, Swagger |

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
  - `https://github.com/thangato997/fbs-docs/blob/main/brd.md`
  - `https://github.com/thangato997/fbs-docs/blob/main/srs.md`
  - `https://github.com/thangato997/fbs-docs/blob/main/use-cases.md`
  - `https://github.com/thangato997/fbs-docs/blob/main/uml-diagrams.md`
  - `https://github.com/thangato997/fbs-docs/blob/main/erd.md`
  - `https://github.com/thangato997/fbs-docs/blob/main/io-flow.md`
  - `https://github.com/thangato997/fbs-docs/blob/main/crud-matrix.md`
  - `https://github.com/thangato997/fbs-docs/blob/main/openapi.yaml`
  - `https://github.com/thangato997/fbs-docs/blob/main/database-design.md`
  - `https://github.com/thangato997/fbs-docs/blob/main/wireframe-spec.md`
- Link chéo giữa 2 repo code trong issue: `thangato997/fbs-backend#2` hoặc `thangato997/fbs-frontend#9`.
