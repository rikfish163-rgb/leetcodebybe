# 142. 环形链表 II

[链表](../../../README.md#07-链表) · 中等 · [力扣原题](https://leetcode.cn/problems/linked-list-cycle-ii/) · [力扣官方题解](https://leetcode.cn/problems/linked-list-cycle-ii/solutions/441131/huan-xing-lian-biao-ii-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

若链表有环，返回第一个进入环的节点。无环返回 `None`，链表保持原样。

## 第一步怎么想

1. 用第 141 题的方法找到相遇点，先别返回。假设头到入口有 `a` 步、入口到相遇点走 `b` 步、环长为 `L`。相遇时快指针多走整数圈，且快指针走的是慢指针的两倍，所以慢指针总步数 `a+b` 加若干整圈也是 `L` 的倍数。
2. 用刚才 `1→2→3→4→2` 的例子，慢指针在 `4` 处相遇。从 `4` 再走 `a=1` 步到入口 `2`，从头 `1` 走同样一步也到 `2`。一般地，沿环走 `a` 步后，偏移 `b+a` 恰好回到入口。
3. 分成两段代码。第一段快慢追赶，若有会合就保留 `slow`。第二段让头指针和 `slow` 同速向前，第一次相等时返回。

## 本题用到的 Python

- `while ... else` 的 `else` 在循环自然结束时运行，遇 `break` 就跳过。这里自然结束表示快指针到空。
- 第二段用 `is not` 比较节点身份，先判断再移动，入口恰为头节点时也正确。

## 关键依据

若入口前长 `a`、入口到相遇点沿环距离 `b`，则 `a+b` 是环长的整数倍。

## 先写一小段

先复用找环代码，暂时返回相遇点。给 `1→2→3→4→2` 时应停在 `4`。然后把头和相遇点当两个起点，写同步一步的第二个循环。

## Python 3 实现 · 相遇后定位环入口

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def detectCycle(self, head):
        slow = fast = head
        while fast is not None and fast.next is not None:
            slow = slow.next
            fast = fast.next.next
            if slow is fast:
                break
        else:
            return None

        from_head = head
        while from_head is not slow:
            from_head = from_head.next
            slow = slow.next
        return from_head
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`3→2→0→-4` 且尾部回到 `2` 时，返回值为 `2` 的那个节点。

## 相关题

- [287. 寻找重复数](../../17-techniques/0287-find-the-duplicate-number/solution.md) · 把找环入口迁移到下标和数组值构成的链
