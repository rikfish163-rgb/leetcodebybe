# 240. 搜索二维矩阵 II

[矩阵](../../../README.md#06-矩阵) · 中等 · [力扣原题](https://leetcode.cn/problems/search-a-2d-matrix-ii/) · [力扣官方题解](https://leetcode.cn/problems/search-a-2d-matrix-ii/solutions/1062538/sou-suo-er-wei-ju-zhen-ii-by-leetcode-so-9hcx/) · [我的体悟](my-notes.md)

## 题目在问什么

矩阵每行从左到右递增、每列从上到下递增，判断是否包含目标值。

## 第一步怎么想

1. 在左上角遇到一个比目标小的数时，向右和向下都有可能。选一个能直接排除一整行或列的位置试试，例如右上角。
2. 在 `[[1,4,7],[2,5,9],[3,6,10]]` 查 `6`。`7 > 6`，它是该列最小值，整列都太大。左移到 `4`，它是剩余第一行的最大值，整行排除。再比较 `5`、`6`。
3. 只需维护候选区域的右上角 `(row,col)`。太大左移，太小下移。每次有一条边被排除，所以最多走过行数加列数步。

## 本题用到的 Python

- Python 的负下标会绕到末尾，`while row < rows and col >= 0` 防止从第 `0` 列继续左移后访问末列。
- 找到时直接 `return True`。越出候选矩形才 `return False`。

## 关键依据

右上角是候选子矩阵当前行最大值、当前列最小值，因此每轮可排除一整行或一整列。

## 先写一小段

先把 `row,col` 放在右上角，对目标 `6` 写一次比较。碰到 `7` 后 `col` 应减一，下一轮碰到 `4` 后 `row` 应加一。

## Python 3 实现 · 从右上角逐步排除

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def searchMatrix(self, matrix, target):
        rows, cols = len(matrix), len(matrix[0])
        row, col = 0, cols - 1
        while row < rows and col >= 0:
            value = matrix[row][col]
            if value == target:
                return True
            if value > target:
                col -= 1
            else:
                row += 1
        return False
```

</details>

## 复杂度

时间 O(m+n)，额外空间 O(1)。

## 自测

在 `[[1,4],[2,5]]` 查 `3` 返回 `false`。按行拼接后并非全局有序。

## 相关题

- [74. 搜索二维矩阵](../../11-binary-search/0074-search-a-2d-matrix/solution.md) · 对比两道矩阵搜索题提供的有序条件
