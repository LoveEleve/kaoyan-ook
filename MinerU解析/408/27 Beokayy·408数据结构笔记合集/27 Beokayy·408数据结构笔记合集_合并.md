

---

<!-- 分块 01: p1-200 -->

## PART I 伐性表的定义和基操

## 1. 以性表的定义

线性表是具有相同数据类型的 $n$ 个数据元素的有限序列，其中 $n$ 为表长，当 $n = 0$ 时线性表为空表。

![](images/p01_f2b1242b20f2a737db58bf10c3ee23de201d13e6e98c6d29913e6bd453912f44.jpg)

a; 是线性表中“第i个”元素在线性表中的位置
(位置从1开始, 数且下标从0开始)

除第一个元素外，每个元素有且仅有一个直接前驱。  
除最后一个元素外，每个元素有且仅有一个直接后迷。

① 表中元素个数有限.

② 表中元素具有逻辑上的顺序性,有先后次序.

③ 表中元素都是数据元素,每个元素都是单个元素.

④ 表中元素数据类型都相同, 每个元素占有相同大小的存储空间.

![](images/p01_aa9163ad91474a9b75e24eb7423fcdab17772b3b04d5ee5273422d3e1821cffe.jpg)

2. 绒性表的基本操作 对表进行修改要加引用符号

InitList(&L) 初始代表一构造一个空表L，分配内存空间。  
DestroyList(&L) 错毁操作一销毁表L，并释放占用的内存空间。

ListInsert(&i,i,e) 插入操作一冗表的第i个位置上插入元素e.
ListDelete(&i,i,&e) 删除操作一删除表中第i个位置的元素，并用e返回删除元素的值.

LocateElem(L,e) 按值查找操作一任表1中查找具有给定关键字的元素.

GetElem (L,i) 按位查找操作一获取表1中第2个位置的元素的值.

length (L) 求表长一返回表L的长度,即L中数据元素的个数.

Printlist(1) 输出操作一按前后顺序输出成性表1的所有元素值.

Empty (2) 划空操作一若i为空表,则返回true,否则返回False.

# PART II 线性表的顺序表示

## 1、顺序表的定义

线性表的顺序存储又称顺序表。

它是同一组地址连续的存储单元依次存储线性表中的数据元素。从而使得逻辑上相邻的两个元素在物理位置上也相邻。

教旧下标

顺彦表

内存地址

$$
\begin{array}{c} a _ {1} \\ \hline a _ {2} \\ \hline \vdots \\ \hline a _ {n} \\ \hline \vdots \\ \hline \vdots \\ \hline \end{array}
$$

$$
L O C (A)
$$

$$
\text { LOC } (A) + \text { sizeof } (\text { ElemType })
$$

$$
\text { Loc } (A) + (n - 1) \times \text { Sizeof   (ElemType) }
$$

Maxsize-1

$$
\operatorname{Loc} (A) + (\max \text { Size } - 1) \times \text { Sizeof   (ElemType) }
$$

2. 顺序表的实现

![](images/p01_c93fb2212246098dd3e159b7a02db66d7247fda1c1013e2255da57f2c781d658.jpg)

(1) 静态分配

```txt
define MaxSize 10
typedef struct {
ElemType data[MaxSize];
int length;
} Sqlist;
```

八定义最大长度

11 数组存放数据

1) 顺序表当前长度

```c
L. data = (ElemType *) malloc(Sizef(ElemType) * InitSize);
malloc()返回一个指针,需要强制转型为你定义的数据元素类型指针。
malloc(),free()的头文件: #include<stdlib.h>
```

在内存中分配存储顺序表L的空间, 包括 MaxSize\*Sizeof(ElemType) 和存储器length的空间.

## (2) 动车分配

```c
define Zmitsize 10
typedef struct {
    ElemType *data; // 指示动态分配数目的指针
    int Maxsize;
    int length;
} SeqList;
```

## 动态、申请和释放内存空间（一片连接的存储空间）

## 3. 顺序表的特点

①随机访问, 即通过省地址和元素序号可在时间

0(1)内找到指定的元素。(链表还要内储指针)

② 仔猪密度高，每个活点只仔猪数据元素。

③ 插入删除所需移动大量元素.

④ 拓展容量不方便(即使是动态分配,拓展的时间复杂度也较高)

## 4. 顺序表基本操作的实现

## (1) 插入操作

```javascript
bool List+2n err (Sqlist & 2, int i, inte) {
if (i < 1) i > L.length + 1)
    return false;
if (L.length > MaxSize)
    return false;
for (int j = L.length; j >= 1; j--)    1) 判断的范围是否有效
    1) 判断存储空间是否已满
    1) 将第二个元素及之后的元素反存当
    L.data[i,j] = L.data[j-1]
    L.data[i-1] = e;
    L.length + t;
    return true;
}
```

## 最好: 表尾插入 $(i=n+1)\Rightarrow$ 元素后移函数不执行

## 最坏: 表头插入 $(i=1)$ ⇒ 执行 $n$ 求 ⇒ 0(n)

平均: 在第三个位置插入一个伪点的概率是 $\frac{1}{n+1}$

## (2) 打除操作

```txt
bool List+Delete(Sqlist+8i, inti, int&ei)
if (i < 1) i > l.length)
return false;
e = l.data[i-1];
for (int j = i; j < l.length; j++) 将第i个位值后的元素前移
l.data[j-1] = l.data[j];
k.length = -i
// 剪i的范围是否有效
// 将被删除的元素赋值给e
// 将第i个位值后的元素前移
```

最好: 144π除表尾 (i=n)⇒无须移动元素⇒0(1)

最坏: 册除表头(1=1)⇒移动除表头外所有元素
⇒0(n)

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
平均：任第i个位置删除一个伪点的概率是 $\frac{1}{n}$ $\Rightarrow i=1,$  循环不一次； $i=2,$  循环不二次

 $\Rightarrow$  平均循环次数 $=(n-1)p+(n-2)p\cdots+p=\frac{n(n-1)}{2}\cdot\frac{1}{n}$ $=\frac{n-1}{2}$ $\Rightarrow o(n)$
</div>

13) 按位查找

```objectivec
ElemType GetElem (Sqlist L, int i) {
return L.datati-1];
}
```

时间复杂度：0(11)

(4) 按值查找

```txt
int LocateElem(SeqList L, ElemType e) {
for (int i = 0; j < L.length; i++) if (L.data[i] == e)
    return j - 1; // 数且下称为i的元素值为e,
    return 0; 返回其位点i+1.
}
```

最好: 查找元素代表头 $\Rightarrow$ 比较,汉 $\Rightarrow  {0\left( 1\right) }$

最坏: 查找元素在表尾或不存任 $\Rightarrow$ 比较n次 $\Rightarrow 0(n)$

平均: 查找元素在第1个位置上的概率为 $\frac{1}{n}$

$\Rightarrow$ 每第1位,循环2次; 每第2位,循环2次...

$$
\begin{array}{r l} & {\Rightarrow \mathrm{平均分的次数} = 1 \cdot \frac {1}{n} + 2 \cdot \frac {1}{n} + \dots + n \cdot \frac {1}{n} = \frac {n (n + 1)}{2} \cdot \frac {1}{n}} \\ & {\Rightarrow 0 (n)} \\ & {= \frac {n + 1}{2}} \end{array}
$$

## PART III 线性表的链式表示

## 1. 单链表的定义

线性表的链式子储称为单链表。

它是指通过一组任意的存储单元来存储成性表

中的数据元素。（不要求连续大片空间但浪费存储空间；且不能直接查找，只可遍历查找）

<table><tr><td>data</td><td>next</td></tr></table>

存放元素 存放指向自身信息。后继の指針typedef struct LNode { // 足文节点类型
ElemType data; 等点... // 数据域
Struct LNode \*next; // 指针域
} LNode, \*Linklist;

引入头法点后,可以带来两个优点:

① 由于第一个数据法总的位置被存放压头法总的指针域中, 因此在链表的第一个位置上的操作和表上其他位置上操作一致, 无须进行并转不处理

四、插入新法点到第六个位置，要找到这一的法点，如果无

② 无记链表是否为空, 其头指针都指向头传出的非空指针, 因此空表和非空表的处理也就得到了统一. 判断空条件: $\mathrm{Null} = = \mathrm{L} \rightarrow \mathrm{next}$

头传点则
不存压第0
个位置.

2. 单链表上基本操作的实现

→不带头给点：L == NULL

(1) 采用头插法建立单链表 0117

![](images/p01_2ac09cd6b8270a6d3bc4a75292cfd131239895e3d43248844e362f7112ca85d2.jpg)

![](images/p01_290cd4cfa99fbb0ee9889e49697650ac918eaf82f9f415aeb06e52a8ba72a3ea.jpg)

```txt
LinkList List-HeadInsert(LinkList &L) { // 逆向建立单词表
    LNode *S;
    int X;
    L = (LinkList)malloc(sizeof(LNode)); // 创立头结点
    L → next = NULL; // 初始为空链表
    Scanf("%d", &X); // 输入结点的值
    while(X != 9999) { // 输入9999表示结束
    S = (LNode*)malloc(sizeof(LNode)); // 创建新结点
    S → data = X;
    S → next = L → next; → 现在是NULL!
    L → next = S; // 将新结点插入表中，L为头指向
    scanf("%d", &X);
    }
    return L;
}
```

![](images/p01_2584af2c627ea04ad685fe0f9fa7739577075dcdbe90227b41783972013fcc54.jpg)

(2) 采用尾子插法建立单链表 (2.1)

```c
LinkList List-Tai2nser4(LinkList &L) { 11正向建表
int x;
l = l LinkList)malloc(sizeof(LNode));
LNode *s, *r = l;    11 r为表尾指针
scanf("%d", &x);
while !x != 9999) {
    s = (LNode*)malloc(sizeof(LNode));
    s → data = x;
    r → next = s;
    r = s;    11s 屋插入表，r不断标几尾话点
    scanf("%d", &x);
}
r → next = Null;    11 屋话点指针值空
return L;
}
```

## (3) 接序号查找法总值 0(n)

从第一个结论出发顺指到next遍历,直到找到第一个结论为止.

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$LNode *GetElem(LinkList l, int i)$

int j = 1;
$LNode *p = l \rightarrow next$;
if (i == 0)
    return L;
if (i &lt; 1)
    return Null;
while (p &amp;&amp; j &lt; i) {
    p = p → next;
    j++;
}
return p;
}

11 计数，初始为1
11 第一个结点指针赋给p
11 若i等于0，则逐回头结点
11 若i无效，则返回Null
11 从第i个结点开始找
11 返回第i个结点的指针
若i大于表示则返回Null
</div>

## (4) 按值查找表强点

从单链表的第一个法总开始,由前往后依次比较表中各法总数据域的值,若某法总数据域的值等于给定值e,则返回该法总的指针.若没有这样的法总则返回Null.

```txt
LNode *locateElem(Linklist L, ElemType e) {
    LNode *p = l → next;
    while (p != NULL && p → data != e)
    p = p → next
    return p;
}
```

151 插入结点的操作 $O(n)/O(1) \rightarrow$ 插入新结点

插入结点操作将值为 x 的新结点插入到表的第二个位置上。先检查插入位置的合法性，然后找到待插入位置的前驱结点，即第i一个结点，再任其后插入新结点。

![](images/p01_01ad69ae36c9356ed1fd2e4f3e6456fbcbae8a9d52f6d892672690e9fffebaed.jpg)

P = Ge + Elem(L, i-1); // 查找插入位置的前向区结论
S → next = p → next; // ①
P → next = S; // ②

补充：前提操作 S\*插在\*P后, 再得 p→data s→data 交换

这里的前提是第一个法总的方针已知，所以不用遍历查找了。

11 将 \*s 信息插入到 \*p 之前的主要代码 $s \to next = p \to next$ ; $p \to next = s$ ;
temp = p → data;    11 交换数据域 $p \to data = s \to data$ ; $s \to data = temp$ ;

(6) 删除总结点操作 0(n)

先检查删除位置的合法性，后查找表中第一个
结点，即已被删除的前驱结点，再将其删除。

![](images/p01_b2637a2e364acd5cd07f6326853fdccac6bb8fb6afcabf04931b665a1cd8ed1c.jpg)

$P = \text{G}x + \text{Elem}(L, i-1);$ $q = p \rightarrow n \times t;$ $p \rightarrow n \times t = q \rightarrow n \times t;$ $\text{free}(p);$

11 查找册原位置的前提路径点

11令 $q$ 指向被删除信息

11. 将 \*q 点从链中断开

11. 禁放活点的存储空间

优化: 删除 \*P 活点可用删除 \*P 的后续活动来实现. 实际就是将其后续活动的值赋亏其自身, 然后删除后续活动. (21)

```txt
q=p→next;
p→data=p→next→data
p→next=q→next

free(q)

11和后通信点交换数据域
11将q信点断开
```

## (7) 求表长操作 (n)

```c
int Length (LinkList &L)
{
    LinkList p = L; // P 指针指向实话点
    int i = 0;
    While (p->next != Nuci) // 该点指针域不为零
    {
    i++; 
    p = p->next;
    }
    return i;
}
```

## 3、双链表

单链表只能从头法点依次顺序地向后遍历，访问后的链法点的时间复杂度为 $0.2(1)$ ，而前后链法点为 $0.2(1)$ 。

为了克服上述缺点，引入双链连贯，表中注点有两个指针+prior和next，分别指向其前后的注点和后继注点。

![](images/p01_42b9761ff0a77d3238e3f7778e33a1190dc90761157098aee40acc502b81fb50.jpg)

typedef struct DNodeJ

11定义性质类型

ElemType data;

11数据域

struct DNode \*prior,\*next; 11前驱和后驱指针

J DNode, \*DlinkList;

## (1) 双链表的插入操作 0(1)

![](images/p01_26472c2f64065e340a36ec2dafe2d621e738ca32cef5f878b297f7a9ab379418.jpg)

11.2.3 \*S话点插入到HP之后

$$
p \rightarrow n e x t \rightarrow p r i o r = s;
$$

$S \rightarrow  {prior} = p;$

p→next=S;

(2) 双链表的删除操作$p \rightarrow n \times t = q \rightarrow n \times t;$ $q \rightarrow n \times t \rightarrow p r i o r = p;$ $f r e e(q);$

![](images/p01_e6d24e00a477b78add2d6bb6d475572d7ae3d7d30c9222b68e873d885f3830d2.jpg)

## 4. 循环不链表

## (1) 循环单链表

循环连表与单链表的区别在于，表中最后一个法点的指针不是Null，而改为指向头法点，从而形成一个坏。

物理条件: $L = L \rightarrow n$ e x t

![](images/p01_1f2ffa022b2229c67ba0ee39d373d759c405ef751a574aac73c46da4f0e3da06.jpg)

循环链表可以从表中任意一点开始遍历整个表。

对循环不单连表设头指针, 对表尾进行操作即需 $O(n)$ , 而若设尾指针r, r→next则为头指针. 对表头与表尾进行操作都只需 $O(n)$ .

(单链表节点指针只能往后找而无法向前,但循环从任一话题开始都可以回到之前)

## (2) 缩环双链卷

头伤热的prior指针还要指向表层伤热.

![](images/p01_2ada2f1c9a44f3d641b6ebb739d9f195f0af7525a0d2f1e8a1d3cf2b4b42f568.jpg)

判空条件: $l = l \rightarrow next + k$ , $l = l \rightarrow prior$

## 5. 静争志·连表

静态连表借助数组来描述线性表的特征
间隔结构，分配一起片连续空间，各话总集中安置。

## 数组下标

游标

<table><tr><td>0</td><td>头</td><td>2</td></tr><tr><td>1</td><td> $e_2$ </td><td>6</td></tr><tr><td>2</td><td> $e_1$ </td><td>1</td></tr><tr><td>3</td><td> $e_4$ </td><td>-1</td></tr><tr><td>4</td><td></td><td></td></tr><tr><td>5</td><td> $e_3$ </td><td>3</td></tr><tr><td>6</td><td></td><td></td></tr><tr><td>7</td><td></td><td></td></tr></table>

对应

数据
元素
下一个流点
的数组下标

内存

逻辑上相邻,但物理上不相邻
(单链表) (静尽链表)

![](images/p01_b09738ba0dd92c58f90dcb04390e516515c5620f0b0e6d75ab127660f89da862.jpg)

数据元素 指向下一个法点的指针(地址)

#define Maxsize to
typedef struct {
ElemType data;
Int next; 11下一个元素的数组下标
} SLinkList[Maxsize];

竞争态表以next $t = -1$ 为结束的标志，其增删只需修改指数计，不用移动元素.

## PART IV 顺序表 vs 链表

1. 任取(读写)方式
顺存表可以顺存取,也可以随机存取.
链表只能从表头顺存取元素.

2、逻辑结构与物理结构
顺差表逻辑上相邻的元素物理位置也相邻。
链表逻辑上相邻的元素物理位置不一逆相邻，
对应的逻辑关系是通过指针链接来表示。

3. 查找、插入和删除操作

① 按值查找：顺房表无房时，0(n)；有房时，0( $\log_{2}n$ )；连表0(n)

② 接信查找：须存表支持随机访问，0(1)年连表只能通代，0(2)年均

③ 插入,删除: 顺应表平均需移动半个表长的元素,链表只需修改相关语点的好针域.

4. 空间分配

顺序表青年还存储空间不能扩充，动态存储来影响家数的。

链表法点空间只应需要时申请分配,只要有内存就可以分配较为灵活.

```c
按位序插入(带头结点) → 0(n)

bool ListInsert(LinkList &L.int i.ElemType e) {
    if (i < 1) return false;
    LNode *p;
    int j = 0;
    p = L;
    while (p != NULL && j < i - 1) {
    p = p > next;
    j++; }
    if (p == NULL) return false;
    LNode *s = (LNode *)malloc(sizeof(LNode));
    s->data = e;
    s->next = p->next;
    p->next = s;
    return true;
}
```

# PART I 梭

1. 木戈的基本概念

(1) 未来的定义

本线 (stack) 是只允许在一端进行插入或删掉操作的线性表.

$$
\begin{array}{c} \text { 出栈 } \\ \text { 进栈 } \\ \text { a5 } \\ \text { a4 } \\ \text { a3 } \\ \text { a2 } \\ \text { a1 } \end{array} \leftarrow \text { 棱顶 } \\ \leftarrow \text { 棱底 }
$$

校顶(TOP): 线性表允许进行插入删除的那一端.

不线底（B0410m）：固定的，不允许插入删除的那一端。

示例：不论任何元素的空表.

进栈次房: \(a\_1, a\_2, a\_3, a\_4, a\_5\)
出栈次房: \(a\_5, a\_4, a\_3, a\_2a\_1\) } \Rightarrow \begin{cases} \text{后进先出} \\ \text{Last In First Our} \end{cases}\)

本式的数学性质: $n$ 个不同元素进栈, 出栈元素不同排列的个数为 $\frac{1}{n+1} C_{2n}^{n}$ . (卡特兰数)

(2) 栈的基本操作

InitStack(&s) — 初始化一个空栈 s.

$\text{StackEmp} + y(s)$ 一判断一个栈是否为空, 若栈S为空则返回true, 否则返回false.

Push (8S, x) — 进栈, 宽栈 S 未满, 则将 x 加入使之成为新栈顶.

Pop(&s, x) — 击下线，若栈s非字，则单击栈顶元素，并用x返回.

GetTop(S,AX) — 读栈顶元素, 若栈S非差, 则用X返回栈顶元素.

DestroyStack(&S)一销毁栈，并释放栈占用的仔猪空间。

## 2. 桂的顺序存储结构

(1)顺序线的表现

采用顺序存储的栈称为顺序栈，它利用一组地
地连接的应指单元存放自栈府到栈顶的数据元
素，同时附设一个指针(10p)指示当前栈顶元素位置。

```c
#define MaxSize 50
typedef struct {
Elemtype data[MaxSize];
int top;
} SqStack;
```

线顶指针：S、top，初始时设置S、top=-1

校顶元素：S.data [S.top]

进栈操作: 栈不满时, 栈顶指针先加1, 再送值到栈顶元素.

出栈操作: 栈非实时, 先取栈顶元素值, 再将栈顶指针减 1.

顶指针减1.
栈多条件：S. top == -1.
栈满条件：S. top = MaxSize - 1
top →

线长：S、top+1

![](images/p01_6e0a07e326b4b47b2c7b3df8ea2b935622db98b1d7c0312e94075ee0578e1129.jpg)

## (2) 顺序式的基本运算

## ① 初始化

```txt
void 2nitStack(sqStack &s)  
s.top = -1;
```

## ② 核判学

```txt
bool StackEmpty(SqStackS)  
if (S.top == -1)  
return true;  
else  
return false;  
}
```

## ③ 进栈

```javascript
bool push (sqstack &s, ElemType x) {
if (s, top == MaxSize - 1) 11 档满报错
return false;
s.data[++s,top] = x; 11 指针无加1 再对式
return true;
}
s.top = s.top + 1;
s.data[s.top] = x;
```

## ④ 出木茂

```txt
bool Pop(SqStack &S, ElemType &x)  
if (S.top == -1)  
return false;
```

```javascript
x = S.data[S.top] ; 11先出栈, 指针再减了
return true;
↓
x = S.data[S.top];
s.top = S.top - 1;
```

## ⑤该帐顶元素

```txt
bool GetTop(SqStackS, ElemType &x) {
    if (S, top == -1)    11 模字报错
    return false;
    x = S.data[S, top];    11 x记录栈顶元素
    return true;
}
```

注意：以上top指向的是核顶元素，所以进栈操作为S.data[++s.top]=x，出栈操作为X=S.data[S.top-->]若栈顶指向初始化为S.top=0，即top指向核顶元素的下一位值，则入栈变为S.data[S.top++] = x，出栈变为X=S.data[--S.top]，核元条件为S.top=0，栈满条件为S.top==Maxsize.

## (3) 共享栈 011

利用栈底位置相对不变的特性，可以让两个顺序栈共享一个一座数组空间，将两个栈的栈底分别设置在共享空间的两端，两个栈顶向共享空间的中间延伸。

![](images/p01_d232ddda6ea4af4a5777f217f0842c6946ce78af1b8cd6175dca045a45911a76.jpg)

![](images/p01_6cbc5b92c512b7e6a67d05d249f996cf02f5e1e236516d873a74ad7096813ebd.jpg)

两个栈的栈顶指针都指向栈顶元素，top0=1时。0号楼为空，top1=Maxsize的1号楼为空。
仅当两个栈顶指针相邻（top1-to-p0=1）时，判断为栈满。
当0号楼进栈的top0先中21再赋值，1号楼进栈的top1无减1再赋值，出栈时刚好相反。

## 3. 桥的连式存储结构

采用链式存储的外线称为链栈，优点是便于多个栈共享存储空间和提高其效率且不存在栈满上溢的情况。

这里规定链栈没有头活总，lhead指向栈顶元素。

typedef Struct Linknode;
ElemType data;
Struct Linknode \*next;
} \* LiStack;

11数据域
11指标域
11模型型定义

![](images/p01_b6a3ba234fa500f7520ce20352ce3e299290a5f30d4067926d17c5a69bb60dc0.jpg)

# PART II 队列

1. 午人列的基本概念。

(1)队列的定义

队列(Queue)简称队,也是一种操作受限的线性表,只允许任表的一端进行插入,而任另一端进行删除.

先进先出
First 2n First Out

队头(Front): 允许删除的一项, 又称队首.

队尾(Rear): 允许插入的一端.

空环人列：不含任何元素的空表。

(2) 队列常见的基本操作

Zinit Queue ( & Q ) 一初始化队列,构造一个空队列 $Q$ .

QneueEmpty(Q)一列队列空,若队列Q为空返回true,否则还回false.

EnQueue(&Q,x)一入队,先队列Q未满,将X加入,使之成为新的队屋.

De Quenee(&Q,&x)一击队,若队列又非空,删除队头元素,并用x返回.

```c
define MaxSize 50
typedef struct {
    Elemtype data [MaxSize];
    int front, rear;
} SqQueue,
```

GetHead( Q, & x )—该队头元素、若队列Q非空, 则将队头元素赋值随x.

## 2、队列的顺序存储结构

(1) 诗人列颠的顺序好谱

队列的顺序实现是指分配一块连续的存储单元存放队列中的元素，并附设两个指针：队头指针front指向队头元素，队尾指针rear指向队尾元素的一个位置。

仰卧状态 (队头条件) Q·front == Q·rear == 0

进队操作: 队不满时,先选值到队尾元素,再将队尾指标加1.

出队操作: 队人不至时, 先取队头元素值, 再将队头指标加1.

