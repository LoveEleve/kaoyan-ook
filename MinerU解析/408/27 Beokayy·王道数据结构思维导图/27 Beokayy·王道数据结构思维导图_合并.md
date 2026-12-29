

---

<!-- 分块 01: p1-38 -->

![](images/p01_98eaff707c3f67004053626e52444518ae4a8934c7534bf34df2ff921cb48dbd.jpg)

![](images/p01_507741117c573eed84e81904f39ab61ad525b654997d2e98f487b5db81a58ae8.jpg)

![](images/p01_90c60393e6f4771b55cf25753c8588d31175751b169a80f3afa689852bdcfc1d.jpg)

## 2.3线性表的链式表示(中)

![](images/p01_eddbebec29f426935d6d1da17e6895b523127cd86b7eed8ab178f048f5321f25.jpg)

![](images/p01_955e36766096613274f4f1ab9b7852917a111b98a5dc6707cfeb35a5a59dd472.jpg)

![](images/p01_abb60560ff7aa9cde6dba2847704be4a7869dfe7f4f3fe3e5d1aeab4de64a6e1.jpg)

## 1.2算法和算法评价

![](images/p01_bf597511e288c48fea592c3b96b712af10493c5b3b44a5648fe621e5a5a74e58.jpg)

只允许在一端进行插入或删除操作的线性表 先进后出

在解答算法题时，若题干未做出限制，则可直接使用这些基本的操作函数

出栈操作:栈非空时,先取栈顶元素值,再将栈顶指针减1

![](images/p01_469c63c3c618b520a0ebd18cf3b499159c11f51e35d122f18d08ce8fdb7a5d78.jpg)

![](images/p01_a8f29d7386002f45a82dbda03006445cbe401ffe4478a14ebf19842bc20d4049.jpg)

![](images/p01_4e03a78c0d658ec0b72b2c643ef4fe8db63a50fe425af5e0affa0bb26376c2fa.jpg)

![](images/p01_9c1810941c31006c63fcd4c4807e66bc17ab79ace732989015248739b85ffe18.jpg)

![](images/p01_51be8e5de065afeac7f47425ed28d6cf43b76b589da607123551aedbe5868a4e.jpg)

![](images/p01_cd477299c8cf4a1d1438e61d98ec35de6fdd377972bb80e8cb76756c64d7acf4.jpg)

![](images/p01_5ad2415c82296ad2bfb225a078fa0bac4bbe75ce30a344a739d8e6e47b07369b.jpg)

![](images/p01_8cfdaf44dbbc7ba9e060eca3a20a0fe362228227090e43cf5d3b0b9546aed92b.jpg)

<table><tr><td colspan="2">5.1树的基本概念</td></tr><tr><td colspan="2"><img src="images/p01_15632c1c9b46d890f168e1344c61199b6a6311e2ae551315a822bdc4dc58be25.jpg"/></td></tr><tr><td rowspan="59">基本术语</td><td>示意图</td></tr><tr><td rowspan="26">考虑结点K K的祖先:根A到结点K的唯一路径上的任意结点</td></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr><td>树中的结点数等于所有结点的度数加1</td></tr><tr><td>高度为m的树中第i层上至多有  $m^{i-1}$  个结点(i大于等于1)</td></tr><tr><td>高度为h的m叉树至少有 h 个结点。</td></tr><tr><td>高度为h的m叉树至多有  $(m^h-1)/(m-1)$  个结点</td></tr><tr><td>高度为h、度为m的树至少有 h+m-1 个结点</td></tr><tr><td>具有n个结点的m叉树的最小高度为  $\lceil \log_m(n(m-1)+1) \rceil$ </td></tr><tr><td rowspan="25">m叉树——每个结点最多只能有m个孩子的树 任意结点的度 ≤ m(最多m个孩子)</td></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr><td></td></tr></table>

二叉树的定义：二叉树是另一种树形结构，其特点是每个结点至多只有两棵子树，并且二叉树的子树有左右之分，其次序不能任意颠倒

