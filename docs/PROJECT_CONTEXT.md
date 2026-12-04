# PROJECT CONTEXT – Sàn TMĐT đa người bán (Đồ án tốt nghiệp)

## 1. Tổng quan
- Đề tài: Xây dựng sàn thương mại điện tử đa người bán (Multi-vendor E-commerce).
- Sinh viên làm một mình. Bắt đầu cuối 11/2026, dự kiến 3,5–4 tháng.
- Mục tiêu: bảo vệ đồ án + portfolio xin việc → ưu tiên thực tế, sát doanh nghiệp.
- Trình độ: React mới biết sơ; Flutter đã lâu không dùng.

## 2. Quy trình bắt buộc của trường
1. Phân tích nghiệp vụ 2. Thiết kế hệ thống 3. Use case (kèm đặc tả)
4. Activity diagram 5. Class diagram 6. Sequence diagram
7. Thiết kế CSDL 8. Xây dựng hệ thống 9. Kiểm thử, triển khai, báo cáo

## 3. Công nghệ
- Backend: ASP.NET Core 10 Web API, EF Core, SQL Server
- Web (người bán, admin): React + TypeScript, Vite, Ant Design
- App (người mua): Flutter
- Tích hợp: Cloudinary, VNPay sandbox, FCM, SignalR, Hangfire, SMTP Gmail
- Triển khai: Docker Compose

## 4. Quy ước làm việc
- Sơ đồ: PlantUML, lưu tại docs/diagrams/*.puml
- Báo cáo: Markdown tại docs/report/, chuyển Word ở cuối dự án
- Ngôn ngữ báo cáo và giao diện: tiếng Việt
- Quy ước code:
  - Backend (.NET): tổ chức Application theo tính năng tại `Features/<TínhNăng>/Commands/<TênCommand>/` (`<Tên>Command.cs`, `<Tên>CommandHandler.cs`, `<Tên>CommandValidator.cs`) và `Features/<TínhNăng>/Queries/<TênQuery>/`; dùng `PascalCase` cho class/method/property, `camelCase` cho biến cục bộ, hậu tố `Async` cho method bất đồng bộ, tiền tố `I` cho interface.
  - Web React: tổ chức tại `src/features/<tính-năng>/` (`api`, `components`, `pages`, `hooks`, `types`); dùng TanStack Query, Axios, React Router.
  - App Flutter: tổ chức tại `lib/features/<tính_năng>/{data,domain,presentation}`; dùng Riverpod, Dio, go_router.
  - Git: Conventional Commits; branch theo bước; tag `buoc-N-xong` khi hoàn tất mỗi bước.

## 5. Thuật ngữ
| Thuật ngữ tiếng Việt | Tên tiếng Anh (dùng trong code) | Định nghĩa ngắn |
|---|---|---|
| Người mua | `Buyer` | Vai trò phân quyền dành cho người dùng mua sắm, đặt hàng và gửi yêu cầu mở shop. |
| Người bán | `Seller` | Vai trò phân quyền dành cho người mua đã được duyệt mở shop để quản lý gian hàng, sản phẩm và đơn hàng. |
| Quản trị viên | `Admin` | Vai trò phân quyền dành cho người quản trị và vận hành toàn sàn. |
| Sàn TMĐT đa người bán | `MultiVendorMarketplace` | Nền tảng cho phép nhiều người bán độc lập mở shop và bán hàng trên cùng hệ thống. |
| Gian hàng / Shop | `Shop` | Cửa hàng của một Người bán sau khi được Admin duyệt. |
| Phân loại sản phẩm | `ProductVariant` | Biến thể theo màu/size của sản phẩm, có giá và tồn kho riêng. |
| Giỏ hàng | `Cart` | Danh sách sản phẩm dự định mua, gộp nhóm theo từng shop. |
| Lượt thanh toán | `Checkout` | Một lần đặt hàng; chứa 1 hoặc nhiều Order (theo shop), dùng chung 1 giao dịch VNPay và tối đa 1 voucher sàn. |
| Đơn hàng | `Order` | Đơn thuộc duy nhất 1 shop, tách ra từ 1 Checkout. |
| Chi tiết đơn hàng | `OrderItem` | Dòng sản phẩm trong đơn, lưu cố định tên/giá/phân loại tại thời điểm đặt. |
| Trạng thái đơn hàng | `OrderStatus` | `PendingPayment`, `PendingConfirmation`, `Processing`, `Shipping`, `Completed`, `Cancelled`. |
| Trạng thái thanh toán | `PaymentStatus` | Tách riêng khỏi trạng thái đơn: `Unpaid`, `Paid`, `RefundPending`, `Refunded`. |
| Thanh toán khi nhận hàng | `COD` | Trả tiền mặt khi nhận hàng; bỏ qua `PendingPayment`; tự chuyển `Paid` khi `Completed`. |
| Voucher shop | `ShopVoucher` | Mã giảm giá của riêng một shop, áp dụng tối đa 1 mã/đơn. |
| Voucher sàn | `PlatformVoucher` | Mã giảm giá toàn sàn, áp dụng tối đa 1 mã/Checkout, phân bổ theo tỷ lệ giá trị đơn. |
| Kiểm soát xung đột | `ConcurrencyToken` | Cơ chế chống ghi đè đồng thời khi trừ tồn kho để tránh bán vượt tồn kho. |
| Xóa mềm | `SoftDelete` | Đánh dấu đã xóa thay vì xóa vật lý (áp dụng cho sản phẩm đã phát sinh đơn). |
| Hoàn tiền thủ công | `ManualRefund` | Admin hoàn tiền ngoài hệ thống cho đơn VNPay bị hủy rồi đánh dấu `Refunded`. |

## 6. Cách làm việc với AI
- Claude: đề xuất ý tưởng cho từng bước để người dùng duyệt; viết prompt cho Gemini; rà soát kết quả Gemini (đối chiếu với tài liệu đã chốt, liệt kê lỗi, đề xuất sửa).
- Gemini: thực hiện viết tài liệu, sơ đồ PlantUML, sau này viết code. Dùng skill /do-an-tmdt (file ai/skills/do-an-tmdt/SKILL.md). Không tự sửa tài liệu, chỉ đề xuất đoạn cập nhật.
- Người dùng: duyệt đề xuất, chuyển prompt sang Gemini, đem kết quả về Claude rà soát, tự cập nhật file và commit.
- Gemini KHÔNG đọc được repo import (giới hạn hiện tại) → luôn đính kèm trực tiếp các file .md cần thiết. Memory của Gemini đã tắt.
- Prompt cho Gemini phải tự chứa đủ nội dung đã chốt cần dùng, không dựa vào trí nhớ chat cũ.
- Mỗi điểm nghiệp vụ mới phát sinh phải được người dùng duyệt, rồi ghi vào DECISIONS.md trước khi đưa vào tài liệu.
- Quy ước Git: Conventional Commits; branch theo bước; tag "buoc-N-xong" khi hoàn tất mỗi bước.