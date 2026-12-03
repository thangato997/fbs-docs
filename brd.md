# Tài liệu Yêu cầu Nghiệp vụ (BRD – Business Requirements Document) – Flight Booking System (FBS)

**Dự án:** Website Đặt vé Máy bay – Flight Booking System (`FBS-WEB`)  
**Phiên bản:** 1.0 | **Ngày lập:** 29/11/2026 | **Trạng thái:** Ready for Review  
**Tài liệu tham chiếu:** [`user-interview.md`](./user-interview.md) · [`srs.md`](./srs.md) · [`database-design.md`](./database-design.md) · [`openapi.yaml`](./openapi.yaml)

---

## 1. Tóm tắt Điều hành & Bối cảnh Kinh doanh (Executive Summary & Business Case)

### 1.1. Bối cảnh Kinh doanh
Thị trường đặt vé máy bay trực tuyến (OTA – Online Travel Agency) có tốc độ tăng trưởng cao nhưng cạnh tranh gay gắt về **độ minh bạch giá**, **tốc độ phản hồi** và **chất lượng dịch vụ hậu mãi**. Các quy trình bán vé truyền thống hoặc nền tảng cũ thường gặp 4 vấn đề lớn:
- Khách hàng phải chờ nhân viên kiểm tra giá/xuất vé thủ công, dễ mất chỗ đẹp trong các khung giờ cao điểm Lễ/Tết.
- Giá vé thiếu minh bạch (ẩn thuế phí đến bước cuối), quy định hoàn/đổi khó hiểu làm giảm tỷ lệ chuyển đổi (Conversion Rate).
- Tỷ lệ sự cố sau thanh toán (bán trùng ghế, lỗi xuất vé không có cơ chế cứu hộ, thanh toán muộn) gây khiếu nại và rủi ro tổn thất tài chính.
- Bộ phận vận hành & kế toán tốn nhiều nhân lực cho việc thay đổi giá/markup, xử lý IROPS (delay/hủy chuyến) và đối soát doanh thu 3 chiều.

### 1.2. Tầm nhìn Sản phẩm
Xây dựng nền tảng thương mại điện tử hàng không **FBS-WEB** hiện đại, tự động hóa 24/7 cho cả **Cổng Khách hàng (Web Responsive)** và **Cổng Quản trị & CSKH (Admin Portal)**, kết nối trực tiếp API Hãng hàng không (Direct Connect) / GDS-NDC và các Cổng thanh toán hàng đầu Việt Nam & Quốc tế, đảm bảo **Zero Double-Booking (0% trùng ghế)** và xuất vé điện tử tức thì.

---

## 2. Mục tiêu Kinh doanh & Chỉ số Thành công (Business Objectives & KPIs)

| Mã Mục tiêu | Mục tiêu Kinh doanh (Business Objective) | Chỉ số Đo lường (KPI / Target) | Nguồn đối chiếu |
| :---: | :--- | :--- | :--- |
| **BO-01** | Tăng trải nghiệm tìm kiếm & tỷ lệ chuyển đổi đặt vé minh bạch | • Độ trễ tìm kiếm p95 **≤ 2.0 giây**; Re-pricing **≤ 500ms**<br>• First Contentful Paint **≤ 1.5 giây**<br>• 100% giá hiển thị là **All-in Pricing** (không phí ẩn) | `NFR-01`, `FR-06..10` |
| **BO-02** | Đảm bảo an toàn giao dịch, không bán trùng ghế & chịu tải cao điểm | • Tỷ lệ bán trùng ghế = **0%** (Zero Double-Booking)<br>• 100% giao dịch thanh toán dùng **Idempotency-Key**<br>• Chịu tải **≥ 1.000 CCU** & **≥ 200 Checkout/phút** | `NFR-01`, `NFR-04`, `BR-10` |
| **BO-03** | Tự động hóa xuất vé 24/7 & kiểm soát rủi ro sự cố | • Tỷ lệ xuất vé lỗi `< 1%/giờ` (cảnh báo ngay nếu vượt ngưỡng)<br>• SLA CSKH xử lý đơn `TICKETING_FAILED` / `LATE_PAYMENT` **≤ 30 phút**<br>• Độ sẵn sàng hệ thống (Uptime) **≥ 99.9%** | `NFR-02`, `NFR-05`, `FR-18..19`, `FR-32` |
| **BO-04** | Giảm tải tổng đài CSKH nhờ tự phục vụ hậu mãi (Self-Service MMB) | • Cho phép tra cứu PNR không cần đăng nhập, tự tải/gửi lại PDF E-Ticket, tự đăng ký hóa đơn VAT (72h), tự mua thêm Add-on (`> 4h`), tự gửi yêu cầu Đổi/Hoàn & xác nhận IROPS | `FR-20..25`, `BR-12`, `BR-15` |
| **BO-05** | Tối ưu doanh thu biên & minh bạch đối soát tài chính | • Linh hoạt cấu hình **Markup 3 tầng** & **Voucher** đo lường được doanh thu<br>• Tự động **Đối soát 3 chiều** gắn cờ lệch tiền (`DISCREPANCY`)<br>• Lưu vết **Audit Log bất biến ≥ 5 năm**, đạt chuẩn **PCI-DSS SAQ-A** | `FR-28..29`, `FR-35..37`, `NFR-03` |

