# 53. 最大子数组和

[普通数组](../../../README.md#05-普通数组) · 中等 · [力扣原题](https://leetcode.cn/problems/maximum-subarray/) · [力扣官方题解](https://leetcode.cn/problems/maximum-subarray/solutions/228009/zui-da-zi-xu-he-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

找出和最大的非空连续子数组，返回它的和。

## 第一步怎么想

1. 先固定子数组右端。处理新值 `3` 时，答案若恰好在这里结束，只有从 `3` 单独开始，或把 `3` 接到昨天结束的某一段上。
2. 所有旧段接上同一个 `3`，原来最大的那段仍然最大。用 `[-2,3,-1,4]` 试一遍，以每个位置结尾的最大和依次是 `-2,3,2,6`。前一步亏损时重新开始更划算。
3. 需要两个变量。`ending` 只管当前结尾，`best` 可以记住早已结束的最好段。试试 `[5,-8]`，最后的 `ending` 为 `-3`，答案仍为 `5`。

## 本题用到的 Python

- `ending = max(x, ending+x)` 右边先用旧 `ending` 计算，然后才赋值。
- 用首元素初始化，循环从下标 `1` 起步。这样全负数时也会选一个非空段。

## 关键依据

以当前位置结尾的最优段要么从这里开始，要么接上以前一位置结尾的最优段。

## 先写一小段

先写只打印 `ending` 的一趟循环。`[-2,3,-1,4]` 应得到 `-2,3,2,6`。能解释每项表示哪一段后，再加变量保留历史最优。

## Python 3 实现 · 以当前位置结尾的最大和

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def maxSubArray(self, nums):
        ending = best = nums[0]
        for i in range(1, len(nums)):
            x = nums[i]
            ending = max(x, ending + x)
            best = max(best, ending)
        return best
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`[-3,-1,-2]` 返回 `-1`，初始答案不能取 `0`。

## 相关题

- [152. 乘积最大子数组](../../15-dynamic-programming/0152-maximum-product-subarray/solution.md) · 加法只保留最大状态，乘法还需保留最小状态
