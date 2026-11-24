# 第 10 周 Day 02 - 2026.11.24

> 今天只做了力扣两题，视频没推进

## 今天做了

### LeetCode 2 题（week10 配额 1/5 → 2/5）

**1365. 有多少小于当前数字的数** ✅ `1ms，击败 100%`

```java
public int[] smallerNumbersThanCurrent(int[] nums) {
    int[] count = new int[101];              // 数值范围 0~100

    for (int n : nums) count[n]++;            // ① 计数

    for (int i = 1; i <= 100; i++) {          // ② 前缀和
        count[i] += count[i - 1];
    }

    int[] res = new int[nums.length];
    for (int i = 0; i < nums.length; i++) {   // ③ 查表
        res[i] = nums[i] == 0 ? 0 : count[nums[i] - 1];
    }
    return res;
}
```

- **核心技巧：计数 + 前缀和**——`count[i] += count[i-1]` 把"值 i 出现了几次"变成"小于等于 i 的有几个"
- 边界：`nums[i] == 0` 时 `count[-1]` 越界，所以三元判断单独处理
- 复杂度 **O(n + 100)**，比排序 O(n log n) 更优

**704. 二分查找** ✅ `0ms，击败 100%`

```java
public int search(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {                       // ← 关键：<= 不是 <
        int mid = left + (right - left) / 2;      // ← 防溢出写法
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

**踩坑**：第一遍写成了 `while (left < right)`，`nums=[5], target=5` 时直接返回 -1。

**为什么**：`left=0, right=0` 时 `0 < 0` 为 false，**循环一次都不进**。

**两种常见写法要成套记**：

| 区间定义 | 循环条件 | 边界更新 |
|---|---|---|
| **闭区间** `[left, right]`（两端都没查过） | `left <= right` | `mid ± 1` |
| 左闭右开 `[left, right)`（right 不查） | `left < right` | `right = mid` |

**记忆方法**：问自己"left == right 时这个位置检查过没有"——没检查就必须进循环（`<=`）。

`mid = left + (right - left) / 2` 而不是 `(left + right) / 2`：**两个大数相加可能溢出**，面试会问。

## 没完成的

- **P84–85 日志技术**（Logback 入门 + 配置文件，约 52m）—— 今天没推进视频
- **力扣 3 题**（配额 2/5，剩 11.25–11.29 五天）

## 计划调整

- 今天主要产出是两道力扣，视频零推进，week10 进度落后一集半
- 明天（周三）必须补上 P84–85，否则日志这块会拖到周末

## 明天计划（11.25 周三 · week10 Day03）

- [ ] **P84–85** 日志技术（Logback 入门 / 配置文件与日志级别，约 52m）
- [ ] 把 `DeptController`、`DeptServiceImpl` 里的 `System.out.println` 换成 `log.info`
- [ ] 力扣 1 题（2/5 → 3/5）
- [ ] 当天 commit：第10周Day03笔记