# 第 10 周 Day 01 - 2026.11.23

> week10 第一天：回炉验收 + 部门管理增删改查（P80–83）

## 今天做了

### 回炉 8 项验收 ✅

昨天 week09 复盘暴露的假会清单，今天闭卷口述验收：

| # | 项目 | 结果 |
|---|---|---|
| 1 | JDBC 六步 | ✅ |
| 2 | `Statement` vs `PreparedStatement` | ✅ |
| 3 | `executeUpdate` vs `executeQuery` | ✅ |
| 4 | `@Mapper` 做了什么 | ✅ |
| 5 | XML 三条对应 | ✅ |
| 6 | RESTful 删除接口 | **超纲不计**（当时 P80 还没讲） |
| 7 | `Result` 三字段 | ⚠️（`msg` 主要传失败原因） |
| 8 | 分页 `LIMIT` 公式 | ✅ |

**6 对 / 1 半 / 0 错**，JDBC 和 MyBatis 那 5 项可以从假会清单划掉了。

## 今天学了（P80–83 部门管理增删改查）

### 四个请求方式注解

| 注解 | HTTP 方法 | 用途 |
|---|---|---|
| `@GetMapping("/depts")` | GET | 查询 |
| `@PostMapping("/depts")` | POST | 新增 |
| `@PutMapping("/depts")` | PUT | 修改 |
| `@DeleteMapping("/depts")` | DELETE | 删除 |

URL 都一样是 `/depts`，**靠 HTTP 方法区分操作**——这就是 Restful 的核心。

### 四种接收参数的方式（P80 重点）

**方式一：`HttpServletRequest`（最原始）**

```java
@DeleteMapping("/depts")
public Result delete(HttpServletRequest request) {
    Integer id = Integer.parseInt(request.getParameter("id"));
}
```

**方式二：`@RequestParam`（可改形参名）**

```java
@DeleteMapping("/depts")
public Result delete(@RequestParam("id") Integer deptId) { }
```

**方式三：直接写形参（形参名 = 请求参数名）**

```java
@DeleteMapping("/depts")
public Result delete(Integer id) { }     // 名字必须一致，否则收不到
```

**方式四：`@RequestBody`（接收 JSON 请求体）**

```java
@PostMapping("/depts")
public Result insert(@RequestBody Dept dept) { }
```

**方式五：`@PathVariable`（接收路径参数）**

```java
@GetMapping("/depts/{id}")
public Result getInfo(@PathVariable Integer id) { }
```

### 路径参数 vs 查询参数 ⭐

| | URL | 注解 |
|---|---|---|
| 路径参数 | `/depts/1` | `@PathVariable` |
| 查询参数 | `/depts?id=1` | `@RequestParam`（或直接写形参） |

**判断方法**：参数出现在 **`?` 后面** 用查询参数，出现在**路径里**用 `@PathVariable`。

### Service 层补全时间戳（业务逻辑放这里）

```java
@Override
public void insert(Dept dept) {
    dept.setCreateTime(LocalDateTime.now());     // 补全属性
    dept.setUpdateTime(LocalDateTime.now());
    deptMapper.insert(dept);
}

@Override
public void update(Dept dept) {
    dept.setUpdateTime(LocalDateTime.now());     // 修改只更新 update_time
    deptMapper.update(dept);
}
```

**这是分层最典型的体现**：`create_time` / `update_time` 是**业务规则**，不是数据库自动的，所以写在 Service 而不是 Controller 或 Mapper。

### Mapper 层的五条 SQL

```java
@Select("select ... from dept order by update_time desc")
List<Dept> findAll();

@Select("select ... from dept where id = #{id}")
Dept findById(Integer id);

@Insert("insert into dept (name, create_time, update_time) values (#{name}, #{createTime}, #{updateTime})")
void insert(Dept dept);

@Update("update dept set name = #{name}, update_time = #{updateTime} where id = #{id}")
void update(Dept dept);

@Delete("delete from dept where id = #{id}")
void deleteById(Integer id);
```

**注意 `#{}` 里写的是对象的属性名**（`#{createTime}` 而不是 `#{create_time}`），因为传的是 `Dept` 对象。

## 今天踩的三个坑

### 坑 1：JSON 请求报 500，因为缺 `@RequestBody`

```java
// 改前：只认表单参数，发 JSON 时 dept.name = null → 插 null 到 NOT NULL 列 → 500
public Result insert(Dept dept)

// 改后：认 JSON 请求体
public Result insert(@RequestBody Dept dept)
```

**两种格式只能选一种**：加了 `@RequestBody` 就不再支持表单提交。

### 坑 2：插入重名部门报 500

`dept` 表的 `name` 列有 **UNIQUE 唯一约束**，同名插入直接抛 `Duplicate entry`，代码没捕获 → Spring 兜底返回 500。

**正确做法**（P115 全局异常处理器会讲）：Service 层先查重，返回 `Result.error("部门名称已存在")`，而不是让异常冒到 500。

### 坑 3：删数据导致和课程资料数据不一致

课程删的是老师数据库里的部门，我删的是自己库里的——**同一段操作，两边删的不是同一条记录**。

结果：我库里少了「学工部」「咨询部」，后面照课程资料做"新增教研部"时会撞 UNIQUE 约束。

**已经补回原始 6 条数据**，后面跟课不会再冲突。

## 没完成的

- **力扣 0 题**（week10 配额 0/5，剩 11.24–11.29）
- **P84–85 日志技术**（Logback 入门 + 配置文件，约 52m）

## 计划调整

- 假会清单 5 项已清，剩下 `Result.msg` 语义这 1 项留到后面自然掌握
- 今天时间紧（晚上有课），力扣没做，明天必须补
- week10 剩余：P84–85 日志 + MySQL 多表/事务（P86–92、P101–103）

## 明天计划（11.24 周二 · week10 Day02）

- [ ] **P84–85** 日志技术（Logback 入门 / 配置文件与日志级别，约 52m）
- [ ] 把 `System.out.println` 全部换成 `log.info`
- [ ] 力扣 1 题（0/5 → 1/5）
- [ ] 当天 commit：第10周Day02笔记