---

## 3. Phân tích Hiện trạng vs. Tương lai (As-Is vs. To-Be)

| Khía cạnh Nghiệp vụ | Hiện trạng (As-Is) | Mục tiêu Tương lai với FBS-WEB (To-Be) |
| :--- | :--- | :--- |
| **Tìm kiếm & Báo giá** | Báo giá rời rạc, thường chưa gồm thuế/phí; không có lịch giá rẻ linh hoạt. | Tìm kiếm Một chiều / Khứ hồi / Multi-city (2–5 chặng), hiển thị giá **All-in**, tích hợp **Fare Calendar** (cache 15p) và **Re-pricing** thời gian thực. |
| **Giữ chỗ & Chọn ghế** | Dễ xảy ra tranh chấp ghế ở mùa cao điểm; phải chờ nhân viên xác nhận giữ chỗ thủ công. | Sơ đồ ghế 2D trực quan + Khóa 2 lớp (**Redis 30s** + **MySQL 8.0 Optimistic Lock**); giữ chỗ **TTL 15 phút** có Worker tự hủy mỗi 60 giây. |
| **Thanh toán & Xuất vé** | Chuyển khoản thủ công, đối chiếu tay, xuất vé trong giờ hành chính. | Đa phương thức (VNPay QR, MoMo, Napas ATM, Visa/Mastercard 3DS2), **Idempotency-Key**, Webhook **HMAC-SHA256** kích hoạt xuất vé 24/7 và gửi PDF E-Ticket tức thì. |
| **Xử lý Ngoại lệ** | Đơn trừ tiền lỗi hoặc trễ TTL dễ bị bỏ sót, khách phải gọi điện khiếu nại nhiều lần. | Tự động phân loại `TICKETING_FAILED` / `LATE_PAYMENT` vào hàng đợi ưu tiên (`ADM-03`) kèm cảnh báo CSKH (SLA 30p) và 1-click Retry / Manual Ticket / Refund 100%. |
| **Hậu mãi & IROPS** | Khách phải gọi tổng đài cho mọi yêu cầu tải lại vé, mua hành lý, đổi/hoàn vé, lấy VAT. | Cổng **Manage My Booking** tự phục vụ + Công cụ **Mass IROPS Notification** gửi đa kênh kèm nút tự xác nhận lịch mới hoặc hoàn/đổi miễn phí. |
| **Kế toán & Đối soát** | Ghép file Excel thủ công giữa Web, Ngân hàng và Hãng bay vào cuối tháng. | Dashboard kinh doanh theo chu kỳ 5p + **Đối soát 3 chiều tự động** (FBS ↔ Payment Gateway ↔ BSPLink/GDS) và xuất báo cáo Async Job. |

---

## 4. Các Bên Liên quan & Ma trận RACI (Stakeholder Analysis)

