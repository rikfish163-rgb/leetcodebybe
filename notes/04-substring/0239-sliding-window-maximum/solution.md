# 239. 滑动窗口最大值

[子串](../../../README.md#04-子串) · 困难 · [力扣原题](https://leetcode.cn/problems/sliding-window-maximum/) · [力扣官方题解](https://leetcode.cn/problems/sliding-window-maximum/solutions/543426/hua-dong-chuang-kou-zui-da-zhi-by-leetco-ki6m/) · [我的体悟](my-notes.md)

## 题目在问什么

对每个长度为 `k` 的连续窗口取一个最大值，按窗口从左到右返回结果。

## 第一步怎么想

1. 先对每段调用 `max` 可以做对，但窗口只滑了一格却重新比较了 `k` 个元素。设 `k=3`、数据为 `[3,1,2,4]`，读到 `2` 后，早进来的 `1` 比 `2` 小，还会比 `2` 先离开窗口，以后不可能当最大值。
2. 保留仍可能当最大值的候选，按时间排进队列。读完前三项，候选是下标 `[0,2]`，对应数值 `[3,2]`。读到 `4` 时，它能淘汰队尾较小的候选。元素太旧时从队首删除。
3. 现在每轮只写「从队首删过期 → 从队尾删被压过的值 → 写入新下标 → 取队首」。保存下标能判断出队的时机。

## 本题用到的 Python

- `deque` 提供 `popleft()` 和 `pop()`，它们从队首和队尾各删一个元素，都是 O(1)。
- `i-k` 及以前的下标不在当前窗口。`if candidates` 检查队列里是否还有元素。

## 关键依据

较新且更大的元素至少活得和被它淘汰的元素一样久，被淘汰的位置以后也排不到最大。

## 先写一小段

开一个空队列，先只写「队尾不大于新值就删除」和「新下标入队」。处理 `[3,1,2]` 后查看下标应是 `[0,2]`，然后再补队首过期与取答案。

## Python 3 实现 · 单调队列存下标

<details>
<summary>写过第一版后展开参考代码</summary>

```python
from collections import deque


class Solution:
    def maxSlidingWindow(self, nums, k):
        candidates = deque()
        answer = []
        for i, value in enumerate(nums):
            while candidates and candidates[0] <= i - k:
                candidates.popleft()
            while candidates and nums[candidates[-1]] <= value:
                candidates.pop()
            candidates.append(i)
            if i >= k - 1:
                answer.append(nums[candidates[0]])
        return answer
```

</details>

## 复杂度

时间 O(n)，额外空间 O(k)，另计输出。

## 自测

`[1,3,-1,-3,5,3,6,7]`、`k=3` 返回 `[3,3,5,5,6,7]`。

## 相关题

- [739. 每日温度](../../12-stack/0739-daily-temperatures/solution.md) · 对比单调队列的过期条件与单调栈的弹出条件
