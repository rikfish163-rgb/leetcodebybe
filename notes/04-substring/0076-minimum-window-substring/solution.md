# 76. 最小覆盖子串

[子串](../../../README.md#04-子串) · 困难 · [力扣原题](https://leetcode.cn/problems/minimum-window-substring/) · [力扣官方题解](https://leetcode.cn/problems/minimum-window-substring/solutions/257359/zui-xiao-fu-gai-zi-chuan-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

在 `s` 中找最短的连续子串，使它覆盖 `t` 中每个字符所需的次数。找不到时返回空串。

## 第一步怎么想

1. 用 `s="BAAABC"`、`t="AABC"` 手算。`t` 需要两个 `A`、一个 `B` 和一个 `C`。扫到最后一个 `C` 才第一次全部够用，于是从左边试着丢字符。
2. 丢掉开头 `B` 会暂时缺 `B` 吗？不会，末尾 `C` 前还有一个 `B`。再丢一个 `A` 也够，窗口缩至 `AABC`。再丢就只剩一个 `A`，这时只能停止收缩并等右边补充。
3. 给每种目标字符记「还缺几个」，负数代表多了。再记所有正缺口之和 `missing`。右边补到原本缺的字符，`missing` 减一。左边减掉字符后如果产生缺口，`missing` 加一。缩之前记录答案。

## 本题用到的 Python

- `Counter(t)` 给出每个字符所需次数。这里只修改 `t` 中已有字符的计数，其他字符进出窗口不动 `missing`。
- 把最短起点和长度记成两个整数，最后才 `s[start:start+size]`。在每次变短时复制窗口会增加运行开销。

## 关键依据

同一右端下，一旦移出左端后出现缺口，再往右移也无法恢复覆盖。

## 先写一小段

先不收缩，给 `"AABC"` 建好缺口表，读完 `"BAAABC"` 观察 `missing` 何时变为零。再单独写一次从左移出 `B` 的动作，检查 `missing` 仍为零。

## Python 3 实现 · 可变长度窗口维护字符缺口

<details>
<summary>写过第一版后展开参考代码</summary>

```python
from collections import Counter


class Solution:
    def minWindow(self, s, t):
        need = Counter(t)
        missing = len(t)
        left = best_start = 0
        best_size = len(s) + 1
        for right, char in enumerate(s):
            if char in need:
                if need[char] > 0:
                    missing -= 1
                need[char] -= 1

            while missing == 0:
                size = right - left + 1
                if size < best_size:
                    best_start, best_size = left, size
                outgoing = s[left]
                if outgoing in need:
                    need[outgoing] += 1
                    if need[outgoing] > 0:
                        missing += 1
                left += 1

        if best_size > len(s):
            return ""
        return s[best_start:best_start + best_size]
```

</details>

## 复杂度

平均时间 O(n+m)，额外空间 O(u)，n 和 m 是两串长度，u 是目标串中不同字符数。返回的切片另计。

## 自测

`s="AAABBC"`、`t="AABC"` 返回 `"AABBC"`，两个 `A` 必须分别计数。
