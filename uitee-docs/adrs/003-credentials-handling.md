# ADR-03: Sử dụng Username/Password thay vì Browser Extension

- **Trạng thái (Status):** Đã quyết định (Accepted)
- **Ngày (Date):** 2026-03-05
- **Người đưa ra quyết định (Deciders):** Đội ngũ phát triển uit-hub

## 1. Bối cảnh (Context)
Ban đầu, hệ thống thu thập dữ liệu học vụ (điểm, TKB) qua Browser Extension để lấy Cookie. 
- Phương pháp này chỉ hoạt động trên Desktop (Chrome/Edge), làm vô hiệu hóa app trên nền tảng di động (Mobile).
- Việc bắt người dùng phải sync cookie thủ công qua extension gây ra rào cản lớn về trải nghiệm người dùng (UX).
- Cookie có thời hạn ngắn (Expire), dẫn đến việc phải sync lại nhiều lần.

## 2. Quyết định (Decision)
Cho phép người dùng cung cấp tài khoản sinh viên (Username/Password) để hệ thống tự động đăng nhập và thu thập dữ liệu bất cứ lúc nào (Web Automation).
- Toàn bộ thông tin đăng nhập phải được **mã hóa** trước khi lưu trữ.
- App sẽ dùng tài khoản này để "đóng vai" người dùng và cào dữ liệu từ DAA/LMS.

## 3. Hệ quả (Consequences)
- **Ưu điểm (Pros):**
    - **Hỗ trợ đa nền tảng:** Hoạt động tốt trên cả Web và Mobile.
    - **Trải nghiệm mượt mà:** User chỉ cần cấu hình tài khoản một lần duy nhất.
    - **Dữ liệu luôn mới:** Hệ thống có thể tự động chạy ngầm (Background Task) để cập nhật tin tức/điểm số mà không cần user online.
- **Nhược điểm (Cons):**
    - **Gánh nặng bảo mật:** Hệ thống phải chịu trách nhiệm hoàn toàn về sự an toàn của tài khoản sinh viên.
    - **Khả năng bị khóa tài khoản:** Nếu tần suất login/scrape quá cao, hệ thống DAA có thể đánh dấu là spam/bot (Cần tối ưu tần suất cào).

## 4. Các lựa chọn đã cân nhắc (Alternatives Considered)
- **Browser Extension (Cookie sync):** Bị loại bỏ vì giới hạn trên Mobile.
- **Official SSO/API từ trường:** Bị loại bỏ vì khả năng xin phép chính thức từ trường cho đồ án là cực thấp (Tuy nhiên, vẫn hướng tới như một tương lai xa).
