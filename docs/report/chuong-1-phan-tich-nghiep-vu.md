# CHƯƠNG 1: PHÂN TÍCH NGHIỆP VỤ

## 1.1. Khảo sát bối cảnh và bài toán

### 1.1.1. Bối cảnh và mô hình sàn thương mại điện tử đa người bán

Thương mại điện tử (TMĐT) đang trở thành kênh mua sắm phổ biến nhờ sự thuận tiện trong tìm kiếm sản phẩm, so sánh giá cả và thanh toán trực tuyến. [CẦN SỐ LIỆU: quy mô và tốc độ tăng trưởng thị trường thương mại điện tử tại Việt Nam trong giai đoạn gần đây] [CẦN SỐ LIỆU: tỷ lệ người tiêu dùng mua sắm trực tuyến thông qua thiết bị di động tại Việt Nam]

Khác với website bán hàng truyền thống (Single-vendor) chỉ phục vụ một cửa hàng duy nhất, **sàn thương mại điện tử đa người bán (Multi-vendor E-commerce)** đóng vai trò là nền tảng trung gian kết nối nhiều nhà bán hàng độc lập (Shop) với đông đảo người mua trên cùng một hệ thống. Mô hình này mang lại giá trị cho các bên tham gia:
- **Người mua:** Có thể tìm kiếm, so sánh và đặt mua sản phẩm từ nhiều gian hàng khác nhau trong cùng một giỏ hàng và một lần thanh toán.
- **Người bán:** Tận dụng sẵn hạ tầng kỹ thuật và lưu lượng truy cập của sàn để mở gian hàng, đăng bán sản phẩm và quản lý đơn hàng mà không cần tự xây dựng hệ thống riêng.
- **Đơn vị vận hành sàn (Quản trị viên):** Kiểm duyệt gian hàng, quản lý danh mục, điều phối chính sách chung và theo dõi hoạt động kinh doanh toàn sàn.

### 1.1.2. So sánh ngắn với các sàn phổ biến ở mức tính năng

Khảo sát ở mức tính năng cốt lõi trên các sàn TMĐT đa người bán phổ biến hiện nay (như Shopee, Lazada, Tiki) cho thấy một số đặc điểm phổ biến ở mức chung mà hệ thống đồ án kế thừa hoặc tinh giản cho phù hợp quy mô:

| Khía cạnh tính năng | Các sàn TMĐT phổ biến | Hệ thống đề xuất trong đồ án |
|---|---|---|
| Quản lý gian hàng | Thường hỗ trợ người dùng đăng ký mở gian hàng, kiểm duyệt hồ sơ và quản lý sản phẩm, đơn hàng độc lập theo từng shop. | Áp dụng đầy đủ quy trình đăng ký, duyệt/từ chối, khóa/mở khóa shop; một tài khoản có thể vừa mua vừa bán. |
| Giỏ hàng và tách đơn | Thường hỗ trợ giỏ hàng gom nhóm theo từng shop và tách đơn hàng theo gian hàng khi người mua đặt nhiều shop cùng lúc. | Áp dụng đầy đủ cơ chế **Lượt thanh toán (Checkout)** gộp nhiều shop và tách đơn theo từng shop. |
| Mã giảm giá (Voucher) | Thường hỗ trợ kết hợp nhiều loại mã giảm giá (từ gian hàng và từ sàn) kèm các điều kiện áp dụng. | Áp dụng ở nhóm tính năng **Nâng cao** (tối đa 1 voucher shop/đơn và 1 voucher sàn/lượt thanh toán). |
| Thanh toán và hoàn tiền | Thường hỗ trợ nhiều phương thức thanh toán trực tuyến, thanh toán khi nhận hàng và các quy trình xử lý hoàn tiền cho đơn bị hủy. | Hỗ trợ COD và VNPay (sandbox); hoàn tiền thực hiện thủ công bởi Quản trị viên; không làm ví điện tử. |
| Vận chuyển và đổi trả | Thường hỗ trợ liên kết với nhiều đơn vị vận chuyển bên ngoài và cung cấp quy trình yêu cầu đổi trả hàng. | Sử dụng phí vận chuyển cố định do mỗi shop tự thiết lập; không tích hợp đơn vị vận chuyển thật và không làm quy trình đổi trả. |
| Tương tác thời gian thực | Thường hỗ trợ nhắn tin trực tiếp giữa người mua với người bán và gửi thông báo cập nhật trạng thái đơn hàng. | Áp dụng ở nhóm tính năng **Nâng cao** thông qua SignalR và FCM. |

### 1.1.3. Đặt bài toán

Đồ án đặt mục tiêu xây dựng một hệ thống sàn thương mại điện tử đa người bán hoàn chỉnh ở quy mô cá nhân (một sinh viên thực hiện trong khoảng 3,5–4 tháng), hướng tới tính thực tế và sát với quy trình vận hành tại doanh nghiệp. Hệ thống tập trung giải quyết các bài toán nghiệp vụ đặc thù của mô hình đa người bán, bao gồm: tách đơn hàng theo từng gian hàng từ một lượt thanh toán chung, kiểm soát tồn kho đồng thời để tránh bán vượt tồn kho, quản lý vòng đời trạng thái đơn hàng tách biệt với trạng thái thanh toán, và phân tách rõ nền tảng sử dụng cho từng nhóm người dùng.

---

## 1.2. Mục tiêu và phạm vi

### 1.2.1. Mục tiêu
- Xây dựng hệ thống sàn thương mại điện tử đa người bán hoạt động đồng bộ giữa Backend API, ứng dụng di động (Flutter) dành cho Người mua và ứng dụng web (React) dành cho Người bán và Quản trị viên.
- Đáp ứng đầy đủ các quy trình nghiệp vụ cốt lõi của mô hình đa người bán: mở và kiểm duyệt shop, quản lý sản phẩm đa phân loại, mua hàng gộp nhiều shop, thanh toán COD/VNPay, xử lý đơn hàng và hoàn tiền thủ công.
- Đảm bảo chất lượng kỹ thuật đáp ứng yêu cầu bảo vệ đồ án tốt nghiệp và làm sản phẩm thực tế cho hồ sơ nghề nghiệp.

