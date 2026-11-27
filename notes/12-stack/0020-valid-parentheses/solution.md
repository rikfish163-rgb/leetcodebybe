# 20. 有效的括号

[栈](../../../README.md#12-栈) · 简单 · [力扣原题](https://leetcode.cn/problems/valid-parentheses/) · [力扣官方题解](https://leetcode.cn/problems/valid-parentheses/solutions/373578/you-xiao-de-gua-hao-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

判断由 `()[]{}` 组成的字符串是否合法。每个右括号必须按正确顺序关闭相同类型的左括号。

## 第一步怎么想

1. 用 `"([)]"` 手算。看到 `)` 时虽然前面有 `(`，但还开着的 `[` 应当先关。需要记住打开顺序，每次问最后打开的是谁。
2. 把左括号压栈。遇右括号时弹出最后开启的一个，若类型不对应就立即失败。例子中第三个字符需要 `(`，实际弹出 `[`。
3. 再检查两个边界。一开始遇右括号时栈可能空，读完所有字符时也可能还有左括号没关。

## 本题用到的 Python

- 字典 `opening_for` 以右括号作键，对应期望的左括号，方便在同一个分支检查三种括号。
- `if not stack or stack.pop() != ...` 会先处理空栈，再决定是否调用 `pop()`。

## 关键依据

一个右括号只能关闭最近打开且未闭合的左括号。

## 先写一小段

先写处理一种圆括号的栈循环。验证 `")("` 立即失败、`"(()"` 因剩余项而失败，再用字典加入另外两种括号。

## Python 3 实现 · 用栈匹配最近的左括号

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def isValid(self, s):
        opening_for = {")": "(", "]": "[", "}": "{"}
        stack = []
        for char in s:
            if char not in opening_for:
                stack.append(char)
            elif not stack or stack.pop() != opening_for[char]:
                return False
        return not stack
```

</details>

## 复杂度

时间 O(n)，额外空间 O(n)。

## 自测

`"([)]"` 返回 `false`，数量对得上也可能交叉。

## 相关题

- [32. 最长有效括号](../../15-dynamic-programming/0032-longest-valid-parentheses/solution.md) · 从括号合法性判断推进到求最长合法子串
