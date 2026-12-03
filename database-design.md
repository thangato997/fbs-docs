# Thiết kế Cơ sở dữ liệu (MySQL 8.0 DDL + Sequelize TypeScript Models) – Flight Booking System (FBS)

**Tài liệu tham chiếu:**  
- [SRS & Đặc tả Nghiệp vụ – Website Đặt vé Máy bay (Flight Booking System)](./srs.md) ([bản Word gốc](./srs-fbs-web.docx))  
- Biểu đồ Quan hệ Thực thể & Từ điển Dữ liệu (Mermaid ERD): [`erd.md`](./erd.md)  
- Ma trận CRUD & Phân quyền Dữ liệu: [`crud-matrix.md`](./crud-matrix.md)  
- API Contract: [`openapi.yaml`](./openapi.yaml)

**Công nghệ mục tiêu:** MySQL 8.0+ (InnoDB, `utf8mb4_unicode_ci`), `sequelize-cli` Migrations (`0001-init-fbs-schema`), Node.js 20 LTS + Express.js (TypeScript), Sequelize ORM v6 (`mysql2`).

## 1. Tổng quan Quan hệ Thực thể (ERD Summary)

Hệ thống gồm **17 bảng cốt lõi** chia thành 5 nhóm nghiệp vụ:

| Nhóm | Danh sách Bảng | Đặc điểm Kỹ thuật chính |
| :--- | :--- | :--- |
| **Tài khoản & Hành khách** | `users`, `saved_passengers` | Mã hóa mật khẩu BCrypt, lưu danh sách hành khách thường xuyên. |
| **Danh mục & Lịch bay** | `airlines`, `airports`, `aircrafts`, `flights`, `flight_fare_classes`, `seat_inventories` | Lưu giờ bay theo `DATETIME(3)` (UTC), lưu `timezone` trên `airports`, chống bán trùng ghế bằng cột `version` (Sequelize `version: true` Optimistic Lock) trên `seat_inventories` & `flight_fare_classes`. |
| **Đặt chỗ & Vé điện tử** | `bookings`, `booking_segments`, `booking_passengers`, `tickets`, `booking_ancillaries` | Tách rõ `bookings` (PNR 6 ký tự) và `tickets` (số vé 13 chữ số), hỗ trợ đa chặng (Multi-city) và theo dõi `ttl_expires_at`. |
| **Thanh toán & Hậu mãi** | `payments`, `refund_exchange_requests`, `promotions` | Ràng buộc `UNIQUE(idempotency_key)` trên `payments` chống trừ tiền 2 lần (BR-10). |
| **Giám sát & Kiểm toán** | `audit_logs` | Bảng bất biến (append-only) lưu `old_values` và `new_values` dạng `JSON` (NFR-03). |

## 2. Script MySQL 8.0 DDL (`0001-init-fbs-schema.sql`)

