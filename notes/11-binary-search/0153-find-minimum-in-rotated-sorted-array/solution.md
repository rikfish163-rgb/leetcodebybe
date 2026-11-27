# 153. 寻找旋转排序数组中的最小值

[二分查找](../../../README.md#11-二分查找) · 中等 · [力扣原题](https://leetcode.cn/problems/find-minimum-in-rotated-sorted-array/) · [力扣官方题解](https://leetcode.cn/problems/find-minimum-in-rotated-sorted-array/solutions/698479/xun-zhao-xuan-zhuan-pai-xu-shu-zu-zhong-5irwp/) · [我的体悟](my-notes.md)

## 题目在问什么

给定由互异升序元素旋转而来的非空数组，在对数时间内找最小值。

## 第一步怎么想

1. 把 `[3,4,5,1,2]` 想成较高的有序段接较低的有序段。中点 `5` 比右端 `2` 大，说明从 `5` 到右端中途跨过断点，最小值一定在中点之后。
2. 下一轮只剩 `[1,2]`。中点 `1` 比右端 `2` 小，当前中点也可能是最小值。把右界收到中点，保留它。
3. 保持闭区间始终含有最小值。只要两界未相遇，就比较中点与右端。相遇时该下标就是答案。用未旋转的 `[1,2,3]` 验证会一路收右界。

## 本题用到的 Python

- `left < right` 时 `mid < right`。元素互异，所以比较只需处理大于与小于。
- `right = mid` 保留中点，若误写减一，可能把最小值丢掉。

## 关键依据

在元素互异的前提下，中点比右端大意味着断点仍位于两者之间。

## 先写一小段

先写一轮中点与右端的比较。查 `[3,4,5,1,2]` 应丢掉 `[3,4,5]`，查 `[1,2]` 应留住 `1`。确认保留中点的一支后再循环。

## Python 3 实现 · 与右端值比较定位旋转点

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def findMin(self, nums):
        left, right = 0, len(nums) - 1
        while left < right:
            mid = (left + right) // 2
            if nums[mid] > nums[right]:
                left = mid + 1
            else:
                right = mid
        return nums[left]
```

</details>

## 复杂度

时间 O(log n)，额外空间 O(1)。

## 自测

`[3,4,5,1,2]` 返回 `1`，未旋转的 `[1,2,3]` 也返回 `1`。
