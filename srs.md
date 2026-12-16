> **Ghi chú:** Bản Markdown này được trích xuất nguyên văn từ [`srs-fbs-web.docx`](./srs-fbs-web.docx) (v1.0) để thuận tiện đọc trực tiếp, tìm kiếm và theo dõi thay đổi (`git diff`) trên GitHub.

# TÀI LIỆU ĐẶC TẢ NGHIỆP VỤ & YÊU CẦU PHẦN MỀM (SRS)

Dự án: Website Đặt vé Máy bay – Flight Booking System (FBS)

Phiên bản: 1.0 | Ngày lập: 26/11/2026 | Tiêu chuẩn tham chiếu: IEEE 830 / ISO/IEC/IEEE 29148

---

## Bảng kiểm soát tài liệu & Thuật ngữ

### Bảng 1: Thông tin tài liệu

| Chỉ tiêu | Giá trị chi tiết |
| :--- | :--- |
| Tên dự án | Website Đặt vé Máy bay – Flight Booking System |
| Mã dự án | FBS-WEB |
| Phiên bản | 1.0 |
| Ngày tạo | 26/11/2026 |
| Trạng thái | Bản thảo hoàn chỉnh (Ready for Review) |
| Tác giả | Ban Quản lý Dự án & Đội ngũ Kiến trúc Hệ thống |

### Bảng 2: Thuật ngữ & Từ viết tắt (Glossary)

| Thuật ngữ / Viết tắt | Từ gốc đầy đủ | Mô tả chi tiết & Quy chuẩn nghiệp vụ |
| :--- | :--- | :--- |
| PNR | Passenger Name Record | Mã số đặt chỗ gồm 6 ký tự chữ và số in hoa (alphanumeric code) duy nhất chứa toàn bộ thông tin hành trình và hành khách. |
| E-Ticket | Electronic Ticket | Vé máy bay điện tử chứng nhận hợp đồng vận chuyển hàng không, định danh duy nhất bằng Số vé 13 chữ số. |
| IATA | International Air Transport Association | Hiệp hội Vận tải Hàng không Quốc tế. Quy định mã chuẩn 2 ký tự cho Hãng bay và 3 ký tự cho Sân bay. |
| GDS / NDC | Global Distribution System / New Distribution Capability | Hệ thống phân phối toàn cầu (Amadeus, Sabre) / Chuẩn kết nối dữ liệu mới của IATA truyền tải giá vé & ancillaries. |
| Cabin Class | Cabin Class | Hạng khoang trên tàu bay: Phổ thông (Economy), Phổ thông đặc biệt (Premium Economy), Thương gia (Business), Hạng nhất (First). |
| Fare Class / Family | Fare Class / Fare Family | Hạng đặt chỗ chi tiết (ký tự A-Z) / Gói nhóm giá vé cùng quyền lợi (vd: Eco Lite, Eco Standard, Eco Flex). |
| Fare Rules | Fare Rules | Điều kiện vé bắt buộc do Hãng bay áp dụng (bao gồm phí hoàn/đổi, hạn mức hành lý, quyền bỏ chặng). |
| Ancillary Services | Ancillary Services | Các dịch vụ bổ trợ thương mại thu phí bổ sung: chọn ghế, hành lý ký gửi, suất ăn, bảo hiểm chuyến bay, phòng chờ VIP. |
| TTL | Time To Live | Thời gian giữ chỗ tối đa cho một đơn hàng ở trạng thái PENDING_PAYMENT trước khi bị hệ thống tự động giải phóng ghế. |
| Re-pricing | Re-pricing Check | Bước xác thực lại giá vé và tình trạng tồn kho thời gian thực với GDS/Hãng bay ngay trước khi tạo thanh toán. |
| Void | Void Ticket | Hủy vé xuất trong ngày (trước 23:59:59 địa phương hoặc cắt sổ ngày) mà không tính phí phạt hủy theo quy định GDS. |
| Refund | Ticket Refund | Hoàn tiền vé về phương thức thanh toán của khách hàng sau khi trừ các khoản phí thu theo Fare Rules. |
| Reissue / Exchange | Ticket Reissue / Exchange | Quy trình hủy vé cũ, tính chênh lệch giá và chi phí phạt để xuất lại một số vé E-Ticket mới cho hành trình thay đổi. |
| IROPS | Irregular Operations | Thay đổi lịch bay đột xuất do bất khả kháng (thời tiết, kỹ thuật, y tế) dẫn tới delay lớn, cancel hoặc reroute. |
| Idempotency | Idempotency | Cơ chế kỹ thuật đảm bảo một thao tác (gọi API thanh toán/xuất vé) được thực thi nhiều lần nhưng chỉ tạo ra một kết quả duy nhất. |
| PCI-DSS / 3DS2 | Payment Card Industry Data Security Standard / 3D Secure 2.0 | Bộ tiêu chuẩn bảo mật dữ liệu thẻ quốc tế / Xác thực thanh toán 2 yếu tố nhằm giảm rủi ro gian lận thẻ. |

---

## PHẦN I: TỔNG QUAN HỆ THỐNG (OVERALL DESCRIPTION)

### 1.1. Mục đích và Phạm vi dự án

Mục tiêu cốt lõi của dự án FBS-WEB là xây dựng một nền tảng thương mại điện tử hàng không hiện đại, tin cậy và có tốc độ xử lý cao. Hệ thống cho phép khách hàng chủ động tìm kiếm, so sánh giá vé trực quan, lựa chọn dịch vụ bổ trợ, thực hiện thanh toán an toàn và nhận vé điện tử tức thì.

#### Phạm vi dự án (In-Scope)

- Cổng khách hàng (Web Responsive): Tối ưu hóa trải nghiệm trên Desktop, Tablet và Mobile Web. Hỗ trợ đầy đủ hành trình Một chiều, Khứ hồi, Nhiều chặng (Multi-city).
- Cổng quản trị vận hành & CSKH (Admin Portal): Quản lý tồn kho chuyến bay, cấu hình quy tắc giá/markup, xử lý hàng đợi giao dịch ngoại lệ, quản lý yêu cầu Hoàn/Đổi vé, báo cáo đối soát tài chính.
- Tích hợp nguồn dữ liệu hàng không: Kết nối API trực tiếp với Hãng bay (Direct Connect) và các đại lý GDS.
- Tích hợp thanh toán & Xuất vé tự động: Đa dạng hóa thanh toán (QR Code, Thẻ nội địa, Thẻ quốc tế, Ví điện tử) đi kèm cơ chế Idempotency chống thu tiền đúp và tự động issue vé 24/7.
- Quản lý đặt chỗ (Manage My Booking): Tra cứu PNR, mua bổ sung dịch vụ, đổi lịch bay, gửi yêu cầu hoàn vé trực tuyến.

#### Phạm vi ngoài dự án giai đoạn MVP (Out-of-Scope)

- Ứng dụng di động Native (iOS/Android App).
- Bán kèm dịch vụ khách sạn, xe đưa đón, tour du lịch trọn gói (Dynamic Packaging).
- Hệ thống Check-in trực tuyến (Online Check-in) thay thế cho cổng của hãng bay.

### 1.2. Phân loại Người dùng và Ma trận Phân quyền (User Classes & RBAC)

Hệ thống phân chia thành 5 nhóm người dùng chính:

- Khách vãng lai (Guest): Khách hàng chưa đăng nhập, tìm kiếm chuyến bay, tạo đơn hàng và thanh toán.
- Khách hàng thành viên (Member): Khách hàng có tài khoản, lưu trữ thông tin cá nhân, danh sách người đi cùng, xem lịch sử và tích điểm.
- Nhân viên CSKH & Xuất vé (CS/Ticketing Staff): Tra cứu đơn hàng, hỗ trợ xử lý vé lỗi, duyệt lệnh hoàn/đổi vé, gửi lại thông tin E-Ticket.
- Quản trị viên Vận hành & Giá vé (Operations/Pricing Admin): Cấu hình tuyến bay, quản lý Markup, tạo mã giảm giá, thiết lập chính sách bán.
- Quản trị viên Hệ thống (Super Admin): Khởi tạo tài khoản, phân quyền vai trò (RBAC), xem logs hệ thống, cấu hình tham số hạ tầng.

### Bảng 3: Ma trận Phân quyền (RBAC Matrix)

| Nhóm chức năng / Quyền | Guest | Member | CS/Ticketing Staff | Operations/Pricing Admin | Super Admin |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Tìm kiếm & Chọn chuyến bay | R | R | R | R | R |
| Tạo đặt chỗ (Booking) & Thanh toán | C, R | C, R | C, R | C, R | C, R |
| Tra cứu PNR cá nhân / Đã lưu | R (Theo PNR+Tên) | R (Tài khoản) | R (Toàn hệ thống) | R (Toàn hệ thống) | R (Toàn hệ thống) |
| Lưu & Quản lý Saved Passengers | X | C, R, U, D | X | X | X |
| Xử lý đơn lỗi (Ticketing Failed/Late) | X | X | R, U | R, U | R, U, D |
| Xử lý Yêu cầu Hoàn/Đổi vé | C (Chỉ gửi) | C (Chỉ gửi) | R, U, App (Duyệt) | R, U, App (Duyệt) | R, U, D |
| Quản lý Giá vé, Phụ thu & Promo Code | X | X | R | C, R, U, D | C, R, U, D |
| Đối soát Tài chính & Báo cáo Doanh thu | X | X | R | R | C, R, U, D |
| Cấu hình Hệ thống & Phân quyền User | X | X | X | X | C, R, U, D |

Ghi chú: C = Create, R = Read, U = Update, D = Delete, App = Approve, X = No Access.