```sql
-- ============================================================================
-- Flight Booking System (FBS) - MySQL 8.0+ InnoDB Schema (Sequelize Migration 0001)
-- Charset: utf8mb4 / Collation: utf8mb4_unicode_ci / Timezone: +00:00 (UTC)
-- ============================================================================

-- 1. USERS & SAVED PASSENGERS
CREATE TABLE users (
    id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    email           VARCHAR(120) NOT NULL UNIQUE,
    phone           VARCHAR(20) UNIQUE,
    password_hash   VARCHAR(255) NOT NULL,
    full_name       VARCHAR(120) NOT NULL,
    role            VARCHAR(30) NOT NULL DEFAULT 'MEMBER',
    status          VARCHAR(20) NOT NULL DEFAULT 'PENDING_VERIFY',
    failed_attempts INT NOT NULL DEFAULT 0,
    locked_until    DATETIME(3) NULL,
    loyalty_points  INT NOT NULL DEFAULT 0,
    created_at      DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    updated_at      DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3),
    CONSTRAINT chk_users_role CHECK (role IN ('MEMBER', 'CS_STAFF', 'OPS_ADMIN', 'SUPER_ADMIN')),
    CONSTRAINT chk_users_status CHECK (status IN ('PENDING_VERIFY', 'ACTIVE', 'LOCKED', 'DISABLED'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE saved_passengers (
    id                BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    user_id           BIGINT UNSIGNED NOT NULL,
    title             VARCHAR(10) NOT NULL,
    last_name         VARCHAR(50) NOT NULL,
    first_name        VARCHAR(50) NOT NULL,
    gender            VARCHAR(10) NOT NULL,
    dob               DATE NOT NULL,
    nationality       CHAR(2) NOT NULL DEFAULT 'VN',
    document_number   VARCHAR(255) NULL, -- Lưu dạng mã hóa AES-256-GCM ở tầng ứng dụng
    passport_expiry   DATE NULL,
    created_at        DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    CONSTRAINT fk_saved_passengers_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    CONSTRAINT chk_saved_passengers_gender CHECK (gender IN ('MALE', 'FEMALE', 'OTHER'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
CREATE INDEX idx_saved_passengers_user ON saved_passengers(user_id);

-- 2. AIRLINES, AIRPORTS, AIRCRAFTS
CREATE TABLE airlines (
    id          BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    code_iata   CHAR(2) NOT NULL UNIQUE,
    name        VARCHAR(120) NOT NULL,
    logo_url    VARCHAR(255) NULL,
    is_active   BOOLEAN NOT NULL DEFAULT TRUE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE airports (
    id            BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    code_iata     CHAR(3) NOT NULL UNIQUE,
    city_name     VARCHAR(100) NOT NULL,
    airport_name  VARCHAR(150) NOT NULL,
    country_code  CHAR(2) NOT NULL,
    timezone      VARCHAR(50) NOT NULL -- IANA timezone, vd: Asia/Ho_Chi_Minh
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
CREATE INDEX idx_airports_search ON airports(code_iata, city_name);

CREATE TABLE aircrafts (
    id               BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    airline_id       BIGINT UNSIGNED NOT NULL,
    model_name       VARCHAR(80) NOT NULL,
    seat_capacity    INT NOT NULL,
    seat_map_config  JSON NOT NULL, -- Cấu hình layout hàng/cột/ghế thoát hiểm
    CONSTRAINT fk_aircrafts_airline FOREIGN KEY (airline_id) REFERENCES airlines(id) ON DELETE RESTRICT,
    CONSTRAINT chk_aircrafts_capacity CHECK (seat_capacity > 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- 3. FLIGHTS, FARE CLASSES & SEAT INVENTORIES
CREATE TABLE flights (
    id                    BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    flight_number         VARCHAR(15) NOT NULL,
    airline_id            BIGINT UNSIGNED NOT NULL,
    aircraft_id           BIGINT UNSIGNED NOT NULL,
    departure_airport_id  BIGINT UNSIGNED NOT NULL,
    arrival_airport_id    BIGINT UNSIGNED NOT NULL,
    departure_terminal    VARCHAR(10) NULL,
    arrival_terminal      VARCHAR(10) NULL,
    departure_time        DATETIME(3) NOT NULL, -- Lưu UTC
    arrival_time          DATETIME(3) NOT NULL, -- Lưu UTC
    status                VARCHAR(20) NOT NULL DEFAULT 'ON_TIME',
    created_at            DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    updated_at            DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3),
    CONSTRAINT fk_flights_airline FOREIGN KEY (airline_id) REFERENCES airlines(id) ON DELETE RESTRICT,
    CONSTRAINT fk_flights_aircraft FOREIGN KEY (aircraft_id) REFERENCES aircrafts(id) ON DELETE RESTRICT,
    CONSTRAINT fk_flights_dep_airport FOREIGN KEY (departure_airport_id) REFERENCES airports(id) ON DELETE RESTRICT,
    CONSTRAINT fk_flights_arr_airport FOREIGN KEY (arrival_airport_id) REFERENCES airports(id) ON DELETE RESTRICT,
    CONSTRAINT chk_flight_status CHECK (status IN ('ON_TIME', 'DELAYED', 'CANCELLED', 'DEPARTED')),
    CONSTRAINT chk_flight_airports CHECK (departure_airport_id <> arrival_airport_id),
    CONSTRAINT chk_flight_times CHECK (arrival_time > departure_time)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
CREATE INDEX idx_flights_search ON flights(departure_airport_id, arrival_airport_id, departure_time, status);

CREATE TABLE flight_fare_classes (
    id                  BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    flight_id           BIGINT UNSIGNED NOT NULL,
    cabin_class         VARCHAR(20) NOT NULL,
    class_code          VARCHAR(20) NOT NULL, -- VD: ECO_LITE, ECO_FLEX, BUS_FLEX
    fare_family_name    VARCHAR(80) NOT NULL,
    base_fare           DECIMAL(15, 2) NOT NULL,
    tax_amount          DECIMAL(15, 2) NOT NULL DEFAULT 0.00,
    surcharge           DECIMAL(15, 2) NOT NULL DEFAULT 0.00,
    carry_on_kg         INT NOT NULL DEFAULT 7,
    checked_baggage_kg  INT NOT NULL DEFAULT 0,
    refundable          BOOLEAN NOT NULL DEFAULT FALSE,
    exchangeable        BOOLEAN NOT NULL DEFAULT TRUE,
    refund_fee          DECIMAL(15, 2) NOT NULL DEFAULT 0.00,
    exchange_fee        DECIMAL(15, 2) NOT NULL DEFAULT 0.00,
    seats_capacity      INT NOT NULL,
    seats_available     INT NOT NULL,
    version             BIGINT NOT NULL DEFAULT 0, -- Sequelize Optimistic Locking (version: true)
    CONSTRAINT fk_fare_classes_flight FOREIGN KEY (flight_id) REFERENCES flights(id) ON DELETE CASCADE,
    CONSTRAINT uq_flight_fare_code UNIQUE (flight_id, class_code),
    CONSTRAINT chk_fare_cabin CHECK (cabin_class IN ('ECONOMY', 'PREMIUM_ECONOMY', 'BUSINESS', 'FIRST')),
    CONSTRAINT chk_fare_base CHECK (base_fare >= 0),
    CONSTRAINT chk_fare_seats_cap CHECK (seats_capacity >= 0),
    CONSTRAINT chk_fare_seats_avail CHECK (seats_available >= 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE seat_inventories (
    id           BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    flight_id    BIGINT UNSIGNED NOT NULL,
    seat_number  VARCHAR(5) NOT NULL, -- VD: 12A
    cabin_class  VARCHAR(20) NOT NULL,
    seat_type    VARCHAR(20) NOT NULL DEFAULT 'STANDARD',
    extra_fee    DECIMAL(15, 2) NOT NULL DEFAULT 0.00,
    status       VARCHAR(20) NOT NULL DEFAULT 'AVAILABLE',
    version      BIGINT NOT NULL DEFAULT 0, -- Sequelize Optimistic Lock chống double-booking
    CONSTRAINT fk_seat_inv_flight FOREIGN KEY (flight_id) REFERENCES flights(id) ON DELETE CASCADE,
    CONSTRAINT uq_flight_seat UNIQUE (flight_id, seat_number),
    CONSTRAINT chk_seat_type CHECK (seat_type IN ('STANDARD', 'EXTRA_LEGROOM', 'EXIT_ROW', 'FRONT')),
    CONSTRAINT chk_seat_status CHECK (status IN ('AVAILABLE', 'LOCKED', 'BOOKED', 'BLOCKED'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
CREATE INDEX idx_seat_inv_flight_status ON seat_inventories(flight_id, status);

-- 4. PROMOTIONS (VOUCHERS)
CREATE TABLE promotions (
    id               BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    code             VARCHAR(40) NOT NULL UNIQUE,
    discount_type    VARCHAR(20) NOT NULL,
    discount_value   DECIMAL(15, 2) NOT NULL,
    min_order_value  DECIMAL(15, 2) NOT NULL DEFAULT 0.00,
    max_discount     DECIMAL(15, 2) NULL,
    usage_limit      INT NOT NULL,
    used_count       INT NOT NULL DEFAULT 0,
    start_date       DATETIME(3) NOT NULL,
    end_date         DATETIME(3) NOT NULL,
    is_active        BOOLEAN NOT NULL DEFAULT TRUE,
    CONSTRAINT chk_promo_type CHECK (discount_type IN ('FIXED', 'PERCENT')),
    CONSTRAINT chk_promo_value CHECK (discount_value > 0),
    CONSTRAINT chk_promo_limit CHECK (usage_limit > 0),
    CONSTRAINT chk_promo_dates CHECK (end_date > start_date)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- 5. BOOKINGS, SEGMENTS, PASSENGERS, TICKETS, ANCILLARIES
CREATE TABLE bookings (
    id                 BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    booking_code       CHAR(6) NOT NULL UNIQUE, -- Mã PNR 6 ký tự in hoa
    user_id            BIGINT UNSIGNED NULL, -- NULL nếu khách vãng lai (Guest)
    promotion_id       BIGINT UNSIGNED NULL,
    contact_full_name  VARCHAR(120) NOT NULL,
    contact_email      VARCHAR(120) NOT NULL,
    contact_phone      VARCHAR(20) NOT NULL,
    status             VARCHAR(30) NOT NULL DEFAULT 'PENDING_PAYMENT',
    total_base_fare    DECIMAL(15, 2) NOT NULL DEFAULT 0.00,
    total_tax          DECIMAL(15, 2) NOT NULL DEFAULT 0.00,
    total_service_fee  DECIMAL(15, 2) NOT NULL DEFAULT 0.00,
    total_ancillary    DECIMAL(15, 2) NOT NULL DEFAULT 0.00,
    discount_amount    DECIMAL(15, 2) NOT NULL DEFAULT 0.00,
    grand_total        DECIMAL(15, 2) NOT NULL,
    currency           CHAR(3) NOT NULL DEFAULT 'VND',
    idempotency_key    VARCHAR(64) NOT NULL UNIQUE,
    ttl_expires_at     DATETIME(3) NOT NULL,
    vat_invoice_info   JSON NULL, -- {taxCode, companyName, address, email, issuedAt}
    created_at         DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    updated_at         DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3),
    CONSTRAINT fk_bookings_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE RESTRICT,
    CONSTRAINT fk_bookings_promotion FOREIGN KEY (promotion_id) REFERENCES promotions(id) ON DELETE RESTRICT,
    CONSTRAINT chk_bookings_status CHECK (status IN (
        'DRAFT', 'PENDING_PAYMENT', 'PAID_PENDING_TICKET',
        'TICKETED', 'TICKETING_FAILED', 'LATE_PAYMENT',
        'EXPIRED', 'CANCELLED', 'SCHEDULE_CHANGED',
        'CHANGE_REQUESTED', 'EXCHANGED',
        'REFUND_REQUESTED', 'REFUNDED'
    )),
    CONSTRAINT chk_bookings_grand_total CHECK (grand_total >= 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
CREATE INDEX idx_bookings_status_ttl ON bookings(status, ttl_expires_at);
CREATE INDEX idx_bookings_user ON bookings(user_id, created_at DESC);
CREATE INDEX idx_bookings_contact_email ON bookings(contact_email);

CREATE TABLE booking_segments (
    id             BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    booking_id     BIGINT UNSIGNED NOT NULL,
    flight_id      BIGINT UNSIGNED NOT NULL,
    fare_class_id  BIGINT UNSIGNED NOT NULL,
    segment_order  INT NOT NULL,
    CONSTRAINT fk_bseg_booking FOREIGN KEY (booking_id) REFERENCES bookings(id) ON DELETE CASCADE,
    CONSTRAINT fk_bseg_flight FOREIGN KEY (flight_id) REFERENCES flights(id) ON DELETE RESTRICT,
    CONSTRAINT fk_bseg_fare_class FOREIGN KEY (fare_class_id) REFERENCES flight_fare_classes(id) ON DELETE RESTRICT,
    CONSTRAINT chk_bseg_order CHECK (segment_order >= 1)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
CREATE INDEX idx_booking_segments_booking ON booking_segments(booking_id);

CREATE TABLE booking_passengers (
    id                    BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    booking_id            BIGINT UNSIGNED NOT NULL,
    passenger_type        VARCHAR(10) NOT NULL,
    title                 VARCHAR(10) NOT NULL,
    last_name             VARCHAR(50) NOT NULL,
    first_name            VARCHAR(50) NOT NULL,
    dob                   DATE NOT NULL,
    gender                VARCHAR(10) NOT NULL,
    nationality           CHAR(2) NOT NULL DEFAULT 'VN',
    document_number       VARCHAR(255) NULL, -- AES-256-GCM encrypted
    passport_expiry       DATE NULL,
    accompanying_adt_id   BIGINT UNSIGNED NULL, -- Gán ADT cho INF
    CONSTRAINT fk_bpax_booking FOREIGN KEY (booking_id) REFERENCES bookings(id) ON DELETE CASCADE,
    CONSTRAINT fk_bpax_accompanying_adt FOREIGN KEY (accompanying_adt_id) REFERENCES booking_passengers(id) ON DELETE RESTRICT,
    CONSTRAINT chk_bpax_type CHECK (passenger_type IN ('ADT', 'CHD', 'INF'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
CREATE INDEX idx_booking_passengers_booking ON booking_passengers(booking_id);
CREATE INDEX idx_booking_passengers_lastname ON booking_passengers((UPPER(last_name)));

CREATE TABLE tickets (
    id                    BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    booking_passenger_id  BIGINT UNSIGNED NOT NULL,
    booking_segment_id    BIGINT UNSIGNED NOT NULL,
    ticket_number         CHAR(13) NOT NULL UNIQUE, -- Số vé điện tử 13 chữ số
    status                VARCHAR(20) NOT NULL DEFAULT 'ISSUED',
    issued_at             DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    CONSTRAINT fk_tickets_passenger FOREIGN KEY (booking_passenger_id) REFERENCES booking_passengers(id) ON DELETE CASCADE,
    CONSTRAINT fk_tickets_segment FOREIGN KEY (booking_segment_id) REFERENCES booking_segments(id) ON DELETE CASCADE,
    CONSTRAINT chk_tickets_status CHECK (status IN ('ISSUED', 'VOID', 'REFUNDED', 'EXCHANGED'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE booking_ancillaries (
    id                    BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    booking_passenger_id  BIGINT UNSIGNED NOT NULL,
    booking_segment_id    BIGINT UNSIGNED NOT NULL,
    ancillary_type        VARCHAR(20) NOT NULL,
    ancillary_code        VARCHAR(40) NOT NULL,
    amount                DECIMAL(15, 2) NOT NULL,
    details               JSON NULL, -- VD: {"seatNumber": "12A"} hoặc {"weightKg": 20}
    CONSTRAINT fk_banc_passenger FOREIGN KEY (booking_passenger_id) REFERENCES booking_passengers(id) ON DELETE CASCADE,
    CONSTRAINT fk_banc_segment FOREIGN KEY (booking_segment_id) REFERENCES booking_segments(id) ON DELETE CASCADE,
    CONSTRAINT chk_banc_type CHECK (ancillary_type IN ('BAGGAGE', 'SEAT', 'MEAL', 'INSURANCE')),
    CONSTRAINT chk_banc_amount CHECK (amount >= 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- 6. PAYMENTS & REFUND/EXCHANGE REQUESTS
CREATE TABLE payments (
    id                  BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    booking_id          BIGINT UNSIGNED NOT NULL,
    payment_gateway     VARCHAR(30) NOT NULL, -- VNPAY_QR, MOMO, NAPAS_ATM, CARD_INTL
    transaction_ref     VARCHAR(100) NOT NULL UNIQUE,
    gateway_trans_id    VARCHAR(100) NULL,
    idempotency_key     VARCHAR(64) NOT NULL UNIQUE,
    amount              DECIMAL(15, 2) NOT NULL,
    status              VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    raw_callback        JSON NULL,
    paid_at             DATETIME(3) NULL,
    created_at          DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    CONSTRAINT fk_payments_booking FOREIGN KEY (booking_id) REFERENCES bookings(id) ON DELETE RESTRICT,
    CONSTRAINT chk_payments_amount CHECK (amount > 0),
    CONSTRAINT chk_payments_status CHECK (status IN ('PENDING', 'SUCCESS', 'FAILED', 'REFUNDED'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
CREATE INDEX idx_payments_booking ON payments(booking_id);

CREATE TABLE refund_exchange_requests (
    id                BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    booking_id        BIGINT UNSIGNED NOT NULL,
    request_type      VARCHAR(20) NOT NULL,
    is_involuntary    BOOLEAN NOT NULL DEFAULT FALSE, -- TRUE nếu do IROPS
    penalty_fee       DECIMAL(15, 2) NOT NULL DEFAULT 0.00,
    fare_difference   DECIMAL(15, 2) NOT NULL DEFAULT 0.00,
    refund_amount     DECIMAL(15, 2) NOT NULL DEFAULT 0.00,
    reason            TEXT NOT NULL,
    status            VARCHAR(30) NOT NULL DEFAULT 'PENDING',
    approved_by       BIGINT UNSIGNED NULL,
    staff_note        TEXT NULL,
    created_at        DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    updated_at        DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3),
    CONSTRAINT fk_refund_req_booking FOREIGN KEY (booking_id) REFERENCES bookings(id) ON DELETE RESTRICT,
    CONSTRAINT fk_refund_req_approver FOREIGN KEY (approved_by) REFERENCES users(id) ON DELETE RESTRICT,
    CONSTRAINT chk_refund_req_type CHECK (request_type IN ('REFUND', 'EXCHANGE')),
    CONSTRAINT chk_refund_req_status CHECK (status IN ('PENDING', 'APPROVED_REFUNDING', 'COMPLETED', 'REJECTED'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
CREATE INDEX idx_refund_req_status ON refund_exchange_requests(status, created_at);

-- 7. AUDIT LOGS (APPEND-ONLY)
CREATE TABLE audit_logs (
    id           BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    user_id      BIGINT UNSIGNED NULL,
    action       VARCHAR(60) NOT NULL, -- VD: BOOKING_STATUS_CHANGED, REFUND_APPROVED
    entity_name  VARCHAR(60) NOT NULL,
    entity_id    BIGINT UNSIGNED NOT NULL,
    old_values   JSON NULL,
    new_values   JSON NULL,
    ip_address   VARCHAR(45) NULL,
    created_at   DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    CONSTRAINT fk_audit_logs_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
CREATE INDEX idx_audit_entity ON audit_logs(entity_name, entity_id, created_at DESC);
```

