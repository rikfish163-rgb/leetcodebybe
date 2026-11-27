# 84. 柱状图中最大的矩形

[栈](../../../README.md#12-栈) · 困难 · [力扣原题](https://leetcode.cn/problems/largest-rectangle-in-histogram/) · [力扣官方题解](https://leetcode.cn/problems/largest-rectangle-in-histogram/solutions/266844/zhu-zhuang-tu-zhong-zui-da-de-ju-xing-by-leetcode-/) · [我的体悟](my-notes.md)

## 题目在问什么

柱宽均为 `1`，求在柱状图中能画出的最大矩形面积。

## 第一步怎么想

1. 选一根柱子当矩形高度，问能往两边延伸到哪里。`[2,1,5,6,2,3]` 中高度 `5` 可覆盖 `5,6` 两根，到相邻的 `1`、`2` 就被截断，面积 `10`。
2. 从左读柱子，等遇到第一个更矮的高度再结算。读到 `2` 时，先弹 `6` 算宽 `1`，再弹 `5`。后者左边剩下最近的 `1`，右边由正在读的 `2` 截断。两界本身不算，所以宽为 `right-left-1`。
3. 把尚未找到右边界的下标存在高度不降的栈中。末尾人为读一次高度 `0`，把高柱都结算。相同高度可以继续留栈，最终最靠左的那根会算出完整宽度。

## 本题用到的 Python

- 弹出 `idx` 后再读新栈顶确定左界。栈空时取 `-1`，表示数组左边的虚拟边界。
- 用额外的一轮模拟 `0`，不必修改输入列表。

## 关键依据

被弹出的柱子向右已被当前较矮柱截断。若保留相等高度，最靠左的同高柱最终负责计算整段宽度。

## 先写一小段

先写一次「弹栈后计算宽度」。在柱子 `6` 被高度 `2` 截断时宽度为 `1`，下一根 `5` 应计算到宽度 `2`。再加入遍历和末尾结算。

## Python 3 实现 · 单调栈找柱子的可延伸宽度

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def largestRectangleArea(self, heights):
        stack = []
        best = 0
        for right in range(len(heights) + 1):
            current = heights[right] if right < len(heights) else 0
            while stack and heights[stack[-1]] > current:
                height = heights[stack.pop()]
                left = stack[-1] if stack else -1
                best = max(best, height * (right - left - 1))
            stack.append(right)
        return best
```

</details>

## 复杂度

时间 O(n)，额外空间 O(n)。

## 自测

`[2,1,5,6,2,3]` 返回 `10`，`[2,2]` 返回 `4`。
