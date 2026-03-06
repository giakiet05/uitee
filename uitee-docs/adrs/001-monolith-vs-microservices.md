# ADR-01: Chuyển đổi kiến trúc từ Microservices sang Monolith

- **Trạng thái (Status):** Đã quyết định (Accepted)
- **Ngày (Date):** 2026-03-05
- **Người đưa ra quyết định (Deciders):** Đội ngũ phát triển uit-hub

## 1. Bối cảnh (Context)
Hệ thống ban đầu được thiết kế theo mô hình Microservices phân mảnh (Gateway Go, Agent Python, MCP Server Python độc lập) giao tiếp qua gRPC và HTTP/SSE. 
- Việc duy trì 5-6 terminal đồng thời để debug gây khó khăn cho quá trình phát triển (với đội ngũ chỉ 2 người).
- Latency tăng cao do việc giao tiếp mạng giữa các service không cần thiết cho quy mô người dùng hiện tại (6000 sinh viên).
- Gánh nặng bảo trì mã nguồn đa ngôn ngữ (Go/Python) và quản lý gRPC Protobuf quá lớn.

## 2. Quyết định (Decision)
Hợp nhất toàn bộ các service vào một hệ thống **Backend Monolith** duy nhất bằng **FastAPI (Python)**.
- Gộp logic Gateway (Auth, Session) và logic Agent (LangGraph) vào chung một source code.
- Sử dụng MCP Server thông qua cơ chế **stdio** (chạy như subprocess) thay vì HTTP/SSE độc lập.
- Loại bỏ hoàn toàn giao thức gRPC giữa các thành phần nội bộ.

## 3. Hệ quả (Consequences)
- **Ưu điểm (Pros):**
    - **Dễ phát triển & Debug:** Chỉ cần chạy đúng 1 terminal duy nhất để kiểm tra toàn bộ hệ thống.
    - **Hiệu năng cao:** Loại bỏ chi phí giao tiếp mạng (Network overhead) giữa Gateway và Agent.
    - **Dễ bảo trì:** Toàn bộ backend sử dụng chung 1 ngôn ngữ Python, 1 bộ dependency manager (uv/poetry).
    - **Phù hợp nguồn lực:** Đội ngũ 2 người có thể tập trung tối đa vào tính năng "Tiêu" (Agent) và "uit-hub" (Dashboard).
- **Nhược điểm (Cons):**
    - Khả năng scale độc lập từng phần bị hạn chế (Tuy nhiên, với 6000 user, một con server Monolith dư sức cân hết).

## 4. Các lựa chọn đã cân nhắc (Alternatives Considered)
- **Giữ nguyên Microservices:** Bị loại bỏ vì chi phí vận hành và phát triển quá cao so với lợi ích mang lại.
- **Dùng FastAPI làm Gateway (vẫn tách Agent):** Vẫn bị lỗi "đợi LLM thấy mẹ" do latency mạng và khó khăn trong việc quản lý vòng đời Agent.
