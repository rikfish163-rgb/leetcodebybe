# 160. 相交链表

[链表](../../../README.md#07-链表) · 简单 · [力扣原题](https://leetcode.cn/problems/intersection-of-two-linked-lists/) · [力扣官方题解](https://leetcode.cn/problems/intersection-of-two-linked-lists/solutions/811625/xiang-jiao-lian-biao-by-leetcode-solutio-a8jn/) · [我的体悟](my-notes.md)

## 题目在问什么

返回两个单链表首次共用的节点。没有共享节点时返回 `None`。

## 第一步怎么想

1. 画成两条独有前缀接一条公共后缀。比如 A 独有 `a`，B 独有 `b→c`，都接到 `x→y`。直接同时走时，它们相差一步到 `x`。
2. 先想怎么让两个起点对齐。可以先量长度，也可以让每个指针走一次 A、一次 B，先后顺序相反。两个都会先跨过长度等于两条独有前缀长度之和的路，再处在相同的共享位置。用例子手推 A 指针 `a,x,y,空,b,c,x`，B 指针 `b,c,x,y,空,a,x`。
3. 一次循环只做一步。每个指针为空时，下一步换到另一个头。每轮开头比较节点身份，两个指针也可能同时到空，那就是无交点。

## 本题用到的 Python

- `left is right` 比较两个引用是否指向同一对象，两个节点值相等无法证明相交。
- `head_b if left is None else left.next` 是条件表达式，只有选中的一支会被计算，避免访问 `None.next`。

## 关键依据

换头后两条路径先后都经过两条各自独有的前缀，相交时在同一步到达共享后缀。

## 先写一小段

先用纸画两条共享尾巴的链，写出一个指针为空后下一步要去哪。把这条「一步动作」分别应用给两个变量，再加 `while` 与身份比较。

## Python 3 实现 · 双指针换头抵消长度差

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def getIntersectionNode(self, headA, headB):
        left, right = headA, headB
        while left is not right:
            left = headB if left is None else left.next
            right = headA if right is None else right.next
        return left
```

</details>

## 复杂度

时间 O(m+n)，额外空间 O(1)。

## 自测

两个内容同为 `[1,2]` 但独立创建的链表应返回空。比较节点身份。
