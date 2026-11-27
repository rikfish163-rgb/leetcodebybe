# 215. 数组中的第 K 个最大元素

[堆](../../../README.md#13-堆) · 中等 · [力扣原题](https://leetcode.cn/problems/kth-largest-element-in-an-array/) · [力扣官方题解](https://leetcode.cn/problems/kth-largest-element-in-an-array/solutions/307351/shu-zu-zhong-de-di-kge-zui-da-yuan-su-by-leetcod-2/) · [我的体悟](my-notes.md)

## 题目在问什么

求按降序排列后的第 `k` 个值，重复元素参与排名。下面从堆思路过渡到期望线性时间的写法。

## 第一步怎么想

1. 先想一个随手能写的办法。只保留见过的前 `k` 大，用容量为 `k` 的小顶堆，堆顶就是这些数里最小的。每轮调整的耗时最多 O(log k)。如果还想减少排序和调整，可以只确定目标排名所在的范围。
2. 第 `k` 大相当于升序下标 `len(nums)-k`。例如 `[3,2,3,1,2,4,5,5,6]` 的第 `4` 大是升序下标 `5`。选 `3` 当基准值，把数分成小于、等于、大于 `3` 三段。三段排定后，目标下标只处在一段里。
3. 用三个指针分区。`less` 是小值区的下一格，`scan` 在扫描，`greater` 是大值区左侧尚未分类的位置。把值与右边交换后，新换来的数没看过，`scan` 先别动。结束时若目标下标落入等值段，直接返回基准值。
4. 切换到目标下标所在的单侧继续，不必管另一侧是否有序。每轮随机选基准以避免固定选端点时常遇到失衡的划分。

## 本题用到的 Python

- `randrange(left,right+1)` 选出的元素下标包含左右边界。`pivot` 保存数值，列表交换不会改变它。
- `k` 只在开头换成目标下标，原地分区后就继续用这个全局下标。

## 关键依据

分区确定了等值段的全局排名区间，可以一次跳过所有同值元素。

## 先写一小段

先只写一次三路分区，手动固定基准值 `3`。打印分区后的列表与 `less,greater`，确认等值区的左右边界再用目标排名决定下一轮范围。

## Python 3 实现 · 三路分区快速选择

<details>
<summary>写过第一版后展开参考代码</summary>

```python
from random import randrange


class Solution:
    def findKthLargest(self, nums, k):
        target = len(nums) - k
        left, right = 0, len(nums) - 1
        while left <= right:
            pivot = nums[randrange(left, right + 1)]
            less, scan, greater = left, left, right
            while scan <= greater:
                if nums[scan] < pivot:
                    nums[less], nums[scan] = nums[scan], nums[less]
                    less += 1
                    scan += 1
                elif nums[scan] > pivot:
                    nums[scan], nums[greater] = nums[greater], nums[scan]
                    greater -= 1
                else:
                    scan += 1

            if target < less:
                right = less - 1
            elif target > greater:
                left = greater + 1
            else:
                return pivot
```

</details>

## 复杂度

随机分区的期望时间 O(n)，最坏 O(n²)，原地迭代的额外空间 O(1)。若要保证最坏线性，可改用「中位数的中位数」选基准。

## 自测

`[3,2,3,1,2,4,5,5,6]` 的第 `4` 大是 `4`，排名计入重复值。

## 相关题

- [347. 前 K 个高频元素](../0347-top-k-frequent-elements/solution.md) · 对比按数值选排名与按频次选排名
