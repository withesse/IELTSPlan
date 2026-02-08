# 计算机词汇手册 A：基础理论与概念
**收录词汇：500 词 | 主题：CS Fundamentals & Theory**
> 格式说明：每词标注 IPA 音标，例句采用真实计算机场景，附搭配、同/反义词与相关术语。
> 适用于计算机专业学生的英语学习与雅思备考。

---

## 数据结构 (80词)

### 1. algorithm /ˈælɡərɪðəm/
**n.** ① 算法 *Binary search is an efficient algorithm for finding items in sorted arrays.*（二分查找是在有序数组中查找元素的高效算法。）② 计算步骤 *The encryption algorithm converts plaintext into ciphertext.*（加密算法将明文转换为密文。）
▸ 搭配: sorting algorithm / search algorithm / algorithm complexity
▸ 同义: procedure, method, process | 反义: —
▸ 相关术语: time complexity, space complexity, Big O notation

### 2. array /əˈreɪ/
**n.** ① 数组 *A 2D array is essential for storing matrix data in linear algebra computations.*（二维数组对于线性代数计算中的矩阵存储至关重要。）② 阵列 *GPU arrays process thousands of elements in parallel.*（GPU 数组并行处理数千个元素。）
▸ 搭配: dynamic array / multidimensional array / array indexing
▸ 同义: list, vector | 反义: —
▸ 相关术语: index, element, capacity, pointer

### 3. linked list /ˈlɪŋkt lɪst/
**n.** 链表 *A linked list allows O(1) insertion at known positions without reallocating memory.*（链表允许在已知位置进行 O(1) 插入，无需重新分配内存。）*Doubly linked lists enable bidirectional traversal.*（双向链表支持双向遍历。）
▸ 搭配: singly linked list / doubly linked list / circular linked list
▸ 同义: chain | 反义: array
▸ 相关术语: node, pointer, traversal, sentinel

### 4. stack /stæk/
**n.** ① 栈 *The call stack stores function activation records during program execution.*（调用栈在程序执行期间存储函数激活记录。）② 堆积 *Expression evaluation uses the stack-based postfix notation.*（表达式求值使用基于栈的后缀记号法。）
▸ 搭配: call stack / push operation / pop operation
▸ 同义: LIFO (Last In First Out) | 反义: queue
▸ 相关术语: push, pop, peek, overflow, underflow

### 5. queue /kjuː/
**n.** ① 队列 *A priority queue prioritizes elements based on assigned priorities.*（优先级队列根据分配的优先级来优先处理元素。）② 等待线 *Breadth-first search uses a queue to explore graph levels.*（广度优先搜索使用队列来探索图的各个层级。）
▸ 搭配: FIFO queue / circular queue / priority queue
▸ 同义: FIFO (First In First Out) | 反义: stack
▸ 相关术语: enqueue, dequeue, front, rear

### 6. tree /triː/
**n.** ① 树 *A tree structure efficiently organizes hierarchical data.*（树结构有效地组织分层数据。）② 树型结构 *Decision trees are widely used in machine learning classification.*（决策树广泛用于机器学习分类。）
▸ 搭配: binary tree / search tree / spanning tree
▸ 同义: hierarchy | 反义: graph (without constraint)
▸ 相关术语: root, leaf, parent, child, depth, height

### 7. binary tree /ˈbaɪnəri triː/
**n.** 二叉树 *A complete binary tree minimizes height for efficient operations.*（完全二叉树通过最小化高度实现高效操作。）*Every node in a binary tree has at most two children.*（二叉树中的每个节点最多有两个子节点。）
▸ 搭配: complete binary tree / full binary tree / perfect binary tree
▸ 同义: 2-ary tree | 反义: —
▸ 相关术语: left child, right child, inorder traversal, preorder, postorder

### 8. BST /ˌbiː es ˈtiː/ (Binary Search Tree)
**n.** 二叉搜索树 *A BST maintains sorted order enabling efficient search in O(log n) time.*（二叉搜索树维持排序顺序，使搜索时间复杂度为 O(log n)。）*Insertion into a BST preserves the binary search property.*（向 BST 插入元素保持二叉搜索特性。）
▸ 搭配: balanced BST / unbalanced BST / AVL tree
▸ 同义: binary search tree | 反义: —
▸ 相关术语: inorder traversal, rotation, rebalancing

### 9. heap /hiːp/
**n.** ① 堆 *A min-heap maintains the property that parent nodes are smaller than children.*（最小堆维持父节点小于子节点的特性。）② 堆内存 *Heap memory is dynamically allocated at runtime.*（堆内存在运行时动态分配。）
▸ 搭配: min-heap / max-heap / binary heap
▸ 同义: priority queue | 反义: —
▸ 相关术语: heapify, sift up, sift down, bubble up

### 10. hash table /ˈhæʃ ˌteɪbl/
**n.** 哈希表 *A hash table uses collision resolution techniques to handle hash conflicts.*（哈希表使用冲突解决技术处理哈希碰撞。）*Hash tables provide O(1) average-case lookup.*（哈希表提供 O(1) 平均情况的查找。）
▸ 搭配: collision / chaining / open addressing
▸ 同义: dictionary, associative array | 反义: —
▸ 相关术语: hash function, collision resolution, bucket, load factor

### 11. graph /ɡræf/
**n.** ① 图 *A directed graph represents dependencies between tasks.*（有向图表示任务之间的依赖关系。）② 图表 *Graph algorithms solve problems like shortest paths and connectivity.*（图算法解决最短路径和连通性等问题。）
▸ 搭配: directed graph / undirected graph / weighted graph
▸ 同义: network | 反义: tree (tree is special graph)
▸ 相关术语: vertex, edge, adjacency matrix, adjacency list

### 12. set /set/
**n.** ① 集合 *A set data structure stores unique elements without duplicates.*（集合数据结构存储唯一元素，不允许重复。）② 集 *Set operations include union, intersection, and difference.*（集合操作包括并集、交集和差集。）
▸ 搭配: hash set / tree set / sorted set
▸ 同义: collection | 反义: multiset
▸ 相关术语: element, membership, cardinality

### 13. map /mæp/
**n.** ① 映射 *A map structure associates keys with values for fast retrieval.*（映射结构将键与值关联以快速检索。）② 映射表 *HashMap in Java provides constant-time average operations.*（Java 中的 HashMap 提供常数时间平均操作。）
▸ 搭配: hash map / tree map / sorted map
▸ 同义: dictionary, associative array | 反义: —
▸ 相关术语: key, value, entry, key-value pair

### 14. trie /ˈtraɪ/
**n.** 字典树 *A trie efficiently stores strings enabling fast prefix-based searches.*（字典树有效地存储字符串，实现快速前缀搜索。）*Tries are commonly used in autocomplete and spell-check systems.*（字典树常用于自动完成和拼写检查系统。）
▸ 搭配: prefix tree / radix tree / compressed trie
▸ 同义: prefix tree | 反义: —
▸ 相关术语: node, branch, leaf, traversal

### 15. priority queue /praɪˈɒrəti kjuː/
**n.** 优先级队列 *A priority queue dequeues elements based on priority rather than insertion order.*（优先级队列根据优先级而不是插入顺序来出队元素。）*Dijkstra's algorithm uses a priority queue for efficiency.*（迪克斯特拉算法使用优先级队列以提高效率。）
▸ 搭配: min priority queue / max priority queue / binary heap
▸ 同义: priority heap | 反义: FIFO queue
▸ 相关术语: heap, priority, comparator

### 16. deque /ˈdek/
**n.** 双端队列 *A deque allows efficient insertion and deletion at both ends.*（双端队列允许在两端高效插入和删除。）*Sliding window algorithms often use deques for optimization.*（滑动窗口算法通常使用双端队列优化。）
▸ 搭配: double-ended queue / circular deque | 反义: —
▸ 同义: double-ended queue | 反义: —
▸ 相关术语: push front, push back, pop front, pop back

### 17. node /noʊd/
**n.** ① 节点 *Each node in a tree contains data and pointers to child nodes.*（树中的每个节点包含数据和指向子节点的指针。）② 计算节点 *The computing cluster consists of multiple nodes.*（计算集群由多个节点组成。）
▸ 搭配: leaf node / internal node / root node
▸ 同义: vertex, point | 反义: —
▸ 相关术语: edge, pointer, parent, child

### 18. edge /edʒ/
**n.** ① 边 *An edge connects two vertices in a graph.*（边在图中连接两个顶点。）② 边界 *The edge weight represents the distance between nodes.*（边权重表示节点之间的距离。）
▸ 搭配: weighted edge / directed edge / undirected edge
▸ 同义: arc, link | 反义: —
▸ 相关术语: vertex, graph, adjacency, weight

### 19. vertex /ˈvɜːrteks/
**n.** ① 顶点 *A vertex is the basic unit in graph theory.*（顶点是图论中的基本单位。）② 顶点 *Graph coloring assigns colors to vertices ensuring adjacent vertices differ.*（图着色为顶点分配颜色，确保相邻顶点不同。）
▸ 搭配: source vertex / destination vertex / degree of vertex
▸ 同义: node, point | 反义: —
▸ 相关术语: edge, graph, degree, adjacency

### 20. root /ruːt/
**n.** ① 根 *The root is the top node of a tree hierarchy.*（根是树层次结构的顶部节点。）② 根节点 *All paths in a tree originate from the root.*（树中的所有路径都源自根节点。）
▸ 搭配: root node / tree root / system root
▸ 同义: origin | 反义: leaf
▸ 相关术语: child, parent, leaf, subtree

### 21. leaf /liːf/
**n.** ① 叶 *A leaf node has no children in a tree structure.*（树结构中的叶节点没有子节点。）② 叶节点 *Binary search trees use leaf nodes to terminate searches.*（二叉搜索树使用叶节点来终止搜索。）
▸ 搭配: leaf node / terminal node | 反义: —
▸ 同义: terminal node | 反义: root
▸ 相关术语: node, parent, depth, height

### 22. parent /ˈpeərənt/
**n.** ① 父节点 *In a tree, each non-root node has exactly one parent.*（在树中，每个非根节点恰好有一个父节点。）② 上级 *The parent process creates child processes in Unix systems.*（父进程在 Unix 系统中创建子进程。）
▸ 搭配: parent node / parent process | 反义: —
▸ 同义: ancestor | 反义: child
▸ 相关术语: child, sibling, ancestor, descendant

### 23. child /tʃaɪld/
**n.** ① 子节点 *Each node can have zero or more child nodes.*（每个节点可以有零个或多个子节点。）② 子进程 *Child processes inherit file descriptors from their parent.*（子进程从父进程继承文件描述符。）
▸ 搭配: child node / child process | 反义: —
▸ 同义: descendant | 反义: parent
▸ 相关术语: parent, sibling, leaf, depth

### 24. sibling /ˈsɪblɪŋ/
**n.** 兄弟节点 *Sibling nodes share the same parent in a tree.*（兄弟节点在树中共享同一父节点。）*Sibling pointers enable efficient traversal between adjacent nodes.*（兄弟指针使相邻节点之间的遍历更高效。）
▸ 搭配: sibling node | 反义: —
▸ 同义: adjacent node | 反义: —
▸ 相关术语: parent, child, ancestor, descendant

### 25. depth /depθ/
**n.** ① 深度 *The depth of a node is the number of edges from root to that node.*（节点的深度是从根到该节点的边数。）② 深 *Tree balancing algorithms maintain logarithmic depth.*（树平衡算法维持对数深度。）
▸ 搭配: node depth / tree depth / maximum depth
▸ 同义: level | 反义: height
▸ 相关术语: height, subtree, level, distance

### 26. height /haɪt/
**n.** ① 高 *A tree's height determines the maximum depth of any leaf.*（树的高度决定了任何叶的最大深度。）② 高度 *Balanced trees maintain logarithmic height for efficiency.*（平衡树维持对数高度以提高效率。）
▸ 搭配: tree height / height balance | 反义: —
▸ 同义: level | 反义: depth
▸ 相关术语: depth, balanced, subtree, level

### 27. traversal /trəˈvɜːrsl/
**n.** ① 遍历 *Inorder traversal of a BST produces sorted output.*（二叉搜索树的中序遍历产生排序输出。）② 遍历方式 *Tree traversal algorithms include DFS and BFS.*（树遍历算法包括深度优先搜索和广度优先搜索。）
▸ 搭配: depth-first traversal / breadth-first traversal / inorder traversal
▸ 同义: visit, search | 反义: —
▸ 相关术语: DFS, BFS, inorder, preorder, postorder

### 28. DFS /ˌdiː ef ˈes/ (Depth-First Search)
**n.** 深度优先搜索 *DFS uses a stack to explore the deepest nodes first.*（DFS 使用栈首先探索最深的节点。）*DFS is useful for detecting cycles in directed graphs.*（DFS 对于检测有向图中的循环很有用。）
▸ 搭配: iterative DFS / recursive DFS | 反义: —
▸ 同义: depth-first search | 反义: BFS
▸ 相关术语: stack, recursion, backtracking, cycle detection

### 29. BFS /ˌbiː ef ˈes/ (Breadth-First Search)
**n.** 广度优先搜索 *BFS explores all neighbors before moving to deeper levels.*（BFS 在移动到更深层级前探索所有邻居。）*BFS finds shortest paths in unweighted graphs.*（BFS 在无权图中找到最短路径。）
▸ 搭配: iterative BFS / queue-based BFS | 反义: —
▸ 同义: breadth-first search | 反义: DFS
▸ 相关术语: queue, level-order, shortest path, cycle detection

### 30. adjacency /əˈdʒeɪsənsi/
**n.** ① 邻接 *Adjacency lists represent graphs compactly.*（邻接表紧凑地表示图。）② 相邻 *Adjacency relationships determine whether nodes are neighbors.*（邻接关系决定节点是否为邻居。）
▸ 搭配: adjacency list / adjacency matrix | 反义: —
▸ 同义: neighborhood | 反义: —
▸ 相关术语: neighbor, adjacent, graph representation

### 31. matrix /ˈmeɪtrɪks/
**n.** ① 矩阵 *An adjacency matrix represents graph connections as a 2D array.*（邻接矩阵将图的连接表示为二维数组。）② 矩阵 *Linear transformations are represented using matrices.*（线性变换使用矩阵表示。）
▸ 搭配: adjacency matrix / transformation matrix / identity matrix
▸ 同义: array, table | 反义: —
▸ 相关术语: vector, linear algebra, eigenvalue, determinant

### 32. pointer /ˈpɔɪntər/
**n.** ① 指针 *A pointer stores the memory address of another variable.*（指针存储另一个变量的内存地址。）② 指示器 *Linked list nodes use pointers to reference next nodes.*（链表节点使用指针引用下一个节点。）
▸ 搭配: null pointer / void pointer / function pointer
▸ 同义: reference, address | 反义: —
▸ 相关术语: dereference, memory address, reference semantics

### 33. reference /ˈrefərəns/
**n.** ① 引用 *References provide a safer alternative to pointers in modern languages.*（引用在现代语言中提供比指针更安全的替代方案。）② 参考 *Object references in Java point to heap memory.*（Java 中的对象引用指向堆内存。）
▸ 搭配: object reference / memory reference / strong reference
▸ 同义: pointer, alias | 反义: value
▸ 相关术语: pointer, dereference, garbage collection, weak reference

### 34. index /ˈɪndeks/
**n.** ① 索引 *Array indexing in most languages begins at zero.*（大多数语言中的数组索引从零开始。）② 索引 *Database indexes accelerate query performance.*（数据库索引加速查询性能。）
▸ 搭配: array index / database index / B-tree index
▸ 同义: subscript, key | 反义: —
▸ 相关术语: offset, address, lookup, retrieval

### 35. element /ˈelɪmənt/
**n.** ① 元素 *Each element in an array occupies a fixed amount of memory.*（数组中的每个元素占据固定的内存量。）② 成分 *Set elements must be unique and hashable.*（集合元素必须是唯一且可哈希的。）
▸ 搭配: array element / list element | 反义: —
▸ 同义: item, member | 反义: —
▸ 相关术语: index, value, container, collection

### 36. capacity /kəˈpæsəti/
**n.** ① 容量 *Dynamic arrays increase capacity when they reach their limit.*（动态数组在达到限制时增加容量。）② 能力 *Memory capacity determines maximum data structure size.*（内存容量决定最大数据结构大小。）
▸ 搭配: initial capacity / maximum capacity / buffer capacity
▸ 同义: size limit, maximum size | 反义: —
▸ 相关术语: resize, allocation, memory, overflow

### 37. overflow /ˈoʊvərfloʊ/
**n.** ① 溢出 *Stack overflow occurs when the stack exceeds capacity.*（栈溢出发生在栈超过容量时。）② 溢出 *Integer overflow wraps around to negative values.*（整数溢出环绕为负值。）
▸ 搭配: stack overflow / integer overflow / buffer overflow
▸ 同义: excess | 反义: underflow
▸ 相关术语: underflow, capacity, error, exception

### 38. underflow /ˈʌndərfloʊ/
**n.** 下溢 *Queue underflow occurs when dequeuing from an empty queue.*（从空队列出队时发生队列下溢。）*Floating-point underflow causes very small numbers to become zero.*（浮点下溢导致极小数字变为零。）
▸ 搭配: stack underflow / queue underflow | 反义: —
▸ 同义: insufficient data | 反义: overflow
▸ 相关术语: overflow, error, exception, empty

### 39. collision /kəˈlɪʒən/
**n.** ① 碰撞 *Hash collisions occur when different keys hash to the same value.*（不同键哈希到同一值时发生哈希碰撞。）② 冲突 *Collision resolution strategies include chaining and open addressing.*（冲突解决策略包括链接和开放寻址。）
▸ 搭配: hash collision / collision resolution / collision chain
▸ 同义: conflict | 反义: —
▸ 相关术语: hash function, chaining, open addressing, load factor

### 40. bucket /ˈbʌkɪt/
**n.** ① 桶 *Hash tables use buckets to store colliding elements.*（哈希表使用桶来存储碰撞的元素。）② 桶 *Each bucket can hold multiple key-value pairs.*（每个桶可以容纳多个键值对。）
▸ 搭配: hash bucket / bucket size / bucket array
▸ 同义: slot, container | 反义: —
▸ 相关术语: hash table, collision, chain, load factor

### 41. slot /slɒt/
**n.** ① 槽 *Each slot in an array can store one element.*（数组中的每个槽可以存储一个元素。）② 位置 *Hash table slots may remain empty or contain multiple entries.*（哈希表槽位可能保持空或包含多个条目。）
▸ 搭配: array slot / free slot / occupied slot
▸ 同义: position, cell, bucket | 反义: —
▸ 相关术语: index, bucket, allocation, memory

### 42. resize /ˌriːˈsaɪz/
**n.** 调整大小 *Dynamic arrays resize automatically when capacity is exceeded.*（动态数组在超过容量时自动调整大小。）*Resizing a hash table rehashes all existing elements.*（调整哈希表大小会重新哈希所有现有元素。）
▸ 搭配: automatic resize / manual resize | 反义: —
▸ 同义: reallocation, expansion | 反义: —
▸ 相关术语: capacity, allocation, growth factor, amortized

### 43. circular /ˈsɜːrkjələr/
**adj.** 循环的 *Circular queues efficiently use memory by wrapping around.*（循环队列通过环绕来高效使用内存。）*Circular linked lists eliminate the null pointer at the end.*（循环链表消除了末尾的空指针。）
▸ 搭配: circular queue / circular buffer / circular array
▸ 同义: cyclic | 反义: linear
▸ 相关术语: queue, linked list, wrap-around, modulo

### 44. doubly /ˈdʌbli/
**adv.** 双重地 *Doubly linked lists use two pointers for forward and backward traversal.*（双向链表使用两个指针进行前向和后向遍历。）*Doubly connected edge lists represent planar graphs.*（双连通边列表表示平面图。）
▸ 搭配: doubly linked list / doubly connected | 反义: —
▸ 同义: two-way | 反义: singly
▸ 相关术语: bidirectional, pointer, linked list, traversal

### 45. singly /ˈsɪŋɡli/
**adv.** 单一地 *Singly linked lists use one pointer to the next node.*（单链表使用一个指针指向下一个节点。）*Singly connected components form weakly connected graphs.*（单连通分量形成弱连通图。）
▸ 搭配: singly linked list | 反义: —
▸ 同义: one-way | 反义: doubly
▸ 相关术语: pointer, next, linked list, traversal

### 46. sentinel /ˈsentɪnl/
**n.** ① 哨兵 *Sentinel nodes mark list boundaries eliminating null checks.*（哨兵节点标记列表边界，消除空检查。）② 哨兵值 *Sentinel values simplify sorting algorithm logic.*（哨兵值简化排序算法逻辑。）
▸ 搭配: sentinel node / sentinel value | 反义: —
▸ 同义: guard, boundary marker | 反义: —
▸ 相关术语: dummy node, boundary, list termination

### 47. dummy /ˈdʌmi/
**adj.** 虚拟的 *Dummy nodes simplify edge cases in linked list operations.*（虚拟节点简化了链表操作中的边界情况。）*Dummy code may be used for testing purposes.*（虚拟代码可能用于测试目的。）
▸ 搭配: dummy node / dummy variable | 反义: —
▸ 同义: placeholder, artificial | 反义: real
▸ 相关术语: sentinel, placeholder, test node

### 48. iterator /ˈɪtəreɪtər/
**n.** 迭代器 *An iterator provides a standard way to traverse collection elements.*（迭代器提供遍历集合元素的标准方式。）*Forward iterators enable single-pass sequential access.*（前向迭代器支持单遍顺序访问。）
▸ 搭配: random access iterator / bidirectional iterator / forward iterator
▸ 同义: traverser | 反义: —
▸ 相关术语: iteration, traversal, pointer, interface

### 49. enqueue /ɪnˈkjuː/
**v.** 入队 *Enqueue operations add elements to the queue rear.*（入队操作在队列后端添加元素。）*Queue enqueuing maintains FIFO ordering.*（队列入队维持先进先出顺序。）
▸ 搭配: dequeue | 反义: —
▸ 同义: insert, add | 反义: dequeue
▸ 相关术语: queue, dequeue, FIFO, rear

### 50. dequeue /ˌdiːˈkjuː/
**v.** 出队 *Dequeue operations remove and return the front element.*（出队操作删除并返回前端元素。）*Cannot dequeue from an empty queue without error handling.*（不能在没有错误处理的情况下从空队列出队。）
▸ 搭配: enqueue | 反义: —
▸ 同义: remove, extract | 反义: enqueue
▸ 相关术语: queue, enqueue, FIFO, front

### 51. push /pʊʃ/
**v.** ① 入栈 *Push operations add elements to the stack top.*（入栈操作在栈顶添加元素。）② 推动 *Call stack pushes activation records during function calls.*（调用栈在函数调用期间推入激活记录。）
▸ 搭配: push operation / call stack push | 反义: —
▸ 同义: insert, add | 反义: pop
▸ 相关术语: stack, pop, LIFO, top

### 52. pop /pɒp/
**v.** ① 出栈 *Pop operations remove and return the top element.*（出栈操作删除并返回顶部元素。）② 弹出 *The stack pops data during function returns.*（栈在函数返回期间弹出数据。）
▸ 搭配: pop operation | 反义: —
▸ 同义: remove, extract | 反义: push
▸ 相关术语: stack, push, LIFO, top

### 53. peek /piːk/
**v.** 查看 *Peek operations return top element without removing it.*（查看操作返回顶部元素但不删除它。）*Queue peek shows the front element without dequeuing.*（队列查看显示前端元素但不出队。）
▸ 搭配: peek operation | 反义: —
▸ 同义: look, view | 反义: —
▸ 相关术语: pop, top, front, view

### 54. insert /ɪnˈsɜːrt/
**v.** 插入 *Insert operations add elements at specified positions.*（插入操作在指定位置添加元素。）*BST insertion maintains binary search property.*（BST 插入维持二叉搜索特性。）
▸ 搭配: insertion operation / insert sorted | 反义: —
▸ 同义: add, place | 反义: delete
▸ 相关术语: delete, search, update, insertion position

### 55. delete /dɪˈliːt/
**v.** ① 删除 *Delete operations remove elements from data structures.*（删除操作从数据结构中移除元素。）② 清除 *BST deletion requires handling three cases: no children, one child, two children.*（BST 删除需要处理三种情况：无子节点、一个子节点、两个子节点。）
▸ 搭配: deletion operation | 反义: —
▸ 同义: remove, erase | 反义: insert
▸ 相关术语: insert, search, remove, update

### 56. search /sɜːrtʃ/
**v.** ① 搜索 *Linear search examines every element sequentially.*（线性搜索按顺序检查每个元素。）② 查找 *Binary search requires sorted data for O(log n) performance.*（二分查找需要排序数据以达到 O(log n) 性能。）
▸ 搭配: linear search / binary search / search operation
▸ 同义: find, look up | 反义: —
▸ 相关术语: lookup, find, binary search, linear search

