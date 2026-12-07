# Bài 1 — Cấu hình Nginx Reverse Proxy cơ bản

Cấu hình mẫu nằm trong file `default`; có thể đặt tại `/etc/nginx/sites-available/default` trên Ubuntu. Sau khi áp dụng, kiểm tra cú pháp bằng `sudo nginx -t`, rồi reload Nginx bằng `sudo systemctl reload nginx`.

`proxy_pass http://127.0.0.1:3000;` chuyển tiếp request mà Nginx nhận được ở port 80 đến ứng dụng backend đang lắng nghe tại port 3000 trên cùng máy. Nginx đóng vai trò reverse proxy nên người dùng truy cập domain ở port 80, không cần chỉ định port 3000.

Nếu ứng dụng ở port 3000 dừng và Nginx không kết nối được upstream, Nginx thường trả về **HTTP 502 Bad Gateway**. Đây không phải redirect: Nginx đang cố chuyển tiếp request nhưng upstream không phản hồi/kết nối được.
