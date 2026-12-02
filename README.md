# BÀI TẬP LỚN - LẬP TRÌNH WEB

| | |
|---|---|
| **Họ và tên** | Trần Ngọc Minh |
| **Mã sinh viên** | K235480106050 |
| **Lớp** | K59KTP.K01 |
| **Học phần** | Lập trình Web |
| **Website 1** | https://web1.<DOMAIN_CUA_BAN> |
| **Website 2** | https://web2.<DOMAIN_CUA_BAN> |

## Mục lục
- [Bài tập 1: Hạ tầng máy chủ và đa tên miền](#bài-tập-1-hạ-tầng-máy-chủ-và-đa-tên-miền)
- [Bài tập 2: Xây dựng và tích hợp API](#bài-tập-2-xây-dựng-và-tích-hợp-api)

---

# Bài tập 1: Hạ tầng máy chủ và đa tên miền

## Bước 1. Thiết lập môi trường Linux ảo hóa (VMware)

Tạo máy ảo Ubuntu trên VMware Workstation, cấp tối thiểu 2 CPU, 4 GB RAM, 30 GB ổ đĩa, card mạng NAT/Bridged.

> 📸 *Chèn ảnh:* `![Máy ảo Ubuntu](images/01-vmware-ubuntu.png)`

## Bước 2. Cài đặt Docker và Docker Compose

```bash
sudo apt update && sudo apt install -y ca-certificates curl
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER && newgrp docker
docker --version
docker compose version
```

> 📸 *Chèn ảnh:* `![Phiên bản Docker](images/02-docker-version.png)`

## Bước 3. Tạo cấu trúc dự án

```
BTL_Web_TranNgocMinh_K235480106050/
├── docker-compose.yml
├── .env
├── nginx/default.conf
├── site1/index.html
├── site2/index.html
├── nodered/data/
├── README.md
└── images/
```

> 📸 *Chèn ảnh:* `![Cấu trúc thư mục](images/03-cau-truc.png)`

## Bước 4. Viết docker-compose.yml

Khởi chạy 5 dịch vụ: `nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`.

```yaml
services:
  nginx:
    image: nginx:alpine
    container_name: nginx
    ports: ["80:80"]
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./site1:/usr/share/nginx/site1:ro
      - ./site2:/usr/share/nginx/site2:ro
    depends_on: [nodered]
    restart: unless-stopped

  nodered:
    image: nodered/node-red:latest
    container_name: nodered
    ports: ["1880:1880"]
    volumes:
      - ./nodered/data:/data
    restart: unless-stopped

  mariadb:
    image: mariadb:11
    container_name: mariadb
    environment:
      MARIADB_ROOT_PASSWORD: rootpass123
      MARIADB_DATABASE: btl_web
    volumes:
      - mariadb_data:/var/lib/mysql
    restart: unless-stopped

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin
    environment:
      PMA_HOST: mariadb
    ports: ["8080:80"]
    depends_on: [mariadb]
    restart: unless-stopped

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    command: tunnel --no-autoupdate run --token ${TUNNEL_TOKEN}
    depends_on: [nginx]
    restart: unless-stopped

volumes:
  mariadb_data:
```

> 📸 *Chèn ảnh:* `![docker-compose.yml](images/04-docker-compose.png)`

## Bước 5. Tạo Cloudflare Tunnel

1. Đăng nhập Cloudflare Zero Trust → **Networks → Tunnels → Create a tunnel**.
2. Chọn **Cloudflared**, đặt tên tunnel, chọn môi trường **Docker** và copy token.
3. Tạo file `.env`: `TUNNEL_TOKEN=<token>`.
4. Tab **Public Hostname**, thêm 2 tên miền phụ:

| Hostname | Service |
|---|---|
| `web1.<DOMAIN_CUA_BAN>` | `http://nginx:80` |
| `web2.<DOMAIN_CUA_BAN>` | `http://nginx:80` |

> 📸 *Chèn ảnh:* `![Cloudflare Tunnel Healthy](images/05-tunnel.png)`

## Bước 6. Cấu hình Nginx cho 2 website (Virtual Host)

```nginx
# Website 1
server {
    listen 80;
    server_name web1.<DOMAIN_CUA_BAN>;
    root /usr/share/nginx/site1;
    index index.html;
}

# Website 2
server {
    listen 80;
    server_name web2.<DOMAIN_CUA_BAN>;
    root /usr/share/nginx/site2;
    index index.html;
}
```

> 📸 *Chèn ảnh:* `![nginx.conf](images/06-nginx-conf.png)`

## Bước 7. Khởi chạy hệ thống

```bash
docker compose up -d
docker ps
```

> 📸 *Chèn ảnh:* `![docker ps](images/07-docker-ps.png)`

## Bước 8. Mã nguồn Website 1

```html
<!DOCTYPE html>
<html lang="vi"><head><meta charset="UTF-8">
<title>Website 1 - Trần Ngọc Minh - K235480106050</title></head>
<body>
  <h1>Website 1 - Bài tập lớn Lập trình Web</h1>
  <p>Họ và tên: <b>Trần Ngọc Minh</b></p>
  <p>Mã sinh viên: <b>K235480106050</b></p>
  <p>Lớp: <b>K59KTP.K01</b></p>
  <p>Học phần: <b>Lập trình Web</b></p>
</body></html>
```

## Kết quả Bài tập 1

> 📸 *Chèn ảnh:* `![Website 1](images/08-web1.png)`
> 📸 *Chèn ảnh:* `![Website 2 (chưa gọi API)](images/09-web2.png)`

## Tổng kết và bài học kinh nghiệm (Bài tập 1)

**Lỗi đã gặp và cách khắc phục** *(sửa lại theo đúng lỗi bạn gặp thực tế)*

| Lỗi | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Cloudflare báo 502 Bad Gateway | Đặt service là `localhost` nên cloudflared không thấy nginx | Đổi thành `http://nginx:80` (dùng tên container trong cùng network Docker) |
| Hai tên miền hiện cùng một trang | `server_name` sai hoặc chưa reload nginx | Sửa `server_name`, chạy `docker compose restart nginx` |
| `permission denied` khi chạy docker | User chưa thuộc nhóm docker | `sudo usermod -aG docker $USER` rồi đăng nhập lại |

**Kiến thức rút ra:** hiểu mạng nội bộ của Docker Compose, cơ chế Virtual Host của Nginx, cách Cloudflare Tunnel công khai dịch vụ mà không cần mở cổng hay IP tĩnh.

---

# Bài tập 2: Xây dựng và tích hợp API

## Bước 1. Xây dựng API bằng Node-RED

Truy cập `http://<IP-VM>:1880`, tạo flow gồm 3 node: **http in** → **function** → **http response**.

- http in: Method `GET`, URL `/api/tacke`
- function: sắp xếp danh sách giảm dần theo `money` và tính tổng
- http response: Status code `200`

```javascript
let dssv = [
  {name: 'Cốp', money: 123},
  {name: 'David', money: 456},
  {name: 'Trần Ngọc Minh', money: 789}
];
// Thuật toán: sắp xếp giảm dần theo money, tính tổng
dssv.sort((a, b) => b.money - a.money);
let tong = dssv.reduce((s, x) => s + x.money, 0);
msg.payload = { ok: 1, msg: 'thành công', tong: tong, dssv: dssv };
msg.headers = {'Content-Type': 'application/json'};
return msg;
```

> 📸 *Chèn ảnh:* `![Flow Node-RED](images/10-nodered-flow.png)`

Kiểm thử cục bộ:

```bash
curl http://localhost:1880/api/tacke
```

> 📸 *Chèn ảnh:* `![curl kết quả](images/11-curl.png)`

## Bước 2. Định tuyến API qua Nginx (Reverse Proxy)

Thêm `location /api/` vào server của Website 2:

```nginx
server {
    listen 80;
    server_name web2.<DOMAIN_CUA_BAN>;
    root /usr/share/nginx/site2;
    index index.html;

    location /api/ {
        proxy_pass http://nodered:1880/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        add_header Access-Control-Allow-Origin * always;
    }
}
```

```bash
docker compose restart nginx
```

Nhờ `proxy_pass`, trình duyệt gọi API cùng domain, cùng giao thức HTTPS với trang web nên không gặp lỗi CORS hay Mixed Content.

> 📸 *Chèn ảnh:* `![API qua domain](images/12-api-domain.png)`

## Bước 3. Tích hợp Frontend (fetch API)

```html
<button onclick="loadData()">Tải danh sách</button>
<p id="msg"></p>
<table id="tbl"><thead><tr><th>STT</th><th>Tên</th><th>Money</th></tr></thead><tbody></tbody></table>
<script>
async function loadData(){
  const msg = document.getElementById('msg');
  try{
    const res = await fetch('/api/tacke');
    const data = await res.json();
    msg.textContent = data.msg + ' - Tổng money: ' + data.tong;
    const tb = document.querySelector('#tbl tbody');
    tb.innerHTML = '';
    data.dssv.forEach((sv,i)=>{
      tb.innerHTML += `<tr><td>${i+1}</td><td>${sv.name}</td><td>${sv.money}</td></tr>`;
    });
  }catch(e){ msg.textContent = 'Lỗi: ' + e; }
}
</script>
```

(Mã đầy đủ ở `site2/index.html`, có đủ họ tên, MSSV, lớp, học phần.)

## Kết quả Bài tập 2

> 📸 *Chèn ảnh:* `![Website 2 gọi API](images/13-web2-api.png)`

## Tổng kết và bài học kinh nghiệm (Bài tập 2)

| Lỗi | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Lỗi CORS khi gọi API | Gọi sang origin khác (port 1880) | Dùng `proxy_pass` để API cùng domain với web |
| Mixed Content | Trang HTTPS gọi API HTTP | Dùng đường dẫn tương đối `/api/tacke` |
| API trả 404 | URL http in không khớp / chưa Deploy | Kiểm tra `/api/tacke`, bấm Deploy |

**Kiến thức rút ra:** xây dựng RESTful API bằng Node-RED, cơ chế reverse proxy, cách dùng `fetch` bất đồng bộ để hiển thị dữ liệu JSON lên giao diện.
