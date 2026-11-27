# 739. 每日温度

[栈](../../../README.md#12-栈) · 中等 · [力扣原题](https://leetcode.cn/problems/daily-temperatures/) · [力扣官方题解](https://leetcode.cn/problems/daily-temperatures/solutions/283196/mei-ri-wen-du-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

对每天求还要等几天才会遇到严格更暖的温度。之后都没有更暖的日子就填零。

## 第一步怎么想

1. 可以从每个日期向右找，但相同的未来几天会被反复扫。反过来，读到新气温时，问「今天能替之前哪些日子回答」。
2. 用 `[73,71,72,75]` 手算。`72` 只解决 `71`，`73` 留着。读到 `75` 后，它先解决 `72`，再解决 `73`，距离分别是 `1` 和 `3`。等待栈从底到顶的气温不增。
3. 栈里存日期下标。每天只要气温严格超过栈顶就持续弹出并填写天数。再放入今天，等未来某天回答。

## 本题用到的 Python

- 存下标能同时通过 `temperatures[day]` 取气温、通过 `today-day` 求距离。
- 用 `while` 可以在同一天处理多个旧日期。用 `>` 留住相同温度的日期。

## 关键依据

较暖日第一次使某天弹栈，它就是那天之后的第一个更暖日。

## 先写一小段

先只跟踪 `[73,71,72]` 的三个下标，最后一个温度应该弹掉下标 `1`。再试把 `75` 加上，确认一个 `while` 能在这天弹出多个旧下标。

## Python 3 实现 · 单调栈保存尚无答案的日期

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def dailyTemperatures(self, temperatures):
        waits = [0] * len(temperatures)
        waiting = []
        for today, value in enumerate(temperatures):
            while waiting and value > temperatures[waiting[-1]]:
                day = waiting.pop()
                waits[day] = today - day
            waiting.append(today)
        return waits
```

</details>

## 复杂度

时间 O(n)，额外空间 O(n)，另计输出。

## 自测

`[70,70,71]` 返回 `[2,1,0]`，相等不算更暖。
