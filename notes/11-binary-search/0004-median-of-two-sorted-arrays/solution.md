# 4. 寻找两个正序数组的中位数

[二分查找](../../../README.md#11-二分查找) · 困难 · [力扣原题](https://leetcode.cn/problems/median-of-two-sorted-arrays/) · [力扣官方题解](https://leetcode.cn/problems/median-of-two-sorted-arrays/solutions/258842/xun-zhao-liang-ge-you-xu-shu-zu-de-zhong-wei-s-114/) · [我的体悟](my-notes.md)

## 题目在问什么

给定两个分别有序的数组，求它们合在一起的中位数。题目要求对数时间，至少一个数组非空。

## 第一步怎么想

1. 先在纸上合并 `[1,3]` 与 `[2,4]` 成 `[1,2 | 3,4]`。中位数只需分界线旁的值。目标变成让两个数组各切一刀，合起来的左半恰好有一半的元素，而且左半都不大于右半。
2. 在 A 切出 `i` 个，B 就必须切出 `half-i` 个。先试 A 左边留 `0` 个，B 左边留 `2` 个。这时 B 左端最大值 `4` 大于 A 右侧最小值 `1`，说明 A 左边留少了，应增大 `i`。
3. 反过来若 `A左 > B右`，就缩小 `i`。两侧交界比较成立时，找到正确分割。若总长为奇数，让左边多一项，答案就是左半最大值。偶数取左半最大和右半最小的平均。
4. 二分较短数组切点 `0…m`。它切到两端时，另一个数组的切点仍有效。拿 `[]` 与 `[1,2]` 手算，A 两侧都空，真正的边界值都来自 B。

## 本题用到的 Python

- 把 `i` 定义为切到左边的项数，所以左边最后一项下标 `i-1`，右边第一项下标 `i`。
- 当某侧为空，用 `-inf` 作左边最大值、`inf` 作右边最小值。这样交界比较可以沿用同一公式。

## 关键依据

交界满足条件时，合并后左半所有值都不大于右半。空的一侧可以用正负无穷处理。

## 先写一小段

先写一个切点 `i` 算出 `j`，并打印四个交界值。对 `[1,3]` 和 `[2,4]`，试 `i=0` 和 `i=1`，判断哪一次需要移动并朝哪个方向。

## Python 3 实现 · 二分较短数组的切分点

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def findMedianSortedArrays(self, nums1, nums2):
        if len(nums1) > len(nums2):
            nums1, nums2 = nums2, nums1
        m, n = len(nums1), len(nums2)
        half = (m + n + 1) // 2
        left, right = 0, m
        while left <= right:
            i = (left + right) // 2
            j = half - i
            a_left = nums1[i - 1] if i > 0 else float("-inf")
            a_right = nums1[i] if i < m else float("inf")
            b_left = nums2[j - 1] if j > 0 else float("-inf")
            b_right = nums2[j] if j < n else float("inf")

            if a_left > b_right:
                right = i - 1
            elif b_left > a_right:
                left = i + 1
            else:
                left_max = max(a_left, b_left)
                if (m + n) % 2 == 1:
                    return left_max
                right_min = min(a_right, b_right)
                return (left_max + right_min) / 2
```

</details>

## 复杂度

时间 O(log(min(m,n)+1)+1)，额外空间 O(1)。

## 自测

`[]` 与 `[1,2]` 的中位数为 `1.5`，验证边界切点与偶数长度。
