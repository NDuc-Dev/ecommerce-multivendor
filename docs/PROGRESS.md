# TIẾN ĐỘ

## Trạng thái hiện tại
- Đang ở: Bước 3 – Use case (chưa bắt đầu)
- Phiên gần nhất: 05/12/2026 – Hoàn tất Bước 2: Chương 2, 3 sơ đồ (kiến trúc tổng thể, Clean Architecture, triển khai Docker), cây thư mục repo, .env.example; chốt D09–D18, BR23

## Các bước
- [x] Bước 0 – Thiết lập
- [x] Bước 1 – Phân tích nghiệp vụ
- [x] Bước 2 – Thiết kế hệ thống
- [ ] Bước 3 – Use case
- [ ] Bước 4 – Activity diagram
- [ ] Bước 5 – Class diagram
- [ ] Bước 6 – Sequence diagram
- [ ] Bước 7 – Thiết kế CSDL
- [ ] Bước 8 – Xây dựng hệ thống
- [ ] Bước 9 – Kiểm thử, triển khai, báo cáo

## Bước tiếp theo
- Bước 3 – Use case: Claude đề xuất danh sách use case theo tác nhân, sơ đồ tổng quát và phân rã, mẫu đặc tả → người dùng duyệt → giao Gemini.

## Vấn đề tồn đọng
- Import repo GitHub vào Gemini không đọc được nội dung file → tạm thời đính kèm file .md trực tiếp; thử lại import ở Bước 8.
- Đã tắt Memory (Personal Intelligence) trên Gemini để tránh lẫn thông tin chat cũ.
- Bước 8/9: quyết định HTTPS khi demo (chứng chỉ cho Nginx); Flutter gọi API qua LAN bằng HTTP bị Android chặn mặc định → network security config cho bản debug hoặc dùng tunnel.
- Bước 8: Domain không được phụ thuộc thư viện Mediator → cần lớp bọc (wrapper) để phát IDomainEvent qua Mediator notification.
- Bước 8: job HT-01/HT-02 nên gửi một Command cho từng Checkout/đơn (mỗi cái một transaction), để lỗi ở một lượt không làm hỏng cả đợt quét.
- Bước 8: tên biến trong .env cần ánh xạ sang cấu hình .NET (dạng ConnectionStrings__Default, Jwt__SecretKey) trong docker-compose.yml.