# 104. 二叉树的最大深度

[二叉树](../../../README.md#08-二叉树) · 简单 · [力扣原题](https://leetcode.cn/problems/maximum-depth-of-binary-tree/) · [力扣官方题解](https://leetcode.cn/problems/maximum-depth-of-binary-tree/solutions/349250/er-cha-shu-de-zui-da-shen-du-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

求树从根到最深叶子的节点数。空树深度为零。

## 第一步怎么想

1. 第一个问题是怎么算一条路的深度。用根 `1`、右孩子 `2`、`2` 的左孩子 `3` 手算，起点深度 `1`，每从父到子多一个节点。
2. 只给栈存节点会丢掉「从根走了多远」，把这个数字和节点一起存成 `(node, depth)`。弹出根拿到 `1`，压入 `(2,2)`，再压入 `(3,3)`。
3. 每弹出一项就用它的深度更新最大值。孩子存在就带着 `depth+1` 入栈。树很深时，同样的推进过程也可以显式放在列表里运行。

## 本题用到的 Python

- `(root, 1)` 是一个元组，`node, depth = stack.pop()` 能把两项分别取到两个变量。
- 树节点是对象。`node.left` 可能是 `None`，只有现存孩子才会入栈。

## 关键依据

从根开始走向孩子时，路径恰好多一个节点。每个节点只会通过它的唯一父节点入栈一次。

## 先写一小段

先对根 `1`、孩子 `2` 写一轮出栈和压孩子。栈里下一项应是 `(2,2)`。在重复这个动作的循环里再维护最大深度。

## Python 3 实现 · 显式栈记录深度

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def maxDepth(self, root):
        if root is None:
            return 0
        best = 0
        stack = [(root, 1)]
        while stack:
            node, depth = stack.pop()
            best = max(best, depth)
            if node.left is not None:
                stack.append((node.left, depth + 1))
            if node.right is not None:
                stack.append((node.right, depth + 1))
        return best
```

</details>

## 复杂度

时间 O(n)，显式栈额外空间 O(h)，h 为树高。

## 自测

只有根节点时深度为 `1`。三节点右链深度为 `3`。