### 1.3. Môi trường vận hành, Giả định và Ràng buộc

#### Môi trường vận hành

- Trình duyệt phía người dùng: Chrome (từ v100+), Safari (từ v15+), Edge (từ v100+), Firefox (từ v100+) tương thích hoàn hảo trên Desktop, Tablet và Mobile Responsive.
- Chuẩn Múi giờ (Timezone Standard): Tất cả ngày giờ khởi hành/hạ cánh hiển thị trên giao diện theo Giờ địa phương (Local Time) của sân bay đi và sân bay đến, có kèm mã múi giờ (ví dụ: GMT+7). Phía cơ sở dữ liệu lưu trữ toàn bộ lịch sử dạng UTC Epoch Timestamp.
- Đơn vị tiền tệ (Currency): Tiền tệ giao dịch chính là VND (Việt Nam Đồng), làm tròn đến hàng đơn vị theo luật định. Hệ thống sẵn sàng cấu trúc đa tiền tệ (USD, EUR) thông qua bảng tỷ giá cập nhật theo ngày.

#### Giả định và Ràng buộc

- Ràng buộc PCI-DSS: Hệ thống tuyệt đối không lưu trữ thông tin thẻ thanh toán nhạy cảm (như Số thẻ đầy đủ, Mã CVV/CVC, Ngày hết hạn). Việc thu thập và xử lý thẻ 100% thông qua SDK/Iframe mã hóa của Cổng thanh toán đạt chuẩn PCI-DSS Level 1.
- Tích hợp API Bên thứ ba: Tính khả dụng của việc đặt vé phụ thuộc vào uptime API của các Hãng hàng không/GDS. Hệ thống phải xây dựng cơ chế Circuit Breaker để chịu lỗi cách ly.

---

## PHẦN II: CHI TIẾT NGHIỆP VỤ CỐT LÕI (DETAILED BUSINESS DOMAIN & RULES)

### 2.1. Vòng đời Nghiệp vụ Đặt vé Tổng thể (End-to-End Booking Lifecycle)

```text
[1. Tìm kiếm & Lọc] ➔ [2. Chọn Chuyến & Fare Family] ➔ [3. Re-pricing & Khóa chỗ]
│
[6. Xuất vé E-Ticket] ◄─ [5. Thanh toán trực tuyến] ◄─ [4. Nhập thông tin & Ancillary]
│
[7. Manage My Booking (Hoàn/Đổi/Mua thêm)]
```

- Giai đoạn 1: Tìm kiếm & Lọc (Search & Discovery): Khách hàng tìm chuyến theo hành trình Một chiều, Khứ hồi, Nhiều chặng (Multi-city 1–5 chặng). Hệ thống tự động ghép nối chặng dừng (1–2 điểm dừng) và kiểm tra Thời gian nối chuyến tối thiểu (MCT - Minimum Connecting Time).
- Giai đoạn 2: Chọn chuyến & Hạng vé (Selection & Fare Family): Hệ thống hiển thị bảng so sánh quyền lợi các gói giá (Fare Family: Eco Lite, Eco Standard, Eco Flex, Business Premium). Khách hàng nắm rõ điều kiện hành lý, phí hoàn/đổi trước khi quyết định.
- Giai đoạn 3: Xác thực giá & Khóa chỗ tạm thời (Re-pricing & Seat Lock): Khi khách hàng chọn xong gói giá, hệ thống kích hoạt API Re-pricing gọi trực tiếp sang Hãng bay/GDS để kiểm tra lại giá thực tế và số lượng ghế trống khả dụng.
- Giai đoạn 4: Nhập thông tin Hành khách & Dịch vụ bổ trợ (Passenger & Ancillary): Validate dữ liệu tên, độ tuổi, giấy tờ tùy thân. Khách hàng lựa chọn sơ đồ ghế ngồi trực quan (Seat Map), chọn mua hành lý ký gửi, suất ăn, bảo hiểm chuyến bay.
- Giai đoạn 5: Thanh toán (Payment): Khởi tạo đơn hàng ở trạng thái PENDING_PAYMENT đi kèm đồng hồ đếm ngược TTL (15 phút). Mã tham chiếu giao dịch độc nhất (Transaction Reference) được gửi sang cổng thanh toán.
- Giai đoạn 6: Xuất vé điện tử (Ticketing): Cổng thanh toán phản hồi thành công via Webhook (có xác thực HMAC signature). Hệ thống gửi lệnh issue vé, nhận về Mã PNR (6 ký tự) và Số vé điện tử (13 chữ số) cho từng khách. Tự động sinh file PDF E-Ticket và gửi Email/SMS xác nhận.
- Giai đoạn 7: Hậu mãi (Post-Booking / Manage My Booking): Cho phép hành khách tự tra cứu đặt chỗ, mua thêm gói dịch vụ, thực hiện đổi ngày bay/chuyến bay hoặc gửi yêu cầu hoàn vé khi xảy ra sự cố IROPS.

### 2.2. Cấu trúc Chuyến bay, Hạng vé và Công thức Tính giá

Cấu trúc tổ chức dữ liệu hàng không gồm: Hãng bay (IATA 2 ký tự) → Sân bay (IATA 3 ký tự) → Tuyến bay → Tàu bay & Sơ đồ ghế → Chuyến bay cụ thể → Hạng giá vé (Fare Class).

#### Công thức Tính tổng giá trị Đơn hàng (Total Amount Formula)

Tổng thanh toán = Tổng (Giá vé cơ bản + Thuế + Phụ phí + Phí dịch vụ) theo từng hành khách + Tổng phí dịch vụ bổ trợ - Giảm giá + Phí thanh toán

Trong đó:

- N: Tổng số lượng hành khách (không tính INF nếu INF không chịu thuế cố định).
- BaseFare: Giá vé cơ bản áp dụng cho nhóm tuổi của hành khách.
- Tax: Thuế sân bay, thuế VAT, phí an ninh soi chiếu theo quy định nhà nước.
- Surcharge: Phụ phí nhiên liệu (YQ/YR), phí quản trị hệ thống hãng bay.
- Markup: Phí dịch vụ cộng thêm cấu hình bởi nhà cung cấp nền tảng FBS-WEB.
- Ancillaries: Tổng chi phí ghế ngồi, hành lý ký gửi, suất ăn, bảo hiểm.
- Discount: Giá trị giảm trừ từ Promo Code / Voucher.
- PaymentFee: Phí tiện ích cổng thanh toán (nếu áp dụng).

#### Quy định Giá vé theo Nhóm tuổi Hành khách

- Người lớn (ADT - Adult): Tối thiểu 12 tuổi tính đến ngày khởi hành. Tính 100% Base Fare.
- Trẻ em (CHD - Child): Từ đủ 2 tuổi đến dưới 12 tuổi tính đến ngày khởi hành. Tính 75% – 90% Base Fare của ADT (tùy Fare Rules hãng) + Thuế phí quy định.
- Em bé (INF - Infant): Dưới 2 tuổi (từ 14 ngày tuổi trở lên) tính đến ngày khởi hành. Không chiếm ghế riêng (ngồi lòng ADT). Phí cố định (vd: 100.000 VNĐ - 150.000 VNĐ/chặng) hoặc 10% Base Fare của ADT.

### 2.3. Quy tắc Hành khách, Độ tuổi và Giấy tờ

- Xác định tuổi: Tuổi của hành khách được tính chính xác tại ngày khởi hành của từng chặng bay.
- Trường hợp đặc biệt (Khứ hồi): Nếu hành khách đón sinh nhật 12 tuổi trong khoảng thời gian giữa chặng đi và chặng về, hệ thống bắt buộc tính chặng đi là CHD và chặng về là ADT (hoặc mua toàn bộ vé dạng ADT tùy thuộc vào quy định khắt khe của từng hãng bay cụ thể).
- Ràng buộc đi kèm: Trẻ em (CHD) và Em bé (INF) không bao giờ được phép đặt chỗ đơn độc. Một booking hợp lệ phải chứa ít nhất 1 người lớn (ADT).
- Quy chuẩn Định danh Tên: Tên hành khách bắt buộc nhập bằng chữ in hoa không dấu, không chứa ký tự đặc biệt hay số. Thứ tự nhập:
- Họ (Last Name / Surname): Khớp với Họ trên giấy tờ tùy thân.
- Tên đệm & Tên (First & Middle Name): Khớp với Tên đệm và Tên trên giấy tờ tùy thân.
- Quy định Chuyến bay Quốc tế:
- Bắt buộc nhập đầy đủ: Số hộ chiếu (Passport Number), Quốc tịch (Nationality), Ngày hết hạn hộ chiếu (Passport Expiry Date).
- Quy tắc 6 tháng: Hệ thống tự động từ chối đặt vé hoặc đưa ra cảnh báo chặn nếu Ngày hết hạn hộ chiếu còn dưới 6 tháng tính từ ngày kết thúc hành trình.

### 2.4. Cơ chế Khóa ghế, Xử lý Đồng thời (Concurrency) và Thời gian Giữ chỗ (TTL)

#### Xử lý Tranh chấp Ghế (Race Condition Avoidance)

Khi những ghế cuối cùng của hạng vé trên chuyến bay được mở bán, nguy cơ nhiều người dùng chọn cùng 1 ghế tại một thời điểm là rất cao. Hệ thống áp dụng chiến lược 2 lớp:

- Khóa phân tán (Distributed Lock với Redis/Redlock): Khóa tạm thời Seat_ID trong thời gian 30 giây khi người dùng thao tác chọn ghế trên sơ đồ Seat Map.
- Kiểm tra phiên bản (Optimistic Locking) tại DB: Khi gửi lệnh khởi tạo Booking, hệ thống thực hiện kiểm tra kiểm soát phiên bản version_id của bảng tồn kho ghế seat_inventories. Nếu xảy ra xung đột đồng thời, giao dịch muộn hơn sẽ nhận báo lỗi "Ghế vừa được đặt thành công bởi người dùng khác" và yêu cầu chọn lại.

#### Thời gian Giữ chỗ (TTL - Time To Live)

- Đơn hàng Thanh toán Ngay (Immediate Payment): Đơn hàng tạo thành công mang trạng thái PENDING_PAYMENT có TTL cố định là 15 phút. Đồng hồ đếm ngược được kích hoạt chính xác tại server.
- Đơn hàng Giữ chỗ Trả sau (Hold-to-Pay - nếu hãng hỗ trợ): Chỉ áp dụng khi ngày khởi hành cách thời điểm đặt vé tối thiểu 72 giờ. TTL giữ chỗ tối đa từ 12 giờ đến 24 giờ tùy theo Fare Class.

#### Tác vụ Xử lý Quá hạn Tự động (Auto-Expiration Job)

- Hệ thống vận hành tác vụ nền Worker (sử dụng Cron Job hoặc Delayed Task Queue) chạy định kỳ mỗi 60 giây.
- Bất kỳ booking nào ở trạng thái PENDING_PAYMENT có created_at + TTL < Current_Timestamp sẽ ngay lập tức chuyển trạng thái sang EXPIRED, gửi tín hiệu giải phóng ghế về kho.

#### Xử lý Ngoại lệ Thanh toán Trễ (Late Payment Handling)

- Nếu cổng thanh toán trả về phản hồi "Thành công" khi đơn hàng trên hệ thống vừa mới chuyển sang trạng thái EXPIRED (do độ trễ mạng hoặc khách thao tác đúng giây cuối):
- Hệ thống tuyệt đối không xuất vé mù quáng.
- Chuyển trạng thái đơn hàng thành LATE_PAYMENT.
- Kích hoạt ngay tín hiệu cảnh báo mức ưu tiên cao (Priority Alert) trên màn hình Admin CSKH, đồng thời khởi tạo quy trình tự động refund 100% tiền lại cho khách hoặc gọi API đặt lại chỗ mới nếu khách đồng ý.

### 2.5. Máy trạng thái Đơn đặt chỗ (Booking State Machine)

```text
[DRAFT] ──(Tạo Đơn)──► [PENDING_PAYMENT] ──(Thanh toán Lỗi/Hết hạn)──► [EXPIRED / CANCELLED]
│
(Thanh toán OK)
│
▼
[PAID_PENDING_TICKET] ──(API Issue Lỗi)──► [TICKETING_FAILED]
│                                     │
(Issue Vé OK)                            (CSKH Xử lý)
│                                     │
▼                                     ▼
[TICKETED] ────────────────────────► [REFUNDED / EXCHANGED]
```

### Bảng 4: Chi tiết Trạng thái Đơn hàng (Booking State Matrix)

| Trạng thái | Mô tả chi tiết | Điều kiện Chuyển trạng thái | Trạng thái kế tiếp |
| :--- | :--- | :--- | :--- |
| DRAFT | Khách đang nhập dữ liệu hành khách. | Khách hoàn tất form nhập và ấn "Tiến hành thanh toán". | PENDING_PAYMENT |
| PENDING_PAYMENT | Đã khóa chỗ, chờ thanh toán trong thời gian TTL. | Nhận Webhook thành công.<br>Hết thời gian TTL.<br>Khách chủ động hủy. | `PAID_PENDING_TICKET`<br>`EXPIRED`<br>`CANCELLED` |
| PAID_PENDING_TICKET | Tiền đã thu thành công, hệ thống đang tự động gọi API xuất vé. | API Hãng/GDS trả về PNR & Ticket Number.<br>API Hãng/GDS báo lỗi/timeout. | `TICKETED`<br>`TICKETING_FAILED` |
| TICKETED | Vé đã xuất thành công. Đã gửi E-Ticket cho khách. | Khách yêu cầu Đổi vé thành công.<br>Khách gửi yêu cầu Hoàn vé thành công. | `EXCHANGED`<br>`REFUND_REQUESTED` |
| TICKETING_FAILED | Đã thu tiền nhưng lỗi xuất vé tự động. | CSKH xuất vé thủ công thành công.<br>CSKH duyệt hoàn tiền do hết vé. | `TICKETED`<br>`REFUNDED` |
| EXPIRED | Đơn hàng quá hạn TTL thanh toán. | Tác vụ Auto-Expiration Worker quét thấy hết hạn. | Trạng thái cuối (Terminal state) |
| CANCELLED | Đơn hàng bị hủy chủ động trước thanh toán. | Khách nhấn "Hủy đơn" hoặc hủy Void trong ngày. | Trạng thái cuối (Terminal state) |
| EXCHANGED | Vé đã được đổi sang hành trình mới. | Đã hoàn tất thủ tục Reissue và thanh toán phí chênh lệch. | TICKETED (Vé mới) |
| REFUND_REQUESTED | Đang chờ CSKH/Kế toán duyệt lệnh hoàn tiền. | Admin ấn nút "Phê duyệt hoàn tiền".<br>Admin ấn "Từ chối hoàn tiền". | `REFUNDED`<br>`TICKETED` |
| REFUNDED | Tiền đã được hoàn trả về tài khoản khách hàng. | Cổng thanh toán xác nhận giao dịch Refund thành công. | Trạng thái cuối (Terminal state) |

### 2.6. Nghiệp vụ Hậu mãi: Đổi vé, Hoàn vé và Thay đổi lịch bay (IROPS)

#### Quy trình Đổi vé (Ticket Exchange / Reissue)

- Kiểm tra điều kiện: Hệ thống tra cứu Fare Rules của số vé hiện tại. Chỉ cho phép đổi nếu hạng vé hỗ trợ và thời điểm gửi yêu cầu trước giờ khởi hành tối thiểu 03 - 06 tiếng (tùy hãng).
- Tính toán chi phí đổi:
Tổng phí đổi vé = Phí đổi cố định (Change Fee) + Chênh lệch giá vé (Fare Difference)

Lưu ý: Nếu giá vé mới thấp hơn giá vé cũ, phần chênh lệch âm không được hoàn lại cho khách hàng.

- Thanh toán & Xuất vé: Sau khi khách hàng thanh toán thành công Tổng phí đổi vé, hệ thống thực hiện lệnh Reissue trên GDS, cập nhật số E-Ticket mới và hủy số vé cũ.

#### Quy trình Hoàn vé (Ticket Refund)

- Hoàn vé tự nguyện (Voluntary Refund):
- Áp dụng khi khách chủ động hủy chuyến. Số tiền thực nhận = Giá vé ban đầu - Phí hoàn theo Fare Rules - Phí dịch vụ hệ thống (Non-refundable).
- Số tiền hoàn sẽ được trả về đúng Phương thức thanh toán gốc mà khách đã dùng để mua vé trong thời gian từ 07 đến 15 ngày làm việc.
- Hoàn vé bất khả kháng (Involuntary Refund):
- Áp dụng khi Hãng bay hủy chuyến hoặc thay đổi giờ bay quá 04 tiếng (thuộc quy trình IROPS).
- Khách hàng được quyền chọn: Đổi sang chuyến bay khác miễn phí trong vòng +/- 07 ngày HOẶC nhận Hoàn 100% tiền vé (bao gồm cả phí dịch vụ hệ thống).

#### Thay đổi lịch bay từ Hãng (Schedule Change / IROPS)

Nguồn dữ liệu IROPS từ Hãng đẩy về qua Webhook/Email. Hệ thống tự động quét danh sách booking bị ảnh hưởng, chuyển trạng thái về SCHEDULE_CHANGED, đồng thời kích hoạt luồng thông báo đa kênh (Email + SMS + OTT Notification) đến khách hàng kèm 2 lựa chọn trực tuyến:

- [Nút 1]: Đồng ý với lịch bay mới (Hệ thống tự động re-confirm vé trên GDS).
- [Nút 2]: Yêu cầu hỗ trợ Đổi chuyến khác / Hoàn tiền 100%.

### 2.7. Bảng Tổng hợp Quy tắc Nghiệp vụ (Business Rules)

### Bảng 5: Danh mục Quy tắc Nghiệp vụ (Business Rules)

