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

## Sửa xung đột IP mạng Docker (27/11/2026)

Bản trước Docker tự cấp IP container `192.168.0.2`. Điều này **có thể** xung đột mạng LAN/VLAN (cần kiểm tra subnet thật của network cũ).

Compose đã chuyển sang một Docker bridge riêng:

- Network: `10.250.194.0/28`
- Container IP: `10.250.194.2`
- Web port duy nhất trên Docker host: `18894:18894/tcp`
- **KHÔNG thay IP LAN `192.168.20.194` của Docker host.**
- Chưa thể xác minh dải `10.250.194.0/28` thực sự chưa bị dùng trên host; nếu Docker báo `Pool overlaps with other one on this address space`, kiểm tra `docker network inspect` và chọn dải khác không giao nhau.

### Áp dụng trên Portainer

1. `Stacks` > `next-ai-draw-io` > **Pull and redeploy** để lấy Compose mới trên GitHub.
2. Kiểm tra `Containers` > `next-ai-draw-io` > IP Address: dự kiến `10.250.194.2`.
3. Kiểm tra các network: `docker network ls`; đặc biệt `next-ai-draw-io_default` là mạng mặc định cũ có thể còn tồn tại và tiếp tục chiếm route.
4. Nếu thấy mạng cũ `next-ai-draw-io_default`, kiểm tra trước khi xóa:
   ```bash
   docker network inspect next-ai-draw-io_default \
     --format '{{json .IPAM.Config}} | Containers: {{len .Containers}}'
   ```
   **Chỉ khi Containers: 0** và chắc chắn đó là network cũ của đúng Stack này, mới chạy:
   ```bash
   docker network rm next-ai-draw-io_default
   ```
   Nếu network còn container đang sử dụng, KHÔNG cưỡng bức xóa; trước tiên dừng đúng ứng dụng/Stack đang giữ kết nối. KHÔNG chạy `docker network prune` hoặc xóa toàn bộ network trên host.

### Chẩn đoán nếu tất cả IP trong LAN cùng bị ảnh hưởng

```bash
docker network ls
docker network inspect next-ai-draw-io_default
ip -4 route
ip -4 addr
docker ps --filter name=next-ai-draw-io --format 'table {{.Names}}\t{{.Ports}}'
```

Nếu route trùng VLAN còn tồn tại, hãy xử lý network cũ trước; đổi IP container **không tự xóa route của bridge cũ**. Nếu lỗi vẫn xảy ra sau khi network cũ đã được xóa, phải xác minh gateway, VLAN, firewall và IP thực tế của Docker host; không kết luận nguyên nhân chỉ bằng container IP.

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