$$
\begin{array} { r l } & { \text { 5.2二叉树的概念 } } \\ &  \begin{array} { r l } & { \text { 二叉树的定义及其主要特性 } } \\ &  \begin{array} { r l } & { \text { 二叉树的定义及其主要特性 } } \\ & { \text { 二叉树的存储结构 } } \\ & { \end{array} } \\ &  \begin{array} { r l } & { \text { 二叉树的定义及其主要特性 } } \\ & { \text { 二叉树的定义及其主要特性 } } \\ & { \begin{array} { r l } & { \text { 二叉树与度为2的有序树的区别 } } \\ & { \text { 二叉树与度为2的有序树的区别 } } \\ & { \text { 二叉树与度为2的有序树的区别 } } \\ & { \text { 二叉树与度为2的有序树的区别 } } \\ & { \text { 二叉树与度为2的有序树的区别 } } \\ & { \text { 二叉树与度为2的有序树的区别 } } \end{array} } \\ & { \begin{array} { r l } & { \text { 度为2的树至少有3个结点，而二叉树可以为空 } } \\ & { \text { 度为2的有序树的孩子的左右次序是相对于另一孩子而言的，若某个结点只有一个孩子，则这个孩子就无须区分其左右次序 } } \\ & { \text { 孩子结点 } \quad \text { 度为2的有序树的孩子的左右次序是相对于另一孩子而言的，若某个结点只有一个孩子，则这个孩子就无须区分其左右次序 } } \\ & { \text { 二叉树无论其孩子数是否为2,均需确定其左右次序 } } \\ & { \text { 一棵高度为h,且含有 } \quad 2 ^ { h } - 1 \quad \text { 个结点的二叉树称为满二叉树 } } \\ & { \text { 对于编号为i的结点 } \quad \text { 双亲为 } \quad \lfloor i / 2 \rfloor } \\ & { \text { 完全二叉树 } } \\ & { \text { 完全二叉树 } } \\ & { \text { 完全二叉树 } } \\ & { \text { 完全二叉树 } } \\ & { \text { 完全二叉树 } } \\ & { \text { 完全二叉树 } } \\ & { \text { 完全二叉树 } } \\ & { \text { 完全二叉树 } } \end{array} } \\ &  \begin{array} { r l } & { \text { 满二叉树 } } \\ & { \text { 满二叉树 } } \\ & { \text { 满二叉树 } } \\ & { \text { 满二叉树 } } \\ & { \text { 满二叉树 } } \\ & { \text { 满二叉树 } } \\ & { \text { 满二叉树 } } \\ & { \text { 满二叉树 } } \\ & {\text { 完全二叉树 }} \\ & {\text { 完全二叉树 }} \\ & {\text { 完全二叉树 }} \\ & {\text { 完全二叉树 }} \\ & {\text { 完全二叉树 }} \\ & {\text { 完全二叉树 }} \\ & {\text { 完全二叉树 }} \\ & {\text { 完全二叉树 }} \\ & {\text { 完全二叉树 }} \\ & \left[ \begin{array}  l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l | n + 1 | n + 1 | n + 1 | n + 1 | n + 1 | n + 1 | n + 1 | n + 1 | n + 1 | n + 1 | n + 1 | n + 1 | n + 1 | n + 1 | n + 1 | n + 1 | n + 1 | n + 1 | n + 1 | n + 1 | n + 2 | n + 2 | n + 2 | n + 2 | n + 2 | n + 2 | n + 2 | n + 2 | n + 2 | n + 2 | n + 2 | n + 2 | n + 2 | n + 2 | n + 2 | n + 2 | n + 2 | n + 2 | n + 2 | n + 2 | n + 3 | n + 3 | n + 3 | n + 3 | n + 3 | n + 3 | n + 3 | n + 3 | n + 3 | n + 3 | n + 3 | n + 3 | n + 3 | n + 3 | n + 3 | n + 3 | n + 3 | n + 3 | n + 3 | n + 3 | n + 4 | n + 4 | n + 4 | n + 4 | n + 4 | n + 4 | n + 4 | n + 4 | n + 4 | n + 4 | n + 4 | n + 4 | n + 4 | n + 4 | n + 4 | n + 4 | n + 4 | n + 4 | n + 4 | n + 5 | n + 5 | n + 5 | n + 5 | n + 5 | n + 5 | n + 5 | n + 5 | n + 5 | n + 5 | n + 5 | n + 5 | n + 5 | n + 5 | n + 5 | n + 5 | n + 5 | n + 5 | n + 6 | n + 6 | n + 6 | n + 6 | n + 6 | n + 6 | n + 6 | n + 6 | n + 6 | n + 6 | n + 6 | n + 6 | n + 6 | n + 6 | n + 6 | n + 6 | n + 6 | n + 7 | n + 7 | n + 7 | n + 7 | n + 7 | n + 7 | n + 7 | n + 7 | n + 7 | n + 7 | n + 7 | n + 7 | n + 7 | n + 8 | n + 8 | n + 8 | n + 8 | n + 8 | n + 8 | n + 8 | n + 8 | n + 8 | n + 8 | n + 8 | n + 8 | n + 8 | n + 8 | n + 9 | n + 9 | n + 9 | n + 9 | n + 9 | n + 9 | n + 9 | n + 9 | n + 9 | n + 9 | n + 9 | n + 9 | n + 9 |
| &  \begin{array} { r l } & { \text { 多为2的树至少有3个结点，而二叉树可以为空 } } \\ & { \text { 孩子结点 } } \\ & { \text { 孩子结点 } } \\ & { \text { 孩子结点 } } \\ & { \text { 孩子结点 } } \\ & { \text { 孩子结点 } } \\ & { \text { 孩子结点 } } \\ & { \text { 孩子结点 } } \\ & { \text { 孩子结点 } } \\ & { \text { 全二叉树 } } \\ & { \text { 全二叉树 } } \\ & { \text { 全二叉树 } } \\ & { \text { 全二叉树 } } \\ & { \text { 全二叉树 } } \\ & { \text { 全二叉树 } } \\ & { \text { 全二叉树 } } \\ & { \text { 全二叉树 } } \\ &  \text  完全二叉树上个结点的双侧线长度小于0.5m时，当只有每个节点都与高度为0.5m时，当只有每个节点都与高度为0.5m时，当只有每个节点都与高度为0.5m时，当只有每个节点都与高度为0.5m时，当只有每个节点都与高度为0.5m时，当只有每个节点都与高度为0.5m时，当只有每个节点都与高度为0.5m时，当只有每个节点都与高度为0 .5m时，当只有每个节点都与高度为0 .5m时，当只有每个节点都与高度为0 .5m时，当只有每个节点都与高度为0 .5m时，当只有每个节点都与高度为0 .5m时，当只有每个节点都与高度为0 .5m时，当只有每个节点都与高度为0 .5m时，当只有每个节点都与高度为0 .5 m时，当只有每个节点都与高度为0 .5m时，当只有每个节点都与高度为0 .5m时，当只有每个节点都与高度为0 .5m时，当只有每个节点都与高度为0 .5m时，当只有每个节点都与高度为0 .5m时，当只有每个节点都与高度为0 .5m时，当只有每个节点都与高度为0 .5m时；< nl>
< fcel>$ \begin{array}  r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r l r.lr i a t i o u s t e d i s t e d i s t e d i s t e d i s t e d i s t e d i s t e d i s t e d i s t e d i s t e d i s t e d i s t e d i s t e d i s t e d i s t e d i s t e d i s t e d i s t e d i s t e d i s t e d i s t e d j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j , j ) ; ( x ) = ( x ) ^ - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i- k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _ { i - k _ { i - k _ { i - k _ { i - k _ { i - k _ { i}}}}}} \\ & \textbf [ p t a c ] ^ [ p t a c ] ^ [ p t a c ] ^ [ p t a c ] ^ [ p t a c ] ^ [ p t a c ] ^ [ p t a c ] ^ [ p t a c ] ^ [ p t a c ] ^ [ p t a c ] ^ [ p t a c ] ^ [ p t a c ] ^ [ p t a c ] ^ [ p t a c ] ^ [ p t a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u ac ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ] ^ [ q u a c ]   ( x ) = ( x ) ^ - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _  i - k _ { i - k _ { i - k _ { i -k _ {-} /} /} /} / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / / /   ( x ) = ( x ) ^ {- k _ {\mathrm{一}} - k _ {\mathrm{一}}}, \\ & \textbf [ p t a c ] ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ [ p f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w w v o g h e y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y y yy    ( x ) = ( x ) ^ {- k _ {\mathrm{一}}}, \\ & \textbf [ p t a c ] ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]}   ( x ) = ( x ) ^ {- k _ {\mathrm{一}}}, \\ & {\textbf [ p t a c ] ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]} ^ {[ p t a c ]}   ( x ) = ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) ^ {- k _ {\mathrm{一}}},   (x ) = ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) = ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) = ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) = ( x ) ^ {- k _ {\mathrm{一}}},   ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x )= ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x ) = ( x )=\( (\mathbb{R})^{\mathbb{R}}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}(x)\\= (\mathbb{R})^{\mathbb{R}}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\mathbb{R}\end{array} }
$$

