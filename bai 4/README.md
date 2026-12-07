# Bài 4 — Tối ưu upload, Gzip và reload an toàn

## Các cấu hình mẫu

- `gzip-http.conf`: thêm các directive vào bên trong khối `http { }` trong `/etc/nginx/nginx.conf`. Gzip nén các kiểu nội dung văn bản đã liệt kê trước khi gửi về client.
- `upload-server.conf`: thêm vào `server { }` của website cần nhận upload. `10m` cho phép request body tối đa 10 MB; cần chỉnh thêm ở application/backend nếu backend có giới hạn thấp hơn.

## Quy trình cập nhật an toàn

```bash
sudo nginx -t
sudo systemctl reload nginx
```

`nginx -t` kiểm tra cú pháp và các file được tham chiếu. Hãy chạy lệnh này trước khi reload; nếu báo lỗi thì sửa cấu hình và chưa reload.

`systemctl reload nginx` yêu cầu Nginx nạp cấu hình mới theo cách graceful: master kiểm tra cấu hình, mở worker mới với cấu hình mới và cho worker cũ hoàn tất các kết nối hiện có trước khi thoát. Đây là cách phù hợp để áp dụng thay đổi mà không dừng dịch vụ phục vụ request.

`systemctl restart nginx` dừng rồi khởi động dịch vụ. Trong lúc dừng, kết nối/request đang phục vụ có thể bị ngắt hoặc gặp gián đoạn ngắn, nên tránh dùng cho thay đổi cấu hình production nếu chỉ cần reload.

Thứ tự nên dùng: `nginx -t` trước, sau đó `systemctl reload nginx`.
