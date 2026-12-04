# NHẬT KÝ DỰ ÁN – ĐỒ ÁN TỐT NGHIỆP

> Dành cho AI đọc tài liệu này: Đây là tài liệu bàn giao của một dự án đang thực hiện. Hãy đọc kỹ toàn bộ, xác nhận lại tóm tắt tình hình với người dùng, rồi tiếp tục từ mục "BƯỚC TIẾP THEO". Không thay đổi các quyết định đã chốt trừ khi người dùng yêu cầu.

## 1. Thông tin chung
- Đề tài: Xây dựng sàn thương mại điện tử đa người bán (Multi-vendor E-commerce).
- Sinh viên làm một mình; chuyên ngành lập trình web - app.
- Thời gian dự kiến: khoảng 3,5–4 tháng (bắt đầu cuối tháng 11/2026), có thể kéo dài.
- Mục tiêu kép: bảo vệ đồ án tốt nghiệp và dùng làm portfolio xin việc, nên ưu tiên tính thực tế, sát với dự án doanh nghiệp.
- Trình độ: React mới biết sơ; Flutter từng học nhưng đã lâu không dùng; cần thời gian ôn lại.

## 2. Cách làm việc
- Claude: đề xuất ý tưởng cho mỗi bước để người dùng duyệt, viết prompt cho Gemini, rà soát kết quả Gemini làm ra.
- Gemini: thực hiện viết tài liệu, vẽ sơ đồ (mã PlantUML), cập nhật nhật ký này sau mỗi bước.
- Người dùng: duyệt ý tưởng, chuyển prompt sang Gemini, đem kết quả về cho Claude rà soát.
- Sơ đồ viết bằng PlantUML, xuất ảnh qua plantuml.com hoặc draw.io.

## 3. Quy trình bắt buộc (theo hướng dẫn của trường)
1. Phân tích nghiệp vụ
2. Thiết kế hệ thống
3. Sơ đồ Use case (kèm đặc tả)
4. Activity diagram
5. Code design (Class diagram)
6. Sequence diagram
7. Thiết kế CSDL (ERD và chi tiết các bảng)
8. Xây dựng hệ thống (code)
9. Kiểm thử, triển khai, hoàn thiện báo cáo

## 4. Công nghệ đã chốt
- Backend: ASP.NET Core 10 Web API (.NET 8 đã hết hỗ trợ từ 10/11/2026), EF Core, Clean Architecture + CQRS.
- Database: SQL Server.
- Web (người bán, admin): React + TypeScript, Vite, Ant Design, React Router, Axios, TanStack Query.
- App (người mua): Flutter, Riverpod, Dio, go_router.
- Tác vụ nền: Hangfire (dùng chung SQL Server).
- Lưu ảnh: Cloudinary (chọn thay Firebase Storage vì Firebase Storage bắt buộc gói Blaze có liên kết thẻ thanh toán).
- Thông báo đẩy: Firebase Cloud Messaging. Realtime trên web: SignalR. Email: SMTP Gmail.
- Thanh toán: COD và VNPay sandbox.
- Swagger, Docker Compose.

## 5. Kết quả Bước 1 – Phân tích nghiệp vụ (ĐÃ CHỐT)
Tác nhân: Khách vãng lai, Người mua, Người bán (người mua được duyệt mở shop; một tài khoản có thể vừa mua vừa bán), Quản trị viên. Tác nhân hệ thống: Hangfire, VNPay, Cloudinary, FCM.

Ngoài phạm vi: tích hợp đơn vị vận chuyển thật, hoàn tiền tự động, đổi trả hàng, hoa hồng người bán, ví điện tử.

Quy trình chính:
- Mở shop: người mua gửi yêu cầu → Chờ duyệt → Admin duyệt/từ chối (kèm lý do) → được cấp vai trò Người bán.
- Đăng sản phẩm: chọn danh mục, upload ảnh, khai báo phân loại (màu/size) với giá và tồn kho riêng.
- Mua hàng: giỏ nhiều shop → chọn địa chỉ, voucher, thanh toán → tách mỗi shop một đơn, trừ kho → VNPay hoặc COD → người bán xác nhận, chuẩn bị, giao → người mua xác nhận nhận hàng (hoặc tự hoàn thành sau 7 ngày) → được đánh giá.

