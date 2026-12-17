# 第 13 周 Day 04 - 2026.12.17

> 今天推进 P110–P118（员工管理收尾 + 全局异常 + 统计报表），约 3h05m
> 力扣 2 题，week13 配额 2/5

## 今天学了

| 集 | 时长 | 内容 |
|---|---|---|
| P110 | 16:50 | 员工管理-删除员工-请求参数接收 |
| P111 | 13:29 | 员工管理-删除员工-逻辑实现 |
| P112 | 31:36 | 员工管理-修改员工-查询回显 |
| P113 | 22:09 | 员工管理-修改员工-修改数据 |
| P114 | 12:40 | 员工管理-修改员工-程序优化（动态更新） |
| P115 | 26:23 | 全局异常处理器 |
| P116 | 18:48 | 员工信息统计-职位统计-分析 |
| P117 | 20:25 | 员工信息统计-职位统计-实现 |
| P118 | 15:40 | 员工信息统计-性别统计 |

## 1) 删除员工（P110–P111）

### 接收批量 ID

```java
@DeleteMapping()
public Result deleteById(@RequestParam List<Integer> ids) {
    log.info("删除员工：{}", ids);
    empService.deleteById(ids);
    return Result.success();
}
```

前端传的是 `ids=1,2,3` 这种逗号分隔的多个值，用 `@RequestParam List<Integer>` 能直接接成集合。

### 两张表都要删

```java
@Transactional(rollbackFor = Exception.class)
public void deleteById(List<Integer> ids) {
    empMapper.deleteByIds(ids);          // 1. 删员工基本信息
    empExprMapper.deleteByEmpIds(ids);   // 2. 删这些员工的工作经历
}
```

**顺序不能反**，而且必须加事务：先删主表再删从表，中途失败会留下孤儿经历数据。

```xml
<delete id="deleteByIds">
    delete from emp where id in
    <foreach collection="ids" item="id" open="(" close=")" separator=",">#{id}</foreach>
</delete>
```

`<foreach>` 的 `open` / `close` 负责包住括号，`separator` 负责加逗号——和批量插入的写法一样，只是这里不需要 `values`。

## 2) 查询回显（P112）

编辑员工时，前端要先把这个员工的完整信息（含工作经历）查出来填进表单。

```java
@GetMapping("/{id}")
public Result getById(@PathVariable Integer id) {
    Emp emp = empService.getInfo(id);
    return Result.success(emp);
}
```

### 一对多怎么查：`left join` + `<collection>`

```xml
<select id="getById" resultMap="empResultMap">
    select
    e.*,
    ee.id ee_id, ee.emp_id ee_empid, ee.begin ee_begin,
    ee.end ee_end, ee.company ee_company, ee.job ee_job
    from emp e left join emp_expr ee on e.id = ee.emp_id
    where e.id = #{id}
</select>
```

```xml
<resultMap id="empResultMap" type="com.itheima.pojo.Emp">
    <id column="id" property="id"/>
    ... <!-- 基本字段 -->
    <collection property="exprList" ofType="com.itheima.pojo.EmpExpr">
        <id column="ee_id" property="id"/>
        <result column="ee_empid" property="empId"/>
        <result column="ee_begin" property="begin"/>
        ...
    </collection>
</resultMap>
```

**三个关键点**：

| 要点 | 为什么 |
|---|---|
| **所有字段起别名加前缀**（`ee_id`、`ee_begin`） | `emp` 和 `emp_expr` 都有 `id`、`job`，不起别名会互相覆盖 |
| **`left join` 而不是 `inner join`** | 没有工作经历的员工也要能查出来，此时 `exprList` 是空列表 |
| **`<collection>` 把多行聚合成 List** | 一条员工记录 join 出 3 行，MyBatis 按 `<id column="id">` 合并成 1 个对象 + 3 条经历 |

## 3) 修改员工（P113）

```java
@PutMapping
public Result update(@RequestBody Emp emp) { ... }
```

```java
@Transactional(rollbackFor = Exception.class)
public void update(Emp emp) {
    emp.setUpdateTime(LocalDateTime.now());
    empMapper.updateById(emp);                                    // 1. 改基本信息
    empExprMapper.deleteByEmpIds(Arrays.asList(emp.getId()));     // 2. 删全部经历
    List<EmpExpr> exprList = emp.getExprList();
    if (!CollectionUtils.isEmpty(exprList)) {                     // 3. 重插新经历
        for (EmpExpr expr : exprList) {
            expr.setEmpId(emp.getId());
        }
        empExprMapper.insertBatch(exprList);
    }
}
```

