# Ma trận CRUD & Quy tắc Vòng đời Dữ liệu (CRUD Matrix) – Flight Booking System (FBS)

**Dự án:** Website Đặt vé Máy bay – Flight Booking System (`FBS-WEB`)  
**Phiên bản:** 1.0 | **Ngày lập:** 29/11/2026  
**Tài liệu tham chiếu:** [`database-design.md`](./database-design.md) · [`openapi.yaml`](./openapi.yaml) · [`srs.md`](./srs.md) · [`erd.md`](./erd.md)

---

## 1. Quy ước Ký hiệu & Phân quyền (RBAC Legend)

| Ký hiệu | Ý nghĩa | Giải thích chi tiết |
| :---: | :--- | :--- |
| **C** | Create | Tạo bản ghi mới (`INSERT`) |
| **R** | Read | Đọc dữ liệu (`SELECT`) — chi tiết phạm vi: `R(pub)` công khai, `R(own)` dữ liệu của chính tài khoản, `R(pnr)` theo cặp PNR + Họ/Email, `R(all)` toàn hệ thống |
| **U** | Update | Cập nhật thông tin hoặc chuyển trạng thái (`UPDATE`) |
| **D** | Delete | Xóa cứng bản ghi (`DELETE`) — chỉ áp dụng cho dữ liệu không ảnh hưởng kiểm toán tài chính |
| **SD** | Soft Delete / Deactivate | Vô hiệu hóa (`is_active = FALSE` hoặc chuyển trạng thái cuối `CANCELLED`/`DISABLED`), **cấm xóa vật lý** |
| **APP** | Approve / Reject | Quyền thẩm định, phê duyệt hoặc từ chối nghiệp vụ tài chính |
| **SYS** | System-only | Chỉ hệ thống tự động ghi/cập nhật (qua Webhook, Worker, Trigger), người dùng không sửa trực tiếp |
| **—** | No Access | Không có quyền truy cập |

**5 Vai trò RBAC (khớp `users.role` trong `database-design.md` & SRS Mục 1.2):**
1. `GUEST`: Khách vãng lai chưa đăng nhập.
2. `MEMBER`: Khách hàng có tài khoản đã xác thực.
3. `CS_STAFF`: Nhân viên CSKH & Xuất vé (CS/Ticketing Staff).
4. `OPS_ADMIN`: Quản trị viên Vận hành & Giá vé (Operations/Pricing Admin).
5. `SUPER_ADMIN`: Quản trị viên Hệ thống & Kiểm soát Tài chính.

---

## 2. Ma trận CRUD Chính: 17 Bảng Database × 5 Vai trò RBAC

