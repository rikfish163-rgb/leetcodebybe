# 23. 合并 K 个升序链表

[链表](../../../README.md#07-链表) · 困难 · [力扣原题](https://leetcode.cn/problems/merge-k-sorted-lists/) · [力扣官方题解](https://leetcode.cn/problems/merge-k-sorted-lists/solutions/219756/he-bing-kge-pai-xu-lian-biao-by-leetcode-solutio-2/) · [我的体悟](my-notes.md)

## 题目在问什么

把 `k` 条升序链表合并成一条升序链表，返回合并后的头节点。

## 第一步怎么想

1. 第 21 题每轮选两个头里的最小值，现在要选 `k` 个头里的最小值。若每次都线性扫一遍所有链表，绝大多数头在下一轮根本没变化。
2. 用小顶堆存各条链表当前可选的头。比如 `1→4`、`2→3` 与 `0→5`，先从堆拿 `0`，随后只有第三条链的头被换为 `5`，其他两个继续等在堆里。
3. 将每个候选记成 `(值, 链表编号, 节点)`。出堆就接到答案尾，保存它的后继入堆。每条链同一时刻至多有一个候选，所以相同值可以用编号区分。

## 本题用到的 Python

- `heapq.heappop` 会弹出最小元素。Python 元组按第一项、第二项等依次比较，编号避免直接比较节点对象。
- `heapq.heapify(heap)` 会把现有列表就地变成堆。堆列表只保证顶端最小，内部不用整体排序。

## 关键依据

每条链表在堆中至多有一个节点，整个未处理集合的最小值就在堆顶。

## 先写一小段

先把两个同为 `1` 的表头连同不同编号放进堆，再弹一次。确认可以取出最小编号而无需比较节点。然后练习只补它所属链的下一个节点。

## Python 3 实现 · 小顶堆合并有序链表

<details>
<summary>写过第一版后展开参考代码</summary>

```python
import heapq


class Solution:
    def mergeKLists(self, lists):
        heap = []
        for index, node in enumerate(lists):
            if node is not None:
                heap.append((node.val, index, node))
        heapq.heapify(heap)

        dummy = tail = ListNode(0)
        while heap:
            _, index, node = heapq.heappop(heap)
            if node.next is not None:
                heapq.heappush(heap, (node.next.val, index, node.next))
            tail.next = node
            tail = node
        return dummy.next
```

</details>

## 复杂度

总节点为 N、链表数为 k。时间 O(k + N log(k+1))，额外空间 O(k)。

## 自测

`[[1,4,5],[1,3,4],[2,6],[]]` 合为 `[1,1,2,3,4,4,5,6]`。
