# 322. 零钱兑换

[动态规划](../../../README.md#15-动态规划) · 中等 · [力扣原题](https://leetcode.cn/problems/coin-change/) · [力扣官方题解](https://leetcode.cn/problems/coin-change/solutions/132979/322-ling-qian-dui-huan-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

给定不同面值的硬币，每种可用任意多枚。凑出指定金额的最少枚数是多少？凑不出返回 `-1`。

## 第一步怎么想

1. 用 `[1,3,4]` 凑 `6`。先取最大面值会得到 `4+1+1` 三枚，试 `3+3` 两枚更好。把「最后用哪种硬币」拆成多个选择。
2. 假设最后用面值 `c`，前面必须是金额 `total-c` 的最少枚数，再加一。因为 `c` 为正，余额总比当前金额小，可先求小金额。
3. 给每个金额留一个状态，除了 `0` 先全部标不可达。遍历所有面值更新本金额。用硬币 `[2]` 凑 `3` 跟踪，`dp[1]` 不可达，`dp[3]` 也应保留不可达。

## 本题用到的 Python

- `unreachable = amount+1` 大过任何可达答案，因为每枚硬币面值至少为 `1`。它加一仍比旧值更大，不会被 `min` 选中。
- `coin <= total` 时才读 `dp[total-coin]`，避免负下标访问到后面的元素。

## 关键依据

硬币面值是正数，减去最后一枚会落到已算过的更小金额。

## 先写一小段

先用 `[2]` 填金额 `0` 到 `3`。应只有 `0` 和 `2` 可达，用这个小表检验不可达标志是否会被错误更新。

## Python 3 实现 · 按金额递增做最少硬币数 DP

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def coinChange(self, coins, amount):
        unreachable = amount + 1
        dp = [unreachable] * (amount + 1)
        dp[0] = 0
        for total in range(1, amount + 1):
            for coin in coins:
                if coin <= total:
                    dp[total] = min(dp[total], dp[total - coin] + 1)
        return -1 if dp[amount] == unreachable else dp[amount]
```

</details>

## 复杂度

时间 O(A·c)，额外空间 O(A)，A 为金额、c 为硬币种数。

## 自测

硬币 `[1,3,4]` 凑 `6` 需要 `2` 枚，验证优先拿最大硬币会用 `3` 枚。

## 相关题

- [279. 完全平方数](../0279-perfect-squares/solution.md) · 把可用面值替换为平方数
- [416. 分割等和子集](../0416-partition-equal-subset-sum/solution.md) · 对比允许重复使用与每个元素只用一次
