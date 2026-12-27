

---

<!-- 分块 01: p1-104 -->

BOK408-数据结构知识点速查手册 1  
说明 2  
1 数据结构的基本概念和术语 4  
2 线性表 5  
2.1 线性表 5  
2.2 顺序表 6  
2.3 链表 8  
3 栈、队列与数组 12  
3.1 栈 12  
3.2 队列 16  
3.3 数组 19  
3.4 特殊矩阵 20  
4 串 22  
5 树 26  
5.1 树与森林 26  
5.2 二叉树 29  
5.3 线索二叉树 39  
5.4 哈夫曼树及编码 46  
5.5 并查集 49  
6 图 52  
7 查找 72  
8 排序 90

## 1 数据结构的基本概念和术语

<table><tr><td>数据</td><td colspan="2">客观事物的符号表示,是所有能输入计算机中并被计算机程序处理的符号总称</td></tr><tr><td>数据元素</td><td colspan="2">数据的基本单位</td></tr><tr><td>数据项</td><td colspan="2">组成数据元素的、有独立含义的、不可分割的最小单位</td></tr><tr><td>数据对象</td><td colspan="2">性质相同的数据元素的集合</td></tr><tr><td>逻辑结构</td><td colspan="2">是从逻辑关系上描述数据,它与数据的存储无关,是独立于计算机的</td></tr><tr><td>存储结构</td><td colspan="2">数据对象在计算机中的存储表示称为数据的存储结构。把数据对象存储到计算机时,通常要求既要存储各数据元素的数据,又要存储数据元素之间的逻辑关系,数据元素在计算机内用一个节点来表示</td></tr><tr><td>抽象数据类型ADT</td><td colspan="2">一般指由用户定义的、表示应用问题的数学模型,以及定义在这个模型上的一组操作的总称,具体包括3个部分:数据对象、数据对象上关系的集合以及对数据对象的基本操作的集合</td></tr><tr><td rowspan="4">时间/空间复杂度</td><td colspan="2">时间复杂度是算法中基本语句的执行次数,空间复杂度是算法额外申请的辅助空间大小,二者都用大O表示法计算,只保留数量级(注:log2n和logn在408中是等价的)</td></tr><tr><td>加法原则</td><td>O(f(n))+O(g(n))=O[max{f(n),g(n)}]</td></tr><tr><td>乘法原则</td><td>O(f(n))×O(g(n))=O[f(n)×g(n)]</td></tr><tr><td>常见复杂度排序</td><td>O(1)&lt;O(log2n)&lt;O(n)&lt;O(nlog2n)&lt;O(n2)&lt;O(n!&lt;O(n^n)</td></tr><tr><td rowspan="4">评判算法优劣的标准</td><td>正确性</td><td>在合理的输入下,好的算法能够在有限的运行时间内得到正确的结果</td></tr><tr><td>可读性</td><td>一个好的算法,首先应便于人们理解和交流,其次才是机器可执行性</td></tr><tr><td>健壮性</td><td>当输入的数据非法时,好的算法能适当地做出正确反应或进行相应处理,而不会产生一些莫名其妙的输出结果</td></tr><tr><td>高效性</td><td>时间高效是指算法设计合理,执行效率高,可以用时间复杂度来度量;空间高效是指算法占用存储容量合理,可以用空间复杂度来度量</td></tr></table>

## 2 线性表

## 2.1 线性表

<table><tr><td rowspan="5">定义</td><td colspan="2">线性表是一种逻辑结构</td></tr><tr><td colspan="2">表中元素的个数有限</td></tr><tr><td colspan="2">表中数据元素类型相同</td></tr><tr><td colspan="2">除第一个元素外,每个数据元素均只有一个前驱</td></tr><tr><td colspan="2">除最后一个元素外,每个数据元素均只有一个后继</td></tr><tr><td rowspan="9">基本操作</td><td>InitList(&amp;L)</td><td>构造一个空线性表</td></tr><tr><td>Length(L)</td><td>返回线性表L的长度</td></tr><tr><td>LocateElem(L,e)</td><td>在线性表L种查找给定元素e的位置</td></tr><tr><td>GetElem(L,i)</td><td>获取线性表L中第i个位置的元素的值</td></tr><tr><td>ListInsert(&amp;L,i,e)</td><td>在线性表L的第i个位置插入给定元素e</td></tr><tr><td>ListDelete(&amp;L,i,&amp;e)</td><td>删除线性表L中第i个元素并用e返回元素值</td></tr><tr><td>PrintList(L)</td><td>按前后顺序输出线性表L的所有元素值</td></tr><tr><td>Empty(L)</td><td>若线性表L为空表则返回true,否则返回false</td></tr><tr><td>DestroyList(&amp;L)</td><td>销毁线性表L,释放线性表L所占用的内存空间</td></tr><tr><td colspan="3">如果基本操作可能对线性表进行修改则需要加上&amp;声明引用</td></tr></table>

## 2.2 顺序表

<table><tr><td rowspan="4">定义</td><td colspan="2">顺序表是线性表的顺序存储形式</td></tr><tr><td colspan="2">用一组地址连续的存储单元依次存储线性表的数据元素</td></tr><tr><td colspan="2">逻辑上相邻的数据元素,其物理位置也是相邻的</td></tr><tr><td colspan="2">支持随机查找</td></tr><tr><td rowspan="2">存储体</td><td>静态分配</td><td>#define MAXSIZE 100typedef struct{ElemType data[MaxSize];int length;}Sqlist;</td></tr><tr><td>动态分配</td><td>#define InitSize 100typedef struct{ElemType *data;int MaxSize, length;}Sqlist;</td></tr><tr><td rowspan="2">动态分配空间</td><td>C</td><td>L.data = (ElemType*)malloc(sizeof(ElemType)*InitSize);</td></tr><tr><td>C++</td><td>L.data = new ElemType[InitSize];</td></tr><tr><td rowspan="9">基本操作(基于静态分配)</td><td rowspan="2">初始化</td><td>void InitList(SqList &amp;L){L.length=0;}</td></tr><tr><td>void InitList(SeqList &amp;L){L.data=(ElemType *)malloc(MaxSize*sizeof(ElemType));L.length=0;L.MaxSize=InitSize;}若空间不足,需要使用malloc函数分配存储空间</td></tr><tr><td rowspan="3">插入</td><td>bool ListInsert(SqList &amp;L,int i,ElemType e){for(int j=L.length;j&gt;=i;j--)L.data[j]=L.data[j-1];L.data[i-1]=e;L.length++;return true;}</td></tr><tr><td>需要大量移动元素,时间复杂度O(n)</td></tr><tr><td>1≤合法插入位置≤表长+1</td></tr><tr><td rowspan="4">删除</td><td>bool ListDelete(SqList &amp;L,int i,ElemType &amp;e){e=L.data[i-1];for(int j=i;j</td></tr><tr><td>L.data[j-1]=L.data[j];L.length--;return true;}</td></tr><tr><td>需要大量移动元素,时间复杂度O(n)</td></tr><tr><td>1≤合法删除位置≤表长</td></tr></table>

## BOK408-数据结构知识点速写于丽

<table><tr><td rowspan="3">基本操作(基于静态分配)</td><td rowspan="3">按值查找</td><td>int LocateElem(SqList L,ElemType e){int i;for(i=0;i</td></tr><tr><td>if(L.data[i]==e)return i+1;return 0;}</td></tr><tr><td>需要遍历元素查找,时间复杂度O(n)</td></tr></table>

## 2.3 链表

<table><tr><td rowspan="4">定义</td><td colspan="3">链表是线性表的链式存储形式</td></tr><tr><td colspan="3">用一组任意的存储单元存储线性表的数据元素</td></tr><tr><td colspan="3">每个链表节点除了存放元素信息外还要存放指向其后继的指针,从而建立元素间的线性关系</td></tr><tr><td colspan="3">不支持随机查找</td></tr><tr><td rowspan="2">存储体</td><td>单链表</td><td colspan="2">typedef struct LNode{ElemType data;struct LNode *next;}LNode,*LinkList;</td></tr><tr><td>双链表</td><td colspan="2">typedef struct DNode{ElemType data;struct DNode *prior,*next;}DNode,*DLinkList;</td></tr><tr><td rowspan="4">头节点与头指针</td><td rowspan="2">头节点</td><td colspan="2">便于首元结点的处理</td></tr><tr><td colspan="2">便于空表和非空表的统一处理</td></tr><tr><td rowspan="2">头指针</td><td colspan="2">一个链表无论有没有头结点,都一定有头指针</td></tr><tr><td colspan="2">如果增设头节点,那么头指针一定指向头节点如果不增设头节点,那么头指针一定指向首元节点</td></tr><tr><td rowspan="8">单链表基本操作(基于静态分配)</td><td>初始化</td><td colspan="2">bool InitList(LinkList &amp;L){L=(LNode *)malloc(sizeof(LNode));L-&gt;next=NULL;return true;}</td></tr><tr><td rowspan="3">求表长</td><td colspan="2">int Length(LinkList L){int len=0;LNode *p=L;while(p-&gt;next!=NULL){p=p-&gt;next;len++;}return len;}</td></tr><tr><td colspan="2">时间复杂度O(n)</td></tr><tr><td colspan="2">表长通常不包括头节点</td></tr><tr><td rowspan="2">按序查找</td><td colspan="2">LNode *GetElem(LinkList L,int i){LNode *p=L;int j=0;while(p!=NULL&amp;&amp;j(i){p=p-&gt;next;j++;}return p;}</td></tr><tr><td colspan="2">需要遍历单链表,时间复杂度O(n)</td></tr><tr><td rowspan="2">按值查找</td><td colspan="2">LNode *LocateElem(LinkList L,ElemType e){LNode *p=L-&gt;next;while(p!=NULL&amp;&amp;p-&gt;data!=e)p=p-&gt;next;return p;}</td></tr><tr><td colspan="2">需要遍历单链表,时间复杂度O(n)</td></tr><tr><td rowspan="5">单链表基本操作(基于静态分配)</td><td rowspan="2">插入</td><td colspan="2">bool ListInsert(LinkList &amp;L,int i,ElemType e){LNode *p=L;int j=0;while(p!=NULL&amp;&amp;j(i-1){p=p-&gt;next;j++;}LNode *s=(LNode*)malloc(sizeof(LNode));s-&gt;data=e;s-&gt;next=p-&gt;next;p-&gt;next=s;return true;}</td></tr><tr><td colspan="2">不需移动元素但要遍历单链表找插入位置的前驱,时间复杂度O(n)</td></tr><tr><td rowspan="2">删除</td><td colspan="2">bool ListDelete(LinkList &amp;L,int i,ElemType &amp;e){LNode *p=L;int j=0;while(p!=NULL&amp;&amp;j(i-1){p=p-&gt;next;j++;}LNode *q=p-&gt;next;e=q-&gt;data;p-&gt;next=q-&gt;next;free(q);return true;}</td></tr><tr><td colspan="2">不需移动元素但要遍历单链表找删除位置的前驱,时间复杂度O(n)</td></tr><tr><td>头插法创建单链表</td><td colspan="2"></td></tr><tr><td rowspan="5">单链表基本操作(基于静态分配)</td><td rowspan="2">头插法创建单链表</td><td colspan="2">LinkList List_HeadInsert(LinkList &amp;L){LNode *s;int x;L=(LNode*)malloc(sizeof(LNode));L-&gt;next=NULL;scanf("%d",&amp;x);while(x!=9999){s=(LNode*)malloc(sizeof(LNode));s-&gt;data=x;s-&gt;next=L-&gt;next;L-&gt;next=s;scanf("%d",&amp;x);}return L;}</td></tr><tr><td colspan="2">节点插入只有O(1),但要插入n个节点创建单链表所以总时间复杂度O(n)</td></tr><tr><td rowspan="3">尾插法创建单链表</td><td colspan="2">L→^rL→-a↑rL→-a→b↑rL→-a→b→a↑rL→-a→b→c→d↑rL→-a→b→c→d→e↑r</td></tr><tr><td colspan="2">LinkList List_TailInsert(LinkList &amp;L){int x;L=(LNode*)malloc(sizeof(LNode));LNode *s,*r=L;scanf("%d",&amp;x);while(x!=9999){s=(LNode*)malloc(sizeof(LNode));s-&gt;data=x;r-&gt;next=s;r=s;scanf("%d",&amp;x);}r-&gt;next=NULL;return L;}</td></tr><tr><td colspan="2">节点插入只有O(1),但要插入n个节点创建单链表所以总时间复杂度O(n)</td></tr><tr><td rowspan="2">双链表基本操作(基于静态分配)</td><td rowspan="2">插入</td><td colspan="2"><img src="images/p01_5cb3e4cdd025fefa6dd79cfbf9c824dee57648c436251654a54ed9f2a4126da3.jpg"/></td></tr><tr><td colspan="2">s-&gt;prior=p-&gt;prior;p-&gt;prior-&gt;next=s;s-&gt;next=p;p-&gt;prior=s;</td></tr><tr><td rowspan="2">双链表基本操作(基于静态分配)</td><td rowspan="2">删除</td><td colspan="2"><img src="images/p01_b3856ff40253406b6f42801a50be10164de54feaee5f0a51be2a47186ec3a5d3.jpg"/></td></tr><tr><td colspan="2">p-&gt;prior-&gt;next=p-&gt;next;p-&gt;next-&gt;prior=p-&gt;prior;free(p);</td></tr><tr><td>循环链表</td><td colspan="3"><img src="images/p01_ff4923cc8bcb5e572439ae6ae00e4e601b882e63febfc0a1cc769e6c254d6dc1.jpg"/> <img src="images/p01_45721e21fd3475b3e3ba554bc510a0b04409bce5f100ff7d85d932bc71ca3931.jpg"/>(a)非空表 (b)空表</td></tr><tr><td>循环双链表</td><td colspan="3">prior element next(a)节点结构 <img src="images/p01_908b6fcb487d51337c054b0315aa58c863339e532601428f2b5c905a16f002bb.jpg"/> (b)空的双向循环链表 <img src="images/p01_3d3297c5ebc335389fe16eeaf6b024bc5093f8804c6188f5c8bd0c6d83609667.jpg"/>(c)非空的双向循环链表</td></tr><tr><td rowspan="4">静态链表</td><td colspan="3"><img src="images/p01_c7abc6792cb52f1fd220f9e32a5ac91d0298abc1e560505b3a8a060551dfbac5.jpg"/> <img src="images/p01_ca5fb62cc3079f1367b56ef174a373b5600a7d6cb6897002f803d523de7aa8b6.jpg"/></td></tr><tr><td rowspan="2">定义</td><td colspan="2">一种用数组下标替代指针的单链表</td></tr><tr><td colspan="2">和顺序表一样需要预先分配一块连续的空间</td></tr><tr><td>存储体</td><td colspan="2">#define MaxSize 50typedef struct{ElemType data;int next;}SLinkList[MaxSize];</td></tr></table>

## 3 栈、队列与数组

## 3.1 栈

<table><tr><td rowspan="6">定义</td><td colspan="2">栈是一种受限的线性表,只允许在某一端进行插入和删除操作</td></tr><tr><td colspan="2">栈是一种逻辑结构</td></tr><tr><td colspan="2">后进先出(LIFO)</td></tr><tr><td>栈顶</td><td>线性表允许进行插入删除的那一端</td></tr><tr><td>栈底</td><td>固定的,不允许进行插入删除的那一端</td></tr><tr><td>空栈</td><td>不含任何元素的空表</td></tr><tr><td rowspan="6">基本操作</td><td>InitStack(&amp;S)</td><td>初始化一个空栈S</td></tr><tr><td>StackEmpty(S)</td><td>判断栈S是否为空,若空则返回true,否则返回false</td></tr><tr><td>Push(&amp;S,x)</td><td>进栈,若栈S未满,将x加入成为栈顶</td></tr><tr><td>Pop(&amp;S,&amp;x)</td><td>出栈,若栈S非空,则弹出栈顶元素,并用x返回</td></tr><tr><td>GetTop(S,&amp;x)</td><td>读栈顶元素,但不出栈,若栈S非空,则用x返回栈顶元素</td></tr><tr><td>DestroyStack(&amp;S)</td><td>销毁栈S,并释放占用的存储空间</td></tr><tr><td rowspan="2">卡特兰数</td><td colspan="2">当n个不同元素进栈时,出栈元素不同排列的个数为 $\frac{1}{n+1}C_{2n}^{n}$ </td></tr><tr><td colspan="2">n个节点能构成的不同二叉树数量为 $\frac{1}{n+1}C_{2n}^{n}$ </td></tr><tr><td rowspan="8">顺序栈</td><td rowspan="2">定义</td><td>栈的顺序存储形式,通常用数组存储,并附设栈顶指针top</td></tr><tr><td>top可设置指向栈顶元素,或栈顶元素的下一个位置</td></tr><tr><td>结构体</td><td>#define MaxSize 50typedef struct{ElemType data[MaxSize];int top;}SqStack;</td></tr><tr><td rowspan="3">基本操作</td><td>void InitStack(SqStack &amp;S){S.top=-1;}初始化</td></tr><tr><td>bool StackEmpty(SqStack S){if(S.top==-1)return true;else return false;}判栈空</td></tr><tr><td>bool Push(SqStack &amp;S,ElemType x){S.data[++S.top]=x;return true;}进栈</td></tr><tr><td rowspan="2">基本操作</td><td>bool Pop(SqStack &amp;S,ElemType &amp;x){x=S.data[S.top-];return true;}出栈</td></tr><tr><td>bool GetTop(SqStack S,ElemType &amp;x){x=S.data[S.top];return true;}读栈顶元素</td></tr></table>

## 3 栈、队列与数组

## 3.1 栈

<table><tr><td rowspan="6">定义</td><td colspan="2">栈是一种受限的线性表,只允许在某一端进行插入和删除操作</td></tr><tr><td colspan="2">栈是一种逻辑结构</td></tr><tr><td colspan="2">后进先出(LIFO)</td></tr><tr><td>栈顶</td><td>线性表允许进行插入删除的那一端</td></tr><tr><td>栈底</td><td>固定的,不允许进行插入删除的那一端</td></tr><tr><td>空栈</td><td>不含任何元素的空表</td></tr><tr><td rowspan="6">基本操作</td><td>InitStack(&amp;S)</td><td>初始化一个空栈S</td></tr><tr><td>StackEmpty(S)</td><td>判断栈S是否为空,若空则返回true,否则返回false</td></tr><tr><td>Push(&amp;S,x)</td><td>进栈,若栈S未满,将x加入成为栈顶</td></tr><tr><td>Pop(&amp;S,&amp;x)</td><td>出栈,若栈S非空,则弹出栈顶元素,并用x返回</td></tr><tr><td>GetTop(S,&amp;x)</td><td>读栈顶元素,但不出栈,若栈S非空,则用x返回栈顶元素</td></tr><tr><td>DestroyStack(&amp;S)</td><td>销毁栈S,并释放占用的存储空间</td></tr><tr><td rowspan="2">卡特兰数</td><td colspan="2">当n个不同元素进栈时,出栈元素不同排列的个数为 $\frac{1}{n+1}C_{2n}^{n}$ </td></tr><tr><td colspan="2">n个节点能构成的不同二叉树数量为 $\frac{1}{n+1}C_{2n}^{n}$ </td></tr><tr><td rowspan="8">顺序栈</td><td rowspan="2">定义</td><td>栈的顺序存储形式,通常用数组存储,并附设栈顶指针top</td></tr><tr><td>top可设置指向栈顶元素,或栈顶元素的下一个位置</td></tr><tr><td>结构体</td><td>#define MaxSize 50 typedef struct{ ElemType data[MaxSize]; int top;}SqStack;</td></tr><tr><td rowspan="3">基本操作</td><td>void InitStack(SqStack &amp;S){ S.top=-1;} 初始化</td></tr><tr><td>bool.StackEmpty(SqStack S){ if(S.top==-1) return true; else return false;} 判栈空</td></tr><tr><td>bool Push(SqStack &amp;S,ElemType x){ S.data[++S.top]=x; return true;} 进栈</td></tr><tr><td rowspan="2">基本操作</td><td>bool Pop(SqStack &amp;S,ElemType &amp;x){ x=S.data[S.top--]; return true;} 出栈</td></tr><tr><td>bool GetTop(SqStack S,ElemType &amp;x){ x=S.data[S.top]; return true;} 读栈顶元素</td></tr><tr><td rowspan="3">顺序栈</td><td rowspan="3">共享栈</td><td></td></tr><tr><td>两个顺序栈共享一个一维数组空间,栈底占据数组的两端栈顶向中间延伸</td></tr><tr><td>只有整个存储空间被占满时才发生上溢比起普通顺序栈减小了上溢风险</td></tr><tr><td rowspan="6">链栈</td><td>定义</td><td>栈的链式存储形式,通常采用单链表实现并规定所有操作都在表头进行</td></tr><tr><td>存储体</td><td>typedef struct StackNode{ElemType data;struct StackNode *next;}StackNode,*LinkStack;</td></tr><tr><td rowspan="4">基本操作</td><td>bool InitStack(LinkStack&amp;S){S=NULL;return true;}初始化</td></tr><tr><td><img src="images/p01_ef5b4d3d873391f7bbd12e24617e0a54b6ee6db95b18da90671fc1903a2da3b9.jpg"/>bool Push(LinkStack&amp;S,ElemType e){p=(StackNode*)malloc(sizeof(StackNode));p-&gt;data=e;p-&gt;next=S;S=p;return true;}进栈</td></tr><tr><td><img src="images/p01_0bf649a7e28fc1aefc6922a0ba0af9c9eb72827fee5fe47ddf1e5486d3e1fb47.jpg"/>bool Pop(LinkStack&amp;S,ElemType&amp;e){e=S-&gt;data;p=S;S=S-&gt;next;free(p);return true;}出栈</td></tr><tr><td>ElemType GetTop(LinkStack S){if(S!=NULL) return S-&gt;data;}读栈顶元素</td></tr><tr><td rowspan="16">栈的应用</td><td rowspan="5">括号匹配</td><td>待匹配序列:{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{}}{{{{}}}}}</td></tr><tr><td>每次出现了一类左括号后,等待和它相同类型的右括号出现</td></tr><tr><td>下一次如果出现新类型的括号,把它视为更高优先级的括号</td></tr><tr><td>转变为等待和新类型相同的右括号出现</td></tr><tr><td>如果出现了所等待的和左括号类型相同的右括号,则两两消除</td></tr><tr><td rowspan="5">后缀表达式求值(逆波兰表达式求值)</td><td>逆波兰表达式:34+5x6-34+5x6-34+5x6-34+5x6-34+5x6-34+5x6-34+5x6-34+5x6-34+5x6-34+5x6-34+5x6-34+5x6-34+5x6-34+5x6-34+5x6-3</td></tr><tr><td>从左到右扫描表达式</td></tr><tr><td>遇到操作数即压栈</td></tr><tr><td>遇到操作符即将栈顶的两个元素取出进行计算,并将结果压栈</td></tr><tr><td>扫描完毕后将最终结果出栈</td></tr><tr><td rowspan="5">中缀表达式转后缀表达式</td><td>中缀表达式:(1+2)x3+4逆波兰表达式:12+3x4+</td></tr><tr><td>扫描表达式,遇到操作数直接输出,不做栈操作</td></tr><tr><td>遇到操作符,依次弹出栈中优先级大于等于当前运算符的所有运算符并输出,碰到左括号“(”或栈空停止,最后将当前运算符入栈</td></tr><tr><td>遇到界限符若是左括号“(”,入栈若是右括号“)”,依次弹出栈中运算符并输出直到左扩号弹出为止</td></tr><tr><td>按上述方法处理完所有字符后将栈中剩余运算符依次弹出并加入后缀表达式</td></tr><tr><td>数制转换</td><td>将十进制数1348转换成八进制数最终结果:2504</td></tr><tr><td rowspan="4">栈的应用</td><td rowspan="3">数制转换</td><td>对于一个十进制数N需要转换为d进制数,计算N%d,将结果压栈</td></tr><tr><td>计算N=N/d,重复上一步骤,直至N为0</td></tr><tr><td>元素依次出栈,即为等值的数制转换结果</td></tr><tr><td>递归中的应用</td><td>int fact(3){if(x==1)return 1;else return x*fact(x-1);}<img src="images/p01_07badc15b1ef2d82fb81f13f4f1658e979d09724c4b5323efdf74fe4ae554420.jpg"/>调用栈</td></tr></table>

## BOK408-数据结构知识点速查手册

## 3.2 队列

<table><tr><td rowspan="6">定义</td><td colspan="2">队列是一种受限的线性表,只允许在某一端进行插入,另一端进行删除</td></tr><tr><td colspan="2">队列是一种逻辑结构</td></tr><tr><td colspan="2">先进先出(FIFO)</td></tr><tr><td>队头</td><td>线性表允许进行删除的那一端</td></tr><tr><td>队尾</td><td>线性表允许进行插入的那一端</td></tr><tr><td>空队列</td><td>不含任何元素的空表</td></tr><tr><td rowspan="5">基本操作</td><td>InitQueue(&amp;Q)</td><td>构造一个空队列Q</td></tr><tr><td>QueueEmpty(Q)</td><td>判断队列Q是否为空,若空则返回true,否则返回false</td></tr><tr><td>EnQueue(&amp;Q,x)</td><td>入队,若队列Q未满,将x加入,使之成为新的队尾</td></tr><tr><td>DeQueue(&amp;Q,&amp;x)</td><td>出队,若队列Q非空,删除队头元素,并用x返回</td></tr><tr><td>GetHead(Q,&amp;x)</td><td>读队头元素,将队头元素赋值给x</td></tr><tr><td>双端队列</td><td>定义</td><td>允许两端都可以进行插入和删除操作的线性表</td></tr><tr><td rowspan="9">顺序队列</td><td rowspan="2">定义</td><td>队列的顺序存储形式,通常用数组存储,并附设队头指针front和队尾指针rear</td></tr><tr><td>rear可设置指向队尾元素,或队尾元素的下一个位置</td></tr><tr><td>结构体</td><td>#define MaxSize 50typedef struct{ElemType data [MaxSize];int front, rear;}SqQueue;</td></tr><tr><td rowspan="6">基本操作</td><td><img src="images/p01_fb4970beac36daa87122fba4be646bd2d0a51e72ab79609d703b651ba3afac91.jpg"/>front指针指向队头元素rear指针指向队尾元素</td></tr><tr><td>队空rear=-1front=0</td></tr><tr><td>入队rear++;Q.data[rear]=x;</td></tr><tr><td>出队x=Q.data[front];front++;</td></tr><tr><td>rear front↓↓0 1 2 3 4 5front指针指向队头元素rear指针指向队尾元素的下一个位置</td></tr><tr><td>队空rear=front=0</td></tr></table>

<table><tr><td rowspan="4"></td><td rowspan="2">基本操作</td><td>入队</td><td>Q.data[rear]=x; rear++;</td></tr><tr><td>出队</td><td>x=Q.data[front]; front++;</td></tr><tr><td>假溢出</td><td colspan="2">设置front指针指向队头元素, rear指针指向队尾元素的下一个位置</td></tr><tr><td>假溢出</td><td colspan="2"><img src="images/p01_4ddeafb4dfb34953c5cb9001ddd6fc10b972706cbca8c8e75a8c8a62e6495ba6.jpg"/> <img src="images/p01_25ff7460ed0e45cd4132db78160d5b827ec2ea557b623f5ca860841f8f176701.jpg"/> 队空: front=rear 队满: rear=MaxSize<img src="images/p01_6baaa742af60f55a2a69309311f5c6b6b8ca9f0b81951a36aef10019ea08a7a7.jpg"/> <img src="images/p01_8bdacb4a7df7d52d27d322bd46c58ac3dfdb4f90abc076bc14ad724ddf366300.jpg"/> 入队至队满 出队四个元素此时rear=MaxSize,满足队满判别式,但实际并未队满,发生假溢出</td></tr><tr><td rowspan="8">顺序队列</td><td rowspan="8">循环队列</td><td colspan="2">为了解决假溢出的问题而引入</td></tr><tr><td colspan="2">设置front指针指向队头元素, rear指针指向队尾元素的下一个位置</td></tr><tr><td colspan="2"><img src="images/p01_2a190f7d328b9b725bd2f007624f410b929a344f9f2b6bd804bf3cd029b0aaa0.jpg"/>front指针指向队头元素rear指针指向队尾元素的下一个位置</td></tr><tr><td>入队</td><td>Q.data[rear]=x; rear=(rear+1)%MaxSize;</td></tr><tr><td>出队</td><td>x=Q.data[front]; front=(front+1)%MaxSize;</td></tr><tr><td>队列长度计算</td><td>front指针指向队头元素rear指针指向队尾元素的下一个位置 MaxSize=6<img src="images/p01_83fc6b91f251fc5aad40c6a7cfb72f9919dc9a5b072eb6aae67fe78a95706ec8.jpg"/>rear-1-0+1=rear MaxSize-1-front+1=MaxSize-front(rear-front+MaxSize)%MaxSize</td></tr><tr><td rowspan="2">新的问题</td><td>队空时front==rear 队满时front==rear</td></tr><tr><td>无法区别队空队满</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="3">顺序队列</td><td rowspan="3">循环队列</td><td rowspan="3">解决方案</td><td>牺牲一个单元不放元素</td></tr><tr><td>设置tag,删除成功后置tag=0,插入成功后置tag=1</td></tr><tr><td>设置num表示队列中的元素个数</td></tr><tr><td rowspan="4">链式队列</td><td>定义</td><td colspan="2">队列的链式存储形式,通常用单链表存储,头指针充当队头指针,附设尾指针指向队尾节点(单链表的最后一个节点)</td></tr><tr><td>结构体</td><td colspan="2">typedef struct LinkNode{ElemType data;struct LinkNode *next;}LinkNode;typedef struct{LinkNode *front,*rear;}LinkQueue;</td></tr><tr><td rowspan="2">基本操作</td><td>入队</td><td><img src="images/p01_d85d4a3763b7d116ccf42a9efeaf33df465086e4e19956f77e0e7c7a65aa0c64.jpg"/>LinkNode *s=(LinkNode*)malloc(sizeof(LinkNode));s-&gt;data=x;s-&gt;next=NULL;Q.rear-&gt;next=s;Q.rear=s;</td></tr><tr><td>出队</td><td><img src="images/p01_cace16d998123be1e6e70b4b4d9a0f4180aa4bf290d1b7ce510aae06c90b1a58.jpg"/>LinkNode *p=Q.front-&gt;next;x=p-&gt;data;Q.front-&gt;next=p-&gt;next;free(p);</td></tr><tr><td rowspan="2">队列的应用</td><td colspan="3">层次遍历</td></tr><tr><td colspan="3">缓冲区</td></tr></table>

## BOK408-数据结构知识点速查手册

## 3.3 数组

<table><tr><td rowspan="3">定义</td><td colspan="2">数组是由类型相同的数据元素构成的有序集合,每个元素称为数组元素</td></tr><tr><td colspan="2">数组是一种逻辑结构</td></tr><tr><td colspan="2">大部分计算机语言都直接提供了数组数据类型,所以数组也常被称为是顺序存储的实现形式</td></tr><tr><td rowspan="2">二维数组的存储</td><td>行优先</td><td>A[2][3]= [A[0][0] A[0][1] A[0][2] A[1][0] A[1][1] A[1][2]</td></tr><tr><td>列优先</td><td>A[2][3]= [A[0][0] A[0][1] A[0][2] A[1][0] A[1][1] A[1][2]</td></tr></table>

## BOK408-数据结构知识点速查手册

## 3.4 特殊矩阵

<table><tr><td>定义</td><td colspan="2">具有许多相同元素或零元素,并且这些相同元素或零元素的分布有一定规律性</td></tr><tr><td rowspan="10">分类</td><td rowspan="3">对称矩阵</td><td>I&gt;J下三角区 $\begin{bmatrix} A[1][1] & A[1][2] & \cdots & A[1][n] \\ A[2][1] & A[2][2] & \cdots & A[2][n] \\ \cdots & \cdots & \cdots & \cdots \\ A[n][1] & A[n][2] & \cdots & A[n][n] \end{bmatrix}$ I&lt;J上三角区I=J主对角线</td></tr><tr><td>A[I][J]=A[J][I]</td></tr><tr><td>I和J可以从0开始,也可以从1开始</td></tr><tr><td rowspan="3">三角矩阵</td><td> $\begin{bmatrix} A[1][1] & 0\text{或}C \\ A[2][1] & A[2][2] & \cdots & \cdots \\ \cdots & \cdots & \cdots & \cdots \\ A[n][1] & A[n][2] & \cdots & A[n][n] \end{bmatrix}$ 下三角矩阵 上三角矩阵</td></tr><tr><td>除三角区域外的元素均为常数c或0的矩阵为三角矩阵</td></tr><tr><td>I和J可以从0开始,也可以从1开始</td></tr><tr><td rowspan="4">(三)对角矩阵</td><td></td></tr><tr><td>对角矩阵所有的非零元都集中在以对角线为中心的带状区域中</td></tr><tr><td>只有第一行和最后一行有2个元素,其它行都有3个元素</td></tr><tr><td>I和J可以从0开始,也可以从1开始</td></tr><tr><td rowspan="4">特殊矩阵的压缩存储</td><td rowspan="2">对称矩阵</td><td>只存上三角或下三角(包括对角线)</td></tr><tr><td>可选择按行优先/按列优先存储到一维数组中</td></tr><tr><td>三角矩阵</td><td>存储方式与对称矩阵相似,存储三角区域元素再加一个存储常数c的存储空间即可</td></tr><tr><td>(三)对角矩阵</td><td>将三条对角线上的元素按行优先/按列优先存储到一维数组中</td></tr><tr><td>常见问法和解决方案</td><td colspan="2">如何确定矩阵元素e_ij压缩到数组后的存储位置?</td></tr></table>

<table><tr><td rowspan="18">常见问法和解决方案</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>2</td><td>3</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>4</td><td>5</td><td>6</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>7</td><td>8</td><td>9</td><td>10</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td><td>0</td><td>0</td><td>0</td></tr><tr><td>16</td><td>17</td><td>18</td><td>19</td><td>20</td><td>21</td><td>0</td><td>0</td></tr><tr><td>22</td><td>23</td><td>24</td><td>25</td><td>26</td><td>27</td><td>28</td><td>0</td></tr><tr><td>29</td><td>30</td><td>31</td><td>32</td><td>33</td><td>34</td><td>35</td><td>36</td></tr><tr><td colspan="8"></td></tr><tr><td>1</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>2</td><td>3</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>5</td><td>6</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>9</td><td>10</td><td>3</td><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>14</td><td>15</td><td>4</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>20</td><td>21</td><td>1</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>27</td><td>28</td><td>5</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>35</td><td>36</td></tr><tr><td colspan="8">三对角矩阵</td></tr><tr><td rowspan="3">稽疏矩阵</td><td colspan="3">定义</td><td colspan="5">矩阵中非零元素的个数远远小于矩阵元素的个数</td></tr><tr><td rowspan="2" colspan="3">存储方式</td><td colspan="5">3 0 0 5三元组存储矩阵 0 -1 0 0 <img src="images/p01_0a06b40eb6ddfb4b3cf49d6b953d9730871873c4df75b6fcb3295c70a3c93e35.jpg"/>2 0 0 0除三元组表之外还要保存稀疏矩阵的行数、列数和非零元素的个数(可选)三元组</td></tr><tr><td colspan="5">3 0 0 5十字链表存储矩阵 0 -1 0 0 <img src="images/p01_0cdd9433a711366f6abd9447badbd7cc445194b8f99b3796dd62010575c9976d.jpg"/>2 0 0 0十字链表</td></tr></table>

## BOK408-数据结构知识点速查手册

## 4 串

<table><tr><td>定义</td><td colspan="2">零个或多个字符组成的有限序列</td></tr><tr><td rowspan="3">BF算法(暴力算法)</td><td colspan="2"></td></tr><tr><td colspan="2">从主串的第一个字符起,与模式串的第一个字符比较,若相等,则逐个比较后续字符;否则从主串的下一个字符起,重新和模式串的第一个字符比较,以此类推</td></tr><tr><td colspan="2">最坏时间复杂度O(mn),n和m分别为主串和模式串的长度</td></tr><tr><td>KMP算法</td><td>思路</td><td>失配时,指针不变,移动模式串,使指针左侧的模式串长度=最长相等前后缀长度</td></tr><tr><td rowspan="10">KMP算法</td><td rowspan="10">next数组</td><td rowspan="10">从0开始</td></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr><td rowspan="9">KMP算法</td><td rowspan="9">next数组</td><td rowspan="9">从-1开始</td></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr></table>

<table><tr><td rowspan="6">KMP算法</td><td rowspan="6">nextval数组</td><td>引入</td><td></td></tr><tr><td rowspan="5">求法</td><td>nextval数组的第一位与next数组的第一位保持一致</td></tr><tr><td>依次观察next数组的剩下每一位</td></tr><tr><td>对比【本位字符】和【本位字符的next数组值对应的字符】</td></tr><tr><td>如果二者相同,则nextval值改为next数组值对应的字符的nextval数组值</td></tr><tr><td>如果二者不同,nextval值和本位的next数组值相同</td></tr></table>

## 5 树

## 5.1 树与森林

<table><tr><td rowspan="3">定义</td><td colspan="2">树是n(n≥0)个节点的有限集,它或为空树,或为非空树</td></tr><tr><td colspan="2">有且仅有一个称之为根的节点</td></tr><tr><td colspan="2">除根节点以外的其余节点可分为m(m&gt;0)个互不相交的有限集T1,T2,...,Tm其中每一个集合本身又是一棵树,并且称为根的子树</td></tr><tr><td rowspan="15">名词解释</td><td>节点(结点)</td><td>树中的一个独立单元,包含数据和指向子树的分支</td></tr><tr><td>节点的度</td><td>拥有子树的个数</td></tr><tr><td>树的度</td><td>树中各节点的度的最大值</td></tr><tr><td>叶子(终端节点)</td><td>度为0的节点,也叫终端节点</td></tr><tr><td>非终端节点</td><td>度不为0的节点。除了根节点外,非终端节点也称为内部节点</td></tr><tr><td>双亲和孩子</td><td>节点的子树称为孩子该节点为相应孩子的双亲</td></tr><tr><td>兄弟</td><td>同一个双亲的孩子之间互称兄弟</td></tr><tr><td>祖先</td><td>从根到该节点所经分支上的所有节点</td></tr><tr><td>子孙</td><td>以某节点为根的子树中的任一节点都为该节点的子孙</td></tr><tr><td>层高</td><td>从根开始,根为第一层,根的孩子为第二层,以此类推</td></tr><tr><td>堂兄弟</td><td>双亲在同一层的互为堂兄弟</td></tr><tr><td>树的深度</td><td>树的最大层次为树的深度</td></tr><tr><td>森林</td><td>互不相交的树的集合,对树中每个节点而言,其子树的集合即为森林</td></tr><tr><td>路径</td><td>树中两个节点之间所经过的节点序列</td></tr><tr><td>路径长度</td><td>树中两个节点之间所经过的分支个数</td></tr><tr><td rowspan="5">性质</td><td colspan="2">树的结点数n等于所有结点的度数之和加一</td></tr><tr><td colspan="2">度为m的树中第l层上至多有ml-1个结点</td></tr><tr><td colspan="2">高度为h的m叉树至多有(mh-1)/(m-1)个结点</td></tr><tr><td colspan="2">度为m、具有n个结点的树最小高度h为[logm(n(m-1)+1)]</td></tr><tr><td colspan="2">度为m、具有n个结点的树最大高度h为n-m+1</td></tr></table>

## 5 树

## 5.1 树与森林

<table><tr><td rowspan="3">定义</td><td colspan="2">树是n(n≥0)个节点的有限集,它或为空树,或为非空树</td></tr><tr><td colspan="2">有且仅有一个称之为根的节点</td></tr><tr><td colspan="2">除根节点以外的其余节点可分为m(m&gt;0)个互不相交的有限集T1,T2,...,Tm其中每一个集合本身又是一棵树,并且称为根的子树</td></tr><tr><td rowspan="15">名词解释</td><td>节点(结点)</td><td>树中的一个独立单元,包含数据和指向子树的分支</td></tr><tr><td>节点的度</td><td>拥有子树的个数</td></tr><tr><td>树的度</td><td>树中各节点的度的最大值</td></tr><tr><td>叶子(终端节点)</td><td>度为0的节点,也叫终端节点</td></tr><tr><td>非终端节点</td><td>度不为0的节点。除了根节点外,非终端节点也称为内部节点</td></tr><tr><td>双亲和孩子</td><td>节点的子树称为孩子该节点为相应孩子的双亲</td></tr><tr><td>兄弟</td><td>同一个双亲的孩子之间互称兄弟</td></tr><tr><td>祖先</td><td>从根到该节点所经分支上的所有节点</td></tr><tr><td>子孙</td><td>以某节点为根的子树中的任一节点都为该节点的子孙</td></tr><tr><td>层高</td><td>从根开始,根为第一层,根的孩子为第二层,以此类推</td></tr><tr><td>堂兄弟</td><td>双亲在同一层的互为堂兄弟</td></tr><tr><td>树的深度</td><td>树的最大层次为树的深度</td></tr><tr><td>森林</td><td>互不相交的树的集合,对树中每个节点而言,其子树的集合即为森林</td></tr><tr><td>路径</td><td>树中两个节点之间所经过的节点序列</td></tr><tr><td>路径长度</td><td>树中两个节点之间所经过的分支个数</td></tr><tr><td rowspan="5">性质</td><td colspan="2">树的结点数n等于所有结点的度数之和加一</td></tr><tr><td colspan="2">度为m的树中第l层上至多有ml-1个结点</td></tr><tr><td colspan="2">高度为h的m叉树至多有(mh-1)/(m-1)个结点</td></tr><tr><td colspan="2">度为m、具有n个结点的树最小高度h为[logm(n(m-1)+1)]</td></tr><tr><td colspan="2">度为m、具有n个结点的树最大高度h为n-m+1</td></tr></table>

<table><tr><td rowspan="9">存储结构</td><td rowspan="3">双亲表示法</td><td colspan="2"><img src="images/p01_e78400e57443d3c54c9810b02e760c5ff651805cd45119390c9aea67638a79ae.jpg"/> <img src="images/p01_123606f09e45be14f086421a5973b7832a419dda901f0af620e5210fe9f15b54.jpg"/></td></tr><tr><td colspan="2">以一组连续的存储单元存储树的节点的双亲</td></tr><tr><td colspan="2">优点:寻找双亲方便缺点:寻找孩子需要遍历整个结构</td></tr><tr><td rowspan="3">孩子表示法</td><td colspan="2"><img src="images/p01_f6bf279e8df4184cefb6e340fbeb3000e0d691f8ba3a43b0f26a8598807cbb33.jpg"/> <img src="images/p01_3eb58248add526bf5d1305da4b24a214f7b82eed672759666cf4080430f523b1.jpg"/></td></tr><tr><td colspan="2">将每个节点的孩子视为以单链表存储的线性表而n个节点又组成另一个基于顺序表的线性表</td></tr><tr><td colspan="2">优点:寻找孩子方便缺点:寻找双亲需要遍历整个结构</td></tr><tr><td rowspan="3">孩子兄弟表示法</td><td colspan="2"></td></tr><tr><td colspan="2">对树的每个节点,按照“左孩子右兄弟”的原则转换为二叉树并用二叉链表存储</td></tr><tr><td colspan="2">优点:方便地实现树转换为二叉树的操作,寻找孩子方便缺点:寻找双亲需要遍历整个结构</td></tr><tr><td rowspan="2">森林和树的转换</td><td rowspan="2">树&lt;--&gt;二叉树</td><td colspan="2"></td></tr><tr><td colspan="2">左孩子右兄弟</td></tr><tr><td rowspan="2">森林和树的转换</td><td rowspan="2">森林&lt;-&gt;二叉树</td><td colspan="2"><img src="images/p01_4d07c18cef7f575833cb54eb4eb95b7c864b2623f72a9e130fd8b21d669ab988.jpg"/></td></tr><tr><td colspan="2">将森林中的每棵树都转换成二叉树将森林中的第二棵树根视为第一棵树根的右兄弟将森林中的第三棵树根视为第二棵树根的右兄弟...以此类推</td></tr><tr><td rowspan="4">树的遍历</td><td rowspan="2">先根遍历</td><td colspan="2">先访问根,再依次遍历根的每棵子树</td></tr><tr><td colspan="2"><img src="images/p01_61b3d9eb63fcf40dd458bc621fdf6e2ff1859029cbb96bd40d4a639db2ec12f4.jpg"/></td></tr><tr><td rowspan="2">后根遍历</td><td colspan="2">先依次遍历根的每棵子树,再访问根</td></tr><tr><td colspan="2"><img src="images/p01_ff320ab02763f7474b78f9f681e6e7e6dc4898ced0736007deb347c91b1847d0.jpg"/></td></tr><tr><td rowspan="4">森林的遍历</td><td rowspan="2">先序遍历</td><td colspan="2">访问森林中第一棵树的根节点先序遍历第一棵树的根节点的子树森林先序遍历除去第一棵树之后剩余的树构成的森林</td></tr><tr><td colspan="2"><img src="images/p01_2d13788d409d12d118f49f16394fb8e250136b665d3044f34dcc36a6080d5ba4.jpg"/>[IMAGE]</td></tr><tr><td rowspan="2">后(中)序遍历</td><td colspan="2">后序遍历第一棵树的根节点的子树森林访问森林中第一棵树的根节点后序遍历除去第一棵树之后剩余的树构成的森林</td></tr><tr><td colspan="2"><img src="images/p01_2ff7a69e9a16f287a4bab83a06a592f68477551cac873ab2803c6ffc59c10bff.jpg"/><img src="images/p01_1e58896282ebd73e99d9fb5290d56b77d578602603efe24b080cf0cbd6828e33.jpg"/></td></tr><tr><td rowspan="4">遍历关系</td><td>树</td><td>二叉树</td><td>森林</td></tr><tr><td>先根遍历</td><td>先序遍历</td><td>先序遍历</td></tr><tr><td>后根遍历</td><td>中序遍历</td><td>后(中)序遍历</td></tr><tr><td colspan="3">如何读表:【对森林进行后序遍历】等于【对森林对应的二叉树进行中序遍历】</td></tr></table>

## 5.2 二叉树

<table><tr><td rowspan="5">定义</td><td colspan="4">二叉树是n(n≥0)个节点的有限集,它或为空树,或为非空树</td></tr><tr><td colspan="4">有且仅有一个称之为根的节点</td></tr><tr><td colspan="4">除根节点以外的其余节点可分为m(m&gt;0)个互不相交的有限集T1,T2,分别称为T的左子树和右子树,且T1和T2本身又都是二叉树</td></tr><tr><td colspan="4">二叉树每个节点至多只有两个孩子,即二叉树中不存在度大于2的节点</td></tr><tr><td colspan="4">二叉树的子树有左右之分,其次序不能任意颠倒</td></tr><tr><td rowspan="3">性质</td><td colspan="4">在二叉树第l层上至多有2l-1个节点</td></tr><tr><td colspan="4">深度为k的二叉树至多有2k-1个节点</td></tr><tr><td colspan="4">对任何一棵二叉树T,如果其叶子节点数为n0,度为2的节点数为n2,则n0=n2+1</td></tr><tr><td rowspan="11">特殊形态的二叉树</td><td rowspan="2">满二叉树</td><td colspan="3"><img src="images/p01_f7bfea7d597095d5fd8494b600d8f3d427d7629ce965ba96aa11a53a43b6ec4e.jpg"/></td></tr><tr><td colspan="3">深度为k且含有2k-1个节点的二叉树(即在深度k塞下最多节点)</td></tr><tr><td rowspan="9">完全二叉树</td><td colspan="3"><img src="images/p01_de6a22f0dde3977acd4382c2ce646265c618fd8099a035f676eb4eb42792fe1b.jpg"/> <img src="images/p01_edc9612c49d68419f81ba0fd21b9588dd407ac12355d79e83801af9de5013d06.jpg"/>完全二叉树 不是完全二叉树</td></tr><tr><td rowspan="2">定义</td><td colspan="2">深度为k的、有n个节点的二叉树,当且仅当其每一个节点都与深度为k的满二叉树中编号从1至n的节点一一对应时,称之为完全二叉树</td></tr><tr><td colspan="2">即同深度满二叉树,或者最下层从右往左删除节点以后的满二叉树</td></tr><tr><td rowspan="6">性质</td><td colspan="2">叶子节点只可能在层次最大的两层出现</td></tr><tr><td colspan="2"><img src="images/p01_e6aeb7bef523ed14b7fc9d7c1c3e83ef14c75ea614d9d8d8fc68dbf8be833f4d.jpg"/>对任一节点,若其右分支下的子孙的最大层次为l则其左分支下的子孙的最大层次必为l或l+1</td></tr><tr><td colspan="2">具有n个节点的完全二叉树的深度为 $\lceil log_2(n+1) \rceil$ 或 $\lfloor log_2n \rfloor + 1$ </td></tr><tr><td rowspan="3">如果对一棵有n个节点的完全二叉树的节点按层序编号则对任一节点l</td><td>如果l=1,则节点l是二叉树的根,无双亲如果l&gt;1,则其双亲是节点l/2l</td></tr><tr><td>如果2l&gt;n,则节点i无左孩子(节点i为叶子节点)否则其左孩子是节点2i</td></tr><tr><td>如果2l+1&gt;n,则节点i无右孩子否则其右孩子是节点2l+1</td></tr><tr><td rowspan="2">顺序存储</td><td colspan="4">用一组连续的存储单元依次自上而下、自左至右存储完全二叉树上的节点</td></tr><tr><td colspan="4">适用于完全二叉树和满二叉树</td></tr><tr><td rowspan="2">顺序存储</td><td colspan="4"><img src="images/p01_a5c89c0bc72958cf8e362cb60380e1685c8d67436fad3cfbde86f443741816e4.jpg"/> <img src="images/p01_60b9aa81ae27ec5f7e516d86437826feab11c4793271fd436fb82bf820c4f13e.jpg"/> _为了让数组下标能够反映二叉树中节点之间的逻辑关系,需要存储空节点,因此不适合一般二叉树</td></tr><tr><td colspan="4">建议从数组下标1开始存储,从而让数组下标和节点编号一一对应而数组下标0可用来存储节点总数量</td></tr><tr><td rowspan="3">链式存储</td><td colspan="4"><img src="images/p01_5c08a8be277b4bc2eab4408d323787f9abb9f3e6c5e086a102def2b61236d971.jpg"/> <img src="images/p01_b38e76fefea73ba298f9461d35c49aac9125580e897b72f346338e44fbfc54b0.jpg"/></td></tr><tr><td colspan="4">二叉链表节点包含三个域:数据域data、左指针域lchlld、右指针域rchlld</td></tr><tr><td colspan="4">n个节点的二叉链表有n+1个空链域</td></tr><tr><td rowspan="2">遍历</td><td rowspan="2">先序</td><td rowspan="2">递归</td><td colspan="2">void PreOrder(BiTree T){if(T!=NULL){visit(T);PreOrder(T-&gt;lchild);PreOrder(T-&gt;rchild);}}</td></tr><tr><td colspan="2"><img src="images/p01_bb1ee069eda91ad6ca5909412cc6708bd9d230eca198239f3294c60113f1380c.jpg"/></td></tr></table>

![](images/p01_9e9d4ae6765b737fddebf8e5e6d02113c93f40742cb551151d4683e1df989276.jpg)

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="3">遍历</td><td rowspan="2">中序</td><td rowspan="2">递归</td><td>void InOrder(BiTree T){if(T!=NULL){InOrder(T-&gt;lchild);visit(T);InOrder(T-&gt;rchild);}</td></tr><tr><td><img src="images/p01_3ac9b5b5327127bb3619c9567591ba6849f76afa53680c7d56d815279b131140.jpg"/></td></tr><tr><td>中序</td><td>非递归</td><td>void InOrder(BiTree T){InitStack(S);BiTree p=T;while(p||lIsEmpty(S)){if(p){Push(S,p);p=p-&gt;lchild;}else{Pop(S,p);visit(p);p=p-&gt;rchild;}</td></tr></table>

BOK408-数据结构知识点还是.

<table><tr><td>遍历</td><td>中序</td><td>非递归</td><td></td></tr><tr><td rowspan="2">遍历</td><td rowspan="2">后序</td><td rowspan="2">递归</td><td>void PostOrder(BiTree T){if(T!=NULL){PostOrder(T-&gt;lchild);PostOrder(T-&gt;rchild);visit(T);}</td></tr><tr><td></td></tr><tr><td>遍历</td><td>后序</td><td>非递归</td><td>void PostOrder(BiTree T){ InitStack(S); BiTree p=T; BiTree r=NULL; while(p||!IsEmpty(S)){ //p非空或栈非空 if(p){ //若p非空 Push(S,p); p=p-&gt;lchild; } else{ //若p空 GetTop(S,p); //令p指向栈顶元素 if(p-&gt;rchild&amp;&amp;p-&gt;rchild=r) //若p的右孩子存在且未被访问过 p=p-&gt;rchild; else{ Pop(S,p); visit(p-&gt;data); r=p; //令r指向刚输出的元素 p=NULL; }} }}</td></tr></table>

## BOK408-数据结构知识点速查手册

![](images/p01_1a2e50fa2d25909306d4a5dd6e8420ef594555c7db188ee86d8d5e5f543bbc9a.jpg)

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="2">遍历</td><td rowspan="2">层次</td><td>void LevelOrder(BiTree T){ InitQueue(Q); BiTree p; EnQueue(Q,T); while(!IsEmpty(Q)){ DeQueue(Q,p); visit(p); if(p-&gt;lchild!=NULL) EnQueue(Q,p-&gt;lchild); if(p-&gt;rchild!=NULL) EnQueue(Q,p-&gt;rchild);}</td></tr><tr><td></td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="2">构造二叉树</td><td>中序+先序</td><td><img src="images/p01_3ba887f221e3c1c26e586e5799949d735a62b849beeafce428b7a892a14a9a44.jpg"/> <img src="images/p01_a4a04bb35261ca758f4ed9db36ebce99fd1942659f36c8b6c6b9f04ca7b563fd.jpg"/>1 先序 2 1 5 4 3 6中序 5 1 2 4 6 3<img src="images/p01_d1706fe2e1e21cab832e777597cba40dd48c042999a6fc3e0903ce2b38a26f60.jpg"/> <img src="images/p01_9a5040965db30437d1142a3eac2ec25801dafa072d59e48b8d9bff891d448104.jpg"/>2 先序 4 3 6中序 4 6 3</td><td><img src="images/p01_a4a04bb35261ca758f4ed9db36ebce99fd1942659f36c8b6c6b9f04ca7b563fd.jpg"/> <img src="images/p01_4ea4ac2fb4ae475a8dda42e566ccff8f2b8482d43398453a09b5df4f311078dc.jpg"/> <img src="images/p01_9a5040965db30437d1142a3eac2ec25801dafa072d59e48b8d9bff891d448104.jpg"/> 3 66 3</td></tr><tr><td>中序+后序</td><td><img src="images/p01_841e6623a40155e504886de244ce081186394e13a0b87715ee3cf3af1ff0254d.jpg"/> <img src="images/p01_1c1a4d615c529360a1e3a79f21cd75770c33ab35c89deb703258f9a18be897a4.jpg"/>1 后序 2 1 5 4 3 6中序 5 1 2 4 6 3<img src="images/p01_6b208cd655613a1ad03110720d074e30fdcddccb43499d7809f9d4e6075405f7.jpg"/> <img src="images/p01_af4b4109fc38ac46f20ba23f1232986d1926fd1fa19ce05a1607e70701eaad7f.jpg"/>3 后序 2 1 5中序 5 1 2</td><td><img src="images/p01_1c1a4d615c529360a1e3a79f21cd75770c33ab35c89deb703258f9a18be897a4.jpg"/> 2 后序 2 1 5 4中序 5 1 2 4</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="6">构造二叉树</td><td rowspan="6">中序+层序</td><td colspan="6"><img src="images/p01_3223a5ffe6ca763c525078cf0f833d6ea10b5c4f0b9f000b181eac9d682e45b1.jpg"/></td><td colspan="6"><img src="images/p01_571941ba20f9d783c5d9595853067b1b751ae4fb2f45e49c611a84af3977e80a.jpg"/></td></tr><tr><td rowspan="2">1 层序 中序</td><td colspan="5">2 1 4 5 3 6</td><td rowspan="2">2 层序 中序</td><td colspan="5">1 4 5 3 6</td></tr><tr><td colspan="5">5 1 2 4 6 3</td><td>5 1</td><td colspan="4">4 6 3</td></tr><tr><td colspan="6"><img src="images/p01_5f2bbadbeb1052d0c89554100c9d4b6a4c1f1211ca0e0f1fcaf3cb73cbf223cc.jpg"/></td><td colspan="6"><img src="images/p01_5660c49bbd2a2c52f3750ebef7511e1174c705652071202034589df525ba1f39.jpg"/></td></tr><tr><td rowspan="2">3 层序 中序</td><td colspan="5">4 3 6</td><td rowspan="2">4 层序 中序</td><td colspan="5">3 6</td></tr><tr><td colspan="5">4 6 3</td><td colspan="5">6 3</td></tr></table>

## 5.3 线索二叉树

<table><tr><td rowspan="9">定义</td><td colspan="5">遍历可以以一定规则将二叉树的节点排列成一个线性序列,对一个非线性结构进行线性化操作使除第一个和最后一个节点外的所有节点在这些线性序列中有且仅有一个直接前驱和直接后继</td></tr><tr><td colspan="5">引入线索二叉树是为了加快查找节点的前驱和后继</td></tr><tr><td colspan="5">如果节点有左子树,lchlld指向左孩子;否则指向其前驱如果节点有右子树,rchlld指向右孩子;否则指向其后继</td></tr><tr><td colspan="5"></td></tr><tr><td>lchlld</td><td>LTag</td><td>data</td><td>RTag</td><td>rchild</td></tr><tr><td colspan="5"></td></tr><tr><td rowspan="2">标志域的含义</td><td colspan="3">LTag=0,lchlld域指示节点的左孩子</td><td>LTag=1,lchild域指示的是前驱</td></tr><tr><td colspan="3">RTag=0,rchlld域指示节点的右孩子</td><td>RTag=1,rchild域指示的是后继</td></tr><tr><td colspan="5">线索二叉树是一个物理结构</td></tr><tr><td>结构体</td><td colspan="5">typedef struct ThreadNode{ElemType data;struct ThreadNode *lchild,*rchild;int ltag,rtag;}ThreadNode,*ThreadTree;</td></tr><tr><td rowspan="2">线索化</td><td colspan="5">线索化就是在遍历的过程中修改空指针</td></tr><tr><td>先序线索化</td><td colspan="4">ThreadNode *pre=NULL;void PreThread(ThreadTree T){if(T!=NULL){visit(T);if(T-&gt;ltag==0)PreThread(T-&gt;lchild);if(T-&gt;rtag==0)PreThread(T-&gt;rchild);} }void visit(ThreadNode *p){if(p-&gt;lchild==NULL){p-&gt;lchild=pre;p-&gt;ltag=1;} if(pre!=NULL&amp;pre-&gt;rchild==NULL){pre-&gt;rchild=p;pre-&gt;rtag=1;} pre=p;}</td></tr><tr><td>线索化</td><td>先序线索化</td><td></td><td></td><td colspan="2"></td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td>线索化</td><td>中序线索化</td><td></td><td></td><td></td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="2">线索化</td><td>中序线索化</td><td></td></tr><tr><td>后序线索化</td><td>ThreadNode *pre=NULL;void PostThread(ThreadTree T){if(T!=NULL){PostThread(T-&gt;lchild);PostThread(T-&gt;rchild);visit(T);}void visit(ThreadNode *p){if(p-&gt;lchild==NULL){p-&gt;lchild=pre;p-&gt;ltag=1;}if(prel=NULL&amp;&amp;pre-&gt;rchild==NULL){pre-&gt;rchild=p;pre-&gt;rtag=1;}pre=p;}</td></tr></table>

## BOK408-数据结构知识点速查手册

![](images/p01_1e8d892628e340a652a55c740315826a93d3c6d99ff809494a01893d4cb9e32a.jpg)

## BOK408-数据结构知识点速查于加

<table><tr><td>线索化</td><td>后序线索化</td><td></td><td></td><td></td></tr></table>

## 5.4 哈夫曼树及编码

<table><tr><td rowspan="6">概念</td><td>路径</td><td>从树中一个节点到另一个节点之间的分支构成这两个节点之间的路径</td></tr><tr><td>路径长度</td><td>路径上的分支数目称作路径长度</td></tr><tr><td>树的路径长度</td><td><img src="images/p01_00199a47530e936e25860ba0f60dca61a602f1062affdd4174e02c898569700e.jpg"/>2+3+3+1-9从树根到每一叶子节点的路径长度之和</td></tr><tr><td>权</td><td>赋于某个实体的一个量,是对实体的某个或某些属性的数值化描述</td></tr><tr><td>节点的带权路径长度</td><td><img src="images/p01_933f66ce601609369535c36626f6029b54ded3708fc970581ac521274194f574.jpg"/>从该节点到根之间的路径长度与节点上权值的乘积</td></tr><tr><td>树的带权路径长度WPL</td><td><img src="images/p01_0809aa805200128a2e36bf9fe14cedb5e1c92e48b67403953b059d3bf9765a55.jpg"/>WPL=14+9+12+5=40树中所有叶子结点的带权路径长度之和</td></tr><tr><td rowspan="7">定义</td><td rowspan="2">哈夫曼树</td><td>拥有最小树带权路径长度的二叉树即为哈夫曼树</td></tr><tr><td>哈夫曼树可以推广至m叉树</td></tr><tr><td rowspan="2">定长编码</td><td>对每个字符都用相等长度的二进制位表示</td></tr><tr><td><img src="images/p01_58f2dfc2d14adc5c05805fa27788fdd1d2fafa73a4f8d712a278412edf235990.jpg"/>每个字符都在二叉树的同一层</td></tr><tr><td>前缀编码</td><td>任何一个编码都不是其他编码的前缀时,这种编码方案就被称为前缀编码</td></tr><tr><td rowspan="2">哈夫曼编码</td><td>根据哈夫曼树,可以对树中叶子结点进行哈夫曼编码,即对各结点的左右分支标记为0、1,从根到叶子结点的路径上用分支标记组成的序列作为该叶结点字符的编码,即哈夫曼编码</td></tr><tr><td>哈夫曼编码一定是前缀编码</td></tr><tr><td rowspan="6">性质</td><td rowspan="6">哈夫曼树</td><td>哈夫曼树的WPL最小</td></tr><tr><td>若有n个节点,则在哈夫曼树的构造过程中,新建了n-1个节点最终所得到的节点总数为2n-1</td></tr><tr><td>由于哈夫曼树只有度为0和2的节点,不存在度为1的节点,所以n=n0+n2</td></tr><tr><td>权值越小的节点离根越远,所以权值最高的字符拥有最短的编码</td></tr><tr><td>同一组节点构造出的哈夫曼树不唯一(左右孩子可以交换次序)但各哈夫曼树的带权路径长度WPL相同且为最优</td></tr><tr><td>有相同权值节点时构造出的哈夫曼树不唯一但WPL必然相同且为最优</td></tr><tr><td rowspan="2">计算WPL</td><td>用公式</td><td><img src="images/p01_576622b26e6f17ef30cfd1ce59dbffea97efd04d2341705f5c3ba73ec15c5298.jpg"/>WPL=10+9+12+10=41</td></tr><tr><td>WPL=非叶节点权值之和</td><td><img src="images/p01_812813bf4c57ae9ca0ca286df59330e935d6732b3f6e15637d16e32634ba3734.jpg"/>WPL=7+12+22=41</td></tr><tr><td rowspan="3">构造哈夫曼树</td><td colspan="2">1.根据给定的n个权值{w1, w2, ..., wn},构造n棵只有根节点的二叉树,这n棵二叉树构成森林F</td></tr><tr><td colspan="2"><img src="images/p01_92d9fadbaa172090abbfa9d1312e6218a4f7170e705934d15766bdfab96b0348.jpg"/>5 6 7森林F2.在森林F中选取两棵根节点的权值最小的树作为左右子树构造一棵新的二叉树,且置新的二叉树的根节点的权值为其左、右子树上根节点的权值之和</td></tr><tr><td colspan="2"><img src="images/p01_292863c69e8bf13739fac826f08333052b80fa4b85fef1465079c71f4c2ca5a8.jpg"/>5 6 7森林F3.在森林F中删除这两棵树,同时将新得到的二叉树加入F中</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td>构造哈夫曼树</td><td><img src="images/p01_0612e4b48e187c72111b0798335552da04ead53e498313e2ff9d97a7c19e064a.jpg"/>森林F<img src="images/p01_59ad56e1856e0dbd277ed56a5e8c898627c127957f0ae41401e1d90c03bd4b03.jpg"/><img src="images/p01_115f117c7f84145b895c3d329eb2fe3fe4a3058d849b7440deb364a00fd62c64.jpg"/>哈夫曼树4.重复2和3,直到F只含一棵树为止,这棵树即为哈夫曼树</td></tr></table>

## 5.5 并查集

<table><tr><td rowspan="4">定义</td><td colspan="2">并查集用于处理一些不交集的合并及查询问题</td></tr><tr><td>Initial(S)</td><td>将集合S中的每个元素都初始化为单元素子集合</td></tr><tr><td>Find(S,x)</td><td>查询某个元素属于哪个集合,通常是返回集合内的一个代表元素(根)这个操作是为了判断两个元素是否在同一个集合中</td></tr><tr><td>Union(S,root1,root2)</td><td>将两个集合合并为一个</td></tr><tr><td rowspan="4">存储</td><td colspan="2"><img src="images/p01_93926b2791e72baeb42e9647f1c1cbf74e63f53e6664345e2b7362774b38b968.jpg"/> <img src="images/p01_c1eec259dff6e7da82b69a1a28bd350bd28ffb4c688762caeb237021606791eb.jpg"/></td></tr><tr><td colspan="2">并查集用双亲表示法存储</td></tr><tr><td colspan="2">数组下标对应节点编号</td></tr><tr><td colspan="2">存储内容为父节点的编号</td></tr><tr><td rowspan="5">基本操作</td><td rowspan="2">Initial(S)初始化</td><td>#define MAXSIZE 10void Initial(int S[]) {for(int i=0;i&lt;MAXSIZE;i++)s[i]=-1;}</td></tr><tr><td><img src="images/p01_f7f16d9142f9389589eb7468b8e6fd62f589724f4fe0af3b4b3268fb1539d561.jpg"/> <img src="images/p01_3395699d38a596b10f3dd640b24e16b0c2c242e072dda28d91b48c3ff877fa36.jpg"/> ...... 存储内容-1-1-1-1-1↓数组下标 0 1 2 3 4</td></tr><tr><td rowspan="3">Find(S,x)查找</td><td>int Find(Int S[],int x){while(S[x]&gt;=0)x=S[x];return x;}</td></tr><tr><td><img src="images/p01_5654c1c46f0392ab79f5fe27ad8f14415983f8274738dee37fa65c513a24b699.jpg"/> <img src="images/p01_f8249575823a630c8fb982f190caa9f7fae236ed251a69b3578315eef01ed809.jpg"/> <img src="images/p01_95d6d19c9d1e53ad7360dd9d81c7726a5e82bca1f6a63659562e18d76be97c4d.jpg"/> 存储内容-1 0 0 0 3数组下标 0 1 2 3 41假设传入参数为S[5],x=4 2S[4]&gt;0,所以x~S[4]=3<img src="images/p01_b2e20d7cebdccc7416b226e2f414e0c500c6d1f35f7afd1053a4d2293a88dee3.jpg"/> <img src="images/p01_c89f84f4b4f77b714db617dd4164cbd2a24a618d56f5a03c14af1851a238118e.jpg"/> <img src="images/p01_6d6c360292f8edf5d5c22d136bc5b82b2301d95b06dfccc43ea27d0c3ac451cc.jpg"/> 存储内容-1 0 0 0 3数组下标 0 1 2 3 42S[3]&gt;0,所以x~S[3]=0 2S[0]&lt;0,所以返回x=0</td></tr><tr><td>时间复杂度O(d),d为树的深度</td></tr><tr><td rowspan="6">基本操作</td><td rowspan="6">查找的优化(路径压缩)</td><td>int Find(int S[],int x){int root=x;while(S[root]&gt;=0)root=S[root];while(x!=root){int t=S[x];S[x]=root;x=t;}return root;}</td></tr><tr><td><img src="images/p01_d1307d05ed2894e24885e264bb98592a309ed8b09f973f900b20b4f520a9b930.jpg"/> 存储内容-1 0 0 2 3 数据下标 0 1 2 3 4 1假设传入参数为S[5],x=4 <img src="images/p01_a9d9fd80e7cbb7c57a0fbade97b07e4ad0f30d06f6ad8f8e1e654c6b995e235a.jpg"/> 存储内容-1 0 0 2 3 数组下标 0 1 2 3 42root=4,S[root]=S[4]&gt;=0,所以[root=S[root]=S[4]=3</td></tr><tr><td><img src="images/p01_e3e049d60c651a5374dabefd1f5676195e1691d5e4e63e4edf027e25851d1dbc.jpg"/> 存储内容-1 0 0 2 3 数据下标 0 1 2 3 4 <img src="images/p01_ad1a27bd0673de3f460fa0b0d9e7574c6ad55f2b4a0640e6dc471901c71eb290.jpg"/> 存储内容-1 0 0 2 3 数组下标 0 1 2 3 43S[root]=S[3]&gt;=0,所以[root=S[root]=S[3]=2 4S[root]=S[2]&gt;=0,所以[root=S[root]=S[2]=0</td></tr><tr><td><img src="images/p01_443d70224df42718124b0782ba0a73531e9e27e66dc01cf1d838e9cc21c29724.jpg"/> 存储内容-1 0 0 2 0]数组下标 0 1 2 3 4 <img src="images/p01_97a053d886ca90b65f530bf211e9764722bcf4c833acefac86905f6d9ad5bfd0.jpg"/> 存储内容-1 0 0 0 0 数组下标 0 1 2 3 45S[root]=S[0]&lt;0,并且x=4≠root=0t=S[4]=3,S[4]=root=0,x=3 6x=3≠root=0t=S[3]=2,S[3]=root=0,x=2 /</td></tr><tr><td><img src="images/p01_fb6ff31469d402b50189114bd8f108e0fcf62f1d1835c8e498efee3ea3b92854.jpg"/> <img src="images/p01_2e0c03c7f0e778049511266a1663f05c2287325dc96fff71f952537976897f6a.jpg"/> <img src="images/p01_a18e0b338e1bc68e234d919e4c833cf632c6fc2a928f676afe2a15aaf4d34632.jpg"/> 存储内容-1 0 0 0 0 数组下标 0 1 2 3 47x=2≠root=0t=S[2]=0,S[2]=root=0,x=0 6x=0=root=0返回root=0</td></tr><tr><td>把整个查找路径中经过的节点全都挂在根节点下面,方便以后查找</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="7">基本操作</td><td rowspan="3">Union(S,root1,root2)合并</td><td>void Union(int S[],int root1,int root2){if(root1=root2)return;S[root2]=root1;}</td></tr><tr><td><img src="images/p01_5473dfdb458b8d7d5b6fe651ab842c55a5cbb2eb596ada44a03e2969a2174b09.jpg"/> 存储内容-1 0 0 0 3 -1 5数组下标 0 1 2 3 4 5 61假设传入参数为S[7],root1=5,root2=0<img src="images/p01_30a2568c8301a4fc17464321bbf13a7e1c39cfbbf99e338c8dd794282ed04699.jpg"/></td></tr><tr><td>时间复杂度O(1)</td></tr><tr><td rowspan="4">合并的优化(小集合合并到大集合)</td><td>void Union(int S[],int root1,int root2){if(root1=root2) return;if(S[root2]&gt;S[root1]){S[root1]=S[root1]+S[root2];S[root2]=root1;}else{S[root2]=S[root1]+S[root2];S[root1]=root2;}</td></tr><tr><td>根节点数组值的绝对值为本集合元素的个数</td></tr><tr><td><img src="images/p01_ee772017acd9a44817922c9530eae61993db0ad8a50044211bd38314e53df2b3.jpg"/> <img src="images/p01_795e710d93afdf2150a0db35c6f34b369f5358c0154132118e4b82aabd55d306.jpg"/>1假设传入参数为S[7],root1=5,root2=0<img src="images/p01_f7371d24da3b81b578266a9522dc17ed8f82be97d82800e0e9da2ffd3ebbd823.jpg"/> <img src="images/p01_5c0b238641c1a4c0b2d99758c87ab4e7e3c4b159a5e0e6dd68dd6c23e09804f1.jpg"/>2S[root2]-S[0]=-5-S[root1]-S[5]=-2S[root2]-S[0]-S[root1]+S[root2]-S[5]+S[0]=-2.5=-7修改合并后的集合节点个数S[root1]-S[5]-root2=0将小集合挂在大集合下</td></tr><tr><td>合并后的集合树深度不超过 $\lfloor \log_{2}n \rfloor + 1$ </td></tr></table>

6 图

<table><tr><td rowspan="19">定义</td><td rowspan="4">G=(V,E)</td><td colspan="2">V-&gt;Vertex,顶点的有穷非空集合</td></tr><tr><td colspan="2">E-&gt;Edge,边的有穷集合,可以为空</td></tr><tr><td>|V|</td><td>顶点数</td></tr><tr><td>|E|</td><td>边数</td></tr><tr><td>无向图</td><td colspan="2">顶点x和y之间的边是无序的,(x,y)和(y,x)指的是同一条边</td></tr><tr><td>有向图</td><td colspan="2">顶点x和y之间的边是有序的,,和指的是两条不同的边</td></tr><tr><td rowspan="4">度</td><td colspan="2">顶点v的度指的是的和顶点v相关联的边的数目,记为TD(v)</td></tr><tr><td>入度</td><td>以顶点v为弧头的弧的数目,记为ID(v)</td></tr><tr><td>出度</td><td>以顶点v为弧尾的弧的数目,记为OD(v)</td></tr><tr><td colspan="2">度=入度+出度,即TD(v)=ID(v)+OD(v)</td></tr><tr><td>子图</td><td colspan="2">假设有两个图G=(V,E)和G&#x27;=(V&#x27;,E&#x27;),如果V&#x27;cV,E&#x27;cE,则称G&#x27;为G的子图</td></tr><tr><td rowspan="3">完全图</td><td colspan="2">让图中的边数达到最大,使顶点拥有最多的边</td></tr><tr><td>无向图</td><td>n(n-1)具有2条边</td></tr><tr><td>有向图</td><td>具有n(n-1)条边</td></tr><tr><td rowspan="2">连通</td><td colspan="2">无向图G中,如果从顶点x到顶点y有路径,则称x和y是连通的</td></tr><tr><td colspan="2">有路径不一定是直接有边(x与y连通)</td></tr><tr><td rowspan="2">连通图</td><td colspan="2">无向图G中,如果任意两个顶点都是连通的,则称G是连通图</td></tr><tr><td colspan="2">只有单个顶点的图也属于连通图</td></tr><tr><td>连通分量</td><td colspan="2">x-1-2-y 连通图只有1个连通分量 非连通图有多个连通分量 无向图G中的极大连通子图称为图G的连通分量</td></tr></table>

<table><tr><td rowspan="13">定义</td><td rowspan="4">极大连通子图(连通分量)</td><td><img src="images/p01_d0184865f6a93d2140ff75a242fbd4b36154f041afcab5be886a1feead0b82a0.jpg"/> <img src="images/p01_efdb65e9dbf5f204388687b9cc638fa37ed4d8868ccbcc7f3cc6750ea74d746f.jpg"/>图 所有极大联通子图</td></tr><tr><td>拥有原图的部分或全部顶点</td></tr><tr><td>顶点数固定时,边数达到顶点能承受的最大数量</td></tr><tr><td>能连通的点边都放在一个连通子图中,使它足够大</td></tr><tr><td rowspan="4">极小连通子图</td><td><img src="images/p01_119248f96bf89bc3f47a5574497e92ff4120e6871971a686e76238f1a856b2ce.jpg"/> <img src="images/p01_8725b3808682dfae2d5e56b17fcf546690d78006d8457d2261bcab03cb6e738d.jpg"/>图 部分极小联通子图</td></tr><tr><td>拥有原图的部分或全部顶点</td></tr><tr><td>在保证连通的情况下,边数可以达到的最小数量</td></tr><tr><td>一个单独的顶点可以被认为是一种特殊情况下的连通子图,但它不符合极小连通子图的常规定义,因为后者强调的是通过边的最小化选择保持子图的连通性,在更一般的讨论中,当讨论极小连通子图时,通常是指包含两个或更多顶点的子图,这些顶点通过边以某种最小的方式连接,保持了子图的连通性</td></tr><tr><td rowspan="3">强连通图</td><td><img src="images/p01_3fd22174f579f937299b649e32fb037609489b65ff9d50d0e68a917b5ce60b23.jpg"/></td></tr><tr><td>有向图G中,如果每一对顶点之间都存在路径,则称G是强连通图</td></tr><tr><td>由于弧是有方向的,所以每两个顶点必须有反向的两条路径才能称为强连通</td></tr><tr><td rowspan="2">强连通分量</td><td><img src="images/p01_638cf0c23a8a6c159d5917f69e02b68524d50477254a338a62b232fc57b9be50.jpg"/> <img src="images/p01_556bdd4b36f4e19b38ebf1c1f7baa9f85354cce36261f257f5ab1f07b0c81c86.jpg"/>图 强连通分量</td></tr><tr><td>有向图G中的极大强连通子图称为图G的强连通分量</td></tr></table>

BOK408-数据结构知识点速查手册

<table><tr><td rowspan="14">定义</td><td rowspan="4">生成树</td><td colspan="2"><img src="images/p01_b58e0b5ab5622bc8b5230a0f433cc015ba9611b6441d88aa581d6c6d06d9041b.jpg"/> <img src="images/p01_eb360cb9d328131f19588bd0b84b2645dc6856ab070314dd3fb1b7b80ca56113.jpg"/></td></tr><tr><td colspan="2">无向连通图中一个包含图中全部顶点的极小连通子图</td></tr><tr><td colspan="2">假设顶点数为n,那么生成树一定有n-1条边,反之不对</td></tr><tr><td colspan="2">再加一条边,图中出现环;再删一条边,图不连通</td></tr><tr><td rowspan="3">有向树和生成森林</td><td colspan="2"><img src="images/p01_e8bce078f1fc6fc983bb0d5707a7c4385c2a3373565cf49e0fb53dcabc2c38e2.jpg"/> <img src="images/p01_99f40a0885d102b0e8c7fa5af1a72eafa223ff50bc056fcfa62fc56b08e01e70.jpg"/>一个有向图 对应的生成森林</td></tr><tr><td colspan="2">有一个顶点的入度为0(不是在原图中找一个入度为0的点,而是选择一个点,删除它的所有入度),其余顶点的入度均为1(同理)的有向图</td></tr><tr><td colspan="2">一个有向图的生成森林是由若干棵有向树组成,包含图中所有顶点但只有足以让构成若干棵不相交的有向树的弧</td></tr><tr><td rowspan="2">简单图</td><td colspan="2">不存在重复的边</td></tr><tr><td colspan="2">不存在顶点到自身的边</td></tr><tr><td>权</td><td colspan="2">每条边/弧上具有某种含义的数值</td></tr><tr><td>网</td><td colspan="2">带权的图</td></tr><tr><td>路径</td><td colspan="2">顶点序列</td></tr><tr><td>路径长度</td><td colspan="2">一条路径上经过的边或弧的数目</td></tr><tr><td>回路/环</td><td colspan="2">第一个顶点和最后一个顶点相同的路径</td></tr><tr><td rowspan="10">基本操作</td><td>Adjacent(G,x,y)</td><td colspan="2">判断图G是否存在边(x,y)或(y,x)</td></tr><tr><td>Neighbors(G,x)</td><td colspan="2">列出图G中与顶点x邻接的边</td></tr><tr><td>InsertVertex(&amp;G,x)</td><td colspan="2">在图G中插入顶点x</td></tr><tr><td>DeleteVertex(&amp;G,x)</td><td colspan="2">从图G中删除顶点x</td></tr><tr><td>AddEdge(&amp;G,x,y)</td><td colspan="2">若无向边(x,y)或有向边不存在,则向图G中添加</td></tr><tr><td>RemoveEdge(&amp;G,x,y)</td><td colspan="2">若无向边(x,y)或有向边存在,则从图G中删除</td></tr><tr><td>FirstNeighbor(G,x)</td><td colspan="2">求图G中顶点x的第一个邻接点,若有则返回顶点号若x没有邻接点或图中不存在x,则返回-1</td></tr><tr><td>NextNeighbor(G,x,y)</td><td colspan="2">假设图G中顶点y是顶点x的一个邻接点,返回除y外顶点x的下一个邻接点的顶点号,若y是x的最后一个邻接点,则返回-1</td></tr><tr><td>Get_edge_value(G,x,y)</td><td colspan="2">获取图G中边(x,y)或对应的权值</td></tr><tr><td>Set_egde_value(&amp;G,x,y,v)</td><td colspan="2">设置图G中边(x,y)或对应的权值为v</td></tr><tr><td rowspan="16">存储结构</td><td rowspan="16">邻接矩阵</td><td colspan="2"><img src="images/p01_03f81fc9279027ac4bcb0ba2a035abd5a3a768b4f74a222a8423b72bc2274c91.jpg"/><img src="images/p01_3357725790ddcc3ad7147c05bb77160fd32adbcea31c473a6b27045d3fc7fe9b.jpg"/><img src="images/p01_4e136992587a89ffd7c6bf0dcc63bc3ae55d3676e2fc4b135c7839d54b3b2ec8.jpg"/><img src="images/p01_7427238445a0e37f0288bb1bf3c73f8cad8ed3d6b8eed0939127eb3806acdf58.jpg"/></td></tr><tr><td colspan="2"><img src="images/p01_4656bc0f06eed223ec12bce52f1535bae55b7388cb7173673128c0781c2ec0c3.jpg"/><img src="images/p01_cfbf3b26acafc5544dee7f380561113b34e32c5fd3f2145ec23a40994ede654b.jpg"/></td></tr><tr><td colspan="2"><img src="images/p01_b68d049000dd26c9c8283a4e18126de6a9b545070d990292be9a4bc91b95478a.jpg"/><img src="images/p01_7f4326aeab047be08ab1b1dc17661898c62950a174cc8b7f5c0eed3610036dbb.jpg"/></td></tr><tr><td colspan="2">用矩阵表示顶点之间相邻关系</td></tr><tr><td colspan="2">同一个图的邻接矩阵唯一</td></tr><tr><td colspan="2">#define MaxInt 32767#define MVNum 100typedef struct{VerTextype vexs[MVNum];ArcType arcs[MVNum][MVNum];int vexnum,arcnum;}AMGraph;</td></tr><tr><td rowspan="2">无向图</td><td>顶点vl的度=邻接矩阵第l行元素之和=邻接矩阵第l列元素之和</td></tr><tr><td>邻接矩阵是对称的,因此可以压缩存储,仅存上/下三角只需 $\frac{n(n-1)}{2}$ 个空间,但空间复杂度仍为O( $n^2$ )</td></tr><tr><td rowspan="3">有向图</td><td>顶点vl的出度=第l行元素之和</td></tr><tr><td>顶点vl的入度=第l列元素之和</td></tr><tr><td>n个顶点的图需要 $n^2$ 个单元存储边</td></tr><tr><td rowspan="2">优点</td><td>便于判断两个顶点之间是否有边</td></tr><tr><td>便于计算各个顶点的度</td></tr><tr><td rowspan="3">缺点</td><td>不便于增加和删除节点</td></tr><tr><td>不便于统计边的数目,需要遍历邻接矩阵才能统计时间复杂度O( $n^2$ )</td></tr><tr><td>空间复杂度高,只适合稠密图稀疏图会造成空间的浪费</td></tr><tr><td rowspan="18">存储结构</td><td rowspan="18">邻接表</td><td colspan="2">表头节点表 边表</td></tr><tr><td colspan="2">同一个图的邻接表不唯一</td></tr><tr><td rowspan="3">表头节点表</td><td>由所有表头节点以顺序结构的形式存储以便可以随机访问任一顶点的边链表</td></tr><tr><td>表头节点包括数据域data和链域firstarc</td></tr><tr><td>数据域用于存储顶点vi的数据,链域firstarc用于指向链表中第一个节点(也就是与顶点vi邻接的第一个邻接点)</td></tr><tr><td rowspan="3">边表</td><td>由记录顶点间关系的n个边链表组成</td></tr><tr><td>边链表中的边节点包括邻接点域adjvex、数据域info(省略不画)和链域nextarc</td></tr><tr><td>邻接点域adjvex指示与顶点vi邻接的点在图中的位置,数据域info存储和边相关的数据,链域firstarc指示与顶点vi邻接的下一条边的节点</td></tr><tr><td colspan="2">#define MVNum 100typedef struct ArcNode{int adjvex;struct ArcNode *nextarc;OtherInfo info;}ArcNode;typedef struct VNode{VerTexType data;ArcNode *firstarc;}VNode,AdjList[MVNum];typedef struct{AdjList vertices;int vexnum,arcnum;}ALGraph;</td></tr><tr><td rowspan="2">n个顶点e条边的无向图</td><td>n个顶点表节点,2e个边表节点</td></tr><tr><td>顶点vi的度是第i个边表中的节点个数</td></tr><tr><td rowspan="2">n个顶点e条边的有向图</td><td>n个顶点表节点,e个边表节点</td></tr><tr><td>顶点vi的出度是第i个边表中的节点个数但求顶点vi的入度需要遍历各顶点的边表</td></tr><tr><td rowspan="3">优点</td><td>便于增加和删除节点</td></tr><tr><td>便于统计边的数目,按顶点表顺序查找所有边表即可得到边的数目,时间复杂度O(n+e)</td></tr><tr><td>空间效率高,空间复杂度只需O(n+e),适合稀疏图</td></tr><tr><td rowspan="2">缺点</td><td>不便于判断顶点之间是否有边</td></tr><tr><td>不便于计算有向图各个顶点的度</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="14">存储结构</td><td rowspan="7">十字链表</td><td colspan="2">顶点节点</td></tr><tr><td colspan="2">有向图的存储结构</td></tr><tr><td colspan="2">同一个图的十字链表不唯一</td></tr><tr><td colspan="2">空间复杂度O(n+e)</td></tr><tr><td colspan="2">十字链表中,寻找以VI为头和尾的弧都很方便,因此求顶点的出度和入度比较方便</td></tr><tr><td>顶点节点</td><td>顶点节点data firstin firstoutdata用于存放数据firstout指向以data为弧头(data的出度)的第一个顶点firstin指向以data为弧头(data的入度)的第一个顶点</td></tr><tr><td>弧节点</td><td><img src="images/p01_fc231665765e880c929097b518a0dbe2187911d92fcc2874591e806fcc678ada.jpg"/></td></tr><tr><td rowspan="7">邻接多重表</td><td colspan="2"><img src="images/p01_df9c2189d7589e6ed0df050529c1088ec37011e8495f88dbedefdec9a09384cb.jpg"/></td></tr><tr><td colspan="2">无向图的存储结构</td></tr><tr><td colspan="2">同一个图的邻接多重表不唯一</td></tr><tr><td colspan="2">空间复杂度O(n+e)</td></tr><tr><td colspan="2">邻接多重表中,所有依附同一顶点的边串联在同一链表中</td></tr><tr><td>顶点节点</td><td>指向第一条依附于该顶点的边data firstedge存储数据</td></tr><tr><td>弧节点</td><td>图向下一条依附于vex的边锁边时刻的网点的编号2lvs link lvs link (info)图向下一条依附于vex的边锁边时刻的网点的编号1</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="6">遍历</td><td colspan="3">从图中某一顶点出发,按照某种方法对图中所有顶点进行访问且仅访问一次</td></tr><tr><td rowspan="5">深度优先遍历DFS</td><td rowspan="4">基本思路</td><td>从起始节点开始,将其标记为已访问,依次访问每个邻接点,若未被访问则递归地进行DFS,如果所有邻接点都已访问或不存在邻接点,则回溯到上一个节点重复直至所有节点都被访问</td></tr><tr><td>bool visited[MAX_VERTEX_NUM];void DFS(Graph G){for(i=0;i</td></tr><tr><td>if(!visited[i])DFS(G,i);}</td></tr><tr><td>DFS类似于树的先序遍历</td></tr><tr><td>邻接表实现</td><td>void DFS(ALGraph G,int i){visit(i);visited[i]=TRUE;for(p=G.vertices[i].firstarc;p;p-&gt;nextarc){j=p-&gt;adjvex;if(visited[j]==FALSE)DFS(G,j);}</td></tr><tr><td>遍历</td><td>深度优先遍历DFS</td><td>邻接表实现</td><td>同一个图基于邻接表遍历得到的DFS序列不唯一</td></tr><tr><td rowspan="6">遍历</td><td rowspan="6">深度优先遍历DFS</td><td rowspan="2">邻接矩阵实现</td><td>void DFS(MGraph G,int 1){visit(i);visited[i]=TRUE;for{j=0;j</td></tr><tr><td>同一个图基于邻接矩阵遍历得到的DFS序列唯一</td></tr><tr><td rowspan="2">时间复杂度</td><td>邻接矩阵O(n2)</td></tr><tr><td>邻接表O(n+e)</td></tr><tr><td>空间复杂度</td><td>需要递归工作栈,所以O(n)</td></tr><tr><td>判断回路</td><td>创建一个记录节点访问状态的数组visited[],用O表示为访问,1表示正在访问,2表示已访问2.对于图中每个节点,如果未被访问过,则开始进行DFS3.把正在访问的节点标记为正在访问(1),遍历当前节点的所有邻接点,如果邻接点未被访问,递归进行DFS,如果邻接点正在访问(1),则检测到回路。每访问完一个节点,都将其标记为已访问(2)</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="6">遍历</td><td rowspan="6">广度优先遍历BFS</td><td rowspan="5">基本思路</td><td>从起始节点开始,将其标记为已访问并入队从队列中出队一个节点,访问该节点所有未被访问的邻接节点,并将这些节点标记为已访问后入队重复直至队列为空</td></tr><tr><td>bool visited[MAX VERTEX NUM];void BFS(Graph G){for(i=0;i</td></tr><tr><td>visited[i]=FALSE;InitQueueo(Q);for(i=0;i</td></tr><tr><td>if(!visited[i])BFS(G,i);}</td></tr><tr><td>BFS类似于树的层序遍历</td></tr><tr><td>邻接表实现</td><td>void BFS(ALGraph G,int i){visit(i);visited[i]=TRUE;EnQueueo(Q,i);while(!IsEmpty(Q){DeQueueo(Q,v);for(p=G.vertices[v].firstarc;p;p-&gt;nextarc)(w=p-&gt;adjvex;if(visited[w]==FALSE){visit(w);visited[w]=TRUE;EnQueueo(Q,w);}}}</td></tr></table>

![](images/p01_47fdd6b630d5e2a281f32331d88ee64c713713138235ac9f44ee442d3cb98712.jpg)

## BOK408-数据结构知识点迷旦 -

<table><tr><td rowspan="3">遍历</td><td rowspan="3">广度优先遍历BFS</td><td rowspan="2">邻接表实现</td><td>G____NULLvisited[3]true true true图出排列空空空6队列不空,令v等于队头元素2,队头元卖出队012visited[3]true true true图出排列空空空7令w等于p向节点的编号,即w=0012visited[3]true true true图出排列空空空你0已被访问,p向p的后一个节点,p为空,for循环结束012visited[3]true true true图出排列空空空你队列空,结束遍历</td></tr><tr><td>同一个图基于邻接表遍历得到的BFS序列不唯一</td></tr><tr><td>邻接矩阵实现</td><td>void BFS(MGraph G,int i){visit(i);visited[i]=TRUE;EnQueue(Q,i);while(!IsEmpty(Q))(DeQueue(Q,v);for(w=0;w</td></tr><tr><td rowspan="5">遍历</td><td rowspan="5">广度优先遍历BFS</td><td rowspan="2">邻接矩阵实现</td><td></td></tr><tr><td>同一个图基于邻接矩阵遍历得到的BFS序列唯一</td></tr><tr><td rowspan="2">时间复杂度</td><td>邻接矩阵O(n2)</td></tr><tr><td>邻接表O(n+e)</td></tr><tr><td>空间复杂度</td><td>需要辅助队列,O(n)</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="15">应用</td><td rowspan="13"></td><td>定义</td><td>各边代价之和最小的包含图中所有顶点的一个极小连通子图</td></tr><tr><td rowspan="4">性质</td><td>最小生成树的边数=节点数-1</td></tr><tr><td>若原图存在权值相同的边那么该图的最小生成树可能不唯一</td></tr><tr><td>若原图的边权值互不相等,那么该图的最小生成树唯一</td></tr><tr><td>最小生成树中所有边的权值之和是所有生成树中最小的</td></tr><tr><td rowspan="4">Prim</td><td>1.初始时任取一顶点加入树T2.选择一个与当前T中顶点集合距离最近的顶点,并将其顶点和相应边加入T,每次操作后T的顶点数和边数都加一3.直到所有顶点加入T,此时有n-1条边</td></tr><tr><td><img src="images/p01_555ad8807170f3be4f20766c84a5eae42d87a06637f12204818b3e0c208feeac.jpg"/> <img src="images/p01_d7d9f8b1713370e849d9f0d7ba0868f4a0e42a87c3fe890e25f423cc966cc023.jpg"/> <img src="images/p01_85e915620454a40e12bd44daa1c5d895aac2fcc26be46a07e072740ac4250f53.jpg"/> <img src="images/p01_4a026091e6248e8b8f5d3a7d650fb4992959e20b6dcaa595952b14f6f6af71a3.jpg"/> <img src="images/p01_cdb4983c7160f8540279beaf904a52b3723ffa9dae9b22ed8c9ad01421a29957.jpg"/>MST=3+5+4+5</td></tr><tr><td>时间复杂度O(n2),只和顶点数有关</td></tr><tr><td>适用于边稠密的图</td></tr><tr><td rowspan="4">Kruskal</td><td><img src="images/p01_c874658d8b79b9e91c9e473ada3515671e1be88daaa9c6c9c4b3078d7fb7974d.jpg"/> <img src="images/p01_9f02fb73e7523ab75b341db7936a647617b983506e5c20b9715f0a003b6f60cc.jpg"/> <img src="images/p01_caf35bba2dc44871ad36b7e4f70dbc481c6d311663a120cac45eed4e10ac4502.jpg"/> <img src="images/p01_7bd403fa937bc521dbfaade3a683fdfeba99d8dc70f80837b3b2964ea1bda21a.jpg"/>T-(A,B) T-(A,B,C,D) T-(A,B,C,D,E,G-C)</td></tr><tr><td>1.初始时为只有n个顶点而无边的非连通图T每个顶点自成一个连通分量2.按照边的权值从小到大的顺序,选择当前未被选取且权值最小的边,若该边依附的顶点落在T中不同的连通分量上,则将此边加入T,否则舍弃此边而选择下一条3.直到T中所有顶点都在一个连通分量上</td></tr><tr><td>时间复杂度O(elog2e)</td></tr><tr><td>适用于边稀疏的图</td></tr><tr><td rowspan="2">最短路径</td><td rowspan="2">Dijkstra</td><td>求一个顶点到其他各顶点的最短路径(单源最短路径)</td></tr><tr><td>1.初始化三个数组信息2.观察final[]数组,若final[i]=0且dist[i]最小,则将final[i]改为1,收录该顶点vi到最优路径集合中3.对vi的邻接点vj做如下判断:如果dist[i]+的权值<img src="images/p01_c5b656871ff1f637cd93dd24a18d59b8641be90988492f103066b1678994eb10.jpg"/> <img src="images/p01_1b502b227ce6dc1fa55142bfea0e60d44ecdc506fe2c97bba6eb07af52498fbf.jpg"/>final[]:标记各顶点是否已找到局部路径dist[]最小路径长度path]:前缀节点编号1初始三个数组顶点<img src="images/p01_94a5f2cfef01706cbe2aa695cf8a64bb9e864ac8e80a1ede3a610ee844645435.jpg"/>2找到没有确定各短路径且dist[]最小的顶点V4,修改final段组值为已访问<img src="images/p01_061c89f25d340f07151ea0168dd4528481a1e7a87474e0b03c2f9bd35e160e74.jpg"/> → <img src="images/p01_c46ce73fbc2aa45f0ff0652ffa255a09efcf5ba4200b9d2389e34c6a53162343.jpg"/>3检查所有邻接V4的顶点,若其final[]值为false,则更新dist[]和path[]信息<img src="images/p01_0bd5251a24f916a69460d87a2b5951763729648ccb5664f3cccb982c857f9edf.jpg"/>4找到没有确定最短路径且dist[]最小的顶点V3,修改final数组值为已访问<img src="images/p01_2342094ada5c2c91c91e895927ebf6b039d51a5bc660f34e0c0119e4f2219ca1.jpg"/>5检查所有邻接V3的顶点,若其final[]值为false,则更新dist[]和path[]信息<img src="images/p01_5acc954ef25d0a23d4a66ba1ecbc5aff7f9de5f590f947e8b9be272cbc4e54c0.jpg"/>6找到没有确定最短路径且dist[]最小的顶点V1,修改final数组值为已访问<img src="images/p01_564e83ede498667606224de60b94f398b444811715bd8002b3b66fce0978d403.jpg"/>7检查所有邻接V1的顶点,若其final[]值为false,则更新dist[]和path[]信息<img src="images/p01_d78c7783f44b5e4d66ad92de6ab4a394264ff88db0cea1660e644857ebd8a76d.jpg"/>8找到没有确定最短路径且dist[]最小的顶点V2,修改final数组值为已访问<img src="images/p01_20bce4ae22e01ea66d0696bffbeea49ea7b509f5da1ef321c8dcf6b5fa0c9fc5.jpg"/>9检查所有邻接V2的顶点,若其final[]值为false,则更新dist[]和path[]信息</td></tr><tr><td rowspan="3">应用</td><td rowspan="3">最短路径</td><td rowspan="3">Dijkstra</td><td></td></tr><tr><td>时间复杂度O(n2)</td></tr><tr><td>不适用于权值为负的图</td></tr><tr><td rowspan="4">应用</td><td rowspan="4">最短路径</td><td rowspan="4">Floyd</td><td>求每一对顶点之间的最短路径</td></tr><tr><td>1.初始化矩阵2.选择顶点1作为中转点修改矩阵</td></tr><tr><td></td></tr><tr><td>时间复杂度O(n3)允许出现负权值的边但不允许包含带负权值的边组成的回路</td></tr><tr><td rowspan="2">应用</td><td rowspan="2">最短路径</td><td rowspan="2">BFS</td><td>求一个顶点到其他各顶点的最短路径(单源最短路径)</td></tr><tr><td>void BFS_DISTANCE(Graph G,int u){for(i=0;i</td></tr></table>

BOK408-数据结构知识点速宣于

<table><tr><td>应用</td><td>拓扑排序</td><td>方法</td><td>A B C D E 固面图形元 1选择一个无前缀的顶点并输出 C D E 固面图形元 2绘制该顶点和所有从它发射出去的弧 C D E 3选择一个无前缀的顶点并输出 C D E 固面图形元 4选择一个无前缀的顶点和所有从它发射出去的弧 C D E 5 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 6选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 7选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 8选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 9选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 10选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 11选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 12选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 13选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 14选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 15选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 16选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 17选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 18选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 19选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 20选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 21选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 22选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 23选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 24选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 25选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 26选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 27选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 28选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 29选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 30选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 31选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 32选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 33选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 34选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 35选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 36选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 37选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 38选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 39选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 40选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 41选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 42选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 43选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 44选择一个无前缀的顶点并输出 E 判断该顶点和所有从它发射出去的弧 C D E 固面图形元 45</td><td>bool visited(MVNum); void DFSTraverse(Graph G) { for(v=0;v</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="7">应用</td><td>拓扑排序</td><td>用DFS实现拓扑排序</td><td></td></tr><tr><td rowspan="3">逆拓扑排序</td><td>逆拓扑排序</td><td>将输出(访问)顶点信息的语句移到退出递归前</td></tr><tr><td rowspan="2">时间复杂度</td><td>邻接矩阵O(n2)</td></tr><tr><td>邻接表O(n+e)</td></tr><tr><td rowspan="3">关键路径</td><td rowspan="3">定义</td><td>用顶点表示活动,用弧表示活动间的优先关系,这样的有向图称为AOV网</td></tr><tr><td>用顶点表示事件,而弧表示活动,弧上的权值表示完成该活动的开销,这样的有向图叫做AOE网</td></tr><tr><td>AOE网常用于规划工程,由于整个工程只有一个开始点和完成点,所以在正常情况下,网中只会有一个入度为0的点,称为源点也只有一个出度为0的点,称为汇点</td></tr><tr><td rowspan="16">应用</td><td rowspan="16">关键路径</td><td rowspan="2">定义</td><td>从源点到汇点的带权路径长度最长的路径,称为关键路径</td></tr><tr><td>关键路径上的活动(弧)称为关键活动,这些活动是影响工程进度的关键,它们的提前和延期将使整个工程提前或延期</td></tr><tr><td rowspan="5">性质</td><td>关键路径可能不唯一</td></tr><tr><td>关键路径是权值之和最大的那条路径</td></tr><tr><td>增加关键路径上的任一关键活动的持续时间一定会延长整个工期</td></tr><tr><td>如果只有一条关键路径,缩短关键路径一定导致整个工期加快</td></tr><tr><td>如果有多条关键路径,缩短关键路径不一定导致整个工期加快因为缩短了路径长度的那条关键路径不再是关键路径</td></tr><tr><td rowspan="2">事件最早发生时间Ve(k)</td><td>Ve(k)=MAX{Ve(j)+Weight(Vj,Vk)}</td></tr><tr><td>Vk为VJ的任意后继</td></tr><tr><td rowspan="2">事件最迟发生时间VI(k)</td><td>VI(汇点)=Ve(汇点)VI(k)=MIN{VI(j)-Weight(Vk,Vj)}</td></tr><tr><td>Vk为VJ的任意前驱</td></tr><tr><td>活动最早发生时间e(i)</td><td>等于该弧起点顶点的Ve</td></tr><tr><td>活动最迟发生时间I(i)</td><td>等于该弧终点顶点的VI减去该弧持续的时间</td></tr><tr><td>方法</td><td>e(i)=I(i)的活动即为关键活动,关键活动可组成关键路径</td></tr><tr><td rowspan="2">时间复杂度</td><td>邻接矩阵O(n2)</td></tr><tr><td>邻接表O(n+e)</td></tr></table>

## 略查找

## 7 查找

<table><tr><td rowspan="4">定义</td><td>查找表</td><td colspan="2">由同一类型的数据元素(或记录)构成的集合</td></tr><tr><td>关键字</td><td colspan="2">数据元素(或记录)中某个数据项的值,用它可以标识一个数据元素</td></tr><tr><td rowspan="2">平均查找长度ASL</td><td colspan="2">为确定记录在查找表中的位置,需和给定值进行比较的关键字个数的期望值,称为查找算法在查找成功时的平均查找长度</td></tr><tr><td colspan="2"> $\sum_{i=1}^{n}p_{i}c_{i}$  $P_{i}$ 为查找表中第1个记录的概率  $\sum_{i=1}^{n}p_{i}=1$   $C_{i}$ 为找到表中其关键字与给定值相等的第1个记录所需进行的对比次数</td></tr><tr><td rowspan="9">线性表的查找</td><td>结构体</td><td colspan="2">typedef struct{ElemType *elem;int TableLen;}SSTable;</td></tr><tr><td rowspan="8">顺序查找</td><td colspan="2">从后往前,从表的一端逐个比较到另一端</td></tr><tr><td colspan="2">引入哨兵可以避免一些不必要的判断语句,提高效率</td></tr><tr><td colspan="2">int Search_Seq(SSTable ST, ElemType key){ST.elem[0]=key;for(int i=ST.TableLen;ST.elem[i]!=key;i--);return i;}</td></tr><tr><td colspan="2"><img src="images/p01_bbefeea755789d3dbc125a6dfc85bec0bf24d89907564416341339326bbb8ea6.jpg"/> <img src="images/p01_4343c054c395d5871ff03a77df7a20ac8b80bb501394c336eb6b64e75c8a22a9.jpg"/> <img src="images/p01_cfaa6057d422488654024949c67d2791183f295b546bd89c926c2b79f3b9e0e2.jpg"/>1将查找元素放到哨兵位置 2从最后一个元素开始往前查若不相等则一直向前推进 3直到查找成功,返回数组下标<img src="images/p01_b2cb3131e645b9c75305a174a0df1ab612680fdcbbaa2e7151c94c0a6b963c08.jpg"/>4若查找失败,一定能在哨兵位置返回</td></tr><tr><td>时间复杂度</td><td>O(n)</td></tr><tr><td rowspan="2">ASL</td><td> $ASL_{成功}=\frac{1+2+\ldots+n}{n}=\frac{n+1}{2}$ </td></tr><tr><td> $ASL_{失败}=n+1(+1是因为哨兵)$ </td></tr><tr><td>优点</td><td>算法简单,对表结构无任何要求,适用于顺序/链式</td></tr></table>

## BOK408-数据结构知识点速查于

<table><tr><td rowspan="8">线性表的查找</td><td>顺序查找</td><td>缺点</td><td colspan="2">平均查找长度较大,查找效率较低所以当元素个数很多时,不宜采用顺序查找</td></tr><tr><td rowspan="7">折半查找(二分查找)</td><td rowspan="2">要求</td><td colspan="2">线性表必须基于顺序存储</td></tr><tr><td colspan="2">线性表必须是有序表</td></tr><tr><td colspan="3">int Binary_Search(SSTable L,ElemType key){int low=1,high=L.TableLen,mid;while(low&lt;=high){mid=(low+high)/2;if(L.elem[mid]==key)return mid;else if(L.elem[mid]&gt;key)high=mid-1;elselow=mid+1;}return 0;}</td></tr><tr><td colspan="3"><img src="images/p01_bb099d7b4e590a4803f26a0d146330531aa7b131c4e4ae6f27f4c8049e37d3ca.jpg"/> <img src="images/p01_5e4dd56eed865714156a1f3f3957247c3f0769d56a10e4fc556f7e3cbc7207f5.jpg"/> <img src="images/p01_e5dfa99c460d74105d9a3d1e0314aeadbb0a88e53a28023606071c93a942629e.jpg"/>1设置low、high、mid 2mid指向元素小于待查找元素low=mid+1 3设置mid=(low+high)/2<img src="images/p01_d471e6e70fe75b2bbcb7dcd1cad44bf7583099991fb1d4e807c4d4ed2f5c97ae.jpg"/>44mid指向元素即为待查找元素,返回下标</td></tr><tr><td rowspan="2">判定树</td><td colspan="2"><img src="images/p01_49f8c698f2a7612337af98890777f45b4c37aea8d865b34e5a383b4c3703faf2.jpg"/></td></tr><tr><td colspan="2">若有序序列有n个元素则对应判定树有n个非叶节点和n+1个方形叶节点</td></tr><tr><td>时间复杂度</td><td colspan="2">O(log2n)</td></tr></table>

<table><tr><td rowspan="5">线性表的查找</td><td rowspan="3">折半查找(二分查找)</td><td rowspan="3">ASL</td><td><img src="images/p01_56aadffb6e5c7df873ad24de8717ccf428780939f66b049905d533d571a7893c.jpg"/>ASL成功=(1+2+2+3+3+3)/6=14/6=7/3ASL失败=(2+3+3+3+3+3+3)/7=20/7</td></tr><tr><td>查找成功时的查找长度为从根节点到目的节点路径上的节点数</td></tr><tr><td>查找失败的查找长度为从根节点到对应失败节点的父节点路径上的节点数</td></tr><tr><td rowspan="2">分块查找(索引顺序查找)</td><td rowspan="2">基本思想</td><td>1.将查找表分为若干子块,块内元素可以无序但块间有序2.建立一个索引表,索引表中的每个元素含有各块的最大关键字和各块中第一个元素的地址索引表按关键字有序排列</td></tr><tr><td>最大关键字 22 48 86起始地址 1 7 1322 12 13 8 9 20 33 42 44 38 24 48 60 58 74 49 86 531 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18</td></tr><tr><td rowspan="5">线性表的查找</td><td rowspan="5">分块查找(索引顺序查找)</td><td colspan="2"></td></tr><tr><td rowspan="4">ASL</td><td>分块查找的平均查找长度为:ASLbs= Lb+ LwLb: 查找索引表确定所在块的平均查找长度Lw: 在块中查找元素的平均查找长度</td></tr><tr><td>每块查找的概率为1/b块中每个记录的查找概率为1/s长度为n的表均匀地分成b块每块含有s个记录,即b=[n/s]</td></tr><tr><td>折半+顺序≈log2(n/s+1)+s/2(一般不用这个公式而是画出折半判定树来计算折半查找的ASL)</td></tr><tr><td>顺序+顺序=b+1/2+b+1/s+1/2=(n/s+s)+1=s2+2s+n/s=√n时,ASL取最小值√n+1</td></tr></table>

BOK408-数据结构知识点速查手册

<table><tr><td rowspan="4">二叉排序树BST(二叉搜索树)</td><td rowspan="3">定义</td><td colspan="4">若它的左子树不空,则左子树上所有节点的值均小于它的根节点的值</td></tr><tr><td colspan="4">若它的右子树不空,则右子树上所有节点的值均大于它的根节点的值</td></tr><tr><td colspan="4">它的左右子树也分别为二叉排序树</td></tr><tr><td>性质</td><td colspan="4">中序遍历一棵二叉排序树可以得到一个节点关键字递增的有序序列</td></tr><tr><td rowspan="12">二叉排序树BST(二叉搜索树)</td><td rowspan="10">查找</td><td rowspan="4">规则</td><td colspan="3">若二叉排序树为空,则查找失败,返回空指针</td></tr><tr><td colspan="3">若二叉排序树非空,将给定值与根节点的关键字进行比较:1.若给定值=根节点的关键字,查找成功,返回根节点地址2.若给定值&lt;根节点的关键字,则递归查找左子树3.若给定值&gt;根节点的关键字,则递归查找右子树</td></tr><tr><td><img src="images/p01_97b802fc8699797884f531767127432e76ca8afb787cf90da7f348474b49a061.jpg"/> ①查找关键字37</td><td><img src="images/p01_390f27937b6edfed1a298006370ad5b4a1c3002cf86d2b322ab47e1176bd9082.jpg"/> ②37&lt;45,在左子树中继续查找</td><td><img src="images/p01_c1f0b844119c37792fbdba66f251e58b005e8817c6f93562de4f97dead584a97.jpg"/> ③37&gt;24,在右子树中继续查找</td></tr><tr><td colspan="3">查找成功</td></tr><tr><td rowspan="3">时间复杂度</td><td><img src="images/p01_d4a7eb5473f351ff232b378a575c5b33b874e87bc6a91450ad22138ce00668b8.jpg"/> ①查找关键字38</td><td><img src="images/p01_5149d42fc295aea97325f5d94aef6a926431b7a33b5fa3fde9c0362ff914869e.jpg"/> ②38&lt;45,在左子树中继续查找</td><td><img src="images/p01_3d57662ac1d93e6ec80e021db9f6f7d9ecea7cffb9e08e3e075ce18210a42091.jpg"/> ③38&gt;24,在右子树中继续查找</td></tr><tr><td colspan="3"><img src="images/p01_86aabac038558ab47517963a24f2b70c7af35be3f821c040ee3d15a121490334.jpg"/> ⑥二叉排序树为空,查找失败</td></tr><tr><td colspan="3">查找失败基于树是基本平衡的平均情况下,O(log2n)</td></tr><tr><td rowspan="3">ASL</td><td colspan="3"><img src="images/p01_b72a0fb717ec232f84ce1597cbd484c416c734cac5126b01b863a78f0cb7a7bf.jpg"/> $ASL_{成功} = (1+2+2+3+3+3)/6 = \frac{14}{6} = \frac{7}{3}$  $ASL_{失败} = (2+3+3+3+3+3+3)/7 = \frac{20}{7}$ </td></tr><tr><td colspan="3">查找成功时的查找长度为从根节点到目的节点路径上的节点数</td></tr><tr><td colspan="3">查找失败的查找长度为从根节点到对应失败节点的父节点路径上的节点数</td></tr><tr><td rowspan="2">插入</td><td rowspan="2">规则</td><td colspan="3">若二叉排序树为空,则将待插入节点作为根节点插入空树</td></tr><tr><td colspan="3">若二叉排序树非空,则将待插入节点的关键字和根节点的关键字比较:1.若待插入节点的关键字小于根节点的关键字则将节点插入左子树2.若待插入节点的关键字大于根节点的关键字则将节点插入右子树</td></tr></table>

BOK408-数据结构知识点迷宫于丽

<table><tr><td rowspan="7">平衡二叉树AVL</td><td rowspan="7">插入</td><td rowspan="2">最小不平衡子树</td><td colspan="2">离插入节点最近且平衡因子绝对值超过1的祖先节点以该节点为根的子树称为最小不平衡子树</td></tr><tr><td colspan="2">若插入后导致平衡二叉树不平衡则调整范围就是最小不平衡子树</td></tr><tr><td>左旋</td><td colspan="2">[807010090123]1左旋80 <img src="images/p01_f2dda9976276139f99c43822c0c5458fa55c1db8f4c9b8b5714f8e5915f479d5.jpg"/> <img src="images/p01_ce7d59757cd02899c51eeffcd44c464842e83bacf7279368568325d971099f05.jpg"/>260的右子节点100变为旋转节点80的父节点 3右子节点100的左子节点90变为旋转节点80的右子节点以某节点为旋转节点其右子节点变为旋转节点的父节点右子节点的左子节点变为旋转节点的右子节点</td></tr><tr><td>右旋</td><td colspan="2"><img src="images/p01_7dec8f48b87425ce7b18833b0ff90b7ce67b10613f6b394910e2fbf2b2471c02.jpg"/> <img src="images/p01_df92bc846941d6908833bee6b87da15b52ba4a67e790ebc57c21b0472e364201.jpg"/> <img src="images/p01_ddefc7b65c266929c5bffe9ef07940918a17333845f20af23dfddae58fabd7f7.jpg"/>260的左子节点70变为旋转节点80的父节点 3左子节点70的右子节点75变为旋转节点80的左子节点以某节点为旋转节点其左子节点变为旋转节点的父节点左子节点的右子节点变为旋转节点的左子节点</td></tr><tr><td rowspan="3">规则</td><td colspan="2"><img src="images/p01_54c3e1f9b3a3a5b09afa5144adc0c15dfd52e9f5827943a9b5106e36d42750fa.jpg"/>691将68插入平街二叉树 6868&lt;80,在左子树中继续查找插入位置 6868&lt;70,在左子树中继续查找插入位置4平衡二叉树为空,将68插入(子树的)根节点 5平衡二叉树为空,将68插入(子树的)根节点插入节点后依然平衡</td></tr><tr><td>LL</td><td>C6H21插入20后平衡二叉树不平衡 2确定最小不平衡子树的根节点旋转节点:不平衡节点旋转方式:右旋(与LL字母相反)</td></tr><tr><td>RR</td><td>1插入140后平衡二叉树不平衡 2确定最小不平衡子树的根节点 3不平衡节点80左旋,重新平衡旋转节点:不平衡节点旋转方式:左旋(与RR字母相反)</td></tr><tr><td rowspan="8">平衡二叉树AVL</td><td rowspan="6">插入</td><td rowspan="6">规则</td><td>LR</td><td></td></tr><tr><td>RL</td><td></td></tr><tr><td rowspan="4">总结</td><td>LL:右旋不平衡节点</td></tr><tr><td>RR:左旋不平衡节点</td></tr><tr><td>LR:确定不平衡节点,先左旋不平衡节点左孩子再右旋上一步确定的不平衡节点</td></tr><tr><td>RL:确定不平衡节点,先右旋不平衡节点右孩子再左旋上一步确定的不平衡节点</td></tr><tr><td rowspan="2">删除</td><td rowspan="2">规则</td><td colspan="2">删除后判断不平衡的类型并用插入的规则重新调整至平衡</td></tr><tr><td>删除叶子节点</td><td></td></tr><tr><td rowspan="4">平衡二叉树AVL</td><td rowspan="4">删除</td><td rowspan="4">规则</td><td>删除叶子节点</td><td>删除后失去平衡,判断不平衡类型,根据插入规则调整</td></tr><tr><td>删除节点有左或右孩子</td><td>删除后左/右孩子上位判断不平衡类型,根据插入规则调整</td></tr><tr><td rowspan="2">删除节点有左右孩子</td><td>删除节点平衡因子为0或1(左子树更深)交换删除节点与中序前驱删除节点后判断不平衡类型,根据插入规则调整</td></tr><tr><td>删除节点平衡因子为-1(右子树更深)交换删除节点与中序后继删除节点后判断不平衡类型,根据插入规则调整</td></tr><tr><td rowspan="2">平衡二叉树AVL</td><td rowspan="2">创建</td><td rowspan="2">规则</td><td colspan="2">平衡二叉树的创建就是不断执行插入操作的过程</td></tr><tr><td colspan="2">需要时刻留意树的平衡,一旦不平衡则需要判断不平衡类型并调整</td></tr><tr><td rowspan="16">红黑树</td><td rowspan="5">定义</td><td colspan="3">节点是红色或黑色</td></tr><tr><td colspan="3">根节点是黑色</td></tr><tr><td colspan="3">所有叶子节点都是黑色(叶子是NIL/NULL节点)</td></tr><tr><td colspan="3">每个红色节点必须有两个黑色的子节点(或者说两个红色节点不能连续出现)(或者说红色节点的父子节点均是黑色的)</td></tr><tr><td colspan="3">从任一节点到每个叶子的所有路径都包含相同数目的黑色节点</td></tr><tr><td rowspan="3">概念</td><td>黑高(bh)</td><td colspan="2">从某节点出发(不含该节点)到达任一叶节点(包含叶节点)的路径上的黑节点总数</td></tr><tr><td>内部节点</td><td colspan="2">红黑树的非叶节点(包括根节点)</td></tr><tr><td>外部节点</td><td colspan="2">红黑树的叶子节点</td></tr><tr><td rowspan="4">性质</td><td colspan="3">根节点的黑高 ≥h/2</td></tr><tr><td colspan="3">最长路径中红节点的个数和黑节点的个数相同=h/2h/2就是这棵树中任意一条路径中红节点数量能达到的最大值</td></tr><tr><td colspan="3">有n个内部节点的红黑树的高度h≤2log2(n+1)</td></tr><tr><td colspan="3">树的前bh(黑高)层一定是满二叉树(必须补上叶节点)</td></tr><tr><td rowspan="4">插入</td><td rowspan="2">要求</td><td colspan="2">插入的节点一定是红节点</td></tr><tr><td colspan="2">染色就是红黑互换</td></tr><tr><td rowspan="2">规则</td><td>空树</td><td>N <img src="images/p01_82ff6098f30c454da2c55e958a6930a1701074e81559d57e9a521d3b72d3fcf3.jpg"/>染色后直接插入</td></tr><tr><td>父黑</td><td><img src="images/p01_18fc5c6675283e4863006befbbc7fe23dbb8ca2c5ececcc5309bee5980147fa9.jpg"/></td></tr><tr><td></td><td rowspan="5">插入</td><td rowspan="5">规则</td><td>父红且叔红</td><td>叔父染色,祖父染色若PP(祖父)是根节点,PP染色,否则将PP(祖父)视为新节点,继续向上调整</td></tr><tr><td rowspan="8">红黑树</td><td rowspan="4">父红且叔黑</td><td>父是祖父的左孩子,插入节点是父的左孩子(LL)祖父右旋,父、祖父染色</td></tr><tr><td>父是祖父的左孩子,插入节点是父的右孩子(LR)父左旋,父看作新插入的节点,重新判断类型并调整</td></tr><tr><td>父是祖父的右孩子,插入节点是父的右孩子(RR)父、祖父染色,祖父左旋</td></tr><tr><td>父是祖父的右孩子,插入节点是父的左孩子(RL)父右旋,父看作新插入的节点,重新判断类型并调整</td></tr><tr><td colspan="2" rowspan="4">红黑树VS平衡二叉树</td><td colspan="2">插入、删除、查找的时间复杂度都是O(log2n)</td></tr><tr><td colspan="2">关键字一样时红黑树比平衡二叉树高,查找更慢</td></tr><tr><td colspan="2">插入、删除时红黑树比平衡二叉树更快</td></tr><tr><td colspan="2">平衡二叉树对平衡的要求比红黑树高</td></tr><tr><td rowspan="2">B树</td><td rowspan="2">定义</td><td colspan="3">p0所指子树所有节点的关键字均小于k1p1所指子树所有节点的关键字均大于k1n为节点内关键字的个数k1为关键字p1为指向子树根节点的指针节点结构</td></tr><tr><td colspan="3">B树节点中孩子个数最大值称为阶</td></tr></table>

BOK408-数据结构知识点速查手册

<table><tr><td rowspan="14">B树</td><td rowspan="7">性质</td><td colspan="2">根节点子树∈[2,m],关键字∈[1,m-1]</td></tr><tr><td colspan="2">非根节点子树∈[1m/2],m],关键字∈[1m/2]-1,m-1]</td></tr><tr><td colspan="2">任意一节点子树高度相同</td></tr><tr><td colspan="2">n个关键字对应n+1棵子树</td></tr><tr><td colspan="2">所有叶子节点都在同一层,并且不带信息,通常称为失败节点/终端节点</td></tr><tr><td colspan="2">支持随机查找</td></tr><tr><td colspan="2">logm(n+1)≤h≤log[m/2](n+1/2)+1</td></tr><tr><td rowspan="2">查找</td><td colspan="2">1.在B树中找节点(外查找)2.在节点内找关键字(内查找)</td></tr><tr><td colspan="2">B树常驻磁盘,因此1在磁盘进行,2在内存进行</td></tr><tr><td rowspan="2">插入(m=3)</td><td>插入后节点关键字个数没有超过m-1</td><td><img src="images/p01_dfae1299cac9bd31f10969a6aa6a351067cac30cd650ce319c103592531aefcf.jpg"/> <img src="images/p01_2d1d66ca718d3fd9e35905c7abe58e6127d8aea8e461e3304dfe00d6615ee134.jpg"/>直接插入</td></tr><tr><td>插入后节点关键字个数超过m-1</td><td><img src="images/p01_f737c7b1882943aafe14cea4a493affb660363352f0b8d07b78db7ae2ae146ea.jpg"/> 2节点内关键字超过m-1-2个 3节点第[m/2]个关键字(插入后)进入父节点原节点一分为二</td></tr><tr><td rowspan="3">删除(m=3)</td><td>被删关键字不在最底层的节点</td><td><img src="images/p01_146d54993b60fc93ee244d7d414d8c8eb2561fe71319b5cf7d2dff2bc0ba6d4b.jpg"/> <img src="images/p01_565af2e348cc072ad56fa2d484bb9d67f24f748d9ccb8a25ef34787a84483467.jpg"/> ...1删除80 用80的前驱(或后继)代替80的位置转化为删除终婚节点的关键字的情况</td></tr><tr><td rowspan="2">被删关键字在最底层的节点</td><td>删除后关键字个数不小于[m/2]-1<img src="images/p01_8b019d19d971d5fbbf31c9916ed79869b50d580389554f7d0deb6996de005bdf.jpg"/> <img src="images/p01_f8cdd793a2210fbc62d43b6d70da763b3eda80a6b15ae64641f6927e9b67f769.jpg"/>直接删除</td></tr><tr><td>兄弟够借m-360 80m-350 80 90 9850 80 90 981删除65 2兄弟够扭,90进入父节点,80变成子节点父下子上</td></tr><tr><td rowspan="2">B树</td><td rowspan="2">删除(m=3)</td><td rowspan="2">被删关键字在最底层的节点</td><td>兄弟不够借m-160 8090 65 90 98①删除50 ②兄弟不够用,40完成子节点,和65合并</td></tr><tr><td>父下与子合并</td></tr><tr><td rowspan="11">B+树</td><td rowspan="7">性质</td><td colspan="2">有n棵子树的节点中含有n个关键字,即节点的子树个数和该节点关键字个数相同</td></tr><tr><td colspan="2"><img src="images/p01_035aaee9e7c27e0b22d463ead5296826691eba8d19823224785787d96b7cd382.jpg"/>所有的叶子节点中包含了全部关键字的信息,以及指向含这些关键字记录的指针且叶子节点本身依关键字的大小自小而大顺序链接</td></tr><tr><td colspan="2">所有关键字查找路径相同</td></tr><tr><td colspan="2">所有的非终端节点可以看成索引部分,节点中仅含有其子树中的最大或最小关键字</td></tr><tr><td colspan="2">根节点子树∈[2,m],关键字∈[2,m]</td></tr><tr><td colspan="2">非根节点子树∈[m/21,m],关键字∈[m/21,m]</td></tr><tr><td colspan="2">支持随机查找和顺序查找</td></tr><tr><td rowspan="2">查找</td><td colspan="2">非终端节点仅记录最值,每次查找都会走一条从根到叶子节点的路径</td></tr><tr><td colspan="2">B+树除了支持从根节点开始随机查找外,还支持直接从叶子节点进行顺序查找</td></tr><tr><td rowspan="3">插入(m=3)</td><td colspan="2">插入过程中要时刻注意是否需要修改索引中的关键字</td></tr><tr><td>插入后节点关键字个数没有超过m</td><td><img src="images/p01_c79bbb8b418657cef413d999e916c57102fea19ae31a220363ec7f4f244d1ace.jpg"/> <img src="images/p01_d21220042f3d970196fbb2fa90c53376499d1bd045a9b8d72a7a868ff4563bf6.jpg"/>直接插入</td></tr><tr><td>B+树</td><td>插入后节点关键字个数超过m</td><td><img src="images/p01_b687de8415824356d69f09d6d3d5f2fe3c6832dae818a3f6257a45f181b84086.jpg"/>60 8515 6070 8510 1535 6063 7063 84 85 8660 8515 6070 84 8510 1535 6063 7063 8485 8660节点内关键字超过m-1个60 8515 6070 84 8510 1535 6063 7063 8485 8660节点第2个关键字复制到父节点节点分组60 8515 6070 84 8610 1535 6063 7063 8485 8660调整索引将节点第[m/2]个关键字(插入后)复制到父节点原节点一分为二</td></tr><tr><td rowspan="5">B+树</td><td rowspan="4">删除(m=3)</td><td colspan="2">删除过程中要时刻注意是否需要修改索引中的关键字</td></tr><tr><td>删除后关键字个数不小于[m/2]</td><td>直接删除</td></tr><tr><td rowspan="2">删除后关键字个数小于[m/2]</td><td>兄弟够借父下子上时刻保持叶子节点关键字和索引关键字的一致性</td></tr><tr><td>兄弟不够借父下与子合并时刻保持叶子节点关键字和索引关键字的一致性</td></tr><tr><td colspan="3">插入和删除的原则和B树基本一致但由于B+树的索引特性,维护关键字一致性时可能会导致操作不太符合B树中“进入父节点”、“父下子上”、“父下与子合并”等描述请注意区别</td></tr><tr><td rowspan="7">散列表</td><td rowspan="3">概念</td><td>散列函数和散列地址</td><td>在记录的存储位置p和其关键字key之间建立一个确定的对应关系H,使p=H(key)H为散列函数,p为散列地址</td></tr><tr><td>散列表</td><td>一个有限连续的地址空间用以存储按散列函数计算得到相应散列地址的数据记录通常散列表的存储空间是一个一维数组散列地址是数组的下标</td></tr><tr><td>冲突和同义词</td><td>对不同的关键字可以得到同一散列地址即key1不等于key2,但是H(key1)=H(key2),即为冲突具有相同函数值的关键字对该散列函数来说称做同义词key1和key2互为同义词</td></tr><tr><td rowspan="4">构造散列函数</td><td rowspan="4">直接定址法</td><td>H(key)=key+1依次存放0.3.80 1 2 3 4 5 6 7 8 9</td></tr><tr><td>直接取关键字的某个线性函数值作为散列地址H(key)=a*key+b,a和b均为常数</td></tr><tr><td>简单且不会冲突</td></tr><tr><td>若关键字分布不均匀,会造成空位多,浪费空间</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="16">散列表</td><td rowspan="2">构造散列函数</td><td colspan="2" rowspan="2">除留余数法</td><td>假定散列表表长为m取一个不大于m但是最接近或等于m的质数pH(key)=key%p</td></tr><tr><td>只要p选的好,就可以尽量避免冲突和空间的浪费</td></tr><tr><td rowspan="14">处理冲突方法</td><td rowspan="12">开放定址法</td><td rowspan="4">线性探测法(线性探查再散列法)</td><td>H1=(H(key)+di)%m, di=1,2,3...</td></tr><tr><td>冲突发生时,顺序查看表中下一个单元直到找出一个空闲单元或查遍全表</td></tr><tr><td>探测到表尾时,下一个探测地址是表头</td></tr><tr><td>寻找空位时可能占据非同义词的散列地址导致堆积(聚集)</td></tr><tr><td>线性探测法(线性探查再散列法)</td><td><img src="images/p01_2f5c3f21cfa2728eb35a866f6744d74ad836a29da9f8e727e4098f77e13cfe1e.jpg"/> <img src="images/p01_476d4f4f0289558353dbbd718e5a8b5e587e06abdacedaf6d868cc0831386c9f.jpg"/>②在地址6处列空,放入11</td></tr><tr><td rowspan="3">平方探测法</td><td>H1=(H(key)+di)%m, di=12,-12,22,-22...</td></tr><tr><td>散列表长度m必须是一个可以表示成4k+3的素数</td></tr><tr><td>可以避免堆积,但无法探测到散列表上的所有单元</td></tr><tr><td rowspan="2">平方探测法</td><td>负数取余问题:任何一个负数n,都可以表示成n=k*q+r,其中0&lt;=r&lt;q这里的r就是n除以q的余数例如-9=(-2)*5+1,则-9除以5的余数为1</td></tr><tr><td><img src="images/p01_c4d22ec9d56a911f055fe22d2d9e2c2ca13c16961c3badfda336499c8ed9f885.jpg"/> <img src="images/p01_1318875513b842a4a907b8aad8ab487f893acfb9dcf7377149e98eb9b24399ca.jpg"/><img src="images/p01_81835730cee844f23ac2eaa2198256d960137c44239acde8a3a062b08c9b5497.jpg"/>①加入31,发生冲突,根据二次探测器公式H1=-1.17%10-0</td></tr><tr><td rowspan="2">伪随机序列法</td><td>H1=(H(key)+di)%m,di=伪随机数序列</td></tr><tr><td><img src="images/p01_b91bd06d8c5e701d19afe27ccdd8c55c3de040351a58b75742154aef8cda5abc.jpg"/> <img src="images/p01_578cdfbcb505e4ef5ba183e06f4e44e3e600407bfd55a82c1d53cdcf8188bd11.jpg"/>①加入11 ②加入21,发生冲突,根据伪随机序列公式H1=-1+随机数/%10-1+7%10-8</td></tr><tr><td rowspan="2">链地址法</td><td colspan="2">将所有的同义词存储在一个链表中,这个链表由其散列地址唯一标识</td></tr><tr><td colspan="2">H(key)=key%13<img src="images/p01_2ffe88ca801ca4cbe389ca347d49ef2d3ae6d358142f0cca5f03fb42e1d70d52.jpg"/></td></tr><tr><td rowspan="10">散列表</td><td rowspan="10">查找</td><td rowspan="4">流程</td><td colspan="2">给定待查找的关键字key根据散列函数计算H0=H(key)1.若单元H0为空,则所查元素不存在2.若单元H0中元素的关键字为key,则查找成功否则,按照处理冲突的方法,计算下一个散列地址HI</td></tr><tr><td rowspan="3">影响查找时比较次数的因素</td><td>散列函数</td></tr><tr><td>处理冲突的方法</td></tr><tr><td>装填因子</td></tr><tr><td rowspan="3">装填因子</td><td rowspan="3">定义</td><td>n装填因子a= -/ = 表中关键字个数/散列表长度m</td></tr><tr><td>定义为一个表的装满程度a越大,产生冲突可能性越大a越小,产生冲突可能性越小</td></tr><tr><td>ASL与散列表长度或关键字个数无直接关系而是依赖于装填因子a</td></tr><tr><td rowspan="3">ASL</td><td>线性探测法</td><td>Hikey-key%10,将10,21,32,42,52,75插入散列表中10 21 32 42 52 75 0 1 2 3 4 5 6 7 8 9 10 11 1210%10-021%10-132%10-242%10-2,冲突,H1=(2+1)%13=352%10=2,冲突,H1=(2+1)%13=3,冲突,H2=(2+2)%13=475%10=5KWP 10 21 32 42 52 75出现数据 1 1 1 2 3 1ASLnn=(1+1+1+2+3+1)/6=1.5空闲时间 0 1 2 3 4 5 6 7 8 9出现数据 7 6 5 4 3 2 1 1 1 1ASLnn=(7+6+5+4+3+2+1+1+1+1)/10=3.1</td></tr><tr><td>平方探测法</td><td>Hikey-key%11,将1,13,12,34,38,33,27,22插入散列表中12 1 13 27 36 38 22 330 1 2 3 4 5 6 7 8 9 101%11-113%11-212%11=1,冲突,H1=(1+1)%11=2,冲突,H2=(1-1)%11=034%11=1,冲突,H1=(1+1)%11=2,冲突,H2=(1-1)%11=0,冲突,H3=(1+4)%11=3=538%11=5,冲突,H1=(5+1)%11=633%11=0,冲突,H1=(0+1)%11=1,冲突,H2=(0-1)%11=1027%11=5,冲突,H1=(5+1)%11=6,冲突,H2=(5-1)%11=422%11=0,冲突,H1=(0+1)%11=1,冲突,H2=(0-1)%11=10,冲突,H3=(0+4)%11=4,冲突,H4=(0-4)%11=7<img src="images/p01_0ef622ca344aaaa515a38958b446b8e96252c9f15a4bd6a745bc08db22e02320.jpg"/>ASLnn=(1+1+3+4+2+3+3+5)/8=11/4空闲时间 0 1 2 3 4 5 6 7 8 9 10出现数据 6 5 2 1 3 4 7 2 1 1 3ASLnn=(6+5+2+1+3+4+7+2+1+1+3)/11=35/11以收到地址0为例,重我的地址次序是:0,1,10,4,7,9,直到9才访问到空闲元,因此查找失败的比较次数是6次</td></tr><tr><td>链地址法</td><td><img src="images/p01_9cd9d594a404dbd63a2d1a0bf6e2033bac970fb8e0fa28fb23dee87f8afaa980.jpg"/>KWYP 14 1 27 79 68 55 19 84 20 23 10 11出错图 1 2 3 4 1 2 1 2 1 1 2 1ASLnn=1+2+3+4+1+2+1+2+1+1+2+1/12=1.75空闲时间 0 1 2 3 4 5 6 7 8 9 10 11 12出现数据 1 5 1 3 1 1 3 2 1 1 3 2 1ASLnn=1+5+1+3+1+1+3+2+1+1+1+2+2/1/13=25/13=1.923(应用针计入比较次数)</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="2">散列表</td><td rowspan="2">删除</td><td>开放定址法</td><td>不可以直接删除散列表中关键字,仅做删除标记(不能当做空单元)</td></tr><tr><td>链地址法</td><td>直接删除</td></tr></table>

## BOK408-数据结构知识点速查手册

## 8 排序

<table><tr><td rowspan="4">概念</td><td>稳定性</td><td>有两个关键字相同的元素,经过排序后它们的相对顺序仍然不变,则算法是稳定的</td></tr><tr><td>内部排序</td><td>排序期间元素全部存放在内存中的排序</td></tr><tr><td>外部排序</td><td>内存一次不能容纳全部记录,也需要对外存进行访问的排序过程</td></tr><tr><td>趟</td><td>对所有元素进行过一次处理叫做一趟</td></tr><tr><td rowspan="2"></td><td>思想</td><td>将待排序列分割为已排序和未排序两组每次把未排序序列的第一个插入到已排序序列的合适位置</td></tr><tr><td>代码</td><td>void InsertSort(ElemType A[],int n){ int i,j; for(i=2;i&lt;=n;i++) if(A[i]</td></tr></table>

<table><tr><td>38</td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

<table><tr><td>38</td><td>49</td><td>49</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

①从A[2]开始，A[2]<A[1]，将A[2]复制到哨兵位  
②将A[2]之前大于哨兵的元素全部后移一个位置

<table><tr><td>38</td><td>38</td><td>49</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

<table><tr><td>38</td><td>38</td><td>49</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

④A[3]>A[2]，不做操作

③将哨兵位的元素复制到腾出的空位上

<table><tr><td>38</td><td>38</td><td>49</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

⑥A[4]>A[3]。不做操作

<table><tr><td>76</td><td>38</td><td>49</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

⑥A[5]<A[4]，将A[5]复制到哨兵位

<table><tr><td>76</td><td>38</td><td>49</td><td>65</td><td>97</td><td>97</td><td>13</td><td>27</td><td>49</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

<table><tr><td>76</td><td>38</td><td>49</td><td>65</td><td>76</td><td>97</td><td>13</td><td>27</td><td>49</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

⑦将A[5]之前大于哨兵的元素全部后移一个位置

⑥将哨兵位的元素复制到腾出的空位上

<table><tr><td>13</td><td>38</td><td>49</td><td>65</td><td>76</td><td>97</td><td>13</td><td>27</td><td>49</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

⑨A[6]<A[5]，将A[6]复制到哨兵位

<table><tr><td>13</td><td>38</td><td>38</td><td>49</td><td>65</td><td>76</td><td>97</td><td>27</td><td>49</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

⑩将A[6]之前大于哨兵的元素全部后移一个位置

<table><tr><td>13</td><td>13</td><td>38</td><td>49</td><td>65</td><td>76</td><td>97</td><td>27</td><td>49</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

⑪将哨兵位的元素复制到胸出的空位上

<table><tr><td>27</td><td>13</td><td>38</td><td>49</td><td>65</td><td>76</td><td>97</td><td>27</td><td>49</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

⑫A[7]<A[6]，将A[7]复制到哨兵位

<table><tr><td>直接插入排序</td><td>过程</td><td><img src="images/p01_28bd6f60c209c3ffa89124b8ce9b3f2a0d1c9deb3e29e66d109d00f45aa4d3e0.jpg"/>3将A[7]之前大于哨兵的元素全部后移一个位置<img src="images/p01_bddf96497f90a1d2eed00466bc1b1e3c2ec63c38142a53c5fd57c15d0bf97ac3.jpg"/>6A[8]&lt;A[7],将A[8]复制到哨兵位<img src="images/p01_01aa0f324c948b655b5448f7eee7305c07fa862bf258acd5a81555c722c6231a.jpg"/>7将哨兵位的元素复制到腾出的空位上</td><td>27 13 27 38 49 65 76 97 490 1 2 3 4 5 6 7 84将哨兵位的元素复制到腾出的空位上49 13 27 38 49 65 65 76 970 1 2 3 4 5 6 7 86将A[8]之前大于哨兵的元素全部后移一个位置注意,通到A[0]-A[]的时候,A[]并不后移,即49不会后移<img src="images/p01_77e0a51b95656ca614fb6833d25f7ce6d343b4cd66784bd8920ae47d3f85d2db.jpg"/>10结束排序</td></tr><tr><td rowspan="3">折半插入排序</td><td>思想</td><td colspan="2">在直接插入排序的基础上,每次在已有序序列中寻找插入位置时用折半查找加速</td></tr><tr><td>代码</td><td colspan="2">void InsertSort(ElemType A[],int n){int i,j,low,high,mid;for(i=2;i&lt;=n;i++){A[0]=A[i];low=1;high=i-1;while(low&lt;=high){mid=(low+high)/2;if(A[mid]&gt;A[0]) high=mid-1;else low=mid+1;}for(j=i-1;j&gt;=high+1;--j)A[j+1]=A[j];A[high+1]=A[0];}}</td></tr><tr><td>过程</td><td><img src="images/p01_4d7f17ebe41a559bdc1214012b6487b49953f3be6449d762aa23912aaab8361c.jpg"/>1从A[2]开始,将A[2]复制到哨兵位<img src="images/p01_a76a86ad1b5f7617a6f7c333e792aed6250bbaed12155cf9f4573654b81adc5d.jpg"/>4A[mld&gt;哨兵,high=mid-1<img src="images/p01_516e8577acff79b932504de221de8116a2a838c06950b57aa97ded7c9e41f877.jpg"/>7将A[3]复制到哨兵位<img src="images/p01_0dfb65ad907b885e38a8d92d0240367f76cc1b90269fc9f01782cd1a5ef7ad85.jpg"/>10A[mld]&lt;哨兵,low=mld+1</td><td><img src="images/p01_9e66a1ad159144d6188c2c19e7d7fa93125764ae2c3951d9b16daf858e23c90a.jpg"/>2设置low=1,high=2-1=1<img src="images/p01_33b8396e83c896a76696c0d1ba775741bbe6c8d79e94cd0013a79b778e1ef187.jpg"/>将A[2]之前、high之后的元素后移一个位置<img src="images/p01_ec9fb50a8d15e76ef594adf23f7a596643eb7f0b12b4972ef95faa7401555de8.jpg"/>8设置low=1,high=3-1=2<img src="images/p01_85c771d8ec0203eb1a0383bbdcee67412d20153e71f9dadd74b86d3e46f66b19.jpg"/>10low&lt;=high, mid=210A[mld]=哨兵,low=mld+1</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="2">折半插入排序</td><td>过程</td><td colspan="2"><img src="images/p01_1f8828a4fa039af11750372f9da04b42c179f78c9c7aa0ab0f91eb5200563d6d.jpg"/> <img src="images/p01_5ea79420be7000c7f111ed8e0a3ce4370dc881caf6bd81d87b5fd33aeec779c2.jpg"/> <img src="images/p01_8bbf3afbf13f2b165088760c34d194e5501ce3fae9cd55895054a4743bedc898.jpg"/>16将哨兵位的元素复制到漏出的空位上(没有)A[3]实际上没动 16将A[4]复制到哨兵位<img src="images/p01_2cf0f15b9b5955936f2b06815c14eca6767f64e14ac3c6e2c91e4c39a6376087.jpg"/> <img src="images/p01_efdc719a54b6a141bc83e6d4ccb02a7dc8fb8d06cc6cfaee13de5bede790f8e0.jpg"/> <img src="images/p01_85baeabdca758031b8c5f036a5dad569355a545e8ffb0c5284b2b4d6e36e0fd1.jpg"/>16设置low=1, high=4-1=3 10low&lt;=high, mld=2 10A[mld]&gt;哨兵, high=mid-1<img src="images/p01_0af27b4e03bc31dc2c29bb270f259bce4825e7f6d1819c9f8029a677de309bec.jpg"/> <img src="images/p01_718b02c6cd336fcddea6bb8a4f4aebd86b09effb1372600a0f7385a202c5d1a7.jpg"/> <img src="images/p01_6a85eabfafa15608cf33d75f1c59e025a2418a4c3184b992f4436522e9b4d077.jpg"/>10low&lt;=high, mld=1 10A[mld]&gt;哨兵, high=mid-1 将A[4]之前、high之后的元素后移一个位置<img src="images/p01_6f76e6aca95193aeb763329fa821e9d7cf2e2d67c39d6b94c0b790871760ed2b.jpg"/> <img src="images/p01_eee1004f44e311277d94408801951af1cfabe11725cc88767dd6cfb9620fdb1a.jpg"/>2将哨兵位的元素复制到腾出的空位上 2结束排序</td></tr><tr><td colspan="3">折半插入排序的比较次数与初始序列无关</td></tr><tr><td rowspan="3">希尔排序</td><td>思想</td><td colspan="2">把待排序表相隔几个元素分割成几个子表对每个子表分别进行直接插入排序整个表中的元素已基本有序时,再对全体记录进行一次直接插入排序</td></tr><tr><td>代码</td><td colspan="2">void ShellSort(ElemType A[],int n){int dk,i,j;for(dk=n/2;dk&gt;=1;dk=dk/2)for(i=dk+1;i&lt;=n;i++)if(A[i]&lt;A[i-dk]){A[0]=A[i];for(j=i-dk;j&gt;0&amp;&amp;A[0]&lt;A[j];j-=dk)A[j+dk]=A[j];A[j+dk]=A[0);}</td></tr><tr><td>过程</td><td colspan="2"><img src="images/p01_4db1277fbc6889e180635d40f19f134d2474c290e3a100d5c63d2c4437b364fa.jpg"/> <img src="images/p01_8ddafb550849685a4f48735038ef89e83228d03edb6a17563defc6dee74eae2c.jpg"/> <img src="images/p01_a0baf258665012da2652f8ef52c86db31bb7814a60e6a299cc66c2bc5e93fbcf.jpg"/>1dk=5/2=2, 第一轮步长dk为2 2i=dk+1=3, 本轮要对3所在子表排序 <img src="images/p01_e262ea670840aab82c09bb05ff5155c106a4f0d69b0be05ec00dd833a09f2726.jpg"/> <img src="images/p01_97c26891612b6745d45687b6984f32cf184d3cf01888acc6699715b7da0e6029.jpg"/> <img src="images/p01_371ce1dac1b14ebecdaea1db4d8eedcd40234f2e3049aa6db09ce71131fb4206.jpg"/>4i++=-4, 本轮要对4所在子表排序 5A[4]&lt;A[2], 将A[4]复制到哨兵位 6)=2, A[0]&lt;A[2], 将A[2]后移到A[4]<img src="images/p01_82eb7be1f08fed8a6c71d6d0a92e7cbd8e503030b11b26b0ab6199037178b945.jpg"/> <img src="images/p01_8aaca3add45c3b32878f4875f7bb4f4fc57c4e9353404c303a754bd107735679.jpg"/> <img src="images/p01_edde6312c649d7936ad87128fa19b6feab618dcd585e2e75e0eaea12394094fd.jpg"/>7j=-0, 结束for循环将哨兵位复制到A[2], 结束排序 8i++=-5, 本轮要对5所在子表排序 9A[5]&lt;A[3], 将A[5]复制到哨兵位<img src="images/p01_c169bfc8ab698b225a648c0d297ea98103fb2d7908ceeb4fcfa4cfbdf542bc2a.jpg"/> <img src="images/p01_056d6415e1ac4842b8de3037c466a63ddffa5023c31ac5016984368a67286090.jpg"/> <img src="images/p01_d18d1a5367c4d094e784904027d7a1cf1910c4bd323202a71761797888093ff5.jpg"/>10j=-3, A[0]&lt;A[3], 将A[3]后移到A[5] 11j=-1, A[0]&lt;A[1], 将A[1]后移到A[3] 12j=-1&lt;0, 结束for循环将哨兵位复制到A[1], 结束排序</td></tr><tr><td>希尔排序</td><td>过程</td><td colspan="2"><img src="images/p01_c044ec4eb4acf39df9891f07ae638d67fd7a975e46f4ff8423123a1787b42c0e.jpg"/>3dk=2/2=1,周二轮步长dk为13i=dk+1=2,本轮要对2所在子表(的一部分)排序5A[2]&gt;A[1],无须排序<img src="images/p01_c08e9d65f4357f7b1708b1ba7bc82bafe0421a30583bfb53db58d1b0e7d60c5f.jpg"/>3i++=3,本轮要对3所在子表(的一部分)排序 <img src="images/p01_0e081655c6e1afbfb0eccf4a0f818f0a74fe7a852ce1e8f7f301c8a6baf979d9.jpg"/> <img src="images/p01_fc2a773efe30a09de6f993c4147f4e019166b956732e7fbb26f6a84e646dd02a.jpg"/>7A[3]&lt;A[2],将A[3]复制到哨兵位 8j=-2,A[0]&lt;A[2],将A[2]后移到A[3]<img src="images/p01_e57af67c753afb1bbcf23b7d72c9665d633a819614a3a8d3eeb0279961156958.jpg"/> <img src="images/p01_5763c0d7f0dbd2e2f245c4e8584a1a84f7879f6636fcd4c790fb973a92d13f61.jpg"/> <img src="images/p01_2c520f43393cbed590d5d1eb6aea4a8a6f431321c42f80081257a465c6d18889.jpg"/>3i++=4,本轮要对4所在子表(的一部分)排序 9A[4]&gt;A[3],无须排序<img src="images/p01_356bc112a2a61af0572ffb2842ef7df166feb4987fa85b4f7b6aeeaef470ffe2.jpg"/> <img src="images/p01_c515a510b36410139bee1dbc7a000964a163c0e707e7f7171551b29aefdcf439.jpg"/> <img src="images/p01_546a3c53b38adade9851490b22da37951261e7d1e2c84233c51c953c8e49314a.jpg"/>2i++=5,本轮要对5所在子表排序 2A[5]&lt;A[4],将A[5]复制到哨兵位 3j=-4,A[0]&lt;A[4],将A[4]后移到A[5]<img src="images/p01_56aae75d2ea291f1e3209867142ff33dd741903ef4e285042f4a992ccc8bd5a7.jpg"/> 4j=3,A[0]&lt;A[3],将A[3]后移到A[4] <img src="images/p01_7e7d49fb6ee5e225773b91b3b07a9b2bef0bbae62e0dce7112428ed4d07fdb44.jpg"/>6j=-2,A[0]-A[2],结束for循环将哨兵位复制到A[3],结束排序【注】相同元素排序时若处于同一子表,则本轮二者相对顺序不变,否则可能改变</td></tr><tr><td rowspan="3">冒泡排序</td><td>思想</td><td colspan="2">从前往后(从后往前也行)依次比较相邻元素如果逆序则交换不断循环直到有序</td></tr><tr><td>代码</td><td colspan="2">void BubbleSort(ElemType A[],int n){for(int i=0;ibool flag=false;for(int j=n-1;j&gt;i;j--)if(A[j-1]&gt;A[j]){swap(A[j-1],A[j]);flag=true;}if(flag==false)return;}</td></tr><tr><td>过程</td><td colspan="2"><img src="images/p01_491c44e5fd4bf06aef85a0075bedbf2854cde10a16c7dbef0102d370b43008e2.jpg"/>1i=0,开始第一轮排序,设置flag=false 2j=4,A[3]&gt;A[4],交换,设置flag=true 3j=3,A[2]&gt;A[3],交换,设置flag=true<img src="images/p01_f6a0efd2097ee4195769cd8eccb7067ffcb26629db381a73a64001ad0ce239b0.jpg"/>4j=2,A[1]&gt;A[2],交换,设置flag=true 5j=1,A[0]&gt;A[1],交换,设置flag=true 6i=1,开始第二轮排序,设置flag=false<img src="images/p01_f39441fb2a49614f4e8e3041535924fa20358f03e1330b1d00ca3e0052f4ad8d.jpg"/> <img src="images/p01_5669d3e2b54b76408f8df6ce5e593372bbf00a25c1fe958a729e34737fa2f68f.jpg"/> <img src="images/p01_4a9f6df170cd51c973280e4ae3d8788c4493beac7b81f4c5d5cbd5c67b99a325.jpg"/>7j=4,A[3]&lt;A[4],无须排序 8j=3,A[2]&gt;A[3],交换,设置flag=true 9j=2,A[1]&gt;A[2],无须排序<img src="images/p01_1515b9d6e8b444a6c9f5eb87fbc1984771a7d5f83456ba2bbd55f5ec7eb65e96.jpg"/> <img src="images/p01_643be2f8b0b9c4baa690517b094b91e7ea961a142472cbf9b2ee3f74dc33999e.jpg"/> <img src="images/p01_58f3c188a660bb78856098924ac1569d0124fcecea76e9886bc087647f0ed73d.jpg"/>8j=2,开始第三轮排序,设置flag=false 1j=4,A[3]&gt;A[4],交换,设置flag=true 1j=3,A[2]&lt;A[3],无须排序<img src="images/p01_43b3eda36d6529ce9a43fd2bb0387f137d1fc9d364c1b10feef9a0a3db5c434b.jpg"/> <img src="images/p01_cccff095fd9c43982a8e60b9765fd60294ce2bc7cd1a1a61553c68126f3f8e5d.jpg"/> <img src="images/p01_6fa48f35377ba5a0355324d45603d1e8bab943851f20a3ecc50f2ef1de35c17e.jpg"/>8j=3,开始第四轮排序,设置flag=false 9j=4,A[3]&lt;A[4],无须排序 10flag-=false,结束排序</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="4">快速排序</td><td rowspan="2">思想</td><td>1.选择一个元素作为枢纽(选择表中第一个元素)2.让枢纽左边存储小于枢纽的元素,右边存储大于枢纽的元素</td></tr><tr><td>表左右侧设立low,high指针,初始low=0,high=L.length-1high指针往左(小)走,碰到比枢纽元素小的就把元素放到low位置,然后操作low指针low指针往右(大)走,碰到比枢纽元素大的就把元素放到high位置,然后操作high指针</td></tr><tr><td>代码</td><td>void QuickSort(ElemType A[],int low,int high){if(low{int pivotpos=Partition(A,low,high);QuickSort(A,low,pivotpos-1);QuickSort(A,pivotpos+1,high);} }int Partition(ElemType A[],int low,int high){ElemType pivot=A[low];while(low{while(low==pivot)high--;A[low]=A[high];while(lowlow+A[low];}A[low]=pivot;return low;}</td></tr><tr><td>过程</td><td>图中每一步都是完成文字描述的操作后的结果展示<img src="images/p01_3863ad26ec093ceb7fd95aa4c165f407a1db73881d24404be003df7babde3236.jpg"/> <img src="images/p01_4c58a5e6973d56d8c4f73c194c83aea2796ebf447e01b1def3782646b2b367d4.jpg"/> <img src="images/p01_422003de9bf0f32e95d5de74c7efcd8e1eb269c3d606cc16236dec9a31ae1fad.jpg"/>2low3low4low5low6low7low8low9low10low11low12low13low14low15low16low17low18low19low20low21low22low23low24low25low26low27low28low29low30low31low32low33low34low35low36low37low38low39low40low41low42low43low44low45low46low47low48low49low50low51low52low53low54low55low56low57low58low59low60low61low62low63low64low65low66low67low68low69low70low71low72low73low74low75low76low77low78low79low80low81low82low83low84low85low86low87low88low89low90low91low92low93low94low95low96low97low98low99low100low101low102low103low104low105low106low107low108low109low110low111low112low113low114low115low116low117low118low119low120low121low122low123low124low125low126low127low128low129low130low131low132low133low134low135low136low137low138low139low140low141low142low143low144low145low146low147low148low149low150low151low152low153low154low155low156low157low158low159low160low161low162low163low164low165low166low167low168low169low170low171low172low173low174low175low176low177low178low179low180low181low182low183low184low185low186low187low188low189low190low191low192low193low194low195low196low197low198low199low200low201low202low203low204low205low206low207low208low209low210low211low212low213low214low215low216low217low218low219low220low221low222low223low224low225low226low227low228low229low230low231low232low233low234low235low236low237low238low239low240low241low242low243low244low245low246low247low248low249low250low251low252low253low254low255low256low257low258low259low260low261low262low263low264low265low266low267low268low269low270low271low272low273low274low275low276low277low278low279low280low281low282low283low284low285low286low287low288low289low290low291low292low293low294low295low296low297low298low299low300low301low302low303low304low305low306low307low308low309low310low311low312low313low314low315low316low317low318low319low320low321low322low323low324low325low326low327low328low329low330low331low332low333low334low335low336low337low338low339low340low341low342low343low344low345low346low347low348low349low350low351low352low353low354low355low356low357low358low359low360low361low362low363low364low365low366low367low368low369low370low371low372low373low374low375low376low377low378low379low380low381low382low383low384low385low386low387low388low389low390low391low392low393low394low395low396low397low398low399low400low401low402low403low404low405low406low407low408low409low410low411low412low413low414low415low416low417low418low419low420low421low422low423low424low425low426low427low428low429low430low431low432low433low434low435low436low437low438low439low440low441low442low443low444low445low446low447low448low449low450low451low452low453low454low455low456low457low458low459low460low461low462low463low464low465low466low467low468low469low470low471low472low473low474low475low476low477low478low479low480low481low482low483low484low485low486low487low488low489low490low491low492low493low494low495low496low497low498low499low500low501low502low503low504low505low506low507low508low509low510low511low512low513low514low515low516low517low518low519low520low521low522low523low524low525low526low527low528low529low530low531low532low533low534low535low536low537low538low539low540low541low542low543low544low545low546low547low548low549low550low551low552low553low554low555low556low557low558low559low560low561low562low563low564low565low566low567low568low569low570low571low572low573low574low575low576low577low578low579low580low581low582low583low584low585low586low587low588low589low590low591low592low593low594low595low596low597low598low599low600low601low602low603low604low605low606low607low608low609low610low611low612low613low614low615low616low617low618low619low620low621low622low623low624low625low626low627low628low629low630low631low632low633low634low635low636low637low638low639low640low641low642low643low644low645low646low647low648low649low650low651low652low653low654low655low656low657low658low659low660low661low662low663low664low665low666low667low668low669low670low671low672low673low674low675low676low677low678low679low680low681low682low683low684low685low686low687low688low689low690low691low692low693low694low695low696low697low698low699low700low701low702low703low704low705low706low707low708low709low710low711low712low713low714low715low716low717low718low719low720low721low722low723low724low725low726low727low728low729low730low731low732low733low734low735low736low737low738low739low740low741|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td>快速排序</td><td>过程</td><td></td><td></td></tr><tr><td rowspan="3">简单选择排序</td><td>思想</td><td colspan="2">每一趟排序在无序序列中找到最小的元素与无序序列的第一个元素交换直到整体有序</td></tr><tr><td>代码</td><td>void SelectSort(ElemType A[],int n){for(int i=0;iint min=i;for(int j=i+1;jif(A[j])min=j;if(min!=i) swap(A[i],A[min]);}</td><td>void SelectSort(ElemType A[],int n){for(int i=0;iint min=i;for(int j=i+1;jif(A[j])min=j;if(min!=i) swap(A[i],A[min]);}}</td></tr><tr><td>过程</td><td><img src="images/p01_b3acba562ea1561f5d019f94f72f80c874daf031e63a53c1b6926cd64f48a59d.jpg"/> <img src="images/p01_a0dc101209d4be8f3d11df12da549bf24ab06c3155c166f20c179704aa22dcf6.jpg"/> <img src="images/p01_f09bd41a7fcc18bc5df100367e73e5e26a559f3301d2242d34e5cdd8ef0bd1bc.jpg"/>②j=1,A[1]&lt;A[min],修改min=1<img src="images/p01_97f2d2400b7da7abed66c6bc95cf72101ee65c2f81869469f1d58d4953437cf9.jpg"/> <img src="images/p01_5664353e30d95dcbcfc9a028715ce6b02504264a8b5eeecc85b68d63f1cca4b1.jpg"/> <img src="images/p01_8dde7e51a8f6cc83f2934e4149f20d98900f82789d3f1a1a4f4babf5fd0d066b.jpg"/><img src="images/p01_05d4f812628356a1a8aeb1ee5df63ded3284ca5a9adf586d4b92a0c104632382.jpg"/> <img src="images/p01_0800a0e1988f06db42b5f9155474731ab7852d5e8a3c0326e3a30037d8a05c5f.jpg"/> <img src="images/p01_1e10a4c3c9bf3f70bc0e0ac454ff615a481000aab32217c6404308d4d2bfe7b8.jpg"/>⑦minzi,交换A[min]和Ai] ⑨j=2,A[2]&gt;A[min],j++</td><td><img src="images/p01_b3acba562ea1561f5d019f94f72f80c874daf031e63a53c1b6926cd64f48a59d.jpg"/> <img src="images/p01_a0dc101209d4be8f3d11df12da549bf24ab06c3155c166f20c179704aa22dcf6.jpg"/> <img src="images/p01_f09bd41a7fcc18bc5df100367e73e5e26a559f3301d2242d34e5cdd8ef0bd1bc.jpg"/>②j=1,A[1]&lt;A[min],修改min=1<img src="images/p01_97f2d2400b7da7abed66c6bc95cf72101ee65c2f81869469f1d58d4953437cf9.jpg"/> <img src="images/p01_5664353e30d95dcbcfc9a028715ce6b02504264a8b5eeecc85b68d63f1cca4b1.jpg"/> <img src="images/p01_8dde7e51a8f6cc83f2934e4149f20d98900f82789d3f1a1a4f4babf5fd0d066b.jpg"/><img src="images/p01_05d4f812628356a1a8aeb1ee5df63ded3284ca5a9adf586d4b92a0c104632382.jpg"/> <img src="images/p01_0800a0e1988f06db42b5f9155474731ab7852d5e8a3c0326e3a30037d8a05c5f.jpg"/> <img src="images/p01_1e10a4c3c9bf3f70bc0e0ac454ff615a481000aab32217c6404308d4d2bfe7b8.jpg"/>⑦minzi,交换A[min]和Ai] ⑨j=2,A[2]&gt;A[min],j++</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="6">简单选择排序</td><td rowspan="6">过程</td><td colspan="2"><img src="images/p01_5f34c36728feba9f711ba04d44ac384aaf5770c361de081cf67e13f603bc25c2.jpg"/> <img src="images/p01_63d3baa1d0c4a18e123baa6e9c15e35093e4034954b9c5a5daa8077df8d3fd4b.jpg"/> <img src="images/p01_d1ba96a76b0ff57c58816b80602970aae283b432472f1f78332fe540f3dccabb.jpg"/></td></tr><tr><td colspan="2"><img src="images/p01_fedfb741fb54c3af2c1b91b4c167a9e26fb7979bde62ec943ec4a867540a7cac.jpg"/> <img src="images/p01_0a93285fd384f610b634c062d8e00cf02138ee45bdbb68985aa6bcc47f217109.jpg"/> <img src="images/p01_02479a45d56b4dddd145683613a29592fb8ce78e4aea66b98d66ec55ca01844d.jpg"/></td></tr><tr><td colspan="2"><img src="images/p01_b8fb03fc6456902510aae7af5eff0ad142acf2dd6e809a41170ef834d516a819.jpg"/> <img src="images/p01_92bba37dc20df8e60907e1f8747e6133f70efd3ad002a2d9367230273490183c.jpg"/> <img src="images/p01_0f6fcfd3eefdcc81357f4ce08461fb8874c445e09abd7c2528c743ca7213482c.jpg"/></td></tr><tr><td colspan="2"><img src="images/p01_40dd6a489fb28e45e88e82784471ab2d64f5f7af813456da813e8677dd6c15a6.jpg"/> <img src="images/p01_8e7bf8e810434e7ebf642771721aa5b5a7821033e11a45ac825c89bc7a275ce4.jpg"/> <img src="images/p01_becc6da22fbf5c45dc62d701cd65d89fe5a2f9e55793d0a18aa029932d1b38af.jpg"/></td></tr><tr><td colspan="2"><img src="images/p01_517a47fd325ad8df47c16bc6c656df02acd1259192b873a5e7d5f5fcf6be56ce.jpg"/> <img src="images/p01_1670236b28e3d4524e650d68060dd887302607695b78cb0fbd31f2bf23ec1086.jpg"/> <img src="images/p01_07b79a489c5d0fcdf2eb763f4cc0c97106a7a6a708d78288063ac1f2aa7b575f.jpg"/>@j=5, A[5]&lt;A[min], 修改min=5</td></tr><tr><td colspan="2"><img src="images/p01_602b75a2353d5d59a006656378037815d25f1382ffc96e2a836009521fa773ab.jpg"/> <img src="images/p01_07dcd9c9908d04733cadedbdefab3ec81b9ba493d2dcb78989cbf7a23d56555c.jpg"/></td></tr><tr><td rowspan="12">堆排序</td><td rowspan="3">概念</td><td>大根堆</td><td>L(i)&gt;=L(2i)且L(i)&gt;=L(2i+1)</td></tr><tr><td>小根堆</td><td>L(i)&lt;=L(2i)且L(i)&lt;=L(2i+1)</td></tr><tr><td colspan="2">可以将大根堆视为一棵每个根节点均大于等于其孩子节点的完全二叉树可以将小根堆视为一棵每个根节点均小于等于其孩子节点的完全二叉树</td></tr><tr><td rowspan="7">思想(大根堆为例)</td><td colspan="2">每次输出堆顶元素,然后将堆底元素送入堆顶调整堆来继续保持大根堆性质,再输出堆顶元素,直到整体有序</td></tr><tr><td rowspan="3">1.建堆</td><td>从最后一个分支节点所在子树开始根节点与较大孩子互换(两孩子相同的时候选择左孩子)</td></tr><tr><td>逐个从后往前让所有子树满足大根堆定义(实际上调整了所有节点所在子树)</td></tr><tr><td>只进行一次</td></tr><tr><td rowspan="3">2.交换堆顶和堆底元素</td><td>找到堆顶和堆底元素并交换</td></tr><tr><td>从堆顶开始把剩余的l-1个元素调整成大根堆(实际上只调整了被影响的节点所在子树)</td></tr><tr><td>不断重复这一步</td></tr><tr><td rowspan="2">结果</td><td>大根堆</td><td>递增</td></tr><tr><td>小根堆</td><td>递减</td></tr></table>

<table><tr><td rowspan="2">堆排序</td><td>代码(大根堆为例)</td><td>void BuildMaxHeap(ElemType A[],int len){for(int i=len/2;i&gt;0;i--)HeadAdjust(A,i,len);}void HeadAdjust(ElemType A[],int k,int len){A[0]=A[k];for(int i=2*k;i&lt;=len;i*=2){if(i=A[i]);i++;if(A[0]&gt;=A[i]) break;else{A[k]=A[i];k=i;}}A[k]=A[0];}void HeadSort(ElemType A[],int len){BuildMaxHeap(A,len);for(int i=len;i&gt;1;i--){Swap(A[i],A[1]);HeadAdjust(A,1,i-1);}</td></tr><tr><td>过程(大根堆为例)</td><td><img src="images/p01_8dfb4eb844702076279849c63ecbe882c65cc7f96c0ca381153b8fa3da7c5479.jpg"/>49 38 65 97 76 13 27 491最后一个分支节点97所在子树满足大根堆继续向前调整4997 65 13 274997 65 38 76 13 27 494刚才的调整导致38所在子树不满足大根堆重新调整该子树根节点38与较大的孩子49交换384刚才的调整导致38所在子树不满足大根堆重新调整该子树根节点49与较大的孩子76交换384刚才的调整导致38所在子树不满足大根堆重新调整该子树,38与左孩子49交换</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td>堆排序</td><td>过程(大根堆为例)</td><td colspan="2"></td></tr><tr><td rowspan="3">归并排序</td><td rowspan="3">思想</td><td colspan="2">将两个或两个以上的有序表合并成一个有序表的过程将两个有序表合并成一个有序表的过程称为2路归并</td></tr><tr><td colspan="2">假设初始序列含有n个记录,则可将其看成n个有序的子序列每个子序列的长度为1,然后两两归并得到[n/2]个长度为2或1的有序子序列再两两归并,如此重复,直至得到一个长度为n的有序序列为止</td></tr><tr><td colspan="2">归并时选择较小值复制到保存结果的数组A[]中,如果B[i]≤B[j],则接下来是B[i++]比B[j]如果B[i]&gt;B[j],则接下来是B[i]比B[j++]</td></tr><tr><td rowspan="5">归并排序</td><td>代码</td><td colspan="2">ElemType *B=(ElemType*)malloc((n+1)*sizeof(ElemType));void Merge(ElemType A[],int low,int mid,int high){int i,j,k;for(k=low;k&lt;=high;k++)B[k]=A[k];for(i=low;j=mid+1,k=i;i&lt;=mid&amp;&amp;j&lt;=high;k++)if(B[i]&lt;=B[j])A[k]=B[i++];elseA[k]=B[j++];}while(i&lt;=mid) A[k++] = B[i++];while(j&lt;=high) A[k++] = B[j++];}void MergeSort(ElemType A[],int low,int high){if(low&lt;high){int mid=(low+high)/2;MergeSort(A,low,mid);MergeSort(A,mid+1,high);Merge(A,low,mid,high);}</td></tr><tr><td rowspan="4">过程</td><td>初始状态第一趟归并后第二趟归并后第三趟归并后</td><td><img src="images/p01_eba666d35f13d09cab00f288260a84de233c2ca6e3e6360e83844194da5c5c5f.jpg"/></td></tr><tr><td>第一趟归并比较序列</td><td>32-4,55-49,97-49</td></tr><tr><td>第二趟归并比较序列</td><td>4-49,32-49,49-99</td></tr><tr><td>第三趟归并比较序列</td><td>4-49,32-49,49-49(出现相同的元素时选择左半段为较小的那个)55-4955-97</td></tr><tr><td rowspan="2">基数排序</td><td rowspan="2">思想</td><td colspan="2">不比较关键字的大小,根据关键字中各位的值对排序记录进行若干趟“分配”和“收集”实现排序</td></tr><tr><td colspan="2">默认使用最低位优先LSD法,先按照个位数排序,再按照十位数排序最后按百位数排序</td></tr></table>

<table><tr><td rowspan="31">基数排序</td><td rowspan="31">过程</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>278</td><td>109</td><td>063</td><td>930</td><td>589</td><td>184</td><td>505</td><td>269</td><td>008</td><td>083</td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>269</td><td></td><td></td></tr><tr><td></td><td></td><td></td><td>083</td><td></td><td></td><td></td><td></td><td>008</td><td>589</td><td></td><td></td></tr><tr><td>930</td><td></td><td></td><td>063</td><td>184</td><td>505</td><td></td><td></td><td>278</td><td>109</td><td></td><td></td></tr><tr><td>↑f[0]</td><td>↑f[1]</td><td>↑f[2]</td><td>↑f[3]</td><td>↑f[4]</td><td>↑f[5]</td><td>↑f[6]</td><td>↑f[7]</td><td>↑f[8]</td><td>↑f[9]</td><td></td><td></td></tr><tr><td colspan="10">第一趟分配:将数据按照个位数分配到10个队列</td><td></td><td></td></tr><tr><td>930</td><td>063</td><td>083</td><td>184</td><td>505</td><td>278</td><td>008</td><td>109</td><td>589</td><td>269</td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>↑f[0]</td><td>↑f[1]</td><td>↑f[2]</td><td>↑f[3]</td><td>↑f[4]</td><td>↑f[5]</td><td>↑f[6]</td><td>↑f[7]</td><td>↑f[8]</td><td>↑f[9]</td><td></td><td></td></tr><tr><td colspan="10">第一趟收集:按照队列顺序依次收集</td><td></td><td></td></tr><tr><td>930</td><td>063</td><td>083</td><td>184</td><td>505</td><td>278</td><td>008</td><td>109</td><td>589</td><td>269</td><td></td><td></td></tr><tr><td>109</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>589</td><td></td><td></td><td></td></tr><tr><td>008</td><td></td><td></td><td></td><td></td><td></td><td>269</td><td></td><td>184</td><td></td><td></td><td></td></tr><tr><td>505</td><td></td><td></td><td>930</td><td></td><td></td><td>063</td><td>278</td><td>083</td><td></td><td></td><td></td></tr><tr><td>↑f[0]</td><td>↑f[1]</td><td>↑f[2]</td><td>↑f[3]</td><td>↑f[4]</td><td>↑f[5]</td><td>↑f[6]</td><td>↑f[7]</td><td>↑f[8]</td><td>↑f[9]</td><td></td><td></td></tr><tr><td colspan="10">第二趟分配:将数据按照十位数分配到10个队列</td><td></td><td></td></tr><tr><td>505</td><td>008</td><td>109</td><td>930</td><td>063</td><td>269</td><td>278</td><td>083</td><td>184</td><td>589</td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>↑f[0]</td><td>↑f[1]</td><td>↑f[2]</td><td>↑f[3]</td><td>↑f[4]</td><td>↑f[5]</td><td>↑f[6]</td><td>↑f[7]</td><td>↑f[8]</td><td>↑f[9]</td><td></td><td></td></tr><tr><td colspan="10">第二趟收集:按照队列顺序依次收集</td><td></td><td></td></tr><tr><td>505</td><td>008</td><td>109</td><td>930</td><td>063</td><td>269</td><td>278</td><td>083</td><td>184</td><td>589</td><td></td><td></td></tr><tr><td>083</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>063</td><td>184</td><td>278</td><td></td><td></td><td>589</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>008</td><td>109</td><td>269</td><td></td><td></td><td>505</td><td></td><td></td><td></td><td>930</td><td></td><td></td></tr><tr><td>↑f[0]</td><td>↑f[1]</td><td>↑f[2]</td><td>↑f[3]</td><td>↑f[4]</td><td>↑f[5]</td><td>↑f[6]</td><td>↑f[7]</td><td>↑f[8]</td><td>↑f[9]</td><td></td><td></td></tr><tr><td colspan="10">第三趟分配:将数据按照百位数分配到10个队列</td><td></td><td></td></tr><tr><td>008</td><td>063</td><td>083</td><td>109</td><td>184</td><td>269</td><td>278</td><td>505</td><td>589</td><td>930</td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>↑f[0]</td><td>↑f[1]</td><td>↑f[2]</td><td>↑f[3]</td><td>↑f[4]</td><td>↑f[5]</td><td>↑f[6]</td><td>↑f[7]</td><td>↑f[8]</td><td>↑f[9]</td><td></td><td></td></tr><tr><td colspan="10">第三趟收集:按照队列顺序依次收集结束排序</td><td></td><td></td></tr></table>

<table><tr><td rowspan="21">外部排序</td><td rowspan="2">思想</td><td colspan="2">指待排序的记录数目很大,无法一次性调入内存整个排序过程就必须借用外存分批调入内存才能完成</td></tr><tr><td colspan="2">通过内部排序获得初始归并段,再将初始归并段进行归并</td></tr><tr><td>开销</td><td colspan="2">外部排序总时间=内部排序时间(生成初始归并段)+外存信息读/写时间+内部归并时间(对初始归并段进行归并)</td></tr><tr><td rowspan="3">磁盘Io次数</td><td colspan="2">对外存上的信息的读/写是以物理块为单位的外存信息读/写时间取决于磁盘块数量</td></tr><tr><td rowspan="2">假设一个含有10000个记录的文件通过10次内部排序得到10个初始归并段每个磁盘块可容纳200个记录通过4趟二路归并完成排序</td><td>10个初始归并段共占据50个磁盘块则生成初始归并段一共需要读50次,写50次</td></tr><tr><td>对初始归并段的每趟归并都需要将所有归并段读写一次则4趟归并一共需要读4*50次,写4*50次</td></tr><tr><td rowspan="8">逻辑</td><td colspan="2">提高外部排序效率↓减少外部排序时间↓由于外存的读写时间远大于内部排序、内部归并时间,因此要减少io次数↓一般情况下,对m个初始归并段进行k路平衡归并时,归并趟数s=[logkm]↓优化策略:1.增加归并路数k2.减少初始归并段个数m</td></tr><tr><td rowspan="3">1.增加归并路数k</td><td>归并路数过多会导致内存缓冲区太多,内部归并时间随k增长而增长,最终抵消由于增大k而缩短的io时间收益</td></tr><tr><td>为了使内部归并时间不受归并路数k的影响,引入败者树</td></tr><tr><td>可以通过败者树完成初始归并段的内部归并比普通内部归并的流程少了很多比较次数</td></tr><tr><td rowspan="4">2.减少初始归并段个数m</td><td>归并段个数=总数据量(外部文件中记录数)/初始归并段中数据量(归并段中记录数)</td></tr><tr><td>而初始归并段中数据量取决于内存大小,上限受到影响</td></tr><tr><td>置换-选择排序可使初始归并段中记录数上限不受内存大小限制</td></tr><tr><td>使用置换-选择排序生成初始归并段会使各归并段长度不一,可使用最佳归并树组织长短不等的初始归并段进行归并排序,使io次数最少</td></tr><tr><td rowspan="7">败者树</td><td colspan="2">胜者继续比较,败者留下姓名(段号)</td></tr><tr><td colspan="2">每次选出一个冠军后输出,冠军所在段的下一个新记录进入叶子新纪录和父节点指示的败者段对应的叶子记录比较</td></tr><tr><td colspan="2">败者树必须是一棵完全二叉树</td></tr><tr><td colspan="2">k路归并第一次构造败者树需要对比k-1次</td></tr><tr><td colspan="2">k路归并的败者树深度为[log2k]+1</td></tr><tr><td colspan="2">从k个记录中选择最小关键字,仅需进行[log2k]次</td></tr><tr><td colspan="2">归并所有归并段的总比较次数=(n-1)[log2r]</td></tr></table>

![](images/p01_ea93dcb2506d92e607a95c5e94031783ca526ab230a812aa35c4db428c2c999d.jpg)

BOK408-数据结构知识点速算于1.

<table><tr><td rowspan="8">外部排序</td><td>败者树</td><td>[1] 胜者为10,记录10所在段号2,输出10 ①胜者为10,记录10所在段号2,输出10 ②10所在段2的新纪录33进入叶子节点 ③胜者为10,记录10所在段号2,输出10 ④胜者为10,记录10所在段号2,输出10 ⑤胜者为10,记录10所在段号2,输出10 ⑥胜者为10,记录10所在段号2,输出10 ⑦胜者为10,记录10所在段号2,输出10 ⑧胜者为10,记录10所在段号2,输出10 ⑨胜者为10,记录10所在段号2,输出10 ⑩胜者为10,记录10所在段号2,输出10 ⑪胜者为10,记录10所在段号2,输出10 ⑫胜者为10,记录10所在段号2,输出10 ⑬胜者为10,记录10所在段号2,输出10 ⑭胜者为10,记录10所在段号2,输出10 ⑮胜者为10,记录10所在段号2,输出10 ⑯胜者为10,记录10所在段号2,输出10 ⑰胜者为10,记录10所在段号2,输出10 ⑱胜者为10,记录10所在段号2,输出10 ⑲胜者为10,记录10所在段号2,输出10 ⑳胜者为10,记录10所在段号2,输出10 ㉑胜者为10,记录10所在段号2,输出10 ㉒胜者为10,记录10所在段号2,输出10 ㉓胜者为10,记录10所在段号2,输出10 ㉔胜者为10,记录10所在段号2,输出10 ㉕胜者为10,记录10所在段号2,输出10 ㉖胜者为10,记录10所在段号2,输出10 ㉗胜者为10,记录10所在段号2,输出10 ㉘胜者为10,记录10所在段号2,输出10 ㉙胜者为10,记录10所在段号2,输出10 ㉚胜者为10,记录10所在段号2,输出10 ㉛胜者为10,记录10所在段号2,输出10 ㉜胜者为10,记录10所在段号2,输出10 ㉝胜者为10,记录10所在段号2,输出10 ㉞胜者为10,记录10所在段号2,输出10 ㉟胜者为10,记录10所在段号2,输出10 ㉟胜者为10,</td><td></td></tr><tr><td rowspan="7">置换-选择排序</td><td colspan="2">1.从待排序文件FI输入记录到工作区WA</td></tr><tr><td colspan="2">2.从工作区WA中选出其中关键字取最小值的记录,记为MINIMAX</td></tr><tr><td colspan="2">3.将MINIMAX记录输出到输出文件FO</td></tr><tr><td colspan="2">4.若FI不空,从FI输入下一个记录到WA</td></tr><tr><td colspan="2">5.从WA中所有关键字比MINIMAX记录的关键字大的记录中选出最小关键字记录,作为新的MINIMAX</td></tr><tr><td colspan="2">6.重复3~5,直到WA中选不出新的MINIMAX,由此得到一个初始归并段,输出一个归并段的结束标志到FO</td></tr><tr><td colspan="2">7.重复2~6,直到WA空,得到全部初始归并段</td></tr></table>

<table><tr><td>输出文件FO</td><td>工作区WA假设内存工作区最多容纳3个记录</td><td>输入文件FI49 39 46 38 29 14 61</td></tr></table>

①输入3个记录到工作区

<table><tr><td>输出文件FO</td><td>工作区WA49 39 46假设内存工作区最多容纳3个记录</td><td>输入文件FI38 29 14 61</td></tr></table>

②选出最小值

<table><tr><td>输出文件FO39</td><td>工作区WA49 46 38假设内存工作区最多容纳3个记录</td><td>输入文件FI29 14 61</td></tr></table>

③输出该最小值记录，并从输入文件补上一个记录

<table><tr><td>输出文件FO39</td><td>工作区WA49 46 38假设内存工作区最多容纳3个记录</td><td>输入文件FI29 14 61</td></tr></table>

④选出工作区中大于39的最小值

<table><tr><td>输出文件FO39 46</td><td>工作区WA49 38 29假设内存工作区最多容纳3个记录</td><td>输入文件FI14 61</td></tr></table>

⑤输出该最小值记录，并从输入文件补上一个记录

<table><tr><td>输出文件FO39 46</td><td>工作区WA49 38 29假设内存工作区最多容纳3个记录</td><td>输入文件FI14 61</td></tr></table>

⑥选出工作区中大于46的最小值  
外部排序

<table><tr><td>输出文件FO39 46 49</td><td>工作区WA38 29 14假设内存工作区最多容纳3个记录</td><td>输入文件FI61</td></tr></table>

⑦输出该最小值记录，并从输入文件补上一个记录

<table><tr><td>输出文件FO39 46 49</td><td>工作区WA38 29 14假设内存工作区最多容纳3个记录</td><td>输入文件FI61</td></tr></table>

⑥工作区中不存在大于49的最小值，由此得到第一个初始归并段[39,46,49]

<table><tr><td>输出文件FO39 46 49</td><td>工作区WA38 29 14假设内存工作区最多容纳3个记录</td><td>输入文件FI61</td></tr></table>

⑨选出最小值

<table><tr><td>输出文件FO39 46 4914</td><td>工作区WA38 29 61假设内存工作区最多容纳3个记录</td><td>输入文件FI</td></tr></table>

⑩输出该最小值记录，并从输入文件补上一个记录

<table><tr><td>输出文件FO39 46 4214</td><td>工作区WA38 29 61假设内存工作区最多容纳3个记录</td><td>输入文件FI</td></tr></table>

⑪选出工作区中大于14的最小值  
![](images/p01_d0a6c60876d54763edac256a0c9f48c64ec641903a347efe3a4cb68913751bab.jpg)  
⑫输出该最小值记录

<table><tr><td rowspan="6">外部排序</td><td rowspan="2">置换-选择排序</td><td>输出文件FO39 46 4914 29</td><td>工作区WA38 61假设内存工作区最多容纳3个记录</td><td>输入文件FI</td></tr><tr><td colspan="3">3选出工作区中大于29的最小值<img src="images/p01_d74b8a12b1a1f5cd6b7d098ed93bf3f86012e474400ce76bfcd6384fc8037806.jpg"/>4输出该最小值记录<img src="images/p01_e50a6fb319499b0603596d647b92c2490d49fdd06b9770275516eb7415914034.jpg"/>5选出工作区中大于29的最小值<img src="images/p01_2c9b357c2c7b1289c03a7bc9a9e755be4b2fd097843e6182e3514ecd7ac68c91.jpg"/>6输出该最小值记录,工作区为空,得到第二个初始归并段(14,29,38,61)</td></tr><tr><td rowspan="4">最佳归并树</td><td colspan="3">利用哈夫曼树,构造出WPL最小的二叉树,使io次数最少</td></tr><tr><td colspan="3">对严格k叉树有 $n_0=(k-1)n_k+1$ <img src="images/p01_e3dba17d1e7cceca9f69fcb0dfb700c9fca3f77f8c8b6e7c834dcc4299083a70.jpg"/>若( $n_0-1$ )%(k-1)=0,则不需要添加虚段若( $n_0-1$ )%(k-1)=u≠0,则需再加k-u-1个虚段</td></tr><tr><td colspan="3">假设每个记录占一个磁盘块,则IO次数=2*WPL</td></tr><tr><td colspan="3">假设由置换-选择得到8个初始归并段,长度分别为9,12,18,3,17,2,6,24,现对其进行3路平衡归并<img src="images/p01_d7ff6f635da1de691b30053e3389682a131c7b3eb4a8b86c84541f9eae7b7ec4.jpg"/>1 $n_0=8,k=3$ ( $n_0-1$ )%(k-1)=7%2=1,需添加k-u-1=3-1-1=1个虚段<img src="images/p01_5078b99c01e637577bd3cdc6427c2ac5e3e81787d0660419ea083fd0fbe15389.jpg"/>2构造哈夫曼三叉树<img src="images/p01_71b0e122f2ea8de32b1a583262b48de3db682a261e57ed3a5801497178e6653e.jpg"/>2IO次数=2*WPL=2*[ (2+3)*3+(6+9+12+17+18)*2+24*1 ]</td></tr></table>

## BOK408-数据结构知识点速查手册

<table><tr><td rowspan="2">排序算法</td><td colspan="3">时间复杂度</td><td rowspan="2">空间复杂度</td><td rowspan="2">适用结构</td><td rowspan="2">稳定性</td><td colspan="4">与初始序列的关系</td></tr><tr><td>最好</td><td>平均</td><td>最坏</td><td>时间复杂度</td><td>排序趟数</td><td>元素移动次数</td><td>元素比较次数</td></tr><tr><td>插入</td><td>O(n)</td><td>O(n2)</td><td>O(n2)</td><td>O(1)</td><td>顺序/链式</td><td>稳定</td><td>有序则最低</td><td>n-1</td><td>有关</td><td>有关</td></tr><tr><td>希尔</td><td colspan="2">一般不超过O(n1.3)</td><td>O(n2)</td><td>O(1)</td><td>顺序</td><td>不稳定</td><td>倒序则最高</td><td>无关</td><td>有关</td><td>有关</td></tr><tr><td>冒泡</td><td>O(n)</td><td>O(n2)</td><td>O(n2)</td><td>O(1)</td><td>顺序/链式</td><td>稳定</td><td>有序则最低</td><td>有序则最少</td><td>有关</td><td>有关</td></tr><tr><td>快排</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(n2)</td><td>O(log2n)</td><td>顺序</td><td>不稳定</td><td>有序则最高</td><td>有序则最多</td><td>有关</td><td>有关</td></tr><tr><td>简单选择</td><td>O(n2)</td><td>O(n2)</td><td>O(n2)</td><td>O(1)</td><td>顺序/链式</td><td>不稳定</td><td>无关</td><td>n-1</td><td>有关</td><td>无关</td></tr><tr><td>堆</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(1)</td><td>顺序</td><td>不稳定</td><td>无关</td><td>n-1</td><td>有关</td><td>有关</td></tr><tr><td>归并</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(n)</td><td>顺序/链式</td><td>稳定</td><td>无关</td><td>[log2n]</td><td>无关</td><td>有关</td></tr><tr><td rowspan="2">基数</td><td>O(d(n+r))</td><td>O(d(n+r))</td><td>O(d(n+r))</td><td rowspan="2">O(r)</td><td rowspan="2">顺序/链式</td><td rowspan="2">稳定</td><td rowspan="2">无关</td><td rowspan="2">固定</td><td rowspan="2">无关</td><td rowspan="2">无关</td></tr><tr><td colspan="3">d趟分配n个关键字r个队列</td></tr></table>

<table><tr><td rowspan="4">每趟排序能够确定至少一个元素的最终位置</td><td>快速排序</td><td>每趟至少确定pivot元素的最终位置</td></tr><tr><td>冒泡排序</td><td>每趟确定当前最大元素的最终位置</td></tr><tr><td>堆排序</td><td>每趟确定当前最大/最小元素的最终位置</td></tr><tr><td>简单选择排序</td><td>每趟确定当前最小元素的最终位置</td></tr></table>

---

<!-- 分块 02: p105-166 -->

![](images/p02_c196a0b2adfd7e1792718e9a04be98f28d92271594d1b078c3a46e79f1bad700.jpg)

# BOK408-计算机组成原理知识点速查手册

编写

bilibili: @Beokayy\_

参考文献

计算机组成与系统结构-袁春风

BOK408-计算机组成原理知识点速查手册 1  
1 计算机系统概述 3  
1.1 冯莆依曼机 3  
1.2 计算机硬件 3  
1.3 计算机软件 4  
1.4 软硬件逻辑功能等价性 4  
1.5 计算机层次结构 4  
1.6 从源文件到可执行文件 5  
1.7 计算机性能指标 5  
1.8 计算机涉及的专业术语 6  
2 数据的表示与运算 6  
2.1 数据的表示 6  
2.2 定点数的运算 9  
2.3 浮点数 13  
2.4 边界对齐 15  
3 存储系统 16  
3.1 存储器概述 16  
3.2 主存储器 18  
3.3 主存储器与CPU的连接 22  
3.4 外部存储器 25  
3.5 cache 28  
3.6 虚拟存储器 33  
4 指令系统 37  
4.1 指令系统 37  
4.2 指令的寻址方式 39  
4.3 CISC和RISC的基本概念 40  
5 中央处理器 41  
5.1 CPU的功能和基本结构 41  
5.2 指令执行过程 42  
5.3 数据通路的功能和基本结构 44  
5.4 控制器的功能和工作原理 46  
5.5 异常和中断机制 48  
5.6 指令流水线 49  
5.7 多处理器的基本概念 54  
6 总线 56  
7 输入输出系统 58  
7.1 IO接口 58  
7.2 IO方式 59

## 1 计算机系统概述

## 1.1 冯诺依曼机

○采用存储程序的工作方式，将事先编制好的程序和原始数据送入主存后才能执行，一旦程序被启动执行，就无须操作人员的干预，计算机会自动逐条执行指令，直至程序结束

○计算机由运算器、控制器、存储器、输入设备和输出设备5个基本部件组成

○计算机内部以二进制形式表示指令和数据，形式上指令和数据没有区别，但计算机能够根据指令执行的不同阶段区分它们

## 1.2 计算机硬件

## 1. 存储器

○主存/内存：CPU能够直接访问，按地址存取

○辅存/外存：必须将信息调入主存才能被CPU访问

○存储器地址寄存器MAR:

○存放主存地址，经过译码后找到所选的存储单元

OMAR位数=地址线宽度

OMAR位数为n位 $\leftrightarrow$ 主存有 $2^{n}$ 个存储单元/编址单元

○存储器数据寄存器MDR:

○暂存要从主存读/写的信息

○MDR位数=数据线宽度

OMDR位数不一定等于存储字长。有时数据线宽度会设置和机器字长一致，这样可以充分利用计算机的性能。假设计算机的机器字长为32位，按字节编址，这种情况下存储字长（8位）<MDR位数（32位）>

○时序控制逻辑：产生时序信号

## 2. 中央处理器CPU

O运算器：

○算术逻辑单元ALU：用于进行算术和逻辑运算

○标志/状态字寄存器PSW：用于存放运算得到的标志信息和状态信息

○通用寄存器

○乘商寄存器

○累加寄存器

○操作数寄存器

○控制器：

○程序计数器PC:

○存放当前欲执行指令的地址

○取指后自增，PC=PC+“1”

○通常情况下MAR位数=PC位数，但PC位数可以进一步优化【见2016年真题18题】

○指令寄存器IR:

○存放当前执行的指令

OIR位数=指令字长

○控制单元CU：产生控制信号控制一条指令的执行

## 3. 输入和输出设备

○机械部分：外部设备本身

○电子部分：控制外部设备的I/O控制器或I/O适配器（也可以叫做I/O接口）

## 4. 总线

![](images/p02_6bf1a52c8b895f2d66607736cfb5f0848c31ade675270b11d735f6e2f35b00f8.jpg)  
○计算系统中传输信息的介质，用于在部件之间传输信息

## 1.3 计算机软件

## 1. 系统软件和应用软件

○系统软件：为有效地、安全地使用和管理计算机以及为开发和运行应用软件而提供的各种软件，介于计算机硬件与应用程序之间

○应用软件：用户为解决各类问题而编制的程序

## 2. 语言与翻译程序

○编译程序（编译器）：高级语言程序 $\rightarrow$ 汇编语言程序/高级语言程序 $\rightarrow$ 机器语言程序

○汇编程序（汇编器）：汇编语言程序 $\rightarrow$ 机器语言程序

○解释程序（解释器）：

○将源程序的语句按其执行顺序，逐条翻译并立即执行

○每条语句翻译完即刻执行，不生成目标代码文件

## 1.4 软硬件逻辑功能等价性

○对于某项功能来说，它既可以通过硬件实现，也可以通过软件实现，从用户的角度看，这两种实现方式在功能上是等效的，这种等价性称为软/硬件逻辑功能的等价性

## 1.5 计算机层次结构

## 1. 计算机系统的不同用户

○最终用户：

○使用应用程序完成特定任务的计算机用户

\- 最终用户只能感知到系统提供的简单的人机交互页面和安装在计算机中的相关应用程序
- 系统管理员：

○利用操作系统等软件提供的功能对系统进行配置、管理和维护

○系统管理员能感知到的是系统中部分硬件层面、系统管理层面以及相关的实用程序和人机交互页面
○应用程序员：

○使用高级编程语言编制应用程序的程序员

○ 应用程序员可以感知到计算机硬件、操作系统提供的应用编程接口、人机交互页面、实用程序、程序语言处理系统

○系统程序员：

○设计和开发系统软件的程序员

○熟悉计算机底层的相关硬件和系统结构、指令系统等，有时还要直接使用汇编语言等低级语言编写程序代码

## 2. 透明

○一个存在的事物或概念从某个角度看似乎不存在，即对实际存在的事物或概念感觉不到，就称为透明

## 1.6 从源文件到可执行文件

○预处理阶段：预处理器（opp）根据以字符#开头的命令，修改原始的C程序，得到另一个C程序，通常以.i作为文件扩展名

○编译阶段：编译器（cc或gcc）将文本文件hello.l翻译成文本文件hello.s，它包含一个汇编语言程序

○汇编阶段：汇编器（as）将hello.s翻译成机器语言指令，把这些指令打包成一种叫做可重定位目标程序的格式，并将结果保存在目标文件hello.o中

○链接阶段：

○hello程序调用了printf函数，printf函数存在于一个名为printf.o的单独的一个预编译好了的目标文件中，而这个文件必须以某种方式合并到我们的hello.o程序中，链接器（Id）就负责处理这种合并

○结果得到hello文件，它是一个可执行目标文件，存放在磁盘上，在运行时被加载到内存中

## 1.7 计算机性能指标

○吞吐率：单位时间内完成的工作量

○时钟周期：CPU产生的用于同步的时钟定时信号，也就是CPU的主脉冲信号，其宽度称为时钟周期

○时钟频率/主频：CPU中的主脉冲信号的时钟频率，是CPU时钟周期的倒数

○CPI (Cycles Per Instruction)：执行一条指令所需的时钟周期数

○某程序平均CPI = (指令A的条数 \* 指令A的CPI + 指令B的条数 \* 指令B的CPI + ...) / 指令有多少种不同类型

○某程序平均CPI = 指令A的占比 \* 指令A的CPI + 指令B的占比 \* 指令B的CPI + ...

OIPS (Instructions Per Second)：每秒钟执行多少条指令，IPS=主频/CPI

○CPU执行时间：

○程序所含时钟周期数 /时钟频率

○程序所含时钟周期数 \*时钟周期

○CPI \*程序总指令条数 \*时钟周期

○MIPS (Million Instructions Per Second)：每秒钟执行多少百万条指令

○FLOPS (Floating-point Operations Per Second)：每秒钟执行多少次浮点运算

○MFLOPS: 每秒执行多少 $10^{6}$ 次浮点运算

○GFLOPS：每秒执行多少 $10^{9}$ 次浮点运算

○TFLOPS: 每秒执行多少 $10^{12}$ 次浮点运算

OPFLOPS: 每秒执行多少 $10^{16}$ 次浮点运算

○EFLOPS: 每秒执行多少 $10^{18}$ 次浮点运算

○ZFLOPS: 每秒执行多少 $10^{21}$ 次浮点运算

○口诀：美国突破二战

## 1.8 计算机涉及的专业术语

○系列机：具有基本相同的体系结构，使用相同基本指令系统的多个不同型号的计算机组成的一个产品系列

○兼容：指软件或硬件的通用性，即运行在某个型号的计算机系统中的软/硬件也能应用于另一个型号的计算机系统时，称这两台计算机在硬件或软件上存在兼容性。

○固件：将程序固化在ROM中组成的部件，固件是一种有软件特性的硬件，执行速度优于软件，灵活性优于硬件

## 2 数据的表示与运算

## 2.1 数据的表示

## 1. 进制转换

○二进制->十进制：

$$
\text {   例   } \quad 0 0 1 1 0 1 1 1 = 1 * 2 ^ {5} + 1 * 2 ^ {4} + 1 * 2 ^ {2} + 1 * 2 ^ {1} + 1 * 2 ^ {0} = 5 5
$$

○十进制->二进制：

$$
\text {   例   } \quad 9 7 = 1 * 2 ^ {6} + 1 * 2 ^ {5} + 1 * 2 ^ {0} = 1 1 0 0 0 0 1
$$

○二进制->十六进制：

$$
\text {   【例】   } 1 1 1 1 0 0 1 0 1 0 1 1 0 1 1 0 1 1 0 0 1 1 = 0 0 1 1 1 1 0 0 1 0 1 0 1 1 0 1 1 0 1 1 0 0 1 1 = 0 x 3 C A D B 3
$$

○十六进制->二进制：

○ 【例】0x173A4C = 0001 0111 0011 1010 0100 1100

○十六进制->十进制：

$$
\text {   例   } \quad 0 \times 7 \mathrm{AF} = 7 * 1 6 ^ {2} + 1 0 * 1 6 ^ {1} + 1 5 * 1 6 ^ {0} = 1 9 6 7
$$

○十进制->十六进制：

$$
\text {   例   } \quad 3 1 4 1 5 6 = 4 * 1 6 ^ {4} + 1 2 * 1 6 ^ {3} + 1 1 * 1 6 ^ {2} + 2 * 1 6 ^ {1} + 1 2 * 1 6 ^ {0} = 0 x 4 C B 2 C
$$

○凑权值难度较大，一般选择二进制作为媒介进行转换

## 2. 机器数与真值

○机器数：机器中真值的表示形式，常用二进制或十六进制表示，是否带符号和编码方式决定了一个机器数对应的真值

○真值：机器数按照是否带符号和编码方式翻译出真值，一般情况下默认使用十进制表示真值

○【例】对于机器数1000:

○如果是带符号数+补码，则真值为-8

○如果是无符号数，则真值为8

○【例】对于真值15:

○如果是带符号数+补码，则机器数为1 0001

○如果是无符号数，则机器数为1111

## 3. 带符号数整数的表示（408范围内一般不讨论小数）

①编码表示

○原码：

○最高位表示符号，0为正，1为负；其余位表示真值的绝对值

○真值0有两种表示，即 $[+0]_{原}=00\ldots00$ 和 $[-0]_{原}=10\ldots00$

○反码:

○反码仅作为原码和补码之间的媒介

○补码：

○计算机中所有的带符号数都以补码形式存储（用移码表示浮点数的阶码时除外），即任何带符号机器数（此处不讨论组成复杂的浮点数）都要看作补码来转真值

○特别规定，n位补码 $[x]_{\text{补}} = 10 \dots 00 = -2^{n-1}$ ，所以真值0的表示唯一， $[0]_{\text{补}} = 00 \dots 00$ ，且n位的补码可以比n位的原码多表示一个数值“ $-2^{n-1}$ ”

$\bigcirc [x]_{\text{补}} + [y]_{\text{补}} = [x + y]_{\text{补}}, [x]_{\text{补}} - [y]_{\text{补}} = [x]_{\text{补}} + [-y]_{\text{补}}$ ，即补码可以实现加减运算的统一，将减法转换为加法运算

○在真值的基础上加上一个常数偏置值（通常，n位移码的偏置值为 $2^{n-1}$ ），相当于把 $[-2^{n-1}, 2^{n-1}-1]$ 这个范围的数字全部偏移到了大于0的范围，即 $[0, 2^{n}-1]$

○移码常用来表示浮点数的阶码，只能用来表示整数

○真值0的表示唯一，为10...00（偏置值为 $2^{n-1}$ 时）

○移码的意义就是将原本有正有负的真值全部偏移到了数轴上0的右侧，从而便于比较大小，移码越大真值就越大
○一个常见的疑问：单精度浮点数的阶码为8，然后阶码是用移码来表示的，一般情况下移码的偏置值在机器字长=8时为 $2^{7}=128$ ，但这里提到IEEE的偏置值为 $2^{7}-1=127$ ，而移码本质是真值+偏置值，真值的范围是-128到127，偏置值为128的移码范围就是0～255，我的问题就是这里IEEE规定偏置值是127，那移码的范围不应该是\~254吗？

答：你逻辑搞反了，这个地方不能从真值推移码，而是反过来，移码的意义是把一个范围内的数偏移到于0的范围去，或者说移码的意义是把带符号整数转换为全为正的无符号数形式，所以我那个技巧视频

（该视频可在B站主页获取）才会一直强调移码本身你可以当无符号数翻译再减去偏置值求真值，所以也就是说，你就是想要移码取值一定在0的右边，你才会引入移码，所以当你偏置值取127的时候，你为了找到这个目的，真值的取值范围应该配合变成-127到+128

②表示范围

<table><tr><td></td><td>真值的表示范围(n位)</td></tr><tr><td>原码</td><td> $[-(2^{n-1}-1), 2^{n-1}-1]$ </td></tr><tr><td>反码</td><td>一般不讨论</td></tr><tr><td>补码</td><td rowspan="2"> $[-2^{n-1}, 2^{n-1}-1]$ </td></tr><tr><td>移码</td></tr></table>

③编码转换

○原码<->补码:

○正数：原码和补码一致

○负数：符号位不变，其余位取反，末位+1

○补码<-->移码:

○符号位取反

○原码<-->反码:

○正数：原码和反码一致

○负数：符号位不变，其余位取反

④编码转真值

○原码<->真值:

○符号位直接翻译成+或-，其余位按照权值求和

○【例】对于原码1010，真值为 $-010 = -2^{1} = -2$

○补码<->真值:

○方法1：先将补码转换成原码，再翻译成真值

○方法2：（图上的字是我写的，不是发了你一本二手书）

原理：补码编码的定义

$$
\vec {x} = \left[ x _ {w - 1}, x _ {w - 2}, \dots , x _ {0} \right]
$$

$$
B 2 T _ {w} (\vec {x}) \doteq - \underline {{{x _ {w - 1} 2 ^ {w - 1}}}} + \sum_ {s = 0} ^ {u - 2} x _ {t} 2 ^ {s}\tag{2.3}
$$

最高有效位 $x_{w-1}$ 也称为符号位，它的“权重”为 $-2^{w-1}$ ，是无符号表示中权重的负数。符号位被设置为 1 时，表示值为负，而当设置为 0 时，值为非负。这里来看一个示例，图 2-13 展示的是下面几种情况下 $B2T$ 给出的从位向量到整数的映射。

$$
B 2 T _ {0} ([ 0 0 0 1 ]) = - 0 \cdot 2 ^ {3} + 0 \cdot 2 ^ {2} + 0 \cdot 2 ^ {1} + 1 \cdot 2 ^ {0} = 0 + 0 + 0 + 1 = 1
$$

$$
B 2 T _ {4} ([ 0 1 0 1 ]) = - 0 \cdot 2 ^ {3} + 1 \cdot 2 ^ {2} + 0 \cdot 2 ^ {1} + 1 \cdot 2 ^ {0} = \quad 0 + 4 + 0 + 1 = \quad 5\tag{2.4}
$$

$$
B 2 T _ {q} ([ 1 0 1 1 ]) = - 1 \cdot 2 ^ {3} + 0 \cdot 2 ^ {2} + 1 \cdot 2 ^ {1} + 1 \cdot 2 ^ {0} = - 8 + 0 + 2 + 1 = - 5
$$

$$
B 2 T _ {4} ([ 1 1 1 1 ]) = - 1 \cdot 2 ^ {3} + 1 \cdot 2 ^ {2} + 1 \cdot 2 ^ {1} + 1 \cdot 2 ^ {0} = - 8 + 4 + 2 + 1 = - 1
$$

○配合方法2使用的化简原则：补码高位连续的1可视为符号扩展进行化简，真值不变

○【例】对于补码111111101，可化简为101，真值为 $-2^{2} + 2^{0} = -3$

○移码<->真值：

○方法1：先将移码转换成补码，再翻译成真值

○方法2：代入定义式进行计算， $[x]_{\text{真值}} + \text{偏置值} = [x]_{\text{IS}}$ ，通常，n位移码的偏置值为 $2^{n - 1}$

## 4. 无符号数的表示（408范围内一般不讨论小数）

○计算机中的地址常用无符号数表示

○用权值理解无符号数：

原理：充符号数编码的定义

对向量 $\vec{x}=\left[x_{0\quad1}\quad x_{n\quad2}\quad\cdots\quad f_{0}\right]$

$$
B 2 U _ {o} (\dot {x}) \doteq \sum_ {i = 0} ^ {o - 1} x _ {i} 2 ^ {\prime}\tag{2. I}
$$

在这个等式中，符号“=”表示左边被定义为等于右边。函数 $B2U_{0}$ 将一个长度为w的0、1串映射到非负整数。举一个示例，图2-11展示的是下面几种情况下B2U给出的从位向量到整数的映射：

$$
B 2 U _ {4} ([ 0 0 0 1 ]) = 0 \cdot 2 ^ {2} + 0 \cdot 2 ^ {2} + 0 \cdot 2 ^ {1} + 1 \cdot 2 ^ {0} = 0 + 0 + 0 + 1 = 1
$$

$$
B 2 U _ {n} ([ 0 1 0 1 ]) = 0 \cdot 2 ^ {3} + 1 \cdot 2 ^ {2} + 0 \cdot 2 ^ {1} + 1 \cdot 2 ^ {0} = 0 + 4 + 0 + 1 = 5
$$

$$
B 2 U _ {4} ([ 1 0 1 1 ]) = 1 \cdot 2 ^ {3} + 0 \cdot 2 ^ {2} + 1 \cdot 2 ^ {1} + 1 \cdot 2 ^ {0} = 8 + 0 + 2 + 1 = 1 1\tag{2.2}
$$

$$
B 2 U _ {4} ([ 1 1 1 1 ]) = 1 \cdot 2 ^ {3} + 1 \cdot 2 ^ {2} + 1 \cdot 2 ^ {1} + 1 \cdot 2 ^ {0} = 8 + 4 + 2 + 1 = 1 5
$$

## 5. 数据的宽度和存储方式

○常见的数据类型（64位机器：

○char: 1B, 8bit

○short: 2B, 16bit

○int: 4B, 32bit

○float: 4B, 32bit

○double: 8B, 64bit

○存储方式：

○大端：和人类阅读顺序一致，数据低位放在高地址，数据高位放在低地址

○【例】按字节编址，将12345678H放在从0800H开始的四个单元中：

<table><tr><td>地址</td><td>0800H</td><td>0801H</td><td>0802H</td><td>0803H</td></tr><tr><td>数据</td><td>12H</td><td>34H</td><td>56H</td><td>78H</td></tr></table>

![](images/p02_b72dd8721ddc0eba98c54643b55d75be5d12d249242a259b5e115af55704288e.jpg)

○小端：和人类阅读顺序一致，数据低位放在高地址，数据高位放在低地址

○【例】按字节编址, 将12345678H放在从0800H开始的四个单元中:

<table><tr><td>地址</td><td>0800H</td><td>0801H</td><td>0802H</td><td>0803H</td></tr><tr><td>数据</td><td>78H</td><td>56H</td><td>34H</td><td>12H</td></tr></table>

## 6. 零扩展与符号扩展

○零扩展：无符号数高位补0

○符号扩展：

○正数：最高位保持符号位不变，扩展位都用0进行填充

○负数：最高位保持符号位不变，扩展位都用1进行填充

## 2.2 定点数的运算

## 1. 移位

O左移 $(x <   <   k)$ ：

○直接丢弃高k位（包括符号位也一并丢弃），并在右端补k个0

○如果移位前后符号位不同，则发生溢出

○左移1位，相当于乘2

O右移 $(x >> k)$

○机器支持两种形式的右移：

○逻辑右移（多用于无符号数）：在右端补k个0

○算数右移（多用于带符号数）：在左端补k个最高有效位的值

○右移1位，相当于除2

## 2. 定点数的加减法（补码加减法）

①运算规则

$\bigcirc[A+B]_{补}=[A]_{补}+[B]_{补},\quad[A-B]_{补}=[A]_{补}+[-B]_{补}$

$\bigcirc [X]_{\text {补}} \rightarrow [-X]_{\text {补}}$ : 所有位取反, 末位+1

○符号位与数值位一起参与运算，结果的符号位在运算中直接得出

○最终运算结果的高位丢弃（不算作溢出）

○无符号数同样可以使用补码加减规则进行运算，只要将结果按照无符号数进行解释即可

○ 【例】x=1000 (8)，y=0101 (5)，x-y=1000-0101=1000+1011= (1) 0011=3

②补码加减运算电路

![](images/p02_025a7c7f112c9d5c9b11018e3baf76ec07005b1d8363378e590f2ff956fc52d5.jpg)

○该电路可实现补码的加减运算，只需要控制Sub端输入的信号，即可实现加减法的切换

○加法: $\mathrm{{Sub}} = \mathrm{{Cin}} = 0$

○减法: $\mathrm{{Sub}} = \mathrm{{Cin}} = 1$

○该电路可同时实现带符号数和无符号数的加减运算

○对于带符号数x和y：图中的X和Y分别是x和y的补码表示

○对于无符号数x和y：图中的X和Y分别是x和y的二进制表示

○可通过加法器的标志信息来区分带符号整数运算结果和无符号整数运算结果：

○零标志ZF：ZF为1代表运算结果为0，对于无符号数/带符号数都有意义

○溢出标志OF:

○OF为1代表带符号整数运算时发生溢出，对于无符号数没有意义

$$
\bigcirc O F = C n \oplus C n - 1
$$

○符号标志SF：表示结果的符号，对于无符号数没有意义

○进/借位标志CF:

○表示无符号整数运算时的进位/借位，判断是否发生溢出，对于带符号数没有意义

○做加法时，CF为1表示有进位，结果溢出

○做减法时，CF为1表示有借位，不够减，结果异常

$$
\bigcirc C F = \text { Sub } \oplus \text { Cout } = \text { Cin } \oplus \text { Cout }
$$

## 3. 溢出判别

○仅当以下四种情况才会发生溢出：

○正数+正数=负数

○负数+负数=正数

○正数-负数=负数

○负数-正数=正数

○采用一位符号位：

○设A的符号为As，B的符号为Bs，运算结果的符号为Ss，则逻辑溢出表达式为

$$
V = A _ {S} B _ {S} \overline {{S _ {s}}} + \overline {{A _ {s}}} \overline {{B _ {s}}} S _ {s}
$$

○若V=0，表示无溢出；若V=1，表示有溢出

○采用双符号位：

○设置两个符号位 $S_{s1}$ 和 $S_{s2}$ ，最高位的 $S_{s1}$ 代表真正的符号

○若 $S_{s1}S_{s2}=00$ ：代表结果为正数，无溢出

○若 $S_{s1}S_{s2}=01$ ：代表结果正溢出

○若 $S_{s1}S_{s2}=10$ ：代表结果负溢出

○若 $S_{s1}S_{s2}=11$ ：代表结果为负数，无溢出

○根据数据位的进位情况判断溢出：

○若符号位的进位 $C_{s}$ 与最高数位的进位 $C_{1}$ 相同，则说明没有溢出，否则发生溢出

## 4. 乘法

①原码一位乘法

![](images/p02_bb10aee7c35126beeca76972d1646bb5f28de0e44d51935e9fdd97268e9ea75e.jpg)

○设 $[x]_{原}=X_{s}.X_{1}X_{2}.....X_{n},\quad[y]_{原}=Y_{s}.Y_{1}Y_{2}.....Y_{n}$

○乘积的符号由两个数的符号位异或而成

○被乘数和乘数均取绝对值参与运算，看作无符号数

○乘数的最低位为 $Y_{n}$ ，若 $Y_{n}=1$ ，则部分积加上被乘数 $|X|$ ，然后逻辑右移一位；若 $Y_{n}=0$ ，则部分积加上0，然后逻辑右移一位

○重复n次（机器字长为 $n+1$ ）后得出结果

②补码一位乘法（Booth）

![](images/p02_d21aa84582c9741710ca6d9901cde8616d6666923f04ebaf7321ec0de0a71d58.jpg)

O设 $[x]_{\text{补}} = X_s, X_1X_2\dots\dots X_n,\quad [y]_{\text{补}} = Y_s, Y_1Y_2\dots\dots Y_n$

○符号位参与运算，且运算中的数均以补码表示

○被乘数取双符号位，乘数取单符号位

○乘数末位增设附加位，初值为0

○根据最低位和次低位的取值来确定操作，其中右移为算数右移

<table><tr><td>次低位</td><td>最低位</td><td>操作</td></tr><tr><td>0</td><td>0</td><td>部分积加0,部分积右移一位</td></tr><tr><td>0</td><td>1</td><td>部分积加[x]补,右移一位</td></tr><tr><td>1</td><td>0</td><td>部分积加[-x]补,右移一位</td></tr><tr><td>1</td><td>1</td><td>部分积加0,部分积右移一位</td></tr></table>

○重复n+1次（机器字长为 $n+1$ ）后得出结果，注意第 $n+1$ 次不再右移，故共进行 $n+1$ 次累加和n次右移

## 5. 除法

![](images/p02_4641a7addeb593415d459345f5f90488da9b9608433912fc084f4637cfb07ac5.jpg)

①原码除法运算-不恢复余数法

○设被除数 $[x]_{\text{原}} = X_s. X_1 X_2 \ldots \ldots X_n, [y]_{\text{原}} = Y_s. Y_1 Y_2 \ldots \ldots Y_n$

○商的符号由两个数的符号位异或而成

○先用被除数减去除数，当余数为正时，商上1，余数和商左移一位，再减去除数；当余数为负时，商上0，余数和商左移一位，再加上除数

○当第 $n+1$ 步（机器字长为 $n+1$ ）余数为负时，需加上 $|y|$ 得到正确的余数（正确的余数和被除数同号）

## ②补码除法运算-加减交替法

○设被除数 $[x]_{\text{补}} = X_s, X_1X_2\dots\dots X_n,\quad [y]_{\text{补}} = Y_s, Y_1Y_2\dots\dots Y_n$

○符号位参与运算，除数与被除数均用补码表示，商和余数也用补码表示

○被除数和余数采用双符号位，商采用单符号位

○若被除数和除数同号，则被除数减去除数；若被除数与除数异号，则被除数加上除数

○若余数与除数同号，则商上1，余数和商左移一位，余数减去除数；若余数与除数异号，则商上0，余数和商左移一位，余数加上除数

○重复执行上一步操作n次（机器字长为 $n+1$ ）

○一般情况下，商的末位恒置1

## 2.3 浮点数

## 1. 浮点数的表示格式

$$
N = (- 1) ^ {S} \times M \times R ^ {E}
$$

○数符S：0表示正数，1表示负数，用来决定浮点数的符号

○尾数M：一个二进制定点小数，一般用定点原码小数表示

○阶码E：一个二进制定点整数，用移码表示

○基数R：隐含，一般可为2，4，16等

## 2. 浮点数的规格化

○规格化：指通过调整一个非规格化浮点数的尾数和阶码的大小，使非零的浮点数在尾数的最高数位上保证是一个有效值

○若基数是2，规格化数的形式应为±0.1bb...bx2E；若基数是2n，规格化数的尾数部分最高n位不全为0

○规格化操作：

○左规：

○当尾数的最高数位不是有效位，需要进行左规

○对于基数为2的情况，左规时，尾数每左移1位，阶码减1（若基数为 $2^{n}$ ，尾数左移n位，阶码减1）

○左规可能要进行多次

○右规：

○当尾数的有效位进到小数点前面时，需要进行右规

○对于基数为2的情况，将尾数右移1位，阶码加1（若基数为 $2^{n}$ ，尾数右移n位，阶码加1）

○右规只需要进行一次

○规格化尾数：

○原码表示尾数：

○正数为0.1……的形式，最大值为0.11……1，最小值为0.10……0

○负数为1.1……的形式，最大值为1.10……0，最小值为1.11……1

○补码表示尾数：

○正数为0.1……的形式，最大值为0.11……1，最小值为0.10……0

○负数为1.0……的形式，最大值为1.01……1，最小值为1.00……0

○这里提到的规格化和IEEE754的规格化不同

## 3. 浮点数的加减运算

## ①对阶

○通过尾数移位使操作数的小数点位置对齐，从而表现出阶码相等

○先求阶差，小阶向大阶对齐，将阶码小的尾数右移，每移1位阶码加1，直到两个数的阶码相同为止

○尾数右移时，可能会舍弃掉有效位产生误差，影响精度

## 对尾数求和

○将对阶后的尾数按定点数加减运算规则进行运算

③规格化

○注意题目此时要求的浮点数标准（决定了不同的规格化标准），IEEE754规格化尾数的形式为±1.x……x

○上一步的尾数求和结束后可能会得到不符合规格化的结果，此时要进行尾数左规或右规进行调整：

○右规：

○当结果为±1x.x……x时，需要进行右规

○尾数右移1位，阶码加1

○最后一位移出时，需要考虑舍入

○左规：

○当结果为±0.0……01x……x时，需要进行左规

○尾数每左移1位，阶码减1，直到尾数的最高数位上是一个有效值

## ④舍入

○为了保证运算精度，一般会采取不同的舍入策略

○0舍1入：

○尾数右移时，被移出的最高数位数值为0，则舍去

○尾数右移时，被移出的最高数位数值为1，则在尾数末位+1

○就近舍入：舍入为最近的可表示数

○当运算结果是两个可表示数的非中间值时：0舍1入

○当运算结果是两个可表示数的中间值时：IEEE754规定强迫结果为偶数，若结果的LSB为1，则末位+1；若LSB为0，则直接截取

○朝+∞方向舍入：总是取右边最近的可表示数

○朝-∞方向舍入：总是取左边最近的可表示数

○朝0方向舍入：直接截取所需位数，丢弃后面所有位

⑤溢出判断

○尾数溢出时可以通过右规进行调整，所以尾数溢出时结果不一定溢出

○只要涉及到右规/左规的操作，都可能导致阶增大/减小，从而使指数发生上溢/下溢，此时判定浮点数发生溢出，产生异常/按机器零处理

○浮点数的溢出并不是以尾数溢出来判断的，而是通过指数溢出来判断的

## 4. IEEE754

<table><tr><td>0</td><td>1</td><td>8</td><td>9</td><td>31</td></tr><tr><td>数符</td><td>阶码</td><td colspan="3">尾数</td></tr></table>

<table><tr><td>数符</td><td>阶码</td><td>尾数</td></tr></table>

<table><tr><td>类型</td><td>数符</td><td>阶码</td><td>尾数数值</td><td>总位数</td><td>偏置值</td></tr><tr><td>短浮点数</td><td>1</td><td>8</td><td>23</td><td>32</td><td>127</td></tr><tr><td>长浮点数</td><td>1</td><td>11</td><td>52</td><td>64</td><td>1023</td></tr><tr><td>临时浮点数</td><td>1</td><td>15</td><td>64</td><td>80</td><td>16383</td></tr></table>

## ○表示格式:

○IEEE754标准的浮点数尾数采取隐藏位策略的原码表示

○IEEE754的阶码使用移码表示，且与普通移码不同的是，IEEE754要求移码的偏置值为 $2^{(n - 1)} - 1$ （机器字长为n），以短浮点数float为例，偏置值为127；对于长浮点数，偏置值为1023

○IEEE754标准中，规格化的短浮点数的真值为 $(-1)^{\mathrm{S}} \times 1.\mathrm{M} \times 2^{(\mathrm{E}-127)}$ ，规格化长浮点数的真值为 $(-1)^{\mathrm{S}} \times 1.\mathrm{M} \times 2^{(\mathrm{E}-1023)}$

○短浮点数E的取值为1～254，M为23位，共32位；长浮点数E的取值为1～2046，M位52位，共64位
○规格化：

○对于规格化的IEEE754浮点数，数值的最高位总是1

○为了能使尾数多表示一位有效位，这个1将被隐藏，称为隐藏位，所以23位尾数实际上表示了24位有效数字

## ○特殊规定：

<table><tr><td>值的类型</td><td>符号</td><td>阶码</td><td>尾数</td><td>值</td></tr><tr><td>正零</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>负零</td><td>1</td><td>0</td><td>0</td><td>0</td></tr><tr><td>正无穷大</td><td>0</td><td>255/2047</td><td>0</td><td> $\infty$ </td></tr><tr><td>负无穷大</td><td>1</td><td>255/2047</td><td>0</td><td> $-\infty$ </td></tr><tr><td>无定义数</td><td>-</td><td>255/2047</td><td>≠0</td><td>NaN(Not a Number)</td></tr><tr><td>非规格化数</td><td>-</td><td>0</td><td>f</td><td> $2^{-126} \times 0.f$  $2^{-1022} \times 0.f$ </td></tr></table>

## 5. C语言中的浮点数类型

O(float)(int): int转换为float

○float能表示的范围大于int，不会发生溢出

○int类型为32位，而float的尾数加上隐藏位只有24位，可能影响精度

O(double)(int/float): int/float转换为double

○double能表示的范围大于int或float，不会发生溢出

○double类型的有效数位大于int或float，不会对精度产生影响

O(float)(double): double转换为float

○float能表示的范围小于double，可能发生溢出

○float的尾数比double位数少，可能影响精度

O(int)(float/double): float/double转换为int

○int能表示的范围小于float或double，可能发生溢出

$\bigcirc$ int是整数类型，没有小数部分，故数据会向0方向截断，仅保留整数部分，可能影响精度

## 2.4 边界对齐

OK字节大小的数据的起始地址必须是K的整数倍

○默认一次访存读写一个机器字长，所以分析边界对其问题时一般把一个机器字长的地址单位画在同一行

## 3 存储系统

## 3.1 存储器概述

## 1. 存储器的分类

①按层次分类

○主存储器（主存、内存）：

○用来存放计算机运行期间所需的程序和数据，CPU可以直接随机地对其进行访问，也可以和Cache或外存交换数据

○容量小、存取速度较快、单位价格高

○辅助存储器（辅存、外存）：

○用来存放当前暂时不用的程序和数据，以及一些需要永久性保存的信息。外存的内容需要调入主存后才能被CPU访问

○容量大、存取速度较慢、单位价格低

○高速缓冲存储器（cache）：

○位于主存和CPU之间，用来存放当前CPU经常使用的指令和数据，以便CPU能高速地访问它们

○现代计算机一般将Cache制作到CPU中

○容量小、价格高

## ②按存取方式分类

○随机存储器（RAM）：

○随机存取，存取时间与物理位置无关

○主存/cache使用这种存储器

○易失性

○只读存储器（ROM）：

○只能随机读出，不可写入（但随着半导体技术的发展，后续出现了PROM、EPROM、EEPROM、Flash等类型，使得ROM逐渐具备了写入和擦除功能）

○可与RAM共同作为主存的一部分，统一构成主存的地址域

○非易失性

○U盘是Flash存储器，即U盘是一种ROM存储器

<table><tr><td>类别</td><td>掩模式只读存储器
MROM</td><td>一次可编程只读存储器
PROM</td><td>可擦除可编程只读存储器
EPROM</td><td>Flash存储器</td><td>固态硬盘
SSD</td></tr><tr><td>能否写入</td><td>只有制造厂可写入</td><td>允许用户写入</td><td>可写入</td><td>可写入</td><td>可写入</td></tr><tr><td>能否擦除</td><td>一旦写入就无法改变</td><td>一旦写入就无法改变</td><td>可改写但次数有限</td><td>可擦除</td><td>可擦除</td></tr></table>

○串行访问存储器：

○需按其物理位置的先后顺序寻址

○包括顺序存取存储器（如磁带）与直接存取存储器（如磁盘、光盘）

○前者只能按照某种顺序存取，后者存取信息时通常先寻找整个存储器中的某个小区域，再在小区域内顺序查找

## 2. 易失性与破坏性

①易失性与非易失性

○易失性存储器：

○断电后存储信息即消失的存储器

○如RAM

○非易失性存储器：

○断电后信息仍然保持的存储器

○如ROM、磁表面存储器、光存储器

②破坏性读出

○破坏性读出：

○存储单元中所存储的信息被读出后，原存储信息被破坏

○如DRAM

○具有破坏性读出性能的存储器，每次读出操作后，必须紧接着一个再生的操作，以便恢复被破坏的信息

## 3. 多级层次的存储系统

![](images/p02_9e9ea19f6ce4723004182f6495c5083cf2b8c6fccdcda32ada7c8bfc11cfec72.jpg)  
速度最慢容量最大价格最低

![](images/p02_8b48f4e375e1edccf3508247e7c0cf8dcb11f59f8ef4f24e4fb65231fe23deaf.jpg)

○主存和Cache之间的数据调动是硬件自动完成的，对所有程序员均透明

○主存和辅存之间的数据调动则是由硬件和OS共同完成的，对应用程序员透明

○数据一般只在相邻两层之间复制传送，传送的单位是一个定长块，因此需要确定定长块的大小，并且在相邻两层之间建立块映射关系

## 4. 存储周期与存取时间

○存取时间：存储周期中真正用于存取数据的时间，即从启动一次存储器操作到完成该操作所经历的时间

○存储周期（存取周期）：存储器进行一次完整的存取操作所需的全部时间

○恢复时间：通常在存取操作后，需要一段恢复内部状态的时间

○存储周期=存取时间+恢复时间，但在考试计算时一般不考虑恢复时间，而是简单认为存储周期=存取时间，不做区分（具体请以题目描述为准）

## 3.2 主存储器

![](images/p02_4b8303e3364ef8716cdfe80abfc81cb468f97a430a219add38ad45ae7bc536f2.jpg)

## 1. RAM

①SRAM（静态随机存储器）

![](images/p02_fcd33c21c99fb32998af357ef2a57822fd7dc8439b420d413f00c70a60e1b08d.jpg)

○存储元用双稳态触发器（六晶体管MOS）来记忆信息，是非破坏性读出

○存取速度快，集成度低，价格昂贵

○一般用于Cache

○SRAM芯片构成：

○存储体（存储矩阵）：存储单元的集合，4096个存储单元被排成64x64的存储阵列，称为位平面，这样的8个位平面构成4096字节的存储体，由X选择线（行选择线）和Y选择线（列选择线）来选择所需单元，不同位平面的相同行、列上的位被同时读出或写入

○地址译码器：用来将地址转换为译码输出线上的高电平，以便驱动相应的读写电路

○I/O控制电路：用以控制被选中的单元的读出或写入，具有放大信息的作用

○片选控制信号：单个芯片容量太小，往往满足不了计算机对存储容量的要求，因此需要将一定数量的芯片按照特定方式连接成一个完整的存储器，在访问某个字时，必须选中该字所在芯片，而其他芯片不被选中

○读/写控制信号：根据CPU给出的是读命令还是写命令，控制被选中的存储单元进行读/写

## ②DRAM（动态随机存储器）

○利用存储元电路中栅极电容上的电荷来存储信息，破坏性读出

○容易集成，价位低，容量大

○存取速度慢，适用于大容量的主存系统

ODRAM每隔一段时间必须刷新，刷新是一个内部的自动操作，不需要外部提供地址信息：

○集中刷新：

○在整个刷新间隔内，前一段时间用于正常的读写操作，而在后一段时间停止读写操作，集中逐行进行刷新

○刷新操作同时对所有芯片进行，所以刷新期间整个存储器都不能正常读写，存在死区

○分散刷新：

○将一个存储周期分为两段，前一段时间用于正常读写操作，后一段时间用于刷新操作

○不存在死区，但每个存储周期的时间被拉长

## ○异步刷新：

○将一个刷新周期（上次对整个存储器刷新结束作为开始点，到下次对整个存储器全部刷新一遍为止的时间间隔）分配给所有行，使得在一个刷新周期内每一行都至少被刷新一次，且仅被刷新一次

○若刷新周期为64ms，则相邻两行之间的刷新间隔就是64ms/行数

○存在死区

![](images/p02_14076bc4d4ae3dd93d695a6144a6cdfb2a48ff9f14ff016bb265a49948d52844.jpg)

## ODRAM芯片构成：

○DRAM采用地址引脚复用技术，行地址和列地址通过相同的引脚分先后两次输入，这样地址引脚数可减少一半，若一个DRAM芯片的存储阵列是r行c列，为提高DRAM芯片的性价比，通常设置r和c满足 $r \leqslant c$ 且 $|r-c|$ 最小

○在行选通信号RAS和列选通信号CAS的控制下，分时传送行、列地址

○ $\overline{WE}$ 为读写控制引脚，低电平时为写操作

○OE为输出使能驱动引脚，低电平有效，高电平时断开输出

○刷新计数器的位数和行地址位数一致，一次刷新相当于对一行数据进行一次读操作，每次读后需再生

<table><tr><td></td><td>SRAM</td><td>DRAM</td></tr><tr><td>存储信息</td><td>触发器</td><td>电容</td></tr><tr><td>破坏性读出</td><td>非</td><td>是</td></tr><tr><td>需要刷新</td><td>否</td><td>是</td></tr><tr><td>送行列地址</td><td>同时送</td><td>分两次送</td></tr><tr><td>运行速度</td><td>快</td><td>慢</td></tr><tr><td>集成度</td><td>低</td><td>高</td></tr><tr><td>存储成本</td><td>高</td><td>低</td></tr><tr><td>主要用途</td><td>cache</td><td>主存</td></tr></table>

## ③SDRAM（同步DRAM）

○传统DRAM和CPU之间采用异步方式交换数据，即CPU发出地址和控制信号后，经过一段延迟时间，数据才读出或写入。在这段时间内，CPU不断采样DRAM的完成信号，在没有完成之前，CPU插入等待状态而不能做其他工作

○SDRAM芯片和CPU之间采用同步方式交换数据，它将CPU或其他主设备发出的地址和控制信号锁存起来，经过确定的几个时钟周期后给出响应，因此主设备在这段时间可以安全地进行其他操作

○SDRAM的每一步操作都在系统时钟的控制下进行，支持突发传送，只要第一次存取时给出首地址，以后按地址顺序读写即可，而不再需要地址建立时间和行、列预充电时间，就能快速连续地从行缓冲器（用来缓存指定行中每一行的数据，通常用SRAM实现）中输出一连串数据

## 2. 主存储器的结构

○存储单元：由一个个存储0或1的记忆单元构成的存储阵列，一个存储单元存储的位数就是存储字长

○编址单位：具有相同地址的记忆单元组成的一个单位，可以是一个字节（按字节编址）、一个字（按机器字长编址）等
○指令执行过程中需要访问主存时，CPU首先把被访问单元的地址送到主存地址寄存器MAR中，然后通过地址线将主存地址送到主存中的地址寄存器，以便地址译码器进行译码选中相应单元，同时，CPU将读写信号通过控制线送到主存的读写控制电路：

○如果是写操作：CPU同时将要写的信息送主存数据寄存器MDR中，在读写控制电路的控制下，经数据线将信息写入选中的单元

如果是读操作：则主存读出选中单元的内容送数据线，然后被送到MDR中

○编址单位决定了存储字长，按字节编址意味着存储字长为8位

○数据线宽度=MDR宽度，地址线宽度=MAR宽度

○早期计算机读写能力较弱，通常设置数据线宽度=存储字长，以按字节编址为例，一次只能读写8位；现代计算机一般以机器字长为读写单位，即设置数据线宽度=机器字长，以64位按字节编址的计算机为例，一次能读写64位，即8个存储字
○地址线位数决定了主存地址空间的最大可寻址范围，如36位地址的最大寻址范围为0到 $2^{36}-1$

![](images/p02_c15a5d71d611ebf0a05e44c19861eabe378ad59f22f89316fc7d479e7216d1f5.jpg)

## 3. 多模块存储器

## ①单体多字存储器

○每个存储单元存m个字，总线宽度也为m个字，一次并行读出m个字

O在一个存储周期内，从同一地址取出m条指令，逐条送至CPU执行，即每隔1/m个存储周期，CPU向主存取一条指令

○只有指令和数据在主存中连续存放时，这种方法才能有效提升存取速度

$\bigcirc$ 一旦遇到转移指令，或操作数不能连续存放时，效果并不明显

②连续编址存储器（高位交叉编址存储器）

![](images/p02_061ff6d2e5cb9ef9f658b489ef1c43e2fa8c40f8d88d616c1ad435eae357f856.jpg)

○主存地址的高位表示模块号（体号），低位表示模块内地址（或体内地址），地址在模块内连续

○连续编址方式下，总是把低位的体内地址送到由高位体号所确定的模块内进行译码

○访问一个连续主存块时，总是先在一个模块内访问，等到该模块全部单元访问完才转到下一个模块访问，即存储模块不能被并行访问，因而不能提高存储器的吞吐率

○但如果在CPU访问某个存储模块的同时，DMA控制器正控制在外设和另一个存储模块之间实现数据传输操作，那么两个存储模块可并行工作，这种情况可以提高存储器的吞吐率

③交叉编址存储器（低位交叉编址存储器）

![](images/p02_33caaacb2ffd895a54b7a8f1bc0b0ee306380334113f0a20b2d83cacb15cc757.jpg)  
○主存地址的低位表示模块号，高位表示模块内地址  
○交叉编址方式下，总是把高位的体内地址送到由低位体号所确定的模块内进行译码

○两种工作方式：

![](images/p02_7d744ca75f06e37048b1bd02de5b0b8183c1ec2c47c7bb25eabbadcba75af23e.jpg)

○轮流启动：

○每隔1/m个存储周期轮流启动各模块进行读写，这样每隔1/m个存储周期就可以读出/写入一个数据，存取速度提高m倍

○如果每个存储模块一次读写的位数（存储字）正好等于系统总线中的数据线数（即总线传输单位），则采用轮流启动方式

○每个体的存储周期并没有缩短，而是靠流水线式的交叉访问提高速度

![](images/p02_6a1289dbc15add865a0c69b74690dcbf96194553998c0e5d36e1040b9cba60ee.jpg)

## ○同时启动：

○同时启动所有模块进行读写

○如果所有存储模块一次并行读写的总位数正好等于系统总线中的数据线数，则可采用同时启动方式

○这种工作方式类似于芯片的位扩展

## 3.3 主存储器与CPU的连接

## 1. 单个芯片

<table><tr><td>A12~A0</td><td>—CS</td></tr><tr><td colspan="2">8kx1位</td></tr><tr><td>WE</td><td>D0</td></tr></table>

OA0\~A12:

○地址线

$\bigcirc 8k = 2^{3} \times 2^{10} = 2^{13}$ , 故地址线有13根

○若 $2^{n}$ ，则地址线有n根

ODO:

○数据线

○1位，故数据线有1根

○若n位，则数据线有n根

○WE: 读写控制信号

OCS: 片选信号

## 2. 字扩展

逻辑上  
![](images/p02_832d030db0aaf1bdd98cc14fd965d7d9b8a7146c2659a06b3cf1fd14d72ae8d7.jpg)

物理上  
![](images/p02_94352a66643e04227da95c9557bbc21faebbf635796b32aa7b0dfa312d4e4858.jpg)

○增加存储器中字的数量，即增加存储单元的数量，而位不变

○字扩展时，芯片的地址线、读写控制线等引脚对应相接，片选信号则分别与外部译码器的各个译码输出端相连

○各芯片的地址范围：

○1号芯片：00 0000 0000 0000 00\~00 1111 1111 1111 11

○2号芯片：01 0000 0000 0000 00\~01 1111 1111 1111 11

○3号芯片：10 0000 0000 0000 00\~10 1111 1111 1111 11

○4号芯片：11 0000 0000 0000 00\~11 1111 1111 1111 11

## 3. 位扩展

逻辑上  
![](images/p02_7e5039de6dddbc14b78ccf8487fa30ec29ed646eef06ee867496ac9ed9993ac2.jpg)

物理上  
![](images/p02_00026b122975b0676f46e8d66d407dfa37044faf7dad1e1e603a042d3f6349d9.jpg)

○CPU的数据线与芯片的数据位数不一定相等，为了不浪费数据线，必须对芯片进行位扩展，使其位数与CPU的数据线根数相等

## 4. 字位扩展

![](images/p02_968493e1be5bd7b8621a44d93d15803d249f5aff725a8b91c955df6fb75eaa16.jpg)

○同时扩展字和位

## 5. 芯片的选择

## ①线选法

○使用除片内寻址外的高位地址线，分别连接各个存储芯片的片选端

○当某地址线为“0”时，就选中与之对应的存储芯片

<table><tr><td>芯片</td><td>A14~A11</td></tr><tr><td>0</td><td>1110</td></tr><tr><td>1</td><td>1101</td></tr><tr><td>2</td><td>1011</td></tr><tr><td>3</td><td>111</td></tr></table>

○线选法的片选地址线每次选片时只能有一位有效，不允许多位同时有效，这样才能保证每次只选中一个芯片

○地址空间不连续，会造成地址资源的浪费

②译码片选法

○使用除片内寻址外的高位地址线通过地址译码器芯片产生片选信号

## 3.4 外部存储器

## 1. 磁盘存储器

![](images/p02_c0c00fa63f287bc034d1f27b10c168113f860718ba6fda0362818380a483783c.jpg)

①特点

○读写操作串行进行，不可能同时读写

○非破坏性读出，读出时不需要再生

○速度慢，容量大，价格低

②组成

○磁盘存储器由三部分组成：

○磁盘驱动器：驱动磁盘转动并在盘面上通过磁头进行读/写操作的装置

○磁盘控制器：磁盘驱动器与主机的接口，负责接收并解释CPU发来的命令，向磁盘驱动器发出各种控制信号，并负责检测磁盘驱动器的状态

○盘片

○存储区域：

○磁头数：

○即记录面数，表示磁盘共有多少个磁头

○磁头用于读取/写入盘片上记录面的信息

○一个记录面对应一个磁头

○柱面数：

○表示磁盘每面盘片上有多少条磁道

○在一个盘组中，不同记录面的相同编号（位置）的各磁道构成一个圆柱面
○扇区数：

○表示每条磁道上有多少个扇区

○扇区又称块，是磁盘读写的最小单位

○磁盘高速缓存：在内存中开辟一部分区域，用于缓冲将被送到磁盘上的数据

③磁记录原理

○磁记录原理：磁头和磁性记录介质相对运动，通过电磁转换完成读写

○记录方式：按某种规律，把一连串的二进制信息变换为磁层中一个磁化翻转状态的序列

④性能指标

○磁盘容量：一个磁盘所能存储的字节总数

○格式化容量：按照某种特定的记录格式所能存储信息的总量

○非格式化容量：磁记录表面可以利用的磁化单元总数

○记录密度：盘片单位面积上记录的二进制的信息量，通常以道密度、位密度和面密度表示

○道密度：沿磁盘半径方向单位长度上的磁道数

○位密度：磁道单位长度上能记录的二进制代码位数

○面密度：位密度和道密度的乘积

○平均存取时间：寻道时间+旋转延迟时间+传输时间

○平均寻道时间：最内圈到最外圈所用时间的一半

# BOK408-计算机组成原理知识点速查手册

○平均延迟时间：旋转一圈所需时间的一半

○数据传输率：磁盘存储器在单位时间内向主机传送数据的字节数

○假设磁盘转数为r（转/秒），每条磁道容量为N个字节，则数据传输率为D=rN

## ⑤磁盘地址

<table><tr><td>柱面(磁道)号</td><td>盘面(磁头)号</td><td>扇区号</td></tr></table>

○约定俗成，柱面从半径小到半径大的方向编号（半径越小柱面号越小），盘面从上到下的方向编号

○除非题目特殊设置，否则编号均从0开始

## 2. 磁盘阵列

## ①思想

## 基本思想：

○将多个独立操作的磁盘按某种方式组织成磁盘阵列，以增加容量

○利用类似于主存中的多模块交叉技术将数据存储在多个盘体上，通过使这些盘并行工作来提高数据传输速度

○并用冗余磁盘技术来进行错误恢复以提高系统可靠性

## ○特性：

○RAID由一组物理磁盘驱动器组成，在操作系统下它们被视为单个逻辑驱动器

○数据分布在一组物理磁盘上，可以连续分布，也可以交叉分布，交叉分布时可以按小条带交叉分布，也可以按大数据块交叉分布

冗余磁盘用于存储校验信息，保证磁盘万一损坏时能恢复数据

## ②RAID方案

## ○RAID0：无冗余和无校验的磁盘阵列

○数据分布在多个物理磁盘上，适用于容量和速度要求高的非关键数据存储的场合

○采用连续分布或大数据块交叉分布时，如果两个I/O请求访问不同盘上的数据，则两个盘可并行传送，使I/O请求同时响应，因而减少了I/O排队时间，具有较快的I/O响应能力，适合要求I/O响应速度快的场合，如订票系统

○采用小条带交叉分布时，一个I/O请求很可能占多个条带，并分布在不同的盘上，因而可并行传送同一个I/O请求的不同条带的数据块，所以数据传输率较高，因而适合用于大容量I/O请求的场合，如流媒体播放系统、图像处理、CAD系统等

## ○RAID1：镜像磁盘阵列实现一对一冗余

○一个读请求可由其中一个定位时间更少的磁盘提供数据

○一个写请求对两个磁盘中对应的信息并行更新，故写性能由两次中较慢的一次写来决定

○数据恢复简单，当一个磁盘损坏时，数据仍能从另一个磁盘中读取

○可靠性较高，但价格昂贵

## ○RAID2：采用纠错的海明码的磁盘阵列

○用海明校验生成多个冗余校验盘，实现纠正一位错误、检测两位错误的功能

○采用小条带交叉分布方式，可获得较高的数据传输率，但I/O响应时间较长

○因为采用海明码，所以校验盘与数据盘成正比，因而冗余信息开销太大，价格昂贵，所以RAID2不再被使用

## ○RAID3: 位交叉奇偶校验的磁盘阵列

○采用奇偶校验生成单个冗余盘

○采用小条带交叉分布方式，可获得较高的数据传输率，但I/O响应时间较长

## ○RAID4：块交叉奇偶校验的磁盘阵列

○采用奇偶校验生成单个冗余盘

○采用大数据块交叉方式，每个磁盘的操作独立进行，所以多个小数据量的操作可以在多个磁盘上并行进行，以同时响应多个I/O请求，具有较快的I/O响应时间，可用于银行、证券等事物处理系统

## ○RAID5：无独立校验的奇偶校验磁盘阵列

○奇偶校验块分布在各个磁盘中，所以所有磁盘地位等价，这样可提高容错性

○采用大数据块交叉方式，每个磁盘的操作独立进行，所以多个小数据量的操作可以在多个磁盘上并行进行，以同时响应多个I/O请求，具有较快的I/O响应时间

## 3. 固态硬盘

## ①特点

○基于闪存（Flash Memory）

○随机访问速度快

○能耗低，抗震性强，安全性高，易磨损

②结构

![](images/p02_5672175f004276401381251f7d256400fa3f5af28ead6e02a0d6cfedcd01b203.jpg)

○一个闪存由B块组成，每块由P页组成

○数据以页为单位读写

○只有在一页所属的块整个被擦除后，才能写这一页。一旦一个块被擦除，块中的每个页都可以直接再写一次

○随机写很慢，首先因为擦除块比较慢，其次因为如果试图修改一个包含已有数据的页P，那么这个块中所有含有有用数据的页都必须被复制到一个新块中才能进行对页P的写操作

○某个块进行了约10万次重复写之后就会磨损，不能再使用

## 3.5 cache

## 1. 局部性原理

○时间局部性：在最近的未来要用到的信息，很可能是现在正在使用的信息，因为程序中存在循环

○空间局部性：

○在最近的未来要用到的信息，很可能与现在正在使用的信息在存储空间上是邻近的，因为指令通常是顺序存放、顺序执行的

○数据也一般是以向量、数组形式簇聚地存储在一起的

## 2. cache的工作原理

![](images/p02_30b6fea8d8f36ea7821765f958164ad04aa8168aedf3b08de227631c2b25ecc4.jpg)

○为便于cache和主存交换信息，cache和主存会被划分成大小相等的块（严谨地说，是cache的数据区容量和主存块大小相等）

○由于cache容量远小于主存容量，故cache中的块数远少于主存中的块数，仅保存主存中最活跃的若干块的副本

○CPU与cache之间的数据交换以字（现代计算机传输能力较强，一般设置数据线宽度=机器字长，故这里的字指的是机器字，但对于传输能力较差的计算机，即一次只能存取一个存储单元，这种情况下这里的字指的是存储字）为单位，cache与主存之间的数据交换以cache块为单位

## 3. cache命中率

O CPU与访问的信息已被放入cache中的比率即为cache的命中率

○只有标记位（tag）相同且有效位为1时，cache才命中

○命中率 $H=N_{0}/(N_{0}+N_{m})$ :

ONc: cache的总命中次数

$\mathsf{ON}_{\mathsf{m}}$ ：访问主存的次数

Ocache-主存系统的平均访问时间：（H：cache命中率、 $t_{c}$ ：命中时访问cache的时间、 $t_{m}$ ：未命中时的访问时间）

$\text{O} T_{\text{s}} = \text{Ht}_{\text{c}} + (1 - \text{H}) t_{\text{m}}$ ：缺失时访问主存获取数据送至CPU，同时将主存块更新到cache，由于访问主存时间更长，

所以将主存块更新到cache的时间被覆盖（不用单独计算）

![](images/p02_84d8ead0b21313c7295a54e5918f3f7b9bf605f5275dbe020d3b7799f76db39c.jpg)  
图7.22 带cache的CPU的访存操作过程

$\bigcirc T_{a} = Ht_{c} + (1 - H) * (t_{m} + t_{c}) = t_{c} + (1 - H) * t_{m}$ : 缺失时访问主存, 将主存块更新到cache, 再重新访问cache获取数据送至CPU

![](images/p02_1527640e7ef06543b93dcfaa93da8bd118545a0ce7a18ba25184e17871db6d28.jpg)  
图7.44 CPU访存过程

○以上两种方式在袁书上都有出现，曾经真题考查过第二个公式，大家可以根据具体情况决定使用哪种公式

## 4. cache行的内容

![](images/p02_9a7359cff3f64e68964564e915844d5e4daeb180ce65ebeb5a4eafbef60d8a09.jpg)

cache行中存放的内容

<table><tr><td>标记位</td><td>有效位</td><td>脏位(一致性维护位)</td><td>替换算法控制位</td><td>数据部分</td></tr><tr><td colspan="5">标记阵列</td></tr></table>

○标记位（tag）：

○和主存地址划分的tag位完全一样，作用是精准匹配cache行和其对应的主存块

○直接映射中，tag位数 $= \log_{2}\frac{\text{主存总容量}}{\text{cache数据区总容量}}$

○有效位：1bit，说明cache中存放的数据是否有效，有效位为1时表示cache行有效

一致性维护位（脏位）：1bit，使用回写法时才有此位，脏位为1时表示该cache行中的数据被修改过，替换时需要写回主存

○替换算法控制位：

○随机算法：Obit

○LRU/FIFO: $\log_{2}$ 路数 bit

○数据部分：即主存块的数据

## 5. cache和主存的映射方式

## ①直接映射

基本思想：每个主存块映射到cache的固定行中

○映射关系：cache行号=主存块号%cache行数

○主存地址结构：

![](images/p02_f3604b91646fb66723a705a6db92ba62456f762448eb3369aae476b46c6c0f67.jpg)

○主存块号被分解成标记字段和cache行号字段，块内地址的划分不变

○假设cache共有 $2^{\mathrm{c}}$ 行，主存共有 $2^{\mathrm{m}}$ 块，主存块大小占 $2^{\mathrm{b}}$ 字节，按字节编址，则cache行号占c位，主存块号占m位，块内地址占b位，而标记字段占m-c位

○若cache共有 $2^{\mathrm{c}}$ 行，那么主存块号低c位即为对应的cache行号

## ②全相联映射

基本思想：每个主存块映射到cache的任意行中，每行的标记用于指出该行取自主存的哪一块

○主存地址结构：

![](images/p02_d597681d10904b0c1f2b3535760898b0e04fb7073e26ac1a660bb2f6e786822e.jpg)

![](images/p02_c6e8bddb7711b05c4962038d9233750b1f98fa06515db472186eaa01c7f00dda.jpg)

## ③组相联映射

基本思想：每个主存块映射到cache固定组的任意行中

○映射关系：cache组号=主存块号%cache组数

○主存地址结构：

![](images/p02_324049bc7aac3f3aac3a24ce2470a07a69073c3f4cea06cdae1e9247a76e6762.jpg)

![](images/p02_6d3396e5b8daa53be60033fec3cea6e9392239455400a3d5157e58280a99cc88.jpg)  
原本的主存块号被拆分为标记和组号  
○将cache分为Q个大小相同的组，每组有r个cache行，则称为r路组相联，r是路数  
○若cache共有 $2^{\mathrm{q}}$ 组，那么主存块号低q位即为对应的cache组号，其余高位作为标记位（tag）

## ④关联度

<table><tr><td></td><td>直接映射</td><td>全相联映射</td><td>组相联映射</td></tr><tr><td>关联度</td><td>1</td><td>cache行数</td><td>组路数</td></tr></table>

○指一个主存块映射到cache中时可能存放的位置个数

○关联度越低，命中率越低，因此直接映射命中率最低，全相联映射命中率最高

○关联度越低，判断是否命中的开销越小，命中时间越短，因此直接映射的命中时间最短，全相联映射命中时间最长

⑤比较器

<table><tr><td></td><td>直接映射</td><td>全相联映射</td><td>组相联映射</td></tr><tr><td>比较器个数</td><td>1</td><td>cache行数</td><td>组路数</td></tr><tr><td>比较器位数</td><td>tag</td><td>tag</td><td>tag</td></tr></table>

○比较器位数等于tag位数，用于对比tag  
○当地址无法精确到cache行时，需要用到比较器

## 6. cache的替换算法

①最近最少使用算法LRU

○依据局部性原理，选择近期内长久未访问过的cache行作为替换的行

○LRU计数器（LRU位）：LRU位数= $\left\lceil{\log_{2}\left( 路数\right) }\right\rceil$

○命中时，被访问的行的计数器清零，比其低的计数器加1，其余不变

○未命中且该组还有空闲行时，则新装入的行的计数器设为0，其余全加1

○未命中且该组无空闲行时，计数值最大的那一行中的主存块被淘汰，新装入的行的计数器设为0，其余加1

②先进先出算法FIFO

总是选择最早装入cache的主存块被替换

③最不经常用算法LFU

○替换cache中引用次数最少的块

④随机替换算法

○从候选行中随机选取一个淘汰

## 7. cache的一致性问题

①写命中时

○全写法：若写命中，则同时写cache和主存

○回写法：若写命中，则信息只被写入cache而不被写入主存，只有当此块被替换出时才写回主存

②写不命中时

○写分配法：先在主存块中更新相应存储单元，然后分配一个cache行，将更新后的主存块装入到分配的cache行中

○非写分配法：仅更新主存单元而不装入主存块到cache中

③搭配

○回写法+写分配法

○全写法可以随意搭配

## 3.6 虚拟存储器

## 1. 虚拟存储器的基本概念

## ①思想

○程序员在一个不受物理内存空间限制并且比物理内存空间大得多的虚拟的逻辑地址空间中编写程序，就好像每个程序都独立拥有一个巨大的存储空间一样

$\bigcirc$ 程序执行过程中，把当前执行到的一部分程序和相应的数据调入主存，其他暂不用的部分存放在磁盘上，这种借用外存为程序提供的很大的虚拟空间称为虚拟存储器

○指令执行时，通过硬件将指令中的逻辑地址（虚拟地址）转化为主存的物理地址（主存地址），在地址转换过程中检查是否发生访问信息缺失、地址越界或访问越权，若发生信息缺失，则由操作系统进行主存和磁盘间的信息交换，若发生地址越界或访问越权，则由操作系统进行存储访问的异常处理

## ②进程的虚拟地址空间

![](images/p02_f88016d7a91ab1fb2e681251fffc2355093b9579287fec06aefccf13c5653021.jpg)  
图7.40 Linux虚拟地址空间

○虚拟存储器机制为每个进程提供了一个极大的虚拟地址空间，好像每个进程都独占内存，并且主存空间极大

## 2. 页式虚拟存储器

## ①思想

○主存储器和虚拟地址空间都被划分成大小相等的页面（虚拟地址空间中的页面称为虚页，主存中的页面称为页框或实页），磁盘和主存之间按页面为单位交换信息

## ②请求页表和快表

○每个虚页在请求页表中都有一个对应表项，表项内容包括但不限于：

○虚页的存放位置（实页号）：建立虚页和实页之间的映射

○装入位（有效位、存在位）：用来表示页面是否在主存，为1表示该页已存在于主存

○修改位：用来说明页面是否被修改过，虚存机制中采用回写策略，利用修改位可判断替换时是否写回磁盘

○使用位（替换控制位）：用来说明页面的使用情况，配合替换策略来设置，即FIFO位、LRU位等

○存取权限位：用来说明页面是否是可读可写、只读还是只可执行等，用于存储保护

\- 禁止缓存位：用于说明页面是否可装入cache，通过正确设置该位，可以保证磁盘、主存、cache数据的一致性
- 每个进程都有一个页表，页表属于进程控制信息，存放在进程地址空间的内核区，页表在主存的首地址记录在页表基址寄存器中

○为了减少访存次数，往往把页表最活跃的几个表项复制到高速缓存中，即TLB快表

○为提高命中率，快表大多采用全相联或组相联：

## BOK408-计算机组成原理知识点速查手册

○全相联：TLB tag = 页表项对应的虚页号

○组相联：TLB tag = 虚页号的高位部分，第二部分作为TLB组索引

## ③地址转换

○指令给出的是虚拟地址，所以CPU在执行指令时首先进行虚拟地址到物理地址的转换，才能在主存取指令和数据

○地址转换工作由CPU中的MMU（存储器管理部件）完成

![](images/p02_ee2384e1c8201cbdaa4eb62a805fd8b328b9e94a4f903cfa94a45180e82d77de.jpg)  
页表

## BOK408-计算机组成原理知识点速查手册

## ④CPU访存过程

![](images/p02_dfdc948a95ce42138fbe405ba69ade4a533dc33876cf510549d3b961dd7017e9.jpg)

表 7.1 TLB、page、cache 的 3 种缺失组合

<table><tr><td>序号</td><td>TLB</td><td>page</td><td>cache</td><td>说明</td></tr><tr><td>1</td><td>hit</td><td>hit</td><td>hit</td><td>可能,TLB命中则页一定命中,信息在主存,就可能在cache中</td></tr><tr><td>2</td><td>hit</td><td>hit</td><td>miss</td><td>可能,TLB命中则页一定命中,信息在主存,但可能不在cache中</td></tr><tr><td>3</td><td>miss</td><td>hit</td><td>hit</td><td>可能,TLB缺失但页可能命中,信息在主存,就可能在cache中</td></tr><tr><td>4</td><td>miss</td><td>hit</td><td>miss</td><td>可能,TLB缺失但页可能命中,信息在主存,但可能不在cache中</td></tr><tr><td>5</td><td>miss</td><td>miss</td><td>miss</td><td>可能,TLB缺失,则页也可能缺失,信息不在主存,一定也不在cache</td></tr><tr><td>6</td><td>hit</td><td>miss</td><td>miss</td><td>不可能,页缺失,说明信息不在主存,TLB中一定没有该页表项</td></tr><tr><td>7</td><td>hit</td><td>miss</td><td>hit</td><td>不可能,页缺失,说明信息不在主存,TLB中一定没有该页表项</td></tr><tr><td>8</td><td>miss</td><td>miss</td><td>hit</td><td>不可能,页缺失,说明信息不在主存,cache中一定也没有该信息</td></tr></table>

## 3. 段式虚拟存储器

![](images/p02_26b23de7a4edaa2635ce5d2e37e24b478f5dff0326b4a0856c2b1b43236d56ce.jpg)

○按程序的逻辑结构划分成多个相对独立的部分，例如代码区、只读数据区、可读写数据区等，这些相对独立的部分称为段

○分段方式下，对进程虚拟地址空间按段划分，而主存不划分任何单位，因此除了每个段在主存中的位置需要记录在段表中，还需指明每个段的长度

○每个进程有一个段表，每个段在段表中有一个段表项，用来指明对应段在主存中的位、段长、访问权限、使用和装入情况等

○分段对程序员不透明（可见），分页对程序员透明（不可见）

## 4. 段页式虚拟存储器

![](images/p02_89bec3464b3ec2311f1b703adae04cde0055d19d5ab632b0c65606844a04f481.jpg)

○程序按模块分段，段内再分页，用段表和页表（每段一个页表）进行两级定位管理

○段表中每个表项对应一个段，每个段表项中包含一个指向该段页表起始位置的指针，以及该段其他的控制和存储保护信息

○由页表指明该段各页在主存中的位置以及是否装入、修改等状态信息

## 4 指令系统

## 4.1 指令系统

## 1. 指令集体系结构ISA

OISA是软件和硬件之间接口的一个完整定义，它定义了一台计算机可以执行的所有指令的集合，每条指令规定了计算机执行什么操作，所处理的操作数存放的地址空间以及操作数类型

OISA规定的主要内容:

○数据类型及格式

○指令格式

○指令寻址方式

○可访问地址空间大小

○程序可访问寄存器个数、位数、编号

○控制寄存器的定义

$\bigcirc I / O$ 空间的编址方式

○中断结构

○机器工作状态的定义和切换

○输入输出结构和数据传送方式

○存储保护方式

## 2. 指令的格式

## ①指令的基本格式

<table><tr><td>操作码字段</td><td>地址码字段</td></tr></table>

○操作码：指出该指令应该执行什么性质的操作以及具有何种功能

○地址码：给出被操作的信息的地址

## ②零地址指令

<table><tr><td>OP</td></tr></table>

○只给出操作码OP，没有显式地址

○这种指令有两种可能：

○不需要操作数的指令：例如空操作指令、停机指令、关中断指令等

○堆栈计算机中的运算类指令：通常参与运算的两个操作数会隐含地从栈顶和次栈顶弹出，送到运算器进行运算，运算结果再隐含地压入堆栈

## ③一地址指令

<table><tr><td>OP</td><td>A1</td></tr></table>

○这种指令有两种可能：

○只有目的操作数的单操作数指令：按A1地址读取操作数，进行OP操作后，结果存回原地址

○隐含约定目的地址的双操作数指令：按A1地址读取源操作数，另一个操作数可隐含约定放置在ACC中，运算结果也将存放在ACC中

## ④二地址指令

<table><tr><td>OP</td><td>A1</td><td>A2</td></tr></table>

○ (A1) OP (A2) → A1

○A1为目的操作数，A2位为源操作数，本次运算结果将存放于目的操作数地址A1

## ⑤三地址指令

<table><tr><td>OP</td><td>A1</td><td>A2</td><td>A3</td></tr></table>

○ (A1) OP (A2) → A3

## ⑥四地址指令

<table><tr><td>OP</td><td>A1</td><td>A2</td><td>A3</td><td>A4</td></tr></table>

○ (A1) OP (A2) → A3, A4 = 下一条要执行指令的地址

## 3. 指令字长

○指令字长即一条指令中所包含的二进制代码的位数

○指令字长通常取字节的整数倍，和存储字长、机器字长并没有必然联系

## 4. 扩展操作码

![](images/p02_101b8b94d9478525bcca7576533e263b6f452fa1b8580b3e86a53aef0d3010f8.jpg)

○指令的操作码字段的位数不固定，操作码的长度随地址码的减少而增加，不同地址数的指令可具有不同长度的操作码，从而在满足需要的前提下有效地缩短指令字长

○扩展原则：

○不允许短码是长码的前缀

○各指令的操作码一定不能重复

## 5. 指令的操作类型

①算术和逻辑运算指令

○这类指令有加（ADD）、减（SUB）、比较（CMP）、乘（MUL）、除（DIV）、与（AND）、或（OR）、取反（NOT）、取负（NEG）、异或（XOR）、加1（INC）、减1（DEC）等

②移位指令

○算术左移：操作数的各位依次向左移，低位补0

○算术右移：各位依次向右移，高位补符号

○逻辑左移：操作同算术左移一致，大多数机器一般不再专门设置此指令

○逻辑右移：各位依次向右移，高位补零

○小循环左移：最高位移入进位标志位，同时也移入最低位

○小循环右移：最低位移入进位标志位，同时也移入最高位

○大循环左移：最高位移入进位标志位，而进位标志位移入最低位

○大循环右移：最低位移入进位标志位，而进位标志位移入最高位

## ③传送指令

○通常有寄存器之间的传送（MOV）、从内存单元读取数据到CPU寄存器（LOAD）、从CPU寄存器写数据到内存单元（STORE）等

## ④顺序控制指令

○顺序控制指令用来控制程序执行的顺序

○有条件转移（BRANCH）、无条件转移（JMP）、跳步（SKIP）、调用（CALL）、返回（RET）等

## ⑤CPU控制指令

○这类指令有停机、开中断、关中断、系统模式切换以及进入特殊处理程序等指令

○大多数机器将这类指令划为特权指令，只能在内核代码执行时使用

## ⑥输入输出指令

○这类指令用于完成CPU与外部设备交换数据或传送控制命令及状态信息

○当外设中的I/O地址空间和主存地址空间统一编址时，可以不设置这类指令，而用访存指令完成I/O操作

## 4.2 指令的寻址方式

## ①立即寻址

○指令的地址字段指出的不是操作数地址，而是操作数本身，又称立即数

## ②直接寻址

○指令中给出的地址码是操作数的有效地址，这种地址称为直接地址或绝对地址

## ③间接寻址

○指令中给出的地址码是存放操作数有效地址的主存单元地址

## ④寄存器寻址

○指令中给出的地址码是一个寄存器编号，该寄存器中存放的是操作数

## ⑤寄存器间接寻址

○指令中给出的地址码是一个寄存器编号，该寄存器中存放的是操作数的有效地址

○寄存器间接寻址指令较短，因为只要给出一个寄存器编号而不必给出有效地址

## ⑥变址寻址

○有效地址EA等于指令字中的形式地址A与变址寄存器IX的内容之和，即EA=（IX）+A

○面向用户，变址寄存器的内容可由用户改变（作为偏移量），形式地址不变（作为基地址）

○适合编制循环程序以及处理数组问题

## ⑦相对寻址

OPC取指自增后的内容加上形式地址A而形成操作数的有效地址，即（PC）+1→PC，EA=（PC）+A

○A是相对PC自增后的值的偏移量，可正可负，由补码表示

## ⑧基址寻址

○将CPU中基址寄存器BR的内容加上指令格式中的形式地址A而形成操作数的有效地址，即EA=（BR）+A

○基址寄存器的内容不变（作为基地址），形式地址可变（作为偏移量）

○基址寄存器既可以采用专用寄存器，也可以采用通用寄存器

## ⑨堆栈寻址

○堆栈是存储器（或专用寄存器组）中一块特定的、后进先出原则管理的存储区，改存储区中读写单元的地址是有一个特定的寄存器堆栈指针SP给出的

○堆栈可分为硬堆栈和软堆栈：

○硬堆栈：寄存器堆栈，成本较高，不适合做大容量的堆栈

○软堆栈：从主存中划出一段区域来做堆栈，是最划算且最常用的方法

## ⑩隐含寻址

○在指令中不明显给出操作数地址或变址寄存器和基址寄存器编号，而是由操作码隐含指出

例如一地址指令中只给出一个操作数地址，另一个操作数隐含规定为累加器中的内容

○堆栈操作指令的操作数隐含为栈顶元素，指令中无须明显指出操作数地址

## 4.3 CISC和RISC的基本概念

## 1. CISC (Complex Instructions Set Computer)

○指令系统复杂，指令条数多，寻址方式多，指令格式多而复杂，指令长度可变，操作码长度可变

○指令周期长，绝大多数指令需要多个时钟周期才能完成

○相关指令会产生显式的条件码，存放在专门的标志寄存器中，可用于条件转移和条件传送等指令

○指令周期差距大。各种指令都能访问存储器，有些指令还需要多次访问存储器，使得简单指令和复杂指令所用的时钟周期数相差很大，不利于指令流水线的实现

○难以进行编译优化。由于编译器可选指令序列增多，使得目标代码组合增加，从而增加了目标代码优化的难度

○无法使用硬布线控制器，只能使用慢速的微程序控制器

## 2. RISC (Reduced Instructions Set Computer)

○指令数目少，只包含使用频度高的简单指令

○指令格式规整。寻址方式少，指令格式少，指令长度一致，指令中操作码和寄存器编号等位置固定，便于取指令、指令译码以及提前读取寄存器中操作数等

○采用load/store型指令设计风格，一条指令的执行阶段最多只有一次存储器访问操作

○采用流水线方式执行指令，除load/store指令外，其他指令都只需要一个或小于一个时钟周期即可完成，指令周期短

○采用大量通用寄存器。编译器可将更多的局部变量分配到寄存器中，并且在过程调用时通过寄存器进行参数传递而不是通过栈进行传递，以减少访存次数

○采用硬布线控制器，可以不用或少用微程序控制器

<table><tr><td>指令集</td><td>CISC</td><td>RISC</td></tr><tr><td>指令特点</td><td>丰富且复杂</td><td>精简且高效</td></tr><tr><td>指令数目</td><td>多</td><td>少</td></tr><tr><td>指令字长</td><td>变长</td><td>定长</td></tr><tr><td>可访存指令</td><td>不限制</td><td>仅Load/Store指令</td></tr><tr><td>通用寄存器数量</td><td>少</td><td>多</td></tr><tr><td>控制方式</td><td>微程序</td><td>组合逻辑</td></tr><tr><td>流水线</td><td>可以实现</td><td>必须实现</td></tr><tr><td>指令执行时间</td><td>相差较大</td><td>绝大多数在一个时钟周期内完成</td></tr></table>

## 5 中央处理器

## 5.1 CPU的功能和基本结构

## ①CPU的组成

![](images/p02_641909fae437ce862fb5081b913f538bf88441d0fa43c76f85d410197e8e53f8.jpg)

○程序计数器（PC）：

○存放即将执行指令的地址

○顺序执行时，PC+“1”形成下条指令地址，在有的机器中，PC本身具有“+1”计数功能，也有的机器借助运算部件完成自增

○需要改变程序执行顺序时，通常会根据转移类指令提供的信息生成转移目标指令的地址，并将其作为下条指令地址送PC。每个程序开始执行之间，总是把程序中第一条指令的地址送到PC中

○指令寄存器（IR）：

○用以存放现行指令

○每条指令总是先从存储器中取出后才能在CPU中执行，指令取出后存放在指令寄存器中，以便送指令译码器进行译码

○指令译码器（ID）：

○对指令寄存器中的操作码部分进行分析解释，产生相应的译码信号提供给操作控制信号形成部件，以产生控制信号

○启停控制逻辑：

○脉冲源产生一定频率的脉冲信号作为整个机器的时钟脉冲，它是CPU时序的基准信号

○启停控制逻辑在需要时能保证可靠地开放或封闭时钟脉冲，控制时序信号的发生与停止，并实现对机器的启动与停机

○时序信号产生部件：

○以时钟脉冲为基础，产生不同指令对应的周期、节拍、工作脉冲等时序信号，实现机器指令执行过程的时序控制
○操作控制信号形成部件：

\- 综合时序信号、指令译码信号和执行部件反馈的条件标志等，形成不同指令的操作所需要的控制信号
- 总线控制逻辑：

○实现对总线传输的控制，包括对数据和地址信息的缓冲与控制

○CPU对于存储器的访问通过总线进行，CPU将存储访问命令（即读写控制信号）送到控制线，将要访问的存储单元地址送到地址线，并通过数据线取指令或者与存储器交换数据信息

## ○中断机构：

○实现对异常情况和外部中断请求的处理

## ②CPU的功能

○CPU的基本功能是取指令、分析指令和执行指令：

○取指令：

○控制器必须具备能自动地从存储器中取出指令的功能

○要求控制器能自动形成指令的地址，并能发出取指令的命令，将对应此地址的指令取到控制器中
○分析指令：

○首先分析指令要完成什么操作，即控制器发出什么操作命令

○其次分析参与这次操作的操作数地址，即操作数的有效地址

○执行指令：

○根据分析指令产生的操作命令和操作数地址的要求，形成操作控制信号序列，通过对运算器、存储器以及I/O设备的操作，执行每条指令

○CPU必须具有以下功能：

○控制程序顺序执行

○产生完成每条指令所需的控制命令

○对各种操作加以时间上的控制

○对数据进行算术运算和逻辑运算

○处理中断

## 5.2 指令执行过程

## 1. 指令周期与时序

## ①早期计算机的三级时序系统

![](images/p02_235e28674415e022dca0254b65449a7f6614feace6ee28e12627471765c16f04.jpg)

一个机器周期由多个时钟周期组成

![](images/p02_c9d2e0bf9bb7788d3086aa80f2b31c5c0f1a65d88104f5308322b5563d090924.jpg)

○机器周期：

○一个指令周期可分为取指令、读操作数、执行并写结果等多个工作周期，称为机器周期

○每个机器周期的长短可能不同，比如存储器的读或写周期比CPU中的操作时间长的多，因此机器周期的宽度通常以主存工作周期为基础来确定

○节拍：

○一个机器周期内进行若干步动作，比如存储器读周期有送地址、发读命令、检测数据有无准备好、取数据等，因此有必要将一个机器周期划分成若干节拍，每个动作在一个节拍内完成

○脉冲：

○为了产生操作控制信号并使某些操作能在一拍时间内配合工作，常在一个节拍内再设置一个或多个工作脉冲  
○现代计算机已不再使用上述三级时序系统，机器周期的概念已逐渐消失

②现代计算机的时钟信号

![](images/p02_1a4c238d7c64f57c186101f093dcc517a75e84e6c629aa8795a026a30377f345.jpg)

○整个数据通路中的定时信号就是时钟，一个时钟周期就是一个节拍

## ③指令周期

![](images/p02_86ccff1b12ee0d795e45bfbd22999028a4ca30c4f0a2c072e9d451f0ed2b343c.jpg)

## 2. 指令执行过程

○取指令并计算下一条指令地址：

○从PC指出的内存单元中取出指令送到指令寄存器（IR），同时计算下一条指令的地址并送至PC

○顺序执行时，只要将PC加上当前指令长度即可得到下一跳指令地址

○遇到转移指令等改变执行顺序的指令时，需要根据指令操作码和寻址方式决定下一条指令地址的计算方式
○对指令操作码译码：

○ 不同指令的功能不同，涉及的操作过程不同，因而需要不同的操作控制信号

○应该根据指令的不同操作码生成不同的控制信号

○计算源操作数地址并取源操作数：

○根据寻址方式确定源操作数地址计算方式并取操作数

○数据操作：

○在ALU或加法器等运算部件中对取出的操作数进行运算

○ 目的操作数地址计算并存结果：

○根据寻址方式确定目的操作数地址计算方式，并存储结果

## 3. 不同的处理器

○单周期处理器：

○所有指令都在一个时钟周期内完成，必须配合多总线数据通路

○指令之间串行执行

○指令周期取决于执行时间最长的指令，所以主频较低

○CPI=1

○多周期处理器：

○不同类型的指令有不同的执行步骤，所需指令周期不同

○指令之间串行执行

○CPI>1

○流水线处理器：

○在每个时钟周期启动一条指令，尽量让多条指令同时运行，但各自处于不同的执行步骤中

○指令之间并行执行

○理想状态下CPI=1

## 5.3 数据通路的功能和基本结构

## 1. 数据通路的组成

①组合逻辑元件（操作元件）

![](images/p02_96b1ed009abfe47d2bbb9af658cc9915c14e7c05afbd27fbc063e35859601fe4.jpg)  
(a) 多路选择器

![](images/p02_7c8edd780a59ff54f874b02bd359f0a12a09191b5df3d801b2e16b6357261002.jpg)  
(b) 加法器

![](images/p02_24448b3799b036c914d6cf48c1004cc224de3b904e146806a465859e9afacf9a.jpg)  
(c) 算术逻辑部件

![](images/p02_ef0297efcdd845a38dc34b68c3c3dab17489bbf057d12c9464f6f1a9f0adadaa.jpg)  
(d) 译码器

○组合逻辑元件的输出只取决于当前的输入

○组合电路的定时不受时钟信号的控制，所有输入信号到达后，经过一定的逻辑门延迟，输出端的值被改变，并一直保持其值不变，直到输入信号改变

○常见的组合逻辑元件：

○多路选择器MUX

○加法器Adder

○算术逻辑部件ALU

○译码器Decoder

## ②状态元件（存储元件）

![](images/p02_9bdb46cb047014f039a5d32fd8aab6af5f67ff0be67bdd2548a4bebba757c3a0.jpg)

○状态元件有存储功能

\- 输入状态在时钟的控制下被写到电路中，并保持电路的输出值不变，直到下一个时钟到达
- 输入端状态由时钟决定何时被写入，输出端状态随时可以读出

○常见的状态元件：

\- 通用寄存器组
- 暂存器
- 锁存器
- IR
- PC
- 输出端带三态门的寄存器
- 带清零功能的寄存器
- 带自增功能的寄存器
- 带移位功能的寄存器

## 2. 数据通路的基本结构

①单总线数据通路

![](images/p02_76ceb3c568ac3d1497bef1cc636bbb8c3abb5eaa195f857a73aad552ed0f84f7.jpg)

○将ALU以及所有寄存器通过一条内部的公共总线连接起来，因此总线在CPU内部，所以称为CPU内部总线

○这种结构比较简单，但容易出现冲突

②多总线数据通路

O CPU内部有两条或更多总线时，构成多总线数据通路

○同时可在多个总线上传送不同数据，效率较高

③专用数据通路

○根据指令执行过程中的数据和地址的流动方向安排连接电路，避免使用共享的总线

○硬件要求高

## 5.4 控制器的功能和工作原理

## 1. 微程序控制器

## ①基本思想

○为了克服组合逻辑控制单元线路庞杂的缺点，采用与存储程序相类似的方法来解决微操作命令序列的形成

○将一条机器指令编写成一个微程序，每一个微程序包含若干条微指令，每一条微指令对应一个或几个微操作命令。然后把这些微程序存到一个控制存储器中，用寻找用户程序机器指令的方法来寻找每个微程序中的微指令。逐条执行每一条微指令，也就相应地完成了一条机器指令的全部操作

○由于任何一条机器指令的取指操作是相同的，因此将取指令操作的命令统一变成一个微程序，这个微程序只负责将指令从主存单元中取出送至指令寄存器中，所以通常说取指令操作是控制器固有的功能，不需要在操作码的控制下进行

○若指令系统中有n种机器指令，则控制存储器中的微程序数至少是 $n+1$

## ②基本组成

![](images/p02_1c0475b731f0ca8b9d511841b4080b50087472548a58ba34b64e15c466ec632e.jpg)

○控制存储器CM：微程序控制单元的核心部分，用来存放全部微程序

○CMAR：控存地址寄存器，用来存放欲读出的微指令地址

○CMDR：控存数据寄存器，用来存放从控存读出的微指令

○顺序逻辑：用来控制微指令序列，具体就是控制形成下一条微指令（即后续微指令）的地址，其输入与微地址形成部件、微指令的下地址字段以及外来的标志有关

## ③工作原理

○执行取微指令公共操作：

○自动将取指微程序的入口地址送入CMAR，并从CM中读出相应的微指令送入CMDR

○取指微程序执行完后，从主存中取出的机器指令就已存入指令寄存器IR中

○由机器指令的操作码字段通过微地址形成部件形成该机器指令所对应的微程序的入口地址，并送入CMAR

○从CM中逐条取出对应的微指令并执行

○执行完对应于一条机器指令的一个微程序后，又回到取指微程序的入口地址，以完成取下一条机器指令的公共操作

## ④微指令的编码方式

○直接编码方式：

○在微指令的操作控制字段中，每一位代表一个微操作命令

○这种方式含义清晰，而且只要微指令从控存读出，即刻可由控制字段发出命令，速度快

○由于机器中微操作命令甚多，可能使微指令操作控制字段达几百位，造成控存容量极大

## ○字段直接编码方式：

○将微指令的操作控制字段分成若干段，将一组互斥的微命令操作放在一个字段内，通过对这个字段译码，便可对

应每一个微命令

○采用字段直接编码方法可用较少的二进制信息表示较多的微操作命令信号

○操作控制字段分段数与需要并行发出的微命令个数有关。若需并行发出8个微命令，就可分8段。每段的长度可以不等，与具体要求互斥的微命令个数有关，若某类操作要求互斥的微命令仅有6个，则字段只需安排3位即可○字段间接编码方式：

○这种方式中一个字段的某些微命令还需由另一个字段中的某些微命令来解释

○这种方法虽然可以进一步缩短微指令字长，但因削弱了微指令的并行控制能力，因此通常用作字段直接编码法的一种辅助手段

## ⑤微指令序列地址的形成

○直接由微指令的下地址字段指出

○根据机器指令的操作码形成

○增量计数器法：很多情况下，后续微指令的地址是连续的，因此对于顺序地址，微指令可采用增量计数法，即（CMAR）+1→CMAR来形成后续微指令的地址

○分支转移:

○当遇到条件转移指令时，微指令出现了分支，必须根据各种标志来决定下一条微指令的地址

○微指令的格式如下：

<table><tr><td>操作控制字段</td><td>转移方式</td><td>转移地址</td></tr></table>

○转移方式指明判别条件，转移地址指明转移成功后的去向，若不成功则顺序执行

○通过测试网络形成

○由硬件产生微程序入口地址

⑥微指令格式

○水平型微指令:

<table><tr><td>A1</td><td>A2</td><td></td><td>An-1</td><td>An</td><td>判断测试字段</td><td>后继地址字段</td></tr><tr><td colspan="5">操作控制</td><td colspan="2">顺序控制</td></tr></table>

○一次能定义并执行多个并行操作的基本操作

○直接编码、字段直接编码、字段间接编码都属于水平型微指令

○指令字长较长而微程序短

○垂直型微指令：

<table><tr><td>μOP</td><td>Rd</td><td>Rs</td></tr><tr><td>微操作码</td><td>目的地址</td><td>源地址</td></tr></table>

○一条垂直型微指令只能定义并执行一种基本操作

○采用类似机器指令操作码的方式，在微指令字中，设置微操作码字段，由微操作码规定微指令的功能

○指令字长较短而微程序长

## 2. 组合逻辑控制器

○组合逻辑控制器由复杂的组合逻辑门电路和触发器构成，又称硬布线控制器

○根据指令的要求、当前的时序以及内外部的状态，按时间的顺序发送一系列微操作控制信号

![](images/p02_ecf844d18477b84940ca2ad642fe3fa8abd64f98042c132fcb2d4b11256fdfb1.jpg)

○输入信号:

○时钟：为了时控制单元按一定的先后顺序、一定的节奏发出各个控制信号，控制单元必须受时钟控制，即每一个时钟脉冲使控制单元发送一个操作命令，或发送一组需要同时执行的操作命令

○指令寄存器：现行指令的操作码决定了不同指令在执行周期所需完成的不同操作，故指令的操作码字段是控制单元的输入信号，它与时钟配合可产生不同的控制信号

○标志：控制单元有时需依赖CPU当前所处的状态产生控制信号，因此标志也是控制单元的输出信号

○来自系统总线（控制线）的控制信号：例如中断请求、DMA请求
○输出信号：

○CPU内的控制信号：主要用于CPU内的寄存器之间的传送和控制ALU实现不同的操作

○送至系统总线（控制线）的信号：例如命令主存或I/O读写、中断响应等

## 3. 总结

<table><tr><td>微程序控制器</td><td>组合逻辑控制器</td></tr><tr><td>执行指令时读出放置在控制存储器中的微指令</td><td>微操作控制信号由组合逻辑电路根据当前的指令码、状态和时序即时产生</td></tr><tr><td>执行速度慢</td><td>执行速度快</td></tr><tr><td>CISC</td><td>RISC</td></tr></table>

## 5.5 异常和中断机制

## 1. 内部异常

○内部异常是指由处理器内部异常引起的意外事件，通常和指令的执行有关

○分类：

○故障：

○引起故障的指令启动后、执行结束前被检测到的异常事件

○非法操作码、缺段或缺页、除数为0等都是故障

○自陷：

○预先安排的一种异常事件

事先在程序中用一条特殊指令或通过某种方式设定特殊控制标志来人为设置一个陷阱，当执行到被设置了陷阱的指令时，CPU在执行完自陷指令后，自动根据不同陷阱类型进行相应的处理，然后回到自陷指令的下一条执行

○断点调试、单步跟踪、系统调用指令、条件自陷指令等都是自陷指令
○终止：

○在指令执行过程中发生了使计算机无法继续执行的硬件故障

○控制器故障、存储器校验错等都是终止

## 2. 外部中断

○这种特殊事件与执行的指令无关，由CPU外部的I/O发出

$\bigcirc$ 程序执行过程中，若外设完成任务或发生某些特殊事件（如打印机缺纸、定时采样计数时间到、键盘换充满等），会向CPU发中断请求，要求CPU对这些情况进行处理

○每条指令执行完时，CPU会主动查询有没有中断请求，若有，则将下一条指令地址作为断点保存，然后转到相应的中断服务程序执行，结束后回到断点继续执行

○分类：

○可屏蔽中断：

○通过可屏蔽中断请求线INTR向CPU发出的中断请求

○CPU可以通过在中断控制器中设置相应的屏蔽字来屏蔽一个中断

○不可屏蔽中断：

○通过专门的不可屏蔽中断请求线NMI向CPU发出的中断请求，通常是非常紧急的硬件故障，如电源掉电

## 5.6 指令流水线

## 1. 流水线的概念

○五段式流水线：

○取指令IF

○指令译码/读寄存器ID

○执行/访存有效地址计算EX

○存储器访问MEM

○结果写回寄存器WB

○在传统的流水线设计中，一个流水段的执行时间通常按照一个时钟周期来划分

ORISC流水线采用Load/Store指令，禁止其他指令访问存储器，所以其他任何指令取指和取数都是读取寄存器堆而不需要访存

○每个流水段包括一个组合逻辑和一个寄存器（流水寄存器/锁存器），寄存器用来保存对应组合逻辑处理的结果

![](images/p02_307cb35379f804ed7ddbc413d2d7e9a6c10930562b3d4e9e79cbe1b0ba56f5a1.jpg)  
注：写回(WB)阶段没有锁存器

○理想状况下（流水线稳定后），每一个时钟周期都有一条指令进入流水线，每个时钟周期都有一条指令完成

<table><tr><td>指令</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>时钟周期</td></tr><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td colspan="4">←i1此时执行完毕</td></tr><tr><td>i2</td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td colspan="3">←i2此时执行完毕</td></tr><tr><td>i3</td><td></td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td colspan="3"></td></tr><tr><td>i4</td><td></td><td></td><td></td><td>IF</td><td>ID</td><td>EX</td><td colspan="3"></td></tr><tr><td>i5</td><td></td><td></td><td></td><td></td><td>IF</td><td>ID</td><td colspan="3"></td></tr><tr><td>i6</td><td></td><td></td><td></td><td></td><td></td><td>IF</td><td colspan="3"></td></tr></table>

## 2. 适合流水线的指令集特征

○指令长度尽量一致：有利于简化取指令和指令译码操作，如果指令长度不等，取指令部件会变得更复杂，也不利于指令译码

○指令格式尽量规整：尽量保证源操作数寄存器的位置相同，有利于在指令未译码时就可以读取寄存器操作数

○采用load/store型指令风格：

○指的是指令集中只有load指令和store指令能访问存储器，其他指令一律不能访问

○load用于将数据从存储单元读出并装入寄存器(如MIPS中的lw指令)

○store指令用来把寄存器的内容写入存储单元

○通过这种指令风格可以把load/store指令的地址计算和运算指令的执行步骤规整在同一个流水段中，有利于减少操作步骤，以规整流水线

○数据和指令在存储器中要“对齐”存放：能够使所需数据在一个流水段内就能从存储器中得到

## 3. 指令流水线的实现

<table><tr><td>指令</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>时钟周期</td></tr><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td><td></td><td></td><td></td></tr><tr><td>i2</td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td><td></td><td></td></tr><tr><td>i3</td><td></td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td><td></td></tr><tr><td>i4</td><td></td><td></td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td></tr></table>

○设时钟周期为 $\Delta t$ ，一条k段流水线完成n个任务所需的时间为 $T = (k + n - 1)$ $\Delta t$

## ①运算类指令

○IF：根据PC从指令Cache/寄存器堆取指令至IF/ID流水线寄存器

$\bigcirc$ ID：从寄存器堆取出操作数至ID/EX流水线寄存器

○EX：运算，将结果存入EX/MEM流水线寄存器

○MEM: 空段

○WB：将运算结果写回寄存器

## ②LOAD指令

○IF：根据PC从指令Cache/寄存器堆取指令至IF/ID流水线寄存器

○ID：从基址寄存器中取值至ID/EX流水线寄存器，将偏移量的值放入imm

○EX：运算，得到有效地址，存入EX/MEM流水线寄存器

○MEM：根据地址从主存单元/数据Cache中取数并放入MEM/WB流水线寄存器

○WB：将读出的数据写回寄存器

## ③STORE指令

○IF：根据PC从指令Cache/寄存器堆取指令至IF/ID流水线寄存器

$\bigcirc$ ID：将基址寄存器中的值以及要写的数据送至ID/EX流水线寄存器，将偏移量的值放入Imm

○EX：运算，得到有效地址，存入EX/MEM流水线寄存器，将ID/EX流水线寄存器中要写的数据再送入EX/MEM流水线寄存器

○MEM：取出要写的数据并写入主存单元/数据Cache

○WB: 空段

## ④条件转移指令

○IF：根据PC从指令Cache/寄存器堆取指令至IF/ID流水线寄存器

○ID: 将要进行比较的两个数送至ID/EX流水线寄存器, 将偏移量的值放入imm

○EX: 运算，比较两个数

○MEM: 将目标PC值写回PC

○WB: 空段

## ⑤无条件转移指令

OIF：根据PC从指令Cache/寄存器堆取指令至IF/ID流水线寄存器

OID: 将偏移量的值放入imm

OEX: 将目标PC值写回PC

OMEM: 空段

OWB: 空段

## 4. 流水线冒险

## ①结构相关

○当指令在并行执行过程中，不同指令争用同一功能部件产生资源冲突时产生的

○可以采用两种方法解决结构相关：

○规定一个部件每条指令只能使用一次，只能在特定阶段使用

○通过设置多个独立的部件避免资源冲突

②数据相关

\- 流水线中的各条指令因重叠操作，可能改变对操作数的读写访问顺序，在按序流动的流水线中，只可能出现RAW相关
- 设指令在指令前执行，根据指令间对同一寄存器读和写操作的先后次序关系，数据相关冲突可分为：

○写后读RAW相关：指令j试图在指令i写回寄存器前就读出该寄存器内容，导致指令j错误地读出该寄存器旧的内容

○读后写WAR相关：指令j试图在指令i读出寄存器之前就写回该寄存器，导致指令i错误地读出该寄存器新的内容

○写后写WAW相关：指令j试图在指令i写回寄存器就写回该寄存器，导致写的先后次序被颠倒，就会错误地使由指令i写入的值成为该寄存器的内容

○解决RAW数据冒险：

○插入空操作指令/插入气泡：在编译时预先插入空操作指令nop/硬件阻塞

![](images/p02_b515960204fb993e7f0421287d7f50086cfc325a2d2272000edc6877225f8860.jpg)

![](images/p02_3056ba07fc3d3dc08b1caaf654ef42efed9f614653460b54bc1a9c04dfe2743b.jpg)

○定向技术（旁路技术、专用通路技术）：将数据通路中生成的中间数据直接转发到ALU的输入端

![](images/p02_e8df93bc52a9def7503e987a5c4dffeeee5bf5e5a0c5aa9de7b4ffc7d27eac27.jpg)

○load-use冒险：前一条指令为访存并将数据存储到寄存器，后一条指令需要使用该数据

○ID阶段检测到冒险后会做三件事：

把ID/EX流水段的控制信号清零，而不是把译码得到的控制信号给EX

○保持IF/ID流水段寄存器的值不变，而不送入当时取出的指令

○保持PC值不变，这样阻塞一个时钟周期后load的下下一条指令可以正常再取指一次○解决方法（使用转发技术+阻塞）：

<table><tr><td>指令</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>时钟周期</td></tr><tr><td rowspan="2"> $R[S8] \leftarrow M[R[S5]]$ </td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td colspan="4"></td></tr><tr><td></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td colspan="4">WB</td></tr><tr><td rowspan="2">beq S4,S8,23</td><td>i3</td><td></td><td>IF</td><td>阻塞</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td></td><td></td><td></td><td>阻塞</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr></table>

## ③控制相关

○遇到改变指令执行顺序的情况，如执行转移、调用或返回指令时，会改变PC值，造成断流，引起控制相关
○解决方法：

○对转移指令进行分支预测，尽早生成转移目标地址

○预取转移成功和不成功两个控制流方向上的目标指令

○加快和提前形成条件码

○提高转移方向的猜准率

## 5. 流水线性能

## 吞吐率

○吞吐率是指单位时间内流水线所完成指令或输出结果的数量

○设n为任务数，Tk为处理完n个任务的总时间，k为流水线的段数，Δt为时钟周期：

○流水线吞吐率的基本公式：

$$
T P = \frac {n}{T k}
$$

○在理想流水线中，一条k段流水线能在 $k+n-1$ 个时钟周期完成n个任务，此时流水线的吞吐率：

$$
T P = \frac {n}{(k + n - 1) \Delta t}
$$

○连续输入任务数n→∞时，最大吞吐率TPmax=1/Δt

②加速比S

○加速比是指完成同一批任务，不用流水线和使用流水线所用的时间之比

○设T0表示不用流水线的总时间，Tk表示使用流水线的总时间，k为流水线的段数， $\Delta t$ 为时钟周期：

○加速比的基本公式：

$$
S = \frac {T 0}{T k}
$$

○一条k段流水线完成n个任务所需的时间为Tk=（k+n-1）Δt，顺序执行n个任务时所需的总时间TO=knΔt，代入上式得：

$$
S = \frac {k n \Delta t}{(k + n - 1) \Delta t} = \frac {k n}{k + n - 1}
$$

○连续输入任务数 $n\rightarrow\infty$ 时，最大加速比Smax=k

## 6. 流水线中的多发技术

①超标量技术

<table><tr><td colspan="7">指令</td><td>时钟周期</td></tr><tr><td> $i_1$ </td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td rowspan="2"></td><td rowspan="4"></td></tr><tr><td> $i_2$ </td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr><tr><td> $i_3$ </td><td rowspan="4"></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr><tr><td> $i_4$ </td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr><tr><td> $i_5$ </td><td rowspan="2"></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr><tr><td> $i_6$ </td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr></table>

○每个时钟周期内可同时并发多条独立指令，即以并行操作方式将两条或两条以上的指令编译并执行

○要求处理机中配置多个功能部件和指令译码电路，以及多个寄存器端口和总线，以便能实现同时执行多个操作，此外还要编译程序决定哪几条相邻指令可以并行执行

○理想状态下，采用超标量流水线技术CPU的CPI可以<1

②超流水线技术

<table><tr><td>指令</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i1</td><td rowspan="2">IF</td><td rowspan="2">ID</td><td rowspan="2">EX</td><td rowspan="2">Mem</td><td rowspan="2">WB</td><td></td></tr><tr><td>i2</td><td></td></tr><tr><td>i3</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i4</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i5</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i6</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr></table>

\- 将一些流水线寄存器插入到流水线段中，好比将流水线再分段，使流水线的处理器周期比普通流水线的处理器周期短
- 与超标量计算机一样，硬件不能调整指令的执行顺序，靠编译程序解决优化问题

③超长指令字技术

![](images/p02_211c82ab48e95c94dd29e6e7a2dac41d09c8c092369bc9e8a8943edbeb65c479.jpg)  
○由编译程序在编译时挖掘出指令间潜在的并行性，把多条能并行的指令组合成一条具有多个操作码字段的超长指令  
○具有更高的并行处理能力，但对优化编译器的要求更高，对cache容量要求更大

## 5.7 多处理器的基本概念

## 1. 单指令流单数据流SISD

○计算机中仅包含一个处理器和一个存储器

○处理器按指令流规定的顺序串行执行指令

OSISD一般设置多个功能部件并采用多模块交叉方式组织存储器，以便使用指令流水线

## 2. 单指令流多数据流SIMD

○计算机中由一个指令控制部件和多个处理单元组成

○每个处理单元执行同一条指令，单处理的数据不同

○SIMD处理for循环时最高效，使用case/switch语句时效率最低

## 3. 多指令流单数据流MISD

○同时执行多条指令，处理同一个数据，实际上不存在这种计算机

## 4. 多指令流多数据流MIMD

○同时执行多条指令分别处理多个不同的数据

OMIMD分为：

○多计算机系统：每个计算机都有私有存储器和独立的主存地址空间，不能通过存取指令访问不同结点的私有存储器，而是需要通过消息传递进行数据传输

○ 多处理器系统：即共享存储多处理器系统SMP，具有共享的单一地址空间，通过存取指令来访问系统中的所有存储器

## 5. 向量处理器

○SIMD的变体，是实现了直接操作一维数组指令集的CPU

○将存储器中收集的一组数据按顺序放到一组向量寄存器中，以流水线的方式对它们依次操作，最后将结果写回寄存器

## 6. 细粒度多线程

○多个线程之间轮流交叉执行指令，这些指令是不相关的，可以乱序并行执行

○处理器能在每个时钟周期切换线程

## 7. 粗粒度多线程

○仅在一个线程出现较大开销的阻塞时才切换线程

○当流水线发生阻塞时，必须清除被阻塞的流水线，新线程的指令开始执行前需要重载流水线，因此线程切换的开销大于细粒度多线程

## 8. 同时多线程

○在实现指令级并行的同时实现线程级并行，即在同一个时钟周期中发射多个不同线程中的多条指令执行

## 9. 多核处理器

○将多个处理单元集成到单个CPU中，每个处理单元称为一个核

○每个核可以私有Cache或共享同一个Cache

○所有核对称且共享主存储器

## 10. 共享内存多处理器SMP

○具有共享的单一物理地址空间的多处理器

\- 处理器通过存储器中的共享变量互相通信，所有处理器都能通过存取指令访问任何存储器的位置

OSMP分为：

○统一存储访问多处理器UMA：

○每个处理器对所有存储单元的访问时间大致相同

○根据处理器与共享存储器之间的连接方式，分为基于总线、基于交叉开关网络和基于多级交换网络连接等几种处理器

○非统一存储访问多处理器NUMA:

○某些访存请求比其他的快，具体取决于哪个处理器提出了访问请求以及访问哪个字

○处理器中不带高速缓存时，被称为NC-NUMA；带有一致性高速缓存时，被称为CC-NUMA

## 6 总线

## 1. 基本概念

○总线是连接多个部件的信息传输线，是各部件共享的传输介质

○当多个部件与总线相连时，如果出现两个/两个以上的部件同时向总线发送信息，势必导致信号冲突，传输无效，因此在某一时刻内，只允许一个部件向总线发送信息，而多个部件可以同时从总线接受相同的信息

○总线并不是一根线，而是由许多传输线或通路组成

## 2. 总线的分类

①片内总线

○指CPU内部的总线

○CPU芯片内部的部件都由片内总线相连接

②系统总线

○指CPU、主存、IO设备各大部件之间的信息传输线，分为三类：

○数据总线：用来传输各功能部件之间的数据信息，它是双向传输总线，其位数与机器字长、存储字长有关

○地址总线：用来指出数据总线上的数据在主存单元的地址或IO设备的地址，地址总线上的代码用来指明CPU欲访问的存储单元或IO端口的地址，由CPU输出，单向传输。地址线的位数与存储单元的个数有关，若地址线为m根，对应的存储单元个数为 $2^{\mathrm{m}}$

○控制总线：用来发出各种控制信号，对于控制总线总体来说，它是双向的

③通信总线

○用于计算机系统之间或计算机系统与其他系统之间的通信

## 3. 总线的性能指标

○总线宽度：通常是指数据总线的宽度

○总线带宽：可理解为总线的数据传输速率，即单位时间内总线上传输数据的位数，通常用每秒传输信息的字节数来衡量

○时钟同步/异步：总线上的数据与时钟同步工作的总线称为同步总线，与时钟不同步工作的总线称为异步总线

○总线复用：一条信号线上分时传送两种信号

○信号线数：地址总线、数据总线、控制总线三种总线数的总和

○总线控制方式：包括突发工作、自动配置、仲裁方式、逻辑方式、计数方式等

○其他指标：如负载能力、电源电压、总线宽度能否扩展等

## 4. 总线事务

○指从请求总线到完成总线使用的操作序列，它是一个总线周期中发生的一系列活动

○总线事务常常包括：

○请求阶段：主设备发出总线传输请求并获得总线控制权

○仲裁阶段：总线仲裁机构决定将下一个传输周期的总线使用权授予某个申请者

○寻址阶段：主设备通过总线给出要访问的从设备地址以及有关命令，启动从模块

○传输阶段：主模块和从模块进行数据交换，可单向/双向进行数据传送

○释放阶段：主模块的有关信息均从系统总线上撤除，让出总线使用权

○突发（猝发）传送方式：能进行连续成组数据的传送，其寻址阶段发送的是连续数据单元的首地址，在传输阶段传送多个连续单元的数据，每个时钟周期可传送一个字长的信息，但不释放总线，直到一组数据全部传送完后再释放总线

$$
\text {不支持突发送地址准备数据发送数据送地址准备数据发送数据}
$$

## 5. 总线传输周期r

○存储器准备好数据后，完成一次数据传输所需的时间

![](images/p02_6fe9764b86393bf66edaca3da289cb4e4a0d0cc05077f6c574887005d3e304b1.jpg)

## 6. 总线定时

## ①同步定时方式

○系统采用一个统一的时钟信号来协调发送和接收双方的传送定时关系

○在同步定时中，所有的操作（如数据、地址的发送和接收）都与这个时钟信号的边沿（通常是上升沿或下降沿）同步进行，这意味着数据传输的开始、执行和结束都严格按照时钟周期进行，所有设备必须在规定的时钟周期内完成它们的操作

○适用于总线长度较短且总线所接部件的存取时间比较接近的系统

②异步定时方式

○没有统一时钟和固定的时间间隔，完全依靠传送双方相互制约的握手信号实现定时控制

○分类:

○不互锁方式:

○主设备发出请求信号后，不必等到接到从设备的回答信号，而是经过一段时间便撤销请求信号

○从设备在接到请求信号后，发出回答信号，并经过一段时间后自动撤销回答信号

○半互锁方式：

○主设备发出请求信号后，必须在接到从设备的回答信号后才撤销请求信号

○从设备在接到请求信号后，发出回答信号，而不必等待获知主设备的请求信号已经撤销，而是隔一段时间后自动撤销回答信号

## ○全互锁方式：

○主设备发出请求信号后，必须在从设备回答后才撤销请求信号

○从设备发出回答信号后，必须在获知主设备请求信号已撤销后，再撤销其回答信号

## 7 输入输出系统

## 7.1 IO接口

## 1. 基本概念

![](images/p02_b3e5cfc847baef56a4afab772ac32ba0d462af107ae72f9f69742accc9c9e4cd.jpg)

$\bigcirc$ I/O接口指主机与I/O设备之间设置的一个硬件电路及其相应的软件控制，在主机侧通过IO总线与内存、CPU相连 $\bigcirc$ 数据线：

○使用数据线在数据缓冲寄存器与内存或CPU的寄存器之间进行数据传送

○接口和设备的状态信息被记录在状态寄存器中，通过数据线将状态信息送到CPU，以供查用

○CPU对外设的控制命令也通过数据线传送，一般将其送到IO接口的控制寄存器

○因为状态寄存器和控制寄存器传送方向相反，CPU对它们的访问时间一般都是错开的，所以有的IO接口将它们合而为一

○地址线：

○用于给出要访问的IO接口中寄存器的地址，它和读/写控制信号一起被送到IO接口中的控制逻辑部件中

\- 其中地址信息用以选择和主机交换数据的寄存器，通过控制线传来的读/写控制信号也有可能参与地址译码
- 控制线：

○控制线中还有一些仲裁信号和握手信号等也可被IO接口使用，IO接口中的IO控制逻辑还要能对控制寄存器中的命令字进行译码

○将得到的控制信号通过外设界面控制逻辑送外设，同时将数据缓冲寄存器的数据发送到外设或从外设接收数据到数据缓冲寄存器

○数据线、地址线、控制线都是双向的，因为如果某个I/O接口能作为数据通信的主控设备（如DMA控制器），那么它就可以发起总线事务并控制总线进行数据传送，控制线上的控制信号由它决定，它的地址线方向是输出

## 2. IO端口

○指接口电路中的一些寄存器，这些寄存器分别用来存放数据信息、控制信息和状态信息，相应的端口分别称为数据端口、控制端口和状态端口

$\bigcirc$ I/O端口要想被CPU访问，就必须对各个端口进行编号，每个编号对应一个端口地址，编址方式有两种：

○统一编址：把I/O端口当作存储器的单元进行地址分配，这种方式CPU不需要设置专门的I/O指令，用统一的访存指令就可以访问I/O端口

○独立编址：I/O端口的地址空间和主存地址空间是两个独立的地址空间，因而无法从地址码的形式上区分，需要设置专门的I/O指令来访问I/O端口

## BOK408-计算机组成原理知识点速查手册

## 7.2 IO方式

## 1. 程序查询方式

○通过程序来定时或持续查询接口状态

信息交换的控制完全由CPU执行程序实现，接口中设置一个数据缓冲寄存器和一个设备状态寄存器。主机进行I/O操作时，先发出询问信号，读取设备的状态并根据设备状态决定下一步操作究竟是进行数据传送还是等待

O CPU与I/O串行工作，且I/O时进程不会被阻塞（因为CPU一直没有离开当前进程）

○工作流程：

○CPU执行初始化程序，并预置传送参数

○向I/O接口发出命令字，启动I/O设备

○从外设接口读取其状态信息

○CPU不断查询I/O设备状态，直到外设准备就绪

○传送一次数据

○修改地址和计数器参数

○判断传送是否结束，若未结束转第三步，直到计数器为0

○两种查询方式：

○独占查询：一旦设备被启动，CPU就一直持续查询接口状态，CPU花费 $100\%$ 的时

![](images/p02_27801afda3038f834feb524edfc6662f7ae6049a1d4c2315baab1c4f79eaf5f3.jpg)

间用于IO操作，此时外设和CPU完全串行工作

○定时查询：CPU周期性地查询接口状态，每次总是等到条件满足才进行一个数据的传送，传送完成后返回到用户程序，定时查询的时间间隔与设备的数据传输速率有关

## 2. 程序中断方式

![](images/p02_c54749494737a8d10e55ce959df43f5b81fce2243fda93f0d5d2ac8a8c87f5ad.jpg)

## ①思想

○CPU在程序中安排好在某个时机启动某台外设，然后CPU继续执行当前的程序

一旦外设完成数据传送的准备工作，就主动向CPU发送中断请求，请求CPU为自己服务

○在可以响应中断的条件下，CPU暂时中止正在执行的程序，转去执行中断服务程序为外设服务，在中断服务程序中完成一次主机与外设之间的数据传送

○传送完成后，CPU返回原来的程序

## ②中断请求

○中断系统会对每个中断源设置中断请求标志触发器，当其状态为1时表示该中断源有请求

○这些触发器组成中断请求标记寄存器，该寄存器可集成到CPU中，也可分散在各个中断源中

○可屏蔽中断通过INTR线发出，不可屏蔽中断通过NMI线发出

## ③中断响应判优

○DMA请求>不可屏蔽中断（此处有争议，真题暂未对比过这两种请求的优先级）>硬件故障>软件中断>可屏蔽中断

○中断优先级包括响应优先级和处理优先级，响应优先级在硬件线路上是固定的，处理优先级可利用中断屏蔽技术动态调整，以实现多重中断

## ④中断响应过程（中断隐指令）

○关中断

○保存断点：

○将PC和PSW的内容保存在栈或特定寄存器中

○通常情况下，异常的断点是当前指令的地址（自陷除外），中断的断点则是下一条指令的地址
○引出中断服务程序：识别中断源（硬件向量法/软件查询法），将对应的服务程序入口地址送入程序计数器PC
○中断响应的条件：必须同时满足3个条件，CPU才会响应中断

○CPU处于开中断

○至少要有一个未被屏蔽的中断请求

○当前指令刚执行完

## ⑤识别中断源

○软件查询法：

○CPU设置一个异常状态寄存器，用于记录异常原因

\- 操作系统使用一个统一的异常/中断查询程序，按优先级顺序查询异常状态寄存器，以检测异常和中断类型，先查询到的先被处理，然后转到内核中相应的处理程序

○硬件向量法：

○每个中断都有一个唯一的类型号，每个中断类型号都对应一个中断服务程序，每个中断服务程序都有一个入口地址（即中断向量）

○系统中的全部向量会集中存放到存储器的某个区域内，这个存储区叫做中断向量表

○CPU响应中断后，通过识别中断源获得中断类型号，然后据此计算出对应中断向量的地址，再根据该地址从中断向量表中取出中断服务程序的入口地址，并送入PC，以转而执行中断服务程序

## ⑥多重中断和中断屏蔽字技术

○1表示屏蔽该中断源的请求，0表示可以正常申请

○若中断优先级为A>B>C>D，则中断源对应的中断屏蔽字为：

<table><tr><td></td><td>A</td><td>B</td><td>C</td><td>D</td></tr><tr><td>中断源A</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>中断源B</td><td>0</td><td>1</td><td>1</td><td>1</td></tr><tr><td>中断源C</td><td>0</td><td>0</td><td>1</td><td>1</td></tr><tr><td>中断源D</td><td>0</td><td>0</td><td>0</td><td>1</td></tr></table>

## ⑦中断处理过程

○前三步皆为硬件自动完成的中断隐指令阶段，之后为软件处理的中断服务程序

○单重中断：

\- 关中断
- 识别中断源
- 保存断点
- 保护现场
- 执行中断服务程序
- 恢复现场
- 开中断
- 中断返回

○多重中断:

\- 关中断
- 识别中断源
- 保存断点
- 保护现场和屏蔽字
- 开中断
- 执行中断服务程序
- 关中断
- 恢复现场和屏蔽字
- 开中断
- 中断返回

## 3. DMA（直接存储器存取）方式

## ①思想

○主存和DMA接口之间有一条直接数据通路，DMA传送时，CPU让出总线控制权，由DMA控制器控制总线，通过“挪用”一个主存周期完成和主存之间的一次数据交换，或独占若干个主存周期完成一批数据的交换

ODMA方式传送数据不需要经过CPU，I/O与主机并行工作，程序和传送并行工作

○主要用于磁盘等高速设备数据传送

②DMA控制器

系统总线  
![](images/p02_d8acc6ce270c1b288d645c0d11f470f39eb976b3fac337a96ee76349d0891410.jpg)

## ○功能：

○接收外设发出的DMA请求，并向CPU发出总线请求

○CPU响应并发出总线响应信号，DMA接管总线控制权，进入DMA操作周期

○确定传送数据的主存单元地址及长度，并自动修改主存地址计数和传送长度计数

○规定数据在主存和外设间的传送方向，发出读写等控制信号，执行数据传送操作

○向CPU报告DMA操作结束

## ○结构：

○主存地址计数器：存放要交换数据的主存地址

○传送长度计数器：记录传送数据的长度，计数溢出时，数据即传送完毕，自动发中断请求信号

○数据缓冲寄存器：暂存每次传送的数据

○DMA请求触发器：每当I/O设备准备好数据后，给出一个控制信号，使DMA请求触发器置位

○控制/状态逻辑：由控制和时序电路及状态标志组成，用于指定传送方向，修改传送参数，并对DMA请求信号、CPU响应信号进行协调和同步

○中断机构：当一个数据块传送完毕后触发中断机构，向CPU提出中断请求

## ③DMA的传送方式

○停止CPU访存：

○当I/O设备有DMA请求时，由DMA控制器向CPU发送一个停止信号，使CPU脱离总线，停止访问主存，直到DMA传送一块数据结束

○数据传送结束后，DMA控制器通知CPU可以使用主存，并把总线控制权还给CPU

## ○周期挪用：

○I/O设备有DMA请求时，CPU不在访存，此时I/O的访存请求与CPU未发生冲突

○I/O设备有DMA请求时，CPU正在访存，此时必须等待存取周期结束后，CPU再将总线占有权让出

$\bigcirc I / O$ 和CPU同时请求访存，出现访存冲突，此时CPU要先暂时放弃总线占有权，此时由I/O设备挪用一个或几个存取周期，传送完一个数据后立即释放总线，是一种单字传输方式

## ○DMA与CPU交替访存：

○适用于CPU工作周期比主存存取周期长的情况

○可将一个CPU周期分为C1和C2两个周期，其中C1专供DMA访存，C2专供CPU访存

○这种方式不需要总线使用权的申请、建立和归还过程，总线使用权是通过C1和C2分时控制的

## ④DMA的传送过程

○DMA控制器的初始化（预处理）：

○准备内存区：若是从外设输入数据，则进行内存缓冲区的申请，对缓冲区初始化；若是输出数据到外设，则在内存准备好数据1

○设置传送参数：执行输入输出指令来测试外设状态，并对DMA控制器设置各种参数

○发送“启动DMA传送”命令，然后调度CPU执行其他进程

## ○DMA数据传送：

○CPU预置好DMA传送参数并发送“启动DMA传送”命令后，就把数据传送的工作交给了DMA控制器，整个DMA传送过程中不再需要CPU参与

○DMA控制器给出内存地址，读写线发命令，数据线给数据，每完成一个数据传送，字计数值减1并修改主存地址，字计数器位0时完成所有IO操作

○在DMA传输中，宏观上以数据块为单位进行传送，即一次总线请求对应一次数据块传输，但微观实现上，DMA寄存器的宽度通常只有一个字，因此一个数据块会被分解为多个字依次传输，整个过程由字计数器负责控制，确保完成完整的数据块传送

## ○DMA结束处理（后处理）：

○字计数器=0，则发出“DMA结束”中断请求信号给CPU，转入中断服务程序，做一些数据校验等后处理工作

---

<!-- 分块 03: p167-224 -->

![](images/p03_e4b21231fbf5390a5ee831f7b830f7d63dd7202c8c3b14cae48f0a9c6261f57f.jpg)

## 协议，服务，接口

![](images/p03_d2e771386321646c43fc8ee3bddc6b695bb0daa1b4c2aad0488edfceb46d4aaa.jpg)

## ISO10S25TCP12P

![](images/p03_780ec8dfa1033bc76d60ec0423eb58476188a8ae4e5a436688de5b59f02ae06e.jpg)  
加强物理层传输原始比特流的功能，将物理层提供的可能会错的物理连接改造为逻辑上无差错的多对链接路

![](images/p03_1140efc277012dc576eb80a2b83415d2200300a1eee6fd1c29c526f7c788fb35.jpg)

![](images/p03_2ca5926ed274eb8fe8ef0004dc30fe3ceb8dc49556539b88470e5493e0b3ad6f.jpg)

<table><tr><td colspan="3">ISO/OSI和TCP/IP对比</td></tr><tr><td></td><td>ISO/OSI</td><td>TCP/IP</td></tr><tr><td>网络层</td><td>无连接+面向连接</td><td>无连接</td></tr><tr><td>传输层</td><td>面向连接</td><td>无连接+面向连接</td></tr><tr><td>我的评价是</td><td>弱智care低层</td><td>天才往往更care更高的传输层,所以提供了两种连接方式</td></tr></table>

![](images/p03_06d5382c647e7b00e129a32037bb0b45362d9aa80d81980e7b344a9e43c98f03.jpg)

$$
n - S D U + n - P C I = n - P D U = (n - 1) - S D U
$$

![](images/p03_e49ae4ade7128a2feee43ae587cdb9408259bb54ce3546e20fcaeafe4aa781a1.jpg)

Q. 端到端通信和点到正通信的区别?

物理层
本文尼米链路层 → 通信子网→为主机提供总又总服务
网络层

传输层 → 为主机提供端到立即通信

用户程度向上

# 通信基础

## 1. 一些基本概念、

(1) 数据：传送信息的实体

(2) 信号: 辅对后的电气电磁表现, 辅对后传输过程中的存在形式.

(3)模拟数据(信号):连续变化的数据(信号)
数字数据(信号):取值仅允许为有限几个离散取值的数据(信号)

(4) 带行传输: 1 比特 1 比特接时间顺度传输
并行传输: 若中比特通过多来信道同时传输

(5) 33元: 同一个固定时长的信号波形表示一个k进制数字
133元可携带多比特的信息量

![](images/p03_5632cc0cab5cb888c0f0182144dc8381e4de60f7c70d39042effa48f7d648ad8.jpg)

<国中有4个33元,分为2类{电压为+5V
电压为-5V

设0代表-5,1代表+5⇒0100

![](images/p03_8d6a08889043f856d5257b4d4e56e6a2806313b7ba238d71e5a665f7aad5bc52.jpg)

$\leftarrow 7$ 个38元,分为4类 $\left\{  \begin{array}{l}  + 5 \rightarrow  {11} \\   + 3 \rightarrow  {10} \\   - 3 \rightarrow  {01} \\   - 5 \rightarrow  {00} \end{array}\right.$

$\Rightarrow 10110100011110$

## $\Rightarrow$ 若 $n$ 为被分为 $2^{n}$ 类,则一个 $n$ 为元由 $n$ 化体式

(6) 350元传输速率 (波特率): 1 种能发送多少个350元/脉冲信号

(7)信息传输速率(比特率):1种能发送多比特率.

⇒ 一个3子元携带16bit → 比持率 = 波持率
一个3子元携带26bit → 比持率 = 2×波持率
一个3子元携带n6bit → 比持率 = n×波持率(8) 基带信号: 将数字信号和用两种不同的电化表示,
基带传输: 把基带信号送到数字信道上传输
宽带信号: 将基带信号进行调制后形成的当负分复用模拟信号
宽带传输: 把宽带信号送到模拟信道上传输

(9) 信道的极限容量 = 信道的最高功元传输速率 / 信息传输速率.

(10) 单向通信: 单方向通信无交互, 仅需一条信道
单双2通信: 任何一方不能同时发送1接收, 需两本信道
全双2通信: 双方可同时发送1接收信息, 需两本信道

(11) 带宽: 单位时间内从网后来一点到另一点所能通过的最高较短率, 单位b/s.

2. 弥奎斯特定理

带宽

理想信道下的极限数据传输速率= $2\mathrm{W}\log_{2}\mathrm{V}\left(\mathrm{b}/\mathrm{s}\right)$

极限23元传输速率上限为2W 33元可分V类

(1)35元传输速率有上限,若起过此上限,就会出现严重的时间干扰.

(2) 带宽越高, 就可用更高速率进行了3元的有效传输.

(3)存氏准则仿为58元体车速率的限制,并未对信息传输速率给出限制,即未对一个33元可以对应多五个十二进制位值的限制.

## ⇒要想提高数据传输速率,12秒设法使每个8字元携带更多比特

3.香浓处理

信通所传输信号的平均功率

信道的极限数据传输速率= $W\log_{2}(1+\sin7)(61s)$

一个比值
个没有单位

带宠

信道内部的高其功噪声功率

信噪比=10log10(S/N)(dB)

(1) 带宽/信噪比越大, 信息的权限传输速率越高

(2)对一定的传输带宽和一定的信噪比,信息传输速率的上报确定

(3) 只要信息传输速率低于信道的极限传输速率, 就能找到某种方法来实现无差错传输.

(4)香浓纹理得出的是不及阻,实际能达到的传输速率比它低不少.

→不仅考虑到了带宽，也考虑到了信噪比

$\Rightarrow$ 则则说明一个轻元对应的二进制位为 $2$ 有限

4. 编号与周利
↓ → 并又后→模拟信号
数据后→数字信号

## (1) 数字数据编码为数字信号

用于基带传输中,即在基本不改变数字数据信号频率的情况下,直接传输和数字信号.

![](images/p03_0d457a441c6e074644099f028dba4ea876399da769e9349f57c6840986c3e159.jpg)  
图2.2 常用的数字数据编码

![](images/p03_fa1ca91dbd7c562fd11d718df4d79a04bbed403db7ff526f340a1b64608ef604.jpg)

(2)数字数据调制与模拟信号

发送端: 移字信号 $\frac{调制技术}{调制技术} > 模拟信号$ 接收端: 模拟信号 $\frac{调制技术}{调制技术} > 移字信号$

![](images/p03_fcf9da3b0546fcd8d8f165cb7df6f193fb59d793c3b0999a2dc69dbf380c6b64.jpg)  
图2.3 数字调制的三种方式

![](images/p03_ef584613de8370ef33691e06243ea6eec46f978cc08eef9c76a20cc06c6a3d22.jpg)

(3)模拟并对剧篇的为并与信号

![](images/p03_e4a6743c477417997e1e7137ee336f84dd3dec4ca187be1911f4065077cfa826.jpg)

(4) 模拟数据调制为模拟信号

## 电话交项、报文交换、分组交项

![](images/p03_46a7a207920d4a4c48236acc95fe7cb54698fc5280e02acfb7ba8f12faa0b8a3.jpg)

33.【2010 统考真题】在右图所示的采用“存储-转发”方式的分组交换网络中，所有链路的数据传输速率为 100Mb/s，分组大小为 1000B，其中分组头大小为 20B。若主机 H1 向主机 H2 发送一个大小为 980000B 的文

![](images/p03_7c73328f0db2fb2071d362d5ca8b83d7c46530b062368994435a74aa2c6ecd66.jpg)

件, 则在不考虑分组拆装时间和传播延迟的情况下, 从 H1 发送开始到 H2 接收完为止, 需要的时间至少是 (   )。
A. 80ms
B. 80.08ms
C. 80.16ms
D. 80.24ms

H1到H2的路径中，至少包含两个路由器，也就是要经过两次转发，如图所示。

![](images/p03_56c6f38a6068ecd49ee49d7254baf6a835ed5a26692d1e05daf04402ee3f3f5e.jpg)

$$
\begin{array}{r l r} = \frac {1 0 0 0 B}{1 0 0 M b / s} \times \frac {9 8 0 0 0 0 B}{1 0 0 0 B - 2 0 B} + \frac {1 0 0 0 B}{1 0 0 M b / s} \times 2 & = 8 0. 1 6 m s \\ \text {一个分组 发送时延} & \text {构成发送文件 的分组数量} & \text {一个分组 转发时延} \quad \text {转发次数 (路由器数量)} \end{array}
$$

36.【2013 统考真题】主机甲通过 1 个路由器（存储转发方式）与主机乙互联，两段链路的数据传输速率均为 $10 \mathrm{Mb} / \mathrm{s}$ ，主机甲分别采用报文交换和分组大小为 $10 \mathrm{kb}$ 的分组交换向主机乙发送一个大小为 $8 \mathrm{Mb} (1 \mathrm{M} = 10^{6})$ 的报文。若忽略链路传播延迟，分组头开销和分组拆装时间，则两种交换方式完成该报文传输所需的总时间分别为（D）
A. $800 \mathrm{~ms} 、 1600 \mathrm{~ms}$ B. $801 \mathrm{~ms} 、 1600 \mathrm{~ms}$ C. $1600 \mathrm{~ms} 、 800 \mathrm{~ms}$ D. $1600 \mathrm{~ms} 、 801 \mathrm{~ms}$

流水线: $T=$ 分组数×发送的延+ $\left(\text{分组数}-1\right)\times$ 发送的延

## 并又子后千反

## 1. 定义

应立端系统中实现的高层协议先把报文指成若干带有房号的教材后单元，并在网络层加上地比等轻松信息后形成教材后预分组。

中间法正分组很短一段时间,找到最佳路由后,尽快转发每个例且.不同的分组可起不同路径,按不同顺序到还.

## 2. 原理

![](images/p03_8d5e0592f3699f3250baa9d881c60f960c0eda01129e2450e094a3260c9b6718.jpg)

3. 特无

(1) 无带建立连接.

(2) 尼最大努力交付.

(3) 不保证并应到还.

(4) 发送的分组中包括发送端和接收端的完整地址.

(5) 通信量较大或发生闭塞时,交换焦点可根据情况丢弃分且.

(6) 网民具有冗余路径, 每个交换法正出现故障时的相应地更新转发表.

(2)收发双方不独占某弃链路，资源利用率高.

<table><tr><td colspan="3">数据报与虚电路</td></tr><tr><td></td><td>数据报</td><td>虚电路</td></tr><tr><td>建立连接</td><td>×</td><td>√</td></tr><tr><td>目的地址</td><td>每个分组都有完整的目的地址</td><td>仅在建立连接阶段使用,之后每个分组使用长度较短的虚电路号</td></tr><tr><td>路由选择</td><td>每个分组独立地进行路由选择和转发</td><td>属于同一条虚电路的分组按照同一路由转发</td></tr><tr><td>分组顺序</td><td>不保证有序</td><td>保证有序</td></tr><tr><td>可靠性</td><td>不保证可靠通信</td><td>保证可靠通信</td></tr><tr><td>差错处理和流量控制</td><td>由用户主机进行流量控制,不保证数据报的可靠性</td><td>由分组交换网络负责,也可由用户主机负责</td></tr><tr><td>对网络故障的适应性</td><td>出故障的结点丢失分组,其他分组路径选择发生变化时可以正常传输</td><td>所有经过故障结点的虚电路均不能正常工作</td></tr></table>

# 虚电足石

## 1. 定义

(1) 在分且发总之前，在发总方和接收方建立一条逻辑上相连的虚电路，并且一旦建立连接，就固定了虚电路所对应的物理路径。

(2) 立布系统每次建立虚电路时, 选择一个从未用过的虚电路号分压法该虚电路, 以区别于本系统中的其他虚电路.

(3)每个分组要有分组号、校验和拉制信息,还要有它通过的虚电符号.

(4)虚电路网话中的每个法点上都维持着一张虚电路表,表中记录了每一个打开的虚电路的信息,包括在接收链路和发送链路上的虚电路号,前一法点和下一法点的认识.这些信息在虚电路建立过程中确实.

(5) 数据的传输是双向进行的.

## 2. 原理

![](images/p03_c3e8712cc7441c39f62289464976a3b97d96758a74e9992b09c58ba6491e9c95.jpg)

## 3. 特殊

(1)适用于长时间、当负数的教后交换.

(2)虚体的路由选择体现化建立连接阶段,连接建立后就确定了传输路径.

(5) 提供可靠的通信服务, 保证分组有形到达. 又可以对两个数据端点的流量进行控制.

(4) 网层中期法正链路出现破坏, 偏电路遭到破坏.

![](images/p03_161e3415dc2cc8203f73830b4d70eacca45124c76ddc44eadbbef8217512b787.jpg)

物理层接口的特性  
![](images/p03_b016ab4fd6ef4c727756e6024a23331a9b1603c2b923cd07b076d8e676bf7843.jpg)

# 物理层设备

## 1. 中述器

(1)功能:将信号整形并放又再转发出去,以消除信号经过一段长段电缆后而产生的失真和衰减,使信号的波形和强度达到所需要的要求,进而扩大网信传输的距离

(2)原理：信号再生(而非简单放大) 放入器：放大模拟信号

(3) 结构: 中继器向两个端口, 并对后从一个端口输入, 再从另一个端口发出.

(4) 价值: 中迷器是扩大网球规模的最简单廉价的互联设备

(5)特性:①中继器的两端的网段部分是网段,而不是子网,使用中继器连接的几个网段仍是一个局域网.

②中继器不能连接两个具有不同速率的局域网.

③中继器两段的两段一定要使用同一个协议.

④中继器只能在规定规定期内进行有效作用,不能无限使用.

(6) 5-4-3 规则: 同 4 个中继器串联的 5 段通信介质只有 3 段可挂计算机.

## 2. 保诚器 Hub

(1) 实质 = 多位域的中谜器.

(2)功能: 在网络中只起信号放大和转发作用, 目的是扩大网络的传输范围, 而不具面信号的走向传送能力, 是一个标准的共享式设备.

(3) 原理: 一个端口受到信号后, Hub信号进行超形方程, 使其再生到发送时的状态, 紧接着转发到所有 (除输入端口) 处于工作状态的端口. 如果同时有两个以上端口输入, 邮陆输出的会产生冲突. 致使这些数据都无意义.

(4)特性: ①Hub的每个端口连接的网路部分是同一个网路的不同网段.

② Hub只能举办双工.

③ Hub不能分割冲突域.

④ 带宽为10Mb/s的Hub连8个计算机，每台实际带宽为1.25Mb/s.

![](images/p03_b37e4025869b7e636d3faaa7fb7deb4cab452a5586ebdd83510f6a025ff4222e.jpg)

## 组中员

之所以链路层要把比特自分成中负,是为了应出错的只重发出错的中负,而不必重发生部分数据.

首都和尾部用来区分帧，告诉接收站该帧任一串比特流中从哪里开始到哪里结束。

## 1. 字符计数法

在帧头部使用一个计数字段来不明帧内字特数,计数字段是提供的字节数包含自身所占用的一个字节.

![](images/p03_facbbd5c79c5e96f1429cc157761ebb86046d146a35738c3bcc032395bb04758.jpg)

## 2. 字符填充的首尾走界符法

使用特定字符来走界一帧的开始与结束.

SOH→表3中负的首部开始

EOT→表示中点的结束

ESC→使信息位中出现的特殊字符不被误判为中交的自尾走齐符,会任特殊字符前加ESC加以区分

![](images/p03_ec02661792c23221ac55f41d002c53c0486e7e5fd48bc2d943f1aa9d6a1e1039.jpg)

## 3. 零比特填充的首尾方程式法 (硬件实现)

使用一个特定的比特模式, 即 0111110 来尔总一帧的开始和结束.

为了不使信息位中出现的比特流0111110被误判为中负的首库形态，发送方的数对链足层底信息位中遇到5个连续的1时，将自动在其后插入一个0，而接收方做逆操作，每收到5个连续的1，自动删除后面紧跟的0。

![](images/p03_4caf0970d883b293ab239fa5a9092e84e42577206f8cf0348a373df91a0d204a.jpg)

## 4. 违规编码法(265802采用)

借用一些违规漏石子序列(例如 magnet和阴极等中的高一高电平双)来界定带宽的起始和终止.

不需要采用任何填充技术，只适用于采用冗余偏好的环境。

01. 在一个数据链路协议中使用下列字符编码:
A 01000111; B 11100011; ESC 11100000; FLAG 01111110
在使用下列成帧方法的情况下,说明为传送4个字符 A、B、ESC、FLAG 所组织的帧而实际发送的二进制位序列 (使用 FLAG 作为首尾标志, ESC 作为转义字符)。
1) 字符计数法。
2) 使用字符填充的首尾定界法。
3) 使用比特填充的首尾标志法。

17 00000101 A B ESC FLAG

2) FLAG A B ESC ESC ESC FLAG FLAG

3> 01111110 010001111101000111110000000011111010 01111110
FLAG 5"1"+"0"双信息位生效x FLAG

仍再加走界房到01111110

## 差错控制

(只讨论比特差错 $\begin{array}{l}0\rightarrow1\\1\rightarrow0\end{array}$ )

自动重传请求A上Q → 检测到差错的通知重发,直到收到正确的语字

前1向34位错FEC→接4对而不但能发现差错，而且能确定比4等值的位置，从而加以纠正.

## 1. 检错编码

思想: 信任恩位前附加冗余位, 当要发送的有效数据变化的, 不相应的冗余位也随之变化、接近或发布后收到的句子是否仍存与原规则来判断是否正确.

## ①奇偶性验证子

它有两种校验方法：奇校验和偶校验

奇校验：原始码流+校验位 总共有奇数个1

偶校验：原始码流+校验位 总共有偶数个1

它的校验位只有一位，要么是0，要么是1，并且它的校验码还可以放在码流的前面

2.举例：

原始数据：0010 1100

奇校验：0010 11000 //校验位为0，3个1奇数个1

偶校验：0010 11001 //校验位为1,4个1 偶数个1

3. 错误检测能力

## 只能检测出奇数个错误。且不知道的那些位错了

奇校验 正确码流 11000001

√ 错1位 11000011 变成了偶数个1，能检测出错误

X 错2位 11000010 变成了奇数个1，检测不出错误

√ 错3位 11001010 变成了偶数个1，能检测出错误偶校验 正确码流 01000001

V 错1位 01000011 变成了奇数个1，能检测出错误

✗ 错2位 01000010 变成了偶数个1，检测不出错误

√错3位 01001010 变成了奇数个1，能检测出错误

## ② 循的不完全域 CRC (多项式子)

我们要算的余数

给定一个mbit的中负, 发送器死成一个rbit的序列称为中负检验序列(FCs), 这样所形成的中负由 $m+r$ 、 $b$ 与t组成.

发远方和接归方事前商友好一个多项式 $(x)$ （最高最低位必须为1）。使带FCS的中点正与2可以被 $(x)$ 解除。

接收方用CPC除以多项式G(x)，如果无余数，则无丢错.

[例1] 信息位为 $|0|0001$ ， $G(x)=x^{4}+x^{2}+x+1$ ，求 FCS.

$10^{x}(x)$ 最高阶为 $4 \Rightarrow f(x)$ 位移为 4

20 信息位后补0 => 信息位差为10100010000

$$
\begin{array}{r l}{3 ^ {\circ}}&{1 0 1 1 1 \left|\begin{array}{l}{1 0 0 1 1 1 1}\\{1 0 1 0 0 0 1 0 0 0 0}\\{1 0 1 1 1}\\{\hline 1 1 0 1 0}\\{1 0 1 1 1}\\{\hline 1 1 0 1 0}\\{1 0 1 1 1}\\{\hline 1 1 0 1 0}\\{\hline 1 1 0 1 0}\\{1 0 1 1 1}\\{\hline 1 1 0 1}\end{array}\right.\rightarrow \text {模工除法:异国}}\end{array}
$$

40=13信息位后4位0顶成条数⇒10100011101
CRC循环不冗余项

## Notes:

i. 通过CPC技术,实现了对帧的无差错接收.但这还不是可靠传输.

i、凡是接收的中质，都认为没有产生错。

(i). 有交错的财产会被接收或宣布, 即收到但不接收.

iv. CRC有纠错功能,但链路层没用,检测到出错直接丢弃.

2.34至省编名了《三海明月》

![](images/p03_e8bbe2994d865b1bdfabe5e3509308a4d5ead3ac605f711a3b30d15ac3813aa4.jpg)

单帧滑动窗口
combined with
停止-等待协议保存发送的数据帧的副本，才能实现差错重传。收到ACK后清除副本

发送端和接收端都需要设置帧缓冲区数据帧和确认帧必须编号(1bit)

![](images/p03_8aa65b552b26a42a0f7a159d6f72bbd3de38d7be8af349615527099330916507.jpg)  
Presented with XMind

发送的帧交替用011标识确认帧用ACK01ACK1表示接收端可以在连续收到好几个确认的数据帧后，才对最后一个数据帧发确认信息，或者可在自己有数据要发送时才对以前正确收到的帧加以捎带确认

对某一数据帧的确认就表明该数据帧和以前所有数据帧均已正确无误收到

内容

多帧滑动窗口
combined with
后退n帧协议（gbn）

若大于 $2^{n} - 1$ 会造成接收方无法分辨新旧帧

![](images/p03_543750247abbd4102fad3ea6053dd651e2207bf96b4e9ac13331490eb7e4203f.jpg)

若发现发送的n个帧的前一个帧在计时器超时后仍未返回其确认信息，则该帧被判为出错/丢失，此时发送方重传该出错帧以及随后的n个帧

差错及处理方法

当接收方检测出失序的信息帧后，要求发送方重发最后一个正确接收的信息帧之后的所有未被确认的帧

每丢弃一个不符合接收窗口序号的数据帧就重复发送一个已发送的最后一个确认帧

WT>WR => 溢出

$W_{T}<WR \Rightarrow WR多击来的那部分$ 没有意义

## 对单巾负进行确认

内容

![](images/p03_ed0447756a6df635c0a87b55e3c2d54a3bd782315a40b4da94186c1f3615e10f.jpg)

多帧滑动窗口
combined with
选择重传协议（sr）

窗口大小

只重传出现差错的数据帧或计时器超时的数据帧

加大接收窗口，以便收下发送序号不连续但仍处在接收窗口的那些数据帧，等到所缺数据帧收到后再一并送交主机

发送窗口和接收窗口都>1

可以不同,但 $W_{R} \leq W_{T}$

发送窗口和接收窗口大小相同

在接收端要设置具有相当容量的缓存区来暂存未按序正确收到的帧，缓冲区数目等于窗口大小

处理方法

一旦接收方怀疑帧出错，就会发一个否定帧nak给发送方，要求发送方对nak中指定的帧进行重传

## 先不中辛的计算

接收方

数据帧 确认帧

发送方

![](images/p03_94cc5a3dcd4b267e144f05af1fb832229f7f512e134333a22bbb9a979d08956e.jpg)

T内发送Lbit数据

信追利用率 $u = \frac{T_D}{T_D + P_T T + T_A} = \frac{L/C \rightarrow$ 发送方数据传输率 $T \rightarrow$ 从开始发送数据
到收到确认帧为止
在一个发送周期内，

有效地发送数据所需时间

占整个发送周期的比率

发送周期A: 发运方从开始发送数据到收到第一个确认帧

为止
有效数据传输速率 = $\frac{无效数据长度}{发送周期}$

信迫后吐率=信迫利用率×发送方的发送速率

(吞吐量: 单位时间内通过某个网话的教材量)

![](images/p03_db49ee7fc9c506e217175f5f55abdfc47f41971db3a4141272e11e08992f7057.jpg)  
Presented with XMind

![](images/p03_1c55a855811fdfea92b910fde288c7ac2ba07ac1f8da741f0f3e07b7880a3a32.jpg)

CDMA

立8点A的碎片序列：00011011
发送00011011→发送1
发送11100100→发送0
0写为-1
1写为+1
S = -1-1-1+1+1-1+1+1

立法点B的碎片序列 = 00101110
    ↓
    T = -1-1+1-1+1+1+1-1
发送00101110→发送1
发送11010001→发送0

假设A站向C站发送1,B向C发送0.

$$
\Rightarrow \begin{array}{l} S = (- 1, - 1, - 1, + 1, + 1, - 1, + 1, + 1) \\ T = (+ 1, + 1, - 1, + 1, - 1, - 1, - 1, + 1) \end{array} \xrightarrow [ > b ]{\text {叠}} S - T = (0, 0, - 2, 2, 0, - 2, 0, 2)
$$

到达C站后，进行多对死分离

要从A的教好后 $\Rightarrow  S$ 与 $S - T$ 规织化内积 $\Rightarrow  S \cdot (S - T) = \frac{1}{8} (-1, -1, -1, +1, +1, -1, +1) (0, 0, -2, 2, 0, -2, 0, 2)$ = 1 $\Rightarrow A$ 立与发送的是教好！

易知追B的矛盾→T与S-T规定不完全内积
⇒T(S-T)=-1
⇒当发送的是矛盾。

![](images/p03_059af3e1e239935c7e8186724f763252a27c56641d0be05149a127a2fd6a0018.jpg)

![](images/p03_ec20709f7b849b0d4cfb444539f2a943fab63973c60ad847904ab7a447981f5b.jpg)

<table><tr><td colspan="4">三种CSMA的比较</td></tr><tr><td></td><td>1-坚持</td><td>非坚持</td><td>p-坚持</td></tr><tr><td>信道空闲</td><td>立即发送数据</td><td>立即发送数据</td><td>以概率p发送数据,以概率l-p推迟到下一个时隙</td></tr><tr><td>信道忙</td><td>继续侦听</td><td>放弃侦听,等待一个随机的时间后再侦听</td><td>推迟到下一个时隙再侦听,如此重复,直至信道空闲</td></tr></table>

![](images/p03_21ed68f5747031e2a9f93cc7f268e57a4f4238435ac84d0712ea1e0fa642f964.jpg)

> 极限情况=最晚就是任甲
这里碰撞, 那队还需 $\frac{1}{2}$ DTT甲才能收到冲突信号
再晚甲和2发出的信号就不会产生碰撞了

![](images/p03_e3284b8f12fc5720d27d5a407360df538a84f5d8f44f22bdcb945114f812505e.jpg)

## CSMA/CD与CSMA/CA的区别

<table><tr><td></td><td>CSMA/CD</td><td>CSMA/CA</td></tr><tr><td>冲突</td><td>检测,但无法避免</td><td>不能检测,尽量避免</td></tr><tr><td>传输介质</td><td>总线形以太网</td><td>无线局域网802.11a/b/g/n</td></tr><tr><td>检测方式</td><td>通过电缆中的电压变化来检测</td><td>能量检测、载波检测和能量载波混合检测</td></tr><tr><td>整体思想</td><td>发送前侦听,边发送边侦听,一旦出现碰撞马上停止发送</td><td>发送数据时先广播告知其他结点,让其他结点在某段时间内不要发送数据,以免出现碰撞</td></tr></table>

![](images/p03_b21dde10ace934a4085eac45df5f3bcaff5f11f93da2e256159fd35d58184a83.jpg)

![](images/p03_1b8ce7a9efbde002774e07062041d000f3d3006bdd377b1ff360ad776051477c.jpg)

![](images/p03_ad5600b68a46a575fa9daecb3c0e3397199653facc683789a15e96b04f491adb.jpg)

<table><tr><td colspan="3">广域网和局域网的区别与联系</td></tr><tr><td></td><td>WAN广域网</td><td>VAN局域网</td></tr><tr><td>覆盖范围</td><td>很广,通常跨区域</td><td>很小,通常在一个区域内</td></tr><tr><td>连接方式</td><td>结点之间都是点到点连接,但为了提高网络的可靠性,一个结点交换机往往与多个结点交换机相连</td><td>普遍采用多点接入技术</td></tr><tr><td>osi参考模型层次</td><td>物理层,数据链路层,网络层都是互联网的重要构成组件</td><td>物理层,数据链路层</td></tr><tr><td>联系与相似点</td><td>连接到一个广域网或一个局域网的主机在该网内进行通信时,只需要使用其网络的物理地址(mac地址)</td><td></td></tr><tr><td>着重点</td><td>强调资源共享</td><td>强调数据传输</td></tr><tr><td colspan="2">通过交项机连接多个局域网,组成</td><td>国特网由广域网和局域网共同通过路由器相连</td></tr></table>

![](images/p03_3d6e30de657deeda5a5a34970992db5c9d8f58fbe6c41f4cd4cb46c99c0ee1f0.jpg)

![](images/p03_85ee73fc57c23d0cb3c9be9e22792b40711ab01b0ecb93a7eb45b2940096abbe.jpg)

![](images/p03_42d1b9438edbe3021dc1eeb9e30ad2d9a60341e688de2647882ca55f5e423e91.jpg)

![](images/p03_508ca94cca9b96f11c251af0c96100a0971ef6d8d089556c055ba7df781057b3.jpg)

![](images/p03_1fc92b102d65e3b328f56f5d9ec88729230c264ec9fd16259705b11a5e2fe17d.jpg)

![](images/p03_9730ee8ec00b6e2ada069fe7c02fbdaf059e42b4e1c0d1bd611848175703c726.jpg)

![](images/p03_fc65104592040654e3888cac99bb6a912660634c0367e235eaf9d74a08d8825e.jpg)

![](images/p03_f9bb27811ea2108da7022057e967ac7288ee65eac3021425d2281d5f048c70b4.jpg)

![](images/p03_0b3a3ccd214417f62a4844ac07bf7eff2b7036514b363c40d53b82b41e833423.jpg)

![](images/p03_24e134b5bb3e8017cf1d171f14286c9e48c4a67227213e4471c74c548692a331.jpg)

![](images/p03_5efb4ebd35a9fe8178a3eeaea2d56e47d6f163ed0b75218a97c0933cd761d8b0.jpg)

永久地址 218.75.230.16/24

永久地址 218.75.230.16/24

\- 每个移动主机都有一个默认连接的网络或初始申请接入的网络，称为归属网络（Home Network）。

## 归属网络

## 归属地址

\- 移动主机在归属网络中的IP地址在其整个移动通信过程中是始终不变的，因此称为永久地址（Permanent Address）或归属地址（Home Address）。

## 归属代理

\- 在归属网络中，代表移动主机执行移动管理功能的实体称为归属代理（Home Agent）。归属代理通常就是连接在归属网络上的路由器，然而它作为代理的特定功能则是在网络层完成的。

## 外地网络 外地代理 转交地址

\- 移动主机当前漫游所在的网络称为外地网络（Foreign Network）或被访网络（Visited Network）。

\- 在外地网络中，帮助移动主机执行移动管理功能的实体称为外地代理（Foreign Agent）。

● 外地代理通常就是连接在外地网络上的路由器。外地代理会为移动主机提供一个临时使用的属于外地网络的转交地址（Care-of Address）。

## 1. 代理发现与注册

![](images/p03_92706412d8b9379f78901a3772e0d170ca1997170ff36c347f6bbdb28dc40b52.jpg)

![](images/p03_876285534d5f16b668fc24dfb1fe900107ce8108f9a25890dfa03a5f0bdadb56.jpg)

## 03 移动IP技术的基本工作原理 —— 代理发现与注册

归属代理会将移动主机A的转交地址记录下来，此后归属代理会代替移动主机接收所有发送给该移动主机的IP数据报，并利用IP隧道技术将这些数据报转发给外地网络中的移动主机。

![](images/p03_b43b80cd3949f788aacd081b740ec0d94d3a18471d3bf5371cae85d676ea6cfa.jpg)

## 2. 固定主机向移动主机发送2G数据报

![](images/p03_89ca1473c115885698ff9dc7e10eb22205bee0d61630823faab5f41615b3c9f5.jpg)

![](images/p03_f5991efcf1d18ab1bcab3fe71c17c7587bdda5e2d62bebe686a601c922724522.jpg)

![](images/p03_d007c0d341c6f23c8dcf2c7da9abe2e70444ef283b1e5413a56b7a8873473674.jpg)

## 3. 移动主机向固定主机发送功数据报

![](images/p03_65bde88a095caf40a100cf4a8d70866721d6395fe1df656bdffaa6260efc130c.jpg)

![](images/p03_dab0eb9fa52c913788edb1a47015c4ac8f9f6f65e00a323e41498d5a4e57edbf.jpg)

## 4、三用形结论由问题

![](images/p03_d26073920cf292776270c3716c5cf776f912546d571fa6193857579439f619a8.jpg)

即使在固定主机与移动主机之间存在一条更有效的路径，发往移动主机的IP数据报也要先发送给归属代理，造成IP数据报转发的低效。

将某个输入端口进入的分组从一个合适的输出端口转发出去

![](images/p03_5f6fc30f21f8c807a0e02df2a343b0c48ce95b7a73d73e7aa3374961ac0d1c8c.jpg)

![](images/p03_219e218222a88ab29920bf1bfea5a1ffb9c01a10e7a6294719d545d28ecac007.jpg)

![](images/p03_a17ba08820b995e32b8e3b09c0f9d331db96984471f17a486d436fbcc0572e60.jpg)

![](images/p03_002df393500549565daa4b1917fc09c20564183fb12615fc6726398f24fb5d2f.jpg)

![](images/p03_a4cca73a2df7778573311a9c35378de87db3ca1110bbdb31ac2271bf9964125e.jpg)

![](images/p03_77146cb37c9efb4324361215068cc6d462ca115bb6c26e49484eecd34d504068.jpg)

![](images/p03_4ed54b0d6cf20a5ef367c43115a3b731695599113739f7531fd4175ec8527721.jpg)

![](images/p03_66b76d68d0c786ba87b03a01ee75d56c5f8bf402276a0250b8dbb5282ca8105e.jpg)

---

<!-- 分块 04: p225-225 -->

![](images/p04_388eaae53165426af3b9fa0a88650a9a0f11b34ab703a2d719f25a5cd58636bf.jpg)

---

<!-- 分块 05: p226-332 -->

BOK408-操作系统知识点速查手册

![](images/p05_98a293b96853a917d029ec19bced3b74be34d44b0be7d3ee77fccb7f2faee3fc.jpg)

# BOK408-操作系统知识点速查手册

编写

bilibili: @Beokayy\_

参考文献

计算机操作系统-汤小丹

操作系统-罗宇 文艳军

## BOK408-操作系统知识点速查手册

BOK408-操作系统知识点速查手册 1  
1 操作系统概述 3  
1.1 操作系统的基本概念 3  
1.2 操作系统的发展历程 5  
1.3 操作系统的运行环境 8  
1.4 操作系统的结构 11  
1.5 操作系统引导 14  
1.6 虚拟机 14  
2 进程与线程 15  
2.1 进程 15  
2.2 线程 25  
2.3 处理机调度 28  
2.4 同步与互斥 36  
2.5 经典同步问题 42  
2.6 死锁 45  
3 内存管理 49  
3.1 程序的装入与链接 49  
3.2 内存的分配 50  
3.3 虚拟存储器 61  
4 文件管理 69  
4.1 文件系统基础 69  
4.2 文件目录 76  
4.3 文件系统 80  
5 输入/输出管理 85  
5.1 I/O管理概述 85  
5.2 设备驱动程序 95  
5.3 设备独立性软件 97  
5.4 用户层的I/O软件 103  
5.5 磁盘与固态硬盘 106

## 1 操作系统概述

## 1.1 操作系统的基本概念

## 1. 操作系统的概念

○操作系统（Operating System）是一组能有效的组织和管理计算机硬件和软件资源，合理调度作业，并方便用户使用的程序的集合

## 2. 操作系统的作用

○OS作为用户与计算机硬件系统之间的接口：

![](images/p05_40aa83a10f0e05322d9243d6f1b19c8371606d9406e2b8fa673e42e5f6c36ff0.jpg)

○OS处于用户与计算机硬件系统之间，用户通过OS来使用计算机硬件系统

○用户在OS的帮助下能方便快捷可靠地操纵计算机硬件和运行自己的程序

○用户可以通过三种方式与 OS 交互并获得服务，即通过命令方式、系统调用方式和图形/窗口方式
○OS作为计算机系统资源的管理者：

○一个计算机系统中有四类资源：处理机、存储器、I/O设备和信息（数据和程序），OS的主要功能就是对这四类资源进行有效地管理：

○处理机管理：负责处理机的分配与控制

○存储器管理：负责内存的分配与回收

OI/O设备管理：负责设备的分配回收与操纵

○文件管理：负责文件的存取、共享和保护等

○OS必须对共享资源的使用请求进行授权，以协调诸多用户对共享资源的使用

○OS实现了对计算机资源的抽象：

○对于完全无软件的计算机系统（裸机），由于仅仅向用户提供了硬件接口（物理接口），用户必须对物理接口的

![](images/p05_3bd881a39891dce9b2720b2a2fe86ffe74d719b3f03025a626351e30c99e9798.jpg)

实现细节有充分了解，这使该物理机器难以被用户方便地使用，为了方便用户使用IO设备，人们在裸机上覆盖了一层IO设备管理软件（IO软件），隐藏了IO设备操作的细节，并可向上将IO设备抽象为一组数据结构以及一组IO操作命令，如read/write命令，用户就可以利用这些数据结构或操作命令来进行数据输入或输出，无需关心IO具体实现细节

○同理，为了方便用户使用文件系统，可在IO软件之上在覆盖一层用于管理文件的软件，来实现对文件操作的细节，并且向上层提供一组对文件存取操作的数据结构和命令

○进一步可以在文件管理软件之上在覆盖一层面向用户的窗口软件，那么用户便可以在窗口环境下方便的使用计算机

## 3. 操作系统的基本特征

## ①并发（concurrence）

○并行：两个或多个事件在同一时刻发生；并发：两个或多个事件在同一时间间隔内发生

○单处理机系统中，任一时刻仅能有一道程序执行，微观上这些程序只能分时交替执行，但宏观来看这些程序在同一时间间隔内执行，具有并发的特点

○多个进程之间可以并发执行和交换信息，并发是OS运行的基础

②共享(sharing)

○指系统中的资源可供内存中多个并发执行的进程共同使用，这里既限定了时间（进程在内存中时），又限定了地点（内存）

○因为系统资源有限，就会造成对共享资源的争夺，所以OS必须对共享资源进行妥善管理

○实现资源共享的主要方式：

○互斥共享方式：

○系统中某些资源（打印机等），虽然可以提供给多个进程使用，但应规定在一段时间内只允许一个进程访问该资源，所以在系统中应建立一种机制，保证多个进程对此类资源进行互斥访问

○如进程A要访问某资源，先提出请求，若资源空闲，系统将其分配给进程A，若再有其他进程也要访问该资源，只要A未用完，其他进程就必须等待

○同时共享方式：

○另一类资源允许多个进程“同时”对它们进行访问，这里说的“同时”在单处理机环境下是宏观上的，微观上这些进程对资源的访问是交替进行的，如磁盘设备

○并发和共享是多用户（多任务）OS的两个最基本的特征，它们互为对方存在的条件：

○资源共享是以进程的并发执行为条件的，若系统不允许并发执行，也就不存在资源共享问题

○若系统不能有效管理资源共享，协调好各进程对共享资源的访问，就会影响各进程间并发执行的程度，甚至会使其无法并发执行

## ③虚拟(virtual)

○把通过某种技术将一个物理实体变为若干个逻辑上的对应物的功能，称为“虚拟”

○虚拟处理机技术：

○为每个程序建立至少一个进程，使多道程序并发执行

虽然系统中只有一台处理机，但是宏观上能同时为多个用户服务，每个终端用户都认为有一个处理机在专门为他服务

○虚拟设备技术：

○将一台物理上的IO设备虚拟为多台逻辑上的IO设备，并允许每个用户占用一台逻辑上的IO设备

○这样便可使原来仅允许在一段时间内由一个用户访问的设备（即临界资源），变为允许多个用户“同时”访问的共享设备

## ④异步 (asynchronism)

○多道程序设计下，程序可以并发运行，在单处理机环境下，系统中只有一台处理机，每次只允许一个进程执行，其余进程只能等待，并且IO设备等资源也是有限的，由于资源等因素的限制，进程的执行通常会以走走停停的方式运行

○进程的异步性：对于内存中的每个进程，什么时候能获得处理机并运行，何时又因提出某种资源请求而暂停，以及进程以怎样的速度向前推进，每道程序总共需要多少时间才能完成等，都是不可预知的

\- OS中若配置完善的进程同步机制，且运行环境相同，则作业即便经过多次运行，也能获得完全相同的结果，因此异步运行方式是被允许的，而且是OS的一个重要特征

## 1.2 操作系统的发展历程

## 1. 未配置OS的计算机系统

## ①人工操作方式

○早期的操作方式是由用户将事先已穿孔的纸带（或卡片），装入纸带输入机（或卡片输入机），再启动它们以将纸带（或卡片）上的程序和数据输入计算机，然后启动计算机运行，仅当程序运行完毕并取走计算结果后，才允许下一个用户上机

○缺点：

○用户独占全机：即一台计算机的全部资源由上机用户独占

○CPU等待人工操作：当用户进行装带（卡）、卸带（卡）等人工操作时，CPU及内存等资源是空闲的
○虽然CPU的速度在迅速提高，但I/O设备的速度却提高缓慢，这使得CPU与I/O设备之间速度不匹配的矛盾更加突出
②脱机IO方式

![](images/p05_f00c14606e1b6106bdf02838d1e2ac9f78e614ad36f9ad7782fcbcab6ae2eb47.jpg)

O为了解决人机矛盾以及CPU与I/O设备之间速度不匹配的矛盾，出现了脱机I/O技术：

事先将装有用户程序和数据的纸带装入纸带输入机，在一台外围机的控制下，把纸上的程序和数据输入磁带

○当CPU需要这些程序和数据时，再从磁带上把它们高速地调入内存

○类似地，当CPU需要输出时，可先由CPU把数据直接从内存高速地送到磁带上，然后在另一台外围机的控制下，将磁带上的结果通过相应的输出设备输出

○由于程序和数据的输入和输出都是在外围机的控制下完成的，故称其为脱机I/O方式

○优点：

\- 减少了CPU的空闲时间：装带、卸带以及将数据从低速I/O设备送到高速磁带上（或反之）的操作，都是在脱机情况下由外围机完成的，并不占用主机时间，因此有效减少了CPU的空闲时间

○提高了I/O速度：当CPU在运行中需要输入数据时，系统是直接从高速磁带上将数据输入内存的，这极大地提高了I/O速度，进一步减少了CPU的空闲时间

## 2. 单道批处理系统

![](images/p05_7241c1542aec8acd7e88655ec0544ac3a874c804e762a6e84d95ff503366e68b.jpg)

![](images/p05_bd74aee17e686631d93106796086fcb1263efff228193deba1e93b69b3135f4f.jpg)

☐ 监督程序首先将磁带上第一个作业装入内存，并将运行控制权交给该作业，作业处理完后，控制权返回监督程序，随后监督程序从磁带中调入第二个作业到内存中，通过这种方式，计算机系统能自动、依次地处理各个作业

○内存中始终只保持一道作业，因此称为单道批处理

○缺点：当程序发出I/O请求后，CPU便会处于等待状态，必须在该程序I/O完成后才能继续运行

## 3. 多道批处理系统

![](images/p05_31a3b936f41e56052a2bf573c15acb3d3100bdd97732cd4fe289129068396859.jpg)

○用户提交的作业首先被存储在外存，形成后备队列，作业调度程序会根据特定算法从后备队列中选择若干作业调入内存，这些作业将在内存中共享CPU和其他资源

○优点：

○资源利用率高：引入多道程序机制能使多道程序交替运行，以保证CPU一直处于忙碌状态，在内存中装入多道程序，不仅可以提高内存的利用率，还可以提高I/O设备的利用率

○系统吞吐量大：引入多道程序机制能提高系统吞吐量的主要原因可归结为两点：第一，CPU和其他资源保持“忙碌”状态；第二，仅当作业完成时或运行不下去时才进行切换，系统开销小

○缺点：

○平均周转时间长：由于作业要排队并依次进行处理，因而作业的周转时间较长，通常需要几个小时甚至几天

○无交互能力：用户一旦把作业提交给系统，那么直至作业完成，用户都不能与自己的作业进行交互，这对用户修改和调试程序是极不方便的

## 4. 分时系统

○将CPU的运行时间分为短时间片，按时间片轮流分配给各个作业使用，如果某个作业在分得的时间片内无法完成，则需要等待下一个时间片再继续运行

○分时系统支持人机交互，而多道批处理系统不需要人工干预

○特征:

○多路性：指系统允许将多台终端同时联接到一台主机上，并按分时原则为每个用户服务，多路性允许多个用户共享一台计算机，这显著地提高了资源利用率，降低了成本

○独立性：系统为每个用户提供独立的操作环境。各用户在各自终端上操作，互不干扰，仿佛独占主机

○及时性：指用户的请求能在很短的时间内获得响应，这一时间间隔是根据人们所能接受的等待时间确定的，通常仅为1\~3s

○交互性：指用户可以通过终端与系统进行人机对话

## 5. 实时系统

○分时系统能及时响应外部事件的请求，在规定的时间内完成对该事件的处理，并控制所有的实时任务协调运行

○常用于航空控制系统、工业控制系统、医疗设备等

○硬实时系统HRT:

○系统必须严格满足任务对截止时间的要求，否则可能会出现严重后果

○如飞行器的飞行自动控制系统

○软实时系统SRT:

○偶尔错过了任务截止时间不会引发严重问题

○如订票系统

## 6. 网络操作系统

○网络操作系统是在计算机网络环境下对网络资源进行管理和控制，实现数据通信及对网络资源的共享，为用户提供网络资源接口的一组软件和规程的集合

○特征:

○硬件独立性：系统可以运行于各种硬件平台之上，例如，可以运行于Intel 80x86系统，也可以运行于面向精简指令集计算机（reduced instruction set computing，RISC）的系统，如DEC Alpha、MIPS R4000等

○接口一致性：系统为网络中的共享资源提供一致性的接口，即针对同一性质的资源，采用统一的访问方式和接口

○资源透明性：系统能对网络中的资源进行统一管理，能够根据用户的要求对资源进行自动选择和分配

○系统可靠性：系统利用资源在地理上分散的优点，通过统一的管理、分配和调度手段，确保了整个网络的安全可靠，如果一个节点和通信链路出现故障，则可屏蔽该节点或重新定义新的通信链路，以保证网络的正常运行

○执行并行性：系统不仅实现了在每个节点计算机中各道进程的并发执行，而且实现了网络中多个节点计算机上进程的并行执行

## ○网络OS应具有的基本功能：

○连接的建立与拆除

○报文的分解与组装

○传输控制

○流量控制

○差错的检测与纠正

## 7. 分布式操作系统

被设计用于管理一组通过网络连接的多个独立计算机，使它们对用户来说像一台单一的、统一的计算机

○分布式系统中的每个节点都是一台独立的计算机，并配置有完整的外部设备

○分布式系统中节点的耦合程度更低，地理分布区域更加广阔

○分布式系统中的每个节点均可以运行不同的OS，每个节点均拥有自己的文件系统，除了本节点的管理外，还有其他多个机构会对其实施管理

○特征：

○分布性：

○从位置和地域范围来看，它们是分散的和广阔的，即地理位置的分布性

○从系统的功能来看，功能分散在系统的各个节点计算机上，即功能的分布性

○从系统的资源来看，资源也分散配置在各节点计算机上，即资源的分布性

○从系统的控制来看，在一般的分布式系统中，计算机没有主从之分，即控制的分布性

○透明性：分布式系统的系统资源被所有计算机共享。每台计算机的用户不仅可以使用本机的资源，还可以使用分布式系统中其他计算机的资源，包括CPU、文件、打印机等

○同一性：分布式系统中的若干台计算机可以通过互相协作来完成同一任务，或者说一个程序可以分布在几台计算机上并行地运行

全局性：系统具备一个全局性的进程通信机制，系统中的任意两台计算机都可以通过该机制实现信息交换

## 1.3 操作系统的运行环境

## 1. 处理机的双重工作模式

![](images/p05_5578d80946c02bfd72ab5f5d6b1c71f033f0329fcab1c258ccc1a7f90dc4e4cb.jpg)

①用户态和内核态

○用户态（目态）：模式位=1

○CPU在用户态可以访问内存的用户空间

○内核态（管态）：模式位=0

○CPU只有在内核态可以访问内存的内核空间（其实就是OS内核）

## ②特权指令和非特权指令

## ○特权指令：

○将可能引起损害的机器指令当作特权指令（privileged Instruction），硬件只有在内核态下才允许执行特权指令

○特权指令是在内核态下运行的指令，它对内存空间的访问范围基本不受限制

○它不仅能访问用户空间，还能访问系统空间，如执行启动外部设备、设置系统时钟时间、关中断、切换执行状态等操作

○切换到用户态的指令也是特权指令

○非特权指令：

○指在用户态下运行的指令，对内存的访问范围也局限于用户空间

○应用程序所使用的都是非特权指令，只完成一般性的操作和任务，不能对系统中的硬件和软件进行直接访问
○如果在应用程序中使用了特权指令，则硬件并不会执行该指令，而是会认为该指令非法，并发出权限出错信号，OS在捕获到这个信号后，将会转入相应的错误处理程序，以停止该应用程序的运行，并重新进行程序调度

## 2. 操作系统内核

## ①支撑功能

○中断处理：

○中断处理是内核最基本的功能，是整个OS赖以活动的基础，OS许多重要的活动，如各种类型的系统调用、键盘命令的输入、进程调度、设备驱动等，都依赖于中断

通常为减少处理机中断的时间，提高程序执行的并发性，内核在对中断进行“有限处理”后便会转入相关的进程，由这些进程继续完成后续的处理工作

## ○时钟管理：

○时钟管理是内核的一项基本功能，在OS中的许多活动都需要得到其支撑，如在时间片轮转调度中，每当时间片用完时会由时钟管理产生一个中断信号，促使调度程序重新进行调度

○同样，在实时系统中的截止时间控制、批处理系统中最长运行时间的控制等，也无不依赖于时钟管理功能
○原语操作：

○所谓原语就是由若干条指令组成的，用于完成一定功能的一个过程

\- 原语是原子操作,所谓原子操作,是指一个操作中的所有动作要么全做、要么全不做,即原子操作是一个不可分割的基本单位,原语在执行过程中不允许被中断

○原子操作在内核态下执行，常驻内存

○在内核中可能有许多原语，如对链表进行操作的原语、实现进程同步的原语等

## ②资源管理功能

○进程管理：在进程管理中，因为各个功能模块的运行频率较高（如进程的调度与分派、创建与撤销等），或因它们被多种原语操作所需要（如常用的进程通信原语操作等），通常将它们放在内核中，以提高OS的性能

○存储器管理：存储器管理软件的运行频率也比较高，如用于实现将用户空间的逻辑地址变换为内存空间的物理地址的地址变换机构，用于内存分配与回收的模块等，通常都放在内核中，以保证存储器管理具有较高的运行速度

\- 设备管理: 由于设备管理与硬件 (设备) 紧密相关, 因此其中很大部分也都设置在内核中, 如各类设备的驱动程序、用于缓和CPU与I/O设备速度不匹配矛盾的缓冲管理模块、用于实现设备分配与设备独立性功能的模块等

## 3. 系统调用

![](images/p05_8cc029eb545b45c1f4d11750209dabb2b27cc06925ecbb932fd97b5e7db0d230.jpg)

![](images/p05_436d642c0fa412176f461532ba440a8998c3cef72b05e0c631a33ddab3606f05.jpg)

![](images/p05_d106c641b7613f43eb0c2dcf7a23bf641081488f040871ca131c66cd856bd5e6.jpg)

\- 系统调用（system call）形如一组打包好的库函数，这些函数的功能需要由OS内核来实现

\- 系统调用提供了用户程序和OS内核之间的接口。应用程序通过系统调用来获得OS的服务

○误区注意：

○“自陷/陷入”并不是指一条指令，让CPU陷入到内核态的是软中断指令/陷阱指令/trap指令（这些指令有不同的名字，但都是一个效果），而CPU陷入到内核态的这个动作属于自陷/陷入，它是一种现象

○自陷/陷入这种异常指的是主动设置一起异常事件，让CPU进入异常处理正好符合系统调用的思路，只有CPU进入内核态，才能执行OS的代码，应用才能请求OS的服务

○用户态->内核态：（本质都是引发中断）

○用户程序发起系统调用

○发生中断，必须陷入内核态由OS内核处理中断

○发生异常，必须陷入内核态由OS内核处理中断

○用户程序试图执行特权指令

○内核态->用户态：

○设置程序状态字寄存器PSW中的CPU模式位，将其置1

## 1.4 操作系统的结构

## 1. 模块化结构

![](images/p05_60a8f6fc26932307bc38cc4cc585f7762dd67259701b212ad8f5e432691a63bd.jpg)

○将OS按照功能划分成模块，每个模块具有某方面的管理功能，各个模块之间可以通过接口交互

○衡量模块独立性的标准；

○内聚性:

○模块内各组成部分间的联系密切程度

○内聚性越高，模块独立性越好

○耦合度:

○模块间相互联系和影响的程度

○耦合度越低，模块独立性越好

○优势：

○提高OS设计正确性、可理解性和可维护性

○增强OS可适应性

○加速OS的开发过程

○劣势：

○设计OS时，对各模块间接口的规定，很难满足划分完成后模块对接口的实际需求

○OS设计阶段，设计者必须做出一系列决策，每个决定必须建立在上一个决定基础上

○模块化结构的设计中，各模块齐头并进，无法寻找可靠决定顺序

## 2. 分层式结构

○将操作系统分为若干层，每层只能调用它的低层的功能和服务

![](images/p05_d5d4c249b8748496fc51cfeb65589347d89093c4c20f029541342a62bf370014.jpg)

○优点：便于系统调试，易于扩充和维护

○缺点：合理定义各层比较困难，不够灵活，效率较差

## 3. 微内核结构

## ①微内核的基本概念

○足够小的内核：

○微内核并不是一个完整的OS，而只是OS中最基本的部分

○它通常包含：

○用于处理与硬件紧密相关的部分

○一些最基本的功能

○客户和服务器之间的通信

○基于客户/服务器模式：

![](images/p05_5df17c2cf6231ff26419a5724790f7d31d72e2fb251594e88b5f858460301bf4.jpg)

○将OS中最基本的部分放入内核中，而把OS的绝大部分功能都放在微内核外面的一组服务器（进程）中实现，它们运行在用户态

○服务器和客户之间借助微内核提供的消息传递机制来实现信息交互

## ○采用策略与机制分离原则：

○机制：实现某一功能的具体执行机构；策略：是指在机制的基础上，借助于某些参数和算法来实现该功能的优化或达到不同的功能目标

○在微内核OS中，通常将机制放在OS的微内核中

## ○采用面向对象技术：

○可基于面向对象技术中的“抽象”和“隐蔽”原则来控制系统的复杂性，再进一步利用“对象”“封装”“继承”等概念来确保OS的“正确性”“可靠性”“易修改性”“易扩展性”等，并提高OS的设计速度

## ②微内核的基本功能

○进程（线程）管理

○低级存储器管理

○中断和陷入处理

③微内核的优点

○提高了系统可扩展性：由于微内核OS的许多功能是由相对独立的服务器软件来实现的，当开发了新的硬件和软件时，微内核OS只须在相应的服务器中增加新的功能，或再增加一个专门的服务器即可

○增强了系统的可靠性：

○微内核是经过精心设计和严格测试的，这容易保证其正确性

○微内核提供了规范而精简的应用程序接口（application programming interface，API），这为在微内核外部编写高质量的程序创造了条件

○由于所有服务器都运行在用户态，服务器与服务器之间采用的是消息传递通信机制，因此，某个服务器出现错误不会影响微内核，也不会影响其他服务器

## ○增强了系统的可移植性：

○在微内核结构的OS中，所有与特定CPU和I/O设备有关的代码，均放在微内核和微内核下面的硬件隐藏层中，而OS的其他绝大部分组件（各种服务器）均与硬件平台无关，因而，把OS从一个计算机硬件平台移植到另一个计算机硬件平台上所须做的修改是比较小的

## ○提供了对分布式系统的支持：

○在微内核OS中，由于客户和服务器之间、服务器和服务器之间的通信，均采用消息传递通信机制实现，微内核OS能很好地支持分布式系统和网络系统

## ○融入了面向对象技术：

在设计微内核OS时，采用了面向对象技术，其中的“封装”“继承”“对象类”和“多态性”，以及在对象之间采用消息传递机制等，都十分有利于提高系统的“正确性”“可靠性”“易修改性”“易扩展性”等，而且还能显著减少开发系统的开销

## ④微内核的存在的问题

○运行效率低

性能

![](images/p05_e09189558bd837e71608e2dea3800e76cf7ab9ed7f079fb1e15144fe06a151b5.jpg)  
在传统OS的上下文切换

![](images/p05_b25f954e087bae8f6d14cadb48db575682e2245e0055d29eaf65bdc34852249e.jpg)  
在微内核的OS中的上下文切换

## 4. 外核结构

![](images/p05_5eb7cd8c2a798343b70bba519bafdb3ece38d2bacca9af57d6047b37e520f5b5.jpg)

○系统通过对资源进行合理划分，将部分物理资源分配给各个用户，以实现资源的并行使用与隔离管理

○外核的设计目标在于，使应用程序能够直接向系统请求特定的物理资源，如一段确定的物理内存空间或某个特定的磁盘块

\- 系统本身仅负责确保所请求的资源当前处于空闲状态，在此基础上，应用程序被允许直接访问并操作该资源，从而减少系统调用开销，提升资源使用效率

○外核的理念是最小化内核，将尽可能多的管理和控制权转移到应用程序，使应用程序可以直接和硬件交互

○外核OS中有一个非常小的内核负责保护系统资源，硬件资源的管理职责委托给应用程序

○尽管应用程序可以直接访问硬件，外核仍然负责确保系统安全性和稳定性，通过一些安全策略保护硬件资源不被滥用

## 1.5 操作系统引导

○计算机启动时，首先进行电源自检，确保所有硬件设备正常并准备就绪

○计算机主板ROM区BIOS程序被激活，负责初始化硬件，进一步自检

OBIOS读取硬盘0号扇区的主引导记录MBR，MBR包括磁盘引导程序和分区表信息

从分区表可得知操作系统所在系统分区位置,系统分区的0号扇区存放分区引导记录PBR,调入该扇区内的操作引导程序进入主存,得知OS内核位置并将其加载入主存

○操作系统内核被加载到内存，开始执行初始化程序

## 1.6 虚拟机

![](images/p05_82d7d4bdf798ac31781d9c2217fd66bebee063a11d5bc8e46b0507c017deeffa.jpg)  
第一类虚拟机

![](images/p05_d448c4f6503508299845a4eb37580cb6a27796b7cd9100aa1b7de1540e1a50b5.jpg)  
第二类虚拟机

## 1. 虚拟机的基本概念

\- 利用虚拟化技术，把一台物理机器虚拟成多台虚拟机器，通过隐藏底层硬件特性，为用户提供抽象统一模拟的计算环境
- 是一种软件实现，通过引入一个虚拟化层VMM，在一台物理机上模拟出了一个或多个虚拟机，每个虚拟机都拥有自己的虚拟硬件和独立的运行环境

○虚拟化技术可分为：

○具有裸金属架构的虚拟化技术（1型管理程序）

○具有寄居架构的虚拟化技术（2型管理程序）

## 2. 第一类虚拟机管理程序

O1型VMM就是一个OS，它是唯一一个运行在内核态的程序

○客户OS（虚拟机上的OS）以为自己运行在内核态，这种内核态叫虚拟化内核态，介于真正内核态和用户态之间

○虚拟机上的用户程序运行在用户态，这种用户态被称为虚拟化用户态，它基本上就是用户态

当我们说xx运行在内核态和用户态之间时，意味着xx在逻辑上执行某些内核级的操作（如管理虚拟内存、进程调度等），但实际上它们通过另一层（VMM）来间接管理硬件资源，没有直接访问硬件的权限，这种设置允许这些程序表现得好像它们在执行内核态操作，但实际上它们的所有特权请求都必须通过更高级别的控制层进行处理和批准

## 3. 第二类虚拟机管理程序

○2型虚拟机管理程序是依赖于操作系统分配和调度资源的程序，很像一个普通的进程

○常用的VMware Workstation、Parallel desktop是2型虚拟机管理程序

○运行在两类虚拟机管理程序上的操作系统叫做客户操作系统，运行在底层硬件上的操作系统叫做宿主操作系统

## 2 进程与线程

## 2.1 进程

## 1. 进程的基本概念

## ①进程的定义

○进程是程序的一次执行

○进程是一个程序及其数据在处理机上顺序执行时所发生的活动

○进程是程序的执行过程，是系统进行资源分配和调度的一个独立单位

②进程的特征

○动态性:

○进程的实质是程序的执行过程，动态性就是进程最基本的特征

○进程由创建而产生，由调度而执行，由撤销而消亡

○进程有一定的生命期，而程序则只是一组有序指令的集合，并存放于某种介质上，其本身并不具有活动的含义，因而是静态的

## ○并发性:

○指多个进程共存于内存中，且能在一段时间内同时执行

○并发性是进程的另一个重要特征，引入进程也正是为了使进程能和其他进程并发执行，而程序（未建立PCB）是不能参与并发执行的

## ○独立性：

○指进程是一个能够独立运行、独立获得资源、独立接受调度的基本单位

○凡未建立PCB的程序都不能作为一个独立的单位参与并发执行

○指进程是按异步方式运行的，即按各自独立的、不可预知的速度向前推进，正是这一特征才导致传统意义上的程序若参与并发执行，则会使其结果不可再现

○为了使进程在并发执行时虽具有异步性，但仍能保证进程并发执行的结果是可再现的，在OS中引入了进程的概念，并且配置了相应的进程同步机制

## 2. 进程的内存映像（基于虚拟化技术）

![](images/p05_0e3fc40dea1f3be302efeb94fb26c4b49a8a9f7289152da8d1bf5261704df92c.jpg)  
内存中的一个进程

\- 虚拟化技术为每个进程创建巨大的、私有的虚拟内存（virtualmemory）的假象，这种地址空间（addressspace）的抽象让每个程序好像拥有自己的内存，而实际上操作系统秘密地让多个地址空间复用物理内存（或者磁盘），程序调入内存运行时，就构成了进程的内存映像

○一个进程的内存映像一般有几个要素：

○操作系统内核区：将操作系统内核映射到这个区域，这个区域里的内容对进程不可见，对于虚拟存储系统中每个进程，它都以为整个系统中只有它自己和OS内核

○用户栈：

○存储局部变量

○用来实现函数调用

○从用户空间的最大地址向低地址方向增长

○共享库的存储映射区：

○将共享库（如动态链接库DLL）映射到进程的虚拟空间部分，使多个进程能共享同一个物理内存副本的库，节省了内存资源

○映射区域允许进程执行库中的代码，并访问库中的数据，就像这些代码和数据是进程自己的一部分一样
○堆：

○用来存放动态分配的变量

○通过调用malloc函数动态地向高地址分配空间

○读/写数据段：即程序运行时加工处理的对象，包括全局变量和静态变量

○只读代码段：即程序的二进制代码，代码段是只读的，可被多个进程共享

![](images/p05_07d05b1fcdbdac33628f92a112f56b867ade4a0368d97d444828b9e5c999b834.jpg)

<table><tr><td>操作系统内核区</td></tr><tr><td>用户栈(运行时创建)</td></tr><tr><td></td></tr><tr><td>共享库的存储映射区</td></tr><tr><td></td></tr><tr><td>动态生成的堆(运行时由malloc创建)</td></tr><tr><td>读/写数据段(.data\.bss)</td></tr><tr><td>只读代码段(.init\.text\.rodata)</td></tr><tr><td>未使用区</td></tr></table>

用户进程的内存映像

## 3. 进程的状态与转换

①进程的3种基本状态

○就绪态：有资源缺CPU

○进程已经准备好执行，已经分配到除了CPU的所有必要资源，只要获得CPU就可以立即执行

○若有多个就绪态进程，通常会将其排成队列，称就绪队列

○执行态：有资源有CPU

○进程获得CPU后便处于执行态

○对任何一个时刻而言，在单处理机系统中，只有一个进程处于执行状态，在多处理机系统中，可能有多个进程处于执行状态

○阻塞态：无资源有CPU，释放CPU

○正在执行的进程由于发生某事件（如Io请求、申请缓冲区失败等）暂时无法执行，即进程的执行受到了阻塞

○这时引发系统调度，OS把处理机分配给另一个就绪进程，让受阻进程处于暂停状态，这种暂停状态称为阻塞状

态，处于阻塞状态的进程排成队列，叫阻塞队列

②进程的3种基本状态间的转换

![](images/p05_b98de5589a66e304274491e965fb74a0cce8bcaea90f578c9ea8d775dae88765.jpg)

## ③创建状态和终止状态

![](images/p05_83778e363ebe9c041b1edd6cd32169ace5de7582b182406f627ba67de09d78f6.jpg)  
○创建状态：若进程所必需的资源尚不能得到满足（如内存不足），创建工作尚未完成，此时称为创建状态

○由进程申请一个空白PCB，并且向PCB中填写用于控制和管理进程的信息

○为该进程分配运行时所必需的资源

○把该进程状态转换为就绪态，插入就绪队列之中

○终止状态：当一个进程到达了自然结束点，或是出现了无法克服的错误，或是被OS所终止，或是被其他有终止权的进所终止时，它就会进入终止状态，进入终止状态的进程不会被执行，但是OS中会保留一个记录，保存状态码和一些计！统计数据供其它进程收集

○等待OS进行善后处理

○将进程PCB清零，将PCB空间返还给OS

○两个创建进程相关的系统调用：

○fork(): 父进程调用fork()会拷贝出一个子进程，它拥有自己的地址空间、寄存器、PC等，fork()返回给父进程子进程的PID（内部标识符）

○exec(): 从可执行程序中加载代码和静态数据，并用它覆写自己的代码段，堆栈等其他内存空间也会被重新初始化

○先fork()，再exec()，就拥有了新的进程

## ④挂起操作和进程状态的转换

○引入挂起操作的目的：

○终端用户的需要：终端用户自己的程序在运行期间发现有可疑问题，希望暂停程序运行，以便用户研究其执行情况或对其进行修改

○父进程的需要：有时父进程希望挂起自己的某个子进程，以便考查和修改该子进程，或者协调各子进程间的活动

○负荷调节的需要：当实时系统中的工作负荷较重，可能会影响到对实时任务的控制时，系统可把一些不重要的进程挂起，以保证自身能正常运行

\- OS的需要: OS有时希望挂起某些进程, 以便检查在进程运行过程中资源的使用情况或进行记账, 所记录的信息包括CPU时间、实际使用时间、作业或进程数量等

○引入挂起操作后进程3个基本状态间的转换：

![](images/p05_9e2860b06df6d1912427d187364bf5cd8ea53792cfd9d8352fbbcb42c7cf7e08.jpg)

○活动就绪->静止就绪：

○进程处于未被挂起的就绪状态，称为活动就绪状态，此时进程可以接受调度

○当用挂起原语Suspend将进程挂起后，该进程的状态转换为静止就绪状态，并且不会再被调度执行
○活动阻塞->静止阻塞：

○进程处于未被挂起的阻塞态，称活动阻塞态

○使用挂起原语Suspend将进程挂起后，进程的状态转换成了静止阻塞状态，这样状态的进程在所期待的事件发生后，从静止阻塞状态转变为静止就绪状态

○静止就绪->活动就绪：

○静止就绪的进程，使用激活原语Active将其激活，则该进程的状态会转换为活动就绪状态，得到CPU资源就可执行

○静止阻塞->活动阻塞：

○静止阻塞的进程，使用激活原语Active将其激活，该进程的状态会转换为活动阻塞状态
○引入挂起操作后进程5个基本状态间的转换：

![](images/p05_6c7c17758bdf208073cc9e7990ad8f15150f27d481f95a6692a675be267368f8.jpg)

○NULL->创建：一个新进程产生时处于创建状态

○创建->活动就绪：在当前系统性能和内存容量允许的情况下，完成进程创建必要操作后，系统会将进程状态转换为活动就绪状态

○创建->静止就绪：当前的系统资源状况和性能要求不允许的情况下，系统不会分配给新建进程所需资源（主要是内存），还会将进程转换为静止就绪状态，进程放在外存不参与调度，创建工作尚未完成

○执行->终止：一个进程已完成任务，或出现了无法克服的错误，或被OS或其它进程所终止时，将进程状态转换为终止状态

## 4. 进程管理中的数据结构

## ①用于管理资源和控制进程的数据结构

![](images/p05_4415e0dfa4502f0ccdf1b7249489d64587cebd2d8bebc5be7ab47610e8f33b56.jpg)

○在计算机系统中，对于每个资源和每个进程都设置了一个数据结构，用于表征其实体，我们称之为资源信息表和进程信息表，其中包含了资源和进程的标志、描述、状态等信息以及一批指针

## ②PCB的作用

○为了便于系统描述和管理进程，OS为每个进程专门定义了一个数据结构PCB

OPCB作为进程的一部分，记录了OS所需的、用于描述进程当前情况以及管理进程运行状态的全部信息，是OS中最重要的记录型数据结构

OPCB的作用是使一个在多道程序环境下不能独立运行的程序（含数据），成为一个能独立运行的基本单位，即一个能与其他进程并发执行的进程

○具体作用：

## ○作为独立运行基本单位的标志：

○当一个程序（含数据）配置了PCB后，就表示它已是一个能在多道程序环境下独立运行的、合法的基本地位

## ○实现间断性运行方式：

○在多道程序环境下，程序是采用“停停走走”这种间断性的方式运行的，当进程因阻塞而暂停运行时，它必须保留自己运行时的CPU现场信息，因为其再次被调度运行时，还需要恢复CPU现场信息，在有了PCB后，系统就可以将CPU现场信息保存在被中断进程的PCB中，供该进程再次被调度运行而须恢复CPU现场信息时使用

○提供进程管理所需要的信息：

○当调度程序调度到某进程时，只能根据该进程PCB中记录的程序和数据在内存或外存起始地址中找到相应的程序和数据

○在进程运行过程中，当进程需要访问文件系统中的文件或I/O设备时，也都需要借助PCB中的信息

○还可根据PCB中的资源清单了解到该进程所需的全部资源等信息

## ○提供进程调度所需要的信息：

○只有处于就绪状态的进程才能被调度运行，而在PCB中就提供了进程所处状态等信息，如果进程处于就绪状态，系统便会把它插入进程就绪队列中，等待调度程序的调度

## ○实现与其他进程的同步与通信：

○进程同步机制是用于实现各进程的协调运行的，在采用信号量机制时，它要求在每个进程中都要设置相应

的用于同步的信号量

○在PCB中还具有用于实现进程通信的区域或通信队列指针等

## ③PCB的信息

○进程标识符：

○外部标识符：

○为了方便用户（进程）对进程的访问，须为每个进程设置一个外部标识符，它是由创建者提供的，通常由字母和数字组成

○还可设置用户标识符，以指示拥有该进程的用户

○内部标识符：

○赋予每个进程唯一的一个数字标识符，它通常是一个进程的序号

○处理机状态：处理机状态信息，也称为处理机的上下文，主要是由处理机的各种寄存器中的内容组成的

○通用寄存器：它们可被用户程序访问，用于暂存信息

○指令计数器：其中存放了要访问的下一条指令的地址

○程序状态字寄存器：其中含有状态信息，如条件码、执行方式、中断屏蔽标志等

○用户栈指针寄存器：指每个用户进程都有一个或若干个与之相关的系统栈，用于存放进程和系统的调用参数及调用地址

○处理机处于执行状态时，正在处理的许多信息都是放在寄存器中的

○当进程被切换时，处理机状态信息都必须保存在相应的PCB中，以便在该进程被重新调度时，能再从断点处继续执行

## ○进程调度信息：

○进程状态：指明进程的当前状态，作为进程调度和对换时的依据

○进程优先级：描述进程使用处理机的优先级别（用一个整数表示），优先级高的进程应优先获得处理机

○进程调度所需要的其他信息：如进程已等待CPU的时间总和、进程已执行时间总和等，它们与所采用的进程调度算法有关

○事件：指进程由执行状态转换为阻塞状态所等待发生的事件，即阻塞原因

## ○进程控制信息：

\- 程序和数据的地址：即进程中程序和数据的内存或外存起始地址，便于再调度到该进程执行时，能从PCB中快速找到其程序和数据

○进程同步和通信机制：这是实现进程同步和进程通信时所必需的机制，如消息队列指针、信号量等，它们可能会全部或部分放在PCB中

○资源清单：在该清单中列出了进程在运行期间所需的全部资源（除CPU外）

○链接指针：它给出了本进程所在队列中的下一个进程的PCB的始址

## ④PCB的组织方式

○线性方式：

![](images/p05_a02ed066b820049e88fffe800c400cf27ce79992e65316d219dfe3406ed9985c.jpg)

○将系统中所有的PCB都组织在一张线性表中，将该表的起始地址存放在内存的一个专用区域中

○该方式实现简单且开销小，但每次查找时都需要扫描整张表，因此适合进程数目不多的系统

## ○链接方式：

![](images/p05_aa10b4f966ff4bebfb19cdf101f256fcf1bac180d93860a32ef171049394a7a9.jpg)

○通过PCB中的链接字，将具有相同状态的进程的PCB分别链接成一个队列，这样即可形成就绪队列、若干个阻塞队列和空闲队列等

## ○索引方式：

![](images/p05_986cf1a9f748f5a36865765168901a9d57b645a6f51aa6f6e4a88f9560d95fc8.jpg)  
○系统根据所有进程状态的不同，建立几张索引表，如就绪索引表、阻塞索引表等，并把各索引表在内存中的起始地址记录在内存的一些专用单元中  
○在每个索引表的表目中，记录具有相应状态的某个PCB在PCB表中的地址

## 5. 进程的控制

## ①进程的创建

○进程的层次结构：

Oos中允许一个进程创建另一个进程，通常把创建进程的进程称为父进程，被创建的称为子进程

○子进程可以继续创建其自己的子进程（即父进程的孙进程）

○子进程可以继承父进程所拥有的资源（打开的文件，分配的缓冲区），当子进程被撤销时，应将从父进程那里获得的资源归还父进程

通常，在撤销父进程时，也必须同时撤销所有的子进程（此处有争议，在实际执行中，有些OS是不会在撤销父进程时撤销子进程的）

○引起进程创建的事件：

○用户登陆：分时系统中，用户在终端输入登录命令后，若登录成功，则系统会为该用户创建一个进程，并插入就绪队列

○作业调度：多道批处理系统中，作业调度程序按一定的算法调度到某个队列中

○提供服务：运行中的用户程序提出某种请求后，系统专门创建一个进程为用户提供所需服务（如打印文件创建打印进程）

○应用请求：上面三种情况是OS内核为用户创建新进程，针对应用请求则是用户进程自己创建新进程，进程间并发执行完成任务

## ○进程的创建步骤：

○在系统中每当出现创建新进程的请求时，OS便会调用进程创建原语，并按下述步骤创建一个新进程

○申请空白PCB，为新进程申请一个唯一的数字标识符

○为新进程分配其运行所需的资源，包括各种物理和逻辑资源，如内存、文件、IO设备、CPU时间

## ○ 初始化PCB:

○初始化标志信息，将系统分配的标识符和父进程标识符填入新PCB

○初始化处理机状态信息，使程序计数器指向程序的入口地址，使栈指针指向栈顶初始化处理机控制信息，将进程的状态设置为就绪状态或静止就绪状态，通常还须将其设置为最低优先级

○如果进程就绪队列能够接纳新进程，就将新进程插入就绪队列

## ○当进程创建新进程时，有两种执行的可能：

○父进程与子进程并发执行

○父进程等待，直到其某个或全部子进程执行完毕

## ○新进程的地址空间也有两种可能：

○子进程是父进程的复制品（即子进程具有与父进程相同的程序和数据）

○子进程加载另一个新程序

## ②进程的终止

○引起进程终止的事件：

○正常结束：

○进程的任务已完成，准备退出运行

○任何系统中都应有一个用于表示进程已经运行完成的指示，通常会在程序的最后安排一条指令，用于向

OS表示运行已结束，程序运行到该指令时，会产生一个中断通知OS本进程运行完毕

## ○异常结束：

○指进程在运行时，发生了某种异常事件，使程序无法继续运行

○越界错：程序所访问的存储区已越出该进程所占存储区域的范围

○保护错：进程试图去访问一个不允许访问的资源或文件，或者以不适当的方式进行访问

○指令错：程序试图去执行一条不存在的指令（非法指令），出现该错误的原因可能是程序错误地转移到了数据区，把数据当成了指令

○特权指令错：进程试图去执行一条只允许OS执行的指令

○运行超时：进程的运行时间超过了设定的最大值

○等待超时：进程等待某事件的时间超过了指定的最大值

○算术运算错：进程试图去执行一个被禁止的运算

○I/O错：在I/O过程中发生了错误

## ○外界干预：

○指进程应外界的请求而终止运行

○操作员或OS干预：例如发生系统死锁，则由操作员或OS采取终止某些进程的方式，把系统从死锁状态中解救出来

○父进程请求：当子进程已完成父进程所要求的任务时，父进程可以提出请求以结束该子进程

○父进程终止：即当父进程终止时，它的所有子孙进程都应当结束，因此，OS在终止父进程的同时，也会将它的所有子孙进程终止

## ○进程的终止步骤：当系统中发生了要求终止进程的某事件后，OS便会调用进程终止原语，按下述步骤终止指定的进程

○根据被终止进程的标识符，从PCB集合中检索出该进程的PCB，并从该进程的PCB中读出该进程的状态

○若被终止进程正处于执行状态, 则立即终止该进程的执行, 并置调度标志为真, 以指示该进程被终止后应重新进行调度

○若该进程还有子孙进程，则还应终止其所有子孙进程，以防止它们成为不可控的进程

○将被终止的进程所拥有的全部资源，或归还给其父进程，或归还给系统

○将被终止进程的PCB从所在队列（或链表）中移出，等待其他程序来搜集信息

## ③进程的阻塞和唤醒

○引起进程阻塞与唤醒的事件：

○向系统请求共享资源失败：进程在向系统请求共享资源时，由于系统已无足够的资源分配给它，此时进程会因不能继续运行而将自身状态转变为阻塞状态

○等待某种操作的完成：当进程启动某种操作后，如果该进程必须在该操作完成之后才能继续执行，则应先将该进程阻塞起来，以等待该操作完成

○新数据尚未到达：对于相互合作的进程，如果一个进程需要先获得另一进程提供的数据后，才能对该数据进行处理，则只要其所需数据尚未到达，进程便会阻塞

○等待新任务的到达：某些（特别是在网络环境下的）OS中，往往会设置一些特定的系统进程，每当这种进程完成任务后，便会把自己阻塞起来，以等待新任务的到来

○进程的阻塞步骤：如果发生了上述某事件，进程便会通过调用阻塞原语block将自己阻塞，由此可见，阻塞是进程自身的一种主动行为

○进入block阶段后，由于该进程还处在执行状态，OS停止执行该进程，PCB中改为阻塞态

○将PCB插入阻塞队列

○转至调度程序进行重新调度操作

○进程的唤醒步骤：当被阻塞进程所期待的事件发生时，例如它所启动的I/O操作已完成，或其所期待的数据已到达，有关进程（如提供数据的进程）就会调用唤醒原语wakeup以将等待该事件的进程唤醒

○将被阻塞的进程从等待该事件的阻塞队列中移出，将其PCB中的现行状态改为就绪

○将该PCB插入就绪队列

○阻塞原语和唤醒原语是一对作用相反的原语，使用它们时必须成对使用

## ④进程的挂起和激活

○进程的挂起步骤：当系统中出现引发进程挂起的事件时，OS就会利用挂起原语suspend将指定进程或处于阻塞状态的进程挂起

○检查被挂起进程的状态，若为活动就绪状态，则将其改为静止就绪状态

○针对处于活动阻塞状态的进程，将其状态改为静止阻塞状态

○为了方便用户或父进程考查该进程的运行情况，把该进程的PCB复制到某指定的内存区域

○若被挂起的进程正在执行，则转向调度程序重新调度

○进程的激活步骤：当系统中出现激活进程的事件时，OS就会利用激活原语active将指定进程激活

○首先将进程从外存调入内存，然后检查该进程的现行状态，若是静止就绪，则将其改为活动就绪；若是静止阻塞，则将其改为活动阻塞

○假如采用的是抢占调度策略，则每当有静止就绪进程被激活而插入就绪队列时，便应检查是否要进行重新调度，即由调度程序将被激活进程与当前进程两者的优先级进行比较，如果被激活进程的优先级较低，就不必重新调度；否则，立即终止当前进程的运行，并把处理机分配给刚被激活的进程

## 6. 进程通信

## ①共享存储器系统

○基于共享数据结构的通信方式：

○在这种通信方式中，要求各进程共享某些数据结构，以实现各进程间的信息交换，如在生产者-消费者问题中的有界缓冲区

\- iOS仅提供共享存储器，由程序员负责对共享数据结构进行设置和对进程间同步进行处理

○这种通信方式仅适用于传送相对较少量的数据，通信效率低下，属于低级进程通信○基于共享存储区的通信方式：

○为了传送大量数据，在内存中划出了一块共享存储区，各进程可通过对该共享存储区的读/写来交换信息、实现通信，数据的形式和位置（甚至访问）均由进程负责控制

○这种通信方式属于高级进程通信

○需要通信的进程在通信前先向系统申请获得共享存储区中的一个分区，并将其附加到自己的地址空间中，进而便可对其中的数据进行正常的读/写，读/写完成或不再需要时，将分区归还给共享存储区即可

## ②管道 (pipe)

○指用于连接一个读进程和一个写进程以实现它们之间通信的一个共享文件，又名plpe文件

○工作流程：

○向管道（共享文件）提供输入的发送进程（即写进程），会以字节流形式将大量的数据送入管道

○接收管道输出的接收进程（即读进程），则会从管道中接收（读）数据

○即当一个进程正在对管道执行读/写操作时，其他（另一）进程必须等待

○同步:

○即当写（输入）进程把一定数量（如4KB）的数据写入管道后，便去睡眠（等待），直到读（输出）进程取走数据后，再把它唤醒

○当读进程读一空管道时，也应睡眠（等待），直至写进程将数据写入管道后，再把它唤醒

## ○确定对方是否存在:

○只有确定了对方已存在时，才能进行通信

## ③消息传递系统

○在该机制中，进程不必借助任何共享数据结构或存储区，而是会以格式化的消息（message）为单位，将通信的数据封装在消息中，并利用OS提供的一组通信命令（原语），在进程间进行消息传递，完成进程间的数据交换

○实现方式:

○直接通信方式：指发送进程利用OS所提供的发送原语，直接把消息发送给目标进程

○间接通信方式：指发送进程和接收进程都通过共享中间实体（称为信箱）的方式进行消息的发送和接收，进而完成进程间的通信

![](images/p05_6de12ba0112dec19a3fb62563b38e90a31587467acbb42d551d4a35887763056.jpg)

## ④信号

○信号是一种用于通知进程有某种事件发生的机制

○不同的系统事件对应不同信号类型，每类信号对应一个序号

○进程PCB中用位图记录待处理信号和被屏蔽信号

○信号的发送方式：

○内核检测到特定事件自动发信号（如非法指令→SIGILL）

○进程调用kill（pid，信号）主动给目标进程或自己发信号

○信号的处理方式：

○执行系统默认处理（如终止进程）

○执行用户自定义处理程序（如输出“hello world”后继续运行）

## 2.2 线程

## 1. 线程的基本概念

![](images/p05_0738c191590dcc9d9c4cb8bfd28d8377a2b2884b9e1dfbfab033583ac1b456a0.jpg)  
单线程的地址空间

![](images/p05_67447e698dafc86177a0b3730baa30b46b4e77a0f63ad41684d51ceba8ba870b.jpg)  
多线程的地址空间

○线程（Thread）是轻量级进程，引入线程后：  
○进程变为资源分配的基本单位  
○线程变为CPU调度的基本单位  
○线程只是作为独立调度和分派的单位，但是它们没有独立的地址空间（共享进程的地址空间），也没有掌握资源，完全依附于进程

<table><tr><td>每个进程中的内容</td><td>每个线程中的内容</td></tr><tr><td>地址空间</td><td>程序计数器</td></tr><tr><td>全局变量</td><td>寄存器</td></tr><tr><td>打开文件</td><td>栈</td></tr><tr><td>子进程</td><td>状态</td></tr><tr><td>堆</td><td rowspan="2"></td></tr><tr><td>...</td></tr></table>

○每个线程都有自己独立的栈，并且线程之间没有做保护措施，每个线程的堆栈可以被其他线程读写甚至清除，由一个线程打开的文件也可以被其他线程读写

## 2. 进程与线程的比较

①调度的基本单位

○在传统OS中：

○进程是独立调度与分派的基本单位

○进程切换需保存/恢复完整上下文，开销大

○在引入线程的OS中:

○线程成为调度与分派的基本单位

○线程切换只需保存少量寄存器内容，代价远低于进程切换

○同一进程内的线程切换不会引起进程切换，跨进程的线程切换会引起进程切换

## ②并发性

○引入线程后，不仅进程间可并发执行，同一进程内多个线程也可并发

○不同线程可同时执行不同任务，提高系统并发性与资源利用率

## ③拥有资源

○进程是系统中拥有资源的基本单位

○线程几乎不拥有资源，仅有少量维持自身运行所需的资源：

○线程控制块（TCB）

○程序计数器、寄存器组、栈空间

○同一进程内的多个线程共享进程资源，包括：

○地址空间（每个线程可访问相同的虚拟地址）

○打开的文件、信号量、定时器、I/O设备等

## ④独立性

○线程间独立性 < 进程间独立性:

○进程间为防止互扰，拥有独立的地址空间与资源

○线程间为提高并发与协作效率，共享所属进程的内存与资源

○同一进程的所有线程可访问该进程地址空间中的全部数据：

○一个线程的堆栈可被其他线程读写

○一个线程打开的文件可被其他线程共享使用

○线程通信方便但需防止相互干扰

## ⑤系统开销

○创建/撤销进程：需分配或回收 PCB、内存、I/O 等资源，开销大

○创建/撤销线程：仅需少量管理信息，开销远小于进程

○切换代价：

○线程切换仅需保存少量寄存器内容

○进程切换需上下文切换、页表切换等，代价更高

## ⑥支持多处理机系统

○在传统单处理机系统中：

○进程由单个处理器执行

○仅支持单线程进程

○在多处理机系统中：

○一个进程可分配到多个处理器执行

○多线程进程在多个处理器上并行执行，提高速度

○支持多处理器系统可显著加速进程执行，无需外部引入多线程模型即可并行运行

## 3. 线程的状态

○就绪态：有资源缺CPU

○执行态：有资源有CPU

○阻塞态：无资源有CPU，释放CPU

## 4. 线程控制块

○线程控制块（TCB）用于管理和控制线程，每个线程都有一个TCB

OTCB通常包含:

○线程标识符：唯一标识线程

○寄存器：包含程序计数器、状态寄存器等内容

○线程执行状态：描述线程当前的运行状态

○优先级：线程调度的优先级

○专有存储：线程专属的存储区域

○信号屏蔽：线程执行时屏蔽的信号

○线程栈指针：指向用户自己堆栈的指针和指向内核栈的指针，保存局部变量与返回地址等

## 5. 线程的创建与终止

## ①线程的创建

○用户程序在启动时,通常只有一个初始化线程在执行,它利用一个线程创建函数来创建新线程,并返回一个线程标识符

## ②线程的终止

○终止线程通过调用相应的函数执行终止操作，大多数OS中，线程被终止后不会立即释放它所占有的所有资源，只有当进程中的其他线程执行了分离函数后，被终止的线程才会与资源分离，此时的资源才能被其他线程利用

○已被终止但尚未释放资源的线程，仍可被需要它的线程所调用以恢复运行

## 6. 线程的实现

## ①内核支持线程KST

○特点：

○在操作系统的内核空间中创建、管理和调度

○每个内核支持线程有自己的TCB，内核通过TCB来感知并管理线程的状态和资源

○在多处理机系统中，内核能同时调度多个线程并行执行

○如果线程被阻塞，内核可以调度该进程中的其他线程运行

## ○优点：

○在多处理机系统中，内核能够同时调度统一进程中的多个线程并行运行

○如果进程中的一个线程被阻塞，内核可以调度该进程中的其他线程来占有处理机并执行，也可以运行其它进程中的线程

○内核支持线程具有很小的数据结构和堆栈，线程的切换比较快，开销小

○内核本身可以使用多线程技术，提高系统执行速度

## ○缺点：

○对用户的线程切换来说，模式切换的开销大

○在同一个进程中，从一个线程切换到另一个线程时需要从用户态转到内核态进行，这是因为用户进程的线程在用户态运行，而线程调度和管理是在内核中实现的，系统开销较大

## ②用户级线程ULT

## ○特点：

○在用户空间中实现，所有线程的创建、调度、切换等都由用户程序控制

○与内核线程不同，无需内核支持（内核完全不知道ULT的存在），进程控制块（PCB）中的线程控制块（TCB）由用户空间管理

○对于设置了ULT的系统，其调度仍是以进程为单位进行的

## ○优点：

○线程切换不需要转换到内核空间：对一个进程而言，其所有线程的管理数据结构均在该进程的用户空间中，管理线程切换的线程库也在用户空间运行，因此进程不用切换到内核方式来做线程管理，从而节省了模式切换的开销

○调度算法可以是进程专用的：在不干扰OS调度的情况下，不同的进程可以根据自身需要选择不同的调度算法，以对自己的线程进行管理和调度，而与OS的低级调度算法无关

○用户级线程的实现与OS平台无关：因为面向线程管理的代码属于用户程序的一部分，所有的应用程序都可以共享这段代码，因此ULT甚至可以在不支持线程机制的OS平台上实现

## ○缺点：

○系统调用的阻塞问题：在基于进程机制的OS中，大多数系统调用都会使进程阻塞，因此，当线程执行一个系统调用时，不仅该线程会被阻塞，而且进程内的所有线程均会被阻塞，而在KST方式下，进程中的其他线程仍然可以运行

○在单纯的ULT实现方式中，多线程应用不能利用多处理机可以进行多重处理的这一优点：内核每次分配给一个进程的仅有一个CPU，因此，进程中仅有一个线程能执行，在该线程放弃CPU之前，其他线程只能等待

## ③两种线程的组合方式

![](images/p05_18e5c1dd95489646321153c7ae03f8b0f13bcaa420e4e01f009bfe80c14521d4.jpg)  
多对一模型

![](images/p05_1a48948014e2605ca8fff64030f5511138b6abfe6f912ecd3aab56c81b788d67.jpg)  
一对一模型

![](images/p05_9df0b384bff472892198ff2a5f1389bbca9d76d6a728c092e3316ffec4e45aa0.jpg)  
多对多模型

○多对一模型：多个用户级线程（ULT）映射到一个内核支持线程（KST）上

○线程调度：线程的调度与管理完全在用户空间完成，内核不参与

○限制：

○只有一个线程能访问内核，其他线程被阻塞

○即使有多个线程，也只能在单核处理器上运行
○优点：

○线程管理的开销小，效率高

○适合多线程管理且不需要频繁访问内核的任务

○缺点：

○如果一个线程阻塞，整个进程都被阻塞

○无法利用多核并行处理

○一对一模型：每个用户级线程（ULT）映射到一个内核支持线程（KST）上

○线程调度：每个线程都有自己的KST，内核负责调度

○优点：

○当一个线程阻塞时，允许调度另一个线程运行，它提供了比多对一模型更好的并发性能

○在多处理机系统中，它允许多个线程并行地运行在多处理机系统上
○缺点：

○每个ULT都需创建一个KST，线程数量受限，开销大

○多对多模型：多个用户级线程（ULT）映射到多个内核支持线程（KST）上，KST的数目可以根据应用进程和系统的不同而变化，其可以比ULT数少，也可以与之相等

○线程调度：通过内核管理的多个KST分配多个ULT，允许更灵活的调度

○结合多对一和一对一模型的优点

## 2.3 处理机调度

## 1. 处理机调度概述

①处理机调度的层次

○高级调度（作业调度、长程调度）：

○调度对象：作业

$\bigcirc$ 功能：根据某种算法，决定将外存上处于后备队列中的哪几个作业调入内存，为它们创建进程、分配必要的资源，并将它们放入就绪队列

○特点：主要用于多道批处理系统中，而在分时系统和实时系统中，不设置高级调度

○低级调度（进程调度、短程调度）：

○调度对象：进程

○功能：根据某种算法，决定就绪队列中的哪个进程应获得处理机，并由分派程序将处理机分配给被选中的进程

○特点：低级调度是最基本的一种调度，在多道批处理、分时和实时这3种系统中，都必须配置这种调度

○中级调度（内存调度）：

○实际上就是存储器管理中的对换功能

把那些暂时不能运行的进程调至外存等待，此时进程的状态称为就绪驻外存状态（或挂起状态），当它们已具备运行条件且内存稍有空闲时，由中级调度来决定把外存上的那些已具备运行条件的就绪进程再重新调入内存，并修改它们的状态为就绪状态，挂在就绪队列上等待

## ②调度的目标

○资源利用率：

$$
\mathrm{CPU利用率} = \frac {\mathrm{CPU有效工作时间}}{\mathrm{CPU有效工作时间} + \mathrm{CPU空闲等待时间}}
$$

○公平性：指应使各进程都获得合理的CPU时间，以防止发生进程饥饿现象

○公平性是相对的，相同类型的进程应获得相同的服务；但对于不同类型的进程，由于它们的紧急程度或重要性不同，为它们提供的服务也应不同

○系统吞吐量：指单位时间内CPU完成作业的数量

○长任务需要较长CPU时间，可能降低系统吞吐量

○短任务需要较少CPU时间，可能提升系统吞吐量

○合理的调度算法可以提高短任务的处理效率，进而提高系统吞吐量

○周转时间：指从作业提交到作业完成的时间，是作业等待、在就绪队列中排队、在CPU上运行及I/O操作所花费时间的总和

○周转时间=作业完成时间-作业提交时间

○平均周转时间=（作业1的周转时间+...+作业n的周转时间）/n

○带权周转时间=作业周转时间/作业实际运行时间

○平均带权周转时间=（作业1的带权周转时间+...+作业n的带权周转时间）/n

○等待时间：指进程处于等待CPU的时间之和

○响应时间：指从用户提交请求到系统首次产生相应所用的时间

## 2. 进程调度的实现

## ①进程调度的任务

○保存CPU现场信息：

○在进行进程调度时，首先需要保存当前进程的CPU现场信息，如程序计数器、多个通用寄存器等中的内容
○按某种算法选取进程：

○调度程序须按某种算法从就绪队列中选取一个进程，将其状态改为运行状态，并准备把CPU分配给它
○把CPU分配给进程：

○由分派程序把CPU分配给该进程，此时需要将选中进程的PCB内有关CPU的现场信息装入CPU相应的各个寄存：中，并把CPU的控制权交给该进程，以使其能够从上次的断点处恢复运行

## ②进程调度的机制

![](images/p05_06508d74b317ac9dc43a03fe1d8acf27566bd8f2dd6bb33b860f41ba4dde23ec.jpg)

## ○排队器：

○为了提高进程调度的效率，应事先将系统中的所有就绪进程按照一定的策略排成一个或多个队列，以便调度程序能最快地找到它们

○以后每当有一个进程转变为就绪状态时，排队器便将它插入相应的就绪队列

## ○分派器：

○分派器将进程调度程序所选定的进程从就绪队列中取出，然后进行从分派器到新选进程间的上下文切换，以将CPU分配给新选进程

## ○上下文切换器：

○在对处理机进行切换时，会发生两对上下文的切换操作：

○第一对上下文切换时，OS将保存当前进程的上下文，即把当前进程的CPU寄存器内容保存到该进程的

PCB内的相应单元，而装入分派程序的上下文，则可以方便分派程序运行

○第二对上下文切换是移出分派程序的上下文，把新选进程的CPU现场信息装入CPU的各个相应寄存器中，以便新选进程运行

○上下文切换流程：

○挂起一个进程，将CPU上下文保存到PCB，包括程序计数器和其他寄存器

○将进程的PCB移入相应的队列，如就绪、在某事件阻塞等队列

○选择另一个进程执行，并更新其PCB

○恢复新进程的CPU上下文

○跳转到新进程PCB中的程序计数器所指向的位置执行

○上下文切换只能发生在内核态（因为进程调度是操作系统的核心服务，必须在内核态下执行操作系统的调度代码）

## ③进程调度的方式

○非抢占调度方式：

一旦把处理机分配给某进程，就会一直让它运行下去，不会因为时钟中断或其他原因去抢占处理机

○适用于大多数批处理系统，但不能用于分时系统和大多数实时系统

○可能引起进程调度的事件：

○正在执行的进程运行完毕，或因发生某事件而使其无法继续运行

○正在执行的进程因提出I/O请求而暂停执行

○在进程通信或同步过程中执行了某种原语操作，如Block原语

## ○抢占调度方式：

○允许调度程序根据某种原则去暂停某个正在执行的进程，并将已分配给该进程的处理机重新分配给另一进程

○抢占调度方式可以防止一个长进程长时间地占用处理机，以确保处理机能为所有进程提供更为公平的服务

○在分时系统中，只有采用抢占调度方式才有可能实现人机交互

○在实时系统中，抢占调度方式能满足实时任务的需求

○抢占原则：

○优先级原则：允许优先级高的新到进程抢占当前进程的处理机，即当有新进程到达时，如果它的优先级比

当前进程的优先级高，则调度程序将剥夺当前进程的运行，并将处理机分配给新到进程

○短进程优先原则：允许新到的短进程抢占当前长进程的处理机，即当新到进程比当前进程（尚须运行的时间）明显短时，将处理机分配给新到的短进程

○时间片原则：各进程按时间片轮转运行时，当正在执行的进程的一个时间片用完后，便停止该进程的执行而重新进行调度

## ④闲逛进程

○当进程切换时，若系统中没有就绪进程，则会调度闲置进程（Idle Process）运行，它的PID为0

○若没有其他进程就绪，则该进程就一直运行，并在指令周期间测试中断

○闲置进程的优先级最低，没有就绪进程时才会运行该进程，只要有进程就绪，就会立即让出CPU

○闲置进程不需要CPU之外的资源，它不会被阻塞

## 3. 调度算法

## ①先来先服务FCFS调度算法

○工作原理：

○系统将按照作业/进程到达的先后次序来进行调度

○在作业调度中，FCFS调度算法每次从备作业队列中选择最先进入该队列的一个或几个作业，将它们调入内存，分配必要的资源，创建进程并放入就绪队列

○在进程调度中，FCFS调度算法每次从就绪队列中选择最先进入该队列的进程，将CPU分配给它，使之投入运行，直到运行完成或因某种原因阻塞时才释放CPU

○属于非抢占式调度算法

○利于长作业/进程，不利于短作业/进程

○利于CPU繁忙型作业/进程，不利于I/O繁忙型作业/进程

## ②短作业优先SJF调度算法

○工作原理：

○以作业/进程的长短来计算优先级，作业/进程越短，其优先级越高

○当作业需要调度时，系统会从外存中的作业队列中选择运行时间最短的一个，优先将它调入内存执行

○当进程需要调度时，系统会从就绪队列中选择运行时间最短的一个，优先为之分配CPU执行○特点：

○默认非抢占式，如果是抢占式SJF，作业/进程的剩余时间越短，优先级越高，越先被调度

○平均等待时间和平均周转时间最优

○对长作业非常不利，长作业的周转时间会明显增长

○总是优先调度短作业，导致长作业饥饿

○完全没有考虑作业的紧迫程度，故不能保证紧迫性作业能得到及时处理

## ③高响应比优先HRRN调度算法

○工作原理：

○为每个作业引入一个动态优先级，即优先级是可以改变的，例如令它能够随等待时间的延长而增加，那么长作的优先级就会在等待期间不断提高，且在等待足够长的时间后，长作业其必然会获得处理机

$$
\mathrm{响应比} R _ {p} = \frac {\mathrm{等待时间} + \mathrm{要求服务时间}}{\mathrm{要求服务时间}}
$$

○特点：

○如果作业的等待时间相同，则要求服务时间越短，优先级越高，此时HRRN调度算法类似于SJF调度算法，有利于短作业

○当作业的要求服务时间相同时，其优先级又取决于等待时间，此时HRRN调度算法又类似于FCFS调度算法

○对于长作业的优先级，其可随等待时间的增加而提高，当作业的等待时间足够长时，其也可获得处理机，克服饿现象

## ④优先级调度算法

## ○工作原理：

○基于进程的紧迫程度，由外部赋予进程相应的优先级，根据该优先级进行调度，这样就可以保证紧迫性进程优先运行

## ○分类：

○非抢占式优先级调度算法：一旦把处理机分配给就绪队列中优先级最高的进程，该进程便会一直执行下去直至完成，或者当该进程因发生某事件而放弃处理机时，系统方可将处理机重新分配给优先级次高的进程

○抢占式优先级调度算法：在把处理机分配给优先级最高的进程并使之执行时，只要出现了另一个优先级更高的进程，调度程序就会将处理机分配给新到的优先级更高的进程

## ○优先级：

○静态优先级：

○静态优先级是在创建进程时确定的，其在进程的整个运行期间保持不变

○通常根据进程类型、进程对资源的需求、用户要求来确定优先级

○1简单易行，系统开销小，但不够精确，可能会出现优先级低的进程长期未被调度的情况

○指在创建进程之初，先赋予进程一个优先级，然后优先级会随进程的推进或等待时间的增加而改变，以便获得更好的调度性能

○当采用抢占式优先级调度算法时，若再规定当前进程的优先级随运行时间的推移而下降，则可防止一个长作业长期垄断处理机

## ⑤时间片轮转RR调度算法

## ○工作原理：

○系统会将所有的就绪进程按FCFS策略排成一个就绪队列，设置每隔一定时间（如30ms）便产生一次中断，去激活进程调度程序进行调度，把处理机分配给队首进程，并令其执行一个时间片，当它运行完后，再把处理机分配给就绪队列中新的队首进程，同样地让它也执行一个时间片，这样，就可以保证就绪队列中的所有进程，在确定的时间段内，都能获得一个时间片的处理机时间

## ○进程切换时机：

○若一个时间片尚未用完而正在运行的进程便已经完成，则立即激活调度程序，将已经运行完成的进程从就绪队列中删除，再调度就绪队列中新的队首进程运行，并启动一个新的时间片

○当一个时间片用完时，计时器中断处理程序会被激活，此时，如果进程尚未运行完毕，调度程序就把它送往就绪队列的末尾

## ○特点:

○若时间片足够大，以至于所有进程都能在一个时间片内执行完毕，则退化成FCFS

○若时间片很小，则CPU将在进程间过于频繁地切换，使CPU开销增大，而真正用于运行用户进程的时间将减少⑥多级反馈队列调度算法

![](images/p05_c8e470a2d8b61bfdccb11bdc89ec6a9e52b9165dfa38539b1c179f5a1617e9f7.jpg)  
(时间片: $s_{1}<s_{2}<\ldots<s_{n}$ )

## ○工作原理：

## ○设置多个就绪队列：

○在系统中设置多个就绪队列，并为每个队列赋予不同的优先级

○第一个队列的优先级最高，第二个队列次之，其余队列的优先级依次降低

○优先级越高的队列中，其时间片越小

## BOK408-操作系统知识点速查手册

○每个队列都采用FCFS调度算法：

○当新进程进入内存后，首先将它放入第一个队列的末尾，按FCFS策略等待调度

○当轮到该进程执行时，如果它能在该时间片内完成，则可撤离系统

○否则（即它在该时间片结束时尚未完成），调度程序将其转入第二个队列的末尾等待调度

○如果它在第二个队列中运行一个时间片后仍未完成，则再将它放入第三个队列，依此类推

○当进程最后被降到第n队列后，在第n队列中便采取RR方式运行

○按队列优先级调度：

○调度程序首先调度最高优先级队列中的各进程运行，仅当第一队列空闲时，才调度第二队列中的进程运

行，换言之，仅当第1（I-1）队列均空时，才会调度第I队列中的进程运行

○如果处理机在第I队列中为某进程服务时，又有新进程进入任一优先级较高的队列，则须立即把正在运行的进程放回到第I队列的末尾，并把处理机分配给新到的高优先级进程

## ○特点：

○终端型用户：

○由于终端型用户提交的作业多属于交互型作业，通常较小，系统只要能使这些作业在第一队列规定的时片内完成，便可使终端型用户感到满意

○短批处理作业用户：

○对于这类作业，如果可在第一队列中执行完成，则能获得与终端型作业一样的响应时间

$\bigcirc$ 对于稍长的短作业，也只须在第二和第三队列各执行一个时间片即可完成，其周转时间仍然较短 $\bigcirc$ 长批处理作业用户：

○对于这类作业，其将依次在第1，2，…，n个队列中运行，然后再按RR方式运行，用户不必担心其作长期得不到处理

## ⑦基于公平原则的调度算法

○保证调度算法：

○跟踪计算每个进程自创建以来已经执行的处理时间

○计算每个进程应获得的处理机时间，即自创建以来的时间除以n

○计算进程获得处理机时间的比率，即进程实际执行的处理时间和应获得的处理机时间之比

○比较各进程获得处理机时间的比率，例如，进程A的比率为0.5，进程B的比率为0.8，进程C的比率为1.2，则通比较发现，进程A的比率最低

○调度程序应选择比率最小的进程，将处理机分配给它，并让它一直运行，直到它的比率超过最接近它的进程的率为止

## ○公平分享调度算法：

○通过调整调度策略，确保每个用户的处理时间与其资源使用量成正比

○假设有两个用户，用户1有4个进程（A、B、C、D），用户2有1个进程（E）：

○为确保两用户获得相同处理时间：调度序列为A E B E C E D E A E B E C E D E...

○若希望用户1所获得的处理机时间是用户2的2倍：调度序列为A B E C D E A B E C D E...

## 4. 多处理机调度

## ①多处理机系统的类型

○对称多处理机（symmetric multiprocessing，SMP）系统：该类系统中所包含的各CPU在功能和结构上都是相同的，当前的绝大多数多处理机系统都属于SMP系统

○非对称多处理机（asymmetric multiprocessing，ASMP）系统：该类系统中有多种类型的CPU，它们的功能和结构各不相同，该类系统中只有一个主处理机，其余的都是从处理机

## ②进程（线程）调度方式

○自调度方式：

○系统中设置一个公共的进程（线程）就绪队列，所有处理器在空闲时，可以自己去该队列里取得一进程（线程）来运行

○优点：

○公共就绪队列可以按照单处理机系统中的方式组织

○只要公共就绪队列不空，就不会出现处理机空闲的情况，不会忙闲不均

○瓶颈问题：整个系统只有一个就绪队列，处理器必须互斥访问队列，容易形成系统瓶颈

○低效性：线程阻塞后重新就绪时，只能进入这唯一的就绪队列，但是回到阻塞前的处理器上的概率很低。如果每台处理器上都有cache，那就要重新走cache缺失流程了

○线程切换频繁：一个应用中的多个线程一般会相互合作，自调度方式下这些线程很难同时获得处理器运行，会让某些线程因为合作线程没得到处理器而被阻塞，进而被换下处理器

## ○成组调度方式：

○将一个进程中的一组线程分配到一组处理器上执行

○面向所有应用程序平均分配处理器时间：假设有N个处理机和M个应用程序，每个应用程序最多N个线程，那么每个应用程序最多有 $\frac{1}{M}$ 的时间去占有N个处理机

○面向所有线程平均分配处理器时间：按照线程数量来分配处理器时间

○优点：如果一组相互合作的进程能够并行执行，那么就能有效地减少进程（线程）阻塞的情况发生，进一步减少线程的切换，从而使系统性能得到改善，每次调度又能解决一组线程的处理机分配问题，所以可以显著地减少调度频率

## ○专用处理机分配方式：

○指一个应用程序执行期间，专门为这应用程序分配一组处理机，每个线程占一个处理机，这组处理机供该应用程序专用，直到该应用程序完成

○这种方式会造成处理机的严重浪费，如果有线程为了和另一个线程保持同步而阻塞，就会让一个处理机空闲，但在并发程度很高的处理机环境里仍然适用

○在具有数十个或者几百个处理机的高度并行系统中，一个处理机的利用率就不那么重要了，在这种条件下，每个进程（线程）专用一台处理机能完全避免进程（线程）切换，大大加速程序运行

○在同时加工的应用程序中，线程数的总和不应超过系统中处理机的数目，否则会出现线程切换的问题，使加速比下降（类似页面频繁调入调出）

## ○动态调度：

○动态调度允许进程在执行期间动态改变自己线程的数目，通过操作系统和应用程序共同进行调度决策，os把处理机分配给作业，作业将处理机分配给自己某一部分任务

○动态调度需要遵循以下原则：

○空闲则分配：当一个或多个作业对处理机提出请求，如果系统中有空闲处理机，就分配给这个作业，满足作业要求

○新作业绝对优先：新到达的，还没有获得任何一个处理机的作业叫做新作业。如果有多个请求处理机的作业，首先把处理机分配给新作业，如果系统内没有空闲处理机，就要从已分配多个处理机的任何一个作业中收回一个处理机，分配给新作业

○保持等待：如果一个作业对处理机的请求，系统的任何分配都不能满足，作业就保持未完成状态，直到有处理机空闲用来分配，或者作业自己取消请求

○释放即分配：作业释放处理机时，位这个处理机扫描处理机请求队列，首先为新作业分配处理机，其次按先来先服务FCFS原则，将剩余处理机进行分配

## ③进程分配方式

○对称多处理机系统中的进程分配方式：在SMP（对称多处理机）系统中，所有处理机都是相同的，可以把所有的处理机作为一个处理机池，由调度程序或基于处理机的请求，把任何一个进程分配给池中的任何一个处理机去处理

○静态分配方式：指进程从开始执行到执行完成，都被固定地分配到一个处理器上运行，每一个处理机需要设置、专用的就绪队列，就绪队列中的进程先后被分配到处理机上执行

○动态分配方式：为了防止多个处理器忙闲不均，在系统中只设置一个公共就绪队列，分配进程时，可将进程分到任何一个处理器上

○非对称MPS中的进程分配方式：非对称MPS中，OS大多采用主从式OS，OS的核心部分驻留在一台主机上，从机上只是用户程序，进程调度由主机执行，从机空闲时就向主机索要进程，等待主机给它分配进程，主机中保持就绪队列

## ④评价调度性能的因素

○任务流时间：任务流时间就是完成任务所需要的时间

○调度流时间：多处理机系统下，任务可以被分配到多个处理机运行，调度流时间就是系统中所有处理机上任务流时间的总和

○平均流：平均流时间 $=$ 调度流时间 $\div$ 任务数，平均流时间越小，表示任务占用处理机与存储器等资源的时间越短，也就是系统资源利用率高

○处理机利用率：处理机利用率=该处理机上任务流之和÷最大有效时间单位

○加速比：加速比 $=$ 各处理机忙时间之和 $\div$ 并行工作时间，其中各处理机忙时间之和 $=$ 单机工作时间

○吞吐率：吞吐率是单位时间内系统完成的任务数量

⑤死锁

## ○死锁的类型：

○资源死锁：竞争系统中可重复使用的资源（打印机、存储器...）时由于进程的推进顺序不当引起的

○通信死锁：通信死锁主要在分布式系统中，处于不同结点中的进程，因发送和接受报文竞争缓冲区引起的，如出现了不能发送也不能接受的僵持状态，就是发生了通信死锁

## ○死锁的检测和解除：

○集中式检测：

○每台处理机上有一张进程资源图，描述进程及其占有资源的情况，负责控制的中心处理机上，配置整个统的进程资源图和检测死锁的检测进程

○检测进程在检测到环路的时候，中止环路中的一个进程解决死锁

## ○分布式检测：

○通过系统中竞争资源的各个进程间的相互协作，是先对死锁的检测，这种方式不需要检测进程专门来检测，而是在每个结点中都设置一个死锁检测进程

○在每个消息上附加逻辑时钟，依次对请求和释放资源的消息进行排队，在一个进程操作某资源前，必须向其他所有进程发送请求消息，得到响应信息后，才把请求资源的消息发给该资源的管理进程，每个进程都要将资源的已分配情况通知所有进程

○由于分布式环境下的死锁检测通信开销较大，实际应用中往往采用死锁预防

## 2.4 同步与互斥

## 1. 同步与互斥的基本概念

## ①临界资源

○临界资源（critical resource）：一次只能为一个进程所用的资源

○临界资源既可以是硬件资源，如打印机、磁带机等，也可以是软件资源，如共享变量、文件等

②临界区

while(true){
    entry section; //进入区
    critical section; //临界区
    exit section; //退出区
    remainder section; //剩余区

○临界区：访问临界资源的一段代码

○实现临界区互斥必须遵循的原则：

○空闲让进：临界区空闲时，可以允许一个请求进入临界区的进程立即进入临界区

○忙则等待：当已有进程进入临界区时，其他试图进入临界区的进程必须等待

○有限等待：对请求访问的进程，应保证能在有限时间内进入临界区，防止进程无限等待

○让权等待（原则上应遵循，但非必须）：当进程不能进入临界区时，应立即释放处理器，防止进程忙等待

## ③同步（直接制约）

○某些应用程序为了完成某项任务，会建立两个或多个进程，这些进程会为了完成同一任务而相互合作，进程间的直接制约关系就是源于它们之间的相互合作，该关系也可称为同步关系

## ④互斥（间接制约）

○多个程序在并发执行时，由于共享系统资源，如CPU、I/O设备等，这些并发执行的程序之间会形成相互制约的关系，对于像打印机、磁带机这样的系统资源，必须保证多个进程对其只能进行互斥访问，由此在这些进程间，形成了源于对该类资源共享的所谓间接相互制约关系，也可称之为互斥关系

## 2. 软件同步机制

①单标志法

//进程P0 //进程P1
while(turn!=0); //进入区 while(turn!=1); //进入区
critical section; //临界区 critical section; //临界区
turn = 1; //退出区 turn = 0; //退出区
remainder section; //剩余区 remainder section; //剩余区

## ○原理：

○单标志法设置一个公用整型变量turn，指示允许进入临界区的进程编号：

○turn=0时允许进程P0进入临界区

○turn=1时运行进程P1进入临界区

○退出临界区时将临界区使用权赋予另一进程（Pi退出临界区时，令turn=j）

## ○特点:

○两个进程必须交替进入临界区，若一个进程不再进入临界区，则另一个进程也无法进入临界区

○违背“空闲让进”准则

## ②双标志先检查法

```javascript
//进程P0 //进程P1
while(flag[1]); //进入区 while(flag[0]); //进入区
flag[0]=true; //进入区 flag[1]=true; //进入区
critical section; //临界区 critical section; //临界区
flag[0]=false; //退出区 flag[1]=false; //退出区
remainder section;//剩余区 remainder section;//剩余区
```

## ○原理：

○设置一个布尔型数组flag[2]，用来标记各个进程想进入临界区的意愿，flag[l]=true表示Pi想要进入临界区

OPI进入临界区前，先检查对方是否想进入临界区，若想，则等待，否则，将flag[i]置为true后，再进入临界区

○当Pi退出临界区时，将flag[i]置为false

## ○特点:

○两个进程无需交替进入临界区

○两个进程可能同时进入临界区

○违背“空闲让进”准则 忙则等待

## ③双标志后检查法

```javascript
//进程P0 //进程P1
flag[0]=true; //进入区 flag[1]=true; //进入区
while(flag[1]); //进入区 while(flag[0]); //进入区
critical section; //临界区 critical section; //临界区
flag[0]=false; //退出区 flag[1]=false; //退出区
remainder section;//剩余区 remainder section;//剩余区
```

## ○原理：

○设置一个布尔型数组flag[2]，用来标记各个进程想进入临界区的意愿，flag[i]=true表示Pi想要进入临界区

○先设置自己的标志，再检查对方的标志，若对方标志为true则等待，否则进入临界区○特点：

○如果两进程都改好标志再判断while的话，会造成都想进入临界区而进不去的局面，导致“饥饿”现象

○违背“有限等待”准则 空闲止进

## ④Peterson算法

```javascript
//进程P0    //进程P1
flag[0]=true;    flag[1]=true;
turn=1;    turn=0;
while(flag[1]&&turn==1); while(flag[0]&&turn==0);
critical section;    critical section;
flag[0]=false;    flag[1]=false;
remainder section;    remainder section;
```

## ○原理：

○结合了单标志法和双标志后检查法的思想，利用flag[]解决互斥访问问题，再利用turn解决饥饿问题

○若双方都争着进入临界区，则可让进程将进入临界区的机会让给对方

○每个进程进入临界区之前，设置自己的flag标志，在设置允许进入turn标志，之后，再同时检测对方的flag和turn，以保证双方同时要求进入临界区时，只允许一个进程进入

## ○特点：

○遵循了“空闲让进”“忙则等待”“有限等待”三个准则，未遵循“让权等待”准则

○是几种软件算法里最好的，但依然不够好

## 3. 硬件同步机制

①关中断

… 关中断; 临界区; 开中断;

○关中断后，进程在临界区执行期间，计算机系统不响应中断，从而不会引发调度，也就不会发生进程或线程切换，从而实现互斥

○缺点：

○滥用关中断权利可能导致严重后果

○关中断时间过长会影响系统效率，进而限制CPU交叉执行程序的能力

○关中断方法不适用于多CPU系统，因为在一个CPU上进行关中断并不能防止进程在其他CPU上执行相同的临界区代码

## ②Test-and-Set指令

```txt
boolean TestAndSet (boolean *lock) {
    boolean old;
    old=*lock;    //old 用来存放lock 的旧值
    *lock=true;    //无论之前是否已加锁，都将lock 置为true 1返回lock 的旧值
    return old;    //返回 lock 的旧值
}

while TestAndset (&lock);    //加锁并检查
进程的临界区代码段；
lock=false;    //解锁
进程的其他代码；
```

○这条指令可以被看作一个函数，其执行过程是不可分割的，即一条原语

Olock有两种状态:

○当lock=false时，表示该资源空闲

○当lock=true时，表示该资源正在被使用

○进程在进入临界区之前，先用TS指令检查lock值：

○若为false，表示没有进程在临界区，可以进入，并将lock设置为true（加锁），使任何进程都不能进入临界区

○若为true，则表示有进程在临界区，进入循环等待，直到当前访问临界区的进程退出时解锁（将lock设置为false）

O暂时无法进入临界区的进程会占用CPU循环执行TS指令，因此不能实现“让权等待”

③swap指令

```c
void swap (boolean *a, boolean *b){
    boolean temp;
    temp = *a;
    *a = *b;
    *b = temp;
}
do{
    key=TRUE;
    do{
    swap(&lock, &key);
    }while(key!=FALSE);
    临界区操作；
    lock=FALSE;
```

○为每个临界资源设置一个全局的布尔变量lock，其初值为false，在每个进程中再设置一个局部的布尔变量key，使swap指令与lock进行数值交换，以此来循环判断lock的取值

○只有当key为false时，进程才可以进行临界区操作

○这种方法也会造成访问进程不断进行测试，处于“忙等”状态，不符合“让权等待”原则

## 4. 信号量机制

①整型信号量

```txt
wait(S){
    while (S<=0);
    S--;
}
signal(S){
    S++;
}
```

○整型信号量定义为一个用于表示资源数目的整型量S

○除初始化外，仅能通过两个标准的原子操作来访问，即wait(S)和signal(S)，或者称为P操作和V操作

Owalt(S)操作，只要信号量 $S <= 0$ ，就会不断地进行测试，所以并未遵循“让权等待”准则，使进程处于忙等状态

## ②记录型信号量

```txt
typedef struct{
    int value;
    struct process *L;
} semaphore;
```

○记录型信号量机制是一种不存在忙等现象的进程同步机制，但在采取了“让权等待”策略后，又会出现多个进程等待访问同一临界资源的情况

○需要一个用于代表资源数目的整型变量value外，以及一个进程链表指针L，用于链接上述所有等待进程

○wait(S)操作：

```txt
void wait (semaphore S) { //相当于申请资源
    s.value--;
    if(S.value<0){
    add this process to S.L
    block(S.L);
    }
}
```

## Osignal(S)操作:

```txt
void signal (semaphore S) { //相当于释放资源
    S.value++;
    if(S.value<=0){
    remove a process P from S.L;
    wakeup(P);
    }
}
```

○当S<0时，说明当前有|S|个进程正在等待进入临界区

③利用信号量实现进程互斥

semaphore mutex=1  
```txt
PA(){
    while(1){
    wait(mutex);
    临界区;
    signal(mutex);
    剩余区;
    }
}
PB(){
    while(1){
    wait(mutex);
    临界区;
    signal(mutex);
    剩余区;
    }
}
```

○设置一个互斥信号量mutex=1，然后把各进程访问临界资源的临界区放在wait(mutex)和signal(mutex)之间

## ④利用信号量实现进程同步

○设置一个同步信号量S=0，让需要先执行的语句signal(S)，后执行的wait(S)

## 5. 管程机制

![](images/p05_de54b5d3a198a626277d0808c1fa0299883e788335e812b5ef916475a81c469a.jpg)

## ①管程的定义

○组成：

○管程的名称

○局部于管程内部的共享数据结构说明

○对该数据结构进行操作的一组过程（或函数）

○对局部于管程内部的共享数据设置初始值的语句

○信号量机制虽然功能上方便又有效，但是每个需要访问临界资源的进程都必须自备同步操作walt()和signal()，这样的大量同步操作分散在各个进程中，管理麻烦的同时还可能死锁，所以产生了新的进程同步工具管程

○一个管程定义了一个数据结构和能被并发进程（在该数据结构上）所执行的一组操作，这组操作能同步进程和改变管中的数据

○所有进程访问临界资源时，都只能通过管程间接访问

○管程每次只准许一个进程进入管程，执行管程内的过程，从而实现进程互斥

## ②条件变量

○管程中的wait操作会在满足特定条件（如有可用资源）之前将进程挂起；管程中的signal操作会唤醒正在等待该条件的一个（或所有）进程，所以wait和signal操作都不修改资源状态，而是仅仅改变进程等待状态

但是仅有上述同步工具是不够的，考虑一种情况：当一个进程调用了管程，在管程中运行时被阻塞或挂起，直到阻塞挂起的原因解除，而在此期间，如果该进程不释放管程，则其他进程就会因无法进入管程而被迫进行长时间的等待。了解决这个问题，引入了条件变量condition

○一个进程被阻塞或挂起的条件（原因）可以有多个，因此在管程中设置了多个条件变量，且对这些条件变量的访问只在管程中进行

○管程中对每个条件变量都须予以说明，其形式为：condition x, y:

○对条件变量的操作仅仅是wait和signal，因此条件变量也是一种抽象数据类型，每个条件变量均保存了一个链表，用于记录因该条件变量而阻塞的所有进程，同时提供的两个操作可表示为x.wait和x.signal:

x.wait：如果正在调用管程的进程因x条件需要而被阻塞或挂起，则调用x.wait将自己插入，到x件的等待队列上，并释放管程，直到x条件变化，此时其他进程可以使用该管程

x.signal: 如果正在调用管程的进程发现x条件发生了变化，则调用x.signal，重新启动一个因x条件而塞或挂起的进程，如果存在多个这样的进程，则选择其中的一个；如果没有，则继续执行原进程，而产生任何结果。这与信号量机制中的signal操作不同，因为后者总是要执行 $s = s + 1$ 操作，所以总会改变号量的状态

## 2.5 经典同步问题

<table><tr><td colspan="2">---互斥关系---</td></tr><tr><td>进程A</td><td>进程B</td></tr><tr><td>P(互斥信号量);</td><td>P(互斥信号量);</td></tr><tr><td>临界区</td><td>临界区</td></tr><tr><td>V(互斥信号量);</td><td>V(互斥信号量);</td></tr></table>

<table><tr><td colspan="2">先A后B---同步关系---</td></tr><tr><td>进程A</td><td>进程B</td></tr><tr><td>操作</td><td>P(同步信号量);</td></tr><tr><td>V(同步信号量);</td><td>操作</td></tr></table>

## 1. 生产者-消费者

○背景:

○一组生产者进程和一组消费者进程共享一个初始空，大小n的缓冲区

○缓冲区不满时，生产者才能把消息放入缓冲区，否则必须阻塞

○缓冲区不空时，消费者才能从缓冲区中取出消息，否则必须等待生产者将消息放入缓冲区后将其唤醒

○缓冲区是临界资源，必须互斥访问

○信号量设置：

○设置一信号量full表示缓冲区中装了产品的个数，若full=0则缓冲区为空，消费者阻塞

○设置一信号量full表示缓冲区中装了产品的个数，若full=0则缓冲区为空，消费者阻塞

○利用互斥信号量mutex=1实现对缓冲池的互斥使用

## OPV代码:

![](images/p05_0f4340d569898abd1be3ce9fd54cbe3e9bdc8aa41ed0660050cbaaa9a51b9423.jpg)

## 2. 读者-写者

○背景：

○允许多个读者可以同时对文件进行读操作

○只允许一个写者往文件中写信息

○任意一个写者在完成写操作之前不允许其他读者或写者工作

○写者执行写操作前，应让已有读者和写者全部退出

○信号量与变量设置：

○读者之间不互斥，但是需要读者走完了才能让写者进入，需要一个计数器变量count记录读者数量

○虽然count计数器不必是信号量，但是对count的访问必须互斥进行，否则可能会造成count的数值不对，

需要利用互斥信号量mutex=1实现互斥访问count

○利用互斥信号量rw=1实现写者和读者、写者和写者之间的互斥

OPV代码:

○读相对优先，可能造成写者饥饿：

```txt
semaphore mutex=1;//用来实现互斥访问count
semaphore rw=1;//实现写者和其他人的互斥
int count=0;//记录一下当前读者数量，不为0就不准写者进

writer(){
    while(1){
    P(rw);
    writing;
    V(rw);
    }
}

reader(){
    while(1){
    P(mutex);
    if(count == 0){
    P(rw);
    }
    count++;
    V(mutex);
    reading;
    P(mutex);
    count--;
    if(count == 0){
    V(rw);
    }
    V(mutex);
    }
}
```

○实现写者公平排队：可以通过增加一个互斥信号量w来解决，写进程写之前先P(w)试图排队，读进程进入读态之前，先后对w进行PV操作，这样已有读者的情况下来了写者和更多读者，读者的数量会慢慢减少，最后者成功进入临界区，完成后才让后续的读者进程有资格读文件

```javascript
semaphore mutex=1; //用来实现互斥访问count
semaphore rw=1; //实现写者和其他人的互斥
int count=0; //记录一下当前读者数量，不为0就不准写者进
semaphore w=1; //实现写者公平排队

writer(){
    while(1){
    P(w);
    P(rw);
    writing;
    V(rw);
    V(w);
    }
}

reader(){
    while(1){
    P(w);
    P(mutex);
    if(count==0){
    P(rw);
    }
    count++;
    V(mutex);
    V(w);
    reading;
    P(mutex);
    count--;
    if(count==0){
    V(rw);
    }
    V(mutex);
    }
}
```

## 3. 哲学家进餐

## ○背景：

○有五个哲学家共用一张圆桌，分别坐在周围的五张椅子上，在圆桌上有五只筷子，他们的生活方式是交替的进行思考和进餐

○一个哲学家进行思考，饥饿时就试图取左右最靠近他的筷子，只有在他拿到两只筷子时才能进餐

○进餐完毕就放下筷子继续思考

OPV代码:

○解决死锁方案1：限制至多只允许有n-1位哲学家同时去拿左边的筷子，最终能保证至少有一位哲学家能够进餐，

并且能释放出他用过的两根筷子，从而使更多的哲学家能够进餐

```javascript
semaphore count=4;//限制只有n-1个哲学家就餐
semaphore chopsticks[5]=(1,1,1,1,1);
philosopher () { //第i个哲学家
    while(1){
    P (count) ;//来的慢的哲学家暂时吃不到饭
    P (chopsticks [il] : //先拿左边筷子
    P (chopsticks [(i+1)%5] ) ; //再拿右边筷子
    eat;
    V (chopsticks [i] ; //放下左边筷子
    V (chopsticks [(i+1)%5] ) : //放下右边筷子
    V (count) ; //就餐结束
    }
    }
```

○解决死锁方案2：仅当哲学家的左、右两只筷子均可用时，才允许他拿起筷子进餐

```txt
semaphore chopsticks [5] = {1,1,1,1,1} : //初始化五根筷子
semaphore mutex=1; //筷子同时可用时才会拿
Pi(){
    while(1){
    P (mutex) ; //取筷子之前P互斥信号量，取不到筷子后面人也别取了
    P (chopstick [il) ; //取左筷子
    P (chopsticki (i+1) %5) ; //取右筷子
    V (mutex) ; //释放互斥信号量
    eat;
    V (chopstick [i]) ; //释放左筷子
    V (chopstick [(i+1) %5] ) ; //释放右筷子
    think;
    }
    }
```

○解决死锁方案3：奇数号哲学家先拿左筷子，然后拿右筷子；偶数号哲学家相反，这样最后总会有一位哲学家能获得两只筷子而进餐

```txt
semaphore chopsticks[5] = {1, 1, 1, 1, 1};
philosopher () { // 第i个哲学家
    while (1) {
    if (i % 2 == 0) {
    P(chopsticks[(i + 1) % 5]); // 偶数位的哲学家拿右边的筷子
    P(chopsticks[i]);
    eat;
    V(chopsticks[i]);
    V(chopsticks[(i + 1) % 5);
    }
    if (i % 2 == 1) {
    P(chopsticks[i]); // 奇数位的哲学家拿左边的筷子
    P(chopsticks[(i + 1) % 5];
    eat;
    V(chopsticks[i]);
    V(chopsticks[(i + 1) % 5];
    }
    }
```

## 2.6 死锁

## 1. 死锁的概念

## ①死锁的定义

○如果一组进程中的每个进程都在等待仅由该组进程中的其他进程才能引发的事件发生，那么该组进程是死锁的

②死锁产生的必要条件

○互斥条件：

○一段时间内，某资源只能被一个进程占用。

○如果此时还有其他进程请求该资源，则请求进程只能等待，直至占有该资源的进程用毕释放

○请求与保持条件：

○进程已经占有了至少一个资源，但又提出了新的资源请求，而该被请求的资源已被其他进程占有，此时请求进程被阻塞，同时其对自己已占有的资源保持不放

○不可抢占条件：

○进程已获得的资源在未使用完之前不能被抢占，只能在进程使用完时由其自己释放

○循环等待条件：

○该条件指在发生死锁时，必然存在一个“进程—资源”循环链，即进程集合 $\{P_{0}, P_{1}, P_{2}, \ldots, P_{n}\}$ 中的 $P_{0}$ 正在等待已被 $P_{1}$ 占用的资源， $P_{1}$ 正在等待已被 $P_{2}$ 占用的资源，……， $P_{n}$ 正在等待已被 $P_{0}$ 占用的资源

## ③死锁的处理方法

○采用某个协议来预防或避免死锁，确保系统永远不会进入死锁状态：死锁避免、死锁预防

○允许系统进入死锁状态，但是会检测它，然后恢复：死锁检测、死锁解除

○完全忽略这个问题，并假设系统永远不会出现死锁

## 2. 死锁预防

## ①破坏互斥条件

○若将只能互斥使用的资源改造为允许共享使用，则系统不会进入死锁状态，但有些资源根本不能同时访问，如打印机等临界界资源只能互斥使用，所以破坏互斥条件而预防死锁的方法不太可行，而且为了系统安全，很多时候还必须保护这种互斥性

## ②破坏不可剥夺条件

○当一个已经保持了某些不可抢占资源的进程提出新的资源请求而不能得到满足时，它必须释放已经保持的所有资源，待以后需要时再重新申请，这意味着进程已占有的资源会被暂时释放，或者说是被抢占了，从而破坏了“不可抢占”条件

该方法实现起来比较复杂，且需要付出很大的代价，因为一个不可抢占的资源（如打印机、刻录机等）在使用一段时间后被抢占，可能会造成进程前一阶段工作的失效，即使是采取了某些防范措施，也会使进程前后两次运行的信息不连续

○这种策略还可能会因为反复地申请和释放资源，致使进程的执行被无限期地推迟，这不仅延长了进程的周转时间，而且也增加了系统开销，降低了系统吞吐量

## ③破坏请求并保持条件

○为了能够破坏“请求和保持”条件，系统必须保证做到：当一个进程在请求资源时，它不能持有不可抢占资源

○第一种协议：

○内容:

○所有进程在开始运行之前，必须一次性地申请其在整个运行过程中所需的全部资源

○若系统有足够的可分配资源，则可把其需要的所有资源分配给它，这样该进程在整个运行期间便不会再提出资源要求，从而破坏了“请求”条件

○系统在分配资源时，只要有一种资源不能满足进程的要求，则即使所需的其他资源都空闲也不分配给该进程，而是让其等待，由于该进程在等待期间未占有任何资源，从而破坏了“保持”条件，可以预防死锁
○优点：

○简单、易行、安全

○缺点：

○资源被严重浪费，严重地降低了资源利用率：进程在开始运行时，就会一次性地占用整个运行过程所需的全部资源，其中有些资源可能仅在运行初期或运行快结束时才会使用，甚至根本不使用

○进程经常会发生饥饿现象：仅当进程在获得其所需的全部资源后才能开始运行，所以可能由于个别资源长期被其他进程占用，等待该资源的进程迟迟不能开始运行，例如，个别资源（如打印机）有可能仅在进程运行到最后时才需要

## ○第二种协议：

○内容:

○允许一个进程只获得运行初期所需的资源后，便开始运行

○进程运行过程中逐步释放已分配给自己的、且已用毕的全部资源，然后再请求新的所需资源

○改善了第一种协议的缺点，能使进程更快地完成任务，提高设备的利用率，还可减少进程发生饥饿现象的概率

## ④破坏循环等待条件

○对系统的资源进行线性排序，规定每个进程必须按照序号递增的顺序请求资源，若拥有高序号资源以后又想要低序号资源，则需要释放掉所有高序号资源，再申请低序号资源，这样就破坏了“循环等待”的条件

## 3. 死锁避免

## ①系统安全状态

○安全状态：如果系统能按某种进程推进顺序为每个进程分配其所需资源，满足每个进程对资源的最大需求，使每个进程都可顺利地完成，这样的进程推进顺序(P1, P2...Pn)称为安全序列

○避免死锁的实质在于，使系统在进行资源分配时不进入不安全状态

○如果系统无法找到这样一个安全序列，则称系统处于不安全状态

○当系统进入当不安全状态后，可能进入死锁状态

○并非所有不安全状态都必然转为死锁状态

## ②银行家算法

○需要的4个数据结构：

○利用资源向量Available：一个含有m个元素的数组，记录m类可利用资源的数目，其初值是系统中所配置的该类全部可用资源的数目，数值随着资源的分配回收动态改变

○最大需求矩阵Max：一个n\*m的矩阵，定义了系统中n个进程每个进程对m类资源的最大需求

○分配矩阵Allocation：一个n\*m的矩阵，记录了系统中每一类资源当前已分配给每一进程的资源数

○需求矩阵Need：一个n\*m的矩阵，表示每一个进程还需要的各类资源数

$$
\text { Need } [ i, j ] = \text { Max } [ i, j ] - \text { Allocation } [ i, j ].
$$

○进程传来请求向量Request，若Request[J]=K，表示进程P需要K个R类型的资源。系统按以下步骤检查：

O1. 若Request[i]≤Need[i, j], 转向步骤2; 否则认为出错, 因为所需要的资源数超过所宣布最大值

○2.若Request[i]≤Available[j], 转向步骤3; 否则表示没有足够资源, 进程需等待

○3.系统试探着把资源分给进程，并修改数值：

```javascript
○Available[j] = Available[j] - Request[i];
```

```javascript
○Allocation[i, j] = Allocation[i, j] + Request[j];
```

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\bigcirc$ Need[i, j] = Need[i, j] - Request[i];
</div>

○4.系统执行安全性算法，检查此次资源分配后系统是否处于安全状态，若安全则正式分配；否则将本次试探分配作废，恢复原来资源分配状态，让进程等待

## ③安全性算法

○系统所执行的安全性算法可描述如下：

O1.设置两向量:

○工作向量Work：表示系统可提供给进程继续运行所需的各类资源数目，它含m个元素，执行安全算法开始时，Work=Available

○Finish：表示系统是否有足够的资源分配给进程，使之运行完成，开始时先做Finish[i]=false，当有足够资源分配给进程时，再令Finish[i]=true

O2.从进程集合中找到一个能满足以下条件的进程，找到则执行步骤3，否则执行步骤4：

```txt
OFinish[i] = false
```

```txt
ONeed[i, j]≤Work[j]
```

O3. 进程Pi获得资源后，可顺利执行直至完成，并释放出分配给它的资源，应执行：

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\bigcirc$ Work[j]=Work[j] + Allocation[i, j]
</div>

OFinish[i] = true

○去第2步

○4.如果所有进程的Finish[i] = true都满足，则表示系统处于安全状态，否则处于不安全状态

## 4. 死锁检测和解除

①死锁检测

![](images/p05_d7a4884caba9d12a000c9c293317a592bb950624cb3d2ad7fbcc4a0afa757403.jpg)

![](images/p05_03d6085eb98904e9e124024da689e44f65a526f60900014f96c5c60454f112ef.jpg)

![](images/p05_b109aaabeef8053c0bb3a542157462ed4bd7d50561a5c519a27f162d89c5cc72.jpg)

○资源分配图: 资源分配图是由一组结点N和一组边E组成的一个对偶G=(N, E), 把N分为两个互斥子集, 一组进程节点P和一组资源节点R, 每一个边都连着P和R中的一个结点, P指向R的是资源请求边, R指向P的是资源分配边

○通过简化资源分配图可以检测系统所处的某状态是否为死锁状态：

○在资源分配图中找出一个既不阻塞又非独立的进程节点Pi：在顺利的情况下，Pi可获得所需资源而继续运行，直至运行完毕再释放其所占有的全部资源，这相当于消去Pi的请求边和分配边，使之成为孤立的节点

$\bigcirc \mathrm{P}_{1}$ 释放资源后，便可使 $\mathsf{P}_2$ 获得资源而继续运行，直至 $\mathsf{P}_2$ 完成后释放出它所占有的全部资源

○在进行一系列的简化后，若能消去图中所有的边，使所有的进程节点都成为孤立的节点，则称该图是可完全简化的；若不能通过任何过程使该图完全简化，则称该图是不可完全简化的

○死锁定理：S状态为死锁状态的充分条件是当且仅当S状态的资源分配图是不可完全简化的，该条件被称为死锁定理

## ②死锁解除

○资源剥夺法：

○挂起某些死锁进程，并抢占它的资源，将这些资源分配给其他的死锁进程

○应防止被挂起的进程长时间得不到资源而处于资源匮乏的状态

○撤销进程法：

○强制撤销部分、甚至全部死锁进程，并剥夺这些进程的资源

○撤销的原则可以按进程优先级和撤销进程代价的高低进行

○这种方式实现简单，但付出的代价可能很大，因为有些进程可能已经接近结束，一旦被终止，以后还得从头再来○进程回退法：

○让一个或多个死锁进程回退到足以避免死锁的地步，进程回退时自愿释放资源而非被剥夺

○要求系统保持进程的历史信息，设置还原点

## 3 内存管理

## 3.1 程序的装入与链接

![](images/p05_182f2c13363ced86105599a3927fd19a7e1edf0071adc3d8d3128b76e8054dc9.jpg)

## 1. 装入

①绝对装入

○实现知道程序将驻留在内存的什么位置

○程序中的虚拟地址和实际物理地址完全相同

○只适用于单道程序环境

②可重定位装入（静态地址重定位）

○根据内存当前的情况，将装入模块装入到内存的适当位置

○装入时对地址进行重定位，即完成虚拟地址到物理地址的映射

○地址变换在装入时一次性完成，以后不再改变，因此程序运行时不能在内存中移动位置

○适用于固定分区分配

③动态运行时装入（动态地址重定位）

○在程序执行过程中进行地址变换，每次访问存储单元时才将虚拟地址转换为物理地址

○为了使地址转换不影响指令的执行速度，需要重定位寄存器的支持

○程序在内存中不必是连续的，一个程序可分为若干个目标模块，分别装入不相邻的存储区域

○适用于动态分区分配、基本分页、基本分段、段页式、请求分页、请求分段、请求段页式

![](images/p05_89826f3f06431c0a96f98f058711ed611402fde22e07c13ab3b875717ef68add.jpg)  
静态重定位

![](images/p05_16c639a6fe9e4da7089eb7cf3043ac1f99ae2c766e68f437b23c37c637f44060.jpg)  
动态重定位

## 2. 链接

## ①静态链接

![](images/p05_374f0d01bfb0ab3909d93db337170a8485cc299d342d815dc571d30f64991803.jpg)  
目标模块

![](images/p05_b2a20b7b72e80b5ff50e2cae87b276de1b0c99404301d635628f22225e5c4adc.jpg)  
装入模块

○在程序运行之前，先将各目标模块及它们所需的库函数，链接成一个完整的装入模块，以后不再拆开

②装入时动态链接

○将用户源程序编译后所得到的一组目标模块，在装入内存时，采用边装入边链接的链接方式

○一个一个地将目标模块装入，若发生调用则找出对应外部模块，与目标模块链接并装入

## ③运行时动态链接

○在程序执行中根据需要动态地将库函数加载到内存中和目标模块进行链接

○对目标模块的链接推迟到运行时进行，某些发生调用，但实际不运行的外部模块都不装入也不链接

## 3.2 内存的分配

## 1. 内存管理的基本概念

①内存管理的主要功能

○内存空间的分配与回收

○地址转换

○内存空间的扩充

○内存共享

○存储保护

## ②逻辑地址与物理地址

○逻辑地址：

○编译后，每个目标模块都从0号单元开始编址，这就是目标模块的相对地址（逻辑地址）

○当链接程序将各个模块连接成一个完整的可执行目标程序时，链接程序顺序依次按各个模块的相对地址构成统一的从0号单元开始编址的逻辑地址空间（虚拟地址空间）

$\bigcirc$ 程序看到和使用的地址都是逻辑地址，由OS在背后按照内存管理方式进行逻辑地址到物理地址的转换 $\bigcirc$ 物理地址：

○内存中物理单元的地址，它是地址转换的最终地址

○程序在运行时执行指令和访问数据，最后都要通过物理地址从主存中存取

○地址重定位：将逻辑地址转为物理地址

## ③内存保护

O CPU中设置一对上下限寄存器：

○分别记录用户进程在主存中的上下限地址，CPU每次要访存的时候都和寄存器对比检查一下有没有越界
○采用重定位寄存器和界地址寄存器（界限寄存器）进行越界检查：

○重定位寄存器中存放的是最小的合法物理内存地址（基地址）

○界地址寄存器中存放的是合法范围的大小（界限地址）

○CPU硬件对用户态下产生的物理地址与寄存器的地址进行比较，即判断“基地址≤物理地址＜（基地址+界限地址）”是否成立

![](images/p05_b4c14c9f2c93667a24769818ab923efdea32b991e68e66eb5075207e785e58ae.jpg)

## ④内存共享

![](images/p05_030865542dad209f02a1a4daa02a2172f7364a960f0f270ccf3021e57781ac70.jpg)

这样就可以达到减少多个用户消耗内存的效果

○不是所有的进程内存空间都适合共享，只有那些只读的区域才能共享、

○允许多个进程同时访问但不允许被任何进程修改的代码称为可重入代码（纯代码），这种代码适合共享

## 2. 连续分配管理方式

## ①单一连续分配

○单道程序环境

○内存分为系统区和用户区：

○系统区仅供OS使用，它通常放在内存的低址部分

○用户区内存中，仅装有一道用户程序，即整个内存的用户区由该程序独占

## ②固定分区分配

○固定分区分配可用于多道程序系统的存储管理方式，但由于每个分区的大小固定，必然会造成存储空间的浪费，因而现在已很少将它用于通用的OS中

○分区划分：

○分区大小相等：

○所有的内存分区大小相等

○缺乏灵活性，当程序太小时，会造成内存空间的浪费；当程序太大时，一个分区又装不下程序，导致其无法运行

○分区大小不等：

○将存储器划分为若干个大小不等的分区

○可把内存划分成含有多个小分区、适量的中等分区及少量的大分区，这样便可根据程序的大小，为之分配适当的分区

## ○内存分配：

<table><tr><td>分区号</td><td>分区大小(KB)</td><td>分区起始地址(K)</td><td>分区状态</td></tr><tr><td>1</td><td>12</td><td>20</td><td>已分配</td></tr><tr><td>2</td><td>32</td><td>32</td><td>已分配</td></tr><tr><td>3</td><td>64</td><td>64</td><td>已分配</td></tr><tr><td>4</td><td>128</td><td>128</td><td>已分配</td></tr></table>

<table><tr><td>分区起始地址(K)</td><td>OS</td></tr><tr><td>20</td><td>作业A</td></tr><tr><td>32</td><td>作业B</td></tr><tr><td>64</td><td>作业C</td></tr><tr><td>128</td><td></td></tr><tr><td>...</td><td>...</td></tr><tr><td>256</td><td></td></tr></table>

○为了便于内存的分配，通常将分区按其大小进行排队，并为之建立一张固定分区使用表，其中包括每个分区的起始地址、大小及状态（是否已分配）

○当有一用户程序要装入时，由内存分配程序依据用户程序的大小检索该表，从中找出一个能满足要求的、尚未分配的分区，将之分配给该程序，然后将该表项中的状态置为已分配

○若未找到大小足够的分区，则拒绝为该用户程序分配内存

③动态分区分配

○动态分区分配中的数据结构：

○空闲分区表：

<table><tr><td>分区号</td><td>分区大小(KB)</td><td>分区起始地址(K)</td><td>分区状态</td></tr><tr><td>1</td><td>50</td><td>85</td><td>空闲</td></tr><tr><td>2</td><td>32</td><td>155</td><td>空闲</td></tr><tr><td>3</td><td>70</td><td>275</td><td>空闲</td></tr><tr><td>4</td><td>60</td><td>532</td><td>空闲</td></tr><tr><td>...</td><td>...</td><td>...</td><td>...</td></tr></table>

○系统中设置一张空闲分区表，记录每个空闲分区的情况

○每个空闲分区占用一个表目，表目中包括分区号、分区大小和分区起始地址等数据
○空闲分区链：

![](images/p05_832fa3d77d3434d57088594188796ac870b31a42cf7a9e3a220a3c422bfa48b4.jpg)

○为了实现对空闲分区的分配和链接，在每个分区的头部，设置一些用于控制分区分配的信息和链接各分区所用的前向指针，在每个分区的尾部则设置一个后向指针

○通过前、后向指针可将所有的空闲分区链接成一个双向链，为了检索方便，在分区尾部重复设置状态位和分区大小表目

○当分区被分配出去以后，把状态位由0改为1，此时前后指针无意义

○动态分区分配算法：

○首次适应算法：空闲分区按照地址递增次序排列，每次分配内存，顺序查找第一个能满足大小的空闲分区，分配给作业

邻近适应算法（循环首次适应算法）：相比于首次适应，改为分配内存时从上次查找结束的位置开始继续查找

○最佳适应算法：空闲分区按照容量递增排列，每次分配内存的时候找到最小的且能满足大小的空闲分区

○最坏适应算法：空闲分区按照容量递减的次序排列，每次分配内存的时候找最大的空闲分区分配

## ○伙伴系统：

○所有分区均为2的k次幂，k是正整数

○所有相同大小的空闲分区，为它们单独设立一个空闲分区双向链表

○需要给进程分配大小为n的空间时，先计算 $2^{i-1}<n\leq2^{i}$ ，在分区大小为 $2^{i}$ 的空闲分区链表中找，找到就分配

○找不到就在大小 $2^{i+1}$ 的空闲分区链表中找，如果找到，把该分区分成两个相同大小分区，称为一对伙伴，其中一个分区用于分配，再把另一个分区加入大小为 $2^{i}$ 的空闲分区链表中

○回收分区时也可能要进行多次合并

## ○快速适应算法：

○在搜索可分配的空闲分区时分为两步：第一步是根据进程的长度，在索引表中找到能容纳它的最小空闲分区链表；第二步是从链表中取下第一块进行分配

○该算法在进行空闲分区分配时，不会对任何分区产生分割，因此能保留大的分区，满足对大空间的需求

优点是查找效率高，主要缺点在于为了有效合并分区，分区归还内存时的算法较复杂，系统开销较大

○算法在分配空闲分区时以进程为单位，一个分区只属于一个进程，因此在为进程所分配的一个分区中，或多或少地存在一定的浪费

## ④紧凑技术

![](images/p05_5bb2887628143977bab2fb970d903353ac248c8513a670e4372071578e845de4.jpg)  
紧凑前  
紧凑后

○连续分配方式的一个重要特点是，一个系统或用户程序必须被装入一个连续的内存空间，当一台计算机运行了一段时间后，它的内存空间将会被分割成许多小分区（碎片），而缺乏大的空闲空间，即使这些分散的许多小分区的容量总和大于要装入的程序，但由于这些分区不相邻接，也无法把该用户程序装入内存

○紧凑技术即将内存中的作业进行移动，使它们全都相邻接，这样把原来分散的多个小分区拼接成一个大分区的方法，称为紧凑

虽然紧凑能获得大的空闲空间，但也带来了新的问题，即经过紧凑后的用户程序在内存中的位置发生了变化，此时若不对程序和数据的地址加以修改（变换），则程序必将无法执行，所以在每次紧凑后，都必须对移动后的程序或数据进行重定位

## 3. 基本分页存储管理方式

①基本原理

○页面与页框：

分页存储下的内存  
![](images/p05_8d07f8961ebf51f8b8658242ea0d25ae26ac1f51dc58ccb391aa3dfeb0e13656.jpg)

○分页存储管理将进程的地址空间分成若干个页，并为每页加以编号，从0开始

○相应地，也把内存空间分成若干个页框（物理块），同样也为它们加以编号，从0开始

○在为进程分配内存时，以页框为单位，将进程中的若干个页分别装入多个可以不相邻接的页框中

○页面和页框大小完全一致

○由于进程的最后一页经常装不满一块，进而形成了不可利用的碎片，称之为页内碎片
○页面与页表项：

○页表项保存的是页号到页框号的映射

![](images/p05_b630cb0b8c49423e0ec48bf2b9498dbcfa275d792a70271c36e2a9488cba1b09.jpg)

○一个进程有多少页，页表里就有多少个页表项

○页表与页框:

○页表放在主存内核区，因为主存被划分为页框，因此页表就在页框里

![](images/p05_179709d98ee95be0981b10337528742c2c59bfa5801470d5441f05e2b5339606.jpg)  
○普通页表可以占多个页框，多级页表的每个页表最多只能占一个页框

②地址结构

![](images/p05_82e030f79262ca1dac11689502136004c967c3c7b4e3b813f2e3cf5efaf23733.jpg)

○页号：用于指示要取的数据在哪一页

○位移量（页内偏移量）：用于指示取出这一页的哪一个存储单元的数据

③页表和快表

![](images/p05_d35e567c59b89892f486e96a33e82758e0148dc2a8c4afdf63de87c6952ac24c.jpg)

○系统为每个进程建立了一张页面映射表，简称页表，通过查找页表就可以知道程序的某一页存在内存中哪个块

○页表大多驻留在内存中，系统中设置一个页表寄存器其存放页表在内存中的起始地址和页表长度，进程未执行时这两个数据放在PCB中，执行时才装入寄存器

○实际上页表通常不记录页号，而是隐含页表存在内存中

○每次需要取数据时：

○先在内存中的页表里取出块号

○照着块号算出地址以后再用物理地址访存取数据

○需要访问2次内存

○快表（TLB）：用以存放当前访问的那些页表项

○为提高命中率，快表大多采用全相联或组相联：

○全相联：TLB tag = 页表项对应的虚页号

○组相联：TLB tag = 虚页号的高位部分，第二部分作为TLB组索引

○设置快表后，每次需要取数据时：

○CPU给出地址后，取出页号，与TLB中页号进行比较

○若匹配成功可直接拿到块号拼成物理地址，随后拿着物理地址直接访问内存取数据

○如果快表里没找到页表项，则继续访问内存中的页表寻找，找到后把物理块号送去地址寄存器的同时，再将此页表项存入到快表中（如果快表已满，根据算法替换掉一个）

## ④地址变换结构（含快表）

![](images/p05_8688b0912a0d129ef14a209a58dfd9394fcac7f2e73c0bf98ae10f0898e60a63.jpg)

○ 进程要访问某个逻辑地址中数据时，分页地址变换机构会自动将地址分为页号和页内地址，再用页号去找页表

○在查页表之前，先用页号和页表长度比较，页号如果大于了页表长度，表示本次所访问的地址已超越进程地址空间，错误被发现后产生越界中断

○页表始址+页号\*页表项长度，得到该表项在页表中的位置（页表项长度就是页表中一个项目占用大小）

○拿到物理块号后装入物理地址寄存器中，再将有效地址寄存器中页内地址送入物理地址寄存器的块内地址字段，完成逻辑地址到物理地址的变换过程

## ⑤多级页表

![](images/p05_c56a9245867e54e1284439fcf2e35589ba11bb44ff5a8ecc2a0fcece2ce4284b.jpg)

## ○引入:

○页表非常大时要占用相当大的内存空间

○针对难以找到连续的大内存空间来存放页表的问题，可利用给页表再分页的方法，使每个页面的大小与内存页框的大小相同，并为它们编号

## ○地址结构：

<table><tr><td>页目录号</td><td>页号</td><td>页内偏移</td></tr></table>

○页目录号：用来指示在页目录表中的页表编号，从而拿到二级页表所在物理块地址

○页号：用来指引二级页表中的页表项

○页内偏移：取到页号对应的物理块号后，拼上页内偏移量即可拿到最终数据的物理内存地址

○页目录号有n位，则页目录有 $2^{n}$ 个表项，即一共有 $2^{n}$ 张二级页表

○页号有n位，则每张二级页表有 $2^{n}$ 个表项，即进程一共有 $2^{n}*2^{n}$ 个页面

## ○特点:

○多级页表的每个页表最多都只能占一个页框（理论上顶级页表可以占多个页面，只要保证连续存储即可，但这违

背了引入多级页表的初衷——不容易找到连续的空间存储较大的页表)

○顶级页表的页表项个数=二级页表的个数

## 4. 基本分段存储管理方式

## ①引入分段的目的

## ○方便编程：

○用户把自己的作业按照逻辑关系划分为若干个段，每个段都从0开始编址，并且有自己的名字和长度，因此，程序员访问的逻辑地址是由段名（段号）和段内偏移量（段内地址）决定的，这不仅可以方便程序员编程，也可使程序非常直观、更具可读性

## ○信息共享：

○实现对程序和数据的共享，是以信息的逻辑单位为基础的，例如，共享某个过程、函数或文件

○分页系统中的“页”只是存放信息的物理单位（块），并无完整的逻辑意义，一个可被共享的过程往往可能需要用数十个页面，这为实现共享增加了难度

○段可以是信息的逻辑单位，因此，可以为该被共享过程建立一个独立的段，这就极大地简化了共享的实现○信息保护：

○信息保护同样是以信息的逻辑单位为基础的，而且经常以一个过程、函数或文件为基本单位进行保护

例如函数A仅允许进程执行，而不允读，更不允许写，那么只须在包含了函数A的这个段上标上只执行标志即可，但是在分页系统中，函数A可能要占用若干个页面，而且其中的第一个和最后一个页面还会装有其他程序段的数据，它们可能有着不同的保护属性，如可以允许进程读/写，这样就很难对这些页面实施统一的保护

○因此，分段存储管理方式能更有效和方便地实现对信息的保护功能

## ○动态链接：

为了提高内存的利用率，系统只将真正要运行的目标程序装入内存，也就是说，动态链接在作业运行之前，并不是把所有的目标程序段都链接起来，当程序要运行时，首先将主程序和它立即需要用到的目标程序装入内存，即启动运行，而在程序运行过程中，当需要调用某个目标程序时，才将该段（目标程序）调入内存并进行链接

○动态链接要求的是以目标程序（即段）为链接的基本单位，分段存储管理方式非常适用于动态链接
○动态增长：

○在实际应用中，往往存在着一些段，尤其是数据段，在它们的使用过程中，由于数据量的不断增加，数据段会动态增长，相应地它所需要的存储空间也会动态增加

然而，对于数据段究竟会增长到多大，事先又很难确切地知道，很难采取预先多分配的方法解决问题，而分段存储管理方式则能较好地解决这一问题

## ②基本原理

![](images/p05_060eae9fdf587ebeee2c6527d9869b36290b22a48122e11b92a1930b9494799d.jpg)

![](images/p05_ec7b7aaf9970a5506e47d7524f1279a74b9a316949b395b180c7c4cb281e75ce.jpg)  
○从程序员的角度提出，为了方便编程，可将进程按照逻辑分段（段的大小不一致），不对主存做任何划分

## ③地址结构

![](images/p05_4b76b29346ebb87ceecdc78c52fa9cd928c495fb9da8804927751ea3a3586e9e.jpg)

该地址允许一个作业最多有 $2^{16}$ 个段每个段最长 $2^{16}\mathrm{B}$

○段号：用于指示要取的数据在哪一段

○段内地址（段内偏移量）：用于指示取出这一段的哪一个存储单元的数据

## ④段表

![](images/p05_694b861e10a48030558790da92aa320b5966201574feded26c67c642e44b9c00.jpg)

○和页表的原理相同，需要为每个进程建立一张段映射表，简称段表

○每个段在表中均占有一个表项，其中记录了该段在内存中的起始地址和段的长度

⑤地址变换机构

![](images/p05_ffe95e5741368ee414860eab720d38fc0313713122b58d2286953c2af9f3ca91.jpg)

## ⑥分页和分段的主要区别

○页是信息的物理单位：

○采用分页存储管理方式是为了实现离散分配方式，以消减内存的外零头，提高内存的利用率，所以分页只是系统管理上的需要，完全是系统的行为，对用户是不可见的

○分段存储管理方式中的段则是信息的逻辑单位，它通常包含的是一组意义相对完整的信息，分段的目的主要在于能更好地满足用户的需要

○页的大小固定且由系统决定：

○在采用分页存储管理方式的系统中，在硬件结构上就把用户程序的逻辑地址划分为页号和页内地址两部分，也就是说该管理方式是直接由硬件实现的，因而在每个系统中只能有一种大小的页面

○段的长度则不固定，其取决于用户所编写的程序，通常由编译程序在对源程序进行编译时根据信息的性质来划分○分页的用户程序地址空间是一维的：

○分页完全是系统的行为，故在分页系统中，用户程序的地址属于单一的线性地址空间，程序员只须利用一个标识符即可表示一个地址

○分段是用户的行为，故在分段系统中，用户程序的地址空间是二维的，程序员在标志一个地址时，既须给出段名，又须给出段内地址

## 5. 段页式存储管理方式

## ①基本原理

![](images/p05_d9ad74dd312e20d0c62c2d194109b190b505a46c78361d2c1e117977917ceb6e.jpg)

○先将用户程序分成若干段，再把每段分成若干页，并为每一个段赋予一个段名
②地址结构

<table><tr><td>段号S</td><td>段内页号P</td><td>页内地址W</td></tr><tr><td colspan="3">作业地址结构</td></tr></table>

○段号：用于指示要取的数据在哪一段

○段内页号：用于指示要取的数据在这一段的哪一页

○页内地址（页内偏移量）：用于指示取出这一段的这一页的哪一个存储单元的数据

③页表和段表

![](images/p05_121e74fa472d69a169a4c22e3f3e6a1c1b66773c14438ecd1e6e8a635ce9b5f1.jpg)

## BOK408-操作系统知识点速查手册

## ④地址变换机构

![](images/p05_b619179963dd7cd18d20867b61e8fd7a63cdf42f2f3e2ea6ed7945c782be4fbf.jpg)

## 3.3 虚拟存储器

## 1. 虚拟存储的基本概念

## ①思想

○程序员在一个不受物理内存空间限制并且比物理内存空间大得多的虚拟的逻辑地址空间中编写程序，就好像每个程序都独立拥有一个巨大的存储空间一样

$\bigcirc$ 程序执行过程中，把当前执行到的一部分程序和相应的数据调入主存，其他暂不用的部分存放在磁盘上，这种借用外存为程序提供的很大的虚拟空间称为虚拟存储器

○指令执行时，通过硬件将指令中的逻辑地址（虚拟地址）转化为主存的物理地址（主存地址），在地址转换过程中检查是否发生访问信息缺失、地址越界或访问越权，若发生信息缺失，则由操作系统进行主存和磁盘间的信息交换，若发生地址越界或访问越权，则由操作系统进行存储访问的异常处理

## ②进程的虚拟地址空间

![](images/p05_aa288ca5bb120a65eacfaf01df6fd5aecfad774f369e240916ce6cdd36f9b988.jpg)  
Linux 虚拟地址空间

○虚拟存储器机制为每个进程提供了一个极大的虚拟地址空间，好像每个进程都独占内存，并且主存空间极大

## 2. 请求分页管理方式

## ①思想

○主存储器和虚拟地址空间都被划分成大小相等的页面（虚拟地址空间中的页面称为虚页，主存中的页面称为页框或实页），磁盘和主存之间按页面为单位交换信息

②请求页表和快表

○每个虚页在请求页表中都有一个对应表项，表项内容包括但不限于：

○虚页的存放位置（实页号）：建立虚页和实页之间的映射

○装入位（有效位、存在位）：用来表示页面是否在主存，为1表示该页已存在于主存

○修改位：用来说明页面是否被修改过，虚存机制中采用回写策略，利用修改位可判断替换时是否写回磁盘

○使用位（替换控制位）：用来说明页面的使用情况，配合替换策略来设置，即FIFO位、LRU位等

○存取权限位：用来说明页面是否是可读可写、只读还是只可执行等，用于存储保护

○禁止缓存位：用于说明页面是否可装入cache，通过正确设置该位，可以保证磁盘、主存、cache数据的一致性
○每个进程都有一个页表，页表属于进程控制信息，存放在进程地址空间的内核区，页表在主存的首地址记录在页表基址寄存器中

○为了减少访存次数，往往把页表最活跃的几个表项复制到高速缓存中，即TLB快表

○为提高命中率，快表大多采用全相联或组相联：

○全相联：TLB tag = 页表项对应的虚页号

○组相联：TLB tag = 虚页号的高位部分，第二部分作为TLB组索引

## ③地址转换

○指令给出的是虚拟地址，所以CPU在执行指令时首先进行虚拟地址到物理地址的转换，才能在主存取指令和数据

○地址转换工作由CPU中的MMU（存储器管理部件）完成

![](images/p05_f7a0a8447233ebd169f3f59206a4c32f33af6d0204374c90f5983d8b5b11d37b.jpg)  
页表

## ④CPU访存过程

![](images/p05_294eae438a4690d3052d90796ec30a7911d1fff41048ab43a3293c127533526a.jpg)

TLB、page、cache的3种缺失组合

<table><tr><td>序号</td><td>TLB</td><td>page</td><td>cache</td><td>说明</td></tr><tr><td>1</td><td>hit</td><td>hit</td><td>hit</td><td>可能,TLB命中则页一定命中,信息在主存,就可能在cache中</td></tr><tr><td>2</td><td>hit</td><td>hit</td><td>miss</td><td>可能,TLB命中则页一定命中,信息在主存,但可能不在cache中</td></tr><tr><td>3</td><td>miss</td><td>hit</td><td>hit</td><td>可能,TLB缺失但页可能命中,信息在主存,就可能在cache中</td></tr><tr><td>4</td><td>miss</td><td>hit</td><td>miss</td><td>可能,TLB缺失但页可能命中,信息在主存,但可能不在cache中</td></tr><tr><td>5</td><td>miss</td><td>miss</td><td>miss</td><td>可能,TLB缺失,则页也可能缺失,信息不在主存,一定也不在cache</td></tr><tr><td>6</td><td>hit</td><td>miss</td><td>miss</td><td>不可能,页缺失,说明信息不在主存,TLB中一定没有该页表项</td></tr><tr><td>7</td><td>hit</td><td>miss</td><td>hit</td><td>不可能,页缺失,说明信息不在主存,TLB中一定没有该页表项</td></tr><tr><td>8</td><td>miss</td><td>miss</td><td>hit</td><td>不可能,页缺失,说明信息不在主存,cache中一定也没有该信息</td></tr></table>

## 3. 段式虚拟存储器

![](images/p05_be79b12dae9534ec15bc23f3e7f8c6b9f249a51f2193451925e34699d4f578f9.jpg)

○按程序的逻辑结构划分成多个相对独立的部分，例如代码区、只读数据区、可读写数据区等，这些相对独立的部分称为段

○分段方式下，对进程虚拟地址空间按段划分，而主存不划分任何单位，因此除了每个段在主存中的位置需要记录在段表中，还需指明每个段的长度

○每个进程有一个段表，每个段在段表中有一个段表项，用来指明对应段在主存中的位、段长、访问权限、使用和装入情况等

○分段对程序员不透明(可见)，分页对程序员透明(不可见)

## 4. 段页式虚拟存储器

![](images/p05_e526b6f9da8985f022c743e6fd69858d920ce3867c5cff56a3dda5f01e85f5b8.jpg)

○程序按模块分段，段内再分页，用段表和页表（每段一个页表）进行两级定位管理

○段表中每个表项对应一个段，每个段表项中包含一个指向该段页表起始位置的指针，以及该段其他的控制和存储保护信息

○由页表指明该段各页在主存中的位置以及是否装入、修改等状态信息

## 5. 页框分配与回收

## ①内存分配策略

## ○固定分配局部置换：

○固定分配指的是为每个进程分配固定数目的物理块，进程运行期间不再改变

○局部置换指的是如果进程在运行中发现了缺页，只能从分配给该进程的n个页框中选择一页换出，然后调入一页，这样来保证分配给该进程的内存空间不变

## ○可变分配全局置换：

○可变分配指的是先为每个进程分配一些物理块，运行期间可以根据情况增加减少

○全局置换指如果进程运行过程中发现缺页，OS会在空闲物理块中取出一块分配给该进程

○这种策略下凡产生缺页的进程，都会获得新的物理块，空闲物理块队列中的物理块用完时，OS才能从内存中选择一页调出，被选择调出的页可能是任何一个进程的，被选中的进程拥有的物理块会减少
○可变分配局部置换：

○可变分配指的是先为每个进程分配一些物理块，运行期间可以根据情况增加减少

○局部置换指的是如果进程在运行中发现了缺页，只能从分配给该进程的n个页框中选择一页换出，然后调入一页，这样来保证分配给该进程的内存空间不变

○如果进程在运行中频繁发生缺页中断，系统会给该进程增加物理块；如果缺页率特别低，则会适当减少分配的物理块

## ②页框（物理块）分配算法

○平均分配算法：

○将系统中所有可供分配的物理块平均分配给各个进程

○当系统中有100个物理块且有5个进程在运行时，每个进程可分得20个物理块

○看似公平，但实际上没有考虑各个进程本身的大小，会造成实际上的不公平
○按比例分配算法：

○根据进程的大小按比例分配物理块

○如果系统中共有n个进程，每个进程的页面数为Si，则系统中各进程页面数的总和S为：

$$
s = \sum_ {i = 1} ^ {n} s _ {i}
$$

○再假定系统中可用物理块总数为m，则每个进程能分到的物理块数b为：

$$
b _ {i} = \frac {S _ {i}}{S} \times m
$$

Obi应该取整，它必须大于最小物理块数

## ○考虑优先权的分配算法：

通常采取的方法是把内存中可供分配的所有物理块分成两部分：

○一部分按比例分配给各进程

○另一部分则根据各进程的优先权进行分配，为高优先权进程适当地增加其相应的分配份额

## ③调入页面的时机

## ○预调页策略：

○那些预计在不久之后会被访问的页面预先调入内存

○目前预调页的成功率仅约 $50\%$ ，因此这种策略主要用于进程的首次调入，由程序员指出应该先调入哪些页  
○请求调页策略：

○进程在运行中需要访问某部分程序和数据时，若发现其所在的页面不在内存中，则立即提出请求，由OS将其所

需页面调入内存

○这种策略每次仅能调入一页，故需要花费较大的系统开销，增加了磁盘I/O的启动频率

## ④从何处调入页面

○外存可分为两部分：

○文件区：

○用于存放文件

○采用离散分配方式，IO速度较慢

○对换区：

○用于存放对换页面

○采用连续分配方式，IO速度较快

○系统拥有足够的对换区空间时：

○从对换区调入全部所需页面，以提高调页速度

○为此，在进程运行前，须将与该进程有关的文件从文件区复制到对换区

○系统缺少足够的对换区空间时：

○凡是不会被修改的文件都直接从文件区调入

○而当换出这些页面时，由于它们未被修改，不必再将它们重写到磁盘（换出），以后再调入时仍从文件区直接调入

○对于那些可能已被修改的部分，在将它们换出时，须将它们调到对换区，以后需要时再从对换区调入
○UNIX方式：

○由于与进程有关的文件都放在文件区，故凡是未运行过的页面，都从文件区调入

○而对于曾经运行过但又被换出的页面，由于被放在对换区，下次调入时从对换区调入

○由于UNIX系统允许页面共享，因此某进程所请求的页面有可能已被其他进程调入内存，此时也就无须再从对换区调入

## ⑤如何调入页面

○每当程序所要访问的页面未在内存时（存在位为“0”），便向CPU发出一个缺页中断，中断处理程序首先保留CPU现场环境，分析中断原因后转入缺页中断处理程序

○该程序通过查找页表得到该页的外存地址后，如果此时内存能容纳新页，则启动磁盘I/O，将所缺之页调入内存，然后修改页表

○如果内存已满，则须先按照某种页面置换算法，从内存中选出一页准备换出：

○如果该页未被修改过（修改位为“0”），则不必将该页写回磁盘

○但如果该页已被修改（修改位为“1”），则必须将该页写回磁盘

○把所缺的页调入内存，并修改页表中的相应表项，置其存在位为“1”，并将此页表项写入快表中

○在缺页调入内存且利用修改后的页表形成了所要访问数据的物理地址后，再去访问内存数据

○整个页面调入过程对用户是透明的

## 6. 页面置换算法

## ①最佳置换OPT算法

○选择淘汰以后永不使用的或在（未来）最长时间内不会被访问的页。

○采用最佳页面置换算法通常可保证获得最低的缺页率

由于人们目前还无法预知一个进程在内存的若干个页面中，哪个页面是在（未来）最长时间内不会被访问的，所以该算法是无法实现的

## ②先进先出FIFO页面置换算法

○淘汰最先进入内存的页面，即选择在内存中驻留时间最久的页面予以淘汰

○该算法实现简单，只要把进程已调入内存的页面按先后次序链接成一个队列，并设置一个指针（称为替换指针），使它总是指向最老的页面

○该算法与进程实际运行的规律不相适应，因为在进程中，有些页面（如含有全局变量、常用函数、例程等的页面）会经常被访问，而FIFO页面置换算法并不能保证这些页面不被淘汰

○FIFO可能产生Belady异常：为进程分配的物理块增多，缺页次数不减反增的异常现象

③最近最久未使用LRU置换算法

○该算法会选择最近最久未使用的页面予以淘汰

○赋予每个页面一个访问字段，用来记录一个页面自上次被访问以来所经历的时间t，当须淘汰一个页面时，选择现有页数中t值最大的（即最近最久未使用的）页面予以淘汰

○需要寄存器和栈的硬件支持：

○为了记录某进程在内存中各页的使用情况，须为内存中的每个页面配置一个移位寄存器 $R=R_{n-1}R_{n-2}R_{n-3}\ldots$

$R_{2}R_{1}R_{0}$ ，当进程访问某物理块时，要将相应寄存器的 $R_{n-1}$ 位置成1，定时信号将每隔一定的时间（如100ms）就使寄存器右移一位，如果把n位寄存器的数看作一个整数，那么，具有最小数值的寄存器所对应的页面，就是最近隔久未使用的页面

○利用一个特殊的栈保存当前使用的各个页面的页面号，每当进程访问某页面时，便将该页面的页面号从栈中移出，并压入栈顶，因此，栈顶始终是最新被访问页面的页面号，而栈底则是最近最久未使用页面的页面号

④时钟CLOCK置换算法（最近未用NRU页面置换算法）

○简单clock页面置换算法：

![](images/p05_091d3dfaccb2cd29eede9e95491fba34078197d48cf085547b8df44f332054fa.jpg)

<table><tr><td>块号</td><td>页号</td><td>访问位</td><td>指针</td></tr><tr><td>0</td><td></td><td></td><td></td></tr><tr><td>1</td><td></td><td></td><td></td></tr><tr><td>2</td><td>4</td><td>0</td><td></td></tr><tr><td>3</td><td></td><td></td><td></td></tr><tr><td>4</td><td>2</td><td>1</td><td></td></tr><tr><td>5</td><td></td><td></td><td></td></tr><tr><td>6</td><td>5</td><td>0</td><td></td></tr><tr><td>7</td><td>1</td><td>1</td><td></td></tr></table>

○为每页设置一个访问位（当某页被访问时，其访问位被置1），再将内存中的所有页面都通过链接指针链接成一个循环队列

○在选择一页进行淘汰时，只要检查页的访问位：

○如果是0，就选择该页换出

○如果是1，则重新将它置为0，暂不换出，给予该页第二次驻留内存的机会，再按照FIFO页面置换算法检查下一个页面

○当检查到队列中的最后一个页面时，若其访问位仍为1，则再返回队首去检查第一个页面

○改进型clock页面置换算法：

○除了访问位，又增加了一个记录页面是否被修改过的修改位

○由访问位A和修改位M可以组合成下面4种类型的页面：

○第1类（A=0，M=0）：表示该页最近既未被访问，又未被修改，是最佳淘汰页

○第2类（A=0，M=1）：表示该页最近未被访问，但已被修改，并不是很好的淘汰页

○第3类（A=1，M=0）：表示该页最近已被访问，但未被修改，该页有可能再被访问

○第4类（A=1，M=1）：表示该页最近已被访问且被修改，该页有可能再被访问

○选择一页进行淘汰时：

○从指针所指示的当前位置开始，扫描循环队列，寻找A=0且M=0的第一类页面，将所遇到的第一个此类页面作为所选中的淘汰页，在第一次扫描期间不改变访问位A

○如果第一步失败，即查找一轮后未遇到第一类页面，则开始第二轮扫描，寻找A=0且M=1的第二类页面，并将所遇到的第一个此类页面作为淘汰页，在第二轮扫描期间，将所有扫描过的页面的访问位都置0

○如果第二步也失败，亦即未找到第二类页面，则将指针返回到开始的位置，并将所有的访问位复0

○然后重复第一步，即寻找A=0且M=0的第一类页面，如果仍失败，则必要时再重复第二步，寻找A=0且M=1的第二类页面，此时一定能找到可被淘汰的页

## 7. 缺页率

○假设一个进程的逻辑空间为n页，系统为其分配的内存物理块数为（ $m \leq n$ ），如果在进程运行过程中，访问页面成功（即所访问页面在内存中）的次数为S，访问页面失败（即所访问页面不在内存中，需要从外存调入）的次数为F，则该进程总的页面访问次数为： $A = S + F$ ，该进程在其运行过程中的缺页率为： $f = F / A$

○通常缺页率会受到以下几个因素的影响：

○页面大小：若页面划分较大，则缺页率较低；反之，则缺页率较高

○进程所分配物理块的数目：所分配的物理块数目越多，缺页率越低；反之，缺页率越高

○页面置换算法：算法的优劣决定了进程执行过程中缺页中断的次数，因此缺页率是衡量页面置换算法的重要指标

○程序固有特性：程序本身的编制方法对缺页中断次数有影响，根据程序执行的局部性原理，程序编制的局部化程度越高，相应执行时的缺页程度就越低

## 8. 内存映射文件

![](images/p05_fe10e16b0eb82ae3dd440f12ddd43cc08a8bd0365bfc18d57ab19d9f36aeaa56.jpg)

○内存映射文件是操作系统向应用程序提供的一个系统调用，在磁盘文件和进程的虚拟地址空间之间建立映射关系

$\bigcirc$ 进程可通过内存映射系统调用，将磁盘文件映射至其虚拟地址空间的特定区域，从而实现以访问内存的方式对文件内容进行读写操作

○该机制使文件在逻辑上表现为内存中的一段连续字节区，进程无需显式执行文件 I/O 操作，所有磁盘数据的读写均由操作系统自动完成，对用户进程而言是透明的

○在映射进程的页面时，不会实际读入文件的内容，而只在访问页面时才被每次一页地读入

○当进程退出或关闭文件映射时，所有被改动的页面才被写回磁盘文件

○内存映射文件是一种在内存中修改磁盘文件的方式，能让程序员的编程更简单，已建立映射的文件，只需按访问内存的方式进行读写，并且更方便让多个进程共享一个磁盘文件

## 4 文件管理

## 4.1 文件系统基础

## 1. 文件的基本概念

![](images/p05_f01e2072005dbd0bb4e17d95082ce1cd7304916ad74109d0952da0bc91186729.jpg)

## ①数据项

○数据项是最低级的数据组织形式

○分类：

基本数据项：用于描述一个对象的某种属性的字符集，是数据组织中可以命名的最小逻辑数据单位，又称为字

○组合数据项：由若干个基本数据项组成，简称组项

## ②记录

○记录是一组相关数据项的集合，用于描述一个对象在某方面的属性

○一个记录应包含哪些数据项取决于需要描述对象的哪个方面，由于对象所处的环境不同，可将对象作为不同的存在

## ③文件

○文件是指由创建者所定义的、具有文件名的一组相关元素的集合

○文件在文件系统中是一个最大的数据单位，它描述了一个对象集

○分类：

○有结构文件：文件由若干个相关记录组成

○无结构文件：一个字节流

○文件的主要属性：

○文件类型：可以从不同的角度来规定文件的类型，如源文件、目标文件、可执行文件等

○文件长度：指文件的当前长度，长度的单位可以是字节、字或块

○文件的物理位置：常用于指示文件所在的设备及文件在该设备中地址的指针

○文件的建立时间：也指文件最后一次的修改时间

## ④文件名和扩展名

○文件名：文件的名称

○扩展名：添加在文件名后面的若干个附加字符，又称为后缀名，用于指示文件的类型，它可以方便系统和用户了解文件的类型

## ⑤文件类型

○按性质和用途分类：

○系统文件：指由系统软件构成的文件，大多数的系统文件只允许用户调用，但不允许用户去读，更不允许用户修改，有的系统文件不直接对用户开放

○用户文件：指由用户的源代码、目标文件、可执行文件或数据等所构成的文件，用户将此类文件委托给系统进行保管

○库文件：这是由标准子例程及常用的例程等所构成的文件，此类文件允许用户调用，但不允许用户修改○按文件中数据的形式分类：

○源文件：指由源程序和数据构成的文件，由终端或输入设备输入的源程序和数据所形成的文件都属于源文件，它通常是由ASCII码或汉字组成的

○目标文件：指由“把源程序经过编译程序编译后、但尚未经过链接程序链接的目标代码”所构成的文件，其后缀名是“.obj”

○可执行文件：指源程序经过编译程序编译后所产生的目标代码，再经过链接程序链接后所形成的文件，在Windows系统中，其后缀名是.exe或.com

## ○按存取控制属性分类：

○可执行文件：该类文件只允许被核准的用户调用执行，不允许读和写

○只读文件：该类文件只允许文件拥有者及被核准的用户去读，不允许写

○读/写文件：指允许文件拥有者和被核准的用户去读/写的文件

## ○按组织形式和处理方式分类：

○普通文件：是指由ASCII或二进制码所组成的字符文件，用户建立的源程序文件、数据文件以及OS自身的代码文件、实用程序等都属于普通文件

○目录文件：是指由文件目录所组成的文件，通过目录文件可以对其下属文件的信息进行检索，对其可执行的文件进行（与通文件一样的）操作

○特殊文件：特指系统中的各类I/O设备，为了便于统一管理，系统将所有的I/O设备都视为文件，并按文件的使用方式提供给用户使用，这些文件操作由设备驱动程序来完成

## 2. 文件的操作

## ○最基本的文件操作：

○创建文件：在创建一个新文件时，要为新文件分配必要的外存空间，并在文件目录中为之建立一个目录项，目录项中应记录新文件的文件名及其在外存中的地址等属性

○删除文件：在删除文件时，应先从目录中找到要删除文件的目录项，并使之成为空项，然后回收该文件所占用的存储空间

○读文件：读文件时，根据用户给出的文件名去查找目录，从中得到被读文件在外存中的地址；在目录项中，还有一个指针用于对文件进行读操作

○写文件：在写文件时，根据文件名查找目录，找到指定文件的目录项后，再利用目录中的写指针进行写操作

○设置文件的读/写位置：通过设置文件读/写指针的位置，使得在读/写文件时不必每次都从其始端开始操作，而是可以从所设置的位置开始操作，因此可以改顺序存取为随机存取

## ○打开文件（open）和关闭文件（close）：

○系统将指定文件的属性从外存拷贝到内存打开文件表的一个表目中，用户可通过该连接直接得到文件信息，避免再次通过目录检索文件

○用户不再需要文件时再用“关闭”系统调用关闭此文件，OS将其从打开文件表中删除

## ○其他文件操作：

○OS为用户提供了一系列面向文件操作的系统调用

○最常用的一类是关于对文件属性进行操作的，即允许用户直接设置和获得文件的属性，如改变已存文件的文件名、改变文件的拥有者（文件拥有者）、改变对文件的访问权以及查询文件的状态（包括文件类型、大小、拥有者以及对文件的访问权）等

○另一类是关于目录的，如创建一个目录、删除一个目录、改变当前目录和工作目录等

○还有用于实现文件共享的系统调用，以及用于对文件系统进行操作的系统调用等

## 3. 文件的逻辑结构

①按文件是否有结构来分

○有结构文件：在记录式文件中，每个记录都用于描述实体集中的一个实体，各记录有着相同或不同数目的数据项

○定长记录：是指文件中所有记录的长度都是相同的，所有记录中的各数据项都处在记录中相同的位置，具有相同的顺序和长度

○变长记录：是指文件中各记录的长度不一定相同

○无结构文件：

○即流式文件，文件长度以字节为单位

○利用读/写指针来指出下一个要访问的字节，可以把流式文件看作记录式文件的一个特例：一个记录仅有一个字节

## ②按文件的组织方式来分

○顺序文件：由一系列记录按某种顺序排列所形成的文件，其中的记录可以是定长记录或可变长记录

串结构

串结构文件中的交流，通常按照存入时间先后来排序的，检索时必须从头开始

<table><tr><td>data1</td><td>data2</td><td>data3</td></tr></table>

顺序结构

用户指定一个字段作为关键字，可以是任意类型的变量，并且每个记录的关键字唯一，这样文件中所有记录就可以按照关键字排序，可以利用查找算法提高检索效率

<table><tr><td>data1</td><td>data3</td><td>data2</td></tr><tr><td>key=1</td><td>key=2</td><td>key=3</td></tr></table>

○索引文件：为可变长记录文件建立一张索引表，为每个记录设置一个索引表项，以加速对记录的检索速度

○索引顺序文件：是顺序文件和索引文件相结合的产物，在为每个文件建立一张索引表时，并不是为每个记录建立一个索

![](images/p05_db6d41eec4fb25307792ce2f08ab5b1750e4ae2e042f4104cbcdc144b30ae69c.jpg)

引表项，而是为一组记录中的第一个记录建立一个索引表项

○直接文件：可根据给定的关键字直接获得指定记录的物理地址

<table><tr><td>关键字</td><td>逻辑地址</td></tr><tr><td>Beokayy</td><td> $m_0$ </td></tr><tr><td>Jimmy</td><td> $m_1$ </td></tr><tr><td>McGill</td><td> $m_2$ </td></tr><tr><td>...</td><td>...</td></tr></table>

索引表  
![](images/p05_8c8a13b3647c6d1b207fb3970d19bea59b2b6e132273f802108a443182263262.jpg)

<table><tr><td>姓名</td><td>居住地</td></tr><tr><td>Beokayy</td><td>麦当劳</td></tr><tr><td>Bang</td><td>Bangkok</td></tr><tr><td>Jimmy</td><td>Albuquerque</td></tr><tr><td>McGill</td><td>Albuquerque</td></tr><tr><td>Mike</td><td>Los Santos</td></tr><tr><td>...</td><td>...</td></tr></table>

逻辑文件

○哈希文件：利用Hash函数（或称散列函数）将关键字变换为相应记录的地址，但为了实现文件存储空间的动态分配，利用Hash函数所求得的结果通常并不是相应记录的地址，而是指向某一目录表相应表目的指针，该表目的内容指向了相应记录所在的物理块

## 4. 文件的物理结构（组织方式）

## ①连续分配

![](images/p05_b64f4c2ba97bce29164b3d2df409c76b2af4e796c6a4034741a3755f7f31cab7.jpg)

<table><tr><td colspan="3">目录</td></tr><tr><td>file</td><td>start</td><td>length</td></tr><tr><td>count</td><td>0</td><td>2</td></tr><tr><td>tr</td><td>14</td><td>3</td></tr><tr><td>mall</td><td>19</td><td>3</td></tr><tr><td>list</td><td>28</td><td>3</td></tr><tr><td>f</td><td>6</td><td>2</td></tr></table>

○为每一个文件分配一组相邻接的盘块，由此所形成的文件物理结构是顺序式文件结构

○优点：

○顺序访问容易，并且支持对定长记录的文件进行随机读写

○顺序访问速度快，连续分配装入的文件占用的盘块可能在一条或者几条相邻的磁道上，磁头移动的距离最少，所以速度最快

## ○缺点：

○要为一个文件分配连续1的存储空间，根据之前内存的连续分配可以知道这样会产生许多的外部碎片，如果紧凑来消除又要花费大量时间

○必须事先知道文件的长度

○为保持文件的有序性，在插入和删除记录时，都需要对相邻的记录移动，还会动态改变文件的大小，所以不能灵活地删除和插入记录

○对于那些动态增长的文件，因为事先很难知道文件的最终大小，所以会很难分配空间

## ②链接分配

○隐式链接：文件目录的每个目录项中，都必须含有指向链接文件第一个盘块和最后一个盘块的指针，在每个盘块中都含有一个指向下一个盘块的指针

![](images/p05_d1b9b8a33188a0285731e221620e063ff638ef58bfd78f6e0eaf40fb42753f32.jpg)

## ○优点：

○消除了磁盘的外部碎片，提高了外存利用率

○插入、删除和修改记录的操作都非常容易

○能适应文件的动态增长，无需事先知道文件的大小

○缺点：

○只适用于顺序访问，如果需要访问第100个盘块，必须从文件的第个盘块一路读到第100块

○只通过链接指针链接一大批离散的盘块，可靠性较差，只要其中任何一个指针出问题，整个链就会断开○显式链接：把用于链接文件各物理块的指针显式地存放在内存的一张文件分配表FAT中（整个磁盘中仅设置一张），表的序号是物理盘块号，从0到N-1，每个表项中存放链接指针（下一个盘块号）

![](images/p05_0a2bf36f5ce405a27477a852211e30cf526ccef284d35eec1e8acf5cafdce88b.jpg)

○优点：

○支持顺序访问，也支持直接访问，要访问第i块，无须依次访问前i-1块

○FAT在系统启动时就被读入内存，检索也是在内存中进行的，减少了访问磁盘的次数
○缺点：

○需要占用一些内存空间

## ③索引分配

○单级索引分配：打开某个文件的时候只要把对应盘块的编号调入内存就可以了，不需要把整个FAT调入内存，所以应该把每个文件的所有盘块号集中的放在一起，这就是索引分配的思想，为每个文件分配一个索引块（表），将分配给该文件的所有盘块号都记录在该索引块中

![](images/p05_900bf5d4013e841e7ad549733b7fa6a8cf758bbf68ec5e936d2e12b357829c9e.jpg)

## ○优点：

○支持直接访问，索引块的第i个条目指向文件第i个块

○不会产生外部碎片

○缺点：

○索引块增加了额外的存储空间开销

○每个文件必须有一个索引块，文件很小时，索引块里没多少信息，索引块空间利用率低，文件很大的时候又要占用几个索引块，此时可用链指针将索引块连起来，但很低效

○多级索引分配：文件太大，索引块太多的时候，应该为这些索引块再建立一级索引，称主索引，这样就形成了二级索引分配方式

![](images/p05_34eb008fa5abe6333046ad8f92f6ed14e7e4f9be88288d7b3c82da3dab423b76.jpg)

○优点：极大的加速了对大文件的查找速度

○缺点：要访问一个文件实际存储的盘块时，要启动磁盘的次数随着索引级数增加而增加

## 5. 文件保护

## ①基本概念

○访问权：

○把一个进程能对某对象进行操作的权力称为访问权

○每个访问权都可以用一个有序对（对象名，权集）来表示，例如某进程有对文件F进行读和写操作的权力，则可将该进程的访问权表示成 $(\mathrm{F_i},\{\mathrm{RW}\})$

○保护域：

○简称域，规定进程对一组对象访问权的集合

![](images/p05_436608803ed865596f648ed9d7904fca32aae7a476e36b6e4ccc49e4f593c145.jpg)

○在上图的域1中有两个对象，即文件Fi和F2，只允许进程对Fi读，而允许其对F2读和写；而对象Printer1同时出现在域2和域3中，这表示在这两个域中运行的进程，都能使用打印机

## ②访问矩阵

○利用一个矩阵来描述系统的访问控制

○访问矩阵中的行代表域，列代表对象，矩阵中的每一项都是由一组访问权所组成的

<table><tr><td>域\对象</td><td> $F_1$ </td><td> $F_2$ </td><td> $F_3$ </td><td> $F_4$ </td><td> $F_5$ </td><td> $F_6$ </td><td>打印机1</td><td>绘图仪2</td></tr><tr><td>域 $D_1$ </td><td>R</td><td>R,W</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>域 $D_2$ </td><td></td><td></td><td>R</td><td>R,W,E</td><td>R,W</td><td></td><td>W</td><td></td></tr><tr><td>域 $D_3$ </td><td></td><td></td><td></td><td></td><td></td><td>R,W,E</td><td>W</td><td>W</td></tr></table>

○如图，这个访问矩阵是由3个域和8个对象所组成的：

○当进程在域 $D_{1}$ 中运行时，它能读文件 $F_{1}$ 、读和写文件 $F_{2}$

○在域 $D_{2}$ 中运行时，它能读文件 $F_{3}$ 、 $F_{4}$ 、 $F_{5}$ ，写文件 $F_{4}$ 、 $F_{5}$ 以及执行文件 $F_{4}$ ；此外还可以使用打印机 L

○只有在域 $D_{3}$ 中运行时，才可使用绘图仪 $L_{2}$

# BOK408-操作系统知识点速查手册

## ③访问矩阵的实现

○访问控制表：

○对访问矩阵按列（对象）进行划分，并为每一列建立一张访问控制表

○在该表中，已把矩阵中属于该列的所有空项删除，此时的访问控制表由一有序对（域，权集）组成

○由于在大多数情况下矩阵中的空项远多于非空项，因而使用访问控制表可以显著地减少所占用的存储空间，并即提高查找速度

○在不少系统中，当对象是文件时，便把访问控制表存放在该文件的文件控制表中，或存放在文件的索引节点中，作为该文件的存取控制信息使用

○在系统中配置了这种表后，当某用户（进程）要访问某资源时，通常是首先由系统到默认的访问控制表中去查找该用户（进程）是否具有对指定资源进行访问的权力，如果找不到，则再到相应对象的访问控制表中去找

○访问权限表：

<table><tr><td>类型</td><td>权力</td><td>对象</td></tr><tr><td>文件</td><td>R--</td><td>指向文件3的指针</td></tr><tr><td>文件</td><td>RWE</td><td>指向文件4的指针</td></tr><tr><td>文件</td><td>RW-</td><td>指向文件5的指针</td></tr><tr><td>打印机</td><td>-W-</td><td>指向打印机1的指针</td></tr></table>

○对访问矩阵按行（即域）进行划分，并为每一行建立一张访问权限表，该表是由一个域对每个对象可以执行的-组操作所构成的表

○表中的每一项即该域对某对象的访问权限

○当域为用户（进程）、对象为文件时，访问权限表便可用于描述一个用户（进程）对每个文件所能执行的一组操作

○访问权限表不能允许直接被用户（进程）访问，通常会将访问权限表存储到系统区内的一个专用区中，只供通过访问合法性检查的程序对该表进行访问，以实现对访问控制表的保护

## 4.2 文件目录

## 1. 文件控制块和索引节点

①FCB

○定义：

○为了能对一个文件进行正确的存取，必须为文件设置用于描述和控制文件的数据结构，称之为文件控制块（file control block, FCB）文件管理程序可借助于FCB中的信息对文件施以各种操作

○文件与FCB一一对应，而人们把FCB的有序集合称为文件目录，即一个FCB就是一个文件目录项。

○一个文件目录也被看作一个文件，称为目录文件

○FCB中的信息：

![](images/p05_c57e56cb9d4508c7dd334c4c7a3bf315c69ffda90737ac541b6a766d5a643d0e.jpg)

基本信息类：

○文件名：指用于标志一个文件的符号名，在每个系统中，每个文件都必须有唯一的名字，用户利用该名字进行存取文件物理位置：

○指文件在外存中的存储位置，它包括存放文件的设备名、文件在外存上的起始盘块号、指示文件所占用的盘块数或字节数的文件长度

○文件逻辑结构：指示文件是流式文件还是记录式文件、文件中的记录数、文件是定长记录还是变长记录等

○文件的物理结构：指示文件在外存中的组织方式，如连续组织方式、链接组织方式或索引组织方式等
○存取控制信息类：存取控制信息类包括文件拥有者的存取权限、核准用户的存取权限以及一般用户的存取权限

○使用信息类：文件的建立日期和时间，文件上一次修改的日期和时间，以及当前使用的信息，这些信息包括当前已打开该文件的进程数、是否被其他进程锁、文件在内存中是否已被修改但尚未复制到盘上等

## ②索引节点

○引入:

○文件目录通常存放在磁盘上，当文件数量较多时会占用大量盘块，查找文件时，系统需逐块将目录调入内存，并

<table><tr><td>文件名</td><td>索引节点编号</td></tr><tr><td>文件名1</td><td></td></tr><tr><td>文件名2</td><td></td></tr><tr><td>...</td><td>...</td></tr></table>

依次比较文件名。实际上，检索过程中只需用到文件名，只有在匹配成功时才需读取对应的物理地址，其余描述信息均无须调入。为提高检索效率，一些系统（如 UNIX）将文件名与文件描述信息分离，独立建立存放文件属性和地址等信息的索引节点（INode），即I节点

○磁盘索引节点：存放在磁盘上的索引节点，每个文件都有唯一的一个磁盘索引节点

○文件拥有者标识符：拥有该文件的个人或小组的标识符

○文件类型：包括正规文件、目录文件或特别文件

○文件存取权限：指各类用户对该文件的存取权限

○文件物理地址：每个索引节点中均含有13个地址项，即l.addr(0) l.addr(12)，它们以直接或间接方式给出数据文件所在盘块的编号

○文件长度：指以字节为单位的文件长度

○文件连接计数：表明在本文件系统中，所有指向该（文件的）文件名的指针计数

○文件存取时间：指出本文件最近被进程存取的时间、本文件最近被修改的时间以及索引节点最近被修改的时间○内存索引节点：存放在内存上的索引节点，文件被打开时，要将磁盘索引节点复制到内存索引节点中，便于以后使用，在磁盘索引节点的基础上，又增加了一些内容

○索引节点编号：用于标志内存索引节点

○状态：指示索引节点是否上锁或被修改

○访问计数：每当有一进程要访问此索引节点时，就将该访问计数加1，访问完再减1

○文件所属文件系统的逻辑设备号

○链接指针：设置有分别指向空闲链表和散列队列的指针

## 2. 简单的文件目录

①单级文件目录

文件名 扩展名 文件长度 物理地址 文件类型 文件说明 状态位
文件名1
文件名2
文件名3
文件名4

○整个文件系统只建立一张目录表，每个文件占一个目录项，目录项中含有文件名、扩展名、文件长度、文件类型、物理地址、文件说明以及其他文件属性

○为表明每个目录项是否空闲，还设置了一个状态位

○每当要建立一个新文件时，都必须先检索所有的目录项，以保证新文件名在目录中是唯一的，然后再从目录表中找出一个空白目录项，填入新文件的文件名及其他信息，并置状态位为1

○在删除文件时，先从目录中找到要删除文件的目录项，回收该文件所占用的存储空间，然后再清除该目录项

○缺陷：

○查找速度慢：对于稍具规模的文件系统，为找到一个指定的目录项要花费较多的时间，对于一个具有N个目录项的单级文件目录，为检索出一个目录项，平均须查找N/2个目录项

○不允许重名：在一个目录表中，所有文件都不能与另一个文件具有相同的名字

\- 不便于实现文件共享：单级文件目录要求所有用户都只能用同一个名字来访问同一个文件

## ②两级文件目录

![](images/p05_71dfdd143da9dced43286edc8584735565f5efcfb2b9d2c621e025aa96abd93b.jpg)

○为了克服单级文件目录所存在的缺点，可以为每个用户再建立一个单独的用户文件目录（user file directory, UFD），这些UFD具有相似的结构，它们由用户所有文件的FCB组成（FCB=目录项）

○在系统中还有一个主文件目录（master file directory，MFD），在MFD中，每个用户都占有一个目录项，其目录项中包括用户名和指向相应UFD的指针

○改进：

○提高了检索目录的速度：如果在MFD中有n个子目录，每个UFD最多含m个目录项，则为了查找一指定的目录项，最多只须检索 $n+m$ 个目录项。但如果采用单级文件目录，则最多须检索n×m个目录项。假定n=m，可以看出，采用两级文件目录可使检索效率提高n/2倍

○允许重名：在不同的UFD中，可以使用相同的文件名，只要在用户自己的UFD中每个文件名都是唯一的即可

○便于文件共享：不同用户可以使用不同的文件名来访问系统中的同一个共享文件

## 3. 树形目录

![](images/p05_4b1e4d14860d8e03b55ba3a5cbaa7e020f79988206af9664ae143af1619537e9.jpg)

○主目录在这里被称为根目录，每个文件目录中只能有一个根目录，每个文件和每个目录都只能有一个父目录

○数据文件称为树叶，其他目录均为树的结点，或称为子目录

○路径名：

○在树形目录中，从根目录到任何数据文件都只有一条唯一的通路

○在该路径上，从树的根（即主目录）开始，把全部目录文件名与数据文件名依次用“/”连接起来，即可构成该数据文件的路径名

○系统中的每个文件都有唯一的路径名

○当前目录：

○可为每个进程设置一个“当前目录”，又称为“工作目录”，进程对各文件的访问都是相对于当前目录而进行的

○此时各文件所使用的路径名，只须从当前目录开始，逐级经过中间的目录文件，最后到达要访问的数据文件

○把这一路径上的全部目录文件名与数据文件名用“/”连接起来，即可形成路径名

○把从当前目录开始到数据文件为止所构成的路径名称为相对路径名，而把从树根开始的路径名称为绝对路径名

## 4. 无环图目录

![](images/p05_dbc1f274eb5186b4b07ddc9ecd7229885d3b5bfb2f3d6bfaef7292920c7646c5.jpg)

○在严格的树形目录中，每个文件只允许有一个父目录，父目录可以有效地拥有该文件，其他用户要想访问它，都必须经过其所属主目录来实现，所以树形目录是不适合文件共享的

○有向无环图允许目录共享子目录或文件，同一个文件或子目录可出现在两个或多个目录中

○无环图目录是树形目录的自然扩展

## 5. 文件共享

①单级文件目录（硬链接）

![](images/p05_f4cadc3b0eee4f14867a95c72539612f9400cbf6d44bd0ce191046c69a8807b0.jpg)

○将文件的物理地址和其他文件属性等信息放在索引节点中，文件目录中只设置文件名和指向索引结点的指针

○索引节点中设置一个链接计数count，用来表示链接到本索引节点上的用户目录项的数目

○任何用户对共享文件进行的修改都会引起其相应结点内容的改变（如文件长度改变），其他用户也能看到改变，从而方便共享

○当用户不再使用该文件的时候，就断开链接，count的值也随之改变（减1）

②符号链接方式（软链接）

![](images/p05_22f5986f2b8f9923fda4f693365e9ec3ff934ea07b5d3a8e2bcb5c1ab489bf73.jpg)

○允许一个文件或者子目录有多个父目录，但其中只有一个作为主父目录，其他的几个父目录都是通过符号链接的方式与之相链接（简称链接父目录）

○系统会创建两个LINK类型的文件，也取名为F，把两个F写入链接父目录A和C中，就实现了A和C对F的链接，新文件F中只包含被链接文件的路径名

○这种方式只有文件主才有指向索引结点的指针，共享文件的其他用户只有路径名，没有指向索引节点的指针，文件拥有者删除共享文件后，其他用户如果试图通过符号链访问该文件，系统会找不到该文件访问失败，然后删除符号链接

③count计数值变化规律

○硬链接增加，链接计数count++

○硬链接减少，链接计数count--

○软链接增加，count恒为1（只讨论软链接建立时的情况，不考虑删除软连接、在软连接上建立硬连接）

## 4.3 文件系统

## 1. 文件系统结构

![](images/p05_8faa1d0406106c48f4d5cdad78b19bd6762b7a049af3b963ba87f99b17c2679b.jpg)

## ①对象及其属性

○文件：文件系统中有着各种不同类型的文件，它们都作为文件系统的直接管理对象

○目录：为了方便用户对文件进行存取和检索，在文件系统中必须配置目录，且目录的每个目录项中必须含有文件名、对文件属性的说明以及该文件所在的物理地址（或指针）

○磁盘存储空间：文件和目录必定会占用磁盘存储空间，对这部分空间进行有效管理，不仅能提高外存的利用率，而且能提高文件存取速度

## ②对对象进行操纵和管理的软件集合

○该层是文件系统的核心部分，文件系统的功能大多是在这一层实现的：

○存储空间管理功能

○文件目录管理功能

○用于将文件的逻辑地址变换为物理地址的机制

○文件读/写管理功能

○文件的共享与保护功能等

○把与文件系统有关的软件分为4个层次：

O/I/O控制层：文件系统的最低层，主要由磁盘驱动程序等组成，也可称为设备驱动程序层

基本文件系统：主要用于实现内存与磁盘之间数据块的交换

○文件组织模块：也称为基本I/O管理程序，该层负责完成与磁盘I/O有关的事务，如将文件逻辑块号变换为物理块号、管理磁盘中的空闲盘块、指定I/O缓冲等

○逻辑文件系统：用于处理并记录同文件相关的操作，如允许用户和应用程序使用符号文件名访问文件和记录、保护文件和记录等

## ③文件系统接口

○命令接口：指用户与文件系统直接进行交互的接口，用户可通过该类接口输入命令（如通过键盘终端键入命令），进而获得文件系统的服务

$\bigcirc$ 程序接口：指用户程序与文件系统的接口，用户程序可通过系统调用获得文件系统的服务，例如，通过系统调用Creat创建文件，通过系统调用Open打开文件等

## 2. 文件系统布局

## ①文件系统在磁盘中的结构

![](images/p05_0289f959bc8cd6ee3171835bd5772c9e91f44f89f4f205a959fe310e52b52079.jpg)

○文件系统存放在磁盘上，磁盘被划分成一个或多个分区，每个分区中有一个独立的文件系统

○一个可能的文件系统布局：

○主引导记录MBR和分区表：

○位于磁盘的0号扇区，用来引导计算机

○MBR的后面是分区表，该表给出每个分区的起始和结束地址

○表中的某个分区被指定为活动分区，当计算机启动时，BIOS会读取并执行MBR，而MBR执行的首要任务

是定位该活动分区，并将其首个磁盘块（即引导块）读入内存以继续启动过程○引导块：

○当MBR执行完引导块中的程序后，该程序将负责加载并启动所在分区的操作系统

○每个分区的起始位置都设置有一个引导块，即使当前分区中尚未安装可启动的操作系统，也预留了该结

构，以便将来在该分区中安装操作系统时能够使用○超级块：

○包含文件系统的各类关键信息

○在计算机启动或该文件系统首次被加载时，超级块会被读入内存

○典型内容包括分区中数据块的总数、块大小、空闲块的数量及其指针，以及空闲FCB的数量和对应指针等
○文件系统中空闲块的信息：

○文件系统中的空闲块信息通常以位示图或指针链的形式表示

○其后通常跟随一组inode，每个文件对应一个inode，用于描述该文件的各种属性与存储信息

○再往后可能是根目录区域，作为文件系统目录层次结构的起点

最后，磁盘的其余空间用于存放其他各级目录及普通文件

## ②文件系统在内存中的结构

○内存中的信息用于管理文件系统，并通过缓存机制提升系统性能

○这些数据结构在文件系统被加载时创建，在运行过程中不断更新，在卸载时被清除，主要类型包括：

○安装表（mount table）：记录每个已挂载文件系统分区的相关信息

○目录缓存：保存最近访问过的目录结构信息，以加快目录查找速度

○系统级打开文件表：维护整个系统范围内所有已打开文件的FCB（或inode）副本、打开计数及其他状态信息

○进程级打开文件表：记录各进程当前打开文件的文件描述符，并包含指向系统级打开文件表中相应表项的指针

## 3. 文件存储空间的管理

①空闲区表法

<table><tr><td>序号</td><td>第一空闲盘块号</td><td>空闲盘块数</td></tr><tr><td>1</td><td>2</td><td>4</td></tr><tr><td>2</td><td>9</td><td>3</td></tr><tr><td>3</td><td>15</td><td>5</td></tr><tr><td>4</td><td>...</td><td>...</td></tr></table>

○属于连续分配方式，和内存的动态分配方式差不多，为每个文件分配一块连续的存储空间，再为所有外存的空闲区域建立一张空闲表，其中包括表项序号、该空闲区的第一空闲盘块号、该空闲区的空闲盘块数等信息，将所有空闲区按它们的起始盘块号递增的次序排列，即可形成空闲盘块表

○盘块的分配和回收也和内存的动态分配相似，首次适应算法、最佳适应算法等

②空闲链表法

○空闲盘块链：

![](images/p05_d4d481194855b35b7821c0243f8075676bad375545585d6827eade0a76de1731.jpg)

○将磁盘上的所有空闲空间以盘块为单位拉成一条链，其中的每个盘块都有指向后继盘块的指针

○当用户因创建文件而请求分配存储空间时，系统从链首开始依次摘下适当数目的空闲盘块分配给用户

○当用户因删除文件而释放存储空间时，系统便将回收的盘块依次挂在空闲盘块链的末尾

○分配和回收一个盘块的过程非常简单，但在为一个文件分配盘块时，可能要重复操作多次，分配和回收的效率较低

○因为它是以盘块为单位的，所以相应的空闲盘块链会很长

○空闲盘区链:

○将磁盘上的所有空闲盘区（每个盘区可包含若干个盘块）拉成一条链，在每个盘区上除了含有用于指示下一个空闲盘区的指针外，还应含有能指明本盘区大小（所含盘块数）的信息

○分配盘区的方法与内存分区的动态分配方法类似，通常采用首次适应算法

○在回收盘区时要将回收区与相邻接的空闲盘区合并

○这种方法的优缺点刚好与空闲链表法的优缺点相反，即分配与回收的过程比较复杂，但分配与回收的效率较高，每次会为文件分配多个连续的盘块，且空闲盘区链较短

## ③位示图

![](images/p05_46db0c113410a0dfb25ee0869995e13b9503e79fd1c010b289e381ba4c1c7870.jpg)  
盘块情况

$$
\begin{array}{c c c c} 1 & 1 & 0 & 0 \\ 0 & 0 & 1 & 1 \\ \bar {0} & 0 & 0 & \bar {0} \\ 0 & 0 & 1 & 1 \\ 1 & 0 & 0 & 1 \\ 1 & 1 & 0 & 0 \\ \bar {0} & \bar {0} & 0 & 0 \\ 1 & 1 & 1 & 0 \\ 0 & 0 & \bar {0} & 0 \end{array}
$$

对应位示图

○利用二进制的一位来表示磁盘中一个盘块的使用情况：0表示对应的盘块空闲，1表示对应的盘块已被分配
○通常可用m×n个位来构成位示图，并使mxn等于磁盘的总块数

④成组链接法

![](images/p05_2886986fdf35778cdd35e7461d739c26e79175f048ddc830e456c34a40876358.jpg)

## ○组织：

○空闲盘块号栈：用于存放当前可用的一组空闲盘块的盘块号（最多含100个盘块号），以及栈中尚有的空闲盘块（号）数N，N还兼作栈顶指针用

○文件区中的所有空闲盘块被分成若干个组：例如，将每100个盘块作为一组。假定盘上共有10 000个盘块，每块大小为1KB，其中第201～7 999号盘块用于存放文件，即作为文件区，这样，该区的最末一组盘块号为7 901～7 999；次末组盘块号为7 801～7 900，……第二组盘块号为301～400；第一组盘块号为201～300

\- 将每组含有的盘块总数N和该组所有的盘块号记入其前一组的第一个盘块中：各组的第一个盘块可链接成一条链
- 将第一组的盘块总数和所有的盘块号记入空闲盘块号栈中，作为当前可供分配的空闲盘块号

○最末一组只有99个盘块，其盘块号分别记入其前一组的S.free(1)～S.free(99)中，而在S.free(0)中则存放“0”，作为空闲盘块链的结束标志

## ○空闲盘块的分配与回收：

○从栈顶取出一空闲盘块号，并将与之对应的盘块分配给用户，栈顶指针下移一格

若该盘块号已是栈底，即S.free(0)，这是当前栈中最后一个可分配的盘块号，则由于在该盘块号所对应的盘块中记有下一组可用的盘块号，因此须调用磁盘读过程，将栈底盘块号所对应盘块的内容读入栈中，作为新的盘块号栈的内容，并把原栈底对应的盘块分配出去（其中有用的数据已读入栈中），然后分配一个相应的缓冲区，作为该盘块的缓冲区，最后把栈中的空闲盘块数减1并返回

○在系统回收空闲盘块时，将回收盘块的盘块号记入空闲盘块号栈的顶部，并执行空闲盘块数加1操作

○当栈中的空闲盘块号数目已达100时，表示栈已满，将现有栈中的100个空闲盘块号记入新回收的盘块中，并将新回收盘块号作为新栈底

## 4. 虚拟文件系统VFS

![](images/p05_b367cae8bb8251f10d762e69358a1a446ed836308b820d6d0be5001b0acaefd6.jpg)

○作为用户在访问文件的时候不需要了解不同文件系统的具体实现，这就是虚拟文件系统的功劳

虚拟文件系统(VFS)把文件系统的相关操作和不同文件系统的具体细节分离开，为所有的设备提供了统一的接口，用户程序访问文件时，通过VFS提供的系统调用来操作不同文件系统的文件

○虚拟文件系统抽象出了四种对象类型，新的文件系统只要支持这些接口就可以直接使用：

○超级块对象：标识一个已安装的特定文件系统。对应之前提到的超级块，用来存储已安装文件系统的信息

○索引节点对象：索引节点和文件是一对一的关系，文件被访问时才在内存中创建索引节点对象

○目录项对象：包含关联索引节点的指针和指向父目录、子目录的指针

○文件对象：表示一个与进程相关的，已打开的文件

## 5. 文件系统挂载

○文件系统在被使用之前必须先挂载（Mount），即将某个设备上的文件系统与操作系统中的一个目录建立关联，这样用户就可以通过访问该目录来访问设备中的文件

○根文件系统是所有挂载的起点，其他文件系统都在其下扩展

Windows系统:

○采用“驱动器号 + 路径”的方式（如C:\path\to\file）访问文件

○系统维护一个包含设备和卷信息的表，通过驱动器号来定位文件系统

Windows也支持将文件系统挂载到某个目录下的“挂载点”，类似UNIX的做法

○通过mount命令将设备挂载到一个目录（称为挂载点）

○根文件系统是所有其他文件系统的基础，其他文件系统必须挂载到根目录的某个子目录下才能访问

○卸载文件系统使用unmout命令

## 5 输入/输出管理

## 5.1 I/O管理概述

## 1. IO系统的功能、模型和接口

①I/O系统的基本功能

○隐藏I/O设备的细节：

O/I/O设备的类型非常多，且彼此间在很多方面都存在差异，为了对这些千差万别的I/O设备进行控制，通常会为它们配置相应的设备控制器，这是一种硬件设备，其中包含若干个用于存放控制命令和参数的寄存器，用户通过这些命令和参数，可以控制I/O设备执行所要求的操作

○I/O系统必须通过对I/O设备加以适当的抽象，以隐藏I/O设备的实现细节，仅向上层进程提供少量的、抽象的读/写命令，如read、write等

○保证设备无关性：

○用户不仅可以使用抽象的I/O命令，还可以使用抽象的逻辑设备名来使用设备，例如，当用户要输出打印时，他只须提供（读或）写的命令（用于提出对I/O设备的要求）和抽象的逻辑设备名，如/dev/printer，而不必指明具体是哪一台打印机

○对于OS本身而言，应允许在不需要将整个OS进行重新编译的情况下增添新的设备驱动程序，以方便新的I/O设备安装

○提高处理机和I/O设备的利用率：

○ 尽可能地让处理机和 I/O 设备并行操作，以提高它们的利用率

○要求处理机能快速响应用户的I/O请求，使I/O设备能够尽快运行起来

○要求尽量减少在每个I/O设备运行时处理机的干预时间

○对I/O设备进行控制：

○对I/O设备进行控制是设备驱动程序的功能之一

○确保对设备的正确共享：必须协调多个进程对同一设备的访问，防止竞争与冲突，保证共享有序进行

○大多数的设备都包括了较多的机和电气部分，运行时容易出现错误和故障

○从处理的角度看，可以将错误分为临时性错误和持久性错误

○临时性错误：可通过重试操作来纠正它

\- 持久性错误：需要向上层报告

②I/O系统的层次结构

![](images/p05_39d511485586cc7d59cc9061adbdbc8e675ed589cf41e2994eb9093df4abf7b9.jpg)

○用户层软件：用于提供与用户交互的接口，用户可直接调用该层所提供的与I/O操作有关的库函数对设备进行操作

○与设备无关的I/O软件：用于实现用户程序与设备驱动程序的统一接口、设备命名、设备保护以及设备的分配与释放等，同时为设备管理和数据传输提供必要的存储空间

○设备驱动程序：与硬件直接相关，用于执行系统对I/O设备发出的操作指令，换言之，是驱动I/O设备工作的驱动程序

○中断处理程序：用于保存被中断进程的CPU现场环境，保存完成后转入相应的中断处理程序处理中断，处理完成后再恢复被中断进程的CPU现场环境，最后返回被中断进程

## ②I/O系统的模型

![](images/p05_f09061dac1de922dd36aa97aca90dc9e4c3872f376cd8b290014076f68e2d234.jpg)

## OI/O系统的上/下接口：

○I/O系统接口：

○上接口是I/O系统接口，它是I/O系统与上层系统之间的接口，向上层系统提供对设备进行操作的抽象I/O

命令，以方便上层系统对设备进行使用

○有不少OS在用户层提供了与I/O操作有关的库函数供用户使用

○在上层系统中有文件系统、虚拟存储器系统以及用户进程等

## ○软件/硬件接口：

○下接口是软件/硬件接口

○它的上面是中断处理程序和用于不同设备的设备驱动程序

○它的下面是各种设备的控制器，如CD-ROM控制器、硬盘控制器、键盘控制

OI/O系统的分层：与前面所述的I/O软件的分层相对应，I/O系统本身也可分为以下3个层次

## ○中断处理程序：

○它处于I/O系统的最低层，直接与硬件进行交互

○当有I/O设备发来中断请求信号时，在中断硬件做了初步处理后，便转向中断处理程序

○它首先保存被中断进程的CPU现场环境，然后转入相应设备的中断处理程序处理中断，在中断处理完成后又恢复被中断进程的CPU现场环境，并返回断点继续运行

## ○设备驱动程序：

○它处于I/O系统的次低层，是进程和设备控制器之间的通信程序

○将上层发来的抽象I/O请求转换为针对I/O设备的具体命令和参数，并把它们装入设备控制器中的命令寄存器和参数寄存器中，或者相反

○由于设备之间的差异很大，每类设备的驱动程序都不同，故必须由设备制造厂提供设备驱动程序，而不是由OS设计者来设计，因此，每当在系统中增加一个新设备时，都需要由设备制造厂提供新的驱动程序

## ○与设备无关的I/O软件：

☐I/O软件独立于具体使用的物理设备，由此带来的最大好处是提高了I/O系统的可适应性和可扩展性，使它们能应用于许多类型的设备，而且在每次增加新设备或替换老设备时，都不需要对I/O软件进行修改，这样就方便了系统的更新和扩展

○与设备无关的I/O软件的内容包括设备命名、设备分配、数据缓冲和数据高速缓冲等

## ④I/O系统的接口

○块设备接口：

○块设备：

○所谓块设备，是指数据的存取和传输都是以数据块为单位的设备

○典型的块设备是磁盘，该设备的基本特征是传输速率较高，通常为每秒几十MB到几百MB，另一特征是可寻址，即能指定数据的输入源地址以及输出的目标地址，可随机读/写磁盘中的任一块

○磁盘设备的I/O通常采用DMA方式

○隐藏了磁盘和二维结构：

○块设备接口将磁盘上的所有区从0到n-1依次编号，n是磁盘中的区总数，经过这样编号后，就可以把磁盘的二维结构变为线性序列

○在二维结构中，每个区的地址需要用磁道号和区号来表示，所以块设备接口隐藏了磁盘地址是二维结构的事实

○将抽象命令映射为低层操作：

○块设备接口支持上层发来的、面向文件或设备的打开、读、写和关闭等抽象命令

该接口将上述命令映射为设备能识别的较低层的具体操作，例如，上层发来读磁盘命令时，它会先将抽象命令中的逻辑块号转换为磁盘的盘面号、磁道号和区号等

## ○流设备接口：

## ○字符设备：

○所谓字符设备，是指数据的存取和传输是以字符（字节）为单位的设备，如键盘、打印机等

○字符设备的基本特征是传输速率较低，通常为每秒几B至数千B。其另一特征是不可寻址，即不能指定数据的输入源地址以及输出的目标地址

○字符设备在I/O时通常采用中断驱动I/O方式

## Oget操作和put操作：

○由于字符设备是不可寻址的，因而对它只能采取顺序存取方式

○通常会为字符设备建立一个字符缓冲区（队列），设备的I/O字节流顺序地进入字符缓冲区（读入），或从字符缓冲区顺序地送出到设备（输出）

○用户程序获取或输出字节的方法是采用get操作和put操作：get操作用于从字符缓冲区取得一个字节（到内存），并将它返回给调用者；而put操作则用于将一个新字节（从内存）输出到字符缓冲区，以待送出到设备

## ○in-control指令:

○因字符设备的类型非常多，且差异甚大，所以为了以统一的方式来处理它们，通常会在字符设备接口中提供一种通用的in-control指令

○该指令中包含了许多参数，每个参数均表示一个与具体设备相关的特定功能

## ○网络通信接口：

○在现代OS中，都提供了面向网络的功能，但首先还需要通过某种方式，把计算机连接到网络上

○同时OS也必须提供相应的网络软件和网络通信接口，以使计算机能通过网络同网络上的其他计算机进行通信，或上网浏览信息

## 2. IO设备和设备控制器

## ①I/O设备的类型

○按使用特性分类：

○存储设备：用于存储信息的主要设备，该类设备存取速度较内存慢，但容量较内存却大得多，价格低廉

○I/O设备：它又可分为输入设备、输出设备和交互式设备

○输入设备：用于接收外部信息，如键盘、鼠标、扫描仪、视频像机等

\- 输出设备：用于将计算机处理后的信息送向处理机外部的设备，如打印机、图仪等

○交互式设备：集成了上述两类设备，主要有显示器等，用于同步显示用户命令以及命令执行的结果
○按传输速率分类：

○低速设备：传输速率仅为每秒几字节至数百字节，典型的低速设备有键盘、鼠标等

○中速设备：传输速率为每秒数千字节至数十万字节，典型的中速设备有行式打印机、激光打印机等
○按共享属性分类：

○独占设备：

○进程应互斥地访问此类设备，即系统一旦把此类设备分配给某进程后，便由该进程独占，直至用完释放

○典型的独占设备有打印机、磁带机等

○系统在对独占设备进行分配时，还应考虑分配的安全性

○共享设备：

○在一段时间内允许多个进程同时访问的设备

○典型的共享设备是磁盘

## ②设备控制器的基本功能

○接收和识别命令：设备控制器能接收并识别处理机发来的多种命令。在控制器中具有相应的控制寄存器，用于存放接收的命令和参数，并对所接收的命令进行译码

○数据交换：

○设备控制器能实现CPU与设备控制器之间、设备控制器与设备之间的数据交换

○CPU与设备控制器之间通过数据总线，由CPU并行地把数据写入设备控制器，或从设备控制器中并行地读出数据

○设备控制器与设备之间通过寄存器，由设备将数据输入设备控制器，或由设备控制器传送数据给设备

○标志和报告设备的状态：设备控制器会记下设备的状态以供CPU了解

○地址识别：

○设备控制器是一个可编址的设备，其必须能够识别自身所控制的每个设备的地址

○当控制一个设备时，其只有一个唯一的设备地址；当控制多个设备时，其含有多个设备地址，并使每个设备地址对应一个设备

○为使CPU能向（或从）寄存器中写入（或读出）数据，这些寄存器都应具有唯一的地址

○由于I/O设备的数据传输速率较低，而CPU和内存的速率却很高，故在设备控制器中必须设置一缓冲区

○在输出时，用此缓冲区暂存由主机高速传来的数据，然后再以I/O设备所具有的传输速率将缓冲区中的数据传送给I/O设备

○在输入时，缓冲区则用于暂存从I/O设备传来的数据，待接收到一批数据后，再将缓冲区中的数据高速地传送给主机

## ○差错控制:

○若发现传送中出现了错误，则通常会将差错检测码置位，并向CPU报告，于是CPU将本次传送来的数据作废，并重新进行一次传送

## ③设备与设备控制器之间的接口

![](images/p05_1bd29b6b08cf088be24eaa4fe3c14992e09e2f119fd15cd0c8b17f629cdba916.jpg)

○I/O接口指主机与I/O设备之间设置的一个硬件电路及其相应的软件控制，在主机侧通过IO总线与内存、CPU相连
○数据线：

○使用数据线在数据缓冲寄存器与内存或CPU的寄存器之间进行数据传送

○接口和设备的状态信息被记录在状态寄存器中，通过数据线将状态信息送到CPU，以供查用

○CPU对外设的控制命令也通过数据线传送，一般将其送到IO接口的控制寄存器

○因为状态寄存器和控制寄存器传送方向相反，CPU对它们的访问时间一般都是错开的，所以有的IO接口将它们合而为一

## ○地址线：

○用于给出要访问的IO接口中寄存器的地址，它和读/写控制信号一起被送到IO接口中的控制逻辑部件中

○其中地址信息用以选择和主机交换数据的寄存器，通过控制线传来的读/写控制信号也有可能参与地址译码
○控制线：

○控制线中还有一些仲裁信号和握手信号等也可被IO接口使用，IO接口中的IO控制逻辑还要能对控制寄存器中的命令字进行译码

○将得到的控制信号通过外设界面控制逻辑送外设，同时将数据缓冲寄存器的数据发送到外设或从外设接收数据到数据缓冲寄存器

○数据线、地址线、控制线都是双向的，因为如果某个I/O接口能作为数据通信的主控设备（如DMA控制器），那么它就可以发起总线事务并控制总线进行数据传送，控制线上的控制信号由它决定，它的地址线方向是输出

## 3. 中断和中断处理程序

## ①异常

○内部异常由处理器内部异常引起的意外事件，通常和指令的执行有关

○分类：

○故障：

○引起故障的指令启动后、执行结束前被检测到的异常事件

○非法操作码、缺段或缺页、除数为0等都是故障

○自陷：

○预先安排的一种异常事件

事先在程序中用一条特殊指令或通过某种方式设定特殊控制标志来人为设置一个陷阱，当执行到被设置了陷阱的指令时，CPU在执行完自陷指令后，自动根据不同陷阱类型进行相应的处理，然后回到自陷指令的下一条执行

○断点调试、单步跟踪、系统调用指令、条件自陷指令等都是自陷指令

○在指令执行过程中发生了使计算机无法继续执行的硬件故障

○控制器故障、存储器校验错等都是终止

## ②中断

○这种特殊事件与执行的指令无关，由CPU外部的I/O发出

$\bigcirc$ 程序执行过程中，若外设完成任务或发生某些特殊事件（如打印机缺纸、定时采样计数时间到、键盘换充满等），会向CPU发中断请求，要求CPU对这些情况进行处理

○每条指令执行完时，CPU会主动查询有没有中断请求，若有，则将下一条指令地址作为断点保存，然后转到相应的中断服务程序执行，结束后回到断点继续执行

○分类：

○可屏蔽中断：

○通过可屏蔽中断请求线INTR向CPU发出的中断请求

○CPU可以通过在中断控制器中设置相应的屏蔽字来屏蔽一个中断

○不可屏蔽中断：

○通过专门的不可屏蔽中断请求线NMI向CPU发出的中断请求，通常是非常紧急的硬件故障，如电源掉电等

## ③中断处理程序

![](images/p05_7c647c630cc2f2b099ce79484c78a64d1071f2d079b944b5edda248a75434095.jpg)

## ○ 测定是否有未响应的中断信号：

○每当设备完成一个字符（字或数据块）的读入（或输出），设备控制器便会向CPU发送一中断请求信号，请求CPU将设备已读入的数据传送到内存的缓冲区中（读入），或者请求CPU将要输出的数据传送给设备控制器（输出）

$\bigcirc$ 程序每当执行完当前指令后，CPU都要测试是否有未响应的中断信号，没有则继续执行下一条指令，有则停止原有进程的执行，准备转去执行中断处理程序，即为把CPU的控制权转交给中断处理程序做准备

## BOK408-操作系统知识点速查手册

○保护被中断进程的CPU现场环境：

![](images/p05_7a063f5425f1536b410616930b1060381ee4e3df47bae69c5a1207b2f83f28dd.jpg)

○将断点（PC和PSW）保存在中断栈中

○将CPU现场（寄存器）保存在中断栈中

○转入相应设备的中断处理程序：

○由CPU对各个中断信号源进行测试，以确定引起本次中断的I/O设备，并向提供中断信号的设备发送确认信号

○在该设备收到确认信号后，就立即取消它所发出的中断请求信号

○将相应设备的中断处理程序的入口地址装入PC中，以便可自动转入相应设备的中断处理程序

○处理中断：对不同的设备有不同的中断处理程序

○恢复CPU现场环境后退出中断：

○将保存在中断栈中的被中断进程的CPU现场信息取出，并装入相应的寄存器中，其中包括该程序下一次要执行的指令的地址N+1、处理机状态字以及各通用寄存器和段寄存器的内容

O/I/O操作完成后，驱动程序必须检查本次I/O操作中是否发生了错误，并向上层软件报告，最终向调用者报告本次I/O的执行情况

## 4. IO设备的控制方法

## ①程序查询方式

![](images/p05_24cd34eb7c3821defeee2b1e8c3c0de520146364168dbdafcfc087a29797e710.jpg)

![](images/p05_ac3ddb25989e8d85f17f41742247a5b8d1e62ed940fd3aa86c26fe3d697b8c39.jpg)  
程序轮询IO方式  
中断驱动IO方式  
DMA方式

## ○通过程序来定时或持续查询接口状态

信息交换的控制完全由CPU执行程序实现，接口中设置一个数据缓冲寄存器和一个设备状态寄存器。主机进行I/O操作时，先发出询问信号，读取设备的状态并根据设备状态决定下一步操作究竟是进行数据传送还是等待

○CPU与I/O串行工作，且I/O时进程不会被阻塞（因为CPU一直没有离开当前进程）

○工作流程：

○CPU执行初始化程序，并预置传送参数

○向I/O接口发出命令字，启动I/O设备

○从外设接口读取其状态信息

○CPU不断查询I/O设备状态，直到外设准备就绪

○传送一次数据

○修改地址和计数器参数

○判断传送是否结束，若未结束转第三步，直到计数器为0
○两种查询方式：

○独占查询：一旦设备被启动，CPU就一直持续查询接口状态，CPU花费 $100\%$ 的时间用于IO操作，此时外设和CPU完全串行工作

○定时查询：CPU周期性地查询接口状态，每次总是等到条件满足才进行一个数据的传送，传送完成后返回到用户程序，定时查询的时间间隔与设备的数据传输速率有关

## ②程序中断方式

○CPU在程序中安排好在某个时机启动某台外设，然后CPU继续执行当前的程序

一旦外设完成数据传送的准备工作，就主动向CPU发送中断请求，请求CPU为自己服务

○在可以响应中断的条件下，CPU暂时中止正在执行的程序，转去执行中断服务程序为外设服务，在中断服务程序中完成一次主机与外设之间的数据传送

○传送完成后，CPU返回原来的程序

## ○中断响应过程：

○关中断

○保存断点：

○将PC和PSW的内容保存在栈或特定寄存器中

○通常情况下，异常的断点是当前指令的地址（自陷除外），中断的断点则是下一条指令的地址
○引出中断服务程序：识别中断源（硬件向量法/软件查询法），将对应的服务程序入口地址送入程序计数器PC

○中断响应的条件：必须同时满足3个条件，CPU才会响应中断

○CPU处于开中断

○至少要有一个未被屏蔽的中断请求

○当前指令刚执行完

## ○中断处理过程：

○前三步皆为硬件自动完成的中断隐指令阶段，之后为软件处理的中断服务程序

○单重中断:

\- 关中断
- 识别中断源
- 保存断点
- 保护现场
- 执行中断服务程序
- 恢复现场
- 开中断
- 中断返回

○多重中断：
○关中断
○识别中断源
○保存断点
○保护现场和屏蔽字
○开中断
○执行中断服务程序
○关中断
○恢复现场和屏蔽字
○开中断
○中断返回

## ③DMA（直接存储器存取）方式

![](images/p05_051d12566c4afb43155c129bd565fd8927e48f652f4a9b46c3c0b1b46addcfe4.jpg)

○主存和DMA接口之间有一条直接数据通路，DMA传送时，CPU让出总线控制权，由DMA控制器控制总线，通过“挪用”一个主存周期完成和主存之间的一次数据交换，或独占若干个主存周期完成一批数据的交换

ODMA方式传送数据不需要经过CPU，I/O与主机并行工作，程序和传送并行工作

○主要用于磁盘等高速设备数据传送

○DMA的传送方式：

○停止CPU访存：

○当I/O设备有DMA请求时，由DMA控制器向CPU发送一个停止信号，使CPU脱离总线，停止访问主存，直到DMA传送一块数据结束

○数据传送结束后，DMA控制器通知CPU可以使用主存，并把总线控制权还给CPU

OI/O设备有DMA请求时，CPU不在访存，此时I/O的访存请求与CPU未发生冲突

OI/O设备有DMA请求时，CPU正在访存，此时必须等待存取周期结束后，CPU再将总线占有权让出

O/I/O和CPU同时请求访存，出现访存冲突，此时CPU要先暂时放弃总线占有权，此时由I/O设备挪用一个或几个存取周期，传送完一个数据后立即释放总线，是一种单字传输方式

## ○DMA与CPU交替访存：

○适用于CPU工作周期比主存存取周期长的情况

○可将一个CPU周期分为C1和C2两个周期，其中C1专供DMA访存，C2专供CPU访存

○这种方式不需要总线使用权的申请、建立和归还过程，总线使用权是通过C1和C2分时控制的○DMA的传送过程：

## ○DMA控制器的初始化（预处理）：

○准备内存区：若是从外设输入数据，则进行内存缓冲区的申请，对缓冲区初始化；若是输出数据到外设，则在内存准备好数据1

○设置传送参数：执行输入输出指令来测试外设状态，并对DMA控制器设置各种参数

○发送“启动DMA传送”命令，然后调度CPU执行其他进程

## ○DMA数据传送：

○CPU预置好DMA传送参数并发送“启动DMA传送”命令后，就把数据传送的工作交给了DMA控制器，整个DMA传送过程中不再需要CPU参与

○DMA控制器给出内存地址，读写线发命令，数据线给数据，每完成一个数据传送，字计数值减1并修改主存地址，字计数器位0时完成所有IO操作

○在DMA传输中，宏观上以数据块为单位进行传送，即一次总线请求对应一次数据块传输，但微观实现上，DMA寄存器的宽度通常只有一个字，因此一个数据块会被分解为多个字依次传输，整个过程由字计数器负责控制，确保完成完整的数据块传送

## ○DMA结束处理（后处理）：

○字计数器=0，则发出“DMA结束”中断请求信号给CPU，转入中断服务程序，做一些数据校验等后处理工作

## 5.2 设备驱动程序

## 1. 设备驱动程序概述

## ①设备驱动程序的功能

○接受上层软件发来的命令和参数，转换为与设备相关的底层操作序列(如逻辑盘块号转换为磁盘的磁道号、扇区号)

○检查用户IO请求的合法性，了解IO设备的工作状态，传递与IO设备操作有关的参数，设置设备的工作方式

○发出IO命令，如果设备空闲则启动IO设备，设备忙碌则将请求者的请求挂在队列等待

○及时响应由设备控制器发来的中断请求，根据其中断类型，调用相应的中断处理程序进行处理

## ②设备驱动程序的特点

○设备驱动程序是实现在与设备无关的软件和设备控制器之间通信和转换的程序，它将抽象的I/O请求转换成具体的I/O操作后传送给设备控制器，又把设备控制器中所记录的设备状态和I/O操作的完成情况及时地反映给请求I/O的进程

O设备驱动程序与设备控制器以及I/O设备的硬件特性紧密相关，对于不同类型的I/O设备，应配置不同的设备驱动程序，但可以为相同的多个I/O设备设置一个设备驱动程序

O设备驱动程序与I/O设备所采用的I/O控制方式紧密相关，常用的I/O控制方式是中断驱动I/O方式和DMA方式

○由于设备驱动程序与硬件紧密相关，因而其中的一部分必须用汇编语言书写，目前有很多设备驱动程序的基本部分都已固化在ROM中

设备驱动程序应允许可重入，一个正在运行的设备驱动程序常会在一次调用完成前被再次调用

## ③设备处理方式

○为每类设备设置一个进程，专门用于执行这类设备的I/O操作，例如为所有的交互式终端设置一个交互式终端进程，活着为同一类型的打印机设置一个打印进程，这种方式比较适合于较大的系统

○在整个系统中设置一个I/O进程，专门用于执行系统中各类设备的I/O操作，也可以设置一个输入进程和一个输出进程，分别处理系统中的输入操作和输出操作

○不设置专门的设备处理进程，而只为各类设备设置相应的设备驱动程序，供用户或系统进程调用，这种方式目前用得较多

## 2. 设备驱动程序的执行过程

## ○将抽象要求转换为具体要求：

○由于用户及上层软件对设备控制器的具体情况毫无了解，因而只能发出命令（抽象要求），这些命令是无法传送给设备控制器的，所以需要将这些抽象要求转换为具体要求

○在OS中只有设备驱动程序是同时了解抽象要求和设备控制器中的寄存器情况的，也只有它才知道命令、数据和参数应分别送往哪个寄存器，所以由设备驱动程序负责完成转换

## ○校验服务请求：

○设备驱动程序在启动I/O设备之前，必须先检查该用户的I/O请求是不是该设备能够执行的，I/O系统可以根据具体情况做出不同的决定

## ○检查设备的状态：

○设备驱动程序在启动设备之前，要先把状态寄存器中的内容读入CPU的某个寄存器中，通过测试寄存器中的不同位来了解设备的状态

## ○传送必要的参数：

○在确定设备处于接收（发送）就绪状态后，便可向设备控制器的相应寄存器传送数据以及同控制本次数据传送有关的参数

## ○启动I/O设备：

○在完成上述各项准备工作后，驱动程序便可向设备控制器中的命令寄存器传送相应的控制命令

○对于字符设备，若发出的是写命令，则设备驱动程序会把一个字节（或字）传送给设备控制器；若发出的是读命

令，则设备驱动程序会等待接收数据，并通过读入设备控制器的状态寄存器中状态字的方法来确定数据是否到达

## 3. 设备驱动程序的框架

○设备驱动程序和外界的接口：

设备驱动程序与OS内核的接口：为了实现设备无关性，在UNIX和Linux系统中，设备被作为特别文件处理，用户的I/O请求、对命令的合法性检查以及参数处理任务等，都在文件系统中统一处理，只在需要各种设备执行具体操作时，系统才会通过相应的数据结构（如UNIX系统的块设备转接表、字符设备转接表等）转入不同的设备驱动程序

设备驱动程序与系统引导的接口：这一部分利用设备驱动程序对设备进行初始化，初始化内容包括为管理设备而分配的数据结构、设备的请求队列等

$\bigcirc$ 设备驱动程序与设备的接口：这一部分与具体设备密切相关，描述了设备驱动程序如何与设备交互作用 $\bigcirc$ 设备驱动程序的组成：

○设备驱动程序的注册与注销：

○设备驱动程序可在系统初启时初始化，也可在需要时动态加载

○ 初始化的一项重要工作就是设备登记（或注册），即把设备驱动程序的地址登记在设备表的相应表项中

○经登记后，只要知道设备的主设备号，就可以找到该类设备的各种驱动函数，在设备驱动程序上的其他内核模块中就可以看见这个模块

○当关闭设备时，要从内核中注销设备驱动程序

## ○设备的打开与释放：

○打开设备需要完成以下工作：增加设备的使用计数；检查设备的状态，以及是否存在设备尚未准备好或者类似的硬件问题

○若是首次打开，则初始化设备；识别次设备号；根据需要更新相关的数据结构

○释放设备又称关闭设备，是打开设备的逆过程，释放设备主要需要完成以下工作：释放打开设备时所分配的内存；若是最后一个释放，则关闭设备；减少设备的使用计数

## ○设备的读/写操作：

○设备驱动程序接受来自上层与设备无关软件的抽象请求，并使该请求得以执行

○如果请求到来时设备驱动程序是空闲的，它就会立即执行该请求；它若正忙于处理前面的请求，则把新请求放入未完成队列中，并尽快处理

○设备驱动程序确定发给设备控制器的命令后，会把它们写入设备控制器的设备寄存器中

○主要用于对特殊文件的低层参数进行操作

○如果对象是设备文件且有相应的I/O控制函数，则转到该函数，依据上层模块提供的I/O控制命令读取并设置有关的参数

## ○设备的中断与轮询：

○如果设备支持中断，则按照中断驱动I/O方式进行处理

○对于不支持中断的设备，读/写时需要轮询设备状态，以决定是否继续进行数据传送

## 5.3 设备独立性软件

## 1. 设备独立性软件概述

<table><tr><td>设备驱动程序的统一接口</td></tr><tr><td>缓冲</td></tr><tr><td>错误报告</td></tr><tr><td>分配与释放专用设备</td></tr><tr><td>提供与设备无关的块大小</td></tr></table>

## ○提供设备驱动程序的统一接口：

○要求每个设备驱动程序与OS之间都有相同或相近的接口，使添加一个新的设备驱动程序变得很容易，同时在很大程度上方便了开发人员对设备驱动程序的编制

○要将抽象的设备名映射到适当的设备驱动程序上，或者说将抽象的设备名转换为具体的物理设备名，并进一步找到相应物理设备的设备驱动程序入口

○应对设备进行保护，禁止用户直接访问设备，以防止无权访问的用户使用设备

## ○缓冲管理：

无论是字符设备还是块设备，它们的运行速度都远低于CPU的速度，为了缓和CPU与I/O设备之间的矛盾、提高CPU的利用率，分别为字符设备和块设备配置了相应的缓冲区

## ○差错控制：

○一般来说，设备出现故障后，主要由设备驱动程序对其进行处理，而与设备无关的I/O软件只处理那些设备驱动程序无法处理的错误

## ○独占设备的分配与回收：

对于独占设备，为了避免各进程对独占设备的争夺，必须由系统来统一分配此类设备，而不允许进程自行使用。每当进程需要使用某独占设备时，必须先提出申请。OS接到对设备的请求后，先对进程所请求的独占设备进行检查，看该设备是否空闲。若空闲，则把该设备分配给请求进程。否则，进程将被阻塞，并放入该设备的请求队列中等待。等到其他进程释放该设备后，如果该设备的请求队列中存在进程，则将队列中的第一个进程唤醒，该进程得到设备后继续运行；否则，将该设备的状态置为“空闲”，实现设备回收

## ○提供独立于设备的逻辑数据块：

○不同类型的设备的数据交换单位是不同的，读取和传输数据的速率也各不相同，如字符设备以单个字节（字）为单位，块设备以一个数据块为单位

即使同一类型的设备，它们的数据交换单位的大小也是有差异的，如不同磁盘由于区大小的不同，可能会造成数据块大小的不一致

○与设备无关软件应能隐藏这些差异而使用逻辑设备，并向上层软件提供大小统一的逻辑数据块

## 2. 设备分配与回收

①设备分配中的数据结构

○设备控制表DCT:

![](images/p05_1182e8be75bbf1bfde7d063f85f24d0f69ed0ac0785e5d71a2c3f8ed27204fa9.jpg)

○系统为每个设备都配置了一张设备控制表，用于记录设备的情况

○在DCT中，除了有用于指示设备类型的字段type和设备标识符deviceld外，还应有下列字段：

○设备队列的队首指针：凡因请求本设备而未得到满足的进程，应将其PCB按照一定的策略排成一个设备请求队列，其队首指针指向队首PCB

○设备状态：用于表示当前设备的状态（忙/闲）

○与设备连接的控制器控制表指针：该指针指向该设备所连接的控制器的控制表

○重复执行次数（或时间）：由于外部设备在传送数据时较易发生数据传送错误，因此在许多系统中规定了设备在工作中发生错误时应重复执行的次数，在重复执行中，若能够正常传送，则仍认为传送成功，仅当重复执行次数达到规定值而仍不成功时，才认为传送失败

○当某进程释放某设备，且无其他进程请求该设备时，系统将该设备DCT中的设备状态改为空闲即可实现设备回收

<table><tr><td>控制器标识符:controllerid</td></tr><tr><td>控制器状态:忙/闲</td></tr><tr><td>与控制器连接的通道控制表指针</td></tr><tr><td>控制器队列的队首指针</td></tr><tr><td>控制器队列的队尾指针</td></tr></table>

![](images/p05_4a72c551a79dd580f0b2139f637f2bdeb47a55105df19d785f2ad314142ad1a3.jpg)

○控制器控制表COCT：系统为每个控制器都设置了用于记录控制器情况的控制器控制表

○通道控制表CHCT：每个通道都有一张通道控制表

\- 系统设备表SDT：系统范围的数据结构，记录了系统中全部设备的情况，每个设备占一个表目，其中包含设备类型、设备标识符、DCT及设备驱动程序入口等项

②设备分配时应考虑的因素

○设备的固有属性：

○独占设备的分配策略：将一个设备分配给某进程后，便由该进程独占该设备，直至该进程完成或释放该设备

○共享设备的分配策略：对于共享设备，可将其同时分配给多个进程使用，此时须注意对这些进程访问该设备的先后次序进行合理调度

○虚拟设备的分配策略：虚拟设备属于可共享设备，可以将它同时分配给多个进程使用

设备分配算法：

○FCFS算法：该算法根据各进程对某设备提出请求的先后次序，将这些进程排成一个设备请求队列，设备分配程序总会把设备首先分配给队首进程

○最高优先级优先算法：在利用该算法形成设备队列时，优先级高的进程会排在设备队列前面，而对于优先级相同的I/O请求，则按FCFS原则排队

## BOK408-操作系统知识点速查手册

## ○设备分配中安全性：

○安全分配方式：每当进程发出I/O请求后，便进入阻塞状态，直到其I/O操作完成时才被唤醒。在采用该策略时，进程一旦获得某种设备后便会阻塞，不能再请求任何资源，而在它阻塞时又不保持任何资源。因此，这种分配方式弃了造成死锁的四个必要条件之一的“请求和保持”条件，故设备分配是安全的。其缺点是CPU与I/O设备是顺序工作的

○不安全分配方式：在这种分配方式中，进程在发出I/O请求后仍继续运行，需要时又会发出第二个I/O请求、第三个I/O请求等。仅当进程所请求的设备已被另一进程占用时，才进入阻塞状态。该策略的优点是，一个进程可同时操作多个设备，这使进程能够迅速推进。其缺点是分配不安全，因为这种分配方式可能具备“请求和保持”条件，从而可能造成死锁。因此，在设备分配程序中，应对本次的设备分配是否会发生死锁进行安全性计算，仅当计算结果表明分配安全时，才进行设备分配

## ③独占设备的分配程序

O分配设备：先根据I/O请求中的物理设备名，查找SDT，从中找出该设备的DCT，再根据DCT中的设备状态字段获知该设备是否正忙。若忙，则将请求I/O的进程的PCB挂在设备队列上。否则，按照一定的算法计算本次设备分配的安全性。如果不会导致系统进入不安全状态，则将设备分配给请求进程。否则，仍将其PCB插入设备等待队列

O分配控制器：在系统把设备分配给请求I/O的进程后，再到其DCT中找出与该设备连接的控制器的COCT，从COCT的状态字段中可知该控制器是否正忙。若忙，则将请求I/O进程的PCB挂在该控制器的等待队列上。否则，将该控制器分配给进程

○分配通道：在该COCT中又可找到与该控制器连接的通道的CHCT。根据CHCT内的状态信息可知该通道是否正忙。若忙，则将请求I/O的进程挂在该通道的等待队列上；否则，将该通道分配给进程。只有在设备、控制器和通道三者都分配成功时，这次的设备分配才算成功。然后，便可启动该I/O设备进行数据传送

## 3. 逻辑设备名映射到物理设备名

## ①逻辑设备表

○在逻辑设备表的每个表目中包含3项内容：逻辑设备名、物理设备名和设备驱动程序的入口地址

○当进程用逻辑设备名请求分配I/O设备时，系统会根据当时的具体情况为它分配一台相应的物理设备

○与此同时，在逻辑设备表上会建立一个表目，填上应用程序中使用的逻辑设备名和系统分配的物理设备名，以及该设备驱动程序的入口地址

○当以后进程再利用该逻辑设备名请求I/O操作时，系统通过查找逻辑设备表便可找到该逻辑设备所对应的物理设备及其设备驱动程序

## ②逻辑设备表的设置

<table><tr><td>逻辑设备名</td><td>物理设备名</td><td>设备驱动程序的入口地址</td></tr><tr><td>/dev/tty</td><td>3</td><td>1024</td></tr><tr><td>/dev/printer</td><td>5</td><td>2046</td></tr><tr><td>...</td><td>...</td><td>...</td></tr></table>

格式一

<table><tr><td>逻辑设备名</td><td>物理设备名</td></tr><tr><td>/dev/tty</td><td>3</td></tr><tr><td>/dev/printer</td><td>5</td></tr><tr><td>...</td><td>...</td></tr></table>

格式二

## ○第一种方式：

○在整个系统中只设置一张逻辑设备表

○由于系统中所有进程的设备分配情况都记录在同一张逻辑设备表中，因而不允许在逻辑设备表中存在相同的逻辑设备名，这就要求所有用户都不能使用相同的逻辑设备名

○这种方式主要用于单用户系统

## ○第二种方式：

○是为每个用户设置一张逻辑设备表

○每当用户登录系统时，系统便会为该用户建立一个进程，同时也会为之建立一张逻辑设备表，并将该表放入进程的PCB中

## 4. 缓冲区管理

①缓冲的引入

○缓和CPU I/O设备间速度不配的矛盾

○减少对CPU中断的频率，放对CPU中断响应时间的限制

○解决数据度不配的问题

☐提高CPU I/O设备之间的并行性

②单缓冲区和双缓冲区

![](images/p05_b08ca4f9a80c4732c9edc40b253bc51cde485c869e160dec2579848a714d8adc.jpg)

○单缓冲区：每一块数据处理时间为Max(C,T)+M

$\bigcirc  {T = C}$ 时,处理一块数据的时间是 $M + T$ 或 $M + C$

![](images/p05_f6fe69ceb26931ce3055575749951a0ad03f9bfddf702da80b7952cf101effdc.jpg)

$\bigcirc T > C$ 时, 处理一块数据的时间是 $M + T$

![](images/p05_16cdeef1aedccfd3befb923e0167f5790c6073ac658b0fd9f0e001ef9820b4c8.jpg)

$\bigcirc T < C$ 时, 处理一块数据的时间是 $M + C$

![](images/p05_b97b05b475aadd478473616f7b7c6ef8f92da01381a8b9695357e981a54dc377.jpg)

○双缓冲区：每一块数据处理时间为Max(C+M,T)

![](images/p05_f721365403660f801fb28da8faed1eca909ea9282e7bfe9ec387df7dabf9bc1b.jpg)

○若C+M<T，可让块设备连续输入

○若C+M>T，可使CPU不必等待设备输入

○如果在实现两台机器之间的通信时仅为它们设置了单缓冲区，那么它们之间在任一时刻都只能实现单方向的数据传输

○为了实现双向数据传输，必须在两台机器中都设置两个缓冲区，一个用作发送缓冲区，另一个用作接收缓冲区

![](images/p05_491c1e9952cff1facf2a9d11447c537db25ccf1b71481cdfda91681d959c3775.jpg)  
单缓冲区

![](images/p05_5808c276e532b6b9533b176c507940d5989cd92834e52ae17fbf1e3ee1f876d6.jpg)  
双缓冲区

## ③环形缓冲区

![](images/p05_2b4ea9903657a832f7fae02aaf992380593d27a9c16540288c57ef8428a6680f.jpg)

## ○组成：

○多个缓冲区：在环形缓冲区中包含多个缓冲区，各缓冲区的大小相同。作为输入的多缓冲区可分为3种类型：用于装输入数据的空缓冲区R、已装满数据的缓冲区G、计算进程正在使用的现行工作缓冲区C

○多个指针：作为输入的缓冲区可设置3个指针：用于指示计算进程下次可用缓冲区G的指针Nextg，用于指示输入进程下次可用空缓冲区R的指针Nexti，以及用于指示计算进程正在使用的缓冲区C的指针Current
○使用：

○Getbuf过程:

○该过程将由指针Nextg所指示的缓冲区提供给进程使用，须把它改为现行工作缓冲区，并令Current指针指向该缓冲区的第一个单元，同时将Nextg移向下一个可用缓冲区G

○每当输入进程要使用空缓冲区来装入数据时，也调用Getbuf过程，由该过程将指针Nexti所指示的缓冲区提供给输入进程使用，同时将Nexti指针移向下一个空缓冲区R

○当计算进程把C缓冲区中的数据提取完毕时，便调用Releasebuf过程，将缓冲区C释放，此时，把该缓冲区由当前（现行）工作缓冲区C改为空缓冲区R

○当输入进程把缓冲区装满时，也应调用Releasebuf过程，将该缓冲区释放，并将其改为可用缓冲区G
○进程间的同步问题：

○Nextl指上Nextg指针：

○这意味着输入进程输入数据的速度大于计算进程处理数据的速度，已把全部可用的空缓冲区装满，再无缓冲区可用

○此时，输入进程应阻塞，直到计算进程把某个缓冲区中的数据全部提取完，使之成为空缓冲区R，并调用Releasebuf过程将它释放后，才可将输入进程唤醒。这种情况被称为“系统受计算限制”

## ○Nextg指上Nextl指针：

○这意味着输入数据的速度小于计算进程处理数据的速度，使装有输入数据的缓冲区都被抽空，再无装有数据的缓冲区供计算进程提取数据

○这时，计算进程只能阻塞，直至输入进程又装满某个缓冲区，并调用Releasebuf过程将它释放后，才可将计算进程唤醒，这种情况被称为“系统受I/O限制”

## BOK408-操作系统知识点速查手册

## ④缓冲池

![](images/p05_ad63653d0b6b0284cc3f6a084bc8c62b9293675c5cceb169980c37f084dc2017.jpg)

○为了提高缓冲区的利用率，引入并广泛应用既可用于输入、又可用于输出的（公用）缓冲池（buffer pool），该池中设置了多个可供若干进程共享的缓冲区

○缓冲区仅是一组内存块的链表，而缓冲池则是包含了一个用于管理自身的数据结构和一组操作函数的管理机制，用于管理多个缓冲区

○组成：

○空缓冲队列emq：这是由空缓冲区所链成的队列，其队首指针F(emq)和队尾指针L(emq)分别指向该队列的首缓冲区和尾缓冲区

○输入队列inq：这是由装满输入数据的缓冲区所链成的队列，其队首指针F(Inq)和队尾指针L(inq)分别指向输入队列的队首缓冲区和队尾缓冲区

○输出队列outq：这是由装满输出数据的缓冲区所链成的队列，其队首指针F(outq)和队尾指针L(outq)分别指向该队列的队首缓冲区和队尾缓冲区

○4种工作缓冲区：用于收容输入数据的工作缓冲区、用于提取输入数据的工作缓冲区、用于收容输出数据的工作缓冲区以及用于提取输出数据的工作缓冲区

## ○工作方式：

○收容输入：输入进程可调用Getbuf(emq)过程，从空缓冲区队列emq的队首摘下一空缓冲区，并把它作为收容输入工作缓冲区hin。然后，把数据输入其中，装满后再调用Putbuf(inq, hin)过程，将它挂在输入队列ing上

○提取输入：计算进程可调用Getbuf (inq)过程，从输入队列inq的队首取得一缓冲区，并将它作为提取输入工作缓冲区sin，计算进程从中提取数据。计算进程用完该数据后，再调用Putbuf(emq, sin)过程，将它挂到空缓冲区队列emq上

○收容输出：计算进程可调用Getbuf(emq)过程，从空缓冲区队列emq的队首取得一空缓冲区，并将它作为收容输出工作缓冲区hout。当其中装满输出数据后，再调用Putbuf(outq, hout)过程，将它挂在输出队列outq末尾

○提取输出：输出进程可调用Getbuf(outq)过程，从输出队列的队首取得一装满输出数据的缓冲区，并将它作为提取输出工作缓冲区sout。在数据提取完后，再调用Putbuf(emq, sout)过程，将它挂在空缓冲区队列emq末尾

## 5.4 用户层的I/O软件

## 1. 系统调用与库函数

①系统调用

![](images/p05_2732810052b31bc5fc7f1e573d3c83ab99277bfac89ff3ba7844060adf03ae5e.jpg)

O应用程序可以通过系统调用间接地调用OS中的I/O过程，对I/O设备进行操作

○当应用程序需要执行某种I/O操作时，在应用程序中必须使用相应的系统调用。当OS捕获到应用程序中的该系统调用后，便会将CPU的状态从用户态转换到内核态，然后转向OS中的相应过程，由该过程执行所需的I/O操作。执行完成后，系统又将CPU状态从内核态转换到用户态，返回应用程序继续执行

○由OS向用户提供的所有功能，用户进程都必须通过系统调用来获取，系统调用是应用程序取得OS所有服务的唯一途径  
○在早期的OS中，系统调用是以汇编语言形式提供的，因此只有在用汇编语言书写的程序中才能直接使用系统调用，这对用户是非常不方便的；后来在C语言中，首先提供了与系统调用相对应的库函数

## ②库函数

○在C语言以及UNIX系统中，系统调用（如read）与各系统调用所使用的库函数（如read）之间，几乎是一一对应的

O内核提供了OS的基本功能，而库函数扩展了OS内核，使用户能方便地取得OS的服务

○在许多现代OS中，系统调用本身已经采用C语言编写，并以函数形式提供，因此在使用C语言编写的用户程序中可以直接使用这些系统调用

## 2. 假脱机系统SPOOLING

①假脱机系统的组成

![](images/p05_1bfeecb0bebaac89fc68a7687221219645df4f9205626b5c92dd3177222cea1b.jpg)

○输入井和输出井：

○磁盘上开出来的两个存储区域

○输入模拟脱机输入时的磁盘，用于收容I/O设备输入的数据

○输出模拟脱机输出时的磁盘，用于收容用户程序的输出数据

\- 输入/输出中的数据一般以文件的形式组织管理，一个文件仅存放某一个进程的输入（或输出）数据，所有进程的数据输入（或输出）文件可链接成为一个输入（或输出）队列
- 输入缓冲区和输出缓冲区：

○这是在内存中开的两个缓冲区，用于缓和CPU和磁盘之间速度不匹配的矛盾

○输入缓冲区用于暂存由输入设备传送来的数据，之后再将其传送到输入

○输出缓冲区用于暂存从输出井传送来的数据，之后再将其传送到输出设备
○输入进程和输出进程：

○输入进程（预输入进程）用于模拟脱机输入时的外围控制机，将用户要求的数据从输入设备传送到输入缓冲区，再存放到输入

○当CPU须输入数据时，直接从输入读入内存

○输出进程（缓输出进程）用于模拟脱机输出时的外围控制机，把用户要求输入的数据从内存传送（并存放）到输出，待输出设备空闲时，再将输出中的数据经输出缓冲区输出至输出设备

## ○井管理程序：

○用于控制作业与磁盘之间信息的交换

○当作业执行过程中向某台设备发出启动输入或输出操作请求时，由OS调用管理程序，由该程序控制从输入读取信息或将信息输出至输出

![](images/p05_c821f0db1bc549f6524176554981b0aefec5e585ecf7e80d2aa57a196da6a13a.jpg)

## ③磁盘初始化

○低级格式化：划分扇区

O分区：划分C盘、D盘等类似的分区，每个分区由一个或多个柱面组成，每个分区的起始扇区和大小都记录在磁盘主引导记录的分区表中

○高级格式化：将初始的文件系统数据结构存储在磁盘上，即设置一个引导块、空闲存储管理、根目录和一个空文件系统，同时在分区表中标记该分区所使用的文件系统

④磁盘的访问时间

○寻道时间 $T_{8}$ :

○把磁头移动到指定磁道上所经历的时间

○一般取启动磁头臂的时间s+跨越n条磁道的时间m\*n，即 $T_{s}=s+mn$

○平均旋转延迟时间Tr:

○某扇区移动到磁头下面所经历的时间

○一般取磁盘转半圈所需要的时间，若磁盘转速为r转每秒，则取 $T_{r}=\frac{1}{2r}$

○传输时间：

○从磁盘读出数据或向磁盘写入数据所经历的时间

○一般取(读写数据量占整个磁道的比例)\*磁盘转一圈的时间，设要读写b字节，磁盘转速为r转每秒，一个磁道共N字节，则为 $T_{t}=\frac{b}{rN}$

⑤减少磁盘延迟时间的方法

![](images/p05_2ff275072a3dc737975114d82584d5053ee6701cea5322ade7f23640b4096b1d.jpg)  
连续编号

![](images/p05_af6f51bea97841bf1ab0bf1c596ca39fe02c63b9fb92753424386cb7010d5031.jpg)  
交替编号

○磁盘是连续自转的设备，读入一个扇区以后需要经过短暂的处理才能开始读下一个扇区

○可以对一个盘面的扇区进行交替编号，这样可以减少读入多个连续块时所用时间

## 2. 磁盘调度算法

①FCFS调度算法

如磁盘请求队列中请求顺序为55,58,39,18,90,160,150,38,184,磁头初始位置100，采用FCFS算法磁头运动过程如下

![](images/p05_75f45bf71d1f0dc27cdcbaf94279a7df91dfd6ebbe33dc9589d5a64c9d372442.jpg)

○FCFS调度算法是最简单的磁盘调度算法

○它根据进程请求访问磁盘的先后次序进行调度

○此算法的优点是公平、简单，且每个进程的请求都能依次得到处理，不会出现某一进程的请求长期得不到满足的情况

○此算法由于未对寻道进行优化，平均寻道时间可能较长

## BOK408-操作系统知识点速查手册

## ②SSTF调度算法

如磁盘请求队列中请求顺序为55,58,39,18,90,160,150,38,184,磁头初始位置100，采用SSTF算法磁头运动过程如下

![](images/p05_a69a8642ee3cb34ba052ab95d5401aeefefcaea444345eb13fc7b9e762db3bcd.jpg)

磁头共移动 $(10 + 32 + 3 + 16 + 1 + 20 + 132 + 10 + 24) = 248$ 个磁道平均寻道长度 $= 248 / 9 = 27.5$

OSSTF调度算法要求访问的磁道与当前磁头所在的磁道离最近，以使每次的寻道时间最短

○这种算法不能保证平均寻道时间最短

○可能造成饥饿：

如磁盘请求队列中请求顺序为55,58,39,18,90,160,150,38,184,磁头初始位置100，采用SSTF算法磁头运动过程如下

![](images/p05_50f16220253bbfad358bab6999ecc64e3e529c229f71b739943038ddf5479681.jpg)

饥饿现象：假设此时一直有18附近的磁道访问申请，那距离远的磁道请求将一直得不到满足（如请求顺序中不断加入17,19,17,19……）

③SCAN调度算法（电梯调度算法）

如磁盘请求队列中请求顺序为55,58,39,18,90,160,150,38,184,磁头初始位置100，采用SCAN算法磁头运动过程如下

![](images/p05_83df906dc696dacdabb09fc146c1e828e1fdce1a4b7dd4567886e76318afd7eb.jpg)

○在SSTF的基础上规定磁头移动方向，只有碰到最内外侧端点才允许反向移动，来防止产生饥饿

OLOOK调度：磁头移动到最远端的请求就可以返回，不需要到达磁盘端点

④CSCAN调度算法

如磁盘请求队列中请求顺序为55,58,39,18,90,160,150,38,184,磁头初始位置100，采用SCAN算法磁头运动过程如下

![](images/p05_33771bb7f52f39ef485e00c5636cd4024dab15677d9287831cb61cb92f184905.jpg)  
○在SCAN算法的基础上，规定磁头只能单向移动，返回的时候直接返回起始端不服务任何请求

OC-LOOK调度：磁头移动到最远端的请求就可以返回，不需要到达磁盘端点

## 3. 提高磁盘IO速度的途径

## ①提前读

○在如果采用顺序访问方式对文件进行访问，则可以预知下一次要读的盘块，此时可采取预先读的方式，即在读当前块的同时要求将下一个盘块（提前读的盘块）中的数据也读入缓冲区

○当下一次要读该盘块中的数据时，由于其已被提前读入缓冲区，因而此时可直接从缓冲区中取得下一个盘块的数据，而无须再去启动磁盘I/O，从而大大减少了读数据的时间，有效地提高了磁盘I/O的速度

## ②延迟写

○延迟写是指缓冲区A中的数据本应立即写回磁盘，但考虑到该缓冲区中的数据可能会在不久之后再次被本进程或其他进程访问（共享资源），因而并不会立即将该缓冲区A中的数据写回磁盘，而是会将它挂在空闲缓冲区队列的末尾

随着空闲缓冲区的使用，缓冲区也会缓缓往前移动，直至移到空闲缓冲队列之首，当再有进程申请到该缓冲区时，就将该缓冲区中的数据写回磁盘，同时把该缓冲区作为空闲缓冲区分配出去

○只要该缓冲区仍在队列中，任何访问该缓冲区中的数据的进程就都可以直接读出其中的数据而不必访问磁盘

## ③优化物理块的分布

○在采用链接组织方式和索引组织方式时，可以将一个文件分散存储在磁盘的任意位置，但如果过于分散，则会增加磁头的移动距离，所以如果将多个数据块安排在属于同一条磁道的盘块上，则显然会由于消除了磁头在磁道间的移动而大大提高对这些盘块的访问速度

## 4. 固态硬盘SSD

## ①特点

○基于闪存（Flash Memory）

○随机访问速度快

○能耗低，抗震性强，安全性高，易磨损

②结构

![](images/p05_c6ff14c6b43ce36c2e5571c46637028781b2bb85bf5b4691fbf3262fac713060.jpg)

○一个闪存由B块组成，每块由P页组成

○数据以页为单位读写

○只有在一页所属的块整个被擦除后，才能写这一页。一旦一个块被擦除，块中的每个页都可以直接再写一次

○随机写很慢，首先因为擦除块比较慢，其次因为如果试图修改一个包含已有数据的页P，那么这个块中所有含有有用数据的页都必须被复制到一个新块中才能进行对页P的写操作

○某个块进行了约10万次重复写之后就会磨损，不能再使用

---

<!-- 分块 06: p333-444 -->

![](images/p06_7f84e24d16ec71c3c78e0f4347e18b338a970b5f6ab0aa4a401c20ca1edfe6c7.jpg)

# BOK408-操作系统知识点速查手册

编写

bilibili: @Beokayy\_

参考文献

计算机操作系统-汤小丹

操作系统-罗宇 文艳军

BOK408-操作系统知识点速查手册
1 操作系统概述
1.1 操作系统的基本概念
1.2 操作系统的发展历程
1.3 操作系统的运行环境
1.4 操作系统的结构
1.5 操作系统引导
1.6 虚拟机
2 进程与线程
2.1 进程
2.2 线程
2.3 处理机调度
2.4 同步与互斥
2.5 经典同步问题
2.6 死锁
3 内存管理
3.1 程序的装入与链接
3.2 内存的分配
3.3 虚拟存储器
4 文件管理
4.1 文件系统基础
4.2 文件目录
4.3 文件系统
5 输入/输出管理
5.1 I/O管理概述
5.2 设备驱动程序
5.3 设备独立性软件
5.4 用户层的I/O软件
5.5 磁盘与固态硬盘

BOK408-操作系统知识点速查手册
1 操作系统概述 3
1.1 操作系统的基本概念 3
1.2 操作系统的发展历程 5
1.3 操作系统的运行环境 8
1.4 操作系统的结构 11
1.5 操作系统引导 14
1.6 虚拟机 14
2 进程与线程 15
2.1 进程 15
2.2 线程 25
2.3 处理机调度 28
2.4 同步与互斥 36
2.5 经典同步问题 42
2.6 死锁 45
3 内存管理 49
3.1 程序的装入与链接 49
3.2 内存的分配 50
3.3 虚拟存储器 61
4 文件管理 69
4.1 文件系统基础 69
4.2 文件目录 76
4.3 文件系统 80
5 输入/输出管理 85
5.1 I/O管理概述 85
5.2 设备驱动程序 95
5.3 设备独立性软件 97
5.4 用户层的I/O软件 103
5.5 磁盘与固态硬盘 106

## 1 操作系统概述

## 1.1 操作系统的基本概念

## 1. 操作系统的概念

$\bigcirc$ 操作系统（Operating System）是一组能有效的组织和管理计算机硬件和软件资源，合理调度作业，并方便用户使用的程序的集合

## 2. 操作系统的作用

○OS作为用户与计算机硬件系统之间的接口：

![](images/p06_43ffe324d3aef242e82bd1a4e7adc892e66de46557714bed217b9ba6d5c55328.jpg)

○OS处于用户与计算机硬件系统之间，用户通过OS来使用计算机硬件系统

○用户在OS的帮助下能方便快捷可靠地操纵计算机硬件和运行自己的程序

○用户可以通过三种方式与OS交互并获得服务，即通过命令方式、系统调用方式和图形/窗口方式○OS作为计算机系统资源的管理者：

○一个计算机系统中有四类资源：处理机、存储器、I/O设备和信息（数据和程序），OS的主要功能就是对这四类资源进行有效地管理：

○处理机管理：负责处理机的分配与控制

○存储器管理：负责内存的分配与回收

$\bigcirc I / O$ 设备管理：负责设备的分配回收与操纵

○文件管理：负责文件的存取、共享和保护等

○OS必须对共享资源的使用请求进行授权，以协调诸多用户对共享资源的使用

○OS实现了对计算机资源的抽象：

○对于完全无软件的计算机系统（裸机），由于仅仅向用户提供了硬件接口（物理接口），用户必须对物理接口的

![](images/p06_8204d5155f7307c784acf26789dae42f048f034ca536226eacd04f88bda83e20.jpg)

实现细节有充分了解，这使该物理机器难以被用户方便地使用，为了方便用户使用IO设备，人们在裸机上覆盖了一层IO设备管理软件（IO软件），隐藏了IO设备操作的细节，并可向上将IO设备抽象为一组数据结构以及一组IO操作命令，如read/write命令，用户就可以利用这些数据结构或操作命令来进行数据输入或输出，无需关心IO具体实现细节

○同理，为了方便用户使用文件系统，可在IO软件之上在覆盖一层用于管理文件的软件，来实现对文件操作的细节，并且向上层提供一组对文件存取操作的数据结构和命令

\- 进一步可以在文件管理软件之上在覆盖一层面向用户的窗口软件，那么用户便可以在窗口环境下方便的使用计算机

## 3. 操作系统的基本特征

## ①并发（concurrence）

○并行：两个或多个事件在同一时刻发生；并发：两个或多个事件在同一时间间隔内发生○单处理机系统中，任一时刻仅能有一道程序执行，微观上这些程序只能分时交替执行，但宏观来看这些程序在同一时间间隔内执行，具有并发的特点

○多个进程之间可以并发执行和交换信息，并发是OS运行的基础

## ②共享 (sharing)

○指系统中的资源可供内存中多个并发执行的进程共同使用，这里既限定了时间（进程在内存中时），又限定了地点（内存）

○因为系统资源有限，就会造成对共享资源的争夺，所以OS必须对共享资源进行妥善管理

○实现资源共享的主要方式：

○互斥共享方式：

○系统中某些资源（打印机等），虽然可以提供给多个进程使用，但应规定在一段时间内只允许一个进程访问该资源，所以在系统中应建立一种机制，保证多个进程对此类资源进行互斥访问

○如进程A要访问某资源，先提出请求，若资源空闲，系统将其分配给进程A，若再有其他进程也要访问该资源，只要A未用完，其他进程就必须等待

○同时共享方式：

○另一类资源允许多个进程“同时”对它们进行访问，这里说的“同时”在单处理机环境下是宏观上的，微观上这些进程对资源的访问是交替进行的，如磁盘设备

○并发和共享是多用户（多任务）OS的两个最基本的特征，它们互为对方存在的条件：

☐资源共享是以进程的并发执行为条件的，若系统不允许并发执行，也就不存在资源共享问题○若系统不能有效管理资源共享，协调好各进程对共享资源的访问，就会影响各进程间并发执行的程度，甚至会使其无法并发执行

## ③虚拟 (virtual)

○把通过某种技术将一个物理实体变为若干个逻辑上的对应物的功能，称为“虚拟”

○虚拟处理机技术：

○为每个程序建立至少一个进程，使多道程序并发执行

虽然系统中只有一台处理机，但是宏观上能同时为多个用户服务，每个终端用户都认为有一个处理机在专门为他服务

## ○虚拟设备技术：

○将一台物理上的IO设备虚拟为多台逻辑上的IO设备，并允许每个用户占用一台逻辑上的IO设备○这样便可使原来仅允许在一段时间内由一个用户访问的设备（即临界资源），变为允许多个用户“同时”访问的共享设备

## ④异步(asynchronism)

○多道程序设计下，程序可以并发运行，在单处理机环境下，系统中只有一台处理机，每次只允许一个进程执行，其余进程只能等待，并且IO设备等资源也是有限的，由于资源等因素的限制，进程的执行通常会以走走停停的方式运行

○进程的异步性：对于内存中的每个进程，什么时候能获得处理机并运行，何时又因提出某种资源请求而暂停，以及进程以怎样的速度向前推进，每道程序总共需要多少时间才能完成等，都是不可预知的

○OS中若配置完善的进程同步机制，且运行环境相同，则作业即便经过多次运行，也能获得完全相同的结果，因此异步运行方式是被允许的，而且是OS的一个重要特征

## 1.2 操作系统的发展历程

## 1. 未配置OS的计算机系统

①人工操作方式

○早期的操作方式是由用户将事先已穿孔的纸带（或卡片），装入纸带输入机（或卡片输入机），再启动它们以将纸带（或卡片）上的程序和数据输入计算机，然后启动计算机运行，仅当程序运行完毕并取走计算结果后，才允许下一个用户上机

○缺点：

○用户独占全机：即一台计算机的全部资源由上机用户独占

○CPU等待人工操作：当用户进行装带（卡）、卸带（卡）等人工操作时，CPU及内存等资源是空闲的
○虽然CPU的速度在迅速提高，但I/O设备的速度却提高缓慢，这使得CPU与I/O设备之间速度不匹配的矛盾更加突出
②脱机IO方式

![](images/p06_41d219962d9ce05a2c9c5ab2d557b3b03201577d52fd807cd2fb15a5ed221124.jpg)

![](images/p06_d7b2de73ff3d214484d6a3fc20c477bb34826342ca4896168b32872e4526b803.jpg)

![](images/p06_968d16b4cb76068e82ead29cd99c6aa3d361afff49e2f8c78fe5742e7b53071a.jpg)

○为了解决人机矛盾以及CPU与I/O设备之间速度不匹配的矛盾，出现了脱机I/O技术：

事先将装有用户程序和数据的纸带装入纸带输入机，在一台外围机的控制下，把纸上的程序和数据输入磁带

○当CPU需要这些程序和数据时，再从磁带上把它们高速地调入内存

○类似地，当CPU需要输出时，可先由CPU把数据直接从内存高速地送到磁带上，然后在另一台外围机的控制下，将磁带上的结果通过相应的输出设备输出

○由于程序和数据的输入和输出都是在外围机的控制下完成的，故称其为脱机I/O方式

○减少了CPU的空闲时间：装带、卸带以及将数据从低速I/O设备送到高速磁带上（或反之）的操作，都是在脱机情况下由外围机完成的，并不占用主机时间，因此有效减少了CPU的空闲时间

○提高了I/O速度：当CPU在运行中需要输入数据时，系统是直接从高速磁带上将数据输入内存的，这极大地提高了I/O速度，进一步减少了CPU的空闲时间

## 2. 单道批处理系统

![](images/p06_09b3b241d6f5099bc7c148e2ee17d2673a00e104d91e3fd77b0a8e426a227a20.jpg)

![](images/p06_66d361260d5758e90401a17db6e6ee2481571076781cd9ee564794a2f6dc4b74.jpg)

○监督程序首先将磁带上第一个作业装入内存，并将运行控制权交给该作业，作业处理完后，控制权返回监督程序，随后监督程序从磁带中调入第二个作业到内存中，通过这种方式，计算机系统能自动、依次地处理各个作业

○内存中始终只保持一道作业，因此称为单道批处理

○缺点：当程序发出I/O请求后，CPU便会处于等待状态，必须在该程序I/O完成后才能继续运行

## 3. 多道批处理系统

![](images/p06_454d9c1a33f2d81cfc90063eb299e1f78cc287145e023c0521f8f6105b84261a.jpg)  
○用户提交的作业首先被存储在外存，形成后备队列，作业调度程序会根据特定算法从后备队列中选择若干作业调入内存，这些作业将在内存中共享CPU和其他资源

○优点：

○资源利用率高：引入多道程序机制能使多道程序交替运行，以保证CPU一直处于忙碌状态，在内存中装入多道程序、不仅可以提高内存的利用率，还可以提高I/O设备的利用率

○系统吞吐量大：引入多道程序机制能提高系统吞吐量的主要原因可归结为两点：第一，CPU和其他资源保持“忙碌”状态；第二，仅当作业完成时或运行不下去时才进行切换，系统开销小

○平均周转时间长：由于作业要排队并依次进行处理，因而作业的周转时间较长，通常需要几个小时甚至几天

○无交互能力：用户一旦把作业提交给系统，那么直至作业完成，用户都不能与自己的作业进行交互，这对用户修改和调试程序是极不方便的

## 4. 分时系统

○将CPU的运行时间分为短时间片，按时间片轮流分配给各个作业使用，如果某个作业在分得的时间片内无法完成，则需要等待下一个时间片再继续运行

○分时系统支持人机交互，而多道批处理系统不需要人工干预

○特征：

○多路性：指系统允许将多台终端同时联接到一台主机上，并按分时原则为每个用户服务，多路性允许多个用户共享一台计算机，这显著地提高了资源利用率，降低了成本

○独立性：系统为每个用户提供独立的操作环境。各用户在各自终端上操作，互不干扰，仿佛独占主机

○及时性：指用户的请求能在很短的时间内获得响应，这一时间间隔是根据人们所能接受的等待时间确定的，通常仅为1\~3s

○交互性：指用户可以通过终端与系统进行人机对话

## 5. 实时系统

○分时系统能及时响应外部事件的请求，在规定的时间内完成对该事件的处理，并控制所有的实时任务协调运行

○常用于航空控制系统、工业控制系统、医疗设备等

○硬实时系统HRT:

○系统必须严格满足任务对截止时间的要求，否则可能会出现严重后果

○如飞行器的飞行自动控制系统

○软实时系统SRT:

○偶尔错过了任务截止时间不会引发严重问题

○如订票系统

## 6. 网络操作系统

○网络操作系统是在计算机网络环境下对网络资源进行管理和控制，实现数据通信及对网络资源的共享，为用户提供网络资源接口的一组软件和规程的集合

○特征:

\- 硬件独立性：系统可以运行于各种硬件平台之上，例如，可以运行于Intel 80x86系统，也可以运行于面向精简指令集计算机（reduced instruction set computing，RISC）的系统，如DEC Alpha、MIPS R4000等

○接口一致性：系统为网络中的共享资源提供一致性的接口，即针对同一性质的资源，采用统一的访问方式和接口

○资源透明性：系统能对网络中的资源进行统一管理，能够根据用户的要求对资源进行自动选择和分配

○系统可靠性：系统利用资源在地理上分散的优点，通过统一的管理、分配和调度手段，确保了整个网络的安全可靠，如果一个节点和通信链路出现故障，则可屏蔽该节点或重新定义新的通信链路，以保证网络的正常运行

○执行并行性：系统不仅实现了在每个节点计算机中各道进程的并发执行，而且实现了网络中多个节点计算机上进程的并行执行

○网络OS应具有的基本功能：

○连接的建立与拆除

○报文的分解与组装

○传输控制

○流量控制

○差错的检测与纠正

## 7. 分布式操作系统

○被设计用于管理一组通过网络连接的多个独立计算机，使它们对用户来说像一台单一的、统一的计算机

○分布式系统中的每个节点都是一台独立的计算机，并配置有完整的外部设备

○分布式系统中节点的耦合程度更低，地理分布区域更加广阔

○分布式系统中的每个节点均可以运行不同的OS，每个节点均拥有自己的文件系统，除了本节点的管理外，还有其他多个机构会对其实施管理

○特征：

○分布性：

○从位置和地域范围来看，它们是分散的和广阔的，即地理位置的分布性

○从系统的功能来看，功能分散在系统的各个节点计算机上，即功能的分布性

○从系统的资源来看，资源也分散配置在各节点计算机上，即资源的分布性

○从系统的控制来看，在一般的分布式系统中，计算机没有主从之分，即控制的分布性

○透明性：分布式系统的系统资源被所有计算机共享。每台计算机的用户不仅可以使用本机的资源，还可以使用分布式系统中其他计算机的资源，包括CPU、文件、打印机等

○同一性：分布式系统中的若干台计算机可以通过互相协作来完成同一任务，或者说一个程序可以分布在几台计算机上并行地运行

○全局性：系统具备一个全局性的进程通信机制，系统中的任意两台计算机都可以通过该机制实现信息交换

## 1.3 操作系统的运行环境

## 1. 处理机的双重工作模式

![](images/p06_116e104cf9bcad3d5e311d739caf4c6f68cf7240a578c50efe912c145d6b539c.jpg)

①用户态和内核态

○用户态（目态）：模式位=1

○CPU在用户态可以访问内存的用户空间

○内核态（管态）：模式位=0

○CPU只有在内核态可以访问内存的内核空间（其实就是OS内核）

## ②特权指令和非特权指令

○特权指令：

○将可能引起损害的机器指令当作特权指令（privileged Instruction），硬件只有在内核态下才允许执行特权指令

○特权指令是在内核态下运行的指令，它对内存空间的访问范围基本不受限制

○它不仅能访问用户空间，还能访问系统空间，如执行启动外部设备、设置系统时钟时间、关中断、切换执行状态等操作

○切换到用户态的指令也是特权指令

## ○非特权指令：

○指在用户态下运行的指令，对内存的访问范围也局限于用户空间

○应用程序所使用的都是非特权指令，只完成一般性的操作和任务，不能对系统中的硬件和软件进行直接访问

○如果在应用程序中使用了特权指令，则硬件并不会执行该指令，而是会认为该指令非法，并发出权限出错信号，OS在捕获到这个信号后，将会转入相应的错误处理程序，以停止该应用程序的运行，并重新进行程序调度

## 2. 操作系统内核

## ①支撑功能

## ○中断处理：

○中断处理是内核最基本的功能，是整个OS赖以活动的基础，OS许多重要的活动，如各种类型的系统调用、键盘命令的输入、进程调度、设备驱动等，都依赖于中断

○通常为减少处理机中断的时间，提高程序执行的并发性，内核在对中断进行“有限处理”后便会转入相关的进程，由这些进程继续完成后续的处理工作

## ○时钟管理：

○时钟管理是内核的一项基本功能，在OS中的许多活动都需要得到其支撑，如在时间片轮转调度中，每当时间片用完时会由时钟管理产生一个中断信号，促使调度程序重新进行调度

○同样，在实时系统中的截止时间控制、批处理系统中最长运行时间的控制等，也无不依赖于时钟管理功能
○原语操作：

○所谓原语就是由若干条指令组成的，用于完成一定功能的一个过程

○原语是原子操作，所谓原子操作，是指一个操作中的所有动作要么全做、要么全不做，即原子操作是一个不可分割的基本单位，原语在执行过程中不允许被中断

○原子操作在内核态下执行，常驻内存

○在内核中可能有许多原语，如对链表进行操作的原语、实现进程同步的原语等

## ②资源管理功能

○进程管理：在进程管理中，因为各个功能模块的运行频率较高（如进程的调度与分派、创建与撤销等），或因它们被多种原语操作所需要（如常用的进程通信原语操作等），通常将它们放在内核中，以提高OS的性能

○存储器管理：存储器管理软件的运行频率也比较高，如用于实现将用户空间的逻辑地址变换为内存空间的物理地址的地址变换机构，用于内存分配与回收的模块等，通常都放在内核中，以保证存储器管理具有较高的运行速度

O设备管理：由于设备管理与硬件（设备）紧密相关，因此其中很大部分也都设置在内核中，如各类设备的驱动程序、用于缓和CPU与I/O设备速度不匹配矛盾的缓冲管理模块、用于实现设备分配与设备独立性功能的模块等

## 3. 系统调用

![](images/p06_83143f0ae40fec881f8075bb5305943928a0dd77a33144f9f8483ec7c6917b3e.jpg)

![](images/p06_5e20b4f40b1cddf045a0c6071be320328d56b221a31425354d798e72a6ce31b5.jpg)

![](images/p06_97e8b6e332d686cefe9d41fc55339e49f649d7147bf3b99dab01a989a915dd7e.jpg)  
○系统调用（system call）形如一组打包好的库函数，这些函数的功能需要由OS内核来实现

○系统调用提供了用户程序和OS内核之间的接口，应用程序通过系统调用来获得OS的服务

○误区注意：

○“自陷/陷入”并不是指一条指令，让CPU陷入到内核态的是软中断指令/陷阱指令/trap指令（这些指令有不同的名字，但都是一个效果），而CPU陷入到内核态的这个动作属于自陷/陷入，它是一种现象

○自陷/陷入这种异常指的是主动设置一起异常事件，让CPU进入异常处理正好符合系统调用的思路，只有CPU进入内核态，才能执行OS的代码，应用才能请求OS的服务

○用户态->内核态：（本质都是引发中断）

○用户程序发起系统调用

○发生中断，必须陷入内核态由OS内核处理中断

○发生异常，必须陷入内核态由OS内核处理中断

○用户程序试图执行特权指令

○内核态->用户态：

○设置程序状态字寄存器PSW中的CPU模式位，将其置1

## 1.4 操作系统的结构

## 1. 模块化结构

![](images/p06_f4fea8958024454549fcc332d0417192d680e059e34970582ee97a8c1c3f6a46.jpg)

○将OS按照功能划分成模块，每个模块具有某方面的管理功能，各个模块之间可以通过接口交互

○衡量模块独立性的标准：

○内聚性：

○模块内各组成部分间的联系密切程度

○内聚性越高，模块独立性越好

○耦合度：

○模块间相互联系和影响的程度

○耦合度越低，模块独立性越好

## ○优势：

○提高OS设计正确性、可理解性和可维护性

○增强OS可适应性

○加速OS的开发过程

○劣势：

○设计OS时，对各模块间接口的规定，很难满足划分完成后模块对接口的实际需求

○OS设计阶段，设计者必须做出一系列决策，每个决定必须建立在上一个决定基础上

○模块化结构的设计中，各模块齐头并进，无法寻找可靠决定顺序

## 2. 分层式结构

○将操作系统分为若干层，每层只能调用它的低层的功能和服务

![](images/p06_4bd095dd73bcece574ebcceada4b8605673bbc8b1bf1d714b9e7a109df0e3766.jpg)

○优点：便于系统调试，易于扩充和维护

○缺点：合理定义各层比较困难，不够灵活，效率较差

## 3. 微内核结构

## ①微内核的基本概念

足够小的内核：

○微内核并不是一个完整的OS，而只是OS中最基本的部分

○它通常包含：

○用于处理与硬件紧密相关的部分

○一些最基本的功能

客户和服务器之间的通信

○基于客户/服务器模式：

![](images/p06_b0eda25628409fe2f47c76f173c0738b51e2ef3ec9b863ea2f7e7c54886a9943.jpg)

○将OS中最基本的部分放入内核中，而把OS的绝大部分功能都放在微内核外面的一组服务器（进程）中实现，它们运行在用户态

○服务器和客户之间借助微内核提供的消息传递机制来实现信息交互

○采用策略与机制分离原则：

○机制：实现某一功能的具体执行机构；策略：是指在机制的基础上，借助于某些参数和算法来实现该功能的优化或达到不同的功能目标

○在微内核OS中，通常将机制放在OS的微内核中

○采用面向对象技术：

○可基于面向对象技术中的“抽象”和“隐蔽”原则来控制系统的复杂性，再进一步利用“对象”“封装”“继承”等概念来确保OS的“正确性”“可靠性”“易修改性”“易扩展性”等，并提高OS的设计速度

## ②微内核的基本功能

○进程（线程）管理

○低级存储器管理

○中断和陷入处理

③微内核的优点

○提高了系统可扩展性：由于微内核OS的许多功能是由相对独立的服务器软件来实现的，当开发了新的硬件和软件时，微内核OS只须在相应的服务器中增加新的功能，或再增加一个专门的服务器即可

○增强了系统的可靠性：

○微内核是经过精心设计和严格测试的，这容易保证其正确性

○微内核提供了规范而精简的应用程序接口（application programming interface，API），这为在微内核外部编写高质量的程序创造了条件

○由于所有服务器都运行在用户态，服务器与服务器之间采用的是消息传递通信机制，因此，某个服务器出现错误不会影响微内核，也不会影响其他服务器

## ○增强了系统的可移植性：

○在微内核结构的OS中，所有与特定CPU和I/O设备有关的代码，均放在微内核和微内核下面的硬件隐藏层中，而OS的其他绝大部分组件（各种服务器）均与硬件平台无关，因而，把OS从一个计算机硬件平台移植到另一个计算机硬件平台上所须做的修改是比较小的

○提供了对分布式系统的支持：

○在微内核OS中，由于客户和服务器之间、服务器和服务器之间的通信，均采用消息传递通信机制实现，微内核OS能很好地支持分布式系统和网络系统

○融入了面向对象技术：

○在设计微内核OS时，采用了面向对象技术，其中的“封装”“继承”“对象类”和“多态性”，以及在对象之间采用消息传递机制等，都十分有利于提高系统的“正确性”“可靠性”“易修改性”“易扩展性”等，而且还能显著减少开发系统的开销

## ④微内核的存在的问题

○运行效率低

![](images/p06_930cf38ee0a4daaed89e60c4624a502ec64637d99037f91c2c20c663068a4292.jpg)  
在传统OS的上下文切换

![](images/p06_980e04ba182d3d4f8527063c9d9ab1c0db787e56e40ec3744596c5d71d14e0f4.jpg)  
在微内核的OS中的上下文切换

## 4. 外核结构

![](images/p06_9288cb2a281c2427ae1af3af8411215e8ea02b159b62cf053e76de59529c98fc.jpg)

○系统通过对资源进行合理划分，将部分物理资源分配给各个用户，以实现资源的并行使用与隔离管理

○外核的设计目标在于，使应用程序能够直接向系统请求特定的物理资源，如一段确定的物理内存空间或某个特定的磁盘块

○系统本身仅负责确保所请求的资源当前处于空闲状态，在此基础上，应用程序被允许直接访问并操作该资源，从而减少系统调用开销，提升资源使用效率

○外核的理念是最小化内核，将尽可能多的管理和控制权转移到应用程序，使应用程序可以直接和硬件交互

○外核OS中有一个非常小的内核负责保护系统资源，硬件资源的管理职责委托给应用程序

○尽管应用程序可以直接访问硬件，外核仍然负责确保系统安全性和稳定性，通过一些安全策略保护硬件资源不被滥用

## 1.5 操作系统引导

○计算机启动时，首先进行电源自检，确保所有硬件设备正常并准备就绪

○计算机主板ROM区BIOS程序被激活，负责初始化硬件，进一步自检

○BIOS读取硬盘0号扇区的主引导记录MBR，MBR包括磁盘引导程序和分区表信息

○从分区表可得知操作系统所在系统分区位置，系统分区的0号扇区存放分区引导记录PBR，调入该扇区内的操作引导程序进入主存，得知OS内核位置并将其加载入主存

○操作系统内核被加载到内存，开始执行初始化程序

## 1.6 虚拟机

![](images/p06_91c7a66f8f7341262c375167a632ba4c69d2f3fd434053b449d5ec301d941f9d.jpg)  
第一类虚拟机

![](images/p06_1deda0d5888671f6be92fb1a20d3930b3f595ffab994091aba5327fb7d61959b.jpg)  
第二类虚拟机

## 1. 虚拟机的基本概念

○利用虚拟化技术，把一台物理机器虚拟成多台虚拟机器，通过隐藏底层硬件特性，为用户提供抽象统一模拟的计算环境

○是一种软件实现，通过引入一个虚拟化层VMM，在一台物理机上模拟出了一个或多个虚拟机，每个虚拟机都拥有自己的虚拟硬件和独立的运行环境

○虚拟化技术可分为：

○具有裸金属架构的虚拟化技术（1型管理程序）

○具有寄居架构的虚拟化技术（2型管理程序）

## 2. 第一类虚拟机管理程序

○1型VMM就是一个OS，它是唯一一个运行在内核态的程序

○客户OS（虚拟机上的OS）以为自己运行在内核态，这种内核态叫虚拟化内核态，介于真正内核态和用户态之间

○虚拟机上的用户程序运行在用户态，这种用户态被称为虚拟化用户态，它基本上就是用户态

○当我们说xx运行在内核态和用户态之间时，意味着xx在逻辑上执行某些内核级的操作（如管理虚拟内存、进程调度等），但实际上它们通过另一层（VMM）来间接管理硬件资源，没有直接访问硬件的权限，这种设置允许这些程序表现得好像它们在执行内核态操作，但实际上它们的所有特权请求都必须通过更高级别的控制层进行处理和批准

## 3. 第二类虚拟机管理程序

○2型虚拟机管理程序是依赖于操作系统分配和调度资源的程序，很像一个普通的进程

○常用的VMware Workstation、Parallel desktop是2型虚拟机管理程序

○运行在两类虚拟机管理程序上的操作系统叫做客户操作系统，运行在底层硬件上的操作系统叫做宿主操作系统

## 2 进程与线程

## 2.1 进程

## 1. 进程的基本概念

①进程的定义

○进程是程序的一次执行

○进程是一个程序及其数据在处理机上顺序执行时所发生的活动

○进程是程序的执行过程，是系统进行资源分配和调度的一个独立单位

②进程的特征

○动态性：

○进程的实质是程序的执行过程，动态性就是进程最基本的特征

○进程由创建而产生，由调度而执行，由撤销而消亡

○进程有一定的生命期，而程序则只是一组有序指令的集合，并存放于某种介质上，其本身并不具有活动的含义，因而是静态的

## ○并发性：

○指多个进程共存于内存中，且能在一段时间内同时执行

○并发性是进程的另一个重要特征，引入进程也正是为了使进程能和其他进程并发执行，而程序（未建立PCB）是不能参与并发执行的

## ○独立性：

○指进程是一个能够独立运行、独立获得资源、独立接受调度的基本单位

○凡未建立PCB的程序都不能作为一个独立的单位参与并发执行

○异步性:

○指进程是按异步方式运行的，即按各自独立的、不可预知的速度向前推进，正是这一特征才导致传统意义上的程序若参与并发执行，则会使其结果不可再现

○为了使进程在并发执行时虽具有异步性，但仍能保证进程并发执行的结果是可再现的，在OS中引入了进程的概念，并且配置了相应的进程同步机制

## 2. 进程的内存映像（基于虚拟化技术）

![](images/p06_18af95b793c6b9d31148a3ad2f434992d19cdca796027c1647de916293e9cc35.jpg)  
内存中的一个进程

○虚拟化技术为每个进程创建巨大的、私有的虚拟内存（virtualmemory）的假象，这种地址空间（addressspace）的抽象让每个程序好像拥有自己的内存，而实际上操作系统秘密地让多个地址空间复用物理内存（或者磁盘），程序调入内存运行时，就构成了进程的内存映像

○一个进程的内存映像一般有几个要素：

○操作系统内核区：将操作系统内核映射到这个区域，这个区域里的内容对进程不可见，对于虚拟存储系统中每个进程，它都以为整个系统中只有它自己和OS内核

○用户栈：

○存储局部变量

○用来实现函数调用

○从用户空间的最大地址向低地址方向增长

○共享库的存储映射区：

○将共享库（如动态链接库DLL）映射到进程的虚拟空间部分，使多个进程能共享同一个物理内存副本的库，节省了内存资源

○映射区域允许进程执行库中的代码，并访问库中的数据，就像这些代码和数据是进程自己的一部分一样
○堆：

○用来存放动态分配的变量

○通过调用malloc函数动态地向高地址分配空间

○读/写数据段：即程序运行时加工处理的对象，包括全局变量和静态变量

○只读代码段：即程序的二进制代码，代码段是只读的，可被多个进程共享

![](images/p06_070af6a6eb8b1b6db11570837232d16a3cb459ba4102cbe28e930341021a69b9.jpg)

![](images/p06_328150cec4f8d7828035c8a7d33f2ca8df1ac21f2ddf2126ee0435c5c4bcf664.jpg)  
用户进程的内存映像

## 3. 进程的状态与转换

## ①进程的3种基本状态

○航绪态：有资源缺CPU

○进程已经准备好执行，已经分配到除了CPU的所有必要资源，只要获得CPU就可以立即执行

○若有多个就绪态进程，通常会将其排成队列，称就绪队列

○执行态：有资源有CPU

○进程获得CPU后便处于执行态

○对任何一个时刻而言，在单处理机系统中，只有一个进程处于执行状态，在多处理机系统中，可能有多个进程处于执行状态

○阻塞态：无资源有CPU，释放GPU

○正在执行的进程由于发生某事件（如Io请求、申请缓冲区失败等）暂时无法执行，即进程的执行受到了阻塞

这时引发系统调度，OS把处理机分配给另一个就绪进程，让受阻进程处于暂停状态，这种暂停状态称为阻塞状

态，处于阻塞状态的进程排成队列，叫阻塞队列

②进程的3种基本状态间的转换

![](images/p06_669965190b2c95abcf13d2e8cd67183f30404f92c5bcb23ceae831f5789a4208.jpg)

## ③创建状态和终止状态

![](images/p06_de3a864822c0b09dbf3abdad6f1efa781b9a6a7455c740a768dd9fca69243501.jpg)

○创建状态：若进程所必需的资源尚不能得到满足（如内存不足），创建工作尚未完成，此时称为创建状态

○由进程申请一个空白PCB，并且向PCB中填写用于控制和管理进程的信息

○为该进程分配运行时所必需的资源

○把该进程状态转换为就绪态，插入就绪队列之中

○终止状态：当一个进程到达了自然结束点，或是出现了无法克服的错误，或是被OS所终止，或是被其他有终止权的进程所终止时，它就会进入终止状态，进入终止状态的进程不会被执行，但是OS中会保留一个记录，保存状态码和一些计时统计数据供其它进程收集

○等待OS进行善后处理

○将进程PCB清零，将PCB空间返还给OS

○两个创建进程相关的系统调用：

Ofork(): 父进程调用fork()会拷贝出一个子进程，它拥有自己的地址空间、寄存器、PC等，fork()返回给父进程子进程的PID（内部标识符）

○exec(): 从可执行程序中加载代码和静态数据，并用它覆写自己的代码段，堆栈等其他内存空间也会被重新初始化

○先fork()，再exec()，就拥有了新的进程

## ④挂起操作和进程状态的转换

○引入牲脚棒作的目的：

○终端用户的需要：终端用户自己的程序卷运行期间发毁有可疑问题。希望誓得程序进行。以课由户拼究其执弃情况或对其进行修改

○父进程的需要：有时父进程希望挂起自己的某个子进程。以便考查和修改该子进程。或者协调各子进程问的活动○负荷调节的需要：当实时系统中的工作负荷较重，可能会影响到对实时任务的控制时，系统可把一些不需要的进程性起，以保证自身能正常运行

OS的需要：OS有时希望挂起某些进程，以便检查在进程运行过程中资源的使用情况或进行记账。所记录的信息包括CPU时间、实际使用时间、作业或进程数量等

○引入挂起操作后进程3个基本状态间的转换：

![](images/p06_15b56a3a3395bbcde14beb284c6a8f57d536d1ab2eb5c5775b3bc3b1f873c835.jpg)

○活动就绪->静止就绪：

○进程处于未被挂起的就绪状态，称为活动就绪状态，此时进程可以接受调度

○当用挂起原语Suspend将进程挂起后，该进程的状态转换为静止就绪状态，并且不会再被调度执行
○活动阻塞→静止阻塞：

○进程处于未被挂起的阻塞态，称活动阻塞态

○使用挂起原语Suspend将进程挂起后，进程的状态转换成了静止阻塞状态，这样状态的进程在所期待的事件发生后，从静止阻塞状态转变为静止就绪状态

○静止就绪->活动就绪：

○静止就绪的进程，使用激活原语Active将其激活，则该进程的状态会转换为活动就绪状态，得到CPU资源就可执行

○静止阻塞->活动阻塞：

○静止阻塞的进程，使用激活原语Active将其激活，该进程的状态会转换为活动阻塞状态

○引入挂起操作后进程5个基本状态间的转换：

![](images/p06_6babb39210b205a5744f9a38b3d8733dbdbb2527e99494342209ffec4f553097.jpg)  
○NULL->创建：一个新进程产生时处于创建状态  
○创建->活动就绪：在当前系统性能和内存容量允许的情况下，完成进程创建必要操作后，系统会将进程状态转换为活动就绪状态

## 4. 进程管理中的数据结构

①用于管理资源和控制进程的数据结构

![](images/p06_55a6407566fa63921b39af2eb89af6ca4b365a839a3f45b295e8eec96070f4ad.jpg)

○在计算机系统中，对于每个资源和每个进程都设置了一个数据结构，用于表征其实体，我们称之为资源信息表和进程信息表，其中包含了资源和进程的标志、描述、状态等信息以及一批指针

## ②PCB的作用

○为了便于系统描述和管理进程，OS为每个进程专门定义了一个数据结构PCB

OPCB作为进程的一部分，记录了OS所需的、用于描述进程当前情况以及管理进程运行状态的全部信息，是OS中最重要的记录型数据结构

○PCB的作用是使一个在多道程序环境下不能独立运行的程序（含数据），成为一个能独立运行的基本单位，即一个能与其他进程并发执行的进程

○具体作用：

○作为独立运行基本单位的标志：

○当一个程序（含数据）配置了PCB后，就表示它已是一个能在多道程序环境下独立运行的、合法的基本单位

○实现间断性运行方式：

○在多道程序环境下，程序是采用“停停走走”这种间断性的方式运行的，当进程因阻塞而暂停运行时，它必须保留自己运行时的CPU现场信息，因为其再次被调度运行时，还需要恢复CPU现场信息，在有了PCB后，系统就可以将CPU现场信息保存在被中断进程的PCB中，供该进程再次被调度运行而须恢复CPU现场信息时使用

## ○提供进程管理所需要的信息：

○当调度程序调度到某进程时，只能根据该进程PCB中记录的程序和数据在内存或外存起始地址中找到相应的程序和数据

○在进程运行过程中，当进程需要访问文件系统中的文件或I/O设备时，也都需要借助PCB中的信息

○还可根据PCB中的资源清单了解到该进程所需的全部资源等信息

○提供进程调度所需要的信息：

○只有处于就绪状态的进程才能被调度运行，而在PCB中就提供了进程所处状态等信息，如果进程处于就绪状态，系统便会把它插入进程就绪队列中，等待调度程序的调度

## ○实现与其他进程的同步与通信：

○进程同步机制是用于实现各进程的协调运行的，在采用信号量机制时，它要求在每个进程中都要设置相应

的用于同步的信号量

○在PCB中还具有用于实现进程通信的区域或通信队列指针等

## ⑤PCB的情慇

○造程除伏翔·

○外部赖柑糖：

☐为了方便用户（选框）刘选箱的访问，须为每个选框设置一个外部场识符，它是曲面缠者惯损的。请读出学布和数学组成

○还可设置用户标识符，以指示拥有该透箱的用户

○内部标识特：

○赋予每个进程唯一的一个数学标识符，它通常是一个进程的序号

○处理机状态：处理机状态信息，也称为处理机的上下文，主要是由处理机的各种寄存器中的内容组成的

○通用寄存器：它们可被用户程序访问。用于智荐信息

○指令计数器：其中存放了要访问的下一条指令的地址

$\bigcirc$ 程序状态字寄存器：其中含有状态信息，如条件码、执行方式、中断屏最标志等

用户栈指针寄存器：指每个用户进程都有一个或若干个与之相关的系统栈，用于存放进程和系统的调用参数及调用地址

○处理机处于执行状态时，正在处理的许多信息都是放在寄存器中的

○当进程被切换时，处理机状态信息都必须保存在相应的PCB中，以便在该进程被重新调度时，能再从断点处继续执行

## ○进程调度信息：

○进程状态：指明进程的当前状态，作为进程调度和对换时的依据

○进程优先级：描述进程使用处理机的优先级别（用一个整数表示），优先级高的进程应优先获得处理机

○进程调度所需要的其他信息：如进程已等待CPU的时间总和、进程已执行时间总和等，它们与所采用的进程调度算法有关

○事件：指进程由执行状态转换为阻塞状态所等待发生的事件，即阻塞原因

## ○进程控制信息：

○程序和数据的地址：即进程中程序和数据的内存或外存起始地址，便于再调度到该进程执行时，能从PCB中快速找到其程序和数据

○进程同步和通信机制：这是实现进程同步和进程通信时所必需的机制，如消息队列指针、信号量等，它们可能会全部或部分放在PCB中

○资源清单：在该清单中列出了进程在运行期间所需的全部资源（除CPU外）

○链接指针：它给出了本进程所在队列中的下一个进程的PCB的始址

## ④PCB的组织方式

○线性方式：

![](images/p06_710b143b5f5d6661fb8bce1b9d34a8f6cd332e3765599b71a5c0cf9fa3fab69a.jpg)

○将系统中所有的PCB都组织在一张线性表中，将该表的起始地址存放在内存的一个专用区域中

○该方式实现简单且开销小，但每次查找时都需要扫描整张表，因此适合进程数目不多的系统

## ○链接方式：

![](images/p06_e773f4f5ea1ebe77bf9bcf1d5e41fabc24d1d30891e61f6497dbbb59294bc2a9.jpg)

○通过PCB中的链接字，将具有相同状态的进程的PCB分别链接成一个队列，这样即可形成就绪队列、若干个阻塞队列和空闲队列等

○索引方式：

![](images/p06_c97b0cb0a0586c109b3982fec1d83ecec390c11324195bf64ec723346bef1d8f.jpg)

○系统根据所有进程状态的不同，建立几张索引表，如就绪索引表、阻塞索引表等，并把各索引表在内存中的起始地址记录在内存的一些专用单元中

○在每个索引表的表目中，记录具有相应状态的某个PCB在PCB表中的地址

## 5. 进程的控制

①进程的创建

○进程的层次结构：

○os中允许一个进程创建另一个进程，通常把创建进程的进程称为父进程，被创建的称为子进程

○子进程可以继续创建其自己的子进程（即父进程的孙进程）

○子进程可以继承父进程所拥有的资源（打开的文件，分配的缓冲区），当子进程被撤销时，应将从父进程那里获得的资源归还父进程

○通常，在撤销父进程时，也必须同时撤销所有的子进程（此处有争议，在实际执行中，有些OS是不会在撤销父进程时撤销子进程的）

## ○引起进程创建的事件：

○用户登陆：分时系统中，用户在终端输入登录命令后，若登录成功，则系统会为该用户创建一个进程，并插入就绪队列

○作业调度：多道批处理系统中，作业调度程序按一定的算法调度到某个队列中

○提供服务：运行中的用户程序提出某种请求后，系统专门创建一个进程为用户提供所需服务（如打印文件创建打印进程）

○应用请求：上面三种情况是OS内核为用户创建新进程，针对应用请求则是用户进程自己创建新进程，进程间并发执行完成任务

## ○进程的创建步骤：

○在系统中每当出现创建新进程的请求时，OS便会调用进程创建原语，并按下述步骤创建一个新进程

○申请空白PCB，为新进程申请一个唯一的数字标识符

○为新进程分配其运行所需的资源，包括各种物理和逻辑资源，如内存、文件、IO设备、CPU时间

## ○初始化PCB:

○初始化标志信息，将系统分配的标识符和父进程标识符填入新PCB

○ 初始化处理机状态信息，使程序计数器指向程序的入口地址，使栈指针指向栈顶初始化处理机控制信息，将进程的状态设置为就绪状态或静止就绪状态，通常还须将其设置为最低优先级

○如果进程就绪队列能够接纳新进程，就将新进程插入就绪队列

## ○当进程创建新进程时，有两种执行的可能：

○父进程与子进程并发执行

○父进程等待，直到其某个或全部子进程执行完毕

## ○新进程的地址空间也有两种可能：

○子进程是父进程的复制品（即子进程具有与父进程相同的程序和数据）

○子进程加载另一个新程序

## ②进程的终止

○引起进程终止的事件：

○正常结束：

○进程的任务已完成，准备退出运行

○任何系统中都应有一个用于表示进程已经运行完成的指示，通常会在程序的最后安排一条指令，用于向

## ○异常结束：

○指进程在运行时，发生了某种异常事件，使程序无法继续运行

○越界错：程序所访问的存储区已越出该进程所占存储区域的范围

○保护错：进程试图去访问一个不允许访问的资源或文件，或者以不适当的方式进行访问

○指令错：程序试图去执行一条不存在的指令（非法指令），出现该错误的原因可能是程序错误地转移到了数据区，把数据当成了指令

○特权指令错：进程试图去执行一条只允许OS执行的指令

○运行超时：进程的运行时间超过了设定的最大值

○等待超时：进程等待某事件的时间超过了指定的最大值

○算术运算错：进程试图去执行一个被禁止的运算

○I/O错：在I/O过程中发生了错误

○外界干预：

○指进程应外界的请求而终止运行

○操作员或OS干预：例如发生系统死锁，则由操作员或OS采取终止某些进程的方式，把系统从死锁状态中解救出来

○父进程请求：当子进程已完成父进程所要求的任务时，父进程可以提出请求以结束该子进程

○父进程终止: 即当父进程终止时, 它的所有子孙进程都应当结束, 因此, OS在终止父进程的同时, 也会将它的所有子孙进程终止 (有争议, 从进程终结并非强制要求)

## ○进程的终止步骤：当系统中发生了要求终止进程的某事件后，OS便会调用进程终止原语，按下述步骤终止指定的进程

○根据被终止进程的标识符，从PCB集合中检索出该进程的PCB，并从该进程的PCB中读出该进程的状态

○若被终止进程正处于执行状态，则立即终止该进程的执行，并置调度标志为真，以指示该进程被终止后应重新进行调度

○若该进程还有子孙进程，则还应终止其所有子孙进程，以防止它们成为不可控的进程

○将被终止的进程所拥有的全部资源，或归还给其父进程，或归还给系统

○将被终止进程的PCB从所在队列（或链表）中移出，等待其他程序来搜集信息

## ③进程的阻塞和唤醒

○引起进程阻塞与唤醒的事件：

○向系统请求共享资源失败：进程在向系统请求共享资源时，由于系统已无足够的资源分配给它，此时进程会因不能继续运行而将自身状态转变为阻塞状态

○等待某种操作的完成：当进程启动某种操作后，如果该进程必须在该操作完成之后才能继续执行，则应先将该进程阻塞起来，以等待该操作完成

○新数据尚未到达：对于相互合作的进程，如果一个进程需要先获得另一进程提供的数据后，才能对该数据进行处理，则只要其所需数据尚未到达，进程便会阻塞

○等待新任务的到达：某些（特别是在网络环境下的）OS中，往往会设置一些特定的系统进程，每当这种进程完成任务后，便会把自己阻塞起来，以等待新任务的到来

○进程的阻塞步骤：如果发生了上述某事件，进程便会通过调用阻塞原语block将自己阻塞，由此可见，阻塞是进程自身的一种主动行为

○进入block阶段后，由于该进程还处在执行状态，OS停止执行该进程，PCB中改为阻塞态

○将PCB插入阻塞队列

○转至调度程序进行重新调度操作

○进程的唤醒步骤：当被阻塞进程所期待的事件发生时，例如它所启动的I/O操作已完成，或其所期待的数据已到达，有关进程（如提供数据的进程）就会调用唤醒原语wakeup以将等待该事件的进程唤醒

○将被阻塞的进程从等待该事件的阻塞队列中移出，将其PCB中的现行状态改为就绪

○将该PCB插入就绪队列

○阻塞原语和唤醒原语是一对作用相反的原语，使用它们时必须成对使用

## ④进程的挂起和激活

○进程的挂起步骤：当系统中出现引发进程挂起的事件时，OS就会利用挂起原语suspend将指定进程或处于阻塞状态的进程挂起

○检查被挂起进程的状态，若为活动就绪状态，则将其改为静止就绪状态

○针对处于活动阻塞状态的进程，将其状态改为静止阻塞状态

○为了方便用户或父进程考查该进程的运行情况，把该进程的PCB复制到某指定的内存区域

○若被挂起的进程正在执行，则转向调度程序重新调度

○进程的激活步骤：当系统中出现激活进程的事件时，OS就会利用激活原语active将指定进程激活

○首先将进程从外存调入内存，然后检查该进程的现行状态，若是静止就绪，则将其改为活动就绪；若是静止阻塞，则将其改为活动阻塞

○假如采用的是抢占调度策略，则每当有静止就绪进程被激活而插入就绪队列时，便应检查是否要进行重新调度，即由调度程序将被激活进程与当前进程两者的优先级进行比较，如果被激活进程的优先级较低，就不必重新调度；否则，立即终止当前进程的运行，并把处理机分配给刚被激活的进程

## 6. 进程通信

## ①共享存储器系统

○基于共享数据结构的通信方式：

○在这种通信方式中，要求各进程共享某些数据结构，以实现各进程间的信息交换，如在生产者-消费者问题中的有界缓冲区

OOS仅提供共享存储器，由程序员负责对共享数据结构进行设置和对进程间同步进行处理

○这种通信方式仅适用于传送相对较少量的数据，通信效率低下，属于低级进程通信

## ○基于共享存储区的通信方式：

○为了传送大量数据，在内存中划出了一块共享存储区，各进程可通过对该共享存储区的读/写来交换信息、实现通信，数据的形式和位置（甚至访问）均由进程负责控制

○这种通信方式属于高级进程通信

○需要通信的进程在通信前先向系统申请获得共享存储区中的一个分区，并将其附加到自己的地址空间中，进而便可对其中的数据进行正常的读/写，读/写完成或不再需要时，将分区归还给共享存储区即可

## ②管道（pipe）

○指用于连接一个读进程和一个写进程以实现它们之间通信的一个共享文件，又名pipe文件

○工作流程：

○向管道（共享文件）提供输入的发送进程（即写进程），会以字节流形式将大量的数据送入管道

$\bigcirc$ 接收管道输出的接收进程（即读进程），则会从管道中接收（读）数据 $\bigcirc$ 互斥：

○即当一个进程正在对管道执行读/写操作时，其他（另一）进程必须等待

○同步:

○即当写（输入）进程把一定数量（如4KB）的数据写入管道后，便去睡眠（等待），直到读（输出）进程取走数据后，再把它唤醒

○当读进程读一空管道时，也应睡眠（等待），直至写进程将数据写入管道后，再把它唤醒

## ○确定对方是否存在：

○只有确定了对方已存在时，才能进行通信

## ③消息传递系统

○在该机制中，进程不必借助任何共享数据结构或存储区，而是会以格式化的消息（message）为单位，将通信的数据封装在消息中，并利用OS提供的一组通信命令（原语），在进程间进行消息传递，完成进程间的数据交换

○实现方式:

○直接通信方式：指发送进程利用OS所提供的发送原语，直接把消息发送给目标进程

○间接通信方式：指发送进程和接收进程都通过共享中间实体（称为信箱）的方式进行消息的发送和接收，进而完成进程间的通信

![](images/p06_057c643f033ed0573ee32a80acb5fb13811ba98408e1a64a45aabbce41a4888b.jpg)

## ④信号

○信号是一种用于通知进程有某种事件发生的机制

○不同的系统事件对应不同信号类型，每类信号对应一个序号

○进程PCB中用位图记录待处理信号和被屏蔽信号

○信号的发送方式：

○内核检测到特定事件自动发信号（如非法指令→SIGILL）

○进程调用kill（pid，信号）主动给目标进程或自己发信号

○信号的处理方式：

○执行系统默认处理（如终止进程）

○执行用户自定义处理程序（如输出“hello world”后继续运行）

## 2.2 线程

## 1. 线程的基本概念

![](images/p06_81f5e89f2859a4d2ebad141e2f3d6c8253022ba3c3cd29d9f4b433586e6de1af.jpg)

![](images/p06_e01036aae46149cac1a0a3a2f04980a630c610c26f5c66c7c4a5bad041789aa9.jpg)  
多线程的地址空间

○线程（Thread）是轻量级进程，引入线程后：  
○进程变为资源分配的基本单位  
○线程变为CPU调度的基本单位  
○线程只是作为独立调度和分派的单位，但是它们没有独立的地址空间（共享进程的地址空间），也没有掌握资源，完全依附于进程

<table><tr><td>每个进程中的内容</td><td>每个线程中的内容</td></tr><tr><td>地址空间</td><td>程序计数器</td></tr><tr><td>全局变量</td><td>寄存器</td></tr><tr><td>打开文件</td><td>栈</td></tr><tr><td>子进程</td><td>状态</td></tr><tr><td>堆</td><td rowspan="2"></td></tr><tr><td>...</td></tr></table>

○每个线程都有自己独立的栈，并且线程之间没有做保护措施，每个线程的堆栈可以被其他线程读写甚至清除，由一个线程打开的文件也可以被其他线程读写

## 2. 进程与线程的比较

①调度的基本单位

○在传统OS中:

○进程是独立调度与分派的基本单位

○进程切换需保存/恢复完整上下文，开销大

O在引入线程的OS中：

○线程成为调度与分派的基本单位

○线程切换只需保存少量寄存器内容，代价远低于进程切换

○同一进程内的线程切换不会引起进程切换，跨进程的线程切换会引起进程切换

## ②并发性

○引入线程后，不仅进程间可并发执行，同一进程内多个线程也可并发

○不同线程可同时执行不同任务，提高系统并发性与资源利用率

## ③拥有资源

○进程是系统中拥有资源的基本单位

○线程几乎不拥有资源，仅有少量维持自身运行所需的资源：

○线程控制块（TCB）

$\bigcirc$ 程序计数器、寄存器组、栈空间

○同一进程内的多个线程共享进程资源，包括：

○地址空间（每个线程可访问相同的虚拟地址）

○打开的文件、信号量、定时器、I/O设备等

## ④独立性

○线程间独立性 < 进程间独立性:

○进程间为防止互扰，拥有独立的地址空间与资源

○线程间为提高并发与协作效率，共享所属进程的内存与资源

○同一进程的所有线程可访问该进程地址空间中的全部数据：

○一个线程的堆栈可被其他线程读写

○一个线程打开的文件可被其他线程共享使用

○线程通信方便但需防止相互干扰

## ⑤系统开销

○创建/撤销进程：需分配或回收PCB、内存、I/O等资源，开销大

○创建/撤销线程：仅需少量管理信息，开销远小于进程

○切换代价：

○线程切换仅需保存少量寄存器内容

○进程切换需上下文切换、页表切换等，代价更高

## ⑥支持多处理机系统

○在传统单处理机系统中：

○进程由单个处理器执行

○仅支持单线程进程

○在多处理机系统中：

○一个进程可分配到多个处理器执行

○多线程进程在多个处理器上并行执行，提高速度

○支持多处理器系统可显著加速进程执行，无需外部引入多线程模型即可并行运行

## 3. 线程的状态

○就绪态：有资源缺CPU

○执行态：有资源有CPU

○阻塞态：无资源有CPU，释放CPU

## 4. 线程控制块

○线程控制块（TCB）用于管理和控制线程，每个线程都有一个TCB

○TCB通常包含：

○线程标识符：唯一标识线程

○寄存器：包含程序计数器、状态寄存器等内容

○线程执行状态：描述线程当前的运行状态

○优先级：线程调度的优先级

○专有存储：线程专属的存储区域

○信号屏蔽：线程执行时屏蔽的信号

○线程栈指针：指向用户自己堆栈的指针和指向内核栈的指针，保存局部变量与返回地址等

# BOK408-操作系统知识点速查手册

## 5. 线程的创建与终止

## ①线程的创建

○用户程序在启动时，通常只有一个初始化线程在执行，它利用一个线程创建函数来创建新线程，并返回一个线程标识符

## ②线程的终止

○终止线程通过调用相应的函数执行终止操作，大多数OS中，线程被终止后不会立即释放它所占有的所有资源，只有当进程中的其他线程执行了分离函数后，被终止的线程才会与资源分离，此时的资源才能被其他线程利用

○已被终止但尚未释放资源的线程，仍可被需要它的线程所调用以恢复运行

## 6. 线程的实现

## ①内核支持线程KST

## ○特点:

○在操作系统的内核空间中创建、管理和调度

○每个内核支持线程有自己的TCB，内核通过TCB来感知并管理线程的状态和资源

○在多处理机系统中，内核能同时调度多个线程并行执行

○如果线程被阻塞，内核可以调度该进程中的其他线程运行

## ○优点：

○在多处理机系统中，内核能够同时调度统一进程中的多个线程并行运行

○如果进程中的一个线程被阻塞，内核可以调度该进程中的其他线程来占有处理机并执行，也可以运行其它进程中的线程

○内核支持线程具有很小的数据结构和堆栈，线程的切换比较快，开销小

○内核本身可以使用多线程技术，提高系统执行速度

## ○缺点：

○对用户的线程切换来说，模式切换的开销大

○在同一个进程中，从一个线程切换到另一个线程时需要从用户态转到内核态进行，这是因为用户进程的线程在用户态运行，而线程调度和管理是在内核中实现的，系统开销较大

## ②用户级线程ULT

## ○特点:

○在用户空间中实现，所有线程的创建、调度、切换等都由用户程序控制

○与内核线程不同，无需内核支持（内核完全不知道ULT的存在），进程控制块（PCB）中的线程控制块（TCB）由用户空间管理

$\bigcirc$ 对于设置了ULT的系统，其调度仍是以进程为单位进行的

## ○优点：

○线程切换不需要转换到内核空间：对一个进程而言，其所有线程的管理数据结构均在该进程的用户空间中，管理线程切换的线程库也在用户空间运行，因此进程不用切换到内核方式来做线程管理，从而节省了模式切换的开销

○调度算法可以是进程专用的：在不干扰OS调度的情况下，不同的进程可以根据自身需要选择不同的调度算法，以对自己的线程进行管理和调度，而与OS的低级调度算法无关

○用户级线程的实现与OS平台无关：因为面向线程管理的代码属于用户程序的一部分，所有的应用程序都可以共享这段代码，因此ULT甚至可以在不支持线程机制的OS平台上实现

## ○缺点：

○系统调用的阻塞问题：在基于进程机制的OS中，大多数系统调用都会使进程阻塞，因此，当线程执行一个系统调用时，不仅该线程会被阻塞，而且进程内的所有线程均会被阻塞，而在KST方式下，进程中的其他线程仍然可以运行

○在单纯的ULT实现方式中，多线程应用不能利用多处理机可以进行多重处理的这一优点：内核每次分配给一个进程的仅有一个CPU，因此，进程中仅有一个线程能执行，在该线程放弃CPU之前，其他线程只能等待

## ③两种线程的组合方式

![](images/p06_ef7da0049098d545d4de7113764f8f1190beef7b818fe75a2bc39175835a0ef5.jpg)  
多对一模型

![](images/p06_b745d088f245d343e32d5b73fd4d4761695f1c329de423e79043244361f3afc5.jpg)  
一对一模型

![](images/p06_9874cc89df4c81d7dd125ff2e5cdc2141f467a006b35c431fa5d275f61649041.jpg)  
多对多模型

○多对一模型：多个用户级线程（ULT）映射到一个内核支持线程（KST）上

○线程调度：线程的调度与管理完全在用户空间完成，内核不参与

○限制：

○只有一个线程能访问内核，其他线程被阻塞

○即使有多个线程，也只能在单核处理器上运行
○优点：

○线程管理的开销小，效率高

○适合多线程管理且不需要频繁访问内核的任务

○缺点：

○如果一个线程阻塞，整个进程都被阻塞

○无法利用多核并行处理

○一对一模型：每个用户级线程（ULT）映射到一个内核支持线程（KST）上

○线程调度：每个线程都有自己的KST，内核负责调度

○优点：

○当一个线程阻塞时，允许调度另一个线程运行，它提供了比多对一模型更好的并发性能

○在多处理机系统中，它允许多个线程并行地运行在多处理机系统上

○缺点：

○每个ULT都需创建一个KST，线程数量受限，开销大

○多对多模型：多个用户级线程（ULT）映射到多个内核支持线程（KST）上，KST的数目可以根据应用进程和系统的不同而变化，其可以比ULT数少，也可以与之相等

○线程调度：通过内核管理的多个KST分配多个ULT，允许更灵活的调度

○结合多对一和一对一模型的优点

## 2.3 处理机调度

## 1. 处理机调度概述

①处理机调度的层次

○高级调度（作业调度、长程调度）：

○调度对象：作业

○功能：根据某种算法，决定将外存上处于后备队列中的哪几个作业调入内存，为它们创建进程、分配必要的资源，并将它们放入就绪队列

○特点：主要用于多道批处理系统中，而在分时系统和实时系统中，不设置高级调度

○低级调度（进程调度、短程调度）：

○调度对象：进程

○功能：根据某种算法，决定就绪队列中的哪个进程应获得处理机，并由分派程序将处理机分配给被选中的进程

○特点：低级调度是最基本的一种调度，在多道批处理、分时和实时这3种系统中，都必须配置这种调度

○中级调度（内存调度）：

○实际上就是存储器管理中的对换功能

把那些暂时不能运行的进程调至外存等待，此时进程的状态称为就绪驻外存状态（或挂起状态），当它们已具备运行条件且内存稍有空闲时，由中级调度来决定把外存上的那些已具备运行条件的就绪进程再重新调入内存，并修改它们的状态为就绪状态，挂在就绪队列上等待

## ②调度的目标

○资源利用率：

$$
\mathrm{CPU利用率} = \frac {\mathrm{CPU有效工作时间}}{\mathrm{CPU有效工作时间} + \mathrm{CPU空闲等待时间}}
$$

○公平性：指应使各进程都获得合理的CPU时间，以防止发生进程饥饿现象

○公平性是相对的，相同类型的进程应获得相同的服务；但对于不同类型的进程，由于它们的紧急程度或重要性不同，为它们提供的服务也应不同

○系统吞吐量：指单位时间内CPU完成作业的数量

○长任务需要较长CPU时间，可能降低系统吞吐量

○短任务需要较少CPU时间，可能提升系统吞吐量

○合理的调度算法可以提高短任务的处理效率，进而提高系统吞吐量

○周转时间：指从作业提交到作业完成的时间，是作业等待、在就绪队列中排队、在CPU上运行及I/O操作所花费时间的总和

○周转时间=作业完成时间-作业提交时间

○平均周转时间=（作业1的周转时间+...+作业n的周转时间）/n

○带权周转时间=作业周转时间/作业实际运行时间

○平均带权周转时间=（作业1的带权周转时间+...+作业n的带权周转时间）/n

○等待时间：指进程处于等待CPU的时间之和

○响应时间：指从用户提交请求到系统首次产生相应所用的时间

## 2. 进程调度的实现

## ①进程调度的任务

○保存CPU现场信息：

○在进行进程调度时，首先需要保存当前进程的CPU现场信息，如程序计数器、多个通用寄存器等中的内容
○按某种算法选取进程：

○调度程序须按某种算法从就绪队列中选取一个进程，将其状态改为运行状态，并准备把CPU分配给它
○把CPU分配给进程：

○由分派程序把CPU分配给该进程，此时需要将选中进程的PCB内有关CPU的现场信息装入CPU相应的各个寄存器中，并把CPU的控制权交给该进程，以使其能够从上次的断点处恢复运行

## ②进程调度的机制

![](images/p06_b04ed787a739522d86d4a359c8018bc7fb1256ddcc2de6759c58d515ece5caf5.jpg)

## ○排队器：

○为了提高进程调度的效率，应事先将系统中的所有就绪进程按照一定的策略排成一个或多个队列，以便调度程序能最快地找到它们

○以后每当有一个进程转变为就绪状态时，排队器便将它插入相应的就绪队列

○分派器：

○分派器将进程调度程序所选定的进程从就绪队列中取出，然后进行从分派器到新选进程间的上下文切换，以将CPU分配给新选进程

○上下文切换器：

○在对处理机进行切换时，会发生两对上下文的切换操作：

○第一对上下文切换时，OS将保存当前进程的上下文，即把当前进程的CPU寄存器内容保存到该进程的

PCB内的相应单元，而装入分派程序的上下文，则可以方便分派程序运行

○第二对上下文切换是移出分派程序的上下文，把新选进程的CPU现场信息装入CPU的各个相应寄存器中，以便新选进程运行

○上下文切换流程：

○挂起一个进程，将CPU上下文保存到PCB，包括程序计数器和其他寄存器

○将进程的PCB移入相应的队列，如就绪、在某事件阻塞等队列

○选择另一个进程执行，并更新其PCB

○恢复新进程的CPU上下文

○跳转到新进程PCB中的程序计数器所指向的位置执行

○上下文切换只能发生在内核态（因为进程调度是操作系统的核心服务，必须在内核态下执行操作系统的调度代码）

## ③进程调度的方式

○非抢占调度方式：

一旦把处理机分配给某进程，就会一直让它运行下去，不会因为时钟中断或其他原因去抢占处理机

○适用于大多数批处理系统，但不能用于分时系统和大多数实时系统

○可能引起进程调度的事件：

○正在执行的进程运行完毕，或因发生某事件而使其无法继续运行

○正在执行的进程因提出I/O请求而暂停执行

○在进程通信或同步过程中执行了某种原语操作，如Block原语

## ○抢占调度方式：

○允许调度程序根据某种原则去暂停某个正在执行的进程，并将已分配给该进程的处理机重新分配给另一进程

○抢占调度方式可以防止一个长进程长时间地占用处理机，以确保处理机能为所有进程提供更为公平的服务

○在分时系统中，只有采用抢占调度方式才有可能实现人机交互

○在实时系统中，抢占调度方式能满足实时任务的需求

○抢占原则：

当前进程的优先级高，则调度程序将剥夺当前进程的运行，并将处理机分配给新到进程

○短进程优先原则：允许新到的短进程抢占当前长进程的处理机，即当新到进程比当前进程（尚须运行的时

间）明显短时，将处理机分配给新到的短进程

○时间片原则：各进程按时间片轮转运行时，当正在执行的进程的一个时间片用完后，便停止该进程的执行而重新进行调度

## ④闲逛进程

○当进程切换时，若系统中没有就绪进程，则会调度闲置进程（Idle Process）运行，它的PID为0

○若没有其他进程就绪，则该进程就一直运行，并在指令周期间测试中断

○闲置进程的优先级最低，没有就绪进程时才会运行该进程，只要有进程就绪，就会立即让出CPU

○闲置进程不需要CPU之外的资源，它不会被阻塞

## 3. 调度算法

## ①先来先服务FCFS调度算法

○工作原理：

○系统将按照作业/进程到达的先后次序来进行调度

○在作业调度中，FCFS调度算法每次从备作业队列中选择最先进入该队列的一个或几个作业，将它们调入内存，分配必要的资源，创建进程并放入就绪队列

○在进程调度中，FCFS调度算法每次从就绪队列中选择最先进入该队列的进程，将CPU分配给它，使之投入运行，直到运行完成或因某种原因阻塞时才释放CPU

○特点：

○属于非抢占式调度算法

○利于长作业/进程，不利于短作业/进程

○利于CPU繁忙型作业/进程，不利于I/O繁忙型作业/进程

## ②短作业优先SJF调度算法

○工作原理：

○以作业/进程的长短来计算优先级，作业/进程越短，其优先级越高

○当作业需要调度时，系统会从外存中的作业队列中选择运行时间最短的一个，优先将它调入内存执行

○当进程需要调度时，系统会从就绪队列中选择运行时间最短的一个，优先为之分配CPU执行○特点：

○默认非抢占式，如果是抢占式SJF，作业/进程的剩余时间越短，优先级越高，越先被调度

○平均等待时间和平均周转时间最优

○对长作业非常不利，长作业的周转时间会明显增长

○总是优先调度短作业，导致长作业饥饿

○完全没有考虑作业的紧迫程度，故不能保证紧迫性作业能得到及时处理

## ③高响应比优先HRRN调度算法

○工作原理：

○为每个作业引入一个动态优先级，即优先级是可以改变的，例如令它能够随等待时间的延长而增加，那么长作业的优先级就会在等待期间不断提高，且在等待足够长的时间后，长作业其必然会获得处理机

$$
\mathrm{响应比} R _ {\mathrm{p}} = \frac {\mathrm{等待时间} + \mathrm{要求服务时间}}{\mathrm{要求服务时间}}
$$

## ○特点：

○如果作业的等待时间相同，则要求服务时间越短，优先级越高，此时HRRN调度算法类似于SJF调度算法，有利于短作业

○当作业的要求服务时间相同时，其优先级又取决于等待时间，此时HRRN调度算法又类似于FCFS调度算法

○对于长作业的优先级，其可随等待时间的增加而提高，当作业的等待时间足够长时，其也可获得处理机，克服饥饿现象

## ④优先级调度算法

○工作原理：

○基于进程的紧迫程度，由外部赋予进程相应的优先级，根据该优先级进行调度，这样就可以保证紧迫性进程优先运行

○分类：

○非抢占式优先级调度算法：一旦把处理机分配给就绪队列中优先级最高的进程，该进程便会一直执行下去直至完

成，或者当该进程因发生某事件而放弃处理机时，系统方可将处理机重新分配给优先级次高的进程

$\bigcirc$ 抢占式优先级调度算法：在把处理机分配给优先级最高的进程并使之执行时，只要出现了另一个优先级更高的进程，调度程序就会将处理机分配给新到的优先级更高的进程

○优先级：

○静态优先级：

○静态优先级是在创建进程时确定的，其在进程的整个运行期间保持不变

○通常根据进程类型、进程对资源的需求、用户要求来确定优先级

○1简单易行，系统开销小，但不够精确，可能会出现优先级低的进程长期未被调度的情况

○动态优先级：

○指在创建进程之初，先赋予进程一个优先级，然后优先级会随进程的推进或等待时间的增加而改变，以便获得更好的调度性能

○当采用抢占式优先级调度算法时，若再规定当前进程的优先级随运行时间的推移而下降，则可防止一个长作业长期垄断处理机

## ⑤时间片轮转RR调度算法

## ○工作原理：

○系统会将所有的就绪进程按FCFS策略排成一个就绪队列，设置每隔一定时间（如30ms）便产生一次中断，去激活进程调度程序进行调度，把处理机分配给队首进程，并令其执行一个时间片，当它运行完后，再把处理机分配给就绪队列中新的队首进程，同样地让它也执行一个时间片，这样，就可以保证就绪队列中的所有进程，在确定的时间段内，都能获得一个时间片的处理机时间

○进程切换时机：

○若一个时间片尚未用完而正在运行的进程便已经完成，则立即激活调度程序，将已经运行完成的进程从就绪队列中删除，再调度就绪队列中新的队首进程运行，并启动一个新的时间片

○当一个时间片用完时，计时器中断处理程序会被激活，此时，如果进程尚未运行完毕，调度程序就把它送往就绪队列的末尾

○特点：

○若时间片足够大，以至于所有进程都能在一个时间片内执行完毕，则退化成FCFS

○若时间片很小，则CPU将在进程间过于频繁地切换，使CPU开销增大，而真正用于运行用户进程的时间将减少⑥多级反馈队列调度算法

![](images/p06_f359f77dbf30665f39a80ec5162cd4aa9fc5928534ce72d1873c4ae514657f35.jpg)  
(时间片: $s_{1}<s_{2}<\ldots<s_{n}$ )

## ○工作原理：

○设置多个就绪队列：

○在系统中设置多个就绪队列，并为每个队列赋予不同的优先级

○第一个队列的优先级最高，第二个队列次之，其余队列的优先级依次降低

○优先级越高的队列中，其时间片越小

## ④优先级调度算法

## ○工作原理：

○基于进程的紧迫程度，由外部赋予进程相应的优先级，根据该优先级进行调度，这样就可以保证紧迫性进程优先运行

## ○分类：

○非抢占式优先级调度算法：一旦把处理机分配给就绪队列中优先级最高的进程，该进程便会一直执行下去直至完成，或者当该进程因发生某事件而放弃处理机时，系统方可将处理机重新分配给优先级次高的进程

$\bigcirc$ 抢占式优先级调度算法：在把处理机分配给优先级最高的进程并使之执行时，只要出现了另一个优先级更高的进程，调度程序就会将处理机分配给新到的优先级更高的进程

## ○优先级：

○静态优先级：

○静态优先级是在创建进程时确定的，其在进程的整个运行期间保持不变

通常根据进程类型、进程对资源的需求、用户要求来确定优先级

○1简单易行，系统开销小，但不够精确，可能会出现优先级低的进程长期未被调度的情况

○指在创建进程之初，先赋予进程一个优先级，然后优先级会随进程的推进或等待时间的增加而改变，以便获得更好的调度性能

○当采用抢占式优先级调度算法时，若再规定当前进程的优先级随运行时间的推移而下降，则可防止一个长作业长期垄断处理机

## ⑤时间片轮转RR调度算法

## ○工作原理：

○系统会将所有的就绪进程按FCFS策略排成一个就绪队列，设置每隔一定时间（如30ms）便产生一次中断，去激活进程调度程序进行调度，把处理机分配给队首进程，并令其执行一个时间片，当它运行完后，再把处理机分配给就绪队列中新的队首进程，同样地让它也执行一个时间片，这样，就可以保证就绪队列中的所有进程，在确定的时间段内，都能获得一个时间片的处理机时间

## ○进程切换时机：

○若一个时间片尚未用完而正在运行的进程便已经完成，则立即激活调度程序，将已经运行完成的进程从就绪队列中删除，再调度就绪队列中新的队首进程运行，并启动一个新的时间片

○当一个时间片用完时，计时器中断处理程序会被激活，此时，如果进程尚未运行完毕，调度程序就把它送往就绪队列的末尾

## ○特点:

○若时间片足够大，以至于所有进程都能在一个时间片内执行完毕，则退化成FCFS

○若时间片很小，则CPU将在进程间过于频繁地切换，使CPU开销增大，而真正用于运行用户进程的时间将减少⑥多级反馈队列调度算法

![](images/p06_f1195a792f207ad718e0568cc539ccd991a97acbd5da6b72fb9d5e3516ed1503.jpg)  
(时间片: $s_{1}<s_{2}<\ldots<s_{n}$ )

## ○工作原理：

## ○设置多个就绪队列：

○在系统中设置多个就绪队列，并为每个队列赋予不同的优先级

○第一个队列的优先级最高，第二个队列次之，其余队列的优先级依次降低

○优先级越高的队列中，其时间片越小

## ○每个队列都采用FCFS调度算法：

○当新进程进入内存后，首先将它放入第一个队列的末尾，按FCFS策略等待调度

○当轮到该进程执行时，如果它能在该时间片内完成，则可撤离系统

○否则（即它在该时间片结束时尚未完成），调度程序将其转入第二个队列的末尾等待调度

○如果它在第二个队列中运行一个时间片后仍未完成，则再将它放入第三个队列，依此类推

○当进程最后被降到第n队列后，在第n队列中便采取RR方式运行

## ○按队列优先级调度：

○调度程序首先调度最高优先级队列中的各进程运行，仅当第一队列空闲时，才调度第二队列中的进程运行，换言之，仅当第1（I-1）队列均空时，才会调度第I队列中的进程运行

○如果处理机在第i队列中为某进程服务时，又有新进程进入任一优先级较高的队列，则须立即把正在运行的进程放回到第i队列的末尾，并把处理机分配给新到的高优先级进程

## ○特点：

## ○终端型用户：

○由于终端型用户提交的作业多属于交互型作业，通常较小，系统只要能使这些作业在第一队列规定的时间片内完成，便可使终端型用户感到满意

○短批处理作业用户：

○对于这类作业，如果可在第一队列中执行完成，则能获得与终端型作业一样的响应时间

$\bigcirc$ 对于稍长的短作业，也只须在第二和第三队列各执行一个时间片即可完成，其周转时间仍然较短 $\bigcirc$ 长批处理作业用户：

○对于这类作业，其将依次在第1，2，…，n个队列中运行，然后再按RR方式运行，用户不必担心其作业长期得不到处理

## ⑦基于公平原则的调度算法

## ○保证调度算法：

○跟踪计算每个进程自创建以来已经执行的处理时间

○计算每个进程应获得的处理机时间，即自创建以来的时间除以n

○计算进程获得处理机时间的比率，即进程实际执行的处理时间和应获得的处理机时间之比

○比较各进程获得处理机时间的比率，例如，进程A的比率为0.5，进程B的比率为0.8，进程C的比率为1.2，则通过比较发现，进程A的比率最低

○调度程序应选择比率最小的进程，将处理机分配给它，并让它一直运行，直到它的比率超过最接近它的进程的比率为止

## ○公平分享调度算法：

○通过调整调度策略，确保每个用户的处理时间与其资源使用量成正比

○假设有两个用户，用户1有4个进程（A、B、C、D），用户2有1个进程（E）：

○为确保两用户获得相同处理时间：调度序列为A E B E C E D E A E B E C E D E...

○若希望用户1所获得的处理机时间是用户2的2倍：调度序列为A B E C D E A B E C D E...

## 4. 多处理机调度

## ①多处理机系统的类型

○对称多处理机（symmetric multiprocessor，SMP）系统：该类系统中所包含的各CPU在功能和结构上都是相同的，当前的绝大多数多处理机系统都属于SMP系统

○非对称多处理机（asymmetric multiprocessor，ASMP）系统：该类系统中有多种类型的CPU，它们的功能和结构各不相同，该类系统中只有一个主处理机，其余的都是从处理机

## ②进程（线程）调度方式

○自调度方式：

○系统中设置一个公共的进程（线程）就绪队列，所有处理器在空闲时，可以自己去该队列里取得一进程（线程）来运行

○优点：

○公共就绪队列可以按照单处理机系统中的方式组织

○只要公共就绪队列不空，就不会出现处理机空闲的情况，不会忙闲不均

○瓶颈问题：整个系统只有一个就绪队列，处理器必须互斥访问队列，容易形成系统瓶颈

○低效性：线程阻塞后重新就绪时，只能进入这唯一的就绪队列，但是回到阻塞前的处理器上的概率很低。如果每台处理器上都有cache，那就要重新走cache缺失流程了

○线程切换频繁：一个应用中的多个线程一般会相互合作，自调度方式下这些线程很难同时获得处理器运

行，会让某些线程因为合作线程没得到处理器而被阻塞，进而被换下处理器

## ○成组调度方式：

○将一个进程中的一组线程分配到一组处理器上执行

○面向所有应用程序平均分配处理器时间：假设有N个处理机和M个应用程序，每个应用程序最多N个线程，那么每个应用程序最多有 $\frac{1}{M}$ 的时间去占有N个处理机

○面向所有线程平均分配处理器时间：按照线程数量来分配处理器时间

○优点：如果一组相互合作的进程能够并行执行，那么就能有效地减少进程（线程）阻塞的情况发生，进一步减少线程的切换，从而使系统性能得到改善，每次调度又能解决一组线程的处理机分配问题，所以可以显著地减少调度频率

## ○专用处理机分配方式：

○指一个应用程序执行期间，专门为这应用程序分配一组处理机，每个线程占一个处理机，这组处理机供该应用程序专用，直到该应用程序完成

○这种方式会造成处理机的严重浪费，如果有线程为了和另一个线程保持同步而阻塞，就会让一个处理机空闲，但在并发程度很高的处理机环境里仍然适用

○在具有数十个或者几百个处理机的高度并行系统中，一个处理机的利用率就不那么重要了，在这种条件下，每个进程（线程）专用一台处理机能完全避免进程（线程）切换，大大加速程序运行

○在同时加工的应用程序中，线程数的总和不应超过系统中处理机的数目，否则会出现线程切换的问题，使加速比下降（类似页面频繁调入调出）

## ○动态调度：

○动态调度允许进程在执行期间动态改变自己线程的数目，通过操作系统和应用程序共同进行调度决策，os把处理机分配给作业，作业将处理机分配给自己某一部分任务

○动态调度需要遵循以下原则：

○空闲则分配：当一个或多个作业对处理机提出请求，如果系统中有空闲处理机，就分配给这个作业，满足作业要求

○新作业绝对优先：新到达的，还没有获得任何一个处理机的作业叫做新作业。如果有多个请求处理机的作业，首先把处理机分配给新作业，如果系统内没有空闲处理机，就要从已分配多个处理机的任何一个作业中收回一个处理机，分配给新作业

○保持等待：如果一个作业对处理机的请求，系统的任何分配都不能满足，作业就保持未完成状态，直到有处理机空闲用来分配，或者作业自己取消请求

○释放即分配：作业释放处理机时，位这个处理机扫描处理机请求队列，首先为新作业分配处理机，其次按先来先服务FCFS原则，将剩余处理机进行分配

## ③进程分配方式

○对称多处理机系统中的进程分配方式：在SMP（对称多处理机）系统中，所有处理机都是相同的，可以把所有的处理机作为一个处理机池，由调度程序或基于处理机的请求，把任何一个进程分配给池中的任何一个处理机去处理

○静态分配方式：指进程从开始执行到执行完成，都被固定地分配到一个处理器上运行，每一个处理机需要设置一专用的就绪队列，就绪队列中的进程先后被分配到处理机上执行

○动态分配方式：为了防止多个处理器忙闲不均，在系统中只设置一个公共就绪队列，分配进程时，可将进程分配到任何一个处理器上

○非对称MPS中的进程分配方式：非对称MPS中，OS大多采用主从式OS，OS的核心部分驻留在一台主机上，从机上只是用户程序，进程调度由主机执行，从机空闲时就向主机索要进程，等待主机给它分配进程，主机中保持就绪队列

## ④评价调度性能的因素

○任务流时间：任务流时间就是完成任务所需要的时间

○调度流时间：多处理机系统下，任务可以被分配到多个处理机运行，调度流时间就是系统中所有处理机上任务流时间的总和

○平均流：平均流时间 $=$ 调度流时间 $\div$ 任务数，平均流时间越小，表示任务占用处理机与存储器等资源的时间越短，也就是系统资源利用率高

○处理机利用率：处理机利用率=该处理机上任务流之和÷最大有效时间单位

○加速比：加速比 $=$ 各处理机忙时间之和 $\div$ 并行工作时间，其中各处理机忙时间之和 $=$ 单机工作时间

○吞吐率：吞吐率是单位时间内系统完成的任务数量

## ⑤死锁

## ○死锁的类型：

○资源死锁：竞争系统中可重复使用的资源（打印机、存储器...）时由于进程的推进顺序不当引起的

○通信死锁：通信死锁主要在分布式系统中，处于不同结点中的进程，因发送和接受报文竞争缓冲区引起的，如果出现了不能发送也不能接受的僵持状态，就是发生了通信死锁

## ○死锁的检测和解除：

○集中式检测：

○每台处理机上有一张进程资源图，描述进程及其占有资源的情况，负责控制的中心处理机上，配置整个系统的进程资源图和检测死锁的检测进程

○检测进程在检测到环路的时候，中止环路中的一个进程解决死锁

## ○分布式检测：

○通过系统中竞争资源的各个进程间的相互协作，是先对死锁的检测，这种方式不需要检测进程专门来检测，而是在每个结点中都设置一个死锁检测进程

○在每个消息上附加逻辑时钟，依次对请求和释放资源的消息进行排队，在一个进程操作某资源前，必须先向其他所有进程发送请求消息，得到响应信息后，才把请求资源的消息发给该资源的管理进程，每个进程都要将资源的已分配情况通知所有进程

○由于分布式环境下的死锁检测通信开销较大，实际应用中往往采用死锁预防

## 2.4 同步与互斥

## 1. 同步与互斥的基本概念

## ①临界资源

○临界资源（critical resource）：一次只能为一个进程所用的资源

○临界资源既可以是硬件资源，如打印机、磁带机等，也可以是软件资源，如共享变量、文件等

②临界区

while(true){
    entry section; //进入区
    critical section; //临界区
    exit section; //退出区
    remainder section; //剩余区

○临界区：访问临界资源的一段代码

○实现临界区互斥必须遵循的原则：

○空闲让进：临界区空闲时，可以允许一个请求进入临界区的进程立即进入临界区

○忙则等待：当已有进程进入临界区时，其他试图进入临界区的进程必须等待

○有限等待：对请求访问的进程，应保证能在有限时间内进入临界区，防止进程无限等待

○让权等待（原则上应遵循，但非必须）：当进程不能进入临界区时，应立即释放处理器，防止进程忙等待

## ③同步（直接制约）

○某些应用程序为了完成某项任务，会建立两个或多个进程，这些进程会为了完成同一任务而相互合作，进程间的直接制约关系就是源于它们之间的相互合作，该关系也可称为同步关系

## ④互斥（间接制约）

○多个程序在并发执行时，由于共享系统资源，如CPU、I/O设备等，这些并发执行的程序之间会形成相互制约的关系，对于像打印机、磁带机这样的系统资源，必须保证多个进程对其只能进行互斥访问，由此在这些进程间，形成了源于对该类资源共享的所谓间接相互制约关系，也可称之为互斥关系

## 2. 软件同步机制

## ①单标志法

//进程P0 //进程P1
while(turn!=0); //进入区 while(turn!=1); //进入区
critical section; //临界区 critical section; //临界区
turn = 1; //退出区 turn = 0; //退出区
remainder section; //剩余区 remainder section; //剩余区

## ○原理：

○单标志法设置一个公用整型变量turn，指示允许进入临界区的进程编号：

○turn=0时允许进程P0进入临界区

○turn=1时运行进程P1进入临界区

退出临界区时将临界区使用权赋予另一进程（Pi退出临界区时，令turn=j）

## ○特点：

○两个进程必须交替进入临界区，若一个进程不再进入临界区，则另一个进程也无法进入临界区

○违背“空闲让进”准则

## 2.4 同步与互斥

## 1. 同步与互斥的基本概念

## ①临界资源

○临界资源（critical resource）：一次只能为一个进程所用的资源

○临界资源既可以是硬件资源，如打印机、磁带机等，也可以是软件资源，如共享变量、文件等

②临界区

while(true){
    entry section; //进入区
    critical section; //临界区
    exit section; //退出区
    remainder section; //剩余区

○临界区：访问临界资源的一段代码

○实现临界区互斥必须遵循的原则：

○空闲让进：临界区空闲时，可以允许一个请求进入临界区的进程立即进入临界区

○忙则等待：当已有进程进入临界区时，其他试图进入临界区的进程必须等待

○有限等待：对请求访问的进程，应保证能在有限时间内进入临界区，防止进程无限等待

○让权等待（原则上应遵循，但非必须）：当进程不能进入临界区时，应立即释放处理器，防止进程忙等待

③同步（直接制约）

○某些应用程序为了完成某项任务，会建立两个或多个进程，这些进程会为了完成同一任务而相互合作，进程间的直接制约关系就是源于它们之间的相互合作，该关系也可称为同步关系

## ④互斥（间接制约）

○多个程序在并发执行时，由于共享系统资源，如CPU、I/O设备等，这些并发执行的程序之间会形成相互制约的关系，对于像打印机、磁带机这样的系统资源，必须保证多个进程对其只能进行互斥访问，由此在这些进程间，形成了源于对该类资源共享的所谓间接相互制约关系，也可称之为互斥关系

## 2. 软件同步机制

①单标志法

//进程P0 //进程P1
while(turn!=0); //进入区 while(turn!=1); //进入区
critical section; //临界区 critical section; //临界区
turn = 1; //退出区 turn = 0; //退出区
remainder section; //剩余区 remainder section; //剩余区

## ○原理：

○单标志法设置一个公用整型变量turn，指示允许进入临界区的进程编号：

$\bigcirc$ turn=0时允许进程P0进入临界区

○turn=1时运行进程P1进入临界区

退出临界区时将临界区使用权赋予另一进程（Pi退出临界区时，令turn=J）

○特点:

○两个进程必须交替进入临界区，若一个进程不再进入临界区，则另一个进程也无法进入临界区

○违背“空闲让进”准则

## ②双标志先检查法

```txt
//进程P0 //进程P1
while(flag[1]); //进入区 while(flag[0]); //进入区
flag(0)=true; //进入区 flag[1]=true; //进入区
critical section; //临界区 critical section; //临界区
flag[0]=false; //退出区 flag[1]=false; //退出区
remainder section; //剩余区 remainder section; //剩余区
```

## ○原理：

○设置一个布尔型数组fleg[2]，用来标记各个进程想进入临界区的意愿，flag[I]=true表示PI想要进入临界区

$\bigcirc$ PI进入临界区前，先检查对方是否想进入临界区，若想，则等待，否则，将fleg(I)置为true后，再进入临界区

○当PI退出临界区时，将flag[1]置为false

## ○特点：

○两个进程无需交替进入临界区

○两个进程可能同时进入临界区

## ○违背“空闲让进”准则—违背“忙则等待”准则

## ③双标志后检查法

```javascript
//进程P0 //进程P1
flag[0]=true; //进入区 flag[1]=true; //进入区
while(flag[1]); //进入区 while(flag[0]); //进入区
critical section; //临界区 critical section; //临界区
flag[0]=false; //退出区 flag[1]=false; //退出区
remainder section;//剩余区 remainder section;//剩余区
```

## ○原理：

○设置一个布尔型数组flag[2]，用来标记各个进程想进入临界区的意愿，flag[i]=true表示Pi想要进入临界区

○先设置自己的标志，再检查对方的标志，若对方标志为true则等待，否则进入临界区

## ○特点:

○如果两进程都改好标志再判断while的话，会造成都想进入临界区而进不去的局面，导致“饥饿”现象

○违背“有限等待”准则

## ④Peterson算法

```javascript
//进程P0 //进程P1
flag[0]=true; flag[1]=true;
turn=1; turn=0;
while(flag[1]&&turn==1); while(flag[0]&&turn==0);
critical section; critical section;
flag[0]=false; flag[1]=false;
remainder section; remainder section;
```

## ○原理：

○结合了单标志法和双标志后检查法的思想，利用flag[]解决互斥访问问题，再利用turn解决饥饿问题

○若双方都争着进入临界区，则可让进程将进入临界区的机会让给对方

○每个进程进入临界区之前，设置自己的flag标志，在设置允许进入turn标志，之后，再同时检测对方的flag和turn，以保证双方同时要求进入临界区时，只允许一个进程进入

## ○特点：

○遵循了“空闲让进”“忙则等待”“有限等待”三个准则，未遵循“让权等待”准则

○是几种软件算法里最好的，但依然不够好

## 3. 硬件同步机制

## ①关中断

关中断；  
临界区；  
开中断；

○关中断后，进程在临界区执行期间，计算机系统不响应中断，从而不会引发调度，也就不会发生进程或线程切换，从而实现互斥

○缺点：

○滥用关中断权利可能导致严重后果

○关中断时间过长会影响系统效率，进而限制CPU交叉执行程序的能力

○关中断方法不适用于多CPU系统，因为在一个CPU上进行关中断并不能防止进程在其他CPU上执行相同的临界区代码

## ②Test-and-Set指令

```c
boolean TestAndSet (boolean *lock) {
    boolean old;
    old = *lock;    //old 用来存放lock 的旧值
    *lock = true;    //无论之前是否已加锁，都将lock 置为true 1返回lock 的旧值
    return old;    //返回 lock 的旧值
}
while TestAndset (&lock);    //加锁并检查
进程的临界区代码段；
lock = false;    //解锁
进程的其他代码；
```

○这条指令可以被看作一个函数，其执行过程是不可分割的，即一条原语

○lock有两种状态：

○当lock=false时，表示该资源空闲

○当lock=true时，表示该资源正在被使用

○进程在进入临界区之前，先用TS指令检查lock值：

○若为false，表示没有进程在临界区，可以进入，并将lock设置为true（加锁），使任何进程都不能进入临界区○若为true，则表示有进程在临界区，进入循环等待，直到当前访问临界区的进程退出时解锁（将lock设置为false）

○暂时无法进入临界区的进程会占用CPU循环执行TS指令，因此不能实现“让权等待”

@ewap指令

```txt
4648 SWND (BID015W 43, boolean +6) (
    boolown temp;
    temp = +b;
    +b = +b;
    +b = temp;
)
do {
    key=TRUE;
    do {
    swap(&lock, &key);
    }while(key!=FALSE);
    临界区操作；
    lock=FALSE;
```

O为每个临界资源设置一个全局的布尔变量lock，其初值为false，在每个进程中再设置一个局部的布尔变量key，使用swap指令与lock进行数值交换，以此来循环判断lock的取值

○只有当key为false时，进程才可以进行临界区操作

○这种方法也会造成访问进程不断进行测试，处于“忙等”状态，不符合“让权等待”原则

## 4. 信号量机制

①整型信号量

wait(S){
    while (S<=0);
    S--;
}
signal(S){
    S++;
}

○整型信号量定义为一个用于表示资源数目的整型量S

○除初始化外，仅能通过两个标准的原子操作来访问，即wait(S)和signal(S)，或者称为P操作和V操作

Owait(S)操作，只要信号量 $S <= 0$ ，就会不断地进行测试，所以并未遵循“让权等待”准则，使进程处于忙等状态

## ②记录型信号量

```txt
typedef struct {
    int value;
    struct process +L;
} semaphore;
```

○记录型信号量机制是一种不存在忙等现象的进程同步机制，但在采取了“让权等待”策略后，又会出现多个进程等待访问同一临界资源的情况

○需要一个用于代表资源数目的整型变量value外，以及一个进程链表指针L，用于链接上述所有等待进程

○wait(S)操作：

```txt
void wait (semaphore S) { 相当于申请条件
    s, value--;
    if(S, value<0){
    add this process to S.L
    block (S.L);
    }
}
```

## ○signal(S)操作:

```txt
void signal (semaphore S) { //相当于释放资源
    S.value++;
    if(S.value<=0){
    remove a process P from S.L;
    wakeup(P);
    }
}
```

○当S<0时，说明当前有|S|个进程正在等待进入临界区

## ③利用信号量实现进程互斥

semaphore mutex=1  
```javascript
PA(){ while(1){ wait(mutex); 临界区; signal(mutex); 剩余区; }   
PB(){ while(1){ wait(mutex); 临界区; signal(mutex); 剩余区; }
```

○设置一个互斥信号量mutex=1，然后把各进程访问临界资源的临界区放在wait(mutex)和signal(mutex)之间

## ④利用信号量实现进程同步

```txt
semaphore S=0
PC() {
    先穿袜子；
    signal(S);
}
PD() {
    wait(S);
    再穿鞋；
}
```

○设置一个同步信号量S=0，让需要先执行的语句signal(S)，后执行的wait(S)

## 5. 管程机制

![](images/p06_02a505080b32665535dcb7e82be61633fa1527c3da5ebcc55b748bda9e9a7857.jpg)

## ①管程的定义

○组成：

○管程的名称

○局部于管程内部的共享数据结构说明

○对该数据结构进行操作的一组过程（或函数）

○对局部于管程内部的共享数据设置初始值的语句

○信号量机制虽然功能上方便又有效，但是每个需要访问临界资源的进程都必须自备同步操作wait()和signal()，这样的话大量同步操作分散在各个进程中，管理麻烦的同时还可能死锁，所以产生了新的进程同步工具管程

○一个管程定义了一个数据结构和能被并发进程（在该数据结构上）所执行的一组操作，这组操作能同步进程和改变管程中的数据

○所有进程访问临界资源时，都只能通过管程间接访问

○管程每次只准许一个进程进入管程，执行管程内的过程，从而实现进程互斥

②条件变量

○管程中的wait操作会在满足特定条件（如有可用资源）之前将进程挂起；管程中的signal操作会唤醒正在等待该条件的一个（或所有）进程，所以wait和signal操作都不修改资源状态，而是仅仅改变进程等待状态

但是仅有上述同步工具是不够的，考虑一种情况：当一个进程调用了管程，在管程中运行时被阻塞或挂起，直到阻塞或挂起的原因解除，而在此期间，如果该进程不释放管程，则其他进程就会因无法进入管程而被迫进行长时间的等待。为了解决这个问题，引入了条件变量condition

○一个进程被阻塞或挂起的条件（原因）可以有多个，因此在管程中设置了多个条件变量，且对这些条件变量的访问只能在管程中进行

○管程中对每个条件变量都须予以说明，其形式为：condition x，y:

○对条件变量的操作仅仅是wait和signal，因此条件变量也是一种抽象数据类型，每个条件变量均保存了一个链

表，用于记录因该条件变量而阻塞的所有进程，同时提供的两个操作可表示为x.wait和x.signal:

x.wait: 如果正在调用管程的进程因x条件需要而被阻塞或挂起，则调用x.wait将自己插入，到x条件的等待队列上，并释放管程，直到x条件变化，此时其他进程可以使用该管程

x.signal: 如果正在调用管程的进程发现x条件发生了变化，则调用x.signal，重新启动一个因x条件而阻塞或挂起的进程，如果存在多个这样的进程，则选择其中的一个；如果没有，则继续执行原进程，而不产生任何结果。这与信号量机制中的signal操作不同，因为后者总是要执行 $s = s + 1$ 操作，所以总会改变信号量的状态

![](images/p06_974db0f695756a0659974d37cfccdef2ae2d85825414542b02185266f603a1c8.jpg)

## 2.5 经典同步问题

<table><tr><td colspan="2">互斥关系</td></tr><tr><td>进程AP(互斥信号量);临界区V(互斥信号量);</td><td>进程BP(互斥信号量);临界区V(互斥信号量);</td></tr></table>

<table><tr><td colspan="2">先A后B</td></tr><tr><td colspan="2">同步关系</td></tr><tr><td>进程A</td><td>进程B</td></tr><tr><td>操作</td><td>P(同步信号量);</td></tr><tr><td>V(同步信号量);</td><td>操作</td></tr></table>

## 1. 生产者-消费者

## ○背景：

○一组生产者进程和一组消费者进程共享一个初始空，大小n的缓冲区

○缓冲区不满时，生产者才能把消息放入缓冲区，否则必须阻塞

○缓冲区不空时，消费者才能从缓冲区中取出消息，否则必须等待生产者将消息放入缓冲区后将其唤醒

○缓冲区是临界资源，必须互斥访问

## ○信号量设置：

○设置一信号量full表示缓冲区中装了产品的个数，若full=0则缓冲区为空，消费者阻塞

○设置一信号量full表示缓冲区中装了产品的个数，若full=0则缓冲区为空，消费者阻塞

○利用互斥信号量mutex=1实现对缓冲池的互斥使用

## ○PV代码：

![](images/p06_27d1a269056bb34ede4992fce399ccaf608f5617f06ec2ab452ce7975b3119c7.jpg)

## BOK408-操作系统知识点速查手册

## 2. 读者-写者

○背景：

○允许多个读者可以同时对文件进行读操作

○只允许一个写者往文件中写信息

○任意一个写者在完成写操作之前不允许其他读者或写者工作

○写者执行写操作前，应让已有读者和写者全部退出

○信号量与变量设置：

○读者之间不互斥，但是需要读者走完了才能让写者进入，需要一个计数器变量count记录读者数量

虽然oount计数器不必是信号量，但是对count的访问必须互斥进行，否则可能会造成count的数值不对，所以还需要利用互斥信号量mutex=1实现互斥访问count

○利用互斥信号量rw=1实现写者和读者、写者和写者之间的互斥

OPV代码：

○读相对优先，可能造成写者饥饿：

```txt
semaphore mutex=1; //用来实现互斥访问count
semaphore rw=1; //实现写者和其他人的互斥
int count=0; //记录一下当前读者数量，不为0就不准写者进

writer(){
    while(1){
    P(rw);
    writing;
    V(rw);
    }
}

reader(){
    while(1){
    P(mutex);
    if(count == 0){
    P(rw);
    }
    count++;
    V(mutex);
    reading;
    P(mutex);
    count--;
    if(count == 0){
    V(rw);
    }
    V(mutex);
    }
}
```

○实现写者公平排队：可以通过增加一个互斥信号量w来解决，写进程写之前先P(w)试图排队，读进程进入读的状态之前，先后对w进行PV操作，这样已有读者的情况下来了写者和更多读者，读者的数量会慢慢减少，最后让写者成功进入临界区，完成后才让后续的读者进程有资格读文件

```javascript
semaphore mutex=1; //用来实现互斥访问count
semaphore rw=1; //实现写者和其他人的互斥
int count=0: //记录一下当前读者数量，不为0就不准写者进
semaphore w=1; //实现写者公平排队

writer(){
    while(1){
    P(w);
    P(rw);
    writing;
    V(rw);
    V(w);
    }
}

reader(){
    while(1){
    P(w);
    P(mutex);
    if(count== 0){
    P(rw);
    }
    count++;
    V(mutex);
    V(w);
    reading;
    P(mutex);
    count--;
    if(count == 0){
    V(rw);
    }
    V(mutex);
    }
}
```

# BOK408-操作系统知识点速查手册

## 3. 哲学家进餐

○背景：

○有五个哲学家共用一张圆桌，分别坐在周围的五张椅子上，在圆桌上有五只楔子，他们的生活方式是交替的进行思考和进餐

○一个哲学家进行思考，饥慓时就试图散左右最靠近他的筷子，只有在他拿到两只筷子时才能进餐

○进餐完毕就放下幌子继续患考

OPV代码：

○解决死锁方案1：限制至多只允许有n-1位哲学家同时去拿左边的筷子，最终能保证至少有一位哲学家能够进餐。

并且能释放出他用过的两根筷子，从而使更多的哲学家能够进餐

```c
semaphore count=4; //限制只有n-1个哲学家就餐
semaphore chopsticks[5]=(1,1,1,1,1);
philosopher () (//第4个哲学家
    while(1){
    P(count); //来的僧的哲学家暂时吃不到饭
    P(chopsticks[11): //先拿左边筷子
    P(chopsticks[(1+1)%5]); //两拿右边筷子
    eat;
    V(chopsticks[1); //放下左边筷子
    V(chopsticks[(1+1)%5]): //放下右边筷子
    V(count); //财督结束
    }
    }
```

○解决死锁方案2：仅当哲学家的左、右两只筷子均可用时，才允许他拿起筷子进餐

```txt
semaphore chopsticks [5] = {1,1,1,1,1} : //初始化五根筷子
semaphore mutex=1; //筷子同时可用时才会拿
Pi(){
    while(1){
    P (mutex) ; //取筷子之前P互斥信号量，取不到筷子后面人也别取了
    P (chopstick [il) ; //取左筷子
    P (chopsticki (i+1) %5] ) ; //取右筷子
    V (mutex) ; //释放互斥信号量
    eat;
    V (chopstick [i]) ; //释放左筷子
    V (chopstick [ (i+1) %5] ) ; //释放右筷子
    think;
    }
    }
```

○解决死锁方案3：奇数号哲学家先拿左筷子，然后拿右筷子；偶数号哲学家相反，这样最后总会有一位哲学家能获得两只筷子而进餐

```txt
semaphore chopsticks[5] = {1, 1, 1, 1, 1};
philosopher () { // 第i个哲学家
    while(1){
    if(i%2 == 0){
    P(chopsticks[(i+1)%5]); // 偶数位的哲学家拿右边的筷子
    P(chopsticks[i]);
    eat;
    V(chopsticks[i]);
    V(chopsticks[(i+1)%5);
    }
    if(i%2 == 1){
    P(chopsticks[i]); // 奇数位的哲学家拿左边的筷子
    P(chopsticks[(i+1)%5];
    eat;
    V(chopsticks[i]);
    V(chopsticks[(i+1)%5];
    }
}
```

## 2.6 死锁

## 1. 死锁的概念

## ①死锁的定义

○如果一组进程中的每个进程都在等待仪由该组进程中的其他进程才能引发的事件发生，那么该组进程是完稿的

## ②死犊产生的必要条件

互斥条件：

○一段时间内，某资源只能被一个进程占用。

○如果此时还有其他进程请求该资源，则请求进程只能等待，直至占有该资源的进程用毕释放○借索与保持条件：

○进程已经占有了至少一个资源，但又提出了新的资源请求，而该被请求的资源已被其他进程占有，此时请求进程被阻塞，同时其对自己已占有的资源保持不放

○不可抢占条件：

○进程已获得的资源在未使用完之前不能被抢占，只能在进程使用完时由其自己释放

○循环等特条件：

○该条件指在发生死锁时，必然存在一个“进程—资源”循环链，即进程集合 $(P_{0}, P_{1}, P_{2}, \ldots, P_{n})$ 中的 $P_{0}$ 正在等待已被 $P_{1}$ 占用的资源， $P_{1}$ 正在等待已被 $P_{2}$ 占用的资源，……， $P_{n}$ 正在等待已被 $P_{0}$ 占用的资源

## ③死锁的处理方法

○采用某个协议来预防或避免死锁，确保系统永远不会进入死锁状态：死锁避免、死锁预防

允许系统进入死锁状态，但是会检测它，然后恢复：死锁检测、死锁解除

○完全忽略这个问题，并假设系统永远不会出现死锁

## 2. 死锁预防

## ①破坏互斥条件

○若将只能互斥使用的资源改造为允许共享使用，则系统不会进入死锁状态，但有些资源根本不能同时访问，如打印机等临界界资源只能互斥使用，所以破坏互斥条件而预防死锁的方法不太可行，而且为了系统安全，很多时候还必须保护这种互斥性

## ②破坏不可剥夺条件

○当一个已经保持了某些不可抢占资源的进程提出新的资源请求而不能得到满足时，它必须释放已经保持的所有资源，待以后需要时再重新申请，这意味着进程已占有的资源会被暂时释放，或者说是被抢占了，从而破坏了“不可抢占”条件

○该方法实现起来比较复杂，且需要付出很大的代价，因为一个不可抢占的资源（如打印机、刻录机等）在使用一段时间后被抢占，可能会造成进程前一阶段工作的失效，即使是采取了某些防范措施，也会使进程前后两次运行的信息不连续

○这种策略还可能会因为反复地申请和释放资源，致使进程的执行被无限期地推迟，这不仅延长了进程的周转时间，而且也增加了系统开销，降低了系统吞吐量

## ③破坏请求并保持条件

\- 为了能够破坏“请求和保持”条件，系统必须保证做到：当一个进程在请求资源时，它不能持有不可拖占资源
- 第一种协议：

○内容：

○所有进程在开始运行之前，必须一次性地申请其在整个运行过程中所需的全部资源

○若系统有足够的可分配资源，则可把其需要的所有资源分配给它，这样该进程在整个运行期间便不会再提出资源要求，从而破坏了“请求”条件

\- 系统在分配资源时，只要有一种资源不能满足进程的要求，则即使所需的其他资源都空闲也不分配给该进程，而是让其等待，由于该进程在等待期间未占有任何资源，从而破坏了“保持”条件，可以预防死锁
- 优点：

○简单、易行、安全

○缺点：

○资源被严重浪费，严重地降低了资源利用率：进程在开始运行时，就会一次性地占用整个运行过程所需的全部资源，其中有些资源可能仅在运行初期或运行快结束时才会使用，甚至根本不使用

○进程经常会发生饥饿现象：仅当进程在获得其所需的全部资源后才能开始运行，所以可能由于个别资源长期被其他进程占用，等待该资源的进程迟迟不能开始运行，例如，个别资源（如打印机）有可能仅在进程运行到最后时才需要

○第二种协议：

○内容:

○允许一个进程只获得运行初期所需的资源后，便开始运行

○进程运行过程中逐步释放已分配给自己的、且已用毕的全部资源，然后再请求新的所需资源

○改善了第一种协议的缺点，能使进程更快地完成任务，提高设备的利用率，还可减少进程发生饥饿现象的概率

## ④破坏循环等待条件

○对系统的资源进行线性排序，规定每个进程必须按照序号递增的顺序请求资源，若拥有高序号资源以后又想要低序号资源，则需要释放掉所有高序号资源，再申请低序号资源，这样就破坏了“循环等待”的条件

## 3. 死锁避免

## ①系统安全状态

○安全状态：如果系统能按某种进程推进顺序为每个进程分配其所需资源，满足每个进程对资源的最大需求，使每个进程都可顺利地完成，这样的进程推进顺序(P1，P2...Pn)称为安全序列

○避免死锁的实质在于，使系统在进行资源分配时不进入不安全状态

○如果系统无法找到这样一个安全序列，则称系统处于不安全状态

○当系统进入当不安全状态后，可能进入死锁状态

○并非所有不安全状态都必然转为死锁状态

```txt
○Need[i, j] = Need[i, j] - Request[i];
```

## ②银行家算法

○需要的4个数据结构：

○利用资源向量Available：一个含有m个元素的数组，记录m类可利用资源的数目，其初值是系统中所配置的该类全部可用资源的数目，数值随着资源的分配回收动态改变

○最大需求矩阵Max：一个n\*m的矩阵，定义了系统中n个进程每个进程对m类资源的最大需求

○分配矩阵Allocation：一个n\*m的矩阵，记录了系统中每一类资源当前已分配给每一进程的资源数

○需求矩阵Need：一个n\*m的矩阵，表示每一个进程还需要的各类资源数

$$
\text { Need } [ i, j ] = \text { Max } [ i, j ] - \text { Allocation } [ i, j ].
$$

○进程传来请求向量Request，若Request[J]=K，表示进程P需要K个R类型的资源。系统按以下步骤检查：

○1.若Request[j]≤Need[1, j], 转向步骤2; 否则认为出错, 因为所需要的资源数超过所宣布最大值

○2.若Request[i]≤Available[j]，转向步骤3；否则表示没有足够资源，进程需等待

○3.系统试探着把资源分给进程，并修改数值：

```javascript
○ Available[J] = Available[J] - Request[J];
```

\- 4.系统执行安全性算法，检查此次资源分配后系统是否处于安全状态，若安全则正式分配；否则将本次试探分配

作废，恢复原来资源分配状态，让进程等待

## ③安全性算法

○系统所执行的安全性算法可描述如下：

○1.设置两向量：

○工作向量Work：表示系统可提供给进程继续运行所需的各类资源数目，它含m个元素，执行安全算法开始时，Work=Available

○Finish：表示系统是否有足够的资源分配给进程，使之运行完成，开始时先做Finish[i]=false，当有足够资源分配给进程时，再令Finish[i]=true

○2.从进程集合中找到一个能满足以下条件的进程，找到则执行步骤3，否则执行步骤4：

```txt
○Finish[i] = false
```

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\bigcirc$ Need[i, j] $\leqslant$ Work[j]
</div>

○3.进程Pi获得资源后，可顺利执行直至完成，并释放出分配给它的资源，应执行：

```txt
○Work[j]=Work[j] + Allocation[i, j]
```

```txt
○Finish[i] = true
```

○去第2步

○4.如果所有进程的Finish[i] = true都满足，则表示系统处于安全状态，否则处于不安全状态

## 4. 死锁检测和解除

①死锁检测

![](images/p06_75c9f4c72e07f9af777048b01bb87b05e4b8f90754410c110068250d385579df.jpg)

![](images/p06_b1939ef115ddf1d48541057a73f92ac90211999f71034bd2b084f48614b26e4c.jpg)

![](images/p06_ba4d1cd63347051c49b4f581f5abd9b3c9c5f4177c79cc5e71485552ec6216df.jpg)

○资源分配图：资源分配图是由一组结点N和一组边E组成的一个对偶 $G=(N,E)$ ，把N分为两个互斥子集，一组进程节点P和一组资源节点R，每一个边都连着P和R中的一个结点，P指向R的是资源请求边，R指向P的是资源分配边

○通过简化资源分配图可以检测系统所处的某状态是否为死锁状态：

○在资源分配图中找出一个既不阻塞又非独立的进程节点Pi：在顺利的情况下，Pi可获得所需资源而继续运行，直至运行完毕再释放其所占有的全部资源，这相当于消去Pi的请求边和分配边，使之成为孤立的节点

$\bigcirc P_{1}$ 释放资源后，便可使 $P_{2}$ 获得资源而继续运行，直至 $P_{2}$ 完成后释放出它所占有的全部资源

○在进行一系列的简化后，若能消去图中所有的边，使所有的进程节点都成为孤立的节点，则称该图是可完全简化的；若不能通过任何过程使该图完全简化，则称该图是不可完全简化的

○死锁定理：S状态为死锁状态的充分条件是当且仅当S状态的资源分配图是不可完全简化的，该条件被称为死锁定理

## ②死锁解除

○资源剥夺法：

○挂起某些死锁进程，并抢占它的资源，将这些资源分配给其他的死锁进程

○应防止被挂起的进程长时间得不到资源而处于资源匮乏的状态

○撤销进程法：

○强制撤销部分、甚至全部死锁进程，并剥夺这些进程的资源

○撤销的原则可以按进程优先级和撤销进程代价的高低进行

○这种方式实现简单，但付出的代价可能很大，因为有些进程可能已经接近结束，一旦被终止，以后还得从头再来○进程回退法：

○让一个或多个死锁进程回退到足以避免死锁的地步，进程回退时自愿释放资源而非被剥夺

○要求系统保持进程的历史信息，设置还原点

## 3 内存管理

## 3.1 程序的装入与链接

![](images/p06_fb2c34ce0aca7d575d58a378329077c2ebc30210351259996ad0d86fd3ce92d9.jpg)

## 1. 装入

①绝对装入

○实现知道程序将驻留在内存的什么位置

○程序中的虚拟地址和实际物理地址完全相同

○只适用于单道程序环境

②可重定位装入（静态地址重定位）

○根据内存当前的情况，将装入模块装入到内存的适当位置

○装入时对地址进行重定位，即完成虚拟地址到物理地址的映射

○地址变换在装入时一次性完成，以后不再改变，因此程序运行时不能在内存中移动位置

○适用于固定分区分配

③动态运行时装入（动态地址重定位）

○在程序执行过程中进行地址变换，每次访问存储单元时才将虚拟地址转换为物理地址

○为了使地址转换不影响指令的执行速度，需要重定位寄存器的支持

○程序在内存中不必是连续的，一个程序可分为若干个目标模块，分别装入不相邻的存储区域

○适用于动态分区分配、基本分页、基本分段、段页式、请求分页、请求分段、请求段页式

![](images/p06_991c4ef77ac66d199db7ac8a4b6fccf6c13fe6ab7194cb2f65d70fbb9974d58d.jpg)  
静态重定位

![](images/p06_e4719b9aab2b60f0b6f97137cc03657f64ca1d6deff3c5cc4260a4f66e04515f.jpg)  
动态重定位

## 2. 链接

## ①静态链接

![](images/p06_653af1967650725eb0fc08f5281d355165097644940ea92a4032118f6159b708.jpg)  
目标模块

![](images/p06_7d251d9acb3b3406aa45928d7824ce4649ffd98d9bda47b8184b0b1d9de3551a.jpg)  
装入模块

○在程序运行之前，先将各目标模块及它们所需的库函数，链接成一个完整的装入模块，以后不再拆开

②装入时动态链接

○将用户源程序编译后所得到的一组目标模块，在装入内存时，采用边装入边链接的链接方式

○一个一个地将目标模块装入，若发生调用则找出对应外部模块，与目标模块链接并装入

③运行时动态链接

○在程序执行中根据需要动态地将库函数加载到内存中和目标模块进行链接

○对目标模块的链接推迟到运行时进行，某些发生调用，但实际不运行的外部模块都不装入也不链接

## 3.2 内存的分配

## 1. 内存管理的基本概念

①内存管理的主要功能

○内存空间的分配与回收

○地址转换

○内存空间的扩充

○内存共享

○存储保护

## ②逻辑地址与物理地址

○逻辑地址：

○编译后，每个目标模块都从0号单元开始编址，这就是目标模块的相对地址（逻辑地址）

○当链接程序将各个模块连接成一个完整的可执行目标程序时，链接程序顺序依次按各个模块的相对地址构成统一的从0号单元开始编址的逻辑地址空间（虚拟地址空间）

$\bigcirc$ 程序看到和使用的地址都是逻辑地址，由OS在背后按照内存管理方式进行逻辑地址到物理地址的转换 $\bigcirc$ 物理地址：

○内存中物理单元的地址，它是地址转换的最终地址

○程序在运行时执行指令和访问数据，最后都要通过物理地址从主存中存取

○地址重定位：将逻辑地址转为物理地址

## ③内存保护

OCPU中设置一对上下限寄存器：

○分别记录用户进程在主存中的上下限地址，CPU每次要访存的时候都和寄存器对比检查一下有没有越界○采用重定位寄存器和界地址寄存器（界限寄存器）进行越界检查：

○重定位寄存器中存放的是最小的合法物理内存地址（基地址）

○界地址寄存器中存放的是合法范围的大小（界限地址）

○CPU硬件对用户态下产生的物理地址与寄存器的地址进行比较，即判断“基地址≤物理地址＜（基地址+界限地址）”是否成立

![](images/p06_c5d138f4f03eae197f647f910a8bc709406242853667f6e389a960cee749ca46.jpg)

## ④内存共享

![](images/p06_2b97eca3d418704db89ae5eb84029b394e94fa9f7eb96db46e3616cdff57ed93.jpg)

○不是所有的进程内存空间都适合共享，只有那些只读的区域才能共享

○允许多个进程同时访问但不允许被任何进程修改的代码称为可重入代码（纯代码），这种代码适合共享

## 2. 连续分配管理方式

## ①单一连续分配

## ○单道程序环境

○内存分为系统区和用户区：

○系统区仅供OS使用，它通常放在内存的低址部分

○用户区内存中，仅装有一道用户程序，即整个内存的用户区由该程序独占

## ②固定分区分配

○固定分区分配可用于多道程序系统的存储管理方式，但由于每个分区的大小固定，必然会造成存储空间的浪费，因而现在已很少将它用于通用的OS中

○分区划分：

○分区大小相等：

○所有的内存分区大小相等

○缺乏灵活性，当程序太小时，会造成内存空间的浪费；当程序太大时，一个分区又装不下程序，导致其无法运行

○分区大小不等：

○将存储器划分为若干个大小不等的分区

○可把内存划分成含有多个小分区、适量的中等分区及少量的大分区，这样便可根据程序的大小，为之分配适当的分区

○内存分配：

<table><tr><td>分区号</td><td>分区大小(KB)</td><td>分区起始地址(K)</td><td>分区状态</td></tr><tr><td>1</td><td>12</td><td>20</td><td>已分配</td></tr><tr><td>2</td><td>32</td><td>32</td><td>已分配</td></tr><tr><td>3</td><td>64</td><td>64</td><td>已分配</td></tr><tr><td>4</td><td>128</td><td>128</td><td>已分配</td></tr></table>

<table><tr><td>分区起始地址(K)</td><td>GS</td></tr><tr><td>20</td><td>作业A</td></tr><tr><td>32</td><td>作业B</td></tr><tr><td>64</td><td>作业C</td></tr><tr><td>128</td><td></td></tr><tr><td>...</td><td></td></tr><tr><td>256</td><td></td></tr></table>

○为了便于内存的分配，通常将分区按其大小进行排队，并为之建立一张固定分区使用表，其中包括每个分区的起始地址、大小及状态（是否已分配）

○当有一用户程序要装入时，由内存分配程序依据用户程序的大小检索该表，从中找出一个能满足要求的、尚未分配的分区，将之分配给该程序，然后将该表项中的状态置为已分配

○若未找到大小足够的分区，则拒绝为该用户程序分配内存

## ③动态分区分配

○动态分区分配中的数据结构：

○空闲分区表:

<table><tr><td>分区号</td><td>分区大小(KB)</td><td>分区起始地址(K)</td><td>分区状态</td></tr><tr><td>1</td><td>50</td><td>85</td><td>空闲</td></tr><tr><td>2</td><td>32</td><td>155</td><td>空闲</td></tr><tr><td>3</td><td>70</td><td>275</td><td>空闲</td></tr><tr><td>4</td><td>60</td><td>532</td><td>空闲</td></tr><tr><td>...</td><td>...</td><td>...</td><td>...</td></tr></table>

○系统中设置一张空闲分区表，记录每个空闲分区的情况

○每个空闲分区占用一个表目，表目中包括分区号、分区大小和分区起始地址等数据
○空闲分区链：

![](images/p06_3d17c240582af3c639d248fa6cf52a19d4a2c5cb206bbb20452fccdaf82ecf61.jpg)

○为了实现对空闲分区的分配和链接，在每个分区的头部，设置一些用于控制分区分配的信息和链接各分区所用的前向指针，在每个分区的尾部则设置一个后向指针

○通过前、后向指针可将所有的空闲分区链接成一个双向链，为了检索方便，在分区尾部重复设置状态位和分区大小表目

○当分区被分配出去以后，把状态位由0改为1，此时前后指针无意义

○动态分区分配算法：

首次适应算法：空闲分区按照地址递增次序排列，每次分配内存，顺序查找第一个能满足大小的空闲分区，分配给作业

邻近适应算法（循环首次适应算法）：相比于首次适应，改为分配内存时从上次查找结束的位置开始继续查找

○最佳适应算法：空闲分区按照容量递增排列，每次分配内存的时候找到最小的且能满足大小的空闲分区

○最坏适应算法：空闲分区按照容量递减的次序排列，每次分配内存的时候找最大的空闲分区分配

紧凑前

## ○侠律系统：

○所有分区均为2的k次幂，k是正整数

○所有相同大小的空间分区，为它们单独设立一个空间分区双向键表

○需要给进程分配大小为n的空间时，先计算 $2^{j-1} < n \leq 2^{j}$ ，在分区大小为 $2^{j}$ 的空闲分区链表中找，找到就分配

○ 我不到就在大小 $2^{[4-1]}$ 的空闲分区链表中找，如果找到，把该分区分成两个相同大小分区，称为一对伙伴，其中一个分区用于分配，再把另一个分区加入大小为 $2^{[1]}$ 的空闲分区链表中

○回收分区时也可能要进行多次合并

## 快速适应算法：

○在搜索可分配的空闲分区时分为两步：第一步是根据进程的长度，在索引表中找到能容纳它的最小空闲分区链表；第二步是从链表中取下第一块进行分配

○该算法在进行空闲分区分配时，不会对任何分区产生分割，因此能保留大的分区，满足对大空间的需求

优点是查找效率高，主要缺点在于为了有效合并分区，分区归还内存时的算法较复杂，系统开销较大

○算法在分配空闲分区时以进程为单位，一个分区只属于一个进程，因此在为进程所分配的一个分区中，或多或少地存在一定的浪费

## ④紧凑技术

![](images/p06_3795ab487c63034af5d5f9a9ee297edefb423f95bc032fa160a9a7a73c6382b8.jpg)

○连续分配方式的一个重要特点是，一个系统或用户程序必须被装入一个连续的内存空间，当一台计算机运行了一段时间后，它的内存空间将会被分割成许多小分区（碎片），而缺乏大的空闲空间，即使这些分散的许多小分区的容量总和大于要装入的程序，但由于这些分区不相邻接，也无法把该用户程序装入内存

○紧凑技术即将内存中的作业进行移动，使它们全都相邻接，这样把原来分散的多个小分区拼接成一个大分区的方法，称为紧凑

虽然紧凑能获得大的空闲空间，但也带来了新的问题，即经过紧凑后的用户程序在内存中的位置发生了变化，此时若不对程序和数据的地址加以修改（变换），则程序必将无法执行，所以在每次紧凑后，都必须对移动后的程序或数据进行重定位

$\cdots$ $\mathcal{G} =$ 操作系统知识点递查手册

## 3. 基本分页存储管理方式

①基本原理

○页面与页框：

![](images/p06_1f2cb156a1309b857810f732f8dc3e6c5b8995083404dec07a6ef720a271c044.jpg)  
分页存储下的内存

○分页存储管理将进程的地址空间分成若干个页，并为每页加以编号，从0开始

○相应地，也把内存空间分成若干个页框（物理块），同样也为它们加以编号，从0开始

○在为进程分配内存时，以页框为单位，将进程中的若干个页分别装入多个可以不相邻接的页框中

○页面和页框大小完全一致

○由于进程的最后一页经常装不满一块，进而形成了不可利用的碎片，称之为页内碎片  
○页面与页表项：

○页表项保存的是页号到页框号的映射

![](images/p06_8e1213aaac341c4a7065ad478dde57174f553883d87430f1294b391ed5f82a45.jpg)  
页表

○一个进程有多少页，页表里就有多少个页表项

○页表与页框：

○页表放在主存内核区，因为主存被划分为页框，因此页表就在页框里

![](images/p06_50e8711e3bbbf64747a91ddc10459d0b929732c85f6056142b6ceec22f5a7de1.jpg)  
○普通页表可以占多个页框，多级页表的每个页表最多只能占一个页框

## ②地址结构

分货绝烧车的绝处遗构（逻辑地址）御货电防失小4kW=2 $^{7}$ 瓦具有1M=2 $^{7}$ 司（曾设员（包据址）

内存  
![](images/p06_0196fbfdbbafd4c4fdd8ca741830eb5bea89fd1503af6e4bb536290e46b92f47.jpg)

○页考：用于指示要取的数据在哪一页

○位移量《页内偏移量》：用于指示敢出这一页的哪一个存储单元的数据

③页表和快表

![](images/p06_b571eb2b9cb3213e0778106cc31f3ab86befdab9c02203c7ef1c4ff8bf3b89dd.jpg)

○系统为每个进程建立了一张页面映射表，简称页表，通过查找页表就可以知道程序的某一页存在内存中哪个块

○页表大多驻留在内存中，系统中设置一个页表寄存器其存放页表在内存中的起始地址和页表长度，进程未执行时这两个数据放在PCB中，执行时才装入寄存器

○实际上页表通常不记录页号，而是隐含页表存在内存中

○每次需要取数据时：

○先在内存中的页表里取出块号

○照着块号算出地址以后再用物理地址访存取数据

○需要访问2次内存

○快表（TLB）：用以存放当前访问的那些页表项

○为提高命中率，快表大多采用全相联或组相联：

○全相联：TLB tag = 页表项对应的虚页号

○组相联：TLB tag = 虚页号的高位部分，第二部分作为TLB组索引

○设置快表后，每次需要取数据时：

○CPU给出地址后，取出页号，与TLB中页号进行比较

○若匹配成功可直接拿到块号拼成物理地址，随后拿着物理地址直接访问内存取数据

○如果快表里没找到页表项，则继续访问内存中的页表寻找，找到后把物理块号送去地址寄存器的同时，再将此页表项存入到快表中（如果快表已满，根据算法替换掉一个）

系统知识点遽警手册

④地址变换结构（含快表）

![](images/p06_5956cb0fd3b534acac910e2d2586c727927376268e4d2e993df1a58879a1157e.jpg)  
○进程要访问某个逻辑地址中数据时，分页地址变换机构会自动将地址分为页号和页内地址，再用页号去找页费

○在查页表之前，先用页号和页表长度比较，页号如果大于了页表长度，表示本次所访问的地址已超越进程地址空间，错误被发现后产生越界中断

○页表始址+页号\*页表项长度，得到该表项在页表中的位置（页表项长度就是页表中一个项目占用大小）

○拿到物理块号后装入物理地址寄存器中，再将有效地址寄存器中页内地址送入物理地址寄存器的块内地址字段，完成逻辑地址到物理地址的变换过程

## ⑤多级页表

![](images/p06_473a394dfd73b500fc9a0fc6026d3a8fcdc34b925df80d5e2dbbd8175c8fdf80.jpg)

O引入:

○页表非常大时要占用相当大的内存空间

○针对难以找到连续的大内存空间来存放页表的问题，可利用给页表再分页的方法，使每个页面的大小与内存页框的大小相同，并为它们编号

○地址结构：

<table><tr><td>页目录号</td><td>页号</td><td>页内偏移</td></tr></table>

○页目录号：用来指示在页目录表中的页表编号，从而拿到二级页表所在物理块地址

○页号：用来指引二级页表中的页表项

○页内偏移：取到页号对应的物理块号后，拼上页内偏移量即可拿到最终数据的物理内存地址

○页目录号有n位，则页目录有 $2^{n}$ 个表项，即一共有 $2^{n}$ 张二级页表

○页号有n位，则每张二级页表有 $2^{n}$ 个表项，即进程一共有 $2^{n}*2^{n}$ 个页面

○ 多级页表的每个页表最多都只能占一个页框（理论上顶级页表可以占多个页面，只要保证连续存储即可，但这违背了引入多级页表的初衷——不容易找到连续的空间存储较大的页表）

○顶级页表的页表项个数=二级页表的个数

## 4. 基本分段存储管理方式

## ①引入分段的目的

## ○方便编程：

○用户把自己的作业按照逻辑关系划分为若干个段，每个段都从0开始编址，并且有自己的名字和长度，因此，每序员访问的逻辑地址是由段名（段号）和段内偏移量（段内地址）决定的，这不仅可以方便程序员编程，也可使程序非常直观、更具可读性

## ○信息共享：

○实现对程序和数据的共享，是以信息的逻辑单位为基础的，例如，共享某个过程、函数或文件

○分页系统中的“页”只是存放信息的物理单位（块），并无完整的逻辑意义，一个可被共享的过程往往可能需要用数十个页面，这为实现共享增加了难度

○段可以是信息的逻辑单位，因此，可以为该被共享过程建立一个独立的段，这就极大地简化了共享的实现
○信息保护：

○信息保护同样是以信息的逻辑单位为基础的，而且经常以一个过程、函数或文件为基本单位进行保护

例如函数A仅允许进程执行，而不允读，更不允许写，那么只须在包含了函数A的这个段上标上只执行标志即可，但是在分页系统中，函数A可能要占用若干个页面，而且其中的第一个和最后一个页面还会装有其他程序段的数据，它们可能有着不同的保护属性，如可以允许进程读/写，这样就很难对这些页面实施统一的保护

○因此，分段存储管理方式能更有效和方便地实现对信息的保护功能

○动态链接：

○为了提高内存的利用率，系统只将真正要运行的目标程序装入内存，也就是说，动态链接在作业运行之前，并不是把所有的目标程序段都链接起来，当程序要运行时，首先将主程序和它立即需要用到的目标程序装入内存，即启动运行，而在程序运行过程中，当需要调用某个目标程序时，才将该段（目标程序）调入内存并进行链接

$\bigcirc$ 动态链接要求的是以目标程序（即段）为链接的基本单位，分段存储管理方式非常适用于动态链接 $\bigcirc$ 动态增长：

○在实际应用中，往往存在着一些段，尤其是数据段，在它们的使用过程中，由于数据量的不断增加，数据段会动态增长，相应地它所需要的存储空间也会动态增加

然而，对于数据段究竟会增长到多大，事先又很难确切地知道，很难采取预先多分配的方法解决问题，而分段存储管理方式则能较好地解决这一问题

## ②基本原理

![](images/p06_dbcbd1dbb95d15088e5e68155846e0315068279456416888ef5f7e128322942b.jpg)

![](images/p06_1f7208a5d351195a283720abdbf406d8797ed0d54f6dbc20eb95cf3f98409ccc.jpg)  
○从程序员的角度提出，为了方便编程，可将进程按照逻辑分段（段的大小不一致），不对主存做任何划分

![](images/p06_a34809f69c72e80392d6c0ac6c1aa40f9ebd5b4b767feccb4d99b54d71d449f3.jpg)

该地址允许一个作业最多有 $2^{16}$ 个段每个段最长 $2^{16}B$

○段号：用于指示要取的数据在哪一段

○段内地址（段内偏移量）：用于指示取出这一段的哪一个存储单元的数据

④段表

![](images/p06_79fce6ab2c8f52003f96a0cccff101d2753b7f545ef7b2c13d3cdc393d75489b.jpg)

○和页表的原理相同，需要为每个进程建立一张段映射表，简称段表

○每个段在表中均占有一个表项，其中记录了该段在内存中的起始地址和段的长度

⑤地址变换机构

![](images/p06_fff1c3cffb52762438fd26a31fff3252b52955a4e9d3972712d97883d6e835f5.jpg)

## ⑥分页和分段的主要区别

○页是信息的物理单位：

○采用分页存储管理方式是为了实现离散分配方式，以消减内存的外零头，提高内存的利用率，所以分页只是系统管理上的需要，完全是系统的行为，对用户是不可见的

○分段存储管理方式中的段则是信息的逻辑单位，它通常包含的是一组意义相对完整的信息，分段的目的主要在于能更好地满足用户的需要

○页的大小固定且由系统决定：

○在采用分页存储管理方式的系统中，在硬件结构上就把用户程序的逻辑地址划分为页号和页内地址两部分，也就是说该管理方式是直接由硬件实现的，因而在每个系统中只能有一种大小的页面

○段的长度则不固定，其取决于用户所编写的程序，通常由编译程序在对源程序进行编译时根据信息的性质来划分
○分页的用户程序地址空间是一维的：

○分页完全是系统的行为，故在分页系统中，用户程序的地址属于单一的线性地址空间，程序员只须利用一个标识符即可表示一个地址

○分段是用户的行为，故在分段系统中，用户程序的地址空间是二维的，程序员在标志一个地址时，既须给出段名，又须给出段内地址

## 5. 段页式存储管理方式

①基本原理

![](images/p06_2318a42c526786f6e04b66002214fdd9d4ddb7b4ba9ac81381a548566beffda1.jpg)

![](images/p06_61a36c28eb21be51cc386cceb063974576632b2b5463205c729ae806f7b698cb.jpg)

![](images/p06_584529c4dd143653892a1414993b646beb182e44c4af8947189d3a1ee8545f4e.jpg)  
○先将用户程序分成若干段，再把每段分成若干页，并为每一个段赋予一个段名

②地址结构

<table><tr><td>段号S</td><td>段内页号P</td><td>页内地址W</td></tr><tr><td colspan="3">作业地址结构</td></tr></table>

○段号：用于指示要取的数据在哪一段

○段内页号：用于指示要取的数据在这一段的哪一页

○页内地址（页内偏移量）：用于指示取出这一段的这一页的哪一个存储单元的数据

③页表和段表

![](images/p06_841ae89185b4aac29ce7e9218f221767782e45ff902f66b8e0fd3c590d5683de.jpg)

## ④地址变换机构

![](images/p06_125417526626f3e1044d4d7463660b4debc4c0d4891c439223e0ed85546b8696.jpg)

## 3.3 虚拟存储器

## 1. 虚拟存储的基本概念

## ①思想

○程序员在一个不受物理内存空间限制并且比物理内存空间大得多的虚拟的逻辑地址空间中编写程序，就好像每个程序翻独立拥有一个巨大的存储空间一样

○程序执行过程中，把当前执行到的一部分程序和相应的数据调入主存，其他暂不用的部分存放在磁盘上，这种借用外存为程序提供的很大的虚拟空间称为虚拟存储器

○指令执行时，通过硬件将指令中的逻辑地址（虚拟地址）转化为主存的物理地址（主存地址），在地址转换过程中检查是否发生访问信息缺失、地址越界或访问越权，若发生信息缺失，则由操作系统进行主存和磁盘间的信息交换，若发生地址越界或访问越权，则由操作系统进行存储访问的异常处理

## ②进程的虚拟地址空间

![](images/p06_94b9839f456be919ac7eac12ce304c01f5fd13ab040cb2a9a103878ba3976625.jpg)  
Linux 虚拟地址空间  
○虚拟存储器机制为每个进程提供了一个极大的虚拟地址空间，好像每个进程都独占内存，并且主存空间极大

## 2. 请求分页管理方式

## ①思想

○生存储器和虚拟地址空间都被刻分成大小相等的页面（虚拟地址空间中的黄香称为盛贡，主荐中的页面确为贯栅或实页），磁盘和主存之间按页面为单位交换信息

## ②请求页表和快表

每个虚页在请求页表中都有一个对应表项，表项内容包括但不限于：

○虚页的存放位置（实页号）：建立虚页和实页之间的映射

○装入位（有效位、存在位）：用来表示页面是否在主存，为1表示该页已存在于主存

○修改位：用来说明页面是否被修改过，虚存机制中采用回写策略，利用修改位可判断替换时是否写回磁盘

○使用位（替换控制位）：用来说明页面的使用情况，配合替换策略来设置，即FIFO位、LRU位等

○存取权限位：用来说明页面是否是可读可写、只读还是只可执行等，用于存储保护

○禁止缓存位：用于说明页面是否可装入cache，通过正确设置该位，可以保证磁盘、主存、cache数据的一致性
○每个进程都有一个页表，页表属于进程控制信息，存放在进程地址空间的内核区，页表在主存的首地址记录在页表基址寄存器中

○为了减少访存次数，往往把页表最活跃的几个表项复制到高速缓存中，即TLB快表

○为提高命中率，快表大多采用全相联或组相联：

○全相联：TLB tag = 页表项对应的虚页号

○组相联：TLB tag = 虚页号的高位部分，第二部分作为TLB组索引

## ③地址转换

指令给出的是虚拟地址，所以CPU在执行指令时首先进行虚拟地址到物理地址的转换，才能在主存取指令和数据

○地址转换工作由CPU中的MMU（存储器管理部件）完成

![](images/p06_3be5288368e9a3afdd642dd5b5e51fff627538cbee2dd2e731e48d855ff5bc03.jpg)

负内地址长度=负面大小
例负面大小 4KB
则负内地址为伯×b位.

装入时,将整个仍存入,来多记事
故下一次再访问时直接 $TB$ .

![](images/p06_805ae199c161ebf2e8a520d0fe91912608f531150249577b988afa96e29424de.jpg)

TLB、page、cache的3种缺失组合

<table><tr><td>序号</td><td>TLB</td><td>page</td><td>cache</td><td>说明</td></tr><tr><td>1</td><td>hit</td><td>hit</td><td>hit</td><td>可能,TLB命中则页一定命中,信息在主存,就可能在cache中</td></tr><tr><td>2</td><td>hit</td><td>hit</td><td>miss</td><td>可能,TLB命中则页一定命中,信息在主存,但可能不在cache中</td></tr><tr><td>3</td><td>miss</td><td>hit</td><td>hit</td><td>可能,TLB缺失但页可能命中,信息在主存,就可能在cache中</td></tr><tr><td>4</td><td>miss</td><td>hit</td><td>miss</td><td>可能,TLB缺失但页可能命中,信息在主存,但可能不在cache中</td></tr><tr><td>5</td><td>miss</td><td>miss</td><td>miss</td><td>可能,TLB缺失,则页也可能缺失,信息不在主存,一定也不在cache</td></tr><tr><td>6</td><td>hit</td><td>miss</td><td>miss</td><td>不可能,页缺失,说明信息不在主存,TLB中一定没有该页表项</td></tr><tr><td>7</td><td>hit</td><td>miss</td><td>hit</td><td>不可能,页缺失,说明信息不在主存,TLB中一定没有该页表项</td></tr><tr><td>8</td><td>miss</td><td>miss</td><td>hit</td><td>不可能,页缺失,说明信息不在主存,cache中一定也没有该信息</td></tr></table>

--操作系统知识点遗查手哪

## 3. 段式虚拟存储器

![](images/p06_494238c31d7c1a293bb706b7e97ec289693da3503de3b684b4fa8ed937148155.jpg)

○按程序的逻辑结构划分成多个相对独立的部分，例如代码区、只读数据区、可读写数据区等，这些相对独立的部分称为段

○分段方式下，对进程虚拟地址空间按段划分，而主存不划分任何单位，因此除了每个段在主存中的位置需要记录在段表中，还需指明每个段的长度

○每个进程有一个段表，每个段在段表中有一个段表项，用来指明对应段在主存中的位、段长、访问权限、使用和装入情况等

○分段对程序员不透明(可见)，分页对程序员透明(不可见)

## 4. 段页式虚拟存储器

![](images/p06_4238e6f2f507d806a1b95455aa3723d9fe3c0103534131d93c40ae8567f6c892.jpg)  
$\bigcirc$ 程序按模块分段，段内再分页，用段表和页表（每段一个页表）进行两级定位管理

○段表中每个表项对应一个段，每个段表项中包含一个指向该段页表起始位置的指针，以及该段其他的控制和存储保护信息

○由页表指明该段各页在主存中的位置以及是否装入、修改等状态信息

## 5. 页框分配与回收

## ①内存分配策略

○固定分配局部置换：

○固定分配指的是为每个进程分配固定数目的物理块，进程运行期间不再改变

○局部置换指的是如果进程在运行中发现了缺页，只能从分配给该进程的n个页框中选择一页换出，然后调入一页，这样来保证分配给该进程的内存空间不变

○可变分配全局置换：

○可变分配指的是先为每个进程分配一些物理块，运行期间可以根据情况增加减少

○全局置换指如果进程运行过程中发现缺页，OS会在空闲物理块中取出一块分配给该进程

\- 这种策略下凡产生缺页的进程，都会获得新的物理块，空闲物理块队列中的物理块用完时，OS才能从内存中选择一页调出，被选择调出的页可能是任何一个进程的，被选中的进程拥有的物理块会减少
- 可变分配局部置换：

○可变分配指的是先为每个进程分配一些物理块，运行期间可以根据情况增加减少

○局部置换指的是如果进程在运行中发现了缺页，只能从分配给该进程的n个页框中选择一页换出，然后调入一页，这样来保证分配给该进程的内存空间不变

○如果进程在运行中频繁发生缺页中断，系统会给该进程增加物理块；如果缺页率特别低，则会适当减少分配的物理块

## ②页框（物理块）分配算法

○平均分配算法：

○将系统中所有可供分配的物理块平均分配给各个进程

○当系统中有100个物理块且有5个进程在运行时，每个进程可分得20个物理块

○看似公平，但实际上没有考虑各个进程本身的大小，会造成实际上的不公平

## ○按比例分配算法：

○根据进程的大小按比例分配物理块

○如果系统中共有n个进程，每个进程的页面数为 $S_{1}$ ，则系统中各进程页面数的总和S为：

$$
\mathbf {s} = \sum_ {i = 1} ^ {n} s _ {i}
$$

○再假定系统中可用物理块总数为m，则每个进程能分到的物理块数b1为：

$$
b _ {i} = \frac {S _ {i}}{S} \times m
$$

○bi应该取整，它必须大于最小物理块数

## ○考虑优先权的分配算法：

○通常采取的方法是把内存中可供分配的所有物理块分成两部分：

○一部分按比例分配给各进程

○另一部分则根据各进程的优先权进行分配，为高优先权进程适当地增加其相应的分配份额

## ③调入页面的时机

○预调页策略：

○那些预计在不久之后会被访问的页面预先调入内存

○目前预调页的成功率仅约 $50\%$ ，因此这种策略主要用于进程的首次调入，由程序员指出应该先调入哪些页  
○请求调页策略：

○进程在运行中需要访问某部分程序和数据时，若发现其所在的页面不在内存中，则立即提出请求，由OS将其所需页面调入内存

○这种策略每次仅能调入一页，故需要花费较大的系统开销，增加了磁盘I/O的启动频率

## 向从何处调入页圈

外存时分为两部分：

文件区：

用于存放文件

○菜用腐散分配方式，10速度较侵

○刘换区：

○用于存放对换页面

○采用连续分配方式，IO速度较快

○系统拥有足够的对换区空间时：

○从对换区调入全部所需页面，以提高调货速度

○为此，在进程运行前，须将与该进程有关的文件从文件区复制到对换区

○系统缺少足够的对换区空间时：

○凡是不会被修改的文件都直接从文件区调入

○而当换出这些页面时，由于它们未被修改，不必再将它们重写到磁盘（换出），以后降请入时仿从文件区直接需入

○对于那些可能已被修改的部分，在将它们换出时，须将它们调到对换区。以后需要时间从对接送满入○UNIX方式：

○由于与进程有关的文件都放在文件区，故凡是未运行过的页面，都从文件区调入

○而对于曾经运行过但又被换出的页面，由于被放在对换区，下次调入时从对拨区调入

○由于UNIX系统允许页面共享，因此某进程所请求的页面有可能已被其他进程调入内存，此时也需无须再从对换区调入

## ⑤如何调入页面

○每当程序所要访问的页面未在内存时（存在位为“0”），便向CPU发出一个缺页中断，中断处理程序首先保留CPU现场环境，分析中断原因后转入缺页中断处理程序

该程序通过查找页表得到该页的外存地址后，如果此时内存能容纳新页，则启动磁盘I/O，将所缺之页调入内存，然后修改页表

○如果内存已满，则须先按照某种页面置换算法，从内存中选出一页准备换出：

○如果该页未被修改过（修改位为“0”），则不必将该页写回磁盘

○但如果该页已被修改（修改位为“1”），则必须将该页写回磁盘

○把所缺的页调入内存，并修改页表中的相应表项，置其存在位为“1”，并将此页表项写入快表中

○在缺页调入内存且利用修改后的页表形成了所要访问数据的物理地址后，再去访问内存数据

○整个页面调入过程对用户是透明的

## 6. 页面置换算法

## ①最佳置换OPT算法

○选择淘汰以后永不使用的或在（未来）最长时间内不会被访问的页。

○采用最佳页面置换算法通常可保证获得最低的缺页率

○由于人们目前还无法预知一个进程在内存的若干个页面中，哪个页面是在（未来）最长时间内不会被访问的，所以该算法是无法实现的

## ②先进先出FIFO页面置换算法

○淘汰最先进入内存的页面，即选择在内存中驻留时间最久的页面予以淘汰

○该算法实现简单，只要把进程已调入内存的页面按先后次序链接成一个队列，并设置一个指针（称为替换指针），使它总是指向最老的页面

○该算法与进程实际运行的规律不相适应，因为在进程中，有些页面（如含有全局变量、常用函数、例程等的页面）会经常被访问，而FIFO页面置换算法并不能保证这些页面不被淘汰

$\bigcirc$ FIFO可能产生Belady异常：为进程分配的物理块增多，缺页次数不减反增的异常现象

## ③最近最久未使用LRU置换算法

○该算法会选择最近最久未使用的页面予以淘汰

○ 随于每个页面一个访问学段，用实记要一个页面自上次被访问以集所经房的时间，当须测入一个页面时，选择或者有次中值数大约（即靠近最久失使用的）历面予以淘汰

○圈圈寄存器和程的硬件受持：

○为了记昊案进程在内存中各方的使用情况，须为内存中的每个页面配置一个移位零停器 $R=P_{i}$ ， $R_{n}$ ， $P_{m}$ 。

P0A1R0，当进程访问某物堆块时，要将相应寄存器的A位置成1，定时信号将每圈一定的时间（即100ms）须将寄存器右移一位，如果把n位寄存器的数看作一个整数，那么，具有最小数值的寄存器所对应的页面，就是得好久未使用的页面

○利用一个特殊的钱保存当前使用的各个页面的页面号，每当进程访问某页面时，便将该页面的页面号从栈中考

出，并压入栈顶，因此，栈顶始终是最新被访问页面的页面号，而栈底则是最近最久未使用页面的页面号④时钟CLOCK置换算法（最近未用NRU页面置换算法）

○简单clock页面置换算法：

![](images/p06_fed571185d50deac01725522b61dcbf1c0a172ca28a9dcbd5c52c1aae631f2e8.jpg)

<table><tr><td>块号</td><td>贡号</td><td>访问位</td><td>指针</td></tr><tr><td>0</td><td></td><td></td><td></td></tr><tr><td>1</td><td></td><td></td><td></td></tr><tr><td>2</td><td>4</td><td>0</td><td></td></tr><tr><td>3</td><td></td><td></td><td></td></tr><tr><td>4</td><td>2</td><td>1</td><td></td></tr><tr><td>5</td><td></td><td></td><td></td></tr><tr><td>6</td><td>5</td><td>0</td><td></td></tr><tr><td>7</td><td>1</td><td>1</td><td></td></tr></table>

○为每页设置一个访问位（当某页被访问时，其访问位被置1），再将内存中的所有页面都通过链接指针链接成一个循环队列

○在选择一页进行淘汰时，只要检查页的访问位：

○如果是0，就选择该页换出

如果是1，则重新将它置为0，暂不换出，给予该页第二次驻留内存的机会，再按照FIFO页面置换算法检查下一个页面

○当检查到队列中的最后一个页面时，若其访问位仍为1，则再返回队首去检查第一个页面

○改进型clock页面置换算法：

○除了访问位，又增加了一个记录页面是否被修改过的修改位

○由访问位A和修改位M可以组合成下面4种类型的页面：

○第1类（A=0，M=0）：表示该页最近既未被访问，又未被修改，是最佳淘汰页

○第2类（A=0，M=1）：表示该页最近未被访问，但已被修改，并不是很好的淘汰页

○第3类（A=1，M=0）：表示该页最近已被访问，但未被修改，该页有可能再被访问

○第4类（A=1，M=1）：表示该页最近已被访问且被修改，该页有可能再被访问

○选择一页进行淘汰时：

○从指针所指示的当前位置开始，扫描循环队列，寻找A=0且M=0的第一类页面，将所遇到的第一个此类页面作为所选中的淘汰页，在第一次扫描期间不改变访问位A

○如果第一步失败，即查找一轮后未遇到第一类页面，则开始第二轮扫描，寻找A=0且M=1的第二类页面，并将所遇到的第一个此类页面作为淘汰页，在第二轮扫描期间，将所有扫描过的页面的访问位都置0

○如果第二步也失败，亦即未找到第二类页面，则将指针返回到开始的位置，并将所有的访问位复0

○然后重复第一步，即寻找A=0且M=0的第一类页面，如果仍失败，则必要时再重复第二步，寻找A=0且M=1的第二类页面，此时一定能找到可被淘汰的页

## 7. 缺页率

说一个进程的逻辑空间为H用，系统为其分配的内存物理续数为（ $m \leqslant +1$ ），运算考虑理理约过等。故间读数为（即所访问页面在内存中）的次数为S，访问页圈类数（即所访问页面不存内掉率，精度体类掉头）。若方程，则游进程总的而面访问次数为： $A = S + F$ ，该进程在其运行过程中的较资常为： $t \equiv t' / x$

常缺责率会受到以下几个因素的影响：

而画大小：若页面划分较大，则缺页率较低：反之，则缺货常较高

进程所分配物理块的数目：所分配的物理块数目越多，缺货常陡低。反之，铆拨象魏霄

页面置换算法：算法的优劣决定了进程执行过程中缺贯中断的次数，因此触其常提在普页首题法的重要俯听

程序固有特性：程序本身的编制方法对缺页中断次数有影响，根据程序执行的离题性舞履，舞学备制的局部化带度越高，相应执行时的缺页程度就越低

## 8. 内存映射文件

![](images/p06_2f23459ff6264028bfaa421fa999e29dc48be8888d7203317e9632c872842e95.jpg)

○内存映射文件是操作系统向应用程序提供的一个系统调用，在磁盘文件和进程的虚拟地址空间之间建立映射关系

○进程可通过内存映射系统调用，将磁盘文件映射至其虚拟地址空间的特定区域，从而实现以访问内存的方式对文件内容进行读写操作

该机制使文件在逻辑上表现为内存中的一段连续字节区，进程无需显式执行文件I/O操作，所有磁盘数据的读写均应操作系统自动完成，对用户进程而言是透明的

○在映射进程的页面时，不会实际读入文件的内容，而只在访问页面时才被每次一页地读入

○当进程退出或关闭文件映射时，所有被改动的页面才被写回磁盘文件

○内存映射文件是一种在内存中修改磁盘文件的方式，能让程序员的编程更简单，已建立映射的文件，只需按访问内存的方式进行读写，并且更方便让多个进程共享一个磁盘文件

## 4 文件管理

## 4.1 文件系统基础

## 1. 文件的基本概念

![](images/p06_c7c3f902a708b7285d33fab8fc6c0f0669cea61b9216ee5b0d0fcfc4a08c6ca8.jpg)

## ①数据项

○数据项是最低级的数据组织形式

○分类:

基本数据项：用于描述一个对象的某种属性的字符集，是数据组织中可以命名的最小逻辑数据单位，又称为字段

○组合数据项：由若干个基本数据项组成，简称组项

## ②记录

○记录是一组相关数据项的集合，用于描述一个对象在某方面的属性

○一个记录应包含哪些数据项取决于需要描述对象的哪个方面，由于对象所处的环境不同，可将对象作为不同的存在

## ③文件

○文件是指由创建者所定义的、具有文件名的一组相关元素的集合

○文件在文件系统中是一个最大的数据单位，它描述了一个对象集

○分类：

○有结构文件：文件由若干个相关记录组成

○无结构文件：一个字节流

## ○文件的主要属性：

○文件类型：可以从不同的角度来规定文件的类型，如源文件、目标文件、可执行文件等

○文件长度：指文件的当前长度，长度的单位可以是字节、字或块

○文件的物理位置：常用于指示文件所在的设备及文件在该设备中地址的指针

○文件的建立时间：也指文件最后一次的修改时间

## ④文件名和扩展名

○文件名：文件的名称

○扩展名：添加在文件名后面的若干个附加字符，又称为后缀名，用于指示文件的类型，它可以方便系统和用户了解文件的类型

## ⑤文件类型

○按性质和用途分类：

○系统文件：指由系统软件构成的文件，大多数的系统文件只允许用户调用，但不允许用户去读，更不允许用户修改，有的系统文件不直接对用户开放

○用户文件：指由用户的源代码、目标文件、可执行文件或数据等所构成的文件，用户将此类文件委托给系统进行保管

画文件 设费指称画例题及资画护例等角视图透析宣传、整教学盘和外伤小舞钟、管文与法语严鉴绘智文件中的画构形式分掘

图文件 指由图程串对数据构成的文件，由终图数链入各销售额）的微缩角和微缩明能增为外微缩半值子束，将错处是语ASCH妈或数学组成的。

自梯文件指由“肥源程序经过编课程序细诵用，你将多经孙翔等第张题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题题图缘卷'ctb11'

可执行文件：指脚程序经过输译程序编得指脚产生的指树产貌，黄媛用绿缘爱黄媛微灰和青艳微多维。Windows系统中，其后编名是690截ci4H

(1) 置存取控制属性分类：

○可执行文件：该类文件只允许被核准的用户调用执行，不允许请划拨

○只读文件：该类文件只允许文件拥有者及被核准的两户弃课，不分向常

○读/写文件：指允许文件拥有者和被核准的用户去读/写的文件

○普通文件：是指由ASCII或二进制码所组成的字符文件、用户建立的源程序文件，载霸文件复杂性病毒统处理器、实用程序等都属于普通文件

○目录文件：是指由文件目录所组成的文件，通过目录文件可以对其下属文件的信息进行检索，其可执行高级级进行（与通文件一样的）操作

○特殊文件：特指系统中的各类I/O设备，为了便于统一管理，系统将所有的I/O设备都视为文件，异境文件的僵辉方式提供给用户使用，这些文件操作由设备驱动程序来完成

## 2. 文件的操作

○最基本的文件操作：

○创建文件：在创建一个新文件时，要为新文件分配必要的外存空间，并在文件目录中为之建立一个目录项，目录项中应记录新文件的文件名及其在外存中的地址等属性

○删除文件：在删除文件时，应先从目录中找到要删除文件的目录项，并使之成为空项，然后回收通文件所占屈肉存储空间

○读文件：读文件时，根据用户给出的文件名去查找目录，从中得到被读文件在外存中的地址；在目录项中，还有一个指针用于对文件进行读操作

○写文件：在写文件时，根据文件名查找目录，找到指定文件的目录项后，再利用目录中的写指针进行写操作

○设置文件的读/写位置：通过设置文件读/写指针的位置，使得在读/写文件时不必每次都从其始端开始操作，而是可以从所设置的位置开始操作，因此可以改顺序存取为随机存取

○打开文件（open）和关闭文件（close）：

○系统将指定文件的属性从外存拷贝到内存打开文件表的一个表目中，用户可通过该连接直接得到文件信息，避免再次通过目录检索文件

○用户不再需要文件时再用“关闭”系统调用关闭此文件，OS将其从打开文件表中删除

○OS为用户提供了一系列面向文件操作的系统调用

○最常用的一类是关于对文件属性进行操作的，即允许用户直接设置和获得文件的属性，如改变已存文件的文件名、改变文件的拥有者（文件拥有者）、改变对文件的访问权以及查询文件的状态（包括文件类型、大小、拥有者以及对文件的访问权）等

○另一类是关于目录的，如创建一个目录、删除一个目录、改变当前目录和工作目录等

○还有用于实现文件共享的系统调用，以及用于对文件系统进行操作的系统调用等

## 3. 文件的逻辑结构

## ③接文件是否有结构来分

①有结构变件：在记集式文件中，每个记录都用于描述实体售中的一个实体，各记录有着相同或不同数目的数据项

○定长记录：是指文件中所有记录的长度都是相同的，所有记录中的各数据项都处在记录中相同的位置，具有完整的顺序和长度。

○变长记录：是指文件中各记录的长度不一定相同

○无结构文件：

○郡流式文件，文件长度以学节为单位

○利用镜/写指针来指出下一个要访问的字节，可以把流式文件看作记录式文件的一个特例：一个记录仅有一节

## ②按文件的组织方式来分

○顺序文件：由一系列记录按某种顺序排列所形成的文件，其中的记录可以是定长记录或可变长记录

串结构

串结构文件中的交流，通常按照存入时间先后来排序的，检索时必须从头开始

<table><tr><td>data1</td><td>data2</td><td>data3</td></tr></table>

顺序结构

用户指定一个字段作为关键字，可以是任意类型的变量，并且每个记录的关键字暗一，这样文件中所有记录就可以按照关键字排序，可以利用查找算法提高检索效率

<table><tr><td>data1</td><td>data3</td><td>datn2</td></tr><tr><td>key=1</td><td>key=2</td><td>key=3</td></tr></table>

○索引文件：为可变长记录文件建立一张索引表，为每个记录设置一个索引表项，以加速对记录的检索速度

○索引顺序文件：是顺序文件和索引文件相结合的产物，在为每个文件建立一张索引表时，并不是为每个记录建立一个素

<table><tr><td colspan="3">索引表</td></tr><tr><td>索引号</td><td>长度m</td><td>指针ptr</td></tr><tr><td>0</td><td> $m_0$ </td><td></td></tr><tr><td>1</td><td> $m_1$ </td><td></td></tr><tr><td>...</td><td></td><td></td></tr><tr><td>i</td><td> $m_i$ </td><td></td></tr><tr><td>...</td><td></td><td></td></tr></table>

引表项，而是为一组记录中的第一个记录建立一个索引表项

○直接文件：可根据给定的关键字直接获得指定记录的物理地址

<table><tr><td>关键字</td><td>逻辑地址</td></tr><tr><td>Beokayy</td><td> $m_0$ </td></tr><tr><td>Jimmy</td><td> $m_1$ </td></tr><tr><td>McGill</td><td> $m_2$ </td></tr><tr><td>...</td><td>...</td></tr></table>

索引表  
逻辑文件

○哈希文件：利用Hash函数（或称散列函数）将关键字变换为相应记录的地址，但为了实现文件存储空间的动态分配，利用Hash函数所求得的结果通常并不是相应记录的地址，而是指向某一目录表相应表目的指针，该表目的内容指向了相应记录所在的物理块

## 4. 文件的物理结构（组织方式）

①连续分配

$$
4 \square 5 \square 6 \square 7
$$

$$
8 \square 9 \square 1 0 \square 1 1 \square
$$

$$
1 6 \boxed {1 7} \boxed {1 8} \boxed {1 9}
$$

$$
2 0 \quad 2 1 \quad 2 2 \boxed {} 2 3 \boxed {}
$$

$$
2 4 \square 2 5 \square 2 6 \square 2 7 \square
$$

$$
\text { list } \quad 2 8 \quad 2 9 \quad 3 0 \quad 3 1
$$

<table><tr><td colspan="3">自多</td></tr><tr><td>姓名</td><td>张世平</td><td>Liang Yinghi</td></tr><tr><td>成员关系</td><td>1</td><td>2</td></tr><tr><td>性别</td><td>14</td><td>8</td></tr><tr><td>学历</td><td>12</td><td>3</td></tr><tr><td>籍贯</td><td>23</td><td>3</td></tr><tr><td>1</td><td>6</td><td>2</td></tr></table>

$$
3 2 \square 3 3 \square 3 4 \square 3 5 \square
$$

○为每一个文件分配一组相邻接的盘块，由此所形成的文件物理结构是顺序式文件结构

○优点：

○顺序访问容易，并且支持对定长记录的文件进行随机读写

○顺序访问速度快，连续分配装入的文件占用的盘块可能在一条或者几条相邻的磁道上，磁头移动的距离最少。所以速度最快

O缺点：

○要为一个文件分配连续1的存储空间，根据之前内存的连续分配可以知道这样会产生许多的外部碎片，如果紧凑来消除又要花费大量时间

必须事先知道文件的长度

○为保持文件的有序性，在插入和删除记录时，都需要对相邻的记录移动，还会动态改变文件的大小、所以不能灵活地删除和插入记录

○对于那些动态增长的文件，因为事先很难知道文件的最终大小，所以会很难分配空间

## ②链接分配

○隐式链接：文件目录的每个目录项中，都必须含有指向链接文件第一个盘块和最后一个盘块的指针，在每个盘块中都含有一个指向下一个盘块的指针

![](images/p06_1ea6dc7f887faddc79e0f6cc30a42587167fba899b1913e0fbf906fce4314ca2.jpg)

○优点：

○消除了磁盘的外部碎片，提高了外存利用率

○插入、删除和修改记录的操作都非常容易

○能适应文件的动态增长，无需事先知道文件的大小

○缺点：

○只适用于顺序访问，如果需要访问第100个盘块，必须从文件的第个盘块一路读到第100块

○只通过链接指针链接一大批离散的盘块，可靠性较差，只要其中任何一个指针出问题，整个链就会断开○显式链接：把用于链接文件各物理块的指针显式地存放在内存的一张文件分配表FAT中（整个磁盘中仅设置一张）的序号是物理盘块号，从0到N-1，每个表项中存放链接指针（下一个盘块号）

![](images/p06_4fce6898cff4cb8a12c17bc196da867379a775e192bad53e0eb2cdec7e892b1d.jpg)

○优点：

○支持顺序访问，也支持直接访问，要访问第i块，无须依次访问前i-1块

$\bigcirc$ FAT在系统启动时就被读入内存，检索也是在内存中进行的，减少了访问磁盘的次数

○需要占用一些内存空间

## ③索引分配

○单级索引分配：打开某个文件的时候只要把对应盘块的编号调入内存就可以了，不需要把整个FAT调入内存，所以应该把每个文件的所有盘块号集中的放在一起，这就是索引分配的思想，为每个文件分配一个索引块（表），将分配给该文件的所有盘块号都记录在该索引块中

![](images/p06_ca975330ef4f625b8c8f2aa57adcd21215bc625bcfcf577eb4ef5dbbcf6e34ee.jpg)

## ○优点：

○支持直接访问，索引块的第1个条目指向文件第1个块

○不会产生外部碎片

## ○缺点：

○索引块增加了额外的存储空间开销

○每个文件必须有一个索引块，文件很小时，索引块里没多少信息，索引块空间利用率低，文件很大的时候又要占用几个索引块，此时可用链指针将索引块连起来，但很低效

○多级索引分配：文件太大，索引块太多的时候，应该为这些索引块再建立一级索引、向主索引，选择块形成了二级索引分配方式

![](images/p06_f39b5a1d6cf09e4398142981269c34f5f80cdf4823cb2dde8c4ea125067c0f66.jpg)

○优点：极大的加速了对大文件的查找速度

○缺点：要访问一个文件实际存储的盘块时，要启动磁盘的次数随着索引级数增加而增加

## 5. 文件保护

①基本概念

○访问权：

○把一个进程能对某对象进行操作的权力称为访问权

○每个访问权都可以用一个有序对（对象名，权集）来表示，例如某进程有对文件F进行读和写操作的权力，则可将该进程的访问权表示成（ $F_1, \{RW\}$ ）

○保护域：

○简称域，规定进程对一组对象访问权的集合

![](images/p06_ea58c954b0b6a38baad16b99abdaca228c8643ee09a9f34cf2db70edb87b218f.jpg)

○在上图的域1中有两个对象，即文件F1和F2，只允许进程对F1读，而允许其对F2读和写；而对象Printer1同时出现在域2和域3中，这表示在这两个域中运行的进程，都能使用打印机

②访问矩阵

○利用一个矩阵来描述系统的访问控制

○访问矩阵中的行代表域，列代表对象，矩阵中的每一项都是由一组访问权所组成的

<table><tr><td>域\对象</td><td> $F_1$ </td><td> $F_2$ </td><td> $F_3$ </td><td> $F_4$ </td><td> $F_5$ </td><td> $F_6$ </td><td>打印机1</td><td>绘图仪2</td></tr><tr><td>域 $D_1$ </td><td>R</td><td>R,W</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>域 $D_2$ </td><td></td><td></td><td>R</td><td>R,W,E</td><td>R,W</td><td></td><td>W</td><td></td></tr><tr><td>域 $D_3$ </td><td></td><td></td><td></td><td></td><td></td><td>R,W,E</td><td>W</td><td>W</td></tr></table>

○如图，这个访问矩阵是由3个域和8个对象所组成的：

○当进程在域 $D_{1}$ 中运行时，它能读文件 $F_{1}$ 、读和写文件 $F_{2}$

○在域 $D_{2}$ 中运行时，它能读文件 $F_{3}$ 、 $F_{4}$ 、 $F_{5}$ ，写文件 $F_{4}$ 、 $F_{5}$ 以及执行文件 $F_{4}$ ；此外还可以使用打印机 L

○只有在域 $D_{3}$ 中运行时，才可使用绘图仪 $L_{2}$

# BOK408-操作系统知识点逮盘手册

## 访问矩阵的实现

## ○访问控制备：

○对访问矩阵按列（对象）进行划分，并为每一列建立一张访问控制表

○在该表中，已把矩阵中属于该列的所有空项删除，此时的访问控制表由一有序对（域，权集）组成

○由于在大多数情况下矩阵中的空项远多于非空项，因而使用访问控制表可以显著地减少所占用的存储空间，并提高查我速度

○在不少系统中，当对象是文件时，便把访问控制表存放在该文件的文件控制表中，或存放在文件的索引节点作为该文件的存取控制信息使用

○在系统中配置了这种表后，当某用户（进程）要访问某资源时，通常是首先由系统到默认的访问控制表中去查找该用户（进程）是否具有对指定资源进行访问的权力，如果找不到，则再到相应对象的访问控制表中去找

## ○访问权限表：

<table><tr><td>类型</td><td>权力</td><td>对象</td></tr><tr><td>文件</td><td>R--</td><td>指向文件3的指针</td></tr><tr><td>文件</td><td>RWE</td><td>指向文件4的指针</td></tr><tr><td>文件</td><td>RW-</td><td>指向文件5的指针</td></tr><tr><td>打印机</td><td>-W-</td><td>指向打印机1的指针</td></tr></table>

○对访问矩阵按行（即域）进行划分，并为每一行建立一张访问权限表，该表是由一个域对每个对象可以执行的一组操作所构成的表

○表中的每一项即该域对某对象的访问权限

○当域为用户（进程）、对象为文件时，访问权限表便可用于描述一个用户（进程）对每个文件所能执行的一组操作

○访问权限表不能允许直接被用户（进程）访问，通常会将访问权限表存储到系统区内的一个专用区中，只供通过访问合法性检查的程序对该表进行访问，以实现对访问控制表的保护

## 4.2 文件目录

## 1. 文件控制块和索引节点

①FCB

○定义：

○为了能对一个文件进行正确的存取，必须为文件设置用于描述和控制文件的数据结构，称之为文件控制块（hie

control block, FCB) 文件管理程序可借助于FCB中的信息对文件施以各种操作

○文件与FCB一一对应，而人们把FCB的有序集合称为文件目录，部一个FCB就是一个文件目录项。

○一个文件目录也被看作一个文件，称为目录文件

○FCB中的信息：

![](images/p06_ca0ef40869ae51f734510916e1c41894716d00fd6e6f538874c498155ccb8f16.jpg)

基本信息类：

○文件名：指用于标志一个文件的符号名，在每个系统中，每个文件都必须有唯一的名字，用户利用该名字进行存取文件物理位置：

○指文件在外存中的存储位置，它包括存放文件的设备名、文件在外存上的起始盘块号、指示文件所占用的盘块数或字节数的文件长度

○文件逻辑结构：指示文件是流式文件还是记录式文件、文件中的记录数、文件是定长记录还是变长记录等

○文件的物理结构：指示文件在外存中的组织方式，如连续组织方式、链接组织方式或索引组织方式等

○存取控制信息类：存取控制信息类包括文件拥有者的存取权限、核准用户的存取权限以及一般用户的存取权限

○使用信息类：文件的建立日期和时间，文件上一次修改的日期和时间，以及当前使用的信息，这些信息包括当前已打开该文件的进程数、是否被其他进程锁、文件在内存中是否已被修改但尚未复制到盘上等

## ②索引节点

○引入:

○文件目录通常存放在磁盘上，当文件数量较多时会占用大量盘块，查找文件时，系统需逐块将目录调入内存，并

<table><tr><td>文件名</td><td>索引节点编号</td></tr><tr><td>文件名1</td><td></td></tr><tr><td>文件名2</td><td></td></tr><tr><td>...</td><td>...</td></tr></table>

依次比较文件名。实际上，检索过程中只需用到文件名，只有在匹配成功时才需读取对应的物理地址，其余描述信息均无须调入。为提高检索效率，一些系统（如 UNIX）将文件名与文件描述信息分离，独立建立存放文件属性和地址等信息的索引节点（iNode），即i节点

○磁盘索引节点：存放在磁盘上的索引节点，每个文件都有唯一的一个磁盘索引节点

○文件拥有者标识符：拥有该文件的个人或小组的标识符

○文件类型：包括正规文件、目录文件或特别文件

○文件存取权限：指各类用户对该文件的存取权限

○文件物理地址：每个索引节点中均含有13个地址项，即l.addr(0) l.addr(12)，它们以直接或间接方式给出数据文件所在盘块的编号

○文件长度：指以字节为单位的文件长度

○文件连接计数：表明在本文件系统中，所有指向该（文件的）文件名的指针计数

○文件存取时间：指出本文件最近被进程存取的时间、本文件最近被修改的时间以及索引节点最近被修改的时间○内存索引节点：存放在内存上的索引节点，文件被打开时，要将磁盘索引节点复制到内存索引节点中，便于以后使用，在磁盘索引节点的基础上，又增加了一些内容

○索引节点编号：用于标志内存索引节点

○状态：指示索引节点是否上锁或被修改

○访问计数：每当有一进程要访问此索引节点时，就将该访问计数加1，访问完再减1

○文件所属文件系统的逻辑设备号

○链接指针：设置有分别指向空闲链表和散列队列的指针

## 2. 简单的文件目录

## ①单级文件目录

<table><tr><td>文件名</td><td>扩展名</td><td>文件长度</td><td>物理地址</td><td>文件类型</td><td>文件说明</td><td>状态位</td></tr><tr><td>文件名1</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>文件名2</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>文件名3</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>文件名4</td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

○整个文件系统只建立一张目录表，每个文件占一个目录项，目录项中含有文件名、扩展名、文件长度、文件类型、物理地址、文件说明以及其他文件属性

○为表明每个目录项是否空闲，还设置了一个状态位

○每当要建立一个新文件时，都必须先检索所有的目录项，以保证新文件名在目录中是唯一的，然后再从目录表中找出一个空白目录项，填入新文件的文件名及其他信息，并置状态位为1

○在删除文件时，先从目录中找到要删除文件的目录项，回收该文件所占用的存储空间，然后再清除该目录项

○缺陷：

○查找速度慢：对于稍具规模的文件系统，为找到一个指定的目录项要花费较多的时间，对于一个具有N个目录项的单级文件目录，为检索出一个目录项，平均须查找N/2个目录项

○不允许重名：在一个目录表中，所有文件都不能与另一个文件具有相同的名字

○不便于实现文件共享：单级文件目录要求所有用户都只能用同一个名字来访问同一个文件

②两级文件目录

![](images/p06_9cf0ffc484f08a9ddb75ad42baa3b78e0b7f7c2692fbf89d603abf0741b892a0.jpg)

○为了克服单级文件目录所存在的缺点，可以为每个用户再建立一个单独的用户文件目录（user file directory，UFD），这些UFD具有相似的结构，它们由用户所有文件的FCB组成（FCB=目录项）

○在系统中还有一个主文件目录（master file directory，MFD），在MFD中，每个用户都占有一个目录项，其目录项中包括用户名和指向相应UFD的指针

○改进：

○提高了检索目录的速度：如果在MFD中有n个子目录，每个UFD最多含m个目录项，则为了查找一指定的目录项，最多只须检索 $n+m$ 个目录项。但如果采用单级文件目录，则最多须检索 $n\times m$ 个目录项。假定n=m，可以看出，采用两级文件目录可使检索效率提高n/2倍

\- 允许重名：在不同的UFD中，可以使用相同的文件名，只要在用户自己的UFD中每个文件名都是唯一的即可
- 便于文件共享：不同用户可以使用不同的文件名来访问系统中的同一个共享文件

## 3. 树形目录

![](images/p06_9d7c2718849a27606017864172992d6e1e1b78a3ecec842a33acabfa59dc612a.jpg)

○主目录在这里被称为根目录，每个文件目录中只能有一个根目录，每个文件和每个目录都只能有一个父目录

○数据文件称为树叶，其他目录均为树的结点，或称为子目录

○路径名：

○在树形目录中，从根目录到任何数据文件都只有一条唯一的通路

○在该路径上，从树的根（即主目录）开始，把全部目录文件名与数据文件名依次用“/”连接起来，即可构成该数据文件的路径名

○系统中的每个文件都有唯一的路径名

○当前目录：

○可为每个进程设置一个“当前目录”，又称为“工作目录”，进程对各文件的访问都是相对于当前目录而进行的

\- 此时各文件所使用的路径名，只须从当前目录开始，逐级经过中间的目录文件，最后到达要访问的数据文件

○把这一路径上的全部目录文件名与数据文件名用“/”连接起来，即可形成路径名

○把从当前目录开始到数据文件为止所构成的路径名称为相对路径名，而把从树根开始的路径名称为绝对路径名

## 4. 无环图目录

![](images/p06_48fdb5b04e64c524ca156a3c48f29dc62a0da0bec6484d17cbc1815a445aa5f5.jpg)

○在严格的树形目录中，每个文件只允许有一个父目录，父目录可以有效地拥有该文件，其他用户要想访问它，都必须经过其所属主目录来实现，所以树形目录是不适合文件共享的

○有向无环图允许目录共享子目录或文件，同一个文件或子目录可出现在两个或多个目录中

○无环图目录是树形目录的自然扩展

## 5. 文件共享

## ①单级文件目录（硬链接）

![](images/p06_b5ea75b6a11847af973ab6ebcb21acde25033a770dbe579312148f5d7edda1a3.jpg)

○将文件的物理地址和其他文件属性等信息放在索引节点中，文件目录中只设置文件名和指向索引结点的指针

○索引节点中设置一个链接计数count，用来表示链接到本索引节点上的用户目录项的数目

○任何用户对共享文件进行的修改都会引起其相应结点内容的改变（如文件长度改变），其他用户也能看到改变，从而方便共享

○当用户不再使用该文件的时候，就断开链接，count的值也随之改变（减1）

②符号链接方式（软链接）

![](images/p06_20dc84b831c5f0ddd67bb745b27deca6de4639451f4ba3a78cb52aabc02ae6fd.jpg)

○允许一个文件或者子目录有多个父目录，但其中只有一个作为主父目录，其他的几个父目录都是通过符号链接的方式与之相链接（简称链接父目录）

○系统会创建两个LINK类型的文件，也取名为F，把两个F写入链接父目录A和C中，就实现了A和C对F的链接，新文件F中只包含被链接文件的路径名

○这种方式只有文件主才有指向索引结点的指针，共享文件的其他用户只有路径名，没有指向索引节点的指针，文件拥有者删除共享文件后，其他用户如果试图通过符号链访问该文件，系统会找不到该文件访问失败，然后删除符号链接

③count计数值变化规律

○硬链接增加，链接计数count++

○硬链接减少，链接计数count--

○软链接增加，count恒为1（只讨论软链接建立时的情况，不考虑删除软连接、在软连接上建立硬连接）

## 4.3 文件系统

## 1. 文件系统结构

![](images/p06_0bf92244fd9a32a892cbd8839842ba041b1cb7c2c45dc3f564553c159fe7df1d.jpg)

## ①对象及其属性

○文件：文件系统中有着各种不同类型的文件，它们都作为文件系统的直接管理对象

○目录：为了方便用户对文件进行存取和检索，在文件系统中必须配置目录，且目录的每个目录项中必须含有文件名、对文件属性的说明以及该文件所在的物理地址（或指针）

○磁盘存储空间：文件和目录必定会占用磁盘存储空间，对这部分空间进行有效管理，不仅能提高外存的利用率，而且能提高文件存取速度

## ②对对象进行操纵和管理的软件集合

○该层是文件系统的核心部分，文件系统的功能大多是在这一层实现的：

○存储空间管理功能

○文件目录管理功能

○用于将文件的逻辑地址变换为物理地址的机制

○文件读/写管理功能

○文件的共享与保护功能等

○把与文件系统有关的软件分为4个层次：

O/I/O控制层：文件系统的最低层，主要由磁盘驱动程序等组成，也可称为设备驱动程序层

基本文件系统：主要用于实现内存与磁盘之间数据块的交换

○文件组织模块：也称为基本I/O管理程序，该层负责完成与磁盘I/O有关的事务，如将文件逻辑块号变换为物理块号、管理磁盘中的空闲盘块、指定I/O缓冲等

○逻辑文件系统：用于处理并记录同文件相关的操作，如允许用户和应用程序使用符号文件名访问文件和记录、保护文件和记录等

## ③文件系统接口

○命令接口：指用户与文件系统直接进行交互的接口，用户可通过该类接口输入命令（如通过键盘终端键入命令），进而获得文件系统的服务

$\bigcirc$ 程序接口：指用户程序与文件系统的接口，用户程序可通过系统调用获得文件系统的服务，例如，通过系统调用Creat创建文件，通过系统调用Open打开文件等

## 2. 文件系统布局

①文件系统在磁盘中的结构

![](images/p06_9952fc8689a0e54e08b3c4f9897d15773e286485bfbb106a15f61112cb33eb64.jpg)

○文件系统存放在磁盘上，磁盘被划分成一个或多个分区，每个分区中有一个独立的文件系统

○一个可能的文件系统布局：

○主引导记录MBR和分区表：

○位于磁盘的0号扇区，用来引导计算机

○MBR的后面是分区表，该表给出每个分区的起始和结束地址

○表中的某个分区被指定为活动分区，当计算机启动时，BIOS会读取并执行MBR，而MBR执行的首要任务是定位该活动分区，并将其首个磁盘块（即引导块）读入内存以继续启动过程

## ○引导块：

○当MBR执行完引导块中的程序后，该程序将负责加载并启动所在分区的操作系统

○每个分区的起始位置都设置有一个引导块，即使当前分区中尚未安装可启动的操作系统，也预留了该结构，以便将来在该分区中安装操作系统时能够使用

## ○超级块：

○包含文件系统的各类关键信息

○在计算机启动或该文件系统首次被加载时，超级块会被读入内存

○典型内容包括分区中数据块的总数、块大小、空闲块的数量及其指针，以及空闲FCB的数量和对应指针等
○文件系统中空闲块的信息：

○文件系统中的空闲块信息通常以位示图或指针链的形式表示

○其后通常跟随一组inode，每个文件对应一个inode，用于描述该文件的各种属性与存储信息

○再往后可能是根目录区域，作为文件系统目录层次结构的起点

最后，磁盘的其余空间用于存放其他各级目录及普通文件

## ②文件系统在内存中的结构

○内存中的信息用于管理文件系统，并通过缓存机制提升系统性能

○这些数据结构在文件系统被加载时创建，在运行过程中不断更新，在卸载时被清除，主要类型包括：

○安装表（mount table）：记录每个已挂载文件系统分区的相关信息

○目录缓存：保存最近访问过的目录结构信息，以加快目录查找速度

○系统级打开文件表：维护整个系统范围内所有已打开文件的FCB（或Inode）副本、打开计数及其他状态信息

○进程级打开文件表：记录各进程当前打开文件的文件描述符，并包含指向系统级打开文件表中相应表项的指针

## 3. 文件存储空间的管理

①空闲区表法

<table><tr><td>序号</td><td>第一空闲盘块号</td><td>空闲盘块数</td></tr><tr><td>1</td><td>2</td><td>4</td></tr><tr><td>2</td><td>9</td><td>3</td></tr><tr><td>3</td><td>15</td><td>5</td></tr><tr><td>4</td><td></td><td></td></tr></table>

○属于连续分配方式，和内存的动态分配方式差不多，为每个文件分配一块连续的存储空间，再为所有外存的空闲区域建立一张空闲表，其中包括表项序号、该空闲区的第一空闲盘块号、该空闲区的空闲盘块数等信息，将所有空闲区按它们的起始盘块号递增的次序排列，即可形成空闲盘块表

○盘块的分配和回收也和内存的动态分配相似，首次适应算法、最佳适应算法等

②空闲链表法

○空闲盘块链：

![](images/p06_1eed5891db756aa2ebc35885f7640570fdd0ce8df2b6a7451b1a6504c851465c.jpg)

○将磁盘上的所有空闲空间以盘块为单位拉成一条链，其中的每个盘块都有指向后继盘块的指针

○当用户因创建文件而请求分配存储空间时，系统从链首开始依次摘下适当数目的空闲盘块分配给用户

○当用户因删除文件而释放存储空间时，系统便将回收的盘块依次挂在空闲盘块链的末尾

○分配和回收一个盘块的过程非常简单，但在为一个文件分配盘块时，可能要重复操作多次，分配和回收的效率较低

○因为它是以盘块为单位的，所以相应的空闲盘块链会很长

○空闲盘区链：

○将磁盘上的所有空闲盘区（每个盘区可包含若干个盘块）拉成一条链，在每个盘区上除了含有用于指示下一个空闲盘区的指针外，还应含有能指明本盘区大小（所含盘块数）的信息

○分配盘区的方法与内存分区的动态分配方法类似，通常采用首次适应算法

○在回收盘区时要将回收区与相邻接的空闲盘区合并

○这种方法的优缺点刚好与空闲链表法的优缺点相反，即分配与回收的过程比较复杂，但分配与回收的效率较高，每次会为文件分配多个连续的盘块，且空闲盘区链较短

## ③位示图

$$
\begin{array}{c c c c c} 0 & 1 & 2 & 3 \\ 4 & 5 & 6 & 7 \\ 8 & 9 & 1 0 & 1 1 \\ 1 2 & 1 3 & 1 4 & 1 5 \\ 1 6 & 1 7 & 1 8 & 1 9 \\ 2 0 & 2 1 & 2 2 & 2 3 \\ 2 4 & 2 5 & 2 6 & 2 7 \\ 2 8 & 2 9 & 3 0 & 3 1 \\ 3 2 & 3 3 & 3 4 & 3 5 \end{array}
$$

盘块情况

$$
\begin{array}{c c c c} 1 & 1 & 0 & 0 \\ 0 & 0 & 1 & 1 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 1 \\ 1 & 0 & 0 & 1 \\ 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 1 & 1 & 1 & 0 \\ 0 & 0 & 0 & 0 \end{array}
$$

对应位示图

\- 利用二进制的一位来表示磁盘中一个盘块的使用情况：0表示对应的盘块空闲，1表示对应的盘块已被分配
- 通常可用m×n个位来构成位示图，并使m×n等于磁盘的总块数

## ④成组链接法

![](images/p06_d50426bc8b5f5690f9a89643927186cd132e4c7ae9be729f90c6a444e729f63a.jpg)

## ○组织：

○空闲盘块号栈：用于存放当前可用的一组空闲盘块的盘块号（最多含100个盘块号），以及栈中尚有的空闲盘块（号）数N，N还兼作栈顶指针用

○文件区中的所有空闲盘块被分成若干个组：例如，将每100个盘块作为一组。假定盘上共有10 000个盘块，每块大小为1KB，其中第201～7 999号盘块用于存放文件，即作为文件区，这样，该区的最末一组盘块号为7 901～7 999；次末组盘块号为7 801～7 900，……第二组盘块号为301～400；第一组盘块号为201～300

\- 将每组含有的盘块总数N和该组所有的盘块号记入其前一组的第一个盘块中：各组的第一个盘块可链接成一条链
- 将第一组的盘块总数和所有的盘块号记入空闲盘块号栈中，作为当前可供分配的空闲盘块号

○最末一组只有99个盘块，其盘块号分别记入其前一组的S.free(1)～S.free(99)中，而在S.free(0)中则存放“0”，作为空闲盘块链的结束标志

○空闲盘块的分配与回收：

○从栈顶取出一空闲盘块号，并将与之对应的盘块分配给用户，栈损指针下移一格

若该盘块号已是栈底，即S.freco(0)，这是当前栈中最后一个可分配的盘块等，则由于在该遭读导所对应的盘块中记有下一组可用的盘块号，因此须调用磁盘读过程，将栈底盘块号所对应盘块的内容读入栈中，作为新的盘块号栈的内容，并把原栈底对应的盘块分配出去（其中有用的数据已读入栈中），然后分配一个相应的缓冲区，作为该盘块的缓冲区，最后把栈中的空闲盘块数减1并返回

○在系统回收空闲盘块时，将回收盘块的盘块号记入空闲盘块号栈的顶部，并执行空闲盘块数加1操作

○当栈中的空闲盘块号数目已达100时，表示栈已满，将现有栈中的100个空闲盘块号记入新回收的盘垛中，并将新回收盘块号作为新栈底

## 4. 虚拟文件系统VFS

![](images/p06_b898e7f868d9619c8c7ccc0d48546a5d81c3ac4460ec8656d5e2545df2b8a7c0.jpg)

○作为用户在访问文件的时候不需要了解不同文件系统的具体实现，这就是虚拟文件系统的功劳

\- 虚拟文件系统(VFS)把文件系统的相关操作和不同文件系统的具体细节分离开，为所有的设备提供了统一的接口，用户程序访问文件时，通过VFS提供的系统调用来操作不同文件系统的文件

○虚拟文件系统抽象出了四种对象类型，新的文件系统只要支持这些接口就可以直接使用：

○超级块对象：标识一个已安装的特定文件系统。对应之前提到的超级块，用来存储已安装文件系统的信息

○索引节点对象：索引节点和文件是一对一的关系，文件被访问时才在内存中创建索引节点对象

○目录项对象：包含关联索引节点的指针和指向父目录、子目录的指针

○文件对象：表示一个与进程相关的，已打开的文件

## 5. 文件系统挂载

○文件系统在被使用之前必须先挂载（Mount），即将某个设备上的文件系统与操作系统中的一个目录建立关联，这样用户就可以通过访问该目录来访问设备中的文件

○根文件系统是所有挂载的起点，其他文件系统都在其下扩展

○Windows系统：

○采用“驱动器号 + 路径”的方式（如C:\path\to\file）访问文件

○系统维护一个包含设备和卷信息的表，通过驱动器号来定位文件系统

Windows也支持将文件系统挂载到某个目录下的“挂载点”，类似UNIX的做法

○通过mount命令将设备挂载到一个目录（称为挂载点）

○根文件系统是所有其他文件系统的基础，其他文件系统必须挂载到根目录的某个子目录下才能访问

○卸载文件系统使用unmout命令

## 5 输入/输出管理

## 5.1 I/O管理概述

## 1. IO系统的功能、模型和接口

①I/O系统的基本功能

○隐藏I/O设备的细节：

$\bigcirc I / O$ 设备的类型非常多，且彼此间在很多方面都存在差异，为了对这些千差万别的I/O设备进行控制，通常会为它们配置相应的设备控制器，这是一种硬件设备，其中包含若干个用于存放控制命令和参数的寄存器，用户通过这些命令和参数，可以控制I/O设备执行所要求的操作

○I/O系统必须通过对I/O设备加以适当的抽象，以隐藏I/O设备的实现细节，仅向上层进程提供少量的、抽象的读/写命令，如read、write等

○保证设备无关性：

○用户不仅可以使用抽象的I/O命令，还可以使用抽象的逻辑设备名来使用设备，例如，当用户要输出打印时，他只须提供（读或）写的命令（用于提出对I/O设备的要求）和抽象的逻辑设备名，如/dev/printer，而不必指明具体是哪一台打印机

○对于OS本身而言，应允许在不需要将整个OS进行重新编译的情况下增添新的设备驱动程序，以方便新的I/O设备安装

○提高处理机和I/O设备的利用率：

○尽可能地让处理机和I/O设备并行操作，以提高它们的利用率

○要求处理机能快速响应用户的I/O请求，使I/O设备能够尽快运行起来

○要求尽量减少在每个I/O设备运行时处理机的干预时间

○对I/O设备进行控制：

○对I/O设备进行控制是设备驱动程序的功能之一

○确保对设备的正确共享：必须协调多个进程对同一设备的访问，防止竞争与冲突，保证共享有序进行

○处理错误:

○大多数的设备都包括了较多的机和电气部分，运行时容易出现错误和故障

○从处理的角度看，可以将错误分为临时性错误和持久性错误

○临时性错误：可通过重试操作来纠正它

$\bigcirc$ 持久性错误：需要向上层报告

②I/O系统的层次结构

![](images/p06_d469e9b97ad1cf525dadf9da7f0b2862ecd2b12b31d2c68a8d14ebc033622a24.jpg)

○用户层软件：用于提供与用户交互的接口，用户可直接调用该层所提供的与I/O操作有关的库函数对设备进行操作

○与设备无关的I/O软件：用于实现用户程序与设备驱动程序的统一接口、设备命名、设备保护以及设备的分配与释放等，同时为设备管理和数据传输提供必要的存储空间

○设备驱动程序：与硬件直接相关，用于执行系统对I/O设备发出的操作指令，换言之，是驱动I/O设备工作的驱动程序

○中断处理程序：用于保存被中断进程的CPU现场环境，保存完成后转入相应的中断处理程序处理中断，处理完成后再恢复被中断进程的CPU现场环境，最后返回被中断进程

## (2) I/O系统的模型

![](images/p06_dafec214211155969975e8686c6406ab8956603d9d2ba312c7a95be83da91bf9.jpg)

## OI/O系统的上/下接口：

O1/O系统接口：

○上接口是I/O系统接口，它是I/O系统与上层系统之间的接口，向上层系统提供对设备进行操作的抽象I/O

命令，以方便上层系统对设备进行使用

○有不少OS在用户层提供了与I/O操作有关的库函数供用户使用

○在上层系统中有文件系统、虚拟存储器系统以及用户进程等

○软件/硬件接口：

○下接口是软件/硬件接口

○它的上面是中断处理程序和用于不同设备的设备驱动程序

○它的下面是各种设备的控制器，如CD-ROM控制器、硬盘控制器、键盘控制

$\bigcirc I / O$ 系统的分层：与前面所述的I/O软件的分层相对应，I/O系统本身也可分为以下3个层次

## ○中断处理程序：

○它处于I/O系统的最低层，直接与硬件进行交互

○当有I/O设备发来中断请求信号时，在中断硬件做了初步处理后，便转向中断处理程序

○它首先保存被中断进程的CPU现场环境，然后转入相应设备的中断处理程序处理中断，在中断处理完成后又恢复被中断进程的CPU现场环境，并返回断点继续运行

## ○设备驱动程序：

○它处于I/O系统的次低层，是进程和设备控制器之间的通信程序

○将上层发来的抽象I/O请求转换为针对I/O设备的具体命令和参数，并把它们装入设备控制器中的命令寄存器和参数寄存器中，或者相反

○由于设备之间的差异很大，每类设备的驱动程序都不同，故必须由设备制造厂提供设备驱动程序，而不是由OS设计者来设计，因此，每当在系统中增加一个新设备时，都需要由设备制造厂提供新的驱动程序

## ○与设备无关的I/O软件：

O/I/O软件独立于具体使用的物理设备，由此带来的最大好处是提高了I/O系统的可适应性和可扩展性，使它

们能应用于许多类型的设备，而且在每次增加新设备或替换老设备时，都不需要对I/O软件进行修改，这

样就方便了系统的更新和扩展

○与设备无关的I/O软件的内容包括设备命名、设备分配、数据缓冲和数据高速缓冲等

## ④I/O系统的接口

○块设备接口：

○块设备：

○所谓块设备，是指数据的存取和传输都是以数据块为单位的设备

典型的块设备是磁盘，该设备的基本特征是传输速率较高，通常为每秒几十MB到几百MB，另一特征8号导址，即能指定数据的输入源地址以及输出的目标地址，可随机读/写磁盘中的任一块

○磁盘设备的I/O通常采用DMA方式

○隐藏了磁盘和二维结构：

○块设备接口将磁盘上的所有区从0到n-1依次编号，n是磁盘中的区总数，经过这样编号后，就可以把磁盘的二维结构变为线性序列

○在二维结构中，每个区的地址需要用磁道号和区号来表示，所以块设备接口隐藏了磁盘地址是二维结构的事实

○将抽象命令映射为低层操作：

○块设备接口支持上层发来的、面向文件或设备的打开、读、写和关闭等抽象命令

○该接口将上述命令映射为设备能识别的较低层的具体操作，例如，上层发来读磁盘命令时，它会先将抽象命令中的逻辑块号转换为磁盘的盘面号、磁道号和区号等

## ○流设备接口：

## ○字符设备：

○所谓字符设备，是指数据的存取和传输是以字符（字节）为单位的设备，如键盘、打印机等

○字符设备的基本特征是传输速率较低，通常为每秒几B至数千B。其另一特征是不可寻址，即不能指定数据的输入源地址以及输出的目标地址

○字符设备在I/O时通常采用中断驱动I/O方式

○get操作和put操作：

○由于字符设备是不可寻址的，因而对它只能采取顺序存取方式

○通常会为字符设备建立一个字符缓冲区（队列），设备的I/O字节流顺序地进入字符缓冲区（读入），或从字符缓冲区顺序地送出到设备（输出）

○用户程序获取或输出字节的方法是采用get操作和put操作：get操作用于从字符缓冲区取得一个字节（到内存），并将它返回给调用者；而put操作则用于将一个新字节（从内存）输出到字符缓冲区，以待送出到设备

○in-control指令:

○因字符设备的类型非常多，且差异甚大，所以为了以统一的方式来处理它们，通常会在字符设备接口中提供一种通用的in-control指令

○该指令中包含了许多参数，每个参数均表示一个与具体设备相关的特定功能

## ○网络通信接口：

○在现代OS中，都提供了面向网络的功能，但首先还需要通过某种方式，把计算机连接到网络上

○同时OS也必须提供相应的网络软件和网络通信接口，以使计算机能通过网络同网络上的其他计算机进行通信，或上网浏览信息

## 2 IO设备和设备控制器

## IV/O设备的类型

\- 性的婚特分册：

\~存储设备：用手存储信息的生整设备，请堂设备存款道缠物内存懂，些薯要级内待抛少障多，以情视虚

(1) 0 燃备：它又可分为输入投备、输出设备和交互式设备

输入设备：用于带收外部信息，如输查、做粉，约爆侵，我提管机缩

输出设备：用于将计算机处理后的信息递向处理机外部的设备，如打回底、重做库

○交互式设备：集成了上述同类设备，主要有意来图等，用于同步音乐同产奇令以及音专快充的情境。仿传输邀率分类：

○低速设备：传输速率仅为每秒几学节星数雷学节，典型的强速设备有错量，目标等

○中速设备：传输速率为每秒数十字节整数干方学节，典警的中速设备有行式打印机，置完打司机；按共享属性分类：

○独占设备：

○进程应互斥地访问此类设备，即系统一旦把此奥设备分配给其进程后，便由该递程稳占。直接用党照楼

○典型的独占设备有打印机、磁带机等

○系统在对独占设备进行分配时，还应考虑分配的安全性

○共享设备：

○在一段时间内允许多个进程同时访问的设备

○典型的共享设备是磁盘

## ②设备控制器的基本功能

○接收和识别命令：设备控制器能接收并识别处理机发来的多种命令。在控制器中具有相应的控制寄存器，用于存放楼载的命令和参数，并对所接收的命令进行译码

○数据交换：

○设备控制器能实现CPU与设备控制器之间、设备控制器与设备之间的数据交换

○CPU与设备控制器之间通过数据总线，由CPU并行地把数据写入设备控制器，或从设备控制器中并行地读出数据

$\bigcirc$ 设备控制器与设备之间通过寄存器，由设备将数据输入设备控制器，或由设备控制器传送数据给设备

○标志和报告设备的状态：设备控制器会记下设备的状态以供CPU了解

## ○地址识别：

$\bigcirc$ 设备控制器是一个可编址的设备，其必须能够识别自身所控制的每个设备的地址

○当控制一个设备时，其只有一个唯一的设备地址；当控制多个设备时，其含有多个设备地址，并使每个设备地址对应一个设备

○为使CPU能向（或从）寄存器中写入（或读出）数据，这些寄存器都应具有唯一的地址
○数据缓冲区：

○由于I/O设备的数据传输速率较低，而CPU和内存的速率却很高，故在设备控制器中必须设置一缓冲区

○在输出时，用此缓冲区暂存由主机高速传来的数据，然后再以I/O设备所具有的传输速率将缓冲区中的数据传送给I/O设备

○在输入时，缓冲区则用于暂存从I/O设备传来的数据，待接收到一批数据后，再将缓冲区中的数据高速地传送给主机

## ○差错控制：

○若发现传送中出现了错误，则通常会将差错检测码置位，并向CPU报告，于是CPU将本次传送来的数据作废，并重新进行一次传送

## ③设备与设备控制器之间的接口

![](images/p06_d2510004bf2c279c1209ca0c68e0db505999262d10e185aca5413066e23ca963.jpg)

\- I/O接口指主机与I/O设备之间设置的一个硬件电路及其相应的软件控制，在主机侧通过IO总线与内存、CPU相连
- 数据线：

○使用数据线在数据缓冲寄存器与内存或CPU的寄存器之间进行数据传送

○接口和设备的状态信息被记录在状态寄存器中，通过数据线将状态信息送到CPU，以供查用

○CPU对外设的控制命令也通过数据线传送，一般将其送到IO接口的控制寄存器

○因为状态寄存器和控制寄存器传送方向相反，CPU对它们的访问时间一般都是错开的，所以有的IO接口将它们合而为一

○地址线：

○用于给出要访问的IO接口中寄存器的地址，它和读/写控制信号一起被送到IO接口中的控制逻辑部件中

\- 其中地址信息用以选择和主机交换数据的寄存器，通过控制线传来的读/写控制信号也有可能参与地址译码
- 控制线：

○控制线中还有一些仲裁信号和握手信号等也可被IO接口使用，IO接口中的IO控制逻辑还要能对控制寄存器中的命令字进行译码

○将得到的控制信号通过外设界面控制逻辑送外设，同时将数据缓冲寄存器的数据发送到外设或从外设接收数据到数据缓冲寄存器

○数据线、地址线、控制线都是双向的，因为如果某个I/O接口能作为数据通信的主控设备（如DMA控制器），那么它就可以发起总线事务并控制总线进行数据传送，控制线上的控制信号由它决定，它的地址线方向是输出

## 3. 中断和中断处理程序

## ①异常

○内部异常由处理器内部异常引起的意外事件，通常和指令的执行有关

○分类:

○故障:

○引起故障的指令启动后、执行结束前被检测到的异常事件

○非法操作码、缺段或缺页、除数为0等都是故障

○自陷：

○预先安排的一种异常事件

事先在程序中用一条特殊指令或通过某种方式设定特殊控制标志来人为设置一个陷阱，当执行到被设置了陷阱的指令时，CPU在执行完自陷指令后，自动根据不同陷阱类型进行相应的处理，然后回到自陷指令的下一条执行

○断点调试、单步跟踪、系统调用指令、条件自陷指令等都是自陷指令

## ○终止:

○在指令执行过程中发生了使计算机无法继续执行的硬件故障

○控制器故障、存储器校验错等都是终止

## ②中断

○这种特殊事件与执行的指令无关，由CPU外部的I/O发出

$\bigcirc$ 程序执行过程中，若外设完成任务或发生某些特殊事件（如打印机缺纸、定时采样计数时间到、键盘换充满等），会向CPU发中断请求，要求CPU对这些情况进行处理

○每条指令执行完时，CPU会主动查询有没有中断请求，若有，则将下一条指令地址作为断点保存，然后转到相应的中断服务程序执行，结束后回到断点继续执行

○分类：

○可屏蔽中断：

○通过可屏蔽中断请求线INTR向CPU发出的中断请求

○CPU可以通过在中断控制器中设置相应的屏蔽字来屏蔽一个中断

○不可屏蔽中断：

○通过专门的不可屏蔽中断请求线NMI向CPU发出的中断请求，通常是非常紧急的硬件故障，如电源掉电等

## ③中断处理程序

![](images/p06_9c69c8d4ef9522789d9e3167384588d12c69a1b9c88689240e7dd785c91d2f73.jpg)

## ○测定是否有未响应的中断信号：

○每当设备完成一个字符（字或数据块）的读入（或输出），设备控制器便会向CPU发送一中断请求信号，请求

CPU将设备已读入的数据传送到内存的缓冲区中（读入），或者请求CPU将要输出的数据传送给设备控制器（输出）

$\bigcirc$ 程序每当执行完当前指令后，CPU都要测试是否有未响应的中断信号，没有则继续执行下一条指令，有则停止原有进程的执行，准备转去执行中断处理程序，即为把CPU的控制权转交给中断处理程序做准备

保护被中断进程的CPU现场环境：

![](images/p06_a979323dbd7b2e911ac9a8bd04e65ef74de5611dda3b04c7063e178e63f620cc.jpg)

○将断点（PC和PSW）保存在中断栈中

○将CPU现场（寄存器）保存在中断栈中

○转入相应设备的中断处理程序：

○由CPU对各个中断信号源进行测试，以确定引起本次中断的I/O设备，并向提供中断信号的设备发送确认信号

○在该设备收到确认信号后，就立即取消它所发出的中断请求信号

○将相应设备的中断处理程序的入口地址装入PC中，以便可自动转入相应设备的中断处理程序

○处理中断：对不同的设备有不同的中断处理程序

○恢复CPU现场环境后退出中断：

○将保存在中断栈中的被中断进程的CPU现场信息取出，并装入相应的寄存器中，其中包括该程序下一次要执行的指令的地址N+1、处理机状态字以及各通用寄存器和段寄存器的内容

O/I/O操作完成后，驱动程序必须检查本次I/O操作中是否发生了错误，并向上层软件报告，最终向调用者报告本次I/O的执行情况

## 4. IO设备的控制方法

①程序查询方式

![](images/p06_2943fc25e0b56a560957507a556f8a08015e338e257cf73ca2c0e125912d1d4c.jpg)  
程序轮询IO方式

![](images/p06_f78111c875f9ea9992ede16cc5b936b3b9ed175067aaddced4162b1d7f52f3dc.jpg)  
中断驱动IO方式  
DMA方式

○通过程序来定时或持续查询接口状态

\- 信息交换的控制完全由CPU执行程序实现，接口中设置一个数据缓冲寄存器和一个设备状态寄存器。主机进行I/O操作时，先发出询问信号，读取设备的状态并根据设备状态决定下一步操作究竟是进行数据传送还是等待
- CPU与I/O串行工作，且I/O时进程不会被阻塞（因为CPU一直没有离开当前进程）

○工作流程：

○CPU执行初始化程序，并预置传送参数

○向I/O接口发出命令字，启动I/O设备

○从外设接口读取其状态信息

○CPU不断查询I/O设备状态，直到外设准备就绪

○传送一次数据

○修改地址和计数器参数

○判断传送是否结束，若未结束转第三步，直到计数器为0

○两种查询方式：

○独占查询：一旦设备被启动，CPU就一直持续查询接口状态，CPU花费 $100\%$ 的时间用于IO操作，此时外设和

CPU完全串行工作

○定时查询：CPU周期性地查询接口状态，每次总是等到条件满足才进行一个数据的传送，传送完成后返回到用户程序，定时查询的时间间隔与设备的数据传输速率有关

## ②程序中断方式

○CPU在程序中安排好在某个时机启动某台外设，然后CPU继续执行当前的程序

一旦外设完成数据传送的准备工作，就主动向CPU发送中断请求，请求CPU为自己服务

○在可以响应中断的条件下，CPU暂时中止正在执行的程序，转去执行中断服务程序为外设服务，在中断服务程序中完成一次主机与外设之间的数据传送

○传送完成后，CPU返回原来的程序

## 中断响应过程：

○关中断

○保存断点：

○将PC和PSW的内容保存在栈或特定寄存器中

通常情况下，异常的断点是当前指令的地址（自陷除外），中断的断点则是下一条指令的地址引出中断服务程序：识别中断源（硬件向量法/软件查询法），将对应的服务程序入口地址送入程序计数PC

中断响应的条件：必须同时满足3个条件，CPU才会响应中断

OOPU处于开中断

至少要有一个未被屏蔽的中断请求

○当前指令刚执行完

## ○中断处理过程：

○前三步皆为硬件自动完成的中断隐指令阶段，之后为软件处理的中断服务程序

○单重中断：
○关中断
○识别中断源
○保存断点
○保护现场
○执行中断服务程序
○恢复现场
○开中断
○中断返回

## ○多重中断:

\- 关中断
- 识别中断源
- 保存断点
- 保护现场和屏蔽字
- 开中断
- 执行中断服务程序
- 关中断
- 恢复现场和屏蔽字
- 开中断
- 中断返回

## ③DMA（直接存储器存取）方式

![](images/p06_fcad4b41ea80aff1dd2e0a80e149d79f8b56dc2ca52921fe53b59c98b045dec7.jpg)

○主存和DMA接口之间有一条直接数据通路，DMA传送时，CPU让出总线控制权，由DMA控制器控制总线，通过“挪用”一个主存周期完成和主存之间的一次数据交换，或独占若干个主存周期完成一批数据的交换

ODMA方式传送数据不需要经过CPU，I/O与主机并行工作，程序和传送并行工作

○主要用于磁盘等高速设备数据传送

○DMA的传送方式：

○停止CPU访存：

○当I/O设备有DMA请求时，由DMA控制器向CPU发送一个停止信号，使CPU脱离总线，停止访问主存，直到DMA传送一块数据结束

○数据传送结束后，DMA控制器通知CPU可以使用主存，并把总线控制权还给CPU

## ○周期挪用：

○I/O设备有DMA请求时，CPU不在访存，此时I/O的访存请求与CPU未发生冲突

$\bigcirc$ I/O设备有DMA请求时，CPU正在访存，此时必须等待存取周期结束后，CPU再将总线占有权让出

$\bigcirc$ I/O和CPU同时请求访存，出现访存冲突，此时CPU要先暂时放弃总线占有权，此时由I/O设备挪用一个或几个存取周期，传送完一个数据后立即释放总线，是一种单字传输方式

## ○DMA与CPU交替访存：

○适用于CPU工作周期比主存存取周期长的情况

○可将一个CPU周期分为C1和C2两个周期，其中C1专供DMA访存，C2专供CPU访存

○这种方式不需要总线使用权的申请、建立和归还过程，总线使用权是通过C1和C2分时控制的○DMA的传送过程：

○DMA控制器的初始化（预处理）：

○准备内存区：若是从外设输入数据，则进行内存缓冲区的申请，对缓冲区初始化；若是输出数据到外设，则在内存准备好数据1

○设置传送参数：执行输入输出指令来测试外设状态，并对DMA控制器设置各种参数

○发送“启动DMA传送”命令，然后调度CPU执行其他进程

## ○DMA数据传送：

○CPU预置好DMA传送参数并发送“启动DMA传送”命令后，就把数据传送的工作交给了DMA控制器，整个DMA传送过程中不再需要CPU参与

○DMA控制器给出内存地址，读写线发命令，数据线给数据，每完成一个数据传送，字计数值减1并修改主存地址，字计数器位0时完成所有IO操作

○在DMA传输中，宏观上以数据块为单位进行传送，即一次总线请求对应一次数据块传输，但微观实现上，DMA寄存器的宽度通常只有一个字，因此一个数据块会被分解为多个字依次传输，整个过程由字计数器负责控制，确保完成完整的数据块传送

## ○DMA结束处理（后处理）：

○字计数器=0，则发出“DMA结束”中断请求信号给CPU，转入中断服务程序，做一些数据校验等后处理工作

## 5.2 设备驱动程序

## 1. 设备驱动程序概述

## ①设备驱动程序的功能

○接受上层软件发来的命令和参数，转换为与设备相关的底层操作序列(如逻辑盘块号转换为磁盘的磁道号、扇区号)

检查用户IO请求的合法性，了解IO设备的工作状态，传递与IO设备操作有关的参数，设置设备的工作方式

○发出IO命令，如果设备空闲则启动IO设备，设备忙碌则将请求者的请求挂在队列等待

\- 及时响应由设备控制器发来的中断请求，根据其中断类型，调用相应的中断处理程序进行处理

## ②设备驱动程序的特点

设备驱动程序是实现在与设备无关的软件和设备控制器之间通信和转换的程序，它将抽象的I/O请求转换成具体的I/O操作后传送给设备控制器，又把设备控制器中所记录的设备状态和I/O操作的完成情况及时地反映给请求I/O的进程

设备驱动程序与设备控制器以及I/O设备的硬件特性紧密相关，对于不同类型的I/O设备，应配置不同的设备驱动程序，但可以为相同的多个I/O设备设置一个设备驱动程序

设备驱动程序与I/O设备所采用的I/O控制方式紧密相关，常用的I/O控制方式是中断驱动I/O方式和DMA方式

○由于设备驱动程序与硬件紧密相关，因而其中的一部分必须用汇编语言书写，目前有很多设备驱动程序的基本部分都已固化在ROM中

○设备驱动程序应允许可重入，一个正在运行的设备驱动程序常会在一次调用完成前被再次调用

## ③设备处理方式

○为每类设备设置一个进程，专门用于执行这类设备的I/O操作，例如为所有的交互式终端设置一个交互式终端进程，活着为同一类型的打印机设置一个打印进程，这种方式比较适合于较大的系统

○在整个系统中设置一个I/O进程，专门用于执行系统中各类设备的I/O操作，也可以设置一个输入进程和一个输出进程，分别处理系统中的输入操作和输出操作

○不设置专门的设备处理进程，而只为各类设备设置相应的设备驱动程序，供用户或系统进程调用，这种方式目前用得较多

## 2. 设备驱动程序的执行过程

## ○将抽象要求转换为具体要求：

○由于用户及上层软件对设备控制器的具体情况毫无了解，因而只能发出命令（抽象要求），这些命令是无法传送给设备控制器的，所以需要将这些抽象要求转换为具体要求

○在OS中只有设备驱动程序是同时了解抽象要求和设备控制器中的寄存器情况的，也只有它才知道命令、数据和参数应分别送往哪个寄存器，所以由设备驱动程序负责完成转换

## ○校验服务请求：

○设备驱动程序在启动I/O设备之前，必须先检查该用户的I/O请求是不是该设备能够执行的，I/O系统可以根据具体情况做出不同的决定

## ○检查设备的状态：

○设备驱动程序在启动设备之前，要先把状态寄存器中的内容读入CPU的某个寄存器中，通过测试寄存器中的不同位来了解设备的状态

## ○传送必要的参数：

○在确定设备处于接收（发送）就绪状态后，便可向设备控制器的相应寄存器传送数据以及同控制本次数据传送有关的参数

## ○启动I/O设备：

○在完成上述各项准备工作后，驱动程序便可向设备控制器中的命令寄存器传送相应的控制命令

○对于字符设备，若发出的是写命令，则设备驱动程序会把一个字节（或字）传送给设备控制器；若发出的是读命

令，则设备驱动程序会等待接收数据，并通过读入设备控制器的状态寄存器中状态字的方法来确定数据是否到达

## 3. 设备驱动程序的框架

## ○设备驱动程序和外界的接口：

设备驱动程序与OS内核的接口：为了实现设备无关性，在UNIX和Linux系统中，设备被作为特别文件处理，用户的I/O请求、对命令的合法性检查以及参数处理任务等，都在文件系统中统一处理，只在需要各种设备执行具体操作时，系统才会通过相应的数据结构（如UNIX系统的块设备转接表、字符设备转接表等）转入不同的设备驱动程序

$\bigcirc$ 设备驱动程序与系统引导的接口：这一部分利用设备驱动程序对设备进行初始化，初始化内容包括为管理设备而分配的数据结构、设备的请求队列等

$\bigcirc$ 设备驱动程序与设备的接口：这一部分与具体设备密切相关，描述了设备驱动程序如何与设备交互作用 $\bigcirc$ 设备驱动程序的组成：

○设备驱动程序的注册与注销：

○设备驱动程序可在系统初启时初始化，也可在需要时动态加载

○初始化的一项重要工作就是设备登记（或注册），即把设备驱动程序的地址登记在设备表的相应表项中

○经登记后，只要知道设备的主设备号，就可以找到该类设备的各种驱动函数，在设备驱动程序上的其他内核模块中就可以看见这个模块

○当关闭设备时，要从内核中注销设备驱动程序

## ○设备的打开与释放：

○打开设备需要完成以下工作：增加设备的使用计数；检查设备的状态，以及是否存在设备尚未准备好或者类似的硬件问题

○若是首次打开，则初始化设备；识别次设备号；根据需要更新相关的数据结构

○释放设备又称关闭设备，是打开设备的逆过程，释放设备主要需要完成以下工作：释放打开设备时所分配的内存；若是最后一个释放，则关闭设备；减少设备的使用计数

## ○设备的读/写操作：

○设备驱动程序接受来自上层与设备无关软件的抽象请求，并使该请求得以执行

○如果请求到来时设备驱动程序是空闲的，它就会立即执行该请求；它若正忙于处理前面的请求，则把新请求放入未完成队列中，并尽快处理

○设备驱动程序确定发给设备控制器的命令后，会把它们写入设备控制器的设备寄存器中

## ○设备的控制操作：

○主要用于对特殊文件的低层参数进行操作

○如果对象是设备文件且有相应的I/O控制函数，则转到该函数，依据上层模块提供的I/O控制命令读取并设置有关的参数

## ○设备的中断与轮询：

○如果设备支持中断，则按照中断驱动I/O方式进行处理

○对于不支持中断的设备，读/写时需要轮询设备状态，以决定是否继续进行数据传送

## 5.3 设备独立性软件

## 1. 设备独立性软件概述

![](images/p06_6ed1ec58d1d8c8af2d3fccaf89b44119950512096db08fea5bfc44fd7c70f53c.jpg)

## ○提供设备驱动程序的统一接口：

○要求每个设备驱动程序与OS之间都有相同或相近的接口，使添加一个新的设备驱动程序变得很容易，同时在很大程度上方便了开发人员对设备驱动程序的编制

○要将抽象的设备名映射到适当的设备驱动程序上，或者说将抽象的设备名转换为具体的物理设备名，并进一步找到相应物理设备的设备驱动程序入口

○应对设备进行保护，禁止用户直接访问设备，以防止无权访问的用户使用设备

## ○缓冲管理：

无论是字符设备还是块设备，它们的运行速度都远低于CPU的速度，为了缓和CPU与I/O设备之间的矛盾、提高CPU的利用率，分别为字符设备和块设备配置了相应的缓冲区

## ○差错控制：

一般来说，设备出现故障后，主要由设备驱动程序对其进行处理，而与设备无关的I/O软件只处理那些设备驱动程序无法处理的错误

## ○独占设备的分配与回收：

○对于独占设备，为了避免各进程对独占设备的争夺，必须由系统来统一分配此类设备，而不允许进程自行使用。每当进程需要使用某独占设备时，必须先提出申请。OS接到对设备的请求后，先对进程所请求的独占设备进行检查，看该设备是否空闲。若空闲，则把该设备分配给请求进程。否则，进程将被阻塞，并放入该设备的请求队列中等待。等到其他进程释放该设备后，如果该设备的请求队列中存在进程，则将队列中的第一个进程唤醒，该进程得到设备后继续运行；否则，将该设备的状态置为“空闲”，实现设备回收

## ○提供独立于设备的逻辑数据块：

○不同类型的设备的数据交换单位是不同的，读取和传输数据的速率也各不相同，如字符设备以单个字节（字）为单位，块设备以一个数据块为单位

即使同一类型的设备，它们的数据交换单位的大小也是有差异的，如不同磁盘由于区大小的不同，可能会造成数据块大小的不一致

○与设备无关软件应能隐藏这些差异而使用逻辑设备，并向上层软件提供大小统一的逻辑数据块

## 2. 设备分配与回收

①设备分配中的数据结构

设备控制表DCT:

![](images/p06_77d3f435706d321821fd6730b27c95f65ad4d63670f53b577b9cbd7f45d2f522.jpg)

○系统为每个设备都配置了一张设备控制表，用于记录设备的情况

○在DCT中，除了有用于指示设备类型的字段type和设备标识符deviceid外，还应有下列字段：

○设备队列的队首指针：凡因请求本设备而未得到满足的进程，应将其PCB按照一定的策略排成一个设备请求队列，其队首指针指向队首PCB

○设备状态：用于表示当前设备的状态（忙/闲）

○与设备连接的控制器控制表指针：该指针指向该设备所连接的控制器的控制表

○重复执行次数（或时间）：由于外部设备在传送数据时较易发生数据传送错误，因此在许多系统中规定了设备在工作中发生错误时应重复执行的次数，在重复执行中，若能够正常传送，则仍认为传送成功，仅当重复执行次数达到规定值而仍不成功时，才认为传送失败

○当某进程释放某设备，且无其他进程请求该设备时，系统将该设备DCT中的设备状态改为空闲即可实现设备回收

<table><tr><td>控制器标识符:controllerid</td></tr><tr><td>控制器状态:忙/闲</td></tr><tr><td>与控制器连接的通道控制表指针</td></tr><tr><td>控制器队列的队首指针</td></tr><tr><td>控制器队列的队尾指针</td></tr></table>

控制器控制表

![](images/p06_31f7a5a2df256a52aa9df0464676cf2bcdbeec19fd269d4a18815b6571c4ec62.jpg)  
通道控制表

○控制器控制表COCT：系统为每个控制器都设置了用于记录控制器情况的控制器控制表

○通道控制表CHCT：每个通道都有一张通道控制表

○系统设备表SDT：系统范围的数据结构，记录了系统中全部设备的情况，每个设备占一个表目，其中包含设备类型、设备标识符、DCT及设备驱动程序入口等项

②设备分配时应考虑的因素

○设备的固有属性：

○独占设备的分配策略：将一个设备分配给某进程后，便由该进程独占该设备，直至该进程完成或释放该设备

○共享设备的分配策略：对于共享设备，可将其同时分配给多个进程使用，此时须注意对这些进程访问该设备的先后次序进行合理调度

○虚拟设备的分配策略：虚拟设备属于可共享设备，可以将它同时分配给多个进程使用

○设备分配算法：

○FCFS算法：该算法根据各进程对某设备提出请求的先后次序，将这些进程排成一个设备请求队列，设备分配程序总会把设备首先分配给队首进程

○最高优先级优先算法：在利用该算法形成设备队列时，优先级高的进程会排在设备队列前面，而对于优先级相同的I/O请求，则按FCFS原则排队

设备分配中安全性：

○安全分配方式：每当进程发出I/O请求后，便进入阻塞状态，直到其I/O操作完成时才被唤醒。在采用该策略时，进程一旦获得某种设备后便会阻塞，不能再请求任何资源，而在它阻塞时又不保持任何资源。因此，这种分配方式弃了造成死锁的四个必要条件之一的“请求和保持”条件，故设备分配是安全的。其缺点是CPU与I/O设备是顺序工作的

○不安全分配方式：在这种分配方式中，进程在发出I/O请求后仍继续运行，需要时又会发出第二个I/O请求、第一个I/O请求等。仅当进程所请求的设备已被另一进程占用时，才进入阻塞状态。该策略的优点是，一个进程可同时操作多个设备，这使进程能够迅速推进。其缺点是分配不安全，因为这种分配方式可能具备“请求和保持”条件，从而可能造成死锁。因此，在设备分配程序中，应对本次的设备分配是否会发生死锁进行安全性计算，仅当计算结果表明分配安全时，才进行设备分配

## ③独占设备的分配程序

○分配设备：先根据I/O请求中的物理设备名，查找SDT，从中找出该设备的DCT，再根据DCT中的设备状态字段获知该设备是否正忙。若忙，则将请求I/O的进程的PCB挂在设备队列上。否则，按照一定的算法计算本次设备分配的安全性。如果不会导致系统进入不安全状态，则将设备分配给请求进程。否则，仍将其PCB插入设备等待队列

O分配控制器：在系统把设备分配给请求I/O的进程后，再到其DCT中找出与该设备连接的控制器的COCT，从COCT的状态字段中可知该控制器是否正忙。若忙，则将请求I/O进程的PCB挂在该控制器的等待队列上。否则，将该控制器分配给进程

O分配通道：在该COCT中又可找到与该控制器连接的通道的CHCT。根据CHCT内的状态信息可知该通道是否正忙。若忙，则将请求I/O的进程挂在该通道的等待队列上；否则，将该通道分配给进程。只有在设备、控制器和通道三者都分配成功时，这次的设备分配才算成功。然后，便可启动该I/O设备进行数据传送

## 3. 逻辑设备名映射到物理设备名

## ①逻辑设备表

○在逻辑设备表的每个表目中包含3项内容：逻辑设备名、物理设备名和设备驱动程序的入口地址

○当进程用逻辑设备名请求分配I/O设备时，系统会根据当时的具体情况为它分配一台相应的物理设备

○与此同时，在逻辑设备表上会建立一个表目，填上应用程序中使用的逻辑设备名和系统分配的物理设备名，以及该设备驱动程序的入口地址

○当以后进程再利用该逻辑设备名请求I/O操作时，系统通过查找逻辑设备表便可找到该逻辑设备所对应的物理设备及其设备驱动程序

## ②逻辑设备表的设置

<table><tr><td>逻辑设备名</td><td>物理设备名</td><td>设备驱动程序的入口地址</td></tr><tr><td>/dev/tty</td><td>3</td><td>1024</td></tr><tr><td>/dev/printer</td><td>5</td><td>2046</td></tr><tr><td>...</td><td>...</td><td>...</td></tr></table>

格式一

<table><tr><td>逻辑设备名</td><td>物理设备名</td></tr><tr><td>/dev/tty</td><td>3</td></tr><tr><td>/dev/printer</td><td>5</td></tr><tr><td>...</td><td>...</td></tr></table>

格式二

## ○第一种方式：

○在整个系统中只设置一张逻辑设备表

○由于系统中所有进程的设备分配情况都记录在同一张逻辑设备表中，因而不允许在逻辑设备表中存在相同的逻辑设备名，这就要求所有用户都不能使用相同的逻辑设备名

○这种方式主要用于单用户系统

## ○第二种方式：

○是为每个用户设置一张逻辑设备表

○每当用户登录系统时，系统便会为该用户建立一个进程，同时也会为之建立一张逻辑设备表，并将该表放入进程的PCB中

## A. 缓冲区管理

## ①缓冲的引入

備和CPU I/O设备间速度不配的矛盾

减少对CPU中断的频率，放对CPU中断响应时间的限制

解决数据度不配的问题

提高CPU I/O设备之间的并行性

②单缓冲区和双缓冲区

![](images/p06_d095e1ec0135b6f188f72a9a2baa8022ae5fba64a5642b81d24c2525c6fb2339.jpg)

○单缓冲区：每一块数据处理时间为Max(C,T)+M

○T=C时，处理一块数据的时间是M+T或M+C

![](images/p06_9e22a07400c2b155a7af04068013349577a99d93914879271604a9efd5043344.jpg)

○T>C时，处理一块数据的时间是M+T

![](images/p06_4b173df1dbbc54732aab827444bd9abe1dd358855ee0b8dd12de9ffd6d0a2b2c.jpg)

$\bigcirc T < C$ 时，处理一块数据的时间是 $M + C$

![](images/p06_530a502de6448829e3a1c0d396710cecda46e8750c3129a8ef5eb1370c0a9ae7.jpg)

○双缓冲区：每一块数据处理时间为Max(C+M,T)

![](images/p06_837be35e86746b0be9ce1a60b65c8e39e01cff34a2edcc0885ccbe62b666c740.jpg)

○若C+M<T，可让块设备连续输入

○若C+M>T，可使CPU不必等待设备输入

\- 如果在实现两台机器之间的通信时仅为它们设置了单缓冲区，那么它们之间在任一时刻都只能实现单方向的数据传输
- 为了实现双向数据传输，必须在两台机器中都设置两个缓冲区，一个用作发送缓冲区，另一个用作接收缓冲区

![](images/p06_ced24144d70a00e6318fada6b3e92a68be104099a68fc9885b8691ea4abec64c.jpg)  
单缓冲区

![](images/p06_e81bbf817b627b046ce7b97f8be3f71889f703bda280915f4bdc92d979f65e3c.jpg)  
双缓冲区

## ③环形缓冲区

![](images/p06_89f98e0f68ddb9fb75c4711c0f301fca65c2eafc333710b607945e38ba3e2938.jpg)

## ○组成:

○多个缓冲区：在环形缓冲区中包含多个缓冲区，各缓冲区的大小相同。作为输入的多缓冲区可分为3种类型：用于装输入数据的空缓冲区R、已装满数据的缓冲区G、计算进程正在使用的现行工作缓冲区C

○多个指针：作为输入的缓冲区可设置3个指针：用于指示计算进程下次可用缓冲区G的指针Nextg，用于指示输入进程下次可用空缓冲区R的指针Nexti，以及用于指示计算进程正在使用的缓冲区C的指针Current
○使用：

○Getbuf过程：

○该过程将由指针Nextg所指示的缓冲区提供给进程使用，须把它改为现行工作缓冲区，并令Current指针指向该缓冲区的第一个单元，同时将Nextg移向下一个可用缓冲区G

○每当输入进程要使用空缓冲区来装入数据时，也调用Getbuf过程，由该过程将指针Nexti所指示的缓冲区提供给输入进程使用，同时将Nexti指针移向下一个空缓冲区R

○Releasebuf过程：

○当计算进程把C缓冲区中的数据提取完毕时，便调用Releasebuf过程，将缓冲区C释放，此时，把该缓冲区由当前（现行）工作缓冲区C改为空缓冲区R

○当输入进程把缓冲区装满时，也应调用Releasebuf过程，将该缓冲区释放，并将其改为可用缓冲区G
○进程间的同步问题：

## ○Nexti指上Nextg指针：

○这意味着输入进程输入数据的速度大于计算进程处理数据的速度，已把全部可用的空缓冲区装满，再无缓冲区可用

○此时，输入进程应阻塞，直到计算进程把某个缓冲区中的数据全部提取完，使之成为空缓冲区R，并调用Releasebuf过程将它释放后，才可将输入进程唤醒。这种情况被称为“系统受计算限制”

## ○Nextg指上Nexti指针：

这意味着输入数据的速度小于计算进程处理数据的速度，使装有输入数据的缓冲区都被抽空，再无装有数据的缓冲区供计算进程提取数据

○这时，计算进程只能阻塞，直至输入进程又装满某个缓冲区，并调用Releasebuf过程将它释放后，才可将计算进程唤醒，这种情况被称为“系统受I/O限制”

## ④缓冲池

![](images/p06_bc1ff6f20d05b179b2d52df37640bd811cc91c42a77719bf165da9cb42a7cb76.jpg)

为了提高缓冲区的利用率，引入并广泛应用既可用于输入、又可用于输出的（公用）缓冲池（buffer pool），该池中设置了多个可供若干进程共享的缓冲区

缓冲区仅是一组内存块的链表，而缓冲池则是包含了一个用于管理自身的数据结构和一组操作函数的管理机制，用于管理多个缓冲区

## ○组成：

○空缓冲队列emq：这是由空缓冲区所链成的队列，其队首指针F(emq)和队尾指针L(emq)分别指向该队列的首缓冲区和尾缓冲区

○输入队列inq：这是由装满输入数据的缓冲区所链成的队列，其队首指针F(inq)和队尾指针L(inq)分别指向输入队列的队首缓冲区和队尾缓冲区

○输出队列outq：这是由装满输出数据的缓冲区所链成的队列，其队首指针F(outq)和队尾指针L(outq)分别指向该队列的队首缓冲区和队尾缓冲区

○4种工作缓冲区：用于收容输入数据的工作缓冲区、用于提取输入数据的工作缓冲区、用于收容输出数据的工作缓冲区以及用于提取输出数据的工作缓冲区

## ○工作方式：

○收容输入：输入进程可调用Getbuf(emq)过程，从空缓冲区队列emq的队首摘下一空缓冲区，并把它作为收容输入工作缓冲区hin。然后，把数据输入其中，装满后再调用Putbuf(inq, hin)过程，将它挂在输入队列ing上

○提取输入：计算进程可调用Getbuf (inq)过程，从输入队列inq的队首取得一缓冲区，并将它作为提取输入工作缓冲区sin，计算进程从中提取数据。计算进程用完该数据后，再调用Putbuf(emq, sin)过程，将它挂到空缓冲区队列emq上

○收容输出：计算进程可调用Getbuf(emq)过程，从空缓冲区队列emq的队首取得一空缓冲区，并将它作为收容输出工作缓冲区hout。当其中装满输出数据后，再调用Putbuf(outq, hout)过程，将它挂在输出队列outq末尾

○提取输出：输出进程可调用Getbuf(outq)过程，从输出队列的队首取得一装满输出数据的缓冲区，并将它作为提取输出工作缓冲区sout。在数据提取完后，再调用Putbuf(emq, sout)过程，将它挂在空缓冲区队列emq末尾

## 5.4 用户层的I/O软件

## 1. 系统调用与库函数

①系统调用

![](images/p06_bc7496330915cc18ee01eb46159bc4159aab680bd4e213d29711eacfbf4bd042.jpg)

○应用程序可以通过系统调用间接地调用OS中的I/O过程，对I/O设备进行操作

○当应用程序需要执行某种I/O操作时，在应用程序中必须使用相应的系统调用。当OS捕获到应用程序中的该系统调用后，便会将CPU的状态从用户态转换到内核态，然后转向OS中的相应过程，由该过程执行所需的I/O操作。执行完成后，系统又将CPU状态从内核态转换到用户态，返回应用程序继续执行

○由OS向用户提供的所有功能，用户进程都必须通过系统调用来获取，系统调用是应用程序取得OS所有服务的唯一途径
○在早期的OS中，系统调用是以汇编语言形式提供的，因此只有在用汇编语言书写的程序中才能直接使用系统调用，这对用户是非常不方便的；后来在C语言中，首先提供了与系统调用相对应的库函数

## ②库函数

○在C语言以及UNIX系统中，系统调用（如read）与各系统调用所使用的库函数（如read）之间，几乎是一一对应的

○内核提供了OS的基本功能，而库函数扩展了OS内核，使用户能方便地取得OS的服务

○在许多现代OS中，系统调用本身已经采用C语言编写，并以函数形式提供，因此在使用C语言编写的用户程序中可以直接使用这些系统调用

## 2. 假脱机系统SPOOLING

①假脱机系统的组成

![](images/p06_eba6e96bb6dcfcd67270f9b762bbbae920f435ff411042417e1d63695535fc80.jpg)

○输入井和输出井：

○磁盘上开出来的两个存储区域

○输入模拟脱机输入时的磁盘，用于收容I/O设备输入的数据

○输出模拟脱机输出时的磁盘，用于收容用户程序的输出数据

○输入/输出中的数据一般以文件的形式组织管理，一个文件仅存放某一个进程的输入（或输出）数据，所有进程的数据输入（或输出）文件可链接成为一个输入（或输出）队列
输入缓冲区和输出缓冲区：

○这是在内存中开的两个缓冲区，用于缓和CPU和磁盘之间速度不匹配的矛盾

○输入缓冲区用于暂存由输入设备传送来的数据，之后再将其传送到输入

○输出缓冲区用于暂存从输出井传送来的数据，之后再将其传送到输出设备

○输入进程（预输入进程）用于模拟脱机输入时的外围控制机，将用户要求的数据从输入设备传送到输入缓冲区，再存放到输入

○当CPU须输入数据时，直接从输入读入内存

○输出进程（缓输出进程）用于模拟脱机输出时的外围控制机，把用户要求输入的数据从内存传送（并存放）到输出，待输出设备空闲时，再将输出中的数据经输出缓冲区输出至输出设备

## ○井管理程序：

○用于控制作业与磁盘之间信息的交换

○当作业执行过程中向某台设备发出启动输入或输出操作请求时，由OS调用管理程序，由该程序控制从输入读取信息或将信息输出至输出

![](images/p06_b031cf93ef88a6abdad7ff0342c1622cd437437fce47cfe70e909967acab74a1.jpg)

## ②假脱机系统的特点

O提高了I/O速度：这里对数据所执行的I/O操作，已从对低速I/O设备执行的I/O操作演变为对磁盘缓冲区中的数据进行的存取操作，如同脱机输入/脱机输出一样，提高了I/O速度，缓和了CPU与低速I/O设备之间速度不匹配的矛盾

○将独占设备改造为共享设备：在假脱机打印机系统中，实际上并没有为任何进程分配设备，而只是在磁盘缓冲区中为进程分配了一个空闲盘块和建立了一张I/O请求表，这样就可以把独占设备改造成共享设备

○实现了虚拟设备功能：宏观上，虽然多个进程在同时使用一台独占设备，但对于每个进程而言，它们都会认为自己独占了一个设备，该设备只是逻辑上的设备，假脱机打印机系统实现了将独占设备变换为若干台对应的逻辑设备的功能

## ③假脱机打印系统

![](images/p06_a099a42726ef95617e0e374a9229d2455f1974c0c66529c0c1392b5ffcd6f01d.jpg)

## ○组成：

○磁盘缓冲区：在磁盘上开的一个存储空间，用于暂存用户程序的输出数据，在该缓冲区中可以设置几个盘块队列，如空盘块队列、满盘块队列等

○打印缓冲区：用于缓和CPU和磁盘之间速度不匹配的矛盾，设置在内存中，用于暂存从磁盘缓冲区发送来的数据，以后会再传送给打印设备进行打印

○假脱机管理进程和假脱机打印进程：由假脱机管理进程为每个要求打印的用户数据建立一个假脱机文件，并把它放入假脱机文件队列中，由假脱机打印进程依次对队列中的文件进行打印

○每当用户进程发出打印输出请求时，假脱机打印机系统并不会立即把打印机分配给该用户进程，而是会由假脱机管理进程完成两项工作：

○在磁盘缓冲区中为之申请一个空闲盘块，并将要打印的数据送入其中暂存

○为用户进程申请一张空白的用户请求打印表，并将用户的打印要求填入其中，再将该表挂到假脱机文件队列上

○在这两项工作完成后，虽然还没有进行任何实际的打印输出，但对于用户进程而言，其打印请求已经得到了满足，打印输出任务已经完成

真正的打印输出是假脱机打印进程负责的，当打印机空闲时，该进程首先从假脱机文件队列的队首摘取一张请求打印表，然后根据表中的要求将要打印的数据由磁盘缓冲区传送到内存缓冲区，再交付打印机进行打印

○一个打印任务完成后，假脱机打印进程将会再次查看假脱机文件队列，若队列非空，则重复上述工作，直至队列为空

○此后，假脱机打印进程会将自己阻塞起来，仅当再次有打印请求时，其才会被重新唤醒运行

○对每个用户而言，系统并非即时执行其程序输出数据的真实打印操作，而只是即时将数据输出到缓冲区，这时的数据并未真正被打印，只是让用户感觉系统已为他打印；真正的打印操作，是在打印机空闲且该打印任务在等待队列中已排到队首时进行的

○打印操作本身也是利用CPU的一个时间片，没有使用专门的外围机

○以上过程是对用户屏蔽的，用户不可见

## 6.5 磁盘与固态硬盘

## 1. 磁盘的结构

①基本结构

![](images/p06_fef4aaf9c8a101686cd52d977a4e10f024219cd91994fe9fdec61b3904e54cbe.jpg)

○磁盘可包括一个或多个物理盘片，每个盘片有一个或两个盘面（surface），每个盘面上有若干条磁道（track），磁道之间留有必要的间隙

○每条磁道又从逻辑上被划分成若干个区（sectors），软盘大约为8至32个区，硬盘则可多达数百个区

○一个扇区称为一个盘块（或数据块），各扇区之间保留一定的间隙

○一个物理记录存储在一个区上，磁盘上能存储的物理记录数目是由区数、磁道数以及磁盘面数所决定的

②温切斯特盘

![](images/p06_0b39df41291541afae7930c51e4ced4c73c7c0e8512f261c009ef4011492d2d4.jpg)

\- 每条磁道含有30个固定大小的区，每个区容量为600B，其中512B存放数据，其余字节用于存放控制信息
- 每个区包括两个字段：

○标识符字段，其中一个字节的Synch具有特定的位图像，其作为该字段的定界符，可利用磁道号、磁头号及区号三者来标志一个区，CRC字段用于段校验

数据字段，存放512B的数据

③磁盘初始化

○低级格式化：划分扇区

O分区：划分C盘、D盘等类似的分区，每个分区由一个或多个柱面组成，每个分区的起始扇区和大小都记录在磁盘主引导记录的分区表中

○高级格式化：将初始的文件系统数据结构存储在磁盘上，即设置一个引导块、空闲存储管理、根目录和一个空文件系统，同时在分区表中标记该分区所使用的文件系统

④磁盘的访问时间

○ 寻道时间 $T_{s}$ :

○把磁头移动到指定磁道上所经历的时间

○一般取启动磁头臂的时间s+跨越n条磁道的时间m\*n，即 $T_{s}=s+mn$

○平均旋转延迟时间Tr:

○某扇区移动到磁头下面所经历的时间

○一般取磁盘转半圈所需要的时间，若磁盘转速为r转每秒，则取 $T_{r}=\frac{1}{2r}$

○传输时间：

○从磁盘读出数据或向磁盘写入数据所经历的时间

○一般取(读写数据量占整个磁道的比例)\*磁盘转一圈的时间，设要读写b字节，磁盘转速为r转每秒，一个磁道共N字节，则为 $T_{t}=\frac{b}{rN}$

⑤减少磁盘延迟时间的方法

![](images/p06_321469256b257920a3517b351cee65854838225db8f609792e20f9675f8bab54.jpg)  
连续编号

![](images/p06_797dec25d8b5ef66defaaee7dc2c1ebd7ce186bd306c054a3a49721ed0c0f338.jpg)  
交替编号

○磁盘是连续自转的设备，读入一个扇区以后需要经过短暂的处理才能开始读下一个扇区
○可以对一个盘面的扇区进行交替编号，这样可以减少读入多个连续块时所用时间

## 2. 磁盘调度算法

①FCFS调度算法

如磁盘请求队列中请求顺序为55,58,39,18,90,160,150,38,184,磁头初始位置100，采用FCFS算法磁头运动过程如下

![](images/p06_a7e688d62f2e0c2eeb3b71516d4d9c093d94c955ccd41bf9d75214a1949e94cf.jpg)

○FCFS调度算法是最简单的磁盘调度算法

○它根据进程请求访问磁盘的先后次序进行调度

○此算法的优点是公平、简单，且每个进程的请求都能依次得到处理，不会出现某一进程的请求长期得不到满足的情况

○此算法由于未对寻道进行优化，平均寻道时间可能较长

## SSTF调度算法

如前故请求队列中请求顺序为55,58,39.18,90,160,150，纳(A4)赛步频级免费(160)，费由对口赛法微步运动过程如下

![](images/p06_35aac1b6836f1df5b044a789b59fa6840c705ac09436b035293e2908e1e74261.jpg)

磁头共移动 $(10 + 32 + 3 + 16 + 1 + 20 + 132 + 10 + 24) = 248$ 个链道平均导道长度 $= 248 / 9 = 27.5$

OSSTF调度算法要求访问的磁道与当前磁头所在的磁道商最近，以使每次的导道时间最短

○这种算法不能保证平均寻道时间最短

○可能造成饥饿：

如磁盘请求队列中请求顺序为55,58,39,18,90,160,150,38,184,磁头初始位置100，采用SSTF算法磁头运动过程如下

![](images/p06_bccee68fe183aeafe57e309a21d1c3d6c2e31758977948f908ddb9dd536ad624.jpg)

饥饿现象：假设此时一直有18附近的磁道访问申请，那距离远的磁道请求将一直得不到满足（如请求顺序中不断加入17,19,17,19……）

## ③SCAN调度算法（电梯调度算法）

如磁盘请求队列中请求顺序为55,58,39,18,90,160,150,38,184,磁头初始位置100，采用SCAN算法磁头运动过程如下

![](images/p06_fe1aeb858e8f2950996b74e99136dd4046c9df1d62abbcb0947ee195866d7791.jpg)

○在SSTF的基础上规定磁头移动方向，只有碰到最内外侧端点才允许反向移动，来防止产生饥饿

○LOOK调度：磁头移动到最远端的请求就可以返回，不需要到达磁盘端点

④CSCAN调度算法

如磁盘请求队列中请求顺序为55,58,39,18,90,160,150,38,184,磁头初始位置100，采用SCAN算法磁头运动过程如下

![](images/p06_07bdf644318f1e6ed55a50e5b28e68d8bb23a21f28d0297e0eca7406d7c0f861.jpg)

○在SCAN算法的基础上，规定磁头只能单向移动，返回的时候直接返回起始端不服务任何请求

OC-LOOK调度：磁头移动到最远端的请求就可以返回，不需要到达磁盘端点

## 3. 提高磁盘IO速度的途径

## ①提前读

在如果采用顺序访问方式到文件进行访问，则可以预知下一次要读的盘块，此时可采取预先读的方式，即在读当前该的同时要求将下一个盘块（提前读的盘块）中的数据也读入缓冲区

○当下一次要读读盘块中的数据时，由于其已被提前读入缓冲区，因而此时可直接从缓冲区中取得下一个盘块的数据。而无须再去启动磁盘I/O，从而大大减少了读数据的时间，有效地提高了磁盘I/O的速度

## ②延迟写

○延迟写是指缓冲区A中的数据本应立即写回磁盘，但考虑到该缓冲区中的数据可能会在不久之后再次被本进程或其他进程访问（共享资源），因而并不会立即将该缓冲区A中的数据写回磁盘，而是会将它挂在空闲缓冲区队列的末尾

随着空闲缓冲区的使用，缓冲区也会缓缓往前移动，直至移到空闲缓冲队列之首，当再有进程申请到该缓冲区时，筑得该缓冲区中的数据写回磁盘，同时把该缓冲区作为空闲缓冲区分配出去

只要该缓冲区仍在队列中，任何访问该缓冲区中的数据的进程就都可以直接读出其中的数据而不必访问磁盘

## ③优化物理块的分布

○在采用链接组织方式和索引组织方式时，可以将一个文件分散存储在磁盘的任意位置，但如果过于分散，则会增加磁头的移动距离，所以如果将多个数据块安排在属于同一条磁道的盘块上，则显然会由于消除了磁头在磁道间的移动而大大提高对这些盘块的访问速度

## 4. 固态硬盘SSD

## ①特点

O基于闪存（Flash Memory）

○随机访问速度快

○能耗低，抗震性强，安全性高，易磨损

## ②结构

![](images/p06_f1b121b0e80c0d9d7458ba07ff8774fa95ff3e72bf0139922b8ec40a63919518.jpg)

○一个闪存由B块组成，每块由P页组成

○数据以页为单位读写

○只有在一页所属的块整个被擦除后，才能写这一页。一旦一个块被擦除，块中的每个页都可以直接再写一次

○随机写很慢，首先因为擦除块比较慢，其次因为如果试图修改一个包含已有数据的页P，那么这个块中所有含有有用数据的页都必须被复制到一个新块中才能进行对页P的写操作

○某个块进行了约10万次重复写之后就会磨损，不能再使用

---

<!-- 分块 07: p445-506 -->

## 索引

1 计算机网络概述

<table><tr><td>页码</td><td>知识点</td></tr><tr><td>3</td><td>互连网、互联网、计算机网络的组成、三种交换方式</td></tr><tr><td>5</td><td>计算机网络的分类、计算机网络的性能指标</td></tr><tr><td>6</td><td>计算机网络的分层结构</td></tr></table>

2 物理层

<table><tr><td>页码</td><td>知识点</td></tr><tr><td>8</td><td>物理层特性、通信基础</td></tr><tr><td>10</td><td>物理层传输媒体</td></tr><tr><td>11</td><td>物理层设备</td></tr></table>

3 数据链路层

<table><tr><td>页码</td><td>知识点</td></tr><tr><td>13</td><td>数据链路、数据链路层信道类型、封装成帧</td></tr><tr><td>14</td><td>差错检测</td></tr><tr><td>16</td><td>可靠传输</td></tr><tr><td>17</td><td>介质访问控制</td></tr><tr><td>21</td><td>局域网</td></tr><tr><td>24</td><td>VLAN</td></tr><tr><td>25</td><td>广域网、PPP协议</td></tr><tr><td>26</td><td>数据链路层设备</td></tr></table>

4 网络层

<table><tr><td>页码</td><td>知识点</td></tr><tr><td>28</td><td>网络层设计思路、网络层两个层面、虚拟互连网络、网际协议IP</td></tr><tr><td>32</td><td>MAC地址和IP地址</td></tr><tr><td>33</td><td>地址解析协议ARP、IP转发分组的过程</td></tr><tr><td>34</td><td>网际控制报文协议ICMP</td></tr><tr><td>36</td><td>IPv6</td></tr><tr><td>38</td><td>路由选择协议</td></tr><tr><td>42</td><td>IP多播</td></tr><tr><td>43</td><td>网际组管理协议IGMP</td></tr><tr><td>44</td><td>网络地址转换NAT、移动IP</td></tr><tr><td>45</td><td>网络层设备</td></tr></table>

5 传输层

<table><tr><td>页码</td><td>知识点</td></tr><tr><td>48</td><td>传输层设计思路、传输层的功能、端口、套接字、UDP用户数据报</td></tr><tr><td>50</td><td>传输控制协议TCP</td></tr></table>

6 应用层

<table><tr><td>页码</td><td>知识点</td></tr><tr><td>56</td><td>网络应用模型、域名系统DNS</td></tr><tr><td>58</td><td>文件传输协议FTP、电子邮件</td></tr><tr><td>60</td><td>万维网</td></tr><tr><td>62</td><td>动态主机配置协议DHCP</td></tr><tr><td>63</td><td>常见应用层协议</td></tr></table>

1 计算机网络概述

<table><tr><td rowspan="2">互连网Internet</td><td colspan="5">网络由结点和连接这些结点的链路组成,结点可以是计算机、集线器、交换机、路由器等,链路可以是有线或无线链路,由这些网络互连的计算机网络称为互连网</td></tr><tr><td colspan="5">互连网可以使用任意通信协议作为通信规则</td></tr><tr><td rowspan="3">互联网Internet</td><td colspan="5">当前全球最大的、开放的、由众多网络相互连接而成的特定互连网</td></tr><tr><td colspan="5">采用TCP/IP协议族作为通信规则</td></tr><tr><td colspan="5">前身是美国的ARPANET</td></tr><tr><td rowspan="7">计算机网络的组成</td><td rowspan="3">从组成部分看</td><td>硬件</td><td colspan="3">主机、通信链路、交换设备和通信处理机等</td></tr><tr><td>软件</td><td colspan="3">实现资源共享的软件和方便用户使用的各种工具软件</td></tr><tr><td>协议</td><td colspan="3">规定网络传输数据时遵循的规范</td></tr><tr><td rowspan="2">从工作方式看</td><td>边缘部分</td><td colspan="3">由连接到互联网上的供用户直接使用的主机组成,用来进行通信和资源共享</td></tr><tr><td>核心部分</td><td colspan="3">由大量网络和连接这些网络的路由器组成,为边缘部分提供连通性和交换服务</td></tr><tr><td rowspan="2">从功能组成看</td><td>通信子网</td><td colspan="3">由各种传输介质、通信设备和相应的网络协议组成,使网络具有数据传输、交换、控制和存储的能力,实现联网计算机之间的数据通信</td></tr><tr><td>资源子网</td><td colspan="3">实现资源共享功能的设备及其软件的集合,向网络用户提供共享其他计算机上的硬件资源、软件资源和数据资源的服务</td></tr><tr><td rowspan="11">三种交换方式</td><td rowspan="9">电路交换</td><td>工作原理</td><td colspan="3">进行数据传输前,两个结点之间必须先建立一条专用的物理通信路径,在传输过程中被独占,直到通信结束后才被释放</td></tr><tr><td rowspan="3">优点</td><td>通信时延小</td><td colspan="2">通信线路被独占,数据直达,因此传输时延小</td></tr><tr><td>有序传输</td><td colspan="2">双方通信时按发送顺序传送数据,不存在失序问题</td></tr><tr><td>实时性强</td><td colspan="2">通信双方之间的物理通路一旦建立,双方就可随时通信</td></tr><tr><td rowspan="5">缺点</td><td>建立连接时间长</td><td colspan="2">电路交换需要建立连接</td></tr><tr><td>线路利用率低</td><td colspan="2">物理通路被通信双方独占,即使线路空闲,也不能供其他用户使用</td></tr><tr><td>灵活性差</td><td colspan="2">一旦线路故障,则无法进行通信</td></tr><tr><td>难以规格化</td><td colspan="2">不同类型、不同规格、不同速率的终端很难互相通信</td></tr><tr><td>难以差错控制</td><td colspan="2">中间结点不具备存储和检验数据的能力,难以发现和纠正错误</td></tr><tr><td rowspan="2">报文交换</td><td>工作原理</td><td colspan="3">用户数据加上源地址、目的地址等信息后封装成报文,采用存储转发技术进行数据的传输,报文每到达一个结点,全部存储后查找转发表,转发到下一个结点,如此重复,直到到达目的地</td></tr><tr><td>优点</td><td>无须建立连接</td><td colspan="2">通信前无须建立连接,没有建立连接时延</td></tr><tr><td rowspan="19">三种交换方式</td><td rowspan="7">报文交换</td><td rowspan="4">优点</td><td>动态分配线路</td><td colspan="2">交换结点存储整个报文后选择一条合适的空闲线路并转发报文</td></tr><tr><td>线路可靠性高</td><td colspan="2">若某条路径发生故障,可重新选择另一条路径传输</td></tr><tr><td>线路利用率高</td><td colspan="2">报文在链路上传输时才会占用这段链路资源</td></tr><tr><td>提供多目标服务</td><td colspan="2">一个报文可以同时发送给多个目的地址</td></tr><tr><td rowspan="3">缺点</td><td>转发时延高</td><td colspan="2">交换结点要将报文整体接收完后,才能查找转发表转发到下一个结点</td></tr><tr><td>缓存开销大</td><td colspan="2">报文的大小没有限制,因此要求交换结点具有较大的缓存空间</td></tr><tr><td>错误处理低效</td><td colspan="2">报文太长的话发生错误的概率增加,重传代价也更大</td></tr><tr><td rowspan="12">分组交换</td><td rowspan="12">数据报</td><td rowspan="4">工作原理</td><td colspan="2">将数据拆分成多个带有序号的数据单元,并在网络层加上地址等控制信息后形成数据报分组,中间结点存储分组,根据转发表找到最佳路由后尽快转发,不同的分组可以走不同的路径,不按序到达</td></tr><tr><td colspan="2">尽最大努力交付,不保证可靠性</td></tr><tr><td colspan="2">发送的分组要包括发送方和接收方的完整地址,以便可以独立传输</td></tr><tr><td colspan="2">交换节点可能会因网络拥塞丢弃部分分组</td></tr><tr><td rowspan="5">优点</td><td>无须建立连接</td><td>通信前无须建立连接,没有建立连接时延</td></tr><tr><td>线路利用率高</td><td>报文在链路上传输时才会占用这段链路资源</td></tr><tr><td>简化存储管理</td><td>相比于报文交换,分组长度固定,交换节点缓冲区大小也固定,方便管理</td></tr><tr><td>加速传输</td><td>分组是逐个传输的,可使用流水线的方式减少一整个报文的传输时间</td></tr><tr><td>减少出错概率和重发数据量</td><td>因为分组较短,出错概率必然减少,所以需要重发的数据量也大量减少</td></tr><tr><td rowspan="3">缺点</td><td>转发时延高</td><td>交换结点要将一个分组接收完后,才能查找转发表转发到下一个结点</td></tr><tr><td>需要传输额外的信息量</td><td>每个分组都加上了额外的控制信息</td></tr><tr><td>可能出现失序、丢失、重复分组的情况</td><td>每个分组单独传输,无法保证按序到达,并且可能出现各种意外情况</td></tr></table>

<table><tr><td rowspan="6">三种交换方式</td><td rowspan="6">分组交换</td><td rowspan="6">虚电路</td><td rowspan="6">工作原理</td><td>分组发送之前,在发送方和接收方之间先建立一条逻辑上相连的虚电路,该连接直到通信结束后才被释放</td></tr><tr><td>建立虚电路阶段进行路由选择,一旦建立了连接,就固定了虚电路的物理路径</td></tr><tr><td>每次建立虚电路时,选择一个从未用过的虚电路号分配给该虚电路,以区别于本系统中的其他虚电路,每个分组要有分组号、校验和和控制信息,还有即将通过的虚电路号(不包含目的地址)</td></tr><tr><td>虚电路网络中的每个结点上都维持着一张电路表,记录每条虚电路信息,这些信息在虚电路的建立过程中确定</td></tr><tr><td>虚电路提供可靠的通信服务,保证分组有序到达</td></tr><tr><td>当某个结点或链路出现故障时,所有经过该结点或链路的虚电路将遭到破坏</td></tr><tr><td rowspan="17">计算机网络的分类</td><td rowspan="6">按照作用范围分类</td><td rowspan="3">广域网WAN</td><td colspan="2">作用范围几十到几千公里,有时也被称为远程网</td></tr><tr><td colspan="2">广域网是互联网的核心部分,通过长距离运送主机所发送的数据</td></tr><tr><td colspan="2">连接广域网各结点交换机的链路一般都是高速链路,有较大的通信容量</td></tr><tr><td>城域网MAN</td><td colspan="2">作用范围一般是一个城市,大约5-50km,可以作为公共设施将多个局域网互连,很多城域网采用以太网技术,所以有时候也会并入局域网范围讨论</td></tr><tr><td>局域网LAN</td><td colspan="2">一般用微型计算机或工作站通过高速通信线路相连,地理上局限在较小范围内,是非常广泛使用的技术,学校企业等都拥有许多个互连的局域网</td></tr><tr><td>个人区域网PAN</td><td colspan="2">在个人工作的地方把属于个人的设备(手机电脑)用无线技术连接起来的网络</td></tr><tr><td rowspan="3">按照传输技术分类</td><td rowspan="2">广播式网络</td><td colspan="2">所有计算机共享一个公共信道</td></tr><tr><td colspan="2">局域网基本都采用广播式通信技术</td></tr><tr><td>点对点网络</td><td colspan="2">每条物理线路(不一定直连,可能有多个中间结点)连接一对计算机</td></tr><tr><td rowspan="4">按照拓扑结构分类</td><td>总线形网络</td><td colspan="2">用单根传输线连接计算机</td></tr><tr><td>星形网络</td><td colspan="2">每个计算机以单独的线路与中央设备相连</td></tr><tr><td>环形网络</td><td colspan="2">所有计算机接口设备连成一个环</td></tr><tr><td>网状网络</td><td colspan="2">每个结点至少有两条路径与其他节点相连</td></tr><tr><td rowspan="2">按照使用者分类</td><td>公用网</td><td colspan="2">运营商公司出资建造的大型网络,所有按运营商公司规定交钱的都能使用这种网络</td></tr><tr><td>专用网</td><td colspan="2">某个部门为满足本单位特殊业务工作需要建设的网络,不对本单位以外的人服务,如军队铁路银行系统内专用网</td></tr><tr><td rowspan="2">按照传输介质分类</td><td>有线</td><td colspan="2">又可分为双绞线网络、同轴电缆网络等</td></tr><tr><td>无线</td><td colspan="2">又可分为蓝牙、微波、无线电等</td></tr><tr><td rowspan="2">计算机网络的性能指标</td><td rowspan="2">速率</td><td colspan="3">计网中的速率指的是数据的传送速率,也称为数据率或者比特率,单位是bit/s或写成bps</td></tr><tr><td colspan="3">k=103M=106G=109T=1012P=1015E=1018Z=1021</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="13">计算机网络的性能指标</td><td rowspan="2">带宽</td><td colspan="2">原本指某个信号具有的频带宽度,计算机网络中被用来表示某通道传送数据的能力,也就是单位时间内网络中某信道能通过的最高数据量</td></tr><tr><td colspan="2">单位是数据率的单位blt/s或bps</td></tr><tr><td rowspan="3">吞吐量</td><td colspan="2">表示单位时间内通过某个网络的实际数据量</td></tr><tr><td colspan="2">吞吐量受带宽和网络额定速率的限制</td></tr><tr><td colspan="2">吞吐量=信道利用率*数据传输速率(发送方的发送速率)</td></tr><tr><td rowspan="4">时延</td><td>发送时延(传输时延)</td><td>主机或路由器发送数据帧所需要的时间,也就是从发送第一个比特算起,到最后一个比特发送完毕所需时间</td></tr><tr><td>传播时延</td><td>是电磁波在信道中传播一定距离需要花费的时间,通常用传播距离/光速来计算</td></tr><tr><td>处理时延</td><td>主机或路由器收到分组时需要花费一定时间处理,来分析分组的首部并且拿出数据部分,差错检验或寻找路由等</td></tr><tr><td>排队时延</td><td>分组经过网络传输要经过许多路由器,分组在路由器中可能需要排队被转发,所以产生了排队时延</td></tr><tr><td rowspan="2">时延带宽积</td><td colspan="2">指发送端发送的第一个比特即将到达终点时,发送端已发出了多少比特</td></tr><tr><td colspan="2">又称以比特为单位的链路长度,即时延带宽积=传播时延*信道带宽</td></tr><tr><td>往返时延RTT</td><td colspan="2">指发送端从发出一个短分组,到发送端收到来自接受端的确认(接受端收到数据后立即发送确认)总共经历的时延</td></tr><tr><td>信道利用率</td><td colspan="2">在一个发送周期内,有效地发送数据所需时间占整个发送周期的比例</td></tr><tr><td rowspan="8">计算机网络的分层结构</td><td colspan="2">协议数据单元PDU</td><td>对等层之间传送的数据单位</td></tr><tr><td colspan="2">服务数据单元SDU</td><td>为完成用户所要求功能而传送的数据</td></tr><tr><td colspan="2">协议控制信息PCI</td><td>控制协议操作的信息</td></tr><tr><td rowspan="3">协议</td><td>语法</td><td>数据与控制信息的格式</td></tr><tr><td>语义</td><td>发出何种控制信息、完成何种动作、做出何种应答</td></tr><tr><td>同步(时序)</td><td>执行各种操作的条件、时序关系等,即事件实现顺序的详细说明</td></tr><tr><td rowspan="2">接口</td><td colspan="2">同一结点内相邻两层的实体交换信息的逻辑接口称为服务访问点SAP</td></tr><tr><td colspan="2">每层只能为紧邻的层之间定义接口,而不能跨层定义接口</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="28">计算机网络的分层结构</td><td>接口</td><td colspan="3">第n层的SAP就是第n+1层可以访问第n层服务的地方</td></tr><tr><td rowspan="9">服务</td><td colspan="3">下层为紧邻的上层提供的功能调用</td></tr><tr><td colspan="3">上层通过服务原语使用下层提供的服务</td></tr><tr><td rowspan="4">服务原语的分类</td><td>请求</td><td>由服务用户发往服务提供者,请求完成某项工作</td></tr><tr><td>指示</td><td>由服务提供者发往服务用户,指示用户做某件事情</td></tr><tr><td>响应</td><td>由服务用户发往服务提供者,作为对指示的响应</td></tr><tr><td>证实</td><td>由服务提供者发往服务用户,作为对请求的证实</td></tr><tr><td rowspan="3" colspan="2">服务的分类</td><td>面向连接和无连接</td></tr><tr><td>可靠和不可靠</td></tr><tr><td>有应答和无应答</td></tr><tr><td rowspan="14">ISO/OSI模型</td><td rowspan="7" colspan="2"></td><td>应用层</td></tr><tr><td>表示层</td></tr><tr><td>会话层</td></tr><tr><td>运输层</td></tr><tr><td>网络层</td></tr><tr><td>数据链路层</td></tr><tr><td>物理层</td></tr><tr><td>应用层</td><td colspan="2">用户和网络的接口,为特定类型的网络应用提供访问OSI参考模型环境的手段</td></tr><tr><td>表示层</td><td colspan="2">处理两个通信系统中交换信息的表示方式,采用抽象的标准方法定义数据结构,进行数据压缩、加密、解密</td></tr><tr><td>会话层</td><td colspan="2">负责管理主机间的会话进程,包括建立、管理和终止进程间的会话</td></tr><tr><td>运输层</td><td colspan="2">为端到端连接提供可靠的传输服务</td></tr><tr><td>网络层</td><td colspan="2">将分组从源结点传输到目的结点,为分组交换网上的不同主机提供通信服务</td></tr><tr><td>数据链路层</td><td colspan="2">加强物理层传输原始比特流的功能,将物理层提供的可能出错的物理连接改造为逻辑上无差错的数据链路</td></tr><tr><td>物理层</td><td colspan="2">在物理介质上透明地传输原始比特流</td></tr><tr><td rowspan="4">TCP/IP模型</td><td rowspan="4" colspan="2"></td><td>应用层</td></tr><tr><td>运输层</td></tr><tr><td>网际层</td></tr><tr><td>网络接口层</td></tr></table>

## 2 物理层

<table><tr><td rowspan="4">物理层特性</td><td>机械特性</td><td colspan="2">指明接口所用接线器的形状、尺寸、引脚数目和排列、固定和锁定装置等</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>电气特性</td><td colspan="2">指明在接口电缆的各条线上出现的电压的范围</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>功能特性</td><td colspan="2">指明某条线上出现的某一电平的电压的意义</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>过程特性</td><td colspan="2">指明对于不同功能的各种可能事件的出现顺序</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td rowspan="17">通信基础</td><td rowspan="14">基本概念</td><td>信源</td><td>源点设备产生要传输的数据</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>信宿</td><td>终点设备从接收器获取传送来的数字比特流,把信息输出</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>信道</td><td>信号的传输介质</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>发送器</td><td>通常源点生成的数字比特流要通过发送器编码后才能在传输系统中进行传输,调制器是典型的发送器</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>接收器</td><td>接受传输系统传送过来的信号,转换成能被目的设备处理的信息。典型的接收器是解调器,把传输线路上的模拟信号进行解调,提取信息,还原出发送端的比特信息流</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>模拟信号</td><td>消息的参数取值是连续的</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>数字信号</td><td>代表消息的参数取值是离散的</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>基带信号</td><td>来自信源的信号,基带信号有很多不适合信道传输的低频或者直流分量,所以需要对基带信号进行调制</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>带通信号</td><td>仅在一段频率范围内能够通过信道的信号</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>基带调制(编码)</td><td>对基带信号的波形变换,让它适应信道特性,变换后信号仍然是基带信号</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>带通调制</td><td>需要使用载波进行调制,把基带信号搬到较高的频段,转换为模拟信号,这样能更好的在模拟信道中传输,经过调制后的信号称为带通信号</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>单工通信</td><td>只能有一个方向的通信而没有反方向的交互</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>半双工通信</td><td>有两条方向相反的信道,但不能同时使用,同一时刻只能有一方发送/接收</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>全双工通信</td><td>通信双方可以同时发送和接收信息,有两条方向相反的信道</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td rowspan="3">数字信号基带调制</td><td rowspan="3">不归零NRZ编码</td><td>二进制数据 1 | 1 | 1 | 0 | 0 | 1 | 0 | 1</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td>不归零NRZ编码 高低</td><td></td><td></td><td></td><td></td><td colspan="5"></td></tr><tr><td colspan="10">高电平代表1,低电平代表0(或者相反),一个时钟全部用来传输数据,效率最高,但是收发双方存在同步问题,双方都带有时钟线</td></tr><tr><td rowspan="13">通信基础</td><td rowspan="7">数字信号基带调制</td><td rowspan="2">归零编码</td><td colspan="10">二进制数据 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 1| 
   归零RZ编码     高电平表示1、低电平表示0(或相反)，每个码元中间均跳变到零电平(归零)，接收方根据归零的跳变调整时钟，这就为收发双方提供了自同步机制</td></tr><tr><td>反向非归零NRZI编码</td><td colspan="9" rowspan="2">二进制数据 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 1| 
   反向非归零NRZI编码      用电平的跳变表示0、电平保持不变表示1，跳变信号本身作为一种通知机制，传输时钟信号，USB2.0使用的就是NRZI编码</td></tr><tr><td rowspan="3">曼彻斯特编码</td><td>二进制数据 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 1| 
   曼彻斯特编码</td></tr><tr><td colspan="10">每个码元的中间都发生电平跳变，电平跳变既作为时钟信号用于同步，又作为数据信号。向下跳表示1，向上跳表示0(或者相反)</td></tr><tr><td colspan="10">以太网采用曼彻斯特编码，两个码元携带一个比特，比特率：波特率=1:2</td></tr><tr><td rowspan="2">差分曼彻斯特编码</td><td>二进制数据 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 1| 
   差分曼彻斯特编码</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td colspan="10">每个码元中间都发生电平跳变，电平跳变仅表示时钟信号，不表示数据。数据的表示在于每个码元开始处是否有电平跳变，无跳变表示1，有跳变表示0</td></tr><tr><td rowspan="6">数字信号带通调制</td><td rowspan="2">调幅(AM)</td><td colspan="10">基带信号      0      1      0      0      1      1      1      0      0
    调幅(AM)      无幅度      有幅度      无幅度      有幅度      无幅度</td></tr><tr><td colspan="10">载波的振幅随着数字信号而变化，比如分别对应有幅度和无幅度</td></tr><tr><td rowspan="2">调频(FM)</td><td colspan="10">基带信号      0      1      0      0      1      1      1      0      0
    调频(FM)      频率f1      频率f2      频率f1      频率f2      频率f1</td></tr><tr><td colspan="10">让载波的频率随着基带数字信号变化而变化，如0和1对应频率f1和f2</td></tr><tr><td rowspan="2">调相(PM)</td><td colspan="10">基带信号      0      1      0      0      1      1      1      0      0
    调相(PM)      相位0      相位π      相位0      相位π      相位0</td></tr><tr><td colspan="10">载波的初始相位随基带数字信号而变化，比如0和1分别对应相位0度和180度</td></tr><tr><td rowspan="12">通信基础</td><td>数字信号带通调制</td><td>正交振幅调制(QAM)</td><td colspan="10">在频率相同的前提下,把AM和PM结合起来,形成叠加信号。设波特率为B、有m个相位,每个相位有n种振幅,则该QAM的数据传输速率R为R=Blog2(mn)b/s</td></tr><tr><td rowspan="11">信道极限容量</td><td rowspan="4">码元传输速率(波特率)</td><td colspan="10">单位时间内统所传输的码元数,单位是Baud</td></tr><tr><td rowspan="3">码元</td><td colspan="9">码元是在物理信道上表示数据的信号状态的变化,它是传输信息的最小单元,每个码元可以携带一定量的信息,例如一个比特或多个比特</td></tr><tr><td colspan="9">二进制码元:一个二进制数字0/1就是一个码元,此时一个码元携带一个比特四进制码元:两个二进制数字是一个码元,比如10、10、11...此时一个码元携带两个比特......1波特表示数字通信系统每秒传输1个码元1个码元可以是多进制的,也可以是二进制的,码元速率与进制数无关</td></tr><tr><td colspan="9">一个码元有2^n种不同的离散值(离散电平)→一个码元携带n比特→比特率:波特率=n:1</td></tr><tr><td>信息传输速率(比特率)</td><td colspan="10">又叫做数据传输速率,单位时间内传输的比特数,单位是b/s</td></tr><tr><td rowspan="3">奈氏准则</td><td colspan="10">在任何信道中,码元的传输速率是有上限的,传输速率超过这个上限,就会出现严重的码间串扰的问题,使接收端无法识别码元</td></tr><tr><td colspan="10">理想低通(无噪声,带宽有限)信道下的极限数据传输速率=2Wlog2V(单位b/s)</td></tr><tr><td colspan="10">W为信道频率带宽,V为每个码元离散电平数目</td></tr><tr><td rowspan="3">香农定理</td><td colspan="10">对一定传输带宽和一定信噪比的信道,信息传输速率的上限是确定的,只要低于极限传输速率,就能找到某种方法实现无差错的传输</td></tr><tr><td colspan="10">信噪比(dB)=10log10(S/N)</td></tr><tr><td colspan="10">信道极限信息传输速率C=Wlog2(1+S/N)</td></tr><tr><td rowspan="4">物理层传输媒体</td><td rowspan="4">双绞线</td><td colspan="11"><img src="images/p07_4782c4d84e8335980978ff532a31451bb7bd15fe9aecb47b0c253744f984e0f9.jpg"/> <img src="images/p07_7f9e18faf206ba4bd878edec65923862dcb24c6b4f6259b006e10104b4f774b2.jpg"/>(a)无屏蔽双绞线UTP (b)屏蔽双绞线STP(F/UTP) (c)不同绞合度的双绞线</td></tr><tr><td colspan="11">把两根互相绝缘的铜导线并排放在一起,用规则的方法绞合起来构成,绞合可以减少对相邻导线的电磁干扰,电话系统是使用双绞线最多的地方</td></tr><tr><td colspan="11">模拟传输和数字传输都可以使用双绞线,通信距离一般几到十几公里,距离太长时就要加大器来把衰减的信号放大到合适数值(对于模拟传输),或者加上中继器以便对失真数字信号整形</td></tr><tr><td colspan="11">还可以在双绞线外面加上一层金属丝编织的屏蔽层,成为屏蔽双绞线</td></tr><tr><td rowspan="11">物理层传输媒体</td><td rowspan="4">同轴电缆</td><td colspan="11"><img src="images/p07_95ae15822c874b710632e093055479d73cc1ee8269db00e72660535e589af545.jpg"/>图2-7 间轴电缆的结构</td></tr><tr><td colspan="11">同轴电缆由内导体铜质芯线(单股实心线或多股绞合线)、绝缘层、网状编制的外导体屏蔽层和保护塑料外层所组成,因为有外导体屏蔽层,同轴电缆具有较好的抗干扰特性,广泛用于传输较高速率的数据</td></tr><tr><td colspan="11">局域网发展初期曾广泛地使用同轴电缆作为传输媒体。但随着技术的进步,在局域网领域基本采用双绞线作为传输媒体,目前同轴电缆主要用在有线电视网的居民小区中</td></tr><tr><td colspan="11">同轴电缆带宽取决于电缆质量,目前高质量同轴电缆带宽接近1GHz</td></tr><tr><td rowspan="3">光纤</td><td colspan="11"></td></tr><tr><td colspan="11">光纤通信就是利用光导纤维传递光脉冲来进行通信,有光脉冲相当于1,没有光脉冲相当于0,因为可见光的频率非常高,约为 $10^{8}$ MHz的量级,因此一个光纤通信系统的传输带宽远远大于目前其他各种传输媒体的带宽</td></tr><tr><td colspan="11">当光纤的直径减小到只有一个光的波长时,光纤就像一根波导,可以让光纤一直向前传播,不发生多次反射,这样的光纤是单模光纤,单模光纤纤芯很细,直径只有几微米,制造成本较高</td></tr><tr><td rowspan="4">非导引型(无线)传输媒体</td><td>无线电波</td><td colspan="10">无线电波具有较强的穿透能力,并且可以传输很长的距离,广泛用于通信领域,因为无线电波使信号向所有方向散播,所以有效距离范围内接收设备无需对准某个方向,简化了通信连接</td></tr><tr><td rowspan="3">微波、红外线和激光</td><td colspan="10">目前高带宽的无线通信主要有微波、红外线和激光,它们都需要在发送方和接收方之间有一条视线通路,有很强的方向性,沿直线传播</td></tr><tr><td colspan="10">不同的是,红外通信和激光通信将要传输的信号分别转换为各自的信号格式,即红外光信号和激光信号,再到空间中传播</td></tr><tr><td colspan="10">卫星通信利用地球同步卫星作为中继来转发微波信号,可以克服地面微波通信距离的限制,3颗相隔120°的同步卫星几乎就能覆盖整个地球表面,基本实现全球通信</td></tr><tr><td rowspan="5">物理层设备</td><td rowspan="5">中继器</td><td colspan="11">没有存储转发功能,不能连接两个速率不同的网段,两端的网段一定要使用同一个协议</td></tr><tr><td colspan="11">中继器的主要功能是整形、放大并转发信号,消除信号经过一长段电缆后产生的失真和衰减,让信号的波形和强度达到所需的要求</td></tr><tr><td colspan="11">在使用粗同轴电缆的10BASE5以太网规范中,互相串联的中继器个数不超过4个,使用4个中继器的5段通信介质中,只有3段可以挂接计算机,其他段只能作扩展通信范围的链路段,不能挂接计算机,这就是5-4-3规则</td></tr><tr><td colspan="11">无法分割冲突域和广播域</td></tr><tr><td colspan="11">中继器用作再生数字信号,放大器用于增加模拟信号的强度</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="4">物理层设备</td><td rowspan="4">集线器</td><td>实质上是一个多端口的中继器</td></tr><tr><td>一个端口收到数据信号后,对该信号进行整形放大,使之恢复到发送时的状态,然后转发给所有(除了输入端口)处于工作状态的端口,若同时有两个或多个端口输入,则输出时将发生冲突,让这些数据都无效</td></tr><tr><td>只能在半双工的状态下工作</td></tr><tr><td>无法隔离冲突域或广播域</td></tr></table>

## 3 数据链路层

<table><tr><td>数据链路</td><td colspan="2">数据链路是物理链路和实现协议的软硬件的总和</td></tr><tr><td rowspan="4">数据链路层信道类型</td><td rowspan="2">点对点信道</td><td>使用一对一的点对点通信方式</td></tr><tr><td>PPP协议是目前使用最广泛的点对点协议</td></tr><tr><td rowspan="2">广播信道</td><td>使用一对多的广播通信方式,信道上连接的主机很多,必须使用某些共享信道协议协调数据发送</td></tr><tr><td>有线局域网普遍使用CSMA/CD协议,无线局域网普遍使用CSMA/CA协议</td></tr><tr><td rowspan="12">封装成帧</td><td>透明传输</td><td>无论所传的数据是什么样的比特组合,都能够按照原样无差错地在这个数据链路上传输</td></tr><tr><td rowspan="4">字节填充法</td><td></td></tr><tr><td>使用特定字节来定界一帧的开始和结束</td></tr><tr><td>SOH(0000 0001)放在最前面,表示帧的首部开始EOT(0000 0100)放在一帧的最后面,表示帧的结束</td></tr><tr><td>在数据中出现SOH或EOT时,在前面插入一个ESC(0001 1011)即可如果在数据中再出现了ESC,那就在转义字符前面再加一个转义字符ESC</td></tr><tr><td rowspan="3">字符计数法</td><td></td></tr><tr><td>在帧首部用一个计数字段来记录该帧所含的字节数,包括计数字段自身占用的1个字节</td></tr><tr><td>这种方法一旦计数字段出错,失去了帧边界划分的依据,收发双方会失去同步,造成灾难性后果</td></tr><tr><td rowspan="4">零比特填充法</td><td></td></tr><tr><td>允许数据帧包含任意个数的比特,使用0111 110来表示帧的开始和结束</td></tr><tr><td>数据中如果出现了连续的5个1,就填充一个0,这样就能保证数据中不会出现连续的6个1,接收方再做相反的操作,每收到5个连续的1,就自动删除后面跟着的0</td></tr><tr><td>零比特填充法很容易用硬件实现,性能优于字节填充法是数据链路层早期使用的HDLC协议中用来封装成帧和实现透明传输的办法</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="2">封装成帧</td><td rowspan="2">违规编码法</td><td colspan="2">二进制数据 1 1 1 1 0 0 1 0 1 曼彻斯特编码 起始 终止</td></tr><tr><td colspan="2">物理层进行比特编码时常采用的方法,采用一些在数据比特中原本是违规的,没有采用的方法来定界帧的起始和终止</td></tr><tr><td rowspan="6">差错检测</td><td>比特差错</td><td colspan="2">比特在传输过程中可能会发生差错,1可能变成0,0可能变成1</td></tr><tr><td rowspan="5">循环冗余码CRC</td><td colspan="2">例:假设要发送的数据为101001,生成多项式为 $G(x)=x^{3}+x^{2}+1$ ,如何计算出要发送的数据? $G(x)=x^{3}+x^{2}+1=1\times\boxed{x^{3}}+\boxed{1\times x^{2}}+\boxed{0\times x^{1}}+\boxed{1\times x^{0}}->$ 生成多项式构成的比特率为1101按照多项式的最高有效次项给数据补0,即101001000之后用模2除法,将补0后的数据与生成多项式的比特串相除110101 只要比特数量足够就上1,不用管够不够减1101 为就根本不是减法或运算,不同就是1,相同就是0<img src="images/p07_26b72549659b025c58185ca7cbd15ff410e0f41507befe19378deb52a78c3a9d.jpg"/>最后把剩下的余数加到被除数即可得到发送出去的数据发送出去的数据:101001001发送出去的数据:101001001传输过程中出现误码→101011001接收到的数据那么接收方如何验证消息正确与否呢?1: 用接收到的数据与约定的生成多项式比特串进行模2除法<img src="images/p07_69c61c08cba919bee1b28bf76f8a4e5337921c6d9a5d90b29868c02041c2de47.jpg"/>如果到最后发现除不尽,那么就是传输过程中出现了错误</td></tr><tr><td>工作原理</td><td>1.收发双方约定好一个生成多项式G(x)2.发送方根据要发送的数据和生成多项式计算出差错检测码(冗余码),将其添加到待传输数据的后面一起传输3.接收方通过生成多项式来计算收到的数据是否产生了误码</td></tr><tr><td>计算要发送的数据</td><td>1.根据生成多项式拿到除数的比特串(题目可能直接给出)2.根据生成多项式最高次项给原始数据后面添03.进行模2除法,除到最终的余数4.余数加回初始添0后的数据,即为要发出的数据</td></tr><tr><td>接收方验证数据</td><td>1.拿到约定好的除数的比特串(题目可能直接给出)2.对收到的数据进行模2除法3.如果余数是0,数据正确,上交;否则数据传输过程中出错</td></tr><tr><td>特点</td><td>1.生成多项式必须包含最低次项(最后一个一定是1)2.带r个检验位的多项式编码可以检测到所有长度≤r的错误3.CRC有纠错能力,但是数据链路层只用到了检测错误的功能,出错了直接丢弃</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="9"></td><td rowspan="3">奇偶校验码</td><td colspan="2">奇校验码:10110←→数据部分→检验码有3个1,要让1的个数是奇数,所以检验码位置填入0偶校验码:10111←→数据部分→检验码有3个1,要让1的个数是偶数,所以检验码位置填入1</td></tr><tr><td>工作原理</td><td>检验整个数据部分,通过调整检验位的取值让整个检验码中的1为奇数(奇校验码)或偶数(偶校验码)</td></tr><tr><td>特点</td><td>奇偶校验码只能检测出奇数个比特的错误,一旦出现偶数比特个错误就无法检测出来</td></tr><tr><td rowspan="6">差错检测</td><td colspan="2">下面的流程是假设第五位的0发生错误变成了1为了检测或纠正错误,我们需要在数据中混入校验码,需要混入的校验码的比特数量使用公式计算 $2^p-1\geq p+m$ 其中p是校验码的比特数,m是数据的比特数以要发送4比特数据1010为例,m=4,则p≥3校验码插在2的次方的位置,也就是1,2,4位置位序1234567位序(二进制)001010011100101110111数据110010</td></tr><tr><td colspan="2">检验位 检验位 数据位 检验位 数据位 数据位数据位把最低比特是1的、中间比特是1的、最高比特是1的分别分成3组进行奇偶校验(这里用奇校验为例)最低比特为1的数据是位序1,3,5,7的数据 p1=0100奇校验1的个数为奇数,所以p1=0中间比特为1的数据是位序2,3,6,7的数据 p2=110奇校验1的个数为偶数,所以p2=1最高比特为1的数据是位序4,5,6,7的数据 p3=0010奇校验1的个数为奇数,所以p3=0位序1234567位序(二进制)001010011100101110111数据0110010010检验位 检验位 数据位 检验位 数据位 数据位数据位</td></tr><tr><td colspan="2">假设发送过程中出现误码于是我们就得到了二进制数据1010的奇校验海明码为0110010位序1234567位序(二进制)001010011100101110111收到的数据0110和刚才一样,按照不同位置比特=1分类,把数据填入对应的位置<img src="images/p07_c570a680e3b223f39efbddc2ca53f9561aa25507def74eade43c6a3ca0b9f10c.jpg"/>本组1的个数为偶数,出错位序1,3,5,7中有错本组1的个数为奇数,没问题位序2,3,6,7没出错本组1的个数为偶数,出错位序4,5,6,7中有错p1=0110本组1的个数为偶数,出错位序1,5中有错p2=1110本组1的个数为奇数,没问题位序2,3,6,7没出错p3=0110本组1的个数为偶数,出错位序4,5中有错成功定位到错误在位序5的比特上,反转比特就拿到了原始数据</td></tr><tr><td>工作原理</td><td>把数据拆散以后插入检验位,用几组奇偶校验来确定数据是否有误</td></tr><tr><td rowspan="2">公式</td><td> $2^p-1\geq p+m$ 其中p是校验码的比特数,m是数据的比特数</td></tr><tr><td>L-1=D+C(D≥C),其中L为海明距,D为检测错误比特的个数,C为纠错比特的个数</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="25">可靠传输</td><td colspan="4">网络并不强制数据链路层提供可靠传输,如果链路质量好,数据链路层就不使用可靠传输机制如果数据链路层传输数据时出了差错需要纠正,那么将由上层协议(如传输层的TCP)来完成</td></tr><tr><td colspan="4">如果链路质量差,仍需要数据链路层实现可靠传输</td></tr><tr><td rowspan="3">可靠传输机制</td><td>确认</td><td colspan="2">使用确认+超时重传机制的即为可靠传输,如果把确认捎带在一个回复帧中则称为捎带确认</td></tr><tr><td>超时重传</td><td colspan="2">发送方在发送某个数据帧后就开启一个计时器,超时没有收到确认则重传,直至发送成功</td></tr><tr><td>序号</td><td colspan="2">帧和确认帧都需要编号,这样才能明确是哪一个发出去的帧收到了确认,序号是循环使用的,比如使用2bit来编号,范围就只能是0~3,再增加一个号又会回到0</td></tr><tr><td>停止等待协议</td><td colspan="3">发送方每次只允许发送一个帧,接收方每接收一个帧都要反馈应答,表示可以接收下一帧,发送方收到应答信号后才能发送下一帧</td></tr><tr><td rowspan="13">滑动窗口协议</td><td rowspan="5">基本概念</td><td rowspan="2">发送窗口</td><td>在任意时刻,发送方都维持一组连续的允许发送的帧的序号</td></tr><tr><td>发送窗口的大小代表在还未收到对方确认信息的情况下发送方最多还可以发送多少个数据帧</td></tr><tr><td rowspan="3">接收窗口</td><td>接收方维持一组连续的允许接收帧的序号</td></tr><tr><td>接收窗口可以控制接收哪些数据帧和不可以接收哪些帧</td></tr><tr><td>只有收到的数据帧的序号落在接收窗口内,才允许收下该数据帧,否则丢弃</td></tr><tr><td rowspan="4">特点</td><td colspan="2">发送端每收到一个确认帧,发送窗口就滑动一个帧的位置</td></tr><tr><td colspan="2">只有接收窗口滑动时,发送窗口才有可能滑动</td></tr><tr><td colspan="2">接收窗口大小为1时,可以保证帧的有序接收</td></tr><tr><td colspan="2">链路层的滑动窗口协议中,窗口大小在传输过程中固定</td></tr><tr><td rowspan="4">窗口大小</td><td>停止-等待</td><td>发送窗口=1,接收窗口=1</td></tr><tr><td>后退n帧</td><td>发送窗口&gt;1,接收窗口=1</td></tr><tr><td>选择重传</td><td>发送窗口&gt;1,接收窗口&gt;1</td></tr><tr><td colspan="2">所有协议必须满足Wt+Wt≤2^n</td></tr><tr><td rowspan="6">单帧滑动窗口停止等待协议</td><td rowspan="3">工作原理</td><td colspan="2">发送方发送单个帧后必须等待确认</td></tr><tr><td colspan="2">接收方的回答到达发送方之前,发送方不能发送其他的数据帧</td></tr><tr><td colspan="2">相当于发送窗口和接收窗口大小均为1</td></tr><tr><td rowspan="3">差错处理</td><td>数据帧丢失或出错</td><td>设置计时器,超时未收到确认则再次发送相同的帧</td></tr><tr><td rowspan="2">确认帧丢失或出错</td><td>发送方重传已被接收的数据帧</td></tr><tr><td>接收方收到相同的数据,丢弃该帧,重传一个确认帧</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="12">可靠传输</td><td rowspan="6">多帧滑动窗口后退n帧协议(GBN)</td><td rowspan="4">工作原理</td><td colspan="2">可以连续发送帧</td></tr><tr><td colspan="2">接收端可以在连续收到好几个确认的数据帧后,才对最后一个数据帧发确认信息,或者可在自己有数据要发送时才对以前正确收到的帧捎带确认</td></tr><tr><td rowspan="2">窗口大小</td><td>若采用n比特对帧编号,则发送窗口的尺寸应满足1≤Wt≤2^n-1,若大于2^n-1会导致接收方无法分辨新旧帧</td></tr><tr><td>接收窗口为1,保证按序接收数据帧</td></tr><tr><td rowspan="2">差错处理</td><td colspan="2">若发现发送的n个帧的前一个帧在计时器超时后仍未返回其确认信息,则该帧被判为出错/丢失,发送方重传该帧以及随后的n个帧</td></tr><tr><td colspan="2">当接收方检测出失序的信息帧后,要求发送方重发最后一个正确接收的信息帧之后的所有未被确认的帧</td></tr><tr><td rowspan="6">多帧滑动窗口选择重传协议(SR)</td><td rowspan="5">工作原理</td><td colspan="2">可以连续发送帧</td></tr><tr><td colspan="2">只重传出现差错的数据帧或计时器超时的数据帧</td></tr><tr><td colspan="2">加大接收窗口,以便收下发送序号不连续但仍处在接收窗口的那些数据帧,等到所缺数据帧收到后再一并送交主机</td></tr><tr><td rowspan="2">窗口大小</td><td>若采用n比特对帧编号,Wr≤Wt(一般相等), Wrmax=Wtmax=2^n-1</td></tr><tr><td>Wt</td></tr><tr><td>差错处理</td><td colspan="2">一旦接收方怀疑帧出错,就会发一个否定帧nak给发送方,要求发送方对nak中指定的帧进行重传</td></tr><tr><td rowspan="5">介质访问控制</td><td rowspan="5">静态划分信道</td><td rowspan="5">频分复用FDM</td><td colspan="2"><img src="images/p07_7f15de93c4c89e0b65d42c056be89f97dcf148c3ab5e8bcad438b9108456ae30.jpg"/></td></tr><tr><td rowspan="3">工作原理</td><td>将信道的总频带划分为多个子频带,每个子频带作为一个子信道,每对用户使用一个子信道进行通信</td></tr><tr><td>所有用户在同一时间占用不同的频带资源,每个子信道分配的频带可以不相同,但是总合不能超过信道总频带</td></tr><tr><td>同时为了防止子信道互相干扰,相邻信道还要加入隔离频带</td></tr><tr><td colspan="2">共享时间而不共享空间</td></tr><tr><td rowspan="11">介质访问控制</td><td rowspan="11">静态划分信道</td><td rowspan="4">时分复用TDM</td><td colspan="2"><img src="images/p07_850827b41d9e705eb7017b4b369a29c519ecfc1af7914c4ce59295d3d0873589.jpg"/></td></tr><tr><td>工作原理</td><td>将信道的传输时间划分成几段等长的时间片,称为TDM帧,每个用户在每个TDM帧中占用固定序号的时隙,每个用户占用的时隙周期性地出现,所以时分复用的所有用户是在不同的时间占用同样的频带宽度</td></tr><tr><td>优化</td><td>统计时分复用(也叫异步时分复用)对时分复用进行了改进,每一个STDM帧中时隙数小于用户数,各用户有了数据就随时发往集中器的输入缓存,集中器按顺序扫描输入缓存,把缓存中的数据放入STDM帧中,没有数据的缓存就跳过,当一个帧的数据放满了就发送出去,因此STDM帧是按需动态地分配时隙</td></tr><tr><td colspan="2">共享空间而不共享时间</td></tr><tr><td rowspan="3">波分复用WDM</td><td colspan="2"><img src="images/p07_ab6a4575b4e2eb29467205ad06d45fe234f2530c3e474cb65671f3b9cbb2caca.jpg"/> —— <img src="images/p07_d3317c4dbf05b05b7416726f594784ef5aad38596fb76cd1d64470d735e943fb.jpg"/></td></tr><tr><td>工作原理</td><td>在一根光纤中传输多种不同波长(频率)的光信号,因为波长不同,各路光信号互不干扰,最后用光分用器将各路波长分解出来</td></tr><tr><td colspan="2">共享时间而不共享空间</td></tr><tr><td rowspan="4">码分复用CDM</td><td colspan="2"><img src="images/p07_7c0bb383ae4e46884725d849527b25c408d4053ea7befbb71259bf0a85b8d0c6.jpg"/>X站想要解析S站的数据,需要提前知道S站的8bit码片序列用该码片序列和收到的数据求规格化内积 $\frac{1}{8}[(-1* - 2) + (-1* - 2) + (-1*0) + (1*0) + (1*2) + (-1*0) + (1*2) + (1*0)] = \frac{1}{8}(2+2+2+2)=1$ </td></tr><tr><td rowspan="2">工作原理</td><td>每个站都要有自己的码片序列如果要发比特1,就发送自己的码片序列如果要发比特0,就发自己码片序列的反码接收站也需要知道想要接受对象的码片序列,用接收到的混合数据和码片序列求规格化内积即可</td></tr><tr><td>CDMA系统需要给每个站分配的码片序列不相同并且要相互正交</td></tr><tr><td colspan="2">共享时间且共享空间</td></tr></table>

<table><tr><td rowspan="22">介质访问控制</td><td rowspan="22">动态划分信道</td><td rowspan="2">ALOHA</td><td>纯ALOHA协议</td><td colspan="2">想发就发,如果未收到确认就认为发生冲突,冲突后等待一段随机时间后重传</td></tr><tr><td>时隙ALOHA协议</td><td colspan="2">将时间划分为等长时隙,只能在每个时隙开始时发送帧,若发生冲突,随机选择等待一个或多个时隙后重传</td></tr><tr><td rowspan="10">CSMA</td><td rowspan="4">1-坚持CSMA</td><td colspan="2">要发送数据时,首先监听信道</td></tr><tr><td colspan="2">如果信道空闲,那么立即发送数据</td></tr><tr><td colspan="2">如果信道忙,等待,同时继续监听直至信道空闲</td></tr><tr><td colspan="2">如果发送冲突,等待一段随机时间后重新开始监听信道</td></tr><tr><td rowspan="3">非坚持CSMA</td><td colspan="2">要发送数据时,先监听信道</td></tr><tr><td colspan="2">如果信道空闲,立即发送数据</td></tr><tr><td colspan="2">如果信道忙,放弃监听,等待一个随机时间后重复上述过程</td></tr><tr><td rowspan="3">p-坚持CSMA</td><td colspan="2">要发送数据时,首先监听信道</td></tr><tr><td colspan="2">如果信道忙,则这个时隙放弃监听,推迟到下一个时隙再监听,直至信道空闲</td></tr><tr><td colspan="2">如果信道空闲,以概率p发送数据,以概率1-p推迟到下一个时隙</td></tr><tr><td rowspan="10">CSMA/CD</td><td rowspan="2">工作原理</td><td>载波侦听</td><td>发送前先侦听,有其他站点在发送数据则暂时不发,等到空闲再发送</td></tr><tr><td>碰撞检测</td><td>边发送边侦听,以便判断自己在发送数据时其他站点是否也在发送数据</td></tr><tr><td rowspan="4">工作流程</td><td colspan="2">1.如果适配器监听到信道空闲,则发送帧。如果监听到信道忙,则持续监听直到信道空闲,发送帧</td></tr><tr><td colspan="2">2.发送过程中,适配器持续监听信道,若检测到碰撞,则中止数据的发送,并向所有用户发送一个拥塞信号</td></tr><tr><td colspan="2">3.中止发送后,适配器执行指数退避算法,等待一段随机时间后回到1</td></tr><tr><td colspan="2">先听后发、边听边发、冲突停发、随机重发</td></tr><tr><td rowspan="2">争用期</td><td colspan="2">以太网端到端的往返时间2t</td></tr><tr><td colspan="2">只有经过争用期这段时间还未检测到碰撞,才能确定这次发送不会产生碰撞</td></tr><tr><td rowspan="2">最小帧长</td><td colspan="2">为了确保发送站在发送数据的同时能检测到可能存在的碰撞,总线网中的所有数据帧都要大于一个最小帧长</td></tr><tr><td colspan="2">任何站点收到帧长小于最小帧长的帧时,就会把它当作无效帧立即丢弃</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="19">介质访问控制</td><td rowspan="19">动态划分信道</td><td rowspan="6">CSMA/CD</td><td rowspan="2">最小帧长</td><td colspan="2">最小帧长=总线传播时延*数据传输速率*2</td></tr><tr><td colspan="2">以太网规定最小帧长为64B</td></tr><tr><td rowspan="4">指数退避算法</td><td colspan="2">基本退避时间一般取2τ</td></tr><tr><td colspan="2">k=mln[重传次数,10],当重传次数不超过10时,k等于重传次数;但当重传次数超过10时,k就不再增大而一直等于10</td></tr><tr><td colspan="2">从离散的整数集合[0,1,...,2k-1]中随机取出一个数r,重传所需要的退避时间就是2π</td></tr><tr><td colspan="2">如果重传16次还不成功,则丢弃该帧,向高层报告</td></tr><tr><td rowspan="13">CSMA/CA</td><td rowspan="2">工作原理</td><td colspan="2">将“碰撞检测”改为“碰撞避免”,尽量降低碰撞发生的概率</td></tr><tr><td colspan="2">802.11使用链路层确认重传arq方案,站点每通过无线局域网发送一帧,就要在收到对方的确认帧之后才能继续发送下一帧</td></tr><tr><td rowspan="3">工作流程</td><td colspan="2">1.站点若想要发送数据,必须先监听信道,若信道在时间间隔DIFS内均为空闲,则发送整个数据帧,否则进行2</td></tr><tr><td colspan="2">2.站点选择一随机数,设置退避计时器,当退避计时器的时间减到零,站点就发送数据帧,把一整帧发完</td></tr><tr><td colspan="2">3.站点若收到接收方发来的确认帧,且还有后续帧要发送,就转到2;若在设定时间内未收到确认,则准备重传,并转到2,但会在更大的范围内选择一随机数</td></tr><tr><td rowspan="5">退避算法</td><td colspan="2"></td></tr><tr><td colspan="2">站点为退避计时器设置一个随机的退避时间</td></tr><tr><td colspan="2">当退避计时器的时间减小到0时,就开始发送数据</td></tr><tr><td colspan="2">当退避计时器的时间还未减小到0时,而信道又变成忙状态,这时冻结退避计时器,重新等待信道变成空闲再经过DIFS后,再启动退避计时器</td></tr><tr><td colspan="2">在第1次退避时,在时隙{0,1,...,22+i-1}中随机选择一个,随机乘以基本退避时间(一个时隙长度)就得到随机退避时间</td></tr><tr><td rowspan="3">帧间间隔</td><td>DIFS</td><td>最长的间隔</td></tr><tr><td rowspan="2">SIFS</td><td>最短的间隔,用来分隔开属于一次对话的各帧</td></tr><tr><td>使用SIFS的帧类型有:ACK帧、CTS帧、由过长的MAC帧分片后的数据帧、以及所有回答AP探询的帧和在PCF方式中接入点AP发出的任何帧</td></tr><tr><td rowspan="15">介质访问控制</td><td rowspan="15">动态划分信道</td><td rowspan="8">CSMA/CA</td><td rowspan="8">隐蔽站问题</td><td colspan="2">站A和B都在AP的覆盖范围内,但A和B相距较远,彼此听不见对方,当A和B检测到信道空闲,都向AP发送数据,导致碰撞</td></tr><tr><td>岗位</td><td>初版表</td></tr><tr><td>自洽站</td><td></td></tr><tr><td>食宿站</td><td></td></tr><tr><td colspan="2">1.A向AP发送数据帧之前,先广播一个短的控制帧,称为请求发送RTS(Request To Send),包括源地址、目的地址和本次通信需要持续时间</td></tr><tr><td colspan="2">2.AP如果正确收到了RTS帧,且媒体空闲,就发送一个CTS(Clear To Send)允许发送帧,也包括这次通信所需持续时间</td></tr><tr><td colspan="2">3.A收到CTS后,等待一个SIFS,然后开始发送数据</td></tr><tr><td colspan="2">4.AP正确收到数据帧后,等待一个SIFS,然后发送确认帧ACK</td></tr><tr><td rowspan="7">令牌传递协议</td><td rowspan="2">工作原理</td><td colspan="2">令牌是一个特殊的控制帧,本身不含信息,只控制信道使用,确保同一时刻只有一个站独占信道</td></tr><tr><td colspan="2">令牌传递协议中,一个令牌沿着环形总线在各站之间依次传递,站点发完一帧后,释放令牌让其他站使用</td></tr><tr><td rowspan="5">工作流程</td><td colspan="2">1.网络空闲时,环路中只有令牌帧循环传递</td></tr><tr><td colspan="2">2.令牌传递到有数据要发送的站点时,站点修改令牌中一个标志位,并在令牌中附加自己需要传输数据,把令牌变成数据帧发出</td></tr><tr><td colspan="2">3.数据帧沿着环路传输,接收到的站点一边转发数据,一边查看帧的目的地址。若目的地址和自己的地址相同,则接收站复制数据帧</td></tr><tr><td colspan="2">4.数据帧沿着环路传输,直到到达该帧的源站点,源站点收到自己发出去的帧后不再转发。同时,通过校验返回来的帧看看数据传输过程中有无错误,有则重传</td></tr><tr><td colspan="2">5.源站点传送完数据后,重新产生一个令牌,传递给下一个站点,交出信道控制权</td></tr><tr><td rowspan="4">局域网</td><td rowspan="4">基本概念</td><td>覆盖范围</td><td colspan="3">一个较小的地理范围</td></tr><tr><td>连接方式</td><td colspan="3">通常使用广播信道</td></tr><tr><td>OSI层次</td><td colspan="3">物理层和数据链路层</td></tr><tr><td>网络拓扑</td><td colspan="3"></td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="20">局域网</td><td rowspan="4">基本概念</td><td rowspan="4">网络适配器(网卡)</td><td colspan="3">适配器的一个重要功能是进行串行传输和并行传输之间的转换,适配器和局域网与广域网之间的通信是通过电缆或双绞线以串行传输方式进行的,而适配器和计算机之间的通信则是通过I/O总线以并行传输的方式进行的</td></tr><tr><td colspan="3">适配器要能够实现以太网协议</td></tr><tr><td colspan="3">当适配器收到有差错的帧时,会直接丢弃而不必通知计算机;当适配器收到正确的帧时,会使用中断通知计算机,并交付至协议栈的网络层</td></tr><tr><td colspan="3">当计算机要发送IP数据报时,就由协议栈把IP数据报向下交付给适配器,组装成帧后发到局域网与广域网</td></tr><tr><td rowspan="11">体系结构</td><td rowspan="6">拓扑结构</td><td rowspan="2">以太网802.3</td><td>物理拓扑</td><td>星形</td></tr><tr><td>逻辑拓扑</td><td>总线形</td></tr><tr><td rowspan="2">令牌环802.5</td><td>物理拓扑</td><td>星形</td></tr><tr><td>逻辑拓扑</td><td>环形</td></tr><tr><td rowspan="2">FDDI802.8</td><td>物理拓扑</td><td>双环</td></tr><tr><td>逻辑拓扑</td><td>环形</td></tr><tr><td rowspan="3">传输介质</td><td colspan="3">双绞线</td></tr><tr><td colspan="3">铜缆</td></tr><tr><td colspan="3">光纤</td></tr><tr><td rowspan="2">数据链路层</td><td>逻辑链路控制LLC</td><td colspan="2">向网络层提供无确认无连接、面向连接、带确认无连接、高速传送4种连接服务类型</td></tr><tr><td>媒体接入控制MAC</td><td colspan="2">向上层屏蔽对物理层访问的各种差异,提供对物理层的统一访问接口,主要功能包括:组帧、拆卸帧、比特传输差错检测、透明传输</td></tr><tr><td rowspan="5">以太网的特性</td><td colspan="4">使用广播信道</td></tr><tr><td colspan="4">采用CSMA/CD协议进行介质控制</td></tr><tr><td colspan="4">采用无连接无确认的工作方式</td></tr><tr><td colspan="4">提供不可靠服务,尽最大努力交付</td></tr><tr><td colspan="4">使用曼彻斯特编码</td></tr></table>

<table><tr><td rowspan="19">局域网</td><td rowspan="4">以太网的介质</td><td>10BASE5</td><td>基带同轴电缆(粗缆)</td><td colspan="2">总线形</td><td>最大段长500m</td><td>最多100个结点</td></tr><tr><td>10BASE2</td><td>基带同轴电缆(细缆)</td><td colspan="2">总线形</td><td>最大段长185m</td><td>最多30个结点</td></tr><tr><td>10BASE-T</td><td>非屏蔽双绞线</td><td colspan="2">星形</td><td>最大段长100m</td><td>最多2个结点</td></tr><tr><td>10BASE-FL</td><td>光纤对</td><td colspan="2">点对点</td><td>最大段长2000m</td><td>最多2个结点</td></tr><tr><td rowspan="3">高速以太网</td><td>100BASE-T</td><td>100Mb/s</td><td colspan="2">双绞线</td><td>支持半双工和全双工</td><td>半双工下使用CSMA/CD协议</td></tr><tr><td>吉比特以太网</td><td>1Gb/s</td><td colspan="2">双绞线或光纤</td><td>支持半双工和全双工</td><td>半双工下使用CSMA/CD协议</td></tr><tr><td>10吉比特以太网</td><td>10Gb/s</td><td colspan="2">双绞线或光纤</td><td colspan="2">只有全双工</td></tr><tr><td rowspan="2">以太网的两个主要标准</td><td colspan="6">DIX EThernet V2</td></tr><tr><td colspan="6">IEEE 802.3</td></tr><tr><td rowspan="10">以太网的MAC层</td><td rowspan="2">MAC层的硬件地址</td><td colspan="5">硬件地址又称为物理地址或MAC地址,它固化在适配器的ROM中</td></tr><tr><td colspan="5">如果连接在局域网与广域网上的主机或者路由器装有多个网卡,那么它就会有多个MAC地址</td></tr><tr><td rowspan="8">MAC帧格式</td><td colspan="5">IP数据报字节6B6B2B46B~1500B4B目的地址源地址类型数据FCS8B以太网MAC帧前同步码(7B)帧开始定界符(1B)</td></tr><tr><td>目的地址(6B)</td><td colspan="4">目的站的MAC地址</td></tr><tr><td>源地址(6B)</td><td colspan="4">源站的MAC地址</td></tr><tr><td>类型(2B)</td><td colspan="4">用来标志上一层用的是什么协议,以便把收到的MAC帧的数据上交给上一层的这个协议</td></tr><tr><td rowspan="2">数据字段(46B~1500B)</td><td colspan="4">最小长度64B(以太网最小帧长)减去18B的首部和尾部就得到数据字段的最小长度46B</td></tr><tr><td colspan="4">当数据字段长度小于46B时,MAC子层就会在数据字段的后面加入一个整数字节的填充字段,以保证以太网的MAC帧长不小于64B</td></tr><tr><td>帧检验序列FCS(4B)</td><td colspan="4">使用CRC检验整个MAC帧从目的地址开始到数据部分为止的这4个字段,但不包括前导码</td></tr><tr><td>前导码</td><td colspan="4">硬件生成,物理层插入</td></tr></table>

## BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="9">局域网</td><td rowspan="5">以太网的MAC层</td><td rowspan="3">MAC帧格式</td><td rowspan="3">前导码</td><td colspan="6">第一个字段是7个字节的前同步码,作用是使接收端的适配器在接收MAC帧时能够迅速调整其时钟频率,使它和发送端的时钟同步</td></tr><tr><td colspan="6">第二个字段是帧开始定界符</td></tr><tr><td colspan="6">前导码不属于MAC帧</td></tr><tr><td rowspan="2">802.3无效MAC帧</td><td colspan="7">1.帧的长度不是整数个字节2.用收到的帧检验序列FCS查出有差错3.收到MAC帧的数据字段长度不在46~1500字节之间</td></tr><tr><td colspan="7">对于错误的MAC帧,以太网直接丢弃,不负责重传</td></tr><tr><td rowspan="4">IEEE802.11无线局域网</td><td rowspan="4">MAC帧格式</td><td colspan="7">字节 2B 2B 6B 6B 6B 2B 6B 0B-2312B 4B帧控制 持续期 地址1 地址2 地址3 序号控制 地址对 帧主体 FCS协议版本 类型 子类型 放注 AP 来存 AP 更多 分片 重试 功率 曾度 更多 最后 WEP 顺序比特 2bit 2bit 4bit 1bit 1bit 1bit 1bit 1bit 1bit 1bit 1bit 1bit 1bit</td></tr><tr><td>去往AP</td><td>来自AP</td><td>地址1</td><td>地址2</td><td>地址3</td><td colspan="2">地址4</td></tr><tr><td>0</td><td>1</td><td>目的地址</td><td>AP地址</td><td>源地址</td><td colspan="2">-</td></tr><tr><td>1</td><td>0</td><td>AP地址</td><td>源地址</td><td>目的地址</td><td colspan="2">-</td></tr><tr><td rowspan="10">VLAN</td><td rowspan="2">定义</td><td colspan="8">将一个局域网分割成一些较小的与地理位置无关的逻辑上的VLAN</td></tr><tr><td colspan="8">VLAN可以隔绝广播域,每个VLAN是一个较小的广播域</td></tr><tr><td rowspan="6">划分VLAN的方式</td><td rowspan="2">基于接口</td><td colspan="7">将交换机的若干接口划分为一个逻辑组</td></tr><tr><td colspan="7">若主机离开了原来的接口,则可能进入一个新的子网</td></tr><tr><td rowspan="2">基于MAC地址</td><td colspan="7">按MAC地址将一些主机划分为一个逻辑子网</td></tr><tr><td colspan="7">当主机的物理位置从一个交换机移动到另一个交换机时,它仍属于原来的子网</td></tr><tr><td rowspan="2">基于IP地址</td><td colspan="7">根据IP地址划分VLAN</td></tr><tr><td colspan="7">这样的VLAN可以跨越路由器进行扩展</td></tr><tr><td rowspan="2">802.1Q帧</td><td colspan="8">在以太网帧中插入VLAN标签的帧称为802.1Q帧</td></tr><tr><td colspan="8">字节 6B 6B 4B 2B 42B~1500B 4B目的地址 源地址 VLAN示例 类型 数据 FCS2B 2B 802.1Q帧602.1Q示例类型 流记控制信息1000 cdon 1000 cdon 1000 VID用户优先级(3bit) CFI(1bit)</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="7">VLAN</td><td rowspan="7">802.1Q帧</td><td>前2B</td><td>802.1Q标签类型,总是设置为0x8100</td></tr><tr><td>前2B</td><td>当数据链路层检测到MAC源地址字段后面两个字节是0x8100时,就 知道现在插入了4字节的VLAN标签</td></tr><tr><td>后2B的前4位</td><td>无实际作用</td></tr><tr><td rowspan="2">后12位</td><td>VLAN标识符VID,唯一地标志了802.1Q帧属于哪一个VLAN</td></tr><tr><td>插入VLAN标签后,802.1Q帧最后的FCS必须重新计算</td></tr><tr><td colspan="2">由于扩展了首部,以太网的最大帧长会从原来的1518字节变为1522字节</td></tr><tr><td colspan="2"><img src="images/p07_59671f34acdbf616502821bbad982e8e78dec63103719f2f60caa7724c3a6976.jpg"/> <img src="images/p07_fe892a011b531da0868509fa326d2a849f46f23ca244a838e205b2071769d866.jpg"/>主机和交换机之间交互的是标准以太网帧交换机端口之间的链路上传送的是802.1Q帧</td></tr><tr><td rowspan="3">广域网</td><td rowspan="3">基本概念</td><td>覆盖范围</td><td>一个较大的地理范围,通常跨区域</td></tr><tr><td>连接方式</td><td>通常使用点对点信道</td></tr><tr><td>OSI层次</td><td>物理层、数据链路层和网络层</td></tr><tr><td rowspan="14">PPP协议</td><td rowspan="4">特点</td><td colspan="2">PPP不使用序号和确认机制,只保证无差错接受(CRC校验),是不可靠服务</td></tr><tr><td colspan="2">PPP只支持全双工的点对点链路,不支持多点链路</td></tr><tr><td colspan="2">PPP的两端可以运行不同的网络层协议,但仍可使用同一个PPP进行通信</td></tr><tr><td colspan="2">PPP是面向字节的,所有PPP帧的长度都是整数个字节</td></tr><tr><td rowspan="10">应满足的需求</td><td colspan="2">对数据链路层的帧不需要纠错、不需要序号、不需要流量控制,接收方每收到一个帧,就进 行CRC检验,正确则收下,反之丢弃</td></tr><tr><td colspan="2">PPP协议规定特殊的字符作为帧定界符,以便接收方从收到的比特流中找出帧的开始和结束</td></tr><tr><td colspan="2">PPP协议必须保证数据传输的透明性,即如果数据中碰巧出现了和帧定界符一样的比特组合 时,要采取有效的措施来解决这个问题:当PPP使用异步传输时,使用字节填充法;当PPP 使用同步传输时,使用零比特填充法</td></tr><tr><td colspan="2">PPP协议必须能够在同一条物理链路上同时支持多种网络层协议的运行</td></tr><tr><td colspan="2">PPP协议必须能够在多种类型的链路上运行,例如串行的或并行的、同步的或异步的、低速 或高速的点对点链路</td></tr><tr><td colspan="2">PPP协议必须能够对接收方收到的帧进行检测,并立即丢弃有差错的帧</td></tr><tr><td colspan="2">PPP协议必须具有一种机制能够及时自动检测出链路是否处于正常工作状态</td></tr><tr><td colspan="2">PPP协议必须对每一种类型的点对点链路设置最大传送单元MTU的标准默认值。如果高层 协议发送的分组过长并超过MTU的值,PPP就要丢弃这个帧并返回差错</td></tr><tr><td colspan="2">PPP协议必须提供一种机制使通信的两个网络层的实体能够通过协商知道或能够配置彼此的 网络层地址</td></tr><tr><td colspan="2">PPP协议必须提供一种方法来协商使用数据压缩算法</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="13">PPP协议</td><td rowspan="3">组成</td><td colspan="8">一个将IP数据报封装到串行链路的方法</td></tr><tr><td colspan="8">一个用来建立、配置和测试数据链路连接的链路控制协议LCP</td></tr><tr><td colspan="8">一套网络控制协议NCP</td></tr><tr><td rowspan="9">帧格式</td><td colspan="8">字节 1B 1B 1B 2B 不超过1500B 2B 1B</td></tr><tr><td>F</td><td>A</td><td>C</td><td>P</td><td colspan="2">数据部分</td><td>FCS</td><td>F</td></tr><tr><td>标志(Flag)</td><td colspan="7">规定为0x7E,标志着一个帧的开始和结束,因此标志字段就是PPP帧的定界符</td></tr><tr><td>地址(Address)</td><td colspan="7">规定为0xFF,预留</td></tr><tr><td>控制(Control)</td><td colspan="7">规定为0x03,预留</td></tr><tr><td rowspan="3">协议(Protocol)</td><td colspan="2">0x0021</td><td colspan="5">信息字段是IP数据报</td></tr><tr><td colspan="2">0xC021</td><td colspan="5">信息字段是PPP链路控制协议LCP的数据</td></tr><tr><td colspan="2">0x8021</td><td colspan="5">信息字段是网络层的控制数据</td></tr><tr><td>帧检验序列(FCS)</td><td colspan="7">CRC计算出的校验位</td></tr><tr><td>工作流程</td><td colspan="8"></td></tr><tr><td rowspan="9">数据链路层设备</td><td rowspan="4">以太网交换机的特点</td><td colspan="8">本质是多端口网桥,通常有十几个或更多端口</td></tr><tr><td colspan="8">一般工作在全双工方式</td></tr><tr><td colspan="8">能同时联通多对端口,使多对主机同时通信,相互通信的主机都独占传输媒体,无碰撞地传输数据</td></tr><tr><td colspan="8">隔离冲突域,不隔离广播域</td></tr><tr><td rowspan="5">交换模式</td><td rowspan="2">直通式交换机</td><td colspan="7">只检查帧的目的地址,这使得帧在接收后几乎能马上被传出去</td></tr><tr><td colspan="7">无法支持具有不同的速率的端口交换</td></tr><tr><td rowspan="3">存储转发式交换机</td><td colspan="7">先将接收到的帧缓存到高速缓冲器中,并检查数据是否正确,确定无误后通过查找表转换成输出端口将该帧发送出去</td></tr><tr><td colspan="7">帧有错则丢弃</td></tr><tr><td colspan="7">支持不同速率端口间的转换</td></tr><tr><td rowspan="8">数据链路层设备</td><td rowspan="8">以太网交换机的自学习功能</td><td>过滤</td><td colspan="7">决定一个帧是应该转发到某个接口还是将其丢弃</td></tr><tr><td>转发</td><td colspan="7">决定一个帧应该被移动到哪个接口</td></tr><tr><td rowspan="3">交换表</td><td rowspan="2">表项</td><td colspan="6">MAC地址</td></tr><tr><td colspan="6">连通该MAC地址的交换机接口</td></tr><tr><td>特点</td><td colspan="6">每个表项都有有效时间,过期删除</td></tr><tr><td>自学习过程</td><td colspan="7">A向B发送一帧,从接口1进入交换机交换机收到后,查找交换表同时把A在1口的信息写入交换表(帧的源地址是A,从接口1发进来)交换表中没有查到应该转发给哪个接口,所以向除了1口的其余接口广相C和D发现目的mac地址并不是自己,于是把该帧抛弃。只有B收下这个目的地址正确的帧此时交换表中有项目(A,1),以后只要目的地址是A,就应当把帧从1口转发出去因为既然A发出的帧从1口进入,那发给A的从1口发出肯定能到达A此时假设B向A发送1帧交换机查找交换表,发现交换表中MAC地址有A,应该从1口转发直接把该帧从1口转发给A,不需要广报因为B从3口发出了帧,交换表中应新增项目(B,3),今后有给B的帧应当从接口3转发一段时间后,只要主机C和D也向其他主机发送帧,交换机中的交换表就会记录C和D所在的接口,这样交换机中的交换表就齐全了,要转发给任何一台主机的帧都能很快找到对应接口<img src="images/p07_80cdc0dfc4114d3acb45bcf1f13c1a4aea3fdd50366e1f31b67fa85193ae9315.jpg"/><img src="images/p07_8fabc784e46bd84b25b04c9a0171f25fce6986372e57e835fd791f2685e099ed.jpg"/><img src="images/p07_a59bee22d9eb9d64f202b797ba0beff75d9035702c19b39c17e709e267e7aeec.jpg"/><img src="images/p07_d372ec06257312c729b9c2f686b111fe3a134254a83eb259f2d6c348b3b2998a.jpg"/></td></tr><tr><td rowspan="2">生成树协议STP</td><td colspan="7">自学习的过程可能导致以太网帧在网络的某个环路中无限制的兜圈子,为了解决这种兜圈子问题,IEEE的802.1D标准制定了一个生成树协议STP</td></tr><tr><td colspan="7">其要点是不改变网络的实际拓扑,逻辑上切断某些链路,使得一台主机到所有其他主机的路径是无环路的树状结构</td></tr></table>

## 4 网络层

<table><tr><td>网络层设计思路</td><td colspan="8">向上只提供简单灵活的、无连接的、尽最大努力交付的数据报服务</td></tr><tr><td rowspan="2">网络层两个层面</td><td>数据层面</td><td colspan="7">每个路由器根据本路由器生成的转发表,把收到的分组从查找到的对应接口转发出去,现在的路由器都采用硬件进行转发</td></tr><tr><td>控制层面</td><td colspan="7">路由器必须和相邻路由器经常交换路由信息,然后才能创造出本路由的路由表。计算路由需要用到软件,因此速度也会变慢</td></tr><tr><td rowspan="2">虚拟互连网络</td><td colspan="8">统一全球所有网络的标准成为同一类型是不可能完成的任务,让参加互连的计算机网络全部使用相同的网际协议IP,可以使这些性能各异的网络在网络层上看起来好像是一个统一的网络</td></tr><tr><td colspan="8">当虚拟互连网络的主机进行通信时,就好像在一个单个网络上通信一样,而看不见互连的各网络的具体异构细节</td></tr><tr><td rowspan="16">网际协议IP</td><td rowspan="3">IP地址及其表示方法</td><td colspan="7">IPv4地址共32位,采用两级结构,可表示为{&lt;网络号&gt;,&lt;主机号&gt;}</td></tr><tr><td>网络号</td><td colspan="6">标志主机或路由器所连接到的网络,一个网络号在互联网范围内必须是唯一的</td></tr><tr><td>主机号</td><td colspan="6">标志该主机或路由器,一个主机号在所连接的网络中必须是唯一的,不同网络中可以重复,但代表的是不同的主机</td></tr><tr><td rowspan="13">分类的IP地址</td><td colspan="7">A类 0 网络号(7位) 主机号(24位)B类 10 网络号(14位) 主机号(16位)C类 110 网络号(21位) 主机号(8位)D类 1110 多播组号(28位)E类 1111 留待后用(28位)</td></tr><tr><td rowspan="5">A类</td><td>标识</td><td colspan="5">开头固定为0</td></tr><tr><td>结构</td><td colspan="5">8位bit网络号+24bit主机号</td></tr><tr><td>可用网络号范围</td><td colspan="5">1~126</td></tr><tr><td>可指派网络号个数</td><td colspan="5">27-2</td></tr><tr><td>最大主机数</td><td colspan="5">224-2</td></tr><tr><td rowspan="5">B类</td><td>标识</td><td colspan="5">开头固定为10</td></tr><tr><td>结构</td><td colspan="5">16位bit网络号+16bit主机号</td></tr><tr><td>可用网络号范围</td><td colspan="5">128.0~191.255</td></tr><tr><td>可指派网络号个数</td><td colspan="5">214</td></tr><tr><td>最大主机数</td><td colspan="5">216-2</td></tr><tr><td rowspan="2">C类</td><td>标识</td><td colspan="5">开头固定为110</td></tr><tr><td>结构</td><td colspan="5">24位bit网络号+8bit主机号</td></tr><tr><td rowspan="23">网际协议IP</td><td rowspan="13">分类的IP地址</td><td rowspan="3">C类</td><td colspan="2">可用网络号范围</td><td colspan="4">192.0.0~223.255.255</td></tr><tr><td colspan="2">可指派网络号个数</td><td colspan="4">221</td></tr><tr><td colspan="2">最大主机数</td><td colspan="4">28-2</td></tr><tr><td rowspan="2">D类</td><td colspan="2">标识</td><td colspan="4">开头固定为1110</td></tr><tr><td colspan="2">用途</td><td colspan="4">用于多播</td></tr><tr><td rowspan="2">E类</td><td colspan="2">标识</td><td colspan="4">开头固定为1111</td></tr><tr><td colspan="2">用途</td><td colspan="4">留待后用,不能被分配给普通的设备或网络,也不会出现在公共互联网上</td></tr><tr><td rowspan="6">一般不指派的特殊IP地址</td><td>网络号</td><td>主机号</td><td>源地址使用</td><td>目的地址使用</td><td colspan="2">含义</td></tr><tr><td>0</td><td>0</td><td>可以</td><td>不可以</td><td colspan="2">本网络上的本主机</td></tr><tr><td>0</td><td>X</td><td>可以</td><td>不可以</td><td colspan="2">本网络上主机号X的主机</td></tr><tr><td>全1</td><td>全1</td><td>不可以</td><td>可以</td><td colspan="2">在本网络上进行广播(路由器不转发)</td></tr><tr><td>X</td><td>全1</td><td>不可以</td><td>可以</td><td colspan="2">对网络号为X的网络上的所有主机进行广播</td></tr><tr><td>127</td><td>非全0或全1的任何数</td><td>可以</td><td>可以</td><td colspan="2">用于本地软件环回测试</td></tr><tr><td rowspan="10">无分类编址CIDR</td><td rowspan="2">网络前缀</td><td colspan="6">{&lt;网络前缀&gt;,&lt;主机号&gt;}/网络前缀所占比特数</td></tr><tr><td colspan="6">分类编址的每一种网络的网络号是固定的,但是网络前缀可以在O~32之间选取任意值</td></tr><tr><td rowspan="2">地址块</td><td colspan="6">CIDR把网络前缀相同的所有连续的IP地址组成一个CIDR地址块</td></tr><tr><td colspan="6">一个CIDR地址块包含的IP地址数目,取决于网络前缀的位数只要知道了CIDR地址块中任意一个IP地址,就可以知道这个地址块的起始地址(最小地址)和最大地址,以及地址块中有多少地址</td></tr><tr><td rowspan="3">地址掩码</td><td colspan="6">机器中存储的比特 10000000000000111100010001100000111128.14.35.7地址掩码 11111111111111111110000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000128.14.32.0通过IP地址和地址掩码相与的操作,我们就得到了网络号</td></tr><tr><td colspan="6">将IP地址与地址掩码按位与AND运算后即可得到网络前缀</td></tr><tr><td colspan="6">地址掩码的1对应了网络前缀,0对应了主机号</td></tr><tr><td rowspan="3">子网划分</td><td colspan="2" rowspan="3">原理</td><td colspan="4">纯属一个单位内部的事情,单位对外仍然表现为没有划分子网的网络</td></tr><tr><td colspan="4">从主机号借用若干bit作为子网号</td></tr><tr><td colspan="4">{&lt;网络号&gt;,&lt;子网号&gt;,&lt;主机号&gt;}</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="6">网际协议IP</td><td rowspan="6">无分类编址CIDR</td><td rowspan="2">定长子网划分</td><td colspan="3">某学校有一CIDR地址块193.115.21.0/24,假设采用定长子网给各部门分配IP地址</td></tr><tr><td colspan="3">[IMAGE]子网掩码:255.255.255.192</td></tr><tr><td rowspan="4">变长子网划分</td><td colspan="3">某学校有一CIDR地址块193.115.21.0/24,假设采用变长子网给各部门分配IP地址</td></tr><tr><td colspan="3">[IMAGE]每个子网的子网号不能互为前缀</td></tr><tr><td colspan="3">【举例】将CIDR地址块218.75.230.0/24划分为5个子块,以便分配给5个子网。变长子网划分各地址块包含地址数量原网络前缀/24012(32-24)=256网络前缀增加1位/25012(32-25)=128网络前缀增加2位/26012(32-26)=64网络前缀增加3位/27012(32-27)=32原网络前缀/24012(32-24)=256网络前缀增加1位/25012(32-25)=128网络前缀增加2位/26012(32-26)=64网络前缀增加3位/27012(32-27)=32划分方案1各地址块包含地址数量<img src="images/p07_556c4ea882c65d20c4dedd6192ded70d4523e9744ed0ac845080404e3f20b20d.jpg"/>划分方案2</td></tr><tr><td colspan="3">1.选择的节点不存在祖先或者双亲关系2.选择的所有节点恰好能构成一个地址空间,即选择的节点必须覆盖这些节点下的所有子孙</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="49">网际协议IP</td><td>无分类编址CIDR</td><td>路由聚合</td><td colspan="6">172.18.129.0/24
网络号均为前24bit,也就是前3个数字
因为这些IP地址只有第三个数字不同,
所以我们直接对比第三个数字在二进制下的情况
172.18.130.0/24
129=1000 0001
130=1000 0010
132=1000 0100
133=1000 0101
取出他们的最长公共前缀,
就是路由聚合的第三组数字结果了
172.18.132.0/24
题目给出的3组IP地址,二进制下网络号的前21bit完全相同
所以路由聚合的结果应该是一个这样的IP地址:
172.18.[1000 0xxx].x/21</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td rowspan="48">IP数据报格式</td><td rowspan="47" colspan="7">位
0 4 8 16 19 24 31
版本
首部长度
区分服务
总长度</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td rowspan="19"></td><td rowspan="19"></td><td rowspan="19"></td><td rowspan="19"></td><td rowspan="9"></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td></td><td></td><td></td><td></td><td>DF=0时才允许分片</td></tr><tr><td rowspan="11">网际协议IP</td><td rowspan="11">IP数据报格式</td><td rowspan="3">片偏移</td><td rowspan="2">13位</td><td>以8B为偏移单位,也就是除了最后一个数据报片外,每个分片的数据载荷一定是8B的整数倍</td></tr><tr><td>为了记录较长的分组在分片后,某片在原分组中的相对位置。也就是相对于用户数据字段的起点,该片从何处开始</td></tr><tr><td colspan="2">[2018]分片大练习:总长度1600B的IP分组,首部20B,链路层MTU=800B,分片时尽可能分最大片,则一个最大IP分片封装数据的字节数是多少?至少分为几个分片?每个分片的片偏移量是多少?20B首部 776B数据 704B数据因为链路层的MTU=800B,所以数据部分最大780B,有些同学直接就按照数据部分大小780+700分片了,想想错在困困?片偏移:占13位,是为了记录较长的分组在分片后,某片在原分组中的相对位置、也则是相对于用户数据字段的起点,该片从何处开始。片偏移以8B为偏移单位。也就是除了最后一个数据报片外,每个分片的数据长度一定是8B的倍数倍780不足8的倍数倍因此第一个分片数据部分的最大值应该是780之下,8的最大倍数,即776B第二个分片数据部分为1480-776=704B第一个分片是第0~775B数据,片偏移=0 第二个分片是第776B~1479B数据,片偏移=776/8=9720B首部 776B数据 20B首部 704B数据</td></tr><tr><td rowspan="2">生存时间TTL</td><td rowspan="2">8位</td><td>路由器先将TTL值减1再转发该数据报,若TTI减小到0,就丢弃这个数据报不再转发</td></tr><tr><td>TTL=最大跳数,意义是数据报在互联网中最多能经过多少个路由器,最大为255</td></tr><tr><td rowspan="2">协议</td><td>8位</td><td>此数据报携带的数据使用的是何种协议,目的主机的IP层就知道应该把数据部分上交给哪个协议进行处理</td></tr><tr><td colspan="2">协议名 ICMP IGMP IP TCP EGP IGP UDP IPv6 ESP OSPF协议字段值 1 2 4 6 8 9 17 41 50 89</td></tr><tr><td rowspan="3">首部校验和</td><td rowspan="3">16位</td><td>只检验数据报首部,不包括数据部分(MAC帧会检验数据部分)</td></tr><tr><td>数据报每经过一个路由器,一些字段可能会发生变化(TTL、标志、片偏移等),不校验数据部分能减少计算工作量</td></tr><tr><td>IP首部不采用CRC校验码,而是把首部划分成16位字序列,用反码把他们相加后,得到和的反码写入校验码字段</td></tr><tr><td>源地址/目的地址</td><td>32位</td><td>发送方/接收方的IP地址</td></tr><tr><td rowspan="2">MAC地址和IP地址</td><td colspan="4">IP地址是网络层和以上各层使用的地址,MAC地址是数据链路层使用的地址</td></tr><tr><td colspan="4">在分组和帧的传递过程中,MAC地址随时发生改变,而IP地址始终不变</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="11">地址解析协议ARP</td><td rowspan="3">概述</td><td colspan="4">ARP工作在网络层</td></tr><tr><td colspan="4">在实际网络的链路上传送数据帧时,最终必须使用MAC地址而不是IP地址,由ARP实现IP到MAC的映射</td></tr><tr><td colspan="4">ARP用于解决同一个局域网上的主机或路由器从IP到MAC的映射问题,如果不在同一个局域网,就没办法也不需要解析出目的主机MAC地址</td></tr><tr><td rowspan="8">工作原理</td><td colspan="4">主机A希望给主机B发送IP数据报</td></tr><tr><td colspan="2">ARP缓存表中有B的MAC地址</td><td colspan="2">直接把这个MAC地址作为目的MAC地址写入帧</td></tr><tr><td rowspan="6" colspan="2">ARP缓存表中无B的MAC地址</td><td colspan="2">A广播发送ARP请求分组:我的IP地址是 $IP_A$ ,MAC地址是 $MAC_A$ ,我想知道IP地址为 $IP_B$ 的主机的MAC地址</td></tr><tr><td colspan="2">在本局域网上的所有主机上运行的ARP进程都会收到此ARP请求分组</td></tr><tr><td colspan="2">B的IP地址与请求分组要查询的IP地址一致,因此收下该分组,向A单播ARP响应分组:我的IP地址是 $IP_B$ ,我的MAC地址是 $MAC_B$ </td></tr><tr><td colspan="2">为了减少网络上的通信量,主机B在收到A的ARP请求分组时,会根据请求分组中A的IP地址和MAC地址,写入B自己的ARP高速缓冲</td></tr><tr><td colspan="2">其余所有主机的IP地址和ARP请求分组中要查询的IP地址都不一致,因此不会理睬这个ARP请求分组</td></tr><tr><td colspan="2">主机A收到ARP响应分组后,就在其ARP高速缓存中写入主机B的IP地址到MAC地址的映射</td></tr><tr><td rowspan="10">IP转发分组的过程</td><td rowspan="5">转发算法</td><td colspan="4">1.从收到的分组的首部提取目的主机的IP地址D</td></tr><tr><td colspan="4">2.若查找到有特定主机路由(目的地址为D),就按照这条路由的下一跳转发分组,否则从转发表中下一行开始检查,执行3</td></tr><tr><td rowspan="2" colspan="2">3.把这一行的子网掩码与目的地址D进行按位与运算</td><td>运算结果与本行的前缀匹配</td><td>查找结束,按照下一跳所指出的进行处理(实际上还要考虑最长前缀匹配)</td></tr><tr><td>否则</td><td>若转发表还有下一行,则对下一行进行检查,重新执行3</td></tr><tr><td colspan="4">4.若转发表中有一个默认路由,则按照指明的接口,把分组传送到指明的默认路由器,否则,报告转发分组出错</td></tr><tr><td>最长前缀匹配</td><td colspan="4">在采用CIDR编址时,如果一个分组在转发表中可以找到多个匹配的前缀,选择前缀最长的一个作为匹配的前缀</td></tr><tr><td rowspan="2">特殊路由</td><td rowspan="2">主机路由</td><td colspan="3">对特定目的主机的IP地址专门指明一个路由</td></tr><tr><td colspan="3">a.b.c.d/32</td></tr><tr><td rowspan="2">特殊路由</td><td rowspan="2">默认路由</td><td colspan="3">只要目的网络的前缀不在转发表中,一律发往默认路由</td></tr><tr><td colspan="3">0.0.0.0/0 而联网</td></tr></table>

## BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="15">网际控制报文协议ICMP</td><td rowspan="3">概述</td><td colspan="4">ICMP工作在网络层</td></tr><tr><td colspan="4">网络层使用的网际控制报文协议ICMP允许主机或路由器报告差错情况和提供有关异常情况的报告</td></tr><tr><td colspan="4">ICMP报文装在IP数据报中,作为其数据部分</td></tr><tr><td rowspan="11">ICMP报文的种类</td><td>种类</td><td>类型的值</td><td colspan="2">ICMP报文类型</td></tr><tr><td rowspan="5">差错报告报文</td><td>3</td><td>终点不可达</td><td>当路由器或主机不能交付数据报时就向源点发送终点不可达报文</td></tr><tr><td rowspan="2">11</td><td rowspan="2">时间超过</td><td>当路由器收到生存时间(TTL)为0的数据报时,除丢弃该数据报外,还要向源点发送时间超过报文</td></tr><tr><td>当终点在预先规定的时间内不能收到一个数据报的全部数据报片时,就把已收到的数据报片都丢弃,并向源点发送时间超过报文</td></tr><tr><td>12</td><td>参数问题</td><td>当路由器或目的主机收到的数据报的首部中的字段的值不正确时,丢弃该数据报,向源点发送参数问题报文</td></tr><tr><td>5</td><td>改变路由(重定向)</td><td>路由器把改变路由报文发送给主机,让主机知道下次应将数据报发送给另外的路由器(也就是说找到了更好的路由)</td></tr><tr><td rowspan="5">询问报文</td><td rowspan="3">8或0</td><td rowspan="3">回送请求或回送回答</td><td>ICMP回送请求报文是主机或路由器向一个特定的目的主机发出的询问</td></tr><tr><td>收到此报文的主机必须给源主机或路由器发送ICMP回送回答报文</td></tr><tr><td>这种询问报文用来测试目的站是否可达以及了解其有关状态</td></tr><tr><td rowspan="2">13或14</td><td rowspan="2">时间戳请求或时间戳回答</td><td>在ICMP时间戳请求报文发出后,就能够收到对方响应的ICMP时间戳回答报文</td></tr><tr><td>利用在报文中记录的时间戳,发送方很容易计算出当前网络的往返时延</td></tr><tr><td>ICMP差错报告报文</td><td colspan="4"><img src="images/p07_85a7d73545314aca18e69fac84ccea364c5651c1f7f29c45fcfba0b57b1f5f1a.jpg"/></td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="17">网际控制报文协议ICMP</td><td rowspan="6">ICMP差错报告报文</td><td colspan="3">把收到的需要进行差错报告的IP数据报的首部和数据字段的前8个字节提取出来,作为ICMP报文的数据字段,再加上相应的ICMP差错报告报文的前8个字节,就构成了ICMP差错报告报文</td></tr><tr><td colspan="3">整个ICMP报文作为IP数据报的数据字段发送给源点</td></tr><tr><td rowspan="4">不该发送ICMP差错报告报文的情况</td><td colspan="2">对ICMP差错报告报文,不再发送ICMP差错报告报文</td></tr><tr><td colspan="2">对第一个分片的数据报片的所有后续数据报片,都不发送ICMP差错报告报文</td></tr><tr><td colspan="2">对具有多播地址的数据报,都不发送ICMP差错报告报文</td></tr><tr><td colspan="2">对具有特殊地址(如127.0.0.0或0.0.0.0)的数据报,不发送ICMP差错报告报文</td></tr><tr><td rowspan="11">ICMP的应用</td><td rowspan="2">分组网间探测PING</td><td colspan="2">ICMP回送请求和回答报文</td></tr><tr><td colspan="2">工作在应用层</td></tr><tr><td rowspan="9">Traceroute</td><td colspan="2">ICMP时间超过报文和ICMP终点不可达差错报文</td></tr><tr><td colspan="2">工作在网络层</td></tr><tr><td colspan="2">IP0路由器R1路由器R2路由器R3路由器R4IP5IP1IP2IP3IP4IP5</td></tr><tr><td rowspan="6">工作原理</td><td>traceroute从源主机向目的主机发送一连串的IP数据报,数据报中封装的是无法交付的UDP用户数据报</td></tr><tr><td>第一个数据报P1的生存时间TTL设置为1,当P1到达路径上的第一个路由器R1时,R1先收下它,然后把TTL减1</td></tr><tr><td>此时TTL=0,R1将P1丢弃,并向源主机发送一个ICMP时间超过差错报告报文</td></tr><tr><td>源主机发送第二个数据报P2,TTL设置为2,P2到达R1,TTL减1,转发给R2,TTL减1变为0,R2将P2丢弃,并向源主机发送一个ICMP时间超过差错报告报文</td></tr><tr><td>就这样一直继续下去,当最后一个数据报到达目的主机时,TTL是1,主机不转发数据报,也不会把TTL值减1,但因IP数据报中封装的是无法交付的UDP用户数据报,因此目的主机要向源主机发送ICMP终点不可达差错报文</td></tr><tr><td>这样,源主机达到了自己的目的,这些路由器和最后目的主机发来的ICMP报文正好给出了源主机想要知道的路由信息——到达目的主机所经过的路由器的IP地址,以及到达其中每一个路由器的往返时间。</td></tr></table>

## BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="27">IPv6</td><td rowspan="16">基本首部</td><td rowspan="7" colspan="5">位0 4 12 16 24 31IPv6的基本首部(40B)IPv6的有效载荷(至64KB)</td></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr></tr><tr><td>版本(version)</td><td>4位</td><td colspan="3">指明了协议的版本,对IPv6该字段是6</td></tr><tr><td rowspan="2">通信量类(traffic class)</td><td rowspan="2">8位</td><td colspan="3">为了区分不同的IPv6数据报的类别或优先级</td></tr><tr><td colspan="3">和IPv4的区分服务字段的作用相似</td></tr><tr><td>流标号(flow label)</td><td>20位</td><td colspan="3">所谓流就是网络上从特定源点到特定终点(单播或多播)的一系列数据报所有属于同一个流的数据报都有同样的流标号</td></tr><tr><td rowspan="2">有效载荷长度(payload length)</td><td rowspan="2">16位</td><td colspan="3">指明IPv6数据报除基本首部以外的字节数(所有扩展首部都算在有效载荷内)</td></tr><tr><td colspan="3">最大值64KB (65535B)</td></tr><tr><td>下一个首部(next header)</td><td>8位</td><td colspan="3">相当于IPv4的协议字段或可选字段</td></tr><tr><td>跳数限制(hop limit)</td><td>8位</td><td colspan="3">用来防止数据报在网络中无限期地存在源点在每个数据报发出时设置某个跳数限制(最大为255跳),每个路由器在转发数据报时,要先把跳数限制字段的值减1,当值为0时,丢弃这个数据报</td></tr><tr><td>源地址/目的地址</td><td>128位</td><td colspan="3">发送方/接收方的IP地址</td></tr><tr><td rowspan="7">扩展首部</td><td colspan="5">每一个扩展首部都由若干字段组成,长度各不相同,但所有的扩展首部的第一个字段都是8位的下一个首部字段,指出该扩展首部后面的扩展首部是什么</td></tr><tr><td rowspan="6">类别</td><td colspan="4">逐跳选项</td></tr><tr><td colspan="4">路由选择</td></tr><tr><td colspan="4">分片(IPv6允许主机分片,不允许路由器分片)</td></tr><tr><td colspan="4">鉴别</td></tr><tr><td colspan="4">封装安全有效载荷</td></tr><tr><td colspan="4">目的站选项</td></tr><tr><td rowspan="4">IPv6的变化</td><td>更大的地址空间</td><td colspan="4">IPv6的地址从32位扩大到128位</td></tr><tr><td>扩展的地址层次结构</td><td colspan="4">IPv6由于地址空间很大,因此可以划分为更多的层次</td></tr><tr><td>灵活的首部格式</td><td colspan="4">IPv6的首部定义了许多可选的扩展首部,比IPv4提供更多的功能</td></tr><tr><td>改进的选项</td><td colspan="4">IPv6允许数据报含有选项的控制信息,因而可以包含一些新的选项但IPv6的首部长度是固定的,其选项放在有效载荷中</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="20">IPv6</td><td rowspan="4">IPv6的变化</td><td>支持即插即用</td><td colspan="2">因此IPv6不需要使用DHCP</td></tr><tr><td>IPv6首部改为8字节对齐</td><td colspan="2">即首部长度必须是8的整数倍</td></tr><tr><td colspan="3">允许协议继续扩充</td></tr><tr><td colspan="3">支持资源的预分配</td></tr><tr><td rowspan="8">IPv4 vs IPv6</td><td colspan="3">取消了首部长度字段,因为它的首部长度固定40B</td></tr><tr><td colspan="3">取消了服务类型字段,因为优先级和流标号实现了服务类型字段的功能</td></tr><tr><td colspan="3">取消了总长度字段,改用有效载荷长度字段</td></tr><tr><td colspan="3">取消标识、标志和片偏移字段,因为这些功能已包含在分片扩展首部中</td></tr><tr><td colspan="3">把TTL字段改称为跳数限制字段,但作用一样</td></tr><tr><td colspan="3">取消了协议字段,改用下一个首部字段</td></tr><tr><td colspan="3">取消了检验和字段,这样可以加快路由器处理数据报的速度</td></tr><tr><td colspan="3">取消了选项字段,而用扩展首部来实现选项功能</td></tr><tr><td rowspan="4">IPv6的目的地址</td><td>单播</td><td colspan="2">传统的点对点通信</td></tr><tr><td rowspan="2">多播</td><td colspan="2">一点对多点</td></tr><tr><td colspan="2">IPv6没有采用广播的术语,而是将广播看成多播的一个特例</td></tr><tr><td>任播</td><td colspan="2">IPv6增加的一种类型,终点是一组计算机,但数据报只交付按照路由算法得出的距离最近的那一个</td></tr><tr><td rowspan="4">IPv6的地址</td><td rowspan="4">冒号十六进制记法</td><td colspan="2">104.230.140.100.255.255.255.0.0.17.128.150.10.255.255↓68E6:8C64:FFFF:FFFF:0:1180:960A:FFFF0000FF05:0:0:0:0:0:B3↓FF05::B3</td></tr><tr><td colspan="2">每4位的值用十六进制值表示,各值之间用冒号分隔,可以将0000省略为0</td></tr><tr><td rowspan="2">零压缩</td><td>一连串的0可以用一串冒号代替</td></tr><tr><td>任一地址只能使用一次零压缩</td></tr></table>

<table><tr><td rowspan="21">IPv6</td><td rowspan="18">IPv6的地址</td><td rowspan="18">常用地址分类</td><td>地址类型</td><td colspan="2">地址块前缀</td><td colspan="2">前缀的CIDR记法</td></tr><tr><td>未指明地址</td><td colspan="2">00...0(128位)</td><td colspan="2">::/128</td></tr><tr><td>环回地址</td><td colspan="2">00...1(128位)</td><td colspan="2">::1/128</td></tr><tr><td>多播地址</td><td colspan="2">11111111</td><td colspan="2">FF00::/8</td></tr><tr><td>本地站点单播地址</td><td colspan="2">111111011</td><td colspan="2">FEC0::/10</td></tr><tr><td>本地链路单播地址</td><td colspan="2">111111010</td><td colspan="2">FE80::/10</td></tr><tr><td>全球单播地址</td><td colspan="4">如下图</td></tr><tr><td colspan="5">节点地址(128bit)</td></tr><tr><td colspan="2">子网前缀(n bit)</td><td colspan="3">接口标识符(128-n)bit</td></tr><tr><td colspan="2">全球路由选择前缀(n bit)</td><td>子网标识符(m bit)</td><td colspan="2">接口标识符(128-n-m)bit</td></tr><tr><td colspan="5">IPv6的单播地址的几种划分方法</td></tr><tr><td rowspan="2">未指明地址</td><td colspan="4">16字节的全0地址</td></tr><tr><td colspan="4">不能用于作目的地址,只能将某台主机当作源地址使用,条件是这台主机还没有配置到一个标准的IP地址</td></tr><tr><td>环回地址</td><td colspan="4">和IPv4的环回地址作用一样</td></tr><tr><td>多播地址</td><td colspan="4">功能和IPv4的一样</td></tr><tr><td>本地站点单播地址</td><td colspan="4">有些单位的内部网络使用TCP/IP协议,但并没有接到互联网,连接在这样的内部网络的主机都可以使用这种本地站点单播地址进行通信,但不能和互联网上的主机进行通信</td></tr><tr><td>本地链路单播地址</td><td colspan="4">这种地址是在单一链路上使用的,当一个节点启用IPv6时就自动生成本地链路地址(此时这个节点并没有连接在某个网络上),当需要把分组发往单一链路的设备而不希望该分组被转发到该链路范围以外的地方时,就可以使用这种特殊地址</td></tr><tr><td>全球单播地址</td><td colspan="4">可把128位都作为一个节点的地址,也可以用n位做网络前缀,剩下的(128-n)作为接口标识符(就是IPv4的主机号),还可以划分成三级,用n位作为全球路由选择前缀,m位作为网络前缀,剩下的(128-m-n)位作为接口标识符</td></tr><tr><td rowspan="3">IPv4向IPv6过渡</td><td rowspan="2">双协议栈</td><td colspan="5">主机或路由器同时装有IPv4和IPv6两种协议栈</td></tr><tr><td colspan="5">双协议栈主机使用DNS查询目的主机采用哪一种地址,如果返回的是IPv4地址,则双协议栈的源主机就使用IPv4地址,IPv6同理</td></tr><tr><td>隧道技术</td><td colspan="5">将整个IPv6数据报封装到IPv4数据报的数据部分,使得IPv6数据报可以在IPv4网络的隧道中传输</td></tr><tr><td rowspan="4">路由选择协议</td><td rowspan="4">分层次的路由选择协议</td><td rowspan="2">内部网关协议IGP</td><td colspan="5">在一个AS内部使用的路由选择协议,与在互联网上的其他AS选用什么路由协议无关</td></tr><tr><td colspan="5">目前这类路由选择协议用得最多的是RIP和OSPF协议</td></tr><tr><td rowspan="2">外部网关协议EGP</td><td colspan="5">若源主机和目的主机处在不同的AS中,那么不同AS之间的路由选择就需要用到外部网关协议</td></tr><tr><td colspan="5">目前使用最多的外部网关协议是BGP</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="20">路由选择协议</td><td rowspan="20">内部网关协议RIP</td><td rowspan="3">属性</td><td colspan="3">基于距离向量</td></tr><tr><td colspan="3">应用层协议基于UDP</td></tr><tr><td colspan="3">端口号520</td></tr><tr><td>规则</td><td colspan="3">每个路由器都要维护从它自身到其他每个目的网络的距离记录</td></tr><tr><td rowspan="5">规则</td><td colspan="3">每经过一个路由器,跳数加1</td></tr><tr><td colspan="3">允许一条路径最多包含15个路由器,跳数为16表示不可达</td></tr><tr><td colspan="3">仅和相邻路由器交换信息</td></tr><tr><td colspan="3">路由器交换的信息是当前路由器所知道的全部信息,即自己的路由表</td></tr><tr><td colspan="3">按固定时间间隔(30s)交换路由信息,每个路由器都有自己的计时器,所以不是所有路由器都会在同一时刻交换路由信息,只有自己的计时器到时间了才会和相邻路由器交换</td></tr><tr><td>路由表项</td><td>目的网络N</td><td>距离d</td><td>下一跳路由器地址X</td></tr><tr><td rowspan="6">路由表的更新</td><td rowspan="2">1.对地址为X的相邻路由器发来的RIP报文,修改所有项目</td><td colspan="2">下一跳改为X</td></tr><tr><td colspan="2">距离字段+1</td></tr><tr><td rowspan="3">2.对修改后的RIP报文中的每个项目</td><td>路由表中没有网络N</td><td>将该项目添加到路由表</td></tr><tr><td>有目的网络N,且下一跳路由器的地址是X</td><td>用收到的项目替换原路由表中的项目</td></tr><tr><td>有目的网络N,且下一跳的路由器地址不是X</td><td>如果收到的项目中的距离d小于路由表中的距离,替换</td></tr><tr><td colspan="3">如果180s(默认超时时间)还没有收到相邻路由器的更新路由表,则将相邻路由器记为不可达路由器,距离设置为16</td></tr><tr><td rowspan="4">性能</td><td rowspan="2">优点</td><td colspan="2">实现简单</td></tr><tr><td colspan="2">开销小</td></tr><tr><td rowspan="2">缺点</td><td colspan="2">只适合小型网络</td></tr><tr><td colspan="2">慢收敛(坏消息传得慢)</td></tr></table>

<table><tr><td rowspan="16">路由选择协议</td><td rowspan="3">内部网关协议RIP</td><td rowspan="3">坏消息传得慢</td><td colspan="2"><img src="images/p07_8921d81bcb4e1ff107f4a1886474bcd8866300e6f80671011e9973b1afd31c60.jpg"/>R1到Net1的链路故障,R1无法到达Net1但30s后R1才会更新信息给R2然而R2可能已经先把自己的路由表发送给了R1</td></tr><tr><td colspan="2">按固定时间间隔交换路由信息,如果R2的更新时间比R1来得早,就会导致慢收敛现象</td></tr><tr><td colspan="2">因此可对RIP进行优化,一旦网络拓扑发生变化,路由器就及时向相邻路由器告知拓扑变化后的路由信息</td></tr><tr><td rowspan="13">内部网关协议OSPF</td><td rowspan="3">属性</td><td colspan="2">基于链路状态</td></tr><tr><td colspan="2">网络层协议</td></tr><tr><td colspan="2">IP数据报首部协议字段为89</td></tr><tr><td rowspan="4">规则</td><td colspan="2">当链路状态发生变化时,路由器向所有路由器用洪泛法发送链路状态信息,这只是路由器所知道的部分信息</td></tr><tr><td colspan="2">由于各路由器之间频繁交换链路状态信息,因此所有路由器最终都能建立一个链路状态数据库,这个数据库实际上就是全网的拓扑结构图,这个拓扑结构图在全网范围内是一致的,因此每一个路由器都知道全网有多少个路由器,以及哪些路由器是相连的、代价是多少等等,每一个路由器使用数据库中的数据来构造自己的路由表</td></tr><tr><td colspan="2">每隔一段时间(如30分钟)就要刷新一次数据库中的链路状态</td></tr><tr><td colspan="2">如果到同一个目的网络有多条相同代价的路径,那么可以将通信量分配给这几条路径,即负载均衡</td></tr><tr><td rowspan="2">特点</td><td colspan="2">OSPF支持子网划分和CIDR</td></tr><tr><td colspan="2">OSPF会让每个链路带上一个32位的序号,序号越大,状态越新</td></tr><tr><td rowspan="4">五种分组</td><td colspan="2"></td></tr><tr><td rowspan="3">问候分组(Hello)</td><td>用来发现和维持邻站的可达性</td></tr><tr><td>两个相邻路由器每隔10秒就要交换一次问候分组</td></tr><tr><td>若40秒没有收到某个相邻路由器发来的问候分组,则可认为该相邻路由器是不可达的,应立即修改链路状态数据库,并重新计算路由表</td></tr><tr><td rowspan="19">路由选择协议</td><td rowspan="7">内部网关协议OSPF</td><td rowspan="7">五种分组</td><td rowspan="2">数据库描述分组(Database Description)</td><td>向邻站给出自己的链路状态数据库中的所有链路状态项目的摘要信息</td></tr><tr><td>每个路由器用数据库描述分组和相邻路由器交换本数据库已有的链路状态摘要信息</td></tr><tr><td rowspan="2">链路状态请求分组(Link State Request)</td><td>向对方请求发送某些链路状态项目的详细信息</td></tr><tr><td>数据库描述分组交换过后,路由器就使用链路状态请求分组请求对方发送自己缺少的一些链路状态信息经过一系列分组交换,全网同步的链路数据库就建立了</td></tr><tr><td rowspan="2">链路状态更新分组(Link State Update)</td><td>用洪泛法对全网更新链路状态,这是最复杂的分组</td></tr><tr><td>网络运行过程中,一旦一个路由器链路状态发生变化,就要使用链路状态更新分组,洪泛法向全网更新链路状态</td></tr><tr><td>链路状态确认分组(Link State Acknowledgment)</td><td>对链路更新分组的确认</td></tr><tr><td rowspan="12">外部网关协议BGP</td><td rowspan="4">属性</td><td colspan="2">基于路径向量</td></tr><tr><td colspan="2">应用层协议</td></tr><tr><td colspan="2">基于TCP</td></tr><tr><td colspan="2">力求找到一条能到达目的网络且不兜圈子的路由,并非是最佳路由</td></tr><tr><td rowspan="4">规则</td><td colspan="2">每个自治系统的管理员至少选择一个路由器作为BGP发言人</td></tr><tr><td colspan="2">BGP发言人与其他自治系统中的BGP发言人建立TCP连接,在此连接上交换BGP报文以建立BGP会话,再利用BGP会话交换路由信息</td></tr><tr><td colspan="2">每个BGP发言人需要运行BGP和该AS所用的内部网关协议</td></tr><tr><td colspan="2">BGP刚运行时,和邻站交换整个BGP路由表,但以后只需要在发生变化时和邻站更新有变化的部分</td></tr><tr><td>特点</td><td colspan="2">支持CIDR</td></tr><tr><td rowspan="3">四种报文</td><td rowspan="3">OPEN(打开)报文</td><td>用来与BGP连接对等端建立关系</td></tr><tr><td>两个路由器之间建立了TCP连接后,接着就必须发送OPEN报文,作用是相互识别对方,协商一些协议参数</td></tr><tr><td>收到OPEN报文的路由器发回KEEPALIVE报文表示接受建立BGP连接</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="8">路由选择协议</td><td rowspan="8">外部网关协议BGP</td><td rowspan="8">四种报文</td><td rowspan="2">UPDATE(更新)报文</td><td>用来通告某一路由的信息,以及列出要撤销的路由</td></tr><tr><td>UPDATE报文是BGP协议的核心,用来撤销它以前曾通知过的路由,或宣布增加新的路由撤销可以一次撤销很多条,但增加每次只能一条</td></tr><tr><td rowspan="5">KEEPALIVE(保活)报文</td><td>用来周期性地证实与对等端的连通性</td></tr><tr><td>BGP连接的两个对等端之间周期性交换KEEPALIVE报文,以表示协议工作正常</td></tr><tr><td>KEEPALIVE报文只包含BGP报文的通用首部(19字节),因此不会在网络上产生多少开销</td></tr><tr><td>每个路由器都有一个保持时间计时器,每收到一个BGP报文,这个计时器就重置一次,重新从0开始计时,如果在保持时间内没有收到对等端发来的任何一种报文,就认为对方不能工作了</td></tr><tr><td>发送KEEPALIVE报文的时间间隔取保持时间的1/3,但如果保持时间取0,那么就表示永远不发送KEEPALIVE报文,表示这条BGP连接总是正常工作的</td></tr><tr><td>NOTIFICATION(通知)报文</td><td>用来发送检验到的差错</td></tr><tr><td rowspan="5">IP多播</td><td rowspan="5">基本概念</td><td colspan="3">源主机一次发送的单个分组可以抵达用一个组地址标识的若干目标主机,并让它们正确接收</td></tr><tr><td colspan="3">用每一个D类地址标志一个多播组,所以D类地址可以标志 $2^{28}$ 个多播组</td></tr><tr><td colspan="3">多播数据报同样也是尽最大努力交付,不能保证一定能够交付多播组内的所有成员</td></tr><tr><td colspan="3">多播地址只能用于目的地址,不能作为源地址</td></tr><tr><td colspan="3">多播数据报和普通IP数据报的区别就是它使用D类地址作为目的地址,并且首部字段中的协议字段值是2,表明使用网际组管理协议IGMP</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="3">IP多播</td><td rowspan="3">局域网硬件多播</td><td colspan="2">这5位不使用32位D类IP地址1110 2222 2xxx.xxxx xxxx xxxx xxxx0000 0001 0000 0000 0101 1110 0xxx xxxx xxxx xxxx xxxxx01 00 5E 00-00-00 到7F-FF-FF多对一映射会出现多个IP地址转换成以太网多播地址相同的情况如224.128.64.32(E0-80-40-20)和224.0.64.32(E0-00-40-20)转换成以太网多播地址都是01-00-5E-00-40-20224.128.64.32 1110 0000 1000 0000 0100 0000 0010 00000000 0000 0001 0000 0000 0101 1110 0000 0000 0100 0000 0010 0000224.0.64.32 1110 0000 0000 0000 0000 0100 0000 0010 00000000 0000 0001 0000 0000 0101 1110 0000 0000 0100 0000 0010 0000以太网多播IP地址224.215.145.230应该映射到的多播MAC地址是(A.01-00-5E-57-91-E6)B.01-00-5E-D7-91-E8 C.01-00-5E-5B-91-E6 D.01-00-5E-55-91-E6224 215 145 230这5位不使用32位D类IP地址 1110 0000 1101 0111 1001 0001 1110 01100000 0001 0000 0000 0101 1110 0101 0111 1001 0001 1110 011001 00 5E 57 91 E6</td></tr><tr><td colspan="2">01-00-5E-00-00-00到01-00-5E-7F-FF-FF的地址是以太网多播地址</td></tr><tr><td colspan="2">D类IP地址可供分配的有28位,这28位中只有后23位才映射以太网多播地址中的后23位,因此是多对一映射关系,可能会出现多个IP地址对应的以太网多播地址相同</td></tr><tr><td rowspan="10">网际组管理协议IGMP</td><td rowspan="3">概述</td><td colspan="2">路由器利用IGMP协议来获得多播组的成员信息</td></tr><tr><td colspan="2">IGMP协议让连接在本地局域网上的多播路由器知道本局域网上是否有主机参加或退出了某个多播组</td></tr><tr><td colspan="2">IGMP使用IP数据报传递报文,也向IP提供服务,一般把它视作IP的一个组成部分</td></tr><tr><td rowspan="2">工作阶段</td><td rowspan="2">第一阶段</td><td>当某台主机加入新的多播组时,该主机应向多播组的多播地址发送一个IGMP报文,声明自己要成为该组的成员</td></tr><tr><td>本地的多播路由器收到IGMP报文后,还要利用多播路由选择协议把这种组成员关系转发给互联网上的其他多播路由器</td></tr><tr><td>工作阶段</td><td>第二阶段</td><td>组成员关系是动态的,本地多播路由器需要周期探询本地局域网上的主机,以便知道这些主机是否还是组的成员只要有一台主机对某个组响应,那么多播路由器就认为这个组是活跃的如果一个组在经过几次的探询后仍然没有一台主机响应,多播路由器就认为本网络上的主机已经离开了这个组,因此也不再将这个组的成员关系转发给其他的多播路由器</td></tr><tr><td rowspan="4">具体措施</td><td colspan="2">在主机和多播路由器之间的所有通信都使用IP多播,只要有可能,携带IGMP报文的数据报都用硬件多播来传送,因此在支持硬件多播的网络上,没有参加IP多播的主机不会收到IGMP报文</td></tr><tr><td colspan="2">多播路由器在探询组成员关系时,只需要对所有的组发送一个请求信息的询问报文,而不需要对每一个组发送一个询问报文</td></tr><tr><td colspan="2">当同一个网络上连接有几个多播路由器时,它们能够迅速选择其中一个来探询主机的成员关系</td></tr><tr><td colspan="2">同一个组内的每一台主机都要监听响应,只要有本组的其他主机先发送了响应,自己就可以不再发送响应了</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="12">网络地址转换NAT</td><td rowspan="2">概述</td><td colspan="2">将专用网络地址转换为公用地址,从而对外隐藏内部管理的IP地址</td></tr><tr><td colspan="2">它使得整个专用网只需要一个全球IP地址就可以与因特网连通</td></tr><tr><td rowspan="3">私有地址划分</td><td>A类</td><td>10.0.0.0~10.255.255</td></tr><tr><td>B类</td><td>172.16.0.0~172.31.255.255</td></tr><tr><td>C类</td><td>192.168.0.0~192.168.255.255</td></tr><tr><td>原理</td><td colspan="2"><img src="images/p07_01e0852fc40b29169ba2de7a00727d8fccab1829566c24ef96e70979998494b6.jpg"/></td></tr><tr><td rowspan="2">规则</td><td colspan="2">通过NAT路由器的通信必须由专用网内的主机发起,如果有专用网外的主机要发起通信,IP数据报到达NAT路由器时,NAT路由器不知道应该把IP地址转换成专用网的哪一个本地IP地址,所以专用网内部的主机不能充当服务器使用</td></tr><tr><td colspan="2">NAT路由器有n个全球IP地址时专用网内最多可以同时有n台主机接入互联网如果专用网内主机过多,则需要轮流使用NAT路由器的全球IP</td></tr><tr><td rowspan="3">使用端口号的NAT(NAPT)</td><td colspan="2">192.168.0.3A主机向互联网发送IP数据报假设TCP端口号选择12345专用网192.168.0.0/16全球IP地址172.38.1.5方向字段常用的IP地址和端口号错误后的IP地址和端口号专用网-&gt;互联网道IP地址:TCP道端口192.168.0.3:12345172.38.1.5:40001专用网-&gt;互联网道IP地址:TCP道端口192.168.0.4:12345172.38.1.5:40002互联网-&gt;专用网目的IP地址:TCP目的端口172.38.1.5:40001192.168.0.3:12345互联网-&gt;专用网目的IP地址:TCP目的端口172.38.1.5:40002192.168.0.4:12345</td></tr><tr><td colspan="2">为了更有效地利用NAT路由器上的全球IP地址,常用的NAT转换表把运输层的端口号也利用上,这样就可以多个拥有本地地址的主机共用NAT路由器的一个全球IP地址,也就可以同时和互联网上不同主机进行通信</td></tr><tr><td colspan="2">NAPT路由器不止工作在网络层,转发数据报时需要查看和转换传输层的端口号</td></tr><tr><td>NAT路由器</td><td colspan="2">NAT路由器在转发IP数据报时,一定会更换其IP地址(源或者目的)</td></tr><tr><td rowspan="5">移动IP</td><td rowspan="5">基本概念</td><td>归属网络</td><td>每个主机默认连接的网络或初始申请接入的网络</td></tr><tr><td>永久地址(归属地址)</td><td>在归属网络中的IP地址在其整个移动通信过程中是始终不变的</td></tr><tr><td rowspan="2">归属代理</td><td>归属网络中,代表移动主机执行移动管理功能的实体</td></tr><tr><td>归属代理通常就是连接在归属网络上的路由器</td></tr><tr><td>外地网络(被访网络)</td><td>移动主机当前漫游所在的网络</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="9">移动IP</td><td rowspan="3">基本概念</td><td>外地代理</td><td colspan="2">外地网络中,帮助移动主机执行移动管理功能的实体</td></tr><tr><td rowspan="2">转交地址</td><td colspan="2">外地代理会为移动主机提供一个临时使用的属于外地网络的转交地址</td></tr><tr><td colspan="2">外地代理通常就是连接在外地网络上的路由器</td></tr><tr><td rowspan="5">工作原理</td><td colspan="3"></td></tr><tr><td colspan="3">1B发送给A的数据报的目的地址是A的永久地址</td></tr><tr><td colspan="3">2归属代理把B发来的数据报进行封装并发送给外地代理,新的数据报目的地址是A的转交地址</td></tr><tr><td colspan="3">3外地代理拆封数据报,取出原始数据报,转发给A,A收到B发送的数据报后也得到了B的IP地址</td></tr><tr><td colspan="3">4如果A要向B发送数据报,会以A的永久地址作为源地址,用B的IP地址作为目的地址,不再需要经过A的归属代理进行转发</td></tr><tr><td>三角形路由选择问题</td><td colspan="3"></td></tr><tr><td rowspan="7">网络层设备</td><td rowspan="7">路由器</td><td>任务</td><td colspan="2">连接不同的网络并完成路由转发</td></tr><tr><td rowspan="5">构成</td><td rowspan="2">控制层面</td><td>根据所选定的路由选择协议构造出路由表</td></tr><tr><td>经常或定期地与相邻路由器交换路由信息,不断更新和维护路由表</td></tr><tr><td rowspan="2">数据层面</td><td>根据转发表对分组进行处理</td></tr><tr><td>将某个输入端口进入的分组从一个合适的输出端口转发出去</td></tr><tr><td colspan="2">转发表由路由表得出,包含完成转发功能所必需的信息,一般不区分转发表和路由表</td></tr><tr><td>功能</td><td colspan="2">分组转发</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td></td><td></td><td>功能</td><td colspan="11">路由计算选择最佳路由/</td></tr><tr><td rowspan="16">网络层设备</td><td rowspan="16">软件定义网络SDN</td><td rowspan="4">概述</td><td rowspan="2">控制层面</td><td colspan="10">逻辑上集中的远程控制器</td></tr><tr><td colspan="10">掌握着主机和各网络的状态,能够为每一个分组计算出最佳的路由,然后再每一个路由器中生成其正确的转发表</td></tr><tr><td rowspan="2">数据层面</td><td colspan="2">匹配</td><td colspan="8">能够对不同层次-(链路层、网络层、传输层)的首部中的字段进行匹配</td></tr><tr><td colspan="2">动作</td><td colspan="8">能够做到转发分组、把具有同样目的地址的分组从不同的接口转发出去、重写IP首部或人为阻挡或丢弃一些分组</td></tr><tr><td rowspan="7">流表</td><td colspan="11"></td></tr><tr><td colspan="11">一个流就是穿过网络的一种分组序列,而在此序列中的分组都共享分组首部某些字段的值</td></tr><tr><td colspan="11">例如某个流可以是具有相同源IP地址和目的IP地址的所有分组</td></tr><tr><td rowspan="2">首部字段值</td><td colspan="10">实际上是一组字段,用来使入分组的对应首部与之相匹配,因此又称为匹配字段</td></tr><tr><td colspan="10">匹配不上的分组就被丢弃,或发送到远程控制器做更多的处理</td></tr><tr><td>计数器</td><td colspan="10">一组计数器,可包括已经与该表项匹配的分组数量,以及从该表项上次更新到现在经历的时间</td></tr><tr><td>动作</td><td colspan="10">一组动作,例如当分组匹配到某个流表项时把分组转发到指明的端口,或丢弃该分组,或把分组进行复制后再从多个端口转发出去,或重写分组的首部字段</td></tr><tr><td rowspan="5">SDN体系关键特征</td><td rowspan="2">基于流的转发</td><td colspan="10">SDN控制的交换机分布在数据层面中,而分组的转发可以基于链路层、网络层、传输层协议数据单元中的首部字段值进行</td></tr><tr><td colspan="10">SDN的转发规则都精确规定在交换机的流表中,所有交换机中的流表项都是SDN控制器进行计算、管理和安装的</td></tr><tr><td>数据层面和控制层面分离</td><td colspan="10">SDN中,数据层面有相对简单但快速的交换机,在其流表中执行匹配+动作的原则,而控制层面则由若干服务器和相应的软件组成,这些服务器和软件决定并管理这些流表</td></tr><tr><td rowspan="2">位于数据层面交换机之外的网络控制功能</td><td colspan="10">SDN中的控制层面是用软件实现的,而且软件处于不同的机器上,并且还可能远离数据层面的交换机</td></tr><tr><td colspan="10">SDN控制层面包含两个构件,一个是SDN控制器,另一个由若干个网络控制应用程序组成</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td></td><td></td><td></td><td>可编程的网络</td><td>通过在控制层面的一些网络控制应用程序,使整个网络成为可编程的</td></tr><tr><td rowspan="9">网络层设备</td><td rowspan="9">软件定义网络SDN</td><td rowspan="2">SDN体系关键特征</td><td rowspan="2">可编程的网络</td><td>可编程指的是网络能够通过软件进行灵活的配置和控制,而不是依赖于硬件设备的固定功能</td></tr><tr><td>可编程性使得网络管理更加灵活和自动化,可以根据不同的需求动态调整网络行为</td></tr><tr><td rowspan="7">SDN控制器层次</td><td colspan="2">到网络控制应用程序层的接口网络范围的状态管理层通信层与数据后面中受控设备的通信OpenFlow......SNMP......北向API</td></tr><tr><td rowspan="3">通信层</td><td>完成SDN控制器与受控的网络设备之间的通信</td></tr><tr><td>使用OpenFlow、SNMP等协议</td></tr><tr><td>通信层与数据层的接口叫做南向API接口</td></tr><tr><td rowspan="2">网络范围的状态管理层</td><td>SDN控制层面若要做出任何最终的控制决定(比如在所有的交换机中配置流表实现负载均衡),就需要让控制器掌握全网的主机、链路、交换机,以及其他受SDN控制的设备</td></tr><tr><td>所有这些信息构成了由SDN维护的网络范围状态</td></tr><tr><td>到网络控制应用程序层的接口</td><td>SDN控制器与网络控制应用程序的交互需要通过北向API接口,这个API接口允许网络控制应用程序对状态管理层里面的网络状态和流表进行读写操作</td></tr></table>

## 5 传输层

<table><tr><td rowspan="3">传输层设计思路</td><td colspan="12">提供应用进程之间的逻辑通信</td><td></td></tr><tr><td colspan="12">当传输层采用TCP时,尽管下面的网络是不可靠的,但这种逻辑通信信道相当于一条全双工的可靠信道</td><td></td></tr><tr><td colspan="12">当传输层采用UDP时,这种逻辑信道仍然是一条不可靠信道</td><td></td></tr><tr><td rowspan="2">传输层的功能</td><td>复用</td><td colspan="11">发送方不同的应用进程都可以使用同一个传输层协议传送数据</td><td></td></tr><tr><td>分用</td><td colspan="11">接收方的传输层在剥去报文的首部后能够把这些数据正确交付到目的应用进程</td><td></td></tr><tr><td rowspan="15">端口</td><td rowspan="3">作用</td><td colspan="11">用端口号来标志不同的进程</td><td></td></tr><tr><td colspan="11">应用层把数据发送到恰当的端口,传输层读取数据并发到目的主机目的主机传输层收到数据,再把数据发送到适当端口,应用进程从该端口读取这些数据</td><td></td></tr><tr><td colspan="11">计算机中的进程想要互相通信,不仅必须知道对方的IP地址,还要知道对方的端口号</td><td></td></tr><tr><td rowspan="2">特点</td><td colspan="11">端口号只具有本地意义</td><td></td></tr><tr><td colspan="11">在互联网不同计算机中,相同的端口号是没有关联的</td><td></td></tr><tr><td rowspan="10">端口号</td><td rowspan="7">服务器端使用的端口号</td><td rowspan="4">熟知端口号</td><td colspan="9">0~1023</td><td></td></tr><tr><td>应用程序</td><td>FTP</td><td>TELNET</td><td>SMTP</td><td>DNS</td><td>TFTP</td><td>HTTP</td><td>SNMP</td><td>SNMP(trap)</td><td>HTTPS</td></tr><tr><td>熟知端口号</td><td>21</td><td>23</td><td>25</td><td>53</td><td>69</td><td>80</td><td>161</td><td>162</td><td>443</td></tr><tr><td colspan="10">指派给TCP/IP最重要的一些应用程序</td></tr><tr><td rowspan="3">登记端口号</td><td colspan="10">1024~49151</td></tr><tr><td colspan="10">为没有熟知端口号的应用程序使用</td></tr><tr><td colspan="10">必须在IANA按照规定手续登记,以防止重复</td></tr><tr><td rowspan="3">客户端使用的端口号</td><td colspan="11">49152~65535</td></tr><tr><td colspan="11">仅在客户进程运行时才动态选择</td></tr><tr><td colspan="11">通信结束后户端口号就被系统收回</td></tr><tr><td rowspan="3">套接字</td><td>定义</td><td colspan="12">套接字Socket=(IP地址:端口号)</td></tr><tr><td rowspan="2">作用</td><td colspan="12">唯一地标识网络中的一台主机和其上的一个进程</td></tr><tr><td colspan="12">在网络中采用发送方和接收方的套接字来识别端点</td></tr><tr><td rowspan="7">UDP用户数据报</td><td rowspan="7">特点</td><td colspan="12">用户数据报协议UDP只在IP的数据报服务之上增加了复用分用以及差错检测的功能</td></tr><tr><td colspan="12">UDP是无连接的,发送数据之前不需要建立连接</td></tr><tr><td colspan="12">UDP使用尽最大努力交付,不保证可靠交付</td></tr><tr><td colspan="12">UDP是面向报文的发送方的UDP对应用程序交下来的报文,不合并也不拆分,保留报文的边界,在添加首部后就向下交付IP层应用层给多长的报文,UDP就照样发送</td></tr><tr><td colspan="12">UDP没有拥塞控制,因此网络拥塞不会使源主机发送速率降低</td></tr><tr><td colspan="12">UDP支持一对一、一对多、多对一和多对多的交互通信</td></tr><tr><td colspan="12">UDP的首部开销小,只有8字节</td></tr><tr><td rowspan="15">UDP用户数据报</td><td rowspan="8">UDP的首部格式</td><td colspan="12"><img src="images/p07_7d2081413e2ea91bae6e742b34337edf9260d4eccd825b604fd966b128eea361.jpg"/></td></tr><tr><td>源端口</td><td colspan="11">源端口号,在需要对方回信时选用不需要时可用全0</td></tr><tr><td>目的端口</td><td colspan="11">目的端口号这在终点交付报文时必须使用,如果接收方发现目的端口号不正确,丢弃该报文,并返回“端口不可达”ICMP差错报文给发送方</td></tr><tr><td>长度</td><td colspan="11">UDP用户数据报的长度,其最小值是8(仅有首部)</td></tr><tr><td>校验和</td><td colspan="11">检测UDP用户数据报在传输中是否有错,有错就丢弃</td></tr><tr><td rowspan="3">伪首部</td><td colspan="11">不属于UDP数据报真正的首部,而只是在计算校验和时临时添加在UDP用户数据报前面</td></tr><tr><td colspan="11">伪首部既不向下传送也不向上递交,仅仅是为了计算校验和</td></tr><tr><td colspan="11">UDP同时检验首部和数据</td></tr><tr><td rowspan="7">UDP校验和</td><td colspan="12"><img src="images/p07_2cb4f49162b5e844dc0267c55544bd2bde9f91f4bff9e089bcc1c4ca0be0c361.jpg"/>按二进制反码运算求和将得出的结果求反码10010110 11101101 → 求和得出的结果01101001 00010010 → 检验和</td></tr><tr><td rowspan="4">发送方</td><td colspan="11">1.把全0放入校验和字段</td></tr><tr><td colspan="11">2.若UDP用户数据报的数据部分不是偶数个字节,则要填入一个全0字节(但此字节不发送)</td></tr><tr><td colspan="11">3.把伪首部以及UDP用户数据报看成一个个16位的字,按二进制反码计算出这些16位字的和</td></tr><tr><td colspan="11">4.将此和的二进制反码写入校验和字段后,发送这个UDP用户数据报</td></tr><tr><td rowspan="2">接收方</td><td colspan="11">把收到的UDP用户数据报连同伪首部以及可能的填充全0字节一起,按二进制反码求这些16位字的和</td></tr><tr><td colspan="11">当无差错时结果应为全1,否则就表明有差错,接收方丢弃这个UDP用户数据报</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="17">传输控制协议TCP</td><td rowspan="5">特点</td><td colspan="3">TCP是面向连接的传输层协议</td></tr><tr><td colspan="3">每一条TCP连接必须是点对点的,每一条TCP连接唯一地被通信两端的两个套接字所确定</td></tr><tr><td colspan="3">TCP提供可靠交付的服务,通过TCP连接传送的数据,无差错、不丢失、不重复,且按序到达</td></tr><tr><td colspan="3">TCP提供全双工通信,允许通信双方的应用进程在任何时候都能发送数据</td></tr><tr><td colspan="3">TCP面向字节流,TCP把应用程序交下来的数据仅仅看成是一连串的无结构的字节、流,TCP并不知道所传送的字节流的含义</td></tr><tr><td rowspan="12">TCP报文段的首部格式</td><td colspan="3">位0 8 16 24 31源端口 目的端口TCP首部 序号确认号数据偏移 保留 窗口窗口检验和 紧急指针选项(长度可变) 填充TCP首部 TCP报文段的数据部分IP首部 IP数据报的数据部分TCP虽然面向字节流,但TCP传送的数据单元是报文段</td></tr><tr><td>源端口/目的端口</td><td>各占2B</td><td>发送方的端口号/接收方的端口号</td></tr><tr><td rowspan="4">序号</td><td rowspan="4">4B</td><td>给每一个字节按顺序编号</td></tr><tr><td>序号范围是[0,232-1],共232个序号</td></tr><tr><td>序号增加到232-1后,下一个序号又回到0</td></tr><tr><td>首部中的序号字段指的是本报文段所发送的数据的第一个字节的序号</td></tr><tr><td rowspan="2">确认号</td><td rowspan="2">4B</td><td>期望收到对方下一个报文段的第一个数据字节的序号</td></tr><tr><td>若确认号=N,则表明到序号N-1为止的所有数据都已经正确收到</td></tr><tr><td>数据偏移</td><td>4位</td><td>指出TCP报文段的数据起始处距离TCP报文段的起始处有多远,实际上是指出TCP报文段的首部长度单位是4B,所以数据偏移的最大值是15*4B=60B,即TCP首部的最大长度,选项长度不能超过40B</td></tr><tr><td>保留</td><td>6位</td><td>保留为今后使用,目前置0</td></tr><tr><td rowspan="2">紧急URG</td><td rowspan="2">1位</td><td>URG=1时,紧急指针字段有效</td></tr><tr><td>它告诉系统此报文段中有紧急数据,应尽快传送,而不要按原来的排队顺序传送,于是发送方TCP就把紧急数据插入到本报文段数据的最前面,而在紧急数据后面的数据仍是普通数据,这时要和首部中的紧急指针字段配合使用</td></tr><tr><td rowspan="22">传输控制协议TCP</td><td rowspan="20">TCP报文段的首部格式</td><td rowspan="2">确认ACK</td><td rowspan="2">1位</td><td>ACK=1时,确认号字段有效</td></tr><tr><td>连接建立后所有传送的报文段都必须把ACK置1</td></tr><tr><td rowspan="2">推送PSH</td><td rowspan="2">1位</td><td>当两个应用进程进行交互式的通信时,有时一端的应用进程希望在键入一个命令后立刻收到对方的响应,这时发送方把PSH置1,并立即创建一个报文段发送出去</td></tr><tr><td>接收方TCP收到PSH=1的报文段,就尽快地交付接收应用进程,而不再等到整个缓存都填满了再向上交付</td></tr><tr><td rowspan="2">复位RST</td><td rowspan="2">1位</td><td>RST=1表明TCP连接中出现严重差错,必须释放连接,然后再重新建立运输连接</td></tr><tr><td>将RST置1还用来拒绝一个非法的报文段或拒绝打开一个连接</td></tr><tr><td rowspan="3">同步SYN</td><td rowspan="3">1位</td><td>在连接建立时用来同步序号</td></tr><tr><td>连接请求报文段中SYN=1而ACK=0</td></tr><tr><td>同意建立连接的响应的报文段中SYN=1和ACK=1</td></tr><tr><td rowspan="2">终止FIN</td><td rowspan="2">1位</td><td>用来释放一个连接</td></tr><tr><td>FIN=1表明此报文段的发送方的数据已发送完毕,并要求释放运输连接</td></tr><tr><td rowspan="3">窗口</td><td rowspan="3">2B</td><td>窗口值的是发送本报文段一方的接收窗口,相当于我(此时的发送方)跟你(此时的接受方)说:“从本报文段首部中的确认号算起,我(作为接收方)目前允许你(作为发送方)发送的数据量”</td></tr><tr><td>窗口值是 $[0,2^{16}-1]$ 之间的整数</td></tr><tr><td>窗口值作为接收方让发送方设置其发送窗口的依据,它明确指出了现在允许对方发送的数据量,总在动态变化着</td></tr><tr><td rowspan="2">检验和</td><td rowspan="2">2B</td><td>检验的范围包括数据和首部两个部分</td></tr><tr><td>TCP在计算检验和时也要在前面添加伪首部,占12字节,伪首部的格式和UDP一样,但应该把第四个字段中的17改成6表示TCP,接收方收到报文段后,仍要加上伪首部来计算检验和</td></tr><tr><td rowspan="2">紧急指针</td><td rowspan="2">2B</td><td>紧急指针仅在URG=1时才有意义</td></tr><tr><td>它指出本报文段中的紧急数据的字节数,即紧急数据末尾在报文段中的位置</td></tr><tr><td rowspan="2">选项</td><td rowspan="2">长度可变最长40B</td><td>仅为使整个TCP首部长度为4B的整数倍</td></tr><tr><td>起初只规定了最大报文长度MSS一种选项,MSS是每一个TCP报文段中的数据字段的最大长度</td></tr><tr><td rowspan="2">TCP的可靠传输</td><td rowspan="2">序号</td><td colspan="2">TCP连接传送的数据流按照字节编号,TCP头部中序号字段的值就填本报文段所发送的数据第一个字节的编号</td></tr><tr><td colspan="2">TCP通常将不按序到达的数据先临时存放在接收窗口中,等到字节流中所缺少的字节收到后,再按序交付上层的应用进程</td></tr><tr><td rowspan="17">传输控制协议TCP</td><td rowspan="5">TCP的可靠传输</td><td rowspan="2">确认</td><td colspan="2">TCP首部中的确认号是期望收到对方下一个报文段的数据的第一个字节的序号</td></tr><tr><td colspan="2">TCP使用累计确认,即不需要对每个序号确认,根据接收方发送的ack可以确定当前正确收到的最大序号字节</td></tr><tr><td rowspan="3">重传</td><td>超时</td><td>TCP每发出一个报文段就对其设置一个计时器,到时未收到确认则重传该报文段</td></tr><tr><td rowspan="2">冗余ACK</td><td>每当比期望序号大的失序报文段到达时,就发送一个冗余ACK</td></tr><tr><td>当发送方收到对同一个报文段的3个冗余ACK时,就可以认为跟在这个被确认报文段之后的报文段已经丢失,发送方进行快重传</td></tr><tr><td rowspan="5">TCP的流量控制</td><td>机制</td><td colspan="2">TCP利用滑动窗口机制实现流量控制</td></tr><tr><td rowspan="3">原理</td><td colspan="2">接收方根据自己接收缓存的大小调整接收窗口rwnd并告知发送方</td></tr><tr><td colspan="2">发送方根据对当前网络拥塞程度的估计而确定拥塞窗口cwnd</td></tr><tr><td colspan="2">发送方最终的发送窗口=min(rwnd,cwnd)</td></tr><tr><td>零窗口探测</td><td colspan="2">TCP发送方收到接收方的零窗口通知后启动持续计时器,超时后,向接收方发送零窗口探测报文</td></tr><tr><td rowspan="7">TCP的拥塞控制</td><td rowspan="2">定义</td><td colspan="2">拥塞控制就是防止过多的数据注入到网络中,这样可以使网络中的路由器或链路不至于过载</td></tr><tr><td colspan="2">TCP以字节数作为窗口大小的单位,但为了方便讨论,拥塞算法中都以报文段的个数作为窗口大小的单位</td></tr><tr><td rowspan="3">闭环控制</td><td colspan="2">监测网络系统以便检测到拥塞在何时、何处发生</td></tr><tr><td colspan="2">把拥塞发生的信息传送到可采取行动的地方</td></tr><tr><td colspan="2">调整网络系统的运行以解决出现的问题</td></tr><tr><td>开环控制</td><td colspan="2">在设计网络时事先将发生拥塞的有关因素考虑周到,力求网络在工作时不产生拥塞</td></tr><tr><td colspan="3">拥塞窗口 cwnd24 20 16 12 8 4 0 2 4 6 8 10 12 14 16 18 20 22 24 往返时延 RTT第12个RTT结束没有按时收到确认才确定超时,在第13个RTT开始时修改cwnd窗口为1并重新执行慢开始,所以题目所说的“发生超时”均是从cwnd=1开始计时,不要多算一个RTTI</td></tr></table>

![](images/p07_fc628cb3e180cb9217d1f0f1c01bd975fb08f9c88566716d9273fd3ad7fc2a81.jpg)

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="12">传输控制协议TCP</td><td rowspan="12">TCP的拥塞控制</td><td rowspan="3">慢开始</td><td colspan="2">在TCP刚连接好并开始发送TCP报文段时,先令拥塞窗口cwnd=1(1个最大报文段长度MSS)</td></tr><tr><td colspan="2">每收到一个对新报文段的确认后,将cwnd加1,即增加1个MSS</td></tr><tr><td colspan="2">cwnd增大到慢开始门限ssthresh后,改用拥塞避免算法</td></tr><tr><td>拥塞避免</td><td colspan="2">每经过一个RTT就把拥塞窗口cwnd加1,即增加一个MSS</td></tr><tr><td rowspan="2">发生拥塞时</td><td colspan="2">修改ssthresh为拥塞时cwnd的一半</td></tr><tr><td colspan="2">把cwnd设置成1,重新进行慢开始算法</td></tr><tr><td>快重传</td><td colspan="2">当发送方连续收到3个冗余AGK报文时,直接重传报文段,无须等待计时器倒计时</td></tr><tr><td>快恢复</td><td colspan="2">当发送方连续收到3个冗余ACK报文时,修改ssthresh为此时cwnd的一半,并将cwnd设置为ssthresh修改后的数值,开始执行拥塞避免</td></tr><tr><td colspan="3">seq=100不计入冗余<img src="images/p07_be58c09fe7d8acb42d35cb5d92eda38524a758187534db4ad5b6687dbaeee791.jpg"/></td></tr><tr><td rowspan="3">ssthresh = cwnd / 2cwnd = 1</td><td colspan="2">TCP连接建立慢开始拥有窗口cwnd = 1 3个重复的ACK按指数规律增大cwnd ≥ ssthresh</td></tr><tr><td colspan="2">ssthresh = cwnd / 2cwnd = ssthresh</td></tr><tr><td colspan="2">TCP连接释放拥塞避免拥有窗口cwnd 3个重复的ACK按线性规律增大</td></tr><tr><td rowspan="16">传输控制协议TCP</td><td rowspan="16">TCP的运输连接管理</td><td rowspan="11">建立连接</td><td colspan="2"><img src="images/p07_cbab56297a717cd098c75de5971cb0fc5076c1170236f9b6f56fe31ae506a3e0.jpg"/></td></tr><tr><td rowspan="3">第一步</td><td>客户机的TCP首先向服务器的TCP发送连接请求报文段</td></tr><tr><td>SYN=1, seq=x</td></tr><tr><td>SYN报文段不能携带数据,但要消耗掉一个序号</td></tr><tr><td rowspan="3">第二步</td><td>服务器的TCP收到连接请求报文段后,若同意建立连接,则向客户机发回确认,并为该TCP连接分配缓存和变量</td></tr><tr><td>SYN=1, ACK=1, seq=y, ack=x+1</td></tr><tr><td>确认报文段不能携带数据,但要消耗掉一个序号</td></tr><tr><td rowspan="3">第三步</td><td>当客户机收到该确认报文段后,还要向服务器给出确认,并为该TCP分配缓存和变量</td></tr><tr><td>ACK=1, seq=x+1, ack=y+1</td></tr><tr><td>该报文可以携带数据,不携带数据则不消耗序号</td></tr><tr><td>为什么不用两次握手</td><td>为了防止A已经失效的连接请求突然又传到B,被误认为是A再次发出的一个新的连接请求,如果B这时又再次向A发出确认报文,表示同意建立连接,就会产生错误</td></tr><tr><td rowspan="5">释放连接</td><td colspan="2"><img src="images/p07_efdbe69245d47464e136af5ff5cf24c81ac769469bd78258b61c0a943c0f5651.jpg"/></td></tr><tr><td rowspan="4">第一步</td><td>客户机发送连接释放报文段</td></tr><tr><td>FIN=1, seq=u</td></tr><tr><td>FIN报文段即使不携带数据也要消耗一个序号</td></tr><tr><td>TCP规定FIN可以携带数据,但一般情况不会携带</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="10">传输控制协议TCP</td><td rowspan="10">TCP的运输连接管理</td><td rowspan="10">释放连接</td><td rowspan="3">第二步</td><td>服务器收到连接释放报文段后即发出确认</td></tr><tr><td>此时从客户机到服务器方向的连接被释放,TCP处于半关闭状态,但服务器仍可发送数据</td></tr><tr><td>ACK=1, seq=v, ack=u+1</td></tr><tr><td rowspan="4">第三步</td><td>若服务器已经没有要向客户机发送的数据,就通知TCP释放连接</td></tr><tr><td>FIN=1, ACK=1, seq=w, ack=u+1</td></tr><tr><td>FIN报文段即使不携带数据也要消耗一个序号</td></tr><tr><td>TCP规定FIN可以携带数据,但一般情况不会携带</td></tr><tr><td rowspan="2">第四步</td><td>客户机收到连接释放报文后,必须发出确认,此时TCP连接还未释放,必须经过时间等待计时器设置的时间2MSL</td></tr><tr><td>ACK=1, seq=u+1, ack=w+1</td></tr><tr><td>为什么等待2MSL</td><td>为了保证A发送的最后一个ACK报文段能够到达B,防止已经关闭的连接上出现延迟的报文段,确保连接的可靠关闭</td></tr></table>

## 6 应用层

<table><tr><td rowspan="18">网络应用模型</td><td rowspan="12">客户/服务器模型</td><td rowspan="5">概述</td><td>一个总是打开的主机称为服务器,它为许多来自称为客户机的主机发来的请求提供服务</td></tr><tr><td>客户机之间不直接通信</td></tr><tr><td>客户程序必须知道服务器程序的地址</td></tr><tr><td>服务器上运行的软件专门用来提供某种服务的程序,同时处理多个远程/本地客户的要求,不需要知道客户程序的地址</td></tr><tr><td>可扩展性不佳,受到服务器硬件和网络带宽的限制,服务器支持的客户机数有限</td></tr><tr><td rowspan="3">工作流程</td><td>服务器处于接收请求的状态</td></tr><tr><td>客户机发出服务请求,并等待接受结果</td></tr><tr><td>服务器收到请求后,分析请求,进行必要的处理,得到结果并发送给客户机</td></tr><tr><td rowspan="4">常见应用</td><td>Web</td></tr><tr><td>文件传输协议FTP</td></tr><tr><td>远程登录</td></tr><tr><td>电子邮件</td></tr><tr><td rowspan="6">P2P模型</td><td rowspan="5">概述</td><td>整个网络的传输内容不再被保存在中心服务器上,每个结点都同时具有下载、上传的功能,其权利和义务都是大体对等的</td></tr><tr><td>没有固定的客户和服务器划分</td></tr><tr><td>多个客户机之间可以直接共享文档</td></tr><tr><td>减轻了服务器的计算压力,消除了对某个服务器的完全依赖,可以将任务分配到各个结点上,大大提高了系统效率和资源利用率</td></tr><tr><td>在获取服务的同时还要给其他结点提供服务,会占用较多内存,影响整机速度</td></tr><tr><td>常见应用</td><td>Bittorrent</td></tr><tr><td rowspan="5">域名系统DNS</td><td rowspan="4">概述</td><td colspan="2">把便于人们记忆的具有特定含义的域名转换为便于机器处理的IP地址</td></tr><tr><td colspan="2">采用客户/服务器模型</td></tr><tr><td colspan="2">基于UDP</td></tr><tr><td colspan="2">端口号53</td></tr><tr><td>域名结构</td><td colspan="2">mail.cctv.com三级域名,二级域名,顶级域名</td></tr><tr><td rowspan="14">域名系统DNS</td><td>域名结构</td><td colspan="2">顶级域名
二级域名
三级域名
四级域名
<img src="images/p07_052dbc8db25e5731e1dbf697470d43ca63380045e5a96b60ef15ca429db91b9b.jpg"/>
域名空间的树状结构</td></tr><tr><td rowspan="11">域名服务器</td><td rowspan="4">根域名服务器</td><td>最高层次的域名服务器</td></tr><tr><td>所有的根域名服务器都知道所有的顶级域名服务器的IP地址</td></tr><tr><td>根域名服务器用来管辖顶级域，通常它不直接把带查询的域名直接转换成IP地址，而是告诉本地域名服务器下一步应当找哪个顶级域名服务器进行查询</td></tr><tr><td>因特网上有13个根域名服务器</td></tr><tr><td rowspan="2">顶级域名服务器</td><td>负责管理在该顶级域名服务器注册的所有二级域名</td></tr><tr><td>收到DNS查询请求时，给出相应的回答，可能是最后的结果，也可能是下一步应当查找的域名服务器的IP地址</td></tr><tr><td rowspan="3">权限域名服务器</td><td>每台主机都必须在授权域名服务器处登记</td></tr><tr><td>类似于abc.xyz.com这样的域名可以设置两个权限域名服务器(xyz.com和abc.xyz.com)或单个权限域名服务器(abc.xyz.com)</td></tr><tr><td>权限域名服务器保存该区中的所有主机的域名到IP地址的映射，即它总能将其管辖的域名转换为对应的IP地址</td></tr><tr><td rowspan="2">本地域名服务器</td><td>当一台主机发送出DNS查询请求时，这个查询请求报文就发给该主机的本地域名服务器</td></tr><tr><td>为了提高DNS查询效率，并且减少DNS查询报文数量，本地域名服务器中会使用高速缓存来存一些最近查询过的域名的IP</td></tr><tr><td rowspan="2">域名解析过程</td><td colspan="2">客户端需要域名解析的时候，通过本机的DNS客户端构造DNS请求报文，以UDP数据报形式发往本地域名服务器</td></tr><tr><td colspan="2"><img src="images/p07_6c032caa48047e4daaf80902a9ad3372d25e357069310b70f908efa308a2ba9b.jpg"/> <img src="images/p07_9b9f30ecda9fc705e36a0b34e50621d03b1214080b9efeef39884546f916fd0c.jpg"/>主机向本地域名服务器的查询都采用递归查询</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="11">文件传输协议FTP</td><td rowspan="5">概述</td><td colspan="3">FTP提供交互式的访问,允许客户指明文件的类型和格式,并允许文件具有存取权限</td></tr><tr><td colspan="3">FTP屏蔽了各计算机系统的细节,适合于在异构网络中的任意计算机之间传送文件</td></tr><tr><td colspan="3">采用客户/服务器模型</td></tr><tr><td colspan="3">基于TCP</td></tr><tr><td colspan="3">端口号21</td></tr><tr><td rowspan="6">工作流程</td><td rowspan="3">控制连接(端口号21)</td><td colspan="2">服务器监听21号端口等待客户连接</td></tr><tr><td colspan="2">控制连接用来传输控制信息(连接请求、传送请求等),并且控制信息都用7位ASCII码传送</td></tr><tr><td colspan="2">控制连接在整个会话期间一直保持打开状态,在传输文件时还可以使用控制连接</td></tr><tr><td rowspan="3">数据连接(端口号20)</td><td colspan="2">数据连接用来连接客户端和服务器端的数据传送进程</td></tr><tr><td>主动模式PORT</td><td>客户端连接到服务器的21端口,读取数据时客户端随机开放一个端口并发送命令告知服务器,服务器收到PORT命令和端口号后通过20端口和客户端开放的端口连接,发送数据</td></tr><tr><td>被动模式PASV</td><td>客户端连接到服务器的21端口,要读取数据时发送PASV命令到服务器,服务器在本地随机开放一个端口并告知客户端,客户端再连接到服务器开放的端口进行数据传输</td></tr><tr><td rowspan="7">电子邮件</td><td rowspan="7">工作流程</td><td colspan="3">发件人用户代理发送邮件SMTP客户发送邮件SMTPTCP连接发送邮件SMTP服务器发送邮件SMTPTCP连接接收方邮件服务器接收人用户代理</td></tr><tr><td colspan="3">1.发信人调用用户代理来撰写和编辑要发送的邮件,用户代理用SMTP把邮件传送给发送端邮件服务器</td></tr><tr><td colspan="3">2.发送端邮件服务器将邮件放入邮件缓存队列中等待发送</td></tr><tr><td colspan="3">3.运行在发送端邮件服务器的SMTP客户进程发现邮件缓存中有待发送的邮件,就向运行在接收端邮件服务器的SMTP服务器进程发起建立TCP连接</td></tr><tr><td colspan="3">4.TCP连接建立后,SMTP客户进程就开始向远程SMTP服务器进程发送邮件,当所有邮件发送完后SMTP关闭所建立的TCP连接</td></tr><tr><td colspan="3">5.运行在接收端邮件服务器中的SMTP服务器进程收到邮件后,将邮件放入收信人的用户邮箱,等待收信人在方便时进行读取</td></tr><tr><td colspan="3">6.收信人打算收信时,调用用户代理,使用POP3或IMAP协议将自己的邮件从接收端邮件服务器的用户邮箱中取回</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="18">电子邮件</td><td rowspan="6">简单邮件传送协议SMTP</td><td rowspan="3">概述</td><td colspan="2">采用TCP连接,端口号25</td></tr><tr><td colspan="2">采用客户/服务器模型</td></tr><tr><td colspan="2">SMTP只能传送7位ASCII码文本邮件,非英语国家的语言无法传送,也无法传送可执行文件和其他二进制对象</td></tr><tr><td rowspan="3">工作流程</td><td>1.连接建立</td><td>发件人的邮件发送到发送方邮件服务器的邮件缓存中后,SMTP客户就每隔一定时间扫描一次自己的缓存,如果发现有邮件没发,就与接收方邮件服务器的SMTP服务器建立TCP连接,连接建立后,接收方SMTP服务器发出220 Service ready(服务就绪),然后SMTP客户向SMTP服务器发送HELO命令,附上发送方主机名,SMTP服务器若能接收邮件,回复250 OK,若不能则回答421 Service not Available(服务不可用)</td></tr><tr><td>2.邮件传送</td><td>邮件传送从MAIL命令开始,之后跟着发件人的地址如MAIL FROM:&lt;Beokay@gmail.com&gt;下面跟着一个或多个RCPT命令,取决于是否把同一个邮件发送给多个收件人如RCPT TO:&lt;Alex@gmail.com&gt;</td></tr><tr><td>3.连接释放</td><td>邮件发送完毕后,SMTP客户端发送QUIT命令,SMTP服务器返回的信息是221(服务关闭),表示SMTP同意释放TCP连接</td></tr><tr><td rowspan="5">邮件读取协议POP3</td><td rowspan="3">概述</td><td colspan="2">采用TCP连接,端口号110</td></tr><tr><td colspan="2">采用客户/服务器模型</td></tr><tr><td colspan="2">接收方的用户代理必须运行POP客户程序,接收方的邮件服务器上运行POP服务器程序</td></tr><tr><td rowspan="2">工作方式</td><td>下载并保留</td><td>用户从邮件服务器上读取邮件后,邮件依然保存在邮件服务器上,用户可再次从服务器上读取该邮件</td></tr><tr><td>下载并删除</td><td>邮件一旦被读取,就从邮件服务器上删除,用户不可再读取</td></tr><tr><td rowspan="5">电子邮件信息格式</td><td>To</td><td colspan="2">后面填入一个或者多个收件人的电子邮箱地址电子邮件地址格式为:收件人邮箱名@邮箱所在主机的域名</td></tr><tr><td>Subject</td><td colspan="2">邮件的主题,反映了邮件的主要内容</td></tr><tr><td>Cc</td><td colspan="2">留下一个复写副本,表示应给某人发送一个邮件副本</td></tr><tr><td>From,Date</td><td colspan="2">分别表示发件人的电子邮箱和发送日期,一般由邮件系统自动填入</td></tr><tr><td>Reply-To</td><td colspan="2">对方回信所用的地址,这个地址可以和发件人发信所用地址不同</td></tr><tr><td rowspan="2">MIME</td><td rowspan="2">概述</td><td colspan="2">SMTP只能传送7位ASCII码文本邮件,非英语国家的语言无法传送,也无法传送可执行文件和其他二进制对象,所以提出了MIME</td></tr><tr><td colspan="2">MIME就是在发送端发送的邮件中包含有非ASCII码数据时用MIME进行转换</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="3">电子邮件</td><td rowspan="3">MIME</td><td rowspan="3">内容</td><td colspan="2">包含5个新的邮件首部字段,包括MIME版本、内容描述、内容标识、传送编码和内容类型</td></tr><tr><td colspan="2">定义了许多邮件内容的格式,对多媒体电子邮件的表示方法进行了标准化</td></tr><tr><td colspan="2">定义了传送编码,可对任何内容格式进行转换,而不会被邮件系统改变</td></tr><tr><td rowspan="14">万维网</td><td rowspan="2">概述</td><td colspan="3">万维网WWW是一个分布式、联机式的信息存储空间,在这个空间中,事物称为资源,由URL标识,通过HTTP传送给使用者,后者通过单击链接来获取资源</td></tr><tr><td colspan="3">采用客户/服务器模型</td></tr><tr><td rowspan="3">组成</td><td>统一资源定位符URL</td><td colspan="2">负责标识万维网上的各种文档,使每个文档在整个万维网范围内具有唯一标识符URL</td></tr><tr><td>超文本传输协议HTTP</td><td colspan="2">一个应用层协议,使用TCP,是万维网客户程序和服务器程序之间交互遵守的协议</td></tr><tr><td>超文本标记语言HTML</td><td colspan="2">一种文档结构的标记语言,使用一些约定的标记对页面上的各种信息和格式进行描述</td></tr><tr><td rowspan="4">统一资源定位符URL</td><td rowspan="4">格式</td><td colspan="2">&lt;协议&gt;:/&lt;主机&gt;:&lt;端口&gt;/&lt;路径&gt;</td></tr><tr><td>协议</td><td>用什么协议来获取万维网文档,常用的有http、ftp等</td></tr><tr><td>主机</td><td>指出万维网文档在哪一台主机上,这里的主机指该主机在互联网上的域名</td></tr><tr><td colspan="2">端口和路径有时可省略</td></tr><tr><td rowspan="5">超文本传输协议HTTP</td><td rowspan="4">概述</td><td colspan="2">HTTP定义了浏览器(WWW客户进程)怎样向WWW服务器请求万维网文档,以及服务器怎样把文档传送给浏览器</td></tr><tr><td colspan="2">http是面向事务的应用层协议</td></tr><tr><td colspan="2">HTTP本身无连接,基于TCP连接</td></tr><tr><td colspan="2">HTTP无状态,不会记忆曾为某个用户服务多少次,所以每次访问时间相同</td></tr><tr><td>工作流程</td><td colspan="2">1.用户单击鼠标2.浏览器分析链接指向页面的URL3.浏览器向DNS请求解析URL中域名的IP地址4.DNS解析出服务器的IP地址5.浏览器与该服务器建立TCP连接(TCP的目的端口号80)6.浏览器发出HTTP请求。7.服务器通过HTTP响应把html文件发送给浏览器8.释放TCP连接。9.浏览器解释html文件,并将Web页显示给用户</td></tr><tr><td rowspan="10">万维网</td><td rowspan="10">超文本传输协议HTTP</td><td rowspan="6">HTTP/1.1</td><td colspan="2">建立TCP连接1个html 1MSS <img src="images/p07_da8a9ccf2dff6b1479a08901a4a37db0310283c4a89115849a152ee18f645da3.jpg"/> <img src="images/p07_d2132a9114acafb4cbf635aa015e6ceeabacff88910a78f533ad46b44fa3a8a4.jpg"/>TCP慢开始</td></tr><tr><td colspan="2">建立TCP连接1个html 1MSS <img src="images/p07_0197208c7547adef7d4b82a2e8b3a0ff1db31df32bff4c39e576b6ddf4b309c1.jpg"/> <img src="images/p07_d7a738228c6648f69cbba428d0e9f7badcdcef60dd26baecd64e863e9701988c.jpg"/>TCP慢开始</td></tr><tr><td colspan="2">大图片</td></tr><tr><td colspan="2"><img src="images/p07_c99b77aa238e0efb20700f17c2a9ef82642d3204e354fcc3ec14403546c0bc45.jpg"/> <img src="images/p07_0751290e566d8472ad2971a56d95f6a76e06d0b78a8ba9b291da5f67194d5ead.jpg"/>|HTTP/1.1 | HTTP/1.1 |小图片(即忽略图片大小)</td></tr><tr><td rowspan="2">概述</td><td>采用持续连接,即WWW服务器发送响应后仍然保持这条连接</td></tr><tr><td>持续连接分为流水线方式和非流水线方式</td></tr><tr><td rowspan="4">HTTP/1.0</td><td colspan="2">非持续连接1个html 1MSS 2个图片 <img src="images/p07_fe6c0f2e45240d85218c3a3e1b324d034c36fcee44dbe91d143223405d28c1c1.jpg"/>每个1M6S</td></tr><tr><td colspan="2">部分难题会考虑TCP拥塞控制,请注意审题</td></tr><tr><td rowspan="2">概述</td><td>采用非持续连接,即每次传完一个对象都要重新再建立TCP传资源</td></tr><tr><td>每请求一个文档就要有2RTT的开销,若一个网页上有很多引用对象(例如图片等),那么请个对象都需要花费2RTT的时间</td></tr><tr><td rowspan="19">万维网</td><td rowspan="19">超文本传输协议HTTP</td><td rowspan="8">HTTP报文结构</td><td colspan="2">请求报文           购应报文</td></tr><tr><td rowspan="2">开始行</td><td>三个字段以空格分隔</td></tr><tr><td>CR代表回车,LF代表换行</td></tr><tr><td rowspan="3">首部行</td><td>用来说明浏览器、服务器或报文主体的信息</td></tr><tr><td>每个首部行都有首部字段名和它的值,每一行的结束都有回车换行</td></tr><tr><td>整个首部行结束时,用空行和后面分开</td></tr><tr><td rowspan="2">实体主体</td><td>在请求报文中一般不用</td></tr><tr><td>在响应报文中可能没有</td></tr><tr><td rowspan="8">HTTP请求报文中的方法</td><td>GET</td><td>请求读取由URL标识的信息</td></tr><tr><td>HEAD</td><td>请求读取由URL标识的信息首部</td></tr><tr><td>POST</td><td>给服务器添加信息(如注释)</td></tr><tr><td>CONNECT</td><td>用于代理服务器</td></tr><tr><td>OPTION</td><td>请求一些选项的信息</td></tr><tr><td>PUT</td><td>在指明URL下存储一个文档</td></tr><tr><td>DELETE</td><td>删除指明的URL所标志的资源</td></tr><tr><td>TRACE</td><td>用来进行环回测试的请求报文</td></tr><tr><td rowspan="3">cookie</td><td colspan="2">HTTP服务器使用cookies+数据库的方式来跟踪用户的活动</td></tr><tr><td colspan="2">用户浏览某个使用Cookies的网站时,服务器会为用户产生一个唯一的Cookies识别码,在自己的后端数据库中创建一个项目记录用户信息,并在给用户的响应报文中告知用户”Set cookies:xxx”</td></tr><tr><td colspan="2">用户收到以后,会在它管理的Cookie文件中添加该服务器的主机名和Cookies识别码,下次访问时会取出识别码,在请求报文中报上自己的Cookies,服务器就能根据Cookies从数据库中查到该用户</td></tr><tr><td rowspan="5">动态主机配置协议DHCP</td><td rowspan="3">概述</td><td colspan="3">DHCP用于给主机动态地分配IP地址,它提供了即插即用的联网机制,这种机制允许一台计算机加入新的网络和获取IP地址而不用人工参与</td></tr><tr><td colspan="3">基于UDP</td></tr><tr><td colspan="3">采用客户/服务器模型</td></tr><tr><td rowspan="2">工作原理</td><td colspan="3">1.新主机入网,向本网络广播发送DHCP发现报文DHCP客户使用端口号68,DHCP服务器端口为67</td></tr><tr><td colspan="3">2.DHCP服务器收到后会广播DHCP提供报文包括给DHCP客户的IP地址</td></tr></table>

BOK408-计算机网络知识点速查手册

<table><tr><td rowspan="10">动态主机配置协议DHCP</td><td rowspan="10" colspan="2">工作原理</td><td colspan="8">3.DHCP客户收到DHCP提供报文,如果接受这个IP,广播DHCP请求报文</td><td></td></tr><tr><td colspan="8">4.DHCP服务器再广播DHCP确认报文,把IP地址分配给DHCP客户</td><td></td></tr><tr><td rowspan="2">DHCP发现</td><td colspan="2">源地址</td><td colspan="5">0.0.0.0</td><td></td></tr><tr><td colspan="2">目的地址</td><td colspan="5">255.255.255.255</td><td></td></tr><tr><td rowspan="2">DHCP提供</td><td colspan="2">源地址</td><td colspan="5">DHCP服务器地址</td><td></td></tr><tr><td colspan="2">目的地址</td><td colspan="5">255.255.255.255</td><td></td></tr><tr><td rowspan="2">DHCP请求</td><td colspan="2">源地址</td><td colspan="5">0.0.0.0</td><td></td></tr><tr><td colspan="2">目的地址</td><td colspan="5">255.255.255.255</td><td></td></tr><tr><td rowspan="2">DHCP确认</td><td colspan="2">源地址</td><td colspan="5">DHCP服务器地址</td><td></td></tr><tr><td colspan="2">目的地址</td><td colspan="5">255.255.255.255</td><td></td></tr><tr><td rowspan="3">常见应用层协议</td><td>应用程序</td><td colspan="2">FTP数据连接</td><td>FTP控制连接</td><td>TELNET</td><td>SMTP</td><td>DNS</td><td>TFTP</td><td>HTTP</td><td>POP3</td><td>SNMP</td></tr><tr><td>使用协议</td><td colspan="2">TCP</td><td>TCP</td><td>TCP</td><td>TCP</td><td>UDP</td><td>UDP</td><td>TCP</td><td>TCP</td><td>UDP</td></tr><tr><td>熟知端口号</td><td colspan="2">20</td><td>21</td><td>23</td><td>25</td><td>53</td><td>69</td><td>80</td><td>110</td><td>161</td></tr></table>

---

<!-- 分块 08: p507-606 -->

![](images/p08_edb0d3c3b3adcaa8969c34f80e8375e0d0dd22b4add817831b2e823c0324942e.jpg)

## 形如一组打包好的库函数这些函数的功能需要由OS内核来实现系统调用提供了用户程序和OS内核之间的接口应用程序通过系统调用来获得OS的服务

用户程序发起系统调用（系统调用本质就是中断）

系统调用用户态↓内核态

发生中断，必须陷入内核态由OS内核处理中断

发生异常，必须陷入内核态由OS内核处理中断

用户程序试图执行特权指令

内核态->用户态

设置程序状态字寄存器PSW中的CPU模式位，将其置1

下面是在x86\_64架构上，执行read()函数时，对应的汇编代码的一种典型示例：

## assembly

；函数参数

mov rdi, fd

mov rsi, buf

；文件描述符

mov rdx, nbytes

；缓冲区指针

；要读取的字节数

；系统调用号
mov rax, 0

; sys\_read的系统调用号是0

![](images/p08_a1b7e47c145f5d7b01054f290985545daead3fac7525e40033049c76ff02e9d8.jpg)

复制代码

；触发系统调用
syscall

1、用户代码中的 read() 只是一个库函数，并非真正的系统调用指令不会显式地出现在用户代码中，用户会以为是自己的 read() 引发了系统调用，而库函数 read() 偷偷地执行一个软中断或陷阱指令来发起真正的系统调用。

；返回值

mov [buffer], rax ; 将返回值（读取的字节数）存储或处理

## 这里是一个简化的例子，主要步骤包括：

1. 准备参数：read()函数的参数被放置在适当的寄存器中。对于Linux x86\_64，文件描述符fd放在rdi，指向数据缓冲区的指针buf放在rsi，字节数nbytes放在rdx。

2. 设置系统调用号：系统调用 read 的编号（在 Linux 中通常是 0）放在 rax 寄存器。

3. 执行系统调用：syscall指令触发系统调用，内核接管，执行实际的读操作。

4. 处理返回值：系统调用执行完毕后，返回值（通常是实际读取的字节数，或者错误代码）存放在rax寄存器。

2、执行软中断/陷阱指令，可以引发自陷异常，导致 CPU 从用户态陷入到内核态。

3、内核执行完服务程序后，通过sysret指令修改cpu中的模式位，使其回到用户态。

<table><tr><td>盘符</td><td>起始地址</td></tr><tr><td>c</td><td>789</td></tr><tr><td>d</td><td>1788</td></tr><tr><td>e</td><td>2981</td></tr></table>

![](images/p08_9435a2193abb5bb91b14b9bad1d2b69cdc749f9093879596068164dae9d79566.jpg)

本质就是由中断触发

## 虚拟机

虚拟机上的用户程序运行在用户态，这种用户态被称为虚拟化用户态，它基本上就是用户态

应用程序

客户机OS

应用程序

VMM

客户机OS

应用程序

主机OS
硬件资源客户机OS

2型虚拟机管理程序
(具有寄居架构的虚拟化技术)

应用程序

应用程序

应用程序

客户机OS

客户机OS

VMM

硬件资源

1型虚拟机管理程序
(具有裸金属架构的虚拟化技术)

1型VMM是唯一一个运行在内核态的OS

客户OS（虚拟机上的OS）以为自己运行在内核态，这种内核态叫虚拟化内核态，介于真正内核态和用户态之间

常用的VMware Workstation、Parallel desktop就是2型VMM

运行在两类虚拟机管理程序上的操作系统叫做客户操作系统。  
运行在底层硬件上的操作系统叫做宿主操作系统。

进程实体

代码段

相关数据

<table><tr><td colspan="3">PCB</td></tr><tr><td rowspan="2">进程标识符</td><td>外部标识符</td><td>为方便用户对进程的访问,为每个进程设置一个外部标识符,通常由字母和数字组成</td></tr><tr><td>内部标识符</td><td>为方便系统对进程的使用,在OS中又为进程设置了内部标识符,赋予每个进程唯一一个数字标识符,通常是一个进程序号</td></tr></table>

<table><tr><td rowspan="4">处理机状态</td><td colspan="2">通用寄存器</td></tr><tr><td colspan="2">PC</td></tr><tr><td colspan="2">PSW</td></tr><tr><td>堆栈指针寄存器SP</td><td>指向用户自己堆栈的指针和指向内核栈的指针</td></tr><tr><td rowspan="4">进程调度信息</td><td>进程状态</td><td>指明进程当前的状态(阻塞、就绪、运行),作为进程调度、对换的依据</td></tr><tr><td>进程优先级</td><td>描述进程使用处理机的优先级别(用一个整数表示),优先级高的优先获得处理机</td></tr><tr><td>进程调度所需的其他信息</td><td>部分进程调度算法需要知道进程已等待CPU时间总和、进程已执行时间总和等</td></tr><tr><td>事件</td><td>进程由执行状态转换为阻塞状态所等待发生的事件(阻塞的原因)</td></tr><tr><td rowspan="5">进程控制信息</td><td rowspan="2">程序和数据的地址</td><td>即程序和数据的内存或外存起始地址,便于该进程执行时能从PCB中快速找到程序和数据</td></tr><tr><td>页表的起始地址(最后放在寄存器一定是物理地址)</td></tr><tr><td>进程同步和通信机制</td><td>比如消息队列指针、信号量等,它们可能会全部或部分放在PCB中</td></tr><tr><td>资源清单</td><td>列出了该进程在运行期间所需的全部资源(除CPU外)</td></tr><tr><td>链接指针</td><td>给出本进程所在队列中的下一个进程的PCB起始地址</td></tr></table>

![](images/p08_cb834360a920eb6456a66ac12f33ce8be565554e7d14ff31bbd04ddde594a30e.jpg)

<table><tr><td>操作系统内核区</td></tr><tr><td>用户栈(运行时创建)</td></tr><tr><td></td></tr><tr><td>共享库的存储映射区</td></tr><tr><td></td></tr><tr><td>动态生成的堆(运行时由malloc创建)</td></tr><tr><td>读/写数据段(.data\.bss)</td></tr><tr><td>只读代码段(.init\.text\.rodata)</td></tr><tr><td>未使用区</td></tr></table>

用户进程的内存映像

<table><tr><td colspan="2">进程映像(建立在虚拟存储的基础上)</td></tr><tr><td rowspan="2">操作系统内核区</td><td>将操作系统内核映射到这个区域</td></tr><tr><td>区域内容对进程不可见</td></tr><tr><td rowspan="2">共享库的存储映射区</td><td>将共享库(如动态链接库DLL)映射到进程的虚拟空间部分,使多个进程能共享同一个物理内存副本的库,节省了内存资源</td></tr><tr><td>映射区域允许进程执行库中的代码,并访问库中的数据,就像这些代码和数据是进程自己的一部分一样</td></tr><tr><td rowspan="2">代码段</td><td>程序的二进制代码</td></tr><tr><td>代码段是只读的,可被多个进程共享</td></tr><tr><td>数据段</td><td>包括全局变量和静态变量</td></tr><tr><td>PCB</td><td>放在内核区</td></tr><tr><td>堆</td><td>用来存放动态分配的变量,通过调用malloc函数动态的向高地址分配空间</td></tr></table>

<table><tr><td>栈</td><td>用来实现函数调用,从用户空间的最大地址向低地址方向增长</td></tr><tr><td>如何理解?</td><td>为每个进程创建巨大的、私有的虚拟内存的假象,这种地址空间的抽象让每个程序好像拥有自己的内存,而实际上操作系统秘密地让多个地址空间复用物理内存</td></tr></table>

阻塞

IO请求

![](images/p08_1164215acfd20654e78676aa34120a9a334a037bb2c8a6103a0f2abd99805b67.jpg)

就绪态

资源充分，只差CPU

阻塞态

主动阻塞，等待输入，将CPU让出

执行态

通信进程之间有一块用于通信的共享空间

共享存储

以格式化的消息为单位，将通信的数据封装在消息中

消息传递

进程通信

“管道”指用于连接一个读进程和一个写进程以实现它们之间通信的一个共享文件，也叫pipe文件

管道不可以同时读写

管道通信

管道同一时刻只能有一个方向的传输

管道满时写进程被阻塞，管道空时读进程被阻塞每个线程类似于独立的进程，只有一点区别：它们共享进程的地址空间，从而能够访问相同的数据

线程只是作为独立调度和分派的单位，但是它们没有独立的地址空间，也没有掌握资源，完全依附于进程

基本概念

每个线程都有自己独立的栈和栈指针，并且线程之间没有做保护措施，每个线程的堆栈可以被其他线程读写甚至清除，由一个线程打开的文件也可以被其他线程读写

OS内核

处理机

线程调度代码

线程1

线程2

线程3

进程1

用户空间线程库用户空间内核空间

![](images/p08_10f516bf10c4c3e276638527037ccba87438d16834c2436799e6d7ed75e58bc8.jpg)

把整个线程实现部分放在用户空间中，内核看到的就是一个单线程进程

1. 线程切换在用户空间实现，无需模式切换

## ULT

2. 每个进程可以选择自己专用的调度算法，对自己内部的线程进行调度和管理

3. ULT的实现与OS无关，因为ULT管理的代码会显式地出现在用户程序中，因此ULT甚至可以在不支持线程机制的OS平台上实现

1. 内核只识别到一个进程，因此调度的对象是整个用户进程，每次只能给整个进程分配CPU，进程中只有一个线程能执行，无法发挥多处理器系统优势

2. 进程中的某个线程发起IO系统调用，会导致进程中的所有线程全部被阻塞

1. 内核可识别到内核级线程，因此调度的对象是内核级线程，在多处理机系统中，每次可以给不同的内核级线程分配CPU，提高并行度

KST

2. 如果用户进程中的一个线程被阻塞，内核可以调度该进程内的其他线程上处理机，或者调度其他进程的线程

1. 每次线程切换都需要CPU变态，开销较大  
2. TCB存放在内核空间中，内存占用较大

进程调度是CPU在内核态下完成的

原理

进程调度基于中断机制

进程调度

正在执行进程执行完毕或无法继续执行

![](images/p08_fc01910da7a8474c012e0a07818b979cfc994a8d0fea520d343ad17ca3d24d5d.jpg)

非抢占调度方式

方式

正在执行的进程因提出IO请求而暂停执行

抢占调度方式

进程通信或同步过程中执行了某种原语操作(如block原语)

优先级高可抢占处理机

短进程优先原则

时间片原则，各进程按时间片运行，正在执行的进程的一个时间片用完后，停止该进程执行并重处理机调度目标

![](images/p08_51eeb48703ec8f2b4c39cb4422a20f9009c631987f19e733f95e3b0bdc01ad62.jpg)

为了比较调度算法的性能，设计了以下几种评价标准

$$
\mathrm{CPU利用率} = \frac {\mathrm{CPU有效工作时间}}{\mathrm{CPU有效工作时间} + \mathrm{CPU空闲等待时间}}
$$

系统吞吐量：单位时间内CPU完成作业的数量

周转时间=作业完成时间-作业提交时间

$$
\text { 平均周转时间 } = \frac {\text { 作业周转时间之和 }}{\text { 作业数量 }}
$$

$$
\text {带权周转时间} = \frac {\text {作业周转时间}}{\text {作业实际运行时间}} \quad \text {平均带权周转时间} = \frac {\text {带权周转时间之和}}{\text {作业数量}}
$$

等待时间：进程等待CPU时间之和

响应时间：从用户提交请求到系统首次产生响应所用时间

<table><tr><td colspan="2">调度算法</td></tr><tr><td rowspan="4">先来先服务FCFS</td><td>按照作业/进程到达的先后次序进行调度</td></tr><tr><td>只能是非抢占式</td></tr><tr><td>对长作业有利,对短作业不利</td></tr><tr><td>有利于CPU繁忙型作业/进程,不利于IO繁忙型作业/进程</td></tr><tr><td rowspan="5">短作业优先SJF(未说明就是非抢占式)</td><td>作业/进程越短,优先级越高,越先被调度</td></tr><tr><td>如果是抢占式SJF,作业/进程的剩余时间越短,优先级越高,越先被调度</td></tr><tr><td>平均等待时间和平均周转时间最优</td></tr><tr><td>对短作业有利,对长作业不利,甚至导致长作业饥饿</td></tr><tr><td>默认在估计运行时间相等时按照先后顺序服务</td></tr><tr><td rowspan="3">高响应比优先</td><td>响应比=(等待时间+要求服务时间)/要求服务时间</td></tr><tr><td>每次调度时选择响应比最高的作业投入运行</td></tr><tr><td>克服了长作业饥饿问题</td></tr><tr><td>优先级调度</td><td>按优先级调度</td></tr><tr><td>时间片轮转</td><td>所有就绪进程排成就绪队列,OS每隔一段时间就产生一次时钟中断,调度进程,将CPU分配给就绪队列队首进程,令其执行一个时间片</td></tr><tr><td>多级队列调度</td><td>设置多个队列,将不同类型的进程分配到不同的就绪队列,每个队列实行不同的调度算法</td></tr></table>

![](images/p08_797e8585fc5bfa4b433f35f771f53d3073467875eba043aa7b52c3be70aa7669.jpg)

多级反馈队列调度

结合了时间片调度和优先级调度算法，设置多个就绪队列，为每个队列赋予不同优先级

赋予各个队列的进程运行时间片不同，优先级越高的队列里进程的时间片越小

每个队列采用FCFS算法

仅当1～i-1级队列为空，才调度i级若CPU正在执行第i级队列中的某个进程时，有新进程进入优先级更高的队列，立即将正在执行的进程放回本级队列队尾，将CPU分配给新到的进程

```txt
同步机制准则
空闲让进
无进程处于临界区时，表明临界资源空闲，应允许一个请求进入临界区的进程立即进入自己的临界区，有效利用资源

忙则等待
已有进程进入临界区时，表明临界资源正在被访问，因而其他试图进入临界区的进程必须等待，以保证对临界资源的互斥访问

有限等待
对要求访问临界资源的进程，应保证在有限时间内能进入自己的临界区，避免陷入“死等”状态

让权等待
进程不能进入自己的临界区时，应立即释放处理机，以免进程陷入“忙等”状态

//进程P0
while(turn!=0); //进入区
critical section; //临界区
turn = 1; //退出区
remainder section; //剩余区
//进程P1
while(turn!=1); //进入区
critical section; //临界区
turn = 0; //退出区
remainder section; //剩余区

单标志法
两个进程交替进入临界区
实现简单，但可能违背空闲让进

//进程P0
while(flag[1]); //进入区
flag[0]=true; //进入区
critical section; //临界区
flag[0]=false; //退出区
remainder section; //剩余区
//进程P1
while(flag[0]); //进入区
flag[1]=true; //进入区
critical section; //临界区
flag[1]=false; //退出区
remainder section; //剩余区

双标志先检查
每个进程访问临界区前，先检查临界区是否被访问，空闲才能进入
两个进程可能同时进入临界区，违背忙则等待
```

```lisp
//进程P0
flag[0]=true; //进入区
while(flag[1]); //进入区
critical section; //临界区
flag[0]=false; //退出区
remainder section; //剩余区
//进程P1
flag[1]=true; //进入区
while(flag[0]); //进入区
critical section; //临界区
flag[1]=false; //退出区
remainder section; //剩余区
双标志后检查
先设置标志表示自己想要访问临界区，再检查对方标志，如果对方也想进入则等待，否则进入
双方互相谦让，导致饥饿
//进程P0
flag[0]=true;
turn=1;
while(flag[1]&&turn==1);
critical section;
flag[0]=false;
remainder section;
//进程P1
flag[1]=true;
turn=0;
while(flag[0]&&turn==0);
critical section;
flag[1]=false;
remainder section;
peterson
解决了饥饿问题
//test and set
boolean TS(boolean *lock){
boolean old;
old = *lock;
*lock = TRUE;
return old;
}
do{
... 
while TS(&lock); /*do skip*/
critical section;
lock = FALSE;
remainder section;
}while(TRUE);

Test-and-Set指令
TS可以看作一个执行过程不可分割的函数过程（原语）
使用TS管理临界区，要为每个临界资源设置一个lock
初值为FALSE，表示临界资源空闲，
进程进入临界区之前，先用TS测试lock，如果是FALSE，
则可以进入，并将TRUE值赋给lock，关闭临界资源
```

互斥锁每次只有一个进程进入管程  
```lisp
//swap
void swap(boolean *a, boolean *b){
    boolean temp;
    temp = *a;
    *a = *b;
    *b = temp;
}
```

```txt
do{
    key = TRUE;
    do{
    swap(&lock, &key);
    }while(key != FALSE);
    临界区操作；
    lock = FALSE;
    ...
    }while(TRUE);
```

## Swap指令

```txt
为每个临界资源设置一个全局布尔变量lock，初值FALSE利用上面的硬件指令完成进程互斥但是这种方法也会造成访问进程不断进行测试，处于“忙等”状态，不符合“让权等待”原则
```

有进程在临界区执行期间，计算机系统关中断，从而不会引发调度，也就不会有进程或线程切换

## 关中断

管程的名称 卫生间的科学高效使用管程

局部于管程内部的共享数据结构说明 马桶脏了或者正在被使用这两个布尔型

管程

对该数据结构进行操作的一组过程（或函数）比如useToilet()和cleanToilet()

对局部于管程内部的共享数据设置初始值的语句 is Occupied = false
is Dirty = false

![](images/p08_1217db15c00aa58522de4809f7a67fc7849eeb305a8d57051fd1b74e4c2d845b.jpg)  
条件变量

被阻塞的进程会排成队列每次只允许一个进程在管程内执行某个内部过程。

![](images/p08_c839c6ea0c4f09d7d10001010e5a7358b3af99e8f24761877f30e9e2615acc60.jpg)

# 一组进程中的每一个进程都在等待仅由该组进程中的其他进程才能引发的事件

死锁定义

饥饿：当等待时间(等CPU、等IO资源...)给进程的推进带来明显影响时，称发生了饥饿，饥饿不代表系统已经死锁，但至少有一进程执行被无限推迟

<table><tr><td colspan="2">死锁产生的必要条件</td></tr><tr><td>互斥条件</td><td>一段时间内,进程分配到的资源只能被自己占用,如果有其他进程此时请求该资源,则请求进程只能等待</td></tr><tr><td>请求和保持条件</td><td>进程已经保持了至少一个资源,但又提出了新的资源请求,而该资源已被其他进程占有,此时请求进程被阻塞,但是对已有资源保持不放</td></tr><tr><td>不可抢占条件</td><td>进程已获得的资源在未使用完之前不能被抢占,只能在进程使用完时由自己释放</td></tr><tr><td>循环等待条件</td><td>发生死锁时必然存在一个进程——资源的循环链,P1等P2资源,P2等P3......</td></tr></table>

<table><tr><td colspan="2">死锁的处理策略</td></tr><tr><td rowspan="2">死锁预防</td><td>通过设置某些限制条件,去破坏产生死锁四个必要条件中的一个或几个来预防产生死锁</td></tr><tr><td>破坏不剥夺</td></tr></table>

<table><tr><td rowspan="2">避免死锁</td><td rowspan="2">银行家算法</td><td>安全状态</td><td>如果系统能按某种进程推进顺序为每个进程分配其所需资源,满足每个进程对资源的最大需求,使每个进程都可顺利地完成,这样的进程推进顺序(P1,P2...Pn)称为安全序列</td></tr><tr><td>不安全状态</td><td>如果找不到安全序列,那系统此时是不安全状态,进入不安全状态就可能发生死锁(也有可能不发生),若系统处于安全状态,系统便不会进入死锁状态</td></tr></table>

2.【2011】某时刻进程的资源使用情况如下表所示：

<table><tr><td rowspan="2">进程</td><td colspan="3">已分配资源</td><td colspan="3">尚需分配</td><td colspan="3">可用资源</td></tr><tr><td> $R_1$ </td><td> $R_2$ </td><td> $R_3$ </td><td> $R_1$ </td><td> $R_2$ </td><td> $R_3$ </td><td> $R_1$ </td><td> $R_2$ </td><td> $R_3$ </td></tr><tr><td> $P_1$ </td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td rowspan="4" colspan="3">0, 2, 1</td></tr><tr><td> $P_2$ </td><td>1</td><td>2</td><td>0</td><td>1</td><td>3</td><td>2</td></tr><tr><td> $P_3$ </td><td>0</td><td>1</td><td>1</td><td>1</td><td>3</td><td>1</td></tr><tr><td> $P_4$ </td><td>0</td><td>0</td><td>1</td><td>2</td><td>0</td><td>0</td></tr></table>

此时的安全序列是()。
A. $P_{1}, P_{2}, P_{3}, P_{4}$ B. $P_{1}, P_{3}, P_{2}, P_{4}$ C. $P_{1}, P_{4}, P_{3}, P_{2}$ D. 不存在

<table><tr><td rowspan="2">检测死锁</td><td rowspan="2">资源分配图</td><td>进程画圆圈，资源画方框里的圆圈</td></tr><tr><td>若能把图中所有的边都消除，则称该图是可完全简化的，如果该图是不可完全简化的，则此时处于死锁状态</td></tr><tr><td rowspan="3">解除死锁</td><td colspan="2">资源剥夺法</td></tr><tr><td colspan="2">撤销进程法</td></tr><tr><td colspan="2">进程回退法</td></tr></table>

```javascript
semaphore mutex=1;
semaphore empty=n;
semaphore full=0; // 初始缓冲区为空
```

---互斥关系---

P(互斥信号量); P(互斥信号量);

先A后B
---同步关系---

```txt
producer(){
    while(1){
    生产;
    P(empty);
    P(mutex);
    放入缓冲区;
    V(mutex);
    V(full);
    }
}
consumer(){
    while(1){
    P(full);
    P(mutex);
    从缓冲区取产品;
    V(mutex);
    V(empty);
    消费;
    }
}
```

互斥关系  
缓冲区必须互斥访问  
mutex=1

同步关系  
先生产，再消费  
empty=n  
full=0

semaphore mutex=1; //用来实现互斥访问count

semaphore rw=1; //实现写者和其他人的互斥

int count=0; //记录一下当前读者数量，不为0就不准写者进

```txt
writer(){
    while(1){
    P(rw);
    writing;
    V(rw);
    }
}
reader(){
    while(1){
    P(mutex);
    if(count == 0){
    P(rw);
    }
    count++;
    V(mutex);
    reading;
    P(mutex);
    count--
    if(count == 0){
    V(rw);
    }
    V(mutex);
    }
}
细心的
如果一
到0，写
法执行
```

semaphore mutex=1; //用来实现互斥访问count
semaphore rw=1; //实现写者和其他人的互斥
int count=0; //记录一下当前读者数量，不为0就不准写者进
semaphore w=1; //实现写者公平排队

<table><tr><td colspan="4">读者-写者</td></tr><tr><td rowspan="4">规定</td><td colspan="3">允许多个读者可以同时对文件进行读操作</td></tr><tr><td colspan="3">只允许一个写者往文件中写信息</td></tr><tr><td colspan="3">任意一个写者在完成写操作之前不允许其他读者或写者工作</td></tr><tr><td colspan="3">写者执行写操作前，应让已有读者和写者全部退出</td></tr><tr><td rowspan="4">互斥关系</td><td>写者和读者写者都互斥</td><td colspan="2">rw=1</td></tr><tr><td rowspan="2">读者之间不互斥，但读者走完了才能让写者进入，所以需要计数器count来记录读者数量</td><td>count不必是信号量，因为不需要排队，也不限制读者上限</td><td>count=0</td></tr><tr><td>对count的访问必须互斥，否则可能有多个读者同时修改count，造成结果错误</td><td>mutex=1</td></tr><tr><td>相对写优先</td><td colspan="2">w=1</td></tr></table>

<table><tr><td>writer(){while(1){P(w);P(rw);writing;V(rw);V(w);}</td><td>reader(){while(1){P(w);P(mutex);if(count == 0){P(rw);}count++;V(mutex);V(w);reading;P(mutex);count--if(count == 0){V(rw);}V(mutex);}</td></tr></table>

```txt
semaphore count=4;//限制只有n-1个哲学家就餐
semaphore chopsticks[5]={1,1,1,1,1};
philosopher () {//第i个哲学家
    while(1){
    P(count);//来的慢的哲学家暂时吃不到饭
    P(chopsticks[i]);//先拿左边筷子
    p(chopsticks[(i+1)%5]);//再拿右边筷子
    eat
    V(chopsticks[i]);//放下左边筷子
    V(chopsticks[(i+1)%5]);//放下右边筷子
    V(count);//就餐结束
    }
}
```

```txt
semaphore chopsticks[5] = {1, 1, 1, 1, 1}; // 初始化五根筷子
semaphore mutex = 1; // 筷子同时可用时才会拿
Pi() {
    while (1) {
    P(mutex); // 取筷子之前P互斥信号量，取不到筷子后面人也别取了
    P(chopstick[i]); // 取左筷子
    P(chopstick[(i+1)%5]); // 取右筷子
    V(mutex); // 释放互斥信号量
    eat;
    V(chopstick[i]); // 释放左筷子
    V(chopstick[(i+1)%5]); // 释放右筷子
    think;
    }
```

```txt
semaphore chopsticks[5] = {1, 1, 1, 1, 1};
philosopher () { // 第i个哲学家
while(1){
    if(i%2==0){
    P(chopsticks[(i+1)%5]); // 偶数位的哲学家拿右边的筷子
    P(chopsticks[i]);
    eat
    V(chopsticks[i]);
    V(chopsticks[(i+1)%5]);
}
if(i%2==1){
P(chopsticks[i]); // 奇数位的哲学家拿左边的筷子
P(chopsticks[(i+1)%5]);
eat
V(chopsticks[i]);
V(chopsticks[(i+1)%5]); } }
```

至多只允许有4位哲学家同时去拿左边的筷子，最终能保证至少有一位哲学家能够进餐，并且能释放出他用过的两根筷子，从而使更多的哲学家能够进餐

仅当哲学家的左、右两只筷子均可用时，才允许他拿起筷子进餐

奇数号哲学家先拿左筷子，然后拿右筷子
偶数号哲学家相反
这样最后总会有一位哲学家能获得两只筷子而进餐装入和链接

<table><tr><td colspan="2">装入</td></tr><tr><td rowspan="3">绝对装入</td><td>事先知道程序将驻留在内存的什么位置</td></tr><tr><td>程序中的虚拟地址和实际物理地址完全相同</td></tr><tr><td>只适用于单道程序环境</td></tr><tr><td rowspan="4">可重定位装入(静态地址重定位)</td><td>根据内存当前的情况,将装入模块装入到内存的适当位置</td></tr><tr><td>装入时对地址进行重定位,即完成虚拟地址到物理地址的映射</td></tr><tr><td>地址变换在装入时一次性完成,以后不再改变,因此程序运行时不能在内存中移动位置,也就是说静态重定位就是给没有对换功能的存储系统准备的</td></tr><tr><td>没有对换功能的内存管理方式采用静态重定位</td></tr><tr><td rowspan="4">动态运行时装入(动态地址重定位)</td><td>在程序执行过程中进行地址变换,每次访问存储单元时才将虚拟地址转换为物理地址</td></tr><tr><td>为了使地址转换不影响指令的执行速度,需要重定位寄存器的支持</td></tr><tr><td>程序在内存中不必是连续的,一个程序可分为若干个目标模块,分别装入不相邻的存储区域</td></tr><tr><td>请求分页、动态分区分配(紧凑技术)采用动态重定位</td></tr></table>

链接（linking）是将各种代码和数据片段收集并组合成为一个单一文件的过程，这个文件可被加载（复制）到内存并执行。链接可以执行于编译时（compile time），也就是在源代码被翻译成机器代码时；也可以执行于加载时（load time），也就是在程序被加载器（loader）加载到内存并执行时；甚至执行于运行时（runtime），也就是由应用程序来执行。在早期的计算机系统中，链接是手动执行的。在现代系统中，链接是由叫做链接器（linker）的程序自动执行的。

库的情景。然而，应用程序还可能在它运行时要求动态链接器加载和链接某个共享库，而无需在编译时将那些库链接到应用中。

## 2. 装入时动态链接(Load-time Dynamic Linking)

这是指将用户源程序编译后所得到的一组目标模块，在装入内存时，采用边装入边链接的链接方式。即在装入一个目标模块时，若发生一个外部模块调用事件，将引起装入程序去找出相应的外部目标模块，并将它装入内存，还要按照图 4-4 所示的方式修改目标模块中的相对地址。装入时动态链接方式有以下优点：

<table><tr><td colspan="3">链接</td></tr><tr><td>静态链接</td><td colspan="2">在程序运行之前,先将各目标模块及它们所需的库函数,链接成一个完整的装入模块,以后不再拆开</td></tr><tr><td>装入时动态链接</td><td>将用户源程序编译后所得到的一组目标模块,在装入内存时,采用边装入边链接的链接方式</td><td>到底是全部调入还是根据调用情况调入?压根不是重点啊,别纠结了😊</td></tr><tr><td>运行时动态链接</td><td colspan="2">在程序执行中根据需要动态地将库函数加载到内存中和目标模块进行链接</td></tr></table>

单道程序环境

内存分为系统区和用户区

单一连续分配

用户区被一道用户程序独占

把整个用户空间分成几个固定大小区域，每个分区只装一个作业

固定分区分配

<table><tr><td>分区号</td><td>大小/KB</td><td>起始地址/KB</td><td>状态</td></tr><tr><td>1</td><td>1</td><td>20</td><td>已分配</td></tr><tr><td>2</td><td>4</td><td>21</td><td>已分配</td></tr><tr><td>3</td><td>32</td><td>25</td><td>已分配</td></tr></table>

分区使用表，按分区大小排队，各表项包括对应分区的起始地址、大小、状态

<table><tr><td>分区号</td><td>分区大小(KB)</td><td>分区始址</td><td>状态</td></tr><tr><td>1</td><td>50</td><td>85</td><td>空闲</td></tr><tr><td>2</td><td>32</td><td>155</td><td>空闲</td></tr><tr><td>3</td><td>70</td><td>275</td><td>空闲</td></tr><tr><td>4</td><td>60</td><td>532</td><td>空闲</td></tr><tr><td>5</td><td>...</td><td>...</td><td>...</td></tr></table>

空闲分区表

<table><tr><td rowspan="5">分配算法</td><td colspan="2">空闲分区按照地址递增次序排列,每次分配内存,顺序查找第一个能满足大小的空闲分区,分配给作业</td></tr><tr><td>邻近适应(循环首次适应算法)</td><td>相比于首次适应,改为分配内存时从上次查找结束的位置开始继续查找</td></tr><tr><td>最佳适应</td><td>空闲分区按照容量递增排列,每次分配内存的时候找到最小的且能满足大小的空闲分区</td></tr><tr><td>最坏适应</td><td>空闲分区按照容量递减的次序排列,每次分配内存的时候找最大的空闲分区分配</td></tr><tr><td>伙伴系统</td><td>伙伴系统规定:所有分区均为2的k次幂,k是正整数。所有相同大小的空闲分区,为他们单独设立一个空闲分区双向链表需要给进程分配大小为n的空间时,先计算2i-1</td></tr><tr><td rowspan="2">紧凑技术</td><td colspan="2">为了整合外部碎片,动态分区分配必须配合紧凑技术</td></tr><tr><td colspan="2">需要动态重定位寄存器的支持</td></tr><tr><td rowspan="2">分区的分配和回收</td><td>分配</td><td>根据系统的分配算法,找到空闲分区表中对应的分区,如果进程需要空间&lt;空闲分区空间,则把空闲分区分割后,多余的空闲空间留在空闲分区表中,根据需求排序,其余的分配给发出申请的进程</td></tr><tr><td>回收</td><td>进程运行完毕释放内存时,系统根据回收区的首址,从空闲表中找到对应插入点,根据情况选择是否与其他空闲分区合并</td></tr></table>

![](images/p08_36570669148c24b8eb4d0f92b0379b150fd42d81ef6a1dead79ff436ebc719a2.jpg)

<table><tr><td>段号</td><td>段长</td><td>基址</td></tr><tr><td>0</td><td>A</td><td>40K</td></tr><tr><td>1</td><td>B</td><td>60K</td></tr><tr><td>2</td><td>C</td><td>120K</td></tr><tr><td>3</td><td>D</td><td>50K</td></tr><tr><td>4</td><td>E</td><td>299K</td></tr></table>

![](images/p08_8c4ee3c6e1325d111ffbbe84d17ac6c79966752f591d5ec6d3944ef9b50b5930.jpg)

<table><tr><td colspan="3">段页式</td></tr><tr><td colspan="3">先把用户程序分成段,再把每个段分成页,并为每个段赋予一个段名,主存则划分页框</td></tr><tr><td colspan="3">地址结构</td></tr><tr><td rowspan="2">我怎么知道哪个段调入到哪个页框去了?</td><td colspan="2">每个进程建立一张段表,每个段对应一个段表项,段表项至少包括段号、页表长度、页表始址</td></tr><tr><td colspan="2">每个段有一张页表,每个页表项至少包括页号和页框号</td></tr></table>

<table><tr><td colspan="2">页、页框、页表、页表项</td></tr><tr><td>页与页框</td><td>页=页框</td></tr><tr><td rowspan="2">页与页表项</td><td>页表项保存的是页号到页框号的映射</td></tr><tr><td>一个进程有多少页,页表里就有多少个页表项</td></tr><tr><td>页表与页表项</td><td>页表由页表项组成</td></tr><tr><td rowspan="2">页表与页框</td><td>页表放在主存内核区,因为主存被划分为页框,因此页表就在页框里</td></tr><tr><td>普通页表可以占多个页框多级页表的每个页表最多只能占一个页框</td></tr><tr><td colspan="2">多级页表</td></tr><tr><td>构造</td><td>将页表(二级页表)分页,离散的存放在内存里,再来一张表(一级页表、顶级页表、页目录)记录它们的位置</td></tr><tr><td rowspan="2">特点</td><td>多级页表的每个页表最多都只能占一个页框</td></tr><tr><td>顶级页表的页表项个数=二级页表的个数</td></tr></table>

<table><tr><td>页目录号</td><td>页号</td><td>页内偏移</td></tr></table>

页目录号+页号就是划分多级页表前的虚页号

<table><tr><td rowspan="5">地址结构</td><td>根据页目录号字段确定顶级页表中的表项这个表项存放了二级页表所在页框号</td></tr><tr><td>根据页号字段确定二级页表中的表项这个表项存放了要找的页所在的页框号</td></tr><tr><td>将页框号拼上页内偏移字段即可得到物理地址</td></tr><tr><td>页目录号有n位,则页目录有2^n个表项</td></tr><tr><td>页号有n位,则每张二级页表有2^n个表项</td></tr></table>

<table><tr><td colspan="3">碎片问题</td></tr><tr><td rowspan="6">内部碎片</td><td>定义</td><td>给进程分的空间&gt;进程需要的空间</td></tr><tr><td rowspan="3">常见于</td><td>基本分页</td></tr><tr><td>单一连续分配</td></tr><tr><td>固定分区分配</td></tr><tr><td rowspan="2">不会产生内部碎片</td><td>基本分段</td></tr><tr><td>动态分区分配(有可能产生,但可能性较小)</td></tr><tr><td rowspan="4">外部碎片</td><td colspan="2">内存中因为太小没办法分配出去的空间</td></tr><tr><td>常见于</td><td>动态分区分配</td></tr><tr><td rowspan="2">不会产生内部碎片</td><td>基本分页</td></tr><tr><td>固定分区分配</td></tr></table>

<table><tr><td colspan="2">内存分配</td></tr><tr><td>固定分配</td><td>为每个进程分配固定数目的物理块,进程运行期间不再改变</td></tr><tr><td>可变分配</td><td>先为每个进程分配一些物理块,运行期间可以根据情况增加减少</td></tr><tr><td>局部置换</td><td>如果进程在运行中发现了缺页,只能从分配给该进程的n个页框中选择一页换出再调入一页,这样来保证分配给该进程的内存空间不变</td></tr><tr><td>全局置换</td><td>如果进程运行过程中发现缺页,OS会在空闲页框中取出一块分配给该进程,这种策略下凡产生缺页的进程都会获得新的页框,空闲页框队列中的页框用完时OS才能从内存中选择一页调出,被选择调出的页可能是任何一个进程的,被选中的进程拥有的页框会减少</td></tr></table>

可变分配全局置换

![](images/p08_a476237ed06a2b7546b535b26d24a6e21f0c7bc818b150f90e0c18888a162b07.jpg)

可变分配局部置换

<table><tr><td colspan="2">调页</td></tr><tr><td rowspan="2">对换区</td><td>对换区通常用连续分配方式组织磁盘块,因此读写速度更快</td></tr><tr><td>若对换区空间足够,所需页面将从对换区调入,在进程运行前需将与该进程有关的文件从文件区拷贝到对换区</td></tr><tr><td rowspan="2">文件区</td><td>文件区通常用离散分配方式组织磁盘块,因此读写速度更慢</td></tr><tr><td>若系统缺少足够的对换区空间,凡是不会被修改的文件都直接从文件区调入,这样换出的时候不用写回磁盘,而对于可能被修改的部分换出的时候调到对换区,以后需要再从对换区调入</td></tr><tr><td rowspan="3">UNIX方式</td><td>凡是未运行过的页面都从文件区调入</td></tr><tr><td>运行过被换出的页面放在对换区,下次从对换区调入</td></tr><tr><td>允许页面共享,进程请求的页面可能已被其他进程调入内存,此时就无需从对换区调入</td></tr><tr><td colspan="2">页面置换算法</td></tr><tr><td rowspan="2">最佳OPT置换算法</td><td>活在理论里的算法,每次选择未来最长时间不会被访问的页面进行淘汰</td></tr><tr><td>因为无法预知未来,所以暂时无法实现</td></tr><tr><td rowspan="2">先进先出FIFO置换算法</td><td>每次淘汰在内存里驻留最久的页面</td></tr><tr><td>FIFO算法可能发生Belady异常(为进程分配的物理块增多,缺页次数不减反增的异常现象)</td></tr><tr><td>最近最久未使用LRU置换算法</td><td>因为无法预测未来页面的使用情况,所以只能用过去的情况作未来情况的近似,LRU算法就是每次选择最近最久未被使用的页面淘汰</td></tr><tr><td rowspan="3">时钟CLOCK置换算法</td><td>给所有页面设置访问位,将内存中的所有页链接成一个循环队列,绕圈检查</td></tr><tr><td>访问位=0则换出
访问位=1则置0后扫描下一页</td></tr><tr><td>某一页被替换时,指针会指向被替换页面的下一页
(所以不是每次淘汰都重新从队头开始扫描)</td></tr></table>

(1) 从指针所指示的当前位置开始, 扫描循环队列, 寻找 $A = 0$ 且 $M = 0$ 的第一类页面, 将所遇到的第一个页面作为所选中的淘汰页。在第一次扫描期间不改变访问位 $A$ 。

(2) 如果第一步失败, 即查找一轮后未遇到第一类页面, 则开始第二轮扫描, 寻找 $A = 0$ 且 $M = 1$ 的第二类页面, 将所遇到的第一个这类页面作为淘汰页。在第二轮扫描期间, 将所有扫描过的页面的访问位都置 0 。

(3) 如果第二步也失败, 亦即未找到第二类页面, 则将指针返回到开始的位置, 并将所有的访问位复 0 。然后重复第一步, 即寻找 $A = 0$ 且 $M = 0$ 的第一类页面, 如果仍失败, 必要时再重复第二步, 寻找 $A = 0$ 且 $M = 1$ 的第二类页面, 此时就一定能找到被淘汰的页。

<table><tr><td rowspan="2">改进型CLOCK置换算法</td><td>(访问位,修改位)</td></tr><tr><td>淘汰优先级: (0, 0) &gt; (0, 1) &gt; (1, 0) &gt; (1, 1)</td></tr></table>

页面置换过程中，刚刚换出的页面马上又要换入内存，刚刚换入的页面马上又要换出内存，这种频繁的页面调度称抖动

## 抖动

根本原因是分配给每个进程的物理块太少，已经不能满足进程正常运行的基本要求，每个进程运行时频繁的页面调度导致CPU利用率急剧下降某进程对页面访问次序如下：4,5 8,3,4,7,8,4,8,7,7,5,4,7 4,8
t1 t2

假设工作集窗口尺寸为3，t1时刻工作集为{4,3,8}，t2时刻工作集为{7,4,5}
假设工作集窗口尺寸为4，t1时刻工作集为{4,3,8,5}，t2时刻工作集为{7,4,5}

应用会把工作集窗口设置的很大，局部性好的程序工作集会比工作集窗口小很多驻留集的大小不能小于工作集

工作集与驻留集工作集驻留集

某段时间间隔内，进程要访问的页面集合

![](images/p08_e521b102a82c315d50f56ce4b4c488b776ee821652ef1b1eb49417bdf2ed9dcf.jpg)

给进程分配物理块的多少

<table><tr><td colspan="2">文件的逻辑结构</td></tr><tr><td>顺序文件</td><td>有一系列记录按某种顺序排列的文件,其中的记录可以是定长或变长记录</td></tr></table>

![](images/p08_9fed276935668a2edf5abdcbdef27de23814105770ba493511df80eefe387a8b.jpg)

<table><tr><td>索引文件</td><td>为可变长记录文件建立一张索引表,为每个记录设置一个表项,来加速对记录的检索速度</td></tr></table>

<table><tr><td>姓名</td><td>居住地</td></tr><tr><td>Beokayy</td><td>麦当劳</td></tr><tr><td>Bang</td><td>Bangkok</td></tr><tr><td>Jimmy</td><td>Albuquerque</td></tr><tr><td>McGill</td><td>Albuquerque</td></tr><tr><td>Mike</td><td>Los Santos</td></tr><tr><td>...</td><td>...</td></tr></table>

<table><tr><td>索引顺序文件</td><td>顺序文件和索引文件结合的产物,为每个文件建立一张索引表时,不是为每一个记录建立一个索引表项,而是为一组记录中的第一个记录建立一个索引表项</td></tr><tr><td colspan="2">文件的物理结构</td></tr><tr><td>连续分配</td><td>要求为每一个文件分配一组相邻接的盘块,这样所形成的文件结构称为顺序文件结构,此时的物理文件称为顺序文件</td></tr></table>

0 1 2 3

$$
4 \boxed {} 5 \boxed {} 6 \boxed {} 7
$$

$$
8 \square 9 \square 1 0 \square 1 1 \square
$$

$$
1 2 \square 1 3 \square 1 4 \quad 1 5
$$

$$
1 6 \boxed {} 1 7 \boxed {} 1 8 \boxed {} 1 9
$$

目录

<table><tr><td>file</td><td>start</td><td>length</td></tr><tr><td>count</td><td>0</td><td>2</td></tr><tr><td>tr</td><td>14</td><td>3</td></tr><tr><td>mail</td><td>19</td><td>3</td></tr><tr><td>list</td><td>28</td><td>3</td></tr><tr><td>f</td><td>6</td><td>2</td></tr></table>

$$
2 0 \quad 2 1 \quad 2 2 \boxed {} 2 3
$$

$$
2 4 \square 2 5 \square 2 6 \square 2 7 \square
$$

$$
2 8 \quad 2 9 \quad 3 0 \quad 3 1
$$

$$
3 2 \square 3 3 \square 3 4 \square 3 5 \square
$$

盘块号 下一块

<table><tr><td>隐式链接</td><td>文件目录的每个目录项中,都必须含有指向链接文件第一个盘块和最后一个盘块的指针。在每个盘块中都含有一个指向下一个盘块的指针</td></tr></table>

![](images/p08_984be68c680f8509bd3d9d04af6965632145f9f53cd3a0ea60d2d375ebc855c2.jpg)

![](images/p08_24461426885723daae997c4037bd3db31e8cb97c0b67268b76b6d141b3ac9719.jpg)

<table><tr><td>把用于链接文件各物理块的指针显式地存放在内存的一张链接表中。这张表叫文件分配表 FAT,整个磁盘中仅设置一张。表的序号是物理盘块号,从 0 到 N-1.每个表项中存放链接指针(下一个盘块号)。</td></tr></table>

## 目录

$$
0 \boxed {} 1 \boxed {} 2 \boxed {} 3 \boxed {}
$$

$$
4 \square 5 \square 6 \square 7 \square
$$

file index block
jeep 9

$$
8 \boxed { \begin{array}{c} \end{array} } 9 \boxed { \begin{array}{c} \end{array} } 1 0 \boxed { \begin{array}{c} \end{array} } 1 1 \boxed { \begin{array}{c} \end{array} }
$$

$$
1 2 \square 1 3 \square 1 4 \square 1 5 \square
$$

$$
1 6 \boxed {1 7} \boxed {1 8} \boxed {1 9}
$$

$$
2 0 \square 2 1 \square 2 2 \square 2 3 \square
$$

$$
2 4 \boxed {} 2 5 \boxed {} 2 6 \boxed {} 2 7 \boxed {}
$$

$$
2 8 \square 2 9 \square 3 0 \square 3 1 \square
$$

$$
3 2 \square 3 3 \square 3 4 \square 3 5 \square
$$

打开某个文件的时候只要把对应盘块的编号调入内存就可以了，不需要把整个 FAT 调入内存。所以应该把每个文件的所有盘块号集中的放在一起，这就是索引分配的思想。为每个文件分配一个索引块(表)，将分配给该文件的所有盘块号都记录在该索引块

## 目录

file index block
jeep 9

$$
0 \boxed {1} 2 \boxed {3}
$$

$$
4 \boxed {} 5 \boxed {} 6 \boxed {} 7
$$

$$
8 \boxed {8} 9 \boxed {9} 1 0 \boxed {1 0} 1 1 \boxed {1 1}
$$

$$
1 2 \square 1 3 \square 1 4 \square 1 5
$$

$$
1 6 \boxed {1 7} \boxed {1 8} \boxed {1 9}
$$

$$
2 0 \boxed {} 2 1 \boxed {} 2 2 \boxed {} 2 3 \boxed {}
$$

$$
2 4 \boxed {} 2 5 \boxed {} 2 6 \boxed {} 2 7
$$

$$
2 8 \boxed {} 2 9 \boxed {} 3 0 \boxed {} 3 1 \boxed {}
$$

$$
3 2 \boxed {} 3 3 \boxed {} 3 4 \boxed {} 3 5 \boxed {}
$$

文件太大，索引块太多的时候，应该为这些索引块再建立一级索引，称主索引，这样就形成了二级索引分配方式。

## 外存管理

## 空闲表法

属于连续分配方式，和内存的动态分配方式差不多，为每个文件分配一块连续的存储空间，再为所有外存的空闲区域建立一张空闲表

<table><tr><td>序号</td><td>第一空闲盘块号</td><td>空闲盘块数</td></tr><tr><td>1</td><td>2</td><td>4</td></tr><tr><td>2</td><td>9</td><td>3</td></tr><tr><td>3</td><td>15</td><td>5</td></tr><tr><td>4</td><td>...</td><td>...</td></tr></table>

## 空闲链表法

将所有空闲盘区拉成一条空闲链，根据构成链条元素，分成空闲盘块链和空闲盘区链

![](images/p08_ed76a34336355221def9bc2412baf53eabe2682307ad5a7ef81cb380d82dd6bb.jpg)  
位示图法

## 外存管理

利用二进制的0表示盘块空闲，1表示盘块已分配(反着也行)，这样所有盘块对应的比特构成一个集合，叫做位示图

$$
\begin{array}{c c c c c} \hline 0 & 1 & 2 & 3 \\ \hline 4 & 5 & 6 & 7 \\ \hline 8 & 9 & 1 0 & 1 1 \\ \hline 1 2 & 1 3 & 1 4 & 1 5 \\ \hline 1 6 & 1 7 & 1 8 & 1 9 \\ \hline 2 0 & 2 1 & 2 2 & 2 3 \\ \hline 2 4 & 2 5 & 2 6 & 2 7 \\ \hline 2 8 & 2 9 & 3 0 & 3 1 \\ \hline 3 2 & 3 3 & 3 4 & 3 5 \\ \hline \end{array}
$$

盘块情况

$\left\{ \begin{array}{l} 空闲表法 \\  空闲链表法 \\  成组链接法 \end{array} \right.$

<table><tr><td>1</td><td>1</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>1</td></tr><tr><td>1</td><td>1</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>1</td><td>1</td><td>1</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td></tr></table>

对应位示图

<table><tr><td colspan="4"><img src="images/p08_1a71607bfb761d786ed5c87731810fb0ede08167668d26ca230e8a295bdb302f.jpg"/></td></tr><tr><td colspan="4">空闲盘块号栈中存放了本栈中空闲盘块的数量栈底记录的是下一个这样的一组数据所在的盘块号栈底如果是0,就是空闲盘块链的结束标志栈中除了栈底记录的是空闲盘块号栈其他记录的都是空闲的盘块栈是临界资源,需要互斥访问分配盘块时,从栈顶取出空闲盘块号分给用户,然后栈顶指针向下移动一位,记录空闲盘块的数量减1,若已经到了栈底,就把记录的下一个空闲盘块号栈所在的块调入内存,并把原栈底对应盘块分配出去回收同理,若栈满则存入盘块,再找新盘块作为栈底注:FAT也可以用于空闲空间管理目录</td></tr><tr><td rowspan="3">FCB</td><td>基本信息</td><td colspan="2">文件名、文件物理位置、文件逻辑结构、文件物理结构等</td></tr><tr><td>存取控制信息</td><td colspan="2">文件主和各个用户的的存取权限</td></tr><tr><td>使用信息</td><td colspan="2">文件的建立时间、上一次修改的时间、当前使用信息</td></tr><tr><td colspan="4">索引节点inode</td></tr><tr><td colspan="2" rowspan="7">磁盘inode</td><td>文件物理地址</td><td>也就是直接索引地址项、一级间址地址项等</td></tr><tr><td>文件链接计数</td><td>指向该文件的文件名的数量</td></tr><tr><td colspan="2">文件主标识</td></tr><tr><td colspan="2">文件类型</td></tr><tr><td colspan="2">文件存取权限</td></tr><tr><td colspan="2">文件长度</td></tr><tr><td colspan="2">文件存取时间</td></tr><tr><td rowspan="6">内存inode又添加了</td><td colspan="3">内存索引节点编号</td></tr><tr><td rowspan="2">访问计数</td><td colspan="2">当前正在使用该 inode 的引用数量</td></tr><tr><td colspan="2">进程A和进程B打开文件1,文件1的访问计数=2</td></tr><tr><td colspan="3">状态</td></tr><tr><td colspan="3">逻辑设备号</td></tr><tr><td colspan="3">链接指针</td></tr></table>

<table><tr><td colspan="2">文件共享</td></tr><tr><td rowspan="2">硬链接</td><td>硬链接++则count++</td></tr><tr><td>硬链接--则count--</td></tr></table>

Beokayy\_文件目录

![](images/p08_37a31587c2ca840434131ceca57d5f1c47d3758dd03d6f81fa0eb6d65c2438c4.jpg)

<table><tr><td rowspan="2">软链接</td><td>软链接增加,软链接创建的link文件对应的新inode的count恒为1</td></tr><tr><td>因为软链接只是一个独立的文件,默认情况下不会有其他硬链接指向它的 inode,也很少考虑删除软链接</td></tr></table>

![](images/p08_21fb2240daf2f102c2028b4a9eb84eaa0f074829dafc24966a6ae53cd4cdced3.jpg)

文件物理结构的优缺点对比

支持随机访问磁盘块

磁盘读写速度最快，因为文件占用的盘块会处于一条或几条相邻的磁道上，磁头寻道时间最少

连续分配 (顺序表)

必须提供连续可用的磁盘块，容易产生外部碎片

必须事先知道文件的长度

插入和删除记录很麻烦

不适合会动态增长的文件

消除了磁盘的外部碎片，提高了外存利用率

插入、删除和修改记录的操作都非常容易

隐式链接

能适应文件的动态增长，无需事先知道文件的大小

不支持随机访问，只能顺序访问（遍历）

可靠性差，如果一个链接指针出问题，整个链都会断

链接分配（单链表）

支持顺序访问（遍历）和随机访问（通过遍历FAT表查找第i块，不需要访问前i-1块）

FAT在系统启动时就被读入内存，检索也是在内存中进行的，减少了访问磁盘的次数

显式链接

需要占用一些内存空间

支持随机访问（索引块的第i个条目即为文件第i个块）

不会产生外部碎片

索引块增加了额外的存储空间开销

索引分配

每个文件必须有一个索引块，文件很小时，索引块里没多少信息，索引块空间利用率低，文件很大的时候又要占用几个索引块，此时可用链指针将索引块连起来，但很低效

<table><tr><td colspan="2">常见系统调用</td></tr><tr><td rowspan="3">open(pathname,flags,mode)</td><td>pathname:要打开或创建的文件的路径</td></tr><tr><td>flags:控制文件打开模式的标志,如R(只读),W(只写)</td></tr><tr><td>mode:如果创建新文件,需指定文件的访问权限</td></tr><tr><td rowspan="3">read(fd,buf,count)/write(fd,buf,count)</td><td>fd:文件描述符,指向由`open()`打开的文件</td></tr><tr><td>buf:数据读取后存储的缓冲区指针</td></tr><tr><td>count:要读取的字节数</td></tr><tr><td>close(fd)</td><td>fd:文件描述符,指向由open()打开的文件</td></tr></table>

<table><tr><td colspan="2">打开文件表</td></tr><tr><td rowspan="4">系统打开文件表</td><td>整个系统只有一张,记录所有打开文件的情况</td></tr><tr><td>表项中包含文件的属性(文件物理地址等)</td></tr><tr><td>在OS导论中,文件第一次被打开时,会在系统打开文件表建立表项,后续如果再次被别的进程打开不再重复建立</td></tr><tr><td>在linux/unix中,每次使用open()都会在系统打开文件表建立一个表项</td></tr><tr><td rowspan="2">用户/进程打开文件表</td><td>每个进程一张,记录该进程打开文件的情况</td></tr><tr><td>表项中包含文件描述符、指向系统文件打开表表项的指针、进程对文件的读写指针等</td></tr></table>

整个系统中只有一张目录表，因此文件不能重名

![](images/p08_a34b09cbe830479b8a5c1eb7e403a70da0276785acd1734a4fc47d6d87c21f40.jpg)

FCB=目录项

索引节点

![](images/p08_94563afff50425074740e5be2a9a15fc838889338f85cade4e176fd09dbce34f.jpg)

计算最大文件

1、直接索引地址项：直接索引的个数\*磁盘块大小

2、一级间址地址项：一级间址的个数\*（磁盘块大小/地址项大小）\*磁盘块大小

3、二级间址地址项：一级间址的个数\*（磁盘块大小/地址项大小）\*（磁盘块大小/地址项大小）
\*磁盘块大小

4、inode 决定文件个数上限，即便磁盘容量再大，文件个数的上限也由 inode 个数决定

<table><tr><td colspan="2">文件操作</td></tr><tr><td>创建文件</td><td>为新文件分配必要的外存空间,并且在文件目录中建立一个目录项,目录项中记录新文件的文件名、外存地址等</td></tr><tr><td>删除文件</td><td>从目录中找到要删除文件的目录项,使之成为空项,然后回收该文件占用存储空间</td></tr><tr><td>打开文件</td><td>将指定文件的属性从外存拷贝到内存系统打开文件表的一个表目中,用户可通过该连接直接得到文件信息,避免再次通过目录检索文件,用户不再需要文件时再用“关闭”系统调用关闭此文件,OS将其从打开文件表中删除</td></tr><tr><td>读文件</td><td>根据文件描述符查找用户打开文件表,再从系统打开文件表中找到被读文件在外存中的位置</td></tr><tr><td>写文件</td><td>根据文件描述符查找用户打开文件表,再从系统打开文件表中找到被写文件在外存中的位置</td></tr><tr><td>设置文件读写位置</td><td>上面两个读写操作只提供了对文件顺序存取的手段,每次只能从开始的一端读写,本操作可以设置读写指针的位置,读写文件时就不再每次从头开始</td></tr></table>

假脱机技术(SPOOLing)

<table><tr><td colspan="2">组成</td></tr><tr><td>输入缓冲区和输出缓冲区</td><td>是在内存中开辟的两个缓冲区,用来暂存输入设备传入的数据和从输出井准备传给输出设备的数据</td></tr><tr><td rowspan="3">输入进程和输出进程</td><td>输入进程也称为预输入进程,模拟脱机输入时的外围控制机,将用户要求的数据从输入设备送到输入缓冲区,再存放到输入井</td></tr><tr><td>CPU需要输入设备时,直接从输入井读入内存</td></tr><tr><td>输出进程也称缓输出进程,用于模拟脱机输出时的外围控制机,把数据从内存传送并存放在输出井,输出设备空闲时再从输出井经过缓冲区输出到输出设备控制作业和磁盘井之间的信息交换,作业执行过程中发出输入输出请求时,操作系统调用井管理程序,控制信息输入输出</td></tr><tr><td>井管理程序</td><td></td></tr><tr><td rowspan="4">输入井和输出井</td><td>是在磁盘上开辟出来的两个存储区域,输入井模拟脱机输入时的磁盘,用来收容IO设备输入的数据</td></tr><tr><td>输出井模拟脱机输出时的磁盘,收容用户程序的输出数据</td></tr><tr><td>输入输出井中的数据一般以文件的形式组织管理,把这些文件称为井文件</td></tr><tr><td>一个文件仅存放某一个进程的输入或输出数据,所有进程的数据输入文件连接成一个输入队列,输出同理</td></tr><tr><td rowspan="3">特点</td><td>提高了IO速度</td></tr><tr><td>把独占设备改造成共享设备</td></tr><tr><td>实现了虚拟设备功能</td></tr></table>

## 特点

提高了IO速度

把独占设备改造成共享设备

实现了虚拟设备功能

就把它理解成按不同设备类型分出的不同的 IO 系统调用。

![](images/p08_901b271d7a8929dac94a63f3406ed52468a87f472ec075284e3cafc824a89282.jpg)

<table><tr><td colspan="3">计组学过的三种IO控制方式</td></tr><tr><td rowspan="3">内核缓冲区</td><td>提前读</td><td>比请求更多地读取磁盘上的数据,保存在缓冲区,以备程序后续使用</td></tr><tr><td>延迟写</td><td>不会直接把数据写入到磁盘文件中,而仅仅是写入到缓冲区中,如果当前进程或其他进程再次访问该数据时,内核可以从直接从缓冲区中提供更新的文件数据</td></tr><tr><td>目的</td><td>减少io次数</td></tr><tr><td rowspan="3">用户缓冲区</td><td>提前读</td><td>从内核缓冲区拷贝比请求更多的数据,保存在用户缓冲区,以备程序后续使用</td></tr><tr><td>延迟写</td><td>不会把数据写入到内核缓冲区,而仅仅是写入到用户缓冲区中,如果当前进程或其他进程再次访问该数据时,可以从直接从用户缓冲区中提供更新的文件数据</td></tr><tr><td>目的</td><td>减少cpu变态次数</td></tr></table>

## 设备的分配与回收

## 系统设备表SDT

•
•
•
•
•

设备类

设备标识符

表目i

DCT

驱动程序入口

根据请求中物理设备名查找系统设备表SDT在SDT中找到该设备的DCT

## 控制器控制表COCT

控制器标识符:controllerid

控制器状态：忙/闲

与控制器连接的通道表指针

控制器队列的队首指针

控制器队列的队尾指针

申请设备的进程

DCTi

从COCT的状态字段知道该控制器是否忙碌忙则将进程PCB挂在队尾否则把该控制器分配给进程

## 设备控制表DCT

•
•
•
•
•

设备类型: type

假设成功分配到设备，则顺着指针找到COCT设备标识符:deviceid

检查该设备是否在忙
忙则利用设备队列排队
不忙则根据安全性选择分配
或在设备队列中排队

设备状态：忙/闲

指向控制器表的指针

重复执行次数或时间

设备队列的队首指针

<table><tr><td>逻辑设备名</td><td>物理设备名</td><td>驱动程序入口地址</td></tr><tr><td>/dev/tty</td><td>3</td><td>1024</td></tr><tr><td>/dev/printer</td><td>5</td><td>2046</td></tr><tr><td colspan="3">...</td></tr></table>

1、整个系统设置一张 LUT，记录所有进程的分配情况，这样就不能有相同的逻辑设备名，多用户环境下难以做到。

2、每个用户设置一张 LUT，用户登陆时就为用户建立一个进程，同时建立LUT，并放入PCB中。

缓冲区管理

IO设备

缓冲区

![](images/p08_be660926dc021393321845fd835ef8528298b9322b0659046beba0fde5b92c31.jpg)

工作区

用户进程

磁盘把数据输入到缓冲区时间为T OS将缓冲区数据传到用户区时间为M CPU的处理时间为C

T=C时，处理一块数据的时间是M+T或M+C

T>C时，处理一块数据的时间是M+T

单缓冲区

T<C时，处理一块数据的时间是M+C

每一块数据处理时间为Max(C,T)+M

![](images/p08_aebdbc75a2445958e28c18c2cea42bd54c6cb6aecb36c5d4de28133d12fd5692.jpg)

若C<T，可让块设备连续输入

若C>T，可使CPU不必等待设备输入

双缓冲区

每一块数据处理时间为Max(C+M,T)

## 设备驱动程序

接受上层软件发来的命令和参数，转换为与设备相关的底层操作序列(如逻辑盘块号转换为磁盘的磁道号、扇区号)

检查用户IO请求的合法性，了解IO设备的工作状态，传递与IO设备操作有关的参数，设置设备的工作方式

功能

发出IO命令，如果设备空闲则启动IO设备，设备忙碌则将请求者的请求挂在队列等待

及时响应由设备控制器发来的中断请求，根据其中断类型，调用相应的中断处理程序进行处理

特点

驱动程序是实现在与设备无关的软件和设备控制器之间通信和转换的程序，它将抽象的IO请求转换成具体的IO操作后传送给控制器，又把控制器中记录的设备状态和IO操作完成情况反映给请求IO的进程

驱动程序与设备控制器和IO设备的硬件特性紧密相关，不同的设备要配置不同的驱动程序。但可以为相同的多个终端设置一个终端驱动程序

驱动程序与IO设备所采用的IO控制方式紧密相关，常用的IO控制方式是中断驱动和DMA方式

就是根据外设的类型来选择io方式，并且写驱动程序的，这两件事都取决于外设类型，由驱动完成

驱动程序和硬件紧密相关，一部分必须用汇编语言书写

驱动程序应允许可重入，正在运行的驱动程序常会再一次调用完成前被再次调用

![](images/p08_050ef3846de5628b6151ae0ae6cabb1fa2dea0adb321cf10c1d916f0dcfa7aaf.jpg)

![](images/p08_e46ed4325da572f6ab71c4dd7f95291bed23e270c61fd4c43ce746d119ee0e10.jpg)

## 磁盘调度算法

## 最短寻道时间优先SSTF

每次选择调度与当前磁头最近的磁道，让每次寻道时间最短，这种算法可能产生饥饿现象

如磁盘请求队列中请求顺序为55,58,39,18,90,160,150,38,184,磁头初始位置100，采用SSTF算法磁头运动过程如下

![](images/p08_aa8df8ce563867e012103443a2104b069b9d186baff1265730be5d397b60eaf5.jpg)

磁头共移动(10+32+3+16+1+20+132+10+24)=248个磁道平均寻道长度=248/9=27.5

## 磁盘调度算法

扫描SCAN

在SSTF的基础上规定磁头移动方向，只有碰到最内外侧端点才允许反向移动，来防止产生饥饿如磁盘请求队列中请求顺序为55,58,39,18,90,160,150,38,184,磁头初始位置100，采用SCAN算法磁头运动过程如下

## 磁盘调度算法

## 循环扫描C-SCAN

在SCAN算法的基础上，规定磁头只能单向移动，返回的时候直接返回起始端不服务任何请求如磁盘请求队列中请求顺序为55,58,39,18,90,160,150,38,184,磁头初始位置100，采用C-SCAN算法磁头运动过程如下

![](images/p08_ef19544457d6f29cba80337a5c0adbc0699a0972cd8efa410107c42b8dec83a7.jpg)

![](images/p08_fac49c28ca693767bf0c30b96f17f98e35dea914cdc778a54e30715197454e4a.jpg)

![](images/p08_f6ce6cceaf9014d89a0e3771d97f10714e1132f0208a546c01291efddfd0eca3.jpg)

![](images/p08_792520a8cf68f7ceb644643fc23cf2de0e16ac4593c0ea06835fe5c4ccc896c1.jpg)

![](images/p08_f5b285f094e341ba1f59dfca6e5a329cd93b47404af48c9245631cd437011159.jpg)

浮点数

表示格式

使非零浮点数在尾数最高数位上保持有效值

![](images/p08_18c0a184577bd2f27276a6b84c3c1161d89cce368139e69205f2dd6b1c96af0d.jpg)

![](images/p08_6e851405d032c009b8dc21e13660dff0d2dfecb4a51e47967aa36874dbc6f1e4.jpg)

增加存储单元（存储字）个数  
![](images/p08_2a7b8d2de09d06eff2bbbd7739d239fa436f4088460da5436d4e24bc1a93f8ad.jpg)

![](images/p08_05b4370519d57875fba5ef52b9e02b1179863036e2533771da3d258dbdb68af7.jpg)

![](images/p08_9992a6f3900dc267a16f809fea55781a804f99feb52a559b7c4451fd7dd63526.jpg)

## 过程

![](images/p08_65998e57f05dd56bda0b77ff543d53a45aa8c7b802b98bffe2a29972de23b8a3.jpg)

![](images/p08_03b6b1afd3397c0d6252aa7575df609df0cee475c661027041fe35a1d9857d81.jpg)

ISA（指令集体系结构）

ISA完整定义了软件和硬件之间的接口，是机器语言/汇编语言程序员熟悉的

指令格式，指令寻址方式，操作类型，每种操作对应的操作数的相应规定

操作数的类型，操作数寻址方式，按大端/小端存放

内容

程序可访问的寄存器编号、个数、位数，存储空间的大小和编址方式

指令执行过程的控制方式等，包括程序计数器、条件码定义

![](images/p08_e0941f638d56bff68904f66ec63ac68b63a48561ca99ba15d519c616c96b2ea7.jpg)

硬布线

微程序

访存指令不受限制

## 扩展操作码

假设指令字长为 16 位，操作数的地址码为 6 位，指令有零地址、一地址、二地址 3 种格式。

1) 设操作码固定, 若零地址指令有 $M$ 种, 一地址指令有 $N$ 种, 则二地址指令最多有几种?

2) 采用扩展操作码技术, 二地址指令最多有几种?

3) 采用扩展操作码技术, 若二地址指令有 $P$ 条, 零地址指令有 $Q$ 条, 则一地址指令最多有几种?

1、n 位操作码的指令共有 2^n 条。

2、零地址+一地址+二地址+...一共 $2^{n}$ 条。

3、x 地址指令条数=2^(新扩展的操作码位数)\*(x+1 地址留下的扩展窗口数量)-给 x-1 地址留下的扩展窗口数量。

![](images/p08_4017c841db24489fb82436a0d282288eaf80ec18bab19c462da9dd3f39a86dcc.jpg)

爆爱考

offset和PC直接加，不要管编码，结果不会错

offset是补码，n位补码表示范围是[-2^(n-1),+2^(n-1)-1]

相对寻址

PC+"1"+offset，这里的offset是偏移的地址数

计算目标地址

PC+"1"+offset\*4，这里的offset是偏移的指令条数

PC到底加多少取决于一条指令占多少个地址

观察指令长度和编址单位

汇编

熟悉常见助记符

编址单位、指令字长、指令地址可以互推

数据通路

1. 取指令并计算下一跳指令的地址、

指令执行过程

2.对指令操作码译码所有指令都做一样的事情

3.计算源操作数地址并取源操作数

4.数据操作

5.计算目的操作数地址并存结果

![](images/p08_c980ff5d5ca1eaf28b2b176d218a069b6312f26911207f23ea9b78ddf11ff550.jpg)

<table><tr><td colspan="2">冒险</td></tr><tr><td rowspan="2">结构冒险</td><td>不同指令争用同一功能部件产生资源冲突时产生的</td></tr><tr><td>设置多个功能部件</td></tr><tr><td rowspan="2">控制冒险</td><td>遇到改变指令正常执行顺序的情况,如转移、调用、返回指令时,会修改PC值,造成断流</td></tr><tr><td>对指令进行分支预测,尽早生成转移目标地址</td></tr></table>

## load/use冒险

<table><tr><td>指令</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>时钟周期</td></tr><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td><td></td><td></td><td></td></tr><tr><td>R[S8]&lt;-M[R[S5]]</td><td></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td><td></td><td></td></tr><tr><td>beq S4,S8,23</td><td></td><td></td><td>IF</td><td>阻塞</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i4</td><td></td><td></td><td></td><td>阻塞</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr></table>

<table><tr><td colspan="2">数据冒险</td></tr><tr><td colspan="2">写后读</td></tr><tr><td rowspan="4">load/use冒险</td><td>前一条指令为访存并将数据存储到寄存器后一条指令需要使用该数据</td></tr><tr><td>load-use冒险在ID阶段进行检测,检测到后必须使Load后的两条指令停顿一个时钟周期后继续执行</td></tr><tr><td>配合数据旁路,将load指令M阶段取到的数据送到use指令的EX阶段</td></tr><tr><td>use指令先ID还是先阻塞都可以</td></tr><tr><td>数据旁路</td><td>从得到需要数据的流水段锁存器直接送至ALU的输入端</td></tr><tr><td colspan="2">插入气泡stall或空操作指令NOP</td></tr><tr><td colspan="2">将寄存器写口和读口分别控制在前后半个时钟周期内操作</td></tr></table>

指令

<table><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td colspan="2"></td></tr><tr><td>i2</td><td></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i3</td><td></td><td></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr></table>

指令

<table><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td rowspan="2"></td></tr><tr><td>i2</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr><tr><td>i3</td><td rowspan="4"></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr><tr><td>i4</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr><tr><td>i5</td><td rowspan="2"></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td></tr><tr><td>i6</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td></tr></table>

时钟周期

一次同时发射多条指令

超标量

CPI<1

指令

<table><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i2</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i3</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i4</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i5</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i6</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr></table>

# 将每个段更细地划分

超流水线

时钟周期变短

指令

时钟周期

<table><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td><td></td></tr><tr><td>i2</td><td rowspan="2" colspan="2"></td><td>EX</td><td rowspan="2" colspan="3"></td><td></td></tr><tr><td>i3</td><td>EX</td><td></td></tr><tr><td>i4</td><td colspan="2">IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i5</td><td rowspan="2" colspan="3"></td><td>EX</td><td rowspan="2" colspan="2"></td><td></td></tr><tr><td>i6</td><td>EX</td><td></td></tr><tr><td>i7</td><td colspan="3">IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr><tr><td>i8</td><td rowspan="2" colspan="4"></td><td>EX</td><td rowspan="2" colspan="2"></td></tr><tr><td>i9</td><td>EX</td></tr></table>

把多条能并行的指令组合成一条具有多个操作码字段的超长指令

超长指令字

![](images/p08_c56d72cbe477f93f28e4f9933ca587133d5971b9aac45fc3d582c848eb9abc98.jpg)

\- 存取时间 $T_{A}$ ：从CPU送出内存单元的地址码开始，到主存读出数据并送到CPU（或者是把CPU数据写入主存）所需要的时间（单位：ns, 1 ns = 10 $^{-9}$ s）

\- 存储周期 $T_{MC}$ ：连读两次访问存储器所需的最小时间间隔，它应等于存取时间加上下一存取开始前所要求的附加时间，因此， $T_{MC}$ 比 $T_A$ 大（因为存储器由于读出放大器、驱动电路等都有一段稳定恢复时间，所以读出后不能立即进行下一次访问。）

开始至信息被送到数据线上所需的时间, $T_{\mathrm{w}}$ 是指存储器接到写命令开始至信息被写入存储器所需的时间。

存储周期是指存储器进行一次读写操作所需要的全部时间,也就是存储器进行连续用写操作所允许的最短间隔时间。它应等于访问时间加上下一次存取开始前所要求的附加时间,一般用 $T_{\mathrm{M}}$ 表示。存储器中由于读出放大器、驱动电路等都有一段稳定恢复时间,读出后不能立即进行下一次访问。所以,一般 $T_{\mathrm{M}}, T_{\mathrm{A}}$ 和 $T_{\mathrm{W}}$ 存在以下关系: $T_{\mathrm{M}} > T_{\mathrm{A}}, T_{\mathrm{M}} > T_{\mathrm{W}}$

存储器的带宽 B 表示存储器被连续访问时可以提供的数据传送速率,通常用每秒钟传送信息的位数(或字节数)来衡量。

![](images/p08_8e9993aa452f700899d43fb6d167e3e3ccf48b541b16a80aece69b5adf0d27e2.jpg)

DMA请求>NMI

做选择题时说的“中断”大概率不考虑NMI!

![](images/p08_28235b0b9b9e93277e6670abb51aad55588832fba136b34956b866b839ef3de8.jpg)

中断向量表：存放中断向量

多个中断先后到达，由到达次序决定处理顺序

![](images/p08_3f51d989511b0ff00bb3c254a22867fb2c7fbf92eb8a32ee1741363f5f3b0f60.jpg)

<table><tr><td rowspan="2">中断服务程序</td><td colspan="4">屏蔽字</td></tr><tr><td>1号</td><td>2号</td><td>3号</td><td>4号</td></tr><tr><td>1号中断</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>2号中断</td><td>0</td><td>1</td><td>1</td><td>1</td></tr><tr><td>3号中断</td><td>0</td><td>0</td><td>1</td><td>1</td></tr><tr><td>4号中断</td><td>0</td><td>0</td><td>0</td><td>1</td></tr></table>

0表示允许中断，1表示屏蔽中断

I/O接口与I/O端口

![](images/p08_2569481738dfeec8510edd36a6ec8e796ac916e6ddabc97f14fcc2841f9345ad.jpg)

![](images/p08_689d1c21e749650f4edbe83fccda1f4299b8ac85d269087c48a3e9ff92e05fd3.jpg)

## 程序中断方式

通过中断请求CPU转去处理，在处理的过程中完成数据传输，处理完毕后回到现行程序

CPU 与外设并行工作

特点

中断IO方式请求的是处理器的时间

基本思想：外设和CPU并行工作，外设向CPU发出中断请求，在可以响应中断的条件下，CPU再暂时中止正在执行的程序，转去执行中断服务程序为外设服务

![](images/p08_5ac84db796f176571d8d4ef7a5ddcc0d49c3c252d1017a851af1f386c57f232e.jpg)

DMA

传送数据不经过CPU

采用“请求-响应”方式

主要用于磁盘等高速设备数据传送

特点

DMA方式请求的是总线控制权

CPU与外设并行工作

![](images/p08_02bc04f27d0a5e6fec6c8db41801a2d7dc856d85c7fb0e68653983dea5ddadbd.jpg)

1. 准备内存区

CPU执行一段初始化程序

1. DMA控制器的初始化

2. 设置传送参数

3. 向DMA控制器发送“启动DMA传送”命令，然后调度CPU执行其他进程，由DMA控制器掌权

工作流程

DMA控制器给出内存地址

2. DMA
数据传送读写线发命令

每完成一个数据传送，字计数值减1并修改主存地址，字计数器为0时完成所有IO操作

![](images/p08_dedac77dcb3efc17969e2e7990a3fe364c5f0a5abb0afd620511ceae647d4d42.jpg)

宏观按数据块，微观按字

每个块只需要初始化一次，不考虑CPU访存的情况下，在传输过程中DMA控制器一个字一个字地在总线上传输（但这个不是周期挪用的单字传输！），最后进行后处理

3. DMA的后处理

字计数器为0时，发出DMA结束的中断请求信号给CPU，转入中断服务程序，做一些数据校验等后处理工作

计算CPU用于I/O或DMA的时间占整个CPU时间的百分比

用于I/O的时钟周期数/CPU在Is内能够提供的时钟周期数

## 方法

主频xHz=1s内CPU可以提供x个时钟周期

3.【2011】某计算机处理器主频为50MHz,采用定时查询方式控制设备A的I/O,查询程序运行一次所用的时钟周期数至少为500。在设备A工作期间,为保证数据不丢失,每秒需对其查询至少200次,则CPU用于设备A的I/O的时间占整个CPU时间的百分比至少是()。
A. 0.02% B. 0.05% C. 0.20% D. 0.50%

【2014】若某设备中断请求的响应和处理时间为 100ns，每 400ns 发出一次中断请求，中断响应所允许的最长延迟时间为 50ns，则在该设备持续工作过程中，CPU 用于该设备的 I/O 时间占整个 CPU 时间的百分比至少是（）。A. 12.5% B. 25% C. 37.5% D. 50%

【2019】某设备以中断方式与 CPU 进行数据交换, CPU 主频为 1GHz, 设备接口的数据缓冲寄存器为 32 位, 设备的数据传输率为 50KB/s。若每次中断开销 (包括中断响应和中断处理) 为 1000 个时钟周期, 则 CPU 用于该设备输入/输出的时间占整个 CPU 时间的百分比最多是 ( )。
A. 1.25%
B. 2.5%
C. 5%
D. 12.5%

【2009】某计算机的 CPU 主频为 500MHz，CPI 为 5（即执行每条指令平均需 5 个时钟周期）。假定某外设的数据传输率为 0.5MB/s，采用中断方式与主机进行数据传送，以 32 位为传输单位，对应的中断服务程序包含 18 条指令，中断服务的其他开销相当于 2 条指令的执行时间。请回答下列问题，要求给出计算过程。

(1) 在中断方式下，CPU 用于该外设 I/O 的时间占整个 CPU 时间的百分比是多少？

(2) 当该外设的数据传输率达到 5MB/s 时，改用 DMA 方式传送数据。假定每次 DMA 传送块大小为 5000B，且 DMA 预处理和后处理的总开销为 500 个时钟周期，则 CPU 用于该外设 I/O 的时间占整个 CPU 时间的百分比是多少？（假设 DMA 与 CPU 之间没有访存冲突）

【2018】假定计算机的主频为 500MHz，CPI 为 4。现有设备 A 和 B，其数据传输率分别为 2MB/s 和 40MB/s，对应 I/O 接口中各有一个 32 位数据缓冲寄存器。请回答下列问题，要求给出计算过程。

(1) 若设备 A 采用定时查询 I/O 方式，每次输入/输出都至少执行 10 条指令。设备 A 最多间隔多长时间查询一次才能不丢失数据？CPU 用于设备 A 输入/输出的时间占 CPU 总时间的百分比至少是多少？

(2) 在中断 I/O 方式下，若每次中断响应和中断处理的总时钟周期数至少为 400，则设备 B 能否采用中断 I/O 方式？为什么？

(3) 若设备 B 采用 DMA 方式，每次 DMA 传送的数据块大小 1000B，CPU 用于 DMA 预处理和后处理的总时钟周期数为 500，则 CPU 用于设备 B 输入/输出的时间占 CPU 总时间的百分比最多是多少？

## 计组大题解构

【2011】假定在一个8位字长的计算机中运行如下类C程序段：

```txt
unsigned int x = 134;
unsigned int y = 246;
int m = x;
int n = y;
unsigned int z1 = x - y;
unsigned int z2 = x + y;
int k1 = m - n;
int k2 = m + n;
```

若编译器将8个8位寄存器R1～R8分别分配给变量x、y、m、n、z1、z2、k1和k2。请回答下列问题：（提示：带符号整数用补码表示）

(1) 执行上述程序段后，寄存器 R1、R5 和 R6 的内容分别是什么？（用十六进制表示）

(2) 执行上述程序段后, 变量 $m$ 和 $k1$ 的值分别是多少? (用十进制表示)

(3) 上述程序段涉及带符号整数加/减、无符号整数加/减运算，这四种运算能否利用同一个加法器辅助电路实现？简述理由。

(4) 计算机内部如何判断带符号整数加/减运算的结果是否发生溢出？上述程序段中，哪些带符号整数运算语句的执行结果会发生溢出？

【2017】已知 $f(n)=\sum_{i=0}^{n}2^{i}=2^{n+1}-1=\overbrace{11\cdots1}^{n+1位}$ ，计算 $f(n)$ 的C语言函数f1如下：

```c
int f1(unsigned n) {
    int sum = 1, power = 1;
    for (unsigned i = 0; i <= n - 1; i++) {
    power *= 2;
    sum += power;
    }
    return sum;
}
```

将 f1 中的 int 都改为 float，可得到计算 $f(n)$ 的另一个函数 f2。假设 unsigned 和 int 型数据都占 32 位，float 采用 IEEE 754 单精度标准。请回答下列问题：

(1) 当 $n = 0$ 时, f1 会出现死循环, 为什么? 若将 f1 中的变量 $i$ 和 $n$ 都定义为 int 型, 则 f1 是否还会出现死循环? 为什么?

(2) f1(23) 和 f2(23) 的返回值是否相等？机器数各是什么（用十六进制表示）？

(3) f1(24) 和 f2(24) 的返回值分别为 33554431 和 33554432.0，为什么不相等？

(4) $f(31) = 2^{32} - 1$ ，而 $f1(31)$ 的返回值却为 -1，为什么？若使 $f1(n)$ 的返回值与 $f(n)$ 相等，则最大的 $n$ 是多少？

(5) f2(127) 的机器数为 7F80 0000H，对应的值是什么？若使 $f2(n)$ 的结果不溢出，则最大的 $n$ 是多少？若使 $f2(n)$ 的结果精确（无舍入），则最大的 $n$ 是多少？

【2020】有实现 $x * y$ 的两个C语言函数如下：

```c
unsigned umul(unsigned x, unsigned y) {
    return x * y;
}
int imul(int x, int y) {
    return x * y;
}
```

假定某计算机M中ALU只能进行加减运算和逻辑运算。请回答：

(1) 若 M 的指令系统中没有乘法指令，但有加法、减法和位移等指令，则在 M 上也能实现上述两个函数中的乘法运算，为什么？

(2) 若 M 的指令系统中有乘法指令，则基于 ALU、位移器、寄存器以及相应控制逻辑实现乘法指令时，控制逻辑的作用是什么？

(3) 针对以下 3 种情况: ① 没有乘法指令; ② 有使用 ALU 和位移器实现的乘法; ③ 有使用阵列乘法器实现的乘法指令。

函数 umul() 在哪种情况下执行时间最长？哪种情况下执行的时间最短？说明理由。

(4) $n$ 位整数乘法指令可保存 $2 n$ 位乘积, 当仅取低 $n$ 位作为乘积时, 其结果可能会发生溢出。当 $n = 32$ , $x = 2^{31} - 1$ , $y = 2$ 时, 带符号整数乘法指令和无符号整数乘法指令得到的 $x * y$ 的 $2 n$ 位乘积分别是什么 (用十六进制表示)? 此时函数 $\mathrm{umul}()$ 和 $\mathrm{imul}()$ 的返回结果是否溢出? 对于无符号整数乘法运算, 当仅取乘积的低 $n$ 位作为乘法结果时, 如何用 $2 n$ 位乘积进行溢出判断?

【2012】假定某计算机的 CPU 主频为 80MHz, CPI 为 4, 平均每条指令访存 1.5 次, 主存与 Cache 之间交换的块大小为 16B, Cache 的命中率为 $99\%$ , 存储器总线宽带为 32 位。请回答下列问题:

(1) 该计算机的 MIPS 数是多少？平均每秒 Cache 缺失的次数是多少？在不考虑 DMA 传送的情况下，主存带宽至少达到多少才能满足 CPU 的访存要求？

(2) 假定在 Cache 缺失的情况下访问主存时, 存在 $0.0005 \%$ 的缺页率, 则 CPU 平均每秒产生多少次缺页异常? 若页面大小为 4KB, 每次缺页都需要访问磁盘, 访问磁盘时 DMA 传送采用周期挪用方式, 磁盘 I/O 接口的数据缓冲寄存器为 32 位, 则磁盘 I/O 接口平均每秒发出的 DMA 请求次数至少是多少?

(3) CPU 和 DMA 控制器同时要求使用存储器总线时, 哪个优先级更高? 为什么?

(4) 为了提高性能, 主存采用 4 体低位交叉存储模式, 工作时每 $1 / 4$ 个存储周期启动一个体。若每个体的存储周期为 $50 \mathrm{~ns}$ , 则该主存能提供的最大带宽是多少?

【2011】某计算机存储器按字节编址，虚拟(逻辑)地址空间大小为 16MB，主存(物理)地址空间大小为 1MB，页面大小为 4KB; Cache 采用直接映射方式，共 8 行; 主存与 Cache 之间交换的块大小为 32B。系统运行到某一时刻时，页表的部分内容和 Cache 的部分内容分别如下表所示，表中页框号及标记字段的内容为十六进制形式。

<table><tr><td>虚页号</td><td>有效位</td><td>页框号</td><td>···</td></tr><tr><td>0</td><td>1</td><td>06</td><td>···</td></tr><tr><td>1</td><td>1</td><td>04</td><td>···</td></tr><tr><td>2</td><td>1</td><td>15</td><td>···</td></tr><tr><td>3</td><td>1</td><td>02</td><td>···</td></tr><tr><td>4</td><td>0</td><td>—</td><td>···</td></tr><tr><td>5</td><td>1</td><td>2B</td><td>···</td></tr><tr><td>6</td><td>0</td><td>—</td><td>···</td></tr><tr><td>7</td><td>1</td><td>32</td><td>···</td></tr></table>

<table><tr><td>行号</td><td>有效位</td><td>标记</td><td>···</td></tr><tr><td>0</td><td>1</td><td>020</td><td>···</td></tr><tr><td>1</td><td>0</td><td>—</td><td>···</td></tr><tr><td>2</td><td>1</td><td>01D</td><td>···</td></tr><tr><td>3</td><td>1</td><td>105</td><td>···</td></tr><tr><td>4</td><td>1</td><td>064</td><td>···</td></tr><tr><td>5</td><td>1</td><td>14D</td><td>···</td></tr><tr><td>6</td><td>0</td><td>—</td><td>···</td></tr><tr><td>7</td><td>1</td><td>27A</td><td>···</td></tr></table>

请回答下列问题:

(1) 虚拟地址共几位，哪几位表示虚页号？物理地址共几位，哪几位表示页框号（物理页号）？

(2) 使用物理地址访问 Cache 时, 物理地址应划分成哪几个字段? 要求说明每个字段的位数及在物理地址中的位置。

(3) 虚拟地址 001C60H 所在的页面是否在主存中? 若在主存中, 则该虚拟地址对应的物理地址是什么? 访问该地址时是否 Cache 命中? 要求说明理由。

(4) 假定为该机配置一个四路组相联的 TLB 共可存放 8 个页表项, 若其当前内容 (十六进制) 如题下表所示, 则此时虚拟地址 024BACH 所在的页面是否存在主存中? 要求说明理由。

【2016】某计算机采用页式虚拟存储管理方式，按字节编址，虚拟地址为 32 位，物理地址为 24 位，页大小为 8 KB；TLB 采用全相联映射；Cache 数据区大小为 64 KB，按 2 路组相联方式组织，主存块大小为 64 B。存储访问过程的示意图如下。

![](images/p08_6724b63aa787184cd27db0cebd4c1184abc4d102bee0dec7028d1f4b05aaae3b.jpg)  
请回答下列问题:

(1) 图中字段 A\~G 的位数各是多少?TLB 标记字段 B 中存放的是什么信息?

(2) 将块号为 4099 的主存块装入到 Cache 中时, 所映射的 Cache 组号是多少? 对应的 H 字段内容是什么?

(3) Cache 缺失处理的时间开销大还是缺页处理的时间开销大? 为什么?

(4) 为什么 Cache 可以采用直写策略，而修改页面内容时总是采用回写策略？

【2021】假设计算机 M 的主存地址为 24 位，按字节编址；采用分页存储管理方式，虚拟地址为 30 位，页大小为 4 KB；TLB 采用 2 路组相联方式和 LRU 替换策略，共 8 组。请回答下列问题：(1) 虚拟地址中哪几位表示虚页号？哪几位表示页内地址？

(2) 已知访问 TLB 时虚页号高位部分用作 TLB 标记, 低位部分用作 TLB 组号, M 的虚拟地址中哪几位是 TLB 标记? 哪几位是 TLB 组号?

(3) 假设 TLB 初始时为空, 访问的虚页号依次为 10, 12, 16, 7, 26, 4, 12 和 20, 在此过程中, 哪一个虚页号对应的 TLB 表项被替换? 说明理由。

(4) 若将 M 中的虚拟地址位数增加到 32 位，则 TLB 表项的位数增加几位？

【2010】某计算机字长为 16 位，主存地址空间大小为 128KB，按字编址。采用单字长指令格式，指令各字段定义如下表所示。

<table><tr><td>OP</td><td>Ms</td><td>Rs</td><td>Md</td><td>Rd</td></tr><tr><td colspan="5">源操作数 目的操作数</td></tr></table>

转移指令采用相对寻址方式，相对偏移量用补码表示，寻址方式定义如下表所示。

<table><tr><td>Ms/Md</td><td>寻址方式</td><td>助记符</td><td>含义</td></tr><tr><td>000B</td><td>寄存器直接</td><td>Rn</td><td>操作数=(Rn)</td></tr><tr><td>001B</td><td>寄存器间接</td><td>(Rn)</td><td>操作数=((Rn))</td></tr><tr><td>010B</td><td>寄存器间接、自增</td><td>(Rn)+</td><td>操作数=((Rn)),(Rn)+1→Rn</td></tr><tr><td>011B</td><td>相对</td><td>D(Rn)</td><td>转移目标地址=(PC)+(Rn)</td></tr></table>

注：(X)表示存储器地址 $\mathrm{X}$ 或寄存器 $\mathrm{X}$ 的内容

请回答下列问题:

(1) 该指令系统最多可有多少条指令？该计算机最多有多少个通用寄存器？存储器地址寄存器 (MAR) 和存储器数据寄存器 (MDR) 至少各需要多少位？

(2) 转移指令的目标地址范围是多少？

(3) 若操作码0010B表示加法操作(助记符为add), 寄存器R4和R5的编号分别为100B和101B, R4的内容为1234H, R5的内容为5678H, 地址1234H中的内容为5678H, 地址5678H中的内容为1234H, 则汇编语言为“add(R4),(R5)+”（逗号前为源操作数，逗号后为目的操作数）对应的机器码是什么(用十六进制表示)? 该指令执行后, 哪些寄存器和存储单元中的内容会改变? 改变后的内容是什么?

【2021】假定计算机 M 字长为 16 位，按字节编址，连接 CPU 和主存的系统总线中地址线为 20 位、数据线为 8 位，采用 16 位定长指令字，指令格式及其说明如下：

<table><tr><td>格式</td><td>6位</td><td>2位</td><td>2位</td><td>2位</td><td>4位</td><td>指令功能或指令类型说明</td></tr><tr><td>R型</td><td>000000</td><td>rs</td><td>rt</td><td>rd</td><td>op1</td><td> $R^{\lceil ra \rceil} \leftarrow R^{\lceil r \rceil}$  op1  $R[rt]$ </td></tr><tr><td>I型</td><td>op2</td><td>rs</td><td>rt</td><td colspan="2">imm</td><td>合ACU运算、条件转移和访存操作3类指令</td></tr><tr><td>J型</td><td>op3</td><td colspan="4">target</td><td>PC的低10位←target</td></tr></table>

其中，op1 \~ op3 为操作码，rs，rt 和 rd 为通用寄存器编号，R[r] 表示寄存器 r 的内容，imm 为立即数，target 为转移目标的形式地址。请回答以下问题：

(1) ALU 的宽度是多少位? 可寻址主存空间大小为多少字节? 指令寄存器、主存地址寄存器 (MAR) 和主存数据寄存器 (MDR) 分别应有多少位?

(2) R型格式最多可定义多少种操作? I型和J型格式总共最多可定义多少种操作? 通用寄存器最多有多少个?

(3) 假定 op1 为 0010 和 0011 时, 分别表示带符号整数减法和带符号整数乘法指令, 则指令 $01 \mathrm{~B} 2 \mathrm{H}$ 的功能是什么 (参考上述指令功能说明的格式进行描述)? 若 1, 2, 3 号通用寄存器当前内容分别为 B052H, 0008H, 0020H, 则分别执行指令 $01 \mathrm{~B} 2 \mathrm{H}$ 和 $01 \mathrm{~B} 3 \mathrm{H}$ 后, 3 号通用寄存器内容各是什么? 各自结果是否溢出? .

(4) 若采用 I 型格式的访存指令中 $\mathrm{imm}$ （偏移量）为带符号整数，则地址计算时应对 $\mathrm{imm}$ 进行零扩展还是符号扩展？

(5) 无条件转移指令可以采用上述哪种指令格式？

44. (14 分) 某计算机采用 16 位定长指令字格式, 其 CPU 中有一个标志寄存器, 其中包含进位/借位标志 CF、零标志 ZF 和符号标志 NF。假定为该机设计了条件转移指令, 其格式如下:

<table><tr><td>15</td><td>11</td><td>10</td><td>9</td><td>8</td><td>7</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>C</td><td>Z</td><td>N</td></tr></table>

其中, 00000 为操作码 OP; $C 、 Z$ 和 $N$ 分别为 CF、ZF 和 NF 的对应检测位, 某检测位为 1 时表示需检测对应标志位, 需检测的标志位中只要有一个为 1 就转移, 否则不转移。例如, 若 $C = 1$ , $Z = 0$ , $N = 1$ , 则需检测 CF 和 NF 的值, 当 CF = 1 或 NF = 1 时发生转移; OFFSET 是相对偏移量, 用补码表示。转移执行时, 转移目标地址为 $(\mathrm{PC}) + 2 + 2 \times \mathrm{OFFSET}$ ; 顺序执行时, 下条指令地址为 $(\mathrm{PC}) + 2$ 。请回答下列问题。

(1) 该计算机存储器按字节编址还是按字编址? 该条件转移指令向后 (反向) 最多可跳转多少条指令?

(2) 某条件转移指令的地址为 $200 \mathrm{CH}$ , 指令内容如下图所示, 若该指令执行时 $\mathrm{CF} = 0$ , $\mathrm{ZF} = 0$ , $\mathrm{NF} = 1$ , 则该指令执行后 PC 的值是多少? 若该指令执行时 $\mathrm{CF} = 1$ , $\mathrm{ZF} = 0$ , $\mathrm{NF} = 0$ , 则该指令执行后 PC 的值又是多少? 请给出计算过程。

<table><tr><td>15</td><td>11</td><td>10</td><td>9</td><td>8</td><td>7</td><td>0</td></tr><tr><td colspan="2">0 0 0 0 0</td><td>0</td><td>1</td><td>1</td><td colspan="2">1 1 1 0 0 0 1 1</td></tr></table>

(3) 实现 “无符号数比较小于等于时转移” 功能的指令中, $C 、 Z$ 和 $N$ 应各是什么?

(4) 以下是该指令对应的数据通路示意图, 要求给出图中部件①～③的名称或功能说明。

---

<!-- 分块 09: p607-709 -->

# 408考研 Bok强化 (OS分册)

日拱一卒无有尽，功不唐捐终入海

Come on for the postgraduate
entrance examination

![](images/p09_8dfe7d49752ed72c0cf3c43ff0ce6eca82bff4a9b2bf19a539612ce6502e4815.jpg)

形如一组打包好的库函数这些函数的功能需要由OS内核来实现系统调用提供了用户程序和OS内核之间的接口应用程序通过系统调用来获得OS的服务

发生中断，必须陷入内核态由OS内核处理中断

![](images/p09_56924ab8b29888f1cbd5ec2b2a5e735c402655dc50b3b152af5d47db8c82a575.jpg)

发生异常，必须陷入内核态由OS内核处理中断

下面是在x86\_64架构上，执行read()函数时，对应的汇编代码的一种典型示例：

![](images/p09_d4ca2f06bcf344d2c1d29c44605e4b179fb138ce7f741964c27d2e3010364ddf.jpg)

1、用户代码中的 read() 只是一个库函数，并非真正的系统调用指令不会显式地出现在用户代码中，用户会以为是自己的 read() 引发了系统调用，而库函数 read() 偷偷地执行一个软中断或陷阱指令来发起真正的系统调用。

这里是一个简化的例子，主要步骤包括：

1. 准备参数：read()函数的参数被放置在适当的寄存器中。对于Linux x86\_64，文件描述符fd放在rdi，指向数据缓冲区的指针buf放在rsi，字节数nbytes放在rdx。

2. 设置系统调用号：系统调用 read 的编号（在 Linux 中通常是 0）放在 rax 寄存器。

3. 执行系统调用：syscall指令触发系统调用，内核接管，执行实际的读操作。

4. 处理返回值：系统调用执行完毕后，返回值（通常是实际读取的字节数，或者错误代码）存放在rax寄存器。

2、执行软中断/陷阱指令，可以引发自陷异常，导致 CPU 从用户态陷入到内核态。

3、内核执行完服务程序后，通过 sysret 指令修改 cpu 中的模式位，使其回到用户态。

![](images/p09_a7b8ddc012baf4e12f73f40931f9bc1f555ea9e3503c0d00c3cce7d3f751f7ee.jpg)

## 虚拟机

虚拟机上的用户程序运行在用户态，这种用户态被称为虚拟化用户态，它基本上就是用户态

应用程序

应用程序

客户机OS

应用程序

客户机OS

1型虚拟机管理程序
(具有裸金属架构的虚拟化技术)

客户机OS

VMM

硬件资源

1型VMM是唯一一个运行在内核态的OS

应用程序

应用程序

客户机OS

客户机OS

客户OS（虚拟机上的OS）以为自己运行在内核态，这种内核态叫虚拟化内核态，介于真正内核态和用户态之间

常用的VMware Workstation、Parallel desktop就是2型VMM

VMM

应用程序

主机OS
硬件资源

2型虚拟机管理程序
(具有寄居架构的虚拟化技术)

运行在两类虚拟机管理程序上的操作系统叫做客户操作系统。  
运行在底层硬件上的操作系统叫做宿主操作系统。

进程实体

代码段

相关数据

<table><tr><td colspan="3">PCB</td></tr><tr><td rowspan="2">进程标识符</td><td>外部标识符</td><td>为方便用户对进程的访问,为每个进程设置一个外部标识符,通常由字母和数字组成</td></tr><tr><td>内部标识符</td><td>为方便系统对进程的使用,在OS中又为进程设置了内部标识符,赋予每个进程唯一一个数字标识符,通常是一个进程序号</td></tr></table>

<table><tr><td rowspan="4">处理机状态</td><td colspan="2">通用寄存器</td></tr><tr><td colspan="2">PC</td></tr><tr><td colspan="2">PSW</td></tr><tr><td>堆栈指针寄存器SP</td><td>指向用户自己堆栈的指针和指向内核栈的指针</td></tr><tr><td rowspan="4">进程调度信息</td><td>进程状态</td><td>指明进程当前的状态(阻塞、就绪、运行),作为进程调度、对换的依据</td></tr><tr><td>进程优先级</td><td>描述进程使用处理机的优先级别(用一个整数表示),优先级高的优先获得处理机</td></tr><tr><td>进程调度所需的其他信息</td><td>部分进程调度算法需要知道进程已等待CPU时间总和、进程已执行时间总和等</td></tr><tr><td>事件</td><td>进程由执行状态转换为阻塞状态所等待发生的事件(阻塞的原因)</td></tr></table>

<table><tr><td rowspan="5">进程控制信息</td><td rowspan="2">程序和数据的地址</td><td>即程序和数据的内存或外存起始地址,便于该进程执行时能从PCB中快速找到程序和数据</td></tr><tr><td>页表的起始地址(最后放在寄存器一定是物理地址)</td></tr><tr><td>进程同步和通信机制</td><td>比如消息队列指针、信号量等,它们可能会全部或部分放在PCB中</td></tr><tr><td>资源清单</td><td>列出了该进程在运行期间所需的全部资源(除CPU外)</td></tr><tr><td>链接指针</td><td>给出本进程所在队列中的下一个进程的PCB起始地址</td></tr></table>

![](images/p09_11200cd7d80095ce29f1a76c0196d67e5d962d5a8b889a93de3a799213dec065.jpg)

<table><tr><td>操作系统内核区</td></tr><tr><td>用户栈(运行时创建)</td></tr><tr><td></td></tr><tr><td>共享库的存储映射区</td></tr><tr><td></td></tr><tr><td>动态生成的堆(运行时由malloc创建)</td></tr><tr><td>读/写数据段(.data\.bss)</td></tr><tr><td>只读代码段(.init\.text\.rodata)</td></tr><tr><td>未使用区</td></tr></table>

用户进程的内存映像

<table><tr><td colspan="2">进程映像(建立在虚拟存储的基础上)</td></tr><tr><td rowspan="2">操作系统内核区</td><td>将操作系统内核映射到这个区域</td></tr><tr><td>区域内容对进程不可见</td></tr><tr><td rowspan="2">共享库的存储映射区</td><td>将共享库(如动态链接库DLL)映射到进程的虚拟空间部分,使多个进程能共享同一个物理内存副本的库,节省了内存资源</td></tr><tr><td>映射区域允许进程执行库中的代码,并访问库中的数据,就像这些代码和数据是进程自己的一部分一样</td></tr><tr><td rowspan="2">代码段</td><td>程序的二进制代码</td></tr><tr><td>代码段是只读的,可被多个进程共享</td></tr><tr><td>数据段</td><td>包括全局变量和静态变量</td></tr><tr><td>PCB</td><td>放在内核区</td></tr><tr><td>堆</td><td>用来存放动态分配的变量,通过调用malloc函数动态的向高地址分配空间</td></tr><tr><td>栈</td><td>用来实现函数调用,从用户空间的最大地址向低地址方向增长</td></tr><tr><td>如何理解?</td><td>为每个进程创建巨大的、私有的虚拟内存的假象,这种地址空间的抽象让每个程序好像拥有自己的内存,而实际上操作系统秘密地让多个地址空间复用物理内存</td></tr></table>

![](images/p09_d6308cbeeee58ddc90d6119d62df96950fa29deacb3072b2f2fa5edfa7036f32.jpg)

每个线程类似于独立的进程，只有一点区别：它们共享进程的地址空间，从而能够访问相同的数据

线程只是作为独立调度和分派的单位，但是它们没有独立的地址空间，也没有掌握资源，完全依附于进程

基本概念

每个线程都有自己独立的栈和栈指针，并且线程之间没有做保护措施，每个线程的堆栈可以被其他线程读写甚至清除，由一个线程打开的文件也可以被其他线程读写

OS内核

处理机 线程1  
线程2  
线程3 进程1

用户空间

线程库

把整个线程实现部分放在用户空间中，内核看到的就是一个单线程进程

用户空间内核空间进程

1. 线程切换在用户空间实现，无需模式切换

2.每个进程可以选择自己专用的调度算法，对自己内部的线程进行调度和管理

ULT

3. ULT的实现与OS无关，因为ULT管理的代码会显式地出现在用户程序中，因此ULT甚至可以在不支持线程机制的OS平台上实现

1.内核只识别到一个进程，因此调度的对象是整个用户进程，每次只能给整个进程分配CPU，进程中只有一个线程能执行，无法发挥多处理器系统优势  
2.进程中的某个线程发起IO系统调用，会导致进程中的所有线程全部被阻塞

1. 内核可识别到内核级线程，因此调度的对象是内核级线程，在多处理机系统中，每次可以给不同的内核级线程分配CPU，提高并行度  
2. 如果用户进程中的一个线程被阻塞，内核可以调度该进程内的其他线程上处理机，或者调度其他进程的线程

1. 每次线程切换都需要CPU变态，开销较大  
2. TCB存放在内核空间中，内存占用较大

进程调度是CPU在内核态下完成的

正在执行进程执行完毕或无法继续执行

![](images/p09_9a159d4098c8ba2b7228aa941579d3d18d0b104b5e83b966919857b501ac3e16.jpg)

非抢占调度方式

正在执行的进程因提出IO请求而暂停执行

优先级高可抢占处理机

![](images/p09_714439c452d05a4967e841087415b280fecf17b207be5853621e65855c67127f.jpg)  
处理机调度目标

为了比较调度算法的性能，设计了以下几种评价标准

$$
\mathrm{CPU利用率} = \frac {\mathrm{CPU有效工作时间}}{\mathrm{CPU有效工作时间} + \mathrm{CPU空闲等待时间}}
$$

系统吞吐量：单位时间内CPU完成作业的数量  
![](images/p09_a25105efa342daee4d815f2e61b63814e39125c1f33a81d07e7d3d3b3941f82d.jpg)  
等待时间：进程等待CPU时间之和  
响应时间：从用户提交请求到系统首次产生响应所用时间

<table><tr><td colspan="2">调度算法</td></tr><tr><td rowspan="4">先来先服务FCFS</td><td>按照作业/进程到达的先后次序进行调度</td></tr><tr><td>只能是非抢占式</td></tr><tr><td>对长作业有利,对短作业不利</td></tr><tr><td>有利于CPU繁忙型作业/进程,不利于IO繁忙型作业/进程</td></tr><tr><td rowspan="5">短作业优先SJF(未说明就是非抢占式)</td><td>作业/进程越短,优先级越高,越先被调度</td></tr><tr><td>如果是抢占式SJF,作业/进程的剩余时间越短,优先级越高,越先被调度</td></tr><tr><td>平均等待时间和平均周转时间最优</td></tr><tr><td>对短作业有利,对长作业不利,甚至导致长作业饥饿</td></tr><tr><td>默认在估计运行时间相等时按照先后顺序服务</td></tr><tr><td rowspan="3">高响应比优先</td><td>响应比=(等待时间+要求服务时间)/要求服务时间</td></tr><tr><td>每次调度时选择响应比最高的作业投入运行</td></tr><tr><td>克服了长作业饥饿问题</td></tr><tr><td>优先级调度</td><td>按优先级调度</td></tr><tr><td>时间片轮转</td><td>所有就绪进程排成就绪队列,OS每隔一段时间就产生一次时钟中断,调度进程,将CPU分配给就绪队列队首进程,令其执行一个时间片</td></tr><tr><td>多级队列调度</td><td>设置多个队列,将不同类型的进程分配到不同的就绪队列,每个队列实行不同的调度算法</td></tr></table>

<table><tr><td>1级队列 → 使用CPU → 完成</td></tr><tr><td>2级队列 → 使用CPU → 完成</td></tr><tr><td>3级队列 → 使用CPU → 完成</td></tr><tr><td>多级反馈队列调度</td></tr><tr><td>结合了时间片调度和优先级调度算法,设置多个就绪队列,为每个队列赋予不同优先级</td></tr><tr><td>赋予各个队列的进程运行时间片不同,优先级越高的队列里进程的时间片越小</td></tr><tr><td>每个队列采用FCFS算法</td></tr><tr><td>仅当1~i-1级队列为空,才调度i级若CPU正在执行第i级队列中的某个进程时,有新进程进入优先级更高的队列,立即将正在执行的进程放回本级队列队尾,将CPU分配给新到的进程</td></tr></table>

![](images/p09_f414eb3c6cf5906d394e624545ef6b140cb3425f1c65dd939eb202765ec855d4.jpg)

//进程P0
flag[0]=true;    //进入区
while(flag[1]);    //进入区
critical section;  //临界区
flag[0]=false;    //退出区
remainder section; //剩余区 //进程P1
flag[1] = true;    //进入区
while (flag[0]);    //进入区
critical section;    //临界区
flag[1] = false;    //退出区
remainder section; //剩余区

先设置标志表示自己想要访问临界区，再检查对方标志，如果对方也想进入则等待，否则进入

双标志后检查

## 双方互相谦让，导致饥饿

//进程P0
flag[0]=true;
turn=1;
while(flag[1] && turn==1);
critical section;
flag[0]=false;
remainder section;

//进程P1
flag[1]=true;
turn=0;
while(flag[0] && turn==0);
critical section;
flag[1]=false;
remainder section;

## peterson

## 解决了饥饿问题

//test and set
boolean TS(boolean \*lock){
    boolean old;
    old = \*lock;
    \*lock = TRUE;
    return old;
}

do{
    ...
    while TS(&lock); /\*do skip\*/
    critical section;
    lock = FALSE;
    remainder section;
}while(TRUE);

TS可以看作一个执行过程不可分割的函数过程（原语）

## Test-and-Set指令

使用TS管理临界区，要为每个临界资源设置一个lock初值为FALSE，表示临界资源空闲，进程进入临界区之前，先用TS测试lock，如果是FALSE，则可以进入，并将TRUE值赋给lock，关闭临界资源

//swap
void swap(boolean \*a, boolean \*b){
    boolean temp;
    temp = \*a;
    \*a = \*b;
    \*b = temp;
}

do{
    key = TRUE;
    do{
    swap(&lock, &key);
    }while(key != FALSE);
    临界区操作；
    lock = FALSE;
    ...
    }while(TRUE);

## Swap指令

为每个临界资源设置一个全局布尔变量lock，初值FALSE利用上面的硬件指令完成进程互斥但是这种方法也会造成访问进程不断进行测试，处于“忙等”状态，不符合“让权等待”原则

有进程在临界区执行期间，计算机系统关中断，从而不会引发调度，也就不会有进程或线程切换

## 关中断

管程的名称 卫生间的科学高效使用管程

局部于管程内部的共享数据结构说明 马桶脏了或者正在被使用这两个布尔型

管程

对该数据结构进行操作的一组过程（或函数）比如useToilet()和cleanToilet()

对局部于管程内部的共享数据设置初始值的语句 is Occupied = false
is Dirty = false

![](images/p09_a00202d4b8b1506ac45b640a27c2b4f6f5312d2f54af95b5f73f4cfe373354c9.jpg)

![](images/p09_e128d4a5536bf111f45655ddaf820252b770986aff08a1bdc3cea56b4d05f357.jpg)  
每次只有一个进程进入管程

每次只允许一个进程在管程内执行某个内部过程。

互斥锁

一组进程中的每一个进程都在等待仅由该组进程中的其他进程才能引发的事件

死锁定义

饥饿：当等待时间(等CPU、等IO资源...)给进程的推进带来明显影响时，称发生了饥饿，饥饿不代表系统已经死锁，但至少有一进程执行被无限推迟

<table><tr><td colspan="2">死锁产生的必要条件</td></tr><tr><td>互斥条件</td><td>一段时间内,进程分配到的资源只能被自己占用,如果有其他进程此时请求该资源,则请求进程只能等待</td></tr><tr><td>请求和保持条件</td><td>进程已经保持了至少一个资源,但又提出了新的资源请求,而该资源已被其他进程占有,此时请求进程被阻塞,但是对已有资源保持不放</td></tr><tr><td>不可抢占条件</td><td>进程已获得的资源在未使用完之前不能被抢占,只能在进程使用完时由自己释放</td></tr><tr><td>循环等待条件</td><td>发生死锁时必然存在一个进程——资源的循环链,P1等P2资源,P2等P3......</td></tr></table>

<table><tr><td colspan="2">死锁的处理策略</td></tr><tr><td rowspan="2">死锁预防</td><td>通过设置某些限制条件,去破坏产生死锁四个必要条件中的一个或几个来预防产生死锁</td></tr><tr><td>破坏不剥夺</td></tr></table>

<table><tr><td rowspan="2">避免死锁</td><td rowspan="2">银行家算法</td><td>安全状态</td><td>如果系统能按某种进程推进顺序为每个进程分配其所需资源,满足每个进程对资源的最大需求,使每个进程都可顺利地完成,这样的进程推进顺序(P1,P2...Pn)称为安全序列</td></tr><tr><td>不安全状态</td><td>如果找不到安全序列,那系统此时是不安全状态,进入不安全状态就可能发生死锁(也有可能不发生),若系统处于安全状态,系统便不会进入死锁状态</td></tr></table>

2.【2011】某时刻进程的资源使用情况如下表所示：

<table><tr><td rowspan="2">进程</td><td colspan="3">已分配资源</td><td colspan="3">尚需分配</td><td colspan="3">可用资源</td></tr><tr><td> $R_1$ </td><td> $R_2$ </td><td> $R_3$ </td><td> $R_1$ </td><td> $R_2$ </td><td> $R_3$ </td><td> $R_1$ </td><td> $R_2$ </td><td> $R_3$ </td></tr><tr><td> $P_1$ </td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td rowspan="4" colspan="3">0, 2, 1</td></tr><tr><td> $P_2$ </td><td>1</td><td>2</td><td>0</td><td>1</td><td>3</td><td>2</td></tr><tr><td> $P_3$ </td><td>0</td><td>1</td><td>1</td><td>1</td><td>3</td><td>1</td></tr><tr><td> $P_4$ </td><td>0</td><td>0</td><td>1</td><td>2</td><td>0</td><td>0</td></tr></table>

此时的安全序列是()。

A. $P_{1}, P_{2}, P_{3}, P_{4}$ B. $P_{1}, P_{3}, P_{2}, P_{4}$

C. $P_{1}, P_{4}, P_{3}, P_{2}$ D. 不存在

<table><tr><td rowspan="2">检测死锁</td><td rowspan="2">资源分配图</td><td>进程画圆圈,资源画方框里的圆圈</td></tr><tr><td>若能把图中所有的边都消除,则称该图是可完全简化的,如果该图是不可完全简化的,则此时处于死锁状态</td></tr><tr><td rowspan="3">解除死锁</td><td colspan="2">资源剥夺法</td></tr><tr><td colspan="2">撤销进程法</td></tr><tr><td colspan="2">进程回退法</td></tr></table>

---互斥关系---
进程A    进程B
P(互斥信号量); P(互斥信号量);
临界区    临界区
V(互斥信号量); V(互斥信号量);

先A后B
---同步关系---
进程A    进程B
操作    P(同步信号量);
V(同步信号量); 操作

semaphore rw=1; //实现写者和其他人的互斥

int count=0; //记录一下当前读者数量，不为0就不准写者进

<table><tr><td colspan="4">读者-写者</td></tr><tr><td rowspan="4">规定</td><td colspan="3">允许多个读者可以同时对文件进行读操作</td></tr><tr><td colspan="3">只允许一个写者往文件中写信息</td></tr><tr><td colspan="3">任意一个写者在完成写操作之前不允许其他读者或写者工作</td></tr><tr><td colspan="3">写者执行写操作前，应让已有读者和写者全部退出</td></tr><tr><td rowspan="4">互斥关系</td><td>写者和读者写者都互斥</td><td colspan="2">rw=1</td></tr><tr><td rowspan="2">读者之间不互斥，但读者走完了才能让写者进入，所以需要计数器count来记录读者数量</td><td>count不必是信号量，因为不需要排队，也不限制读者上限</td><td>count=0</td></tr><tr><td>对count的访问必须互斥，否则可能有多个读者同时修改count，造成结果错误</td><td>mutex=1</td></tr><tr><td>相对写优先</td><td colspan="2">w=1</td></tr></table>

semaphore mutex=1; //用来实现互斥访问count  
semaphore rw=1; //实现写者和其他人的互斥  
int count=0; //记录一下当前读者数量，不为0就不准写者进  
semaphore w=1; //实现写者公平排队

<table><tr><td>writer(){
while(1){
P(w);
P(rw);
writing;
V(rw);
V(w);
}
}</td><td>reader(){
while(1){
P(w);
P(mutex);
if(count==0){
P(rw);
}
count++;
V(mutex);
V(w);
reading;
P(mutex);
count--
if(count==0){
V(rw);
}
V(mutex);
}
}</td></tr></table>

```txt
semaphore count=4;//限制只有n-1个哲学家就餐
semaphore chopsticks[5]={1,1,1,1,1};
philosopher () {//第i个哲学家
    while(1){
    P(count);//来的慢的哲学家暂时吃不到饭
    P(chopsticks[i]);//先拿左边筷子
    p(chopsticks[(i+1)%5]);//再拿右边筷子
    eat
    V(chopsticks[i]);//放下左边筷子
    V(chopsticks[(i+1)%5]);//放下右边筷子
    V(count);//就餐结束
    }
}

semaphore chopsticks[5]={1,1,1,1,1};//初始化五根筷子
semaphore mutex=1;//筷子同时可用时才会拿
Pi(){
    while(1){
    P(mutex);//取筷子之前P互斥信号量，取不到筷子后面人也别取了
    P(chopstick[i]);//取左筷子
    P(chopstick[(i+1)%5]);//取右筷子
    V(mutex);//释放互斥信号量
    eat;
    V(chopstick[i]);//释放左筷子
    V(chopstick[(i+1)%5]);//释放右筷子
    think;
    }
}

semaphore chopsticks[5]={1,1,1,1,1};
philosopher () {//第i个哲学家
while(1){
    if(i%2==0){
    P(chopsticks[(i+1)%5]);//偶数位的哲学家拿右边的筷子
    P(chopsticks[i]);
    eat
    V(chopsticks[i]);
    V(chopsticks[(i+1)%5]);
    }
    if(i%2==1){
    P(chopsticks[i]);//奇数位的哲学家拿左边的筷子
    P(chopsticks[(i+1)%5]);
    eat
    V(chopsticks[i]);
    V(chopsticks[(i+1)%5]); } }
}
```

装入和链接

<table><tr><td colspan="2">装入</td></tr><tr><td rowspan="3">绝对装入</td><td>事先知道程序将驻留在内存的什么位置</td></tr><tr><td>程序中的虚拟地址和实际物理地址完全相同</td></tr><tr><td>只适用于单道程序环境</td></tr><tr><td rowspan="4">可重定位装入(静态地址重定位)</td><td>根据内存当前的情况,将装入模块装入到内存的适当位置</td></tr><tr><td>装入时对地址进行重定位,即完成虚拟地址到物理地址的映射</td></tr><tr><td>地址变换在装入时一次性完成,以后不再改变,因此程序运行时不能在内存中移动位置,也就是说静态重定位就是给没有对换功能的存储系统准备的</td></tr><tr><td>没有对换功能的内存管理方式采用静态重定位</td></tr><tr><td rowspan="4">动态运行时装入(动态地址重定位)</td><td>在程序执行过程中进行地址变换,每次访问存储单元时才将虚拟地址转换为物理地址</td></tr><tr><td>为了使地址转换不影响指令的执行速度,需要重定位寄存器的支持</td></tr><tr><td>程序在内存中不必是连续的,一个程序可分为若干个目标模块,分别装入不相邻的存储区域</td></tr><tr><td>请求分页、动态分区分配(紧凑技术)采用动态重定位</td></tr></table>

链接（linking）是将各种代码和数据片段收集并组合成为一个单一文件的过程，这个文件可被加载（复制）到内存并执行。链接可以执行于编译时（compile time），也就是在源代码被翻译成机器代码时；也可以执行于加载时（load time），也就是在程序被加载器（loader）加载到内存并执行时；甚至执行于运行时（runtime），也就是由应用程序来执行。在早期的计算机系统中，链接是手动执行的。在现代系统中，链接是由叫做链接器（linker）的程序自动执行的。

库的情景。然而，应用程序还可能在它运行时要求动态链接器加载和链接某个共享库，而无需在编译时将那些库链接到应用中。

## 2. 装入时动态链接(Load-time Dynamic Linking)

这是指将用户源程序编译后所得到的一组目标模块，在装入内存时，采用边装入边链接的链接方式。即在装入一个目标模块时，若发生一个外部模块调用事件，将引起装入程序去找出相应的外部目标模块，并将它装入内存，还要按照图 4-4 所示的方式修改目标模块中的相对地址。装入时动态链接方式有以下优点：

<table><tr><td colspan="3">链接</td></tr><tr><td>静态链接</td><td colspan="2">在程序运行之前,先将各目标模块及它们所需的库函数,链接成一个完整的装入模块,以后不再拆开</td></tr><tr><td>装入时动态链接</td><td>将用户源程序编译后所得到的一组目标模块,在装入内存时,采用边装入边链接的链接方式</td><td>到底是全部调入还是根据调用情况调入?压根不是重点啊,别纠结了😊</td></tr><tr><td>运行时动态链接</td><td colspan="2">在程序执行中根据需要动态地将库函数加载到内存中和目标模块进行链接</td></tr></table>

单道程序环境

内存分为系统区和用户区

单一连续分配

用户区被一道用户程序独占

把整个用户空间分成几个固定大小区域，每个分区只装一个作业

固定分区分配

<table><tr><td>分区号</td><td>大小/KB</td><td>起始地址/KB</td><td>状态</td></tr><tr><td>1</td><td>1</td><td>20</td><td>已分配</td></tr><tr><td>2</td><td>4</td><td>21</td><td>已分配</td></tr><tr><td>3</td><td>32</td><td>25</td><td>已分配</td></tr></table>

分区使用表，按分区大小排队，各表项包括对应分区的起始地址、大小、状态

<table><tr><td>分区号</td><td>分区大小(KB)</td><td>分区始址</td><td>状态</td></tr><tr><td>1</td><td>50</td><td>85</td><td>空闲</td></tr><tr><td>2</td><td>32</td><td>155</td><td>空闲</td></tr><tr><td>3</td><td>70</td><td>275</td><td>空闲</td></tr><tr><td>4</td><td>60</td><td>532</td><td>空闲</td></tr><tr><td>5</td><td>...</td><td>...</td><td>...</td></tr><tr><td colspan="4">空闲分区表</td></tr></table>

![](images/p09_10077aca36eaa0a13953a8aaa70beb7522f5f830f997055f642430426f702370.jpg)

<table><tr><td rowspan="2">紧凑技术</td><td colspan="2">为了整合外部碎片,动态分区分配必须配合紧凑技术</td></tr><tr><td colspan="2">需要动态重定位寄存器的支持</td></tr><tr><td rowspan="2">分区的分配和回收</td><td>分配</td><td>根据系统的分配算法,找到空闲分区表中对应的分区,如果进程需要空间&lt;空闲分区空间,则把空闲分区分割后,多余的空闲空间留在空闲分区表中,根据需求排序,其余的分配给发出申请的进程</td></tr><tr><td>回收</td><td>进程运行完毕释放内存时,系统根据回收区的首址,从空闲表中找到对应插入点,根据情况选择是否与其他空闲分区合并</td></tr></table>

![](images/p09_76a56752e4295511bc1bafa11da3093333056fe18c3cf83937377f29da0f7559.jpg)

<table><tr><td colspan="2">分段</td></tr><tr><td colspan="2">从程序员的角度提出,为了方便编程,可将进程按照逻辑分段(段的大小不一致),不对主存做任何划分!!!!</td></tr><tr><td>我怎么知道哪个段调入到主存的哪里了?</td><td>段号 段长 基址0 A 40K1 B 60K2 C 120K3 D 50K4 E 299K段表段表</td></tr><tr><td colspan="2">地址结构</td></tr></table>

![](images/p09_fa1a0601dcae633826c71686fee87e6947234f99d43fedbc3fef3e1448c00aa9.jpg)

![](images/p09_5b0a936dd1b8e78fde6eaa2334aa9ff662e6a450236ab1b89f41548d17cc3322.jpg)

<table><tr><td colspan="3">段页式</td></tr><tr><td colspan="3">先把用户程序分成段,再把每个段分成页,并为每个段赋予一个段名,主存则划分页框</td></tr><tr><td colspan="3">地址结构</td></tr><tr><td rowspan="2">我怎么知道哪个段调入到哪个页框去了?</td><td colspan="2">每个进程建立一张段表,每个段对应一个段表项,段表项至少包括段号、页表长度、页表始址</td></tr><tr><td colspan="2">每个段有一张页表,每个页表项至少包括页号和页框号</td></tr></table>

<table><tr><td colspan="2">页、页框、页表、页表项</td></tr><tr><td>页与页框</td><td>页=页框</td></tr><tr><td rowspan="2">页与页表项</td><td>页表项保存的是页号到页框号的映射</td></tr><tr><td>一个进程有多少页,页表里就有多少个页表项</td></tr><tr><td>页表与页表项</td><td>页表由页表项组成</td></tr><tr><td rowspan="2">页表与页框</td><td>页表放在主存内核区,因为主存被划分为页框,因此页表就在页框里</td></tr><tr><td>普通页表可以占多个页框多级页表的每个页表最多只能占一个页框</td></tr><tr><td colspan="2">多级页表</td></tr><tr><td>构造</td><td>将页表(二级页表)分页,离散的存放在内存里,再来一张表(一级页表、顶级页表、页目录)记录它们的位置</td></tr><tr><td rowspan="2">特点</td><td>多级页表的每个页表最多都只能占一个页框</td></tr><tr><td>顶级页表的页表项个数=二级页表的个数</td></tr></table>

<table><tr><td>页目录号</td><td>页号</td><td>页内偏移</td></tr></table>

页目录号+页号就是划分多级页表前的虚页号

<table><tr><td rowspan="5">地址结构</td><td>根据页目录号字段确定顶级页表中的表项
这个表项存放了二级页表所在页框号</td></tr><tr><td>根据页号字段确定二级页表中的表项
这个表项存放了要找的页所在的页框号</td></tr><tr><td>将页框号拼上页内偏移字段即可得到物理地址</td></tr><tr><td>页目录号有n位,则页目录有2^n个表项</td></tr><tr><td>页号有n位,则每张二级页表有2^n个表项</td></tr></table>

<table><tr><td colspan="3">碎片问题</td></tr><tr><td rowspan="6">内部碎片</td><td>定义</td><td>给进程分的空间&gt;进程需要的空间</td></tr><tr><td rowspan="3">常见于</td><td>基本分页</td></tr><tr><td>单一连续分配</td></tr><tr><td>固定分区分配</td></tr><tr><td rowspan="2">不会产生内部碎片</td><td>基本分段</td></tr><tr><td>动态分区分配(有可能产生,但可能性较小)</td></tr><tr><td rowspan="4">外部碎片</td><td colspan="2">内存中因为太小没办法分配出去的空间</td></tr><tr><td>常见于</td><td>动态分区分配</td></tr><tr><td rowspan="2">不会产生内部碎片</td><td>基本分页</td></tr><tr><td>固定分区分配</td></tr></table>

<table><tr><td colspan="2">内存分配</td></tr><tr><td>固定分配</td><td>为每个进程分配固定数目的物理块,进程运行期间不再改变</td></tr><tr><td>可变分配</td><td>先为每个进程分配一些物理块,运行期间可以根据情况增加减少</td></tr><tr><td>局部置换</td><td>如果进程在运行中发现了缺页,只能从分配给该进程的n个页框中选择一页换出再调入一页,这样来保证分配给该进程的内存空间不变</td></tr><tr><td>全局置换</td><td>如果进程运行过程中发现缺页,OS会在空闲页框中取出一块分配给该进程,这种策略下凡产生缺页的进程都会获得新的页框,空闲页框队列中的页框用完时OS才能从内存中选择一页调出,被选择调出的页可能是任何一个进程的,被选中的进程拥有的页框会减少</td></tr></table>

![](images/p09_0dc4ba5fc71e771633c6431431bf2b09aee3cb53f9dc403d893795916a6136e9.jpg)

<table><tr><td colspan="2">调页</td></tr><tr><td rowspan="2">对换区</td><td>对换区通常用连续分配方式组织磁盘块,因此读写速度更快</td></tr><tr><td>若对换区空间足够,所需页面将从对换区调入,在进程运行前需将与该进程有关的文件从文件区拷贝到对换区</td></tr><tr><td rowspan="2">文件区</td><td>文件区通常用离散分配方式组织磁盘块,因此读写速度更慢</td></tr><tr><td>若系统缺少足够的对换区空间,凡是不会被修改的文件都直接从文件区调入,这样换出的时候不用写回磁盘,而对于可能被修改的部分换出的时候调到对换区,以后需要再从对换区调入</td></tr><tr><td rowspan="3">UNIX方式</td><td>凡是未运行过的页面都从文件区调入</td></tr><tr><td>运行过被换出的页面放在对换区,下次从对换区调入</td></tr><tr><td>允许页面共享,进程请求的页面可能已被其他进程调入内存,此时就无需从对换区调入</td></tr><tr><td colspan="2">页面置换算法</td></tr><tr><td rowspan="2">最佳OPT置换算法</td><td>活在理论里的算法,每次选择未来最长时间不会被访问的页面进行淘汰</td></tr><tr><td>因为无法预知未来,所以暂时无法实现</td></tr><tr><td rowspan="2">先进先出FIFO置换算法</td><td>每次淘汰在内存里驻留最久的页面</td></tr><tr><td>FIFO算法可能发生Belady异常(为进程分配的物理块增多,缺页次数不减反增的异常现象)</td></tr><tr><td>最近最久未使用LRU置换算法</td><td>因为无法预测未来页面的使用情况,所以只能用过去的情况作未来情况的近似,LRU算法就是每次选择最近最久未被使用的页面淘汰</td></tr><tr><td rowspan="3">时钟CLOCK置换算法</td><td>给所有页面设置访问位,将内存中的所有页链接成一个循环队列,绕圈检查</td></tr><tr><td>访问位=0则换出
访问位=1则置0后扫描下一页</td></tr><tr><td>某一页被替换时,指针会指向被替换页面的下一页
(所以不是每次淘汰都重新从队头开始扫描)</td></tr></table>

(1) 从指针所指示的当前位置开始，扫描循环队列，寻找 A=0 且 M=0 的第一类页面，将所遇到的第一个页面作为所选中的淘汰页。在第一次扫描期间不改变访问位 A。

(2) 如果第一步失败, 即查找一轮后未遇到第一类页面, 则开始第二轮扫描, 寻找 $A = 0$ 且 $\mathbf{M} = 1$ 的第二类页面, 将所遇到的第一个这类页面作为淘汰页。在第二轮扫描期间, 将所有扫描过的页面的访问位都置 0 。

(3) 如果第二步也失败，亦即未找到第二类页面，则将指针返回到开始的位置，并将所有的访问位复 0。然后重复第一步，即寻找 A=0 且 M=0 的第一类页面，如果仍失败，必要时再重复第二步，寻找 A=0 且 M=1 的第二类页面，此时就一定能找到被淘汰的页。

<table><tr><td rowspan="2">改进型CLOCK置换算法</td><td>(访问位,修改位)</td></tr><tr><td>淘汰优先级: (0, 0) &gt; (0, 1) &gt; (1, 0) &gt; (1, 1)</td></tr></table>

页面置换过程中，刚刚换出的页面马上又要换入内存，刚刚换入的页面马上又要换出内存，这种频繁的页面调度称抖动

## 抖动

根本原因是分配给每个进程的物理块太少，已经不能满足进程正常运行的基本要求，每个进程运行时频繁的页面调度导致CPU利用率急剧下降

某进程对页面访问次序如下：4,5 8,3,4,7,8,4,8,7,7,5,4,7 4,8
t1 t2

假设工作集窗口尺寸为3，t1时刻工作集为{4,3,8}，t2时刻工作集为{7,4,5}  
假设工作集窗口尺寸为4，t1时刻工作集为{4,3,8,5}，t2时刻工作集为{7,4,5}

应用会把工作集窗口设置的很大，局部性好的程序工作集会比工作集窗口小很多驻留集的大小不能小于工作集

某段时间间隔内，进程要访问的页面集合

工作集与驻留集工作集驻留集

给进程分配物理块的多少

<table><tr><td colspan="2">文件的逻辑结构</td></tr><tr><td>顺序文件</td><td>有一系列记录按某种顺序排列的文件,其中的记录可以是定长或变长记录</td></tr><tr><td colspan="2"><img src="images/p09_842cba4984b833181becb7da8eb43dc177db73886c96005df732ebac6869d3b7.jpg"/></td></tr><tr><td>索引文件</td><td>为可变长记录文件建立一张索引表,为每个记录设置一个表项,来加速对记录的检索速度</td></tr><tr><td rowspan="3">关键字 逻辑地址 <img src="images/p09_937bb5c5d9c95ce61657db9e07e949faf56897e406b93e3dc276280efd8e5425.jpg"/></td><td>姓名 居住地</td></tr><tr><td>Beokayy 麦当劳</td></tr><tr><td>Bang Bangkok</td></tr><tr><td>Beokayy m0</td><td>Jimmy Albuquerque</td></tr><tr><td>Jimmy m1</td><td>McGill Albuquerque</td></tr><tr><td>McGill m2</td><td>Mike Los Santos</td></tr><tr><td>... ...</td><td>... ...</td></tr><tr><td>索引表</td><td>逻辑文件</td></tr><tr><td>索引顺序文件</td><td>顺序文件和索引文件结合的产物,为每个文件建立一张索引表时,不是为每一个记录建立一个索引表项,而是为一组记录中的第一个记录建立一个索引表项</td></tr><tr><td colspan="2">文件的物理结构</td></tr><tr><td>连续分配</td><td>要求为每一个文件分配一组相邻接的盘块,这样所形成的文件结构称为顺序文件结构,此时的物理文件称为顺序文件</td></tr><tr><td>count0 1 2 34 5 6 78 9 10 1112 13 14 1516 17 18 1920 21 22 2324 25 26 27list28 29 30 3132 33 34 35</td><td>目录file start length count 0 2 tr 14 3 mail 19 3 list 28 3 f 6 2</td></tr></table>

<table><tr><td>把用于链接文件各物理块的指针显式地存放在内存的一张链接表中。这张表叫文件分配表 FAT,整个磁盘中仅设置一张。表的序号是物理盘块号,从 0 到 N-1.每个表项中存放链接指针(下一个盘块号)。</td></tr></table>

<table><tr><td>隐式链接</td><td>文件目录的每个目录项中,都必须含有指向链接文件第一个盘块和最后一个盘块的指针。在每个盘块中都含有一个指向下一个盘块的指针</td></tr></table>

![](images/p09_e5158dbf3932bfaaf3ff07d0ba3b9290529ec0131d7a815a681ff59fdf45ab4f.jpg)

目录

<table><tr><td>file</td><td>index block</td></tr><tr><td>jeep</td><td>9</td></tr></table>

<table><tr><td>file</td><td>index block</td></tr><tr><td>jeep</td><td>9</td></tr></table>

0 1 2 3

4□ 5□ 6□ 7□

8 9 10 11

12□13□14□15□

16 17 18 19

20□21□22□23□

24 25 26 27

28□29□30□31□

32□33□34□35□

打开某个文件的时候只要把对应盘块的编号调入内存就可以了，不需要把整个 FAT 调入内存。所以应该把每个文件的所有盘块号集中的放在一起，这就是索引分配的思想。为每个文件分配一个索引块(表)，将分配给该文件的所有盘块号都记录在该索引块

## 目录

0 1 2 3

4 5 6 7

8 9 10 11

12□13□14□15□

16 17 18 19

20 21 22 23

文件太大，索引块太多的时候，应该为这些索引块再建立一级索引，称主索引，这样就形成了二级索引分配方式。

![](images/p09_be473f650b8a8276bff93b5afaef9d14d4dadabd65099966aca79523b6077c49.jpg)

## 外存管理

空闲表法  
属于连续分配方式，和内存的动态分配方式差不多，为每个文件分配一块连续的存储空间，再为所有外存的空闲区域建立一张空闲表

<table><tr><td>序号</td><td>第一空闲盘块号</td><td>空闲盘块数</td></tr><tr><td>1</td><td>2</td><td>4</td></tr><tr><td>2</td><td>9</td><td>3</td></tr><tr><td>3</td><td>15</td><td>5</td></tr><tr><td>4</td><td>...</td><td>...</td></tr></table>

空闲链表法

将所有空闲盘区拉成一条空闲链，根据构成链条元素，分成空闲盘块链和空闲盘区链

空闲盘块链

![](images/p09_4e25dfdde800bdb86b4eda529d99a346d6c9331c17e1e5d2e18925230c6e8ed3.jpg)

![](images/p09_200b9b2a9f1cfa03acf346af4bfa2b340b823bc7052fcd1e91a61ba193dc9aeb.jpg)  
位示图法

## 外存管理

利用二进制的0表示盘块空闲，1表示盘块已分配(反着也行)，这样所有盘块对应的比特构成一个集合，叫做位示图

$$
\begin{array}{c c c c} 1 & 1 & 0 & 0 \\ 0 & 0 & 1 & 1 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 1 \\ 1 & 0 & 0 & 1 \\ 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 1 & 1 & 1 & 0 \\ 0 & 0 & 0 & 0 \end{array}
$$

对应位示图

{空闲表法
空闲链表法
成组链接法 盘块情况

![](images/p09_44c4f10434c1ad24b7953689d3ac9a5a7026c2c7f37706a7db20864e9e703241.jpg)

空闲盘块号栈中存放了本栈中空闲盘块的数量

栈底记录的是下一个这样的一组数据所在的盘块号

栈底如果是0，就是空闲盘块链的结束标志

栈中除了栈底记录的是空闲盘块号栈

其他记录的都是空闲的盘块

栈是临界资源，需要互斥访问

分配盘块时，从栈顶取出空闲盘块号分给用户，然后栈顶指针向下移动一位，记

录空闲盘块的数量减1，若已经到了栈底，就把记录的下一个空闲盘块号栈所在的

块调入内存，并把原栈底对应盘块分配出去

回收同理，若栈满则存入盘块，再找新盘块作为栈底

注：FAT 也可以用于空闲空间管理

<table><tr><td colspan="4">目录</td></tr><tr><td rowspan="3">FCB</td><td>基本信息</td><td colspan="2">文件名、文件物理位置、文件逻辑结构、文件物理结构等</td></tr><tr><td>存取控制信息</td><td colspan="2">文件主和各个用户的的存取权限</td></tr><tr><td>使用信息</td><td colspan="2">文件的建立时间、上一次修改的时间、当前使用信息</td></tr><tr><td colspan="4">索引节点inode</td></tr><tr><td rowspan="7">磁盘inode</td><td colspan="2">文件物理地址</td><td>也就是直接索引地址项、一级间址地址项等</td></tr><tr><td colspan="2">文件链接计数</td><td>指向该文件的文件名的数量</td></tr><tr><td colspan="3">文件主标识</td></tr><tr><td colspan="3">文件类型</td></tr><tr><td colspan="3">文件存取权限</td></tr><tr><td colspan="3">文件长度</td></tr><tr><td colspan="3">文件存取时间</td></tr><tr><td rowspan="6">内存inode又添加了</td><td colspan="3">内存索引节点编号</td></tr><tr><td rowspan="2">访问计数</td><td colspan="2">当前正在使用该 inode 的引用数量</td></tr><tr><td colspan="2">进程A和进程B打开文件1,文件1的访问计数=2</td></tr><tr><td colspan="3">状态</td></tr><tr><td colspan="3">逻辑设备号</td></tr><tr><td colspan="3">链接指针</td></tr></table>

<table><tr><td colspan="2">文件共享</td></tr><tr><td rowspan="2">硬链接</td><td>硬链接++则count++</td></tr><tr><td>硬链接--则count--</td></tr></table>

![](images/p09_6d496429bc312ac6489bdb88033d34068553a4332392a2475d79762b97f691b6.jpg)

<table><tr><td rowspan="2">软链接</td><td>软链接增加，软链接创建的link文件对应的新inode的count恒为1</td></tr><tr><td>因为软链接只是一个独立的文件，默认情况下不会有其他硬链接指向它的inode，也很少考虑删除软链接</td></tr></table>

![](images/p09_399b4e1bab89b2ba7259816a805114bedf40f83a88b2163f097a13053fb4a42d.jpg)

文件物理结构的优缺点对比

支持随机访问磁盘块

磁盘读写速度最快，因为文件占用的盘块会处于一条或几条相邻的磁道上，磁头寻道时间最少

连续分配 (顺序表)

必须提供连续可用的磁盘块，容易产生外部碎片

必须事先知道文件的长度

插入和删除记录很麻烦

不适合会动态增长的文件

消除了磁盘的外部碎片，提高了外存利用率

插入、删除和修改记录的操作都非常容易

能适应文件的动态增长，无需事先知道文件的大小

隐式链接

不支持随机访问，只能顺序访问（遍历）

可靠性差，如果一个链接指针出问题，整个链都会断

链接分配（单链表）

支持顺序访问（遍历）和随机访问（通过遍历FAT表查找第i块，不需要访问前i-1块）

FAT在系统启动时就被读入内存，检索也是在内存中进行的，减少了访问磁盘的次数

显式链接

需要占用一些内存空间

支持随机访问（索引块的第i个条目即为文件第i个块）

不会产生外部碎片

索引块增加了额外的存储空间开销

索引分配

每个文件必须有一个索引块，文件很小时，索引块里没多少信息，索引块空间利用率低，文件很大的时候又要占用几个索引块，此时可用链指针将索引块连起来，但很低效

<table><tr><td colspan="2">常见系统调用</td></tr><tr><td rowspan="3">open(pathname,flags,mode)</td><td>pathname:要打开或创建的文件的路径</td></tr><tr><td>flags:控制文件打开模式的标志,如R(只读),W(只写)</td></tr><tr><td>mode:如果创建新文件,需指定文件的访问权限</td></tr><tr><td rowspan="3">read(fd,buf,count)/write(fd,buf,count)</td><td>fd:文件描述符,指向由`open()`打开的文件</td></tr><tr><td>buf:数据读取后存储的缓冲区指针</td></tr><tr><td>count:要读取的字节数</td></tr><tr><td>close(fd)</td><td>fd:文件描述符,指向由open()打开的文件</td></tr><tr><td colspan="2">打开文件表</td></tr><tr><td rowspan="4">系统打开文件表</td><td>整个系统只有一张,记录所有打开文件的情况</td></tr><tr><td>表项中包含文件的属性(文件物理地址等)</td></tr><tr><td>在OS导论中,文件第一次被打开时,会在系统打开文件表建立表项,后续如果再次被别的进程打开不再重复建立</td></tr><tr><td>在linux/unix中,每次使用open()都会在系统打开文件表建立一个表项</td></tr><tr><td rowspan="2">用户/进程打开文件表</td><td>每个进程一张,记录该进程打开文件的情况</td></tr><tr><td>表项中包含文件描述符、指向系统文件打开表表项的指针、进程对文件的读写指针等</td></tr></table>

![](images/p09_b326224328e705effb56df43034f0d4f472a3d176a93a29da62096ad86a27c65.jpg)

## 计算最大文件

1、直接索引地址项：直接索引的个数\*磁盘块大小

2、一级间址地址项：一级间址的个数\*（磁盘块大小/地址项大小）\*磁盘块大小

3、二级间址地址项：一级间址的个数\*（磁盘块大小/地址项大小）\*（磁盘块大小/地址项大小）\*磁盘块大小

4、inode决定文件个数上限，即便磁盘容量再大，文件个数的上限也由inode个数决定

<table><tr><td colspan="2">文件操作</td></tr><tr><td>创建文件</td><td>为新文件分配必要的外存空间,并且在文件目录中建立一个目录项,目录项中记录新文件的文件名、外存地址等</td></tr><tr><td>删除文件</td><td>从目录中找到要删除文件的目录项,使之成为空项,然后回收该文件占用存储空间</td></tr><tr><td>打开文件</td><td>将指定文件的属性从外存拷贝到内存系统打开文件表的一个表目中,用户可通过该连接直接得到文件信息,避免再次通过目录检索文件,用户不再需要文件时再用“关闭”系统调用关闭此文件,OS将其从打开文件表中删除</td></tr><tr><td>读文件</td><td>根据文件描述符查找用户打开文件表,再从系统打开文件表中找到被读文件在外存中的位置</td></tr><tr><td>写文件</td><td>根据文件描述符查找用户打开文件表,再从系统打开文件表中找到被写文件在外存中的位置</td></tr><tr><td>设置文件读写位置</td><td>上面两个读写操作只提供了对文件顺序存取的手段,每次只能从开始的一端读写,本操作可以设置读写指针的位置,读写文件时就不再每次从头开始</td></tr><tr><td colspan="2">组成</td></tr><tr><td>输入缓冲区和输出缓冲区</td><td>是在内存中开辟的两个缓冲区,用来暂存输入设备传入的数据和从输出井准备传给输出设备的数据</td></tr><tr><td rowspan="3">输入进程和输出进程</td><td>输入进程也称为预输入进程,模拟脱机输入时的外围控制机,将用户要求的数据从输入设备送到输入缓冲区,再存放到输入井</td></tr><tr><td>CPU需要输入设备时,直接从输入井读入内存</td></tr><tr><td>输出进程也称缓输出进程,用于模拟脱机输出时的外围控制机,把数据从内存传送并存放在输出井,输出设备空闲时再从输出井经过缓冲区输出到输出设备控制作业和磁盘井之间的信息交换,作业执行过程中发出输入输出请求时,操作系统调用井管理程序,控制信息输入输出</td></tr><tr><td>井管理程序</td><td></td></tr><tr><td rowspan="4">输入井和输出井</td><td>是在磁盘上开辟出来的两个存储区域,输入井模拟脱机输入时的磁盘,用来收容IO设备输入的数据</td></tr><tr><td>输出井模拟脱机输出时的磁盘,收容用户程序的输出数据</td></tr><tr><td>输入输出井中的数据一般以文件的形式组织管理,把这些文件称为井文件</td></tr><tr><td>一个文件仅存放某一个进程的输入或输出数据,所有进程的数据输入文件连接成一个输入队列,输出同理</td></tr><tr><td rowspan="3">特点</td><td>提高了IO速度</td></tr><tr><td>把独占设备改造成共享设备</td></tr><tr><td>实现了虚拟设备功能</td></tr></table>

提高了IO速度

把独占设备改造成共享设备

实现了虚拟设备功能

就把它理解成按不同设备类型分出的不同的IO系统调用。

![](images/p09_4210252c4dd13e3f0aa1944f5b6b9dd3231c33cb1b2a66cb808642170d3bb3c2.jpg)

<table><tr><td colspan="3">计组学过的三种IO控制方式</td></tr><tr><td rowspan="3">内核缓冲区</td><td>提前读</td><td>比请求更多地读取磁盘上的数据,保存在缓冲区,以备程序后续使用</td></tr><tr><td>延迟写</td><td>不会直接把数据写入到磁盘文件中,而仅仅是写入到缓冲区中,如果当前进程或其他进程再次访问该数据时,内核可以从直接从缓冲区中提供更新的文件数据</td></tr><tr><td>目的</td><td>减少io次数</td></tr><tr><td rowspan="3">用户缓冲区</td><td>提前读</td><td>从内核缓冲区拷贝比请求更多的数据,保存在用户缓冲区,以备程序后续使用</td></tr><tr><td>延迟写</td><td>不会把数据写入到内核缓冲区,而仅仅是写入到用户缓冲区中,如果当前进程或其他进程再次访问该数据时,可以从直接从用户缓冲区中提供更新的文件数据</td></tr><tr><td>目的</td><td>减少cpu变态次数</td></tr></table>

<table><tr><td>逻辑设备名</td><td>物理设备名</td><td>驱动程序入口地址</td></tr><tr><td>/dev/tty</td><td>3</td><td>1024</td></tr><tr><td>/dev/printer</td><td>5</td><td>2046</td></tr><tr><td colspan="3">...</td></tr></table>

## 设备的分配与回收

系统设备表SDT

设备类  
设备标识符  
DCT  
驱动程序入口

表目i

根据请求中物理设备名查找系统设备表SDT在SDT中找到该设备的DCT

控制器控制表COCT

控制器标识符:controllerid
控制器状态：忙/闲

与控制器连接的通道表指针
控制器队列的队首指针
控制器队列的队尾指针

申请设备的进程

从COCT的状态字段知道该控制器是否忙碌忙则将进程PCB挂在队尾否则把该控制器分配给进程

## 设备控制表DCT

DCTi

设备类型：type  
设备标识符:deviceid  
设备状态：忙/闲  
指向控制器表的指针  
重复执行次数或时间  
设备队列的队首指针

检查该设备是否在忙
忙则利用设备队列排队
不忙则根据安全性选择分配
或在设备队列中排队
假设成功分配到设备，
则顺着指针找到COCT

1、整个系统设置一张 LUT，记录所有进程的分配情况，这样就不能有相同的逻辑设备名，多用户环境下难以做到。  
2、每个用户设置一张 LUT，用户登陆时就为用户建立一个进程，同时建立LUT，并放入PCB中。

![](images/p09_b44d84b15b0d51321745c6ca3953c9d720e3db5a06fa748bd0a80fb643e2c482.jpg)

## 设备驱动程序

接受上层软件发来的命令和参数，转换为与设备相关的底层操作序列(如逻辑盘块号转换为磁盘的磁道号、扇区号)

检查用户IO请求的合法性，了解IO设备的工作状态，传递与IO设备操作有关的参数，设置设备的工作方式

功能

发出IO命令，如果设备空闲则启动IO设备，设备忙碌则将请求者的请求挂在队列等待

及时响应由设备控制器发来的中断请求，根据其中断类型，调用相应的中断处理程序进行处理

## 特点

驱动程序是实现在与设备无关的软件和设备控制器之间通信和转换的程序，它将抽象的IO请求转换成具体的IO操作后传送给控制器，又把控制器中记录的设备状态和IO操作完成情况反映给请求IO的进程

驱动程序与设备控制器和IO设备的硬件特性紧密相关，不同的设备要配置不同的驱动程序。但可以为相同的多个终端设置一个终端驱动程序

驱动程序与IO设备所采用的IO控制方式紧密相关，常用的IO控制方式是中断驱动和DMA方式

就是根据外设的类型来选择io方式，并且写驱动程序的，这两件事都取决于外设类型，由驱动完成

驱动程序和硬件紧密相关，一部分必须用汇编语言书写

驱动程序应允许可重入，正在运行的驱动程序常会再一次调用完成前被再次调用

![](images/p09_e71962c4427254f752c2a9f4770c06f08d66d50db52b9765c7026640e6f6b52a.jpg)

磁盘调度算法

![](images/p09_ebe447a2a1151983fb1e21f62ec2e689e7fdd2b9594231fc221bb128fd8d1e0a.jpg)

<table><tr><td>0</td><td>18</td><td>3839</td><td>5558</td><td>90100</td><td>150160</td><td>184200</td></tr><tr><td colspan="7">规定磁头向磁道号增加方向移动</td></tr><tr><td>18</td><td>20</td><td>1</td><td>16</td><td>3</td><td>32</td><td>红色的部分同样可以用LOOK调度加以改进</td></tr></table>

# 408考研 Bok强化 (CS分册)

日拱一卒无有尽，功不唐捐终入海

Come on for the postgraduate
entrance examination

![](images/p09_e88b6c6ffd8b7da251fea8a4de47e1047b9ebb6e21e9d8c28deb3c1b15fb7bc3.jpg)

![](images/p09_709e5f03966b863e1bde0173cfb43c5383ad944c5685bf3ebe8912441403272e.jpg)

![](images/p09_14db43740ba753988ed2498b6cc1ebbb95eb1900b8c0f5f053eb546ff743dcb0.jpg)

![](images/p09_5604f04ef955f4e7fee24b9aa63189c5dc3fb1e38bd09277e6190d5da72576ad.jpg)

![](images/p09_c69604339f6671f04e60f7d743391938e6219b6d27f2dc6f8f7f9fccde8820d4.jpg)

![](images/p09_0d8e19d21890765aeb4f5318c2d2c01c2d88ac63707b1ff5a0ec744fa05f8279.jpg)

![](images/p09_1b2db23b2ab717c66d3f39a1e1af3dc262f99f3da44910ef1437fa821536b308.jpg)

增加存储单元（存储字）个数  
![](images/p09_3e72db65ec5c2706dfed9243ec6ee977efd5a7d85588cc8c6611b9589ced4678.jpg)

![](images/p09_9a2e99b58f0bb27603fbc033b8a3e49812def94e4f382f8bb48db9154c14c4a6.jpg)

![](images/p09_0d5afbb7b33cb8ae6639cf9be18bfbe285979b8fe4bee4787716987f55b18fa7.jpg)

![](images/p09_86d2522a2d296ff6e8cc638198d121c7db54b534bfd44101f4a68f71bc0cce2b.jpg)

![](images/p09_e8910b479c7cd1ac60d8cd1d013556ae561414e9cc72f9fd2b47b68bd95f2c09.jpg)

ISA（指令集体系结构）

ISA完整定义了软件和硬件之间的接口，是机器语言/汇编语言程序员熟悉的

指令格式，指令寻址方式，操作类型，每种操作对应的操作数的相应规定

操作数的类型，操作数寻址方式，按大端/小端存放

内容

程序可访问的寄存器编号、个数、位数，存储空间的大小和编址方式

指令执行过程的控制方式等，包括程序计数器、条件码定义

定长指令

RISC

![](images/p09_303a830b4a5364603cc58b48dda436fe3a222ea13736be925d687a90c0e9a0ad.jpg)

流水线

硬布线

CISC

微程序

访存指令不受限制

## 扩展操作码

假设指令字长为 16 位，操作数的地址码为 6 位，指令有零地址、一地址、二地址 3 种格式。

1) 设操作码固定, 若零地址指令有 $M$ 种, 一地址指令有 $N$ 种, 则二地址指令最多有几种?

2) 采用扩展操作码技术, 二地址指令最多有几种?

3) 采用扩展操作码技术, 若二地址指令有 $P$ 条, 零地址指令有 $Q$ 条, 则一地址指令最多有几种?

1、n 位操作码的指令共有 $2^{n}$ 条。

2、零地址+一地址+二地址+...一共 $2^{n}$ 条。

3、x 地址指令条数=2^(新扩展的操作码位数)\*(x+1 地址留下的扩展窗口数量)-给 x-1 地址留下的扩展窗口数量。

![](images/p09_b3720ac10728f4ced1514d1b18b7111976000fd97dd57ea9832a20924cc08211.jpg)

计算目标地址

PC+"1"+offset\*4，这里的offset是偏移的指令条数

![](images/p09_b22787a9a27c3e6dcf32cfe0f1f4cefa60ba0441b5a21cd7ce2bbe68f6e5d4b7.jpg)

汇编

熟悉常见助记符

指令执行过程

![](images/p09_bd975feff31b9fe5cbfcb8ffb050bf8505b2ee0aaf457818a1fd7d0d0461e717.jpg)

![](images/p09_fa22a65ba1643eedef17af2b196709e5862995f908d9346f05d5d609f077a3ba.jpg)

![](images/p09_be43ab6e994d17a55bd1030ff8885c93700acb926deca1c7d20c1743e8f2ba59.jpg)

<table><tr><td colspan="2">冒险</td></tr><tr><td rowspan="2">结构冒险</td><td>不同指令争用同一功能部件产生资源冲突时产生的</td></tr><tr><td>设置多个功能部件</td></tr><tr><td rowspan="2">控制冒险</td><td>遇到改变指令正常执行顺序的情况，如转移、调用、返回指令时，会修改PC值，造成断流</td></tr><tr><td>对指令进行分支预测，尽早生成转移目标地址</td></tr></table>

## load/use冒险

<table><tr><td>指令</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>时钟周期</td></tr><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td><td></td><td></td><td></td></tr><tr><td>i2</td><td></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td><td></td><td></td></tr><tr><td>beq S4,S8,23</td><td></td><td></td><td>IF</td><td>阻塞</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i4</td><td></td><td></td><td></td><td>阻塞</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr></table>

<table><tr><td colspan="2">数据冒险</td></tr><tr><td colspan="2">写后读</td></tr><tr><td rowspan="4">load/use冒险</td><td>前一条指令为访存并将数据存储到寄存器
后一条指令需要使用该数据</td></tr><tr><td>load-use冒险在ID阶段进行检测，检测到后必须使Load后的两条指令停顿一个时钟周期后继续执行</td></tr><tr><td>配合数据旁路，将load指令M阶段取到的数据送到use指令的EX阶段</td></tr><tr><td>use指令先ID还是先阻塞都可以</td></tr><tr><td>数据旁路</td><td>从得到需要数据的流水段锁存器直接送至ALU的输入端</td></tr><tr><td colspan="2">插入气泡stall或空操作指令NOP</td></tr><tr><td colspan="2">将寄存器写口和读口分别控制在前后半个时钟周期内操作</td></tr></table>

指令

<table><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td colspan="2"></td></tr><tr><td>i2</td><td></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i3</td><td></td><td></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr></table>

指令

<table><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td rowspan="2"></td></tr><tr><td>i2</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr><tr><td>i3</td><td rowspan="4"></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr><tr><td>i4</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr><tr><td>i5</td><td rowspan="2"></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td></tr><tr><td>i6</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td></tr></table>

时钟周期

一次同时发射多条指令

超标量

CPI<1

时钟周期

<table><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i2</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i3</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i4</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i5</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i6</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr></table>

将每个段更细地划分

超流水线

时钟周期变短

指令

<table><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td><td></td></tr><tr><td>i2</td><td rowspan="2" colspan="2"></td><td>EX</td><td rowspan="2" colspan="3"></td><td></td></tr><tr><td>i3</td><td>EX</td><td></td></tr><tr><td>i4</td><td rowspan="6" colspan="2">IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i5</td><td rowspan="2"></td><td>EX</td><td rowspan="2" colspan="2"></td><td></td></tr><tr><td>i6</td><td>EX</td><td></td></tr><tr><td>i7</td><td rowspan="3">IF</td><td rowspan="3">ID</td><td>EX</td><td>Mem</td><td>WB</td></tr><tr><td>i8</td><td>EX</td><td rowspan="2" colspan="2"></td></tr><tr><td>i9</td><td>EX</td></tr></table>

把多条能并行的指令组合成一条具有多个操作码字段的超长指令超长指令字

![](images/p09_dc839355197f2f724a1359a912edcf68465d2baecefcf4aebfc2498c7c3f90ce.jpg)

\- 存取时间 $T_{A}$ ：从CPU送出内存单元的地址码开始，到主存读出数据并送到CPU（或者是把CPU数据写入主存）所需要的时间（单位：ns， $1 \mathrm{~ns} = 10^{-9} \mathrm{~s}$ ）

\- 存储周期 $T_{MC}$ : 连读两次访问存储器所需的最小时间间隔, 它应等于存取时间加上下一存取开始前所要求的附加时间, 因此, $T_{MC}$ 比 $T_A$ 大 (因为存储器由于读出放大器、驱动电路等都有一段稳定恢复时间, 所以读出后不能立即进行下一次访问。)

开始至信息被送到数据线上所需的时间, $T_{\mathrm{w}}$ 是指存储器接到写命令开始至信息被写入存储器所需的时间。

存储周期是指存储器进行一次读写操作所需要的全部时间,也就是存储器进行连续读写操作所允许的最短间隔时间。它应等于访问时间加上下一次存取开始前所要求的附加时间,一般用 ${T}_{\mathrm{M}}$ 表示。存储器中由于读出放大器、驱动电路等都有一段稳定恢复时间,读出后不能立即进行下一次访问。所以,一般 ${T}_{\mathrm{M}}$ 、 ${T}_{\mathrm{A}}$ 和 ${T}_{\mathrm{W}}$ 存在以下关系: ${T}_{\mathrm{M}} > {T}_{\mathrm{A}},{T}_{\mathrm{M}} > {T}_{\mathrm{W}}$

存储器的带宽 B 表示存储器被连续访问时可以提供的数据传送速率,通常用每秒钟传送信息的位数(或字节数)来衡量。

![](images/p09_0e4af7d0de08dd5c01ba6f56faba6e67e2585453f611021327804a6b3987795a.jpg)

![](images/p09_39d9e0cc11030a997e00240237a0350ec7d5b58c13f232a0b8b7030221da1107.jpg)

![](images/p09_8dd283e3021b2e37c7519687d6f439da2b329210dafd37213eecba5c84f654a5.jpg)

<table><tr><td rowspan="2">中断服务程序</td><td colspan="4">屏蔽字</td></tr><tr><td>1号</td><td>2号</td><td>3号</td><td>4号</td></tr><tr><td>1号中断</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>2号中断</td><td>0</td><td>1</td><td>1</td><td>1</td></tr><tr><td>3号中断</td><td>0</td><td>0</td><td>1</td><td>1</td></tr><tr><td>4号中断</td><td>0</td><td>0</td><td>0</td><td>1</td></tr></table>

0表示允许中断，1表示屏蔽中断

![](images/p09_c92f3aebade5e67de3616c6ef2be867df0e548a3e833a91727741fc2239cc38a.jpg)

![](images/p09_e11453e1fd92d6a3d09901e002117c300d7da66b916e4abeada55ecb1fa6ad35.jpg)

程序中断方式

通过中断请求CPU转去处理，在处理的过程中完成数据传输，处理完毕后回到现行程序

CPU 与外设并行工作

特点

中断IO方式请求的是处理器的时间

基本思想：外设和CPU并行工作，外设向CPU发出中断请求，在可以响应中断的条件下，CPU再暂时中止正在执行的程序，转去执行中断服务程序为外设服务

![](images/p09_986f0fba3a4ba1539bd17d9f2e96ea8d0b97500b2f8e4d419d3551df75298326.jpg)

DMA

传送数据不经过CPU

采用“请求-响应”方式

主要用于磁盘等高速设备数据传送

特点

DMA方式请求的是总线控制权

CPU与外设并行工作

![](images/p09_b63d6f8e0d91b4fe5caa1fd0f38f8e9560b152dc13fbb57e7226bef18742b1c1.jpg)  
此图是DMA与CPU交替访内的详细时间图。假设CPU工作周期为1.2us，内存存取周期小于0.6us，那么一个CPU周期可分为C1和C2两个分周期，其中C1专供DMA控制器访内，C2专供CPU访内。

![](images/p09_33cdd9ccbfde098950bbf99cea4f9c3480d2b4b0ae7bd05bbca8e2650d6aa96c.jpg)

1. DMA控制器的初始化

CPU执行一段初始化程序

3. 向DMA控制器发送“启动DMA传送”命令，然后调度CPU执行其他进程，由DMA控制器掌权

DMA控制器给出内存地址

读写线发命令

2. DMA
数据传送

每完成一个数据传送，字计数值减1并修改主存地址，字计数器为0时完成所有IO操作

每个块只需要初始化一次，不考虑CPU访存的情况下，在传输过程中DMA控制器一个字一个字地在总线上传输（但这个不是周期挪用的单字传输！），最后进行后处理

3. DMA的后处理

字计数器为0时，发出DMA结束的中断请求信号给CPU，转入中断服务程序，做一些数据校验等后处理工作

计算CPU用于I/O或DMA的时间占整个CPU时间的百分比

用于I/O的时钟周期数/CPU在Is内能够提供的时钟周期数

## 方法

主频xHz=1s内CPU可以提供x个时钟周期

3.【2011】某计算机处理器主频为50MHz,采用定时查询方式控制设备A的I/O,查询程序运行一次所用的时钟周期数至少为500。在设备A工作期间,为保证数据不丢失,每秒需对其查询至少200次,则CPU用于设备A的I/O的时间占整个CPU时间的百分比至少是()。
A. 0.02% B. 0.05% C. 0.20% D. 0.50%

【2014】若某设备中断请求的响应和处理时间为 100ns，每 400ns 发出一次中断请求，中断响应所允许的最长延迟时间为 50ns，则在该设备持续工作过程中，CPU 用于该设备的 I/O 时间占整个 CPU 时间的百分比至少是（）。A. 12.5% B. 25% C. 37.5% D. 50%

【2019】某设备以中断方式与 CPU 进行数据交换, CPU 主频为 1GHz, 设备接口的数据缓冲寄存器为 32 位, 设备的数据传输率为 50KB/s。若每次中断开销 (包括中断响应和中断处理) 为 1000 个时钟周期, 则 CPU 用于该设备输入/输出的时间占整个 CPU 时间的百分比最多是 ( )。
A. 1.25%
B. 2.5%
C. 5%
D. 12.5%

【2009】某计算机的 CPU 主频为 500MHz，CPI 为 5（即执行每条指令平均需 5 个时钟周期）。假定某外设的数据传输率为 0.5MB/s，采用中断方式与主机进行数据传送，以 32 位为传输单位，对应的中断服务程序包含 18 条指令，中断服务的其他开销相当于 2 条指令的执行时间。请回答下列问题，要求给出计算过程。

(1) 在中断方式下，CPU 用于该外设 I/O 的时间占整个 CPU 时间的百分比是多少？

(2) 当该外设的数据传输率达到 5MB/s 时，改用 DMA 方式传送数据。假定每次 DMA 传送块大小为 5000B，且 DMA 预处理和后处理的总开销为 500 个时钟周期，则 CPU 用于该外设 I/O 的时间占整个 CPU 时间的百分比是多少？（假设 DMA 与 CPU 之间没有访存冲突）

【2018】假定计算机的主频为 500MHz，CPI 为 4。现有设备 A 和 B，其数据传输率分别为 2MB/s 和 40MB/s，对应 I/O 接口中各有一个 32 位数据缓冲寄存器。请回答下列问题，要求给出计算过程。

(1) 若设备 A 采用定时查询 I/O 方式，每次输入/输出都至少执行 10 条指令。设备 A 最多间隔多长时间查询一次才能不丢失数据？CPU 用于设备 A 输入/输出的时间占 CPU 总时间的百分比至少是多少？

(2) 在中断 I/O 方式下，若每次中断响应和中断处理的总时钟周期数至少为 400，则设备 B 能否采用中断 I/O 方式？为什么？

(3) 若设备 B 采用 DMA 方式，每次 DMA 传送的数据块大小 1000B，CPU 用于 DMA 预处理和后处理的总时钟周期数为 500，则 CPU 用于设备 B 输入/输出的时间占 CPU 总时间的百分比最多是多少？

## 计组大题解构

【2011】假定在一个8位字长的计算机中运行如下类C程序段：

```txt
unsigned int x = 134;
unsigned int y = 246;
int m = x;
int n = y;
unsigned int z1 = x - y;
unsigned int z2 = x + y;
int k1 = m - n;
int k2 = m + n;
```

若编译器将8个8位寄存器R1～R8分别分配给变量x、y、m、n、z1、z2、k1和k2。请回答下列问题：（提示：带符号整数用补码表示）

(1) 执行上述程序段后, 寄存器 R1、R5 和 R6 的内容分别是什么? (用十六进制表示)

(2) 执行上述程序段后, 变量 $m$ 和 $k1$ 的值分别是多少? (用十进制表示)

(3) 上述程序段涉及带符号整数加/减、无符号整数加/减运算，这四种运算能否利用同一个加法器辅助电路实现？简述理由。

(4) 计算机内部如何判断带符号整数加/减运算的结果是否发生溢出？上述程序段中，哪些带符号整数运算语句的执行结果会发生溢出？

【2017】已知 $f(n)=\sum_{i=0}^{n}2^{i}=2^{n+1}-1=\overbrace{11\cdots1B}^{n+1位}$ ，计算 $f(n)$ 的C语言函数f1如下：

```c
int f1(unsigned n) {
    int sum = 1, power = 1;
    for (unsigned i = 0; i <= n - 1; i++) {
    power *= 2;
    sum += power;
    }
    return sum;
}
```

将 f1 中的 int 都改为 float，可得到计算 $f(n)$ 的另一个函数 f2。假设 unsigned 和 int 型数据都占 32 位，float 采用 IEEE 754 单精度标准。请回答下列问题：

(1) 当 $n = 0$ 时, f1 会出现死循环, 为什么? 若将 f1 中的变量 $i$ 和 $n$ 都定义为 int 型, 则 f1 是否还会出现死循环? 为什么?

(2) f1(23) 和 f2(23) 的返回值是否相等？机器数各是什么（用十六进制表示）？

(3) f1(24) 和 f2(24) 的返回值分别为 33554431 和 33554432.0，为什么不相等？

(4) $f(31) = 2^{32} - 1$ ，而 $f1(31)$ 的返回值却为 -1，为什么？若使 $f1(n)$ 的返回值与 $f(n)$ 相等，则最大的 $n$ 是多少？

(5) f2(127) 的机器数为 7F80 0000H，对应的值是什么？若使 f2(n) 的结果不溢出，则最大的 n 是多少？若使 f2(n) 的结果精确 (无舍入)，则最大的 n 是多少？

【2020】有实现 $x * y$ 的两个C语言函数如下：

```c
unsigned umul(unsigned x, unsigned y) {
    return x * y;
}
int imul(int x, int y) {
    return x * y;
}
```

假定某计算机 M 中 ALU 只能进行加减运算和逻辑运算。请回答：

(1) 若 M 的指令系统中没有乘法指令, 但有加法、减法和位移等指令, 则在 M 上也能实现上述两个函数中的乘法运算, 为什么?

(2) 若 M 的指令系统中有乘法指令，则基于 ALU、位移器、寄存器以及相应控制逻辑实现乘法指令时，控制逻辑的作用是什么？

(3) 针对以下 3 种情况: ① 没有乘法指令; ② 有使用 ALU 和位移器实现的乘法; ③ 有使用阵列乘法器实现的乘法指令。

函数 umul() 在哪种情况下执行时间最长？哪种情况下执行的时间最短？说明理由。

(4) $n$ 位整数乘法指令可保存 $2 n$ 位乘积, 当仅取低 $n$ 位作为乘积时, 其结果可能会发生溢出。当 $n = 32$ , $x = 2^{31} - 1$ , $y = 2$ 时, 带符号整数乘法指令和无符号整数乘法指令得到的 $x * y$ 的 $2 n$ 位乘积分别是什么 (用十六进制表示)? 此时函数 $\mathrm{umul}()$ 和 $\mathrm{imul}()$ 的返回结果是否溢出? 对于无符号整数乘法运算, 当仅取乘积的低 $n$ 位作为乘法结果时, 如何用 $2 n$ 位乘积进行溢出判断?

【2012】假定某计算机的 CPU 主频为 80MHz, CPI 为 4, 平均每条指令访存 1.5 次, 主存与 Cache 之间交换的块大小为 16B, Cache 的命中率为 $99\%$ , 存储器总线宽带为 32 位。请回答下列问题:

(1) 该计算机的 MIPS 数是多少？平均每秒 Cache 缺失的次数是多少？在不考虑 DMA 传送的情况下，主存带宽至少达到多少才能满足 CPU 的访存要求？

(2) 假定在 Cache 缺失的情况下访问主存时, 存在 $0.0005 \%$ 的缺页率, 则 CPU 平均每秒产生多少次缺页异常? 若页面大小为 4KB, 每次缺页都需要访问磁盘, 访问磁盘时 DMA 传送采用周期挪用方式, 磁盘 I/O 接口的数据缓冲寄存器为 32 位, 则磁盘 I/O 接口平均每秒发出的 DMA 请求次数至少是多少?

(3) CPU 和 DMA 控制器同时要求使用存储器总线时, 哪个优先级更高? 为什么?

(4) 为了提高性能, 主存采用 4 体低位交叉存储模式, 工作时每 $1 / 4$ 个存储周期启动一个体。若每个体的存储周期为 $50 \mathrm{~ns}$ , 则该主存能提供的最大带宽是多少?

【2011】某计算机存储器按字节编址，虚拟(逻辑)地址空间大小为 16MB，主存(物理)地址空间大小为 1MB，页面大小为 4KB; Cache 采用直接映射方式，共 8 行; 主存与 Cache 之间交换的块大小为 32B。系统运行到某一时刻时，页表的部分内容和 Cache 的部分内容分别如下表所示，表中页框号及标记字段的内容为十六进制形式。

<table><tr><td>虚页号</td><td>有效位</td><td>页框号</td><td>···</td></tr><tr><td>0</td><td>1</td><td>06</td><td>···</td></tr><tr><td>1</td><td>1</td><td>04</td><td>···</td></tr><tr><td>2</td><td>1</td><td>15</td><td>···</td></tr><tr><td>3</td><td>1</td><td>02</td><td>···</td></tr><tr><td>4</td><td>0</td><td>—</td><td>···</td></tr><tr><td>5</td><td>1</td><td>2B</td><td>···</td></tr><tr><td>6</td><td>0</td><td>—</td><td>···</td></tr><tr><td>7</td><td>1</td><td>32</td><td>···</td></tr></table>

<table><tr><td>行号</td><td>有效位</td><td>标记</td><td>···</td></tr><tr><td>0</td><td>1</td><td>020</td><td>···</td></tr><tr><td>1</td><td>0</td><td>—</td><td>···</td></tr><tr><td>2</td><td>1</td><td>01D</td><td>···</td></tr><tr><td>3</td><td>1</td><td>105</td><td>···</td></tr><tr><td>4</td><td>1</td><td>064</td><td>···</td></tr><tr><td>5</td><td>1</td><td>14D</td><td>···</td></tr><tr><td>6</td><td>0</td><td>—</td><td>···</td></tr><tr><td>7</td><td>1</td><td>27A</td><td>···</td></tr></table>

## 请回答下列问题:

(1) 虚拟地址共几位，哪几位表示虚页号？物理地址共几位，哪几位表示页框号（物理页号）？

(2) 使用物理地址访问 Cache 时, 物理地址应划分成哪几个字段? 要求说明每个字段的位数及在物理地址中的位置。

(3) 虚拟地址 001C60H 所在的页面是否在主存中? 若在主存中, 则该虚拟地址对应的物理地址是什么? 访问该地址时是否 Cache 命中? 要求说明理由。

(4) 假定为该机配置一个四路组相联的 TLB 共可存放 8 个页表项, 若其当前内容 (十六进制) 如题下表所示, 则此时虚拟地址 024BACH 所在的页面是否存在主存中? 要求说明理由。

【2016】某计算机采用页式虚拟存储管理方式，按字节编址，虚拟地址为32位，物理地址为24位，页大小为8 KB；TLB采用全相联映射；Cache数据区大小为64 KB，按2路组相联方式组织，主存块大小为64 B。存储访问过程的示意图如下。

![](images/p09_032b2920682be800f8018576c7e791da86014cea05e4fd095ce1ae302470e6c3.jpg)

请回答下列问题:

(1) 图中字段 A\~G 的位数各是多少?TLB 标记字段 B 中存放的是什么信息?

(2) 将块号为 4099 的主存块装入到 Cache 中时, 所映射的 Cache 组号是多少? 对应的 H 字段内容是什么?

(3) Cache 缺失处理的时间开销大还是缺页处理的时间开销大? 为什么?

(4) 为什么 Cache 可以采用直写策略，而修改页面内容时总是采用回写策略？

【2021】假设计算机M的主存地址为24位，按字节编址；采用分页存储管理方式，虚拟地址为

30 位, 页大小为 $4 \mathrm{~KB}$ ; TLB 采用 2 路组相联方式和 LRU 替换策略, 共 8 组。请回答下列问题:

(1) 虚拟地址中哪几位表示虚页号? 哪几位表示页内地址?

(2) 已知访问 TLB 时虚页号高位部分用作 TLB 标记, 低位部分用作 TLB 组号, M 的虚拟地址中哪几位是 TLB 标记? 哪几位是 TLB 组号?

(3) 假设 TLB 初始时为空, 访问的虚页号依次为 10, 12, 16, 7, 26, 4, 12 和 20, 在此过程中, 哪一个虚页号对应的 TLB 表项被替换? 说明理由。

(4) 若将 M 中的虚拟地址位数增加到 32 位, 则 TLB 表项的位数增加几位?

【2010】某计算机字长为 16 位，主存地址空间大小为 128KB，按字编址。采用单字长指令格式，指令各字段定义如下表所示。

<table><tr><td>OP</td><td>Ms</td><td>Rs</td><td>Md</td><td>Rd</td></tr><tr><td colspan="5">源操作数 目的操作数</td></tr></table>

转移指令采用相对寻址方式，相对偏移量用补码表示，寻址方式定义如下表所示。

<table><tr><td>Ms/Md</td><td>寻址方式</td><td>助记符</td><td>含义</td></tr><tr><td>000B</td><td>寄存器直接</td><td>Rn</td><td>操作数=(Rn)</td></tr><tr><td>001B</td><td>寄存器间接</td><td>(Rn)</td><td>操作数=((Rn))</td></tr><tr><td>010B</td><td>寄存器间接、自增</td><td>(Rn)+</td><td>操作数=((Rn)),(Rn)+1→Rn</td></tr><tr><td>011B</td><td>相对</td><td>D(Rn)</td><td>转移目标地址=(PC)+(Rn)</td></tr></table>

注：(X)表示存储器地址 X 或寄存器 X 的内容

请回答下列问题:

(1) 该指令系统最多可有多少条指令？该计算机最多有多少个通用寄存器？存储器地址寄存器 (MAR) 和存储器数据寄存器 (MDR) 至少各需要多少位？

(2) 转移指令的目标地址范围是多少?

(3) 若操作码0010B表示加法操作(助记符为add), 寄存器R4和R5的编号分别为100B和101B, R4的内容为1234H, R5的内容为5678H, 地址1234H中的内容为5678H, 地址5678H中的内容为1234H, 则汇编语言为“add(R4),(R5)+”（逗号前为源操作数，逗号后为目的操作数）对应的机器码是什么(用十六进制表示)? 该指令执行后, 哪些寄存器和存储单元中的内容会改变? 改变后的内容是什么?

<table><tr><td>格式</td><td>6位</td><td>2位</td><td>2位</td><td>2位</td><td>4位</td><td>指令功能或指令类型说明</td></tr><tr><td>R型</td><td>000000</td><td>rs</td><td>rt</td><td>rd</td><td>op1</td><td> $R[ra] \leftarrow R[rt]$  op1  $R[rt]$ </td></tr><tr><td>I型</td><td>op2</td><td>rs</td><td>rt</td><td colspan="2">imm</td><td>含此运算、条件转移和访存操作3类指令</td></tr><tr><td>J型</td><td>op3</td><td colspan="4">target</td><td> $^{2}C$ 的低10位←target</td></tr></table>

【2021】假定计算机 M 字长为 16 位，按字节编址，连接 CPU 和主存的系统总线中地址线为 20 位、数据线为 8 位，采用 16 位定长指令字，指令格式及其说明如下：

其中，op1 \~ op3 为操作码，rs，rt 和 rd 为通用寄存器编号，R[r] 表示寄存器 r 的内容，imm 为立即数，target 为转移目标的形式地址。请回答以下问题：

(1) ALU 的宽度是多少位? 可寻址主存空间大小为多少字节? 指令寄存器、主存地址寄存器 (MAR) 和主存数据寄存器 (MDR) 分别应有多少位?

(2) R型格式最多可定义多少种操作? I型和J型格式总共最多可定义多少种操作? 通用寄存器最多有多少个?

(3) 假定 op1 为 0010 和 0011 时, 分别表示带符号整数减法和带符号整数乘法指令, 则指令 $01 \mathrm{~B} 2 \mathrm{H}$ 的功能是什么 (参考上述指令功能说明的格式进行描述)? 若 1, 2, 3 号通用寄存器当前内容分别为 B052H, $0008 \mathrm{~H}, 0020 \mathrm{~H}$ , 则分别执行指令 $01 \mathrm{~B} 2 \mathrm{H}$ 和 $01 \mathrm{~B} 3 \mathrm{H}$ 后, 3 号通用寄存器内容各是什么? 各自结果是否溢出? .

(4) 若采用 I 型格式的访存指令中 $\mathrm{imm}$ （偏移量）为带符号整数，则地址计算时应对 $\mathrm{imm}$ 进行零扩展还是符号扩展？

(5) 无条件转移指令可以采用上述哪种指令格式？

44.（14 分）某计算机采用 16 位定长指令字格式，其 CPU 中有一个标志寄存器，其中包含进位/借位标志 CF、零标志 ZF 和符号标志 NF。假定为该机设计了条件转移指令，其格式如下：

<table><tr><td>15</td><td>11</td><td>10</td><td>9</td><td>8</td><td>7</td><td>0</td></tr><tr><td colspan="2">0 0 0 0 0</td><td>C</td><td>Z</td><td>N</td><td colspan="2">OFFSET</td></tr></table>

其中, 00000 为操作码 OP; $C$ 、 $Z$ 和 $N$ 分别为 CF、ZF 和 NF 的对应检测位, 某检测位为 1 时表示需检测对应标志位, 需检测的标志位中只要有一个为 1 就转移, 否则不转移。例如, 若 $C = 1$ , $Z = 0$ , $N = 1$ , 则需检测 CF 和 NF 的值, 当 CF = 1 或 NF = 1 时发生转移; OFFSET 是相对偏移量, 用补码表示。转移执行时, 转移目标地址为 $(PC) + 2 + 2 \times OFFSET$ ; 顺序执行时, 下条指令地址为 $(PC) + 2$ 。请回答下列问题。

(1) 该计算机存储器按字节编址还是按字编址? 该条件转移指令向后 (反向) 最多可跳转多少条指令?

(2) 某条件转移指令的地址为 $200 \mathrm{CH}$ , 指令内容如下图所示, 若该指令执行时 $\mathrm{CF} = 0$ , $\mathrm{ZF} = 0$ , $\mathrm{NF} = 1$ , 则该指令执行后 PC 的值是多少? 若该指令执行时 $\mathrm{CF} = 1$ , $\mathrm{ZF} = 0$ , $\mathrm{NF} = 0$ , 则该指令执行后 PC 的值又是多少? 请给出计算过程。

<table><tr><td>15</td><td>11</td><td>10</td><td>9</td><td>8</td><td>7</td><td>0</td></tr><tr><td colspan="2">0 0 0 0 0</td><td>0</td><td>1</td><td>1</td><td colspan="2">1 1 1 0 0 0 1 1</td></tr></table>

(3) 实现 “无符号数比较小于等于时转移” 功能的指令中, $C 、 Z$ 和 $N$ 应各是什么?

(4) 以下是该指令对应的数据通路示意图, 要求给出图中部件①～③的名称或功能说明。

---

<!-- 分块 10: p710-770 -->

# 408考研 Bok强化 (OS分册)

日拱一卒无有尽，功不唐捐终入海

Come on for the postgraduate
entrance examination

![](images/p10_29120533ac20433883b06ec33b738e3ef63a535e557555207ac3d6c90b796f25.jpg)

形如一组打包好的库函数这些函数的功能需要由OS内核来实现系统调用提供了用户程序和OS内核之间的接口应用程序通过系统调用来获得OS的服务

![](images/p10_7141b30edac3afed5ece4a6c287dc25cccf93146656fb1d373f4423667abec17.jpg)

用户程序发起系统调用（系统调用本质就是中断）

发生中断，必须陷入内核态由OS内核处理中断

发生异常，必须陷入内核态由OS内核处理中断

用户程序试图执行特权指令

设置程序状态字寄存器PSW中的CPU模式位，将其置1

内核态->用户态

下面是在x86\_64架构上，执行read()函数时，对应的汇编代码的一种典型示例：

![](images/p10_d60e2d38c22e9962de49e2d4ecfcba0cee9e533fc765434122223b3dad2e8ba4.jpg)

1、用户代码中的 read() 只是一个库函数，并非真正的系统调用指令不会显式地出现在用户代码中，用户会以为是自己的 read() 引发了系统调用，而库函数 read() 偷偷地执行一个软中断或陷阱指令来发起真正的系统调用。

## 这里是一个简化的例子，主要步骤包括：

1. 准备参数：read()函数的参数被放置在适当的寄存器中。对于Linux x86\_64，文件描述符fd放在rdi，指向数据缓冲区的指针buf放在rsi，字节数nbytes放在rdx。

2. 设置系统调用号：系统调用 read 的编号（在 Linux 中通常是 0）放在 rax 寄存器。

3. 执行系统调用：syscall指令触发系统调用，内核接管，执行实际的读操作。

4. 处理返回值：系统调用执行完毕后，返回值（通常是实际读取的字节数，或者错误代码）存放在rax寄存器。

2、执行软中断/陷阱指令，可以引发自陷异常，导致CPU从用户态陷入到内核态。

3、内核执行完服务程序后，通过 sysret 指令修改 cpu 中的模式位，使其回到用户态。

![](images/p10_bce686eebb6d98616262e7616e235b04128b6f3c9e5e6c7eb238c8b1fd9f0cf7.jpg)

## 虚拟机

应用程序

客户机OS

应用程序

虚拟机上的用户程序运行在用户态，这种用户态被称为虚拟化用户态，它基本上就是用户态

客户机OS

VMM

硬件资源

应用程序

1型虚拟机管理程序
(具有裸金属架构的虚拟化技术)

应用程序

客户机OS

客户机OS

VMM

应用程序

主机OS

硬件资源

应用程序

客户机OS

2型虚拟机管理程序
(具有寄居架构的虚拟化技术)

1型VMM是唯一一个运行在内核态的OS

客户OS（虚拟机上的OS）以为自己运行在内核态，这种内核态叫虚拟化内核态，介于真正内核态和用户态之间

常用的VMware Workstation、Parallel desktop就是2型VMM

运行在两类虚拟机管理程序上的操作系统叫做客户操作系统。  
运行在底层硬件上的操作系统叫做宿主操作系统。

进程实体

代码段

相关数据

<table><tr><td colspan="3">PCB</td></tr><tr><td rowspan="2">进程标识符</td><td>外部标识符</td><td>为方便用户对进程的访问,为每个进程设置一个外部标识符,通常由字母和数字组成</td></tr><tr><td>内部标识符</td><td>为方便系统对进程的使用,在OS中又为进程设置了内部标识符,赋予每个进程唯一一个数字标识符,通常是一个进程序号</td></tr></table>

<table><tr><td rowspan="4">处理机状态</td><td colspan="2">通用寄存器</td></tr><tr><td colspan="2">PC</td></tr><tr><td colspan="2">PSW</td></tr><tr><td>堆栈指针寄存器SP</td><td>指向用户自己堆栈的指针和指向内核栈的指针</td></tr><tr><td rowspan="4">进程调度信息</td><td>进程状态</td><td>指明进程当前的状态(阻塞、就绪、运行),作为进程调度、对换的依据</td></tr><tr><td>进程优先级</td><td>描述进程使用处理机的优先级别(用一个整数表示),优先级高的优先获得处理机</td></tr><tr><td>进程调度所需的其他信息</td><td>部分进程调度算法需要知道进程已等待CPU时间总和、进程已执行时间总和等</td></tr><tr><td>事件</td><td>进程由执行状态转换为阻塞状态所等待发生的事件(阻塞的原因)</td></tr><tr><td rowspan="5">进程控制信息</td><td rowspan="2">程序和数据的地址</td><td>即程序和数据的内存或外存起始地址,便于该进程执行时能从PCB中快速找到程序和数据</td></tr><tr><td>页表的起始地址(最后放在寄存器一定是物理地址)</td></tr><tr><td>进程同步和通信机制</td><td>比如消息队列指针、信号量等,它们可能会全部或部分放在PCB中</td></tr><tr><td>资源清单</td><td>列出了该进程在运行期间所需的全部资源(除CPU外)</td></tr><tr><td>链接指针</td><td>给出本进程所在队列中的下一个进程的PCB起始地址</td></tr></table>

![](images/p10_06f2aa1b7b050dbcdf61ad51589b95440f274df0d3de01712053246d067f1012.jpg)

<table><tr><td>操作系统内核区</td></tr><tr><td>用户栈(运行时创建)</td></tr><tr><td></td></tr><tr><td>共享库的存储映射区</td></tr><tr><td></td></tr><tr><td>动态生成的堆(运行时由malloc创建)</td></tr><tr><td>读/写数据段(.data\.bss)</td></tr><tr><td>只读代码段(.init\.text\.rodata)</td></tr><tr><td>未使用区</td></tr></table>

用户进程的内存映像

<table><tr><td colspan="2">进程映像(建立在虚拟存储的基础上)</td></tr><tr><td rowspan="2">操作系统内核区</td><td>将操作系统内核映射到这个区域</td></tr><tr><td>区域内容对进程不可见</td></tr><tr><td rowspan="2">共享库的存储映射区</td><td>将共享库(如动态链接库DLL)映射到进程的虚拟空间部分,使多个进程能共享同一个物理内存副本的库,节省了内存资源</td></tr><tr><td>映射区域允许进程执行库中的代码,并访问库中的数据,就像这些代码和数据是进程自己的一部分一样</td></tr><tr><td rowspan="2">代码段</td><td>程序的二进制代码</td></tr><tr><td>代码段是只读的,可被多个进程共享</td></tr><tr><td>数据段</td><td>包括全局变量和静态变量</td></tr><tr><td>PCB</td><td>放在内核区</td></tr><tr><td>堆</td><td>用来存放动态分配的变量,通过调用malloc函数动态的向高地址分配空间</td></tr><tr><td>栈</td><td>用来实现函数调用,从用户空间的最大地址向低地址方向增长</td></tr><tr><td>如何理解?</td><td>为每个进程创建巨大的、私有的虚拟内存的假象,这种地址空间的抽象让每个程序好像拥有自己的内存,而实际上操作系统秘密地让多个地址空间复用物理内存</td></tr></table>

![](images/p10_ee85c700d1872ba7324f8ca204cd2380941bec578387a39cfded61705791252b.jpg)

## 每个线程类似于独立的进程，只有一点区别：它们共享进程的地址空间，从而能够访问相同的数据

线程只是作为独立调度和分派的单位，但是它们没有独立的地址空间，也没有掌握资源，完全依附于进程

## 基本概念

每个线程都有自己独立的栈和栈指针，并且线程之间没有做保护措施，每个线程的堆栈可以被其他线程读写甚至清除，由一个线程打开的文件也可以被其他线程读写

OS内核

处理机

线程调度代码

线程1

进程1

用户级线程用户级线程用户级线程

用户空间

线程库

用户空间

把整个线程实现部分放在用户空间中，内核看到的就是一个单线程进程

内核空间

进程

1. 线程切换在用户空间实现，无需模式切换

ULT

2.每个进程可以选择自己专用的调度算法，对自己内部的线程进行调度和管理

3. ULT的实现与OS无关，因为ULT管理的代码会显式地出现在用户程序中，因此ULT甚至可以在不支持线程机制的OS平台上实现

1. 内核只识别到一个进程，因此调度的对象是整个用户进程，每次只能给整个进程分配CPU，进程中只有一个线程能执行，无法发挥多处理器系统优势  
2. 进程中的某个线程发起IO系统调用，会导致进程中的所有线程全部被阻塞

1. 内核可识别到内核级线程，因此调度的对象是内核级线程，在多处理机系统中，每次可以给不同的内核级线程分配CPU，提高并行度

KST

2. 如果用户进程中的一个线程被阻塞，内核可以调度该进程内的其他线程上处理机，或者调度其他进程的线程

1. 每次线程切换都需要CPU变态，开销较大  
2. TCB存放在内核空间中，内存占用较大

进程调度是CPU在内核态下完成的

![](images/p10_abbe98b6d40edeca7bf6069c70c41ac693d7dd3ca031c5f1b319ef976c59a259.jpg)

![](images/p10_fe089bd1f639ef5c1e27186f81c4d5713e253752943b6dbaec7ea0a6fa2275a4.jpg)  
处理机调度目标

为了比较调度算法的性能，设计了以下几种评价标准

$$
\mathrm{CPU利用率} = \frac {\mathrm{CPU有效工作时间}}{\mathrm{CPU有效工作时间} + \mathrm{CPU空闲等待时间}}
$$

系统吞吐量：单位时间内CPU完成作业的数量

$$
\begin{array}{r l r} & \text {周转时间 } = \text {作业完成时间 - 作业提交时间} \\ & \text {平均周转时间} = \frac {\text {作业周转时间之和}}{\text {作业数量}} \\ & \text {带权周转时间} = \frac {\text {作业周转时间}}{\text {作业实际运行时间}} \\ & \text {平均带权周转时间} = \frac {\text {带权周转时间之和}}{\text {作业数量}} \\ & \text {等待时间：进程等待CPU时间之和} \end{array}
$$

响应时间：从用户提交请求到系统首次产生响应所用时间先设置标志表示自己想要访问临界区，再检查对方标志，如果对方也想进入则等待，否则进入

<table><tr><td colspan="2">调度算法</td></tr><tr><td rowspan="4">先来先服务FCFS</td><td>按照作业/进程到达的先后次序进行调度</td></tr><tr><td>只能是非抢占式</td></tr><tr><td>对长作业有利,对短作业不利</td></tr><tr><td>有利于CPU繁忙型作业/进程,不利于IO繁忙型作业/进程</td></tr><tr><td rowspan="5">短作业优先SJF(未说明就是非抢占式)</td><td>作业/进程越短,优先级越高,越先被调度</td></tr><tr><td>如果是抢占式SJF,作业/进程的剩余时间越短,优先级越高,越先被调度</td></tr><tr><td>平均等待时间和平均周转时间最优</td></tr><tr><td>对短作业有利,对长作业不利,甚至导致长作业饥饿</td></tr><tr><td>默认在估计运行时间相等时按照先后顺序服务</td></tr><tr><td rowspan="3">高响应比优先</td><td>响应比=(等待时间+要求服务时间)/要求服务时间</td></tr><tr><td>每次调度时选择响应比最高的作业投入运行</td></tr><tr><td>克服了长作业饥饿问题</td></tr><tr><td>优先级调度</td><td>按优先级调度</td></tr><tr><td>时间片轮转</td><td>所有就绪进程排成就绪队列,OS每隔一段时间就产生一次时钟中断,调度进程,将CPU分配给就绪队列队首进程,令其执行一个时间片</td></tr><tr><td>多级队列调度</td><td>设置多个队列,将不同类型的进程分配到不同的就绪队列,每个队列实行不同的调度算法</td></tr></table>

<table><tr><td>1级队列</td><td>使用CPU</td><td>完成</td></tr><tr><td>2级队列</td><td>使用CPU</td><td>完成</td></tr><tr><td>3级队列</td><td>使用CPU</td><td>完成</td></tr><tr><td colspan="3">多级反馈队列调度</td></tr><tr><td colspan="3">结合了时间片调度和优先级调度算法,设置多个就绪队列,为每个队列赋予不同优先级</td></tr><tr><td colspan="3">赋予各个队列的进程运行时间片不同,优先级越高的队列里进程的时间片越小</td></tr><tr><td colspan="3">每个队列采用FCFS算法</td></tr><tr><td colspan="3">仅当1~i-1级队列为空,才调度i级若CPU正在执行第i级队列中的某个进程时,有新进程进入优先级更高的队列,立即将正在执行的进程放回本级队列队尾,将CPU分配给新到的进程</td></tr></table>

![](images/p10_3e3fda9f99e3c5bfda5f7af56c794462fff92a60ae638d2c74caee901479f404.jpg)

```txt
//进程P0
flag[0]=true; //进入区
while(flag[1]); //进入区
critical section; //临界区
flag[0]=false; //退出区
remainder section; //剩余区
```

```txt
//进程P1
flag[1]=true; //进入区
while(flag[0]); //进入区
critical section; //临界区
flag[1]=false; //退出区
remainder section; //剩余区
```

## 双标志后检查

双方互相谦让，导致饥饿

```javascript
//进程P0
flag[0]=true;
turn=1;
while(flag[1]&&turn==1);
critical section;
flag[0]=false;
remainder section;
```

```javascript
//进程P1
flag[1]=true;
turn=0;
while(flag[0]&&turn==0);
critical section;
flag[1]=false;
remainder section;
```

## peterson

## 解决了饥饿问题

```c
//test and set
boolean TS(boolean *lock){
    boolean old;
    old = *lock;
    *lock = TRUE;
    return old;
}
```

```txt
do{
    ...
    while TS(&lock); /*do skip*/
    critical section;
    lock = FALSE;
    remainder section;
}while(TRUE);
```

TS可以看作一个执行过程不可分割的函数过程（原语）

## Test-and-Set指令

使用TS管理临界区，要为每个临界资源设置一个lock初值为FALSE，表示临界资源空闲，进程进入临界区之前，先用TS测试lock，如果是FALSE，则可以进入，并将TRUE值赋给lock，关闭临界资源

//swap
void swap(boolean \*a, boolean \*b){
    boolean temp;
    temp = \*a;
    \*a = \*b;
    \*b = temp;
}

```txt
do{
    key = TRUE;
    do{
    swap(&lock, &key);
    }while(key != FALSE);
    临界区操作；
    lock = FALSE;
    ...
    }while(TRUE);
```

## Swap指令

为每个临界资源设置一个全局布尔变量lock，初值FALSE利用上面的硬件指令完成进程互斥但是这种方法也会造成访问进程不断进行测试，处于“忙等”状态，不符合“让权等待”原则

## 关中断

有进程在临界区执行期间，计算机系统关中断，从而不会引发调度，也就不会有进程或线程切换

管程 $\left\{\begin{aligned}& 管程的名称 卫生间的科学高效使用管程 \\ & 局部于管程内部的共享数据结构说明 马桶脏了或者正在被使用这两个布尔型 \\ & 对该数据结构进行操作的一组过程（或函数） 比如useToilet()和cleanToilet() \\ & 对局部于管程内部的共享数据设置初始值的语句 isOccupied = false \\& is Dirty = false\end{aligned}\right.$

![](images/p10_e4264f68c023d5f971fa6e143138108b987d8ca466611a8dba2e59d3d7ce17cc.jpg)

![](images/p10_acc50ffcfbdba02b2d7756f9395293f46e43202eecf32d44d936a3673fa8ca49.jpg)  
互斥锁  
每次只有一个进程进入管程

每次只允许一个进程在管程内执行某个内部过程。

## 一组进程中的每一个进程都在等待仅由该组进程中的其他进程才能引发的事件

死锁定义

饥饿：当等待时间(等CPU、等IO资源...)给进程的推进带来明显影响时，称发生了饥饿，饥饿不代表系统已经死锁，但至少有一进程执行被无限推迟

<table><tr><td colspan="2">死锁产生的必要条件</td></tr><tr><td>互斥条件</td><td>一段时间内,进程分配到的资源只能被自己占用,如果有其他进程此时请求该资源,则请求进程只能等待</td></tr><tr><td>请求和保持条件</td><td>进程已经保持了至少一个资源,但又提出了新的资源请求,而该资源已被其他进程占有,此时请求进程被阻塞,但是对已有资源保持不放</td></tr><tr><td>不可抢占条件</td><td>进程已获得的资源在未使用完之前不能被抢占,只能在进程使用完时由自己释放</td></tr><tr><td>循环等待条件</td><td>发生死锁时必然存在一个进程——资源的循环链,P1等P2资源,P2等P3......</td></tr></table>

<table><tr><td colspan="2">死锁的处理策略</td></tr><tr><td rowspan="2">死锁预防</td><td>通过设置某些限制条件,去破坏产生死锁四个必要条件中的一个或几个来预防产生死锁</td></tr><tr><td>破坏不剥夺</td></tr></table>

<table><tr><td rowspan="2">避免死锁</td><td rowspan="2">银行家算法</td><td>安全状态</td><td>如果系统能按某种进程推进顺序为每个进程分配其所需资源,满足每个进程对资源的最大需求,使每个进程都可顺利地完成,这样的进程推进顺序(P1,P2...Pn)称为安全序列</td></tr><tr><td>不安全状态</td><td>如果找不到安全序列,那系统此时是不安全状态,进入不安全状态就可能发生死锁(也有可能不发生),若系统处于安全状态,系统便不会进入死锁状态</td></tr></table>

2.【2011】某时刻进程的资源使用情况如下表所示：

<table><tr><td rowspan="2">进程</td><td colspan="3">已分配资源</td><td colspan="3">尚需分配</td><td colspan="3">可用资源</td></tr><tr><td> $R_1$ </td><td> $R_2$ </td><td> $R_3$ </td><td> $R_1$ </td><td> $R_2$ </td><td> $R_3$ </td><td> $R_1$ </td><td> $R_2$ </td><td> $R_3$ </td></tr><tr><td> $P_1$ </td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td rowspan="4" colspan="3">0, 2, 1</td></tr><tr><td> $P_2$ </td><td>1</td><td>2</td><td>0</td><td>1</td><td>3</td><td>2</td></tr><tr><td> $P_3$ </td><td>0</td><td>1</td><td>1</td><td>1</td><td>3</td><td>1</td></tr><tr><td> $P_4$ </td><td>0</td><td>0</td><td>1</td><td>2</td><td>0</td><td>0</td></tr></table>

此时的安全序列是()。
A. $P_{1}, P_{2}, P_{3}, P_{4}$ B. $P_{1}, P_{3}, P_{2}, P_{4}$ C. $P_{1}, P_{4}, P_{3}, P_{2}$ D. 不存在

<table><tr><td rowspan="2">检测死锁</td><td rowspan="2">资源分配图</td><td>进程画圆圈，资源画方框里的圆圈</td></tr><tr><td>若能把图中所有的边都消除，则称该图是可完全简化的，如果该图是不可完全简化的，则此时处于死锁状态</td></tr><tr><td rowspan="3">解除死锁</td><td colspan="2">资源剥夺法</td></tr><tr><td colspan="2">撤销进程法</td></tr><tr><td colspan="2">进程回退法</td></tr></table>

---互斥关系---
进程A    进程B
P(互斥信号量); P(互斥信号量);
临界区    临界区
V(互斥信号量); V(互斥信号量);
先A后B
---同步关系---
进程A    进程B
操作    P(同步信号量);
V(同步信号量); 操作

semaphore mutex=1;
semaphore empty=n;
semaphore full=0; // 初始缓冲区为空

互斥关系  
缓冲区必须互斥访问  
mutex=1

```txt
producer(){
    while(1){
    生产;
    P(empty);
    P(mutex);
    放入缓冲区;
    V(mutex);
    V(full);
    }
}
consumer(){
    while(1){
    P(full);
    P(mutex);
    从缓冲区取产品;
    V(mutex);
    V(empty);
    消费;
    }
}
```

同步关系  
先生产，再消费  
empty=n  
full=0

semaphore mutex=1; //用来实现互斥访问count

semaphore rw=1; //实现写者和其他人的互斥

int count=0; //记录一下当前读者数量，不为0就不准写者进

```txt
writer(){ reader(){ 细心的
while(1){ while(1){ P(mutex); 如果一
    P(rw); if(count == 0){ 到0, 等
    writing; P(rw); }
    count++; 法执行
    V(rw); count++;
    V(mutex);
    reading;
    P(mutex);
    count--;
    if(count == 0){ V(rw);
    }
    V(mutex);
    }
}
```

<table><tr><td colspan="4">读者-写者</td></tr><tr><td rowspan="4">规定</td><td colspan="3">允许多个读者可以同时对文件进行读操作</td></tr><tr><td colspan="3">只允许一个写者往文件中写信息</td></tr><tr><td colspan="3">任意一个写者在完成写操作之前不允许其他读者或写者工作</td></tr><tr><td colspan="3">写者执行写操作前，应让已有读者和写者全部退出</td></tr><tr><td rowspan="4">互斥关系</td><td>写者和读者写者都互斥</td><td colspan="2">rw=1</td></tr><tr><td rowspan="2">读者之间不互斥，但读者走完了才能让写者进入，所以需要计数器count来记录读者数量</td><td>count不必是信号量，因为不需要排队，也不限制读者上限</td><td>count=0</td></tr><tr><td>对count的访问必须互斥，否则可能有多个读者同时修改count，造成结果错误</td><td>mutex=1</td></tr><tr><td>相对写优先</td><td colspan="2">w=1</td></tr></table>

semaphore mutex=1; //用来实现互斥访问count  
semaphore rw=1; //实现写者和其他人的互斥

int count=0; //记录一下当前读者数量，不为0就不准写者进
semaphore w=1; //实现写者公平排队

writer(){
    while(1){
    P(w);
    P(rw);
    writing;
    V(rw);
    V(w);
    }
}

er(){
    while(1){
    P(w);
    P(mutex);
    if(count == 0){
    P(rw);
    }
    count++;
    V(mutex);
    V(w);
    reading;
    P(mutex);
    count--
    if(count == 0){
    V(rw);
    }
    V(mutex);
    }
}

```txt
semaphore count=4;//限制只有n-1个哲学家就餐
semaphore chopsticks[5]={1,1,1,1,1};
philosopher () {//第i个哲学家
    while(1){
    P(count);//来的慢的哲学家暂时吃不到饭
    P(chopsticks[i]);//先拿左边筷子
    p(chopsticks[(i+1)%5]);//再拿右边筷子
    eat
    V(chopsticks[i]);//放下左边筷子
    V(chopsticks[(i+1)%5]);//放下右边筷子
    V(count);//就餐结束
    }
}

semaphore chopsticks[5]={1,1,1,1};//初始化五根筷子
semaphore mutex=1;//筷子同时可用时才会拿
Pi(){
    while(1){
    P(mutex);//取筷子之前P互斥信号量，取不到筷子后面人也别取了
    P(chopstick[i]);//取左筷子
    P(chopstick[(i+1)%5]);//取右筷子
    V(mutex);//释放互斥信号量
    eat;
    V(chopstick[i]);//释放左筷子
    V(chopstick[(i+1)%5]);//释放右筷子
    think;
    }
}

semaphore chopsticks[5]={1,1,1,1},
philosopher () {//第i个哲学家
while(1){
    if(i%2==0){
    P(chopsticks[(i+1)%5]);//偶数位的哲学家拿右边的筷子
    P(chopsticks[i]);
    eat
    V(chopsticks[i]);
    V(chopsticks[(i+1)%5]);
    }
    if(i%2==1){
    P(chopsticks[i]);//奇数位的哲学家拿左边的筷子
    P(chopsticks[(i+1)%5]);
    eat
    V(chopsticks[i]);
    V(chopsticks[(i+1)%5]);}
}
```

装入和链接

<table><tr><td colspan="2">装入</td></tr><tr><td rowspan="3">绝对装入</td><td>事先知道程序将驻留在内存的什么位置</td></tr><tr><td>程序中的虚拟地址和实际物理地址完全相同</td></tr><tr><td>只适用于单道程序环境</td></tr><tr><td rowspan="4">可重定位装入(静态地址重定位)</td><td>根据内存当前的情况,将装入模块装入到内存的适当位置</td></tr><tr><td>装入时对地址进行重定位,即完成虚拟地址到物理地址的映射</td></tr><tr><td>地址变换在装入时一次性完成,以后不再改变,因此程序运行时不能在内存中移动位置,也就是说静态重定位就是给没有对换功能的存储系统准备的</td></tr><tr><td>没有对换功能的内存管理方式采用静态重定位</td></tr><tr><td rowspan="4">动态运行时装入(动态地址重定位)</td><td>在程序执行过程中进行地址变换,每次访问存储单元时才将虚拟地址转换为物理地址</td></tr><tr><td>为了使地址转换不影响指令的执行速度,需要重定位寄存器的支持</td></tr><tr><td>程序在内存中不必是连续的,一个程序可分为若干个目标模块,分别装入不相邻的存储区域</td></tr><tr><td>请求分页、动态分区分配(紧凑技术)采用动态重定位</td></tr></table>

链接（linking）是将各种代码和数据片段收集并组合成为一个单一文件的过程，这个文件可被加载（复制）到内存并执行。链接可以执行于编译时（compile time），也就是在源代码被翻译成机器代码时；也可以执行于加载时（load time），也就是在程序被加载器（loader）加载到内存并执行时；甚至执行于运行时（runtime），也就是由应用程序来执行。在早期的计算机系统中，链接是手动执行的。在现代系统中，链接是由叫做链接器（linker）的程序自动执行的。

库的情景。然而，应用程序还可能在它运行时要求动态链接器加载和链接某个共享库，而无需在编译时将那些库链接到应用中。

## 2. 装入时动态链接(Load-time Dynamic Linking)

这是指将用户源程序编译后所得到的一组目标模块，在装入内存时，采用边装入边链接的链接方式。即在装入一个目标模块时，若发生一个外部模块调用事件，将引起装入程序去找出相应的外部目标模块，并将它装入内存，还要按照图 4-4 所示的方式修改目标模块中的相对地址。装入时动态链接方式有以下优点：

<table><tr><td colspan="3">链接</td></tr><tr><td>静态链接</td><td colspan="2">在程序运行之前,先将各目标模块及它们所需的库函数,链接成一个完整的装入模块,以后不再拆开</td></tr><tr><td>装入时动态链接</td><td>将用户源程序编译后所得到的一组目标模块,在装入内存时,采用边装入边链接的链接方式</td><td>到底是全部调入还是根据调用情况调入?压根不是重点啊,别纠结了😊</td></tr><tr><td>运行时动态链接</td><td colspan="2">在程序执行中根据需要动态地将库函数加载到内存中和目标模块进行链接</td></tr></table>

单道程序环境

内存分为系统区和用户区

单一连续分配

用户区被一道用户程序独占

把整个用户空间分成几个固定大小区域，每个分区只装一个作业

固定分区分配

<table><tr><td>分区号</td><td>大小/KB</td><td>起始地址/KB</td><td>状态</td></tr><tr><td>1</td><td>1</td><td>20</td><td>已分配</td></tr><tr><td>2</td><td>4</td><td>21</td><td>已分配</td></tr><tr><td>3</td><td>32</td><td>25</td><td>已分配</td></tr></table>

分区使用表，按分区大小排队，各表项包括对应分区的起始地址、大小、状态

<table><tr><td>分区号</td><td>分区大小(KB)</td><td>分区始址</td><td>状态</td></tr><tr><td>1</td><td>50</td><td>85</td><td>空闲</td></tr><tr><td>2</td><td>32</td><td>155</td><td>空闲</td></tr><tr><td>3</td><td>70</td><td>275</td><td>空闲</td></tr><tr><td>4</td><td>60</td><td>532</td><td>空闲</td></tr><tr><td>5</td><td>...</td><td>...</td><td>...</td></tr><tr><td colspan="4">空闲分区表</td></tr></table>

<table><tr><td rowspan="5">分配算法</td><td>首次适应</td><td>空闲分区按照地址递增次序排列,每次分配内存,顺序查找第一个能满足大小的空闲分区,分配给作业</td></tr><tr><td>邻近适应(循环首次适应算法)</td><td>相比于首次适应,改为分配内存时从上次查找结束的位置开始继续查找</td></tr><tr><td>最佳适应</td><td>空闲分区按照容量递增排列,每次分配内存的时候找到最小的且能满足大小的空闲分区</td></tr><tr><td>最坏适应</td><td>空闲分区按照容量递减的次序排列,每次分配内存的时候找最大的空闲分区分配</td></tr><tr><td>伙伴系统</td><td></td></tr><tr><td rowspan="2">紧凑技术</td><td colspan="2">为了整合外部碎片,动态分区分配必须配合紧凑技术</td></tr><tr><td colspan="2">需要动态重定位寄存器的支持</td></tr><tr><td rowspan="2">分区的分配和回收</td><td>分配</td><td>根据系统的分配算法,找到空闲分区表中对应的分区,如果进程需要空间&lt;空闲分区空间,则把空闲分区分割后,多余的空闲空间留在空闲分区表中,根据需求排序,其余的分配给发出申请的进程</td></tr><tr><td>回收</td><td>进程运行完毕释放内存时,系统根据回收区的首址,从空闲表中找到对应插入点,根据情况选择是否与其他空闲分区合并</td></tr></table>

![](images/p10_a10e071f7cc9f52e560e1471e7a1639f13f13820ff393440ede4b221e67d8ef0.jpg)

![](images/p10_59ec762eaec2709116021de7f59ba8affa3e2ae2d2085f6e0d1b520bfa1ad84a.jpg)

<table><tr><td colspan="2">分段</td></tr><tr><td colspan="2">从程序员的角度提出,为了方便编程,可将进程按照逻辑分段(段的大小不一致),不对主存做任何划分!!!!</td></tr><tr><td>我怎么知道哪个段调入到主存的哪里了?</td><td>段号 段长 基址0 A 40K1 B 60K2 C 120K3 D 50K4 E 299K段表段表</td></tr><tr><td colspan="2">地址结构</td></tr></table>

![](images/p10_67c61f23d5ad29739e7581df5da589d9595892e342e0f548f4c609ad3f3c571c.jpg)

<table><tr><td colspan="3">段页式</td></tr><tr><td colspan="3">先把用户程序分成段,再把每个段分成页,并为每个段赋予一个段名,主存则划分页框</td></tr><tr><td colspan="3">地址结构</td></tr><tr><td rowspan="2">我怎么知道哪个段调入到哪个页框去了?</td><td colspan="2">每个进程建立一张段表,每个段对应一个段表项,段表项至少包括段号、页表长度、页表始址</td></tr><tr><td colspan="2">每个段有一张页表,每个页表项至少包括页号和页框号</td></tr></table>

<table><tr><td colspan="2">页、页框、页表、页表项</td></tr><tr><td>页与页框</td><td>页=页框</td></tr><tr><td rowspan="2">页与页表项</td><td>页表项保存的是页号到页框号的映射</td></tr><tr><td>一个进程有多少页,页表里就有多少个页表项</td></tr><tr><td>页表与页表项</td><td>页表由页表项组成</td></tr><tr><td rowspan="2">页表与页框</td><td>页表放在主存内核区,因为主存被划分为页框,因此页表就在页框里</td></tr><tr><td>普通页表可以占多个页框多级页表的每个页表最多只能占一个页框</td></tr><tr><td colspan="2">多级页表</td></tr><tr><td>构造</td><td>将页表(二级页表)分页,离散的存放在内存里,再来一张表(一级页表、顶级页表、页目录)记录它们的位置</td></tr><tr><td rowspan="2">特点</td><td>多级页表的每个页表最多都只能占一个页框</td></tr><tr><td>顶级页表的页表项个数=二级页表的个数</td></tr></table>

<table><tr><td>页目录号</td><td>页号</td><td>页内偏移</td></tr></table>

页目录号+页号就是划分多级页表前的虚页号

<table><tr><td rowspan="5">地址结构</td><td>根据页目录号字段确定顶级页表中的表项这个表项存放了二级页表所在页框号</td></tr><tr><td>根据页号字段确定二级页表中的表项这个表项存放了要找的页所在的页框号</td></tr><tr><td>将页框号拼上页内偏移字段即可得到物理地址</td></tr><tr><td>页目录号有n位,则页目录有2^n个表项</td></tr><tr><td>页号有n位,则每张二级页表有2^n个表项</td></tr></table>

<table><tr><td colspan="3">碎片问题</td></tr><tr><td rowspan="6">内部碎片</td><td>定义</td><td>给进程分的空间&gt;进程需要的空间</td></tr><tr><td rowspan="3">常见于</td><td>基本分页</td></tr><tr><td>单一连续分配</td></tr><tr><td>固定分区分配</td></tr><tr><td rowspan="2">不会产生内部碎片</td><td>基本分段</td></tr><tr><td>动态分区分配(有可能产生,但可能性较小)</td></tr><tr><td rowspan="4">外部碎片</td><td colspan="2">内存中因为太小没办法分配出去的空间</td></tr><tr><td>常见于</td><td>动态分区分配</td></tr><tr><td rowspan="2">不会产生内部碎片</td><td>基本分页</td></tr><tr><td>固定分区分配</td></tr></table>

<table><tr><td colspan="2">内存分配</td></tr><tr><td>固定分配</td><td>为每个进程分配固定数目的物理块,进程运行期间不再改变</td></tr><tr><td>可变分配</td><td>先为每个进程分配一些物理块,运行期间可以根据情况增加减少</td></tr><tr><td>局部置换</td><td>如果进程在运行中发现了缺页,只能从分配给该进程的n个页框中选择一页换出再调入一页,这样来保证分配给该进程的内存空间不变</td></tr><tr><td>全局置换</td><td>如果进程运行过程中发现缺页,OS会在空闲页框中取出一块分配给该进程,这种策略下凡产生缺页的进程都会获得新的页框,空闲页框队列中的页框用完时OS才能从内存中选择一页调出,被选择调出的页可能是任何一个进程的,被选中的进程拥有的页框会减少</td></tr></table>

![](images/p10_b477a0d8a042dfa49f92518e7151766da593f410e7cf25adbc1011ab3db5ce19.jpg)

可变分配全局置换

可变分配局部置换

<table><tr><td colspan="2">调页</td></tr><tr><td rowspan="2">对换区</td><td>对换区通常用连续分配方式组织磁盘块,因此读写速度更快</td></tr><tr><td>若对换区空间足够,所需页面将从对换区调入,在进程运行前需将与该进程有关的文件从文件区拷贝到对换区</td></tr><tr><td rowspan="2">文件区</td><td>文件区通常用离散分配方式组织磁盘块,因此读写速度更慢</td></tr><tr><td>若系统缺少足够的对换区空间,凡是不会被修改的文件都直接从文件区调入,这样换出的时候不用写回磁盘,而对于可能被修改的部分换出的时候调到对换区,以后需要再从对换区调入</td></tr><tr><td rowspan="3">UNIX方式</td><td>凡是未运行过的页面都从文件区调入</td></tr><tr><td>运行过被换出的页面放在对换区,下次从对换区调入</td></tr><tr><td>允许页面共享,进程请求的页面可能已被其他进程调入内存,此时就无需从对换区调入</td></tr><tr><td colspan="2">页面置换算法</td></tr><tr><td rowspan="2">最佳OPT置换算法</td><td>活在理论里的算法,每次选择未来最长时间不会被访问的页面进行淘汰</td></tr><tr><td>因为无法预知未来,所以暂时无法实现</td></tr><tr><td rowspan="2">先进先出FIFO置换算法</td><td>每次淘汰在内存里驻留最久的页面</td></tr><tr><td>FIFO算法可能发生Belady异常(为进程分配的物理块增多,缺页次数不减反增的异常现象)</td></tr><tr><td>最近最久未使用LRU置换算法</td><td>因为无法预测未来页面的使用情况,所以只能用过去的情况作未来情况的近似,LRU算法就是每次选择最近最久未被使用的页面淘汰</td></tr><tr><td rowspan="3">时钟CLOCK置换算法</td><td>给所有页面设置访问位,将内存中的所有页链接成一个循环队列,绕圈检查</td></tr><tr><td>访问位=0则换出
访问位=1则置0后扫描下一页</td></tr><tr><td>某一页被替换时,指针会指向被替换页面的下一页
(所以不是每次淘汰都重新从队头开始扫描)</td></tr></table>

(1) 从指针所指示的当前位置开始, 扫描循环队列, 寻找 $\mathrm{A} = 0$ 且 $\mathrm{M} = 0$ 的第一类页面,将所遇到的第一个页面作为所选中的淘汰页。在第一次扫描期间不改变访问位 $\mathrm{A}$ 。

(2) 如果第一步失败, 即查找一轮后未遇到第一类页面, 则开始第二轮扫描, 寻找 $A = 0$ 且 $\mathbf{M} = 1$ 的第二类页面, 将所遇到的第一个这类页面作为淘汰页。在第二轮扫描期间, 将所有扫描过的页面的访问位都置 0 。

(3) 如果第二步也失败, 亦即未找到第二类页面, 则将指针返回到开始的位置, 并将所有的访问位复 0 。然后重复第一步, 即寻找 $A = 0$ 且 $M = 0$ 的第一类页面, 如果仍失败, 必要时再重复第二步, 寻找 $A = 0$ 且 $M = 1$ 的第二类页面, 此时就一定能找到被淘汰的页。

<table><tr><td rowspan="2">改进型CLOCK置换算法</td><td>(访问位,修改位)</td></tr><tr><td>淘汰优先级: (0, 0) &gt; (0, 1) &gt; (1, 0) &gt; (1, 1)</td></tr></table>

页面置换过程中，刚刚换出的页面马上又要换入内存，刚刚换入的页面马上又要换出内存，这种频繁的页面调度称抖动

## 抖动

根本原因是分配给每个进程的物理块太少，已经不能满足进程正常运行的基本要求，每个进程运行时频繁的页面调度导致CPU利用率急剧下降

某进程对页面访问次序如下：

![](images/p10_abffdd60446fbf4e831a5a2228c539b8428e57b7fb30ea740fad3044f500a2ec.jpg)

假设工作集窗口尺寸为3，t1时刻工作集为{4,3,8}，t2时刻工作集为{7,4,5}  
假设工作集窗口尺寸为4，t1时刻工作集为{4,3,8,5}，t2时刻工作集为{7,4,5}

应用会把工作集窗口设置的很大，局部性好的程序工作集会比工作集窗口小很多驻留集的大小不能小于工作集

工作集与驻留集工作集驻留集

某段时间间隔内，进程要访问的页面集合

给进程分配物理块的多少

<table><tr><td colspan="2">文件的逻辑结构</td></tr><tr><td>顺序文件</td><td>有一系列记录按某种顺序排列的文件,其中的记录可以是定长或变长记录</td></tr><tr><td colspan="2"><img src="images/p10_2b7ca58e30f67d6c37e4527888c60f75465c389ec44c2800342d0d4b685bd32c.jpg"/></td></tr><tr><td>索引文件</td><td>为可变长记录文件建立一张索引表,为每个记录设置一个表项,来加速对记录的检索速度</td></tr><tr><td>关键字 逻辑地址Beokayy m0Jimmy m1McGill m2... ...</td><td>姓名居住地Beokayy 麦当劳Bang Bangkok Jimmy Albuquerque McGill Albuquerque Mike Los Santos ... ...</td></tr><tr><td>索引表</td><td>逻辑文件</td></tr><tr><td>索引顺序文件</td><td>顺序文件和索引文件结合的产物,为每个文件建立一张索引表时,不是为每一个记录建立一个索引表项,而是为一组记录中的第一个记录建立一个索引表项</td></tr><tr><td colspan="2">文件的物理结构</td></tr><tr><td>连续分配</td><td>要求为每一个文件分配一组相邻接的盘块,这样所形成的文件结构称为顺序文件结构,此时的物理文件称为顺序文件</td></tr><tr><td rowspan="7"><img src="images/p10_24802c8a8f591584afd2be8907956252cd58556e57249225f7e2348c72fa99ee.jpg"/></td><td>目录</td></tr><tr><td>file start length</td></tr><tr><td>count 0 2</td></tr><tr><td>tr 14 3</td></tr><tr><td>mail 19 3</td></tr><tr><td>list 28 3</td></tr><tr><td>f 6 2</td></tr><tr><td>隐式链接</td><td>文件目录的每个目录项中,都必须含有指向链接文件第一个盘块和最后一个盘块的指针。在每个盘块中都含有一个指向下一个盘块的指针</td></tr></table>

盘块号 下一块

![](images/p10_cd4a1ffd24cbb716ac52e944b703494026c035ea72706e9e98adf3f18e02d558.jpg)

![](images/p10_f1721c46f355a879e3900b89bd8f6566de3ab5eade987b3d14b193b8bb549fef.jpg)

<table><tr><td>把用于链接文件各物理块的指针显式地存放在内存的一张链接表中。这张表叫文件分配表 FAT,整个磁盘中仅设置一张。表的序号是物理盘块号,从 0 到 N-1.每个表项中存放链接指针(下一个盘块号)。</td></tr></table>

0 1 2 3

## 目录

4□ 5□ 6□ 7□ file index block
jeep 9

8 9 10 11

12□13□14□15□

16 17 18 19

20□21□22□23□

24 25 26 27

28□29□30□31□

32□33□34□35□

打开某个文件的时候只要把对应盘块的编号调入内存就可以了，不需要把整个FAT调入内存。所以应该把每个文件的所有盘块号集中的放在一起，这就是索引分配的思想。为每个文件分配一个索引块(表)，将分配给该文件的所有盘块号都记录在该索引块

## 目录

0 1 2 3

file index block
jeep 9

4 5 6 7

8 9 10 11

12 13 14 15

16 17 18 19

20 21 22 23

24 25 26 27

28 29 30 31

32 33 34 35

文件太大，索引块太多的时候，应该为这些索引块再建立一级索引，称主索引，这样就形成了二级索引分配方式。

## 外存管理

## 空闲表法

属于连续分配方式，和内存的动态分配方式差不多，为每个文件分配一块连续的存储空间，再为所有外存的空闲区域建立一张空闲表

<table><tr><td>序号</td><td>第一空闲盘块号</td><td>空闲盘块数</td></tr><tr><td>1</td><td>2</td><td>4</td></tr><tr><td>2</td><td>9</td><td>3</td></tr><tr><td>3</td><td>15</td><td>5</td></tr><tr><td>4</td><td>...</td><td>...</td></tr></table>

空闲链表法

将所有空闲盘区拉成一条空闲链，根据构成链条元素，分成空闲盘块链和空闲盘区链

空闲盘块链

![](images/p10_a46037aefac9e86b462e92f98d80f39dd386e48997fd2150c00828d54865f707.jpg)

空闲盘区链
(假设首次适应算法)

![](images/p10_223dc3569caacd99ce33edcf378d6b044f948e67ea70fbbbe05af0ff38df71fe.jpg)  
位示图法

外存管理

利用二进制的0表示盘块空闲，1表示盘块已分配(反着也行)，这样所有盘块对应的比特构成一个集合，叫做位示图空闲盘块号栈中存放了本栈中空闲盘块的数量  
栈底记录的是下一个这样的一组数据所在的盘块号  
栈底如果是0，就是空闲盘块链的结束标志  
栈中除了栈底记录的是空闲盘块号栈  
其他记录的都是空闲的盘块  
栈是临界资源，需要互斥访问  
分配盘块时，从栈顶取出空闲盘块号分给用户，然后栈顶指针向下移动一位，记录空闲盘块的数量减1，若已经到了栈底，就把记录的下一个空闲盘块号栈所在的块调入内存，并把原栈底对应盘块分配出去  
回收同理，若栈满则存入盘块，再找新盘块作为栈底  
注：FAT也可以用于空闲空间管理

{空闲表法
空闲链表法
成组链接法  
![](images/p10_eddc81aa24ab1df4149b4ea03117169c8a9470051cb6195829ec33280a3b0de0.jpg)  
盘块情况

<table><tr><td>1</td><td>1</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td><td>1</td></tr><tr><td>1</td><td>1</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>1</td><td>1</td><td>1</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td></tr></table>

对应位示图

![](images/p10_631bb0e59c768b7addc904c219b0aaa51d69c7fa0217d5421403daa4bf20eab3.jpg)

<table><tr><td colspan="3">目录</td></tr><tr><td rowspan="3">FCB</td><td>基本信息</td><td>文件名、文件物理位置、文件逻辑结构、文件物理结构等</td></tr><tr><td>存取控制信息</td><td>文件主和各个用户的的存取权限</td></tr><tr><td>使用信息</td><td>文件的建立时间、上一次修改的时间、当前使用信息</td></tr></table>

<table><tr><td colspan="3">索引节点inode</td></tr><tr><td rowspan="7">磁盘inode</td><td>文件物理地址</td><td>也就是直接索引地址项、一级间址地址项等</td></tr><tr><td>文件链接计数</td><td>指向该文件的文件名的数量</td></tr><tr><td colspan="2">文件主标识</td></tr><tr><td colspan="2">文件类型</td></tr><tr><td colspan="2">文件存取权限</td></tr><tr><td colspan="2">文件长度</td></tr><tr><td colspan="2">文件存取时间</td></tr></table>

![](images/p10_26f88391992faa7963db8d026ba75b6e6f3c8b1222fa89e5f712d869260ee559.jpg)

<table><tr><td rowspan="6">内存inode又添加了</td><td colspan="2">内存索引节点编号</td></tr><tr><td rowspan="2">访问计数</td><td>当前正在使用该 inode 的引用数量</td></tr><tr><td>进程A和进程B打开文件1,文件1的访问计数=2</td></tr><tr><td colspan="2">状态</td></tr><tr><td colspan="2">逻辑设备号</td></tr><tr><td colspan="2">链接指针</td></tr></table>

<table><tr><td colspan="2">文件共享</td></tr><tr><td rowspan="2">硬链接</td><td>硬链接++则count++</td></tr><tr><td>硬链接--则count--</td></tr></table>

4-1文件系统基础.pptcount=2
文件物理地址

<table><tr><td rowspan="2">软链接</td><td>软链接增加，软链接创建的link文件对应的新inode的count恒为1</td></tr><tr><td>因为软链接只是一个独立的文件，默认情况下不会有其他硬链接指向它的 inode，也很少考虑删除软链接</td></tr></table>

![](images/p10_d786f678b3d25e9d6b1283ba650c94123422ae1f64a19e66bdf02ed81a25f17a.jpg)

磁盘读写速度最快，因为文件占用的盘块会处于一条或几条相邻的磁道上，磁头寻道时间最少

连续分配 (顺序表)

必须提供连续可用的磁盘块，容易产生外部碎片

必须事先知道文件的长度

插入和删除记录很麻烦

不适合会动态增长的文件

![](images/p10_56195f07723f1756b04784c10f55d8206155d9fb87be2da887c25983cd2ce568.jpg)

支持随机访问（索引块的第i个条目即为文件第i个块）

索引块增加了额外的存储空间开销

<table><tr><td colspan="2">常见系统调用</td></tr><tr><td rowspan="3">open(pathname,flags,mode)</td><td>pathname:要打开或创建的文件的路径</td></tr><tr><td>flags:控制文件打开模式的标志,如R(只读),W(只写)</td></tr><tr><td>mode:如果创建新文件,需指定文件的访问权限</td></tr><tr><td rowspan="3">read(fd,buf,count)/write(fd,buf,count)</td><td>fd:文件描述符,指向由`open()`打开的文件</td></tr><tr><td>buf:数据读取后存储的缓冲区指针</td></tr><tr><td>count:要读取的字节数</td></tr><tr><td>close(fd)</td><td>fd:文件描述符,指向由open()打开的文件</td></tr></table>

<table><tr><td colspan="2">打开文件表</td></tr><tr><td rowspan="4">系统打开文件表</td><td>整个系统只有一张,记录所有打开文件的情况</td></tr><tr><td>表项中包含文件的属性(文件物理地址等)</td></tr><tr><td>在OS导论中,文件第一次被打开时,会在系统打开文件表建立表项,后续如果再次被别的进程打开不再重复建立</td></tr><tr><td>在linux/unix中,每次使用open()都会在系统打开文件表建立一个表项</td></tr><tr><td rowspan="2">用户/进程打开文件表</td><td>每个进程一张,记录该进程打开文件的情况</td></tr><tr><td>表项中包含文件描述符、指向系统文件打开表表项的指针、进程对文件的读写指针等</td></tr></table>

整个系统中只有一张目录表，因此文件不能重名

![](images/p10_30ac5a657c56ab5349a673246092b775c4180bb558fdc5acdebe7e56cb10a232.jpg)

FCB=目录项

索引节点

模式

所有者

时间戳

块大小

计数

直接块

![](images/p10_e1939fc6024372f2c7e0ff27751ed6f645a460e748d552f85f79297fee1f74d0.jpg)

计算最大文件

1、直接索引地址项：直接索引的个数\*磁盘块大小

2、一级间址地址项：一级间址的个数\*（磁盘块大小/地址项大小）\*磁盘块大小

3、二级间址地址项：一级间址的个数\*（磁盘块大小/地址项大小）\*（磁盘块大小/地址项大小）
\*磁盘块大小

4、inode 决定文件个数上限，即便磁盘容量再大，文件个数的上限也由 inode 个数决定

<table><tr><td colspan="2">文件操作</td></tr><tr><td>创建文件</td><td>为新文件分配必要的外存空间,并且在文件目录中建立一个目录项,目录项中记录新文件的文件名、外存地址等</td></tr><tr><td>删除文件</td><td>从目录中找到要删除文件的目录项,使之成为空项,然后回收该文件占用存储空间</td></tr><tr><td>打开文件</td><td>将指定文件的属性从外存拷贝到内存系统打开文件表的一个表目中,用户可通过该连接直接得到文件信息,避免再次通过目录检索文件,用户不再需要文件时再用“关闭”系统调用关闭此文件,OS将其从打开文件表中删除</td></tr><tr><td>读文件</td><td>根据文件描述符查找用户打开文件表,再从系统打开文件表中找到被读文件在外存中的位置</td></tr><tr><td>写文件</td><td>根据文件描述符查找用户打开文件表,再从系统打开文件表中找到被写文件在外存中的位置</td></tr><tr><td>设置文件读写位置</td><td>上面两个读写操作只提供了对文件顺序存取的手段,每次只能从开始的一端读写,本操作可以设置读写指针的位置,读写文件时就不再每次从头开始</td></tr></table>

![](images/p10_91cef7b22d68264f1d5d90bd1f7e4d194fe3478bf408324b5196926df387bf67.jpg)

<table><tr><td colspan="2">组成</td></tr><tr><td>输入缓冲区和输出缓冲区</td><td>是在内存中开辟的两个缓冲区,用来暂存输入设备传入的数据和从输出井准备传给输出设备的数据</td></tr><tr><td rowspan="3">输入进程和输出进程</td><td>输入进程也称为预输入进程,模拟脱机输入时的外围控制机,将用户要求的数据从输入设备送到输入缓冲区,再存放到输入井</td></tr><tr><td>CPU需要输入设备时,直接从输入井读入内存</td></tr><tr><td>输出进程也称缓输出进程,用于模拟脱机输出时的外围控制机,把数据从内存传送并存放在输出井,输出设备空闲时再从输出井经过缓冲区输出到输出设备控制作业和磁盘井之间的信息交换,作业执行过程中发出输入输出请求时,操作系统调用井管理程序,控制信息输入输出</td></tr><tr><td>井管理程序</td><td></td></tr><tr><td rowspan="4">输入井和输出井</td><td>是在磁盘上开辟出来的两个存储区域,输入井模拟脱机输入时的磁盘,用来收容IO设备输入的数据</td></tr><tr><td>输出井模拟脱机输出时的磁盘,收容用户程序的输出数据</td></tr><tr><td>输入输出井中的数据一般以文件的形式组织管理,把这些文件称为井文件</td></tr><tr><td>一个文件仅存放某一个进程的输入或输出数据,所有进程的数据输入文件连接成一个输入队列,输出同理</td></tr><tr><td rowspan="3">特点</td><td>提高了IO速度</td></tr><tr><td>把独占设备改造成共享设备</td></tr><tr><td>实现了虚拟设备功能</td></tr></table>

特点

提高了IO速度

把独占设备改造成共享设备

实现了虚拟设备功能

就把它理解成按不同设备类型分出的不同的 IO 系统调用。

![](images/p10_78e73664f89d94a86e04d07dd4e77c128e13ca7460a76dfc90dbcb248aa01aa7.jpg)

<table><tr><td colspan="3">计组学过的三种IO控制方式</td></tr><tr><td rowspan="3">内核缓冲区</td><td>提前读</td><td>比请求更多地读取磁盘上的数据,保存在缓冲区,以备程序后续使用</td></tr><tr><td>延迟写</td><td>不会直接把数据写入到磁盘文件中,而仅仅是写入到缓冲区中,如果当前进程或其他进程再次访问该数据时,内核可以从直接从缓冲区中提供更新的文件数据</td></tr><tr><td>目的</td><td>减少io次数</td></tr><tr><td rowspan="3">用户缓冲区</td><td>提前读</td><td>从内核缓冲区拷贝比请求更多的数据,保存在用户缓冲区,以备程序后续使用</td></tr><tr><td>延迟写</td><td>不会把数据写入到内核缓冲区,而仅仅是写入到用户缓冲区中,如果当前进程或其他进程再次访问该数据时,可以从直接从用户缓冲区中提供更新的文件数据</td></tr><tr><td>目的</td><td>减少cpu变态次数</td></tr></table>

## 设备的分配与回收

## 系统设备表SDT

•
•
•
•
•

设备类

设备标识符

表目i

DCT

驱动程序入口

根据请求中物理设备名查找系统设备表SDT在SDT中找到该设备的DCT

## 控制器控制表COCT

控制器标识符:controllerid

控制器状态：忙/闲

与控制器连接的通道表指针

控制器队列的队首指针

控制器队列的队尾指针

申请设备的进程

从COCT的状态字段知道该控制器是否忙碌忙则将进程PCB挂在队尾否则把该控制器分配给进程

## 设备控制表DCT

DCTi

•
•
•
•
•

设备类型：type  
设备标识符:deviceid  
设备状态：忙/闲  
指向控制器表的指针  
重复执行次数或时间  
设备队列的队首指针

检查该设备是否在忙  
忙则利用设备队列排队  
不忙则根据安全性选择分配  
或在设备队列中排队

假设成功分配到设备，则顺着指针找到COCT

<table><tr><td>逻辑设备名</td><td>物理设备名</td><td>驱动程序入口地址</td></tr><tr><td>/dev/tty</td><td>3</td><td>1024</td></tr><tr><td>/dev/printer</td><td>5</td><td>2046</td></tr><tr><td colspan="3">...</td></tr></table>

1、整个系统设置一张 LUT，记录所有进程的分配情况，这样就不能有相同的逻辑设备名，多用户环境下难以做到。

2、每个用户设置一张 LUT，用户登陆时就为用户建立一个进程，同时建立LUT，并放入PCB中。

缓冲区管理

IO设备

![](images/p10_b5db4c59be951ae3d340a1e7c53926be106dd7f8ad5f4d3162783fba1a5830dc.jpg)

缓冲区

磁盘把数据输入到缓冲区时间为T OS将缓冲区数据传到用户区时间为M CPU的处理时间为C

T=C时，处理一块数据的时间是M+T或M+C

T>C时，处理一块数据的时间是M+T

单缓冲区

T<C时，处理一块数据的时间是M+C

每一块数据处理时间为Max(C,T)+M

![](images/p10_1ba3fa340e6fa35e5d9b71f94741e91da605e62a2acffc445681e1f3991c084a.jpg)

若C<T，可让块设备连续输入

若C>T，可使CPU不必等待设备输入

双缓冲区

每一块数据处理时间为Max(C+M,T)

## 设备驱动程序

接受上层软件发来的命令和参数，转换为与设备相关的底层操作序列(如逻辑盘块号转换为磁盘的磁道号、扇区号)

检查用户IO请求的合法性，了解IO设备的工作状态，传递与IO设备操作有关的参数，设置设备的工作方式

功能

发出IO命令，如果设备空闲则启动IO设备，设备忙碌则将请求者的请求挂在队列等待

及时响应由设备控制器发来的中断请求，根据其中断类型，调用相应的中断处理程序进行处理

<table><tr><td colspan="2">特点</td></tr><tr><td colspan="2">驱动程序是实现在与设备无关的软件和设备控制器之间通信和转换的程序,它将抽象的IO请求转换成具体的IO操作后传送给控制器,又把控制器中记录的设备状态和IO操作完成情况反映给请求IO的进程</td></tr><tr><td colspan="2">驱动程序与设备控制器和IO设备的硬件特性紧密相关,不同的设备要配置不同的驱动程序。但可以为相同的多个终端设置一个终端驱动程序</td></tr><tr><td>驱动程序与IO设备所采用的IO控制方式紧密相关,常用的IO控制方式是中断驱动和DMA方式</td><td>就是根据外设的类型来选择io方式,并且写驱动程序的,这两件事都取决于外设类型,由驱动完成</td></tr><tr><td colspan="2">驱动程序和硬件紧密相关,一部分必须用汇编语言书写</td></tr><tr><td colspan="2">驱动程序应允许可重入,正在运行的驱动程序常会再一次调用完成前被再次调用</td></tr></table>

![](images/p10_54e758c6f0474e0fb88f45a9b7a6a454f45698b9aa75e093cc0b879a13b802c1.jpg)

<table><tr><td>0</td><td>18</td><td>3839</td><td>5558</td><td>90100</td><td>150160</td><td>184200</td></tr><tr><td>18</td><td>20</td><td>16</td><td>3</td><td>32</td><td>200</td><td>16</td></tr></table>

![](images/p10_be708e91e6d74b3f143fdf9d0e94f2e8b83bc2a4da186b37c050702e15fde3f5.jpg)

磁盘调度算法

## 最短寻道时间优先SSTF

每次选择调度与当前磁头最近的磁道，让每次寻道时间最短，这种算法可能产生饥饿现象

---

<!-- 分块 11: p771-812 -->

# 408考研 Bok强化 (CS分册)

日拱一卒无有尽，功不唐捐终入海

Come on for the postgraduate
entrance examination

![](images/p11_53b419a4a4483f7494e7ebf8879fc2134ea5426abadc7c6e2f27e2e4cf484b0a.jpg)

![](images/p11_aa5bdc23c2c1c7281db5c304b96fde314f7b8fdeb3a574e1c5983b33e0759610.jpg)

![](images/p11_a6b6c8a7b3004feba6fab64a6b5d0b076f05002194c9754041bfb2d9fff1e7a0.jpg)

![](images/p11_edbefc94061e96d35eac53125e79dcb4fe6432719de813a2950030828c65d5fa.jpg)

![](images/p11_a673604163ded4df63a6cbef412c176efc3fea0beddea859b04d1f4e4c1561c4.jpg)

浮点数

表示格式

使非零浮点数在尾数最高数位上保持有效值

![](images/p11_5944118303d6cab3d27f594bb0c3cafe33380270ecc4072fd134647716e394af.jpg)

![](images/p11_a28bf85c9c5e7a99d6d44d89a0094cf5fdb3a6089a6237207f333cbff43e42a1.jpg)

增加存储单元（存储字）个数  
![](images/p11_a7ee584e39677d652a5ba3a4c37beef98e8ca74a32d70f6964f7aa61a0936ff7.jpg)

![](images/p11_5b1055287d72ee6d466b3dbcce788f5b29c362ace9ad592ccd536c802f6e206e.jpg)

![](images/p11_55365d8fb7159ee91d8f8737383ca1cc7a2e2c52a408b48af7e11c084a046f4b.jpg)

## 过程

![](images/p11_47c4f9e3f8d88ff891c6af752c266c1ed81a1baf01e7df6a171a5acfe167490b.jpg)

![](images/p11_587a2ba2317c5650c0c13892c2c19ee679b0d3957fd64a3744b4ac2f460c3c90.jpg)

ISA（指令集体系结构）

ISA完整定义了软件和硬件之间的接口，是机器语言/汇编语言程序员熟悉的

指令格式，指令寻址方式，操作类型，每种操作对应的操作数的相应规定

操作数的类型，操作数寻址方式，按大端/小端存放

内容

程序可访问的寄存器编号、个数、位数，存储空间的大小和编址方式

指令执行过程的控制方式等，包括程序计数器、条件码定义

![](images/p11_0257a53f54062e1512c5977fe3d4dfd4675cacb3a8e190f476ab634bdc8f1123.jpg)

硬布线

微程序

访存指令不受限制

## 扩展操作码

假设指令字长为 16 位，操作数的地址码为 6 位，指令有零地址、一地址、二地址 3 种格式。

1) 设操作码固定, 若零地址指令有 $M$ 种, 一地址指令有 $N$ 种, 则二地址指令最多有几种?

2) 采用扩展操作码技术, 二地址指令最多有几种?

3) 采用扩展操作码技术, 若二地址指令有 $P$ 条, 零地址指令有 $Q$ 条, 则一地址指令最多有几种?

1、n 位操作码的指令共有 $2^{n}$ 条。

2、零地址+一地址+二地址+...一共 $2^{n}$ 条。

3、x 地址指令条数=2^(新扩展的操作码位数)\*(x+1 地址留下的扩展窗口数量)-给 x-1 地址留下的扩展窗口数量。

![](images/p11_25869bdddf8d0c964934af08e19ffddbee079be333b7539760b257d3cc687f53.jpg)

爆爱考

offset和PC直接加，不要管编码，结果不会错

offset是补码，n位补码表示范围是[-2^(n-1),+2^(n-1)-1]

相对寻址

PC+"1"+offset，这里的offset是偏移的地址数

计算目标地址

PC+"1"+offset\*4，这里的offset是偏移的指令条数

PC到底加多少取决于一条指令占多少个地址

观察指令长度和编址单位

汇编

熟悉常见助记符

编址单位、指令字长、指令地址可以互推

数据通路

1. 取指令并计算下一跳指令的地址、

指令执行过程

2.对指令操作码译码所有指令都做一样的事情

3.计算源操作数地址并取源操作数

4.数据操作

5.计算目的操作数地址并存结果

![](images/p11_00f3edcfcebfba2bad06509cc4c2ab57760d7b35a64bb8a4e757b21982ea28cc.jpg)

<table><tr><td colspan="2">冒险</td></tr><tr><td rowspan="2">结构冒险</td><td>不同指令争用同一功能部件产生资源冲突时产生的</td></tr><tr><td>设置多个功能部件</td></tr><tr><td rowspan="2">控制冒险</td><td>遇到改变指令正常执行顺序的情况,如转移、调用、返回指令时,会修改PC值,造成断流</td></tr><tr><td>对指令进行分支预测,尽早生成转移目标地址</td></tr></table>

## load/use冒险

<table><tr><td>指令</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>时钟周期</td></tr><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td><td></td><td></td><td></td></tr><tr><td>R[S8]&lt;-M[R[S5]]</td><td></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td><td></td><td></td></tr><tr><td>beq S4,S8,23</td><td></td><td></td><td>IF</td><td>阻塞</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i4</td><td></td><td></td><td></td><td>阻塞</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr></table>

<table><tr><td colspan="2">数据冒险</td></tr><tr><td colspan="2">写后读</td></tr><tr><td rowspan="4">load/use冒险</td><td>前一条指令为访存并将数据存储到寄存器
后一条指令需要使用该数据</td></tr><tr><td>load-use冒险在ID阶段进行检测，检测到后必须使Load后的两条指令停顿一个时钟周期后继续执行</td></tr><tr><td>配合数据旁路，将load指令M阶段取到的数据送到use指令的EX阶段</td></tr><tr><td>use指令先ID还是先阻塞都可以</td></tr><tr><td>数据旁路</td><td>从得到需要数据的流水段锁存器直接送至ALU的输入端</td></tr><tr><td colspan="2">插入气泡stall或空操作指令NOP</td></tr><tr><td colspan="2">将寄存器写口和读口分别控制在前后半个时钟周期内操作</td></tr></table>

指令

<table><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td colspan="2"></td></tr><tr><td>i2</td><td></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i3</td><td></td><td></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr></table>

指令

<table><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td rowspan="2"></td></tr><tr><td>i2</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr><tr><td>i3</td><td rowspan="4"></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr><tr><td>i4</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td></tr><tr><td>i5</td><td rowspan="2"></td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td></tr><tr><td>i6</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td></tr></table>

时钟周期

一次同时发射多条指令

超标量

CPI<1

指令

<table><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i2</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i3</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i4</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i5</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i6</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr></table>

# 将每个段更细地划分

超流水线

时钟周期变短

指令

时钟周期

<table><tr><td>i1</td><td>IF</td><td>ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td><td></td></tr><tr><td>i2</td><td rowspan="2" colspan="2"></td><td>EX</td><td rowspan="2" colspan="3"></td><td></td></tr><tr><td>i3</td><td>EX</td><td></td></tr><tr><td>i4</td><td rowspan="6" colspan="2">IF</td><td rowspan="3">ID</td><td>EX</td><td>Mem</td><td>WB</td><td></td></tr><tr><td>i5</td><td>EX</td><td rowspan="2" colspan="2"></td><td></td></tr><tr><td>i6</td><td>EX</td><td></td></tr><tr><td>i7</td><td rowspan="3">IF</td><td rowspan="3">ID</td><td>EX</td><td>Mem</td><td>WB</td></tr><tr><td>i8</td><td>EX</td><td rowspan="2"></td><td></td></tr><tr><td>i9</td><td>EX</td><td></td></tr></table>

把多条能并行的指令组合成一条具有多个操作码字段的超长指令

超长指令字

![](images/p11_ce461c6c3fdb0578d6bafef10aef58a522f44d632ba9e2229c1b9e1bdc03a8b3.jpg)

\- 存取时间 $T_{A}$ ：从CPU送出内存单元的地址码开始，到主存读出数据并送到CPU（或者是把CPU数据写入主存）所需要的时间（单位：ns, 1 ns = 10 $^{-9}$ s）

\- 存储周期 $T_{MC}$ : 连读两次访问存储器所需的最小时间间隔, 它应等于存取时间加上下一存取开始前所要求的附加时间, 因此, $T_{MC}$ 比 $T_A$ 大 (因为存储器由于读出放大器、驱动电路等都有一段稳定恢复时间, 所以读出后不能立即进行下一次访问。)

开始至信息被送到数据线上所需的时间, $T_{\mathrm{w}}$ 是指存储器接到写命令开始至信息被写入存储器所需的时间。

存储周期是指存储器进行一次读写操作所需要的全部时间,也就是存储器进行连续用写操作所允许的最短间隔时间。它应等于访问时间加上下一次存取开始前所要求的附加时间,一般用 ${T}_{\mathrm{M}}$ 表示。存储器中由于读出放大器、驱动电路等都有一段稳定恢复时间,读出后不能立即进行下一次访问。所以,一般 ${T}_{\mathrm{M}}$ 、 ${T}_{\mathrm{A}}$ 和 ${T}_{\mathrm{W}}$ 存在以下关系: ${T}_{\mathrm{M}} > {T}_{\mathrm{A}},{T}_{\mathrm{M}} > {T}_{\mathrm{W}}$

存储器的带宽 B 表示存储器被连续访问时可以提供的数据传送速率,通常用每秒钟传送信息的位数(或字节数)来衡量。

![](images/p11_4a1a815a2d91869c2ae70580534c568cf808d3c871f15b66f7d81b25c2ea9275.jpg)

DMA请求>NMI

做选择题时说的“中断”大概率不考虑NMI!

![](images/p11_1384b6473c4f37d3bf6598ffc91e33af0a2e5e1325c341c6b9580fcddf0facc6.jpg)

中断向量表：存放中断向量

多个中断先后到达，由到达次序决定处理顺序

![](images/p11_2d549ef33e4b76f946781b8a424bd3903cca4302562b820776a2b8b308436e5a.jpg)

<table><tr><td rowspan="2">中断服务程序</td><td colspan="4">屏蔽字</td></tr><tr><td>1号</td><td>2号</td><td>3号</td><td>4号</td></tr><tr><td>1号中断</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>2号中断</td><td>0</td><td>1</td><td>1</td><td>1</td></tr><tr><td>3号中断</td><td>0</td><td>0</td><td>1</td><td>1</td></tr><tr><td>4号中断</td><td>0</td><td>0</td><td>0</td><td>1</td></tr></table>

0表示允许中断，1表示屏蔽中断

I/O接口与I/O端口

![](images/p11_2257c69b7f40f9047809df7953308dd18d6cfa65fe4304ca4f64d7295263edc3.jpg)

![](images/p11_1ab20a4b718b9557384655b7155d39a679069bb96e80b068f0cdb0b7c91aa2a6.jpg)

## 程序中断方式

通过中断请求CPU转去处理，在处理的过程中完成数据传输，处理完毕后回到现行程序

CPU 与外设并行工作

特点

中断IO方式请求的是处理器的时间

基本思想：外设和CPU并行工作，外设向CPU发出中断请求，在可以响应中断的条件下，CPU再暂时中止正在执行的程序，转去执行中断服务程序为外设服务

![](images/p11_50d1723f944a0675ad2a0ae65a680cff863ad13540a8f792d54bc2e27f0e4cfb.jpg)

DMA

传送数据不经过CPU

采用“请求-响应”方式

主要用于磁盘等高速设备数据传送

特点

DMA方式请求的是总线控制权

CPU与外设并行工作

![](images/p11_52d5472b48beff185eec7c08a93cf33dc3f62a7641a889c1479aa06c26bf9bac.jpg)

1. 准备内存区

CPU执行一段初始化程序

1. DMA控制器的初始化

2. 设置传送参数

3. 向DMA控制器发送“启动DMA传送”命令，然后调度CPU执行其他进程，由DMA控制器掌权

工作流程

DMA控制器给出内存地址

2. DMA
数据传送读写线发命令

每完成一个数据传送，字计数值减1并修改主存地址，字计数器为0时完成所有IO操作

![](images/p11_cf33696e40ed5adcab4c4558d883ec8cbbc43b9ff9ad6517a0fcb6237f46e7c9.jpg)

宏观按数据块，微观按字

每个块只需要初始化一次，不考虑CPU访存的情况下，在传输过程中DMA控制器一个字一个字地在总线上传输（但这个不是周期挪用的单字传输！），最后进行后处理

3. DMA的后处理

字计数器为0时，发出DMA结束的中断请求信号给CPU，转入中断服务程序，做一些数据校验等后处理工作

计算CPU用于I/O或DMA的时间占整个CPU时间的百分比

用于I/O的时钟周期数/CPU在Is内能够提供的时钟周期数

## 方法

主频xHz=1s内CPU可以提供x个时钟周期

3.【2011】某计算机处理器主频为50MHz,采用定时查询方式控制设备A的I/O,查询程序运行一次所用的时钟周期数至少为500。在设备A工作期间,为保证数据不丢失,每秒需对其查询至少200次,则CPU用于设备A的I/O的时间占整个CPU时间的百分比至少是()。
A. 0.02% B. 0.05% C. 0.20% D. 0.50%

【2014】若某设备中断请求的响应和处理时间为 100ns，每 400ns 发出一次中断请求，中断响应所允许的最长延迟时间为 50ns，则在该设备持续工作过程中，CPU 用于该设备的 I/O 时间占整个 CPU 时间的百分比至少是（）。A. 12.5% B. 25% C. 37.5% D. 50%

【2019】某设备以中断方式与 CPU 进行数据交换, CPU 主频为 1GHz, 设备接口的数据缓冲寄存器为 32 位, 设备的数据传输率为 50KB/s。若每次中断开销 (包括中断响应和中断处理) 为 1000 个时钟周期, 则 CPU 用于该设备输入/输出的时间占整个 CPU 时间的百分比最多是 ( )。
A. 1.25%
B. 2.5%
C. 5%
D. 12.5%

【2009】某计算机的 CPU 主频为 500MHz，CPI 为 5（即执行每条指令平均需 5 个时钟周期）。假定某外设的数据传输率为 0.5MB/s，采用中断方式与主机进行数据传送，以 32 位为传输单位，对应的中断服务程序包含 18 条指令，中断服务的其他开销相当于 2 条指令的执行时间。请回答下列问题，要求给出计算过程。

(1) 在中断方式下，CPU 用于该外设 I/O 的时间占整个 CPU 时间的百分比是多少？

(2) 当该外设的数据传输率达到 5MB/s 时，改用 DMA 方式传送数据。假定每次 DMA 传送块大小为 5000B，且 DMA 预处理和后处理的总开销为 500 个时钟周期，则 CPU 用于该外设 I/O 的时间占整个 CPU 时间的百分比是多少？（假设 DMA 与 CPU 之间没有访存冲突）

【2018】假定计算机的主频为 500MHz，CPI 为 4。现有设备 A 和 B，其数据传输率分别为 2MB/s 和 40MB/s，对应 I/O 接口中各有一个 32 位数据缓冲寄存器。请回答下列问题，要求给出计算过程。

(1) 若设备 A 采用定时查询 I/O 方式，每次输入/输出都至少执行 10 条指令。设备 A 最多间隔多长时间查询一次才能不丢失数据？CPU 用于设备 A 输入/输出的时间占 CPU 总时间的百分比至少是多少？

(2) 在中断 I/O 方式下，若每次中断响应和中断处理的总时钟周期数至少为 400，则设备 B 能否采用中断 I/O 方式？为什么？

(3) 若设备 B 采用 DMA 方式，每次 DMA 传送的数据块大小 1000B，CPU 用于 DMA 预处理和后处理的总时钟周期数为 500，则 CPU 用于设备 B 输入/输出的时间占 CPU 总时间的百分比最多是多少？

## 计组大题解构

【2011】假定在一个8位字长的计算机中运行如下类C程序段：

```txt
unsigned int x = 134;
unsigned int y = 246;
int m = x;
int n = y;
unsigned int z1 = x - y;
unsigned int z2 = x + y;
int k1 = m - n;
int k2 = m + n;
```

若编译器将8个8位寄存器R1～R8分别分配给变量x、y、m、n、z1、z2、k1和k2。请回答下列问题：（提示：带符号整数用补码表示）

(1) 执行上述程序段后, 寄存器 R1、R5 和 R6 的内容分别是什么? (用十六进制表示)

(2) 执行上述程序段后, 变量 $m$ 和 $k1$ 的值分别是多少? (用十进制表示)

(3) 上述程序段涉及带符号整数加/减、无符号整数加/减运算，这四种运算能否利用同一个加法器辅助电路实现？简述理由。

(4) 计算机内部如何判断带符号整数加/减运算的结果是否发生溢出？上述程序段中，哪些带符号整数运算语句的执行结果会发生溢出？

【2017】已知 $f(n)=\sum_{i=0}^{n}2^{i}=2^{n+1}-1=\overbrace{11\cdots1}^{n+1位}$ ，计算 $f(n)$ 的C语言函数f1如下：

```c
int f1(unsigned n) {
    int sum = 1, power = 1;
    for (unsigned i = 0; i <= n - 1; i++) {
    power *= 2;
    sum += power;
    }
    return sum;
}
```

将 f1 中的 int 都改为 float，可得到计算 $f(n)$ 的另一个函数 f2。假设 unsigned 和 int 型数据都占 32 位，float 采用 IEEE 754 单精度标准。请回答下列问题：

(1) 当 $n = 0$ 时, f1 会出现死循环, 为什么? 若将 f1 中的变量 $i$ 和 $n$ 都定义为 int 型, 则 f1 是否还会出现死循环? 为什么?

(2) f1(23) 和 f2(23) 的返回值是否相等？机器数各是什么（用十六进制表示）？

(3) f1(24) 和 f2(24) 的返回值分别为 33554431 和 33554432.0，为什么不相等？

(4) $f(31) = 2^{32} - 1$ ，而 $f1(31)$ 的返回值却为 -1，为什么？若使 $f1(n)$ 的返回值与 $f(n)$ 相等，则最大的 $n$ 是多少？

(5) f2(127) 的机器数为 7F80 0000H，对应的值是什么？若使 f2(n) 的结果不溢出，则最大的 n 是多少？若使 f2(n) 的结果精确 (无舍入)，则最大的 n 是多少？

【2020】有实现 $x * y$ 的两个C语言函数如下：

```c
unsigned umul(unsigned x, unsigned y) {
    return x * y;
}
int imul(int x, int y) {
    return x * y;
}
```

假定某计算机M中ALU只能进行加减运算和逻辑运算。请回答：

(1) 若 M 的指令系统中没有乘法指令，但有加法、减法和位移等指令，则在 M 上也能实现上述两个函数中的乘法运算，为什么？

(2) 若 M 的指令系统中有乘法指令，则基于 ALU、位移器、寄存器以及相应控制逻辑实现乘法指令时，控制逻辑的作用是什么？

(3) 针对以下 3 种情况: ① 没有乘法指令; ② 有使用 ALU 和位移器实现的乘法; ③ 有使用阵列乘法器实现的乘法指令。

函数 umul() 在哪种情况下执行时间最长？哪种情况下执行的时间最短？说明理由。

(4) $n$ 位整数乘法指令可保存 $2 n$ 位乘积, 当仅取低 $n$ 位作为乘积时, 其结果可能会发生溢出。当 $n = 32$ , $x = 2^{31} - 1$ , $y = 2$ 时, 带符号整数乘法指令和无符号整数乘法指令得到的 $x * y$ 的 $2 n$ 位乘积分别是什么 (用十六进制表示)? 此时函数 $\mathrm{umul}()$ 和 $\mathrm{imul}()$ 的返回结果是否溢出? 对于无符号整数乘法运算, 当仅取乘积的低 $n$ 位作为乘法结果时, 如何用 $2 n$ 位乘积进行溢出判断?

【2012】假定某计算机的 CPU 主频为 80MHz, CPI 为 4, 平均每条指令访存 1.5 次, 主存与 Cache 之间交换的块大小为 16B, Cache 的命中率为 $99\%$ , 存储器总线宽带为 32 位。请回答下列问题:

(1) 该计算机的 MIPS 数是多少？平均每秒 Cache 缺失的次数是多少？在不考虑 DMA 传送的情况下，主存带宽至少达到多少才能满足 CPU 的访存要求？

(2) 假定在 Cache 缺失的情况下访问主存时, 存在 $0.0005 \%$ 的缺页率, 则 CPU 平均每秒产生多少次缺页异常? 若页面大小为 4KB, 每次缺页都需要访问磁盘, 访问磁盘时 DMA 传送采用周期挪用方式, 磁盘 I/O 接口的数据缓冲寄存器为 32 位, 则磁盘 I/O 接口平均每秒发出的 DMA 请求次数至少是多少?

(3) CPU 和 DMA 控制器同时要求使用存储器总线时, 哪个优先级更高? 为什么?

(4) 为了提高性能, 主存采用 4 体低位交叉存储模式, 工作时每 $1 / 4$ 个存储周期启动一个体。若每个体的存储周期为 $50 \mathrm{~ns}$ , 则该主存能提供的最大带宽是多少?

【2011】某计算机存储器按字节编址，虚拟(逻辑)地址空间大小为 16MB，主存(物理)地址空间大小为 1MB，页面大小为 4KB; Cache 采用直接映射方式，共 8 行; 主存与 Cache 之间交换的块大小为 32B。系统运行到某一时刻时，页表的部分内容和 Cache 的部分内容分别如下表所示，表中页框号及标记字段的内容为十六进制形式。

<table><tr><td>虚页号</td><td>有效位</td><td>页框号</td><td>···</td></tr><tr><td>0</td><td>1</td><td>06</td><td>···</td></tr><tr><td>1</td><td>1</td><td>04</td><td>···</td></tr><tr><td>2</td><td>1</td><td>15</td><td>···</td></tr><tr><td>3</td><td>1</td><td>02</td><td>···</td></tr><tr><td>4</td><td>0</td><td>—</td><td>···</td></tr><tr><td>5</td><td>1</td><td>2B</td><td>···</td></tr><tr><td>6</td><td>0</td><td>—</td><td>···</td></tr><tr><td>7</td><td>1</td><td>32</td><td>···</td></tr></table>

<table><tr><td>行号</td><td>有效位</td><td>标记</td><td>···</td></tr><tr><td>0</td><td>1</td><td>020</td><td>···</td></tr><tr><td>1</td><td>0</td><td>—</td><td>···</td></tr><tr><td>2</td><td>1</td><td>01D</td><td>···</td></tr><tr><td>3</td><td>1</td><td>105</td><td>···</td></tr><tr><td>4</td><td>1</td><td>064</td><td>···</td></tr><tr><td>5</td><td>1</td><td>14D</td><td>···</td></tr><tr><td>6</td><td>0</td><td>—</td><td>···</td></tr><tr><td>7</td><td>1</td><td>27A</td><td>···</td></tr></table>

请回答下列问题:

(1) 虚拟地址共几位，哪几位表示虚页号？物理地址共几位，哪几位表示页框号（物理页号）？

(2) 使用物理地址访问 Cache 时, 物理地址应划分成哪几个字段? 要求说明每个字段的位数及在物理地址中的位置。

(3) 虚拟地址 001C60H 所在的页面是否在主存中? 若在主存中, 则该虚拟地址对应的物理地址是什么? 访问该地址时是否 Cache 命中? 要求说明理由。

(4) 假定为该机配置一个四路组相联的 TLB 共可存放 8 个页表项, 若其当前内容 (十六进制) 如题下表所示, 则此时虚拟地址 024BACH 所在的页面是否存在主存中? 要求说明理由。

【2016】某计算机采用页式虚拟存储管理方式，按字节编址，虚拟地址为 32 位，物理地址为 24 位，页大小为 8 KB；TLB 采用全相联映射；Cache 数据区大小为 64 KB，按 2 路组相联方式组织，主存块大小为 64 B。存储访问过程的示意图如下。

![](images/p11_172dc9dfe4830f96edf9973de66c0b288e1f2ca51557f28c0d98da5a55fc94e5.jpg)  
请回答下列问题:

(1) 图中字段 A\~G 的位数各是多少?TLB 标记字段 B 中存放的是什么信息?

(2) 将块号为 4099 的主存块装入到 Cache 中时, 所映射的 Cache 组号是多少? 对应的 H 字段内容是什么?

(3) Cache 缺失处理的时间开销大还是缺页处理的时间开销大? 为什么?

(4) 为什么 Cache 可以采用直写策略，而修改页面内容时总是采用回写策略？

【2021】假设计算机 M 的主存地址为 24 位，按字节编址；采用分页存储管理方式，虚拟地址为 30 位，页大小为 4 KB；TLB 采用 2 路组相联方式和 LRU 替换策略，共 8 组。请回答下列问题：(1) 虚拟地址中哪几位表示虚页号？哪几位表示页内地址？

(2) 已知访问 TLB 时虚页号高位部分用作 TLB 标记, 低位部分用作 TLB 组号, M 的虚拟地址中哪几位是 TLB 标记? 哪几位是 TLB 组号?

(3) 假设 TLB 初始时为空, 访问的虚页号依次为 10, 12, 16, 7, 26, 4, 12 和 20, 在此过程中, 哪一个虚页号对应的 TLB 表项被替换? 说明理由。

(4) 若将 M 中的虚拟地址位数增加到 32 位，则 TLB 表项的位数增加几位？

【2010】某计算机字长为 16 位，主存地址空间大小为 128KB，按字编址。采用单字长指令格式，指令各字段定义如下表所示。

<table><tr><td>OP</td><td>Ms</td><td>Rs</td><td>Md</td><td>Rd</td></tr><tr><td colspan="5">源操作数 目的操作数</td></tr></table>

转移指令采用相对寻址方式，相对偏移量用补码表示，寻址方式定义如下表所示。

<table><tr><td>Ms/Md</td><td>寻址方式</td><td>助记符</td><td>含义</td></tr><tr><td>000B</td><td>寄存器直接</td><td>Rn</td><td>操作数=(Rn)</td></tr><tr><td>001B</td><td>寄存器间接</td><td>(Rn)</td><td>操作数=((Rn))</td></tr><tr><td>010B</td><td>寄存器间接、自增</td><td>(Rn)+</td><td>操作数=((Rn)),(Rn)+1→Rn</td></tr><tr><td>011B</td><td>相对</td><td>D(Rn)</td><td>转移目标地址=(PC)+(Rn)</td></tr></table>

注：(X)表示存储器地址 $\mathrm{X}$ 或寄存器 $\mathrm{X}$ 的内容

请回答下列问题:

(1) 该指令系统最多可有多少条指令？该计算机最多有多少个通用寄存器？存储器地址寄存器 (MAR) 和存储器数据寄存器 (MDR) 至少各需要多少位？

(2) 转移指令的目标地址范围是多少？

(3) 若操作码0010B表示加法操作(助记符为add), 寄存器R4和R5的编号分别为100B和101B, R4的内容为1234H, R5的内容为5678H, 地址1234H中的内容为5678H, 地址5678H中的内容为1234H, 则汇编语言为“add(R4),(R5)+”（逗号前为源操作数，逗号后为目的操作数）对应的机器码是什么(用十六进制表示)? 该指令执行后, 哪些寄存器和存储单元中的内容会改变? 改变后的内容是什么?

【2021】假定计算机 M 字长为 16 位，按字节编址，连接 CPU 和主存的系统总线中地址线为 20 位、数据线为 8 位，采用 16 位定长指令字，指令格式及其说明如下：

<table><tr><td>格式</td><td>6位</td><td>2位</td><td>2位</td><td>2位</td><td>4位</td><td>指令功能或指令类型说明</td></tr><tr><td>R型</td><td>000000</td><td>rs</td><td>rt</td><td>rd</td><td>op1</td><td> $R^{\lceil ra \rceil} \leftarrow R^{\lceil r \rceil}$  op1  $R[rt]$ </td></tr><tr><td>I型</td><td>op2</td><td>rs</td><td>rt</td><td colspan="2">imm</td><td>合ACU运算、条件转移和访存操作3类指令</td></tr><tr><td>J型</td><td>op3</td><td colspan="4">target</td><td>PC的低10位←target</td></tr></table>

其中，op1 \~ op3 为操作码，rs，rt 和 rd 为通用寄存器编号，R[r] 表示寄存器 r 的内容，imm 为立即数，target 为转移目标的形式地址。请回答以下问题：

(1) ALU 的宽度是多少位? 可寻址主存空间大小为多少字节? 指令寄存器、主存地址寄存器 (MAR) 和主存数据寄存器 (MDR) 分别应有多少位?

(2) R型格式最多可定义多少种操作? I型和J型格式总共最多可定义多少种操作? 通用寄存器最多有多少个?

(3) 假定 op1 为 0010 和 0011 时, 分别表示带符号整数减法和带符号整数乘法指令, 则指令 $01 \mathrm{~B} 2 \mathrm{H}$ 的功能是什么 (参考上述指令功能说明的格式进行描述)? 若 1, 2, 3 号通用寄存器当前内容分别为 B052H, $0008 \mathrm{~H}, 0020 \mathrm{~H}$ , 则分别执行指令 $01 \mathrm{~B} 2 \mathrm{H}$ 和 $01 \mathrm{~B} 3 \mathrm{H}$ 后, 3 号通用寄存器内容各是什么? 各自结果是否溢出? .

(4) 若采用 I 型格式的访存指令中 $\mathrm{imm}$ （偏移量）为带符号整数，则地址计算时应对 $\mathrm{imm}$ 进行零扩展还是符号扩展？

(5) 无条件转移指令可以采用上述哪种指令格式？

44. (14 分) 某计算机采用 16 位定长指令字格式, 其 CPU 中有一个标志寄存器, 其中包含进位/借位标志 CF、零标志 ZF 和符号标志 NF。假定为该机设计了条件转移指令, 其格式如下:

<table><tr><td>15</td><td>11</td><td>10</td><td>9</td><td>8</td><td>7</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>C</td><td>Z</td><td>N</td></tr></table>

其中, 00000 为操作码 OP; $C 、 Z$ 和 $N$ 分别为 CF、ZF 和 NF 的对应检测位, 某检测位为 1 时表示需检测对应标志位, 需检测的标志位中只要有一个为 1 就转移, 否则不转移。例如, 若 $C = 1$ , $Z = 0$ , $N = 1$ , 则需检测 CF 和 NF 的值, 当 CF = 1 或 NF = 1 时发生转移; OFFSET 是相对偏移量, 用补码表示。转移执行时, 转移目标地址为 $(\mathrm{PC}) + 2 + 2 \times \mathrm{OFFSET}$ ; 顺序执行时, 下条指令地址为 $(\mathrm{PC}) + 2$ 。请回答下列问题。

(1) 该计算机存储器按字节编址还是按字编址? 该条件转移指令向后 (反向) 最多可跳转多少条指令?

(2) 某条件转移指令的地址为 $200 \mathrm{CH}$ , 指令内容如下图所示, 若该指令执行时 $\mathrm{CF} = 0$ , $\mathrm{ZF} = 0$ , $\mathrm{NF} = 1$ , 则该指令执行后 PC 的值是多少? 若该指令执行时 $\mathrm{CF} = 1$ , $\mathrm{ZF} = 0$ , $\mathrm{NF} = 0$ , 则该指令执行后 PC 的值又是多少? 请给出计算过程。

<table><tr><td>15</td><td>11</td><td>10</td><td>9</td><td>8</td><td>7</td><td>0</td></tr><tr><td colspan="2">0 0 0 0 0</td><td>0</td><td>1</td><td>1</td><td colspan="2">1 1 1 0 0 0 1 1</td></tr></table>

(3) 实现 “无符号数比较小于等于时转移” 功能的指令中, $C 、 Z$ 和 $N$ 应各是什么?

(4) 以下是该指令对应的数据通路示意图, 要求给出图中部件①～③的名称或功能说明。

---

<!-- 分块 12: p813-813 -->

# 408考研 Bok强化 (CS分册)

日拱一卒无有尽，功不唐捐终入海

Come on for the postgraduate
entrance examination

---

<!-- 分块 13: p814-814 -->

![](images/p13_2e8fddcbb79303905857cd4cc37cdd6b908872bce299b2b769a97244d5b93551.jpg)

---

<!-- 分块 14: p815-815 -->

# 408考研 Bok强化 (OS分册)

日拱一卒无有尽，功不唐捐终入海

Come on for the postgraduate
entrance examination

---

<!-- 分块 15: p816-816 -->

![](images/p15_600c09bf9a3e3d1d12cd45564d061e6b8fc9337afa04a76d2a80c66fd1125f3a.jpg)

---

<!-- 分块 16: p817-817 -->

![](images/p16_f222cd222db0587caf0a74838996e72d90f572450c9f18131e6f6ec16c014878.jpg)

---

<!-- 分块 17: p818-818 -->

![](images/p17_d0d3a561a402c33ceb7c26813e558b6220c88ec14463b788265de4f1817db337.jpg)

---

<!-- 分块 18: p819-819 -->

![](images/p18_403308eab23c935cbceee6a52dea35e748e698c491f36fbce76c600349bfdd16.jpg)

---

<!-- 分块 19: p820-820 -->

![](images/p19_091ae00beaeac90c2ede35c5a92989404f195bb41d030a8a8e470472ad7e7e56.jpg)

---

<!-- 分块 20: p821-821 -->

![](images/p20_f222cd222db0587caf0a74838996e72d90f572450c9f18131e6f6ec16c014878.jpg)

---

<!-- 分块 21: p822-822 -->

![](images/p21_16a49fba57635906c7e4baed90d36e352784321a79647adb687284d84aa368a8.jpg)

---

<!-- 分块 22: p823-823 -->

![](images/p22_864bd6ebac5d719f65dad00ed08bb3d22b4a7e66d8dedb423ab6bc9646227910.jpg)

---

<!-- 分块 23: p824-824 -->

![](images/p23_11990e7e2b918603d608636e97323e79b422b7743d7d3d8f656223bfc77d1d23.jpg)  
Presented with xmind

---

<!-- 分块 24: p825-825 -->

![](images/p24_e0122565bd3986852c8bcd6e2cfada5aafdb312d55873416efa9877a2b34fe88.jpg)

---

<!-- 分块 25: p826-826 -->

![](images/p25_ff27edd99f44ac0aa04337435de68be740c31902b5b18ed7bbd5327d9e277375.jpg)

---

<!-- 分块 26: p827-827 -->

![](images/p26_55eae1fe5404b8c966bf7248dddf70cb2f9384961fc9737adb028cdee7259da0.jpg)

---

<!-- 分块 27: p828-828 -->

![](images/p27_b0faa3a9ebdd9790fb29721f1f1c9c04c54435a18073004d7e1d85a774f5c4e9.jpg)