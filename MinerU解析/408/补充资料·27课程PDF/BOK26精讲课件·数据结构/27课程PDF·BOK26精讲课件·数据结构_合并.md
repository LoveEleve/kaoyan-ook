

---

<!-- 分块 01: p1-23 -->

## bok25 基礎 班、考研数据結構

## 绪论

是什么？

做什么？

![](images/p01_15bcc9489f5e3935ebf32b130ae63ac6519397bb9afd064a14f646fba1933e2e.jpg)  
谜语人滚出数据结构

数据结构实例

<table><tr><td>肖8选择题</td><td>分数(总分50)</td><td>单选</td><td>多选</td></tr><tr><td>1</td><td>20</td><td>-8</td><td>-22</td></tr><tr><td>2</td><td>24</td><td>-10</td><td>-16</td></tr><tr><td>3</td><td>28</td><td>-8</td><td>-14</td></tr><tr><td>4</td><td>23</td><td>-9</td><td>-18</td></tr><tr><td>5</td><td>30</td><td>-8</td><td>-12</td></tr><tr><td>6</td><td>30</td><td>-8</td><td>-12</td></tr><tr><td>7</td><td>31</td><td>-7</td><td>-12</td></tr><tr><td>8</td><td>25</td><td>-7</td><td>-18</td></tr></table>

逻辑结构的重点就是描述数据元素之间的关系

![](images/p01_069d9aa727e342c4ba7767bc147dcaba150c340724449371d9be47249d76dee1.jpg)

## 逻辑结构

![](images/p01_2240495771296ebff08d7b3973a4c88dff2fc279265c9624c006c020f9b37a9e.jpg)

![](images/p01_7fb36b354d1929826182598898a4c0cd6f108ce99039ed09e7bbaef99f18774e.jpg)

线性结构
(一对一)

集合结构
(没关系)

逻辑结构不关心物理上如何存储数据

树结构
(一对多)

![](images/p01_345facee9d311de104798c5eff0fa18a2046412ca18fce5ab5e8f60fdfead015.jpg)

图结构
(多对多)

## 存储结构

顺序存储

链式存储

索引存储

散列存储

## 存储结构

顺序存储：把数据按逻辑顺序摆放在一片连续的存储空间

要存的数据

<table><tr><td>1</td><td>20</td><td>-8</td><td>-22</td></tr><tr><td>2</td><td>24</td><td>-10</td><td>-16</td></tr><tr><td>3</td><td>28</td><td>-8</td><td>-14</td></tr><tr><td>4</td><td>23</td><td>-9</td><td>-18</td></tr><tr><td>5</td><td>30</td><td>-8</td><td>-12</td></tr><tr><td>6</td><td>30</td><td>-8</td><td>-12</td></tr><tr><td>7</td><td>31</td><td>-7</td><td>-12</td></tr><tr><td>8</td><td>25</td><td>-7</td><td>-18</td></tr></table>

对应存放在第几个存储单元

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>9</td><td>10</td><td>11</td><td>12</td></tr><tr><td>13</td><td>14</td><td>15</td><td>16</td></tr><tr><td>17</td><td>18</td><td>19</td><td>20</td></tr><tr><td>21</td><td>22</td><td>23</td><td>24</td></tr><tr><td>25</td><td>26</td><td>27</td><td>28</td></tr><tr><td>29</td><td>30</td><td>31</td><td>32</td></tr></table>

## 顺序存储的缺陷

顺序存储：把数据按顺序摆摆好就是顺序存储

要存的数据

<table><tr><td>1</td><td>20</td><td>-8</td><td>-22</td><td>30</td></tr><tr><td>2</td><td>24</td><td>-10</td><td>-16</td><td>35</td></tr><tr><td>3</td><td>28</td><td>-8</td><td>-14</td><td>32</td></tr><tr><td>4</td><td>23</td><td>-9</td><td>-18</td><td>31</td></tr><tr><td>5</td><td>30</td><td>-8</td><td>-12</td><td>30</td></tr><tr><td>6</td><td>30</td><td>-8</td><td>-12</td><td>30</td></tr><tr><td>7</td><td>31</td><td>-7</td><td>-12</td><td>25</td></tr><tr><td>8</td><td>25</td><td>-7</td><td>-18</td><td>35</td></tr></table>

对应存放在第几个存储单元？

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>9</td><td>10</td><td>11</td><td>12</td></tr><tr><td>13</td><td>14</td><td>15</td><td>16</td></tr><tr><td>17</td><td>18</td><td>19</td><td>20</td></tr><tr><td>21</td><td>22</td><td>23</td><td>24</td></tr><tr><td>25</td><td>26</td><td>27</td><td>28</td></tr><tr><td>29</td><td>30</td><td>31</td><td>32</td></tr><tr><td>33</td><td>34</td><td>35</td><td>36</td></tr><tr><td>37</td><td>38</td><td>39</td><td>40</td></tr></table>

存储单元里数据的顺序调整是不是让你汗流浃背了？

## 解决方法：

1. 需要把5号包括5号以后所有的存储单元中存储的数据往后移动一个位置

2. 把30插入到5号单元

3. 按此顺序对所有第五列的数据重复

## 顺序存储的缺陷

顺序存储：把数据按顺序摆摆好就是顺序存储

要存的数据

<table><tr><td>1</td><td>20</td><td>-8</td><td>-22</td><td>30</td></tr><tr><td>2</td><td>24</td><td>-10</td><td>-16</td><td>35</td></tr><tr><td>3</td><td>28</td><td>-8</td><td>-14</td><td>32</td></tr><tr><td>4</td><td>23</td><td>-9</td><td>-18</td><td>31</td></tr><tr><td>5</td><td>30</td><td>-8</td><td>-12</td><td>30</td></tr><tr><td>6</td><td>30</td><td>-8</td><td>-12</td><td>30</td></tr><tr><td>7</td><td>31</td><td>-7</td><td>-12</td><td>25</td></tr><tr><td>8</td><td>25</td><td>-7</td><td>-18</td><td>35</td></tr></table>

对应存放在第几个存储单元？

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>9</td><td>10</td><td>11</td><td>12</td></tr><tr><td>13</td><td>14</td><td>15</td><td>16</td></tr><tr><td>17</td><td>18</td><td>19</td><td>20</td></tr><tr><td>21</td><td>22</td><td>23</td><td>24</td></tr><tr><td>25</td><td>26</td><td>27</td><td>28</td></tr><tr><td>29</td><td>30</td><td>31</td><td>32</td></tr><tr><td>33</td><td>34</td><td>35</td><td>36</td></tr><tr><td>37</td><td>38</td><td>39</td><td>40</td></tr></table>

解决方法（抽象化版）：

1. 确定插入位置

2.后移插入位置及以后的所有数据元素

3. 插入新元素

对于顺序存储，假如数据量庞大，那么增删操作的开销会非常恐怖。这就引出了顺序存储结构的缺点：无法避免的增删操作开销。

## 存储结构

## 链式存储：数据之间用“链条”串起来

要存的数据

<table><tr><td>1</td><td>20</td><td>-8</td><td>-22</td></tr><tr><td>2</td><td>24</td><td>-10</td><td>-16</td></tr><tr><td>3</td><td>28</td><td>-8</td><td>-14</td></tr><tr><td>4</td><td>23</td><td>-9</td><td>-18</td></tr><tr><td>5</td><td>30</td><td>-8</td><td>-12</td></tr><tr><td>6</td><td>30</td><td>-8</td><td>-12</td></tr><tr><td>7</td><td>31</td><td>-7</td><td>-12</td></tr><tr><td>8</td><td>25</td><td>-7</td><td>-18</td></tr></table>

可以达到的效果（存储单元序号可以任意）

## 存储结构 链式存储：数据之间用“链条”串起来

若要在-22后添加一新数据30  
![](images/p01_d35529eba4155a51fa69c7e84e102048da6d30212860d6e08d531bba13d04a1c.jpg)

## 存储结构 链式存储：数据之间用“链条”串起来

1. 调整新来数据(30)的箭头

2. 调整前一个位置(-22)的箭头

若要在-22后添加一新数据30  
![](images/p01_0ec2aaf89dbfecd7b42dea0ab6b2b826b3e47a652df91403ae71d6f05dec9809.jpg)

存储单元编号

顺序存储  
链式存储

<table><tr><td>1</td><td>20</td><td>-8</td><td>-22</td></tr><tr><td>1</td><td>2</td><td>3</td><td>4</td></tr></table>

278

数据

指针字段

<table><tr><td>data</td><td>next</td></tr></table>

数据域

指针域

<table><tr><td rowspan="4">数据</td><td colspan="2">指针字段(-1表示后面没有数据)-1</td></tr><tr><td>-22</td><td>据)-1</td></tr><tr><td>-8</td><td>26</td></tr><tr><td>20</td><td>63</td></tr></table>

## 存储结构

索引存储：建立附加“索引表”

<table><tr><td colspan="3">索引表</td></tr><tr><td>地址</td><td>关键字</td><td>地址</td></tr><tr><td>300</td><td>10</td><td>100</td></tr><tr><td>310</td><td>21</td><td>130</td></tr><tr><td>320</td><td>25</td><td>220</td></tr><tr><td>330</td><td>27</td><td>160</td></tr><tr><td>340</td><td>29</td><td>190</td></tr></table>

主数据表

<table><tr><td>地址</td><td>区号</td><td>城市名</td><td>说明</td></tr><tr><td>100</td><td>10</td><td>北京</td><td>首都</td></tr><tr><td>130</td><td>21</td><td>上海</td><td>直辖市</td></tr><tr><td>160</td><td>27</td><td>武汉</td><td>湖北省省会</td></tr><tr><td>190</td><td>29</td><td>西安</td><td>陕西省省会</td></tr><tr><td>220</td><td>25</td><td>南京</td><td>江苏省省会</td></tr></table>

## 存储结构

## 散列存储：根据关键字计算出地址

<table><tr><td>要存的数据</td><td rowspan="2">假设散列函数为:地址=数据%30</td><td>计算出的地址</td></tr><tr><td>20 24 28 23 30 32 31 25</td><td>20 24 28 23 0 2 1 25</td></tr></table>

## 存储结构 散列存储：根据关键字计算出地址

要存的数据

$$
\begin{array}{c c c c c c c c c} 2 0 & 2 4 & 2 8 & 2 3 & 3 0 & 3 2 & 3 1 & 2 5 \\ \uparrow \end{array}
$$

计算出的地址

<table><tr><td>20</td><td>24</td><td>28</td><td>23</td><td>0</td><td>2</td><td>1</td><td>25</td></tr></table>

<table><tr><td>0~4</td><td></td><td></td><td></td><td></td></tr><tr><td>5~9</td><td></td><td></td><td></td><td></td></tr><tr><td>10~14</td><td></td><td></td><td></td><td></td></tr><tr><td>15~19</td><td></td><td></td><td></td><td></td></tr><tr><td>20~24</td><td></td><td></td><td></td><td></td></tr><tr><td>25~29</td><td></td><td></td><td></td><td></td></tr><tr><td>30~34</td><td></td><td></td><td></td><td></td></tr></table>

存储单元0\~34

要存的数据

## 存储结构 散列存储：根据关键字计算出地址

## 计算出的地址

<table><tr><td>20</td><td>24</td><td>28</td><td>23</td><td>0</td><td>2</td><td>1</td><td>25</td></tr></table>

<table><tr><td>0~4</td><td>30</td><td>31</td><td>32</td><td></td><td></td></tr><tr><td>5~9</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>10~14</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>15~19</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>20~24</td><td>20</td><td></td><td></td><td>23</td><td>24</td></tr><tr><td>25~29</td><td>25</td><td></td><td></td><td>28</td><td></td></tr><tr><td>30~34</td><td></td><td></td><td></td><td></td><td></td></tr></table>

存储单元0\~34

## 算法效率

时间复杂度：算法中“基本语句”的执行次数

```javascript
for (i=0;i<n;i++) {
    a[i]=0;
}
```

算法效率
大O表示法 我去，O
T(n)=O(f(n))
O:T(n)的数量级

加法原则： $T(n)=T1(n)+T2(n)=O(f(n))+O(g(n))=O[\max\{f(n),g(n)\}]$ 乘法原则： $T(n)=T1(n)*T2(n)=O(f(n))*O(g(n))=O[f(n)*g(n)]$

## 算法效率

时间复杂度：算法中“基本语句”的执行次数

```javascript
for (i=0;i<2n;i++) {
    a[i]=0;
}
```

## 算法效率

时间复杂度：算法中“基本语句”的执行次数

```javascript
for (i=0;i<n;i++) {
    for(j=0;j<n,j++) {
    a[i][j]=0;
    }
}
```

## 时&空间复杂度

时间复杂度：算法中“基本语句”的执行次数

$T(n)=O[f(n)]$

空间复杂度：和时间复杂度的计算方法相同

# 时&空间复杂度

# 两个不同空间复杂度的小例子

```txt
A: for(int i=0;i<n;i++) { // 循环 n 次
p=(char*)malloc(10); // 申请 10 字节空间用于存放字符 p }
```

B: $p = (\text {char} ^ {*}) \text {malloc} (10)$ ; //申请10字节空间, 不循环, 没其他事了

## 小试牛刀

【2011】
x=2;
while(x<n/2)
x=2\*x;

## 该程序段的时间复杂度为?

答案: O ( $\log_{2}n$ )

答对了吗？

---

<!-- 分块 02: p24-41 -->

## bok25 基礎 班、考研数据結構

## 数据结构万用法则

了解逻辑结构 $\rightarrow$ 分析其存储结构 $\rightarrow$ 学习其基本操作

## 了解逻辑结构: 线性表是什么?

1. 线性表是一种逻辑结构

2. 表中元素的个数有限

3.表中数据元素类型相同

![](images/p02_9899585b4a6d48f036c7c286d4d80dbafeaf32b26e9d74190c1f3965436ba942.jpg)  
(连线奥迪罢了)

4.除第一个元素外，每个数据元素均只有一个前驱

5.除最后一个元素外，每个数据元素均只有一个后继

## 线性表的类型定义

数据对象 :D={ai|ai∈ElemSet,i=1,2,...,n,n≥0}

数据关系 : R = { <ai-1, ai> | ai-1, ai ∈ D, i=2, ..., n}
基本操作 :

InitList(&L)
操作结果 : 构造一个空的线性表L。

DestroyList(&L)
初始条件：线性表L已存在。
操作结果：销毁线性表L。

ClearList(&L)
初始条件：线性表L已存在。
操作结果：将L重置为空表。

ListEmpty(L)
初始条件：线性表L已存在。
操作结果：若L为空表，则返回true，否则返回false。

ListLength(L)
初始条件：线性表L已存在。
操作结果：返回L中数据元素的个数。

GetElem(L,i,&e)
初始条件：线性表L已存在，且1≤i≤ListLength(L)。
操作结果：用e返回L中第i个数据元素的值。

LocateElem(L,e)
初始条件：线性表L已存在。
操作结果：返回 L 中第 1 个值与 e 相同的元素在 L 中的位置。若这样的数据元素不存在，则返回值为 0。
PriorElem(L,cur\_e,&pre\_e)
初始条件：线性表L已存在。
操作结果：若cur\_e是L的数据元素，且不是第一个，则用pre\_e返回其前驱，否则操作失败，pre\_e无定义。

NextElem(L,cur\_e,&next\_e)
初始条件：线性表L已存在。
操作结果：若cur\_e是L的数据元素，且不是最后一个，则用next\_e返回其后继，否则操作失败，next\_e无定义。

ListInsert(&L,i,e)初始条件：线性表L已存在，且 $1 \leq i \leq$ ListLength(L)+1。操作结果：在L中第i个位置之前插入新的数据元素e，L的长度加1。

ListDelete(&L,i)
初始条件：线性表L已存在且非空，且1≤i≤ListLength(L)。
操作结果：删除L的第i个数据元素，L的长度减1。

TraverseList(L)初始条件：线性表L已存在。操作结果：对线性表L进行遍历，在遍历过程中对L的每个节点访问一次。-ADT List

线性表的类型定义（考试版）

## 不这么写！

该这么写!

Status InitList(SqList &L)

{// 构造一个空的顺序表 L

L.elem=new ElemType[MAXSIZE]

if(!L.elem) exit(OVERFLOW);

L. length=0; //空表长度为0

return OK;

InitList(&L)

![](images/p02_64128d92c6de487ae62703f9b81fc2b36f44b2825a070e3244dcb5e60fdb3d67.jpg)

正式开始之前，请不要混淆

线性表 → 逻辑结构

顺序表 → 线性表的顺序存储

## 顺序存储下的线性表

<table><tr><td>存储地址</td><td>内存状态</td><td>位序</td></tr><tr><td>b</td><td>A1</td><td>1</td></tr><tr><td>b+s</td><td>A2</td><td>2</td></tr><tr><td>...</td><td>...</td><td>...</td></tr><tr><td>b+(i-1)s</td><td>Ai</td><td>i</td></tr><tr><td>...</td><td>...</td><td>...</td></tr><tr><td>b+(n-1)s</td><td>An</td><td>n</td></tr><tr><td>b+ns</td><td>空</td><td rowspan="3">空</td></tr><tr><td>...</td><td>...</td></tr><tr><td>b+(maxlen-1)s</td><td>空</td></tr></table>

<table><tr><td>//----顺序表的存储结构----typedef struct{ElemType *elem; //存储空间的基地址int length; //当前长度}Sqlist; // 顺序表的结构类型为 SqList</td></tr></table>

## 随机存取

<table><tr><td>存储地址</td><td>内存状态</td><td>位序</td></tr><tr><td>b</td><td>A1</td><td>1</td></tr><tr><td>b+s</td><td>A2</td><td>2</td></tr><tr><td>...</td><td>...</td><td>...</td></tr><tr><td>b+(i-1)s</td><td>Ai</td><td>i</td></tr><tr><td>...</td><td>...</td><td>...</td></tr><tr><td>b+(n-1)s</td><td>An</td><td>n</td></tr><tr><td>b+ns</td><td>空</td><td rowspan="3">空</td></tr><tr><td>...</td><td>...</td></tr><tr><td>b+(maxlen-1)s</td><td>空</td></tr></table>

<table><tr><td>数组</td><td>A[0]</td><td>A[1]</td><td>A[2]</td><td>A[3]</td><td>A[4]</td></tr><tr><td>位序</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr></table>

## 结构体

struct Fruit{
    ElemType Apple;
    ElemType Banana;
    ElemType Strawberry;
}

typedef struct Fruit{
    ElemType Apple;
    ElemType Banana;
    ElemType Orange;
} Fru;

申请果篮a和b

Fruit a;
Fruit b;

Fru a;  
Fru b;

## 结构体

![](images/p02_3c1cdb36364da1c78c0d4209ba1f0c5a3de8328cf16f93b0be9d56cd6ce4e5c9.jpg)

struct Fruit{
    ElemType Apple;
    ElemType Banana;
    ElemType Strawberry;
}

typedef struct Fruit{
    ElemType Apple;
    ElemType Banana;
    ElemType Orange;
} Fru;

申请果篮a和b

Fruit a;
Fruit b;

Fru a;  
Fru b;

<table><tr><td>//----顺序表的存储结构--------typedef struct{ElemType *elem; //存储空间的基地址int length; //当前长度}Sqlist; // 顺序表的结构类型为 SqList</td></tr></table>

<table><tr><td>存储地址</td><td>内存状态</td><td>位序</td></tr><tr><td>b</td><td>A1</td><td>1</td></tr><tr><td>b+s</td><td>A2</td><td>2</td></tr><tr><td>...</td><td>...</td><td>...</td></tr><tr><td>b+(i-1)s</td><td>Ai</td><td>i</td></tr><tr><td>...</td><td>...</td><td>...</td></tr><tr><td>b+(n-1)s</td><td>An</td><td>n</td></tr><tr><td>b+ns</td><td>空</td><td rowspan="3">空</td></tr><tr><td>...</td><td>...</td></tr><tr><td>b+(maxlen-1)s</td><td>空</td></tr></table>

## 三句话，让顺序表主动告诉我其长度

```javascript
InitList(&L);
int a=L.length;
return a;
```

## 基本操作合集（创建）

```txt
Status InitList(SqList &L)
{
    //构造一个空的顺序表 L
    L.elem=(Elemtype*)malloc(sizeof(Elemtype)*InitSize); //为顺序表分配一个大小为Initsize的数组空间
    if(!L.elem) exit(OVERFLOW); //存储分配失败退出
    L.length=0; //空表长度为0
    return OK;
}
```

新创建节点L.elem

## 基本操作具体实现（取值）

```javascript
Status GetElem(SqList L, int i, ElemType &e) {
if(i<1 || i>L.length) return error; // 判断i的值是否合理，不合理error
e=L.elem[i-1] // elem[i-1] 单元存储第i个数据元素
return ok;
```

![](images/p02_4cf5e6602c1a19f693ce5ff0d65948ec98d0b376516854af160bbc6d4331f538.jpg)

## 基本操作具体实现（按值查找）

```javascript
int LocateElem(SqList L, ElemType e)
{//在顺序表 L 中查找值为 e 的数据元素，返回其序号
for(i=0;i<L.length;i++)
    if(L.elem[i]==e){
    return i+1;//查找成功，返回序号i+1
}
return 0;//查找失败，返回0
}
```

<table><tr><td>L[0]</td><td>L[1]</td><td>L[2]</td><td>L[3]</td><td>L[4]</td><td>L[5]</td><td>L[6]</td></tr></table>

## 基本操作具体实现（插入）

```javascript
Status ListInsert(SqList &L, int i, ElemType e) {
    if((i<1) || (i>L.length+1)) { // 如果i的值不合法，返回error
    return error}
    if(L.length==MAXSIZE) return error; // 如果存储空间满，返回error
    for(j=L.length-1; j>=i-1; j--) {
    L.elem[j+1]=L.elem[j]; } // 插入位置之后的元素后移
    L.elem[i-1]=e; // 新元素e放入第i个位置
    ++L.length;
    return ok;
}
```

## 基本操作具体实现（删除）

```javascript
Status ListDelete(SqList &L, int i)
{//在顺序表L中删除第i个元素i值的合法范围是1≤i≤L.length
if((i<1) || (i>L.length)) return ERROR; //i值不合法
for(j=i;j<=L.length-1;j++){
L.elem[j-1]=L.elem[j]; // 被删除元素之后的元素前移
}
--L.length;    //表长减1
return OK;
}
```

---

<!-- 分块 03: p42-70 -->

## bok25 基礎 班、考研数据結構

## 链表是什么？ (单链表为例)

头节点

![](images/p03_76c02de4dd20f7735690dc53c5c4230d11daa41ba2588e7ca1c968e1e21dd313.jpg)

<table><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

在内存中的分布离散分布

## 链表是什么？（单链表为例）

![](images/p03_1a58ced1698c270abc139aa286b25b4714bf28f280a43490f4f82d35e4be0427.jpg)  
数据域

![](images/p03_e426795989ac73d26c57d8612cb693d98a42c5f0afa062a926662b9cf2863a08.jpg)  
指针域

## 链表是什么？（单链表为例）

<table><tr><td colspan="2">代码呈现</td></tr><tr><td colspan="2">//----单链表的存储结构--------</td></tr><tr><td colspan="2">typedef struct LNode</td></tr><tr><td colspan="2">{</td></tr><tr><td>ElemType data;</td><td>//节点的数据域(☐)</td></tr><tr><td>struct LNode *next;</td><td>//节点的指针域(指向下一数据)</td></tr><tr><td>}LNode,*LinkList;</td><td></td></tr></table>

## 链表是什么？两种名称的区别

![](images/p03_9736463e95ade6dfb189bbe311fbf1245ba067e71155f402e4268b92e7b23a7f.jpg)

若定义LinkList p和LNode \*p

链表是什么？两种名称的区别

LinkList L中，L是单链表头节点的指针变量，L是一个指针

LNode \*p中，p是指向单链表中某个节点的指针变量，p是一个指针。

## 链表是什么？（单链表为例）

<table><tr><td colspan="2">代码呈现</td></tr><tr><td colspan="2">//----单链表的存储结构--------</td></tr><tr><td colspan="2">typedef struct LNode</td></tr><tr><td colspan="2">{</td></tr><tr><td>ElemType data;</td><td>//节点的数据域(☐)</td></tr><tr><td>struct LNode *next;</td><td>//节点的指针域(指向下一数据)</td></tr><tr><td>}LNode,*LinkList;</td><td></td></tr></table>

![](images/p03_7ed5c76684fefc10d972c7c4e615c34842f26db6d4d9626330ffb80f5d42aa54.jpg)

## 头结点的作用

头节点

→→→→→→→→→→→→→→→→
↓→→→→→→→→→→→→→→→
NULL

头指针

## 头结点的作用

## 一个链表无论有没有头结点，都一定有头指针！

如果增设头节点，那么头指针一定指向头节点；如果不增设头节点，那么头指针一定指向首元节点

![](images/p03_77cc39f8096377d1463c91b2977dde5fb304dc21fee6a30e123ff7f1cf21b831.jpg)  
头节点  
首元结点

![](images/p03_a77a74b8f8d22defd489142601008641fd06659f51aadc0e6b03152feb872115.jpg)  
首元结点  
有头节点的情况  
无头节点的情况

## 头结点的作用

头结点

![](images/p03_0b3a130de7e97248f8b1e97ea5b33f22db7919d973c01ed212889c0314b6cfa7.jpg)

1. 便于首元结点的处理

2.便于空表和非空表的统一处理

## 基本操作的实现

单链表的初始化

```c
Status InitList(LinkList &L)
{//构造一个空的单链表L
L=new LNode; //生成新节点作为头结点，用头指针L指向头结点
L->next=NULL; //头结点的指针域置空
return OK;
}
```

## 基本操作的实现

## 单链表按位取值

```c
Status GetElem(LinkList L, int i, ElemType &e)
{// 在带头节点的单链表 L 中根据序号 i 获取元素的值，用 e 返回 L 中第 i 个数据元素的值
p=L->next; // 初始化，p 指向首元节点，计数器 j 初值赋为 1
j=1;
while(p&&j<i){ // 顺链域向后查找，直到 p 为空或 p 指向第 i 个元素
p=p->next;    // p 指向下一个节点
++j;    // 计数器 j 相应加 1
}
if(!p || j>i) return ERROR; // i 值不合法 i > n 或 i <= 0
e=p->data;    // 取第 i 个节点的数据域
return OK;
}
```

## 区别?

## L.elem

## L->next

(\*a).b等价于a→b

LNode

\*LinkList

申请链表结构体节点

LNode \*p

![](images/p03_fa7eec29207a53afd870dda049766d9a6c4f7dd8f19b5c028f45d473eda8a3bd.jpg)

LinkList p

若定义LinkList p和LNode \*p

p:指向某节点的指针变量表示该节点的地址

\*p:对应的结点变量表示该节点的名称

## (\*a).b等价于a→b

申请链表结构体节点

![](images/p03_722c05d12d960ba8b49941b6303fd479b7f3e99c15e775edaf33741582788959.jpg)

p:指向某节点的指针变量表示该节点的地址

\*p:对应的结点变量表示该节点的名称

## L.elem

申请时使用SqList L
(声明了一个SqList类型的结构体L)
(L是一个结构体变量)

用■来引用SqlList结构体中定义的域

## L->next

![](images/p03_ab2fe5abc09e86bffbb01139c2c46c61dd32ba22303ccbb5957ab1d7556abf8c.jpg)

申请时使用LinkList L
(声明了一个指向LinkList结构体的指针L)
(L为指针)
用->来引用LinkList结构体中定义的域

总结来说，如果要使用■，只需要声明一个结构体

如果要使用 $\rightarrow$ ，需要声明一个结构体指针

## 基本操作的实现

单链表的按值查找

```c
LNode *LocateElem(LinkList L, ElemType e)
{//在带头结点的单链表L中查找值为e的元素
p=L->next;    //初始化，p指向首元结点
while(p && p->data!=e)    //顺链域向后查找，直到p为空或者p所指节点的数据域=e
p=p->next;    //p指向下一个节点
return p;    //查找成功返回值为e的节点地址p，查找失败p为NULL
}
```

## 基本操作的实现

## 单链表的插入

```c
Status ListInsert(LinkList &L, int i, ElemType e)
{//在带头节点的单链表 L 中第 i 个位置插入值为 e 的新节点
p=L; j=0;
while(p && (j<i-1))
{p=p->next; ++j;} //查找第i-1个节点，p指向该节点
if(!p || j>i-1) return error; //i>n+1或者i<1
s=new LNode; //生成新节点*s
s->data=e; //将新节点*s的数据域置为e
s->next=p->next; //将节点*s的指针域指向节点ai
p->next=s; //将节点*p的指针域指向节点*s
return ok;
}
```

## 基本操作的实现

## 单链表的删除

```c
Status ListDelete(LinkList &L, int i)
{//在带头节点的单链表 L 中，删除第 i 个元素
p=L; j=0;
while((p->next) && (j<i-1) //查找第i-1个节点，p指向该节点
{p=p->next; ++j;}
if(!(p->next) || (j>i-1)) return error; //当i>n或i<1时，删除位置不合理
q=p->next; //临时保存被删除节点的地址以备释放
p->next=q->next; //改变删除节点前驱节点的指针域
delete q; //释放删除节点的空间
return ok;
}
```

# 插入/删除第i个节点，时间复杂度是多少？

答案: O (n)

插入/删除第i个节点，时间复杂度是多少？

答案: O (n)

链表想找到第i个位置，只能通过遍历来实现

![](images/p03_363b41fdc574f21b4ca95eec26d455524e03638e52f35915c549fe915b228b4e.jpg)

遍历寻找前驱产生了复杂度

## 创建单链表

前插法

后插法

## 前插法

```c
代码实现
void CreateList_H(LinkList &L, int n)
{//逆位序输入n个元素的值，建立带表头节点的单链表L
L=new LNode;
L->next=NULL; //建立一个带头结点的单链表
for(i=0;i<n;++i){
p=new LNode; //生成新节点*p
cin>>p->data; //输入元素值交给新节点*p的数据域
p->next=L->next; //将新节点*p插入到头结点之后
L->next=p;
}
}
```

## 尾插法

```txt
代码实现
void CreateList_R(LinkList &L, int n)
{//正位序输入n个元素的值，建立带表头节点的单链表L
L=new LNode;
L->next=NULL;    //建立一个带头结点的单链表
r=L;    //尾指针r指向头结点
for(i=0;i<n;++i){
    p=new LNode;    //生成新节点
    cin>>p->data;    //输入元素值赋给新节点*p的数据域
    p->next=NULL;r->next=p;    //将新节点*p插入尾节点*r之后
    r=p;    //r指向新的尾节点*p
}
}
```

## 循环链表

![](images/p03_90b42803e1bb3851254fe263e8503484625202a151eb7f3cffe48385cdefbdb7.jpg)  
(非空情况)

![](images/p03_f2e7b3a3b4a3f82b8e07037b1288642d461c49655dadfb3594d332281a2cd477.jpg)  
(空表情况)

优点：1. 任何节点都可以作为头结点

2. 可以用于实现队列。这一点408真题是作为应用题考查过的，但难度对于目前阶段的大家来说会比较高，我们先let it go。

## 双向链表

头结点

![](images/p03_e2b997cb1cb7f93f0491b08d27f0f0be48f336e22e9a64e96758edd0d7ed809c.jpg)

解决了单链表的痛点：插入/删除操作因为遍历寻找前驱而造成的时间复杂度

<table><tr><td colspan="2">//----双向链表的存储结构----</td></tr><tr><td colspan="2">typedef struct DuLNode{</td></tr><tr><td>ElemType data;</td><td>//数据域</td></tr><tr><td>struct DuLNode *prior;</td><td>//指向直接前驱</td></tr><tr><td>struct DuLNode *next;</td><td>//指向直接后继</td></tr><tr><td>}DuLNode,*DuLinkList;</td><td></td></tr></table>

## 双向链表

## 存储结构的代码表示

## 双向链表

## 插入操作

```c
Status ListInsert_DuL(DuLinkList &L, int i, ElemType e)
{// 在带头节点的双向链表 L 中第 i 个位置之前插入元素 e
if(!(p=GetElem_DuL(L,i))) //在L中确定第i个元素的位置指针p
return ERROR; //p为NULL时，第i个元素不存在
s=new DuLNode; //生成新节点*s
s->data=e; //将节点*s数据域置为e
s->prior=p->prior; p->prior->next=s; s->next=p; //将节点*s插入L中
p->prior=s;
return OK;
}
```

## 双向链表

## 删除操作

```c
Status ListDelete_DuL(DuLinkList &L, int i)
{// 删除带头节点的双向链表 L 中的第 i 个元素
if(!(p=GetElem_DuL(L,i))) //在L中确定第i个元素的位置指针p
return ERROR;    //p为NULL时，第i个元素不存在
p->prior->next=p->next;    //修改被删节点的前驱节点的后继指针
p->next->prior=p->prior;    //修改被删节点的后继节点的前驱指针
delete p;    //释放被删节点的空间
return OK;
}
```

```c
struct person {
    char name;
    char age;
    char sex;
};

int main() {
    struct person p;
    struct person *q;

    q = (struct person *)malloc(sizeof(struct person));

    p.name = 1;
    p.age = 2;
    p.sex = 4;

    q->name = 1;
    q->age = 2;
    q->sex = 3;

    printf("p = %06x\n", p);
    printf("*q = %06x\n", *q);
    printf("q = %06x", q);
    free(q);

    return 0;
}
```

## 关于\*p

---

<!-- 分块 04: p71-104 -->

## bok25 基礎 班、考研数据結構

## 栈是什么？

只能在一端（表尾）进行插入和删除的线性表

栈顶

栈底

![](images/p04_7086a32a4badb002fdbc0d0a62c327c788e914115ffede8045d38728fbcb7188.jpg)  
栈 (Stack)

只能在一端（表尾）进行插入和删除的线性表

<table><tr><td>a</td><td>b</td><td>c</td><td>d</td></tr></table>

假设一种操作序列：进出进进进出出出

![](images/p04_e5e688d40dc07ae8ea279a9b6689ef0aa4d51b14935ff8e2e9e9393d7e975af4.jpg)  
栈 (Stack)

## 只能在一端（表尾）进行插入和删除的线性表

<table><tr><td>a</td><td>d</td><td>c</td><td>b</td></tr></table>

假设一种操作序列：进出进进进出出出

push(a) //a入栈
pop //a出栈
push(b) //b入栈
push(c) //c入栈
push(d) //d入栈
pop //d出栈
pop //c出栈
pop //b出栈

![](images/p04_0779d3775a8e4d1ca615ebf3bd966fb354c70451ebdccd6828694be4c804e248.jpg)  
栈 (Stack)

只能在一端（表尾）进行插入和删除的线性表

<table><tr><td>a</td><td>d</td><td>c</td><td>b</td></tr></table>

最终得到的序列

对于同一个入栈序列，如果我们规定的操作序列不同，那么出栈序列也会不同。所以，在没有限定操作序列的前提下，入栈序列和出栈序列会呈现一对多的关系

## 基本操作

数据对象 :D={ai|ai∈ElemSet,i=1,2,...,n,n≥0}

数据关系 :R={ < ai-1,ai > |ai-1,ai ∈ D,i=2,...,n} 约定 an 端为栈顶，a1 端为栈底。

基本操作：
InitStack(&S)
操作结果：构造一个空栈S。

DestroyStack(&S)初始条件：栈S已存在。操作结果：栈S被销毁。

ClearStack(&S)初始条件：栈S已存在。操作结果：将S清为空栈。

StackEmpty(S)  
初始条件：栈S已存在。  
操作结果：若栈S为空栈，则返回true，否则返回false。

StackLength(S)初始条件：栈S已存在。操作结果：返回S的元素个数，即栈的长度。

GetTop(S)初始条件：栈S已存在且非空。操作结果：返回S的栈顶元素，不修改栈顶指针。

Push(&S, e)
初始条件：栈S已存在。
操作结果：插入元素e为新的栈顶元素。

Pop(&S, &e)
初始条件：栈S已存在且非空。
操作结果：删除S的栈顶元素，并用e返回其值。

StackTraverse(S)初始条件：栈S已存在且非空。操作结果：从栈底到栈顶依次对S的每个数据元素进行访问。}ADT Stack

## 顺序栈

```c
//----顺序栈的存储结构----
#define MAXSIZE 100 //顺序栈存储空间的初始分配量
typedef struct 
{
    SElemType *base; //栈底指针
    SElemType *top; //栈顶指针
    int stacksize; //栈可用的最大容量
} SqStack ;
```

最大可用容量：100

![](images/p04_04b37e68fea980f230bcdfc6671edadfb0277eb366150071c58ed20cb74afd8f.jpg)  
顺序栈

## 顺序栈

![](images/p04_7dd2639a1af0fd5dd0b9373b08485d0d748139ee6cb6cb6cda247b5a56f74cff.jpg)  
对应存储该顺序栈的数组情况

最大可用容量：100

![](images/p04_d500fe223525094b54d63ec3e036182528f31a19b99dfa9512406889ef373aeb.jpg)  
顺序栈

## 顺序栈

## 初始化操作

```txt
Status InitStack(SqStack &S)
{// 构造一个空栈 S
S.base=new SElemType[MAXSIZE]; //为顺序栈动态分配一个最大容量为MAXSIZE的数组空间
if(!S.base) exit(OVERFLOW); //存储分配失败
S.top=S.base; //top初始为base，空栈
S.stacksize=MAXSIZE; //stacksize置为栈的最大容量MAXSIZE
return OK;
}
```

```txt
顺序栈
入栈操作
Status Push(SqStack &S, SElemType e)
{// 插入元素 e 为新的栈顶元素
if(S.top-S.base==S.stacksize) return ERROR ; // 栈满
*S.top++=e;    //将元素e压入栈顶，栈顶指针加1
return OK ;
}
```

## 顺序栈

出栈

```txt
Status Pop(SqStack &S, SElemType &e)
{ 删除 S 的栈顶元素，用 e 返回其值
    if(S.top==S.base) return ERROR; //栈空
    e=*--S.top; //栈顶指针减1，将栈顶元素赋给e
    return OK;
}
```

## 顺序栈

取栈顶元素

```txt
SElemType GetTop(SqStack S)
{// 返回 S 的栈顶元素，不修改栈顶指针
if(S.top!=S.base) //栈非空
return *(S.top-1); //返回栈顶元素的值，栈顶指针不变
}
```

栈S $_{1}$ 的栈底

## 共享栈

栈S $_{1}$ 的栈顶top1

栈S₂的栈顶top2

![](images/p04_fa905d6abe5431e32a35204e95bc0eebf262340146a921e4a5d57deab41f7c82.jpg)

栈顶指针指向栈顶元素
top=-1时栈空
top2-top1=1时共享栈满
S1入栈时，\*++top1=e;
S2入栈时，\*−top2=e;

## 链栈

## 存储结构

## 链栈

存储结构

typedef struct StackNode {
    ElemType data; // 数据部分
    struct StackNode \*next; // 指针部分
}StackNode,\*LinkStack;

![](images/p04_1c6945f13b4754c48a2b12d65f87f2029b13e22cd025a16f2adaeeb4837e4d1c.jpg)  
链栈

链栈

初始化

```c
Status InitStack(LinkStack &S) {
//构造一个空栈 S，栈顶指针置空
S=NULL;
return OK;
}
```

```txt
链栈
入栈
Status Push(LinkStack &S, SElemType e)
{// 在栈顶插入元素 e
p=new StackNode; //生成新节点
p->data=e;    //将新节点数据域置为e
p->next=S;    //将新节点插入栈顶
S=p;    //修改栈顶指针为p
return OK;
}
```

## 链栈

出栈

```txt
Status Pop(LinkStack &S, SElemType &e) {
    // 删除 S 的栈顶元素，用 e 返回其值
    if (S==NULL) return ERROR;    // 栈空
    e=S->data;    // 将栈顶元素赋给e
    p=S;    // 用p临时保存栈顶元素空间，以备释放
    S=S->next;    // 修改栈顶指针
    delete p;    // 释放原栈顶元素的空间
    return OK;
}
```

## 链栈出栈步骤演示

Status Pop(LinkStack &S, SElemType &e) {

// 删除 S 的栈顶元素，用 e 返回其值

if(S==NULL) return ERROR;

//栈空

e=S->data;

//将栈顶元素赋给e

//用p临时保存栈顶元素空间，以备释放

S=S->next;

//修改栈顶指针

delete p;

return OK;

//释放原栈顶元素的空间

1. 判断栈是否为空，若空则返回ERROR

2.将栈顶元素赋给e

e= data

3. 临时保存栈顶元素的空间，以备释放

4. 修改栈顶指针，指向新的栈顶元素

5.释放原栈顶元素的空间。

栈顶指针S

NULL

## 链栈

取栈顶元素

```txt
SElemType GetTop(LinkStack S)
{// 返回 S 的栈顶元素，不修改栈顶指针
if(S!=NULL) //栈非空
return S->data; //返回栈顶元素的值，栈顶指针不变
}
```

## 栈的应用

1.括号匹配

2. 表达式求值

3. 数制转换

4. 递归

## 栈的应用 1. 括号匹配

括号匹配需要解决的问题：1. 左括号必须用相同类型的右括号闭合

2. 左括号必须以正确的顺序闭合

3. 每个右括号都有一个对应的相同类型的左括号

解决思路：每次出现了一类左括号后，计算机都等待和它相同类型的右括号出现。但是在这个过程中会出现不同类型的括号，所以下一次如果出现新类型的括号，我们会把它视为更高优先级的括号，计算机转变为等待和新类型相同的右括号出现。如果出现了所等待的和左括号类型相同的右括号，则两两消除

## 栈的应用2.表达式求值

两个数字中间夹着运算符

中缀表达式: $(3 + 4) \times 5 - 6$

需要学习的内容: 1. 逆波兰表达式求值（后缀表达式）

2.前缀表达式求值

3. 中缀表达式转逆波兰式（后缀表达式）

栈的应用 2. 表达式求值 2-1. 逆波兰表达式求值（后缀表达式）

(中缀表达式) $5 + 8 \longrightarrow 58+$ (后缀表达式)

逆波兰表达式求值过程：1.遇到操作数即压栈

2.遇到操作符，即将栈顶的两个元素取出进行计算，并将结果压栈

## 栈的应用 2. 表达式求值 2-1. 逆波兰表达式求值（后缀表达式）

逆波兰表达式求值过程:

1.遇到操作数即压栈

2.遇到操作符，即将栈顶的两个元素取出进行计算，并将结果压栈中缀表达式: (3+4) × 5 - 6

逆波兰表达式（后缀表达式）：34+5×6-

栈的应用2.表达式求值2-2.前缀表达式求值

给出中缀表达式: $[(1 + 2) \times 3] + [(4 / (6 - 2)) \times 5]$

试试转前缀表达式!

前缀表达式: +x+123x/4-625

## 栈的应用2.表达式求值2-2.前缀表达式求值

前缀表达式求值的过程：

前缀表达式:

+x+123x/4-625

1. 遇到操作数即压栈

2. 遇到操作符，即将栈顶的两个元素取出进行计算，并将结果压栈

但此时的扫描顺序会变成从后往前

## 栈的应用2. 表达式求值 2-3. 中缀表达式转逆波兰式（后缀表达式）

1. 建立一个空栈

2. 开始扫描表达式

给出中缀表达式((1+2)×3)+(4/(6-2))×5)
求后缀表达式

如果遇到操作数，直接输出，不做栈操作

如果遇到运算符:

依次弹出栈中优先级大于等于当前运算符的所有

运算符并输出，碰到左括号“（”或栈空停止。

当前运算符入栈

如果遇到界限符：

遇到左括号“（”，入栈

遇到右括号“）”，依次弹出栈中运算符并输出，

直到左扩号”（“弹出为止

按上述方法处理完所有字符后，将栈中剩余运算符依次弹出并加入后缀表达式

## 栈的应用3.数制转换

目的：对于输入的任意一个非负x进制整数，打印与其等值的y进制数

方法: 1. 对于一个十进制数N需要转换为d进制数,计算N%d, 将结果压栈

2. 计算 $N = N / d$ , 重复上一步骤, 直至 $N$ 为 0

3.元素依次出栈，即为等值的数制转换结果

## 栈的应用3.数制转换

目的：对于输入的任意一个非负x进制整数，打印与其等值的y进制数

方法: 1. 对于一个十进制数N需要转换为d进制数,计算N%d, 将结果压栈

2. 计算 $N = N / d$ ，重复上一步骤，直至 $N$ 为0

3.元素依次出栈，即为等值的数制转换结果

## 将十进制数1348转八进制数

$$
\begin{array}{c c c} 8 & 1 3 4 8 \\ 8 & 1 6 8 & 4 \\ 8 & 2 1 & 0 \\ 8 & 2 & 5 \\ & 0 & 2 \end{array}
$$

## 八进制结果:

计算用栈

## 栈的应用3.数制转换

目的：对于输入的任意一个非负x进制整数，打印与其等值的y进制数

方法: 1. 对于一个十进制数N需要转换为d进制数,计算N%d, 将结果压栈

2. 计算 $N = N / d$ ，重复上一步骤，直至 $N$ 为0

3.元素依次出栈，即为等值的数制转换结果

## 将十进制数1348转八进制数

$$
\begin{array}{r l} & 8 \boxed {1 3 4 8} \\ & 8 \boxed {1 6 8} \\ & 8 \boxed {2 1} \\ & 8 \boxed {2} \\ & 0 \end{array} \quad \text {   这么读也可以   } \uparrow
$$

八进制结果:2504

![](images/p04_844e1f10b6e08741063644840e8d3345fec682c1960b6dc1141cdc64f6f65f64.jpg)

## 栈的应用3.递归中的应用

详细检查箱子里每件东西

如果只有箱子

如果是秘籍，结束

## 栈的应用3.递归中的应用

```c
int fact(x){
    if(x == 1)
    return 1;
    else return x * fact(x-1);
}
```

## 卡特兰数

有n个元素入栈，那么有多少种不同的出栈方式？

答案: 卡特兰数

$$
\frac {1}{n + 1} \mathsf {C} _ {2 n} ^ {n}
$$

其中 $C_{2n}^{n}=\frac{A_{2n}^{n}}{(n!)}$

例如， $C_6^3 = \frac{6^*5^*4}{3^*2^*1}$

$$
C _ {8} ^ {4} = \frac {8 ^ {*} 7 ^ {*} 6 ^ {*} 5}{4 ^ {*} 3 ^ {*} 2 ^ {*} 1}
$$

---

<!-- 分块 05: p105-130 -->

## bok25 基礎 班、考研数据結構

## 队列是什么？先进先出的线性表

假设一组指令：入队，出队，入队，入队，入队，出队，出队，出队

![](images/p05_6bef1a7fa60a88c2c4e6c10b06a3b71bf9f70727716ca3144908b8ae17b74823.jpg)

数据b

假设队尾指针指向队尾元素下一位置

## 队列是什么？先进先出的线性表

假设一组指令：入队，出队，入队，入队，入队，出队，出队，出队

最终得到的数据序列

<table><tr><td>数据a</td><td>数据b</td><td>数据c</td><td>数据d</td></tr></table>

对于同一个入队序列，如果我们规定的操作序列不同，那么出队序列也会不同。所以，在没有限定操作序列的前提下，入队序列和出队序列会呈现一对多的关系

## 队列的类型定义

ADT Queue {

数据对象 :D={ai|ai∈ElemSet,i=1,2,...,n,n≥0}

数据关系 :R={{ai-1,ai>|ai-1,ai∈D,i=2,...,n} 约定其中 a1 端为队头，an 端为队尾。

基本操作：
InitQueue( & Q)
操作结果：构造一个空队列Q。

DestroyQueue( & Q)
初始条件 : 队列Q已存在。
操作结果 : 队列Q被销毁，不再存在。

ClearQueue( & Q)
初始条件：队列Q已存在。
操作结果：将Q清为空队列。

QueueEmpty(Q)
初始条件：队列Q已存在。
操作结果：若Q为空队列，则返回true，否则返回false。

QueueLength(Q)初始条件：队列Q已存在。操作结果：返回Q的元素个数，即队列的长度。

GetHead(Q)初始条件：Q为非空队列。操作结果：返回Q的队头元素。

EnQueue( & Q, e)
初始条件：队列Q已存在。
操作结果：插入元素e为Q的新的队尾元素。

DeQueue( & Q, & e)
初始条件 :Q为非空队列。
操作结果 :删除Q的队头元素，并用e返回其值。

QueueTraverse(Q)初始条件：Q已存在且非空。操作结果：从队头到队尾，依次对Q的每个数据元素进行访问。ADT Queue

## 队列的顺序存储

## 队尾指针的设置

队头指针

Q.front

↓

数据a

数据b

数据c

↑

Q.rear 队尾指针

## 队尾指针的设置

队头指针

Q.front

数据a

数据b

数据c

Q.rear 队尾指针

## 队列的缺陷

依次操作:入队，入队，入队，入队，出队，出队

Q.front Q.rear

![](images/p05_683664ef0977f533276fabd5677d084bb42fbc4690e72e9350b74b98d4136113.jpg)

## 队列的缺陷

依次操作:入队, 入队, 入队, 入队, 出队, 出队

![](images/p05_a39d386d39333c3eeb896af11e16a039efa74891f33a961f0ddd751f79fb9456.jpg)  
思考：队列空吗？还能有元素入队吗？

数组中仍存在可存放元素的空位置却无法入队的现象，称为假溢出

## 队列的缺陷

解决方法：循环队列

![](images/p05_f8a9b2ee58bed87f05192023a1ed16cb7d2d7d8431a61a46181b4f4535b5cf6c.jpg)

<table><tr><td>data</td><td>data</td><td>data</td><td>data</td><td>data</td></tr></table>

队列的缺陷解决方法：循环队列“循环”的实现（模的运算）

![](images/p05_22418631dfbdc11f767b34c8b417eba831d777b5e8e5fab53bf9b6abb6a9efee.jpg)  
钟表：最常见的模运算

<table><tr><td colspan="11"></td><td>0或</td></tr><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td></tr></table>

如：18点， $18\% 12 = 6$ 如：20点， $20\% 12 = 8$

## 队列的缺陷解决方法：循环队列 解决假溢出实践

假设MAXQSIZE=5

![](images/p05_7626f05c2c424f7bbddb967dc5a9ee230f0e9489d891dd6ac9659e86731401df.jpg)

此时按照循环队列的入队代码执行入队操作
假设再执行一次出队操作
e=data

## 循环队列的入队

```javascript
Status EnQueue(SqQueue &Q, QElemType e)
{// 插入元素 e 为 Q 的新的队尾元素
    if((Q.rear+1)%MAXQSIZE==Q.front) //若尾指针在循环意义上加1后等于头指针，表明队满
    return ERROR;
    Q.base[Q.rear]=e; //新元素插入队尾
    Q.rear=(Q.rear+1)%MAXQSIZE; //队尾指针加1
    return OK;
}
```

## 循环队列的出队

```javascript
Status DeQueue(SqQueue &Q, QElemType &e)
{// 删除 Q 的队头元素，用 e 返回其值
    if(Q.front==Q.rear) return ERROR; // 队空
    e=Q.base[Q.front]; // 保存队头元素
    Q.front=(Q.front+1)%MAXQSIZE; // 队头指针加1
    return OK;
}
```

## 循环队列的初始化

```javascript
Status InitQueue(SqQueue &Q)
{//构造一个空队列 Q
Q.base=new QElemType[MAXQSIZE]; //为队列分配一个最大容量为MAXQSIZE的数组空间
if(!Q.base) exit(OVERFLOW); //存储分配失败
Q.front=Q.rear=0;    //将头指针和尾指针置为0，队列为空
return OK;
}
```

## 循环队列的初始化

```javascript
Status InitQueue(SqQueue &Q)
{//构造一个空队列 Q
    Q.base=new QElemType[MAXQSIZE]; //为队列分配一个最大容量为MAXQSIZE的数组空间
    if(!Q.base) exit(OVERFLOW); //存储分配失败
    Q.front=Q.rear=0;    //将头指针和尾指针置为0，队列为空
    return OK;
}
```

思考：如果rear改为指向队尾元素，初始化栈空时该如何表达？

答案: Q.front=0, Q.rear=-1。

【此答案仅供理解，Q.rear=-1仅仅为了表示Q.rear在Q.front之前，实际数组没有-1为下标的空间，代码会报错】

## 顺序队列不同rear指针下情况小结

![](images/p05_cefda1ebd14e6d79adb26452ca8b9e50d464f59a42e7c75f3b057c3783023483.jpg)

![](images/p05_9bed732c0a7a21ab1051124f0d79a5a5d2670abdc8c06671c71b3f0832e98877.jpg)

1. 设front指向队头，rear指向队尾

```txt
EnQueue{
    //入队
    rear++;
    Q.data[rear]=x;
}
DeQueue{
    //出队
    x=Q.data[front];
    front++;}
```

```txt
2. 设front指向队头，rear指向队尾后一个元素
EnQueue{
//入队
Q.data[rear]=x;}
rear++;
DeQueue{
//出队
x=Q.data[front];
front++;}
```

## 循环队列求长度

```c
int QueueLength(SqQueue Q)
{// 返回 Q 的元素个数，即队列的长度
return(Q.rear-Q.front+MAXQSIZE)%MAXQSIZE;
}
```

## 取队头元素

```txt
QElemType GetHead(SqQueue Q)
{// 返回 Q 的队头元素，不修改队头指针
if(Q.front!=Q.rear) //队列非空
return Q.base[Q.front]; //返回队头元素的值，队头指针不变
}
```

## 循环队列新的缺陷

![](images/p05_892bcbc01c4fc8d633f1750a9f0ad16e8c401a707ad0ee2675471682515bd400.jpg)  
队空: front == rear

![](images/p05_14a5d72916ad0e554f2c33a38477b5c73bcd60d0a2cce2c2f424949f412f01ee.jpg)  
队满: front == rear

## 循环队列新的缺陷 解决方案

![](images/p05_1019d2350dac40bf8473e2cb5a3ad4f135ea17bf61688307f0024a9f30a9e28c.jpg)

方法一：少用一个元素空间，即当队列空间大小为 $m$ 时，有 $m - 1$ 个元素就认为是队满

队空的条件:Q.front == Q.rear

队满的条件:(Q.rear + 1)%MAXQSIZE == Q.front

![](images/p05_d58ba6ff4abf1d44d94eab7b959254e4ac813c31be8eb33e9b018b9679dc4eeb.jpg)

![](images/p05_84a8a15c41950be9c8e1473f7f6340c5900708ee444982791dfc55bef023591a.jpg)

## 循环队列新的缺陷 解决方案

方法二：另设一个标志位以区别队列是“空”还是“满”

增设一tag位区分队满或队空，删除成功置tag=0，插入成功置tag=1

tag=0时，因删除导致的Q.front==Q.rear为队空；

tag=1时，因插入导致Q.front==Q.rear为队满

![](images/p05_9d161fb843f0ffc98cdaaf6a431ab3b2607c4c37fc886180c96bdf96be060639.jpg)

## 循环队列新的缺陷 解决方案

方法三：设置num变量记录队列中元素个数

## 链队列

![](images/p05_8ae726dcd193515df3c891162391ae6543b8ef0249328d66ad5cc34538981d3d.jpg)

## 链队列的初始化

```txt
Status InitQueue(LinkQueue &Q)
{// 构造一个空队列 Q
    Q.front=Q.rear=new QNode; //生成新节点作为头节点，队头和队尾指针指向此节点
    Q.front->next=NULL; //头节点的指针域置空
    return OK; }
```

注：QNode和\*QueuePtr表示的是同一个结构体，只不过QNode是结构体类型，\*QueuePtr是指向这个结构体的指针类型

$$
(^ {*} a). b = a \rightarrow b
$$

## 链队列的入队

无需判断是否队满，直接动态分配空间即可

```txt
Status EnQueue(LinkQueue &Q, QElemType e) {
    // 插入元素 e 为 Q 的新的队尾元素
    p = new QNode; // 为入队元素分配节点空间，用指针p指向
    p->data = e; // 将新节点数据域置为e
    p->next = NULL; Q.rear->next = p; // 将新节点插入队尾
    Q.rear = p; // 修改队尾指针
    return OK;
}
```

## 链队列的出队

```txt
Status DeQueue(LinkQueue &Q, QElemType &e)
{// 删除 Q 的队头元素，用 e 返回其值
if(Q.front==Q.rear) return ERROR; //若队列为空，则返回ERROR
p=Q.front->next; //p指向队头元素
e=p->data; //e保存队头元素的值
Q.front->next=p->next; //修改头节点的指针域
if(Q.rear==p) Q.rear=Q.front; //最后一个元素被删，队尾指针指向头节点
delete p; //释放原队头元素的空间
return OK;
}
```

## 取队头元素

```txt
QElemType GetHead(LinkQueue Q)
{// 返回 Q 的队头元素，不修改队头指针
if(Q.front!=Q.rear) //队列非空
return Q.front->next->data; //返回队头元素的值，队头指针不变
}
```

---

<!-- 分块 06: p131-168 -->

## bok25 基礎 班、考研数据結構

# 串（字符串）的定义

$$
s = a _ {1} a _ {2} a _ {3} \dots a _ {n}" (n > 0)
$$

# 零个或多个字符组成的有限序列

s: 串的名

"a $_{1}$ a $_{2}$ a $_{3}$ ...a $_{n}$ ": 串的值

ai: 字符（字母、数字……）

n: 串的长度

## 串的模式匹配算法

1.BF算法（Brute-Force，暴力）

2.KMP算法

串的模式匹配算法1.BF算法（Brute-Force，暴力）

暴力算法的问题笨！

![](images/p06_b03b9c7620067a8a18891d5f82a16104b9d207cf3a9e8b8619757558f2890973.jpg)

比较到这一步时，瞪眼法就可以看出，一旦右移一次必然第一个比较就出错把A对应上才有可能比较成功

## 串的模式匹配算法2.KMP算法

![](images/p06_9e6876870d5731eb877ca165ffee2b0a126a020278adee0761d28efa25474c3b.jpg)

寻找模式串中失配位置之前的子串的最长相等前后缀

## 串的模式匹配算法2.KMP算法

模式串

<table><tr><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr></table>

ABCA的前缀:

A AB ABC

## 串的模式匹配算法2.KMP算法

模式串

<table><tr><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr></table>

ABCA的后缀

BCA CA A

ABCA的前缀: A AB ABC

## 串的模式匹配算法2.KMP算法

![](images/p06_6b793202dccb274500373ee471c1fe6b104cfce136549be08bb20145a6dcbfa5.jpg)

模式串

最长相等前后缀

ABCA的前缀:

A

ABCA的后缀:

A

AB

ABC

CA BCA

接下来要做的操作是，右移模式串，保证指针左侧的模式串长度为最长相等前后缀的长度

## 串的模式匹配算法2.KMP算法

![](images/p06_b52f5a1b1ae46b49d0813bb04283724fa27b3297534a55775961fabf803f1e41.jpg)

模式串

最长相等前后缀

ABCA的前缀:

ABCA的后缀:

AB ABC

CA BCA

接下来要做的操作是，右移模式串，保证指针左侧的模式串长度为最长相等前后缀的长度

## 串的模式匹配算法2.KMP算法

![](images/p06_54519527d7e45db226d7625039bd93827bdee73995f9d739a6c2eca6b8df4347.jpg)

接下来要做的操作是，右移模式串，保证指针左侧的模式串长度为最长相等前后缀的长度

## 串的模式匹配算法2.KMP算法

![](images/p06_fc5422fc38b2fbcfc8bb70adbf5e40d959cada1781bb3bb7019b668533865309.jpg)

接下来要做的操作是，右移模式串，保证指针左侧的模式串长度为最长相等前后缀的长度

后缀

## 串的模式匹配算法2.KMP算法

![](images/p06_95b253b78647bd75bbf34c5650573b3f5db3e7d0edef873dc5446cbf56556286.jpg)  
前缀

依据ABCA的最长相等前后缀移动前缀移动到原本后缀的位置

![](images/p06_43102f735c88212428b6c83aee195448b05bf5a843170e96c51a22f1850ea8a1.jpg)

## 串的模式匹配算法2.KMP算法

## √ √ √ √ ×

依据ABCA的最长相等前后缀移动前缀移动到原本后缀的位置

## 串的模式匹配算法2.KMP算法

![](images/p06_70f9a34a872686b52dd64bf86bf36c4d4a1c2e0f11b579e0bb6af2795be58b62.jpg)

依据ABCA的最长相等前后缀移动前缀移动到原本后缀的位置

<table><tr><td></td><td></td><td>A</td><td>B</td><td>C</td><td>A</td><td>A</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td colspan="5">模式串</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td><td></td><td></td><td></td></tr></table>

## 串的模式匹配算法2.KMP算法

抽象化的步骤:

1. 设置指针，发现模式串某位失配

2. 指针保持不动，寻找模式串在指针之前的部分，寻找该子串的最长相等前后缀

3. 将前缀移动到原本后缀的位置，即保证指针左侧的模式串长度为最长相等前后缀的长度

4. 移动完毕后，指针即可继续扫描进行新一轮的匹配

！发生失配！

## 主串

前缀
后缀

之前得到本模式串C前的最长相等前后缀为A（第一个）和A（第二个）

\*实际内存中两个串均不移动，靠的是指针的移动来进行比较

## 串的模式匹配算法2.KMP算法

next数组 当模式串中的第i位发生失配时，模式串的第next[i]位将重新与主串当前位置进行比较

观察字符串信息 → 寻找最长相等前后缀 → 将前缀移动到原本后缀的位置

## 串的模式匹配算法2.KMP算法

当模式串中的第i位发生失配时，模式串的第next[i]位将重新与主串当前位置进行比较

观察字符串信息 → 寻找最长相等前后缀 → next数组 → 将前缀移动到原本后缀的位置

串的模式匹配算法2.KMP算法 next数组

模式串：A B C A C

# 串的模式匹配算法2.KMP算法 next数组

模式串编号： 1 2 3 4 5

模式串：A B C A C

next数组： 0 1 1 1 2

\*注：假设next数组从0开始，模式串编号从1开始

小技巧：在注\*条件下，此时next数组前两位可以直接写0,1

串的模式匹配算法2.KMP算法 next数组

![](images/p06_dfe7cc3c7cd5e528176092f9503ddbd06799f35d770052313b845b5dcb7873fc.jpg)

## 串的模式匹配算法2.KMP算法 next数组

![](images/p06_c9c86fc6d114a86b448371f00a93feadff5c9115556c4d22a065dd1d4371f7dd.jpg)

移动后的模式串

串的模式匹配算法2.KMP算法 next数组

![](images/p06_3c36b1417a6ca9b415f22f16d85c3af087451bb2c3deb15249d9572589ad3450.jpg)

## 串的模式匹配算法2.KMP算法 next数组

回到刚才的情况  
![](images/p06_2259b59b561b014e5e53a1a8e4f84220233422d226a54b6e8978db04f3af3f77.jpg)  
Next数组作用：当模式串数组下标为i的位发生失配时，模式串数组下标为next[i]-1的位重新与主串当前位置进行比较

## 串的模式匹配算法2.KMP算法 next数组

回到刚才的情况  
![](images/p06_941007389546fccc8477fe8bed227bf774848810265a38343d950fc64be6e04e.jpg)  
Next数组作用：当模式串数组下标为i的位发生失配时，模式串数组下标为next[i]-1的位重新与主串当前位置进行比较

![](images/p06_5f7eea8b5b2a93c5f55233e1e5f6ee7540d7cffaa4fe0c0dab5dc59a16f5b356.jpg)

## 串的模式匹配算法2.KMP算法 next数组

主串

A[0] A[1] A[2] A[3] A[4] A[5] A[6] A[7] A[8] A[9] A[10] A[11] A[12]

[数组A]

<table><tr><td>A</td><td>B</td><td>A</td><td>B</td><td>C</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td><td>B</td><td>A</td><td>B</td></tr></table>

模式串

[数组B]

j=2
next[j]-1=next[2]-1=1-1=0
用模式串数组下标位0的位比较也就是B[0]

<table><tr><td>下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>位序</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>模式串</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>next</td><td>0</td><td>1</td><td>1</td><td>1</td><td>2</td></tr></table>

假设next数组从0开始

当模式串中的第i位发生失配时，模式串的第next[i-1]位将重新与主串当前位置进行比较

Next数组作用：当模式串数组下标为i的位发生失配时，模式串数组下标为next[i]-1的位重新与主串当前位置进行比较

![](images/p06_aa6ed57149d1a13345c6fe1be3f7cc526512f51e5ea20a6ca187b6423be12873.jpg)

## 串的模式匹配算法2.KMP算法 next数组

主串

## A[0] A[1] A[2] A[3] A[4] A[5] A[6] A[7] A[8] A[9] A[10] A[11] A[12]

[数组A]

<table><tr><td>A</td><td>B</td><td>A</td><td>B</td><td>C</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td><td>B</td><td>A</td><td>B</td></tr></table>

模式串
[数组B]

## B[0] B[1] B[2] B[3] B[4]

模式串数组下标2失配
next[2]=0
模式串数组下标0位
继续与主串比较

<table><tr><td>位序</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>模式串</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>next</td><td>0</td><td>1</td><td>1</td><td>1</td><td>2</td></tr></table>

假设next数组从0开始

<table><tr><td>位序</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>模式串</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>next</td><td>-1</td><td>0</td><td>0</td><td>0</td><td>1</td></tr></table>

将之前的next数组值全部-1假设next数组从-1开始

## next数组从0开始

Next数组作用：当模式串数组下标为i的位发生失配时，模式串数组下标为next[i]-1的位重新与主串当前位置进行比较

## next数组从-1开始

当模式串数组下标为i的位发生失配时，模式串数组下标为next[i]的位重新与主串当前位置进行比较

![](images/p06_37302c69efaa5aab9d7c8f71460428e202bd7e735b5704a1e97ed9aa047e1db6.jpg)

## 串的模式匹配算法2.KMP算法 next数组

i=2

主串

## A[0] A[1] A[2] A[3] A[4] A[5] A[6] A[7] A[8] A[9] A[10] A[11] A[12]

[数组A]

<table><tr><td>A</td><td>B</td><td>A</td><td>B</td><td>C</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td><td>B</td><td>A</td><td>B</td></tr></table>

模式串

[数组B]

<table><tr><td>B[0]</td><td>B[1]</td><td>B[2]</td><td>B[3]</td><td>B[4]</td></tr><tr><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr></table>

j=0

模式串数组下标2失配
next[2]=0
模式串数组下标0位
继续与主串比较

<table><tr><td>位序</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>模式串</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>next</td><td>0</td><td>1</td><td>1</td><td>1</td><td>2</td></tr></table>

假设next数组从0开始

<table><tr><td>位序</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>模式串</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>next</td><td>-1</td><td>0</td><td>0</td><td>0</td><td>1</td></tr></table>

将之前的next数组值全部-1假设next数组从-1开始

## next数组从0开始

Next数组作用：当模式串数组下标为i的位发生失配时，模式串数组下标为next[i]-1的位重新与主串当前位置进行比较

## next数组从-1开始

当模式串数组下标为i的位发生失配时，模式串数组下标为next[i]的位重新与主串当前位置进行比较

## 串的模式匹配算法2.KMP算法 next数组

主串

[数组A]

A[0] A[1] A[2] A[3] A[4] A[5] A[6] A[7] A[8] A[9] A[10] A[11] A[12]

<table><tr><td>A</td><td>B</td><td>A</td><td>B</td><td>C</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td><td>B</td><td>A</td><td>B</td></tr></table>

模式串

[数组B]

## B[0] B[1] B[2] B[3] B[4]

<table><tr><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr></table>

![](images/p06_9248bd12659b828978ea41c83048993543f7890ae4a2b84c4a80677981c1089d.jpg)  
继续重新两两比较

模式串数组下标4失配
next[4]=1
模式串数组下标1位
继续与主串比较

<table><tr><td>位序</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>模式串</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>next</td><td>0</td><td>1</td><td>1</td><td>1</td><td>2</td></tr></table>

假设next数组从0开始

<table><tr><td>位序</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>模式串</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>next</td><td>-1</td><td>0</td><td>0</td><td>0</td><td>1</td></tr></table>

将之前的next数组值全部-1假设next数组从-1开始

## next数组从0开始

Next数组作用：当模式串数组下标为i的位发生失配时，模式串数组下标为next[i]-1的位重新与主串当前位置进行比较

## next数组从-1开始

当模式串数组下标为i的位发生失配时，模式串数组下标为next[i]的位重新与主串当前位置进行比较

## 串的模式匹配算法2.KMP算法 next数组

主串

## A[0] A[1] A[2] A[3] A[4] A[5] A[6] A[7] A[8] A[9] A[10] A[11] A[12]

[数组A]

<table><tr><td>A</td><td>B</td><td>A</td><td>B</td><td>C</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td><td>B</td><td>A</td><td>B</td></tr></table>

模式串

[数组B]

<table><tr><td>B[0]</td><td>B[1]</td><td>B[2]</td><td>B[3]</td><td>B[4]</td></tr><tr><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr></table>

![](images/p06_1f918b816e212bf95157101e882f2a12748861da7a66268686c802ed4cd607c0.jpg)

j↑
j=1
继续重新两两比较模式串数组下标4失配
next[4]=1
模式串数组下标1位
继续与主串比较

<table><tr><td>位序</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>模式串</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>next</td><td>0</td><td>1</td><td>1</td><td>1</td><td>2</td></tr></table>

假设next数组从0开始

<table><tr><td>位序</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>模式串</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>next</td><td>-1</td><td>0</td><td>0</td><td>0</td><td>1</td></tr></table>

将之前的next数组值全部-1假设next数组从-1开始

## next数组从0开始

Next数组作用：当模式串数组下标为i的位发生失配时，模式串数组下标为next[i]-1的位重新与主串当前位置进行比较

## next数组从-1开始

当模式串数组下标为i的位发生失配时，模式串数组下标为next[i]的位重新与主串当前位置进行比较

## 串的模式匹配算法2.KMP算法 next数组

主串

[数组A]

模式串

## B[0] B[1] B[2] B[3] B[4]

[数组B]

完成比较，成功找到相同串

继续重新两两比较

<table><tr><td>位序</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>模式串</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>next</td><td>0</td><td>1</td><td>1</td><td>1</td><td>2</td></tr></table>

假设next数组从0开始

<table><tr><td>位序</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>模式串</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>next</td><td>-1</td><td>0</td><td>0</td><td>0</td><td>1</td></tr></table>

将之前的next数组值全部-1假设next数组从-1开始

## next数组从0开始

Next数组作用：当模式串数组下标为i的位发生失配时，模式串数组下标为next[i]-1的位重新与主串当前位置进行比较

## next数组从-1开始

当模式串数组下标为i的位发生失配时，模式串数组下标为next[i]的位重新与主串当前位置进行比较

## 串的模式匹配算法2.KMP算法 nextval数组

观察这一对主串和模式串的比较

<table><tr><td>主串</td><td>A</td><td>B</td><td>C</td><td>B</td><td>C</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>模式串</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>next数组:</td><td>0</td><td>1</td><td>1</td><td>1</td><td>2</td><td></td><td></td><td></td><td></td><td></td></tr></table>

主串的B与模式串的A比较因为主串B和模式串的A并不相同因此需要让模式串“前进”后再次比较

## 串的模式匹配算法2.KMP算法 nextval数组

观察这一对主串和模式串的比较

主串模式串

<table><tr><td>A</td><td>B</td><td>C</td><td>B</td><td>C</td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td><td colspan="5"></td></tr><tr><td colspan="3"></td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td><td colspan="2"></td></tr></table>

next数组：0 1 1 1 2

主串的B与模式串的A比较因为主串B和模式串的A并不相同因此需要让模式串“前进”后再次比较然而模式串“前进”后，仍然是一个A和主串的B进行比较

必定会再次比较出不相符的结果所以这一次比较是没有意义的

![](images/p06_400991763b3ea81065fb89eb37bedb0838f506aee2015b12ee6da891ed7ed4d6.jpg)  
能说得再详细点吗，我没见过世面

为了跳过这种没有意义的比较，伟大的人类发明了nextval数组！

## 串的模式匹配算法2.KMP算法 (one more thing)

nextval数组的求法

nextval数组的求法：

\- 依次观察next数组每一位。

\- 对比【本位字符】和【本位字符的next数组值对应的字符】。

\- 如果二者相同，则nextval值改为next数组值对应的字符的 nextval数组值。

\- 如果二者不同，nextval值和本位的next数组值相同。

<table><tr><td>来个例子:</td><td>数组位序</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td></td><td></td><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td rowspan="3" colspan="2">由前文可求得next数组为 nextval</td><td>0</td><td>1</td><td>1</td><td>1</td><td>2</td></tr><tr><td>0</td><td></td><td></td><td></td><td></td></tr><tr><td>↑</td><td></td><td></td><td></td><td></td></tr><tr><td colspan="7">仍然是0跳过不管</td></tr></table>

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>0</td><td>1</td><td>1</td><td>1</td><td>2</td></tr><tr><td>0</td><td>1</td><td></td><td></td><td></td></tr></table>

## 串的模式匹配算法2.KMP算法 (one more thing)

nextval数组的求法

nextval数组的求法：

\- 依次观察next数组每一位。

\- 对比【本位字符】和【本位字符的next数组值对应的字符】。

\- 如果二者相同，则nextval值改为next数组值对应的字符的 nextval数组值。

\- 如果二者不同，nextval值和本位的next数组值相同。

## 来个例子：

由前文可求得next数组为 0 1 1 1 2
nextval 0 1

检查1号位置是不是B 1号不是B，所以沿用next

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>0</td><td>1</td><td>1</td><td>1</td><td>2</td></tr><tr><td>0</td><td>1</td><td>1</td><td></td><td></td></tr></table>

## 串的模式匹配算法2.KMP算法 (one more thing)

nextval数组的求法

nextval数组的求法：

\- 依次观察next数组每一位。

\- 对比【本位字符】和【本位字符的next数组值对应的字符】。

\- 如果二者相同，则nextval值改为next数组值对应的字符的 nextval数组值。

\- 如果二者不同，nextval值和本位的next数组值相同。

## 来个例子：

由前文可求得next数组为 0 1 1 1 2
nextval 0 1 1

检查1号位置是不是C 1号不是C，所以沿用next

## 串的模式匹配算法2.KMP算法 (one more thing)

nextval数组的求法

nextval数组的求法：

\- 依次观察next数组每一位。

\- 对比【本位字符】和【本位字符的next数组值对应的字符】。

\- 如果二者相同，则nextval值改为next数组值对应的字符的 nextval数组值。

\- 如果二者不同，nextval值和本位的next数组值相同。

## 来个例子：

数组位序

由前文可求得next数组为 0 1 1 1 2
nextval 0 1 1 0

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>0</td><td>1</td><td>1</td><td>1</td><td>2</td></tr><tr><td>0</td><td>1</td><td>1</td><td>0</td><td></td></tr></table>

检查1号位置是不是A
1号确实是A，使用1号的next (0)

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>A</td><td>B</td><td>C</td><td>A</td><td>C</td></tr><tr><td>0</td><td>1</td><td>1</td><td>1</td><td>2</td></tr><tr><td>0</td><td>1</td><td>1</td><td>0</td><td>2</td></tr></table>

## 串的模式匹配算法2.KMP算法 (one more thing)

nextval数组的求法

nextval数组的求法：

\- 依次观察next数组每一位。

\- 对比【本位字符】和【本位字符的next数组值对应的字符】。

\- 如果二者相同，则nextval值改为next数组值对应的字符的 nextval数组值。

\- 如果二者不同，nextval值和本位的next数组值相同。

## 来个例子：

由前文可求得next数组为 0 1 1 1 2
nextval 0 1 1 0 2

检查2号位置是不是C不是，所以沿用上面next

## KMP算法的真正核心和高频易考点：计算next数组和nextval数组

定要亲自动手算

定要亲自动手算

要亲自动手算

亲自动手算

自动手算

动手算

手算

---

<!-- 分块 07: p169-188 -->

## bok25 基礎 班、考研数据結構

## 数组的定义

数组是由类型相同的数据元素构成的有序集合，每个元素称为数组元素

数组 $\left\{\begin{array}{l} 栈 \\ 队列 \\ \cdots \end{array}\right.$

在多种存储结构中都会运用到数组线性的逻辑结构

## 抽象数据类型

## ADT Array{

数据对象： $j_{i}=0,\cdots,b_{i}-1,i=1,2,\cdots,n,$

$D=\{a_{j_{1}j_{2}\ldots j_{n}}\mid n(>0)$ 称为数组的维数， $b_{i}$ 是数组第 i 维的长度，

$j_{i}$ 是数组元素的第 i 维下标， $a_{j_{1}j_{2}\ldots j_{n}} \in ElemSet$

数据关系： $R=\{R1,R2\cdots,Rn\}$

$$
\mathrm{Ri} = \left\{\left. <   a _ {j _ {1} \dots j _ {1} \dots j _ {n}}, a _ {j _ {1} \dots j _ {1} + 1 \dots j _ {n}} > \right| \right.
$$

$$
0 \leqslant j _ {k} \leqslant b _ {k} - 1, 1 \leqslant k \leqslant n \quad \text {且} k \neq i,
$$

$$
0 \leqslant j _ {i} \leqslant b _ {i} - 2,
$$

$$
a _ {j _ {1} \dots j _ {i} \dots j _ {n}}, a _ {j _ {1} \dots j _ {i} + 1 \dots j _ {n}} \in D i = 2 L n \}
$$

## 基本操作：

$$
\text { InitArray } (\& A, n, \text { boundi }, \dots , \text { boundn })
$$

操作结果：若维数 n 和各维长度合法，则构造相应的数组 A，并返回 OK。

DestroyArray(&A)

操作结果：销毁数组A。

$$
\text { Value } (A, \& e, \text { index1 }, \dots , \text { indexn })
$$

初始条件：A是n维数组，e为元素变量，随后是n个下标值。

操作结果：若各下标不越界，则e赋值为所指定的A的元素值，并返回OK。

Assign(&A, e, index1, ..., indexn)

初始条件：A是n维数组，e为元素变量，随后是n个下标值。

操作结果：若下标不越界，则将 e 的值赋给所指定的 A 的元素，并返回 OK。ADT Array

## 存储结构

仅使用顺序存储

一维数组的存储结构关系式 $\mathrm{LOC}(a_i) = \mathrm{LOC}(a_0) + i \times L$

## 设二维数组的行下标和列下标的范围分别为[0,h1]与[0,h2]

二维数组行优先存储存储结构关系式

二维数组列优先存储存储结构关系式

$$
\operatorname{LOC} \left(a _ {i, j}\right) = \operatorname{LOC} \left(a _ {0, 0}\right) + [ i \times (h _ {2} + 1) + j ] \times L
$$

$$
\operatorname{LOC} \left(a _ {i, j}\right) = \operatorname{LOC} \left(a _ {0, 0}\right) + [ j \times (h _ {1} + 1) + i ] \times L
$$

## 特殊矩阵的压缩存储

## 如果矩阵的分布有一定的规律，就可以通过一些手段对它们进行存储空间上的压缩

有三种常见的可被压缩的矩阵

对称矩阵

三角矩阵

对角矩阵

## 对称矩阵的压缩

假设矩阵第一个元素为 $a_{1,1}$

1. 定义: 若矩阵满足 $a_{ij} = a_{ji}$ (1≤i, j≤n)

对称矩阵

<table><tr><td>9</td><td>8</td><td>7</td><td>6</td><td>5</td></tr><tr><td>8</td><td>7</td><td>6</td><td>5</td><td>4</td></tr><tr><td>7</td><td>6</td><td>5</td><td>4</td><td>3</td></tr><tr><td>6</td><td>5</td><td>4</td><td>3</td><td>2</td></tr><tr><td>5</td><td>4</td><td>3</td><td>2</td><td>1</td></tr></table>

处理办法：只存上三角或下三角(包括对角线)

当以行优先（行序为主序）存储下三角元素时数组时

![](images/p07_be071a575b769cf7469aa4c96e1d9b4bd6d1d6051a56ef593abebf6b7d574271.jpg)  
数组

注意：一维数组一般都是从A[0]开始存储第一个数字

## 对称矩阵的压缩

假设矩阵第一个元素为 $a_{1,1}$

1. 定义: 若矩阵满足 $a_{ij} = a_{ji}$ (1≤i, j≤n)

对称矩阵

<table><tr><td>9</td><td>8</td><td>7</td><td>6</td><td>5</td></tr><tr><td>8</td><td>7</td><td>6</td><td>5</td><td>4</td></tr><tr><td>7</td><td>6</td><td>5</td><td>4</td><td>3</td></tr><tr><td>6</td><td>5</td><td>4</td><td>3</td><td>2</td></tr><tr><td>5</td><td>4</td><td>3</td><td>2</td><td>1</td></tr></table>

处理办法：只存上三角或下三角(包括对角线)

当以行优先（行序为主序）存储下三角元素时数组时

![](images/p07_008e157b9223abb4841b99982f7c09fc46d4badba2d823b474787b51e78963d7.jpg)  
数组

注意：一维数组一般都是从A[0]开始存储第一个数字

## 对称矩阵的压缩

假设矩阵第一个元素为 $a_{1,1}$

1. 定义: 若矩阵满足 $a_{ij} = a_{ji}$ (1≤i, j≤n)

对称矩阵

<table><tr><td>9</td><td>8</td><td>7</td><td>6</td><td>5</td></tr><tr><td>8</td><td>7</td><td>6</td><td>5</td><td>4</td></tr><tr><td>7</td><td>6</td><td>5</td><td>4</td><td>3</td></tr><tr><td>6</td><td>5</td><td>4</td><td>3</td><td>2</td></tr><tr><td>5</td><td>4</td><td>3</td><td>2</td><td>1</td></tr></table>

处理办法：只存上三角或下三角(包括对角线)

当以行优先（行序为主序）存储下三角元素时数组时

![](images/p07_a7872227568e3b602337d620a0f512010843011c0bf460d2ce24ef1a29549fd6.jpg)

<table><tr><td>9</td><td>8</td><td>7</td><td>7</td><td>6</td><td>5</td><td>6</td><td>5</td><td>4</td><td>3</td><td>5</td><td>4</td><td>3</td><td>2</td><td>1</td></tr></table>

数组  
注意：一维数组一般都是从A[0]开始存储第一个数字

## 对称矩阵的压缩

当以行优先（行序为主序）存储下三角元素时数组时

![](images/p07_4bb5f386477aa5e6aa6c9b71dc5e9f6709e2bd42666db7f87216656292475246.jpg)

<table><tr><td>9</td><td>8</td><td>7</td><td>7</td><td>6</td><td>5</td><td>6</td><td>5</td><td>4</td><td>3</td><td>5</td><td>4</td><td>3</td><td>2</td><td>1</td></tr></table>

数组

这样就成功的把25个元素压缩并放进了只有15个位置的数组中

## 如何确定矩阵元素 $a_{ij}$ 在数组中的存储位置？

1. 在下三角（j<i）还是上三角（j>i）？

2. 如果在上三角，则取 $a_{ji}$ ( $a_{ij} = a_{ji}$ )

3. 计算aij（aij）前有几个元素

## 假设矩阵第一个元素为 $a_{1,1}$

取 $a_{3,5}$ 为例

1. 在上三角

2.转换成取 $a_{5,3}$

3. $a_{5,3}$ 前有几个元素

A[12]

## 假设矩阵第一个元素为 $a_{0,0}$

取 $a_{3,2}$ 为例

1. 在下三角

2. 不需要转换角标

3. $a_{3,2}$ 前有几个元素

A[8]

## 对称矩阵的压缩

当以列优先（列序为主序）存储下三角元素时数组时

![](images/p07_dc2c67f23af841361caeeac1b1b6b6c3ac21c01800667262937849cf4f2a33d7.jpg)

<table><tr><td>9</td><td>8</td><td>7</td><td>6</td><td>5</td><td>7</td><td>6</td><td>5</td><td>4</td><td>5</td><td>4</td><td>3</td><td>3</td><td>2</td><td>1</td></tr></table>

数组

## 如何确定矩阵元素 $a_{ij}$ 在数组中的存储位置？

1. 在下三角（j<i）还是上三角（j>i）？

2. 如果在上三角，则取 $a_{ji}$ （ $a_{ij}=a_{ji}$ ）

3. 计算aij（aij）前有几个元素

假设矩阵第一个元素为 $a_{1,1}$

## 对称矩阵的压缩

当以列优先（列序为主序）存储下三角元素时数组时

![](images/p07_f4b1f8d392b9f8e0edba3ccac24c1b7dcd7d70685e15c7e7ac4fc9bed1a6a4e7.jpg)

<table><tr><td>9</td><td>8</td><td>7</td><td>6</td><td>5</td><td>7</td><td>6</td><td>5</td><td>4</td><td>5</td><td>4</td><td>3</td><td>3</td><td>2</td><td>1</td></tr></table>

数组

## 如何确定矩阵元素 $a_{ij}$ 在数组中的存储位置？

1. 在下三角（j<i）还是上三角（j>i）？

2. 如果在上三角，则取 $a_{ji}$ ( $a_{ij} = a_{ji}$ )

3. 计算aij（aij）前有几个元素

## 假设矩阵第一个元素为 $a_{1,1}$

取 $a_{3,5}$ 为例

1. 在上三角

2.转换成取 $a_{5,3}$

3. $a_{5, 3}$ 前有几元素

A[11]

## 假设矩阵第一个元素为 $a_{0,0}$

取 $a_{3,2}$ 为例

1. 在下三角

2. 不需要转换角标

3. $a_{3, 2}$ 前有几个元素

A[10]

## 总结

前面有几个元素，aij对应的数组下标就是几

决定因素

1. 行优先or列优先？
2. 存上三角or存下三角？
3. 行列号从0开始or行列号从1开始？

## 三角矩阵

除三角区域外的元素均为常数c或0的矩阵为三角矩阵

存储方式与对称矩阵相似，存储三角区域元素，再加一个存储常数c的存储空间即可

<table><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>2</td><td>3</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>4</td><td>5</td><td>6</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>7</td><td>8</td><td>9</td><td>10</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td><td>0</td><td>0</td><td>0</td></tr><tr><td>16</td><td>17</td><td>18</td><td>19</td><td>20</td><td>21</td><td>0</td><td>0</td></tr><tr><td>22</td><td>23</td><td>24</td><td>25</td><td>26</td><td>27</td><td>28</td><td>0</td></tr><tr><td>29</td><td>30</td><td>31</td><td>32</td><td>33</td><td>34</td><td>35</td><td>36</td></tr></table>

![](images/p07_2e3379da4ad575801b9a9f3c59cef36b80ea993462bb7cd3821903a01ea2779f.jpg)

全0或常数c

被压缩到数组中

<table><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>2</td><td>3</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>4</td><td>5</td><td>6</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>7</td><td>8</td><td>9</td><td>10</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td><td>0</td><td>0</td><td>0</td></tr><tr><td>16</td><td>17</td><td>18</td><td>19</td><td>20</td><td>21</td><td>0</td><td>0</td></tr><tr><td>22</td><td>23</td><td>24</td><td>25</td><td>26</td><td>27</td><td>28</td><td>0</td></tr><tr><td>29</td><td>30</td><td>31</td><td>32</td><td>33</td><td>34</td><td>35</td><td>36</td></tr></table>

## 三角矩阵

如果将三角矩阵按行优先压缩存储至一维数组中,那么A[26]是下三角矩阵中的第几行第几列的元素? 假设A[26]在第n行 第1行存储1个元素,第2行存储2个元素... A[26]是第27个元素 故有 $1+2+\ldots+n\geq27>1+2+\ldots+(n-1)$ 解得n=7 由于前6行共有 $1+2+\ldots+6=21$ 个元素 故第27个元素在第7行第6列

## 三对角矩阵

对角矩阵所有的非零元都集中在以对角线为中心的带状区域中即除了对角线上和直接在对角线上、下方若干条与对角线平行的线上的元素之外，其他元素皆为零

<table><tr><td>1</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>2</td><td>3</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>5</td><td>6</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>9</td><td>10</td><td>3</td><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>14</td><td>15</td><td>4</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>20</td><td>21</td><td>1</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>27</td><td>28</td><td>5</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>35</td><td>36</td></tr></table>

三对角矩阵

![](images/p07_23f18b1de0c2d00fff0954b18957f6e70e9e147b8bbeccd51dbef47a60b93e59.jpg)

<table><tr><td>1</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>2</td><td>3</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>5</td><td>6</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>9</td><td>10</td><td>3</td><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>14</td><td>15</td><td>4</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>20</td><td>21</td><td>1</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>27</td><td>28</td><td>5</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>35</td><td>36</td></tr></table>

三对角矩阵

## 三对角矩阵

用数组存储三对角矩阵，则 $a_{20,21}$ 在数组中的存储位置是？\*假设矩阵第一项为 $a_{0,0}$

三对角矩阵第一行有两个元素第二行一直到倒数第二行都是三个元素

矩阵中的a20,21是第21行的元素所以前20行的元素个数是2,3,3,3...

前20行共 $2 + 19^{*}3 = 59$ 个元素  
第21行有 $a_{20,19} a_{20,20} a_{20,21}$ 三个元素则 $a_{20,21}$ 是第 $59 + 3 = 62$ 个元素数列A[0]存放第1个元素

A[61]存放第62个元素故该项是数列第62项，即A[61]

## 小试牛刀

【2020】将一个10x10阶对称矩阵M的上三角部分的元素mi,j（1≤i≤j≤10）按列优先存入C语言的一维数组N中，元素m7,2在N中的下标是
A.15 B.16 C.22 D.23

## 小试牛刀

【2020】将一个10x10阶对称矩阵M的上三角部分的元素mi,j (1≤i≤j≤10)按列优先存入C语言的一维数组N中, 元素m7,2在N中的下标是
A.15 
B.16 
C.22 
D.23

解析：列优先存储上三角部分，故第一列共有1个元素，第二列2个，以此类推。 $m_{7,2}$ 是下三角元素，故等价于求 $m_{2,7}$ 在数组中下标，则前6列元素个数为1,2,3,4,5,6第七列有两个元素，共计 $21 + 2 = 23$ 个元素，数组中第23个元素的下标是22，故选C

## 小试牛刀

【2021】二维数组A按行优先方式存储，每个元素占用1个存储单元。若元素A[0][0]的存储地址是100，A[3][3]的存储地址是220，则元素A[5][5]的存储地址是
A.295 B.300 C.301 D.306

## 小试牛刀

【2021】二维数组A按行优先方式存储, 每个元素占用1个存储单元。若元素A[0][0]的存储地址是100, A[3][3]的存储地址是220, 则元素A[5][5]的存储地址是
A.295 B.300 C.301 D.306

解析: 由A[0][0]和A[3][3]的存储地址, 第0,1,2,3行的元素个数之和为 $220 - 100 + 1 = 121$ (每个元素占用一个单元), 其中第0,1,2行元素个数均为最大列数n, 第三行元素个数是4, 则有 $3 n + 4 = 121, n = 39$ , 即一行有39个元素故A[5][5]是第 $5 * 39 + 6 = 201$ 个元素, 地址为 $100 + 201 - 1 = 300$ . 故选B

注1：A[0][0]是第一个元素，存放在地址100，A[0][1]是第二个元素，存放在地址101，简单的用第二个元素和第一个元素计算一下可以知道，元素个数=地址差+1，A[0][0]和A[0][1]共两个元素，2=101-100+1

注2：由注1反推可知，地址差+1=元素个数，地址=元素个数-1

---

<!-- 分块 08: p189-194 -->

## bok25 基礎 班、考研数据結構

## 树的定义

树(Tree)是n(n≥0)个节点的有限集，它或为空树(n=0)，或为非空树。

对于非空树T:

(1)有且仅有一个称之为根的节点;

(2)除根节点以外的其余节点可分为 $m (m > 0)$ 个互不相交的有限集T1, T2, ..., Tm，其中每一个集合本身又是一棵树，并且称为根的子树(SubTree)。

![](images/p08_128bd3339f7e845e73be0baa9918296e9984442593844d5b1f966ea3d8aee78d.jpg)  
一对多的关系

树的结构定义是一个递归的定义，即在树的定义中又用到树的定义，它道出了树的固有特性。

## 术语解释

1. 节点：树中的一个独立单元，包含数据+指向子树分支

2. 节点的度: 拥有子树的个数

3.树的度：各节点的度的最大值

4.叶子：度为0的节点，也叫终端节点

5.非终端节点：度不为0的节点。

除了根节点外，非终端节点也称为内部节点

6. 双亲和孩子：节点的子树称为孩子

该节点为相应孩子的双亲

7.兄弟：同一个双亲的孩子之间互称兄弟

8.祖先：从根到该节点所经分支上的所有节点

9. 子孙：以某节点为根的子树中的任一节点都为该节点的子孙

10.层次：从根开始，根为第一层，根的孩子为第二层……

11.堂兄弟：双亲在同一层的互为堂兄弟

12.树的深度：树的最大层次为树的深度

![](images/p08_731701b326169083b7ac025871801b431e3a60798886396b3409435a63becc16.jpg)  
由两棵树组成的森林

13.森林：互不相交的树的集合，对树中每个节点而言，其子树的集合即为森林。

## 二叉树

二叉树(Binary Tree)是 $n(n \geq 0)$ 个节点所构成的集合，它或为空树(n = 0)，或为非空树。

对于非空树 $T$ :

(1)有且仅有一个称之为根的节点;

(2)除根节点以外的其余节点分为两个互不相交的子集 $T_{1}$ 和 $T_{2}$ , 分别称为 $T$ 的左子树和右子树, 且 $T_{1}$ 和 $T_{2}$ 本身又都是二叉树。

二叉树与树一样具有递归性质，二叉树与树的区别主要有以下两点：

(1)二叉树每个节点至多只有两个孩子(二叉树中不存在度大于2的节点);

(2)二叉树的子树有左右之分，其次序不能任意颠倒。

![](images/p08_e808bde2f5432273fa6cc7ab99aa0057e0af6b4cfb25f164e2d091b581d4643f.jpg)

![](images/p08_840589173102bd3db70ef0a0a3dceadcf611d63cf0bcacb366c4760948ed289e.jpg)  
三个节点的二叉树可能的形态

![](images/p08_431f93b76c485084722ef1095b0c04df59f7b48dc96a976361ce9bd70315fd65.jpg)

## 二叉树

二叉树：每个节点最多两个孩子

![](images/p08_b03c21751ad677056b379eb5ac26f06d4704d2461f62332e8b7d8c2bcc3de775.jpg)

![](images/p08_fd54903499bbbafacd22dde89d0e44198e97d8ff36601a0a9c1e20a802781d82.jpg)

度为2的树：至少有一个节点度为2，且各节点最大度为2

![](images/p08_26ce79f5e77f05b957d33e637940716df6c5e75a4f2316eae8b86a827630578f.jpg)

![](images/p08_7c505fdacd5fdc763f5d77db3388e52e6755aa131f82abe90f5b28bc4390e98c.jpg)

![](images/p08_3cb87b4d889f04d3184443119111b767eff480a2ba5253c2d182749cf3c84d97.jpg)

![](images/p08_7f9414fc164828eb9b5b601944a955eeda75b55897115d8bbeacf373bf3968b4.jpg)

二叉树

![](images/p08_10f7e806e9fa20a31533f4291d13d6bc61dc5b64244ca5c6c1096730c170e445.jpg)

度为2的树

![](images/p08_0c90b008274b7c8791ca74df748e2c396c5f7f82ac76acb2e8c0001cf4b12a61.jpg)

二叉树

![](images/p08_36837859cd1bc7a3a9e9887424c2f7608b3b28afa101f093c7ac8b7cd5fd9a35.jpg)

度为2的树

![](images/p08_c444f3d085914021c6bf3bbd82afbcd6322cb25262aaf5c72d75e568bdca2094.jpg)

二叉树

![](images/p08_a1a2e5ed36b5f7d36cb5805dfc2896fc8ed8abd29a5ab18ff70a9ba4f09d9263.jpg)

度为2的树

![](images/p08_5080f6d4a2ee05d905ac6084070ff98cd33491144204cf593bc45ebbb80f21cc.jpg)

![](images/p08_2ec005d0326c560f7020b3d26f63223e5a5a1215e2c987a3b121a32e980e7fca.jpg)

二叉树

度为2的树

二叉树

![](images/p08_8d276302d65550a1802dad1ec9ff7f887237764e28e7adb80c62b5c791a72b8c.jpg)

二叉树

![](images/p08_baecd6a75574f5445c357f1112f6c00b4463eef808d42fb12fa6408d2ec242bc.jpg)

度为2的树

![](images/p08_b794e2c5983dec20e7ef3bf3ac87e20d806ea9f43be9231caa2adc30e5badc87.jpg)

![](images/p08_8dd960cc6f8d7ab445ea6fa346bbc21c790eb10a8aee1b9b5705fab5844e0483.jpg)

度为2的树

![](images/p08_f9344651c5bed05b9cc1c40c8299e7c611ec6dc92b1499742cf9b6699699c718.jpg)

三叉树

![](images/p08_83cabc0b2b0706a0907402df9a4feaf39fd8199e80a0de4529c54ad3b7e94a7b.jpg)

度为3的树

![](images/p08_fa3821568dc07af584a32e431cdd5ae35d9ecfc4b1b275283c7524c5958e588a.jpg)

## 树的性质

1. 树的结点数 $n$ 等于所有结点的度数之和加一

2.度为m的树中第i层上至多有 $m^{i-1}$ 个结点

3.高度为h的m叉树至多有 $(m^{h}-1)/(m-1)$ 个结点

4.度为m、具有n个结点的树最小高度h为「logm(n(m-1)+1)」

5.度为m、具有n个结点的树最大高度h为n-m+1

---

<!-- 分块 09: p195-219 -->

## bok25 基礎 班、考研数据結構

## 二叉树的性质

1. 在二叉树第i层上至多有 $2^{i-1}$ （ $i \geq 1$ ）个节点

2. 深度为 $k$ 的二叉树至多有 $2^{k} - 1 (k \geq 1)$ 个节点

3.对任何一棵二叉树T，如果其终端节点数为 $n_{0}$ ，度为2的节点数为 $n_{2}$ ，则 $n_{0}=n_{2}+1$

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
证明过程: 已知: 节点数量=度数和+1 (点比边多1)
节点数量=度为0节点数+度为1节点数+度为2节点数
度数和=0*度为0节点数+1*度为1节点数+2*度为2节点数
即 $n_{0}+n_{1}+n_{2}=0*n_{0}+1*n_{1}+2*n_{2}$ 
化简得 $n_{0}=n_{2}+1$
</div>

![](images/p09_f6c9d1c3630b903af68b6b470e96071f7aa56b72f0830ce1c7cefbf59a1303d1.jpg)  
此例为5点4边节点5，度数和4

## 特殊形态的二叉树

1. 满二叉树：深度为 $k$ 且含有 $2^{k} - 1$ 个节点的二叉树（即在深度 $k$ 塞下最多节点）

2. 完全二叉树：深度为k的、有n个节点的二叉树，当且仅当其每一个节点都与深度为k的满二叉树中编号从1至n的节点一一对应时，称之为完全二叉树。

(即同深度满二叉树，或者最下层从右往左删除节点以后的满二叉树)

![](images/p09_c1e88e7b5dc921390e4e6c393a87c70ec3865dca7ff1087039bda55b28b1a4b7.jpg)

不是完全二叉树！如果把虚线部分补齐，那就是完全二叉树

## 完全二叉树的性质

1的右孩子是 $2 \mathrm{i} + 1 = 3$

1.叶子结点只可能在层次最大的两层出现

2. 对任一节点, 若其右分支下的子孙的最大层次为 1 , 则其左分支下的子孙的最大层次必为 1 或 1+1

2的右孩子是 $2i+1=5$

3.具有 $n$ 个节点的完全二叉树的深度为 $\lfloor \log_2 n \rfloor + 1$

![](images/p09_691a5ce93455fcb4ef08e5b65ae44b8c928d2870717649a8ef4f9cea84cbfd6d.jpg)

4. 如果对一棵有 $n$ 个节点的完全二叉树(其深度为 $\lfloor \log_2 n \rfloor + 1$ ) 的节点按层序编号(从第1层到第 $\lfloor \log_2 n \rfloor + 1$ 层, 每层从左到右), 则对任一节点 $i (1 \leq i \leq n)$ , 以下结论成立。

![](images/p09_56c515aec224639528806feaf644c3e8c97977867a8412cb33ef0479173e0f77.jpg)

3,4,5的右孩子是 $2 \mathrm{i} + 1 > 5$ , 不存在

(1)如果 $i = 1$ , 则节点 $i$ 是二叉树的根, 无双亲; 如果 $i > 1$ , 则其双亲PARENT(i)是节点 $\lfloor i / 2 \rfloor$ 。

(2)如果 $2 \mathrm{i} > \mathrm{n}$ , 则节点i无左孩子(节点i为叶子节点);否则其左孩子LCHILD(i)是节点2i。

(3)如果 $2 \mathrm{i} + 1 > n$ ，则节点i无右孩子；否则其右孩子RCHILD(i)是节点 $2 \mathrm{i} + 1$ 。

## 二叉树的存储结构

## 顺序存储

//---- 二叉树的顺序存储表示 ----

#define MAXTSIZE 100

//二叉树的最大节点数

typedef TElemType SqBiTree[MAXTSIZE]; //0号单元存储根节点
SqBiTree bt ;

顺序存储只适用于完全二叉树

在最坏的情况下，一个深度为k且只有k个节点的单支树(树中不存在度为2的节点)却需要长度为 $2^{k} - 1$ 的一维数组。这造成了存储空间的极大浪费，所以对于一般二叉树，更适合采取链式存储结构

## 二叉树的存储结构

链式存储

最少需要包含三个域：数据域、左指针域、右指针域——二叉链表

//-- -- -- -二叉树的二叉链表存储表示

typedef struct BiTNode{

struct BiTNode \*lchild,\*rchild; //左右孩子指针
}BiTNode,\*BiTree;

## 二叉树的存储结构

链式存储

最少需要包含三个域：数据域、左指针域、右指针域——二叉链表

二叉树的二叉链表存储表示

typedef struct BiTNode{

TElemType data;

//节点数据域

struct BiTNode \*lchild,\*rchild; //左右孩子指针
}BiTNode,\*BiTree;

lchild

data

rchild

lchild

1

rchild

lchild

2

rchild

lchild

rchild

lchild

4

rchild

lchild

5

rchild

lchild

6

rchild

![](images/p09_307bda87d73ebeb0d28ff66196d781c22cb60364ef12ec95222c3fb9e07a65c1.jpg)

## 二叉树的存储结构 链式存储

最少需要包含三个域：数据域、左指针域、右指针域——二叉链表

在二叉链表的基础上还可以再添加一个指向双亲节点的指针域，成为三叉链表

<table><tr><td>lchild</td><td>data</td><td>parent</td><td>rchild</td></tr></table>

![](images/p09_93a32cba1a3c1958de914acd9d0871f21eb91112bc033c5adf74c49e4a9cca72.jpg)

![](images/p09_5e5ad9e1200a96240556b7816ecb2b7e306c4e34888462074a849f2dba2ec10d.jpg)

## 遍历二叉树

按某条搜索路径巡访树中每个节点，使得每个节点均被访问一次，而且仅被访问一次遍历二叉树
遍历二叉树是指按某条搜索路径巡访树中每个节点，使得每个节点均被访问一次，而且仅被访问一次先序遍历部分 根左右
NLR

```txt
void PreOrderTraverse(BiTree T)
{// 先序遍历二叉树 T 的递归算法
    if(T) { //若二叉树非空
    cout<<T-> data; //访问根节点
    PreOrderTraverse(T->lchild); //先序遍历左子树
    PreOrderTraverse(T->rchild); }//先序遍历右子树
}
```

![](images/p09_fb516bead9b064f1dbc98a1049b46b83d87e26c4613bcd2e198015449844097e.jpg)

## 遍历二叉树 遍历二叉树是指按某条搜索路径巡访树中每个节点，使得每个节点均被访问一次，而且仅被访问一次

## 总结

```c
void PreOrderTraverse(BiTree T)
{// 先序遍历二叉树 T 的递归算法
    if(T) { //若二叉树非空
    cout<<T->data; //访问根节点
    PreOrderTraverse(T->lchild); //先序遍历左子树
    PreOrderTraverse(T->rchild); } //先序遍历右子树
}
```

规律1.第一次经过某个节点时就输出它。输出后，就去访问它的左孩子。

规律2.访问左孩子的过程中如果访问到空，则按照访问路径退回，每退回一个输出过的节点，如果该节点的右孩子还没有被访问，就去访问它的右孩子。

规律3.访问右孩子的过程中如果访问到空，则按照访问路径退回到上一个节点。

规律4.第三次经过某个节点时（即该节点的左右孩子都已输出），代表该节点已处理完毕，按照访问路径退回到上一个节点。

![](images/p09_5021c0ad679d630582dc2480d8586b195eb3f6193494e865dc4b939621372a5e.jpg)

输出序列: A B D C E F

遍历二叉树 遍历二叉树是指按某条搜索路径巡访树中每个节点，使得每个节点均被访问一次，而且仅被访问一次先序遍历序列 根左右 中序遍历部分 A B D C E F NLR

```c
void InOrderTraverse(BiTree T)
{// 中序遍历二叉树 T 的递归算法
    if(T) { //若二叉树非空
    InOrderTraverse(T->lchild); //中序遍历左子树
    cout<<T->data; //访问根节点
    InOrderTraverse(T->rchild);} //中序遍历右子树
}
```

![](images/p09_2c3bd27db26865d8c644ef0f4f631eb0bc9843d99df19baee1a99af97ce97e4c.jpg)

中序遍历输出序列: BDAECF

递归栈

遍历二叉树 遍历二叉树是指按某条搜索路径巡访树中每个节点，使得每个节点均被访问一次，而且仅被访问一次先序遍历序列 根左右 A B D C E F NLR

中序遍历序列 左根右
BDAECF LNR

以NLR的顺序依次遍历二叉树，得到了先序遍历序列遍历二叉树 遍历二叉树是指按某条搜索路径巡访树中每个节点，使得每个节点均被访问一次，而且仅被访问一次先序遍历序列 根左右 中序遍历序列 左根右 A B D C E F NLR B D A E C F LNR

![](images/p09_280fa95b06a561c6e489c73f087e69e76b5e82c5b852a542de65d4466ad0033c.jpg)

<table><tr><td>遍历二叉树</td><td>遍历二叉树是指按某条搜索路径巡访树中每个节点,使得每个节点均被访问一次,而且仅被访问一次先序遍历序列 根左右 中序遍历序列 左根右 A B D C E F NLR B D A E C F LNR</td><td>后序遍历部分 左右根 LRN</td></tr><tr><td>void PostOrderTraverse(BiTree T)</td><td></td><td></td></tr><tr><td>{// 后序遍历二叉树 T 的递归算法</td><td></td><td></td></tr><tr><td>if(T) { //若二叉树非空</td><td></td><td></td></tr><tr><td>PostOrderTraverse(T -&gt; lchild);//后序遍历左子树</td><td></td><td></td></tr><tr><td>PostOrderTraverse(T -&gt; rchild);}//后序遍历右子树</td><td></td><td></td></tr><tr><td>cout&lt;&lt;T-&gt; data; //访问根节点</td><td></td><td></td></tr><tr><td>}</td><td></td><td><img src="images/p09_b632c8b37c4ee274fe28efa3a9243fd5e5afc83911f1873c08522fc07e97d427.jpg"/></td></tr></table>

后序遍历序列 左右根
DBEFCA LRN

以LRN的顺序依次遍历二叉树，得到了先序遍历序列

![](images/p09_c6f4652f61c3df06b8967251c9cb4cc2d4fadef4e915ad1d20ea3758c01ce036.jpg)

## 遍历二叉树

遍历二叉树是指按某条搜索路径巡访树中每个节点，使得每个节点均被访问一次，而且仅被访问一次

![](images/p09_ceb1b02fa5b7b434172c8761f1a37790e570852e9a4a5d25fbb421ceecf51d5a.jpg)

先序遍历序列 根左右 A B D C E F N L R

中序遍历序列 左根右
BDAECF LNR
后序遍历序列 左右根
DBEFCA LRN

## 遍历二叉树代码再回顾

遍历二叉树是指按某条搜索路径巡访树中每个节点，使得每个节点均被访问一次，而且仅被访问一次

<table><tr><td>先序遍历根左右NLR</td><td>中序遍历左根右LNR</td><td>后序遍历左右根LRN</td><td></td><td></td><td></td></tr><tr><td colspan="2">void PreOrderTraverse(BiTree T) { // 先序遍历二叉树 T 的递归算法 if(T)//若二叉树非空 { cout&lt;</td><td rowspan="2" colspan="2">void InOrderTraverse(BiTree T) { // 中序遍历二叉树 T 的递归算法 if(T)//若二叉树非空 { InOrderTraverse(T-&gt;lchild); // 中序遍历左子树 cout&lt;</td><td rowspan="2" colspan="2">void PostOrderTraverse(BiTree T) { // 后序遍历二叉树 T 的递归算法 if(T)//若二叉树非空 { PostOrderTraverse(T-&gt;lchild); // 后序遍历左子树 PostOrderTraverse(T-&gt;rchild); // 后序遍历右子树 cout&lt;</td></tr><tr><td colspan="2">PreOrderTraverse(T-&gt;lchild); // 先序遍历左子树 PreOrderTraverse(T-&gt;rchild); // 先序遍历右子树 }</td></tr></table>

## 遍历二叉树

遍历二叉树是指按某条搜索路径巡访树中每个节点，使得每个节点均被访问一次，而且仅被访问一次

层次遍历：按照第一层，第二层...这样的顺序遍历所有节点

遍历二叉树 代码运行模拟
层次遍历：按照第一层，第二层...这样的顺序遍历所有节点

```c
void LevelOrder(BiTree T){
//以层为顺序遍历树
InitQueue(Q); //初始化辅助队列
BiTree p;
EnQueue(Q,T); //将根节点入队
while(!IsEmpty(Q)){ //队列不空则循环
DeQueue(Q,p); //队头结点出队
visit(p); //访问出队节点
if(p->lchild!=NULL)
    EnQueue(Q,p->lchild); //左孩子不空，则左孩子入队
if(p->rchild!=NULL)
EnQueue(Q,p->rchild); //右孩子不空，则右孩子入队
}
```

![](images/p09_5e8e47b0739edc677fac48120cad079c824674026b2254c04ae1c1d1f8dad141.jpg)

```c
遍历二叉树 代码运行模拟
层次遍历：按照第一层，第二层...这样的顺序遍历所有节点

void LevelOrder(BiTree T){ 传入树根节点A
//以层为顺序遍历树
InitQueue(Q); //初始化辅助队列
BiTree p;
EnQueue(Q,T); //将根节点入队A节点入队
while(!IsEmpty(Q)) { //队列不空则循环 循环进入条件不满足，
DeQueue(Q,p); //队头结点出队 不再进入循环
visit(p); //访问出队节点
if(p->lchild!=NULL)
EnQueue(Q,p->lchild); //左孩子不空，则左孩子入队
if(p->rchild!=NULL)
EnQueue(Q,p->rchild); //右孩子不空，则右孩子入队
}
}

节点A 节点B 节点C 节点D 节点E 节点F
p
队头 辅助队列
```

![](images/p09_cfcf70249266fe2b217b574688aded9321d1ca9d7143882e8112a1e0dc52c69c.jpg)

层序遍历序列: A B C D E F

遍历二叉树代码运行模拟层次遍历：按照第一层，第二层...这样的顺序遍历所有节点

![](images/p09_80e0d94d305dd80e9d0cfd1e657333aa63111b320a22d52a0ce7321bb6504259.jpg)

层序遍历序列: A B C D E F

节点A

节点B

节点C

节点D

节点E

节点F

## 由遍历序列确认二叉树

已知前序遍历序列，中序遍历序列，后序遍历序列中的任意一个的时候是无法确定一棵二叉树的但已知中序遍历序列+其他三种遍历序列的任意一种，即可确定唯一的一棵二叉树

那么怎样才能求出来呢？

先序遍历输出序列:1 2 4 3 5 6

先序遍历：根左右

中序遍历输出序列:2 4 1 5 3 6

中序遍历：左根右

![](images/p09_0c61e2aee837185a2edabddb0803aa6f1b9698df5fc40f8451d9157aaf57f80b.jpg)

## 由遍历序列确认二叉树

先序遍历输出序列:1 2 4 3 5 6

先序遍历：根左右

最后再来看536，从先序仍能看出3为根，56为孩子

左

右

![](images/p09_5410d916a2073f54acb212363890d2ba76b871f395476e4f453bde3500350628.jpg)

## 中序遍历输出序列 241536

中序遍历：左根右

536对应的左根右有三种可能

53为左子树，6为根

536 左根右

5为根，36为右子树

536
左根右

5为左子树，3为根，6为右子树

536
左根右

其中只有5,3,6分别为左、根、右满足3为根

## 小试牛刀

(2011) 一棵二叉树的前序遍历序列和后序遍历序列分别为1,2,3,4和4,3,2,1，该二叉树的中序遍历序列不会是（）
A.1,2,3,4 
B.2,3,4,1 
C.3,2,4,1 
D.4,3,2,1

## 小试牛刀

(2011) 一棵二叉树的前序遍历序列和后序遍历序列分别为1,2,3,4和4,3,2,1，该二叉树的中序遍历序列不会是（）
A.1,2,3,4 
B.2,3,4,1 
C.3,2,4,1 
D.4,3,2,1

对于A，如果前序遍历序列和中序遍历序列都是1,2,3,4

![](images/p09_0be0b47b67a74b2770f29cb0db0db471494201a429de6b3243c81e4041118230.jpg)

前序: 根左右
1 2 3 4

中序: 左根右
1 2 3 4

该树的前序遍历序列1,2,3,4  
中序遍历序列1,2,3,4  
后序遍历序列是4,3,2,1，A不符合题意，排除

---

<!-- 分块 10: p220-228 -->

## bok25 基礎 班、考研数据結構

## 遍历的本质

## 遍历可以以一定规则将二叉树的节点排列成一个线性序列

本质

对一个非线性结构进行线性化操作，使除第一个和最后一个节点外的所有节点在这些线性序列中有且仅有一个直接前驱和直接后继

## 线索二叉树

对于这样的二叉树：

![](images/p10_adf666e0a3de3d501c6457d7b830070ee9a04a6686b3ba5558eb16dfae30f59e.jpg)

先序遍历输出序列: 124356

中序遍历输出序列: 241

![](images/p10_cf399ecec5d542dcaa9061ecffe6bcc0f2c574fac65aea507c3eeb05cdfe10ab.jpg)

后序遍历输出序列: 425631

是否可以直接看着树说出中序遍历下6的前驱？

常规做法：做一次中序遍历

线索二叉树：利用节点两个孩子的空位存储遍历顺序信息

## 线索二叉树

如果节点有左子树，lchild指向左孩子；否则指向其前驱  
如果节点有右子树，rchild指向右孩子；否则指向其后继

<table><tr><td>lchild</td><td>LTag</td><td>data</td><td>RTag</td><td>rchild</td></tr></table>

LTag=0, lchild域指示节点的左孩子

LTag=1，lchild域指示的是前驱

RTag=0, rchild域指示节点的右孩子

RTag=1, rchild域指示的是后继

构造线索二叉树 以中序线索二叉树为例

# 线索化就是在遍历的过程中修改空指针

思考：线索二叉树是逻辑结构还是物理结构？

## 构造线索二叉树 以中序线索二叉树为例

【注】初始pre=NULL

## 中序线索化以节点p为根的树

```txt
void InThreading(BiThrTree p)
{//pre 是全局变量，初始化时其右孩子指针为空，便于在树的最左点开始建线索
    if(p)
    {
    InThreading(p->lchild);    //左子树递归线索化
    if(!p->lchild)    //p的左孩子为空
    {
    p->LTag=1;    //给p加上左线索
    p->lchild=pre;    //p的左孩子指针指向pre（前驱）
    }
    else p->LTag=0;
    if(!pre->rchild)    //pre的右孩子为空
    {
    pre->RTag=1;    //给pre加上右线索
    pre->rchild=p;    //pre的右孩子指针指向p（后继）
    }
    else pre->RTag=0;
    pre=p;    //保持pre指向p
    InThreading(p->rchild); //右子树递归线索化
}
```

![](images/p10_b4e063bf76951d13b5a09478094bd056ec1398a9e127ea344896d438fe7c798e.jpg)

if(a)表示a为真则执行if循环

if(!a)表示a不为真则执行if循环

## 构造线索二叉树 以中序线索二叉树为例

## 中序线索化以节点p为根的树

```txt
void InThreading(BiThrTree p)
{//pre 是全局变量，初始化时其右孩子指针为空，便于在树的最左点开始建线索
    if(p)
    {
    InThreading(p->lchild);    //左子树递归线索化
    if(!p->lchild)    //p的左孩子为空
    {
    p->LTag=1;    //给p加上左线索
    p->lchild=pre;    //p的左孩子指针指向pre（前驱）
    }
    else p->LTag=0;
    if(!pre->rchild)    //pre的右孩子为空
    {
    pre->RTag=1;    //给pre加上右线索
    pre->rchild=p;    //pre的右孩子指针指向p（后继）
    }
    else pre->RTag=0;
    pre=p;    //保持pre指向p
    InThreading(p->rchild); //右子树递归线索化
}
```

![](images/p10_9895a08362ef0775e8525cc090d50cd202f7fcfdec87342feccfaef65ee12f26.jpg)

## 构造线索二叉树 以中序线索二叉树为例

## 中序线索化以节点p为根的树

```c
void InThreading(BiThrTree p)
{//pre 是全局变量，初始化时其右孩子指针为空，便于在树的最左点开始建线索
if(p)
{
    InThreading(p->lchild); //左子树递归线索化
    if(!p->lchild) //p的左孩子为空
    {
    p->LTag=1; //给p加上左线索
    p->lchild=pre; //p的左孩子指针指向pre（前驱）
    }
    else p->LTag=0;
    if(!pre->rchild) //pre的右孩子为空
    {
    pre->RTag=1; //给pre加上右线索
    pre->rchild=p; //pre的右孩子指针指向p（后继）
    }
    else pre->RTag=0;
    pre=p; //保持pre指向p
    InThreading(p->rchild); //右子树递归线索化
}
```

![](images/p10_1a8bfab2eeb6562e60ca010d32c2012bae5d558bce81f71685a85848736fd072.jpg)

## 构造线索二叉树 以中序线索二叉树为例

## 代码解构

\- 访问p的左孩子

\- 如果左孩子为空，对左孩子指针进行前驱线索化

\- 如果前驱pre的右孩子为空，对前驱右孩子指针进行后继线索化

\- pre追上p

\- 访问p的右孩子

---

<!-- 分块 11: p229-241 -->

## bok25 基礎 班、考研数据結構

树的存储常用的三种存储结构

1. 双亲表示法

2. 孩子表示法

3.孩子兄弟表示法

## 树的存储 常用的三种存储结构 1. 双亲表示法

以一组连续的存储单元存储树的节点

优点：寻找双亲方便  
缺点：寻找孩子需要遍历整个结构

![](images/p11_9e059a518c7ca2c9f7a209cd1bc9cf1750bf1c6d90fa2642e124c3e0606a7b4a.jpg)  
一棵平平无奇树

<table><tr><td>数组下标</td><td>对应节点</td><td>存储内容</td></tr><tr><td>0</td><td>R</td><td>-1</td></tr><tr><td>1</td><td>A</td><td>0</td></tr><tr><td>2</td><td>B</td><td>0</td></tr><tr><td>3</td><td>C</td><td>0</td></tr><tr><td>4</td><td>D</td><td>1</td></tr><tr><td>5</td><td>E</td><td>1</td></tr><tr><td>6</td><td>F</td><td>3</td></tr><tr><td>7</td><td>G</td><td>6</td></tr><tr><td>8</td><td>H</td><td>6</td></tr><tr><td>9</td><td>J</td><td>6</td></tr></table>

对应数组

## 树的存储 常用的三种储结构 2. 孩子表示法

![](images/p11_11b75f88f48225f0bf77ae14cadefc06949d49c66f75e20716739c5bc4829f2a.jpg)  
还是一棵平平无奇树

## 树的存储 常用的三种储结构 2. 孩子表示法

![](images/p11_abbf4c4772d8ce0fc6c941b8b82eda5314e03d30435968961175157d211bfa79.jpg)  
还是一棵平平无奇树

## 树的存储 常用的三种储结构 2. 孩子表示法

将每个节点的孩子视为以单链表存储的线性表，而n个节点又组成另一个基于顺序表的线性表

优点：寻找孩子方便  
缺点：寻找双亲需要遍历  
整个结构

![](images/p11_5a881330d659a569f945881417933a12c3fd80e840fcc6795667662fcd91d6c1.jpg)  
还是一棵平平无奇树

<table><tr><td>0</td><td>R</td><td>1</td><td>2</td><td>3</td></tr><tr><td>1</td><td>A</td><td>4</td><td>5</td><td></td></tr><tr><td>2</td><td>B</td><td></td><td></td><td></td></tr><tr><td>3</td><td>C</td><td>6</td><td></td><td></td></tr><tr><td>4</td><td>D</td><td></td><td></td><td></td></tr><tr><td>5</td><td>E</td><td></td><td></td><td></td></tr><tr><td>6</td><td>F</td><td>7</td><td>8</td><td>9</td></tr><tr><td>7</td><td>G</td><td></td><td></td><td></td></tr><tr><td>8</td><td>H</td><td></td><td></td><td></td></tr><tr><td>9</td><td>J</td><td></td><td></td><td></td></tr></table>

## 树的存储 常用的三种储结构 3.孩子兄弟表示法

对树的每个节点，按照“左孩子右兄弟”的原则转换为二叉树

从根节点开始，对原树的每个节点孩子作为二叉树的左孩子兄弟作为二叉树的右孩子

![](images/p11_37458cc789335222bc530faed2d6b2035864acb58cd92b6891de750770430a73.jpg)

还是一棵平平无奇树

转换出来的二叉树

![](images/p11_c337e0168dc6cdd1a6f8bd18915b0a1c30e78166a275665514d50316dfbad49a.jpg)

FG是父子关系G作为左孩子

GH是兄弟关系H作为G的右孩子

HJ是兄弟关系J作为H的右孩子

## 森林与二叉树的转换 1. 森林转二叉树

STEP1.

将森林中的每棵树都转换成二叉树

STEP2.

将森林中的第二棵树根视为第一棵树根的右兄弟，将森林中的第三棵树根视为第二棵树根的右兄弟…以此类推

![](images/p11_0e54b6ad7aa58cc9f6de3679fd2c2a310cc377981771a85575ed7c333dcdc62f.jpg)  
树1

![](images/p11_8b87a569b8f8a9634d479109a547c5b372d31b79bfc97bae72ca038b20abfcbf.jpg)  
树2

![](images/p11_916cf09e28c8d69a53a17571117c398f568aab78656ef5521a7d32a1922ae333.jpg)  
树3

## 将树之间彼此按顺序视为兄弟

平平无奇森林  
![](images/p11_482e61785b22d1f6d89553cc7198698b8c2edc2aca94af15a59ac993d7c81116.jpg)

## 森林与二叉树的转换 2.二叉树转森林

STEP1.

将二叉树根节点与其沿右分支搜索到的所有右

孩子之间的连线抹掉，使之变成多棵二叉树

STEP2.

将多棵二叉树分别还原成树

![](images/p11_ef978d19d45a7b104616c6815d9726361f6e92c68d1ae1b157825c947dfa684d.jpg)

![](images/p11_64df8a573db8727c5384be69d4de34a925097989448922d2afd4096c75d6cbea.jpg)

![](images/p11_55cbef845572456b23bb30fd113886b57cae7165609cf0e49b458fc377de76eb.jpg)

## 树和森林的遍历 1. 树的遍历

## 先根遍历

先访问根

再依次遍历根的每颗子树

![](images/p11_9c2aabc6eda415ced41c44b7a7d2352eae8d0542000c56af91e3c50a5368509c.jpg)

## 后根遍历

先依次遍历根的每颗子树再访问根

![](images/p11_118724be08cc9764490b7d7f38d636e03526e625620de7b715e8a048116fad90.jpg)

## 树和森林的遍历 1. 树的遍历

## 先根遍历

先访问根再依次遍历根的每颗子树

![](images/p11_637b62a584c6598175223c1a876eb3ca0550398a78dfa7e3ed7686d4ae29025e.jpg)

先根遍历序列:RADEBCFGHJ

后根遍历

先依次遍历根的每颗子树再访问根

![](images/p11_26dbbbd1afd7be0f79a78ae0b62ba634811ccac133b498f311ae828dc3dce445.jpg)

后根遍历序列：DEABGHJFCR

## 树和森林的遍历 2. 森林的遍历

## 先序遍历

访问森林中第一棵树的根节点
先序遍历第一棵树的根节点的子树森林
先序遍历除去第一棵树之后剩余的树构成的森林

![](images/p11_416d5990a9f24193a10b5816a632fa602bd399942fc5f7c5ac37f5a4fc13235d.jpg)

![](images/p11_4a8dd280cc7fe2b1c2c52c73017e6a967b827d5dda2003a590680b1c9f1a2786.jpg)

森林

![](images/p11_77a4c64df56f1ce715939fd48bba0d674959a10036ce28debf2725490a0dafe2.jpg)  
先序遍历序列: ABCDEFGHIJ

## 中（后）序遍历

中序遍历第一棵树的根节点的子树森林访问森林中第一棵树的根节点中序遍历除去第一棵树之后剩余的树构成的森林

![](images/p11_21f354a8aef2d58bb0279437fcfc6737a3d9cec14b12da6ea5869949ba610ae3.jpg)

![](images/p11_6743b31d9b7adc36fa108497454f5f0824b2b4850fbac66ae75f75f44aa299be.jpg)

森林

![](images/p11_8fffa5eb39af475db8e90caf36a92d455a4b3b7dbcdf15fe22676f64b305f5a7.jpg)  
中（后）序遍历序列：BCDAFEHJIG

## 树和森林的遍历 3. 树、二叉树与森林的遍历对应关系

<table><tr><td>树</td><td>二叉树</td><td>森林</td></tr><tr><td>先根遍历</td><td>先序遍历</td><td>先序遍历</td></tr><tr><td>后根遍历</td><td>中序遍历</td><td>中/后序遍历</td></tr></table>

\*森林的中序遍历也可称后序遍历，说的是同一回事

---

<!-- 分块 12: p242-260 -->

## bok25 基礎 班、考研数据結構

## 树的应用： 哈夫曼树及其应用

## 哈夫曼树及其应用 概念学习

路径：从树中一个节点到另一个节点之间的分支构成这两个节点之间的路径。

路径长度：路径上的分支数目称作路径长度。树的路径长度：从树根到每一叶子节点的路径长度之和。

权：赋予某个实体的一个量，是对实体的某个或某些属性的数值化描述

节点的带权路径长度：从该节点到根之间的路径长度与节点上权值的乘积。

树的带权路径长度：树中所有叶子结点的带权路径长度之和，通常计作WPL。

$$
\mathrm{WPL} = \sum_ {k = 1} ^ {n} w _ {k} I _ {k}
$$

![](images/p12_55898969e4658e85895e9c67943aea69f4dbc4a7acb834274f9a85369f885065.jpg)

红色：权值黄色：节点带权路径长度

这棵树的带权路径长度为 $10 + 4 + 8 + 12 + 14 = 48$

## 哈夫曼树及其应用 概念学习

![](images/p12_ebbc1bcee0292f8643fd097426c3102d043a173e0f590d85e7ecb6d053ea3e86.jpg)  
带权路径长度：10+4+8+12+14=48

![](images/p12_ac4505ea76c4b3f18a853b098a74d75b88b66b74a551d637a23e42e132e4abc9.jpg)  
带权路径长度：10+3+6+12+14=45

![](images/p12_c7e5a6bcc78bc13aca47cc77cdf3376342d0fb2cfaa2ef9bacfaf04b8a5733de.jpg)  
15 带权路径长度: $4 + 3 + 15 + 12 + 14 = 48$

![](images/p12_7f7c30d4e63f16a864383c9d5ae3283d9fb8a95b14015f5163c33075d38182ed.jpg)

带权路径长度：10+3+6+12+14=45

## 哈夫曼树及其应用 概念学习

![](images/p12_9df3af3b1edbae1942e5616d8ddac6cead91c7fcbdec364424a5098ab4ded4bd.jpg)  
带权路径长度： $10 + 4 + 8 + 12 + 14 = 48$

![](images/p12_d0b82bb4bc1337ee101d380bc02a76911dfe59cbf4a903c6f66df129ceaca274.jpg)

## 拥有最小树带权路径长度的二叉树即为哈夫曼树

## 哈夫曼树及其应用 概念学习

![](images/p12_0512957b6c6f9820db2da896efcc16ccc97502242528c52ec7afa32e3f63b0f0.jpg)  
带权路径长度：10+3+6+12+14=45

WPL计算：

方法一：公式 $WPL = \sum_{k=1}^{n} w_k I_k$

方法二：WPL=非叶节点权值之和

## 哈夫曼树及其应用 如何构造一颗哈夫曼树

1. 根据给定的n个权值{w1, w2, ..., wn}, 构造n棵只有根节点的二叉树, 这n棵二叉树构成森林F

2. 在森林F中选取两棵根节点的权值最小的树作为左右子树构造一颗新的二叉树，且置新的二叉树的根节点的权值为其左、右子树上根节点的权值之和

3.在森林F中删除这两棵树，同时将新得到的二叉树加入F中

4. 重复2和3，直到F只含一颗树为止。这棵树即为哈夫曼树

## 哈夫曼树及其应用 如何构造一棵哈夫曼树

1.根据给定的n个权值{w1, w2, ..., wn}, 构造n棵只有根节点的二叉树, 这n棵二叉树构成森林F

2. 在森林F中选取两棵根节点的权值最小的树作为左右子树构造一颗新的二叉树，且置新的二叉树的根节点的权值为其左、右子树上根节点的权值之和

3.在森林F中删除这两棵树，同时将新得到的二叉树加入F中

4. 重复2和3，直到F只含一颗树为止。这棵树即为哈夫曼树

1

2

5

6

7

假设初始有五节点，请构造哈夫曼树

## 哈夫曼树及其应用 如何构造一棵哈夫曼树

1.根据给定的n个权值{w1, w2, ..., wn}, 构造n棵只有根节点的二叉树, 这n棵二叉树构成森林F

2. 在森林F中选取两棵根节点的权值最小的树作为左右子树构造一颗新的二叉树，且置新的二叉树的根节点的权值为其左、右子树上根节点的权值之和

3. 在森林F中删除这两棵树，同时将新得到的二叉树加入F中
4. 重复2和3，直到F只含一颗树为止。这棵树即为哈夫曼树哈夫曼树及其应用 如何构造一棵哈夫曼树 练一练

![](images/p12_173d8ef7f6d4862b8125bc57ebe4402fe06693c91d0b743dba6065738a9bd81d.jpg)  
哈夫曼树构造完成  
假设初始有五节点，请构造哈夫曼树

10

12

16

21

30

假设初始有五节点，请构造哈夫曼树

哈夫曼树及其应用 如何构造一棵哈夫曼树 练一练

10

12

16

21

30

假设初始有五节点，请构造哈夫曼树

89

52

22

30

37

16

10

21

22

12

10

38

37

![](images/p12_fe6dd69aa245c3fa0a5ad37f9efa9d9480938706cdb69816426c3b5fc20ecfe6.jpg)

12

59

16

21

30

错误典例1

89

52

30

![](images/p12_5af60fd4ef274913f4cafa7b2fd19f6c1336e77b0d35ce4ce1b4ad10e76303d6.jpg)

22

10

37

16

21

正确答案

12

错误典例2

## 哈夫曼树及其应用 哈夫曼树的性质

1. 哈夫曼树的WPL最小

2. 若有n个节点，则在哈夫曼树的构造过程中，新建了n-1个节点，最终所得到的节点总数为2n-1。

3.由于哈夫曼树只有度为0和2的节点, 不存在度为1的节点, 即 $n = n 0 + n 2$ 。

4. 权值越小的节点离根越远。

## 哈夫曼树及其应用 哈夫曼树的性质 哈夫曼树的应用

权值越小的节点离根越远

利用这条性质保证出现最多的字符拥有最短的编码

## 哈夫曼树及其应用 哈夫曼树的性质 哈夫曼树的应用

权值越小的节点离根越远 利用这条性质保证出现最多的字符拥有最短的编码

对于AAABBC，请用0和1将字母编码，然后输出对应编码后的结果

方法一：

方法二：

编码方案: A: 100

编码方案: A: 1

B: 010

B: 01

C: 001

C: 001

AAABBCC转化为100100100010010001001

AAABBCC转化为1110101001001

# 哈夫曼树及其应用 哈夫曼树的性质 哈夫曼树的应用

权值越小的节点离根越远 利用这条性质保证出现最多的字符拥有最短的编码

对于AAABBC，请用0和1将字母编码，然后输出对应编码后的结果

方法一：

方法二：

编码方案: A: 100

编码方案: A: 1

B: 010

B: 01

C: 001

C: 001

方法一：AAABBCC转化为100100100010010001001

方法二：AAABBCC转化为1110101001001

第二种编码方案能得到短的多的结果，

让出现较多次数的字符拥有较短的编码的思想就是哈夫曼编码的思想

## 哈夫曼树及其应用哈夫曼树的应用——哈夫曼编码

前缀编码：任何一个编码都不是其他编码的前缀时，这种编码方案就被称为前缀编码

编码方案1: A编码为0

编码方案2: A编码为0

B编码为10

B编码为01

满足前缀编码要求，互不为前缀

不满足前缀编码要求，0是01的前缀

## 哈夫曼树及其应用哈夫曼树的应用——哈夫曼编码

在一串字符中，A出现了10次，B 12次，C 30次，D 16次，E 21次计算得到该哈夫曼树（前几页ppt中计算出的哈夫曼树）

![](images/p12_793ed1edb7f0a2d3256e0b81e3386ce3fb02bda4c4985be109cb4230b2cad868.jpg)

前缀编码：任何一个编码都不是其他编码的前缀时，这种编码方案就被称为前缀编码

## 哈夫曼树及其应用哈夫曼树的应用——哈夫曼编码

在一串字符中，A出现了10次，B 12次，C 30次，D 16次，E 21次计算得到该哈夫曼树（前几页ppt中计算出的哈夫曼树）

![](images/p12_b075d3724a9a84d02359dfaeb881fa4a96bd21e7129159d9153d09c4d880e200.jpg)

前缀编码：任何一个编码都不是其他编码的前缀时，这种编码方案就被称为前缀编码

## 哈夫曼树及其应用哈夫曼树的应用——哈夫曼编码

在一串字符中，A出现了10次，B 12次，C 30次，D 16次，E 21次计算得到该哈夫曼树（前几页ppt中计算出的哈夫曼树）

![](images/p12_93168f3a1a73bdef85c74d254702a0acd26a8859ae085723e3434b4cc1ca1090.jpg)  
对应的哈夫曼编码 000 001

1.哈夫曼编码一定是个前缀编码

2.哈夫曼编码是一种最优的前缀编码

---

<!-- 分块 13: p261-283 -->

## bok25 基礎 班、考研数据結構

## 冬

概念多

算法多

考点多

## 图的定义

V->Vertex,顶点的有穷非空集合 IVI ->顶点数

$$
G = (V, E)
$$

E>Edge,边的有穷集合，可以为空 IEI ->边数

![](images/p13_347afa7bd3142a2122eb8637263682fb79d3873bfbbc2efac3c5eea5d65df147.jpg)  
图

![](images/p13_1baa9ae2561f5a88bd038b9c759a91c70fe35cbb347780170c2f73ea01b8b822.jpg)  
既是图，又是树

## 图的术语

无向图: 顶点x和y之间的边是无序的, (x, y) 和 (y, x) 指的是同一条边

![](images/p13_e6615b0be29bf9c92d01cd28775bc923788799120c24cdc05686fd65c59d62c8.jpg)

有向图：顶点x和y之间的边是有序的，<x，y>和<y，x>指的是两条不同的边

![](images/p13_3ff9e933b8f84419041c593b61cd56e9074fe235e70dfbca289d14835ae436b5.jpg)  
<x,y>

![](images/p13_282eb2960c57ccfea364b0a908115c914a34c11942c06f785442e35aa168506d.jpg)  
<y,x>

## 度

度: 顶点v的度指的是的和顶点v相关联的边的数目, 记为TD(v)

![](images/p13_169ce7757584e1373c05d7a0025378cb201357c6d004e38849446de87dfb8f5d.jpg)

A的度为2  
B的度为1  
C的度为1

## 度

度: 顶点v的度指的是的和顶点v相关联的边的数目, 记为TD(v)

![](images/p13_4dd5eb8a3afd198d7e355e41d9131d8632f06845937e84396aab9a553b30b87f.jpg)

入度: 以顶点v为弧头的弧的数目, 记为ID(v)出度: 以顶点v为弧尾的弧的数目, 记为OD(v)

A的入度为0  
A的出度为2 度=入度+出度
TD(v)=ID(v)+OD(v)

B的入度为1  
B的出度为0

C的入度为1  
C的出度为0

判断以下图是否是G的子图

子图：假设有两个图 $G = (V, E)$ 和 $G' = (V', E')$ ，如果 $V' \subseteq V$ ， $E' \subseteq E$ ，则称 $G'$ 为 $G$ 的子图

![](images/p13_5f6094d49142680126d122d99db14631e0d4578f141280151626558205517b26.jpg)

子图：假设有两个图G=（V，E）和G′=（V′，E′），如果V′⊆V，E′⊆E，则称G′为G的子图。

完全图：让图中的边数达到最大，使顶点拥有最多的边

无向图：若具有 $\frac{n(n - 1)}{2}$ 条边，则称为无向完全图

![](images/p13_3ec18195c0ca4dcdf7a7f2a3aeea69f07df5a63476dd82667b13056c5de6fe45.jpg)

具有 $\frac{3(3 - 1)}{2} = 3$ 条边的无向完全图

有向图：若具有 $n(n - 1)$ 条边，则称为有向完全图

![](images/p13_079cd88b060bcd98b2624547ed7f255b931b24d1af06b1a00182c9c4b6c871c8.jpg)

具有 $3(3 - 1) = 6$ 条边的有向完全图

## 连通、连通图和连通分量:

连通：无向图G中，如果从顶点x到顶点y有路径，则称x和y是连通的【注】有路径不一定是直接有边

![](images/p13_0caab0fb51a39055bd98d5fd825d79892ea55633f7b722d0ad5864a15e6db91d.jpg)

该图的唯一一个连通分量

x与y连通

连通图：无向图G中，如果任意两个顶点都是连通的，则称G是连通图【注】只有单个顶点的图也属于连通图。

![](images/p13_c2739b34a577238073fe51c5ee822e8c141eb9c3444f9ff205e395308ddd308f.jpg)  
连通图 该图的唯一一个连通分量

![](images/p13_42e10f1b2d11e7e0248bb0c0f1f80d260be6270c9398b76126809d74f30cd3a1.jpg)  
非连通图该图的2个连通分量

连通分量：无向图G中的极大连通子图称为图G的连通分量

## 连通、连通图和连通分量:

连通分量：无向图G中的极大连通子图称为图G的连通分量。

## 极大连通子图：

拥有原图的部分或全部顶点。

顶点数固定时，边数达到顶点能承受的最大数量

能连通的点边都放在一个连通子图中，使它足够大，以至于再多包含一个点或边它就变成不连通的了

所有极大连通子图

![](images/p13_0fb6908e21f44b6707c890ce9dbefc8bfaba7c06e2f02580378fbbea5e4174f0.jpg)

H

D

图  
![](images/p13_28ab28fd52dad056a5e4581baaeca7cb5546506d302d40af92ef7dc72f773e6c.jpg)

A

![](images/p13_18af7d644156b08bc8a9fd2494bab5d20a4a700d598541d1a94df65fb10a914c.jpg)

H

## 极小连通子图：

拥有原图的部分或全部顶点。

在保证连通的情况下，边数可以达到的最小数量

部分极小连通子图

B

A

![](images/p13_50c6323b87594376ab45c05984ac302f3bacc514d1bcf2a2fed8eb48fd032144.jpg)

E

D

![](images/p13_f7846ed4fe99950b52c20d781705f3c85e261e361c2725ec66aecacaab096f5a.jpg)

H

## 连通、连通图和连通分量:

连通分量：无向图G中的极大连通子图称为图G的连通分量。

极大连通子图：

拥有原图的部分或全部顶点。

顶点数固定时，边数达到顶点能承受的最大数量

能连通的点边都放在一个连通子图中，使它足够大，以至于再多包含一个点或边它就变成不连通的了

![](images/p13_83bdf6f8f76d8e1244a451e6c39d812403e27c0f55a09b46f1cd76aa6ec3eb25.jpg)  
图

所有极大连通子图

![](images/p13_814675439e9d22e4949735b0196098b206b70d831e450e978fa1bb92c476e901.jpg)

![](images/p13_7c1d875cac30f433f0302c0a9a4dc7301b8ee362cfb325990bc38dbd0ea679fd.jpg)

H

## 极小连通子图:

拥有原图的部分或全部顶点。

在保证连通的情况下，边数可以达到的最小数量

## 常见错误

错因：极大连通子图应保证和顶点有关的边都加上

1.

![](images/p13_8ea577334a3543cb7d5dbd9318236a25a0c56dcd5c055b9f62f0bce66b8c4094.jpg)

(除H外的单个节点)是极大连通子图

## 连通、连通图和连通分量:

连通分量：无向图G中的极大连通子图称为图G的连通分量。

极大连通子图：

拥有原图的部分或全部顶点。

顶点数固定时，边数达到顶点能承受的最大数量

能连通的点边都放在一个连通子图中，使它足够大，以至于再多包含一个点或边它就变成不连通的了

所有极大连通子图

![](images/p13_da9a1734fc503318776a873168d0ef571eb84758f0c8ce7d7ad4ebb871e6ff1b.jpg)  
图

![](images/p13_4123c58255b1da5a6f93db366343be448656f3b96d55ea44c1a1889f78667592.jpg)

H

## 极小连通子图:

拥有原图的部分或全部顶点。

在保证连通的情况下，边数可以达到的最小数量

## 常见错误

2.错把

![](images/p13_216028dae87823ecead224ce79f9cb5307788bbf1e860c9c8dabc21182dbe769.jpg)

错因：边数没有减少到最小。该图再去掉一个边仍可保证连通

## 连通、连通图和连通分量：

连通分量：无向图G中的极大连通子图称为图G的连通分量。

## 极大连通子图：

拥有原图的部分或全部顶点。

顶点数固定时，边数达到顶点能承受的最大数量

能连通的点边都放在一个连通子图中，使它足够大，以

至于再多包含一个点 它就变成不连通的了

## 极小连通子图：

拥有原图的部分或全部顶点。

在保证连通的情况下，边数可以达到的最小数量

## 连通、连通图和连通分量:

连通分量：无向图G中的极大连通子图称为图G的连通分量。

## 极大连通子图：

拥有原图的部分或全部顶点。

顶点数固定时，边数达到顶点能承受的最大数量

能连通的点边都放在一个连通子图中，使它足够大，以

至于再多包含一个点，它就变成不连通的了

争议QA

在保证连通的情况下，边数可以达到的最小数量

Q.单独的点是否连通?

拥有原图的部分或全部顶点。

极小连通子图：

A. 图论中，单独的顶点会被认为是连通的，因为不存在需要连接的其他顶点

Q.从图中摘出单独的点，该子图是否属于极小连通子图？

A.一个单独的顶点可以被认为是一种特殊情况下的连通子图，但它不符合“极小连通子图”的常规定义，因为后者强调的是通过边的最小化选择保持子图的连通性。

在更一般的讨论中，当我们讨论极小连通子图时，我们通常是指包含两个或更多顶点的子图，这些顶点通过边以某种最小的方式连接，保持了子图的连通性

\*注：这里所有关于连通的讨论，对象都是无向图

## 强连通图和强连通分量

强连通图：有向图G中，如果每一对顶点之间都存在路径，则称G是强连通图【注】由于弧是有方向的，所以每两个顶点必须有反向的两条路径才能称为强连通。

![](images/p13_eee2175127ff5a04b22f8df99df93f821a8d9e8713b0d0e0d4f4de5a43fc0b38.jpg)

一个有三个顶点的强连通图

![](images/p13_980b984ccb0e81c715ac153d11b7a9012cd2960101eb192ce1af6b5ea3e001d0.jpg)  
y与z强连通

![](images/p13_9a65b3140ac9f2591de97c2b1d71a8d9409d1bf31f10cffe8527b2ff0fc0b1c0.jpg)

## 强连通图和强连通分量

强连通图：有向图G中，如果每一对顶点之间都存在路径，则称G是强连通图。【注】由于弧是有方向的，所以每两个顶点必须有反向的两条路径才能称为强连通。

强连通分量：有向图G中的极大强连通子图称为图G的强连通分量。

【注】不是强连通图也可以有强连通分量

强连通分量

常见错误1

![](images/p13_ae6534766cba308f194f87231312c18704567548570575f9ccfe3902d20d5af0.jpg)

错因：仍然像刚才无向图一样只考虑把和顶点有关的弧都加上，却忘记了弧有方向

A

常见错误2

B

错因：没有保持强连通，要保持强连通必须去掉B顶点，加上C、D顶点

## 生成树

\- 无向连通图中一个包含图中全部顶点的极小连通子图。

\- 假设顶点数为n，那么生成树一定有n-1条边。【注】反之则不对。

\- 再加一条边，则该图中出现环；再删一条边，则该图不连通

![](images/p13_95e84e7d35c445d811e801c1b26ef502b7623c5bf906e9ff609fe498d7d92c95.jpg)  
图

## 有向树和生成森林

\- 有一个顶点的入度为0，其余顶点的入度均为1的有向图。

\- 一个有向图的生成森林是由若干棵有向树组成，包含图中所有顶点，但只有足以让构成若干棵不相交的有向树的弧。

![](images/p13_3b04daacd7e2439ec09ba83846b33536c1129702a0d8c84cf90b5f864f55c1c6.jpg)  
一个有向图

![](images/p13_a10de417b406cd616658f9524d0b6833c700cf537ac9d51af5faed6c54058186.jpg)  
对应的生成森林

## 简单图

\- 不存在重复的边

\- 不存在顶点到自身的边。

\- 408只会涉及简单图

![](images/p13_526c4f15e1e216a2b9bd3c763d21981cc36ccee9f1d1cc348619591f720681a3.jpg)  
简单图

![](images/p13_9cb7720581ec36b7a307fa8fde9e19378c2b102665a3ee7ae412060d646645cb.jpg)  
非简单图

## 权和网

\- 权：每条边/弧上具有某种含义的数值

\- 网：带权的图

![](images/p13_b3740305aca1ea6bae193962935f41c6b3abf6224ba2ef2b32ec8612da028a98.jpg)  
网  
红色的数字: 权值

## 路径和路径长度

\- 路径：顶点序列

\- 路径长度：一条路径上经过的边或弧的数目。

![](images/p13_1142a9fb766b1f335e9e361c8856bd5ff87098318f9cc11376366c75df8e50dc.jpg)  
CEAB:一条路径

该路径长度为3

## 回路和环

\- 第一个顶点和最后一个顶点相同的路径称为回路或环。

\- 回路和环是相同的概念。

![](images/p13_2d117e35c3927bae49d612c7ad09ba3044a6824a12ffaa2445ef47ae67e965e4.jpg)  
CEABC:一条回路/一个环

## ADT&基本操作

```txt
ADT Graph{
数据对象 :V是具有相同特性的数据元素的集合，称为顶点集。
数据关系 :
R = {VR}
VR = {<v, w>|v, w∈V且P(v, w)<v, w>表示从v到w的弧，
谓词P(v, w)定义了弧<v, w>的意义或信息}
基本操作 :
CreateGraph(&G, V, VR)
初始条件 :V是图的顶点集，VR是图中弧的集合。
操作结果 :按V和VR的定义构造图。
DestroyGraph(&G)
初始条件 :图G存在。
操作结果 :销毁图G。
LocateVex(G, u)
初始条件 :图G存在，u和G中顶点有相同特征。
操作结果 :若G中存在顶点u，则返回该顶点在图中的位置，否则返回其他信息。
GetVex(G, v)
初始条件 :图G存在，v是G中某个顶点。
操作结果 :返回v的值。
PutVex(&G, v, value)
初始条件 :图G存在，v是G中某个顶点。
操作结果 :对v赋值value。
FirstAdjVex(G, v)
初始条件 :图G存在，v是G中某个顶点。
操作结果 :返回 v 的第一个邻接顶点。若v在G中没有邻接顶点，则返回“空”。
```

```txt
NextAdjVex(G, v, w)
初始条件：图G存在，v是G中某个顶点，w是v的邻接顶点。
操作结果：返回v的（相对于w的）下一个邻接顶点。若w是v的最后一个邻接点，则返回“空”。
InsertVex(&G, v)
初始条件：图G存在，v和图中顶点有相同特征。
操作结果：在图G中增添新顶点v。
DeleteVex(&G, v)
初始条件：图G存在，v是G中某个顶点。
操作结果：删除G中顶点v及其相关的弧。
InsertArc(&G, v, w)
初始条件：图G存在，v和w是G中两个顶点。
操作结果：在G中增添弧<v, w>，若G是无向图，则还增添对称弧<w, v>。
DeleteArc(&G, v, w)
初始条件：图G存在，v和w是G中两个顶点。
操作结果：在G中删除弧<v, w>，若G是无向图，则还删除对称弧<w, v>。
DFSTraverse(G)
初始条件：图G存在。
操作结果：对图进行深度优先遍历，在遍历过程中对每个顶点访问一次。
BFSTraverse(G)
初始条件：图G存在。
操作结果：对图进行广度优先遍历，在遍历过程中对每个顶点访问一次。
} ADT Graph
```

---

<!-- 分块 14: p284-332 -->

## bok25 基礎 班、考研数据結構

## 图的存储结构邻接矩阵

邻接矩阵：用来表示顶点之间相邻关系的矩阵

![](images/p14_e63593dc95454d11c6f6810eec5a3154b8404cfa0565e87e3444a536c9bcaa0f.jpg)  
有向图G1

![](images/p14_99cbf493556ff3bbdfeb05dabf42b7a64f05e6c8268a119653a43577571cf508.jpg)  
无向图 $\mathsf{G}_2$

$$
G _ {1, a r c s} = \left[ \begin{array}{l l l l} 0 & 1 & 1 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 \end{array} \right]
$$

$$
G _ {2, a r c s} = \left[ \begin{array}{l l l l l} 0 & 1 & 0 & 1 & 0 \\ 1 & 0 & 1 & 0 & 1 \\ 0 & 1 & 0 & 1 & 1 \\ 1 & 0 & 1 & 0 & 0 \\ 0 & 1 & 1 & 0 & 0 \end{array} \right]
$$

对于图：A[i][j]= $\left\{\begin{aligned}&1&<v_{i},j_{i}>或(v_{j},j_{i})\in E\\ &0& 其他\end{aligned}\right.$

对于网：A[i][j]= $\left\{\begin{array}{l}w_{ij}<v_{i},j_{i}>或(v_{j},j_{i})\in E\\ \infty 其他\end{array}\right.$

## 图的存储结构邻接矩阵

邻接矩阵：用来表示顶点之间相邻关系的矩阵

![](images/p14_40e7948ff536f8baa5443df002cd25e14ca3c02843674924f18a7908675d501e.jpg)  
有向网 $\mathsf{G}_3$

对于图: A[i][j]= $\left\{\begin{array}{l}1<v_{i},j_{i}>或(v_{j},j_{i})\in E\\0 其他 \end{array}\right.$

$$
\text {对于网:} A [ i ] [ j ] = \left\{ \begin{array}{l l} w _ {i j} & <   v _ {i}, j _ {i} > \text {或} (v _ {j}, j _ {i}) \in E \\ \infty & \text {其他} \end{array} \right.
$$

$$
G _ {3, a r c s} = \left[ \begin{array}{l l l l l l} \infty & 5 & \infty & 7 & \infty & \infty \\ \infty & \infty & 4 & \infty & \infty & \infty \\ 8 & \infty & \infty & \infty & \infty & 9 \\ \infty & \infty & 5 & \infty & \infty & 6 \\ \infty & \infty & \infty & 5 & \infty & \infty \\ 3 & \infty & \infty & \infty & 1 & \infty \end{array} \right]
$$

## 图的存储结构邻接矩阵表示法的结构体

```c
//---- 图的邻接矩阵存储表示 ----
#define MaxInt 32767 //表示极大值，即∞
#define MVNum 100 //最大顶点数
typedef struct{
VerTexType vexs [MVNum]; //顶点表
ArcType arcs [MVNum] [MVNum]; //邻接矩阵
int vexnum, arcnum; //图的当前点数和边数
}AMGraph;
```

## 图的存储结构邻接矩阵表示法的结构体

```c
//---- 图的邻接矩阵存储表示 ----
#define MaxInt 32767 //表示极大值，即∞
#define MVNum 100 //最大顶点数
typedef struct{
VerTexType vexs [MVNum]; //顶点表
ArcType arcs [MVNum] [MVNum]; //邻接矩阵
int vexnum, arcnum; //图的当前点数和边数
}AMGraph;
```

## 图的存储结构邻接矩阵表示法的结构体

//---- 图的邻接矩阵存储表示 ----

#define MaxInt 32767 //表示极大值，即∞

#define MVNum 100 //最大顶点数
typedef struct{

顶点
(同vertices) VerTexType vexs [MVNum]; //顶点表
ArcType arcs [MVNum] [MVNum]; //邻接矩阵
int vexnum, arcnum; //图的当前点数和边数
}AMGraph;

## 图的存储结构邻接矩阵表示法的结构体

//---- 图的邻接矩阵存储表示 ----

#define MaxInt 32767 //表示极大值，即∞

#define MVNum 100 //最大顶点数

typedef struct{ 顶点的数据类型

VerTexType vexs [MVNum]; //顶点表

ArcType arcs [MVNum] [MVNum]; //邻接矩阵

## 图的存储结构邻接矩阵表示法的结构体

//---- 图的邻接矩阵存储表示 ----

弧/边 ArcType arcs [MVNum] [MVNum]; //邻接矩阵 int vexnum, arcnum; //图的当前点数和边数}AMGraph; 弧/边

## 图的存储结构邻接矩阵表示法的结构体

//---- 图的邻接矩阵存储表示 ----

#define MaxInt 32767 //表示极大值，即∞

#define MVNum 100 //最大顶点数

typedef struct{

VerTexType vexs [MVNum]; //顶点表

ArcType arcs [MVNum] [MVNum]; //邻接矩阵

int vexnum, arcnum;

//图的当前点数和边数

弧/边上的权值的数据类型
}AMGraph;

## 图的存储结构邻接矩阵表示法的结构体

//---- 图的邻接矩阵存储表示 ----

#define MaxInt 32767 //表示极大值，即∞

#define MVNum 100 //最大顶点数

typedef struct{

VerTexType vexs [MVNum]; //顶点表

ArcType arcs [MVNum] [MVNum]; //邻接矩阵

vertex的缩写

int vexnum, arcnum; 即顶点 }AMGraph;

//图的当前点数和边数

## 图的存储结构邻接矩阵表示法

## 优缺点总结

## 优点

\- 便于判断两个顶点之间是否有边

\- 便于计算各个顶点的度:
对于无向图:
顶点vi的度=
邻接矩阵第i行元素之和=
邻接矩阵第i列元素之和

对于有向图：
- 顶点 $v_{i}$ 的出度=第i行元素之和
- 顶点 $v_{i}$ 的入度=第i列元素之和

## 缺点

\- 不便于增加和删除节点。

\- 不便于统计边的数目，需要遍历邻接矩阵才能统计，时间复杂度为 $O(n^{2})$

\- 空间复杂度高：只适合稠密图，稀疏图会造成空间的浪费

\- 有向图：n个顶点的图需要 $n^{2}$ 个单元存储边

\- 无向图: 邻接矩阵是对称的, 因此可以压缩存储, 仅存上三角/下三角, 只需 $\frac{n(n - 1)}{2}$ 个空间。但空间复杂度仍为O (n²)

## 图的存储结构邻接表表示法

## 邻接表

## 表头节点表

\- 由所有表头节点以顺序结构的形式存储，以便可以随机访问任一顶点的边链表。

\- 表头节点包括数据域data和链域firstarc

\- 数据域用于存储顶点vi的数据，链域firstarc用于指向链表中第一个节点（也就是与顶点vi邻接的第一个邻接点）

## 边表

\- 由记录顶点间关系的n个边链表组成

\- 边链表中的边节点包括邻接点域adjvex、数据域info和链域nextarc

\- 邻接点域adjvex指示与顶点vi邻接的点在图中的位置，数据域info存储和边相关的数据，链域firstarc指示与顶点vi邻接的下一条边的节点

## 图的存储结构邻接表表示法

## 表头节点表

\- 由所有表头节点以顺序结构的形式存储，以便可以随机访问任一顶点的边链表。

\- 表头节点包括数据域data和链域firstarc

\- 数据域用于存储顶点vi的数据，链域firstarc用于指向链表中第一个节点（也就是与顶点vi邻接的第一个邻接点）

## 邻接表

表头节点表

![](images/p14_148d0789ac4511cf7d0784b1ec4b5886b0a4af337da4ef4399163527b59e2a47.jpg)

<table><tr><td>3</td><td>^</td></tr><tr><td>0</td><td>^</td></tr></table>

![](images/p14_294e238724e8101da15aef7544e40a9590c1801c25d1cf593c12c920f4bda773.jpg)  
有向图G1

## 图的存储结构邻接表表示法

## 表头节点表

\- 由所有表头节点以顺序结构的形式存储，以便可以随机访问任一顶点的边链表。

\- 表头节点包括数据域data和链域firstarc

\- 数据域用于存储顶点vi的数据，链域firstarc用于指向链表中第一个节点（也就是与顶点vi邻接的第一个邻接点）

表头节点表

![](images/p14_c588fbf547ab65fc02d2a6b48c11e6e78bf17d3957d31e63c8eaa466d744a09c.jpg)

![](images/p14_442a769d0f7c091600cc2274f3d546770788bbb3854cf5101dc3fc7cd92f4c42.jpg)  
有向图 $G_{1}$

## 图的存储结构邻接表表示法

## 表头节点表

\- 由所有表头节点以顺序结构的形式存储，以便可以随机访问任一顶点的边链表。

\- 表头节点包括数据域data和链域firstarc

\- 数据域用于存储顶点vi的数据，链域firstarc用于指向链表中第一个节点（也就是与顶点vi邻接的第一个邻接点）

## 表头节点表

![](images/p14_a2b4dbf7eb46e4d7773df05d724b152b76483044aaa3f1a0f5efe06eedfe25bb.jpg)

数据域 data

<table><tr><td>3</td><td>^</td></tr><tr><td>0</td><td>^</td></tr></table>

## 图的存储结构邻接表表示法

## 边表

\- 由记录顶点间关系的n个边链表组成

\- 边链表中的边节点包括邻接点域adjvex、数据域info和链域nextarc

\- 邻接点域adjvex指示与顶点vi邻接的点在图中的位置，数据域info存储和边相关的数据，链域firstarc指示与顶点vi邻接的下一条边的节点

表头节点表

![](images/p14_12f6712291fd91175d0140ba99624829e297dd98b35184efc7ddfb45a70d291a.jpg)

![](images/p14_b12010101b855dad82963263917725b34ad4ae71b5e8d6b4b5bdead05f62c1af.jpg)  
有向图 $G_{1}$

## 图的存储结构邻接表表示法

## 边表

\- 由记录顶点间关系的n个边链表组成

\- 边链表中的边节点包括邻接点域adjvex、数据域info和链域nextarc

\- 邻接点域adjvex指示与顶点vi邻接的点在图中的位置，数据域info存储和边相关的数据，链域firstarc指示与顶点vi邻接的下一条边的节点

表头节点表

![](images/p14_349319cb4147737ce6fb1fdf98050795c01df26e09d3ef847a606e3102be147a.jpg)

![](images/p14_4a813e55d6d0b6587a90aba64206ad3fa8561d0e6232cfa103bf46e466ad31b8.jpg)  
有向图 $G_{1}$

## 图的存储结构邻接表表示法

## 边表

\- 由记录顶点间关系的n个边链表组成

\- 边链表中的边节点包括邻接点域adjvex、数据域info和链域nextarc

\- 邻接点域adjvex指示与顶点vi邻接的点在图中的位置，数据域info存储和边相关的数据，链域firstarc指示与顶点vi邻接的下一条边的节点

![](images/p14_3dd7b4baa50596eec50c255f9461b0e304e646368ef382a9303776975bd33746.jpg)  
有向图G1

![](images/p14_f1527de082ad372dfd5c50aa13e215bc3825938567315ad8fbbe9271994a5fde.jpg)

## 图的存储结构邻接表表示法

![](images/p14_01f9201d6714c036b489c369acb18c4d1dc442547515b837027d912a17438869.jpg)  
有向图 $G_{1}$

![](images/p14_cc3845d61fdee545e626a23b2c3085e343a698b901380086b969bd1b3d4bbbed.jpg)

试着将图对应的邻接表自己画出来!

## 图的存储结构邻接表表示法

![](images/p14_ea22908b970ee3ff05a7af7f7a429ab706de286e750c9219162e66aaad1c7cec.jpg)  
有向图G1

$G_{1}$ 对应邻接表  
![](images/p14_44d1cc285c0ab8d4efc1ef06b3377c50cda4e88e950dc9760dec7114851b8237.jpg)

表头节点

data

firstarc

VNode

边节点

adjvex

info

nextarc

ArcNode

## 图的存储结构邻接表表示法

\- 图的邻接表存储表示

#define MVNum 100

typedef struct ArcNode

//最大顶点数

int adjvex;

struct ArcNode \* nextarc;

OtherInfo info;

//边节点

}ArcNode;

//该边所指向的顶点的位置

//指向下一条边的指针

//和边相关的信息

typedef struct VNode

//顶点信息

VerTexType data;

ArcNode \*firstarc;

}VNode, AdjList [MVNum];

typedef struct{

AdjList vertices;

int vexnum, arcnum;

}ALGraph;

//指向第一条依附该顶点的边的指针

//AdjList 表示邻接表类型

//邻接表

//图的当前顶点数和边数

有向图G1

$G_{1}$ 对应邻接表

表头节点表

0

![](images/p14_803315e12468e1ed22df7d4d3c1f7ed224f275acb7b3b2e821f68792dd557704.jpg)

2

3

表头节点

边节点

data

firstarc

VNode

nextarc

ArcNode

## 图的存储结构邻接表表示法 邻接表生成无向图

![](images/p14_17938afe3f69503ac7af3a776ef6e6bc770e6c3689861382e5018432a706474b.jpg)  
目标无向图G2

![](images/p14_90e18e1dde7092f573300e95473853edd0b1aec2865683f0130b97951f2d670b.jpg)

<table><tr><td>4</td><td>^</td></tr><tr><td>4</td><td>^</td></tr></table>

<table><tr><td>0</td><td> $v_1$ </td><td></td><td>3</td><td></td><td>1</td><td>^</td><td></td></tr><tr><td>1</td><td> $v_2$ </td><td></td><td>4</td><td></td><td>2</td><td></td><td>0 ^</td></tr><tr><td>2</td><td> $v_3$ </td><td></td><td>4</td><td></td><td>3</td><td></td><td>1 ^</td></tr><tr><td>3</td><td> $v_4$ </td><td></td><td>2</td><td></td><td>0</td><td>^</td><td></td></tr><tr><td>4</td><td> $v_5$ </td><td></td><td>2</td><td></td><td>1</td><td>^</td><td></td></tr></table>

## 图的存储结构邻接表表示法

## 优缺点总结

## 优点

\- 便于增加和删除节点

\- 便于统计边的数目，按顶点表顺序查找所有边表即可得到边的数目，时间复杂度为O (n+e)

\- 空间效率高：空间复杂度只需O（n+e），适合稀疏图

\- n个顶点、e条边的无向图：n个顶点表节点和2e个边表节点。

\- n个顶点、e条边的有向图：n个顶点表节点和e个边表节点

## 缺点

\- 不便于判断顶点之间是否有边。如果要判定vi和vj中是否有边，需要查找第i个边表，最坏情况下时间复杂度为O（n）

\- 不便于计算有向图各个顶点的度

无向图：顶点vi的度是第i个边表中的节点个数

有向图：顶点vi的出度是第i个边表中的节点个数，但求顶点vi的入度需要遍历各顶点的边表图的存储结构十字链表

<table><tr><td colspan="2">图的存储结构十字链表</td><td colspan="4">顶点节点</td></tr><tr><td>弧尾</td><td>弧头</td><td rowspan="2">节点编号</td><td rowspan="2">data</td><td rowspan="2">firstin</td><td rowspan="2">firstout</td></tr><tr><td>tail</td><td>head</td></tr></table>

弧尾

弧头

head

![](images/p14_efe0e362d2b6b1e72d7b6de849cea36112303d766645cfa30951aa7cccd9fb5d.jpg)  
有向图 $G_{3}$

节点编号

data

firstin

firstout

tailvex

headvex

hlink

tlink

![](images/p14_d62bcf3780cb484dc5e16157fc17aa4c8aaf3d7ca3ae5f7bdd0c393c51d7d6b3.jpg)

## 图的存储结构十字链表

<table><tr><td>弧尾</td><td>弧头</td><td colspan="5">弧节点</td></tr><tr><td>tail</td><td>head</td><td>tailvex</td><td>headvex</td><td>hlink</td><td>tlink</td><td>(info)</td></tr></table>

有向图 $G_{3}$

![](images/p14_277d98df8d0ebafa942bfcbc02b181c788d230f6f77016f85df075e0cfcc20a4.jpg)

## 图的存储结构十字链表

弧尾

弧头

tail

head

![](images/p14_ca85846da5c3abb00f90f3422a8a9b9ed70cf23e0ef254fdf6d1478c6cf08451.jpg)  
有向图 $G_{3}$

## 弧节点

tailvex

headvex

hlink

tlink

(info)

弧尾指向顶点的编号

## 图的存储结构十字链表

弧尾

弧头

tail

head

![](images/p14_7c4703695e2c5257382bd854ea9e5a1fb970e60ba2c58ef5752c977847b47d27.jpg)  
有向图 $G_{3}$

## 弧节点

tailvex

headvex

hlink

tlink

(info)

弧头指向顶点的编号

![](images/p14_3df3bc2e510a0dd337217aac6f7bb61ba973ad5e8c540a4471c38357c8b66218.jpg)

## 图的存储结构十字链表

有向图 $G_{3}$

<table><tr><td>弧尾</td><td>弧头</td></tr><tr><td>tail</td><td>head</td></tr></table>

## 图的存储结构十字链表

有向图 $G_{3}$

<table><tr><td>弧尾</td><td>弧头</td><td>弧节点</td></tr><tr><td>tail</td><td>head</td><td></td></tr><tr><td colspan="2"><img src="images/p14_5dab04f700e2ea9ebb9fc0cce2ad1c23da5a3e8fff33d72a03bff51552056f8c.jpg"/></td><td><img src="images/p14_e88773513ed47e0e7a50477db61887f31977e02232537e6aae06ae66dfafc871.jpg"/></td></tr></table>

## 图的存储结构十字链表

弧尾

弧头

弧节点

head

tailvex

headvex

hlink

tlink

(info)

弧的信息，一般画图不画

![](images/p14_520bb8f09bd83719059d4418767ca45191d47f5cbb2a3fe00457dc2305ba3d71.jpg)  
有向图 $G_{3}$

![](images/p14_5d11cb546c26490a14d71917ca708be0dec6a6c283a5a1fac634cdce8423491e.jpg)

<table><tr><td colspan="2">图的存储结构十字链表</td><td colspan="4">顶点节点</td></tr><tr><td>弧尾</td><td>弧头</td><td rowspan="2">节点编号</td><td rowspan="2">data</td><td rowspan="2">firstin</td><td rowspan="2">firstout</td></tr><tr><td>tail</td><td>head</td></tr><tr><td></td><td></td><td colspan="4">弧节点</td></tr><tr><td></td><td></td><td>tailvex</td><td>headvex</td><td>hlink</td><td>tlink (info)</td></tr><tr><td colspan="2"><img src="images/p14_7b3ef4a659c90719034aca4a0eec5bec5dcfa88c7bae9fae2e894582aaa1afee.jpg"/></td><td colspan="4"><img src="images/p14_587e7964680a0c14b37a5d41b2304bf9d20a9aa88cad834121512eb03dbec265.jpg"/></td></tr><tr><td colspan="2">有向图G3</td><td colspan="4"></td></tr></table>

试试重新把十字链表画出来!

## 十字链表 我直接一个突然插入！

4-2数组：稀疏矩阵 矩阵中非零元素的个数远远小于矩阵元素的个数

$$
\left[ \begin{array}{l l l l} 3 & 0 & 0 & 5 \\ 0 & - 1 & 0 & 0 \\ 2 & 0 & 0 & 0 \end{array} \right]
$$

如何存储?

十字链表

![](images/p14_c6ee8e1924fd91574eee0cd7b21c288dfcc33739d29f67be66b17f513217cdf4.jpg)

三元组

## 4-2数组：稀疏矩阵十字链表

十字链表存储矩阵 3 0 0 5
0 -1 0 0
2 0 0 0

![](images/p14_f7a642425d8de5b86d8e0c5511c32eb7f2280b46065af882178df2f8d6c636a8.jpg)

## 4-2数组：稀疏矩阵十字链表

<table><tr><td></td><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>列</td><td></td><td></td><td>∧</td><td></td></tr></table>

![](images/p14_c1083635033d24503d5299bd672d58b06902b379ef3c8202158ffd5c97df4b39.jpg)

<table><tr><td>1</td><td>4</td><td>5</td></tr><tr><td>^</td><td colspan="2">^</td></tr></table>

## 4-2数组：稀疏矩阵三元组

三元组存储矩阵 3 0 0 5
0 -1 0 0
2 0 0 0

<table><tr><td>i</td><td>j</td><td>data</td></tr><tr><td>0</td><td>0</td><td>3</td></tr><tr><td>0</td><td>3</td><td>5</td></tr><tr><td>1</td><td>1</td><td>-1</td></tr><tr><td>2</td><td>0</td><td>2</td></tr></table>

对应三元组表

## 图的存储结构邻接多重表（24刚考过！）（无向图）

![](images/p14_342c55418fc15dcc9be14636a5f7354adcf10242dfb76afb18c93957fcb73ea3.jpg)  
无向图G2

## 顶点节点

data firstedge

弧节点

<table><tr><td>ivex</td><td>ilink</td><td>jvex</td><td>jlink</td><td>info</td></tr></table>

![](images/p14_420277b6feddee37fa1a3f2cc98add7d2c4980e5d9eae8cd471b9efbc97f5dc1.jpg)

## 图的存储结构邻接多重表（24刚考过！）（无向图）

![](images/p14_a47bed462ddc2a2a2f4576d608d9d62611ebbb87ef9c50278d8daa6fb05d4523.jpg)  
无向图G2

## 顶点节点

data firstedge

弧节点

<table><tr><td>ivex</td><td>ilink</td><td>jvex</td><td>jlink</td><td>info</td></tr></table>

![](images/p14_7f465757baa1c02ec194776e7f05b3898a43032cbe47ca03482c2bb4f302ef56.jpg)

图的存储结构邻接多重表（24刚考过！）（无向图）

![](images/p14_9dc82b0c0e642fd4b04a47cd3bbf52ad0a9d215e598b0e2d9e4d458c59b26ddd.jpg)  
无向图G2

ivex

顶点节点  
![](images/p14_166127a095f051b565da93ebf48be0d61af4f0397c577e2dbbb67f544042da19.jpg)

ilink

图的存储结构邻接多重表（24刚考过！）（无向图）

![](images/p14_6d5a99021c1974275eaf637cace2c52a4462abe35c18846e72565087394d45f9.jpg)  
无向图G2  
顶点节点

ivex

ilink

## 图的存储结构邻接多重表（24刚考过！）（无向图）

![](images/p14_02d391d62c3c71e282c2d6bedfd81a6dcf4dbf197cbd6c6ca9d0302c14569759.jpg)  
无向图G2

## 顶点节点

data firstedge

弧节点

<table><tr><td>ivex</td><td>ilink</td><td>jvex</td><td>jlink</td><td>info</td></tr></table>

![](images/p14_9504866dd0e279e3be3424322cf055e9a944f107cfe2f1a640d12d20dc176e57.jpg)

## 图的存储结构邻接多重表（24刚考过！）

![](images/p14_ec994e5fb90fe29adef9a3f86891e1f8f4ef23ceb1d069a4f738349bd9c88fd2.jpg)  
无向图 $G_{2}$  
弧节点

## 顶点节点

data

firstedge

ivex

ilink

jvex

jlink

info

该边依附的两顶点的编号1

info

![](images/p14_71e00365bb003038232344f2a8ed776149d85166d177e81d5873c3065f63bae2.jpg)

## 图的存储结构邻接多重表（24刚考过！）

![](images/p14_3bc026efda65bf793b5ac0f65eaca3094603efea4f2e095ec56eaf74a437cc2a.jpg)  
无向图 $G_{2}$

## 弧节点

## 顶点节点

ivex

firstedge

ilink

data

jvex

jlink

info

指向下一条依附于ivex的边

info

![](images/p14_455617729abe7c36288d4f027d8dfcfa08d757d73394b2cd0836af906ceec268.jpg)

## 图的存储结构邻接多重表（24刚考过！）

(无向图)

![](images/p14_eaf40fb415654dc2efd0726b0e0fc9a8dc11034d3bdeef8044d93ef9c86c3e8c.jpg)  
无向图 $G_{2}$  
弧节点

firstedge

ilink

ivex

data

顶点节点

jvex

jlink

info

该边依附的两顶点的编号2

info

![](images/p14_800ad73b761197fc616f03180529032099803bd65e04586e821f64c3c14ecae8.jpg)

## 图的存储结构邻接多重表（24刚考过！）

(无向图)

![](images/p14_0f88044258dfe6aaf2aac7a820b24a7f43256b555028856b072c8f7e1dd32546.jpg)  
无向图G2  
弧节点

ivex

ilink

jvex

顶点节点

data

firstedge

jlink

info

指向下一条依附于jvex的边

info

![](images/p14_8fbe6b8673ace1e19a689f6ba193c23d5d038e82af626c4eeb44ab15761f74e6.jpg)

## 图的存储结构邻接多重表（24刚考过！）

(无向图)

![](images/p14_a22fccffa64f9b92a10e8f906424e79dcfd4d19f55da6f8606e499d43517e922.jpg)  
无向图 $G_{2}$  
弧节点

ivex

ilink

jvex

jlink

顶点节点

info

data

firstedge

存储边的信息

(画图一般不画出)

info

![](images/p14_dd947a17ec94b3083627549cb652c1cf6e6d3fd7dbcdb7dd14151f976dbb6ac3.jpg)

<table><tr><td>ivex</td><td>ilink</td><td>jvex</td><td>jlink</td><td>info</td></tr></table>

## 图的存储结构邻接多重表（24刚考过！）

![](images/p14_f5b1227883db89d5fd6550d4fc47048dd833f7b887ff64d53dfeb52492b299c7.jpg)  
无向图G2

顶点节点

节点编号

data

firstedge

弧节点  
![](images/p14_ec75926a890afdf6f8ea678abb975df3b585fcfabbfe6bd377e8329f7ccb0729.jpg)

试试重新把邻接多重表画出来!

## 图的存储结构邻接多重表（24刚考过！）

(无向图)

顶点节点 节点编号 data firstedge

弧节点

ivex

ilink

jvex

jlink

info

![](images/p14_ecd3d236bb2035528f7abf8ba9305b3249998d6467f05798d8fb12c7ae280b68.jpg)  
无向图G2

![](images/p14_edee97a18452c65fc44f1a6c51df85ac8ca7bb3817baed10dab61613229edd82.jpg)

\*注：邻接表、十字链表、邻接多重表均不唯一邻接矩阵唯一

<table><tr><td rowspan="2" colspan="2">比较项目</td><td colspan="2">邻接矩阵</td><td colspan="2">邻接表</td></tr><tr><td>无向图</td><td>有向图</td><td>无向图</td><td>有向图</td></tr><tr><td colspan="2">空间</td><td>邻接矩阵对称,可压缩至n(n-1)/2个单元</td><td>邻接矩阵不对称,存储n2个单元</td><td>存储n+2e个单元</td><td>存储n+e个单元</td></tr><tr><td rowspan="3">时间</td><td>求某个顶点V1的度</td><td>查找邻接矩阵中序号i对应的一行,O(n)</td><td>求出度:查找邻接矩阵的一行,O(n)求入度:查找矩阵的一列,O(n)</td><td>查找Vi的边表,最坏情况O(n)</td><td>求出度:查找Vi的边表,最坏情况O(n);求入度:按顶点表顺序查找所有边表,O(n+e)</td></tr><tr><td>求边的数目</td><td colspan="2">查找邻接矩阵,O(n2)</td><td>按顶点表顺序查找所有边表,O(n+2e)</td><td>按顶点表顺序查找所有边表,O(n+e)</td></tr><tr><td>判定边 (Vi,Vj)是否存在</td><td colspan="2">直接检查邻接矩阵A[i][j]元素的值,O(1)</td><td colspan="2">查找Vi的边表,最坏情况O(n)</td></tr><tr><td colspan="2">适用情况</td><td colspan="2">稠密图</td><td colspan="2">稀疏图</td></tr></table>

---

<!-- 分块 15: p333-348 -->

## bok25 基礎 班、考研数据結構

## 图的遍历

从图中某一顶点出发，按照某种方法对图中所有顶点进行访问且仅访问一次

## 图的遍历深度优先遍历（DFS）

```txt
// 声明一个布尔数组visited，用于标记图中的顶点是否已被访问，大小为MVNum，即图中顶点的最大数量。
bool visited[MVNum];

// DFS函数，用于从指定的顶点v开始，深度优先遍历图G。
void DFS(Graph G, int v)
{
    // 打印当前访问的顶点编号v。
    cout<<v;

    // 将当前顶点v标记为已访问。
    visited[v]=true;

    // 循环遍历v的所有邻接顶点。
    for(w=FirstAdjVex(G,v);w>=0;w=NextAdjVex(G, v, w))
    {
    // 如果邻接顶点w未被访问，则递归调用DFS函数，以w为起点继续进行深度优先遍历。
    if(!visited[w]) DFS(G,w);
    }
}
```

## 图的遍历深度优先遍历 (DFS)

(Depth First Search)

// 声明一个布尔数组visited，用于标记图中的顶点是否已被访问，大小为MVNum，即图中顶点的最大数量。bool visited [MVNum];

// DFS函数，用于从指定的顶点v开始，深度优先遍历图G。

```c
void DFS(Graph G, int v)
{
```

// 打印当前访问的顶点编号v。FirstAdjVex(G, v): 返回图G中顶点v的第一个邻接点的索引或标识符。在这段代码中，w≥0表示存在邻接点
cout<<v;

// 将当前顶点v标记为已访问。NextAdjVex(G, v, w): 返回图G中与顶点v的邻接点w之后的下一个邻接点
visited [v] = true;

// 循环遍历v的所有邻接顶点。

```javascript
for(w=FirstAdjVex(G, v); w>=0; w=NextAdjVex(G, v, w))
```

```txt
// 如果邻接顶点w未被访问，则递归调用DFS函数，以w为起点继续进行深度优先遍历。
if(!visited[w]) DFS(G,w);
}
```

```c
图的遍历深度优先遍历（DFS）代码流程
(Depth First Search)
// 声明一个布尔数组visited，用于标记图中的顶点是否已被访问，大小为MVNum，即图中顶点的最大数量。
bool visited[MVNum]；声明辅助数组visited[5]
// DFS函数，用于从指定的顶点v开始，深度优先遍历图G。
void DFS(Graph G, int v)
{
    // 打印当前访问的顶点编号v。
    cout<<v;
    // 将当前顶点v标记为已访问。
    visited[v]=true;
    // 循环遍历v的所有邻接顶点。
    for(w=FirstAdjVex(G,v);w>=0;w=NextAdjVex(G, v, w))
    {
    // 如果邻接顶点w未被访问，则递归调用DFS函数，以w为起点继续进行深度优先遍历。
    if(!visited[w]) DFS(G,w);
    }
}
#
```

![](images/p15_4beeb9a11a1d444d39f54363874dd019f04a6a8a39267500c07848e2c2d198ef.jpg)

## 图的遍历深度优先遍历（DFS）代码流程

(Depth First Search)

## 深度优先遍历输出序列: 0 1 2 3 4

\*注：深度优先遍历输出序列不唯一，若得到02341；02431；01243也是正确答案

数组下标

<table><tr><td>true</td><td>true</td><td>true</td><td>true</td><td>true</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr></table>

![](images/p15_db8c4cdc5d78d314d3380ce276d096c8ccc5c196fea2ae01363c3e86363ee447.jpg)

## 图的遍历深度优先遍历（DFS）代码流程

```lisp
(Depth First Search)
// 声明一个布尔数组visited，用于标记图中的顶点是否已被访问，大小为MVNum，即图中顶点的最大数量。
bool visited [MVNum];

// DFS函数，用于从指定的顶点v开始，深度优先遍历图G。
void DFS(Graph G, int v)
{
    // 打印当前访问的顶点编号v。
    cout << v;

    // 将当前顶点v标记为已访问。
    visited[v] = true;

    // 循环遍历v的所有邻接顶点。
    for(w=FirstAdjVex(G,v);w>=0;w=NextAdjVex(G, v, w))
    {
    // 如果邻接顶点w未被访问，则递归调用DFS函数，以w为起点继续进行深度优先遍历。
    if(!visited[w]) DFS(G, w);
    }
}
```

![](images/p15_236a7eddcb532d8ce07c1205300b080076a0deb00fabed66d8a48f5d4ed0c555.jpg)  
图H

对于右边图H，执行DFSTraverse会调用两次DFS函数
每调用一次DFS将遍历一个连通分量，有多少次遍历，就说明图中有多少个连通分量

## 图的遍历深度优先遍历（DFS）

(Depth First Search)

图的DFS类似树的先序遍历

## 图的遍历深度优先遍历（DFS）代码流程-2

(Depth First Search)

![](images/p15_61fd2c5e5395d17c6ecca5e7560dfe57172c5ff4da5b7ca5f63669683734f01c.jpg)  
图G5

DFS输出序列: 0 1 2

<table><tr><td></td><td>true</td><td>true</td><td>true</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td></tr></table>

$$
\begin{array}{c c c} 0 & 1 & 1 \\ 1 & 0 & 0 \\ 1 & 0 & 0 \end{array}
$$

对应邻接矩阵G

## 图的遍历深度优先遍历（DFS）代码流程-2

(Depth First Search)

![](images/p15_10a2412c6c59c32ad5c2b9701b0866d723c470abd4fdede960d9040b409b5eeb.jpg)  
图G5

![](images/p15_bd46b904f7279cfabf109def78a8904f32f3b2b4065f7075ba682292daa35b42.jpg)  
对应邻接表G  
DFS输出序列: 0 1 2

## 图的遍历深度优先遍历（DFS）

(Depth First Search)

# 遍历耗费的时间取决于图采用的存储结构

邻接矩阵O(n²)

邻接表O(n+e)

## 图的遍历广度优先遍历（BFS）

(Breadth First Search)

图的广度优先搜索遍历类似于树的层次遍历

```txt
图的遍历广度优先遍历（BFS）
bool visited [MVNum] ; //辅助数组 (Breadth First Search)
// 使用邻接矩阵表示的图的广度优先搜索算法
void BFS_AM(AMGraph G, int v) 传入G,0
{
    InitQueue(Q); // 定义队列 创建辅助队列
    // 输出当前访问的顶点编号v
    cout << v; 输出0
    // 标记顶点v为已访问
    visited[v] = true; visited[0]=true
    // 顶点v入队
    EnQueue(Q,v);顶点0入队
    while(!QueueEmpty(Q))
    {
    // 队首顶点出队
    DeQueue(Q,u);
    // 遍历图G中的所有顶点，以检查任何未访问的邻接顶点
    for(int w = 0; w < G.vexnum; w++)
    {
    // 如果顶点u到顶点w有边（G.arcs[u][w] != 0表示u和w之间有连接）且顶点w未被访问
    if((G.arcs[u][w] != 0) && (!visited[w]))
    {
    // 输出当前访问的顶点编号w
    cout << w;
    // 标记顶点w为已访问
    visited[w] = true;
    // 顶点w入队
    EnQueue(Q,w);
    }
    }
}

数组下标 0 1 2 3
```

![](images/p15_2da30fe2551af90cca755f22ae9d1c46a1d274ab8ba3b73f4c412516eec6773d.jpg)

辅助队列

BFS遍历序列: 0 1 2 3

图的遍历广度优先遍历（BFS） (Breadth First Search)

BFS遍历序列: 0 1 2 3

数组下标

<table><tr><td>true</td><td>true</td><td>true</td><td>true</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td></tr></table>

![](images/p15_c80af877861108545e0c4adf75240d3cabf9ad31ec78c47013f97e6c8142421c.jpg)  
图G6

$$
\begin{array}{c c c c} 0 & 1 & 1 & 0 \\ 1 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \end{array}
$$

对应邻接矩阵G

## 图的遍历广度优先遍历（BFS）

```cpp
bool visited [MVNum]; // 辅助数组
// 使用邻接表表示的图的广度优先搜索算法
void BFS_AL(ALGraph G, int v) {
    InitQueue(Q); // 定义队列
    // 输出当前访问的顶点编号v
    cout << v;
    // 标记顶点v为已访问
    visited[v] = true;
    // 将顶点v加入队列
    EnQueue(Q, v);
    // 当队列不为空时循环
    while (!QueueEmpty(Q)) {
    // 从队列中取出一个顶点
    DeQueue(Q, u);
    // 获取顶点u的邻接表的头指针
    p = G.vertices[u].firstarc;
    // 循环遍历顶点u的所有邻接点
    while (p != NULL) {
    // 获取当前遍历到的邻接顶点的编号
    w = p->adjvex;
    // 如果该邻接顶点未被访问，则进行操作
```

## (Breadth First Search)

```txt
// 如果该邻接顶点未被访问，则进行操作
if (!visited[w]) {
    // 输出访问的顶点编号w
    cout << w;
    // 标记顶点w为已访问
    visited[w] = true;
    // 将顶点w加入队列
    EnQueue(Q, w);
}
// 移动到顶点u的下一个邻接点
p = p->nextarc;
}
```

![](images/p15_1da933d86079b4326b44485ee903412741bfb0633ecfedac9fb34e71c045e91f.jpg)  
图 $G_{6}$

![](images/p15_c421549285c7e4ea059aeaaaee454c9245ca8b8feaa8ecd4ee91c78de2050354.jpg)  
对应邻接表G

图的遍历广度优先遍历（BFS） (Breadth First Search)

BFS遍历序列: 0 1 2 3

时间复杂度: 邻接矩阵 $O(n^{2})$ 邻接表 $O(n + e)$

![](images/p15_0435582625d789a7d714664f49010986d0cb488d3c3d5ab0168b1675fb5fd2e3.jpg)  
图G6

![](images/p15_8e5d1defbca1d912622597f916c6fb3d0ed0df03de6eadf57e8c1cde02120925.jpg)  
对应邻接表G

---

<!-- 分块 16: p349-374 -->

## bok25 基礎 班、考研数据結構

## 图的应用

最小生成树

最短路径

## 最小生成树

![](images/p16_ce5a5c808609a5aec9f2298b7a58a4e04509963fa0d9258c83becd285038e629.jpg)

## 最小生成树

生成树：包含图中所有顶点的一个极小连通子图

![](images/p16_2856a7763ec17a54cd2f5f0f4da6c1c7e8564e1e4dc135d0e0b8027f4a68e1e3.jpg)  
方案一

## 最小生成树

最小生成树：各边代价之和最小的那棵生成树

性质：1.生成的边的数量一定是n- 1

2. 若原图存在权值相同的边，那么该图的最小生成树可能不唯一

![](images/p16_f1fb84a7d3a26be7048acf08d597a1422e5080254ea4a8a68d508f30cb719752.jpg)

对应最小生成树对应最小生成树

![](images/p16_f707c4aabd2101cf62a099dd3362fa0e5b2737ff234194e8b49d9ebd57e87487.jpg)  
不唯一情况

![](images/p16_7ac66020724ca401dcbf115c70f589c665d6baaad44aef4545725462e77df30b.jpg)

![](images/p16_1b5ae55d3bf36855bf9efb8c8c5bdf92fbbb0f81bb585220253b462bc630875a.jpg)

![](images/p16_a504a39a2ff3d11818fb5e025e6dbb08a5f365f745eb7a230fc2a8006489e851.jpg)

唯一情况

## 最小生成树

最小生成树：各边代价之和最小的那棵生成树

性质：1.生成的边的数量一定是n- 1

2. 若原图存在权值相同的边，那么该图的最小生成树可能不唯一

3. 若原图的边权值互不相等。那么该图的最小生成树唯一

4. 最小生成树中所有边的权值之和是所有生成树中最小的

## 最小生成树构造最小生成树的两种算法

## Prim算法 (适用于边稠密的图)

步骤：1. 初始时任取一顶点加入树T

2. 选择一个与当前T中顶点集合距离最近的顶点，并将其顶点和相应边加入T，每次操作后T的顶点数和边数都加一

3.直到所有顶点加入T，此时有n-1条边

## 最小生成树构造最小生成树的两种算法 Prim算法 (适用于边稠密的图)

1. 初始时任取一顶点加入树T

2. 选择一个与当前T中顶点集合距离最近的顶点，并将其顶点和相应边加入T，每次操作后T的顶点数和边数都加一

3. 直到所有顶点加入 T，此时有 n-1 条边

![](images/p16_5ae3030700b6ae5e645e97a9325409dc079c2ad1b7f653a5b2aa8ccc67ff9ec3.jpg)

## 最小生成树构造最小生成树的两种算法 Prim算法 (适用于边稠密的图)

1. 初始时任取一顶点加入树T

2. 选择一个与当前T中顶点集合距离最近的顶点，并将其顶点和相应边加入T，每次操作后T的顶点数和边数都加一

3.直到所有顶点加入T，此时有n-1条边

![](images/p16_a7d9f56c4c27c024de5e5bd5e41b49e918906d5c5d14d2d90129597694a66d3b.jpg)

时间复杂度: O(IVI²) 不依赖于E (边数)

MST（最小生成树）代价： $3+3+3+3+4+5=21$

![](images/p16_99c5363371403f5e0f749b5fded562c3212c5c32ce1216aa2a756ac002e4a68e.jpg)  
prim算法生成的最小生成树

## 最小生成树构造最小生成树的两种算法

## kruskal算法 (适用于边稀疏，顶点多的图)

步骤：1. 初始时为只有n个顶点而无边的非连通图T，每个顶点自成一个连通分量

2. 按照边的权值从小到大的顺序，选择当前未被选取且权值最小的边。若该边依附的顶点落在T中不同的连通分量上，则将此边加入T，否则舍弃此边而选择下一条

3. 直到T中所有顶点都在一个连通分量上

## 最小生成树构造最小生成树的两种算法kruskal算法(适用于边稀疏，顶点多的图)

1. 初始时为只有n个顶点而无边的非连通图T，每个顶点自成一个连通分量

2. 按照边的权值从小到大的顺序，选择当前未被选取且权值最小的边。若该边依附的顶点落在T中不同的连通分量上，则将此边加入T，否则舍弃此边二选择下一条

3. 直到T中所有顶点都在一个连通分量上

![](images/p16_0ba2eb6f196a589b287c2b76d3bd6c1c053f8f4c2c518a8985bc9f2b78290cb2.jpg)

## 最小生成树构造最小生成树的两种算法kruskal算法(适用于边稀疏，顶点多的图)

1. 初始时为只有n个顶点而无边的非连通图T，每个顶点自成一个连通分量

2. 按照边的权值从小到大的顺序，选择当前未被选取且权值最小的边。若该边依附的顶点落在T中不同的连通分量上，则将此边加入T，否则舍弃此边而选择下一条

3. 直到T中所有顶点都在一个连通分量上

![](images/p16_ae75c02e4112957c7d87dac8dd07f674bd0d9dac1348eb407d4e50ba92a58d18.jpg)

![](images/p16_0c1ea2957290ede4488a085e9e9a56aa7a93bddc44c2c9c80c748be8254f4ba1.jpg)

最小生成树构造最小生成树的两种算法kruskal算法(适用于边稀疏，顶点多的图)

Kruskal算法的时间复杂度为O(IEIlog2IEI)，其中IEI是边的个数由此可知，Kruskal算法复杂度与图中的顶点数无关，因此适用于稀疏图

![](images/p16_3c9163bcc9542682d828c4fcea25101a743f261d341b498df89f3b683c53bd0c.jpg)

![](images/p16_f0459263a6a3754b760d727f3e3ee0fe02cade7aade197726997b263d476e163.jpg)

## 最短路径

最短路径：1. 求某个源点到其余各顶点的最短路径（Dijkstra）

2. 求每一对顶点之间的最短路径 (Floyd)

## 最短路径 Dijkstra (求v0到各点最短路径)

步骤：1. 初始化三个数组信息

2. 观察final[]数组，若final[i]=0且dist[i]最小，则将final[i]改为1，收录该顶点vi到最优路径集合中

3. 对vi的邻接点vj做如下判断：

如果dist[i]+<vi,vj>的权值<dist[j]，则更新dist[j]与path[j]

![](images/p16_1dcfc04d765f4e5fafa9b0d7e9d3783e1265c4e3bf9bb094003d356477166574.jpg)

标注各顶点是否已找到最短路径 final[5]

最短路径长度 dist[5]

路径上的前驱 path[5]

数组下标

<table><tr><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>0</td><td>8</td><td>9</td><td>7</td><td>5</td></tr><tr><td>-1</td><td>4</td><td>1</td><td>4</td><td>0</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr></table>

遍历完毕，该数组为 $V_{0}$ 到各个顶点的最短距离

\*注意！Dijkstra不适用于边上带有负权值的图！

## 最短路径 Dijkstra (求v0到各点最短路径)

步骤：1. 初始化三个数组信息

2. 观察final[]数组，若final[i]=0且dist[i]最小，则将final[i]改为1，收录该顶点vi到最优路径集合中
3. 对vi的邻接点vj做如下判断：如果dist[i]+<vi,vj>的权值<dist[j]，则更新dist[j]与path[j]

## \*注意！Dijkstra不适用于边上带有负权值的图！

![](images/p16_59ad412159e4294bb6d6e96db4fa444944f44d179e6b2dcca0b26237e3acdd24.jpg)

标注各顶点是否已找到最短路径 final[3]

最短路径长度 dist[3]

路径上的前驱 path[3]

![](images/p16_105ea333a29804d92b112616f8105e3d7342b4b552d8616aee21f0bfb1b8bec4.jpg)

数组下标 0 1 2

## 最短路径 BFS方法(此代码为求解非带权图)

```txt
bool visited [MVNum]; // 定义一个数组用来记录图中的顶点是否被访问过
void BFS(Graph G, int v) // 广度优先搜索函数，G是图，v是起始顶点
{
    cout << v; // 输出当前顶点
    visited[v] = true; // 标记当前顶点为已访问
    InitQueue(Q); // 初始化一个队列Q
    EnQueue(Q, v); // 将起始顶点v入队

    while (!QueueEmpty(Q)) // 当队列不为空时循环
    {
    DeQueue(Q, u); // 队首元素出队，并将值赋给u
    // 遍历u的所有邻接顶点
    for (w = FirstAdjVex(G, u); w >= 0; w = NextAdjVex(G, u, w))
    {
    if (!visited[w]) // 如果邻接顶点w未被访问过
    {
    cout << w; // 输出顶点w
    visited[w] = true; // 标记顶点w为已访问
    EnQueue(Q, w); // 将顶点w入队
    }
    }
    }
}
```

```lisp
bool visited [MVNum]; // 定义一个数组用来记录图中的顶点是否被访问过
void BFS_distance(Graph G, int v)
int d[G.vexnum]; // 记录顶点距离的数组
{
    for (i = 0; i < G.vexnum; ++i)
    d[i] = ∞; // 初始化所有顶点的距离为无穷大，表示一开始所有顶点都不可达
    visited[v] = true; // 标记起始顶点为已访问
    d[v] = 0; // 起始顶点到自己的距离为0
    InitQueue(Q); // 初始化一个队列Q
    EnQueue(Q, v); // 将起始顶点v加入队列
    while (!QueueEmpty(Q)) // 当队列不为空时进行循环
    {
    DeQueue(Q, u); // 队首元素出队，此元素为当前正在处理的顶点
    // 遍历当前顶点u的所有邻接顶点
    for (w = FirstAdjVex(G, u); w >= 0; w = NextAdjVex(G, u, w))
    {
    if (!visited[w]) // 如果邻接顶点w未被访问过
    {
    visited[w] = true; // 标记顶点w为已访问
    d[w] = d[u] + 1; // 更新顶点w的距离，w的距离是u的距离加上1
    EnQueue(Q, w); // 将顶点w加入队列，以便后续遍历其邻接点
    }
    }
    }
}
```

## 最短路径 BFS方法(此代码为求解非带权图)

```txt
bool visited [MVNum]; // 定义一个数组用来记录图中的顶点是否被访问过
void BFS(Graph G, int v) // 广度优先搜索函数，G是图，v是起始顶点
{
    cout << v; // 输出当前顶点
    visited[v] = true; // 标记当前顶点为已访问
    InitQueue(Q); // 初始化一个队列Q
    EnQueue(Q, v); // 将起始顶点v入队

    while (!QueueEmpty(Q)) // 当队列不为空时循环
    {
    DeQueue(Q, u); // 队首元素出队，并将值赋给u
    // 遍历u的所有邻接顶点
    for (w = FirstAdjVex(G, u); w >= 0; w = NextAdjVex(G, u, w))
    {
    if (!visited[w]) // 如果邻接顶点w未被访问过
    {
    cout << w; // 输出顶点w
    visited[w] = true; // 标记顶点w为已访问
    EnQueue(Q, w); // 将顶点w入队
    }
    }
    }
}
```

```cs
bool visited [MVNum]; // 定义一个数组用来记录图中的顶点是否被访问过
void BFS_distance(Graph G, int v)
int d[G.vexnum]; // 记录顶点距离的数组
{
    for (i = 0; i < G.vexnum; ++i)
    d[i] = ∞; // 初始化所有顶点的距离为无穷大，表示一开始所有顶点都不可达

    visited[v] = true; // 标记起始顶点为已访问
    d[v] = 0; // 起始顶点到自己的距离为0

    InitQueue(Q); // 初始化一个队列Q
    EnQueue(Q, v); // 将起始顶点v加入队列

    while (!QueueEmpty(Q)) // 当队列不为空时进行循环
    {
    DeQueue(Q, u); // 队首元素出队，此元素为当前正在处理的顶点
    // 遍历当前顶点u的所有邻接顶点
    for (w = FirstAdjVex(G, u); w >= 0; w = NextAdjVex(G, u, w))
    {
    if (!visited[w]) // 如果邻接顶点w未被访问过
    {
    visited[w] = true; // 标记顶点w为已访问
    d[w] = d[u] + 1; // 更新顶点w的距离，w的距离是u的距离加上1
    EnQueue(Q, w); // 将顶点w加入队列，以便后续遍历其邻接点
    }
    }
    }
}
```

## 最短路径 BFS方法(此代码为求解非带权图)

```txt
bool visited [MVNum]; // 定义一个数组用来记录图中的顶点是否被访问过
void BFS(Graph G, int v) // 广度优先搜索函数，G是图，v是起始顶点
{
    cout << v; // 输出当前顶点
    visited[v] = true; // 标记当前顶点为已访问
    InitQueue(Q); // 初始化一个队列Q
    EnQueue(Q, v); // 将起始顶点v入队

    while (!QueueEmpty(Q)) // 当队列不为空时循环
    {
    DeQueue(Q, u); // 队首元素出队，并将值赋给u
    // 遍历u的所有邻接顶点
    for (w = FirstAdjVex(G, u); w >= 0; w = NextAdjVex(G, u, w))
    {
    if (!visited[w]) // 如果邻接顶点w未被访问过
    {
    cout << w; // 输出顶点w
    visited[w] = true; // 标记顶点w为已访问
    EnQueue(Q, w); // 将顶点w入队
    }
    }
    }
}
```

```lisp
bool visited [MVNum]; // 定义一个数组用来记录图中的顶点是否被访问过
void BFS_distance(Graph G, int v)
int d[G.vexnum]; // 记录顶点距离的数组
{
    for (i = 0; i < G.vexnum; ++i)
    d[i] = ∞; // 初始化所有顶点的距离为无穷大，表示一开始所有顶点都不可达
    visited[v] = true; // 标记起始顶点为已访问
    d[v] = 0; // 起始顶点到自己的距离为0
    InitQueue(Q); // 初始化一个队列Q
    EnQueue(Q, v); // 将起始顶点v加入队列
    while (!QueueEmpty(Q)) // 当队列不为空时进行循环
    {
    DeQueue(Q, u); // 队首元素出队，此元素为当前正在处理的顶点
    // 遍历当前顶点u的所有邻接顶点
    for (w = FirstAdjVex(G, u); w >= 0; w = NextAdjVex(G, u, w))
    {
    if (!visited[w]) // 如果邻接顶点w未被访问过
    {
    visited[w] = true; // 标记顶点w为已访问
    d[w] = d[u] + 1; // 更新顶点w的距离，w的距离是u的距离加上1
    EnQueue(Q, w); // 将顶点w加入队列，以便后续遍历其邻接点
    }
    }
    }
}
```

## 最短路径 BFS方法 （此代码为求解非带权图）

```txt
bool visited [MVNum]; // 定义一个数组用来记录图中的顶点是否被访问过
void BFS_distance(Graph G, int v)
int d[G.vexnum]; // 记录顶点距离的数组
{
    for (i = 0; i < G.vexnum; ++i)
    d[i] = ∞; // 初始化所有顶点的距离为无穷大，表示一开始所有顶点都不可达

    visited[v] = true; // 标记起始顶点为已访问
    d[v] = 0; // 起始顶点到自己的距离为0
    InitQueue(Q); // 初始化一个队列Q
    EnQueue(Q, v); // 将起始顶点v加入队列

    while (!QueueEmpty(Q)) // 当队列不为空时进行循环
    {
    DeQueue(Q, u); // 队首元素出队，此元素为当前正在处理的顶点
    // 遍历当前顶点u的所有邻接顶点
    for (w = FirstAdjVex(G, u); w >= 0; w = NextAdjVex(G, u, w))
    {
    if (!visited[w]) // 如果邻接顶点w未被访问过
    {
    visited[w] = true; // 标记顶点w为已访问
    d[w] = d[u] + 1; // 更新顶点w的距离，w的距离是u的距离加上1
    EnQueue(Q, w); // 将顶点w加入队列，以便后续遍历其邻接点
    }
    }
    }
}
```

![](images/p16_c9c19bd421fd3e2b80cbf96139bcbda425f3d4f697425eaeaf5e933500fbabb2.jpg)  
图G

## 最短路径 BFS方法(此代码为求解非带权图)

```lisp
bool visited [MVNum]; // 定义一个数组用来记录图中的顶点是否被访问过
void BFS_distance(Graph G, int v) 传入G,0
int d[G.vexnum]; // 记录顶点距离的数组
{
    for (i = 0; i < G.vexnum; ++i)
    d[i] = ∞; // 初始化所有顶点的距离为无穷大，表示一开始所有顶点都不可达

    visited[v] = true; // 标记起始顶点为已访问
    d[v] = 0; // 起始顶点到自己的距离为0
    InitQueue(Q); // 初始化一个队列Q
    EnQueue(Q, v); // 将起始顶点v加入队列

    while (!QueueEmpty(Q)) // 当队列不为空时进行循环
    {
    队列为空，跳出while
    DeQueue(Q, u); // 队首元素出队，此元素为当前正在处理的顶点
    // 遍历当前顶点u的所有邻接顶点
    for (w = FirstAdjVex(G, u); w >= 0; w = NextAdjVex(G, u, w))
    {
    邻接点全部处理完毕，跳出for
    if (!visited[w]) // 如果邻接顶点w未被访问过
    {
    visited[w] = true; // 标记顶点w为已访问
    d[w] = d[u] + 1; // 更新顶点w的距离，w的距离是u的距离加上1
    EnQueue(Q, w); // 将顶点w加入队列，以便后续遍历其邻接点
    }
    }
    }
}
```

![](images/p16_bd484fea3f0f0ee9e94165c989e59b76bed6276681c310576bd381e15e1d64fb.jpg)  
图G

![](images/p16_4f03be59de654a01a3f5f6f019ac6b7ba1a7a8896b3bc44aedf19b801a600924.jpg)

## 最短路径 BFS方法

<table><tr><td>d[5]</td><td>0</td><td>1</td><td>2</td><td>2</td><td>1</td></tr></table>

数组即为所求非带权图中V0到各顶点最短路径

![](images/p16_e8fd8ca72f638016f2e74497754bf91209ce75dae3d56524823b75bd61f86f39.jpg)  
图G

## 最短路径

最短路径：1. 求某个源点到其余各顶点的最短路径（Dijkstra）

2. 求每一对顶点之间的最短路径 (Floyd)

## 最短路径 Floyd

步骤：1. 初始化矩阵

2. 选择顶点i作为中转点

$$
\begin{array}{c c c c c} & 1 & 2 & 3 & 4 \\ 1 & 0 & 5 & \infty & 1 0 \\ 2 & \infty & 0 & 3 & \infty \\ 3 & 4 & \infty & 0 & 1 \\ 4 & \infty & 7 & \infty & 0 \end{array}
$$

A-1

![](images/p16_91963f5db63d31b5d0ab8aa6c2b4f2fba656794c6c4dace5854de63045952b13.jpg)

## 最短路径 Floyd

步骤：1. 初始化矩阵

2. 选择顶点i作为中转点

$$
\begin{array}{c c c c c} & 1 & 2 & 3 & 4 \\ 1 & 0 & 5 & 8 & 9 \\ 2 & 7 & 0 & 3 & 4 \\ 3 & 4 & 8 & 0 & 1 \\ 4 & 1 4 & 7 & 1 0 & 0 \end{array}
$$

A4

![](images/p16_15fdc983387286d81588cd8e51a167312f86554fc47e200d56129ecf84bca2e8.jpg)

Floyd算法的时间复杂度为O（IVI³）允许有负权值的边，但不允许包含带负权值的边组成的回路

## 最短路径 Floyd

步骤：1. 初始化矩阵 2. 选择顶点i作为中转点

$$
\begin{array}{c c c c} & 1 & 2 & 3 \\ 1 & 0 & 2 & \infty \\ 2 & \infty & 0 & - 3 \\ 3 & 1 & \infty & 0 \end{array}
$$

Floyd算法的时间复杂度为O（IVI³）允许有负权值的边，但不允许包含带负权值的边组成的回路

![](images/p16_311d765a1d35235198f8a668e4b7cd09aa82537a220ee2a68e54863fdc9b61bb.jpg)

---

<!-- 分块 17: p375-392 -->

## bok25 基礎 班、考研数据結構

## 有向无环图DAG

关键路径

## 有向无环图DAG

定义：不存在环的有向图，简称DAG图

## 有向无环图DAG

定义：不存在环的有向图，简称DAG图

表达式中的应用: $(x + y) ^ {*} ((x + y) / x)$

![](images/p17_01c651f2684d1e158bb85a0aca2adb5acc9f7997baa1fef91213d6845c85d912.jpg)

如何利用有向无环图将它化简?
1. 不能出现重复的操作数顶点
2. 尽可能化简

## 有向无环图DAG

定义：不存在环的有向图，简称DAG图

表达式中的应用: $(x + y) ^ {*} ((x + y) / x)$

![](images/p17_66efa93b7a31e727eab1d85fb260acf4602b84e679bfb13e7f5c34c36fb8e56a.jpg)

1. 不能出现重复的操作数顶点  
2. 尽可能化简

## 拓扑排序 AOV网(Activity On Vertex Network)

用顶点表示活动，用弧表示活动间的优先关系，这样的有向图称为AOV网

若网中的所有顶点都在它的拓扑序列中，则该AOV网不存在环

拓扑排序：将AOV网中的所有顶点排成一个线性序列，且满足：若在AOV网中从顶点vi到vj有一条路径，则该线性序列中的顶点vi必定在顶点vj之前（在每个活动开始时，保证它的所有前驱活动都已完成）

![](images/p17_be6f515bf1c92652b3f6de5216f8139ac43fde97477a6dbe9286a49a099920b4.jpg)

## 拓扑排序 如何进行拓扑排序?

步骤：1. 在有向图中选择一个无前驱的顶点并输出它

2. 从图中删除该顶点和所有从它发射出去的弧

重复前两步操作，直到不存在无前驱的顶点

若此时输出的顶点数小于有向图中的顶点数，则图中存在环

否则输出的顶点序列即为该图的一个拓扑序列

## 拓扑排序 如何进行拓扑排序?

步骤：1. 在有向图中选择一个无前驱的顶点并输出它

2. 从图中删除该顶点和所有从它发射出去的弧

重复前两步操作，直到不存在无前驱的顶点

若此时输出的顶点数小于有向图中的顶点数，则图中存在环

否则输出的顶点序列即为该图的一个拓扑序列

![](images/p17_1cfdc2259d337c434bfa333fa62e9ff9fcbdb479719855ce00dee01cbcfd46ea.jpg)

## 拓扑排序 如何进行拓扑排序?

步骤：1. 在有向图中选择一个无前驱的顶点并输出它

2. 从图中删除该顶点和所有从它发射出去的弧

重复前两步操作，直到不存在无前驱的顶点

若此时输出的顶点数小于有向图中的顶点数，则图中存在环

否则输出的顶点序列即为该图的一个拓扑序列

![](images/p17_2d64cd4d73019f679c9b6543497814ea5467cda6a53aac0922bcb29bc0438e37.jpg)  
拓扑排序输出序列: $V_{1} V_{2} V_{5} V_{4} V_{3} V_{6} V_{7}$ (其中一种)

## 拓扑排序 代码实现

```c
// 访问标记数组，标记图中的顶点是否被访问过
bool visited [MVNUM];

// 对图G进行深度优先遍历
void DFSTraverse(Graph G)
{
    // 初始化所有顶点的访问标记为false（未访问）
    for (v=0; v<G.vexnum; ++v)
    visited [v]=false;
    // 时间戳初始化为0
    time=0;
    // 遍历图中的每个顶点
    for (v=0; v<G.vexnum; ++v)
    // 如果该顶点未被访问，从该顶点开始进行深度优先搜索
    if (!visited[v]) DFS(G,v);
}

// 从顶点v开始进行深度优先搜索
void DFS(Graph G, int v)
{
    // 标记当前顶点v为已访问
    visited [v]=TRUE;
    // 访问当前顶点v
    visit(v);
    // 遍历v的所有邻接顶点
    for (w=FirstNeighbor(G,v); w>=0; w=NextNeighbor(G,v,w))
    // 如果邻接顶点未被访问，递归地对其进行深度优先搜索
    if (!visited[w]) DFS(G,w);
    // 遍历完成后，增加时间戳，并记录顶点v的完成时间
    time=time+1;
    finishTime[v]=time;
}
```

## 拓扑排序 代码实现

```c
// 访问标记数组，标记图中的顶点是否被访问过
bool visited[MVNUM];

// 对图G进行深度优先遍历
void DFSTraverse(Graph G)    传入图G
{
    // 初始化所有顶点的访问标记为false（未访问）
    for(v=0; v<G.vexnum; ++v)
    visited[v]=false;
    // 时间戳初始化为0
    time=0;
    // 遍历图中的每个顶点
    for(v=0; v<G.vexnum; ++v) v=4
    // 如果该顶点未被访问，从该顶点开始进行深度优先搜索
    if(!visited[v]) DFS(G,v); visited[4]=1
}
// 从顶点v开始进行深度优先搜索
void DFS(Graph G, int v)
{
    // 标记当前顶点v为已访问
    visited[v]=TRUE;
    // 访问当前顶点v
    visit(v);
    // 遍历v的所有邻接顶点
    for(w=FirstNeighbor(G,v); w>=0; w=NextNeighbor(G,v,w))
    // 如果邻接顶点未被访问，递归地对其进行深度优先搜索
    if(!visited[w]) DFS(G,w);
    // 遍历完成后，增加时间戳，并记录顶点v的完成时间
    time=time+1;
    finishTime[v]=time;
} time=5
```

![](images/p17_ae1507284dc70958bde5fa7a98c6ad540c4da534193d491b650fa82a05c648eb.jpg)  
图G

<table><tr><td rowspan="2">finishtime[5]</td><td>3</td><td>2</td><td>4</td><td>5</td><td>1</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td rowspan="2">visited[5]</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr></table>

## 拓扑排序 代码实现

<table><tr><td rowspan="2">finishtime[5]</td><td>3</td><td>2</td><td>4</td><td>5</td><td>1</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr></table>

![](images/p17_03f50efc7984980e3eec04f43e20fc954132e3e0376db9c8daa445fb683ff4d8.jpg)  
图G

## 关键路径

## AOV网

用顶点表示活动，用弧表示活动间的优先关系，这样的有向图称为AOV网

## AOE网

用顶点表示事件，而弧表示活动，弧上的权值表示完成该活动的开销

## 关键路径

## AOE网

用顶点表示事件，而弧表示活动，弧上的权值表示完成该活动的开销

AOE网常用于规划工程，由于整个工程只有一个开始点和完成点，所以在正常情况下，网中只会有一个入度为0的点，称为源点。也只有一个出度为0的点，称为汇点

从源点到汇点的带权路径长度最长的路径，称为关键路径

关键路径上的活动（弧）称为关键活动，这些活动是影响工程进度的关键，它们的提前和延期将使整个工程提前或延期

## 关键路径

事件 $V_{i}$ 的最早发生时间 $V_{e}$

事件 $V_{i}$ 的最迟发生时间 $V_{I}$

活动 $a_{i}$ 的最早开始时间 $\mathbf{e}$

活动 $a_{i}$ 的最迟开始时间I

![](images/p17_89aa6b9be2b236a34e5010416d557a45573bf3384cc09c987853d35e2c7522a9.jpg)

## 关键路径

事件 $V_{i}$ 的最早发生时间 $V_{e}$

事件 $V_{i}$ 的最迟发生时间 $V_{I}$

活动a $_{i}$ 的最早开始时间e

活动 $a_i$ 的最迟开始时间I

![](images/p17_bdda41e391cacd9fc0f576b8739102a8fecf17bbc02bccf681a5465448a882fc.jpg)

一个事件要想发生，那么它前面的活动必须全部结束才可以

每个顶点（事件）的最迟开始时间要根据顺序从汇点开始倒推

弧（活动）的最早开始时间e等于该弧起点顶点的ve

弧（活动）的最迟开始时间I等于该弧终点的顶点的vi减去该弧持续的时间

## 关键路径

事件 $V_{i}$ 的最早发生时间 $V_{e}$ 事件 $V_{i}$ 的最迟发生时间 $V_{I}$ 活动 $a_{i}$ 的最早开始时间 $e$ 活动 $a_{i}$ 的最迟开始时间 $I$

<table><tr><td></td><td> $a_1$ </td><td> $a_2$ </td><td> $a_3$ </td><td> $a_4$ </td><td> $a_5$ </td><td> $a_6$ </td><td> $a_7$ </td><td> $a_8$ </td></tr><tr><td>e(i)</td><td>0</td><td>0</td><td>3</td><td>3</td><td>2</td><td>2</td><td>6</td><td>6</td></tr><tr><td>l(i)</td><td>1</td><td>0</td><td>4</td><td>4</td><td>2</td><td>5</td><td>6</td><td>7</td></tr><tr><td>l(i)-e(i)</td><td>1</td><td>0</td><td>1</td><td>1</td><td>0</td><td>3</td><td>0</td><td>1</td></tr></table>

![](images/p17_bceb41497edcf1360432dec4006204653df8a710156769e624be7a9c71759d71.jpg)

一个事件要想发生，那么它前面的活动必须全部结束才可以

每个顶点（事件）的最迟开始时间要根据顺序从汇点开始倒推

弧（活动）的最早开始时间e等于该弧起点顶点的ve

弧（活动）的最迟开始时间I等于该弧终点的顶点的vI减去该弧持续的时间

## 关键路径 注意事项

1. 关键路径并不唯一

2. 关键路径是权值之和最大的那条路径

3. 增加关键路径上的任一关键活动的持续时间，一定会延长整个工期

4. 缩短关键路径，并不一定导致整个工期加快

\- 如果只有一条关键路径，缩短关键路径，一定导致整个工期加快

\- 如果有多条关键路径，缩短关键路径，不一定导致整个工期加快因为缩短了路径长度的那条关键路径可能不再是关键路径

---

<!-- 分块 18: p393-410 -->

## bok25 基礎 班、考研数据結構

## 线性表的查找

顺序查找

折半查找

分块查找

## 查找概念介绍

查找表：由同一类型的数据元素(或记录)构成的集合 (待查找的一大堆数据)

关键字：数据元素(或记录)中某个数据项的值，用它可以标识一个数据元素（查找的对象）

平均查找长度ASL：为确定记录在查找表中的位置，需和给定值进行比较的关键字个数的期望值，称为查找算法在查找成功时的平均查找长度

![](images/p18_efba150ec84b5a3dbe5f2a4ca612f9c617656d16169ccd37d915cd505a60cf94.jpg)

其中， $P_{i}$ 为查找表中第 $i$ 个记录的概率 $\sum_{i=1}^{n} p_{i}=1, C_{i}$ 为找到表中其关键字与给定值相等的第 $i$ 个记录所需进行的对比次数

## 查找概念介绍

$$
\sum_ {i = 1} ^ {n} p _ {i} c _ {i}
$$

平均查找长度ASL：为确定记录在查找表中的位置，需和给定值进行比较的关键字个数的期望

值，称为查找算法在查找成功时的平均查找长度

其中， $P_{i}$ 为查找表中第 $i$ 个记录的概率 $\sum_{i=1} p_{i}=1, C_{i}$ 为找到表中其关键字与给定值相等的第 $i$ 个记录时，和给定值已进行过比较的关键字个数

求：在以下数组中顺序查找成功的平均查找长度

$$
\boxed {1} \quad \boxed {2} \quad \boxed {3} \quad \boxed {4} \quad \boxed {5} \quad \boxed {6} \quad \boxed {7}
$$

查找成功的情况下, 查找的数据必然存在于查找表中即查找1,2,3...7的概率均为 $\frac{1}{7}$

$$
\sum_ {i = 1} ^ {n} p _ {i} c _ {i} = \frac {1}{7} (1 + 2 + 3 + 4 + 5 + 6 + 7)
$$

在每一个位置查找成功的概率

该位置的比较次数

## 顺序查找 折半查找 分块查找

## 顺序查找

## 从表的一端逐个比较到另一端

```txt
typedef struct{
    KeyType key; //关键字域
    InfoType otherinfo; //其他域
}ElemType;
```

## 数据元素类型定义

```txt
typedef struct{
    ElemType *R; // 存储空间基地址
    int length; // 当前长度
} SSTable;
```

顺序表的定义

```txt
int Search_Seq(SSTable ST, KeyType key)
{// 在顺序表 ST 中顺序查找其关键字等于 key 的数据元素。
//若找到，则函数值为该元素 在表中的位置，否则为 0
    for (i=ST.length; i>=1; --i)
    if (ST.R[i].key==key) return i; //从后往前查找
    return 0;
}
```

算法描述

## 顺序查找

从表的一端逐个比较到另一端

```txt
int Search_Seq(SSTable ST, KeyType key)
{// 在顺序表 ST 中顺序查找其关键字等于 key 的数据元素。
//若找到，则函数值为该元素在表中的位置，否则为0
ST.R[0].key=key; //“监视哨”
for(i=ST.length;ST.R[i].key!=key;--i); //从后往前找
return i;
}
```

## 时间复杂度: $O(n)$

优点：算法简单，对表结构无任何要求，适用于顺序和链式存储

缺点：平均查找长度较大，查找效率较低，所以当n很大时，不宜采用顺序查找

## 折半查找（二分查找）

使用要求：1. 线性表必须用顺序存储

2. 线性表必须有序排列

## 折半查找（二分查找）

```txt
int Search_Bin(SSTable ST, KeyType key)
{// 在有序表 ST 中折半查找其关键字等于 key 的数据元素。
//若找到，则函数值为该元素在表中的位置，否则为0
    low=1; high=ST.length; //置查找区间初值
    while(low<=high)
    {
    mid=(low+high)/2;
    if(key==ST.R[mid].key) return mid;    //找到待查元素
    else if(key<ST.R[mid].key) high=mid-1; //继续在前一子表进行查找
    else low=mid+1; //继续在后一子表进行查找
    }//while
    return 0; //表中不存在待查元素
}
```

## 折半查找（二分查找）

使用要求：1. 线性表必须用顺序存储

2. 线性表必须有序排列

![](images/p18_93b0e72e34bed81f395901aab763414384aff5eff677e0450015154cd2ea3f1b.jpg)  
查找成功时的查找长度为从根节点到目的节点路径上的节点数  
查找失败的查找长度为从根节点到对应失败节点的父节点路径上的节点数  
折半查找时间复杂度为 $O(\log_2 n)$

折半查找（二分查找）

使用要求：1. 线性表必须用顺序存储  
2. 线性表必须有序排列

4

查找表

7

<table><tr><td>2</td><td>3</td><td>4</td><td>6</td><td>7</td><td>8</td></tr></table>

2

对应决策树

失败

3

失败

失败

6

失败

失败

8

失败

失败

查找成功时的查找长度为从根节点到目的节点路径上的节点数  
查找失败的查找长度为从根节点到对应失败节点的父节点路径上的节点数

$$
\begin{array}{r l} \mathrm{ASL} _ {\text {成功}} & = (1 + 2 + 2 + 3 + 3 + 3) / 6 = \frac {1 4}{6} = \frac {7}{3} \\ \mathrm{ASL} _ {\text {失败}} & = (2 + 3 + 3 + 3 + 3 + 3 + 3) / 7 = \frac {2 0}{7} \end{array}
$$

## 分块查找 (索引顺序查找)

分块查找
(索引顺序查找)  
假设此时查找key=38  
![](images/p18_f682be8974c9fd1ea84a47b05c96c4f658036d3f97bbf6b91403ca602b4d9cae.jpg)  
存储x ≤ 22  
存储22 < x ≤ 48  
存储 $48 < x \leq 86$

## 分块查找 (索引顺序查找)

## 假设此时查找key=38

1. 对比最大关键字
22<key<48，从起始地址7开始找，到12截止

![](images/p18_6de3b3f86de0e385320927fe2f1d9e8dda4e2c759e748d03a22e1f867daadb9b.jpg)  
存储x ≤ 22  
存储 $33 < x \leq 60$

## 分块查找 (索引顺序查找)

## 假设此时查找key=38

1. 对比最大关键字
22<key<48，从起始地址7开始找，到12截止

索引表

存储x ≤ 22存储 $33 < x \leq 60$ 分块查找
(索引顺序查找)

分块查找
(索引顺序查找)  
![](images/p18_cfb5063ab81034ce1387d70c2b8da2b50b1520bcbd8ab9254e84ab3e57995789.jpg)  
分块查找的平均查找长度为: $ASL_{bs}=L_{b}+L_{w}$  
$L_{b}$ : 查找索引表确定所在块的平均查找长度 $L_{w}$ : 在块中查找元素的平均查找长度

![](images/p18_375f912b25e8db061809e0effe9664a5445a2d4c15a1fd36b2683c249ca3f10c.jpg)  
分块查找的平均查找长度为: $ASL_{bs}=L_b+L_w$

$$
= \frac {1}{b} \sum_ {j = 1} ^ {b} j + \frac {1}{s} \sum_ {i = 1} ^ {s} i = \frac {b + 1}{2} + \frac {s + 1}{2} = \frac {1}{2} (\frac {n}{s} + s) + 1
$$

$L_{b}$ : 查找索引表确定所在块的平均查找长度 $L_{w}$ : 在块中查找元素的平均查找长度

每块查找的概率为 $1 / \mathrm{b}$ , 块中每个记录的查找概率为 $1 / \mathrm{s}$ 长度为 $n$ 的表均匀地分成 $b$ 块, 每块含有 $s$ 个记录, 即 $b = \lceil n / s \rceil$

存储 $33 < x \leq 60$

## 分块查找 (索引顺序查找)

![](images/p18_205c1dcd8b10aa14c1200678afcb4006158c95d719387a513b3f712d86d9e8c4.jpg)

分块查找的平均查找长度为: $ASL_{bs} = L_b + L_w$

$$
= \frac {1}{b} \sum_ {j = 1} ^ {b} j + \frac {1}{s} \sum_ {i = 1} ^ {s} i = \frac {b + 1}{2} + \frac {s + 1}{2} = \frac {1}{2} (\frac {n}{s} + s) + 1
$$

查找索引表的过程还可优化为折半查找 $\mathrm{ASL}_{\mathrm{bs}}^{\prime} \approx \log_2 \left( \frac{n}{s} + 1 \right) + \frac{s}{2}$

---

<!-- 分块 19: p411-436 -->

## bok25 基礎 班、考研数据結構

## 二叉排序树

## (二叉搜索树)

## 二叉排序树

## (二叉搜索树)

性质：· 若它的左子树不空，则左子树上所有节点的值均小于它的根节点的值。

\- 若它的右子树不空，则右子树上所有节点的值均大于它的根节点的值。

\- 它的左右子树也分别为二叉排序树

中序遍历一棵二叉树时可以得到一个结点值递增的有序序列

## 二叉排序树结构体

## (二叉搜索树)

```c
// 定义一个元素类型的结构体，用于存储二叉搜索树的节点数据
typedef struct 
{
    KeyType key; // 键类型，用于比较节点
    InfoType otherinfo; // 附加信息类型，用于存储除键之外的其他信息
}ElemType;

// 定义一个二叉搜索树节点的结构体
typedef struct BSTNode 
{
    ElemType data; // 节点数据，包含键和其他信息
    struct BSTNode *lchild, *rchild; // 指向左子节点和右子节点的指针
}BSTNode, *BSTree; // BSTNode为节点类型，
// BSTree为指向BSTNode的指针类型，代表整个二叉搜索树
```

## 二叉排序树查找规则

## (二叉搜索树)

\- 若二叉排序树为空，则查找失败，返回空指针

\- 若二叉排序树非空，将给定值key与根节点的关键字T->data.key进行比较

若key等于T->data.key，则查找成功，返回根节点地址

若key小于T->data.key，则递归查找左子树

若key大于T->data.key，则递归查找右子树

## 二叉排序树查找规则

## (二叉搜索树)

\- 若二叉排序树为空，则查找失败，返回空指针

\- 若二叉排序树非空，将给定值key与根节点的关键字T->data.key进行比较

若key等于T->data.key，则查找成功，返回根节点地址

若key小于T->data.key，则递归查找左子树

若key大于T->data.key，则递归查找右子树

## 37<45，左子树中继续寻找

![](images/p19_df2f3f9ae215435089e94e112460a0087effca6723c356cfd90df4e9d8079891.jpg)  
例：在该二叉排序树中查找key=37

## 二叉排序树查找规则

## (二叉搜索树)

\- 若二叉排序树为空，则查找失败，返回空指针

\- 若二叉排序树非空，将给定值key与根节点的关键字T->data.key进行比较

若key等于T->data.key，则查找成功，返回根节点地址

若key小于T->data.key，则递归查找左子树

若key大于T->data.key，则递归查找右子树

![](images/p19_03d3bbed8944c80d50de51e3ada828d2b7daeadf2b296a50adb0362111399a1d.jpg)  
二叉排序树

例2：在该二叉排序树中查找key=54

## 二叉排序树查找规则

(二叉搜索树)

若二叉排序树为空，则查找失败，返回空指针

\- 若二叉排序树非空，将给定值key与根节点的关键字T->data.key进行比较

若key等于T->data.key，则查找成功，返回根节点地址

若key小于T->data.key，则递归查找左子树

若key大于T->data.key，则递归查找右子树

## 54>45，右子树中继续寻找

![](images/p19_9921955411edffd084389577454436b29bc44db50f810d9a07a80b0e88241df4.jpg)  
例2：在该二叉排序树中查找key=54

## 二叉排序树代码呈现

## (二叉搜索树)

```txt
BSTree SearchBST(BSTree T, KeyType key)
```

```txt
{ // 在根指针 T 所指二叉排序树中递归地查找某关键字等于 key 的数据元素
```

```txt
// 若查找成功，则返回指向该数据元素节点的指针，否则返回空指针
```

```txt
if(( !T ) || key==T->data.key) return T; //查找结束
else if(key<T->data.key) return SearchBST(T->lchild,key); //在左子树中继续查找
else return SearchBST(T->rchild,key); //在右子树中继续查找
```

## 二叉排序树 ASL计算 (Average Search Length)

(二叉搜索树)

平均查找长度ASL：为确定记录在查找表中的位置，需和给定值进行比较的关键字个数的期望值，称为查找算法在查找成功时的平均查找长度

$$
\sum_ {i = 1} ^ {n} p _ {i} c _ {i}
$$

其中， $P_{i}$ 为查找表中第 $i$ 个记录的概率，且 $\sum_{i=1}^{n} p_{i}=1$ ，一般情况下，查找表中关键字的 $P_{i}$ 都默认相同，并且为 $\frac{1}{n}$ 。 $C_{i}$ 为找到表中其关键字与给定值相等的第 $i$ 个记录所需进行的对比次数计算出查找表中每个关键字对应的 $P_{i}$ 和 $C_{i}$ 相乘并求和后即为查找表查找成功的平均查找长度 ASL

## 二叉排序树 ASL计算 (Average Search Length)

(二叉搜索树)

平均查找长度ASL：为确定记录在查找表中的位置，需和给定值进行比较的关键字个数的期望值，称为查找算法在查找成功时的平均查找长度

其中， $P_{i}$ 为查找表中第 $i$ 个记录的概率，且 $\sum_{i=1}^{n} p_{i}=1$ ，一般情况下，查找表中关键字的 $P_{i}$ 都默认相同，并且为 $\frac{1}{n}$

$C_{i}$ 为找到表中其关键字与给定值相等的第i个记录所需进行的对比次数

计算出查找表中每个关键字对应的Pi和Ci相乘并求和后即为查找表查找成功的平均查找长度ASL

![](images/p19_2495c1f3866d7fe7eb56d35199e12cdf17be4714984fb7beccbcf5ea1e0f8cc0.jpg)  
二叉排序树T

## 二叉排序树 ASL计算 (Average Search Length)

## (二叉搜索树)

平均查找长度ASL：为确定记录在查找表中的位置，需和给定值进行比较的关键字个数的期望值，称为查找算法在查找成功时的平均查找长度

其中， $P_{i}$ 为查找表中第 $i$ 个记录的概率，且 $\sum_{i=1}^{n} p_{i}=1$ ，一般情况下，查找表中关键字的 $P_{i}$ 都默认相同，并且为 $\frac{1}{n}$

$C_{i}$ 为找到表中其关键字与给定值相等的第i个记录所需进行的对比次数

计算出查找表中每个关键字对应的Pi和Ci相乘并求和后即为查找表查找成功的平均查找长度ASL

![](images/p19_b7dc428b84c265e649eed68fb4781374a5ea188c6c15bc2469046a54c614a5c6.jpg)  
二叉排序树T'

$$
A S L _ {T ^ {\prime}} = \frac {1}{6} (1 + 2 + 3 + 4 + 5 + 6) = \frac {2 1}{6} = \frac {7}{2}
$$

![](images/p19_b044c2f69e1589f7aa42ab9a0655f6ddcb5cf8397aa8db3025dccd1d850612d9.jpg)  
二叉排序树T

$$
A S L _ {T} = \frac {7}{3}
$$

## 二叉排序树 ASL计算 (Average Search Length)

(二叉搜索树)

![](images/p19_81cf3bb1620a62e92b921c2bff9934b5c679dd34d159ad746763e67c306f5ad6.jpg)

二叉排序树T'

![](images/p19_5c1a2a4e391d92de66c61c596c88e863e397855909e2f75df94815e3a8da53e3.jpg)

二叉排序树T

$$
A S L _ {T ^ {\prime}} = \frac {7}{2}
$$

二叉搜索树
(Binary Search Tree)

$$
A S L _ {T} = \frac {7}{3}
$$

对于这种树型均衡，即左右子树高度之差的绝对值不超过1的BST（即AVL，下节课就会学习），ASL的数量级是 $\log_{2}n$ 平衡二叉树(英文名来自发明者)G. M. Adelson-VelskyE. M. Landis

而对于这种树型不均衡的细狗树，它的ASL数量级是n基于树是基本平衡的平均情况下，查找的时间复杂度为 $O(\log_{2} n)$

## 二叉排序树

(二叉搜索树)

## 插入操作

## 二叉排序树 插入操作

## (二叉搜索树)

插入操作以查找为基础，新插入的节点一定是叶子结点，

并且是查找不成功时查找路径上访问的最后一个节点的左孩子或右孩子节点

流程：• 若二叉排序树为空，则将待插入节点\*S作为根节点插入空树

\- 若二叉排序树非空，则将key与根节点的关键字T->data.key进行比较：

若key小于T->data.key，则将\*S插入左子树

若key大于T->data.key，则将\*S插入右子树

## 二叉排序树 插入操作

## (二叉搜索树)

插入操作以查找为基础，新插入的节点一定是叶子结点，

并且是查找不成功时查找路径上访问的最后一个节点的左孩子或右孩子节点

流程：• 若二叉排序树为空，则将待插入节点\*S作为根节点插入空树

\- 若二叉排序树非空，则将key与根节点的关键字T->data.key进行比较：

若key小于T->data.key，则将\*S插入左子树

若key大于T->data.key，则将\*S插入右子树

## 二叉排序树 插入操作

(二叉搜索树)

```txt
// 定义一个向二叉搜索树插入新元素的函数
// T 是对二叉搜索树的引用，e 是需要插入的元素
void InsertBST(BSTree &T, ElemType e)
{
    // 如果树是空的，或者找到了应该插入新节点的位置
    if(T == NULL)
    {
    // 创建一个新的节点
    BSTNode *S = new BSTNode;
    S->data = e; // 设置新节点的数据为e
    S->lchild = S->rchild = NULL; // 新节点的左右子节点设置为NULL
    T = S; // 将新节点链接到树上
    }
    else if(e.key < T->data.key)
    // 如果e的键小于当前节点的键，递归地在当前节点的左子树中插入e
    InsertBST(T->lchild, e);
    else if(e.key > T->data.key)
    // 如果e的键大于当前节点的键，递归地在当前节点的右子树中插入e
    InsertBST(T->rchild, e);
    // 如果e的键等于当前节点的键，则不进行操作，因为BST中不允许键值重复
}
```

二叉排序树插入的基本过程是查找, 所以时间复杂度同查找一样, 是O(log2n)

## 二叉排序树

(二叉搜索树)

## 删除操作

## 二叉排序树删除操作

## (二叉搜索树)

流程：· 若删除的节点为叶子结点：

\- 直接删除

\- 若删除的节点不是叶子结点:

○ 删除节点有左或右孩子：删除后左/右孩子上位；

删除节点有左、右孩子：查找删除节点右子树的最左下孩子，让其与删除节点交换，转换为删除节点为叶子结点的情况

## 二叉排序树 删除操作代码部分

```c
void DeleteBST(BSTree &T, KeyType key) {
    BSTree p = T, f = NULL; // p为当前节点，f为p的父节点
    // 从根节点开始查找关键字等于key的节点*p
    while (p) {
    if (p->data.key == key) break; // 找到目标节点，跳出循环
    f = p; // 更新父节点
    if (p->data.key > key) p = p->lchild; // 向左子树查找
    else p = p->rchild; // 向右子树查找
    }
    if (!p) return; // 没有找到目标节点，直接返回

    BSTree q = p;
    // 被删除节点*p左右子树均不空
    if (p->lchild && p->rchild) {
    BSTree s = p->lchild; // 寻找*p的左子树中的最大节点
    while (s->rchild) { // 寻找最右节点
    q = s; // q指向s的父节点
    s = s->rchild;
    }
}

p->data = s->data; // 将s的数据复制到p中
// 调整s的父节点的子节点指针
if (q != p) q->rchild = s->lchild; // s不是p的直接左子节点
else q->lchild = s->lchild; // s是p的直接左子节点
delete s; // 删除节点s
} else if (!p->rchild) { // 无右子树，直接用左子树替换
p = p->lchild;
} else if (!p->lchild) { // 无左子树，直接用右子树替换
p = p->rchild;
}

// 将p所指的子树挂接到其双亲节点f相应的位置
if (!f) T = p; // f为NULL，意味着删除的是根节点
else if (q == f->lchild) f->lchild = p; // p是f的左子节点
else f->rchild = p; // p是f的右子节点
delete q; // 删除原节点q

同插入一样，删除的基本操作也是查找，因此时间复杂度仍然是O(log2n)
对于需要经常进行插入、删除和查找运算的表，采用二叉排序树比较好
```

## 二叉排序树

(二叉搜索树)

## 创建操作

## 二叉排序树创建操作

## (二叉搜索树)

流程：· 将二叉排序树T初始化为空树

\- 读入一个关键字为key的节点

\- 如果读入的关键字key不是输入结束标志，则循环执行以下操作：

将此节点按照插入的流程插入到二叉排序树T中

\- 读入一个关键字为key的节点

## 二叉排序树创建操作

## (二叉搜索树)

流程：· 将二叉排序树T初始化为空树

\- 读入一个关键字为key的节点

\- 如果读入的关键字key不是输入结束标志，则循环执行以下操作：

将此节点按照插入的流程插入到二叉排序树T中

\- 读入一个关键字为key的节点

插入序列: 45 24 53 12 90

## 二叉排序树 创建操作

(二叉搜索树)

流程：· 将二叉排序树T初始化为空树

\- 读入一个关键字为key的节点

\- 如果读入的关键字key不是输入结束标志，则循环执行以下操作：

将此节点按照插入的流程插入到二叉排序树T中

\- 读入一个关键字为key的节点

![](images/p19_40bd09f0e24fe508bda6da5abef33df6abafeb18bc71b64a884334af87f76cd7.jpg)

插入序列:

## 二叉排序树 创建操作代码部分

(二叉搜索树)

```txt
void CreatBST(BSTree &T) {
    T = NULL; // 初始化二叉搜索树，根节点设置为NULL
    cin >> e; // 从标准输入读取一个元素到e
    while (e.key != ENDFLAG) { // 当读取的元素的关键字不是结束标志时
    InsertBST(T, e); // 调用InsertBST函数，将当前元素e插入到二叉搜索树T中
    cin >> e; // 继续从标准输入读取下一个元素到e
    }
}
```

假设有 $n$ 个节点, 则需要 $n$ 次插入操作, 而插入一个节点的算法时间复杂度为 $O(\log_2 n)$ 所以创建二叉排序树算法的时间复杂度为 $O(n \log_2 n)$

## 二叉排序树 (二叉搜索树)

## 查找 插入 删除 创建

O(log2n)

O(log₂n)

O(log₂n)

$O(n)*O(\log_{2}n)$ $O(n\log_{2}n)$

---

<!-- 分块 20: p437-502 -->

## bok25 基礎 班、考研数据結構

## 平衡二叉树 AVL

## 平衡二叉树定义

AVL

平衡二叉树或者是空树，或者是具有以下特征的二叉排序树

\- 左子树和右子树的深度之差的绝对值不超过1

\- 左子树和右子树也是平衡二叉树

## 平衡二叉树定义

AVL

平衡二叉树或者是空树，或者是具有以下特征的二叉排序树

\- 左子树和右子树的深度之差的绝对值不超过1

\- 左子树和右子树也是平衡二叉树

一棵平衡二叉树必定是一棵二叉排序树

AVL上的节点的左子树和右子树的深度之差称为平衡因子。

它只可能是-1、0、1。

只有一棵BST所有节点的平衡因子的绝对值都小于1，这棵树才是AVL

## 平衡二叉树 性质

AVL

假设以 $n_h$ 表示深度为h的平衡二叉树中含有的最少节点数，AVL具有以下的递推公式：

$$
n _ {h} = n _ {h - 2} + n _ {h - 1} + 1
$$

显然 $n_{0}=0,n_{1}=1,n_{2}=2$ ，由此可以推出后序所有nh

AVL

## 查找

## 平衡二叉树查找

AVL

## AVL是BST的基础上增加限制，故查找操作和BST相同

\- 若平衡二叉树为空，则查找失败，返回空指针

\- 若平衡二叉树非空，将给定值key与根节点的关键字T->data.key进行比较

若key等于T->data.key，则查找成功，返回根节点地址

若key小于T->data.key，则递归查找左子树

若key大于T->data.key，则递归查找右子树

时间复杂度为 $O(\log_2 n)$

AVL

## 插入操作

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过1的祖先节点，以该节点为根的子树称为最小不平衡子树

插入后导致AVL不平衡，则调整范围就是最小不平衡子树

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过1的祖先节点，以该节点为根的子树称为最小不平衡子树

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

左旋：以某节点为旋转节点，其右子节点变为旋转节点的父节点，右子节点的左子节点变为旋转节点的右子节点

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

左旋：以某节点为旋转节点，其右子节点变为旋转节点的父节点，右子节点的左子节点变为旋转节点的右子节点

![](images/p20_b4eb9c7d65ab11a21350a5046de713c4708a9c88230999e7c1a7d4bbf9a723ec.jpg)  
变为旋转节点右子节点

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

左旋：以某节点为旋转节点，其右子节点变为旋转节点的父节点，右子节点的左子节点变为旋转节点的右子节点

变为旋转节点父节点

![](images/p20_8e051e4242e8097efc2e7fb4003e1465dd5f14f24a5951bd5c766bde897ae1a9.jpg)  
变为旋转节点右子节点

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

右旋：以某节点为旋转节点，其左子节点变为旋转节点的父节点，左子节点的右子节点变为旋转节点的左子节点

![](images/p20_0d7d6601d8b2fa9ecf2785949e2d8be5c298fc93bde222b6bacfba19c857f0cf.jpg)  
变为旋转节点左子节点

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

右旋：以某节点为旋转节点，其左子节点变为旋转节点的父节点，左子节点的右子节点变为旋转节点的左子节点

![](images/p20_93d56a97166133d655b596e066c526a1c6f00cc4ebb2a50d7df0d0d49c8b115c.jpg)

变为旋转节点左子节点

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡

执行插入68

68

![](images/p20_21cd9bdf17a3b1cfe082b5e9aa02a2e6e6956af66d7d015378c5f997d58306e4.jpg)

![](images/p20_72f324e237ba3036c52adda40334456818d5ca8301c5a46290b830399c8806ad.jpg)

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡

执行插入68

68<80对比左子树

68<70
成为其左子树

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

情况二：插入节点后不平衡

\- LL: 在最小不平衡子树根节点左子树根节点的左子树上插入节点

![](images/p20_fe1690f737cbb1fbd9b99dff38526433c88799e8ab5c15089067ebfb080ed140.jpg)

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

情况二：插入节点后不平衡

\- LL: 在最小不平衡子树根节点左子树根节点的左子树上插入节点

执行插入20

此时二叉树失去平衡旋转节点：不平衡节点旋转方式：右旋（与LL字母相反）

![](images/p20_f53f594fe5b75fb9ab1553bdd451c9fea32cc4b1ee197c7e242e61359382bbb2.jpg)

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

## 情况二：插入节点后不平衡

\- LL: 在最小不平衡子树根节点左子树根节点的左子树上插入节点

## 执行插入20

此时二叉树失去平衡旋转节点：不平衡节点旋转方式：右旋（与LL字母相反）

![](images/p20_6b89612eb11a85d84575e2ee0210b156abce16977caded99e7aaf2b9fc546722.jpg)  
树重新达到平衡

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

情况二：插入节点后不平衡

\- LL: 在最小不平衡子树根节点左子树根节点的左子树上插入节点

\- RR: 在最小不平衡子树根节点右子树根节点的右子树上插入节点

![](images/p20_e195cf60170b0d64a30e903b8f3107137c1725a7076372c71e5e0e95fefb5da8.jpg)  
执行插入140

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

情况二：插入节点后不平衡

\- LL: 在最小不平衡子树根节点左子树根节点的左子树上插入节点

\- RR: 在最小不平衡子树根节点右子树根节点的右子树上插入节点

![](images/p20_30c41c4ad6c930ebb5bce9626a5a1ae6984a8b44ca06b419a1cbfb9c7b8bdf51.jpg)  
执行插入140

此时二叉树失去平衡

旋转节点：不平衡节点

旋转方式：左旋（与RR字母相反）

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

情况二：插入节点后不平衡

\- LL: 在最小不平衡子树根节点左子树根节点的左子树上插入节点

\- RR: 在最小不平衡子树根节点右子树根节点的右子树上插入节点

![](images/p20_6fe1e8881f121fe931f8baf8b21bb219cbb1758276777ce8e0c0016143ef9612.jpg)  
树重新达到平衡

## 执行插入140

此时二叉树失去平衡旋转节点：不平衡节点旋转方式：左旋（与RR字母相反）

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

情况二：插入节点后不平衡

\- LL: 在最小不平衡子树根节点左子树根节点的左子树上插入节点

\- RR: 在最小不平衡子树根节点右子树根节点的右子树上插入节点

\- LR：在最小不平衡子树根节点左子树根节点的右子树上插入节点

![](images/p20_6f7de3ddd37244ab698bdf437b671f0c7a7d8957a644521e66414739f580f6af.jpg)

执行插入78

78

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

情况二：插入节点后不平衡

\- LL: 在最小不平衡子树根节点左子树根节点的左子树上插入节点

\- RR: 在最小不平衡子树根节点右子树根节点的右子树上插入节点

\- LR：在最小不平衡子树根节点左子树根节点的右子树上插入节点

![](images/p20_160b3463fedbc3215ab256deca14ad7df6300be87e2a3328038a850c91c132cf.jpg)

此时二叉树失去平衡旋转节点：不平衡节点的左孩子旋转方式：左旋（与LR字母一致）

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

情况二：插入节点后不平衡

\- LL: 在最小不平衡子树根节点左子树根节点的左子树上插入节点

\- RR: 在最小不平衡子树根节点右子树根节点的右子树上插入节点

\- LR：在最小不平衡子树根节点左子树根节点的右子树上插入节点

![](images/p20_9bc2db3bdd9d5b4587774eb6389e3148b4fc75899207d803cd9bb39a8ec4c88e.jpg)

此时二叉树失去平衡

旋转节点：不平衡节点的左孩子

旋转方式：左旋

(与LR字母一致)

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

情况二：插入节点后不平衡

\- LL: 在最小不平衡子树根节点左子树根节点的左子树上插入节点

\- RR: 在最小不平衡子树根节点右子树根节点的右子树上插入节点

\- LR：在最小不平衡子树根节点左子树根节点的右子树上插入节点

![](images/p20_83c5b77697efc7042a1297975b8051d3e30c8e9bad475b9dbb70fcc3a1967f5b.jpg)

此时变为LL型旋转节点：不平衡节点旋转方式：右旋（与LL字母相反）

此时二叉树失去平衡
旋转节点：不平衡节点的左孩子
旋转方式：左旋
(与LR字母一致)

不平衡节点的左孩子

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

情况二：插入节点后不平衡

\- LL: 在最小不平衡子树根节点左子树根节点的左子树上插入节点

\- RR：在最小不平衡子树根节点右子树根节点的右子树上插入节点

\- LR：在最小不平衡子树根节点左子树根节点的右子树上插入节点

![](images/p20_845f176d7edfba3566e5d0ee6dba9a32d72899cd0eb86546ad2894fb0ded9940.jpg)  
此时树重新达到平衡

此时变为LL型

旋转节点：不平衡节点

旋转方式：右旋

(与LL字母相反)

此时二叉树失去平衡

旋转节点：不平衡节点的左孩子

旋转方式：左旋

(与LR字母一致)

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

情况二：插入节点后不平衡

\- LL: 在最小不平衡子树根节点左子树根节点的左子树上插入节点

\- RR: 在最小不平衡子树根节点右子树根节点的右子树上插入节点

\- LR: 在最小不平衡子树根节点左子树根节点的右子树上插入节点

\- RL：在最小不平衡子树根节点右子树根节点的左子树上插入节点。

![](images/p20_0072784fd23d1af2b5348519e8aff12749ede378065cf3f53e8352fd357b64da.jpg)

执行插入95

95

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

情况二：插入节点后不平衡

\- LL: 在最小不平衡子树根节点左子树根节点的左子树上插入节点

\- RR: 在最小不平衡子树根节点右子树根节点的右子树上插入节点

\- LR: 在最小不平衡子树根节点左子树根节点的右子树上插入节点

\- RL：在最小不平衡子树根节点右子树根节点的左子树上插入节点。

不平衡节点的右孩子

![](images/p20_00845357edf37fa0f0beefa8e5af1ff1b933fd5c5bd3a5153579377ae6e0985b.jpg)

执行插入95

此时二叉树失去平衡

旋转节点：不平衡节点的右孩子

旋转方式：右旋

(与RL字母一致)

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

情况二：插入节点后不平衡

\- LL: 在最小不平衡子树根节点左子树根节点的左子树上插入节点

\- RR: 在最小不平衡子树根节点右子树根节点的右子树上插入节点

\- LR: 在最小不平衡子树根节点左子树根节点的右子树上插入节点

\- RL: 在最小不平衡子树根节点右子树根节点的左子树上插入节点。

![](images/p20_f8c1ff5464de8bd916a00616dce55d051b7bb7965d8f5b9ec325e042c37bbe5a.jpg)

执行插入95

不平衡节点的右孩子

此时二叉树失去平衡

旋转节点：不平衡节点的右孩子

旋转方式：右旋

(与RL字母一致)

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

情况二：插入节点后不平衡

\- LL: 在最小不平衡子树根节点左子树根节点的左子树上插入节点

\- RR: 在最小不平衡子树根节点右子树根节点的右子树上插入节点

\- LR: 在最小不平衡子树根节点左子树根节点的右子树上插入节点

\- RL: 在最小不平衡子树根节点右子树根节点的左子树上插入节点。

旋转节点：不平衡节点

旋转方式：左旋

![](images/p20_5903ee4e3aaf7cbad29da783947ee94aa761ad136c01de9d95522e8eebfebae2.jpg)

(与RR字母相反)

此时二叉树失去平衡旋转节点：不平衡节点的右孩子旋转方式：右旋（与RL字母一致）

旋转节点：不平衡节点的右孩子

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

情况二：插入节点后不平衡

\- LL: 在最小不平衡子树根节点左子树根节点的左子树上插入节点

\- RR: 在最小不平衡子树根节点右子树根节点的右子树上插入节点

\- LR: 在最小不平衡子树根节点左子树根节点的右子树上插入节点

\- RL: 在最小不平衡子树根节点右子树根节点的左子树上插入节点。

执行插入95

![](images/p20_066e0202dbfe513759ac2e634e0a9443ab011ddb5505fde103a154c603ffca0d.jpg)

旋转方式：右旋

(与RL字母一致)

## 平衡二叉树插入操作

最小不平衡子树：离插入节点最近且平衡因子绝对值超过

1的祖先节点，以该节点为根的子树称为最小不平衡子树

情况一：插入节点后仍然平衡，不做任何调整

情况二：插入节点后不平衡

\- LL：在最小不平衡子树根节点左子树根节点的左子树上插入节点

右旋不平衡节点

\- RR: 在最小不平衡子树根节点右子树根节点的右子树上插入节点

左旋不平衡节点

\- LR：在最小不平衡子树根节点左子树根节点的右子树上插入节点

先左旋不平衡节点左孩子 再右旋不平衡节点

\- RL: 在最小不平衡子树根节点右子树根节点的左子树上插入节点。

先右旋不平衡节点右孩子 再左旋不平衡节点

## 平衡二叉树

## 删除操作

## 平衡二叉树删除操作

## 删除叶子节点情况

情况一：删除后不影响平衡

![](images/p20_bd9ba3ffe13640c1b6351b7c30a930a3910dada13917d93f681d19c1d0cc555c.jpg)

删除该节点

## 平衡二叉树删除操作

## 删除叶子节点情况

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

![](images/p20_9a44f1f109fe89d0dc5b80ee4bc5fe1de2d2b90642c4bff5121c3b0123821d98.jpg)

删除该节点

## 平衡二叉树删除操作

## 删除叶子节点情况

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

![](images/p20_4b294fe11fffbe0fd93f7f2a5522b441b5cfa7dfafe5ae6480e9b3b579f20b12.jpg)

等价于21节点为RL型插入先右旋后左旋解决

先右旋不平衡节点右孩子 再左旋不平衡节点

## 平衡二叉树删除操作

## 删除叶子节点情况

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

![](images/p20_c28024c69d2c3f114811256f8b7fe6b0b930898faec0a835d0ffbe5150d16444.jpg)

等价于21节点为RL型插入先右旋后左旋解决

先右旋不平衡节点右孩子 再左旋不平衡节点

## 平衡二叉树删除操作

## 删除叶子节点情况

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

![](images/p20_65fef23bd19ca7e85415045577b2ff76b6711d1baf963f9abe428d241e7ce35c.jpg)

等价于21节点为RL型插入先右旋后左旋解决

先右旋不平衡节点右孩子 再左旋不平衡节点

## 平衡二叉树删除操作

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

## 删除叶子节点情况

情况三：删除节点只有左/右孩子

![](images/p20_63a538969e7c006f3ad8cca3ba744cbebbfef851ff658a76fb1083179a0a71ce.jpg)

## 平衡二叉树删除操作

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

## 删除叶子节点情况

情况三：删除节点只有左/右孩子

![](images/p20_7b2d4611f73e8b61ec0cfd728adeb90a595e1b36fca74bb46b67992c160aa08b.jpg)  
删除该节点

## 平衡二叉树删除操作

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

## 删除叶子节点情况

情况三：删除节点只有左/右孩子

![](images/p20_7a4b3d2a79e388bcb8f22edd9557cdd2d1f679d8e54587940fad54f9263a19e6.jpg)

等价于插入了26节点LR型插入，进行相应调整

先左旋不平衡节点左孩子 再右旋不平衡节点

## 平衡二叉树删除操作

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

删除叶子节点情况

情况三：删除节点只有左/右孩子

![](images/p20_4e6abf095438839abc25d7ae2d7ef315ef46a8f801a9553ee3a7bed41e5bedc7.jpg)  
等价于插入了26节点LR型插入，进行相应调整

先左旋不平衡节点左孩子 再右旋不平衡节点

## 平衡二叉树删除操作

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

## 删除叶子节点情况

情况三：删除节点只有左/右孩子

![](images/p20_d387ab1779a811440de3823d8a3f4f55bb2daa746406888f9967ddaee04c3106.jpg)

等价于插入了26节点LR型插入，进行相应调整

先左旋不平衡节点左孩子 再右旋不平衡节点

## 平衡二叉树删除操作

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

情况三：删除节点只有左/右孩子

删除叶子节点情况

## 删除节点同时有左右孩子的情况

情况四：删除节点平衡因子为0/1

![](images/p20_a12f745035d5ce829f7e14025108c4ddc76de9cdb13c10593fd47255f4485294.jpg)

## 平衡二叉树删除操作

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

## 删除叶子节点情况

情况三：删除节点只有左/右孩子 删除节点同时有左右孩子的情况

情况四：删除节点平衡因子为0/1

删除该节点  
需要与中序前驱交换后删除

![](images/p20_d640cf6249f39682619e751f5b055c91b21ca6fe7ebee6965af278a647a2f9a5.jpg)  
待删除节点

## 平衡二叉树删除操作

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

## 删除叶子节点情况

## 情况三：删除节点只有左/右孩子 删除节点同时有左右孩子的情况

情况四：删除节点平衡因子为0/1

![](images/p20_5c25e06c6dda2e3b3adfa4cae9ef5111a2f754926b1b550d5b9bdca6f7841db1.jpg)  
等价于插入9，LR型插入

先左旋不平衡节点左孩子 再右旋不平衡节点

## 平衡二叉树删除操作

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

## 删除叶子节点情况

情况三：删除节点只有左/右孩子 删除节点同时有左右孩子的情况

情况四：删除节点平衡因子为0/1

![](images/p20_a4d6449000a7ece88baf8bcac91b4e8070b870f189e6c730be0c64c3cc17bfea.jpg)

不平衡节点左孩子(8

等价于插入9，LR型插入

先左旋不平衡节点左孩子 再右旋不平衡节点

## 平衡二叉树删除操作

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

## 删除叶子节点情况

情况三：删除节点只有左/右孩子 删除节点同时有左右孩子的情况

情况四：删除节点平衡因子为0/1

等价于插入9，LR型插入

![](images/p20_f101fc192a924a5b2de2f6bda797177df96d3592a5afee6ca73b5334c0df2d2d.jpg)

## 平衡二叉树删除操作

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

## 删除叶子节点情况

情况三：删除节点只有左/右孩子 删除节点同时有左右孩子的情况

情况四：删除节点平衡因子为0/1

情况五：删除节点平衡因子 $= - 1$

删除该节点  
需要与中序后继交换后删除

![](images/p20_adb86e04f2a90c8675520e4fd962058fc3e6e7945ceb8fa24437ff3c24d2b4db.jpg)  
中序后继

## 平衡二叉树删除操作

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

## 删除叶子节点情况

情况三：删除节点只有左/右孩子 删除节点同时有左右孩子的情况

情况四：删除节点平衡因子为0/1

情况五：删除节点平衡因子 $= - 1$

![](images/p20_ac5b5488e4feada1a83ce5c46df3a25d21eb8fa835834154cc5d09957cc52c3f.jpg)

删除该节点 35
需要与中序后继交换后删除

## 平衡二叉树删除操作

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

## 删除叶子节点情况

情况三：删除节点只有左/右孩子 删除节点同时有左右孩子的情况

情况四：删除节点平衡因子为0/1

情况五：删除节点平衡因子 $= - 1$

![](images/p20_859a8cedd48c68dc1a699c93d16e10d37bb788a8f3a227f22193853142c594d9.jpg)

等价于插入35，RR型左旋轻松解决

## 平衡二叉树删除操作

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

情况三：删除节点只有左/右孩子

情况四：删除节点平衡因子为0/1

## 删除叶子节点情况

## 删除节点同时有左右孩子的情况

情况五：删除节点平衡因子 $= - 1$

![](images/p20_223f1f2059acbda2d1d0b36d838ea52f6b94f0541f97d5406e98f9e2395b6e00.jpg)

等价于插入35，RR型左旋轻松解决

## 平衡二叉树删除操作

情况一：删除后不影响平衡，直接删除

情况二：删除后不再是平衡二叉树

情况三：删除节点只有左/右孩子

情况四：删除节点平衡因子为0/1

情况五：删除节点平衡因子 $= - 1$

删除叶子节点情况

总体思路就是删除后转换为插入再调整

删除节点同时有左右孩子的情况

## 平衡二叉树

## 创建操作

## 平衡二叉树创建操作

平衡二叉树的创建就是不断执行插入操作的过程

平衡二叉树创建操作

平衡二叉树的创建就是不断执行插入操作的过程

平衡二叉树创建操作

平衡二叉树的创建就是不断执行插入操作的过程

## 平衡二叉树创建操作

平衡二叉树的创建就是不断执行插入操作的过程

![](images/p20_cae71d19447d3872e09fbef5138f223342d34351e3fedf8a756b7de456a0d2c8.jpg)

## 平衡二叉树创建操作

平衡二叉树的创建就是不断执行插入操作的过程

![](images/p20_509781143694cf394ea1a69b2ff6d5acfd6f0e0d3c1810d4437c6c4d463cd8a6.jpg)

## 平衡二叉树创建操作

平衡二叉树的创建就是不断执行插入操作的过程

![](images/p20_b7e69b7350b44865689a0ee9d963196975e5c586b615d0b3e05fbb474458177b.jpg)

依次插入节点

平衡二叉树创建操作

平衡二叉树的创建就是不断执行插入操作的过程

![](images/p20_3a4ed0ddd448dd2cb1bc13566cbfb32b51784831b794f6029b2581a0b7933f39.jpg)

## 平衡二叉树创建操作

平衡二叉树的创建就是不断执行插入操作的过程

![](images/p20_4718378e2ff3cc52f3dde86d4e18c8f12e55be5da2bc228409a8a2556828716e.jpg)

平衡二叉树创建操作

平衡二叉树的创建就是不断执行插入操作的过程

![](images/p20_d8f382d31476adaec83582a48c568052bfbccf3f510f2c1f089946e0a2ca471e.jpg)  
平衡树调整完毕

## 平衡二叉树 AVL

查找 插入 删除 创建

---

<!-- 分块 21: p503-567 -->

## bok25 基礎 班、考研数据結構

## B树 B+树

<table><tr><td>n</td><td> $p_{0}$ </td><td> $k_{1}$ </td><td> $p_{1}$ </td><td> $k_{2}$ </td><td> $p_{2}$ </td><td> $k_{3}$ </td><td>...</td><td> $p_{n-1}$ </td><td> $k_{n}$ </td><td> $p_{n}$ </td></tr></table>

## B树

定义：一棵m阶的B树或为空树，或为满足以下特征的m叉树

1. 节点结构：

p0所指子树所有节点的关键字均小于k1

n为关键字的个数

p1所指子树所有节点的关键字均大于k1

$k_{i}(i=1,\ldots,n)$ 为关键字

$p_{i}(i=0...n)$ 为指向子树根节点指针

## B树

定义: 一棵m阶的B树或为空树, 或为满足以下特征的m叉树 $n$ 为关键字的个数

<table><tr><td>1.节点结构:</td><td>n</td><td> $p_{0}$ </td><td> $k_{1}$ </td><td> $p_{1}$ </td><td> $k_{2}$ </td><td> $p_{2}$ </td><td> $k_{3}$ </td><td>...</td><td> $p_{n-1}$ </td><td> $k_{n}$ </td><td> $p_{n}$ </td></tr></table>

$k_{i}(i=1,\ldots,n)$ 为关键字

$p_{i}(i=0...n)$ 为指向子树根节点指针

$$
\begin{array}{c c c c c} \mathsf {k} _ {1} & \mathsf {k} _ {2} & \mathsf {k} _ {3} & \ldots & \mathsf {k} _ {n} \end{array}
$$

这是我们一般画出来的样子！

2. 根节点子树数量 $\in [2, m]$ , 关键字个数 $\in [1, m - 1]$

非根节点子树∈[ $\left\lceil\frac{m}{2}\right\rceil,m$ ]，关键字个数∈[ $\left\lceil\frac{m}{2}\right\rceil-1,m-1$ ]

例：当 $m = 3$

![](images/p21_c98c8dc994e9a3da3de8a5ccdbb57231e406d7edacbfe08b8daa4c5bcf29e606.jpg)

![](images/p21_eec6a65658da86e7c5268c5c6b5eb9bb6bb214f2b6d1d1ffddbf913cfe54751f.jpg)

## B树

定义：一棵m阶的B树或为空树，或为满足以下特征的m叉树 $n$ 为关键字的个数

$$
\mathsf {k} _ {1}
$$

$$
\mathsf {p} _ {1}
$$

$$
\mathsf {p} _ {2}
$$

$$
\mathsf {k} _ {3}
$$

$$
\mathsf {p} _ {\mathsf {n - 1}}
$$

$k_{i}(i=1,\ldots,n)$ 为关键字

$$
\mathsf {p} _ {\mathsf {n}}
$$

$p_{i}(i=0...n)$ 为指向子树根节点指针

这是我们一般画出来的样子！ $k_1$ $k_2$ $k_3$ ... $k_n$ $p_0$ $p_1$ $p_2$ $p_3$ $p_{n-1}$ $p_n$

2. 根节点子树数量 $\in [2, m]$ , 关键字个数 $\in [1, m - 1]$

非根节点子树∈[ $\left\lceil\frac{m}{2}\right\rceil,m$ ]，关键字个数∈[ $\left\lceil\frac{m}{2}\right\rceil-1,m-1$ ]

3.所有的叶子节点都出现在同一层次上，并且不带信息，通常称为失败节点

![](images/p21_296f954e4c83f2860e773579d8e44cc166d5208468340719fea975d179a9c47e.jpg)

失败节点并不存在，指向这些节点的指针为空引入他们是为了分析B树的查找性能

## B树

## 查找

## B树查找

占用空间A

根节点被调入内存可被cpu读取数据

30

18

64

50

30 64

脏

脏

脏

脏

脏

![](images/p21_a3b0e942850e147a195269d127d77d250da12c0070622fb308bf694b6b6ad271.jpg)

脏

脏

脏

80

磁盘

脏

50

脏

## B树查找

占用空间A

根节点被调入内存可被cpu读取数据

读取该指针，找到磁盘中下一个节点所在位置

30

64

随机体现在能找到正确的边！

18

50

80 假设想找到80节点

30 64

脏

80

脏

脏

脏

脏

脏

脏

脏

脏

磁盘

脏

50

脏

脏

18

内存区域

## B树查找

根节点被调入内存可被cpu读取数据占用空间A

占用空间B

读取该指针，找到磁盘中下一个节点所在位置

30

64

随机体现在能找到正确的边！

18

50

30 64

80

脏

80 假设想找到80节点

脏

脏

脏

脏

脏

脏

脏

磁盘

脏

50

脏

脏

脏

18

内存区域

## B树查找

占用空间A

根节点被调入内存可被cpu读取数据占用空间B

![](images/p21_3c864e28baa298772031005eeaba53db3021902fbee714c2690d9ab252964d90.jpg)

磁盘IO的次数，即将节点从磁盘调入到内存的次数，就是待查关键字所在节点在B树上的层次数。它是决定B树查找效率的首要因素

内存区域

## B树查找

## m阶B树的高度范围

## B树查找

m阶B树的高度范围

$$
l o g _ {m} (n + 1) \leq h \leq l o g \left\lceil \frac {m}{2} \right\rceil (\frac {n + 1}{2}) + 1
$$

$$
n \leq (m - 1) (1 + m + m ^ {2} + \ldots + m ^ {h - 1}) = m ^ {h} - 1
$$

$$
h \geq l o g _ {m} (n + 1)
$$

$$
n + 1 \geq 2 (\lceil \frac {m}{2} \rceil) ^ {h - 1} \longrightarrow h \leq l o g _ {\lceil \frac {m}{2} \rceil} (\frac {n + 1}{2}) + 1
$$

## B树

## 插入

## B树插入

插入后节点关键字符合定义

插入后节点关键字不符合定义

## B树插入

## 插入后节点关键字符合定义 以3阶B树为例

插入后节点关键字不符合定义

![](images/p21_2a6d418d5db3ce5bfe9cb1b1b24eb9bb1323fd2eced768234ed4da29617ee0c6.jpg)  
插入25

仍符合定义，就这样结束！

## B树插入

插入后节点关键字符合定义

插入后节点关键字不符合定义 以3阶B树为例

![](images/p21_cda676a14c611fb0c1fdf34408bf2911aeaab2b253f0f8b2b79534b6d021092b.jpg)

30
20 50 52 60
[ $\frac{m}{2}$ ]位置关键字进入父节点
其余分裂

插入60

## B树插入

插入后节点关键字符合定义

插入后节点关键字不符合定义 以3阶B树为例

![](images/p21_18128f604bfe7d4a23f3a233132f1522baad9d68ddb3d801e2a7819d04d05767.jpg)  
插入60

$\left\lceil \frac{m}{2} \right\rceil$ 位置关键字进入父节点其余分裂

## B树插入

插入后节点关键字符合定义

插入后节点关键字不符合定义 以3阶B树为例

![](images/p21_8af997797cd5f153cde6bdbb4f83ebe0373b86599b968abce1ac76135d480d03.jpg)  
插入60

$\left[\frac{m}{2}\right]$ 位置关键字进入父节点其余分裂

## B树插入

插入后节点关键字符合定义

插入后节点关键字不符合定义 以3阶B树为例

![](images/p21_4d6adee8c77af26c256910fb8c4eeaa87101fbd0cdf2197f20df04b971b42577.jpg)  
插入60  
调整完毕

$\left[\frac{m}{2}\right]$ 位置关键字进入父节点其余分裂

## B树

## 删除

## B树删除

删完仍符合定义

删除终端节点の关键字

删完关键字个数不符合定义

但兄弟关键字个数再删一个仍符合定义

删完关键字个数不符合定义

(兄弟够借)

但兄弟关键字个数再删一个也不符合定义

删除

(兄弟不够借)

删除非终端节点の关键字

## B树删除

删除终端节点の关键字

删除

删除非终端节点の关键字

删完关键字个数不符合定义  
但兄弟关键字个数再删一个  
仍符合定义（兄弟够借）

删完关键字个数不符合定义  
但兄弟关键字个数再删一个  
也不符合定义（兄弟不够借）

删完仍符合定义

![](images/p21_43433ffd7c2283a791865511d9a1f4e6877ac50c8919ce352539f55820a06e62.jpg)

## B树删除

删除终端节点の关键字

删除

删除非终端节点の关键字

删完关键字个数不符合定义  
但兄弟关键字个数再删一个  
仍符合定义（兄弟够借）

删完关键字个数不符合定义  
但兄弟关键字个数再删一个  
也不符合定义（兄弟不够借）

删完仍符合定义

![](images/p21_bc97e341296504adfa187db130918611d59598212e0da7791d93de454efa89d2.jpg)

## B树删除

删除终端节点の关键字

删除

删除非终端节点の关键字

删完关键字个数不符合定义  
但兄弟关键字个数再删一个  
仍符合定义（兄弟够借）

删完关键字个数不符合定义  
但兄弟关键字个数再删一个  
也不符合定义（兄弟不够借）

删完仍符合定义

![](images/p21_9e2e186ee53da4f66db03625e0fd8d608671fbbf8642dd8df4140da370840639.jpg)

删除完成，本次删除中没有考生受伤

## B树删除

删除终端节点の

关键字

删除

删完仍符合定义

\- 删除非终端节点の关键字

删完关键字个数不符合定义  
但兄弟关键字个数再删一个  
也不符合定义（兄弟不够借）

![](images/p21_7988fb770b6311408be98db177028e91d08b7306a624745e31c5fc7cbebc0cf7.jpg)

## B树删除

删完仍符合定义

删除终端节点の

关键字

删除

\- 删除非终端节点の关键字

删完关键字个数不符合定义  
但兄弟关键字个数再删一个  
也不符合定义（兄弟不够借）

![](images/p21_f09f83b1f7d42073a956c059a6b1615837843cbc6e78ee013d2d95ca472b71e9.jpg)

## B树删除

删除终端节点の

删除

关键字

删除非终端节点の关键字

删完关键字个数不符合定义  
但兄弟关键字个数再删一个  
也不符合定义（兄弟不够借）

![](images/p21_142d34e5a5e3bf9255e4c8fd1de37058aaa9621750c23ff34aa5a625a3f53466.jpg)  
父下子上

## B树删除

删完仍符合定义

删除终端节点の

关键字

删除

删除非终端节点の关键字

删完关键字个数不符合定义  
但兄弟关键字个数再删一个  
也不符合定义（兄弟不够借）

![](images/p21_7a9adc40e8751ce75474d03ec45d6e25537fc22f8706f00f9d742c403715b41d.jpg)  
父下子上  
完成调整

## B树删除

删除终端节点の

关键字

删除

删除非终端节点の关键字

删完仍符合定义

删完关键字个数不符合定义

但兄弟关键字个数再删一个

仍符合定义（兄弟够借）

删完关键字个数不符合定义

但兄弟关键字个数再删一个也不符合定义（兄弟不够借）

![](images/p21_9af6a4a1e1cc35a1aa56f92fd02ad28d02c07a4b37b192f1458efa3f7803dca5.jpg)  
父下与子合并，形成新节点

## B树删除

删除终端节点の

关键字

删除

删除非终端节点の关键字

删完仍符合定义

删完关键字个数不符合定义

但兄弟关键字个数再删一个

仍符合定义（兄弟够借）

删完关键字个数不符合定义
但兄弟关键字个数再删一个也不符合定义（兄弟不够借）

![](images/p21_2a90d4eb7999c621165cc693ca71fec8658f4b24d24411762fce3c4699cc5a3e.jpg)

父下与子合并，形成新节点调整完毕

## B树删除

删除终端节点の关键字

删除

删完仍符合定义

删完关键字个数不符合定义  
但兄弟关键字个数再删一个  
仍符合定义（兄弟够借）

删完关键字个数不符合定义  
但兄弟关键字个数再删一个  
也不符合定义（兄弟不够借）

删除非终端节点的关键字

![](images/p21_35c6338bbe986270c3342d9ef53ed06796f49a9e18340f51f97ea66b7ddbf927.jpg)  
与前驱/后继交换，转换成删除终端节点的情况

## B树删除

删除终端节点の

关键字

删除

删完仍符合定义

删完关键字个数不符合定义  
但兄弟关键字个数再删一个  
仍符合定义（兄弟够借）

删完关键字个数不符合定义  
但兄弟关键字个数再删一个  
也不符合定义（兄弟不够借）

删除非终端节点的关键字

![](images/p21_5b996db5d277c40117e876bff99817bfe60e4cb44788df2397a413278d1a2270.jpg)

与前驱/后继交换，转换成删除终端节点的情况

调整完毕

## B树删除

删完仍符合定义

删除终端节点の关键字

删完关键字个数不符合定义

但兄弟关键字个数再删一个仍符合定义

删完关键字个数不符合定义

(兄弟够借)

但兄弟关键字个数再删一个也不符合定义

删除

(兄弟不够借)

删除非终端节点の关键字

## B+树

## B+树

B+树 B+树是B树的变形，它和B树的差异如下：

\- 有 $n$ 棵子树的节点中含有 $n$ 个关键字，即节点的子树个数和该节点关键字个数相同

\- 所有的叶子节点中包含了全部关键字的信息，以及指向含这些关键字记录的指针，且叶子节点本身依关键字的大小自小而大顺序链接

\- 所有的非终端节点可以看成索引部分，节点中仅含有其子树中的最大或最小关键字

![](images/p21_b56d321e64657641d8190326b3e135790b1885b33e639ca298b8fbca2f624c9f.jpg)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

一棵三阶B+树

B+树

## 查找

## B+树查找

![](images/p21_6a4e48bac92f61d1abf953accb405be49e1dcb3995927be3190b72aa801c3588.jpg)  
一棵三阶B+树

## B+树查找

![](images/p21_afacec07514498d0e5b4910b0af77c7a42181085c36795b35079b16776007c8a.jpg)

每次查找都会走一条从根到叶子结点的路径

## B+树查找

![](images/p21_1809f4f88734dc38f2820640c72b3c5aa202a735d258d5ead480d45828cd01dc.jpg)  
每次查找都会走一条从根到叶子结点的路径

由于B+树的叶子结点会顺序链接，因此B+树除了支持随机查找外，还支持直接从叶子结点进行顺序查找。这也是它与B树一个显著的区别

B+树

插入

## B+树插入

插入后节点关键字符合定义

插入

插入后节点关键字不符合定义根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

插入

插入后节点关键字不符合定义

插入后节点关键字符合定义
(以三阶B+树为例)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

插入12 插入后B+树仍符合定义，不需要调整，插入结束  
![](images/p21_5927db0fa617841e99c5aa8c0b91cff67219c506c0d015688f15451a410298e4.jpg)

B+树插入
插入{插入后节点关键字符合定义

插入后节点关键字不符合定义（以三阶B+树为例）

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

$\left[\frac{m}{2}\right]$ 位置关键字进入父节点其余分裂

![](images/p21_74838229055fed2506182cbf87165e32131588d0f74cc901c96bb18d087f7c81.jpg)

插入86 86

## B+树插入

插入

插入后节点关键字符合定义

插入后节点关键字不符合定义
(以三阶B+树为例)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

$\left[\frac{m}{2}\right]$ 位置关键字进入父节点其余分裂

![](images/p21_81cdcad969139f8f531102990caa0f9340b778c76f11628ee7b27626538f397d.jpg)

## B+树插入

插入

插入后节点关键字符合定义

插入后节点关键字不符合定义
(以三阶B+树为例)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

$\left[\frac{m}{2}\right]$ 位置关键字进入父节点其余分裂

![](images/p21_d2ece02bb6aff51c3c4342fdddbdcd093289a8b4ddf8cdf09dca866f4e010901.jpg)

再调整索引

B+树

## 删除

## B+树删除

删除后节点关键字符符合定义

删除

删除后节点关键字不符合定义兄弟够借——借点根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

兄弟,你好香

![](images/p21_8b404639659fa77e565f11ab93db79213ec122061225c31cabecaefd3ca29579.jpg)

兄弟不够借——合并

B+树删除

删除

删除后节点关键字不符合定义

兄弟够借——借点

兄弟不够借——合并

删除后节点关键字符合定义

例1

(以三阶B+树为例)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

![](images/p21_86bded26bd527c0fa6bc5a288fd16602f2fab6e6e6fe86d51997936a2e87127c.jpg)

B+树删除

删除

删除后节点关键字不符合定义

兄弟够借——借点

兄弟不够借——合并

删除后节点关键字符合定义

例1

(以三阶B+树为例)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

![](images/p21_62a0d5aeafc3189fb88d9a7cbc2d2550cf7fad016d768447aea6cc71d870f907.jpg)

B+树删除

删除

兄弟够借——借点

删除后节点关键字不符合定义

兄弟不够借——合并

删除后节点关键字符合定义

例1

(以三阶B+树为例)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

![](images/p21_eb14ff8d737d82a3cad43ab444870ae1fef0af1f8c36a3a7ab25ee4893346568.jpg)

B+树删除

删除

删除后节点关键字不符合定义

兄弟够借——借点

兄弟不够借——合并

删除后节点关键字符合定义

例1

(以三阶B+树为例)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

![](images/p21_c87773a20e954736df363838583fd6c4b66095d92768dc9a18f4cd37077987f3.jpg)

B+树删除

删除

删除后节点关键字不符合定义

兄弟够借——借点

兄弟不够借——合并

删除后节点关键字符合定义

例1

(以三阶B+树为例)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

![](images/p21_37bd886b2733a750030b8b84e36849c389137e79b81542b16677d2cdf456507f.jpg)

B+树删除

删除

删除后节点关键字不符合定义

兄弟够借——借点

兄弟不够借——合并

删除后节点关键字符合定义

例2

(以三阶B+树为例)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

![](images/p21_33cf6773b5f0f2687ee08e87fb424376ceb3e57f6b8bfe5f81d82fc593247f7a.jpg)

B+树删除

删除

删除后节点关键字不符合定义

兄弟够借——借点

兄弟不够借——合并

删除后节点关键字符合定义

例2

(以三阶B+树为例)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

![](images/p21_9c4b2fe332cdce6f83d70f0bae21ecb174b4fbbf42498a814ca142a48fd1a8cb.jpg)

B+树删除

删除

删除后节点关键字不符合定义

兄弟够借——借点

兄弟不够借——合并

删除后节点关键字符合定义

例2

(以三阶B+树为例)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

![](images/p21_f0ffcfaa2fd8ab0300581739edbf6821789a48fd1e35544b165d2ac28b90a58d.jpg)

B+树删除

删除

兄弟够借——借点

删除后节点关键字不符合定义

例2

兄弟不够借——合并

删除后节点关键字符合定义

(以三阶B+树为例)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

![](images/p21_5ea2334c7b695cb5bf64e65f3fec8b11ced847eeb62525d5f678c70daa5d1f12.jpg)

B+树删除

删除

兄弟够借——借点

删除后节点关键字不符合定义

例2

兄弟不够借——合并

删除后节点关键字符合定义

(以三阶B+树为例)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

将原85调整为新最大值84

![](images/p21_d61608601a47aabf6e2eb82be3606217ce2a8e852763662b98e8985695e41831.jpg)

B+树删除

删除后节点关键字符合定义

删除

删除后节点关键字不符合定义

兄弟不够借——合并

删除后节点关键字不符合定义根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

![](images/p21_187c8a6678cfbd0882ea608e333f6844135965c84595a887b5be07a7a8b1bc00.jpg)

B+树删除

删除后节点关键字符合定义

删除

删除后节点关键字不符合定义

兄弟不够借——合并

删除后节点关键字不符合定义

![](images/p21_ec1a69037012d8c9f489ee09f0545e6aeb0f79dd9dc1f9f46d9d65c88ff97a81.jpg)

借关键字到节点，修改索引值根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

\*注：一旦涉及到节点内最大值的修改，就需要更改索引！

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

B+树删除

删除后节点关键字符合定义

删除

删除后节点关键字不符合定义

兄弟够借——借点

删除后节点关键字不符合定义

(兄弟不够借)

![](images/p21_9613b97088bcc9f483a872ddc8de027187f3aaf8f50bbfcf9aa08ed5b1803c4e.jpg)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

\*注：一旦涉及到节点内最大值的修改，就需要更改索引！

B+树删除

删除

删除后节点关键字不符合定义根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

![](images/p21_e2422b85b95c5816d7dffb74ddb6c27301b8f354028ec959854d6b5f117e33a5.jpg)

\*注：一旦涉及到节点内最大值的修改，就需要更改索引！

B+树删除

删除

删除后节点关键字不符合定义

删除后节点关键字不符合定义

(兄弟不够借)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

![](images/p21_1314f4e1b04dda20280d4f9cfde64b272c15d6233f311481da7b04e7b65c0895.jpg)

\*注：一旦涉及到节点内最大值的修改，就需要更改索引！

B+树删除

删除后节点关键字符符合定义

删除

删除后节点关键字不符合定义

兄弟够借——借点

删除后节点关键字不符合定义

(兄弟不够借)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

![](images/p21_e08fa1a6a634d36eacdef24f53027586a9423ac9db6d7dde765ab0c6b4080ffd.jpg)

\*注：一旦涉及到节点内最大值的修改，就需要更改索引！

B+树删除

删除

删除后节点关键字不符合定义根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

![](images/p21_9903a71fc59f3e096ee2137fe5df9f182a910780dcd51e8e5e34952b494404d6.jpg)  
\*注：一旦涉及到节点内最大值的修改，就需要更改索引！

B+树删除

删除

删除后节点关键字不符合定义

兄弟够借——借点

删除后节点关键字不符合定义
(兄弟不够借)
(以三阶B+树为例)

![](images/p21_4bd77d70f05df638b87b75b583bf788c725112945a29884ab401ae536c44b20a.jpg)

根节点子树个数 $\in [2, m]$ 关键字个数 $\in [2, m]$

非根节点子树个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$ 关键字个数 $\in [\left\lceil \frac{m}{2} \right\rceil, m]$

\*注：一旦涉及到节点内最大值的修改，就需要更改索引！

---

<!-- 分块 22: p568-612 -->

## bok25 基礎 班、考研数据結構

## 红黑树

## 红黑树

定义：符合以下要求的树：

1.节点是红色或黑色

2. 根节点是黑色

3.所有叶子结点都是黑色（叶子是NIL节点）

4. 每个红色节点必须有两个黑色的子节点。
(或者说从每个叶子到根的所有路径上不能有两个连续的红色节点。)
(或者说不存在两个相邻的红色节点，相邻指两个节点是父子关系。)
(或者说红色节点的父节点和子节点均是黑色的。)

5.从任一节点到其每个叶子的所有路径都包含相同数目的黑色节点

## 红黑树

定义：符合以下要求的树：

1.节点是红色或黑色

2. 根节点是黑色

3.所有叶子结点都是黑色（叶子是NIL节点）

4. 每个红色节点必须有两个黑色的子节点。

(或者说从每个叶子到根的所有路径上不能有两个连续的红色节点。)(或者说不存在两个相邻的红色节点，相邻指两个节点是父子关系。)(或者说红色节点的父节点和子节点均是黑色的。)

5.从任一节点到其每个叶子的所有路径都包含相同数目的黑色节点

## 名词解释：

黑高（bh）：从某节点出发（不含该节点）到达任一叶节点（包含叶节点）的路径上的黑节点总数

内部节点：红黑树的非叶节点（包括根节点）

外部节点：红黑树的叶子节点

## 红黑树性质

\- 根节点的黑高 $\geq \frac{h}{2}$

![](images/p22_c5a18445810a9eaedd7be91aa7c6172d956ec51cc2ae16321a1d5456470e884b.jpg)  
外部节点：红黑树的叶子节点

## 红黑树性质

\- 根节点的黑高 $\geq \frac{h}{2}$

![](images/p22_f99690f5eeba2f6d5fa6326bf928625eee6972182ca5decc388ee2b5dbaf9907.jpg)  
不长不短路径

$\frac{h}{2}$ 就是这棵树中任意一条路径中红节点数量能达到的最大值

## 红黑树性质

• 根节点的黑高 $\geq \frac{h}{2}$ //从根节点到叶节点的最长路径≤最短路径的2倍

\- 有n个内部节点的红黑树的高度 $h \leq 2{\log }_{2}\left( {n + 1}\right)$

\- 树的前bh（黑高）（root）层一定是满二叉树

• $n \geq 2^{\frac{h}{2}} - 1$

![](images/p22_9574a659357011647cc4553732699a3611f3516e348df4c59581b83df61ec572.jpg)  
不长不短路径

红节点的个数和黑节点的个数相同 = $\frac{h}{2}$ $\frac{h}{2}$ 就是这棵树中任意一条路径中红节点数量能达到的最大值

## 红黑树

插入

## 红黑树插入

\- 插入的节点一定是红节点!

·染色就是红黑互换!

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

1. 插入空树

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

1. 插入空树

![](images/p22_03ca4a7ecdf5e872b18a5f9ce5a7b8c4541a3bc446442d2170bcf8bd6b123db2.jpg)

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

1. 插入空树

![](images/p22_25d62574ede5d0a458aff4758f9da5c1e865c1402b2563c34d05213970ff7cfc.jpg)

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

2. 父黑

## N PP S

1. 插入空树
直接插入，染色

![](images/p22_28a2aae990d1e1fc33fc50504228b56a44c3579654bf476d95154b466210f5d4.jpg)

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

3. 父红且叔红  
3-1祖父是根节点

根节点

叔父染色祖父染色

1. 插入空树直接插入，染色

2. 父黑
直接插入

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

3. 父红且叔红  
3-1祖父是根节点

PP 根节点

叔父染色祖父染色

1. 插入空树直接插入，染色

2. 父黑
直接插入

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

3. 父红且叔红  
3-1祖父是根节点

PP 根节点

祖父染色 叔父染色祖父染色

1. 插入空树直接插入，染色

2. 父黑
直接插入

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

3. 父红且叔红  
3-1祖父是根节点

PP 根节点

祖父染色 叔父染色祖父染色

1. 插入空树直接插入，染色

2. 父黑
直接插入

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

3. 父红且叔红  
3-2祖父不是根节点  
祖父成为新节点，继续向上调整

1. 插入空树直接插入，染色

![](images/p22_44d00767f30cc2cf5e3a721f1099bbf9c4f2566c57042cdf4e7c6b91c9ef9a38.jpg)

2. 父黑
直接插入

父红，叔红，祖父根
叔父染色，祖父染色，
祖父染色

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

4. 父红且叔黑/空  
4-1 父为祖父的左孩子  
插入节点为其父的左孩子

![](images/p22_cf1483b5a9030e30924f65d397df3838902fb792c196d929273c6c4782e88512.jpg)

1. 插入空树直接插入，染色

![](images/p22_04ab0bd2df3fb030e83e879015c805bda75b550dbc973ef3d9f6685300727a70.jpg)

2. 父黑
直接插入

父红，叔红，祖父根
叔父染色，祖父染色，
祖父染色

父红且叔红祖父不是根节点祖父成为新节点，继续向上调整

![](images/p22_44b7097cb4156f428964136104a980103661380a19689749a885e53e99ad1a60.jpg)

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

4. 父红且叔黑/空  
4-1 父为祖父的左孩子  
插入节点为其父的左孩子

父亲、祖父染色

1. 插入空树直接插入，染色

![](images/p22_b626519ca0ea6bfae9d457de331d454ca46952c4aa29109a585b626d3c75adc4.jpg)

2. 父黑
直接插入

父红，叔红，祖父根
叔父染色，祖父染色，
祖父染色

父红且叔红祖父不是根节点祖父成为新节点，继续向上调整

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

4. 父红且叔黑/空  
4-1 父为祖父的左孩子  
插入节点为其父的左孩子

![](images/p22_466431eb79868766f0bcbe43e12bdb9a868bea8a17188c8dcc9d77ea3c4bf734.jpg)

然后右旋父亲、祖父染色

1. 插入空树直接插入，染色

![](images/p22_bc6f758048a12c3e4eaa48e312edd301cf939c8e55bfd55c4d4126f2f4596f46.jpg)

2. 父黑
直接插入

父红，叔红，祖父根
叔父染色，祖父染色，
祖父染色

父红且叔红祖父不是根节点祖父成为新节点，继续向上调整

![](images/p22_6ec63fde8b526176dd149f1c13fe697ee71cb0cfec03cf0a91eea8717291edc6.jpg)

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

4. 父红且叔黑/空  
4-1父为祖父的左孩子  
插入节点为其父的左孩子

N

![](images/p22_db52317716180e05fb14a97bab6faeb65d1b732ff581150046f50dd0a379003d.jpg)

PP

然后右旋父亲、祖父染色

1. 插入空树直接插入，染色

2. 父黑
直接插入

父红，叔红，祖父根
叔父染色，祖父染色，
祖父染色

父红且叔红祖父不是根节点祖父成为新节点，继续向上调整

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

4. 父红且叔黑/空  
4-1 父为祖父的左孩子  
插入节点为其父的右孩子

![](images/p22_0334a0231d8cde5b9833604803c397c827feb6f23febe739e20cceaf3cc67c3d.jpg)

1. 插入空树
直接插入，染色

![](images/p22_7e24315e07b37b7ae916addf25e4fd56efc8283dc9f093d39d03ec32272a67cb.jpg)

2. 父黑
直接插入

父红，叔红，祖父根
叔父染色，祖父染色，
祖父染色

父红且叔红祖父不是根节点祖父成为新节点，继续向上调整

父红，叔黑/空，父为祖父左孩子父亲、祖父染色；祖父右旋

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

4. 父红且叔黑/空  
4-1 父为祖父的左孩子  
插入节点为其父的右孩子

![](images/p22_cc91eaf539fe6f5837acb414e731cb56e6f675aedd0dfd61f536356a9d9832ee.jpg)

N

父左旋，然后父成新节点

1. 插入空树
直接插入，染色

2. 父黑
直接插入

![](images/p22_e427d176a063323fb29cc700cf0bb31e44b64093527c90a6a3137b7b45ace586.jpg)

父红，叔红，祖父根
叔父染色，祖父染色，
祖父染色

父红且叔红祖父不是根节点祖父成为新节点，继续向上调整

父红，叔黑/空，父为祖父左孩子父亲、祖父染色；祖父右旋

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

4. 父红且叔黑/空  
4-1 父为祖父的左孩子  
插入节点为其父的右孩子

![](images/p22_f50386aa3634f3135f163efb36c03b055ac5476b973fd242e5cd7c63b6691e9d.jpg)

父左旋，然后父成新节点回到插入节点为左孩子情况

1. 插入空树
直接插入，染色

2. 父黑
直接插入

![](images/p22_db781e7367c7bb54f203706c25013e5c5955a45442a80b036458629954e64587.jpg)

父红，叔红，祖父根
叔父染色，祖父染色，
祖父染色

父红且叔红祖父不是根节点祖父成为新节点，继续向上调整

父红，叔黑/空，父为祖父左孩子父亲、祖父染色；祖父右旋

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

## 4. 父红且叔黑/空   4-1 父为祖父的右孩子   插入节点为其父的右孩子

![](images/p22_845ff1c074dbdc724d351f2b1dd7d8f7e0f51507f2e2762794ea194bd6d81437.jpg)

1. 插入空树
直接插入，染色

2. 父黑
直接插入

![](images/p22_a82fd578ff7d79ef707c7ae5203dccb67cd453c9a1c38f7a749297d092a6181b.jpg)

父红，叔红，祖父根
叔父染色，祖父染色，
祖父染色

父红且叔红祖父不是根节点祖父成为新节点，继续向上调整

父左旋，然后父成新节点回到插入节点为左孩子情况

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

4. 父红且叔黑/空  
4-1 父为祖父的右孩子  
插入节点为其父的右孩子

NULL

P

父、祖父染色祖父左旋

N

1. 插入空树
直接插入，染色

2. 父黑
直接插入

父红，叔红，祖父根
叔父染色，祖父染色，
祖父染色

![](images/p22_b1703954e3695b9e4abcfaaa039139311900abd438aa7b81286a9563721c323a.jpg)

父红且叔红祖父不是根节点祖父成为新节点，继续向上调整

父红，叔黑/空，父为祖父左孩子父亲、祖父染色；祖父右旋

父左旋，然后父成新节点回到插入节点为左孩子情况

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

## 4. 父红且叔黑/空   4-1 父为祖父的右孩子   插入节点为其父的右孩子

NULL

P

父、祖父染色祖父左旋

N

1. 插入空树
直接插入，染色

2. 父黑
直接插入

![](images/p22_e88c16df2fcabd44e831cc4241db7a6c6035579135a4ad03e60a860c1962ab57.jpg)

父红，叔红，祖父根
叔父染色，祖父染色，
祖父染色

父红且叔红祖父不是根节点祖父成为新节点，继续向上调整

父红，叔黑/空，父为祖父左孩子父亲、祖父染色；祖父右旋

父左旋，然后父成新节点回到插入节点为左孩子情况

## 红黑树插入

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

4. 父红且叔黑/空  
4-1 父为祖父的右孩子  
插入节点为其父的右孩子

![](images/p22_21695578778b21d197f3ed8b63cfb43626285438c200716f356f9b1fd7501fe0.jpg)

父、祖父染色祖父左旋调整完毕

1. 插入空树
直接插入，染色

![](images/p22_b769aa020862e6d36030b25332bc7ec938688930108619c6b2884c6c0757a5c4.jpg)

父红，叔红，祖父根
叔父染色，祖父染色，
祖父染色

父红且叔红祖父不是根节点祖父成为新节点，继续向上调整

![](images/p22_27470f552b1adcc8b79c79ed30056e54b2458e2a84088af942991b37b3573ecd.jpg)

父红，叔黑，插入节点为其父右孩子
父、祖父染色，祖父左旋

## 红黑树插入

\- 插入的节点一定是红节点!

## 4. 父红且叔黑/空   4-1 父为祖父的右孩子   插入节点为其父的左孩子

\- 染色就是红黑互换!

![](images/p22_5413d00439deb10a8c9aaef246d289e009d1a38d81f9be1464a891592a39d9a6.jpg)

## 红黑树插入

父红，叔黑，插入节点为其父右孩子
父、祖父染色，祖父左旋

\- 插入的节点一定是红节点!

\- 染色就是红黑互换!

4. 父红且叔黑/空  
4-1 父为祖父的右孩子  
插入节点为其父的左孩子

![](images/p22_4b6f59c0127accc4d4d15adff45da95e378eff8e8a5283f8f1da2b46016978a2.jpg)

父右旋  
父为新节点

![](images/p22_5e6ad54df966c1b7fe0feb3cec3d32f4de5bbf3ec815b9b8cc204bdc4358aeb7.jpg)

父红，叔黑，插入节点为其父右孩子
父、祖父染色，祖父左旋

## 红黑树插入

\- 插入的节点一定是红节点!

## 4. 父红且叔黑/空   4-1 父为祖父的右孩子   插入节点为其父的左孩子

\- 染色就是红黑互换!

![](images/p22_cad1d6faa44bd5cab579b5183c0e19571f7dfcb2151ccaeac168f86c13e355d2.jpg)

父右旋父为新节点父为祖父左孩子，

![](images/p22_3a2bc25a5836c28134a90a0a0d2b73de591363ec686ec4d3ddb332538d951509.jpg)

![](images/p22_4fbb854fc948cae6d1d5a66607719277672531cf6ba1c4e048f55dfbf503f211.jpg)

父为祖父右孩子父红，叔红，祖父根
叔父染色，祖父染色，
祖父染色

## 红黑树插入

![](images/p22_4bba1718bc0386bc332f35c39ec5e5fff6b1c6b9c5e8f995a507a942731527c2.jpg)

B为新插入节点，该如何调整？

## 红黑树插入

小试身手

![](images/p22_eb477adc175c0a7744dc5f0dd78c244a15d91e19076df62ed744f154f35de0e8.jpg)

B

## 红黑树插入

1. 染色父、祖父

小试身手

![](images/p22_d8ad6e595aeddfbc8d2892e21c98c890aa68d63f484bc8a4bb5549fffd7ccd85.jpg)

## 红黑树插入

1. 染色父、祖父

小试身手

![](images/p22_f588a17b2b294992f599b4db1188785ef003e8ef101cd6a53b7367df5b7d0b33.jpg)

## 红黑树插入

1. 染色父、祖父

小试身手

2. 染K的父、祖父

![](images/p22_fd9218aab1fcc0c9c003e272476e1c39b112e22534ca5af480fb58830bbf5692.jpg)

## 红黑树插入

1. 染色父、祖父

小试身手

2. 染K的父、祖父

![](images/p22_85e4362eee64411273dbb26fab80283b7fd98961066299926a7ac89767687a59.jpg)

## 红黑树插入

1. 染色父、祖父

小试身手

2. 染K的父、祖父

![](images/p22_bb0e883e6454e612175b88bcd312536c20d00f74255747f281d16c3c21801314.jpg)

3.右旋

## 红黑树插入

## 小试身手

1. 染色父、祖父

2. 染K的父、祖父

B

![](images/p22_70b8eb2b7ffcee2b1d7e7afd2235b01f8a657e43a5a1f6452e91a2a35e79842e.jpg)

N

3.右旋

## 红黑树

## 删除

## 红黑树

## 删除 不讲，嘻嘻

## 红黑树删除

<table><tr><td>Case #</td><td>Check condition</td><td>Action</td></tr><tr><td>1</td><td>If node to be delete is a red leaf node</td><td>Just remove it from the tree</td></tr><tr><td>2</td><td>If DB node is root</td><td>Remove the DB and root node becomes black.</td></tr><tr><td>3</td><td>(a) If DB&#x27;s sibling is black, and(b) DB&#x27;s sibling&#x27;s children are black</td><td>(a) Remove the DB (if null DB then delete the node and for other nodes remove the DB sign)(b) Make DB&#x27;s sibling red.(c) If DB&#x27;s parent is black, make it DB, else make it black</td></tr><tr><td>4</td><td>If DB&#x27;s sibling is red</td><td>(a) Swap color DB&#x27;s parent with DB&#x27;s sibling(b) Perform rotation at parent node in the direction of DB node(c) Check which case can be applied to this new tree and perform that action</td></tr><tr><td>5</td><td>(a) DB&#x27;s sibling is black(b) DB&#x27;s sibling&#x27;s child which is far from DB is black(c) DB&#x27;s sibling&#x27;s child which is near to DB is red</td><td>(a) Swap color of sibling with sibling&#x27;s red child(b) Perform rotation at sibling node in direction opposite of DB node(c) Apply case 6</td></tr><tr><td>6</td><td>(a) DB&#x27;s sibling is black, and(b) DB&#x27;s sibling&#x27;s far child is red (remember this node)</td><td>(a) Swap color of DB&#x27;s parent with DB&#x27;s sibling&#x27;s color(b) Perform rotation at DB&#x27;s parent in direction of DB(c) Remove DB sign and make the node normal black node(d) Change colour of DB&#x27;s sibling&#x27;s far red child to black.</td></tr></table>

When you delete a node, it becomes a NIL node and is marked as a double black, DB, node.

---

<!-- 分块 23: p613-648 -->

## bok25 基礎 班、考研数据結構

## 散列表

## 散列表

常见概念：

散列函数&散列地址：在记录的存储位置p和其关键字key之间建立一个确定的对应关系H，使p=H（key），称这个对应关系H为散列函数，p为散列地址

散列表：一个有限连续的地址空间，用以存储按散列函数计算得到相应散列地址的数据记录。通常散列表的存储空间是一个一维数组，散列地址是数组的下标

冲突&同义词: 对不同的关键字可以得到同一散列地址, 即key1不等于key2, 但是H (key1) =H (key2), 这种现象称为冲突。具有相同函数值的关键字对该散列函数来说称做同义词, key1和key2互为同义词

![](images/p23_02dce460ed38370a382958ea82700ff7bb2a72328036bcb2150e68f456219a78.jpg)

## 散列表

常见概念：

散列函数&散列地址: 在记录的存储位置p和其关键字key之间建立一个确定的对应关系H, 使p=H (key), 称这个对应关系H为散列函数, p为散列地址

散列表：一个有限连续的地址空间，用以存储按散列函数计算得到相应散列地址的数据记录。通常散列表的存储空间是一个一维数组，散列地址是数组的下标

冲突&同义词: 对不同的关键字可以得到同一散列地址, 即key1不等于key2, 但是H (key1) =H (key2), 这种现象称为冲突。具有相同函数值的关键字对该散列函数来说称做同义词, key1和key2互为同义词

$$
\text {散列函数:} \mathrm{p} = \mathrm {key \% 10 (\%为取余数符号)}
$$

依次存放数据：10,25,36,48,76

存放内容

数组下标

0

1

2

3

4

5

6

7

8

9

## 散列表

常见概念：

散列函数&散列地址：在记录的存储位置p和其关键字key之间建立一个确定的对应关系H，使p=H（key），称这个对应关系H为散列函数，p为散列地址

散列表：一个有限连续的地址空间，用以存储按散列函数计算得到相应散列地址的数据记录。通常散列表的存储空间是一个一维数组，散列地址是数组的下标

冲突&同义词：对不同的关键字可以得到同一散列地址，即key1不等于key2，但是H（key1）=H（key2），这种现象称为冲突。具有相同函数值的关键字对该散列函数来说称做同义词，key1和key2互为同义词

假设采用线性探测法处理冲突（后面会学）

$$
\begin{array}{r l} \text {散列函数:} & p = \mathrm {key \% 10 (\%为取余数符号)} \\ & p = 76 \% 1 0 = 6 \end{array}
$$

依次存放数据：10,25,36,48,76

存放内容

![](images/p23_77404b5ecf4babdb7f7c361121d44500cfb4856d2402badd2cb80d36ae11f171.jpg)  
同义词

## 散列表

## 散列函数的构造方法

## 散列函数的构造方法

直接定址法

除留余数法

## 散列函数的构造方法

## 直接定址法:

\- 直接取关键字的某个线性函数值为散列地址

\- H(key)=a \* key+b, a和b均为常数

\- 此法简单不会发生冲突

\- 若关键字分布不均匀，会造成空位多，浪费空间

H(key)=2\*key+1 依次存放1,2,3,4

存放内容

![](images/p23_a59703cf1ca2606b817d0db8eb83a17aafb63d25c72992168e83a472cae7350e.jpg)  
除留余数法

## 散列函数的构造方法

直接定址法:

\- 直接取关键字的某个线性函数值为散列地址

\- H(key)=a \* key+b, a和b均为常数

\- 此法简单不会发生冲突

\- 若关键字分布不均匀，会造成空位多，浪费空间

## 除留余数法:

\- 假定散列表表长为m，取一个不大于m但是最接近或等于m的质数p

• H (key) = key%p

\- 只要p选的好，就可以尽量避免冲突和空间的浪费

## 散列表

## 处理冲突的办法

## 处理冲突的办法

开放地址法

线性探测法

二次探测法

伪随机探测法

链地址法

![](images/p23_b1ae2036ea40aa6e76f864710c6a57ca0b53c91b6f1f01158455c2242b70d5b1.jpg)

## 处理冲突的办法 开放地址法——线性探测法

$H_{i} = (H (\text{key}) + d_{i}) \% m, d_{i}=1, 2, \ldots, k (k \leq m-1)$

设散列函数H(key)=key % 10已存放以下数据，现需要加入数据11

H(key)=11%10=1

存放内容

10

21

32

33

14

75

11

数组下标

0

1

2

3

4

5

6

7

8

9

发生冲突，已有数据根据线性探测法公式继续寻找空位

$$
\mathsf {H} _ {5} = 1 + 5 = 6
$$

## 处理冲突的办法 开放地址法——线性探测法

$$
H _ {i} = (H (\text { key }) + d _ {i}) \% m, d _ {i} = 1, 2, \dots , k (k \leq m - 1)
$$

%的作用：如果到最后一个位置也没找到空单元就回到表头开始继续寻找

$$
\mathrm{H} (\mathrm{key}) = 11 \% 10 = 1
$$

存放内容

数组下标

![](images/p23_0dfb10e0df4c636c0e72176729d89f748ed25c2a2fe8f596dc4fe4ee35c52c0b.jpg)

发生冲突，已有数据根据线性探测法公式继续寻找空位

$$
\mathsf {H} _ {5} = 1 + 5 = 6
$$

## 处理冲突的办法 开放地址法——二次探测法

$$
H _ {i} = (H (\text { key }) + d _ {i}) \% m, d _ {i} = 1 ^ {2}, - 1 ^ {2}, 2 ^ {2}, - 2 ^ {2}, \dots , k ^ {2}, - k ^ {2} (k \leq m / 2)
$$

设散列函数H(key)=key % 10
依次存入11,21,31

H(key)=31%10=1

存放内容

31

11

21

数组下标

0

1

2

发生冲突，二次探测

3

4

5

6

7

8

9

$$
\mathrm{H} _ {2} = (1 - 1 ^ {2}) \% 10 = 0
$$

## 处理冲突的办法 开放地址法——伪随机探测法

$Hi= \left( H \left( key \right) + d_{i} \right) \%m, di=$ 随机数字序列

设散列函数H(key)=key % 10

依次存放数据11,21,31

H(key)=31%10=1

存放内容

11

6

21

数组下标

0

1

2

3

4

5

8

7

6

9

发生冲突，伪随机探测 $H_{1}=(1+随机数)\%10=(1+8575)\%10=6$

## 处理冲突的办法

## 链地址法

设散列函数H(key)=key % 13
依次存放数据19,14,23,1,68,20,84,27,55,11,10,79

![](images/p23_7887780e8a35e72023108c23f82c23fc2c1f90977b271f1fbb6bff2ad135297e.jpg)

## 处理冲突

## 二次聚集/堆积

$H_{i} = (H(key) + d_{i}) \%m, d_{i}=1, 2, \ldots, k (k \leq m-1)$ （线性探测法）

设散列函数H(key)=key % 10

依次加入数据10,20,30,40,得到下表

存放内容

10

20

30

40

数组下标

0

1

2

3

4

5

6

7

8

9

## 处理冲突

## 二次聚集/堆积

$H_{i} = (H(key) + d_{i}) \%m, d_{i}=1, 2, \ldots, k (k \leq m-1)$ （线性探测法）

设散列函数H(key)=key % 10

依次加入数据10,20,30,40,得到下表

若此时要加入数据 12

12%10 = 2

存放内容

10

数组下标

20

30

40

0

1

2

3

4

5

6

7

8

9

$30\% 10 = 0$ $12\% 10 = 2$ 非同义词，但产生冲突即为二次堆积

## 散列表的查找

查找流程：

\- 给定待查找的关键字key，根据创建表时设定的散列函数计算H0=H（key）

\- 若单元H0为空，则所查元素不存在

\- 若单元H0中元素的关键字为key，则查找成功

\- 否则重复下述解决冲突的过程:

按照处理冲突的方法，计算下一个散列地址Hi

若单元Hi为空，则所查元素不存在

若单元Hi中元素的关键字为key，则查找成功

## 链地址法下散列表的查找

## 查找流程：

\- 给定待查找的关键字key，根据散列函数计算H0=H（key）

\- 若单元H0为空，则所查元素不存在

\- 若单元H0中元素的关键字为key，则查找成功

存放内容
(均为头指针)
数组下标

\- 否则重复下述解决冲突的过程:

按照处理冲突的方法，计算下一个散列地址Hi若单元Hi为空，则所查元素不存在

若单元Hi中元素的关键字为key，则查找成功

![](images/p23_929ad3c6328a437c81ec54bfdbebb748eb2bfb20fdc962219c55defa03bb7e70.jpg)

## 线性探测法下 散列表的查找

## 查找流程:

\- 给定待查找的关键字key，根据散列函数计算H0=H（key）

\- 若单元H0为空，则所查元素不存在

\- 若单元H0中元素的关键字为key，则查找成功

以查找元素52为例

H(key)=52%10=2

存放内容

\- 否则重复下述解决冲突的过程:

10

21

42

32

52

75

数组下标

按照处理冲突的方法，计算下一个散列地址Hi。若单元Hi为空，则所查元素不存在若单元Hi中元素的关键字为key，则查找成功

0

1

2

3

4

5

查找成功！

$$
H _ {1} = 2 + 1 = 3
$$

$$
\mathrm{H} _ {2} = 2 + 2 = 4
$$

6

7

8

9

## 线性探测法下 散列表的查找

以查找元素52为例

H(key)=52%10=2

存放内容

数组下标

10

21

32

0

1

42

52

75

2

3

4

5

6

7

8

9

<table><tr><td>关键字</td><td>10</td><td>21</td><td>32</td><td>42</td><td>52</td><td>75</td></tr><tr><td>比较次数</td><td>1</td><td>1</td><td>2</td><td>3</td><td>4</td><td>1</td></tr></table>

## 为查找而做比较的次数决定因素

散列函数

处理冲突办法

装填因子

## 装填因子α

$$
\mathrm{装填因子} \alpha = \frac {n}{m} = \frac {\mathrm{表中记录数}}{\mathrm{散列表长度}}
$$

定义为一个表的装满程度

a越大，产生冲突可能性越大

a越小，产生冲突可能性越小

## 装填因子α

装填因子 $a = \frac{n}{m} = \frac{\text{表中记录数}}{\text{散列表长度}}$

定义为一个表的装满程度 $\alpha$ 越大，产生冲突可能性越大 $\alpha$ 越小，产生冲突可能性越小

存放内容

10

21

32

42

52

75

数组下标

0

1

2

3

4

5

6

7

8

9

$$
\alpha = \frac {n}{m} = \frac {6}{1 0} = \frac {3}{5} = 0. 6
$$

<table><tr><td>存放内容</td><td>10</td><td>21</td><td>32</td><td>42</td><td>52</td><td>75</td><td></td><td></td><td></td><td></td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr></table>

## 平均查找长度ASL

H(key)=52%10=2 $H_{i}=(H(key)+d_{i})\%\ m,\ d_{i}=1,2,\ldots,k(k\leq m-1)$

<table><tr><td>关键字</td><td>10</td><td>21</td><td>32</td><td>42</td><td>52</td><td>75</td></tr><tr><td>比较次数</td><td>1</td><td>1</td><td>2</td><td>3</td><td>4</td><td>1</td></tr></table>

ASL成功= $(1+1+2+3+4+1)$ /6=2

\*注意！计算查找失败的情况一定是到空单元才算停止！！

即便已经查找到了散列表的最后一个单元，也要回到表头继续探测。

$$
\mathrm{Hi} = (\mathrm{H} (\text { key }) + \mathrm{di}) \% \mathrm{m}
$$

## 平均查找长度ASL

H(key)=52%10=2 $H_{i}=(H(key)+d_{i})\%\ m,\ d_{i}=1,2,\ldots,k(k\leq m-1)$

存放内容

10

21

32

42

52

75

数组下标

0

1

2

3

4

5

6

7

8

9

<table><tr><td>散列地址</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr><tr><td>比较次数(失败)</td><td>7</td><td>6</td><td>5</td><td>4</td><td>3</td><td>2</td><td>1</td><td>1</td><td>1</td><td>1</td></tr></table>

ASL成功= $(1+1+2+3+4+1)$ /6=2

ASL失败= $(7+6+5+4+3+2+1+1+1+1)/10=3.1$

\*注意！计算查找失败的情况一定是到空单元才算停止！！

即便已经查找到了散列表的最后一个单元，也要回到表头继续探测。

Hi= (H (key) +di) %m

散列表的查找

设散列函数H(key)=key % 13

![](images/p23_f74859b999b5036505d3bbd845ff6e5df4aeee84edb8caf6a396fd975e13790c.jpg)

<table><tr><td>关键字</td><td>14</td><td>1</td><td>27</td><td>79</td><td>68</td><td>55</td><td>19</td><td>84</td><td>20</td><td>23</td><td>10</td><td>11</td></tr><tr><td>比较次数</td><td>1</td><td>2</td><td>3</td><td>4</td><td>1</td><td>2</td><td>1</td><td>2</td><td>1</td><td>1</td><td>2</td><td>1</td></tr></table>

ASL成功 $= (1 + 2 + 3 + 4 + 1 + 2 + 1 + 2 + 1 + 1 + 2 + 1) / 12 = 1.75$

存放内容
(均为头指针)
数组下标

![](images/p23_2682aef87e5fb6a2eee94693054cdcedcb39b18aeb8f61b5e2a1e75539055f74.jpg)

![](images/p23_5318a415fc50f00dd364a8101d2a1e29ee268cf11fbd7f8a75e910ae432df210.jpg)  
散列表的查找

设散列函数H(key)=key % 13

![](images/p23_9ae06768fa6488b0c8a746b19865074ef1bdb82348e8da3173d01693882a278e.jpg)

![](images/p23_da607dd6db2134474a4b949365655ca99499f470d1b7bbaa19d736b40872a53a.jpg)

\*注: 求查找失败的平均查找长度时有两种观点,一种认为比较到空节点才算失败, 比较次数=冲突次数+1;另一种认为只有与关键字的比较才算比较次数本课程中空指针也计入比较次数

<table><tr><td>散列地址</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td></tr><tr><td>比较次数(失败)</td><td>1</td><td>5</td><td>1</td><td>3</td><td>1</td><td>1</td><td>3</td><td>2</td><td>1</td><td>1</td><td>3</td><td>2</td><td>1</td></tr></table>

ASL成功 $= (1 + 2 + 3 + 4 + 1 + 2 + 1 + 2 + 1 + 1 + 2 + 1) / 12 = 1.75$

## 散列表的删除

## 散列表的删除

链地址法：直接删除

根据不同的处理冲突办法决定删除操作：

开放定址法：不可以直接删除散列表中关键字，仅做删除标记

## 小试刀

【2019】现有长度为11且初始为空的散列表HT，散列函数是H(key)=key%7，采用线性探查（线性探测再散列）法解决冲突，将关键字87,40,30,6,11,22,98,20依次插入HT后，HT查找失败的平均查找长度是

A.4

B.5.25

C.6

D.6.29

## 小试刀

【2019】现有长度为11且初始为空的散列表HT，散列函数是H(key)=key%7，采用线性探查（线性探测再散列）法解决冲突，将关键字87,40,30,6,11,22,98,20依次插入HT后，HT查找失败的平均查找长度是

A.4

B.5.25

C.6

D.6.29

## 小试刀

【2019】现有长度为11且初始为空的散列表HT，散列函数是H(key)=key%7，采用线性探查（线性探测再散列）法解决冲突，将关键字87,40,30,6,11,22,98,20依次插入HT后，HT查找失败的平均查找长度是

## 小试刀

【2019】现有长度为11且初始为空的散列表HT，散列函数是H(key)=key%7，采用线性探查（线性探测再散列）法解决冲突，将关键字87,40,30,6,11,22,98,20依次插入HT后，HT查找失败的平均查找长度是对应散列地址：3, 5, 2, 6, 4, 1, 0, 6

发生冲突，使用线性探查方法处理冲突

<table><tr><td>存放内容</td><td>98</td><td>22</td><td>30</td><td>87</td><td>11</td><td>40</td><td>6</td><td>20</td><td></td><td></td><td></td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td></tr></table>

<table><tr><td>散列地址</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>-</td><td>-</td><td>-</td><td>-</td></tr><tr><td>比较次数(失败)</td><td>9</td><td>8</td><td>7</td><td>6</td><td>5</td><td>4</td><td>3</td><td>-</td><td>-</td><td>-</td><td>-</td></tr></table>

## 小试刀

【2019】现有长度为11且初始为空的散列表HT，散列函数是H(key)=key%7，采用线性探查（线性探测再散列）法解决冲突，将关键字87,40,30,6,11,22,98,20依次插入HT后，HT查找失败的平均查找长度是对应散列地址：3, 5, 2, 6, 4, 1, 0, 6

<table><tr><td>存放内容</td><td>98</td><td>22</td><td>30</td><td>87</td><td>11</td><td>40</td><td>6</td><td>20</td><td></td><td></td><td></td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td></tr></table>

<table><tr><td>散列地址</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>-</td><td>-</td><td>-</td><td>-</td></tr><tr><td>比较次数(失败)</td><td>9</td><td>8</td><td>7</td><td>6</td><td>5</td><td>4</td><td>3</td><td>-</td><td>-</td><td>-</td><td>-</td></tr></table>

ASL失败= $(9+8+7+6+5+4+3)$ /7=6

---

<!-- 分块 24: p649-668 -->

## bok25 基礎 班、考研数据結構

## 并查集

## 并查集定义

并查集用于处理一些不交集的合并及查询问题，支持以下操作：

\- Initial (S)：将集合S中的每个元素都初始化为单元素子集合。

\- Find（S，x）：查询某个元素属于哪个集合，通常是返回集合内的一个“代表元素”。这个操作是为了判断两个元素是否在同一个集合之中。

\- Union (S, root1, root2): 将两个集合合并为一个。

## 并查集存储

![](images/p24_75b391a8115c4ede2e4c7b76b63ab69ab8c4f6250c33680fe9bb6be8430c7037.jpg)

## 双亲表示法存储!

<table><tr><td>存储数据</td><td>-1</td><td>0</td><td>0</td><td>0</td><td>2</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr></table>

## 并查集

初始化

## 并查集 初始化

```lisp
#define MAXSIZE 10
void Initial(int S[])
{
    for (int i=0; i<MAXSIZE; i++)
    s[i]=-1;
}
```

## 并查集

查找

## 并查集查找

查找元素x并返回x所在集合的根。时间复杂度为O（h），h为集合树的高度。

```c
int Find(int S[], int x)
{
    while(S[x]>=0)
    x=S[x];
    return x;
}
```

## 并查集查找

查找元素x并返回x所在集合的根。时间复杂度为O（h），h为集合树的高度。

```c
int Find(int S[], int x)
{
    while(S[x]>=0) S[x]=S[0]=0
    x=S[x]; x=S[2] (x=0)
    return x;
}
```

![](images/p24_76a354b60b38a8ed2371567c44fe1614b2107665bd62866f8368c522325d2142.jpg)

<table><tr><td>存储数据</td><td>-1</td><td>0</td><td>0</td><td>0</td><td>2</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr></table>

## 并查集

## 查找的优化路径压缩

并查集 查找的优化路径压缩

```txt
int Find(int S[], int x)
{
    int root = x;
    while (S[root] >= 0)
    root = S[root];
    while (x != root)
    {
    int t = S[x];
    S[x] = root;
    x = t;
    }
    return root;
}
```

## 并查集 查找的优化路径压缩

```txt
int Find(int S[], int x)
{
    int root = x;
    while (S[root] >= 0)
    root = S[root];
    while (x != root)
    {
    int t = S[x];
    S[x] = root;
    x = t;
    }
    return root;
}
```

![](images/p24_6c8d888fa044d5f5503dc506cd39b74ff04abb964fe25611ee398fda0afcfb3e.jpg)

<table><tr><td>存储数据</td><td>-1</td><td>0</td><td>0</td><td>2</td><td>3</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr></table>

## 并查集 查找的优化路径压缩

```txt
int Find(int S[], int x) 传入S[], 4
{
    int root = x; root = 4
    while (S[root] >= 0) S[0] = -1 不进入循环
    root = S[root]; root = S[2] = 0
    while (x != root) x = 0 root = 0 x = root
    {
    int t = S[x]; t = S[2] = 0
    S[x] = root; S[2] = 0
    x = t; x = 0
    }
    return root; return 0
}
```

![](images/p24_52a88a73e6e1074511a35e1c1c4fa46f8e9274d07bd575a6d2c9e4319efc2fa9.jpg)

<table><tr><td>存储数据</td><td>-1</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr></table>

## 并查集

合并

## 并查集合并

```txt
void Union(int S[], int root1, int root2)
{
    if (root1 = root2)
    return;
    S[root2] = root1;
}
```

## 并查集合并

```txt
void Union(int S[], int root1, int root2)
{
    if (root1 = root2)
    return;
    S[root2] = root1;
}
```

![](images/p24_362f8ea353dce47b65d5dfd3a1224b2428bb5cab4483636f63e2bc3ca1747c32.jpg)

![](images/p24_913dbedfdc8efe548c83c1ce1b0844c6c9a849bc4c8e754b4765581d81861c50.jpg)

<table><tr><td>存储数据</td><td>-1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>2</td><td>3</td><td>-1</td><td>7</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 并查集合并

```c
void Union(int S[], int root1, int root2)
{
    if (root1 = root2) 7 ≠ 0 跳过 if
    return;
    S[root2] = root1; S[0] = 7
}
```

传入S[] , 7 , 0

存储数据数组下标

![](images/p24_1fa63fb2c310a9be2f0ab1a13a12ce755e1b47c85a770803d114415192e35369.jpg)

<table><tr><td>7</td><td>0</td><td>0</td><td>0</td><td>1</td><td>2</td><td>3</td><td>-1</td><td>7</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 并查集

## 合并的优化

普通合并方式，0,1,2,3,4,5,6在日后寻找根的过程中，搜索长度都变长了

通过控制必须小集合合并到大集合之下，可以只让本例中的7,8寻找根的长度变长

![](images/p24_531a2f057f3e913b83b5cc6c675e0b17bd8ccace20e704bda752ef01c1ee6915.jpg)

存储数据
数组下标

<table><tr><td>7</td><td>0</td><td>0</td><td>0</td><td>1</td><td>2</td><td>3</td><td>-1</td><td>7</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 并查集合并的优化

普通合并方式，0,1,2,3,4,5,6在日后寻找根的过程中，搜索长度都变长了

通过控制必须小集合合并到大集合之下，可以只让本例中的7,8寻找根的长度变长

```txt
void Union(int S[], int root1, int root2)
{
    if (root1 = root2) return;
    if (S[root2] > S[root1])
    {
    S[root1] = S[root1] + S[root2];
    S[root2] = root1;
    }
    else
    {
    S[root2] = S[root1] + S[root2];
    S[root1] = root2;
    }
}
```

![](images/p24_8573128fa5c2aa7733abef4ec83bac234cf02c878837db4111ccb7b266a59cc3.jpg)

<table><tr><td>存储数据</td><td>-7</td><td>0</td><td>0</td><td>0</td><td>1</td><td>2</td><td>3</td><td>-2</td><td>7</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

根节点需要标记本集合元素的个数

## 并查集合并的优化

普通合并方式，0,1,2,3,4,5,6在日后寻找根的过程中，搜索长度都变长了。通过控制必须小集合合并到大集合之下，可以只让本例中的7,8寻找根的长度变长

```txt
void Union(int S[], int root1, int root2)
{
    if (root1 = root2) return;
    if (S[root2] > S[root1])
    {
    S[root1] = S[root1] + S[root2];
    S[root2] = root1;
    }
    else
    {
    S[root2] = S[root1] + S[root2];
    S[root1] = root2;
    }
}
```

![](images/p24_9f9f8c2b2b3978d27226788e5eb13511169f9a298e72d5cfca96a2a3273e3505.jpg)

<table><tr><td>存储数据</td><td>-9</td><td>0</td><td>0</td><td>0</td><td>1</td><td>2</td><td>3</td><td>0</td><td>7</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

改进后的合并操作可以使最终的集合树高度不超过 $\lfloor log_2n\rfloor +1$

---

<!-- 分块 25: p669-706 -->

## bok25 基礎 班、考研数据結構

## 排序

## 排序

定义：关键字的非递减或非递增顺序对一组记录重新进行排列的操作

## 排序

定义：关键字的非递减或非递增顺序对一组记录重新进行排列的操作

概念：

稳定性：有两个关键字相同的元素，经过排序后，他们的相对顺序仍然不变，即为算法是稳定的

待排序序列

<table><tr><td>1</td><td>3</td><td>2</td><td>2</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr></table>

稳定排序后结果

待排序序列

<table><tr><td>1</td><td>3</td><td>2</td><td>2</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr></table>

不稳定排序后结果

## 排序

定义：关键字的非递减或非递增顺序对一组记录重新进行排列的操作

概念：

稳定性：有两个关键字相同的元素，经过排序后，他们的相对顺序仍然不变，即为算法是稳定的

待排序序列

<table><tr><td>1</td><td>3</td><td>2</td><td>2</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr></table>

稳定排序后结果

<table><tr><td>1</td><td>2</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr></table>

待排序序列

<table><tr><td>1</td><td>3</td><td>2</td><td>2</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr></table>

不稳定排序后结果

<table><tr><td>1</td><td>2</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr></table>

## 排序

定义：关键字的非递减或非递增顺序对一组记录重新进行排列的操作

概念：

稳定性：有两个关键字相同的元素，经过排序后，他们的相对顺序仍然不变，即为算法是稳定的

待排序序列

稳定排序相对顺序不变

<table><tr><td>1</td><td>3</td><td>2</td><td>2</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr></table>

稳定排序后结果

<table><tr><td>1</td><td>2</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr></table>

待排序序列

<table><tr><td>1</td><td>3</td><td>2</td><td>2</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr></table>

不稳定排序后结果

<table><tr><td>1</td><td>2</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr></table>

## 排序

定义：关键字的非递减或非递增顺序对一组记录重新进行排列的操作

概念：

稳定性：有两个关键字相同的元素，经过排序后，他们的相对顺序仍然不变，即为算法是稳定的

待排序序列

稳定排序后结果

<table><tr><td>1</td><td>3</td><td>2</td><td>2</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr><tr><td>1</td><td>2</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr></table>

不稳定排序相对顺序发生改变！红蓝变成了蓝红

待排序序列

<table><tr><td>1</td><td>3</td><td>2</td><td>2</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr></table>

不稳定排序后结果

<table><tr><td>1</td><td>2</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr></table>

## 排序

定义：关键字的非递减或非递增顺序对一组记录重新进行排列的操作

概念：

稳定性：有两个关键字相同的元素，经过排序后，他们的相对顺序仍然不变，即为算法是稳定的

内部排序：排序期间元素全部存放在内存中的排序

外部排序：内存一次不能容纳全部记录，在排序过程中也需要对外存进行访问的排序过程

## 内部排序 插入排序

## 插入排序

## 直接插入排序

## 插入排序直接插入排序

## 核心思想

<table><tr><td>-</td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr></table>

未排序序列

## 插入排序直接插入排序

## 核心思想

1. 分割为已排序和未排序两组

2. 每次把未排序序列的第一个插入到已排序序列的合适位置

<table><tr><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr></table>

未排序序列

已有序序列

## 插入排序直接插入排序

核心思想

1. 分割为已排序和未排序两组

2. 每次把未排序序列的第一个插入到已排序序列的合适位置

<table><tr><td>13</td><td>27</td><td>38</td><td>49</td><td>65</td><td>76</td><td>97</td><td>49</td></tr></table>

未排序序列

已有序序列

## 插入排序直接插入排序

核心思想

1. 分割为已排序和未排序两组

2. 每次把未排序序列的第一个插入到已排序序列的合适位置

<table><tr><td>13</td><td>27</td><td>38</td><td>49</td><td>49</td><td>65</td><td>76</td><td>97</td></tr></table>

未排序序列

已有序序列

## 插入排序直接插入排序

核心思想

1. 分割为已排序和未排序两组

2. 每次把未排序序列的第一个插入到已排序序列的合适位置

<table><tr><td>13</td><td>27</td><td>38</td><td>49</td><td>49</td><td>65</td><td>76</td><td>97</td></tr></table>

排序完成

## 插入排序直接插入排序

```javascript
void InsertSort(SqList &L)
{// 对顺序表 L 进行直接插入排序
for(i=2;i<=L.length;++i)
    if(L[i]<L[i-1])    //“<”，需将 L[i] 插入有序子表
{
    L[0]=L[i];    //将待插入的记录暂存到监视哨中
    L[i]=L[i-1];    //L[i-1]后移
    for(j=i-2; L[0]<L[j]; --j){//从后向前寻找插入位置
    L[j+1]=L[j];// 记录逐个后移，直到找到插入位置
}
    L[j+1]=L[0];//将L[0]即原L[i]，插入正确位置
}//if
}
```

## 插入排序直接插入排序

```javascript
void InsertSort(SqList &L)
{// 对顺序表 L 进行直接插入排序
for(i=2;i<=L.length;++i)
    if(L[i]<L[i-1])    //“<”，需将 L[i] 插入有序子表
{
    L[0]=L[i];    //将待插入的记录暂存到监视哨中
    L[i]=L[i-1];    //L[i-1]后移
    for(j=i-2; L[0]<L[j]; --j){//从后向前寻找插入位置
    L[j+1]=L[j]; // 记录逐个后移，直到找到插入位置
}
    L[j+1]=L[0]; //将L[0]即原L[i]，插入正确位置
}//if
```

1. 从 $i = 2$ （待排序表的第2个元素）开始，如果该元素小于前一个元素，则需要进行插入

2. 每次插入之前都要先将当前元素复制到哨兵位置

3. 将当前元素前一个元素后移，覆盖当前元素

4. 在已有序表中寻找插入位置：因为已判断过前一个元素和当前元素的大小，因此从j=i-2即前前一个元素开始向前寻找插入位置，未找到时每一轮都让j指向的元素后移，给插入元素腾位置5. 找到插入位置，将存放待插入元素的哨兵位置的元素复制到插入位置，完成插入

<table><tr><td>存储元素</td><td>-</td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 插入排序直接插入排序

未排序状态

<table><tr><td>存储元素</td><td>-</td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

排序前后均为先红49后蓝49直接插入排序是稳定的排序算法

直接插入排序完成

<table><tr><td>存储元素</td><td>49</td><td>13</td><td>27</td><td>38</td><td>49</td><td>49</td><td>65</td><td>76</td><td>97</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 插入排序直接插入排序

## 未排序状态

<table><tr><td>存储元素</td><td>-</td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 直接插入排序完成

<table><tr><td>存储元素</td><td>49</td><td>13</td><td>27</td><td>38</td><td>49</td><td>49</td><td>65</td><td>76</td><td>97</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

排序前后均为先红49后蓝49直接插入排序是稳定的排序算法

空间复杂度O(1)

时间复杂度:

平均情况下O(n²)

最好情况下O(n)

最坏情况下O(n²)

## 插入排序

## 折半插入排序

## 插入排序折半插入排序

```javascript
void BInsertSort(SqList &L)
{// 对顺序表 L 进行折半插入排序
for(i=2;i<=L.length;++i)
{
    L[0]=L[i]; //待插入的记录暂存在监视哨
    low=1;high=i-1; //置查找区间初值
    while(low<=high)//在L[low..high]中折半查找插入的位置
    {
    m=(low+high)/2; //折半
    if(L[0]<L[m]) high=m-1;//插入点在前一子表
    else low=m+1;//插入点在后一子表
    } //while
    for(j=i-1;j>=high+1;--j)
    {
    L[j+1]=L[j]; //记录后移
    }
    L[high+1]=L[0]; // 将L[0] 即原 L[i], 插入正确位置
    } //for
}
```

## 插入排序折半插入排序

```txt
void BInsertSort(SqList &L)
{// 对顺序表 L 进行折半插入排序
for(i=2;i<=L.length;++i)
{
    L[0]=L[i]; //待插入的记录暂存在监视哨
    low=1;high=i-1; //置查找区间初值
    while(low<=high)//在L[low..high]中折半查找插入的位置
    {
    m=(low+high)/2; //折半
    if(L[0]<L[m]) high=m-1;//插入点在前一子表
    else low=m+1;//插入点在后一子表
    } //while
    for(j=i-1;j>=high+1;--j)
    {
    L[j+1]=L[j]; //记录后移
    }
    L[high+1]=L[0]; // 将L[0] 即原 L[i], 插入正确位置
    } //for
```

1. 从 $i = 2$ （待排序表的第二个元素）开始进行折半插入排序 L[0] 存放待插入的记录

2. 在low到high之间折半查找需要插入的位置

3. 向后移动需插入位置后所有元素，再将L[0]插入回该位置

<table><tr><td>存储内容</td><td>-</td><td>27</td><td>49</td><td>13</td><td>38</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr></table>

## 插入排序折半插入排序

```javascript
void BInsertSort(SqList &L)
{// 对顺序表 L 进行折半插入排序
for(i=2;i<=L.length;++i)
{
    L[0]=L[i]; //待插入的记录暂存在监视哨
    low=1;high=i-1; //置查找区间初值
    while(low<=high)//在L[low..high]中折半查找插入的位置
    {
    m=(low+high)/2; //折半
    if(L[0]<L[m]) high=m-1;//插入点在前一子表
    else low=m+1;//插入点在后一子表
    } //while
    for(j=i-1;j>=high+1;--j)
    {
    L[j+1]=L[j]; //记录后移
    }
    L[high+1]=L[0]; // 将L[0] 即原 L[i], 插入正确位置
    } //for
}
```

<table><tr><td>存储内容</td><td>38</td><td>13</td><td>27</td><td>38</td><td>49</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr></table>

稳定算法复杂度仍为 $O(n^{2})$ 只减少比较次数移动次数未改变

## 插入排序

希尔排序
(缩小增量排序)

## 插入排序希尔排序 (缩小增量排序)

## 基本思想

1. 把待排序表相隔几个元素分割成几个子表

2. 对每个子表分别进行直接插入排序

3. 整个表中的元素已基本有序时，再对全体记录进行一次直接插入排序

## 插入排序希尔排序 (缩小增量排序)

基本思想

1. 把待排序表相隔几个元素分割成几个子表

2. 对每个子表分别进行直接插入排序

3. 整个表中的元素已基本有序时，在对全体记录进行一次直接插入排序

假设取 $d_{1}=5$ ， $d_{2}=3$ ，再直接插入排序

<table><tr><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td><td>55</td><td>04</td></tr></table>

## 插入排序希尔排序 (缩小增量排序)

基本思想

1. 把待排序表相隔几个元素分割成几个子表

2. 对每个子表分别进行直接插入排序

3. 整个表中的元素已基本有序时，在对全体记录进行一次直接插入排序

假设取 $d_{1}=5$ ， $d_{2}=3$ ，再直接插入排序

<table><tr><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td><td>55</td><td>04</td></tr></table>

$d_{1} = 5$

## 插入排序希尔排序 (缩小增量排序)

基本思想

1. 把待排序表相隔几个元素分割成几个子表

2. 对每个子表分别进行直接插入排序

3. 整个表中的元素已基本有序时，在对全体记录进行一次直接插入排序

假设取 $d_{1}=5$ ， $d_{2}=3$ ，再直接插入排序

<table><tr><td>13</td><td>38</td><td>65</td><td>97</td><td>76</td><td>49</td><td>27</td><td>49</td><td>55</td><td>04</td></tr></table>

$d_{1} = 5$

## 插入排序希尔排序 (缩小增量排序)

基本思想

1. 把待排序表相隔几个元素分割成几个子表

2. 对每个子表分别进行直接插入排序

3. 整个表中的元素已基本有序时，在对全体记录进行一次直接插入排序

假设取 $d_{1}=5$ ， $d_{2}=3$ ，再直接插入排序

<table><tr><td>13</td><td>27</td><td>65</td><td>97</td><td>76</td><td>49</td><td>38</td><td>49</td><td>55</td><td>04</td></tr></table>

$d_{1} = 5$

## 插入排序希尔排序 (缩小增量排序)

基本思想

1. 把待排序表相隔几个元素分割成几个子表

2. 对每个子表分别进行直接插入排序

3. 整个表中的元素已基本有序时，在对全体记录进行一次直接插入排序

假设取 $d_{1}=5$ ， $d_{2}=3$ ，再直接插入排序

<table><tr><td>13</td><td>27</td><td>49</td><td>97</td><td>76</td><td>49</td><td>38</td><td>65</td><td>55</td><td>04</td></tr></table>

$d_{1} = 5$

## 插入排序希尔排序 (缩小增量排序)

基本思想

1. 把待排序表相隔几个元素分割成几个子表

2. 对每个子表分别进行直接插入排序

3. 整个表中的元素已基本有序时，在对全体记录进行一次直接插入排序

假设取 $d_{1}=5$ ， $d_{2}=3$ ，再直接插入排序

<table><tr><td>13</td><td>27</td><td>49</td><td>55</td><td>76</td><td>49</td><td>38</td><td>65</td><td>97</td><td>04</td></tr></table>

$d_{1} = 5$

<table><tr><td>13</td><td>27</td><td>49</td><td>55</td><td>04</td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td></tr></table>

假设取 $d_{1}=5$ ， $d_{2}=3$ ，再直接插入排序  
第一趟排序完成取第二趟排序的 $d_{2}=3$

## 插入排序希尔排序 (缩小增量排序)

基本思想

1. 把待排序表相隔几个元素分割成几个子表

2. 对每个子表分别进行直接插入排序

3. 整个表中的元素已基本有序时，在对全体记录进行一次直接插入排序

## 插入排序希尔排序 (缩小增量排序)

基本思想

1. 把待排序表相隔几个元素分割成几个子表

2. 对每个子表分别进行直接插入排序

3. 整个表中的元素已基本有序时，在对全体记录进行一次直接插入排序

假设取 $d_{1}=5$ ， $d_{2}=3$ ，再直接插入排序

![](images/p25_204c45a7c44bed65def40b1cab1c4e515640cefdd3f5f29601ac0952af378c3d.jpg)  
第一趟排序完成取第二趟排序的 $d_{2}=3$

## 插入排序希尔排序 (缩小增量排序)

基本思想

1. 把待排序表相隔几个元素分割成几个子表

2. 对每个子表分别进行直接插入排序

3. 整个表中的元素已基本有序时，在对全体记录进行一次直接插入排序

假设取 $d_{1}=5$ ， $d_{2}=3$ ，再直接插入排序

![](images/p25_7e67f2b612f820e5a6464fe717f374492d99a379e941313b808ac3fcd10d240f.jpg)  
第一趟排序完成取第二趟排序的 $d_{2}=3$

## 插入排序希尔排序 (缩小增量排序)

基本思想

1. 把待排序表相隔几个元素分割成几个子表

2. 对每个子表分别进行直接插入排序

3. 整个表中的元素已基本有序时，在对全体记录进行一次直接插入排序

假设取 $d_{1}=5$ ， $d_{2}=3$ ，再直接插入排序

![](images/p25_15d200fbbd7b523c3ae1760ab297cb6e0f32a4864885bef132f14317315fcf7f.jpg)  
第一趟排序完成取第二趟排序的 $d_{2}=3$

## 插入排序希尔排序 (缩小增量排序)

基本思想

1. 把待排序表相隔几个元素分割成几个子表

2. 对每个子表分别进行直接插入排序

3. 整个表中的元素已基本有序时，在对全体记录进行一次直接插入排序

假设取 $d_{1}=5$ ， $d_{2}=3$ ，再直接插入排序

<table><tr><td>13</td><td>04</td><td>49</td><td>38</td><td>27</td><td>49</td><td>55</td><td>65</td><td>97</td><td>76</td></tr></table>

已有序序列：未排序序列

第二趟排序完成

第三趟直接插入排序

## 插入排序希尔排序 (缩小增量排序)

基本思想

1. 把待排序表相隔几个元素分割成几个子表

2. 对每个子表分别进行直接插入排序

3. 整个表中的元素已基本有序时，在对全体记录进行一次直接插入排序

假设取 $d_{1}=5$ ， $d_{2}=3$ ，再直接插入排序

<table><tr><td>04</td><td>13</td><td>27</td><td>38</td><td>49</td><td>49</td><td>55</td><td>65</td><td>97</td><td>76</td></tr></table>

已有序序列：未排序序列

第二趟排序完成

第三趟直接插入排序

## 插入排序希尔排序 (缩小增量排序)

基本思想

1. 把待排序表相隔几个元素分割成几个子表

2. 对每个子表分别进行直接插入排序

3. 整个表中的元素已基本有序时，在对全体记录进行一次直接插入排序

假设取 $d_{1}=5$ ， $d_{2}=3$ ，再直接插入排序

<table><tr><td>04</td><td>13</td><td>27</td><td>38</td><td>49</td><td>49</td><td>55</td><td>65</td><td>76</td><td>97</td></tr></table>

第三趟排序完成

希尔排序是不稳定算法！时间复杂度涉及数学上尚未解决的难题，最坏情况下为 $O(n^{2})$

---

<!-- 分块 26: p707-731 -->

## bok25 基礎 班、考研数据結構

## 交换排序冒泡排序

## 交换排序冒泡排序

## 基本思想

从前往后依次比较相邻元素，如果逆序则交换，不断循环到有序
从后往前也行

1号元素与2号元素比较（交换），2号与3号……n-1与n号元素比较（交换）称为第一趟冒泡排序第一趟冒泡排序后，关键字最大的元素被安置在最后一个记录的位置上

再进行第二趟，第三趟……直到整体有序

已有序元素

## 交换排序冒泡排序

基本思想

```javascript
从前往后依次比较相邻元素，如果逆序则交换，不断循环到有序
从后往前也行
void BubbleSort(SqList &L)
{// 对顺序表 L 进行冒泡排序
m=L.length-1;
flag=1;//flag 置为 0，如果本趟排序没有发生交换，则不会执行下一趟排序
while((m>0)&&(flag==1))
{
flag=0; //flag用来标记某一趟排序是否发生交换
for(j=1;j<=m;j++)
{
if(L[j]>L[j+1])
{
flag=1; //flag 置为 1，表示本趟排序发生了交换
t=L[j];
L[j]=L[j+1];
L[j+1]=t;//交换前后两个记录
} //if
}//for
--m;
} //while
} //BubbleSort
```

平均时间复杂度O(n²)
空间复杂度O(1)
稳定排序
也适用于链式存储

## 交换排序冒泡排序

基本思想

从前往后依次比较相邻元素，如果逆序则交换，不断循环到有序
从后往前也行

```txt
void BubbleSort(SqList &L)
{// 对顺序表 L 进行冒泡排序
m=L.length-1;
flag=1;//flag 置为 0，如果本趟排序没有发生交换，则不会执行下一趟排序
while((m>0)&&(flag==1))
{
    flag=0; //flag用来标记某一趟排序是否发生交换
    for(j=1;j<=m;j++)
    {
    if(L[j]>L[j+1])
    {
    flag=1; //flag 置为 1，表示本趟排序发生了交换
    t=L[j];
    L[j]=L[j+1];
    L[j+1]=t;//交换前后两个记录
    } //if
    }//for
    --m;
} //while
} //BubbleSort
```

1. 设立一个flag记录本轮是否发生交换m记录仍无序的元素个数

## 交换排序冒泡排序

基本思想

从前往后依次比较相邻元素，如果逆序则交换，不断循环到有序
从后往前也行

```txt
void BubbleSort(SqList &L)
{// 对顺序表 L 进行冒泡排序
m=L.length-1;
flag=1;//flag 置为 0，如果本趟排序没有发生交换，则不会执行下一趟排序
while((m>0)&&(flag==1))
{
    flag=0; //flag用来标记某一趟排序是否发生交换
    for(j=1;j<=m;j++)
    {
    if(L[j]>L[j+1])
    {
    flag=1; //flag 置为 1，表示本趟排序发生了交换
    t=L[j];
    L[j]=L[j+1];
    L[j+1]=t;//交换前后两个记录
    } //if
    }//for
    --m;
} //while
```

```javascript
} //BubbleSort
```

1. 设立一个flag记录本轮是否发生交换m记录仍无序的元素个数

2. 在m仍大于0时，flag=1（本轮发生交换）时不断进行以下操作：

2-1 将flag置0，开始新的一轮冒泡  
2-2 判断当前元素和下一个元素大小  
如果逆序则交换，并且置flag=1

## 交换排序冒泡排序

```txt
void BubbleSort(SqList &L) 传入顺序表
{// 对顺序表 L 进行冒泡排序
m=L.length-1;
flag=1;//flag 置为 0，如果本趟排序没有发生交换，则不会执行下一趟排序
while((m>0)&&(flag==1))
{
    flag=0; //flag用来标记某一趟排序是否发生交换
    for(j=1;j<=m;j++)
    {
    if(L[j]>L[j+1])
    {
    flag=1; //flag 置为 1，表示本趟排序发生了交换
    t=L[j];
    L[j]=L[j+1];
    L[j+1]=t;//交换前后两个记录
    } //if
    }//for
    --m;
} //while
} //BubbleSort
```

<table><tr><td>存储内容</td><td>-</td><td>15</td><td>27</td><td>29</td><td>38</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr></table>

## 交换排序冒泡排序

基本思想

```javascript
从前往后依次比较相邻元素，如果逆序则交换，不断循环到有序
从后往前也行
void BubbleSort(SqList &L)
{// 对顺序表 L 进行冒泡排序
m=L.length-1;
flag=1;//flag 置为 0，如果本趟排序没有发生交换，则不会执行下一趟排序
while((m>0)&&(flag==1))
{
flag=0; //flag用来标记某一趟排序是否发生交换
for(j=1;j<=m;j++)
{
if(L[j]>L[j+1])
{
flag=1; //flag 置为 1，表示本趟排序发生了交换
t=L[j];
L[j]=L[j+1];
L[j+1]=t;//交换前后两个记录
} //if
}//for
--m;
} //while
} //BubbleSort
```

平均时间复杂度O(n²)
空间复杂度O(1)
稳定排序
也适用于链式存储

## 交换排序 快速排序

## 交换排序快速排序

## 针对冒泡排序的改进

基本思想

1. 选择一个元素作为枢纽（选择表中第一个元素）

2. 让枢纽左边存储小于枢纽的元素，右边存储大于枢纽的元素

具体做法：表左右侧设立low,high指针，初始low=1;high=L.length

2-1.从表最右侧向左搜索，找到第一个小于枢纽关键字的记录，移到low处

2-2.从表的最左侧位置，向右搜索到第一个关键字大于枢纽的记录和枢纽交换重复2-1及2-2,直到low==high，此时low或high的位置即枢纽在此趟排序中的最终位置原表被分为两个子表

## 交换排序快速排序

## 针对冒泡排序的改进

基本思想

1. 选择一个元素作为枢纽（选择表中第一个元素）

2. 让枢纽左边存储小于枢纽的元素，右边存储大于枢纽的元素

具体做法：表左右侧设立low,high指针，初始low=1;high=L.length

high指针往左（小）走，碰到比枢纽元素小的就把元素放到low位置，然后操作low指针

low指针往右（大）走，碰到比枢纽元素大的就把元素放到high位置，然后操作high指针

## 交换排序快速排序

```javascript
void QSort(SqList &L, int low, int high)
{//调用前置初值 : low=1; high=L.length;
// 对顺序表 L 中的子表 L[low..high] 进行快速排序
if(low<high)
{ //长度大于1
    pivotloc=Partition(L, low, high);
    //将L[low..high]一分为二，pivotloc是枢轴位置
    QSort(L, low, pivotloc-1); //对左子表递归排序
    QSort(L, pivotloc+1, high); //对右子表递归排序
    }
}
```

```txt
int Partition(SqList &L, int low, int high)
{// 对顺序表 L 中的子表 L[low..high] 进行一趟排序，返回枢轴位置
    L[0]=L[low]; //用子表的第一个记录作为枢轴记录
    pivotkey=L[low]; //枢轴记录关键字保存在pivotkey中
    while(low<high)//从表的两端交替地向中间查找
    {
    while(low<high&&L[high]>=pivotkey) --high;
    L[low]=L[high]; // 将比枢轴记录小的记录移到低端
    while(low<high&&L[low]<=pivotkey) ++low;
    L[high]=L[low]; // 将比枢轴记录大的记录移到高端
    } //while
    L[low]=L[0]; //枢轴记录到位
    return low;//返回枢轴位置
}
```

<table><tr><td>存储内容</td><td>-</td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 交换排序快速排序

void QSort(SqList &L, int low, int high)
{//调用前置初值 :low=1; high=L.length;
// 对顺序表 L 中的子表 L[low..high] 进行快速排序
if(low<high)
{ //长度大于1
    pivotloc=Partition(L, low, high);
    //将L[low..high]一分为二，pivotloc是枢轴位置
    QSort(L, low, pivotloc-1); //对左子表递归排序
    QSort(L, pivotloc+1, high); //对右子表递归排序

1. low>=high即排序完成，在未排序完成前，进行以下操作：1-1对无序表进行一次快排，返回本次的枢纽下标pivotloc

1-2 对无序表从最左到pivotloc-1递归的进行完整快速排序  
1-3 对无序表从pivotloc+1到最右边递归的进行完整快速排序

<table><tr><td>存储内容</td><td>-</td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 交换排序快速排序

```javascript
void QSort(SqList &L, int low, int high)
{//调用前置初值 : low=1; high=L.length;
// 对顺序表 L 中的子表 L[low..high] 进行快速排序
if(low<high)
{ //长度大于1
    pivotloc=Partition(L, low, high);
    //将L[low..high]一分为二，pivotloc是枢轴位置
    QSort(L, low, pivotloc-1); //对左子表递归排序
    QSort(L, pivotloc+1, high); //对右子表递归排序
}
```

```txt
int Partition(SqList &L, int low, int high)
{// 对顺序表 L 中的子表 L[low..high] 进行一趟排序，返回枢轴位置
    L[0]=L[low]; //用子表的第一个记录作为枢轴记录
    pivotkey=L[low]; //枢轴记录关键字保存在pivotkey中
    while(low<high)//从表的两端交替地向中间查找
    {
    while(low<high&&L[high]>=pivotkey) --high;
    L[low]=L[high]; // 将比枢轴记录小的记录移到低端
    while(low<high&&L[low]<=pivotkey) ++low;
    L[high]=L[low]; // 将比枢轴记录大的记录移到高端
    } //while
    L[low]=L[0]; //枢轴记录到位
    return low;//返回枢轴位置
}
```

<table><tr><td>存储内容</td><td>-</td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 交换排序快速排序

```txt
int Partition(SqList &L, int low, int high)
{// 对顺序表 L 中的子表 L[low..high] 进行一趟排序，返回枢轴位置
    L[0]=L[low]; // 用子表的第一个记录作为枢轴记录
    pivotkey=L[low]; // 枢轴记录关键字保存在pivotkey中
    while(low<high)//从表的两端交替地向中间查找
    {
    while(low<high&&L[high]>=pivotkey) --high;
    L[low]=L[high]; // 将比枢轴记录小的记录移到低端
    while(low<high&&L[low]<=pivotkey) ++low;
    L[high]=L[low]; // 将比枢轴记录大的记录移到高端
    } //while
    L[low]=L[0]; // 枢轴记录到位
    return low;//返回枢轴位置
}
```

<table><tr><td>存储内容</td><td>-</td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 交换排序快速排序

```txt
一趟快速排序的操作代码：
1. 将第一个元素作为枢轴记录并且保存在pivotkey中
int Partition(SqList &L, int low, int high)
{// 对顺序表 L 中的子表 L[low..high] 进行一趟排序，返回枢轴位置
L[0]=L[low]; // 用子表的第一个记录作为枢轴记录
pivotkey=L[low]; // 枢轴记录关键字保存在pivotkey中
while(low<high)//从表的两端交替地向中间查找
{
    while(low<high&&L[high]>=pivotkey) --high;
    L[low]=L[high]; // 将比枢轴记录小的记录移到低端
    while(low<high&&L[low]<=pivotkey) ++low;
    L[high]=L[low]; // 将比枢轴记录大的记录移到高端
} //while
L[low]=L[0]; // 枢轴记录到位
return low;//返回枢轴位置
}
```

<table><tr><td>存储内容</td><td>-</td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 交换排序快速排序

一趟快速排序的操作代码：

1. 将第一个元素作为枢轴记录并且保存在pivotkey中

只要low<high，就要进行快排操作

int Partition(SqList &L, int low, int high)

while(low<high)//从表的两端交替地向中间查找

while(low<high&&L[high]>=pivotkey) --high;  
L[low]=L[high]; // 将比枢轴记录小的记录移到低端  
while(low<high&&L[low]<=pivotkey) ++low;  
L[high]=L[low]; // 将比枢轴记录大的记录移到高端} //while  
L[low]=L[0]; //枢轴记录到位  
return low; //返回枢轴位置

<table><tr><td>存储内容</td><td>-</td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 交换排序快速排序

一趟快速排序的操作代码：

1. 将第一个元素作为枢轴记录并且保存在pivotkey中

只要low<high，就要进行快排操作

2. 视角从high指针开始:

如果high指向的元素值大于pivotkey，high指针就前移直到发现high指向的元素值小于pivotkey，将该元素放在low指针指向的位置，并切换到low指针视角

如果low指向的元素值小于pivotkey，low指针就后移直到发现low指向的元素值大于pivotkey，将该元素放在high指针指向的位置，并切换回high指针视角int Partition(SqList &L, int low, int high)

{// 对顺序表 L 中的子表 L[low..high] 进行一趟排序，返回枢轴位置
L[0]=L[low]; //用子表的第一个记录作为枢轴记录
pivotkey=L[low]; //枢轴记录关键字保存在pivotkey中
while(low<high)//从表的两端交替地向中间查找

while(low<high&&L[high]>=pivotkey) --high; L[low]=L[high]; // 将比枢轴记录小的记录移到低端 while(low<high&&L[low]<=pivotkey) ++low; L[high]=L[low]; // 将比枢轴记录大的记录移到高端

} //while

L[low]=L[0]; //枢轴记录到位
return low; //返回枢轴位置

<table><tr><td>存储内容</td><td>-</td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 交换排序快速排序

一趟快速排序的操作代码：

1. 将第一个元素作为枢轴记录并且保存在pivotkey中

在low<high时，一趟快速排序尚未完成

2.视角从high指针开始：

如果high指向的元素值大于pivotkey，high指针就前移直到发现high指向的元素值小于pivotkey，将该元素放在low指针指向的位置，并切换到low指针视角

如果low指向的元素值小于pivotkey，low指针就后移直到发现low指向的元素值大于pivotkey，将该元素放在high指针指向的位置，并切换回high指针视角

3. 将枢轴元素放到low指针指向的位置，并且返回枢轴的下标

int Partition(SqList &L, int low, int high)

{// 对顺序表 L 中的子表 L[low..high] 进行一趟排序，返回枢轴位置
L[0]=L[low]; //用子表的第一个记录作为枢轴记录
pivotkey=L[low]; //枢轴记录关键字保存在pivotkey中
while(low<high)//从表的两端交替地向中间查找
{

while(low<high&&L[high]>=pivotkey) --high; L[low]=L[high]; // 将比枢轴记录小的记录移到低端 while(low<high&&L[low]<=pivotkey) ++low; L[high]=L[low]; // 将比枢轴记录大的记录移到高端 } //while

L[low]=L[0]; //枢轴记录到位
return low; //返回枢轴位置

<table><tr><td>存储内容</td><td>-</td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 交换排序快速排序

```javascript
void QSort(SqList &L, int low, int high)
{//调用前置初值 : low=1; high=L.length;
// 对顺序表 L 中的子表 L[low..high] 进行快速排序
if(low<high)
{ //长度大于1
    pivotloc=Partition(L, low, high);
    //将L[low..high]一分为二，pivotloc是枢轴位置
    QSort(L, low, pivotloc-1); //对左子表递归排序
    QSort(L, pivotloc+1, high); //对右子表递归排序
    }
}
```

```txt
int Partition(SqList &L, int low, int high)
{// 对顺序表 L 中的子表 L[low..high] 进行一趟排序，返回枢轴位置
    L[0]=L[low]; // 用子表的第一个记录作为枢轴记录
    pivotkey=L[low]; // 枢轴记录关键字保存在pivotkey中
    while(low<high)//从表的两端交替地向中间查找
    {
    while(low<high&&L[high]>=pivotkey) --high;
    L[low]=L[high]; // 将比枢轴记录小的记录移到低端
    while(low<high&&L[low]<=pivotkey) ++low;
    L[high]=L[low]; // 将比枢轴记录大的记录移到高端
    } //while
    L[low]=L[0]; // 枢轴记录到位
    return low;//返回枢轴位置
}
```

<table><tr><td>存储内容</td><td>-</td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 交换排序快速排序

```txt
void QSort(SqList &L, int low, int high)
{//调用前置初值 :low=1; high=L.length;
// 对顺序表 L 中的子表 L[low..high] 进行快速排序
if(low<high)
    { //长度大于1
    pivotloc=Partition(L, low, high);
    //将L[low..high]一分为二，pivotloc是枢轴位置
    QSort(L, low, pivotloc-1); //对左子表递归排序
    QSort(L, pivotloc+1, high); //对右子表递归排序
    }
}
```

```txt
int Partition(SqList &L, int low, int high)
{// 对顺序表 L 中的子表 L[low..high] 进行一趟排序，返回枢轴位置
    L[0]=L[low]; // 用子表的第一个记录作为枢轴记录
    pivotkey=L[low]; // 枢轴记录关键字保存在pivotkey中
    while(low<high)//从表的两端交替地向中间查找
    {
    while(low<high&&L[high]>=pivotkey) --high;
    L[low]=L[high]; // 将比枢轴记录小的记录移到低端
    while(low<high&&L[low]<=pivotkey) ++low;
    L[high]=L[low]; // 将比枢轴记录大的记录移到高端
    } //while
    L[low]=L[0]; // 枢轴记录到位
    return low;//返回枢轴位置
}
```

主函数会递归的对枢纽的左右边继续进行快速排序每一趟排序完成，枢纽元素都会到达最终位置

<table><tr><td>存储内容</td><td>49</td><td>27</td><td>38</td><td>13</td><td>49</td><td>76</td><td>97</td><td>65</td><td>49</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 交换排序快速排序

![](images/p26_6409eba0ef481cb9f2e88cf9c9968b5cb3763b994570c297122186d621e42969.jpg)

主函数会递归的对枢纽的左右边继续进行快速排序每一趟排序完成，枢纽元素都会到达最终位置

## 交换排序快速排序

![](images/p26_b1a1c11d7bd89927e870ce740b9d0ebc949c699e16877267fc3eb4e8bc5f194a.jpg)

存储内容

主函数会递归的对枢纽的左右边继续进行快速排序每一趟排序完成，枢纽元素都会到达最终位置

```txt
交换排序快速排序
void QSort(SqList &L, int low, int high)
    { // 调用前置初值 : low=1; high=L.length;
    // 对顺序表 L 中的子表 L[low..high] 进行快速排序
    if(low<high)
    { // 长度大于1
    pivotloc=Partition(L, low, high);
    // 将L[low..high]一分为二，pivotloc是枢轴位置
    QSort(L, low, pivotloc-1); // 对左子表递归排序
    QSort(L, pivotloc+1, high); // 对右子表递归排序
    }
}

int Partition(SqList &L, int low, int high)
    { // 对顺序表 L 中的子表 L[low..high] 进行一趟排序，返回枢轴位置
    L[0]=L[low]; // 用子表的第一个记录作为枢轴记录
    pivotkey=L[low]; // 枢轴记录关键字保存在pivotkey中
    while(low<high)//从表的两端交替地向中间查找
    {
    while(low<high&&L[high]>=pivotkey) --high;
    L[low]=L[high]; // 将比枢轴记录小的记录移到低端
    while(low<high&&L[low]<=pivotkey) ++low;
    L[high]=L[low]; // 将比枢轴记录大的记录移到高端
    } //while
    L[low]=L[0]; // 枢轴记录到位
    return low;//返回枢轴位置
}

平均情况下空间复杂度O(log₂n)
最好情况下空间复杂度为O(log₂n)
最坏情况下n-1次递归，空间复杂度O(n)
不稳定性!
13 27 38 49 49 65 76 97
```

## 交换排序快速排序

```javascript
void QSort(SqList &L, int low, int high)
{//调用前置初值 : low=1; high=L.length;
// 对顺序表 L 中的子表 L[low..high] 进行快速排序
if(low<high)
    { //长度大于1
    pivotloc=Partition(L, low, high);
    //将L[low..high]一分为二，pivotloc是枢轴位置
    QSort(L, low, pivotloc-1); //对左子表递归排序
    QSort(L, pivotloc+1, high); //对右子表递归排序
    }
}
```

```txt
int Partition(SqList &L, int low, int high)
{// 对顺序表 L 中的子表 L[low..high] 进行一趟排序，返回枢轴位置
    L[0]=L[low]; //用子表的第一个记录作为枢轴记录
    pivotkey=L[low]; //枢轴记录关键字保存在pivotkey中
    while(low<high)//从表的两端交替地向中间查找
{
    while(low<high&&L[high]>=pivotkey) --high;
    L[low]=L[high]; // 将比枢轴记录小的记录移到低端
    while(low<high&&L[low]<=pivotkey) ++low;
    L[high]=L[low]; // 将比枢轴记录大的记录移到高端
} //while
    L[low]=L[0]; //枢轴记录到位
    return low;//返回枢轴位置
}
```

每次选择枢轴元素时，理想状态下是做到最平衡的划分，即左右两个子问题大小都 $\leq \frac{n}{2}$ ，此时时间复杂度为 $O(n\log_2 n)$ 平均情况下运行时间与最佳情况下运行时间接近最坏情况是元素已整体有序或基本逆序时，时间复杂度为 $O(n^2)$

---

<!-- 分块 27: p732-788 -->

## bok25 基礎 班、考研数据結構

## 选择排序 简单选择排序

## 选择排序简单选择排序

基本思想

每一趟排序在无序序列中找到最小的元素与无序序列的第一个元素交换直到整体有序

## 选择排序简单选择排序

基本思想

每一趟排序在无序序列中找到最小的元素与无序序列的第一个元素交换直到整体有序

```javascript
void SelectSort(SqList &L)
{//对顺序表L进行简单选择排序
for(i=1;i<L.length;++i)
{//在L[i..L.length] 中选择关键字最小的记录
k=i;
for(j=i+1;j<=L.length;++j){
    if(L[j]<L[k]) k=j;} //k指向此趟排序中关键字最小的记录
    if(k!=i){
    t=L[i];
    L[i]=L[k];
    L[k]=t;} //交换r[i]与r[k]
} //for
}
```

<table><tr><td>49</td><td>38</td><td>65</td><td>97</td><td>49</td><td>13</td><td>27</td><td>76</td></tr></table>

## 选择排序简单选择排序

基本思想

每一趟排序在无序序列中找到最小的元素与无序序列的第一个元素交换直到整体有序

```javascript
void SelectSort(SqList &L)
{//对顺序表L进行简单选择排序
for(i=1;i<L.length;++i)
{//在L[i..L.length] 中选择关键字最小的记录
k=i;
for(j=i+1;j<=L.length;++j){
    if(L[j]<L[k]) k=j;} //k指向此趟排序中关键字最小的记录
    if(k!=i){
    t=L[i];
    L[i]=L[k];
    L[k]=t;} //交换r[i]与r[k]
} //for
}
```

空间复杂度: O(1)时间复杂度不论好坏情况始终是O(n²)不稳定!

## 选择排序 堆排序

## 选择排序堆排序

大根堆: $L (i) > = L (2 i)$ 且 $L (i) > = L (2 i + 1)$

小根堆: $L (i) < = L (2 i)$ 且 $L (i) < = L (2 i + 1)$

可以将大根堆视为一棵每个根节点均大于等于其孩子节点的完全二叉树可以将小根堆视为一棵每个根节点均小于等于其孩子节点的完全二叉树

## 选择排序堆排序

可以将大根堆视为一棵每个根节点均大于等于其孩子节点的完全二叉树

可以将小根堆视为一棵每个根节点均小于等于其孩子节点的完全二叉树

![](images/p27_98d31582ea9e8a0c8403355cc2abc5a497c463538d23da91881bcec1ac9918e1.jpg)

<table><tr><td>96</td><td>83</td><td>27</td><td>38</td><td>11</td><td>09</td></tr></table>

大根堆

![](images/p27_b04d3ad089cc728e2dd8c4bd6f7f1dbe2b02eaa19565bb93aa52c6c01de06a31.jpg)

<table><tr><td>09</td><td>11</td><td>27</td><td>38</td><td>96</td><td>83</td></tr></table>

小根堆

## 选择排序堆排序

可以将大根堆视为一棵每个根节点均大于等于其孩子节点的完全二叉树

可以将小根堆视为一棵每个根节点均小于等于其孩子节点的完全二叉树

堆排序：每次输出堆顶元素，然后将堆底元素送入堆顶调整堆来继续保持大根堆性质，再输出堆顶元素，直到整体有序

## 选择排序堆排序

堆排序：每次输出堆顶元素，然后将堆底元素送入堆顶，调整堆来继续保持大根堆性质，再输出堆顶元素，直到整体有序

分为两个步骤：1. 建堆

2. 交换堆顶和堆底元素

## 选择排序堆排序

堆排序：每次输出堆顶元素，然后将堆底元素送入堆顶，调整堆来继续保持大根堆性质，再输出堆顶元素，直到整体有序

分为两个步骤: 1. 建堆

2. 交换堆顶和堆底元素

![](images/p27_1e406703c7a40d4d2e3528ffb0559d6bdb8d6aa4c5adf5975833c55ac9c14c85.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

无序序列

<table><tr><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49</td></tr></table>

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_07d56f5d49fc78ed749352ea36bb8d0253b5a383f64435574d1761ece672c434.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

建堆完成！开始交换元素！

无序序列

数组下标

<table><tr><td>-</td><td>97</td><td>76</td><td>65</td><td>49</td><td>49</td><td>13</td><td>27</td><td>38</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_dca587d5811efceafdc9f96f23a9845402383939cbe5dab8a177e7f2319896ce.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2. 逐个从后往前让所有子树满足大根堆定义

交换元素步骤：

1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

无序序列

数组下标

<table><tr><td>-</td><td>97</td><td>76</td><td>65</td><td>49</td><td>49</td><td>13</td><td>27</td><td>38</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_7a627f0606ef7d9b220029cdd63cde5c9368c81df441e021e6b3a77a96e70d3d.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2. 逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

无序序列

数组下标

<table><tr><td>-</td><td>38</td><td>76</td><td>65</td><td>49</td><td>49</td><td>13</td><td>27</td><td>97</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_114c58ad8c88bde8b9f1fbc9de887bf4676766c1fe18b0bd2bc4d92b2aa45f49.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

无序序列

数组下标

<table><tr><td>-</td><td>38</td><td>76</td><td>65</td><td>49</td><td>49</td><td>13</td><td>27</td><td>97</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

<table><tr><td>-</td><td>76</td><td>38</td><td>65</td><td>49</td><td>49</td><td>13</td><td>27</td><td>97</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_7ee5cef3f7df0517567954e11073aff999e1e5716b28b4c2946ca4fd4a0de9a9.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

无序序列

数组下标

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_1c34e8fba8b8df3849e5b0b988910989766b69ec93cb9a9d1156457cc11c451b.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

<table><tr><td>无序序列</td><td>-</td><td>76</td><td>38</td><td>65</td><td>49</td><td>49</td><td>13</td><td>27</td><td>97</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素  
\*0位置用于暂存根节点以完成交换操作，此处不更新

![](images/p27_0bbc1b1b0b2e2d268db65e47a4b9619748859be1cde23c6bceb7fe3ead768b4e.jpg)

```dart
void HeapAdjust(SqList &L, int s, int m)
{//假设L[s+1..m]已经是堆，将L[s..m]调整为以L[s]为根的大根堆
rc=L[s];
for(j=2*s; j<=m; j*=2) //沿key较大的孩子节点向下筛选
{
    if(j<m && L[j]<L[j+1]) ++j; //j为key较大的记录的下标
    if(rc>=L[j]) break; //rc应插入在位置s上
    L[s]=L[j];
    s=j;
}//for
L[s]=rc; //插入
}
```

<table><tr><td>无序序列</td><td>-</td><td>76</td><td>38</td><td>65</td><td>49</td><td>49</td><td>13</td><td>27</td><td>97</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_e74235b45f63245d684affcc375a0ed42472eaa0e38461e6406c3de641edac47.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

<table><tr><td>无序序列</td><td>-</td><td>76</td><td>38</td><td>65</td><td>49</td><td>49</td><td>13</td><td>27</td><td>97</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素  
\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_49d2588218b97c44926ae77e8c6b99c2c3c5dd0a66078b84cc350df39a58b8d6.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

调整完毕，继续交换堆顶堆底元素

无序序列

数组下标

<table><tr><td>-</td><td>76</td><td>49</td><td>65</td><td>38</td><td>49</td><td>13</td><td>27</td><td>97</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_55bd793421de1c4721cba6480feb588f74874716a47633ec4c0c0d8d1ebcf81a.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2. 逐个从后往前让所有子树满足大根堆定义

交换元素步骤:

1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

调整完毕，继续交换堆顶堆底元素

无序序列

数组下标

<table><tr><td>-</td><td>76</td><td>49</td><td>65</td><td>38</td><td>49</td><td>13</td><td>27</td><td>97</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_f926fa6dd12b8a9a53e08da01403d7f7ee872d3ba404b4305fdc80625afbe8a2.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2. 逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

无序序列

数组下标

<table><tr><td>-</td><td>27</td><td>49</td><td>65</td><td>38</td><td>49</td><td>13</td><td>76</td><td>97</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_3b3a7f3dc59110ad557c8700b4c3ad68d82961c95f9c0dbfa3869ba65db548af.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

<table><tr><td>无序序列</td><td>-</td><td>27</td><td>49</td><td>65</td><td>38</td><td>49</td><td>13</td><td>76</td><td>97</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素  
\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_75895f2610713f471b8ab413b8626efcb502b3697a363b3b5aa3fb53b9687493.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

无序序列

数组下标

<table><tr><td>-</td><td>27</td><td>49</td><td>65</td><td>38</td><td>49</td><td>13</td><td>76</td><td>97</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_151c061ee4bdbfcbaf668d32163f200bd84f1fe90b6004a936c72ecd3c59b40a.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

无序序列

数组下标

<table><tr><td>-</td><td>65</td><td>49</td><td>27</td><td>38</td><td>49</td><td>13</td><td>76</td><td>97</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_d7725d4ec3d4819b291893f5687e8de5055c2d67fd095af308529c8648321441.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

调整完毕，继续交换堆顶堆底元素

无序序列

数组下标

<table><tr><td>-</td><td>65</td><td>49</td><td>27</td><td>38</td><td>49</td><td>13</td><td>76</td><td>97</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_370208d2bcc33922693eb25e1db8649827c65a2e529d6fa36461b2bf25822489.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2. 逐个从后往前让所有子树满足大根堆定义

交换元素步骤:

1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

调整完毕，继续交换堆顶堆底元素

无序序列

数组下标

<table><tr><td>-</td><td>65</td><td>49</td><td>27</td><td>38</td><td>49</td><td>13</td><td>76</td><td>97</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素  
\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_e92735d19fe30b2512d995ef6a2696cdc8786c233d769d6e1124a890e7c18516.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2. 逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

调整完毕，继续交换堆顶堆底元素

无序序列

数组下标

<table><tr><td>-</td><td>13</td><td>49</td><td>27</td><td>38</td><td>49</td><td>65</td><td>76</td><td>97</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素  
\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_b20109492c976614bf14f9546d9106e7253698976843e1e807fb154f8e1bb5f0.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

调整完毕，继续交换堆顶堆底元素

无序序列

数组下标

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_ac700762cc3b6c359dd6f2a9033afb507836d28e83f1c037a5a036a0dee1cbff.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

<table><tr><td>无序序列</td><td>-</td><td>13</td><td>49</td><td>27</td><td>38</td><td>49</td><td>65</td><td>76</td><td>97</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_a1eaf6ac715d49bc38e3d4c90fa7d6968bc1eb624e6c874166073bf07858e96d.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2. 逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

<table><tr><td>无序序列</td><td>-</td><td>49</td><td>13</td><td>27</td><td>38</td><td>49</td><td>65</td><td>76</td><td>97</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_87673e68be95d7d36815c41c1ebef67f696d49cd0a20e3bb819ae59fb4c8f7fd.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

<table><tr><td>无序序列</td><td>-</td><td>49</td><td>13</td><td>27</td><td>38</td><td>49</td><td>65</td><td>76</td><td>97</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_e31a6190eb2772acd7de11181337fbc2cf628c40a39adc6b66386a6085bf8fed.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

<table><tr><td>无序序列</td><td>-</td><td>49</td><td>13</td><td>27</td><td>38</td><td>49</td><td>65</td><td>76</td><td>97</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_3075f2fd07bd0b9924d7d24cf97244193cdb43cb1ab8194a93797589b7263627.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

<table><tr><td>无序序列</td><td>-</td><td>49</td><td>49</td><td>27</td><td>38</td><td>13</td><td>65</td><td>76</td><td>97</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_6ed5741eb8f7d3d5e1913090c541d303db77fd1e420f05bea505e4311ec79c2e.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2. 逐个从后往前让所有子树满足大根堆定义

交换元素步骤:

1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

调整完毕，继续交换堆顶堆底元素

无序序列

数组下标

<table><tr><td>-</td><td>49</td><td>49</td><td>27</td><td>38</td><td>13</td><td>65</td><td>76</td><td>97</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_c500393fffc70778f958dea9611b7669badea9fd1474bb6b9df5430e162b30cb.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

调整完毕，继续交换堆顶堆底元素

无序序列

数组下标

<table><tr><td>-</td><td>13</td><td>49</td><td>27</td><td>38</td><td>49</td><td>65</td><td>76</td><td>97</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_8c0c3822e12d2877edee20de383c26aa435cc46a17fd59a48b9e7592007682ae.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

无序序列

数组下标

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

<table><tr><td>无序序列</td><td>-</td><td>13</td><td>49</td><td>27</td><td>38</td><td>49</td><td>65</td><td>76</td><td>97</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_036fb62709c5e3b56026d3166296993b4ef59b7873b7cf8ac4cc09b4a7806ece.jpg)  
待排序元素 已有序元素

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

\*0位置用于暂存根节点以完成交换操作，此处不更新

<table><tr><td>无序序列</td><td>-</td><td>49</td><td>13</td><td>27</td><td>38</td><td>49</td><td>65</td><td>76</td><td>97</td></tr><tr><td>数组下标</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr></table>

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_16d88f605df0678fb28bef4a3d8835d204e24e478e57b00c64be7fd973597258.jpg)  
待排序元素 已有序元素

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_6e0111116fb648c035dbc2f852214421d8b24c850b1cdd9d91d79c7c0043883b.jpg)  
待排序元素 已有序元素

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

无序序列

数组下标

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_90290c680828ad2801c07f853d9c2fcc12c710fdbef0f57f2008792201dc2dfd.jpg)  
待排序元素 已有序元素

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

无序序列

数组下标

![](images/p27_2f9a6f6ffe2c53592fdfc8f79874b13b11bc5183208a1d8e8359f232bd19c0d3.jpg)  
待排序元素 已有序元素

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_057abcc89acf29cdd780adda757d08c372b0e48942d7c534975598bdf35dbd84.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2. 逐个从后往前让所有子树满足大根堆定义

交换元素步骤:

1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

调整完毕，继续交换堆顶堆底元素

无序序列

数组下标

\*0位置用于暂存根节点以完成交换操作，此处不更新

![](images/p27_e6d78d155543ebd668a6994871cee01089caf23838a09f086e855637f3fe5c57.jpg)  
待排序元素 已有序元素  
\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_7bc5a1877cc9e33f9707a62fc33916bb152d0ebcb05881e26c3658590d4468c5.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2. 逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

调整完毕，继续交换堆顶堆底元素

无序序列

数组下标

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_a63750ae5ee0dcb711d0ab2f72c7a4aa0e9e0e2df7ffa74895587eef65b6576c.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

无序序列

数组下标

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_fc64ead79277fda984d0acfe35e2664807df15e67130bc94e1903af356f8c74c.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

无序序列

数组下标

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_88515b23c02b8f116f97e567fe0ffa6d12b41bf734743a81e58510964c850620.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

调整完毕，继续交换堆顶堆底元素

无序序列

![](images/p27_6c39c1625ca351e814bc1235965c669a10bc18fef3f791d9640803797fd25591.jpg)

数组下标

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_6ac5af7c9cee653d47b1026958251b07a062424b7bbcad5580727fb35341054f.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2. 逐个从后往前让所有子树满足大根堆定义

交换元素步骤:

1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

调整完毕，继续交换堆顶堆底元素

无序序列

![](images/p27_3a62ef0c95e66adf70bfcbcaf3caa78f3978d276c2f3f55f8952d82ff85a7cd7.jpg)

数组下标

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_2114eb1115445fa9d5f086d6d7c4f0c7f1208f9ab288fa81801dd9bbf7e891d0.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2. 逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

无序序列

数组下标

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_4c8b3262c595582f88492af2dc42a4fb67d5410e630b9f12f49b07207f6100d6.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

调整完毕，继续交换堆顶堆底元素

无序序列

数组下标

![](images/p27_d07fc9d40afe92010c59707df56d27aab0d81111db7d5cf51c1b12c0f1bfcd6d.jpg)  
待排序元素 已有序元素

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_ef09b9d6b3f8db08acbdc5f077abcb7f9179a0a813542a48be86ba8c290be4d6.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

待排序元素 已有序元素

交换元素步骤:

2.逐个从后往前让所有子树满足大根堆定义

无序序列

2. 找到堆底元素

1. 找到堆顶元素

数组下标

3.交换

4. 把剩余的i-1个元素调整成堆

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换

![](images/p27_9ca2e7e3d78b97704327191d4a5a8a0052394cf60b7344408556bdd32da9ba31.jpg)

2. 逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

无序序列

数组下标

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_d5f7256d98c5ebaff2c9c74214544432dbfeaafc9f543004b0052166e256fdd8.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

待排序元素 已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

## 选择排序堆排序

分为两个步骤: 1. 建堆

## 2.交换堆顶和堆底元素

![](images/p27_8ca2a2206980591b93eaad885dc0cb1901ef2bb8db158ca6f2da2dfa98581442.jpg)

大根堆建堆步骤：1.从最后一个分支节点所在子树开始根节点与较大孩子互换2.逐个从后往前让所有子树满足大根堆定义

交换元素步骤：1. 找到堆顶元素

2. 找到堆底元素

3.交换

4. 把剩余的i-1个元素调整成堆

无序序列

数组下标

已有序元素

\*0位置用于暂存根节点以完成交换操作，此处不更新

```javascript
选择排序堆排序
void CreatHeap(SqList &L)
{// 把无序序列 L[1..n] 建成大根堆
n=L.length;
for(i=n/2;i>0; --i)//反复调用HeapAdjust
HeapAdjust(L,i,n);
}
```

从下标s开始对之后元素进行堆排序代码（堆调整代码）

```dart
void HeapAdjust(SqList &L, int s, int m)
{//假设L[s+1..m]已经是堆，将L[s..m]调整为以L[s]为根的大根堆
rc=L[s];
for(j=2*s; j<=m; j*=2) //沿key较大的孩子节点向下筛选
{
    if(j<m && L[j]<L[j+1]) ++j; //j为key较大的记录的下标
    if(rc>=L[j]) break; //rc应插入在位置s上
    L[s]=L[j];
    s=j;
}//for
L[s]=rc; //插入
}
```

## 对顺序表L进行堆排序代码

```txt
void HeapSort(SqList &L)
{// 对顺序表 L 进行堆排序
    CreatHeap(L); // 把无序序列 L[1..L.length] 建成大根堆
    for (i = L.length; i > 1; --i)
    {
    x = L[1]; // 将堆顶记录和当前未经排序子序列 L[1..i] 中最后一个记录互换
    L[1] = L[i];
    L[i] = x;
    HeapAdjust(L, 1, i - 1); // 将 L[1..i - 1] 重新调整为大根堆
    } // for
}
```

```javascript
选择排序堆排序
void CreatHeap(SqList &L)
{// 把无序序列 L[1..n] 建成大根堆
n=L.length;
for(i=n/2;i>0; --i)//反复调用HeapAdjust
HeapAdjust(L,i,n);
}
```

从下标s开始对之后元素进行堆排序代码（堆调整代码）

```dart
void HeapAdjust(SqList &L, int s, int m)
{//假设L[s+1..m]已经是堆，将L[s..m]调整为以L[s]为根的大根堆
rc=L[s];
for(j=2*s; j<=m; j*=2) //沿key较大的孩子节点向下筛选
{
    if(j<m && L[j]<L[j+1]) ++j; //j为key较大的记录的下标
    if(rc>=L[j]) break; //rc应插入在位置s上
    L[s]=L[j];
    s=j;
}//for
L[s]=rc; //插入
}
```

## 1. 初始化n为表长

2. 从最后一棵树开始，不断向前遍历，并且调用堆调整的代码

## 1. 暂存根节点

2. 不断将更大的孩子节点与根交换，交换完成后，顺着被交换的孩子继续向下调整

(通过下标\*2的操作定位到左孩子)

## 选择排序堆排序

1. 对无序序列先建堆

2. 建堆完成后，不断将堆顶记录与堆底记录进行互换，然后重新调整为堆

## 对顺序表L进行堆排序代码

```txt
void HeapSort(SqList &L)
{// 对顺序表 L 进行堆排序
```

```javascript
CreatHeap(L); // 把无序序列L[1..L.length]建成大根堆
for(i=L.length;i>1;--i)
{
    x=L[1]; // 将堆顶记录和当前未经排序子序列 L[1..i] 中最后一个记录互换
    L[1]=L[i];
    L[i]=x;
    HeapAdjust(L,1,i-1); // 将 L[1..i-1] 重新调整为大根堆
} // for
```

## 选择排序堆排序

建堆代码

```javascript
void CreatHeap(SqList &L)
{// 把无序序列 L[1..n] 建成大根堆
    n=L.length;
    for(i=n/2;i>0; --i)//反复调用HeapAdjust
    HeapAdjust(L,i,n);
}
```

不稳定！

## 从下标s开始对之后元素进行堆排序代码（堆调整代码）

```txt
void HeapAdjust(SqList &L, int s, int m)
{//假设L[s+1..m]已经是堆，将L[s..m]调整为以L[s]为根的大根堆
rc=L[s];
for(j=2*s;j<=m;j*=2) //沿key较大的孩子节点向下筛选
{
    if(j<m && L[j]<L[j+1]) ++j; //j为key较大的记录的下标
    if(rc>=L[j]) break; //rc应插入在位置s上
    L[s]=L[j];
    s=j;
}//for
L[s]=rc; //插入
}
```

## 对顺序表L进行堆排序代码

```txt
void HeapSort(SqList &L)
{// 对顺序表 L 进行堆排序
    CreatHeap(L); // 把无序序列 L[1..L.length] 建成大根堆
    for (i = L.length; i > 1; --i)
    {
    x = L[1]; // 将堆顶记录和当前未经排序子序列 L[1..i] 中最后一个记录互换
    L[1] = L[i];
    L[i] = x;
    HeapAdjust(L, 1, i - 1); // 将 L[1..i - 1] 重新调整为大根堆
    } // for
}
```

---

<!-- 分块 28: p789-822 -->

## bok25 基礎 班、考研数据結構

## 归并排序

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程  
将两个有序表合并成一个有序表的过程称为2路归并

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

## (二路归并排序) 基本思想

假设初始序列含有 $n$ 个记录, 则可将其看成 $n$ 个有序的子序列, 每个子序列的长度为 1 , 然后两两归并,得到 $[n / 2]$ 个长度为 2 或 1 的有序子序列;

再两两归并，如此重复，直至得到一个长度为 $n$ 的有序序列为止

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

<table><tr><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td></tr></table>

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

<table><tr><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td></tr></table>

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

![](images/p28_3e77d75fd1b267393153844c3bb5625e5155e39b628af8532e9268ba9bb21560.jpg)

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

<table><tr><td>38</td><td>49</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td></tr></table>

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

![](images/p28_8b8010bc4d22361b635e9037ad2cede736ad00da940ed97827795dcd47b7822e.jpg)

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

<table><tr><td>38</td><td>49</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td></tr></table>

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

<table><tr><td>38</td><td>49</td><td>65</td><td>97</td><td>13</td><td>76</td><td>27</td></tr></table>

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

<table><tr><td>38</td><td>49</td><td>65</td><td>97</td><td>13</td><td>76</td><td>27</td></tr></table>

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

<table><tr><td>38</td><td>49</td><td>65</td><td>97</td><td>13</td><td>76</td><td>27</td></tr></table>

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

<table><tr><td>38</td><td>49</td><td>65</td><td>97</td><td>13</td><td>76</td><td>27</td></tr></table>

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

![](images/p28_894b33ba6fa1da1df6f877d49ce56ece7cbf5109a618290c0ccca548713f7465.jpg)

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

![](images/p28_58a067214aff7cbcf4ee448c539433d6fa971abad8a9e487d48bd8c3dee4a107.jpg)

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

<table><tr><td>38</td><td>49</td><td>65</td><td>97</td></tr></table>

<table><tr><td>13</td><td>27</td><td>76</td></tr></table>

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

![](images/p28_f380731031027c42443401207b92f5ab544673a2808a4377f192bcd7605bad99.jpg)

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

![](images/p28_2d3ecb79f59c4d6ee73d2c8cd3d8275238bc77cddd5dbb22b327da657c63c21a.jpg)  
经过三趟归并，排序完成

## 归并排序

## 归并排序：将两个或两个以上的有序表合并成一个有序表的过程

```txt
void MergeSort(SqList &L) { // 对顺序表 L 进行归并排序
MSort(L,L,1,L.length); } 对L进行归并排序，排序结果放回L中，low=1，high=L.length

void MSort(RedType R[], RedType T[], int low, int high)
{//R[low..high] 归并排序后放入 T[low..high] 中
if(low==high) T[low]=R[low];
else
{
mid=(low+high)/2;    // 将当前序列一分为二，求出分裂点 mid
MSort(R,S,low,mid);  // 对子序列 R[low..mid] 递归进行归并排序
//结果放入 S[low..mid]
MSort(R,S,mid+1,high); //对子序列 R[mid+1..high] 递归进行归并排序，
//结果放入 S[mid+1.. high]
Merge(S,T,low,mid,high); // 将 S[low..mid] 和 S[mid+1..high] 归并到 T[low..high]
}

void Merge(RedType R[], RedType T[], int low, int mid, int high)
{// 将有序表 R[low..mid] 和 R[mid+1..high] 归并为有序表 T[low..high]
i=low; j=mid+1; k=low;
while(i<=mid&&j<=high) //将R中的记录由小到大地并入T中
{
if(R[i]<=R[j]) T[k++] = R[i++];
else T[k++] = R[j++];
}//while
while(i<=mid) T[k++] = R[i++]; //将剩余的R[i..mid]复制到T中
while(j<=high) T[k++] = R[j++]; //将剩余的R[j..high]复制到T中
}
```

## 归并排序

归并排序：将两个或两个以上的有序表合并成一个有序表的过程

```txt
void MergeSort(SqList &L) { // 对顺序表 L 进行归并排序
MSort(L,L,1,L.length); }

void MSort(RedType R[],RedType T[],int low,int high)
{//R[low..high] 归并排序后放入 T[low..high] 中
if(low==high) T[low]=R[low];
else
{
    mid=(low+high)/2;    // 将当前序列一分为二，求出分裂点 mid
    MSort(R,S,low,mid);    // 对子序列 R[low..mid] 递归进行归并排序
    //结果放入 S[low..mid]
    MSort(R,S,mid+1,high); //对子序列 R[mid+1..high] 递归进行归并排序，
    //结果放入 S[mid+1.. high]
    Merge(S,T,low,mid,high); // 将 S[low..mid] 和 S[mid+1..high] 归并到 T[low..high]
}

void Merge(RedType R[],RedType T[],int low,int mid,int high)
{// 将有序表 R[low..mid] 和 R[mid+1..high] 归并为有序表 T[low..high]
    i=low;j=mid+1;k=low;
    while(i<=mid&&j<=high) //将R中的记录由小到大地并入T中
    {
    if(R[i]<=R[j]) T[k++] = R[i++];
    else T[k++] = R[j++];
    }//while
    while(i<=mid) T[k++] = R[i++]; //将剩余的R[i..mid]复制到T中
    while(j<=high) T[k++] = R[j++]; //将剩余的R[j..high]复制到T中
}
```

时间复杂度O(nlog $_2$ n)  
空间复杂度O(n)

稳定！

## 基数排序

## 基数排序

## 基本思想

不比较关键字的大小，根据关键字中各位的值，对排序记录进行若干趟“分配”和“收集”实现排序的

## 基数排序

## 基本思想

不比较关键字的大小，根据关键字中各位的值，对排序记录进行若干趟“分配”和“收集”实现排序的

## 链式基数排序

假设关键字均为[0,999]之间的关键字，先按照个位数排序，再按照十位数排序，最后按百位数排序

基数排序 不比较关键字的大小，根据关键字中各位的值，对排序记录进行若干趟“分配”和“收集”实现排序的假设关键字均为[0,999]之间的关键字，先按照个位数排序，再按照十位数排序，最后按百位数排序

进行第一趟“分配”

将数据按照个位数分配到10个队列

278

109

063

930

589

184

505

269

008

083

↑
f[0]

↑
f[8] f[1]

f[3]

f[2]

f[4]

f[5]

f[6]

f[7] ↑
f[9]

基数排序 不比较关键字的大小，根据关键字中各位的值，对排序记录进行若干趟“分配”和“收集”实现排序的假设关键字均为[0,999]之间的关键字，先按照个位数排序，再按照十位数排序，最后按百位数排序

进行第一趟“分配”

将数据按照个位数分配到10个队列

再按照队列顺序依次收集

930

083

063

184

505

008

278

269

589

109

f[0]

↑
f[1] ↑
f[2]

↑
f[3] ↑
f[4]

↑
f[5] ↑
f[7]

↑
f[6] f[8]

f[9]

基数排序 不比较关键字的大小，根据关键字中各位的值，对排序记录进行若干趟“分配”和“收集”实现排序的假设关键字均为[0,999]之间的关键字，先按照个位数排序，再按照十位数排序，最后按百位数排序

进行第一趟“分配”

将数据按照个位数分配到10个队列

再按照队列顺序依次收集

930

063

083

184

505

278

008

109

589

269

↑
f[8] ↑
f[9]

↑
f[7] ↑
f[6]

↑
f[5] ↑
f[1]

↑
f[0] ↑
f[2]

↑
f[3] ↑
f[4]

基数排序 不比较关键字的大小，根据关键字中各位的值，对排序记录进行若干趟“分配”和“收集”实现排序的假设关键字均为[0,999]之间的关键字，先按照个位数排序，再按照十位数排序，最后按百位数排序进行第一趟“分配”

将数据按照个位数分配到10个队列

再按照队列顺序依次收集

再将数据按照十位数分配到10个队列

930

063

083

184

505

278

008

109

589

269

↑
f[8] ↑
f[9]

↑
f[7] ↑
f[6]

↑
f[1] ↑
f[0]

↑
f[2] ↑
f[3]

↑
f[4] ↑
f[5]

<table><tr><td rowspan="6">基数排序</td><td colspan="8">不比较关键字的大小,根据关键字中各位的值,对排序记录进行若干趟“分配”和“收集”实现排序的假设关键字均为[0,999]之间的关键字,先按照个位数排序,再按照十位数排序,最后按百位数排序进行第一趟“分配”将数据按照个位数分配到10个队列再按照队列顺序依次收集再将数据按照十位数分配到10个队列再按照队列顺序依次收集</td></tr><tr><td>109</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>008</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>505</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>f[0]</td><td>f[1]</td><td>f[2]</td><td>f[3]</td><td>f[4]</td><td>f[5]</td><td>f[6]</td><td>f[7]</td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

基数排序 不比较关键字的大小，根据关键字中各位的值，对排序记录进行若干趟“分配”和“收集”实现排序的假设关键字均为[0,999]之间的关键字，先按照个位数排序，再按照十位数排序，最后按百位数排序进行第一趟“分配”

将数据按照个位数分配到10个队列

再按照队列顺序依次收集

再将数据按照十位数分配到10个队列

再按照队列顺序依次收集

再将数据按照百位数分配到10个队列

505

008

109

930

063

269

278

184

589

↑
f[8] ↑
f[9]

↑
f[7] ↑
f[6]

↑
f[5] ↑
f[4]

↑
f[3] ↑
f[2]

↑
f[1] ↑
f[0]

基数排序 不比较关键字的大小，根据关键字中各位的值，对排序记录进行若干趟“分配”和“收集”实现排序的假设关键字均为[0,999]之间的关键字，先按照个位数排序，再按照十位数排序，最后按百位数排序进行第一趟“分配”

将数据按照个位数分配到10个队列

再按照队列顺序依次收集

再将数据按照十位数分配到10个队列

再按照队列顺序依次收集

再将数据按照百位数分配到10个队列

再按照队列顺序依次收集

083

063

184

278

589

008

109

269

505

基数排序 不比较关键字的大小，根据关键字中各位的值，对排序记录进行若干趟“分配”和“收集”实现排序的假设关键字均为[0,999]之间的关键字，先按照个位数排序，再按照十位数排序，最后按百位数排序进行第一趟“分配”

将数据按照个位数分配到10个队列

再按照队列顺序依次收集

再将数据按照十位数分配到10个队列

再按照队列顺序依次收集

再将数据按照百位数分配到10个队列

再按照队列顺序依次收集

008

063

083

109

184

269

278

505

589

930

排序完成!

↑
f[8] ↑
f[7]

↑
f[6] ↑
f[0]

↑
f[1] ↑
f[9]

↑
f[2] ↑
f[4]

↑
f[3] ↑
f[5]

## 基数排序

```javascript
void Distribute(SLCell &r, int i, ArrType &f, ArrType &e)
{//静态链表L的r域中记录已按(keys[0], ..., keys[i-1])有序
//本算法按第i个关键字keys[i]建立RADIX个子表，使同一子表中记录的 keys[i] 相同
//f[0..RADIX-1] 和 e[0..RADIX-1] 分别指向各子表中第一个和最后一个记录
for(j=0; j<RADIX; ++j) f[j]=0; //各子表初始化为空表
for(p=r[0].next;p;p=r[p].next)
{
    j=ord(r[p].keys[i]); //ord 将记录中第 i 个关键字映射到 [0..RADIX-1]
    if(!f[j]) f[j]=p;
    else r[e[j]].next=p;
    e[j]=p;    // 将 p 所指的节点插入第 j 个子表中
} //for
}
```

```javascript
void Collect(SLCell &r, int i, ArrType f, ArrType e)
{// 本算法按 keys[i] 自小至大地将 f[0..RADIX-1] 所指各子表依次链接成一个链表
//e[0..RADIX-1] 为各子表的尾指针
    for(j=0;!f[j]; j=succ(j)); //找第一个非空子表，succ()为求后继函数
    r[0].next=f[j]; t=e[j]; //r[0].next指向第一个非空子表中第一个节点
    while(j<RADIX)
    {
    for(j=succ(j);j<RADIX-1&&!f[j];j=succ(j)); //找下一个非空子表
    if(f[j]) {r[t].next=f[j]; t=e[j];} //链接两个非空子表
    } //while
    r[t].next=0; //t指向最后一个非空子表中的最后一个节点
}
```

## 分配代码

```javascript
void RadixSort(SLList &L) { // L 是采用静态链表表示的顺序表
// 对 L 进行基数排序，使得 L 成为按关键字自小到大的有序静态链表，L.r[0] 为头节点
for (i=0; i<L.recnum; ++i) L.r[i].next=i+1;
L.r[L.recnum].next = 0; // 将 L 改造为静态链表
for (i=0; i<L.keynum; ++i)
{ // 按最低位优先依次对各关键字进行分配和收集
    Distribute(L.r,i,f,e); // 第 i 趟分配
    Collect(L.r,i,f,e); // 第 i 趟收集
} // for
}
```

## 收集代码

## 基数排序代码

## 基数排序

```javascript
void Distribute(SLCell &r, int i, ArrType &f, ArrType &e)
{//静态链表L的r域中记录已按(keys[0], ..., keys[i-1])有序
//本算法按第i个关键字keys[i]建立RADIX个子表，使同一子表中记录的 keys[i] 相同
//f[0..RADIX-1] 和 e[0..RADIX-1] 分别指向各子表中第一个和最后一个记录
for(j=0; j<RADIX; ++j) f[j]=0; //各子表初始化为空表
for(p=r[0].next; p; p=r[p].next)
{
    j=ord(r[p].keys[i]); //ord 将记录中第 i 个关键字映射到 [0..RADIX-1]
    if(!f[j]) f[j]=p;
    else r[e[j]].next=p;
    e[j]=p;    // 将 p 所指的节点插入第 j 个子表中
} //for
}
```

```javascript
void Collect(SLCell &r, int i, ArrType f, ArrType e)
{// 本算法按 keys[i] 自小至大地将 f[0..RADIX-1] 所指各子表依次链接成一个链表
//e[0..RADIX-1] 为各子表的尾指针
    for(j=0;!f[j]; j=succ(j)); //找第一个非空子表，succ()为求后继函数
    r[0].next=f[j]; t=e[j]; //r[0].next指向第一个非空子表中第一个节点
    while(j<RADIX)
    {
    for(j=succ(j);j<RADIX-1&&!f[j];j=succ(j)); //找下一个非空子表
    if(f[j]) {r[t].next=f[j]; t=e[j];} //链接两个非空子表
    } //while
    r[t].next=0; //t指向最后一个非空子表中的最后一个节点
}
```

时间复杂度：共需d趟分配、收集每趟分配需要遍历所有关键字，O(n)，每趟收集复杂度为O(r)总复杂度为O(d(n+r))

## 稳定！

```javascript
void RadixSort(SLList &L) { // L 是采用静态链表表示的顺序表
// 对 L 进行基数排序，使得 L 成为按关键字自小到大的有序静态链表，L.r[0] 为头节点
for (i=0; i<L.recnum; ++i) L.r[i].next=i+1;
L.r[L.recnum].next = 0; // 将 L 改造为静态链表
for (i=0; i<L.keynum; ++i)
{ // 按最低位优先依次对各关键字进行分配和收集
    Distribute(L.r,i,f,e); // 第 i 趟分配
    Collect(L.r,i,f,e); // 第 i 趟收集
} // for
```

---

<!-- 分块 29: p823-900 -->

## bok25 基礎 班、考研数据結構

## 排序小结

## 排序小结各种内部排序方法的比较

<table><tr><td rowspan="2">排序方法</td><td colspan="3">时间复杂度</td><td rowspan="2">空间复杂度</td><td rowspan="2">稳定性</td></tr><tr><td>最好情况</td><td>最坏情况</td><td>平均情况</td></tr><tr><td>直接插入排序</td><td>O(n)</td><td>O(n2)</td><td>O(n2)</td><td>O(1)</td><td>稳定</td></tr><tr><td>折半插入排序</td><td>O(nlog2n)</td><td>O(n2)</td><td>O(n2)</td><td>O(1)</td><td>稳定</td></tr><tr><td>希尔排序</td><td></td><td></td><td>O(n1.3)</td><td>O(1)</td><td>不稳定</td></tr><tr><td>冒泡排序</td><td>O(n)</td><td>O(n2)</td><td>O(n2)</td><td>O(1)</td><td>稳定</td></tr><tr><td>简单选择排序</td><td>O(n2)</td><td>O(n2)</td><td>O(n2)</td><td>O(1)</td><td>不稳定</td></tr><tr><td>快速排序</td><td>O(nlog2n)</td><td>O(n2)</td><td>O(nlog2n)</td><td>O(log2n)</td><td>不稳定</td></tr><tr><td>堆排序</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(1)</td><td>不稳定</td></tr><tr><td>归并排序</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(n)</td><td>稳定</td></tr><tr><td>基数排序</td><td>O(d(n+r))</td><td>O(d(n+r))</td><td>O(d(n+r))</td><td>O(r)</td><td>稳定</td></tr></table>

排序小结各种内部排序方法的比较

<table><tr><td rowspan="2">排序方法</td><td colspan="3">时间复杂度</td><td rowspan="2">空间复杂度</td><td rowspan="2">稳定性</td></tr><tr><td>最好情况</td><td>最坏情况</td><td>平均情况</td></tr><tr><td>直接插入排序</td><td>O(n)</td><td>O(n2)</td><td>O(n2)</td><td>O(1)</td><td>稳定</td></tr><tr><td>折半插入排序</td><td>O(nlog2n)</td><td>O(n2)</td><td>O(n2)</td><td>O(1)</td><td>稳定</td></tr><tr><td>希尔排序</td><td></td><td></td><td>O(n1.3)</td><td>O(1)</td><td>不稳定</td></tr><tr><td>冒泡排序</td><td>O(n)</td><td>O(n2)</td><td>O(n2)</td><td>O(1)</td><td>稳定</td></tr><tr><td>简单选择排序</td><td>O(n2)</td><td>O(n2)</td><td>O(n2)</td><td>O(1)</td><td>不稳定</td></tr><tr><td>快速排序</td><td>O(nlog2n)</td><td>O(n2)</td><td>O(nlog2n)</td><td>O(log2n)</td><td>不稳定</td></tr><tr><td>堆排序</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(1)</td><td>不稳定</td></tr><tr><td>归并排序</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(n)</td><td>稳定</td></tr><tr><td>基数排序</td><td>O(d(n+r))</td><td>O(d(n+r))</td><td>O(d(n+r))</td><td>O(r)</td><td>稳定</td></tr></table>

不稳定算法记忆：选艾希，堆攻速

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是

A. 排序的总趟数

B.元素的移动次数

C. 使用辅助空间的数量

D. 元素之间的比较次数

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

![](images/p29_14a18f5eea8636148dbe579457465e393dff9723e01fb60738c0d7910530f22c.jpg)

比较次数: 1

## 折半插入排序

<table><tr><td>7</td><td>5</td><td>3</td><td>1</td></tr></table>

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

![](images/p29_d99d1c00ed69d008cb65e679a3a1e3635026e8ad8d6737121b6f06cd86d9ca0d.jpg)

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

5 7

3 1

比较次数: 1

## 折半插入排序

<table><tr><td>7</td><td>5</td><td>3</td><td>1</td></tr></table>

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

![](images/p29_56490f6dbbe9a2cea4e4b2ca642cd84458931753c1e092af3560e5e10e4b0200.jpg)

比较次数: 1

## 折半插入排序

<table><tr><td>7</td><td>5</td><td>3</td><td>1</td></tr></table>

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

![](images/p29_b5ab143b495e6259187c2f2e4bbc8bd5ffb79741fde6ea9c89603109cf8d7a6c.jpg)

比较次数: 2

## 折半插入排序

<table><tr><td>7</td><td>5</td><td>3</td><td>1</td></tr></table>

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

![](images/p29_b83016c9cfc07b73b5aa2fdb99a8d0db77624682828cf55a7b0262c46124b2c7.jpg)

比较次数: 3

## 折半插入排序

<table><tr><td>7</td><td>5</td><td>3</td><td>1</td></tr></table>

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

![](images/p29_5bf37568929bd831fff54cec5ca5f050978435739e18f6e352c6cc34b54f3838.jpg)

比较次数: 3

## 折半插入排序

<table><tr><td>7</td><td>5</td><td>3</td><td>1</td></tr></table>

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

![](images/p29_26ebc4b45c52ba69bfb1683030f2d6db3e955c552cb9117f9bb078d21200e325.jpg)

比较次数: 3

## 折半插入排序

<table><tr><td>7</td><td>5</td><td>3</td><td>1</td></tr></table>

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

![](images/p29_cd9f50f52299c9d0013429893db456477d5939240e64748873272ff2ca37256f.jpg)

比较次数: 4

## 折半插入排序

<table><tr><td>7</td><td>5</td><td>3</td><td>1</td></tr></table>

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

![](images/p29_e2fb5ebbb73f9ce01bcce7814f2f60d703efa7503f477fccf055bcac05311e9e.jpg)

比较次数: 6

## 折半插入排序

<table><tr><td>7</td><td>5</td><td>3</td><td>1</td></tr></table>

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

<table><tr><td>1</td><td>3</td><td>5</td><td>7</td></tr></table>

比较次数: 6

## 折半插入排序

<table><tr><td>7</td><td>5</td><td>3</td><td>1</td></tr></table>

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

<table><tr><td>1</td><td>3</td><td>5</td><td>7</td></tr></table>

比较次数: 6

## 折半插入排序

![](images/p29_c057c4a6c96189c9cf6400c7ceb345deda997a9e07cdfcc922d84d536a40b115.jpg)

比较次数: ①

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

<table><tr><td>1</td><td>3</td><td>5</td><td>7</td></tr></table>

比较次数: 6

折半插入排序

![](images/p29_adcbbdd5653e8511a9281da29ee422d228172a908252f2eedd29ada6debd2b23.jpg)

比较次数: 1

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

<table><tr><td>1</td><td>3</td><td>5</td><td>7</td></tr></table>

比较次数: 6

折半插入排序

![](images/p29_1f08760dee71d9583c8b4857f7eb76c06571396f2e76b6b1d57a40c621b422de.jpg)

比较次数: 2

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

<table><tr><td>1</td><td>3</td><td>5</td><td>7</td></tr></table>

比较次数: 6

折半插入排序

![](images/p29_90c95ac3d2b1bc4bcde23a8c4e07f8dfb38b2e4657a96ad9a64970f47a40260c.jpg)

比较次数: 2

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

<table><tr><td>1</td><td>3</td><td>5</td><td>7</td></tr></table>

比较次数: 6

折半插入排序

<table><tr><td>3</td><td>5</td><td>7</td><td>1</td></tr></table>

比较次数: 3

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

<table><tr><td>1</td><td>3</td><td>5</td><td>7</td></tr></table>

比较次数: 6

折半插入排序

<table><tr><td>3</td><td>5</td><td>7</td><td>1</td></tr></table>

比较次数: 3

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是D.元素之间的比较次数

直接插入排序

<table><tr><td>1</td><td>3</td><td>5</td><td>7</td></tr></table>

比较次数: 6

## 折半插入排序

<table><tr><td>1</td><td>3</td><td>5</td><td>7</td></tr></table>

比较次数: 4

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2012】对同一待排序序列分别进行折半插入排序和直接插入排序，两者之间可能的不同之处是

<table><tr><td>1</td><td>3</td><td>5</td><td>7</td></tr></table>

直接插入排序 比较次数: 6
折半插入排序 比较次数: 4
D.元素之间的比较次数

<table><tr><td>1</td><td>3</td><td>5</td><td>7</td></tr></table>

A. 排序的总趟数 B. 元素的移动次数 C. 使用辅助空间的数量

## 小试刀

【2014】用希尔排序算法对一个数据序列进行排序时，若第一趟排序结果为9,1,4,13,7,8,20,23,15，则该趟排序采用的增量（间隔）可能是

A.2

B.3

C.4

D.5

## 小试刀

【2014】用希尔排序算法对一个数据序列进行排序时，若第一趟排序结果为，

尝试使用增量为2

![](images/p29_b2b2e66fa25a01d1fcce83f1eb44c10413b8f5eaa3f6942c7ad381b27fb52404.jpg)

则该趟排序采用的增量（间隔）可能是

发现9,4,7,20,15是无序的，不符合希尔排序一趟以后相隔d个元素有序

A.2

B.3

C.4

D.5

## 小试刀

【2014】用希尔排序算法对一个数据序列进行排序时，若第一趟排序结果为，

尝试使用增量为3

![](images/p29_29e4088fea83a94cec4ffe001546853179a55164629316f569720667c9793141.jpg)  
则该趟排序采用的增量（间隔）可能是

B.3

## 小试刀

【2014】用希尔排序算法对一个数据序列进行排序时，若第一趟排序结果为，

尝试使用增量为3

![](images/p29_1006dc6bf9ac36a9984f7d98746ac354b4fe729851f0c58d68746196ab7984f9.jpg)  
则该趟排序采用的增量（间隔）可能是

## 小试刀

【2014】用希尔排序算法对一个数据序列进行排序时，若第一趟排序结果为，

尝试使用增量为3

![](images/p29_636985bc1f37b47adbce8073d2894b026b65c9e29d302a2f0a14732a38a36c96.jpg)  
则该趟排序采用的增量（间隔）可能是  
发现增量为3则全部符合递增规律选择B选项

## 小试刀

【2014】下列选项中，不可能是快速排序第二趟排序结果的是

A.2,3,5,4,6,7,9 
B.2,7,5,6,4,3,9

C.3,2,5,4,7,6,9 D.4,2,3,5,7,6,9

## 小试刀

【2014】下列选项中，不可能是快速排序第二趟排序结果的是

快速排序的性质: 一趟排序后, 枢轴元素就已经到达他最终所处位置

->也就是枢轴元素左边的元素全部<枢轴

枢轴元素右边的元素全部>枢轴

A.2,3,5,4,6,7,9

B.2,7,5,6,4,3,9

C.3,2,5,4,7,6,9

D.4,2,3,5,7,6,9

## 小试刀

【2014】下列选项中, 不可能是快速排序第二趟排序结果的是快速排序的性质: 一趟排序后, 枢轴元素就已经到达他最终所处位置 ->也就是枢轴元素左边的元素全部 <枢轴枢轴元素右边的元素全部>枢轴

<table><tr><td>A.</td><td>2</td><td>3</td><td>5</td><td>4</td><td>6</td><td>7</td><td>9</td></tr></table>

B.2,7,5,6,4,3,9

C.3,2,5,4,7,6,9

D.4,2,3,5,7,6,9

## 小试刀

【2014】下列选项中，不可能是快速排序第二趟排序结果的是

快速排序的性质: 一趟排序后, 枢轴元素就已经到达他最终所处位置 ->也就是枢轴元素左边的元素全部 <枢轴
枢轴元素右边的元素全部>枢轴

<table><tr><td>A.</td><td>2</td><td>3</td><td>5</td><td>4</td><td>6</td><td>7</td><td>9</td></tr></table>

2,3,6,7,9符合结论，该序列可能是快排第2趟的结果题目要求选择不可能，排除该选项

C.3,2,5,4,7,6,9

## 小试刀

【2014】下列选项中, 不可能是快速排序第二趟排序结果的是快速排序的性质: 一趟排序后, 枢轴元素就已经到达他最终所处位置 ->也就是枢轴元素左边的元素全部 <枢轴枢轴元素右边的元素全部>枢轴

<table><tr><td>B.</td><td>2</td><td>7</td><td>5</td><td>6</td><td>4</td><td>3</td><td>9</td></tr></table>

A.2,3,5,4,6,7,9

C.3,2,5,4,7,6,9

D.4,2,3,5,7,6,9

## 小试刀

【2014】下列选项中, 不可能是快速排序第二趟排序结果的是快速排序的性质: 一趟排序后, 枢轴元素就已经到达他最终所处位置 ->也就是枢轴元素左边的元素全部 <枢轴枢轴元素右边的元素全部>枢轴

<table><tr><td>B.</td><td>2</td><td>7</td><td>5</td><td>6</td><td>4</td><td>3</td><td>9</td></tr></table>

2和9符合结论，该序列可能是快排第2趟的结果题目要求选择不可能，排除该选项

A.2,3,5,4,6,7,9

C.3,2,5,4,7,6,9

## 小试刀

【2014】下列选项中, 不可能是快速排序第二趟排序结果的是快速排序的性质: 一趟排序后, 枢轴元素就已经到达他最终所处位置 ->也就是枢轴元素左边的元素全部 <枢轴枢轴元素右边的元素全部>枢轴

<table><tr><td>C.</td><td>3</td><td>2</td><td>5</td><td>4</td><td>7</td><td>6</td><td>9</td></tr></table>

B.2,7,5,6,4,3,9

D.4,2,3,5,7,6,9

## 小试刀

【2014】下列选项中，不可能是快速排序第二趟排序结果的是

快速排序的性质: 一趟排序后, 枢轴元素就已经到达他最终所处位置 ->也就是枢轴元素左边的元素全部 <枢轴枢轴元素右边的元素全部>枢轴

<table><tr><td>C.</td><td>3</td><td>2</td><td>5</td><td>4</td><td>7</td><td>6</td><td>9</td></tr></table>

仅9符合结论，该序列可能是快排第1趟的结果不可能是快排第二趟的结果，选择该项

## 小试刀

【2021】将关键字6,9,1,5,8,4,7依次插入初始为空的大根堆H，得到的H是

A.9,8,7,6,5,4,1

B.9,8,7,5,6,1,4

C.9,8,7,5,6,4,1

D.9,6,7,5,8,4,1

## 小试刀

【2021】将关键字6,9,1,5,8,4,7依次插入初始为空的大根堆H，得到的H是

<table><tr><td>6</td><td>9</td><td>1</td><td>5</td><td>8</td><td>4</td><td>7</td></tr></table>

A.9,8,7,6,5,4,1 
B.9,8,7,5,6,1,4 
C.9,8,7,5,6,4,1 
D.9,6,7,5,8,4,1

## 小试刀

【2021】将关键字6,9,1,5,8,4,7依次插入初始为空的大根堆H，得到的H是

<table><tr><td>9</td><td>1</td><td>5</td><td>8</td><td>4</td><td>7</td></tr></table>

A.9,8,7,6,5,4,1 B.9,8,7,5,6,1,4 C.9,8,7,5,6,4,1 D.9,6,7,5,8,4,1

## 小试刀

【2021】将关键字6,9,1,5,8,4,7依次插入初始为空的大根堆H，得到的H是

![](images/p29_c2e696359b8fb7520df5288a34ec4ab3960cc0183017c76a8c5fe5a78f4b1980.jpg)

<table><tr><td>1</td><td>5</td><td>8</td><td>4</td><td>7</td></tr></table>

A.9,8,7,6,5,4,1 
B.9,8,7,5,6,1,4 
C.9,8,7,5,6,4,1 
D.9,6,7,5,8,4,1

## 小试刀

【2021】将关键字6,9,1,5,8,4,7依次插入初始为空的大根堆H，得到的H是

![](images/p29_8d7e627064cfc709e1086594413625c0fa0fecabdf4ed369e4774c63e2a0e29b.jpg)

<table><tr><td>1</td><td>5</td><td>8</td><td>4</td><td>7</td></tr></table>

A.9,8,7,6,5,4,1

B.9,8,7,5,6,1,4

C.9,8,7,5,6,4,1

D.9,6,7,5,8,4,1

## 小试刀

【2021】将关键字6,9,1,5,8,4,7依次插入初始为空的大根堆H，得到的H是

![](images/p29_7ad646daa23ed9b3654062f0dd54e881a48d2b9144ae6828017d870d908327b5.jpg)

<table><tr><td>5</td><td>8</td><td>4</td><td>7</td></tr></table>

A.9,8,7,6,5,4,1

B.9,8,7,5,6,1,4

C.9,8,7,5,6,4,1

D.9,6,7,5,8,4,1

## 小试刀

【2021】将关键字6,9,1,5,8,4,7依次插入初始为空的大根堆H，得到的H是

![](images/p29_e800b66e280c99eec182a4587c75c64bd1f395159fc315f57439017acea9700a.jpg)

<table><tr><td>8</td><td>4</td><td>7</td></tr></table>

A.9,8,7,6,5,4,1 
B.9,8,7,5,6,1,4 
C.9,8,7,5,6,4,1 
D.9,6,7,5,8,4,1

<table><tr><td>4</td><td>7</td></tr></table>

## 小试刀

【2021】将关键字6,9,1,5,8,4,7依次插入初始为空的大根堆H，得到的H是

![](images/p29_647fe0670532f72084c064ab7c721389413388f45da288ea8611e49d70250e05.jpg)

A.9,8,7,6,5,4,1 
B.9,8,7,5,6,1,4 
C.9,8,7,5,6,4,1 
D.9,6,7,5,8,4,1

<table><tr><td>4</td><td>7</td></tr></table>

## 小试刀

【2021】将关键字6,9,1,5,8,4,7依次插入初始为空的大根堆H，得到的H是

![](images/p29_e14257c34dbc201c71a683ae46d9714e88df4b657ad919f10107c511b8df1877.jpg)

A.9,8,7,6,5,4,1 
B.9,8,7,5,6,1,4 
C.9,8,7,5,6,4,1 
D.9,6,7,5,8,4,1

## 小试刀

【2021】将关键字6,9,1,5,8,4,7依次插入初始为空的大根堆H，得到的H是

![](images/p29_c532069977636402d05d53aa4e48a2e040159c4a61ef769c893eea57a95eceb3.jpg)

7

A.9,8,7,6,5,4,1

B.9,8,7,5,6,1,4

C.9,8,7,5,6,4,1

D.9,6,7,5,8,4,1

## 小试刀

【2021】将关键字6,9,1,5,8,4,7依次插入初始为空的大根堆H，得到的H是

![](images/p29_d0c5713f85d72bd8562383b8e755cfac1130fea3225d74ab9dd1239935ac79d8.jpg)

7

A.9,8,7,6,5,4,1

B.9,8,7,5,6,1,4

C.9,8,7,5,6,4,1

D.9,6,7,5,8,4,1

## 小试刀

【2021】将关键字6,9,1,5,8,4,7依次插入初始为空的大根堆H，得到的H是

![](images/p29_68c2b1424eb1891074aa1b2affcc6c57a8cc8215109f1d367d7bda92c64c51ac.jpg)

A.9,8,7,6,5,4,1

B.9,8,7,5,6,1,4

C.9,8,7,5,6,4,1

D.9,6,7,5,8,4,1

## 小试刀

【2021】将关键字6,9,1,5,8,4,7依次插入初始为空的大根堆H，得到的H是

![](images/p29_e65929e60ff6caf922afa9acf532443ab6abf433d97b8708f91647861c92141d.jpg)

A.9,8,7,6,5,4,1

B.9,8,7,5,6,1,4

C.9,8,7,5,6,4,1

D.9,6,7,5,8,4,1

## 小试刀

【2021】将关键字6,9,1,5,8,4,7依次插入初始为空的大根堆H，得到的H是

![](images/p29_2c4a02fa17f80ef80ba370f429fc258c4bb0338e249e65810f0af0a748fc7d64.jpg)

B.9,8,7,5,6,1,4

A.9,8,7,6,5,4,1

C.9,8,7,5,6,4,1

D.9,6,7,5,8,4,1

## 小试刀

【2021】设数组S[]={93,946,372,9,146,151,301,485,236,327,43,892}, 采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

A.43,892

B.236,301

C.301,892

D.485,301

![](images/p29_586d567b44ee3b51659c0fb51b273884f56308e0def1fa7ef786debea3d9b028.jpg)

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

<table><tr><td>S[=</td><td>93</td><td>946</td><td>372</td><td>9</td><td>146</td><td>151</td><td>301</td><td>485</td><td>236</td><td>327</td><td>43</td><td>892</td></tr></table>

进行第一趟分配

C.301,892

<table><tr><td>S[]=</td><td>946</td><td>372</td><td>9</td><td>146</td><td>151</td><td>301</td><td>485</td><td>236</td><td>327</td><td>43</td><td>892</td></tr><tr><td>进行第一趟分配</td><td>f[0]</td><td>f[1]</td><td>f[2]</td><td>f[3]</td><td>f[4]</td><td>f[5]</td><td>f[6]</td><td>f[7]</td><td>f[8]</td><td>f[9]</td><td></td></tr></table>

<table><tr><td>S[]=</td><td>372</td><td>9</td><td>146</td><td>151</td><td>301</td><td>485</td><td>236</td><td>327</td><td>43</td><td>892</td></tr><tr><td>进行第一趟分配</td><td>f[0]</td><td>f[1]</td><td>f[2]</td><td>f[3]</td><td>f[4]</td><td>f[5]</td><td>f[6]</td><td>f[7]</td><td>f[8]</td><td>f[9]</td></tr></table>

<table><tr><td>S[]=</td><td>9</td><td>146</td><td>151</td><td>301</td><td>485</td><td>236</td><td>327</td><td>43</td><td>892</td></tr><tr><td>进行第一趟分配</td><td>f[0]</td><td>f[1]</td><td>f[2]</td><td>f[3]</td><td>f[4]</td><td>f[5]</td><td>f[6]</td><td>f[7]</td><td>f[8]</td></tr></table>

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

<table><tr><td colspan="101">S[]=</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td rowspan="9">A.43,892</td><td rowspan="9">B.236,301</td><td rowspan="9">C.301,892</td><td rowspan="3">D.485,301</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan="2"></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td rowspan="2"></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>D.485,301</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>D.485,301</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B. 236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.30 1,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,8 892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,30 1</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A 43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236 1</td><td rowspan="2">C.301,892</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">F.49,899</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236.301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,89 1</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td rowspan="2">A.43,892</td><td rowspan="2">B.236,301</td><td rowspan="2">C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td></tr><tr><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.1</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.1</td><td>C.301,892</td><td>A.43,8 1</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td></td><td></td><td></td></tr><tr><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,8 1</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B .236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.307,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,89 1</td><td>C.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.3 1,892</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301, 892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A. 43,892</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,8 1</td><td>C.301,892</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,8) 1</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,8 1</td><td>C 1,892</td><td>C.301,892</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,8 1</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,8 1</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,8 1</td><td>C.301,892</td><td>A.43,892</td><td>C.301,892</td><td>C.301,8 1</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,8 1</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,8 1</td><td>C.301,892</td><td>A.43,892</td><td>B 236,301</td><td>C.301,892</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,8 1</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,8 1</td><td>C.3 1,892</td><td>C.301,892</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,8 1</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,8 1</td><td>C.301,892</td><td>C.301,8 1</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,8 1</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,8 1</td><td>C.301,892</td><td>C.301,8 1</td><td>A.43,892</td><td>B.236,301</td><td>C.301,8 1</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,8 1</td><td>C.301,892</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8 2</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8 1</td><td>C.301,8</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,8 ) 1</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C.301,8 1</td><td>C.301,892</td><td>A.43,892</td><td>B.236,301</td><td>C .301 ,892</td><td>A.43,892</td><td>B.236,301</td><td>C .301 ,892</td><td>A.43,892</td><td>B.236,301</td><td>C .301 ,892</td><td>A.43,892</td><td>B.236,301</td><td>C .301 ,892</td><td>A.43,892</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 小试刀

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

![](images/p29_c0badbc51a1fc3941c2aec9d36a78e5fb9763c44693f19087998b0282ade4b5a.jpg)

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

![](images/p29_2e8cd5553c2fc3d0d2e842d42333c0706573cd1aa81926d2a92bd1b67035405d.jpg)

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

![](images/p29_2be4a5517e62a4afdbab1cab6ed69ea65b6cae9086ca9d5c116a4fc4b156c383.jpg)

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

S[]= 151

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

S[]=151301

![](images/p29_2b719ab0ace88104f72314d7a158eafc099181c3628f6d8a8b4ffc099d40dea8.jpg)

A.43,892 B.236,301 C.301,892 D.485,301

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

![](images/p29_11e5594ae474e9a25e629abbad61b8ceb3ecf4504b86a366241d8825229b4bfe.jpg)

A.43,892 B.236,301 C.301,892 D.485,301

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

![](images/p29_b47b2fc8a36aaf2b0b53226577842ee7e0c58a5f444bd2491cd4d532422e42ce.jpg)

A.43,892 B.236,301 C.301,892 D.485,301

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

![](images/p29_a6cc36d559b64d390652c00f891ed00967605cab18f1437acec37218ad5779f3.jpg)

A.43,892 B.236,301 C.301,892 D.485,301

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

![](images/p29_b207248d953f9df975466c1bb39d8f8079e8bbb83de4697ddb6441aab6b5de1a.jpg)

![](images/p29_5a791c223c87a1b98469816bb450933f61122b27a1759b6bd9d297a1e2dd95cc.jpg)

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

A.43,892 B.236,301 C.301,892 D.485,301

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

S[] = 151 301 372 892 93 43 485 946

A.43,892 B.236,301 C.301,892 D.485,301

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

S[] = 151

301

372

892

93

43

485

946

146

进行第一趟收集↑
f[0]↑
f[1]

9

236

f[2]

327

f[3]

f[4]

f[5]

f[6]

f[7]

f[8]

f[9]

A.43,892

B.236,301

C.301,892

D.485,301

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

S[] = 151

301

372

892

93

43

485

946

146

236

进行第一趟收集↑
f[0]f[1]

f[2]

f[3]

327

f[4]

f[5]

f[6]

f[7]

9

f[8]

f[9]

A.43,892

B.236,301

C.301,892

D.485,301

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

S[] = 151

301

372

892

93

43

485

946

146

236

327

进行第一趟收集↑
f[0]f[1]

f[2]

f[3]

f[4]

f[5]

f[6]

f[7]

f[8]

9

f[9]

A.43,892

B.236,301

C.301,892

D.485,301

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

S[] = 151

301

372

892

93

43

485

946

146

236

327

9

进行第一趟收集

↑
f[0]

↑
f[1] f[2]

f[3]

f[4]

f[5]

f[6]

f[7]

↑
f[8] ↑
f[9]

A.43,892

B.236,301

C.301,892

D.485,301

## 小试刀

【2021】采用最低位优先（LSD）基数排序将S排列成升序序列。第一趟分配、收集后，元素372之前、之后紧邻的元素分别是

S[]= 151

301

372

C.301,892

892

93

43

485

946

236

327

9

进行第一趟收集

f[0]

f[1]

f[2]

f[3]

f[4]

f[5]

f[6]

f[7]

f[8]

f[9]

A.43,892

B.236,301

D.485,301

排序小结各种内部排序方法的比较  
牢牢记住！

<table><tr><td rowspan="2">排序方法</td><td colspan="3">时间复杂度</td><td rowspan="2">空间复杂度</td><td rowspan="2">稳定性</td></tr><tr><td>最好情况</td><td>最坏情况</td><td>平均情况</td></tr><tr><td>直接插入排序</td><td>O(n)</td><td>O(n2)</td><td>O(n2)</td><td>O(1)</td><td>稳定</td></tr><tr><td>折半插入排序</td><td>O(nlog2n)</td><td>O(n2)</td><td>O(n2)</td><td>O(1)</td><td>稳定</td></tr><tr><td>希尔排序</td><td></td><td></td><td>O(n1.3)</td><td>O(1)</td><td>不稳定</td></tr><tr><td>冒泡排序</td><td>O(n)</td><td>O(n2)</td><td>O(n2)</td><td>O(1)</td><td>稳定</td></tr><tr><td>简单选择排序</td><td>O(n2)</td><td>O(n2)</td><td>O(n2)</td><td>O(1)</td><td>不稳定</td></tr><tr><td>快速排序</td><td>O(nlog2n)</td><td>O(n2)</td><td>O(nlog2n)</td><td>O(log2n)</td><td>不稳定</td></tr><tr><td>堆排序</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(1)</td><td>不稳定</td></tr><tr><td>归并排序</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(nlog2n)</td><td>O(n)</td><td>稳定</td></tr><tr><td>基数排序</td><td>O(d(n+r))</td><td>O(d(n+r))</td><td>O(d(n+r))</td><td>O(r)</td><td>稳定</td></tr></table>

不稳定算法记忆：选艾希，堆攻速

---

<!-- 分块 30: p901-1013 -->

## bok25 基礎 班、考研数据結構

## 外部排序

## 外部排序

# 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成

构造初始归并段->多路归并

## 外部排序

<table><tr><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td></tr></table>

![](images/p30_9ff418789690ed886657266ad84cae4d6b909be43481a0feb2fa16fde52f9db9.jpg)

## 外部排序

长度为1的初始归并段

## 外部排序

<table><tr><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td></tr></table>

## 外部排序

长度为3的初始归并段

<table><tr><td>49</td><td>38</td><td>65</td></tr></table>

<table><tr><td>97</td><td>76</td><td>13</td></tr></table>

27

使初始归并段内的记录数增加，即可减少后续归并的次数

## 外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

![](images/p30_d18f693e2317e3b13dd77346fe0a6b9b72a0b110bd6aa4d74f5746e4ba691f72.jpg)

![](images/p30_1e76980b521a1e08c7dab58ed7274e04e2e7072a4104c26a38e4409f82bf0a5d.jpg)

只能装下12个数字的小的可怜的内存

![](images/p30_edbe7eb9c9cf2c5a51aed6c338d606f14989ecdd0f7dbcd45eae937a128849d0.jpg)

能比较大小的cpu

1.cpu只能访问直接访问内存，不能访问外存

2.内存只能装得下12个数字

3.每次访问外存都需要大量时间

这种情况下，该如何对16个数字排序？

## 外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

![](images/p30_51f3390ab4e07fa783ee5570e574761def28dbb385ade3e2d571163036e2be70.jpg)

只能装下12个数字的小的可怜的内存

![](images/p30_362062af52fb9a6ca1afa7bafbaaeffa8a07edcf6ffdc90c5c41247499490fef.jpg)  
能比较大小的cpu

1.cpu只能访问直接访问内存，不能访问外存

2.内存只能装得下12个数字 1.把块放入内存

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

## 外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

![](images/p30_39bf60d73daa294e0ededf6473e5baedb49f3f36c915002c7c3163ca7790071d.jpg)

1.cpu只能访问直接访问内存，不能访问外存

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1,2,3,4,
5,6,7,8,
9,15,16,83

只能装下12个数字的小的可怜的内存

1. 把块放入内存  
2. 用之前学过的内部排序算法排序好

![](images/p30_be42c74fc96aac8f4be657aecd2574204100300b239babfffb3e36a0f5569922.jpg)  
能比较大小的cpu

## 外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

1,3,9,16

15,83,2,4

![](images/p30_0fcbe928651f5af1e9d5598a72f92efc6a95a7b7ee272350bb2c404955cf5d86.jpg)

22,29,21,23

5,6,7,8,
9,15,16,83

只能装下12个数字的小的可怜的内存

![](images/p30_b7693e6952c5da2e041eafda755897ffa74f51fe16b782bf5fb15271a0df7b74.jpg)  
能比较大小的cpu

1.cpu只能访问直接访问内存，不能访问外存

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存  
2. 用之前学过的内部排序算法排序好  
3. 写回外存

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

![](images/p30_bc2fc70af47bbfd5f45b546ab3c4910824c49fa169717e73011a2bff36339ccd.jpg)

15,83,2,4

22,29,21,23

9,15,16,83

只能装下12个数字的小的可怜的内存

![](images/p30_31ad9fddbf14de1c7e4955a264a351f5b3fe66dc0aa0466772b4dfbceb7d1482.jpg)  
能比较大小的cpu

1.cpu只能访问直接访问内存，不能访问外存

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存  
2. 用之前学过的内部排序算法排序好  
3. 写回外存

![](images/p30_3b05e87148ead6f0f8aeab230b72f0031e11f1a98a268e4443e96965b52ad11d.jpg)

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

![](images/p30_24313be1095c803622ebce097366170e115b630e389cccbf3a901dc06dfd964b.jpg)

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字 只能装下12个数字的小的可怜的内存

![](images/p30_dddd7e60bab77b55a0cd75508b2363a52fb2b38024fd7c89828533838db48f4d.jpg)

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存  
2. 用之前学过的内部排序算法排序好  
3. 写回外存  
4. 对其余块一样处理

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

1,2,3,4

5,6,7,8

9,15,16,83

![](images/p30_e5157aada4764cae2118307d7b9768db26ea3ae441c19069b02a90cba4130448.jpg)

22,29,21,23

22,29,21,23

只能装下12个数字的小的可怜的内存

![](images/p30_13f844e0d2a72651f4416c9adb8b0f81a2d5fd0d4d41494db4f60ea6e16fdd0e.jpg)

能比较大小的cpu

1.cpu只能访问直接访问内存，不能访问外存

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存  
2. 用之前学过的内部排序算法排序好  
3. 写回外存  
4. 对其余块一样处理

## 外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

1,2,3,4

5,6,7,8

9,15,16,83

![](images/p30_30b63d7064bc5b85f04de50b85c0c60e5d8158038ec711eea636134876f77588.jpg)

22,29,21,23

21,22,23,29

只能装下12个数字的小的可怜的内存

![](images/p30_5218be8ecb2f6aed12925929b97332f68584724d20a06e7175a6bc5ee1aa1073.jpg)  
能比较大小的cpu

1.cpu只能访问直接访问内存，不能访问外存

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存  
2. 用之前学过的内部排序算法排序好  
3. 写回外存  
4. 对其余块一样处理

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

9,15,16,83

![](images/p30_e9d30f175a3adef0edcb5f75b2696986b2d7cceb56f641aba56a743dbd6b5b78.jpg)

21,22,23,29

只能装下12个数字的小的可怜的内存

![](images/p30_9badf27310ba6bbace43525f421594de9d0ae03161eb57b20a299b8531ae8324.jpg)

能比较大小的cpu

1.cpu只能访问直接访问内存，不能访问外存

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存  
2. 用之前学过的内部排序算法排序好  
3. 写回外存  
4. 对其余块一样处理

![](images/p30_966b790bc70ecdc2a26f175b28ac2cf21fcd2af5ce7c6445e952313335649d7b.jpg)

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

1,3,5,6

9,15,16,83

21,22,23,29

输入缓冲区1

输出缓冲区

输入缓冲区2

只能装下12个数字的小的可怜的内存

能比较大小的cpu

1.cpu只能访问直接访问内存，不能访问外存

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间

这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

1,2,3,4

5,6,7,8

9,15,16,83

21,22,23,29

输入缓冲区1

1,2,3,4

输出缓冲区

21,22,23,29

输入缓冲区2

只能装下12个数字的小的可怜的内存

![](images/p30_78d6c44c1b0ad030ea2f15f8dd2b8a4aa9a2854ad4fb773150adb8ef1c0f3ee0.jpg)

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

![](images/p30_cb04e2044251301e3baf86afec14da5a32ee85ece62b5cdf18192d07e7a1b5ce.jpg)

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

1,2,3,4

5,6,7,8

9,15,16,83

21,22,23,29

输入缓冲区1

2,3,4

输出缓冲区

21,22,23,29

输入缓冲区2

只能装下12个数字的小的可怜的内存

能比较大小的cpu

1.cpu只能访问直接访问内存，不能访问外存

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

![](images/p30_21e1baec6b2ae1940b91b5cde0b4b6eb92b01fdaacb025be58c1379b0d59b7ca.jpg)

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

1,2,3,4

5,6,7,8

9,15,16,83

21,22,23,29

输入缓冲区1

3,4

输出缓冲区

块0

块2

块3

21,22,23,29

1,2

输入缓冲区2

只能装下12个数字的小的可怜的内存

能比较大小的cpu

1.cpu只能访问直接访问内存，不能访问外存

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

![](images/p30_2fc83152aa67f215f010285614f2f1072ca285c8e81398fb182d376f75d39ec0.jpg)

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

1,2,3,4

9,15,16,83

21,22,23,29

输入缓冲区1

4

输出缓冲区

21,22,23,29

1,2,3

输入缓冲区2

只能装下12个数字的小的可怜的内存

能比较大小的cpu

1.cpu只能访问直接访问内存，不能访问外存

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

![](images/p30_4dbb587832b0b90e730048cc2818be782dbd5c8457645058dd16954d945a728e.jpg)

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

1,2,3,4

5,6,7,8

9,15,16,83

21,22,23,29

输入缓冲区1

输出缓冲区

21,22,23,29

1,2,3,4

输入缓冲区2

只能装下12个数字的小的可怜的内存

能比较大小的cpu

1.cpu只能访问直接访问内存，不能访问外存

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

输入缓冲区1

输出缓冲区

输入缓冲区2

只能装下12个数字的小的可怜的内存

![](images/p30_dda18b2fa81927513a76563f5932785a11e1d479977ec1099d926a1814125e0a.jpg)

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

输入缓冲区1

5,6,7,8

输出缓冲区

输入缓冲区2

只能装下12个数字的小的可怜的内存

![](images/p30_69bc67df871ff5870c727a9694368b1e816043915682d184655b22cc4b75ddc1.jpg)

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

输入缓冲区1

6,7,8

输出缓冲区

5

输入缓冲区2

只能装下12个数字的小的可怜的内存

![](images/p30_f34e66ac9670da32567e72d2e2c3fef503de1f28724862321b61703cee1cb2c9.jpg)

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

21,22,23,29

输入缓冲区1

7,8

输出缓冲区

5,6

输入缓冲区2

只能装下12个数字的小的可怜的内存

![](images/p30_00c73b2df291e9468f4476dfe94e1f273f647415d653db2d5f1700469a100150.jpg)

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

21,22,23,29

输入缓冲区1

输出缓冲区

5,6,7

输入缓冲区2

![](images/p30_ce00aea550be09506b1ca0a3cf690cfe39331c08487151b1cc1f6aaf9e941f88.jpg)

只能装下12个数字的小的可怜的内存

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

9,15,16,83

21,22,23,29

输入缓冲区1

输出缓冲区

5,6,7,8

输入缓冲区2

只能装下12个数字的小的可怜的内存

![](images/p30_b47b8f07ee9f34d55962173c35de144532918356b8d036d411f5906e4915fa84.jpg)

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

输入缓冲区1

输出缓冲区

输入缓冲区2

![](images/p30_cda26584e03b22d2c2267cee228ecfbfd5628593f38a3889b1ee3861eae056ef.jpg)

只能装下12个数字的小的可怜的内存

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

21,22,23,29

输入缓冲区1

9,15,16,83

输出缓冲区

21,22,23,29

输入缓冲区2

只能装下12个数字的小的可怜的内存

![](images/p30_779e08260c7b8f2a21fd027b4ca380311df960db9f36c35d97779730a08296b4.jpg)

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

21,22,23,29

输入缓冲区1

15,16,83

输出缓冲区

输入缓冲区2

只能装下12个数字的小的可怜的内存

![](images/p30_e3a3f1ba83bbb5c58bf74942e5907023d40a27c5555daa05faeae73bcbbfe6e1.jpg)

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

21,22,23,29

输入缓冲区1

16,83

输出缓冲区

9,15

输入缓冲区2

只能装下12个数字的小的可怜的内存

![](images/p30_344639f4403996cfbae4630a79073b75c75c71f96371b08502d003bd125f0701.jpg)

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

9,15,16,83

21,22,23,29

输入缓冲区1

83

输出缓冲区

21,22,23,29

9,15,16

输入缓冲区2

只能装下12个数字的小的可怜的内存

![](images/p30_a90a020e7d952fb0a24920ac1717a19cd2d51509c7056f608cf979b1849bc14e.jpg)

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

21,22,23,29

输入缓冲区1

输出缓冲区

9,15,16,21

输入缓冲区2

只能装下12个数字的小的可怜的内存

![](images/p30_951775ed71cbb146c7e022d0cb0a2a2390c3aa6aa89be1d44bba2ec9c543d580.jpg)

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

21,22,23,29

输入缓冲区1

输出缓冲区

输入缓冲区2

只能装下12个数字的小的可怜的内存

![](images/p30_d944e73cd3b6b6b126216476fc7420e44839d9a5e606a6937b4fdbe1df0232e0.jpg)

1. cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

9,15,16,83

21,22,23,29

输入缓冲区1

输出缓冲区

23,29

22

输入缓冲区2

只能装下12个数字的小的可怜的内存

![](images/p30_63cd66bc86f8fda4be868d3e834dc1d28f1589257f250b9397825418af51bb87.jpg)

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

9,15,16,83

21,22,23,29

输入缓冲区1

83

输出缓冲区

29

22, 23

输入缓冲区2

只能装下12个数字的小的可怜的内存

![](images/p30_de816806d58b11b013cee0d0b9aea6e07573c491327a5bc97123fd29027b5448.jpg)

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

9,15,16,83

21,22,23,29

输入缓冲区1

输出缓冲区

22,23,29

输入缓冲区2

只能装下12个数字的小的可怜的内存

![](images/p30_b1832eb3363e73aee15e530c3c48bea40b7327147018b6038c6cb968148903cb.jpg)

1. cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

5,6,7,8

9,15,16,83

21,22,23,29

输入缓冲区1

输出缓冲区

22,23,29,83

输入缓冲区2

![](images/p30_fdb41acfa744fb8c34353289525b3589b43bffe7d876ecfa0133a1ce09f1ae79.jpg)

只能装下12个数字的小的可怜的内存

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

输入缓冲区1

输出缓冲区

输入缓冲区2

只能装下12个数字的小的可怜的内存

![](images/p30_a652427d4088c735e84edcc4f01431732871c790a1494d89f84264785b0d576e.jpg)

1.cpu只能访问直接访问内存，不能访问外存

能比较大小的cpu

2. 内存只能装得下12个数字

3.每次访问外存都需要大量时间这种情况下，该如何对16个数字排序？

1. 把块放入内存

2.用之前学过的内部排序算法排序好

3.写回外存

4.对其余块一样处理

生成初始归并段

归并排序（假设二路归并）

外部排序 指待排序的记录数目很大，无法一次性调入内存，整个排序过程就必须借用外存分批调入内存才能完成。

按照可用内存的大小分批次将外存上的文件分成若干子文件，将其依次读入内存并利用有效的内部排序方法对它们进行排序得到归并段（有序的子文件），在对归并段进行逐趟归并，使其逐渐由小增大，直到获得整个有序文件

![](images/p30_f5d0be7b9ccfa53d35cc4aa1d1490270f8849d3ee9a82e481c63ae372ea8ad27.jpg)  
将内存无法一口气读入的数据量排序完成

## 外部排序

## 基本思想

1. 通过内部排序获得初始归并段

2. 将初始归并段进行归并

## 外部排序基本思想

## 假设一个含有10000个记录的文件 通过10次内部排序得到10个初始归并段R1\~R10

R1
R2
R3
R4
R5
R6
R7
R8
R9
R10

## 外部排序基本思想

1. 通过内部排序获得初始归并段

2. 将初始归并段进行归并

## 假设一个含有10000个记录的文件 通过10次内部排序得到10个初始归并段R1\~R10

R1
R2
R3
R4
R5
R6
R7
R8
R9
R10

## 外部排序基本思想

1. 通过内部排序获得初始归并段  
2. 将初始归并段进行归并

![](images/p30_0d2d0f309d0a252b540f291557b8e82614058cba5b9777863da149a7211831c4.jpg)

![](images/p30_fefb50c90d9737c2d8efc701fa47cd5cff0ee52f2bfb12805015e8263da69ae1.jpg)

假设一个含有10000个记录的文件
通过10次内部排序得到10个初始归并段R1\~R10

![](images/p30_9f5b2f806bbe515198e106a4e26a76a25082423a4155641d73e7dc51ca6f737f.jpg)

![](images/p30_da7920c90a4001c78e9d5690831c2928190e6f77d81725d04e49954e9af2267d.jpg)

![](images/p30_06ae0fe3fb9daa4844d35da0a1352ce9616a1f5e83f42487e6fa5b5562644480.jpg)

R3'

## 外部排序基本思想

1. 通过内部排序获得初始归并段  
2. 将初始归并段进行归并

假设一个含有10000个记录的文件
通过10次内部排序得到10个初始归并段R1\~R10

R2'

![](images/p30_bfa59a04647a566227e79cbc468d928d1de7e65d0501144cff8b7fbb71b6b011.jpg)  
R5'

![](images/p30_da85103a5b07f1f3048133f55a660c55c913efde7b2f174a6996f3a6a0cf9b73.jpg)

## 外部排序基本思想

1. 通过内部排序获得初始归并段  
2. 将初始归并段进行归并

![](images/p30_12632504dbe1bff565a72eabdfa3805a1386e9e947c1ebd7b1229816f6a79b36.jpg)

假设一个含有10000个记录的文件
通过10次内部排序得到10个初始归并段R1\~R10

R2"

![](images/p30_2c504fc12571be8f8917404d7e43dbefd523dbe48f74afc4de80f77510818199.jpg)

## 外部排序基本思想

1. 通过内部排序获得初始归并段  
2. 将初始归并段进行归并

![](images/p30_5335aa54cd3919bbb2bd03347d95e9f48e2bfc165904eeca1221ef56e1145608.jpg)

假设一个含有10000个记录的文件
通过10次内部排序得到10个初始归并段R1\~R10

R2"

R3"

## 外部排序基本思想

1. 通过内部排序获得初始归并段  
2. 将初始归并段进行归并

R1

R3

R4

![](images/p30_8a69bdeb00784815c63cfb01e735995490da725bd175fcb30e4748ccbfcb6c72.jpg)  
R1"

假设一个含有10000个记录的文件
通过10次内部排序得到10个初始归并段R1\~R10

R5

R6

R7

R8

R9

R10

R2"

![](images/p30_55674942f10a0d8325fac1de3158180e1ec288091db3bd0c430ebd63799d18b7.jpg)

## 外部排序基本思想

1. 通过内部排序获得初始归并段  
2. 将初始归并段进行归并

假设一个含有10000个记录的文件
通过10次内部排序得到10个初始归并段R1\~R10

![](images/p30_d410da19620d3db66022e0ed798aaf6269851cd80eb561721c37b1eba03ac39f.jpg)

## 外部排序基本思想

1. 通过内部排序获得初始归并段  
2. 将初始归并段进行归并

假设一个含有10000个记录的文件
通过10次内部排序得到10个初始归并段R1\~R10

![](images/p30_4b98e828fa3892789d863fd8926f70021d1b162d85c9a65b5c2e0244ad3d5da2.jpg)

## 外部排序基本思想

1. 通过内部排序获得初始归并段  
2. 将初始归并段进行归并

假设一个含有10000个记录的文件
通过10次内部排序得到10个初始归并段R1\~R10

![](images/p30_f582ff314e1e9403a6260e16408543393b680682be8795c84f80286769f142ce.jpg)  
有序文件

## 外部排序基本思想

1. 通过内部排序获得初始归并段  
2. 将初始归并段进行归并

假设一个含有10000个记录的文件
通过10次内部排序得到10个初始归并段R1\~R10

![](images/p30_90654d32b17f6bcc108fb204e27b639cf9b8fdb0709288bf1c2261e46debae62.jpg)  
有序文件

## 外部排序基本思想

1. 通过内部排序获得初始归并段  
2. 将初始归并段进行归并

假设一个含有10000个记录的文件
通过10次内部排序得到10个初始归并段R1\~R10

![](images/p30_98c7821cb1d1fe64cf45925496e98fb84012f4e0de94a19208bd608fdaf6a085.jpg)

## 外部排序基本思想

1. 通过内部排序获得初始归并段  
2. 将初始归并段进行归并

假设一个含有10000个记录的文件
通过10次内部排序得到10个初始归并段R1\~R10
对外存上的信息的读/写是以物理块为单位的
若假设每个物理块可容纳200个记录，一趟归并需50次读，50次写

![](images/p30_a2ef40dba84a6fd7680b8e2e2cf3a312321aff123ed6f9cc59a9bec81eb2a148.jpg)

该过程不仅需要归并排序还涉及对外存的读/写，因为数据量太大，不可能将两个有序段及归并结果段同时存放在内存中

4趟归并加上内部排序时所需进行的读/写使外部排序中总共需进行500次读/写

## 外部排序基本思想

1. 通过内部排序获得初始归并段

2. 将初始归并段进行归并

外部排序总时间=内部排序时间+外存信息读/写时间+内部归并时间
由于外存的读写时间远大于内部排序、内部归并时间，因此要减少io次数

## 外部排序基本思想

## 若进行五路归并

1. 通过内部排序获得初始归并段

2. 将初始归并段进行归并

R1

R2

R3

R4

R5

R6

R7

R8

R9

R10

R5'

![](images/p30_1628c998273b468a2deeb804d9a5c6d27244d7da0b6bb2fa66f958fbbd0b55a3.jpg)

↓
R2'''

有序文件

![](images/p30_feb29867b04cacc35a5ceac3c71a1ad11228ef1a1c2e01bf99c9dacd1a57e328.jpg)

## 外部排序基本思想

1. 通过内部排序获得初始归并段  
2. 将初始归并段进行归并

## 若进行五路归并

![](images/p30_e78b36a3a1e4e65002c0d06a8bcc96270be252f6bde21ce82b23b212488a2aa4.jpg)

只需要两趟归并即完成排序
io次数减少

## 外部排序基本思想

1. 通过内部排序获得初始归并段

2. 将初始归并段进行归并

一般情况下，对m个初始归并段进行k路平衡归并时，归并趟数

$$
s = \lceil l o g _ {k} m \rceil
$$

想减少归并趟数s，可以增加归并路数k或者减少初始归并段个数m

## 外部排序基本思想

1. 通过内部排序获得初始归并段

## 增加归并路数k

2. 将初始归并段进行归并

归并趟数 $s = \lceil \log_k m \rceil$

减少初始归并段个数m

输入缓冲区1

输入缓冲区2

data1

data2

输入缓冲区3

data3

输出缓冲区

输入缓冲区k

datak

归并路数过多会导致缓冲区太多

内部归并时间随k增长而增长，最终抵消由于增大k缩短的io时间收益

## 引入败者树

可使在k个记录中选出关键字最小的记录仅需进行 $\lceil log_2k\rceil$ 次比较

## 外部排序基本思想

1. 通过内部排序获得初始归并段

2. 将初始归并段进行归并

归并趟数 $s = \lceil \log_k m \rceil$

减少初始归并段个数m

增加归并段个数k

内部归并时间随k增长而增长最终抵消由于增大k缩短io时间收益引入败者树

## 败者树

![](images/p30_13ee13b36cc5e6d7406af9f9fb4f9498462a9ff83ef7c4f9155314ef21098d82.jpg)  
胜者继续比较，败者留下姓名（组号）

## 外部排序基本思想

1. 通过内部排序获得初始归并段

2. 将初始归并段进行归并

归并趟数 $s = \lceil \log_k m \rceil$

减少初始归并段个数m

增加归并段个数k

内部归并时间随k增长而增长最终抵消由于增大k缩短io时间收益引入败者树

冠军为元素6即为最小元素

冠军元素取走

同组元素补上

## 败者树

![](images/p30_96cf0a51098b58de327d6df6ed58af9030a64bd88c70df9428154d229256631f.jpg)  
胜者继续比较，败者留下姓名（组号）

## 外部排序基本思想

1. 通过内部排序获得初始归并段

2. 将初始归并段进行归并

归并趟数 $s = \lceil \log_k m \rceil$

减少初始归并段个数m

增加归并段个数k

内部归并时间随k增长而增长最终抵消由于增大k缩短io时间收益引入败者树

冠军为元素6即为最小元素

冠军元素取走同组元素补上

## 败者树

![](images/p30_b73e6dd1840e862ac872e29e32dfd34f0814621e6b78dda054ee08f69d07dc01.jpg)

15
25

胜者继续比较，败者留下姓名（组号）

## 外部排序基本思想

1. 通过内部排序获得初始归并段

2. 将初始归并段进行归并

归并趟数 $s = \lceil \log_k m \rceil$

减少初始归并段个数m

增加归并段个数k

内部归并时间随k增长而增长最终抵消由于增大k缩短io时间收益引入败者树

冠军为元素6即为最小元素

冠军元素取走同组元素补上

## 败者树

![](images/p30_16279a482c9cc4796432703ee2279e602ec146e43beecae67df228d6f1a06ddc.jpg)  
胜者继续比较，败者留下姓名（组号）

## 外部排序基本思想

1. 通过内部排序获得初始归并段

2. 将初始归并段进行归并

归并趟数 $s = \lceil \log_k m \rceil$

减少初始归并段个数m

增加归并段个数k

内部归并时间随k增长而增长最终抵消由于增大k缩短io时间收益引入败者树

冠军为元素6即为最小元素

冠军元素取走同组元素补上

## 败者树

![](images/p30_2b00cc773e88f83d6337f682c3ed1beafb3f190e06b1e2384076432fd6208cd3.jpg)

15
25

胜者继续比较，败者留下姓名（组号）

## 外部排序基本思想

1. 通过内部排序获得初始归并段

2. 将初始归并段进行归并

归并趟数 $s = \lceil \log_k m \rceil$

减少初始归并段个数m

增加归并段个数k

内部归并时间随k增长而增长最终抵消由于增大k缩短io时间收益引入败者树

冠军为元素6即为最小元素

冠军元素取走同组元素补上

## 败者树

![](images/p30_5ef4663341ed1782a35897517b9ec3f4e5d914418692a0b66a6d31dd6d6a4c16.jpg)  
胜者继续比较，败者留下姓名（组号）

## 外部排序基本思想

1. 通过内部排序获得初始归并段

2. 将初始归并段进行归并

归并趟数 $s = \lceil \log_k m \rceil$

减少初始归并段个数m

增加归并段个数k

内部归并时间随k增长而增长最终抵消由于增大k缩短io时间收益引入败者树

## 败者树

![](images/p30_4155b197cd95b6056e3809857bb4a21fcc3ccb39289a164d47b0755e7cdb8a51.jpg)

冠军为元素9即为最小元素

胜者继续比较，败者留下姓名（组号）

## 外部排序基本思想

1. 通过内部排序获得初始归并段

2. 将初始归并段进行归并

归并趟数 $s = \lceil \log_k m \rceil$

减少初始归并段个数m

增加归并段个数k

内部归并时间随k增长而增长最终抵消由于增大k缩短io时间收益引入败者树

## 败者树

冠军为元素9即为最小元素

![](images/p30_b10776d899b176fd9c01d2d1bdb66214a0fb30a3c715f00f9f9e4a27a8983841.jpg)  
胜者继续比较，败者留下姓名（组号）

## 外部排序基本思想

1. 通过内部排序获得初始归并段

2. 将初始归并段进行归并

归并趟数 $s = \lceil \log_k m \rceil$

减少初始归并段个数m

成功解决掉了一半的问题，另一半怎么办？

增加归并段个数k  
内部归并时间随k增长而增长  
最终抵消由于增大k缩短io时间收益  
引入败者树

## 外部排序基本思想

1. 通过内部排序获得初始归并段

2. 将初始归并段进行归并

$$
\mathrm{归并趟数} s = \lceil l o g _ {k} m \rceil
$$

减少初始归并段个数m

成功解决掉了一半的问题，另一半怎么办？

归并段个数=总数据量（外部文件中记录数）/初始归并段中数据量（归并段中记录数）

初始归并段中记录数依赖于内存大小，所以必须探索新的办法，于是发明了置换-选择排序

## 外部排序基本思想

1. 通过内部排序获得初始归并段

2. 将初始归并段进行归并

归并趟数 $s = \lceil \log_k m \rceil$

减少初始归并段个数m

依赖于内存

置换-选择排序生成初始归并段

## 置换-选择排序

步骤：1.从待排序文件FI输入记录到工作区WA

2.从工作区WA中选出其中关键字取最小值的记录，记为MINIMAX

3.将MINIMAX记录输出到输出文件FO

4. 若FI不空，从FI输入下一个记录到WA

5.从WA中所有关键字比MINIMAX记录的关键字大的记录中选出最小关键字记录，作为新的MINIMAX

6. 重复3～5，直到WA中选不出新的MINIMAX，由此得到一个初始归并段，输出一个归并段的结束标志到FO

7. 重复2～6，直到WA空，得到全部初始归并段

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>51</td><td>49</td><td>39</td><td>46</td><td>38</td><td>29</td><td>14</td><td>61</td><td>15</td><td>30</td><td>1</td><td>48</td><td>52</td><td>3</td><td>63</td><td>27</td><td>4</td><td>13</td><td>89</td><td>24</td><td>46</td><td>58</td><td>33</td><td>76</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td></td><td></td><td>51 49 39 46 38 29 14 61 15 30</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td></td><td>51 49 39 46 38 29在内存中选择最小的</td><td>14 61 15 30 1 48 52 3 63 27</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>29</td><td>51 49 39 46 38在内存中选择最小的</td><td>14 61 15 30 1 48 52 3 63 27</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>29</td><td>51 49 39 46 38 14在内存中选择最小的但要比29大</td><td>61 15 30 1 48 52 3 63 27 4</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>29 38</td><td>51 49 39 46 14在内存中选择最小的但要比29大</td><td>61 15 30 1 48 52 3 63 27 4</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>29 38</td><td>51 49 39 46 61 14在内存中选择最小的但要比38大</td><td>15 30 1 48 52 3 63 27 4 13 8</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>29 38 39在内存中选择最小的但要比38大</td><td>51 49 46 61 14</td><td>15 30 1 48 52 3 63 27 4 13 8</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>29 38 39在内存中选择最小的但要比39大</td><td>51 49 15 46 61 14</td><td>30 1 48 52 3 63 27 4 13 89</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>29 38 39 46在内存中选择最小的但要比39大</td><td>51 49 15 61 14</td><td>30 1 48 52 3 63 27 4 13 89</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>29 38 39 46在内存中选择最小的但要比46大</td><td>51 49 15 30 61 14</td><td>1 48 52 3 63 27 4 13 89 24</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>29 38 39 46 49在内存中选择最小的但要比46大</td><td>51 15 30 61 14</td><td>1 48 52 3 63 27 4 13 89 24</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>29 38 39 46 49在内存中选择最小的但要比49大</td><td>51 1 15 30 61 14</td><td>48 52 3 63 27 4 13 89 24 46</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>29 38 39 46 49 51</td><td>1 15 30 61 14</td><td>48 52 3 63 27 4 13 89 24 46</td></tr><tr><td></td><td>在内存中选择最小的但要比49大</td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>29 38 39 46 49 51在内存中选择最小的但要比51大</td><td>48 1 15 30 61 14</td><td>52 3 63 27 4 13 89 24 46 58</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>29 38 39 46 49 51 61</td><td>48 1 15 30 14</td><td>52 3 63 27 4 13 89 24 46 58</td></tr><tr><td></td><td>在内存中选择最小的但要比51大</td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>29 38 39 46 49 51 61在内存中选择最小的但要比61大找不到了!第一个初始归并段结束!</td><td>48 1 15 30 52 143 63 27 4 13 89 24 46 58 33</td><td>3 63 27 4 13 89 24 46 58 33</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td></td><td>48 1 15 30 52 14在内存中选择最小的但要比61大找不到了!第一个初始归并段结束!</td><td>3 63 27 4 13 89 24 46 58 33</td></tr><tr><td>初始归并段1 29 38 39 46 49 51 61</td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td></td><td>48 1 15 30 52 14在内存中选择最小的</td><td>3 63 27 4 13 89 24 46 58 33</td></tr><tr><td>初始归并段1 29 38 39 46 49 51 61</td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>1</td><td>48 15 30 52 14 在内存中选择最小的</td><td>3 63 27 4 13 89 24 46 58 33</td></tr><tr><td>初始归并段1 29 38 39 46 49 51 61</td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>1</td><td>48 3 15 30 52 14在内存中选择最小的但要比1大</td><td>63 27 4 13 89 24 46 58 33 76</td></tr><tr><td>初始归并段1 29 38 39 46 49 51 61</td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="2">输出文件FO</td><td colspan="5">工作区WA</td><td colspan="10">输入文件FI</td></tr><tr><td>1</td><td>3</td><td>48</td><td>15</td><td>30</td><td>52</td><td>14</td><td>63</td><td>27</td><td>4</td><td>13</td><td>89</td><td>24</td><td>46</td><td>58</td><td>33</td><td>76</td></tr><tr><td></td><td></td><td colspan="5">在内存中选择最小的但要比1大</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="2">输出文件FO</td><td colspan="6">工作区WA</td><td colspan="8">输入文件FI</td><td></td></tr><tr><td>1</td><td>3</td><td>48</td><td>63</td><td>15</td><td>30</td><td>52</td><td>14</td><td>27</td><td>4</td><td>13</td><td>89</td><td>24</td><td>46</td><td>58</td><td>33</td><td>76</td></tr><tr><td></td><td></td><td colspan="6">在内存中选择最小的但要比3大</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="3">输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>1</td><td>3</td><td>14</td><td>48 63 15 30 52在内存中选择最小的但要比3大</td><td>27 4 13 89 24 46 58 33 76</td></tr><tr><td>初始归并段1</td><td>29</td><td>38 39 46 49 51 61</td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="3">输出文件FO</td><td colspan="7">工作区WA</td><td colspan="8">输入文件FI</td></tr><tr><td>1</td><td>3</td><td>14</td><td>48</td><td>63</td><td>15</td><td>30</td><td>52</td><td>27</td><td>4</td><td>13</td><td>89</td><td>24</td><td>46</td><td>58</td><td>33</td><td>76</td><td></td></tr><tr><td rowspan="2" colspan="3">初始归并段1</td><td colspan="15">在内存中选择最小的但要比14大</td></tr><tr><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="4">输出文件FO</td><td colspan="6">工作区WA</td><td colspan="8">输入文件FI</td><td></td></tr><tr><td>1</td><td>3</td><td>14</td><td>15</td><td></td><td>48</td><td>63</td><td></td><td>30</td><td>52</td><td>27</td><td>4</td><td>13</td><td>89</td><td>24</td><td>46</td><td>58</td><td>33</td><td>76</td></tr><tr><td></td><td></td><td></td><td></td><td colspan="6">在内存中选择最小的但要比14大</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td colspan="2">初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="4">输出文件FO</td><td colspan="6">工作区WA</td><td colspan="7">输入文件FI</td></tr><tr><td>1</td><td>3</td><td>14</td><td>15</td><td>48</td><td>63</td><td>4</td><td>30</td><td>52</td><td>27</td><td>13</td><td>89</td><td>24</td><td>46</td><td>58</td><td>33</td><td>76</td></tr><tr><td colspan="2">初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td>在内存中选择最小的但要比15大</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="5">输出文件FO</td><td colspan="5">工作区WA</td><td colspan="7">输入文件FI</td></tr><tr><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>48</td><td>63</td><td>4</td><td>30</td><td>52</td><td>13</td><td>89</td><td>24</td><td>46</td><td>58</td><td>33</td><td>76</td></tr><tr><td></td><td></td><td></td><td></td><td></td><td colspan="5">在内存中选择最小的但要比15大</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td colspan="2">初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="5">输出文件FO</td><td colspan="6">工作区WA</td><td colspan="6">输入文件FI</td></tr><tr><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>48</td><td>63</td><td>4</td><td>30</td><td>52</td><td>13</td><td>89</td><td>24</td><td>46</td><td>58</td><td>33</td><td>76</td></tr><tr><td colspan="2">初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="6">输出文件FO</td><td colspan="5">工作区WA</td><td colspan="6">输入文件FI</td></tr><tr><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td>63</td><td>4</td><td>52</td><td>13</td><td>89</td><td>24</td><td>46</td><td>58</td><td>33</td><td>76</td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td colspan="5">在内存中选择最小的但要比27大</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td colspan="2">初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="6">输出文件FO</td><td colspan="6">工作区WA</td><td colspan="5">输入文件FI</td></tr><tr><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td>63</td><td>4</td><td>89</td><td>52</td><td>13</td><td>24</td><td>46</td><td>58</td><td>33</td><td>76</td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td colspan="6">在内存中选择最小的但要比30大</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td colspan="2">初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="7">输出文件FO</td><td colspan="5">工作区WA</td><td colspan="5">输入文件FI</td></tr><tr><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td>63</td><td>4</td><td>89</td><td>52</td><td>13</td><td>24</td><td>46</td><td>58</td><td>33</td><td>76</td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td colspan="5">在内存中选择最小的但要比30大</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td colspan="2">初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="7">输出文件FO</td><td colspan="6">工作区WA</td><td colspan="4">输入文件FI</td></tr><tr><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td colspan="6">在内存中选择最小的但要比48大</td><td>46</td><td>58</td><td>33</td><td>76</td></tr><tr><td colspan="2">初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="8">输出文件FO</td><td colspan="5">工作区WA</td><td colspan="4">输入文件FI</td></tr><tr><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td>52</td><td colspan="5">在内存中选择最小的但要比48大</td><td>46</td><td>58</td><td>33</td><td>76</td></tr><tr><td colspan="2">初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="8">输出文件FO</td><td colspan="6">工作区WA</td><td colspan="3">输入文件FI</td></tr><tr><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td>52</td><td colspan="6">在内存中选择最小的但要比52大</td><td>58</td><td>33</td><td>76</td></tr><tr><td colspan="2">初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="9">输出文件FO</td><td colspan="5">工作区WA</td><td colspan="3">输入文件FI</td></tr><tr><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td>52</td><td>63</td><td>24</td><td>4</td><td>89</td><td>46</td><td>13</td><td>58</td><td>33</td><td>76</td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td colspan="5">在内存中选择最小的但要比52大</td><td></td><td></td><td></td></tr><tr><td colspan="2">初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="9">输出文件FO</td><td colspan="6">工作区WA</td><td colspan="2">输入文件FI</td></tr><tr><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td>52</td><td>63</td><td colspan="6">在内存中选择最小的但要比63大</td><td>33</td><td>76</td></tr><tr><td colspan="2">初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="10">输出文件FO</td><td colspan="5">工作区WA</td><td colspan="2">输入文件FI</td></tr><tr><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td>52</td><td>63</td><td>89</td><td>24</td><td>58</td><td>4</td><td>46</td><td>13</td><td>33</td><td>76</td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td colspan="5">在内存中选择最小的但要比63大</td><td></td><td></td></tr><tr><td colspan="2">初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="10">输出文件FO</td><td colspan="7">工作区WA</td><td>输入文件FI</td></tr><tr><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td>52</td><td>63</td><td>89</td><td>24</td><td>58</td><td>4</td><td>33</td><td>46</td><td>13</td><td>76</td><td></td></tr><tr><td colspan="18">在内存中选择最小的但要比89大找不到了!第二个初始归并段结束!</td></tr><tr><td>初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td></td><td>24 58 4 33 46 13在内存中选择最小的但要比89大找不到了!第二个初始归并段结束!</td><td>76</td></tr><tr><td>初始归并段1</td><td>29 38 39 46 49 51 61</td><td></td></tr><tr><td>初始归并段2</td><td>1 3 14 15 27 30 48 52 63 89</td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td>输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td></td><td>24 58 4 33 46 13在内存中选择最小的</td><td>76</td></tr><tr><td>初始归并段1</td><td>29 38 39 46 49 51 61</td><td></td></tr><tr><td>初始归并段2</td><td>1 3 14 15 27 30 48 52 63 89</td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="2">输出文件FO</td><td colspan="6">工作区WA</td><td>输入文件FI</td></tr><tr><td>4</td><td></td><td>24</td><td>58</td><td>33</td><td>46</td><td>13</td><td>76</td><td></td></tr><tr><td colspan="9">在内存中选择最小的</td></tr><tr><td>初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td></tr><tr><td>初始归并段2</td><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td>52 63 89</td></tr></table>

---

<!-- 分块 31: p1014-1031 -->

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td></td><td colspan="4">输出文件FO</td><td colspan="6">工作区WA</td><td>输入文件FI</td></tr><tr><td>4</td><td colspan="4"></td><td>24</td><td>58</td><td>76</td><td>33</td><td>46</td><td>13</td><td></td></tr><tr><td></td><td colspan="4"></td><td colspan="6">在内存中选择最小的但要比4大</td><td></td></tr><tr><td>初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td></tr><tr><td>初始归并段2</td><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td>52</td><td>63</td><td>89</td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td></td><td colspan="8">输出文件FO</td><td colspan="6">工作区WA</td><td>输入文件FI</td></tr><tr><td>4</td><td>13</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>24</td><td>58</td><td>76</td><td>33</td><td>46</td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td colspan="6">在内存中选择最小的但要比13大</td><td></td></tr><tr><td colspan="2">初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td colspan="2">初始归并段2</td><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td>52</td><td>63</td><td>89</td><td></td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td rowspan="3"></td><td colspan="8">输出文件FO</td><td colspan="5">工作区WA</td><td>输入文件FI</td></tr><tr><td>4</td><td>13</td><td>24</td><td></td><td></td><td></td><td></td><td></td><td>58</td><td>76</td><td>33</td><td>46</td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td colspan="5">在内存中选择最小的但要比24大</td><td></td></tr><tr><td colspan="2">初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td colspan="2">初始归并段2</td><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td>52</td><td>63</td><td>89</td><td></td><td></td><td></td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="4">输出文件FO</td><td colspan="3">工作区WA</td><td>输入文件FI</td></tr><tr><td>4</td><td>13</td><td>24</td><td>33</td><td>58</td><td>76</td><td>46</td><td></td></tr><tr><td></td><td></td><td></td><td></td><td colspan="3">在内存中选择最小的但要比33大</td><td></td></tr><tr><td>初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td></tr><tr><td>初始归并段2</td><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="6">输出文件FO</td><td colspan="2">工作区WA</td><td>输入文件FI</td></tr><tr><td>4</td><td>13</td><td>24</td><td>33</td><td>46</td><td></td><td>58</td><td>76</td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td colspan="2">在内存中选择最小的但要比46大</td><td></td></tr><tr><td>初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td></tr><tr><td>初始归并段2</td><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td>52 63 89</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="7">输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>4</td><td>13</td><td>24</td><td>33</td><td>46</td><td>58</td><td></td><td>76在内存中选择最小的但要比58大</td><td></td></tr><tr><td colspan="2">初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td></tr><tr><td colspan="2">初始归并段2</td><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td></tr></table>

## 外部排序 置换-选择排序

例：假设内存工作区可容纳6记录，请用置换-选择排序，生成以下24个记录对应的初始归并段

<table><tr><td colspan="8">输出文件FO</td><td>工作区WA</td><td>输入文件FI</td></tr><tr><td>4</td><td>13</td><td>24</td><td>33</td><td>46</td><td>58</td><td>76</td><td></td><td>在内存中选择最小的但要比58大</td><td></td></tr><tr><td colspan="8">初始归并段1</td><td>29 38 39 46 49 51 61</td><td></td></tr><tr><td colspan="8">初始归并段2</td><td>1 3 14 15 27 30 48 52 63 89</td><td></td></tr></table>

## 外部排序 置换-选择排序

<table><tr><td>初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td></tr><tr><td>初始归并段2</td><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td>52</td><td>63</td><td>89</td></tr><tr><td>初始归并段3</td><td>4</td><td>13</td><td>24</td><td>33</td><td>46</td><td>58</td><td>76</td><td></td><td></td><td></td></tr></table>

最佳归并树——>组织长短不等的初始归并段归并排序，使io次数最少

## 外部排序 置换-选择排序 最佳归并树

假设由置换-选择得到9个初始归并段，长度分别为9,30,12,8,3,17,2,6,24，现对其进行3路平衡归并，其归并树如图所示

![](images/p31_d381b9faa8f1a0caa2402991416f1c815afbf892acbd783d04187e99e4f7e202.jpg)

若每个记录占一个物理块，两趟归并所需对外存读写次数总共为 $(9 + 30 + 12 + 18 + 3 + 17 + 2 + 6 + 24)^{*}2^{*}2 = 484$

若能对其应用哈夫曼树知识内容，是不是可以降低io次数？

<table><tr><td>初始归并段1</td><td>29</td><td>38</td><td>39</td><td>46</td><td>49</td><td>51</td><td>61</td><td></td><td></td><td></td></tr><tr><td>初始归并段2</td><td>1</td><td>3</td><td>14</td><td>15</td><td>27</td><td>30</td><td>48</td><td>52</td><td>63</td><td>89</td></tr><tr><td>初始归并段3</td><td>4</td><td>13</td><td>24</td><td>33</td><td>46</td><td>58</td><td>76</td><td colspan="3">(本例归并段数量太少,舍弃)</td></tr></table>

## 外部排序 置换-选择排序 最佳归并树

假设由置换-选择得到9个初始归并段，长度分别为9,30,12,8,3,17,2,6,24，现对其进行3路平衡归并，其归并树如图所示

![](images/p31_0e18eda9ca7ce43aff74468bb33b76af90f101c106f8b2935031e931c4ba46ea.jpg)

若每个记录占一个物理块，
两趟归并所需对外存读写次数总共为
(9+30+12+18+3+17+2+6+24)\*2\*2=484若能对其应用哈夫曼树知识内容，是不是可以降低io次数？

![](images/p31_64d33411eb8a43440c211308e4e05b59de67057d55c1b32485987d214a9eba4d.jpg)  
读写次数仅为446最佳归并树

## 外部排序 置换-选择排序 最佳归并树

假设由置换-选择得到9个初始归并段，长度分别为9,30,12,8,3,17,2,6,24，现对其进行3路平衡归并，其归并树如图所示

![](images/p31_29917b32c962e9058ee4a85d3bc8de358a922c30d033257de22343163565cf26.jpg)

若每个记录占一个物理块，
两趟归并所需对外存读写次数总共为
(9+30+12+18+3+17+2+6+24)\*2\*2=484

去掉一个节点以后，还怎么组成严格k叉树呢？

若能对其应用哈夫曼树知识内容，是不是可以降低io次数？

![](images/p31_5858df83d3947191dac5afb3fc7ac65740f90af1fe7f28f2abb62ff09a3bae46.jpg)  
读写次数仅为446最佳归并树

## 外部排序 置换-选择排序 最佳归并树

假设由置换-选择得到9个初始归并段，长度分别为9,30,12,8,3,17,2,6,24，现对其进行3路平衡归并，其归并树如图所示

去掉一个节点以后，还怎么组成严格k叉树呢？

添加长度为0的“虚段”

![](images/p31_b9978957e8c2ee4bc5987a53664e56f941325ee812e2a381f0bcffbc01b1ac61.jpg)

0

![](images/p31_b0b90acc1a6aa7ea3a821577f1fbd3a8d62aa47a8f6e60f29dff855f488a5b31.jpg)

9

12

17

18

24

## 外部排序 置换-选择排序 最佳归并树

假设由置换-选择得到9个初始归并段，长度分别为9,30,12,8,3,17,2,6,24，现对其进行3路平衡归并，其归并树如图所示去掉一个节点以后，还怎么组成严格k叉树呢？添加长度为0的“虚段”

![](images/p31_cce9c4f008c3626c6e07643dc2156709882ee50422a16bf8a5591ea1d7f556bf.jpg)

![](images/p31_e277c4c314540c9173c893645bab9d5141de10fdf5691ef99785016c2ec56f3f.jpg)

## 外部排序 置换-选择排序 最佳归并树

假设由置换-选择得到9个初始归并段，长度分别为9,30,12,8,3,17,2,6,24，现对其进行3路平衡归并，其归并树如图所示去掉一个节点以后，还怎么组成严格k叉树呢？添加长度为0的“虚段”

![](images/p31_7b200d3e5956efd76aff5516b570ae9f85fd58beefb74a2c734f2816ce0c9d3f.jpg)

## 外部排序 置换-选择排序 最佳归并树

假设由置换-选择得到9个初始归并段，长度分别为9,30,12,8,3,17,2,6,24，现对其进行3路平衡归并，其归并树如图所示去掉一个节点以后，还怎么组成严格k叉树呢？添加长度为0的“虚段”

![](images/p31_f35c342a175164852d37deaace404d8c0d987ee6ffaf1c57937d16219cd91c3b.jpg)

## 外部排序 置换-选择排序 最佳归并树

假设由置换-选择得到9个初始归并段，长度分别为9,30,12,8,3,17,2,6,24，现对其进行3路平衡归并，其归并树如图所示去掉一个节点以后，还怎么组成严格k叉树呢？添加长度为0的“虚段”

对严格k叉树有 $n_{0}=(k-1)n_{k}+1$ 故 $n_{k}=\frac{n_{0}-1}{k-1}$ 若 $(n_{0}-1)\%(k-1)=0$ ，则不需要添加虚段
若 $(n_{0}-1)\%(k-1)=u\neq0$ ，则需再加k-u-1个虚段

![](images/p31_8ad0e04260b720b8604a82fee882199e27835fc848083a585d220ac6730d5a5a.jpg)  
严格三叉树/最佳归并树

## 小试刀

(前文例题) 有8个初始归并段, 进行3路归并, 想要做出最佳归并树, 需要添加几个虚段?

因为是3路归并的最佳归并树

所以该最佳归并树只能有度为3和度为0的节点

运用【度数和=节点数-1】的树的性质即可解决

假设需要添加k个虚段， $n_0 = 8 + k$ 严格三叉树的度数和 $= 3^{*} n_{3} + 0^{*} n_{0}$ 节点数量和 $= n_{3} + n_{0}$

度数和=节点数-1

$$
3 ^ {*} n _ {3} + 0 ^ {*} n _ {0} = n _ {3} + n _ {0} - 1
$$

$$
2 ^ {*} n _ {3} = 8 + k - 1 = 7 + k
$$

$n_{3}$ 一定是整数

所以7+k是2的倍数->k最小为1

## 小试刀

【2019】设外存上有120个初始归并段，进行12路归并时，为了实现最佳归并，需要补充的虚段个数是
A.1 
B.2 
C.3 
D.4

因为是12路归并的最佳归并树
所以该最佳归并树只能有度为12和度为0的节点
运用【度数和=节点数-1】的树的性质即可解决

假设需要添加k个虚段， $n_{0}=120+k$ 严格十二叉树的度数和= $12*n_{12}+0*n_{0}$ 节点数量和= $n_{12}+n_{0}$

度数和=节点数-1 $12^{*}n_{12}+0^{*}n_{0}=n_{12}+n_{0}-1$ $11^{*}n_{12}=120+k-1=119+k$ $n_{12}$ 一定是整数
所以119+k是11的倍数->k最小为2