### 这里最重要的一条理解：「先删后插」= 整体替换

- 删除条件是 **`emp_id`**，所以删的是**该员工名下全部经历**，不是某一条
- 你以为"只改了一条、另外两条保留"，实际是**三条全删、三条重插**
- 内容能保住，是因为**前端把修改后的完整列表一起提交了**

实测王五（id=58，3 条经历），只改中间一条的公司名：

| 改前 id | 公司 | 改后 id | 公司 |
|---|---|---|---|
| 22 | 广州丙公司 | 25 | 广州丙公司 |
| 23 | 杭州戊公司 | 26 | 杭州戊公司（已改名） |
| 24 | sadasd | 27 | sadasd |

**内容全在，主键全变**——这是"重建"而不是"更新"的直接证据。日志里也印证了：

```
delete from emp_expr where emp_id in ( ? )   →  Updates: 3
insert into emp_expr(...) values (?,?,?,?,?) , (?,?,?,?,?) , (?,?,?,?,?)  →  Updates: 3
```

**推论**：前端不能依赖 `emp_expr.id`，它每次保存都会变。

## 4) 动态更新（P114）

```xml
<update id="updateById">
    update emp
    <set>
        <if test="username != null and username != ''">username = #{username},</if>
        <if test="gender != null">gender = #{gender},</if>
        ...
        <if test="updateTime != null">update_time = #{updateTime},</if>
    </set>
    where id = #{id}
</update>
```

`<set>` 的两个作用：

1. 有条件时生成 `SET` 关键字
2. **自动去掉最后一个多余的逗号**

所以每个 `<if>` 里都写逗号，不用管最后那个。

效果：**传什么改什么，没传的字段不动**。实测日志：

```sql
update emp SET update_time = ? where id = ?
```

只传了 `id` 和 `exprList` 时，`SET` 里就只剩 `update_time`。

### 今天踩的最严重的坑：`updateById` 缺 `WHERE`

```xml
<update id="updateById">
    update emp
    <set>...</set>
    <!-- 当时就停在这，没有 where -->
</update>
```

生成的 SQL 是 `update emp SET job = ?, salary = ?`——**没有条件就是更新全表**，30 多条员工会被一次覆盖成同一个值。

**危险之处**：

| 特点 | 说明 |
|---|---|
| 不报错 | SQL 语法合法，`Updates: 30` 也是成功返回 |
| 接口返回 success | 前端以为改成功了 |
| 数据静默损坏 | 事务正常提交，回滚逻辑根本不会触发 |

修复后实测：

```sql
update emp SET job = ?, salary = ?, update_time = ? where id = ?
Updates: 1     ← 只影响一行
```

全表快照 diff 对比也只有 id=59 那一行变化。

**这是今天唯一一个会破坏已有数据的 bug**，其他 bug 最多是功能不工作。

## 5) 全局异常处理器（P115）

之前所有异常都直接冒成 500，前端只收到一个空白错误页。加上这个类就统一了：

```java
@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler
    public Result handleException(Exception e) {
        log.error("程序出错了~", e);
        return Result.error("程序出错了~");
    }
}
```

| 注解 | 作用 |
|---|---|
| `@RestControllerAdvice` | 全局拦截所有 Controller 抛出的异常 |
| `@ExceptionHandler` | 指定处理哪类异常（参数写 `Exception` = 所有） |

现在任何异常都会返回：

```json
{"code": 0, "msg": "程序出错了~"}
```

**注意**：异常信息**不能直接返回给前端**（`e.getMessage()` 可能含 SQL、表名、路径等敏感信息），日志里记全，返回给用户一句笼统的提示。

## 6) 职位统计（P116–P117）

### SQL 直接翻译成中文

```xml
<select id="countEmpJobData" resultType="java.util.Map">
    select
    (case when job=1 then '班主任'
          when job=2 then '讲师'
          when job=3 then '学工主管'
          when job=4 then '教研主管'
          when job=5 then '咨询师'
          else '其他' end) pos,
    count(*) num
    from emp group by job order by num
</select>
```

| 要点 | 说明 |
|---|---|
| `case when ... end` | 在数据库里就把数字职位转成中文，Java 层不用写 switch |
| `resultType="java.util.Map"` | **Map 的 key 就是列别名**（`pos`、`num`） |
| `else '其他'` | 兜底。实测有 1 条数据的 `job` 是 NULL，归进了"其他" |

### 封装成前端要的结构

ECharts 柱状图要两个平行数组：

