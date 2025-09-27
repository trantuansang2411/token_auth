# Token Authentication API

Dự án API xác thực sử dụng JWT (JSON Web Token) với Node.js, Express và MongoDB.

## Demo API

### 1. Đăng ký thành công
![API đăng ký user thành công](image.png)

**Mô tả**: Đăng ký user mới qua API và nhận response thành công

### 2. Đăng nhập thành công - sinh ra token
![API đăng nhập sinh ra JWT token](image-1.png)

**Mô tả**: Đăng nhập thành công và server trả về JWT token

### 3. Sử dụng token trong Authorization
![Sử dụng token trong Postman Authorization header](image-2.png)
![Sử dụng token trong Postman Authorization header khi hết hạn](image-3.png)

**Mô tả**: Test API với JWT token trong Authorization header của Postman

## Công nghệ sử dụng

- **Node.js**: Runtime JavaScript
- **Express.js**: Web framework
- **MongoDB**: Database với Mongoose
- **JWT**: JSON Web Token cho authentication
- **bcryptjs**: Hash password
- **body-parser**: Parse request body

## Cấu trúc Project

```
token_auth/
├── app.js           # File chính
├── package.json     # Dependencies
├── models/
│   └── User.js     # User model
└── routes/
    └── auth.js     # Authentication routes
```

## Cách chạy

```bash
npm install
node app.js
```

Server chạy tại: http://localhost:3000