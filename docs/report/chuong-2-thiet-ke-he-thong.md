# CHƯƠNG 2: THIẾT KẾ HỆ THỐNG

## 2.1. Kiến trúc tổng thể

Hệ thống sàn thương mại điện tử đa người bán được thiết kế theo mô hình **Client–Server** tập trung, tách biệt rõ ràng giữa các ứng dụng khách (Client) và máy chủ dịch vụ (Backend API) nhằm đáp ứng yêu cầu đa nền tảng cho từng nhóm tác nhân:

- **Tầng Client:**
  - **Ứng dụng di động (Flutter):** Phục vụ **Khách vãng lai** và **Người mua** với các nghiệp vụ duyệt sản phẩm, giỏ hàng, đặt hàng, thanh toán, theo dõi/hủy đơn, quản lý tài khoản và các tính năng nâng cao (đánh giá, yêu thích, theo dõi shop, nhận thông báo đẩy, chat).
  - **Ứng dụng web (React + TypeScript + Vite + Ant Design):** Phục vụ **Người bán** (quản lý gian hàng, sản phẩm, xử lý đơn hàng, thống kê) và **Quản trị viên** (duyệt/khóa shop, quản lý người dùng, danh mục, xử lý hoàn tiền thủ công, thống kê toàn sàn).
- **Tầng Backend API:** Cả hai ứng dụng Client cùng giao tiếp với **một** hệ thống **ASP.NET Core 10 Web API** duy nhất qua giao thức HTTPS với định dạng dữ liệu JSON, sử dụng tiền tố phiên bản `/api/v1`.
  - **Hangfire** được tích hợp chạy trong cùng tiến trình API để xử lý các tác vụ nền (hủy Lượt thanh toán quá hạn, tự hoàn thành đơn, gửi email/FCM chạy ngầm, tổng hợp doanh thu, vô hiệu voucher hết hạn) và lưu trữ trạng thái công việc (job) trực tiếp trong cùng cơ sở dữ liệu SQL Server.
  - **SignalR** cung cấp hub thời gian thực tại đường dẫn `/hubs/notifications` phục vụ ứng dụng web React (thuộc nhóm tính năng Nâng cao).
  - Các kênh gửi thông báo (SignalR cho web, FCM cho ứng dụng di động, email qua Hangfire) được trừu tượng hóa phía sau một interface chung là `INotificationService`. Thiết kế này giúp tách biệt tầng nghiệp vụ khỏi cơ chế truyền tải, cho phép tắt hoặc trì hoãn FCM và SignalR theo mốc kiểm tra tiến độ (D05) mà không cần thay đổi mã nguồn xử lý nghiệp vụ.
- **Tầng Dữ liệu:** Sử dụng **SQL Server** làm hệ quản trị cơ sở dữ liệu quan hệ duy nhất, truy cập thông qua **EF Core**.
- **Các dịch vụ bên ngoài:**
  - **Cloudinary:** Lưu trữ và phân phối hình ảnh (ảnh sản phẩm, ảnh đánh giá).
  - **VNPay sandbox:** Cổng thanh toán trực tuyến cho Lượt thanh toán (`Checkout`), xác nhận kết quả thanh toán qua cơ chế IPN callback.
  - **FCM (Firebase Cloud Messaging):** Gửi thông báo đẩy tới ứng dụng Flutter (Nâng cao).
  - **SMTP Gmail:** Gửi email hệ thống (mã xác thực quên mật khẩu và email thông báo).

[HÌNH: Sơ đồ kiến trúc tổng thể]

*(Nguồn sơ đồ PlantUML: `docs/diagrams/kien-truc-tong-the.puml`)*

---

## 2.2. Công nghệ sử dụng

Danh sách công nghệ và thư viện được lựa chọn cho từng thành phần của hệ thống được tổng hợp trong Bảng 2.1.

*Bảng 2.1: Tổng hợp công nghệ sử dụng trong hệ thống*