### 4.1. Danh sách Các Bên Liên quan
- **Nội bộ:** Ban Lãnh đạo / Product Owner (Sponsor), Business Analyst / System Architect, Engineering Team (Backend Node.js/Express, Frontend Web, DevOps), QA/QC, Bộ phận CSKH & Xuất vé (`CS_STAFF`), Bộ phận Vận hành & Giá vé (`OPS_ADMIN`), Bộ phận Kế toán & Kiểm soát nội bộ (`SUPER_ADMIN`).
- **Bên ngoài:** Khách hàng cá nhân & doanh nghiệp (`GUEST`, `MEMBER`), Hãng hàng không & Hệ thống GDS/NDC (Amadeus, Sabre, Direct Connect), Cổng thanh toán (VNPay, MoMo, Napas, CyberSource), Nhà cung cấp Hóa đơn điện tử (Viettel S-Invoice / VNPT E-Invoice), Nhà cung cấp Email/SMS/ZNS (SendGrid/AWS SES).

### 4.2. Ma trận Trách nhiệm (RACI Matrix)

| Hoạt động / Hạng mục chính | PO / Sponsor | BA / SA | Dev Team | QA Team | CSKH (`CS_STAFF`) | Ops/Pricing (`OPS_ADMIN`) | Finance / `SUPER_ADMIN` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Xác định mục tiêu kinh doanh, ngân sách & Roadmap | **A / R** | C | I | I | I | C | C |
| Xây dựng BRD, SRS, Use Cases, Wireframe & API Contract | A | **R** | C | C | C | C | C |
| Phát triển Cổng Khách hàng, Admin Portal & Tích hợp đối tác | I | C | **A / R** | C | I | I | I |
| Kiểm thử chức năng, hiệu năng, bảo mật & UAT | A | C | C | **R** | C | C | C |
| Cấu hình danh mục bay, kho ghế, Markup & Voucher | I | I | I | I | I | **A / R** | C |
| Vận hành xử lý đơn lỗi (`FAILED`/`LATE`), duyệt Hoàn/Đổi, IROPS | I | I | C (L3) | I | **A / R** | C | I |
| Đối soát 3 chiều, kiểm toán Audit Log & quản trị RBAC | I | I | I | I | C | C | **A / R** |

*(R = Responsible, A = Accountable, C = Consulted, I = Informed)*

---

## 5. Phạm vi Kinh doanh (Business Scope)

### 5.1. Trong Phạm vi Dự án (In-Scope — 8 Phân hệ)
1. **Quản lý Tài khoản & Xác thực (`FR-01`..`FR-05`):** Đăng ký OTP, Đăng nhập & OAuth2 (Google/Facebook), Quên mật khẩu, Danh sách Hành khách đã lưu (Saved Passengers), Lịch sử đặt vé & Điểm thưởng.
2. **Tìm kiếm, Lọc & So sánh Chuyến bay (`FR-06`..`FR-10`):** Một chiều, Khứ hồi, Multi-city (2–5 chặng), Fare Calendar, Bộ lọc giao (`AND`), Sắp xếp, Chi tiết hành trình & Fare Rules tiếng Việt, Chia sẻ link (TTL 60p) & Cảnh báo giá.
3. **Đặt chỗ & Dịch vụ Bổ trợ (`FR-11`..`FR-15`):** Re-pricing thời gian thực, Nhập hành khách (validate tên/tuổi/hộ chiếu), Sơ đồ ghế 2D (Seat Map), Hành lý ký gửi / Suất ăn / Bảo hiểm, Áp dụng Voucher.
4. **Thanh toán & Xuất vé Điện tử (`FR-16`..`FR-20`):** Khóa chỗ & TTL 15p, Thanh toán đa cổng (PCI-DSS SAQ-A), Webhook HMAC-SHA256 & Xuất vé tự động 24/7, Sinh & gửi PDF E-Ticket (S3 Presigned URL + Email/SMS), Đăng ký Hóa đơn VAT (72h).
5. **Quản lý Đặt chỗ – Manage My Booking (`FR-21`..`FR-25`):** Tra cứu công khai (`PNR + Họ/Email`), Tải & gửi lại vé (≤ 3 lần/h), Mua thêm Add-on (`> 4h`), Đổi lịch bay online, Gửi yêu cầu Hoàn vé & Xác nhận IROPS.
6. **Quản trị Vận hành, Chuyến bay & Giá vé (`FR-26`..`FR-30`):** Danh mục Hàng không (Hãng/Sân bay/Tàu bay/Seat Map), Lịch bay & Kho ghế, Quy tắc Markup 3 tầng, Quản lý Voucher, CMS Nội dung & SEO.
7. **Quản trị Đơn hàng & CSKH (`FR-31`..`FR-34`):** Tra cứu toàn hệ thống + Audit Timeline, Hàng đợi xử lý Đơn lỗi (`TICKETING_FAILED`, `LATE_PAYMENT`), Hàng đợi duyệt Hoàn/Đổi vé, Gửi thông báo IROPS hàng loạt.
8. **Báo cáo, Thống kê & Đối soát (`FR-35`..`FR-37`):** Dashboard Business (GMV, Net Revenue, Conversion Rate), Đối soát 3 chiều tự động, Xuất báo cáo `.xlsx`/`.csv` (Async Job cho `> 10.000 dòng`).

