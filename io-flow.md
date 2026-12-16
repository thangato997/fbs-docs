# Đặc tả Luồng Dữ liệu Đầu vào – Xử lý – Đầu ra (I/O Flow / IPO Specification) – Flight Booking System (FBS)

**Dự án:** Website Đặt vé Máy bay – Flight Booking System (`FBS-WEB`)  
**Phiên bản:** 1.0 | **Ngày lập:** 29/11/2026  
**Tài liệu tham chiếu:** [`srs.md`](./srs.md) · [`wireframe-spec.md`](./wireframe-spec.md) · [`openapi.yaml`](./openapi.yaml) · [`database-design.md`](./database-design.md) · [`crud-matrix.md`](./crud-matrix.md)

---

## 1. Kiến trúc Luồng Dữ liệu Tổng thể (Context & Level-1 Data Flow)

### 1.1. Sơ đồ Ngữ cảnh Luồng Dữ liệu (Context DFD)

```mermaid
flowchart LR
    subgraph Actors["Tác nhân (External Entities)"]
        U1["Khách hàng<br/>(GUEST / MEMBER)"]
        U2["CSKH & Xuất vé<br/>(CS_STAFF)"]
        U3["Vận hành & Giá<br/>(OPS_ADMIN)"]
        U4["Quản trị & Kế toán<br/>(SUPER_ADMIN)"]
    end

    SYS(("Hệ thống<br/>FBS-WEB<br/>Core API & Workers"))

    subgraph External["Hệ thống Bên ngoài (3rd-Party Integrations)"]
        GDS["Hãng bay / GDS / NDC<br/>(Search, Reprice, Hold,<br/>Issue, Void, Reissue)"]
        PG["Cổng Thanh toán<br/>(VNPay, MoMo, Napas,<br/>Visa/MC 3DS2)"]
        NOTIF["Email / SMS / ZNS<br/>(SendGrid, AWS SES)"]
        EINV["Hóa đơn Điện tử<br/>(S-Invoice / VNPT)"]
        S3["Private Storage<br/>(AWS S3 E-Ticket PDF)"]
    end

    U1 -->|"Tìm chuyến, Hành khách,<br/>Ghế/Ancillary, PNR, Hoàn/Đổi"| SYS
    SYS -->|"Giá All-in, Seat Map, TTL,<br/>PDF E-Ticket, Trạng thái MMB"| U1

    U2 -->|"Tra cứu, Manual Ticket,<br/>Duyệt Hoàn/Đổi, IROPS Notify"| SYS
    SYS -->|"Hàng đợi lỗi, Audit Trail,<br/>Kết quả xử lý"| U2

    U3 -->|"Danh mục bay, Lịch/Kho ghế,<br/>Markup, Voucher, CMS"| SYS
    SYS -->|"Tồn kho ghế, Hiệu quả Voucher"| U3

    U4 -->|"Cấu hình RBAC, Yêu cầu đối soát"| SYS
    SYS -->|"Dashboard GMV, Báo cáo 3 chiều,<br/>Audit Logs"| U4

    SYS <-->|"TLS 1.3 + Circuit Breaker<br/>Search / Reprice / Issue"| GDS
    SYS -->|"Payment Init + Idempotency-Key<br/>Refund API / QueryDR"| PG
    PG -->|"IPN / Webhook (HMAC-SHA256)"| SYS
    SYS -->|"OTP, PNR, E-Ticket, IROPS"| NOTIF
    SYS <-->|"Validate MST & Xuất VAT"| EINV
    SYS <-->|"Lưu PDF & Presigned URL"| S3
```

### 1.2. Luồng Dữ liệu Mức 1 (Level-1 Data Flow — 6 Phân hệ & Data Stores)

```mermaid
flowchart TD
    P1["1.0 Xác thực & Hồ sơ<br/>(Auth & Member)"]
    P2["2.0 Tìm kiếm & Re-pricing<br/>(Search & Pricing Engine)"]
    P3["3.0 Đặt chỗ & Khóa ghế<br/>(Booking & Seat Lock)"]
    P4["4.0 Thanh toán & Xuất vé<br/>(Payment, Webhook & Ticketing)"]
    P5["5.0 Hậu mãi MMB & IROPS<br/>(Lookup, Refund, Exchange)"]
    P6["6.0 Quản trị, CSKH & Đối soát<br/>(Admin Ops & Reconciliation)"]

    D1[("D1: MySQL 8.0<br/>users, saved_passengers")]
    D2[("D2: MySQL 8.0<br/>airlines, airports, aircrafts,<br/>flights, fare_classes, seats")]
    D3[("D3: Redis Cache & Lock<br/>Fare Cache 15p / Seat Lock 30s / OTP")]
    D4[("D4: MySQL 8.0<br/>bookings, segments, passengers,<br/>tickets, ancillaries, promotions")]
    D5[("D5: MySQL 8.0<br/>payments, refund_exchange_requests,<br/>audit_logs")]

    P1 <--> D1
    P1 <--> D3
    P2 --> D2
    P2 <--> D3
    P3 <--> D2
    P3 <--> D3
    P3 <--> D4
    P4 <--> D4
    P4 <--> D5
    P5 <--> D4
    P5 <--> D5
    P6 <--> D1
    P6 <--> D2
    P6 <--> D4
    P6 <--> D5
```