Trạng thái đơn: Chờ thanh toán → Chờ xác nhận → Đang chuẩn bị → Đang giao → Hoàn thành; từ Chờ thanh toán/Chờ xác nhận có thể sang Đã hủy.

Quy tắc nghiệp vụ:
BR01 Mỗi đơn một shop, giỏ nhiều shop tách nhiều đơn. BR02 Trừ kho khi đặt, hoàn kho khi hủy. BR03 Kiểm tra lại tồn kho lúc đặt. BR04 Đơn VNPay chưa thanh toán sau 15 phút tự hủy. BR05 Người mua chỉ tự hủy ở Chờ thanh toán/Chờ xác nhận. BR06 Đơn đã trả VNPay bị hủy đánh dấu "Cần hoàn tiền", admin xử lý thủ công. BR07 Lưu tên, giá sản phẩm vào chi tiết đơn lúc đặt. BR08 Chỉ đánh giá sản phẩm trong đơn hoàn thành, mỗi sản phẩm/đơn một lần. BR09 Tối đa một voucher shop + một voucher sàn mỗi đơn; voucher có đơn tối thiểu, số lượt, thời hạn. BR10 Đơn Đang giao quá 7 ngày tự Hoàn thành. BR11 Shop bị khóa thì ẩn sản phẩm, không nhận đơn mới. BR12 Người bán không mua hàng shop mình. BR13 Phí ship cố định do shop tự đặt.

Chức năng chia hai mức: Bắt buộc (làm trước) và Nâng cao (làm nếu còn thời gian: đánh giá kèm ảnh, yêu thích, theo dõi shop, chat, voucher, biểu đồ thống kê, banner, báo cáo vi phạm).

Yêu cầu phi chức năng: băm mật khẩu, JWT + Refresh Token, phân quyền theo vai trò, API dưới 1 giây, phân trang, đặt hàng và trừ kho trong một transaction, giao diện tiếng Việt, chạy bằng Docker Compose.

### 5.1. Danh sách chức năng chi tiết (ĐÃ CHỐT)
Người mua (app Flutter):
- Bắt buộc: đăng ký/đăng nhập; xem, tìm kiếm sản phẩm (lọc theo danh mục, giá); xem chi tiết sản phẩm và shop; giỏ hàng gộp theo shop; đặt hàng; quản lý địa chỉ giao hàng; thanh toán COD và VNPay; xem lịch sử, trạng thái đơn; hủy đơn khi được phép; gửi yêu cầu mở shop.
- Nâng cao: đánh giá kèm ảnh; danh sách yêu thích; theo dõi shop; nhận thông báo đẩy FCM; chat với người bán (SignalR).

Người bán (web React):
- Bắt buộc: quản lý thông tin shop (gồm phí ship cố định); quản lý sản phẩm có phân loại màu/size và tồn kho; upload ảnh lên Cloudinary; xử lý đơn (xác nhận → đang chuẩn bị → đang giao).
- Nâng cao: tạo voucher shop; thống kê doanh thu theo ngày/tháng bằng biểu đồ; trả lời đánh giá; nhận thông báo đơn mới realtime.

Admin (web React):
- Bắt buộc: duyệt/từ chối/khóa shop; quản lý người dùng; quản lý danh mục; xem thống kê toàn sàn; xử lý đơn "Cần hoàn tiền".
- Nâng cao: voucher toàn sàn; quản lý banner trang chủ; xử lý báo cáo vi phạm.

Tác vụ tự động (Hangfire): hủy đơn VNPay quá 15 phút và hoàn kho; vô hiệu voucher hết hạn; tự hoàn thành đơn đang giao quá 7 ngày; gửi email và FCM chạy ngầm; tổng hợp doanh thu hằng đêm.

### 5.2. Lộ trình dự kiến
Tuần 1–2 ôn React/Flutter + làm tài liệu phân tích thiết kế; tuần 3–7 backend API; tuần 8–10 web React; tuần 11–13 app Flutter; tuần 14–15 tích hợp VNPay, Hangfire, FCM, Docker, deploy; tuần 16+ chức năng nâng cao, báo cáo, chuẩn bị demo. Code đưa lên GitHub từ đầu, commit đều đặn.

