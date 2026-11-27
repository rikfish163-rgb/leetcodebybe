# 34. 在排序数组中查找元素的第一个和最后一个位置

[二分查找](../../../README.md#11-二分查找) · 中等 · [力扣原题](https://leetcode.cn/problems/find-first-and-last-position-of-element-in-sorted-array/) · [力扣官方题解](https://leetcode.cn/problems/find-first-and-last-position-of-element-in-sorted-array/solutions/504484/zai-pai-xu-shu-zu-zhong-cha-zhao-yuan-su-de-di-3-4/) · [我的体悟](my-notes.md)

## 题目在问什么

在非降序数组中返回目标值第一次、最后一次出现的下标。没有目标值时返回 `[-1,-1]`。

## 第一步怎么想

1. `[5,7,7,8,8,10]` 中两个 `8` 连在一起。普通二分命中某个 `8` 还不知道两端。先复用第 35 题的「找第一个 `>=8`」，得到下标 `3`。
2. 找右端可以把条件改成「找第一个 `>8`」，结果为 `5`，最后一个 `8` 就在前一格 `4`。两个搜索都只问分界线在哪里。
3. 用 `boundary(after_equal)` 分享循环。当 `after_equal=True` 时遇到相等也向右。先检查左端实在存在且为目标，再查右端，空列表也在这一步处理掉。

## 本题用到的 Python

- `first == len(nums) or ...` 先查界限，越界时后半句不会读取数组。
- 如果右边没有更大的值，第二次二分会返回 `len(nums)`，减一仍是合法的末尾下标。

## 关键依据

相同值在有序数组中连续，两个边界夹住所有命中值。

## 先写一小段

先只实现第一个 `>= target` 的边界。能找到第一个 `8` 后，把比较替换成会略过相等项的版本，核对两边分别为 `3` 和 `5`。

## Python 3 实现 · 二分两个不同的边界

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def searchRange(self, nums, target):
        def boundary(after_equal):
            left, right = 0, len(nums)
            while left < right:
                mid = (left + right) // 2
                if nums[mid] < target or (after_equal and nums[mid] == target):
                    left = mid + 1
                else:
                    right = mid
            return left

        first = boundary(False)
        if first == len(nums) or nums[first] != target:
            return [-1, -1]
        return [first, boundary(True) - 1]
```

</details>

## 复杂度

时间 O(log n)，额外空间 O(1)。

## 自测

`[5,7,7,8,8,10]` 查 `8` 返回 `[3,4]`，查 `6` 返回 `[-1,-1]`。