```javascript
bool EnQueue (SqQueue &Q, ElemType x) {
    if(队列已满)
    return false;
    Q.data [Q.rear] = x;
    Q.rear = (Q.rear + 1) % MaxSize;
    return true;
}

(Q.rear + 1) % MaxSize == Q.font;
```

```txt
bool DeQueue (SqQueue &Q, ElemType &X) if (Q.rear == Q.front)
    return false;
x = Q.data [Q.front];
Q.front = (Q.front + 1) / Max Size;
return true;
```

$$
\begin{array}{c c c}&\text {rear} \rightarrow\\\hline&\\\text {front} \rightarrow\\\text {rear} \rightarrow\end{array}\quad\begin{array}{c c c}&\text {e}\\&d\\&c\\&b\\&a\\\text {front} \rightarrow\end{array}\quad\begin{array}{c c c}&\text {rear} \rightarrow\\&e\\&d\\&c\\&b\\&\\&\end{array}\quad\begin{array}{c c c}&\text {front} \rightarrow\\&e\\&\\&\end{array}\quad\begin{array}{c c c}&\text {rear} \rightarrow\\&f r o n e \rightarrow\\&e\\&\\&\\&\\&\\&\end{array}
$$

当队列中只有一个元素时，Q.rear==MaxSize.但此时队列非言，所以这个不能作为队列满的条件.

## (2) 分自由不队列

把存储队列元素的表从逻辑上齐视为一个环。
当队首指针Q.front=MaxSize-1后，再前进一个位置
就自动到0，可以利用除法取余运算(%)实现。
初始时：Q.front=Q.rear=0
队首指针进1：Q.front=(Q.front+1)%MaxSize
队尾指针进1：Q.rear=(Q.rear+1)%MaxSize
队列长度：1Q.rear+MaxSize-Q.front)%MaxSize
出队入队时：指针都接顺的补方向进1。

① 牺牲生一个单元来区分队字和队满，入队时少用一个队到单元，则队头指针应队尾指针的下一位置作为队满的标准。

![](images/p01_2225fa7e2900db517b4a1467b672ab15934a0a6050c80c775e5cc61fb8be9f4b.jpg)

队人满：(Q·rear+1)%MaxSize==Q·front
队人应：Q·front==Q·rear
队人列中元素个数：
(Q·rear-Q·front+MaxSize)%MaxSize

② 类型中增设表示元素个数的数据成员.
队空: $Q \cdot Size == 0$ 队满: $Q \cdot Size == MaxSize$ } 都应在 $Q \cdot front = Q \cdot rear$

③ 类型中增设tag数据成员以区别1. 每次删除操作成功时，令tag=0. 每只插入操作成功时，令tag=1. 队式：Q.front==Q.rear 且 tag=0  
负责人：Q.front==Q.rear 且 tag=1

## (3) 分循环队列的操作

## ① 初始化

```javascript
void InitQnene(Sqqnene&Q) {
Q.rear=Q.front=0;
}
```

## ② 午作人宝

```javascript
bool is Empty(SqQnene Q) {
    if Q.rear==Q.front) return true;
    else return false;
}
```

## ③ 入人

```txt
bool EndQnene(Sqqnene & Q, ElemType x) {
if (Q.rear + 1)% MaxSize == Q.front) 11P人满足
return false;
Q.data [Q.rear] = x;
Q.rear = (Q.rear + 1)% MaxSize;
return true;
}
```

```txt
bool tn Qnene (SqQnene &Q, ElemType &x) {
if (Q.rear == Q.front)
return false;
x = Q.data [Q.front];
Q.front = (Q.front + 1) % MaxSize;
return true;
}
//队头指针加工取模
```

## 3、队列自助连线式应门者结构

以部队列的连式存留

队列的车连式表示称为车连队列，它实际上是一

个同时带有队头指针和队头指针的单链表

![](images/p01_c266a0a48bfb37b290fc75cc0ccfdab8c4d5fcc24477b6be543451f3a5ae5eb5.jpg)

不带头该点的连队队列

```c
typedef struct LinkNode { 11串连式队列法名
    ElemType data;
    struct LinkNode *next;
} LinkNode;
typedef struct {
    LinkNode *front, *rear;
} LinkNode;
```

网单链表表示的链式队列特别适合于数据元素变动比较大的外情形，而且不好在队列满且产生溢出的问题。

```txt
(2) 短式队列的基本操作
① 初始化 → front → 头 → NULL

void In1(Queue(LinkQneve &Q)i
    Ⅱ建立头法总
    Q.front = Q.rear = LinkNode *)malloc(sizeof(LinkNode));
    Q.front->next = NULL;  Ⅱ初始为空
```

## ②年非人言

```javascript
bool Is Empty (linkQueue Q) {
    if (Q.front == Q.rear)
    return true;
    else return false;
}
```

## ③ 入队

```c
void EnQueue(LinkQueue &Q, ElemTypeX) {
    LinkNode *s = LinkNode *j) malloc (size of LinkNode);
    s → data = x;
    ① s → next = Null;
    ② Q、rear → next = s; front → 头
    ③ Q、rear = s;
}
```

## ④ 出队

```javascript
bool DeQnewel(LinkQueue &Q, flemType&X)  
if (Q.front==Q.rear) return false; // 客队  
LinkNode *p=Q.front→next;  
x=p→data;  
Q.front→next=p→next;
```

```txt
if (Q.rear == p)
    Q.rear = (Q.front):
    free(p);
    return true;
}
```

## 4. 双端队列

双方部队列是指分队两端都可以进行入队和部队操作的队列，其元素的逻辑结构仍是线性结构。

```txt
插入 → 前端 ← 后端
删除 → a1 a2 a3 … an-1 an ← 插入
删除 ← 删除
```

$\left\{ \begin{array} { l } { \text {车的出受限的双端队列 } } \\ { \text {输入受限的双端队列 } } \end{array} \right.$

## PART Ⅲ 栈和队列的应用

## 1. 本线在括号匹配中的应用

算法思想：

(1) 初站设置一个空栈, 顺序读入括号.

(2) 若是在括号，则要么使置于栈顶的最急迫期待得以消解，要么不合法（即括号序列不匹配，退去程序）

(2) 若是左括号，则作为一个新的更急迫的其特征在入栈中，自然使原有的后栈中的所有未清晰率的其特征急迫性下降了一级。算法结束后，栈为字，否则括号序列不匹配、

```c
#define MaxSize 10
typedef struct {
    char data [MaxSize] i
    int topi
} SqStack;
bool bracketCheck (char str[1, int length) {
Sqstack S;
InitStack(S);
for(int i=0; i<length; i++) {
    if (str[i]==('|| str[i]==['|| str[i]=='f') {
    Push(S, str[i]);
    }
    else {
    if (StackEmpty(S)) return false;
    char topElem;
    Pop(S, topElem);
    }
}
```

```javascript
if (str[i] == ' )' && topElem != ' ( )
    return false;
if (str[i] == ' I' && topElem != ' ['
    return false;
if (str[i] == ' }' && topElem != ' {'
    return false;
}
return StockEmpty(s);
```

2. 核在表达式求值中的应用

(1) 中溜、后溜、前溜表达式

(2)中混转后混的手真方法:

① 百角总中缀表达式中各个运算符的运算顺序

② 选择下一个运算符，按照「右操作数、右操作数运算符」的方式组合成一个新的操作数

③ 如果还有运算符没被处理, 就继续②.

![](images/p01_f4437965a4122001f6601dffccac55ec8bff09f562cd6a78a4c48b2ac5627f56.jpg)

$ABCD - *\ + EF1 -$

tips: 左优先, 只要左边的运算符能先计算, 就先算左边的.

(3) 后缀表达式的计算(机算)

用栈实现后缀表达式的计算：

① 从左分五角扫描下一个元素,直到处理完所有元素.

② 若扫描到操作数则任入下线,并回到①.
否则执行③.
先出线的是否操作数

③ 若扫描到运身待, 则单击两个栈顶元素, 打行相应运算, 运算结果返回栈顶, 回和①.

(4) 中旋转前缀的手身方法：

① 确定中数表达式中各个运算符的运算顺序

② 选择下一个运真符，按照「运算符左操作数右操作数」的方式组合成一个新的操作数

③ 如果还有运身尚未被处理，就很获②

![](images/p01_0458c286ca0ef0c6c541dd7b5db38ad93edb3431aaeb05c65e78f17e36ec8a10.jpg)

tip: 石优先, 只要右边的运算符就先计算, 就优先算右边.

(5) 前缀表达式的计算(机算)
用栈呈现前缀表达式的计算:

① 从右移为扫描下一个元素,直到处理完所有元素.

② 若扫描到操作数则嵌入栈，并回到①，否则执行②。先出栈的是左操作数

③若扫描到运身背,则弹出两个栈顶元素,执行相应运身,运身结果压回栈顶,回到①(6) 中分级表达可轻后缀表达式(机算)
初始化一个栈, 用于保存暂时还不能确定运算
顺序的运算符.

人从到石处里各个元素，直到末尾。

① 遇到操作数: 直接加入后缀表达式.

② 遇利界限符: 遇利“(”直接入栈; 遇利“)”则依次弹出栈内运算符并加入后缀表达式,直到弹出“(”为止。

③ 遇到运算符: 依次弹出栈中优先级高于可等于当前运算符的所有运算符, 并加入后缀表达式. 若碰到“c”或栈宝则停止、之后再把当前运算符入栈.

按上述方法处理完所有字符后,寻找中剩余运算符依次弹出,并加入后的表达式.

例1. $A + B - C * D \mid E + F$

$A + B - C * D \mid E + F$

$$
\begin{array}{c c c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array}
$$

相同，则“+”弹出，“-”入栈

$A + B - C * D \mid E + F$

此时栈中没有优

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline * \\ \hline - \end{array}
$$

先级高于或等于“\*”的运算符，则“\*”入栈.

$$
A B + C
$$

$A + B - C * D \mid E + F$

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array}
$$

栈中优先级高方可
等于“4”的“1”和“一”
古栈，“4”入栈

${AB} + {CD} * {EI} -$

$A + B - C * D \mid E + F$

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array} \quad \begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array} \quad \begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array} \quad \begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array} \quad \begin{array}{c} 1 \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ - \\ + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + & + \end{array}
$$

与“1”优先及相同的“\*”出核，“/”入核.

$$
A B + C D *
$$

$A + B - C * D \mid E + F$

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array}
$$

“+”出才

$$
A B + C D * E I - F +
$$

## 例2. $A + B * (C - D) - E \mid  F$

$$
\begin{array}{c} \text {↑} \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array}
$$

A

$A + B * (C - D) - E / F$

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline * \\ \hline + \end{array}
$$

AB

$A + B * (C - D) - E / F$

$$
\begin{array}{c} \hline \\ \hline \\ \hline (\hline \\ \hline * \\ \hline + \end{array}
$$

AB

$A + B * (C - D) - E / F$

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline * \\ \hline + \end{array}
$$

ABCD-

$A + B * (C - D) - E / F$

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array}
$$

$ABCD - * + E$

$A + B * (C - D) - E / F$

$$
\begin{array}{c} \hline \\ \hline - \\ \hline 1 \\ \hline * \\ \hline + \\ \hline \end{array}
$$

ABC

$A + B * (C - D) - E / F$

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array}
$$

ABCD-\*\*

$A + B * (C - D) - E / F$

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array}
$$

$ABCD - * + EFI$

(7) 中缀表达式的计算(用栈实现)
用栈实现中缀表达式的计算:
初始化两个栈, 操作数组和运算符栈.
若扫描到操作数, 在入操作数组,
若扫描到运算符或界限符, 则于按照“中缀转后缀”的逻辑在入运算符栈(期间也会弹出运算符, 每当弹出运算符时, 就需要再弹出两个操作数组的栈顶元素并执行相应运算, 运算结果再在回操作数组)<|txt\_contd\_src|>
此函数的是不操作的

例1. $A + B - C \neq  D \mid  E + F$

先弹出的是石操作致

运算符减

操作机械

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array}
$$

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array}
$$

$A + B - C * D \mid E + F$

运算符械

操作机械

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array}
$$

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline A + B \end{array}
$$

$A + B - C * D \mid E + F$

运算符械

操作路线

$A + B - C \times D \mid E + F$

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline \text {米} \\ \hline \text {一} \end{array}
$$

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline c \\ \hline A + B \end{array}
$$

运算符械

![](images/p01_8bd127bc1f98b7f11b6323edf4863348c9f96887ad65c5bae41184ecd4d312b4.jpg)

操作路线

$$
\begin{array}{l} \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ (A + B) - (C * D) \end{array}
$$

$A + B - C * D \mid E + F$

运算符减

操作路线

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array} +
$$

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ (A + B) - (C + D) / E \end{array}
$$

$A + B - C * D \mid E + F$

运算符械

操作路线

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array}
$$

$$
\begin{array}{c} \hline \\ \hline \\ \hline \\ \hline \\ \hline \\ \hline \end{array}
$$

$$
(A + B) - (C * D) / E + F
$$

## 3. 求式传递回中的应用

必须注意、逆向模型不能是循环不定义的。

其必须满足下面的两个条件：

递旧表达式(递旧体)

边界条件(递归出口)

丢致调闲时,需要用一个栈存储:

① 调围返回地址

② 实名

③ 向部变量

例1. 逆向算法求所乘每进入一层递回，就将递回调用所需信息压入栈顶。

```txt
//计算正整数 n!
int factorial (int n){
    if (n==0 || n==1)
    return 1;
    else
    return n*factorial(n-1);
}

int main() {
    //... 其他代码
    int x=factorial(10);
    printf("奥利给！");
}
```

![](images/p01_30161219ca93f824f91c9e9d85257396fdbbf061e1e3876e06717b3b27e5e402.jpg)

每退去一层递回，就从栈顶弹出相应信息。

## 4、队列在层次遍历中的应用

![](images/p01_31bc7f6fb2c0c59b27bcbf083d0efff566d45827d2ee9eb7f23b367e12207b00.jpg)

① 根结点入队.

② 若队室(所有法总都处理完毕), 则结束遍历, 否则重复③.

③ 队列中第一个结总出队，并访问之。若其有给孩子，则将给孩子入队；若其有给孩子，则将给孩子入队，返回②。

<table><tr><td>序</td><td>说明</td><td>队内</td><td>队外</td></tr><tr><td>1</td><td>A入</td><td>A</td><td></td></tr><tr><td>2</td><td>A出,BC入</td><td>BC</td><td>A</td></tr><tr><td>3</td><td>B出,D入</td><td>CD</td><td>AB</td></tr><tr><td>4</td><td>C出,EF入</td><td>DEF</td><td>ABC</td></tr><tr><td>5</td><td>D出,G入</td><td>EFG</td><td>ABCD</td></tr><tr><td>6</td><td>E出,H2入</td><td>FGN2</td><td>ADCDE</td></tr><tr><td>7</td><td>F出</td><td>GN2</td><td>ABCDEF</td></tr><tr><td>8</td><td>GN2出</td><td></td><td>ABCDEFGN2</td></tr></table>

## PART IV 数组和特殊矩阵

## 1. 数组的定义

数组是由 $n(n \geq 1)$ 个相同类型的数据元素构成的有限序列，每个数据元素称为一个数组元素。每个元素在 $n$ 个线性关系中的序号称为元素的下标，下标的取值范围为数组的值界。

数但是线性表的推广, 一倍数组可视为一个线性表, 二倍数组可视为其元素也是延长线性表的线性表, 以此类推.

数组一旦被定义, 其修数和淮界就不再改变, 因此,
除结构的初始化和销毁外, 数组只有仔取元素和
修改元素的操作.

## 2. 数组的存储结构

逻辑意义上的数组可采用计算机语言中的数组数据类型进行存储,一个数组的所有元素在内存中占用一段连续的容器空间.

一些数组 $A \in  D\ldots n - 17$ 的存储结合关系式为：

$$
\angle O C (a _ {i}) = \angle O C (a _ {0}) + i \times \angle D \leq i <   n)
$$

二位数组 $A_{2 \times 3}$ 接行优先存储, 设行下标和列下标的范围分别为 $[0, h_1]$ 与 $[0, h_2]$ , 则存储结构关系式为:

$$
\angle O C (a _ {i j}) = \angle O C (a _ {0, 0}) + [ i \times (h _ {2} + 1) + j ] \times 2
$$

$$
\mathrm{LOC} (a _ {i, j}) = \mathrm{LOC} (a _ {0, 0}) + [ i \times (h _ {2} + 1) + j ] \times L
$$

$$
A _ {2 2 3} = \left[ \begin{array}{l l l} a _ {0 0} & a _ {0 1} & a _ {0 2} \\ a _ {1 0} & a _ {1 1} & a _ {1 2} \end{array} \right] \quad \boxed {a _ {0 0}} \quad \boxed {a _ {0 1}} \quad \boxed {a _ {0 2}} \quad \boxed {a _ {1 0}} \quad \boxed {a _ {1 1}} \quad \boxed {a _ {1 2}}
$$

排列优先存储时，存储结构关系式为：

$$
\angle O C (a, i) = \angle O C (a _ {0}, 0) + [ j \times (h _ {1} + 1) + i ] \times b
$$

$$
\operatorname{LOC} \left(a _ {i, j}\right) = \operatorname{LOC} \left(a _ {0, 0}\right) + \left[ j \times \left(h _ {1} + 1\right) + i \right] \times L
$$

<table><tr><td> $A_{223} = \left[ \begin{array}{lll} a_{00} & a_{01} & a_{02} \\ a_{10} & a_{11} & a_{12} \end{array} \right]$ </td><td> $a_{00}$ </td><td> $a_{10}$ </td><td> $a_{01}$ </td><td> $a_{11}$ </td><td> $a_{02}$ </td><td> $a_{12}$ </td></tr></table>

## 3、车辙木矢郎车的压缩内诸

左、右有浮存：指为多个值相同的元素只分配一个存储空间，对零元素不分配存储空间。

特殊未知阵车: 指具有许多相同矩阵元素或零元素, 并且这些相同矩阵元素或零元素的分子有一点天规律性的未知阵车。

特殊矩阵的压缩存储方法：找出特殊矩阵中值相同的元素的分布规律，把那些呈现失规律性分布的值相同的多个矩阵元素在循环中得到一个存储空间中。

## (1) 对称天白阵

对于n阶对称未知阵，上三角区的所有元素和下三角区的对应元素相同，将对称未知阵
A[1…n][1…n]方文尼一係數目B[n(n+1)]27中，
只仅放下三角部分的元素、(手写优先)

<table><tr><td>BT[0]</td><td>BT[1]</td><td>BT[2]</td><td>BT[3]</td><td>...</td><td>BT $\frac{n(n+1)}{2}$ -1]</td></tr><tr><td> $a_{1,1}$ </td><td> $a_{2,1}$ </td><td> $a_{2,2}$ </td><td> $a_{3,1}$ </td><td>...</td><td> $a_{n,n}$ </td></tr></table>

托福优先，a问是第n个元素？

$$
\text {   与大小:   } \frac {n (n + 1)}{2}
$$

$[1+2+\cdots+(i-1)]+j\rightarrow\text{第}\frac{i(i-1)}{2}+j\text{个元素} \\\rightarrow k=\frac{i(i-1)}{2}+j-1\rightarrow\text{数组下标 从口开始}$ 数组元素下标之间的对应关系为：

