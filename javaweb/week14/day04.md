# 第 14 周 Day 04 - 2026.12.24

> 今天推进 P137（后半）–P142（AOP 收尾 + 原理篇前两集），共约 2h25m
> 另完成 P139 的拓展作业：AOP 操作日志 + 日志列表查询

## 今天学了

| 集 | 时长 | 状态 |
|---|---|---|
| P137 | 28:31 | AOP-进阶-切入点表达式（昨天看了前半，今天收尾）✅ |
| P138 | 10:57 | AOP-进阶-连接点 JoinPoint ✅ |
| P139 | 27:47 | AOP-案例-记录操作日志 ✅ |
| P140 | 31:02 | AOP-案例-获取当前登录员工 ✅ |
| P141 | 22:13 | 原理篇-SpringBoot 配置优先级 ✅ |
| P142 | 39:32 | 原理篇-Bean 管理 ✅ |
| P143 | 04:02 | 原理篇-起步依赖原理 ⏳ **明天看** |

**进度：JavaWeb 142 / 200 集**

## 1) 配置优先级（P141）

### 多种配置方式可以共存

| 方式 | 说明 |
|---|---|
| `application.properties` | 最常用，键值对 |
| `application.yml` / `.yaml` | 层级结构，可读性好 |
| 命令行参数 | `java -jar app.jar --server.port=8081` |
| 环境变量 | 系统环境变量 |
| 外部配置文件 | 与 jar 同目录的 `application.yml` |

### 优先级（高 → 低）

```
命令行参数 > 环境变量 > jar 包外部 application.yml > jar 包内部 application.yml
```

**记忆方式**：越"外部"的优先级越高——因为外部配置是部署时才确定的，不该被代码里写死的值覆盖。

**同目录下 properties 和 yml 同时存在**：`properties` 优先级更高。

### 实用场景

```yaml
# 开发环境用 8080，测试/生产用命令行覆盖
java -jar tlias.jar --server.port=9090
```

**不用改代码、不用重新打包**就能换端口，这是外置配置的意义。

## 2) Bean 管理（P142）

### 获取 Bean 的三种方式（了解）

1) `@Autowired` 注入（最常用）
2) 注入 `ApplicationContext`，再 `getBean(Class)` 手动取
3) 注入 `BeanFactory`（底层接口，一般不直接用）

### Bean 作用域

| 作用域 | 含义 |
|---|---|
| **singleton**（默认） | 整个容器只有一个实例 |
| **prototype** | 每次获取都创建新实例 |
| request / session | Web 环境下按请求/会话 |

```java
@Scope("prototype")
@Component
public class MyBean { }
```

**默认单例意味着**：Bean 里的成员变量是**共享的**，不要在里面存"每个请求不同的数据"——这是线程安全问题。

> 这也解释了为什么 `ThreadLocal` 要在请求结束时清理，否则单例 Bean 复用时会把上一个请求的数据带给下一个。

### 第三方 Bean 的注册

第三方库的类**加不了 `@Component`**（不在你的源码里），要用 `@Bean` 方法手动创建：

```java
@Configuration
public class OSSConfig {

    @Bean
    public AliyunOSSOperator aliyunOSSOperator(AliyunOSSProperties properties) {
        return new AliyunOSSOperator(properties.getEndpoint(), ...);
    }
}
```

**区别**：

| 方式 | 适用 |
|---|---|
| `@Component` / `@Service` | **自己写的类** |
| `@Bean` | **第三方类**，或需要自定义创建过程 |

`@Bean` 方法名就是默认的 Bean 名称，参数会自动从容器里注入。

## 3) 今天完成的代码（P139 拓展作业）

### 需求

用 AOP 记录系统所有**增、删、改**接口的操作日志，写入 `operate_log` 表：

```
操作人、操作时间、目标类全类名、方法名、方法参数、返回值、执行耗时
```

### 切入点：按注解匹配，不逐个加

```java
@Around("execution(* com.itheima.controller.*.*(..)) " +
        "&& (@annotation(PostMapping) || @annotation(PutMapping) || @annotation(DeleteMapping)) " +
        "&& !execution(* com.itheima.controller.LoginController.*(..)) " +
        "&& !execution(* com.itheima.controller.UploadController.*(..))")
```

**为什么这么写**：

