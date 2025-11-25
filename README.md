# API Đăng Ký và Đăng Nhập - Hướng Dẫn Sử Dụng

## Những gì đã hoàn thành ✅

### 1. **Khởi tạo dự án Node.js**
- Đã tạo `package.json` và cài đặt các dependencies cần thiết:
  - `express` - Framework web
  - `mongodb` - Driver kết nối MongoDB
  - `bcrypt` - Mã hóa mật khẩu
  - `jsonwebtoken` - Tạo JWT token
  - `dotenv` - Quản lý biến môi trường
  - `cors` - Xử lý CORS

### 2. **Cấu hình môi trường (.env)**
- File `.env` chứa:
  - `PORT=3000` - Cổng server
  - `MONGODB_URI` - Chuỗi kết nối MongoDB (cần thay `<db_password>` bằng mật khẩu thật)
  - `JWT_SECRET` - Khóa bí mật để tạo JWT

### 3. **Kết nối Database (src/config/db.js)**
- Sử dụng đúng code snippet MongoDB mà bạn cung cấp
- Hàm `connectDB()` để kết nối đến MongoDB Atlas
- Tự động ping để kiểm tra kết nối

### 4. **Controller xử lý Auth (src/controllers/authController.js)**
- **Hàm `register`**:
  - Kiểm tra email và password
  - Kiểm tra user đã tồn tại chưa
  - Mã hóa mật khẩu bằng bcrypt
  - Lưu user vào collection `users`
  
- **Hàm `login`**:
  - Kiểm tra thông tin đăng nhập
  - So sánh mật khẩu đã mã hóa
  - Tạo JWT token với thời hạn 1 giờ
  - Trả về token và userId

### 5. **Routes (src/routes/authRoutes.js)**
- `POST /api/auth/register` - Đăng ký tài khoản mới
- `POST /api/auth/login` - Đăng nhập

### 6. **Server chính (src/server.js)**
- Khởi tạo Express app
- Cấu hình middleware (CORS, JSON parser)
- Mount auth routes
- Kết nối database khi khởi động
- Health check endpoint: `GET /`

### 7. **NPM Scripts**
- `npm start` hoặc `npm run dev` - Chạy server

## Cách sử dụng

### Bước 1: Cập nhật mật khẩu MongoDB
Mở file `.env` và thay `<db_password>` bằng mật khẩu thật của bạn.

### Bước 2: Chạy server
```bash
npm start
```

### Bước 3: Test API

**Đăng ký user mới:**
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email": "test@example.com", "password": "123456"}'
```

**Đăng nhập:**
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "test@example.com", "password": "123456"}'
```

## Cấu trúc thư mục
```
test api/
├── .env                          # Biến môi trường
├── package.json                  # Dependencies và scripts
├── src/
│   ├── server.js                # Entry point
│   ├── config/
│   │   └── db.js               # Kết nối MongoDB
│   ├── controllers/
│   │   └── authController.js   # Logic đăng ký/đăng nhập
│   └── routes/
│       └── authRoutes.js       # Định nghĩa routes
```

## Lưu ý quan trọng ⚠️
- Nhớ thay `<db_password>` trong file `.env` bằng mật khẩu MongoDB thật
- JWT_SECRET nên đổi thành một chuỗi ngẫu nhiên phức tạp hơn trong production
- Database name hiện tại là `test_api_db`, collection là `users`
# api
