# Kế hoạch Phát triển FBS-WEB (Flight Booking System) – 10 tuần · 3 sinh viên · có AI hỗ trợ

## Mục tiêu

Xây dựng website đặt vé máy bay FBS-WEB theo SRS v1.0, tài liệu thiết kế DB (17 bảng PostgreSQL), `openapi.yaml` mới nhất (44 path, 92 schema), wireframe spec (SCR-01..13, ADM-01..08) và thiết kế Figma (5 page, ~14 frame màn hình + Design System).

**Cách làm:** _Contract-first_ – Backend và Frontend làm **song song** dựa trên `openapi.yaml`. FE dùng **MSW (Mock Service Worker)** giả lập API từ schema chuẩn, BE dùng **Swagger UI** để tự test. Khi cả hai phía của 1 tính năng xong thì làm **ticket tích hợp (INT-xx)**: bỏ mock và nối API thật.

**Thông số đầu vào (đã chốt):**

| Hạng mục | Giá trị |
| :--- | :--- |
| Thời gian | 10 tuần (Sprint 0 = 1 tuần, Sprint 1–4 mỗi sprint 2 tuần, Sprint 5 = 1 tuần) |
| Nhân sự | 3 người · ~17,5 giờ/tuần/người → **525 giờ thô**, khoảng **420–430 giờ làm được thật** (đã trừ 20% cho họp, học, sửa lỗi) |
| Phân vai | **Cả 3 đều làm Fullstack (`TV1`, `TV2`, `TV3`)**, chia chéo BE và FE theo từng tính năng để làm song song (người A làm BE của tính năng X, người B làm FE của tính năng X), sau đó ghép qua ticket `INT-xx` |
| Stack | BE: Spring Boot 3, Java 21, PostgreSQL 16, **Redis 7**, Flyway, JPA, Spring Security + JWT · FE: React + Vite + TS + Tailwind + React Query + Zustand + RHF/Zod + **`react-i18next` (VI/EN)** |
| Hạ tầng & Bên thứ 3 | **Chạy local bằng Docker Compose** (chưa deploy public) · GDS/Hãng bay = **mock nội bộ** (dữ liệu seed) · Thanh toán = **VNPay Sandbox thật** (IPN qua `ngrok`/`cloudflared`) · Email = **Mailpit** (kèm tùy chọn Gmail SMTP) |
| Quản lý ticket | GitHub Issues → tự động đưa vào **GitHub Project #1** (`https://github.com/users/thangato997/projects/1/views/3`) |

> [!NOTE]
> **Ước lượng đã tính AI:** Số giờ trong bảng ticket là giờ **khi có dùng AI** (sinh boilerplate, entity, DTO, form, từ điển i18n, test). Không có AI thì cần khoảng 1,5 lần (~640 giờ). AI giúp nhiều ở CRUD, DTO, component UI; phần nghiệp vụ cốt lõi (tính giá All-in, tuổi theo ngày bay, TTL, Redis + Optimistic Lock, VNPay HMAC) vẫn phải tự review và viết unit test kỹ.

---

## Cần bạn xem lại

> [!NOTE]
> **1. Kết quả kiểm tra `openapi.yaml` mới bạn vừa gửi:**
> File mới (5.328 dòng, **44 path / 48 endpoint**, **92 schema**) đã **hoàn thiện toàn bộ response schema** (`BaseSuccessResponse` + `data` hoặc `ApiErrorResponse` / `RepriceConflictResponse`) và không có `$ref` lỗi.
> Nhờ vậy, ticket **`SETUP-04` giảm từ 6 giờ xuống còn 3 giờ** (chỉ rà soát và bổ sung 4 điểm nhỏ còn thiếu bên dưới).

> [!WARNING]
> **2. Các điểm lệch nhỏ còn lại giữa `openapi.yaml` mới, DB và Wireframe (xử lý trong Sprint 0 & Sprint 4):**
> - **Refresh Token:** `AuthTokenData` có trả về `refreshToken` nhưng chưa có endpoint `POST /auth/refresh` (cần bổ sung trong `SETUP-04` hoặc chỉ dùng access token dài hơn ở local).
> - **Chi tiết Booking cho Admin (`ADM-02`):** `GET /admin/bookings` chỉ trả danh sách rút gọn (`AdminBookingItem`), chưa có `GET /admin/bookings/{id}` kèm `auditTimeline[]` để hiển thị drawer chi tiết.
> - **Danh mục tạo chuyến bay (`ADM-07`):** `CreateFlightScheduleRequest` cần `airlineId`, `aircraftId`, `departureAirportId`, `arrivalAirportId`, nhưng mới có `/public/airports`, chưa có `GET /admin/airlines` và `GET /admin/aircrafts`.
> - **Lệch cột DB (`V2__schema_align.sql`):**
>   - `saved_passengers` trong `openapi.yaml` có thêm `documentType` (`CCCD`/`PASSPORT`/`BIRTH_CERT`) và `loyaltyCardNumber` chưa có trong `V1`.
>   - `flights` cần thêm `delay_minutes` (cho `UpdateFlightStatusRequest`), `flight_fare_classes` cần thêm `is_popular`, `seat_selection_free`.
>   - Cần thêm bảng `auth_tokens` cho OTP / reset password / refresh token.
> - **Dữ liệu tĩnh cần seed/config:** Danh mục `ancillary-catalog.yml` (hành lý, suất ăn, bảo hiểm) và tỷ lệ giá theo tuổi (`CHD = 75%`, `INF = 10%` base fare).

