# 189. 轮转数组

[普通数组](../../../README.md#05-普通数组) · 中等 · [力扣原题](https://leetcode.cn/problems/rotate-array/) · [力扣官方题解](https://leetcode.cn/problems/rotate-array/solutions/551039/xuan-zhuan-shu-zu-by-leetcode-solution-nipk/) · [我的体悟](my-notes.md)

## 题目在问什么

原地把数组向右轮转 `k` 步。越过末尾的值回到开头。

## 第一步怎么想

1. 把数组当成两段来想。`[1,2,3,4,5]` 右移两位，实际要把 `A=[1,2,3]` 和 `B=[4,5]` 的位置交换，且各自内部顺序保持原样。
2. 借一个原地能做的动作。整体反转产生 `B倒序+A倒序`，也就是 `[5,4,3,2,1]`。再分别反转这两段，就得到 `[4,5,1,2,3]`。
3. 写一个接收闭区间的 `reverse(left,right)`，先反转全体，再翻宽度为 `k` 的前段和后段。先 `k %= n`，每走 `n` 步等于原地转一圈。

## 本题用到的 Python

- `nums[left], nums[right] = nums[right], nums[left]` 会先取右侧的两个旧值，再完成交换。
- `nums[:k]` 会复制一段数据。下面用左右下标交换以做到常量额外空间。

## 关键依据

原来的末尾 `k` 项整体移到开头，原前缀紧随其后。

## 先写一小段

先只实现一个 `reverse(left,right)`。在 `[1,2,3,4]` 上反转区间 `1…3` 应得到 `[1,4,3,2]`。确认后再列三次调用的边界。

## Python 3 实现 · 三次反转

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class Solution:
    def rotate(self, nums, k):
        n = len(nums)
        k %= n

        def reverse(left, right):
            while left < right:
                nums[left], nums[right] = nums[right], nums[left]
                left += 1
                right -= 1

        reverse(0, n - 1)
        reverse(0, k - 1)
        reverse(k, n - 1)
```

</details>

## 复杂度

时间 O(n)，原地双指针反转占 O(1) 额外空间。

## 自测

`[1,2,3,4,5]` 右移 `7` 步得到 `[4,5,1,2,3]`。
