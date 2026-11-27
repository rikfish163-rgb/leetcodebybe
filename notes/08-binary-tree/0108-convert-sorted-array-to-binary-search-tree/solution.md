# 108. 将有序数组转换为二叉搜索树

[二叉树](../../../README.md#08-二叉树) · 简单 · [力扣原题](https://leetcode.cn/problems/convert-sorted-array-to-binary-search-tree/) · [力扣官方题解](https://leetcode.cn/problems/convert-sorted-array-to-binary-search-tree/solutions/312607/jiang-you-xu-shu-zu-zhuan-huan-wei-er-cha-sou-s-33/) · [我的体悟](my-notes.md)

## 题目在问什么

将严格递增的有序数组转成一棵高度平衡的二叉搜索树，返回任意一种合法结果。

## 第一步怎么想

1. 对 `[-10,-3,0,5,9]`，想找一个值让左边更小、右边更大且两边数量接近。取中间的 `0`，左边还剩 `[-10,-3]`，右边还剩 `[5,9]`。
2. 每一半也是一份更小的有序数组，重复选中点。定义 `build(left,right)` 构造闭区间内的子树。空区间对应没有孩子，区间只剩一项就建一个叶子。
3. 用下标传下去，不用给左右各复制一份列表。本层建根，再用递归接上两棵子树，最后返回根。

## 本题用到的 Python

- `mid = (left + right) // 2` 用整除得到整数下标。偶数长度时取任意一个中间位置都可平衡。
- `TreeNode(nums[mid])` 创建有这个值的节点，之后给 `.left`、`.right` 赋返回的子树根。

## 关键依据

中点两侧的键分别更小和更大，且区间长度最多相差一。

## 先写一小段

先写一个接收 `left,right` 的函数，`[0,-1]` 返回空，`[0,0]` 只建一个根。然后在建根后递归接 `mid` 两侧。

## Python 3 实现 · 用中点构造平衡搜索树

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def sortedArrayToBST(self, nums):
        def build(left, right):
            if left > right:
                return None
            mid = (left + right) // 2
            node = TreeNode(nums[mid])
            node.left = build(left, mid - 1)
            node.right = build(mid + 1, right)
            return node

        return build(0, len(nums) - 1)
```

</details>

## 复杂度

时间 O(n)，递归空间 O(log n)，另计结果节点。

## 自测

`[-10,-3,0,5,9]` 构造后中序应还原原数组，各节点左右高度差不超过 `1`。