> [!IMPORTANT]
> **3. Redis & Song ngữ VI/EN theo đúng SRS:**
> - **Redis 7 (SRS §2.4):** Đã đưa lại Redis vào `SETUP-02` (Docker Compose). Dùng `StringRedisTemplate` khóa tạm ghế 30 giây (`POST /public/flights/{flightId}/seats/hold`) kết hợp Optimistic Lock `@Version` ở PostgreSQL khi tạo booking, và rate limit gửi lại vé/OTP. *(Lưu ý: dựa trên phản hồi của bạn "không[,] dùng Redis, hãy làm theo kiến trúc trong SRS", kế hoạch giữ Redis theo SRS; nếu bạn muốn bỏ hẳn Redis thì báo tôi trước khi chạy script).*
> - **Song ngữ VI/EN (i18n):** Đã chuyển từ Backlog vào **P0**. FE dùng `react-i18next` + nút đổi ngôn ngữ trên Header; BE đọc header `Accept-Language` (`vi`/`en`) để trả thông báo lỗi và `FareRulesData` đúng ngôn ngữ.
> - **Backlog làm sau:** Đối soát 3 chiều (`FR-36/37`), CMS (`FR-30`), Multi-city (`FR-06`), IROPS (`ADM-05`, `confirm`), Markup rules (`ADM-08`), Đổi lịch bay Exchange (`FR-24`), Hóa đơn VAT 72h (`BR-15`), Google OAuth2, Fare Calendar, Mua thêm Add-on sau xuất vé (`FR-23`).

## Câu hỏi còn mở (1 điểm duy nhất)

1. **Tên Repository chứa Issues trên GitHub:** GitHub Project (`thangato997/projects/1`) dùng để hiển thị bảng/board, còn **Issue bắt buộc phải nằm trong một Repository** (ví dụ `https://github.com/thangato997/fbs-web`). Hiện script sẽ mặc định repo là **`thangato997/fbs-web`** — nếu repo của nhóm đặt tên khác, bạn cho tôi biết để sửa 1 dòng biến `$Repo` trong script.

---

## 1. Quy trình làm song song BE ↔ FE

```mermaid
flowchart LR
    A["openapi.yaml v1.0 (44 path, 92 schema) + SETUP-04"] --> B["openapi-typescript sinh TS types"]
    A --> C["BE: Controller theo contract + Swagger UI"]
    B --> D["FE: MSW mock handlers + UI theo Figma + i18n"]
    C --> E{"Cả BE và FE ticket đều Done?"}
    D --> E
    E -->|Có| F["INT-xx: Bỏ mock, nối API thật, map error code"]
    F --> G["Test E2E trên Docker Compose local"]
    H["Thay đổi contract"] -.->|"PR sửa openapi.yaml, cần 2 người approve"| A
```

**Quy tắc vàng:**
- `openapi.yaml` là **nguồn sự thật duy nhất**. Muốn đổi API thì mở PR sửa yaml trước rồi mới code.
- FE dùng mock data **lấy từ example trong yaml**, kèm header `Accept-Language: vi|en` và `Idempotency-Key` (UUIDv4).
- BE trả lỗi đúng format `ApiErrorResponse` (`error.code` thuộc enum) để FE map và dịch sang VI/EN.

## 2. Lộ trình Sprint & Mốc kiểm tra

```mermaid
flowchart LR
    S0["S0 · Tuần 1: Nền móng Docker & Contract"] --> S1["S1 · Tuần 2-3: Tìm kiếm + Auth"]
    S1 --> S2["S2 · Tuần 4-5: Đặt chỗ + Thanh toán + Xuất vé"]
    S2 --> M1{"Mốc M1 cuối tuần 5: Đặt vé E2E chạy trên Docker local?"}
    M1 -->|Đạt| S3["S3 · Tuần 6-7: Hậu mãi + Ghế Redis + Thành viên"]
    M1 -->|Không đạt| MVP["Bật chế độ MVP: cắt P1/P2"]
    S3 --> M2{"Mốc M2 cuối tuần 7: Đúng tiến độ?"}
    M2 --> S4["S4 · Tuần 8-9: Admin Portal + i18n full"]
    S4 --> S5["S5 · Tuần 10: Hardening, Demo, Báo cáo"]
```

