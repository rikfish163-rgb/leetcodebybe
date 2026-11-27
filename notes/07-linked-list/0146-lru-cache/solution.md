# 146. LRU 缓存

[链表](../../../README.md#07-链表) · 中等 · [力扣原题](https://leetcode.cn/problems/lru-cache/) · [力扣官方题解](https://leetcode.cn/problems/lru-cache/solutions/259678/lruhuan-cun-ji-zhi-by-leetcode-solution/) · [我的体悟](my-notes.md)

## 题目在问什么

实现固定容量缓存。读取或写入一个键后它成为最近使用项，超容量时淘汰最久未使用的键。两个操作都要求平均常量时间。

## 第一步怎么想

1. 画一个容量为 `2` 的缓存。依次放入 `1,2`，顺序是最近 `2,1`。再读 `1`，顺序变成 `1,2`。放入 `3` 超容量，这次该丢 `2`。
2. 字典适合按键找到缓存项，但还需快速把命中的项挪到队头。普通列表中间删一项会移动很多元素。双向链表中一项知道前后邻居，拿到这个节点后只改邻居的引用即可摘下它。
3. 先写小操作 `_unlink` 和 `_add_front`，再写读写。期望字典和链表始终对应，淘汰时先留住尾项引用，两边各删一次。虚拟头尾让首尾操作也有前后邻居。

## 本题用到的 Python

- `__init__` 在创建对象时设置各字段。缓存的节点类型自带 `key/value/prev/next`，与平台链表题节点无关。
- `dict.get(key)` 找不到时返回 `None`。`del self.nodes[key]` 会删除映射，已找到的待淘汰节点自带自己的键。

## 关键依据

两个结构始终保存同一批键，尾节点就是最久未使用的条目。

## 先写一小段

先对 `头→2→1→尾` 只练一次摘下 `1`、放到头后。顺向和逆向都能读回 `头→1→2→尾` 后，再加字典查找与尾项淘汰。

## Python 3 实现 · 哈希表配合双向链表

<details>
<summary>写过第一版后展开参考代码</summary>

```python
class CacheNode:
    def __init__(self, key=0, value=0):
        self.key = key
        self.value = value
        self.prev = None
        self.next = None


class LRUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.nodes = {}
        self.head = CacheNode()
        self.tail = CacheNode()
        self.head.next = self.tail
        self.tail.prev = self.head

    def _unlink(self, node):
        node.prev.next = node.next
        node.next.prev = node.prev

    def _add_front(self, node):
        first = self.head.next
        node.prev, node.next = self.head, first
        self.head.next = first.prev = node

    def get(self, key):
        node = self.nodes.get(key)
        if node is None:
            return -1
        self._unlink(node)
        self._add_front(node)
        return node.value

    def put(self, key, value):
        node = self.nodes.get(key)
        if node is None:
            node = self.nodes[key] = CacheNode(key, value)
        else:
            node.value = value
            self._unlink(node)
        self._add_front(node)
        if len(self.nodes) > self.capacity:
            oldest = self.tail.prev
            self._unlink(oldest)
            del self.nodes[oldest.key]
```

</details>

## 复杂度

`get` 和 `put` 平均 O(1)，空间 O(capacity)。

## 自测

容量 `2` 时执行 `put(1,1)`、`put(2,2)`、`get(1)`、`put(3,3)`，再读 `2` 应返回 `-1`。
