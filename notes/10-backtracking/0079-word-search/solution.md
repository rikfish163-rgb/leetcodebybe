# 79. 单词搜索

[回溯](../../../README.md#10-回溯) · 中等 · [力扣原题](https://leetcode.cn/problems/word-search/) · [力扣官方题解](https://leetcode.cn/problems/word-search/solutions/411613/dan-ci-sou-suo-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

判断能否在网格内沿上下左右拼出给定单词。一次路径中每个格子最多用一次。

## 第一步怎么想

1. 用 `[["A","B"],["C","D"]]` 找 `"ABD"`，先从 `A` 出发，向右找到 `B`，再向下找到 `D`。下一步可能有几个方向，失败了就回来换方向。
2. 假如要找 `"ABA"`，从 `B` 回头能遇到 `A`，但这个格子已用过。访问一个格子时临时做标记，这条路径结束一层就恢复，别的起点还可探索它。
3. 定义 `search(row,col,index)` 为「从此格匹配单词第 `index` 个字符」。先排除越界和不匹配，匹配到最后一个字母就成功，否则尝试四邻。找到成功路径也要恢复已经标记的格子。
4. 写搜索之前先数棋盘字母，缺任一种就直接返回。若尾字母在棋盘上更少，从尾巴倒着找也等价，可以减少起点。

## 本题用到的 Python

- `0 <= row < rows` 必须在 `board[row][col]` 前判断，Python 的负下标会从末尾取元素。
- 用 `None` 临时占位，原格子存入 `saved`，返回前恢复它。
- `Counter` 计数，`word[::-1]` 颠倒字符串。四邻可双向行走，因此找到反向路径后也能按原方向走。

## 关键依据

同一路径不能重复格子，另一条候选路径可以重新使用该格。

## 先写一小段

先只让 `search` 在 `[["A","B"]]` 中匹配当前字母，再加入匹配下一位的递归以及格子恢复。检查查 `"AB"` 成功之后，棋盘依然是原样。

## Python 3 实现 · 网格 DFS 与路径访问标记

<details>
<summary>写过第一版后展开参考代码</summary>

```python
from collections import Counter


class Solution:
    def exist(self, board, word):
        rows, cols = len(board), len(board[0])
        if len(word) > rows * cols:
            return False
        letters = Counter(char for row in board for char in row)
        if any(letters[char] < count for char, count in Counter(word).items()):
            return False
        if letters[word[0]] > letters[word[-1]]:
            word = word[::-1]

        def search(r, c, index):
            if not (0 <= r < rows and 0 <= c < cols):
                return False
            if board[r][c] != word[index]:
                return False
            if index == len(word) - 1:
                return True
            saved = board[r][c]
            board[r][c] = None
            found = False
            for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                if search(r + dr, c + dc, index + 1):
                    found = True
                    break
            board[r][c] = saved
            return found

        for r in range(rows):
            for c in range(cols):
                if search(r, c, 0):
                    return True
        return False
```

</details>

## 复杂度

设单词长度为 L，时间上界 O(mn·3^(L-1) + L)。额外空间 O(Σ+L)，用于字符计数、可选的反向单词和递归栈，Σ 为字母表大小。

## 自测

网格 `[["A","B"],["C","D"]]` 查 `"ABA"` 返回 `false`。
