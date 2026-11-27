# 114. 二叉树展开为链表

[二叉树](../../../README.md#08-二叉树) · 中等 · [力扣原题](https://leetcode.cn/problems/flatten-binary-tree-to-linked-list/) · [力扣官方题解](https://leetcode.cn/problems/flatten-binary-tree-to-linked-list/solutions/356853/er-cha-shu-zhan-kai-wei-lian-biao-by-leetcode-solu/) · [我的体悟](my-notes.md)

## 题目在问什么

原地把二叉树改成沿 `right` 指针的链，顺序与前序遍历相同，所有 `left` 最后为空。

## 第一步怎么想

1. 画根 `1`，左子树根 `2`（孩子为 `3`、`4`），右孩子 `5`。前序想要 `1,2,3,4,5`，原右子树应等左子树整段处理完才出现。
2. 当前有左子树时，在它里面沿右指针找到最右节点 `4`，把原右子树 `5` 接到那里，再把整个左子树移到当前节点的右边。现在走到 `2`，同样的操作会把 `3` 插到 `4` 之前。原右子树一直留在前序后面。
3. 每轮只安排当前节点的下一步。有左子树先找到接头、保住原右子树，再移动孩子。最后沿 `right` 继续处理下个节点。

## 本题用到的 Python

- 本题改对象字段，返回值不需要填写。调用后应从原根顺着 `.right` 检查顺序。
- 把原右子树接出去之后，才能用 `current.left` 覆盖 `current.right`。

## 关键依据

前序要求左子树整段先于原右子树，重接把原右子树放到这段之后。

## 先写一小段

先只对根做一次重接。在 `1` 的左子树为 `2(3,4)`、右孩子为 `5` 时，确认 `5` 先接到 `4` 的右边，再移动整棵左树。

## Python 3 实现 · 原地重接前序后继

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def flatten(self, root):
        current = root
        while current is not None:
            if current.left is not None:
                join = current.left
                while join.right is not None:
                    join = join.right
                join.right = current.right
                current.right = current.left
                current.left = None
            current = current.right
```

</details>

## 复杂度

时间 O(n)，寻找接点的右链总计只扫描线性次数，额外空间 O(1)。

## 自测

`[1,2,5,3,4,null,6]` 形成 `1→2→3→4→5→6`，所有左指针为空。
