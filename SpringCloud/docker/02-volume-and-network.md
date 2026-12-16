# 第 2 课：数据持久化挂载（`-v`）与容器间网络通信

> **定位**：解决开发与部署中两大最高频痛点——① 删容器丢数据 / 改配置不用重打镜像；② 多容器间通信告别写死 IP。

---

## 一、数据持久化（`-v`）：两种挂载方式选型

**底层原理**：容器内部写入默认落在最顶层的**临时可写层**，容器一删数据即销毁。`-v` 挂载让容器指定目录绕过可写层，直接映射到宿主机真实存储。

| 对比维度 | 1. 命名数据卷（Named Volume） | 2. 宿主机目录挂载（Bind Mount） |
| :--- | :--- | :--- |
| **语法** | `-v redis-data:/data`（**左边是卷名，不带 `/`**） | `-v ~/app/html:/usr/share/nginx/html:ro`（**左边是路径**） |
| **存储位置** | Docker 自动托管（`/var/lib/docker/volumes/<卷名>/_data`） | 宿主机上你自己指定的目录或文件 |
| **典型场景** | **数据库与中间件持久化**：MySQL、Redis、PostgreSQL、ES、MQ | **配置文件**（`nginx.conf`、`application-prod.yml`）、**日志目录**、前端静态资源、本地代码 |
| **挂载空目录行为** | **自动初始化**：空卷首次挂载时，会把容器内原目录的文件自动拷进卷里 | **直接覆盖遮盖**：宿主机空目录会盖掉容器原有文件（极易导致找不到默认配置报错） |
| **权限 / 跨系统** | Docker 自动处理，几乎无权限坑、WSL2 性能极佳 | 需注意文件权限；**WSL2 下务必放 Linux 目录（`~/`），别挂 `/mnt/c` 或 `/mnt/f`** |

### 挂载权限控制：`:ro` 与 `:rw`
完整语法：`-v 源路径或卷名:容器路径:权限模式`（不写默认 `rw` 可读可写）。
- **强烈建议加 `:ro`（只读）**：配置文件、SSL 证书、静态网页——宿主机可正常修改，容器内只能读不能改，安全且防误操作。
- **保持默认 `rw`**：数据库目录、应用日志目录、用户上传文件目录。

---

## 二、挂载实战模板 & Volume 管理命令

### 1. 实战模板 A：带持久化数据卷的 Redis（删容器重跑数据不丢）
```bash
docker run -d \
  --name dev-redis \
  --network app-net \
  -p 6479:6379 \
  -v redis-data:/data \
  redis:7-alpine \
  redis-server --requirepass 123456 --appendonly yes
```

### 2. 实战模板 B：Bind Mount 挂载静态目录给 Nginx（只读）
```bash
docker run -d \
  --name dev-nginx \
  --network app-net \
  -p 8080:80 \
  -v ~/docker-labs/nginx-html:/usr/share/nginx/html:ro \
  nginx:1.27
```

### 3. 数据卷（Volume）常用管理命令
```bash
docker volume ls                       # 查看所有命名数据卷
docker volume create my-data           # 手动创建数据卷（run 时写新卷名也会自动创建）
docker volume inspect redis-data       # 查看数据卷在宿主机的真实存放路径
docker volume rm redis-data            # 删除数据卷（注意：会真正删掉持久化数据！）
docker volume prune                    # 清理未被任何容器使用的孤立数据卷（生产慎用！）
```

---

## 三、热更新真相 & 挂载避坑清单

### 1. 为什么宿主机改了文件，容器里立刻变了？
Bind Mount 底层是 Linux 的 `mount --bind`，**不是复制文件**，而是让宿主机目录和容器目录指向硬盘上**同一份物理数据（同一个 inode）**——宿主机一改，容器内同一微秒就看到新内容。

### 2. 改完文件需不需要重启容器？（取决于程序自身！）

