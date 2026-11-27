# 2. 两数相加

[链表](../../../README.md#07-链表) · 中等 · [力扣原题](https://leetcode.cn/problems/add-two-numbers/) · [力扣官方题解](https://leetcode.cn/problems/add-two-numbers/solutions/435246/liang-shu-xiang-jia-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

两个非负整数以链表逆序存储，每节点是一位。从个位开始逐位相加，返回同样形式的和。

## 第一步怎么想

1. 把 `9→9` 与 `1` 当成竖式 `99+1`。第一位总和 `10`，写下 `0` 并把 `1` 进到下一位。第二条链已经结束，下一位就把缺的数位当 `0`。
2. 第二位仍为 `9+0+1=10`。两条链之后都为空，进位还是 `1`，所以还有一轮要写。这告诉我们循环继续条件是「任一节点可用或仍有进位」。
3. 为结果建虚拟头并维护尾指针。循环每轮读一位，拆成新进位和当前数字，再创建一个结果节点，用 `tail` 接上。

## 本题用到的 Python

- `carry, digit = divmod(total, 10)` 同时得到整数商和余数，分别对应进位和这一位的值。
- 进位和节点读取放在同一个循环。仅在节点存在时访问它的值并移动它。

## 关键依据

反向存储使进位方向与遍历方向一致。

## 先写一小段

先写 `divmod(9+1,10)` 并把商、余数分别绑定给 `carry`、`digit`。然后补两条链中可能缺位的读取，再把这一列的加法重复到无进位为止。

## Python 3 实现 · 逐位相加维护进位

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def addTwoNumbers(self, l1, l2):
        dummy = tail = ListNode(0)
        carry = 0
        while l1 is not None or l2 is not None or carry:
            total = carry
            if l1 is not None:
                total += l1.val
                l1 = l1.next
            if l2 is not None:
                total += l2.val
                l2 = l2.next
            carry, digit = divmod(total, 10)
            tail.next = ListNode(digit)
            tail = tail.next
        return dummy.next
```

</details>

## 复杂度

时间 O(max(m,n))，额外空间 O(1)，另计结果节点。

## 自测

`9→9` 加 `1` 得到 `0→0→1`，最后的进位需要新节点。
