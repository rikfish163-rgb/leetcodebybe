# 543. 二叉树的直径

[二叉树](../../../README.md#08-二叉树) · 简单 · [力扣原题](https://leetcode.cn/problems/diameter-of-binary-tree/) · [力扣官方题解](https://leetcode.cn/problems/diameter-of-binary-tree/solutions/139683/er-cha-shu-de-zhi-jing-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

求任意两个节点间最长简单路径的边数。这条路径可以不经过整棵树的根。

## 第一步怎么想

1. 先固定一个拐点。比如树 `1` 的左孩子是 `2`，`2` 左下是 `4`、右下是 `5`。从 `4` 经 `2` 到 `5` 的路，长度是 `2` 左侧能走的边数加右侧能走的边数。
2. 父节点需要知道的是「从孩子继续往下能走多远」。若孩子子树高 `left` 个节点，从当前根去该子树最深处恰好有 `left` 条边。于是本层可以试算 `left+right`，向父级只返回 `1+max(left,right)` 的节点高度。
3. 每层分清两件事。调用孩子算高度，用左右两个结果更新全局直径，再向上交还一个高度。用单节点试，左右高度都为零，直径是零。

## 本题用到的 Python

- `nonlocal best` 允许内层 `height` 给外层定义的 `best` 赋值。
- 递归最深可达题目允许的 10,000 个节点，代码调高 Python 递归上限。空节点再占一层调用。

## 关键依据

任意路径都有最高节点，以该节点为最高点的最长路径可同时用左右两条向下的链。

## 先写一小段

先只写 `height` 并检查空树和单节点分别返回 `0` 和 `1`。成功后，在每次已经拿到左右高度的位置加上一行直径更新。

## Python 3 实现 · 后序求高度并更新最长路径

<details>
<summary>写过第一版后展开参考代码</summary>

```python
import sys


class Solution:
    def diameterOfBinaryTree(self, root):
        sys.setrecursionlimit(max(sys.getrecursionlimit(), 10100))
        best = 0

        def height(node):
            nonlocal best
            if node is None:
                return 0
            left = height(node.left)
            right = height(node.right)
            best = max(best, left + right)
            return 1 + max(left, right)

        height(root)
        return best
```

</details>

## 复杂度

时间 O(n)，递归空间 O(h)。

## 自测

`[1,2,3,4,5]` 返回 `3`，直径数的是边。

## 相关题

- [124. 二叉树中的最大路径和](../0124-binary-tree-maximum-path-sum/solution.md) · 比较以边数计的路径与以节点值求和的路径
