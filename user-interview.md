# Tài liệu Phỏng vấn Người dùng & Khai thác Yêu cầu (User Interview & Discovery) – Flight Booking System (FBS)

**Dự án:** Website Đặt vé Máy bay – Flight Booking System (`FBS-WEB`)  
**Phiên bản:** 1.0 | **Ngày lập:** 29/11/2026  
**Tài liệu liên quan:** [`brd.md`](./brd.md) · [`srs.md`](./srs.md) · [`wireframe-spec.md`](./wireframe-spec.md) · [`use-cases.md`](./use-cases.md)

> **Lưu ý về dữ liệu `[Baseline suy luận từ SRS]`:** Các biên bản tổng hợp insights và trích dẫn (quotes) trong Mục 4 được xây dựng ở mức **baseline** dựa trực tiếp trên tập yêu cầu chức năng (`FR-01`..`FR-37`), quy tắc nghiệp vụ (`BR-01`..`BR-15`) và yêu cầu phi chức năng (`NFR-01`..`NFR-05`) đã chốt trong [`srs.md`](./srs.md). Đội BA có thể giữ nguyên khung câu hỏi (Mục 2) và thay thế số liệu thực địa khi triển khai các đợt User Research bổ sung ở Giai đoạn 2–3.

---

## 1. Mục tiêu & Kế hoạch Phỏng vấn (Research Plan)

### 1.1. Mục tiêu Khai thác
1. Thấu hiểu hành vi tìm kiếm, so sánh giá vé, chọn dịch vụ bổ trợ (ghế ngồi, hành lý, suất ăn, bảo hiểm) và thanh toán trực tuyến của khách vãng lai (`GUEST`) và khách hàng thành viên (`MEMBER`).
2. Xác định các "điểm gãy" (drop-off points) gây mất chuyển đổi (phí ẩn cuối bước checkout, đổi giá đột ngột, hết ghế phút cuối, sai chính tả tên/hộ chiếu, lỗi xuất vé sau khi đã trừ tiền).
3. Khai thác nỗi đau vận hành thực tế của đội ngũ nội bộ: Nhân viên CSKH & Xuất vé (`CS_STAFF`), Quản trị Vận hành & Giá vé (`OPS_ADMIN`), và Quản trị Hệ thống / Kế toán đối soát (`SUPER_ADMIN`).
4. Chuyển hóa trực tiếp các phát hiện (Insights) thành Yêu cầu Nghiệp vụ ([`brd.md`](./brd.md)) và Đặc tả Phần mềm ([`srs.md`](./srs.md)).

### 1.2. Phương pháp & Cơ cấu Mẫu Phỏng vấn

| Nhóm đối tượng (Segment) | Vai trò RBAC | Phương pháp | Cỡ mẫu mục tiêu | Thời lượng | Trọng tâm khai thác |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Nhóm 1:** Khách đi công tác / bay thường xuyên (≥ 6 chuyến/năm) | `MEMBER` | Phỏng vấn bán cấu trúc (1:1) | 8 người | 45 phút | Tìm chuyến nhanh, Saved Passengers, hóa đơn VAT, đổi vé linh hoạt, tích điểm |
| **Nhóm 2:** Khách du lịch cá nhân / gia đình (1–4 chuyến/năm) | `GUEST` / `MEMBER` | Phỏng vấn 1:1 + Quan sát tác vụ | 10 người | 45 phút | Giá All-in, Lịch giá rẻ, đi kèm trẻ em/em bé (`CHD`/`INF`), chọn ghế, tra cứu PNR không cần tài khoản |
| **Nhóm 3:** Nhân viên CSKH & Xuất vé (Ticketing) | `CS_STAFF` | Contextual Inquiry (quan sát tại bàn làm việc) | 5 người | 60 phút | Xử lý đơn `TICKETING_FAILED` / `LATE_PAYMENT`, duyệt hoàn/đổi vé, khủng hoảng IROPS |
| **Nhóm 4:** Chuyên viên Vận hành & Giá vé | `OPS_ADMIN` | Workshop + Phỏng vấn sâu | 3 người | 60 phút | Quản lý lịch bay/kho ghế, cấu hình Markup theo tuyến/mùa lễ, tạo & đo lường Voucher |
| **Nhóm 5:** Kế toán Đối soát & Quản trị Hệ thống | `SUPER_ADMIN` | Phỏng vấn chuyên gia (SME) | 3 người | 60 phút | Đối soát 3 chiều (Booking ↔ Payment ↔ BSPLink), phân quyền RBAC, Audit Log, PCI-DSS |

