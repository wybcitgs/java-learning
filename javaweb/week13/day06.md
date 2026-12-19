# 第 13 周 Day 06 - 2026.12.19

> 今天看了 P119（项目实战-需求说明），然后自己实现了班级 + 学员两个模块
> 视频 1 集（08:59），代码量是这一周最多的一天

## 今天学了

| 集 | 时长 | 内容 |
|---|---|---|
| P119 | 08:59 | 项目实战-需求说明（分级要求：基础/完善/进阶） |

**P119 不是"看完就过"的一集**：它给出的是整个 Tlias 项目的验收标准，要求自己照着接口文档实现班级、学员、统计等模块。

## 今天写完的模块

| 模块 | 接口 | 状态 |
|---|---|---|
| 班级管理 | 分页 / 回显 / 新增 / 修改 / 删除 / 全部 | ✅ 全部实测 |
| 学员管理 | 分页 / 回显 / 新增 / 修改 / 删除 / 违纪处理 | ✅ 全部实测 |
| 学员统计 | 学历分布、班级人数 | ✅ |
| 部门删除校验 | 下有员工不允许删 | ✅ |
| 清理 | 删掉重复的 `/emps/job`（统计接口统一走 `/report/*`） | ✅ |

接口文档位置（比飞书链接更全）：

```
E:\javaweb\资料\11. 后端Web实战(项目实战)\资料\02. 接口文档\离线\api接口文档.md
```

## 1) 班级模块的四个关键点

### 状态是算出来的，不是表字段

```xml
(case when now() &lt; c.begin_date then '未开班'
      when now() &gt; c.end_date then '已结课'
      else '在读' end) as status
```

`status` 表里没有，靠 `case when` 按当前时间算。XML 里 `<` 和 `>` 要转义。

### 班主任姓名靠 left join

```xml
select c.*, e.name as master_name
from clazz c left join emp e on c.master_id = e.id
```

`master_name` 是关联出来的，不是 `clazz` 表的字段。

### 条件分页的时间筛的是「结课时间」

```xml
<if test="begin != null and end != null">
    and c.end_date between #{begin} and #{end}
</if>
```

文档写明「范围匹配的开始时间（**结课时间**）」。**这和之前 `create_time` vs `entry_date` 是同一类坑：字段语义要先确认，不能看名字猜。**

### 删除前要校验下有学员

```java
Integer count = studentMapper.countByClazzId(id);
if (count > 0) {
    throw new BusinessException("对不起，该班级下有学生，不能直接删除");
}
clazzMapper.deleteById(id);
```

配合自定义异常 + 全局处理器，Controller 一行不用改。

## 2) 自定义异常的完整链路（今天第一个新知识）

### 异常类

```java
public class BusinessException extends RuntimeException {
    public BusinessException(String message) {
        super(message);
    }
}
```

**为什么继承 `RuntimeException`**：受检异常会强迫调用方 `try-catch`，而"业务规则不满足"是预期内的分支，不该污染方法签名。

### 全局处理器

```java
@ExceptionHandler(BusinessException.class)
public Result handleBusinessException(BusinessException e) {
    log.info("业务异常：{}", e.getMessage());   // info 不是 error
    return Result.error(e.getMessage());
}
```

**为什么用 `log.info`**：业务异常是"用户操作不合法"，不是程序故障，不需要打错误堆栈。

### 为什么不在 Controller 里判断

| 做法 | 问题 |
|---|---|
| Controller 里 `if` 后 `return Result.error(...)` | 业务规则散落各处，多个入口管不住 |
| Service 返回 boolean 让 Controller 判断 | 重复的 if/else |
| **抛自定义异常** | Service 只负责"不满足就抛"，谁调用都得到统一响应 |

**新增一条业务规则（部门删除校验）时，Controller 和处理器都不用动**——这就是这套设计的价值。

## 3) 学员模块的两个易错点

### `is_college` 是 not null，但接口里是可选的

表结构：

```sql
is_college tinyint unsigned not null comment '是否来自于院校'
```

而接口文档里 `isCollege` 标的是「非必须」。前端不传 → `null` → 数据库拒绝：

```
Column 'is_college' cannot be null
```

**修法：Service 里兜底**

```java
if (student.getIsCollege() == null) {
    student.setIsCollege(0);
}
if (student.getViolationCount() == null) {
    student.setViolationCount((short) 0);
}
if (student.getViolationScore() == null) {
    student.setViolationScore((short) 0);
}
```

**更彻底的做法**是直接在实体字段上写默认值：

```java
private Integer isCollege = 0;
private Short violationCount = 0;
private Short violationScore = 0;
```

### `@PathVariable List<Integer>` 能接逗号分隔的路径

```
DELETE /students/1,2,3   →   List<Integer> [1, 2, 3]
```

**和员工删除的写法不同**：

| 模块 | URL | 注解 |
|---|---|---|
| 员工 | `/emps?ids=1,2` | `@RequestParam` |
| 学员 | `/students/1,2` | `@PathVariable` |

文档规定哪个就用哪个，别按习惯改。

