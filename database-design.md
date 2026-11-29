# Thiết kế Cơ sở dữ liệu (PostgreSQL DDL + Spring Boot JPA Entity) – Flight Booking System (FBS)

**Tài liệu tham chiếu:**  
- [SRS & Đặc tả Nghiệp vụ – Website Đặt vé Máy bay (Flight Booking System)](./srs.md) ([bản Word gốc](./srs-fbs-web.docx))  
- Biểu đồ Quan hệ Thực thể & Từ điển Dữ liệu (Mermaid ERD): [`erd.md`](./erd.md)  
- Ma trận CRUD & Phân quyền Dữ liệu: [`crud-matrix.md`](./crud-matrix.md)  
- API Contract: [`openapi.yaml`](./openapi.yaml)

**Công nghệ mục tiêu:** PostgreSQL 16+, Flyway Migration (`V1__init_fbs_schema.sql`), Spring Boot 3.x, Spring Data JPA (Hibernate 6), Lombok.

## 1. Tổng quan Quan hệ Thực thể (ERD Summary)

Hệ thống gồm **17 bảng cốt lõi** chia thành 5 nhóm nghiệp vụ:

| Nhóm | Danh sách Bảng | Đặc điểm Kỹ thuật chính |
| :--- | :--- | :--- |
| **Tài khoản & Hành khách** | `users`, `saved_passengers` | Mã hóa mật khẩu BCrypt, lưu danh sách hành khách thường xuyên. |
| **Danh mục & Lịch bay** | `airlines`, `airports`, `aircrafts`, `flights`, `flight_fare_classes`, `seat_inventories` | Lưu giờ bay theo `TIMESTAMPTZ` (UTC), lưu `timezone` trên `airports`, chống bán trùng ghế bằng cột `version` (Optimistic Lock) trên `seat_inventories`. |
| **Đặt chỗ & Vé điện tử** | `bookings`, `booking_segments`, `booking_passengers`, `tickets`, `booking_ancillaries` | Tách rõ `bookings` (PNR 6 ký tự) và `tickets` (số vé 13 chữ số), hỗ trợ đa chặng (Multi-city) và theo dõi `ttl_expires_at`. |
| **Thanh toán & Hậu mãi** | `payments`, `refund_exchange_requests`, `promotions` | Ràng buộc `UNIQUE(idempotency_key)` trên `payments` chống trừ tiền 2 lần (BR-10). |
| **Giám sát & Kiểm toán** | `audit_logs` | Bảng bất biến (append-only) lưu `old_values` và `new_values` dạng `JSONB` (NFR-03). |

## 2. Script PostgreSQL DDL (`V1__init_fbs_schema.sql`)