### 1.2.2. Phạm vi thực hiện

**Trong phạm vi:**
- Phân tích, thiết kế và xây dựng đầy đủ các chức năng mức **Bắt buộc** cho Người mua, Người bán, Quản trị viên và các tác vụ nền của Hệ thống.
- Xây dựng các chức năng mức **Nâng cao** (voucher shop/sàn, đánh giá kèm ảnh, yêu thích, theo dõi shop, thông báo đẩy FCM, chat và thông báo realtime qua SignalR, biểu đồ doanh thu, banner trang chủ, báo cáo vi phạm) theo tiến độ thực tế của dự án.
- Tích hợp các dịch vụ bên ngoài phục vụ nghiệp vụ: Cloudinary (lưu trữ ảnh), VNPay sandbox (thanh toán trực tuyến), FCM (thông báo đẩy), Hangfire (tác vụ nền).

**Ngoài phạm vi:**
Hệ thống **không** bao gồm các nghiệp vụ sau:
1. Tích hợp đơn vị vận chuyển thật.
2. Hoàn tiền tự động qua cổng thanh toán.
3. Quy trình đổi trả hàng sau khi giao.
4. Cơ chế tính toán và đối soát hoa hồng người bán.
5. Ví điện tử nội bộ trên sàn.

---

## 1.3. Tác nhân

Hệ thống có 04 tác nhân con người và 04 tác nhân hệ thống, được tổng hợp trong Bảng 1.1.

*Bảng 1.1: Danh sách tác nhân của hệ thống*

| STT | Tác nhân | Phân loại | Mô tả | Nền tảng sử dụng |
|---|---|---|---|---|
| 1 | **Khách vãng lai** | Tác nhân con người | Người dùng chưa đăng nhập hệ thống; có thể duyệt, tìm kiếm sản phẩm, xem chi tiết sản phẩm/shop và thực hiện đăng ký tài khoản. | Ứng dụng di động (Flutter) |
| 2 | **Người mua** | Tác nhân con người | Người dùng đã đăng nhập; thực hiện mua sắm, quản lý giỏ hàng, đặt hàng, thanh toán, theo dõi/hủy đơn hàng và gửi yêu cầu mở shop. | Ứng dụng di động (Flutter) |
| 3 | **Người bán** | Tác nhân con người | Người mua đã được Quản trị viên duyệt yêu cầu mở shop (một tài khoản có thể đồng thời mua hàng và bán hàng); quản lý thông tin shop, sản phẩm và xử lý đơn hàng của shop mình. | Ứng dụng web (React) |
| 4 | **Quản trị viên (Admin)** | Tác nhân con người | Người quản trị và vận hành sàn; duyệt/từ chối/khóa/mở khóa shop, quản lý người dùng, danh mục, theo dõi thống kê toàn sàn và xử lý hoàn tiền thủ công. | Ứng dụng web (React) |
| 5 | **Hangfire** | Tác nhân hệ thống | Hệ thống lập lịch và xử lý tác vụ nền (tự hủy lượt thanh toán VNPay quá hạn, tự hoàn thành đơn giao quá hạn, gửi email/FCM chạy ngầm, tổng hợp doanh thu hằng đêm, vô hiệu voucher hết hạn). | Backend (ASP.NET Core) |
| 6 | **VNPay** | Tác nhân hệ thống | Cổng thanh toán trực tuyến (môi trường sandbox) tiếp nhận và xác nhận kết quả giao dịch cho Lượt thanh toán. | Tích hợp qua API / Callback |
| 7 | **Cloudinary** | Tác nhân hệ thống | Dịch vụ lưu trữ và phân phối hình ảnh cho sản phẩm và đánh giá. | Tích hợp qua API |
| 8 | **FCM** | Tác nhân hệ thống | Dịch vụ Firebase Cloud Messaging gửi thông báo đẩy tới thiết bị di động của Người mua (thuộc nhóm chức năng Nâng cao). | Tích hợp qua API |

---

## 1.4. Quy trình nghiệp vụ chính

### 1.4.1. Quy trình mở shop
1. Người mua đã đăng nhập thực hiện gửi yêu cầu mở shop trên ứng dụng di động. Tại một thời điểm, mỗi Người mua chỉ được có tối đa một yêu cầu đang ở trạng thái **Chờ duyệt** (BR22).
2. Hệ thống ghi nhận yêu cầu ở trạng thái **Chờ duyệt**.
3. Quản trị viên xem xét hồ sơ yêu cầu mở shop trên giao diện web và đưa ra quyết định:
   - **Trường hợp duyệt:** Hệ thống kích hoạt shop và cấp thêm vai trò **Người bán** cho tài khoản đó (tài khoản vẫn giữ nguyên khả năng mua hàng).
   - **Trường hợp từ chối:** Quản trị viên bắt buộc nhập lý do từ chối; hệ thống cập nhật trạng thái yêu cầu và Người mua xem được trạng thái và lý do từ chối trong ứng dụng.
4. Nếu yêu cầu mở shop bị từ chối, Người mua có thể chỉnh sửa thông tin và gửi lại yêu cầu mới (vẫn tuân thủ giới hạn tối đa một yêu cầu đang **Chờ duyệt** theo BR22).