| Mã BR | Tên quy tắc | Nội dung quy tắc chi tiết | Phân hệ áp dụng |
| :--- | :--- | :--- | :--- |
| BR-01 | Tính tuổi Hành khách | Độ tuổi ADT (≥ 12), CHD (2-11), INF (< 2) tính chính xác theo ngày sinh so với ngày khởi hành của từng chặng. | Booking, Pricing |
| BR-02 | Giới hạn Trẻ em đi kèm | Tỷ lệ em bé không quá 1 INF / 1 ADT. Số lượng INF trên toàn chuyến bay không quá 10% tổng số ghế tàu bay. | Booking Engine |
| BR-03 | Số lượng Khách tối đa | Một giao dịch đặt vé trực tuyến cho phép tối đa 09 hành khách (không tính INF). Đơn > 9 khách chuyển luồng vé đoàn. | Search & Booking |
| BR-04 | Thời gian đóng bán | Hệ thống ngừng cho phép đặt vé trực tuyến trước giờ khởi hành 03 tiếng (Nội địa) và 06 tiếng (Quốc tế). | Search Engine |
| BR-05 | Nối chuyến tối thiểu (MCT) | Chặng nối chuyến tự chọn phải đảm bảo MCT ≥ 90 phút (Nội địa) và ≥ 120 phút (Chuyển tiếp Quốc tế). | Search & Routing |
| BR-06 | Chuẩn hóa Tên hành khách | Tên không chứa dấu tiếng Việt, không chứa số/ký tự đặc biệt. Định dạng chuẩn: LASTNAME FIRSTNAME MIDDLENAME. | Passenger Form |
| BR-07 | Ràng buộc Hộ chiếu | Bay quốc tế bắt buộc nhập Hộ chiếu. Hạn hộ chiếu phải ≥ 6 tháng tính từ ngày kết thúc chặng bay cuối cùng. | Checkout Validation |
| BR-08 | Thời gian giữ chỗ (TTL) | Mặc định TTL đơn giữ chỗ chờ thanh toán trực tuyến là 15 phút. Quá thời gian này đơn bị hủy tự động. | Payment Engine |
| BR-09 | Re-pricing bắt buộc | Trước khi cho phép sang màn hình thanh toán, bắt buộc gọi API Re-price xác thực lại tồn kho và giá vé thời gian thực. | Pricing System |
| BR-10 | Thanh toán Idempotency | Mọi request thanh toán phải gửi kèm Idempotency-Key duy nhất (UUIDv4) để ngăn chặn việc trừ tiền 2 lần. | Payment Gateway |
| BR-11 | Áp dụng Promo Code | Mỗi đơn đặt chỗ chỉ được áp dụng tối đa 01 mã giảm giá. Không áp dụng đồng thời với các chính sách chiết khấu đại lý. | Promotion Engine |
| BR-12 | Phí Dịch vụ không hoàn | Phí tiện ích hệ thống (System Service Fee / Markup) là khoản phí không hoàn lại trong trường hợp hoàn vé tự nguyện. | Refund Engine |
| BR-13 | Xử lý Thanh toán Muộn | Thanh toán thành công sau khi đơn bị EXPIRED sẽ chuyển trạng thái LATE_PAYMENT, không tự động xuất vé, duyệt refund hoặc issue thủ công. | CSKH Portal |
| BR-14 | Hiển thị Giờ địa phương | Giờ đi/đến hiển thị trên mọi ấn phẩm/vé theo giờ địa phương của sân bay đó. Dữ liệu lưu dưới dạng ISO-8601 UTC. | Display & Ticket UI |
| BR-15 | Thời hạn Xuất Hóa đơn | Khách hàng chỉ được phép gửi yêu cầu xuất hóa đơn VAT trong vòng 72 giờ kể từ khi xuất vé thành công. | E-Invoice System |

---

## PHẦN III: ĐẶC TẢ YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS)

### 3.1. Module 1: Quản lý Tài khoản & Xác thực (FR-01 đến FR-05)

### Bảng 6: Yêu cầu chức năng Module 1

| Mã FR | Tên chức năng | Chi tiết yêu cầu & Luồng xử lý | Ràng buộc & Ngoại lệ |
| :--- | :--- | :--- | :--- |
| FR-01 | Đăng ký tài khoản | Cho phép người dùng đăng ký tài khoản bằng Email hoặc Số điện thoại. Hệ thống gửi mã OTP (6 chữ số, hiệu lực 3 phút) hoặc link xác thực. Mật khẩu có độ dài ≥ 8 ký tự, chứa chữ hoa, chữ thường, số, ký tự đặc biệt. | Báo lỗi nếu Email/SĐT đã tồn tại trên hệ thống. Khóa gửi OTP quá 5 lần/giờ. |
| FR-02 | Đăng nhập, Đăng xuất & Social Auth | Hỗ trợ đăng nhập qua Email/Password, Đăng nhập nhanh bằng Google OAuth2 / Facebook Login và Đăng xuất an toàn (thu hồi refresh token & vô hiệu hóa access token hiện tại, hỗ trợ đăng xuất toàn bộ thiết bị). | Khóa tài khoản tạm thời 15 phút nếu nhập sai mật khẩu 5 lần liên tiếp. |
| FR-03 | Quên & Đặt lại Mật khẩu | Người dùng yêu cầu reset pass via Email. Hệ thống sinh Token khôi phục ngẫu nhiên (chỉ dùng 1 lần, hết hạn sau 15 phút). | Token vô hiệu ngay sau khi đặt lại mật khẩu thành công. |
| FR-04 | Danh sách Hành khách đã lưu | Cho phép khách hàng lưu trước thông tin người thân (Họ tên, Ngày sinh, Giấy tờ tùy thân, Số thẻ khách hàng thân thiết) vào mục Saved Passengers. | Tự động Validate định dạng tên không dấu và logic ngày sinh/độ tuổi. |
| FR-05 | Lịch sử Đặt vé & Tích điểm | Đã đăng nhập có thể xem danh sách vé: Sắp bay, Đang đi, Đã hủy. Hiển thị số điểm thưởng đã tích lũy và quy đổi. | Điểm thưởng chỉ được cộng sau khi chuyến bay hoàn tất cất cánh (Flight Departed). |

### 3.2. Module 2: Tìm kiếm, Lọc & So sánh Chuyến bay (FR-06 đến FR-10)

### Bảng 7: Yêu cầu chức năng Module 2

| Mã FR | Tên chức năng | Chi tiết yêu cầu & Luồng xử lý | Ràng buộc & Ngoại lệ |
| :--- | :--- | :--- | :--- |
| FR-06 | Tìm kiếm đa hình thức | Tìm kiếm vé Một chiều, Khứ hồi, Nhiều chặng (Multi-city tối đa 5 chặng). Cho phép chọn Sân bay đi/đến bằng Autocomplete (tìm theo tên Thành phố, tên Sân bay hoặc mã IATA 3 ký tự). Chọn số khách ADT/CHD/INF và Hạng ghế. | Chặn tìm kiếm nếu Sân bay đi trùng Sân bay đến. Ngày về không được nhỏ hơn Ngày đi. |
| FR-07 | Lịch giá rẻ (Fare Calendar) | Hiển thị ma trận giá vé thấp nhất của các ngày xung quanh (± 3 ngày) hoặc xem toàn bộ mức giá rẻ nhất trong tháng được chọn. | Dữ liệu giá rẻ trên lịch có thể dùng Cache (refresh mỗi 15 phút để đảm bảo hiệu năng). |
| FR-08 | Bộ lọc & Sắp xếp nâng cao | Lọc theo: Hãng bay, Số điểm dừng (Bay thẳng, 1 dừng, 2+ dừng), Khung giờ cất/hạ cánh, Khoảng giá, Thời gian bay.<br>Sắp xếp theo: Giá thấp nhất, Thời gian bay ngắn nhất, Cất cánh sớm/muộn nhất. | Khi áp dụng nhiều bộ lọc đồng thời, kết quả trả về phải là phép giao (AND logic). |
| FR-09 | Chi tiết Hành trình & Fare Rules | Hỗ trợ xem số hiệu chuyến bay, loại tàu bay, thời gian quá cảnh, nhà ga (Terminal). Cho phép mở modal xem chi tiết Fare Rules (quy định hoàn/đổi/hành lý) của từng hạng giá vé. | Dữ liệu Fare Rules phải được dịch sang tiếng Việt dễ đọc thay vì hiển thị mã text GDS thô. |
| FR-10 | Lưu & Chia sẻ kết quả | Cho phép tạo đường link ngắn (Short Link) chia sẻ hành trình đã tìm kiếm hoặc đăng ký nhận Cảnh báo giá vé (Price Alert) qua Email khi giá tăng/giảm. | Link chia sẻ có thời gian sống (TTL) 60 phút để đảm bảo giữ nguyên ngữ cảnh tìm kiếm. |

### 3.3. Module 3: Quy trình Đặt chỗ & Dịch vụ Bổ trợ (FR-11 đến FR-15)

### Bảng 8: Yêu cầu chức năng Module 3

| Mã FR | Tên chức năng | Chi tiết yêu cầu & Luồng xử lý | Ràng buộc & Ngoại lệ |
| :--- | :--- | :--- | :--- |
| FR-11 | Kiểm tra Re-pricing thời gian thực | Kích hoạt API re-price ngay khi nhấn "Chọn chuyến". Nếu giá vé thay đổi hoặc hết chỗ, hiển thị thông báo popup giải thích rõ ràng và gợi ý chuyến bay thay thế. | Nếu giá thay đổi, bắt buộc người dùng bấm "Đồng ý với giá mới" trước khi chuyển tiếp. |
| FR-12 | Nhập thông tin Hành khách | Form nhập thông tin đầy đủ cho từng hành khách. Hỗ trợ tính năng "Chọn nhanh" từ danh sách Saved Passengers của tài khoản đã đăng nhập. | Validate client-side & server-side regex tên không dấu, đúng số định danh CCCD/Passport. |
| FR-13 | Chọn ghế trực quan (Seat Map) | Hiển thị sơ đồ tàu bay tương tác 2D: ghế trống, ghế đã đặt, ghế tiêu chuẩn, ghế có không gian chân rộng, ghế thoát hiểm (Exit Row). Hiển thị rõ giá phí của từng vị trí ghế. | Ghế thoát hiểm chặn chọn với trẻ em (CHD), em bé (INF), người lớn tuổi (≥ 60 tuổi). |
| FR-14 | Mua Dịch vụ bổ trợ (Ancillaries) | Cho phép chọn mua Hành lý ký gửi (các gói 15kg, 20kg, 25kg, 30kg, 40kg), Suất ăn nóng đặc biệt, Bảo hiểm du lịch hàng không. Cập nhật tổng tiền tức thì trên Order Summary Sidebar. | Với mỗi chặng bay cho phép chọn hành lý riêng biệt cho từng hành khách. |
| FR-15 | Mã khuyến mãi (Voucher Engine) | Ô nhập mã Promo Code. Hệ thống kiểm tra điều kiện áp dụng: Hạn sử dụng, Số lượng còn lại, Đơn hàng tối thiểu, Tuyến bay áp dụng. Trừ tiền trực tiếp vào tổng bill. | Báo lỗi chi tiết nếu mã không hợp lệ (ví dụ: "Mã giảm giá đã hết lượt sử dụng"). |

