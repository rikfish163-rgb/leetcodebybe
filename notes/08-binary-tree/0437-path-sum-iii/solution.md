# 437. 路径总和 III

[二叉树](../../../README.md#08-二叉树) · 中等 · [力扣原题](https://leetcode.cn/problems/path-sum-iii/) · [力扣官方题解](https://leetcode.cn/problems/path-sum-iii/solutions/1021296/lu-jing-zong-he-iii-by-leetcode-solution-z9td/) · [我的体悟](my-notes.md)

## 题目在问什么

统计和为目标值的向下路径。路径可从任意节点开始或结束，但只能沿父到子的方向走。

## 第一步怎么想

1. 若从每个节点出发各搜一次，虽然容易写，许多路径会重复走。先看一条分支 `10→5→3`，累计和为 `0,10,15,18`。若目标为 `8`，在累计到 `18` 时应该找之前的 `18-8=10`，对应路径 `5→3`。
2. 把第 560 题的前缀和频次放到当前 DFS 路径里。到节点时先在旧频次中查差值，再加入当前前缀，让孩子可以使用。
3. 从一棵子树返回后必须撤销它加入的前缀。根为 `1`、两个孩子都是 `1`，目标为 `0` 时，左孩子的前缀 `2` 如果留在表里，右边也到 `2` 就会误以为能凑出一段。写代码时把加入、递归、撤销放在同一个函数里。

## 本题用到的 Python

- `freq.get(key, 0)` 读取不存在的键得到零，减少一次分支。
- `del freq[prefix]` 在次数归零时删除它，使表中只保留当前路径的前缀。深链时用略高于节点上限的递归限制。

## 关键依据

频次表只应该记录当前节点的祖先路径，兄弟分支无法组成同一条向下路径。

## 先写一小段

先把前缀频次用在一条链 `10→5→3` 上，确认到最后一格时差值查到 `10`。再引入左右分支，在每次返回之前恢复进入这层前的频次。

## Python 3 实现 · 当前递归路径上的前缀和

<details>
<summary>写过第一版后展开参考代码</summary>

```python
import sys


class Solution:
    def pathSum(self, root, targetSum):
        sys.setrecursionlimit(max(sys.getrecursionlimit(), 1100))
        freq = {0: 1}

        def count(node, prefix):
            if node is None:
                return 0
            prefix += node.val
            answer = freq.get(prefix - targetSum, 0)
            freq[prefix] = freq.get(prefix, 0) + 1
            answer += count(node.left, prefix)
            answer += count(node.right, prefix)
            freq[prefix] -= 1
            if freq[prefix] == 0:
                del freq[prefix]
            return answer

        return count(root, 0)
```

</details>

## 复杂度

平均时间 O(n)，频次为零时删键可把额外空间控制在 O(h)。

## 自测

`[1,1,1]`、目标 `0` 返回 `0`。左子树未撤销的前缀可能误计右子树。
