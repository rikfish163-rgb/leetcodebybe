# 118. 杨辉三角

[动态规划](../../../README.md#15-动态规划) · 简单 · [力扣原题](https://leetcode.cn/problems/pascals-triangle/) · [力扣官方题解](https://leetcode.cn/problems/pascals-triangle/solutions/510638/yang-hui-san-jiao-by-leetcode-solution-lew9/) · [我的体悟](my-notes.md)

## 题目在问什么

生成杨辉三角的前 `numRows` 行，每行两端是 `1`，内部数为上一行相邻两项的和。

## 第一步怎么想

1. 从 `[1]` 往下画，下一行 `[1,1]`，再下一行中间是 `1+1=2`。先写好每行长度，再决定哪些位置需要计算。
2. 若新行有四项，下标 `1` 正上方的两个值来自上一行下标 `0,1`，下标 `2` 来自 `1,2`。一般新行的下标 `i` 读旧行的 `i-1,i`。
3. 每轮创建全为 `1` 的新行，只遍历内部并覆盖。最后把这一行加进结果，下轮从结果末尾取它。

## 本题用到的 Python

- `[1] * length` 每轮建一个新列表，后续更新不会改到之前的行。
- 内部下标为 `range(1, length-1)`。长度 `1` 或 `2` 时直接保留首尾 `1`。

## 关键依据

内部项的两个贡献来源在上一行，边界只有一个来源。

## 先写一小段

先给 `length=4` 建一行 `[1,1,1,1]`，仅填中间两格，得到 `[1,3,3,1]`。再把上一行改为结果里最近追加的一行。

## Python 3 实现 · 由上一行构造下一行

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def generate(self, numRows):
        rows = []
        for length in range(1, numRows + 1):
            row = [1] * length
            for i in range(1, length - 1):
                row[i] = rows[-1][i - 1] + rows[-1][i]
            rows.append(row)
        return rows
```

</details>

## 复杂度

时间 O(r²)，额外空间 O(1)，另计 O(r²) 的输出。

## 自测

`numRows=4` 时最后一行是 `[1,3,3,1]`。
