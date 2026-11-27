# 226. 翻转二叉树

[二叉树](../../../README.md#08-二叉树) · 简单 · [力扣原题](https://leetcode.cn/problems/invert-binary-tree/) · [力扣官方题解](https://leetcode.cn/problems/invert-binary-tree/solutions/415160/fan-zhuan-er-cha-shu-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

将整棵二叉树沿中线翻转，返回翻转后的根。

## 第一步怎么想

1. 根 `4` 有左子树 `2→左孩子1` 和右孩子 `7`。只在根处交换后，`2` 虽到右边，`1` 还是 `2` 的左孩子。镜像还需要每棵子树自己翻一次。
2. 假想一个函数已经会翻一小棵树。对当前根，先让它分别翻好左右子树，随后把两棵新子树换位置。对一棵空树，这个函数什么都不用做，返回 `None` 即可。
3. 给函数明确一句承诺「返回镜像后的子树根」。递归调用解决更小的问题，本层只接回两个结果，然后返回当前根。

## 本题用到的 Python

- `self.invertTree(...)` 调用当前对象的同一个方法，参数缩小为一棵子树。
- 多目标赋值会先算完右侧再写左侧。两次递归取到的都是当前根原有的左右孩子。

## 关键依据

整棵树的镜像由两个子树的镜像和交换位置共同构成。

## 先写一小段

先写空树直接返回，再挑一个根有两个叶子的树手动交换两个孩子。把取孩子的那两行换成递归调用，就能让两边各自先翻。

## Python 3 实现 · 递归交换左右孩子

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def invertTree(self, root):
        if root is None:
            return None
        left = self.invertTree(root.left)
        right = self.invertTree(root.right)
        root.left, root.right = right, left
        return root
```

</details>

## 复杂度

时间 O(n)，递归空间 O(h)。

## 自测

`[4,2,7,1,3,6,9]` 变成 `[4,7,2,9,6,3,1]`。
