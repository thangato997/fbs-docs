# Đặc tả Screen Flow & Wireframe Specification – Flight Booking System (FBS)

**Tài liệu tham chiếu:** [SRS & Đặc tả Nghiệp vụ – Website Đặt vé Máy bay (Flight Booking System)](https://docs.google.com/document/d/1mMpYK1gJKD3hgHAWnbtPo6hrK7bImH78Bb8fxMRwpsA/edit)  
**Phạm vi:** Đặc tả luồng chuyển màn hình (Screen Flow), cấu trúc bố cục (Wireframe Layout), danh sách trường nhập liệu (Input Fields), nút bấm (Actions/Buttons), quy tắc kiểm tra hợp lệ (Validation Rules) và các trạng thái giao diện (UI States) cho các màn hình trọng tâm của hệ thống.

## 1. Tổng quan Luồng Màn hình (End-to-End Screen Flows)

### 1.1. Luồng Đặt vé Trực tuyến (Customer Core Booking Flow)

- **Luồng chính (Happy Path):** `SCR-01 (Tìm kiếm)` → `SCR-02 (Kết quả & Lọc)` → `SCR-03 (Chọn Fare Family & Re-pricing)` → `SCR-04 (Thông tin Hành khách)` → `SCR-05 (Ghế & Dịch vụ bổ trợ)` → `SCR-06 (Checkout & TTL 15 phút)` → `[Cổng thanh toán VNPay / MoMo / 3DS2]` → `SCR-07 (Xác nhận & PDF E-Ticket)`
- **Nhánh Khứ hồi / Nhiều chặng:** Tại `SCR-02` chọn chặng đi → chọn tiếp chặng về (hoặc chặng tiếp theo) → gom toàn bộ chặng vào `SCR-03` để Re-pricing đồng thời.
- **Nhánh Ngoại lệ:**
  - Giá đổi / Hết chỗ tại `SCR-03`: Hiển thị Popup Re-pricing → Khách chọn **Đồng ý giá mới** (tiếp tục `SCR-04`) hoặc **Chọn chuyến khác** (quay về `SCR-02`).
  - Thanh toán thất bại nhưng còn TTL tại `[Cổng thanh toán]`: Quay về `SCR-06` giữ nguyên đơn `PENDING_PAYMENT` để đổi phương thức thanh toán.
  - Hết hạn TTL 15 phút tại `SCR-06`: Chuyển sang trạng thái `EXPIRED` trên `SCR-07` kèm nút **Tìm chuyến bay lại** (quay về `SCR-01`).

### 1.2. Luồng Tài khoản & Hậu mãi (Account & Manage My Booking Flow)

- **Thành viên:** `SCR-08 (Đăng nhập / Đăng ký)` → `SCR-09 (Hồ sơ & Saved Passengers)` hoặc `SCR-10 (Lịch sử đặt vé)` → `SCR-12 (Chi tiết MMB)` → `SCR-13 (Đổi lịch / Hoàn vé)`.
- **Khách vãng lai:** `SCR-11 (Tra cứu PNR + Họ/Email)` → `SCR-12 (Chi tiết MMB: tải vé, xuất VAT 72h, mua thêm Add-on, xác nhận IROPS)` → `SCR-13 (Đổi lịch / Hoàn vé)`.

### 1.3. Luồng Quản trị & CSKH (Admin / Back-office Flow)

- **Xử lý đơn hàng & Sự cố:** `ADM-01 (Dashboard)` → `ADM-02 (Danh sách Booking)` / `ADM-03 (Hàng đợi Đơn lỗi: TICKETING_FAILED, LATE_PAYMENT)` / `ADM-04 (Hàng đợi duyệt Hoàn/Đổi)` / `ADM-05 (Gửi thông báo IROPS)`.
- **Vận hành chuyến bay & Giá vé:** `ADM-01` → `ADM-06 (Danh mục Hàng không)` → `ADM-07 (Lịch bay & Kho ghế)` → `ADM-08 (Quy tắc Giá & Markup)` / `ADM-09 (Voucher)`.

## 2. Đặc tả Màn hình Trọng tâm – Cổng Khách hàng (Customer Portal)

### 2.1. SCR-01: Trang chủ & Form Tìm kiếm Chuyến bay

**Mục đích:** Điểm vào chính để khách hàng thiết lập tiêu chí tìm kiếm chuyến bay (FR-06, FR-07, FR-30).  
**Bố cục Wireframe:** Header (Logo, Tra cứu đặt chỗ, Đăng nhập hoặc Account Dropdown khi đã đăng nhập [Hồ sơ cá nhân, Lịch sử đặt vé, Admin Portal nếu có quyền, **Đăng xuất**], Chuyển ngôn ngữ VI/EN; Mobile `< 768px` gom vào Hamburger Drawer) → Hero Banner tích hợp Search Widget nổi → Khu vực Chuyến bay phổ biến / Ưu đãi → Footer.

#### Bảng Trường Nhập liệu (Inputs)

| Tên trường | Loại Input | Bắt buộc | Quy tắc Validation | Thông báo lỗi mẫu |
| :--- | :--- | :--- | :--- | :--- |
| Loại hành trình | Radio / Tab | Có | Giá trị: `ONE_WAY`, `ROUND_TRIP`, `MULTI_CITY` (mặc định `ROUND_TRIP`). Nếu `MULTI_CITY`: cho phép 2–5 chặng. | Không áp dụng (chọn sẵn mặc định). |
| Sân bay đi (`origin`) | Autocomplete Select | Có | Tìm theo mã IATA 3 ký tự, tên sân bay hoặc thành phố (debounce 300ms). Không được trùng `destination`. | "Vui lòng chọn điểm khởi hành." |
| Sân bay đến (`destination`) | Autocomplete Select | Có | Không được trùng `origin` trên cùng một chặng. | "Điểm đến không được trùng điểm khởi hành." |
| Ngày đi (`depart_date`) | Date Picker | Có | Phải ≥ ngày hiện tại; giờ bay thực tế phải thỏa mãn cut-off (BR-04: ≥ 3h nội địa, ≥ 6h quốc tế). | "Ngày khởi hành không hợp lệ." |
| Ngày về (`return_date`) | Date Picker | Có (nếu Khứ hồi) | Phải ≥ `depart_date`. Ẩn khi chọn Một chiều. | "Ngày về phải lớn hơn hoặc bằng ngày đi." |
| Hành khách (`ADT`, `CHD`, `INF`) | Popover Stepper | Có | `ADT` ≥ 1; `ADT + CHD` ≤ 9 (BR-03); `INF` ≤ `ADT` (BR-02). | "Tối đa 9 hành khách (không tính em bé). Mỗi em bé phải đi kèm 1 người lớn." |
| Hạng khoang (`cabin_class`) | Dropdown | Có | `ECONOMY`, `PREMIUM_ECONOMY`, `BUSINESS`, `FIRST` (mặc định `ECONOMY`). | Không áp dụng. |

#### Danh sách Nút bấm & Hành động (Buttons / Actions)

| Nút / Thao tác | Trạng thái | Hành động & Chuyển hướng |
| :--- | :--- | :--- |
| Đảo chiều sân bay (Swap Icon) | Luôn bật | Hoán đổi giá trị `origin` và `destination`. |
| + Thêm chặng bay | Hiện khi `MULTI_CITY` < 5 chặng | Thêm dòng nhập chặng mới (ngày chặng sau ≥ ngày chặng trước). |
| **Tìm chuyến bay** (Primary CTA) | Bật khi form hợp lệ | Validate toàn bộ trường → Điều hướng sang `SCR-02` kèm query params. |

### 2.2. SCR-02: Kết quả Tìm kiếm & Lịch giá rẻ (Search Results)

**Mục đích:** Hiển thị danh sách chuyến bay giá All-in, cho phép lọc, sắp xếp và so sánh theo ngày (FR-06 đến FR-10).  
**Bố cục Wireframe:** Thanh tóm tắt tìm kiếm rút gọn (có nút Đổi tìm kiếm) → Thanh Lịch giá rẻ (±3 ngày + nút Xem cả tháng) → Layout 2 cột: Cột trái (Bộ lọc) + Cột phải (Thanh Sắp xếp + Danh sách thẻ chuyến bay).

#### Bảng Bộ lọc & Điều khiển (Filters & Controls)

| Thành phần | Loại Control | Quy tắc xử lý & Ràng buộc |
| :--- | :--- | :--- |
| Thanh Lịch giá rẻ (Fare Calendar) | Horizontal Strip / Modal | Hiển thị giá thấp nhất từng ngày (cache tối đa 15 phút). Click ngày nào → tự động tải lại danh sách chuyến ngày đó. |
| Số điểm dừng | Checkbox Group | Bay thẳng, 1 điểm dừng, 2+ điểm dừng. Kết hợp các bộ lọc bằng phép giao (`AND`). |
| Hãng hàng không | Checkbox Group | Hiển thị logo, tên hãng và giá thấp nhất của hãng đó. |
| Khung giờ cất / hạ cánh | Chip / Toggle | Sáng sớm (00:00–06:00), Buổi sáng (06:00–12:00), Buổi chiều (12:00–18:00), Buổi tối (18:00–24:00) theo giờ địa phương (BR-14). |
| Khoảng giá (All-in) | Dual Range Slider | Tự động lấy min–max theo tập kết quả hiện tại (đơn vị VND). |
| Sắp xếp (Sort) | Dropdown / Tabs | Giá thấp nhất (mặc định), Bay nhanh nhất, Cất cánh sớm nhất, Cất cánh muộn nhất. |

#### Danh sách Nút bấm & Trạng thái Giao diện

| Nút / Trạng thái | Hành vi chi tiết |
| :--- | :--- |
| **Xem chi tiết hành trình** | Mở Accordion/Drawer hiển thị số hiệu chuyến, tàu bay, nhà ga (Terminal), thời gian nối chuyến (MCT ≥ 90p nội địa / ≥ 120p quốc tế). |
| **Chọn chuyến** (Primary CTA) | Mở `SCR-03` (Chọn gói Fare Family) hoặc chuyển sang chọn Chặng về (nếu là Khứ hồi). |
| **Chia sẻ hành trình** | Sinh link rút gọn (TTL 60 phút) và sao chép vào clipboard (Toast: "Đã sao chép liên kết"). |
| **Nhận cảnh báo giá (Price Alert)** | Mở modal nhập Email (nếu Guest) hoặc 1-click đăng ký (nếu Member). |
| Trạng thái Loading / Empty / Error | Loading: Skeleton 5 thẻ chuyến bay. Empty: Thông báo "Không tìm thấy chuyến phù hợp" + nút **Xóa bộ lọc** / **Xem ngày lân cận**. |

### 2.3. SCR-03: Chọn Hạng vé (Fare Family) & Xác thực giá (Re-pricing Modal)

**Mục đích:** So sánh quyền lợi giữa các gói giá và xác thực giá/tồn kho thời gian thực trước khi vào form đặt vé (FR-09, FR-11).  
**Bố cục Wireframe:** Drawer/Modal hiển thị 2–4 cột thẻ gói giá (Eco Lite, Eco Standard, Eco Flex, Business) so sánh trực quan: Hành lý xách tay, Hành lý ký gửi, Phí đổi vé, Điều kiện hoàn vé, Giá All-in.

#### Danh sách Nút bấm & Xử lý Ngoại lệ (Re-pricing)

| Tình huống / Nút | Hành vi & Validation |
| :--- | :--- |
| **Xem điều kiện vé chi tiết** | Mở popup hiển thị Fare Rules đã chuẩn hóa sang tiếng Việt dễ đọc. |
| **Chọn gói giá này** | Gọi API Re-pricing kiểm tra tồn kho & giá thực tế (BR-09, SLA ≤ 500ms). |
| Ngoại lệ: Giá vé thay đổi | Hiển thị Alert Modal: *"Giá vé đã thay đổi từ X VNĐ thành Y VNĐ do cập nhật từ hãng bay."* Bắt buộc bấm **Đồng ý giá mới** để sang `SCR-04`, hoặc **Chọn chuyến khác** để về `SCR-02`. |
| Ngoại lệ: Hết chỗ | Hiển thị Alert Modal: *"Hạng vé này vừa hết chỗ."* Chỉ cho phép bấm **Quay lại danh sách chuyến** (tự động refresh `SCR-02`). |

### 2.4. SCR-04: Nhập Thông tin Hành khách & Liên hệ

**Mục đích:** Thu thập thông tin liên hệ nhận vé và thông tin định danh chính xác cho từng hành khách (FR-04, FR-12).  
**Bố cục Wireframe:** Stepper tiến trình (1. Hành khách → 2. Dịch vụ bổ trợ → 3. Thanh toán) → Layout 2 cột: Cột trái (Card Thông tin liên hệ + Danh sách Card từng Hành khách) + Cột phải (Sticky Order Summary: hành trình, bảng kê giá cơ bản + thuế phí).

#### Bảng Trường Nhập liệu (Inputs)

| Nhóm | Tên trường | Loại Input | Bắt buộc | Quy tắc Validation | Thông báo lỗi mẫu |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Liên hệ** | Họ và tên người liên hệ | Text | Có | 2–100 ký tự, không chứa số/ký tự đặc biệt. | "Vui lòng nhập họ tên hợp lệ." |
| **Liên hệ** | Email nhận vé | Email | Có | Chuẩn RFC 5322, tối đa 100 ký tự. | "Địa chỉ email không đúng định dạng." |
| **Liên hệ** | Số điện thoại | Tel + Mã vùng | Có | Định dạng hợp lệ (VN: 10 chữ số bắt đầu bằng `03/05/07/08/09`). | "Số điện thoại không hợp lệ." |
| **Hành khách** | Chọn từ danh sách đã lưu | Dropdown | Không | Chỉ hiển thị khi đã đăng nhập (`Member`). Tự động điền các trường bên dưới. | Không áp dụng. |
| **Hành khách** | Danh xưng (Title) | Radio / Select | Có | ADT: `MR`, `MS`, `MRS`; CHD/INF: `MSTR`, `MISS`. | "Vui lòng chọn danh xưng." |
| **Hành khách** | Họ (`last_name`) | Text | Có | Tự động chuyển IN HOA, chỉ cho phép chữ cái không dấu `[A-Z ]`, 1–50 ký tự (BR-06). | "Họ chỉ gồm chữ cái không dấu, khớp CCCD/Hộ chiếu." |
| **Hành khách** | Tên đệm & Tên (`first_name`) | Text | Có | Tự động chuyển IN HOA, chỉ `[A-Z ]`, 1–50 ký tự (BR-06). | "Tên đệm & Tên chỉ gồm chữ cái không dấu." |
| **Hành khách** | Ngày sinh (`dob`) | Date Picker | Có | Validate theo ngày khởi hành từng chặng (BR-01): ADT ≥ 12 tuổi; CHD 2–<12 tuổi; INF ≥ 14 ngày tuổi & < 2 tuổi. | "Ngày sinh không khớp với nhóm tuổi Trẻ em (2–11 tuổi) tại ngày bay." |
| **Hành khách** | Quốc tịch (`nationality`) | Select | Có | Danh mục quốc gia ISO 3166-1 alpha-2 (mặc định Việt Nam). | "Vui lòng chọn quốc tịch." |
| **Hành khách** | Số CCCD / Hộ chiếu | Text | Có (Quốc tế) | 8–20 ký tự chữ/số in hoa `[A-Z0-9]`, không trùng nhau giữa các hành khách trong cùng đơn. | "Vui lòng nhập số hộ chiếu hợp lệ." |
| **Hành khách** | Ngày hết hạn hộ chiếu | Date Picker | Có (Quốc tế) | Bắt buộc ≥ ngày kết thúc chặng cuối + 6 tháng (BR-07). | "Hộ chiếu phải còn hạn tối thiểu 6 tháng tính từ ngày kết thúc hành trình." |
| **Hành khách** | Đi kèm người lớn nào | Select | Có (nếu INF) | Chọn 1 ADT chưa gán INF khác (BR-02: tối đa 1 INF / 1 ADT). | "Mỗi người lớn chỉ được đi kèm 1 em bé." |

#### Danh sách Nút bấm (Buttons)

| Nút / Thao tác | Điều kiện bật | Hành động |
| :--- | :--- | :--- |
| Checkbox **Lưu vào Danh sách hành khách thường xuyên** | Hiện khi `Member` | Lưu thông tin khách vào `saved_passengers` khi tiếp tục. |
| **Quay lại** | Luôn bật | Quay về `SCR-02` (có popup xác nhận tránh mất dữ liệu vừa nhập). |
| **Tiếp tục chọn dịch vụ bổ trợ** (Primary CTA) | Bật khi toàn bộ trường hợp lệ | Validate client + server → Chuyển sang `SCR-05`. |

### 2.5. SCR-05: Chọn Dịch vụ Bổ trợ & Sơ đồ ghế (Ancillaries & Seat Map)

**Mục đích:** Bán chéo hành lý ký gửi, chọn ghế trực quan 2D, suất ăn và bảo hiểm (FR-13, FR-14).  
**Bố cục Wireframe:** Stepper (Bước 2/3) → Layout 2 cột: Cột trái (Tab theo từng chặng bay + 4 khối: Chọn ghế, Hành lý ký gửi, Suất ăn, Bảo hiểm chuyến bay) + Cột phải (Sticky Order Summary cập nhật tổng tiền tức thời).

#### Bảng Cấu phần & Quy tắc Nghiệp vụ UI

| Khối dịch vụ | Control & Tương tác | Quy tắc Validation & Ràng buộc |
| :--- | :--- | :--- |
| **Sơ đồ ghế 2D (Seat Map)** | Grid ghế (A–F / A–K) theo dãy số, chú thích màu: Trống (Xanh lá), Đã đặt (Xám), Đang chọn (Xanh dương), Ghế thu phí/Chân rộng (Vàng), Cửa thoát hiểm (Cam). | Click chọn từng hành khách rồi click ghế. Chặn chọn **Ghế thoát hiểm** với `CHD`, `INF` đi kèm và khách ≥ 60 tuổi (FR-13). Khóa tạm Redis 30s khi click chọn. |
| **Hành lý ký gửi** | Card / Dropdown gói (0kg, 15kg, 20kg, 25kg, 30kg, 40kg) riêng cho từng hành khách trên từng chặng. | Hiển thị sẵn hành lý miễn cước theo Fare Family để tránh mua trùng. Không áp dụng cho `INF`. |
| **Suất ăn trên máy bay** | Danh sách món ăn kèm ảnh, giá và nhãn dị ứng (Chay, Halal, Không gluten). | Tối đa 2 suất/hành khách/chặng. Không áp dụng nếu thời gian bay < 60 phút hoặc sát giờ cut-off. |
| **Bảo hiểm du lịch** | Checkbox chọn gói bảo hiểm theo đơn hàng + link xem quy tắc bảo hiểm. | Tự động tính theo số hành khách có ghế (`ADT + CHD`). |

#### Danh sách Nút bấm (Buttons)

| Nút / Thao tác | Hành động |
| :--- | :--- |
| **Bỏ qua, đến thanh toán** (Secondary) | Chuyển sang `SCR-06` với dịch vụ bổ trợ = 0. |
| **Tiếp tục thanh toán** (Primary CTA) | Gọi API tạo Booking (`PENDING_PAYMENT`), khóa ghế (Optimistic Lock) và bật đồng hồ TTL 15 phút → Chuyển `SCR-06`. Nếu ghế vừa bị người khác đặt: báo Toast lỗi và tô xám lại ghế đó để chọn lại. |

### 2.6. SCR-06: Thanh toán, Áp dụng Voucher & Hóa đơn VAT (Checkout)

**Mục đích:** Hoàn tất thanh toán an toàn trong thời gian giữ chỗ TTL 15 phút (FR-15, FR-16, FR-17, FR-20).  
**Bố cục Wireframe:** Banner trên cùng cố định hiển thị **Đồng hồ đếm ngược TTL (15:00 → 00:00)** (chuyển màu đỏ khi còn < 3 phút) → Layout 2 cột: Cột trái (Mã khuyến mãi + Chọn phương thức thanh toán + Tùy chọn Hóa đơn VAT) + Cột phải (Bảng kê giá chi tiết cuối cùng).

#### Bảng Trường Nhập liệu (Inputs)

| Nhóm | Tên trường | Loại Input | Bắt buộc | Quy tắc Validation | Thông báo lỗi mẫu |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Voucher** | Mã giảm giá (`promo_code`) | Text + Button "Áp dụng" | Không | Tối đa 1 mã/đơn (BR-11). Kiểm tra: còn hạn, còn lượt, đạt giá trị đơn tối thiểu, đúng hãng/tuyến. | "Mã giảm giá đã hết lượt hoặc không áp dụng cho tuyến bay này." |
| **Thanh toán** | Phương thức thanh toán | Radio Card | Có | `VNPAY_QR`, `MOMO`, `NAPAS_ATM`, `CARD_INTL` (Visa/Mastercard/JCB – 3DS2). Không thu thập số thẻ trực tiếp trên form của FBS (PCI-DSS). | "Vui lòng chọn phương thức thanh toán." |
| **Hóa đơn VAT** | Bật xuất hóa đơn VAT | Toggle Switch | Không | Mặc định Tắt. Bật lên sẽ mở 4 trường bên dưới. | Không áp dụng. |
| **Hóa đơn VAT** | Mã số thuế (`tax_code`) | Text | Có (nếu bật) | 10 hoặc 14 ký tự số (`^\d{10}(-\d{3})?$`), hỗ trợ nút tra cứu tự động điền tên & địa chỉ công ty. | "Mã số thuế không hợp lệ." |
| **Hóa đơn VAT** | Tên công ty, Địa chỉ, Email nhận HĐ | Text / Email | Có (nếu bật) | Không rỗng; Email đúng định dạng. | "Vui lòng nhập đầy đủ thông tin xuất hóa đơn." |
| **Xác nhận** | Đồng ý điều kiện vé & chính sách | Checkbox | Có | Bắt buộc tick mới bật nút Thanh toán. | "Bạn cần đồng ý với điều kiện vé trước khi thanh toán." |

#### Danh sách Nút bấm & Ngoại lệ

| Nút / Tình huống | Hành vi |
| :--- | :--- |
| **Thanh toán ngay (X VNĐ)** (Primary CTA) | Gửi request kèm `Idempotency-Key` (UUIDv4, BR-10), disable nút chống double-click → Redirect sang Cổng thanh toán. |
| Đồng hồ TTL về `00:00` | Tự động khóa nút Thanh toán, hiển thị Modal "Đơn hàng đã hết thời gian giữ chỗ (EXPIRED)" + nút **Tìm chuyến bay mới**. |

### 2.7. SCR-07: Kết quả Đặt vé & Vé điện tử (Booking Confirmation)

**Mục đích:** Thông báo kết quả giao dịch, cung cấp mã PNR và file PDF E-Ticket (FR-18, FR-19).  
**Bố cục Wireframe:** Banner trạng thái lớn (Icon + Tiêu đề + Mã đơn) → Khối thông tin PNR & Danh sách Số vé điện tử 13 chữ số → Tóm tắt hành trình → Thanh nút hành động.

#### Các trạng thái hiển thị (UI States)

| Trạng thái đơn | Nội dung hiển thị & Nút hành động |
| :--- | :--- |
| `PAID_PENDING_TICKET` | Spinner + thông báo *"Đã nhận thanh toán, hệ thống đang xuất vé với hãng bay (dự kiến 10–30 giây)..."* (Auto-polling mỗi 3 giây). |
| `TICKETED` (Thành công) | Banner Xanh lá, Mã PNR (6 ký tự, có nút Copy), Số vé 13 chữ số từng khách, nút **Tải vé PDF (E-Ticket)**, nút **Quản lý đặt chỗ (MMB)**, nút **Về trang chủ**. |
| `TICKETING_FAILED` | Banner Vàng cam: *"Giao dịch đã trừ tiền thành công nhưng gặp gián đoạn khi xuất vé. Đội ngũ CSKH đang ưu tiên xử lý trong 30 phút và sẽ gửi vé hoặc hoàn tiền 100%."* Hiển thị mã tham chiếu + Hotline. |
| Thanh toán thất bại (còn TTL) | Banner Đỏ: lý do từ ngân hàng + nút **Thử thanh toán lại** (quay về `SCR-06`). |

### 2.8. SCR-08: Đăng ký, Đăng nhập & Quên mật khẩu

**Mục đích:** Xác thực thành viên an toàn (FR-01, FR-02, FR-03).

#### Bảng Trường Nhập liệu & Validation

| Tab / Màn hình | Tên trường | Quy tắc Validation | Thông báo lỗi mẫu |
| :--- | :--- | :--- | :--- |
| **Đăng nhập** | Email / SĐT & Mật khẩu | Không rỗng. Sai quá 5 lần liên tiếp → Khóa tạm 15 phút (FR-02). | "Thông tin đăng nhập không chính xác." / "Tài khoản tạm khóa 15 phút." |
| **Đăng nhập** | Nút Google / Facebook OAuth2 | Chuyển luồng OAuth2, tự động tạo tài khoản nếu email chưa tồn tại. | "Không thể kết nối nhà cung cấp đăng nhập." |
| **Đăng ký** | Email / SĐT, Họ tên, Mật khẩu, Xác nhận mật khẩu | Email/SĐT chưa tồn tại. Mật khẩu ≥ 8 ký tự gồm chữ hoa, chữ thường, số, ký tự đặc biệt. | "Mật khẩu chưa đạt yêu cầu bảo mật." |
| **Xác thực OTP** | 6 ô nhập OTP | 6 chữ số, hiệu lực 3 phút. Nút **Gửi lại mã** khóa đếm ngược 60s (tối đa 5 lần/giờ). | "Mã OTP không đúng hoặc đã hết hạn." |
| **Quên mật khẩu** | Email khôi phục → Mật khẩu mới | Gửi link chứa token dùng 1 lần (hiệu lực 15 phút). | "Liên kết đặt lại mật khẩu đã hết hạn." |
| **Đăng xuất** *(Header / Drawer / SCR-09)* | Nút **Đăng xuất** / **Đăng xuất mọi thiết bị** | Gọi `POST /auth/logout` thu hồi token trên server, xóa phiên cục bộ (đồng bộ multi-tab) và điều hướng nếu đang ở route yêu cầu đăng nhập. | "Đăng xuất thành công." |

### 2.9. SCR-11 & SCR-12: Tra cứu Đặt chỗ Công khai & Quản lý Đặt chỗ (MMB)

**Mục đích:** Cho phép mọi khách hàng tự xem vé, tải lại PDF, mua thêm dịch vụ và xử lý thay đổi lịch bay (FR-20 đến FR-23).

#### Trường Nhập liệu Tra cứu (`SCR-11`)

| Tên trường | Bắt buộc | Quy tắc Validation |
| :--- | :--- | :--- |
| Mã đặt chỗ (`PNR`) | Có | Đúng 6 ký tự chữ và số in hoa `[A-Z0-9]{6}`. |
| Họ hành khách (`last_name`) hoặc Email | Có | Không dấu, so khớp case-insensitive với dữ liệu trong booking. |

#### Các Thao tác trên Chi tiết Đặt chỗ (`SCR-12`)

| Nút / Khối | Điều kiện hiển thị / bật | Hành động |
| :--- | :--- | :--- |
| Banner cảnh báo IROPS | Hiện khi trạng thái = `SCHEDULE_CHANGED` | Hiển thị giờ bay cũ (gạch ngang) → giờ bay mới + 2 nút: **Đồng ý lịch mới** và **Yêu cầu Đổi/Hoàn miễn phí**. |
| **Tải vé PDF** / **Gửi lại Email** | Khi trạng thái = `TICKETED` | Tải file từ Presigned URL; nút Gửi lại giới hạn tối đa 3 lần/giờ (FR-22). |
| **Đăng ký hóa đơn VAT** | Trong vòng 72 giờ từ lúc `issued_at` (BR-15) và chưa xuất HĐ | Mở modal nhập MST, tên công ty, địa chỉ, email. |
| **Mua thêm dịch vụ bổ trợ** | Khi `TICKETED` và còn > 4 giờ trước giờ bay (FR-23) | Mở giao diện mua thêm hành lý / chọn ghế / suất ăn và thanh toán phần phát sinh. |
| **Đổi lịch bay** / **Hoàn vé** | Kiểm tra Fare Rules cho phép và trước giờ bay tối thiểu 3–6 giờ | Điều hướng sang `SCR-13`. Vô hiệu hóa kèm tooltip nếu hạng vé không hỗ trợ. |

### 2.10. SCR-13: Yêu cầu Đổi lịch bay / Hoàn vé trực tuyến

**Mục đích:** Tự động hóa việc ước tính chi phí đổi/hoàn và gửi yêu cầu xử lý (FR-24, FR-25).

#### Bảng Trường & Logic Chiết tính

| Nhánh | Trường nhập liệu | Logic Tính toán & Validation | Nút hành động |
| :--- | :--- | :--- | :--- |
| **Đổi lịch bay** | Chọn chặng cần đổi, Chọn hành khách, Ngày bay mới, Chọn chuyến bay mới | `Tổng phí đổi = Phí đổi cố định + max(0, Giá mới - Giá cũ)`. Không hoàn chênh lệch âm. | **Thanh toán phí đổi & Đổi vé** (tự động Reissue hoặc gửi hàng đợi CSKH). |
| **Hoàn vé** | Chọn hành khách/chặng cần hoàn, Lý do hoàn (Dropdown), Ghi chú/Tài liệu đính kèm (nếu hoàn bất khả kháng) | Hoàn tự nguyện: `Tiền hoàn = Giá vé - Phí hoàn hãng - Phí dịch vụ không hoàn (BR-12)`. Hoàn IROPS: `Phí hoàn = 0`, hoàn 100%. | **Xác nhận gửi yêu cầu hoàn vé** → Chuyển trạng thái `REFUND_REQUESTED` và hiện Timeline theo dõi. |

## 3. Đặc tả Màn hình Trọng tâm – Cổng Quản trị & CSKH (Admin Portal)

### 3.1. ADM-02 & ADM-03: Quản lý Đặt chỗ & Hàng đợi xử lý Đơn lỗi

**Mục đích:** Giúp CSKH tra cứu toàn diện và xử lý khẩn cấp các đơn `TICKETING_FAILED` / `LATE_PAYMENT` trong SLA 30 phút (FR-31, FR-32).  
**Bố cục Wireframe:** Thanh tìm kiếm nhanh + Bộ lọc trạng thái (Tab badge đếm số đơn lỗi đỏ nổi bật) → Bảng danh sách đơn hàng → Drawer/Page Chi tiết đơn kèm **Timeline Audit Log** (mọi thay đổi trạng thái & payload thanh toán).

#### Bảng Thao tác Xử lý Đơn lỗi (`ADM-03`)

| Nút hành động | Vai trò được phép | Input bắt buộc khi thao tác | Kết quả hệ thống |
| :--- | :--- | :--- | :--- |
| **Thử xuất vé lại (Retry Issue)** | CS, Ops, Admin | Ghi chú lý do (`note` ≥ 10 ký tự) | Gọi lại API Issue vé sang Hãng/GDS; ghi Audit Log. |
| **Nhập PNR / Số vé thủ công** | CS, Ops, Admin | Mã PNR (6 ký tự), Danh sách Số vé 13 chữ số từng khách, Ghi chú | Cập nhật đơn thành `TICKETED`, tự động sinh & gửi PDF E-Ticket cho khách. |
| **Duyệt Hoàn tiền 100%** | CS, Ops, Admin | Lý do hoàn (`TICKETING_FAILED` / `LATE_PAYMENT`), Ghi chú xác nhận | Gọi API Refund cổng thanh toán hoàn 100%, chuyển trạng thái `REFUNDED`, gửi email thông báo khách. |

### 3.2. ADM-04: Hàng đợi Duyệt Hoàn vé & Đổi vé (Refund / Exchange Queue)

**Mục đích:** Thẩm định yêu cầu hậu mãi từ khách hàng, kiểm soát số tiền hoàn/đổi trước khi giải ngân (FR-33).

#### Bảng Trường & Hành động Duyệt

| Thành phần | Quy tắc Validation & Hiển thị |
| :--- | :--- |
| Bảng đối chiếu chi phí | Hiển thị song song: Tổng tiền khách đã trả, Phí phạt hãng (theo Fare Rules), Phí dịch vụ không hoàn, **Số tiền đề xuất hoàn** (cho phép CS điều chỉnh nếu có phê duyệt ngoại lệ IROPS). |
| Trường **Lý do / Ghi chú thẩm định** | Bắt buộc nhập tối thiểu 10 ký tự khi bấm **Phê duyệt** hoặc **Từ chối**. |
| Nút **Phê duyệt & Kích hoạt Hoàn tiền** | Hiển thị Modal xác nhận 2 bước (nhập lại số tiền hoàn để tránh sai sót) → Gọi API Refund Cổng thanh toán → Ghi `approved_by` và Audit Log. |
| Nút **Từ chối yêu cầu** | Bắt buộc chọn lý do từ chối → Trả đơn về `TICKETED`, gửi email giải thích rõ cho khách. |

### 3.3. ADM-07 & ADM-08: Quản lý Lịch bay, Kho ghế & Quy tắc Giá / Markup

**Mục đích:** Cấu hình nguồn cung chuyến bay, phân bổ ghế theo hạng vé và công thức phí dịch vụ (FR-27, FR-28).

#### Bảng Trường Nhập liệu Chính

| Màn hình | Tên trường | Loại Input | Quy tắc Validation |
| :--- | :--- | :--- | :--- |
| **ADM-07 (Lịch bay)** | Số hiệu chuyến (`flight_number`), Hãng bay, Sân bay đi/đến, Tàu bay | Text / Select | `flight_number` duy nhất theo ngày khởi hành; Sân bay đi ≠ Sân bay đến. |
| **ADM-07 (Lịch bay)** | Giờ cất cánh & Giờ hạ cánh, Lịch lặp (Thứ 2–CN) | DateTime / Checkbox | Giờ hạ cánh (quy đổi UTC) > Giờ cất cánh; Thời gian bay hợp lý (> 30 phút). |
| **ADM-07 (Kho ghế)** | Phân bổ số ghế theo từng `Fare Class` | Number Input | Tổng số ghế các `Fare Class` ≤ `seat_capacity` của tàu bay; Không cho giảm thấp hơn số ghế đã bán (`BOOKED`). |
| **ADM-07 (Trạng thái)** | Trạng thái chuyến bay (`ON_TIME`, `DELAYED`, `CANCELLED`) | Select | Khi đổi sang `DELAYED` (≥ 4h) hoặc `CANCELLED`: hiển thị gợi ý chuyển thẳng sang `ADM-05` để gửi thông báo IROPS hàng loạt. |
| **ADM-08 (Markup)** | Phạm vi áp dụng (Tuyến bay / Hãng bay / Toàn hệ thống), Loại phí (`FIXED` / `PERCENT`), Giá trị, Thời gian hiệu lực | Select / Number / DateRange | Giá trị ≥ 0; nếu `PERCENT` thì ≤ 50%. Áp dụng thứ tự ưu tiên: **Tuyến bay cụ thể > Hãng bay > Mặc định**. |

## 4. Quy ước Giao diện & Validation Dùng chung (Global UI Standards)

- **Hiển thị tiền tệ:** Phân tách hàng nghìn bằng dấu chấm theo chuẩn Việt Nam (ví dụ: `1.850.000 ₫`), luôn hiển thị giá **All-in** đã gồm thuế phí ở mọi màn hình tìm kiếm và tóm tắt.
- **Hiển thị ngày giờ:** Định dạng `HH:mm · DD/MM/YYYY` kèm mã múi giờ sân bay (ví dụ: `08:30 (GMT+7)`). Chuyến bay đến sang ngày hôm sau phải có nhãn `+1 ngày`.
- **Chống thao tác trùng (Double-Submit Prevention):** Mọi nút bấm tạo đơn, áp dụng voucher, thanh toán, phê duyệt hoàn tiền phải chuyển sang trạng thái `Loading + Disabled` ngay khi click cho đến khi nhận phản hồi API.
- **Khôi phục phiên & Cảnh báo rời trang:** Các màn hình nhập liệu dài (`SCR-04`, `SCR-05`, `ADM-07`) phải lưu bản nháp cục bộ (session storage) và bật hộp thoại xác nhận nếu người dùng vô tình đóng tab.