| 需求 | 做法 |
|---|---|
| 只要增删改 | 匹配 Post/Put/Delete，`@GetMapping` 天然被排除 |
| 不记登录 | 排除 `LoginController`——参数里有**明文密码**，记进库是安全事故 |
| 不记上传 | 排除 `UploadController`——参数是二进制流，会打出乱码 |

**好处：新增接口自动被记录**，不用维护一长串 `@Log` 注解。

### 操作人从 token 解析

```java
ServletRequestAttributes attributes =
        (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();
HttpServletRequest request = attributes.getRequest();
String token = request.getHeader("token");
Claims claims = JwtUtils.parseToken(token);
Integer empId = ((Number) claims.get("id")).intValue();
```

**AOP 方法里没有 `HttpServletRequest` 参数**，只能通过 `RequestContextHolder` 拿当前请求。

### 日志失败不能影响业务

```java
finally {
    try {
        saveLog(pjp, result, costTime);
    } catch (Exception e) {
        log.error("保存操作日志失败", e);   // 只记错误，不抛出
    }
}
```

### 实测结果

| id | 操作人 | 方法 | 耗时 |
|---|---|---|---|
| 1 | 1 | add | 12ms |
| 2 | 1 | update | 24ms |
| 8 | 10 | update | 17ms |

七个字段全部正确：操作人从 token 解析、时间、类名、方法名、参数、返回值、耗时。

## 4) 日志列表查询（接口文档 5.5）

### 关键：这题不需要动态 SQL

| 接口 | 可选条件 | 需要 `<where>` 吗 |
|---|---|---|
| 员工列表 | 姓名/性别/时间 | ✅ |
| 班级列表 | 名称/结课时间 | ✅ |
| **日志列表** | **无，只有分页** | ❌ |

**判断方法**：看文档「请求参数」表，除了 `page`/`pageSize` 还有没有别的条件。没有 → 一条固定 SQL + PageHelper。

### 唯一要处理的是「操作人姓名」

```xml
<select id="list" resultType="com.itheima.pojo.OperateLog">
    select ol.*,
           e.name as operate_emp_name
    from operate_log ol left join emp e on ol.operate_emp_id = e.id
    order by ol.id desc
</select>
```

**为什么 `left join`**：`operate_emp_id` 可能为 null（未登录场景），或该员工已被删除。`inner join` 会让这些日志**直接消失**。

返回结果验证：`operateEmpName` 有值（如"林冲"），说明 join 生效。

## 5) AOP 收尾（P137 后半–P140）

### P137 后半：切入点表达式的其余写法

除了 `execution(...)`，常用的是**按注解匹配**：

```java
@annotation(com.itheima.anno.Log)
```

**只作用于标了 `@Log` 的方法**——比写包名精确得多，改代码时不用同步改表达式。

切点表达式还可以用 `@Pointcut` 抽出来复用：

```java
@Pointcut("execution(* com.itheima.service.*.*(..))")
public void pt() {}

@Before("pt()")
```

`pt()` 是空方法，只作为"锚点"。

### P138：连接点 JoinPoint

五种通知都能用 `JoinPoint` 拿上下文：

| 方法 | 拿到什么 |
|---|---|
| `jp.getSignature().getName()` | 目标方法名 |
| `jp.getArgs()` | 参数数组 |
| `jp.getTarget().getClass().getName()` | 目标类全限定名 |

**`@Around` 里用的是 `ProceedingJoinPoint`**——它继承 `JoinPoint`，多了 `proceed()`（能调用目标方法）。

**这也是 AOP 比 Filter 强的地方**：Filter 只知道"有个请求进来"，AOP 知道"要执行哪个类的哪个方法、参数是什么"。

### P139–P140：两个案例

| 集 | 案例 | 关键点 |
|---|---|---|
| P139 | 记录操作日志 | `@Around` 里执行目标方法 → 收集信息 → 写库 |
| P140 | 获取当前登录员工 | 登录信息要能"跨层"拿到——Controller/Service/AOP 都要用 |

**P140 解决的是"怎么在任意位置拿到当前登录人"**：课程用 `ThreadLocal` 存登录 id（Filter/Interceptor 里解析 token 后放进去，请求结束再清掉），这样 Service、AOP 都能直接读，不用一路传参。

> 本项目实现时用了另一种等价做法：AOP 里通过 `RequestContextHolder` 拿当前请求，从请求头 token 解析 id（见下面第 3 节）。**效果一样，都是"不靠参数传递拿到登录人"。**
>
> `ThreadLocal` 用单例 Bean 时要注意**请求结束必须 `remove()`**，否则线程复用会把上一个请求的用户带给下一个。