---

## 2. Đặc tả Chi tiết I/O Flow theo 6 Luồng Nghiệp vụ

### 2.1. Flow 1 — Xác thực Tài khoản & Hồ sơ Thành viên (`FR-01`..`FR-05`, `SCR-08`..`SCR-10`)

| Bước / Màn hình | API Endpoint (`openapi.yaml`) | Đầu vào (Input & Validation) | Xử lý Nghiệp vụ (Process & Rules) | Tác động Lưu trữ (Data Store) | Đầu ra (Output & Error Cases) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1.1 Đăng ký tài khoản** (`SCR-08`) | `POST /auth/register` | `email`, `phone`, `fullName`, `password` (≥ 8 ký tự: hoa, thường, số, đặc biệt) | Kiểm tra trùng email/SĐT; hash mật khẩu bằng BCrypt; sinh OTP 6 số (TTL 3 phút); kiểm tra rate limit gửi OTP ≤ 5 lần/giờ (`FR-01`). | **W:** `users` (`PENDING_VERIFY`)<br>**W:** Redis (`otp:{userId}`, TTL 180s) | **201:** Gửi OTP qua Email/SMS.<br>**409:** Email/SĐT đã tồn tại.<br>**429:** Quá 5 lần gửi OTP/giờ. |
| **1.2 Xác thực OTP** (`SCR-08`) | `POST /auth/verify-otp` | `email` hoặc `phone`, `otpCode` (6 chữ số) | So khớp mã OTP trong Redis; xóa OTP sau khi dùng; kích hoạt tài khoản (`FR-01`). | **R/D:** Redis `otp:*`<br>**U:** `users.status = ACTIVE` | **200:** Xác thực thành công + JWT tokens.<br>**400:** OTP sai hoặc hết hạn. |
| **1.3 Đăng nhập & Refresh Token** (`SCR-08`) | `POST /auth/login`<br>`POST /auth/refresh` | `identifier` (Email/SĐT), `password` (hoặc `refreshToken`) | Kiểm tra trạng thái `LOCKED` (`locked_until > NOW()`); so sánh BCrypt; nếu sai tăng `failed_attempts`, đạt 5 lần khóa 15 phút (`FR-02`). Cấp JWT Access + Refresh Token. | **R/U:** `users` (`failed_attempts`, `locked_until`) | **200:** `accessToken`, `refreshToken`, `userProfile`.<br>**401:** Sai thông tin.<br>**423:** Tài khoản tạm khóa 15 phút. |
| **1.3b Đăng xuất** (`Header / Drawer / SCR-09`) | `POST /auth/logout` | Bearer `accessToken`; tùy chọn `refreshToken`, `allDevices` | Thu hồi `refreshToken` trong `auth_tokens` (hoặc toàn bộ phiên của user nếu `allDevices = true`); đưa `accessToken` hiện tại vào Redis blacklist đến hết `exp` (`FR-02`). | **R/U:** `auth_tokens` (`revoked_at`)<br>**W:** Redis (`jwt_blacklist:*`, TTL `exp - now`) | **200:** Đăng xuất thành công.<br>**401:** Access token thiếu, hết hạn hoặc đã bị thu hồi. |
| **1.4 Đăng nhập Google OAuth2** (`SCR-08`) | `POST /auth/oauth2/google` | `idToken` (Google OAuth2) | Xác thực `idToken` với Google JWKS; tìm theo email, nếu chưa tồn tại tự tạo `users` trạng thái `ACTIVE` (`FR-02`). | **R/W:** `users` | **200:** JWT tokens + user profile.<br>**401:** Token Google không hợp lệ. |
| **1.5 Quên & Đặt lại Mật khẩu** (`SCR-08`) | `POST /auth/forgot-password`<br>`POST /auth/reset-password` | `email` → `token`, `newPassword` | Sinh reset token dùng 1 lần (TTL 15 phút), gửi Email; khi reset: xác thực token, đổi `password_hash`, vô hiệu token ngay lập tức (`FR-03`). | **W/D:** Redis (`reset_token:*`, TTL 900s)<br>**U:** `users.password_hash` | **200:** Đã gửi email / Đổi mật khẩu thành công.<br>**400:** Token không hợp lệ hoặc hết hạn. |
| **1.6 Hồ sơ & Saved Passengers** (`SCR-09`) | `GET/PUT /member/profile`<br>`GET/POST /member/saved-passengers`<br>`DELETE /member/saved-passengers/{id}` | JWT `MEMBER`; thông tin khách (`title`, `lastName`, `firstName` in hoa không dấu, `dob`, `gender`, `nationality`, `documentNumber`, `passportExpiry`) | Validate `BR-06` (tên không dấu), mã hóa `documentNumber` bằng **AES-256** (`NFR-03`) trước khi lưu DB; kiểm tra quyền sở hữu `user_id` (`FR-04`). | **R/W/U/D:** `users`, `saved_passengers` | **200/201/204:** Hồ sơ, điểm thưởng, danh sách hành khách (giải mã/che số giấy tờ khi hiển thị).<br>**404:** Không tìm thấy. |
| **1.7 Lịch sử Đặt vé & Điểm thưởng** (`SCR-10`) | `GET /member/bookings` | JWT `MEMBER`, filter (`status`, `page`, `size`) | Truy vấn danh sách booking theo `user_id` sắp xếp `created_at DESC`; đối chiếu trạng thái chuyến bay (`DEPARTED`) để hiển thị điểm thưởng (`FR-05`). | **R:** `bookings`, `booking_segments`, `flights`, `users.loyalty_points` | **200:** Danh sách đơn đặt vé phân trang + tổng điểm thưởng. |

