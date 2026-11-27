# 238. 除自身以外数组的乘积

[普通数组](../../../README.md#05-普通数组) · 中等 · [力扣原题](https://leetcode.cn/problems/product-of-array-except-self/) · [力扣官方题解](https://leetcode.cn/problems/product-of-array-except-self/solutions/272369/chu-zi-shen-yi-wai-shu-zu-de-cheng-ji-by-leetcode-/) · [我的体悟](my-notes.md)

## 题目在问什么

对每个下标，返回其他所有元素的乘积。要求线性时间，不能用除法。

## 第一步怎么想

1. 用 `[1,2,0,4]` 手算下标 `2`，答案来自左边 `1×2` 与右边 `4`，得到 `8`。两个方向的积恰好跳过当前位置，也能自然处理零。
2. 从左向右时记一个滚动积，先写入结果再乘当前元素。这趟会得到 `[1,1,2,0]`。第一个位置左边没有数，空乘积按 `1` 处理。
3. 从右向左做同样的事。先用当前的右侧积乘结果，再把当前元素乘进右侧积。若交换这两个操作，就会把当前位置也乘进去。

## 本题用到的 Python

- `[1] * n` 建一个 n 项列表。整数不可变，给 `answer[i]` 赋新值只改一个位置。
- `range(n-1, -1, -1)` 依次访问 `n-1` 到 `0`。第二个参数是排除的终点。

## 关键依据

同一位置的左右两段恰好覆盖所有其他元素。

## 先写一小段

先只跑从左到右的循环，给 `[1,2,0,4]` 写出 `[1,1,2,0]`。成功后再倒着补右侧的积，检查先写结果还是先乘当前值。

## Python 3 实现 · 前缀积和后缀积

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def productExceptSelf(self, nums):
        n = len(nums)
        answer = [1] * n
        prefix = 1
        for i in range(n):
            answer[i] = prefix
            prefix *= nums[i]

        suffix = 1
        for i in range(n - 1, -1, -1):
            answer[i] *= suffix
            suffix *= nums[i]
        return answer
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)，另计输出。

## 自测

`[1,2,0,4]` 返回 `[0,0,8,0]`。两个零时结果全零。
