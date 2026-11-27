# 200. 岛屿数量

[图论](../../../README.md#09-图论) · 中等 · [力扣原题](https://leetcode.cn/problems/number-of-islands/) · [力扣官方题解](https://leetcode.cn/problems/number-of-islands/solutions/13103/dao-yu-shu-liang-by-leetcode/) · [我的体悟](my-notes.md)

## 题目在问什么

统计网格中的岛屿。陆地用字符串 `"1"` 表示，上下左右相邻的陆地属于同一岛。

## 第一步怎么想

1. 看到一格陆地时还不能确定岛有多大，但可以沿着四个方向把连着的格子都找出来。想象拿笔涂色，第一片涂完再继续找未涂陆地。
2. 用 `[["1","1","0"],["0","1","0"],["1","0","1"]]` 手算。第一片是左上两格加中间一格，底行左右两格各成一岛。斜对角接触时不连通。
3. 外层扫格子，每见未标记的陆地把答案加一。内层用栈向四周遍历，将发现的陆地立即标成水，避免它被多次放入栈。

## 本题用到的 Python

- `for dr, dc in directions` 每轮给出一种行、列偏移。读相邻格之前先检查下标。
- 代码借用输入网格做标记，允许原地修改。格子是字符串，比较 `"1"` 与 `"0"`。

## 关键依据

每片岛只会在首次遇到时计数，标记后的陆地不会开启新搜索。

## 先写一小段

先写从一个陆地位置出发的栈遍历，在画好的三行格子上把这一岛涂掉。能只涂相连的陆地后，再用双层循环找每个岛的第一个格子。

## Python 3 实现 · 洪泛遍历每个连通分量

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def numIslands(self, grid):
        rows, cols = len(grid), len(grid[0])
        directions = ((1, 0), (-1, 0), (0, 1), (0, -1))
        islands = 0
        for r in range(rows):
            for c in range(cols):
                if grid[r][c] != "1":
                    continue
                islands += 1
                grid[r][c] = "0"
                stack = [(r, c)]
                while stack:
                    row, col = stack.pop()
                    for dr, dc in directions:
                        nr, nc = row + dr, col + dc
                        if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == "1":
                            grid[nr][nc] = "0"
                            stack.append((nr, nc))
        return islands
```

</details>

## 复杂度

时间 O(mn)，最坏额外空间 O(mn)。

## 自测

`[["1","0"],["0","1"]]` 返回 `2`，相邻仅限上下左右。
