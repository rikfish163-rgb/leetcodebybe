# 1. 两数之和

[哈希](../../../README.md#01-哈希) · 简单 · [力扣原题](https://leetcode.cn/problems/two-sum/) · [力扣官方题解](https://leetcode.cn/problems/two-sum/solutions/434597/liang-shu-zhi-he-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

给定整数列表和目标和，返回相加等于目标的两个元素的下标。每个位置最多用一次，题目保证有解。

## 第一步怎么想

1. 先像手算一样找。`nums=[2,7,11]`、`target=9`，拿着 `2` 就问后面有没有 `7`。把每个数都这样试一遍，可以用两层循环。内层反复做的事是「找某个值在哪儿」。
2. 把问题反过来问。扫到 `7` 时，我需要的是 `9-7=2`，如果刚才已经记下 `2` 在下标 `0`，就能直接写出 `[0,1]`。因此需要记的是「见过的值 → 下标」。
3. 写每轮循环时先问「过去有没有补数」，再记当前数。用 `[3,3]` 手算，第一轮查不到 `3` 才记下标 `0`，第二轮才能返回两个不同下标。

## 本题用到的 Python

- `for i, x in enumerate(nums)` 每轮同时取下标 `i` 和数值 `x`，下标从 `0` 开始。
- `need in seen` 查的是字典的键。下标 `0` 是有效答案，所以别用 `if seen.get(need)` 判断是否存在。

## 关键依据

查表时只有更早的元素，两个下标一定不同。

## 先写一小段

先固定 `seen={2:0}`、`x=7`、`target=9`，写出补数、查表、组装下标这三行，得到 `[0,1]`。再把固定的 `x` 换成循环里每轮读到的值。

## Python 3 实现 · 哈希表查补数

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def twoSum(self, nums, target):
        seen = {}
        for i, x in enumerate(nums):
            need = target - x
            if need in seen:
                return [seen[need], i]
            seen[x] = i
```

</details>

## 复杂度

平均时间 O(n)，额外空间 O(n)。

## 自测

`nums=[3,3]`、`target=6` 应返回 `[0,1]`。在第一轮先插入再查会得到什么？

## 相关题

- [560. 和为 K 的子数组](../../04-substring/0560-subarray-sum-equals-k/solution.md) · 查一个补数 → 查此前前缀和的频次
