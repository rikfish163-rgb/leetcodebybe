# 131. 分割回文串

[回溯](../../../README.md#10-回溯) · 中等 · [力扣原题](https://leetcode.cn/problems/palindrome-partitioning/) · [力扣官方题解](https://leetcode.cn/problems/palindrome-partitioning/solutions/639633/fen-ge-hui-wen-chuan-by-leetcode-solutio-6jkv/) · [我的体悟](my-notes.md)

## 题目在问什么

把整个字符串切成若干段，每段都必须是回文。返回所有这样的切法。

## 第一步怎么想

1. 写出 `aab` 开头的第一刀位置。先切 `a`，剩下 `ab` 可以切 `a` 和 `b`。先切 `aa`，剩下 `b`。整段 `aab` 非回文，不能这样切。
2. 递归只需要知道后缀从哪开始。枚举下一刀，每次只接受回文段。同一段可能在不同切法中被反复问到，可以先填一张「区间是否回文」的表。
3. 内部区间比外部更短。按左端从右往左填表，再用它来枚举切法。路径覆盖到末尾才保存一组，之后弹出最后一段试下一刀。

## 本题用到的 Python

- 表用 `[[False] * n for _ in range(n)]` 建立独立的行，某一行更新不会联动其他行。
- 回文表下标包含右端 `end`，切片 `s[start:end+1]` 用排除的结束位置。

## 关键依据

回溯路径上的每段都是回文，到达末尾时段与段无缝覆盖全串。

## 先写一小段

先只填 `"aab"` 的回文表，逐项确认 `a`、`aa`、`b` 为真、`ab` 为假。再写遍历起点后的所有回文结尾，接上切分递归。

## Python 3 实现 · 按回文前缀切分

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def partition(self, s):
        n = len(s)
        palindrome = [[False] * n for _ in range(n)]
        for left in range(n - 1, -1, -1):
            for right in range(left, n):
                palindrome[left][right] = s[left] == s[right] and (
                    right - left <= 1 or palindrome[left + 1][right - 1]
                )

        path, answer = [], []

        def visit(start):
            if start == n:
                answer.append(path.copy())
                return
            for end in range(start, n):
                if palindrome[start][end]:
                    path.append(s[start:end + 1])
                    visit(end + 1)
                    path.pop()

        visit(0)
        return answer
```

</details>

## 复杂度

时间上界 O(n²+n·2ⁿ)，额外空间 O(n²)，另计输出。

## 自测

`"aab"` 得到 `[["a","a","b"],["aa","b"]]`。

## 相关题

- [5. 最长回文子串](../../16-multidimensional-dp/0005-longest-palindromic-substring/solution.md) · 复用区间回文判定表
