# Bài 4 – Spring Boot và Prometheus trong Docker Compose

[Compose](docker-compose.yml) tạo hai dịch vụ trên mạng mặc định. Docker DNS phân giải tên `ecommerce-api` thành địa chỉ nội bộ của container ứng dụng. Prometheus lấy dữ liệu tại `http://ecommerce-api:8080/actuator/prometheus`. Backend không có mục `ports`, còn giao diện Prometheus chỉ được công bố tại `127.0.0.1:9090` trên máy chủ.

## 1. Đóng gói ứng dụng

Giữ Bai2 và Bai4 cạnh nhau. Bài này tái sử dụng ứng dụng Spring Boot của Bài 2 làm API mẫu. Dockerfile trong Bai2 dùng file JAR được Gradle tạo. Từ thư mục Bai4, chạy với JDK 17.

```bash
cd ../Bai2
sh gradlew bootJar
cd ../Bai4
```

Trên Windows dùng `.\gradlew.bat bootJar` thay cho `sh gradlew bootJar`.

## 2. Khởi động và nạp cấu hình

Dừng các bài khác đang dùng cổng 9090. Tại Bai4, chạy các lệnh sau.

```bash
docker compose config -q
docker compose up -d --build
docker compose ps
```

Khi tạo container, Compose áp dụng bind mount `./prometheus.yml:/etc/prometheus/prometheus.yml:ro`. Đây là cách nạp file [prometheus.yml](prometheus.yml) từ host vào container ở chế độ chỉ đọc. Prometheus đọc file bằng `--config.file=/etc/prometheus/prometheus.yml`.

Sau 15–30 giây, vào [Targets](http://127.0.0.1:9090/targets). Job `backend` phải báo **UP**. Truy vấn `up{job="backend"}` phải có giá trị 1.

## 3. Nạp lại sau khi sửa file

Với cấu hình này, sửa file trên host không tự kích hoạt reload. Không cần restart khi container đã thấy nội dung mới. Cờ `--web.enable-lifecycle` cho phép gọi API nạp lại cấu hình. Chạy trong Bash tại Bai4.

```bash
docker compose exec -T prometheus promtool check config /etc/prometheus/prometheus.yml &&
curl -fsS -X POST -w 'HTTP %{http_code}\n' http://127.0.0.1:9090/-/reload
```

HTTP 200 cho biết Prometheus đã chấp nhận cấu hình. Kiểm tra lại Targets. Nếu trình soạn thảo thay thế file khiến bind mount vẫn trỏ tới bản cũ, so sánh bằng `docker compose exec prometheus cat /etc/prometheus/prometheus.yml`. Khi đó chạy `docker compose up -d --force-recreate prometheus` để gắn lại file.

API lifecycle cũng cho phép dừng Prometheus, vì vậy tránh công khai cổng quản trị ra Internet. Kết thúc bài bằng `docker compose down`.

[Tài liệu Prometheus về reload](https://prometheus.io/docs/prometheus/latest/management_api/#reload)
