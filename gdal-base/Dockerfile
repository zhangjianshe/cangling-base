# =========================================================
# Stage 1: Build Stage (Ubuntu 26.04 LTS + Temurin JDK 11 + GDAL 3.13.4)
# =========================================================
FROM ubuntu:26.04 AS builder

ARG TARGETARCH
ARG GDAL_VERSION=3.13.4
ENV DEBIAN_FRONTEND=noninteractive

# 1. 安装编译依赖（全面升级至 Ubuntu 26.04 LTS 库生态并补齐 libdeflate-dev）
RUN apt-get update && apt-get upgrade -y && apt-get install -y --no-install-recommends \
    ca-certificates build-essential cmake curl wget git swig ant \
    python3-dev python3-numpy python3-setuptools \
    libproj-dev libgeos-dev libsqlite3-dev \
    libtiff-dev libgeotiff-dev libjpeg-dev libpng-dev \
    libwebp-dev libdeflate-dev libzstd-dev liblzma-dev libcurl4-openssl-dev \
    libhdf5-dev libnetcdf-dev pkg-config bison flex \
    libxml2-dev libopenjp2-7-dev \
    && rm -rf /var/lib/apt/lists/*

# 2. 安装最新安全补丁版 Eclipse Temurin OpenJDK 11（兼容 cis-server Spring Boot 2.3 / Java 8-11 字节码与 JNI）
RUN ARCH="${TARGETARCH:-$(dpkg --print-architecture)}" && \
    ADOPTIUM_ARCH=$( [ "$ARCH" = "arm64" ] && echo "aarch64" || echo "x64" ) && \
    mkdir -p /usr/lib/jvm/default-java && \
    curl --proto '=https' --tlsv1.2 -fsSL \
      "https://api.adoptium.net/v3/binary/latest/11/ga/linux/${ADOPTIUM_ARCH}/jdk/hotspot/normal/eclipse" \
      | tar -xz -C /usr/lib/jvm/default-java --strip-components=1

ENV JAVA_HOME=/usr/lib/jvm/default-java
ENV PATH=$JAVA_HOME/bin:$PATH

WORKDIR /src
RUN curl --proto '=https' --tlsv1.2 -fsSLO "https://download.osgeo.org/gdal/${GDAL_VERSION}/gdal-${GDAL_VERSION}.tar.gz" \
    && tar -xzf "gdal-${GDAL_VERSION}.tar.gz"

# 3. 编译 GDAL 3.13.4（含 C/C++ 核心库、头文件、pkg-config、Java JNI 与 Python 绑定）
WORKDIR /src/gdal-${GDAL_VERSION}/build
RUN cmake .. \
    -DCMAKE_BUILD_TYPE=Release \
    -DGDAL_BUILD_OPTIONAL_DRIVERS=ON \
    -DBUILD_JAVA_BINDINGS=ON \
    -DBUILD_PYTHON_BINDINGS=ON \
    -DGDAL_USE_WEBP=ON \
    -DGDAL_USE_LIBDEFLATE=ON \
    -DGDAL_USE_ZSTD=ON \
    -DBUILD_SHARED_LIBS=ON \
    -DCMAKE_INSTALL_PREFIX=/usr/local \
    -DCMAKE_INSTALL_LIBDIR=lib \
    -DGDAL_USE_INTERNAL_LIBS=WHEN_NO_EXTERNAL \
    -DJAVA_HOME=$JAVA_HOME \
    -DJAVA_INCLUDE_PATH=$JAVA_HOME/include \
    -DJAVA_INCLUDE_PATH2=$JAVA_HOME/include/linux \
    -DJAVA_AWT_LIBRARY=$JAVA_HOME/lib/libjawt.so \
    -DJAVA_JVM_LIBRARY=$JAVA_HOME/lib/server/libjvm.so \
    && (cmake --build . -j"$(nproc)" || cmake --build . -j2) \
    && cmake --install . \
    && ldconfig

# 4. 自动解析 libgdal.so 与 libgdalalljni.so 实际链接的 Ubuntu 26.04 运行时包名（杜绝跨 LTS SONAME 断链）
RUN ldd /usr/local/lib/libgdal.so /usr/local/lib/jni/libgdalalljni.so | \
    awk '/=> \// {print $3}' | sort -u | while read -r so; do \
      dpkg -S "$(realpath "$so")" 2>/dev/null || dpkg -S "$so" 2>/dev/null || true; \
    done | cut -d: -f1 | sort -u > /tmp/gdal-runtime-pkgs.txt

# =========================================================
# Stage 2: Runtime Stage (Ubuntu 26.04 LTS)
# =========================================================
FROM ubuntu:26.04

ARG TARGETARCH
ENV DEBIAN_FRONTEND=noninteractive

COPY --from=builder /tmp/gdal-runtime-pkgs.txt /tmp/gdal-runtime-pkgs.txt

# 1. 安装最新安全更新、GDAL 精确运行时动态库及 cis-server 所需的系统工具 (script/setsid/kill) 与中文字体
RUN apt-get update && apt-get upgrade -y && apt-get install -y --no-install-recommends \
    ca-certificates \
    curl \
    gnupg \
    lsb-release \
    tzdata \
    util-linux \
    bsdutils \
    bsdextrautils \
    python3-minimal \
    locales \
    fontconfig \
    fonts-wqy-zenhei \
    fonts-wqy-microhei \
    $(cat /tmp/gdal-runtime-pkgs.txt) \
    && rm -f /tmp/gdal-runtime-pkgs.txt \
    && locale-gen en_US.UTF-8 \
    && rm -rf /var/lib/apt/lists/*

# 2. 安装 Docker CLI 与 Docker Compose v2 插件（供 cis-server 在线更新功能调用，支持自动回退系统源）
RUN install -m 0755 -d /etc/apt/keyrings && \
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg && \
    chmod a+r /etc/apt/keyrings/docker.gpg && \
    CODENAME="$(. /etc/os-release && echo "$VERSION_CODENAME")" && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu ${CODENAME} stable" > /etc/apt/sources.list.d/docker.list && \
    if apt-get update && apt-get install -y --no-install-recommends docker-ce-cli docker-compose-plugin; then \
      true; \
    else \
      rm -f /etc/apt/sources.list.d/docker.list && \
      apt-get update && \
      apt-get install -y --no-install-recommends docker.io docker-compose-v2; \
    fi && \
    rm -rf /var/lib/apt/lists/*

# 3. 安装最新安全补丁版 Eclipse Temurin OpenJDK 11 JRE
RUN ARCH="${TARGETARCH:-$(dpkg --print-architecture)}" && \
    ADOPTIUM_ARCH=$( [ "$ARCH" = "arm64" ] && echo "aarch64" || echo "x64" ) && \
    mkdir -p /usr/lib/jvm/default-java && \
    curl --proto '=https' --tlsv1.2 -fsSL \
      "https://api.adoptium.net/v3/binary/latest/11/ga/linux/${ADOPTIUM_ARCH}/jre/hotspot/normal/eclipse" \
      | tar -xz -C /usr/lib/jvm/default-java --strip-components=1 && \
    echo "export JAVA_HOME=/usr/lib/jvm/default-java" >> /etc/profile

# 4. 设置时区 (Asia/Shanghai)
RUN ln -fs /usr/share/zoneinfo/Asia/Shanghai /etc/localtime && \
    echo "Asia/Shanghai" > /etc/timezone && \
    dpkg-reconfigure --frontend noninteractive tzdata

ENV TZ=Asia/Shanghai
ENV JAVA_HOME=/usr/lib/jvm/default-java
ENV PATH=$JAVA_HOME/bin:/usr/local/bin:$PATH

# 5. 拷贝 GDAL 3.13.4 产物（含 C 头文件与 pkg-config，支撑下游 Rust cangling-catalog 直接编译与运行）
COPY --from=builder /usr/local /usr/local
COPY --from=builder /usr/share/proj /usr/share/proj

# 6. 动态库 & JNI 映射及构建期完整性自检（任何缺库在镜像构建阶段即拦截失败）
RUN ln -sf /usr/local/lib/jni/libgdalalljni.so /usr/local/lib/libgdalalljni.so && \
    ldconfig && \
    ! (ldd /usr/local/lib/libgdal.so /usr/local/lib/jni/libgdalalljni.so | grep "not found") && \
    gdalinfo --version && \
    java -version

ENV LD_LIBRARY_PATH=/usr/local/lib/jni:/usr/local/lib
ENV PKG_CONFIG_PATH=/usr/local/lib/pkgconfig
ENV PROJ_LIB=/usr/share/proj
ENV GDAL_DATA=/usr/local/share/gdal
ENV CLASSPATH=/usr/local/share/java/gdal.jar

# 同时配置 JDK_JAVA_OPTIONS（JVM 原生自动识别，确保 cis-server `java -jar` 直接生效）与 JAVA_OPTS
ENV JDK_JAVA_OPTIONS="-Djava.library.path=/usr/local/lib/jni:/usr/local/lib --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.nio=ALL-UNNAMED"

ENV JAVA_OPTS="-Xms4g -Xmx12g -XX:MaxDirectMemorySize=8g -Djava.library.path=/usr/local/lib/jni:/usr/local/lib -Xbootclasspath/a:/usr/local/share/java/gdal.jar --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.nio=ALL-UNNAMED"

ENV LANG=en_US.UTF-8
ENV LC_ALL=en_US.UTF-8

WORKDIR /app

CMD ["sh", "-c", "docker --version && docker compose version && java -version && gdalinfo --version"]
