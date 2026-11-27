# Python 刷题入门

[返回热题 100 总目录](README.md)

## 卡住时先写这四行

1. **输入和输出。** 用自己的话说一遍。第 1 题给的是整数列表和一个目标值，交回的是两个下标。例如 `[2,7,11]`、目标 `9` 的答案为 `[0,1]`。
2. **手算过程。** 先挑 `2`，再试 `7`，和是 `9` 就停。如果没有碰巧这么顺利，拿每个数和后面的数都试一次也能做对。这一步已经给出了两层循环的写法。
3. **每一步需要记什么。** 看两层循环重复在做什么。固定 `2` 后一直在找 `7`。如果扫过的值和下标能随时查，下次读到 `7` 时直接问「刚才见过 `2` 吗」。
4. **重复什么，何时停止。** 把一次动作写成「计算补数 → 查字典 → 查到就返回 → 查不到就记当前项」。再问一个边界问题。`[3,3]`、目标 `6` 的第一轮为什么只能记，不能返回？

读笔记时可以先盖住代码，用纸写下变量名和含义。写完第一版再对照例子，找出手算和程序第一次走岔的位置。

## 先写一个能运行的小步骤

如果一上来写不出整题，先写一个只做一件事的函数。第 283 题可以先练「逐项读，留下非零值」。

```python
def keep_nonzero(nums):
    kept = []
    for value in nums:
        if value != 0:
            kept.append(value)
    return kept
```

`def` 给这段动作取名，参数 `nums` 是调用时交进来的列表，`return` 把结果交出去。先确认 `keep_nonzero([0, 2, 0, 3])` 得到 `[2, 3]`，再处理原题的要求，想办法把这些值写回原列表并补零。力扣的普通题把函数放在 `class Solution` 里，方法签名多一个 `self`，平台会在调用时提供它。

## 常用的 Python 基础

| 手算时想做的事 | Python 里的写法 | 可以跟着练的题 |
| --- | --- | --- |
| 一项一项读取，同时知道位置 | `for i, value in enumerate(nums)` | [1. 两数之和](notes/01-hash-table/0001-two-sum/solution.md) |
| 从某个位置写到最后 | `for i in range(start, len(nums))`，终点排除 | [283. 移动零](notes/02-two-pointers/0283-move-zeroes/solution.md) |
| 存出现过的值或它的次数 | `set` 记成员，`dict` 记值对应的信息 | [128. 最长连续序列](notes/01-hash-table/0128-longest-consecutive-sequence/solution.md)、[560. 和为 K 的子数组](notes/04-substring/0560-subarray-sum-equals-k/solution.md) |
| 先处理最近暂存的项 | 列表的 `append()` 和 `pop()` 构成栈 | [20. 有效的括号](notes/12-stack/0020-valid-parentheses/solution.md) |
| 按发现顺序处理待办项 | `deque` 的 `append()` 入队、`popleft()` 出队 | [102. 二叉树的层序遍历](notes/08-binary-tree/0102-binary-tree-level-order-traversal/solution.md) |
| 取最小候选，再加入新候选 | `heapq` 的 `heappop()` 和 `heappush()` | [23. 合并 K 个升序链表](notes/07-linked-list/0023-merge-k-sorted-lists/solution.md) |
| 反复做同一种小问题 | 写一个含结束条件的递归函数 | [105. 从前序与中序遍历序列构造二叉树](notes/08-binary-tree/0105-construct-binary-tree-from-preorder-and-inorder-traversal/solution.md) |
| 让多个后续步骤复用先前答案 | 用列表存状态，先写清每个下标代表的子问题 | [70. 爬楼梯](notes/15-dynamic-programming/0070-climbing-stairs/solution.md) |

### 下标、空值和修改

- `nums[0]` 是第一项，`nums[-1]` 是最后一项。计算下标时要主动检查是否越界，尤其在二分、矩阵和字符串题里。`nums[left:right]` 包含 `left`，排除 `right`，还会创建一份新的列表。
- `None` 可以表示空节点，`0` 可以表示有效下标或节点值。字典查存在时用 `key in data`，链表和树查是否为空时用 `node is None`。
- `b = a` 让两个名字引用同一个对象。如果 `a` 是列表，`b.append(...)` 的结果也能从 `a` 看到。回溯题应存 `path.copy()`，这样后来撤销的选择不会改到保存过的答案。
- 判断链表是否相交要用 `a is b`。比较 `.val` 只能知道节点上写的值是否相同。

### 递归与动态规划从一句话开始

递归先给函数定一句承诺，例如第 105 题的 `build(left, right)` 返回这段中序区间所对应的树根。接着想何时能直接返回、怎么把问题拆小，以及拿到子问题的答案后当前层负责接回什么。

动态规划先定义每个位置代表的答案。例如第 70 题的 `dp[i]` 代表走到第 `i` 阶的方案数。再找出第 `i` 项依赖哪几项、最小的几项是什么、应该按什么顺序填。把 `n=3` 的几项在纸上填出，再写循环。

## 在本地手跑一题

把笔记里的 `class Solution` 复制到 `practice.py`，在后面加上自测。第 1 题可以先测重复数字的情况。

```python
answer = Solution().twoSum([3, 3], 6)
assert answer == [0, 1], answer
```

运行 `python3 practice.py`。断言通过时程序可以没有输出。若结果不同，Python 会报错并显示实际答案。对于原地修改题，参考第 283 题，先存 `nums = [0, 1, 0, 3, 12]`，调用 `Solution().moveZeroes(nums)`，再检查 `nums` 的内容。

力扣会提供链表和树的节点类。本地测试这些题时，可以在题解上方加上对应的类。

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Node:
    # 第 138 题用这个类表示带 random 指针的节点。
    def __init__(self, val, next=None, random=None):
        self.val = val
        self.next = next
        self.random = random
```

例如 `ListNode(1, ListNode(2))` 创建 `1→2`，`TreeNode(2, TreeNode(1), TreeNode(3))` 创建左右孩子分别为 `1`、`3` 的根 `2`。链表或树题返回的是真正的节点，可以读 `.val`、`.next`、`.left`、`.right` 验证链接。
