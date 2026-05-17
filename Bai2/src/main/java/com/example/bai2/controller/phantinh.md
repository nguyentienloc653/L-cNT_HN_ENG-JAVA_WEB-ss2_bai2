# Phần 1 - Phân tích logic

## 1. Sự khác biệt giữa HTTP POST và HTTP PUT

### HTTP POST

`POST` thường được dùng để **tạo mới tài nguyên** hoặc gửi dữ liệu để server xử lý.

Ví dụ:

```http
POST /products
```

Client gửi thông tin sản phẩm mới lên server. Server sẽ tự tạo `id` mới và lưu sản phẩm đó.

Đặc điểm quan trọng của `POST` là **không idempotent**. Điều này có nghĩa là nếu gửi cùng một request `POST` nhiều lần, server có thể tạo ra nhiều bản ghi khác nhau.

Ví dụ gửi 3 lần:

```http
POST /products
```

có thể tạo ra 3 sản phẩm mới có nội dung giống nhau nhưng `id` khác nhau.

### HTTP PUT

`PUT` thường được dùng để **cập nhật hoặc thay thế tài nguyên tại một địa chỉ cụ thể**.

Ví dụ:

```http
PUT /products/1
```

Request này có nghĩa là cập nhật sản phẩm có `id = 1`.

Đặc điểm quan trọng của `PUT` là **idempotent**. Điều này có nghĩa là nếu gửi cùng một request `PUT` nhiều lần, kết quả cuối cùng trên server vẫn không thay đổi sau lần đầu tiên.

Ví dụ gửi 3 lần:

```http
PUT /products/1
```

thì vẫn chỉ cập nhật sản phẩm có `id = 1`, không tạo thêm sản phẩm mới.

## 2. Vì sao dùng POST cho cả tạo mới và cập nhật dễ gây trùng dữ liệu?

Khi dùng `POST` cho cả tạo mới và cập nhật, server rất dễ hiểu nhầm request cập nhật là request tạo mới.

Ví dụ người dùng muốn sửa sản phẩm có `id = 1`, nhưng lại gửi:

```http
POST /products
```

Thay vì cập nhật sản phẩm cũ, server có thể tạo thêm một sản phẩm mới với nội dung đã sửa. Kết quả là trong cơ sở dữ liệu có thể xuất hiện nhiều bản ghi gần giống nhau.

Vấn đề này dễ xảy ra hơn trong các trường hợp:

- Người dùng bấm nút lưu nhiều lần.
- Trình duyệt hoặc client gửi lại request do mạng chậm.
- Server không kiểm tra rõ `id` của bản ghi cần cập nhật.
- API không tách biệt rõ endpoint tạo mới và endpoint cập nhật.

Vì `POST` không idempotent, mỗi lần gửi request đều có khả năng sinh ra một bản ghi mới. Do đó, nếu dùng `POST` cho cập nhật mà không xử lý cẩn thận, dữ liệu rất dễ bị trùng lặp.

## 3. Kết luận

Nên dùng:

- `POST /products` để tạo sản phẩm mới.
- `PUT /products/{id}` để cập nhật sản phẩm đã tồn tại.

Cách tách rõ này giúp API dễ hiểu hơn, giảm lỗi logic và tránh tạo dữ liệu trùng lặp trong cơ sở dữ liệu.