| # | Nhóm | Bảng Database (`database-design.md`) | `GUEST` | `MEMBER` | `CS_STAFF` | `OPS_ADMIN` | `SUPER_ADMIN` | Quy tắc Vòng đời & Ràng buộc Dữ liệu |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | Tài khoản | `users` | C (Đăng ký) | R(own), U(own) | R(all) | R(all) | C, R(all), U, SD | Không xóa cứng user có booking; khóa tạm 15p sau 5 lần sai mật khẩu (`FR-02`); vô hiệu hóa bằng `status = DISABLED`. |
| 2 | Tài khoản | `saved_passengers` | — | C, R(own), U(own), D(own) | — | — | R(all) | Chỉ `MEMBER` quản lý danh sách của chính mình (`FR-04`); `document_number` mã hóa AES-256 (`NFR-03`); xóa cascade khi xóa user. |
| 3 | Danh mục | `airlines` | R(pub) | R(pub) | R(all) | C, R(all), U, SD | C, R(all), U, SD | Cấm xóa nếu đang có `flights` active (`FR-26`); tắt hoạt động bằng `is_active = FALSE`. |
| 4 | Danh mục | `airports` | R(pub) | R(pub) | R(all) | C, R(all), U, SD | C, R(all), U, SD | Cấm xóa nếu đang được tham chiếu bởi `flights` (`FR-26`); lưu chuẩn IANA `timezone` (`BR-14`). |
| 5 | Danh mục | `aircrafts` | R(pub) | R(pub) | R(all) | C, R(all), U, SD | C, R(all), U, SD | Lưu cấu hình sơ đồ ghế trong `seat_map_config` (JSON); `seat_capacity > 0`. |
| 6 | Lịch bay | `flights` | R(pub) | R(pub) | R(all) | C, R(all), U | C, R(all), U | Không xóa chuyến đã có đơn; cập nhật trạng thái `ON_TIME`/`DELAYED`/`CANCELLED` (`FR-27`); lưu giờ UTC. |
| 7 | Lịch bay | `flight_fare_classes` | R(pub) | R(pub) | R(all) | C, R(all), U | C, R(all), U | Có `version` Optimistic Lock; tổng `seats_capacity ≤ aircraft.seat_capacity`; không giảm thấp hơn số đã bán. |
| 8 | Kho ghế | `seat_inventories` | R(pub), U(SYS lock) | R(pub), U(SYS lock) | R(all), U(block) | C, R(all), U(block) | C, R(all), U | Khóa 2 lớp (Redis 30s + `version`); trạng thái `AVAILABLE` / `LOCKED` / `BOOKED` / `BLOCKED` (`NFR-04`). |
| 9 | Khuyến mãi | `promotions` | R(validate) | R(validate) | R(all) | C, R(all), U, SD | C, R(all), U, SD | Tối đa 1 mã/đơn (`BR-11`); `used_count` do hệ thống tăng/giảm nguyên tử; vô hiệu hóa bằng `is_active = FALSE`. |
| 10 | Đặt chỗ | `bookings` | C, R(pnr), U(VAT/IROPS) | C, R(own), U(VAT/IROPS) | R(all), U(status) | R(all), U(status) | R(all), U(status) | **Cấm xóa cứng**; chuyển đổi theo 13 trạng thái Booking State Machine; `idempotency_key` duy nhất; TTL 15p (`BR-08`). |
| 11 | Đặt chỗ | `booking_segments` | C(via booking), R(pnr) | C(via booking), R(own) | R(all), U(exchange) | R(all) | R(all) | Gắn liền vòng đời `bookings`; chỉ cập nhật khi Reissue/Đổi chuyến bay (`FR-24`). |
| 12 | Đặt chỗ | `booking_passengers` | C(via booking), R(pnr) | C(via booking), R(own) | R(all), U(minor fix) | R(all) | R(all) | Validate `BR-01`, `BR-02`, `BR-06`, `BR-07`; `document_number` mã hóa AES-256; self-FK `accompanying_adt_id` cho `INF`. |
| 13 | Vé điện tử | `tickets` | R(pnr) | R(own) | C(manual), R(all), U(status) | R(all) | R(all), U(status) | Sinh tự động bởi Worker hoặc CSKH nhập tay (`ADM-03`); số vé 13 chữ số duy nhất; **cấm xóa cứng**, chỉ đổi trạng thái (`ISSUED`/`VOID`/`REFUNDED`/`EXCHANGED`). |
| 14 | Bổ trợ | `booking_ancillaries` | C, R(pnr) | C, R(own) | R(all) | R(all) | R(all) | Cho phép mua thêm (`C`) sau khi xuất vé nếu còn `> 4h` (`FR-23`); **cấm sửa giảm hoặc xóa** sau khi đã thanh toán. |
| 15 | Thanh toán | `payments` | C(initiate), R(pnr) | C(initiate), R(own) | R(all), U(refund) | R(all) | R(all), U(refund) | **Cấm xóa cứng**; bắt buộc `UNIQUE(idempotency_key)` (`BR-10`); cập nhật `SUCCESS`/`FAILED` chỉ từ Webhook HMAC-SHA256 hoặc QueryDR (`SYS`). |
| 16 | Hậu mãi | `refund_exchange_requests` | C(via PNR), R(pnr) | C(own), R(own) | R(all), U, **APP** | R(all), U, **APP** | R(all), U, **APP** | Khách chỉ tạo (`C`) & xem (`R`); `CS_STAFF`/`OPS_ADMIN`/`SUPER_ADMIN` phê duyệt/từ chối (`FR-33`), bắt buộc ghi `approved_by` & `staff_note ≥ 10 ký tự`. |
| 17 | Kiểm toán | `audit_logs` | — (SYS C) | — (SYS C) | R(booking) | R(all) | R(all) | **Immutable (Append-only):** Chỉ hệ thống `C`; **tuyệt đối cấm `U` và `D`** với mọi vai trò; lưu tối thiểu **05 năm** (`NFR-03`). |

