# 48. 旋转图像

[矩阵](../../../README.md#06-矩阵) · 中等 · [力扣原题](https://leetcode.cn/problems/rotate-image/) · [力扣官方题解](https://leetcode.cn/problems/rotate-image/solutions/526980/xuan-zhuan-tu-xiang-by-leetcode-solution-vu3m/) · [我的体悟](my-notes.md)

## 题目在问什么

原地把方阵顺时针旋转 90 度。

## 第一步怎么想

1. 用 `[[1,2],[3,4]]` 画旋转，原第一列的 `1,3` 最后成为第一行的 `3,1`。可以把变化拆开来看，先把列变成行，再反转行内方向。
2. 沿主对角线转置得到 `[[1,3],[2,4]]`，每行反转后得到 `[[3,1],[4,2]]`。一般位置 `(r,c)` 转置去 `(c,r)`，翻行后到 `(c,n-1-r)`。
3. 转置只枚举对角线上方的格子，每对位置换一次。随后遍历各行各翻一次。拿右上角 `2` 跟踪，目标应是右下角。

## 本题用到的 Python

- `range(r+1, n)` 只选 `c > r` 的格子，避开对角线与另一半的重复交换。
- `row.reverse()` 原地修改这一行并返回 `None`。直接调用即可。

## 关键依据

方阵中的 `(r,c)` 先到 `(c,r)`，再到 `(c,n-1-r)`，恰好顺时针转 90 度。

## 先写一小段

先只把 `[[1,2],[3,4]]` 转置成 `[[1,3],[2,4]]`，拿下标 `(0,1)` 跟踪交换伙伴。成功后每行调用一次 `reverse()`。

## Python 3 实现 · 转置后反转每行

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def rotate(self, matrix):
        n = len(matrix)
        for r in range(n):
            for c in range(r + 1, n):
                matrix[r][c], matrix[c][r] = matrix[c][r], matrix[r][c]
        for row in matrix:
            row.reverse()
```

</details>

## 复杂度

时间 O(n²)，额外空间 O(1)。

## 自测

`[[1,2],[3,4]]` 变成 `[[3,1],[4,2]]`。检查转置时每对只交换一次。