### 1.4.2. Quy trình đăng sản phẩm
1. Người bán đăng nhập vào trang quản trị web (React) và chọn chức năng thêm mới sản phẩm.
2. Người bán chọn danh mục phù hợp từ danh sách danh mục của sàn và nhập thông tin cơ bản của sản phẩm.
3. Người bán tải hình ảnh sản phẩm lên hệ thống; hệ thống lưu trữ hình ảnh thông qua dịch vụ **Cloudinary**.
4. Người bán khai báo các phân loại sản phẩm (theo màu sắc, kích cỡ) kèm đơn giá và số lượng tồn kho riêng cho từng phân loại.
5. Người bán lưu sản phẩm và thiết lập trạng thái hiển thị (**Hiển thị** hoặc **Ẩn**). Trong quá trình kinh doanh, nếu sản phẩm đã phát sinh đơn hàng, Người bán không được xóa vĩnh viễn mà chỉ được ẩn hoặc xóa mềm (BR16).

### 1.4.3. Quy trình mua hàng và thanh toán
1. Người mua thêm các sản phẩm mong muốn vào giỏ hàng; giỏ hàng tự động gom nhóm sản phẩm theo từng shop. Người bán không được đặt mua sản phẩm thuộc shop của chính mình (BR12).
2. Người mua chọn sản phẩm cần đặt, chọn địa chỉ giao hàng, tùy chọn áp dụng voucher shop và/hoặc voucher sàn (tính năng Nâng cao, tuân thủ BR09), và chọn phương thức thanh toán (**COD** hoặc **VNPay**).
3. Khi Người mua xác nhận đặt hàng, hệ thống thực hiện trong cùng một giao dịch cơ sở dữ liệu (transaction):
   - Kiểm tra lại số lượng tồn kho hiện tại kết hợp kiểm soát xung đột đồng thời (concurrency token) để tránh bán vượt tồn kho (BR03).
   - Tạo một **Lượt thanh toán (Checkout)** và tách thành các **Đơn hàng (Order)** riêng biệt theo từng shop (BR01).
   - Lưu cố định tên, giá sản phẩm (và phân loại) vào chi tiết đơn tại thời điểm đặt (BR07); tính phí vận chuyển cố định một lần cho mỗi đơn theo thiết lập của từng shop (BR13).
   - Thực hiện trừ tồn kho ngay tại thời điểm đặt hàng (BR02).
4. Hệ thống điều hướng theo phương thức thanh toán đã chọn:
   - **Phương thức COD:** Các đơn hàng bỏ qua trạng thái *Chờ thanh toán* và chuyển thẳng sang trạng thái **Chờ xác nhận** (BR14), với trạng thái thanh toán là **Chưa thanh toán**.
   - **Phương thức VNPay:** Các đơn hàng khởi tạo ở trạng thái **Chờ thanh toán**, trạng thái thanh toán là **Chưa thanh toán**. Hệ thống tạo một giao dịch VNPay duy nhất cho tổng giá trị của cả Lượt thanh toán.
     - Nếu thanh toán VNPay thành công trong thời hạn hợp lệ: tất cả các đơn hàng trong Lượt thanh toán chuyển sang trạng thái **Chờ xác nhận**, đồng thời trạng thái thanh toán chuyển sang **Đã thanh toán**.
     - Nếu thanh toán VNPay thất bại hoặc bị Người mua hủy giữa chừng: các đơn hàng vẫn giữ ở trạng thái **Chờ thanh toán**, và Người mua được thanh toán lại trong thời hạn **15 phút** tính từ lúc tạo Lượt thanh toán (BR20).
     - Nếu quá **15 phút** kể từ khi tạo mà Lượt thanh toán VNPay vẫn chưa được thanh toán: tác vụ nền Hangfire tự động hủy toàn bộ Lượt thanh toán (hủy mọi đơn trong lượt), hoàn kho và hoàn lượt dùng voucher tương ứng (BR02, BR04, BR18, BR19).
     - Nếu VNPay xác nhận thanh toán thành công sau khi Lượt thanh toán đã bị hủy: hệ thống không khôi phục đơn hàng; hệ thống ghi nhận trạng thái thanh toán là **Đã thanh toán** và chuyển ngay sang **Cần hoàn tiền** để Quản trị viên xử lý thủ công (BR21).

### 1.4.4. Quy trình xử lý đơn và hủy đơn
1. **Hủy đơn ở trạng thái *Chờ thanh toán* (áp dụng cho cả Lượt thanh toán – BR18):**
   - Khi các đơn thuộc một Lượt thanh toán VNPay đang ở trạng thái **Chờ thanh toán**, mọi thao tác hủy — bao gồm Người mua tự hủy (BR05), quá 15 phút chưa thanh toán (BR04), hoặc có shop trong lượt bị Quản trị viên khóa (BR11) — đều hủy **toàn bộ Lượt thanh toán**.
   - Hệ thống chuyển tất cả các đơn trong lượt sang trạng thái **Đã hủy**, thực hiện hoàn kho (BR02) và hoàn lại lượt dùng voucher shop cũng như voucher sàn đã áp dụng (BR19).
2. **Xử lý và hủy đơn ở trạng thái *Chờ xác nhận* (áp dụng cho từng đơn hàng độc lập):**
   - **Người bán xác nhận đơn:** Đơn hàng chuyển sang trạng thái **Đang chuẩn bị**.
   - **Hủy đơn:** Đơn hàng ở trạng thái **Chờ xác nhận** có thể bị hủy riêng lẻ trong các trường hợp: Người mua tự hủy (BR05), Người bán hủy kèm bắt buộc nhập lý do (BR15), hoặc shop bị Quản trị viên khóa khiến hệ thống tự động hủy (BR11).
   - Khi một đơn ở trạng thái *Chờ xác nhận* bị hủy: hệ thống chuyển đơn đó sang **Đã hủy**, hoàn kho (BR02), hoàn lượt dùng voucher shop của đơn đó và chỉ hoàn lượt dùng voucher sàn khi tất cả các đơn trong Lượt thanh toán đều đã bị hủy (BR19). Nếu đơn đã thanh toán qua VNPay, trạng thái thanh toán chuyển sang **Cần hoàn tiền** (BR06).
