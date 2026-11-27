# 141. 环形链表

[链表](../../../README.md#07-链表) · 简单 · [力扣原题](https://leetcode.cn/problems/linked-list-cycle/) · [力扣官方题解](https://leetcode.cn/problems/linked-list-cycle/solutions/440042/huan-xing-lian-biao-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

判断单链表是否有环。环表示从某个节点出发沿 `next` 一直走，会回到已访问节点。

## 第一步怎么想

1. 直接走一遍时可以用集合记节点，重复遇见就有环。想省空间时，把慢指针想成跑一圈的人，快指针每回合追近一步。
2. 画 `1→2→3→4` 且 `4` 接回 `2`。同从 `1` 起步，第一轮是 `(2,3)`，第二轮 `(3,2)`，第三轮 `(4,4)`。进入环后，两者的距离每次按环长取模缩短一格，所以总有一轮相遇。
3. 初始两者本就相等，先移动再比较。快指针若能走到空，链表就有尽头。

## 本题用到的 Python

- 判断能否往前两步时，依次检查 `fast` 与 `fast.next` 为非空。
- `slow is fast` 查的是节点身份。单节点自环和两个值相同的相邻节点要分开测。

## 关键依据

两者进入环后，相对距离每轮变化一格，最终必相遇。

## 先写一小段

先只写快指针每轮走两步，在 `1→2→空` 上应一轮到空。在这个循环里加慢指针，画一组有环输入去检查何时相遇。

## Python 3 实现 · 快慢指针检测环

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def hasCycle(self, head):
        slow = fast = head
        while fast is not None and fast.next is not None:
            slow = slow.next
            fast = fast.next.next
            if slow is fast:
                return True
        return False
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

单节点指向自身应为 `true`，单节点指向空应为 `false`。

## 相关题

- [142. 环形链表 II](../0142-linked-list-cycle-ii/solution.md) · 从判断有无环推进到返回入口