| 挂载内容 | 容器内文件是否实时变 | 程序是否需重启 / 重载 |
| :--- | :--- | :--- |
| 静态文件（HTML / 图片 / 前端 `dist`） | 实时变 | **不需要**（Nginx 每次请求直接读磁盘） |
| Nginx 配置（`nginx.conf` / `conf.d/*.conf`） | 实时变 | **需热重载**：`docker exec dev-nginx nginx -s reload` |
| Spring Boot 配置（`application-prod.yml`） | 实时变 | **需重启**：`docker restart <容器名>`（除非接 Nacos 等配置中心） |

### 3. 老司机避坑：尽量挂载目录，少挂单个文件
使用 `vim` 等编辑器修改单个挂载文件时，编辑器可能生成新文件替换旧文件（改变 inode），导致容器内仍卡在旧文件上；**挂载整个父目录**（如 `conf.d/`）可彻底避免该问题。

---

## 四、容器间网络通信（告别写死 IP）

### 1. 为什么不能用 `localhost` 或容器 IP 互连？
- 每个容器拥有独立的网络命名空间（Network Namespace）：容器里的 `localhost` 只代表**它自己**，不是宿主机，也不是别的容器。
- 容器重启后分配的 IP（如 `172.17.0.2`）可能会变化，绝对不能写死在 `application.yml` 里。
- Docker 默认的 `bridge` 网络**不支持**容器名解析，**工作中永远使用自定义桥接网络（或 Docker Compose 自动建的网络）**。

### 2. 标准解法：自定义网络 + 容器名当域名（内置 DNS）
只要两个容器加入同一个自定义网络（`--network app-net`），Docker 内置 DNS 自动生效，容器之间直接用**容器名**互访！

### 3. 端口访问铁律（90% 新手易混点！）

```text
[宿主机 / Windows IDEA / 浏览器]  ────▶  localhost:宿主机映射端口（如 localhost:6479）
                                                  │ (-p 6479:6379)
                                                  ▼
[同网络内的 Spring Boot 容器]     ────▶  目标容器名:目标容器内部端口（如 dev-redis:6379）
```

- **宿主机访问容器**：走 **`localhost:宿主机端口`**（`-p` 冒号**左边**）。
- **容器访问同网络容器**：走 **`目标容器名:容器内部端口`**（`-p` 冒号**右边**）。
- **生产安全最佳实践**：生产环境里 MySQL、Redis 等数据库容器通常**不加 `-p` 暴露到宿主机外网**，只加入内部业务网络供 Spring Boot 容器访问，极大降低被攻击风险。
- **容器反向访问宿主机服务**（如容器调用本地 IDEA 调试接口）：使用 `host.docker.internal`（Linux 宿主机需在 `docker run` 加 `--add-host=host.docker.internal:host-gateway`）。

---

## 五、网络高频命令 & 线上无侵入排障神技

### 1. 网络管理命令
```bash
docker network ls                                  # 查看所有网络
docker network create app-net                      # 创建自定义桥接网络
docker network inspect app-net                     # 查看该网络下接入了哪些容器及各自 IP
docker network connect app-net <已有容器名>        # 将正在运行的容器动态加入网络
docker network disconnect app-net <已有容器名>     # 将容器移出网络
docker network rm app-net                          # 删除无容器使用的网络
```

### 2. 线上排障神技：借壳临时容器（`--rm` 用完即焚）
生产服务器往往没有安装 `redis-cli`、`mysql` 客户端或 `curl`，且不允许乱装软件。高手标准排障动作是**临时借一个带工具的容器插入业务网络测连通性，测完自动销毁，零污染**：

```bash
# 临时借用 redis 镜像里的 redis-cli，接入 app-net 测试连通性与鉴权
docker run --rm --network app-net redis:7-alpine redis-cli -h dev-redis -p 6379 -a 123456 ping

# 临时借用 curlimages/curl 测试同网络内 Web/Spring Boot 接口
docker run --rm --network app-net curlimages/curl http://dev-nginx:80
```
