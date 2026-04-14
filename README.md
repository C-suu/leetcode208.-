# leetcode208.-

<img width="1146" height="1510" alt="image" src="https://github.com/user-attachments/assets/e55da91a-f082-492d-aaaa-0f03f3a81bc9" />

按照既定的七步详细拆解要求，对这道“实现 Trie (前缀树)”的代码进行全方位解析：

### （1）题目白话文解释

题目的核心诉求是：设计一种名为\*\*“前缀树”（Trie，发音同 "try"）\*\*的特殊数据结构。这种数据结构主要用于高效地存储和查找大量的字符串（比如整个英语字典）。
它需要支持三个核心功能：

1.  **插入 (`insert`)**：把一个完整的单词存入树中。
2.  **搜索 (`search`)**：精确查找某个单词是否完整地存在于树中。
3.  **前缀匹配 (`startsWith`)**：查找树中是否已经存入了以某个特定“前缀”开头的单词。

**生僻/关键概念解释：**

  * **前缀树的形态**：可以将其想象成一本查字典的索引。从根节点开始，每往下走一步代表一个字母。比如存入 "apple" 和 "app"，它们会共享前面的 "a"、"p"、"p" 这三个节点。这种“共享前缀”的特性，极其节省存储空间，并且查找速度极快。
  * **`__slots__`**：这是 Python 中的一个高级特性。在定义类时使用它，可以阻止 Python 为每个实例创建一个动态字典（`__dict__`）来保存属性，从而大幅度节省内存空间，并略微提升属性访问速度。在前缀树这种可能包含几十万个节点的数据结构中，节省内存尤为关键。

-----

### （2）代码解题思路来源

这段代码采用了**面向对象**和**多叉树**的设计思路。

1.  **节点设计 (`Node` 类)**：
      * 树是由一个个节点相连构成的。每个节点需要具备两个维度的信息：
      * **通向下一层的路 (`son` 字典)**：记录当前字母后面接了哪些字母。字典的键是字符，值是下一个 `Node` 对象。
      * **终点标记 (`end` 布尔值)**：标记从根节点一路走到当前节点，沿途字母拼起来的字符串，是否构成了一个被真实插入过的**完整单词**。如果不加这个标记，存入 "apple" 后，就无法区分 "app" 到底是单独存入的单词，还是仅仅作为 "apple" 的过渡前缀。
2.  **树的操作设计 (`Trie` 类)**：
      * **初始化**：准备一个没有任何字母的“虚”根节点，作为一切单词的起点。
      * **插入逻辑**：顺着给定的单词字母，在树中一级一级往下走。遇到没有路（字典里没这个字母）的情况，就当场新建一个节点（铺路）。单词遍历完后，在最后停步的节点上打上 `end = True` 的标记。
      * **查找逻辑统合 (`find` 辅助方法)**：因为 `search` 和 `startsWith` 极其相似，代码提取了一个公共方法 `find`。顺着字母走，如果中途断路了，说明连前缀都没有，返回 `0`。如果顺利走完，再看最后的节点有没有 `end` 标记：有则代表是一个完整单词（返回 `2`），没有则代表仅仅是一个前缀（返回 `1`）。

-----

### （3）带有注释的代码

```python
class Node:
    # 内存优化：限制 Node 类只能有 'son' 和 'end' 两个属性，拒绝动态添加其他属性
    __slots__ = 'son', 'end'

    def __init__(self):
        # son 是一个字典，用于存储子节点。格式如 {'a': Node_A, 'b': Node_B}
        self.son = {}
        # end 标记该节点是否为某个已插入单词的最后一个字符
        self.end = False

class Trie:
    def __init__(self):
        # 树的起点，一个不包含实际字符的虚拟根节点
        self.root = Node()

    def insert(self, word: str) -> None:
        # 从根节点开始往下走
        cur = self.root
        for c in word:
            # 如果当前字符 c 不在当前节点的子节点列表中
            if c not in cur.son:  
                # 创建一个新节点，并将当前字符 c 作为键与之绑定
                cur.son[c] = Node()  
            # 游标 cur 移动到对应的子节点，继续处理下一个字符
            cur = cur.son[c]
        # 整个单词的字符都挂载完毕，将最后停留的节点标记为单词结尾
        cur.end = True

    # 内部辅助方法：整合精确搜索和前缀搜索的公共逻辑
    def find(self, word: str) -> int:
        cur = self.root
        for c in word:
            # 如果中途发现某个字符不在路径上，直接断定查找失败
            if c not in cur.son:  
                return 0 # 返回 0 代表连前缀都不存在
            # 顺着路径继续往下走
            cur = cur.son[c]
        # 循环结束，说明前缀是存在的。根据 end 标记区分是完整单词还是仅为前缀
        # 返回 2 代表是完整匹配的单词，返回 1 代表只是匹配了前缀
        return 2 if cur.end else 1

    def search(self, word: str) -> bool:
        # 只有 find 返回 2，才说明树中完整存在这个单词
        return self.find(word) == 2

    def startsWith(self, prefix: str) -> bool:
        # 只要 find 返回的不是 0 (即返回 1 或 2)，就说明该前缀存在
        return self.find(prefix) != 0
```

-----

### （4）每一行代码详细解释

