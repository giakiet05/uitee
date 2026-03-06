# API Specification (UIT Hub)

## Base URL:
- **Localhost:** `http://localhost:8080/api/v1`
- **Remote:** `https://simo.giakiet.io.vn/api/v1`

## Success Response Format:
```json
{
  "message": "Successfully!",
  "data": {}
}
```

## Error Response Format:
```json
{
  "message": "Internal error happened!",
  "error_code": "INTERNAL_ERROR"
}
```

---

# API List

## 1. Authentication

### 1.1 POST /auth/login/google
Đăng nhập bằng Google ID Token.

**Response (200 OK):**
```json
{
  "message": "Login successful",
  "data": {
    "access_token": "string",
    "refresh_token": "string"
  }
}
```

### 1.2 POST /auth/refresh
Lấy Access Token mới từ Refresh Token.

**Request:**
```json
{
  "refresh_token": "string"
}
```

**Response (200 OK):**
```json
{
  "message": "Token refreshed",
  "data": {
    "access_token": "string"
  }
}
```

---

## 2. Users & Secrets

### 2.1 GET /users/me
Lấy Profile chi tiết (MSSV, lớp, khoa, ngành, GPA tổng, tổng tín chỉ).

**Response (200 OK):**
```json
{
  "message": "Successfully!",
  "data": {
    "id": "uuid",
    "student_id": "string",
    "full_name": "string",
    "class_name": "string",
    "faculty": "string",
    "major": "string",
    "gpa": 8.5,
    "total_credits": 120
  }
}
```

### 2.2 GET /users/me/summaries
Lấy danh sách GPA và số tín chỉ tích lũy theo từng học kỳ.

**Response (200 OK):**
```json
{
  "message": "Successfully!",
  "data": [
    {
      "semester_id": "uuid",
      "term": 1,
      "year": 2024,
      "gpa": 8.2,
      "credits_accumulated": 18
    }
  ]
}
```

### 2.3 GET /users/me/secrets
Lấy thông tin Secrets đã nạp (Dạng masked).

**Response (200 OK):**
```json
{
  "message": "Successfully!",
  "data": {
    "uit_password": "****************",
    "llm_key": "sk-proj-...xxxx"
  }
}
```

### 2.4 PATCH /users/me/secrets
Cập nhật mật khẩu cổng sinh viên (UIT) hoặc API Key của LLM.

**Request:**
```json
{
  "uit_password": "string",
  "llm_key": "string"
}
```

**Response (200 OK):**
```json
{
  "message": "Secrets updated successfully",
  "data": null
}
```

### 2.5 GET /users/me/status
Kiểm tra tình trạng nạp Key/Pass.

**Response (200 OK):**
```json
{
  "message": "Successfully!",
  "data": {
    "is_uit_pass_set": "boolean",
    "is_llm_key_set": "boolean"
  }
}
```

---

## 3. Academic Data (Học tập)

### 3.1 POST /academic/sync
Kích hoạt tiến trình cào dữ liệu từ DAA/LMS/Moodle.

**Response (202 Accepted):**
```json
{
  "message": "Synchronization started in background",
  "data": { "task_id": "uuid" }
}
```

### 3.2 GET /academic/grades
Lấy bảng điểm chi tiết kèm thông tin môn học và học kỳ.

**Response (200 OK):**
```json
{
  "message": "Successfully!",
  "data": [
    {
      "subject_code": "IT001",
      "subject_name": "Nhập môn lập trình",
      "average_score": 8.5,
      "semester": { "term": 1, "year": 2024 }
    }
  ]
}
```

### 3.3 GET /academic/schedule/master
Lấy lịch học gốc của cả học kỳ (từ CourseClass).

**Response (200 OK):**
```json
{
  "message": "Successfully!",
  "data": [
    {
      "class_code": "IT001.O11",
      "subject_name": "Nhập môn lập trình",
      "day_of_week": 2,
      "period": "1-5",
      "room": "C301"
    }
  ]
}
```

### 3.4 GET /academic/schedule/weekly
Lấy lịch học thực tế của tuần hiện tại (Đã gộp lịch bù/nghỉ).

**Response (200 OK):**
```json
{
  "message": "Successfully!",
  "data": [
    {
      "date": "2024-12-16",
      "class_code": "IT001.O11",
      "room": "C301",
      "event_type": "NORMAL",
      "note": ""
    }
  ]
}
```