| Thành phần | Công nghệ / Thư viện | Lý do chọn |
|---|---|---|
| **Backend API** | ASP.NET Core 10 Web API | Chọn **.NET 10** thay cho **.NET 8** do .NET 8 kết thúc vòng đời hỗ trợ vào ngày 10/11/2026 (D01); .NET 10 là bản LTS mới, hiệu năng cao, hỗ trợ dài hạn và phù hợp tiêu chuẩn doanh nghiệp. |
| **Truy cập dữ liệu & CSDL** | Entity Framework Core (EF Core), SQL Server | Hỗ trợ ánh xạ đối tượng–quan hệ mạnh mẽ, hỗ trợ migration, quản lý transaction và kiểm soát xung đột đồng thời (`rowversion`) trực tiếp với SQL Server. |
| **Điều phối CQRS** | Mediator (`martinothamar`, giấy phép MIT) | Chọn **Mediator (martinothamar)** thay cho **MediatR** do MediatR chuyển sang mô hình thu phí từ phiên bản v13 (D03); thư viện sử dụng source generator nên hiệu năng cao và miễn phí mã nguồn mở. |
| **Kiểm tra dữ liệu & Ánh xạ** | FluentValidation, Mapster | FluentValidation tách biệt quy tắc kiểm tra dữ liệu đầu vào khỏi handler; Mapster hỗ trợ ánh xạ giữa entity và DTO nhanh gọn, cấu hình đơn giản. |
| **Tác vụ nền** | Hangfire | Hỗ trợ tốt cả tác vụ định kỳ (recurring job) và tác vụ chạy ngay (fire-and-forget), lưu trạng thái bền vững trong SQL Server và có sẵn trang quản trị giám sát. |
| **Thời gian thực** | SignalR | Tích hợp sẵn trong hệ sinh thái ASP.NET Core, hỗ trợ WebSocket để đẩy thông báo đơn mới và chat thời gian thực (Nâng cao). |
| **Ghi log & Tài liệu API** | Serilog, Swagger | Serilog hỗ trợ ghi log có cấu trúc ra Console và File xoay vòng theo ngày; Swagger sinh tài liệu API trực quan và cho phép kiểm thử nhanh kèm JWT. |
| **Ứng dụng Web (Người bán, Admin)** | React, TypeScript, Vite, Ant Design, TanStack Query, Axios, React Router | Ant Design cung cấp sẵn bộ thành phần giao diện quản trị (bảng, biểu mẫu, lọc, phân trang) giúp tăng tốc phát triển; TypeScript đảm bảo an toàn kiểu; TanStack Query quản lý trạng thái gọi API và cache hiệu quả. |
| **Ứng dụng Di động (Người mua)** | Flutter, Riverpod, Dio, go_router | Xây dựng ứng dụng di động đa nền tảng với giao diện mượt mà; Riverpod quản lý trạng thái rõ ràng; Dio hỗ trợ interceptor cho JWT/Refresh Token; go_router quản lý điều hướng hiện đại. |
| **Lưu trữ hình ảnh** | Cloudinary (SDK Cloudinary) | Chọn **Cloudinary** thay cho **Firebase Storage** do Firebase Storage yêu cầu nâng cấp gói Blaze có gắn thẻ thanh toán (D02); Cloudinary có gói miễn phí phù hợp đồ án và hỗ trợ cơ chế signed upload. |
| **Thanh toán trực tuyến** | VNPay sandbox | Cổng thanh toán phổ biến tại Việt Nam, cung cấp môi trường sandbox đầy đủ quy trình tạo URL thanh toán, Return URL và IPN callback. |
| **Thông báo & Email** | FCM (SDK FCM), SMTP Gmail (client SMTP) | FCM là giải pháp chuẩn để gửi thông báo đẩy tới ứng dụng Flutter (Nâng cao); SMTP Gmail dễ cấu hình để gửi email mã xác thực quên mật khẩu và thông báo. |
| **Triển khai** | Docker Compose, Nginx | Đóng gói đồng bộ toàn bộ môi trường (SQL Server, API, Web/Nginx), dễ tái lập và triển khai chỉ với một lệnh. |

---

## 2.3. Kiến trúc Backend

### 2.3.1. Clean Architecture và CQRS

Backend được tổ chức theo **Clean Architecture** gồm 4 project với chiều phụ thuộc hướng vào lõi nghiệp vụ:
- **Domain:** Chứa các thực thể (`Entity`), kiểu liệt kê (enum) (`OrderStatus`, `PaymentStatus`…), sự kiện miền (`DomainEvent`), ngoại lệ nghiệp vụ (`DomainException`) và dịch vụ miền (`OrderCancellationService`). Project này **không phụ thuộc** vào bất kỳ project hay thư viện hạ tầng nào.
- **Application:** Chứa logic điều phối ca sử dụng theo mô hình CQRS (`Command`, `Query`, `Handler`, `Validator`, `EventHandler`), DTO, cấu hình ánh xạ Mapster, các behavior của pipeline và các interface dịch vụ (`ICurrentUserService`, `INotificationService`…). Chỉ phụ thuộc vào **Domain**.
- **Infrastructure:** Cài đặt chi tiết các interface khai báo ở Application: `DbContext` (EF Core), cấu hình ánh xạ bảng SQL Server, tích hợp Cloudinary, VNPay, FCM, SMTP, Hangfire, SignalR và dịch vụ xác thực JWT. Phụ thuộc **Application** (và **Domain** thông qua Application).
- **WebAPI:** Lớp tiếp nhận yêu cầu HTTP gồm các `Controller` mỏng (chỉ chuyển tiếp request sang Mediator), cấu hình middleware (xử lý ngoại lệ, Serilog, CorrelationId, xác thực/phân quyền), SignalR hub và đăng ký Dependency Injection. Phụ thuộc vào **Application** và **Infrastructure** (trong đó tham chiếu đến Infrastructure chỉ dùng để đăng ký DI tại thời điểm khởi động).

