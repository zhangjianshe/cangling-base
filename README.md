# cangling-base — 苍灵（Cangling）生态基础容器镜像仓库

本仓库维护苍灵空间数据与智能感知生态的核心基础 Docker 镜像（支持 `linux/amd64` 与 `linux/arm64` 双架构构建，自动推送至 `harbor.cangling.cn:22002/cangling/*` 及 GHCR）。

---

## 一、基础镜像一览

| 目录 | 镜像地址 | 基础系统与核心版本 | 适用场景 |
| :--- | :--- | :--- | :--- |
| [`nginx-rtmp/`](./nginx-rtmp) | `harbor.cangling.cn:22002/cangling/nginx-rtmp:<tag>` | Ubuntu 26.04 LTS + **Nginx 1.31.11** + OpenSSL 3 + PCRE2 JIT | 七层 HTTP/S3/Web 网关与高可用负载均衡、**四层 TCP/UDP 转发（`stream`）**、无人机/视频 RTMP/HLS/HTTP-FLV 流媒体接入、静态与目录文件服务 |
| [`gdal-base/`](./gdal-base) | `harbor.cangling.cn:22002/cangling/gdal-base:<tag>` | Ubuntu 26.04 LTS + **GDAL 3.13.4**（WebP/Deflate/Zstd/PROJ/GEOS）+ Temurin JDK 11 + Python 3 | `cangling-catalog`（Rust 空间编目与 COG 实时切片）、`cis-server`（Java JNI 遥感服务）及 Python 空间处理底座 |
| [`builder/`](./builder) | `harbor.cangling.cn:22002/cangling/builder:<tag>` | Ubuntu + JDK 11 + Maven/Ant + Node.js + GCC 工具链 | 通用 CI/CD 编译构建环境 |

---

## 二、`nginx-rtmp` 镜像核心能力详解

[`nginx-rtmp/Dockerfile`](./nginx-rtmp/Dockerfile) 基于 **Ubuntu 26.04 LTS** 从源码编译 **Nginx 1.31.11**，采用两阶段最小化运行时裁剪与二进制安全加固，具备以下五大核心能力：

### 1. 七层 HTTP / HTTPS 反向代理与零感知高可用负载均衡
内置 `http_proxy`、`http_upstream`、`least_conn`、`keepalive`、`http_v2`、`http_ssl` 及 `http_auth_request` 模块：
- **多节点流量均摊**：支持轮询（Round-Robin）、最少连接数（`least_conn`，适合遥感 COG 大文件与 S3 对象存储）、客户端 IP 哈希（`ip_hash`）及权重分配。
- **节点故障自动摘除与请求级无感重试**：结合 `max_fails`、`fail_timeout` 与 `proxy_next_upstream`，当后端某台存储或业务节点重启/宕机时，Nginx 在毫秒级自动将当前请求透明切换至其余健康节点重试，前端用户与调用方**零报错、零感知**。
- **海量遥感大文件流式直通**：支持 `proxy_buffering off` 与 `proxy_request_buffering off`，转发数十 GB 级卫星 COG 原图时不占用容器本地临时磁盘，且支持 HTTP `Range` 分段并发读取与上游 `keepalive` 长连接池复用。

#### 示例：代理 4 节点 MinIO（S3 集群）高可用配置
```nginx
upstream minio_s3_cluster {
    least_conn;
    server 192.168.2.101:9000 max_fails=2 fail_timeout=10s;
    server 192.168.2.102:9000 max_fails=2 fail_timeout=10s;
    server 192.168.2.103:9000 max_fails=2 fail_timeout=10s;
    server 192.168.2.104:9000 max_fails=2 fail_timeout=10s;
    keepalive 64;
}

server {
    listen 9000;
    server_name s3.cangling.local;

    client_max_body_size 0;
    proxy_buffering off;
    proxy_request_buffering off;
    ignore_invalid_headers off; # 保留 S3 V4 签名所需自定义 Header

    location / {
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 3s;
        proxy_read_timeout 600s;
        proxy_send_timeout 600s;

        proxy_next_upstream error timeout http_502 http_503 http_504;
        proxy_next_upstream_tries 3;
        proxy_pass http://minio_s3_cluster;
    }
}
```

---

