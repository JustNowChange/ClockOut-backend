# ClockOut 后端逆向工程（RE）文档

> 分析对象：`H:\项目1\ClockOut\demo`（Spring Boot 后端）
> 分析方式：全量源码静态走查（Controller / Service / Mapper / Interceptor / 配置 / SQL）
> 文档基线：仓库当前工作区代码，分析日期 2026-12-01
> 结论先行：这是一个「双 Token + Redis 单文档白名单 + 刷新真轮换」的简历展示/管理系统后端，核心业务为**用户认证会话管理**、**简历（核心信息 + 动态模块）CRUD**、**管理端用户治理（封禁/解封/踢人/统计）**。

---

## 0. 快速索引

| 主题 | 章节 |
|---|---|
| 技术栈与目录 | [1. 系统概览](#1-系统概览) |
| 分层与请求链路 | [2. 整体架构](#2-整体架构) |
| 全部 HTTP 接口 | [3. 接口清单](#3-接口清单) |
| Token / Redis / 封禁机制 | [4. 认证与会话机制](#4-认证与会话机制) |
| 表结构与 Redis Key | [5. 数据模型](#5-数据模型) |
| 简历与管理端业务规则 | [6. 业务逻辑](#6-业务逻辑) |
| 安全审计与缺陷 | [7. 安全审计](#7-安全审计) / [8. 一致性与缺陷清单](#8-一致性与缺陷清单) |
| 构建部署 | [9. 构建与部署](#9-构建与部署) |
| 文件索引 | [10. 附录：类与文件索引](#10-附录类与文件索引) |

---

## 1. 系统概览

### 1.1 技术栈

| 项 | 版本 / 取值 | 依据 |
|---|---|---|
| 框架 | Spring Boot 2.7.18（`javax.servlet` 命名空间） | [pom.xml](file:///h:/项目1/ClockOut/demo/pom.xml#L6-L8) |
| 语言 / 编译级别 | Java 11 | [pom.xml](file:///h:/项目1/ClockOut/demo/pom.xml#L19-L21) |
| Web | spring-boot-starter-web（内嵌 Tomcat） | [pom.xml](file:///h:/项目1/ClockOut/demo/pom.xml#L46-L49) |
| 持久层 | MyBatis 2.3.2 + MySQL Connector/J 8.4.0 | [pom.xml](file:///h:/项目1/ClockOut/demo/pom.xml#L64-L84) |
| 缓存/会话 | Spring Data Redis（Lettuce） | [pom.xml](file:///h:/项目1/ClockOut/demo/pom.xml#L51-L55) |
| 认证 | JJWT 0.11.5（HS256） | [pom.xml](file:///h:/项目1/ClockOut/demo/pom.xml#L105-L121) |
| 工具 | Lombok、commons-text 1.10.0（HTML 转义）、Actuator（仅 health） | [pom.xml](file:///h:/项目1/ClockOut/demo/pom.xml#L57-L62)、[application.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application.yaml#L41-L44) |
| 构建 | Maven Wrapper（`mvnw.cmd`） | `demo/mvnw.cmd` |
| 部署 | Dockerfile（Temurin 17）、vercel.json | [dockerfile](file:///h:/项目1/ClockOut/demo/dockerfile)、[vercel.json](file:///h:/项目1/ClockOut/demo/vercel.json) |

### 1.2 目录结构

```
demo/
├─ pom.xml                     # 依赖与构建
├─ mvnw.cmd / .mvn/            # Maven Wrapper
├─ resume.sql                  # 简历模块建表 + 示例数据（含 DROP TABLE）
├─ token机制文档.md            # 既有双 Token 文档
├─ dockerfile / vercel.json    # 部署脚本
└─ src/main/
   ├─ java/com/example/demo/
   │  ├─ DemoApplication.java          # 启动类，@MapperScan("com.example.demo.mapper")
   │  ├─ Controller/
   │  │  ├─ loginController.java       # 登录 / 用户信息
   │  │  ├─ RefreshToken.java          # 刷新 / 登出
   │  │  ├─ ResumeController.java      # 简历 CRUD
   │  │  ├─ admin/AdminController.java # 管理端（用户治理）
   │  │  └─ common/CommonController.java
   │  ├─ service/ + serviceImpl/       # UserService、ResumeService
   │  ├─ mapper/                       # UserMapper、AdminUserMapper、ResumeMapper、ResumeModuleMapper
   │  ├─ interceptor/                  # JWTtoken、BanInterceptor、AdminInterceptor、RateLimitInterceptor
   │  ├─ config/                       # WebMvcConfig、CorsConfig、RedisConfig
   │  ├─ context/BaseContext.java      # ThreadLocal<Long> 当前 uid
   │  ├─ un/                           # 实体：UserAccount、UserBan、AuthUserState、Resume、ResumeModule
   │  ├─ Vo/ + request/                # 出入参对象
   │  ├─ utils/                        # JWTutil、UserCacheUtils、ResumeCacheUtils、SecurityUtils
   │  ├─ properties/JwtProperties.java # sky.jwt.*
   │  ├─ constant/JwtClaimsConstant.java
   │  └─ Result/Result.java            # 统一响应
   ├─ resources/
   │  ├─ application.yaml / application-dev.yaml
   │  └─ mapper/UserMapper.xml、AdminUserMapper.xml
   └─ test/java/.../TestDataSourceController.java  # 空文件
```

### 1.3 运行时配置矩阵

`application.yaml` 通过 `spring.profiles.active: dev` **硬编码默认激活 dev**（[application.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application.yaml#L22-L23)）。

| 配置项 | 基础配置 | dev 覆盖 | 说明 |
|---|---|---|---|
| 端口 | `${SERVER_PORT}` | `9000` | [application.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application.yaml#L1-L2)、[application-dev.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application-dev.yaml#L1-L4) |
| MySQL | `${MYSQL_URL}` 等环境变量 | `localhost:3306/demo_clockout`，root/123456 | [application-dev.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application-dev.yaml#L6-L12) |
| Redis | `${REDIS_HOST:localhost}` db 0 | `localhost:6379` 密码 123456、**db 15** | [application-dev.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application-dev.yaml#L21-L27) |
| JWT 密钥 | `${JWT_SECRET_KEY}`（无默认，缺失启动失败） | `${JWT_SECRET_KEY:MicroDev123456789abcdef12345678abcdxyz}` | [application.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application.yaml#L46-L54)、[application-dev.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application-dev.yaml#L44-L52) |
| Access TTL | 1_800_000 ms（30min） | **10_000 ms（10s）** | 同上 |
| Refresh TTL | `${JWT_REFRESH-TTL}` | **6_048_000_000 ms（≈70 天）** | 同上 |
| Token 请求头 | `token` | 同 | [JwtProperties.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/properties/JwtProperties.java#L7-L17) |
| 管理员 uid | `${ADMIN_UID}` | `100001` | [application.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application.yaml#L55-L56) |
| 简历缓存 | 默认关闭 `${RESUME_CACHE_ENABLED:false}` | 开启，list 60s / detail 300s | [application.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application.yaml#L58-L66)、[application-dev.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application-dev.yaml#L56-L64) |
| 客户端 IP | Tomcat RemoteIpValve（`forward-headers-strategy: native`，受信网段正则） | 同 | [application.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application.yaml#L3-L10) |

> **关键推断**：dev 的 Access Token 只有 10 秒，意味着开发环境几乎每个业务请求前都必须先 refresh；dev 的 Refresh TTL 为 70 天而非注释声称的 7 天。

---

## 2. 整体架构

### 2.1 分层

```
HTTP 请求
   │
   ├─ CorsConfig            （/**，仅放行 http://localhost:5173）
   ├─ Tomcat RemoteIpValve  （解析真实客户端 IP）
   │
   ├─ Interceptor 链（按注册顺序）
   │   1. JWTtoken          /api/**（排除 login/register/refresh/logout、/image/**）
   │   2. BanInterceptor    同上，读 JWT 递入的鉴权快照，本地判定封禁
   │   3. AdminInterceptor  仅 /api/admin/**
   │   4. RateLimitInterceptor /api/**（仅排除 /image/**）
   │
   ├─ Controller            （取 BaseContext.uid）
   ├─ Service               （业务校验、事务、缓存失效）
   ├─ Mapper/MyBatis        （注解 SQL + 2 个 XML）
   └─ MySQL / Redis
```

- 拦截器注册顺序见 [WebMvcConfig.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/config/WebMvcConfig.java#L33-L66)。
- 所有 Controller 统一返回 `Result<T>`（`code=1` 成功，`code=0` 失败），见 [Result.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Result/Result.java#L25-L43)。
- 鉴权失败不走 `Result`，而是**直接写 HTTP 状态码 + JSON 字符串**：
  - 401：Token 缺失/过期/类型错/jti 不匹配（[JWTtoken.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/interceptor/JWTtoken.java#L40-L78)）
  - 403：封禁中 / 非管理员（[BanInterceptor.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/interceptor/BanInterceptor.java#L52-L65)、[AdminInterceptor.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/interceptor/AdminInterceptor.java#L51-L55)）
  - 429：超出限流（[RateLimitInterceptor.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/interceptor/RateLimitInterceptor.java#L57-L63)）

### 2.2 统一响应格式

```json
{ "code": 1, "msg": null, "data": { } }
{ "code": 0, "msg": "错误原因", "data": null }
```

- `Result.success()` / `success(obj)` / `error(msg)` 三种工厂方法。
- 业务异常（如手机号格式错误）由 Controller 捕获 `RuntimeException` 后转 `Result.error`，**HTTP 状态仍为 200**。

---

## 3. 接口清单

> 鉴权列说明：**白名单** = 不经过 JWT 拦截器；**登录** = 需 `token` 头且 `tokenType=access` 且 jti 与会话一致；**管理员** = 在登录基础上要求 `BaseContext.uid == sky.admin-uid`。

### 3.1 认证 `/api/auth`

| 方法 | 路径 | 鉴权 | 入参 | 出参（data） |
|---|---|---|---|---|
| POST | `/api/auth/login` | 白名单 | JSON `{username, password}` | `{id, name, username, token, refreshToken}` |
| GET | `/api/auth/user-info/{uid}` | 登录 | Path `uid` | `{id, name, email}` |
| POST | `/api/auth/refresh` | 白名单 | Header `RefreshToken` | `{id, token, refreshToken}`（新双 Token） |
| POST | `/api/auth/logout` | 白名单 | Header `RefreshToken`（可缺失） | `"退出成功"` |

补充：
- 登录成功会更新 `last_login_time` / `last_login_ip`，并覆盖写 `auth:user:{uid}`（单设备互踢），见 [loginController.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Controller/loginController.java#L40-L130)。
- 登录前查库校验封禁，存在生效封禁直接返回 `code=0`「账号已被封禁: 原因」。
- 登录密码比较为 **MD5(无盐)**：[UserServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/UserServiceImpl.java#L36-L56)。
- **`/api/auth/register` 在拦截器白名单中，但项目里没有任何注册接口实现**（全量搜索仅见白名单字符串）。

请求示例：

```http
POST /api/auth/login
Content-Type: application/json

{"username":"demo","password":"123456"}
```

```json
{
  "code": 1,
  "msg": null,
  "data": {
    "id": 100001,
    "name": "管理员",
    "username": "demo",
    "token": "eyJhbGci...",
    "refreshToken": "eyJhbGci..."
  }
}
```

### 3.2 简历 `/api/resume`

| 方法 | 路径 | 鉴权（实际） | 说明 |
|---|---|---|---|
| GET | `/api/resume` | 登录 | 获取本人简历；不存在则创建空简历 + 5 个默认模块 |
| PUT | `/api/resume` | 登录 | 更新核心信息（姓名/职位/电话/邮箱/城市/GitHub/简介） |
| GET | `/api/resume/list` | 登录 | 他人简历列表（排除自己），聚合教育/经历/项目数/技能 |
| GET | `/api/resume/{id}` | 登录 | 查看指定简历；非本人查看自动脱敏电话/邮箱 |
| POST | `/api/resume/module` | 登录 | 新增模块 |
| PUT | `/api/resume/module/{id}` | 登录 | 更新模块标题与内容 |
| DELETE | `/api/resume/module/{id}` | 登录 | 删除模块 |
| PATCH | `/api/resume/module/sort` | 登录 | 批量调整模块顺序 |

> 注意：源码注释称 `GET /api/resume/{id}`「不需要登录」，但它位于 `/api/**` 且未加入白名单，**实际必须携带 access token**。

请求/响应示例（核心信息更新）：

```http
PUT /api/resume
token: <accessToken>
Content-Type: application/json

{
  "name": "李四",
  "title": "前端工程师",
  "phone": "13911111111",
  "email": "lisi@example.com",
  "location": "北京",
  "github": "github.com/lisi",
  "summary": "3 年前端经验"
}
```

返回 `data` 为 `{name,title,phone,email,location,github,summary}`。

新增模块：

```http
POST /api/resume/module
token: <accessToken>

{"moduleType":"project","moduleTitle":"项目经验","content":"[{\"name\":\"X\"}]"}
```

### 3.3 管理端 `/api/admin`（登录 + 管理员）

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/admin/info` | 当前管理员资料 |
| GET | `/api/admin/stats` | 总览：用户总数/在线数/封禁数/今日新增 |
| GET | `/api/admin/users?page=&pageSize=&keyword=&banType=&online=` | 用户分页列表 |
| POST | `/api/admin/users/{uid}/ban` | 封禁（临时/永久） |
| POST | `/api/admin/users/{uid}/unban` | 解封 |
| POST | `/api/admin/users/{uid}/kick` | 踢下线（不写封禁） |

参数与规则：
- `page` 最小 1；`pageSize` 限制 1~50；`banType` 仅 0/1/2，`online` 仅 0/1，非法值按「不筛选」处理（[AdminController.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Controller/admin/AdminController.java#L65-L91)）。
- 封禁请求体：`{banType:1|2, banReason:"必填≤512", banEnd:"yyyy-MM-dd HH:mm:ss"}`；临时封禁 `banEnd` 必填且晚于当前时间；禁止操作自己。
- 解封：一次性撤销该 uid **全部**未解封记录；返回 0 行则提示「没有生效中的封禁」。
- 踢人：直接删除 Redis `auth:user:{uid}`。

### 3.4 通用 `/api/common`

| 方法 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| GET | `/api/common/me` | 登录 | 当前登录用户资料 |

### 3.5 实际鉴权矩阵

| 路径前缀 | JWT | 封禁 | 管理员 | 限流 |
|---|---|---|---|---|
| `/api/auth/login` `/refresh` `/logout` | ✗ | ✗ | ✗ | ✓（按 IP） |
| `/api/auth/user-info/**` | ✓ | ✓ | ✗ | ✓ |
| `/api/resume/**` | ✓ | ✓ | ✗ | ✓ |
| `/api/common/**` | ✓ | ✓ | ✗ | ✓ |
| `/api/admin/**` | ✓ | ✓ | ✓ | ✓ |
| `/image/**` | ✗ | ✗ | ✗ | ✗ |

> `/api/auth/register` 在白名单中但无实现；`/image/**` 也被排除，但项目未注册任何静态资源处理器，实际访问为 404。

---

## 4. 认证与会话机制

### 4.1 Token 结构

| 维度 | Access Token | Refresh Token |
|---|---|---|
| Claim `uid` | 用户 uid | 用户 uid |
| Claim `tokenType` | `"access"` | `"refresh"` |
| Claim `jti` | 同一会话共用 | 同一会话共用 |
| TTL | `sky.jwt.ttl` | `sky.jwt.refresh-ttl` |
| 传递位置 | Header `token` | Header `RefreshToken` |
| 用途 | 业务接口 | 仅 `/api/auth/refresh` |

签发/验签：HS256，`Keys.hmacShaKeyFor(secretKey.getBytes(UTF_8))`，见 [JWTutil.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/utils/JWTutil.java#L23-L51)。Claim 常量见 [JwtClaimsConstant.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/constant/JwtClaimsConstant.java#L5-L16)。

### 4.2 Redis 鉴权数据模型（单文档）

| 项 | 值 |
|---|---|
| Key | `auth:user:{uid}`（一 uid 一 key） |
| Value | `AuthUserState` JSON：`session{jti,loginTime,loginIp}` + `ban{banType,reason,banEnd}` |
| TTL | 登录时 = refresh TTL；刷新时保持剩余 PTTL（绝对有效期，不续期） |
| 载体类 | [AuthUserState.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/un/AuthUserState.java#L12-L42) |

```json
{
  "session": { "jti": "9f8e7d6a...", "loginTime": 1764560000000, "loginIp": "1.2.3.4" },
  "ban": { "banType": 0, "reason": "", "banEnd": null }
}
```

工具方法见 [UserCacheUtils.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/utils/UserCacheUtils.java#L85-L171)：
- `getAuthState`：GET + Jackson 反序列化，JSON 损坏则删 key 当不存在。
- `saveAuthState`：整包 SET（覆盖 = 单设备互踢）。
- `deleteAuthState`：DEL 整 key（登出/踢人/封禁）。
- `patchBan`：Lua 只改 `ban` 三字段，保留 `session`。
- `rotateSession`：Lua 原子轮换。
- `getOnlineUids`：SCAN `auth:user:*` 解析 uid（key 存在即「在线」）。

### 4.3 登录流程

```mermaid
sequenceDiagram
  participant C as Client
  participant LC as loginController
  participant DB as MySQL
  participant R as Redis
  C->>LC: POST /api/auth/login {username,password}
  LC->>DB: select user_account where username & is_delete=0
  LC->>LC: MD5(password) 比对 password_hash
  LC->>DB: 查询生效封禁 (revoke_time is null 且 永久/未到期)
  alt 封禁中
    LC-->>C: code=0 账号已被封禁
  else 正常
    LC->>DB: update last_login_time/IP
    LC->>LC: 生成 jti，签发 access+refresh
    LC->>R: SET auth:user:{uid} = {session,ban} EX refreshTtl
    LC-->>C: {id,name,username,token,refreshToken}
  end
```

关键点：登录时把**封禁快照**一并写入 Redis，后续请求无需查库。

### 4.4 业务请求校验

1. 取 Header `token` → `JWTutil.parseJWT`（验签 + exp）。
2. `tokenType` 必须为 `access`，否则 401（refresh token 不能访问业务接口）。
3. 一次 Redis GET 取 `AuthUserState`。
4. `session.jti` 必须与 token 中 `jti` 完全一致，否则 401（登出/被踢/旧 token/多设备挤下线）。
5. 将完整状态放入 `request attribute`（`auth.user.state`）并 `BaseContext.setCurrentId(uid)`。
6. `BanInterceptor` 直接读该 attribute，本地判定 `banType==2` 或 `banType==1 && banEnd>now`，命中返回 403。
7. `afterCompletion` 清理 ThreadLocal。

实现见 [JWTtoken.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/interceptor/JWTtoken.java#L26-L88)、[BanInterceptor.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/interceptor/BanInterceptor.java#L31-L80)。

**设计要点**：拦截器全程 0 次 DB、1 次 Redis；封禁状态变更只通过管理端写 Redis 生效，直接改库不会影响在线会话。

### 4.5 刷新（Refresh Token Rotation）

```mermaid
sequenceDiagram
  participant C as Client
  participant RT as RefreshToken
  participant R as Redis
  C->>RT: POST /api/auth/refresh  Header: RefreshToken
  RT->>RT: 验签 + exp + tokenType=refresh
  RT->>R: EVAL ROTATE_SESSION_LUA(key, oldJti, newJti, now)
  R-->>RT: ok / invalid / banned
  alt ok
    RT->>RT: 用 newJti 签发新 access+refresh
    RT-->>C: 新双 Token
  else invalid
    RT-->>C: code=0 登录状态已失效
  else banned
    RT-->>C: code=0 账号已被封禁
  end
```

Lua 脚本（[UserCacheUtils.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/utils/UserCacheUtils.java#L50-L72)）原子完成：
1. key 不存在 → `invalid`；
2. `session.jti != ARGV[1]` → `invalid`（旧 token 重放）；
3. ban 生效 → `banned`（附带原因）；
4. 否则 `session.jti = 新jti`，按 `PTTL` 剩余时间写回（不续期）。

> 结果：每次刷新旧双 Token 立刻作废；会话总寿命从登录起单调递减。

### 4.6 登出 / 踢人 / 封禁 / 解封

| 场景 | 动作 | 生效 |
|---|---|---|
| 登出 | 解析 RefreshToken → DEL `auth:user:{uid}`；解析失败也返回成功（幂等） | 立即 |
| 踢人 | DEL key（不写封禁） | 下次请求 401 |
| 封禁 | 同事务撤销该 uid 全部未解封记录 → 插入新 `user_ban` → DEL key | 立即 |
| 解封 | 撤销全部未解封记录 → 若在线则 Lua 补丁 `ban={0,"",null}` | 立即（离线用户下次登录查库生效） |
| 再次登录 | 整包覆盖 key，jti 变更 | 旧设备下次请求 401 |
| 临时封禁自然到期 | 快照 `banEnd` 过期，本地判定自动放行 | 到期即放行（无需写 Redis） |
| 会话 7 天不活跃 | key TTL 到期 | 到期后 401 |

### 4.7 限流

- 维度：已登录 `u:{uid}`，未登录 `ip:{ip}`（[RateLimitInterceptor.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/interceptor/RateLimitInterceptor.java#L40-L63)）。
- 固定窗口 60 秒 / 最多 60 次，Redis `INCR` + 首次 `EXPIRE`。
- 超限返回 HTTP 429 + JSON。
- 登录、刷新同样受限流（按 IP），可作为撞库的兜底。

### 4.8 客户端真实 IP

- `application.yaml` 启用 `server.forward-headers-strategy: native`，配置 Tomcat `RemoteIpValve` 受信代理网段正则与 `X-Forwarded-For`。
- 业务代码统一使用 `request.getRemoteAddr()`，不自行解析代理头（[loginController.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Controller/loginController.java#L155-L162)、[RateLimitInterceptor.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/interceptor/RateLimitInterceptor.java#L68-L75)）。
- 目的：直连时忽略伪造 XFF；经受信代理时取真实客户端 IP，防止换 XFF 绕过 IP 限流。

---

## 5. 数据模型

### 5.1 MySQL 表

#### `user_account`（DDL 未随仓库提供，按实体/映射推断）

| 列 | 类型（推断） | 说明 |
|---|---|---|
| `uid` | BIGINT PK AI | 用户 ID |
| `username` | VARCHAR | 登录名（唯一性未在代码体现） |
| `password_hash` | VARCHAR | MD5 hex，无盐 |
| `name` | VARCHAR | 昵称 |
| `email` | VARCHAR | 邮箱 |
| `register_time` | DATETIME | 注册时间 |
| `last_login_time` | DATETIME | 最近成功登录 |
| `last_login_ip` | VARCHAR | 最近登录 IP |
| `is_delete` | TINYINT | 软删除 0/1 |

映射：[UserAccount.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/un/UserAccount.java#L10-L37)、[UserMapper.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/mapper/UserMapper.java#L11-L32)。

#### `user_ban`（DDL 未提供，按实体/XML 推断）

| 列 | 说明 |
|---|---|
| `id` | PK AI |
| `uid` | 被封用户 |
| `ban_type` | 0 无 / 1 临时 / 2 永久 |
| `ban_start` | 封禁开始 |
| `ban_end` | 到期（永久为 NULL） |
| `ban_reason` | 原因（≤512） |
| `operator_uid` | 操作管理员 |
| `create_time` | 创建时间 |
| `revoke_time` | 解封时间（NULL = 未解封） |
| `revoke_operator` | 解封管理员 |

映射：[UserBan.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/un/UserBan.java#L11-L46)。

**封禁生效语义**：存在任意一条 `revoke_time IS NULL` 且（`ban_type=2` 或 `ban_type=1 && ban_end > NOW()`）的记录即视为封禁。代码注释建议索引 `idx_uid(uid)` 与 `idx_revoke_uid(revoke_time, uid)`，但 DDL 不在仓库中。

#### `resume`

[resume.sql](file:///h:/项目1/ClockOut/demo/resume.sql#L9-L25)：

| 列 | 类型 | 说明 |
|---|---|---|
| `id` | BIGINT PK AI | |
| `user_id` | BIGINT，UNIQUE `uk_user_id` | 一用户一份简历 |
| `name` | VARCHAR(50) | 姓名 |
| `title` | VARCHAR(100) | 职位 |
| `phone` | VARCHAR(30) | 电话 |
| `email` | VARCHAR(100) | 邮箱 |
| `location` | VARCHAR(100) | 所在地 |
| `github` | VARCHAR(100) | GitHub |
| `summary` | TEXT | 简介 |
| `created_at` / `updated_at` | DATETIME | 自动时间戳 |

索引：`idx_name(name)`、`idx_email(email)`。

#### `resume_module`

[resume.sql](file:///h:/项目1/ClockOut/demo/resume.sql#L28-L41)：

| 列 | 类型 | 说明 |
|---|---|---|
| `id` | BIGINT PK AI | |
| `resume_id` | BIGINT | 关联 `resume.id` |
| `module_type` | VARCHAR(30) | education/experience/project/skill/award/custom |
| `module_title` | VARCHAR(50) | 显示标题 |
| `sort_order` | INT | 越小越靠前 |
| `content` | JSON | 条目数组（实体中以 String 承载） |
| `created_at` / `updated_at` | DATETIME | |

索引：`idx_resume_id`、`idx_resume_type(resume_id,module_type)`、`idx_sort(resume_id,sort_order)`。

> `resume.sql` 开头包含 `DROP TABLE IF EXISTS`，属于**破坏性脚本**，不可在生产执行。

### 5.2 Redis Key 清单

| Key 模式 | 类型 | TTL | 用途 | 代码 |
|---|---|---|---|---|
| `auth:user:{uid}` | String(JSON) | refresh TTL（dev 70 天 / prod 7 天） | 会话 + 封禁快照 | [UserCacheUtils.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/utils/UserCacheUtils.java#L28) |
| `rate_limit:{u:uid \| ip:ip}` | String(counter) | 60s | 固定窗口限流 | [RateLimitInterceptor.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/interceptor/RateLimitInterceptor.java#L26-L31) |
| `resume:detail:{resumeId}` | String(JSON) | 300s | 简历详情缓存 | [ResumeCacheUtils.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/utils/ResumeCacheUtils.java#L30-L32) |
| `resume:list:{uid}` | String(JSON) | 60s | 按用户区分的列表缓存 | 同上 |
| `resume:list` | String(JSON) | 60s | 未登录列表缓存（当前无未登录入口） | 同上 |

### 5.3 缓存策略

- 读：`getDetail` / `getList` 先查 Redis，未命中查库后回填。
- 写：核心信息/模块增删改/排序后调用 `invalidateCache(resumeId)` → 删详情 + 清空全部列表缓存（[ResumeServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/ResumeServiceImpl.java#L285-L289)）。
- 缓存开关：`resume.cache.enabled`（dev=true，prod 默认 false），关闭时全部方法直接返回 null/空操作。
- 注意：清列表缓存使用 `redisTemplate.keys("resume:list:*")`（[ResumeCacheUtils.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/utils/ResumeCacheUtils.java#L122-L132)），在 Redis 集群/大库上是阻塞操作。

---

## 6. 业务逻辑

### 6.1 简历获取与初始化

`getOrCreateCurrentResume(userId)`：
1. `SELECT * FROM resume WHERE user_id=? LIMIT 1`；
2. 不存在则插入空简历；
3. 依次插入 5 个默认模块：`education/experience/project/skill/award`，标题固定为中文，`content="[]"`，`sort_order=0..4`；
4. 查询全部模块并按 `sort_order ASC, id ASC` 排序，装配 `ResumeDetailVO`。

代码：[ResumeServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/ResumeServiceImpl.java#L247-L301)。

### 6.2 核心信息更新

1. 逐字段长度校验 + HTML 转义（`SecurityUtils.sanitizeText`）；
2. 手机号（`^1[3-9]\d{9}$`，允许空格/短横）、邮箱、GitHub（URL 或用户名）格式校验；
3. 不存在简历则先创建；
4. `UPDATE resume ...`；
5. 清缓存；
6. 写审计日志（Logger 名 `AUDIT`）。

代码：[ResumeServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/ResumeServiceImpl.java#L119-L133)、[L304-L336](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/ResumeServiceImpl.java#L304-L336)。

字段限制：姓名 50、职位 100、电话 30、邮箱 100、城市 100、GitHub 100、简介 2000、模块标题 50。

### 6.3 模块 CRUD 与排序

| 操作 | 规则 |
|---|---|
| 新增 | 校验 type 非空、标题转义、content 为合法 JSON 数组且元素为对象、数组 ≤500 条、长度 ≤50000；`sort_order = max+1` |
| 更新 | 先校验模块归属（模块 → resume → userId），未传字段沿用旧值，更新后重查返回 |
| 删除 | 校验归属后物理删除 |
| 排序 | 逐条校验归属并 `UPDATE sort_order`；无事务，部分失败会留下中间状态 |

归属校验见 [ResumeServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/ResumeServiceImpl.java#L272-L283)。

### 6.4 详情脱敏

- 详情缓存中保存**未脱敏**对象。
- `getResumeByIdWithMask(id, requesterId)`：先取完整对象，若 `requesterId != null && requesterId == resume.userId` 直接返回；否则深拷贝（JSON 序列化/反序列化）后对 `phone`、`email` 脱敏。
- 手机号：`138****5678`；邮箱：`zha***@example.com`。

代码：[ResumeServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/ResumeServiceImpl.java#L215-L244)、[SecurityUtils.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/utils/SecurityUtils.java#L14-L49)。

### 6.5 列表聚合

`listResumes(currentUserId)` 排除自己，逐份简历读取模块并聚合：

| 字段 | 规则 |
|---|---|
| `education` | `education` 模块 content 第 1 条的 `school` |
| `experience` | `experience` 模块第 1 条的 `company` + ` · ` + `position` |
| `projectCount` | `project` 模块 content 数组长度 |
| `skills` | `skill` 模块前 2 个分类的 `items` 合并，最多 4 个 |

代码：[ResumeServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/ResumeServiceImpl.java#L468-L551)。

性能：N+1 查询（每份简历一次模块查询）+ 全量扫描（无分页），仅适合小数据量展示场景。

### 6.6 管理端统计与筛选

| 指标 | 实现 |
|---|---|
| `totalUsers` | `COUNT(*) FROM user_account WHERE is_delete=0` |
| `onlineUsers` | Redis `SCAN auth:user:*` 得到的 uid 数量 |
| `bannedUsers` | `COUNT(DISTINCT uid)` 生效封禁 |
| `todayNewUsers` | `register_time >= CURDATE()` |

用户列表：先 SCAN 在线 uid，SQL 中用 `IN / NOT IN` 过滤在线状态，再加载**全部**生效封禁记录在 Java 侧按 uid 建 Map 装配。见 [UserServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/UserServiceImpl.java#L92-L155)、[AdminUserMapper.xml](file:///h:/项目1/ClockOut/demo/src/main/resources/mapper/AdminUserMapper.xml#L19-L100)。

封禁事务：`adminRevokeLatestBan`（实际撤销该 uid 全部未解封记录）→ 插入新记录 → 删除 Redis key。见 [UserServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/UserServiceImpl.java#L161-L179)。

---

## 7. 安全审计

### 7.1 已实现的安全能力

| 能力 | 实现 |
|---|---|
| JWT 签名 + 过期 | HS256，`parseClaimsJws` 验签并校验 exp |
| Token 类型隔离 | 业务接口拒 refresh；刷新接口拒 access |
| 服务端会话白名单 | `session.jti` 与 token 一致才放行，支持登出/踢人/挤下线 |
| 单设备登录 | 登录整包覆盖 key |
| 刷新真轮换 | Lua 原子换代，旧 token 立即失效 |
| 封禁快照 | 登录写快照，后续 0 查库判定；封禁可立即踢下线 |
| 限流 | Redis 60 次/60 秒，按 uid 或 IP |
| 真实 IP | RemoteIpValve + 受信代理网段 |
| 输入校验 | 长度、手机号/邮箱/GitHub 正则、模块 content JSON 结构 |
| XSS 防护 | `StringEscapeUtils.escapeHtml4` 转义存储 |
| 脱敏 | 非本人查看电话/邮箱 |
| 软删除 | 查询统一过滤 `is_delete=0` |
| ThreadLocal 清理 | `afterCompletion` 防止线程复用串号 |
| CORS 白名单 | 仅 `http://localhost:5173`（非 `*`） |

### 7.2 风险清单

| 级别 | 问题 | 位置 | 影响 / 建议 |
|---|---|---|---|
| 高 | `/api/auth/user-info/{uid}` 未校验 `uid` 与当前登录用户一致 | [loginController.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Controller/loginController.java#L136-L153) | 任意登录用户可枚举他人 `name/email`（IDOR）。建议改为从 `BaseContext` 取 uid，或仅管理员可查 |
| 高 | 密码 MD5 无盐 | [UserServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/UserServiceImpl.java#L46-L52) | 彩虹表/撞库风险高。建议 BCrypt/Argon2 |
| 高 | dev 配置文件提交了数据库/Redis 密码与回退 JWT 密钥 | [application-dev.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application-dev.yaml#L6-L27)、[L44-L52](file:///h:/项目1/ClockOut/demo/src/main/resources/application-dev.yaml#L44-L52) | 若误用于生产等于密钥泄露。建议移出仓库、用环境变量/密钥管理 |
| 高 | 基础配置硬编码 `spring.profiles.active: dev` | [application.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application.yaml#L22-L23) | 生产若未显式覆盖会启用 dev 的 10s access TTL、70 天 refresh、缓存开启等。建议改为 profile 外部注入 |
| 中 | dev Access TTL 仅 10 秒 | [application-dev.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application-dev.yaml#L49) | 高频刷新、放大 refresh 攻击面；开发体验也差 |
| 中 | dev Refresh TTL 实际为 70 天（注释写 7 天） | [application-dev.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application-dev.yaml#L52) | 会话绝对有效期被放大 10 倍 |
| 中 | 刷新令牌放响应体、前端 sessionStorage | [loginController.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Controller/loginController.java#L115-L122) | XSS 可窃取长期凭证；建议配合 HttpOnly Cookie + CSRF 或严格 CSP |
| 中 | CORS 仅允许 `http://localhost:5173` | [CorsConfig.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/config/CorsConfig.java#L10-L18) | 生产前端域名会被浏览器拦截；需按环境配置 |
| 中 | 缓存清理使用 `KEYS` 模式匹配 | [ResumeCacheUtils.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/utils/ResumeCacheUtils.java#L122-L132) | 大 key 空间下阻塞 Redis；建议 SCAN + 渐进删除或维护索引集合 |
| 中 | 脱敏降级分支直接修改传入 VO | [ResumeServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/ResumeServiceImpl.java#L229-L243) | 若传入的是缓存对象，会把脱敏结果写回缓存，导致本人后续看到脱敏数据；应在降级分支做浅拷贝 |
| 中 | 模块标题重复 HTML 转义 | [ResumeServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/ResumeServiceImpl.java#L372-L376) | 已存库的 `&amp;` 再转义为 `&amp;amp;`，多次编辑后标题膨胀。建议只对原始输入转义一次 |
| 中 | 封禁事务内先删 Redis 再提交数据库 | [UserServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/UserServiceImpl.java#L161-L179) | 事务回滚时用户已被踢下线但库中无封禁记录。建议在事务提交后删缓存（`TransactionSynchronization`） |
| 低 | 无全局异常处理器 | 全局 | 未捕获异常走 Spring 默认错误响应，格式不统一；建议 `@RestControllerAdvice` |
| 低 | 无注册接口却列入白名单 | [WebMvcConfig.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/config/WebMvcConfig.java#L37-L54) | 悬空配置，易误解；应删除或补实现 |
| 低 | `moduleType` 无白名单校验 | [ResumeServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/ResumeServiceImpl.java#L136-L148) | 可写入任意类型，影响列表聚合；建议枚举校验 |
| 低 | 生产代码残留 `System.out.println` | [UserServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/UserServiceImpl.java#L43-L54)、[ResumeController.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Controller/ResumeController.java#L112) | 日志不可控、可能泄露信息 |
| 低 | JWT 无 `iss/aud/iat` | [JWTutil.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/utils/JWTutil.java#L23-L34) | 多系统共用密钥时无法区分签发方；按需补充 |
| 低 | `BaseContext.threadLocal` 为 public 静态字段 | [BaseContext.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/context/BaseContext.java#L5) | 任意代码可篡改；建议私有化 |

---

## 8. 一致性与缺陷清单

| 类型 | 内容 | 位置 |
|---|---|---|
| 注释与行为不符 | `GET /api/resume/{id}` 注释写「不需要登录」，实际必须登录 | [ResumeController.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Controller/ResumeController.java#L62-L84) |
| TODO 未完成 | 简历核心更新/模块更新仍有「上线前改为 POST」的 TODO | [ResumeController.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Controller/ResumeController.java#L38-L47)、[L100-L117](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Controller/ResumeController.java#L100-L117) |
| TODO 未完成 | 管理端封禁注释「需改为 ip 封禁」 | [AdminController.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Controller/admin/AdminController.java#L93-L97) |
| 命名误导 | `adminRevokeLatestBan` 实际撤销该 uid 全部未解封记录 | [AdminUserMapper.xml](file:///h:/项目1/ClockOut/demo/src/main/resources/mapper/AdminUserMapper.xml#L108-L113) |
| 冗余代码 | `Result` 中存在空实现构造器 | [Result.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Result/Result.java#L18-L19) |
| 死代码 | `CommoUpdateUser` 未对外暴露 | [UserMapper.xml](file:///h:/项目1/ClockOut/demo/src/main/resources/mapper/UserMapper.xml#L6-L14) |
| 无效测试 | 测试目录仅一个空类 | `src/test/java/.../TestDataSourceController.java` |
| 脚本风险 | `resume.sql` 含 `DROP TABLE` 并插入示例数据 | [resume.sql](file:///h:/项目1/ClockOut/demo/resume.sql#L1-L8) |
| 缺失建表 | `user_account`、`user_ban` 的 DDL 未在仓库中 | — |
| Docker 缺陷 | exec 形式 ENTRYPOINT 中的 `${PORT}` 不会展开；且运行时 JDK17 与 Java11 编译级别不一致 | [dockerfile](file:///h:/项目1/ClockOut/demo/dockerfile#L1-L5) |
| Vercel 配置可疑 | 使用 `@vercel/java` 构建并将所有路由指向 `/`，不适合 Spring Boot API | [vercel.json](file:///h:/项目1/ClockOut/demo/vercel.json) |
| 环境变量名 | `${JWT_REFRESH-TTL}` 含连字符，Bash 无法直接 export（需 `env 'JWT_REFRESH-TTL=...'`） | [application.yaml](file:///h:/项目1/ClockOut/demo/src/main/resources/application.yaml#L54) |
| 全表扫描 | 简历列表无分页、N+1 模块查询 | [ResumeMapper.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/mapper/ResumeMapper.java#L26-L27) |
| 管理端性能 | 每次列表请求 SCAN 全量在线 key + 加载全量生效封禁 | [UserServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/UserServiceImpl.java#L107-L155) |
| 排序非原子 | 批量排序逐条更新且无事务 | [ResumeServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/ResumeServiceImpl.java#L402-L414) |
| 登录信息泄露 | 登录失败仅返回统一提示，但服务端 `System.out` 区分「用户不存在/密码错误」 | [UserServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/UserServiceImpl.java#L42-L53) |

---

## 9. 构建与部署

### 9.1 本地构建

```powershell
cd H:\项目1\ClockOut\demo
.\mvnw.cmd clean package
.\mvnw.cmd spring-boot:run
```

- `mvn` 未加入 PATH，必须使用 Maven Wrapper。
- 默认激活 `dev` profile，监听 `9000`。
- 需要本地 MySQL（`demo_clockout`）与 Redis（db 15）。

### 9.2 生产环境变量

| 变量 | 必填 | 说明 |
|---|---|---|
| `SERVER_PORT` | 是 | 服务端口 |
| `MYSQL_URL` | 是 | 例：`mysql://host:3306/db`（拼在 `jdbc:` 后） |
| `MYSQL_USER` / `MYSQL_ROOT_PASSWORD` | 是 | 数据库账号密码 |
| `REDIS_HOST` / `REDIS_PORT` / `REDIS_PASSWORD` | 否 | 默认 localhost:6379 无密码 |
| `JWT_SECRET_KEY` | 是 | HS256 密钥，建议 ≥32 字节随机串 |
| `JWT_REFRESH-TTL` | 是 | 刷新令牌毫秒数（建议 604800000） |
| `ADMIN_UID` | 是 | 管理员 uid |
| `RESUME_CACHE_ENABLED` | 否 | 默认 false |

### 9.3 上线前检查清单

1. 用 `SPRING_PROFILES_ACTIVE=prod` 覆盖基础配置中的 `dev`。
2. 轮换并外置所有密钥、数据库/Redis 口令。
3. 修正 CORS 白名单为生产前端域名。
4. 修正 Dockerfile 端口参数（改用 `ENV SERVER_PORT` 或 `-Dserver.port`）。
5. 将 access TTL 恢复为 30 分钟。
6. 为 `user_account`、`user_ban` 补齐 DDL 与索引（`idx_uid`、`idx_revoke_uid`）。
7. 移除 `resume.sql` 的 `DROP TABLE` 后再用于迁移。
8. 修复 `/api/auth/user-info/{uid}` 越权读取。
9. 将 `System.out.println` 替换为日志框架。
10. 为简历列表补充分页，避免全表扫描。

---

## 10. 附录：类与文件索引

### 10.1 Controller

| 类 | 路由 | 职责 |
|---|---|---|
| [loginController.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Controller/loginController.java) | `/api/auth` | 登录、按 uid 查用户 |
| [RefreshToken.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Controller/RefreshToken.java) | `/api/auth` | 刷新、登出 |
| [ResumeController.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Controller/ResumeController.java) | `/api/resume` | 简历 CRUD |
| [AdminController.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Controller/admin/AdminController.java) | `/api/admin` | 统计、列表、封禁/解封/踢人 |
| [CommonController.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/Controller/common/CommonController.java) | `/api/common` | 当前用户资料 |

### 10.2 Service

| 接口 | 实现 | 职责 |
|---|---|---|
| [UserService.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/UserService.java) | [UserServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/UserServiceImpl.java) | 登录、用户查询、管理端治理 |
| [ResumeService.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/ResumeService.java) | [ResumeServiceImpl.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/service/serviceImpl/ResumeServiceImpl.java) | 简历与模块、校验、脱敏、列表聚合 |

### 10.3 Mapper / SQL

| 文件 | 访问对象 |
|---|---|
| [UserMapper.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/mapper/UserMapper.java) | `user_account`、`user_ban`（注解 SQL） |
| [UserMapper.xml](file:///h:/项目1/ClockOut/demo/src/main/resources/mapper/UserMapper.xml) | 动态更新 |
| [AdminUserMapper.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/mapper/AdminUserMapper.java) + [XML](file:///h:/项目1/ClockOut/demo/src/main/resources/mapper/AdminUserMapper.xml) | 管理端统计/分页/封禁 |
| [ResumeMapper.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/mapper/ResumeMapper.java) | `resume` |
| [ResumeModuleMapper.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/mapper/ResumeModuleMapper.java) | `resume_module` |

### 10.4 基础设施

| 类 | 职责 |
|---|---|
| [WebMvcConfig.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/config/WebMvcConfig.java) | 拦截器注册 |
| [CorsConfig.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/config/CorsConfig.java) | CORS |
| [RedisConfig.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/config/RedisConfig.java) | RedisTemplate 序列化 |
| [JWTtoken.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/interceptor/JWTtoken.java) | Token 校验 + 会话白名单 |
| [BanInterceptor.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/interceptor/BanInterceptor.java) | 封禁判定 |
| [AdminInterceptor.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/interceptor/AdminInterceptor.java) | 管理员判定 |
| [RateLimitInterceptor.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/interceptor/RateLimitInterceptor.java) | 限流 |
| [UserCacheUtils.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/utils/UserCacheUtils.java) | 会话/封禁 Redis 操作 + Lua |
| [ResumeCacheUtils.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/utils/ResumeCacheUtils.java) | 简历缓存 |
| [SecurityUtils.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/utils/SecurityUtils.java) | 脱敏、HTML 转义、截断 |
| [JWTutil.java](file:///h:/项目1/ClockOut/demo/src/main/java/com/example/demo/utils/JWTutil.java) | JWT 签发/解析 |

---

**文档结束**