### 57. sort /sɔːrt/
**v.** ① 排序 *Quick sort uses divide-and-conquer achieving average O(n log n).*（快速排序使用分而治之实现平均 O(n log n)。）② 分类 *Sorting algorithms arrange elements in ascending or descending order.*（排序算法按升序或降序排列元素。）
▸ 搭配: sorting algorithm / quick sort / merge sort
▸ 同义: arrange, order | 反义: shuffle
▸ 相关术语: comparison, exchange, sorting algorithm, complexity

### 58. merge /mɜːrdʒ/
**v.** ① 合并 *Merge sort combines sorted subarrays to produce final result.*（归并排序合并已排序的子数组以产生最终结果。）② 融合 *Merging trees preserves BST properties.*（合并树保持 BST 特性。）
▸ 搭配: merge sort / merge operation / merge tree
▸ 同义: combine, unite | 反义: split
▸ 相关术语: sort, split, combine, merge operation

### 59. split /splɪt/
**v.** ① 分割 *Quicksort splits arrays into partitions around a pivot.*（快速排序围绕一个枢纽分割数组。）② 分裂 *Splitting nodes in B-trees maintains balance.*（分裂 B 树中的节点以维持平衡。）
▸ 搭配: split operation / split array | 反义: —
▸ 同义: divide, partition | 反义: merge
▸ 相关术语: partition, divide, merge, balanced tree

### 60. balance /ˈbæləns/
**v.** 平衡 *AVL trees self-balance through rotations.*（AVL 树通过旋转自动平衡。）*Balanced trees maintain logarithmic height.*（平衡树维持对数高度。）
▸ 搭配: rebalance / balance tree | 反义: —
▸ 同义: equilibrate | 反义: imbalance
▸ 相关术语: rotation, AVL, red-black tree, height

### 61. rotate /roʊˈteɪt/
**v.** 旋转 *Left rotation adjusts tree structure for balancing.*（左旋转调整树结构以进行平衡。）*Right rotation corrects right-heavy imbalance.*（右旋转纠正右重不平衡。）
▸ 搭配: left rotation / right rotation | 反义: —
▸ 同义: turn, pivot | 反义: —
▸ 相关术语: rebalance, AVL, left child, right child

### 62. splay /spleɪ/
**v.** 伸展 *Splay operations move accessed nodes to tree root.*（伸展操作将访问的节点移动到树根。）*Splay trees optimize for frequently accessed elements.*（伸展树为经常访问的元素优化。）
▸ 搭配: splay operation | 反义: —
▸ 同义: spread | 反义: —
▸ 相关术语: splay tree, amortized, access

### 63. AVL /ˌeɪ viː ˈel/
**n.** AVL 树 *AVL trees maintain height-balanced property with rotation.*（AVL 树通过旋转维持高度平衡特性。）*Every AVL tree operation preserves balance factor.*（每个 AVL 树操作保持平衡因子。）
▸ 搭配: AVL tree / AVL rotation | 反义: —
▸ 同义: height-balanced tree | 反义: unbalanced tree
▸ 相关术语: balanced tree, rotation, height, balance factor

### 64. red-black /ˌred ˈblæk/
**adj.** 红黑的 *Red-black trees use color properties for balancing.*（红黑树使用颜色特性进行平衡。）*Red-black tree insertion and deletion maintain color properties.*（红黑树插入和删除维持颜色特性。）
▸ 搭配: red-black tree / red-black balancing | 反义: —
▸ 同义: balanced tree variant | 反义: unbalanced
▸ 相关术语: balanced tree, color property, rotation, insertion

### 65. B-tree /ˌbiː ˈtriː/
**n.** B 树 *B-trees minimize disk accesses in database systems.*（B 树最小化数据库系统中的磁盘访问。）*B-tree nodes can have multiple keys and children.*（B 树节点可以有多个键和子节点。）
▸ 搭配: B-tree node / B-tree insertion | 反义: —
▸ 同义: balanced multiway tree | 反义: binary tree
▸ 相关术语: balanced tree, database, key, child

### 66. segment tree /ˈseɡmənt triː/
**n.** 线段树 *Segment trees enable efficient range queries on arrays.*（线段树支持对数组的高效范围查询。）*Segment tree construction takes O(n) time.*（线段树构造耗时 O(n)。）
▸ 搭配: segment tree query / segment tree update | 反义: —
▸ 同义: interval tree | 反义: —
▸ 相关术语: range query, interval, update, recursive

### 67. Fenwick tree /ˈfenɪk ˈtriː/
**n.** 芬威克树 *Fenwick trees provide efficient prefix sum queries.*（芬威克树提供高效的前缀和查询。）*Fenwick tree updates occur in O(log n) time.*（芬威克树更新在 O(log n) 时间内发生。）
▸ 搭配: Fenwick tree query / Fenwick tree update | 反义: —
▸ 同义: binary indexed tree | 反义: —
▸ 相关术语: prefix sum, binary indexed, range query, update

### 68. suffix array /ˈsʌfɪks əˈreɪ/
**n.** 后缀数组 *Suffix arrays enable efficient string pattern matching.*（后缀数组支持高效的字符串模式匹配。）*Suffix array construction uses suffix doubling.*（后缀数组构造使用后缀加倍。）
▸ 搭配: suffix array query / suffix array construction | 反义: —
▸ 同义: suffix sort | 反义: prefix
▸ 相关术语: suffix, string matching, sorting

### 69. bloom filter /ˈbluːm ˌfɪltər/
**n.** 布隆过滤器 *Bloom filters probabilistically test set membership.*（布隆过滤器概率性地测试集合成员资格。）*Bloom filters guarantee no false negatives.*（布隆过滤器保证没有假阴性。）
▸ 搭配: bloom filter query / bloom filter insertion | 反义: —
▸ 同义: probabilistic set | 反义: exact set
▸ 相关术语: hash function, probability, false positive

---

## 算法 (80词)

### 70. complexity /kəmˈpleksəti/
**n.** ① 复杂度 *Time complexity describes algorithm runtime growth with input size.*（时间复杂度描述算法运行时随输入大小的增长。）② 复杂性 *Space complexity measures memory usage as function of input.*（空间复杂度测量内存使用作为输入的函数。）
▸ 搭配: time complexity / space complexity / algorithm complexity
▸ 同义: intricacy | 反义: simplicity
▸ 相关术语: Big O, Big Theta, Big Omega, asymptotic

### 71. Big O /ˌbɪɡ ˈoʊ/
**n.** 大 O 记号 *Big O notation expresses upper bound on algorithm complexity.*（大 O 记号表示算法复杂度的上界。）*O(n²) indicates quadratic time complexity.*（O(n²) 表示二次时间复杂度。）
▸ 搭配: Big O bound / Big O analysis | 反义: —
▸ 同义: asymptotic upper bound | 反义: Big Omega
▸ 相关术语: Big Theta, Big Omega, asymptotic, upper bound

### 72. recursion /rɪˈkɜːrʒən/
**n.** ① 递归 *Recursion divides problems into smaller identical subproblems.*（递归将问题分解为较小的相同子问题。）② 递推 *Tail recursion can be optimized to iteration by compilers.*（尾递归可以被编译器优化为迭代。）
▸ 搭配: recursive call / recursive algorithm | 反义: —
▸ 同义: recurrence | 反义: iteration
▸ 相关术语: base case, recursive case, call stack, tail recursion

### 73. iteration /ˌɪtəˈreɪʃən/
**n.** ① 迭代 *Iteration uses loops to repeat operations.*（迭代使用循环重复操作。）② 迭代 *Each iteration processes one element of a collection.*（每个迭代处理集合的一个元素。）
▸ 搭配: iteration count / iterative approach | 反义: —
▸ 同义: repetition, loop | 反义: recursion
▸ 相关术语: loop, recursion, iterator, algorithm

### 74. divide and conquer /dɪˈvaɪd ənd ˈkɑːŋkər/
**n.** 分而治之 *Divide and conquer breaks problems into independent subproblems.*（分而治之将问题分解为独立的子问题。）*Merge sort exemplifies divide and conquer approach.*（归并排序是分而治之方法的典范。）
▸ 搭配: divide and conquer strategy | 反义: —
▸ 同义: decomposition | 反义: brute force
▸ 相关术语: merge sort, quick sort, recurrence, binary search

### 75. dynamic programming /daɪˈnæmɪk ˈproʊɡræmɪŋ/
**n.** 动态规划 *Dynamic programming solves overlapping subproblems efficiently.*（动态规划高效地解决重叠的子问题。）*DP uses memoization to avoid recomputation.*（DP 使用记忆化来避免重新计算。）
▸ 搭配: DP algorithm / DP solution | 反义: —
▸ 同义: bottom-up programming | 反义: greedy
▸ 相关术语: memoization, overlapping subproblems, optimal substructure

### 76. greedy /ˈɡriːdi/
**adj.** 贪心的 *Greedy algorithms make locally optimal choices at each step.*（贪心算法在每一步进行局部最优选择。）*Huffman coding uses greedy approach for optimal compression.*（霍夫曼编码使用贪心方法进行最优压缩。）
▸ 搭配: greedy algorithm / greedy choice | 反义: —
▸ 同义: local optimization | 反义: global optimization
▸ 相关术语: optimal, choice, exchange argument, matroid

### 77. backtracking /ˈbæk ˌtrækɪŋ/
**n.** 回溯 *Backtracking explores all possible solutions recursively.*（回溯递归地探索所有可能的解。）*N-Queens problem uses backtracking to place queens safely.*（N皇后问题使用回溯安全地放置皇后。）
▸ 搭配: backtracking algorithm / backtracking search | 反义: —
▸ 同义: systematic search, exhaustive search | 反义: pruning
▸ 相关术语: recursion, pruning, constraint satisfaction

### 78. brute force /ˌbruːt ˈfɔːrs/
**n.** 蛮力 *Brute force checks all possibilities exhaustively.*（蛮力穷尽地检查所有可能性。）*Brute force has high time complexity.*（蛮力有很高的时间复杂度。）
▸ 搭配: brute force search / brute force attack | 反义: —
▸ 同义: exhaustive search | 反义: optimization
▸ 相关术语: search, complexity, exponential, optimization

### 79. heuristic /hjuːˈrɪstɪk/
**n.** ① 启发式 *Heuristic algorithms find approximate solutions quickly.*（启发式算法快速找到近似解。）② 启发 *A* search uses heuristics to guide graph traversal.*（A* 搜索使用启发式来指导图遍历。）
▸ 搭配: heuristic function / heuristic search | 反义: —
▸ 同义: approximation | 反义: exact algorithm
▸ 相关术语: A* search, approximation, greedy, optimization

### 80. optimization /ˌɑːptɪməˈzeɪʃən/
**n.** ① 优化 *Algorithm optimization reduces time and space complexity.*（算法优化减少时间和空间复杂度。）② 最优化 *Optimization problems seek best solution among feasible ones.*（优化问题在可行解中寻求最佳解。）
▸ 搭配: algorithm optimization / optimization problem | 反义: —
▸ 同义: improvement | 反义: degradation
▸ 相关术语: complexity, efficiency, approximation, heuristic

### 81. sorting /ˈsɔːrtɪŋ/
**n.** ① 排序 *Sorting algorithms arrange elements in specified order.*（排序算法按指定顺序排列元素。）② 分类 *Comparison-based sorting requires Ω(n log n) lower bound.*（基于比较的排序需要 Ω(n log n) 下界。）
▸ 搭配: sorting algorithm / external sorting | 反义: —
▸ 同义: arrangement | 反义: shuffling
▸ 相关术语: comparison, exchange, stability, in-place

### 82. bubble /ˈbʌbl/
**adj.** 冒泡的 *Bubble sort repeatedly swaps adjacent elements.*（冒泡排序反复交换相邻元素。）*Bubble sort is simple but inefficient with O(n²) complexity.*（冒泡排序简单但效率低，复杂度为 O(n²)。）
▸ 搭配: bubble sort | 反义: —
▸ 同义: exchange sort | 反义: efficient sort
▸ 相关术语: sort, swap, exchange, comparison

### 83. selection /səˈlekʃən/
**n.** ① 选择 *Selection sort finds minimum element repeatedly.*（选择排序反复找到最小元素。）② 选出 *Linear selection finds kth smallest element in O(n).*（线性选择在 O(n) 中找到第 k 个最小元素。）
▸ 搭配: selection sort / selection algorithm | 反义: —
▸ 同义: choice | 反义: —
▸ 相关术语: quickselect, median, kth smallest

### 84. insertion /ɪnˈsɜːrʃən/
**n.** ① 插入 *Insertion sort builds sorted array incrementally.*（插入排序增量地构建排序数组。）② 插入 *Insertion sort performs well on nearly sorted data.*（插入排序在基本排序的数据上表现良好。）
▸ 搭配: insertion sort / insertion operation | 反义: —
▸ 同义: placement | 反义: deletion
▸ 相关术语: sort, swap, stable sort, incremental

### 85. merge /mɜːrdʒ/
**v.** 合并 *Merge sort divides array then merges sorted halves.*（归并排序分割数组然后合并排序的两半。）*Merge sort guarantees O(n log n) worst-case performance.*（归并排序保证 O(n log n) 最坏情况性能。）
▸ 搭配: merge sort / merge operation | 反义: —
▸ 同义: combine | 反义: split
▸ 相关术语: sort, divide, conquer, complexity

### 86. quick /kwɪk/
**adj.** 快速的 *Quick sort uses pivoting for in-place sorting.*（快速排序使用枢纽进行原地排序。）*Quick sort achieves O(n log n) average case.*（快速排序达到 O(n log n) 平均情况。）
▸ 搭配: quick sort / quicksort | 反义: —
▸ 同义: rapid | 反义: slow
▸ 相关术语: sort, pivot, partition, divide and conquer

### 87. heap /hiːp/
**n.** 堆 *Heap sort uses heap data structure for sorting.*（堆排序使用堆数据结构进行排序。）*Heap sort maintains O(n log n) guarantee.*（堆排序维持 O(n log n) 保证。）
▸ 搭配: heap sort / heapify | 反义: —
▸ 同义: priority queue | 反义: —
▸ 相关术语: binary heap, heapify, in-place, worst-case

### 88. radix /ˈreɪdɪks/
**n.** 基数 *Radix sort distributes elements by digit positions.*（基数排序按数字位置分配元素。）*Radix sort achieves O(n) linear time complexity.*（基数排序达到 O(n) 线性时间复杂度。）
▸ 搭配: radix sort / base | 反义: —
▸ 同义: base | 反义: —
▸ 相关术语: digit, distribution sort, counting sort, bucket sort

### 89. counting /ˈkaʊntɪŋ/
**n.** ① 计数 *Counting sort counts occurrences of each value.*（计数排序计数每个值的出现次数。）② 计算 *Counting sort works efficiently for limited range values.*（计数排序对有限范围值的工作有效。）
▸ 搭配: counting sort / frequency count | 反义: —
▸ 同义: enumeration | 反义: —
▸ 相关术语: sort, frequency, distribution, bucket sort

### 90. linear /ˈlɪniər/
**adj.** ① 线性 *Linear search examines elements sequentially.*（线性搜索按顺序检查元素。）② 一次的 *Linear time complexity O(n) scales with input size.*（线性时间复杂度 O(n) 随输入大小扩展。）
▸ 搭配: linear search / linear time | 反义: —
▸ 同义: sequential | 反义: nonlinear
▸ 相关术语: sequential, search, time complexity

### 91. binary /ˈbaɪnəri/
**adj.** ① 二进制 *Binary search divides range in half repeatedly.*（二分查找反复将范围分成两半。）② 二元的 *Binary representation uses two digits 0 and 1.*（二进制表示使用两个数字 0 和 1。）
▸ 搭配: binary search / binary tree | 反义: —
▸ 同义: two-part | 反义: unary
▸ 相关术语: search, divide, logarithmic, sorted array

### 92. interpolation /ˌɪntərpəˈleɪʃən/
**n.** 插值 *Interpolation search estimates position based on key values.*（插值搜索基于键值估计位置。）*Interpolation search performs well with uniformly distributed data.*（插值搜索在均匀分布的数据上表现良好。）
▸ 搭配: interpolation search | 反义: —
▸ 同义: estimation | 反义: exact search
▸ 相关术语: search, uniform distribution, binary search

### 93. Dijkstra /ˈdaɪkstrə/
**n.** 迪克斯特拉 *Dijkstra's algorithm finds shortest paths in weighted graphs.*（迪克斯特拉算法在加权图中找到最短路径。）*Dijkstra's algorithm requires non-negative weights.*（迪克斯特拉算法需要非负权重。）
▸ 搭配: Dijkstra algorithm | 反义: —
▸ 同义: shortest path | 反义: longest path
▸ 相关术语: shortest path, graph, priority queue, greedy

### 94. Kruskal /ˈkruːskəl/
**n.** 克鲁斯卡尔 *Kruskal's algorithm finds minimum spanning trees using edges.*（克鲁斯卡尔算法使用边查找最小生成树。）*Kruskal sorts edges by weight and applies union-find.*（克鲁斯卡尔按权重排序边并应用并查集。）
▸ 搭配: Kruskal algorithm | 反义: —
▸ 同义: MST algorithm | 反义: —
▸ 相关术语: minimum spanning tree, edge, union-find, graph

### 95. Prim /prɪm/
**n.** 普里姆 *Prim's algorithm grows minimum spanning tree from starting vertex.*（普里姆算法从起始顶点增长最小生成树。）*Prim uses priority queues for efficiency.*（普里姆使用优先级队列提高效率。）
▸ 搭配: Prim algorithm | 反义: —
▸ 同义: MST algorithm | 反义: —
▸ 相关术语: minimum spanning tree, vertex, priority queue

### 96. topological /ˌtɑːpəˈlɑːdʒɪkəl/
**adj.** 拓扑的 *Topological sort orders vertices respecting edge directions.*（拓扑排序按边方向排序顶点。）*Topological sorting works only on directed acyclic graphs.*（拓扑排序仅适用于有向无环图。）
▸ 搭配: topological sort / topological order | 反义: —
▸ 同义: ordering | 反义: —
▸ 相关术语: DAG, vertex, edge, directed graph

### 97. Floyd-Warshall /ˌfloɪd ˈwɔːrʃɔːl/
**n.** 弗洛伊德-沃肖尔 *Floyd-Warshall computes all pairs shortest paths.*（弗洛伊德-沃肖尔计算所有对的最短路径。）*Floyd-Warshall has O(n³) time complexity.*（弗洛伊德-沃肖尔的时间复杂度为 O(n³)。）
▸ 搭配: Floyd-Warshall algorithm | 反义: —
▸ 同义: all-pairs shortest paths | 反义: single-source
▸ 相关术语: shortest path, dynamic programming, graph

### 98. KMP /ˌkeɪ em ˈpiː/ (Knuth-Morris-Pratt)
**n.** KMP 算法 *KMP finds pattern occurrences without backtracking.*（KMP 找到模式出现而不回溯。）*KMP uses failure function to skip redundant comparisons.*（KMP 使用失败函数跳过冗余比较。）
▸ 搭配: KMP algorithm | 反义: —
▸ 同义: string matching | 反义: —
▸ 相关术语: pattern matching, failure function, automaton

### 99. Rabin-Karp /ˈræbɪn ˈkɑːrp/
**n.** 拉宾-卡普 *Rabin-Karp uses rolling hash for pattern matching.*（拉宾-卡普使用滚动哈希进行模式匹配。）*Rabin-Karp handles multiple patterns efficiently.*（拉宾-卡普有效地处理多个模式。）
▸ 搭配: Rabin-Karp algorithm | 反义: —
▸ 同义: hash-based matching | 反义: —
▸ 相关术语: rolling hash, string matching, pattern

### 100. NP-hard /ˌen ˈpiː hɑːrd/
**adj.** NP 困难的 *NP-hard problems have no known efficient solution.*（NP 困难问题没有已知的有效解决方案。）*Traveling Salesman Problem is NP-hard.*（旅行商问题是 NP 困难的。）
▸ 搭配: NP-hard problem | 反义: —
▸ 同义: intractable | 反义: P
▸ 相关术语: NP, NP-complete, complexity, intractability
### 101. NP-complete /ˌen ˈpiː ˈkɑːmpliːt/
**adj.** NP 完全的 *NP-complete problems are both NP and NP-hard.*（NP 完全问题既是 NP 又是 NP 困难。）*If one NP-complete problem has polynomial solution, all do.*（如果一个 NP 完全问题有多项式解，所有都有。）
▸ 搭配: NP-complete problem | 反义: —
▸ 同义: intractable | 反义: P
▸ 相关术语: NP, NP-hard, Cook-Levin theorem, reduction

### 102. polynomial /ˌpɑːlɪˈnoʊmiəl/
**adj.** 多项式的 *Polynomial time algorithms are considered efficient.*（多项式时间算法被认为是有效的。）*Polynomial complexity is O(n^k) for constant k.*（多项式复杂度是常数 k 的 O(n^k)。）
▸ 搭配: polynomial time / polynomial complexity | 反义: exponential
▸ 同义: tractable | 反义: exponential
▸ 相关术语: P, complexity, tractable, growth

### 103. exponential /ˌekspəˈnenʃəl/
**adj.** 指数的 *Exponential time algorithms become infeasible quickly.*（指数时间算法很快变得不可行。）*Exponential complexity O(2^n) is prohibitive.*（指数复杂度 O(2^n) 是令人望而却步的。）
▸ 搭配: exponential time / exponential complexity | 反义: polynomial
▸ 同义: intractable | 反义: polynomial
▸ 相关术语: complexity, growth, infeasible, NP-hard

### 104. logarithmic /ˌlɑːɡəˈrɪðmɪk/
**adj.** 对数的 *Logarithmic time complexity O(log n) is very efficient.*（对数时间复杂度 O(log n) 非常高效。）*Binary search achieves logarithmic performance.*（二分查找达到对数性能。）
▸ 搭配: logarithmic time / logarithmic complexity | 反义: exponential
▸ 同义: efficient | 反义: exponential
▸ 相关术语: Big O, binary search, complexity, growth

### 105. amortized /əˈmɔːrtɪzd/
**adj.** 摊销的 *Amortized analysis averages complexity over sequence of operations.*（摊销分析对操作序列的复杂度进行平均。）*Dynamic array operations have amortized O(1) cost.*（动态数组操作的摊销成本为 O(1)。）
▸ 搭配: amortized analysis / amortized time | 反义: —
▸ 同义: average cost | 反义: worst-case
▸ 相关术语: analysis, average case, worst case, cost

### 106. asymptotic /ˌæsɪmˈtɑːtɪk/
**adj.** 渐近的 *Asymptotic analysis ignores constant factors.*（渐近分析忽略常数因子。）*Asymptotic complexity describes behavior as input grows infinitely.*（渐近复杂度描述输入无限增长时的行为。）
▸ 搭配: asymptotic analysis / asymptotic notation | 反义: —
▸ 同义: limiting behavior | 反义: exact
▸ 相关术语: Big O, Big Theta, Big Omega, limits

### 107. invariant /ɪnˈveəriənt/
**n.** ① 不变量 *Loop invariant remains true before, during, and after each iteration.*（循环不变量在每个迭代之前、期间和之后保持真。）② 不变特性 *Sorting algorithms maintain order invariants.*（排序算法维持顺序不变量。）
▸ 搭配: loop invariant / invariant property | 反义: —
▸ 同义: constraint | 反义: variant
▸ 相关术语: assertion, proof, correctness, verification

### 108. base case /ˌbeɪs ˈkeɪs/
**n.** 基本情况 *Base case provides stopping condition for recursion.*（基本情况为递归提供停止条件。）*Every recursive function must have a base case.*（每个递归函数都必须有基本情况。）
▸ 搭配: base case definition | 反义: —
▸ 同义: stopping condition | 反义: recursive case
▸ 相关术语: recursion, recursive case, termination, condition

### 109. memoization /ˌmeməraɪˈzeɪʃən/
**n.** 记忆化 *Memoization caches results of subproblems.*（记忆化缓存子问题的结果。）*Memoization trades space for time.*（记忆化以空间换时间。）
▸ 搭配: memoization table | 反义: —
▸ 同义: caching | 反义: recomputation
▸ 相关术语: dynamic programming, cache, space complexity

### 110. tabulation /ˌtæbjəˈleɪʃən/
**n.** 制表 *Tabulation builds solution bottom-up using DP table.*（制表使用 DP 表自下而上构建解。）*Tabulation avoids recursion overhead.*（制表避免了递归开销。）
▸ 搭配: tabulation method / DP tabulation | 反义: —
▸ 同义: table-based DP | 反义: memoization
▸ 相关术语: dynamic programming, iteration, bottom-up, table

### 111. subsequence /ˈsʌbsɪkwəns/
**n.** 子序列 *Longest common subsequence finds longest shared sequence.*（最长公共子序列找到最长的共享序列。）*Subsequence preserves relative order but not contiguity.*（子序列保持相对顺序但不保持连续性。）
▸ 搭配: longest common subsequence / longest increasing subsequence | 反义: —
▸ 同义: partial sequence | 反义: substring
▸ 相关术语: substring, sequence, matching, LCS

