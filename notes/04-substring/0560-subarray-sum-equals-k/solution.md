# 560. 和为 K 的子数组

[子串](../../../README.md#04-子串) · 中等 · [力扣原题](https://leetcode.cn/problems/subarray-sum-equals-k/) · [力扣官方题解](https://leetcode.cn/problems/subarray-sum-equals-k/solutions/238572/he-wei-kde-zi-shu-zu-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

计算整数数组中和等于 `k` 的非空连续子数组有多少个。数组里可以有负数和零。

## 第一步怎么想

1. 用 `[2,-1,2]`、`k=1` 手算，两个长度为 `2` 的子数组都合格。连加每个起点可以求出来。由于元素可为负，加元素可能使和变小，不能靠和的大小决定什么时候收缩窗口。
2. 想象在每个数之间记累计总和，得到 `0,2,1,3`。从某个边界开始到当前边界的和，就是两个累计值的差。因此扫到累计值 `3` 时，所求起点对应之前的累计值 `3-1=2`。
3. 同一个累计值可能来自多个起点，用字典数出现次数。先放入空前缀 `0`。每轮先查历史频次，再记录当前前缀，保证段至少有一个元素。

## 本题用到的 Python

- `freq.get(total-k, 0)` 在目标前缀没出现时给零，能直接累加进答案。
- `freq[total] = freq.get(total, 0) + 1` 保存的是次数。把它改成集合后，试试看 `[0,0]` 会少算哪一段。

## 关键依据

任意合法子数组对应一个更早的前缀和 `s-k`。频次保留了不同起点产生的相同前缀和。

## 先写一小段

只写更新总和与读取历史频次的循环。跟着 `[0,0]` 观察本轮新增的答案，第一轮加 `1`，第二轮加 `2`。再看把记录顺序颠倒会多算几次。

## Python 3 实现 · 前缀和计数

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def subarraySum(self, nums, k):
        freq = {0: 1}
        total = answer = 0
        for value in nums:
            total += value
            answer += freq.get(total - k, 0)
            freq[total] = freq.get(total, 0) + 1
        return answer
```

</details>

## 复杂度

平均时间 O(n)，额外空间 O(n)。

## 自测

`[0,0]`、`k=0` 返回 `3`。先写入当前前缀会把空子数组算进去。

## 相关题

- [437. 路径总和 III](../../08-binary-tree/0437-path-sum-iii/solution.md) · 把数组前缀和扩展到树，并限制频次表的作用范围
