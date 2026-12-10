# Java Alpine Base Image

一个基于 **Eclipse Temurin Alpine** 的轻量级 Docker 镜像，预配置：

- 时区：`Asia/Shanghai`
- 字体支持：`ttf-dejavu` + 可自定义字体
- 字体缓存已刷新（`fc-cache`）
- SSL 证书（`ca-certificates`）
- 通用非特权用户：`app`（`UID=1000`，`GID=1000`，默认保留 `root` 以便下游按需创建目录或安装工具）

## 镜像

> `latest` 版本对齐为 17 版本

- `jalena/java/jdk-alpine-cn:latest`
- `jalena/java/jdk-alpine-cn:17`
- `jalena/java/jre/alpine-cn:latest`
- `jalena/java/jre/alpine-cn:17`
- `jalena/java/jdk/alpine-cn:21`
- `jalena/java/jre/alpine-cn:21`

## 使用方法

```dockerfile
FROM jalena/java/jdk-alpine-cn:latest

LABEL \
  org.opencontainers.image.title="xxxx" \
  org.opencontainers.image.description="网关服务" \
  org.opencontainers.image.version="1.0.0.RELEASE" \
  org.opencontainers.image.authors="xxx@xxx.com"

WORKDIR /gateway

RUN mkdir -p /gateway/logs && chown -R app:app /gateway

COPY --chown=app:app ./target/gateway.jar ./app.jar

USER app

EXPOSE 80

ENTRYPOINT ["java", "--add-opens", "java.base/java.lang=ALL-UNNAMED", "--add-opens", "java.base/java.lang.reflect=ALL-UNNAMED", "-jar", "app.jar"]

CMD ["--spring.profiles.active=test"]
```

## 非 root 用户与挂载权限说明

- 镜像内已预创建 `app:app`（`UID=1000`、`GID=1000`），且未在基础镜像末尾切换 `USER`，方便下游业务镜像在构建阶段按需执行 `mkdir`、`chown` 或 `apk add`。
- 若宿主机需要挂载日志或文件目录到容器内（如 `/gateway/logs`），请将宿主机目录授权给 `1000:1000`：
  ```bash
  mkdir -p ./logs && chown -R 1000:1000 ./logs
  ```
