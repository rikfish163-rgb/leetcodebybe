# 78. 子集

[回溯](../../../README.md#10-回溯) · 中等 · [力扣原题](https://leetcode.cn/problems/subsets/) · [力扣官方题解](https://leetcode.cn/problems/subsets/solutions/420294/zi-ji-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

返回互异数字列表的所有子集，包括空集。每个子集只出现一次。

## 第一步怎么想

1. `[1,2,3]` 的子集 `{1,3}` 写成 `1,3` 或 `3,1` 都是同一组。为避免重复，约定每次在上一次选择的下标之后选。
2. 根路径 `[]` 本身就合法。选 `1` 得 `[1]`，再选 `3` 得 `[1,3]`，这两层都要保存。与全排列相比，路径不用填满。
3. 定义 `visit(start)`，含义是路径已经定好，下一个位置最早可从 `start` 选。选择下标 `i` 后向下一层传 `i+1`，返回后撤销。

## 本题用到的 Python

- `range(start, len(nums))` 只遍历候选后缀，无需真的切片。
- `answer.append(path.copy())` 在递归入口执行，所以空路径也会被保存。

## 关键依据

递增下标保证每个子集只有一条构造顺序。

## 先写一小段

先从空路径试选 `1`，把下一层的起点写在纸上。用 `[1,2]` 验证一共保存四次，看看把递归参数写成 `i` 会发生什么。

## Python 3 实现 · 按下标递增构造子集

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def subsets(self, nums):
        path, answer = [], []

        def visit(start):
            answer.append(path.copy())
            for i in range(start, len(nums)):
                path.append(nums[i])
                visit(i + 1)
                path.pop()

        visit(0)
        return answer
```

</details>

## 复杂度

时间 O(n·2ⁿ)，额外空间 O(n)，另计输出。

## 自测

`[1,2]` 得到 `[]`、`[1]`、`[2]`、`[1,2]`。
