# Bài 2 — Định tuyến request đến API Gateway

File `default` là cấu hình server block Nginx mẫu, đặt tại `/etc/nginx/sites-available/default` trên Ubuntu.

- `location /api/` proxy request `/api/...` đến `127.0.0.1:8080`. Vì `proxy_pass` không có URI ở phần sau host (không có dấu `/` cuối), path request được giữ nguyên; ví dụ `/api/orders` vẫn đến backend là `/api/orders`.
- `location /` nhận các path còn lại và proxy đến Frontend tại `127.0.0.1:3000`.
- `Host` giữ hostname ban đầu, `X-Real-IP` chuyển IP client trực tiếp, còn `X-Forwarded-For` nối IP client vào chuỗi địa chỉ proxy.

Nếu thiếu `X-Forwarded-For`, ứng dụng backend thường chỉ thấy địa chỉ peer trực tiếp đang kết nối tới nó. Vì Nginx và API Gateway đều chạy trên cùng máy trong bài này, địa chỉ đó là loopback (thường `127.0.0.1`), không phải IP của người dùng. Backend chỉ nên tin header forwarded từ reverse proxy đáng tin cậy.

Áp dụng cấu hình: `sudo nginx -t` rồi `sudo systemctl reload nginx`.
