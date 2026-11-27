# 105. 从前序与中序遍历序列构造二叉树

[二叉树](../../../README.md#08-二叉树) · 中等 · [力扣原题](https://leetcode.cn/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) · [力扣官方题解](https://leetcode.cn/problems/construct-binary-tree-from-preorder-and-inorder-traversal/solutions/255811/cong-qian-xu-yu-zhong-xu-bian-li-xu-lie-gou-zao-9/) · [我的体悟](my-notes.md)

## 题目在问什么

给定同一棵二叉树的前序和中序遍历数组，返回还原后的根。题目保证节点值互不相同。

## 第一步怎么想

1. 先在纸上找根。前序是「根 → 左 → 右」，所以 `[3,9,20,15,7]` 的首项 `3` 是根。中序是「左 → 根 → 右」，中序 `[9,3,15,20,7]` 被 `3` 切成 `[9] | 3 | [15,20,7]`。左边有一个节点，所以前序中 `3` 后的一个数 `9` 属于左子树。
2. 看右子树就是一道更小的原题。它的前序 `[20,15,7]` 先给根 `20`，中序 `[15,20,7]` 再给左右孩子 `15`、`7`。据此定义 `build(left,right)`，它只处理**中序下标**从 `left` 到 `right` 的子树，两端都包含。
3. 现在想为什么一个共享下标够用。读了 `3` 之后，`pre_index` 正指向 `9`。让左子树先建，它只读走一个 `9`，等它返回时 `pre_index` 就指向 `20`。每次建一个节点下标才加一，空区间时不读前序。
4. 先用 `pos` 记每个值在中序中的位置。写递归时先判空，再取根并移动下标，然后先建左区间 `[left, mid-1]`，再建右区间 `[mid+1,right]`。若先建右边，就会错误地把 `9` 当成右根。

## 本题用到的 Python

- `{value: i for i, value in enumerate(inorder)}` 把每个值和它的下标配起来。在字典中查 `pos[value]` 就能直接切分范围。
- `nonlocal pre_index` 让每次 `build` 都能修改外层的同一个变量。区间是每次调用各自保存的，前序读取位置是共享的。
- 最坏会遇到约 3000 层的单支树。代码按输入长度提高递归上限，`TreeNode` 由力扣提供。

## 关键依据

题目保证值互异，根在中序的位置能唯一划分左右子树。

## 先写一小段

先写 `build` 的空区间判断和读取前序的部分。用 `[9]` 测 `build(1,0)` 应返回 `None` 且不移动下标，`build(0,0)` 恰好读走 `9`。两种情况都想明白后，再接左右两次递归。

## Python 3 实现 · 前序确定根，中序切分范围

<details>
<summary>写过第一版后展开参考代码</summary>

```python
import sys


class Solution:
    def buildTree(self, preorder, inorder):
        sys.setrecursionlimit(max(sys.getrecursionlimit(), len(preorder) + 100))
        pos = {value: i for i, value in enumerate(inorder)}
        pre_index = 0

        def build(left, right):
            nonlocal pre_index
            if left > right:
                return None

            value = preorder[pre_index]
            pre_index += 1
            mid = pos[value]

            root = TreeNode(value)
            root.left = build(left, mid - 1)
            root.right = build(mid + 1, right)
            return root

        return build(0, len(inorder) - 1)
```

</details>

## 复杂度

平均时间 O(n)，额外空间 O(n)，另计结果节点。

## 自测

前序 `[3,9,20,15,7]`、中序 `[9,3,15,20,7]` 得到 `[3,9,20,null,null,15,7]`。

再试前序和中序同为 `[1,2,3]`。应得到只有右孩子的链 `1→2→3`，可以检验每个空左子树都没有读取前序值。