### 112. subarray /ˈsʌbəreɪ/
**n.** 子数组 *Maximum subarray problem finds contiguous elements with maximum sum.*（最大子数组问题找到和最大的连续元素。）*Subarrays differ from subsequences in requiring contiguity.*（子数组与子序列不同，需要连续性。）
▸ 搭配: subarray sum / maximum subarray | 反义: —
▸ 同义: contiguous sequence | 反义: subsequence
▸ 相关术语: contiguous, sequence, partition, window

### 113. permutation /ˌpɜːrmjuːˈteɪʃən/
**n.** 排列 *Permutation generates all possible arrangements.*（排列生成所有可能的排列。）*Number of permutations of n items is n!.*（n 个项目的排列数是 n!。）
▸ 搭配: permutation problem / permutation generation | 反义: —
▸ 同义: arrangement | 反义: combination
▸ 相关术语: combination, factorial, arrangement, enumeration

### 114. combination /ˌkɑːmbɪˈneɪʃən/
**n.** 组合 *Combination selects subset without considering order.*（组合选择子集而不考虑顺序。）*Number of combinations is C(n,k) = n!/(k!(n-k)!).*（组合数是 C(n,k) = n!/(k!(n-k)!)。）
▸ 搭配: combination problem / combination generation | 反义: —
▸ 同义: subset selection | 反义: permutation
▸ 相关术语: permutation, subset, combinatorics, binomial

---

## 计算理论 (60词)

### 115. computation /ˌkɑːmpjuːˈteɪʃən/
**n.** ① 计算 *Computation theory studies what is computable.*（计算理论研究什么是可计算的。）② 计算过程 *Turing machines formalize computation.*（图灵机形式化计算。）
▸ 搭配: computation model / computation theory | 反义: —
▸ 同义: calculation | 反义: —
▸ 相关术语: Turing machine, computability, algorithm

### 116. automaton /ɔːˈtɑːmətən/
**n.** 自动机 *Finite automaton recognizes regular languages.*（有限自动机识别正则语言。）*Automata theory provides foundation for computation.*（自动机理论为计算提供基础。）
▸ 搭配: finite automaton / deterministic automaton | 反义: —
▸ 同义: state machine | 反义: —
▸ 相关术语: state, transition, language, FSM

### 117. Turing machine /ˈtjʊərɪŋ məˈʃiːn/
**n.** 图灵机 *Turing machine is abstract model of computation.*（图灵机是计算的抽象模型。）*Turing machines define Church-Turing thesis.*（图灵机定义丘奇-图灵论文。）
▸ 搭配: Turing machine model | 反义: —
▸ 同义: universal computer | 反义: —
▸ 相关术语: Church-Turing thesis, computation, decidable, TM

### 118. finite state machine /ˌfaɪnaɪt steɪt məˈʃiːn/
**n.** 有限状态机 *FSM models systems with discrete states.*（FSM 用离散状态模拟系统。）*FSM transitions between states on input symbols.*（FSM 在输入符号上在状态之间转换。）
▸ 搭配: finite state machine / FSM transition | 反义: —
▸ 同义: state machine | 反义: infinite state
▸ 相关术语: state, transition, automaton, regular language

### 119. regular expression /ˈreɡjələr ɪkˈspreʃən/
**n.** 正则表达式 *Regular expressions match patterns in strings.*（正则表达式匹配字符串中的模式。）*Regex engines use finite automata internally.*（正则表达式引擎在内部使用有限自动机。）
▸ 搭配: regex pattern / regular expression matching | 反义: —
▸ 同义: pattern | 反义: exact match
▸ 相关术语: pattern matching, automaton, formal language

### 120. grammar /ˈɡræmər/
**n.** ① 语法 *Context-free grammars define programming language syntax.*（无上下文语法定义编程语言语法。）② 文法 *Formal grammar generates strings in language.*（形式语法生成语言中的字符串。）
▸ 搭配: context-free grammar / grammar rule | 反义: —
▸ 同义: syntax, rules | 反义: —
▸ 相关术语: language, production, syntax, parsing

### 121. language /ˈlæŋɡwɪdʒ/
**n.** ① 语言 *Regular language is accepted by finite automaton.*（正则语言被有限自动机接受。）② 语言 *Context-free language is generated by CFG.*（无上下文语言由 CFG 生成。）
▸ 搭配: regular language / context-free language | 反义: —
▸ 同义: formal language | 反义: —
▸ 相关术语: grammar, automaton, formal language, recognition

### 122. decidable /dɪˈsaɪdəbl/
**adj.** 可判定的 *Problem is decidable if Turing machine halts on all inputs.*（如果图灵机在所有输入上停止，问题是可判定的。）*Decidable problems have algorithms that always terminate.*（可判定问题有总是终止的算法。）
▸ 搭配: decidable problem | 反义: undecidable
▸ 同义: computable | 反义: undecidable
▸ 相关术语: undecidable, Turing machine, halt, algorithm

### 123. undecidable /ˌʌndɪˈsaɪdəbl/
**adj.** 不可判定的 *Halting problem is undecidable.*（停机问题是不可判定的。）*Undecidable problems have no algorithm that always terminates correctly.*（不可判定问题没有总是正确终止的算法。）
▸ 搭配: undecidable problem | 反义: decidable
▸ 同义: uncomputable | 反义: decidable
▸ 相关术语: halting problem, Turing machine, computability

### 124. halting problem /ˈhɔːltɪŋ ˌprɑːbləm/
**n.** 停机问题 *Halting problem asks if program terminates on input.*（停机问题问程序是否在输入上终止。）*Halting problem is undecidable by Turing machines.*（停机问题对于图灵机是不可判定的。）
▸ 搭配: halting problem proof | 反义: —
▸ 同义: termination problem | 反义: —
▸ 相关术语: undecidable, Turing machine, computability, proof

### 125. P /ˈpiː/
**n.** P 类 *P consists of problems solvable in polynomial time.*（P 包括在多项式时间内可解决的问题。）*Every P problem has efficient algorithm.*（每个 P 问题都有高效算法。）
▸ 搭配: P problem / P class | 反义: —
▸ 同义: tractable | 反义: NP
▸ 相关术语: NP, P vs NP, polynomial time, complexity class

### 126. NP /ˌen ˈpiː/
**n.** NP 类 *NP consists of problems verifiable in polynomial time.*（NP 包括在多项式时间内可验证的问题。）*Every solution of NP problem can be verified quickly.*（NP 问题的每个解都可以快速验证。）
▸ 搭配: NP problem / NP class | 反义: —
▸ 同义: nondeterministic polynomial | 反义: P
▸ 相关术语: P, NP-complete, NP-hard, verification

### 127. deterministic /dɪˌtɜːrmɪˈnɪstɪk/
**adj.** 确定性的 *Deterministic algorithms produce same output for same input.*（确定性算法对相同输入产生相同输出。）*Deterministic Turing machine follows unique transitions.*（确定性图灵机遵循唯一的转换。）
▸ 搭配: deterministic algorithm / deterministic automaton | 反义: nondeterministic
▸ 同义: predictable | 反义: nondeterministic
▸ 相关术语: nondeterministic, automaton, algorithm, TM

### 128. nondeterministic /ˌnɑːndɪˌtɜːrmɪˈnɪstɪk/
**adj.** 非确定性的 *Nondeterministic algorithms may have multiple paths.*（非确定性算法可能有多个路径。）*NTM can follow any transition at each step.*（NTM 可以在每一步遵循任何转换。）
▸ 搭配: nondeterministic algorithm / nondeterministic automaton | 反义: deterministic
▸ 同义: probabilistic | 反义: deterministic
▸ 相关术语: deterministic, Turing machine, parallel path

### 129. reduction /rɪˈdʌkʃən/
**n.** ① 规约 *Reduction proves problem hardness.*（规约证明问题的困难性。）② 化简 *Problem A reduces to B if B solution solves A.*（如果 B 解决方案解决 A，则问题 A 规约到 B。）
▸ 搭配: problem reduction / polynomial reduction | 反义: —
▸ 同义: transformation | 反义: —
▸ 相关术语: NP-completeness, hardness, proof, transformation

### 130. completeness /kəmˈpliːtnəs/
**n.** ① 完全性 *Completeness means acceptance of all correct solutions.*（完全性意味着接受所有正确的解。）② 完整性 *NP-completeness defines hardest NP problems.*（NP 完全性定义最难的 NP 问题。）
▸ 搭配: NP-completeness / Turing completeness | 反义: incompleteness
▸ 同义: universality | 反义: incompleteness
▸ 相关术语: NP-complete, Gödel incompleteness, universality

### 131. hardness /ˈhɑːrdnəs/
**n.** 困难性 *Problem hardness indicates computational difficulty.*（问题困难性表示计算困难。）*NP-hardness guarantees no easy polynomial solution.*（NP 困难保证没有简单的多项式解。）
▸ 搭配: NP-hardness / problem hardness | 反义: easiness
▸ 同义: difficulty | 反义: easiness
▸ 相关术语: NP-hard, complexity, intractability, lower bound

### 132. computability /ˌkɑːmpjuːtəˈbɪləti/
**n.** 可计算性 *Computability theory defines what machines can compute.*（可计算性理论定义机器可以计算什么。）*Computability limits exist regardless of resources.*（无论资源多少，可计算性限制都存在。）
▸ 搭配: computability theory / computability limit | 反义: —
▸ 同义: computable | 反义: uncomputability
▸ 相关术语: Turing machine, Church-Turing thesis, uncomputable

### 133. tractable /ˈtræktəbl/
**adj.** 易处理的 *Tractable problems have polynomial time solutions.*（易处理问题有多项式时间解。）*Tractable algorithms run efficiently on reasonable inputs.*（易处理算法在合理输入上高效运行。）
▸ 搭配: tractable problem | 反义: intractable
▸ 同义: computable, feasible | 反义: intractable
▸ 相关术语: polynomial time, P class, feasible, efficiency

### 134. intractable /ɪnˈtræktəbl/
**adj.** 难处理的 *Intractable problems lack polynomial time algorithms.*（难处理问题缺乏多项式时间算法。）*Intractable problems are computationally infeasible.*（难处理问题在计算上不可行。）
▸ 搭配: intractable problem | 反义: tractable
▸ 同义: uncomputable, infeasible | 反义: tractable
▸ 相关术语: NP-hard, exponential time, infeasible, intractability

### 135. formal language /ˌfɔːrməl ˈlæŋɡwɪdʒ/
**n.** 形式语言 *Formal language is precisely defined set of strings.*（形式语言是精确定义的字符串集合。）*Formal languages classify by Chomsky hierarchy.*（形式语言按乔姆斯基层次分类。）
▸ 搭配: formal language definition / Chomsky hierarchy | 反义: natural language
▸ 同义: symbolic language | 反义: natural language
▸ 相关术语: grammar, alphabet, string, language class

### 136. context-free /ˌkɒntekst ˈfriː/
**adj.** 无上下文的 *Context-free grammar generates programming language syntax.*（无上下文语法生成编程语言语法。）*Context-free languages are more powerful than regular.*（无上下文语言比正则更强大。）
▸ 搭配: context-free grammar / context-free language | 反义: context-sensitive
▸ 同义: CFG | 反义: context-sensitive
▸ 相关术语: grammar, language, parser, Chomsky

### 137. pushdown automaton /ˌpʊʃdaʊn ɔːˈtɑːmətən/
**n.** 下推自动机 *Pushdown automaton recognizes context-free languages.*（下推自动机识别无上下文语言。）*PDA uses stack for memory.*（下推自动机使用栈作为内存。）
▸ 搭配: pushdown automaton / PDA stack | 反义: —
▸ 同义: stack-based automaton | 反义: finite automaton
▸ 相关术语: context-free grammar, stack, automaton, language

### 138. lambda calculus /ˈlæmdə ˈkælkjələs/
**n.** λ 演算 *Lambda calculus formalizes function abstraction.*（λ 演算形式化函数抽象。）*Lambda calculus is equivalent to Turing machines.*（λ 演算等价于图灵机。）
▸ 搭配: lambda expression / lambda abstraction | 反义: —
▸ 同义: functional calculus | 反义: —
▸ 相关术语: function, abstraction, Church-Turing thesis

### 139. Church-Turing thesis /ˌtʃɜːrtʃ ˈtjʊərɪŋ ˈθiːsɪs/
**n.** 丘奇-图灵论题 *Church-Turing thesis states equivalent computational models.*（丘奇-图灵论题陈述等价的计算模型。）*Thesis claims all reasonable models compute same.*（论题声称所有合理的模型计算相同的东西。）
▸ 搭配: Church-Turing thesis | 反义: —
▸ 同义: computation thesis | 反义: —
▸ 相关术语: Turing machine, lambda calculus, computation, model

### 140. Boolean /ˈbuːliːən/
**adj.** 布尔的 *Boolean logic uses true/false values.*（布尔逻辑使用真/假值。）*Boolean algebra is foundation of digital circuits.*（布尔代数是数字电路的基础。）
▸ 搭配: Boolean logic / Boolean algebra | 反义: —
▸ 同义: logical | 反义: —
▸ 相关术语: logic, true, false, algebra

---

## 操作系统 (80词)

### 141. operating system /ˌɑːpəreɪtɪŋ ˈsɪstəm/
**n.** 操作系统 *Operating system manages hardware resources.*（操作系统管理硬件资源。）*OS provides interface between user and hardware.*（操作系统在用户和硬件之间提供接口。）
▸ 搭配: operating system kernel | 反义: —
▸ 同义: OS | 反义: —
▸ 相关术语: kernel, process, thread, resource management

### 142. kernel /ˈkɜːrnəl/
**n.** ① 内核 *Kernel is core of operating system.*（内核是操作系统的核心。）② 核心 *Kernel manages system resources and schedules processes.*（内核管理系统资源并调度进程。）
▸ 搭配: OS kernel / kernel mode | 反义: user mode
▸ 同义: core | 反义: user space
▸ 相关术语: process, thread, system call, privilege

### 143. process /ˈprɑːses/
**n.** ① 进程 *Process is instance of executing program.*（进程是执行的程序的实例。）② 过程 *Each process has its own memory space.*（每个进程有自己的内存空间。）
▸ 搭配: process management / process scheduling | 反义: —
▸ 同义: execution instance | 反义: thread
▸ 相关术语: thread, scheduling, memory, fork, exec

### 144. thread /θred/
**n.** ① 线程 *Thread is lightweight execution unit within process.*（线程是进程内的轻量级执行单元。）② 线程 *Threads share memory space but have separate stacks.*（线程共享内存空间但有单独的栈。）
▸ 搭配: thread creation / multithreading | 反义: —
▸ 同义: lightweight process | 反义: process
▸ 相关术语: process, context switch, synchronization, concurrency

### 145. scheduler /ˈʃedʒulər/
**n.** 调度器 *Scheduler determines which process runs next.*（调度器确定哪个进程接下来运行。）*Scheduler uses algorithms like round-robin.*（调度器使用轮转等算法。）
▸ 搭配: process scheduler / CPU scheduler | 反义: —
▸ 同义: dispatcher | 反义: —
▸ 相关术语: scheduling, context switch, CPU, algorithm

### 146. context switch /ˈkɑːntekst ˌswɪtʃ/
**n.** 上下文切换 *Context switch saves one process state and loads another.*（上下文切换保存一个进程状态并加载另一个。）*Context switching has overhead due to cache invalidation.*（上下文切换由于高速缓存失效而有开销。）
▸ 搭配: context switch operation / context switching overhead | 反义: —
▸ 同义: process switch | 反义: —
▸ 相关术语: scheduling, process state, cache, overhead

### 147. deadlock /ˈdedlɑːk/
**n.** 死锁 *Deadlock occurs when processes wait for each other circularly.*（死锁发生在进程相互循环等待时。）*Deadlock prevention requires careful resource allocation.*（死锁预防需要仔细的资源分配。）
▸ 搭配: deadlock detection / deadlock prevention | 反义: —
▸ 同义: circular wait | 反义: —
▸ 相关术语: mutex, resource, lock, circular wait

### 148. mutex /ˈmjuːteks/
**n.** 互斥锁 *Mutex ensures only one thread accesses resource.*（互斥锁确保只有一个线程访问资源。）*Mutex prevents race conditions.*（互斥锁防止竞态条件。）
▸ 搭配: mutex lock / mutex unlock | 反义: —
▸ 同义: mutual exclusion | 反义: —
▸ 相关术语: lock, synchronization, critical section, semaphore

### 149. semaphore /ˈseməfɔːr/
**n.** 信号量 *Semaphore manages multiple resources with counter.*（信号量用计数器管理多个资源。）*Binary semaphore is special case for exclusion.*（二进制信号量是互斥的特例。）
▸ 搭配: semaphore counter / binary semaphore | 反义: —
▸ 同义: counter | 反义: —
▸ 相关术语: mutex, synchronization, critical section, resource

### 150. race condition /ˈreɪs kənˈdɪʃən/
**n.** 竞态条件 *Race condition occurs when multiple threads access shared data.*（当多个线程访问共享数据时发生竞态条件。）*Race conditions lead to unpredictable behavior.*（竞态条件导致不可预测的行为。）
▸ 搭配: race condition prevention | 反义: —
▸ 同义: concurrent access issue | 反义: synchronized access
▸ 相关术语: synchronization, mutex, critical section, concurrent

### 151. critical section /ˈkrɪtɪkəl ˈsekʃən/
**n.** 临界区 *Critical section must be protected by locks.*（临界区必须由锁保护。）*Critical section ensures mutual exclusion.*（临界区确保互斥。）
▸ 搭配: critical section protection | 反义: —
▸ 同义: protected region | 反义: unprotected
▸ 相关术语: mutex, lock, synchronization, mutual exclusion

### 152. synchronization /ˌsɪŋkrənəˈzeɪʃən/
**n.** 同步 *Synchronization coordinates access to shared resources.*（同步协调对共享资源的访问。）*Synchronization prevents race conditions.*（同步防止竞态条件。）
▸ 搭配: thread synchronization / synchronization mechanism | 反义: asynchronous
▸ 同义: coordination | 反义: asynchronous
▸ 相关术语: mutex, semaphore, lock, concurrency

### 153. concurrency /kənˈkɜːrənsi/
**n.** ① 并发 *Concurrency allows multiple processes to make progress.*（并发允许多个进程同时进行。）② 并发 *Concurrency differs from parallelism.*（并发不同于并行。）
▸ 搭配: concurrency control / concurrent access | 反义: sequential
▸ 同义: simultaneous execution | 反义: sequential
▸ 相关术语: parallelism, multithreading, process, synchronization

### 154. parallelism /ˈpærəlelɪzəm/
**n.** 并行 *Parallelism executes tasks simultaneously on multiple cores.*（并行在多个核心上同时执行任务。）*Parallelism requires multiple processors.*（并行需要多个处理器。）
▸ 搭配: task parallelism / data parallelism | 反义: sequential
▸ 同义: simultaneous execution | 反义: sequential
▸ 相关术语: multicore, GPU, concurrency, performance

### 155. virtual memory /ˌvɜːrtʃuəl ˈmeməri/
**n.** 虚拟内存 *Virtual memory extends physical RAM with disk.*（虚拟内存用磁盘扩展物理 RAM。）*Virtual memory provides memory isolation.*（虚拟内存提供内存隔离。）
▸ 搭配: virtual memory system / virtual address | 反义: physical memory
▸ 同义: memory abstraction | 反义: physical memory
▸ 相关术语: paging, segmentation, page fault, swap

### 156. paging /ˈpeɪdʒɪŋ/
**n.** 分页 *Paging divides memory into fixed-size pages.*（分页将内存分为固定大小的页面。）*Paging simplifies memory management.*（分页简化了内存管理。）
▸ 搭配: demand paging / page table | 反义: segmentation
▸ 同义: page-based | 反义: segmentation
▸ 相关术语: page, page table, page fault, virtual memory

### 157. segmentation /ˌseɡmenˈteɪʃən/
**n.** 分段 *Segmentation divides memory into variable-size segments.*（分段将内存分为可变大小的段。）*Segmentation supports different protection levels.*（分段支持不同的保护级别。）
▸ 搭配: memory segmentation | 反义: paging
▸ 同义: segment-based | 反义: paging
▸ 相关术语: segment, memory, protection, virtual memory

### 158. page fault /ˈpeɪdʒ ˌfɔːlt/
**n.** 页面故障 *Page fault occurs when accessing page not in memory.*（访问不在内存中的页面时发生页面故障。）*Page faults trigger page replacement.*（页面故障触发页面替换。）
▸ 搭配: page fault handler / page fault rate | 反义: —
▸ 同义: page miss | 反义: page hit
▸ 相关术语: paging, swap, page replacement, virtual memory

### 159. swap /swɑːp/
**n.** 交换 *Swap space on disk stores inactive pages.*（磁盘上的交换空间存储非活动页面。）*Swapping reduces memory pressure.*（交换减少内存压力。）
▸ 搭配: swap space / swap memory | 反义: —
▸ 同义: page-out | 反义: page-in
▸ 相关术语: paging, virtual memory, disk, memory

### 160. cache /kæʃ/
**n.** ① 缓存 *Cache stores frequently accessed data.*（缓存存储频繁访问的数据。）② 缓冲区 *CPU cache reduces memory access latency.*（CPU 缓存减少内存访问延迟。）
▸ 搭配: cache memory / cache hit | 反义: —
▸ 同义: buffer | 反义: main memory
▸ 相关术语: buffer, locality, hit ratio, memory hierarchy

### 161. buffer /ˈbʌfər/
**n.** ① 缓冲区 *Buffer stores temporary data between devices.*（缓冲区存储设备之间的临时数据。）② 缓冲器 *I/O buffer improves throughput.*（I/O 缓冲区提高吞吐量。）
▸ 搭配: buffer management / buffer overflow | 反义: —
▸ 同义: cache | 反义: —
▸ 相关术语: cache, memory, I/O, overflow

### 162. interrupt /ˌɪntəˈrʌpt/
**n.** ① 中断 *Interrupt signals event requiring immediate attention.*（中断信号表示需要立即注意的事件。）② 中断 *Hardware interrupt triggers from device.*（硬件中断从设备触发。）
▸ 搭配: interrupt handler / interrupt signal | 反义: —
▸ 同义: exception | 反义: —
▸ 相关术语: exception, system call, I/O, handler

### 163. system call /ˈsɪstəm ˌkɔːl/
**n.** 系统调用 *System call provides interface to kernel.*（系统调用提供到内核的接口。）*System calls transition from user to kernel mode.*（系统调用从用户模式转换到内核模式。）
▸ 搭配: system call interface | 反义: —
▸ 同义: syscall | 反义: library call
▸ 相关术语: kernel, user mode, privilege, API

### 164. file system /ˈfaɪl ˌsɪstəm/
**n.** 文件系统 *File system organizes data on disk.*（文件系统在磁盘上组织数据。）*File system manages directories and metadata.*（文件系统管理目录和元数据。）
▸ 搭配: file system design / filesystem mount | 反义: —
▸ 同义: filesystem | 反义: —
▸ 相关术语: inode, directory, permission, mount

### 165. inode /ˈaɪnoʊd/
**n.** 索引节点 *Inode stores file metadata and disk locations.*（索引节点存储文件元数据和磁盘位置。）*Each file has unique inode number.*（每个文件都有唯一的索引节点号。）
▸ 搭配: inode number / inode table | 反义: —
▸ 同义: file descriptor | 反义: —
▸ 相关术语: file, metadata, directory, file system

### 166. directory /dɪˈrektəri/
**n.** 目录 *Directory maps names to inodes.*（目录将名称映射到索引节点。）*Directories organize files hierarchically.*（目录以分层方式组织文件。）
▸ 搭配: directory entry / directory tree | 反义: file
▸ 同义: folder | 反义: file
▸ 相关术语: file, inode, path, file system

### 167. permission /pərˈmɪʃən/
**n.** 权限 *File permissions control access rights.*（文件权限控制访问权限。）*Permission modes include read, write, execute.*（权限模式包括读、写、执行。）
▸ 搭配: file permission / access permission | 反义: —
▸ 同义: access right | 反义: —
▸ 相关术语: chmod, owner, group, file

### 168. shell /ʃel/
**n.** ① 外壳 *Shell interprets user commands.*（外壳解释用户命令。）② 命令行 *Bash is popular Unix shell.*（Bash 是流行的 Unix 外壳。）
▸ 搭配: shell command / shell script | 反义: —
▸ 同义: command interpreter | 反义: GUI
▸ 相关术语: bash, command, script, terminal

### 169. daemon /ˈdeɪmən/
**n.** 守护进程 *Daemon runs in background providing service.*（守护进程在后台运行提供服务。）*Daemons typically start at boot.*（守护进程通常在启动时启动。）
▸ 搭配: daemon process / background daemon | 反义: foreground
▸ 同义: background process | 反义: foreground process
▸ 相关术语: process, background, service, fork

### 170. signal /ˈsɪɡnəl/
**n.** ① 信号 *Signal notifies process of event.*（信号通知进程事件。）② 信号 *SIGTERM terminates process gracefully.*（SIGTERM 优雅地终止进程。）
▸ 搭配: signal handler / signal handling | 反义: —
▸ 同义: interrupt | 反义: —
▸ 相关术语: process, handler, SIGKILL, interrupt

