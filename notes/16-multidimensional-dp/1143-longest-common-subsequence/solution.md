# 1143. 最长公共子序列

[多维动态规划](../../../README.md#16-多维动态规划) · 中等 · [力扣原题](https://leetcode.cn/problems/longest-common-subsequence/) · [力扣官方题解](https://leetcode.cn/problems/longest-common-subsequence/solutions/696763/zui-chang-gong-gong-zi-xu-lie-by-leetcod-y7u0/) · [我的体悟](my-notes.md)

## 题目在问什么

给定两个字符串，求最长公共子序列的长度。子序列可跳过字符，所选字符的顺序保留。

## 第一步怎么想

1. 从两个字符串的末位比较。`"abc"` 与 `"ac"` 的末位同为 `c`，可在 `"ab"` 与 `"a"` 的最好匹配后加一个 `c`。若末位不同，不能用这两个字符配成同一项，至少要舍掉一边的末位。
2. 用 `dp[i][j]` 表示两个长度分别为 `i`、`j` 的前缀能匹配多少。末位相同取左上角加一；末位不同，分别试去掉第一串末位和第二串末位，取上方与左方较大值。任一前缀为空，答案都是零。
3. 一行只读取自身的左方和上一行，用 `current` 与 `previous` 两行保存。跟踪 `"abc"`、`"ac"` 的最后一格，应从 `1` 加到 `2`。

## 本题用到的 Python

- `enumerate(text2, start=1)` 的下标 `j` 同时是前缀长度，`current[0]` 留给空前缀。
- 交换两个字符串不改变答案，让较短串作列，可以少用内存。

## 关键依据

相等的末位可纳入一个最优解。末位不等时至少有一个末位不参与匹配。

## 先写一小段

先画包含空前缀的两行表，算 `"a"` 分别与 `""`、`"a"`、`"ac"` 的结果 `0,1,1`。把其中比较末位的动作写成一次循环。

## Python 3 实现 · 比较前缀的最后一个字符

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def longestCommonSubsequence(self, text1, text2):
        if len(text1) < len(text2):
            text1, text2 = text2, text1
        previous = [0] * (len(text2) + 1)
        for char1 in text1:
            current = [0] * (len(text2) + 1)
            for j, char2 in enumerate(text2, start=1):
                if char1 == char2:
                    current[j] = previous[j - 1] + 1
                else:
                    current[j] = max(previous[j], current[j - 1])
            previous = current
        return previous[-1]
```

</details>

## 复杂度

时间 O(mn)，两行滚动额外空间 O(min(m,n))。

## 自测

`"abcde"` 和 `"ace"` 返回 `3`，子序列可以跳过字符。

## 相关题

- [72. 编辑距离](../0072-edit-distance/solution.md) · 对比字符串前缀 DP 中相同和不同末位的转移