### 3.4. Module 4: Thanh toán & Xuất vé Điện tử (FR-16 đến FR-20)

### Bảng 9: Yêu cầu chức năng Module 4

| Mã FR | Tên chức năng | Chi tiết yêu cầu & Luồng xử lý | Ràng buộc & Ngoại lệ |
| :--- | :--- | :--- | :--- |
| FR-16 | Khóa chỗ & Tạo Đơn hàng | Khởi tạo đơn hàng ở trạng thái PENDING_PAYMENT, gọi API Hãng/GDS tạo Mã PNR tạm giữ chỗ. Hiển thị màn hình checkout có Đồng hồ đếm ngược TTL 15 phút. | Khi hết 15 phút, vô hiệu hóa nút Thanh toán và chuyển hướng ra trang thông báo hết hạn. |
| FR-17 | Thanh toán Đa phương thức | Tích hợp các Cổng thanh toán (VNPay, MoMo, ZaloPay, ShopeePay, Napas ATM, Visa/Mastercard 3DS2). Gửi Idempotency-Key duy nhất cho mỗi giao dịch. | Nếu giao dịch thất bại từ phía Ngân hàng, giữ nguyên đơn PENDING_PAYMENT để khách thử lại. |
| FR-18 | Nhận Webhook & Issue Vé | Tiếp nhận IPN/Webhook từ cổng thanh toán. Xác thực chữ ký mã hóa (HMAC-SHA256). Đổi trạng thái sang PAID_PENDING_TICKET và gọi tự động API Issue vé. | Nếu Webhook trùng lặp (Duplicate IPN), hệ thống bỏ qua và trả về HTTP 200 OK. |
| FR-19 | Sinh & Gửi Vé Điện tử | Khi xuất vé thành công, chuyển đơn thành TICKETED. Tự động sinh file PDF E-Ticket (chuẩn IATA có QR Code tra cứu) và gửi qua Email + SMS/ZNS. | File PDF E-Ticket phải được lưu trữ an toàn trên AWS S3 / Private Storage với Presigned URL. |
| FR-20 | Đăng ký Xuất Hóa đơn VAT | Form cho phép khách nhập Thông tin công ty, Mã số thuế, Địa chỉ, Email nhận hóa đơn điện tử ngay lúc Checkout hoặc lưu trong Quản lý đơn hàng (trong 72h). | Tự động Validate mã số thuế thông qua API Tổng cục Thuế / Đối tác Hóa đơn điện tử. |

### 3.5. Module 5: Quản lý Đặt chỗ – Manage My Booking (FR-21 đến FR-25)

### Bảng 10: Yêu cầu chức năng Module 5

| Mã FR | Tên chức năng | Chi tiết yêu cầu & Luồng xử lý | Ràng buộc & Ngoại lệ |
| :--- | :--- | :--- | :--- |
| FR-21 | Tra cứu Đặt chỗ (Public Lookup) | Cho phép bất kỳ khách hàng nào tra cứu đơn hàng bằng cách nhập cặp thông tin: Mã PNR + Họ hành khách (Last Name) hoặc Mã PNR + Email. | Không yêu cầu đăng nhập tài khoản vẫn tra cứu được để thuận tiện cho khách vãng lai. |
| FR-22 | Tải & Gửi lại Vé điện tử | Khách hàng có thể bấm nút Tải xuống PDF E-Ticket hoặc nhấn "Gửi lại vé qua Email/SMS" về thông tin liên hệ ban đầu. | Giới hạn tần suất gửi lại Email/SMS (Tối đa 3 lần/giờ để tránh hiện tượng SPAM). |
| FR-23 | Mua thêm Ancillary sau khi xuất vé | Cho phép đặt chỗ đã TICKETED mua bổ sung: Ghế ngồi, Hành lý ký gửi, Suất ăn trước giờ bay tối thiểu 04 tiếng. Thanh toán phần tiền phát sinh. | Không cho phép hủy/giảm các dịch vụ bổ trợ đã mua và thanh toán trước đó. |
| FR-24 | Gửi yêu cầu Đổi lịch bay | Cho phép chọn chặng bay cần đổi, tìm kiếm chuyến bay mới, hệ thống tự động hiển thị tính toán Phí đổi + Chênh lệch giá. Thanh toán online để tự động reissue. | Nếu hệ thống không tự động reissue được, chuyển request về Hàng đợi CSKH xử lý trong 30 phút. |
| FR-25 | Gửi yêu cầu Hoàn vé trực tuyến | Khách hàng chọn số vé cần hoàn, xem chi tiết Bảng tính tiền hoàn dự kiến (đã trừ phí phạt). Khách bấm xác nhận gửi Yêu cầu Hoàn vé. | Vé thuộc loại "Không được hoàn" (Non-refundable) sẽ vô hiệu hóa nút gửi yêu cầu hoàn. |

### 3.6. Module 6: Quản trị Vận hành, Chuyến bay & Giá vé (FR-26 đến FR-30)

### Bảng 11: Yêu cầu chức năng Module 6

| Mã FR | Tên chức năng | Chi tiết yêu cầu & Luồng xử lý | Ràng buộc & Ngoại lệ |
| :--- | :--- | :--- | :--- |
| FR-26 | Quản lý Danh mục Hàng không | CRUD Danh mục Hãng bay, Sân bay, Tuyến bay, Loại tàu bay và Sơ đồ ma trận ghế ngồi (Seat Configuration Layout). | Không được xóa Sân bay/Hãng bay đang có Chuyến bay active trong hệ thống. |
| FR-27 | Quản lý Lịch bay & Kho ghế | Thiết lập lịch bay định kỳ (theo ngày trong tuần), quản lý chi tiết chuyến bay, mở/đóng bán chuyến bay, phân bổ số lượng ghế trống cho từng Fare Class. | Cập nhật trạng thái Chuyến bay: On-time, Delayed, Cancelled để phục vụ luồng IROPS. |
| FR-28 | Quản lý Quy tắc Giá & Markup | Cho phép thiết lập Phí dịch vụ Markup cố định (Fixed Amount) hoặc theo phần trăm (%) theo từng Hãng bay, Tuyến bay, Hạng vé, hoặc khoảng thời gian Lễ/Tết. | Hệ thống áp dụng quy tắc ưu tiên Markup: Tuyến bay cụ thể > Hãng bay > Mặc định toàn hệ thống. |
| FR-29 | Quản lý Mã giảm giá (Voucher) | Tạo campaign khuyến mãi: Tạo mã Promo, cấu hình loại giảm (số tiền/%), giá trị giảm tối đa, ngân sách tối đa, ngày hiệu lực, đối tượng áp dụng. | Báo cáo chi tiết số lượt đã sử dụng và doanh thu mang lại của từng Mã Voucher. |
| FR-30 | Quản trị CMS Nội dung | Quản lý hình ảnh Banner trang chủ, Danh sách Điểm đến phổ biến, Bài viết khuyến mãi, Trang câu hỏi thường gặp (FAQ), Trang chính sách vận chuyển. | Tối ưu hóa SEO Metadata (Title, Description, OpenGraph) cho các trang nội dung tĩnh. |

### 3.7. Module 7: Quản trị Đơn hàng & Chăm sóc Khách hàng (FR-31 đến FR-34)

### Bảng 12: Yêu cầu chức năng Module 7

| Mã FR | Tên chức năng | Chi tiết yêu cầu & Luồng xử lý | Ràng buộc & Ngoại lệ |
| :--- | :--- | :--- | :--- |
| FR-31 | Quản lý & Tìm kiếm Booking | Màn hình danh sách đơn hàng cho CSKH. Tìm kiếm đa năng theo: Mã PNR, Số E-Ticket, SĐT, Email khách, Họ tên, Trạng thái đơn, Khoảng ngày tạo. | Hiển thị chi tiết Timeline Lịch sử thay đổi trạng thái (Audit Trail Logs) của đơn hàng. |
| FR-32 | Xử lý Đơn lỗi (FAILED/LATE) | Hàng đợi đơn lỗi (TICKETING_FAILED, LATE_PAYMENT). Nhân viên CSKH bấm chọn xử lý: Gọi API Issue lại vé thủ công, Nhập PNR ngoài, hoặc Duyệt Refund 100%. | Bắt buộc nhân viên nhập Lý do xử lý (Note) trước khi lưu thay đổi trạng thái đơn lỗi. |
| FR-33 | Xử lý Hàng đợi Hoàn/Đổi vé | Màn hình tiếp nhận và duyệt các Yêu cầu Hoàn/Đổi vé từ khách hàng. Nhân viên thẩm định số tiền refund/phí đổi, bấm Phê duyệt để kích hoạt Gateway Refund. | Khi phê duyệt Refund, hệ thống tự động gọi API Cổng thanh toán để hoàn tiền về lại cho khách. |
| FR-34 | Gửi Thông báo Thay đổi Lịch bay | Công cụ phát thông báo hàng loạt (Mass Notification) cho toàn bộ hành khách trên một Chuyến bay bị thay đổi giờ bay hoặc hủy chuyến (IROPS). | Cho phép chọn mẫu thông báo (Template) và xem danh sách gửi thành công/thất bại. |

