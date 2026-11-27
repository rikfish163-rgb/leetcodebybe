# 22. 括号生成

[回溯](../../../README.md#10-回溯) · 中等 · [力扣原题](https://leetcode.cn/problems/generate-parentheses/) · [力扣官方题解](https://leetcode.cn/problems/generate-parentheses/solutions/192912/gua-hao-sheng-cheng-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

给定括号对数 `n`，生成所有由 `n` 个左括号和 `n` 个右括号组成的合法字符串。

## 第一步怎么想

1. 从 `n=2` 的空串开始。第一位只能是 `(`，有一个还没关的左括号后，下一位就有两种选择。加 `(` 能走向 `(())`，加 `)` 能走向 `()()`。
2. 想哪些前缀肯定不可能补合法。如果右括号已经比左括号多，后面的左括号不能往回匹配。从这个观察得到两个条件。左括号还有剩才可以加左，已有未匹配左括号才可以加右。
3. 用 `opened, closed` 记录已经用的数量。两种合法选择分别递归，`closed==n` 时两种括号都已用完。将列表拼串记录。

## 本题用到的 Python

- 两个分支用两个独立的 `if`，例如路径 `"("` 时两条分支都要试。
- 整数计数作为参数传下一层，各层保有自己的值。共享的 `path` 列表需要显式 `pop()`。

## 关键依据

每个合法前缀的右括号数都不超过左括号数。

## 先写一小段

先写两个判断，空路径只能加 `(`，路径为 `"("` 且 `n=2` 时两种括号都能加。再给两个分支各写一次递归和撤销。

## Python 3 实现 · 用已用左右括号数剪枝

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def generateParenthesis(self, n):
        path, answer = [], []

        def fill(opened, closed):
            if closed == n:
                answer.append("".join(path))
                return
            if opened < n:
                path.append("(")
                fill(opened + 1, closed)
                path.pop()
            if closed < opened:
                path.append(")")
                fill(opened, closed + 1)
                path.pop()

        fill(0, 0)
        return answer
```

</details>

## 复杂度

时间 O(n·Cₙ)，Cₙ 为第 n 个卡特兰数，额外空间 O(n)，另计输出。

## 自测

`n=3` 有 `5` 种结果，任何结果都不能以 `)` 开头。