3. **Chuẩn bị và giao hàng:**
   - Khi đơn hàng ở trạng thái **Đang chuẩn bị**, Người bán hoàn tất đóng gói và bàn giao vận chuyển, cập nhật trạng thái đơn sang **Đang giao**. (Nếu shop bị khóa khi đơn đang ở *Đang chuẩn bị* hoặc *Đang giao*, đơn vẫn tiếp tục được xử lý bình thường theo BR11).
4. **Hoàn thành đơn hàng:**
   - Khi đơn hàng ở trạng thái **Đang giao**, đơn chuyển sang trạng thái **Hoàn thành** khi Người mua xác nhận đã nhận hàng, **hoặc** tự động chuyển sang **Hoàn thành** khi ở trạng thái *Đang giao* quá **7 ngày** (tác vụ nền Hangfire – BR10).
   - Đối với đơn thanh toán **COD**, khi đơn chuyển sang **Hoàn thành**, trạng thái thanh toán tự động chuyển sang **Đã thanh toán** (BR17).
5. **Đánh giá sản phẩm:**
   - Sau khi đơn hàng đạt trạng thái **Hoàn thành**, Người mua được phép đánh giá từng sản phẩm trong đơn (mỗi sản phẩm trong một đơn chỉ được đánh giá một lần – BR08; thuộc nhóm tính năng Nâng cao).

### 1.4.5. Quy trình hoàn tiền thủ công
1. Đơn hàng chuyển trạng thái thanh toán sang **Cần hoàn tiền** trong hai trường hợp:
   - Đơn hàng đã thanh toán thành công qua VNPay bị hủy (do Người mua hủy, Người bán hủy, hoặc hệ thống tự hủy khi shop bị khóa – BR06).
   - VNPay xác nhận thanh toán thành công sau khi Lượt thanh toán đã bị hủy; hệ thống không khôi phục đơn, ghi nhận **Đã thanh toán** và chuyển ngay sang **Cần hoàn tiền** (BR21).
2. Quản trị viên theo dõi danh sách các đơn hàng có trạng thái thanh toán **Cần hoàn tiền** trên trang quản trị web.
3. Quản trị viên thực hiện hoàn tiền cho Người mua bên ngoài hệ thống (do không nằm trong phạm vi hoàn tiền tự động).
4. Sau khi hoàn tất giao dịch hoàn tiền bên ngoài, Quản trị viên cập nhật trạng thái thanh toán của đơn hàng trên hệ thống sang **Đã hoàn tiền**.

---

## 1.5. Trạng thái đơn hàng và trạng thái thanh toán

Để đảm bảo tính rõ ràng trong quản lý nghiệp vụ và xử lý hoàn tiền thủ công, hệ thống tách biệt **Trạng thái đơn hàng** (phản ánh tiến trình xử lý và giao nhận) với **Trạng thái thanh toán** (phản ánh tình trạng dòng tiền của đơn hàng).

### 1.5.1. Bảng trạng thái đơn hàng

*Bảng 1.2: Danh sách trạng thái đơn hàng*

| STT | Trạng thái (Tiếng Việt) | Mã trạng thái (Tiếng Anh) | Mô tả nghiệp vụ |
|---|---|---|---|
| 1 | Chờ thanh toán | `PendingPayment` | Trạng thái khởi tạo dành riêng cho đơn thanh toán VNPay khi chưa hoàn tất giao dịch. Nếu thanh toán thất bại/hủy giữa chừng, đơn vẫn ở trạng thái này để thanh toán lại trong 15 phút (BR20). Tự động hủy cả Lượt thanh toán sau 15 phút nếu chưa thanh toán (BR04, BR18). |
| 2 | Chờ xác nhận | `PendingConfirmation` | Đơn hàng đã sẵn sàng chờ Người bán xác nhận (đơn COD vào thẳng trạng thái này theo BR14; đơn VNPay chuyển sang sau khi thanh toán thành công). |
| 3 | Đang chuẩn bị | `Processing` | Người bán đã xác nhận đơn và đang tiến hành đóng gói, chuẩn bị hàng. Không còn cho phép hủy đơn. |
| 4 | Đang giao | `Shipping` | Đơn hàng đã được Người bán chuyển sang bước giao hàng cho Người mua. |
| 5 | Hoàn thành | `Completed` | Đơn hàng đã giao thành công (Người mua xác nhận đã nhận hoặc tự động chuyển sau 7 ngày ở trạng thái *Đang giao* theo BR10). Đơn COD tự chuyển trạng thái thanh toán sang *Đã thanh toán* (BR17). |
| 6 | Đã hủy | `Cancelled` | Đơn hàng bị hủy từ trạng thái *Chờ thanh toán* (hủy toàn bộ Lượt thanh toán theo BR18) hoặc *Chờ xác nhận* (hủy từng đơn). Không khôi phục đơn nếu VNPay xác nhận thanh toán muộn sau khi đã hủy (BR21). |

[HÌNH: Sơ đồ trạng thái đơn hàng]

*(Nguồn sơ đồ PlantUML: `docs/diagrams/trang-thai-don-hang.puml`)*

### 1.5.2. Bảng trạng thái thanh toán

*Bảng 1.3: Danh sách trạng thái thanh toán*

