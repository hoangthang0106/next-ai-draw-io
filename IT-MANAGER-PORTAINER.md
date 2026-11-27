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

## Khắc phục sự cố mất kết nối LAN khi triển khai (27/11/2026)

Người triển khai xác nhận: sau khi cài bản Compose cũ, nhiều IP/ứng dụng LAN không truy cập được; **xóa Stack Next AI Draw.io thì các ứng dụng trở lại bình thường**. Khi container chạy, Portainer từng hiện IP `192.168.0.2`. Đây là bằng chứng sự cố có liên quan tới việc tạo Stack/network, nhưng chưa xác nhận subnet mask hay root cause cụ thể.

**Compose hiện tại KHÔNG tạo Docker network riêng** nữa. Dòng `network_mode: bridge` gắn container vào network **`bridge` của Docker host** đang tồn tại (`172.17.0.0/16` theo ảnh Portainer), do đó không bổ sung bridge hoặc route cho subnet mới. Container nhận IP `172.17.0.x` tự động; không khóa vào một IP cụ thể.

- Web public: **`18894:18894/tcp`**, đúng quy ước host port bằng container port.
- IP LAN Docker host giữ nguyên: **`192.168.20.194`**.
- Dữ liệu admin trong volume `next_ai_drawio_data`, không bị xóa khi gỡ Stack nếu không chọn xóa volumes.
- Không thực hiện `docker network prune`, xóa network các Stack khác, hay đổi IP LAN của host.
- Default `bridge` là mạng dùng chung; giải pháp này ưu tiên tránh sinh subnet mới hơn cô lập network riêng. Nếu về sau cần cô lập, phải kiểm kê subnet LAN/VLAN và Docker trước khi tạo network.

### Cài lại để kiểm chứng (sau khi kết nối LAN đã phục hồi)

1. Dùng đúng Portainer Git Stack từ repo, nhánh `main`, path `docker-compose.yml` (không dán Compose cũ từ cache).
2. Kiểm tra trong Portainer > Containers > `next-ai-draw-io` > Network phải là `bridge`, IP trong dải `172.17.0.0/16` theo host hiện tại; **không phải `192.168.0.2` hoặc `10.250.194.2`**.
3. Mở `http://192.168.20.194:18894/` và thử truy cập một dịch vụ LAN khác ngay khi container chạy.
4. Nếu LAN lại mất kết nối, gỡ đúng Stack này để khôi phục, không thay network của các ứng dụng khác. Sau đó kiểm tra host `ip -4 route`, `docker network ls`, `sudo ss -lntp`, `docker ps` trước khi tiếp tục.

### Kiểm tra mạng trước và sau (read-only)

```bash
ip -4 route
docker network ls
docker network inspect bridge --format '{{range .IPAM.Config}}{{.Subnet}} gateway={{.Gateway}}{{end}}'
docker ps -a --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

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
