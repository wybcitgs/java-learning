# 第 13 周 Day 01 - 2026.12.14

> 恢复学习第一天：P94–P98（分页查询 + 条件分页 + 程序优化），约 2h37m
> 状态：初步恢复到停学前的节奏，但课多、时间被切得比较碎

## 今天学了

| 集 | 时长 | 内容 |
|---|---|---|
| P94 | 23:07 | 员工管理-分页查询-原理分析 |
| P95 | 32:56 | 员工管理-分页查询-代码实现 |
| P96 | 30:33 | 员工管理-分页查询-PageHelper 分页插件 |
| P97 | 33:58 | 员工管理-条件分页查询-基本实现 |
| P98 | 36:35 | 员工管理-条件分页查询-程序优化 |

## 1) 分页原理（P94）

**一句话：一次 HTTP 请求，只拿「当前页的数据 + 总条数」。**

| 数据 | 怎么来 | 为什么需要 |
|---|---|---|
| `total` 总记录数 | `select count(*) ...` | 前端要算总页数 = ⌈total / pageSize⌉ |
| `rows` 当前页数据 | `select ... limit 起始索引, 查询条数` | 只取这一页，不把几千条全传过去 |

**偏移量公式（必须能脱口而出）**：

```
起始索引 = (当前页码 - 1) * 每页条数
```

第 1 页 pageSize=5 → `limit 0, 5`；第 3 页 → `limit 10, 5`。

**两条 SQL 必须用同一套 where 条件**，否则总数和当页数据对不上（总数 30、数据只有 3 条这种 bug 就是这么来的）。

## 2) 手写分页（P95）

分三步：查总数 → 算偏移量并查当页 → 封装返回。

```java
Long total = empMapper.count();                       // 1. 总记录数
Integer start = (page - 1) * pageSize;                // 2. 算偏移量
List<Emp> rows = empMapper.list(start, pageSize);     //    查当页
return new PageResult<>(total, rows);                 // 3. 封装
```

对应的两条 SQL：

```sql
select count(*) from emp e left join dept d on e.dept_id = d.id

select e.*, d.name as dept_name from emp e left join dept d on e.dept_id = d.id
order by e.update_time desc limit #{start}, #{pageSize}
```

**封装类 `PageResult<T>`**：两个字段 `Long total` + `List<T> rows`，用泛型让所有列表接口都能复用。

**手写的问题**：每条分页 SQL 都要自己配一条 count，条件一变两处都得改。所以才有了 PageHelper。

## 3) PageHelper（P96）

三行固定写法：

```java
PageHelper.startPage(page, pageSize);      // 1. 只设参数，不查库
List<Emp> empList = empMapper.list(param); // 2. 紧跟的第一次查询被拦截
Page<Emp> p = (Page<Emp>) empList;         // 3. 实际返回的是 Page 子类，强转拿 total
return new PageResult<>(p.getTotal(), p.getResult());
```

**插件做的事**（日志里能看到）：

- 自动把原 SQL 改写成 `SELECT count(0) FROM ...`（还会自动去掉 `order by`，因为 count 不需要排序）
- 再执行原 SQL 并追加 `LIMIT ?`
- 所以 XML 里**只写一条查询**，count 完全不用管

**两个必须记住的注意事项**（自己踩过，写进注释了）：

1. **SQL 结尾不能加分号 `;`** —— 插件要在后面拼 `LIMIT`，有分号就变成 `...; LIMIT ?`，语法错误
2. **`startPage` 只对紧跟其后的第一条查询生效** —— 中间插了别的数据库操作，分页就作用到别人身上了

## 4) 动态 SQL：`<where>` 和 `<if>`（P97，重点）

### 为什么需要

条件分页的四个筛选条件（姓名、性别、入职日期起止）**都是可选的**。如果把条件写死：

```xml
where e.name like concat('%',#{name},'%')
  and e.gender = #{gender}
  and e.entry_date between #{begin} and #{end}
```

用户什么都不填时，参数全是 `null`，SQL 变成：

```sql
where e.name like concat('%', null, '%')      -- 结果是 null
  and e.gender = null                          -- 也是 null
```

`null` 参与 `and` 运算整体为假，**一条都查不出来**。实测 30 条数据的表返回 `total: 0`。

### `<if>` 标签

```xml
<if test="gender != null">
    and e.gender = #{gender}
</if>
```

- `test` 里写**判断表达式**，结果为 `true` 才把标签**里面的 SQL 片段拼进去**；`false` 就整段丢弃
- `test` 里的变量名直接写**参数对象的属性名**，不用 `param.xxx`
- **字符串要判空串**：`name != null and name != ''`。只判 `!= null` 时，前端传 `name=` 会拼出 `like '%%'`

### `<where>` 标签（两个作用）

