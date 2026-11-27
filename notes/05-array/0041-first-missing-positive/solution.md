# 41. 缺失的第一个正数

[普通数组](../../../README.md#05-普通数组) · 困难 · [力扣原题](https://leetcode.cn/problems/first-missing-positive/) · [力扣官方题解](https://leetcode.cn/problems/first-missing-positive/solutions/304743/que-shi-de-di-yi-ge-zheng-shu-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

找出数组中缺失的最小正整数，要求线性时间和常量额外空间。

## 第一步怎么想

1. 问答案最大会是多少。长度 `n` 的列表如果 `1` 到 `n` 都齐了，答案是 `n+1`，所以负数和大于 `n` 的值都不用安置。最朴素的集合解能回答「在不在」，但用了额外列表大小的空间。
2. 把原列表当成存放存在标记的空间。让 `1` 去下标 `0`，`2` 去 `1`。在 `[3,4,-1,1]` 中，`3` 与下标 `2` 交换，`4` 与下标 `3` 交换，换回来的 `1` 还要继续放到下标 `0`。
3. 同一个 `i` 要用 `while` 处理换回来的值，直到当前值该留在这里、越界或目标位置已是相同的值。像 `[1,1]`，第二个 `1` 没有地方可放，继续交换会一直卡住。

## 本题用到的 Python

- `1 <= x <= n` 是链式比较。用 `and` 先查范围再访问 `nums[x-1]`，越界时后半句不会执行。
- 用变量 `home` 冻结交换的目标下标。第二趟用 `enumerate(..., start=1)` 直接遍历各位置应该存的值。

## 关键依据

成功的交换至少固定一个新位置，因此交换总数至多 n 次。

## 先写一小段

先只处理 `[3,4,-1,1]` 的下标 `1`，连续交换应把 `4` 放到下标 `3`，也把换回的 `1` 放到下标 `0`。再写一趟扫描检查首个缺位。

## Python 3 实现 · 把正数放回对应下标

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def firstMissingPositive(self, nums):
        n = len(nums)
        for i in range(n):
            while 1 <= nums[i] <= n:
                home = nums[i] - 1
                if nums[home] == nums[i]:
                    break
                nums[home], nums[i] = nums[i], nums[home]

        for expected, value in enumerate(nums, start=1):
            if value != expected:
                return expected
        return n + 1
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`[3,4,-1,1]` 返回 `2`。`[1,1]` 检查重复值不会无限交换。