### 171. pipe /paɪp/
**n.** 管道 *Pipe connects output of one process to input of another.*（管道将一个进程的输出连接到另一个进程的输入。）*Pipes enable process communication.*（管道启用进程通信。）
▸ 搭配: named pipe / pipe operator | 反义: —
▸ 同义: IPC | 反义: —
▸ 相关术语: socket, communication, process, shell

### 172. socket /ˈsɑːkət/
**n.** ① 套接字 *Socket provides interface for network communication.*（套接字提供网络通信接口。）② 插座 *TCP socket uses TCP/IP protocol.*（TCP 套接字使用 TCP/IP 协议。）
▸ 搭配: network socket / socket programming | 反义: —
▸ 同义: endpoint | 反义: —
▸ 相关术语: network, protocol, port, TCP/IP

### 173. fork /fɔːrk/
**n.** ① 分叉 *Fork creates child process duplicating parent.*（分叉创建重复父进程的子进程。）② 叉 *Fork is fundamental Unix mechanism.*（分叉是基本的 Unix 机制。）
▸ 搭配: fork system call / fork child | 反义: —
▸ 同义: process creation | 反义: wait
▸ 相关术语: process, child, parent, exec, wait

### 174. exec /ɪɡˈzek/
**n.** 执行 *Exec replaces process image with new program.*（执行用新程序替换进程映像。）*Exec is used after fork for new program.*（执行在分叉后用于新程序。）
▸ 搭配: exec system call / exec family | 反义: —
▸ 同义: execute | 反义: —
▸ 相关术语: fork, process, program, replacement

### 175. zombie process /ˈzɒmbi ˈprɑːses/
**n.** 僵尸进程 *Zombie process exists after termination but before parent wait.*（僵尸进程在终止后但父进程等待前存在。）*Zombie processes consume resources until parent reaps.*（僵尸进程消耗资源直到父进程清理。）
▸ 搭配: zombie process reaping | 反义: —
▸ 同义: defunct process | 反义: active process
▸ 相关术语: process, wait, reap, orphan

### 176. orphan process /ˈɔːrfən ˈprɑːses/
**n.** 孤儿进程 *Orphan process has terminated parent.*（孤儿进程的父进程已终止。）*Orphan processes are adopted by init.*（孤儿进程被 init 收养。）
▸ 搭配: orphan process adoption | 反义: zombie
▸ 同义: adopted process | 反义: zombie process
▸ 相关术语: process, parent, init, zombie

### 177. memory leak /ˈmeməri ˌliːk/
**n.** 内存泄漏 *Memory leak occurs when program fails to free memory.*（当程序无法释放内存时发生内存泄漏。）*Memory leaks gradually consume available memory.*（内存泄漏逐渐消耗可用内存。）
▸ 搭配: memory leak detection | 反义: —
▸ 同义: unfreed memory | 反义: —
▸ 相关术语: garbage collection, free, allocation, heap

### 178. garbage collection /ˈɡɑːrbɪdʒ kəˈlekʃən/
**n.** 垃圾收集 *Garbage collection automatically frees unused memory.*（垃圾收集自动释放未使用的内存。）*Garbage collection simplifies memory management.*（垃圾收集简化了内存管理。）
▸ 搭配: garbage collector / garbage collection pause | 反义: manual management
▸ 同义: automatic memory management | 反义: manual management
▸ 相关术语: memory, allocation, heap, reference

### 179. memory management /ˈmeməri ˈmænɪdʒmənt/
**n.** 内存管理 *Memory management allocates and deallocates memory.*（内存管理分配和释放内存。）*Efficient memory management prevents leaks.*（高效的内存管理防止泄漏。）
▸ 搭配: memory management strategy | 反义: —
▸ 同义: memory administration | 反义: —
▸ 相关术语: allocation, deallocation, heap, stack

### 180. allocation /ˌæləˈkeɪʃən/
**n.** 分配 *Allocation reserves memory for use.*（分配为使用预留内存。）*Dynamic allocation happens at runtime.*（动态分配在运行时发生。）
▸ 搭配: memory allocation / resource allocation | 反义: deallocation
▸ 同义: reservation | 反义: deallocation
▸ 相关术语: deallocation, free, heap, malloc

### 181. fragmentation /ˌfræɡmenˈteɪʃən/
**n.** 碎片化 *Fragmentation wastes memory by creating unused gaps.*（碎片化通过创建未使用的间隙来浪费内存。）*External fragmentation reduces allocatable space.*（外部碎片化减少可分配空间。）
▸ 搭配: memory fragmentation / external fragmentation | 反义: —
▸ 同义: scattered memory | 反义: compaction
▸ 相关术语: compaction, memory, allocation, gap

### 182. compaction /kəmˈpækʃən/
**n.** 压缩 *Compaction moves allocated blocks eliminating gaps.*（压缩移动已分配块消除间隙。）*Compaction combats fragmentation.*（压缩抵抗碎片化。）
▸ 搭配: memory compaction | 反义: fragmentation
▸ 同义: consolidation | 反义: fragmentation
▸ 相关术语: fragmentation, memory, allocation, rearrangement

### 183. register /ˈredʒɪstər/
**n.** ① 寄存器 *Register stores data for CPU operations.*（寄存器存储 CPU 操作的数据。）② 寄存 *CPU registers provide fastest memory access.*（CPU 寄存器提供最快的内存访问。）
▸ 搭配: CPU register / register allocation | 反义: —
▸ 同义: fast storage | 反义: main memory
▸ 相关术语: CPU, memory hierarchy, instruction, ALU

### 184. instruction /ɪnˈstrʌkʃən/
**n.** ① 指令 *Instruction is atomic CPU operation.*（指令是原子 CPU 操作。）② 指令 *Machine instructions are low-level operations.*（机器指令是低级操作。）
▸ 搭配: CPU instruction / instruction set | 反义: —
▸ 同义: operation | 反义: —
▸ 相关术语: ISA, opcode, operand, execution

### 185. pipeline /ˈpaɪplaɪn/
**n.** 管道 *Pipeline overlaps instruction execution stages.*（管道重叠指令执行阶段。）*Pipelining improves throughput.*（管道化提高吞吐量。）
▸ 搭配: instruction pipeline / pipeline stage | 反义: sequential
▸ 同义: instruction level parallelism | 反义: sequential
▸ 相关术语: fetch, decode, execute, throughput

### 186. fetch /fetʃ/
**n.** 取指 *Fetch stage retrieves instruction from memory.*（取指阶段从内存检索指令。）*Fetch-decode-execute cycle is fundamental.*（取指-译码-执行周期是基础。）
▸ 搭配: fetch operation / fetch stage | 反义: —
▸ 同义: instruction fetch | 反义: —
▸ 相关术语: decode, execute, pipeline, cycle

### 187. decode /ˌdiːˈkoʊd/
**v.** 译码 *Decode stage interprets instruction bits.*（译码阶段解释指令位。）*Decoding produces control signals.*（译码产生控制信号。）
▸ 搭配: decode stage / decode operation | 反义: encode
▸ 同义: interpretation | 反义: encode
▸ 相关术语: fetch, execute, instruction, control signal

### 188. execute /ˈeksɪkjuːt/
**v.** 执行 *Execute stage performs operation.*（执行阶段执行操作。）*Execute writes results to registers.*（执行将结果写入寄存器。）
▸ 搭配: execute stage / execute instruction | 反义: —
▸ 同义: perform, carry out | 反义: —
▸ 相关术语: fetch, decode, pipeline, instruction

---

Now continuing with Databases and Architectures...
## 数据库 (60词)

### 189. database /ˈdeɪtəbeɪs/
**n.** 数据库 *Database stores structured data efficiently.*（数据库高效地存储结构化数据。）*Relational database uses tables for organization.*（关系数据库使用表进行组织。）
▸ 搭配: relational database / database management | 反义: —
▸ 同义: DBMS | 反义: —
▸ 相关术语: table, schema, query, index

### 190. DBMS /ˌdiː biː em ˈes/ (Database Management System)
**n.** 数据库管理系统 *DBMS manages data access and consistency.*（数据库管理系统管理数据访问和一致性。）*DBMS ensures data integrity.*（数据库管理系统确保数据完整性。）
▸ 搭配: relational DBMS / NoSQL DBMS | 反义: —
▸ 同义: database system | 反义: —
▸ 相关术语: database, query, transaction, schema

### 191. SQL /ˌes kjuː ˈel/ (Structured Query Language)
**n.** SQL 语言 *SQL queries retrieve data from databases.*（SQL 查询从数据库检索数据。）*SQL is standard language for relational databases.*（SQL 是关系数据库的标准语言。）
▸ 搭配: SQL query / SQL statement | 反义: —
▸ 同义: relational query language | 反义: NoSQL
▸ 相关术语: SELECT, INSERT, UPDATE, DELETE

### 192. NoSQL /ˌnoʊ ˈes kjuː ˈel/
**n.** NoSQL *NoSQL databases handle unstructured data.*（NoSQL 数据库处理非结构化数据。）*NoSQL provides flexible schema.*（NoSQL 提供灵活的模式。）
▸ 搭配: NoSQL database | 反义: SQL
▸ 同义: non-relational | 反义: relational
▸ 相关术语: document store, key-value, graph database

### 193. table /ˈteɪbl/
**n.** ① 表 *Table stores data in rows and columns.*（表在行和列中存储数据。）② 表格 *Each table represents entity type.*（每个表代表实体类型。）
▸ 搭配: database table / relation | 反义: —
▸ 同义: relation | 反义: —
▸ 相关术语: row, column, schema, entity

### 194. row /roʊ/
**n.** ① 行 *Row represents single record.*（行表示单个记录。）② 行 *Each row has unique primary key.*（每一行都有唯一的主键。）
▸ 搭配: table row / record | 反义: —
▸ 同义: record, tuple | 反义: column
▸ 相关术语: column, primary key, record, tuple

### 195. column /ˈkɑːləm/
**n.** ① 列 *Column represents attribute.*（列表示属性。）② 柱 *Each column has data type.*（每一列都有数据类型。）
▸ 搭配: table column / column name | 反义: —
▸ 同义: attribute, field | 反义: row
▸ 相关术语: row, attribute, data type, field

### 196. schema /ˈskiːmə/
**n.** 模式 *Schema defines table structure.*（模式定义表结构。）*Schema includes columns and constraints.*（模式包括列和约束。）
▸ 搭配: database schema / schema design | 反义: —
▸ 同义: structure | 反义: —
▸ 相关术语: table, column, constraint, entity

### 197. query /ˈkwɪri/
**n.** ① 查询 *Query retrieves data from database.*（查询从数据库检索数据。）② 查询 *Complex queries use multiple joins.*（复杂查询使用多个连接。）
▸ 搭配: database query / SQL query | 反义: —
▸ 同义: search, request | 反义: —
▸ 相关术语: SELECT, WHERE, JOIN, aggregate

### 198. index /ˈɪndeks/
**n.** ① 索引 *Index speeds up data retrieval.*（索引加速数据检索。）② 指标 *B-tree index structures enable efficient searches.*（B 树索引结构支持高效搜索。）
▸ 搭配: database index / primary index | 反义: —
▸ 同义: key | 反义: sequential scan
▸ 相关术语: B-tree, primary key, query optimization

### 199. primary key /ˌprɪˈmeri ˈkiː/
**n.** 主键 *Primary key uniquely identifies record.*（主键唯一标识记录。）*Primary key prevents duplicate rows.*（主键防止重复行。）
▸ 搭配: primary key constraint | 反义: foreign key
▸ 同义: unique identifier | 反义: foreign key
▸ 相关术语: foreign key, unique, constraint, identifier

### 200. foreign key /ˈfɔːrən ˈkiː/
**n.** 外键 *Foreign key references another table's primary key.*（外键引用另一个表的主键。）*Foreign key maintains referential integrity.*（外键维持引用完整性。）
▸ 搭配: foreign key constraint | 反义: primary key
▸ 同义: reference | 反义: primary key
▸ 相关术语: primary key, referential integrity, relationship

### 201. join /dʒɔɪn/
**n.** 连接 *Join combines rows from multiple tables.*（连接合并来自多个表的行。）*Join operation correlates related data.*（连接操作关联相关数据。）
▸ 搭配: inner join / outer join | 反义: —
▸ 同义: correlation | 反义: —
▸ 相关术语: inner join, outer join, cross join

### 202. inner join /ˌɪnər ˈdʒɔɪn/
**n.** 内连接 *Inner join returns matching rows from both tables.*（内连接返回两个表中的匹配行。）*Inner join eliminates non-matching rows.*（内连接消除不匹配的行。）
▸ 搭配: inner join query | 反义: outer join
▸ 同义: equijoin | 反义: outer join
▸ 相关术语: join, outer join, cross join, match

### 203. outer join /ˌaʊtər ˈdʒɔɪn/
**n.** 外连接 *Outer join includes non-matching rows.*（外连接包括不匹配的行。）*Left outer join keeps all left table rows.*（左外连接保留所有左表行。）
▸ 搭配: left outer join / right outer join | 反义: inner join
▸ 同义: left join, right join | 反义: inner join
▸ 相关术语: join, inner join, left join, right join

### 204. aggregate /ˈæɡrɪɡət/
**n.** 聚合 *Aggregate functions compute summary statistics.*（聚合函数计算摘要统计。）*COUNT aggregate counts rows.*（COUNT 聚合计数行。）
▸ 搭配: aggregate function / aggregate query | 反义: —
▸ 同义: summary | 反义: detail
▸ 相关术语: SUM, COUNT, AVG, MAX, MIN

### 205. GROUP BY /ˌɡruːp ˈbaɪ/
**n.** GROUP BY 语句 *GROUP BY partitions rows into groups.*（GROUP BY 将行分区为组。）*GROUP BY enables group-level aggregation.*（GROUP BY 支持组级聚合。）
▸ 搭配: GROUP BY clause | 反义: —
▸ 同义: grouping | 反义: ungrouped
▸ 相关术语: aggregate, HAVING, partition, summary

### 206. ORDER BY /ˌɔːrdər ˈbaɪ/
**n.** ORDER BY 语句 *ORDER BY sorts results.*（ORDER BY 排序结果。）*ORDER BY uses ASC or DESC.*（ORDER BY 使用 ASC 或 DESC。）
▸ 搭配: ORDER BY clause | 反义: unordered
▸ 同义: sorting | 反义: unordered
▸ 相关术语: sort, ascending, descending, result set

### 207. WHERE /wer/
**n.** WHERE 语句 *WHERE clause filters rows.*（WHERE 子句过滤行。）*WHERE applies conditions to selection.*（WHERE 对选择应用条件。）
▸ 搭配: WHERE condition / WHERE clause | 反义: —
▸ 同义: filter | 反义: —
▸ 相关术语: SELECT, condition, filter, predicate

### 208. SELECT /sɪˈlekt/
**v.** 选择 *SELECT retrieves columns from table.*（SELECT 从表中检索列。）*SELECT is fundamental SQL operation.*（SELECT 是基本 SQL 操作。）
▸ 搭配: SELECT statement / SELECT query | 反义: —
▸ 同义: retrieve | 反义: —
▸ 相关术语: FROM, WHERE, JOIN, column

### 209. INSERT /ɪnˈsɜːrt/
**v.** 插入 *INSERT adds new rows to table.*（INSERT 向表添加新行。）*INSERT requires column values.*（INSERT 需要列值。）
▸ 搭配: INSERT statement / INSERT INTO | 反义: —
▸ 同义: add, append | 反义: DELETE
▸ 相关术语: VALUES, INTO, table, row

### 210. UPDATE /ʌpˈdeɪt/
**v.** 更新 *UPDATE modifies existing row data.*（UPDATE 修改现有行数据。）*UPDATE requires WHERE condition.*（UPDATE 需要 WHERE 条件。）
▸ 搭配: UPDATE statement / UPDATE clause | 反义: —
▸ 同义: modify, change | 反义: —
▸ 相关术语: SET, WHERE, table, row

### 211. DELETE /dɪˈliːt/
**v.** 删除 *DELETE removes rows from table.*（DELETE 从表中删除行。）*DELETE requires WHERE condition.*（DELETE 需要 WHERE 条件。）
▸ 搭配: DELETE statement | 反义: INSERT
▸ 同义: remove | 反义: INSERT
▸ 相关术语: WHERE, table, row, DROP

### 212. transaction /trænˈzækʃən/
**n.** 事务 *Transaction groups related operations.*（事务将相关操作分组。）*Transaction ensures consistency.*（事务确保一致性。）
▸ 搭配: database transaction / transaction processing | 反义: —
▸ 同义: atomic operation | 反义: —
▸ 相关术语: ACID, commit, rollback, atomicity

### 213. ACID /ˈæsɪd/
**n.** ACID 特性 *ACID ensures reliable transactions.*（ACID 确保可靠事务。）*ACID includes atomicity, consistency, isolation, durability.*（ACID 包括原子性、一致性、隔离性、持久性。）
▸ 搭配: ACID property / ACID compliance | 反义: BASE
▸ 同义: reliability, correctness | 反义: BASE
▸ 相关术语: atomicity, consistency, isolation, durability

### 214. atomicity /ˌætəˈmɪsəti/
**n.** 原子性 *Atomicity ensures "all or nothing" execution.*（原子性确保"全部或无"执行。）*Atomicity prevents partial updates.*（原子性防止部分更新。）
▸ 搭配: transaction atomicity | 反义: partial
▸ 同义: indivisibility | 反义: partial
▸ 相关术语: ACID, transaction, commit, rollback

### 215. consistency /kənˈsɪstənsi/
**n.** 一致性 *Consistency maintains data integrity.*（一致性维持数据完整性。）*Consistency ensures valid state transitions.*（一致性确保有效的状态转换。）
▸ 搭配: data consistency / consistency guarantee | 反义: inconsistency
▸ 同义: correctness | 反义: inconsistency
▸ 相关术语: ACID, integrity, constraint, valid state

### 216. isolation /ˌaɪsəˈleɪʃən/
**n.** 隔离性 *Isolation prevents interference between transactions.*（隔离性防止事务之间的干扰。）*Isolation levels control concurrency.*（隔离级别控制并发。）
▸ 搭配: isolation level / transaction isolation | 反义: interaction
▸ 同义: independence | 反义: interaction
▸ 相关术语: ACID, concurrency, serializable, lock

### 217. durability /ˌdjʊrəˈbɪləti/
**n.** 持久性 *Durability ensures committed data survives failures.*（持久性确保提交的数据在故障后存活。）*Durability uses permanent storage.*（持久性使用永久存储。）
▸ 搭配: data durability | 反义: loss
▸ 同义: persistence, permanence | 反义: volatility
▸ 相关术语: ACID, commit, storage, recovery

### 218. normalization /ˌnɔːrməlɪˈzeɪʃən/
**n.** 规范化 *Normalization reduces data redundancy.*（规范化减少数据冗余。）*Normalization uses normal forms.*（规范化使用范式。）
▸ 搭配: database normalization / normal form | 反义: denormalization
▸ 同义: standardization | 反义: denormalization
▸ 相关术语: 1NF, 2NF, 3NF, BCNF

### 219. denormalization /ˌdiːnɔːrməlɪˈzeɪʃən/
**n.** 反规范化 *Denormalization improves query performance.*（反规范化提高查询性能。）*Denormalization adds redundancy intentionally.*（反规范化有意添加冗余。）
▸ 搭配: denormalization strategy | 反义: normalization
▸ 同义: optimization | 反义: normalization
▸ 相关术语: normalization, performance, redundancy

### 220. 1NF /ˌwʌn ˈen ˈef/ (First Normal Form)
**n.** 第一范式 *1NF requires atomic values.*（第一范式需要原子值。）*1NF eliminates repeating groups.*（第一范式消除重复组。）
▸ 搭配: first normal form | 反义: unnormalized
▸ 同义: first form | 反义: —
▸ 相关术语: 2NF, 3NF, normalization, atomic

### 221. 2NF /ˌtuː ˈen ˈef/ (Second Normal Form)
**n.** 第二范式 *2NF requires 1NF plus no partial dependencies.*（第二范式需要第一范式加上无部分依赖。）*2NF uses full functional dependencies.*（第二范式使用完全函数依赖。）
▸ 搭配: second normal form | 反义: 1NF
▸ 同义: second form | 反义: 1NF
▸ 相关术语: 1NF, 3NF, functional dependency

### 222. 3NF /ˌθriː ˈen ˈef/ (Third Normal Form)
**n.** 第三范式 *3NF requires 2NF plus no transitive dependencies.*（第三范式需要第二范式加上无传递依赖。）*Most databases target 3NF.*（大多数数据库针对第三范式。）
▸ 搭配: third normal form | 反义: 2NF
▸ 同义: third form | 反义: 2NF
▸ 相关术语: 2NF, BCNF, transitive dependency

### 223. BCNF /ˌbiː siː ˈen ˈef/ (Boyce-Codd Normal Form)
**n.** 博伊斯-科德范式 *BCNF is stricter than 3NF.*（博伊斯-科德范式比第三范式更严格。）*BCNF requires every determinant be candidate key.*（博伊斯-科德范式要求每个决定子都是候选键。）
▸ 搭配: Boyce-Codd normal form | 反义: 3NF
▸ 同义: fifth normal form | 反义: 3NF
▸ 相关术语: 3NF, normalization, determinant, candidate key

### 224. relational /rɪˈleɪʃənəl/
**adj.** 关系的 *Relational model uses tables.*（关系模型使用表。）*Relational database follows relational algebra.*（关系数据库遵循关系代数。）
▸ 搭配: relational database / relational model | 反义: non-relational
▸ 同义: structured | 反义: non-relational
▸ 相关术语: table, schema, SQL, normalization

### 225. entity /ˈentɪti/
**n.** ① 实体 *Entity is object represented in database.*（实体是数据库中表示的对象。）② 实体 *Entity has attributes and relationships.*（实体有属性和关系。）
▸ 搭配: entity type / entity relationship | 反义: —
▸ 同义: object, instance | 反义: —
▸ 相关术语: attribute, relationship, ER diagram

### 226. attribute /ˈætrɪbjuːt/
**n.** 属性 *Attribute describes entity property.*（属性描述实体属性。）*Attributes map to table columns.*（属性映射到表列。）
▸ 搭配: entity attribute | 反义: —
▸ 同义: property, field | 反义: —
▸ 相关术语: entity, property, column, field

### 227. relationship /rɪˈleɪʃənʃɪp/
**n.** ① 关系 *Relationship connects entities.*（关系连接实体。）② 关系 *Relationships map via foreign keys.*（关系通过外键映射。）
▸ 搭配: entity relationship / one-to-many relationship | 反义: —
▸ 同义: association, connection | 反义: —
▸ 相关术语: entity, foreign key, cardinality, ER model

### 228. ER diagram /ˌiː ˈɑːr ˌdaɪæɡræm/ (Entity-Relationship)
**n.** ER 图 *ER diagram visualizes database structure.*（ER 图可视化数据库结构。）*ER diagram shows entities and relationships.*（ER 图显示实体和关系。）
▸ 搭配: ER model / ER diagram design | 反义: —
▸ 同义: entity diagram | 反义: —
▸ 相关术语: entity, relationship, attribute, cardinality

### 229. view /vjuː/
**n.** ① 视图 *View is virtual table from query.*（视图是查询的虚拟表。）② 视觉 *Views simplify complex queries.*（视图简化复杂查询。）
▸ 搭配: database view / view creation | 反义: table
▸ 同义: virtual table | 反义: table
▸ 相关术语: query, table, SELECT, definition

### 230. stored procedure /ˌstɔːrd prəˈsiːdʒər/
**n.** 存储过程 *Stored procedure groups SQL statements.*（存储过程组合 SQL 语句。）*Stored procedures execute on server.*（存储过程在服务器上执行。）
▸ 搭配: stored procedure call | 反义: —
▸ 同义: procedure, routine | 反义: —
▸ 相关术语: function, trigger, SQL, server-side

### 231. trigger /ˈtrɪɡər/
**n.** ① 触发器 *Trigger executes on specific events.*（触发器在特定事件上执行。）② 触发 *Triggers enforce constraints automatically.*（触发器自动强制约束。）
▸ 搭配: database trigger / trigger event | 反义: —
▸ 同义: event handler | 反义: —
▸ 相关术语: event, stored procedure, constraint, action

### 232. cursor /ˈkɜːrsər/
**n.** 游标 *Cursor iterates through result set.*（游标遍历结果集。）*Cursor maintains current position.*（游标维持当前位置。）
▸ 搭配: database cursor | 反义: —
▸ 同义: iterator, pointer | 反义: —
▸ 相关术语: result set, iteration, fetch, position

### 233. lock /lɑːk/
**n.** 锁 *Lock prevents concurrent access to data.*（锁防止对数据的并发访问。）*Locks ensure data consistency.*（锁确保数据一致性。）
▸ 搭配: database lock / row lock | 反义: unlock
▸ 同义: exclusive lock | 反义: unlock
▸ 相关术语: deadlock, synchronization, transaction, concurrency

