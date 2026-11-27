# 169. 多数元素

[技巧](../../../README.md#17-技巧) · 简单 · [力扣原题](https://leetcode.cn/problems/majority-element/) · [力扣官方题解](https://leetcode.cn/problems/majority-element/solutions/146074/duo-shu-yuan-su-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

找出次数严格超过数组长度一半的元素。题目保证它存在。

## 第一步怎么想

1. 想象把任意两个不同的值成对划掉。原多数元素若参与抵消，仅去掉一个多数和一个少数，它的优势仍在。拿 `[2,2,1,1,1,2,2]` 来看，划掉 `2` 与 `1` 若干次，最后还会留下 `2`。
2. 不必记每种值的次数。维护一个候选和若干份尚未抵消的票。同一个值加一票，不同值就抵消一票。票清零意味着之前的值已配成对，可以让下一项当新候选。
3. 手算前四项 `2,2,1,1`，票数变为 `1,2,1,0`，第 `5` 项的 `1` 可以暂时接任，最终候选回到 `2`。存在性保证使最后候选就是答案。

## 本题用到的 Python

- `if votes == 0` 时本轮应先更新 `candidate`，再比较并计入本轮的一票。
- `votes += 1` 与 `votes -= 1` 可以分支写出来，和画的抵消过程一一对应。

## 关键依据

抵消任意一对不同值后，原来出现次数超过一半的元素仍保持多数。

## 先写一小段

先只打印候选和票数，用 `[2,2,1,1,1,2,2]` 检查票数何时归零、`1` 和 `2` 各何时接任。最后返回候选即可。

## Python 3 实现 · 多数投票抵消不同值

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def majorityElement(self, nums):
        candidate = None
        votes = 0
        for value in nums:
            if votes == 0:
                candidate = value
            if value == candidate:
                votes += 1
            else:
                votes -= 1
        return candidate
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`[2,2,1,1,1,2,2]` 返回 `2`。题目保证多数元素存在。