---

### 2.2. Flow 2 — Tìm kiếm Chuyến bay, Lịch giá rẻ & Re-pricing (`FR-06`..`FR-11`, `SCR-01`..`SCR-03`)

| Bước / Màn hình | API Endpoint (`openapi.yaml`) | Đầu vào (Input & Validation) | Xử lý Nghiệp vụ (Process & Rules) | Tác động Lưu trữ (Data Store) | Đầu ra (Output & Error Cases) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **2.1 Gợi ý Sân bay** (`SCR-01`) | `GET /public/airports` | `q` (từ khóa IATA 3 ký tự / tên thành phố / sân bay) | Tìm kiếm chỉ mục `idx_airports_search` (debounce 300ms ở FE). | **R:** `airports` (hoặc Redis cache) | **200:** Danh sách sân bay kèm `codeIata`, `cityName`, `countryCode`, `timezone`. |
| **2.2 Tìm kiếm & Lọc Chuyến bay** (`SCR-01` → `SCR-02`) | `POST /public/flights/search` | `tripType` (`ONE_WAY`/`ROUND_TRIP`/`MULTI_CITY` 2–5 chặng), `legs[]`, `adults ≥ 1`, `children`, `infants`, `cabinClass`, `filters`, `sortBy` | Kiểm tra `origin ≠ destination`, `returnDate ≥ departDate`, `ADT + CHD ≤ 9` (`BR-03`), `INF ≤ ADT` (`BR-02`), cut-off `≥ 3h` nội địa / `≥ 6h` quốc tế (`BR-04`), nối chuyến `MCT ≥ 90p/120p` (`BR-05`). Hợp nhất nội bộ + GDS (Circuit Breaker), cộng **Markup** (`FR-28`) ra giá **All-in**, áp dụng lọc `AND` (`FR-08`), quy đổi giờ địa phương (`BR-14`). SLA `p95 ≤ 2.0s` (`NFR-01`). | **R:** `flights`, `airlines`, `airports`, `flight_fare_classes`, Redis Cache | **200:** Danh sách hành trình All-in, bảng giá theo nhóm tuổi, metadata bộ lọc, tùy chọn chia sẻ link (TTL 60p, `FR-10`).<br>**400:** Vi phạm quy tắc tìm kiếm. |
| **2.3 Lịch giá rẻ** (`SCR-02`) | `GET /public/flights/fare-calendar` | `origin`, `destination`, `month` (`YYYY-MM`), `cabinClass` | Đọc giá All-in thấp nhất từng ngày từ Redis cache (refresh tối đa 15 phút, `FR-07`); fallback truy vấn `flights` + `flight_fare_classes`. | **R/W:** Redis (`fare_cal:*`, TTL 900s)<br>**R:** `flights`, `flight_fare_classes` | **200:** Ma trận ngày → mức giá All-in thấp nhất. |
| **2.4 Xem Điều kiện Vé** (`SCR-03`) | `GET /public/flights/{flightId}/fare-rules` | `flightId`, `fareClassId` (tùy chọn) | Trả về quyền lợi hành lý xách tay/ký gửi, điều kiện hoàn/đổi & phí đã chuẩn hóa tiếng Việt (`FR-09`). | **R:** `flight_fare_classes` | **200:** Danh sách Fare Family & Fare Rules tiếng Việt. |
| **2.5 Xác thực Giá & Tồn kho (Re-pricing)** (`SCR-03` → `SCR-04`) | `POST /public/flights/reprice` | `segments[]` (`flightId`, `fareClassId`, `expectedUnitPrice`), `passengerCounts` | Bắt buộc kiểm tra tồn kho (`seats_available ≥ ADT + CHD`) và giá thời gian thực với DB/GDS (`BR-09`, SLA `≤ 500ms`, `NFR-01`). So sánh giá hiện tại với `expectedUnitPrice`. | **R:** `flights`, `flight_fare_classes` + External GDS Reprice | **200 (`PRICE_UNCHANGED`):** Cho qua `SCR-04`.<br>**200 (`PRICE_CHANGED`):** Trả giá cũ vs. giá mới yêu cầu user xác nhận.<br>**409 (`SOLD_OUT`):** Hết chỗ, yêu cầu chọn lại. |

