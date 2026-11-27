# 416. 分割等和子集

[动态规划](../../../README.md#15-动态规划) · 中等 · [力扣原题](https://leetcode.cn/problems/partition-equal-subset-sum/) · [力扣官方题解](https://leetcode.cn/problems/partition-equal-subset-sum/solutions/442320/fen-ge-deng-he-zi-ji-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

判断能否把正整数数组分成两个元素和相等的子集，每个位置只能用一次。

## 第一步怎么想

1. 如果总和是奇数，分不成相等的两份。若为偶数，只需找到一个和为 `total//2` 的子集，剩下的自然凑出另一半。
2. 用 `reachable[s]` 表示「已经处理过的数中能否挑出和 `s`」，起初只有 `s=0` 可达。读到 `x`，旧的 `s-x` 能凑出，就能再取这个 `x` 到达 `s`。
3. 若原地按小到大更新，一轮刚让 `x` 可达，后面可能马上用它推出 `2x`，把同一个位置拿了两次。按大到小走，`s-x` 比 `s` 小，本轮还未改到。用 `[1,2,5]` 手算，目标 `4` 应不可达。

## 本题用到的 Python

- 倒序 `range(target, x-1, -1)` 会访问到 `x` 并停下，保证 `s-x` 至少为零。
- `reachable[s] or reachable[s-x]` 分别对应该位置不选与选的两种可能。

## 关键依据

倒序更新时，较小容量仍保存上一轮状态，保证当前元素最多使用一次。

## 先写一小段

先用一枚 `2`、目标上限 `4` 跑一轮倒序更新。只有 `0` 和 `2` 能为真。再把顺序倒过来试一次，观察 `4` 为什么会被标成真。

## Python 3 实现 · 用倒序更新做 0/1 背包

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def canPartition(self, nums):
        total = sum(nums)
        if total % 2:
            return False
        target = total // 2
        reachable = [False] * (target + 1)
        reachable[0] = True
        for value in nums:
            for subtotal in range(target, value - 1, -1):
                reachable[subtotal] = reachable[subtotal] or reachable[subtotal - value]
        return reachable[target]
```

</details>

## 复杂度

时间 O(n·T)，额外空间 O(T)，T 为总和的一半。

## 自测

`[1,5,11,5]` 返回 `true`。`[1,2,5]` 返回 `false`，正序更新会重复用同一个数。
