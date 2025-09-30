# Token Auth

## Mô tả
Bài tập này triển khai xác thực bằng **JWT Token**.

## Cách chạy
```bash
node app.js
```

## Hướng dẫn test với Postman

1. **Register**  
   - Gửi POST `/register` với thông tin người dùng.

2. **Login**  
   - Gửi POST `/login` để nhận token.

3. **Profile**  
   - Gửi GET `/profile` kèm Header `Authorization: Bearer <token>`.

## Câu hỏi mở rộng
- Làm thế nào để token hết hạn? → Có thể thêm trường `expiresIn` khi tạo token trong `jwt.sign`.

## Kết quả kiểm thử

(Ảnh test có thể được thêm ở đây nếu có)


## Hình ảnh minh họa
![jwt_login.png](image/jwt_login.png)
![jwt_profile_success.png](image/jwt_profile_success.png)
![jwt_profile_unauthorized.png](image/jwt_profile_unauthorized.png)
![jwt_register.png](image/jwt_register.png)
![jwt_register_db.png](image/jwt_register_db.png)