| STT | Trạng thái (Tiếng Việt) | Mã trạng thái (Tiếng Anh) | Mô tả nghiệp vụ |
|---|---|---|---|
| 1 | Chưa thanh toán | `Unpaid` | Đơn hàng chưa được thanh toán (đơn COD trước khi *Hoàn thành*, hoặc đơn VNPay chưa thanh toán thành công). |
| 2 | Đã thanh toán | `Paid` | Đơn hàng đã được thanh toán thành công (giao dịch VNPay thành công, hoặc đơn COD khi chuyển sang trạng thái *Hoàn thành* theo BR17). |
| 3 | Cần hoàn tiền | `RefundPending` | Đơn hàng đã thanh toán VNPay nhưng bị hủy sau đó (BR06), hoặc VNPay xác nhận thanh toán thành công sau khi Lượt thanh toán đã bị hủy (BR21); đang chờ Quản trị viên xử lý hoàn tiền thủ công. |
| 4 | Đã hoàn tiền | `Refunded` | Quản trị viên đã hoàn tiền ngoài hệ thống và xác nhận hoàn tất trên hệ thống. |

---

## 1.6. Quy tắc nghiệp vụ

Các quy tắc nghiệp vụ cốt lõi ràng buộc toàn bộ hoạt động của hệ thống được tổng hợp trong Bảng 1.4.

*Bảng 1.4: Danh sách quy tắc nghiệp vụ (BR01–BR23)*

| Mã | Nội dung quy tắc nghiệp vụ |
|---|---|
| **BR01** | Mỗi đơn hàng chỉ thuộc một shop; giỏ hàng gồm nhiều shop được tách thành nhiều đơn hàng tương ứng; các đơn hàng phát sinh trong cùng một lần đặt thuộc một Lượt thanh toán (Checkout). |
| **BR02** | Trừ tồn kho ngay tại thời điểm đặt hàng; hoàn lại tồn kho khi đơn hàng bị hủy. |
| **BR03** | Kiểm tra lại tồn kho tại thời điểm đặt hàng; sử dụng kiểm soát xung đột đồng thời (concurrency token) để không bán vượt tồn kho khi có nhiều người đặt cùng lúc. |
| **BR04** | Lượt thanh toán VNPay chưa được thanh toán sau 15 phút kể từ lúc tạo sẽ tự động hủy toàn bộ các đơn hàng trong lượt và hoàn lại tồn kho. |
| **BR05** | Người mua chỉ được phép tự hủy đơn hàng khi đơn đang ở trạng thái *Chờ thanh toán* hoặc *Chờ xác nhận*. |
| **BR06** | Đơn hàng đã thanh toán VNPay bị hủy (bởi bất kỳ tác nhân nào) sẽ chuyển trạng thái thanh toán sang *Cần hoàn tiền*; Quản trị viên thực hiện xử lý hoàn tiền thủ công. |
| **BR07** | Lưu cố định tên, giá sản phẩm (và thông tin phân loại) vào chi tiết đơn hàng tại thời điểm đặt hàng. |
| **BR08** | Chỉ được đánh giá sản phẩm thuộc đơn hàng ở trạng thái *Hoàn thành*; mỗi sản phẩm trong một đơn hàng chỉ được đánh giá một lần. |
| **BR09** | Mỗi đơn hàng áp dụng tối đa một voucher shop (thuộc chính shop đó); mỗi Lượt thanh toán áp dụng tối đa một voucher sàn, giảm giá trên tổng lượt và được phân bổ về các đơn hàng theo tỷ lệ giá trị. Voucher có ràng buộc giá trị đơn tối thiểu, số lượt sử dụng và thời hạn áp dụng. |
| **BR10** | Đơn hàng ở trạng thái *Đang giao* quá 7 ngày sẽ tự động chuyển sang trạng thái *Hoàn thành*. |
| **BR11** | Khi shop bị khóa: hệ thống ẩn toàn bộ sản phẩm và không cho nhận đơn mới; các đơn đang ở *Chờ thanh toán* hoặc *Chờ xác nhận* bị tự động hủy (hoàn kho; nếu đã trả VNPay thì chuyển *Cần hoàn tiền*); các đơn đang ở *Đang chuẩn bị* hoặc *Đang giao* vẫn tiếp tục được xử lý. |
| **BR12** | Người bán không được đặt mua hàng từ shop của chính mình. |
| **BR13** | Phí vận chuyển cố định do mỗi shop tự thiết lập và được tính một lần cho mỗi đơn hàng. |
| **BR14** | Đơn hàng thanh toán COD bỏ qua trạng thái *Chờ thanh toán* và đi thẳng vào trạng thái *Chờ xác nhận*. |
| **BR15** | Người bán được phép hủy đơn hàng ở trạng thái *Chờ xác nhận* và bắt buộc phải nhập lý do hủy. |
| **BR16** | Sản phẩm đã phát sinh đơn hàng không được phép xóa vĩnh viễn, chỉ được ẩn hoặc xóa mềm. |
| **BR17** | Đơn COD tự chuyển trạng thái thanh toán sang *Đã thanh toán* khi đơn chuyển sang *Hoàn thành*. |
| **BR18** | Khi các đơn của một Lượt thanh toán VNPay đang ở *Chờ thanh toán*, mọi thao tác hủy (người mua hủy, quá 15 phút, shop bị khóa) đều hủy toàn bộ Lượt thanh toán: hủy mọi đơn trong lượt và hoàn kho. |
| **BR19** | Lượt dùng voucher shop được hoàn lại khi đơn áp dụng nó bị hủy; lượt dùng voucher sàn chỉ được hoàn lại khi tất cả các đơn trong Lượt thanh toán đều bị hủy. |
| **BR20** | Thanh toán VNPay thất bại hoặc bị người mua hủy giữa chừng: các đơn vẫn ở *Chờ thanh toán*, người mua được thanh toán lại trong thời hạn 15 phút tính từ lúc tạo Lượt thanh toán. |
| **BR21** | Nếu VNPay xác nhận thanh toán thành công sau khi Lượt thanh toán đã bị hủy: không khôi phục đơn; ghi nhận *Đã thanh toán* và chuyển ngay sang *Cần hoàn tiền*. |
| **BR22** | Yêu cầu mở shop bị từ chối được gửi lại; mỗi người mua có tối đa một yêu cầu đang *Chờ duyệt*. |
| **BR23** | Khi Quản trị viên khóa tài khoản của một Người bán, shop của người đó bị khóa theo và áp dụng BR11; mở khóa tài khoản không tự động mở khóa shop, Quản trị viên mở khóa shop riêng. |

