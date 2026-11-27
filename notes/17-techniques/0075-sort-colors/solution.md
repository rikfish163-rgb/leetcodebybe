# 75. 颜色分类

[技巧](../../../README.md#17-技巧) · 中等 · [力扣原题](https://leetcode.cn/problems/sort-colors/) · [力扣官方题解](https://leetcode.cn/problems/sort-colors/solutions/437968/yan-se-fen-lei-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

原地排序只含 `0`、`1`、`2` 的数组，让相同颜色相邻。下面用一趟扫描做完。

## 第一步怎么想

1. 最直接的办法是先数三种颜色再覆盖数组。想一趟完成时，把 `0` 送到最左、`2` 送到最右，中间自然给 `1`。
2. 维护四段，已摆好的 `0`、已摆好的 `1`、还没看的元素、已摆好的 `2`。当前值为 `0`，与左侧边界交换，换来的最坏也只是已经检查过的 `1`，可向前走。遇 `2` 换右边时，换来的值还没看过。
3. 用 `[1,2,0]` 手算。看到中间的 `2` 就与末尾 `0` 换，当前位置现在需要继续处理 `0`。若先把扫描指针加一，会留下错误的 `[1,0,2]`。

## 本题用到的 Python

- `left` 是下个可以放 `0` 的位置，`right` 是下个可以放 `2` 的位置，`i` 负责巡检。
- 右边交换后的分支只有 `right -= 1`。重复处理 `i` 时未知区仍会变短，循环不会停住。

## 关键依据

与右侧交换后换来的值尚未检查，扫描下标要留在原位。

## 先写一小段

先只写遇 `2` 的交换分支，用 `[1,2,0]` 跟踪下标 `1`。交换后先让它留在原位，下一轮应读到换来的 `0`，再加入处理 `0` 的分支。

## Python 3 实现 · 荷兰国旗三段划分

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def sortColors(self, nums):
        left = i = 0
        right = len(nums) - 1
        while i <= right:
            if nums[i] == 0:
                nums[left], nums[i] = nums[i], nums[left]
                left += 1
                i += 1
            elif nums[i] == 2:
                nums[right], nums[i] = nums[i], nums[right]
                right -= 1
            else:
                i += 1
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`[1,2,0]` 变为 `[0,1,2]`，这组数据能检验与右侧交换后的新值。

## 相关题

- [215. 数组中的第 K 个最大元素](../../13-heap/0215-kth-largest-element-in-an-array/solution.md) · 在快速选择中用同样的三段划分维护枢轴区间
