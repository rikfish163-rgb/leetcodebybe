# 139. 单词拆分

[动态规划](../../../README.md#15-动态规划) · 中等 · [力扣原题](https://leetcode.cn/problems/word-break/) · [力扣官方题解](https://leetcode.cn/problems/word-break/solutions/302471/dan-ci-chai-fen-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

判断字符串能否由字典里的一个或多个单词拼接而成。字典词可以重复使用。

## 第一步怎么想

1. 对 `"leetcode"`，字典里若有 `leet` 和 `code`，就从位置 `0` 用 `leet` 走到位置 `4`，再用 `code` 走到 `8`。每一个切词边界就像一站，只从已经走得到的站出发。
2. 用 `dp[i]` 表示「前 `i` 个字符已经能切成完整单词」。从 `dp[0]=True` 开始。若 `dp[i]` 为真，尝试字典里的词，匹配到的每个结尾都记可达。像 `s="cars"` 配 `["car","ca","rs"]`，先选 `car` 走不通，`ca` 到 `rs` 这条路仍要保留。
3. 先扫位置，跳过不可达点。在可达点枚举词，命中就设下一站为真。最后检查能否走到 `len(s)`。

## 本题用到的 Python

- `s.startswith(word, i)` 从下标 `i` 检查，不用先切一段副本。
- `dp` 共有 `n+1` 个状态，包含空前缀和整个字符串。位置编号也表示前缀长度。

## 关键依据

可达位置已经由若干完整词拼成，只能在这些位置开始下一个词。

## 先写一小段

先只写 `s.startswith("leet", 0)` 成功后将 `reachable[4]` 标真。再从 `4` 继续试 `"code"`，把两个动作推广到所有可达位置和词。

## Python 3 实现 · 用可达前缀判断能否切词

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def wordBreak(self, s, wordDict):
        n = len(s)
        reachable = [False] * (n + 1)
        reachable[0] = True
        for i in range(n):
            if not reachable[i]:
                continue
            for word in wordDict:
                if s.startswith(word, i):
                    reachable[i + len(word)] = True
        return reachable[n]
```

</details>

## 复杂度

按词原地比较，时间上界 O(n·S)，S 为字典总字符数，额外空间 O(n)。

## 自测

`"applepenapple"` 配 `["apple","pen"]` 返回 `true`，单词可以复用。