### 234. concurrency control /kənˈkɜːrənsi kənˈtroʊl/
**n.** 并发控制 *Concurrency control manages simultaneous transactions.*（并发控制管理同时进行的事务。）*Concurrency control uses locking and timestamps.*（并发控制使用锁定和时间戳。）
▸ 搭配: concurrency control mechanism | 反义: sequential
▸ 同义: transaction coordination | 反义: sequential
▸ 相关术语: lock, transaction, isolation, timestamp

### 235. sharding /ˈʃɑːrdɪŋ/
**n.** 分片 *Sharding distributes data across servers.*（分片跨服务器分配数据。）*Sharding improves scalability.*（分片改进可扩展性。）
▸ 搭配: data sharding / shard key | 反义: centralized
▸ 同义: partitioning, distribution | 反义: centralized
▸ 相关术语: partition, horizontal, replication, scalability

### 236. replication /ˌrepləˈkeɪʃən/
**n.** 复制 *Replication copies data across servers.*（复制跨服务器复制数据。）*Replication improves availability.*（复制改进可用性。）
▸ 搭配: database replication | 反义: —
▸ 同义: duplication, mirroring | 反义: —
▸ 相关术语: backup, redundancy, failover, synchronization

### 237. partition /pɑːrˈtɪʃən/
**n.** ① 分区 *Partition divides table by criteria.*（分区按条件分割表。）② 分割 *Partitioning improves query performance.*（分区改进查询性能。）
▸ 搭配: table partition / partition key | 反义: —
▸ 同义: division | 反义: consolidation
▸ 相关术语: sharding, range, hash, list

### 238. CAP theorem /ˈkæp ˌθiːərəm/ (Consistency, Availability, Partition)
**n.** CAP 定理 *CAP theorem limits distributed system design.*（CAP 定理限制分布式系统设计。）*Systems can guarantee only two of three properties.*（系统只能保证三个属性中的两个。）
▸ 搭配: CAP theorem trade-off | 反义: —
▸ 同义: distributed computing theorem | 反义: —
▸ 相关术语: consistency, availability, partition tolerance

### 239. eventual consistency /ɪˈvenʃuəli kənˈsɪstənsi/
**n.** 最终一致性 *Eventual consistency accepts temporary inconsistency.*（最终一致性接受临时不一致。）*Eventual consistency improves availability.*（最终一致性改进可用性。）
▸ 搭配: eventual consistency model | 反义: strong consistency
▸ 同义: weak consistency | 反义: strong consistency
▸ 相关术语: CAP theorem, consistency, availability

---

## 计算机组成/体系结构 (60词)

### 240. CPU /ˌsiː piː ˈjuː/ (Central Processing Unit)
**n.** 中央处理器 *CPU executes instructions.*（中央处理器执行指令。）*Modern CPUs contain multiple cores.*（现代 CPU 包含多个核心。）
▸ 搭配: CPU core / CPU speed | 反义: peripheral
▸ 同义: processor, central processor | 反义: —
▸ 相关术语: ALU, register, clock, instruction

### 241. ALU /ˌeɪ el ˈjuː/ (Arithmetic Logic Unit)
**n.** 算术逻辑单元 *ALU performs arithmetic and logic operations.*（算术逻辑单元执行算术和逻辑操作。）*ALU outputs results to registers.*（算术逻辑单元将结果输出到寄存器。）
▸ 搭配: ALU operation | 反义: —
▸ 同义: operation unit | 反义: —
▸ 相关术语: CPU, register, arithmetic, logic

### 242. register /ˈredʒɪstər/
**n.** 寄存器 *Register stores data for immediate use.*（寄存器存储数据供立即使用。）*Register access is fastest.*（寄存器访问最快。）
▸ 搭配: CPU register / register allocation | 反义: memory
▸ 同义: storage | 反义: memory
▸ 相关术语: cache, memory, ALU, instruction

### 243. bus /bʌs/
**n.** ① 总线 *Bus interconnects CPU, memory, and I/O.*（总线互连 CPU、内存和 I/O。）② 线路 *Data bus transfers data.*（数据总线传输数据。）
▸ 搭配: system bus / data bus | 反义: —
▸ 同义: interconnect | 反义: —
▸ 相关术语: address bus, control bus, interconnect

### 244. clock /klɑːk/
**n.** ① 时钟 *Clock synchronizes CPU operations.*（时钟同步 CPU 操作。）② 计时 *Clock speed determines CPU frequency.*（时钟速度决定 CPU 频率。）
▸ 搭配: system clock / clock cycle | 反义: —
▸ 同义: oscillator | 反义: —
▸ 相关术语: cycle, frequency, synchronization

### 245. instruction set /ɪnˈstrʌkʃən ˌset/
**n.** 指令集 *Instruction set defines available operations.*（指令集定义可用的操作。）*ISA is instruction set architecture.*（ISA 是指令集体系结构。）
▸ 搭配: instruction set architecture / ISA | 反义: —
▸ 同义: ISA | 反义: —
▸ 相关术语: RISC, CISC, operation, CPU

### 246. RISC /rɪsk/ (Reduced Instruction Set Computer)
**n.** RISC 架构 *RISC uses simpler, uniform instructions.*（RISC 使用更简单、统一的指令。）*RISC emphasizes pipelining.*（RISC 强调管道化。）
▸ 搭配: RISC architecture | 反义: CISC
▸ 同义: load-store architecture | 反义: CISC
▸ 相关术语: CISC, instruction, pipelining, architecture

### 247. CISC /sɪsk/ (Complex Instruction Set Computer)
**n.** CISC 架构 *CISC uses complex, varied instructions.*（CISC 使用复杂、多样的指令。）*CISC supports high-level operations.*（CISC 支持高级操作。）
▸ 搭配: CISC architecture | 反义: RISC
▸ 同义: complex instruction set | 反义: RISC
▸ 相关术语: RISC, instruction, complex, x86

### 248. pipeline /ˈpaɪplaɪn/
**n.** 管道 *Pipeline overlaps execution stages.*（管道重叠执行阶段。）*Pipelining increases throughput.*（管道化增加吞吐量。）
▸ 搭配: instruction pipeline / pipeline stage | 反义: sequential
▸ 同义: instruction level parallelism | 反义: sequential
▸ 相关术语: fetch, decode, execute, stage

### 249. cache /kæʃ/
**n.** 缓存 *Cache stores frequently used data.*（缓存存储频繁使用的数据。）*L1 cache is fastest.*（L1 缓存最快。）
▸ 搭配: CPU cache / L1 cache | 反义: main memory
▸ 同义: fast memory | 反义: main memory
▸ 相关术语: L1, L2, L3, memory hierarchy

### 250. L1 /ˌel ˈwʌn/
**n.** L1 缓存 *L1 is fastest cache level.*（L1 是最快的缓存级别。）*L1 is closest to CPU.*（L1 离 CPU 最近。）
▸ 搭配: L1 cache | 反义: main memory
▸ 同义: primary cache | 反义: main memory
▸ 相关术语: L2, L3, cache hierarchy, memory

---

## 数学基础 (80词)

### 251. discrete mathematics /dɪˈskriːt ˌmæθəˈmætɪks/
**n.** 离散数学 *Discrete mathematics studies non-continuous structures.*（离散数学研究非连续结构。）*Discrete math foundation for computer science.*（离散数学是计算机科学的基础。）
▸ 搭配: discrete mathematics courses | 反义: continuous mathematics
▸ 同义: finite mathematics | 反义: continuous
▸ 相关术语: graph theory, combinatorics, logic

### 252. set theory /ˌset ˈθiːəri/
**n.** 集合论 *Set theory is foundation of mathematics.*（集合论是数学的基础。）*Sets group elements with common properties.*（集合将具有共同属性的元素分组。）
▸ 搭配: set theory basics | 反义: —
▸ 同义: mathematical sets | 反义: —
▸ 相关术语: element, subset, union, intersection

### 253. function /ˈfʌŋkʃən/
**n.** ① 函数 *Function maps input to output.*（函数将输入映射到输出。）② 函数 *Function is core concept in mathematics.*（函数是数学的核心概念。）
▸ 搭配: mathematical function / function mapping | 反义: —
▸ 同义: mapping, transformation | 反义: —
▸ 相关术语: domain, range, injection, surjection

### 254. relation /rɪˈleɪʃən/
**n.** ① 关系 *Relation connects elements.*（关系连接元素。）② 关系 *Binary relation pairs elements.*（二元关系配对元素。）
▸ 搭配: binary relation / equivalence relation | 反义: —
▸ 同义: correspondence | 反义: —
▸ 相关术语: function, binary, equivalence, transitive

### 255. bijection /baɪˈdʒekʃən/
**n.** 双射 *Bijection is both injective and surjective.*（双射既是单射又是满射。）*Bijection establishes one-to-one correspondence.*（双射建立一一对应。）
▸ 搭配: bijective function | 反义: —
▸ 同义: one-to-one correspondence | 反义: injection, surjection
▸ 相关术语: injection, surjection, mapping, correspondence

### 256. injection /ɪnˈdʒekʃən/
**n.** 单射 *Injection maps different elements to different outputs.*（单射将不同元素映射到不同的输出。）*Injection is one-to-one function.*（单射是一一对应函数。）
▸ 搭配: injective function | 反义: surjection
▸ 同义: one-to-one | 反义: surjection
▸ 相关术语: function, surjection, bijection, mapping

### 257. surjection /sɜːrˈdʒekʃən/
**n.** 满射 *Surjection maps onto entire codomain.*（满射映射到整个陪域。）*Surjection is onto function.*（满射是映射到函数。）
▸ 搭配: surjective function | 反义: injection
▸ 同义: onto | 反义: injection
▸ 相关术语: function, injection, bijection, codomain

### 258. cardinality /ˌkɑːrdɪˈnæləti/
**n.** 势 *Cardinality measures set size.*（势测量集合大小。）*Cardinality can be finite or infinite.*（势可以是有限或无限的。）
▸ 搭配: set cardinality | 反义: —
▸ 同义: size, magnitude | 反义: —
▸ 相关术语: finite, infinite, countable, uncountable

### 259. countable /ˈkaʊntəbl/
**adj.** 可数的 *Countable set has same cardinality as naturals.*（可数集具有与自然数相同的势。）*Integers are countable.*（整数是可数的。）
▸ 搭配: countable set / countable infinity | 反义: uncountable
▸ 同义: enumerable | 反义: uncountable
▸ 相关术语: cardinality, uncountable, infinity

### 260. uncountable /ʌnˈkaʊntəbl/
**adj.** 不可数的 *Uncountable set cannot be enumerated.*（不可数集不能被枚举。）*Real numbers are uncountable.*（实数是不可数的。）
▸ 搭配: uncountable set | 反义: countable
▸ 同义: non-enumerable | 反义: countable
▸ 相关术语: cardinality, countable, real numbers

### 261. graph theory /ˈɡræf ˌθiːəri/
**n.** 图论 *Graph theory studies networks.*（图论研究网络。）*Graphs represent relationships.*（图表示关系。）
▸ 搭配: graph theory application | 反义: —
▸ 同义: network theory | 反义: —
▸ 相关术语: vertex, edge, graph, network

### 262. combinatorics /ˌkɑːmbɪnəˈtɔːrɪks/
**n.** 组合数学 *Combinatorics counts arrangements.*（组合数学计数排列。）*Combinatorics studies finite structures.*（组合数学研究有限结构。）
▸ 搭配: combinatorics problem | 反义: —
▸ 同义: counting theory | 反义: —
▸ 相关术语: permutation, combination, counting

### 263. probability /ˌprɑːbəˈbɪləti/
**n.** 概率 *Probability measures likelihood.*（概率测量可能性。）*Probability ranges from 0 to 1.*（概率范围从 0 到 1。）
▸ 搭配: probability distribution / probability theory | 反义: certainty
▸ 同义: likelihood | 反义: certainty
▸ 相关术语: distribution, expected value, probability space

### 264. statistics /stəˈtɪstɪks/
**n.** 统计学 *Statistics analyzes data.*（统计学分析数据。）*Statistics describes variability.*（统计学描述变异性。）
▸ 搭配: statistics analysis | 反义: deterministic
▸ 同义: statistical analysis | 反义: deterministic
▸ 相关术语: distribution, variance, mean, probability

### 265. distribution /ˌdɪstrɪˈbjuːʃən/
**n.** 分布 *Distribution describes data spread.*（分布描述数据分散。）*Normal distribution is bell-shaped.*（正态分布是钟形的。）
▸ 搭配: probability distribution / normal distribution | 反义: concentrated
▸ 同义: spread | 反义: concentrated
▸ 相关术语: mean, variance, normal, skew

### 266. expected value /ɪkˈspektɪd ˈvæljuː/
**n.** 期望值 *Expected value is probability-weighted average.*（期望值是概率加权的平均值。）*Expected value predicts long-term outcome.*（期望值预测长期结果。）
▸ 搭配: expected value calculation | 反义: variance
▸ 同义: mean, expectation | 反义: variance
▸ 相关术语: variance, probability, distribution, average

### 267. variance /ˈveəriəns/
**n.** 方差 *Variance measures data spread around mean.*（方差测量数据围绕均值的分散。）*Variance indicates dispersion.*（方差指示分散度。）
▸ 搭配: variance calculation / standard deviation | 反义: —
▸ 同义: dispersion | 反义: —
▸ 相关术语: standard deviation, expected value, distribution

### 268. Bayes theorem /ˈbeɪz ˈθiːərəm/
**n.** 贝叶斯定理 *Bayes theorem relates conditional probabilities.*（贝叶斯定理关联条件概率。）*Bayes theorem enables probabilistic reasoning.*（贝叶斯定理启用概率推理。）
▸ 搭配: Bayes theorem application | 反义: —
▸ 同义: Bayesian probability | 反义: —
▸ 相关术语: conditional probability, probability, posterior

### 269. conditional probability /kənˈdɪʃənəl ˌprɑːbəˈbɪləti/
**n.** 条件概率 *Conditional probability P(A|B) is likelihood given B.*（条件概率 P(A|B) 是给定 B 的可能性。）*Conditional probability enables reasoning.*（条件概率启用推理。）
▸ 搭配: conditional probability formula | 反义: unconditional
▸ 同义: posterior probability | 反义: joint probability
▸ 相关术语: probability, Bayes theorem, joint probability

### 270. permutation /ˌpɜːrmjuːˈteɪʃən/
**n.** 排列 *Permutation counts ordered arrangements.*（排列计数有序排列。）*Permutation formula is n!/(n-k)!.*（排列公式是 n!/(n-k)!。）
▸ 搭配: permutation formula | 反义: combination
▸ 同义: arrangement | 反义: combination
▸ 相关术语: combination, factorial, arrangement

### 271. combination /ˌkɑːmbɪˈneɪʃən/
**n.** 组合 *Combination counts unordered selections.*（组合计数无序选择。）*Combination formula is C(n,k) = n!/(k!(n-k)!).*（组合公式是 C(n,k) = n!/(k!(n-k)!)。）
▸ 搭配: combination formula | 反义: permutation
▸ 同义: selection | 反义: permutation
▸ 相关术语: permutation, binomial, selection

### 272. binomial /baɪˈnoʊmiəl/
**n.** 二项式 *Binomial distribution has two outcomes.*（二项分布有两个结果。）*Binomial theorem expands (a+b)^n.*（二项式定理展开 (a+b)^n。）
▸ 搭配: binomial distribution / binomial theorem | 反义: —
▸ 同义: two outcomes | 反义: —
▸ 相关术语: distribution, theorem, Pascal's triangle

### 273. Poisson /ˈpwɑːsɔn/
**n.** 泊松 *Poisson distribution models rare events.*（泊松分布对稀有事件建模。）*Poisson approximates binomial.*（泊松近似二项式。）
▸ 搭配: Poisson distribution | 反义: —
▸ 同义: Poisson process | 反义: —
▸ 相关术语: distribution, rare events, probability

### 274. matrix /ˈmeɪtrɪks/
**n.** ① 矩阵 *Matrix is rectangular array of numbers.*（矩阵是矩形数字数组。）② 矩阵 *Matrices represent linear transformations.*（矩阵表示线性变换。）
▸ 搭配: matrix multiplication / transformation matrix | 反义: —
▸ 同义: array | 反义: —
▸ 相关术语: vector, linear algebra, determinant

### 275. vector /ˈvektər/
**n.** ① 向量 *Vector has magnitude and direction.*（向量具有大小和方向。）② 矢量 *Vectors support addition and scaling.*（向量支持加法和缩放。）
▸ 搭配: vector addition / vector space | 反义: scalar
▸ 同义: direction, magnitude | 反义: scalar
▸ 相关术语: matrix, dot product, linear algebra

### 276. linear algebra /ˌlɪniər ˈælɪdʒrə/
**n.** 线性代数 *Linear algebra studies vectors and matrices.*（线性代数研究向量和矩阵。）*Linear algebra is crucial for ML.*（线性代数对机器学习至关重要。）
▸ 搭配: linear algebra course | 反义: nonlinear
▸ 同义: vector algebra | 反义: nonlinear
▸ 相关术语: vector, matrix, eigenvalue, transformation

### 277. eigenvalue /ˈaɪɡənˌvæljuː/
**n.** 特征值 *Eigenvalue is scalar in equation Av=λv.*（特征值是方程 Av=λv 中的标量。）*Eigenvalues describe matrix behavior.*（特征值描述矩阵行为。）
▸ 搭配: eigenvalue decomposition | 反义: —
▸ 同义: characteristic value | 反义: —
▸ 相关术语: eigenvector, matrix, decomposition

### 278. eigenvector /ˈaɪɡənˌvektər/
**n.** 特征向量 *Eigenvector satisfies Av=λv equation.*（特征向量满足 Av=λv 方程。）*Eigenvectors indicate principal directions.*（特征向量指示主方向。）
▸ 搭配: eigenvector eigenvalue pair | 反义: —
▸ 同义: characteristic vector | 反义: —
▸ 相关术语: eigenvalue, matrix, transformation

### 279. determinant /dɪˈtɜːrmɪnənt/
**n.** 行列式 *Determinant measures matrix invertibility.*（行列式测量矩阵可逆性。）*Zero determinant indicates singularity.*（零行列式表示奇异性。）
▸ 搭配: determinant calculation | 反义: inverse
▸ 同义: measure | 反义: —
▸ 相关术语: matrix, inverse, singular, linear independence

### 280. transpose /trænˈspoʊz/
**v.** 转置 *Transpose swaps rows and columns.*（转置交换行和列。）*Transpose is denoted A^T.*（转置表示为 A^T。）
▸ 搭配: matrix transpose | 反义: —
▸ 同义: flip | 反义: —
▸ 相关术语: matrix, operation, rows, columns

### 281. inverse /ɪnˈvɜːrs/
**n.** ① 逆 *Inverse matrix satisfies AA^-1 = I.*（逆矩阵满足 AA^-1 = I。）② 反向 *Inverse only exists for non-singular matrices.*（逆仅对非奇异矩阵存在。）
▸ 搭配: matrix inverse / inverse operation | 反义: —
▸ 同义: reciprocal | 反义: —
▸ 相关术语: matrix, determinant, identity, singular

### 282. dot product /ˈdɑːt ˌprɒdʌkt/
**n.** 点积 *Dot product combines vectors into scalar.*（点积将向量组合成标量。）*Dot product measures vector alignment.*（点积测量向量对齐。）
▸ 搭配: dot product calculation | 反义: cross product
▸ 同义: inner product, scalar product | 反义: cross product
▸ 相关术语: vector, scalar, cross product, orthogonal

### 283. cross product /ˈkrɔːs ˌprɒdʌkt/
**n.** 叉积 *Cross product produces vector from two vectors.*（叉积从两个向量产生向量。）*Cross product is orthogonal to inputs.*（叉积与输入正交。）
▸ 搭配: cross product vector | 反义: dot product
▸ 同义: vector product | 反义: dot product
▸ 相关术语: vector, perpendicular, magnitude, direction

### 284. norm /nɔːrm/
**n.** ① 范数 *Norm measures vector magnitude.*（范数测量向量大小。）② 规范 *L2 norm is Euclidean distance.*（L2 范数是欧几里得距离。）
▸ 搭配: vector norm / L2 norm | 反义: —
▸ 同义: magnitude, length | 反义: —
▸ 相关术语: vector, magnitude, distance, metric

### 285. gradient /ˈɡreɪdiənt/
**n.** ① 梯度 *Gradient points direction of steepest increase.*（梯度指向最陡增长方向。）② 斜率 *Gradient is essential for optimization.*（梯度对优化至关重要。）
▸ 搭配: gradient vector / gradient descent | 反义: —
▸ 同义: slope | 反义: —
▸ 相关术语: derivative, optimization, descent, calculus

### 286. derivative /dɪˈrɪvətɪv/
**n.** ① 导数 *Derivative measures rate of change.*（导数测量变化率。）② 衍生物 *Partial derivative computes gradient.*（偏导数计算梯度。）
▸ 搭配: partial derivative | 反义: integral
▸ 同义: slope, rate of change | 反义: integral
▸ 相关术语: integral, calculus, gradient, optimization

### 287. integral /ˈɪntɪɡrəl/
**n.** ① 积分 *Integral sums infinitesimal parts.*（积分对无穷小部分求和。）② 整体 *Definite integral computes area under curve.*（定积分计算曲线下面积。）
▸ 搭配: definite integral / integral calculus | 反义: derivative
▸ 同义: antiderivative, sum | 反义: derivative
▸ 相关术语: derivative, calculus, area, antiderivative

### 288. differential equation /ˌdɪfəˈrenʃəl ɪˈkweɪʒən/
**n.** 微分方程 *Differential equation relates function to derivatives.*（微分方程将函数与导数关联。）*ODE has one independent variable.*（常微分方程有一个独立变量。）
▸ 搭配: differential equation solution | 反义: —
▸ 同义: ODE, PDE | 反义: —
▸ 相关术语: derivative, ordinary, partial, solution

### 289. optimization /ˌɑːptɪməˈzeɪʃən/
**n.** ① 优化 *Optimization finds best solution.*（优化找到最佳解。）② 最优化 *Optimization uses calculus and algorithms.*（优化使用微积分和算法。）
▸ 搭配: optimization problem / optimization algorithm | 反义: degradation
▸ 同义: maximization, minimization | 反义: degradation
▸ 相关术语: gradient descent, objective function, constraint

### 290. convex /ˈkɑːnveks/
**adj.** 凸的 *Convex function has unique global minimum.*（凸函数有唯一全局最小值。）*Convex optimization is efficient.*（凸优化是高效的。）
▸ 搭配: convex function / convex optimization | 反义: concave
▸ 同义: curved outward | 反义: concave
▸ 相关术语: concave, function, optimization, minimum

### 291. concave /ˈkɑːnkeɪv/
**adj.** 凹的 *Concave function curves inward.*（凹函数向内弯曲。）*Concave optimization is harder.*（凹优化更困难。）
▸ 搭配: concave function | 反义: convex
▸ 同义: curved inward | 反义: convex
▸ 相关术语: convex, function, curvature, optimization

### 292. modular arithmetic /ˈmɑːdʒulər əˈrɪθmətɪk/
**n.** 模运算 *Modular arithmetic operates on residues.*（模运算对残差进行操作。）*Modular arithmetic essential for cryptography.*（模运算对密码学至关重要。）
▸ 搭配: modular arithmetic operation | 反义: —
▸ 同义: modulo operation | 反义: —
▸ 相关术语: modulo, residue, cryptography, number theory

### 293. prime /praɪm/
**adj.** 素数 *Prime number has only 1 and itself as divisors.*（素数只有 1 和自己作为因子。）*Primes are fundamental in cryptography.*（素数在密码学中至关重要。）
▸ 搭配: prime number / prime factorization | 反义: composite
▸ 同义: prime factor | 反义: composite
▸ 相关术语: composite, factorization, divisor, cryptography

### 294. GCD /ˌdʒiː siː ˈdiː/ (Greatest Common Divisor)
**n.** 最大公约数 *GCD finds largest common factor.*（最大公约数找到最大公因子。）*GCD uses Euclidean algorithm.*（最大公约数使用欧几里得算法。）
▸ 搭配: GCD algorithm / GCD calculation | 反义: LCM
▸ 同义: greatest common factor | 反义: LCM
▸ 相关术语: LCM, divisor, Euclidean, algorithm

### 295. LCM /ˌel siː ˈem/ (Least Common Multiple)
**n.** 最小公倍数 *LCM finds smallest common multiple.*（最小公倍数找到最小公倍数。）*LCM relates to GCD.*（最小公倍数与最大公约数相关。）
▸ 搭配: LCM calculation | 反义: GCD
▸ 同义: least common multiple | 反义: GCD
▸ 相关术语: GCD, multiple, divisor, relationship

### 296. Euler /ˈɔɪlər/
**n.** 欧拉 *Euler's theorem applies in modular arithmetic.*（欧拉定理适用于模运算。）*Euler constant e ≈ 2.718.*（欧拉常数 e ≈ 2.718。）
▸ 搭配: Euler's theorem / Euler constant | 反义: —
▸ 同义: Leonhard Euler | 反义: —
▸ 相关术语: theorem, modular arithmetic, constant

