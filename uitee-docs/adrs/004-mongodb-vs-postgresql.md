# ADR-004: Chuyển đổi Cơ sở dữ liệu từ MongoDB sang PostgreSQL

- **Trạng thái (Status):** Đã quyết định (Accepted)
- **Ngày (Date):** 2026-03-05
- **Người đưa ra quyết định (Deciders):** Đội ngũ phát triển uit-hub

## 1. Bối cảnh (Context)
Hệ thống uit-hub và trợ lý Tiêu cần xử lý các dữ liệu có tính cấu trúc và quan hệ chặt chẽ (Sinh viên <-> Môn học <-> Bảng điểm <-> Chương trình đào tạo <-> Quy chế). 
- Cơ sở dữ liệu MongoDB (NoSQL) hiện tại dẫn đến tình trạng dữ liệu rời rạc, thiếu tính nhất quán (Consistency).
- Các truy vấn phức tạp phục vụ cho việc "Tư vấn lộ trình" (ví dụ: tìm môn tiên quyết, đối soát điểm tích lũy theo khối kiến thức) rất khó thực hiện hiệu quả trên NoSQL.
- Hệ thống cần sự đảm bảo về tính toàn vẹn dữ liệu (Data Integrity) cao hơn khi quản lý các thông tin nhạy cảm.

## 2. Quyết định (Decision)
Sử dụng **PostgreSQL** làm cơ sở dữ liệu quan hệ (RDBMS) chính cho toàn bộ hệ thống uit-hub.
- Sử dụng **SQLAlchemy** hoặc **SQLModel** (Python) để giao tiếp với DB.
- Thiết kế Schema chặt chẽ cho các thực thể: Users, Grades, Courses, Curriculums, Regulations, Notifications.
- Giữ lại **Redis** chỉ dành cho việc lưu trữ cache và Agent State (Short-term memory).

## 3. Hệ quả (Consequences)
- **Ưu điểm (Pros):**
    - **Truy vấn mạnh mẽ:** Hỗ trợ các câu lệnh JOIN phức tạp giúp Tiêu dễ dàng trích xuất thông tin để tư vấn.
    - **Tính nhất quán:** Đảm bảo dữ liệu học vụ và quy chế luôn khớp nhau thông qua các ràng buộc (Constraints).
    - **Hỗ trợ JSONB:** PostgreSQL vẫn cho phép lưu các dữ liệu linh hoạt (như nội dung thông báo web) dưới dạng JSONB nếu cần.
    - **Tiêu chuẩn công nghiệp:** Dễ dàng bảo trì, sao lưu và bảo mật theo các chuẩn RDBMS hiện đại.
- **Nhược điểm (Cons):**
    - Phải tốn công thiết kế Schema kỹ lưỡng ngay từ đầu (Migration effort).
    - Mất đi tính linh hoạt "không schema" của MongoDB.

## 4. Các lựa chọn đã cân nhắc (Alternatives Considered)
- **MongoDB (NoSQL):** Bị loại bỏ do gây khó khăn cho logic suy luận quan hệ.
- **SQLite:** Chỉ dùng cho môi trường development/testing, không phù hợp cho production với 6000 user.