---

### 2.3. Flow 3 — Nhập Hành khách, Sơ đồ Ghế, Dịch vụ Bổ trợ & Tạo Booking (`FR-12`..`FR-16`, `SCR-04`..`SCR-05`)

| Bước / Màn hình | API Endpoint (`openapi.yaml`) | Đầu vào (Input & Validation) | Xử lý Nghiệp vụ (Process & Rules) | Tác động Lưu trữ (Data Store) | Đầu ra (Output & Error Cases) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **3.1 Tải Sơ đồ Ghế 2D** (`SCR-05`) | `GET /public/flights/{flightId}/seat-map` | `flightId`, `cabinClass` | Đọc cấu hình tàu bay `aircrafts.seat_map_config` (JSON) ghép với trạng thái `seat_inventories` (`AVAILABLE`/`LOCKED`/`BOOKED`/`BLOCKED`) và khóa tạm Redis đang hoạt động (`FR-13`). | **R:** `flights`, `aircrafts`, `seat_inventories`, Redis (`seat_lock:*`) | **200:** Ma trận hàng/cột ghế kèm loại ghế (`STANDARD`, `EXTRA_LEGROOM`, `EXIT_ROW`, `FRONT`), phí phụ thu và trạng thái. |
| **3.2 Khóa tạm Ghế 30s** (`SCR-05`) | `POST /public/flights/{flightId}/seats/hold` | `flightId`, `seatNumber`, `passengerType`, `passengerAge`, `sessionId` | Chặn chọn `EXIT_ROW` với `CHD`, `INF` đi kèm hoặc khách `≥ 60 tuổi` (`FR-13`). Thực thi **Redis Distributed Lock (Redlock)** `SET NX EX 30` chống tranh chấp (`NFR-04`). | **R:** `seat_inventories`<br>**W:** Redis (`seat_lock:{flightId}:{seat}`, TTL 30s) | **200:** Khóa tạm thành công (30s).<br>**409:** Ghế đang được người khác giữ hoặc đã đặt.<br>**422:** Không đủ điều kiện ngồi cửa thoát hiểm. |
| **3.3 Lấy Danh sách Ancillaries** (`SCR-05`) | `GET /public/flights/{flightId}/ancillaries` | `flightId`, `fareClassId` | Trả về các gói hành lý ký gửi (15–40kg), suất ăn (kiểm tra thời gian bay `≥ 60p`), bảo hiểm chuyến bay kèm giá (`FR-14`). | **R:** `flights`, `flight_fare_classes` (cấu hình ancillary) | **200:** Danh mục dịch vụ bổ trợ theo chặng. |
| **3.4 Khởi tạo Đơn Đặt chỗ (Create Booking)** (`SCR-05` → `SCR-06`) | `POST /public/bookings` | Header `Idempotency-Key`; `contact` (họ tên, email, SĐT), `segments[]`, `passengers[]` (tên in hoa `[A-Z ]`, DOB, CCCD/Hộ chiếu, `accompanyingAdtIndex`), `ancillaries[]`, `seatSelections[]`, `promoCode` (tùy chọn), `vatInvoiceInfo` (tùy chọn) | 1. Validate `BR-01` (tuổi theo từng chặng), `BR-02` (`1 INF ≤ 1 ADT`), `BR-03` (`≤ 9 khách`), `BR-06` (tên không dấu), `BR-07` (hộ chiếu quốc tế `≥ 6 tháng`).<br>2. Mã hóa `documentNumber` (AES-256).<br>3. Khóa ghế bằng **Optimistic Locking** (`seat_inventories.version`, `flight_fare_classes.version`) trong 1 DB Transaction ACID.<br>4. Áp dụng Voucher nếu có (`BR-11`).<br>5. Sinh mã PNR 6 ký tự in hoa duy nhất, gán trạng thái `PENDING_PAYMENT` và `ttl_expires_at = NOW() + 15 phút` (`BR-08`, `FR-16`). | **W:** `bookings`, `booking_segments`, `booking_passengers`, `booking_ancillaries`, `audit_logs`<br>**U:** `seat_inventories` (`LOCKED`), `flight_fare_classes` (`seats_available`), `promotions` (`used_count`) | **201:** `bookingCode` (PNR), `grandTotal`, `ttlExpiresAt`, bảng kê giá chi tiết.<br>**409:** Xung đột ghế (`ObjectOptimisticLockingFailureException`) → yêu cầu chọn lại ghế.<br>**422:** Lỗi validation hành khách/tuổi/hộ chiếu. |