---

## 2. Bộ câu hỏi Phỏng vấn (Interview Guide)

### 2.1. Dành cho Khách hàng (`GUEST` & `MEMBER`)
1. **Bối cảnh & Tìm kiếm:**
   - Lần gần nhất bạn đặt vé máy bay trực tuyến là khi nào? Bạn thường so sánh giá giữa bao nhiêu ngày và những yếu tố nào quyết định việc chọn chuyến (giá, giờ bay, hãng bay, bay thẳng vs. nối chuyến)?
   - Bạn có từng khó chịu khi giá hiển thị ban đầu khác với giá ở bước thanh toán cuối cùng không? Bạn mong muốn thấy thông tin gì ngay tại màn hình kết quả?
2. **Chọn hạng vé & Nhập thông tin hành khách:**
   - Khi đặt vé cho gia đình (có trẻ em/em bé) hoặc đồng nghiệp, bước nào tốn thời gian và dễ nhập sai nhất (tên không dấu, ngày sinh, hạn hộ chiếu)?
   - Bạn có hiểu rõ điều kiện hoàn/đổi và hành lý đi kèm của từng hạng vé (Eco Lite, Eco Flex, Business) trước khi thanh toán không?
3. **Dịch vụ bổ trợ & Thanh toán:**
   - Bạn thường mua thêm hành lý ký gửi hoặc chọn chỗ ngồi vào lúc đặt vé hay sau khi đã có vé? Điều gì khiến bạn lo lắng khi chọn ghế trên sơ đồ?
   - Bạn ưu tiên phương thức thanh toán nào (VNPay QR, MoMo, thẻ ATM, Visa/Mastercard)? Nếu giao dịch bị trừ tiền nhưng chưa nhận được vé ngay, bạn kỳ vọng hệ thống phản hồi thế nào?
4. **Hậu mãi (MMB) & Sự cố lịch bay:**
   - Khi hãng đổi giờ bay hoặc bạn cần đổi ngày/hoàn vé/xuất hóa đơn VAT, trải nghiệm khó khăn nhất hiện tại của bạn là gì?

### 2.2. Dành cho Nhân viên CSKH & Xuất vé (`CS_STAFF`)
1. Mỗi ngày bạn gặp bao nhiêu ca khách đã thanh toán nhưng lỗi xuất vé từ GDS/Hãng bay hoặc thanh toán trễ sau khi hết giờ giữ chỗ? Quy trình kiểm tra và xử lý hiện mất bao lâu?
2. Khi khách gửi yêu cầu hoàn/đổi vé, những thông tin nào bạn bắt buộc phải đối chiếu (Fare Rules, phí phạt hãng, phí dịch vụ không hoàn, trạng thái IROPS) trước khi bấm hoàn tiền?
3. Khi một chuyến bay bị delay ≥ 4 tiếng hoặc hủy đột xuất (IROPS) ảnh hưởng 150–200 hành khách, thao tác thông báo và ghi nhận xác nhận của khách hiện tại đang gặp nút thắt ở đâu?
4. Thông tin lịch sử nào (Audit Trail, webhook log, PNR, số vé 13 chữ số) cần hiển thị ngay trên màn hình chi tiết đơn hàng để rút ngắn thời gian xử lý xuống dưới 30 phút?

### 2.3. Dành cho Vận hành & Giá vé (`OPS_ADMIN`)
1. Làm thế nào bạn thiết lập công thức cộng phí dịch vụ (Markup) khác nhau giữa tuyến cao điểm Lễ/Tết, từng hãng bay và mức mặc định toàn hệ thống?
2. Khi cập nhật phân bổ kho ghế theo từng hạng vé (`Fare Class`), rủi ro lớn nhất bạn cần hệ thống chặn là gì (ví dụ giảm ghế thấp hơn số ghế đã bán hoặc vượt sức chứa tàu bay)?
3. Bạn cần những ràng buộc và chỉ số báo cáo nào khi chạy chiến dịch mã giảm giá (Voucher) để không bị lạm dụng hoặc vượt ngân sách?

