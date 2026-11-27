# 46. 全排列

[回溯](../../../README.md#10-回溯) · 中等 · [力扣原题](https://leetcode.cn/problems/permutations/) · [力扣官方题解](https://leetcode.cn/problems/permutations/solutions/218275/quan-pai-lie-by-leetcode-solution-2/) · [我的体悟](my-notes.md)

## 题目在问什么

给定互不相同的数字，返回所有可能的排列。

## 第一步怎么想

1. 在纸上填三个格子。`[1,2,3]` 的第一格可以放 `1`，第二格只能选剩下的 `2` 或 `3`。填完 `1,2,3` 后，回到第一格仍为 `1` 的时刻，改第二格为 `3`，再填 `2`。
2. 递归每一层负责填一个格子。给函数两份状态，`path` 记录已经填出的前缀，`used[i]` 记录下标 `i` 是否已选。路径够长时保存一份。
3. 把「选 → 递归 → 撤销」连着写。撤销恢复到选之前，接着试同一格的其他候选。手跟一次 `1,2,3` 返回后如何产生 `1,3,2`。

## 本题用到的 Python

- `path.copy()` 复制当前列表。若直接把 `path` 存进答案，后续的 `pop()` 也会改变已经存的结果。
- `used[i]` 与数字大小无关，只和输入中的位置有关。

## 关键依据

在题目元素互异的前提下，每条选择序列唯一对应一个排列。

## 先写一小段

先写两项输入的第一条递归路径，选 `1` 再选 `2`。结果保存后退回空路径，确认两个 `used` 都恢复为假，才能再选 `2` 作开头。

## Python 3 实现 · 路径加使用标记

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def permute(self, nums):
        used = [False] * len(nums)
        path, answer = [], []

        def fill():
            if len(path) == len(nums):
                answer.append(path.copy())
                return
            for i, value in enumerate(nums):
                if used[i]:
                    continue
                used[i] = True
                path.append(value)
                fill()
                path.pop()
                used[i] = False

        fill()
        return answer
```

</details>

## 复杂度

时间 O(n·n!)，额外空间 O(n)，另计输出。

## 自测

`[1,2,3]` 应有 `6` 个互异排列。写入结果时要复制路径。

## 相关题

- [78. 子集](../0078-subsets/solution.md) · 对比同一层可选下标的范围