```sql
-- ============================================================================
-- Flight Booking System (FBS) - PostgreSQL 16+ Schema (Flyway V1)
-- ============================================================================

-- 1. USERS & SAVED PASSENGERS
CREATE TABLE users (
    id              BIGSERIAL PRIMARY KEY,
    email           VARCHAR(120) NOT NULL UNIQUE,
    phone           VARCHAR(20) UNIQUE,
    password_hash   VARCHAR(255) NOT NULL,
    full_name       VARCHAR(120) NOT NULL,
    role            VARCHAR(30) NOT NULL DEFAULT 'MEMBER'
                    CHECK (role IN ('MEMBER', 'CS_STAFF', 'OPS_ADMIN', 'SUPER_ADMIN')),
    status          VARCHAR(20) NOT NULL DEFAULT 'PENDING_VERIFY'
                    CHECK (status IN ('PENDING_VERIFY', 'ACTIVE', 'LOCKED', 'DISABLED')),
    failed_attempts INT NOT NULL DEFAULT 0,
    locked_until    TIMESTAMPTZ,
    loyalty_points  INT NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE saved_passengers (
    id                BIGSERIAL PRIMARY KEY,
    user_id           BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title             VARCHAR(10) NOT NULL,
    last_name         VARCHAR(50) NOT NULL,
    first_name        VARCHAR(50) NOT NULL,
    gender            VARCHAR(10) NOT NULL CHECK (gender IN ('MALE', 'FEMALE', 'OTHER')),
    dob               DATE NOT NULL,
    nationality       CHAR(2) NOT NULL DEFAULT 'VN',
    document_number   VARCHAR(255), -- Lưu dạng mã hóa AES-256 ở tầng ứng dụng
    passport_expiry   DATE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_saved_passengers_user ON saved_passengers(user_id);

-- 2. AIRLINES, AIRPORTS, AIRCRAFTS
CREATE TABLE airlines (
    id          BIGSERIAL PRIMARY KEY,
    code_iata   CHAR(2) NOT NULL UNIQUE,
    name        VARCHAR(120) NOT NULL,
    logo_url    VARCHAR(255),
    is_active   BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE airports (
    id            BIGSERIAL PRIMARY KEY,
    code_iata     CHAR(3) NOT NULL UNIQUE,
    city_name     VARCHAR(100) NOT NULL,
    airport_name  VARCHAR(150) NOT NULL,
    country_code  CHAR(2) NOT NULL,
    timezone      VARCHAR(50) NOT NULL -- IANA timezone, vd: Asia/Ho_Chi_Minh
);
CREATE INDEX idx_airports_search ON airports(code_iata, city_name);

CREATE TABLE aircrafts (
    id               BIGSERIAL PRIMARY KEY,
    airline_id       BIGINT NOT NULL REFERENCES airlines(id),
    model_name       VARCHAR(80) NOT NULL,
    seat_capacity    INT NOT NULL CHECK (seat_capacity > 0),
    seat_map_config  JSONB NOT NULL -- Cấu hình layout hàng/cột/ghế thoát hiểm
);

-- 3. FLIGHTS, FARE CLASSES & SEAT INVENTORIES
CREATE TABLE flights (
    id                    BIGSERIAL PRIMARY KEY,
    flight_number         VARCHAR(15) NOT NULL,
    airline_id            BIGINT NOT NULL REFERENCES airlines(id),
    aircraft_id           BIGINT NOT NULL REFERENCES aircrafts(id),
    departure_airport_id  BIGINT NOT NULL REFERENCES airports(id),
    arrival_airport_id    BIGINT NOT NULL REFERENCES airports(id),
    departure_terminal    VARCHAR(10),
    arrival_terminal      VARCHAR(10),
    departure_time        TIMESTAMPTZ NOT NULL, -- Lưu UTC
    arrival_time          TIMESTAMPTZ NOT NULL, -- Lưu UTC
    status                VARCHAR(20) NOT NULL DEFAULT 'ON_TIME'
                          CHECK (status IN ('ON_TIME', 'DELAYED', 'CANCELLED', 'DEPARTED')),
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT chk_flight_airports CHECK (departure_airport_id <> arrival_airport_id),
    CONSTRAINT chk_flight_times CHECK (arrival_time > departure_time)
);
CREATE INDEX idx_flights_search ON flights(departure_airport_id, arrival_airport_id, departure_time, status);

CREATE TABLE flight_fare_classes (
    id                  BIGSERIAL PRIMARY KEY,
    flight_id           BIGINT NOT NULL REFERENCES flights(id) ON DELETE CASCADE,
    cabin_class         VARCHAR(20) NOT NULL CHECK (cabin_class IN ('ECONOMY', 'PREMIUM_ECONOMY', 'BUSINESS', 'FIRST')),
    class_code          VARCHAR(20) NOT NULL, -- VD: ECO_LITE, ECO_FLEX, BUS_FLEX
    fare_family_name    VARCHAR(80) NOT NULL,
    base_fare           NUMERIC(15, 2) NOT NULL CHECK (base_fare >= 0),
    tax_amount          NUMERIC(15, 2) NOT NULL DEFAULT 0,
    surcharge           NUMERIC(15, 2) NOT NULL DEFAULT 0,
    carry_on_kg         INT NOT NULL DEFAULT 7,
    checked_baggage_kg  INT NOT NULL DEFAULT 0,
    refundable          BOOLEAN NOT NULL DEFAULT FALSE,
    exchangeable        BOOLEAN NOT NULL DEFAULT TRUE,
    refund_fee          NUMERIC(15, 2) NOT NULL DEFAULT 0,
    exchange_fee        NUMERIC(15, 2) NOT NULL DEFAULT 0,
    seats_capacity      INT NOT NULL CHECK (seats_capacity >= 0),
    seats_available     INT NOT NULL CHECK (seats_available >= 0),
    version             BIGINT NOT NULL DEFAULT 0, -- Optimistic Locking
    CONSTRAINT uq_flight_fare_code UNIQUE (flight_id, class_code)
);

CREATE TABLE seat_inventories (
    id           BIGSERIAL PRIMARY KEY,
    flight_id    BIGINT NOT NULL REFERENCES flights(id) ON DELETE CASCADE,
    seat_number  VARCHAR(5) NOT NULL, -- VD: 12A
    cabin_class  VARCHAR(20) NOT NULL,
    seat_type    VARCHAR(20) NOT NULL DEFAULT 'STANDARD'
                 CHECK (seat_type IN ('STANDARD', 'EXTRA_LEGROOM', 'EXIT_ROW', 'FRONT')),
    extra_fee    NUMERIC(15, 2) NOT NULL DEFAULT 0,
    status       VARCHAR(20) NOT NULL DEFAULT 'AVAILABLE'
                 CHECK (status IN ('AVAILABLE', 'LOCKED', 'BOOKED', 'BLOCKED')),
    version      BIGINT NOT NULL DEFAULT 0, -- JPA @Version chống double-booking
    CONSTRAINT uq_flight_seat UNIQUE (flight_id, seat_number)
);
CREATE INDEX idx_seat_inv_flight_status ON seat_inventories(flight_id, status);

-- 4. PROMOTIONS (VOUCHERS)
CREATE TABLE promotions (
    id               BIGSERIAL PRIMARY KEY,
    code             VARCHAR(40) NOT NULL UNIQUE,
    discount_type    VARCHAR(20) NOT NULL CHECK (discount_type IN ('FIXED', 'PERCENT')),
    discount_value   NUMERIC(15, 2) NOT NULL CHECK (discount_value > 0),
    min_order_value  NUMERIC(15, 2) NOT NULL DEFAULT 0,
    max_discount     NUMERIC(15, 2),
    usage_limit      INT NOT NULL CHECK (usage_limit > 0),
    used_count       INT NOT NULL DEFAULT 0,
    start_date       TIMESTAMPTZ NOT NULL,
    end_date         TIMESTAMPTZ NOT NULL,
    is_active        BOOLEAN NOT NULL DEFAULT TRUE,
    CONSTRAINT chk_promo_dates CHECK (end_date > start_date)
);

-- 5. BOOKINGS, SEGMENTS, PASSENGERS, TICKETS, ANCILLARIES
CREATE TABLE bookings (
    id                 BIGSERIAL PRIMARY KEY,
    booking_code       CHAR(6) NOT NULL UNIQUE, -- Mã PNR 6 ký tự in hoa
    user_id            BIGINT REFERENCES users(id), -- NULL nếu khách vãng lai (Guest)
    promotion_id       BIGINT REFERENCES promotions(id),
    contact_full_name  VARCHAR(120) NOT NULL,
    contact_email      VARCHAR(120) NOT NULL,
    contact_phone      VARCHAR(20) NOT NULL,
    status             VARCHAR(30) NOT NULL DEFAULT 'PENDING_PAYMENT'
                       CHECK (status IN (
                           'DRAFT', 'PENDING_PAYMENT', 'PAID_PENDING_TICKET',
                           'TICKETED', 'TICKETING_FAILED', 'LATE_PAYMENT',
                           'EXPIRED', 'CANCELLED', 'SCHEDULE_CHANGED',
                           'CHANGE_REQUESTED', 'EXCHANGED',
                           'REFUND_REQUESTED', 'REFUNDED'
                       )),
    total_base_fare    NUMERIC(15, 2) NOT NULL DEFAULT 0,
    total_tax          NUMERIC(15, 2) NOT NULL DEFAULT 0,
    total_service_fee  NUMERIC(15, 2) NOT NULL DEFAULT 0,
    total_ancillary    NUMERIC(15, 2) NOT NULL DEFAULT 0,
    discount_amount    NUMERIC(15, 2) NOT NULL DEFAULT 0,
    grand_total        NUMERIC(15, 2) NOT NULL CHECK (grand_total >= 0),
    currency           CHAR(3) NOT NULL DEFAULT 'VND',
    idempotency_key    VARCHAR(64) NOT NULL UNIQUE,
    ttl_expires_at     TIMESTAMPTZ NOT NULL,
    vat_invoice_info   JSONB, -- {taxCode, companyName, address, email, issuedAt}
    created_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at         TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_bookings_status_ttl ON bookings(status, ttl_expires_at);
CREATE INDEX idx_bookings_user ON bookings(user_id, created_at DESC);
CREATE INDEX idx_bookings_contact_email ON bookings(contact_email);

CREATE TABLE booking_segments (
    id             BIGSERIAL PRIMARY KEY,
    booking_id     BIGINT NOT NULL REFERENCES bookings(id) ON DELETE CASCADE,
    flight_id      BIGINT NOT NULL REFERENCES flights(id),
    fare_class_id  BIGINT NOT NULL REFERENCES flight_fare_classes(id),
    segment_order  INT NOT NULL CHECK (segment_order >= 1)
);
CREATE INDEX idx_booking_segments_booking ON booking_segments(booking_id);

CREATE TABLE booking_passengers (
    id                    BIGSERIAL PRIMARY KEY,
    booking_id            BIGINT NOT NULL REFERENCES bookings(id) ON DELETE CASCADE,
    passenger_type        VARCHAR(10) NOT NULL CHECK (passenger_type IN ('ADT', 'CHD', 'INF')),
    title                 VARCHAR(10) NOT NULL,
    last_name             VARCHAR(50) NOT NULL,
    first_name            VARCHAR(50) NOT NULL,
    dob                   DATE NOT NULL,
    gender                VARCHAR(10) NOT NULL,
    nationality           CHAR(2) NOT NULL DEFAULT 'VN',
    document_number       VARCHAR(255), -- AES-256 encrypted
    passport_expiry       DATE,
    accompanying_adt_id   BIGINT REFERENCES booking_passengers(id) -- Gán ADT cho INF
);
CREATE INDEX idx_booking_passengers_booking ON booking_passengers(booking_id);
CREATE INDEX idx_booking_passengers_lastname ON booking_passengers(UPPER(last_name));

CREATE TABLE tickets (
    id                    BIGSERIAL PRIMARY KEY,
    booking_passenger_id  BIGINT NOT NULL REFERENCES booking_passengers(id) ON DELETE CASCADE,
    booking_segment_id    BIGINT NOT NULL REFERENCES booking_segments(id) ON DELETE CASCADE,
    ticket_number         CHAR(13) NOT NULL UNIQUE, -- Số vé điện tử 13 chữ số
    status                VARCHAR(20) NOT NULL DEFAULT 'ISSUED'
                          CHECK (status IN ('ISSUED', 'VOID', 'REFUNDED', 'EXCHANGED')),
    issued_at             TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE booking_ancillaries (
    id                    BIGSERIAL PRIMARY KEY,
    booking_passenger_id  BIGINT NOT NULL REFERENCES booking_passengers(id) ON DELETE CASCADE,
    booking_segment_id    BIGINT NOT NULL REFERENCES booking_segments(id) ON DELETE CASCADE,
    ancillary_type        VARCHAR(20) NOT NULL CHECK (ancillary_type IN ('BAGGAGE', 'SEAT', 'MEAL', 'INSURANCE')),
    ancillary_code        VARCHAR(40) NOT NULL,
    amount                NUMERIC(15, 2) NOT NULL CHECK (amount >= 0),
    details               JSONB -- VD: {"seatNumber": "12A"} hoặc {"weightKg": 20}
);

-- 6. PAYMENTS & REFUND/EXCHANGE REQUESTS
CREATE TABLE payments (
    id                  BIGSERIAL PRIMARY KEY,
    booking_id          BIGINT NOT NULL REFERENCES bookings(id),
    payment_gateway     VARCHAR(30) NOT NULL, -- VNPAY_QR, MOMO, NAPAS_ATM, CARD_INTL
    transaction_ref     VARCHAR(100) NOT NULL UNIQUE,
    gateway_trans_id    VARCHAR(100),
    idempotency_key     VARCHAR(64) NOT NULL UNIQUE,
    amount              NUMERIC(15, 2) NOT NULL CHECK (amount > 0),
    status              VARCHAR(20) NOT NULL DEFAULT 'PENDING'
                        CHECK (status IN ('PENDING', 'SUCCESS', 'FAILED', 'REFUNDED')),
    raw_callback        JSONB,
    paid_at             TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_payments_booking ON payments(booking_id);

CREATE TABLE refund_exchange_requests (
    id                BIGSERIAL PRIMARY KEY,
    booking_id        BIGINT NOT NULL REFERENCES bookings(id),
    request_type      VARCHAR(20) NOT NULL CHECK (request_type IN ('REFUND', 'EXCHANGE')),
    is_involuntary    BOOLEAN NOT NULL DEFAULT FALSE, -- TRUE nếu do IROPS
    penalty_fee       NUMERIC(15, 2) NOT NULL DEFAULT 0,
    fare_difference   NUMERIC(15, 2) NOT NULL DEFAULT 0,
    refund_amount     NUMERIC(15, 2) NOT NULL DEFAULT 0,
    reason            TEXT NOT NULL,
    status            VARCHAR(30) NOT NULL DEFAULT 'PENDING'
                      CHECK (status IN ('PENDING', 'APPROVED_REFUNDING', 'COMPLETED', 'REJECTED')),
    approved_by       BIGINT REFERENCES users(id),
    staff_note        TEXT,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_refund_req_status ON refund_exchange_requests(status, created_at);

-- 7. AUDIT LOGS (APPEND-ONLY)
CREATE TABLE audit_logs (
    id           BIGSERIAL PRIMARY KEY,
    user_id      BIGINT REFERENCES users(id),
    action       VARCHAR(60) NOT NULL, -- VD: BOOKING_STATUS_CHANGED, REFUND_APPROVED
    entity_name  VARCHAR(60) NOT NULL,
    entity_id    BIGINT NOT NULL,
    old_values   JSONB,
    new_values   JSONB,
    ip_address   VARCHAR(45),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_audit_entity ON audit_logs(entity_name, entity_id, created_at DESC);
```