| Sprint | Mục tiêu demo cuối sprint | TV1 (giờ) | TV2 (giờ) | TV3 (giờ) |
| :--- | :--- | ---: | ---: | ---: |
| S0 (T1) | Repo, CI, Docker (Postgres+Redis+Mailpit), DB schema chạy, FE skeleton + DS + i18n | 16 | 14 | 12 |
| S1 (T2–3) | Tìm chuyến (một chiều + khứ hồi) và đăng nhập, chạy được với API thật | 30 | 30 | 29 |
| S2 (T4–5) | **Đặt vé E2E trên Docker: Tìm → Hành khách → VNPay → Nhận PDF qua Mailpit** | 30 | 30 | 28 |
| S3 (T6–7) | Tra cứu PNR/MMB, sơ đồ ghế Redis 30s, hành lý, voucher, hoàn vé, thành viên | 30 | 33 | 29 |
| S4 (T8–9) | Admin: danh sách đơn, đơn lỗi, duyệt hoàn, lịch bay, hoàn thiện song ngữ VI/EN | 30 | 30 | 31 |
| S5 (T10) | Bug bash, test đồng thời, tài liệu, slide, kịch bản demo | 8 | 8 | 8 |
| **Tổng** | | **144** | **145** | **137** |

Tổng cộng **~426 giờ / 72 ticket** (53 P0 / 16 P1 / 3 P2). Nếu chỉ tính P0 + P1 thì là **415 giờ**, khớp năng lực ~420 giờ; các ticket P2 chỉ làm khi dư giờ cuối Sprint 4.

---

## 3. Danh sách Ticket chi tiết

**Ký hiệu:** `P0` = bắt buộc cho MVP · `P1` = nên có · `P2` = có thì tốt. Giờ = ước lượng khi có AI.

### Sprint 0 – Nền móng & Contract (Tuần 1)

| ID | Ticket | Owner | Giờ | Ưu tiên | Phụ thuộc |
| :--- | :--- | :---: | ---: | :---: | :--- |
| SETUP-01 | Tạo monorepo `fbs-web`, branch protection, PR template, GitHub Project #1 (`thangato997/projects/1`), labels, milestones | TV3 | 3 | P0 | – |
| SETUP-02 | Docker Compose dev: **Postgres 16 + Redis 7 + Mailpit** + `.env.example` | TV3 | 4 | P0 | – |
| SETUP-03 | GitHub Actions CI: BE `mvn verify`, FE `lint + typecheck + build` | TV3 | 4 | P0 | 01 |
| SETUP-04 | Rà soát `openapi.yaml` v1.0 & bổ sung 4 endpoint thiếu (`POST /auth/refresh`, `GET /admin/bookings/{id}`, `GET /admin/airlines`, `GET /admin/aircrafts`) | Cả 3 (1h×3) | 3 | P0 | – |
| BE-01 | Skeleton Spring Boot 3 (package-by-feature), `GlobalExceptionHandler` → `ApiErrorResponse`, `MessageSource` i18n (`Accept-Language` VI/EN), Swagger UI | TV1 | 6 | P0 | – |
| BE-02 | Flyway `V1` (17 bảng) + `V2__schema_align.sql` (`auth_tokens`, `document_type`, `delay_minutes`, `is_popular`, `seat_selection_free`); JPA entities + repositories | TV1 | 9 | P0 | 01 |
| FE-01 | Skeleton Vite + React + TS + Tailwind + Router + React Query + Zustand + RHF/Zod + **`react-i18next` (VI/EN)** + ESLint/Prettier | TV2 | 4 | P0 | – |
| FE-02 | Lấy design tokens từ Figma (Color, Typography, Spacing của "SanVe Design Language") → `tailwind.config` | TV2 | 4 | P0 | 01 |
| FE-03 | MSW setup + `openapi-typescript` sinh types từ `openapi.yaml` v1.0 + Axios client (JWT interceptor, tự sinh `Idempotency-Key`, gửi `Accept-Language`) | TV2 | 5 | P0 | SETUP-04 |

### Sprint 1 – Tìm kiếm & Xác thực (Tuần 2–3)

