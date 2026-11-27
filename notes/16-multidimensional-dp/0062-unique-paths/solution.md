# 62. 不同路径

[多维动态规划](../../../README.md#16-多维动态规划) · 中等 · [力扣原题](https://leetcode.cn/problems/unique-paths/) · [力扣官方题解](https://leetcode.cn/problems/unique-paths/solutions/514311/bu-tong-lu-jing-by-leetcode-solution-hzjf/) · [我的体悟](my-notes.md)

## 题目在问什么

在 `m×n` 网格从左上走到右下，每次只能向右或向下，求不同走法的总数。

## 第一步怎么想

1. 画一个 `2×3` 网格。第一行每格只能一直向右到达，方案都是 `1`。第二行中间那格能从上方或左边来，两种来源各一条，所以为 `2`。
2. 把这句写成状态，`ways[r][c]` 表示到达该格的走法数，等于上方和左侧的答案之和。第二行末格就是上方的 `1` 加左边的 `2`，结果为 `3`。
3. 可先实现二维表。压成一行时，从左到右更新，`dp[col]` 还是上一行的值，`dp[col-1]` 已经是当前行的值。第一列保持 `1`。

## 本题用到的 Python

- `[1] * n` 初始化第一行。`m,n` 对调时相当于把所有右移和下移互换，路径数相同，可以让较短边做列。
- `dp[col] += dp[col-1]` 原地结合两个方向，顺序必须从左到右。

## 关键依据

最后一步只能向右或向下，两个来源互不重合。

## 先写一小段

先把 `[1,1,1]` 当第一行，只写更新第二行的循环。结果应是 `[1,2,3]`，再用外层循环重复更新剩余行。

## Python 3 实现 · 网格路径计数

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def uniquePaths(self, m, n):
        if n > m:
            m, n = n, m
        dp = [1] * n
        for _ in range(1, m):
            for col in range(1, n):
                dp[col] += dp[col - 1]
        return dp[-1]
```

</details>

## 复杂度

时间 O(mn)，额外空间 O(n)，令较短边作列可降到 O(min(m,n))。

## 自测

`m=3,n=2` 返回 `3`，只有一行时返回 `1`。

## 相关题

- [64. 最小路径和](../0064-minimum-path-sum/solution.md) · 坐标转移相同，将求和改为取最小值并累加代价
