# 📚 Hệ thống Quản lý Sách Trực tuyến

<div align="center">

<p>
  <img src="https://img.shields.io/badge/nestjs-%23E0234E.svg?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS">
  <img src="https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB" alt="React">
  <img src="https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens" alt="JWT">
  <img src="https://img.shields.io/badge/-Swagger-%23Clojure?style=for-the-badge&logo=swagger&logoColor=white" alt="Swagger">
</p>

<p>
  <img src="https://img.shields.io/badge/node.js-16+-green?style=flat-square&logo=node.js" alt="Node.js Version">
  <img src="https://img.shields.io/badge/npm-8+-red?style=flat-square&logo=npm" alt="npm Version">
  <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="License">
  <img src="https://img.shields.io/badge/status-Active-success?style=flat-square" alt="Status">
</p>

</div>

Một hệ thống quản lý thư viện hiện đại và đầy đủ tính năng được xây dựng với NestJS, ReactJS và MongoDB.

## 🚀 Tính năng chính

### 🔐 Xác thực & Phân quyền
- Đăng ký và đăng nhập người dùng
- Phân quyền theo vai trò (Admin, Thủ thư, Người dùng)
- JWT Authentication với Refresh Token
- Rate limiting cho bảo mật

### 👥 Quản lý Người dùng
- CRUD người dùng hoàn chỉnh
- Phân quyền chi tiết theo vai trò
- Tìm kiếm và lọc người dùng
- Profile cá nhân

### 📖 Quản lý Sách
- Thêm, sửa, xóa sách
- Tìm kiếm theo tên, tác giả, thể loại
- Quản lý số lượng và trạng thái sách
- Upload ảnh bìa sách

### 🏢 Quản lý Nhà xuất bản
- Thông tin chi tiết nhà xuất bản
- Logo và mô tả nhà xuất bản
- Liên kết với sách

### 📋 Lịch sử Mượn/Trả
- Tạo yêu cầu mượn sách
- Theo dõi thời hạn trả sách
- Tính toán phí phạt tự động
- Báo cáo sách quá hạn

### 🔑 Quản lý Vai trò & Quyền
- Tạo vai trò tùy chỉnh
- Phân quyền chi tiết theo API endpoint
- Quản lý quyền truy cập linh hoạt

### 📁 Quản lý File
- Upload file ảnh và tài liệu
- Validation định dạng và kích thước
- Quản lý file đã tải lên

## 🛠️ Công nghệ sử dụng

### Backend (NestJS)
- **Framework:** <img src="https://nestjs.com/img/logo-small.svg" width="16" height="16" alt="NestJS"> NestJS v10.0.0
- **Database:** <img src="https://img.icons8.com/color/16/000000/mongodb.png" alt="MongoDB"> MongoDB với Mongoose ODM
- **Authentication:** <img src="https://jwt.io/img/pic_logo.svg" width="16" height="16" alt="JWT"> JWT + Passport
- **Validation:** <img src="https://img.icons8.com/color/16/000000/approval.png" alt="Validation"> Class-validator
- **Documentation:** <img src="https://static1.smartbear.co/swagger/media/assets/images/swagger_logo.svg" width="16" height="16" alt="Swagger"> Swagger/OpenAPI
- **Security:** <img src="https://img.icons8.com/color/16/000000/security-checked.png" alt="Security"> Helmet, CORS, Rate Limiting
- **File Upload:** <img src="https://img.icons8.com/color/16/000000/upload.png" alt="Upload"> Multer

