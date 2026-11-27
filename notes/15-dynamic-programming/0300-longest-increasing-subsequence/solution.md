# 300. 最长递增子序列

[动态规划](../../../README.md#15-动态规划) · 中等 · [力扣原题](https://leetcode.cn/problems/longest-increasing-subsequence/) · [力扣官方题解](https://leetcode.cn/problems/longest-increasing-subsequence/solutions/147667/zui-chang-shang-sheng-zi-xu-lie-by-leetcode-soluti/) · [我的体悟](my-notes.md)

## 题目在问什么

从原序列中按原顺序选若干项，求严格递增子序列的最大长度，选中的位置可以不连续。

## 第一步怎么想

1. 在 `[3,5,6,2,4]` 先看前缀 `3,5,6`，长度为 `1,2,3` 的最佳结尾分别是 `3,5,6`。来了 `2`，它不能接到前面较大的值后面，但能给长度 `1` 留一个更容易扩展的结尾。
2. 状态定义为 `tails[i]` 等于已扫描部分里，长度 `i+1` 的递增序列能有的最小结尾。读到 `2` 后变成 `[2,5,6]`，读到 `4` 后变 `[2,4,6]`。这些结尾来自不同的候选序列，最终只取列表长度。
3. 新值 `x` 能接在任何更小的结尾后面。找第一个 `>=x` 的位置替换，前一项若存在就严格更小，刚好能接出该长度。找不到这个位置就扩展一项。用重复值 `[7,7]` 检查长度不会增加。

## 本题用到的 Python

- `bisect_left(tails, x)` 返回首个 `>=x` 的位置。若返回 `len(tails)`，可以追加。
- 替换单个位置是常量操作。把值插入中间会改变长度，也会移动后续数据。

## 关键依据

相同长度下，末尾越小越容易被未来的元素延长。

## 先写一小段

先只实现 `tails` 的替换规则，用 `[3,5,6,2,4]` 打印每轮状态。看懂最终 `[2,4,6]` 的三个位置分别代表什么，再实现用二分找替换位置。

## Python 3 实现 · 维护各长度最小结尾

<details>
<summary>写过第一版后展开参考代码</summary>

```python
from bisect import bisect_left


class Solution:
    def lengthOfLIS(self, nums):
        tails = []
        for value in nums:
            pos = bisect_left(tails, value)
            if pos == len(tails):
                tails.append(value)
            else:
                tails[pos] = value
        return len(tails)
```

</details>

## 复杂度

时间 O(n log n)，额外空间 O(n)。

## 自测

`[0,1,0,3,2,3]` 返回 `4`，`[7,7,7]` 返回 `1`。