### 297. Fibonacci /fɪˈbɑːnətʃi/
**n.** 斐波那契 *Fibonacci sequence is 0,1,1,2,3,5,...*（斐波那契数列是 0,1,1,2,3,5,...。）*Fibonacci appears in nature.*（斐波那契出现在自然中。）
▸ 搭配: Fibonacci sequence | 反义: —
▸ 同义: Fibonacci number | 反义: —
▸ 相关术语: recurrence, sequence, number

### 298. recurrence relation /rɪˈkɜːrəns rɪˈleɪʃən/
**n.** 递推关系 *Recurrence relation defines sequence recursively.*（递推关系递归地定义序列。）*Fibonacci is classic recurrence.*（斐波那契是经典递推。）
▸ 搭配: recurrence relation formula | 反义: closed form
▸ 同义: recurrence equation | 反义: closed form
▸ 相关术语: recursion, sequence, closed form, Fibonacci

### 299. L2 /ˌel ˈtuː/
**n.** L2 缓存 *L2 cache is second-level cache.*（L2 缓存是二级缓存。）*L2 is larger but slower than L1.*（L2 比 L1 更大但更慢。）
▸ 搭配: L2 cache | 反义: main memory
▸ 同义: secondary cache | 反义: main memory
▸ 相关术语: L1, L3, cache hierarchy, memory

### 300. L3 /ˌel ˈθriː/
**n.** L3 缓存 *L3 cache is shared among cores.*（L3 缓存在核心间共享。）*L3 is largest on-chip cache.*（L3 是最大的片上缓存。）
▸ 搭配: L3 cache | 反义: main memory
▸ 同义: tertiary cache | 反义: main memory
▸ 相关术语: L1, L2, cache hierarchy, memory

---

## 补充术语 (50词)

### 301. RAM /ˌɑːr ˈeɪ ˈem/ (Random Access Memory)
**n.** 随机存取存储器 *RAM provides fast temporary storage.*（RAM 提供快速临时存储。）*RAM loses data when powered off.*（RAM 在断电时失去数据。）
▸ 搭配: RAM memory / RAM speed | 反义: ROM
▸ 同义: main memory | 反义: ROM
▸ 相关术语: ROM, memory, storage, volatile

### 302. ROM /ˌɑːr oʊ ˈem/ (Read-Only Memory)
**n.** 只读存储器 *ROM stores firmware and boot code.*（ROM 存储固件和引导代码。）*ROM data persists after power loss.*（ROM 数据在断电后保持。）
▸ 搭配: ROM memory | 反义: RAM
▸ 同义: read-only | 反义: RAM
▸ 相关术语: RAM, memory, firmware, non-volatile

### 303. SRAM /ˌes ˈɑːr ˈeɪ ˈem/ (Static RAM)
**n.** 静态 RAM *SRAM uses transistors for storage.*（SRAM 使用晶体管存储。）*SRAM is faster than DRAM.*（SRAM 比 DRAM 更快。）
▸ 搭配: SRAM cache | 反义: DRAM
▸ 同义: static memory | 反义: DRAM
▸ 相关术语: DRAM, transistor, cache, memory

### 304. DRAM /ˈdiː ˌɑːr ˈeɪ ˈem/ (Dynamic RAM)
**n.** 动态 RAM *DRAM uses capacitors for storage.*（DRAM 使用电容器存储。）*DRAM requires periodic refresh.*（DRAM 需要定期刷新。）
▸ 搭配: DRAM memory | 反义: SRAM
▸ 同义: dynamic memory | 反义: SRAM
▸ 相关术语: SRAM, capacitor, memory, refresh

### 305. SSD /ˌes ˈes ˈdiː/ (Solid State Drive)
**n.** 固态驱动器 *SSD has no moving parts.*（SSD 没有活动部件。）*SSD is faster than HDD.*（SSD 比 HDD 更快。）
▸ 搭配: SSD storage / SSD drive | 反义: HDD
▸ 同义: solid state | 反义: HDD
▸ 相关术语: HDD, storage, disk, flash

### 306. HDD /ˌeɪtʃ ˈdiː ˈdiː/ (Hard Disk Drive)
**n.** 硬盘驱动器 *HDD uses rotating platters.*（HDD 使用旋转盘片。）*HDD has higher capacity but lower speed.*（HDD 容量更大但速度更慢。）
▸ 搭配: HDD storage | 反义: SSD
▸ 同义: hard disk | 反义: SSD
▸ 相关术语: SSD, platter, disk, mechanical

### 307. GPU /ˌdʒiː piː ˈjuː/ (Graphics Processing Unit)
**n.** 图形处理单元 *GPU specializes in parallel computation.*（GPU 专门进行并行计算。）*GPUs accelerate machine learning.*（GPU 加速机器学习。）
▸ 搭配: GPU memory / GPU acceleration | 反义: CPU
▸ 同义: graphics processor | 反义: CPU
▸ 相关术语: CPU, parallel, CUDA, compute

### 308. FPGA /ˌef ˈpiː ˈdʒiː ˈeɪ/ (Field-Programmable Gate Array)
**n.** 现场可编程门阵列 *FPGA provides reconfigurable hardware.*（FPGA 提供可重新配置的硬件。）*FPGA enables custom circuit design.*（FPGA 支持自定义电路设计。）
▸ 搭配: FPGA programming | 反义: fixed
▸ 同义: programmable logic | 反义: fixed hardware
▸ 相关术语: circuit, logic, programmable, hardware

### 309. ASIC /ˈeɪsɪk/ (Application-Specific Integrated Circuit)
**n.** 专用集成电路 *ASIC is designed for specific task.*（ASIC 为特定任务设计。）*ASIC offers high performance.*（ASIC 提供高性能。）
▸ 搭配: ASIC design / ASIC chip | 反义: FPGA
▸ 同义: custom chip | 反义: FPGA
▸ 相关术语: chip, circuit, specialized, hardware

### 310. bit /bɪt/
**n.** 位 *Bit is smallest data unit (0 or 1).*（位是最小的数据单位（0 或 1）。）*Bits form bytes.*（位组成字节。）
▸ 搭配: bit value / bit pattern | 反义: —
▸ 同义: binary digit | 反义: —
▸ 相关术语: byte, word, binary, data

### 311. byte /baɪt/
**n.** 字节 *Byte contains 8 bits.*（字节包含 8 位。）*Byte is standard storage unit.*（字节是标准存储单位。）
▸ 搭配: byte size / byte value | 反义: —
▸ 同义: octet | 反义: —
▸ 相关术语: bit, word, octet, kilobyte

### 312. word /wɜːrd/
**n.** ① 字 *Word is CPU's native data unit.*（字是 CPU 的本机数据单位。）② 词 *Word size determines addressing capability.*（字大小决定寻址能力。）
▸ 搭配: word size / 32-bit word | 反义: —
▸ 同义: machine word | 反义: —
▸ 相关术语: byte, bit, address, memory

### 313. address /əˈdres/
**n.** ① 地址 *Address identifies memory location.*（地址标识内存位置。）② 地址 *Virtual address translates to physical.*（虚拟地址转换为物理地址。）
▸ 搭配: memory address / virtual address | 反义: —
▸ 同义: location | 反义: —
▸ 相关术语: pointer, memory, physical, virtual

### 314. memory hierarchy /ˈmeməri ˈhaɪərɑːrki/
**n.** 存储体系 *Memory hierarchy balances speed and capacity.*（存储体系平衡速度和容量。）*Registers → Cache → RAM → Disk.*（寄存器 → 缓存 → RAM → 磁盘。）
▸ 搭配: memory hierarchy design | 反义: uniform
▸ 同义: memory organization | 反义: uniform memory
▸ 相关术语: register, cache, RAM, disk, speed

### 315. von Neumann /fɔn ˈnɔɪmən/
**n.** 冯·诺依曼 *Von Neumann architecture has unified memory.*（冯·诺依曼体系结构有统一的内存。）*Most computers follow Von Neumann model.*（大多数计算机遵循冯·诺依曼模型。）
▸ 搭配: von Neumann architecture | 反义: Harvard
▸ 同义: standard architecture | 反义: Harvard
▸ 相关术语: architecture, Harvard, computer model

### 316. Harvard /ˈhærvərd/
**n.** 哈佛 *Harvard architecture separates instruction and data memory.*（哈佛体系结构将指令和数据内存分离。）*Harvard enables parallel memory access.*（哈佛启用并行内存访问。）
▸ 搭配: Harvard architecture | 反义: von Neumann
▸ 同义: separate memory | 反义: unified
▸ 相关术语: architecture, instruction, data, memory

### 317. fetch-decode-execute /ˌfetʃ dɪˈkoʊd ɪɡˈzekjuːt/
**n.** 取指-译码-执行 *Fetch-decode-execute cycle is CPU fundamental.*（取指-译码-执行周期是 CPU 基础。）*Cycle repeats for each instruction.*（周期对每条指令重复。）
▸ 搭配: fetch-decode-execute cycle | 反义: —
▸ 同义: instruction cycle | 反义: —
▸ 相关术语: fetch, decode, execute, instruction

### 318. branch prediction /ˈbræntʃ prɪˈdɪkʃən/
**n.** 分支预测 *Branch prediction anticipates conditional branches.*（分支预测预期条件分支。）*Prediction speculates on branch outcome.*（预测推测分支结果。）
▸ 搭配: branch prediction algorithm | 反义: sequential
▸ 同义: speculative execution | 反义: sequential
▸ 相关术语: speculation, branch, conditional, performance

### 319. out-of-order execution /ˌaʊt əv ˈɔːrdər ɪɡˈzekjuːʃən/
**n.** 乱序执行 *Out-of-order execution improves performance.*（乱序执行改进性能。）*OoO reorders instructions for efficiency.*（乱序重新排序指令以提高效率。）
▸ 搭配: out-of-order processor | 反义: in-order
▸ 同义: speculative execution | 反义: in-order
▸ 相关术语: instruction reordering, performance, dependency

### 320. superscalar /ˌsuːpərˈskæler/
**adj.** 超标量 *Superscalar CPU executes multiple instructions per cycle.*（超标量 CPU 每周期执行多条指令。）*Superscalar improves instruction-level parallelism.*（超标量改进指令级并行。）
▸ 搭配: superscalar processor | 反义: scalar
▸ 同义: multiple-issue | 反义: scalar
▸ 相关术语: ILP, parallelism, instruction, execution

### 321. multicore /ˈmʌltiˌkɔːr/
**n.** 多核 *Multicore CPU contains multiple cores.*（多核 CPU 包含多个核心。）*Multicore enables true parallelism.*（多核支持真正的并行。）
▸ 搭配: multicore processor | 反义: single-core
▸ 同义: multi-processor | 反义: single-core
▸ 相关术语: core, parallelism, threading, performance

### 322. hyperthreading /ˈhaɪpərˌtredɪŋ/
**n.** 超线程 *Hyperthreading allows virtual cores.*（超线程允许虚拟核心。）*Hyperthreading shares resources between threads.*（超线程在线程间共享资源。）
▸ 搭配: hyperthreading technology | 反义: single-thread
▸ 同义: SMT (Simultaneous Multi-Threading) | 反义: single-thread
▸ 相关术语: threading, virtual core, CPU, parallelism

### 323. throughput /ˈθruːpʊt/
**n.** 吞吐量 *Throughput measures operations per unit time.*（吞吐量测量单位时间内的操作数。）*Throughput differs from latency.*（吞吐量与延迟不同。）
▸ 搭配: system throughput | 反义: latency
▸ 同义: bandwidth, capacity | 反义: latency
▸ 相关术语: latency, bandwidth, performance, speed

### 324. latency /ˈleɪtənsi/
**n.** ① 延迟 *Latency measures response time.*（延迟测量响应时间。）② 潜伏期 *Low latency is critical for responsiveness.*（低延迟对响应能力至关重要。）
▸ 搭配: latency time / low latency | 反义: throughput
▸ 同义: delay, response time | 反义: throughput
▸ 相关术语: throughput, bandwidth, delay, performance

### 325. bandwidth /ˈbændwɪdθ/
**n.** 带宽 *Bandwidth measures data transfer rate.*（带宽测量数据传输速率。）*High bandwidth enables fast transfer.*（高带宽支持快速传输。）
▸ 搭配: memory bandwidth / network bandwidth | 反义: —
▸ 同义: data rate, capacity | 反义: —
▸ 相关术语: throughput, latency, data rate, transfer

### 326. I/O /ˌaɪ ˈoʊ/ (Input/Output)
**n.** 输入/输出 *I/O transfers data to/from peripherals.*（输入/输出转移数据到/从外围设备。）*I/O operations are relatively slow.*（输入/输出操作相对较慢。）
▸ 搭配: I/O operation / I/O device | 反义: computation
▸ 同义: data transfer | 反义: computation
▸ 相关术语: device, peripheral, transfer, operation

### 327. DMA /ˌdiː em ˈeɪ/ (Direct Memory Access)
**n.** 直接内存访问 *DMA transfers data without CPU.*（DMA 不使用 CPU 传输数据。）*DMA improves I/O performance.*（DMA 改进 I/O 性能。）
▸ 搭配: DMA controller | 反义: CPU-mediated
▸ 同义: direct transfer | 反义: CPU-mediated
▸ 相关术语: memory, transfer, CPU, I/O

### 328. interrupt controller /ˌɪntəˈrʌpt kənˈtroʊlər/
**n.** 中断控制器 *Interrupt controller manages hardware interrupts.*（中断控制器管理硬件中断。）*Controller prioritizes interrupts.*（控制器优先级中断。）
▸ 搭配: interrupt controller unit | 反义: —
▸ 同义: interrupt management | 反义: —
▸ 相关术语: interrupt, priority, hardware, controller

### 329. motherboard /ˈmʌðərˌbɔːrd/
**n.** 主板 *Motherboard connects all components.*（主板连接所有组件。）*Motherboard routes data and power.*（主板路由数据和电源。）
▸ 搭配: motherboard design | 反义: —
▸ 同义: main board | 反义: —
▸ 相关术语: CPU, RAM, chipset, bus

### 330. chipset /ˈtʃɪpset/
**n.** 芯片组 *Chipset manages communication between components.*（芯片组管理组件间的通信。）*Chipset controls bus speeds.*（芯片组控制总线速度。）
▸ 搭配: motherboard chipset | 反义: —
▸ 同义: controller | 反义: —
▸ 相关术语: motherboard, CPU, memory, I/O

### 331. JSON /ˈdʒeɪsən/ (JavaScript Object Notation)
**n.** JSON 格式 *JSON is lightweight data format.*（JSON 是轻量级数据格式。）*JSON is human-readable.*（JSON 是人类可读的。）
▸ 搭配: JSON format / JSON file | 反义: XML
▸ 同义: data interchange | 反义: XML
▸ 相关术语: data format, parsing, key-value, serialization

### 332. API /ˌeɪ piː ˈaɪ/ (Application Programming Interface)
**n.** API 接口 *API defines interaction between components.*（API 定义组件间的交互。）*APIs enable software integration.*（API 启用软件集成。）
▸ 搭配: REST API / API endpoint | 反义: —
▸ 同义: interface | 反义: —
▸ 相关术语: interface, REST, endpoint, method

### 333. REST /rest/ (Representational State Transfer)
**n.** REST 架构 *REST uses HTTP verbs for operations.*（REST 使用 HTTP 动词进行操作。）*REST is stateless architecture.*（REST 是无状态架构。）
▸ 搭配: REST API | 反义: SOAP
▸ 同义: RESTful | 反义: SOAP
▸ 相关术语: HTTP, API, stateless, resource

### 334. middleware /ˈmɪdəlwer/
**n.** 中间件 *Middleware processes requests between client and server.*（中间件在客户端和服务器间处理请求。）*Middleware enables cross-cutting concerns.*（中间件启用横切关注点。）
▸ 搭配: middleware layer | 反义: —
▸ 同义: intermediary software | 反义: —
▸ 相关术语: architecture, layer, request, response

### 335. framework /ˈfreɪmwɜːrk/
**n.** 框架 *Framework provides structure for development.*（框架为开发提供结构。）*Frameworks reduce boilerplate code.*（框架减少样板代码。）
▸ 搭配: software framework / web framework | 反义: —
▸ 同义: library, platform | 反义: —
▸ 相关术语: library, development, architecture, platform

### 336. library /ˈlaɪbˌreri/
**n.** 库 *Library is collection of reusable code.*（库是可重用代码的集合。）*Libraries speed up development.*（库加快开发。）
▸ 搭配: software library / standard library | 反义: —
▸ 同义: collection, module | 反义: —
▸ 相关术语: module, package, function, reusable

### 337. module /ˈmɑːdjuːl/
**n.** ① 模块 *Module is self-contained unit.*（模块是独立的单元。）② 模块 *Modules promote code organization.*（模块促进代码组织。）
▸ 搭配: software module / module import | 反义: monolithic
▸ 同义: unit, component | 反义: monolithic
▸ 相关术语: package, namespace, import, component

### 338. package /ˈpækɪdʒ/
**n.** ① 包 *Package groups related modules.*（包将相关模块分组。）② 包 *Packages manage namespaces.*（包管理命名空间。）
▸ 搭配: software package / package manager | 反义: —
▸ 同义: bundle | 反义: —
▸ 相关术语: module, namespace, library, dependency

### 339. namespace /ˈneɪmspeɪs/
**n.** 命名空间 *Namespace prevents name conflicts.*（命名空间防止名称冲突。）*Namespace organizes code hierarchically.*（命名空间按层次组织代码。）
▸ 搭配: namespace declaration | 反义: global
▸ 同义: scope | 反义: global
▸ 相关术语: scope, class, module, qualified name

### 340. class /klæs/
**n.** ① 类 *Class is blueprint for objects.*（类是对象的蓝图。）② 类 *Classes support inheritance.*（类支持继承。）
▸ 搭配: class definition / class method | 反义: instance
▸ 同义: type, template | 反义: instance
▸ 相关术语: object, inheritance, method, attribute

### 341. object /ˈɑːbdʒekt/
**n.** ① 对象 *Object is instance of class.*（对象是类的实例。）② 物体 *Objects encapsulate data and behavior.*（对象封装数据和行为。）
▸ 搭配: object creation / object reference | 反义: class
▸ 同义: instance | 反义: class
▸ 相关术语: class, instance, method, attribute

### 342. inheritance /ɪnˈherɪtəns/
**n.** 继承 *Inheritance allows code reuse.*（继承允许代码重用。）*Inheritance creates hierarchies.*（继承创建层次结构。）
▸ 搭配: inheritance hierarchy / multiple inheritance | 反义: composition
▸ 同义: extension | 反义: composition
▸ 相关术语: class, subclass, superclass, polymorphism

### 343. polymorphism /ˌpɑːliˈmɔːrfɪzəm/
**n.** 多态 *Polymorphism enables different implementations.*（多态支持不同的实现。）*Polymorphism reduces coupling.*（多态减少耦合。）
▸ 搭配: polymorphic function / method overriding | 反义: monomorphic
▸ 同义: overloading, overriding | 反义: monomorphic
▸ 相关术语: inheritance, method, interface, subclass

### 344. encapsulation /ɪnˌkæpsjəˈleɪʃən/
**n.** 封装 *Encapsulation hides internal details.*（封装隐藏内部细节。）*Encapsulation protects invariants.*（封装保护不变量。）
▸ 搭配: data encapsulation | 反义: exposure
▸ 同义: information hiding | 反义: exposure
▸ 相关术语: hiding, access control, privacy, abstraction

### 345. abstraction /æbˈstræk
### 345. abstraction /æbˈstræk
**n.** 抽象 *Abstraction reduces complexity.*（抽象减少复杂性。）*Abstraction separates interface from implementation.*（抽象将接口与实现分离。）
▸ 搭配: abstraction layer / abstraction level | 反义: concrete
▸ 同义: simplification | 反义: concrete
▸ 相关术语: interface, implementation, encapsulation

### 346. interface /ˈɪntərfeɪs/
**n.** ① 接口 *Interface defines contract.*（接口定义契约。）② 交互 *Interfaces specify method signatures.*（接口指定方法签名。）
▸ 搭配: interface implementation / user interface | 反义: —
▸ 同义: contract, specification | 反义: —
▸ 相关术语: abstract, method, signature, implementation

### 347. method /ˈmeθəd/
**n.** ① 方法 *Method is function in class.*（方法是类中的函数。）② 方法 *Methods modify object state.*（方法修改对象状态。）
▸ 搭配: method call / method signature | 反义: —
▸ 同义: function, behavior | 反义: —
▸ 相关术语: function, behavior, parameter, return

### 348. attribute /ˈætrɪbjuːt/
**n.** 属性 *Attribute stores object state.*（属性存储对象状态。）*Attributes are data members.*（属性是数据成员。）
▸ 搭配: object attribute / attribute value | 反义: —
▸ 同义: property, field, member | 反义: —
▸ 相关术语: property, field, instance, variable

### 349. annotation /ˌænəˈteɪʃən/
**n.** ① 注解 *Annotation adds metadata to code.*（注解向代码添加元数据。）② 注释 *Annotations provide configuration.*（注解提供配置。）
▸ 搭配: code annotation / decorator | 反义: —
▸ 同义: decorator, metadata | 反义: —
▸ 相关术语: metadata, decorator, reflection

### 350. reflection /rɪˈflekʃən/
**n.** 反射 *Reflection inspects types at runtime.*（反射在运行时检查类型。）*Reflection enables dynamic behavior.*（反射启用动态行为。）
▸ 搭配: reflection API / runtime reflection | 反义: compile-time
▸ 同义: introspection | 反义: compile-time
▸ 相关术语: introspection, runtime, metadata, type

### 351. debugging /ˌdiːˈbʌɡɪŋ/
**n.** 调试 *Debugging identifies and fixes bugs.*（调试识别和修复错误。）*Debuggers trace execution.*（调试器追踪执行。）
▸ 搭配: debugging tool / debugging process | 反义: production
▸ 同义: troubleshooting | 反义: production
▸ 相关术语: bug, error, trace, breakpoint

### 352. profiling /ˈproʊfaɪlɪŋ/
**n.** 分析 *Profiling measures performance.*（分析测量性能。）*Profilers identify bottlenecks.*（分析器识别瓶颈。）
▸ 搭配: performance profiling | 反义: —
▸ 同义: performance analysis | 反义: —
▸ 相关术语: performance, optimization, bottleneck

### 353. refactoring /ˌriːˈfæktərɪŋ/
**n.** 重构 *Refactoring improves code structure.*（重构改进代码结构。）*Refactoring preserves functionality.*（重构保持功能。）
▸ 搭配: code refactoring | 反义: rewriting
▸ 同义: restructuring | 反义: rewriting
▸ 相关术语: code quality, improvement, functionality

### 354. version control /ˈvɜːrʒən kənˈtroʊl/
**n.** 版本控制 *Version control tracks code changes.*（版本控制跟踪代码更改。）*Git is popular version control system.*（Git 是流行的版本控制系统。）
▸ 搭配: version control system | 反义: —
▸ 同义: source control | 反义: —
▸ 相关术语: git, repository, commit, branch

### 355. repository /rɪˈpɑːzɪtɔːri/
**n.** 仓库 *Repository stores code and history.*（仓库存储代码和历史。）*Repositories enable collaboration.*（仓库启用协作。）
▸ 搭配: code repository / git repository | 反义: local
▸ 同义: codebase, archive | 反义: local
▸ 相关术语: version control, commit, branch, remote

### 356. commit /kəˈmɪt/
**n.** 提交 *Commit saves changes to repository.*（提交将更改保存到仓库。）*Commits create history.*（提交创建历史。）
▸ 搭配: git commit / commit message | 反义: draft
▸ 同义: save, checkpoint | 反义: draft
▸ 相关术语: version control, push, pull, history

### 357. branch /bræntʃ/
**n.** ① 分支 *Branch creates isolated development line.*（分支创建隔离的开发线。）② 分支 *Branches enable parallel work.*（分支启用并行工作。）
▸ 搭配: git branch / feature branch | 反义: master
▸ 同义: development line | 反义: master
▸ 相关术语: merge, main, development, version control

### 358. merge /mɜːrdʒ/
**v.** 合并 *Merge combines branches.*（合并结合分支。）*Merge resolves conflicts.*（合并解决冲突。）
▸ 搭配: merge branch / merge conflict | 反义: split
▸ 同义: combine, integration | 反义: split
▸ 相关术语: branch, conflict, integration, pull request

### 359. pull request /ˈpʊl rɪˈkwest/
**n.** 拉取请求 *Pull request proposes changes.*（拉取请求提议更改。）*PRs enable code review.*（PR 启用代码审查。）
▸ 搭配: pull request review | 反义: push request
▸ 同义: merge request | 反义: push
▸ 相关术语: review, code review, merge, collaboration

### 360. issue /ˈɪʃuː/
**n.** ① 问题 *Issue tracks bug or feature.*（问题跟踪错误或功能。）② 问题 *Issues organize project work.*（问题组织项目工作。）
▸ 搭配: bug issue / feature issue | 反义: —
▸ 同义: ticket | 反义: —
▸ 相关术语: bug, feature, tracking, project

