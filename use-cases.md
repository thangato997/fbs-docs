# Đặc tả Chi tiết Ca sử dụng (Use Case Specifications) – Flight Booking System (FBS)

**Dự án:** Website Đặt vé Máy bay – Flight Booking System (`FBS-WEB`)  
**Phiên bản:** 1.0 | **Ngày lập:** 29/11/2026  
**Tài liệu tham chiếu:** [`srs.md`](./srs.md) · [`uml-diagrams.md`](./uml-diagrams.md) · [`wireframe-spec.md`](./wireframe-spec.md) · [`openapi.yaml`](./openapi.yaml) · [`brd.md`](./brd.md)

> **Phạm vi mở rộng so với SRS v1.0:** Tài liệu [`srs.md`](./srs.md) (Phần IV) đặc tả 3 Use Case trọng tâm (`UC-01`..`UC-03`). Tài liệu này giữ nguyên và chuẩn hóa đồng bộ `UC-01`..`UC-03`, đồng thời bổ sung đầy đủ `UC-04`..`UC-14` nhằm đạt **độ phủ 100% cho toàn bộ `FR-01`..`FR-37` và `BR-01`..`BR-15`** ở cả Cổng Khách hàng và Cổng Quản trị.

---

## 1. Danh mục Tổng hợp & Ma trận Truy vết (UC ↔ FR ↔ BR ↔ Screen ↔ API)