### 3.8. Module 8: Báo cáo, Thống kê & Đối soát (FR-35 đến FR-37)

### Bảng 13: Yêu cầu chức năng Module 8

| Mã FR | Tên chức năng | Chi tiết yêu cầu & Luồng xử lý | Ràng buộc & Ngoại lệ |
| :--- | :--- | :--- | :--- |
| FR-35 | Dashboard Tổng quan Business | Biểu đồ trực quan theo dõi: Doanh thu gộp (GMV), Doanh thu thuần (Net Revenue), Tỷ lệ chuyển đổi (Conversion Rate), Số vé đã xuất, Top Tuyến bay bán chạy. | Dữ liệu Dashboard cập nhật Realtime hoặc theo chu kỳ Refresh 5 phút. |
| FR-36 | Báo cáo Đối soát 3 chiều | Tự động khớp nối dữ liệu giữa: Đơn hàng trên FBS-WEB ↔ Sao kê Cổng thanh toán ↔ Báo cáo Công nợ Hãng bay (BSPLink/GDS). | Tự động gắn tag DISCREPANCY (Lệch tiền/Lệch giao dịch) cho các dòng không khớp để kế toán xử lý. |
| FR-37 | Xuất dữ liệu Báo cáo | Cho phép xuất toàn bộ các báo cáo tài chính, báo cáo danh sách đặt vé, báo cáo đối soát ra định dạng file Excel (.xlsx) hoặc .csv. | Xuất dữ liệu lớn (> 10.000 dòng) thực thi qua tác vụ Asynchronous Job gửi link tải về qua Email. |

---

## PHẦN IV: ĐẶC TẢ USE CASE TRỌNG TÂM (KEY USE CASE SPECIFICATIONS)

### 4.1. UC-01: Tìm kiếm và Đặt vé máy bay (End-to-End Booking)

### Bảng 14: Đặc tả Use Case UC-01

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| Mã Use Case | UC-01 |
| Tên Use Case | Tìm kiếm và Đặt vé máy bay (End-to-End Booking) |
| Tác nhân (Actor) | Khách hàng (Guest hoặc Member) |
| Mô tả ngắn | Khách hàng thực hiện tìm kiếm chuyến bay, lựa chọn hạng vé, mua dịch vụ bổ trợ, nhập thông tin hành khách và tiến hành đặt chỗ trên website. |
| Tiền điều kiện | Khách hàng truy cập vào trang chủ hệ thống FBS-WEB qua trình duyệt web hợp lệ. |
| Luồng chính (Main Flow) | 1. Khách hàng chọn loại hành trình (Một chiều/Khứ hồi/Nhiều chặng), điểm đi, điểm đến, ngày bay, số lượng hành khách (ADT, CHD, INF) và bấm "Tìm chuyến bay".<br>2. Hệ thống gọi API tìm kiếm, xử lý dữ liệu và hiển thị Danh sách chuyến bay kèm Giá vé.<br>3. Khách hàng sử dụng bộ lọc, xem chi tiết Fare Family (Eco, Business) và bấm "Chọn chuyến bay".<br>4. Hệ thống kích hoạt API Re-pricing để kiểm tra lại tồn kho ghế và giá vé thực tế thời gian thực.<br>5. Hệ thống hiển thị trang nhập Thông tin Hành khách và Thông tin Liên hệ.<br>6. Khách hàng nhập thông tin định danh (Họ tên, Ngày sinh, CCCD/Hộ chiếu) và bấm "Tiếp tục".<br>7. Hệ thống chuyển sang màn hình Chọn dịch vụ bổ trợ (Seat Map, Hành lý ký gửi, Suất ăn, Bảo hiểm). Khách hàng chọn dịch vụ mong muốn.<br>8. Khách hàng nhập mã Khuyến mãi (nếu có) và bấm "Tạo đơn hàng & Thanh toán".<br>9. Hệ thống khởi tạo Booking ở trạng thái PENDING_PAYMENT, giữ chỗ PNR, bật đồng hồ đếm ngược TTL 15 phút và chuyển sang trang Thanh toán. |
| Luồng thay thế (Alternative Flows) | AF-1 (Đặt vé Khứ hồi): Tại Bước 3, khách hàng lựa chọn thêm Chặng về trước khi hệ thống thực hiện Re-pricing cả 2 chặng ở Bước 4.<br>AF-2 (Sử dụng Thông tin đã lưu): Tại Bước 6, khách hàng đã đăng nhập chọn nhanh thông tin hành khách từ danh sách Saved Passengers.<br>AF-3 (Nhập Promo Code): Khách hàng nhập mã giảm giá hợp lệ, hệ thống tính toán giảm tiền và cập nhật Tổng thanh toán. |
| Luồng ngoại lệ (Exception Flows) | EF-1 (Thay đổi giá / Hết chỗ tại Bước 4): API Re-pricing báo giá vé tăng hoặc hết chỗ. Hệ thống hiển thị Modal cảnh báo: "Giá vé chặng bay này đã thay đổi từ X thành Y VNĐ". Khách hàng có quyền chọn "Đồng ý tiếp tục với giá mới" hoặc Quay lại chọn chuyến khác.<br>EF-2 (Nhập sai Quy tắc Độ tuổi tại Bước 6): Khách hàng nhập Ngày sinh của em bé (INF) nhưng tính đến ngày bay đã đủ 2 tuổi. Hệ thống báo lỗi validation và yêu cầu chuyển nhóm hành khách sang Trẻ em (CHD).<br>EF-3 (Thao tác quá TTL tại Bước 9): Khách hàng dừng ở màn hình checkout quá 15 phút. Hệ thống tự động kích hoạt hủy đơn, chuyển trạng thái EXPIRED và thông báo khách thực hiện tìm kiếm lại. |
| Hậu điều kiện | Đơn hàng được ghi nhận vào cơ sở dữ liệu với trạng thái PENDING_PAYMENT. Ghế được giữ tạm thời trên hệ thống/GDS. |

### 4.2. UC-02: Thanh toán Trực tuyến và Xuất vé Tự động

### Bảng 15: Đặc tả Use Case UC-02

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| Mã Use Case | UC-02 |
| Tên Use Case | Thanh toán Trực tuyến và Xuất vé Tự động |
| Tác nhân (Actor) | Khách hàng, Cổng thanh toán (Payment Gateway), Hệ thống Hãng bay/GDS |
| Mô tả ngắn | Khách hàng thực hiện thanh toán tiền đặt vé thông qua Cổng thanh toán trực tuyến. Sau khi xác nhận tiền về, hệ thống tự động gọi API xuất vé và trả về vé điện tử E-Ticket. |
| Tiền điều kiện | Đơn hàng đã được tạo thành công ở trạng thái PENDING_PAYMENT và thời gian đếm ngược TTL vẫn còn hiệu lực (> 0). |
| Luồng chính (Main Flow) | 1. Khách hàng lựa chọn Phương thức thanh toán (VNPay QR / Thẻ Visa/Mastercard / Ví MoMo) và bấm "Thanh toán ngay".<br>2. Hệ thống gửi yêu cầu tạo phiên thanh toán sang Gateway kèm Idempotency-Key và điều hướng khách hàng sang màn hình thanh toán bảo mật của Cổng thanh toán.<br>3. Khách hàng quét mã QR hoặc nhập thông tin thẻ và thực hiện xác thực OTP/3DS2.<br>4. Cổng thanh toán xử lý trừ tiền thành công và phản hồi tín hiệu IPN/Webhook mã hóa HMAC-SHA256 về cho backend FBS-WEB.<br>5. Hệ thống kiểm tra tính hợp lệ của Webhook, cập nhật trạng thái đơn hàng thành PAID_PENDING_TICKET.<br>6. Hệ thống kích hoạt Asynchronous Worker gọi API Issue vé sang Hãng bay/GDS.<br>7. API Hãng bay trả về Kết quả Issue vé thành công kèm Số vé điện tử (13 chữ số) cho từng hành khách.<br>8. Hệ thống cập nhật trạng thái đơn hàng thành TICKETED, sinh file PDF E-Ticket và gửi Email/SMS xác nhận cho khách hàng.<br>9. Giao diện trang web chuyển hướng sang trang "Đặt vé Thành công" hiển thị chi tiết E-Ticket. |
| Luồng thay thế (Alternative Flows) | AF-1 (Thanh toán thất bại nhưng còn TTL): Tại Bước 3, giao dịch thanh toán bị Ngân hàng từ chối (không đủ số dư/sai OTP). Cổng thanh toán điều hướng khách về lại trang Checkout của FBS-WEB. Đơn hàng giữ nguyên PENDING_PAYMENT. Khách chọn Phương thức thanh toán khác để thử lại. |
| Luồng ngoại lệ (Exception Flows) | EF-1 (Giao dịch thất bại / Khách hủy giao dịch): Cổng thanh toán báo giao dịch thất bại. Đơn hàng giữ nguyên trạng thái chờ đến khi hết hạn TTL sẽ chuyển thành EXPIRED.<br>EF-2 (Lỗi xuất vé tự động - TICKETING_FAILED): Tại Bước 6-7, tiền đã thu thành công nhưng API Hãng bay bị Timeout hoặc báo lỗi hệ thống kho vé. Đơn hàng chuyển sang trạng thái TICKETING_FAILED. Hệ thống tự động push notification mức khẩn cấp lên màn hình Dashboard CSKH để nhân viên xuất vé thủ công hoặc hỗ trợ refund trong vòng 30 phút.<br>EF-3 (Thanh toán muộn - LATE_PAYMENT): Webhook thanh toán thành công gửi về khi đơn hàng vừa mới chuyển sang EXPIRED. Hệ thống ghi nhận trạng thái LATE_PAYMENT, từ chối tự động xuất vé, gửi cảnh báo cho CSKH và khởi tạo quy trình hoàn tiền tự động lại cho khách. |
| Hậu điều kiện | Đơn hàng đạt trạng thái TICKETED. Khách hàng nhận được vé điện tử hợp lệ. Tiền giao dịch khớp nối trên hệ thống đối soát. |