```java
public JobOption getEmpJobData() {
    List<Map<String, Object>> list = empMapper.countEmpJobData();
    List<Object> jobList = list.stream().map(m -> m.get("pos")).toList();
    List<Object> dataList = list.stream().map(m -> m.get("num")).toList();
    return new JobOption(jobList, dataList);
}
```

```json
{"jobList":["教研主管","其他","学工主管","班主任","咨询师","讲师"],
 "dataList":[1,1,2,6,7,16]}
```

## 7) 性别统计（P118）

```xml
<select id="countEmpGenderData" resultType="java.util.Map">
    select
    if(gender = 1, '男性员工', '女性员工') name,
    count(*) value
    from emp group by gender
</select>
```

返回：

```json
[{"name":"男性员工","value":29},{"name":"女性员工","value":4}]
```

### 两种统计的返回结构为什么不一样

| 图表 | ECharts 需要 | 结构 |
|---|---|---|
| 柱状图（职位） | 类目数组 + 数值数组 | `{jobList:[], dataList:[]}` |
| 环形图（性别） | 每个扇形 `{name, value}` | `[{name, value}, ...]` |

**不是后端随意设计的，是按前端图表的格式反推的。** 写接口前先看前端要什么结构。

## 今天踩的坑汇总

| 坑 | 现象 | 原因 |
|---|---|---|
| `updateById` 缺 `where` | 一保存全表被改 | `<set>` 不会自动加 WHERE |
| `ReportController` 缺 `@GetMapping` | 前端一直空图，Network 里 404 | 没有注解就没有路由 |
| `dataMap.get("count")` | 职位有、人数全是 null，柱子高度为 0 | SQL 别名是 `num`，取错了 key |
| 性别统计整条链路没写 | `/report/empGenderData` 404 | 只写了职位统计 |

### 排查方法：F12 → Network

前端页面空白时，不要盯着代码猜，先看请求：

| 状态码 | 说明 |
|---|---|
| **404** | 路由没映射（缺注解 / 路径错） |
| **200 但数据不对** | 字段名、结构不匹配（如 `count` vs `num`） |
| **500** | 后端抛异常，看控制台 |

这次 404 和"200 但字段错"两种情况同时存在，光看代码很难定位。

## 环境备注

前端跑在 `http://localhost:90`（nginx 部署的真前端），后端在 8080。改完后端**必须重启**，改完前端页面记得 **Ctrl + F5** 强刷，否则拿的是缓存。

## 力扣

### 128. 最长连续序列（中等）

核心是 HashSet + 只从「起点」展开，保证 O(n)：

```java
Set<Integer> set = new HashSet<>();
for (int num : nums) set.add(num);

int max = 0;
for (int num : set) {
    if (set.contains(num - 1)) {
        continue;                 // 不是起点，跳过
    }
    int len = 1;
    int current = num;
    while (set.contains(++current)) {
        len++;
    }
    max = Math.max(max, len);
}
```

**两个知识点**：

1) **判断起点**：`num - 1` 不在集合里，这个数才是某段连续序列的开头。每个数只会被展开一次，所以是 O(n)
2) **`++current` 而不是 `current++`**：前缀先加再取值，第一次检查的是 `num + 1`；后缀会先检查 `num` 本身，导致 `len` 多算 1

实测 4 组用例：`[100,4,200,1,3,2]`→4，`[0,3,7,2,5,8,4,6,0,1]`→9，`[]`→0，`[1,1,1]`→1，全对。

### 290. 单词规律（简单）

通过 ✅ **1ms，击败 96.96%**

核心是两个方向都要校验（双向唯一）：

```java
Map<Character, String> charToWord = new HashMap<>();
Map<String, Character> wordToChar = new HashMap<>();
```

只用一个 Map 会漏掉 `"abba"` / `"dog dog dog dog"` 这类情况——字符和单词之间必须是一一对应，不是单向映射。

**踩的两个小坑**：`words.length != s.length()`（应该和 `pattern.length()` 比）、`equals` 拼成 `euqals`。

week13 配额 **2/5**，周日复盘前还差 3 题。

## 明天计划（12.18 周五 · week13 Day05）

- [ ] **P119** 项目实战-需求说明（08:59）
- [ ] **P120** 登录认证-登录功能-实现（26:51）
- [ ] 力扣 1–2 题（配额追到 3–4/5）
- [ ] 当天 commit：第13周Day05笔记

> P120 开始进入登录认证，是整个 JavaWeb 阶段最后一块硬骨头（JWT + Filter + Interceptor，P120–P132，约 4h）。
