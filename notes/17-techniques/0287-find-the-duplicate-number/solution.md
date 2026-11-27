# 287. 寻找重复数

[技巧](../../../README.md#17-技巧) · 中等 · [力扣原题](https://leetcode.cn/problems/find-the-duplicate-number/) · [力扣官方题解](https://leetcode.cn/problems/find-the-duplicate-number/solutions/261119/xun-zhao-zhong-fu-shu-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

数组长度为 `n+1`，元素都在 `[1,n]`，只有一个数重复。找出它，保持数组不变并只用常量额外空间。

## 第一步怎么想

1. 先试把每个下标当成一个节点，让它指向 `nums[i]`。`[1,3,4,2,2]` 从下标 `0` 走，得到 `0→1→3→2→4→2…`。所有箭头都指向合法下标，有限个节点迟早形成环。
2. 入口 `2` 同时被环外的 `3` 和环内的 `4` 指向，所以值 `2` 在数组里至少出现两次。因为数字从 `1` 起，没人指向 `0`，从 `0` 出发前面总有一段环外路径。得到环入口就是得到唯一重复数。
3. 使用第 142 题两阶段。`nums[slow]` 走一步，`nums[nums[fast]]` 走两步，先让它们在环内相遇，再把一个指针放回 `0`，同步一步找入口。

## 本题用到的 Python

- 这里变量存整数下标，判断是否相遇用 `==`。
- 先移动再检查，才不会把两个都在初始下标 `0` 当作有效相遇。

## 关键依据

值都在 `[1,n]`，下标 `0` 无入边。可达环入口有来自环内和环外的前驱，因此其值一定重复。

## 先写一小段

先只写 `next(i)=nums[i]` 的查表动作，从 `0` 连续走六步。画出入口 `2` 后，把单步替换为快慢各走不同步数，再写相遇后的同步循环。

## Python 3 实现 · 把下标和值视作链表找环入口

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def findDuplicate(self, nums):
        slow = fast = 0
        while True:
            slow = nums[slow]
            fast = nums[nums[fast]]
            if slow == fast:
                break

        from_start = 0
        while from_start != slow:
            slow = nums[slow]
            from_start = nums[from_start]
        return from_start
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)，无需修改输入。

## 自测

`[1,3,4,2,2]` 沿下标走成 `0→1→3→2→4→2`，返回 `2`。
