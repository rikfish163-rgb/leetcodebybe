# 230. 二叉搜索树中第 K 小的元素

[二叉树](../../../README.md#08-二叉树) · 中等 · [力扣原题](https://leetcode.cn/problems/kth-smallest-element-in-a-bst/) · [力扣官方题解](https://leetcode.cn/problems/kth-smallest-element-in-a-bst/solutions/1050055/er-cha-sou-suo-shu-zhong-di-kxiao-de-yua-8o07/) · [我的体悟](my-notes.md)

## 题目在问什么

在二叉搜索树中按值从小到大数，返回第 `k` 个节点的值。`k` 从 `1` 开始。

## 第一步怎么想

1. 搜索树中左子树里的值都小于根，右子树都大于根。于是第 94 题的中序顺序刚好是从小到大；例如根 `3`、左子树 `1→右孩子2`、右孩子 `4`，依次读 `1,2,3,4`。
2. 只关心前 `k` 个，也可以不存整个结果。`k=2` 时第一次弹 `1` 后剩 `1` 个，弹 `2` 后剩 `0`，此时直接返回。
3. 复用中序栈的步骤。把「访问节点」换成减少剩余计数，检查归零后再考虑右孩子。

## 本题用到的 Python

- `k -= 1` 修改的是剩余次数。它在每次真正弹出节点时进行，压栈时还没访问该值。
- `return node.val` 会直接结束方法，不再访问更大的节点。

## 关键依据

二叉搜索树的中序遍历按升序产生键。

## 先写一小段

先用小搜索树写出普通中序栈，观察弹出值是 `1,2,3,4`。在原本记录访问值的位置减 `k`，减到零提前返回。

## Python 3 实现 · 中序遍历定位第 k 项

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def kthSmallest(self, root, k):
        stack = []
        current = root
        while current is not None or stack:
            while current is not None:
                stack.append(current)
                current = current.left
            node = stack.pop()
            k -= 1
            if k == 0:
                return node.val
            current = node.right
```

</details>

## 复杂度

时间 O(h+k)，额外空间 O(h)。

## 自测

`[3,1,4,null,2]` 的第 `1` 小是 `1`，第 `2` 小是 `2`。