## 3. Spring Boot 3.x JPA Entities Trọng tâm

### 3.1. `SeatInventory.java` (Optimistic Locking chống đặt trùng ghế)

```java
package com.fbs.flight.entity;

import jakarta.persistence.*;
import lombok.*;
import java.math.BigDecimal;

@Entity
@Table(
    name = "seat_inventories",
    uniqueConstraints = @UniqueConstraint(name = "uq_flight_seat", columnNames = {"flight_id", "seat_number"})
)
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class SeatInventory {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "flight_id", nullable = false)
    private Flight flight;

    @Column(name = "seat_number", nullable = false, length = 5)
    private String seatNumber;

    @Column(name = "cabin_class", nullable = false, length = 20)
    private String cabinClass;

    @Enumerated(EnumType.STRING)
    @Column(name = "seat_type", nullable = false, length = 20)
    private SeatType seatType;

    @Column(name = "extra_fee", nullable = false, precision = 15, scale = 2)
    private BigDecimal extraFee = BigDecimal.ZERO;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private SeatStatus status = SeatStatus.AVAILABLE;

    @Version
    @Column(nullable = false)
    private Long version; // Tự động ném ObjectOptimisticLockingFailureException khi tranh chấp ghế

    public enum SeatType { STANDARD, EXTRA_LEGROOM, EXIT_ROW, FRONT }
    public enum SeatStatus { AVAILABLE, LOCKED, BOOKED, BLOCKED }
}
```