---

## 1.7. Yêu cầu chức năng

Các yêu cầu chức năng được phân nhóm theo từng tác nhân và phân mức ưu tiên gồm **Bắt buộc** và **Nâng cao**.

### 1.7.1. Người mua (Ứng dụng di động Flutter)

*Bảng 1.5: Danh sách chức năng của Người mua*

| Mã | Tên chức năng | Mô tả ngắn | Mức |
|---|---|---|---|
| **MB-01** | Đăng ký tài khoản | Tạo tài khoản người mua mới trên hệ thống (Khách vãng lai thực hiện). | Bắt buộc |
| **MB-02** | Đăng nhập | Xác thực tài khoản để truy cập các chức năng mua sắm (Khách vãng lai thực hiện). | Bắt buộc |
| **MB-03** | Đăng xuất | Kết thúc phiên đăng nhập hiện tại của người dùng. | Bắt buộc |
| **MB-04** | Quên mật khẩu | Khôi phục mật khẩu bằng mã xác thực gửi qua email. | Bắt buộc |
| **MB-05** | Đổi mật khẩu | Thay đổi mật khẩu đăng nhập khi đã xác thực. | Bắt buộc |
| **MB-06** | Xem và tìm kiếm sản phẩm | Duyệt danh sách sản phẩm, tìm kiếm theo từ khóa và lọc theo danh mục, khoảng giá (Khách vãng lai sử dụng được). | Bắt buộc |
| **MB-07** | Xem chi tiết sản phẩm và shop | Xem thông tin chi tiết, hình ảnh, phân loại, tồn kho của sản phẩm và thông tin shop bán (Khách vãng lai sử dụng được). | Bắt buộc |
| **MB-08** | Quản lý giỏ hàng | Thêm, cập nhật số lượng, xóa sản phẩm trong giỏ; giỏ hàng tự động gộp nhóm theo từng shop. | Bắt buộc |
| **MB-09** | Quản lý địa chỉ giao hàng | Thêm, sửa, xóa và chọn địa chỉ nhận hàng. | Bắt buộc |
| **MB-10** | Đặt hàng | Chọn địa chỉ, phương thức thanh toán; hệ thống tạo Lượt thanh toán, tách đơn theo shop và trừ tồn kho (BR01–BR03, BR07, BR12, BR13). | Bắt buộc |
| **MB-11** | Thanh toán COD và VNPay | Thực hiện thanh toán khi nhận hàng (COD) hoặc thanh toán trực tuyến qua cổng VNPay sandbox cho cả Lượt thanh toán (BR14, BR20, BR21). | Bắt buộc |
| **MB-12** | Xem lịch sử và trạng thái đơn hàng | Theo dõi danh sách đơn hàng đã đặt, chi tiết đơn, trạng thái đơn và trạng thái thanh toán. | Bắt buộc |
| **MB-13** | Hủy đơn hàng | Tự hủy đơn hàng khi đơn ở trạng thái *Chờ thanh toán* hoặc *Chờ xác nhận* (BR05, BR02, BR06, BR18, BR19). | Bắt buộc |
| **MB-14** | Xác nhận đã nhận hàng | Xác nhận đã nhận được hàng khi đơn ở trạng thái *Đang giao* để chuyển đơn sang *Hoàn thành* (BR10, BR17). | Bắt buộc |
| **MB-15** | Gửi yêu cầu mở shop | Đăng ký thông tin mở gian hàng để chờ Quản trị viên xét duyệt; được gửi lại nếu bị từ chối (BR22). | Bắt buộc |
| **MB-16** | Áp dụng voucher khi đặt hàng | Chọn áp dụng voucher shop và/hoặc voucher sàn hợp lệ khi thanh toán (BR09). | Nâng cao |
| **MB-17** | Đánh giá sản phẩm kèm ảnh | Gửi đánh giá kèm hình ảnh cho từng sản phẩm trong đơn đã *Hoàn thành* (BR08). | Nâng cao |
| **MB-18** | Quản lý danh sách yêu thích | Lưu và xem danh sách các sản phẩm yêu thích. | Nâng cao |
| **MB-19** | Theo dõi shop | Theo dõi hoặc hủy theo dõi các gian hàng trên sàn. | Nâng cao |
| **MB-20** | Nhận thông báo đẩy (FCM) | Nhận thông báo đẩy trên thiết bị di động qua Firebase Cloud Messaging. | Nâng cao |
| **MB-21** | Chat với người bán | Nhắn tin trực tiếp thời gian thực với người bán thông qua SignalR. | Nâng cao |

### 1.7.2. Người bán (Ứng dụng web React)

*Bảng 1.6: Danh sách chức năng của Người bán*

