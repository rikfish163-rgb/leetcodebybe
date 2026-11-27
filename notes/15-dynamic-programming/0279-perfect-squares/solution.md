# 279. 完全平方数

[动态规划](../../../README.md#15-动态规划) · 中等 · [力扣原题](https://leetcode.cn/problems/perfect-squares/) · [力扣官方题解](https://leetcode.cn/problems/perfect-squares/solutions/822940/wan-quan-ping-fang-shu-by-leetcode-solut-t99c/) · [我的体悟](my-notes.md)

## 题目在问什么

用完全平方数相加得到 `n`，求最少需要几项。相同的平方数可以重复取。

## 第一步怎么想

1. 试算 `12`，先挑最大的 `9`，余 `3` 只能用三个 `1`，一共四项。但 `4+4+4` 只需三项，所以末项应该逐种尝试。
2. 若最后一项选 `4`，前面的问题就变成「凑 `8` 最少几项」。假如已算过凑 `8` 需要两项，总数就是三。最后一项也可能是 `1`、`9`，从所有合法选择取最小。
3. 令 `dp[total]` 为恰好凑到 `total` 的最少项数。先让 `dp[0]=0`，从小到大填，每次只读 `total-square` 的旧答案。

## 本题用到的 Python

- 用 `root * root` 计算平方，随着 `root` 增加，超过当前总数就停。
- 未更新值用 `n+1`，因为凑 `n` 始终能用至多 `n` 个 `1`。

## 关键依据

任一最少项分解去掉最后一项后，剩下的也是相应余额的最少项分解。

## 先写一小段

先手动填 `dp[0]` 到 `dp[5]`。确认 `dp[4]` 既能试 `1` 也能试 `4`，再将候选平方数放进一层循环。

## Python 3 实现 · 枚举分解里的最后一个平方数

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def numSquares(self, n):
        dp = [n + 1] * (n + 1)
        dp[0] = 0
        for total in range(1, n + 1):
            root = 1
            while root * root <= total:
                square = root * root
                dp[total] = min(dp[total], dp[total - square] + 1)
                root += 1
        return dp[n]
```

</details>

## 复杂度

时间 O(n√n)，额外空间 O(n)。

## 自测

`12` 返回 `3`，而 `13` 返回 `2`。
