<img src="assets/icon.svg" width="64" height="64" alt="">

# LeetCode 热题 100 · Python 思路笔记

这 100 道题按 17 个专题排列。每道题在自己的目录里有两份笔记。

- `solution.md` 有力扣原题和官方题解的入口，并用独立编写的中文推导和 Python 实现，讲清楚怎么从手算推到变量、条件、循环或递归。点下方题名进入。
- `my-notes.md` 用于记录你自己的体悟。点下方对应的「我的笔记」进入。

刚开始可以先看 [Python 刷题入门](python-basics.md)，再做 [1. 两数之和](notes/01-hash-table/0001-two-sum/solution.md)、[283. 移动零](notes/02-two-pointers/0283-move-zeroes/solution.md) 和 [206. 反转链表](notes/07-linked-list/0206-reverse-linked-list/solution.md)。每一题先照着手算一轮，试着写出变量和循环，再展开参考代码。把自己写的实现、卡点和重做结果填进笔记，做完后在本页勾选。

题单和难度参考 [力扣官方学习计划](https://leetcode.cn/studyplan/top-100-liked/)，索引形式参考 [liuchuo/LeetCode-Top100](https://github.com/liuchuo/LeetCode-Top100)。

## 专题导航

1. [哈希（3）](#01-哈希)
2. [双指针（4）](#02-双指针)
3. [滑动窗口（2）](#03-滑动窗口)
4. [子串（3）](#04-子串)
5. [普通数组（5）](#05-普通数组)
6. [矩阵（4）](#06-矩阵)
7. [链表（14）](#07-链表)
8. [二叉树（15）](#08-二叉树)
9. [图论（4）](#09-图论)
10. [回溯（8）](#10-回溯)
11. [二分查找（6）](#11-二分查找)
12. [栈（5）](#12-栈)
13. [堆（3）](#13-堆)
14. [贪心算法（4）](#14-贪心算法)
15. [动态规划（10）](#15-动态规划)
16. [多维动态规划（5）](#16-多维动态规划)
17. [技巧（5）](#17-技巧)

## 01 哈希

- [ ] [1. 两数之和](notes/01-hash-table/0001-two-sum/solution.md) · 简单 · 哈希表查补数 · [我的笔记](notes/01-hash-table/0001-two-sum/my-notes.md)
- [ ] [49. 字母异位词分组](notes/01-hash-table/0049-group-anagrams/solution.md) · 中等 · 排序后的字符串作键 · [我的笔记](notes/01-hash-table/0049-group-anagrams/my-notes.md)
- [ ] [128. 最长连续序列](notes/01-hash-table/0128-longest-consecutive-sequence/solution.md) · 中等 · 哈希集合找序列起点 · [我的笔记](notes/01-hash-table/0128-longest-consecutive-sequence/my-notes.md)

## 02 双指针

- [ ] [283. 移动零](notes/02-two-pointers/0283-move-zeroes/solution.md) · 简单 · 读写双指针 · [我的笔记](notes/02-two-pointers/0283-move-zeroes/my-notes.md)
- [ ] [11. 盛最多水的容器](notes/02-two-pointers/0011-container-with-most-water/solution.md) · 中等 · 从两端收缩 · [我的笔记](notes/02-two-pointers/0011-container-with-most-water/my-notes.md)
- [ ] [15. 三数之和](notes/02-two-pointers/0015-3sum/solution.md) · 中等 · 排序后固定一项 · [我的笔记](notes/02-two-pointers/0015-3sum/my-notes.md)
- [ ] [42. 接雨水](notes/02-two-pointers/0042-trapping-rain-water/solution.md) · 困难 · 双指针维护两侧最高高度 · [我的笔记](notes/02-two-pointers/0042-trapping-rain-water/my-notes.md)

## 03 滑动窗口

- [ ] [3. 无重复字符的最长子串](notes/03-sliding-window/0003-longest-substring-without-repeating-characters/solution.md) · 中等 · 用上次出现位置收缩窗口 · [我的笔记](notes/03-sliding-window/0003-longest-substring-without-repeating-characters/my-notes.md)
- [ ] [438. 找到字符串中所有字母异位词](notes/03-sliding-window/0438-find-all-anagrams-in-a-string/solution.md) · 中等 · 固定长度窗口比较频次 · [我的笔记](notes/03-sliding-window/0438-find-all-anagrams-in-a-string/my-notes.md)

## 04 子串

- [ ] [560. 和为 K 的子数组](notes/04-substring/0560-subarray-sum-equals-k/solution.md) · 中等 · 前缀和计数 · [我的笔记](notes/04-substring/0560-subarray-sum-equals-k/my-notes.md)
- [ ] [239. 滑动窗口最大值](notes/04-substring/0239-sliding-window-maximum/solution.md) · 困难 · 单调队列存下标 · [我的笔记](notes/04-substring/0239-sliding-window-maximum/my-notes.md)
- [ ] [76. 最小覆盖子串](notes/04-substring/0076-minimum-window-substring/solution.md) · 困难 · 可变长度窗口维护字符缺口 · [我的笔记](notes/04-substring/0076-minimum-window-substring/my-notes.md)

## 05 普通数组

- [ ] [53. 最大子数组和](notes/05-array/0053-maximum-subarray/solution.md) · 中等 · 以当前位置结尾的最大和 · [我的笔记](notes/05-array/0053-maximum-subarray/my-notes.md)
- [ ] [56. 合并区间](notes/05-array/0056-merge-intervals/solution.md) · 中等 · 按左端点排序后合并 · [我的笔记](notes/05-array/0056-merge-intervals/my-notes.md)
- [ ] [189. 轮转数组](notes/05-array/0189-rotate-array/solution.md) · 中等 · 三次反转 · [我的笔记](notes/05-array/0189-rotate-array/my-notes.md)
- [ ] [238. 除自身以外数组的乘积](notes/05-array/0238-product-of-array-except-self/solution.md) · 中等 · 前缀积和后缀积 · [我的笔记](notes/05-array/0238-product-of-array-except-self/my-notes.md)
- [ ] [41. 缺失的第一个正数](notes/05-array/0041-first-missing-positive/solution.md) · 困难 · 把正数放回对应下标 · [我的笔记](notes/05-array/0041-first-missing-positive/my-notes.md)

## 06 矩阵

- [ ] [73. 矩阵置零](notes/06-matrix/0073-set-matrix-zeroes/solution.md) · 中等 · 用首行首列标记 · [我的笔记](notes/06-matrix/0073-set-matrix-zeroes/my-notes.md)
- [ ] [54. 螺旋矩阵](notes/06-matrix/0054-spiral-matrix/solution.md) · 中等 · 四条边界逐层收缩 · [我的笔记](notes/06-matrix/0054-spiral-matrix/my-notes.md)
- [ ] [48. 旋转图像](notes/06-matrix/0048-rotate-image/solution.md) · 中等 · 转置后反转每行 · [我的笔记](notes/06-matrix/0048-rotate-image/my-notes.md)
- [ ] [240. 搜索二维矩阵 II](notes/06-matrix/0240-search-a-2d-matrix-ii/solution.md) · 中等 · 从右上角逐步排除 · [我的笔记](notes/06-matrix/0240-search-a-2d-matrix-ii/my-notes.md)

## 07 链表

- [ ] [160. 相交链表](notes/07-linked-list/0160-intersection-of-two-linked-lists/solution.md) · 简单 · 双指针换头抵消长度差 · [我的笔记](notes/07-linked-list/0160-intersection-of-two-linked-lists/my-notes.md)
- [ ] [206. 反转链表](notes/07-linked-list/0206-reverse-linked-list/solution.md) · 简单 · 逐个反转 `next` · [我的笔记](notes/07-linked-list/0206-reverse-linked-list/my-notes.md)
- [ ] [234. 回文链表](notes/07-linked-list/0234-palindrome-linked-list/solution.md) · 简单 · 反转后半段比较 · [我的笔记](notes/07-linked-list/0234-palindrome-linked-list/my-notes.md)
- [ ] [141. 环形链表](notes/07-linked-list/0141-linked-list-cycle/solution.md) · 简单 · 快慢指针检测环 · [我的笔记](notes/07-linked-list/0141-linked-list-cycle/my-notes.md)
- [ ] [142. 环形链表 II](notes/07-linked-list/0142-linked-list-cycle-ii/solution.md) · 中等 · 相遇后定位环入口 · [我的笔记](notes/07-linked-list/0142-linked-list-cycle-ii/my-notes.md)
- [ ] [21. 合并两个有序链表](notes/07-linked-list/0021-merge-two-sorted-lists/solution.md) · 简单 · 虚拟头与合并尾指针 · [我的笔记](notes/07-linked-list/0021-merge-two-sorted-lists/my-notes.md)
- [ ] [2. 两数相加](notes/07-linked-list/0002-add-two-numbers/solution.md) · 中等 · 逐位相加维护进位 · [我的笔记](notes/07-linked-list/0002-add-two-numbers/my-notes.md)
- [ ] [19. 删除链表的倒数第 N 个结点](notes/07-linked-list/0019-remove-nth-node-from-end-of-list/solution.md) · 中等 · 虚拟头与固定指针间距 · [我的笔记](notes/07-linked-list/0019-remove-nth-node-from-end-of-list/my-notes.md)
- [ ] [24. 两两交换链表中的节点](notes/07-linked-list/0024-swap-nodes-in-pairs/solution.md) · 中等 · 成对重接节点 · [我的笔记](notes/07-linked-list/0024-swap-nodes-in-pairs/my-notes.md)
- [ ] [25. K 个一组翻转链表](notes/07-linked-list/0025-reverse-nodes-in-k-group/solution.md) · 困难 · 确认完整分组后原地反转 · [我的笔记](notes/07-linked-list/0025-reverse-nodes-in-k-group/my-notes.md)
- [ ] [138. 随机链表的复制](notes/07-linked-list/0138-copy-list-with-random-pointer/solution.md) · 中等 · 用映射连接复制节点 · [我的笔记](notes/07-linked-list/0138-copy-list-with-random-pointer/my-notes.md)
- [ ] [148. 排序链表](notes/07-linked-list/0148-sort-list/solution.md) · 中等 · 自底向上归并排序 · [我的笔记](notes/07-linked-list/0148-sort-list/my-notes.md)
- [ ] [23. 合并 K 个升序链表](notes/07-linked-list/0023-merge-k-sorted-lists/solution.md) · 困难 · 小顶堆合并有序链表 · [我的笔记](notes/07-linked-list/0023-merge-k-sorted-lists/my-notes.md)
- [ ] [146. LRU 缓存](notes/07-linked-list/0146-lru-cache/solution.md) · 中等 · 哈希表配合双向链表 · [我的笔记](notes/07-linked-list/0146-lru-cache/my-notes.md)

## 08 二叉树

- [ ] [94. 二叉树的中序遍历](notes/08-binary-tree/0094-binary-tree-inorder-traversal/solution.md) · 简单 · 显式栈实现中序遍历 · [我的笔记](notes/08-binary-tree/0094-binary-tree-inorder-traversal/my-notes.md)
- [ ] [104. 二叉树的最大深度](notes/08-binary-tree/0104-maximum-depth-of-binary-tree/solution.md) · 简单 · 显式栈记录深度 · [我的笔记](notes/08-binary-tree/0104-maximum-depth-of-binary-tree/my-notes.md)
- [ ] [226. 翻转二叉树](notes/08-binary-tree/0226-invert-binary-tree/solution.md) · 简单 · 递归交换左右孩子 · [我的笔记](notes/08-binary-tree/0226-invert-binary-tree/my-notes.md)
- [ ] [101. 对称二叉树](notes/08-binary-tree/0101-symmetric-tree/solution.md) · 简单 · 成对比较镜像子树 · [我的笔记](notes/08-binary-tree/0101-symmetric-tree/my-notes.md)
- [ ] [543. 二叉树的直径](notes/08-binary-tree/0543-diameter-of-binary-tree/solution.md) · 简单 · 后序求高度并更新最长路径 · [我的笔记](notes/08-binary-tree/0543-diameter-of-binary-tree/my-notes.md)
- [ ] [102. 二叉树的层序遍历](notes/08-binary-tree/0102-binary-tree-level-order-traversal/solution.md) · 中等 · 广度优先遍历按层分组 · [我的笔记](notes/08-binary-tree/0102-binary-tree-level-order-traversal/my-notes.md)
- [ ] [108. 将有序数组转换为二叉搜索树](notes/08-binary-tree/0108-convert-sorted-array-to-binary-search-tree/solution.md) · 简单 · 用中点构造平衡搜索树 · [我的笔记](notes/08-binary-tree/0108-convert-sorted-array-to-binary-search-tree/my-notes.md)
- [ ] [98. 验证二叉搜索树](notes/08-binary-tree/0098-validate-binary-search-tree/solution.md) · 中等 · 沿树路径传递开区间 · [我的笔记](notes/08-binary-tree/0098-validate-binary-search-tree/my-notes.md)
- [ ] [230. 二叉搜索树中第 K 小的元素](notes/08-binary-tree/0230-kth-smallest-element-in-a-bst/solution.md) · 中等 · 中序遍历定位第 k 项 · [我的笔记](notes/08-binary-tree/0230-kth-smallest-element-in-a-bst/my-notes.md)
- [ ] [199. 二叉树的右视图](notes/08-binary-tree/0199-binary-tree-right-side-view/solution.md) · 中等 · 层序遍历取每层最后节点 · [我的笔记](notes/08-binary-tree/0199-binary-tree-right-side-view/my-notes.md)
- [ ] [114. 二叉树展开为链表](notes/08-binary-tree/0114-flatten-binary-tree-to-linked-list/solution.md) · 中等 · 原地重接前序后继 · [我的笔记](notes/08-binary-tree/0114-flatten-binary-tree-to-linked-list/my-notes.md)
- [ ] [105. 从前序与中序遍历序列构造二叉树](notes/08-binary-tree/0105-construct-binary-tree-from-preorder-and-inorder-traversal/solution.md) · 中等 · 前序确定根，中序切分范围 · [我的笔记](notes/08-binary-tree/0105-construct-binary-tree-from-preorder-and-inorder-traversal/my-notes.md)
- [ ] [437. 路径总和 III](notes/08-binary-tree/0437-path-sum-iii/solution.md) · 中等 · 当前递归路径上的前缀和 · [我的笔记](notes/08-binary-tree/0437-path-sum-iii/my-notes.md)
- [ ] [236. 二叉树的最近公共祖先](notes/08-binary-tree/0236-lowest-common-ancestor-of-a-binary-tree/solution.md) · 中等 · 记录父节点并沿父链找交点 · [我的笔记](notes/08-binary-tree/0236-lowest-common-ancestor-of-a-binary-tree/my-notes.md)
- [ ] [124. 二叉树中的最大路径和](notes/08-binary-tree/0124-binary-tree-maximum-path-sum/solution.md) · 困难 · 向上交一条链，整体可取两条 · [我的笔记](notes/08-binary-tree/0124-binary-tree-maximum-path-sum/my-notes.md)

## 09 图论

- [ ] [200. 岛屿数量](notes/09-graph/0200-number-of-islands/solution.md) · 中等 · 洪泛遍历每个连通分量 · [我的笔记](notes/09-graph/0200-number-of-islands/my-notes.md)
- [ ] [994. 腐烂的橘子](notes/09-graph/0994-rotting-oranges/solution.md) · 中等 · 多源广度优先搜索 · [我的笔记](notes/09-graph/0994-rotting-oranges/my-notes.md)
- [ ] [207. 课程表](notes/09-graph/0207-course-schedule/solution.md) · 中等 · 入度表做拓扑排序 · [我的笔记](notes/09-graph/0207-course-schedule/my-notes.md)
- [ ] [208. 实现 Trie（前缀树）](notes/09-graph/0208-implement-trie-prefix-tree/solution.md) · 中等 · 前缀树标记词尾 · [我的笔记](notes/09-graph/0208-implement-trie-prefix-tree/my-notes.md)

## 10 回溯

- [ ] [46. 全排列](notes/10-backtracking/0046-permutations/solution.md) · 中等 · 路径加使用标记 · [我的笔记](notes/10-backtracking/0046-permutations/my-notes.md)
- [ ] [78. 子集](notes/10-backtracking/0078-subsets/solution.md) · 中等 · 按下标递增构造子集 · [我的笔记](notes/10-backtracking/0078-subsets/my-notes.md)
- [ ] [17. 电话号码的字母组合](notes/10-backtracking/0017-letter-combinations-of-a-phone-number/solution.md) · 中等 · 按数字分层枚举字母 · [我的笔记](notes/10-backtracking/0017-letter-combinations-of-a-phone-number/my-notes.md)
- [ ] [39. 组合总和](notes/10-backtracking/0039-combination-sum/solution.md) · 中等 · 从当前下标继续以允许重复选 · [我的笔记](notes/10-backtracking/0039-combination-sum/my-notes.md)
- [ ] [22. 括号生成](notes/10-backtracking/0022-generate-parentheses/solution.md) · 中等 · 用已用左右括号数剪枝 · [我的笔记](notes/10-backtracking/0022-generate-parentheses/my-notes.md)
- [ ] [79. 单词搜索](notes/10-backtracking/0079-word-search/solution.md) · 中等 · 网格 DFS 与路径访问标记 · [我的笔记](notes/10-backtracking/0079-word-search/my-notes.md)
- [ ] [131. 分割回文串](notes/10-backtracking/0131-palindrome-partitioning/solution.md) · 中等 · 按回文前缀切分 · [我的笔记](notes/10-backtracking/0131-palindrome-partitioning/my-notes.md)
- [ ] [51. N 皇后](notes/10-backtracking/0051-n-queens/solution.md) · 困难 · 以行递归并标记冲突列和对角线 · [我的笔记](notes/10-backtracking/0051-n-queens/my-notes.md)

## 11 二分查找

- [ ] [35. 搜索插入位置](notes/11-binary-search/0035-search-insert-position/solution.md) · 简单 · 二分找第一个不小于目标的位置 · [我的笔记](notes/11-binary-search/0035-search-insert-position/my-notes.md)
- [ ] [74. 搜索二维矩阵](notes/11-binary-search/0074-search-a-2d-matrix/solution.md) · 中等 · 把矩阵作为有序一维数组二分 · [我的笔记](notes/11-binary-search/0074-search-a-2d-matrix/my-notes.md)
- [ ] [34. 在排序数组中查找元素的第一个和最后一个位置](notes/11-binary-search/0034-find-first-and-last-position-of-element-in-sorted-array/solution.md) · 中等 · 二分两个不同的边界 · [我的笔记](notes/11-binary-search/0034-find-first-and-last-position-of-element-in-sorted-array/my-notes.md)
- [ ] [33. 搜索旋转排序数组](notes/11-binary-search/0033-search-in-rotated-sorted-array/solution.md) · 中等 · 判断有序半段后排除 · [我的笔记](notes/11-binary-search/0033-search-in-rotated-sorted-array/my-notes.md)
- [ ] [153. 寻找旋转排序数组中的最小值](notes/11-binary-search/0153-find-minimum-in-rotated-sorted-array/solution.md) · 中等 · 与右端值比较定位旋转点 · [我的笔记](notes/11-binary-search/0153-find-minimum-in-rotated-sorted-array/my-notes.md)
- [ ] [4. 寻找两个正序数组的中位数](notes/11-binary-search/0004-median-of-two-sorted-arrays/solution.md) · 困难 · 二分较短数组的切分点 · [我的笔记](notes/11-binary-search/0004-median-of-two-sorted-arrays/my-notes.md)

## 12 栈

- [ ] [20. 有效的括号](notes/12-stack/0020-valid-parentheses/solution.md) · 简单 · 用栈匹配最近的左括号 · [我的笔记](notes/12-stack/0020-valid-parentheses/my-notes.md)
- [ ] [155. 最小栈](notes/12-stack/0155-min-stack/solution.md) · 中等 · 栈帧记录当前最小值 · [我的笔记](notes/12-stack/0155-min-stack/my-notes.md)
- [ ] [394. 字符串解码](notes/12-stack/0394-decode-string/solution.md) · 中等 · 用栈保存进入括号前的状态 · [我的笔记](notes/12-stack/0394-decode-string/my-notes.md)
- [ ] [739. 每日温度](notes/12-stack/0739-daily-temperatures/solution.md) · 中等 · 单调栈保存尚无答案的日期 · [我的笔记](notes/12-stack/0739-daily-temperatures/my-notes.md)
- [ ] [84. 柱状图中最大的矩形](notes/12-stack/0084-largest-rectangle-in-histogram/solution.md) · 困难 · 单调栈找柱子的可延伸宽度 · [我的笔记](notes/12-stack/0084-largest-rectangle-in-histogram/my-notes.md)

## 13 堆

- [ ] [215. 数组中的第 K 个最大元素](notes/13-heap/0215-kth-largest-element-in-an-array/solution.md) · 中等 · 三路分区快速选择 · [我的笔记](notes/13-heap/0215-kth-largest-element-in-an-array/my-notes.md)
- [ ] [347. 前 K 个高频元素](notes/13-heap/0347-top-k-frequent-elements/solution.md) · 中等 · 频次桶从高到低取值 · [我的笔记](notes/13-heap/0347-top-k-frequent-elements/my-notes.md)
- [ ] [295. 数据流的中位数](notes/13-heap/0295-find-median-from-data-stream/solution.md) · 困难 · 双堆维护中位数两侧 · [我的笔记](notes/13-heap/0295-find-median-from-data-stream/my-notes.md)

## 14 贪心算法

- [ ] [121. 买卖股票的最佳时机](notes/14-greedy/0121-best-time-to-buy-and-sell-stock/solution.md) · 简单 · 扫过的最低买价 · [我的笔记](notes/14-greedy/0121-best-time-to-buy-and-sell-stock/my-notes.md)
- [ ] [55. 跳跃游戏](notes/14-greedy/0055-jump-game/solution.md) · 中等 · 维护可达的最远下标 · [我的笔记](notes/14-greedy/0055-jump-game/my-notes.md)
- [ ] [45. 跳跃游戏 II](notes/14-greedy/0045-jump-game-ii/solution.md) · 中等 · 按跳跃次数扩展可达边界 · [我的笔记](notes/14-greedy/0045-jump-game-ii/my-notes.md)
- [ ] [763. 划分字母区间](notes/14-greedy/0763-partition-labels/solution.md) · 中等 · 用字符最后位置决定切点 · [我的笔记](notes/14-greedy/0763-partition-labels/my-notes.md)

## 15 动态规划

- [ ] [70. 爬楼梯](notes/15-dynamic-programming/0070-climbing-stairs/solution.md) · 简单 · 滚动维护前两层方案数 · [我的笔记](notes/15-dynamic-programming/0070-climbing-stairs/my-notes.md)
- [ ] [118. 杨辉三角](notes/15-dynamic-programming/0118-pascals-triangle/solution.md) · 简单 · 由上一行构造下一行 · [我的笔记](notes/15-dynamic-programming/0118-pascals-triangle/my-notes.md)
- [ ] [198. 打家劫舍](notes/15-dynamic-programming/0198-house-robber/solution.md) · 中等 · 在偷与不偷之间取较大值 · [我的笔记](notes/15-dynamic-programming/0198-house-robber/my-notes.md)
- [ ] [279. 完全平方数](notes/15-dynamic-programming/0279-perfect-squares/solution.md) · 中等 · 枚举分解里的最后一个平方数 · [我的笔记](notes/15-dynamic-programming/0279-perfect-squares/my-notes.md)
- [ ] [322. 零钱兑换](notes/15-dynamic-programming/0322-coin-change/solution.md) · 中等 · 按金额递增做最少硬币数 DP · [我的笔记](notes/15-dynamic-programming/0322-coin-change/my-notes.md)
- [ ] [139. 单词拆分](notes/15-dynamic-programming/0139-word-break/solution.md) · 中等 · 用可达前缀判断能否切词 · [我的笔记](notes/15-dynamic-programming/0139-word-break/my-notes.md)
- [ ] [300. 最长递增子序列](notes/15-dynamic-programming/0300-longest-increasing-subsequence/solution.md) · 中等 · 维护各长度最小结尾 · [我的笔记](notes/15-dynamic-programming/0300-longest-increasing-subsequence/my-notes.md)
- [ ] [152. 乘积最大子数组](notes/15-dynamic-programming/0152-maximum-product-subarray/solution.md) · 中等 · 同时追踪最大积和最小积 · [我的笔记](notes/15-dynamic-programming/0152-maximum-product-subarray/my-notes.md)
- [ ] [416. 分割等和子集](notes/15-dynamic-programming/0416-partition-equal-subset-sum/solution.md) · 中等 · 用倒序更新做 0/1 背包 · [我的笔记](notes/15-dynamic-programming/0416-partition-equal-subset-sum/my-notes.md)
- [ ] [32. 最长有效括号](notes/15-dynamic-programming/0032-longest-valid-parentheses/solution.md) · 困难 · 记录以当前位置结尾的有效括号长度 · [我的笔记](notes/15-dynamic-programming/0032-longest-valid-parentheses/my-notes.md)

## 16 多维动态规划

- [ ] [62. 不同路径](notes/16-multidimensional-dp/0062-unique-paths/solution.md) · 中等 · 网格路径计数 · [我的笔记](notes/16-multidimensional-dp/0062-unique-paths/my-notes.md)
- [ ] [64. 最小路径和](notes/16-multidimensional-dp/0064-minimum-path-sum/solution.md) · 中等 · 网格上累加最小路径代价 · [我的笔记](notes/16-multidimensional-dp/0064-minimum-path-sum/my-notes.md)
- [ ] [5. 最长回文子串](notes/16-multidimensional-dp/0005-longest-palindromic-substring/solution.md) · 中等 · 按长度填回文区间表 · [我的笔记](notes/16-multidimensional-dp/0005-longest-palindromic-substring/my-notes.md)
- [ ] [1143. 最长公共子序列](notes/16-multidimensional-dp/1143-longest-common-subsequence/solution.md) · 中等 · 比较前缀的最后一个字符 · [我的笔记](notes/16-multidimensional-dp/1143-longest-common-subsequence/my-notes.md)
- [ ] [72. 编辑距离](notes/16-multidimensional-dp/0072-edit-distance/solution.md) · 中等 · 前缀之间做编辑距离 DP · [我的笔记](notes/16-multidimensional-dp/0072-edit-distance/my-notes.md)

## 17 技巧

- [ ] [136. 只出现一次的数字](notes/17-techniques/0136-single-number/solution.md) · 简单 · 用异或抵消成对值 · [我的笔记](notes/17-techniques/0136-single-number/my-notes.md)
- [ ] [169. 多数元素](notes/17-techniques/0169-majority-element/solution.md) · 简单 · 多数投票抵消不同值 · [我的笔记](notes/17-techniques/0169-majority-element/my-notes.md)
- [ ] [75. 颜色分类](notes/17-techniques/0075-sort-colors/solution.md) · 中等 · 荷兰国旗三段划分 · [我的笔记](notes/17-techniques/0075-sort-colors/my-notes.md)
- [ ] [31. 下一个排列](notes/17-techniques/0031-next-permutation/solution.md) · 中等 · 增大最右可变位置后恢复最小后缀 · [我的笔记](notes/17-techniques/0031-next-permutation/my-notes.md)
- [ ] [287. 寻找重复数](notes/17-techniques/0287-find-the-duplicate-number/solution.md) · 中等 · 把下标和值视作链表找环入口 · [我的笔记](notes/17-techniques/0287-find-the-duplicate-number/my-notes.md)

---

Created in [T3 Code](https://t3.codes).
