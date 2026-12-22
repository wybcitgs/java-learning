# 第 14 周 Day 02 - 2026.12.22

> 今天推进 P127–P134（Filter + Interceptor + AOP 入门），共 8 集约 2h45m
> 📌 进度备注：昨天（12.21）的笔记把 P127 记成已完成，实际只看到 P126。本条目以 **P127 为起点** 修正，昨天的笔记不再改动。

## 今天学了

| 集 | 时长 | 内容 |
|---|---|---|
| P127 | 21:12 | Filter-入门 |
| P128 | 27:50 | Filter-令牌校验 Filter |
| P129 | 19:57 | Filter-详解 |
| P130 | 19:06 | Interceptor-入门 |
| P131 | 11:54 | Interceptor-令牌校验 Interceptor |
| P132 | 19:34 | Interceptor-详解 |
| P133 | 28:18 | AOP-基础-AOP 入门程序 |
| P134 | 17:34 | AOP-基础-核心概念 |

**进度：JavaWeb 128 / 200 集**

## 1) Filter：拦截在 Controller 之前（P127–P129）

### 基本结构

```java
@WebFilter(urlPatterns = "/*")     // 拦截所有请求
public class TokenFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) {
        // 1. 放行前的逻辑
        chain.doFilter(request, response);   // 2. 放行
        // 3. 响应返回后的逻辑
    }
}
```

**两个必须知道的点**：

1) **`chain.doFilter()` 是唯一放行口**——不调用它，请求就停在这，永远到不了 Controller
2) **启动类要加 `@ServletComponentScan`**，否则 `@WebFilter` 不会被扫描到

### 令牌校验 Filter 的实现

```java
@WebFilter(urlPatterns = "/*")
public class TokenFilter implements Filter {
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) {
        HttpServletRequest req = (HttpServletRequest) request;
        HttpServletResponse resp = (HttpServletResponse) response;

        // 1. 登录接口直接放行（否则登录请求自己就被拦了）
        if (req.getRequestURI().contains("/login")) {
            chain.doFilter(request, response);
            return;
        }

        // 2. 取请求头中的 token
        String token = req.getHeader("token");

        // 3. 没有 token → 401
        if (token == null || token.isEmpty()) {
            resp.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return;
        }

        // 4. token 非法/过期 → 401
        try {
            JwtUtils.parseToken(token);
        } catch (Exception e) {
            resp.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return;
        }

        // 5. 校验通过，放行
        chain.doFilter(request, response);
    }
}
```

**三个细节**：

- **`setStatus(401)` 之后必须 `return`**，否则会继续往下走到 `chain.doFilter()`，等于放行了未登录请求
- **`/login` 要手动判断**——Filter 没有"排除路径"的配置能力
- **Filter 里不能返回 `Result` 对象**（那套是 Spring MVC 的），只能操作 `response`

## 2) Interceptor：Spring MVC 的拦截器（P130–P132）

### 基本结构

```java
public class TokenInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        return true;    // true 放行，false 拦截
    }
}
```

### 注册（必须写配置类）

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(demoInterceptor)
                .addPathPatterns("/**")
                .excludePathPatterns("/login");     // ← 声明式排除
    }
}
```

### 令牌校验的拦截器版

```java
public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
    String token = request.getHeader("token");

    if (token == null || token.isEmpty()) {
        response.setStatus(401);
        return false;
    }

    try {
        JwtUtils.parseToken(token);
    } catch (Exception e) {
        response.setStatus(401);
        return false;
    }
    return true;
}
```

**对比 Filter 版：`/login` 的排除不用写代码了**，WebConfig 里一行 `excludePathPatterns("/login")` 搞定。

### Filter vs Interceptor（面试高频）

| | Filter | Interceptor |
|---|---|---|
| 规范 | **Servlet** | **Spring MVC** |
| 执行位置 | DispatcherServlet **之前** | DispatcherServlet **之后**、Controller **之前** |
| 能拿到什么 | 只有 request / response | **能拿到 `HandlerMethod`**（知道调的是哪个方法） |
| 依赖 Spring 容器 | 否 | 是（能注入 Bean） |
| 排除路径 | 代码里手动判断 | 配置里 `excludePathPatterns` |

**一句话**：Filter 更底层、范围更广；Interceptor 更靠内、能拿到更多上下文。**业务校验优先用 Interceptor。**

## 3) AOP 入门（P133–P134）

### 它解决什么问题

很多方法都要做同样的事（记录日志、权限校验、事务），如果在每个方法里都写一遍，重复且难维护。AOP 把这些"横切"逻辑抽出来，**不改原代码就给方法加上功能**。

### 入门程序

```java
@Aspect          // 标记为切面类
@Component       // 交给 Spring 管理
public class MyAspect {

