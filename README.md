<div align="center">
    <p align="center">
        <a href="https://github.com/cybersecurity-dev/awesome-c-programming-language">
          <img width="8%" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/C_logo.svg" />
        </a>
    </p>

# [Data Structures](https://wikipedia.org/wiki/Data_structure) in [C](https://wikipedia.org/wiki/C_(programming_language))
</div>

[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)]()
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)](https://www.reddit.com/r/datastructures/new/) 

<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefense"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

```mermaid
mindmap
  root((Data Structures))

    Linear
      Array
      Linked List
        Singly
        Doubly
        Circular
      Stack
      Queue
      Deque

    Trees
      Binary Tree
      BST
      AVL
      Red Black Tree
      Heap
      B Tree
      Trie
      Segment Tree

    Graphs
      Directed
      Undirected
      Weighted
      DAG

    Hash Structures
      Hash Table
      Hash Map
      Hash Set

    Advanced
      Fenwick Tree
      Suffix Tree
      Suffix Array
      Disjoint Set
      Skip List
```
## 📖 Contents
- [Data Structures](#data-structures)
- [My Awesome Lists](#my-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)

## Data Structures
* [List](https://wikipedia.org/wiki/List_(abstract_data_type))
* [Set](https://wikipedia.org/wiki/Set_(abstract_data_type))
* [Multiset](https://wikipedia.org/wiki/Multiset)
* [Map](https://wikipedia.org/wiki/Associative_array)
* [Multimap](https://wikipedia.org/wiki/Multimap)
* [Graph](https://wikipedia.org/wiki/Queue_(abstract_data_type))
* [Tree](https://wikipedia.org/wiki/Tree_(data_structure))
* [Stack](https://wikipedia.org/wiki/Stack_(abstract_data_type))
* [Queue](https://wikipedia.org/wiki/Queue_(abstract_data_type))
* [Priority queue](https://wikipedia.org/wiki/Priority_queue)
* [Double-ended queue](https://wikipedia.org/wiki/Double-ended_queue)
* [Double-ended priority queue](https://wikipedia.org/wiki/Double-ended_priority_queue)

```mermaid
flowchart TD

A[Requirements]

A --> B[Fast Search]
A --> C[Fast Insert/Delete]
A --> D[Ordered Data]
A --> E[Priority Access]
A --> F[Hierarchical Data]
A --> G[Graph Relations]

B --> B1["Hash Table O(1)"]
B --> B2["BST O(log n)"]

C --> C1["Linked List O(1)"]
C --> C2["BST O(log n)"]

D --> D1[BST]
D --> D2[B-Tree]

E --> E1[Heap]

F --> F1[Tree]

G --> G1[Graph]

style A fill:#2c3e50,color:#fff
style B fill:#3498db,color:#fff
style C fill:#1abc9c,color:#fff
style D fill:#f1c40f,color:#000
style E fill:#e67e22,color:#fff
style F fill:#2ecc71,color:#fff
style G fill:#e74c3c,color:#fff
```

---

| Data Structure | C Implementation |
|----|:----:|
|[List](https://wikipedia.org/wiki/List_(abstract_data_type))|[source](#)|
|[Set](https://wikipedia.org/wiki/Set_(abstract_data_type))|[source](#)|
|[Multiset](https://wikipedia.org/wiki/Multiset)|[source](#)|
|[Map](https://wikipedia.org/wiki/Associative_array)|[source](#)|
|[Multimap](https://wikipedia.org/wiki/Multimap)|[source](#)|
|[Graph](https://wikipedia.org/wiki/Queue_(abstract_data_type))|[source](#)|
|[Tree](https://wikipedia.org/wiki/Tree_(data_structure))|[source](#)|
|[Stack](https://wikipedia.org/wiki/Stack_(abstract_data_type))|[source](#)|
|[Queue](https://wikipedia.org/wiki/Queue_(abstract_data_type))|[source](#)|
|[Priority queue](https://wikipedia.org/wiki/Priority_queue)|[source](#)|
|[Double-ended queue](https://wikipedia.org/wiki/Double-ended_queue)|[source](#)|


```text
Need random access?            → Array
Need many inserts/deletes?     → Linked List
Need O(1) lookup?              → Hash Table
Need sorted data?              → AVL / Red-Black Tree
Need min/max repeatedly?       → Heap
Need prefix matching?          → Trie
Need hierarchical data?        → Tree
Need relationships/network?    → Graph
Need range sum/min/max query?  → Segment Tree / Fenwick Tree
Need disk/database indexing?   → B-Tree / B+Tree
```
##

### My Awesome Lists
You can access the my awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing
[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors
[Thanks goes to these contributors](https://github.com/cybersecurity-dev/data-structures-in-c/graphs/contributors)!

[🔼 Back to top](#data-structures-in-c)