## 3. Sequelize TypeScript Models Trọng tâm

### 3.1. `SeatInventory.model.ts` (Optimistic Locking chống đặt trùng ghế)

```typescript
import {
  CreationOptional,
  DataTypes,
  ForeignKey,
  InferAttributes,
  InferCreationAttributes,
  Model,
  Sequelize,
} from 'sequelize';
import type { Flight } from './Flight.model';

export enum SeatType {
  STANDARD = 'STANDARD',
  EXTRA_LEGROOM = 'EXTRA_LEGROOM',
  EXIT_ROW = 'EXIT_ROW',
  FRONT = 'FRONT',
}

export enum SeatStatus {
  AVAILABLE = 'AVAILABLE',
  LOCKED = 'LOCKED',
  BOOKED = 'BOOKED',
  BLOCKED = 'BLOCKED',
}

export class SeatInventory extends Model<
  InferAttributes<SeatInventory>,
  InferCreationAttributes<SeatInventory>
> {
  declare id: CreationOptional<number>;
  declare flightId: ForeignKey<Flight['id']>;
  declare seatNumber: string;
  declare cabinClass: string;
  declare seatType: CreationOptional<SeatType>;
  declare extraFee: CreationOptional<string>; // DECIMAL(15,2) trả chuỗi để bảo toàn độ chính xác
  declare status: CreationOptional<SeatStatus>;
  declare version: CreationOptional<number>; // Tự động ném OptimisticLockError khi tranh chấp ghế
}

export function initSeatInventoryModel(sequelize: Sequelize): typeof SeatInventory {
  SeatInventory.init(
    {
      id: {
        type: DataTypes.BIGINT.UNSIGNED,
        autoIncrement: true,
        primaryKey: true,
      },
      flightId: {
        type: DataTypes.BIGINT.UNSIGNED,
        allowNull: false,
        field: 'flight_id',
      },
      seatNumber: {
        type: DataTypes.STRING(5),
        allowNull: false,
        field: 'seat_number',
      },
      cabinClass: {
        type: DataTypes.STRING(20),
        allowNull: false,
        field: 'cabin_class',
      },
      seatType: {
        type: DataTypes.STRING(20),
        allowNull: false,
        defaultValue: SeatType.STANDARD,
        field: 'seat_type',
      },
      extraFee: {
        type: DataTypes.DECIMAL(15, 2),
        allowNull: false,
        defaultValue: '0.00',
        field: 'extra_fee',
      },
      status: {
        type: DataTypes.STRING(20),
        allowNull: false,
        defaultValue: SeatStatus.AVAILABLE,
      },
      version: {
        type: DataTypes.BIGINT,
        allowNull: false,
        defaultValue: 0,
      },
    },
    {
      sequelize,
      tableName: 'seat_inventories',
      timestamps: false,
      version: 'version', // Kích hoạt Optimistic Locking (WHERE id = ? AND version = ?)
      indexes: [
        { unique: true, name: 'uq_flight_seat', fields: ['flight_id', 'seat_number'] },
        { name: 'idx_seat_inv_flight_status', fields: ['flight_id', 'status'] },
      ],
    },
  );
  return SeatInventory;
}
```

