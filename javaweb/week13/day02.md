# 第 13 周 Day 02 - 2026.12.15

> 今天推进 P99–P103（新增员工 + 事务管理），约 2h17m
> 力扣没做，挪到明天补

## 今天学了

| 集 | 时长 | 内容 |
|---|---|---|
| P99 | 30:16 | 员工管理-新增员工-保存员工基本信息 |
| P100 | 32:25 | 员工管理-新增员工-批量保存员工工作经历 |
| P101 | 19:36 | 事务管理-介绍与操作 |
| P102 | 15:52 | 事务管理-Spring 事务管理-介绍 |
| P103 | 38:56 | 事务管理-Spring 事务管理-进阶 & 事务四大特性 |

## 1) 新增员工：一次请求写两张表（P99–P100）

新增一个员工，数据要落到两个地方：

| 表 | 存什么 | 关系 |
|---|---|---|
| `emp` | 员工基本信息（用户名、姓名、性别、手机、部门、薪资……） | 一条 |
| `emp_expr` | 工作经历（公司、职位、起止时间） | 一个员工对应多条 |

所以流程是两步，**而且第二步依赖第一步的结果**：

```java
@Transactional
public void save(Emp emp) {
    // 1. 保存基本信息
    emp.setCreateTime(LocalDateTime.now());
    emp.setUpdateTime(LocalDateTime.now());
    empMapper.insert(emp);          // 插入后 emp.getId() 才有值

    // 2. 保存工作经历
    List<EmpExpr> exprList = emp.getExprList();
    if (!CollectionUtils.isEmpty(exprList)) {
        for (EmpExpr expr : exprList) {
            expr.setEmpId(emp.getId());   // 用回填的主键做外键
        }
        empExprMapper.insertBatch(exprList);
    }
}
```

### 关键点 1：主键回填

`emp` 表主键是 `auto_increment`，插入前 `emp.getId()` 是 `null`，插入后要能拿到数据库生成的值：

```java
@Options(useGeneratedKeys = true, keyProperty = "id")
@Insert("insert into emp(...) values (...)")
void insert(Emp emp);
```

- `useGeneratedKeys = true`：告诉 MyBatis 要把数据库生成的键取回来
- `keyProperty = "id"`：取回来之后塞到参数对象的 `id` 属性上

不加这两个，`emp.getId()` 永远是 `null`，工作经历的 `emp_id` 就全是 null——**两张表关联不上，但不会报错**，这种 bug 最难查。

### 关键点 2：批量插入用 `<foreach>`

一条 SQL 插入多条记录，比循环调 Mapper 快得多：

```xml
<insert id="insertBatch">
    insert into emp_expr(emp_id,begin,end,company,job) values
    <foreach collection="exprList" item="expr" separator=",">
        (#{expr.empId},#{expr.begin},#{expr.end},#{expr.company},#{expr.job})
    </foreach>
</insert>
```

实际生成：

```sql
insert into emp_expr(emp_id,begin,end,company,job) values (?,?,?,?,?) , (?,?,?,?,?)
```

`<foreach>` 五个属性各管什么：

| 属性 | 作用 |
|---|---|
| `collection` | 要遍历的集合，写**参数对象的属性名**（这里是 `exprList`） |
| `item` | 每次循环的变量名，下面用 `#{expr.xxx}` 取属性 |
| `separator` | 每段之间拼什么（这里拼接一个逗号） |
| `open` / `close` | 整段外面包什么（这里不需要，SQL 里已经手写括号） |
| `index` | 遍历 List 时是下标，遍历 Map 时是 key（这里用不上） |

**注意：`values` 要自己写。** `<foreach>` 只负责生成 `(...) , (...)` 这一段，不会帮你补 `values`。

### 关键点 3：`collection` 的名字来自哪里

```java
void insertBatch(@Param("exprList") List<EmpExpr> exprList);
```

单个 `List` 参数如果不加 `@Param`，MyBatis 给它的名字是 `collection` 或 `list`，XML 里写 `exprList` 会报：

```
Parameter 'exprList' not found. Available parameters are [collection, list]
```

加上 `@Param("exprList")` 之后，名字才和 XML 对上。

## 今天踩的坑：新增员工一路报 500

一共四个，都是一修就好、但不修就一直 500 的类型：

| 问题 | 现象 | 修法 |
|---|---|---|
| Controller 缺 `@RequestBody` | emp 全部字段为 null，报 `Column 'username' cannot be null` | `add(@RequestBody Emp emp)` |
| XML 列名和表对不上 | `company_name` / `position` / `start_date` 表里根本没有 | 改成 `emp_id, begin, end, company, job` |
| XML 缺 `values` | SQL 变成 `insert into emp_expr(...) (?,?,?,?,?)` | 列名后面补 `values` |
| `collection="exprList"` 没有 `@Param` | `Parameter 'exprList' not found` | Mapper 方法上加 `@Param("exprList")` |

**排查方法**：看控制台里 `### SQL:` 那一行，MyBatis 会把最终拼出来的 SQL 原样打出来，缺什么一目了然。比如缺 `values` 那次：

```sql
insert into emp_expr(emp_id,begin,end,company,job)   (?,?,?,?,?) , (?,?,?,?,?)
                                                  ↑ 问题就在这
```

## 2) 事务管理（P101–P103）

