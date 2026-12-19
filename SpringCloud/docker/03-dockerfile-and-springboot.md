# 第 3 课：Spring Boot 容器化与 Dockerfile 深度实战手册

> **定位**：面向 Java / Spring Boot 工程师，由浅入深吃透 Dockerfile 语法、核心避坑、构建底层原理与企业线上发布全流程，随时可查、可直接套用。

---

## 一、Dockerfile 的本质（为什么不能用 `docker commit`？）

**Dockerfile 就是「把制作镜像的每一步写成代码（IaC）」。**

- **为什么严禁手动 `exec` 进容器装软件再用 `docker commit`？**
  1. **黑盒不可追溯**：过几个月没人知道里面装了啥、改了哪些配置；
  2. **无法版本管理**：不能进 Git 做 Code Review 和变更审计；
  3. **臃肿不安全**：操作时残留的临时包、日志全被拍进镜像。
- **Dockerfile 的价值**：纯文本文件，和业务源码一起进 Git 仓库。无论在本地 WSL、同事电脑还是公司 CI 流水线，执行同一条 `docker build`，都能 **100% 复现出完全一致的镜像**。

---

## 二、从零上手：5 行入门版 → 生产多阶段构建版

### 1. 最简 5 行新手版（已有现成 `target/app.jar` 时）
```dockerfile
FROM eclipse-temurin:17-jre-alpine     # 1. 选底座：装好 Java 17 JRE 的轻量 Linux
WORKDIR /app                           # 2. 创建并进入工作目录 /app
COPY target/app.jar app.jar            # 3. 把宿主机打好的 jar 拷进容器 /app/app.jar
EXPOSE 8080                            # 4. 备注说明：应用监听 8080 端口
ENTRYPOINT ["java", "-jar", "app.jar"] # 5. 容器启动时执行的主进程命令
```

### 2. 生产级多阶段构建版（Multi-stage Build，逐行精讲）

> **核心思想（厨房 vs 饭桌）**：第 1 个 `FROM` 是厨房（带 Maven + JDK 编译打包），第 2 个 `FROM` 是饭桌（只用极简 JRE，**只把炒好的 `app.jar` 端过来**，把整个厨房彻底扔掉）。宿主机无需装 JDK/Maven，且成品镜像瘦身 60%+！

```dockerfile
# ========== 第一阶段：编译打包（Builder） ==========
# 1. 拿官方带 Maven 3.9 + JDK 17 的镜像，起个外号叫 builder
FROM maven:3.9-eclipse-temurin-17-alpine AS builder
# 2. 创建并切换到 /build 目录
WORKDIR /build

# 3. 先单独拷贝 pom.xml 和阿里云镜像源 settings.xml（为了利用层缓存！）
COPY pom.xml settings.xml ./
# 4. 提前下载全部依赖到本地缓存（-B 关闭进度条刷屏；以后只改业务代码时这一层直接秒过！）
RUN mvn -s settings.xml dependency:go-offline -B

# 5. 再拷贝天天改的业务源码并打包产出 /build/target/app.jar
COPY src ./src
RUN mvn -s settings.xml package -DskipTests -B

# ========== 第二阶段：精简运行（Runtime） ==========
# 6. 推倒重来！换极简 JRE 镜像，前面几百 MB 的 Maven/JDK/源码全部丢弃
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# 7. 预设时区（防日志慢 8 小时）+ 动态 JVM 参数（启动时可用 -e JAVA_OPTS 覆盖）
ENV TZ=Asia/Shanghai \
    JAVA_OPTS="-XX:MaxRAMPercentage=75.0 -Duser.timezone=Asia/Shanghai"

# 8. 【精华】从第一阶段（builder）精准把打包好的 app.jar 抽出来
COPY --from=builder /build/target/app.jar ./app.jar

# 9. 声明监听端口（仅文档备注，外部访问仍需 docker run -p）
EXPOSE 8080

# 10. 架构师黄金启动写法：支持 $JAVA_OPTS 变量 + exec 让 java 成为 PID 1 实现优雅停机
ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar /app/app.jar"]
```

### 3. 新手从零写 Dockerfile 的 4 步万能公式
不管什么语言（Java / 前端 / Python），写 Dockerfile 就按这 4 步填空：
1. **选底座（`FROM`）**：运行它最少需要什么环境？
2. **定目录（`WORKDIR`）**：代码放容器哪个目录？（惯例 `/app`）
3. **放文件与配置（`COPY` + `ENV` + `EXPOSE`）**：把产物拷进去，设好时区与默认参数。
4. **定启动命令（`ENTRYPOINT` / `CMD`）**：平时怎么**前台阻塞**启动它，就怎么写。

