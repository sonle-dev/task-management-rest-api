# Tài liệu Thiết kế RESTful API - Quản lý Task & User

Tài liệu này mô tả chi tiết các endpoint API cho hệ thống quản lý Người dùng (`users`) và Công việc (`tasks`) tuân theo chuẩn RESTful.

---

## 1. Tổng quan Endpoint (Summary Table)

| STT | Chức năng | HTTP Method | Endpoint | HTTP Status Code |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Lấy danh sách toàn bộ người dùng | `GET` | `/api/v1/users` | `200 OK` |
| 2 | Tạo mới người dùng | `POST` | `/api/v1/users` | `201 Created` |
| 3 | Cập nhật vai trò người dùng | `PATCH` | `/api/v1/users/{id}/role` | `200 OK` |
| 4 | Xóa người dùng | `DELETE` | `/api/v1/users/{id}` | `204 No Content` |
| 5 | Lấy danh sách công việc (có hỗ trợ lọc) | `GET` | `/api/v1/tasks` | `200 OK` |
| 6 | Tạo mới công việc | `POST` | `/api/v1/tasks` | `201 Created` |
| 7 | Cập nhật trạng thái công việc | `PATCH` | `/api/v1/tasks/{id}/status` | `200 OK` |
| 8 | Xóa công việc | `DELETE` | `/api/v1/tasks/{id}` | `204 No Content` |
| 9 | Liệt kê toàn bộ công việc của 1 người dùng | `GET` | `/api/v1/users/{userId}/tasks` | `200 OK` |
| 10 | Gán công việc cho người dùng | `PATCH` | `/api/v1/tasks/{id}/assignee` | `200 OK` |

---

## 2. Chi tiết API Endpoints

### 2.1. Quản lý Người dùng (Users)

#### 1. Lấy toàn bộ danh sách người dùng
* **Endpoint:** `GET /api/v1/users`
* **Response:** `200 OK`
  ```json
  [
    {
      "id": 1,
      "name": "Nguyễn Văn A",
      "email": "vana@example.com",
      "role": "ADMIN"
    }
  ]