### 4.3. UC-03: Yêu cầu Hoàn vé / Đổi lịch bay (Post-Booking)

### Bảng 16: Đặc tả Use Case UC-03

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| Mã Use Case | UC-03 |
| Tên Use Case | Yêu cầu Hoàn vé / Đổi lịch bay (Post-Booking) |
| Tác nhân (Actor) | Khách hàng, Nhân viên CSKH / Ticketing Staff |
| Mô tả ngắn | Khách hàng thực hiện tra cứu lại đơn hàng đã xuất vé (TICKETED) và gửi yêu cầu Đổi ngày/giờ bay hoặc gửi yêu cầu Hoàn vé trực tuyến. |
| Tiền điều kiện | Đơn hàng phải ở trạng thái TICKETED và thời điểm thực hiện yêu cầu thỏa mãn quy định trước giờ khởi hành theo Fare Rules. |
| Luồng chính (Main Flow) | [Nhánh A: Đổi lịch bay (Ticket Exchange)]<br>1A. Khách hàng truy cập Quản lý đặt chỗ, nhập Mã PNR + Họ để xem chi tiết vé.<br>2A. Khách hàng nhấn "Yêu cầu Đổi lịch bay", chọn chặng bay và chọn ngày/giờ bay mới.<br>3A. Hệ thống tìm kiếm chuyến bay mới, tính toán Phí đổi = Phí cố định + Chênh lệch giá vé.<br>4A. Khách hàng xác nhận và thanh toán Phí đổi trực tuyến.<br>5A. Hệ thống thực hiện Reissue vé mới trên GDS, cập nhật trạng thái đơn thành EXCHANGED → TICKETED (với số vé mới) và gửi E-Ticket mới qua Email.<br>[Nhánh B: Hoàn vé (Ticket Refund)]<br>1B. Khách hàng nhấn "Yêu cầu Hoàn vé" trên trang Quản lý đặt chỗ.<br>2B. Hệ thống tra cứu Fare Rules, hiển thị Chi tiết chiết tính số tiền hoàn (Giá vé - Phí phạt hoàn - Phí dịch vụ).<br>3B. Khách hàng chọn Lý do hoàn vé, nhập thông tin tài khoản nhận lại (nếu cần) và bấm "Gửi yêu cầu".<br>4B. Đơn hàng chuyển sang trạng thái REFUND_REQUESTED. Hàng đợi CSKH nhận được yêu cầu.<br>5B. Nhân viên CSKH thẩm định điều kiện vé và bấm "Phê duyệt Hoàn tiền".<br>6B. Hệ thống tự động gọi API Refund của Cổng thanh toán để trả tiền về thẻ/tài khoản gốc của khách. Đơn hàng chuyển trạng thái REFUNDED. |
| Luồng thay thế (Alternative Flows) | AF-1 (Hoàn vé do Hãng hủy chuyến - IROPS): Tại Bước 2B, hệ thống nhận diện chuyến bay thuộc danh sách IROPS. Bảng chiết tính hiển thị Phí phạt hoàn = 0 VNĐ (Hoàn 100% tiền vé). CSKH duyệt chi tự động. |
| Luồng ngoại lệ (Exception Flows) | EF-1 (Vé không hỗ trợ Hoàn/Đổi): Hạng vé của khách là loại siêu tiết kiệm (Eco Lite / Non-refundable). Hệ thống vô hiệu hóa nút gửi yêu cầu và hiển thị thông báo: "Hạng vé này không hỗ trợ hoàn/đổi theo quy định của Hãng bay".<br>EF-2 (Gửi yêu cầu sát giờ bay): Khách gửi yêu cầu khi thời gian đến giờ khởi hành ít hơn quy định tối thiểu (ví dụ < 3 tiếng). Hệ thống từ chối ghi nhận trực tuyến và hướng dẫn khách liên hệ Hotline hỗ trợ khẩn cấp tại sân bay. |
| Hậu điều kiện | Nếu Đổi vé thành công: Vé cũ bị Cancel, vé mới được cấp. Nếu Hoàn vé thành công: Vé bị Cancel, tiền trả về tài khoản khách, đơn hàng mang trạng thái REFUNDED. |

---

## PHẦN V: MÔ HÌNH DỮ LIỆU & GIAO DIỆN TÍCH HỢP

### 5.1. Các Thực thể Dữ liệu Cốt lõi (Core Data Model)

### Bảng 17: Danh mục các Thực thể Dữ liệu (Database Schema Entities)

| Tên Bảng (Table Name) | Vai trò nghiệp vụ | Các trường dữ liệu chính (Primary & Core Attributes) | Khóa ngoại & Liên kết (Foreign Keys) |
| :--- | :--- | :--- | :--- |
| users | Lưu thông tin tài khoản người dùng | id, email, phone, password_hash, full_name, role, status, created_at | PK: id |
| saved_passengers | Danh sách hành khách lưu trước | id, user_id, first_name, last_name, gender, dob, id_card_passport, passport_expiry | FK: user_id → users.id |
| airlines | Danh mục Hãng hàng không | id, code_iata (2 char), name, logo_url, is_active | PK: id |
| airports | Danh mục Sân bay | id, code_iata (3 char), city_name, airport_name, country_code, timezone | PK: id |
| aircrafts | Danh mục Loại tàu bay | id, airline_id, model_name, seat_capacity, seat_map_config (JSON) | FK: airline_id → airlines.id |
| flights | Lịch trình Chuyến bay | id, flight_number, airline_id, departure_airport_id, arrival_airport_id, departure_time, arrival_time, status | FK: airline_id, departure_airport_id, arrival_airport_id |
| flight_fare_classes | Hạng vé & Bảng giá cơ bản | id, flight_id, class_code, fare_family_name, base_fare, tax_amount, surcharge, seats_capacity | FK: flight_id → flights.id |
| seat_inventories | Kho ghế chi tiết từng chuyến | id, flight_id, seat_number, cabin_class, seat_type, status (AVAILABLE/LOCKED/BOOKED), version_id | FK: flight_id → flights.id |
| bookings | Thông tin Đơn đặt chỗ | id, booking_code (PNR), user_id, status, total_base_fare, total_tax, total_ancillary, discount_amount, grand_total, ttl_expires_at | FK: user_id → users.id |
| booking_segments | Chi tiết các chặng trong PNR | id, booking_id, flight_id, segment_order | FK: booking_id → bookings.id, flight_id → flights.id |
| booking_passengers | Chi tiết hành khách trong PNR | id, booking_id, passenger_type (ADT/CHD/INF), first_name, last_name, dob, gender, passport_number | FK: booking_id → bookings.id |
| tickets | Vé điện tử E-Ticket đã issue | id, booking_passenger_id, ticket_number (13 digits), status (ISSUED/VOID/REFUNDED/EXCHANGED), issued_at | FK: booking_passenger_id → booking_passengers.id |
| booking_ancillaries | Dịch vụ bổ trợ đã mua | id, booking_passenger_id, ancillary_type (BAGGAGE/SEAT/MEAL/INSURANCE), amount, details (JSON) | FK: booking_passenger_id → booking_passengers.id |
| payments | Giao dịch Thanh toán | id, booking_id, payment_gateway, transaction_ref, idempotency_key, amount, status, paid_at | FK: booking_id → bookings.id |
| refund_exchange_requests | Yêu cầu Hoàn/Đổi vé | id, booking_id, request_type (REFUND/EXCHANGE), penalty_fee, refund_amount, reason, status, approved_by | FK: booking_id → bookings.id, approved_by → users.id |
| promotions | Quản lý Mã giảm giá | id, code, discount_type, discount_value, min_order_value, max_discount, usage_limit, used_count, start_date, end_date | PK: id |
| audit_logs | Lưu vết hoạt động hệ thống | id, user_id, action, entity_name, entity_id, old_values (JSON), new_values (JSON), ip_address, created_at | FK: user_id → users.id |

### 5.2. Yêu cầu Giao diện Bên ngoài (External Interface Requirements)

#### Giao diện Người dùng (UI/UX Standards)

- Thiết kế theo phong cách Modern & Clean, áp dụng trải nghiệm Responsive mượt mà cho Mobile First.
- Minh bạch về Giá (All-in Pricing): Giá hiển thị tại bước tìm kiếm phải là giá đã bao gồm đầy đủ Thuế & Phí bắt buộc, tuyệt đối không ẩn phí để tránh hiện tượng gây thất vọng cho khách hàng ở bước Checkout (Dark Pattern avoidance).
- Tuân thủ tiêu chuẩn truy cập web WCAG 2.1 Level AA về độ tương phản màu sắc và hỗ trợ thao tác qua bàn phím.

#### Giao diện API Hàng không (GDS / NDC Integrations)

- Kết nối API dạng RESTful JSON hoặc SOAP Web Services với mã hóa TLS 1.3.
- Hỗ trợ bộ tập lệnh chuẩn IATA: Flight_Search, Fare_Rules, Price_Re-price, Create_Reservation (Hold PNR), Issue_Ticket, Cancel_Void, Seat_Map_Query.

#### Giao diện Cổng thanh toán (Payment Gateway Interfacing)

