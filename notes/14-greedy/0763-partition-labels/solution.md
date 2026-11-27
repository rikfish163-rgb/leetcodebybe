# 763. 划分字母区间

[贪心算法](../../../README.md#14-贪心算法) · 中等 · [力扣原题](https://leetcode.cn/problems/partition-labels/) · [力扣官方题解](https://leetcode.cn/problems/partition-labels/solutions/455703/hua-fen-zi-mu-qu-jian-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

把字符串切成尽可能多段，每个字母只能在同一段里出现。返回各段长度。

## 第一步怎么想

1. 用 `"abacdc"` 画切点。首字母 `a` 最后在下标 `2`，第一段至少到 `2`。中间的 `b` 也已在段内结束，`aba` 后面可以切。
2. 新遇见的字母可能将段的结束位置向右推。先准备每个字母的最后位置。边扫边合并所有这些要求，到达当前所需的最右位置就立刻切，留下尽可能长的后续可切空间。
3. 维护这一段的 `start` 与 `end`。更新 `end` 后若 `i==end`，记录 `end-start+1`，把下一段起点放在后一格。

## 本题用到的 Python

- `{char: i for i, char in enumerate(s)}` 中同一键后写的值覆盖先写的值，因此直接保留最后位置。
- 这是闭区间，所以计算长度要加一，下一段从 `i+1` 开始。

## 关键依据

当前位置到达右端时，当前段见过的字符都已经在该段内出现完。

## 先写一小段

先生成 `"abacdc"` 的最后位置字典。扫前三项时只更新本段右界，右界应一直为 `2`，到下标 `2` 才记录长度 `3`。

## Python 3 实现 · 用字符最后位置决定切点

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def partitionLabels(self, s):
        last = {char: i for i, char in enumerate(s)}
        start = end = 0
        answer = []
        for i, char in enumerate(s):
            end = max(end, last[char])
            if i == end:
                answer.append(end - start + 1)
                start = i + 1
        return answer
```

</details>

## 复杂度

时间 O(n)，小写字母表下额外空间 O(1)，另计输出。

## 自测

`"ababcbacadefegdehijhklij"` 返回 `[9,7,8]`。
