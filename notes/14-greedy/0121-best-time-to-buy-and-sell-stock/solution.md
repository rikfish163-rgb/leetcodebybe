# 121. 买卖股票的最佳时机

[贪心算法](../../../README.md#14-贪心算法) · 简单 · [力扣原题](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock/) · [力扣官方题解](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock/solutions/136684/121-mai-mai-gu-piao-de-zui-jia-shi-ji-by-leetcode-/) · [我的体悟](my-notes.md)

## 题目在问什么

选一天买入、之后某天卖出，最多完成一笔交易。没有正收益时返回 `0`。

## 第一步怎么想

1. 先固定卖出日。价格 `[7,1,5,3,6,4]` 中，若在 `6` 卖，前面选哪天买最好？只看已经出现的最低价 `1`，其余买点都不会更好。
2. 扫到每天时，只带着此前的最低买价。计算今天卖拿到的收益，与历史最好比较，然后把今天纳入最低买价给下一天用。
3. 第一项只当买入候选，收益从零开始。全程下降时，每天算出来的差都不大于零，最后自然是零。

## 本题用到的 Python

- `best = max(best, price-lowest)` 保留历史最好收益，`lowest` 另存买入状态。
- 从下标 `1` 遍历，避免用 `prices[1:]` 额外复制切片。

## 关键依据

固定卖出日后，更早的日期里买价越低收益越大。

## 先写一小段

先只写更新最低价的一趟循环，确认读到价格 `6` 之前最低价为 `1`。再在最低买价更新之前加一行计算今天卖出的差价。

## Python 3 实现 · 扫过的最低买价

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def maxProfit(self, prices):
        lowest = prices[0]
        best = 0
        for i in range(1, len(prices)):
            price = prices[i]
            best = max(best, price - lowest)
            lowest = min(lowest, price)
        return best
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`[7,1,5,3,6,4]` 返回 `5`。全程下跌返回 `0`。