### Frontend (ReactJS)
- **Framework:** <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original.svg" width="16" height="16" alt="React"> React 18 với <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" width="16" height="16" alt="TypeScript"> TypeScript
- **UI Library:** <img src="https://gw.alipayobjects.com/zos/rmsportal/KDpgvguMpGfqaHPjicRK.svg" width="16" height="16" alt="Ant Design"> Ant Design
- **State Management:** <img src="https://raw.githubusercontent.com/reduxjs/redux/master/logo/logo.png" width="16" height="16" alt="Redux"> Redux Toolkit
- **Routing:** <img src="https://reactrouter.com/_brand/react-router-mark-color.svg" width="16" height="16" alt="React Router"> React Router v6
- **HTTP Client:** <img src="https://axios-http.com/assets/favicon.ico" width="16" height="16" alt="Axios"> Axios
- **Styling:** <img src="https://sass-lang.com/assets/img/logos/logo-b6e1ef6e.svg" width="16" height="16" alt="SCSS"> SCSS Modules

### Database
- **MongoDB:** <img src="https://img.icons8.com/color/16/000000/mongodb.png" alt="MongoDB"> Cơ sở dữ liệu NoSQL
- **Mongoose:** <img src="https://mongoosejs.com/docs/images/mongoose5_62x30_transparent.png" width="20" height="16" alt="Mongoose"> ODM cho MongoDB
- **Collections:** Users, Books, Publishers, BorrowHistory, Roles, Permissions, Files

## 📋 Yêu cầu hệ thống

- **Node.js:** >= 16.0.0
- **npm:** >= 8.0.0
- **MongoDB:** >= 5.0.0
- **Git:** Để clone repository

## ⚡ Cài đặt và chạy dự án

### 1. Clone repository

```bash
git clone <repository-url>
cd cnpm
```

### 2. Cài đặt Backend (NestJS)

```bash
cd nest-basic
npm install
```

### 3. Cài đặt Frontend (ReactJS)

```bash
cd ../Frontend-nestjs-basic
npm install
```

### 4. Cấu hình môi trường

Tạo file `.env` trong thư mục `nest-basic`:

```env
# Database
MONGO_URL=mongodb://localhost:27017/library-management

# JWT
JWT_ACCESS_TOKEN_SECRET=your-super-secret-jwt-access-key
JWT_ACCESS_EXPIRE=15m
JWT_REFRESH_TOKEN_SECRET=your-super-secret-jwt-refresh-key
JWT_REFRESH_EXPIRE=7d

# App
PORT=8000
```

### 5. Chạy MongoDB

Đảm bảo MongoDB đang chạy trên máy:

```bash
mongod
```

### 6. Chạy Backend

```bash
cd nest-basic
npm run dev
```

Backend sẽ chạy tại: `http://localhost:8000`

### 7. Chạy Frontend

```bash
cd Frontend-nestjs-basic
npm start
```

Frontend sẽ chạy tại: `http://localhost:3000`

## 📖 API Documentation

Sau khi chạy backend, truy cập Swagger UI tại:
**http://localhost:8000/api-docs**

### Cách sử dụng API:

1. Đăng ký tài khoản: `POST /api/v1/auth/register`
2. Đăng nhập: `POST /api/v1/auth/login`
3. Copy JWT token từ response
4. Click "Authorize" trong Swagger và paste token
5. Sử dụng các API endpoints

## 🗂️ Cấu trúc thư mục

### Backend Structure

```
nest-basic/
├── src/
│   ├── auth/                 # Xác thực & JWT
│   ├── users/                # Quản lý người dùng
│   ├── book/                 # Quản lý sách
│   ├── publiser/             # Quản lý nhà xuất bản
│   ├── resumes/              # Lịch sử mượn sách
│   ├── roles/                # Quản lý vai trò
│   ├── permissions/          # Quản lý quyền
│   ├── files/                # Upload file
│   ├── databases/            # Cấu hình database
│   ├── decorator/            # Custom decorators
│   └── core/                 # Interceptors & Guards
├── public/                   # Static files
├── views/                    # Templates
└── package.json
```

### Frontend Structure

```
Frontend-nestjs-basic/
├── src/
│   ├── components/
│   │   ├── admin/            # Trang admin
│   │   ├── client/           # Trang người dùng
│   │   └── share/            # Components dùng chung
│   ├── pages/                # Các trang chính
│   ├── redux/                # State management
│   ├── config/               # Cấu hình API
│   ├── styles/               # SCSS files
│   └── types/                # TypeScript types
└── package.json
```

