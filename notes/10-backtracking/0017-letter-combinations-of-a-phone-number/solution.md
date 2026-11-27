# 17. 电话号码的字母组合

[回溯](../../../README.md#10-回溯) · 中等 · [力扣原题](https://leetcode.cn/problems/letter-combinations-of-a-phone-number/) · [力扣官方题解](https://leetcode.cn/problems/letter-combinations-of-a-phone-number/solutions/388738/dian-hua-hao-ma-de-zi-mu-zu-he-by-leetcode-solutio/) · [我的体悟](my-notes.md)

## 题目在问什么

将 `2` 到 `9` 的数字串按电话键盘映射为字母，返回每位数字选一字母的所有组合。

## 第一步怎么想

1. 对 `"23"`，第一位从 `abc` 选，若选了 `a`，第二位依次选 `d,e,f`，得到 `ad,ae,af`。然后把第一位改为 `b` 继续。
2. 每个位置对应一份固定候选，与前面选了什么无关。递归参数 `index` 表示正在处理哪一位。路径里只存已经选出的字符。
3. 到数字串结尾就把路径拼成字符串，返回上一层后弹掉本位字符。先想清楚一位数字的输出，再用两位手算各分支。

## 本题用到的 Python

- 用数字到字符串的映射读候选，`for char in "abc"` 会依次给三个字符。
- `"".join(path)` 把当前字符列表一次拼成新字符串，后面的回溯不会修改它。

## 关键依据

每条完整路径恰好从每位数字选了一个字母。

## 先写一小段

先做单个数字 `"2"`，写一层循环得到 `a,b,c`。把「当前数字下标」传到下一层，再试 `"23"` 看 `a` 后面是否都接了一位。

## Python 3 实现 · 按数字分层枚举字母

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def letterCombinations(self, digits):
        if not digits:
            return []
        letters = {
            "2": "abc", "3": "def", "4": "ghi", "5": "jkl",
            "6": "mno", "7": "pqrs", "8": "tuv", "9": "wxyz",
        }
        path, answer = [], []

        def fill(index):
            if index == len(digits):
                answer.append("".join(path))
                return
            for char in letters[digits[index]]:
                path.append(char)
                fill(index + 1)
                path.pop()

        fill(0)
        return answer
```

</details>

## 复杂度

时间 O(d·P)，P 为各位可选字母数量的乘积，额外空间 O(d)。

## 自测

`"79"` 有 `16` 种组合。空字符串按题目约定返回空列表。
