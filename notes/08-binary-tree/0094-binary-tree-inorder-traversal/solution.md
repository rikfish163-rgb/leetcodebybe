# 94. 二叉树的中序遍历

[二叉树](../../../README.md#08-二叉树) · 简单 · [力扣原题](https://leetcode.cn/problems/binary-tree-inorder-traversal/) · [力扣官方题解](https://leetcode.cn/problems/binary-tree-inorder-traversal/solutions/412886/er-cha-shu-de-zhong-xu-bian-li-by-leetcode-solutio/) · [我的体悟](my-notes.md)

## 题目在问什么

返回二叉树的中序遍历结果。中序的访问顺序是左子树、根、右子树。

## 第一步怎么想

1. 拿根 `2`、左孩子 `1`、右孩子 `3` 来看。根暂时不能读，先走到左边。读完 `1` 之后还得回到 `2`，说明走左边时要把没读的节点记下来。
2. 最新存入的节点最先回来，适合用栈。先压 `2` 和 `1`，左边为空后弹 `1` 并把 `current` 移到它的右孩子。右边也为空，就接着弹 `2`，再处理 `3`。
3. 外层处理「还有当前节点或栈里仍有人」。内层只管一路向左压栈。退出内层时，栈顶就是下一位可以读的节点。

## 本题用到的 Python

- Python 列表的 `append` 和 `pop()` 都在末尾操作，可以当栈。`if stack` 表示它还没有空。
- `current is not None` 说明还可以访问当前节点的 `.left` 或 `.right`。

## 关键依据

被弹出的节点的左子树已遍历完，右子树还没开始。

## 先写一小段

先写「一路向左入栈」，对根 `2`、左孩子 `1` 确认栈里依序是 `2,1`。弹出 `1` 后再写 `current=node.right`，把这一步接进外层循环。

## Python 3 实现 · 显式栈实现中序遍历

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def inorderTraversal(self, root):
        stack = []
        answer = []
        current = root
        while current is not None or stack:
            while current is not None:
                stack.append(current)
                current = current.left
            node = stack.pop()
            answer.append(node.val)
            current = node.right
        return answer
```

</details>

## 复杂度

时间 O(n)，额外空间 O(h)，h 为树高。

## 自测

层序 `[1,null,2,3]` 得到 `[1,3,2]`。

## 相关题

- [230. 二叉搜索树中第 K 小的元素](../0230-kth-smallest-element-in-a-bst/solution.md) · 利用搜索树的中序顺序提前停止遍历
