# 第 14 周 Day 01 - 2026.12.21

> 今天推进 P120–P127（登录功能 + 会话技术 + JWT + Filter 入门），共 8 集约 2h21m
> 另有事务回炉：基础四问 4/4 全对

## 今天学了

| 集 | 时长 | 内容 |
|---|---|---|
| P120 | 26:51 | 登录认证-登录功能-实现 |
| P121 | 13:16 | 会话技术-介绍 |
| P122 | 18:59 | 会话技术-Cookie |
| P123 | 15:00 | 会话技术-Session |
| P124 | 05:05 | 会话技术-令牌方案 |
| P125 | 28:13 | JWT-生成与校验 |
| P126 | 12:47 | JWT-登录成功后下发令牌 |
| P127 | 21:12 | Filter-入门 |

## 1) 登录接口（P120）

### 请求与响应

```
POST /login
{ "username": "zhangsan", "password": "123456" }

响应：
{ "code": 1, "data": { "id": 1, "username": "zhangsan", "name": "张三", "token": "xxx.yyy.zzz" } }
```

### 三层实现

```java
// Controller
@PostMapping("/login")
public Result login(@RequestBody Emp emp) {
    LoginInfo info = empService.login(emp);
    return info != null ? Result.success(info) : Result.error("登录失败");
}
```

```java
// Service
public LoginInfo login(Emp emp) {
    // 1. 按用户名 + 密码查
    Emp e = empMapper.selectByUsernameAndPassword(emp.getUsername(), emp.getPassword());
    if (e == null) return null;
    // 2. 生成令牌
    Map<String, Object> claims = new HashMap<>();
    claims.put("id", e.getId());
    claims.put("username", e.getUsername());
    String jwt = JwtUtils.generateToken(claims);
    // 3. 返回登录信息
    return new LoginInfo(e.getId(), e.getUsername(), e.getName(), jwt);
}
```

`LoginInfo` 是一个专门用于登录响应的封装类：`id`、`username`、`name`、`token`。

### 一个安全相关的注意点

**登录失败时，不要区分"用户不存在"和"密码错误"**，统一返回"登录失败"。否则别人可以用报错差异来探测哪些用户名存在。

> 课程这里用一条 SQL 同时查用户名和密码（`where username=? and password=?`），所以天然无法区分。真实项目密码存哈希，需要先按用户名查、再比对哈希。

## 2) 会话跟踪：三种方案（P121–P124）

### 前提

**HTTP 是无状态的**——服务器不记得上一次请求是谁发的。登录之后，怎么让下一次请求证明"我已经登录过"，就是会话跟踪要解决的问题。

### 三种方案对比

| | Cookie | Session | JWT 令牌 |
|---|---|---|---|
| 数据存哪 | 客户端 | **服务端** | 客户端 |
| 服务端存储压力 | 无 | **大** | 无 |
| 能被篡改吗 | ✅ 能 | ❌ 不能 | ❌ 不能（签名） |
| 移动端 | ❌ | ❌ | ✅ |
| 集群环境 | — | ❌ 需 Session 同步 | ✅ 天然支持 |
| 谁来实现 | 容器自带 | 容器自带 | **自己写** |

**一句话记忆**：

> **Cookie 不安全，Session 扛不住集群，JWT 两者都能解决但要自己实现。**

### Session 的集群问题具体是什么

```
用户第一次请求 → 落到服务器 A → A 里存了 Session(1)
用户第二次请求 → 落到服务器 B → B 里没有 Session(1) → 判定未登录
```

解决办法要么 Session 同步（复杂有延迟），要么粘性会话（同一用户永远打同一台），都有代价。

**JWT = Cookie 的分发方式 + Session 的安全性**：数据放客户端省服务器资源，用签名保证不被篡改。

### Cookie / Session 的动手代码

课程用 `SessionController` 演示过：

```java
// Cookie：服务端写入，浏览器自动携带
response.addCookie(new Cookie("login_username", "itheima"));

// Session：存服务端，靠 JSESSIONID 找
session.setAttribute("loginUser", "tom");
Object loginUser = session.getAttribute("loginUser");
```

这两种现在只作了解，**正式方案用 JWT**。

## 3) JWT（P125–P126）

### 三段结构

```
eyJhbGciOiJIUzI1NiJ9 . eyJpZCI6MSwidXNlcm5hbWUiOiJhZG1pbiJ9 . 签名
└──── head ────┘      └──────── payload ────────┘        └ signature ┘
```

