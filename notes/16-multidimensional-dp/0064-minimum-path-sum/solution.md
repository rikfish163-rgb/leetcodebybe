# 64. 最小路径和

[多维动态规划](../../../README.md#16-多维动态规划) · 中等 · [力扣原题](https://leetcode.cn/problems/minimum-path-sum/) · [力扣官方题解](https://leetcode.cn/problems/minimum-path-sum/solutions/342122/zui-xiao-lu-jing-he-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

在带权网格中只向右或向下走，求从左上到右下经过的格子值最小总和。

## 第一步怎么想

1. 拿 `[[1,3],[2,1]]` 来看。到右下可从代价 `4` 的上格来，或从代价 `3` 的左格来，因此到右下的代价为 `min(4,3)+1=4`。
2. 令 `dp[r][c]` 表示到这格的最小和。给定最后一步，同一来源的其他更贵路径都不会改善下一格。计算顺序依赖上一行和本行左边，故可压成一行。
3. 以一维下标 `1` 对应网格第一列，`dp[0]` 永远是无穷大。初始只把 `dp[1]` 设为 `0`，它为左上格提供起点。第一格更新完以后，这个零会立刻被覆盖。

## 本题用到的 Python

- `enumerate(row, start=1)` 给 DP 使用的下标从 `1` 开始，`dp[c-1]` 总是合法。
- `float("inf")` 充当不可达方向的代价，和可达值取 `min` 时会被忽略。

## 关键依据

最后一步来自上方或左方，每个父状态只需要保存到那里为止的最低代价。

## 先写一小段

先写一个格子更新 `min(上方,左方)+当前值`。用 `[[1,3],[2,1]]` 写完首行 `[1,4]`，再看下一行循环怎样使用旧右格与新左格。

## Python 3 实现 · 网格上累加最小路径代价

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def minPathSum(self, grid):
        costs = [float("inf")] * (len(grid[0]) + 1)
        costs[1] = 0
        for row in grid:
            for c, value in enumerate(row, start=1):
                costs[c] = min(costs[c], costs[c - 1]) + value
        return costs[-1]
```

</details>

## 复杂度

时间 O(mn)，滚动数组额外空间 O(n)。

## 自测

`[[1,3,1],[1,5,1],[4,2,1]]` 返回 `7`。
