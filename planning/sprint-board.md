# Bảng Phân công Sprint & Theo Thành viên – FBS-WEB (10 tuần · 3 Fullstack)

- **GitHub Project:** `https://github.com/users/thangato997/projects/1/views/3`
- **Tổng khối lượng:** **72 ticket (~426 giờ)** · Dự phòng Backlog: **10 ticket (~93 giờ)**
- **Phân bổ giờ:** `TV1`: **144h** · `TV2`: **145h** · `TV3`: **137h**
- **Theo ưu tiên:** `P0` = 53 ticket (**328h**) · `P1` = 16 ticket (**87h**) · `P2` = 3 ticket (**11h**)

---

## 1. Bảng tổng hợp theo Sprint

| Sprint | Thời gian | Mục tiêu chính & Mốc kiểm tra | TV1 | TV2 | TV3 | Tổng |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: |
| **S0** | Tuần 1 | Repo, CI, Docker (Postgres+Redis+Mailpit), Schema DB, FE skeleton + DS + i18n | 16h | 14h | 12h | **42h** |
| **S1** | Tuần 2–3 | Tìm kiếm 1 chiều/khứ hồi + Đăng nhập/RBAC + tích hợp `INT-01` | 30h | 30h | 29h | **89h** |
| **S2** | Tuần 4–5 | **Mốc M1:** Đặt vé E2E (Hành khách → VNPay Sandbox → E-Ticket PDF qua Mailpit) trên Docker | 30h | 30h | 28h | **88h** |
| **S3** | Tuần 6–7 | **Mốc M2:** Tra cứu PNR/MMB, Sơ đồ ghế Redis 30s, Hành lý, Voucher, Hoàn vé, Thành viên | 30h | 33h | 29h | **92h** |
| **S4** | Tuần 8–9 | Admin Portal (Bookings, Đơn lỗi, Duyệt hoàn, Lịch bay) + Song ngữ VI/EN toàn app | 30h | 30h | 31h | **91h** |
| **S5** | Tuần 10 | Bug bash chéo VI/EN + Tài liệu README, Postman, Slide & Kịch bản demo | 8h | 8h | 8h | **24h** |
| **Tổng** | **10 tuần** | | **144h** | **145h** | **137h** | **426h** |

---

## 2. Danh sách công việc theo từng Thành viên

### TV1 (144 giờ)
- **S0 (16h):** `SETUP-04` (1h), `BE-01` Skeleton + i18n (6h), `BE-02` Flyway + JPA (9h)
- **S1 (30h):** `BE-03` Seed data (6h), `BE-06` Airports (2h), `BE-07` Search (10h), `BE-09` Reprice (5h), `FE-09` SCR-08 Auth UI (7h)
- **S2 (30h):** `BE-10` Create Booking + Optimistic Lock (12h), `BE-11` TTL Scheduler (3h), `FE-13` SCR-06 Checkout UI (8h), `INT-02` Search/Reprice (4h), `QA-01` Smoke test (3h)
- **S3 (30h):** `BE-18` PNR Lookup + Redis Rate Limit (6h), `BE-20` Refund BE (5h), `BE-05` OTP & Reset Pass (5h), `FE-15` SCR-05 Seat Map + Ancillaries UI (14h)
- **S4 (30h):** `BE-21` Admin Bookings + AuditLog (9h), `BE-22` Admin Exceptions BE (6h), `BE-23` Refund Decision BE (4h), `FE-24` ADM-07 Flight Schedule UI (8h), `QA-03` k6 Concurrency (3h)
- **S5 (8h):** `QA-02` Bug bash (6h), `DOC-01` Docs & Demo (2h)

### TV2 (145 giờ)
- **S0 (14h):** `SETUP-04` (1h), `FE-01` Skeleton + i18next (4h), `FE-02` Figma Tokens (4h), `FE-03` MSW + Axios + OpenAPI types (5h)
- **S1 (30h):** `BE-04` Auth BE + RBAC (8h), `FE-06` SCR-01 Search UI (10h), `FE-07` SCR-02 Results UI (12h)
- **S2 (30h):** `BE-12` VNPay Sandbox + IPN (10h), `BE-13` Mock Ticketing (5h), `FE-11` SCR-04 Passenger Form (12h), `FE-12` Order Summary (3h)
- **S3 (33h):** `BE-15` Seat Map + Redis Hold 30s (10h), `BE-16` Ancillaries BE (4h), `BE-17` Voucher BE (4h), `FE-17` SCR-11/12 MMB UI (8h), `FE-16` Voucher UI (2h), `FE-19` SCR-13 Refund UI (5h)
- **S4 (30h):** `BE-24` Admin Flights BE (9h), `BE-26` Admin Voucher BE (3h, P2), `FE-20` Admin Layout (4h), `FE-21` ADM-02 Bookings UI (8h), `FE-22` ADM-03 Exceptions UI (6h)
- **S5 (8h):** `QA-02` Bug bash (6h), `DOC-01` Docs & Demo (2h)

### TV3 (137 giờ)
- **S0 (12h):** `SETUP-01` Repo & Project #1 (3h), `SETUP-02` Docker Compose (4h), `SETUP-03` CI (4h), `SETUP-04` (1h)
- **S1 (29h):** `BE-08` Fare Rules VI/EN (3h), `FE-04` DS Components (8h), `FE-05` Layout + Switcher VI/EN (6h), `FE-08` SCR-03 Fare Family/Reprice UI (6h), `FE-10` Utils + Store (3h), `INT-01` Auth Integration (3h)
- **S2 (28h):** `BE-14` E-Ticket PDF + Mailpit (8h), `FE-14` SCR-07 Result UI (6h), `INT-03` Booking Integration (5h), `INT-04` VNPay + PDF Integration (5h), `DEP-01` Full-stack Docker Compose (4h)
- **S3 (29h):** `BE-19` Member BE + AES (6h), `FE-18` SCR-09/10 Member UI (8h), `INT-05` Seat/Ancillary/Voucher (5h), `INT-06` MMB/Refund (4h), `INT-07` Member Integration (2h), `QA-04` Unit Tests (4h)
- **S4 (31h):** `FE-23` ADM-04 Refund UI (5h), `FE-26` Mobile & WCAG (5h), `FE-27` Full VI/EN i18n Pass (4h), `BE-25` Dashboard BE (3h, P2), `FE-25` Dashboard UI (5h, P2), `INT-08` Admin Bookings Integration (5h), `INT-09` Admin Flights Integration (4h)
- **S5 (8h):** `QA-02` Bug bash (6h), `DOC-01` Docs & Demo (2h)

---

## 3. Quy trình Import lên GitHub Project #1

1. Cấp quyền `project` cho GitHub CLI (chạy 1 lần):
   ```powershell
   gh auth refresh -s project
   ```
2. Kiểm tra trước (Dry-Run — mặc định không ghi lên GitHub):
   ```powershell
   .\create_github_issues.ps1 -DryRun
   ```
3. Tạo thật vào repo (thay `thangato997/fbs-web` nếu repo nhóm đặt tên khác):
   ```powershell
   .\create_github_issues.ps1 -Apply -Repo "thangato997/fbs-web"
   ```
   *(Thêm `-SkipBacklog` nếu chưa muốn tạo 10 issue Backlog vào board).*