### 361. documentation /ˌdɑːkjuːmenˈteɪʃən/
**n.** 文档 *Documentation explains functionality.*（文档解释功能。）*Good documentation improves usability.*（良好的文档改进可用性。）
▸ 搭配: code documentation / API documentation | 反义: —
▸ 同义: documentation | 反义: —
▸ 相关术语: README, comments, API, specification

### 362. README /ˌɑːr ˈiː ˈem ˈdiː/
**n.** README 文件 *README provides project overview.*（README 提供项目概述。）*README guides new users.*（README 指导新用户。）
▸ 搭配: README file | 反义: —
▸ 同义: introduction | 反义: —
▸ 相关术语: documentation, guide, setup

### 363. unit test /ˈjuːnɪt ˌtest/
**n.** 单元测试 *Unit tests verify individual functions.*（单元测试验证单个函数。）*Unit tests catch regressions.*（单元测试捕捉回归。）
▸ 搭配: unit testing | 反义: integration test
▸ 同义: component test | 反义: integration test
▸ 相关术语: testing, assertion, test case, coverage

### 364. integration test /ˌɪntɪˈɡreɪʃən ˌtest/
**n.** 集成测试 *Integration tests verify component interaction.*（集成测试验证组件交互。）*Integration tests catch interface issues.*（集成测试捕捉接口问题。）
▸ 搭配: integration testing | 反义: unit test
▸ 同义: system test | 反义: unit test
▸ 相关术语: testing, component, interaction, system

### 365. coverage /ˈkʌvərɪdʒ/
**n.** 覆盖率 *Coverage measures tested code.*（覆盖率测量测试的代码。）*High coverage improves reliability.*（高覆盖率改进可靠性。）
▸ 搭配: code coverage / test coverage | 反义: untested
▸ 同义: completeness | 反义: untested
▸ 相关术语: test, percentage, metric, quality

### 366. assertion /əˈsɜːrʃən/
**n.** 断言 *Assertion verifies expected condition.*（断言验证预期条件。）*Assertions detect logic errors.*（断言检测逻辑错误。）
▸ 搭配: assertion statement / assert | 反义: —
▸ 同义: check, verification | 反义: —
▸ 相关术语: testing, condition, error, verification

### 367. exception /ɪkˈsepʃən/
**n.** ① 异常 *Exception represents error condition.*（异常表示错误条件。）② 例外 *Exceptions interrupt normal flow.*（异常中断正常流程。）
▸ 搭配: exception handling / throw exception | 反义: normal
▸ 同义: error | 反义: normal
▸ 相关术语: throw, catch, error, handling

### 368. throw /θroʊ/
**v.** 抛出 *Throw creates exception.*（抛出创建异常。）*Throwing passes control to handler.*（抛出将控制传递给处理程序。）
▸ 搭配: throw exception | 反义: catch
▸ 同义: raise | 反义: catch
▸ 相关术语: exception, catch, error, handling

### 369. catch /kætʃ/
**v.** 捕获 *Catch handles exception.*（捕获处理异常。）*Catching prevents crash.*（捕获防止崩溃。）
▸ 搭配: catch block / catch exception | 反义: throw
▸ 同义: handle | 反义: throw
▸ 相关术语: exception, throw, handling, finally

### 370. finally /ˈfaɪnəli/
**adv.** 最后 *Finally block executes regardless.*（最后块无论如何都执行。）*Finally ensures cleanup.*（最后确保清理。）
▸ 搭配: finally block | 反义: —
▸ 同义: guaranteed execution | 反义: —
▸ 相关术语: exception, try, catch, cleanup

### 371. logging /ˈlɔːɡɪŋ/
**n.** 日志记录 *Logging records events.*（日志记录记录事件。）*Logs help diagnose issues.*（日志帮助诊断问题。）
▸ 搭配: log level / logging framework | 反义: —
▸ 同义: recording | 反义: —
▸ 相关术语: logger, level, debugging, event

### 372. logger /ˈlɔːɡər/
**n.** 记录器 *Logger outputs diagnostic messages.*（记录器输出诊断消息。）*Loggers can write to files.*（记录器可以写入文件。）
▸ 搭配: logger instance / logger output | 反义: —
▸ 同义: logging component | 反义: —
▸ 相关术语: logging, level, message, output

### 373. security /sɪˈkjʊrəti/
**n.** 安全性 *Security protects against threats.*（安全性防御威胁。）*Security is multi-layered.*（安全性是多层的。）
▸ 搭配: security measure / network security | 反义: vulnerability
▸ 同义: protection | 反义: vulnerability
▸ 相关术语: encryption, authentication, authorization

### 374. encryption /ɪnˈkrɪpʃən/
**n.** 加密 *Encryption protects data.*（加密保护数据。）*Encryption uses algorithms.*（加密使用算法。）
▸ 搭配: data encryption / encryption algorithm | 反义: decryption
▸ 同义: encoding | 反义: decryption
▸ 相关术语: decryption, algorithm, cipher, key

### 375. authentication /ɔːˌθentɪˈkeɪʃən/
**n.** 身份验证 *Authentication verifies identity.*（身份验证验证身份。）*Passwords enable authentication.*（密码启用身份验证。）
▸ 搭配: user authentication / two-factor authentication | 反义: unauthorized
▸ 同义: identity verification | 反义: unauthorized
▸ 相关术语: authorization, credential, login

### 376. authorization /ˌɔːθərɪˈzeɪʃən/
**n.** 授权 *Authorization grants permissions.*（授权授予权限。）*Authorization controls access.*（授权控制访问。）
▸ 搭配: access authorization | 反义: denial
▸ 同义: permission, access control | 反义: denial
▸ 相关术语: authentication, permission, access, role

### 377. deployment /dɪˈplɔɪmənt/
**n.** 部署 *Deployment releases application.*（部署发布应用。）*Deployment automation speeds release.*（部署自动化加快发布。）
▸ 搭配: cloud deployment / software deployment | 反义: local
▸ 同义: release, launch | 反义: local
▸ 相关术语: release, launch, production, CI/CD

### 378. continuous integration /kənˌtɪnjuəs ˌɪntɪˈɡreɪʃən/
**n.** 持续集成 *Continuous integration automates build.*（持续集成自动化构建。）*CI catches errors early.*（CI 早期捕捉错误。）
▸ 搭配: continuous integration pipeline | 反义: —
▸ 同义: CI | 反义: —
▸ 相关术语: continuous deployment, pipeline, build, test

### 379. continuous deployment /kənˌtɪnjuəs dɪˈplɔɪmənt/
**n.** 持续部署 *Continuous deployment automates release.*（持续部署自动化发布。）*CD enables rapid iteration.*（CD 启用快速迭代。）
▸ 搭配: continuous deployment pipeline | 反义: manual
▸ 同义: CD, automated release | 反义: manual
▸ 相关术语: continuous integration, pipeline, automation

### 380. pipeline /ˈpaɪplaɪn/
**n.** 管道 *Pipeline automates workflow stages.*（管道自动化工作流阶段。）*Pipelines reduce manual work.*（管道减少手工工作。）
▸ 搭配: CI/CD pipeline | 反义: manual
▸ 同义: workflow, automation | 反义: manual
▸ 相关术语: automation, workflow, CI/CD, stage

### 381. scalability /ˌskeɪləˈbɪləti/
**n.** 可扩展性 *Scalability measures growth capacity.*（可扩展性测量增长能力。）*Scalable systems handle load.*（可扩展系统处理负载。）
▸ 搭配: horizontal scalability / vertical scalability | 反义: fixed
▸ 同义: extensibility | 反义: fixed
▸ 相关术语: horizontal, vertical, load, performance

### 382. reliability /ˌriːliəˈbɪləti/
**n.** 可靠性 *Reliability measures uptime.*（可靠性测量正常运行时间。）*Reliable systems rarely fail.*（可靠的系统很少故障。）
▸ 搭配: system reliability / reliability testing | 反义: unreliable
▸ 同义: dependability | 反义: unreliable
▸ 相关术语: availability, fault tolerance, redundancy

### 383. availability /ˌæveɪləˈbɪləti/
**n.** 可用性 *Availability measures service uptime.*（可用性测量服务正常运行时间。）*High availability requires redundancy.*（高可用性需要冗余。）
▸ 搭配: high availability / system availability | 反义: unavailable
▸ 同义: uptime | 反义: unavailable
▸ 相关术语: redundancy, failover, SLA, uptime

### 384. maintainability /meɪnˌtenəˈbɪləti/
**n.** 可维护性 *Maintainability measures code updateability.*（可维护性测量代码可更新性。）*Maintainable code reduces costs.*（可维护的代码降低成本。）
▸ 搭配: code maintainability | 反义: unmaintainable
▸ 同义: updateability | 反义: unmaintainable
▸ 相关术语: readability, quality, refactoring

### 385. usability /ˌjuːzəˈbɪləti/
**n.** 可用性 *Usability measures user-friendliness.*（可用性测量用户友好性。）*Good usability improves adoption.*（良好的可用性改进采纳。）
▸ 搭配: user usability / interface usability | 反义: unusable
▸ 同义: user-friendliness | 反义: unusable
▸ 相关术语: UX, UI, accessibility, design

### 386. accessibility /ˌækˌsesəˈbɪləti/
**n.** 无障碍性 *Accessibility enables users with disabilities.*（无障碍性使残疾人用户受益。）*Accessibility improves overall design.*（无障碍性改进整体设计。）
▸ 搭配: web accessibility / design accessibility | 反义: inaccessible
▸ 同义: inclusivity | 反义: inaccessible
▸ 相关术语: usability, UX, inclusive design

### 387. performance /pərˈfɔːrməns/
**n.** ① 性能 *Performance measures system speed.*（性能测量系统速度。）② 执行 *Performance optimization reduces latency.*（性能优化减少延迟。）
▸ 搭配: performance testing / performance optimization | 反义: slow
▸ 同义: speed, efficiency | 反义: slow
▸ 相关术语: optimization, latency, throughput, speed

### 388. scalable /ˈskeɪləbl/
**adj.** 可扩展的 *Scalable systems grow with demand.*（可扩展系统随需求增长。）*Scalable architecture supports growth.*（可扩展架构支持增长。）
▸ 搭配: scalable solution | 反义: fixed
▸ 同义: expandable | 反义: fixed
▸ 相关术语: scalability, architecture, growth, horizontal

### 389. robust /roʊˈbʌst/
**adj.** 鲁棒的 *Robust code handles edge cases.*（鲁棒代码处理边界情况。）*Robust systems tolerate faults.*（鲁棒系统容忍故障。）
▸ 搭配: robust design / robust implementation | 反义: fragile
▸ 同义: strong, resilient | 反义: fragile
▸ 相关术语: error handling, resilience, fault tolerance

### 390. resilient /rɪˈzɪliənt/
**adj.** 有韧性的 *Resilient systems recover from failures.*（有韧性的系统从故障恢复。）*Resilience improves availability.*（韧性改进可用性。）
▸ 搭配: resilient architecture | 反义: fragile
▸ 同义: fault-tolerant | 反义: fragile
▸ 相关术语: fault tolerance, recovery, availability

### 391. consistency /kənˈsɪstənsi/
**n.** 一致性 *Consistency ensures data correctness.*（一致性确保数据正确性。）*Consistency prevents corruption.*（一致性防止损坏。）
▸ 搭配: data consistency / strong consistency | 反义: inconsistency
▸ 同义: integrity | 反义: inconsistency
▸ 相关术语: integrity, validation, correctness

### 392. coupling /ˈkʌplɪŋ/
**n.** 耦合 *Loose coupling improves flexibility.*（松耦合改进灵活性。）*High coupling creates dependencies.*（高耦合创建依赖。）
▸ 搭配: loose coupling / tight coupling | 反义: independence
▸ 同义: interdependence | 反义: independence
▸ 相关术语: cohesion, dependency, architecture

### 393. cohesion /koʊˈhiːʒən/
**n.** 内聚力 *High cohesion promotes clarity.*（高内聚力促进清晰度。）*Cohesion measures module relatedness.*（内聚力测量模块相关性。）
▸ 搭配: high cohesion | 反义: low cohesion
▸ 同义: unity | 反义: low cohesion
▸ 相关术语: coupling, module, design, quality

### 394. pattern /ˈpætərn/
**n.** ① 模式 *Design pattern solves common problems.*（设计模式解决常见问题。）② 模式 *Patterns enable code reuse.*（模式启用代码重用。）
▸ 搭配: design pattern / architecture pattern | 反义: —
▸ 同义: template, solution | 反义: —
▸ 相关术语: design, architecture, best practice

### 395. architecture /ˈɑːrkɪˌtektʃər/
**n.** 架构 *Architecture defines system structure.*（架构定义系统结构。）*Good architecture scales.*（良好的架构可扩展。）
▸ 搭配: software architecture / system architecture | 反义: —
▸ 同义: design | 反义: —
▸ 相关术语: design, pattern, component, layer

### 396. microservices /ˈmaɪkroʊˌsɜːrvɪsɪz/
**n.** 微服务 *Microservices decompose monoliths.*（微服务分解单体。）*Microservices enable independent scaling.*（微服务启用独立扩展。）
▸ 搭配: microservices architecture | 反义: monolith
▸ 同义: service-oriented | 反义: monolith
▸ 相关术语: monolith, service, architecture, scaling

### 397. monolith /ˈmɑːnəlɪθ/
**n.** 单体 *Monolith is single large application.*（单体是单个大型应用。）*Monoliths are harder to scale.*（单体更难扩展。）
▸ 搭配: monolithic architecture | 反义: microservices
▸ 同义: monolithic | 反义: microservices
▸ 相关术语: microservices, architecture, deployment

### 398. containerization /ˌkɑːnteɪnərɪˈzeɪʃən/
**n.** 容器化 *Containerization packages applications.*（容器化打包应用。）*Containers provide isolation.*（容器提供隔离。）
▸ 搭配: containerization technology | 反义: —
▸ 同义: containerization | 反义: —
▸ 相关术语: Docker, container, isolation, deployment

### 399. orchestration /ˌɔːrkɪˈstreɪʃən/
**n.** 编排 *Orchestration manages container deployment.*（编排管理容器部署。）*Orchestration automates scaling.*（编排自动化扩展。）
▸ 搭配: container orchestration | 反义: manual
▸ 同义: automation, management | 反义: manual
▸ 相关术语: Kubernetes, container, automation, deployment

### 400. compliance /kəmˈplaɪəns/
**n.** 合规性 *Compliance ensures regulation adherence.*（合规性确保法规遵守。）*Compliance protects users.*（合规性保护用户。）
▸ 搭配: regulatory compliance / GDPR compliance | 反义: violation
▸ 同义: adherence | 反义: violation
▸ 相关术语: regulation, standards, GDPR, privacy

### 401. GDPR /ˌdʒiː ˈdiː piː ˈɑːr/ (General Data Protection Regulation)
**n.** GDPR 条例 *GDPR protects personal data.*（GDPR 保护个人数据。）*GDPR applies to EU residents.*（GDPR 适用于欧盟居民。）
▸ 搭配: GDPR compliance | 反义: —
▸ 同义: data protection | 反义: —
▸ 相关术语: privacy, compliance, regulation, data

### 402. pipeline /ˈpaɪplaɪn/
**n.** 流水线 *Pipeline processes data through stages.*（流水线通过阶段处理数据。）*Pipelines parallelize operations.*（流水线并行化操作。）
▸ 搭配: data pipeline / processing pipeline | 反义: sequential
▸ 同义: workflow, stages | 反义: sequential
▸ 相关术语: stream, process, parallel, stage

### 403. stream /striːm/
**n.** ① 流 *Stream processes infinite data.*（流处理无限数据。）② 流 *Stream processing is event-driven.*（流处理是事件驱动的。）
▸ 搭配: data stream / stream processing | 反义: batch
▸ 同义: flow, sequence | 反义: batch
▸ 相关术语: processing, batch, real-time, event

### 404. batch /bætʃ/
**n.** 批 *Batch processing groups operations.*（批处理分组操作。）*Batch jobs run periodically.*（批作业定期运行。）
▸ 搭配: batch processing | 反义: stream
▸ 同义: group, lot | 反义: stream
▸ 相关术语: processing, stream, scheduled, job

### 405. queue /kjuː/
**n.** 队列 *Queue orders asynchronous work.*（队列按顺序异步工作。）*Queues decouple producers and consumers.*（队列解耦生产者和消费者。）
▸ 搭配: message queue / job queue | 反义: stack
▸ 同义: message buffer | 反义: stack
▸ 相关术语: producer, consumer, message, async

### 406. producer /prəˈduːsər/
**n.** 生产者 *Producer creates messages.*（生产者创建消息。）*Producers send to queues.*（生产者发送到队列。）
▸ 搭配: message producer | 反义: consumer
▸ 同义: sender | 反义: consumer
▸ 相关术语: consumer, message, queue, async

### 407. consumer /kənˈsuːmər/
**n.** 消费者 *Consumer processes messages.*（消费者处理消息。）*Consumers read from queues.*（消费者从队列读取。）
▸ 搭配: message consumer | 反义: producer
▸ 同义: receiver | 反义: producer
▸ 相关术语: producer, message, queue, processing

### 408. async /ˈeɪsɪŋk/ (Asynchronous)
**adj.** 异步的 *Async operations don't block.*（异步操作不阻塞。）*Async improves responsiveness.*（异步改进响应能力。）
▸ 搭配: asynchronous processing | 反义: synchronous
▸ 同义: non-blocking | 反义: synchronous
▸ 相关术语: asynchronous, blocking, event loop, callback

### 409. promise /ˈprɑːmɪs/
**n.** 承诺 *Promise represents future value.*（承诺表示未来的值。）*Promises enable async chaining.*（承诺启用异步链。）
▸ 搭配: JavaScript promise | 反义: callback
▸ 同义: future, deferred | 反义: callback
▸ 相关术语: async, await, callback, future

### 410. callback /ˈkɔːlbæk/
**n.** 回调 *Callback function executes later.*（回调函数稍后执行。）*Callbacks enable async operations.*（回调启用异步操作。）
▸ 搭配: callback function | 反义: —
▸ 同义: handler, listener | 反义: —
▸ 相关术语: async, event, function, listener

### 411. event /ɪˈvent/
**n.** ① 事件 *Event signals action or occurrence.*（事件信号操作或发生。）② 事件 *Event handlers respond to events.*（事件处理程序响应事件。）
▸ 搭配: event handler / event listener | 反义: —
▸ 同义: occurrence | 反义: —
▸ 相关术语: listener, handler, callback, event-driven

### 412. listener /ˈlɪsnər/
**n.** 监听器 *Listener watches for events.*（监听器监视事件。）*Listeners trigger handlers.*（监听器触发处理程序。）
▸ 搭配: event listener | 反义: —
▸ 同义: observer, watcher | 反义: —
▸ 相关术语: event, handler, observer, callback

### 413. observer /əbˈzɜːrvər/
**n.** 观察者 *Observer pattern decouples components.*（观察者模式解耦组件。）*Observers respond to state changes.*（观察者响应状态变化。）
▸ 搭配: observer pattern | 反义: —
▸ 同义: listener | 反义: —
▸ 相关术语: pattern, listener, notification, state

### 414. state /steɪt/
**n.** ① 状态 *State represents object condition.*（状态表示对象条件。）② 状态 *State changes trigger events.*（状态变化触发事件。）
▸ 搭配: state management / state machine | 反义: stateless
▸ 同义: condition, status | 反义: stateless
▸ 相关术语: stateful, stateless, management, machine

### 415. stateful /ˈsteɪtfl/
**adj.** 有状态的 *Stateful systems remember history.*（有状态的系统记住历史。）*Stateful servers maintain connection.*（有状态的服务器维持连接。）
▸ 搭配: stateful service | 反义: stateless
▸ 同义: stateful | 反义: stateless
▸ 相关术语: state, stateless, session

### 416. stateless /ˈsteɪtləs/
**adj.** 无状态的 *Stateless systems don't retain history.*（无状态的系统不保留历史。）*Stateless servers scale easily.*（无状态的服务器易于扩展。）
▸ 搭配: stateless service / stateless architecture | 反义: stateful
▸ 同义: stateless | 反义: stateful
▸ 相关术语: state, scalability, architecture

### 417. session /ˈseʃən/
**n.** 会话 *Session tracks user interaction.*（会话跟踪用户交互。）*Sessions maintain state.*（会话维持状态。）
▸ 搭配: user session / session management | 反义: stateless
▸ 同义: connection | 反义: stateless
▸ 相关术语: stateful, cookie, token, authentication

### 418. cookie /ˈkʊki/
**n.** ① 曲奇 *Cookie stores client data.*（曲奇存储客户端数据。）② 小甜点 *Cookies enable session tracking.*（曲奇启用会话跟踪。）
▸ 搭配: HTTP cookie / session cookie | 反义: —
▸ 同义: local storage | 反义: —
▸ 相关术语: session, token, authentication, HTTP

### 419. token /ˈtoʊkən/
**n.** ① 令牌 *Token represents authenticated user.*（令牌表示身份验证用户。）② 标记 *Tokens enable stateless auth.*（令牌启用无状态认证。）
▸ 搭配: authentication token / JWT token | 反义: —
▸ 同义: credential | 反义: —
▸ 相关术语: authentication, JWT, session, credential

### 420. JWT /ˌdʒeɪ ˈdʌbəljuː ˈtiː/ (JSON Web Token)
**n.** JWT 令牌 *JWT encodes claims.*（JWT 令牌编码声明。）*JWTs are stateless.*（JWT 是无状态的。）
▸ 搭配: JWT token / JWT authentication | 反义: session
▸ 同义: web token | 反义: session
▸ 相关术语: token, authentication, stateless, claim

### 421. claim /kleɪm/
**n.** 声明 *Claim is JWT assertion.*（声明是 JWT 断言。）*Claims contain user info.*（声明包含用户信息。）
▸ 搭配: JWT claim | 反义: —
▸ 同义: assertion, statement | 反义: —
▸ 相关术语: JWT, token, assertion

### 422. webhook /ˈwebhʊk/
**n.** 网络钩子 *Webhook calls endpoint on event.*（网络钩子在事件上调用端点。）*Webhooks enable real-time updates.*（网络钩子启用实时更新。）
▸ 搭配: webhook endpoint | 反义: polling
▸ 同义: callback, event push | 反义: polling
▸ 相关术语: event, callback, real-time, update

### 423. polling /ˈpoʊlɪŋ/
**n.** 轮询 *Polling checks status repeatedly.*（轮询反复检查状态。）*Polling is less efficient than webhooks.*（轮询的效率低于网络钩子。）
▸ 搭配: long polling | 反义: webhook
▸ 同义: checking | 反义: webhook
▸ 相关术语: webhook, update, interval, status

### 424. caching /ˈkæʃɪŋ/
**n.** 缓存 *Caching improves performance.*（缓存改进性能。）*Cache invalidation is complex.*（缓存失效很复杂。）
▸ 搭配: caching strategy / cache invalidation | 反义: refresh
▸ 同义: storage | 反义: refresh
▸ 相关术语: cache, performance, invalidation, TTL

### 425. invalidation /ˌɪnvəlɪˈdeɪʃən/
**n.** 失效 *Invalidation removes cached data.*（失效移除缓存数据。）*Invalidation prevents stale data.*（失效防止陈旧数据。）
▸ 搭配: cache invalidation | 反义: validation
▸ 同义: expiration | 反义: validation
▸ 相关术语: cache, TTL, expire, stale

### 426. TTL /ˌtiː ˈtiː ˈel/ (Time-To-Live)
**n.** TTL 时间 *TTL specifies cache duration.*（TTL 指定缓存持续时间。）*TTL expires data automatically.*（TTL 自动过期数据。）
▸ 搭配: TTL value / TTL expiration | 反义: infinite
▸ 同义: expiration time | 反义: infinite
▸ 相关术语: cache, expiration, duration, timeout

### 427. timeout /ˈtaɪmaʊt/
**n.** ① 超时 *Timeout limits operation duration.*（超时限制操作持续时间。）② 超时 *Timeouts prevent hanging.*（超时防止挂起。）
▸ 搭配: connection timeout | 反义: infinite
▸ 同义: deadline, limit | 反义: infinite
▸ 相关术语: limit, deadline, duration, exception

### 428. concurrence /kənˈkɜːrəns/
**n.** 并发性 *Concurrence handles simultaneous requests.*（并发性处理同时请求。）*Concurrence requires synchronization.*（并发性需要同步。）
▸ 搭配: concurrence handling | 反义: sequential
▸ 同义: simultaneity | 反义: sequential
▸ 相关术语: concurrent, parallel, synchronization

### 429. concurrent /kənˈkɜːrənt/
**adj.** 并发的 *Concurrent operations run together.*（并发操作一起运行。）*Concurrent access requires protection.*（并发访问需要保护。）
▸ 搭配: concurrent request / concurrent execution | 反义: sequential
▸ 同义: simultaneous | 反义: sequential
▸ 相关术语: concurrence, parallel, synchronization