## 4) 学员统计的两种结构

### 学历统计（饼图：name/value）

```xml
select
    (case degree when 1 then '初中' when 2 then '高中'
                  when 3 then '大专' when 4 then '本科'
                  when 5 then '硕士' when 6 then '博士'
                  else '其他' end) name,
    count(*) value
from student group by degree
```

这里用 `case degree when ...` 的简写形式，比 `case when degree = 1` 短。

### 班级人数（柱状图：两个数组）

```xml
select c.name cname, count(s.id) scount
from clazz c left join student s on c.id = s.clazz_id
group by c.id, c.name
order by c.create_time
```

**两个关键点**：

1) **`left join` + `count(s.id)`**：没有学员的班级也要出现（人数 0）。用 `count(*)` 会连左表那行也数进去，0 人班级显示成 1
2) **`group by c.id, c.name`**：`name` 要一起 group，否则 `ONLY_FULL_GROUP_BY` 模式报错

## 5) 违纪处理：用数据库原子自增

```xml
<update id="updateViolation">
    update student
    set violation_count = violation_count + 1,
        violation_score = violation_score + #{score},
        update_time = now()
    where id = #{id}
</update>
```

**为什么不在 Java 里算**：

```java
Student s = getById(id);
update(id, s.getCount() + 1);   // ❌ 读-改-写，并发会覆盖
```

两个请求同时进来，A 和 B 都读到 0，都写 1，实际应该是 2。**数据库自增是原子操作，不存在这个问题。**

## 今天踩的坑

### 坑 1：Mapper 方法名和 XML id 对不上，我却先去查了数据源

XML 里 `clazz`、`begin_date` 全飘红，我判断成"IDE 没关联数据库"，带用户改了数据源、SQL 方言、解析作用域，前后折腾半小时，**真正原因是一个方法名拼错**。

**正确排查顺序应该是**：

| 顺序 | 查什么 |
|---|---|
| 1 | `namespace` 是否等于接口全限定名 |
| 2 | **XML `id` 是否等于接口方法名**（最常见） |
| 3 | `#{属性名}` 是否存在 |
| 4 | 数据源 / 方言 / 解析作用域（最后才查，且只影响提示） |

**教训：IDE 报红先对齐代码，再动环境。**

### 坑 2：Controller 少了 `@RestController` 和 `@RequestMapping`

现象：

```
NoResourceFoundException: No static resource students for request '/students'
```

意思是"没有任何代码能处理这个路径"。**四个 Controller 结构完全一样，写完先看类上有没有这两个注解。**

### 坑 3：`in (#{ids})` 少了 `<foreach>`

批量删除时写成 `where id in (#{ids})`，报：

```
Data truncation: Truncated incorrect BINARY value: 'x'aced0005...
```

`aced0005` 是 Java 序列化魔数——**List 被当成一个对象序列化进去了**。集合参数一律用 `<foreach>` 展开。

### 坑 4：路径归属写错

把「查询全部员工」写进了 `ClazzController`，结果路径变成 `/clazzs/list`，和「查询所有班级」撞车。

**判断方法：看类上的 `@RequestMapping` 前缀**，`/emps/*` 归 `EmpController`。

## 今天最大的一个问题：我在复制代码

三个小时写完 6 个接口，但本质是「看代码 → 敲一遍」，没有自己设计的过程。**体感和周复盘差不多，因为没有产生新理解。**

分两面看：

**真实的短板**

- 去掉参考代码，可能写不出完整四层
- 速度快是虚假的——面试官不会让你复制

**但也不是零**

- 分层顺序（controller → service → impl → mapper → xml）已经形成习惯
- 几个坑是被自己撞出来的（`is_college` 非空、`foreach`、注解缺失）
- 至少能判断"这个接口该归哪个类"

**下一个阶段换模式**：

| 步骤 | 谁做 |
|---|---|
| 1 | 我给接口规格 + 关键点，**不给代码** |
| 2 | 自己写，卡住再问，只指方向不给答案 |
| 3 | 写完我来 review |

第一天会慢很多，但这是能带进面试的能力。

## 验证方式：30 分钟闭卷测试（待做）

> **关掉所有笔记和聊天记录，新建空文件，写「添加学员」的完整四层。**

- 能默写 → 说明复制时大脑在跟着推导
- 只记得 Controller → 承认在抄，后面必须换模式

**计划在 12.20（周日）复盘时做，结果写进 week13 复盘。**

## 力扣

今日未做（week13 配额 **4/5**：128 / 290 / 3 / 53），周日补最后 1 题。

## 明天（12.20 周日 · week13 Day07）——复盘日

- [ ] **30 分钟闭卷测试**：写「添加学员」四层
- [ ] **week13 周复盘**
- [ ] **事务回炉四问**（口述：为什么用事务 / `@Transactional` 三个前提 / 默认回滚哪些异常 / 为什么要 `REQUIRES_NEW`）
- [ ] 力扣补到 **5/5**
- [ ] 掘金第 10 篇（欠最久）
- [ ] 当天 commit：week13 复盘