![](images/p01_6d4fe74e9fde07344cdfb3813bc2f5c01a2a91d9997d9b677aa00c741e38184b.jpg)

## 5.4树、森林

将每个结点的孩子结点都用单链表链接起来形成一个线性结构,此时n个结点就有n个孩子链表（叶子结点的孩子链表为空表）

![](images/p01_c0fed0996d7d7206d5b8224b9d8f2ac838d05099e01afc3f7a324e8e875c6401.jpg)

先序遍历森林

先序遍历第一棵树中根结点的子树森林

中序遍历森林中第一棵树的根结点的子树森林

3）Initial(S)：将集合S中的每个元素都初始化为只有一个单元素的子集合

用树（森林）的双亲表示作为并查集的存储结构,每个子集合以一棵树表示

<table><tr><td>树</td><td>森林</td><td>二叉树</td></tr><tr><td>先根遍历</td><td>先序遍历</td><td>先序遍历</td></tr><tr><td>后根遍历</td><td>中序遍历</td><td>中序遍历</td></tr></table>

![](images/p01_637a833928a5ea59d03776917230b0568bab7d3a631c753c2e6fe9edb9f5a623.jpg)

![](images/p01_80011ac7bee6ea4548ec46f51705e2d307877f98b4a4f465f5522dc52310c3c8.jpg)

![](images/p01_987f6fd0397ccd245077a7982d08432b8ddc6a001b1160bd171b6074dd54bd46.jpg)