**Lý do chọn CQRS mức vừa phải thay cho mô hình Service + Repository truyền thống:**
1. Mô hình Clean Architecture kết hợp CQRS rất phổ biến trong các dự án .NET doanh nghiệp, phù hợp với mục tiêu xây dựng sản phẩm thực tế cho hồ sơ nghề nghiệp.
2. Trong sàn thương mại điện tử, tỷ lệ thao tác đọc (xem danh sách sản phẩm, tìm kiếm, lọc, xem chi tiết, theo dõi đơn hàng) và thao tác ghi (đặt hàng, trừ tồn kho, chuyển trạng thái đơn) có sự chênh lệch lớn. Việc tách riêng **Command** (thao tác qua entity + `DbContext`, chạy trong transaction để đảm bảo tính nhất quán) và **Query** (dùng `AsNoTracking` kết hợp projection trực tiếp ra DTO trên cùng một cơ sở dữ liệu) giúp tối ưu hiệu năng truy vấn mà không làm tăng độ phức tạp hạ tầng.

### 2.3.2. Pipeline xử lý yêu cầu (Mediator)

Mọi yêu cầu từ Controller đều đi qua thư viện **Mediator** theo chuỗi pipeline tuần tự:

`LoggingBehavior` → `ValidationBehavior` (FluentValidation) → `TransactionBehavior` (chỉ áp dụng cho Command) → `Handler`

- **LoggingBehavior:** Ghi nhận thông tin bắt đầu, kết thúc, thời gian thực thi và lỗi phát sinh của yêu cầu kèm `CorrelationId`.
- **ValidationBehavior:** Tự động chạy các `Validator` của FluentValidation tương ứng với request; nếu dữ liệu không hợp lệ thì dừng pipeline và trả mã lỗi HTTP `400`.
- **TransactionBehavior:** Chỉ kích hoạt đối với các `Command`; tự động mở giao dịch cơ sở dữ liệu trước khi vào `Handler`, thực hiện `commit` khi thành công và **phát các domain event qua Mediator (notification) sau khi commit thành công**; nếu xảy ra ngoại lệ thì `rollback` và hủy bỏ toàn bộ domain event đã ghi nhận. Các `Query` bỏ qua bước này.
- **Handler:** Thực thi logic nghiệp vụ cụ thể và ánh xạ kết quả trả về bằng **Mapster**.

[HÌNH: Sơ đồ Clean Architecture]

*(Nguồn sơ đồ PlantUML: `docs/diagrams/clean-architecture.puml`)*

### 2.3.3. Quản lý trạng thái đơn hàng trong Domain và `OrderCancellationService`

- **Đóng gói chuyển trạng thái trong entity `Order`:** Thay vì gán trực tiếp thuộc tính trạng thái ở tầng Application, entity `Order` cung cấp các phương thức nghiệp vụ rõ ràng: `Confirm()`, `StartShipping()`, `Complete()`, `Cancel(reason, actor)`, `MarkPaid()`, `MarkRefundPending()`, `MarkRefunded()`. Mỗi phương thức tự kiểm tra tính hợp lệ của bước chuyển trạng thái theo sơ đồ trạng thái ở Chương 1 (ví dụ: chỉ cho phép hủy ở `PendingPayment` hoặc `PendingConfirmation`; chuyển `PaymentStatus` sang `Paid` khi đơn COD gọi `Complete()` theo BR17). Nếu vi phạm, phương thức ném ra `DomainException`, và middleware của WebAPI ánh xạ thành mã lỗi HTTP `409 Conflict`.
- **Dịch vụ miền `OrderCancellationService` (D14):** Là nơi **duy nhất** tập trung toàn bộ nghiệp vụ hủy đơn và hủy Lượt thanh toán nhằm tránh lặp logic hoàn kho, hoàn voucher và xử lý hoàn tiền giữa nhiều nguồn gọi. Dịch vụ cung cấp 2 phương thức:
  - `CancelCheckout(checkout, actor)`: Áp dụng khi các đơn của một Lượt thanh toán đang ở trạng thái `PendingPayment` (BR18). Hủy toàn bộ các đơn trong lượt, hoàn lại tồn kho (BR02), và hoàn lại lượt sử dụng của cả voucher shop lẫn voucher sàn (BR19).
  - `CancelOrder(order, reason, actor)`: Áp dụng khi hủy một đơn hàng cụ thể ở trạng thái `PendingConfirmation`. Hủy riêng đơn đó, hoàn kho (BR02), hoàn lượt dùng voucher shop của đơn (BR19), chỉ hoàn lượt dùng voucher sàn khi tất cả các đơn trong Lượt thanh toán đều đã bị hủy (BR19); nếu đơn đã có `PaymentStatus = Paid` thì chuyển sang `RefundPending` (BR06). Trường hợp Người bán thực hiện hủy thì bắt buộc truyền `reason` (BR15).
