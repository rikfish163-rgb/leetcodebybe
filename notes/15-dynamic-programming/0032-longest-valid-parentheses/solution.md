# 32. 最长有效括号

[动态规划](../../../README.md#15-动态规划) · 困难 · [力扣原题](https://leetcode.cn/problems/longest-valid-parentheses/) · [力扣官方题解](https://leetcode.cn/problems/longest-valid-parentheses/solutions/314683/zui-chang-you-xiao-gua-hao-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

求只含圆括号字符串中最长合法连续片段的长度。

## 第一步怎么想

1. 从末位想起。合法片段一定以 `)` 结束。对 `"()(())"` 的最后一个右括号，它左边紧邻着已合法的 `"()"`。要找到能与当前 `)` 配对的 `(`，应整体跳过这段。
2. 定义 `dp[i]` 为「恰好在下标 `i` 结束的合法片段长度」。在末位 `i=5`，前一格的 `dp[4]=2`，跳到 `j=5-2-1=2`，那里有 `(`，包成 `"(())"` 长度 `4`。
3. `j` 之前还有以 `j-1` 结尾的 `"()"`，也可接上，所以总长为 `2+2+2=6`。若 `j` 越界或不是 `(`，当前 `dp[i]` 保持零。全局最长从各结尾取最大。

## 本题用到的 Python

- 从 `i=1` 开始，`dp[i-1]` 才总是有效。`j=0` 时左边没字符，附加长度为 `0`。
- `if j >= 0 and s[j] == "("` 先做范围检查，防止 `s[-1]` 绕到结尾。

## 关键依据

有效串以 `)` 结尾，新配对可包住紧邻有效段，同时与配对左边的有效段拼接。

## 先写一小段

先画出 `"()(())"` 的下标，在末尾手动计算 `j` 并取到左边 `dp[j-1]`。把这三项写出来并得出 `6` 后，再用循环处理每个 `)`。

## Python 3 实现 · 记录以当前位置结尾的有效括号长度

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def longestValidParentheses(self, s):
        dp = [0] * len(s)
        best = 0
        for i in range(1, len(s)):
            if s[i] == ")":
                j = i - dp[i - 1] - 1
                if j >= 0 and s[j] == "(":
                    before = dp[j - 1] if j > 0 else 0
                    dp[i] = before + 2 + dp[i - 1]
                    best = max(best, dp[i])
        return best
```

</details>

## 复杂度

时间 O(n)，额外空间 O(n)。

## 自测

`"()(())"` 返回 `6`，可以检验是否接上左边的 `()`。