| ID | Ticket | Owner | Giờ | Ưu tiên | Phụ thuộc |
| :--- | :--- | :---: | ---: | :---: | :--- |
| BE-03 | Seed data `V10__seed.sql`: 3 hãng (VN, VJ, QH), 10 sân bay nội địa, tàu bay + `seat_map_config`, script sinh chuyến bay 60 ngày, fare classes, seat inventory | TV1 | 6 | P0 | BE-02 |
| BE-04 | Auth: register, login JWT + refresh token, BCrypt, khóa 15 phút sau 5 lần sai (FR-02), RBAC 4 role, Security config | TV2 | 8 | P0 | BE-02 |
| BE-06 | `GET /public/airports?q=` autocomplete theo IATA/thành phố | TV1 | 2 | P0 | BE-03 |
| BE-07 | `POST /public/flights/search`: một chiều + khứ hồi, giá All-in theo ADT/CHD/INF, lọc + `filterAggregations`, sắp xếp, phân trang, cut-off BR-04 | TV1 | 10 | P0 | BE-03 |
| BE-08 | `GET /public/flights/{id}/fare-rules` trả `localizedSections` theo ngôn ngữ VI/EN (`Accept-Language`) | TV3 | 3 | P0 | BE-03 |
| BE-09 | `POST /public/flights/reprice`: kiểm tra giá + `seats_available`, phát `repriceToken` (JWT 15 phút), trả 409 `RepriceConflictResponse` (`PRICE_CHANGED`/`OUT_OF_SEATS`) | TV1 | 5 | P0 | BE-07 |
| FE-04 | Component library theo Figma DS: `Button` (5 variant), `StatusBadge` (6), `Input`/`Select`/`DatePicker`, `Modal`, `Drawer`, `Toast`, `Skeleton` | TV3 | 8 | P0 | FE-02 |
| FE-05 | Layout: `Header/Desktop` (có nút chuyển **VI / EN**), Footer, `Navigation/Booking Stepper`, responsive breakpoints | TV3 | 6 | P0 | FE-02 |
| FE-06 | **SCR-01** Trang chủ + Search Widget: loại hành trình, autocomplete (debounce 300ms), date picker, popover hành khách (BR-02/03), nút đảo chiều | TV2 | 10 | P0 | FE-04 |
| FE-07 | **SCR-02** Kết quả: thanh tóm tắt, flight cards, sidebar lọc theo `filterAggregations`, sắp xếp, accordion chi tiết, Skeleton/Empty, luồng chọn chặng đi → chặng về | TV2 | 12 | P0 | FE-06 |
| FE-08 | **SCR-03** Drawer so sánh Fare Family + popup Fare Rules + modal Re-pricing (giá đổi / hết chỗ) | TV3 | 6 | P0 | FE-04 |
| FE-09 | **SCR-08** Auth suite: Đăng nhập, Đăng ký, OTP 6 ô, Quên mật khẩu (frame Figma `12:2`) | TV1 | 7 | P0 | FE-04 |
| FE-10 | Utils: format tiền `1.850.000 ₫`, giờ địa phương + `(GMT+7)` + nhãn `+1 ngày`; booking store Zustand lưu sessionStorage | TV3 | 3 | P0 | FE-01 |
| INT-01 | Tích hợp Auth + `Accept-Language`: lưu token, refresh, protected route, phân quyền route admin | TV3 | 3 | P0 | BE-04, FE-09 |

### Sprint 2 – Đặt chỗ, Thanh toán & Xuất vé (Tuần 4–5)

