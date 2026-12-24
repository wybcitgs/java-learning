# 第 14 周 Day 03 - 2026.12.23

> 今天推进 P135–P136 全部 + P137 前半（AOP 通知类型、通知顺序、切入点表达式），共约 1h10m
> P137 剩余部分顺延到明天

## 今天学了

| 集 | 时长 | 状态 |
|---|---|---|
| P135 | 22:04 | AOP-进阶-通知类型 ✅ |
| P136 | 09:03 | AOP-进阶-通知顺序 ✅ |
| P137 | 28:31 | AOP-进阶-切入点表达式 ⏳ **只看了一半** |

**进度：JavaWeb 136 / 200 集**（P135、P136 已完成，P137 未完成）

## 1) 五种通知类型（P135）

| 通知 | 注解 | 执行时机 |
|---|---|---|
| 前置 | `@Before` | 目标方法**执行前** |
| 环绕 | `@Around` | **包裹**整个方法（最强大） |
| 后置 | `@After` | 目标方法**执行后**，无论是否异常 |
| 返回后 | `@AfterReturning` | 目标方法**正常返回后** |
| 异常后 | `@AfterThrowing` | 目标方法**抛异常后** |

### 执行顺序（正常情况）

```
@Before
  @Around 前
    目标方法
  @Around 后
@AfterReturning（有返回值时）
@After
```

**记忆方式**：

| 注解 | 等价于 |
|---|---|
| `@After` | **`finally`**，一定执行 |
| `@AfterReturning` | "成功才执行" |
| `@AfterThrowing` | "失败才执行" |

### 代码示例

```java
@Slf4j
@Component
@Aspect
public class MyAspect1 {

    // 切点：所有 service 包下的方法
    @Pointcut("execution(* com.itheima.service.*.*(..))")
    public void pt() {}

    @Before("pt()")
    public void before() { log.info("before"); }

    @Around("pt()")
    public Object around(ProceedingJoinPoint pjp) throws Throwable {
        log.info("around before");
        Object result = pjp.proceed();   // ← 执行原始方法，不调用就不执行
        log.info("around after");
        return result;
    }

    @After("pt()")
    public void after() { log.info("after"); }

    @AfterReturning("pt()")
    public void afterReturning() { log.info("afterReturning"); }

    @AfterThrowing("pt()")
    public void afterThrowing() { log.info("afterThrowing"); }
}
```

### `@Around` 为什么最强大

只有它能做三件别处做不到的事：

1) **修改返回值**：`Object result = pjp.proceed(); return 改过的;`
2) **决定是否执行目标方法**：不调用 `proceed()` 就直接返回，目标方法根本不跑
3) **改变异常**：`proceed()` 外面套 try-catch，可以吞掉或换掉异常

**代价**：必须手动 `return pjp.proceed()`，忘了返回值，Controller 拿到的就是 null。

### `@Pointcut` 的作用

避免在每个注解里重复写一长串切点表达式：

```java
@Pointcut("execution(* com.itheima.service.*.*(..))")
public void pt() {}

@Before("pt()")     // 引用上面的方法名
```

`pt()` 方法本身是空的，它只是个"锚点"。

## 2) 通知顺序（P136）

**默认规则：按切面类名首字母排序。**

```
MyAspect2 → MyAspect3 → MyAspect4
```

想自己控制，用 `@Order(数字)`：

```java
@Aspect
@Component
@Order(1)      // 数字越小，优先级越高（越外层）
public class MyAspect2 { ... }
```

执行顺序是**洋葱模型**：

```
@Before：外层先进      →  1 → 2 → 3 → 目标方法
@After ：外层后出      →  3 → 2 → 1 → 结束
```

**这和 Filter 链、`try-finally` 嵌套是同一个结构**：先进的后出。

## 3) 切入点表达式（P137 前半）

### execution 的五段结构

```
execution(修饰符? 返回值 包名.类名.方法名(参数) throws?)
```

实际写的时候修饰符和 throws 一般省略：

```java
execution(* com.itheima.service.*.*(..))
//        ↑ 任意返回值  ↑包  ↑类  ↑方法 ↑任意参数
```

### 通配符

| 符号 | 含义 | 例子 |
|---|---|---|
| `*` | 任意**一个** | `com.itheima.*.DeptService` |
| `..` | 任意**多个**（包层级 / 参数） | `com.itheima..*`、`(..)` |

几个常见写法：

```java
// service 包下所有类的所有方法
execution(* com.itheima.service.*.*(..))

// service 及其子包下所有方法
execution(* com.itheima.service..*.*(..))

// 所有以 find 开头的方法
execution(* com.itheima.service.*.find*(..))

// 指定参数：一个 String 参数
execution(* com.itheima.service.*.*(String))
```

### 另一种匹配方式：按注解

```java
@annotation(com.itheima.anno.Log)
```

**只作用于标了 `@Log` 的方法**——这比写包名精确得多，后面的操作日志案例（P139）就是用这种方式。

## 4) 一个实用案例：记录方法耗时

```java
@Around("execution(* com.itheima.service.*.*(..))")
public Object recordTime(ProceedingJoinPoint pjp) throws Throwable {
    long begin = System.currentTimeMillis();

    Object result = pjp.proceed();          // 执行目标方法

    long end = System.currentTimeMillis();
    log.info("方法{}耗时:{}ms", pjp.getSignature().getName(), end - begin);
    return result;
}
```

**`pjp.getSignature().getName()`** 能拿到方法名——这是 `JoinPoint` 提供的上下文信息，也是 AOP 比 Filter 强的地方（Filter 拿不到"要执行哪个方法"）。

## 今天发现的问题

### 代码注释写错了

`MyAspect1` 里：

```java
//返回后通知,在方法执行后执行 ,只有出现异常时才执行   ← 错
@AfterReturning("pt()")
```

**`@AfterReturning` 是"方法正常返回才执行"，抛异常时不执行。** 真正"异常才执行"的是 `@AfterThrowing`。

这个和 `@After`（一定执行）三者要分清：

| 注解 | 正常返回 | 抛异常 |
|---|---|---|
| `@After` | ✅ 执行 | ✅ 执行 |
| `@AfterReturning` | ✅ 执行 | ❌ 不执行 |
| `@AfterThrowing` | ❌ 不执行 | ✅ 执行 |

### `@Aspect` 被注释掉

`MyAspect1`、`RecordTimeAspect` 的 `@Aspect` 都是注释状态，`MyAspect2/3/4` 才是开启的。

**原因**：测试多个切面时为了避免所有通知一起打印，逐个启用。**测完记得恢复，否则以为自己写了却没生效。**

## 力扣

今日未做（week14 配额 1/5）。

## 明天计划（12.24 周四 · week14 Day04）

- [ ] **P137** 切入点表达式（后半，约 15m）
- [ ] **P138** AOP-进阶-连接点 JoinPoint（10:57）
- [ ] **P139** AOP-案例-记录操作日志（27:47）
- [ ] 跟敲：用 `@annotation` 方式做一次操作日志
- [ ] 力扣 1 题（week14 配额 2/5）
- [ ] 当天 commit：第14周Day04笔记

> P139 是 AOP 的落地案例——把「谁在什么时间做了什么操作」记进数据库，正好能用上上周建的 `emp_log` 表和自定义异常。做完 AOP 这一章就完整了。
