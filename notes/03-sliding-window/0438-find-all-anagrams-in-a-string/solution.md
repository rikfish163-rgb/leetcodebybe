# 438. 找到字符串中所有字母异位词

[滑动窗口](../../../README.md#03-滑动窗口) · 中等 · [力扣原题](https://leetcode.cn/problems/find-all-anagrams-in-a-string/) · [力扣官方题解](https://leetcode.cn/problems/find-all-anagrams-in-a-string/solutions/1123971/zhao-dao-zi-fu-chuan-zhong-suo-you-zi-mu-xzin/) · [我的体悟](my-notes.md)

## 题目在问什么

找出 `s` 中所有可以通过重排得到 `p` 的连续子串，返回它们的起点下标。

## 第一步怎么想

1. 和 `p` 互为异位词的窗口长度一定相同。比如 `s="aaba"`、`p="ab"`，只需检查 `aa`、`ab`、`ba` 三个长度为 `2` 的窗口。
2. 排序可以判断，频次也可以。窗口从 `aa` 变 `ab` 时只离开一个 `a`、加入一个 `b`，所以没必要重数整个窗口。为 26 个小写字母各留一个计数格。
3. 每扫到新字符先加上它，再把距离正好为窗口长度的旧字符减掉。扫到第一个完整窗口后，频次与目标一致就保存左端。

## 本题用到的 Python

- `ord(char) - ord("a")` 把 `a` 到 `z` 转为 `0` 到 `25`。两个等长列表用 `==` 会逐项比较。
- `right - len(p)` 是移出窗口的旧下标，调整后的窗口左端是 `right - len(p) + 1`。

## 关键依据

等长窗口的各字母频次完全相同时，两串互为异位词。

## 先写一小段

先写出 `"ab"` 和 `"ba"` 的两个频次数组，比较结果应为真。再加一次窗口移动，从 `"ab"` 到 `"bb"` 时对两个计数做一加一减。

## Python 3 实现 · 固定长度窗口比较频次

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def findAnagrams(self, s, p):
        width = len(p)
        target = [0] * 26
        window = [0] * 26
        base = ord("a")
        for char in p:
            target[ord(char) - base] += 1

        answer = []
        for right, char in enumerate(s):
            window[ord(char) - base] += 1
            if right >= width:
                window[ord(s[right - width]) - base] -= 1
            if right >= width - 1 and window == target:
                answer.append(right - width + 1)
        return answer
```

</details>

## 复杂度

小写字母表固定，时间 O(n+m)，额外空间 O(1)，另计输出。

## 自测

`s="abab"`、`p="ab"` 返回 `[0,1,2]`，命中的窗口可以重叠。
