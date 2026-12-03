# Biểu đồ Quan hệ Thực thể & Từ điển Dữ liệu (ERD & Data Dictionary) – Flight Booking System (FBS)

**Dự án:** Website Đặt vé Máy bay – Flight Booking System (`FBS-WEB`)  
**Phiên bản:** 1.1 | **Ngày cập nhật:** 03/12/2026 | **Hệ quản trị CSDL:** MySQL 8.0+ (InnoDB, `utf8mb4_unicode_ci`)  
**Tài liệu tham chiếu:** [`database-design.md`](./database-design.md) · [`crud-matrix.md`](./crud-matrix.md) · [`srs.md`](./srs.md) · [`uml-diagrams.md`](./uml-diagrams.md)

---

## 1. Tổng quan Kiến trúc Dữ liệu (Conceptual Overview)

Cơ sở dữ liệu **FBS-WEB** gồm **17 bảng cốt lõi** chia thành **5 phân hệ nghiệp vụ**, tuân thủ các chuẩn kỹ thuật sau:
- **Khóa chính (Primary Key):** Thống nhất `BIGINT UNSIGNED AUTO_INCREMENT` (`id BIGINT UNSIGNED`) cho toàn bộ 17 bảng.
- **Thời gian (Timezone Standard — `BR-14`):** Lưu trữ `DATETIME(3)` theo chuẩn UTC; mỗi sân bay lưu `timezone` chuẩn IANA (ví dụ `Asia/Ho_Chi_Minh`) để quy đổi giờ địa phương tại tầng hiển thị.
- **Tiền tệ:** Dùng `DECIMAL(15, 2)` (tuyệt đối không dùng `FLOAT`/`DOUBLE`) tránh sai số làm tròn tài chính.
- **Chống xung đột đồng thời (`NFR-04`):** Cột `version BIGINT` (Optimistic Locking `version: true` trong Sequelize) trên `flight_fare_classes` và `seat_inventories`.
- **Idempotency & Bảo mật (`BR-10`, `NFR-03`):** `UNIQUE(idempotency_key)` trên `bookings` và `payments`; mã hóa **AES-256** cho `document_number` trên `saved_passengers` và `booking_passengers`; `audit_logs` bất biến (append-only).

---

## 2. Biểu đồ ERD Tổng thể (Full Logical ERD — 17 Bảng)

```mermaid
erDiagram
    users ||--o{ saved_passengers : "saves"
    users |o--o{ bookings : "places (nullable for Guest)"
    users |o--o{ refund_exchange_requests : "approves"
    users |o--o{ audit_logs : "performs"

    airlines ||--o{ aircrafts : "operates"
    airlines ||--o{ flights : "runs"
    aircrafts ||--o{ flights : "assigned to"
    airports ||--o{ flights : "departs from"
    airports ||--o{ flights : "arrives at"

    flights ||--|{ flight_fare_classes : "offers"
    flights ||--o{ seat_inventories : "has seats"
    flights ||--o{ booking_segments : "scheduled in"
    flight_fare_classes ||--o{ booking_segments : "priced by"

    promotions |o--o{ bookings : "discounts"

    bookings ||--|{ booking_segments : "contains"
    bookings ||--|{ booking_passengers : "includes"
    bookings ||--o{ payments : "paid by"
    bookings ||--o{ refund_exchange_requests : "requests"

    booking_passengers |o--o{ booking_passengers : "accompanies (INF to ADT)"
    booking_passengers ||--o{ tickets : "issued"
    booking_segments ||--o{ tickets : "covers"
    booking_passengers ||--o{ booking_ancillaries : "purchases"
    booking_segments ||--o{ booking_ancillaries : "applied to"
```

---

## 3. Biểu đồ ERD Chi tiết theo 5 Phân hệ (Physical ERD)

### 3.1. Phân hệ 1 — Tài khoản & Hành khách Thường xuyên (`users`, `saved_passengers`)