### 3.2. `Booking.model.ts` (Đơn đặt chỗ kèm 13 trạng thái & TTL)

```typescript
import {
  CreationOptional,
  DataTypes,
  ForeignKey,
  InferAttributes,
  InferCreationAttributes,
  Model,
  NonAttribute,
  Sequelize,
} from 'sequelize';
import type { User } from './User.model';
import type { Promotion } from './Promotion.model';
import type { BookingSegment } from './BookingSegment.model';
import type { BookingPassenger } from './BookingPassenger.model';

export enum BookingStatus {
  DRAFT = 'DRAFT',
  PENDING_PAYMENT = 'PENDING_PAYMENT',
  PAID_PENDING_TICKET = 'PAID_PENDING_TICKET',
  TICKETED = 'TICKETED',
  TICKETING_FAILED = 'TICKETING_FAILED',
  LATE_PAYMENT = 'LATE_PAYMENT',
  EXPIRED = 'EXPIRED',
  CANCELLED = 'CANCELLED',
  SCHEDULE_CHANGED = 'SCHEDULE_CHANGED',
  CHANGE_REQUESTED = 'CHANGE_REQUESTED',
  EXCHANGED = 'EXCHANGED',
  REFUND_REQUESTED = 'REFUND_REQUESTED',
  REFUNDED = 'REFUNDED',
}

export interface VatInvoiceInfo {
  taxCode: string;
  companyName: string;
  address: string;
  email: string;
  invoiceNumber?: string;
  issuedAt?: string;
}

export class Booking extends Model<
  InferAttributes<Booking>,
  InferCreationAttributes<Booking>
> {
  declare id: CreationOptional<number>;
  declare bookingCode: string;
  declare userId: ForeignKey<User['id']> | null;
  declare promotionId: ForeignKey<Promotion['id']> | null;
  declare contactFullName: string;
  declare contactEmail: string;
  declare contactPhone: string;
  declare status: CreationOptional<BookingStatus>;
  declare totalBaseFare: CreationOptional<string>;
  declare totalTax: CreationOptional<string>;
  declare totalServiceFee: CreationOptional<string>;
  declare totalAncillary: CreationOptional<string>;
  declare discountAmount: CreationOptional<string>;
  declare grandTotal: string;
  declare currency: CreationOptional<string>;
  declare idempotencyKey: string;
  declare ttlExpiresAt: Date;
  declare vatInvoiceInfo: CreationOptional<VatInvoiceInfo | null>;
  declare createdAt: CreationOptional<Date>;
  declare updatedAt: CreationOptional<Date>;

  declare segments?: NonAttribute<BookingSegment[]>;
  declare passengers?: NonAttribute<BookingPassenger[]>;
}

export function initBookingModel(sequelize: Sequelize): typeof Booking {
  Booking.init(
    {
      id: { type: DataTypes.BIGINT.UNSIGNED, autoIncrement: true, primaryKey: true },
      bookingCode: { type: DataTypes.CHAR(6), allowNull: false, unique: true, field: 'booking_code' },
      userId: { type: DataTypes.BIGINT.UNSIGNED, allowNull: true, field: 'user_id' },
      promotionId: { type: DataTypes.BIGINT.UNSIGNED, allowNull: true, field: 'promotion_id' },
      contactFullName: { type: DataTypes.STRING(120), allowNull: false, field: 'contact_full_name' },
      contactEmail: { type: DataTypes.STRING(120), allowNull: false, field: 'contact_email' },
      contactPhone: { type: DataTypes.STRING(20), allowNull: false, field: 'contact_phone' },
      status: { type: DataTypes.STRING(30), allowNull: false, defaultValue: BookingStatus.PENDING_PAYMENT },
      totalBaseFare: { type: DataTypes.DECIMAL(15, 2), allowNull: false, defaultValue: '0.00', field: 'total_base_fare' },
      totalTax: { type: DataTypes.DECIMAL(15, 2), allowNull: false, defaultValue: '0.00', field: 'total_tax' },
      totalServiceFee: { type: DataTypes.DECIMAL(15, 2), allowNull: false, defaultValue: '0.00', field: 'total_service_fee' },
      totalAncillary: { type: DataTypes.DECIMAL(15, 2), allowNull: false, defaultValue: '0.00', field: 'total_ancillary' },
      discountAmount: { type: DataTypes.DECIMAL(15, 2), allowNull: false, defaultValue: '0.00', field: 'discount_amount' },
      grandTotal: { type: DataTypes.DECIMAL(15, 2), allowNull: false, field: 'grand_total' },
      currency: { type: DataTypes.CHAR(3), allowNull: false, defaultValue: 'VND' },
      idempotencyKey: { type: DataTypes.STRING(64), allowNull: false, unique: true, field: 'idempotency_key' },
      ttlExpiresAt: { type: DataTypes.DATE(3), allowNull: false, field: 'ttl_expires_at' },
      vatInvoiceInfo: { type: DataTypes.JSON, allowNull: true, field: 'vat_invoice_info' },
      createdAt: { type: DataTypes.DATE(3), allowNull: false, field: 'created_at' },
      updatedAt: { type: DataTypes.DATE(3), allowNull: false, field: 'updated_at' },
    },
    {
      sequelize,
      tableName: 'bookings',
      timestamps: true,
      underscored: true,
    },
  );
  return Booking;
}
```

