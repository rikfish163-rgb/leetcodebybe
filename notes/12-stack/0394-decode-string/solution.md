# 394. 字符串解码

[栈](../../../README.md#12-栈) · 中等 · [力扣原题](https://leetcode.cn/problems/decode-string/) · [力扣官方题解](https://leetcode.cn/problems/decode-string/solutions/264391/zi-fu-chuan-jie-ma-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

将 `k[内容]` 解码成将内容重复 `k` 次的字符串，括号内可以嵌套。

## 第一步怎么想

1. 手算 `"x2[a3[b]]"`。读到外层 `[` 时先把 `x` 和两遍记在旁边。读到内层 `[` 时，再记 `a` 和三遍。遇第一个 `]` 得 `abbb`，下一个 `]` 才把外层拼成 `xabbbabbb`。
2. 每遇 `[` 放下外层工作，遇 `]` 恢复最近放下的工作。这个顺序适合栈。栈里每项要保存外层片段和本层重复次数。
3. 扫字符分四种。数字累积次数，左括号保存状态并清空当前层，右括号展开后放回外层，普通字母追加进当前层。用 `10[a]` 检查读取多位数字。

## 本题用到的 Python

- 每读一个数字用 `number = number*10 + int(char)` 拼进整数，不能直接覆盖上一位。
- 片段用列表保存，闭合时 `"".join(parts) * repeat` 得整段，再用 `.append` 放回外层。

## 关键依据

最近开启且未结束的括号总是先闭合，因此外层状态按后进先出恢复。

## 先写一小段

先解没有嵌套的 `"10[a]"`，只练多位数字和一次展开。接着把遇 `[` 前的片段、次数一起入栈，试解释两次 `]` 分别恢复哪层。

## Python 3 实现 · 用栈保存进入括号前的状态

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def decodeString(self, s):
        stack = []
        parts = []
        number = 0
        for char in s:
            if char.isdigit():
                number = number * 10 + int(char)
            elif char == "[":
                stack.append((parts, number))
                parts, number = [], 0
            elif char == "]":
                parent_parts, repeat = stack.pop()
                parent_parts.append("".join(parts) * repeat)
                parts = parent_parts
            else:
                parts.append(char)
        return "".join(parts)
```

</details>

## 复杂度

输入长 n，若每闭合一层就构建字符串，时间 O(n+C)，C 为所有中间展开及拼接的累计字符量。额外空间可用 O(n+L) 上界，L 为最终输出长度。

## 自测

`"3[a2[c]]"` 解码为 `"accaccacc"`。`"10[a]"` 检查多位次数。
