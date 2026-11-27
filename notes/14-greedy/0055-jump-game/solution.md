# 55. 跳跃游戏

[贪心算法](../../../README.md#14-贪心算法) · 中等 · [力扣原题](https://leetcode.cn/problems/jump-game/) · [力扣官方题解](https://leetcode.cn/problems/jump-game/solutions/203549/tiao-yue-you-xi-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

从数组下标 `0` 出发，每格的数是从该格能跳的最大步数。判断能否到末尾。

## 第一步怎么想

1. 用 `[2,0,1,0]` 手算。第一格可以到 `1` 或 `2`。踩到 `1` 会停，但仍可以选择 `2`，进而跳到 `3`。因此不必提前选择具体落脚点。
2. 保存当前覆盖的最远下标。每个已可达位置都能任选不超过上限的距离，所以从起点到最远位置之间不会有缺口。遇到不在覆盖范围内的位置就失败。
3. 初始化最远为 `0`，扫描每格先检查它可达，再尝试延长范围。用 `[3,2,1,0,4]` 手算，覆盖一直停在下标 `3`。

## 本题用到的 Python

- `enumerate(nums)` 给 `i, steps`，本次最远落点是 `i+steps`。
- 一旦 `farthest >= len(nums)-1` 就找到合法方案，提前返回。

## 关键依据

每个位置允许在最大步长内选步数，从已可达位置跳出的覆盖区间没有空洞。

## 先写一小段

先只打印 `[2,0,1,0]` 每步的 `farthest`，应从 `2` 走到 `3`。然后找一组会走出覆盖的例子，例如 `[0,1]`，补上检查顺序。

## Python 3 实现 · 维护可达的最远下标

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def canJump(self, nums):
        farthest = 0
        for i, steps in enumerate(nums):
            if i > farthest:
                return False
            farthest = max(farthest, i + steps)
            if farthest >= len(nums) - 1:
                return True
        return False
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`[3,2,1,0,4]` 返回 `false`。`[0]` 已经在终点。

## 相关题

- [45. 跳跃游戏 II](../0045-jump-game-ii/solution.md) · 在可达边界上加一层跳数统计
