# Cookie Session Auth

Dự án này minh họa **xác thực bằng Cookie + Session trong Node.js**, kết hợp lưu dữ liệu vào MongoDB.

---

## Test chức năng

---

### a. Khởi động node app.js của cookie_session_auth
| Mô tả | Code / Thiết lập |
|-------|------------------|
| Chạy server | cmd->``` node cookie_auth.js``` |

**Kết quả**: Trả về `"Server running on http://localhost:3000"`  
![Node](public/results/cookie_session_auth.png)


### b. Đăng ký (Register)
| Mô tả | Code / Thiết lập |
|-------|------------------|
| Method | `POST` |
| URL | `http://localhost:3000/auth/register` |
| Body (JSON) | ```{ "username": "admin", "password": "12345" }``` |

**Kết quả**: Trả về `"User registered successfully"`  
![Register](public/results/register.png)
**Database Sessions**
![DB_Sessions_Register](public/results/db_after_register_sessions.png)
**Database User**
![DB_User_Register](public/results/db_after_register_user.png)

---

### c. Đăng nhập (Login)
| Mô tả | Code / Thiết lập |
|-------|------------------|
| Method | `POST` |
| URL | `http://localhost:3000/auth/login` |
| Body (JSON) | ```{ "username": "admin", "password": "12345" }``` |

**Kết quả**: Trả về `"Login successfull!"`  
![Login](public/results/login.png)
**Cookie Postman**
![Cookie_Login](public/results/cookie_login.png)
**Database**
![DB_Login](public/results/db_after_login.png)

---

### d. Truy cập profile
| Mô tả | Code / Thiết lập |
|-------|------------------|
| Method | `GET` |
| URL | `http://localhost:3000/auth/profile` |

**Kết quả profile khi đã login**:  
![Profile](public/results/profile_login.png)

---

### e. Đăng xuất (Logout)
| Mô tả | Code / Thiết lập |
|-------|------------------|
| Method | `GET` |
| URL | `http://localhost:3000/auth/logout` |

**Kết quả**: Trả về `"Login successfull."` và cookie bị xóa khỏi DB.  
![Logout](public/results/logout.png)
**Cookie Postman**
![Cookie_Login](public/results/cookie_logout.png)
**Database**
![DB_Login](public/results/db_after_logout.png)
---

## 3. Cấu trúc thư mục
```plaintext
cookie_session_auth/
 ├── models
 │    └── User.js
 ├── routes
 │    └── auth.js
 ├── public/
 │    └── results/
 │         ├── cookie_login.png
 │         ├── cookie_logout.png
 │         ├── cookie_session_auth.png
 │         ├── db_after_login.png
 │         ├── db_after_logout.png
 │         ├── db_after_register_sessions.png
 │         ├── db_after_register_user.png
 │         ├── login.png
 │         ├── logout.png
 │         ├── profile_login.png
 │         └── register.png
 ├── app.js
 ├── package-lock.json
 ├── package.json
 └── README.md
```
## Credit


This project was created by [Kevinkien25](https://github.com/Kevinkien25)