| ID | Ticket | Owner | Giờ | Ưu tiên | Phụ thuộc |
| :--- | :--- | :---: | ---: | :---: | :--- |
| BE-10 | `POST /public/bookings`: validate BR-01 (tuổi theo ngày bay), BR-02, BR-06, BR-07; sinh PNR 6 ký tự; trừ `seats_available` bằng Optimistic Lock `@Version`; tính tổng tiền; TTL 15 phút; Idempotency-Key | TV1 | 12 | P0 | BE-09 |
| BE-11 | Scheduler `@Scheduled(60s)`: chuyển `PENDING_PAYMENT` quá TTL → `EXPIRED` và trả lại ghế | TV1 | 3 | P0 | BE-10 |
| BE-12 | VNPay Sandbox: tạo payment URL (HMAC-SHA512), xử lý return URL, IPN webhook idempotent, xử lý `LATE_PAYMENT` (BR-13) | TV2 | 10 | P0 | BE-10 |
| BE-13 | Mock Ticketing Service (`@Async`): sinh số vé 13 chữ số, tỷ lệ lỗi cấu hình được → `TICKETING_FAILED`; `GET /bookings/{pnr}/status` | TV2 | 5 | P0 | BE-12 |
| BE-14 | E-Ticket PDF (Thymeleaf + OpenHTMLtoPDF + QR) + gửi email qua Mailpit/SMTP kèm PDF; `GET eticket.pdf` | TV3 | 8 | P0 | BE-13 |
| FE-11 | **SCR-04** Form hành khách: card liên hệ, card động ADT/CHD/INF, tự in hoa + bỏ dấu, validate tuổi theo ngày bay, gán INF↔ADT, hộ chiếu khi `isInternational=true` (frame Figma `SCR-04`) | TV2 | 12 | P0 | FE-10 |
| FE-12 | Sticky Order Summary dùng chung cho SCR-04/05/06 | TV2 | 3 | P0 | FE-10 |
| FE-13 | **SCR-06** Checkout: `Banner/TTL Countdown` (chuyển đỏ khi < 3 phút), radio card phương thức thanh toán, checkbox điều khoản, chống double-submit, modal EXPIRED | TV1 | 8 | P0 | FE-12 |
| FE-14 | **SCR-07** Kết quả: đủ 5 trạng thái (`PAID_PENDING_TICKET` polling 3 giây, `TICKETED`, `TICKETING_FAILED`, thanh toán lỗi, `EXPIRED`) | TV3 | 6 | P0 | FE-04 |
| INT-02 | Tích hợp airports + search + fare-rules + reprice | TV1 | 4 | P0 | BE-07/09, FE-07/08 |
| INT-03 | Tích hợp tạo booking (`SCR-04 → SCR-06`), map lỗi theo từng field `details[].field` | TV3 | 5 | P0 | BE-10, FE-11 |
| INT-04 | Tích hợp VNPay redirect → return → polling status → tải PDF (kèm hướng dẫn `ngrok`/`cloudflared` nhận IPN ở local) | TV3 | 5 | P0 | BE-12/13/14, FE-13/14 |
| DEP-01 | **Docker Compose Full-Stack Local:** Dockerfile cho BE + FE (Nginx proxy `/api`), chạy trọn bộ 5 service (`postgres`, `redis`, `mailpit`, `backend`, `frontend`) bằng 1 lệnh | TV3 | 4 | P0 | SETUP-03 |
| QA-01 | Checklist E2E happy path + 1 Playwright smoke test cho luồng đặt vé trên Docker local | TV1 | 3 | P0 | INT-04 |

> [!IMPORTANT]
> **Mốc M1 (cuối tuần 5):** Chạy `docker compose up`, đặt được 1 vé khứ hồi bằng thẻ test VNPay (IPN qua ngrok) và nhận được email có PDF trong Mailpit. **Nếu chưa đạt thì bật Chế độ MVP ở mục 5.**

### Sprint 3 – Hậu mãi, Ghế Redis & Thành viên (Tuần 6–7)

| ID | Ticket | Owner | Giờ | Ưu tiên | Phụ thuộc |
| :--- | :--- | :---: | ---: | :---: | :--- |
| BE-18 | `POST /bookings/lookup` (PNR + Họ/Email) → `X-Booking-Token`; gửi lại vé (**Redis rate limit 3 lần/giờ**) | TV1 | 6 | P0 | BE-13 |
| BE-15 | `GET seat-map` + `POST seats/hold` (**Redis Distributed Lock 30 giây** theo SRS §2.4), chặn ghế thoát hiểm với CHD/INF/≥ 60 tuổi, gán ghế vào `seat_inventories` với `@Version` khi tạo booking | TV2 | 10 | P1 | BE-10 |
| BE-16 | `GET ancillaries` (catalog tĩnh `ancillary-catalog.yml`) + tính vào tổng tiền booking (`booking_ancillaries`) | TV2 | 4 | P1 | BE-10 |
| BE-17 | `POST vouchers/validate` + áp mã trong booking (BR-11, tăng `used_count` an toàn đồng thời) | TV2 | 4 | P1 | BE-10 |
| BE-20 | Refund quote + refund request (công thức BR-12, trả 422 nếu vé non-refundable) → `REFUND_REQUESTED` | TV1 | 5 | P1 | BE-18 |
| BE-05 | Xác thực OTP qua email (6 số, 3 phút, **Redis rate limit 5 lần/giờ**) + forgot/reset password token | TV1 | 5 | P1 | BE-04 |
| FE-17 | **SCR-11/12** Tra cứu PNR + trang chi tiết MMB (tải PDF, gửi lại vé, nút bị khóa kèm tooltip) | TV2 | 8 | P0 | FE-04 |
| FE-15 | **SCR-05** Sơ đồ ghế 2D (`SeatTile` 5 trạng thái, tab theo chặng/hành khách) + gói hành lý + suất ăn + bảo hiểm + nút "Bỏ qua" | TV1 | 14 | P1 | FE-12 |
| FE-16 | Ô nhập voucher trong SCR-06 | TV2 | 2 | P1 | FE-13 |
| FE-19 | **SCR-13** Nhánh hoàn vé: bảng chiết tính, lý do, timeline | TV2 | 5 | P1 | FE-17 |
| BE-19 | Member API: profile GET/PUT, saved passengers CRUD (mã hóa AES số giấy tờ), lịch sử đặt vé theo tab | TV3 | 6 | P1 | BE-04 |
| FE-18 | **SCR-09/10** Trang thành viên: hồ sơ, hành khách đã lưu, lịch sử | TV3 | 8 | P1 | FE-04 |
| INT-05 | Tích hợp seat map (Redis 30s lock) + ancillaries + voucher | TV3 | 5 | P1 | BE-15/16/17, FE-15/16 |
| INT-06 | Tích hợp tra cứu PNR + MMB + refund | TV3 | 4 | P0 | BE-18/20, FE-17/19 |
| INT-07 | Tích hợp member + tự điền hành khách đã lưu trong SCR-04 | TV3 | 2 | P1 | BE-19, FE-18 |
| QA-04 | Unit test cho nghiệp vụ: tuổi (BR-01), giá All-in, công thức hoàn vé, chuyển trạng thái booking (mục tiêu ≥ 60% service layer) | TV3 | 4 | P0 | BE-10 |