---

## 三、核心指令全解剖与避坑清单

> **先分清生效阶段**：
> - **构建期（`docker build` 执行，固化进镜像）**：`FROM`、`ARG`、`WORKDIR`、`COPY`、`ADD`、`RUN`
> - **运行期（`docker run` 启动容器才执行）**：`ENTRYPOINT`、`CMD`、`HEALTHCHECK`
> - **两期都生效（写入镜像元数据）**：`ENV`、`USER`、`EXPOSE`、`VOLUME`

| 指令 | 作用 | 工作高频避坑要点 |
| :--- | :--- | :--- |
| **`FROM`** | 指定基础镜像 | ① 官方 `openjdk` 已停更，改用 **`eclipse-temurin`** 或 `amazoncorretto`。<br>② 运行选 **`jre`** 不选 `jdk`。<br>③ **血泪坑**：`alpine` 缺字体且用 `musl libc`；若业务涉及**验证码画图、PDF/Excel 导出、JNI 本地库**，改用 **`eclipse-temurin:17-jre-jammy`**（Ubuntu 系）！ |
| **`WORKDIR`** | 切换工作目录（不存在自动创建） | **绝不能写 `RUN cd /app`**！每条 `RUN` 都在独立临时容器里跑，结束后目录状态丢失。 |
| **`COPY` / `ADD`** | 拷贝宿主机文件进镜像 | **99% 场景无脑用 `COPY`**。`ADD` 会自动解压 `.tar.gz` 并支持 URL，行为隐晦，仅明确需要自动解压本地压缩包时才用。 |
| **`RUN`** | 构建期执行 Linux 命令 | 下载、安装、清理缓存**必须用 `&&` 合并成同一条 `RUN`**（Alpine 用 `apk add --no-cache`，Ubuntu 末尾加 `&& rm -rf /var/lib/apt/lists/*`），原因见第五节 Whiteout 原理。 |
| **`ARG` / `ENV`** | 变量定义 | **`ARG`** 仅构建期有效（`--build-arg` 传入），容器启动后消失；**`ENV`** 构建+运行期都有效（`docker run -e` 可覆盖）。<br>**⚠️ 安全红线**：严禁把数据库密码/密钥写进 `ENV` 或 `ARG`（`docker history` / `inspect` 可明文看见）！ |
| **`EXPOSE`** | 声明容器监听端口 | **不会**自动映射到宿主机！仅作文档元信息（或配合 `docker run -P` 随机映射）。真正开放仍需 `-p 宿主机:容器`。 |
| **`USER`** | 切换运行用户（生产安全必写） | 默认以 `root`（UID 0）运行风险极高。生产建议建普通用户并 `USER appuser` 降权运行（注意用 `chown` 给日志目录赋写权限）。 |
| **`HEALTHCHECK`** | 容器健康检查（防“假死”） | `HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 CMD wget -qO- http://localhost:8080/api/info \|\| exit 1`<br>让容器状态升级为 `Up (healthy)` / `Up (unhealthy)`，精准识别进程活着但服务假死。 |

---

## 四、重点攻坚：彻底分清 `ENTRYPOINT` vs `CMD` 与 `PID 1`

### 1. `CMD` vs `ENTRYPOINT`（看 `docker run <镜像> <尾巴>` 的真实效果）

| 写法场景 | Dockerfile 示例 | 不传尾巴：`docker run app` | 传尾巴：`docker run app --port=9090` |
| :--- | :--- | :--- | :--- |
| **只写 `CMD`**<br>（默认菜单，整条替换） | `CMD ["echo", "hi"]` | 执行 `echo hi` | **`CMD` 整条被扔掉！** 试图直接执行 `--port=9090` |
| **只写 `ENTRYPOINT`**<br>（固定主菜，尾巴当参数拼上去） | `ENTRYPOINT ["echo", "hi"]` | 执行 `echo hi` | 拼接执行：`echo hi --port=9090` |
| **两者合体（黄金搭档）**<br>固定命令 + 可覆盖默认参数 | `ENTRYPOINT ["java", "-jar", "app.jar"]`<br>`CMD ["--server.port=8080"]` | 拼接执行：<br>`java -jar app.jar --server.port=8080` | **尾巴只覆盖 `CMD`，`ENTRYPOINT` 不变！**<br>`java -jar app.jar --port=9090` |

> **调试小技巧**：如果想强行临时覆盖某镜像的 `ENTRYPOINT` 进 shell 排查，用：`docker run -it --entrypoint sh <镜像>`。

---

