# Nginx 配置说明（通用部署模板）

> **仅供参考，按实际要求和环境来操作。**
>
> 适用：本系统生产部署（主机 nginx 1.24 + web 容器 nginx + gateway）。
> 快照：2026-12-13。文中域名、证书路径、桶名均为示例，按自己的部署替换。
>
> 主机层配置不在应用包内，改动流程见 §12.2。
>
> 示例代码用于说明结构，不保证与线上逐字一致；单一事实源是构建进 web 镜像的
> nginx 配置与主机上的 `nginx -T`。改完线上请回写本文。

## 目录

0. 快速上线（10 分钟）
1. 两层 nginx，各管一段
2. 前置条件
3. 主机层文件组织
4. 容器层 nginx 配置
5. 图片域名接 S3 / MinIO
6. HTTPS 证书
7. 从零配置到上线（步骤）
8. 上线验收
9. 新增域名 / 新站点模板
10. 安全基线加固
11. 项目专属优化点
12. 排障
13. 运维与反模式

> 时间紧时按这条走：§2 前置 → §7 步骤 → §8 验收；加固项在 §10，
> 项目相关优化在 §11。

| 角色 | 先读 | 再读 |
| --- | --- | --- |
| 运维上线 | §0 → §2 → §7 → §8 | §12 排障、§13 运维 |
| 开发/改配置 | §1 → §3 → §4 → §5 | §10 加固、§11 优化 |
| 安全审计 | §10 | §13.4 反模式 |

## 0. 快速上线（10 分钟）

只列顺序，细节点回对应章节：

1. 四条域名 A 记录，`dig +short <domain>` 确认（§2）
2. 起栈，确认 `WEB_PORT` / `GATEWAY_PORT`（§7 步骤 1–2）
3. **只写 80 block**，`nginx -t && systemctl reload nginx`（§3.1、§7 步骤 3–4）
4. `certbot certonly --webroot` 签证书（§6）
5. 补 443 block 与默认站点，再 `nginx -t && reload`（§3.2–3.5、§7 步骤 6）
6. 按 §8 验收；安全头与 TLS 加固按 §10 补齐

**顺序不能反**：证书文件还不存在时不要写 443 block，`nginx -t` 会直接失败。

## 1. 两层 nginx，各管一段

请求不是一层 nginx 转发到底，而是两层：

```
浏览器 / API 客户端
        │ 443 (TLS)
        ▼
主机 nginx（/etc/nginx/conf.d/*.conf）
  域名分流 · TLS 终止 · IP 限流 · ACME
        │ 127.0.0.1:${WEB_PORT}（compose 默认 5175，可按 .env 调整）
        ▼
web 容器 nginx（构建进 web 镜像）
  SPA 静态资源 · /api /v1 /oss
        │ gateway:8080（compose 内网）
        ▼
gateway
```

| 层 | 配置位置 | 职责 | 发布方式 |
| --- | --- | --- | --- |
| 主机层 | `/etc/nginx/conf.d/` | 域名与证书、TLS、限流、80→443、图片域名反代 MinIO | 手工维护，改动前先备份 |
| 容器层 | web 镜像内 `/etc/nginx/conf.d/default.conf` | SPA 回退、`/api` `/v1` `/oss` 反代、请求体上限、SSE 超时 | 随 web 镜像发布 |

另有一个旁路：

- `location = /health` 在主机层直接反代 `127.0.0.1:${GATEWAY_PORT}/readyz`
  （compose 默认 8089），不经过 web 容器，用于负载均衡/监控探活。

## 2. 前置条件

1. 域名 A 记录已指向服务器：

   | 域名（示例） | 用途 |
   | --- | --- |
   | `www.example.com` | 控制台 / 官网（前端 SPA） |
   | `api.example.com` | OpenAI/Anthropic/Gemini 兼容 API，只服务 `/v1` `/api` `/oss` |
   | `pay.example.com` | 支付回调，建议**绕过 CDN** 直连源站 |
   | `image.example.com` | 图片公开读域名，反代 MinIO |

2. 服务器已装 `nginx` 与 `certbot`，80/443 对公网放行：

   ```bash
   sudo apt update && sudo apt install -y nginx certbot dnsutils
   sudo ufw allow 80,443/tcp    # 云服务器还要在安全组放行
   dig +short www.example.com api.example.com pay.example.com image.example.com
   ```

3. 栈已起来：`docker compose ... up -d` 或离线包 `./start.sh`。
   - web 容器映射 `${WEB_PORT}:80`；
   - gateway 只绑 `127.0.0.1:${GATEWAY_PORT}`，**不要**改成 `0.0.0.0`
     （会绕过统一入口和 `/oss` 防刷）。

**端口约定**：nginx 配置里不能展开 shell 变量，下文示例用 `5173` / `8089`
（对应 `.env` 的 `WEB_PORT` / `GATEWAY_PORT`），照抄时按自己的值替换。
4. `/var/www/certbot` 目录存在（ACME webroot，见 §6）。

## 3. 主机层文件组织

