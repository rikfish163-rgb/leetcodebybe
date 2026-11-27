# 31. 下一个排列

[技巧](../../../README.md#17-技巧) · 中等 · [力扣原题](https://leetcode.cn/problems/next-permutation/) · [力扣官方题解](https://leetcode.cn/problems/next-permutation/solutions/479151/xia-yi-ge-pai-lie-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

原地生成当前排列按字典序紧邻的下一个排列。当前已经最大时，改为最小排列。

## 第一步怎么想

1. 可以先把目标翻译成「让排列刚好变大一点」。左边越早改变，差距越大，所以从右往左找能变大的位置。如果后缀已经从大到小排，它自身已最大。
2. 用 `[1,3,2]` 手算，`[3,2]` 是非增后缀，能提高的第一个位置是 `1`。从后缀找比它大的最小数 `2`，交换得 `[2,3,1]`，再把后缀变到最小得到 `[2,1,3]`。
3. 先找最右的 `nums[i] < nums[i+1]`。从尾部扫找到首次大过 `nums[i]` 的位置并换。交换后尾段仍非增，原地反转即可。`[3,2,1]` 找不到这样的 `i`，直接翻全数组。

## 本题用到的 Python

- 用 `>=` 跳过非增后缀，包括相等项。找交换值时用 `<=` 跳过所有无法严格变大的值。
- 反转区间从 `i+1` 开始，只交换两端的元素，避免为切片创建额外列表。

## 关键依据

最长非增后缀本身已是最大排列，下一排列应只提升尽可能靠右的位置，再把后缀变成最小排列。

## 先写一小段

先找 `[1,3,2]` 的最长非增后缀，写一个只返回待提升下标的循环，应得到 `0`。然后分别练最后一个大于它的数和后缀反转。

## Python 3 实现 · 增大最右可变位置后恢复最小后缀

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def nextPermutation(self, nums):
        i = len(nums) - 2
        while i >= 0 and nums[i] >= nums[i + 1]:
            i -= 1
        if i >= 0:
            j = len(nums) - 1
            while nums[j] <= nums[i]:
                j -= 1
            nums[i], nums[j] = nums[j], nums[i]

        left, right = i + 1, len(nums) - 1
        while left < right:
            nums[left], nums[right] = nums[right], nums[left]
            left += 1
            right -= 1
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`[1,3,2]` 变为 `[2,1,3]`，`[3,2,1]` 回到 `[1,2,3]`。
