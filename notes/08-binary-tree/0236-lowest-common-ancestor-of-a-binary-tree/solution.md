# 236. 二叉树的最近公共祖先

[二叉树](../../../README.md#08-二叉树) · 中等 · [力扣原题](https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-tree/) · [力扣官方题解](https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-tree/solutions/238552/er-cha-shu-de-zui-jin-gong-gong-zu-xian-by-leetc-2/) · [我的体悟](my-notes.md)

## 题目在问什么

给定同一棵树中的两个节点，找它们距离最近的共同祖先。节点也可以是自己的祖先。

## 第一步怎么想

1. 若有父指针，这题可以像在纸上画路。根 `3` 的左孩子是 `5`、右孩子是 `1`，`5` 的孩子 `2`。从 `2` 向上有 `2,5,3`，从 `1` 向上第一个遇到的共有节点是 `3`。若另一点就是 `5`，第一次相遇会更早。
2. 题目给的节点只有孩子，用 DFS 建一张「节点 → 父节点」字典。找到两点即可停下，先找到的路径上的父关系已经可用。
3. 从 `p` 沿字典向上，把沿途节点放入集合。再从 `q` 向上，每一步先查是否在集合，首次命中的就是离它最近的共同祖先。

## 本题用到的 Python

- 字典与集合存的是实际 `TreeNode` 对象。`parent[root] = None` 为向上走提供终点。
- `for child in (node.left, node.right)` 一次写好左右孩子共有的入栈与记父逻辑。

## 关键依据

共同祖先都在 `p` 的父链上。从 `q` 向根走遇到的第一个共同节点距离 `q` 最近，也就是深度最大的共同祖先。

## 先写一小段

先只写遍历一层并记下 `parent[child]=node`。字典能从一个孩子走回根后，再练从 `p` 填祖先集合，最后让 `q` 沿父指针查集合。

## Python 3 实现 · 记录父节点并沿父链找交点

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def lowestCommonAncestor(self, root, p, q):
        parent = {root: None}
        stack = [root]
        while p not in parent or q not in parent:
            node = stack.pop()
            for child in (node.left, node.right):
                if child is not None:
                    parent[child] = node
                    stack.append(child)

        ancestors = set()
        while p is not None:
            ancestors.add(p)
            p = parent[p]
        while q not in ancestors:
            q = parent[q]
        return q
```

</details>

## 复杂度

平均时间 O(n)，额外空间 O(n)，用于父节点字典、栈和祖先集合。

## 自测

若 `p` 就是根、`q` 是其后代，结果是 `p`。