### 3.2. `Booking.java` (Đơn đặt chỗ kèm trạng thái & TTL)

```java
package com.fbs.booking.entity;

import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.JdbcTypeCode;
import org.hibernate.type.SqlTypes;
import java.math.BigDecimal;
import java.time.Instant;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

@Entity
@Table(name = "bookings")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class Booking {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "booking_code", nullable = false, unique = true, length = 6)
    private String bookingCode;

    @Column(name = "user_id")
    private Long userId;

    @Column(name = "contact_full_name", nullable = false, length = 120)
    private String contactFullName;

    @Column(name = "contact_email", nullable = false, length = 120)
    private String contactEmail;

    @Column(name = "contact_phone", nullable = false, length = 20)
    private String contactPhone;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 30)
    private BookingStatus status = BookingStatus.PENDING_PAYMENT;

    @Column(name = "total_base_fare", nullable = false, precision = 15, scale = 2)
    private BigDecimal totalBaseFare = BigDecimal.ZERO;

    @Column(name = "total_tax", nullable = false, precision = 15, scale = 2)
    private BigDecimal totalTax = BigDecimal.ZERO;

    @Column(name = "total_service_fee", nullable = false, precision = 15, scale = 2)
    private BigDecimal totalServiceFee = BigDecimal.ZERO;

    @Column(name = "total_ancillary", nullable = false, precision = 15, scale = 2)
    private BigDecimal totalAncillary = BigDecimal.ZERO;

    @Column(name = "discount_amount", nullable = false, precision = 15, scale = 2)
    private BigDecimal discountAmount = BigDecimal.ZERO;

    @Column(name = "grand_total", nullable = false, precision = 15, scale = 2)
    private BigDecimal grandTotal;

    @Column(nullable = false, length = 3)
    private String currency = "VND";

    @Column(name = "idempotency_key", nullable = false, unique = true, length = 64)
    private String idempotencyKey;

    @Column(name = "ttl_expires_at", nullable = false)
    private Instant ttlExpiresAt;

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(name = "vat_invoice_info", columnDefinition = "jsonb")
    private Map<String, Object> vatInvoiceInfo;

    @OneToMany(mappedBy = "booking", cascade = CascadeType.ALL, orphanRemoval = true)
    @Builder.Default
    private List<BookingSegment> segments = new ArrayList<>();

    @OneToMany(mappedBy = "booking", cascade = CascadeType.ALL, orphanRemoval = true)
    @Builder.Default
    private List<BookingPassenger> passengers = new ArrayList<>();

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;

    @Column(name = "updated_at", nullable = false)
    private Instant updatedAt;

    @PrePersist
    void onCreate() {
        Instant now = Instant.now();
        this.createdAt = now;
        this.updatedAt = now;
    }

    @PreUpdate
    void onUpdate() {
        this.updatedAt = Instant.now();
    }

    public enum BookingStatus {
        DRAFT, PENDING_PAYMENT, PAID_PENDING_TICKET,
        TICKETED, TICKETING_FAILED, LATE_PAYMENT,
        EXPIRED, CANCELLED, SCHEDULE_CHANGED,
        CHANGE_REQUESTED, EXCHANGED,
        REFUND_REQUESTED, REFUNDED
    }
}
```