### Sprint 4 – Admin Portal & Song ngữ (Tuần 8–9)

| ID | Ticket | Owner | Giờ | Ưu tiên | Phụ thuộc |
| :--- | :--- | :---: | ---: | :---: | :--- |
| BE-21 | Admin: danh sách booking (lọc đa tiêu chí), **`GET /admin/bookings/{id}` chi tiết**, AuditLog service (AOP) ghi mọi lần đổi trạng thái | TV1 | 9 | P0 | BE-10 |
| BE-22 | Hàng đợi đơn lỗi: xuất vé thủ công, hoàn tiền 100% (VNPay refund sandbox hoặc đánh dấu), bắt buộc note ≥ 10 ký tự | TV1 | 6 | P0 | BE-21 |
| BE-24 | Admin flights: CRUD chuyến bay, `GET /admin/airlines` & `/admin/aircrafts`, phân bổ ghế theo fare class (≤ capacity), đổi trạng thái, tự sinh seat inventory | TV2 | 9 | P0 | BE-03 |
| BE-23 | Duyệt/từ chối yêu cầu hoàn, xác nhận 2 bước, `approved_by` + audit | TV1 | 4 | P1 | BE-20 |
| BE-26 | Admin CRUD voucher | TV2 | 3 | P2 | BE-17 |
| FE-20 | Admin layout: Sidebar 240px + Workspace, chặn route theo role | TV2 | 4 | P0 | INT-01 |
| FE-21 | **ADM-02** Bảng booking + drawer chi tiết + timeline audit | TV2 | 8 | P0 | FE-20 |
| FE-22 | **ADM-03** Hàng đợi đơn lỗi + modal thao tác (frame Figma `14:2`) | TV2 | 6 | P0 | FE-20 |
| FE-23 | **ADM-04** Hàng đợi duyệt hoàn + xác nhận 2 bước (nhập lại số tiền) | TV3 | 5 | P1 | FE-20 |
| FE-26 | Rà soát responsive/mobile cho các màn khách hàng + WCAG (độ tương phản, focus) | TV3 | 5 | P1 | – |
| FE-24 | **ADM-07** Lịch bay & phân bổ ghế (frame Figma ADM-07) | TV1 | 8 | P0 | FE-20 |
| FE-27 | Hoàn thiện **song ngữ i18n (VI/EN)** cho toàn bộ màn hình Customer + Admin Portal, đồng bộ `Accept-Language` với BE | TV3 | 4 | P0 | FE-05 |
| BE-25 | **ADM-01** Dashboard API: tổng hợp GMV, doanh thu thuần, tỷ lệ lỗi, top tuyến bay | TV3 | 3 | P2 | BE-21 |
| FE-25 | **ADM-01** Dashboard UI: thẻ KPI + biểu đồ (Recharts) | TV3 | 5 | P2 | FE-20 |
| INT-08 | Tích hợp admin bookings + exceptions + refund queue | TV3 | 5 | P0 | BE-21/22/23, FE-21/22/23 |
| INT-09 | Tích hợp admin flights + dashboard | TV3 | 4 | P0 | BE-24, FE-24 |
| QA-03 | Test đồng thời: k6 cho 50 request cùng đặt ghế cuối cùng → chỉ 1 thành công (cả Redis hold lẫn DB booking) | TV1 | 3 | P1 | BE-10, BE-15 |

### Sprint 5 – Hardening & Demo (Tuần 10)

| ID | Ticket | Owner | Giờ | Ưu tiên |
| :--- | :--- | :---: | ---: | :---: |
| QA-02 | Bug bash chéo (người A test tính năng của người B) + regression toàn luồng VI & EN trên Docker | Cả 3 | 6 × 3 | P0 |
| DOC-01 | README (`docker compose up`), Swagger, Postman collection, tài khoản demo, kịch bản demo, slide | Cả 3 | 2 × 3 | P0 |