## 6. Bước 2 – Thiết kế hệ thống (ĐÃ CHỐT Ý TƯỞNG, CHƯA GIAO GEMINI THỰC HIỆN)
- Kiến trúc Client-Server: Web React và App Flutter gọi một Web API duy nhất qua HTTPS/JSON; API kết nối SQL Server; Hangfire chạy trong API; gọi ra Cloudinary, VNPay, FCM, SMTP; SignalR cho thông báo realtime trên web.
- Clean Architecture 4 project: Domain, Application, Infrastructure, WebAPI.
- CQRS mức vừa phải: chung một CSDL; Command đi qua entity + repository, chạy trong transaction; Query dùng EF Core AsNoTracking + projection ra DTO. Điều phối bằng thư viện Mediator (martinothamar, MIT) thay cho MediatR vì MediatR chuyển sang giấy phép thương mại từ v13 (7/2025). Pipeline behavior cho validation (FluentValidation), logging, transaction. Mapping bằng Mapster. Controller mỏng.
- Lý do chọn CQRS thay Service + Repository: phổ biến trong dự án .NET doanh nghiệp, phù hợp mục tiêu portfolio, tỷ lệ đọc/ghi của sàn TMĐT chênh lệch lớn.
- Bảo mật: access token 15 phút, refresh token 7 ngày lưu CSDL, thu hồi được; vai trò Buyer, Seller, Admin; kiểm tra quyền sở hữu dữ liệu.
- API: RESTful, /api/v1, phản hồi {success, message, data, errors}, phân trang {page, pageSize, totalCount}, mã lỗi 400/401/403/404/409.
- Triển khai: Docker Compose 3 container sqlserver, api, web (Nginx). Flutter build APK riêng.
- Sản phẩm cần Gemini làm: (2.1) văn bản chương Thiết kế hệ thống; (2.2) sơ đồ kiến trúc tổng thể; (2.3) sơ đồ Clean Architecture + cây thư mục, Application chia theo tính năng có Commands/Queries; (2.4) sơ đồ triển khai.

### 6.1. Kết quả Bước 2 – Thiết kế hệ thống
- **Sản phẩm đã tạo:** Văn bản Chương 2 (Thiết kế hệ thống gồm các mục 2.1–2.6 kèm bảng so sánh công nghệ/CQRS, ví dụ JSON API và minh họa luồng `PlaceOrderCommand`); mã PlantUML cho sơ đồ kiến trúc tổng thể; mã PlantUML cho sơ đồ Clean Architecture kết hợp CQRS kèm cây thư mục solution chi tiết (minh họa đầy đủ cấp file cho tính năng `Orders`); mã PlantUML cho sơ đồ triển khai Docker Compose.
- **Quyết định quan trọng:** Chuỗi pipeline qua `Mediator` được chuẩn hóa theo thứ tự `LoggingBehavior -> ValidationBehavior -> TransactionBehavior -> Handler`; mapping dùng `Mapster`; Nginx trên container `web` phục vụ SPA và reverse proxy các tuyến `/api/` và `/hubs/`.
- **Điểm sửa so với đề xuất ban đầu:** Bổ sung chi tiết tường minh luồng 7 bước của `PlaceOrderCommand` và cấu hình reverse proxy `/api/` và `/hubs/` trên Nginx trong mô hình triển khai; các vị trí hình minh họa trong báo cáo được đánh dấu `[HÌNH: ...]` để chèn sơ đồ PlantUML sau khi xuất ảnh.

## 7. Tiến độ
- [x] Bước 1 – Phân tích nghiệp vụ
- [x] Bước 2 – Thiết kế hệ thống
- [ ] Bước 3 – Use case
- [ ] Bước 4 – Activity diagram
- [ ] Bước 5 – Class diagram
- [ ] Bước 6 – Sequence diagram
- [ ] Bước 7 – Thiết kế CSDL
- [ ] Bước 8 – Xây dựng hệ thống
- [ ] Bước 9 – Kiểm thử, triển khai, hoàn thiện báo cáo

## 8. Bước tiếp theo
- Người dùng đem kết quả Bước 2 sang Claude rà soát.
- Chuyển sang Bước 3 – Sơ đồ Use case (kèm đặc tả): đề xuất danh sách use case theo tác nhân và nhóm chức năng, vẽ sơ đồ use case tổng quát, sơ đồ use case phân rã và viết bảng đặc tả use case.

## 9. Ghi chú, vấn đề tồn đọng
- (trống)