<table><tr><td rowspan="38">6.1图的基本概念</td><td rowspan="38">图的定义</td><td colspan="2">V={v1,v2,···,vn}则用|V|表示图G中顶点的个数也称图G的阶 E={(u,v) | u∈V, v∈V} 用|E|表示图G中边的条数</td></tr><tr><td colspan="2">注意:线性表可以是空表,树可以是空树,但图不可以是空图</td></tr><tr><td rowspan="36">图的一些基本概念及术语</td><td>有向图 若E是有向边(也称弧)的有限集合时,则图G为有向图。</td></tr><tr><td>弧是顶点的有序对,记为&lt;v,w&gt;,其中v,w是顶点,v称为弧尾,w称为弧头,&lt;v,w&gt;称为从顶点v到顶点w的弧,也称v邻接到w,或w邻接自v</td></tr><tr><td>无向图 若E是无向边(简称边)的有限集合时,则图G为无向图</td></tr><tr><td>边是顶点的无序对,记为(v,w)或(w,v),因为(v,w)=(w,v),其中v,w是顶点</td></tr><tr><td>可以说顶点w和顶点v互为邻接点。边(v,w)依附于顶点w和v,或者说边(v,w)和顶点y,w相关联</td></tr><tr><td>不存在重复边</td></tr><tr><td>不存在顶点到自身的边,则称图G为简单图</td></tr><tr><td>多重图 若图G中某两个结点之间的边数多于一条,又允许顶点通过同一条边和自己关联,则G为多重图</td></tr><tr><td>完全图(也称简单完全图) 对于无向图|E|的取值范围是0到n(n-1)/2,有n(n-1)2条边的无向图称为完全图,在完全图中任意两个顶点之间都存在边</td></tr><tr><td>对于有向图|E|的取值范围是0到n(n-1),有n(n-1)条弧的有向图称为有向完全图,在有向完全图中任意两个顶点之间都存在方向相反的两条弧</td></tr><tr><td>子图 设有两个图G=(V,E)和G&#x27;=(V&#x27;,E&#x27;),若V&#x27;是V的子集,且E&#x27;是E的子集,则称G&#x27;是G的子图。若有满足V(G&#x27;)=V(G)的子图G&#x27;,则称其为G的生成子图</td></tr><tr><td>连通、连通图和连通分量 在无向图中,若从顶点v到顶点w有路径存在,则称v和w是连通的</td></tr><tr><td>强连通图、强连通分量 若图G中任意两个顶点都是连通的,则称图G为连通图,否则称为非连通图</td></tr><tr><td>强连通图、强连通分量 无向图中的极大连通子图称为连通分量</td></tr><tr><td>强连通图:在有向图中,若从顶点v到顶点w和从顶点w到顶点v之间都有路径,则称这两个顶点是强连通的若图中任何一对顶点都是强连通的,则称此图为强连通</td></tr><tr><td>生成树、生成森林 有向图中的极大强连通子图称为有向图的强连通分量</td></tr><tr><td>连通图的生成树是包含图中全部顶点的一个极小连通子图</td></tr><tr><td>强连通图:在有向图中,若从顶点v到顶点w和从顶点w到顶点v之间都有路径,则称这两个顶点是强连通的若图中任何一对顶点都是强连通的,则称此图为强连通</td></tr><tr><td>强连通图:在有向图中,若从顶点v到顶点w和从顶点w到顶点v之间都有路径,则称这两个顶点是强连通的若图中任何一对顶点都是强连通的,则称此图为强连通</td></tr><tr><td>强连通图:在有向图中,若从顶点v到顶点w和从顶点v到顶点v之间都有路径,则称这两个顶点是强连通的若图中任何一对顶点都是强连通的,则称此图为强连通</td></tr><tr><td>强连通图:在有向图中,若从顶点v到顶点w和从顶点w到顶点v之间都有路径,则称这两个顶点是强连通的若图中任何一对顶点都是强连通的.</td></tr><tr><td>强连通图:在有向图中,若从顶点v到顶点w和从顶点w到顶点v之间都有路径,则称这两个顶点是强连通的若图中任何一对顶点都是强连通的,则称此图为强连通</td></tr><tr><td>强连通图:在有向图中,若从顶点v到顶点w和从顶点W到顶点v之间都有路径,则称这两个顶点是强连通的若图中任何一对顶点都是强连通的,则称此图为强连通</td></tr><tr><td>强连通图:在有向图中,若从顶点v到顶点w和从顶点w到顶点v之间都有路径,则称这两个顶点是强连通的若图中任何一对顶点都是强连通的;则称此图为强连通</td></tr><tr><td>强连通图:在有向图中,若从顶点v到顶点w和从顶点w到顶点v之间都有路径,则称这两个顶点是强连通的若图中任何一对顶点都是强连通的,则称此图为强连通</td></tr><tr><td>强连通图:在有向图中,若从顶点v到下边的边的数目</td></tr><tr><td>强连通图:在有向图中,若从顶点v到下边的边的数目,无向图的全部顶点的度的和等于边数的2倍</td></tr><tr><td>强连通图:在有向图中,若从顶点v到下边的边的数目,无向图的全部顶点的度的和等于边数的2倍</td></tr><tr><td>强连通图:在有向图中,若从顶点v到下边的边的数目,无向图的全部顶点的度的和等于边数的2倍</td></tr><tr><td></td></tr><tr><td>强连通图:在有向图中,若从顶点v到下边的边的数目,无向图的全部顶点的度的和等于边数的2倍</td></tr><tr><td rowspan="2">强连通图:在有向图中,若从顶点v到下边的边的数目,无向图的全部顶点的度的和等于边数的2倍</td></tr><tr></tr><tr><td>强连通图:在有向图中,若从顶点v到下边的边的数目,无向图的全部顶点的度的和等于边数的2倍</td></tr><tr><td>强连通图:在有向图中,若从顶点v到下边的边的数目,无向图的全部顶点的度的和等于边数的2倍</td></tr><tr><td></td></tr></table>