### 5.2. Ngoài Phạm vi Giai đoạn MVP (Out-of-Scope)
- Ứng dụng di động Native (iOS / Android App) — giai đoạn đầu phục vụ qua **Mobile Web Responsive**.
- Bán gói du lịch kết hợp Khách sạn / Xe đưa đón / Tour (**Dynamic Packaging**).
- Cổng làm thủ tục bay trực tuyến (**Online Check-in**) thay thế cho hệ thống của hãng bay.

---

## 6. Mô hình Thương mại, Chính sách Giá & Quy tắc Nghiệp vụ Cốt lõi

### 6.1. Công thức Định giá Đơn hàng (Commercial Pricing Formula)
$$\text{GrandTotal} = \sum_{i=1}^{N} (\text{BaseFare}_i + \text{Tax}_i + \text{Surcharge}_i + \text{Markup}_i) + \text{TotalAncillaries} - \text{Discount} + \text{PaymentFee}$$

- **Đơn vị tiền tệ:** Mặc định `VND` (làm tròn hàng đơn vị), sẵn sàng mở rộng đa tiền tệ (`USD`, `EUR`) qua bảng tỷ giá theo ngày.
- **Thứ tự ưu tiên tính Markup (Phí dịch vụ nền tảng — `FR-28`):**
  1. Quy tắc theo **Tuyến bay cụ thể** (cao nhất, ví dụ tuyến cao điểm Lễ/Tết).
  2. Quy tắc theo **Hãng hàng không**.
  3. Quy tắc **Mặc định toàn hệ thống** (thấp nhất).
  - Loại phí: Số tiền cố định (`FIXED`) hoặc Phần trăm (`PERCENT`, giới hạn ≤ 50%).
- **Chính sách giá theo nhóm tuổi (`BR-01`):**
  - **ADT (≥ 12 tuổi):** 100% Base Fare + Thuế phí.
  - **CHD (2 đến < 12 tuổi):** 75%–90% Base Fare của ADT (theo Fare Rules hãng) + Thuế phí.
  - **INF (14 ngày đến < 2 tuổi):** Ngồi cùng ADT, phí cố định (`100.000–150.000 ₫/chặng`) hoặc 10% Base Fare của ADT.

### 6.2. Chính sách Hoàn vé & Đổi vé
- **Đổi vé (Exchange / Reissue):** $\text{Tổng phí đổi} = \text{Phí đổi cố định} + \max(0,\; \text{Giá vé mới} - \text{Giá vé cũ})$. Không hoàn lại phần chênh lệch âm.
- **Hoàn vé Tự nguyện (Voluntary Refund):** $\text{Tiền hoàn} = \text{Giá vé} - \text{Phí hoàn hãng} - \text{Phí dịch vụ hệ thống (không hoàn theo BR-12)}$. Tiền hoàn trả về đúng phương thức thanh toán gốc trong 7–15 ngày làm việc.
- **Hoàn/Đổi Bất khả kháng (Involuntary / IROPS — hủy chuyến hoặc delay ≥ 4 tiếng):** Miễn 100% phí phạt, cho phép đổi chuyến miễn phí trong `±7 ngày` hoặc hoàn **100%** tiền vé (gồm cả phí dịch vụ).

### 6.3. Danh mục Quy tắc Nghiệp vụ Bắt buộc (Business Rules `BR-01`..`BR-15`)