```
/etc/nginx/
├── nginx.conf                       # 发行版默认，保持 include conf.d/*.conf
└── conf.d/
    ├── 00-reject-unknown-https.conf # 未知域名 443 兜底 403
    ├── 01-image.conf                # 图片域名 → MinIO
    └── site.conf                    # www / api / pay 三个业务站点
```

约定：

- **一个域名组一个文件**，文件名用 `NN-` 前缀控制加载顺序；
- `server_tokens off;` 写在业务站点文件顶部（http 上下文）；
- 所有 443 站点必须使用**同一个** `ssl_session_cache` 名称和大小
  （本文统一 `shared:SSL:20m`），否则 reload 直接报
  `size 20971520 conflicts with a previously declared size`；
- 注释写“为什么”，不写“是什么”。

### 3.1 80 端口：ACME 例外 + 全量 308

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name www.example.com api.example.com pay.example.com;

    # 证书续期必须走明文 80，且要在 308 之前命中
    location ^~ /.well-known/acme-challenge/ {
        root /var/www/certbot;
        default_type text/plain;
        try_files $uri =404;
    }

    location / {
        return 308 https://$host$request_uri;
    }
}
```

图片域名有同样的 80 block，单独放在 `01-image.conf`。

### 3.2 公共反代参数（每个 443 站点都抄这一段）

```nginx
# 上游长连接：必须 proxy_http_version 1.1 + Connection 头，keepalive 才生效
upstream oho_backend {
    server 127.0.0.1:5173;   # = .env 的 WEB_PORT
    keepalive 128;
    keepalive_requests 10000;
    keepalive_timeout 120s;
}

map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      '';
}
```

```nginx
proxy_http_version 1.1;
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $remote_addr;   # 边缘节点，覆盖而非追加
proxy_set_header X-Forwarded-Proto https;
proxy_set_header X-Forwarded-Host $host;
proxy_set_header X-Forwarded-Port 443;
proxy_set_header X-Request-ID $request_id;       # 与网关日志串联排障
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection $connection_upgrade;
proxy_set_header Accept-Encoding "";             # 上游不压缩，交给 nginx 统一 gzip
proxy_socket_keepalive on;

proxy_connect_timeout 15s;
proxy_read_timeout 3600s;    # 覆盖长流；容器层还有更细的 7300s
proxy_send_timeout 3600s;
proxy_buffering off;         # SSE 不能缓冲
proxy_request_buffering off; # 大请求体直透，不落临时盘
proxy_cache off;
proxy_intercept_errors off;  # 上游错误体原样透传，不换成 nginx 错误页
```

同时配置 gzip（在业务站点文件的 http 上下文里）：

```nginx
gzip_vary on;
gzip_proxied any;
gzip_comp_level 5;
gzip_min_length 1024;
gzip_types text/plain text/css text/javascript application/json
           application/javascript application/xml application/rss+xml image/svg+xml;
```

> 若前面还有 CDN / 负载均衡：必须加 `set_real_ip_from` + `real_ip_header`，
> 并把 `X-Forwarded-For` 改成 `$proxy_add_x_forwarded_for`；否则
> `$binary_remote_addr` 是 CDN 回源 IP，限流会按 CDN 节点聚合。

### 3.3 限流

```nginx
limit_conn_zone $binary_remote_addr zone=sub2api_conn:20m;
limit_req_zone  $binary_remote_addr zone=sub2api_auth:20m rate=10r/s;
limit_req_zone  $binary_remote_addr zone=sub2api_api:40m  rate=120r/s;
```

| 位置 | 规则 | 原因 |
| --- | --- | --- |
| 登录/注册/MFA | `10r/s burst=30` | 挡撞库与验证码刷量 |
| 普通 API | `120r/s burst=240` | 正常用户远低于此；挡单 IP 刷量 |
| 每站点并发 | `limit_conn 200` | 防止单 IP 占满 worker 连接 |
| `pay` 站点 | 不加限流 | 支付回调不能误伤 |

### 3.4 三个业务站点

**www（控制台 / 官网）**

```nginx
server {
    listen 443 ssl http2;
    server_name www.example.com;

    ssl_certificate     /etc/letsencrypt/live/www.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/www.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:SSL:20m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    client_header_timeout 15s;
    client_body_timeout 300s;
    client_max_body_size 260m;
    large_client_header_buffers 8 32k;
    keepalive_timeout 75s;
    send_timeout 3600s;
    limit_conn sub2api_conn 200;

    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Accel-Buffering no always;

    # ……§3.2 公共反代参数……

    location = /health {
        access_log off;
        proxy_pass http://127.0.0.1:8089/readyz;
    }

    location ~ ^/api/user/(login|register|mfa)(/|$) {
        limit_req zone=sub2api_auth burst=30 nodelay;
        proxy_pass http://oho_backend;
    }

    location / {
        limit_req zone=sub2api_api burst=240 nodelay;
        proxy_pass http://oho_backend;
    }
}
```

**api（只服务 API，不提供页面）**

与 www 基本相同，差异：

```nginx
    # 只放行 API 入口，其余一律回官网
    location ~ ^/(v1|api|oss)(/|$) {
        limit_req zone=sub2api_api burst=240 nodelay;
        proxy_pass http://oho_backend;
    }

    location / {
        return 308 https://www.example.com$request_uri;
    }