## 6.2图的存储及基本操作

![](images/p01_60196de0d13cfc93972069a84ab535710b9856d68c441eb923cc355900b5ccdf.jpg)

![](images/p01_6631c19cbb562eac5f5498a8adca1c15c2a6d370e223dfc286fca2139795f5dd.jpg)

![](images/p01_3c973bf15b12bafd3927379b35b7acb65ddbac64e269463eb5722e69699a3bf2.jpg)

<table><tr><td rowspan="2" colspan="2">有向无环图描述表达式</td><td>有向无环图:若一个有向图中不存在环,则称为有向无环图,简称DAG图</td></tr><tr><td>有向无环图是描述含有公共子式的表达式的有效工具</td></tr><tr><td rowspan="14">拓扑排序</td><td rowspan="2">AOV网概述</td><td>若用DAG图表示一个工程,其顶点表示活动,用有向边 $<Vi,Vj>$ 表示活动Vi必须先于活动进行的这样一种关系,则将这种有向图称为顶点表示活动的网络,记为AOV网</td></tr><tr><td>活动Vi是活动Vj的直接前驱,活动Vj是活动Vi的直接后继</td></tr><tr><td rowspan="3">拓扑排序定义</td><td>这种前驱和后继关系具有传递性,且任何活动不能以它自己作为自己的前驱或后继</td></tr><tr><td>每个顶点出现且只出现一次</td></tr><tr><td>若顶点A在序列中排在顶点B的前面,则在图中不存在从顶点B到顶点A的路径</td></tr><tr><td rowspan="9">拓扑排序实现方法</td><td>1从AOV网中选择一个没有前驱的顶点并输出2从网中删除该顶点和所有以它为起点的有向边</td></tr><tr><td>3重复1和2直到当前的AOV网为空或当前网中不存在无前驱的顶点为止.后一种情况说明有向图中必然存在环</td></tr><tr><td>入度为零的顶点,即没有前驱活动的或前驱活动都已经完成的顶点,工程可以从这个顶点所代表的活动开始或继续</td></tr><tr><td>若一个顶点有多个直接后继,则拓扑排序的结果通常不唯一</td></tr><tr><td>若各个顶点已经排在一个线性有序的序列中,每个顶点有唯一的前驱后继关系,则拓扑排序的结果是唯一的</td></tr><tr><td>生成AOV网的新的邻接存储矩阵,可以是三角矩阵</td></tr><tr><td>对于一般的图来说,若其邻接矩阵是三角矩阵,则存在拓扑序列;反之则不一定成立</td></tr><tr><td>拓扑排序、逆拓扑排序序列可能不唯一</td></tr><tr><td>若图中有环,则不存在拓扑排序序列/逆拓扑排序序列</td></tr><tr><td rowspan="3">逆拓扑排序</td><td>具体实现</td><td>DFS算法</td></tr><tr><td rowspan="2">思想</td><td>1从AOV网中选择一个没有后继(出度为0)的顶点并输出2从网中删除该顶点和所有以它为终点的有向边</td></tr><tr><td>3重复1和2直到当前的AOV网为空</td></tr><tr><td rowspan="25">关键路径</td><td>AOE网概述</td><td>在带权有向图中,以顶点表示事件,以有向边表示活动,以边上的权值表示完成该活动的开销(如完成活动所需的时间),称之为用边表示活动的网络</td></tr><tr><td rowspan="2">AOE与AOV</td><td>相同点 AOE网和AOV网都是有向无环图</td></tr><tr><td>不同点 AOE网中的边有权值;而AOV网中的边无权值</td></tr><tr><td rowspan="2">AOE网性质</td><td>只有在某顶点所代表的事件发生后,从该顶点出发的各有向边所代表的活动才能开始</td></tr><tr><td>只有在进入某顶点的各有向边所代表的活动都已结束时,该顶点所代表的事件才能发生</td></tr><tr><td rowspan="2">关键路径与关键活动</td><td>关键路径:从源点到汇点的所有路径中,具有最大路径长度的路径</td></tr><tr><td>关键活动:关键路径上的活动</td></tr><tr><td rowspan="7">变量含义</td><td>事件vk的最早发生事件ve(k) ve(源点)=0</td></tr><tr><td>ve(k)=Max{ve(j)+Weight(vj,vk)}v,k为vj的任意后继,Weight(vj,vk)表示</td></tr><tr><td>vl(汇点)=ve(汇点)</td></tr><tr><td>vl(k)=Min{vl(j)-Weight(vk,vj)},vk为vj的任意前驱</td></tr><tr><td>活动ai的最早开始时间e(i) 该活动弧的起点所表示的事件的最早发生时间。若边</td></tr><tr><td>活动ai的最迟开始时间(i) 该活动弧的终点所表示事件的最迟发生时间与该活动所需时间之差。若边</td></tr><tr><td>一个活动ai的最迟开始时间(i)和其最早开始时间e(i)的差额d(i)=l(i)-e(i)</td></tr><tr><td rowspan="5">关键路径的算法步骤</td><td>从源点出发,令ve(源点)=0,按拓扑有序求其余顶点的最早发生时间ve()</td></tr><tr><td>从汇点出发,令vl(汇点)=ve(汇点),按逆拓扑有序求其余顶点的最迟发生时间vl()</td></tr><tr><td>根据各顶点的ve()值求所有弧的最早开始时间e()</td></tr><tr><td>根据各顶点的vl()值求所有弧的最迟开始时间l()</td></tr><tr><td>求AOE网中所有活动的差额d(),找出所有d()=0的活动构成关键路径</td></tr><tr><td rowspan="6">注意</td><td>关键路径上的所有活动都是关键活动,是决定整个工程的关键因素,因此可通过加快关键活动来缩短整个工程的工期</td></tr><tr><td>不能任意缩短关键活动,因为一旦缩短到一定的程度,该关键活动就可能会变成非关键活动</td></tr><tr><td>网中的关键路径并不唯一,只有加快那些包括在所有关键路径上的关键活动才能达到缩短工期的目的</td></tr><tr><td>若关键活动耗时增加,则整个工程的工期将增长</td></tr><tr><td>缩短关键活动的时间,可以缩短整个工程的工期</td></tr><tr><td>当缩短到一定程度时,关键活动可能会变成非关键活动</td></tr></table>

