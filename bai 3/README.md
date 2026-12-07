# Bài 3 — HTTPS với Let's Encrypt và Certbot

## Cài đặt trên Ubuntu

```bash
sudo apt update
sudo apt install -y nginx certbot python3-certbot-nginx
```

## Cấp chứng chỉ và để Certbot sửa cấu hình Nginx

Đảm bảo DNS của `api.my-ecommerce.com` trỏ tới public IP của VPS, Nginx đang chạy và firewall/security group cho phép TCP 80/443. Sau đó chạy:

```bash
sudo certbot --nginx -d api.my-ecommerce.com --redirect
```

Certbot sẽ kiểm tra quyền kiểm soát domain qua HTTP-01, lấy chứng chỉ, cấu hình Nginx để dùng HTTPS và redirect HTTP. Lệnh không thể hoàn tất cho domain giả/chưa trỏ tới VPS.

## Cấu hình Nginx viết tay

File `default` đi kèm là mẫu đặt tại `/etc/nginx/sites-available/default`. Nó chuyển HTTP sang HTTPS, trỏ tới `fullchain.pem` và `privkey.pem`, rồi proxy request tới API ở `127.0.0.1:8080`. Chỉ dùng cấu hình HTTPS sau khi Certbot đã cấp chứng chỉ và các file dưới `/etc/letsencrypt/live/api.my-ecommerce.com/` tồn tại.

Kiểm tra và nạp lại sau khi chỉnh cấu hình:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## Tự động gia hạn

Certbot cài cơ chế tự gia hạn theo gói (cron hoặc systemd timer). Trên Ubuntu dùng systemd, bật timer và kiểm tra lịch:

```bash
sudo systemctl enable --now certbot.timer
systemctl list-timers --all | grep certbot
sudo certbot renew --dry-run
```

`renew --dry-run` kiểm tra luồng gia hạn bằng môi trường thử nghiệm. Nếu timer đã được package bật sẵn thì lệnh `enable --now` vẫn có thể chạy an toàn; không tạo thêm cronjob trùng lặp. Gia hạn chỉ chạy khi chứng chỉ đủ gần ngày hết hạn.

## Lưu ý

Mẫu domain là `api.my-ecommerce.com`; thay bằng domain thật do bạn kiểm soát và bảo đảm DNS cùng cổng 80/443 có thể truy cập từ Internet. Bài tập này chỉ chuẩn bị nội dung mẫu; chưa cấp chứng chỉ thật.
