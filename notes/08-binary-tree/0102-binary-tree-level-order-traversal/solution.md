# 102. 二叉树的层序遍历

[二叉树](../../../README.md#08-二叉树) · 中等 · [力扣原题](https://leetcode.cn/problems/binary-tree-level-order-traversal/) · [力扣官方题解](https://leetcode.cn/problems/binary-tree-level-order-traversal/solutions/241885/er-cha-shu-de-ceng-xu-bian-li-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

按层从上到下读二叉树，每层从左到右收集到一个列表。

## 第一步怎么想

1. 根 `3` 先读成第一层。处理 `3` 时发现 `9,20`，它们属于第二层。处理 `20` 时又发现 `15,7`，这些新节点该等到第三层。
2. 用队列按发现顺序存节点。层开始时数一下队列里有多少项，本轮只弹这么多。新孩子加进队尾，下一轮再给它们一起计数。
3. 每次开一个空的 `level`。本轮弹一个节点、记录其值，左孩子先加、右孩子后加。固定次数跑完，就把这一层收进结果。

## 本题用到的 Python

- `deque([root])` 创建先进先出队列。`popleft()` 取最早进入的项。
- `range(len(queue))` 创建时就确定次数，循环中队列增减不会改变这个范围。

## 关键依据

这一轮刚入队的孩子都在下一层，下轮才访问。

## 先写一小段

先在队列只装根的情况下写固定次数的 `for`。这一轮只读出根、两个孩子留在队列内。然后把一轮循环放在 `while queue` 里面。

## Python 3 实现 · 广度优先遍历按层分组

<details>
<summary>写过第一版后展开参考代码</summary>

```python
from collections import deque


class Solution:
    def levelOrder(self, root):
        if root is None:
            return []
        queue = deque([root])
        answer = []
        while queue:
            level = []
            for _ in range(len(queue)):
                node = queue.popleft()
                level.append(node.val)
                if node.left is not None:
                    queue.append(node.left)
                if node.right is not None:
                    queue.append(node.right)
            answer.append(level)
        return answer
```

</details>

## 复杂度

时间 O(n)，额外空间 O(w)，w 为最大层宽，另计输出。

## 自测

`[3,9,20,null,null,15,7]` 返回 `[[3],[9,20],[15,7]]`。

## 相关题

- [199. 二叉树的右视图](../0199-binary-tree-right-side-view/solution.md) · 复用层序遍历来取每层的最后一个节点
- [994. 腐烂的橘子](../../09-graph/0994-rotting-oranges/solution.md) · 把按层访问用到多源扩散
