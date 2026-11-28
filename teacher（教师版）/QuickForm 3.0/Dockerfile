# QuickForm 教师版 3.0 容器镜像
# 构建上下文请指向本目录（teacher（教师版）/QuickForm 3.0），不要指向仓库根
FROM python:3.11-alpine

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_NO_CACHE_DIR=1 \
    QUICKFORM_IN_CONTAINER=1 \
    PORT=8080 \
    MPLCONFIGDIR=/tmp/matplotlib \
    TZ=Asia/Shanghai

WORKDIR /app

# tzdata：保证 datetime.now() 与备份文件名使用北京时间
# su-exec：entrypoint 完成初始化后降权到 appuser 运行应用
RUN apk add --no-cache tzdata su-exec

# 全部依赖均使用 musllinux 预编译 wheel，无需 build-base 等编译工具链
# --only-binary=:all: 作为护栏：一旦某个依赖退回源码编译，构建会立即失败而不是悄悄变慢
COPY requirements.txt .
RUN pip install --only-binary=:all: -r requirements.txt

# 应用源码。data/quickform.db 为初始数据库（含默认账号），必须随镜像提供
COPY . .

# 初始数据留一份只读种子副本到 /opt/seed：
# 群晖 bind mount 空文件夹会覆盖镜像里的 /data，entrypoint 靠这份种子自动填充初始数据库
RUN mkdir -p /opt/seed/data /opt/seed/assets /opt/seed/reports \
    && cp -a /app/data/. /opt/seed/data/ \
    && cp -a /app/static/assets/. /opt/seed/assets/ \
    && cp -a /app/static/reports/. /opt/seed/reports/

# 把所有运行时状态统一归拢到 /data，原路径改为符号链接。
# 这样宿主机只需映射一个卷 /data，无需分别挂 5 个目录。
RUN mkdir -p /data/data /data/assets /data/uploads /data/reports /data/backups \
    && cp -a /app/data/. /data/data/ \
    && cp -a /app/static/assets/. /data/assets/ \
    && cp -a /app/static/reports/. /data/reports/ \
    && rm -rf /app/data /app/static/assets /app/static/uploads /app/static/reports /app/backups \
    && ln -s /data/data /app/data \
    && ln -s /data/assets /app/static/assets \
    && ln -s /data/uploads /app/static/uploads \
    && ln -s /data/reports /app/static/reports \
    && ln -s /data/backups /app/backups

RUN addgroup -S appuser \
    && adduser -S -G appuser -H appuser \
    && chown -R appuser:appuser /app /data

# 容器内监听 8080（非 root 无法绑定 80 特权端口）；本地运行仍默认 5001
EXPOSE 8080

# 所有运行时状态集中在 /data，宿主机只需映射这一个路径
VOLUME ["/data"]

# entrypoint 以 root 启动：初始化空卷、修正属主后用 su-exec 降权到 appuser。
# 应用本身仍以非 root 运行；CMD 保持 python app.py 以满足 eventlet.monkey_patch() 顺序要求
COPY docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh
RUN chmod +x /usr/local/bin/docker-entrypoint.sh
ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["python", "app.py"]