    @Before("execution(* com.itheima.service.*.*(..))")   // 切点表达式
    public void before() {
        System.out.println("方法执行前...");
    }
}
```

依赖只需要一个：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

### 五个核心概念（P134）

| 概念 | 含义 | 对应代码 |
|---|---|---|
| **连接点 JoinPoint** | 所有"可以被增强"的方法 | 所有 Service 方法 |
| **切点 Pointcut** | **实际被选中**要增强的方法 | `execution(* com.itheima.service.*.*(..))` |
| **通知 Advice** | 增强的具体逻辑 | `@Before` 标记的方法 |
| **切面 Aspect** | 切点 + 通知的组合 | `@Aspect` 标注的类 |
| **目标对象 Target** | 被增强的原始对象 | `DeptServiceImpl` |

记忆方式：**切点负责"选哪些方法"，通知负责"干什么"，切面把两者绑在一起。**

## 4) AOP 的原理：动态代理

### 核心理解

```
原始类：DeptServiceImpl
         └─ findAll()

代理类（替身）：
         └─ findAll() {
                通知逻辑         ← AOP 加的
                super.findAll()  ← 原方法
                通知逻辑
            }
```

**容器里放的是代理对象，Controller 注入的也是代理**，所以调用时会自动走增强逻辑。

### 三个容易误解的点

**1) 代理对象是启动时创建、长期复用的**

不是每次调用现场生成。JVM 的类一旦加载就无法单独卸载，所以代理类活到应用关闭。

"动态"指的是**运行时生成**（相对于手写静态代理），不是"每次重新生成"。

**2) 两种实现方式**

| 方式 | 条件 | 原理 |
|---|---|---|
| **JDK 动态代理** | 目标类**有接口** | 生成实现同接口的类 |
| **CGLIB** | 目标类**没有接口** | 生成**继承**目标类的子类，重写方法 |

Spring Boot 默认：有接口用 JDK，没接口用 CGLIB。`DeptServiceImpl` 实现了接口 → JDK 代理。

**3) 为什么同类自调用不生效**

```java
this.saveInner(emp);      // this 是原始对象，不是代理
```

`this` 指向真实对象，从这里进去绕过了代理，自然没有增强逻辑。**这和上周 `@Transactional` 自调用失效是同一个原因。**

## 5) 今天的实测（登录校验确实生效）

| 场景 | 结果 |
|---|---|
| 不带 token 访问 `/emps` | **401** |
| `POST /login`（正确账号密码） | `code:1` + 返回 token |
| 带正确 token 访问 `/emps` | **200** |
| 带伪造 token（`abc.def.ghi`） | **401** |
| 密码错误登录 | `code:0, 登录失败` |

**完整链路**：

```
登录 → 校验密码 → 生成 JWT → 返回前端
        ↓
前端每次请求带 token（请求头）
        ↓
Filter/Interceptor 拦截 → 解析 JWT → 有效放行 / 无效 401
```

## 今天的坑

### 1) AOP 入门工程的数据库密码写错

`application.yml` 里写的是 `1234`，实际是 `123456`，启动会报 `Access denied`。

**这个工程是课程单独给的示例**，Spring Boot 3.2.8 / Java 17，和 tlias 主项目（4.0.10 / 21）版本不同，**配置不要互相复制**。

### 2) AOP 工程的多余依赖

它有 `mybatis-spring-boot-starter` + `mysql-connector-j`，AOP 入门其实用不到——但课程里 Service 要查库，所以留着。**启动失败时先怀疑数据库密码，不要怀疑 AOP 配置。**

### 3) `response.setStatus(401)` 后面漏 `return`

漏了就继续往下执行 `chain.doFilter()`，等于放行了未登录的请求——**校验形同虚设**。

## 力扣

**202. 快乐数** ✅ 快慢指针

```java
public boolean isHappy(int n) {
    int slow = n;
    int fast = getNext(n);        // 快指针先走一步，否则循环不执行

    while (slow != fast) {
        slow = getNext(slow);
        fast = getNext(getNext(fast));
    }
    return slow == 1;             // 相遇点在 1 → 快乐数
}

private int getNext(int n) {
    int sum = 0;
    while (n > 0) {
        int d = n % 10;
        sum += d * d;
        n /= 10;
    }
    return sum;
}
```

**理解上的两个坎**：

1) **为什么最后一行能判断**——相遇点一定落在环里。快乐数的环只有 `{1}`，相遇点必然是 1；不快乐的环是一串其他数字，相遇点不会是 1
2) **`return slow == 1;` 和 if/else 等价**——`==` 的结果本身就是 `boolean`，不需要 if 再"翻译"一遍。只有当返回值和条件表达式不一样时（比如返回字符串），才必须写 if/else

**这题的价值**：把一个"无限循环"的问题，转成"找环"问题。**快慢指针不只用于链表，任何确定性迭代都可以。**

week14 配额 **1/5**。

## 明天计划（12.23 周三 · week14 Day03）

- [ ] **P135** AOP-进阶-通知类型（22:04）
- [ ] **P136** AOP-进阶-通知顺序（09:03）
- [ ] **P137** AOP-进阶-切入点表达式（28:31）
- [ ] 跟敲：五种通知类型各写一遍
- [ ] 力扣 1 题（week14 配额 2/5）
- [ ] 当天 commit：第14周Day03笔记

> AOP 的核心概念（P134）是最容易晕的一集，明天 P135–P137 会反复用到这五个名词。今天先把"切点选方法、通知干活、切面绑定"这条主线记住。