- **Các nguồn gọi dùng chung `OrderCancellationService`:**
  1. **Người mua hủy (BR05):** Đơn ở `PendingPayment` gọi `CancelCheckout`; đơn ở `PendingConfirmation` gọi `CancelOrder`.
  2. **Người bán hủy (BR15):** Gọi `CancelOrder` kèm lý do bắt buộc.
  3. **Hangfire HT-01 (BR04):** Quét Lượt thanh toán VNPay quá 15 phút, gọi `CancelCheckout`.
  4. **Quản trị viên khóa shop hoặc khóa tài khoản Người bán (BR11, BR23):** Lượt thanh toán có đơn của shop đang ở `PendingPayment` gọi `CancelCheckout`; đơn của shop đang ở `PendingConfirmation` gọi `CancelOrder`; các đơn đang ở `Processing` hoặc `Shipping` không bị hủy và tiếp tục xử lý bình thường.

### 2.3.4. Cơ chế Domain Event phát sau commit (D16)

Để tách biệt hoàn toàn nghiệp vụ cốt lõi khỏi các tác vụ phụ (như gửi thông báo thời gian thực, đẩy email, gửi FCM) và đảm bảo không phát thông báo sai lệch khi giao dịch thất bại, hệ thống áp dụng cơ chế **Domain Event phát sau commit**:

1. **Ghi nhận sự kiện trong Entity:** Khi trạng thái nghiệp vụ thay đổi hợp lệ, các entity ghi nhận danh sách domain event nội bộ (ví dụ: `OrderPlaced`, `OrderCancelled`, `OrderStatusChanged`, `PaymentStatusChanged`).
2. **Phát sự kiện tại `TransactionBehavior`:** Sau khi `DbContext` thực hiện `commit` transaction thành công xuống SQL Server, `TransactionBehavior` thu thập toàn bộ domain event đã ghi nhận và phát (publish) qua cơ chế notification của **Mediator**. Nếu transaction bị `rollback` do lỗi nghiệp vụ hoặc xung đột tồn kho, toàn bộ domain event bị hủy bỏ.
3. **Xử lý sự kiện bất đồng bộ:** Các `Domain Event Handler` ở tầng Application lắng nghe sự kiện tương ứng để gọi `INotificationService` hoặc đưa job gửi email/FCM vào hàng đợi Hangfire (fire-and-forget).
4. **Dùng chung pipeline cho tác vụ nền nghiệp vụ:** Các job Hangfire thực thi nghiệp vụ (HT-01 hủy Lượt thanh toán quá hạn, HT-02 tự hoàn thành đơn giao quá 7 ngày) không thao tác trực tiếp xuống `DbContext` mà gửi `Command` qua **Mediator**, qua đó tái sử dụng đầy đủ pipeline, transaction và cơ chế phát domain event.

### 2.3.5. Minh họa luồng xử lý `PlaceOrderCommand`

Luồng đặt hàng (`PlaceOrderCommand`) là nghiệp vụ phức tạp nhất của hệ thống, được thực thi tuần tự qua các bước sau:

1. **Validate đầu vào:** `ValidationBehavior` kiểm tra dữ liệu yêu cầu (địa chỉ giao hàng, danh sách sản phẩm đặt mua, phương thức thanh toán hợp lệ).
2. **Bắt đầu transaction:** `TransactionBehavior` mở giao dịch cơ sở dữ liệu.
3. **Kiểm tra điều kiện nghiệp vụ:** Kiểm tra người mua không đặt sản phẩm thuộc shop của chính mình (BR12), các shop liên quan đều đang hoạt động (không bị khóa – BR11, BR23), và các sản phẩm/phân loại đều đang ở trạng thái hiển thị và **chưa bị xóa mềm** (BR16).
4. **Nhóm sản phẩm theo shop:** Gom các mặt hàng đặt mua theo từng `Shop` để chuẩn bị tách đơn hàng (BR01).
5. **Khởi tạo `Checkout`, `Order` và `OrderItem`:** Tạo một bản ghi Lượt thanh toán (`Checkout`), tách mỗi shop thành một đơn hàng (`Order`), tạo các chi tiết đơn hàng (`OrderItem`) lưu cố định tên, giá và thông tin phân loại tại thời điểm đặt (BR07), và áp dụng phí vận chuyển cố định một lần cho mỗi đơn theo cấu hình của shop (BR13). *(Ghi chú – Nâng cao: bước kiểm tra và áp dụng voucher shop cho từng đơn, voucher sàn cho cả `Checkout` và phân bổ giá trị giảm theo BR09 sẽ được chèn ngay tại bước tính giá trị đơn này.)*
6. **Trừ tồn kho kèm kiểm soát xung đột:** Kiểm tra tồn kho hiện tại lớn hơn hoặc bằng số lượng đặt mua trước khi trừ tồn kho trên `ProductVariant` (BR02); cột `rowversion` được dùng để phát hiện ghi đồng thời từ các giao dịch khác (BR03).
7. **Thiết lập trạng thái theo phương thức thanh toán:**
   - Nếu là **COD:** Các `Order` bỏ qua `PendingPayment`, đặt trực tiếp sang `PendingConfirmation` (BR14) với `PaymentStatus = Unpaid`.
   - Nếu là **VNPay:** Các `Order` đặt ở trạng thái `PendingPayment` với `PaymentStatus = Unpaid`, đồng thời sinh một URL thanh toán VNPay duy nhất cho tổng giá trị của cả `Checkout`.
   - Entity ghi nhận domain event `OrderPlaced`.
8. **Dọn giỏ hàng:** Xóa các sản phẩm vừa đặt thành công khỏi giỏ hàng (`Cart`) của Người mua.
9. **Commit transaction:** Lưu toàn bộ thay đổi xuống SQL Server. Nếu phát sinh `DbUpdateConcurrencyException` do xung đột tồn kho, hệ thống rollback (hủy bỏ domain event) và thực hiện cơ chế thử lại theo Mục 2.4.
10. **Phát domain event sau commit:** Sau khi giao dịch commit thành công, `TransactionBehavior` phát domain event `OrderPlaced` qua Mediator → handler của event thực hiện gửi thông báo liên quan (gọi `INotificationService` hoặc enqueue job Hangfire).

---

## 2.4. Giải pháp cho các vấn đề kỹ thuật trọng tâm

Bảng 2.2 trình bày chi tiết giải pháp kỹ thuật áp dụng cho các bài toán nghiệp vụ cốt lõi đã chốt.

*Bảng 2.2: Giải pháp kỹ thuật cho các vấn đề trọng tâm*