$k = \left\{  \begin{array}{l} i\frac{\left( {i - 1}\right) }{2} + i - 1 \\  \frac{i\left( {j - 1}\right) }{2} + i - 1 \end{array}\right.$ $i > j$ (下三角区和主对角线元素) $i < j$ (上三角区元素 $a{j}_{i} = a{j}_{i}$ )

(2) 三角天骄车

$$
\left[ \begin{array}{c c c c} a _ {1, 1} & c & c & \dots c \\ a _ {2, 1} & a _ {2, 2} & c & \dots c \\ \vdots & \vdots & \ddots & \vdots \\ a _ {n, 1} & a _ {n, 2} & \dots & a _ {n, n} \end{array} \right]
$$

下三闭天阵中,上三闭区的所有元素均为同一常量,
传播思想与对称天阵
类似,不同在于最后要传播
对曲线上方的常量一次.

$B[0]B[1]B[2]B[3]B[4]B[5]$

$$
B [ \frac {n (n + n)}{2} ]
$$

<table><tr><td> $a_{1,1}$ </td><td> $a_{2,1}$ </td><td> $a_{3,2}$ </td><td> $a_{3,1}$ </td><td> $a_{3,2}$ </td><td> $a_{3,3}$ </td><td>...</td><td> $a_{n,1}$ </td><td> $a_{n,2}$ </td><td>...</td><td> $a_{n,n}$ </td><td>c</td></tr><tr><td>第1分3</td><td colspan="2">第2分3</td><td colspan="5">第3分3</td><td colspan="3">第n分3</td><td>常数项</td></tr></table>

$$
\mathrm{大小}: \frac {n (n + 1)}{2} + 1
$$

$$
k = \left\{ \begin{array}{l} \frac {i (i - 1)}{2} + j - 1 \\ \frac {n (n + 1)}{2} \end{array} \right.
$$

平行(下三角形和主对角线)
平行(上三角形)

$$
\left[ \begin{array}{l l l l} a _ {1, 1} & a _ {1, 2} & \dots & a _ {1, n} \\ & a _ {2, 2} & \dots & a _ {2, n} \\ & & \ddots & \vdots \\ & & & a _ {n, n} \end{array} \right]
$$

$B[0]B[1]B[2]B[3]B[4]B[5]$

$$
B [ \frac {m (n + 1)}{2} ]
$$

<table><tr><td> $a_{1,1}$ </td><td> $a_{1,2}$ </td><td>...</td><td> $a_{1,n}$ </td><td> $a_{2,2}$ </td><td> $a_{2,3}$ </td><td>...</td><td> $a_{2,n}$ </td><td>...</td><td> $a_{n,n}$ </td><td>C</td></tr></table>

第n33常数项

第133

第24

$$
k = \left\{ \begin{array}{l l} \frac {(i - 1) (2 n - i + 2)}{2} + (j - i) \\ \frac {n (n + 1)}{2} \end{array} \right.
$$

$i \leq j$ (三角区和对角线) $i > j$ (三角区)

(3) 三对闲暇阵

![](images/p01_a2a3a6f1fb4eadb9af5a51f9a8a7c3ad6a7ab542575a54e349a06ba26c4ac957.jpg)

对于n阶方阵A中任一元素a'i，当i'→j时，
有ai'i=0（1≤i，j≤n），则称为三对角矩阵（带次
矩阵）

三对闲天郎车A也可以采用压清存储，将3条对闲线上的元素按行优先方式存放在一直数组B中，且a...存放于B[0]中.

<table><tr><td>B[0]</td><td>B[1]</td><td>B[2]</td><td>...</td><td>...</td><td>...</td><td>B[3n-3]</td><td></td><td></td></tr><tr><td> $a_{1,1}$ </td><td> $a_{1,2}$ </td><td> $a_{2,1}$ </td><td> $a_{2,2}$ </td><td> $a_{2,3}$ </td><td>...</td><td> $a_{n-1,n}$ </td><td> $a_{n,1n-1}$ </td><td> $a_{n,n}$ </td></tr></table>

## $k = {2i} + j - 3$

若已知三对闲天郎车中某元素a:j方放于一张数组

B的第k个位置，则可得 $i = L(k+1)/3 + 1$ ， $j = k-2i+3$ 。

## 4. 禁疏天下车 → 十字链表 / 三元组

矢衍阵中非零元素的个数 $t$ ，相对矢衍阵元素的个数 $s$ 来说非常小，即 $s \gg t$ 的矢衍阵称为未知跃矢衍阵。

$$
m = \left[ \begin{array}{c c c c} 4 & 0 & 0 & 0 \\ 0 & 0 & 6 & 0 \\ 0 & 9 & 0 & 0 \\ 0 & 2 3 & 0 & 0 \end{array} \right] \xrightarrow [ \text {三元组} ]{\text {对应}} \quad \begin{array}{c c c} \text {行 列 值} \\ \hline i & j & v \\ \hline 0 & 0 & 4 \\ \hline 1 & 2 & 6 \\ \hline 2 & 1 & 9 \\ \hline 3 & 1 & 2 3 \\ \hline \end{array}
$$

稀疏短阵压后便失去了随机存取特性。

# PART I 带的定义与实现

## 1. 串的定义

(1) 字符串简称串, 计算机中非数值处理的对象基本都是字符串数据.

(2) 串 (string) 是由零个或多个字符组成的有限序列.

一般记为: $S = 'a_1 a_2 \cdots a_n' (n > 0)$ 其中, $S$ 是非零, 单引号括起来的字符序列是带的值, $a_i$ 可以是数字、字母或其他字符. 单行中字符的个数 $n$ 称为带的长度. $n = 0$ 时为空体 ( $\phi$ ).

(3) 带中任意多个连续的字符组成的子序列称为该串的子串，包含子串的串称为主串。

(4) 子串在主串中的位置以子串的第一个学符的位置来表示.

(5) 成形体的基本操作主要以单个元素为操作对象, 而串的基本操作以子串为对象.

## 2. 带的存储结构

(1) 定长顺序存储表示

内存

类似平成性表的顺序存储结构,用一组地址连续的存储单元存储值的字符序列.为每个串变量节距一个固定长度的存储区,即定长数组.

ch [0]
ch [1]
ch [2]
...
...
...
ch [254]
length

```txt
define MAXLEN 255 11 预定义最大串长为255
typedef struct {
    char ch[MAXLEN]; 11 每个分量存储一个字符
    int length; 11 币的实际长度
} s string;
```

串长有两种中表示方法：一是如上述描述那样用一个额外的变量len来取串的长度；二是在串值后面加一个不计入串长的法束不知字符10，此时串长为隐含值。

(2) 堆分配存储表小
堆分配存储表子仍然以一组地址连续的
存储单元存放值值的字符序列,但它们的存
储空间是在程序执行过程中动态分配得到的.

```txt
typedef structi
char *ch; 11 按串长分配存储区, ch 指向串的基地址
Int length; 11 串的长度
} Hstring;
```

在C语言中,存在一个补之为“谁”的自由存储区,并用malloc()和free()来完成动态存储管理,利用malloc()为每个新产生的串分配一块节点串长所需的存储空间,若分配成功,则返回一个指向起始地址的指针,作为串的某地址,这个串由ch指针来指示;若分配失败,则返回NUU.

(3) 块链表存储表示
由于串的每个元素只有一个字符，它具体实现时，每个节点既可以存放一个字符，也可以存放多个字符。每个节点称为块，整个链表称为
块和结构。
head
A B C D → E F # # 八
不满时间井补齐

![](images/p01_638401f24f73b3e8bc3126d1603a2f0ccd83b4992cde0adac843e5ac097d8b9a.jpg)  
结束大小为4的链表

## 3. 伟的基本操作

Str Assign (&7, chars) - 赋值操作, 把串了赋值为 chars.

StrCopy(&T, S) - 复制操作,由串S复制得到串T.

StrEMPTY(S)一半空操作, 若s为空串, 则返回 TRUE, 否则返回 FALSE.

\- StrCompare(S,T) — 比车交操作, 若S>T, 则返回值>0; 若S=T, 则返回值=0; 若S<T, 则返回值<0.

StrLength(s) — 求串长, 返回串的元素个数.

\- SubString(&sub, S, pos, len) — 求子伟，用sub运
回伟S的第POS个
字符串起长度为len
的子串.

Concat(&T, S1, S2) 一串联接，用 T 返回内 S1 和 S2 联接而成的新串.

\- Index(S,T) — 定位于操作、若主串S中存在分串T相同的子串，则返回总主串中第

```txt
一次出现的位置；否则击数值为0. ClearString(&s)一清至操作，将S清为主串。 DestroyString(&s)一销毁串，将串S销毁.
```

```txt
bool SubString(String &Sub, SString S, int pos, int len
if (pos + len - 1 > s.length)
    return false;
for (int i = pos; i < pos + len; i++)
    sub.ch[i - pos + 1] = s.ch[i];
Sub.length = len;
return true;
int StrCompare (SString S, SString T) {
for (int i = 1; i <= s.length && i <= T.length; i++) {
    if (s.ch[i] != T.ch[i])
    return s.ch[i] - T.ch[i];
}
return s.length - T.length;
}

int Index (SString S, sString T) {
int i = 1, n = StrLength(S), m = StrLength(T);
sString Subi
while (i < n - m + 1) {
SubString(sub, S, i, m);
if (strCompare(Sub, T) != 0) ++i;
}
```

```txt
else return i;
return 0;
```

PART II 伟的模式匹配

1. 简单的模式匹配算法
子串的定位操作通常称为串的模式匹配，
它求的是子串（通常称为模式串）在主串中的位置.

```c
int Index(String S, S(String T) {
    int i = 1, j = 1;
    主串 模式串
    while (i <= s, length && j < T, length) {
    if (s, ch[i] == T, ch[j]) {
    ++i; ++j; 1) 继续比较后选字符
    }
    else {
    i = i - j + 2; j = 1; 1) 指断后选重新开始匹配
    }
    }
    1) 返回匹配的第一个字符的下标
    if (j > T, length) return i - T, length;
    else return 0;
    模式串的长度
}
```

![](images/p01_f6f6a679f85ad4540b0e2e19859f1fd46a844b6f6fc3a67174f422d8413bf636.jpg)

![](images/p01_d6fe81ec6c0485425c9cdf57faff2e44b55bb878420f1cb217b648bc5cd8cc90.jpg)

最坏时间复杂度：0(nm)

2、KMP算法

(1) 算法流程

![](images/p01_45253a7e3ed95bc9f0ff26b01a62e6cb8b32b655a5569e21b02140854e1b9279.jpg)

① 1号位不匹配

1. 指针左侧长度需等于公共前后级长度!!!

2、最长相等前后强的长度必须小于指针位之前子串的长度,否则为0!!!

$\Rightarrow 1$ 号位与主串下一位比较

## ② 2号位不匹配

<table><tr><td>S</td><td>A</td><td>X</td><td>B</td><td>A</td><td>B</td><td>B</td><td>A</td><td>B</td><td>A</td><td>B</td><td>A</td><td>A</td><td>A</td><td>B</td><td>A</td><td>B</td><td>A</td><td>A</td><td>A</td></tr><tr><td>T</td><td>A</td><td>B</td><td>A</td><td>B</td><td>A</td><td>A</td><td>A</td><td>B</td><td>A</td><td>B</td><td>A</td><td>A</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

2号位之前的公共前后缀长度为0，为了保证指针右侧长度等于公共前后缀长度，则模式串丁应右移一位(指针不变).

⇒ 1号位分主带当前位比较

S A X B A B B A B A B A A A B A B A A A
T A B A B A A A B A B A A

③ 3号位不匹配

3号位之前的公共前后假长度为0，为了保证指针先侧长度等于公共前后假长度，则模式串下应右移两位(指针不变).

$\Rightarrow 1$ 号位分主带当前位比较

综上发现观察模式即所，不用管主串是什么书写。

## ④ 4号位不匹配

按KMP核心思想:将模式带的公共前置移动到公共后缀的位置上(指针不变).

⑤ 5号位不匹配

![](images/p01_ddea881e18277aff9f12a3aece5e45a07d51f4ec8215c0cd6d360228515d45be.jpg)  
⇒3号位分主带当前位比较

综上发现，n号位不匹配，那么就由(最大长共前)历缘长度+1)号位与主串当前位进行比较。从而引出next的数组。

<table><tr><td>编号</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td></tr><tr><td>T</td><td>A</td><td>B</td><td>A</td><td>B</td><td>A</td><td>A</td><td>A</td><td>B</td><td>A</td><td>B</td><td>A</td><td>A</td></tr><tr><td>next</td><td>0</td><td>1</td><td>1</td><td>2</td><td>3</td><td>4</td><td>2</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><td>next+val</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>4</td><td>2</td><td>1</td><td>0</td><td>1</td><td>0</td><td>4</td></tr></table>

next+val切求解方法：
第1位为0，之后每一位比较该位与next指向位，
若相同，沿用next指向位的next+val值，若不同，
则next+val仍为该位的next+值.

(2) ${kMP}$ 算法本项

text - abc dab x ab cd ab cd
pattern - abc dab cy

因为这里已经验证过是匹配的，
所以只要比较C和x就可以了(即把
模式带的前缀移动到刚刚后缀的位置)

即 text - abcdabxabcdabcd
pattern - abcdabcy

(2) 具体代码

① KMP匹配算法 $D(m+n)$

```javascript
int Index-kMPC(StringS,StringT,int next[i])i
int i=1,j=1;
while (i<=S.length && j<=T.length){
    if (j==0||S.ch[i]==T.ch[j]) {
    ++i;++j; //继续比较历继字符
}
else → 元素不匹配
    j = next[i]; // 模式串按照next[i]
    }
if (j>T.length)
    return i-T.length; // 匹配成功,
else
    return 0;
    还回者前子串的起始位置.
}
```

根据模式串T,求出 next 数组→利用next 数组进行匹配 next [1]无脑写0 (主串指针不回溯月)

```txt
void get-next(StringT, int nextJ)  
int i=1, j=0;  
next[i]=0;  
while (i<T.length) {  
    if(j==0 || T.ch[i]==T.ch[j])  
    +ti; +t+j;  
    next[i]=j; 11 若pi=pj，则next[i+j]=next[j]+1  
    }  
    else  
    j=nex+[j]; 11 否则令j=nex[i], 确环继续  
    }  
    }
```

由next数组求nextval数组：

```txt
nextval [1] = 0;
for (int j = 2; j <= T. length; j++) {
    if (T.ch[next[j]] == T.ch[j])
    nextval [j] = nextval[next[j]];
    else
    nextval [j] = next[j];
}
```

# PART 1 树的定义和基本术语

1. 树的基本概念

![](images/p01_794bddf8553dc1ffdd827dca83a61676e44098998d883c63c0570c3034f4d380.jpg)

(1) 家树中一结点为0的树

(2) 非空树的特性：①有且只有一个根结论

②没有后迷的弦点称为叶子弦点

③有后迷的法总称为布好法总

④除了根本法点外,任何一个法点都有且又有一个前驱.

⑤每个话题可以有0个或多个后继.

⑥ 一个对是一种逆向定义的数据结构.

2、清点、树的 posterior描述

(1) 任意的层次(深度)——从上往下取
默认从1开始

(2) 该点的高度一从下往上取

(3) 树的高度 (深度) — 总共多少层

(4) 语言的度一有几个分支(孩子)

(5) 树的度一名法点的度的最大值

(6) 结点之间的路径一从上往下 路径长度一路往上经过

## 3. 有房树&无房树对

有房树：逻辑上看，树中弦点的名子树从左至右是有次序的，不能互接

例如家谱图,如果任点互换你就会成为大考子

无序树：逻辑上看，树中弦点的句子树从左至右是无关序的，不能互接

例如中国行政区划分图，省估法总瓦核毫无影响

## 4. 森杯

由 $m\left( {m \geq  0}\right)$ 棵不相交的树的集合 $(m = 0$ 为空森林

eg. 全中国所有人家的永谱

## PART 2 树的性质

1. 选点数 = 总度数 + 1

2. 度为 $m$ 的树和 $m$ 又不朽的区别

<table><tr><td>树的度1各结点的度的最大值</td><td>m叉木对1每个结点最多只能有m个孩子的树</td></tr><tr><td>任意结点的度≤m(最多m个孩子)</td><td>任意结点的度≤m(最多m个孩子)</td></tr><tr><td>至少有一个结点度=cm(有m个孩子)</td><td>允许所有的结点度都</td></tr><tr><td>一定是非正不对,至少有m+1个结点.</td><td>可以是它不对</td></tr></table>

![](images/p01_11f30eb6814fe98718dfdcf2a1677db69ce9043b84365218b74f2c79aea50185.jpg)  
度为了的树

![](images/p01_ddf33a0c691865cd1f4da1a438473fbee41795d805a6c2a48bd62f433b4c5ca3.jpg)  
3叉树

3. 度为 $m$ 的树第 $i$ 层至多有 ${mi} - 1$ 个弦点 $(i \geqslant 1)$ $m$ 又树第 $i$ 层至多有 ${mi} - 1$ 个弦点 $(i \geqslant 1)$

![](images/p01_b38bc76f660aae2f8c349fed65134b2e105252a200225ff820cdc5562fecc4b9.jpg)

第1层 $m^{0}$

第2层 m1

第3层 $m^2$

第4层 $m^{3}$

4. 高度为 $h$ 的 $m$ 又树至多有 $\frac{{m}^{h - 1}}{m - 1}$ 个弦点.

5. 高度为 $n$ 的 $m$ 又树至少有 $n$ 个结点. 高度为 $n$ 、度为 $m$ 的 $n$ 对至少有 $n + m - 1$ 个结点

![](images/p01_a8ded02ea7fb04ddfcc0cead37ca5cbbf10a0eafe71cded611e7de8696453fd0.jpg)

![](images/p01_1b91a79f645c7ca27d6955cd2e3b5b51251cdfa0b0f08cf8c24ae68006f373a5.jpg)

6. 具有 $n$ 个弦点的 $m$ 叉对的最小高度为 $\lceil \log m (n(m-1)+1) \rceil^2$

## PART 3 二叉树的概念和基本术语

## 1. 二叉树的基本概念

## 二叉树是 $n$ ( $n \geq 0$ ) 个结点的有限集合:

(1) 或者为空二叉时, 即 n=0

(2) 或者由一个根缘点和两个五不相方的被称为根的左右子树组成, 左右子树又分别是一棵二叉树.

每个弦总会多只有两棵子树，且石子树不能真负倒小。

## 2. 几个特殊的二叉树

(1) 满二叉树：一棵高度为 $h$ , 且含有 $2^{h} - 1$ 个弦点的二叉树.

① 只有最后一层有叶子结点

② 不存在度为1的点

③ 接层应从1开始编号, 选点i的孩子为2i, 在孩子为2i+1.
选点i的父节点为(i/2) (如果有的话).

(2) 完全二叉树: 当且仅当其每个弦点都与高度为 $h$ 的满足二叉树中编号为 $1 \sim n$ 的弦点一一对应的, 称为完全二叉树.

![](images/p01_c6ca7dbf89e43e1a3e0412b70c2943bc32872ff307e16eb7704f2445586a1104.jpg)  
非完全二叉树  
与满二叉柄
端呈不对应

![](images/p01_a0bff758f06d46acdc74a961ef6c4aa0c84973710427dc2af22ca7d6e827df60.jpg)  
完全二叉树

① 只有最后两层与能有叶子信息

② 最多只有一个度为1的点

③ 接层应从1开始编号, 选点i的方孩子为2i, 在孩子为2i+1.
选点i的父节点为 $\{ i/2\}$ (如果有的话).

④ $i \leq \ln / 22$ 为分支弦点, $i > \ln / 22$ 为叶子弦点

(3) 二叉排房树 左 < 根 < 右

一棵二叉树或它二叉树,或是具有以下性质的

二叉杆：

① 左于树上所有该点的关键字均小于根该点的关键字

②石子树上所有法点的关键字均大于根法点的关键字。  
石子树、石子树又是一棵二叉排序树。

![](images/p01_2cb433eb7e13583f9027b4b162c02f6c4765a8bfdbbd40f69276d870fe14092f.jpg)  
二叉排房树可用于元素的排房、搜索.

(4) 平衡二叉树

树上任一焦点的石子树和石子树的深度之差不超过1。 平经二叉树能有更高的搜索速率。

## PART 4 二叉树的性质

1. 设非空二叉树中度为0,1,2的法点个数分别为n0,n1,n2,
则 $n_0=n_2+1$ . $\begin{cases} n=n_0+n_1+n_2 \\ n=n_1+2n_2+1 \end{cases} \Rightarrow n_0=n_2+1$ 任意负数二总度数+1

2. 二叉树的第一层至多有 $2^{i-1}$ 个弦点 $(i \geqslant 1)$ m叉树的第一层至多有 $m^i-1$ 个弦点 $(i \geqslant 1)$

3. 高度为 $n$ 的二叉树全多有 $2n - 1$ 个弦直（满二叉树）
高度为 $n$ 的 $m$ 叉树全多有 $\frac{m^n - 1}{m - 1}$ 个弦直.

4. 具有n个 $\left\lbrack  {n > {0.1}}\right\rbrack$ 结果的完全二次对的亮度n为 $\lceil {\log }_{2}\left( {n + 1}\right) \rceil$ 或 $\left\lceil {\log }_{2}n\right\rceil   + 1.$

5. 高为 $n$ 的完全二叉树至少有 $2^{n-1}$ 结果.
至多有 $2^{n-1}$ 个结式.

6. 对于完全二叉对： $n_{1}=0$ 或 $2n_{2}+1$ $n_{0}=n_{2}+1 \rightarrow n_{0}+n_{2}$ 一定为奇数

① 若完全二叉树有2k个(偶数)

结论, 则 $m = 1$ , $n_0 = k$ , $n_2 = k - 1$

② 若完全二叉树有2k-1个(奇数)
话点, 则 $n_1 = 0$ , $n_0 = k$ , $n_2 = k - 1$

# PART 5 二叉树的存储结构

## 1. 二叉树的顺序存储

![](images/p01_ca35a7a03aa1c0634fb776a879369a004828465257dde753776f03ac664d1eb4.jpg)

可以让第一个位置缺失、保证数组下称和法发编号一致

![](images/p01_b2a304c486f6f648b78e546ae597e57fa2a57c17704ae8e250a469a290cea1ff.jpg)

```txt
define MAXSIZE100
struct TreeNode {
ElemType value; 11 结点中的数据元素
bool isEmpty; 11 结点是否为空
};
TreeNode t[MAXSIZE]
for l[int i = 0; i < MAXSIZE; i++)}
t[i].isEmpty=true; 11 初始化的所有 结点不成立为空
}
```

几个常考的基本操作：

111 i 的给孩子 - 21

(2) i的石子孩子一 2i+1

(3) 的父节点 — [1]

(4) i所处的层次 - $\log_{2}(n+1)^{7}$ 或 $\log_{2}n_{3}+1$

若完全二叉树共有n个弦点，则

(1) 判断：是否有n孩子？ $- {2i} \leq  n$ ？

(2) 判断 i 是否有在孩子? $-2i+1 \leq n$ ?

(3) 利断i是否是叶子节支结点？一i＞n/2i？

二叉树的顺序交错中,一定要把二叉树的法总编号与完全二叉树对应起来.

![](images/p01_4ea292504a0313073adefe66cdb9ade97867c67b09141ff91cce5f4eed15215a.jpg)

![](images/p01_f9377471154952f5cc8a96effa11365709bb478e4dc188840bdc9bcb303fa543.jpg)

对于非完全二叉树,要判断门的左弦分情况,需先用基本操作找到门的左弦子法点,再看该法点是Empty≠true.

最坏情况: 高度为 $n$ 且只有 $n$ 个法点的单支树也至少需要 $2^{n} - 1$ 个多倍单元.

⇒ 二叉树的顺序存储只适合完全二叉树.

2. 二叉树的链式存储

![](images/p01_cc695831f699e2035e63fc285c2ebaaa095b9a16a20fb7fe56873e39749944a9.jpg)

![](images/p01_968b28601fd3cbcf82b5175ea797b5aacf715bb6d6b29748c4318344963a1014.jpg)

n个弦点的二叉连卷共有 $n+1$ 个空链域

Struct ElemType}
int Value;

typedef Struct BiTNode
ElemType data;
Struct BiTNode \*1child, \*rchild;

}BiTNode, \*BiTree;

11 定义一棵空树
BiTree root = Null;

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
11 插入根节点

$root = (BiTree)malloc(sizeof(BiTNode))$;

$root \to data = \{ 1 \}$;

$root \to child = Null$;

$root \to rchild = Null$;

11 插入新节点

$BiTNode * p = (BiTNode *)malloc(sizeof(BiTNode))$;

$p \to data = \{ 2 \}$;

$p \to lchild = Null$;

$p \to rchild = Null$;

$root \to lchild = p$;
</div>

链式后循寻找某法点的孩子只需看在石子弦子指针，如果寻找其父法点则只能从根遍历。

三叉链表

```txt
typedef Struct BiTNode{
ElemType data;
Struct BiTNode *lchild, *rchild;
Struct BiTNode *parent;
} BiTNode, *BiTree;
```

## 1. 先房遍历 空间复杂度 $O(h)$

(1) 若二叉树为空, 则什么也不做.

(2) 若二叉树非空：

① 访问根结息； 第一次路过时

② 先后遍历左右树； 访问结论

③ 先庄遍历石树.

```c
typedef Struct BiTNode{
ElemType data;
Struct BiTNode *lchild, *rchild;
} BiTNode, *BiTree;
void PreOrder(LBiTreeT) {
if(T!=Null) {
visit(T);
Preorder(T→lchild);
Preorder(T→rchild);
}
}
```

## 2. 中彦通历

(1) 若二叉树为空, 则什么也不做.

(2) 若二叉树非空：

① 中后通开左右树；

第二次路迁时

② 访问根结论；

访问指点

③中店遍历石树.

```txt
typedef struct BiTNodei
ElemType data;
Struct BiTNode *lchild, *rchild;
} BiTNode, *BiTree;
void InOrder(LBiTreeT) {
if(T!=Null){
In Order(T→lchild);
visit(T);
In order(T→rchild);
}
}
```

## 3. 后彦通历

(1) 若二叉树为空, 则什么也不做.

(2) 若二叉树非空：

① 后后通和左右树；

②后店遍历石树.

③访问根话题；

```c
typedef Struct BiTNode{
ElemType data;
Struct BiTNode *|child, *rchild;
} BiTNode, *BiTree;
void PostOrder(LBiTreeT) {
if(T!=Null) {
PostOrder(T→|child);
PostOrder(T→rchild);
visit(T);
}
}
```

4. 求树的深度(应用)

```c
int treeDepth(BiTree T) {
    if(T == NULL) {
    return 0;
    }
    else {
    int l = treeDepth(T → lchild);
    int r = treeDepth(T → rchild);
    /树深度 = max(左子树深度,右子树深度)+1
    return l > r ? l + 1; r + 1;
    }
}
```

## 4. 层应遍历

![](images/p01_62d8e56f8ff5d262ab0fb23793db7eb4ed7a87a4ea4ef532e52852eb83e4ba99.jpg)

算法思想：

① 初始化一个辅助队列。

② 根法总入队

③ 若队列非言，则队头

焦点部队，访问该焦点，并将其左右孩子插入队尾。

④重复③直至队列为正.

11.2 叉树的16页

typedef struct BITNode}

char data;
struct BiTNode \*1child, \*rchild;

} BitNode, \*BiTree;

11 车式队列
typedef Struct LinkNode

BiTNode \*data; → 仔指针而不是该点

Struct LinkNode \*next;

$\} \text{LinkNode};$

typedef struct } LinkNode \*front, \*rear;

$\} \text{LinkQueue};$

```txt
void LevelOrder(BiTree T)  
LinkQueue Q;  
InitQueue LQ); 11初始化辅助队列  
BiTree p;  
EnQueue LQ, T?; 11将根据总入队  
while (!2SEmpty (Q)) } 11队列不需要损坏  
DeQueue LQ, p); 11队头结总出队  
visit (p); 11访问出队结束  
if (p → lchild != Null)  
    EnQueue (Q, p → lchild); 11为孩子入队  
if (p → rchild != Null)  
    EnQueue (Q, p → rchild); 11为孩子入队
}
```

# PART 7 由遍历排列构造二叉树

## 1. 前房十中房通历序列

![](images/p01_6e8e17625fb9abff410b115c149786c081bbc602b99e7ef461204c27a514d4f9.jpg)

## 2. 后房+中房

![](images/p01_6ea50c8111ad65dfe2f8e633285978e2ae096e6970bb6706affa09cf016b3b0a.jpg)

## 3. 层房+中房

<table><tr><td>中房通用序列</td><td>左子树的中房通用序列</td><td>根弦点</td><td>右子树~</td></tr><tr><td rowspan="6">eq1.层</td><td>DABEFCGHI</td><td></td><td></td></tr><tr><td>EAFDHCBG2</td><td></td><td></td></tr><tr><td>DABEFCGHI</td><td></td><td></td></tr><tr><td>EAFDHCBG2</td><td></td><td></td></tr><tr><td>CGNI</td><td></td><td></td></tr><tr><td>HCBG1</td><td></td><td></td></tr><tr><td rowspan="6">eq2.层</td><td>ABCDE</td><td></td><td></td></tr><tr><td>A C B E D</td><td></td><td></td></tr><tr><td>A BCDE</td><td></td><td></td></tr><tr><td>A C B E D</td><td></td><td></td></tr><tr><td>B CDE</td><td></td><td></td></tr><tr><td>C B E D</td><td></td><td></td></tr></table>

## PART 8 线索二叉树的概念

1. 引入

![](images/p01_0d6323976917cadbd0601e4dcb44e0db536457bb3713dad57500c2f1214bab78.jpg)  
中方通币 DGBEAFC

