# 295. 数据流的中位数

[堆](../../../README.md#13-堆) · 困难 · [力扣原题](https://leetcode.cn/problems/find-median-from-data-stream/) · [力扣官方题解](https://leetcode.cn/problems/find-median-from-data-stream/solutions/961062/shu-ju-liu-de-zhong-wei-shu-by-leetcode-ktkst/) · [我的体悟](my-notes.md)

## 题目在问什么

让数据流支持添加整数和随时查询中位数。元素个数为偶数时取中间两项的平均值。

## 第一步怎么想

1. 把已有值在纸上排成 `[较小一半 | 较大一半]`，中位数只看分界线。比如 `1,2,3` 可以分成 `[1,2] | [3]`，下一次查询只需左边的最大值 `2`。
2. 左侧需要快速取最大，右侧快速取最小，使用两个堆。让左堆和右堆等大，或者左边多一项。新值先与左侧最大值比，选择该进哪边，再把中间的一个值搬去另一边平衡。
3. 手算依次加入 `3,1,2`。加 `1` 后左边太多，把最大的 `3` 搬到右边，两边各一项。加 `2` 后右边多了，把右边最小的 `2` 搬回左边，得到正确中间值。

## 本题用到的 Python

- `heapq` 提供小顶堆。左堆存相反数，所以其堆顶取负后就是左半最大值。
- 两边等大时 `/ 2` 算真实平均，可能得到 `1.5`，不能用 `//`。

## 关键依据

大顶堆所有值不大于小顶堆所有值，中位数由一个堆顶或两个堆顶决定。

## 先写一小段

先用 `heapq` 压入 `-3,-1`，确认堆顶取负得到 `3`。接着练只搬运一次堆顶，把 `3` 从左堆移动到右堆，再写大小平衡的条件。

## Python 3 实现 · 双堆维护中位数两侧

<details>
<summary>写过第一版后展开参考代码</summary>

```python
import heapq


class MedianFinder:
    def __init__(self):
        self.lower = []
        self.upper = []

    def addNum(self, num):
        if not self.lower or num <= -self.lower[0]:
            heapq.heappush(self.lower, -num)
        else:
            heapq.heappush(self.upper, num)

        if len(self.lower) > len(self.upper) + 1:
            heapq.heappush(self.upper, -heapq.heappop(self.lower))
        elif len(self.upper) > len(self.lower):
            heapq.heappush(self.lower, -heapq.heappop(self.upper))

    def findMedian(self):
        if len(self.lower) == len(self.upper):
            return (-self.lower[0] + self.upper[0]) / 2
        return -self.lower[0]
```

</details>

## 复杂度

添加 O(log n)，查询 O(1)，空间 O(n)。

## 自测

依次加入 `1,2,3`，中位数依次为 `1,1.5,2`。
