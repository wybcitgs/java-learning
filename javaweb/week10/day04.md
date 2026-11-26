# 第 10 周 Day 04 - 2026.11.26

> P86–92 多表关系与多表查询（7 集 / 2h37m）。有 MySQL 基础，看得比较快

## 今天学了

### 1) 三种多表关系（P86–88）

| 关系 | 例子 | 建表方式 |
|---|---|---|
| **一对多** | 部门 → 员工 | **外键加在"多"的一方**（`emp.dept_id`） |
| **多对多** | 学生 ↔ 课程 | **建中间表**，两个外键（`student_course`） |
| **一对一** | 用户 → 用户详情 | 外键 + **唯一约束**，或**共用主键** |

**一对多的核心**：部门表里**没有**"员工列表"字段，只有在员工表里放 `dept_id`。**外键永远在"多"的那一边。**

**多对多的核心**：中间表只存两个外键，业务字段都放在各自的主表里。

**一对一**为什么少见：能用一张表解决的没必要拆两张，拆开通常是为了冷热数据分离（常用字段一张表、不常用的大字段另一张表）。

### 2) 外键的级联操作

```sql
constraint fk_emp_dept foreign key (dept_id) references dept(id)
    on update cascade      -- 主表主键变了，从表跟着变
    on delete cascade      -- 主表删记录，从表关联记录一起删
```

| 级联选项 | 含义 |
|---|---|
| `restrict` / `no action` | **默认**，有从表数据时禁止删除主表记录 |
| `cascade` | 级联删除/更新 |
| `set null` | 从表外键置 null（要求外键列可为空） |

**实际项目通常不用物理外键**，靠 Java 代码保证一致性（因为级联删除风险大，而且分库分表后外键不支持）。

### 3) 多表查询的本质：笛卡尔积

```sql
select * from emp, dept;    -- 得到 员工数 × 部门数 条记录，99% 是废数据
```

**多表查询的第一步永远是"消除笛卡尔积"**——加连接条件（`on` 或 `where`）。

### 4) 内连接

**隐式内连接**（用 where）：

```sql
select e.name, d.name
from emp e, dept d
where e.dept_id = d.id;
```

**显式内连接**（用 join on，推荐）：

```sql
select e.name, d.name
from emp e inner join dept d on e.dept_id = d.id;
```

**特点**：只保留两边都匹配的记录。**没有员工的部门、没有部门的员工，都不会出现。**

### 5) 外连接

```sql
-- 左外连接：左表全要，右表没有的补 null
select e.name, d.name
from emp e left join dept d on e.dept_id = d.id;

-- 右外连接：右表全要
select e.name, d.name
from emp e right join dept d on e.dept_id = d.id;
```

**内连接 vs 左外连接**（面试必问）：

```
部门：1 学工部、2 教研部、3 咨询部（咨询部没有员工）
员工：张三(dept=1)、李四(dept=2)

inner join  → 张三-学工部、李四-教研部            （2 条）
left join   → 张三、李四、咨询部-null             （3 条）
```

**判断标准：要不要保留"没匹配上"的那一方？要 → 用外连接。**

### 6) 自连接

一张表自己连自己，用来查层级关系（员工查上级）：

```sql
select a.name as 员工, b.name as 上级
from emp a
left join emp b on a.manager_id = b.id;
```

**必须起两个别名**，否则 SQL 不知道在说哪一张。

### 7) 子查询

**标量子查询**（返回单个值）：

```sql
select * from emp where salary > (select avg(salary) from emp);
```

**列子查询**（返回一列，配 `in`）：

```sql
select * from emp where dept_id in (select id from dept where loc = '北京');
```

**行子查询**（返回一行多列，配 `=`）：

```sql
select * from emp
where (age, salary) = (select max(age), max(salary) from emp);
```

**表子查询**（返回多行多列，当临时表用）：

```sql
select * from (select * from emp where age > 25) t
where t.salary > 8000;
```

**`in` vs `exists`**：
- `in`：先执行子查询，结果集参与外层比较——**子查询结果小的时候快**
- `exists`：外层每行都执行一次子查询，一旦有结果就返回 true——**外层结果小的时候快**