### 3.3. `Payment.model.ts` (Giao dịch Thanh toán & Idempotency)

```typescript
import {
  CreationOptional,
  DataTypes,
  ForeignKey,
  InferAttributes,
  InferCreationAttributes,
  Model,
  Sequelize,
} from 'sequelize';
import type { Booking } from './Booking.model';

export enum PaymentStatus {
  PENDING = 'PENDING',
  SUCCESS = 'SUCCESS',
  FAILED = 'FAILED',
  REFUNDED = 'REFUNDED',
}

export class Payment extends Model<
  InferAttributes<Payment>,
  InferCreationAttributes<Payment>
> {
  declare id: CreationOptional<number>;
  declare bookingId: ForeignKey<Booking['id']>;
  declare paymentGateway: string;
  declare transactionRef: string;
  declare gatewayTransId: CreationOptional<string | null>;
  declare idempotencyKey: string;
  declare amount: string;
  declare status: CreationOptional<PaymentStatus>;
  declare rawCallback: CreationOptional<Record<string, unknown> | null>;
  declare paidAt: CreationOptional<Date | null>;
  declare createdAt: CreationOptional<Date>;
}

export function initPaymentModel(sequelize: Sequelize): typeof Payment {
  Payment.init(
    {
      id: { type: DataTypes.BIGINT.UNSIGNED, autoIncrement: true, primaryKey: true },
      bookingId: { type: DataTypes.BIGINT.UNSIGNED, allowNull: false, field: 'booking_id' },
      paymentGateway: { type: DataTypes.STRING(30), allowNull: false, field: 'payment_gateway' },
      transactionRef: { type: DataTypes.STRING(100), allowNull: false, unique: true, field: 'transaction_ref' },
      gatewayTransId: { type: DataTypes.STRING(100), allowNull: true, field: 'gateway_trans_id' },
      idempotencyKey: { type: DataTypes.STRING(64), allowNull: false, unique: true, field: 'idempotency_key' },
      amount: { type: DataTypes.DECIMAL(15, 2), allowNull: false },
      status: { type: DataTypes.STRING(20), allowNull: false, defaultValue: PaymentStatus.PENDING },
      rawCallback: { type: DataTypes.JSON, allowNull: true, field: 'raw_callback' },
      paidAt: { type: DataTypes.DATE(3), allowNull: true, field: 'paid_at' },
      createdAt: { type: DataTypes.DATE(3), allowNull: false, defaultValue: DataTypes.NOW, field: 'created_at' },
    },
    {
      sequelize,
      tableName: 'payments',
      timestamps: false,
    },
  );
  return Payment;
}
```

