# 49. 字母异位词分组

[哈希](../../../README.md#01-哈希) · 中等 · [力扣原题](https://leetcode.cn/problems/group-anagrams/) · [力扣官方题解](https://leetcode.cn/problems/group-anagrams/solutions/520469/zi-mu-yi-wei-ci-fen-zu-by-leetcode-solut-gyoc/) · [我的体悟](my-notes.md)

## 题目在问什么

把由相同字母组成且每种字母次数相同的词放进同一组。返回分组，组以及组内的顺序均可任意。

## 第一步怎么想

1. 举个小例子，`eat`、`tea`、`tan`、`ate`。逐对判断可以做出来，但每来一个词都要挨组比较。先想能不能给每个词做一个统一的「分组标签」。
2. 把字母排好序，不同顺序的 `eat`、`tea`、`ate` 都得到 `aet`，`tan` 得到 `ant`。重复字母也会保留下来。由此可以一次决定一个词该进哪组。
3. 每见一个词，只做「算键 → 找到该组 → 原词追加到组」。用 `["", "b", ""]` 手算，空字符串的键仍然是空字符串，两次都要追加。

## 本题用到的 Python

- `sorted(word)` 产生字符列表。列表不能当字典键，`"".join(...)` 把这些字符拼成可用作键的字符串。
- `groups[key]` 存的是一整个列表。在第一次见到键时建空列表，`.append(word)` 修改组内列表。

## 关键依据

两个字符串互为异位词，当且仅当排序结果相同。

## 先写一小段

先写一个只返回分组键的小函数。分别传 `"eat"` 和 `"tea"` 都要得到 `"aet"`。然后试着让字典同一个键先后接收这两个原词。

## Python 3 实现 · 排序后的字符串作键

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def groupAnagrams(self, strs):
        groups = {}
        for word in strs:
            key = "".join(sorted(word))
            if key not in groups:
                groups[key] = []
            groups[key].append(word)
        return list(groups.values())
```

</details>

## 复杂度

时间 O(n + ∑ mᵢ log(mᵢ+1))，n 是词数、mᵢ 是第 i 个词的长度。键和分组占 O(n + ∑ mᵢ) 空间。

## 自测

`["eat","tea","tan","ate",""]` 的空串单独成组，`eat`、`tea`、`ate` 同组。

## 相关题

- [438. 找到字符串中所有字母异位词](../../03-sliding-window/0438-find-all-anagrams-in-a-string/solution.md) · 对比异位词分组与滑动窗口里的频次比较
