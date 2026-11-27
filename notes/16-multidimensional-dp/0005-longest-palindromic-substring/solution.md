# 5. 最长回文子串

[多维动态规划](../../../README.md#16-多维动态规划) · 中等 · [力扣原题](https://leetcode.cn/problems/longest-palindromic-substring/) · [力扣官方题解](https://leetcode.cn/problems/longest-palindromic-substring/solutions/255195/zui-chang-hui-wen-zi-chuan-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

找出字符串里最长的连续回文片段。若有多个同样长，返回任意一个。

## 第一步怎么想

1. 先问一段怎么判断。`"abba"` 首尾都是 `a`，只需要看看里面 `"bb"` 是否回文。`"abca"` 首尾虽然也同为 `a`，内部 `"bc"` 不对称。
2. 给每个闭区间 `[left,right]` 记录真假。先填长度 `1` 和 `2` 的基础情况，再填更长区间，因为长区间依赖已经算过的短区间。长度为 `2` 时只要首尾相同，内部为空。
3. 若一段被确认回文，就比较它和当前最佳的长度。只记起点和长度，结束时切一次。用 `"cbbd"` 跟踪长度 `2` 怎么产生答案 `"bb"`。

## 本题用到的 Python

- `right = left + size - 1` 把区间长度转成包含的末位。`s[start:start+size]` 使用排除的末位。
- 二维表要逐行建独立列表，`size <= 2 or ...` 在短区间直接决定，无需读取内部。

## 关键依据

长区间只有在最外一对字符相同的情况下，才由内部区间决定是否回文。

## 先写一小段

先写只检验一段长为二的区间，确认 `"bb"` 是回文。再用它解释 `"abba"` 那一格的真假，最后按从短到长的顺序填整表。

## Python 3 实现 · 按长度填回文区间表

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def longestPalindrome(self, s):
        n = len(s)
        palindrome = [[False] * n for _ in range(n)]
        best_start = best_size = 0
        for size in range(1, n + 1):
            for left in range(n - size + 1):
                right = left + size - 1
                if s[left] == s[right] and (
                    size <= 2 or palindrome[left + 1][right - 1]
                ):
                    palindrome[left][right] = True
                    if size > best_size:
                        best_start, best_size = left, size
        return s[best_start:best_start + best_size]
```

</details>

## 复杂度

时间 O(n²)，额外空间 O(n²)。

## 自测

`"cbbd"` 返回 `"bb"`，验证偶数长度的基例。