### 2. 四层 TCP / UDP 协议转发与负载均衡（`stream` 模块）
编译开启了完整的官方四层代理套件：
- `--with-stream`：原生支持 **TCP 与 UDP 四层端口转发**、多节点负载均衡与被动健康检查（故障自动摘除）。可用于转发 **PostgreSQL / PostGIS（`5432`）**、Redis（`6379`）、MQTT / `cangling-broker` 等任意非 HTTP 二进制协议。
- `--with-stream_ssl_module`：支持四层 TCP 流量的 TLS 加密封装与证书卸载。
- `--with-stream_ssl_preread_module`：支持在不解密 TLS 证书的前提下读取客户端 `SNI / ALPN` 域名并透传转发（SSL Passthrough）。
- `--with-stream_realip_module`：支持通过 PROXY Protocol 向后端服务透传客户端真实 IP。

#### 示例：PostGIS 只读集群 / TCP 服务四层转发配置
```nginx
# 与 http { ... } 平级，放置在 nginx.conf 顶层
stream {
    upstream postgis_read_nodes {
        least_conn;
        server 192.168.2.201:5432 max_fails=2 fail_timeout=10s;
        server 192.168.2.202:5432 max_fails=2 fail_timeout=10s;
    }

    server {
        listen 15432;             # 转发 UDP 时写作: listen 15432 udp;
        proxy_connect_timeout 3s; # 节点不可达时 3 秒快速切换至健康节点
        proxy_timeout 10m;
        proxy_pass postgis_read_nodes;
    }
}
```

---

### 3. 无人机机巢与实时视频流媒体网关（RTMP / HLS / HTTP-FLV / MP4）
集成 `nginx-rtmp-module`、`http_flv_module` 与 `http_mp4_module`：
- 支持无人机机巢、野外监控站点的 **RTMP 实时视频推流**（默认暴露 `1935` 端口）。
- 支持实时切片转封装为 **HLS（`.m3u8` / `.ts`）** 或低延迟 **HTTP-FLV** 供 Web 端无插件播放，并内置 `/usr/local/nginx/html/stat.xsl` 实时流状态监控面板。
- 支持 MP4 / FLV 点播拖拽伪流（Seek）访问。

---

### 4. 文件分发、WebDAV 与高级网关扩展模块
- **美观目录索引（`ngx-fancyindex`）**：适合离线安装包、公开数据集归档目录的可视化浏览与下载。
- **WebDAV 支持（`http_dav_module`）**：支持标准 HTTP 文件读写挂载。
- **统一子请求鉴权（`http_auth_request_module`）** 与 **防盗链签名（`http_secure_link_module`）**：可在网关层对接苍灵鉴权服务或校验临时下载链接签名。
- **高性能异步 I/O**：启用 `--with-threads`（线程池）、`--with-file-aio`（内核异步文件 I/O）、`--with-pcre-jit`（正则即时编译）及 `gzip_static` / `gunzip`。

---

### 5. 安全编译与漏洞防护基线
- 全面迁移至 **Ubuntu 26.04 LTS + OpenSSL 3 + PCRE2（`libpcre2`）**，彻底淘汰停止维护的 PCRE1。
- 升级至 **Nginx 1.31.11**，已修复 `mp4` 缓冲区溢出（CVE-2026-141138）、HTTP/2 内存损坏（CVE-2026-123007/123633）及 TLS 1.3 DoS 等高危漏洞。
- 开启 `_FORTIFY_SOURCE=2`、`-fstack-protector-strong`、`-Wl,-z,relro,-z,now`（Full RELRO）二进制内存保护，并默认写入 `server_tokens off` 隐藏服务端版本号指纹。

---

## 三、构建与版本发布

### 本地验证构建
```bash
# 构建 nginx-rtmp 镜像
docker build -t harbor.cangling.cn:22002/cangling/nginx-rtmp:local ./nginx-rtmp

# 构建 gdal-base 镜像
docker build -t harbor.cangling.cn:22002/cangling/gdal-base:local ./gdal-base
```

### 发布新版本（触发 GitHub Actions 双架构自动构建推送）
提交代码变更后，在仓库根目录执行：
```bash
./release.sh
```
脚本会自动递增 [`version.txt`](./version.txt) 的修订版本号、创建 `vX.Y.Z` Git 标签并推送至远端，触发 `.github/workflows/` 自动构建并推送 `linux/amd64` 与 `linux/arm64` 镜像至 Harbor 与 GHCR。