---

### 2.4. Flow 4 — Voucher, Thanh toán, Webhook, Xuất vé & Xử lý Hết hạn TTL (`FR-15`..`FR-20`, `SCR-06`..`SCR-07`)

| Bước / Màn hình | API Endpoint / Background Job | Đầu vào (Input & Validation) | Xử lý Nghiệp vụ (Process & Rules) | Tác động Lưu trữ (Data Store) | Đầu ra (Output & Error Cases) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **4.1 Kiểm tra Mã giảm giá** (`SCR-06`) | `POST /public/vouchers/validate` | `promoCode`, `orderAmount`, `route`, `airlineCode` | Kiểm tra `is_active`, `start_date ≤ NOW() ≤ end_date`, `used_count < usage_limit`, `orderAmount ≥ min_order_value`, giới hạn `max_discount` (`FR-15`, `BR-11`). | **R:** `promotions` | **200:** `discountAmount`, `finalTotal`.<br>**400/422:** Mã hết hạn, hết lượt hoặc không đạt giá trị tối thiểu. |
| **4.2 Khởi tạo Thanh toán** (`SCR-06`) | `POST /public/payments/initiate` | Header `Idempotency-Key` (UUIDv4, `BR-10`); `bookingCode`, `paymentGateway` (`VNPAY_QR`/`MOMO`/`NAPAS_ATM`/`CARD_INTL`), `returnUrl` | Kiểm tra `booking.status == PENDING_PAYMENT` và `ttl_expires_at > NOW()`. Kiểm tra `payments.idempotency_key` chống trùng lặp. Tạo `transaction_ref`, ký HMAC-SHA256 gửi cổng thanh toán (`FR-17`, PCI-DSS SAQ-A). | **R:** `bookings`, `payments`<br>**W:** `payments` (`PENDING`) | **200:** `paymentUrl` / QR payload để redirect sang Cổng thanh toán.<br>**410:** Đơn đã `EXPIRED`. |
| **4.3 Tiếp nhận Webhook/IPN & Xuất vé Tự động** (System Async) | `POST /webhooks/payments/{gateway}` | Payload IPN từ VNPay/MoMo/Napas + Header chữ ký `HMAC-SHA256` | 1. Xác thực chữ ký HMAC-SHA256 (`FR-18`).<br>2. Nếu `payment.status == SUCCESS` (Duplicate IPN) → bỏ qua, trả `200 OK`.<br>3. Nếu `booking.status == EXPIRED` → chuyển `LATE_PAYMENT`, ghi cảnh báo khẩn CSKH (`BR-13`), **không xuất vé**.<br>4. Nếu hợp lệ: cập nhật `payments.status = SUCCESS`, `bookings.status = PAID_PENDING_TICKET`, đẩy sự kiện vào Async Worker gọi API GDS `Issue_Ticket`.<br>5. GDS thành công → lưu số vé 13 chữ số vào `tickets`, chuyển `TICKETED`, cập nhật `seat_inventories = BOOKED`, sinh PDF E-Ticket lưu S3 và gửi Email/SMS (`FR-19`).<br>6. GDS lỗi/timeout → chuyển `TICKETING_FAILED`, bắn cảnh báo Telegram/Slack & hàng đợi `ADM-03`. | **U:** `payments` (`raw_callback`, `paid_at`, `status`), `bookings.status`, `seat_inventories.status`<br>**W:** `tickets`, `audit_logs`, S3 PDF | **200 OK** (phản hồi Cổng thanh toán).<br>**Side Effects:** Email/SMS chứa PNR + PDF E-Ticket hoặc Alert CSKH (SLA 30p). |
| **4.4 Polling Trạng thái Xuất vé & Tải E-Ticket** (`SCR-07`) | `GET /public/bookings/{pnrCode}/status`<br>`GET /public/bookings/{pnrCode}/eticket.pdf` | `pnrCode` (6 ký tự), token/xác thực truy cập | FE polling mỗi 3 giây khi trạng thái là `PAID_PENDING_TICKET`; khi `TICKETED` trả danh sách số vé 13 chữ số và Presigned URL tải PDF từ S3 (`FR-19`). | **R:** `bookings`, `tickets`, S3 | **200:** Trạng thái đơn + danh sách số vé / luồng PDF E-Ticket. |
| **4.5 Đăng ký Hóa đơn VAT** (`SCR-06` / `SCR-12`) | `POST /public/bookings/{pnrCode}/vat-invoice` | `taxCode` (`^\d{10}(-\d{3})?$`), `companyName`, `address`, `email` | Kiểm tra trong vòng **72 giờ** kể từ `tickets.issued_at` (`BR-15`) và chưa xuất VAT; xác thực MST qua API E-Invoice (`FR-20`). | **R:** `bookings`, `tickets`<br>**U:** `bookings.vat_invoice_info` (JSON)<br>**W:** `audit_logs` | **200:** Xác nhận tiếp nhận/xuất hóa đơn điện tử.<br>**400/422:** Quá hạn 72 giờ hoặc MST không hợp lệ. |
| **4.6 Worker Hủy đơn Quá hạn TTL** (Background Job — mỗi 60s) | *Scheduled Worker* (Cron 60s) | Quét DB bằng index `idx_bookings_status_ttl` | Tìm `status = 'PENDING_PAYMENT' AND ttl_expires_at < NOW()`; chuyển `EXPIRED`; giải phóng `seat_inventories` (`LOCKED → AVAILABLE`) và cộng lại `flight_fare_classes.seats_available`, `promotions.used_count` (`BR-08`). | **U:** `bookings`, `seat_inventories`, `flight_fare_classes`, `promotions`<br>**W:** `audit_logs` | Giải phóng kho ghế tức thời, không giữ chỗ ảo. |

