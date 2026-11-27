# 74. 搜索二维矩阵

[二分查找](../../../README.md#11-二分查找) · 中等 · [力扣原题](https://leetcode.cn/problems/search-a-2d-matrix/) · [力扣官方题解](https://leetcode.cn/problems/search-a-2d-matrix/solutions/688117/sou-suo-er-wei-ju-zhen-by-leetcode-solut-vxui/) · [我的体悟](my-notes.md)

## 题目在问什么

矩阵各行升序，且下一行首值大于上一行末值。判断矩阵里是否有目标。

## 第一步怎么想

1. 把 `[[1,3,5],[7,9,11]]` 每行接在上一行后面，得到升序的 `1,3,5,7,9,11`。普通二分可用，复制一个新列表其实没有必要。
2. 给格子依次编号。每行 `3` 列时，编号 `4` 是第 `4//3=1` 行第 `4%3=1` 列，访问到 `9`。行列只在要比较中点时计算。
3. 二分一个包含两端的编号区间，从 `0` 到 `rows*cols-1`。查 `7` 时会先读编号 `2` 的 `5`，再在编号 `3` 到 `5` 中找。相等时结束。

## 本题用到的 Python

- `r, c = divmod(mid, cols)` 令商作行号、余数作列号。
- 本题用 `while left <= right` 的闭区间搜索。中点比目标小时整个左半包括中点都可略过。

## 关键依据

题目保证每行开头大于上一行末尾，矩阵可以按行视作一个有序序列。

## 先写一小段

先写将编号换成行列的一行，验证 `4` 在三列矩阵里变成 `(1,1)`。然后把这种取值接到普通二分的比较位置。

## Python 3 实现 · 把矩阵作为有序一维数组二分

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def searchMatrix(self, matrix, target):
        rows, cols = len(matrix), len(matrix[0])
        left, right = 0, rows * cols - 1
        while left <= right:
            mid = (left + right) // 2
            r, c = divmod(mid, cols)
            value = matrix[r][c]
            if value == target:
                return True
            if value < target:
                left = mid + 1
            else:
                right = mid - 1
        return False
```

</details>

## 复杂度

时间 O(log(mn))，额外空间 O(1)。

## 自测

`[[1,3,5],[7,9,11]]` 查 `7` 为 `true`，查 `6` 为 `false`。
