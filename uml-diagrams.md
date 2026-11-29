# Bộ Biểu đồ UML Chuẩn nghề (UML Diagrams) – Flight Booking System (FBS)

**Dự án:** Website Đặt vé Máy bay – Flight Booking System (`FBS-WEB`)  
**Phiên bản:** 1.0 | **Ngày lập:** 29/11/2026 | **Định dạng:** Mermaid (render trực tiếp trên GitHub / VS Code)  
**Tài liệu tham chiếu:** [`srs.md`](./srs.md) · [`use-cases.md`](./use-cases.md) · [`database-design.md`](./database-design.md) · [`openapi.yaml`](./openapi.yaml) · [`erd.md`](./erd.md)

---

## 1. Biểu đồ Ca sử dụng (Use Case Diagrams)

### 1.1. Tổng quan Hệ thống (System Overview — 5 Actors & 14 Use Cases)

```mermaid
flowchart LR
    GUEST(["Khách vãng lai<br/>(GUEST)"])
    MEMBER(["Thành viên<br/>(MEMBER)"])
    CS(["CSKH & Xuất vé<br/>(CS_STAFF)"])
    OPS(["Vận hành & Giá<br/>(OPS_ADMIN)"])
    ADMIN(["Quản trị Hệ thống<br/>(SUPER_ADMIN)"])

    subgraph CustomerPortal["Cổng Khách hàng (Customer Portal)"]
        UC01(("UC-01: Tìm kiếm &<br/>Đặt vé End-to-End"))
        UC02(("UC-02: Thanh toán &<br/>Xuất vé Tự động"))
        UC03(("UC-03: Yêu cầu Hoàn /<br/>Đổi lịch bay"))
        UC04(("UC-04: Đăng ký, OTP,<br/>Đăng nhập & OAuth2"))
        UC05(("UC-05: Hồ sơ, Saved<br/>Passengers & Điểm"))
        UC06(("UC-06: Tra cứu PNR,<br/>Tải vé & Mua Add-on"))
        UC07(("UC-07: Đăng ký Xuất<br/>Hóa đơn VAT 72h"))
        UC08(("UC-08: Xác nhận<br/>Lịch bay IROPS"))
    end

    subgraph AdminPortal["Cổng Quản trị & CSKH (Admin Portal)"]
        UC09(("UC-09: Danh mục bay,<br/>Lịch bay & Kho ghế"))
        UC10(("UC-10: Markup, Voucher<br/>& CMS Nội dung"))
        UC11(("UC-11: Tra cứu & Xử lý<br/>Đơn lỗi FAILED/LATE"))
        UC12(("UC-12: Thẩm định & Duyệt<br/>Hoàn / Đổi vé"))
        UC13(("UC-13: Phát Thông báo<br/>IROPS Hàng loạt"))
        UC14(("UC-14: Dashboard &<br/>Đối soát 3 chiều"))
    end

    GUEST --> UC01
    GUEST --> UC02
    GUEST --> UC03
    GUEST --> UC04
    GUEST --> UC06
    GUEST --> UC07
    GUEST --> UC08

    MEMBER -.->|"Kế thừa quyền"| GUEST
    MEMBER --> UC05

    CS --> UC11
    CS --> UC12
    CS --> UC13
    CS --> UC14

    OPS --> UC09
    OPS --> UC10
    OPS --> UC11
    OPS --> UC12
    OPS --> UC13

    ADMIN -.->|"Toàn quyền"| OPS
    ADMIN --> UC14
```

### 1.2. Chi tiết Quan hệ `<<include>>` và `<<extend>>` Luồng Đặt vé Khách hàng

