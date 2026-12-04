# NHẬT KÝ QUYẾT ĐỊNH
Trạng thái: Đề xuất / Đã chốt / Đã thay thế (ghi rõ bởi quyết định nào)

| # | Ngày | Quyết định | Lý do | Phương án đã loại | Trạng thái |
|---|------|-----------|-------|-------------------|-----------|
| D01 | | Dùng .NET 10 | .NET 8 hết hỗ trợ 10/11/2026 | .NET 8 | Đã chốt (05/12/2026, theo D04)|
| D02 | | Cloudinary lưu ảnh | Firebase Storage bắt buộc gói Blaze có thẻ thanh toán | Firebase Storage | Đã chốt (05/12/2026, theo D04)|
| D03 | | Thư viện Mediator (martinothamar) | MediatR thu phí từ v13 | MediatR | Đã chốt (05/12/2026, theo D04)|
| D04 | 04/12/2026 | Giữ nguyên phạm vi và công nghệ (phương án A) | Ưu tiên đồ án đầy đủ, giá trị portfolio cao | B: thu gọn lõi; C: bỏ Flutter | Đã chốt |
| D05 | 04/12/2026 | (Sửa) Mốc tuần 7: nếu trễ thì chuyển FCM, SignalR, email THÔNG BÁO sang Nâng cao; email mã quên mật khẩu luôn Bắt buộc | Quên mật khẩu phụ thuộc email | — | Đã chốt |
| D06 | 04/12/2026 | Bổ sung 7 điểm nghiệp vụ: Lượt thanh toán, phân bổ voucher sàn, COD bỏ qua Chờ thanh toán, người bán được hủy đơn, xử lý đơn khi khóa shop, chức năng tài khoản, chống bán vượt tồn kho + xóa mềm sản phẩm | Lấp chỗ mơ hồ trước khi vẽ sơ đồ và thiết kế CSDL | Giữ nguyên phân tích cũ | Đã chốt |
| D07 | 04/12/2026 | "Áp dụng voucher khi đặt hàng" chuyển sang Nâng cao | Khớp với việc tạo voucher thuộc Nâng cao | Giữ ở Bắt buộc | Đã chốt |
| D08 | 04/12/2026 | Bổ sung BR17–BR22 và chức năng Xác nhận đã nhận hàng | Lấp lỗ hổng phát hiện khi soạn Chương 1 | — | Đã chốt |
| D09 | 05/12/2026 | Bổ sung BR23: khóa tài khoản Người bán thì shop bị khóa theo, áp dụng BR11; mở khóa tài khoản không tự mở khóa shop, Admin mở khóa shop riêng | Lấp lỗ hổng AD-03 chưa quy định xử lý shop/đơn khi khóa tài khoản người bán | Chỉ chặn đăng nhập, giữ shop hoạt động | Đã chốt |
| D10 | 05/12/2026 | Upload ảnh phương án B: API cấp chữ ký (signed upload), client upload thẳng lên Cloudinary, sau đó gửi public_id về API | Giảm tải API, sát cách làm doanh nghiệp | A: client gửi ảnh qua API | Đã chốt |
| D11 | 05/12/2026 | Ghi log bằng Serilog (Console + File xoay vòng theo ngày, giữ 14 ngày), CorrelationId, Hangfire Dashboard chỉ Admin, endpoint /health | Theo dõi lỗi khi chạy Docker và khi demo | Chỉ dùng ILogger mặc định; Seq (thêm container) | Đã chốt |
| D12 | 05/12/2026 | Ý tưởng Bước 2: chuyển trạng thái đơn bằng method trong entity Order; CheckoutCancellationService dùng chung cho BR18/BR19; rowversion trên ProductVariant + thử lại tối đa 3 lần rồi trả 409; Hangfire quét Checkout quá hạn mỗi phút (idempotent); IPN VNPay là nguồn sự thật duy nhất; lưu UTC hiển thị UTC+7; refresh token xoay vòng, lưu dạng băm; kiểm tra khóa tài khoản/shop mỗi request; INotificationService chung cho SignalR/FCM/email; quy ước code theo tính năng | Gom logic nghiệp vụ một chỗ, an toàn đồng thời, dễ cắt tính năng theo D05 | — | Đã chốt |
| D13 | 05/12/2026 | Làm lại Bước 2, không dùng kết quả Bước 2 trong nhat-ky-cu.md | Kết quả cũ làm trước khi có Checkout, BR14–BR22 | Sửa bản cũ | Đã chốt |
| D14 | 05/12/2026 | (Sửa một phần D12) Đổi CheckoutCancellationService thành OrderCancellationService gồm CancelCheckout (BR18) và CancelOrder (BR02, BR06, BR15, BR19); mọi nguồn hủy (người mua, người bán, Hangfire, khóa shop/tài khoản) đều đi qua service này | Hủy từng đơn ở Chờ xác nhận cũng có 3 nguồn, tránh lặp logic hoàn kho/voucher | Mỗi handler tự xử lý | Đã chốt |
| D15 | 05/12/2026 | Endpoint IPN VNPay là ngoại lệ của định dạng phản hồi chung: trả {RspCode, Message} theo đặc tả VNPay, AllowAnonymous, kiểm tra chữ ký trong handler/IVnPayService | VNPay chỉ hiểu định dạng phản hồi của mình | Dùng ApiResponse + ValidationBehavior | Đã chốt |