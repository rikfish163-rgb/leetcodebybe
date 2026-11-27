# 19. 删除链表的倒数第 N 个结点

[链表](../../../README.md#07-链表) · 中等 · [力扣原题](https://leetcode.cn/problems/remove-nth-node-from-end-of-list/) · [力扣官方题解](https://leetcode.cn/problems/remove-nth-node-from-end-of-list/solutions/450350/shan-chu-lian-biao-de-dao-shu-di-nge-jie-dian-b-61/) · [我的体悟](my-notes.md)

## 题目在问什么

删除链表中倒数第 `n` 个结点，返回删除后的头。题目保证这个位置存在。

## 第一步怎么想

1. 如果知道总长，就能换算为正向下标。想一趟做完时，让快指针先走 `n` 步。试画 `0(虚拟头)→1→2→3→4`、`n=2`，快在 `2` 后，两者一起走到快在 `4`、慢在 `2`。
2. 被删节点是 `3`，我们正需要它前面的 `2` 来绕过它。从虚拟头起步还保证删原头时有一个前驱可改。
3. 先写 `for` 造间隔，再写 `while` 同步走到快指针的 `next` 为空。最后只改慢指针的 `next`，返回虚拟头后面的链。

## 本题用到的 Python

- `ListNode(0, head)` 建一个指向原头的占位节点。
- `for _ in range(n)` 表示动作重复 n 次，循环编号没有参与计算。

## 关键依据

快指针到达尾部时，它和慢指针之间恰隔 `n` 条边。

## 先写一小段

先在 `0→1→2→3→4` 上只写快指针先行两步，再让两者同步。到尾后确认 `slow.val==2`，然后才加入删 `3` 的重接。

## Python 3 实现 · 虚拟头与固定指针间距

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def removeNthFromEnd(self, head, n):
        dummy = ListNode(0, head)
        fast = slow = dummy
        for _ in range(n):
            fast = fast.next
        while fast.next is not None:
            fast = fast.next
            slow = slow.next
        slow.next = slow.next.next
        return dummy.next
```

</details>

## 复杂度

时间 O(L)，额外空间 O(1)。

## 自测

`1→2` 删除倒数第 `2` 个后只剩 `2`。虚拟头覆盖删除头节点的情况。