- Đã tích hợp API REST với VNPay, MoMo, Napas, CyberSource.
- Yêu cầu bảo mật: Mọi request kết nối giữa FBS-WEB và Cổng thanh toán phải sử dụng chữ ký số mã hóa HMAC-SHA256.
- Bắt buộc hỗ trợ API Truy vấn trạng thái giao dịch (QueryDR) và API Hoàn tiền tự động (Refund API).

#### Giao diện Thông báo & Hóa đơn điện tử (Notifications & E-Invoice)

- Email API: Kết nối SendGrid / AWS SES để phát thư tự động kèm file đính kèm PDF E-Ticket.
- SMS / ZNS Gateway: Kết nối API Brandname SMS / Zalo Notification Service để gửi mã OTP xác thực và mã PNR sau khi đặt vé thành công.
- E-Invoice API: Kết nối API với đối tác cấp hóa đơn điện tử (Viettel S-Invoice / VNPT E-Invoice) sinh file hóa đơn XML/PDF hợp pháp.

---

## PHẦN VI: YÊU CẦU PHI CHỨC NĂNG (NON-FUNCTIONAL REQUIREMENTS - NFR)

### Bảng 18: Yêu cầu Phi chức năng & Chỉ số Đo lường (NFR & KPI)

| Mã NFR | Tiêu chuẩn / Phân nhóm | Chi tiết Yêu cầu Kỹ thuật & Chỉ số Đo lường (SLA/KPI) |
| :--- | :--- | :--- |
| NFR-01 | Hiệu năng (Performance) | • Thời gian phản hồi tìm kiếm chuyến bay: Latency ≤ 2.0 giây ở bách phân vị 95th (p95).<br>• API Re-pricing & Khóa ghế: Phản hồi ≤ 500ms.<br>• Thời gian tải trang Web (First Contentful Paint): ≤ 1.5 giây trên kết nối 4G/Wifi.<br>• Khả năng chịu tải (Capacity): Hệ thống phục vụ tối thiểu 1.000 CCU (Concurrent Users) và xử lý mượt mà tối thiểu 200 giao dịch Checkout/phút trong các đợt cao điểm khuyến mãi Lễ/Tết. |
| NFR-02 | Độ sẵn sàng & Phục hồi (Availability & DR) | • Độ sẵn sàng hệ thống (Uptime SLA): ≥ 99.9% (tổng thời gian gián đoạn ngoài kế hoạch không quá 8.76 giờ/năm).<br>• Mục tiêu điểm phục hồi dữ liệu (RPO): ≤ 15 phút (không mất mát dữ liệu tài chính).<br>• Mục tiêu thời gian phục hồi dịch vụ (RTO): ≤ 1 giờ khi gặp sự cố thảm họa khẩn cấp.<br>• Chịu lỗi API bên thứ 3: Tích hợp cơ chế Circuit Breaker và Retry logic với Exponential Backoff khi API Hãng/GDS bị sập hoặc timeout. |
| NFR-03 | Bảo mật & Tuân thủ (Security & Compliance) | • Mã hóa đường truyền: 100% kết nối qua HTTPS sử dụng giao thức TLS 1.3.<br>• Mã hóa dữ liệu nhạy cảm (Data at Rest): Mã hóa các trường dữ liệu cá nhân nhạy cảm (passport_number, id_card) bằng thuật toán AES-256.<br>• Bảo mật thanh toán PCI-DSS: Tuân thủ chứng nhận PCI-DSS SAQ-A (không lưu thông tin thẻ trên server, dùng Tokenization).<br>• An toàn thông tin: Chống lại TOP 10 lỗ hổng OWASP (SQL Injection, XSS, CSRF, Rate Limiting chống cào dữ liệu giá vé - Bot Protection).<br>• Lưu vết Audit Log: Ghi log bất biến (Immutable Logs) toàn bộ thao tác tác động tài chính, giữ log tối thiểu 05 năm. |
| NFR-04 | Tính toàn vẹn Dữ liệu (Data Integrity) | • Tính chất ACID: Đảm bảo triệt để tính Atomicity & Consistency trong các transaction đặt vé và thu tiền.<br>• Chống Bán trùng ghế (Zero Double-Booking): Đảm bảo tuyệt đối 0% tỷ lệ bán trùng ghế bằng Optimistic Locking và Distributed Redis Lock.<br>• Tính Idempotent: 100% các API liên quan đến Thanh toán và Xuất vé phải có cơ chế kiểm tra Idempotency Key. |
| NFR-05 | Khả năng mở rộng & Observability | • Khả năng mở rộng ngang (Horizontal Scaling): Kiến trúc ứng dụng Không trạng thái (Stateless Application Node) chạy trên Kubernetes (K8s), hỗ trợ Auto-scaling từ 2 đến 20 pods khi CPU usage > 70%.<br>• Đa ngôn ngữ (i18n): Hỗ trợ chuyển đổi ngôn ngữ Việt - Anh tức thì trên giao diện Web.<br>• Khả năng quan sát (Observability): Giám sát tập trung (Prometheus + Grafana), Lưu vết phân tán (Jaeger/Zipkin Distributed Tracing) và cảnh báo tức thì qua Telegram/Slack Bot khi Tỷ lệ xuất vé lỗi > 1%/giờ. |

---

## PHẦN VII: MA TRẬN TRUY VẾT YÊU CẦU (RTM) & LỘ TRÌNH TRIỂN KHAI

### 7.1. Ma trận Truy vết Yêu cầu (Requirements Traceability Matrix - RTM)

### Bảng 19: Ma trận Truy vết Yêu cầu (RTM)

| Mục tiêu Nghiệp vụ | Mã Quy tắc (BR) | Mã Yêu cầu Chức năng (FR) | Mã Use Case kiểm chứng (UC) |
| :--- | :--- | :--- | :--- |
| Tìm kiếm & So sánh giá vé minh bạch | BR-01, BR-04, BR-05, BR-14 | FR-06, FR-07, FR-08, FR-09, FR-10 | UC-01 |
| Đặt chỗ & Khóa ghế thời gian thực | BR-02, BR-03, BR-06, BR-07, BR-09 | FR-11, FR-12, FR-13, FR-14, FR-15 | UC-01 |
| Thanh toán an toàn & Khóa TTL | BR-08, BR-10, BR-11 | FR-16, FR-17 | UC-01, UC-02 |
| Tự động hóa Xuất vé & Gửi E-Ticket | BR-13 | FR-18, FR-19, FR-20 | UC-02 |
| Hậu mãi trực tuyến (Hoàn/Đổi/Mua thêm) | BR-12, BR-15 | FR-21, FR-22, FR-23, FR-24, FR-25 | UC-03 |
| Quản trị Vận hành & Cấu hình Giá | N/A | FR-26, FR-27, FR-28, FR-29, FR-30 | N/A (Admin Flow) |
| Hỗ trợ Khách hàng & Xử lý đơn lỗi | BR-13 | FR-31, FR-32, FR-33, FR-34 | UC-02, UC-03 |
| Đối soát Tài chính & Báo cáo | N/A | FR-35, FR-36, FR-37 | N/A (Finance Flow) |

### 7.2. Đề xuất Lộ trình Triển khai (Release Roadmap)

```text
[Giai đoạn 1: MVP Core Booking] ➔ [Giai đoạn 2: Growth & Post-Booking] ➔ [Giai đoạn 3: Scale & Loyalty]
(Tháng 1 - Tháng 4)                  (Tháng 5 - Tháng 7)                   (Tháng 8 - Tháng 10)
```

#### Giai đoạn 1: MVP - Core Booking Engine (Tháng 01 - Tháng 04)

- Tập trung hoàn thiện quy trình Đặt vé Nội địa (Một chiều, Khứ hồi).
- Tích hợp API 1-2 Hãng hàng không nội địa chủ lực.
- Cơ chế Khóa ghế TTL 15 phút, Re-pricing cơ bản.
- Tích hợp Cổng thanh toán VNPay (QR & Card).
- Tự động xuất vé PDF E-Ticket qua Email.
- Tra cứu đơn hàng theo PNR + Họ.
- Admin Portal: Xem danh sách đơn hàng, Quản lý Lịch bay cơ bản, Xử lý đơn lỗi thủ công.

#### Giai đoạn 2: Growth & Post-Booking Automation (Tháng 05 - Tháng 07)

- Mở rộng Tìm kiếm Đa chặng (Multi-city) và Vé Quốc tế (Validate Hộ chiếu 6 tháng).
- Tích hợp Sơ đồ ghế tương tác 2D (Interactive Seat Map) và bán Ancillaries đầy đủ.
- Đổi vé & Yêu cầu Hoàn vé trực tuyến trên Manage My Booking.
- Tích hợp Ví MoMo, Thẻ quốc tế Visa/Mastercard hỗ trợ xác thực 3DS2.
- Module Quản lý Khuyến mãi (Voucher Engine) & Đăng ký xuất Hóa đơn VAT điện tử.
- Báo cáo Đối soát 3 chiều tự động cho Bộ phận Kế toán.

#### Giai đoạn 3: Scale, Intelligence & Loyalty (Tháng 08 - Tháng 10)

- Tích hợp đa nguồn GDS (Amadeus/Sabre) qua chuẩn NDC.
- Hệ thống Tài khoản Thành viên, Tích điểm thưởng (Loyalty Program) và Saved Passengers.
- Tính năng Cảnh báo giá vé (Price Alert) và Lịch giá rẻ Fare Calendar toàn tháng.
- Cổng thông tin dành cho Đại lý B2B / Khách hàng Doanh nghiệp (Corporate Portal).
- Nâng cấp Hạ tầng Auto-scaling Kubernetes, Cấu hình Circuit Breaker chịu lỗi tối đa.