```mermaid
flowchart LR
    CUST(["Khách hàng<br/>(GUEST / MEMBER)"])
    PG(["Cổng Thanh toán<br/>(VNPay/MoMo/3DS2)"])
    GDS(["Hệ thống Hãng bay /<br/>GDS / NDC"])

    UC01(("UC-01: Tìm kiếm &<br/>Đặt vé"))
    INC1(("Re-pricing thời gian thực<br/>(BR-09)"))
    INC2(("Validate Tên/Tuổi/<br/>Hộ chiếu 6T"))
    INC3(("Khóa ghế 2 lớp<br/>Redis + Optimistic Lock"))
    EXT1(("Chọn nhanh từ<br/>Saved Passengers"))
    EXT2(("Chọn ghế 2D &<br/>Mua Ancillaries"))
    EXT3(("Áp dụng Voucher<br/>(BR-11)"))

    UC02(("UC-02: Thanh toán &<br/>Xuất vé Tự động"))
    INC4(("Kiểm tra Idempotency<br/>& TTL 15p"))
    INC5(("Xác thực Webhook<br/>HMAC-SHA256"))
    INC6(("Sinh PDF E-Ticket &<br/>Gửi Email/SMS"))
    EXT4(("Đăng ký Hóa đơn VAT<br/>(UC-07)"))

    CUST --> UC01
    CUST --> UC02
    UC01 -.->|"«include»"| INC1
    UC01 -.->|"«include»"| INC2
    UC01 -.->|"«include»"| INC3
    EXT1 -.->|"«extend»"| UC01
    EXT2 -.->|"«extend»"| UC01
    EXT3 -.->|"«extend»"| UC01

    UC02 -.->|"«include»"| INC4
    UC02 -.->|"«include»"| INC5
    UC02 -.->|"«include»"| INC6
    EXT4 -.->|"«extend»"| UC02

    INC1 --> GDS
    UC02 <--> PG
    UC02 <--> GDS
```

---

## 2. Biểu đồ Hoạt động (Activity Diagrams)

### 2.1. Quy trình Đặt vé & Re-pricing End-to-End (`SCR-01` → `SCR-06`)

```mermaid
flowchart TD
    START(["Bắt đầu"]) --> S1["SCR-01: Nhập hành trình<br/>(1 chiều / Khứ hồi / Multi-city),<br/>số khách ADT/CHD/INF"]
    S1 --> V1{"Hợp lệ BR-02, BR-03,<br/>BR-04, origin != dest?"}
    V1 -- "Không" --> E1["Hiển thị lỗi validation tại form"] --> S1
    V1 -- "Có" --> S2["SCR-02: Hiển thị chuyến bay giá All-in,<br/>Lịch giá rẻ & Bộ lọc AND"]
    S2 --> S3["Chọn chặng bay & Gói Fare Family (SCR-03)"]
    S3 --> MULTI{"Còn chặng về /<br/>chặng kế tiếp?"}
    MULTI -- "Có" --> S2
    MULTI -- "Không" --> REPRICE["Gọi API Re-pricing thực tế (BR-09, <= 500ms)"]
    REPRICE --> RP_RES{"Kết quả Re-pricing?"}
    RP_RES -- "Hết chỗ (SOLD_OUT)" --> E2["Popup báo hết chỗ → Refresh SCR-02"] --> S2
    RP_RES -- "Giá thay đổi" --> CONF{"Khách đồng ý giá mới?"}
    CONF -- "Không" --> S2
    CONF -- "Có" --> S4
    RP_RES -- "Giá giữ nguyên" --> S4["SCR-04: Nhập liên hệ & hành khách<br/>(hoặc chọn Saved Passengers)"]
    S4 --> V2{"Hợp lệ BR-01, BR-06,<br/>BR-07 (Hộ chiếu >= 6T)?"}
    V2 -- "Không" --> E3["Báo lỗi trường không hợp lệ"] --> S4
    V2 -- "Có" --> S5["SCR-05: Chọn ghế 2D (Redis Lock 30s)<br/>& Hành lý / Suất ăn / Bảo hiểm"]
    S5 --> CREATE["POST /public/bookings<br/>Optimistic Lock @Version & Tạo PNR"]
    CREATE --> LOCK_OK{"Khóa ghế DB thành công?"}
    LOCK_OK -- "Xung đột 409" --> E4["Toast lỗi ghế vừa có người đặt → Chọn lại ghế"] --> S5
    LOCK_OK -- "Thành công" --> S6["SCR-06: Trạng thái PENDING_PAYMENT<br/>Bật đồng hồ TTL 15 phút"]
    S6 --> END(["Chuyển sang Activity Thanh toán & Xuất vé"])
```

### 2.2. Quy trình Thanh toán, Webhook, Xuất vé & Xử lý Ngoại lệ (`SCR-06` → `SCR-07` / `ADM-03`)

