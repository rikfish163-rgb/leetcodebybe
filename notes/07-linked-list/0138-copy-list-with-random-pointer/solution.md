# 138. 随机链表的复制

[链表](../../../README.md#07-链表) · 中等 · [力扣原题](https://leetcode.cn/problems/copy-list-with-random-pointer/) · [力扣官方题解](https://leetcode.cn/problems/copy-list-with-random-pointer/solutions/889166/fu-zhi-dai-sui-ji-zhi-zhen-de-lian-biao-rblsf/) · [我的体悟](my-notes.md)

## 题目在问什么

复制一条除了 `next` 还有 `random` 链接的链表。新链表的链接应指向副本中的节点。

## 第一步怎么想

1. 假设第一个节点的 `random` 指向第三个。复制第一个时，第三个副本可能还没建好。先只复制节点，再连所有指针，就不必处理顺序问题。
2. 用字典把「原节点 → 副本」对应起来。即使两个节点都写 `7`，它们仍是两个对象。比如第一个 `7` 指到第二个 `7`，映射能分别找到它们的副本。
3. 第一遍顺着 `next` 建字典。第二遍读出每个原节点的 `next` 和 `random`，找到对应的副本并赋给新节点，最后返回原头的副本。

## 本题用到的 Python

- 力扣的本题节点是 `Node`，可以用 `Node(value)` 只创建值，后续再分别赋链接。
- 普通节点对象可作字典键。`copies.get(node.random)` 在原指针为空时返回 `None`。

## 关键依据

原节点身份唯一，即使多个节点的值一样也能正确区分指向。

## 先写一小段

先为两个同值节点各建一个新节点，检查 `len(copies)==2`。接着只连第一个副本的 `random`，它应指向第二个副本，再把连线推广到整条链。

## Python 3 实现 · 用映射连接复制节点

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def copyRandomList(self, head):
        copies = {}
        node = head
        while node is not None:
            copies[node] = Node(node.val)
            node = node.next

        node = head
        while node is not None:
            clone = copies[node]
            clone.next = copies.get(node.next)
            clone.random = copies.get(node.random)
            node = node.next
        return copies.get(head)
```

</details>

## 复杂度

平均时间 O(n)，额外空间 O(n)，另计结果节点。

## 自测

构造两个同值节点，令第一个 `random` 指向第二个，第二个指向自身。副本也应保留这两条关系。
