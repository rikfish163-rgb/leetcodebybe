# 199. 二叉树的右视图

[二叉树](../../../README.md#08-二叉树) · 中等 · [力扣原题](https://leetcode.cn/problems/binary-tree-right-side-view/) · [力扣官方题解](https://leetcode.cn/problems/binary-tree-right-side-view/solutions/213494/er-cha-shu-de-you-shi-tu-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

从二叉树的右侧看，返回从顶到底每层能看到的一个节点。

## 第一步怎么想

1. 画 `[1,2,3,null,5]`。第二层从右看见 `3`，第三层右子树没有节点，左子树的 `5` 露了出来。因而每层都应选实际存在的最右节点。
2. 用第 102 题的办法按层从左到右扫，一层的最后一个节点就是所求。第二层的队列顺序是 `2,3`，这一层弹两次，最后弹出的为 `3`。
3. 每轮固定队列长度，按左、右顺序加入孩子。弹完这一层以后，循环变量 `node` 仍指着最后的节点，直接加它的值。

## 本题用到的 Python

- `while queue` 保证每轮至少处理一个节点，访问层末尾时 `node` 一定存在。
- 列表答案每层只追加一个值，队列才负责保存尚待访问的节点。

## 关键依据

同层按左右位置入队，最后出队的节点是最右侧实际存在的节点。

## 先写一小段

先复用第 102 题的按层循环。在 `2,3` 同层时，确认内层跑完后 `node` 仍指向 `3`，再每层只收一次结果。

## Python 3 实现 · 层序遍历取每层最后节点

<details>
<summary>写过第一版后展开参考代码</summary>

```python
from collections import deque


class Solution:
    def rightSideView(self, root):
        if root is None:
            return []
        queue = deque([root])
        answer = []
        while queue:
            for _ in range(len(queue)):
                node = queue.popleft()
                if node.left is not None:
                    queue.append(node.left)
                if node.right is not None:
                    queue.append(node.right)
            answer.append(node.val)
        return answer
```

</details>

## 复杂度

时间 O(n)，额外空间 O(w)，另计输出。

## 自测

`[1,2,3,null,5]` 返回 `[1,3,5]`，下一层可以从左子树露出。