### Thống kê Ticket

| Nhóm | Số ticket | Giờ |
| :--- | ---: | ---: |
| SETUP / DEP / QA / DOC | 10 | ~52 |
| Backend (BE) | 26 | ~161 |
| Frontend (FE) | 27 | ~176 |
| Tích hợp (INT) | 9 | ~37 |
| **Tổng** | **72** | **~426** |
| Trong đó P0 / P1 / P2 | 53 / 16 / 3 | ~328 / ~87 / ~11 |

---

## 4. Backlog P2/P3 (làm sau)

| ID | Tính năng | Ước lượng |
| :--- | :--- | ---: |
| BL-01 | Multi-city 2–5 chặng (FR-06) | 12h |
| BL-02 | Đổi lịch bay SCR-13 nhánh Exchange (FR-24) | 14h |
| BL-03 | IROPS: đổi trạng thái chuyến → `SCHEDULE_CHANGED` + banner + xác nhận + gửi hàng loạt (ADM-05) | 10h |
| BL-04 | Hóa đơn VAT trong 72 giờ (FR-20, BR-15) | 6h |
| BL-05 | Google OAuth2 | 5h |
| BL-06 | Lịch giá rẻ ±3 ngày / cả tháng (FR-07) | 8h |
| BL-09 | Markup rules ADM-08 (cần thêm bảng) | 10h |
| BL-10 | Mua thêm dịch vụ bổ trợ sau khi xuất vé (FR-23) | 8h |
| BL-11 | Đối soát 3 chiều & xuất Excel/CSV (FR-36/37) + CMS nội dung (FR-30) | 16h |
| BL-12 | Deploy public (Render/Railway + Neon + Vercel) khi có nhu cầu đưa lên mạng | 5h |

---

## 5. Phương án MVP khi bị trễ

```mermaid
flowchart TD
    L0["Level 0: Kế hoạch đầy đủ, P0 + P1 + P2, 72 ticket, khoảng 426h"] -->|"Trễ ≥ 1 tuần tại mốc M1 hoặc M2"| L1
    L1["Level 1: MVP chuẩn, chỉ P0, 53 ticket, khoảng 328h"] -->|"Trễ ≥ 2,5 tuần"| L2
    L2["Level 2: Bản demo tối thiểu, khoảng 200h"]
```

### Level 1 – MVP chuẩn (chỉ giữ P0, tiết kiệm ~98 giờ ≈ 2,5 tuần của cả team)

| Giữ lại ✅ | Cắt bỏ ❌ |
| :--- | :--- |
| Tìm chuyến một chiều + khứ hồi, lọc, sắp xếp | Sơ đồ ghế 2D (Redis hold), hành lý, suất ăn, bảo hiểm (`FE-15`, `BE-15/16`) |
| Fare Family + Re-pricing | Voucher (`BE-17`, `FE-16`, `BE-26`) |
| Form hành khách đầy đủ validation | Trang thành viên + hành khách đã lưu (`BE-19`, `FE-18`) |
| Tạo booking, TTL 15 phút, job hết hạn (Optimistic Lock) | OTP + quên mật khẩu (`BE-05`): đăng ký xong kích hoạt luôn |
| Thanh toán VNPay Sandbox + IPN + `LATE_PAYMENT` | Hoàn vé online + duyệt hoàn (`BE-20/23`, `FE-19/23`) |
| Mock xuất vé + PDF + email (Mailpit) | Dashboard, test đồng thời k6, rà soát responsive nâng cao |
| Tra cứu PNR + MMB (xem, tải PDF, gửi lại có Redis rate limit) | |
| Admin: danh sách đơn, xử lý đơn lỗi, quản lý lịch bay | |
| Song ngữ VI/EN (`FE-27`, `BE-01/08`) & Docker Compose local (`DEP-01`) | |

### Level 2 – Bản demo tối thiểu (khi rất trễ)

Chỉ giữ **luồng đặt vé của khách vãng lai, vé một chiều**: SCR-01 → 02 → 03 → 04 → 06 → 07 (chạy Docker local). Thanh toán thay bằng **nút giả lập "Thanh toán thành công/thất bại"** (không dùng VNPay), có tra cứu PNR, admin chỉ có danh sách booking (chỉ xem) và seed chuyến bay bằng SQL. Vẫn giữ: Optimistic Lock, TTL, máy trạng thái booking (đây là điểm mạnh kỹ thuật khi bảo vệ).

### Quy tắc kích hoạt

