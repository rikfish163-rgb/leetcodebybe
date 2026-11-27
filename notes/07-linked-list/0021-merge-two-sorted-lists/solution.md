# 21. 合并两个有序链表

[链表](../../../README.md#07-链表) · 简单 · [力扣原题](https://leetcode.cn/problems/merge-two-sorted-lists/) · [力扣官方题解](https://leetcode.cn/problems/merge-two-sorted-lists/solutions/226408/he-bing-liang-ge-you-xu-lian-biao-by-leetcode-solu/) · [我的体悟](my-notes.md)

## 题目在问什么

把两个升序链表合成一条升序链表，可以重接原有节点。

## 第一步怎么想

1. 合并 `1→4` 和 `2→3` 时，两个头中 `1` 最小，应先接它。下一轮只比较 `4` 与 `2`。因为每条链本身有序，未处理节点的最小值每次一定在某个头上。
2. 需要记「答案最后接到哪」，因此维护 `tail`。第一步时还没答案，造一个虚拟头，把第一次接法写成和后续完全一样的 `tail.next = ...`。
3. 某条链用完后，另一条的剩余部分已排序，直接整段接上。返回 `dummy.next`，跳过虚拟头的占位值。

## 本题用到的 Python

- `ListNode` 由力扣提供，`.val` 读取值，`.next` 指向下一个节点。
- 绑定 `tail = tail.next` 会移动尾指针。已经建立的 `dummy.next` 没有变化。

## 关键依据

在两个有序余段中，全局最小的剩余元素必是其中一个头。

## 先写一小段

先写一轮合并，输入是 `1→4` 与 `2→3`。检查虚拟头已连到 `1`、第一条的当前节点已到 `4`、尾指针在 `1`，再把这一轮循环起来。

## Python 3 实现 · 虚拟头与合并尾指针

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def mergeTwoLists(self, list1, list2):
        dummy = tail = ListNode(0)
        while list1 is not None and list2 is not None:
            if list1.val <= list2.val:
                tail.next = list1
                list1 = list1.next
            else:
                tail.next = list2
                list2 = list2.next
            tail = tail.next
        tail.next = list1 if list1 is not None else list2
        return dummy.next
```

</details>

## 复杂度

时间 O(m+n)，复用节点，额外空间 O(1)。

## 自测

`1→2→4` 和 `1→3→4` 合并为 `1→1→2→3→4→4`。

## 相关题

- [23. 合并 K 个升序链表](../0023-merge-k-sorted-lists/solution.md) · 把二路合并推广到 K 路
- [148. 排序链表](../0148-sort-list/solution.md) · 在链表排序中复用有序合并