### 2. Shell 格式 vs Exec 数组格式（线上优雅停机生死线！）

- **Shell 格式（不带中括号）**：`ENTRYPOINT java -jar app.jar`
  Docker 会偷偷包一层 `/bin/sh -c`，容器进程树变成：
  ```text
  PID 1（老大）: /bin/sh -c "java -jar app.jar"
                    └── PID 7（小弟）: java -jar app.jar
  ```
  - **优点**：能解析 `$JAVA_OPTS` 环境变量。
  - **致命缺点**：`docker stop` 只给 **PID 1** 发 `SIGTERM` 关机信号；`sh` 不转发信号给 `java`，导致每次发版卡满 10 秒后被 `kill -9` 粗暴杀掉，正在处理的请求直接中断！

- **Exec 数组格式（带中括号）**：`ENTRYPOINT ["java", "-jar", "app.jar"]`
  Docker 直接拉起 `java`：
  ```text
  PID 1（老大）: java -jar app.jar
  ```
  - **优点**：`java` 自己就是 PID 1，瞬间收到 `SIGTERM`，完美触发 Spring Boot **优雅停机（`server.shutdown: graceful`）**。
  - **唯一缺点**：不经过 shell，无法解析 `$JAVA_OPTS` 变量！

- **架构师终极融合写法（鱼和熊掌兼得）**：
  ```dockerfile
  ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar /app/app.jar"]
  ```
  1. 先由 `sh -c` 把 `$JAVA_OPTS` 展开成实际参数；
  2. `exec` 是 Linux 系统调用，**原地销毁 `sh` 并让 `java` 接替成为 PID 1**；
  3. 最终容器里只有 `PID 1: java ...`，既支持动态环境变量，又完美支持优雅停机！

---

## 五、底层核心原理（高手分水岭）

### 1. 构建上下文（Build Context）与 `.dockerignore`
执行 `docker build -t app:1.0 .` 时，末尾的 `.` 不是“Dockerfile 所在目录”，而是 **Build Context（构建上下文）**：
- Docker CLI 先按 `.dockerignore` 剔除无用文件（`target/`、`.git/`、`.idea/`、`*.log`）；
- 把剩下的目录打包发给后台守护进程 `dockerd`；
- `COPY` **只能读取上下文里的文件**（所以 `COPY ../outside.jar .` 必报错！）。

### 2. 镜像分层与 OverlayFS 的 Whiteout（白化文件）陷阱
每一条 `RUN / COPY / ADD` 都会封存成一个**只读不可变的镜像层**。
- **反面教材**：第 2 层 `RUN curl -o big.tar.gz ...`（200MB），第 3 层 `RUN rm -f big.tar.gz`。
- **底层真相**：第 2 层已只读不可改，第 3 层的 `rm` 根本删不掉第 2 层的数据，只是写了一个 **Whiteout（遮蔽标记文件）**把文件藏起来！最终镜像体积**依然包含那 200MB**！
- **解法**：**同层 `&&` 清理**，或用**多阶段构建**彻底抛弃构建层。

### 3. 层缓存（Layer Cache）精确规则与排序法则
- Docker 自上而下计算每层缓存键（上一层哈希 + 本条指令 + `COPY` 文件内容校验和）。
- **某层一旦变化，它下面所有层的缓存连坐失效！**
- **黄金排序**：**变化频率低的放上面**（基础镜像、装系统工具、`pom.xml`）→ **天天改的放下面**（`src/`、`app.jar`）。

### 4. 现代 BuildKit 缓存挂载（比 `go-offline` 更强 10 倍）
如果改了 `pom.xml` 新增 1 个依赖，`go-offline` 会整层失效重新下所有 jar。使用 Docker 23+ 默认的 BuildKit 缓存挂载：
```dockerfile
RUN --mount=type=cache,target=/root/.m2 \
    mvn -s settings.xml package -DskipTests -B
```
BuildKit 在宿主机持久化维护 `/root/.m2` 缓存（**且不打进最终镜像**），改 `pom.xml` 也只下载新增的那 1 个 jar 包！

### 5. Spring Boot 专属杀招：分层 JAR（Layered JAR）
普通 Fat JAR 动辄 80MB（其中 95% 是不变的第三方依赖），改一行代码发版就要重新推送/拉取 80MB。Spring Boot 2.3+ 可按变化频率拆成 4 层：
```dockerfile
# builder 阶段拆包
RUN java -Djarmode=layertools -jar target/app.jar extract --destination extracted

# runtime 阶段按变化频率从低到高分层 COPY（以后改代码推拉只传几百 KB 的 application 层！）
COPY --from=builder /build/extracted/dependencies/ ./
COPY --from=builder /build/extracted/spring-boot-loader/ ./
COPY --from=builder /build/extracted/snapshot-dependencies/ ./
COPY --from=builder /build/extracted/application/ ./
ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS org.springframework.boot.loader.launch.JarLauncher"]
```

