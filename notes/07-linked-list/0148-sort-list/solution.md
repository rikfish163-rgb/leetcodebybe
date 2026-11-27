# 148. 排序链表

[链表](../../../README.md#07-链表) · 中等 · [力扣原题](https://leetcode.cn/problems/sort-list/) · [力扣官方题解](https://leetcode.cn/problems/sort-list/solutions/492301/pai-xu-lian-biao-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

把链表按升序排序。下面用迭代归并满足 O(n log n) 时间和 O(1) 额外空间。

## 第一步怎么想

1. 先把单节点当作排好序的小段。`4→2→1→3→2` 第一轮做相邻两段合并，得到 `2→4 | 1→3 | 2`；第二轮得到 `1→2→3→4 | 2`；第三轮全部有序。
2. 这就有了外层状态 `size=1,2,4,…`。每轮要从剩余链连续切两段 `size` 长的块。切断末端的 `next`，让两段能用第 21 题的方式合并，另外保存下一组的起点。
3. 每轮从虚拟头的下一位置重新扫描。尾指针跟着合并前进，把新段直接挂回去。先用奇数长度的例子检查最后找不到右段时，左段仍会完整追加。

## 本题用到的 Python

- 在函数里 `def cut(start, size)` 把常见的「断链并返回下一段」写成一个动作。原段的开始仍由调用处保存。
- `size *= 2` 让每轮最多合并两倍长。虚拟头复用，切分和合并都只改 `next`。

## 关键依据

一轮开始时每段已经有序，合并后有序段的长度上限翻倍。

## 先写一小段

先实现 `cut`，把 `4→2→1` 的前两点切下，再单测两段各有序时能合并。最后才用 `size *= 2` 将两种操作循环组合。

## Python 3 实现 · 自底向上归并排序

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def sortList(self, head):
        def cut(start, size):
            if start is None:
                return None
            for _ in range(size - 1):
                if start.next is None:
                    break
                start = start.next
            rest = start.next
            start.next = None
            return rest

        length = 0
        node = head
        while node is not None:
            length += 1
            node = node.next

        dummy = ListNode(0, head)
        size = 1
        while size < length:
            tail, current = dummy, dummy.next
            while current is not None:
                left = current
                right = cut(left, size)
                current = cut(right, size)
                while left is not None and right is not None:
                    if left.val <= right.val:
                        tail.next = left
                        left = left.next
                    else:
                        tail.next = right
                        right = right.next
                    tail = tail.next
                tail.next = left if left is not None else right
                while tail.next is not None:
                    tail = tail.next
            size *= 2
        return dummy.next
```

</details>

## 复杂度

时间 O(n log n)，迭代版额外空间 O(1)。

## 自测

`4→2→1→3→2` 得到 `1→2→2→3→4`，检查最后一段不足步长时的接法。
