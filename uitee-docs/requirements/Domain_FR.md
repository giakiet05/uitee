# Danh sách Yêu cầu Chức năng (Functional Requirements - FR)
## Phiên bản 1: Phân loại theo Nghiệp vụ (Domain-based)

Bản này tập trung vào các dịch vụ mà hệ thống **uit-hub** và trợ lý **Tiêu** cung cấp cho sinh viên UIT.

### 1. Nhóm Tra cứu Quy chế & Chương trình đào tạo (Information Service)
*Tập trung vào việc giải đáp các thông tin "tĩnh" từ nhà trường.*
- **FR-1.1:** Hệ thống phải cho phép người dùng hỏi đáp về mọi quy định, quy chế học vụ của UIT.
- **FR-1.2:** Hệ thống phải cung cấp thông tin chi tiết về chương trình đào tạo của từng ngành qua các năm.
- **FR-1.3 (Trích dẫn):** Mọi câu trả lời liên quan đến quy định phải đính kèm trích dẫn cụ thể (Tên văn bản, Chương, Điều).
- **FR-1.4 (Link nguồn):** Cung cấp đường dẫn trực tiếp đến file PDF hoặc văn bản gốc để người dùng đối soát.

### 2. Nhóm Quản lý Kết quả học tập (Academic Portal)
*Tập trung vào việc hiển thị dữ liệu cá nhân từ DAA/LMS.*
- **FR-2.1:** Hệ thống phải hiển thị bảng điểm chi tiết, GPA và số tín chỉ tích lũy của sinh viên thông qua tài khoản sinh viên (Username/Password).
- **FR-2.2:** Hệ thống phải hiển thị Thời khóa biểu và Lịch thi cá nhân dựa trên thông tin đăng nhập trường.
- **FR-2.3:** Hệ thống phải hiển thị tình trạng đóng học phí và các thông tin công nợ.
- **FR-2.4 (Tìm kiếm giảng viên):** Cho phép tra cứu thông tin liên hệ và lịch làm việc của giảng viên theo môn học.

### 3. Nhóm Tư vấn & Định hướng (Academic Counseling)
*Phần "trí tuệ" của trợ lý Tiêu giúp cá nhân hóa lộ trình.*
- **FR-3.1 (Tư vấn lộ trình):** Trợ lý Tiêu phải đưa ra gợi ý đăng ký môn học dựa trên bảng điểm và điều kiện tiên quyết.
- **FR-3.2 (Kiểm tra tốt nghiệp):** Đối soát dữ liệu cá nhân với quy chế tốt nghiệp để cảnh báo các chứng chỉ/tín chỉ còn thiếu.
- **FR-3.3 (Dự báo & Phân tích):** Phân tích xu hướng điểm số và dự báo xếp loại tốt nghiệp của sinh viên.

### 4. Nhóm Theo dõi & Nhắc nhở (Proactive Monitoring)
*Hệ thống chủ động tương tác với người dùng.*
- **FR-4.1 (Tin tức tổng hợp):** Tự động gom tin tức từ Web trường, khoa, LMS và Email về một Dashboard duy nhất.
- **FR-4.2 (Nhắc nhở thông minh):** Tự động gửi thông báo nhắc lịch thi, hạn đóng học phí và deadline bài tập sắp tới.

### 5. Nhóm Tiện ích & Tự động hóa (Admin Utilities)
*Thực hiện các tác vụ "ghi" và tương tác bên ngoài.*
- **FR-5.1 (Soạn đơn từ):** Hỗ trợ viết email, đơn xin phép theo template chuẩn của trường.
- **FR-5.2 (Tự động hóa Web):** Hỗ trợ thực hiện nhanh các tác vụ như khảo sát giảng viên, đăng ký các dịch vụ của trường thông qua cơ chế đăng nhập tự động (Automated Login).
- **FR-5.3 (Đồng bộ lịch):** Hỗ trợ đẩy và cập nhật tự động TKB/Lịch thi sang Google Calendar.
