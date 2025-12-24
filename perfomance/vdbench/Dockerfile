FROM ubuntu:22.04

LABEL maintainer="daigy <daigy@zetyun.com>"

# 替换国内源（提升构建速度）+ 安装依赖（unzip用于解压zip包，jdk依赖vdbench运行）
RUN sed -i s@/archive.ubuntu.com/@/mirrors.aliyun.com/@g /etc/apt/sources.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends vim unzip software-properties-common openjdk-8-jdk openjdk-8-jre && \
    rm -rf /var/lib/apt/lists/*

# 设置工作目录
WORKDIR /opt/vdbench

# 复制本地vdbench50406.zip到容器的/opt/vdbench目录下
COPY vdbench50406.zip /opt/vdbench/

# 解压vdbench压缩包，并清理压缩文件，同时创建数据和日志目录
RUN unzip vdbench50406.zip && \
    rm -f vdbench50406.zip && \
    mkdir /data /log

# 复制本地vdbench配置文件到容器内
COPY vdbench_conf /opt/vdbench/vdbench_conf

# 将vdbench可执行文件添加到系统PATH，方便全局调用
ENV PATH="$PATH:/opt/vdbench"

# 设置容器启动命令
CMD ["/bin/bash"]
