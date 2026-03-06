# Danh sách Yêu cầu Chức năng (Functional Requirements - FR)
## Phiên bản 2: Phân cấp theo Kỹ thuật (Technical-Layered)

Bản này tập trung vào cấu trúc xây dựng hệ thống từ thấp đến cao, giúp định hướng kiến trúc cho **uit-hub** và trợ lý **Tiêu**.

### Cấp độ 1: Tầng Nền tảng Dữ liệu (Knowledge & Data Foundation)
*Nhiệm vụ: Cung cấp dữ liệu thô (Raw Data) cho toàn bộ hệ thống.*
- **FR-1.1 (Knowledge Retrieval):** Hệ thống phải trích xuất chính xác cấu trúc mục lục (ToC) và nội dung của các văn bản PDF của UIT.
- **FR-1.2 (Data Scraping):** Hệ thống phải cào được dữ liệu học vụ (điểm, TKB, lịch thi, học phí) từ cổng thông tin DAA thông qua tài khoản sinh viên (Username/Password) của người dùng.
- **FR-1.3 (Monitoring):** Hệ thống phải quét được tin tức và thông báo từ Web trường, web khoa và Email.
- **FR-1.4 (LMS Integration):** Hệ thống phải lấy được danh sách bài tập và deadline từ hệ thống Moodle (LMS).

### Cấp độ 2: Tầng Hiển thị & Đồng bộ (Synchronization & Dashboard - uit-hub UI)
*Nhiệm vụ: Chuyển hóa dữ liệu thô thành thông tin trực quan cho người dùng.*
- **FR-2.1 (Aggregated Dashboard):** Hiển thị bảng tin tổng hợp từ các nguồn tin tức đã thu thập được ở Cấp độ 1.
- **FR-2.2 (Academic Profile):** Hiển thị thông tin học tập cá nhân (điểm, GPA, TKB) dưới dạng bảng và biểu đồ trực quan.
- **FR-2.3 (Notification Center):** Hiển thị các nhắc nhở quan trọng (lịch thi sắp tới, deadline học phí) ngay trên giao diện Dashboard.

### Cấp độ 3: Tầng Suy luận Thông minh (Reasoning & Agentic - Tiêu Assistant)
*Nhiệm vụ: Dùng AI suy luận dựa trên dữ liệu từ Cấp độ 1 và Cấp độ 2.*
- **FR-3.1 (Contextual Answering):** Trợ lý Tiêu phải trả lời được các câu hỏi về quy định, CTĐT dựa trên việc "đọc hiểu" ToC của tài liệu.
- **FR-3.2 (Cross-referencing):** AI phải đối soát được bảng điểm cá nhân với quy chế (ToC) để tư vấn lộ trình và điều kiện tốt nghiệp.
- **FR-3.3 (Data Analysis):** AI phải thực hiện được các phân tích chuyên sâu về tình hình học tập và đưa ra lời khuyên.

### Cấp độ 4: Tầng Hành động & Tương tác (Execution & Interaction)
*Nhiệm vụ: Thực hiện các hành động thực tế và tương tác ra bên ngoài.*
- **FR-4.1 (Web Interaction):** AI phải có khả năng chạy các script (Playwright) để thực hiện các tác vụ tự động trên web trường (VD: Khảo sát giảng viên).
- **FR-4.2 (External Sync):** Hệ thống phải thực hiện được việc đồng bộ dữ liệu với các ứng dụng bên thứ 3 (Google Calendar, SMTP Email).
- **FR-4.3 (Document Generation):** AI phải tự động tạo ra các văn bản mẫu (đơn từ, email) dựa trên dữ liệu cá nhân của người dùng.
