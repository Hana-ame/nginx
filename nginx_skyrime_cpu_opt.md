# Nginx（`skyrime` 分支）CPU 优化要点

针对 `nginx-skyrime` 分支的 `exhentai` 镜像站点整理。以下改动均**保留** `gzip on`、不加 `proxy_cache`、不前置静态资源/拦截、不动 `modules-enabled` 与 `addon/`。

---

## 1. `sites-enabled/exhentai.conf`

### 1.1 `access_log /dev/null;` 改为 `access_log off;`（高收益）
Nginx 中 `access_log /dev/null;` **并不会关闭日志处理**，每个请求依然会做变量展开、日志格式化并执行一次写 `/dev/null` 的 `write()` 系统调用；改为 `access_log off;` 才会真正跳过整个日志流水线。
`error_log` 不支持 `off`，可加上 `crit` 级别避免低级别日志格式化：

```nginx
access_log off;
error_log /dev/null crit;
```

### 1.2 拉长上游 `exhentai` 连接池复用
当前 `keepalive_timeout 5s` 过短、且未设 `keepalive_requests`（默认 1000），高并发下会频繁断开重建本地 loopback TCP 连接：

```nginx
upstream exhentai {
    server 127.25.23.2:8080;
    keepalive 64;
    keepalive_timeout 60s;
    keepalive_requests 10000;
}
```

### 1.3 调大 `proxy_buffers` 避免 HTML 落盘
默认 `proxy_buffers 8 4k`（32KB），ExHentai 列表/画廊页经常超过 32KB，会触发磁盘临时文件（`proxy_temp`）写入与额外系统调用。在 `location /` 内增加：

```nginx
proxy_buffer_size 16k;
proxy_buffers 16 16k;
proxy_busy_buffers_size 32k;
```

---

## 2. `nginx.conf`

### 2.1 提高 fd 上限与并发连接数
在顶层增加 `worker_rlimit_nofile`，并将 `events` 块的 `worker_connections` 从 `768` 调大：

```nginx
worker_processes auto;
worker_rlimit_nofile 65535;

events {
    worker_connections 4096;
    multi_accept on;
}
```

### 2.2 拉长下游 / Cloudflare 回源长连接（高收益）
Nginx 默认 `keepalive_requests 1000`，一天数百万访问量下，Cloudflare 回源每 1000 个请求就会被断连并重做一次完整 TLS 握手。在 `http {}` 块中显式调大：

```nginx
sendfile on;
tcp_nopush on;
tcp_nodelay on;
keepalive_timeout 65s;
keepalive_requests 100000;
```

### 2.3 取消注释 `gzip_min_length`
在保留 `gzip on;` 的前提下，取消注释第 49 行并设为 `1024`，跳过 302/410/小 JSON 等不足 1KB 响应的压缩 CPU 开销：

```nginx
gzip on;
gzip_vary on;
gzip_proxied any;
gzip_comp_level 1;
gzip_min_length 1024;
```

---

## 3. `conf.d/ssl/moonchan.xyz.conf`

### 3.1 扩大 TLS 会话缓存与有效期
延长会话复用时间，减少客户端/CF 回源重复完整 TLS 握手：

```nginx
ssl_session_cache shared:SSL:30m;
ssl_session_timeout 1d;
```

### 3.2 优先协商低 CPU 的加密套件
将 TLS 1.2 套件顺序从 `AES256-GCM` 优先改为 `AES128-GCM` / `CHACHA20-POLY1305` 优先：

```nginx
ssl_ciphers "ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384";
```

> **无 AES-NI 机器可选**：先在服务器执行 `lscpu | grep -o aes`。若无输出，说明 CPU 不支持 AES 硬件加速，可在 `nginx.conf` 的 `http {}` 中额外加上一行让 TLS 1.3 优先走 ChaCha20：
> ```nginx
> ssl_conf_command Ciphersuites TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384;
> ```

---

## 4. 生效前验证

```bash
nginx -t && nginx -s reload
```
