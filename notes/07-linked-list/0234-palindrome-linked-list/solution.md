# 234. 回文链表

[链表](../../../README.md#07-链表) · 简单 · [力扣原题](https://leetcode.cn/problems/palindrome-linked-list/) · [力扣官方题解](https://leetcode.cn/problems/palindrome-linked-list/solutions/457059/hui-wen-lian-biao-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

判断链表里节点的值从头到尾读和从尾到头读是否相同。

## 第一步怎么想

1. 把值抄进列表就能两头比较。要省掉这份列表，问能否让链表自己从中点往外提供两边的值。单链表只能沿 `next` 走，先反转后半段即可。
2. 在 `1→2→3→2→1` 上，快指针走两步，慢指针走一步，快指针到末尾时慢指针在 `3`。从 `slow.next` 翻转，右边按 `1→2` 给出，就能与左边的 `1→2` 对齐。
3. 先找第一段尾，调用第 206 题的反转过程，比较到右半段用完为止。即使发现了不同，也先把后半段接回原样，再返回判断结果。

## 本题用到的 Python

- `fast.next is not None and fast.next.next is not None` 先检查第一步是否有效，再读取第二步。
- 把反转写成内层函数，可以用同一段逻辑翻过去和翻回来。`break` 只离开比较循环。

## 关键依据

回文条件只要求镜像位置相等，奇数长度的中点无需比较。

## 先写一小段

先写快慢指针，在 `1→2→3→2→1` 中停在 `3`。拿到 `slow.next` 后复用反转方法，只比较右半段的长度，最后练习翻回去。

## Python 3 实现 · 反转后半段比较

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def isPalindrome(self, head):
        if head is None:
            return True

        def reverse(node):
            prev = None
            while node is not None:
                following = node.next
                node.next = prev
                prev, node = node, following
            return prev

        slow = fast = head
        while fast.next is not None and fast.next.next is not None:
            slow = slow.next
            fast = fast.next.next
        second = reverse(slow.next)
        left, right = head, second
        matches = True
        while right is not None:
            if left.val != right.val:
                matches = False
                break
            left, right = left.next, right.next
        slow.next = reverse(second)
        return matches
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`1→2→3→2→1` 返回 `true`。再试 `1→2`，并确认提前发现差异时也能恢复链接。
