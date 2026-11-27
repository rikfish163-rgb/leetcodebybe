# 283. 移动零

[双指针](../../../README.md#02-双指针) · 简单 · [力扣原题](https://leetcode.cn/problems/move-zeroes/) · [力扣官方题解](https://leetcode.cn/problems/move-zeroes/solutions/489622/yi-dong-ling-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

原地把所有零移到末尾，保持非零元素的相对顺序。调用者会检查传入列表本身。

## 第一步怎么想

1. 先用手将 `[0,1,0,3,12]` 的非零值依序抄到纸上，得到 `[1,3,12]`，再补零。这个操作只需要知道「下个值应抄到哪里」。
2. 用 `read` 读原列表，用 `write` 指向下一个写入位置。读到 `1` 写到下标 `0`，读到 `3` 写到 `1`。每个读到的值最多产生一次写入，`write` 不会超前覆盖未读取的数据。
3. 第一趟结束，`write=3`。从这个位置补零到末尾。把「收集非零」和「补零」写成两段循环，分别检查更容易。

## 本题用到的 Python

- `nums[write] = value` 改的是现有列表。`nums = [...]` 只会让函数里的变量绑定到另一个列表。
- `range(write, len(nums))` 包含 `write`，终点 `len(nums)` 不包含。

## 关键依据

写指针前的元素是已扫描前缀中按原顺序出现的所有非零值。

## 先写一小段

先写一趟只抄非零值的循环，每写一次给 `write` 加一。用 `[0,2,0,3]` 检查前 `write` 项已经是 `[2,3]`，再从 `write` 开始补零。

## Python 3 实现 · 读写双指针

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def moveZeroes(self, nums):
        write = 0
        for read in range(len(nums)):
            if nums[read] != 0:
                nums[write] = nums[read]
                write += 1
        for i in range(write, len(nums)):
            nums[i] = 0
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`[0,1,0,3,12]` 变为 `[1,3,12,0,0]`。再测全零数组。