| 段 | 内容 |
|---|---|
| head | 算法信息（HS256） |
| payload | 自定义数据 + 过期时间 `exp` |
| signature | 用密钥算出来的签名 |

### 最反直觉的一点：payload 是明文

中间那段 base64 解码后就是可读的 JSON：

```json
{"id":1,"username":"admin","exp":1797844645}
```

**JWT 保证的不是"看不懂"，而是"改不了"**——改了前两段，签名就对不上。

**推论：JWT 里绝不能放密码、手机号、身份证**，只放 id、用户名这类可公开的标识。

### 工具类封装

`Jwts` 是 jjwt 库的入口类，直接用它要写一串 builder。封成工具类后只剩两个静态方法：

```java
public class JwtUtils {
    private static final String SIGN_KEY = "aXRoZWltYQ==";
    private static final long EXPIRE = 12 * 60 * 60 * 1000L;   // 12 小时

    public static String generateToken(Map<String, Object> claims) {
        return Jwts.builder()
                .signWith(SignatureAlgorithm.HS256, SIGN_KEY)
                .addClaims(claims)
                .setExpiration(new Date(System.currentTimeMillis() + EXPIRE))
                .compact();
    }

    public static Claims parseToken(String token) {
        return Jwts.parser()
                .setSigningKey(SIGN_KEY)
                .parseClaimsJws(token)
                .getBody();
    }
}
```

**密钥必须生成和解析一致**，改了会让所有已发出的令牌失效。

### 解析时的两类异常（P128 之后要用）

| 异常 | 触发条件 |
|---|---|
| `SignatureException` | 令牌被篡改 |
| `ExpiredJwtException` | 令牌过期 |

**这不是 bug，是功能**——Filter 就是靠捕获这两个异常判断"令牌无效/过期"，返回 401。

## 4) Filter 入门（P127）

Filter 是 Servlet 规范里的组件，**在请求到达 Controller 之前**做拦截。

```java
@WebFilter(urlPatterns = "/*")
public class DemoFilter implements Filter {
    @Override
    public void doFilter(ServletRequest req, ServletResponse resp, FilterChain chain) {
        // 1. 请求放行之前的逻辑（如校验令牌）
        chain.doFilter(req, resp);      // 2. 放行
        // 3. 响应返回之后的逻辑
    }
}
```

关键点：

1) **`chain.doFilter()` 是放行的开关**——不调用它，请求就停在这，不会到 Controller
2) 启动类要加 `@ServletComponentScan` 才能扫到 `@WebFilter`
3) `urlPatterns = "/*"` 表示拦截所有请求

**P128 就会在这里写令牌校验**：从请求头取 token → 解析 → 成功放行 / 失败返回 401。

## 5) 事务回炉（今天补做的）

| 题 | 结果 |
|---|---|
| 为什么新增员工要用事务 | ✅ |
| `@Transactional` 生效的三个前提 | ✅ |
| 默认回滚哪些异常 / 如何让受检异常也回滚 | ✅ |
| 为什么日志必须 `REQUIRES_NEW` | ✅ |
| 同类自调用为什么不生效 | ❌（课后补讲） |
| 事务与"先删后插"的关系 | ❌（课后补讲） |

**后两题的答案**：

- **自调用不生效**：`@Transactional` 靠代理对象实现，类内部 `this.xxx()` 调的是原始对象，绕过了代理，没有事务逻辑
- **先删后插没事务的后果**：删除已提交、插入失败 → **工作经历永久丢失**（不是不一致，是数据没了）。所以这类破坏性操作必须加事务，且建议 `rollbackFor = Exception.class`

## 今天的坑

### JWT 测试令牌过期

用 1 分钟过期时间生成的令牌，几分钟后再解析会抛 `ExpiredJwtException`。**这是正常现象**，不是密钥有问题——重新生成一个再测。

### `JwtUtils` 的包名

课程资料里是 `com.itheima.util`（无 s），项目里是 `com.itheima.utils`。复制过来**必须改 `package` 行**，否则放不进目录。

## 力扣

今日未做（week14 配额 0/5）。

## 明天计划（12.22 周二 · week14 Day02）

- [ ] **P128** Filter-令牌校验 Filter（27:50）
- [ ] **P129** Filter-详解（19:57）
- [ ] 跟敲：令牌校验跑通，未带令牌访问接口返回 401
- [ ] 力扣 1 题
- [ ] 当天 commit：第14周Day02笔记

> P128 是登录认证的真正落地：Filter 里解析请求头 token，失败返回 401。做完这一步，整个后端的接口才算真正"受保护"。
