# Bài tập: Thiết kế Kiến trúc RESTful và Quy tắc đặt tên

Hệ thống quản lý Người dùng (`User`) và Công việc (`Task`) theo chuẩn kiến trúc RESTful API.

---

## 📌 Giới thiệu & Mục tiêu
* **Mục tiêu:**
    * Áp dụng chuẩn thiết kế RESTful với danh từ số nhiều và HTTP Methods chuẩn xác (`GET`, `POST`, `PATCH`, `DELETE`).
    * Sử dụng logic liên kết Foreign Key giữa `Task` và `User`.
    * Thực hành lọc dữ liệu (Filtering) qua Query Parameters và Nested Resources.
* **Chi tiết tài liệu thiết kế:** Xem toàn bộ bảng endpoint và payload tại file [`design.md`](./design.md).

---

## 🛠️ Danh sách Endpoint chính

| Chức năng | Method | Endpoint |
| :--- | :--- | :--- |
| Lấy danh sách người dùng | `GET` | `/api/v1/users` |
| Tạo mới người dùng | `POST` | `/api/v1/users` |
| Cập nhật vai trò người dùng | `PATCH` | `/api/v1/users/{id}/role` |
| Xóa người dùng | `DELETE` | `/api/v1/users/{id}` |
| Lấy danh sách công việc | `GET` | `/api/v1/tasks` |
| Tạo mới công việc | `POST` | `/api/v1/tasks` |
| Cập nhật trạng thái công việc | `PATCH` | `/api/v1/tasks/{id}/status` |
| Xóa công việc | `DELETE` | `/api/v1/tasks/{id}` |
| Lọc công việc ưu tiên `high` của user `1` | `GET` | `/api/v1/tasks?priority=high&userId=1` |
| Liệt kê công việc của 1 người dùng | `GET` | `/api/v1/users/{userId}/tasks` |
| Gán công việc cho người dùng | `PATCH` | `/api/v1/tasks/{id}/assignee` |

---

## 📋 Hướng dẫn nộp bài
1. Mã nguồn tài liệu được lưu trữ tại file: `design.md`.
2. Repository GitHub sẵn sàng nộp lên hệ thống học tập.