```mermaid
flowchart TD
    START(["Booking ở trạng thái PENDING_PAYMENT<br/>(TTL 15 phút)"]) --> PROMO["Áp dụng Voucher / VAT (tùy chọn)<br/>& Chọn cổng thanh toán"]
    PROMO --> TTL1{"TTL còn hiệu lực?"}
    TTL1 -- "Hết hạn" --> EXP["Worker chuyển EXPIRED<br/>Giải phóng kho ghế"] --> END_EXP(["Kết thúc: EXPIRED"])
    TTL1 -- "Còn hạn" --> INIT["POST /public/payments/initiate<br/>kèm Idempotency-Key (BR-10)"]
    INIT --> GW["Redirect Cổng thanh toán<br/>(VNPay QR / MoMo / 3DS2)"]
    GW --> PAY_OK{"Thanh toán thành công?"}
    PAY_OK -- "Thất bại / Khách hủy" --> TTL2{"Còn TTL?"}
    TTL2 -- "Có" --> PROMO
    TTL2 -- "Không" --> EXP
    PAY_OK -- "Thành công" --> IPN["Nhận Webhook/IPN<br/>Xác thực HMAC-SHA256"]
    IPN --> DUP{"Duplicate IPN?"}
    DUP -- "Có" --> OK200(["Bỏ qua, trả 200 OK"])
    DUP -- "Không" --> LATE{"Booking đã EXPIRED?"}
    LATE -- "Có (BR-13)" --> S_LATE["Chuyển LATE_PAYMENT<br/>Cấm xuất vé tự động + Alert CSKH"] --> CS_ACT
    LATE -- "Không" --> PAID["Cập nhật PAID_PENDING_TICKET<br/>Đẩy Async Worker Issue vé GDS"]
    PAID --> GDS_OK{"GDS Issue thành công?"}
    GDS_OK -- "Có" --> TKT["Lưu số vé 13 chữ số, chuyển TICKETED<br/>Sinh PDF S3 + Gửi Email/SMS"] --> END_OK(["Kết thúc: SCR-07 TICKETED"])
    GDS_OK -- "Lỗi / Timeout" --> FAIL["Chuyển TICKETING_FAILED<br/>Alert khẩn CSKH (SLA 30p)"] --> CS_ACT["ADM-03: CSKH xử lý<br/>(Retry / Manual PNR / Force Refund 100%)"]
    CS_ACT --> CS_RES{"Quyết định CSKH?"}
    CS_RES -- "Xuất vé thành công" --> TKT
    CS_RES -- "Hoàn tiền 100%" --> REF["Gọi Gateway Refund → REFUNDED"] --> END_REF(["Kết thúc: REFUNDED"])
```

### 2.3. Quy trình Hậu mãi: Hoàn vé, Đổi vé & Sự cố Lịch bay IROPS (`SCR-12` → `SCR-13` / `ADM-04`)

```mermaid
flowchart TD
    START(["Booking TICKETED"]) --> IROPS_CHK{"Hãng thay đổi lịch bay<br/>(Delay >= 4h / Hủy)?"}
    IROPS_CHK -- "Có (IROPS)" --> MASS["ADM-05: Chuyển SCHEDULE_CHANGED<br/>Phát Email/SMS hàng loạt"]
    MASS --> USER_IR{"Lựa chọn của khách tại SCR-12?"}
    USER_IR -- "Đồng ý lịch mới" --> RECONF["Re-confirm GDS → TICKETED"] --> END1(["Hoàn tất"])
    USER_IR -- "Đổi / Hoàn miễn phí" --> INV_FLAG["Đặt is_involuntary = TRUE<br/>Phí phạt = 0, Hoàn 100%"] --> REQ_TYPE

    IROPS_CHK -- "Không (Tự nguyện)" --> LOOKUP["SCR-11/12: Tra cứu PNR + Họ/Email"]
    LOOKUP --> RULE{"Fare Rules cho phép &<br/>trước giờ bay >= 3-6h?"}
    RULE -- "Không" --> BLOCK["Vô hiệu hóa nút + hướng dẫn Hotline"] --> END1
    RULE -- "Có" --> REQ_TYPE{"Loại yêu cầu?"}

    REQ_TYPE -- "Đổi lịch bay" --> EX_Q["Chiết tính: Phí đổi + max(0, Giá mới - Giá cũ)"]
    EX_Q --> EX_PAY["Thanh toán phí chênh lệch"]
    EX_PAY --> AUTO_RE{"Tự động Reissue GDS?"}
    AUTO_RE -- "Có" --> REISS["Cấp số vé mới: EXCHANGED → TICKETED"] --> END1
    AUTO_RE -- "Không" --> Q_ADM["Tạo request CHANGE_REQUESTED → ADM-04"]

    REQ_TYPE -- "Hoàn vé" --> RF_Q["Chiết tính tiền hoàn<br/>(Trừ phí hãng & Service Fee nếu tự nguyện)"]
    RF_Q --> RF_SUB["Gửi yêu cầu → REFUND_REQUESTED"] --> Q_ADM

    Q_ADM --> CS_DEC{"ADM-04: CSKH thẩm định<br/>(nhập staff_note >= 10 ký tự)?"}
    CS_DEC -- "Từ chối" --> REJ["REJECTED → Trả về TICKETED + Email lý do"] --> END1
    CS_DEC -- "Phê duyệt (xác nhận 2 bước)" --> GW_RF["Gọi Gateway Refund API / Reissue<br/>Ghi approved_by & Audit Log"] --> DONE["COMPLETED → REFUNDED / TICKETED mới"] --> END1
```

