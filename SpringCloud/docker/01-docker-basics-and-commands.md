# 第 1 课：开发工程师 Docker 核心认知与日常高频命令速查

> **定位**：软件开发工程师（Java / Spring Boot 方向）日常开发、测试排障与部署的随身速查手册。

---

## 一、核心认知与 3 大概念

Docker 在工作中的本质价值：**把「代码 + 运行环境（JDK、系统库、配置）」打包成标准化集装箱，消灭“我本地能跑，上服务器就炸”。**

开发中 95% 的使用场景归结为 3 件事：
1. **本地 10 秒拉中间件**：MySQL、Redis、RabbitMQ、Nginx、ES，隔离干净不污染宿主机。
2. **测试 / 线上排障**：查运行状态、看实时日志、进容器核对配置、看资源占用、捞日志/Dump。
3. **打包交付与部署**：Spring Boot 打镜像 → 推公司仓库（Harbor / 阿里云 ACR）→ 服务器拉取发布。

| 概念 | Java 类比 | 工作中必须知道的底层真相 |
| :--- | :--- | :--- |
| **镜像（Image）** | `Class`（类模板） | **只读**，由多层文件叠加（OS + JDK + `app.jar`）。多个容器共享底层只读镜像，不重复占磁盘。 |
| **容器（Container）** | `new` 出的对象实例 | **不是虚拟机**，是宿主机（WSL2 Linux）内核上的**隔离进程**（PID 1 隔离）。启动时在镜像顶层多出一层**临时可写层**——容器删了，未挂载的数据就没了。 |
| **仓库（Registry）** | Maven 私服（Nexus） | 存镜像和版本标签（Tag）的地方（如 Docker Hub、公司 Harbor、阿里云 ACR）。 |

---

## 二、`docker run` 三段式黄金语法（工作最核心）

```text
docker run   [① 给 Docker 引擎看的参数]   [② 镜像名:标签]    [③ 容器内部启动命令（可选，覆盖默认 CMD）]
             -d --name ... -p ... -e ...   redis:7-alpine     redis-server --requirepass 123456
```

### 1. 生产 / 开发最常用 6 大参数

```bash
docker run -d \
  --name dev-redis \
  -p 6479:6379 \
  -e TZ=Asia/Shanghai \
  -v redis-data:/data \
  --restart=unless-stopped \
  redis:7-alpine \
  redis-server --requirepass 123456 --appendonly yes
```

| 参数 | 作用 | 工作注意事项 |
| :--- | :--- | :--- |
| `-d` | 后台运行（Detach） | 不占终端 |
| `--name <名>` | 指定容器名 | 必加，否则随机起名极难管理 |
| `-p 宿主机端口:容器端口` | 端口映射 | 宿主机端口冲突时改**左边**（如 `6479:6379`），右边不动 |
| `-e KEY=VALUE` | 注入环境变量 | 常用于传时区 `TZ=Asia/Shanghai`、密码、`SPRING_PROFILES_ACTIVE=prod` |
| `-v 卷或路径:容器路径` | 挂载数据或配置 | 绕开容器临时可写层，防止删容器丢数据 |
| `--restart=unless-stopped` | 自动重启策略 | **生产部署必加**：崩溃或宿主机重启后自动拉起，手动 `stop` 除外 |

### 2. 镜像标签选型铁律
- **永远写死版本号**（如 `redis:7-alpine`、`nginx:1.27`、`mysql:8.0`），生产禁用默认 `:latest`。
- `alpine` 变体基于极简 Alpine Linux，体积小、下载快、漏洞少；但通常没有 `bash`，进容器用 `sh`。
- 镜像名**后面**追加的命令会**替换**镜像默认启动命令（例如 `docker run -it --rm redis:7-alpine sh` 不启动服务，直接进 shell 调试）。

---

## 三、日常生命周期与镜像管理命令

```bash
# ===== 容器状态 =====
docker ps                          # 查看正在运行的容器
docker ps -a                       # 查看所有容器（含启动失败/已停止的，排错必敲）
docker port <容器名>                # 专门查看容器映射了哪些端口

# ===== 启停与删除 =====
docker start <容器名>               # 启动已存在的容器
docker stop <容器名>                # 优雅停止（发 SIGTERM，最多等 10s 再强杀）
docker restart <容器名>             # 重启容器
docker rm <容器名>                  # 删除已停止的容器
docker rm -f <容器名>               # 强制删除（可直接删运行中的容器）

# ===== 镜像管理 =====
docker images                      # 查看本地已有镜像
docker pull <镜像:标签>             # 单独拉取镜像
docker rmi <镜像:标签或ID>          # 删除本地镜像
```