| Mã | Tên chức năng | Mô tả ngắn | Mức |
|---|---|---|---|
| **NB-01** | Đăng nhập | Đăng nhập vào giao diện quản trị người bán bằng tài khoản đã được cấp vai trò Người bán. | Bắt buộc |
| **NB-02** | Quên mật khẩu / Đổi mật khẩu | Khôi phục mật khẩu qua email hoặc thay đổi mật khẩu tài khoản. | Bắt buộc |
| **NB-03** | Quản lý thông tin shop | Cập nhật thông tin gian hàng, bao gồm thiết lập phí vận chuyển cố định của shop (BR13). | Bắt buộc |
| **NB-04** | Quản lý sản phẩm | Thêm, sửa, ẩn/hiện, xóa mềm sản phẩm; quản lý phân loại màu/size, giá và tồn kho riêng (BR16). | Bắt buộc |
| **NB-05** | Tải ảnh sản phẩm lên Cloudinary | Upload và quản lý hình ảnh sản phẩm lưu trữ trên Cloudinary. | Bắt buộc |
| **NB-06** | Xử lý đơn hàng | Xem danh sách đơn của shop và chuyển trạng thái theo luồng: *Chờ xác nhận* → *Đang chuẩn bị* → *Đang giao*. | Bắt buộc |
| **NB-07** | Hủy đơn hàng ở Chờ xác nhận | Hủy đơn đang ở trạng thái *Chờ xác nhận* kèm bắt buộc nhập lý do hủy (BR15, BR02, BR06, BR19). | Bắt buộc |
| **NB-08** | Tạo voucher shop | Tạo và quản lý mã giảm giá áp dụng riêng cho đơn hàng của shop (BR09). | Nâng cao |
| **NB-09** | Thống kê doanh thu | Xem báo cáo doanh thu của shop theo ngày/tháng trực quan bằng biểu đồ. | Nâng cao |
| **NB-10** | Trả lời đánh giá | Phản hồi các đánh giá của người mua trên sản phẩm của shop. | Nâng cao |
| **NB-11** | Nhận thông báo đơn mới realtime | Nhận thông báo tức thời trên web khi shop có đơn hàng mới thông qua SignalR. | Nâng cao |

### 1.7.3. Quản trị viên (Ứng dụng web React)

*Bảng 1.7: Danh sách chức năng của Quản trị viên*

| Mã | Tên chức năng | Mô tả ngắn | Mức |
|---|---|---|---|
| **AD-01** | Đăng nhập, đăng xuất, đổi mật khẩu | Xác thực đăng nhập vào trang quản trị, kết thúc phiên làm việc và thay đổi mật khẩu tài khoản Quản trị viên. | Bắt buộc |
| **AD-02** | Quản lý shop | Xem yêu cầu mở shop; duyệt hoặc từ chối (kèm lý do); khóa hoặc mở khóa shop đang hoạt động (BR11, BR18, BR19, BR22). | Bắt buộc |
| **AD-03** | Quản lý người dùng | Xem danh sách tài khoản người dùng; thực hiện khóa hoặc mở khóa tài khoản. | Bắt buộc |
| **AD-04** | Quản lý danh mục | Thêm, sửa, xóa/ẩn các danh mục sản phẩm dùng chung trên toàn sàn. | Bắt buộc |
| **AD-05** | Xem thống kê toàn sàn | Theo dõi các số liệu thống kê tổng hợp về hoạt động kinh doanh của toàn sàn. | Bắt buộc |
| **AD-06** | Xử lý đơn Cần hoàn tiền | Theo dõi danh sách đơn có trạng thái thanh toán *Cần hoàn tiền* và đánh dấu *Đã hoàn tiền* sau khi hoàn tiền thủ công ngoài hệ thống (BR06, BR21). | Bắt buộc |
| **AD-07** | Quản lý voucher toàn sàn | Tạo và quản lý mã giảm giá áp dụng cho Lượt thanh toán trên toàn sàn (BR09). | Nâng cao |
| **AD-08** | Quản lý banner trang chủ | Thêm, sửa, xóa và sắp xếp banner hiển thị trên trang chủ. | Nâng cao |
| **AD-09** | Xử lý báo cáo vi phạm | Tiếp nhận và xử lý các báo cáo vi phạm trên sàn. | Nâng cao |

### 1.7.4. Hệ thống – Tác vụ nền (Hangfire)

*Bảng 1.8: Danh sách tác vụ tự động của Hệ thống*

| Mã | Tên tác vụ | Mô tả ngắn | Mức |
|---|---|---|---|
| **HT-01** | Hủy Lượt thanh toán VNPay quá hạn | Tự động quét và hủy toàn bộ Lượt thanh toán VNPay chưa thanh toán sau 15 phút (hủy mọi đơn trong lượt), đồng thời hoàn kho và hoàn lượt dùng voucher (BR04, BR02, BR18, BR19). | Bắt buộc |
| **HT-02** | Tự hoàn thành đơn Đang giao quá hạn | Tự động chuyển các đơn ở trạng thái *Đang giao* quá 7 ngày sang trạng thái *Hoàn thành*; nếu đơn COD thì chuyển sang *Đã thanh toán* (BR10, BR17). | Bắt buộc |
| **HT-03** | Gửi email chạy ngầm | Thực thi bất đồng bộ việc gửi email (mã xác thực quên mật khẩu, thông báo hệ thống). | Bắt buộc |
| **HT-04** | Gửi thông báo đẩy FCM chạy ngầm | Thực thi bất đồng bộ việc gửi thông báo đẩy tới thiết bị di động của Người mua qua Firebase Cloud Messaging. | Nâng cao |
| **HT-05** | Tổng hợp doanh thu hằng đêm | Chạy định kỳ hằng đêm để tổng hợp dữ liệu doanh thu phục vụ thống kê. | Bắt buộc |
| **HT-06** | Vô hiệu voucher hết hạn | Tự động vô hiệu hóa các voucher shop và voucher sàn đã quá thời hạn áp dụng (đi kèm chức năng voucher). | Nâng cao |

---

## 1.8. Yêu cầu phi chức năng

Các yêu cầu phi chức năng của hệ thống được phân loại và quy định cụ thể trong Bảng 1.9.

*Bảng 1.9: Danh sách yêu cầu phi chức năng*

