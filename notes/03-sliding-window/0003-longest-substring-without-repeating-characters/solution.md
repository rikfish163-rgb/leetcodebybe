# 3. 无重复字符的最长子串

[滑动窗口](../../../README.md#03-滑动窗口) · 中等 · [力扣原题](https://leetcode.cn/problems/longest-substring-without-repeating-characters/) · [力扣官方题解](https://leetcode.cn/problems/longest-substring-without-repeating-characters/solutions/227999/wu-zhong-fu-zi-fu-de-zui-chang-zi-chuan-by-leetc-2/) · [我的体悟](my-notes.md)

## 题目在问什么

求最长的无重复字符连续子串的长度。

## 第一步怎么想

1. 用手在 `abba` 上画一段合法范围。从左读成 `ab`，再见 `b` 就要丢掉旧的 `b` 以及它之前的字符。新窗口里只剩这个 `b`。移动左端后仍保留可用的右侧。
2. 为了知道左端应跳到哪，记每个字符上次出现的下标。第二个 `b` 把左端推到 `2`，再见 `a` 时旧 `a` 在下标 `0`，早已离开当前窗口，左端保持 `2`。
3. 每轮把右端推进一个。先用旧下标更新 `left`，再改字典，最后比较 `right-left+1`。用 `abba` 检查左端单调前进。

## 本题用到的 Python

- `last.get(char, -1)` 在没见过这个字符时给 `-1`，加一得到 `0`。
- 这里窗口两端都包含，长度为 `right-left+1`。用 `max` 防止左端退回。

## 关键依据

窗口始终没有重复字符，左边界只能右移。

## 先写一小段

暂时不算最长长度，只在 `"abba"` 中打印每轮更新后的 `left`。它应依次为 `0,0,2,2`。确认边界正确后，再增加长度与最大值。

## Python 3 实现 · 用上次出现位置收缩窗口

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def lengthOfLongestSubstring(self, s):
        last = {}
        left = best = 0
        for right, char in enumerate(s):
            left = max(left, last.get(char, -1) + 1)
            last[char] = right
            best = max(best, right - left + 1)
        return best
```

</details>

## 复杂度

平均时间 O(n)，额外空间 O(min(n, Σ))，Σ 为字符集大小。

## 自测

`"abba"` 返回 `2`。最后一个 `a` 的旧位置在窗口外。

## 相关题

- [76. 最小覆盖子串](../../04-substring/0076-minimum-window-substring/solution.md) · 对比去重窗口和覆盖窗口的收缩条件