①如何找到指定弦点P任中房遍历序列中的前驱？

②如何找到P的中庸后继？

思路：

从根本节点出发，重新进行一次中房遍历，指针q

记录当前访问的结果，指向Pre记录上一个被

访问的法道.

① 当 $p = 2q$ 时, ${pre}$ 为前项.

② 当 ${pre} =  = p$ 时, $q$ 为后3进

2. 中度二叉树的线索化

![](images/p01_3ecea58647e45636a32be95bbcb8a595e13db21107a6500b05890f47e6958761.jpg)

3. 以素二叉树的仔猪活树tag==0, 表示指针指向孩子
tag==1, 表示指针是“线束”

<table><tr><td>*1child</td><td>1tag</td><td>data</td><td>rtag</td><td>*rchild</td></tr></table>

<table><tr><td>typedef Struct BiTNode} //二叉树结点ElemType data;Struct BiTNode *lchild, *rchild;} BiTNode, *BiTree;</td></tr><tr><td>typedef Struct ThreadNode} //线索二叉树结点ElemType data;Struct ThreadNode *lchild, *rchild;int ltag, rtag;} ThreadNode, *ThreadTree;</td></tr></table>

## 1. 中房成本比

![](images/p01_15f16c3e78950057fab940e08cc6529a6b7a1767d16df0d610d995a85535a0cd.jpg)

11 全局变量 pre，指向当前访问该点的前驱
ThreadNode \* pre = Null

11中房线票化二叉树丁

11 pre初始为Null

11 非空二叉树才能成素化

11 中度线氧化二叉树

11线索二叉树对话点

```txt
typedef struct ThreadNode
ElemType data;
Struct ThreadNode *lchild, *rchild;
int ltag, rtag;
} ThreadNode, *ThreadTree;
```

```c
11 中房通用二叉树，一边通用一边线素化
void InThread(ThreadTree T)
if (T != NULL)
    InThread(T→|child);
    Visit(T);
    InThread(T→rchild);
}
```

void visit(ThreadNode \*q)

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
if $(q \to lchild == NLL)$ $q \to lchild = pre;$ $q \to ltag = 1;$
</div>

11. 在孩子为空, 建立前了张线索

```txt
if ( pre != Null && pre → rchild == NULL )
pre → rchild = q ; // 建立前驱法点的后进线索
pre → rtag = 1 ;
```

```lisp
pre=q;
}
```

## 2. 先后试染化

11先房遍历二叉树，一边遍护一边线素化

```c
void PreThread(ThreadTree T) {
    if LT != NULL ? 
    visit LT;
    if LT->1tag == 0 || child不是前驱线索
    PreThread(T->1child);
    PreThread(T->rchild);
    }
}

void visit(ThreadNode *q) {
    if (q->lchild == NULL) { / 左子树内空，建立前驱线索
    q->lchild = pre;
    q->ltag = 1;
    }

    if (pre != NULL && pre->rchild == NULL) {
    pre->rchild = q;    / 建立前驱告点的后继线索
    pre->rtag = 1;
    }

    pre = q;
}
```

```c
void postThread (ThreadTree T)  
if (T != NULL)  
    postThread(LT->lchild);  
    postThread(LT->rchild);  
    visit (T);  
}  
void visit (ThreadNode *q)  
if (q->lchild == NULL) { /左子树构空，建立前驱线索  
    q->lchild = pre;  
    q->ltag = 1;  
}  
if (pre != NULL && pre->rchild == NULL)  
    pre->rchild = q;  
    pre->rtag = 1;  
}  
pre = q;
```

## 3. 后房成票化

11.后通下二叉树，一边遍历一边线素化

```txt
11 在中层线索二叉树中找到信息 P 的后退信息
ThreadNode * Next node (ThreadNode * p) {
11右下子树最左下信息
if (p → r eag == 0) return First node (p → r child);
else return p → r child;
```

## PART 10 在线索二叉树中找前驱后逐

1. 中房线索二叉树找中房后迷
在中房线索二叉树中找到指定法点\*P的中房后迷next.
① 若P→rtag==1，则next=p→rchild
② 若P→rtag==0，则next=p的名子树最左下法点.

11 找到心A为根的子树中, 第一个被中度遍历的法点

11对中房线素二叉树进行中房遍历
(利用线素实现的非递回算法)

```txt
void Inorder (ThreadNode *T) {
    for (ThreadNode *p = Firstnode(T); p != Null;
    p = Nex + node(p);
    visit(p);
}
```

在中应成素二叉不对中找到指定弦点\*P的中应前驱pre

② 若 $p \to 1 + \operatorname{tag} = 0$ , 则 $\operatorname{pre} = p$ 的左子树中最右下弦点

```txt
11找到小人P为根的子树中, 最后一个被中应遍历的法五
ThreadNode *Lastnode(ThreadNode *p);
11循环找到最右下法点(不一定是叶法点)
While(p→tag==0) p=p→rchild;
return p;
11在中应成系二叉树中找到法点P的前写法点
ThreadNode *Prenode(ThreadNode *p);
11左与树对最后下法点
```

```txt
if (p->l+tag==0) return lastnode(p->lchild);
else return p->lchild;
}

11 对中房线索二叉树进行逆向中房通用
void RevInorder(ThreadNode *T){
    for(ThreadNode *p=Lastnode(T);p!=Null;
    p=Prenode(p))
    visit(p);
}
```

3. 先房线索二叉树找先房后迷

在先房线索二叉树中找到指定信息\*P的先房后继next.

① 若 $p \rightarrow r$ tag == 1, 则 next = p → rchild