### 3.3. `Payment.java` (Giao dịch Thanh toán & Idempotency)

```java
package com.fbs.payment.entity;

import com.fbs.booking.entity.Booking;
import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.JdbcTypeCode;
import org.hibernate.type.SqlTypes;
import java.math.BigDecimal;
import java.time.Instant;
import java.util.Map;

@Entity
@Table(name = "payments")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class Payment {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "booking_id", nullable = false)
    private Booking booking;

    @Column(name = "payment_gateway", nullable = false, length = 30)
    private String paymentGateway;

    @Column(name = "transaction_ref", nullable = false, unique = true, length = 100)
    private String transactionRef;

    @Column(name = "gateway_trans_id", length = 100)
    private String gatewayTransId;

    @Column(name = "idempotency_key", nullable = false, unique = true, length = 64)
    private String idempotencyKey;

    @Column(nullable = false, precision = 15, scale = 2)
    private BigDecimal amount;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private PaymentStatus status = PaymentStatus.PENDING;

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(name = "raw_callback", columnDefinition = "jsonb")
    private Map<String, Object> rawCallback;

    @Column(name = "paid_at")
    private Instant paidAt;

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt = Instant.now();

    public enum PaymentStatus { PENDING, SUCCESS, FAILED, REFUNDED }
}
```

## 4. Lưu ý Triển khai Flyway & Hiệu năng trên PostgreSQL

- **Quản lý Migration:** Đặt file DDL vào `src/main/resources/db/migration/V1__init_fbs_schema.sql` và cấu hình `spring.jpa.hibernate.ddl-auto=validate` để Hibernate kiểm tra khớp schema thay vì tự sửa bảng.
- **Tác vụ tự động hủy đơn hết hạn TTL:** Index `idx_bookings_status_ttl (status, ttl_expires_at)` giúp truy vấn `WHERE status = 'PENDING_PAYMENT' AND ttl_expires_at < NOW()` chạy nhanh O(log N) mỗi 60 giây mà không khóa toàn bảng.
- **Mã hóa dữ liệu nhạy cảm (NFR-03):** Dùng JPA `@Convert(converter = AesGcmAttributeConverter.class)` cho trường `documentNumber` trên `SavedPassenger` và `BookingPassenger` để mã hóa AES-256 trước khi ghi xuống PostgreSQL.