| Mã BR | Quy tắc Nghiệp vụ | Nội dung tóm tắt | Tác động Kinh doanh |
| :---: | :--- | :--- | :--- |
| **BR-01** | Tính tuổi hành khách | Tính tuổi chính xác tại ngày khởi hành từng chặng (`ADT ≥ 12`, `CHD 2–11`, `INF < 2`). | Tránh hãng từ chối vận chuyển tại sân bay |
| **BR-02** | Giới hạn em bé đi kèm | Tối đa `1 INF / 1 ADT`; tổng `INF` ≤ 10% sức chứa tàu bay. | Tuân thủ quy định an toàn bay hàng không |
| **BR-03** | Số khách tối đa / đơn | Tối đa 09 khách (`ADT + CHD`, không tính `INF`); `> 9` chuyển luồng vé đoàn. | Giảm rủi ro giữ chỗ ảo số lượng lớn |
| **BR-04** | Thời gian đóng bán (Cut-off) | Ngừng bán online trước giờ bay `3h` (Nội địa) và `6h` (Quốc tế). | Đảm bảo thời gian xuất vé & chốt danh sách hãng |
| **BR-05** | Thời gian nối chuyến (MCT) | Chặng nối chuyến phải đảm bảo `≥ 90 phút` (Nội địa) và `≥ 120 phút` (Quốc tế). | Tránh rủi ro khách trễ chuyến nối |
| **BR-06** | Chuẩn hóa tên hành khách | In hoa không dấu `[A-Z ]`, đúng thứ tự `LASTNAME FIRSTNAME MIDDLENAME`. | Khớp tuyệt đối dữ liệu GDS & CCCD/Hộ chiếu |
| **BR-07** | Ràng buộc hộ chiếu quốc tế | Bắt buộc nhập hộ chiếu, còn hạn `≥ 6 tháng` tính từ ngày kết thúc hành trình. | Tránh bị từ chối xuất nhập cảnh |
| **BR-08** | Thời gian giữ chỗ (TTL) | TTL thanh toán ngay = `15 phút`; Hold-to-Pay (nếu hỗ trợ & cách bay ≥ 72h) = `12–24h`. | Giải phóng kho ghế nhanh, tối ưu tỷ lệ lấp đầy |
| **BR-09** | Re-pricing bắt buộc | Bắt buộc xác thực giá & tồn kho thực tế trước bước nhập thông tin/thanh toán. | Tránh bán vé lỗ hoặc bán vé đã hết chỗ |
| **BR-10** | Thanh toán Idempotency | Mọi request thanh toán dùng `Idempotency-Key` duy nhất (UUIDv4). | Triệt tiêu rủi ro trừ tiền 2 lần |
| **BR-11** | Áp dụng Promo Code | Tối đa `01` mã giảm giá/đơn; không cộng dồn chiết khấu đại lý. | Kiểm soát ngân sách marketing & biên lợi nhuận |
| **BR-12** | Phí dịch vụ không hoàn | Phí dịch vụ/Markup không hoàn lại khi khách tự nguyện hủy vé (trừ IROPS). | Bảo vệ chi phí vận hành OTA |
| **BR-13** | Xử lý Thanh toán muộn | Tiền về sau khi đơn `EXPIRED` → `LATE_PAYMENT`, cấm tự xuất vé, CSKH hoàn/đặt lại. | Ngăn xuất vé sai giá hoặc vượt tồn kho |
| **BR-14** | Hiển thị giờ địa phương | Hiển thị giờ địa phương sân bay (kèm GMT); lưu DB theo chuẩn UTC (`DATETIME(3)`). | Tránh nhầm giờ bay xuyên múi giờ |
| **BR-15** | Thời hạn xuất hóa đơn VAT | Chỉ nhận yêu cầu xuất hóa đơn VAT trong vòng `72 giờ` từ thời điểm xuất vé (`issued_at`). | Tuân thủ quy trình chốt thuế & kế toán |

---

## 7. Giả định, Ràng buộc & Sổ đăng ký Rủi ro (Risks & Mitigation)