| Vấn đề kỹ thuật | Giải pháp thiết kế | Quy tắc / Chức năng liên quan |
|---|---|---|
| **Chống bán vượt tồn kho khi nhiều người đặt đồng thời** | Sử dụng cột `rowversion` (concurrency token) trên bảng `ProductVariant`. Khi lưu thay đổi mà gặp `DbUpdateConcurrencyException`, hệ thống rollback và thử lại toàn bộ `Command` (bao gồm cả transaction) tối đa **3 lần**; nếu vẫn xung đột thì trả về mã lỗi HTTP `409 Conflict` với thông báo *"Sản phẩm vừa hết hàng hoặc thay đổi tồn kho"*. Vị trí cài đặt chi tiết cơ chế thử lại sẽ được quyết định ở Bước 8. | BR02, BR03 |
| **Hủy Lượt thanh toán VNPay quá 15 phút** | Cài đặt Hangfire recurring job chạy mỗi **1 phút**, gửi Command qua Mediator để quét các `Checkout` có đơn đang ở `PendingPayment` và thời điểm tạo (`CreatedAt`) đã quá 15 phút, sau đó gọi `OrderCancellationService.CancelCheckout` để hủy toàn bộ lượt, hoàn kho và hoàn lượt voucher. Job được thiết kế **idempotent** (chạy lặp lại trên cùng dữ liệu không gây hủy trùng hay hoàn kho trùng). | HT-01, BR02, BR04, BR18, BR19 |
| **Các tác vụ nền định kỳ và bất đồng bộ khác** | Sử dụng Hangfire trong tiến trình API với cùng SQL Server: recurring job gửi Command qua Mediator để tự hoàn thành đơn ở trạng thái `Shipping` quá 7 ngày (HT-02, đồng thời chuyển đơn COD sang `Paid`); fire-and-forget job gửi email chạy ngầm (HT-03) và gửi FCM (HT-04 – Nâng cao); recurring job tổng hợp doanh thu hằng đêm (HT-05); recurring job vô hiệu voucher hết hạn (HT-06 – Nâng cao). | HT-02, HT-03, HT-04, HT-05, HT-06, BR10, BR17 |
| **Xác nhận kết quả thanh toán VNPay tin cậy và thanh toán lại** | Xác định **IPN callback** là **nguồn sự thật duy nhất** cho kết quả thanh toán: kiểm tra chữ ký số trực tiếp trong handler / `IVnPayService` (không dùng FluentValidation), luôn trả `{"RspCode", "Message"}` tương ứng theo đặc tả VNPay (D15), xử lý **idempotent** (nhận IPN trùng lặp không xử lý lại). Xử lý đúng hai ngoại lệ: thanh toán thất bại hoặc hủy giữa chừng giữ nguyên trạng thái `PendingPayment` và cho phép thanh toán lại qua command `RetryVnPayPayment` — chỉ hợp lệ khi Lượt thanh toán còn `PendingPayment` và chưa quá 15 phút, mỗi lần sinh mã giao dịch (`vnp_TxnRef`) mới gắn với cùng `Checkout` (BR20); thanh toán thành công sau khi `Checkout` đã bị hủy thì không khôi phục đơn, ghi nhận `Paid` rồi chuyển ngay sang `RefundPending` (BR21). **Return URL** chỉ dùng để hiển thị kết quả cho người dùng. Ở môi trường dev local, sử dụng tunnel (`ngrok` hoặc `dev tunnels`) để VNPay sandbox gọi được IPN. | MB-11, BR06, BR20, BR21, D15 |
| **Upload ảnh an toàn và giảm tải API (Signed Upload)** | Áp dụng quy trình 3 bước (D10): (1) Client gọi API xin chữ ký upload; API kiểm tra quyền người dùng, cấp chữ ký kèm `timestamp` và giới hạn thư mục đích (ví dụ: `products/{shopId}`); (2) Client tải tệp ảnh trực tiếp lên Cloudinary; (3) Client gửi `public_id` nhận được về API khi lưu sản phẩm hoặc đánh giá, API kiểm tra `public_id` thuộc đúng thư mục được phép trước khi lưu CSDL. Áp dụng cho ảnh sản phẩm (web React) và ảnh đánh giá (Flutter – Nâng cao). | NB-05, MB-17, D10 |
| **Đồng bộ múi giờ** | Mọi mốc thời gian đều được lưu trữ theo chuẩn **UTC** trong SQL Server; ứng dụng Client (Flutter và React) chịu trách nhiệm chuyển đổi và hiển thị theo múi giờ Việt Nam (**UTC+7**). | Toàn hệ thống |
| **Lưu trữ Enum trong CSDL** | Các kiểu liệt kê nghiệp vụ (`OrderStatus`, `PaymentStatus`…) được cấu hình lưu dưới dạng **chuỗi** (string) trong SQL Server nhằm tăng tính dễ đọc khi kiểm tra dữ liệu và giảm rủi ro sai lệch giá trị số khi bảo trì. | Toàn hệ thống |

---

## 2.5. Bảo mật

Hệ thống triển khai nhiều lớp kiểm soát bảo mật xuyên suốt từ xác thực đến phân quyền dữ liệu:

1. **Bảo vệ mật khẩu:** Mật khẩu người dùng bắt buộc được băm (hash) bằng thuật toán an toàn trước khi lưu trữ vào cơ sở dữ liệu; tuyệt đối không lưu hoặc ghi log mật khẩu dạng văn bản thuần.
2. **Xác thực JWT và xoay vòng Refresh Token:**
   - **Access Token (JWT):** Thời hạn ngắn (**15 phút**), chứa thông tin định danh và danh sách vai trò của người dùng.
   - **Refresh Token:** Thời hạn **7 ngày**, được lưu trong cơ sở dữ liệu ở **dạng băm**. Áp dụng cơ chế **xoay vòng (token rotation)**: mỗi lần làm mới phiên làm việc, hệ thống cấp cặp token mới và vô hiệu hóa refresh token cũ. Refresh token có thể bị **thu hồi** ngay lập tức khi người dùng đăng xuất, đổi mật khẩu hoặc khi tài khoản bị Quản trị viên khóa.
3. **Phân quyền theo vai trò (RBAC):**
   - Hệ thống định nghĩa 3 vai trò: `Buyer`, `Seller`, `Admin`. Một tài khoản có thể đồng thời sở hữu nhiều vai trò (cụ thể là `Buyer` + `Seller` sau khi được duyệt mở shop).
   - Ứng dụng web React chỉ cho phép đăng nhập đối với tài khoản có vai trò `Seller` hoặc `Admin`.
4. **Kiểm tra trạng thái khóa tài khoản và khóa shop theo từng request:**
   - Mọi request đã xác thực đều kiểm tra trạng thái hoạt động của tài khoản; nếu tài khoản bị khóa thì từ chối truy cập ngay lập tức mà không chờ hết hạn Access Token.
   - Các thao tác nghiệp vụ của Người bán bổ sung kiểm tra trạng thái shop có đang bị khóa hay không để tuân thủ BR11 và BR23 (khóa tài khoản Người bán kéo theo khóa shop; mở khóa tài khoản không tự động mở khóa shop).
