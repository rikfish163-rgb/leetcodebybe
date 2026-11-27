# 35. 搜索插入位置

[二分查找](../../../README.md#11-二分查找) · 简单 · [力扣原题](https://leetcode.cn/problems/search-insert-position/) · [力扣官方题解](https://leetcode.cn/problems/search-insert-position/solutions/333632/sou-suo-cha-ru-wei-zhi-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

在升序数组中找目标值的下标，找不到时返回保持有序的插入位置。

## 第一步怎么想

1. 在 `[1,3,5,6]` 插入 `2`，答案在第一个 `>=2` 的位置，即下标 `1`。目标已存在时，第一个 `>=target` 也刚好是目标位置。这统一了两种情况。
2. 问 `nums[mid] < target` 是否成立。若是，中点及左边都不能作为答案，左界移动到 `mid+1`。否则中点可能就是答案，还需要检查它左边，把右界收至 `mid`。
3. 从 `left=0,right=n` 开始，最后两界相等的位置就是答案。手算查 `7`，最终结果可为 `n`，这是插到末尾的合法位置。

## 本题用到的 Python

- 这里检查 `left < right`，`mid` 永远小于排除的右界，初始右界可以是 `len(nums)`。
- `// 2` 得到整数下标，`/ 2` 得到浮点数，无法直接用作列表下标。

## 关键依据

已排除的左侧位置都小于目标，答案可等于数组长度。

## 先写一小段

先在纸上写 `[left,right)=[0,4)`，给 `[1,3,5,6]` 查 `2`。将「中点小就缩左，否则缩右」写成两个分支，再用循环复算同一组边界变化。

## Python 3 实现 · 二分找第一个不小于目标的位置

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def searchInsert(self, nums, target):
        left, right = 0, len(nums)
        while left < right:
            mid = (left + right) // 2
            if nums[mid] < target:
                left = mid + 1
            else:
                right = mid
        return left
```

</details>

## 复杂度

时间 O(log n)，额外空间 O(1)。

## 自测

`[1,3,5,6]` 查 `2` 返回 `1`，查 `7` 返回 `4`。

## 相关题

- [34. 在排序数组中查找元素的第一个和最后一个位置](../0034-find-first-and-last-position-of-element-in-sorted-array/solution.md) · 为查找区间补上第二个二分边界
- [300. 最长递增子序列](../../15-dynamic-programming/0300-longest-increasing-subsequence/solution.md) · 把二分边界用于替换最小结尾
