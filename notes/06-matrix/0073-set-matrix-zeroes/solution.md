# 73. 矩阵置零

[矩阵](../../../README.md#06-矩阵) · 中等 · [力扣原题](https://leetcode.cn/problems/set-matrix-zeroes/) · [力扣官方题解](https://leetcode.cn/problems/set-matrix-zeroes/solutions/669901/ju-zhen-zhi-ling-by-leetcode-solution-9ll7/) · [我的体悟](my-notes.md)

## 题目在问什么

矩阵中有一个元素为零，就把它所在行和列都置零，要求原地修改。

## 第一步怎么想

1. 先想象在纸上圈出所有原始的 `0`，最后统一涂零。若从 `[[1,0],[3,4]]` 看到第一个零就直接涂，刚涂出的零会继续污染其他行列。
2. 每行、每列只需一个标记。首列的格子可以记行标，首行的格子可以记列标。动用它们之前，先分别记下首行、首列自己是否原本有零，避免共用的左上角把两件事混在一起。
3. 按这个顺序写四步。保存两个布尔值，扫描内部记录标记，按标记改内部，最后处理首行首列。用前面的 `2×2` 输入手算，左下角 `3` 应留下来。

## 本题用到的 Python

- `any(value == 0 for value in matrix[0])` 只要发现一个零就返回 `True`。生成器逐项计算，无需复制一行。
- `matrix[row][col]` 中第一个下标先选一行，第二个选此行的列。

## 关键依据

标记只能由原始零产生，首行和首列同时充当标记时需要各自的初始状态。

## 先写一小段

先用 `[[1,2],[3,0]]` 只写标记步骤，结果应在首行末格和末行首格打标。先别清理内部，确认左上角保持 `1` 后再写清零循环。

## Python 3 实现 · 用首行首列标记

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def setZeroes(self, matrix):
        rows, cols = len(matrix), len(matrix[0])
        clear_first_row = any(value == 0 for value in matrix[0])
        clear_first_col = any(row[0] == 0 for row in matrix)

        for r in range(1, rows):
            for c in range(1, cols):
                if matrix[r][c] == 0:
                    matrix[r][0] = 0
                    matrix[0][c] = 0

        for r in range(1, rows):
            for c in range(1, cols):
                if matrix[r][0] == 0 or matrix[0][c] == 0:
                    matrix[r][c] = 0

        if clear_first_row:
            for c in range(cols):
                matrix[0][c] = 0
        if clear_first_col:
            for r in range(rows):
                matrix[r][0] = 0
```

</details>

## 复杂度

时间 O(mn)，额外空间 O(1)。

## 自测

`[[1,0],[3,4]]` 变为 `[[0,0],[3,0]]`，首列不能整列清零。