---

## 3. Biểu đồ Tuần tự (Sequence Diagrams)

### 3.1. Tìm kiếm, Re-pricing & Khóa ghế 2 lớp (Redis Redlock + PostgreSQL Optimistic Lock)

```mermaid
sequenceDiagram
    autonumber
    actor User as Khách hàng (Web UI)
    participant API as FBS Spring Boot API
    participant Redis as Redis Cache & Lock
    participant DB as PostgreSQL 16
    participant GDS as Hãng bay / GDS

    User->>API: POST /public/flights/search
    API->>Redis: Kiểm tra cache tìm kiếm / Fare Calendar
    alt Cache Miss
        API->>DB: Query flights & flight_fare_classes (idx_flights_search)
        API->>GDS: Flight_Search (qua Circuit Breaker)
        GDS-->>API: Danh sách giá gốc & tồn kho
        API->>API: Cộng Markup 3 tầng → Giá All-in
        API->>Redis: Cache kết quả
    end
    API-->>User: 200 OK (Chuyến bay All-in + Giờ địa phương)

    User->>API: POST /public/flights/reprice (BR-09)
    API->>GDS: Price_Re-price (SLA <= 500ms)
    GDS-->>API: Giá & tồn kho thời gian thực
    API-->>User: 200 OK (PRICE_UNCHANGED hoặc PRICE_CHANGED)

    User->>API: POST /public/flights/{flightId}/seats/hold (Ghế 12A)
    API->>Redis: SET seat_lock:{flightId}:12A {sessionId} NX EX 30
    alt Ghế chưa bị giữ
        Redis-->>API: OK
        API-->>User: 200 OK (Giữ tạm 30 giây)
    else Ghế đang bị người khác giữ
        Redis-->>API: NIL
        API-->>User: 409 Conflict (Yêu cầu chọn ghế khác)
    end

    User->>API: POST /public/bookings (Idempotency-Key + Hành khách + Ghế 12A)
    API->>API: Validate BR-01..07 & Mã hóa AES-256 document_number
    API->>DB: BEGIN TRANSACTION
    API->>DB: UPDATE seat_inventories SET status='LOCKED', version=version+1 WHERE id=? AND version=?
    alt Optimistic Lock thành công (rows = 1)
        API->>DB: INSERT bookings (PENDING_PAYMENT, TTL=15m), segments, passengers, ancillaries, audit_logs
        API->>DB: COMMIT
        API-->>User: 201 Created (PNR + ttlExpiresAt)
    else Xung đột phiên bản (rows = 0)
        API->>DB: ROLLBACK
        API-->>User: 409 Conflict (Ghế vừa được đặt bởi người khác)
    end
```

### 3.2. Thanh toán Idempotent, Webhook HMAC-SHA256 & Xuất vé Bất đồng bộ