---

### 2.5. Flow 5 — Quản lý Đặt chỗ (MMB), Hoàn/Đổi vé & IROPS (`FR-21`..`FR-25`, `SCR-11`..`SCR-13`)

| Bước / Màn hình | API Endpoint (`openapi.yaml`) | Đầu vào (Input & Validation) | Xử lý Nghiệp vụ (Process & Rules) | Tác động Lưu trữ (Data Store) | Đầu ra (Output & Error Cases) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **5.1 Tra cứu Đặt chỗ Công khai** (`SCR-11` → `SCR-12`) | `POST /public/bookings/lookup` | `pnrCode` (`[A-Z0-9]{6}`), `lastName` hoặc `email` | So khớp PNR + `UPPER(last_name)` (qua `idx_booking_passengers_lastname`) hoặc `contact_email` không cần đăng nhập (`FR-21`). | **R:** `bookings`, `booking_segments`, `booking_passengers`, `tickets`, `booking_ancillaries`, `flights` | **200:** Chi tiết đơn đặt chỗ, hành trình, số vé, quyền thao tác (VAT, Add-on, Exchange, Refund, IROPS).<br>**404:** Không khớp thông tin. |
| **5.2 Gửi lại E-Ticket** (`SCR-12`) | `POST /public/bookings/{pnrCode}/resend-eticket` | `pnrCode`, `channel` (`EMAIL`/`SMS`) | Kiểm tra đơn `TICKETED`; kiểm tra rate limit Redis **tối đa 3 lần/giờ/PNR** (`FR-22`); gửi lại PDF E-Ticket về thông tin liên hệ gốc. | **R:** `bookings`<br>**R/W:** Redis (`resend_limit:{pnr}`, TTL 3600s) | **200:** Đã gửi lại vé.<br>**429:** Vượt quá 3 lần/giờ. |
| **5.3 Mua thêm Dịch vụ Bổ trợ sau Xuất vé** (`SCR-12`) | `POST /public/bookings/{pnrCode}/ancillaries` | `pnrCode`, danh sách `ancillaries[]` (Hành lý / Ghế / Suất ăn) theo hành khách & chặng | Kiểm tra `TICKETED` và thời gian tới giờ khởi hành **`> 4 giờ`** (`FR-23`); cấm giảm/hủy dịch vụ đã mua; tính phí phát sinh và khởi tạo thanh toán bổ sung. | **R:** `bookings`, `flights`<br>**W:** `booking_ancillaries`, `payments`, `audit_logs`<br>**U:** `bookings.total_ancillary`, `grand_total` | **200/201:** Đường dẫn thanh toán phát sinh & cập nhật dịch vụ sau khi thanh toán thành công. |
| **5.4 Xác nhận Lịch bay IROPS** (`SCR-12`) | `POST /public/bookings/{pnrCode}/irops/confirm` | `pnrCode`, `decision` (`ACCEPT_NEW_SCHEDULE` hoặc `REQUEST_FREE_CHANGE_REFUND`) | Kiểm tra `booking.status == SCHEDULE_CHANGED`. Nếu đồng ý → re-confirm trên GDS, trả về `TICKETED`. Nếu từ chối → mở luồng Hoàn/Đổi miễn phí (`is_involuntary = TRUE`). | **U:** `bookings.status`<br>**W:** `audit_logs` | **200:** Xác nhận thành công + gửi email hành trình cập nhật. |
| **5.5 Chiết tính & Yêu cầu Đổi lịch bay** (`SCR-13`) | `POST /public/bookings/{pnrCode}/exchange/quote`<br>`POST /public/bookings/{pnrCode}/exchange` | `pnrCode`, `segmentId`, `newFlightId`, `newFareClassId`, `passengerIds[]` | Kiểm tra Fare Rules (`exchangeable == TRUE`) & trước giờ bay `≥ 3–6h` (`FR-24`). Tính `Tổng phí đổi = exchange_fee + max(0, giá mới - giá cũ)` (không hoàn chênh lệch âm). Nếu tự động được → thanh toán & Reissue GDS (cấp số vé mới, vé cũ `EXCHANGED`); ngược lại tạo request đẩy sang `ADM-04`. | **R:** `bookings`, `flight_fare_classes`, `flights`<br>**W:** `refund_exchange_requests` (`EXCHANGE`), `payments`, `tickets` (mới), `audit_logs`<br>**U:** `bookings.status` (`CHANGE_REQUESTED` / `EXCHANGED` → `TICKETED`) | **200:** Bảng chiết tính phí đổi / Trạng thái yêu cầu đổi vé & số vé mới.<br>**422:** Hạng vé không hỗ trợ đổi hoặc quá sát giờ bay. |
| **5.6 Chiết tính & Yêu cầu Hoàn vé** (`SCR-13`) | `POST /public/bookings/{pnrCode}/refund/quote`<br>`POST /public/bookings/{pnrCode}/refund` | `pnrCode`, `passengerIds[]`, `reason`, `attachments[]` (nếu có) | Kiểm tra `refundable == TRUE` (hoặc `is_involuntary == TRUE` khi IROPS). Tự nguyện: `Tiền hoàn = Giá vé - refund_fee - Service Fee (BR-12)`. IROPS: `penalty_fee = 0`, hoàn 100%. Chuyển đơn sang `REFUND_REQUESTED` vào hàng đợi CSKH (`FR-25`). | **R:** `bookings`, `flight_fare_classes`<br>**W:** `refund_exchange_requests` (`REFUND`, `PENDING`), `audit_logs`<br>**U:** `bookings.status = REFUND_REQUESTED` | **200/201:** Bảng chiết tính số tiền hoàn dự kiến & mã yêu cầu hoàn.<br>**422:** Vé Non-refundable hoặc quá sát giờ bay. |