### 为什么需要

`save()` 里有两次 insert。如果第一次成功、第二次失败，数据库里就留下一条**没有工作经历的员工**——脏数据。而且这种数据不报错、不崩溃，只是"看起来少了点什么"。

事务要保证：**这两次 insert 要么都成功，要么都失败**。

### 手动事务（P101，了解即可）

```java
try {
    // 开启事务：关闭自动提交
    conn.setAutoCommit(false);
    ...业务操作...
    conn.commit();          // 全部成功才提交
} catch (Exception e) {
    conn.rollback();        // 任何一步失败就回滚
}
```

问题很明显：**业务代码里到处是事务控制的样板代码**，和真正的业务逻辑混在一起。

### Spring 声明式事务（P102）——现在用的这个

一个注解搞定：

```java
@Transactional
public void save(Emp emp) { ... }
```

底层是 AOP：Spring 给 `save()` 生成代理对象，在方法执行前后自动 `setAutoCommit(false)` → `commit` / `rollback`。

**生效的三个前提**（缺一个注解就白写）：

1. 类被 Spring 管理（`@Service`）——代理对象才存在
2. 方法是 **public** 的——代理拦不到 private 方法
3. **同一个类里自调用不生效**——`this.save()` 走的是原始对象，不是代理

### 事务四大特性 ACID（P103）

| 特性 | 一句话 |
|---|---|
| **原子性 Atomicity** | 一组操作要么全做，要么全不做 |
| **一致性 Consistency** | 事务前后数据满足业务约束（如转账前后总额不变） |
| **隔离性 Isolation** | 并发事务之间互不干扰 |
| **持久性 Durability** | 提交后数据永久保存，断电也不丢 |

### 两个进阶点（P103）

**1) `rollbackFor`：默认只回滚运行时异常**

`@Transactional` 默认只对 `RuntimeException` 和 `Error` 回滚。**受检异常（`Exception` 的子类但非运行时）默认不回滚**，需要显式声明：

```java
@Transactional(rollbackFor = Exception.class)   // 所有异常都回滚
```

**2) 事务传播行为：一个事务方法调用另一个事务方法时怎么办**

| 传播行为 | 含义 |
|---|---|
| `REQUIRED`（默认） | 有事务就加入，没有就新建 |
| `REQUIRES_NEW` | **挂起外层事务，自己开一个全新的独立事务** |

## 3) 操作日志：为什么必须用 REQUIRES_NEW

`save()` 里用 `try...finally` 记录操作日志：

```java
try {
    empMapper.insert(emp);
    empExprMapper.insertBatch(exprList);
} finally {
    EmpLog empLog = new EmpLog(null, LocalDateTime.now(), "新增员工:" + emp);
    empLogService.insertLog(empLog);
}
```

日志服务：

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void insertLog(EmpLog empLog) {
    empLogMapper.insert(empLog);
}
```

**如果用默认的 `REQUIRED`，日志会和业务在同一个事务里**——业务回滚时，日志跟着一起回滚，"失败了记一笔"就永远记不上。`REQUIRES_NEW` 让它独立成一个事务，主事务回滚不影响它。

### 实测验证

我故意让第二步 `emp_expr` 插入失败（company 传 60 个字符，超过 varchar(50)）：

| 检查项 | 结果 |
|---|---|
| `emp` 表是否残留该员工 | **0 条** → 第一步的 insert 被回滚了 ✅ |
| `emp_log` 是否有记录 | **有**，且记录里 `Emp(id=55, ...)` → 主键已生成、日志独立提交 ✅ |

日志里还能看到 `Emp(id=null, ...)` 的记录——那是第一次 insert 就失败的情况，主键没生成，但日志照样写进去了。说明 **`REQUIRES_NEW` 不受主事务死活影响**。

## 4) 另一个 500：唯一约束冲突

测试时用同一个手机号提交两次，返回裸的 500。控制台实际报的是：

```
Duplicate entry '12345678910' for key 'emp.phone'
```

`emp.username` 和 `emp.phone` 都是 **UNIQUE 约束**，重复必然被拒。

**为什么前端看到的是空白 500**：项目里还没有全局异常处理器（P115 才讲），数据库异常直接冒到最外层，Spring 只能返回一个没有任何信息的 500。

## 今天的问题

**`info` 字段可能超长**：

日志存的是整个 `Emp` 的 `toString()`，包含完整工作经历列表。`emp_log.info` 是 `varchar(2000)`，经历多几条就可能溢出——而这段代码在 `finally` 里，**日志插入失败会把原本成功的请求也拖成失败**。后面要么只记关键字段（username / name / 操作类型），要么加大字段长度。

## 力扣

今日未做（week13 配额 0/5），明天补。

## 欠账

| 项 | 内容 |
|---|---|
| 力扣 | week13 已过 2 天，0 题（明天至少 2 题） |
| week10 遗留 6 项 SQL 假会 | 未复测 |
| P104–P109 | 文件上传（本地存储 + 阿里云 OSS），未看 |

## 明天计划（12.16 周三 · week13 Day03）

- [ ] **P104** 文件上传-介绍（26:05）
- [ ] **P105** 文件上传-本地存储（19:48）
- [ ] 力扣 **2 题**（补昨天的 1 题 + 今天的 1 题）
- [ ] 当天 commit：第13周Day03笔记
