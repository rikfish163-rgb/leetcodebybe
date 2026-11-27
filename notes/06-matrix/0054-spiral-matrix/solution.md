# 54. 螺旋矩阵

[矩阵](../../../README.md#06-矩阵) · 中等 · [力扣原题](https://leetcode.cn/problems/spiral-matrix/) · [力扣官方题解](https://leetcode.cn/problems/spiral-matrix/solutions/275393/luo-xuan-ju-zhen-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

从矩阵左上角开始，沿顺时针方向逐圈读出所有元素。

## 第一步怎么想

1. 拿 `[[1,2,3],[4,5,6],[7,8,9]]` 画一圈。先读 `1,2,3`，这些格子已经处理完，剩余区域的上边界下移。接着从新上边界往下读右列 `6,9`。
2. 读完一条边就收掉一条边，剩下的始终是一个矩形。右列读完缩小 `right`，再读底行 `8,7` 和左列 `4`，最后只剩 `5`。
3. 用四个下标记录剩余区域。读底边前确认还有一行，读左边前确认还有一列。拿只有一行的矩阵走一遍，首行读完就应停止取底边。

## 本题用到的 Python

- 这里 `top,bottom,left,right` 都指向仍包含的边，正向 `range` 的结束值需用 `+1`。
- 倒序访问 `right` 到 `left` 时用 `range(right, left-1, -1)`，尾界是排除的。

## 关键依据

边界中始终只包括尚未访问的单元格。

## 先写一小段

先只写两条边的读取，用 `3×3` 的连续数字矩阵得到 `[1,2,3,6,9]`。写在纸上的外圈剩余边界应是 `top=1,right=1`，然后再补另两条边。

## Python 3 实现 · 四条边界逐层收缩

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def spiralOrder(self, matrix):
        top, bottom = 0, len(matrix) - 1
        left, right = 0, len(matrix[0]) - 1
        answer = []
        while top <= bottom and left <= right:
            for c in range(left, right + 1):
                answer.append(matrix[top][c])
            top += 1

            for r in range(top, bottom + 1):
                answer.append(matrix[r][right])
            right -= 1

            if top <= bottom:
                for c in range(right, left - 1, -1):
                    answer.append(matrix[bottom][c])
                bottom -= 1

            if left <= right:
                for r in range(bottom, top - 1, -1):
                    answer.append(matrix[r][left])
                left += 1
        return answer
```

</details>

## 复杂度

时间 O(mn)，额外空间 O(1)，另计输出。

## 自测

`[[1,2,3]]` 返回 `[1,2,3]`，只剩一行时不能重复读取底边。