## 今天的两道力扣（配额 2/5 → 4/5）

### 1207. 独一无二的出现次数 ✅

```java
Map<Integer, Integer> count = new HashMap<>();
for (int n : arr) count.put(n, count.getOrDefault(n, 0) + 1);

Set<Integer> times = new HashSet<>(count.values());
return times.size() == count.size();
```

- 两步：**Map 统计次数 → 次数丢进 Set 看有没有重复**
- 判断依据：`times.size() == count.size()` 说明次数没有重复
- 补记了 `getOrDefault`：取不到给默认值，**但不会把默认值写进 Map**

### 49. 字母异位词分组 ✅ `8ms，击败 42.92%`

```java
Map<String, List<String>> map = new HashMap<>();
for (String s : strs) {
    char[] cs = s.toCharArray();
    Arrays.sort(cs);
    String key = new String(cs);
    map.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
}
return new ArrayList<>(map.values());
```

- **核心：排序归一化**——`"eat"/"tea"/"ate"` 排完都是 `"aet"`，用排好的字符串当 key
- **`computeIfAbsent(key, k -> new ArrayList<>()).add(s)`**：key 不存在就新建 List，存在就用已有的，然后 add——三行 if 变一行
- `Arrays.sort(char[])` 是 **void 方法**，原地排序没有返回值，所以要分三步：`toCharArray` → `sort` → `new String`
- 复杂度 O(n·k log k)，k 是单词长度；面试问优化可答"用 26 个字母的计数数组当 key，降到 O(n·k)"

**这题的思路和 242 的区别**：242 是"一个对一个"用划账；49 是"多对多分组"，用**排序后的结果做统一标识**。

## 今天动手写的 SQL（DataGrip 控制台）

**建表 + 造数据**：`dept`（部门）和 `emp`（员工，含 `dept_id` 外键字段），插入了完整的测试数据；在 `db02` / `db03` / `db04` / `company` 几个库里各建了一遍。

**内连接**（三种写法都试了）：

```sql
-- 隐式（where）
select emp.id, emp.name, dept.name from emp, dept where emp.dept_id = dept.id;

-- 显式（join on）
select emp.id, emp.name, dept.name from emp inner join dept on emp.dept_id = dept.id;

-- 起别名（推荐写法）
select e.id, e.name, d.name
from emp e join dept d on e.dept_id = d.id
where e.gender = 1 and e.salary > 8000;
```

**外连接**：

```sql
-- 左外连接（left outer join 和 left join 等价）
select e.name, d.name from emp e left join dept d on e.dept_id = d.id;

-- 右外连接
select d.name, e.name from dept d right join emp e on d.id = e.dept_id;

-- 外连接 + 条件
select e.name, d.name from emp e left join dept d on e.dept_id = d.id where e.salary > 8000;
```

**子查询四类全写了**：

```sql
-- 标量子查询（返回一个值）
select * from emp where entry_date = (select min(entry_date) from emp);

-- 标量子查询（另一个表的值）
select * from emp where entry_date > (select entry_date from emp where name = '阮小五');

-- 列子查询（配 in）
select * from emp where dept_id in (select id from dept where name in ('教研部','咨询部'));

-- 行子查询（返回一行多列）
select * from emp where (salary, job) = (select salary, job from emp where name = '李忠');

-- 表子查询（当临时表用）
select * from emp e,
     (select dept_id, max(salary) max_salary from emp group by dept_id) a
where ...;
```

## 没完成的

- **P93–114 员工管理**（19 集 / 约 8h52m）
- **力扣 1 题**（week10 配额 4/5，剩 11.27–11.29 三天）

## 计划调整

- 这一块有基础，7 集 1.5 小时就过完了，比预估快
- **动手也跟上了**：建表 + 造数据 + 内连接/外连接/四类子查询全部在 DataGrip 里跑过
- 力扣只剩 1 题，明后天随便哪天清掉都行

## 明天计划（11.27 周五 · week10 Day05）

- [ ] **P93–96** 员工管理（准备工作 / 分页原理 / 分页实现 / PageHelper，约 1h39m）
- [ ] 力扣 1 题（4/5 → 5/5 清零）
- [ ] 当天 commit：第10周Day05笔记