### 2.4. Dành cho Quản trị Hệ thống & Kế toán (`SUPER_ADMIN` / Finance)
1. Quy trình đối soát doanh thu giữa đơn hàng trên web, sao kê cổng thanh toán (VNPay/MoMo/Napas) và công nợ hãng bay (BSPLink/GDS) hiện đang tốn bao nhiêu nhân lực và hay lệch ở trường hợp nào?
2. Những tiêu chuẩn bảo mật, lưu vết kiểm toán (Audit Log) và phân quyền nào là bắt buộc để đáp ứng quy định tài chính và PCI-DSS?

---

## 3. Chân dung Người dùng (User Personas)

### Persona 1 — Minh Anh (Khách đi công tác thường xuyên — `MEMBER`)
- **Thông tin nền:** 31 tuổi, Quản lý dự án tại TP.HCM, bay nội địa & Đông Nam Á 10–15 lần/năm, sử dụng cả Laptop và Mobile Web.
- **Mục tiêu:** Đặt vé khứ hồi hoặc đa chặng trong < 3 phút; lấy hóa đơn VAT cho công ty nhanh chóng; dễ dàng đổi giờ bay khi lịch họp thay đổi.
- **Nỗi đau (Pain Points):**
  - Phải gõ lại thông tin hộ chiếu và danh sách đồng nghiệp lặp đi lặp lại mỗi lần đi công tác.
  - Quên yêu cầu xuất hóa đơn VAT lúc thanh toán và gặp thủ tục rườm rà khi xin xuất bổ sung.
  - Bị "sốc giá" vì thuế phí ẩn chỉ hiện ở bước cuối cùng.
- **Tính năng đáp ứng:** `FR-04` (Saved Passengers), `FR-06` (Multi-city), `FR-15` (Voucher), `FR-20` & `BR-15` (Hóa đơn VAT trong 72h), `FR-24` (Đổi lịch bay online), `FR-05` (Tích điểm).

### Persona 2 — Quốc Bảo (Khách du lịch gia đình — `GUEST` / `MEMBER`)
- **Thông tin nền:** 36 tuổi, Kỹ sư phần mềm tại Hà Nội, đặt vé du lịch cho gia đình 4 người (2 người lớn, 1 trẻ em 6 tuổi, 1 em bé 10 tháng tuổi) 2–3 lần/năm.
- **Mục tiêu:** Săn ngày bay có giá tốt nhất trong tháng, chọn được ghế ngồi cạnh nhau cho cả nhà, mua đúng gói hành lý ký gửi và tra cứu vé nhanh mà không bắt buộc phải tạo tài khoản phức tạp.
- **Nỗi đau (Pain Points):**
  - Nhầm lẫn quy định tuổi trẻ em/em bé khi ngày sinh rơi vào giữa chặng đi và chặng về; từng bị chặn ở sân bay do hộ chiếu con còn dưới 6 tháng.
  - Chọn ghế xong đến lúc thanh toán báo lỗi trùng ghế hoặc hết giờ giữ chỗ phải nhập lại toàn bộ 4 hành khách.
  - Điều kiện vé của hãng hiển thị toàn mã GDS tiếng Anh khó hiểu.
- **Tính năng đáp ứng:** `FR-07` (Fare Calendar), `FR-09` (Fare Rules tiếng Việt), `BR-01`/`BR-02`/`BR-07` (Validate tuổi, tỷ lệ INF/ADT, hộ chiếu 6 tháng), `FR-13`/`FR-14` (Seat Map 2D + chặn Exit Row cho trẻ em/em bé), `FR-21` (Tra cứu PNR công khai không cần đăng nhập).

