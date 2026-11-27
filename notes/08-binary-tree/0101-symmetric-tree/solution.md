# 101. 对称二叉树

[二叉树](../../../README.md#08-二叉树) · 简单 · [力扣原题](https://leetcode.cn/problems/symmetric-tree/) · [力扣官方题解](https://leetcode.cn/problems/symmetric-tree/solutions/268109/dui-cheng-er-cha-shu-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

判断二叉树左右两侧是否镜像对称。

## 第一步怎么想

1. 先比较根的左右节点。接下来应该比哪一对？在对称树里，左子树最靠外的是 `left.left`，右子树最靠外的是 `right.right`。把外侧配外侧，内侧配内侧。
2. 试试左右根都是 `2`，左边只有右孩子 `3`，右边也只有右孩子 `3`。如果只比每层节点值会误判。外侧这一对里有一个空、一个 `3`，已经可知不对称。
3. 写 `match(left,right)` 处理一对子树。先解决空节点和根值，然后把镜像配对交给两次更小的 `match` 调用，两次都通过才成功。

## 本题用到的 Python

- 在「至少一个为空」的分支用 `return left is right`，两者都为 `None` 才会相等。
- `A and B` 在 `A` 已为假时跳过 `B`，第一次失败就能返回。

## 关键依据

镜像要求左边的左孩子与右边的右孩子对应。

## 先写一小段

先实现一对节点的三种直接判断。两者均空为真、只有一个空或值不等为假。用两个值相同的根接不同侧的孩子，验证下一层优先比较外侧。

## Python 3 实现 · 成对比较镜像子树

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def isSymmetric(self, root):
        def match(left, right):
            if left is None or right is None:
                return left is right
            if left.val != right.val:
                return False
            return match(left.left, right.right) and match(left.right, right.left)

        return root is None or match(root.left, root.right)
```

</details>

## 复杂度

时间 O(n)，递归空间 O(h)。

## 自测

`[1,2,2,null,3,null,3]` 返回 `false`，虽然同层的值相同。