$$
\begin{array}{r l} & {\text {7.1查找的基本概念}} \\ & {\text {基本概念}} \\ & {\text {查找：在数据集合中寻找满足某种条件的数据元素的过程称为查找}} \\ & {\text {查找表（查找结构）：用于查找的数据集合称为查找表，它由同一类型的数据元素（或记录）组成，可以是一个数组或链表等数据类型}} \\ & {\text {查找表操作}} \\ & {\text {查找表操作}} \\ & {\text {静态查找表}} \\ & {\text {动态查找表}} \\ & {\text {关键字：数据元素中唯一标识该元素的某个数据项的值，使用基于关键字的查找，查找结果应该是唯一的}} \\ & {\text {平均查找长度}} \\ & {\text {平均查找长度是衡量查找算法效率的最主要的指标}} \\ & {\text {平均查找长度是衡量查找算法效率的最主要的指标}} \\ & {\text {平均查找长度是衡量查找算法效率的最主要的指标}} \end{array}
$$

又称线性查找，主要用于在线性表中进行查找。顺序查找通常分为对一般的无序线性表的顺序查找和对按关键字有序的顺序表的顺序查找

$$
\mathrm{ASL} _ {\text {不成功}} = n + 1
$$

$$
\mathrm{ASL} _ {\mathrm{成功}} = \sum_ {i = 1} ^ {n} P _ {i} (n - i + 1) = \frac {n + 1}{2}
$$

$$
\mathrm{ASL} _ {\text { 不成功 }} = \sum_ {j = 1} ^ {n} q _ {j} (l _ {j} - 1) = \frac {1 + 2 + \cdots + n + n}{n + 1} = \frac {n}{2} + \frac {n}{n + 1}
$$

7.2顺序查找和折半查找

$$
\mathrm{ASL} = \frac {1}{n} \sum_ {i = 1} ^ {n} l _ {i} = \frac {1}{n} (1 \times 1 + 2 \times 2 + \dots + h \times 2 ^ {h - 1}) = \frac {n + 1}{n} \log_ {2} (n + 1) - 1 \approx \log_ {2} (n + 1) - 1
$$

$$
h = \lceil \log_ {2} (n + 1) \rceil .
$$

$$
L _ {\mathrm{I}}
$$

$$
L _ {\mathrm{s}}
$$

$$
\mathrm{ASL} = L _ {\mathrm{I}} + L _ {\mathrm{S}} = \frac {b + 1}{2} + \frac {s + 1}{2} = \frac {s ^ {2} + 2 s + n}{2 s}
$$

$$
\mathrm{ASL} = L _ {\mathrm{I}} + L _ {\mathrm{S}} = \left\lceil \log_ {2} (b + 1) \right\rceil + \frac {s + 1}{2}
$$