### 3.5 GET /academic/tuition
Lấy thông tin học phí theo từng học kỳ.

**Response (200 OK):**
```json
{
  "message": "Successfully!",
  "data": [
    {
      "semester": { "term": 1, "year": 2024 },
      "amount_due": 15000000,
      "amount_paid": 15000000,
      "total_amount": 0
    }
  ]
}
```

### 3.6 GET /academic/exams
Lấy lịch thi chi tiết.

**Response (200 OK):**
```json
{
  "message": "Successfully!",
  "data": [
    {
      "subject_name": "Cơ sở dữ liệu",
      "type": "FINAL",
      "exam_date": "2024-12-20",
      "room": "C102",
      "exam_form": "Tự luận"
    }
  ]
}
```

### 3.7 GET /academic/deadlines
Danh sách bài tập Moodle.

**Response (200 OK):**
```json
{
  "message": "Successfully!",
  "data": [
    {
      "title": "Lab 1: SQL",
      "due_date": "timestamp",
      "is_submitted": false,
      "url": "string"
    }
  ]
}
```

---

## 4. AI Agent & Chat (Tiêu)

### 4.1 POST /chat/invoke
Gửi câu hỏi cho Tiêu (SSE Stream). Toàn bộ trích dẫn (citations) sẽ được nhét thẳng vào metadata của phản hồi cuối cùng.

**Response (Stream Content):**
```text
data: {"message": "Successfully!", "data": {"chunk": "Mày có "}}
data: {"message": "Successfully!", "data": {"chunk": "lịch thi môn "}}
data: {
  "message": "Successfully!", 
  "data": {
    "final_metadata": {
      "citations": [
        {
          "doc_id": "uuid",
          "doc_title": "Quy chế 2024",
          "node_id": "0004",
          "node_title": "Điều 5: Kỷ luật",
          "content": "Sinh viên vắng quá 20%...",
          "pdf_url": "https://daa.uit.edu.vn/...",
          "line_num": 22
        }
      ]
    }
  }
}
```

### 4.2 GET /chat/sessions
Lấy danh sách các phiên hội thoại cũ.

**Response (200 OK):**
```json
{
  "message": "Successfully!",
  "data": [
    { "id": "uuid", "title": "Tư vấn vắng thi", "updated_at": "timestamp" }
  ]
}
```

### 4.3 GET /chat/sessions/{id}/messages
Lấy toàn bộ tin nhắn trong một phiên. Mỗi tin nhắn assistant sẽ chứa đầy đủ citation metadata.

**Response (200 OK):**
```json
{
  "message": "Successfully!",
  "data": [
    { "role": "user", "content": "Chào mày" },
    { 
      "role": "assistant", 
      "content": "Chào sinh viên UIT!", 
      "metadata": { "citations": [...] } 
    }
  ]
}
```

### 4.4 POST /chat/sessions/{id}/resume
Xác nhận hành động Human-in-the-loop.

**Request:**
```json
{ "action_id": "string", "approve": true, "user_input": "string" }
```

**Response (200 OK):**
```json
{ "message": "Action executed", "data": null }
```

---

## 5. Announcements & Notifications

### 5.1 GET /news
Tin tức/Thông báo công cộng cào từ web trường.

**Response (200 OK):**
```json
{
  "message": "Successfully!",
  "data": [
    { "title": "Thông báo học vụ", "category": "Học vụ", "url": "string" }
  ]
}
```

### 5.2 GET /notifications
Thông báo cá nhân (nhắc nợ học phí, lịch thi, deadline).

**Response (200 OK):**
```json
{
  "message": "Successfully!",
  "data": [
    { "id": "uuid", "title": "Nhắc lịch thi", "type": "EXAM", "is_read": false }
  ]
}
```

### 5.3 PATCH /notifications/{id}/read
Đánh dấu đã đọc thông báo.

**Response (200 OK):**
```json
{ "message": "Notification marked as read", "data": null }
```

### 5.4 GET /audit-logs
Nhật ký hoạt động của hệ thống.

**Response (200 OK):**
```json
{
  "message": "Successfully!",
  "data": [
    { "action": "AUTO_SURVEY", "status": "SUCCESS", "timestamp": "timestamp" }
  ]
}
```
