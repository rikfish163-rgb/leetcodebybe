# 15. 三数之和

[双指针](../../../README.md#02-双指针) · 中等 · [力扣原题](https://leetcode.cn/problems/3sum/) · [力扣官方题解](https://leetcode.cn/problems/3sum/solutions/284681/san-shu-zhi-he-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

找出所有和为零的三元组，每组用三个不同位置，按数值去重。

## 第一步怎么想

1. 从三层枚举开始想。固定一个数以后，剩下的问题就变成「哪两个数能凑出它的相反数」。如果能更快找到这对，内层就不必枚举所有组合。
2. 先排序。用 `[-2,0,1,1,2]` 固定 `-2`，两端 `0` 和 `2` 命中。之后缩到两个 `1`，又命中一次。如果某轮和偏小，左端只能向右找更大的数。如果和偏大，右端只能向左找更小的数。
3. 把三件事分开写。外层跳过相邻的相同首项。内层用和的符号决定移动哪一侧。命中后先保存这组，再移动并跳过重复值。用 `[0,0,0,0]` 检查只输出一次。

## 本题用到的 Python

- `nums.sort()` 原地排序，这里题目允许改传入列表。`range(len(nums)-2)` 给后面留两个位置。
- `append([a,b,c])` 每次保存一个新列表。去重循环用 `left < right and ...` 先检查还能否比较。

## 关键依据

固定首项后，增大左指针只会让和变大或持平，减小右指针只会让和变小或持平。

## 先写一小段

先只固定 `-2`，在 `[0,1,1,2]` 上写出左右指针寻找和为 `2` 的两端。能找到 `[0,2]` 和 `[1,1]` 后，再加枚举首项与去重。

## Python 3 实现 · 排序后固定一项

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def threeSum(self, nums):
        nums.sort()
        answer = []
        for i in range(len(nums) - 2):
            if i > 0 and nums[i] == nums[i - 1]:
                continue
            left, right = i + 1, len(nums) - 1
            while left < right:
                total = nums[i] + nums[left] + nums[right]
                if total < 0:
                    left += 1
                elif total > 0:
                    right -= 1
                else:
                    answer.append([nums[i], nums[left], nums[right]])
                    left += 1
                    right -= 1
                    while left < right and nums[left] == nums[left - 1]:
                        left += 1
                    while left < right and nums[right] == nums[right + 1]:
                        right -= 1
        return answer
```

</details>

## 复杂度

时间 O(n²)，双指针额外空间 O(1)，另计排序栈和返回结果。

## 自测

`[-1,0,1,2,-1,-4]` 得到 `[-1,-1,2]` 和 `[-1,0,1]`。首项也要去重。
