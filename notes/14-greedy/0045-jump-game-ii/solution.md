# 45. 跳跃游戏 II

[贪心算法](../../../README.md#14-贪心算法) · 中等 · [力扣原题](https://leetcode.cn/problems/jump-game-ii/) · [力扣官方题解](https://leetcode.cn/problems/jump-game-ii/solutions/230241/tiao-yue-you-xi-ii-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

从下标 `0` 跳到最后一项，求最少的跳跃次数。每格给出最大步数，题目保证能到终点。

## 第一步怎么想

1. 对 `[2,3,1,1,4]`，一步最远到下标 `2`，所以先把下标 `1,2` 都当作一步层的候选。若只挑 `2` 当唯一落脚点，就错过了从 `1` 直接跳到 `4` 的方案。
2. 像分层搜索一样考虑。扫完当前一层，收集下一跳能达到的最远下标。只有走到本层右界 `end` 时，才说明本层候选已经比较完，可以把 `jumps` 加一并推进 `end`。
3. 下标 `0` 是零跳层，第一轮后右界为 `2`。再扫 `1,2`，右界推进到 `4`，两跳即可。终点无需再向外跳，扫描到倒数第二项。

## 本题用到的 Python

- `end` 记录已经提交的层的右界，`next_end` 记录正在统计的下一层右界，两者在层末才同步。
- `range(len(nums)-1)` 对单项数组为空，结果自然为零。

## 关键依据

每次推进都覆盖了再跳一步能到达的最远位置，相当于按最少步数逐层搜索。

## 先写一小段

先把 `[2,3,1,1,4]` 的下标分成零跳、一跳、两跳各层，再写一个循环只更新下一层最右点。加上 `i==end` 时才提交跳数的分支。

## Python 3 实现 · 按跳跃次数扩展可达边界

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def jump(self, nums):
        end = next_end = jumps = 0
        for i in range(len(nums) - 1):
            next_end = max(next_end, i + nums[i])
            if i == end:
                jumps += 1
                end = next_end
        return jumps
```

</details>

## 复杂度

时间 O(n)，额外空间 O(1)。

## 自测

`[2,3,1,1,4]` 返回 `2`。单元素数组返回 `0`。