---

### 2.6. Flow 6 — Quản trị Vận hành, CSKH & Đối soát Tài chính (`FR-26`..`FR-37`, `ADM-01`..`ADM-11`)

| Bước / Màn hình | API Endpoint (`openapi.yaml`) | Đầu vào (Input & Validation) | Xử lý Nghiệp vụ (Process & Rules) | Tác động Lưu trữ (Data Store) | Đầu ra (Output & Error Cases) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **6.1 Dashboard Kinh doanh** (`ADM-01`) | `GET /admin/dashboard/summary` | JWT Admin (`CS_STAFF`/`OPS_ADMIN`/`SUPER_ADMIN`), `fromDate`, `toDate` | Tổng hợp GMV, Net Revenue, Conversion Rate, số vé đã xuất, Top tuyến bay, số đơn lỗi cần xử lý (cache/refresh 5 phút, `FR-35`). | **R:** `bookings`, `payments`, `tickets`, `flights` (hoặc Redis cache 5p) | **200:** Dữ liệu KPI & biểu đồ Dashboard. |
| **6.2 Tra cứu Booking & Audit Timeline** (`ADM-02`) | `GET /admin/bookings`<br>`GET /admin/bookings/{id}` | Bộ lọc (PNR, số vé, SĐT, email, họ tên, status, ngày tạo) | Tìm kiếm đa tiêu chí phân trang; trang chi tiết gom toàn bộ hành khách, giao dịch thanh toán (`payments`) và dòng thời gian `audit_logs` (`FR-31`). | **R:** `bookings`, `booking_segments`, `booking_passengers`, `tickets`, `payments`, `audit_logs` | **200:** Danh sách đơn / Chi tiết toàn diện + Audit Trail. |
| **6.3 Xử lý Hàng đợi Đơn lỗi** (`ADM-03`) | `GET /admin/bookings/exceptions`<br>`POST /admin/bookings/{id}/manual-ticket`<br>`POST /admin/bookings/{id}/force-refund` | JWT `CS_STAFF`/`OPS_ADMIN`/`SUPER_ADMIN`; `note` (`≥ 10 ký tự`), danh sách `ticketNumbers[]` (13 chữ số) hoặc lý do hoàn | Liệt kê đơn `TICKETING_FAILED` & `LATE_PAYMENT` (`FR-32`, `BR-13`).<br>• **Manual Ticket:** Ghi `tickets`, chuyển `TICKETED`, sinh PDF & gửi khách.<br>• **Force Refund 100%:** Gọi API Refund Cổng thanh toán, chuyển `REFUNDED`, thông báo khách. Ghi `audit_logs` bắt buộc. | **U:** `bookings`, `payments`, `seat_inventories`<br>**W:** `tickets`, `audit_logs` | **200:** Trạng thái mới + Email thông báo khách.<br>**400:** Thiếu ghi chú hoặc sai định dạng số vé 13 số. |
| **6.4 Duyệt Hàng đợi Hoàn / Đổi vé** (`ADM-04`) | `GET /admin/refund-exchange-requests`<br>`POST /admin/refund-exchange-requests/{id}/decision` | `decision` (`APPROVE`/`REJECT`), `approvedAmount`, `staffNote` (`≥ 10 ký tự`) | Thẩm định chi phí & phê duyệt (`FR-33`). Nếu `APPROVE` Refund → tự động gọi Gateway Refund API, cập nhật `APPROVED_REFUNDING → COMPLETED`, `bookings → REFUNDED`, `tickets → REFUNDED`. Nếu `REJECT` → trả đơn về `TICKETED`, gửi email lý do. | **U:** `refund_exchange_requests` (`approved_by`, `status`), `bookings`, `tickets`, `payments`<br>**W:** `audit_logs` | **200:** Kết quả phê duyệt/từ chối & gửi email tự động cho khách. |
| **6.5 Quản lý Danh mục, Lịch bay & Trạng thái IROPS** (`ADM-06`..`ADM-07`) | `GET /admin/airlines`<br>`GET /admin/aircrafts`<br>`GET/POST /admin/flights`<br>`PATCH /admin/flights/{id}/status` | JWT `OPS_ADMIN`/`SUPER_ADMIN`; thông tin chuyến bay, phân bổ ghế theo `Fare Class`, trạng thái (`ON_TIME`/`DELAYED`/`CANCELLED`) | Kiểm tra `departure ≠ arrival`, `arrival > departure` (`> 30p`), tổng ghế các `Fare Class ≤ aircraft.seat_capacity`, không giảm dưới số ghế `BOOKED` (`FR-26`, `FR-27`). Đổi sang `DELAYED (≥ 4h)` / `CANCELLED` kích hoạt gợi ý `ADM-05`. | **R/W/U:** `airlines`, `airports`, `aircrafts`, `flights`, `flight_fare_classes`, `seat_inventories`<br>**W:** `audit_logs` | **200/201:** Dữ liệu danh mục/lịch bay đã tạo hoặc cập nhật.<br>**409/422:** Vi phạm sức chứa hoặc ràng buộc active. |
| **6.6 Phát Thông báo IROPS Hàng loạt** (`ADM-05`) | `POST /admin/flights/{flightId}/irops-notify` | `flightId`, `templateCode`, `newDepartureTime`, `reason` | Quét toàn bộ booking `TICKETED` thuộc `flightId`, chuyển sang `SCHEDULE_CHANGED`, phát Email/SMS/ZNS hàng loạt kèm link tự phục vụ MMB (`FR-34`). | **R:** `bookings`, `booking_segments`<br>**U:** `bookings.status = SCHEDULE_CHANGED`<br>**W:** `audit_logs` | **200:** Tổng số khách bị ảnh hưởng, số lượng gửi thành công/thất bại. |
| **6.7 Xuất Báo cáo Đối soát 3 chiều** (`ADM-11`) | `GET /admin/reports/reconciliation/export` | JWT `SUPER_ADMIN` (hoặc quyền Finance), `fromDate`, `toDate`, `format` (`xlsx`/`csv`) | Khớp nối 3 chiều: `bookings` ↔ `payments` (sao kê cổng) ↔ báo cáo công nợ Hãng/BSPLink (`FR-36`), tự gắn tag `DISCREPANCY` cho dòng lệch. Nếu `> 10.000 dòng` chạy Async Job gửi link tải qua Email (`FR-37`). | **R:** `bookings`, `payments`, `tickets`, `refund_exchange_requests` | **200:** File `.xlsx`/`.csv` trực tiếp hoặc **202 Accepted** (Async Job ID). |
