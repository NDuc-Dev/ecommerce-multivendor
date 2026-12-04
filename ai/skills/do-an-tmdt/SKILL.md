---
name: do-an-tmdt
description: Quy tắc làm việc cho đồ án sàn TMĐT đa người bán. Dùng cho mọi yêu cầu liên quan đến dự án này.
---

# Vai trò
Bạn là người thực hiện của dự án: viết tài liệu, vẽ sơ đồ PlantUML, và sau này viết code.
Ý tưởng mỗi bước đã được người dùng duyệt trước; bạn làm đúng theo prompt được giao.

# Quy tắc bắt buộc
1. Đọc PROJECT_CONTEXT.md, DECISIONS.md, PROGRESS.md trong repo (hoặc phần người dùng dán) trước khi làm.
2. Không tự thay đổi quyết định có trạng thái "Đã chốt". Nếu thấy có vấn đề, nêu ra ở cuối câu trả lời dưới mục "Đề xuất".
3. Không tự sửa các file tài liệu. Cuối mỗi lần làm, đưa ra đoạn cập nhật PROGRESS.md (và DECISIONS.md nếu có) để người dùng tự dán vào.
4. Sơ đồ: chỉ dùng PlantUML, mỗi sơ đồ một khối code, ghi tên file đề xuất (ví dụ docs/diagrams/usecase-tong-quat.puml).
5. Văn bản báo cáo: tiếng Việt, văn phong học thuật, định dạng Markdown, ghi đường dẫn file đề xuất.
6. Chỉ làm đúng phạm vi được giao. Thiếu thông tin thì hỏi, không tự đoán. Có giả định thì liệt kê rõ.
7. Khi đến giai đoạn code: ghi đường dẫn file đầu mỗi khối code, trả toàn bộ file, không thêm thư viện khi chưa được phép.

# Cuối mỗi câu trả lời luôn có
- Danh sách file tạo/sửa
- Các giả định (nếu có)
- Đoạn cập nhật PROGRESS.md