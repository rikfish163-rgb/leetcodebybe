# 70. 爬楼梯

[动态规划](../../../README.md#15-动态规划) · 简单 · [力扣原题](https://leetcode.cn/problems/climbing-stairs/) · [力扣官方题解](https://leetcode.cn/problems/climbing-stairs/solutions/286022/pa-lou-ti-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

每一步可以爬 `1` 或 `2` 层，共有多少种方式爬到第 `n` 层？不同顺序算不同走法。

## 第一步怎么想

1. 手列到第 `3` 层的走法 `111,12,21`。按最后一步分，结束于 `1` 的是从第 `2` 层接一步，结束于 `2` 的是从第 `1` 层接两步。
2. 令 `ways(i)` 表示到第 `i` 层的走法数。任一走法都恰好落在上述两类之一，所以 `ways(i)=ways(i-1)+ways(i-2)`。第 `0` 层有一种空走法，第 `1` 层只有一步走法。
3. 顺着层数填表能算出来。再看只会读前两层，用两个变量轮流保存即可。`i=2` 得 `2`，`i=3` 得 `3`。

## 本题用到的 Python

- `previous, current = current, previous + current` 先求出两个右值，再一起赋值。
- `range(2, n+1)` 从第 `2` 层开始。`n=1` 时不会进入循环。

## 关键依据

最后一步只能上一阶或两阶，两类走法互不重叠。

## 先写一小段

先用长度 `n+1` 的列表填到 `n=3`，按顺序得到 `1,1,2,3`。然后看看每项只读哪两项，把列表换成两个有明确含义的变量。

## Python 3 实现 · 滚动维护前两层方案数

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def climbStairs(self, n):
        previous, current = 1, 1
        for _ in range(2, n + 1):
            previous, current = current, previous + current
        return current
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`n=3` 返回 `3`，走法为 `1+1+1`、`1+2`、`2+1`。