```mermaid
sequenceDiagram
    autonumber
    actor User as Khách hàng (Web UI)
    participant API as FBS Spring Boot API
    participant DB as PostgreSQL 16
    participant PG as Cổng Thanh toán
    participant Worker as Async Ticketing Worker
    participant GDS as Hãng bay / GDS
    participant S3 as AWS S3 & Email/SMS

    User->>API: POST /public/payments/initiate (Idempotency-Key)
    API->>DB: Kiểm tra booking = PENDING_PAYMENT & TTL > NOW()
    API->>DB: INSERT payments (PENDING, UNIQUE idempotency_key)
    API->>PG: Tạo phiên thanh toán (ký HMAC-SHA256)
    PG-->>API: paymentUrl / QR Code
    API-->>User: 200 OK (Redirect sang PG)

    User->>PG: Quét QR / Xác thực OTP / 3DS2
    PG-->>User: Redirect về SCR-07 (Chờ xuất vé)
    PG->>API: POST /webhooks/payments/{gateway} (IPN + HMAC-SHA256)

    API->>API: Xác thực chữ ký HMAC-SHA256 & kiểm tra Duplicate IPN
    API->>DB: UPDATE payments SET status='SUCCESS', paid_at=NOW()
    API->>DB: UPDATE bookings SET status='PAID_PENDING_TICKET'
    API->>Worker: Publish Event TicketIssueRequested(bookingId)
    API-->>PG: 200 OK (ACK IPN)

    loop Polling mỗi 3 giây tại SCR-07
        User->>API: GET /public/bookings/{pnrCode}/status
        API-->>User: PAID_PENDING_TICKET
    end

    Worker->>GDS: Issue_Ticket(PNR)
    alt Xuất vé thành công
        GDS-->>Worker: Danh sách số vé điện tử (13 chữ số)
        Worker->>DB: INSERT tickets (ISSUED), UPDATE bookings='TICKETED', seats='BOOKED', INSERT audit_logs
        Worker->>S3: Tạo PDF E-Ticket (IATA + QR) → Upload S3 & Gửi Email/SMS
        User->>API: GET /public/bookings/{pnrCode}/status
        API-->>User: 200 OK (TICKETED + Số vé + Presigned PDF URL)
    else GDS Timeout / Lỗi kho vé
        GDS-->>Worker: Error / Timeout
        Worker->>DB: UPDATE bookings='TICKETING_FAILED', INSERT audit_logs
        Worker->>S3: Bắn Alert khẩn Telegram/Slack & Hàng đợi ADM-03 (SLA 30p)
        User->>API: GET /public/bookings/{pnrCode}/status
        API-->>User: 200 OK (TICKETING_FAILED + Hotline hỗ trợ 30p)
    end
```

### 3.3. Worker Tự động Hủy đơn Quá hạn TTL (60s) & Ngoại lệ Thanh toán Muộn (`LATE_PAYMENT`)

```mermaid
sequenceDiagram
    autonumber
    participant Cron as Auto-Expiration Worker (60s)
    participant DB as PostgreSQL 16
    participant PG as Cổng Thanh toán
    participant API as FBS Webhook Handler
    participant CS as CSKH Portal (ADM-03)

    loop Định kỳ mỗi 60 giây
        Cron->>DB: SELECT id FROM bookings WHERE status='PENDING_PAYMENT' AND ttl_expires_at < NOW()
        DB-->>Cron: Danh sách booking quá hạn
        Cron->>DB: UPDATE bookings='EXPIRED', seat_inventories='AVAILABLE', seats_available+=N, audit_logs
    end

    Note over PG,API: Khách bấm xác nhận ngân hàng đúng giây cuối → IPN về trễ sau khi đơn EXPIRED
    PG->>API: POST /webhooks/payments/{gateway} (SUCCESS)
    API->>DB: Kiểm tra booking.status == EXPIRED
    API->>DB: UPDATE payments='SUCCESS', bookings='LATE_PAYMENT', INSERT audit_logs
    API->>CS: Priority Alert (LATE_PAYMENT — cấm tự xuất vé, BR-13)
    API-->>PG: 200 OK
    CS->>API: POST /admin/bookings/{id}/force-refund (note >= 10 chars)
    API->>PG: Gọi Refund API (Hoàn 100%)
    PG-->>API: Refund OK
    API->>DB: UPDATE bookings='REFUNDED', payments='REFUNDED', INSERT audit_logs
```

