# ADR-005: Agentic Reasoning-based RAG via MCP

## 1. Context (Bối cảnh)
Các hệ thống RAG truyền thống (Flat RAG) thường hoạt động như một "hộp đen" (blackbox), nơi Backend tự động truy xuất dữ liệu và ép LLM phải trả lời dựa trên đó. Điều này dẫn đến vấn đề "Lost in the Middle", thiếu ngữ cảnh phân cấp và AI dễ bị ảo giác khi dữ liệu truy xuất không chính xác. Chúng ta cần một giải pháp giúp Agent (Tiêu) làm chủ hoàn toàn quy trình tra cứu để đảm bảo tính minh bạch và khả năng tự sửa lỗi.

## 2. Decision (Quyết định)
Sử dụng mô hình **Agentic Reasoning-based RAG** dựa trên giao thức **MCP (Model Context Protocol)**. Agent (Tiêu) sẽ trực tiếp điều phối toàn bộ Pipeline truy xuất thông qua sự phối hợp giữa **MCP Tools** (dữ liệu động) và **MCP Resources** (dữ liệu tĩnh).

## 3. Workflow (Quy trình thực thi)

### Step 1: Rich Context Injection (Khởi tạo Ngữ cảnh Tối thiểu)
- **Backend:** Chỉ đính kèm (inject) duy nhất `mcp://student/me/profile` vào Context của Agent.
- **Agent (Tiêu):** Biết rõ đối tượng mình đang phục vụ là ai nhưng chưa biết chi tiết về kho tri thức.

### Step 2: Discovery (Khám phá Ứng viên - Tool)
- **Agent:** Nếu nhận diện câu hỏi cần tra cứu, gọi Tool `search_regulations(query="...")` (Full-text Search).
- **Backend:** Trả về danh sách các `document_id` tiềm năng kèm theo **Summary** (tóm tắt) của từng tài liệu.
- **Reasoning:** Agent đánh giá các Summary. Nếu thấy kết quả không phù hợp, nó có quyền thay đổi từ khóa và gọi lại Tool (Retry/Pivot).

### Step 3: Structural Browsing (Duyệt Mục lục - Resource)
- **Agent:** Chọn tài liệu phù hợp nhất và yêu cầu đọc Resource mục lục: `mcp://regulations/{doc_id}/toc`.
- **Backend:** Trả về cây mục lục (ToC) chứa cấu trúc Chương/Điều/Khoản (Tĩnh).
- **Reasoning:** Agent duyệt cấu trúc để xác định chính xác `node_id` mục tiêu.

### Step 4: Precise Extraction (Trích xuất Nội dung - Resource)
- **Agent:** Yêu cầu đọc Resource nội dung chi tiết: `mcp://regulations/nodes/{node_id}`.
- **Backend:** Trả về văn bản thô của đúng phân đoạn đó (Tĩnh).

### Step 5: Synthesis & Deep Citation (Tổng hợp & Trích dẫn)
- **Agent:** Tổng hợp câu trả lời và đính kèm URI Resource làm bằng chứng. 
- **Metadata:** Trích dẫn chính xác `mcp://regulations/nodes/{node_id}` giúp Frontend có thể highlight văn bản gốc.

## 4. Consequences (Hệ quả)
- **Ưu điểm:**
    - **Tính Minh Bạch:** AI làm chủ toàn bộ flow, không có blackbox trong quá trình truy xuất.
    - **Tự Sửa Lỗi:** Agent có khả năng nhận diện kết quả sai và thực hiện tìm kiếm lại (Retry/Refine).
    - **Tiết kiệm Token:** Chỉ nạp nội dung thực sự cần thiết theo từng tầng (Summary -> ToC -> Content).
- **Nhược điểm:** Tăng số lượng lượt gọi LLM (turns) nhưng đổi lại độ chính xác và tính minh bạch tuyệt đối cho hệ thống tư vấn học vụ.