| Mã Rủi ro | Mô tả Rủi ro | Mức độ Ảnh hưởng | Xác suất | Biện pháp Giảm thiểu (Mitigation Plan) |
| :---: | :--- | :---: | :---: | :--- |
| **RSK-01** | **Tranh chấp ghế đồng thời (Double-Booking)** trong đợt mở bán vé rẻ / cao điểm Tết | Rất cao | Cao | Áp dụng khóa 2 lớp: Redis Redlock 30s trên Seat Map + Optimistic Locking (cột `version`) trên `seat_inventories` và `flight_fare_classes`. |
| **RSK-02** | **API Hãng bay / GDS gián đoạn hoặc timeout** sau khi khách đã thanh toán | Rất cao | Trung bình | Tích hợp Circuit Breaker + Exponential Backoff; cô lập đơn lỗi vào `TICKETING_FAILED`, bật cảnh báo CSKH (SLA 30p) để Retry / Manual Ticket / Refund 100%. |
| **RSK-03** | **Thanh toán trễ (Late Payment)** khi webhook về đúng lúc đơn hết hạn TTL 15 phút | Cao | Trung bình | Tuyệt đối không xuất vé mù quáng (`BR-13`); chuyển trạng thái `LATE_PAYMENT` và kích hoạt quy trình hoàn tiền 100% hoặc xác nhận đặt lại. |
| **RSK-04** | **Lộ lọt dữ liệu nhạy cảm / Gian lận thẻ thanh toán** | Rất cao | Thấp | Tuân thủ **PCI-DSS SAQ-A** (không lưu số thẻ/CVV, dùng 3DS2 + Iframe/Redirect của cổng thanh toán); mã hóa AES-256 trường CCCD/Hộ chiếu; xác thực HMAC-SHA256 cho Webhook; chống Bot scraping. |
| **RSK-05** | **Khủng hoảng IROPS diện rộng** (thời tiết xấu hủy hàng loạt chuyến bay) | Cao | Trung bình | Tự động quét & chuyển trạng thái `SCHEDULE_CHANGED`, phát thông báo hàng loạt (`FR-34`) và mở tự phục vụ xác nhận / hoàn miễn phí trên MMB. |
| **RSK-06** | **Sai lệch tài chính giữa Web – Ngân hàng – Hãng bay** | Cao | Trung bình | Ghi nhận Immutable `audit_logs` (lưu ≥ 5 năm) và chạy báo cáo đối soát 3 chiều tự động gắn tag `DISCREPANCY` (`FR-36`). |

---

## 8. Lộ trình Triển khai & Tiêu chí Nghiệm thu (Roadmap & Sign-off)

```mermaid
flowchart LR
    P1["Giai đoạn 1: MVP Core Booking<br/>(Tháng 1 – Tháng 4)<br/>• Nội địa 1 chiều/Khứ hồi, 1–2 Hãng<br/>• Re-pricing, TTL 15p, VNPay<br/>• E-Ticket PDF, Lookup PNR<br/>• Admin đơn cơ bản & đơn lỗi"]
    P2["Giai đoạn 2: Growth & Post-Booking<br/>(Tháng 5 – Tháng 7)<br/>• Multi-city & Quốc tế (Hộ chiếu 6T)<br/>• Seat Map 2D & Full Ancillaries<br/>• Online Exchange/Refund & IROPS<br/>• MoMo, 3DS2, Voucher, VAT 72h<br/>• Đối soát 3 chiều tự động"]
    P3["Giai đoạn 3: Scale & Loyalty<br/>(Tháng 8 – Tháng 10)<br/>• Đa nguồn GDS/NDC (Amadeus/Sabre)<br/>• Member, Loyalty & Saved Passengers<br/>• Price Alert & Fare Calendar tháng<br/>• Corporate B2B Portal<br/>• K8s Auto-scaling 2–20 pods"]
    P1 --> P2 --> P3
```

### Tiêu chí Nghiệm thu Kinh doanh (Business Sign-off Criteria)
1. **Đầy đủ phạm vi:** 100% yêu cầu trong từng giai đoạn đạt UAT Pass với đại diện PO, CSKH, Ops và Kế toán.
2. **An toàn tài chính & dữ liệu:** Kiểm thử tải (Load Test) đạt ≥ 1.000 CCU, 0% trùng ghế, 0 giao dịch trừ tiền đúp trong kịch bản gửi trùng request/webhook.
3. **Sẵn sàng vận hành:** Tài liệu hướng dẫn vận hành cho `CS_STAFF` (xử lý `TICKETING_FAILED`, `LATE_PAYMENT`, Hoàn/Đổi) và hệ thống cảnh báo Grafana/Telegram hoạt động ổn định trước ngày Go-Live.