| Mã UC | Tên Use Case | Tác nhân chính | Yêu cầu Chức năng (`FR`) | Quy tắc (`BR`) | Màn hình (`wireframe-spec.md`) | API chính (`openapi.yaml`) |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **UC-01** | Tìm kiếm và Đặt vé máy bay (End-to-End Booking) | `GUEST`, `MEMBER` | `FR-06`, `FR-07`, `FR-08`, `FR-09`, `FR-10`, `FR-11`, `FR-12`, `FR-13`, `FR-14`, `FR-15`, `FR-16` | `BR-01`..`BR-09`, `BR-11`, `BR-14` | `SCR-01`..`SCR-06` | `GET /public/airports`, `POST /public/flights/search`, `GET /public/flights/fare-calendar`, `GET /public/flights/{flightId}/fare-rules`, `POST /public/flights/reprice`, `GET /public/flights/{flightId}/seat-map`, `POST /public/flights/{flightId}/seats/hold`, `GET /public/flights/{flightId}/ancillaries`, `POST /public/vouchers/validate`, `POST /public/bookings` |
| **UC-02** | Thanh toán Trực tuyến và Xuất vé Tự động | `GUEST`, `MEMBER`, Payment Gateway, GDS | `FR-16`, `FR-17`, `FR-18`, `FR-19` | `BR-08`, `BR-10`, `BR-13` | `SCR-06`, `SCR-07` | `POST /public/payments/initiate`, `POST /webhooks/payments/{gateway}`, `GET /public/bookings/{pnrCode}/status`, `GET /public/bookings/{pnrCode}/eticket.pdf` |
| **UC-03** | Yêu cầu Hoàn vé / Đổi lịch bay (Post-Booking) | `GUEST`, `MEMBER`, `CS_STAFF` | `FR-24`, `FR-25` | `BR-12` | `SCR-11`, `SCR-12`, `SCR-13` | `POST /public/bookings/{pnrCode}/exchange/quote`, `POST /public/bookings/{pnrCode}/exchange`, `POST /public/bookings/{pnrCode}/refund/quote`, `POST /public/bookings/{pnrCode}/refund` |
| **UC-04** | Đăng ký, Xác thực OTP, Đăng nhập, Đăng xuất & Quên mật khẩu | `GUEST`, `MEMBER`..`SUPER_ADMIN` | `FR-01`, `FR-02`, `FR-03` | — | `SCR-08`, Header / Drawer | `POST /auth/register`, `POST /auth/verify-otp`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`, `POST /auth/oauth2/google`, `POST /auth/forgot-password`, `POST /auth/reset-password` |
| **UC-05** | Quản lý Hồ sơ, Hành khách đã lưu & Lịch sử / Điểm thưởng | `MEMBER` | `FR-04`, `FR-05` | `BR-06` | `SCR-09`, `SCR-10` | `GET/PUT /member/profile`, `GET/POST /member/saved-passengers`, `DELETE /member/saved-passengers/{id}`, `GET /member/bookings` |
| **UC-06** | Tra cứu Đặt chỗ Công khai, Tải/Gửi lại Vé & Mua thêm Add-on | `GUEST`, `MEMBER` | `FR-21`, `FR-22`, `FR-23` | `BR-14` | `SCR-11`, `SCR-12` | `POST /public/bookings/lookup`, `GET /public/bookings/{pnrCode}/eticket.pdf`, `POST /public/bookings/{pnrCode}/resend-eticket`, `POST /public/bookings/{pnrCode}/ancillaries` |
| **UC-07** | Đăng ký & Xuất Hóa đơn Điện tử VAT | `GUEST`, `MEMBER`, E-Invoice API | `FR-20` | `BR-15` | `SCR-06`, `SCR-12` | `POST /public/bookings/{pnrCode}/vat-invoice` |
| **UC-08** | Tiếp nhận & Xác nhận Thay đổi Lịch bay IROPS (Khách hàng) | `GUEST`, `MEMBER` | `FR-24`, `FR-25`, `FR-34` | `BR-12`, `BR-14` | `SCR-12`, `SCR-13` | `POST /public/bookings/{pnrCode}/irops/confirm` |
| **UC-09** | Quản lý Danh mục Hàng không, Lịch bay & Kho ghế | `OPS_ADMIN`, `SUPER_ADMIN` | `FR-26`, `FR-27` | `BR-14` | `ADM-06`, `ADM-07` | `GET /admin/airlines`, `GET /admin/aircrafts`, `GET/POST /admin/flights`, `PATCH /admin/flights/{id}/status` |
| **UC-10** | Quản lý Quy tắc Giá / Markup, Voucher & CMS Nội dung | `OPS_ADMIN`, `SUPER_ADMIN` | `FR-28`, `FR-29`, `FR-30` | `BR-11` | `ADM-08`, `ADM-09` | *(Admin Pricing / Voucher / CMS APIs)* |
| **UC-11** | Tra cứu Đơn hàng & Xử lý Hàng đợi Đơn lỗi (`FAILED`/`LATE`) | `CS_STAFF`, `OPS_ADMIN`, `SUPER_ADMIN` | `FR-31`, `FR-32` | `BR-13` | `ADM-02`, `ADM-03` | `GET /admin/bookings`, `GET /admin/bookings/{id}`, `GET /admin/bookings/exceptions`, `POST /admin/bookings/{id}/manual-ticket`, `POST /admin/bookings/{id}/force-refund` |
| **UC-12** | Thẩm định & Phê duyệt Yêu cầu Hoàn vé / Đổi vé | `CS_STAFF`, `OPS_ADMIN`, `SUPER_ADMIN` | `FR-33` | `BR-12` | `ADM-04` | `GET /admin/refund-exchange-requests`, `POST /admin/refund-exchange-requests/{id}/decision` |
| **UC-13** | Phát Thông báo Thay đổi Lịch bay Hàng loạt (Mass IROPS) | `CS_STAFF`, `OPS_ADMIN`, `SUPER_ADMIN` | `FR-34` | `BR-14` | `ADM-05`, `ADM-07` | `POST /admin/flights/{flightId}/irops-notify` |
| **UC-14** | Theo dõi Dashboard, Đối soát Tài chính 3 chiều & Xuất Báo cáo | `CS_STAFF`, `OPS_ADMIN`, `SUPER_ADMIN` | `FR-35`, `FR-36`, `FR-37` | — | `ADM-01`, `ADM-11` | `GET /admin/dashboard/summary`, `GET /admin/reports/reconciliation/export` |

---

## 2. Đặc tả Chi tiết Các Ca sử dụng — Cổng Khách hàng (`UC-01`..`UC-08`)

### UC-01: Tìm kiếm và Đặt vé máy bay (End-to-End Booking)

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| **Mã / Tên Use Case** | `UC-01` — Tìm kiếm và Đặt vé máy bay (End-to-End Booking) |
| **Tác nhân (Actors)** | Chính: Khách hàng (`GUEST` hoặc `MEMBER`) · Phụ: Hãng bay/GDS |
| **Mô tả ngắn** | Khách hàng tìm kiếm chuyến bay, so sánh giá All-in và gói Fare Family, xác thực giá Re-pricing, nhập thông tin hành khách, chọn ghế/dịch vụ bổ trợ, áp dụng Voucher và khởi tạo đơn đặt chỗ giữ ghế TTL 15 phút. |
| **Tiền điều kiện** | Khách hàng truy cập `SCR-01` qua trình duyệt hỗ trợ (Chrome/Safari/Edge/Firefox). |
| **Luồng chính (Main Flow)** | 1. Khách hàng chọn loại hành trình (`ONE_WAY`/`ROUND_TRIP`/`MULTI_CITY` 2–5 chặng), sân bay đi/đến (Autocomplete `GET /public/airports`), ngày bay, số lượng `ADT`/`CHD`/`INF`, hạng khoang và bấm **Tìm chuyến bay**.<br>2. Hệ thống validate `BR-02`, `BR-03`, `BR-04`, `BR-05`, gọi `POST /public/flights/search` và hiển thị danh sách chuyến bay giá **All-in** theo giờ địa phương (`BR-14`) tại `SCR-02`.<br>3. Khách hàng sử dụng Lịch giá rẻ (`FR-07`), bộ lọc giao `AND` / sắp xếp (`FR-08`), xem chi tiết hành trình & Fare Rules tiếng Việt (`FR-09`) và chọn gói Fare Family (`SCR-03`).<br>4. Hệ thống gọi `POST /public/flights/reprice` (`BR-09`, ≤ 500ms) xác thực giá & tồn kho thực tế.<br>5. Tại `SCR-04`, khách hàng nhập thông tin liên hệ và thông tin từng hành khách (tên IN HOA không dấu, ngày sinh, quốc tịch, CCCD/Hộ chiếu) và bấm **Tiếp tục**.<br>6. Tại `SCR-05`, khách hàng chọn ghế trên sơ đồ 2D (khóa tạm Redis 30s), chọn hành lý ký gửi / suất ăn / bảo hiểm (`FR-13`, `FR-14`).<br>7. Khách hàng bấm **Tiếp tục thanh toán**; hệ thống validate `BR-01`..`BR-07`, mã hóa AES-256 số giấy tờ, khóa ghế DB bằng Optimistic Locking (cột `version`), khởi tạo đơn `PENDING_PAYMENT` kèm mã PNR 6 ký tự và đồng hồ TTL **15 phút** (`BR-08`), điều hướng sang `SCR-06`.<br>8. Tại `SCR-06`, khách hàng có thể nhập mã giảm giá (`POST /public/vouchers/validate`, `BR-11`) để trừ tiền trực tiếp vào tổng đơn. |
| **Luồng thay thế (Alternative Flows)** | • **AF-1 (Khứ hồi / Multi-city):** Tại bước 3, khách chọn lần lượt từng chặng rồi gom tất cả chặng vào bước 4 Re-pricing đồng thời.<br>• **AF-2 (Saved Passengers):** Tại bước 5, `MEMBER` chọn nhanh hành khách đã lưu từ `GET /member/saved-passengers` (`FR-04`).<br>• **AF-3 (Chia sẻ & Cảnh báo giá):** Tại bước 2, khách tạo Short Link chia sẻ (TTL 60p) hoặc đăng ký Price Alert (`FR-10`).<br>• **AF-4 (Bỏ qua Ancillaries):** Tại bước 6, khách bấm **Bỏ qua, đến thanh toán** với chi phí bổ trợ = 0. |
| **Luồng ngoại lệ (Exception Flows)** | • **EF-1 (Đổi giá / Hết chỗ tại Re-pricing):** Nếu giá thay đổi, hiển thị Modal yêu cầu bấm **Đồng ý giá mới** mới được sang `SCR-04`; nếu hết chỗ (`409`), chỉ cho quay lại refresh `SCR-02`.<br>• **EF-2 (Sai độ tuổi / Hộ chiếu):** Em bé đủ 2 tuổi vào ngày bay hoặc hộ chiếu bay quốc tế còn `< 6 tháng` (`BR-07`) → chặn submit và báo lỗi cụ thể từng hành khách.<br>• **EF-3 (Ghế cửa thoát hiểm / Xung đột ghế):** Chọn `EXIT_ROW` cho `CHD`/`INF`/khách `≥ 60 tuổi` → chặn; Optimistic Lock gặp xung đột `409` → báo Toast, tô xám ghế bị trùng để chọn lại.<br>• **EF-4 (Quá hạn TTL 15 phút):** Worker tự động hủy đơn sang `EXPIRED` và giải phóng ghế. |
| **Hậu điều kiện** | Bản ghi `bookings` (`PENDING_PAYMENT`), `booking_segments`, `booking_passengers`, `booking_ancillaries` được tạo thành công; ghế được khóa (`LOCKED`) và ghi `audit_logs`. |

---

### UC-02: Thanh toán Trực tuyến và Xuất vé Tự động

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| **Mã / Tên Use Case** | `UC-02` — Thanh toán Trực tuyến và Xuất vé Tự động |
| **Tác nhân (Actors)** | Chính: Khách hàng (`GUEST` / `MEMBER`) · Phụ: Cổng thanh toán (VNPay/MoMo/Napas/3DS2), Hãng bay/GDS, Email/SMS, AWS S3 |
| **Mô tả ngắn** | Khách hàng hoàn tất thanh toán qua cổng thanh toán bảo mật đạt chuẩn PCI-DSS SAQ-A; hệ thống tiếp nhận Webhook HMAC-SHA256 và tự động xuất vé E-Ticket 13 chữ số 24/7. |
| **Tiền điều kiện** | Đơn hàng đang ở trạng thái `PENDING_PAYMENT` và `ttl_expires_at > NOW()`. |
| **Luồng chính (Main Flow)** | 1. Tại `SCR-06`, khách hàng tick đồng ý điều kiện vé, chọn phương thức thanh toán (`VNPAY_QR`, `MOMO`, `NAPAS_ATM`, `CARD_INTL`) và bấm **Thanh toán ngay** (nút chuyển `Loading + Disabled`).<br>2. Hệ thống gọi `POST /public/payments/initiate` kèm `Idempotency-Key` (UUIDv4, `BR-10`), tạo bản ghi `payments` (`PENDING`) và chuyển hướng sang cổng thanh toán.<br>3. Khách hàng quét QR hoặc xác thực thẻ qua OTP / 3DS2.<br>4. Cổng thanh toán trừ tiền thành công và gửi IPN/Webhook có chữ ký `HMAC-SHA256` tới `POST /webhooks/payments/{gateway}`.<br>5. Hệ thống xác thực chữ ký, cập nhật `payments.status = SUCCESS`, `bookings.status = PAID_PENDING_TICKET`, trả `200 OK` cho cổng thanh toán và kích hoạt Async Ticketing Worker.<br>6. Worker gọi API `Issue_Ticket` sang Hãng bay/GDS và nhận về danh sách Số vé điện tử **13 chữ số** cho từng khách/chặng.<br>7. Hệ thống lưu bảng `tickets` (`ISSUED`), chuyển `bookings.status = TICKETED`, `seat_inventories.status = BOOKED`, sinh file PDF E-Ticket (chuẩn IATA + QR) lưu AWS S3 Private Storage và gửi Email/SMS.<br>8. Màn hình `SCR-07` tự động polling mỗi 3 giây (`GET /public/bookings/{pnrCode}/status`) và hiển thị trạng thái thành công cùng mã PNR, số vé 13 số và nút **Tải vé PDF**. |
| **Luồng thay thế (Alternative Flows)** | • **AF-1 (Thanh toán thất bại nhưng còn TTL):** Ngân hàng từ chối/khách hủy tại bước 3 → redirect về `SCR-06`, đơn giữ `PENDING_PAYMENT` để đổi phương thức thanh toán khác.<br>• **AF-2 (Duplicate IPN):** Cổng thanh toán gửi trùng Webhook cho giao dịch đã `SUCCESS` → hệ thống bỏ qua an toàn và trả `200 OK` (`FR-18`). |
| **Luồng ngoại lệ (Exception Flows)** | • **EF-1 (Lỗi xuất vé tự động — `TICKETING_FAILED`):** Tiền đã thu nhưng API GDS lỗi/timeout → chuyển `TICKETING_FAILED`, hiển thị thông báo CSKH xử lý trong 30 phút tại `SCR-07` và đẩy cảnh báo khẩn lên `ADM-03` + Telegram/Slack (`FR-32`).<br>• **EF-2 (Thanh toán muộn — `LATE_PAYMENT`):** Webhook thành công về sau khi đơn đã chuyển `EXPIRED` → tuyệt đối không tự xuất vé (`BR-13`), chuyển `LATE_PAYMENT`, cảnh báo `ADM-03` để hoàn tiền 100% hoặc đặt lại theo xác nhận khách.<br>• **EF-3 (Chữ ký Webhook không hợp lệ):** Từ chối HTTP `401/403`, ghi log cảnh báo an ninh. |
| **Hậu điều kiện** | Đơn đạt `TICKETED`, khách nhận được PDF E-Ticket hợp lệ, giao dịch sẵn sàng đối soát 3 chiều. |

---

### UC-03: Yêu cầu Hoàn vé / Đổi lịch bay (Post-Booking)

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| **Mã / Tên Use Case** | `UC-03` — Yêu cầu Hoàn vé / Đổi lịch bay (Post-Booking) |
| **Tác nhân (Actors)** | Chính: Khách hàng (`GUEST` / `MEMBER`) · Phụ: `CS_STAFF`, Cổng thanh toán, GDS |
| **Mô tả ngắn** | Khách hàng tra cứu đơn đã xuất vé, xem chiết tính chi phí đổi lịch bay hoặc số tiền dự kiến hoàn vé theo Fare Rules và gửi yêu cầu xử lý trực tuyến. |
| **Tiền điều kiện** | Đơn ở trạng thái `TICKETED` (hoặc `SCHEDULE_CHANGED` khi IROPS) và thời điểm gửi trước giờ khởi hành tối thiểu 3–6 giờ (trừ IROPS). |
| **Luồng chính (Main Flow)** | **[Nhánh A — Đổi lịch bay (`FR-24`)]**<br>1A. Từ `SCR-12`, khách bấm **Đổi lịch bay** sang `SCR-13`, chọn chặng, hành khách và ngày/chuyến bay mới.<br>2A. Hệ thống gọi `POST /public/bookings/{pnrCode}/exchange/quote` tính `Tổng phí đổi = Phí đổi cố định + max(0, Giá mới - Giá cũ)` (không hoàn chênh lệch âm).<br>3A. Khách xác nhận và bấm **Thanh toán phí đổi & Đổi vé** (`POST /public/bookings/{pnrCode}/exchange`).<br>4A. Sau khi thanh toán phí chênh lệch, hệ thống gọi Reissue GDS, đánh dấu vé cũ `EXCHANGED`, cấp số vé 13 chữ số mới (`TICKETED`) và gửi E-Ticket mới qua Email.<br>**[Nhánh B — Hoàn vé (`FR-25`)]**<br>1B. Từ `SCR-12`, khách bấm **Hoàn vé** sang `SCR-13`, chọn hành khách/chặng cần hoàn.<br>2B. Hệ thống gọi `POST /public/bookings/{pnrCode}/refund/quote` hiển thị chiết tính: `Tiền hoàn = Giá vé - Phí hoàn hãng - Phí dịch vụ không hoàn (BR-12)`.<br>3B. Khách chọn lý do hoàn, đính kèm minh chứng (nếu bất khả kháng) và bấm **Xác nhận gửi yêu cầu hoàn vé** (`POST /public/bookings/{pnrCode}/refund`).<br>4B. Hệ thống tạo `refund_exchange_requests` (`PENDING`), chuyển booking sang `REFUND_REQUESTED`, hiển thị Timeline theo dõi và đẩy sang hàng đợi `ADM-04` (`UC-12`). |
| **Luồng thay thế (Alternative Flows)** | • **AF-1 (Hoàn/Đổi do IROPS):** Chuyến bay thuộc diện IROPS → `is_involuntary = TRUE`, phí phạt = 0 ₫, hoàn 100% kể cả phí dịch vụ.<br>• **AF-2 (Không tự động Reissue được):** Hệ thống đặt trạng thái `CHANGE_REQUESTED` và đẩy sang `ADM-04` để `CS_STAFF` xử lý trong 30 phút. |
| **Luồng ngoại lệ (Exception Flows)** | • **EF-1 (Vé Non-refundable / Non-exchangeable):** Vô hiệu hóa nút gửi yêu cầu kèm tooltip giải thích theo Fare Rules.<br>• **EF-2 (Sát giờ bay `< 3–6h`):** Từ chối xử lý online và hướng dẫn liên hệ Hotline khẩn cấp tại sân bay. |
| **Hậu điều kiện** | Yêu cầu đổi/hoàn được ghi nhận trong `refund_exchange_requests` và `audit_logs`; nếu đổi tự động thành công, vé mới được xuất và gửi khách. |

---

### UC-04: Đăng ký, Xác thực OTP, Đăng nhập & Quên mật khẩu

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| **Mã / Tên Use Case** | `UC-04` — Đăng ký, Xác thực OTP, Đăng nhập & Quên mật khẩu |
| **Tác nhân (Actors)** | Chính: Khách vãng lai (`GUEST`) · Phụ: Google/Facebook OAuth2, Email/SMS Gateway |
| **Mô tả ngắn** | Cho phép khách hàng tạo tài khoản thành viên, xác thực OTP, đăng nhập an toàn (Email/SĐT hoặc Social Auth) và khôi phục mật khẩu khi quên (`FR-01`, `FR-02`, `FR-03`). |
| **Tiền điều kiện** | Người dùng chưa đăng nhập, đang truy cập `SCR-08`. |
| **Luồng chính (Main Flow)** | **[Đăng ký]:** 1. Nhập Email/SĐT, Họ tên, Mật khẩu (`≥ 8` ký tự gồm hoa, thường, số, đặc biệt) → `POST /auth/register`.<br>2. Hệ thống tạo `users` (`PENDING_VERIFY`), gửi OTP 6 chữ số (hiệu lực 3 phút).<br>3. Nhập 6 số OTP → `POST /auth/verify-otp` → kích hoạt `ACTIVE` và cấp JWT Access/Refresh Token.<br>**[Đăng nhập]:** 4. Nhập Email/SĐT & Mật khẩu → `POST /auth/login` → xác thực BCrypt, reset `failed_attempts = 0`, trả JWT tokens. |
| **Luồng thay thế (Alternative Flows)** | • **AF-1 (Đăng nhập Google/Facebook OAuth2):** Bấm nút Social Login → `POST /auth/oauth2/google` → tự động tạo tài khoản `ACTIVE` nếu email chưa tồn tại.<br>• **AF-2 (Quên mật khẩu):** Gửi email tại `POST /auth/forgot-password` → nhận link chứa token dùng 1 lần (hiệu lực 15 phút) → nhập mật khẩu mới tại `POST /auth/reset-password` → vô hiệu token ngay sau khi đổi.<br>• **AF-3 (Gửi lại OTP):** Cho phép bấm gửi lại sau 60 giây đếm ngược.<br>• **AF-4 (Đăng xuất):** Người dùng đã đăng nhập bấm **Đăng xuất** trên Header / Mobile Drawer / Hồ sơ (`SCR-09`) / Admin Topbar → gọi `POST /auth/logout` thu hồi `refreshToken` trong `auth_tokens` (hoặc toàn bộ thiết bị nếu `allDevices = true`), đưa `accessToken` vào Redis blacklist và xóa trạng thái phiên cục bộ (đồng bộ giữa các tab). |
| **Luồng ngoại lệ (Exception Flows)** | • **EF-1 (Trùng Email/SĐT):** Báo lỗi `409` khi đăng ký.<br>• **EF-2 (Vượt giới hạn OTP):** Khóa gửi OTP nếu quá **5 lần/giờ** (`429`).<br>• **EF-3 (Sai mật khẩu 5 lần liên tiếp):** Khóa tài khoản tạm thời **15 phút** (`status = LOCKED`, `locked_until = NOW() + 15m`, `FR-02`).<br>• **EF-4 (OTP hoặc Reset Token hết hạn/sai):** Báo lỗi `400` yêu cầu cấp mã mới. |
| **Hậu điều kiện** | Tài khoản được tạo/xác thực/đăng nhập hợp lệ kèm cặp JWT token. |

---

### UC-05: Quản lý Hồ sơ, Hành khách đã lưu & Lịch sử Đặt vé / Điểm thưởng

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| **Mã / Tên Use Case** | `UC-05` — Quản lý Hồ sơ, Hành khách đã lưu & Lịch sử Đặt vé / Điểm thưởng |
| **Tác nhân (Actors)** | Chính: Thành viên (`MEMBER`) |
| **Mô tả ngắn** | Thành viên cập nhật thông tin cá nhân, quản lý danh sách người đi cùng (`Saved Passengers`) để điền nhanh khi đặt vé, xem lịch sử đặt vé và điểm thưởng tích lũy (`FR-04`, `FR-05`). |
| **Tiền điều kiện** | Người dùng đã đăng nhập với vai trò `MEMBER` (JWT hợp lệ). |
| **Luồng chính (Main Flow)** | 1. Truy cập `SCR-09`: hệ thống tải hồ sơ & điểm thưởng (`GET /member/profile`) và danh sách hành khách đã lưu (`GET /member/saved-passengers`).<br>2. Thành viên cập nhật họ tên/SĐT (`PUT /member/profile`) hoặc thêm/sửa/xóa hành khách thường xuyên (`POST`/`DELETE /member/saved-passengers`).<br>3. Hệ thống validate định dạng tên in hoa không dấu (`BR-06`), logic ngày sinh và mã hóa số CCCD/Hộ chiếu bằng **AES-256** (`NFR-03`) trước khi lưu.<br>4. Truy cập `SCR-10`: hệ thống gọi `GET /member/bookings` hiển thị các tab *Sắp bay*, *Đang đi*, *Đã hoàn thành*, *Đã hủy* cùng lịch sử điểm thưởng (chỉ cộng sau khi chuyến bay chuyển `DEPARTED`, `FR-05`). |
| **Luồng thay thế (Alternative Flows)** | • **AF-1 (Lưu tự động lúc đặt vé):** Tại `SCR-04`, thành viên tick checkbox *Lưu vào Danh sách hành khách thường xuyên* để tự động tạo bản ghi trong `saved_passengers`. |
| **Luồng ngoại lệ (Exception Flows)** | • **EF-1 (Sai định dạng tên hoặc ngày sinh tương lai):** Trả `422` và giữ nguyên form để chỉnh sửa.<br>• **EF-2 (Truy cập/Xóa ID không thuộc tài khoản):** Trả `403`/`404` ngăn rò rỉ dữ liệu IDOR. |
| **Hậu điều kiện** | Hồ sơ và danh sách `saved_passengers` được lưu trữ bảo mật và sẵn sàng dùng tại `SCR-04`. |

---

### UC-06: Tra cứu Đặt chỗ Công khai, Tải/Gửi lại Vé & Mua thêm Dịch vụ Bổ trợ

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| **Mã / Tên Use Case** | `UC-06` — Tra cứu Đặt chỗ Công khai, Tải/Gửi lại Vé & Mua thêm Dịch vụ Bổ trợ |
| **Tác nhân (Actors)** | Chính: Khách hàng (`GUEST` / `MEMBER`) · Phụ: Payment Gateway, AWS S3, Email/SMS |
| **Mô tả ngắn** | Cho phép mọi khách hàng (không cần đăng nhập) tra cứu đơn bằng PNR + Họ/Email, tải hoặc gửi lại PDF E-Ticket và mua bổ sung hành lý/ghế/suất ăn trước giờ bay (`FR-21`, `FR-22`, `FR-23`). |
| **Tiền điều kiện** | Khách hàng có mã PNR 6 ký tự và Họ hành khách hoặc Email liên hệ. |
| **Luồng chính (Main Flow)** | 1. Tại `SCR-11`, khách nhập `PNR` (`[A-Z0-9]{6}`) và `Họ` (hoặc Email), bấm **Tra cứu** (`POST /public/bookings/lookup`).<br>2. Hệ thống đối chiếu không phân biệt hoa thường và mở `SCR-12` hiển thị hành trình (giờ địa phương, `BR-14`), hành khách, số vé 13 số và dịch vụ đã mua.<br>3. Khách bấm **Tải vé PDF** (`GET /public/bookings/{pnrCode}/eticket.pdf` qua S3 Presigned URL) hoặc **Gửi lại Email/SMS** (`POST /public/bookings/{pnrCode}/resend-eticket`).<br>4. Để mua thêm Add-on, khách bấm **Mua thêm dịch vụ bổ trợ**, chọn hành lý/ghế/suất ăn cho từng khách/chặng (`POST /public/bookings/{pnrCode}/ancillaries`) và thanh toán phần phát sinh qua Cổng thanh toán. |
| **Luồng thay thế (Alternative Flows)** | • **AF-1 (Truy cập từ lịch sử `MEMBER`):** Từ `SCR-10`, click trực tiếp vào đơn để mở `SCR-12` không cần nhập lại PNR. |
| **Luồng ngoại lệ (Exception Flows)** | • **EF-1 (Không khớp PNR + Họ/Email):** Báo lỗi `404` không tiết lộ tồn tại PNR riêng lẻ.<br>• **EF-2 (Spam gửi lại vé):** Quá **3 lần/giờ** (`FR-22`) → chặn `429`.<br>• **EF-3 (Mua thêm Add-on quá muộn / Hủy Add-on cũ):** Thời gian tới giờ bay `≤ 4 giờ` → vô hiệu hóa nút mua thêm; tuyệt đối không cho phép giảm/hủy dịch vụ bổ trợ đã thanh toán (`FR-23`). |
| **Hậu điều kiện** | Khách nhận được vé PDF hoặc dịch vụ bổ trợ mới được ghi nhận vào `booking_ancillaries` và cập nhật tổng đơn. |

---

### UC-07: Đăng ký & Xuất Hóa đơn Điện tử VAT

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| **Mã / Tên Use Case** | `UC-07` — Đăng ký & Xuất Hóa đơn Điện tử VAT |
| **Tác nhân (Actors)** | Chính: Khách hàng (`GUEST` / `MEMBER`) · Phụ: Đối tác Hóa đơn điện tử (Viettel S-Invoice / VNPT E-Invoice) |
| **Mô tả ngắn** | Khách hàng cung cấp thông tin doanh nghiệp để xuất hóa đơn điện tử VAT hợp pháp ngay lúc Checkout hoặc bổ sung trong vòng 72 giờ kể từ lúc xuất vé (`FR-20`, `BR-15`). |
| **Tiền điều kiện** | Đơn hàng đang ở `SCR-06` hoặc đã `TICKETED` tại `SCR-12` trong thời hạn `≤ 72 giờ` kể từ `tickets.issued_at` và chưa xuất VAT. |
| **Luồng chính (Main Flow)** | 1. Khách bật Toggle VAT tại `SCR-06` hoặc bấm **Đăng ký hóa đơn VAT** tại `SCR-12`.<br>2. Nhập Mã số thuế (`^\d{10}(-\d{3})?$`), bấm tra cứu tự động điền Tên công ty & Địa chỉ, nhập Email nhận hóa đơn.<br>3. Gửi `POST /public/bookings/{pnrCode}/vat-invoice`.<br>4. Hệ thống kiểm tra điều kiện `NOW() - issued_at ≤ 72 giờ` (`BR-15`), xác thực MST qua API đối tác E-Invoice, lưu thông tin vào `bookings.vat_invoice_info` (JSON), gọi xuất hóa đơn XML/PDF và gửi về email khách. |
| **Luồng thay thế (Alternative Flows)** | • **AF-1 (Đăng ký từ lúc Checkout):** Thông tin VAT được lưu cùng đơn và tự động đẩy sang E-Invoice ngay sau khi đơn chuyển `TICKETED`. |
| **Luồng ngoại lệ (Exception Flows)** | • **EF-1 (Quá hạn 72 giờ):** Ẩn/vô hiệu hóa nút đăng ký VAT và trả lỗi `422` nếu gọi API trực tiếp.<br>• **EF-2 (MST không hợp lệ / Lỗi đối tác E-Invoice):** Thông báo khách kiểm tra lại MST hoặc xếp hàng đợi retry phát hành. |
| **Hậu điều kiện** | Thông tin VAT và số hóa đơn điện tử được lưu trong `bookings.vat_invoice_info` và ghi `audit_logs`. |

---

### UC-08: Tiếp nhận & Xác nhận Thay đổi Lịch bay IROPS (Khách hàng)

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| **Mã / Tên Use Case** | `UC-08` — Tiếp nhận & Xác nhận Thay đổi Lịch bay IROPS (Khách hàng) |
| **Tác nhân (Actors)** | Chính: Khách hàng (`GUEST` / `MEMBER`) · Phụ: Hệ thống GDS |
| **Mô tả ngắn** | Khi hãng bay hủy chuyến hoặc đổi giờ bay `≥ 4 tiếng` (IROPS), khách hàng nhận thông báo và tự chọn đồng ý lịch mới hoặc yêu cầu Đổi/Hoàn 100% miễn phí trực tuyến. |
| **Tiền điều kiện** | Đơn đặt chỗ đang ở trạng thái `SCHEDULE_CHANGED` (do hệ thống hoặc `ADM-05` kích hoạt). |
| **Luồng chính (Main Flow)** | 1. Khách nhấn liên kết từ Email/SMS thông báo IROPS hoặc tra cứu tại `SCR-11` → mở `SCR-12`.<br>2. Banner cảnh báo IROPS hiển thị nổi bật giờ bay cũ (gạch ngang) và giờ bay mới kèm 2 lựa chọn.<br>3. Khách bấm **Đồng ý lịch bay mới** → hệ thống gọi `POST /public/bookings/{pnrCode}/irops/confirm`, thực hiện re-confirm trên GDS, cập nhật đơn về `TICKETED` và gửi lại E-Ticket cập nhật. |
| **Luồng thay thế (Alternative Flows)** | • **AF-1 (Chọn Đổi/Hoàn miễn phí):** Khách bấm **Yêu cầu Đổi/Hoàn miễn phí** → chuyển sang `SCR-13` (`UC-03`) với cờ `is_involuntary = TRUE` (miễn 100% phí đổi trong `±7 ngày` hoặc hoàn 100% kể cả phí dịch vụ hệ thống). |
| **Luồng ngoại lệ (Exception Flows)** | • **EF-1 (Đơn không còn ở trạng thái `SCHEDULE_CHANGED`):** Trả `409` thông báo đơn đã được xác nhận trước đó. |
| **Hậu điều kiện** | Trạng thái đơn chuyển về `TICKETED` (đã xác nhận lịch mới) hoặc mở yêu cầu `CHANGE_REQUESTED` / `REFUND_REQUESTED` miễn phí, ghi đầy đủ `audit_logs`. |

---

## 3. Đặc tả Chi tiết Các Ca sử dụng — Cổng Quản trị & CSKH (`UC-09`..`UC-14`)

### UC-09: Quản lý Danh mục Hàng không, Lịch bay & Kho ghế

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| **Mã / Tên Use Case** | `UC-09` — Quản lý Danh mục Hàng không, Lịch bay & Kho ghế |
| **Tác nhân (Actors)** | Chính: `OPS_ADMIN`, `SUPER_ADMIN` |
| **Mô tả ngắn** | Cấu hình danh mục hãng bay, sân bay, tàu bay & layout ghế; tạo lịch bay định kỳ, phân bổ kho ghế theo từng Fare Class và cập nhật trạng thái vận hành chuyến bay (`FR-26`, `FR-27`). |
| **Tiền điều kiện** | Người dùng đã đăng nhập Admin Portal với quyền `OPS_ADMIN` hoặc `SUPER_ADMIN`. |
| **Luồng chính (Main Flow)** | 1. Tại `ADM-06`, quản trị viên xem/thêm/sửa Hãng bay (`code_iata` 2 ký tự), Sân bay (`code_iata` 3 ký tự + IANA `timezone`), Tàu bay (`seat_capacity`, `seat_map_config` JSON).<br>2. Tại `ADM-07`, quản trị viên tạo chuyến bay hoặc lịch bay lặp theo ngày trong tuần (`POST /admin/flights`): chọn hãng, sân bay đi/đến, tàu bay, giờ đi/đến (tự quy đổi UTC), cấu hình giá và số ghế cho từng `flight_fare_classes`.<br>3. Hệ thống tự động sinh bản ghi `seat_inventories` tương ứng từ `aircraft.seat_map_config`.<br>4. Khi có thay đổi vận hành, quản trị viên cập nhật trạng thái chuyến bay (`PATCH /admin/flights/{id}/status` sang `ON_TIME`, `DELAYED`, `CANCELLED`). |
| **Luồng thay thế (Alternative Flows)** | • **AF-1 (Chuyển sang IROPS Notify):** Khi đổi trạng thái sang `DELAYED (≥ 4h)` hoặc `CANCELLED`, hệ thống hiện gợi ý chuyển thẳng sang `ADM-05` (`UC-13`).<br>• **AF-2 (Chặn/Mở ghế vận hành):** Cho phép đổi trạng thái ghế trên `seat_inventories` giữa `AVAILABLE` ↔ `BLOCKED`. |
| **Luồng ngoại lệ (Exception Flows)** | • **EF-1 (Xóa danh mục đang active):** Chặn xóa Hãng bay/Sân bay đang có chuyến bay hoạt động (`FR-26`), chỉ cho vô hiệu hóa (`is_active = FALSE`).<br>• **EF-2 (Sai sức chứa / Giờ bay):** Tổng số ghế các `Fare Class > aircraft.seat_capacity`, giảm ghế thấp hơn số ghế `BOOKED`, hoặc `arrival_time ≤ departure_time + 30p` → từ chối `422`. |
| **Hậu điều kiện** | Danh mục, lịch bay, bảng giá hạng vé và kho ghế được cập nhật đồng bộ kèm `audit_logs`. |

---

### UC-10: Quản lý Quy tắc Giá / Markup, Mã giảm giá (Voucher) & CMS Nội dung

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| **Mã / Tên Use Case** | `UC-10` — Quản lý Quy tắc Giá / Markup, Mã giảm giá (Voucher) & CMS Nội dung |
| **Tác nhân (Actors)** | Chính: `OPS_ADMIN`, `SUPER_ADMIN` |
| **Mô tả ngắn** | Thiết lập công thức cộng phí dịch vụ (Markup), quản lý chiến dịch Voucher và cập nhật nội dung quảng bá/FAQ/SEO trên trang chủ (`FR-28`, `FR-29`, `FR-30`). |
| **Tiền điều kiện** | Người dùng có quyền `OPS_ADMIN` hoặc `SUPER_ADMIN`. |
| **Luồng chính (Main Flow)** | 1. **Markup (`ADM-08`):** Chọn phạm vi (Tuyến bay / Hãng bay / Toàn hệ thống), loại phí (`FIXED` hoặc `PERCENT`), giá trị và khoảng thời gian hiệu lực (Lễ/Tết). Hệ thống áp dụng thứ tự ưu tiên: **Tuyến bay cụ thể > Hãng bay > Mặc định**.<br>2. **Voucher (`ADM-09`):** Tạo mã `promotions` với `code` duy nhất, loại giảm (`FIXED`/`PERCENT`), `min_order_value`, `max_discount`, `usage_limit`, `start_date`/`end_date` và theo dõi báo cáo lượt dùng & doanh thu.<br>3. **CMS (`FR-30`):** Cập nhật Banner trang chủ, Điểm đến phổ biến, Bài viết khuyến mãi, FAQ và thẻ SEO Metadata (Title, Description, OpenGraph). |
| **Luồng thay thế (Alternative Flows)** | • **AF-1 (Tạm dừng khẩn cấp Voucher):** Chuyển `is_active = FALSE` để ngưng áp dụng mã ngay lập tức mà vẫn giữ lịch sử đơn cũ. |
| **Luồng ngoại lệ (Exception Flows)** | • **EF-1 (Sai biên độ giá trị):** Giá trị Markup `< 0` hoặc `PERCENT > 50%`; `end_date ≤ start_date`; trùng mã `code` Voucher → từ chối `422`/`409`. |
| **Hậu điều kiện** | Quy tắc giá, Voucher và nội dung CMS có hiệu lực theo lịch cấu hình và được ghi `audit_logs`. |

---

### UC-11: Tra cứu Đơn hàng & Xử lý Hàng đợi Đơn lỗi (`TICKETING_FAILED` / `LATE_PAYMENT`)

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| **Mã / Tên Use Case** | `UC-11` — Tra cứu Đơn hàng & Xử lý Hàng đợi Đơn lỗi (`TICKETING_FAILED` / `LATE_PAYMENT`) |
| **Tác nhân (Actors)** | Chính: `CS_STAFF` (cùng `OPS_ADMIN`, `SUPER_ADMIN`) · Phụ: GDS, Payment Gateway, Email/SMS |
| **Mô tả ngắn** | Nhân viên CSKH tra cứu toàn diện đơn hàng kèm Audit Timeline và xử lý khẩn cấp các đơn lỗi xuất vé hoặc thanh toán muộn trong SLA 30 phút (`FR-31`, `FR-32`, `BR-13`). |
| **Tiền điều kiện** | Có đơn ở trạng thái `TICKETING_FAILED` hoặc `LATE_PAYMENT`; nhân viên đăng nhập `ADM-02` / `ADM-03`. |
| **Luồng chính (Main Flow)** | 1. Nhân viên mở `ADM-02` để tìm kiếm đa tiêu chí (PNR, số vé, SĐT, email, họ tên, trạng thái, ngày) hoặc mở tab **Đơn lỗi (`ADM-03`)** (`GET /admin/bookings/exceptions`).<br>2. Xem chi tiết đơn (`GET /admin/bookings/{id}`) gồm payload `payments.raw_callback` và toàn bộ **Audit Timeline**.<br>3. Thực hiện 1 trong 3 thao tác xử lý (bắt buộc nhập ghi chú `note ≥ 10 ký tự`):<br>&nbsp;&nbsp;• **Retry Issue:** Gọi lại API xuất vé sang GDS.<br>&nbsp;&nbsp;• **Nhập PNR / Số vé thủ công (`POST /admin/bookings/{id}/manual-ticket`):** Nhập PNR 6 ký tự và danh sách số vé 13 chữ số sau khi xuất trực tiếp trên cổng hãng → chuyển `TICKETED`, tự động sinh & gửi PDF E-Ticket.<br>&nbsp;&nbsp;• **Duyệt Hoàn tiền 100% (`POST /admin/bookings/{id}/force-refund`):** Gọi API Refund Cổng thanh toán hoàn 100%, chuyển `REFUNDED` và gửi email xác nhận cho khách. |
| **Luồng thay thế (Alternative Flows)** | • **AF-1 (Khách `LATE_PAYMENT` muốn đặt lại chuyến mới):** CSKH xác nhận tồn kho/giá mới với khách, xuất vé thủ công và nhập số vé qua `manual-ticket`. |
| **Luồng ngoại lệ (Exception Flows)** | • **EF-1 (Thiếu lý do hoặc sai định dạng số vé):** `note < 10` ký tự hoặc số vé không đúng 13 chữ số / bị trùng → chặn `400`.<br>• **EF-2 (Cổng thanh toán lỗi hoàn tiền):** Giữ nguyên đơn ở hàng đợi, ghi log lỗi để kế toán xử lý đối soát thủ công. |
| **Hậu điều kiện** | Đơn lỗi được giải quyết dứt điểm (`TICKETED` hoặc `REFUNDED`), khách nhận thông báo và toàn bộ hành động lưu bất biến trong `audit_logs`. |

---

### UC-12: Thẩm định & Phê duyệt Yêu cầu Hoàn vé / Đổi vé

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| **Mã / Tên Use Case** | `UC-12` — Thẩm định & Phê duyệt Yêu cầu Hoàn vé / Đổi vé |
| **Tác nhân (Actors)** | Chính: `CS_STAFF` (cùng `OPS_ADMIN`, `SUPER_ADMIN`) · Phụ: Payment Gateway, Email/SMS |
| **Mô tả ngắn** | Nhân viên CSKH tiếp nhận hàng đợi yêu cầu hoàn/đổi từ khách hàng, đối chiếu chi phí, phê duyệt kích hoạt hoàn tiền qua Cổng thanh toán hoặc từ chối có lý do (`FR-33`). |
| **Tiền điều kiện** | Tồn tại bản ghi `refund_exchange_requests` ở trạng thái `PENDING`. |
| **Luồng chính (Main Flow)** | 1. Nhân viên mở `ADM-04` (`GET /admin/refund-exchange-requests`) sắp xếp theo thời gian tạo (FIFO).<br>2. Mở chi tiết yêu cầu xem song song: Tổng tiền khách đã trả, Phí phạt hãng theo Fare Rules, Phí dịch vụ không hoàn (`BR-12`), Cờ `is_involuntary` (IROPS) và **Số tiền đề xuất hoàn**.<br>3. Nhập `staff_note` (`≥ 10 ký tự`), bấm **Phê duyệt & Kích hoạt Hoàn tiền**, hoàn tất **Modal xác nhận 2 bước** (nhập lại số tiền hoàn chống sai sót).<br>4. Hệ thống gọi `POST /admin/refund-exchange-requests/{id}/decision` (`APPROVE`), ghi `approved_by`, gọi tự động API Refund sang Cổng thanh toán, cập nhật yêu cầu `APPROVED_REFUNDING → COMPLETED`, đơn `REFUNDED`, vé `REFUNDED` và gửi email thông báo khách. |
| **Luồng thay thế (Alternative Flows)** | • **AF-1 (Điều chỉnh ngoại lệ IROPS):** Nhân viên điều chỉnh phí phạt về 0 và hoàn 100% kèm ghi chú phê duyệt ngoại lệ.<br>• **AF-2 (Từ chối yêu cầu):** Chọn lý do từ chối + `staff_note ≥ 10 ký tự` → cập nhật `REJECTED`, trả booking về `TICKETED` và gửi email giải thích rõ cho khách. |
| **Luồng ngoại lệ (Exception Flows)** | • **EF-1 (Số tiền xác nhận 2 bước không khớp hoặc vượt quá số tiền đã thanh toán):** Chặn phê duyệt.<br>• **EF-2 (Yêu cầu đã được nhân viên khác xử lý trước):** Trả `409 Conflict` tránh giải ngân hoàn tiền 2 lần. |
| **Hậu điều kiện** | Giao dịch hoàn tiền/đổi vé hoàn tất, ghi nhận `approved_by` và `audit_logs`. |

---

### UC-13: Phát Thông báo Thay đổi Lịch bay Hàng loạt (Mass IROPS Notification)

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| **Mã / Tên Use Case** | `UC-13` — Phát Thông báo Thay đổi Lịch bay Hàng loạt (Mass IROPS Notification) |
| **Tác nhân (Actors)** | Chính: `CS_STAFF`, `OPS_ADMIN`, `SUPER_ADMIN` · Phụ: Email / SMS / ZNS Gateway |
| **Mô tả ngắn** | Gửi thông báo đa kênh hàng loạt cho toàn bộ hành khách bị ảnh hưởng trên một chuyến bay bị delay lớn hoặc hủy chuyến, đồng thời bật chế độ tự phục vụ IROPS (`FR-34`). |
| **Tiền điều kiện** | Chuyến bay đã cập nhật trạng thái `DELAYED` hoặc `CANCELLED` và có ít nhất 1 đơn `TICKETED`. |
| **Luồng chính (Main Flow)** | 1. Nhân viên mở `ADM-05`, chọn chuyến bay bị sự cố, xem trước danh sách booking bị ảnh hưởng.<br>2. Chọn mẫu thông báo (Template), nhập giờ bay mới và nguyên nhân sự cố.<br>3. Bấm **Gửi thông báo hàng loạt** (`POST /admin/flights/{flightId}/irops-notify`).<br>4. Hệ thống chuyển toàn bộ booking liên quan sang `SCHEDULE_CHANGED`, đẩy tác vụ bất đồng bộ gửi Email + SMS/ZNS kèm link tự xác nhận (`UC-08`) và hiển thị bảng thống kê gửi thành công/thất bại. |
| **Luồng thay thế (Alternative Flows)** | • **AF-1 (Gửi lại cho các địa chỉ thất bại):** Nhân viên lọc danh sách lỗi gửi để kích hoạt retry riêng. |
| **Luồng ngoại lệ (Exception Flows)** | • **EF-1 (Nhà cung cấp SMS/Email gián đoạn):** Ghi nhận trạng thái gửi thất bại từng booking và tự động thử lại với Exponential Backoff. |
| **Hậu điều kiện** | Các booking bị ảnh hưởng chuyển `SCHEDULE_CHANGED`, hành khách nhận được thông báo và toàn bộ chiến dịch gửi được ghi `audit_logs`. |

---

### UC-14: Theo dõi Dashboard, Đối soát Tài chính 3 chiều & Xuất Báo cáo

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| **Mã / Tên Use Case** | `UC-14` — Theo dõi Dashboard, Đối soát Tài chính 3 chiều & Xuất Báo cáo |
| **Tác nhân (Actors)** | Chính: `SUPER_ADMIN` (Kế toán / Kiểm soát), `CS_STAFF`, `OPS_ADMIN` (xem Dashboard) |
| **Mô tả ngắn** | Theo dõi chỉ số kinh doanh tổng quan theo thời gian thực, thực hiện đối soát tự động 3 chiều giữa Web – Cổng thanh toán – Hãng bay và xuất báo cáo Excel/CSV (`FR-35`, `FR-36`, `FR-37`). |
| **Tiền điều kiện** | Người dùng đăng nhập Admin Portal với phân quyền phù hợp. |
| **Luồng chính (Main Flow)** | 1. Truy cập `ADM-01`: hệ thống gọi `GET /admin/dashboard/summary` (refresh tối đa 5 phút) hiển thị GMV, Net Revenue, Conversion Rate, số vé đã xuất, Top tuyến bay bán chạy và badge số đơn lỗi.<br>2. Truy cập `ADM-11` (Đối soát 3 chiều): chọn khoảng thời gian và định dạng (`.xlsx` hoặc `.csv`), bấm **Xuất báo cáo đối soát** (`GET /admin/reports/reconciliation/export`).<br>3. Hệ thống tự động khớp nối: `bookings` (FBS-WEB) ↔ `payments` (Sao kê Cổng thanh toán) ↔ Công nợ Hãng bay (`BSPLink`/`GDS`), tự động gắn tag **`DISCREPANCY`** cho các dòng lệch tiền/lệch giao dịch.<br>4. Nếu tập dữ liệu `≤ 10.000` dòng → tải file trực tiếp về máy. |
| **Luồng thay thế (Alternative Flows)** | • **AF-1 (Xuất dữ liệu lớn `> 10.000` dòng — `FR-37`):** Hệ thống trả `202 Accepted`, thực thi qua Asynchronous Job và gửi email chứa link tải bảo mật khi hoàn tất. |
| **Luồng ngoại lệ (Exception Flows)** | • **EF-1 (Không đủ quyền tải đối soát):** Trả `403 Forbidden`.<br>• **EF-2 (Khoảng thời gian truy vấn quá rộng):** Yêu cầu thu hẹp phạm vi ngày theo chính sách hệ thống. |
| **Hậu điều kiện** | Báo cáo tài chính/đối soát 3 chiều có đánh dấu rõ dòng `DISCREPANCY` được bàn giao cho bộ phận Kế toán. |