### Persona 3 — Thu Hà (Trưởng ca CSKH & Xuất vé — `CS_STAFF`)
- **Thông tin nền:** 28 tuổi, 4 năm kinh nghiệm Ticketing & CSKH tại đại lý vé máy bay trực tuyến, xử lý trung bình 60–80 yêu cầu/ca trực.
- **Mục tiêu:** Phát hiện ngay các đơn bị lỗi xuất vé (`TICKETING_FAILED`) hoặc thanh toán muộn (`LATE_PAYMENT`) và xử lý dứt điểm trong SLA 30 phút; duyệt hoàn/đổi chính xác không sai số tiền.
- **Nỗi đau (Pain Points):**
  - Phải mở 3–4 hệ thống rời rạc (Admin, Portal VNPay, GDS, Email) để xác minh khách đã bị trừ tiền hay chưa.
  - Khi hãng hủy chuyến hàng loạt (IROPS), phải gọi điện/gửi email từng khách rất chậm và dễ sót.
  - Sợ bấm nhầm số tiền hoàn khi duyệt hoàn tiền tự động về cổng thanh toán.
- **Tính năng đáp ứng:** `FR-31` (Tìm kiếm đa tiêu chí + Audit Timeline), `FR-32` & `BR-13` (Hàng đợi đơn lỗi + Retry Issue / Manual Ticket / Force Refund 100%), `FR-33` (Hàng đợi Hoàn/Đổi + đối chiếu chi phí + xác nhận 2 bước), `FR-34` (Mass IROPS Notification).

### Persona 4 — Hoàng Nam (Chuyên viên Vận hành & Giá vé — `OPS_ADMIN`)
- **Thông tin nền:** 33 tuổi, Phụ trách Pricing & Inventory cho 100+ tuyến bay nội địa và quốc tế.
- **Mục tiêu:** Điều chỉnh Markup linh hoạt theo mùa cao điểm Lễ/Tết, cập nhật kho ghế kịp thời và kiểm soát ngân sách chiến dịch Voucher theo thời gian thực.
- **Nỗi đau (Pain Points):**
  - Không có quy tắc ưu tiên rõ ràng giữa mức phí chung của hệ thống và mức phí riêng cho từng tuyến bay.
  - Xóa nhầm danh mục sân bay/hãng bay đang có chuyến bay hoạt động gây lỗi hiển thị ngoài trang khách hàng.
- **Tính năng đáp ứng:** `FR-26` (CRUD danh mục có chặn xóa đang active), `FR-27` (Lịch bay định kỳ & phân bổ kho ghế theo Fare Class), `FR-28` (Ưu tiên Markup: Tuyến bay > Hãng bay > Mặc định), `FR-29` (Voucher Engine + giới hạn lượt/ngân sách).

### Persona 5 — Lan Phương (Quản trị Hệ thống & Kiểm soát Tài chính — `SUPER_ADMIN`)
- **Thông tin nền:** 40 tuổi, Trưởng phòng Kiểm soát nội bộ & Tài chính vận hành.
- **Mục tiêu:** Đảm bảo 100% giao dịch tài chính minh bạch, không thất thoát do trừ tiền đúp hoặc đối soát lệch, đáp ứng kiểm toán định kỳ 5 năm và chuẩn bảo mật PCI-DSS.
- **Nỗi đau (Pain Points):**
  - Cuối tháng mất 3–5 ngày ghép file Excel thủ công giữa đơn web, sao kê ngân hàng và báo cáo hãng bay; khó tìm các giao dịch lệch tiền (`DISCREPANCY`).
  - Không có log bất biến để truy vết ai đã sửa trạng thái đơn hoặc duyệt hoàn tiền ngoại lệ.
- **Tính năng đáp ứng:** `FR-35` (Dashboard GMV/Net Revenue), `FR-36` (Đối soát 3 chiều tự động gắn cờ `DISCREPANCY`), `FR-37` (Xuất báo cáo Async Job > 10.000 dòng), `NFR-03` (Audit Log bất biến lưu ≥ 5 năm, PCI-DSS SAQ-A, AES-256).

---

## 4. Tổng hợp Kết quả Phỏng vấn & Ma trận Truy vết Yêu cầu `[Baseline suy luận từ SRS]`

### 4.1. Luồng chuyển hóa từ Phát hiện (Insights) sang Giải pháp

