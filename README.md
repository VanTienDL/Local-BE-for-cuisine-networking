# Local BE for Cuisine Networking

Đây là backend server phục vụ cho dự án **Mạng xã hội về ẩm thực** – một nền tảng kết nối những người yêu ẩm thực, chia sẻ công thức, bài viết và tương tác với nhau.

Dự án tập trung xây dựng hệ thống backend theo hướng **module hóa**, dễ mở rộng, phù hợp cho mô hình **full-stack / microservice** trong môi trường local hoặc deploy sau này.

---

## ✨ Mục tiêu dự án

- Xây dựng backend API cho nền tảng mạng xã hội ẩm thực
- Tách module rõ ràng theo từng nghiệp vụ, route và database tương ứng
- Dễ dàng mở rộng, bảo trì và tích hợp gateway
- Scaling và microservices

---

## 🛠️ Công nghệ sử dụng

- **Node.js**
- **Express.js**
- RESTful API, Socket.IO và RabbitMQ để làm message broker
- Kiến trúc module / service-based
- Gateway cho client & admin hỗ trợ check token JWT và phân quyền
- Hỗ trợ phát triển local
- Kết nối với MongoDB Atlas và có thể scale theo từng cặp database-service riêng

---

## 📁 Cấu trúc thư mục chính
<img width="1923" height="1893" alt="Biểu đồ không có tiêu đề drawio (3)" src="https://github.com/user-attachments/assets/7a99ade5-2ad7-4230-a90c-f9143ec0a4cb" />

- BackEnd_auth/ # Xác thực & phân quyền
- BackEnd_user/ # Quản lý người dùng
- BackEnd_post/ # Bài đăng / nội dung
- BackEnd_recipe/ # Công thức món ăn
- BackEnd_notify/ # Thông báo realtime
- BackEnd_static/ # Stactictis, thống kê cho admin web

- gateway/ # API Gateway cho client
- gatewayAdmin/ # Gateway cho admin
- Ngoài ra còn có FrontEnd/ để test tạm có thể test bằng Postman hoặc Swagger cũng được

## 📁 Reproducibility
- B1: git clone https://github.com/VanTienDL/Local-BE-for-cuisine-networking.git
    cd Local-BE-for-cuisine-networking
- B2: npm install và cấu hình .env cần thiết
- B3: npm start từng folder server hoặc tự cấu hình tự động hóa

## Deployed & client android
Tham khảo: https://github.com/catarena2608/full_mobile