```mermaid
erDiagram
    users {
        bigint id PK
        varchar email UK "NOT NULL, max 120"
        varchar phone UK "nullable, max 20"
        varchar password_hash "BCrypt hash"
        varchar full_name "NOT NULL"
        varchar role "MEMBER | CS_STAFF | OPS_ADMIN | SUPER_ADMIN"
        varchar status "PENDING_VERIFY | ACTIVE | LOCKED | DISABLED"
        int failed_attempts "default 0"
        datetime locked_until "lock 15m after 5 fails"
        int loyalty_points "default 0"
        datetime created_at
        datetime updated_at
    }

    saved_passengers {
        bigint id PK
        bigint user_id FK "ON DELETE CASCADE"
        varchar title "MR | MS | MRS | MSTR | MISS"
        varchar last_name "UPPER ASCII"
        varchar first_name "UPPER ASCII"
        varchar gender "MALE | FEMALE | OTHER"
        date dob "NOT NULL"
        char nationality "ISO-2, default VN"
        varchar document_number "AES-256 encrypted"
        date passport_expiry "nullable"
        datetime created_at
    }

    users ||--o{ saved_passengers : "has saved"
```

### 3.2. Phân hệ 2 — Danh mục Hàng không, Lịch bay & Kho ghế

```mermaid
erDiagram
    airlines {
        bigint id PK
        char code_iata UK "2 chars, e.g. VN"
        varchar name "NOT NULL"
        varchar logo_url
        boolean is_active "default TRUE"
    }

    airports {
        bigint id PK
        char code_iata UK "3 chars, e.g. SGN"
        varchar city_name "NOT NULL"
        varchar airport_name "NOT NULL"
        char country_code "ISO-2"
        varchar timezone "IANA e.g. Asia/Ho_Chi_Minh"
    }

    aircrafts {
        bigint id PK
        bigint airline_id FK
        varchar model_name "e.g. A321neo"
        int seat_capacity "CHECK > 0"
        json seat_map_config "layout rows/cols/exit"
    }

    flights {
        bigint id PK
        varchar flight_number "e.g. VN240"
        bigint airline_id FK
        bigint aircraft_id FK
        bigint departure_airport_id FK "!= arrival"
        bigint arrival_airport_id FK "!= departure"
        varchar departure_terminal
        varchar arrival_terminal
        datetime departure_time "UTC"
        datetime arrival_time "UTC, > departure"
        varchar status "ON_TIME | DELAYED | CANCELLED | DEPARTED"
        datetime created_at
        datetime updated_at
    }

    flight_fare_classes {
        bigint id PK
        bigint flight_id FK "ON DELETE CASCADE"
        varchar cabin_class "ECONOMY | PREMIUM_ECONOMY | BUSINESS | FIRST"
        varchar class_code UK "unique with flight_id"
        varchar fare_family_name
        decimal base_fare "DECIMAL(15,2)"
        decimal tax_amount
        decimal surcharge
        int carry_on_kg "default 7"
        int checked_baggage_kg "default 0"
        boolean refundable
        boolean exchangeable
        decimal refund_fee
        decimal exchange_fee
        int seats_capacity
        int seats_available
        bigint version "Optimistic Lock"
    }

    seat_inventories {
        bigint id PK
        bigint flight_id FK "ON DELETE CASCADE"
        varchar seat_number UK "unique with flight_id"
        varchar cabin_class
        varchar seat_type "STANDARD | EXTRA_LEGROOM | EXIT_ROW | FRONT"
        decimal extra_fee
        varchar status "AVAILABLE | LOCKED | BOOKED | BLOCKED"
        bigint version "Sequelize version"
    }

    airlines ||--o{ aircrafts : "owns"
    airlines ||--o{ flights : "operates"
    aircrafts ||--o{ flights : "flies"
    airports ||--o{ flights : "departure"
    airports ||--o{ flights : "arrival"
    flights ||--|{ flight_fare_classes : "defines"
    flights ||--o{ seat_inventories : "allocates"
```

### 3.3. Phân hệ 3 — Đặt chỗ, Hành khách, Vé điện tử & Dịch vụ Bổ trợ

