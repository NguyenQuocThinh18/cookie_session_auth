## 2.cookie_session_auth

## a. Khởi động server

Chạy lệnh sau trong terminal:
```
node app.js
```
![alt text](public/imgs/image.png)
---

## b. Đăng ký tài khoản (Register)

- **Phương thức:** POST  
- **URL:** `http://localhost:3000/auth/register`
- **Body (JSON):**
  ```json
  {
    "username": "nguyenquocthinh",
    "password": "password"
  }
  ```
- **Kết quả:**  
![alt text](public/imgs/image1.png)

**Kiểm tra:**  
Vào MongoDB, kiểm tra collection `users` đã có user mới.
![alt text](public/imgs/image2.png)
---

## c. Đăng nhập (Login)

- **Phương thức:** POST  
- **URL:** `http://localhost:3000/auth/login`
- **Body (JSON):**
  ```json
  {
    "username": "nguyenquocthinh",
    "password": "password"
  }
  ```
- **Kết quả:**  
![alt text](public/imgs/image3.png)

**Kiểm tra:**  
- Trong MongoDB, kiểm tra collection `sessions` đã có session mới.
![alt text](public/imgs/image4.png)
---

## d. Xem thông tin cá nhân (Profile)

- **Phương thức:** GET  
- **URL:** `http://localhost:3000/auth/profile`
- **Kết quả:**  
![alt text](public/imgs/image5.png)
---

## 5. Đăng xuất (Logout)

- **Phương thức:** GET  
- **URL:** `http://localhost:3000/auth/logout`
- **Kết quả:**  
![alt text](public/imgs/image6.png)
**Kiểm tra:**  
- Trong MongoDB, session tương ứng bị xóa khỏi collection `sessions`.
![alt text](public/imgs/image7.png)