# 136. 只出现一次的数字

[技巧](../../../README.md#17-技巧) · 简单 · [力扣原题](https://leetcode.cn/problems/single-number/) · [力扣官方题解](https://leetcode.cn/problems/single-number/solutions/242211/zhi-chu-xian-yi-ci-de-shu-zi-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

每个数都出现两次，只有一个数出现一次。找出这个数，要求线性时间和常量额外空间。

## 第一步怎么想

1. 用 `[4,1,2,1,2]` 看。手工将两个 `1`、两个 `2` 划掉，余 `4`。频次表能划掉成对项，但要为不同值分配额外位置。
2. 找一个能自己抵消的运算。异或 `^` 满足同一数异或自己得 `0`，`0` 异或任何数都保留该数，而且可以换顺序、重新分组。
3. 因此不用先把相同值排在一起。一个变量从 `0` 开始，逐项异或，所有成对项可以在计算结果中视作抵消。

## 本题用到的 Python

- `answer ^= value` 等价于 `answer = answer ^ value`，`^` 是按位异或。
- Python 的乘方运算符是 `**`。例如 `2 ^ 2` 为 `0`，`2 ** 2` 为 `4`。

## 关键依据

异或可交换和结合，`x ^ x = 0` 且 `x ^ 0 = x`。

## 先写一小段

先在 Python 里分别算 `1^1` 与 `0^4`，再用循环把 `[4,1,2,1,2]` 每次得到的异或值打印出来，确认最后只剩 `4`。

## Python 3 实现 · 用异或抵消成对值

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def singleNumber(self, nums):
        answer = 0
        for value in nums:
            answer ^= value
        return answer
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`[4,1,2,1,2]` 返回 `4`，打乱顺序结果也一样。
