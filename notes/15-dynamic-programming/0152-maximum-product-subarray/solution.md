# 152. 乘积最大子数组

[动态规划](../../../README.md#15-动态规划) · 中等 · [力扣原题](https://leetcode.cn/problems/maximum-product-subarray/) · [力扣官方题解](https://leetcode.cn/problems/maximum-product-subarray/solutions/250015/cheng-ji-zui-da-zi-shu-zu-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

求非空连续子数组的最大乘积。

## 第一步怎么想

1. 从第 53 题的问法出发，固定右端。可以用 `x` 单独开始，也可以让旧的一段乘 `x`。若 `x` 为负，旧段乘积越小，翻转后反而越大。
2. 用 `[-2,3,-4]` 跟踪。到 `3` 时以这里结尾的最大为 `3`、最小为 `-6`，再乘 `-4`，最小值变成最佳 `24`。因此必须同时保留两端的乘积。
3. 先计算三个候选 `x`、`x*旧最大`、`x*旧最小`，一次求出新最大和最小，同时用历史答案兜住已结束的好段。遇零时三个候选都为零，下一位置仍可从自身重新开始。

## 本题用到的 Python

- `candidates` 是从旧状态算出的三个整数，随后才修改 `high` 和 `low`。
- 以首个元素初始化来保证选了非空段，例如 `[-2]` 应返回 `-2`。

## 关键依据

负数会反转乘积的大小关系，最小积可能成为下一步最大积。

## 先写一小段

先把 `high=3,low=-6,x=-4` 固定下来，列出三个候选再更新最大、最小值。两者都由同一份旧值算出后，再放入循环。

## Python 3 实现 · 同时追踪最大积和最小积

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def maxProduct(self, nums):
        high = low = best = nums[0]
        for i in range(1, len(nums)):
            value = nums[i]
            candidates = (value, value * high, value * low)
            high = max(candidates)
            low = min(candidates)
            best = max(best, high)
        return best
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`[-2,3,-4]` 返回 `24`。`[-2,0,-1]` 返回 `0`。
