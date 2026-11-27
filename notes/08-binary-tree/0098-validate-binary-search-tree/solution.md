# 98. 验证二叉搜索树

[二叉树](../../../README.md#08-二叉树) · 中等 · [力扣原题](https://leetcode.cn/problems/validate-binary-search-tree/) · [力扣官方题解](https://leetcode.cn/problems/validate-binary-search-tree/solutions/230256/yan-zheng-er-cha-sou-suo-shu-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

判断树是否满足二叉搜索树规则。每个节点的整个左子树都更小，整个右子树都更大。

## 第一步怎么想

1. 先画根 `5`，右孩子 `6`，`6` 的左孩子 `3`。`3 < 6` 看起来对，但它还在 `5` 的右子树，必须同时大于 `5`。比父子两个值会漏掉这条限制。
2. 从根向下传一个允许范围。`6` 收到 `(5,+∞)`，它的左孩子收到 `(5,6)`。在这一步 `3` 落到范围外，直接失败。向左走缩上界，向右走抬下界。
3. 把 `node, lower, upper` 作为栈里的一项，每弹出一项先验范围，再带着新范围压入孩子。

## 本题用到的 Python

- `float("-inf")` 和 `float("inf")` 可作为整数值之外的起始边界。
- `lower < node.val < upper` 同时检查两端，用严格小于排除重复键。

## 关键依据

节点值要满足所有祖先施加的限制，等于边界也不合法。

## 先写一小段

先只写一个值是否在 `lower,upper` 之间的判断。再写左、右孩子分别应该收到哪个区间，在根 `5`、右孩子 `6` 的左孩子处检查得到 `(5,6)`。

## Python 3 实现 · 沿树路径传递开区间

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def isValidBST(self, root):
        stack = [(root, float("-inf"), float("inf"))]
        while stack:
            node, lower, upper = stack.pop()
            if node is None:
                continue
            if not lower < node.val < upper:
                return False
            stack.append((node.right, node.val, upper))
            stack.append((node.left, lower, node.val))
        return True
```

</details>

## 复杂度

时间 O(n)，显式栈额外空间 O(h)，h 为树高。

## 自测

`[5,1,6,null,null,3,7]` 返回 `false`，因为 `3` 在 `5` 的右子树。