### 3.4. Thẩm định & Phê duyệt Hoàn vé trên Admin Portal (`ADM-04`)

```mermaid
sequenceDiagram
    autonumber
    actor Staff as CSKH (CS_STAFF)
    participant API as FBS Admin API
    participant DB as PostgreSQL 16
    participant PG as Cổng Thanh toán
    participant Notif as Email / SMS Service

    Staff->>API: GET /admin/refund-exchange-requests?status=PENDING
    API->>DB: Query refund_exchange_requests JOIN bookings
    DB-->>API: Danh sách yêu cầu kèm chiết tính
    API-->>Staff: 200 OK (Hiển thị bảng đối chiếu chi phí)

    Staff->>API: POST /admin/refund-exchange-requests/{id}/decision (APPROVE, staffNote, amount)
    API->>DB: UPDATE refund_exchange_requests SET status='APPROVED_REFUNDING', approved_by=staffId
    API->>PG: Refund API (transactionRef, refundAmount)
    PG-->>API: Refund Accepted / Success
    API->>DB: UPDATE refund_exchange_requests='COMPLETED', bookings='REFUNDED', tickets='REFUNDED', payments='REFUNDED'
    API->>DB: INSERT audit_logs (old_values, new_values, user_id, ip_address)
    API->>Notif: Gửi email xác nhận hoàn tiền (7–15 ngày làm việc)
    API-->>Staff: 200 OK (Phê duyệt thành công)
```

---

## 4. Biểu đồ Trạng thái (State Machine Diagrams)

### 4.1. Booking State Machine (Đầy đủ 13 Trạng thái theo `database-design.md`)

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Khách bắt đầu nhập form (SCR-04)
    DRAFT --> PENDING_PAYMENT : Tạo đơn, khóa ghế & bật TTL 15p

    PENDING_PAYMENT --> PAID_PENDING_TICKET : Webhook thanh toán SUCCESS (còn TTL)
    PENDING_PAYMENT --> EXPIRED : Worker 60s quét quá hạn TTL
    PENDING_PAYMENT --> CANCELLED : Khách chủ động hủy đơn

    EXPIRED --> LATE_PAYMENT : Webhook SUCCESS về sau khi EXPIRED (BR-13)
    EXPIRED --> [*]
    CANCELLED --> [*]

    PAID_PENDING_TICKET --> TICKETED : GDS Issue vé thành công (13 chữ số)
    PAID_PENDING_TICKET --> TICKETING_FAILED : GDS lỗi / timeout

    TICKETING_FAILED --> TICKETED : CSKH Retry hoặc Manual Ticket (ADM-03)
    TICKETING_FAILED --> REFUNDED : CSKH Force Refund 100%

    LATE_PAYMENT --> TICKETED : CSKH đặt lại chỗ & nhập vé thủ công
    LATE_PAYMENT --> REFUNDED : CSKH Force Refund 100%

    TICKETED --> SCHEDULE_CHANGED : Hãng đổi lịch / Hủy chuyến (IROPS)
    TICKETED --> CHANGE_REQUESTED : Khách gửi yêu cầu đổi vé (SCR-13)
    TICKETED --> REFUND_REQUESTED : Khách gửi yêu cầu hoàn vé (SCR-13)
    TICKETED --> CANCELLED : Void vé trong ngày (trước 23:59:59)

    SCHEDULE_CHANGED --> TICKETED : Khách đồng ý lịch bay mới
    SCHEDULE_CHANGED --> CHANGE_REQUESTED : Khách chọn đổi chuyến miễn phí
    SCHEDULE_CHANGED --> REFUND_REQUESTED : Khách chọn hoàn tiền 100% miễn phí

    CHANGE_REQUESTED --> EXCHANGED : Đổi vé / Reissue thành công
    CHANGE_REQUESTED --> TICKETED : CSKH từ chối yêu cầu đổi
    EXCHANGED --> TICKETED : Kích hoạt số vé E-Ticket mới

    REFUND_REQUESTED --> REFUNDED : CSKH phê duyệt & Gateway hoàn tiền OK
    REFUND_REQUESTED --> TICKETED : CSKH từ chối yêu cầu hoàn

    REFUNDED --> [*]