> **Lưu ý về Cấu hình Giá/Markup (`FR-28`) & CMS (`FR-30`):** Trong schema V1 hiện tại (`database-design.md`), 17 bảng cốt lõi tập trung cho lõi đặt vé và hậu mãi; các bảng mở rộng cho Quy tắc Markup (`markup_rules`) và CMS (`cms_banners`, `cms_articles`) thuộc nhóm quản trị `OPS_ADMIN` (`C, R, U, SD`) và `SUPER_ADMIN` (`C, R, U, D`), `GUEST`/`MEMBER` chỉ có quyền `R(pub)`.

---

## 3. Ma trận Truy vết CRUD theo API Operations (`openapi.yaml`)

### 3.1. Nhóm Xác thực & Thành viên (14 Operations)

| Method & Path | Vai trò cho phép | `READ` (Đọc bảng) | `CREATE` (Ghi mới) | `UPDATE` (Cập nhật) | `DELETE` (Xóa) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `POST /auth/register` | `GUEST` | `users` | `users` | — | — |
| `POST /auth/verify-otp` | `GUEST` | `users` | — | `users` (`status`) | — |
| `POST /auth/login` | `GUEST` | `users` | — | `users` (`failed_attempts`, `locked_until`) | — |
| `POST /auth/refresh` | `MEMBER`..`SUPER_ADMIN` | `users` | — | — | — |
| `POST /auth/logout` | `MEMBER`..`SUPER_ADMIN` | `auth_tokens` | *(Redis `jwt_blacklist:*`)* | `auth_tokens` (`revoked_at`) | — |
| `POST /auth/oauth2/google` | `GUEST` | `users` | `users` (nếu mới) | — | — |
| `POST /auth/forgot-password` | `GUEST` | `users` | — | — | — |
| `POST /auth/reset-password` | `GUEST` | `users` | — | `users` (`password_hash`) | — |
| `GET /member/profile` | `MEMBER` | `users` | — | — | — |
| `PUT /member/profile` | `MEMBER` | `users` | — | `users` | — |
| `GET /member/saved-passengers` | `MEMBER` | `saved_passengers` | — | — | — |
| `POST /member/saved-passengers` | `MEMBER` | — | `saved_passengers` | — | — |
| `DELETE /member/saved-passengers/{id}` | `MEMBER` | `saved_passengers` | — | — | `saved_passengers` |
| `GET /member/bookings` | `MEMBER` | `bookings`, `booking_segments`, `flights`, `users` | — | — | — |

### 3.2. Nhóm Tìm kiếm, Đặt chỗ, Thanh toán & MMB (23 Operations)

