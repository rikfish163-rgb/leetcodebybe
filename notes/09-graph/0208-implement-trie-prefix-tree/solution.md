# 208. 实现 Trie（前缀树）

[图论](../../../README.md#09-图论) · 中等 · [力扣原题](https://leetcode.cn/problems/implement-trie-prefix-tree/) · [力扣官方题解](https://leetcode.cn/problems/implement-trie-prefix-tree/solutions/717239/shi-xian-trie-qian-zhui-shu-by-leetcode-ti500/) · [我的体悟](my-notes.md)

## 题目在问什么

维护一个词集合，支持插入、查找完整词、判断某前缀是否存在。

## 第一步怎么想

1. 插入 `apple` 后，问 `app` 是否存在和问有没有以 `app` 开头的词，答案分别为假与真。说明要分别表示「沿这个前缀走得到」和「这个位置是某个词的结尾」。
2. 画从根出发的 `a→p→p→l→e`，每条边是一字符，末尾 `e` 打标记。后续插入 `app`，前三条边直接复用，再在第三个节点打词尾标记。
3. `insert` 缺边时新建节点。两个查询都先沿字符走，只是 `search` 需要额外检查 `is_end`。把共有的走路过程写成 `_find_prefix`。

## 本题用到的 Python

- 每次 `TrieNode()` 都拥有各自的 `children` 字典，需在 `__init__` 中创建。
- `node.children.get(char)` 让缺失的边返回 `None`，于是查找可以停止。

## 关键依据

有一条字符路径只说明它是某个已插入单词的前缀。

## 先写一小段

先用字典连接 `a→p→p`。给末节点的 `is_end` 分别设真、假，验证「能走到这里」始终为真，而「完整词存在」随着标记变化。

## Python 3 实现 · 前缀树标记词尾

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False


class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def _find_prefix(self, prefix):
        node = self.root
        for char in prefix:
            node = node.children.get(char)
            if node is None:
                return None
        return node

    def search(self, word):
        node = self._find_prefix(word)
        return node is not None and node.is_end

    def startsWith(self, prefix):
        return self._find_prefix(prefix) is not None
```

</details>

## 复杂度

哈希子边下单次操作平均 O(L)，空间最坏 O(S)，S 为插入字符总数。

## 自测

插入 `apple`，查找 `app` 得 `false`，前缀查询 `app` 得 `true`。

## 相关题

- [139. 单词拆分](../../15-dynamic-programming/0139-word-break/solution.md) · 用前缀树从可达断点同时查找多个单词