```mermaid
erDiagram
    bookings {
        bigint id PK
        char booking_code UK "6-char PNR"
        bigint user_id FK "nullable for Guest"
        bigint promotion_id FK "nullable"
        varchar contact_full_name
        varchar contact_email
        varchar contact_phone
        varchar status "13 BookingStatus states"
        decimal total_base_fare
        decimal total_tax
        decimal total_service_fee
        decimal total_ancillary
        decimal discount_amount
        decimal grand_total "CHECK >= 0"
        char currency "default VND"
        varchar idempotency_key UK "UUIDv4"
        datetime ttl_expires_at "15m TTL"
        json vat_invoice_info "nullable"
        datetime created_at
        datetime updated_at
    }

    booking_segments {
        bigint id PK
        bigint booking_id FK "ON DELETE CASCADE"
        bigint flight_id FK
        bigint fare_class_id FK
        int segment_order "CHECK >= 1"
    }

    booking_passengers {
        bigint id PK
        bigint booking_id FK "ON DELETE CASCADE"
        varchar passenger_type "ADT | CHD | INF"
        varchar title
        varchar last_name "UPPER ASCII"
        varchar first_name "UPPER ASCII"
        date dob
        varchar gender
        char nationality "default VN"
        varchar document_number "AES-256 encrypted"
        date passport_expiry
        bigint accompanying_adt_id FK "self-FK for INF"
    }

    tickets {
        bigint id PK
        bigint booking_passenger_id FK "ON DELETE CASCADE"
        bigint booking_segment_id FK "ON DELETE CASCADE"
        char ticket_number UK "13 digits"
        varchar status "ISSUED | VOID | REFUNDED | EXCHANGED"
        datetime issued_at
    }

    booking_ancillaries {
        bigint id PK
        bigint booking_passenger_id FK "ON DELETE CASCADE"
        bigint booking_segment_id FK "ON DELETE CASCADE"
        varchar ancillary_type "BAGGAGE | SEAT | MEAL | INSURANCE"
        varchar ancillary_code
        decimal amount "CHECK >= 0"
        json details "seatNumber or weightKg"
    }

    bookings ||--|{ booking_segments : "has segments"
    bookings ||--|{ booking_passengers : "has passengers"
    booking_passengers |o--o{ booking_passengers : "INF accompanies ADT"
    booking_passengers ||--o{ tickets : "owns"
    booking_segments ||--o{ tickets : "issued for"
    booking_passengers ||--o{ booking_ancillaries : "buys"
    booking_segments ||--o{ booking_ancillaries : "used on"
```

### 3.4. Phân hệ 4 & 5 — Thanh toán, Khuyến mãi, Hoàn/Đổi vé & Kiểm toán

```mermaid
erDiagram
    promotions {
        bigint id PK
        varchar code UK "max 40"
        varchar discount_type "FIXED | PERCENT"
        decimal discount_value "CHECK > 0"
        decimal min_order_value "default 0"
        decimal max_discount "nullable"
        int usage_limit "CHECK > 0"
        int used_count "default 0"
        datetime start_date
        datetime end_date "> start_date"
        boolean is_active "default TRUE"
    }

    payments {
        bigint id PK
        bigint booking_id FK
        varchar payment_gateway "VNPAY_QR | MOMO | NAPAS_ATM | CARD_INTL"
        varchar transaction_ref UK
        varchar gateway_trans_id
        varchar idempotency_key UK "UUIDv4"
        decimal amount "CHECK > 0"
        varchar status "PENDING | SUCCESS | FAILED | REFUNDED"
        json raw_callback "IPN payload"
        datetime paid_at
        datetime created_at
    }

    refund_exchange_requests {
        bigint id PK
        bigint booking_id FK
        varchar request_type "REFUND | EXCHANGE"
        boolean is_involuntary "TRUE if IROPS"
        decimal penalty_fee
        decimal fare_difference
        decimal refund_amount
        text reason
        varchar status "PENDING | APPROVED_REFUNDING | COMPLETED | REJECTED"
        bigint approved_by FK "users.id"
        text staff_note
        datetime created_at
        datetime updated_at
    }

    audit_logs {
        bigint id PK
        bigint user_id FK "nullable for System"
        varchar action "e.g. BOOKING_STATUS_CHANGED"
        varchar entity_name "e.g. bookings"
        bigint entity_id
        json old_values
        json new_values
        varchar ip_address
        datetime created_at "Append-only >= 5 yrs"
    }

    bookings {
        bigint id PK
        char booking_code UK
        bigint promotion_id FK
        varchar status
    }

    users {
        bigint id PK
        varchar email UK
        varchar role
    }

    promotions |o--o{ bookings : "applies to"
    bookings ||--o{ payments : "settled by"
    bookings ||--o{ refund_exchange_requests : "initiates"
    users |o--o{ refund_exchange_requests : "approves"
    users |o--o{ audit_logs : "triggers"
```

---

## 4. Ma trận Quan hệ Khóa ngoại & Hành vi Xóa (Foreign Key & Cardinality Matrix)