1. **有条件成立时才生成 `where` 关键字**；一个条件都没有，整个 `where` 不出现 → SQL 语法正确
2. **自动去掉开头多余的 `and` / `or`**

所以第一个 `<if>` 里**不写 `and`**，后面的 `<if>` 都要写 `and`，拼出来正好对：

```xml
<where>
    <if test="name != null and name != ''">
        e.name like concat('%',#{name},'%')      <!-- 第一个，不写 and -->
    </if>
    <if test="gender != null">
        and e.gender = #{gender}                  <!-- 后面都写 and -->
    </if>
    <if test="begin != null and end != null">
        and e.entry_date between #{begin} and #{end}
    </if>
</where>
order by e.update_time desc
```

**只传 gender 时，插件实际拼出的 SQL**：

```sql
select e.*, d.name as dept_name from emp e left join dept d on e.dept_id = d.id
WHERE e.gender = ?
order by e.update_time desc LIMIT ?
```

`where` 自动加上了，`and` 没有多余残留。

### 踩的坑：日期筛选字段用错

一开始写的是 `e.create_time`（记录创建时间），但前端筛的是**入职日期**，字段应该是 `e.entry_date`。

验证方法：宋江 `entry_date = 2015-01-01`，用 `begin=2016-01-01` 查询——
- 用 `create_time`：他 2023 年创建，**照样被查出来**，说明筛错了字段
- 改成 `entry_date`：查到 0 条，正确

**教训：写 SQL 前先确认字段的业务含义，`create_time` 和 `entry_date` 长得都像日期，但一个是数据写入时间、一个是业务时间。**

## 5) 程序优化：参数封装（P98）

### 优化前的问题

`page / pageSize / name / gender / begin / end` 六个参数一路从 Controller 传到 Mapper，每层方法签名又长又臭，加一个筛选条件要改三层。

### 优化后

新建 `EmpQueryParam`，把六个参数包成一个对象：

```java
@Data
public class EmpQueryParam {
    private Integer page = 1;        // 默认值写在这里
    private Integer pageSize = 10;
    private String name;
    private Integer gender;
    @DateTimeFormat(pattern = "yyyy-MM-dd")
    private LocalDate begin;
    @DateTimeFormat(pattern = "yyyy-MM-dd")
    private LocalDate end;
}
```

三层全部简化成一个参数：

```java
// Controller
public Result page(EmpQueryParam empQueryParam)

// Service 接口 / 实现
PageResult<Emp> page(EmpQueryParam empQueryParam);

// Mapper
List<Emp> list(EmpQueryParam empQueryParam);
```

**两个细节**：

1. **默认值写在实体字段上**（`page = 1`、`pageSize = 10`），比每个参数写 `@RequestParam(defaultValue = "1")` 干净
2. **`@DateTimeFormat` 可以写在实体字段上**，Spring 绑定时照样生效，Controller 方法签名里就不用重复写了
3. XML 里的 `#{name}`、`#{gender}` 写法**完全不用改**——MyBatis 会自动从参数对象里取同名属性

## 实测结果（改完 XML 后验证）

| 请求 | total | 说明 |
|---|---|---|
| 无条件 | 30 | 全量分页 |
| `gender=1` | 27 | 只拼性别条件 |
| `name=宋` | 1 | 宋江 |
| `name=宋&begin=2016-01-01` | 0 | 宋江入职 2015，正确排除 |
| `name=宋&begin=2000-01-01` | 1 | 范围放宽后命中 |

## 今天的认知

1. **手写分页和 PageHelper 都要会**：手写版理解了 `limit` 和偏移量公式，才看得懂 PageHelper 帮你做了什么；反过来 PageHelper 省掉的是「count SQL 要跟着 where 一起改」这件苦差事
2. **动态 SQL 的核心是「可选」**：写死条件在参数为空时必然查不到数据，这不是语法错、是逻辑错，而且不报错，最难发现
3. **参数封装不只是"少写几个参数"**：它还让默认值、日期格式注解有了统一的落点

## 力扣

今日未做（week13 配额 0/5）。

## 欠账

| 项 | 内容 |
|---|---|
| week10 遗留 6 项 SQL 假会 | 未复测 |
| P99–P100 | 新增员工-保存基本信息 / 批量保存工作经历，未看 |

## 明天计划（12.15 周二 · week13 Day02）

- [ ] **启动动作**：IDEA 启动 tlias → Apifox 验证 `/emps` 条件分页（5min）
- [ ] **P99** 员工管理-新增员工-保存员工基本信息（30:16）
- [ ] **P100** 员工管理-新增员工-批量保存员工工作经历（32:25）
- [ ] 力扣 1 题（week13 配额 1/5）
- [ ] 当天 commit：第13周Day02笔记

> P99–P100 是**事务**的前置：一次新增要往 `emp` 和 `emp_expr` 两张表写数据，两张表必须同成功同失败，所以 P101 才会讲事务。
