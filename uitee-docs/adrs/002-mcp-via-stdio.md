# ADR-02: Sử dụng MCP qua stdio thay vì HTTP/SSE

- **Trạng thái (Status):** Đã quyết định (Accepted)
- **Ngày (Date):** 2026-03-05
- **Người đưa ra quyết định (Deciders):** Đội ngũ phát triển uit-hub

## 1. Bối cảnh (Context)
Model Context Protocol (MCP) là "xương sống" cung cấp dữ liệu (Resources/Tools) cho Tiêu và uit-hub. Hiện tại, MCP Server đang chạy độc lập qua giao thức HTTP/SSE.
- Cần mở port 8000 riêng cho MCP Server, gây tốn tài nguyên hệ thống.
- Khó khăn trong việc đồng bộ trạng thái (State) và vòng đời (Lifecycle) giữa Agent (Client) và MCP Server.
- Latency mạng khi gọi Tool thông qua HTTP.

## 2. Quyết định (Decision)
Chuyển sang cơ chế **MCP via stdio**.
- Backend (Client) sẽ tự "bật" (spawn) MCP Server như một tiến trình con (subprocess).
- Hai tiến trình giao tiếp qua ống dẫn tiêu chuẩn (Standard Input/Output Pipe).

## 3. Hệ quả (Consequences)
- **Ưu điểm (Pros):**
    - **Không chiếm port:** Không cần quản lý port cho MCP Server.
    - **Vòng đời nhất quán:** Agent chết thì Server chết, không có tiến trình rác.
    - **Tốc độ cao:** Giao tiếp qua Pipe nhanh hơn HTTP nội bộ.
    - **Tập trung hóa:** Toàn bộ log của Server được in trực tiếp ra console của Client, cực dễ debug.
- **Nhược điểm (Cons):**
    - Chỉ dùng được khi Client và Server nằm trên cùng một máy (Local machine/Container). (Phù hợp hoàn toàn với kiến trúc Monolith của dự án).

## 4. Các lựa chọn đã cân nhắc (Alternatives Considered)
- **HTTP/SSE:** Giữ lại làm option nếu sau này cần chạy MCP Server ở một hạ tầng khác (Cloud/Remote).
- **Native Tools (LangGraph):** Không dùng vì dự án muốn tuân thủ chuẩn MCP để dễ dàng tích hợp và mở rộng Resources/Prompts sau này.
