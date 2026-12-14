# --- Stage 1: Builder (Ubuntu 26.04 LTS + Nginx 1.31.11 + PCRE2 + OpenSSL 3) ---
FROM ubuntu:26.04 AS builder
ARG NGINX_VERSION=1.31.11
ENV DEBIAN_FRONTEND=noninteractive

# 升级至 Ubuntu 26.04 LTS 并使用现代 PCRE2 (libpcre2-dev) 替代已停止维护的 PCRE1 (libpcre3-dev)
RUN apt-get update && apt-get upgrade -y && apt-get install -y --no-install-recommends \
    ca-certificates \
    build-essential \
    libpcre2-dev \
    libssl-dev \
    zlib1g-dev \
    curl \
    wget \
    git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src
RUN curl --proto '=https' --tlsv1.2 -fsSLO "https://nginx.org/download/nginx-${NGINX_VERSION}.tar.gz" && \
    tar -xzvf "nginx-${NGINX_VERSION}.tar.gz" && \
    git clone --depth 1 https://github.com/arut/nginx-rtmp-module.git && \
    git clone --depth 1 https://github.com/aperezdc/ngx-fancyindex.git

# 启用二进制栈保护、RELRO、PCRE JIT 及 GCC 14/15 兼容编译参数
# 修复 CVE-2026-141138 (mp4 溢出)、CVE-2026-123007/123633 (HTTP/2 内存损坏/UAF)、CVE-2026-141128/118899 (TLS 1.3 DoS) 等高危漏洞
RUN cd "nginx-${NGINX_VERSION}" && \
    ./configure \
    --prefix=/usr/local/nginx \
    --conf-path=/etc/nginx/nginx.conf \
    --sbin-path=/usr/local/nginx/sbin/nginx \
    --error-log-path=/var/log/nginx/error.log \
    --http-log-path=/var/log/nginx/access.log \
    --pid-path=/var/run/nginx.pid \
    --lock-path=/var/run/nginx.lock \
    --with-cc-opt="-O2 -D_FORTIFY_SOURCE=2 -fstack-protector-strong -Wno-error -Wno-implicit-function-declaration -Wno-int-conversion -Wno-incompatible-pointer-types -Wno-unused-result" \
    --with-ld-opt="-Wl,-z,relro,-z,now" \
    --with-pcre-jit \
    --add-module=../nginx-rtmp-module \
    --add-module=../ngx-fancyindex \
    --with-threads \
    --with-file-aio \
    --with-http_ssl_module \
    --with-http_v2_module \
    --with-http_realip_module \
    --with-http_addition_module \
    --with-http_sub_module \
    --with-http_dav_module \
    --with-http_flv_module \
    --with-http_mp4_module \
    --with-http_gunzip_module \
    --with-http_gzip_static_module \
    --with-http_random_index_module \
    --with-http_secure_link_module \
    --with-http_stub_status_module \
    --with-http_auth_request_module \
    --with-stream \
    --with-stream_ssl_module \
    --with-stream_ssl_preread_module \
    --with-stream_realip_module \
    && make -j"$(nproc)" && make install

# 默认配置隐藏版本号指纹 (server_tokens off) 并放置 RTMP 状态样式表
RUN sed -i '/http {/a \    server_tokens off;' /etc/nginx/nginx.conf && \
    cp /src/nginx-rtmp-module/stat.xsl /usr/local/nginx/html/stat.xsl

# 自动解析 nginx 二进制实际链接的 Ubuntu 26.04 运行时包名（libpcre2-8-0、libssl3t64、zlib1g 等）
RUN ldd /usr/local/nginx/sbin/nginx | \
    awk '/=> \// {print $3}' | sort -u | while read -r so; do \
      dpkg -S "$(realpath "$so")" 2>/dev/null || dpkg -S "$so" 2>/dev/null || true; \
    done | cut -d: -f1 | sort -u > /tmp/nginx-runtime-pkgs.txt

# --- Stage 2: Final Image (Ubuntu 26.04 LTS Minimal Runtime) ---
FROM ubuntu:26.04
LABEL authors="satway"
ENV DEBIAN_FRONTEND=noninteractive

COPY --from=builder /tmp/nginx-runtime-pkgs.txt /tmp/nginx-runtime-pkgs.txt

RUN apt-get update && apt-get upgrade -y && apt-get install -y --no-install-recommends \
    ca-certificates \
    tzdata \
    $(cat /tmp/nginx-runtime-pkgs.txt) \
    && rm -f /tmp/nginx-runtime-pkgs.txt \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /usr/local/nginx /usr/local/nginx
COPY --from=builder /etc/nginx /etc/nginx

RUN mkdir -p /var/log/nginx /logs /tmp/hls /var/run && \
    chown -R nobody:nogroup /var/log/nginx /logs /tmp/hls /var/run && \
    ! (ldd /usr/local/nginx/sbin/nginx | grep "not found") && \
    /usr/local/nginx/sbin/nginx -V && \
    /usr/local/nginx/sbin/nginx -t

EXPOSE 1935 8080
CMD ["/usr/local/nginx/sbin/nginx", "-g", "daemon off;"]