5. **Kiểm tra quyền sở hữu dữ liệu:** Thực hiện trực tiếp bên trong từng `Handler` thông qua `ICurrentUserService` (ví dụ: Người bán chỉ được xem/chỉnh sửa sản phẩm và xử lý đơn hàng thuộc shop của mình; Người mua chỉ được xem chi tiết, xác nhận nhận hàng hoặc hủy các đơn hàng do chính mình đặt).

---

## 2.6. Thiết kế API

### 2.6.1. Quy ước chung

- **Phong cách và định tuyến:** Tuân thủ chuẩn RESTful với tiền tố phiên bản `/api/v1` (ví dụ: `/api/v1/orders`, `/api/v1/checkouts`, `/api/v1/uploads/signature`).
- **Tài liệu hóa:** Tích hợp **Swagger** có cấu hình nút nhập JWT Bearer Token phục vụ kiểm thử các endpoint yêu cầu xác thực.
- **Phạm vi thiết kế ở Bước 2:** Danh sách đầy đủ các endpoint chi tiết sẽ được hoàn thiện sau khi có đặc tả Use case ở Bước 3; Bước 2 thống nhất cấu trúc phản hồi, phân trang và mã trạng thái HTTP.
- **Cấu trúc phản hồi thống nhất:** Mọi API đều trả về định dạng JSON bọc chung `{ success, message, data, errors }`.
  - Đối với API danh sách có phân trang, trường `data` có cấu trúc `{ items, page, pageSize, totalCount }`.
  - Đối với trường `errors` (D17), mỗi phần tử có định dạng `{ field, code, detail }`; trong đó lỗi validation ghi rõ tên trường vào `field`, còn lỗi nghiệp vụ không gắn với trường cụ thể để `"field": null`.
- **Ngoại lệ duy nhất – Endpoint IPN VNPay (D15):** Endpoint tiếp nhận IPN callback từ VNPay là **ngoại lệ duy nhất** không sử dụng định dạng phản hồi chung `{ success, message, data, errors }`; endpoint này trả về trực tiếp `{ "RspCode", "Message" }` theo đúng đặc tả của VNPay, được gắn thuộc tính `AllowAnonymous` và không đi qua middleware kiểm tra khóa tài khoản.
- **Quy ước mã trạng thái HTTP:**
  - `200 OK` / `201 Created`: Xử lý thành công.
  - `400 Bad Request`: Dữ liệu đầu vào không hợp lệ (lỗi từ FluentValidation hoặc định dạng sai).
  - `401 Unauthorized`: Chưa đăng nhập, token không hợp lệ hoặc đã hết hạn.
  - `403 Forbidden`: Đã xác thực nhưng không đủ vai trò, không có quyền sở hữu dữ liệu, hoặc tài khoản/shop bị khóa.
  - `404 Not Found`: Không tìm thấy tài nguyên yêu cầu.
  - `409 Conflict`: Xung đột nghiệp vụ hoặc đồng thời (vượt tồn kho sau 3 lần thử lại theo BR03, hoặc chuyển trạng thái đơn hàng không hợp lệ do `DomainException`).

### 2.6.2. Ví dụ định dạng JSON

*Dữ liệu trong ví dụ mang tính minh họa; kiểu khóa chính sẽ được quyết định ở Bước 7.*

**Ví dụ 1: Phản hồi thành công có phân trang (`200 OK`)**

```json
{
  "success": true,
  "message": "Lấy danh sách đơn hàng thành công",
  "data": {
    "items": [
      {
        "orderId": "c9f1a2b4-7e31-4a5d-9c21-1a2b3c4d5e6f",
        "shopName": "Cửa hàng Thời trang A",
        "orderStatus": "PendingConfirmation",
        "paymentStatus": "Unpaid",
        "paymentMethod": "COD",
        "totalAmount": 380000,
        "createdAt": "2026-12-05T08:30:00Z"
      }
    ],
    "page": 1,
    "pageSize": 10,
    "totalCount": 25
  },
  "errors": null
}
```

**Ví dụ 2: Phản hồi lỗi xung đột nghiệp vụ (`409 Conflict`)**

```json
{
  "success": false,
  "message": "Sản phẩm vừa hết hàng hoặc thay đổi tồn kho",
  "data": null,
  "errors": [
    {
      "field": null,
      "code": "INVENTORY_CONFLICT",
      "detail": "Không thể hoàn tất đặt hàng do số lượng tồn kho đã thay đổi sau 3 lần thử lại."
    }
  ]
}
```