## 👥 Vai trò người dùng

### 🔑 Admin
- Toàn quyền quản lý hệ thống
- Quản lý người dùng, vai trò, quyền
- Xem báo cáo thống kê

### 📚 Thủ thư (Librarian)
- Quản lý sách và nhà xuất bản
- Xử lý yêu cầu mượn/trả sách
- Quản lý phí phạt

### 👤 Người dùng (Library User)
- Xem danh sách sách
- Tạo yêu cầu mượn sách
- Xem lịch sử mượn/trả

## 🔄 Workflow mượn sách

1. **Người dùng:** Tìm kiếm và chọn sách
2. **Người dùng:** Tạo yêu cầu mượn sách
3. **Thủ thư:** Xác nhận và cập nhật trạng thái
4. **Hệ thống:** Tự động tính phí phạt nếu quá hạn
5. **Người dùng:** Trả sách
6. **Thủ thư:** Xác nhận trả sách và cập nhật

## 🛡️ Bảo mật

- **JWT Authentication:** Xác thực người dùng
- **Role-based Access Control:** Phân quyền theo vai trò
- **Rate Limiting:** Giới hạn số request
- **Input Validation:** Validate dữ liệu đầu vào
- **CORS:** Bảo mật cross-origin
- **Helmet:** Security headers

## 📊 Database Schema

### Collections chính:

- **users:** Thông tin người dùng
- **books:** Danh sách sách
- **publishers:** Nhà xuất bản
- **borrowhistories:** Lịch sử mượn/trả
- **roles:** Vai trò người dùng
- **permissions:** Quyền truy cập
- **files:** File đã upload

## 🚀 Deployment

### Docker (Recommended)

```bash
# Build và run với Docker Compose
docker-compose up -d
```

### Manual Deployment

1. **Build Frontend:**
```bash
cd Frontend-nestjs-basic
npm run build
```

2. **Build Backend:**
```bash
cd nest-basic
npm run build
```

3. **Start Production:**
```bash
npm run start:prod
```

## 🤝 Đóng góp

1. Fork repository
2. Tạo feature branch: `git checkout -b feature/new-feature`
3. Commit changes: `git commit -m 'Add new feature'`
4. Push to branch: `git push origin feature/new-feature`
5. Tạo Pull Request

## 🏗️ Tech Stack Highlights

<div align="center">

### Backend
<img src="https://nestjs.com/img/logo-small.svg" width="60" height="60" alt="NestJS">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original.svg" width="60" height="60" alt="Node.js">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/express/express-original.svg" width="60" height="60" alt="Express">
<img src="https://jwt.io/img/pic_logo.svg" width="60" height="60" alt="JWT">

### Frontend  
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original.svg" width="60" height="60" alt="React">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" width="60" height="60" alt="TypeScript">
<img src="https://gw.alipayobjects.com/zos/rmsportal/KDpgvguMpGfqaHPjicRK.svg" width="60" height="60" alt="Ant Design">
<img src="https://raw.githubusercontent.com/reduxjs/redux/master/logo/logo.png" width="60" height="60" alt="Redux">

### Database & Tools
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original.svg" width="60" height="60" alt="MongoDB">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" width="60" height="60" alt="Git">
<img src="https://static1.smartbear.co/swagger/media/assets/images/swagger_logo.svg" width="60" height="60" alt="Swagger">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/vscode/vscode-original.svg" width="60" height="60" alt="VS Code">

</div>


### 🎯 Quick Start Commands

```bash
# Chạy backend
cd nest-basic && npm run dev

# Chạy frontend  
cd Frontend-nestjs-basic && npm start

# Access Points
# Frontend: http://localhost:3000
# Backend: http://localhost:8000
# API Docs: http://localhost:8000/api-docs
```