| Method & Path | Vai trò cho phép | `READ` (Đọc bảng) | `CREATE` (Ghi mới) | `UPDATE` (Cập nhật) | `DELETE` (Xóa) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET /public/airports` | Tất cả | `airports` | — | — | — |
| `POST /public/flights/search` | Tất cả | `flights`, `airlines`, `airports`, `flight_fare_classes` | — | — | — |
| `GET /public/flights/fare-calendar` | Tất cả | `flights`, `flight_fare_classes` | — | — | — |
| `GET /public/flights/{flightId}/fare-rules` | Tất cả | `flight_fare_classes` | — | — | — |
| `POST /public/flights/reprice` | Tất cả | `flights`, `flight_fare_classes` | — | — | — |
| `GET /public/flights/{flightId}/seat-map` | Tất cả | `flights`, `aircrafts`, `seat_inventories` | — | — | — |
| `POST /public/flights/{flightId}/seats/hold` | Tất cả | `seat_inventories` | *(Redis lock 30s)* | — | — |
| `GET /public/flights/{flightId}/ancillaries` | Tất cả | `flights`, `flight_fare_classes` | — | — | — |
| `POST /public/vouchers/validate` | Tất cả | `promotions` | — | — | — |
| `POST /public/bookings` | Tất cả | `flights`, `flight_fare_classes`, `seat_inventories`, `promotions` | `bookings`, `booking_segments`, `booking_passengers`, `booking_ancillaries`, `audit_logs` | `seat_inventories`, `flight_fare_classes`, `promotions` | — |
| `POST /public/payments/initiate` | Tất cả | `bookings`, `payments` | `payments` | — | — |
| `POST /webhooks/payments/{gateway}` | `SYS` (HMAC) | `payments`, `bookings`, `booking_passengers`, `booking_segments` | `tickets`, `audit_logs` | `payments`, `bookings`, `seat_inventories` | — |
| `GET /public/bookings/{pnrCode}/status` | Tất cả | `bookings`, `tickets` | — | — | — |
| `GET /public/bookings/{pnrCode}/eticket.pdf` | Tất cả | `bookings`, `tickets`, `booking_passengers`, `booking_segments` | — | — | — |
| `POST /public/bookings/{pnrCode}/vat-invoice` | Tất cả | `bookings`, `tickets` | `audit_logs` | `bookings` (`vat_invoice_info`) | — |
| `POST /public/bookings/lookup` | Tất cả | `bookings`, `booking_segments`, `booking_passengers`, `tickets`, `booking_ancillaries`, `flights` | — | — | — |
| `POST /public/bookings/{pnrCode}/resend-eticket` | Tất cả | `bookings`, `tickets` | — | — | — |
| `POST /public/bookings/{pnrCode}/ancillaries` | Tất cả | `bookings`, `flights`, `seat_inventories` | `booking_ancillaries`, `payments`, `audit_logs` | `bookings`, `seat_inventories` | — |
| `POST /public/bookings/{pnrCode}/irops/confirm` | Tất cả | `bookings` | `audit_logs` | `bookings` (`status`) | — |
| `POST /public/bookings/{pnrCode}/exchange/quote` | Tất cả | `bookings`, `booking_segments`, `flight_fare_classes`, `flights` | — | — | — |
| `POST /public/bookings/{pnrCode}/exchange` | Tất cả | `bookings`, `booking_segments`, `flight_fare_classes` | `refund_exchange_requests`, `payments`, `audit_logs` | `bookings` (`status`) | — |
| `POST /public/bookings/{pnrCode}/refund/quote` | Tất cả | `bookings`, `booking_segments`, `flight_fare_classes` | — | — | — |
| `POST /public/bookings/{pnrCode}/refund` | Tất cả | `bookings`, `booking_segments`, `flight_fare_classes` | `refund_exchange_requests`, `audit_logs` | `bookings` (`status`) | — |

### 3.3. Nhóm Quản trị Vận hành, CSKH & Đối soát (15 Operations)

| Method & Path | Vai trò cho phép | `READ` (Đọc bảng) | `CREATE` (Ghi mới) | `UPDATE` (Cập nhật) | `DELETE` (Xóa) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET /admin/dashboard/summary` | `CS_STAFF`, `OPS_ADMIN`, `SUPER_ADMIN` | `bookings`, `payments`, `tickets`, `flights` | — | — | — |
| `GET /admin/bookings` | `CS_STAFF`, `OPS_ADMIN`, `SUPER_ADMIN` | `bookings`, `booking_passengers`, `booking_segments` | — | — | — |
| `GET /admin/bookings/{id}` | `CS_STAFF`, `OPS_ADMIN`, `SUPER_ADMIN` | `bookings`, `booking_segments`, `booking_passengers`, `tickets`, `booking_ancillaries`, `payments`, `audit_logs` | — | — | — |
| `GET /admin/bookings/exceptions` | `CS_STAFF`, `OPS_ADMIN`, `SUPER_ADMIN` | `bookings`, `payments` | — | — | — |
| `POST /admin/bookings/{id}/manual-ticket` | `CS_STAFF`, `OPS_ADMIN`, `SUPER_ADMIN` | `bookings`, `booking_passengers`, `booking_segments` | `tickets`, `audit_logs` | `bookings`, `seat_inventories` | — |
| `POST /admin/bookings/{id}/force-refund` | `CS_STAFF`, `OPS_ADMIN`, `SUPER_ADMIN` | `bookings`, `payments` | `audit_logs` | `bookings`, `payments`, `seat_inventories` | — |
| `GET /admin/refund-exchange-requests` | `CS_STAFF`, `OPS_ADMIN`, `SUPER_ADMIN` | `refund_exchange_requests`, `bookings` | — | — | — |
| `POST /admin/refund-exchange-requests/{id}/decision` | `CS_STAFF`, `OPS_ADMIN`, `SUPER_ADMIN` | `refund_exchange_requests`, `bookings`, `payments`, `tickets` | `audit_logs` | `refund_exchange_requests`, `bookings`, `tickets`, `payments` | — |
| `GET /admin/airlines` | `OPS_ADMIN`, `SUPER_ADMIN` | `airlines` | — | — | — |
| `GET /admin/aircrafts` | `OPS_ADMIN`, `SUPER_ADMIN` | `aircrafts`, `airlines` | — | — | — |
| `GET /admin/flights` | `OPS_ADMIN`, `SUPER_ADMIN` | `flights`, `airlines`, `airports`, `flight_fare_classes` | — | — | — |
| `POST /admin/flights` | `OPS_ADMIN`, `SUPER_ADMIN` | `airlines`, `airports`, `aircrafts` | `flights`, `flight_fare_classes`, `seat_inventories`, `audit_logs` | — | — |
| `PATCH /admin/flights/{id}/status` | `OPS_ADMIN`, `SUPER_ADMIN` | `flights` | `audit_logs` | `flights` (`status`) | — |
| `POST /admin/flights/{flightId}/irops-notify` | `CS_STAFF`, `OPS_ADMIN`, `SUPER_ADMIN` | `flights`, `bookings`, `booking_segments` | `audit_logs` | `bookings` (`status = SCHEDULE_CHANGED`) | — |
| `GET /admin/reports/reconciliation/export` | `SUPER_ADMIN` (Finance) | `bookings`, `payments`, `tickets`, `refund_exchange_requests` | — | — | — |

