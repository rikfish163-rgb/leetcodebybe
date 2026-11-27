# 347. 前 K 个高频元素

[堆](../../../README.md#13-堆) · 中等 · [力扣原题](https://leetcode.cn/problems/top-k-frequent-elements/) · [力扣官方题解](https://leetcode.cn/problems/top-k-frequent-elements/solutions/402568/qian-k-ge-gao-pin-yuan-su-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

返回数组中出现频次最高的 `k` 个不同值，顺序任意。

## 第一步怎么想

1. 先写频次。`[1,1,1,2,2,3]` 对应 `{1:3,2:2,3:1}`。如果用小顶堆，比较的第一项应为次数，堆只保留前 `k` 个 `(次数,值)`。
2. 再看这题特有的信息。频次都是 `1` 到 `n` 的整数，可以直接把次数当作列表下标。示例把值 `1` 放进第 `3` 桶，值 `2` 放进第 `2` 桶，值 `3` 放第 `1` 桶。
3. 从最高频率往下读，每遇到一个值就收下，拿满 `k` 个立刻返回。频次相同的多个值可以存在同一桶。

## 本题用到的 Python

- `Counter(nums).items()` 给出所有 `(值, 次数)`，每个不同值只出现一次。
- `buckets = [[] for _ in range(n+1)]` 给每个次数单独的列表。最高可能频次为 `n`，所以要留 `n+1` 格。

## 关键依据

最大频次不超过数组长度，桶号让频次有序，无需给不同元素比较排序。

## 先写一小段

先把 `Counter([1,1,2])` 的每个不同值放进频次对应的桶。检查第 `2` 桶是 `[1]`，再写从高到低收 `k` 个不同值的循环。

## Python 3 实现 · 频次桶从高到低取值

<details>
<summary>写过第一版后展开参考代码</summary>

```python
from collections import Counter


class Solution:
    def topKFrequent(self, nums, k):
        n = len(nums)
        buckets = [[] for _ in range(n + 1)]
        for value, frequency in Counter(nums).items():
            buckets[frequency].append(value)

        answer = []
        for frequency in range(n, 0, -1):
            for value in buckets[frequency]:
                answer.append(value)
                if len(answer) == k:
                    return answer
```

</details>

## 复杂度

频次桶版本平均时间 O(n)，额外空间 O(n)，另计输出。若用小顶堆维护排名，设不同值有 u 个，平均时间 O(n+u log(k+1))，额外空间 O(u+k)。

## 自测

`[1,1,1,2,2,3]`、`k=2` 返回 `1` 和 `2`。
