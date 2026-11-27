# 128. 最长连续序列

[哈希](../../../README.md#01-哈希) · 中等 · [力扣原题](https://leetcode.cn/problems/longest-consecutive-sequence/) · [力扣官方题解](https://leetcode.cn/problems/longest-consecutive-sequence/solutions/276931/zui-chang-lian-xu-xu-lie-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

返回最长连续整数序列的长度。序列按数值连续，原数组中可以乱序、可以重复，要求线性时间。

## 第一步怎么想

1. 手算 `[4,2,1,3,2,8]` 时，会先把重复 `2` 忽略，再连出 `1→2→3→4`。排序能找答案，但需要排序的时间。也可以把各值放入集合，直接问「下一个数在不在」。
2. 试着从 `2` 和 `1` 分别向上数，会发现 `2→3→4` 数了两遍。什么时候值得开始一段？当 `x-1` 不存在时，`x` 才是这段的第一个数。
3. 只在起点运行内层 `while`。这组数据只从 `1` 和 `8` 出发，走完后用 `end-start` 计算长度，`end` 停在第一个不存在的数。

## 本题用到的 Python

- `set(nums)` 去重，`x in values` 平均只需一次哈希查询。遍历集合时不需要它有序。
- `continue` 跳过当前轮，适合先排除不能当起点的数。

## 关键依据

每段连续序列只有一个起点，向上扫描不会重复覆盖同一段。

## 先写一小段

先对集合 `{1,2,3,8}` 写一段循环，打印所有满足 `start-1` 不在集合里的数。只出现 `1` 和 `8` 后，再写从一个起点连续向上数的循环。

## Python 3 实现 · 哈希集合找序列起点

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def longestConsecutive(self, nums):
        values = set(nums)
        best = 0
        for start in values:
            if start - 1 in values:
                continue
            end = start + 1
            while end in values:
                end += 1
            best = max(best, end - start)
        return best
```

</details>

## 复杂度

平均时间 O(n)，额外空间 O(n)。

## 自测

`[100,4,200,1,3,2,2]` 返回 `4`。重复的 `2` 不增加长度。