<table><tr><td colspan="2">7.3B树和B+树</td></tr><tr><td rowspan="22">B树及其基本操作</td><td>概述:又称多路平衡查找树,B树中所有结点的孩子个数的最大值称为B树的阶,通常用m表示</td></tr><tr><td>树中每个结点至多有m棵子树,即至多含有m-1个关键字</td></tr><tr><td>若根结点不是终端结点,则至少有两棵子树</td></tr><tr><td>除根结点外的所有非叶结点至少有 $\lceil m/2 \rceil$  棵子树,即至少含有 $\lceil m/2 \rceil - 1$  个关键字</td></tr><tr><td>所有的叶结点都出现在同一层次上,并且不带信息</td></tr><tr><td>B树是所有结点的平衡因子均等于0的多路平衡查找树</td></tr><tr><td>结点的孩子个数等于该结点中关键字个数加1</td></tr><tr><td>如果根结点没有关键字就没有子树,此时B树为空</td></tr><tr><td>如果根结点有关键字,则其子树必然大于等于两棵,因为子树个数等于关键字个数加1</td></tr><tr><td>结点中关键字从左到右递增有序,关键字两侧均有指向子树的指针,左边指针所指子树的所有关键字均小于该关键字,右边指针所指子树的所有关键字均大于该关键字</td></tr><tr><td>对任意一棵包含n个关键字、高度为h、阶数为m的B树</td></tr><tr><td> $h \geq \log_{m}(n+1)$ </td></tr><tr><td>让每个结点中的关键字个数达到最少,则容纳同样多关键字的B树的高度达到最大</td></tr><tr><td>在B树上查找到某个结点后,先在有序表中进行查找</td></tr><tr><td>若找到则查找成功,否则按照对应的指针信息到所指的子树中去查找</td></tr><tr><td>查找到叶结点时(对应指针为空指针),则说明树中没有对应的关键字,查找失败</td></tr><tr><td>定位:利用前述的B树查找算法,找出插入该关键字的最低层中的某个非叶结点(注意:插入位置一定是最低层中的某个非叶结点)</td></tr><tr><td>插入:在B树中,每个非失败结点的关键字个数都在区间 $\lceil m/2 \rceil - 1, m - 1 \rceil$ </td></tr><tr><td>插入后的结点关键字个数小于m,可以直接插入;插入后检查被插入结点内关键字的个数,当插入后的结点关键字个数大于m-1时,必须对结点进行分裂</td></tr><tr><td>直接删除关键字:若被删除关键字所在结点的关键字个数 $\geq \lceil m/2 \rceil$ ,表明删除该关键字后仍满足B树的定义,则直接删去该关键字</td></tr><tr><td>兄弟够借:若被删除关键字所在结点删除前的关键字个数 $= \lceil m/2 \rceil - 1$ 且与此结点相邻的右(或左)兄弟结点的关键字个数 $\geq \lceil m/2 \rceil$ 则需要调整该结点、右(或左)兄弟结点及其双亲结点(父子换位法),以达到新的平衡</td></tr><tr><td>兄弟不够借:若被删除关键字所在结点删除前的关键字个数 $= \lceil m/2 \rceil - 1$ 且此时与该结点相邻的左、右兄弟结点的关键字个数均 $= \lceil m/2 \rceil - 1$ ,则将关键字删除后与左(或右)兄弟结点及双亲结点中的关键字进行合并</td></tr><tr><td rowspan="5">B+树的基本概念</td><td>每个分支结点最多有m棵子树(孩子结点)</td></tr><tr><td>非叶根结点至少有两棵子树,其他每个分支结点至少有 $\lceil m/2 \rceil$  棵子树</td></tr><tr><td>结点的子树个数与关键字个数相等。</td></tr><tr><td>所有叶结点包含全部关键字及指向相应记录的指针,叶结点中将关键字按大小顺序排列,并且相邻叶结点按大小顺序相互链接起来</td></tr><tr><td>所有分支结点(可视为索引的索引)中仅包含它的各个子结点(即下一级的索引块)中关键字的最大值及指向其子结点的指针</td></tr><tr><td rowspan="4">M阶的B+树与M阶的B树的主要差异</td><td>在B+树中,具有n个关键字的结点只含有n棵子树,即每个关键字对应一棵子树;而在B树中,具有n个关键字的结点含有n+1棵子树</td></tr><tr><td>在B+树中,每个结点(非根内部结点)的关键字个数n的范围是: $\lceil m/2 \rceil \leq n \leq m$ (根结点:1≤n≤m);在B树中,每个结点(非根内部结点)的关键字个数n的范围是 $\lceil m/2 \rceil - 1 \leq n \leq m - 1$ (根结点:1≤n≤m-1)</td></tr><tr><td>在B+树中,叶结点包含信息,所有非叶结点仅起索引作用,非叶结点中的每个索引项只含有对应子树的最大关键字和指向该子树的指针,不含有该关键字对应记录的存储地址</td></tr><tr><td>在B+树中,叶结点包含了全部关键字,即在非叶结点中出现的关键字也会出现在叶结点中;而在B树中,叶结点包含的关键字和其他结点包含的关键字是不重复的</td></tr></table>

![](images/p01_13f430112c010b8152551df62c333e5b0b0293a2d1dcdd7461e5542131dcb015.jpg)

