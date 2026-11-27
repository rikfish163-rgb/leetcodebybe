# 11. 盛最多水的容器

[双指针](../../../README.md#02-双指针) · 中等 · [力扣原题](https://leetcode.cn/problems/container-with-most-water/) · [力扣官方题解](https://leetcode.cn/problems/container-with-most-water/solutions/207215/sheng-zui-duo-shui-de-rong-qi-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

从一列高度中选两条竖线与底边组成容器，返回最大面积。面积等于两线距离乘较矮高度。

## 第一步怎么想

1. 先写面积公式 `宽 × min(左高, 右高)`。暴力枚举所有左右端点能算出答案。想少试一组时，问「这个端点还可能组成更大的容器吗」。
2. 用 `[1,3,4,2]` 手算。最外面两条的面积为 `3×1=3`。如果留下高度 `1` 的左端、只移动右端，宽度变小且高度最多仍为 `1`，所以这样的组合可以全部排除。
3. 删掉较矮端后只剩中间区间待处理。每轮先用当前两端更新 `best`，再移动较矮一侧，直到两个指针相遇。

## 本题用到的 Python

- `left` 和 `right` 存的是下标，所以 `right-left` 才是宽度，`height[left]` 才是高度。
- `while left < right` 保证每一轮都有两个不同位置。

## 关键依据

固定较矮边并缩小宽度，高度上限仍是这条边，面积无法变得更大。

## 先写一小段

先写出一轮的面积计算。给 `[1,3,4,2]` 指定 `left=0,right=3`，结果应是 `3`，下一步应把左指针加一。确认后再放入循环。

## Python 3 实现 · 从两端收缩

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def maxArea(self, height):
        left, right = 0, len(height) - 1
        best = 0
        while left < right:
            area = (right - left) * min(height[left], height[right])
            best = max(best, area)
            if height[left] <= height[right]:
                left += 1
            else:
                right -= 1
        return best
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`[4,3,2,1,4]` 返回 `16`。两端等高时，移动任意一侧都可以。
