# 第 10 周 Day 03 - 2026.11.25

> 今天推进 P84–85 日志技术，并把项目里的 `System.out.println` 全部换成了日志

## 今天学了（P84–85 日志技术）

### 1) 五个日志级别

```
TRACE  <  DEBUG  <  INFO  <  WARN  <  ERROR
```

**只输出 ≥ 当前级别的日志。** Spring Boot 默认级别是 **INFO**，所以 `log.debug()` 默认看不到。

测试环境想看详细日志 → 调到 `debug`；生产环境 → 调到 `info` 或 `warn`，避免日志刷爆磁盘。

### 2) 六个方法

```java
log.trace("...");   log.debug("...");   log.info("...");
log.warn("...");    log.error("...");
```

和级别一一对应，方法名就是级别名。

### 3) 两种拿 Logger 的方式

**方式一：手写（传统）**

```java
private static final Logger log = LoggerFactory.getLogger(DeptController.class);
```

**方式二：Lombok（现在项目用的这个）**

```java
@Slf4j                       // 自动生成上面那行
@RestController
public class DeptController {
    public Result list() {
        log.info("查询全部部门信息");
    }
}
```

**`static final` 两层含义**：
- `static`：每个类一份，不随对象重复创建
- `final`：不可变，防止被误改

### 4) 占位符写法（重点）

```java
// ❌ 字符串拼接：不管级别够不够，字符串都会先拼出来
log.info("插入新部门：" + dept);

// ✅ 占位符：级别不够时不会做字符串拼接
log.info("插入新部门：{}", dept);

// 多个参数
log.info("删除部门id：{}，操作人：{}", id, username);
```

**一个 `{}` 对应一个参数，按顺序填充。** 这题里 `dept` 会自动调用 `toString()`。

### 5) 配置文件 `logback.xml`

```xml
<configuration>
    <!-- 控制台输出 -->
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{50}-%msg%n</pattern>
        </encoder>
    </appender>

    <!-- 文件输出 + 滚动策略 -->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <FileNamePattern>D:/tlias-%d{yyyy-MM-dd}-%i.log</FileNamePattern>
            <MaxHistory>30</MaxHistory>
            <maxFileSize>10MB</maxFileSize>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{50}-%msg%n</pattern>
        </encoder>
    </appender>

    <!-- 根级别 + 挂载 appender -->
    <root level="debug">
        <appender-ref ref="STDOUT" />
        <appender-ref ref="FILE" />
    </root>
</configuration>
```

### 6) 格式化的三个占位符

| 占位符 | 含义 |
|---|---|
| `%d{yyyy-MM-dd HH:mm:ss.SSS}` | 日期时间（精确到毫秒） |
| `%thread` | 线程名 |
| `%-5level` | 级别，**左对齐占 5 个字符**（`-` 表示左对齐） |
| `%logger{50}` | Logger 名，最长 50 字符 |
| `%msg` / `%n` | 日志内容 / 换行 |

### 7) 滚动策略：按时间 + 按大小

```xml
<rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
    <FileNamePattern>D:/tlias-%d{yyyy-MM-dd}-%i.log</FileNamePattern>
    <MaxHistory>30</MaxHistory>       <!-- 只留最近 30 天 -->
    <maxFileSize>10MB</maxFileSize>   <!-- 单文件超 10MB 就切 -->
</rollingPolicy>
```

- `%d{yyyy-MM-dd}` → **按天切割**
- `%i` → 同一天文件超 10MB 时的**序号**
- `MaxHistory` → 自动删除 30 天前的日志，防止磁盘被占满

### 8) 为什么不直接用 `System.out.println`

| | `System.out` | 日志框架 |
|---|---|---|
| 按级别过滤 | ❌ | ✅ |
| 写文件 | ❌ | ✅ |
| 按天/大小切割 | ❌ | ✅ |
| 自动清理旧日志 | ❌ | ✅ |
| 生产环境关闭 | ❌（改代码） | ✅（改配置） |
| 性能 | 同步阻塞 | 可异步 |

**面试会问「你们项目日志怎么配的」**，答：控制台 + 文件 + 按天滚动（`SizeAndTimeBasedRollingPolicy`）+ 根级别 info，生产环境只保留 30 天。

## 今天写的代码

**`DeptController` 全部换成日志**：

```java
@Slf4j
@RestController
public class DeptController {

    @GetMapping("/depts")
    public Result list() {
        log.info("查询全部部门信息");
        ...
    }

    @DeleteMapping("/depts")
    public Result delete(Integer id) {
        log.info("删除部门id：{}", id);
        ...
    }

    @PostMapping("/depts")
    public Result insert(@RequestBody Dept dept) {
        log.info("插入新部门：{}", dept);
        ...
    }

    @GetMapping("/depts/{id}")
    public Result getInfo(@PathVariable Integer id) {
        log.info("根据id查询部门信息：{}", id);
        ...
    }

    @PutMapping("/depts")
    public Result update(@RequestBody Dept dept) {
        log.info("修改部门信息：{}", dept);
        ...
    }
}
```

五个接口全部用 `log.info("...{}", 参数)` 的占位符写法，没有一处字符串拼接。

## 没完成的

- **P86–92 MySQL 多表关系与查询**（原计划今天推，未开始）
- **力扣 0 题**（week10 配额 2/5，剩 11.26–11.29 四天要清 3 题）

## 计划调整

- 今天只推进 2 集（日志），week10 进度落后
- week10 剩余内容：**P86–92 多表关系与查询 + P101–103 事务**，合计约 2h36m
- 力扣配额吃紧：四天清三题，**明天起每天 1 题**

## 明天计划（11.26 周四 · week10 Day04）

- [ ] **P86–88** MySQL 多表关系（一对多 / 多对多 / 一对一）
- [ ] 力扣 1 题（2/5 → 3/5）
- [ ] 当天 commit：第10周Day04笔记