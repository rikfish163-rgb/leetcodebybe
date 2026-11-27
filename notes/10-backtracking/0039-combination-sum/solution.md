# 39. 组合总和

[回溯](../../../README.md#10-回溯) · 中等 · [力扣原题](https://leetcode.cn/problems/combination-sum/) · [力扣官方题解](https://leetcode.cn/problems/combination-sum/solutions/406516/zu-he-zong-he-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

给定不同的正整数和目标值，返回和等于目标值的所有组合。每个候选可以选任意多次。

## 第一步怎么想

1. 用 `[2,3,6,7]` 凑 `7`。先选 `2`，余 `5`，允许再选 `2` 余 `3`，选 `3` 刚好到零，得到 `[2,2,3]`。若还允许先选 `3` 再选 `2`，同一个组合会出现多次。
2. 约定候选下标只向右。选下标 `i` 后下一层从 `i` 开始，便能重复同一个数。递归带上 `remaining`，表示还要凑多少。
3. 把候选排序，当前值一旦大过余额，后面都放不进来，直接停止枚举。余额为零时保存路径并返回。

## 本题用到的 Python

- 正数保证每次 `remaining-value` 变小，递归必然遇到结束条件。
- 子集题选完后传 `i+1`，这里传 `i`，这个下标直接表达「可以重选」。

## 关键依据

每个候选数是正数，剩余目标会减少。非降序路径避免同一组合的排列重复。

## 先写一小段

先只走一条 `2→2→3` 的路线。写下每层的余额和起始下标，确认从第二个 `2` 往下还能选 `3`，也不会倒回产生重复组合。

## Python 3 实现 · 从当前下标继续以允许重复选

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def combinationSum(self, candidates, target):
        candidates.sort()
        path, answer = [], []

        def visit(start, remaining):
            if remaining == 0:
                answer.append(path.copy())
                return
            for i in range(start, len(candidates)):
                value = candidates[i]
                if value > remaining:
                    break
                path.append(value)
                visit(i, remaining - value)
                path.pop()

        visit(0, target)
        return answer
```

</details>

## 复杂度

粗略上界 O(n log n + n^D·(D+1))，D=floor(target/最小候选数)，额外空间 O(D)，另计排序和输出。

## 自测

`[2,3,6,7]`、目标 `7` 得到 `[[2,2,3],[7]]`。
