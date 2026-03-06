# UIT Information Hub (uit-hub) & AI Assistant (Tiêu) - Project Overview

## 1. Giới thiệu dự án (Introduction)
**uit-hub** là một hệ sinh thái thông tin toàn diện dành riêng cho sinh viên Trường Đại học Công nghệ Thông tin - ĐHQG TP.HCM (UIT). Trung tâm của hệ sinh thái này là **Tiêu** - một trợ lý ảo thông minh thuần Việt, có khả năng suy luận và thực hiện các tác vụ học vụ tự động. Tên gọi **Tiêu** được lấy cảm hứng từ việc đảo ngược tên trường (UIT -> TIU -> Tiêu), thể hiện sự gắn kết và tinh thần sáng tạo của sinh viên UIT.

## 2. Bài toán đặt ra (Problem Statement)
Hiện nay, sinh viên UIT đang gặp phải các vấn đề:
- **Thông tin phân mảnh:** Dữ liệu học vụ và thông báo rải rác trên nhiều trang web (DAA, LMS, Web trường, Web khoa, Email...).
- **Quy chế phức tạp:** Các quy định về học vụ, chương trình đào tạo dài hàng trăm trang, gây khó khăn khi tra cứu và dễ dẫn đến sai sót.
- **Tính cá nhân hóa thấp:** Sinh viên khó có thể tự đánh giá tiến độ học tập và lập lộ trình đăng ký môn học tối ưu cho riêng mình.
- **Thủ tục lặp đi lặp lại:** Các tác vụ như làm khảo sát, nhắc lịch thi, hạn đóng học phí... tốn nhiều thời gian và dễ bị bỏ lỡ.

## 3. Giải pháp đề xuất (Proposed Solution)
Hệ thống được thiết kế theo mô hình "Unified Information Hub" kết hợp với "Actionable AI Agent":
- **uit-hub (Unified UI Dashboard):** Một giao diện duy nhất tổng hợp toàn bộ dữ liệu từ các nguồn của UIT, cho phép người dùng xem nhanh trạng thái học tập mà không cần chat.
- **Tiêu (AI Assistant):** Trợ lý ảo đóng vai trò là "giao diện thông minh" của uit-hub, có khả năng suy luận (Reasoning) dựa trên quy chế và bảng điểm thực tế của sinh viên để tư vấn lộ trình và thực hiện các tác vụ tự động.
- **MCP Source of Truth:** Sử dụng giao thức **Model Context Protocol (MCP)** làm nguồn dữ liệu duy nhất cung cấp cho cả uit-hub UI và trợ lý Tiêu, đảm bảo tính nhất quán và khả năng mở rộng.

## 4. Kiến trúc hệ thống (Architecture)
Hệ thống được xây dựng theo kiến trúc hiện đại (2026):
- **Backend (FastAPI):** Hệ thống Monolith tập trung để tối ưu hóa hiệu năng và quản lý vòng đời Agent.
- **AI Agent (LangGraph):** Quản lý luồng suy luận phức tạp (Agentic RAG) thông qua các vòng lặp ReAct.
- **Data Engine (MCP Server via stdio):** Cung cấp các công cụ truy xuất (Resources) và tương tác (Tools) trực tiếp với các hệ thống của UIT (DAA, LMS, Web).
- **Frontend:** Web App và Browser Extension để tích hợp sâu vào trình duyệt của sinh viên.

## 5. Các tính năng cốt lõi (Core Features)
- **Hỏi đáp quy định thông minh:** Truy vấn chính xác các chương, điều luật dựa trên cấu trúc mục lục (ToC RAG).
- **Tư vấn học tập cá nhân hóa:** Đối soát bảng điểm thực tế với quy chế để đưa ra lộ trình đăng ký môn học và điều kiện tốt nghiệp.
- **Tự động hóa học vụ (Actions):** Tự động điền khảo sát giảng viên, nhắc lịch thi, đóng học phí và đồng bộ lịch Google.
- **Trung tâm thông báo tập trung:** Tổng hợp tin tức mới nhất từ mọi nguồn tin của UIT và thông báo tức thời cho người dùng.

## 6. Công nghệ sử dụng (Tech Stack)
- **Languages:** Python (Backend), TypeScript (Frontend).
- **AI/ML:** LangGraph, OpenAI/Gemini API (LLMs), Sentence Transformers (Embedding).
- **Data & Protocol:** MCP (Model Context Protocol), MongoDB (Chat Logs), Redis (Agent State).
- **Automation:** Playwright (Web Scraping & Interaction).

## 7. Giá trị mang lại (Impact)
**uitee** hướng tới mục tiêu trở thành người bạn đồng hành không thể thiếu của mỗi sinh viên UIT, giúp tiết kiệm thời gian tra cứu, giảm thiểu sai sót trong đăng ký học phần và nâng cao trải nghiệm học tập thông qua sự trợ giúp của AI hiện đại.
