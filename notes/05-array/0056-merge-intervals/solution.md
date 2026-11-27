# 56. 合并区间

[普通数组](../../../README.md#05-普通数组) · 中等 · [力扣原题](https://leetcode.cn/problems/merge-intervals/) · [力扣官方题解](https://leetcode.cn/problems/merge-intervals/solutions/203562/he-bing-qu-jian-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

把互相重叠的闭区间合并，返回剩下的区间。端点相接也算重叠。

## 第一步怎么想

1. 在纸上画 `[[4,6],[1,4],[2,3],[8,9]]`。区间按起点摆开后，先看到 `[1,4]`，再发现 `[2,3]` 完全包含在它里面，`[4,6]` 又把它延长到 `6`。
2. 只用比较已经合并的最后一段。起点更靠右的新区间若与最后一段不相接，也不可能与更早的段相接。
3. 用答案列表当工作区。条件 `start <= last_end` 成立时更新最后一段的末端，取较大值才能正确处理包含。其它时候新开一段。

## 本题用到的 Python

- `intervals.sort(key=lambda interval: interval[0])` 按每个区间的左端排序。`lambda` 在这里就是一个返回左端的短函数。
- `for start, end in intervals` 将两个端点拆给两个变量。`merged[-1][1]` 是最后一段的右端。

## 关键依据

起点有序，当前区间如果连最后一段都碰不到，就无法碰到更早的任何一段。

## 先写一小段

先取两个已按起点排序的区间 `[1,4]`、`[2,3]`，写一个判断是否重叠、如何更新右端的分支。换成 `[4,6]` 挨边的例子试一次，再放进循环。

## Python 3 实现 · 按左端点排序后合并

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def merge(self, intervals):
        intervals.sort(key=lambda interval: interval[0])
        merged = []
        for start, end in intervals:
            if merged and start <= merged[-1][1]:
                merged[-1][1] = max(merged[-1][1], end)
            else:
                merged.append([start, end])
        return merged
```

</details>

## 复杂度

时间 O(n log n)，额外空间取决于排序实现，另计输出。

## 自测

`[[1,4],[2,3],[4,5]]` 合为 `[[1,5]]`，首尾相接也算重叠。