**Ví dụ 3: Phản hồi lỗi kiểm tra dữ liệu đầu vào (`400 Bad Request`)**

```json
{
  "success": false,
  "message": "Dữ liệu đầu vào không hợp lệ",
  "data": null,
  "errors": [
    {
      "field": "shippingAddressId",
      "code": "REQUIRED",
      "detail": "Địa chỉ giao hàng không được để trống."
    },
    {
      "field": "items",
      "code": "NOT_EMPTY",
      "detail": "Danh sách sản phẩm đặt mua phải có ít nhất một mặt hàng."
    }
  ]
}
```

---

## 2.7. Ghi log và giám sát

Nhằm hỗ trợ chẩn đoán lỗi khi vận hành bằng Docker và trong quá trình kiểm thử/trình diễn đồ án (D11), hệ thống thiết lập cơ chế ghi log và giám sát gọn nhẹ:

- **Ghi log có cấu trúc với Serilog:**
  - Xuất log đồng thời ra **Console** (phục vụ xem nhanh qua `docker logs`) và **File** (tự động xoay vòng theo ngày, lưu giữ tối đa **14 ngày**).
  - Bật **request logging** để ghi nhận đường dẫn, phương thức HTTP, mã phản hồi và thời gian xử lý của từng yêu cầu.
  - Gắn mã định danh **`CorrelationId`** cho mỗi request trong toàn bộ chuỗi log và trả ngược về cho client thông qua HTTP header `X-Correlation-Id` để dễ dàng truy vết lỗi.
- **Bảo mật dữ liệu log:** Nghiêm cấm ghi các thông tin nhạy cảm vào log, bao gồm mật khẩu, Access Token, Refresh Token và mã xác thực OTP quên mật khẩu.
- **Giám sát tác vụ nền:** Mở **Hangfire Dashboard** tại đường dẫn `/hangfire` để theo dõi trạng thái các job định kỳ và job lỗi; thiết lập bộ lọc phân quyền chỉ cho phép tài khoản có vai trò **Admin** truy cập.
- **Kiểm tra sức khỏe dịch vụ:** Cung cấp endpoint `/health` để Docker healthcheck giám sát tình trạng hoạt động của container API.

---

## 2.8. Triển khai

Hệ thống phía máy chủ được đóng gói và triển khai đồng bộ bằng **Docker Compose** gồm **03 container**, kết hợp với bản dựng độc lập cho ứng dụng di động:

1. **Container `sqlserver`:** Chạy hệ quản trị cơ sở dữ liệu SQL Server, gắn **volume dữ liệu** bền vững để bảo toàn dữ liệu khi khởi động lại container.
2. **Container `api`:** Chạy ứng dụng ASP.NET Core 10 Web API (tích hợp sẵn Hangfire và SignalR), gắn **volume thư mục log** để lưu trữ các tệp log xoay vòng 14 ngày của Serilog, và cấu hình healthcheck gọi vào `/health`.
3. **Container `web` (Nginx):** Phục vụ các tệp tĩnh từ bản build của ứng dụng React và đóng vai trò **reverse proxy** điều hướng các tuyến yêu cầu về container `api`:
   - `/api/` → chuyển tiếp đến Web API.
   - `/hubs/` → chuyển tiếp đến SignalR hub với cấu hình bật header **WebSocket** (`Upgrade`, `Connection`).
   - `/hangfire` → chuyển tiếp đến Hangfire Dashboard.
4. **Ứng dụng di động Flutter:** Được build thành tệp **APK** riêng, cài đặt trực tiếp trên thiết bị di động thật hoặc máy ảo (emulator), kết nối đến máy chủ API thông qua địa chỉ công khai (public) hoặc mạng nội bộ (LAN).
5. **Quản lý cấu hình bí mật:** Toàn bộ thông tin nhạy cảm (chuỗi kết nối SQL Server, khóa bí mật JWT, khóa tích hợp VNPay, thông tin Cloudinary, tài khoản SMTP Gmail, đường dẫn tệp FCM) được đặt trong tệp `.env` trên máy chủ triển khai và loại trừ khỏi kho mã nguồn (không commit lên Git). Kho mã nguồn đi kèm tệp `.env.example` (D18) liệt kê đầy đủ tên các biến môi trường với giá trị để trống và được commit làm mẫu cấu hình.
6. **Lưu ý môi trường phát triển:** Ở môi trường phát triển cục bộ (dev local), sử dụng công cụ tunnel (`ngrok` hoặc `dev tunnels`) để phơi lộ endpoint IPN cho VNPay sandbox gọi về; cơ chế này không thuộc kiến trúc triển khai chính thức.

[HÌNH: Sơ đồ triển khai]

*(Nguồn sơ đồ PlantUML: `docs/diagrams/trien-khai-docker.puml`)*