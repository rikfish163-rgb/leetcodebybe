# 51. N 皇后

[回溯](../../../README.md#10-回溯) · 困难 · [力扣原题](https://leetcode.cn/problems/n-queens/) · [力扣官方题解](https://leetcode.cn/problems/n-queens/solutions/398929/nhuang-hou-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

在 `n×n` 棋盘放 `n` 个皇后，使任意两个不在同一行、列或对角线，返回所有摆法。

## 第一步怎么想

1. 一行最多能放一个，总共要放 `n` 个，于是每行恰好一个。按行递归时行号已经确定，只需试每一列。
2. 假设已放 `(0,1)`，到第 `1` 行时，列 `1` 同列，列 `0` 与 `2` 在对角线上。在同一斜线上，一类格子的 `r-c` 相同，另一类的 `r+c` 相同。于是三个集合就能检查冲突。
3. 放下一个皇后就标记列与两个对角线，同时记该行选的列。走完 `n` 行才生成棋盘字符串。回溯时把刚才的三处标记和路径都撤销。

## 本题用到的 Python

- `col in cols` 及两个对角线查询都是集合查找。`add` 和 `remove` 对应放下、拿走。
- `"." * col + "Q" + "." * (n-col-1)` 根据列号构建一整行。

## 关键依据

每行只放一个皇后，另外三类占用足以排除与已放皇后的冲突。

## 先写一小段

先在 `(0,1)` 放皇后，给三个集合各加一个键。只检查第 `1` 行哪几列冲突，能解释 `0,1,2` 被排除后再写完整回溯。

## Python 3 实现 · 以行递归并标记冲突列和对角线

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def solveNQueens(self, n):
        cols, diagonals, anti_diagonals = set(), set(), set()
        path, answer = [], []

        def place(row):
            if row == n:
                board = ["." * col + "Q" + "." * (n - col - 1) for col in path]
                answer.append(board)
                return
            for col in range(n):
                diag, anti = row - col, row + col
                if col in cols or diag in diagonals or anti in anti_diagonals:
                    continue
                cols.add(col)
                diagonals.add(diag)
                anti_diagonals.add(anti)
                path.append(col)
                place(row + 1)
                path.pop()
                anti_diagonals.remove(anti)
                diagonals.remove(diag)
                cols.remove(col)

        place(0)
        return answer
```

</details>

## 复杂度

逐列枚举的保守搜索上界 O(n·n!)，若有 S 个结果再加 O(S·n²) 构造棋盘，额外空间 O(n)。

## 自测

`n=4` 应有 `2` 个解，`n=2` 没有解。
