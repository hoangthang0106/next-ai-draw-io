# IT-MANAGER — Cài Next AI Draw.io trên Portainer (TCP 18894)

Repo triển khai: https://github.com/hoangthang0106/next-ai-draw-io

## Portainer Git Stack

1. Portainer > **Stacks** > **Add stack** > **Git repository**.
2. Đặt tên Stack: `next-ai-draw-io`.
3. Repository URL: `https://github.com/hoangthang0106/next-ai-draw-io`.
4. Repository reference: `refs/heads/main`.
5. Compose path: `docker-compose.yml`.
6. (Tùy chọn) Trong **Environment variables**, thêm `ADMIN_PASSWORD` với mật khẩu mạnh do bạn tự chọn. Nếu không đặt, trang `/admin` bị tắt.
7. Bấm **Deploy the stack**, chờ image tải về, rồi mở `http://192.168.20.194:18894/`.

## Cấu hình xác nhận

- Chỉ xuất bản **TCP `18894:18894`** (HOST_PORT = CONTAINER_PORT).
- `PORT=18894` để tiến trình Next.js nghe ngay bên trong container trên cổng 18894, không chỉ chuyển đổi cổng Docker.
- Image: `ghcr.io/dayuanjiang/next-ai-draw-io:latest` (upstream **chính thức**, không build từ source fork).
- Draw.io editor được đóng gói sẵn trong image, không cần thêm dịch vụ `jgraph/drawio`.
- Volume Docker `next_ai_drawio_data` lưu cấu hình trang quản trị `/app/data`. Giữ volume này khi redeploy.
- Không cần file `.env` trong Git repository, không cần bật relative path volumes.

## Cấu hình AI

Ứng dụng có thể mở và chỉnh draw.io mà không cần API key. Để **vẽ bằng AI**, mở biểu tượng **Settings** trong ứng dụng, chọn nhà cung cấp AI / model và nhập API key riêng trên trình duyệt.

Hoặc dùng trang `http://192.168.20.194:18894/admin` sau khi thêm biến `ADMIN_PASSWORD` trong Portainer để cấu hình model cho người dùng trên server.

- **Không** commit API key hoặc mật khẩu vào Git.
- Phần mềm mã nguồn mở; dịch vụ AI thông qua API có thể tính phí.
- Nếu kết nối Ollama chạy ở máy khác, dùng IP/DNS thật của máy Ollama, không dùng `localhost` vì container có không gian mạng riêng.

## Kiểm tra và khắc phục sự cố

Trên Docker host chạy:
```bash
docker ps --filter name=next-ai-draw-io
docker logs --tail=100 next-ai-draw-io
docker exec next-ai-draw-io sh -c 'echo "PORT=$PORT HOSTNAME=$HOSTNAME"'
curl -I --max-time 10 http://127.0.0.1:18894/
```

Nếu có lỗi `port is already allocated`: `18894/tcp` đã bị ứng dụng khác chiếm trên cùng Docker host. Kiểm tra với `sudo ss -lntp | grep ':18894'` và `docker ps --format 'table {{.Names}}\t{{.Ports}}'`.

Nếu trang `/admin` chỉ đọc hoặc không lưu được: kiểm tra quyền ghi volume `next_ai_drawio_data` tại `/app/data` (app chạy bằng UID 1001).

Để cập nhật: Portainer > Stacks > `next-ai-draw-io` > **Pull and redeploy** > bật **Re-pull image and redeploy**. Không xóa volume.

**Ghi chú:** Git repo là bản fork để quản lý cấu hình cài đặt; image lấy từ dự án chính thức. Muốn áp dụng thay đổi code riêng trong fork, phải build và phát hành image riêng, không chỉ Pull and redeploy.
