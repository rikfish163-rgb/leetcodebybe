# 72. 编辑距离

[多维动态规划](../../../README.md#16-多维动态规划) · 中等 · [力扣原题](https://leetcode.cn/problems/edit-distance/) · [力扣官方题解](https://leetcode.cn/problems/edit-distance/solutions/188223/bian-ji-ju-chi-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

求把 `word1` 变成 `word2` 的最少单字符操作数。允许插入、删除、替换。

## 第一步怎么想

1. 想最后两个字符怎样对齐。`"cat"` 到 `"cut"` 末位同为 `t`，留下它即可，继续求 `"ca"` 到 `"cu"`。此时两串末位不同，有三种方式处理末尾。
2. 令 `dp[i][j]` 是第一串前 `i` 项变为第二串前 `j` 项的代价。删第一串末位用 `dp[i-1][j]+1`，插入目标末位用 `dp[i][j-1]+1`，替换末位用 `dp[i-1][j-1]+1`，取最小。相同末位只需继承左上角。
3. 空串到长度 `j` 要插入 `j` 次，反方向要删除相应次数，先填好第零行和每行第零列。用两行循环，只在整行完成后交给下一行。

## 本题用到的 Python

- `list(range(len(word2)+1))` 生成针对空第一串的初始行 `[0,1,2,…]`。
- 每行以当前第一串前缀长度 `i` 开头，表示将这 `i` 个字符都删除的代价。

## 关键依据

把最优编辑序列的最后一种对齐方式拆开，就得到三个较短前缀子问题。

## 先写一小段

先填空串对应行 `0,1,2,3`，再算 `"a"` 变成 `"b"` 的单格。写下左、上、左上三个来源分别对应哪个编辑动作。

## Python 3 实现 · 前缀之间做编辑距离 DP

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def minDistance(self, word1, word2):
        if len(word1) < len(word2):
            word1, word2 = word2, word1
        previous = list(range(len(word2) + 1))
        for i, char1 in enumerate(word1, start=1):
            current = [i] + [0] * len(word2)
            for j, char2 in enumerate(word2, start=1):
                if char1 == char2:
                    current[j] = previous[j - 1]
                else:
                    current[j] = 1 + min(previous[j], current[j - 1], previous[j - 1])
            previous = current
        return previous[-1]
```

</details>

## 复杂度

时间 O((m+1)(n+1))，其中 m、n 为两个词的长度。两行滚动需要 O(min(m,n)+1) 额外空间。

## 自测

`"horse"` 到 `"ros"` 返回 `3`，`""` 到 `"abc"` 返回 `3`。
