# 198. 打家劫舍

[动态规划](../../../README.md#15-动态规划) · 中等 · [力扣原题](https://leetcode.cn/problems/house-robber/) · [力扣官方题解](https://leetcode.cn/problems/house-robber/solutions/263856/da-jia-jie-she-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

相邻房屋不能同时选，求从一排房屋中能选出的最大金额总和。

## 第一步怎么想

1. 先想最后一间。以 `[2,7,9]` 为例，要么不选 `9`，用前两间的最优 `7`。要么选 `9` 并跳过相邻的 `7`，可以安全地加上第一间的 `2`，得 `11`。
2. 定义 `f(i)` 为前 `i` 间的最高金额。选择当前房屋的分支来自 `f(i-2)`，不选的来自 `f(i-1)`。这是按最后一步把所有解分成两组，再取更好的一组。
3. 每轮只需要前两个状态。两个变量起初都为零，在处理第一间时都表示没有房可选。计算本轮最大，再把旧状态顺移一位。

## 本题用到的 Python

- `two_back, one_back = one_back, current` 同时推进两个状态，右侧都是旧值或本轮已算出的值。
- 返回 `one_back`，它已处理完前缀所有房屋。

## 关键依据

选当前房屋时前一间不能选，否则前 i-1 间的选择全可保留。

## 先写一小段

先在纸上给 `[2,7,9]` 写前 `0,1,2,3` 间的最优值。用已有两项算第三项 `11` 后，再写更新旧状态的顺序。

## Python 3 实现 · 在偷与不偷之间取较大值

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def rob(self, nums):
        two_back = one_back = 0
        for money in nums:
            current = max(one_back, two_back + money)
            two_back, one_back = one_back, current
        return one_back
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`[2,7,9,3,1]` 返回 `12`，选择金额 `2,9,1`。