### ⚠️ 两个高频易混点
1. **`docker run` vs `docker start`**：
   - `docker run <镜像名>` = `create` + `start`，用**镜像**造一个全新容器（如果创建成功但因端口冲突启动失败，空壳容器已经占用了容器名，需先 `docker rm -f`）。
   - `docker start <容器名>` = 把一个**已存在的旧容器**重新开机。
2. **容器参数不可直接修改**：
   - 创建后无法直接改 `-p`、`-e`、`-v`。标准工作流永远是：**删旧建新**（`docker rm -f` + 重新 `docker run`）。

---

## 四、测试 & 线上排障 5 件套（每天必用）

```bash
# ① 看日志（切忌直接 docker logs 刷爆终端，务必带 --tail 或 --since）
docker logs -f --tail 100 <容器名>             # 实时滚动查看最后 100 行
docker logs --since 10m <容器名>               # 查看最近 10 分钟日志
docker logs --tail 500 <容器名> | grep ERROR   # 过滤关键字报错

# ② 进入运行中的容器（退出 exit 不会停止容器！）
docker exec -it <容器名> bash                  # Debian / Ubuntu 系镜像
docker exec -it <容器名> sh                    # Alpine 等精简镜像
docker exec -it dev-redis redis-cli -a 123456  # 直接在容器内执行客户端命令

# ③ 查看容器完整“体检报告”（IP、环境变量、挂载、端口、OOM 状态）
docker inspect <容器名>
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <容器名>
docker inspect -f '{{json .HostConfig.PortBindings}}' <容器名>

# ④ 实时查看 CPU / 内存 / 网络 IO 占用（容器版 top）
docker stats                       # 实时刷新（Ctrl+C 退出）
docker stats --no-stream <容器名>  # 只看当前快照

# ⑤ 宿主机与容器互拷文件（紧急捞日志、JVM Heap Dump、塞临时文件）
docker cp <容器名>:/app/logs/app.log ./        # 容器 → 宿主机
docker cp ./temp.conf <容器名>:/tmp/temp.conf  # 宿主机 → 容器
```

---

## 五、服务器磁盘空间监控与清理

```bash
docker system df            # 查看镜像、容器、数据卷、构建缓存各自占了多少磁盘
docker image prune          # 清理无用悬空镜像（<none>）
docker container prune      # 清理所有已停止的容器
docker system prune         # 综合清理已停止容器 + 无用网络 + 悬空镜像（生产慎加 -a / --volumes）
```

---

## 六、高频报错与退出码排障速查

### 1. 容器一启动就退出：看退出码 + 第一时间敲 `docker logs <容器名>`

| 状态码 | 含义 | 常见原因与解法 |
| :--- | :--- | :--- |
| **`Exited (0)`** | 正常退出 | 容器生命周期绑定 **PID 1 主进程**！服务不能用 `nohup ... &` 转后台，必须前台阻塞运行（如 `java -jar`、`nginx -g 'daemon off;'`）。 |
| **`Exited (1)`** | 应用报错退出 | 业务配置错、连不上数据库、端口冲突，直接看 `docker logs`。 |
| **`Exited (127)`** | 命令找不到 | 启动命令拼错，或镜像标签误敲空格（如 `nginx:1.27 alpine` 把 `alpine` 当成了启动命令）。 |
| **`Exited (137)`** | 被内核强杀（SIGKILL） | 线上 **90% 是内存超限触发 OOMKilled**（用 `docker inspect` 查 `OOMKilled` 字段）。 |

### 2. 命令常见报错速查
- **`invalid reference format`**：镜像名/标签含非法字符（如 `=`、大写字母、中文符号），或前面参数漏写导致后续内容被误认成镜像名。
- **`executable file not found in $PATH`**：`docker exec` 敲错了命令名，或精简镜像没装 `bash`/`vim`/`curl`（换 `sh`）。
- **Linux 多行命令拆分**：每行末尾必须加 **`\`** 且后面**不能有空格**；否则 Bash 会把每行当成独立命令执行。
