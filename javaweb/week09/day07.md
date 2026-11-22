# 第 9 周 Day 07 - 2026.11.22

> week09 收官日：部门列表查询联调 + 力扣清零 + 周复盘 + 掘金第 9 篇

## 今天做了

### week09 周复盘 ✅

**闭卷自测 15 题：4 对 / 2 半对 / 2 错 / 7 未答**

比 week08（16/20）明显退步，原因很直接：本周 27 集、约 9h27m，**密度翻倍而复习时间没增加**。

7 道未答全部集中在 **JDBC 和 MyBatis**（六步流程、`PreparedStatement`、`@Mapper` 原理、XML 三条对应、RESTful 设计、`Result` 三字段），已全部写进假会清单。

复盘文件已提交（`ce33f7e`）。

### 今天发布

- 🚀 **掘金第 9 篇**：《从 JDBC 六步到 MyBatis 两行：一次把「Java 怎么查数据库」讲透》
  https://juejin.cn/post/7710529309342294043
  素材 = 本周 MyBatis + JDBC 全部内容；重点写「六步 → 两行」中间被省掉的是什么，以及 `@Mapper` 的动态代理原理（正好补上自测没答出来的部分）。草稿不入库，发布后已删除。

### 力扣 2 题（配额 3/5 → 5/5 清零 🏁）

**1. 两数之和**（HashMap 版，`2ms`）
```java
Map<Integer, Integer> map = new HashMap<>();
for (int i = 0; i < nums.length; i++) {
    int need = target - nums[i];
    if (map.containsKey(need)) return new int[]{map.get(need), i};
    map.put(nums[i], i);
}
```
- 关键：**先查再存**，避免自己和自己配对（`[3,3]` 那个用例）
- week02 写过暴力双层循环，这次 O(n) 换 O(n²)

**383. 赎金信**（`3ms`）
```java
int[] count = new int[26];
for (char c : magazine.toCharArray()) count[c - 'a']++;
for (char c : ransomNote.toCharArray()) {
    if (--count[c - 'a'] < 0) return false;
}
return true;
```
- **magazine 记账、ransomNote 扣账**，和 242 单 Map 划账同一套路
- `c - 'a'` 把 26 个字母映射到下标 0–25，**数组替代 Map**（省掉 `Character` 装箱）

本周力扣：14 / 125 / 66 / 1 / 383，**连续第 6 周满配**。

## 今天学了（P77–79 部门管理-列表查询）

### 三层打通

```java
@RestController
public class DeptController {
    @Autowired
    private DeptService deptService;

    @GetMapping("/depts")
    public Result list() {
        List<Dept> deptList = deptService.findAll();
        return Result.success(deptList);
    }
}
```

```
Controller（接请求、返回 Result）
    ↓
DeptService（接口）/ DeptServiceImpl（实现，@Service）
    ↓
DeptMapper（接口，@Mapper + @Select）
    ↓
MySQL tlias.dept
```

### 关键配置：驼峰映射

```yaml
mybatis:
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
    map-underscore-to-camel-case: true
```

数据库字段 `create_time` / `update_time` → 实体属性 `createTime` / `updateTime`，**不加这个配置就映射不上，返回全是 null**。

### 联调结果

```json
{"code":1,"data":[{"id":3,"name":"咨询部","createTime":"2024-09-25T09:47:40","updateTime":"2024-09-30T21:26:24"}, ...]}
```

从数据库到浏览器的完整链路通了。

## 今天踩的两个坑（都是"没做对步骤"，不是代码错）

### 坑 1：`/depts` 返回 404

代码里写的是 `@GetMapping("/list")`，但前端页面（tlias 原型）请求的是 `/depts`。

**改法**：把注解改成 `@GetMapping("/depts")`——这也符合 RESTful 的「URL 用名词复数」。

### 坑 2：驼峰映射不生效，`createTime` 全是 null

配置写了 `map-underscore-to-camel-case: true`，但返回值还是 null。

**原因：改完配置没重启应用。** 重启后立刻正常。

**规律**：**改 Java 代码 IDEA 会热更新，改配置文件和 Mapper 的 SQL 往往要重启**。今天两次踩坑（`/list`→`/depts`、驼峰映射）都是同一个原因。

## 没完成的

- **P80–85**（部门删除/新增/修改 + Logback 日志，约 3h50m）
- 假会清单 8 项重测（排 week10 周一–周二）

## 计划调整

- week09 实际完成 **P50–79**（79/200 集）
- 掘金欠账已补（第 9 篇今天发完）
- **week10 前两天的重心是"回炉"不是"前进"**：
  - JDBC 六步 / `PreparedStatement` / `@Mapper` 原理 → 合上笔记口述
  - XML 三条对应 / RESTful 设计 → 重写一遍部门删除接口
  - 分页公式、`WHERE` vs `HAVING`、`UPDATE` 必带 `WHERE` → 手写 SQL 各两遍

## 明天计划（11.23 周一 · week10 Day01）

- [ ] **回炉 8 项假会清单**（口述 + 手写 SQL + 重写删除接口）
- [ ] **P80** 部门管理-删除部门-接口开发（约 32m）
- [ ] 力扣 1 题（week10 配额 1/5）
- [ ] 当天 commit：第10周Day01笔记
- 📌 本周主线：**P80–85 部门增删改 + 日志** + 回炉任务