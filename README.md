# Hệ Thống Quản Lý Phân Phối và Đại Lý

Đồ án môn học SE347 - Hệ thống quản lý phân phối sản phẩm và đại lý với dashboard quản trị.

## 📋 Giới Thiệu

Hệ thống quản lý toàn diện cho việc phân phối sản phẩm, quản lý đại lý, theo dõi đơn hàng, và báo cáo thống kê. Ứng dụng được xây dựng với kiến trúc client-server hiện đại.

## 🏗️ Kiến Trúc Hệ Thống

- **Frontend (FE)**: React + TypeScript + Vite
- **Backend (BE)**: Node.js + Express
- **Database**: PostgreSQL
- **Real-time**: Socket.IO

## 📁 Cấu Trúc Dự Án

```
SE347/
├── BE/              # Backend API Server
├── FE/              # Frontend Admin Dashboard
└── README.md        # File này
```

## 🚀 Hướng Dẫn Chạy Đồ Án

### Yêu Cầu Hệ Thống

- Node.js (v16 trở lên)
- PostgreSQL (v12 trở lên)
- npm hoặc yarn

### Bước 1: Cài Đặt PostgreSQL

1. Tải và cài đặt PostgreSQL từ [postgresql.org](https://www.postgresql.org/download/)
2. Trong quá trình cài đặt, ghi nhớ username và password (mặc định user là `postgres`)
3. Mở pgAdmin hoặc psql command line

### Bước 2: Tạo Database

Mở PostgreSQL command line hoặc pgAdmin và chạy:

```sql
CREATE DATABASE distribution_db;
```

Hoặc sử dụng psql:
```bash
psql -U postgres
CREATE DATABASE distribution_db;
\q
```

### Bước 3: Chạy Migrations

Vào thư mục `BE/migrations/` và chạy từng file SQL theo thứ tự:

```bash
psql -U postgres -d distribution_db -f BE/migrations/001_create_all_schemas_and_tables.sql
psql -U postgres -d distribution_db -f BE/migrations/004_change_to_integer.sql
psql -U postgres -d distribution_db -f BE/migrations/005_add_product_prices.sql
```

Tiếp tục với các file còn lại theo số thứ tự (006, 007, 008, 009, 010, 011, 012).

**Lưu ý**: Phải chạy theo đúng thứ tự từ 001 đến 012.

### Bước 4: Cấu Hình Backend

1. Di chuyển vào thư mục BE: `cd BE`
2. Cài đặt dependencies: `npm install`
3. Tạo file `.env` trong thư mục BE với nội dung:

```
PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=your_password_here
DB_NAME=distribution_db
JWT_SECRET=your_secret_key_here
```

4. (Tùy chọn) Chạy seed data để tạo dữ liệu mẫu: `npm run seed`
5. Khởi động server: `npm run dev`

Backend sẽ chạy tại `http://localhost:3000`

### Bước 5: Cấu Hình Frontend

1. Mở terminal mới, di chuyển vào thư mục FE: `cd FE`
2. Cài đặt dependencies: `npm install`
3. Kiểm tra file config trong `FE/src/api/axiosClient.ts` đảm bảo baseURL trỏ đúng về backend
4. Khởi động ứng dụng: `npm run dev`

Frontend sẽ chạy tại `http://localhost:5173`

### Bước 6: Truy Cập Hệ Thống

Mở trình duyệt và truy cập `http://localhost:5173`

**Tài khoản mặc định** (nếu đã chạy seed data):
- Admin: Kiểm tra trong database hoặc tạo bằng script `create_admin_interactive.js`
- Username/Password sẽ được tạo trong quá trình seed

## 🔑 Chức Năng Chính

### Quản Lý Đại Lý
- Thêm, sửa, xóa thông tin đại lý
- Theo dõi trạng thái hoạt động
- Đánh giá hiệu suất đại lý

### Quản Lý Phân Phối
- Tạo và theo dõi đơn phân phối
- Quản lý tài xế và lộ trình
- Cập nhật trạng thái giao hàng

### Quản Lý Kho
- Nhập/xuất hàng
- Theo dõi tồn kho
- Quản lý sản phẩm và nhà cung cấp

### Thanh Toán
- Theo dõi công nợ
- Lịch sử thanh toán
- Báo cáo tài chính

### Báo Cáo & Thống Kê
- Dashboard tổng quan
- Báo cáo doanh thu
- Phân tích hiệu suất

## 👥 Phân Quyền

- **Admin**: Toàn quyền quản trị hệ thống
- **Staff**: Nhân viên xử lý đơn hàng và phân phối
- **Agency**: Đại lý xem thông tin và đặt hàng

## 🛠️ Công Nghệ Sử Dụng

### Backend
- Express.js - Web framework
- PostgreSQL - Database
- JWT - Authentication
- Socket.IO - Real-time communication
- bcryptjs - Password hashing

### Frontend
- React 18 - UI framework
- TypeScript - Type safety
- Vite - Build tool
- React Router - Routing
- Axios - HTTP client
- Recharts - Data visualization
- Lucide React - Icons

## 📦 Database

Hệ thống sử dụng PostgreSQL với các bảng chính:
- Accounts (Tài khoản)
- Agencies (Đại lý)
- Products (Sản phẩm)
- Distribution (Phân phối)
- Imports/Exports (Nhập/Xuất kho)
- Payments (Thanh toán)
- Reports (Báo cáo)

## 🔐 Bảo Mật

- Xác thực JWT token
- Mã hóa mật khẩu với bcrypt
- Phân quyền theo role
- Protected routes

## 📝 Lưu Ý

- File migrations trong `BE/migrations/` cần được chạy theo thứ tự
- Cấu hình kết nối database trong `BE/src/config/database.js`
- API endpoints được định nghĩa trong `BE/src/routes/`
- Frontend components trong `FE/src/components/` và `FE/src/pages/`

## 🤝 Đóng Góp

Đây là đồ án môn học SE347. Mọi đóng góp và phản hồi đều được hoan nghênh.

## 📄 License

Dự án này được phát triển cho mục đích học tập tại trường Đại học.

---

**Phát triển bởi**: Nhóm SE347  
**Năm học**: 2025-2026