1.  `class Node:`：定义前缀树的节点类。
2.  `__slots__ = 'son', 'end'`：声明类实例仅允许包含 `son` 和 `end` 这两个属性，禁止动态生成 `__dict__` 以节约内存。
3.  `def __init__(self):`：节点类的初始化构造函数。
4.  `self.son = {}`：初始化一个空字典，用于映射下一层级的字符到对应的 `Node` 实例。
5.  `self.end = False`：初始化完整单词标记为假，默认新创建的节点只是个过渡节点，不是单词结尾。
6.  `class Trie:`：定义前缀树的主操作类。
7.  `def __init__(self):`：前缀树的初始化构造函数。
8.  `self.root = Node()`：在树中创建一个作为总入口的根节点，赋值给实例变量 `root`。
9.  `def insert(self, word: str) -> None:`：定义插入方法，接收一个字符串参数 `word`，无返回值。
10. `cur = self.root`：设置一个游标变量 `cur`，初始指向整棵树的根节点。
11. `for c in word:`：开始遍历待插入单词的每一个字符。
12. `if c not in cur.son:`：检查当前游标所在节点的字典中，是否已经存在以字符 `c` 为键的路径。
13. `cur.son[c] = Node()`：如果不存在，则实例化一个新的 `Node` 对象，并将其赋值给字典 `son` 中的键 `c`。
14. `cur = cur.son[c]`：将游标 `cur` 移动到刚刚找到（或新建）的子节点上，准备处理下一次循环的字符。
15. `cur.end = True`：`for` 循环结束后，说明单词的所有字符已处理完毕，将游标最终停留的节点的 `end` 属性设为真，确认这是一个单词的终点。
16. `def find(self, word: str) -> int:`：定义供内部调用的辅助方法，接收字符串，返回整数状态码（0代表无匹配，1代表前缀匹配，2代表完整匹配）。
17. `cur = self.root`：重置游标 `cur` 到根节点，准备开始一轮新的遍历。
18. `for c in word:`：遍历待查找目标字符串的每一个字符。
19. `if c not in cur.son:`：如果发现当前字符 `c` 不在当前节点的下一级字典中。
20. `return 0`：说明该路径断裂，树中不存在该字符串（甚至连前缀都没有），立即返回状态码 `0`。
21. `cur = cur.son[c]`：如果存在，游标顺着该字符对应的路径下移一个节点。
22. `return 2 if cur.end else 1`：整个字符串成功遍历完毕。利用三元表达式判断：若最后停留的节点的 `end` 标记为真，返回状态码 `2`；若为假，返回状态码 `1`。
23. `def search(self, word: str) -> bool:`：定义精确搜索方法，返回布尔值。
24. `return self.find(word) == 2`：调用内部 `find` 方法，判定其返回值是否严格等于 `2`，以布尔值形式输出。
25. `def startsWith(self, prefix: str) -> bool:`：定义前缀搜索方法，返回布尔值。
26. `return self.find(prefix) != 0`：调用内部 `find` 方法，判定其返回值是否不等于 `0`（即1或2均可），以布尔值形式输出。

-----

### （5）具体数值算例及变量变化表格

假设依次执行以下操作：

1.  `Trie()` (初始化)
2.  `insert("app")`
3.  `search("ap")`
4.  `insert("api")`

下表详细追踪这一系列操作中，树结构与变量的变化。为表达清晰，将节点编号标记为 `Node(根)`, `Node(a)`, `Node(p1)`, `Node(p2)`, `Node(i)`。

| 执行操作 | 循环字符 `c` | 游标 `cur` 起始位置 | 条件判断/动作 | `cur` 结束位置 | 对应执行代码行 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Trie()` | 无 | 无 | 创建根节点 | `Node(根)` | `self.root = Node()` |
| **`insert("app")`**| `'a'` | `Node(根)` | `'a'` 不在 `son` 中，新建 `Node(a)` 并挂载 | `Node(a)` | `if c not in cur.son:`<br>`cur.son[c] = Node()`<br>`cur = cur.son[c]` |
| | `'p'` | `Node(a)` | `'p'` 不在 `son` 中，新建 `Node(p1)` 并挂载 | `Node(p1)` | 同上 |
| | `'p'` | `Node(p1)` | `'p'` 不在 `son` 中，新建 `Node(p2)` 并挂载 | `Node(p2)` | 同上 |
| | 无 | `Node(p2)` | 遍历结束，标记终点 `Node(p2).end = True` | `Node(p2)` | `cur.end = True` |
| **`search("ap")`** | `'a'` | `Node(根)` | `'a'` 存在于 `son` 中，游标下移 | `Node(a)` | `cur = cur.son[c]` (find内) |
| | `'p'` | `Node(a)` | `'p'` 存在于 `son` 中，游标下移 | `Node(p1)` | `cur = cur.son[c]` (find内) |
| | 无 | `Node(p1)` | 遍历结束。检查 `Node(p1).end` 为 `False`，`find` 返回 `1` | 无 | `return 2 if cur.end else 1` |
| | 无 | 无 | `1 == 2` 为假，`search` 最终返回 `False` | 无 | `return self.find(word) == 2` |
| **`insert("api")`**| `'a'` | `Node(根)` | `'a'` **已存在**，无新建动作，直接下移 | `Node(a)` | `cur = cur.son[c]` |
| | `'p'` | `Node(a)` | `'p'` **已存在**，无新建动作，直接下移 | `Node(p1)` | `cur = cur.son[c]` |
| | `'i'` | `Node(p1)` | `'i'` 不在 `son` 中，新建 `Node(i)` 并挂载 | `Node(i)` | `cur.son[c] = Node()`<br>`cur = cur.son[c]` |
| | 无 | `Node(i)` | 遍历结束，标记终点 `Node(i).end = True` | `Node(i)` | `cur.end = True` |

*(注：执行完上述操作后，树分叉了，`Node(p1)` 下面同时挂载了 `Node(p2)` 和 `Node(i)` 两个子节点，且这两个子节点的 `end` 状态均为 `True`。)*