- **Mốc M1 (cuối tuần 5):** Luồng E2E chưa chạy được trên Docker local → chuyển ngay sang **Level 1**, `TV2`/`TV3` dồn sức pair hỗ trợ `BE-10`/`BE-12`.
- **Mốc M2 (cuối tuần 7):** Còn > 30% ticket P0 chưa Done → chuyển sang **Level 2** cho các phần còn lại.
- **Mỗi sprint:** Burndown dưới 50% vào giữa sprint → cắt ngay ticket P2 của sprint đó.

---

## 6. Quy ước làm việc & Dùng AI

- **Branch:** `main` (được bảo vệ) ← `develop` ← `feature/BE-07-flight-search`. Commit theo Conventional Commits. Mỗi PR cần **1 người khác review**.
- **Definition of Done:** Đúng `openapi.yaml`, khớp Figma (1440px và 375px), đủ text **VI & EN**, có unit test cho logic nghiệp vụ, CI xanh, cập nhật MSW/Postman.
- **Dùng AI hiệu quả:** Khi prompt, đưa kèm _đoạn SRS/wireframe + schema trong `openapi.yaml` + ảnh frame Figma_. Không merge code AI viết cho phần **tiền, trạng thái, Redis lock, Optimistic Lock** khi chưa có unit test.
- **Nghi thức nhẹ:** Planning sáng thứ Hai (45 phút), standup async trên Discord/Zalo mỗi tối, Demo + Retro cuối sprint (1 giờ).

## 7. Rủi ro chính

| Rủi ro | Mức | Giảm thiểu |
| :--- | :---: | :--- |
| VNPay IPN không gọi được về Docker local | Cao | Dùng `ngrok` hoặc `cloudflared` trỏ port 8080; giữ sẵn script giả lập IPN test cho dev offline |
| Khối booking/thanh toán (`BE-10`, `BE-12`) quá tải hoặc dễ bug | Cao | Pair programming (`TV1` + `TV2`) trong tuần 4–5; viết unit test trước |
| Trượt kiểm tra đồng bộ giữa Redis lock và DB seat inventory | Trung bình | `BE-15` tách rõ Redis = khóa tạm UI 30s, DB `@Version` = nguồn chốt cuối khi tạo booking |
| Thiếu key dịch i18n khi ghép API thật | Trung bình | Dùng ESLint rule / check thiếu key trong `vi.json` vs `en.json` ở CI; hoàn thiện ở `FE-27` |
| Sinh viên bận thi giữa kỳ | Trung bình | Báo lịch thi từ S0; dồn ticket P1/P2 vào các tuần không thi |

---

## Sau khi bạn duyệt, tôi sẽ tạo

Thư mục `C:\Users\ADMIN\.gemini\antigravity\scratch\fbs-plan\`:

#### [NEW] tickets.csv
72 ticket + 10 backlog. Các cột: `id, title, body, owner, estimate_h, priority, sprint, labels, depends_on`. Phần `body` có **Mô tả, Acceptance Criteria (Given/When/Then), tham chiếu FR/BR/SCR, Figma node-id, endpoint trong `openapi.yaml`**.

#### [NEW] create_github_issues.ps1
Script dùng `gh` CLI tạo labels (`area:be|fe|int|qa|i18n`, `P0|P1|P2`), milestones (`S0`–`S5`), tạo issues vào repo (mặc định `thangato997/fbs-web`) và **tự động thêm từng issue vào GitHub Project `thangato997/projects/1`** (`gh project item-add 1 --owner thangato997`); mặc định chạy chế độ `-DryRun`.

#### [NEW] openapi-delta-fixes.md
4 bổ sung nhỏ cho `openapi.yaml` v1.0 (`POST /auth/refresh`, `GET /admin/bookings/{id}`, `GET /admin/airlines`, `GET /admin/aircrafts`) + script `V2__schema_align.sql` để khớp 100% giữa `openapi.yaml` mới và PostgreSQL.

#### [NEW] sprint-board.md
Bảng tổng hợp theo `TV1/TV2/TV3` và theo sprint để dán vào README.

## Kế hoạch kiểm tra

### Kiểm tra tự động
- Chạy `create_github_issues.ps1 -DryRun` để kiểm tra toàn bộ 82 item (72 ticket + 10 backlog), label, milestone, lệnh `gh project item-add` và đảm bảo không có vòng lặp phụ thuộc.
- Parse `tickets.csv` bằng PowerShell `Import-Csv` để xác nhận tổng giờ theo người (`TV1: 144h`, `TV2: 145h`, `TV3: 137h`) và theo ưu tiên (`P0: 328h`, `P1: 87h`, `P2: 11h`) khớp 100%.

### Kiểm tra thủ công
- Bạn xác nhận tên repo GitHub dưới tài khoản `thangato997` (mặc định `fbs-web`) và kiểm tra quyền `gh auth status` có scope `project` (`gh auth refresh -s project`) trước khi chạy script thật.
