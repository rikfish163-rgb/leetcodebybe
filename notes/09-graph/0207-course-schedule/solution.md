# 207. 课程表

[图论](../../../README.md#09-图论) · 中等 · [力扣原题](https://leetcode.cn/problems/course-schedule/) · [力扣官方题解](https://leetcode.cn/problems/course-schedule/solutions/359392/ke-cheng-biao-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

每个 `[a,b]` 表示选修课程 `a` 前必须完成 `b`。判断能否完成全部课程。

## 第一步怎么想

1. 画 `0→1`、`0→2`、`1→2`，箭头指向后修课。起初只有 `0` 无先修。做完它后，`1` 变为可修，`2` 还欠一门。做完 `1` 才轮到 `2`。
2. 给每门课记一个「仍缺几门」和一份「修完我会解锁哪些课」。缺零门的课放入队列。取出任一门就让它指向的课程各少欠一门。
3. 如果队列空了仍有课程没做完，余下的每门课都被另一门卡着，追下去会遇到环。用完成数和课程总数比较就能判断。

## 本题用到的 Python

- `next_courses = [[] for _ in range(numCourses)]` 为每门课各建一个列表。`[[]] * numCourses` 会让所有项共用同一个列表。
- 写 `[course, prerequisite]` 的关系时，`next_courses[prerequisite].append(course)`，入度加在 `course` 上。

## 关键依据

无法继续且仍有未处理课程时，剩余图中存在环。

## 先写一小段

先把 `[1,0]` 转成 `0` 邻接 `1`，且 `remaining[1]==1`。手动完成 `0`，检查只有课程 `1` 的数字降到零并加入队列。

## Python 3 实现 · 入度表做拓扑排序

<details>
<summary>写过第一版后展开参考代码</summary>

```python
from collections import deque


class Solution:
    def canFinish(self, numCourses, prerequisites):
        next_courses = [[] for _ in range(numCourses)]
        remaining = [0] * numCourses
        for course, prerequisite in prerequisites:
            next_courses[prerequisite].append(course)
            remaining[course] += 1

        queue = deque(i for i, count in enumerate(remaining) if count == 0)
        finished = 0
        while queue:
            course = queue.popleft()
            finished += 1
            for following in next_courses[course]:
                remaining[following] -= 1
                if remaining[following] == 0:
                    queue.append(following)
        return finished == numCourses
```

</details>

## 复杂度

时间和空间均为 O(V+E)。

## 自测

两门课互为先修时返回 `false`，只有 `[1,0]` 时返回 `true`。
