# 994. 腐烂的橘子

[图论](../../../README.md#09-图论) · 中等 · [力扣原题](https://leetcode.cn/problems/rotting-oranges/) · [力扣官方题解](https://leetcode.cn/problems/rotting-oranges/solutions/124765/fu-lan-de-ju-zi-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

每分钟，腐烂橘子会让上下左右相邻的新鲜橘子腐烂。求全部腐烂的最短时间，若有橘子永远到不了则返回 `-1`。

## 第一步怎么想

1. 在线形网格 `[[2,1,1,2]]` 里两端同时向中间扩散，两个新鲜橘子都在第 `1` 分钟变坏。应该让所有初始坏橘子同一轮出发。
2. 队列一层代表同一分钟会开始传播的坏橘子。弹出当前层后，发现的新鲜橘子当场标坏并放到队尾，下一分钟才由它传播。立即标坏可防止两个邻居同时把它计两次。
3. 先统计新鲜数。只要还有新鲜且队列能扩散，就处理一层并加一分钟。最终新鲜数为零才返回分钟数，否则可达区域已用尽。

## 本题用到的 Python

- `deque` 队列的 `popleft()` 取得本轮待扩散的最早一项。
- `for _ in range(len(queue))` 固定当前层大小，避免本轮刚入队的节点抢跑。

## 关键依据

首次到达某橘子的层数是离任一初始腐烂源的最短距离。

## 先写一小段

先写一次扩散，把两个初始坏橘子放队列并固定这一轮的长度。`[[2,1,1,2]]` 这一轮后新鲜数应降到零，然后才考虑多轮计时。

## Python 3 实现 · 多源广度优先搜索

<details>
<summary>写过第一版后展开参考代码</summary>

```python
from collections import deque


class Solution:
    def orangesRotting(self, grid):
        rows, cols = len(grid), len(grid[0])
        queue = deque()
        fresh = 0
        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == 2:
                    queue.append((r, c))
                elif grid[r][c] == 1:
                    fresh += 1

        minutes = 0
        while fresh and queue:
            for _ in range(len(queue)):
                row, col = queue.popleft()
                for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                    nr, nc = row + dr, col + dc
                    if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                        grid[nr][nc] = 2
                        fresh -= 1
                        queue.append((nr, nc))
            minutes += 1
        return minutes if fresh == 0 else -1
```

</details>

## 复杂度

时间和最坏额外空间均为 O(mn)。

## 自测

`[[2,1,1],[0,1,1],[1,0,1]]` 返回 `-1`，左下角不可达。