| # | Bảng Con (Child) | Cột FK | Bảng Cha (Parent) | Quan hệ (Cardinality) | Bắt buộc | `ON DELETE` | Ý nghĩa Nghiệp vụ |
| :-: | :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| 1 | `saved_passengers` | `user_id` | `users(id)` | `N : 1` | Có | `CASCADE` | Xóa người dùng sẽ dọn danh sách hành khách đã lưu |
| 2 | `aircrafts` | `airline_id` | `airlines(id)` | `N : 1` | Có | `RESTRICT` | Tàu bay thuộc sở hữu một hãng hàng không |
| 3 | `flights` | `airline_id` | `airlines(id)` | `N : 1` | Có | `RESTRICT` | Cấm xóa hãng đang có chuyến bay (`FR-26`) |
| 4 | `flights` | `aircraft_id` | `aircrafts(id)` | `N : 1` | Có | `RESTRICT` | Chuyến bay gắn với loại tàu bay & layout ghế |
| 5 | `flights` | `departure_airport_id` | `airports(id)` | `N : 1` | Có | `RESTRICT` | Sân bay đi (`departure ≠ arrival`) |
| 6 | `flights` | `arrival_airport_id` | `airports(id)` | `N : 1` | Có | `RESTRICT` | Sân bay đến (`departure ≠ arrival`) |
| 7 | `flight_fare_classes` | `flight_id` | `flights(id)` | `N : 1` | Có | `CASCADE` | Hạng vé thuộc từng chuyến bay cụ thể |
| 8 | `seat_inventories` | `flight_id` | `flights(id)` | `N : 1` | Có | `CASCADE` | Kho ghế chi tiết sinh từ `seat_map_config` theo chuyến |
| 9 | `bookings` | `user_id` | `users(id)` | `N : 0..1` | Không | `RESTRICT` | `NULL` nếu khách vãng lai (`GUEST`), có ID nếu `MEMBER` |
| 10 | `bookings` | `promotion_id` | `promotions(id)` | `N : 0..1` | Không | `RESTRICT` | Tối đa 1 mã giảm giá trên mỗi booking (`BR-11`) |
| 11 | `booking_segments` | `booking_id` | `bookings(id)` | `N : 1` | Có | `CASCADE` | Hỗ trợ Một chiều (1), Khứ hồi (2), Multi-city (2–5) |
| 12 | `booking_segments` | `flight_id` | `flights(id)` | `N : 1` | Có | `RESTRICT` | Bảo toàn lịch sử chuyến bay đã đặt |
| 13 | `booking_segments` | `fare_class_id` | `flight_fare_classes(id)` | `N : 1` | Có | `RESTRICT` | Khóa quyền lợi Fare Rules tại thời điểm đặt |
| 14 | `booking_passengers` | `booking_id` | `bookings(id)` | `N : 1` | Có | `CASCADE` | Hành khách trong cùng một mã PNR |
| 15 | `booking_passengers` | `accompanying_adt_id` | `booking_passengers(id)` | `0..1 : 1` | Không | `RESTRICT` | Self-FK gán 1 em bé (`INF`) ngồi cùng 1 người lớn (`ADT`, `BR-02`) |
| 16 | `tickets` | `booking_passenger_id` | `booking_passengers(id)` | `N : 1` | Có | `CASCADE` | Mỗi hành khách có 1 số vé 13 chữ số cho mỗi chặng |
| 17 | `tickets` | `booking_segment_id` | `booking_segments(id)` | `N : 1` | Có | `CASCADE` | Chặng bay tương ứng với số vé điện tử |
| 18 | `booking_ancillaries` | `booking_passenger_id` | `booking_passengers(id)` | `N : 1` | Có | `CASCADE` | Dịch vụ bổ trợ gắn với từng hành khách |
| 19 | `booking_ancillaries` | `booking_segment_id` | `booking_segments(id)` | `N : 1` | Có | `CASCADE` | Dịch vụ bổ trợ tách riêng theo từng chặng (`FR-14`) |
| 20 | `payments` | `booking_id` | `bookings(id)` | `N : 1` | Có | `RESTRICT` | Một booking có thể có nhiều lần thử thanh toán hoặc thanh toán thêm Add-on/Đổi vé |
| 21 | `refund_exchange_requests` | `booking_id` | `bookings(id)` | `N : 1` | Có | `RESTRICT` | Lịch sử yêu cầu hoàn/đổi gắn với đơn hàng |
| 22 | `refund_exchange_requests` | `approved_by` | `users(id)` | `N : 0..1` | Không | `RESTRICT` | Truy vết nhân viên CSKH/Admin phê duyệt (`FR-33`) |
| 23 | `audit_logs` | `user_id` | `users(id)` | `N : 0..1` | Không | `RESTRICT` | `NULL` nếu do tác vụ nền (Auto-Expiration Worker / Webhook) |