```

并额外加 `underscores_in_headers on;`（部分上游/客户端头带下划线）。
证书可复用 `www.example.com` 的证书（把 api 域名加进同一张证书的 SAN）。

**pay（支付回调）**

与 www 基本相同，差异：

- 不加 `limit_conn` / `limit_req`；
- 证书用 `pay.example.com` 自己的；
- 保留渠道要求的域名校验应答（没有就删掉这段）：

```nginx
    location = /.well-known/<challenge-path> {
        access_log off;
        default_type text/plain;
        return 200 '<渠道下发的校验串>';
    }
```

### 3.5 未知域名兜底

```nginx
# 不属于任何业务域名的 HTTPS 请求直接 403，避免落到默认站点
server {
    listen 443 ssl default_server;
    listen [::]:443 ssl default_server;
    server_name _;

    ssl_certificate     /etc/letsencrypt/live/www.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/www.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;

    return 403;
}
```

可选：再加上 `ssl_reject_handshake on;` 直接拒绝未知 SNI 的握手（见 §10.3）；
开启后这个 `return 403` 不会再被执行。

## 4. 容器层 nginx 配置

web 镜像构建时，这个文件被 COPY 到 `/etc/nginx/conf.d/default.conf`，
**随镜像发布**。改它必须重新构建/打离线包，不要在运行中的容器里改。

关键 location 与顺序（nginx 按最长前缀匹配）：

| location | 超时 | 作用 |
| --- | --- | --- |
| `= /healthz` | — | 直通 gateway 健康检查 |
| `/api/user/images/` | `proxy_read_timeout 7300s` | 控制台生图，分钟级；前缀更长，优先于 `/api/`（与书写顺序无关） |
| `/api/` | 300s | 控制台 JSON 接口 |
| `/v1/` | `7300s` | SSE 长流；`proxy_buffering off` + `Connection ""` |
| `/oss/` | — | 本地媒体文件直出（`alias /var/lib/oho/oss/`），5r/s + 5 并发 |
| `/` | — | SPA：`try_files $uri $uri/ /index.html` |

三个容易踩的点：

1. **`Host` 必须用 `$http_host`**（含端口），不能用 `$host`。网关 CSRF 同源校验
   比对 `Origin`（带端口）与 `Host`，剥端口会导致所有会话态写接口 403。
2. **`client_max_body_size 260m` > 网关 `MAX_REQUEST_BODY_BYTES`（256MB）**。
   让网关返回 JSON 413；nginx 的 413 是 HTML，客户端解析不了。
3. **主机层也要 ≥ 260m**。主机若停在 256m（恰好等于网关 256MiB 上限），
   略超的请求会先被主机 nginx 用 HTML 413 拒掉，同样拿不到网关的 JSON 错误体。

### 超时矩阵（改任何一层都要成对检查）

| 场景 | 容器层 | 主机层 | 网关侧约束 |
| --- | --- | --- | --- |
| 普通控制台 API | 300s | 3600s | 常规请求 |
| SSE `/v1/*` | 7300s | 3600s（read） | `STREAM_MAX_LIFETIME` 默认 7200s；15s 保活帧会重置 read 计时 |
| 控制台生图 | 7300s | 3600s | `IMAGES_NONSTREAM_TIMEOUT` 默认 300s |

两条原则，别混用：

- **非流式**（生图、导出）：`proxy_read_timeout` 必须大于网关处理超时。否则 nginx 先断，网关仍会完成结算，用户看到“扣了钱没拿到结果”。
- **SSE**：`proxy_read_timeout` 限制的是“两帧之间的静默时间”，网关每 15s 发 ping
  注释帧会把它重置，所以主机层 3600s 足够；容器层 7300s 是流总时长的兜底，
  不要理解成“流最多只能跑 1 小时”。

## 5. 图片域名接 S3 / MinIO

```nginx
server {
    listen 443 ssl http2;
    server_name image.example.com;

    ssl_certificate     /etc/letsencrypt/live/image.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/image.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:SSL:20m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    access_log /var/log/nginx/image.access.log;
    error_log  /var/log/nginx/image.error.log warn;

    keepalive_timeout 75s;
    send_timeout 60s;
    add_header Strict-Transport-Security "max-age=31536000" always;

    location / {
        limit_except GET HEAD OPTIONS { deny all; }   # 公网只读
        proxy_pass http://172.17.0.1:9000;            # docker0 网关 → MinIO 容器
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto https;
        proxy_connect_timeout 10s;
        proxy_read_timeout 60s;
        proxy_send_timeout 60s;
    }
}
```

这里的职责边界：

- **nginx 只做只读反代**：公网写请求（PUT/DELETE）在这里就被 403；
  网关通过内网 `http://172.17.0.1:9000` 用应用账号写对象。
- **桶权限在对象存储侧**：匿名策略只授 `s3:GetObject`，不授 List/Put/Delete。
- **CORS 在对象存储侧**：MinIO 用环境变量 `MINIO_API_CORS_ALLOW_ORIGIN`
  配置（部分版本桶级 CORS API 返回 NotImplemented，不要在 nginx 里补）。
- 公网读域名建议加单 IP 限流，见 §11.6。
- 图片链接形如 `https://image.example.com/<bucket>/images/<uuid>.png`；
  管理端「图片存储」里的 `public_base_url` 要填到桶这一级。
- 生命周期按产物保留策略配置（例如 `images/` 前缀 1 天过期）。

桶策略、CORS、生命周期属于对象存储侧配置，本文只讲 nginx 这一层。

## 6. HTTPS 证书

统一用 certbot webroot 模式，webroot 目录固定 `/var/www/certbot`，
与各 80 block 里的 `acme-challenge` location 对应。

> 顺序很重要：**先让 80 block 生效并 reload，再签证书，最后才写 443 block**。
> 443 的 `ssl_certificate` 指向还不存在的文件时，`nginx -t` 会直接失败，
> 80 的 ACME 也就无法生效。默认站点 `00-reject-unknown-https.conf` 引用了
> www 证书，同样要等签完再加。

```bash
sudo mkdir -p /var/www/certbot

# www + api 共用一张（api 作为 SAN）
sudo certbot certonly --webroot -w /var/www/certbot \
  -d www.example.com -d api.example.com

sudo certbot certonly --webroot -w /var/www/certbot -d pay.example.com
sudo certbot certonly --webroot -w /var/www/certbot -d image.example.com

# webroot 模式续期后不会自动 reload，加 deploy hook（也可放进 renewal-hooks/deploy/）
sudo certbot certonly --webroot -w /var/www/certbot -d www.example.com \
  --deploy-hook 'systemctl reload nginx'

# 校验续期链路（不会真的续）
sudo certbot renew --dry-run
```

约定：

- `www` 的证书可同时给 `api` 和默认 443 兜底站点使用；
- `pay`、`image` 各用各的证书；
- `ssl_session_cache` 全站统一 `shared:SSL:20m`；
- HSTS 一年，TLS 只开 1.2/1.3，`ssl_session_tickets off`；
- 续期由 `certbot.timer` 负责，续期后 `systemctl reload nginx`。

## 7. 从零配置到上线（步骤）

```bash
# 1) 启动应用栈（离线包）
cd /path/to/offline-package && sh ./start.sh

# 2) 确认端口与上游
set -a; . ./.env; set +a
echo "WEB_PORT=${WEB_PORT:-5175} GATEWAY_PORT=${GATEWAY_PORT:-8089}"
curl -sS -o /dev/null -w '%{http_code}\n' "http://127.0.0.1:${WEB_PORT:-5175}/"
curl -sS "http://127.0.0.1:${GATEWAY_PORT:-8089}/readyz"

# 3) 先只写 80 block（01-image / site 的 443 段、00-reject 先不加）
sudo mkdir -p /var/www/certbot
sudo "${EDITOR:-vi}" /etc/nginx/conf.d/01-image.conf
sudo "${EDITOR:-vi}" /etc/nginx/conf.d/site.conf

# 4) 让 80 block 生效：此时还没有证书，nginx 必须能正常加载
sudo nginx -t && sudo systemctl reload nginx

# 5) 签证书（见 §6），80 的 acme-challenge 已经可用

# 6) 补全 443 block 与 00-reject 默认站点，再校验 / reload
sudo nginx -t && sudo systemctl reload nginx
```

> 主机层配置**不在 git 里**。每次改动前先备份：
> `sudo cp -a /etc/nginx /root/nginx-backup-$(date +%F)`。

## 8. 上线验收

### 8.1 手工检查

```bash
# 主站与控制台
curl -sS -o /dev/null -w 'www=%{http_code}\n' https://www.example.com/
curl -sS -o /dev/null -w 'health=%{http_code}\n' https://www.example.com/health

# API 域名：API 路径通、根路径 308 回官网
curl -sS -o /dev/null -w 'api_models=%{http_code}\n' https://api.example.com/v1/models
curl -sS -o /dev/null -w 'api_root=%{http_code}\n' https://api.example.com/

# 未知域名兜底：未开 ssl_reject_handshake 时 403；开启后是握手失败（000），都算拦截
curl -sk -o /dev/null -w 'unknown=%{http_code}\n' https://127.0.0.1/ -H 'Host: evil.example'

# 安全响应头（§10.1 生效后）
curl -sSI https://www.example.com/ | grep -iE 'x-content-type-options|x-frame-options|referrer-policy|permissions-policy'

# TLS：1.0/1.1 应握手失败；OCSP 应有装订
# 注：新版 OpenSSL 客户端可能自己就禁用了 1.0/1.1（报 no protocols），
# 这不能证明服务端行为；要严格验证用 sslscan / nmap ssl-enum-ciphers。
echo | openssl s_client -connect www.example.com:443 -servername www.example.com -tls1_1 2>&1 | grep -E 'Protocol|alert|no protocols'
echo | openssl s_client -connect www.example.com:443 -servername www.example.com -status 2>&1 | grep -i 'OCSP response'

# 证书与 TLS
echo | openssl s_client -connect www.example.com:443 -servername www.example.com 2>/dev/null | openssl x509 -noout -dates

# 图片域名：读 200、写 403（<object-key> 换成库里已有的对象，桶根不可 List）
curl -sSI -H 'Origin: https://www.example.com' https://image.example.com/<bucket>/<object-key> | head -3
curl -sS -o /dev/null -w 'put=%{http_code}\n' -X PUT https://image.example.com/<bucket>/x
```

通过标准：

| 检查 | 期望 |
| --- | --- |
| `www/` | 200 |
| `www/health`、`api/health` | 200（来自 gateway readyz） |
| `api/v1/models` 未带 Key | 401（证明已到网关） |
| `api/` 根路径 | 308 → www |
| 未知 Host 443 | 未开 `ssl_reject_handshake`：403；开启后：握手失败（curl 000） |
| 安全响应头 | 五个头齐全（含 4xx/5xx） |
| TLS 1.0 / 1.1 | 握手失败 |
| OCSP | `OCSP Response Status: successful`（装订生效） |
| image 读（带 Origin） | 200 + `access-control-allow-origin` |
| image 写 | 403（`limit_except`） |
| 证书 | 未过期，域名匹配 |

### 8.2 脚本化验收（保存为 `check-nginx.sh` 即可）

```bash
#!/usr/bin/env bash
set -uo pipefail
WWW=${WWW:-www.example.com}
API=${API:-api.example.com}
IMG=${IMG:-image.example.com}
OBJ=${OBJ:?set OBJ=<bucket>/<object-key>}

pass=0; fail=0
code() { curl -sS -o /dev/null -w '%{http_code}' "$@"; }
chk() { # name want got
  if [ "$3" = "$2" ]; then echo "PASS $1 ($3)"; pass=$((pass+1));
  else echo "FAIL $1 want=$2 got=$3"; fail=$((fail+1)); fi
}

chk www       200 "$(code "https://$WWW/")"
chk health    200 "$(code "https://$WWW/health")"
chk api       401 "$(code "https://$API/v1/models")"
chk api_root  308 "$(code "https://$API/")"
chk image     200 "$(code -H "Origin: https://$WWW" "https://$IMG/$OBJ")"
chk image_put 403 "$(code -X PUT "https://$IMG/x")"

# 未知 Host：未开 ssl_reject_handshake 是 403，开了是 000（握手失败）
u=$(code -k https://127.0.0.1/ -H 'Host: evil.example')
case "$u" in 403|000) echo "PASS unknown_host ($u)"; pass=$((pass+1));;
  *) echo "FAIL unknown_host got=$u"; fail=$((fail+1));; esac

echo "PASS=$pass FAIL=$fail"
[ "$fail" -eq 0 ]
```

## 9. 新增域名 / 新站点模板

1. DNS 加 A 记录；
2. 新建 `/etc/nginx/conf.d/02-<name>.conf`，**先只写 80 block**（抄 §3.1）；
3. `nginx -t && systemctl reload nginx`，确认 80 已生效；
4. 签证书：`certbot certonly --webroot -w /var/www/certbot -d <domain>`；
5. 再把 443 block 补进同一文件（抄 §3.2 + §3.4，改 `server_name`、证书路径、location）；
6. `nginx -t && systemctl reload nginx`；
7. 按 §8 验收。

最小骨架：

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name <domain>;
    location ^~ /.well-known/acme-challenge/ { root /var/www/certbot; try_files $uri =404; }
    location / { return 308 https://$host$request_uri; }
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name <domain>;

    ssl_certificate     /etc/letsencrypt/live/<domain>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/<domain>/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:SSL:20m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    client_max_body_size 260m;
    add_header Strict-Transport-Security "max-age=31536000" always;

    location = /health { access_log off; proxy_pass http://127.0.0.1:8089/readyz; }

    location / {
        proxy_pass http://oho_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto https;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
        proxy_buffering off;
        proxy_request_buffering off;
    }
}
```

## 10. 安全基线加固

前面的配置“能用且基础正确”，这一节是补到基线水平的最小改动。
安全头与 TLS 加固都加在主机层；容器层只补静态缓存与探活日志静默。

| 优先级 | 项 | 解决什么 |
| --- | --- | --- |
| P0 | 安全响应头（§10.1） | MIME 嗅探、点击劫持、Referer 泄露 |
| P1 | TLS 显式套件 + OCSP（§10.2） | 协议/套件基线、证书状态可验证 |
| P2 | 未知 SNI 拒绝 + 429（§10.3） | 减少指纹、限流语义清晰 |

### 10.1 安全响应头

在每个 443 业务 server 块内统一加：

```nginx
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
add_header Content-Security-Policy "frame-ancestors 'self'" always;
```

说明：

- `X-Frame-Options` 与 CSP `frame-ancestors` 二选一即可；同时写是兼容老浏览器。
  SPA 的完整 CSP 需要逐项放开 `script-src` / `style-src` / `connect-src`，
  先上 `frame-ancestors` 防点击劫持，再逐步收紧。
- **`add_header` 继承坑**：location 里只要出现自己的 `add_header`，server 级的
  全部不继承。图片域名的 location、`/oss/` 都有自定义头，需要在那些 location
  里补齐。nginx 1.29.3+ 可用 `add_header_inherit merge;`，旧版本没有。
- `always` 保证 4xx/5xx 响应也带头（错误页同样可能被 iframe / 嗅探）。

### 10.2 TLS 加固

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
ssl_prefer_server_ciphers off;
ssl_ecdh_curve X25519:secp256r1;
ssl_session_cache shared:SSL:20m;
ssl_session_timeout 1d;
ssl_session_tickets off;
ssl_stapling on;
ssl_stapling_verify on;
resolver 1.1.1.1 8.8.8.8 valid=300s;
resolver_timeout 5s;
ssl_buffer_size 4k;
```

说明：

- `ssl_buffer_size 4k` 降低小响应首字节延迟（对话类接口 TTFT 有感），吞吐略降；
  只加在 www/api/pay，图片域名下载大文件保留默认 16k。
- OCSP 装订依赖证书链里的 OCSP URL，certbot `fullchain.pem` 满足。
  `resolver` 要填可用 DNS；解析失败时 nginx 只是不装订，不影响握手，
  但会持续刷 error log。
- HTTP/2 写法按版本选：本项目主机是 **nginx 1.24**，只能写
  `listen 443 ssl http2;`。升级到 1.25.1+ 后再改成
  `listen 443 ssl; http2 on;`（旧写法在新版本只是 deprecated，不会失效）。

### 10.3 默认站点与限流状态码

```nginx
# 未知 SNI 直接拒绝握手（nginx >= 1.19.4），不再出示 www 证书
ssl_reject_handshake on;

# 限流返回 429，客户端能区分“被限流”和“服务不可用”（默认 503）
limit_req_status 429;
limit_conn_status 429;
```

`ssl_reject_handshake` 写在 `00-reject-unknown-https.conf` 的 default server 里；
开启后按 IP 直连 443 也会握手失败；监控探活改用域名（带 SNI），或直连
`127.0.0.1:${GATEWAY_PORT}/readyz`——80 端口会 308 到 443，不能用于 IP 探活。
`limit_req_status` / `limit_conn_status` 可在 http/server/location 使用，
本文放在站点文件的 http 顶部。
pay 站点把请求体收紧（回调是小 JSON）：

```nginx
client_max_body_size 2m;
```

HSTS 等所有子域都上 HTTPS 后，再加 `includeSubDomains`；`preload` 要确认
全站长期不退回 HTTP 再用。

### 10.4 完整加固版 www 443 块（可直接整段替换）

前面的片段拼起来就是下面这份；api / pay 在此基础上按 §3.4 改 location 和证书。

```nginx
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name www.example.com;

    ssl_certificate     /etc/letsencrypt/live/www.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/www.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
    ssl_prefer_server_ciphers off;
    ssl_ecdh_curve X25519:secp256r1;
    ssl_session_cache shared:SSL:20m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 1.1.1.1 8.8.8.8 valid=300s;
    resolver_timeout 5s;
    ssl_buffer_size 4k;

    client_header_timeout 15s;
    client_body_timeout 300s;
    client_max_body_size 260m;
    large_client_header_buffers 8 32k;
    keepalive_timeout 75s;
    send_timeout 3600s;
    limit_conn sub2api_conn 200;

    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
    add_header Content-Security-Policy "frame-ancestors 'self'" always;
    add_header X-Accel-Buffering no always;

    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Port 443;
    proxy_set_header X-Request-ID $request_id;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_set_header Accept-Encoding "";
    proxy_socket_keepalive on;
    proxy_connect_timeout 15s;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
    proxy_buffering off;
    proxy_request_buffering off;
    proxy_cache off;
    proxy_intercept_errors off;

    location = /health {
        access_log off;
        proxy_pass http://127.0.0.1:8089/readyz;
    }

    location ~ ^/api/user/(login|register|mfa)(/|$) {
        limit_req zone=sub2api_auth burst=30 nodelay;
        proxy_pass http://oho_backend;
    }

    location / {
        limit_req zone=sub2api_api burst=240 nodelay;
        proxy_pass http://oho_backend;
    }
}
```

注意：这份块依赖 §3.2 的 `upstream`、`map` 和 §3.3 的限流 zone；
直接单独放进新文件会报 `unknown zone` / `unknown upstream`。

## 11. 项目专属优化点

这一节针对本系统的架构与流量特征，不是通用模板。

### 11.1 压缩只在主机层做一次

主机层 `proxy_set_header Accept-Encoding ""` + 自己的 gzip，已经保证
“上游不压缩、边缘压缩一次”。不要在容器层再去掉这个头或重复加规则，
否则会出现双重压缩、`Content-Length`/`Vary` 混乱。容器层的 gzip 只服务
绕过主机层、直连 `WEB_PORT` 调试的场景。

### 11.2 容器层到 gateway 开 keepalive

当前容器层配置直接 `proxy_pass http://gateway:8080`，每个请求新建 TCP。
控制台与 API 的短请求多，建议改成 upstream + 连接池：

```nginx
upstream gateway_backend {
    server gateway:8080;
    keepalive 64;
    keepalive_requests 10000;
    keepalive_timeout 60s;
}
```

各 location 改用 `proxy_pass http://gateway_backend;`，并为每个 location 补上
`proxy_http_version 1.1` + `proxy_set_header Connection ""`（当前只有 `/v1/` 有）。
SSE 也必须是空 `Connection`（不能是 upgrade），流在传输期间独占连接，
结束后回池；keepalive 只复用空闲连接，不会限制并发流数量。

### 11.3 前端静态资源缓存（Vite 产物）

`/` 目前没有缓存头，每次访问都要协商。Vite 的 `assets/` 文件名带 hash，
可以长缓存；`index.html` 必须短缓存，否则发版后用户拿不到新入口：

```nginx
location /assets/ {
    root /usr/share/nginx/html;
    try_files $uri =404;
    add_header Cache-Control "public, max-age=31536000, immutable";
    access_log off;
}

location = /index.html {
    root /usr/share/nginx/html;
    add_header Cache-Control "no-store";
}
```

同样注意 location 内 `add_header` 会覆盖 server 级头。

### 11.4 超时链只改一处时要成对检查

矩阵和两条原则见 §4，这里只补项目相关的一条：主机层 3600s 能撑住 SSE，
靠的是网关每 15s 的保活帧；如果调整网关的保活间隔，主机
`proxy_read_timeout` 要按新间隔重算（建议 ≥ 间隔 × 3）。
非流式接口（生图/导出）则必须保证 nginx 读超时大于网关处理超时。

### 11.5 限流值要和业务容量对齐

- `limit_conn 200` 是单 IP 并发上限，而网关 `IMAGES_MAX_INFLIGHT` 默认 40（线上可调高，如 100）：
  一个 NAT 出口理论上能占满全部生图槽位。用户多在同一出口后（公司/机房）时，
  建议降到接近或低于 in-flight 值（40–100），或依赖网关的按用户并发限制。
- 登录 10r/s 只防突发，真正的错误次数限制在网关 `LoginThrottle`（Redis），
  两层不要重复收紧到误伤正常用户。
- `/api/user/images/` 不要单独放低 rate 的限流区：生图是分钟级长请求，
  容量应交给网关的 in-flight 闸（超出返回 `image_capacity`），
  nginx 只做粗粒度防刷。

### 11.6 图片域名必须限流

公网只读不等于可以无限拉取：没有限流时，单 IP 就能把回源带宽占满。
建议从 **20r/s + burst 40 + conn 20** 起步：

```nginx
limit_req_zone  $binary_remote_addr zone=img_req:10m rate=20r/s;
limit_conn_zone $binary_remote_addr zone=img_conn:10m;

# image server 内
limit_req zone=img_req burst=40 nodelay;
limit_conn img_conn 20;
limit_req_status 429;
limit_conn_status 429;
```

验证方法：用 150 个并发请求打同一个对象，应出现一批 `429`；停止后单次请求
立刻恢复 `200`。如果正常页面（约 6 个并发图片）也出现 429，说明 rate 太低。
对象名不可变（UUID）+ 生命周期 1 天；MinIO 压力大时再加 10–60s 微缓存
或挂 CDN，**缓存时间不要超过对象保留期**。

### 11.7 日志与探活

- 每个站点独立 access/error 日志，排障按域名过滤。
- 建议在 http 上下文加带 upstream 耗时的 log_format：

  ```nginx
  log_format oho '$remote_addr - $host [$time_iso8601] "$request" $status $body_bytes_sent '
                 'rt=$request_time urt=$upstream_response_time uct=$upstream_connect_time';
  ```

- `/health`（主机）与 `/healthz`（容器）都加 `access_log off;`，
  避免探活把日志刷满。

### 11.8 主机 worker 连接数

发行版默认常见 `worker_connections 768`，在高并发 + keepalive 场景偏小。
按内存调到 4096–8192，并打开 `multi_accept on;`，配合 `worker_rlimit_nofile`。
前面有 CDN 时，连接会集中在回源上，要一起估算；公式见 §13.3。

## 12. 排障

### 12.1 常见现象与日志

日志：

- 主机层：`/var/log/nginx/*.access.log`、`*.error.log`
  （按站点在 server block 里分别指定，便于排障）
- 容器层：`docker logs <web 容器>`
- 网关：`docker logs <gateway 容器>`

| 现象 | 排查方向 |
| --- | --- |
| 502 / 504 | `curl 127.0.0.1:${WEB_PORT}` 与 `127.0.0.1:${GATEWAY_PORT}/readyz`；容器是否健康 |
| 413 | 主机 `client_max_body_size` 是否小于容器 260m；网关体上限是否更小 |
| 499 | 客户端主动断开，通常是超时配置太短或前端取消，对照 §4 超时矩阵 |
| 登录/写接口 403 cross-origin | 容器层 `Host` 是否误用了 `$host`（丢端口） |
| SSE 一次性吐出 / 中途截断 | `proxy_buffering off`、`X-Accel-Buffering no`；主机 3600s / 容器 7300s，只要 15s 保活帧正常即可 |
| `nginx -t` 报 ssl_session_cache size conflicts | 所有站点必须统一 `shared:SSL:20m` |
| ACME 404 | 80 block 的 `acme-challenge` 是否在 308 之前；`/var/www/certbot` 是否存在 |
| 证书域名不匹配 | `openssl s_client -servername` 检查 SNI 命中哪个 server block |
| 图片 403 | 请求方法是否为 GET/HEAD/OPTIONS；桶策略是否只读、是否已公开读 |
| `protocol options redefined for 0.0.0.0:443` | 1.24 下多个 server 重复声明 `listen ... ssl http2` 的告警；不影响服务，升级 1.25.1+ 改 `http2 on` 后消失 |
| `upstream response buffered to a temporary file` | 响应体超过 `proxy_buffers`，被缓冲到磁盘；图片下载属正常现象，磁盘 IO 高时再调 buffer 或 `proxy_max_temp_file_size` |

### 12.2 变更与回滚

```bash
# 改前备份
sudo cp -a /etc/nginx /root/nginx-backup-$(date +%F-%H%M%S)

# 改后校验再 reload
sudo nginx -t && sudo systemctl reload nginx

# 回滚（<ts> 换备份目录名）
sudo cp -a /root/nginx-backup-<ts>/. /etc/nginx/
sudo nginx -t && sudo systemctl reload nginx
```

`reload` 不中断现有连接；不要用 `restart` 做日常变更。
配置归属与版本化建议见 §13.5。

## 13. 运维与反模式

### 13.1 日志轮转

Ubuntu 的 nginx 包自带 `/etc/logrotate.d/nginx`，匹配 `/var/log/nginx/*.log`，
本项目按站点命名的 `oho-*.log` 也在覆盖范围内。上线前确认：

```bash
logrotate -d /etc/logrotate.d/nginx   # dry-run，看是否包含 oho-*.log
df -h /var/log
```

自建路径或把日志挂到宿主机时，确认轮转规则覆盖到，避免日志把磁盘打满。
需要按周归档时改 `daily/rotate` 即可，不要同时保留两份轮转规则。

### 13.2 证书到期监控

```bash
sudo certbot certificates                 # 看所有证书的到期日
echo | openssl s_client -connect www.example.com:443 -servername www.example.com 2>/dev/null \
  | openssl x509 -noout -enddate
```

建议：`certbot renew --dry-run` 每月跑一次；到期前 21 天告警
（blackbox_exporter 或简单 cron + curl）。webroot 续期必须能在 80 上命中
`/.well-known/acme-challenge/`，防火墙 / CDN 不要拦这个路径。

### 13.3 容量估算

先算并发连接，再定 `worker_connections` 和 keepalive：

- 峰值连接 ≈ QPS × 平均请求时长（秒）× 2（安全系数）
- `worker_connections × worker_processes` 必须大于峰值连接；SSE 长流按并发流计
- 主机→web 的 `keepalive 128` 是空闲连接池，不是并发上限
- 容器→gateway 的 `keepalive 64` 同理，短请求多时可上调到 128
- 生图并发由 `IMAGES_MAX_INFLIGHT` 控制，nginx 的 `limit_conn` 只做单 IP 粗限

示例：峰值 300 QPS、平均 0.2s → 约 120 并发连接；SSE 另加同时在线的流数量。
`worker_connections 768 × CPU 核数` 通常够用；不够时先加 worker 数，再看内存。

### 13.4 反模式清单（不要做）

- 证书未就绪就写 443 block → `nginx -t` 失败，80 的 ACME 也起不来
- 容器层用 `Host $host` → 丢端口，网关 CSRF 校验 403
- 给 `/v1/` 开 `proxy_buffering on` → SSE 被攒批，前端看起来“卡住后一次性输出”
- 所有站点各写不同大小的 `ssl_session_cache` → reload 报 size conflicts
- 在 nginx 里补对象存储的 CORS → MinIO 用 `MINIO_API_CORS_ALLOW_ORIGIN`，别重复
- 把 gateway `8089` 绑到 `0.0.0.0` → 绕过统一入口和 `/oss` 防刷
- 图片域名放开 PUT/DELETE → 等于把桶写权限暴露到公网
- 日常变更用 `systemctl restart nginx` → 断连接；用 `reload`
- location 里加 `add_header` 后忘了父级头不再继承 → 安全头静默丢失
- 把 `limit_req` 调到正常用户会撞上的值 → 429 误伤；先看日志再收紧

### 13.5 配置事实源

- 容器层：构建进 web 镜像的 nginx 配置是唯一源码，改完重新构建镜像/离线包
- 主机层：线上 `/etc/nginx/conf.d/` 是事实源，目前不在 git
- 建议把主机层模板（占位符版，不含证书和私钥）放进版本库，改动走 review；
  文档与线上不一致时，以 `nginx -T` 的实际输出为准，并回写文档

漂移检查：

```bash
# 改前保存生效配置作为基线
sudo nginx -T > /root/nginx-effective-$(date +%F).conf
# 改完对比（只关心业务站点可加 grep 过滤）
sudo nginx -T | diff -u /root/nginx-effective-<date>.conf -
```


## 附录：文档变更

| 日期 | 变更 |
| --- | --- |
| 2026-12-13 | 初版：两层结构、四域名、证书、图片域名、验收、安全基线、项目优化、运维与反模式 |