### 430. parallel /ˈpærəlel/
**adj.** 并行的 *Parallel execution uses multiple processors.*（并行执行使用多个处理器。）*Parallelism improves performance.*（并行改进性能。）
▸ 搭配: parallel processing | 反义: sequential
▸ 同义: simultaneous | 反义: sequential
▸ 相关术语: parallelism, multicore, processor, speed

### 431. sequential /sɪˈkwenʃəl/
**adj.** 顺序的 *Sequential execution follows order.*（顺序执行遵循顺序。）*Sequential is opposite of parallel.*（顺序与并行相反。）
▸ 搭配: sequential processing | 反义: parallel
▸ 同义: ordered | 反义: parallel
▸ 相关术语: order, sequence, execution, sync

### 432. dependency /dɪˈpendənsi/
**n.** 依赖 *Dependency is reliance on code.*（依赖是对代码的依赖。）*Dependencies require management.*（依赖需要管理。）
▸ 搭配: dependency injection / dependency management | 反义: independence
▸ 同义: reliance | 反义: independence
▸ 相关术语: injection, management, coupling, module

### 433. injection /ɪnˈdʒekʃən/
**n.** 注入 *Injection provides dependencies.*（注入提供依赖。）*Injection reduces coupling.*（注入减少耦合。）
▸ 搭配: dependency injection | 反义: hardcoding
▸ 同义: providing, supply | 反义: hardcoding
▸ 相关术语: dependency, container, framework

### 434. container /kənˈteɪnər/
**n.** ① 容器 *Container manages dependencies.*（容器管理依赖。）② 容器 *IoC container instantiates objects.*（IoC 容器实例化对象。）
▸ 搭配: IoC container | 反义: manual
▸ 同义: registry | 反义: manual
▸ 相关术语: injection, IoC, instance, management

### 435. IoC /ˌaɪ oʊ ˈsiː/ (Inversion of Control)
**n.** IoC 原则 *IoC inverts control flow.*（IoC 反转控制流。）*IoC uses containers.*（IoC 使用容器。）
▸ 搭配: inversion of control principle | 反义: direct
▸ 同义: framework control | 反义: direct
▸ 相关术语: container, dependency injection, framework

### 436. singleton /ˈsɪŋɡəltən/
**n.** 单例 *Singleton ensures single instance.*（单例确保单个实例。）*Singletons are global objects.*（单例是全局对象。）
▸ 搭配: singleton pattern | 反义: multiple
▸ 同义: single instance | 反义: multiple
▸ 相关术语: pattern, instance, global, design

### 437. factory /ˈfæktəri/
**n.** 工厂 *Factory creates objects.*（工厂创建对象。）*Factories encapsulate creation.*（工厂封装创建。）
▸ 搭配: factory pattern / object factory | 反义: direct creation
▸ 同义: creator | 反义: direct creation
▸ 相关术语: pattern, creation, encapsulation

### 438. builder /ˈbɪldər/
**n.** 构建器 *Builder pattern constructs complex objects.*（构建器模式构造复杂对象。）*Builders simplify creation.*（构建器简化创建。）
▸ 搭配: builder pattern / fluent builder | 反义: direct
▸ 同义: creator | 反义: direct
▸ 相关术语: pattern, creation, fluent interface

### 439. adapter /əˈdæptər/
**n.** 适配器 *Adapter converts interface.*（适配器转换接口。）*Adapters enable compatibility.*（适配器启用兼容性。）
▸ 搭配: adapter pattern / interface adapter | 反义: incompatible
▸ 同义: converter | 反义: incompatible
▸ 相关术语: pattern, interface, conversion

### 440. decorator /ˈdekəreɪtər/
**n.** 装饰器 *Decorator adds behavior.*（装饰器添加行为。）*Decorators extend functionality.*（装饰器扩展功能。）
▸ 搭配: decorator pattern | 反义: removal
▸ 同义: enhancer | 反义: removal
▸ 相关术语: pattern, behavior, enhancement

### 441. facade /fəˈsɑːd/
**n.** 外观 *Facade provides unified interface.*（外观提供统一界面。）*Facade simplifies complex subsystems.*（外观简化复杂子系统。）
▸ 搭配: facade pattern | 反义: exposed
▸ 同义: interface, wrapper | 反义: exposed
▸ 相关术语: pattern, interface, simplification

### 442. strategy /ˈstrætədʒi/
**n.** 策略 *Strategy encapsulates algorithms.*（策略封装算法。）*Strategies enable algorithm swapping.*（策略启用算法交换。）
▸ 搭配: strategy pattern | 反义: hardcoded
▸ 同义: approach, plan | 反义: hardcoded
▸ 相关术语: pattern, algorithm, encapsulation

### 443. template /ˈtɪmpləт/
**n.** ① 模板 *Template defines structure.*（模板定义结构。）② 模板 *Template method pattern defines skeleton.*（模板方法模式定义骨架。）
▸ 搭配: template method | 反义: concrete
▸ 同义: skeleton, framework | 反义: concrete
▸ 相关术语: pattern, structure, method, skeleton

### 444. proxy /ˈprɑːksi/
**n.** 代理 *Proxy controls access.*（代理控制访问。）*Proxies add functionality.*（代理添加功能。）
▸ 搭配: proxy pattern / HTTP proxy | 反义: direct
▸ 同义: surrogate | 反义: direct
▸ 相关术语: pattern, control, access, surrogate

### 445. validation /ˌvæləˈdeɪʃən/
**n.** 验证 *Validation checks data correctness.*（验证检查数据正确性。）*Validation prevents errors.*（验证防止错误。）
▸ 搭配: input validation / data validation | 反义: bypass
▸ 同义: verification | 反义: bypass
▸ 相关术语: verification, correctness, constraint

### 446. sanitization /ˌsænɪtəˈzeɪʃən/
**n.** 净化 *Sanitization removes dangerous input.*（净化移除危险输入。）*Sanitization prevents injection attacks.*（净化防止注入攻击。）
▸ 搭配: input sanitization / SQL sanitization | 反义: raw
▸ 同义: cleansing | 反义: raw
▸ 相关术语: input, security, injection, attack

### 447. encoding /ɪnˈkoʊdɪŋ/
**n.** ① 编码 *Encoding converts data format.*（编码转换数据格式。）② 编码 *UTF-8 encoding standardizes strings.*（UTF-8 编码标准化字符串。）
▸ 搭配: character encoding / encoding format | 反义: decoding
▸ 同义: conversion | 反义: decoding
▸ 相关术语: decoding, format, UTF-8, character

### 448. decoding /ˌdiːˈkoʊdɪŋ/
**n.** 解码 *Decoding reverses encoding.*（解码反转编码。）*Decoding interprets data.*（解码解释数据。）
▸ 搭配: decoding process | 反义: encoding
▸ 同义: interpretation | 反义: encoding
▸ 相关术语: encoding, interpretation, format

### 449. compression /kəmˈpreʃən/
**n.** 压缩 *Compression reduces data size.*（压缩减少数据大小。）*Compression improves transmission.*（压缩改进传输。）
▸ 搭配: data compression | 反义: decompression
▸ 同义: reduction, squashing | 反义: decompression
▸ 相关术语: decompression, size, transmission

### 450. decompression /ˌdiːkəmˈpreʃən/
**n.** 解压 *Decompression restores original data.*（解压恢复原始数据。）*Decompression reverses compression.*（解压反转压缩。）
▸ 搭配: decompression algorithm | 反义: compression
▸ 同义: expansion | 反义: compression
▸ 相关术语: compression, restoration, algorithm

### 451. serialization /ˌseriəlɪˈzeɪʃən/
**n.** 序列化 *Serialization converts objects to bytes.*（序列化将对象转换为字节。）*Serialization enables storage.*（序列化启用存储。）
▸ 搭配: object serialization | 反义: deserialization
▸ 同义: marshaling | 反义: deserialization
▸ 相关术语: deserialization, object, bytes, format

### 452. deserialization /ˌdiːseriəlɪˈzeɪʃən/
**n.** 反序列化 *Deserialization reconstructs objects.*（反序列化重建对象。）*Deserialization reverses serialization.*（反序列化反转序列化。）
▸ 搭配: deserialization process | 反义: serialization
▸ 同义: unmarshaling | 反义: serialization
▸ 相关术语: serialization, object, reconstruction

### 453. marshaling /ˈmɑːrʃəlɪŋ/
**n.** 编排 *Marshaling arranges data format.*（编排排列数据格式。）*Marshaling prepares for transmission.*（编排为传输做准备。）
▸ 搭配: data marshaling | 反义: unmarshaling
▸ 同义: serialization | 反义: unmarshaling
▸ 相关术语: serialization, format, transmission

### 454. unmarshaling /ʌnˈmɑːrʃəlɪŋ/
**n.** 取消编排 *Unmarshaling extracts data.*（取消编排提取数据。）*Unmarshaling reverses marshaling.*（取消编排反转编排。）
▸ 搭配: data unmarshaling | 反义: marshaling
▸ 同义: deserialization | 反义: marshaling
▸ 相关术语: marshaling, extraction, format

### 455. pagination /ˌpædʒɪˈneɪʃən/
**n.** 分页 *Pagination splits results.*（分页分割结果。）*Pagination improves performance.*（分页改进性能。）
▸ 搭配: result pagination / page size | 反义: all at once
▸ 同义: paging, splitting | 反义: all at once
▸ 相关术语: page, size, offset, limit

### 456. sorting /ˈsɔːrtɪŋ/
**n.** 排序 *Sorting arranges order.*（排序排列顺序。）*Sorting uses algorithms.*（排序使用算法。）
▸ 搭配: result sorting / sort order | 反义: unsorted
▸ 同义: arranging, ordering | 反义: unsorted
▸ 相关术语: order, algorithm, comparison

### 457. filtering /ˈfɪltərɪŋ/
**n.** 过滤 *Filtering selects subset.*（过滤选择子集。）*Filtering removes unwanted data.*（过滤移除不需要的数据。）
▸ 搭配: data filtering | 反义: including all
▸ 同义: selecting, excluding | 反义: including all
▸ 相关术语: query, selection, WHERE, condition

### 458. mapping /ˈmæpɪŋ/
**n.** 映射 *Mapping converts between formats.*（映射在格式之间转换。）*Mapping relates entities.*（映射关联实体。）
▸ 搭配: object mapping / data mapping | 反义: unrelated
▸ 同义: transformation | 反义: unrelated
▸ 相关术语: transformation, conversion, relationship

### 459. transformation /ˌtrænsfərˈmeɪʃən/
**n.** 变换 *Transformation modifies data.*（变换修改数据。）*Transformations pipeline operations.*（变换通过管道操作。）
▸ 搭配: data transformation | 反义: identity
▸ 同义: conversion, modification | 反义: identity
▸ 相关术语: mapping, conversion, pipeline

### 460. aggregation /ˌæɡrɪˈɡeɪʃən/
**n.** 聚合 *Aggregation combines multiple values.*（聚合合并多个值。）*Aggregation computes summaries.*（聚合计算汇总。）
▸ 搭配: data aggregation | 反义: individual
▸ 同义: combining, summarization | 反义: individual
▸ 相关术语: summary, combination, operation

### 461. indexing /ˈɪndeksɪŋ/
**n.** 索引建立 *Indexing speeds retrieval.*（索引建立加速检索。）*Indexing creates lookup structures.*（索引建立创建查找结构。）
▸ 搭配: database indexing / full-text indexing | 反义: sequential scan
▸ 同义: creating index | 反义: sequential scan
▸ 相关术语: index, lookup, retrieval, search

### 462. search /sɜːrtʃ/
**n.** 搜索 *Search finds matching data.*（搜索查找匹配数据。）*Search uses indexing.*（搜索使用索引。）
▸ 搭配: full-text search / search engine | 反义: browse
▸ 同义: finding, query | 反义: browse
▸ 相关术语: query, index, retrieval, matching

### 463. ranking /ˈræŋkɪŋ/
**n.** 排名 *Ranking orders by relevance.*（排名按相关性排序。）*Ranking improves search results.*（排名改进搜索结果。）
▸ 搭配: search ranking / result ranking | 反义: random order
▸ 同义: ordering, scoring | 反义: random order
▸ 相关术语: relevance, scoring, order, search

### 464. scoring /ˈskɔːrɪŋ/
**n.** 评分 *Scoring assigns relevance.*（评分分配相关性。）*Scoring ranks results.*（评分排名结果。）
▸ 搭配: relevance scoring | 反义: equal weight
▸ 同义: rating, evaluation | 反义: equal weight
▸ 相关术语: ranking, relevance, evaluation, weight

### 465. weighting /ˈweɪtɪŋ/
**n.** 加权 *Weighting adjusts importance.*（加权调整重要性。）*Weighting affects calculations.*（加权影响计算。）
▸ 搭配: weighted average | 反义: equal weight
▸ 同义: emphasis, importance | 反义: equal weight
▸ 相关术语: weight, importance, calculation, factor

### 466. normalization /ˌnɔːrməlɪˈzeɪʃən/
**n.** 规范化 *Normalization standardizes data.*（规范化标准化数据。）*Normalization improves consistency.*（规范化改进一致性。）
▸ 搭配: data normalization | 反义: denormalization
▸ 同义: standardization | 反义: denormalization
▸ 相关术语: standard, consistency, scale

### 467. denormalization /ˌdiːnɔːrməlɪˈzeɪʃən/
**n.** 反规范化 *Denormalization optimizes queries.*（反规范化优化查询。）*Denormalization trades consistency.*（反规范化权衡一致性。）
▸ 搭配: denormalization strategy | 反义: normalization
▸ 同义: optimization | 反义: normalization
▸ 相关术语: optimization, normalization, performance

### 468. duplication /ˌdjuːplɪˈkeɪʃən/
**n.** 复制 *Duplication copies data.*（复制复制数据。）*Duplication reduces reads.*（复制减少读取。）
▸ 搭配: data duplication | 反义: elimination
▸ 同义: replication, copying | 反义: elimination
▸ 相关术语: replication, copy, redundancy

### 469. redundancy /rɪˈdʌndənsi/
**n.** 冗余 *Redundancy provides backup.*（冗余提供备份。）*Redundancy improves reliability.*（冗余改进可靠性。）
▸ 搭配: data redundancy / hardware redundancy | 反义: single point
▸ 同义: backup, duplicate | 反义: single point
▸ 相关术语: backup, duplication, resilience

### 470. failover /ˈfeɪloʊvər/
**n.** 故障转移 *Failover switches to backup.*（故障转移切换到备份。）*Failover ensures availability.*（故障转移确保可用性。）
▸ 搭配: automatic failover | 反义: single system
▸ 同义: switching, backup activation | 反义: single system
▸ 相关术语: backup, availability, redundancy, recovery

### 471. recovery /rɪˈkʌvəri/
**n.** 恢复 *Recovery restores service.*（恢复恢复服务。）*Recovery involves redundancy.*（恢复涉及冗余。）
▸ 搭配: disaster recovery | 反义: failure
▸ 同义: restoration, comeback | 反义: failure
▸ 相关术语: failover, redundancy, backup, availability

### 472. backup /ˈbækʌp/
**n.** ① 备份 *Backup copies important data.*（备份复制重要数据。）② 备用 *Backups enable recovery.*（备份启用恢复。）
▸ 搭配: data backup | 反义: loss
▸ 同义: copy, duplicate | 反义: loss
▸ 相关术语: recovery, redundancy, failover, protection

### 473. snapshot /ˈsnæpʃɑːt/
**n.** 快照 *Snapshot captures state.*（快照捕获状态。）*Snapshots enable point-in-time recovery.*（快照启用时间点恢复。）
▸ 搭配: system snapshot | 反义: continuous
▸ 同义: capture, checkpoint | 反义: continuous
▸ 相关术语: checkpoint, state, recovery, point-in-time

### 474. checkpoint /ˈtʃekpɔɪnt/
**n.** 检查点 *Checkpoint saves progress.*（检查点保存进度。）*Checkpoints enable resumption.*（检查点启用恢复。）
▸ 搭配: checkpoint recovery | 反义: start over
▸ 同义: savepoint, progress save | 反义: start over
▸ 相关术语: savepoint, progress, recovery, resumption

### 475. savepoint /ˈseɪvpɔɪnt/
**n.** 保存点 *Savepoint creates restore point.*（保存点创建恢复点。）*Savepoints enable rollback.*（保存点启用回滚。）
▸ 搭配: database savepoint | 反义: permanent
▸ 同义: checkpoint | 反义: permanent
▸ 相关术语: checkpoint, rollback, recovery, transaction

### 476. rollback /ˈroʊlbæk/
**n.** 回滚 *Rollback reverts changes.*（回滚还原更改。）*Rollback ensures consistency.*（回滚确保一致性。）
▸ 搭配: transaction rollback | 反义: commit
▸ 同义: revert, undo | 反义: commit
▸ 相关术语: transaction, commit, undo, reversal

### 477. revert /rɪˈvɜːrt/
**v.** 还原 *Revert returns to previous state.*（还原返回到先前的状态。）*Revert undoes changes.*（还原撤销更改。）
▸ 搭配: revert commit | 反义: apply
▸ 同义: undo, restore | 反义: apply
▸ 相关术语: undo, rollback, restore, version

### 478. undo /ʌnˈduː/
**v.** 撤销 *Undo reverses action.*（撤销反转操作。）*Undo enables error recovery.*（撤销启用错误恢复。）
▸ 搭配: undo action | 反义: redo
▸ 同义: revert, reverse | 反义: redo
▸ 相关术语: redo, revert, action, history

### 479. redo /ˌriːˈduː/
**v.** 重做 *Redo reapplies action.*（重做重新应用操作。）*Redo complements undo.*（重做补充撤销。）
▸ 搭配: redo action | 反义: undo
▸ 同义: reapply | 反义: undo
▸ 相关术语: undo, action, history, command

### 480. transaction /trænˈzækʃən/
**n.** 事务 *Transaction groups operations.*（事务将操作分组。）*Transactions ensure consistency.*（事务确保一致性。）
▸ 搭配: database transaction / ACID transaction | 反义: individual
▸ 同义: atomic operation | 反义: individual
▸ 相关术语: ACID, commit, rollback, atomicity

### 481. atomicity /ˌætəˈmɪsəti/
**n.** 原子性 *Atomicity ensures all or nothing.*（原子性确保全部或无。）*Atomicity prevents partial updates.*（原子性防止部分更新。）
▸ 搭配: transaction atomicity | 反义: partial
▸ 同义: indivisibility | 反义: partial
▸ 相关术语: ACID, transaction, consistency, all-or-nothing

### 482. consistency /kənˈsɪstənsi/
**n.** 一致性 *Consistency maintains data validity.*（一致性维持数据有效性。）*Consistency prevents corruption.*（一致性防止损坏。）
▸ 搭配: data consistency | 反义: inconsistency
▸ 同义: integrity, validity | 反义: inconsistency
▸ 相关术语: ACID, integrity, validity, correctness

### 483. isolation /ˌaɪsəˈleɪʃən/
**n.** 隔离 *Isolation prevents interference.*（隔离防止干扰。）*Isolation is ACID property.*（隔离是 ACID 属性。）
▸ 搭配: transaction isolation | 反义: interaction
▸ 同义: independence | 反义: interaction
▸ 相关术语: ACID, transaction, independence, concurrency

### 484. durability /ˌdʊrəˈbɪləti/
**n.** 持久性 *Durability persists data.*（持久性持久化数据。）*Durability survives failures.*（持久性在故障后存活。）
▸ 搭配: data durability | 反义: volatility
▸ 同义: persistence | 反义: volatility
▸ 相关术语: ACID, persistence, storage, permanent

### 485. persistence /pərˈsɪstəns/
**n.** 持久化 *Persistence saves data permanently.*（持久化永久保存数据。）*Persistence enables recovery.*（持久化启用恢复。）
▸ 搭配: data persistence | 反义: volatile
▸ 同义: permanence | 反义: volatile
▸ 相关术语: storage, durability, permanence, storage

### 486. volatility /vɑːˈlætɪləti/
**n.** 易失性 *Volatility loses data on power loss.*（易失性在断电时丢失数据。）*RAM is volatile memory.*（RAM 是易失性内存。）
▸ 搭配: volatile memory | 反义: non-volatile
▸ 同义: impermanence | 反义: non-volatile
▸ 相关术语: non-volatile, memory, persistence, temporary

### 487. non-volatile /ˌnɑːn ˈvɑːlətl/
**adj.** 非易失性 *Non-volatile memory persists.*（非易失性内存保持。）*SSD is non-volatile.*（SSD 是非易失性的。）
▸ 搭配: non-volatile memory | 反义: volatile
▸ 同义: persistent | 反义: volatile
▸ 相关术语: volatile, persistent, memory, storage

### 488. throughput /ˈθruːpʊt/
**n.** 吞吐量 *Throughput measures capacity.*（吞吐量测量容量。）*Throughput is operations/time.*（吞吐量是操作/时间。）
▸ 搭配: system throughput | 反义: latency
▸ 同义: bandwidth, capacity | 反义: latency
▸ 相关术语: latency, bandwidth, performance, capacity

### 489. latency /ˈleɪtənsi/
**n.** 延迟 *Latency measures response time.*（延迟测量响应时间。）*Low latency improves experience.*（低延迟改进体验。）
▸ 搭配: network latency | 反义: throughput
▸ 同义: delay, response time | 反义: throughput
▸ 相关术语: throughput, delay, response, time

### 490. bandwidth /ˈbændwɪdθ/
**n.** 带宽 *Bandwidth measures data rate.*（带宽测量数据速率。）*High bandwidth enables fast transfer.*（高带宽启用快速传输。）
▸ 搭配: network bandwidth | 反义: —
▸ 同义: data rate, capacity | 反义: —
▸ 相关术语: throughput, latency, speed, network

### 491. jitter /ˈdʒɪtər/
**n.** 抖动 *Jitter is latency variation.*（抖动是延迟变化。）*Jitter affects real-time apps.*（抖动影响实时应用。）
▸ 搭配: network jitter | 反义: stable
▸ 同义: variation, fluctuation | 反义: stable
▸ 相关术语: latency, variation, network, quality

### 492. quality /ˈkwɑːləti/
**n.** 质量 *Quality measures code excellence.*（质量测量代码卓越。）*Quality affects user experience.*（质量影响用户体验。）
▸ 搭配: code quality / quality assurance | 反义: defect
▸ 同义: excellence | 反义: defect
▸ 相关术语: assurance, metric, excellence, standard

### 493. assurance /əˈʃʊrəns/
**n.** 保证 *Assurance verifies quality.*（保证验证质量。）*QA catches defects.*（QA 捕捉缺陷。）
▸ 搭配: quality assurance | 反义: —
▸ 同义: verification, guarantee | 反义: —
▸ 相关术语: quality, verification, testing, guarantee

### 494. metric /ˈmetrɪk/
**n.** 指标 *Metric measures performance.*（指标测量性能。）*Metrics guide improvements.*（指标指导改进。）
▸ 搭配: performance metric | 反义: —
▸ 同义: measure, standard | 反义: —
▸ 相关术语: measure, performance, standard, KPI

### 495. benchmark /ˈbentʃmɑːrk/
**n.** 基准 *Benchmark compares performance.*（基准比较性能。）*Benchmarks measure progress.*（基准测量进度。）
▸ 搭配: performance benchmark | 反义: —
▸ 同义: standard, reference | 反义: —
▸ 相关术语: performance, metric, standard, comparison

### 496. compliance /kəmˈplaɪəns/
**n.** 合规 *Compliance ensures standards.*（合规确保标准。）*Compliance reduces risk.*（合规降低风险。）
▸ 搭配: regulatory compliance | 反义: violation
▸ 同义: adherence | 反义: violation
▸ 相关术语: regulation, standard, risk, adherence

### 497. audit /ˈɔːdɪt/
**n.** ① 审计 *Audit reviews compliance.*（审计审查合规。）② 审计 *Audits ensure accountability.*（审计确保问责。）
▸ 搭配: security audit | 反义: —
▸ 同义: review, inspection | 反义: —
▸ 相关术语: compliance, review, inspection, accountability

### 498. governance /ˈɡʌvərnəns/
**n.** 治理 *Governance defines policies.*（治理定义政策。）*Governance ensures control.*（治理确保控制。）
▸ 搭配: IT governance / data governance | 反义: chaos
▸ 同义: management, control | 反义: chaos
▸ 相关术语: policy, control, management, compliance

### 499. policy /ˈpɑːləsi/
**n.** 政策 *Policy defines rules.*（政策定义规则。）*Policies guide operations.*（政策指导操作。）
▸ 搭配: security policy / data policy | 反义: —
▸ 同义: rule, guideline | 反义: —
▸ 相关术语: rule, guideline, governance, standard

### 500. standard /ˈstændərd/
**n.** 标准 *Standard defines requirements.*（标准定义要求。）*Standards ensure consistency.*（标准确保一致性。）
▸ 搭配: industry standard / coding standard | 反义: custom
▸ 同义: specification, norm | 反义: custom
▸ 相关术语: specification, norm, requirement, consistency

---

**完成：500 词全覆盖**
**适用范围：计算机科学基础理论、数据结构、算法、操作系统、数据库、体系结构与数学基础**
