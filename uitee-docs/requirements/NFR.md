# Yêu cầu Phi chức năng (Non-Functional Requirements - NFR)

Hệ thống **uit-hub** và trợ lý **Tiêu** phải tuân thủ các yêu cầu phi chức năng sau để đảm bảo chất lượng vận hành và trải nghiệm người dùng.

## 1. Tốc độ và Hiệu năng (Performance)
- **NFR-1.1 (UI Latency):** Các tác vụ hiển thị dữ liệu tĩnh và Dashboard (điểm, TKB, tin tức) phải có thời gian phản hồi dưới 1 giây.
- **NFR-1.2 (AI Latency):** Trợ lý Tiêu phải sử dụng kỹ thuật Streaming để bắt đầu phản hồi trong vòng dưới 3 giây. Tổng thời gian hoàn thành một tác vụ suy luận phức tạp không quá 15 giây.
- **NFR-1.3 (Concurrency):** Hệ thống phải có khả năng xử lý ít nhất 100 yêu cầu đồng thời (RPS) để phục vụ quy mô 6000 sinh viên.
- **NFR-1.4 (Optimization):** Áp dụng kỹ thuật Context Caching cho các văn bản quy chế dài để tối ưu hóa tốc độ và chi phí gọi LLM.

## 2. Độ chính xác và Trung thực (Accuracy & Reliability)
- **NFR-2.1 (Zero Hallucination):** Tuyệt đối không được cung cấp thông tin sai lệch hoặc tự bịa đặt về quy định học vụ. Nếu không tìm thấy thông tin, AI phải thông báo rõ ràng.
- **NFR-2.2 (Evidence-based):** Mọi câu trả lời về quy định phải đi kèm với bằng chứng (trích dẫn nguồn, chương, điều) từ bộ dữ liệu ToC.
- **NFR-2.3 (Data Integrity):** Dữ liệu cào từ DAA/LMS phải đảm bảo tính toàn vẹn, không được làm thay đổi nội dung gốc của nhà trường.

## 3. Bảo mật và Quyền riêng tư (Security & Privacy)
- **NFR-3.1 (Multi-layered Encryption):** Tuyệt đối không lưu trữ mật khẩu (plaintext) của người dùng. 
    - Sử dụng thuật toán **AES-256-GCM** để mã hóa thông tin đăng nhập. 
    - Mỗi người dùng phải có một **IV (Initialization Vector)** riêng biệt được lưu trữ trong Database.
    - **Secret Key** phải được quản lý thông qua Environment Variables (biến môi trường), tuyệt đối không lưu trong mã nguồn hoặc Database.
- **NFR-3.2 (Memory Safety):** Thông tin đăng nhập sau khi giải mã để thực hiện tác vụ (Scraping/Automation) phải được xóa khỏi bộ nhớ đệm (RAM) ngay lập tức sau khi hoàn tất phiên làm việc.
- **NFR-3.3 (Data Isolation):** Đảm bảo cách ly hoàn toàn dữ liệu giữa các người dùng. Sinh viên chỉ có quyền truy cập vào dữ liệu học tập của chính mình.
- **NFR-3.4 (Secure Interaction):** Các thao tác mang tính tương tác (Ghi/Gửi) phải có sự xác nhận của người dùng hoặc được ghi nhật ký (Audit Log) rõ ràng.

## 4. Lòng tin và Tính minh bạch (Trust & Transparency)
- **NFR-4.1 (Open Source Transparency):** Toàn bộ mã nguồn của hệ thống (Backend, MCP Server) phải được công khai trên GitHub để cộng đồng sinh viên có thể kiểm chứng tính an toàn của mã nguồn.
- **NFR-4.2 (Privacy Policy):** Cung cấp chính sách bảo mật rõ ràng, cam kết không chia sẻ dữ liệu cho bên thứ ba và mục đích sử dụng dữ liệu duy nhất là phục vụ tính năng của ứng dụng.
- **NFR-4.3 (Data Self-Destruction):** Cung cấp chức năng cho phép người dùng xóa hoàn toàn tài khoản và mọi dữ liệu cá nhân liên quan khỏi hệ thống trong vòng 1 nốt nhạc.
- **NFR-4.4 (Official Endorsement):** Hướng tới việc nhận được sự bảo trợ về uy tín từ **Đoàn trường/Hội sinh viên UIT** hoặc được review bởi các giảng viên chuyên ngành **An toàn thông tin** để tăng cường lòng tin cho người dùng.

## 5. Khả năng mở rộng và Bảo trì (Maintainability)
- **NFR-5.1 (MCP Standardization):** Sử dụng giao thức MCP làm tiêu chuẩn kết nối dữ liệu. Việc thêm hoặc bớt một nguồn dữ liệu (Tool/Resource) không được làm ảnh hưởng đến logic lõi của Agent.
- **NFR-5.2 (Clean Code):** Mã nguồn phải được tổ chức theo mô hình Monolith tinh gọn, có tài liệu hướng dẫn (Documentation) đầy đủ để hỗ trợ phát triển nhóm.
- **NFR-5.3 (Monitoring):** Hệ thống phải có cơ chế ghi log lỗi để hỗ trợ việc debug và bảo trì nhanh chóng.

## 6. Trải nghiệm người dùng (Usability)
- **NFR-6.1 (UI/UX Consistency):** Giao diện Dashboard phải thống nhất trên cả Web và Extension, đảm bảo tính thẩm mỹ và dễ sử dụng.
- **NFR-6.2 (Agent Personality):** Trợ lý Tiêu phải có văn phong hỗ trợ, chuyên nghiệp nhưng thân thiện với sinh viên.
- **NFR-6.3 (Verification):** Cung cấp cơ chế cho người dùng phản hồi về độ chính xác của câu trả lời (Like/Dislike) để cải thiện hệ thống.