```

### 4.2. Trạng thái Kho ghế (`SeatInventory`) & Vé điện tử (`Ticket`)

```mermaid
stateDiagram-v2
    state "SeatInventory Status" as Seat {
        [*] --> AVAILABLE
        AVAILABLE --> LOCKED : Tạo Booking (Optimistic Lock)
        AVAILABLE --> BLOCKED : Admin khóa ghế vận hành
        LOCKED --> BOOKED : Xuất vé TICKETED thành công
        LOCKED --> AVAILABLE : Booking EXPIRED / CANCELLED / REFUNDED
        BOOKED --> AVAILABLE : Vé VOID / REFUNDED / EXCHANGED
        BLOCKED --> AVAILABLE : Admin mở lại ghế
    }

    state "Ticket Status" as Tkt {
        [*] --> ISSUED : GDS / Manual Issue 13 chữ số
        ISSUED --> VOID : Hủy Void trong ngày
        ISSUED --> EXCHANGED : Reissue sang số vé mới
        ISSUED --> REFUNDED : Hoàn tiền thành công
        VOID --> [*]
        EXCHANGED --> [*]
        REFUNDED --> [*]
    }
```

---

## 5. Biểu đồ Lớp Miền Nghiệp vụ (Domain Class Diagram)

```mermaid
classDiagram
    class User {
        +Long id
        +String email
        +String phone
        +String fullName
        +UserRole role
        +UserStatus status
        +Integer failedAttempts
        +Instant lockedUntil
        +Integer loyaltyPoints
        +isLocked() boolean
    }

    class SavedPassenger {
        +Long id
        +String title
        +String lastName
        +String firstName
        +LocalDate dob
        +String documentNumberEncrypted
        +LocalDate passportExpiry
    }

    class Airline {
        +Long id
        +String codeIata
        +String name
        +Boolean isActive
    }

    class Airport {
        +Long id
        +String codeIata
        +String cityName
        +String countryCode
        +String timezone
    }

    class Aircraft {
        +Long id
        +String modelName
        +Integer seatCapacity
        +Map seatMapConfig
    }

    class Flight {
        +Long id
        +String flightNumber
        +Instant departureTime
        +Instant arrivalTime
        +FlightStatus status
        +isWithinCutOff() boolean
    }

    class FlightFareClass {
        +Long id
        +CabinClass cabinClass
        +String classCode
        +BigDecimal baseFare
        +BigDecimal taxAmount
        +BigDecimal surcharge
        +Boolean refundable
        +Boolean exchangeable
        +Integer seatsAvailable
        +Long version
    }

    class SeatInventory {
        +Long id
        +String seatNumber
        +SeatType seatType
        +BigDecimal extraFee
        +SeatStatus status
        +Long version
        +lockSeat() void
        +releaseSeat() void
    }

    class Promotion {
        +Long id
        +String code
        +DiscountType discountType
        +BigDecimal discountValue
        +Integer usageLimit
        +Integer usedCount
        +calculateDiscount(orderTotal) BigDecimal
    }

    class Booking {
        +Long id
        +String bookingCode
        +BookingStatus status
        +BigDecimal grandTotal
        +String idempotencyKey
        +Instant ttlExpiresAt
        +Map vatInvoiceInfo
        +isExpired() boolean
        +canRequestVat() boolean
    }

    class BookingSegment {
        +Long id
        +Integer segmentOrder
    }

    class BookingPassenger {
        +Long id
        +PassengerType passengerType
        +String lastName
        +String firstName
        +LocalDate dob
        +String documentNumberEncrypted
        +validateAgeForDate(flightDate) boolean
    }

    class Ticket {
        +Long id
        +String ticketNumber
        +TicketStatus status
        +Instant issuedAt
    }

    class BookingAncillary {
        +Long id
        +AncillaryType ancillaryType
        +String ancillaryCode
        +BigDecimal amount
        +Map details
    }

    class Payment {
        +Long id
        +String paymentGateway
        +String transactionRef
        +String idempotencyKey
        +BigDecimal amount
        +PaymentStatus status
        +Map rawCallback
    }

    class RefundExchangeRequest {
        +Long id
        +RequestType requestType
        +Boolean isInvoluntary
        +BigDecimal penaltyFee
        +BigDecimal refundAmount
        +RefundRequestStatus status
        +String staffNote
    }

    class AuditLog {
        +Long id
        +String action
        +String entityName
        +Long entityId
        +Map oldValues
        +Map newValues
        +Instant createdAt
    }

    User "1" --> "0..*" SavedPassenger
    User "0..1" <-- "0..*" Booking
    User "0..1" <-- "0..*" RefundExchangeRequest : approvedBy
    User "0..1" <-- "0..*" AuditLog

    Airline "1" --> "0..*" Aircraft
    Airline "1" --> "0..*" Flight
    Aircraft "1" --> "0..*" Flight
    Airport "1" <-- "0..*" Flight : departure/arrival

    Flight "1" --> "1..*" FlightFareClass
    Flight "1" --> "0..*" SeatInventory
    Promotion "0..1" <-- "0..*" Booking

    Booking "1" *-- "1..*" BookingSegment
    Booking "1" *-- "1..*" BookingPassenger
    Booking "1" --> "0..*" Payment
    Booking "1" --> "0..*" RefundExchangeRequest

    BookingSegment --> Flight
    BookingSegment --> FlightFareClass
    BookingPassenger "0..1" <-- "0..1" BookingPassenger : accompanyingAdt
    BookingPassenger "1" --> "0..*" Ticket
    BookingSegment "1" --> "0..*" Ticket
    BookingPassenger "1" --> "0..*" BookingAncillary
    BookingSegment "1" --> "0..*" BookingAncillary