② 若 $p \to r$ tag == 0 $\left\{ \begin{array}{l} n \text{ext} = p \to \text{child (若p有五孩子)} \\ n \text{ext} = p \to \text{child (若p没有五孩子)} \end{array} \right.$

## 4、先房线索二叉树找先房前驱

在先房线索二叉树中找到指定值点\*P的先房前缀expre

① 若 $p \rightarrow l$ tag == 1, 则 pre = p → lchild

② 若 $p \to 1$ tag == 0，只能从头通历或闭三叉链表a. 如果能找到 $p$ 的父节点,且 $p$ 是在孩子 $pre = p \rightarrow parent$ $p \rightarrow \bigcirc$

6. 如果能找到P的父节点, 且P是石弦子, 其左兄弟为空
pre = b > parent

C. 如果能找到P的父节点, 且P是否该子, 其左兄弟非交
Prc = 左兄弟子树中最后一个分支先后遍历的弦点

d. 如果 $p$ 是根法点,则 $p$ 没有先后前驱 $Q \leftarrow  p$

5. 后房线索二叉树寻找后房前驱区
在后房线索二叉树中找到指定结点\*P的后房前驱xpre

① 若 $p \to v$ tag == 1, 则 $pre = p \to lchild$

② 若 $p \to l$ tag == 0 $\left\{ \begin{array}{l} pre = p \to rchild (p \text{有给孩子}) \\ pre = p \to lchild (p \text{没有给孩子}) \end{array} \right.$

6. 后房成素二叉树找后房后迷

在后房线索二叉树中找到指定结果\*P的后房后退next

① 若 $p \to r$ tag == 1, 则 next = p → rchild

② 若 $p \to 1$ tag == 0，只能从头通历或闭三叉链表

a. 如果能找到p的分节点，且p是否孩子
next = p → parent

b. 如果能找到P的父节点, 且P是在孩子, 其在兄弟为主
next = p → paren

C. 如果能找到P的分支点,且P是在弦子,其石兄弟非交
next = 石兄弟子权中第一个被后应遍历的弦子.

$p \rightarrow Q$ d. 如果 $p$ 是根节点，则 $p$ 没有后存后退。

找前驱 中店线索二叉树 去店～ 后店～
找后驱 √ × √
找后迷 √ √ ×

# PART II 权树的所绪结构

1. 双亲表法法(顺序存储)
每个结论中保存指向双亲的千倍以上。

![](images/p01_83ee03ed9e8439b8ec9f6ee4836bfc623b65cabdb7d31242e0cd44eee584b19b.jpg)

优：找双亲方便  
缺：找孩子不方便优：查指定优点的双亲很方便。

<table><tr><td colspan="3">data parent</td></tr><tr><td>0</td><td>R</td><td>-1</td></tr><tr><td>1</td><td>A</td><td>0</td></tr><tr><td>2</td><td>B</td><td>0</td></tr><tr><td>3</td><td>C</td><td>0</td></tr><tr><td>4</td><td>D</td><td>1</td></tr><tr><td>5</td><td>E</td><td>1</td></tr><tr><td>6</td><td>F</td><td>3</td></tr><tr><td>7</td><td>G</td><td>6</td></tr><tr><td>8</td><td>H</td><td>6</td></tr><tr><td>9</td><td>K</td><td>6</td></tr></table>

缺：查指定活点的孩子只能从头遍历。

```txt
define MAX-TREE-SIZE 100
typedef struct {
ElemType data;
int parent;
} PTNode;
typedef struct {
PTNode nodes [MAX-TREE-SIZE];
int n; 113多点数, 若删除结点
} PTree;    得减去结点数.
```

data \*firstChild

2. 张子表方法(顺序+键式序制)

顺序存储各个节点，每个结点中保存孩子链表头指针。

![](images/p01_6949406191ffbbd0df507f648522e25052a43a5c4ded4df15eadb1da74257ded.jpg)

<table><tr><td>0</td><td>A</td><td></td></tr><tr><td>1</td><td>B</td><td></td></tr><tr><td>2</td><td>C</td><td></td></tr><tr><td>3</td><td>D</td><td></td></tr><tr><td>4</td><td>E</td><td></td></tr><tr><td>5</td><td>F</td><td>^</td></tr><tr><td>6</td><td>G</td><td>^</td></tr><tr><td>7</td><td>H</td><td>^</td></tr><tr><td>8</td><td>I</td><td>^</td></tr><tr><td>9</td><td>J</td><td>^</td></tr><tr><td>10</td><td>K</td><td>^</td></tr></table>

优：找孩子方便
缺：找双亲不方便

链表中
法点失保针
孩子的较弱
下标

Struct CTNode {
int child; 11 孩子传生位数组中的位置
struct CTNode \*next; 11 下一个孩子

存储
话总实际
的数据

typedef struct {
ElemType data;
struct CTNode \*firstChild; 11第一个孩子

3. 孩子兄弟表示法(链式仔径)

![](images/p01_760a626a3708bd27802fa7f552554bb5791cf5e15e32f5cf2d66b2f4d2bfbaab.jpg)

↓转化为二叉树

![](images/p01_61ed5fe1d4e4727c02685f65610eaada9dbf5bc0b6fc2593cca820e08f2aaab3.jpg)

优：可以用熟悉的二叉树操作来处理树

typedef Struct CSNode
ElemType data; // 教居域
Struct CSNode \*firstchild, \*nextsibling;
}CSNode, \*CSTree; ↓ 左指针 ↓ 右指针树、森林、二叉树的转换

树→二叉树：

森林→二叉树：

![](images/p01_3fbe80012d689ec59a9ce56d8d4f67b78b2095b7160279b85b0f4035f2079ce2.jpg)

二叉树→树：

![](images/p01_58904fa85819f94b539b3f532fc3826cfbb0142ab0a14b33122b8f04fd50d8c1.jpg)

二又树→森林：

![](images/p01_04ea4392c48cc664ff43c6c0b567db9600c32462f297c4e523fc4082cd1d6df4.jpg)

## PART 12 树和森林的遍历

1. 树的先根遍历 深度优先遍历

若树非言,先访问根法点,再依次对每棵子树进行先根遍历.

```txt
void PreOrder(TreeNode * R) {
    if (R != N(u)) {
    visit(R);
    while (R 还有下一个子树(T)
    PreOrder(T); /先根遍历
    }
}
```

树的先根通顺序列与这棵树对相应的二叉树的先序序列相同.

## 2、树的后根遍历 深度优先遍历

若树非忘，先依次对每棵与树进行后根遍历，最后再访问根结点

```txt
void PostOrder(TreeNode *R)  
if(R != NULL)  
While VR还有下一个子树下
```

树的后根遍历序列与这棵树对应的二叉树的中座序列相同.

## 3. 树的层次遍历(用队列实现) 广度优先遍历

① 若树非主，则根节点入队

② 若队列非互，队头元素出队并访问，同时将该元素的球子依次入队。

③ 重复② 直全队列为忘。

## 4. 森林的先应遍历

若森林为非豆，则按如下规则进行通加：

→①访问森林中第一棵树的根本分支.

递归②先应通加第一棵树根据总的子树森林.

③ 先后通的除去第一棵树之后剩余的树构成的森林

效果等同于依次对各个树进行先根遍历。也非同于对二叉树的先应遍历。

![](images/p01_612f1bfe6f5556588096af914ed019270fd68ae1c55053e6378d445b2224081b.jpg)

![](images/p01_03a6ab32c81dc2dcf40d5a180aad02dccfe6bca6cca063202a3e3d4eea7bf284.jpg)

5. 薪朴的中度通历

① 中应通历第一棵树根法息的方树新称.

(递归②访问森林中第一棵树的根本点.

③ 中应通历除云第一棵树之后剩余的树构成的森林.

效果等同于依次对各个树进行后根遍历。
也等同于对二叉树的中度遍历。

![](images/p01_725bd6acb9611df76808be5c048606423b93699dd05ee1cc8213a28822b804c8.jpg)

![](images/p01_aabcdd27d2a5d940f0e84fdc8364a7293823f2b1693eedd930ed845cfa302ef8.jpg)

<table><tr><td>木对</td><td>森林</td><td>二叉木树</td></tr><tr><td>先根遍历</td><td>先彦遍历</td><td>先彦遍历</td></tr><tr><td>后根遍历</td><td>中彦遍历</td><td>中彦遍历</td></tr></table>

![](images/p01_3f3bef0bf702f6b9176d02f876c5020f664a75bd7782679debac41dfc050eabd.jpg)

## PART 13 = 又排序树 (BST)

一棵二叉树或它二叉树,或是具有以下性质的

二叉杆：

① 左于树上所有该点的关键字均小于根法点的关键字

②石子树上所有该点的关键字均大于根法线的关键字。  
石子树、石子树又是一棵二叉排序树。

左子树法点值<根法点值<石子树法点值

进行中房遍历,可以得到一个递增的有房店列

1. 二叉排房树的查找

![](images/p01_383264bb989bccf21fd08300ea54430ba37f9804fb9756375e2f2b459010e565.jpg)

若树非正, 目极值与根传点的值比较:

若相等，则查找成功；
若小于根本法点，则在石子树上查找，否则在石子树上查找。
查找成功，返回法点指针；
查找失败，返回Null。

```c
11 二叉排序树节点
typedef Struct BSTNode {
    int key;
    Struct BSTNode *lchild, *rchild;
} BSTNode, *BSTree;

11 在二叉排序树中查找值为 key 的节点 (非递归) D(1)
BSTNode *BST-Search(BSTree T, int key){
    while (T != Null && key != T→key) {
    if (key<T→key) T = T→lchild;
    else T = T→rchild;
    }
    return T;
}

11 在二叉排序树中查找值为 key 的节点 (递归) D(h)
BSTNode *BST-Search(BSTree T, int key){
    if (T == Null)
    return Null;
    if (key == T → key)
    return T;
}
```

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
else if $Lkey &lt; T \to key$
    return BSTsearch(T→child,key);
else
    return BSTsearch(T→child,key);
}
</div>

2. 二叉子排彦树的插入 一定插入化石结点

若原二叉子排彦树为空，则直接插入结点；否则，若关键字k小于根结点值，则插入到石子树，若关键字k大于根结点值，则插入到石子树。

```c
int BST-Insert(LBSTree &T, int k) {
    if (T == NUL) {
    Δ 引用类型
    引用上层的左右指针
    T = (BSTree)malloc(size of(LBSTNode));
    T → key = k;
    T → child = T → rchild = NUL;
    return 1; //返回插入成功
    }
    else if (k == T → key) //对中层不同关键字
}
```

```c
return 0;    的结点,插入失败
else if (k < T → key) 11 插入到T的石子树
    return BST-Zinsert(T → lchild, k);
else    11 插入到T的石子树
    return BST-Zinsert(T → rchild, k);
```

## 3. 二叉非彦权的构造

按照序列 ${S}_{\Delta T} = \left( {{150},{66},{60},{26},{21},{30},{70},{68}}\right)$ 建立 ${BST}$ .

```c
void Create-BST(CBSTree &T, int str[1], int n)  
T = Null; 11 初始时 T 为空时  
int i = 0;  
while (i < n)! 11 依次插入 BST-Insert(T, str[i]);  
i++;
```

不同的关键字序列可能导致同叔二叉排房树也可能得到不同叔二叉排房树.

## 4. 二叉排房权的删除

先于搜索找到目标强正：

① 若被删除法点已是叶弦点，则直接删除，不会破坏二叉排彦树的外生质。

② 若焦点z只有一棵左右树或右子树，则让z的子树成为z父焦点的子树，替代z的位置。

③ 若结虫王有左右两棵子树，则令z的直接后继（或直接前马区）替代z，然后从二叉排彦树中删去这个直接后继（或直接前马区），这样就转换成了第一或第二种情况。

![](images/p01_b5e02a20d418d13732dacd07f24e9295c3d3ac5c879d82435395a7cba0ed12f6.jpg)

进行中房遍历,可以得到一个递增的有房序列.

![](images/p01_1e2f5c5929211b0de1efc66fdc16457b7eb2e0716c28b1735b26f1dd0c024018.jpg)

中房通化 左根石
左根(左根石)
左根(左根石)根石

z的后继：z的石子树最后下
结点（该结点一定
没有后子树）

![](images/p01_dd7fffddaeedf5bc683c9195ebec9e793dea31f92521c24d272e8dbd19ad637f.jpg)

![](images/p01_18b959f121fea6e199289018bfa0cdfe589085da015c2e0af98f837cf24e8df8.jpg)

进行中房遍历,可以得到一个递增的有房序列.

![](images/p01_9469826d153aa1d2930585efb5b04146489984ff84615903aaa4ef4834bb5aa3.jpg)

中房遍历左根右
(左根右)根右
(左根左根右)根右

z的前子区：z的左子树最右下
结点（该结点一定
没有右子树对）

![](images/p01_df8a7eae2ee9e0004a9fd34fe98ac2f48b9764d364cf96e6e23409ce78d97330.jpg)

5. 查找效率分析

查找长度：任查找运算中，需要对比关键字的次数，反映了查找操作时间复杂度。

查找成功的平均查找长度 ASL (Average Search length):

${ASL} = \left( {{1 * 1} + {2 * 2} + {3 * 4} + {4 * 1}}\right) /8 = {2.025}$

![](images/p01_87245d8858c662e93e208a7277e2fd0c2432ce182406d33105c699a9733c14c2.jpg)

失败情况

最好情况: $n$ 个结点的二叉树对最小高度为 $\log_{2} n + 1$ . 平均查找长度 $= 0 (\log_{2} n)$ 最坏情况: 每个结点只有一个分支, 树离 $n$ 为结点数 $n$ . 平均查找长度 $= 0 (n)$

查找失败的平均查找长度 $A{S}_{2} = \left( {3 * 7 + 4 * 2}\right) /9 = {3.22}$

# PART 14 平衡二叉树(AV)

## 1. 平移二叉不对的定义

平顶3二叉树（AVL树）一树上任一弦点的后子树和

右手树的高度之差不超过1.

法点平衡因子 = 左子树高 - 右子树高. (只能是 0, -1, 1)

```c
typedef Struct AVLNode;
int key; n数据域
int balance; 11 平衡因子
struct AVLNode *lchild, *rchild;
} AVLNode, *AVlTree;
```

## 2. 问题最小不平衡了树

在插入操作时，只要将最小不平衡子取对调整平衡。

则其他祖先传志都会恢复平衡。

$\therefore {Aa} + {Bb} = 3,{Dc} + 4 = 1$

RR 在 A 的石状子的石子对中插入导致不平缓了

LR 在 A 的左弦子的右子不对中插入导致不平缓了

R1 在 A 的右弦子的左子才对中插入导致不平衡

化

![](images/p01_b891e6248cf628367f3756d308546878ab79dcd18e705b77722dbccb275c1df6.jpg)

目标：① 重复平衡；② 保持二叉排序特性.

二叉杆度树对称性：左子对角法点值<根法点值<右子对角法点值 $B_{L}<B<BR<A<AR$

↓石旋B

![](images/p01_4181842657db3f0a8fcdc843352da0394d6dae782fa57910447d31abd1477b91.jpg)

(2) RR  
![](images/p01_bebdfa9b097c6ea446e9e23cbbfbb472a4496c480ac451dad89776a6d09b0c9e.jpg)

${Al} < {AcB} < {BC} < {BR}$

![](images/p01_e84632f90528a1185dfb4c16b7d0236207f824e9c085a5693061f2171f42d05e.jpg)

(3) LR

(插至1C的哪个子树都不影响结果)

$Bl \angle B C L C C C R C A C A R$

H-1

![](images/p01_087578023acf522813398a866ca07b23b196e4667031d5650f285a7d74053f9f.jpg)

![](images/p01_95ebcf131ad513206fd8967bdff146801b89f5cf891bbb700bfabfa532c0a56d.jpg)  
(4) RL

同上里，懒得画了，先右方顶C再九方顶C

向右下旋转，p 向右上旋转：

是爹，p为左孩子，gf为f他爹

child = p->rchild;
child = f;
lchild/rchild = p;

在A的左孩子的左子树中插入导致不平衡

只有在孩子才能上旗调整：A的左孩子结点右上旋

RR

在A的右孩子的右子树中插入导致不平衡

调整：A的右孩子结点左上旋

## 调整最小不平衡子树A

LR

只有有孩子才能在七方面

向左下旋转，p 向左上旋转：
是爹，p 为右孩子，gf 为 f 他爹
child = p->lchild;
child = f; 只有右孩子在A的左孩子的右子树中插入导致不平衡

调整：A的左孩子的右孩子 先左上旋再右上旋

在A的右孩子的左子树中插入导致不平衡

调整：A的右孩子的左孩子先右上旋后左上旋

![](images/p01_11c95a422af94b4e8cf255f75aa10defa863bb231601a9754e79b8132ed12a8c.jpg)

代码思路

石旋

① $f \rightarrow 2child = p \rightarrow rchild$ ；
② $p \rightarrow rchild = f$ ；
③ $g_{f} \rightarrow 2child \mid rchild = p$ ；

gf→lchild|rchild

$g_{f} \rightarrow |child| | rchild$

![](images/p01_959921ffa7923db21ba4d40d2903f2c1277b5ae91e741cfa19582f6d9659135b.jpg)

左方旋

$gf \rightarrow lchild / rchild$

![](images/p01_927178283d6a6d85fa638a0784c397b540a60e6a6d78d1c5e902d4cce2079b0b.jpg)

## 3. 查找效率分析

若树高为 $h$ ，则最坏情况下，查找一个关键字最多需要对比 $h$ 二次，时间复杂度不可能超过 $O(h)$ 。

假设以 ${n}_{h}$ 表示深度为 $n$ 的平弦实对中含有的最少弦点数, 则有 ${n}_{0} = 1,{n}_{1} = 1,{n}_{2} = 2$ ,并且有 ${nh} = n{n}_{h - 1} + n{n}_{h - 2} + 1$ . ${n}_{3} = 4,{n}_{4} = 7,{n}_{5} = {12}$ 左子树 石子树

可以证明含有n个弦点的平衡二叉树最大深度为 $0(\log_{2}n)$ .
平衡二叉树的平均查找长度为 $0(\log_{2}n)$ .

本节内容

![](images/p01_be8c74bd21d8a36a92898e6964e8a47196ad2d22a306d5d22a6ff2a05dbafcaf.jpg)

哈夫曼树

王道考研/CSKAOYAN.COM

公众号：考研发条 一手课程！

知识总览

![](images/p01_2f045db435e307291d0ce8e61c897d4553bfcb848d7d62f1bce8bb9fa6634620.jpg)

带权路径长度

哈夫曼树

哈夫曼树的定义

哈夫曼编码

哈夫曼树的构造

带权路径长度

![](images/p01_5c3628dcffa2683b9d37333590d829dfb26337eed6cb4547a809901da0aa65dc.jpg)

结点的权：有某种现实含义的数值（如：表示结点的重要性等）

结点的带权路径长度：从树的根到该结点的路径长度（经过的边数）与该结点上权值的乘积

树的带权路径长度：树中所有叶结点的带权路径长度之和（WPL, Weighted Path Length）

$$
\mathrm{WPL} = \sum_ {i = 1} ^ {n} w _ {i} l _ {i}
$$

王道考研/CSKAOYAN.COM

![](images/p01_32635b6d3a6be78fb404d0ef428b0b190eb2db9c8e77bc39cc3eed6ffa5c078d.jpg)

都是哈夫曼树

在含有 $n$ 个带权叶结点的二叉树中，其中带权路径长度（WPL）最小的二叉树称为哈夫曼树，也称最优二叉树

## 哈夫曼树的构造

给定 $n$ 个权值分别为 $w_{1}, w_{2}, \ldots, w_{n}$ 的结点，构造哈夫曼树的算法描述如下：

1）将这 $n$ 个结点分别作为 $n$ 棵仅含一个结点的二叉树，构成森林 $F$ 。

2）构造一个新结点，从 $F$ 中选取两棵根结点权值最小的树作为新结点的左、右子树，并且将新

结点的权值置为左、右子树上根结点的权值之和。

3）从F中删除刚才选出的两棵树，同时将新得到的树加入F中。

4）重复步骤2）和3），直至F中只剩下一棵树为止。

![](images/p01_aafa8ac12b5f32c51cd04f766e1d7cdb68aebe05f34c48f63f36c49ffd1ce964.jpg)

![](images/p01_8ff37d2ca09e9919a1702b835a680c796c6f084f28a1d276c385db36208249e2.jpg)

![](images/p01_e7fc674fff5f7688824e16b56ac7fa36caf91b2c6289c307d152f73e65d2a466.jpg)

![](images/p01_7beac4f08b93a962f709e1c0776cecb97ba8823f0098ad16eba3f02ee9679b25.jpg)

1) 每个初始结点最终都成为叶结点, 且权值越小的结点到根结点的路径长度越大

2）哈夫曼树的结点总数为 $2n - 1$

3）哈夫曼树中不存在度为1的结点。

合并n-1次

4）哈夫曼树并不唯一，但WPL必然相同且为最优

$$
\mathrm{WPL} _ {\min} = 1 ^ {*} 7 + 2 ^ {*} 3 + 3 ^ {*} 2 + 4 ^ {*} 1 + 4 ^ {*} 2 = 3 1
$$

王道考研/CSKAOYAN.COM

哈夫曼树的构造

![](images/p01_8105f5070c2a4b3d732b4cf0efb6fdd498083e3869e636998f2cc990555454b7.jpg)

![](images/p01_45939ef001102f69133e912f3145bb5083c670f8f9a2f9b2d95db5156a01d475.jpg)

![](images/p01_74ef7bddb8b037dc3a06766101c690242e7236f20251bff39295e809f951db66.jpg)

左右顺序任意

![](images/p01_04d3bbf32043babb572e5668003ecea73ace89b6a976c8ce6cd937c5dba44e02.jpg)  
WPL=1\*7+3\*(1+2+2+3)=31

王道考研/CSKAOYAN.COM

哈夫曼编码  
![](images/p01_aeae66599e87462c5a9ac493051b9a2531d3cdf767abcb87957ed43b16998d2c.jpg)  
电报——点、划两个信号（二进制0/1）

王道考研/CSKAOYAN.COM

## 哈夫曼编码

固定长度编码——每个字符用相等长度的二进制位表示

A——0100 0001
B——0100 0010
C——0100 0011
D——0100 0100

ASCII编码

每个字符用长度为2的二进制表示

假设，100题中有80题选C，10题选A，8题选B，2题选D  
所有答案的二进制长度 $= 80^{*}2 + 10^{*}2 + 8^{*}2 + 2^{*}2 = 200$ bit

![](images/p01_6fcb56dcefb2599f2dc3097bbc29151333b90741b9dbfe91ee79f11597907fd5.jpg)

100个选择题

![](images/p01_9f7c2293e4ac3d4d329f61414311ce3aee5be9d4c57c518d0c89d1e98283286c.jpg)  
王道考研/CSKAOYAN.COM

## 哈夫曼编码

固定长度编码——每个字符用相等长度的二进制位表示

$$
\begin{array}{l} \mathrm{A--00} \\ \mathrm{B--01} \\ \mathrm{C--10} \\ \mathrm{D--11} \end{array}
$$

每个字符用长度为2的二进制表示

![](images/p01_f4c1fc94eea2f543d7dee2fb3c24dd5c824d8071a264d56d2455dc8f7a682e9b.jpg)

假设，100题中有80题选C，10题选A，8题选B，2题选D所有答案的二进制长度 $= 80^{*}2 + 10^{*}2 + 8^{*}2 + 2^{*}2 = 200$ bit

![](images/p01_af9c1492074551afcee9f2e513f5aa6e42164f738086109d1bbc5c7dd129d830.jpg)

![](images/p01_e2503998c8ac762eded49154df7a535fd61642b33b63bc4b12f9f8f8032ff4a1.jpg)

可变长度编码——允许对不同字符用不等长的二进制位表示

100个选择题

![](images/p01_48bb611b381334439a9d99601d3c3f15fc56dc2caa000861499856c4faced5b9.jpg)  
WPL= 80\*1+10\*2+2\*3+8\*3=130

王道考研/CSKAOYAN.COM

## 哈夫曼编码

可变长度编码——允许对不同字符用不等长的二进制位表示
若没有一个编码是另一个编码的前缀，则称这样的编码为前缀编码

![](images/p01_42e0a5a32f61bcba456fd9913be824014ceb5381ba39bf68db9918237741d111.jpg)

$$
\mathrm{WPL} = 8 0 ^ {*} 1 + 1 0 ^ {*} 2 + 2 ^ {*} 3 + 8 ^ {*} 3 = 1 3 0
$$

CAAABD: 0101010111110

好的收到，CBBD

![](images/p01_280ca5c154657c5798f41d5fc7a3776c3a1b55ffdec8ff70e1a0bffe27b72af4.jpg)

CAAABD

![](images/p01_0d692b4e821dc474309c5a4a96b9de1f30fe93fdfa81967b75901dbcd1fcbd3a.jpg)

CAAABD: 0111111110

王道考研/CSKAOYAN.COM

## 哈夫曼编码

固定长度编码——每个字符用相等长度的二进制位表示

可变长度编码——允许对不同字符用不等长的二进制位表示

若没有一个编码是另一个编码的前缀，则称这样的编码为前缀编码

有哈夫曼树得到哈夫曼编码——字符集中的每个字符作为一个叶子结点，各个字符出现的频度作为结点的权值，根据之前介绍的方法构造哈夫曼树

![](images/p01_20c216fbf81931935847aa1892c0f4c3526a2cf535e453b13f534667b0390e7f.jpg)  
WPL= 80\*1+10\*2+2\*3+8\*3=130

哈夫曼树不唯一，因此哈夫曼编码不唯一哈夫曼编码可用于数据压缩

![](images/p01_0381a638113392197750fc28df8d53d9280d4799d9da9aa59b143b58d81eb02e.jpg)  
WPL= 80\*1+10\*2+2\*3+8\*3=130

![](images/p01_a99434c44801b4153edec972cc756bf36b47884eefa406a6e8bdaab68c8a04e2.jpg)  
王道考研/CSKAOYAN.COM

## 英文字母频次

英文字母使用频率表:(%)

英文字母使用频率表:(%)  
A 8.19 B 1.47 C 3.83 D 3.91 E 12.25 F 2.26 G 1.71  
H 4.57 I 7.10 J 0.14 K 0.41 L 3.77 M 3.34 N 7.06  
O 7.26 P 2.89 Q 0.09 R 6.85 S 6.36 T 9.41  
U 2.58 V 1.09 W 1.59 X 0.21 Y 1.58 Z 0.08

试试设计哈夫曼编码，并计算数据压缩率

## 知识回顾与重要考点

结点的权：某种特定含义的数值

概念

结点的带权路径长度 = 根到结点路径长度\*结点的权值

树的带权路径长度(WPL) = 树中所有叶子结点的带权路径长度之和

哈夫曼树（最优二叉树）：在含有给定的n个带权叶结点的二叉树中，WPL最小的二叉树

每次选两个根节点权值最小的树合并，并将二者权值之和作为新的根节点的权值

哈夫曼树

构造哈夫曼树

哈夫曼树不唯一，但WPL必然都是最小值

将字符频次作为字符结点权值，构造哈夫曼树，即可得哈夫曼编码，可用于数据压缩

哈夫曼编码

前缀编码——没有一个编码是另一个编码的前缀

固定长度编码——每个字符用相等长度的二进制位表示

可变长度编码——允许对不同字符用不等长的二进制位表示

王道考研/CSKAOYAN.COM

可变长度编码——允许对不同字符用不等长的二进制位表示
若没有一个编码是另一个编码的前缀，则称这样的编码为前缀编码

![](images/p01_d99874834a16ac4e3a134392ed9907b45e0d69f099766121a35c1b08fe5f8046.jpg)

100道选择题

哈夫曼编码

WPL= 80\*1+10\*2+2\*3+8\*3=130 bit

## Part 14 并造来→表示“集合”关系

“并查集”的存储结构：

![](images/p01_f61436b3cef191d5ed81f18f57550fe96f9259e885239adf570c4b67d8d56228.jpg)

<table><tr><td>数组元素</td><td>A</td><td>B</td><td>C</td><td>D</td><td>E</td><td>F</td><td>G</td><td>H</td><td>I</td><td>J</td><td>K</td><td>L</td><td>M</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td></tr><tr><td>s[ ]</td><td>-1</td><td>0</td><td>-1</td><td>-1</td><td>1</td><td>1</td><td>2</td><td>3</td><td>3</td><td>3</td><td>4</td><td>4</td><td>7</td></tr></table>

并查来初始化：

```c
#define SIZE 13
int UFSets[SIZE];
void Initial(int S[1]) {
for (int i=0; i<SIZE;i++)
    S[i]=-1;
}
```

并点采一查：找x所属集合：

```c
int Find (int s[1], int x) {
while (s[x] >= 0)
x = s[x];
return x;
}
```

并查集一并: 将两个集合合并为一个优化后, $Union$ 合并的树高 $\leqslant\lfloor\log_{2}n\rfloor+1$ Find 时间复杂度: $O(\log_{2}n)$

```txt
void Union(int S[1, int Root1, int Root2) if (Root1 == Root2) return; S[Root2] = S[Root1]; 0(1)
```

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
Union 操作优化：小树合并到大树  $O(n \log_{2} n)$ 

void Union(int s[1, int Root 1, int Root 2) {
    if (Root 1 == Root 2) return;
    if (S[Root 2 &gt; S[Root 1]) {
    S[Root 1] += S[Root 2];
    S[Root 2] = Root 1;
    }
    else {
    S[Root 2] += S[Root 1];
    S[Root 1] = Root 2;
    }
}
</div>

![](images/p01_f0e6f7c7cadadc77d13a7b7abe6ad0cd89295662cd3f08b7e53b4b1d2f5a8b59.jpg)

![](images/p01_9d262a07632adbe4de0a290eb7afbba0f851ab62c1cfe8f5e810e6b9c04eebf3.jpg)

Find 操作优化(压缩路径):

先找到根终点，再将查找路径上所有终点都挂到根终点。下

```txt
int Find(int s[i, int x) {
    int root = xi
    while (s[root] >= 0) root = s[root];
    while (x != root) {
    int t = s[x];
    s[x] = root;
    x = ti
    }
    return root;
}
```

# Part I 图的基本根无念

图G由顶点来V和边来E组成⇒G=(V,E)

|V|表示顶点来个数 $\Rightarrow$ 固的阶 |E| $\Rightarrow$ 边的系数

无向图：

![](images/p01_ed4df8e20dcb7290944e4571d8cfd8f953987a5efea324bfe19f09355d718171.jpg)

→无向边：(V,W)=(W,V)

$$
G _ {2} = (V _ {2}, E _ {2})
$$

$$
V _ {2} = \{A, B, C, D, E \}
$$

有向图：

![](images/p01_71ee8899d2c42343d74b9d71a0544d71e68711ea8734d9995ef00a9bb9716723.jpg)

$$
E _ {2} = \{(A, B), (B, D), (B, E), (C, D), (C, E), (D, E) \}
$$

弓头

有两边：<V, W>≠<W, V>

张兆

$$
G _ {1} = (V _ {1}, E _ {1})
$$

$$
V _ {1} = \{A, B, C, D, E \}
$$

$$
E _ {1} = \{<   A, B >, <   A, C >, <   A, D >, <   A, E >, <   B, A >, <   B, E >, <   C, D > \}
$$

简单图: 不存在重复的边, 不存在顶点到自身的边

多重图：某两个顶点之间的边数多于1条，又允许顶点通过同一条边和自己关联

![](images/p01_a67f5508e8173fcb8c305e5107ce11a51c0a329317054c16064262f8b9f0fe1c.jpg)  
简单无向图

![](images/p01_75d54e767542299bb6cac3bac771dc3f331ab4cd9260eace3ef30320c5abb778.jpg)  
简单有向图

![](images/p01_c712e1ca2f79e21ba77e074efe857bf1b9fe45cff51876e41bff5343da0edb44.jpg)  
多重无向图

![](images/p01_08b6a86139fc0ce23c0c1e3146f87d28657ccea52a630816aea33336e6f80591.jpg)  
多重有向图

无向图：顶点的度指依附于该顶点的边数： ${TD}\left( v\right)$

$$
\sum_ {i = 1} ^ {n} T D (V _ {i}) = 2 | E |
$$

有向图{入度:以V为终点 ID(V) ⟶ 入度+出度=顶点的度}

出度: 以 $v$ 为顶点、 ${OD}\left( v\right)$

$$
\sum_ {j = 1} ^ {n} I D (v _ {i}) = \sum_ {i = 1} ^ {n} O D (v _ {i}) = | E |
$$

路径:顶点Vp到顶点Vq之间的一条路径是指顶点序列

回路:为一个顶点和最后一个顶点相同的路径

简单路径：在路径序列中，顶点不重复出现的路径

简单回路: 陈第一个顶点和最后一个顶点外, 其余顶点不重复出现的回路

路径长度: 路往上边的数目

点到点的距离:从顶点u到v的最短路径长度,若不存在路径,记为∞

无向图连通:两个顶点间有路径存在

![](images/p01_34813473ee79b60a03664038240b4bd3a7727baa9dc9c29eb097897568ed6ea2.jpg)

有向图强连通: 从顶点 $V$ 到顶点 $W$ 和 $W$ 到 $V$ 都有路径 $⑦ \longleftrightarrow ⑧$

连通图: 图G中任意两个顶点都连通

强连通图: 图中任息一对顶点都是强连通的

→n个顶点的无向图G若G是连通圆,最少有n-1东边

若G是非连通图,对最多可能有 $C_{n-1}^{2}$ 矢边

→n个顶点的有向图G.若G是强连通因,则最少有n东边(回路)

子图&生成子图：

![](images/p01_9000b4c6abcf262ce06b97b3d581a82867337c98f340d1f3e58eecab7e32dbfa.jpg)

![](images/p01_779dcdfe75c4cdbf7302dd08f252fc236db5677baee41ea128751f8c5a0be83f.jpg)  
子图

![](images/p01_74b6d6586bd2129c30057a1906e801520a8c9c339ba31e921b5aec35ffc94a3b.jpg)  
生成子图

连通分量:无向图中的极大连通子图

子图必须连通，且包含尽可能多的顶点、加边

强连通分量:有向图中的极大强连通于图

子图必须强连通,同时保留尽可能多的边

![](images/p01_af6598b8db30b9c503479696eeab6d09ca3168f5981b8175c671dc0ba803e29c.jpg)  
G  
3个强连通

生成树：包含图中全部顶点的一个极小连通子图

边尽可能少，但要保持连通

![](images/p01_dc91caae2406538e06021a22c0521f7de3832ecc18cb611d65872da9ff1b9911.jpg)

生成树

![](images/p01_2d5995d0c4471d4d903594bfd8814f8173173b26ffa112e8b58a8119b5c8b1a2.jpg)  
生成树1

![](images/p01_4b21f8a5e8fac1f309cb166b1cfa6aa38100ea6872130422c48363c7b2c3f03c.jpg)  
生成树2

→若图中顶点数内n，则它的生成树有n-1条边。

砍去一条边,它受归非连通图

加上一条边,它形成一个回路

生成森林:非连通图中,连通分量的生成树

![](images/p01_d6f749c3f105fbb77280918635a01f921cf7475ba607a1970dce91ea81d751b6.jpg)

生成森林

带权图/网：

![](images/p01_a141b9dad43f07bb4b5aca84e6113aeb7e21beafb75b12abb5e19d92ba5a70ad.jpg)

→权值

→带权路径长度：3+4=7

无向先全国: 任意两个顶点都存在边 $\rightarrow$ 边数: $C_{n}^{2}$

有向无主因: 任意两个顶点都存在方向相反的两条弧 $\rightarrow$ 边数: $2C_{n}^{2}$

![](images/p01_53b1ae589022397e9118fef7992a953797becd6fd81bb18b8dda04aca8345063.jpg)  
无向完全图

![](images/p01_5dec2fe7b23d1b68b98580ac5571b561d70cf92e6396141e27110c906f9eda6b.jpg)  
有向完全图

$|E|<|V|\log_{2}|V|$ 时,可将G视为方程图

## Part Ⅱ 图的存储

<table><tr><td></td><td>A</td><td>B</td><td>C</td><td>D</td><td>E</td><td>F</td></tr><tr><td>A</td><td>0</td><td>1</td><td>1</td><td>1</td><td>0</td><td>0</td></tr><tr><td>B</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>1</td></tr><tr><td>C</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td></tr><tr><td>D</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td></tr><tr><td>E</td><td>0</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td></tr><tr><td>F</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td></tr></table>

邻搓矩阵法存储器权图：

![](images/p01_55228f1c8dc59730c5f77a109ecae997453a895d3644c2db261eb65aafe5484f.jpg)

<table><tr><td></td><td>A</td><td>B</td><td>C</td><td>D</td><td>E</td><td>F</td></tr><tr><td>A</td><td>∞</td><td>5</td><td>1</td><td>6</td><td>∞</td><td>∞</td></tr><tr><td>B</td><td>5</td><td>∞</td><td>∞</td><td>∞</td><td>3</td><td>4</td></tr><tr><td>C</td><td>1</td><td>∞</td><td>∞</td><td>∞</td><td>3</td><td>∞</td></tr><tr><td>D</td><td>6</td><td>∞</td><td>∞</td><td>∞</td><td>∞</td><td>2</td></tr><tr><td>E</td><td>∞</td><td>3</td><td>3</td><td>∞</td><td>∞</td><td>∞</td></tr><tr><td>F</td><td>∞</td><td>4</td><td>∞</td><td>2</td><td>∞</td><td>∞</td></tr></table>

```c
#define MarVertexNum 100
#define INFINITY 最大的 int 值 /“无穷大”
typedef char VertexType;
typedef int EdgeType;
typedef struct {
VertexType Vex[MaxVertexNum]; /顶点
EdgeType Edge[MaxVertexNum][MaxVertexNum]; /权值
int vexnum, arcnum;
IMGraphi;
```

![](images/p01_4364b426e9b87f002ea23e3f70a232b4bb181377c253e6e46f13e99700a9a676.jpg)

<table><tr><td></td><td>A</td><td>B</td><td>C</td><td>D</td><td>E</td><td>F</td></tr><tr><td>A</td><td>∞</td><td>5</td><td>∞</td><td>∞</td><td>∞</td><td>∞</td></tr><tr><td>B</td><td>∞</td><td>∞</td><td>∞</td><td>∞</td><td>∞</td><td>∞</td></tr><tr><td>C</td><td>1</td><td>∞</td><td>∞</td><td>∞</td><td>∞</td><td>∞</td></tr><tr><td>D</td><td>6</td><td>∞</td><td>∞</td><td>∞</td><td>∞</td><td>∞</td></tr><tr><td>E</td><td>∞</td><td>3</td><td>3</td><td>∞</td><td>∞</td><td>∞</td></tr><tr><td>F</td><td>∞</td><td>4</td><td>∞</td><td>2</td><td>∞</td><td>∞</td></tr></table>

空间复杂度: $O(IVI^{2})$ — 只和顶点数有关, 适用于存储稠密图设图G的邻接矩阵为A, 则 $A^{n}$ 的元素 $A^{n}[i][j]$ 等于由顶点、i到顶点、j长度为n的路径的数目

邻接表法(顺序+链式):

![](images/p01_5c76ed414a544ad683c7ef2402ceb779fd82876abbb90aba653ff8193f0a41ac.jpg)

空间复杂度 $O(|V| + 2|E|)$

![](images/p01_b8a93b71d59ee2b1813e351d28beaad41b8bb55ecb1f664f2e2d2636144c09fb.jpg)

//顶点

typedef struct VNode i
VertexType data i
ArcNode \*first i

$\gamma$ VNode, AdjList [MaxVertexNum];

//邻接表存储的图

typedef struct i
AdjList vertices;
int vexnum, arcnum i

JALGraphi

//边/弧

typedef struct ArcNode {
int adjvex;
struct ArcNode \*nexti
} ArcNode;

//边/弧指向哪个结点
//指向下一条弧指针

![](images/p01_43bcf99aa74c9ab3e22cf3ad7aa57f1d88210ce6cdd7ede7e1ee79d1cc6be202.jpg)

空间复杂度: $0(|V| + |E|)^{4}$ 5

<table><tr><td>data</td><td>*first</td></tr><tr><td>A</td><td></td></tr><tr><td>B</td><td>^</td></tr><tr><td>C</td><td></td></tr><tr><td>D</td><td></td></tr><tr><td>E</td><td></td></tr><tr><td>F</td><td></td></tr></table>

![](images/p01_e251393af19200d9f533a378d1cc34b0e85f721674bd2de20d29e2db490b8c38.jpg)

邻接表适用于存储稀疏固

十字链表法(有向图):

顶点..结点: data firstin firstout孤头顶点编号 孤头顶点编号
↑ ↑ → 权值

弧结点：

弧头相同的下一条弧,弧尾相同的下一条弧

空间复杂度: $O(|V|+|E|)$

![](images/p01_c9c5a9f5373a4db914307b17396905d7284217361820d422ee9406fc3b816f35.jpg)

邻指多重表(无向图):

边的两个顶点 $i,j$

![](images/p01_710c3ea038acf2bd80dbe0581f4ff4c3cad4d5da49ef0f325a947dfac04ba0e2.jpg)

空间复杂度: $O(|V| + |E|)$

## Part Ⅲ图的基本操作

Adjacent (G, x, y) = 判断图 G 是否存在边 <x, y> 或 (x, y)

\- 邻捷矩阵: 0(1)

.邻接表: $O(1) \sim O(|V|)$

Neighbors(G.x): 列出图G中与x邻拢的边

邻接矩阵: $O(IVI)$

邻接表{无向图:0(1)\~0(1VI)}

有向图

InsertVertex(x): 在图G中插入x

.邻搓矢巨阵:0(1)

邻接表:0(1)

Delete Vertex(G, x): 在图G中删除x

邻搓矢矩阵: $O(IVI)$

邻接表{无向图:0(1)\~0(|E|)

有向图{删出边：0(1)\~0(1∨1)

删入边：O(|E|)

AddEdge $(G, x, y)$ : 若无向边 $(x, y)$ 或有向边 $\langle x, y \rangle$ 不存在, 则在图G中添加

邻拢矩阵: 0(1)

邻接表:0(1)

First Neighbor(G, X): 求图G中顶点X的另一个邻接点、

邻揽矩阵: $O(1) \sim O(|V|)$

邻接表{无向图: 0(1)

有向图 {找出边：0(1)

找入边: $0(1) \sim 0(1 \in I)$

NextNeighbor(G,x,y): 图G中y是x的一个邻接点. 返回际y之外x的下一个邻接点.

邻接矢矩阵: 0(1) \~ 0(1V1)

邻接表:0(1)

Get\_edge\_value(G,x,y):获取(x,y)或<x,y>权值

Set - edge\_value(G, x, y, v): 设置(x,y)或<x,y>权值为V

\- 邻撞矩阵: 0(1)

邻接表: $0(1) \sim 0(|V|)$

## Part IV 图的遍历

广度优先通历(BFS):

```txt
bool visited [Max_VERTEX_NUM]; //访问标记数组
void BFS(Graph G, int v) {
    visit (v); //访问初始结点.v
    visited [V] = TRUE; //对V做已访问标记
    Enqueue (Q, v); //顶点.v入队列Q
    while (!isEmpty (Q)) {
    De Queue (Q, v); //顶点.v出队列
    for (w = FirstNeighbor(G, v); w >= 0; w = NextNeighbor(G, v, w))
    if (!visited [W]) { //w为v的未访问邻接顶点.
    visit (w); //访问w
    visited [w] = TRUE;
    EnQueue (Q, w); //w入队
    }
    }
}
```

![](images/p01_d10d1649f58f7df4d7573a5475e3bf8e454ba47448f128e06b8d9816180b1922.jpg)

从1出发: 12563748
从3出发: 34786215

→问题:若是非连通图,则无法遍历所有节点、

\- 解决:

```txt
void BFSTraverse(Graph G) {
for (i = 0; i < G.vexnum; i + i)
visited [i] = FALSE; // 访问标记数组初始化
InitQueue(Q);
for (i = 0; i < G.vexnum; i + i) // 从0号顶点开始遍历
if (!visited[i]); // 对每个连通分量调用一次BFS
```

BFS(G, i);

//vi未访问过.从vi开始BFS

对于无向图,调用BFS次数=连通分量数

空间复杂度最坏: 0(IVI) 时间复杂度 $\{邻接矩阵: 0(IVI^{2})$

广度优先生成树：

邻接表: $O(|V| + |E|)$

基于邻近表的广度优先生成树不唯一

广度优先生成森林：

![](images/p01_674fd09d55d8725bdc0a2f3a7ba6c27cca4e82331660a2921aaf1b7ef87702ea.jpg)

![](images/p01_760a4d93382fdf416e41c5f2a5addd0d1c35b809ee02fe6fb2a80f01fe09898a.jpg)

深度优先遍历DFS:

```lisp
bool visited [MAX-VERTEX-NUM]i
void DFSTraverse(Graph G){
    for(v=0; v<G.vexnum; ++v)
    visited [V1 = FALSE;
    for(v=0; v<G.vexnum; ++v)
    if(!visited [V]) DFS(G,v);
}

void DFS(Graph(G, int v) {
    visit(v);
    visited [V1 = TRUE;
    for(w=FirstNeighbor(G,v); w>=0; w=NextNeighbor(G,v,w))
    if(!visited[w]) {
    DFS(G,w);
    }
}
```

空间复杂度最坏: $0(IV)$ 最好: $0(1)$ 时间多长度 $\left\{\begin{array}{l}\text { 邻递矩阵: } 0(IV)^{2} \\ \text { 邻接表: } 0(IV)+|E|\end{array}\right.$

遍历序列: 2163478

![](images/p01_b779c8cccad8dd26427046c8d5e8307ae5c47a2ecf8d6d5cd8b4d0de3ff780f5.jpg)

深度优先生成树：

![](images/p01_37f1fe3ddd11b00962b90f8f6b7f16b42963ba2fb319a92b770bcab525ef5373.jpg)

![](images/p01_5a9c7dbec5151bccf938a77af270abbc1f7d4073c6f1465113ad29eac64f0dec.jpg)

![](images/p01_2548e4dad97dbd71a549fa23786b8289855cc39c79ca27ffb237c80b71686402.jpg)

![](images/p01_d6fdfbd926429ba58d362437c781c558d161a0c5a71ef0186f71ba15775087aa.jpg)

深度优先生成森林：

对于无向图：调用BFS/DFS次数=连值分量数

对于连通图,只需调用一次BFS/DFS

对于有向图: 后起始顶点到其他各顶点都有路径, 只需调用一次DFS/BFS

对于强连通图,从任一顶点出发只需调用一次DFS/BFS

Part 5 最小生成树

最小生成树: 边的权值之和最小的生成树

最小生成树可能有多个,但权值之和唯一

最小生成树边数=顶点数-1

只有连通图才有生成树，非连通图只有生成森林

Prim等法： $0(IVI^{2})$ →稠密图

从某一顶点开始构建生成树每次将代价最小的新顶点纳入生成树,直到所有顶点都纳入门止

![](images/p01_8d1c8df318a3cf0ef490420db200f98f8d9c6abd66b1ac4b747ac2ef0c311f93.jpg)

Kruskal异法: $O(|E| \log_2 |E|) \rightarrow$ 梯疏图

每次选择一条权值最小的边使这条边两头连通,直到所有岔点都连通

![](images/p01_e7d4f950068734702cd8a7b48f822227a05e81303edae371b3360fb7c7c4e06e.jpg)

## Part 6 最短路径问题

BFS求无权图的单源最短路径：

```txt
void BFS_MIN_Distance(Graph G, int u) {
//d[i]: 从u到i的最短路径
for (i=0; i<G.vexnum; ++i) {
    d[i]=∞; //初始化路径长度
    path[i]=-1; //最短路径从哪个顶点过来
}
d[u]=0;
visited[u]=TRUE;
EnQueue(Q,u);
while(!isEmpty(Q)) {
    DeQueue(Q,u);
    for(w=FirstNeighbor(G,u); w>=0; w=NextNeighbor(G,u,w))
    if(!visited[w]) { //w为u的尚未访问的邻接顶点.
    d[w]=d[u]+1; //路径长度+1
    path[w]=u; //最短路径从u到w
    visited[w]=TRUE;
    EnQueue(Q,w);
    }
}
```

## Dijkstra 异法 (带权图、无权图): $O(|V|^{2})$

![](images/p01_20aa38241c9509ad69980023a2cc2701184af110c4af470d0f762993324d47c1.jpg)

初始:从V0开始,初始化三个数组:

<table><tr><td> $V_0$ </td><td> $V_1$ </td><td> $V_2$ </td><td> $V_3$ </td><td> $V_4$ </td></tr><tr><td>√</td><td>×</td><td>×</td><td>×</td><td>×</td></tr></table>

林记各顶点是否已找到最短路径

```txt
单源最短路径{BFS(元权) dist[5]: 0 10 ∞ ∞ 5}
```

| Dijkstra

心最短路径长皮

![](images/p01_2c3c2ddf89ed80c71dc5fd8bcd49d7e231f1797488f03c43b4e05c633220b5ff.jpg)

> 路径上的前驱

第1轮: 循环通历所有考点. 找到还没确定最短路径且dist最小的顶点Vi, 令 final [vi]=true

![](images/p01_6c085f69f44dd89759590162e0731404d43b3130181c0c20dbeebd85308472d8.jpg)

![](images/p01_34c9297e507f36ed679abd128c6f3b47cc20811ec6885f82089e500cdaa89027.jpg)

$$
\text { path } [ 5 ] = \boxed {- 1} \boxed {4} \boxed {4} \boxed {4} \boxed {0}
$$

检查所有邻接自Vi的顶点,若其final值为false,则更新dist和path

第2轮: 循环通历所有终点. 找到还没确定最短路径且dist最小的顶点Vi, 令 final [vi] = true

$$
\text { final } [ 5 ] = \begin{array}{c c c c c} V _ {0} & V _ {1} & V _ {2} & V _ {3} & V _ {4} \\ \hline \checkmark & X & X & \checkmark & \checkmark \\ \hline \end{array}
$$

$$
\text { dist } [ 5 ]: \boxed {0} \boxed {8} \boxed {1 3} \boxed {7} \boxed {5}
$$

$$
\text { path } [ 5 ] = \boxed {- 1} \boxed {4} \boxed {3} \boxed {4} \boxed {0}
$$

检查所有邻接自Vi的顶点,若其final值为false,则更新dist和path

第3轮: 循环通历所有终点. 找到还没确定最短路径且dist最小的顶点Vi, 令 final [Vi] = true

$$
\text { final } [ 5 ] = \begin{array}{c c c c c} V _ {0} & V _ {1} & V _ {2} & V _ {3} & V _ {4} \\ \hline \checkmark & \checkmark & X & \checkmark & \checkmark \\ \hline \end{array}
$$

$$
\text { dist[5]: } \quad 0 \quad 8 \quad 9 \quad 7 \quad 5
$$

$$
\text { path } [ 5 ]: - 1 4 1 4 0
$$

检查所有邻接自Vi的顶点,若其final值为false,则更新dist和path

第4轮: 循环通历所有终点. 找到还没确定最短路径且dist最小的顶点Vi, 令 final [vi] = true

$$
\text { final } [ 5 ] = \begin{array}{c c c c c} V _ {0} & V _ {1} & V _ {2} & V _ {3} & V _ {4} \\ \hline \checkmark & \checkmark & \checkmark & \checkmark & \checkmark \\ \hline \end{array}
$$

$$
\text { dist[5]: } \quad 0 \quad 8 \quad 9 \quad 7 \quad 5
$$

$$
\text { path } [ 5 ] = \boxed {- 1} \quad 4 \quad 1 \quad 4 \quad 0
$$

$V_{0}$ 到 $V_{2}$ 最短路径长度: $dist[2]=9 \Rightarrow V_{0} \rightarrow V_{4} \rightarrow V_{1} \rightarrow V_{2}$ Dijkstra 异法不适用于有负权值的带权图

Floyd并法：各顶点间的最短路径

![](images/p01_5eee5a07e857abfc937eace4729df623d567ead197904dc99ca8d97ae502f12b.jpg)

初始:不允许在其他顶点中转

$$
A ^ {(H)} =
$$

<table><tr><td></td><td> $V_0$ </td><td> $V_1$ </td><td> $V_2$ </td></tr><tr><td> $V_0$ </td><td>0</td><td>6</td><td>13</td></tr><tr><td> $V_1$ </td><td>10</td><td>0</td><td>4</td></tr><tr><td> $V_2$ </td><td>5</td><td>∞</td><td>0</td></tr></table>

目前来看,各顶点间的最短路径长度

$$
\text { path } ^ {(1)} =
$$

两个顶点之间的中转点.

<table><tr><td></td><td> $V_0$ </td><td> $V_1$ </td><td> $V_2$ </td></tr><tr><td> $V_0$ </td><td>-1</td><td>-1</td><td>-1</td></tr><tr><td> $V_1$ </td><td>-1</td><td>-1</td><td>-1</td></tr><tr><td> $V_2$ </td><td>-1</td><td>-1</td><td>-1</td></tr></table>

若允许在 $V_0$ 中转—求 $A^{(0)}$ 和 path $^{(0)}$ 可以解决负权值图,但不能解决带有"负权回函"的图

$$
A ^ {(0)} =
$$

<table><tr><td></td><td> $v_0$ </td><td> $v_1$ </td><td> $v_2$ </td></tr><tr><td> $v_0$ </td><td>0</td><td>6</td><td>13</td></tr><tr><td> $v_1$ </td><td>10</td><td>0</td><td>4</td></tr><tr><td> $v_2$ </td><td>5</td><td>11</td><td>0</td></tr></table>

<table><tr><td></td><td> $V_0$ </td><td> $V_1$ </td><td> $V_2$ </td></tr><tr><td> $V_0$ </td><td>-1</td><td>-1</td><td>-1</td></tr><tr><td> $V_1$ </td><td>-1</td><td>-1</td><td>-1</td></tr><tr><td> $V_2$ </td><td>-1</td><td>0</td><td>-1</td></tr></table>

$$
A _ {(i)} ^ {(k - 1)} [ i ] [ j ] > A ^ {(k - 1)} [ i ] [ k ] + A ^ {(k - 1)} [ k ] [ j ]
$$

$$
A ^ {(k)} [ i ] [ j ] = A ^ {(k - 1)} [ i ] [ k ] + A ^ {(k - 1)} [ k ] [ j ];
$$

$$
\text { path } ^ {(k)} [ i ] [ j ] = k
$$

否则保持总值

若允许在 $V_0, V_1$ 中转一求 $A^{(1)}$ 和 path

$$
A ^ {(1)} =
$$

<table><tr><td></td><td> $v_0$ </td><td> $v_1$ </td><td> $v_2$ </td></tr><tr><td> $v_0$ </td><td>0</td><td>6</td><td>10</td></tr><tr><td> $v_1$ </td><td>10</td><td>0</td><td>4</td></tr><tr><td> $v_2$ </td><td>5</td><td>11</td><td>0</td></tr></table>

<table><tr><td></td><td> $V_0$ </td><td> $V_1$ </td><td> $V_2$ </td></tr><tr><td> $V_0$ </td><td>-1</td><td>-1</td><td>1</td></tr><tr><td> $V_1$ </td><td>-1</td><td>-1</td><td>-1</td></tr><tr><td> $V_2$ </td><td>-1</td><td>0</td><td>-1</td></tr></table>

若允许在 $V_0, V_1, V_2$ 中转一求 $A^{(2)}$ 和 path $^{(2)}$

$$
A ^ {(2)} =
$$

<table><tr><td></td><td> ${v}_{0}$ </td><td> ${v}_{1}$ </td><td> ${v}_{2}$ </td></tr><tr><td> ${v}_{0}$ </td><td>0</td><td>6</td><td>10</td></tr><tr><td> ${v}_{1}$ </td><td>9</td><td>0</td><td>4</td></tr><tr><td> ${v}_{2}$ </td><td>5</td><td>11</td><td>0</td></tr></table>

<table><tr><td></td><td> $V_0$ </td><td> $V_1$ </td><td> $V_2$ </td></tr><tr><td> $V_0$ </td><td>-1</td><td>-1</td><td>1</td></tr><tr><td> $V_1$ </td><td>2</td><td>-1</td><td>-1</td></tr><tr><td> $V_2$ </td><td>-1</td><td>0</td><td>-1</td></tr></table>

for (int k=0; k<n; k++) {

//考虑以Vk作为中转点.

for(int

$$
i = 0; i <   n; i + +) \}
$$

$$
j = 0; j <   n; j + t) f
$$

//遍历整个矩阵，i为行号，j为列号

<table><tr><td></td><td>BFS</td><td>Dijkstra</td><td>Floyd</td></tr><tr><td>无权图</td><td>√</td><td>√</td><td>√</td></tr><tr><td>带权图</td><td>×</td><td>√</td><td>√</td></tr><tr><td>带负权图</td><td>×</td><td>×</td><td>√</td></tr><tr><td>带负权回路图</td><td>×</td><td>×</td><td>×</td></tr><tr><td>时间复杂度</td><td> $O(IVI^{2})/O(IVI+IEI)$ </td><td> $O(IVI^{2})$ </td><td> $O(IVI^{3})$ </td></tr><tr><td>用于</td><td>求无权图单源路径</td><td>求带权图单源路径</td><td>求带权图中各顶点间最短路径</td></tr></table>

## Part 7有向无环图描述表达式

$\begin{array}{l}\left((a+b)*(b*(c+d))+ (c+d)*e\right)*((c+d)*e) \\\text {step1: 把各个操作数不重复地排成一列 } \Longrightarrow ⓐ ⓑ Ⓒ ⓓ ⓔ \\\text {step2: 标出各个运算符的生效顺序 } \Longrightarrow \left((a+b)*(b*(c+d))+ (c+d)*e\right)*((c+d)*e) \\\text {① ④ ③ ② ⑦ ⑤ ⑥ ⑩ ⑧ ⑨}\end{array}$

step 3: 按顺序加入运算符, 注意"分层"

![](images/p01_80d325712d9181a947cb157b7367ca1b1774931dc0a107b13422d991719269ed.jpg)

step 4: 从底向上逐层检查同层运算符是否可以合体

![](images/p01_f321064ba1782c6ad6e92a1c54e88453e66d08cd05f160020ac3919097911d67.jpg)

## Part 8 拓扑排序

AOV网: 用DAG图(有向无环图)表示一个工程, 顶点表示活动, 边 $< \mathrm{V}_{\mathrm{i}}, \mathrm{V}_{\mathrm{j}} >$ 表示活动 $V_{i}$ 必须先于活动 $V_{j}$ 进行

![](images/p01_07032f1b553b3cd063dc78ad644be17c53bb3c9f98f4fb1406e71de56b3905d9.jpg)

拓扑排序:找到做事的先后顺序

拓扑排序实现: 从AOV网中选择一个入度为0的顶点并输出
从网中删除、该顶点和所有以它为起点的有向边
重复以上步骤直到当前 AOV 网为空或当前网中不存在无前驱
顶点为止
有问话

![](images/p01_a014e21dd02ba02d864f22100c93c7170780f2461e62ee5e87c85ec46f0c4f6c.jpg)

每个AOV网可以有一个或多个拓扑排序

#define MaxVertexNum 100 //图中顶点数目最大值

typedef struct ArcNode //边表结点
int adjvexi //该弧所指向的顶点的位置
struct ArcNode \*nextarc i //指向下一条弧的指针

3ArcNodei

typedef struct VNode{
VertexType data;
ArcNode \*firstarc;
//顶点表结点.
//顶点信息
//指向第一条依附于该顶点的指针?VNode, AdjList[MaxVertexNum];

typedef struct i
AdjList vertices; //邻接表
int vexnum, arcnum; //顶点数、孤数

3Graphi

bool TopologicalSort(Graph G) {
    Initstack(S);
    for (i=0; i<G, vexnum; i++)
} // 初始化栈，存入皮为0的顶点

```txt
if (indegree[i]==0)
    Push(s,i); //将所有入度为0的点进栈
int count=0; //记录当前已输出的顶点数
while (!IsEmpty(S))? //栈不空,则存在入度为0的顶点.
    Pop(s,i); //栈顶元素出栈
    printf[count++] = i; //输出顶点.i
    for (p=G.vertices[i].firstarc;p;p=p→nextarc)i
    //将顶点.i指向的顶点的入度-1,并将入度减为0的顶点压入栈s
    v=p->adjvex;
    if (!(--indegree[v])) 
    Push(s,v); //入度为0则出栈
    }
}
if (count < G.vexnum) return false; //拓扑失败,有回路
else return true;
}
```

逆拓扑排序：从AOV网中选择一个出度内O的顶点并输出从网中删除该顶点和所有以它为终点的有向边重复以上步骤直到当前AOV网为空
吃 下锅炒 切番茄 浣番茄 打鸡蛋 买菜

准鱼厨具

DFS算法实现连拓扑排序：

```c
void DFSTraverse(Graph G){
    for(v=0;V<G.vexnum i++v)
    visited [v]=FALSE;
    for(v=0;V<G.vexnum i++v)
    if(!visited[v])
    DFS(G,v);
}

void DFS(Graph G, int v){
    visited [v]=TRUE;
    for(w=First Neighbor(G,v);w>=0;w=Next Neighbor(G,v,w))
    if(!visited[w]){
```

## Part 9 关键路径

AOE网:在师权有向图中,以顶点表示事件,以有向边表示活动,以边上的权值表示完成该活动的开销

![](images/p01_54d0a5f9fbb85acf107ecef28a925dd1edcc77c487d98b067b4cd0da95811b45.jpg)

AOE网性质：

只有在某顶点所代表的事件发生后,从该顶点出发的各有同边所代表的活动才能开始

只有在进入某顶点的各有向边所代表的活动已结束时,该顶点所代表的事件才能发生

有些活动可以并行执行

关键路径:从源点到汇点的有向路径中,具有最大路径长度的路径

事件Vk的最早发生时间 $ve(k)$ —决定了所有从Vk开始的活动能开工的最早时间活动 $a_i$ 的最早开始时间 $e(i)$ —指该活动弧的起点所表示的事件的最早发生事件Vk的最迟发生时间 $vl(k)$ —在不推迟整个工程完成的前提下,该事件的最迟发生时间

活动ai的最迟开始时间l(i)—该活动弧的终点所表示的事件的最迟发生时间与该活动所需时间之差

活动 $a_i$ 的时间余量 $d(i) = u_i - e(i)$ — 在不增加完成整个工程所需时间的前提下，活动 $a_i$ 可以拖延的时间

$d(i)=0$ 的活动即关键活动,由关键活动组成的路径称为关键

路往

![](images/p01_b99e27a822f4ecf579908a14943a43393f9679fd05ccb29f307d8019e7eef7ab.jpg)

1:求所有事件最早发生时间 $ve()$ 按拓扑排序序列,依次求 $ve(k)$ $ve(k)=\text{Max}\left\{ve(j)+Weight(vj,vk)\right\}$ $V_j$ 为 $V_k$ 的任意前驱

<table><tr><td>ve(1)</td><td>ve(2)</td><td>ve(3)</td><td>ve(4)</td><td>ve(5)</td><td>ve(6)</td></tr><tr><td>0</td><td>3</td><td>2</td><td>6</td><td>6</td><td>8</td></tr></table>

拓扑排序: V1, V3, V2, V5, V4, V6 连拓扑: V6, V5, V4, V2, V3, V1

2. 求所有事件最迟发生时间 $vl(l)$ 拨逆拓扑排序, 依次求各点 $vl(k)$ $vl(l;汇点)=ve(l;汇点)$ $vl(k)=Min\{vl(j)-Weight(vk,vj)\}$ $V_j$ 为 $V_k$ 的任意后继

<table><tr><td> $vl(1)$ </td><td> $vl(2)$ </td><td> $vl(3)$ </td><td> $vl(4)$ </td><td> $vl(5)$ </td><td> $vl(6)$ </td></tr><tr><td>0</td><td>4</td><td>2</td><td>6</td><td>7</td><td>8</td></tr></table>

5.求所有活动时间余量 $d(i)$ $d(i) = l(i) - e(i)$

<table><tr><td>d(1)</td><td>d(2)</td><td>d(3)</td><td>d(4)</td><td>d(5)</td><td>d(6)</td><td>d(7)</td><td>d(8)</td></tr><tr><td>1</td><td>0</td><td>1</td><td>1</td><td>0</td><td>3</td><td>0</td><td>1</td></tr></table>

关键活动、关键路径特性：

3. 求所有活动最早发生时间 $e$ (   ) 若 $< {vk},{Vj} >$ 表示活动 $a_i$ ,则 $e\left( i\right)  = {ve}\left( k\right)$

<table><tr><td>e(1)</td><td>e(2)</td><td>e(3)</td><td>e(4)</td><td>e(5)</td><td>e(6)</td><td>e(7)</td><td>e(8)</td></tr><tr><td>0</td><td>0</td><td>3</td><td>3</td><td>2</td><td>2</td><td>6</td><td>6</td></tr></table>

4. 求所有活动最晚发生时间 $v$ (   ) 若 $< {vk},{Vj} >$ 表示活动 $a\mathrm{i}$ . 则 $v\left( i\right)  = v{l}\left( j\right)  - {weight}\left( {{vk},{v}_{j}}\right)$

<table><tr><td>l(1)</td><td>l(2)</td><td>l(3)</td><td>l(4)</td><td>l(5)</td><td>l(6)</td><td>l(7)</td><td>l(8)</td></tr><tr><td>1</td><td>0</td><td>4</td><td>4</td><td>2</td><td>5</td><td>6</td><td>7</td></tr></table>

→关键活动: $a_{2}, a_{5}, a_{7}$ 关键路径: $V_{1} \rightarrow V_{3} \rightarrow V_{4} \rightarrow V_{6}$

若关键活动耗时增加，则整个工程工期将增长

缩短关键活动的时间,可以缩短整个工程的工期

当缩短到一定程度时，关键活动可能会变成非关键活动

可能有多条关键路径,只有加快那些包括在所有关键路径上的关键活动,才能缩短工期

![](images/p01_9403086c72f33a0076228f11b062db5196b3ed97faea5d73115b98e17af103bd.jpg)

Part I 查找的基本概念、

查找表:查我的数据集合

关键字: 数据元素中唯一标识该元素的某个数据项的值

查找算法的评价指标：

查找长度:查找运算中,对比关键字的次数

平均查找长度(ASL): 查找长度平均值

→数据元素个数

$ASL = \sum_{i=1}^{n} P_i C_i$ → 查找先i个元素的查找长度
查找先i个元素概率

## Part II 顺序查找

算法思想:从头到jio挨个我

```txt
#typedef struct {
    ElemType *elem;
    int TableLen;
} SSTable;
int Search_Seq (SSTable ST. ElemType key) {
    int i;
    for (i = 0; i < ST.TableLen && ST.elem[i] != key i + i);
    // 查找成功，返回元素下标，否则返回-1
    return i == ST.TableLen ? -1 : i;
}
```

查找目标

29>21查找失败

一个成功结点查找长度=自身所在层数

![](images/p01_414fec4c217443d2fddf78a3f6fc219ef5cded91727650f2c8a4673f771c57be.jpg)

一个失败结点查找长度=其父结点所在层数

○→成功结点

共有 $n+1$ 仲查我失败情况

若各个关键字被查概率不同,则可按被查概率降序排列

→优点:查找成功时,ASL更少

折半查找：适用于有序的顺序表  
Part Ⅲ 折半查找  
![](images/p01_955694696f7fcadd44fd75f78dbc39059e62981d24310fbdd2f7c8419c3eefc6.jpg)

```c
int Binary-Search (SSTable L, ElemType key) {
    int low = 0, high = L.TableLen -1, mid;
    while (low < high) {
    mid = (low + high) / 2;
    if (L.elem[mid] == key)
    return mid;
    else if (L.elem[mid] > key)
    high = mid -1;
    else
    low = mid + 1;
    }
    return -1;
}
```

![](images/p01_288ef1fa03b81abcedd11aa8cfbb13fc690118060022d3c9bc3a3c21c6d8989f.jpg)

$$
A S L _ {\mathrm{成功}} = (1 \times 1 + 2 \times 2 + 3 \times 4 + 4 \times 4) / 1 1 = 3
$$

$$
A S L _ {\mathrm{频}} = (4 \times 3 + 8 \times 4) / 1 2 = 1 1 / 3
$$

折半查找判定树的构造：

如果当前 low 和 high 之间有奇数个元素，则 mid 分隔后，左右两部分元素一个数相等
如果当前 low 和 high 之间有偶数个元素，则 mid 分隔后，左半部分比右半部分少一个元素

→折半鱼我的判定树中,若 $mid = L(low + high)/2$ ,则对于任何一个各点,必有:

右子树结点数 - 左子树结点数 = 0 或 1

折半查找判定树一定是平衡二叉树且树高 $h = \lceil {\log }_{2}\left( {n + 1}\right) \rceil$

判定树结点关键字:左<中<右<=满足二叉排序树

失败结点: $n+1$ 个 = 成功结点的空链域数量

时间复杂度： $0(\log_{2}n)$

# Part 4 分块查找

查找思想：

块内无序，块间有序

![](images/p01_94605be4f8b5ee6c2903f40bdf4f8e4782444642fa34a3ce4127d4c6f8318feb.jpg)

算法过程 $\left\{\begin{array}{l} 在索引表中确定待查记录所属分块(可顺序/折牛) \\  在块内顺序查找\end{array}\right.$

用折半查找来分表,若素分表中不包含关键字,则最终会停在 ${low} < {high}$ ,要在 low 所拍的分块中查找

分块查找的平均查找长度 ${ASL} = {L}_{I} + {L}_{S}$ 分成b块,每块S个元表

索引查找

顺序查找索引表： $ASL=\frac{b+1}{2}+\frac{s+1}{2}$ 当 $s=\sqrt{n}$ 时， $ASL_{最小}=\sqrt{n}+1$

折半连找索引表：ASL= $\lceil {\log }_{2}\left( {b + 1}\right) \rceil  + \frac{s + 1}{2}$

![](images/p01_07a381b9e21a49aea5a608705f040066952e5086753fabb264a15f539ded1b84.jpg)

## PART 5 = 又排序树 (BST)

一棵二叉树或它二叉树,或是具有以下性质的

二叉杆：

① 左于树上所有法点的关键字均小于根法点的关键字

②石子树上所有该点的关键字均大于根法线的关键字。  
石子树、石子树又是一棵二叉排序树。

左右树结点值<根据点值<石头树结点值

进行中房遍历，可以得到一个递增的有房店列

1. 二叉排房树的查找

![](images/p01_da8a1e4eb53fa21a0d9b775d444f12b25e28d9a1a7bbd59c15c21c27cba36974.jpg)

若树非正, 目极值与根传点的值比较:

若相等，则查找成功；
若小于根本法点，则在石子树上查找，否则在石子树上查找。
查找成功，返回法点指针；
查找失败，返回Null。

```c
11 二叉排序不对值
typedef Struct BSTNode {
    int key;
    Struct BSTNode *lchild, *rchild;
} BSTNode, *BSTree;

11 在二叉排序不对中查找值为 key 的法总(非递归) D(1)
BSTNode *BST-Search(BSTree T, int key){
    while (T != Null && key != T->key) {
    if (key<T->key) T = T->lchild;
    else T = T->rchild; // 大于. 在右子树上查找
    }
    return T;
}

11 在二叉排序不对中查找值为 key 的法总(递归) D(h)
BSTNode *BST-Search(BSTree T, int key){
    if (T == Null)
    return Null;
    if (key == T->key)
    return T;
}
```

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
else if $L(\text{key} &lt; T \to \text{key})$
return BSTsearch(T→lchild,key);
else
return BSTsearch(T→rchild,key);
</div>

2. 二叉子排彦树的插入 一定插入化石结点

若原二叉子排彦树为空，则直接插入结点；否则，若关键字k小于根结点值，则插入到石子树，若关键字k大于根结点值，则插入到石子树。

```c
int BST-Insert(LBSTree &T, int k) {
    if (T == Nuu) {
    T = LBSTree)malloc(sizeof(LBSTNode));
    T->key = k;
    T->child = T->rchild = Nuu;
    return 1; //返回插入成功
    }
    else if (k == T->key) //对中存在相同关键字
    O(h)
    △ 引用类型
    引用上层的左右指针
```

```c
return 0;    的结点,插入失败
else if (k < T → key) 11 插入到T的石子树
    return BST-Zinsert(T → lchild, k);
else    11 插入到T的石子树
    return BST-Zinsert(T → rchild, k);
```

## 3. 二叉非彦权的构造

按照序列 ${S}_{\Delta T} = \left( {{150},{66},{60},{26},{21},{30},{70},{68}}\right)$ 建立 ${BST}$ .

```c
void Create-BST(CBSTree &T, int str[1], int n)  
T = Null; 11 初始时 T 为空时  
int i = 0;  
while (i < n)! 11 依次插入 BST-Insert(T, str[i]);  
i++;
```

不同的关键字序列可能导致同叔二叉排房树也可能得到不同叔二叉排房树.

## 4. 二叉排房权的删除

先于探索找到目标强正：

① 若被删除法点已是叶弦点，则直接删除，不会破坏二叉排彦树的外生质。

② 若焦点z只有一棵左右树或右子树，则让z的子树成为z父焦点的子树，替代z的位置。

③ 若结虫王有左右两棵子树，则令z的直接后继（或直接前马区）替代z，然后从二叉排彦树中删去这个直接后继（或直接前马区），这样就转换成了第一或第二种情况。

![](images/p01_79fc8accfbd118491b0fa8c0dd3c94d3dcc8aa1d43bea06bf7f2a86bf82d8a2e.jpg)

进行中房遍历,可以得到一个递增的有房序列.

![](images/p01_bb8a8c02a449e44a45f1c5cec15de548d31917d340aad3eb2a79baf34ed43189.jpg)

中房通化左根石
左根(左根石)
左根(左根石)根石

z的后继：z的石子树最后下
弦点（该弦点一定
没有后子树）

![](images/p01_f0dfe213053c918088e7a3158ff03f70ad24d633ab187a5a42c09cc11a9fd77e.jpg)

直挠前驱 直迹后继

中序遍历：11, 13, 19, 21, 26, 30, 50, 60, 61, 63, 65, 66, 70

![](images/p01_9adaf587b879daad8fb3ee39da36006acaea729c45beb8eee6652a64f8cddacb.jpg)

进行中房遍历,可以得到一个递增的有房序列.

![](images/p01_92abd433315ba3d8d05f9912ecf51e726a76c172078f42e61e29d9d43bcf4d2c.jpg)

中彦通加左根右
(左根右)根右
(左根左根右)根右

z的前子区：z的左子树最右下
第三点（该焦点一定
没有右子树对）

![](images/p01_b067f04bff40f483d056929f22f2850e098ee701823319aeaa072464e434fa0b.jpg)

5. 查找效率分析

查找长度：任查找运算中，需要对比关键字的次数，反映了查找操作时间复杂度。

查找成功的平均查找长度 ASL (Average Search length):

${ASL} = \left( {{1 * 1} + {2 * 2} + {3 * 4} + {4 * 1}}\right) /8 = {2.025}$

![](images/p01_dbd6da79ecedc8c4526f313224c4924dabae1ea415451b4f64eaaf8e7476cd66.jpg)

失败情况

最好情况：n个结点的
二叉树对最小高度为 $\log_{2n}j+1$ .
平均查找长度 = 0(log₂n)
最坏情况：每个结点只有一个分支，树高 n=结点数 n.
平均查找长度 = 0(n)

查找失败的平均查找长度 $A{S}_{2} = \left( {3 * 7 + 4 * 2}\right) /9 = {3.22}$

## PART 6 平衡二叉树(AV)

## 1. 平移二叉树的定义

平弦三角形对(AV)树一树上任一弦点的句子树和

右手树的高度之差不超过1.

法负平衡因子 = 左分树高 - 右分树高. (只能是 0, -1, 1)

```c
typedef Struct AVLNode;
int key; n数据域
int balance; 11 平级因子
struct AVLNode *lchild, *rchild;
} AVLNode, *AVlTree;
```

## 2. 问题最小不平衡子树

在插入操作时,只要将最小不平衡子对调整平衡.

则其他祖先传达都会恢复平衡。

$\therefore$ 在 $A$ 的左弦子的左弦不对中插入导致不平缓了

RR 在 A 的石状子的石子树中插入导致不单独了

以在A的左弦子的右子不对中插入导致不平数了

R1 在 A 的右弦子的左子才对中插入导致不平衡

$\therefore m : x = 1$ 或 ${3x} + {4y} + 1 = 0$

![](images/p01_8eea99a272c462718e7fe3bcf8c1ef7a2a429309d428e4c07ece5e2f446deefd.jpg)

目标：① 重复平衡；② 保持二叉排序特性.

二叉排度树对称性：左子对角点值<根法点值<右子对角法点值 $B_{L}<B<BR<A<AR$

↓石旋B

![](images/p01_58a1e1368e159aa4ceea153eb514c9ee1fa55534622be672d8988b9aa957c676.jpg)

(2) RR  
![](images/p01_084c31463e967652c437f2cc424eeeedc6e978bcca5caaa87792d7188cb6d266.jpg)

${Al} < {AcB} < {BCB}$

![](images/p01_81c574996541a4045aaa7906b741143b2ad292095143caed6fa97d0de878fa83.jpg)

(3) LR

(插至1C的哪个子树都不影响结果)

$Bl \angle B C L C C C R C A C A R$

H-1

![](images/p01_da2aed2c534f15d119a6bcbfa201566a45405d4a1de81d7c25316dba7920ffb6.jpg)

![](images/p01_2a47320ee816299731323aa841bdcd387ec602ae952845ad568b48e6af6b06a9.jpg)

(4) RL

同上里，懒得画了，先右方顶C再九方顶C

## 左孩子→右旋 右孩子→左旋

向右下旋转，p 向右上旋转：

是爹，p为左孩子，gf为f他爹

child = p->rchild;
child = f;
lchild/rchild = p;

只有在孩子才能石上旋

在A的左孩子的左子树中插入导致不平衡

调整：A的左孩子结点右上旋

RR

在A的右孩子的右子树中插入导致不平衡

调整：A的右孩子结点左上旋

## 调整最小不平衡子树A

只有有孩子才能在七方面

LR

向左下旋转，p 向左上旋转：
是爹，p 为右孩子，gf 为 f 他爹
child = p->lchild;
child = f; 只有右孩子在A的左孩子的右子树中插入导致不平衡

调整：A的左孩子的右孩子 先左上旋再右上旋

在A的右孩子的左子树中插入导致不平衡

调整：A的右孩子的左孩子先右上旋后左上旋

![](images/p01_47517464538cee03fbecbc56a8864c34e4f1c4bf8c47592ddf46129d620c8c70.jpg)

![](images/p01_0506ec7936569fece94215ee431a2eb0568899abb107f6caeca0036e4ee8ac54.jpg)

代码思路

![](images/p01_7ff940333b1c432b49eef2e3a40aeb3fdf7ba1ee609bbe3e395461ea4a3aeab5.jpg)

石旋

① $f \rightarrow 2child = p \rightarrow rchild$ ；
② $p \rightarrow rchild = f$ ；
③ $g_{f} \rightarrow 2child \mid rchild = p$ ；

gf→lchild|rchild

![](images/p01_365d2c2ac71a7cc9e9e605fcaa87e28830c2ae13b8342ec2a9a6b5b5787ea1e7.jpg)

$g_{t} \rightarrow |child| | rchild$

![](images/p01_ea881347efd1949ff0e8df7b40f67b05e801e44f4034d3b76629cf6b00b4ceec.jpg)

$gf \rightarrow lchild / rchild$

左方旋

![](images/p01_e191cf49a65de57f93f6d8776554f00f22272556aa9300165fe37c83727dd1f2.jpg)

## 3. 查找效率分析

若树高为 $h$ ，则最坏情况下，查找一个关键字最多需要对比 $h$ 二次，时间复杂度不可能超过 $O(h)$ 。

假设以 ${n}_{h}$ 表示深度为 $n$ 的平缓动对中含有的最少值总数, 则有 ${n}_{0} = 1,{n}_{1} = 1,{n}_{2} = 2$ ,并且有 ${nh} = n{n}_{h - 1} + n{n}_{h - 2} + 1$ . ${n}_{3} = 4,{n}_{4} = 7,{n}_{5} = {12}$ 左子树 石子树

可以证明含有n个弦点的平衡二叉树最大深度为 $O(\log_{2}n)$ .
平衡二叉树的平均查找长度为 $O(\log_{2}n)$ .

![](images/p01_67c026642d00b64c1755f1dc6fc077ddef6319b75b11f6134d992630261988a8.jpg)

# Part 7 平衡二叉树的删除、

步骤：1. 删陈结点(方法同“二叉排序树”)

2. 一路向北找到最小不平衡树

$O(\log_{2}n)$

3. 我最小不平衡子树下，“个头”最高的儿子，孙子

4. 根据孙子的位置,调整平衡(LL,RR,LR,RL)

5.如果不平衡向上传导,则继续②

4. 根据孙子的位置,调整平衡(LL, RR, LR, RL)

—孙子在LL:儿子右单旋

—孙子在RR:儿子左单旋

—孙子在LR: 孙子先左旋,再右旋

\- 孙子在 $RL$ : 孙子在右旋, 再左旋

![](images/p01_d93c0b043a9553bea8a653584f18986b40b7d111a7aa385229e3f7f79addcbac.jpg)

![](images/p01_c92d2c5063968da4a0e45cb9c12beb564a9ae82371d047307d88e51cbd77ec1d.jpg)

## Part I 红黑树定义与性质

红黑树定义:二叉排序数 $\Rightarrow$ 左<根<右

\- 每个先点,或是红色,或是黑色

\- 根结点是黑色

左根右，根叶黑不红红，黑路同叶结点是黑色

不存在两个相邻结点是红色

一对每个结点,从该结点到任一叶结点的简单路径上,所含黑结点数目相同

struct RBnode{
int key;
RBnode\* parent i
RBnode\* lchild i
RBnode\* rchild i
int color i
}

结点的黑高bh: 从来结点出发到任一空叶结点, 路径上黑结点总数

![](images/p01_1d6abcef4cdf3b0608e2b737a40a05754b8ca7d177bf6eee2e82dd0c647469f7.jpg)

性质 $\left\{\begin{array}{l} 从根结点到叶结点的最长路径不大于最短路径的2个有n个内部节点的红黑树高度h\leqslant2\log_{2}(n+1) \end{array}\right.$

查找操作时间复杂度： $O(\log_{2}n)$

从根出发,左小右大,若查到一个空叶差点,则查找失败

## Part Ⅱ红黑树的插入

步骤：先查找，确定插入位置，插入新终点。

新结点是根——染肉黑色

新结点:非根—染材红色

若插入新结点后满足红黑树，则结束

若插入新结点后不满足红黑树，则需要调整，使其满足

黑叔：旋转+染色

→看新考点、叔叔的脸色

LL:右旋,久换爷+染色

-RR: 左旋,久换爷+染色

LR: 左、右单旋，儿换爷+染色

.RL:右、左单旋,儿换爷+染色

红椒:染色+变新

—叔父爷染色，爷变为新结点。

从一棵空树开始,连入:20,10,5,30,40,57,3,2,4,35,25,18,22,23,24,19,18

![](images/p01_39abb7607a005e7ff3e9e4a38a7194b6074f766b6d6bfceb17cba27e6db6cd3d.jpg)

![](images/p01_a9bcd12626053fa098e58801e7d6b2366975e2cb13a7b6b3b509dcee7f218f82.jpg)

![](images/p01_589a192a4b778404f7c3577726bbf735dc2538ea9366d820784e80bd7f9291b0.jpg)

![](images/p01_8b1aea9b568cf1bc9e1a9b53e5e1d004ea6801816df4957fc540bbc81e8f7b95.jpg)

![](images/p01_4656b19c4ec894f854592a66c52ce77f84929c84fb285eb2e670010be8033ac0.jpg)

![](images/p01_e130a302f4423015ed7a4b652902a69d24ac8458348c3e72aa2f30affa6d1df9.jpg)

![](images/p01_21c135d93881d50b8c9e77039a3443dfe44e8f752e872679eaed8c7c0a931291.jpg)

![](images/p01_8a30c6971894a4a0f433f67ec6a52251cc2fdf16786e45489f6b467e7c210a65.jpg)  
若红黑树高度=h，则根节点黑高bh≥h/2，所以内部节点数n≥2^{h/2}-1，所以h≤2log\_{2}(n+1) 若根结点黑高为h，则内部结点数至少为z^{n}-1个，最多有z^{2^{n}}-1个

## Part 1 B树

如何保证 $m$ 又查找树查找效率？

m叉查找树,规定除根结点外,任何岔点至少有[m/2]个分叉.即至少有[m/2]-1个关键字

且任何一个结点，其所有子树高度都相同

![](images/p01_14a1844495fb39d3458e1c2fcb8d7925fba6c1fd0802efde53bba81c7011e76b.jpg)

B.树(多路平衡查找树)

-B树的阶：B树中被允许的孩子个数的最大值

m叉B树s树中每个结点至多有m棵子树,有m-1个关键字

亏根各点不是终端结点,则至少有2棵子树

除根告点外,所有非叶告点,至少有[Tm/2]棵子树

所有叶子结点都出现在同一层上且不带信息

S根结点的子树数∈[2,m],关键字数∈[1,m-1]

其他结点子树数 $\in  \left\lbrack  {\lceil m/2\rceil ,m}\right\rbrack$ ,关键字数 $\in  \left\lbrack  {\lceil m/2\rceil - 1,m - 1}\right\rbrack$

对任一考点,其子树高度都相同

关键字值:子树 0 < 关键字 1 < 子树 1 < 关键字 2 < …

n个关键字的m阶B树： $\log_{m}(n+1)\leq h\leq\log_{\lceil m|27}\frac{n+1}{2}+1$

## Part I 排序的基本概念

排序算法的评价指标：稳定性、时间复杂度、空间复杂度

关键字相同的元素在排序之后相对位置不变

分类{内部排序→关注如何使算法时、空复杂度更低

外部排序→还要关注如何使读/写磁盘次数更少

## Part II 插入排序

算法思想: 每次将一个待排序的记录按其关键字大小插入到前面已排好的子序列中,直到全部记录插入完成

```solidity
49 38 65 97 76 13 27 49
0 1 2 3 4 5 6 7

38 49 65 97 76 13 27 49
0 1 2 3 4 5 6 7

38 49 65 97 76 13 27 49
0 1 2 3 4 5 6 7

38 49 65 97 76 13 27 49
38 49 65 76 97 13 27 49
0 1 2 3 4 5 6 7

13 38 49 65 76 97 27 49
0 1 2 3 4 5 6 7

13 27 38 49 65 76 97 49
0 1 2 3 4 5 6 7

13 27 38 49 49 65 76 97
0 1 2 3 4 5 6 7
```

```txt
void InsertSort(int A[1].int n){
    int i, j, temp;
    for (i=1; i<n; i++)
    if (A[i]<A[i-1]) { // A[i]小于其前驱
    temp = A[i];
    for (j=i-1; j>=0 && A[j] > temp; --j)
    A[j+1]=A[j]; //所有大于temp的元素向后挪位
    A[j+1]=temp; //复制到插入位置
}
```

```lisp
void InsertSort (int A[1, int n) {
    int i, j;
    for (i = 2; i <= n; i++) // 依次将 A[2] ~ A[n] 插入已排序序列
    if (A[i] < A[i-1]) {
    A[0] = A[i]; // A[0] 作为哨兵
    for (j = i-1; A[0] < A[j]; --j)
    A[j+1] = A[j]; // 向后挪位
    A[j+1] = A[0];
    }
}
```

空间复杂度：0(1)

时间复杂度 $\left\{\begin{array}{l}\text { 最好: }0(n)\rightarrow\text { 顺序排放 } \\ \text { 最坏: }0(n^{2})\rightarrow\text { 逆序排放 } \\ \text { 平均: }0(n^{2})\end{array}\right.$

优化:折半插入排序

先用折半查找找到应该插入的位置,再移动元素当 ${low} >$ high. 停止折半查找,应将 $\left\lbrack  {{low,i - 1}}\right\rbrack$ 元素全部后移,并将 $A\left\lbrack  0\right\rbrack$ 复制到 low 所指位置

![](images/p01_8b35364af7f4f9f2e2be0117d7f38d0a506cefba31c3094e6cc88d65953af68a.jpg)

![](images/p01_61b4052c61d160ff2010623e44b039b7ccc0c080377fc1da74c85df2bf026239.jpg)

![](images/p01_2f36ce9d89e3b1f51c87abbaa7feaf3d771b66359cf05fa0fabe36bf8fed08f6.jpg)

![](images/p01_7f87bc803cee9c246732a3424f50183ffc6b406e4655fe7512d9334bfa81e78f.jpg)

```txt
void InsertSort(int A[1, int n){
    int i, j, low, high, mid;
    for (i = 2; i <= n; i++) {
    A[0] = A[i];
    low = 1; high = i - 1;
    while (low <= high) {
    mid = (low + high) / 2;
    if (A[mid] > A[0]) high = mid - 1;
    else low = mid + 1;
    }
    for (j = i - 1; j >= high + 1; -- j)
    A[j + 1] = A[j]; // 统一后移元素
    A[high + 1] = A[0];
    }
}
```

## 希尔排序：

先追求表中元素部分有序,再逐渐逼近全局有序

先将待排序表分割成若干形如 $L[i,i+d,i+2d,\ldots,i+kd]$ 的“特殊”子表，对各个子表分别进行直接插入排序，缩小d，重复上

![](images/p01_94b2f74cc1624b8773795b0d5ee4d612604b862f031654e4a8241736a09ff22c.jpg)

![](images/p01_e96b1be84ff6cdb176b45242c435820e09db19acba34465761f73e470fc441b0.jpg)

述过程, 直到 $d = 1$

![](images/p01_399377d92d3c92632f92748a67c0fe00f029ca5c915fbac1a455a4462611d8c6.jpg)

## 第一趟: $d_{1}=n/z=4$

![](images/p01_b1559f88aa7f61f6f14c12c108d5142017ed388a681725df7d6d2858110907d1.jpg)

![](images/p01_c8538374347c818a1a236f2c240edc3823711a893122303dfee44b0130ee7e93.jpg)

$$
\boxed { \begin{array}{c c c c c c c c c} \square & \square & 3 8 & \square & \square & \square & 1 3 & \square & \square \\ \hline \end{array} }
$$

![](images/p01_a6949a6e9e00da66a77cbb063ff5fa5ebace530d4cfcfc7606564bf2339d0866.jpg)

![](images/p01_4b92dac1f82a5386c31240a981efa5e50a29f9c5fe8f54c0db538584ecc3e993.jpg)

![](images/p01_192cbf048a3c8d7eaa42f6e2ff823e7c52a337e2261c101b391c12f2c7f3e352.jpg)

![](images/p01_6751a85c67a1081a2db6626dbcec7bffe4a8b8326283d1e73fceb27bd6b23f89.jpg)

![](images/p01_b35f21f675b0b17902fc290273c941811cfd6407af928874746cb2c737d398d7.jpg)

![](images/p01_fcc0b8b18a1f8b9fc4b09f157c9175c1082c156ed9037f18813c82240624256d.jpg)

![](images/p01_429748b235eba36a090c8597a15daa1faaaf7550956e80e9dd962c720a32db77.jpg)

![](images/p01_91eb74555e9e748e005647db6639015e163030715727d9ac50a8198c947ab930.jpg)

![](images/p01_9f52fa3d0f0c8deb4cc86f9ad814bcba855c4f480987e740fbc2e04a3b576b09.jpg)

![](images/p01_2d58a0f3a6a401dfda8fe9a9d8010457e8c98c9de0990c1c38ac99ffd5604014.jpg)

![](images/p01_dfd205d834abf536412cb09020d05ad67ed8bebd038756d1a02f7c4d6f68601d.jpg)

![](images/p01_46129b59403f85418b6eb4ae4f62d9f6ef4dad58dfed00a9d91a52dcd25ee824.jpg)

## 第2趟: $d_{2}=d_{1}/2=2$

![](images/p01_f0459ed2dcdceeea29604046365732f0c6bda7485ee44e9fc15c8a1ba1feede5.jpg)

![](images/p01_478618909a224f7b75d7d56b189d6fd4ae2c9aed421fa1f36067717af4298928.jpg)

![](images/p01_dc3ed2150fbe743f2ccb358b65e9c2e440e2a398e315770e02788ababe4a8ffa.jpg)

![](images/p01_418dbd732092b563cff16525d271586cb8e24ff8957bda241b285219bccbf992.jpg)

![](images/p01_f95b664e2a3fb18795f5b2c77edb43f369af01a4fa7c523832184e00d08753b2.jpg)

![](images/p01_87472e88a1f1e4d7ff2eae16085e0b2011d6bce984950dc516fd2a9399dbf875.jpg)

![](images/p01_f73383ebccc5d52a9bac5bb7cbc043c9520aa3e23111292c92da2729e448b45b.jpg)

![](images/p01_b512f4a74e2e2dcaf906b0dccc528f895544d4a7873f89f6bf6bff967fe7ff84.jpg)

第3趟 ${d}_{3} = {d}_{2}/2 = 1$

![](images/p01_75654f8d9b6e68722a9f75488263397de2d5af13d319e01b2bc4a977afe510d4.jpg)

```txt
void ShellSort(int A[], int n) {
    int d, i, j;
    for (d = n/2; d >= 1; d = d/2)
    for (i = d + 1; i <= n; i++) // 从子表名2个元素开始对子表进行
    if (A[i] < A[i - d]) { 直接插入排序
    A[0] = A[i];
    for (j = i - d; j > 0 && A[0] < A[j]; j -= d)
    A[j + d] = A[j];
    A[j + d] = A[0];
    }
}
```

空间复杂度=0(1)

稳定性：不稳定 且反支持顺序表

时间复杂度:最坏 $O(n^{2})$

$d=1$ 时直接插入排序

# Part 3 交换排序

基于“交换”的排序:根据序列中两个元素关键字的比较结果来对换这两个记录在序列中的位置

昌泡排序: 从后往前两两比较相邻元素的值, 后打逆序, 则交换, 直到序列比较完——“一趟”

第一趟: 49 38 65 97 76 13 27 49
0 1 2 3 4 5 6 7
49 38 65 97 76 13 27 49
0 1 2 3 4 5 6 7
49 38 65 97 13 76 27 49
0 1 2 3 4 5 6 7
49 38 65 13 97 76 27 49
0 1 2 3 4 5 6 7
49 38 13 65 97 76 27 49
0 1 2 3 4 5 6 7
49 13 38 65 97 76 27 49
0 1 2 3 4 5 6 7
13 49 38 65 97 76 27 49
0 1 2 3 4 5 6

13 49 38 65 97 76 27 49
0 1 2 3 4 5 6 7

第一趟排序使关键字最小的一个元素“昌”到最前面

第2趟: 13 49 38 65 97 76 27 49
0 1 2 3 4 5 6 7

13 49 38 65 97 27 76 49
0 1 2 3 4 5 6 7

13 49 38 65 27 97 76 49
0 1 2 3 4 5 6 7

13 49 27 38 65 97 76 49
0 1 2 3 4 5 6 7

13 27 49 38 65 97 76 49
0 1 2 3 4 5 6 7

13 27 49 38 65 97 76 49
0 1 2 3 4 5 6 7

第2趟排序后,最小的2个元素会“昌”到最前面

第3趟: 13 27 49 38 65 97 49 76
0 1 2 3 4 5 6 7

13 27 49 38 49 65 97 76
0 1 2 3 4 5 6 7

13 27 49 38 49 65 97 76
0 1 2 3 4 5 6 7

13 27 38 49 49 65 97 76
0 1 2 3 4 5 6 7

13 27 38 49 49 65 97 76
0 11 2 3 4 5 6 7

第3趟排序后,最小的3个元素会“昌”到最前面

第4趟：
13 27 38 49 49 65 76 97
0 1 2 3 4 5 6 7

13 27 38 49 49 65 76 97
0 1 2 3 4 5 6 7

13 27 38 49 49 65 76 97
0 1 2 3 4 5 6 7“考某一趟排序没有发生‘交换’，说明此时已经整体有序

```txt
第5趟：
13 27 38 49 49 65 76 97
0 1 2 3 4 5 6 7
13 27 38 49 49 65 76 97
0 1 2 3 4 5 6 7
13 27 38 49 49 65 76 97
0 1 2 3 4 5 6 7
13 27 38 49 49 65 78 97
0 1 2 3 4 5 6 7
13 27 38 49 49 65 76 97
0 1 2 3 4 5 6 7
13 27 38 49 49 65 76 97
0 1 2 3 4 5 6
```

```txt
//交换
void swap(int &a, &b){
    int temp = a;
    a = b;
    b = temp;
}

//昌泡排序
void BubbleSort(int A[], int n){
    for (int i = 0; i < n - 1; i++) {
    bool flag = false;
    for (int j = n - 1; j > i; j--)
    if (A[j - 1] > A[j]) {
    swap(A[j - 1], A[j]);
    flag = true;
    }
} //本趟昌泡是否发生交换
```

![](images/p01_cac0f74f604d7332c10ee0080f76e33d784de62a595df3eb0c11946d450eef09.jpg)

空间复杂度: 0(1)

时间复杂度 $s$ 最好: $0(n)$ 比较次数: $n-1$ 交换次数: $0$

最坏: $0(n^{2})$ 比较次数: $(n-1)+(n-2)+\cdots+1=\frac{n(n-1)}{2}$ 交换次数: $\frac{n(n-1)}{2}$

平均: $O\left( {n}^{2}\right)$

稳定,可以用在链表

不稳定

快速排序:每一趟排序都会有一个元素确定最终位置

\- 思想: 在待排序表 $[1, \ldots, n]$ 中任取一个元素 pivot 作为基准, 通过一趟排序将表划分为两部分 $L[1, \ldots, k-1]$ , 和 $L[k+1, \ldots, n]$ , 使得 $[1, \ldots, k-1] < k \leq [k+1, \ldots, n]$ , 则 pivot 放在了最终位置上

作为基准←49

low和high都住中间扫描←更小的元素都交换到左边更大的元素都交换到右边时间复杂度: $0(n* \text{递归层数})$

![](images/p01_264f39cc5359bc392c0a567d3f6ea2918b2dcc6ae9b5f696ec5fdf787e66b7ff.jpg)

![](images/p01_b620a5b766015db585e14329579e59b61f3f0ac8b44d25c9ad7c6fc50090aa0a.jpg)

```txt
void QuickSort (int A[], int low, int high) {
if (low < high) {
    int pivotpos = Partition(A, low, high);
    QuickSort(A, low, pivotpos - 1); // 划分左子表
    QuickSort(A, pivotpos + 1, high); // 划分右子表
}
```

```txt
int Partition(int A[1, int low, int high){
    int pivotpos = A[low]; //第一个元素作为基准
    while (low < high) { //用low和high搜索基准的最终位置
    while (low < high && A[high] >= pivot) --high;
    A[low] = A[high]; //比基准小的元素移到左边
    while (low < high && A[low] <= pivot) ++low;
    A[high] = A[low]; //比基准大的元素移到右边
}
A[low] = pivot; //基准元素存放的最终位置
return low;
}
```

$\Rightarrow$ 最好: $0(n\log_{2}n)$ →每次划分平均
最坏: $0(n^{2})$ →原本正序或逆序

第一层 QuickSort 处理后：

第二层 QuickSort 处理后：

```txt
第三层 QuickSort 处理后：
```

```txt
第四层 QuickSort 处理后：
```

空间复杂度: 0 (适归层数)

$\Rightarrow$ 最好: $0(\log_{2}n)$ 最坏: $0(n)$

后初始序列有序及逆序,对快速排序性能最差把n个元素组织成二叉树，二叉树的层数就是远归调用的层数

n个焦点的二叉树
最小高度= $\lfloor\log_{2}n\rfloor+1$ 最大高度=n

![](images/p01_1c7c5eda48d289a7014b7b2e59a0c563b50ffc6e5cccf56f782c2d5934922eff.jpg)

# Part 4 选择排序

选择排序: 每一趟在待排序元素中选取关键字最小(或最大)的元素加入有序子序列

简单选择排序：n个元素进行n-1趟处理，最小

不稳定

49 38 65 97 76 13 27 49
待排序元素 >最小
13 38 65 97 76 49 27 49
待排序元素 >最小
13 27 65 97 76 49 38 49
待排序元素 >最小
13 27 38 97 76 49 65 49
待排序元素 >最小
13 27 38 49 76 97 65 49
待排序元素 >最小
13 27 38 49 49 97 65 76
待排序元素 >最小
13 27 38 49 49 65 97 76
待排序元素 >最小

```txt
void SelectSort(int A[], int n) {
    for (int i = 0; i < n - 1; i++) {
    int min = i; // 记录最小元素值
    for (int j = i + 1; j < n; j++) // 在 [i...n-1] 中选择最小的元素
    if (A[j] < A[min]) min = j; // 更新最小元素位置
    if (min != i) swap(A[i], A[min]); // 最小的元素放到 i 所指位置
    }
}
```

空间复杂度: D(1)

时间复杂度: 对比关键字: $n(n-1)/2$ 次 元素交换次数 $<n-1 \Rightarrow o(n^{2})$

既可以用于链表,也可用于顺序表与序列状态无关

堆排序：堆{大根堆： $L(i) \geq L(2i)$ 且 $L(i) \geq L(2i+1) (1 \leq i \leq n/2)$ 小根堆： $L(i) \leq L(2i)$ 且 $L(i) \leq L(2i+1) (1 \leq i \leq n/2)$

![](images/p01_d9fbe3100605ce44dfabef7243df4563410b1040ecaa56e4b0dd2e139b6d8270.jpg)

![](images/p01_eb7716aec25984eba2200979293add45dd5f3fac08842290894c1c4f8e27b965.jpg)

建立大根堆=

![](images/p01_ff62c5593d7b68f71c3ca9a210536452930d76b4d664addd62dd166ccd0dcbe7.jpg)

![](images/p01_83f7131860340f77f976019143bcd4364dbeabe8f231fb52afed77c33a77bafc.jpg)

$$
\Rightarrow i \leq \lfloor n / 2 \rfloor
$$

把所有非终端结点都检查一遍,是否满足大根堆要求,如不满足,则进行调整,将当前结点与更大的一个孩子互换

![](images/p01_04fa099d1c722564b4745793b1e7893598d8ced1d1c033900e2a81ed0aec2e5d.jpg)

![](images/p01_1d0e54789532f826665715da23559f39f71c0c6380e6678aac8f8da7cdc48be1.jpg)

```c
void BuildMaxHeap(int A[1, int len) { // 建立大根堆
    for (int i = len / 2; i > 0; i--) // 从后往前调整所有非终卸给点、
    HeadAdjust(A, i, len);
}

// 将以 K 内根的子树调整为大根堆
void HeadAdjust(int A[1, int k, int len) {
    A[0] = A[k];    // A[0] 暂存子树的根给点、
    for (int i = 2 * k; i <= len; i *= 2) { // 没 key 较大的子结点向下筛选
    if (i < len && A[i] < A[i + 1])
    i++;    // 取 key 较大的子结点的下标
    if (A[0] >= A[i]) break;
    else {
    A[k] = A[i];    // 将 A[i] 调整到双条上
    k = i;    // 修改 K 的值，以便继续向下筛选
```

---

<!-- 分块 02: p1-16 -->

//被筛选结点的值放入最终位置

基于大根堆进行排序:每一趟将堆顶元素加入有序子序列与待排序序列中的最后一个元素交换

![](images/p02_311ebac53fa4342c19c6679e3a7bedca61048bac1ce88ff681116b69503e0042.jpg)

![](images/p02_532666bc14d3c91f36be75b9c523f5e5dcd9dbf7d452a9a6e77f91d947f76964.jpg)

```txt
void HeapSort(int A[], int len) {
    BuildMaxHeap(A, len);
    for (int i=len; i>1; i-->){
    swap(A[i], A[i]); // 堆顶元素和堆底交换
    HeadAdjust(A, 1, i-1);
    }
}
```

一个终点,每“下坐”一底,最为只需对比关键字2次

若树高为h,某结点在第i层,则将这个结点向下调整最多只带“下坐”h-i层,
关键字对比不超过2(h-i)次

建堆过程,关键字对比次数不超过4n, 建准时间复杂度为 $0(n)$ 排序: $o(n\log_{2}n) \longrightarrow$ 唯排序时间复杂度: $o(n)+o(n\log_{2}n)=o(n\log_{2}n)$ 空间复杂度: $O(1)$

## 堆排序是不稳定的

堆的插入：

对于小根堆,新元素做到表尾,与父节点对比,若新元素比父节点小,则将二者互换,新元素就这样一路“上升”直到无法继续上升

![](images/p02_e61d4f02edb206dd77f2e0b38fc6d0390512c1cef06b14ea9033c31ddb16c46f.jpg)

堆的删除：

![](images/p02_54cdd1a625c92dc91df128445ddd3d8abe91835dbb453c2771aa21dd50584237.jpg)

被删除元素用栈底元素代替,然后让仅元素不断“下坠”,直到无法下坠为止

下方有2个孩子,要对比关键字2次
下方有1个孩子,要对比关键字1次

小根堆: 关键字最大记录一定存储在这个堆所对应的完全二叉树的叶结点中, 二叉树中最后一个非叶结点存储在 $\lfloor n/2 \rfloor$ 中, 所以关键字最大记录存储范围: $\lfloor n/2 \rfloor + 1 \sim n$

# Part 5 归并排序

概念: 把两个或多个已经有序的序列合并成一个 稳定

对比i和j所指元素,选择更小一个放入k所指位置

![](images/p02_c9bc32c79fece9fac2a70ea1ff8cb3086ae568b146bb7f3a614239621031022a.jpg)

![](images/p02_4664dbb78dc7771bd4de534fc5550e383a85c5aa64f8e78a3551b50443e05c2b.jpg)

只剩一个子表未合并时,可将剩余元表全都加入总表

![](images/p02_c2e3ec792d4b7534ed884cd7d8abd8563f1245cb3b6820fc2d525618ba316af6.jpg)

m路归并,每选出一个元素需要对比关键字m-1次

![](images/p02_22b87e395657e73fa9657bcaf722c2a804d35deb0a3f0fde1eb4e7d49412dc82.jpg)

图8.8 2路归并排序示例  
```c
//把数组内的两个有序序列归并成一个
int *B = (int *)malloc(n * sizeof(int)); //辅助数组B
//A[low ... mid]和A[mid+1 ... high]各自有序,将两个部分归并
void Merge(int A[], int law, int mid, int high){
    int i, j, k;
    for (k = low; k <= high; k++)
    B[k] = A[k]; //A中所有元素复制到B中
    for (i = low, j = mid + 1, k = i; i <= mid && j <= high; k++) { //归并
    if (B[i] <= B[j])
    A[k] = B[i++] ; //将较小值复制到A中
    else
    A[k] = B[j++] ;
}
while (i <= mid) A[k++] = B[i++] ;
while (j <= high) A[k++] = B[j++] ;
}
```

```txt
void MergeSort (int A[ ], int low, int high) {
    if (low < high) {
    int mid = (low + high) / 2;
    MergeSort(A, low, mid); // 左半部分归并排序
    MergeSort(A, mid + 1, high); // 右半部分归并排序
    Merge(A, low, mid, high);
    }
}
```

n个元素进行2路归并排序,归并趋数= $\lceil\log_{2}n\rceil$

每趟归并时间复杂度为 $0(n)$ ，则算法时间复杂度为 $0(n\log_{2}n)$

空间复杂度: 辅助数组 B, O(n)

## Part 6 基数排序

![](images/p02_757181748cdc94ae2d0a30e4cfd9c2bce0bb7be53c3bfa2f8a3a8bb34a3c9e7e.jpg)

基数排序得到递减序列过程：

初始化: 设置 r 个空队列, Qr-1, Qr-2, ..., Qo

按各个关键字位权重递增次序,对d个关键字位分别“分配”“收集”

分配: 顺序扫描各个元素, 若当前处理的关键字位 = x, 则将 x 插入 Qx 队尾

回收: 把 $Q_{r-1}, Q_{r-2} \ldots Q_0$ 各个队列中的结点依次出队并链接

## 基数排序并不是基于“比较”的算法

基数排序得到递增序列过程：

初始化：设置 $r$ 个空队列, ${Q}_{0},{Q}_{1},\cdots ,{Q}_{r - 1}$

按各个关键字位权重递增次序,对d个关键字位分别“分配”“收集”

分配: 顺序扫描各个元素, 若当前处理的关键字位 = x, 则将 x 插入 Qx 队尾

回收: 把 $Q_{0}, Q_{1}, \ldots, Q_{r-1}$ 各个队列中的结点依次出队并链接

空间复杂度： $Q(r)$ r:每位可能的取值个数时间复杂度: 一趟分配 $O(n)$ , 一趟收集 $a(r)$ 共 $d$ 趟分配. 收集 $\Rightarrow 0(d(n+r))$ 且与序列初始状态无关

基数排序擅长解决问题：

\- 数据元素的关键字可以拆分为 $d$ 组, 且 $d$ 较小

每组关键字取值范围不大,即r较小

数据元素个数n较大

表 8.1 各种排序算法的性质

<table><tr><td rowspan="2">算法种类</td><td colspan="3">时间复杂度</td><td rowspan="2">空间复杂度</td><td rowspan="2">是否稳定</td></tr><tr><td>最好情况</td><td>平均情况</td><td>最坏情况</td></tr><tr><td>直接插入排序</td><td> $O(n)$ </td><td> $O(n^2)$ </td><td> $O(n^2)$ </td><td> $O(1)$ </td><td>是</td></tr><tr><td>冒泡排序</td><td> $O(n)$ </td><td> $O(n^2)$ </td><td> $O(n^2)$ </td><td> $O(1)$ </td><td>是</td></tr><tr><td>简单选择排序</td><td> $O(n^2)$ </td><td> $O(n^2)$ </td><td> $O(n^2)$ </td><td> $O(1)$ </td><td>否</td></tr><tr><td>希尔排序</td><td colspan="3"></td><td> $O(1)$ </td><td>否</td></tr><tr><td>快速排序</td><td> $O(n\log_2n)$ </td><td> $O(n\log_2n)$ </td><td> $O(n^2)$ </td><td> $O(\log_2n)$ </td><td>否</td></tr><tr><td>堆排序</td><td> $O(n\log_2n)$ </td><td> $O(n\log_2n)$ </td><td> $O(n\log_2n)$ </td><td> $O(1)$ </td><td>否</td></tr><tr><td>2路归并排序</td><td> $O(n\log_2n)$ </td><td> $O(n\log_2n)$ </td><td> $O(n\log_2n)$ </td><td> $O(n)$ </td><td>是</td></tr><tr><td>基数排序</td><td> $O(d(n+r))$ </td><td> $O(d(n+r))$ </td><td> $O(d(n+r))$ </td><td> $O(r)$ </td><td>是</td></tr></table>

## Part 7 外部排序

数据元素太多,无法一次性全部读入内存←

外部排序→生成初始归并段→第一趟归并→第二趟归并→第三趟归并

![](images/p02_dafec886ad1d5caf9f5e62a771e703490961846f30518b61f48d6466c222f99f.jpg)

有序文件

外部排序时间开销=读写外存时间+内部排序时间+内部归并时间

优化: 减少归并趋数 $\Longrightarrow$ 进行多路归并, 减少磁盘 I10 次数

对r个初始归并段,做k路归并,则归并树用k叉树表示

若树高为h，则归并趋数=h-1= $\lceil \log_{k} r \rceil$

k越大，r越小，归并趋数越

多路归并影响：

① $k$ 路归并,要开辟 $k$ 个缓冲区,内存开销增加

②各挑选一个关键字,要对比关键字k-1次,内部归并所需时间增加

优化2：减少归并段数量 $\xleftarrow{通过}$ 增加初始归并段长度

若共N个记录,内存工作区可容纳L个记录,则初始归并设数r=N/L

k路平衡归并；最多只能有k个投归并成一个

每一趟归并中,若有 $n$ 个归并段参与归并,则经过这一趟

处理得到「m/k7」个新的归并段

## Part 8 败者树

概念:败者树可视为一棵完全二叉树(多了一个头头), k个叶告点分别是当前参加比较的元素,非叶子告点用来记记忆左右子树中的“失败有”,让胜利者往上继续进行比较,一直到根待点、

败有树在多路平衡归并中的应用：

第一次构造败者树要对比关键字K十次

③→根结点记录冠军来自哪个归并役

![](images/p02_5a5feca833ecdc823b2fd81cc762b527d717733da45116f3afae71c7e46744fb.jpg)

有了双有树. 选出最小元素, 只带对比 $\Gamma \log_{2} k$ 7次

![](images/p02_615c14f613364eae13b13f51f2d7ae1a31b1d33334d191f95be8cd38f4ba514f.jpg)

![](images/p02_06bbae183c7368abd67d44d4acbe0cf2e620677a085e9b70f74c2e145e4c3d50.jpg)

![](images/p02_3bbeb411ebf259c1a0c56b8160f90ecc774c4bb782f520f8feae00f9a91defd7.jpg)

![](images/p02_97456e1aa154c90712ce99bb37028c9e95d7ff15d489a2a10658a3f1edbdc58b.jpg)

归并段

![](images/p02_c0accf6540549505d65f8de29fd478fff17678bb7aaa034b31cf86682cb44397.jpg)

归并段2

![](images/p02_a8e7bf1e771e73dc0c76df5ccd7922d7d10507b04372bd96eef98dc7d21dd104.jpg)

归并段

归并段4

归并段5

归并段6

![](images/p02_5063a7db6d13b831431acffd40a21c5738e93ce93f33e23d82c23e9d4eed2195.jpg)

归并段7

![](images/p02_1b5ee46eb1479e73d463555bb5d9d3015d8a43390d025560c8493e65349dfd33.jpg)

归并段8

![](images/p02_8976573b75c255fa98a9012c8f0da1fd2d8fee67bf7eaf9387caab8842743280.jpg)

## Part 9 置换一选择排序

设初始待排文件为FI，初始归并段输出文件为FO，内存工作区为WA，FO和WA的初始状态为空，WA可容纳 $w$ 个记录。置换-选择算法的步骤如下：

1）从FI输入w个记录到工作区WA。

2）从WA中选出其中关键字取最小值的记录，记为MINIMAX记录。

3）将MINIMAX记录输出到FO中去。

4）若FI不空，则从FI输入下一个记录到WA中。

5）从WA中所有关键字比MINIMAX记录的关键字大的记录中选出最小关键字记录，作为新的MINIMAX记录。

6）重复3）～5），直至在WA中选不出新的MINIMAX记录为止，由此得到一个初始归并段，输出一个归并段的结束标志到FO中去。

7）重复2）～6），直至WA为空。由此得到全部初始归并段。

Part 10 最佳归并树

归并过程中的磁盘工10次数=归并树的WPL\*2

要让磁盘1h0次数最少,就要使WPL最小

构造2路归并的最佳归并树：

$$
W P L = 6 \times 1 + 5 \times 2 + 2 \times 3 + 3 \times (1 + 2) = 3 4
$$

110次数 = 34×2 = 64次

哈夫曼树

![](images/p02_4c5e1c61f1bfcfdd7e19d4317398517d58542427fadc6e9b43b3dafa02ed92f9.jpg)

多路归并：

![](images/p02_e6f48b3367fde5c837026b7431ceb151dd794fe78d705e780a873482841d70a5.jpg)

![](images/p02_99ffe989f3996a06bf7aa9b5943bb105f5790a995e134cd80cf63e4a09d02ac9.jpg)

$$
W P L = 3 0 \times 1 + 2 \times (9 + 1 2 + 1 7 + 1 8 + 2 4) + 3 \times (2 + 3 + 6) = 2 2 3
$$

减少一个归并段：⑨ ⑫ ⑱ ③ ⑰ ⑦ ② ⑥ ㉑ 0

对于 $k$ 又归并, 若初始归并段数量无法构成严格的 $k$ 又归并树, 则要补充几个长度内 0 的“虚段”, 再进行 $k$ 又哈夫曼树的构造

![](images/p02_0e4327eadac9eb36be57195bd77c5bd3528c3f836cde2d3edd9fc2e7ba824a93.jpg)

若(初始归并段数量-1)% $(k-1)=0$ , 刚好构成严格 k 又树
若(初始归并段数量-1)% $(k-1)=u\neq0$ , 则要补充 $(k-1)-u$ 个虚段