# 42. 接雨水

[双指针](../../../README.md#02-双指针) · 困难 · [力扣原题](https://leetcode.cn/problems/trapping-rain-water/) · [力扣官方题解](https://leetcode.cn/problems/trapping-rain-water/solutions/692342/jie-yu-shui-by-leetcode-solution-tuvc/) · [我的体悟](my-notes.md)

## 题目在问什么

每个位置有一根宽度为 1 的柱子，求下雨后柱子之间能存多少水。

## 第一步怎么想

1. 先只算一格。`[3,0,2]` 中间两边的挡板分别高 `3` 和 `2`，水会从较矮的 `2` 溢出，中间能存 `2-0=2`。逐格重复找两侧最高值可以做对，扫描会重复很多次。
2. 先想到前缀和后缀的最高值也行。再问能否边走边结算。对 `[3,0,2]`，从两端已知左侧有高 `3` 的墙，右侧当前最高只有 `2`。右端这格的水位现在就能确定为 `2`，因为左边已找到更高的挡板，内侧再出现高柱也只会增加这格的左侧最高值。
3. 维护 `left_max` 和 `right_max`，每轮先更新已看到的最高值，再结算较小一侧。例子中右端先结算为 `0`，右指针到中间后结算 `2`。

## 本题用到的 Python

- 最高值与指针是两个不同状态。遇低柱时指针照样前进，最高值用 `max` 保留旧值。
- 每轮先把当前柱纳入本侧最高值，计算差时不会有负数。

## 关键依据

已知另一侧至少有同样高的挡板时，该位置的水位由较小一侧的最高值确定。

## 先写一小段

先给一个位置手动提供 `left_max=3`、`right_max=2` 和高度 `0`，写出存水量 `2`。再练习用两条指针更新最高值并选择本轮结算哪一格。

## Python 3 实现 · 双指针维护两侧最高高度

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def trap(self, height):
        left, right = 0, len(height) - 1
        left_max = right_max = 0
        water = 0
        while left <= right:
            left_max = max(left_max, height[left])
            right_max = max(right_max, height[right])
            if left_max <= right_max:
                water += left_max - height[left]
                left += 1
            else:
                water += right_max - height[right]
                right -= 1
        return water
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`[4,2,0,3,2,5]` 返回 `9`。手算高度为零的位置能存 `4`。

## 相关题

- [11. 盛最多水的容器](../0011-container-with-most-water/solution.md) · 对比两个双指针题丢弃一侧的依据
- [84. 柱状图中最大的矩形](../../12-stack/0084-largest-rectangle-in-histogram/solution.md) · 对比柱高如何限制可用的宽度