### 6. JVM 容器化内存参数（防 OOMKilled 137）
- 容器里**切忌写死 `-Xmx2g`**（一旦容器 `-m` 内存调小直接 OOM 137 崩溃）。
- 生产标配 **`-XX:MaxRAMPercentage=75.0`**（自动按容器 cgroups 限额的 75% 分配堆内存，留 25% 给元空间、栈、直接内存和 OS）。

---

## 六、线上构建、排错、推拉与回滚高频命令大全

### 1. 企业常见 2 种构建流水线模式
- **模式 A（CI 外部构建 + 极简 Dockerfile）**：Jenkins / GitLab Runner 宿主机先跑 `mvn package` 产出 `target/app.jar`，Dockerfile 仅 10 行负责装进 JRE 镜像（多数中大型公司采用）。
- **模式 B（多阶段 Dockerfile 全自包含）**：构建机零环境依赖，一条 `docker build` 全包圆（云原生/多语言团队最爱）。

### 2. 高频命令速查

```bash
# ===== ① 构建镜像 =====
docker build -t springboot-demo:1.0.0 .                     # 标准构建（末尾 . 不可少）
docker build -f Dockerfile.prod -t springboot-demo:1.0.0 .  # 指定非默认 Dockerfile 文件名
docker build --progress=plain -t springboot-demo:1.0.0 .    # 展开完整构建日志（排错必加！）
docker build --no-cache -t springboot-demo:1.0.0 .          # 禁用缓存全新构建
docker build --build-arg APP_ENV=prod -t app:1.0.0 .        # 传入 ARG 构建参数

# ===== ② 镜像体检与体积瘦身排查 =====
docker images springboot-demo                               # 看镜像总大小
docker history springboot-demo:1.0.0                        # 透视每一层占多大（查镜像膨胀神器）
docker history --no-trunc springboot-demo:1.0.0             # 看完整未截断指令

# ===== ③ 推送公司私服（Harbor / 阿里云 ACR）=====
# 命名规范：<私服域名>/<项目空间>/<服务名>:<精确版本号或GitHash>
docker login harbor.company.com
docker tag springboot-demo:1.0.0 harbor.company.com/mall/order-service:1.0.0
docker push harbor.company.com/mall/order-service:1.0.0

# ===== ④ 生产发布与 10 秒回滚 =====
# 铁律：生产永远用精确版本号（如 1.0.1 或 git commit hash），禁止只用 :latest！
docker pull harbor.company.com/mall/order-service:1.0.1
docker rm -f order-service
docker run -d --name order-service --network app-net -p 8080:8080 -m 1g \
  --restart=unless-stopped \
  -e SPRING_PROFILES_ACTIVE=prod \
  harbor.company.com/mall/order-service:1.0.1
# 出 Bug 秒回滚：删容器，把镜像版本改回 1.0.0 重新 run 即可！

# ===== ⑤ 无网 / 政企内网离线部署 =====
docker save -o order-service-1.0.0.tar springboot-demo:1.0.0  # 导出为离线 tar 包
docker load -i order-service-1.0.0.tar                        # 内网服务器导入
```

---

## 七、WSL2 动手实战验证清单

配套项目已保存在 `f:\AI\Learn\docker\03-springboot-demo`，随时可在 WSL 执行以下 5 步亲手验证：

```bash
# 1. 拷到 WSL 原生目录（避开跨盘 IO 慢）
mkdir -p ~/docker-labs
cp -r /mnt/f/AI/Learn/docker/03-springboot-demo ~/docker-labs/
cd ~/docker-labs/03-springboot-demo

# 2. 构建镜像并查看完整日志
docker build --progress=plain -t springboot-demo:1.0.0 .

# 3. 透视每一层大小，验证多阶段瘦身效果
docker history springboot-demo:1.0.0
docker images springboot-demo

# 4. 限 512m 内存 + 切 prod 环境启动，并验证 JVM 堆自动计算（≈ 384MB）与上海时区
docker run -d --name my-springboot --network app-net -p 8081:8080 -m 512m \
  -e SPRING_PROFILES_ACTIVE=prod \
  springboot-demo:1.0.0
curl http://localhost:8081/api/info

# 5. 验证 PID 1 是 java 而非 sh，并触发优雅停机
docker top my-springboot
docker stop my-springboot
docker logs --tail 20 my-springboot
```
