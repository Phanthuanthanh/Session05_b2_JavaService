## Bảng thiết kế Endpoint RESTful API (Đặc tả chi tiết)

Dưới đây là bảng đặc tả hệ thống RESTful API hoàn chỉnh gồm 9 dòng đáp ứng đầy đủ các nghiệp vụ quản lý Sách (`Book`) và Thẻ mượn (`Loan`) theo phiên bản `/api/v1/`:

| Chức năng | Method | URL | Query params / Path variable | Status thành công | Status lỗi (ví dụ tình huống) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1.** Lấy danh sách sách (phân trang & lọc theo tác giả) | `GET` | `/api/v1/books` | `?page=1&limit=10&author=...` | **200 OK** | **400 Bad Request** (Sai định dạng số trang)<br>**500 Internal Error** (Lỗi DB) |
| **2.** Lấy chi tiết thông tin một cuốn sách theo ID | `GET` | `/api/v1/books/{id}` | *Path variable*: `id` | **200 OK** | **404 Not Found** (ID sách không tồn tại) |
| **3.** Thêm một cuốn sách mới vào thư viện | `POST` | `/api/v1/books` | *Request Body (JSON)* | **201 Created** | **400 Bad Request** (Thiếu tiêu đề hoặc tác giả) |
| **4.** Cập nhật số lượng của sách (chỉ sửa 1 trường) | `PATCH` | `/api/v1/books/{id}` | *Path variable*: `id`<br>*Request Body (JSON)* | **200 OK** | **404 Not Found** (ID sách không tồn tại)<br>**400 Bad Request** (Số lượng âm) |
| **5.** Xóa một cuốn sách khỏi hệ thống theo ID | `DELETE` | `/api/v1/books/{id}` | *Path variable*: `id` | **200 OK** (hoặc **204**) | **404 Not Found** (ID sách không tồn tại)<br>**409 Conflict** (Sách đang có người mượn) |
| **6.** Lấy danh sách tất cả các thẻ mượn | `GET` | `/api/v1/loans` | `?page=1&limit=10` | **200 OK** | **500 Internal Error** (Lỗi kết nối) |
| **7.** Lấy danh sách thẻ mượn của một sách (sub-resource) | `GET` | `/api/v1/books/{id}/loans` | *Path variable*: `id` | **200 OK** | **404 Not Found** (ID sách không tồn tại) |
| **8.** Tạo một thẻ mượn sách mới (Mượn sách) | `POST` | `/api/v1/loans` | *Request Body (JSON)* | **201 Created** | **400 Bad Request** (Sách đã hết số lượng trong kho)<br>**404 Not Found** (Không tìm thấy bookId) |
| **9.** Trả sách (Cập nhật ngày trả thực tế) | `PATCH` | `/api/v1/loans/{id}/return-date` | *Path variable*: `id`<br>*Request Body (JSON)* | **200 OK** | **404 Not Found** (Mã thẻ mượn không tồn tại)<br>**400 Bad Request** (Ngày trả trước ngày mượn) |

---