---

## 5. Từ điển Ràng buộc, Chỉ mục Hiệu năng & Cấu trúc JSON

### 5.1. Danh sách Chỉ mục (Indexes) Trọng yếu

| Tên Index | Bảng | Cột đánh chỉ mục | Mục đích & SLA phục vụ |
| :--- | :--- | :--- | :--- |
| `idx_saved_passengers_user` | `saved_passengers` | `(user_id)` | Tải nhanh danh sách hành khách đã lưu tại `SCR-04` & `SCR-09` |
| `idx_airports_search` | `airports` | `(code_iata, city_name)` | Autocomplete sân bay tại `SCR-01` |
| `idx_flights_search` | `flights` | `(departure_airport_id, arrival_airport_id, departure_time, status)` | Đảm bảo tìm kiếm chuyến bay `p95 ≤ 2.0s` (`NFR-01`) |
| `idx_seat_inv_flight_status` | `seat_inventories` | `(flight_id, status)` | Render Seat Map 2D và kiểm tra ghế trống tức thời (`SCR-05`) |
| `idx_bookings_status_ttl` | `bookings` | `(status, ttl_expires_at)` | Quét `PENDING_PAYMENT` quá hạn `O(log N)` mỗi 60 giây mà không khóa bảng |
| `idx_bookings_user` | `bookings` | `(user_id, created_at DESC)` | Phân trang lịch sử đặt vé của thành viên (`SCR-10`) |
| `idx_bookings_contact_email` | `bookings` | `(contact_email)` | Hỗ trợ tra cứu Public Lookup (`SCR-11`) & CSKH (`ADM-02`) |
| `idx_booking_passengers_lastname` | `booking_passengers` | `(UPPER(last_name))` | Tra cứu công khai `PNR + Họ` không phân biệt hoa thường (`FR-21`) |
| `idx_payments_booking` | `payments` | `(booking_id)` | Tổng hợp giao dịch thanh toán & đối soát 3 chiều (`FR-36`) |
| `idx_refund_req_status` | `refund_exchange_requests` | `(status, created_at)` | Sắp xếp hàng đợi duyệt Hoàn/Đổi FIFO tại `ADM-04` |
| `idx_audit_entity` | `audit_logs` | `(entity_name, entity_id, created_at DESC)` | Hiển thị Audit Timeline chi tiết từng đơn hàng tại `ADM-02` |

### 5.2. Chuẩn Cấu trúc Các Cột `JSON`

| Bảng & Cột | Cấu trúc JSON chuẩn | Ví dụ minh họa |
| :--- | :--- | :--- |
| `aircrafts.seat_map_config` | `{ rows, columns, exitRows[], cabins: [{ class, fromRow, toRow, layout }] }` | `{"rows": 32, "columns": ["A","B","C","D","E","F"], "exitRows": [12, 13]}` |
| `bookings.vat_invoice_info` | `{ taxCode, companyName, address, email, invoiceNumber, issuedAt }` | `{"taxCode": "0312345678", "companyName": "Cong ty ABC", "email": "kt@abc.vn"}` |
| `booking_ancillaries.details` | Tùy loại: `{ seatNumber }`, `{ weightKg }`, `{ mealCode, dietary }`, `{ policyNo }` | `{"seatNumber": "12A", "seatType": "EXIT_ROW"}` hoặc `{"weightKg": 20}` |
| `payments.raw_callback` | Toàn bộ payload IPN/Webhook gốc từ VNPay/MoMo/Napas để đối soát & điều tra lỗi | `{"vnp_TxnRef": "FBS2611...", "vnp_ResponseCode": "00", "vnp_BankCode": "NCB"}` |
| `audit_logs.old_values` / `new_values` | Snapshot trường thay đổi trước và sau tác vụ | `{"status": "PENDING_PAYMENT"}` → `{"status": "TICKETED", "pnr": "VN8X9K"}` |
