# 124. 二叉树中的最大路径和

[二叉树](../../../README.md#08-二叉树) · 困难 · [力扣原题](https://leetcode.cn/problems/binary-tree-maximum-path-sum/) · [力扣官方题解](https://leetcode.cn/problems/binary-tree-maximum-path-sum/solutions/297005/er-cha-shu-zhong-de-zui-da-lu-jing-he-by-leetcode-/) · [我的体悟](my-notes.md)

## 题目在问什么

求任意一条非空简单路径能得到的最大节点值总和。路径可经过某点的左右两侧。

## 第一步怎么想

1. 从 `[-10,9,20,null,null,15,7]` 中的 `20` 想起。完整路径可以是 `15→20→7`，得到 `42`。如果这段还要延伸到 `-10`，在 `20` 就只能选一边，否则会有三个方向。
2. 因而每个节点需要两个结果。全局候选可拿两条子链，向父交还的增益只选较大的一条。若某侧贡献负数，舍弃这一侧可以增加总和。
3. 定义 `gain(node)` 返回「从这里出发向下的一条最佳链的和」。本层先向左右要增益，再更新全局答案并返回单链。答案初始化为负无穷，`[-3]` 仍必须选择 `-3`。

## 本题用到的 Python

- `left = max(0, gain(node.left))` 的 `0` 表示本层可以选择不接这条分支。返回值仍加入当前节点本身。
- 用 `nonlocal best` 更新外层的全局候选。深树可有 30,000 个节点，代码提高 Python 递归上限。

## 关键依据

完整路径在最高节点可分两支，接到父节点的延伸必须是一条链。

## 先写一小段

先只写单边增益，单节点 `-3` 要返回 `-3`。再在同一函数里加用左右两边更新的全局候选，以节点 `20` 的两个孩子 `15,7` 验证返回 `35`、候选 `42`。

## Python 3 实现 · 向上交一条链，整体可取两条

<details>
<summary>写过第一版后展开参考代码</summary>

```python
import sys


class Solution:
    def maxPathSum(self, root):
        sys.setrecursionlimit(max(sys.getrecursionlimit(), 30100))
        best = float("-inf")

        def gain(node):
            nonlocal best
            if node is None:
                return 0
            left = max(0, gain(node.left))
            right = max(0, gain(node.right))
            best = max(best, node.val + left + right)
            return node.val + max(left, right)

        gain(root)
        return best
```

</details>

## 复杂度

时间 O(n)，递归空间 O(h)。

## 自测

`[-3]` 返回 `-3`。全局答案要允许是负数。