## 今天踩的坑

### 1) Spring Boot 4 把 AOP starter 改名了

```
Boot 3.x：spring-boot-starter-aop
Boot 4.x：spring-boot-starter-aspectj    ← 现在用的
```

**现象**：pom 里写 `spring-boot-starter-aop` 不写版本号 → 报

```
'dependencies.dependency.version' for spring-boot-starter-aop:jar is missing
```

原因：Boot 4 的 BOM 里没有这个 artifact，Maven 认为你没写版本。

**连锁反应**：pom 解析失败 → IDEA 建不出完整模块模型 → **所有 Java 文件提示"在源码根之外，不会被编译"，Spring import 全红**。

**教训**：

> **IDEA 报"模块/编译/依赖"类错误，先去命令行跑 `mvn validate`。**
> Maven 自己都读不了 pom，在 IDEA 里点"Mark as Sources Root"都是治标——pom 才是唯一真相。

### 2) `DemoInterceptor` 返回 false，拦掉所有请求

```java
public boolean preHandle(...) {
    log.info("preHandle");
    return false;      // ← 拦截一切
}
```

它注册在 `WebConfig` 里，导致**所有接口都不通**（日志里 `preHandle` 之后直接 `Completed 200 OK`，Controller 根本没执行）。已把注册注释掉，令牌校验仍由 `TokenFilter` 负责。

**演示类学完要摘掉，否则会一直悄悄拦截。**

### 3) 自定义注解的 `@Retention` 必须是 `RUNTIME`

```java
@Retention(RetentionPolicy.RUNTIME)   // 写成 CLASS（默认）或 SOURCE，AOP 读不到
@Target(ElementType.METHOD)
public @interface Log { }
```

## 力扣

### 70. 爬楼梯 ✅

```java
public int climbStairs(int n) {
    if (n == 1) return 1;
    if (n == 2) return 2;
    int prev2 = 1, prev1 = 2, cur = 0;
    for (int i = 3; i <= n; i++) {
        cur = prev1 + prev2;
        prev2 = prev1;
        prev1 = cur;
    }
    return cur;
}
```

**踩的两个错**：

1) `for (int i = 3 : n)` —— 增强 for 语法只能遍历集合，普通 for 要写三段
2) `prev1++ ; prev2++` —— 这是"自增 1"，不是"滚动"。正确是**赋值搬运**：

```
cur = prev1 + prev2;   // 1. 算新值
prev2 = prev1;         // 2. 旧的往前挪
prev1 = cur;           // 3. 新的成为"前一个"
```

顺序不能反，先写 `prev1 = cur` 会把 `prev2` 需要的旧值覆盖掉。

### 118. 杨辉三角 ✅

```java
public List<List<Integer>> generate(int numRows) {
    List<List<Integer>> res = new ArrayList<>();
    for (int i = 0; i < numRows; i++) {
        List<Integer> row = new ArrayList<>();
        row.add(1);
        if (i > 0) {
            List<Integer> prev = res.get(i - 1);
            for (int j = 1; j < i; j++) {
                row.add(prev.get(j - 1) + prev.get(j));
            }
            row.add(1);
        }
        res.add(row);
    }
    return res;
}
```

**这题的训练点是二维集合的 API，不是算法**：

| 操作 | 写法 |
|---|---|
| 取上一行 | `res.get(i - 1)` |
| 取上一行的元素 | `prev.get(j)` |
| 关键下标 | `j` 从 1 到 `i-1`（首位已加、末位留给最后） |

`prev.get(j-1) + prev.get(j)` 就是"左上 + 右上"。

week14 配额 **3/5**。

## 明天计划（12.25 周五 · week14 Day05）

- [ ] **P143** 起步依赖原理（04:02）
- [ ] **P144** 自动配置-两种方案（34:27）
- [ ] **P145** 自动配置-源码跟踪（22:30）
- [ ] **P146** 自动配置-源码跟踪(@Conditional)（18:07）
- [ ] 力扣 1 题（week14 配额 4/5）
- [ ] 当天 commit：第14周Day05笔记

> P144–P146 是面试最爱问的部分，共 1h15m，**建议精力最好时看**。看完必须能回答：`@SpringBootApplication` 是哪三个注解组合、自动配置类从哪个文件读、`@ConditionalOnClass` 和 `@ConditionalOnMissingBean` 各解决什么问题。