```

---

## 6. Biểu đồ Kiến trúc Thành phần & Triển khai (Component & Deployment Diagram)

```mermaid
flowchart TB
    subgraph Clients["Tầng Người dùng (TLS 1.3 HTTPS)"]
        WEB["Customer Web Responsive<br/>(Desktop / Tablet / Mobile)"]
        ADM["Admin & CSKH Portal<br/>(Back-office Web)"]
    end

    subgraph K8s["Kubernetes Cluster (Auto-scaling 2–20 Stateless Pods, CPU > 70%)"]
        GW["API Gateway / Ingress<br/>Rate Limiting + Bot Protection + JWT"]

        subgraph CoreApp["FBS Spring Boot 3.x Stateless Services"]
            AUTH["Auth & Member Module"]
            SEARCH["Search, Re-price & Pricing Engine"]
            BOOK["Booking, Seat Lock & MMB Engine"]
            PAY["Payment, Webhook & Refund Module"]
            OPS["Admin Ops, IROPS & 3-Way Recon"]
        end

        subgraph Workers["Background & Async Workers"]
            W_TTL["Auto-Expiration Job<br/>(Cron mỗi 60s)"]
            W_TKT["Async Ticketing & PDF Worker<br/>(Circuit Breaker + Retry)"]
            W_RPT["Async Report & Mass IROPS Worker"]
        end
    end

    subgraph DataLayer["Tầng Dữ liệu & Lưu trữ"]
        PGSQL[("PostgreSQL 16+<br/>17 Tables · Flyway · RPO <= 15p")]
        REDIS[("Redis Cluster<br/>Redlock 30s · Fare Cache 15p · OTP")]
        S3[("AWS S3 Private Storage<br/>PDF E-Ticket + Presigned URL")]
    end

    subgraph Observability["Giám sát (NFR-05)"]
        OBS["Prometheus + Grafana<br/>Jaeger Distributed Tracing<br/>Telegram/Slack Alert (> 1% fail/h)"]
    end

    subgraph External["Đối tác Tích hợp Ngoài"]
        GDS["Hãng bay / GDS / NDC"]
        PAYGW["VNPay / MoMo / Napas / 3DS2"]
        NOTIF["SendGrid / AWS SES / SMS-ZNS"]
        EINV["Viettel / VNPT E-Invoice"]
    end

    WEB --> GW
    ADM --> GW
    GW --> AUTH & SEARCH & BOOK & PAY & OPS

    AUTH & SEARCH & BOOK & PAY & OPS --> PGSQL
    AUTH & SEARCH & BOOK --> REDIS
    W_TTL & W_TKT & W_RPT --> PGSQL
    W_TKT --> S3

    SEARCH & BOOK & W_TKT <--> GDS
    PAY <--> PAYGW
    W_TKT & W_RPT --> NOTIF
    BOOK <--> EINV

    CoreApp -.-> OBS
    Workers -.-> OBS
```
