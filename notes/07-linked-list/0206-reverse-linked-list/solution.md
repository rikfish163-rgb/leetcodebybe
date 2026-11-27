# 206. 反转链表

[链表](../../../README.md#07-链表) · 简单 · [力扣原题](https://leetcode.cn/problems/reverse-linked-list/) · [力扣官方题解](https://leetcode.cn/problems/reverse-linked-list/solutions/551596/fan-zhuan-lian-biao-by-leetcode-solution-d1k2/) · [我的体悟](my-notes.md)

## 题目在问什么

把单链表的所有 `next` 指向反过来，返回新头节点。

## 第一步怎么想

1. 先画 `1→2→3→空`。想让 `1` 成为尾，就要把它的 `next` 指向空。动手之前问「接下来去哪儿」，先存下 `2`，否则原来的后半条链就找不到了。
2. 改完 `1`，手上有两段链。`prev` 指向已经反转的 `1→空`，`current` 指向 `2→3→空`。下一轮让 `2` 指向 `prev`，再把它当作新的前缀头。
3. 每轮固定四个动作。存后继，反转一根箭头，更新前缀头，继续处理后继。待处理部分为空时，新头就在 `prev`。

## 本题用到的 Python

- `current = following` 只是移动本地引用，`current.next = prev` 才会改变节点间的链接。
- `None` 表示没有节点。在检查 `current is not None` 后才能读取它的 `.next`。

## 关键依据

旧后继在改指针前保存，保证还能继续遍历未处理部分。

## 先写一小段

先只反转 `1→2` 的第一根箭头。检查 `prev` 已指向 `1→空`，而 `current` 还能指到 `2`。把这一次改接放进循环。

## Python 3 实现 · 逐个反转 `next`

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def reverseList(self, head):
        prev = None
        current = head
        while current is not None:
            following = current.next
            current.next = prev
            prev = current
            current = following
        return prev
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`1→2→3` 变成 `3→2→1→空`。旧头的 `next` 应为空。

## 相关题

- [25. K 个一组翻转链表](../0025-reverse-nodes-in-k-group/solution.md) · 把整条链的反转改成指定长度的分组反转