| STT | Nhóm yêu cầu | Mô tả yêu cầu |
|---|---|---|
| 1 | **Bảo mật – Mật khẩu** | Mật khẩu người dùng bắt buộc phải được băm (hash) trước khi lưu trữ vào cơ sở dữ liệu, không lưu dưới dạng văn bản thuần. |
| 2 | **Bảo mật – Xác thực** | Sử dụng cơ chế xác thực JWT kết hợp Refresh Token để quản lý phiên làm việc an toàn cho cả ứng dụng di động và ứng dụng web. |
| 3 | **Bảo mật – Phân quyền** | Áp dụng phân quyền theo vai trò (Người mua, Người bán, Quản trị viên) và bắt buộc kiểm tra quyền sở hữu dữ liệu (ví dụ: Người bán chỉ thao tác được sản phẩm và đơn hàng thuộc shop mình; Người mua chỉ xem và hủy được đơn của chính mình). |
| 4 | **Hiệu năng** | Thời gian phản hồi của API đạt dưới 1 giây đối với các thao tác thông thường. |
| 5 | **Hiệu năng – Phân trang** | Hỗ trợ phân trang (pagination) cho tất cả các API trả về danh sách dữ liệu (sản phẩm, đơn hàng, shop, người dùng, v.v.). |
| 6 | **Toàn vẹn dữ liệu** | Thao tác đặt hàng và trừ tồn kho phải được thực thi trong cùng một giao dịch cơ sở dữ liệu (transaction) kết hợp cơ chế kiểm soát xung đột đồng thời (concurrency token) nhằm ngăn chặn sai lệch hoặc bán vượt tồn kho (BR02, BR03). |
| 7 | **Khả năng sử dụng** | Toàn bộ giao diện người dùng (ứng dụng Flutter và trang web React) hiển thị bằng tiếng Việt, rõ ràng và thống nhất thuật ngữ. |
| 8 | **Triển khai** | Hệ thống được đóng gói và có thể khởi chạy đồng bộ bằng Docker Compose. |

---

## 1.9. Thuật ngữ

*Bảng 1.10: Bảng thuật ngữ sử dụng trong báo cáo và mã nguồn*

| Thuật ngữ tiếng Việt | Tên tiếng Anh (dùng trong code) | Định nghĩa |
|---|---|---|
| Người mua | `Buyer` | Vai trò trong hệ thống phân quyền dành cho người dùng thực hiện mua sắm, đặt hàng và gửi yêu cầu mở shop. |
| Người bán | `Seller` | Vai trò trong hệ thống phân quyền dành cho người mua đã được duyệt mở shop để quản lý gian hàng, sản phẩm và đơn hàng. |
| Quản trị viên | `Admin` | Vai trò trong hệ thống phân quyền dành cho người quản trị và vận hành toàn sàn. |
| Sàn TMĐT đa người bán | `MultiVendorMarketplace` | Nền tảng thương mại điện tử cho phép nhiều người bán độc lập cùng mở gian hàng và bán sản phẩm cho người mua. |
| Gian hàng / Shop | `Shop` | Cửa hàng trực tuyến thuộc sở hữu của một Người bán sau khi được Quản trị viên duyệt. |
| Phân loại sản phẩm | `ProductVariant` | Biến thể cụ thể của một sản phẩm theo thuộc tính (màu sắc, kích cỡ) có giá bán và tồn kho riêng. |
| Giỏ hàng | `Cart` | Nơi lưu tạm các sản phẩm Người mua dự định mua, được nhóm theo từng gian hàng. |
| Lượt thanh toán | `Checkout` | Một lần đặt hàng của Người mua; có thể chứa nhiều Đơn hàng thuộc nhiều shop khác nhau nhưng dùng chung một giao dịch thanh toán VNPay và tối đa một voucher sàn. |
| Đơn hàng | `Order` | Đơn mua hàng thuộc về duy nhất một shop, được tách ra từ một Lượt thanh toán. |
| Chi tiết đơn hàng | `OrderItem` | Từng dòng sản phẩm (kèm tên, giá, phân loại tại thời điểm đặt và số lượng) nằm trong một Đơn hàng. |
| Trạng thái đơn hàng | `OrderStatus` | Trạng thái phản ánh tiến trình xử lý và giao nhận của đơn hàng (`PendingPayment`, `PendingConfirmation`, `Processing`, `Shipping`, `Completed`, `Cancelled`). |
| Trạng thái thanh toán | `PaymentStatus` | Trạng thái phản ánh tình trạng thanh toán/hoàn tiền của đơn hàng, tách biệt với trạng thái đơn (`Unpaid`, `Paid`, `RefundPending`, `Refunded`). |
| Thanh toán khi nhận hàng | `COD` | Phương thức thanh toán bằng tiền mặt khi người mua nhận được hàng (`Cash on Delivery`). |
| Voucher shop | `ShopVoucher` | Mã giảm giá do Người bán tạo, áp dụng cho một đơn hàng thuộc chính shop đó. |
| Voucher sàn | `PlatformVoucher` | Mã giảm giá do Quản trị viên tạo, áp dụng cho toàn bộ Lượt thanh toán và phân bổ giá trị giảm về các đơn theo tỷ lệ giá trị. |
| Kiểm soát xung đột | `ConcurrencyToken` | Cơ chế khóa lạc quan giúp phát hiện ghi đè đồng thời trên cùng bản ghi tồn kho, tránh bán vượt số lượng còn lại. |
| Xóa mềm | `SoftDelete` | Đánh dấu bản ghi đã bị xóa thay vì xóa vật lý khỏi cơ sở dữ liệu nhằm bảo toàn lịch sử đơn hàng. |
| Hoàn tiền thủ công | `ManualRefund` | Quy trình Quản trị viên thực hiện hoàn tiền cho đơn VNPay bị hủy bên ngoài hệ thống rồi cập nhật trạng thái sang `Refunded`. |