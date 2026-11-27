# 33. 搜索旋转排序数组

[二分查找](../../../README.md#11-二分查找) · 中等 · [力扣原题](https://leetcode.cn/problems/search-in-rotated-sorted-array/) · [力扣官方题解](https://leetcode.cn/problems/search-in-rotated-sorted-array/solutions/220083/sou-suo-xuan-zhuan-pai-xu-shu-zu-by-leetcode-solut/) · [我的体悟](my-notes.md)

## 题目在问什么

在由互异升序元素旋转得到的数组中，找目标的下标。没有则返回 `-1`，要求对数时间。

## 第一步怎么想

1. 看 `[4,5,6,7,0,1,2]`。整体失去单调性，但中点 `7` 左边的 `[4,5,6,7]` 有序。因为整段最多一个断点，至少一半有序。
2. 判断目标是否在那个有序半段的值域里。查 `0`，它不在 `[4,7)`，只需搜右半。若左边有断点，就对称检查右边的有序半段。
3. 每次先检查中点是否命中，再判断哪半边有序，最后按值域选择哪边继续。手算只剩一个候选时，没命中就让区间变空。

## 本题用到的 Python

- `nums[left] <= nums[mid]` 表示左半有序，等号覆盖左界恰好是中点的情况。
- 已单独检查中点，左侧值域用 `<= target < nums[mid]`，右侧用 `nums[mid] < target <= ...`。

## 关键依据

元素互异的旋转数组只有一个断点，任意一轮至少一半有序。

## 先写一小段

先只给 `[4,5,6,7,0,1,2]` 手动选一次中点，写判断左半有序的那一行，再判断 `0` 在不在左半值域。把同样的问题用右半条件写一次。

## Python 3 实现 · 判断有序半段后排除

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def search(self, nums, target):
        left, right = 0, len(nums) - 1
        while left <= right:
            mid = (left + right) // 2
            if nums[mid] == target:
                return mid
            if nums[left] <= nums[mid]:
                if nums[left] <= target < nums[mid]:
                    right = mid - 1
                else:
                    left = mid + 1
            else:
                if nums[mid] < target <= nums[right]:
                    left = mid + 1
                else:
                    right = mid - 1
        return -1
```

</details>

## 复杂度

时间 O(log n)，额外空间 O(1)。

## 自测

`[4,5,6,7,0,1,2]` 查 `0` 返回 `4`，查 `3` 返回 `-1`。

## 相关题

- [153. 寻找旋转排序数组中的最小值](../0153-find-minimum-in-rotated-sorted-array/solution.md) · 同样依赖旋转数组的有序结构，区间收缩条件不同