---

## 4. Quy tắc Toàn vẹn, Xóa dữ liệu & Đồng thời (Data Integrity Policies)

1. **Chính sách Không Xóa Cứng (Zero Hard-Delete Policy cho Dữ liệu Tài chính):**
   - Toàn bộ 7 bảng lõi tài chính & vận hành (`bookings`, `booking_segments`, `booking_passengers`, `tickets`, `booking_ancillaries`, `payments`, `refund_exchange_requests`) **không bao giờ xóa vật lý** trên môi trường Production để phục vụ đối soát 3 chiều và kiểm toán.
   - Bảng duy nhất cho phép người dùng xóa cứng (`DELETE`) là `saved_passengers` (dữ liệu cá nhân do thành viên tự quản lý).
2. **Chính sách Bất biến (Append-only Immutability):**
   - `audit_logs` chỉ cho phép `INSERT` từ tầng ứng dụng/event listener; thu hồi quyền `UPDATE` và `DELETE` ở mức Database Role, lưu trữ tối thiểu **5 năm** (`NFR-03`).
3. **Kiểm soát Đồng thời (Concurrency Control):**
   - `seat_inventories` và `flight_fare_classes` sử dụng cột `version BIGINT` (`version: true` trong Sequelize) kết hợp khóa Redis 30s để bảo đảm tỷ lệ bán trùng ghế = **0%** (`NFR-04`).
   - `bookings.idempotency_key` và `payments.idempotency_key` có ràng buộc `UNIQUE` ngăn tạo đơn hoặc trừ tiền trùng lặp (`BR-10`).
4. **Bảo mật Dữ liệu Nhạy cảm (PII Encryption):**
   - Trường `document_number` trong `saved_passengers` và `booking_passengers` bắt buộc mã hóa **AES-256-GCM** trước khi lưu vào MySQL 8.0 (`NFR-03`).
   - Tuyệt đối không có cột lưu số thẻ ngân hàng, mã CVV/CVC hay ngày hết hạn thẻ ở bất kỳ bảng nào (tuân thủ **PCI-DSS SAQ-A**).