## 4. Lưu ý Triển khai Sequelize Migrations & Hiệu năng trên MySQL 8.0

- **Quản lý Migration:** Quản lý toàn bộ DDL qua `sequelize-cli` (`src/database/migrations/0001-init-fbs-schema.cjs` và `0002-schema-align.cjs`). Tuyệt đối không dùng `sequelize.sync({ alter: true })` hoặc `force: true` trên môi trường dùng chung/production để tránh mất dữ liệu.
- **Chuẩn hóa UTC & Độ chính xác Tiền tệ:** Khởi tạo Sequelize với `timezone: '+00:00'`, `dialectOptions: { decimalNumbers: false, dateStrings: false }` kết hợp kiểu `DATETIME(3)` để lưu chuẩn UTC mili-giây (`BR-14`) và tránh giới hạn năm 2038 của `TIMESTAMP`. Tính toán tiền tệ ở Node.js bằng `decimal.js` (hoặc số nguyên đồng VND) thay vì `Number` dấu phẩy động.
- **Tác vụ tự động hủy đơn hết hạn TTL:** Index `idx_bookings_status_ttl (status, ttl_expires_at)` giúp cron job (`node-cron`) truy vấn `WHERE status = 'PENDING_PAYMENT' AND ttl_expires_at < UTC_TIMESTAMP(3)` chạy nhanh `O(log N)` mỗi 60 giây mà không khóa toàn bảng.
- **Mã hóa dữ liệu nhạy cảm (NFR-03):** Dùng tiện ích `AesGcmCryptoUtil` (module `node:crypto` chuẩn `aes-256-gcm`) gắn vào getter/setter hoặc hooks `beforeSave`/`afterFind` trên `SavedPassenger` và `BookingPassenger` cho trường `documentNumber` trước khi ghi xuống MySQL 8.0.