$$
\begin{array} { r l } & { 7 . 4 \text { 散列表（下） } } \\ &  \begin{array} { r l } & { \text {处理冲突的方法 } } \\ &  \begin{array} { r l } & { \text {处理冲突的方法 } } \\ & { \text {拉链法 } } \\ & { \text {散列查找及性能分析 } } \\ & { \end{array} } \\ &  \begin{array} { r l } & { \text {数学递推公式 } } \\ & { \text {增量的取值方法 } } \\ & { \text {拉链法 } } \\ & { \text {把所有的同义词存储在一个线性链表中,这个线性链表由其散列地址唯一标识} } \\ & { \text {所有同义词就像被拉链串在一起一样} } \\ & { \text {实现过程 } } \\ & { \text {特点 } } \\ &  \begin{array} { r l } & { \text {①检测查找表中地址为Addr的位置上是否有记录,若无记录,返回查找失败;若有记录,比较它与key的值,若相等,则返回查找成功标志,否则执行步骤②}} \\ & { \text {②用给定的处理冲突方法计算"下一个散列地址",并把Addr置为此地址,转入步骤①}} \\ & { \text {平均查找长度作为衡量散列表的查找效率的度量}} \\ & { \text {散列表的查找效率取决于三个因素:散列函数、处理冲突的方法和装填因子}} \\ & { \text {装填因子} } \\ & { \text {装填因子越大越容易发生冲突} } \\ & { \alpha = \frac {\text {表中记录数n}}{\text {散列表长度m}}} \\ & { \end{array} } \\ & { H _ { i } = ( H ( \mathrm{key} ) + d _ { i } ) \% m } \\ &  \begin{array} { r l } & { H ( \mathrm{key} ) \text {为散列函数}} \\ & { m \text {表示散列表表长;di为增量序列}} \\ & { d _ { i } = 0 , 1 , 2 , \cdots , m - 1 } \\ & { \text {当出现冲突时,就会顺序的向下一个单元探测,直到单元没有发生冲突}} \\ & { \text {优点:简单 容易实现}} \\ & { \text {缺点:会出现聚集现象,降低查找效率} } \\ & { d _ { i } = 0 ^ { 2 } , 1 ^ { 2 } , - 1 ^ { 2 } , 2 ^ { 2 } , - 2 ^ { 2 } , \cdots , k ^ { 2 } , - k ^ { 2 } } \\ & { \text {优点:可以避免出现"堆积"问题,}} \\ & { \text {缺点:不能探测到散列表上的所有单元,但至少能探测到一半单元} } \\ & { d _ { i } = \mathrm{Hash} _ { 2 } ( \mathrm{key} ) } \\ & { \text {当通过第一个散列函数H(key)得到的地址发生冲突时,则利用第二个散列函数Hash(key)计算该关键字的地址增量} } \\ & { \text {计算公式公式} H _ { i } = ( H ( \mathrm{key} ) + i \times \mathrm{Hash} _ { 2 } ( \mathrm{key} ) ) \% m } \\ & { d _ { i } = \text {伪随机序列法} d _ { i } = \text {伪随机数序列时,称为伪随机序列法}} \\ & { \end{array} } \\ & { H _ { i } = ( H ( \mathrm{key} ) + d _ { i } ) \% m } \\ & { H _ { i } = ( H ( \mathrm{key} ) + d _ { i } ) \% m } \\ & { d _ { i } = 0 , 1 , 2 , \cdots , m - 1 } \\ & { d _ { i } = 0 , 1 , 2 , \cdots , m - 1 } \\ & { d _ { i } = 0 , 1 , 2 , \cdots , m - 1 } \\ & { d _ { i } = 0 , 1 , 2 , \cdots , m - 1 } \\ & { d _ { i } = 0 , 1 , 2 . } \\ & { d _ { i } = 0 , 1 , 2 , \cdots , m - 1 } \\ & { d _ { i } = 0 , 1 , 2 , \cdots , m - 1 } \\ & { d _ { i } = 0 , 1 , 2 , \cdots , m - 1 } \\ & { d _ { i } = 0 , 1 , 2   . } \\ & { d _ { i } = 0 , 1 , 2   . } \\ & { d _ { i } = 0 , 1 , 2   . } \\ & { d _ { i } = 0 , 1 , 2   . } \\ & { d _ { i } = 0   . } \\ & { d _ { i } = 0   . } \\ & { d _ { i } = 0   . } \\ & { d _ { i } = 0   . } \\ & { d _ { i } = 0   . } \\ & { d _ { i } = 0   . } \\ & { d _ { i } = 0   . } \\ & { d _ { i } = 0   .
    end{array} }
$$

<table><tr><td colspan="2">8.1排序的基本概念</td></tr><tr><td colspan="2">排序的定义</td></tr><tr><td colspan="2">算法的稳定性:若待排序表中有两个元素Ri和Rj其对应的关键字相同即keyi=keyj,且在排序前Ri在Rj的前面,若使用某一排序算法排序后,Ri仍然在Rj的前面,则排序算法是稳定的</td></tr><tr><td rowspan="28">分类</td><td>根据数据是否在内存中进行分类</td></tr><tr><td rowspan="26">基本类型</td></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr><td><img src="images/p01_d9f41282291b626ea1f2c43d2ed95b6620cd5c64bfdd32b2f585bee8a9d79a99.jpg"/></td></tr></table>

基本思想 每次将一个待排序的记录按其关键字大小插入到前面已排好序的子序列中,直到全部记录插入完成  
![](images/p01_39b7a3164b588fd2e30d32a662385496cab8ed56a8067f59d979e59f18fb3942.jpg)

![](images/p01_176471c814c0393bcc5765b06085f7ae69444d4ae672852973bd32758abb1e1a.jpg)

![](images/p01_d9c9c151576c63988795d705d2ec718edbced51a220df897d8f6fde513390caa.jpg)

## 8.5 归并排序和基数排序

![](images/p01_5afc43b44152c3a20f4ea3e22e098dd8368c2e28c7a3c2c241e0f7b3bbcd30f4.jpg)

![](images/p01_a4895c78e49958a4ea7facc1d352b1d13adb99011dd1a73077774be22b5eeea3.jpg)

![](images/p01_6ef2ffd5b4c5301e8f01aba133d9ee2181f9f733a2fea6aa774f5ca2d8cc20c4.jpg)