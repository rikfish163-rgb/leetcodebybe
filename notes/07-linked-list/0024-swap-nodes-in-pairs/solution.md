# 24. 两两交换链表中的节点

[链表](../../../README.md#07-链表) · 中等 · [力扣原题](https://leetcode.cn/problems/swap-nodes-in-pairs/) · [力扣官方题解](https://leetcode.cn/problems/swap-nodes-in-pairs/solutions/444474/liang-liang-jiao-huan-lian-biao-zhong-de-jie-di-91/) · [我的体悟](my-notes.md)

## 题目在问什么

把每对相邻节点交换位置，最后落单的节点保留。返回新头节点。

## 第一步怎么想

1. 在纸上写 `prev→a→b→next`，目标是 `prev→b→a→next`。先明确三根需要改的箭头，再考虑改动顺序。
2. 一开始保存 `a` 与 `b`，先把 `b.next` 代表的其余链表接到 `a` 后，再连 `b→a` 与 `prev→b`。现在 `a` 是这段尾巴，它恰好成为下一对的前驱。
3. 从虚拟头重复这个局部操作。两次读取 `next` 后都必须能找到节点。用三节点链手算，第二轮无法凑成一对，第三个不动。

## 本题用到的 Python

- `first = prev.next` 保存的是对节点的引用，稍后即使改 `prev.next` 仍能访问 `first`。
- 循环条件先确认 `prev.next` 存在，再取 `prev.next.next`。

## 关键依据

每轮只改一对的链接，前驱始终指向已经处理完的部分的尾。

## 先写一小段

先只写交换 `prev→1→2→3` 里的第一对。逐个验证三根改过的指针，最后让 `prev` 指向 `1`，准备下一轮。

## Python 3 实现 · 成对重接节点

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def swapPairs(self, head):
        dummy = prev = ListNode(0, head)
        while prev.next is not None and prev.next.next is not None:
            first = prev.next
            second = first.next
            first.next = second.next
            second.next = first
            prev.next = second
            prev = first
        return dummy.next
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`1→2→3→4→5` 变为 `2→1→4→3→5`。
