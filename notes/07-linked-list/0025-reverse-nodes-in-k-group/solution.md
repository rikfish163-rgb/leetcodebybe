# 25. K 个一组翻转链表

[链表](../../../README.md#07-链表) · 困难 · [力扣原题](https://leetcode.cn/problems/reverse-nodes-in-k-group/) · [力扣官方题解](https://leetcode.cn/problems/reverse-nodes-in-k-group/solutions/248591/k-ge-yi-zu-fan-zhuan-lian-biao-by-leetcode-solutio/) · [我的体悟](my-notes.md)

## 题目在问什么

每 `k` 个节点为一组反转单链表，不足 `k` 的末尾保留原序。

## 第一步怎么想

1. 把 `1→2→3→4→5`、`k=3` 切出第一组。反转前先找到第三个节点 `3` 并记住接下来从 `4` 开始。没凑满的一组保持原样，所以计数要在改箭头之前。
2. 组内用第 206 题的方法。令 `prev` 从 `4` 开始，第一次就把 `1.next` 接到 `4`，得到组尾。再翻 `2`、`3` 的指向，组前驱接到 `3`。
3. 给组前驱一个变量 `before`，翻完后移到旧组头 `1`，下一轮从它的后面找三项。末尾只有 `4,5`，找尾时触空，立即返回。

## 本题用到的 Python

- `is` 可以用来判断组内指针是否到达提前保存的 `after` 节点。
- 虚拟头只创建一次。每个原节点只重接链接，就能写出常量额外空间版本。

## 关键依据

反转前已经确认本组完整，旧组头反转后成为新组尾。

## 先写一小段

先写一个从组前驱向后找 `k` 次的小循环。剩两个节点时查找 `k=3` 应触空且没有改链。确认后才把第 206 题的反转加进完整组。

## Python 3 实现 · 确认完整分组后原地反转

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def reverseKGroup(self, head, k):
        dummy = before = ListNode(0, head)
        while True:
            end = before
            for _ in range(k):
                end = end.next
                if end is None:
                    return dummy.next
            after = end.next
            old_head = before.next
            current, prev = old_head, after
            while current is not after:
                following = current.next
                current.next = prev
                prev, current = current, following
            before.next = end
            before = old_head
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`1→2→3→4→5`、`k=3` 得到 `3→2→1→4→5`。