```mermaid
flowchart LR
    P1["Pain Point Khách hàng<br/>Phí ẩn, đổi giá, trùng ghế, sai hộ chiếu"] --> S1["All-in Pricing, Re-pricing ≤ 500ms<br/>Redis Lock 30s + Optimistic Lock<br/>Auto-validate Tên/Tuổi/Hộ chiếu 6T"]
    P2["Pain Point Thanh toán & Xuất vé<br/>Trừ tiền 2 lần, lỗi xuất vé, trễ TTL"] --> S2["Idempotency-Key, TTL 15p<br/>Webhook HMAC-SHA256 + Async Issue<br/>LATE_PAYMENT / TICKETING_FAILED Queue"]
    P3["Pain Point Hậu mãi & IROPS<br/>Hoàn/đổi chậm, khó tra cứu, IROPS thủ công"] --> S3["Public MMB (PNR+Họ), VAT 72h<br/>Self-service Exchange/Refund Quote<br/>Mass IROPS Notify + 1-Click Confirm"]
    P4["Pain Point Vận hành & Tài chính<br/>Đối soát thủ công, thiếu vết kiểm toán"] --> S4["RBAC 5 vai trò, Markup 3 tầng<br/>3-Way Reconciliation Auto-flag<br/>Immutable Audit Log ≥ 5 năm"]
```

### 4.2. Bảng Tổng hợp Insights, Trích dẫn Đại diện & Truy vết BR/FR/NFR

