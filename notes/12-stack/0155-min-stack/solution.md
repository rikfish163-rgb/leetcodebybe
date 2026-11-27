# 155. 最小栈

[栈](../../../README.md#12-栈) · 中等 · [力扣原题](https://leetcode.cn/problems/min-stack/) · [力扣官方题解](https://leetcode.cn/problems/min-stack/solutions/242190/zui-xiao-zhan-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

实现支持入栈、出栈、读栈顶、读最小值的栈，所有操作都要求常量时间。

## 第一步怎么想

1. 试着只留一个 `minimum`。依次压入 `5,2,4`，当前最小是 `2`。弹 `4` 后仍是 `2`，再弹 `2` 时却需要想起之前的 `5`。只存当前最小值丢失了历史。
2. 栈的历史本来就随层保存。每次压入 `(这个值, 压完后的最小值)`，三个栈帧是 `(5,5),(2,2),(4,2)`。弹掉一层，下一层自带当时的正确最小值。
3. 写 `push` 时拿旧栈顶的第二项和新值求 `min`。两个读取操作从栈顶分别取值和最小值。用两项相同的最小值测试弹出一次后的结果。

## 本题用到的 Python

- `self.stack[-1]` 读最后一项但不移除，`self.stack.pop()` 会移除最后一项。
- 栈帧用两个值的元组保存。访问 `[0]` 是值，`[1]` 是当前层对应的最小值。

## 关键依据

每个栈帧保存的是以该帧为栈顶时整个栈的最小值。

## 先写一小段

只实现 `push`，压入 `5,2,4` 后把栈打印成三对值。再写 `pop` 和 `getMin`，检查弹两次后能读回 `5`。

## Python 3 实现 · 栈帧记录当前最小值

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class MinStack:
    def __init__(self):
        self.stack = []

    def push(self, val):
        minimum = min(val, self.stack[-1][1]) if self.stack else val
        self.stack.append((val, minimum))

    def pop(self):
        self.stack.pop()

    def top(self):
        return self.stack[-1][0]

    def getMin(self):
        return self.stack[-1][1]
```

</details>

## 复杂度

`push`、`pop` 的摊还时间 O(1)，另外两项的时间 O(1)，总空间 O(n)。

## 自测

依次压入 `2,1,1`，弹一次后最小值仍为 `1`，再弹一次后变为 `2`。