| Mã Insight | Nhóm phỏng vấn | Phát hiện & Nỗi đau cốt lõi (Key Finding / Pain Point) | Trích dẫn đại diện (Representative Quote) | Giải pháp Thiết kế | Truy vết yêu cầu |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **INS-01** | `GUEST` / `MEMBER` | Khách bỏ giỏ hàng cao khi giá ở bước tìm kiếm chưa gồm thuế/phí (Dark Pattern). | *"Tìm thấy vé 599k nhưng bấm đến bước trả tiền thành gần 1,5 triệu, cảm giác bị lừa."* | Bắt buộc hiển thị giá **All-in** xuyên suốt `SCR-02`..`SCR-06`, chuẩn hóa giờ địa phương kèm GMT. | `FR-06..09`, `BR-14`, `SRS 5.2` |
| **INS-02** | `GUEST` / `MEMBER` | Vé khuyến mãi hay thay đổi giá hoặc hết chỗ giữa lúc đang điền form; trùng ghế khi cao điểm. | *"Điền xong thông tin 4 người, chọn ghế xong thì báo lỗi mất chỗ, phải làm lại từ đầu."* | Gọi **Re-pricing** trước khi nhập khách (`≤ 500ms`), popup xác nhận giá mới; khóa ghế 2 lớp (Redis 30s + Optimistic Lock `version`). | `FR-11`, `FR-13`, `BR-09`, `NFR-01`, `NFR-04` |
| **INS-03** | `GUEST` / `MEMBER` | Sai định dạng tên không dấu, nhầm nhóm tuổi trẻ em/em bé hoặc hộ chiếu còn dưới 6 tháng khi bay quốc tế. | *"Đặt vé đi Singapore xong mới biết hộ chiếu còn 5 tháng không bay được, mất oan phí đổi."* | Tự động in hoa không dấu, tính tuổi theo từng chặng bay, ràng buộc `1 INF ≤ 1 ADT`, chặn hộ chiếu `< 6 tháng`. | `FR-12`, `BR-01..03`, `BR-06`, `BR-07` |
| **INS-04** | `MEMBER` | Khách bay thường xuyên mất thời gian nhập lặp lại thông tin gia đình/đồng nghiệp và xin hóa đơn VAT. | *"Tháng nào tôi cũng bay 2 chuyến, giá như lưu sẵn danh sách người đi cùng và tự lấy VAT sau khi mua."* | Cung cấp **Saved Passengers** (mã hóa AES-256), đăng ký **VAT trong 72h**, lịch sử & tích điểm sau khi bay. | `FR-04`, `FR-05`, `FR-20`, `BR-15`, `NFR-03` |
| **INS-05** | `GUEST` / `CS_STAFF` | Khách lo sợ bị trừ tiền 2 lần (double charge) hoặc đã trừ tiền nhưng không có vé khi mạng lag cuối giờ TTL. | *"Tôi bấm thanh toán 2 lần lúc mạng chậm bị trừ 2 lần tiền, gọi tổng đài chờ cả tiếng."* | Gửi `Idempotency-Key` (UUIDv4), disable nút khi submit, TTL 15p, bắt ngoại lệ `TICKETING_FAILED` & `LATE_PAYMENT` vào hàng đợi SLA 30p. | `FR-16..19`, `FR-32`, `BR-08`, `BR-10`, `BR-13` |
| **INS-06** | `GUEST` / `MEMBER` | Khách vãng lai muốn xem/tải lại vé, mua thêm hành lý, đổi/hoàn vé mà không cần nhớ mật khẩu tài khoản. | *"Tôi đặt hộ bố mẹ nên không tạo tài khoản, lúc cần mua thêm 20kg hành lý rất bất tiện."* | **Public MMB Lookup** bằng `PNR + Họ/Email`, tự tải/gửi lại PDF (tối đa 3 lần/h), mua thêm Add-on (`> 4h`), chiết tính hoàn/đổi online. | `FR-21..25`, `BR-12` |
| **INS-07** | `CS_STAFF` | Xử lý sự cố IROPS (hủy/delay ≥ 4h) thủ công quá tải; duyệt hoàn tiền dễ nhầm lẫn chính sách phí. | *"Mỗi lần bão hủy chuyến là cả ca trực không kịp nhắn cho 200 khách, khách gọi cháy máy."* | Tự động chuyển `SCHEDULE_CHANGED`, gửi **Mass IROPS Notification** kèm 2 nút (Đồng ý lịch mới / Đổi-Hoàn 100% miễn phí); xác nhận 2 bước khi duyệt hoàn. | `FR-33`, `FR-34`, `BR-12` |
| **INS-08** | `OPS_ADMIN` | Cấu hình giá/Markup và tồn kho ghế dễ xung đột hoặc sai sót khi chạy khuyến mãi cao điểm. | *"Cần đặt phí riêng cho tuyến Tết SGN–HAN mà không ảnh hưởng các tuyến quốc tế khác."* | Quy tắc ưu tiên Markup (`Tuyến bay > Hãng bay > Mặc định`), chặn giảm ghế < `BOOKED`, Voucher giới hạn 1 mã/đơn & theo ngân sách. | `FR-26..29`, `BR-11` |
| **INS-09** | `SUPER_ADMIN` | Đối soát cuối kỳ tốn nhiều ngày; cần truy vết kiểm toán bất biến cho mọi tác động tài chính. | *"Mất 4 ngày ghép sao kê VNPay với sổ hãng bay mới phát hiện 3 đơn hoàn tiền bị lệch."* | **Đối soát 3 chiều tự động** gắn cờ `DISCREPANCY`, xuất Excel/CSV Async (`> 10.000 dòng`), **Audit Log append-only** lưu ≥ 5 năm. | `FR-35..37`, `NFR-03` |

---

## 5. Kết luận & Các Quyết định Sản phẩm Rút ra

1. **Ưu tiên trải nghiệm không rào cản cho Guest nhưng khuyến khích Member:** Không ép đăng nhập để đặt vé và tra cứu PNR (`FR-21`), đồng thời tạo động lực đăng ký tài khoản bằng Saved Passengers (`FR-04`) và điểm thưởng (`FR-05`).
2. **Minh bạch tài chính & Bảo vệ khách hàng ở các kịch bản lỗi:** Thiết kế bài bản các trạng thái ngoại lệ (`TICKETING_FAILED`, `LATE_PAYMENT`, `SCHEDULE_CHANGED`) ngay từ Giai đoạn 1 thay vì chỉ làm luồng "happy path".
3. **Tự động hóa tác vụ lặp lại cho Back-office:** Giảm tối đa thao tác thủ công của `CS_STAFF` và Kế toán thông qua Auto-Expiration Worker (60s), Webhook xuất vé tự động, Mass IROPS Notification và Đối soát 3 chiều.
