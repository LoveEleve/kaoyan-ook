

---

<!-- 分块 01: p1-58 -->

![](images/p01_b2a55dc8305f289ee6e0df3c013bdd2dd48fc272d05acf2d17091f46491160df.jpg)

数据结构学科专题讲义

包邮到家,线上5分/张打印下单备注:有机研 送草稿纸

![](images/p01_f0497f497bb57c1ea38ca84316fea8b75d14ebe2be94381a6d9e891be11d9281.jpg)

![](images/p01_a6625dcd2014fa1e707920e983219d6f1a4d028409a2d4ece09cebc213b73430.jpg)

《数据结构学科讲义》

使用说明：讲义与基础课程配合使用，该讲义并非老师逐字稿。请同学们结合老师课程讲解，适当补充笔记。

祝备考顺利！

新东方在线

## 新东方在线

## 目录

第一章 绪论....1
1.1 数据结构讨论的范畴....1
1.2 基本概念....4
1.3 算法和算法的衡量....11
第二章 线性表....19
2.1 线性表的类型定义....19
2.2 线性表类型的实现---顺序映象....24
2.3 线性表类型的实现---链式映象....29
2.4 线性表的应用....42
第三章 栈和队列....51
3.1 考纲分析....51
3.2 栈....52
3.3 队列....59
3.4 栈和队列的应用....66
3.5 栈与递归的实现....73
第四章 串、数组和广义表....76
4.1 考纲分析....76
4.2 串....76
4.3 串的模式匹配算法....86
4.4 数组....94
4.5 广义表....104
第五章 树和二叉树....111
5.1 考纲分析....111
5.2 树....111

## 新东方在线

5.3 二叉树....117
5.4 树和二叉树的应用....127
第六章 图....134
6.1 考纲分析....134
6.2. 图的定义....134
6.3 图的存储结构....138
6.4 图的遍历....147
6.5 图的应用....152
第七章 查找....161
7.1 考纲分析....161
7.2 线性结构查找....161
7.3 树型结构查找....168
7.4 散列表....182
第八章 排序....191
8.1 考纲分析....191
8.2 插入排序....192
8.3 交换排序....200
8.4 选择排序....211
8.5 归并排序与基数排序....224

## 学习重点

熟练掌握线性表、栈和队列、树和二叉树、图等基本类型的数据结构的逻辑结构、存储结构以及基本操作的实现，熟练掌握查找和排序的基本算法及其实现；培养综合运用基本结构类型和基本算法建立问题模型，用计算机解决实际问题的能力。

教材：本讲义以清华大学出版社出版，严蔚敏、吴伟民编著的《数据结构》教材为蓝本。

## 第一章 绪论

1.1 数据结构讨论的范畴

1.2 基本概念

1.3 算法和算法的度量

## 1.1 数据结构讨论的范畴

(数据结构在软件开发中的地位)

![](images/p01_efbbfa570f87304cd9c2b5f26a5b45eff2c303c8b03ecd6817f529d0f4b1e874.jpg)

用计算机解决问题的一般步骤：

$\bullet$ 寻求一个适当的数学模型

\- 设计一个解决问题的算法

● 编写代码，调试直至得到解答

例1：图书目录检索

出版时间：

最简单的办法是建立一张表，每一本书的信息（数据元素）对应一张卡片，在表中占一行（称为一个记录）。

![](images/p01_910c7d92afd29e3f6c8d61dad8684b3f2811f189b9cfbfb66e555da07dda75fb.jpg)

此时，计算机操作的对象便是表中的记录，记录之间的关系是顺序的，计算机对数据的操作是按照某个特定要求（比如给定书名）进行查找，找到表中满足要求的一行信息。由此，从问题抽象出来的数学模型便是包含图书目录的表和对表进行查找操作。

它属于非数值性的数据结构及操作（或称运算）。

例 2: 学生选课问题。  
![](images/p01_4ae66f30e03d8f9479d4cd9b56a7a34c00c4addba4293fd57915833d527cce01.jpg)

<table><tr><td colspan="2">学生表</td></tr><tr><td>学号</td><td>姓名</td></tr><tr><td>S0001</td><td>张三</td></tr><tr><td>S0002</td><td>李四</td></tr><tr><td>S0005</td><td>王五</td></tr><tr><td></td><td></td></tr><tr><td></td><td></td></tr></table>

<table><tr><td colspan="2">课程表</td></tr><tr><td>课程号</td><td>课程名称</td></tr><tr><td>C0001</td><td>数据结构</td></tr><tr><td>C0002</td><td>操作系统</td></tr><tr><td>C0003</td><td>编译原理</td></tr><tr><td>C0004</td><td>数据库原理</td></tr><tr><td></td><td></td></tr></table>

<table><tr><td colspan="3">选课表</td></tr><tr><td>学号</td><td>课程号</td><td>成绩</td></tr><tr><td>S0001</td><td>C0001</td><td>85</td></tr><tr><td>S0001</td><td>C0003</td><td>76</td></tr><tr><td>S0002</td><td>C0001</td><td>90</td></tr><tr><td>S0002</td><td>C0004</td><td>83</td></tr><tr><td>S0003</td><td>C0002</td><td>92</td></tr></table>

例 3: 计算机与人的对弈问题。

操作对象：对弈过程中出现的棋盘状态----格局；

![](images/p01_1ad18c4c74f20768511b084de84aa283232a2f90b0be17473c4961fa9d6b659e.jpg)

格局之间的关系是比赛规则，格局之间的关系不是线性的。

从开始格局----〉所有的走步----〉终止格局：一棵倒长的树：

处理“多分支选择”问题的核心模型；

某些非数值计算问题的数学模型，也是这种数据结构。

## 例4：铺设城市的煤气管道

算法：？如何规划使得总投资花费最少？

模型：？图：“多对多关联”问题

![](images/p01_99b5019f1b9afa393839088d9f4d36e53435ccfc4b60e06a3fd672a299f053d5.jpg)

概括地说，

数据结构是一门讨论“描述现实世界实体的数学模型（非数值计算）及其上的操作在计算机中如何表示和实现”的学科。

“用计算机能理解的方式，组织和处理现实世界的数据”

## 1.2 基本概念

## 一、数据与数据结构

二、数据类型

三、抽象数据类型

## 一、数据与数据结构

数据：

所有能被输入到计算机中，且能被计算机处理的符号（数值、字符等）的集合。

是计算机操作的对象的总称。

是计算机处理的信息的某种特定的符号表示形式。

## 数据元素：

是数据（集合）中的一个“个体”，在计算机中通常作为一个整体进行考虑和处理。是数据结构中讨论的基本单位。

如：书目信息，线性表整数排序里的整数。

数据元素可以由若干数据项构成。

例如：描述一个学生的数据元素

其中每个分量称为一个“数据项”

它是数据结构中讨论的最小单位，不可分割

![](images/p01_fb7cda06311a9aa3153cf3676b5ff3ba742472d56ed9bfbed2501920d340d4e2.jpg)

➢ 数据对象：性质相同的数据元素的集合。如： $(N=\{0,\pm1,\pm2,\ldots\})$ 或 $(C=\{'A', 'B' \ldots 'Z'\})$

数据结构：

有一个特性相同的数据元素的集合，如果在数据元素之间存在一种或多种特定的关系，则称为一个数据结构（不是孤立存在，互相有某种关系）。

带结构的数据元素的集合

![](images/p01_739f3e3d9247cb00b41bd3639f0bf4463527ccd2e55b54f9a2fd32478e1691d6.jpg)

指的是数据元素之间存在的关系

数据结构的形式定义描述为：：

数据结构是一个二元组

$$
\text { Data\_Structures } = (D, S)
$$

其中：D 是数据元素的有限集，S 是 D 上关系的有限集。

数据结构是由 “数据元素的集合” 和 “元素间关系的集合” 共同构成的整体。

例如，当用三个4位的十进制数表示一个含12位数的十进制数时，

例：：

3214,6587,9345 — a1(3214), a2(6587), a3(9345)

则在数据元素 a1、a2 和 a3 之间存在着“次序”关系

<a1, a2>、<a2, a3>
3214, 6587, 9345
a1 a2 a3

又例，在2行3列的二维数组中六个元素

$\{\mathrm{a1},\mathrm{a2},\mathrm{a3},\mathrm{a4},\mathrm{a5},\mathrm{a6}\}$

之间存在两个关系：

行的次序关系：

$$
\operatorname{row} = \{\langle a 1, a 2 \rangle , \langle a 2, a 3 \rangle , \langle a 4, a 5 \rangle , \langle a 5, a 6 \rangle \}
$$

列的次序关系：

$$
\mathrm{col} = \{\langle a 1, a 4 \rangle , \langle a 2, a 5 \rangle , \langle a 3, a 6 \rangle \}
$$

从关系或结构分，数据结构可归结为以下四类：

线性结构

![](images/p01_3f1d54f0dc79c6f7ae44f655c3c1fca34ef531ccb50f4636399c7b8244f17ad6.jpg)

树形结构

![](images/p01_bd5f22e24538a7825e1dd16925c8a36c615ccdbe1f105f1bbd8f4721350142e7.jpg)

图状结构

![](images/p01_b2d5872ca153dc9cbcb3171fd5556130c82262e7c8874527f9b23ebcde2ac0ac.jpg)

集合结构

![](images/p01_97e28fde117b2bbc5b2ebbad30010dd5b8d01b7b64503c193c45ef741ca3ad7c.jpg)

数据结构包括“逻辑结构”和“物理结构”两个方面（层次）：

逻辑结构是对数据元素之间的逻辑关系的描述，它可以用一个数据元素的集合和定义在此集合上的若干关系来表示；

物理结构是逻辑结构在计算机中的表示和实现，故又称“存储结构”。

数据的存储结构 —— 逻辑结构在存储器中的映象

“数据元素”的映象？ “关系”的映象？

数据元素的映象方法：

用二进制位（bit）的位串表示数据元素

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
(321) $_{10}$  = (501) $_{8}$  = (101000001) $_{2}$
</div>

$$
\mathrm{A} = (1 0 1) _ {8} = (0 0 1 0 0 0 0 0 1) _ {2}
$$

## 关系的映象方法：

(表示<x,y>的方法)

顺序映象

以相对的存储位置表示后继关系

例如：令 $\mathbf{y}$ 的存储位置和 $\mathbf{x}$ 的存储位置之间相邻

<table><tr><td></td><td>x</td><td>y</td><td></td></tr></table>

“地址=起始地址+（元素下标-1）×元素大小”

## 链式映象

以附加信息（指针）表示后继关系

需要用一个和 $\mathbf{x}$ 在一起的附加信息指示 $\mathbf{y}$ 的存储位置

<table><tr><td></td><td>y</td><td>x</td><td></td></tr></table>

顺序存储查找快，但插入删除慢

链式存储插入删除快，但查找慢

在不同的编程环境中，存储结构可有不同的描述方法，

当用高级程序设计语言进行编程时，通常可用高级编程语言中提供的数据类型描述之。

例如：

以三个带有次序关系的整数表示一个长整数时，可利用C语言中提供的整数数组类型，

定义长整数为:

typedef int Long\_int [3]

## 二、数据类型

在用高级程序语言编写的程序中，必须对程序中出现的每个变量、常量或表达式，明确说明它们所属的数据类型。

不同类型的变量，其所能取的值的范围不同，所能进行的操作不同。

例如：整型

值的范围是：-32768～32767

操作是：+，-，\*，/，%

数据类型 是一个值的集合和定义在此集合上的一组操作的总称。

例如，C语言中提供的基本数据类型有：

整型（integer）：int、short int、long int 等

浮点型：float、double、long double

字符型（character）：char（0-255）或（-128-127）

实型（C++语言）

逻辑型 bool （C++语言）

## 三、抽象数据类型 (Abstract Data Type 简称 ADT)

是指一个数学模型以及定义在此数学模型上的一组操作

例如，定义抽象数据类型“圆”

ADT Circle {

数据对象：

$$
\mathbf {D} = \{\mathbf {r}, \mathbf {x}, \mathbf {y} \mid \mathbf {r}, \mathbf {x}, \mathbf {y} \in \text { RealSet } \quad \}
$$

数据关系：

$R=\{<r,x,y> \mid r \text{ 是半径，}<x,y> \text{ 是圆心坐标}\}$

基本操作：

Circle ( &C, r, x, y)

操作结果：构造一个圆

double Area(C)

初始条件：圆已存在

操作结果：计算面积

double Circumference (C)

初始条件：圆已存在。

操作结果：计算周长。

## } ADT Circle

## 数据抽象

用 ADT 描述程序处理的实体时，强调的是其本质的特征、其所能完成的功能以及它和外部用户的接口（即外界使用它的方法）。

数据封装

将实体的外部特性和其内部实现细节分离，并且对外部用户隐藏其内部实现细节。

新东方在线

抽象数据类型的描述方法

抽象数据类型可用（D，S，P）三元组表示

其中，D是数据对象，

其中基本操作的定义格式为：

void Assign( complex &Z, // ----基本操作的函数原型说明

// 返回复数 $\mathbf{Z}$ 的实部值

void add( complex z1, complex z2,

## complex &sum);

// 以 sum 返回两个复数 z1, z2 的和

float Getimag( complex Z );

// 返回复数 $\mathbf{Z}$ 的虚部值

sum.realpart = z1.realpart + z2.realpart;

sum.imagpart = z1.imagpart + z2.imagpart;

## } { 其它省略 }

## 1.3 算法和算法的衡量

一、算法

二、算法设计的原则

三、算法效率的衡量方法和准则

四、算法的存储空间需求

## 一、算法

> 算法是为了解决某类问题而规定的一个有限长的操作序列。一个算法必须满足以下五个重要特性：
✓ 有穷性
✓ 确定性
✓ 可行性
✓ 有输入
✓ 有输出

有穷性 对于任意一组合法输入值，在执行有穷步骤之后一定能结束，即：算法中的每个步骤都能在有限时间内完成；

确定性 对于每种情况下所应执行的操作，在算法中都有确切的规定，使算法的执行者或阅读者都能明确其含义及如何执行。并且在任何条件下，算法都只有一条执行路径；

可行性 算法中的所有操作都必须足够基本，都可以通过已经实现的基本操作运算有限次实现之；

有输入 作为算法加工对象的量值，通常体现为算法中的一组变量。有些输入量需要在算法执行过程中输入，而有的算法表面上可以没有输入，实际上已被嵌入算法之中；

有输出 它是一组与 “输入” 与确定关系的量值，是算法进行信息加工后得到的结果，这种确定关系即为算法的功能。

## 二、算法设计的原则

设计算法时，通常应考虑达到以下目标：

√ 正确性

√ 可读性

√ 健壮性

√ 高效率与低存储量需求

## 正确性

● 首先，算法应当满足以特定的“规格说明”方式给出的需求。

\- 其次，对算法是否“正确”的理解可以有以下四个层次：

a. 程序中不含语法错误;

b. 程序对于几组输入数据能够得出满足要求的结果;

c. 程序对于精心选择的、典型、苛刻且带有刁难性的几组输入数据能够得出满足要求的结果；

d. 程序对于一切合法的输入数据都能得出满足要求的结果

通常以第 c 层意义的正确性作为衡量一个算法是否合格的标准。

## 可读性

算法主要是为了人的阅读与交流，其次才是为计算机执行。因此算法应该易于人的理解；另一方面，晦涩难读的程序易于隐藏较多错误而难以调试；

斐波那契数列：（fib\_prev、fib\_curr）

## 健壮性

或鲁棒性（Robustness），当输入的数据非法时，算法应当恰当地作出反映或进行相应处理，而不是产生莫名奇妙的输出结果。并且，处理出错的方法不应是中断程序的执行，而应是返回一个表示错误或错误性质的值，以便在更高的抽象层次上进行处理。

## 高效率与低存储量需求

通常，效率指的是算法执行时间；存储量指的是算法执行过程中所需的最大存储空间。两者都与问题的规模有关。

## 三、算法效率的衡量方法和准则

通常有两种衡量算法效率的方法:

√ 事后统计法

缺点：1 必须执行程序

2 其它因素掩盖算法本质

√ 事前分析估算法

和算法执行时间相关的因素：

√ 算法选用的策略

√ 问题的规模

√ 编写程序的语言

√ 编译程序产生的机器代码的质量

√ 计算机执行指令的速度

一个特定算法的“运行工作量”的大小，只依赖于问题的规模（通常用整数量 n 表示），或者说，它是问题规模的函数。

假如，随着问题规模 n 的增长，算法执行时间的增长率和 $f(n)$ 的增长率相同，则可记作：

$\mathbf{T}(\mathbf{n}) = \mathbf{O}(\mathbf{f}(\mathbf{n}))$

称 T(n) 为算法的（渐近）时间复杂度

如何估算算法的时间复杂度？

算法 = 控制结构 + 原操作

(固有数据类型的操作)

算法的执行时间 $= \sum$ 原操作(i)的执行次数 $\times$ 原操作(i)的执行时间

算法的执行时间与原操作执行次数之和成正比

从算法中选取一种对于所研究的问题来说是基本操作的原操作，以该基本操作在算法中重复执行的次数作为算法运行时间的衡量准则。

例一：两个矩阵相乘

void mult(int a[], int b[], int& c[]) {

// 以二维数组存储矩阵元素，c 为 a 和 b 的乘积

for (i=1; i<=n; ++i) // 外层循环：n 次

for (j=1; j<=n; ++j) { // 中层循环：n 次

$\mathbf{c}[\mathrm{i},\mathrm{j}] = 0;$ //赋值操作： $\mathbf{n}^2$ 次

for (k=1; k<=n; ++k) // 内层循环：n 次

新东方在线

```c
c[i,j] += a[i,k]*b[k,j];    // 乘法操作：n³次
} //for
} //mult
基本操作： 乘法操作
时间复杂度： O(n³)

例二：选择排序
void select_sort(int& a[], int n) {
// 将 a 中整数序列重新排列成自小至大有序的整数序列。
for (i = 0;    i < n - 1;    ++i) {
    j = i;    // 选择第 i 个最小元素
    for (k = i + 1;    k < n;    ++k)
    if (a[k] < a[j])    j = k;
    if (j != i)    a[j] ← → a[i]
}
} // select_sort
基本操作：
比较(数据元素)操作
时间复杂度： O(n²)

例三：起泡排序
void bubble_sort(int& a[], int n) {
    // 将 a 中整数序列重新排列成自小至大有序的整数序列。
    for (i=n-1, change=TRUE;    i>1 && change;    --i)
    {   change = FALSE;    // change 为元素进行交换标志
    for (j=0;    j<i;    ++j)
```

## if $(\mathbf{a}[\mathbf{j}] > \mathbf{a}[\mathbf{j} + 1])$

{ a[j] ←→ a[j+1]; change = TRUE ;}

## } // 一趟起泡

} // bubble\_sort

基本操作：赋值操作

时间复杂度： $\mathrm{O(n^2)}$

## 四、算法的存储空间需求

算法的空间复杂度定义为:

$$
\mathbf {S} (\mathbf {n}) = \mathbf {O} (\mathbf {g} (\mathbf {n}))
$$

表示随着问题规模 n 的增大，算法运行所需存储量的增长率与 $g(n)$ 的增长率相同。

## 算法的存储量包括：

√ 输入数据所占空间

√ 程序本身所占空间；

√ 辅助变量所占空间。

若输入数据所占空间只取决于问题本身，和算法无关，则只需要分析除输入和程序之外的辅助变量所占额外空间。

若所需额外空间相对于输入数据量来说是常数，则称此算法为原地工作。

若所需存储量依赖于特定的输入，则通常按最坏情况考虑。

## 本章学习要点

1. 熟悉各名词、术语的含义，掌握基本概念。

2. 理解算法设计五个要素的确切含义。

3. 掌握计算语句频度和估算算法时间复杂度的方法。

## 习题：

1.在程序设计中，常用下列三种不同的出错处理方式：  
a.用exit语句终止执行并报告错误。  
b.以函数的返回值区别正确返回或错误返回  
c.设置一个整型变量的参数以区别正确返回或某种错误的返回。  
试讨论这三种方法的优缺点。

## 参考答案:

a. exit 终止：简单直接（优），破坏性大（缺）。适合处理致命错误（如系统级故障），或简单程序中无需恢复的错误。

b. 返回值区分：轻量直观（优），语义冲突（缺）。适合简单场景（如无复杂错误类型、函数返回值范围明确），或无异常机制的语言（如 C）。

c. 错误码参数：错误信息丰富（优），接口冗余（缺）。适合需要详细错误信息且函数返回值有明确语义的场景（如系统调用、API 接口），兼顾灵活性和可读性。

2. 设 n 为 2 的乘幂，且 n > 2，试求下列算法的时间复杂度与 count 的值（以 n 的函数形式表示）

```javascript
int time(int n) {
    count=0; int x=2;
    while (x<n/2) {
    x*=2; count++;
    }
    return(count);
}//time
```

count 的值: $\log_2(n) - 2$ ;

时间复杂度：O(log n)。

![](images/p01_8ab343676fee0c4f741becc12b4a15f46174e452023484304aa3c31a5538ad69.jpg)

包邮到家,线上5分/张打印
下单备注:有机研 送草稿纸

![](images/p01_57f9cc1d74aaa4fb4be04859efc781156ea6f3751fa1262556fe1bd531b8ea51.jpg)

## 第二章 线性表

2.1 线性表的类型定义

2.2 线性表类型的实现 —— 顺序映象

2.3 线性表类型的实现 —— 链式映象

2.4 线性表的应用

顺序表插入的移动次数计算（2020）

双向链表的插入步骤（2022）

存储结构的场景选择（2023）

单链表的指针操作（2021）

一元多项式相加的逻辑判断（2024）

## 2.1 线性表的类型定义

线性表是一种最简单的线性结构

线性结构的基本特征：

线性结构是数据元素的有序（次序）集

1. 集合中必存在唯一的一个“第一元素”；

2. 集合中必存在唯一的一个“最后元素”

3. 除最后元素之外，每一元素均有唯一的后继；

4. 除第一元素之外，每一元素均有唯一的前驱。

抽象数据类型线性表的定义如下：

ADT List {

数据对象： $D=\{a_{i}\mid a_{i}\in ElemSet,i=1,2,...,n,\quad n\geq0\}$

{ 称 n 为线性表的表长;

称 $\mathbf{n} = 0$ 时的线性表为空表。}

数据关系： $\mathbf{R1} = \{\langle \mathbf{a}_{\mathrm{i - 1}},\mathbf{a}_{\mathrm{i}} > |\mathbf{a}_{\mathrm{i - 1}},\mathbf{a}_{\mathrm{i}}\in \mathbf{D},\quad \mathrm{i} = 2,\dots ,\mathrm{n}\}$

{ 设线性表为 $(a_{1}, a_{2}, \ldots, a_{i-1}, a_{i}, a_{i+1}, \ldots, a_{n})$ ，数据元素

称 i 为 $a_{i}$ 在线性表中的位序。}

线性起点

$\mathbf{a_i}$ 的直接前趋

$\mathbf{a_i}$ 的直接后继

线性终点

基本操作：结构初始化操作 结构销毁操作引用型操作 加工型操作

} ADT List

## 初始化操作

InitList(&L): 构造一个空的线性表 L。

结构销毁操作

DestroyList(&L): 线性表 L 已存在。
销毁线性表 L。

销毁和清空的区别？

引用型操作：

ListEmpty(L): //判断表是否为空

线性表 L 已存在。若 L 为空表，则返回 TRUE，否则 FALSE。

ListLength(L): //返回表长 n

线性表L已存在。返回L中元素个数。

PriorElem(L, cur\_e, &pre\_e) // 找前驱 线性表 L 已存在。

若 cur\_e 是 L 的元素，则用 pre\_e 返回它的前驱，否则操作失败，pre\_e 无定义。

NextElem(L, cur\_e, &next\_e) // 找后继 线性表 L 已存在。

若cur\_e是L的元素，则用next\_e返回它的后继，否则操作失败，next\_e无定义。

GetElem(L, i, &e) // 获取某个元素

线性表 L 已存在，且 $1 \leq i \leq \text{ListLength}(L)$

用 e 返回 L 中第 i 个元素的值。（存取结构：随机存取）

LocateElem(L, e, compare()) //查找某个元素

线性表 L 已存在，e 为给定值，compare() 是元素判定函数。

返回 L 中第 1 个与 e 满足关系 compare() 的元素的位序。若这样的元素不存在，

则返回值为 0。

ListTraverse(L, visit()) //遍历表并调用 visit 函数

线性表 L 已存在。Visit() 为某个访问函数。

依次对 L 中每个元素调用函数 visit()。一旦 visit() 失败，则操作失败。

加工型操作：

ClearList(&L) 线性表 L 已存在。将 L 重置为空表。

PutElem(&L, i, &e) 线性表 L 已存在，

且 $1 \leq i \leq \text{ListLength}(L) L$ 中第 $i$ 个元素赋值 $e$ 。

ListInsert(&L, i, e) 线性表 L 已存在，

且 $1 \leq i \leq \text{ListLength}(L) + 1$ 在 L 第 i 个元素之前插入新的元素 e，L 的长度增 1。

ListDelete(&L, i, &e) 线性表 L 已存在且非空，

$1 \leq i \leq \text{ListLength}(L)$ 删除 L 的第 i 个元素，并用 e 返回其值，L 的长度减 1。

总结：两种操作区别

是否会改变线性表的“核心状态”（包括存储的元素数据、元素数量、元素位置）

加工型操作

查询 / 访问型，只读不修改

查字典

修改 / 变动型，会改写表

编辑文档

## 例2-1

假设：有两个集合A和B分别用两个线性表LA和LB表示，即：线性表中的数据元素即为集合中的成员。

现要求一个新的集合 $\mathbf{A} = \mathbf{A}\cup \mathbf{B}$

上述问题可演绎为：

要求对线性表作如下操作：

扩大线性表 LA，将存在于线性表 LB 中而不存在于线性表 LA 中的数据元素插入到线性表 LA 中去。

操作步骤：

1. 从线性表 LB 中依次获取每个数据元素;

GetElem(LB, i)→e //GetElem(L, i, &e): 获取第 i 个元素（位序 i）

2. 依值在线性表 LA 中进行查找；

LocateElem(LA, e, equal()) //LocateElem(L, e, compare(): 查找满足条件（compare）的元素

3. 若不存在，则插入之，插在最后一个位置。

ListInsert(LA, n+1, e) // ListInsert(&L, i, e): 在第 i 个元素前插入 e，表长 +1

(n 表示线性表 LA 当前长度)

void union(List &La, List Lb) {

La\_len = ListLength(La); // 求线性表的长度

Lb\_len = ListLength(Lb);

for (i = 1; i <= Lb\_len; i++) {

GetElem(Lb, i, e); // 取 Lb 中第 i 个数据元素赋给 e

$$
\text { ListInsert(La,   ++La\_len,   e); }
$$

// La 中不存在和 e 相同的数据元素，则插入之

## 例2-2

归并两个“其数据元素按值非递减有序排列”的有序表LA和LB，求得有序表LC也具有同样特性。

设 $\mathrm{L}a=(\mathrm{a}_{1},\ldots,\mathrm{a}_{\mathrm{i}},\ldots,\mathrm{a}_{\mathrm{n}}),\quad\mathrm{L}b=(\mathrm{b}_{1},\ldots,\mathrm{b}_{\mathrm{j}},\ldots,\mathrm{b}_{\mathrm{m}})$

$$
\mathrm{Lc} = \left(\mathrm{c} _ {1}, \dots , \mathrm{c} _ {\mathrm{k}}, \dots , \mathrm{c} _ {\mathrm{m} + \mathrm{n}}\right)
$$

且已由 $(\mathbf{a}_1,\dots ,\mathbf{a}_{i - 1})$ 和 $(\mathbf{b}_1,\dots ,\mathbf{b}_{j - 1})$ 归并得 $(c_{1},\ldots ,c_{k - 1})$

则

$$
c _ {k} = \left\{ \begin{array}{l l} a _ {i} & a _ {i} \leq b _ {j} \\ b _ {j} & a _ {i} > b _ {j} \end{array} \right. \quad \mathrm{k=1,2,...,m+n}
$$

$$
\mathrm{LA} = (3, 5, 8, 1 1)
$$

$$
\mathrm{LB} = (2, 6, 8, 9, 1 1, 1 5, 2 0)
$$

则 $\mathrm{LC} = (2,3,5,6,8,8,9,11,11,15,20)$

## 基本操作：

1. 初始化 LC 为空表;

2. 分别从 LA 和 LB 中取得当前元素 $a_{i}$ 和 $b_{j}$ ;

3. 若 $a_i \leqslant b_j$ ，则将 $a_i$ 插入到 LC 中，否则将 $b_j$ 插入到 LC 中；

4. 重复2和3两步，直至LA或LB中元素被取完为止；

5. 将 LA 表或 LB 表中剩余元素复制插入到 LC 表中。

void MergeList(List La, List Lb, List &Lc) { // 本算法将非递减的有序表 La 和 Lb 归并为 Lc

![](images/p01_99477b7dc54ab9b2229f3c6bf8ece9a204998e7f057949eb295cc652040c9309.jpg)

## 2.2 线性表类型的实现----顺序映象

## 顺序映象

——以 x 的存储位置和 y 的存储位置之间某种关系表示逻辑关系 $<x,y>$ 最简单的一种顺序映象方法是：

令 y 的存储位置和 x 的存储位置相邻。

用一组地址连续的存储单元依次存放线性表中的数据元素

![](images/p01_7ec20d36a8edff753c8b941a22d3d9d5501c844f84b68e152c99a29d7b609e9c.jpg)

以“存储位置相邻”表示有序对 $<a_{i-1}, a_{i}>$

即： $\mathbf{LOC}(\mathbf{a_i}) = \mathbf{LOC}(\mathbf{a_{i - 1}}) + \mathbf{C}$

一个数据元素所占存储量↑

所有数据元素的存储位置均取决于第一个数据元素的存储位置

新东方在线

$\mathbf{LOC}(\mathbf{a_i}) = \underline{\mathbf{LOC}(\mathbf{a_1})} + (\mathbf{i - 1})\times \mathbf{C}$

↑ 基地址

顺序映像的C语言描述

#define LIST\_INIT\_SIZE 100

#define LISTINCREMENT 10

typedef struct {

ElemType \*elem; // 存储空间基址

int length; // 当前长度

int listsize; // 当前分配的存储容量

// (以 sizeof(ElemType)为单位)

} SqList; // 俗称 顺序表

线性表的基本操作在顺序表中的实现

InitList(&L) // 结构初始化

LocateElem(L, e, compare()) // 查找

ListInsert(&L, i, e) // 插入元素

ListDelete(&L, i) // 删除元素

Status InitList\_Sq(SqList& L) {

// 构造一个最大容量为 maxsize 的顺序表

L.elem = (ElemType \*) malloc(LIST\_INIT\_SIZE \* sizeof(ElemType));

// 为顺序表分配大小为 LIST\_INIT\_SIZE 的数组空间

if (!L.elem) return(OVERFLOW);

L.length = 0;

L.listsize = LIST\_INIT\_SIZE;

return OK;

新东方在线

```cpp
} // InitList_Sq
typedef struct {
    ElemType *elem;
    int length;
    int listsize;
} SqList; // 俗称 顺序表
算法时间复杂度：O(1)
(GetElem_Sq) // 按位查找
公式：LOC(a_i) = LOC(a_1) + (i-1) × C
找第 i 个元素
Status GetElem_Sq(SqList L, int i, ElemType &e) {
    if (i < 1 || i > L.length) return ERROR; // 位序不合法
    e = L.elem[i-1]; // 数组下标 i-1 对应位序 i
    return OK;
}
算法时间复杂度：O(1)
LocateElem(L, e, compare()) // 按值查找
```

例如：顺序表

![](images/p01_ff6b679ccd5147df1b21b08e97295c0e7f248560820d408a84af46a7cabcbe05.jpg)

可见，基本操作是，将顺序表中的元素逐个和给定值 $\mathbf{e}$ 相比较。

```txt
int LocateElem_Sq(SqList L, ElemType e,
```

```javascript
Status (*compare)(ElemType, ElemType)) {
```

// 在顺序表中查询第一个满足判定条件的数据元素，

// 若存在，则返回它的位序，否则返回 0

```c
int i = 0;    // i 的初值为第 1 元素的位序
while (i <= L.length-1 && L.elem[i] != e)
    ++i;
if (i <= L.length-1) return i + 1;    // 找到满足条件的元素
else return 0;    // 没有找到满足条件的元素
} // LocateElem_Sq
```

```txt
算法的时间复杂度为：O(ListLength(L))=O(n)
```

线性表操作 ListInsert(&L, i, e)的实现:

首先分析：插入元素时，线性表的逻辑结构发生什么变化？

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$(a_{1}, \ldots, a_{i-1}, a_{i}, \ldots, a_{n})$ 改变为
</div>

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$(a_{1}, \ldots, a_{i-1}, e, a_{i}, \ldots, a_{n})$
</div>

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\langle a_{i-1}, a_i \rangle \to \langle a_{i-1}, e \rangle, \langle e, a_i \rangle$
</div>

![](images/p01_c2edcb0062548df2870ab93d9cccb3834767c22ef8b3d60fb74fd14142ce73c3.jpg)

Status ListInsert\_Sq(SqList &L, int i, ElemType e) { //在顺序表 L 的

//第 i 个元素之前插入新的元素 e, i 的合法范围为 $1 \leq i \leq L$ .length+1

if (i < 1 || i > L.length + 1) return ERROR; // 插入位置不合法

```javascript
if (L.length >= L.listsize) { // 当前存储空间已满 增加分配
    ElemType * newbase=(ElemType *)realloc(L.elem, (L.listsize+LISTINCREMENT)*sizeof(ElemType));
    if(!newbase) exit(OVERFLOW);
    L.elem=newbase; L.listsize+=LISTINCREMENT;
for (int j=L.length-1; j>=i-1; --j)
    L.elem[j+1] = L.elem[j]; // 插入位置及之后的元素右移
    L.elem[i-1] = e; // 插入e 元素右移
++L.length; // 表长增1
return OK;
```

```txt
} // ListInsert_Sq
```

算法时间复杂度为：O(ListLength(L))=O(n)

考虑移动元素的平均情况：

假设在第i个元素之前插入的概率为 $p_i$ ，则在长度为 $n$ 的线性表中插入一个元素所需移动元素次数的期望值为：

$$
E _ {d l} = \sum_ {i = 1} ^ {n} q _ {i} (n - i)
$$

若假定在线性表中任何一个位置上进行删除的概率都是相等的，则移动元素的期望值为：

$$
E _ {i s} = \frac {1}{n + 1} \sum_ {i = 1} ^ {n + 1} (n - i + 1) = \frac {n}{2}
$$

线性表顺序存储结构的优点：

√ 随机存取

√ 存储密度高

√ 实现简单

线性表顺序存储结构的缺点：

■ 1) 插入或删除操作时,需移动大量元素

2) 在给长度变化较大的线性表预先分配空间时,必须按最大空间分配,使存储空间不能得到充分利用

■ 3) 表的容量难以扩充

## 2.3 线性表类型的实现----链式映象

## 2.3.1.线性链表

## 1. 线性表的链式存储结构的物理形式

线性表的链式存储结构的特点是用一组任意的存储单元存储线性表的数据元素，这组单元可以是连续的，也可以是不连续的。元素之间的排列关系通过指向存储单元的指针（即存储单元的地址）来表示。其物理形式可以表示如下图：设线性表为（17，56，34，23，59，20）

单元地址 数据域 指针域

<table><tr><td rowspan="8">头指针\21</td><td>6</td><td>34</td><td>40</td></tr><tr><td>7</td><td>20</td><td>0</td></tr><tr><td>8</td><td>59</td><td>7</td></tr><tr><td>9</td><td>56</td><td>6</td></tr><tr><td>...</td><td>...</td><td>...</td></tr><tr><td>21</td><td>17</td><td>9</td></tr><tr><td>...</td><td>...</td><td>...</td></tr><tr><td>40</td><td>23</td><td>8</td></tr></table>

在这种存储结构中,只要给出头指针,就可以按顺序

访问到表中所有的元素。因此，这种链式存储结构的特点是必须顺序访问表中元素。逻辑上的表示形式为

![](images/p01_8b6beba7547b2afe8d66120ea4aa62ca76f2d7078755b289988f252210a38cc4.jpg)

## 2. 高级语言中线性表链式存储结构的描述

在高级语言中,可以用指针类型构造的单链表来描述线性表的这种链式存储结构。

```c
typedef struct LNode {
ElemType data; // 数据域
struct LNode *next; // 指针域
```

```txt
} LNode, *LinkList;
```

空的单链表只包含一个头结点。

如果在某种高级语言中没有提供指针类型,则可以用记录数组来模拟单链表,称为静态链表。

为了操作方便,通常在第一个有效的数据元素前附加一个数据域为空的结点,称为头结点。下面是线性表（17，56，34，23，59，20）所对应的单链表的形式

![](images/p01_85425b67491c8351e8589ab3acb666faa137691152c79eb544a572f1998862d5.jpg)

![](images/p01_a2cbf18a8a3d6b6b42cf9698cd601491bd5680e4fb78c19519ba7d35c05bd36c.jpg)

3. 采用单链表结构的线性表基本操作的实现

GetElem(L, i, e) // 取第 i 个数据元素

ListInsert(&L, i, e) // 插入数据元素

ListDelete(&L, i, e) // 删除数据元素

ClearList(&L) // 重置线性表为空表

CreateList(&L, n) // 生成含 n 个数据元素的链表

1) 线性表的操作 GetElem(L, i, &e) 在单链表中的实现:

![](images/p01_a73e02aaf0f13ad547f39becc94782011d68de87212e9e592be0f889a9ee9c96.jpg)

//按位查找

```c
Status GetElem_L(LinkList L, int i, ElemType &e) {
    // L 是带头结点的链表的头指针，以 e 返回第 i 个元素
    p = L->next;    j = 1;    // p 指向第一个结点，j 为计数器
    while (p && j<i) { p = p->next;    ++j; }
    // 顺指针向后查找，直到 p 指向第 i 个元素
    // 或 p 为空
    if (!p || j>i)
    return ERROR;    // 第 i 个元素不存在
    e = p->data;    // 取得第 i 个元素
    return OK;
} // GetElem_L
算法时间复杂度为：O(ListLength(L))=O(n)
int LocateElem_L(LinkList L, ElemType e) {    // 按值查找
    LNode *p = L->next;
    int j = 1;
    while (p != NULL && p->data != e) {
    p = p->next;
```

```txt
p = L; j = 0;
while (p && j < i-1)
{ p = p->next; ++j; } // 寻找第 i-1 个结点
if (!p || j > i-1)
return ERROR; // i 大于表长或者小于 1
```

新东方在线

2) 线性表的操作 ListInsert(&L, i, e) 在单链表中的实现:

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
有序对 $&lt;\mathbf{a}_{i-1}, \mathbf{a}_i&gt;$
</div>

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
改变为 $&lt;\mathbf{a}_{i-1}, \mathbf{e}&gt;$ 和 $&lt;\mathbf{e}, \mathbf{a}_{i}&gt;$
</div>

![](images/p01_e2b351ec42c4a8a5ddba9f041f5ac27e2b8d78630d8dd23658f7f25ea0d3daa4.jpg)

因此，在单链表中第 i 个结点之前进行插入的基本操作为：

找到线性表中第i-1个结点，然后修改其指向后继的指针。

可见，在链表中插入结点只需要修改指针。但同时，若要在第 i 个结点之前插入元素，修改的是第 i-1 个结点的指针。

Status ListInsert\_L(LinkList L, int i, ElemType e) {

//L 为带头结点的单链表的头指针，本算法

// 在链表中第 i 个结点之前插入新的元素 e

新东方在线

```javascript
s = (LinkList)malloc(sizeof(LNode)); // 生成新结点
```

```txt
if (s = NULL) return ERROR;
```

```txt
s->data = e;
```

```txt
return OK;
```

```javascript
} // LinstInsert_L
```

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
算法的时间复杂度为： $O(ListLength(L))=O(n)$
</div>

```txt
s = (LinkList)malloc(sizeof(LNode));
```

```txt
if (s = NULL) return ERROR;
```

```txt
s->data = e;
```

```txt
s->next = p->next; p->next = s; // 插入
```

return OK;

![](images/p01_01da64775c67969212ec021739b08e68220e43839a6d4f9846c607fca042746e.jpg)

3) 线性表的操作 ListDelete(&L, i, &e)在链表中的实现：

在单链表中删除第 i 个结点的基本操作为：找到线性表中第 i-1 个结点，修改其指向后继的指针。

有序对 $\langle a_{i-1},a_{i}\rangle$ 和 $\langle a_{i},a_{i+1}\rangle$ 改变为 $\langle a_{i-1},a_{i+1}\rangle$

在单链表中删除第 i 个结点的基本操作为：找到线性表中第 i-1 个结点，修改其指向后继的指针。

```txt
return OK;
```

新东方在线

![](images/p01_d45be673aab4dc9be355253511bb8cb3972a8f8d176ca558a20d969ca9207d4a.jpg)

Status ListDelete\_L(LinkList L, int i, ElemType &e) {

// 删除以 L 为头指针(带头结点)的单链表中第 i 个结点

```javascript
p = L; j = 0;
```

```html
while (p->next && j < i-1)
```

{ p = p->next; ++j; } // 寻找第 i 个结点，

return ERROR; // 删除位置不合理

```txt
q = p->next; p->next = q->next; // 删除并释放结点
```

```javascript
e=q->data; delete(q);
```

```txt
} // ListDelete_L
```

算法的时间复杂度为： $\mathbf{O}(\text{ListLength}(\mathbf{L})) = \mathbf{O}(\mathbf{n})$

如何从线性表得到单链表？

链表是一个动态的结构，它不需要预分配空间，因此生成链表的过程是一个结点“逐个插入”的过程。

例如：逆位序输入 $\mathbf{n}$ 个数据元素的值，建立带头结点的单链表。

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$(a_{n}, a_{n-1}, \ldots, a_{1})$
</div>

新东方在线

操作步骤：

一、建立一个“空表”；

![](images/p01_f855061a12610fe57d83e870558fd7fa0c2babe9e2e7af2c0ed7e70cff24d7c0.jpg)

二、输入数据元素 $a_{n}$ ，建立结点并插入；

三、输入数据元素 $a_{n-1}$ ，建立结点并插入；

![](images/p01_799072a032fc78398c7caee5b996400f40b19b9557bc61361dcf9f437a42dae9.jpg)

四、以此类推，直至输入 $a_{1}$ 为止。

![](images/p01_5122ade9dd5559e3152cd8682f0db3d16779f34d18e7cb7f531f79cbc6b02f22.jpg)

单链表的建立（前插法或头插法）

![](images/p01_3c929493712e64837abbca6d7144607f26ea4fe59ed367168bb7fec285c36d06.jpg)

void CreateList\_L(LinkList &L, int n) {

// 逆序输入 n 个数据元素，建立带头结点的单链表

$L = (\text{LinkList})\text{malloc(sizeof(LNode))};$

L->next = NULL; // 先建立一个带头结点的空表

for (i = n; i > 0; --i) {

p = (LinkList)malloc(sizeof(LNode));

scanf(&p->data); // 输入元素值

p->next = L->next;

L->next = p; // 插入

} // CreateList\_L

算法的时间复杂度为： $O(ListLength(L))=O(n)$

单链表的建立（尾插法）

![](images/p01_20d188e698097f5f94b62eb312daec5eb0621fbac44a417af013b01355d3f86b.jpg)

void CreateList\_L(LinkList &L, int n) {

//正位序输入 n 个元素的值，建立带表头结点的单链表 L

L=new LNode; //头结点

L->next=NULL;

r=L; //尾指针 r 指向头结点

for(i=0;i<n;++i){

p=new LNode; //生成新结点

cin>>p->data; //输入元素值

p->next=NULL; r->next=p; //插入到表尾

//插入到表尾
//r 指向新的尾结点

算法的时间复杂度为： $\mathbf{O}(\text{ListLength}(\mathbf{L})) = \mathbf{O}(\mathbf{n})$

## 单链表的优缺点（与顺序表对比）

优点：

1. 插入/删除效率高：不需要移动元素；

2. 空间灵活：不需要预分配空间；

3. 容量易扩充：可无限添加结点（理论上）。

缺点：

1. 顺序存取：不能随机访问；

2. 存储密度低：每个结点有指针域，额外开销；

3. 实现复杂：指针操作容易出错。

## 2.3.2. 循环链表

最后一个结点的指针域的指针又指回第一个结点的链表

![](images/p01_40f2e8357d5ce0371f07cca8e6bee18ad0ad19e71cc6a2294e60eddba0bdba76.jpg)

和单链表的差别仅在于，判别链表中最后一个结点的条件不再是“后继是否为空”，而是“后继是否为头结点”。

表尾结点的(next != NULL)

判空条件：

带头结点的单循环链表（L->next=L）

单链表是空表时(L->next == NULL)

遍历终止：

p 回到头结点时遍历结束 while (p != L)

单链表是 while (p != NULL))

如遍历打印单循环链表：

LNode \*p = L->next; // 从第一个数据结点开始

```txt
while (p != L) { // 没回到头结点，继续
    printf("%d ", p->data);
    p = p->next; }
```

新东方在线

## 约瑟夫 Josephus 环问题

在罗马人占领乔塔帕特后，39个犹太人与Josephus及他的朋友躲到一个洞中39个犹太人决定宁愿死也不要被敌人抓到，于是决定了一个自杀方式41个人排成一个圆圈，由第1个人开始报数，每报数到第3人该人就必须自杀，然后再由下一个重新报数，直到所有人都自杀身亡为止然而Josephus和他的朋友并不想遵从，Josephus要他的朋友先假装遵从，他将朋友与自己安排在第16个与第31个位置，于是逃过了这场死亡游戏

![](images/p01_a41d5fb2f8509ae06a3243ae4788fce501137f590bc463337d3d5fa42a5c72f9.jpg)

![](images/p01_3ae3b217b5009217d14d960f2ad142b69c82c1dd499f7d9ff109ca2b90a88720.jpg)

## 约瑟夫问题

![](images/p01_dcab2aba6f885df15708fc1e02dd813ed6aa0b8201500d66f79c8c4a3e00a096.jpg)

Firster(); //检验指针指向第一个结点
for (int i = 0; i < n-1; i++) { //执行 n-1 次

for ( int j = 0; j < m - 1; j++) Next ();

//循环 m-1 次使 current 指向被删除结点

## 2.3.3. 双向链表

单链表中只有后继指针，从某个结点出发只能访问到其后续结点。在双向链表中，不仅有指向后续结点的指针，同时也提供指向前驱结点的指针。

struct DuLNode \*next; //指向后继的指针域

} DuLNode, \*DuLinkList;

![](images/p01_0fc5d25b73a51d518e8afbbb57babd9e6f2cad81f2db2110a2a126c316d3caab.jpg)

判空条件：

头结点的前驱后继都是头结点（L->next = L && L->prior = L）

任意结点 $\mathbf{p}$ 的前驱和后继：

$$
\mathrm{p} - > \text { prior } - > \text { next } = \mathrm{p}, \quad \mathrm{p} - > \text { next } - > \text { prior } = \mathrm{p})
$$

双向链表的操作特点：

“查询” 和单链表相同

“插入”和“删除”时需要同时修改两个方向上的指针（建议画图理解）。

![](images/p01_9a24a15ab36ee7779d1e15edd2f8a9901c078c2fd54e7126e2329cefc92bab69.jpg)

$$
\mathrm{s} - > \text { next } = \mathrm{p} - > \text { next }; \quad \mathrm{p} - > \text { next } = \mathrm{s};
$$

$$
\underline {{\mathrm{s} - > \text { next } - > \text { prior } = \mathrm{s}}}; \quad \underline {{\mathrm{s} - > \text { prior } = \mathrm{p}}};
$$

Status DuListInsert\_L(DuLinkList L, int i, ElemType e) {

//L 为带头结点的双向链表的头指针，本算法

// 在链表中第 i 个结点之前插入新的元素 e

$$
\mathrm{p} = \mathrm{L}; \quad \mathrm{j} = 0;
$$

$$
\text { while } (p - > \text { next }! = L \& \& j <   i - 1)
$$

{ p = p->next; ++j; } // 寻找第 i-1 个结点

if (j!=i-1) return ERROR; // i 大于表长或者小于 1

s = (DuLinkList)malloc(sizeof(DuLNode)); // 生成新结点

if (s = NULL) return ERROR;

```txt
s->data = e; s->next=p->next; s->prior=p;
```

```txt
p->next ->prior=s; p->next = s; // 插入
```

```txt
return OK;
```

```txt
} // DuListInsert_L
```

算法的时间复杂度为：未知结点O（n）；已知结点O（1）

![](images/p01_744a82afded8dec83e15c6ff72024f91d1fdd88d37570834ecd3529f0fb9f4e4.jpg)

$$
\mathbf {p} - > \text { next } = \mathbf {p} - > \text { next } - > \text { next };
$$

$$
\mathbf {p} - > \text { next } - > \text { prior } = \mathbf {p};
$$

Status DuListDeletet\_L(DuLinkList L, DuLNode \*p) {

//L 为带头结点的双向链表的头指针，本算法

// 在链表中删除 P 结点

if (p == L) return ERROR; // 不能删除头结点

```txt
p->prior->next = p->next;
```

p->next->prior = p->prior;

free(p);

```txt
return OK;
```

```txt
} // DuListDeletet_L
```

算法的时间复杂度为：未知结点O（n）；已知结点O（1）

## 双链表的优缺点

## 优点：

1. 查找前驱方便：O(1)；

2. 遍历灵活：可向前遍历，也可向后遍历。

缺点：

1. 存储密度更低：每个结点有两个指针域，额外开销更大；

2. 插入删除更复杂：需要修改两个指针域，容易出错（断链）。

## 2.4 线性表的应用

问题描述1:

假设利用两个线性表 La 和 Lb 分别表示两个集合 A 和 B, 现要求一个新的集合 C=A∪B

问题描述 2:

已知线性表 La 和 Lb 中的数据元素按值非递减有序排列,现要求将 La 和 Lb 归并为一个新的线性表 Lc,且 Lc 中的数据元素仍按值非递减有序排列。

## 有序链表合并——重点掌握

1. 将这两个有序链表合并成一个有序的单链表。

2. 表中允许有重复的数据。

3. 要求结果链表仍使用原来两个链表的存储空间，不另外占用其它的存储空间。

![](images/p01_fa75596bdb90b5c4f82c036a869d62462c9ac27c94e671a344d7c85b48b3018e.jpg)

## 1.Lc指向La

2. 依次从 La 或 Lb 中 “摘取” 元素值较小的结点插入到 Lc 表的最后，直至其中一个表变空为止。

3. 继续将 La 或 Lb 其中一个表的剩余结点插入在 Lc 表的最后。

4. 释放 Lb 表的表头结点

有序链表合并（初始化）

![](images/p01_116b05aec60071b9693fbc29ea1dd237f22181d44412bb1c224e5d910aa9b8ee.jpg)

有序链表合并(pa->data <=pb->data)

![](images/p01_3a920f4267193c7169cf83c298ca88c52cad733fe1b1b03b38b0bf9b29585038.jpg)

有序链表合并(pa->data <=pb->data)

![](images/p01_71dd01f002773f91df11bad38ab3eac556cf4c01cf7089b1821048de06efe3b0.jpg)

有序链表合并(pa->data <=pb->data)

![](images/p01_dc65ace3c9e383815c206fcc76e869ac0ce82ef7c49404a4fec17e711cdd2848.jpg)

有序链表合并(pa->data >pb->data)

![](images/p01_13c964c25caf6337254a7a39b15a1f6de92c674f7a6696f8a0970d6ad38760c6.jpg)

有序链表合并(pa->data>pb->data)

![](images/p01_e7aa3ba7513724996dfac88abb27bfc905f8c304eae7965abe7207dc962980e6.jpg)

有序链表合并(pa->data>pb->data)

![](images/p01_88167f7c4e73eb24f1669ae50c6e2427c271747c1d433e43549a3ec0f6a02f2c.jpg)

有序链表合并

![](images/p01_b5b67fecdbb7a921095d8e86c3d5050ad8a418243c897ea97657fc9b7b24f16d.jpg)

有序链表合并

![](images/p01_6f936428f733cdeca2c2ef237a084629e5ad7f3a7e462779deaedb46421ebfdc.jpg)

【算法描述】一有序的链表合并

void MergeList\_L(LinkList &La, LinkList &Lb, LinkList &Lc) {

pa=La->next; pb=Lb->next;

pc=Lc=La; //用 La 的头结点作为 Lc 的头结点

while(pa && pb){

if(pa->data<=pb->data){pc->next=pa;pc=pa;pa=pa->next;}

else{pc->next=pb; pc=pb; pb=pb->next;}

pc->next=pa?pa: pb; //插入剩余段

delete Lb;} //释放Lb的头结点

$\mathrm{T(n) = O(m + n)}$ ，（ $\mathrm{m = ListLength(La)}$ 、 $\mathbf{n} =$ ListLength(Lb）为La/Lb长度）

$\mathrm{S(n) = O(1)}$

```c
void MergeList_L(LinkList &La, LinkList &Lb, LinkList &Lc) {
    pa = La->next; pb = Lb->next;
    pc = Lc = La; // 用 La 的头结点作为 Lc 的头结点
    while (pa && pb) {
    if (pa->data <= pb->data) { pc->next = pa; pc = pa; pa->next; }
    else { pc->next = pb; pc = pb; pb = pb->next; }
    pc->next = pa ? pa : pb; // 插入剩余段
    delete Lb; // 释放 Lb 的头结点
    else if (pa->data == pb->data) {
    temp = pb; // 记录重复节点
    pb = pb->next; // pb 后移
    delete temp; // 释放重复节点
    }
```

思考1：要求合并后的表无重复数据，如何实现？

![](images/p01_490983cb77dcba62312fbc7f2c2d0863ffc89658d379d0bce4d44a3c662db39a.jpg)

提示：要单独考虑

【算法描述】一有序的链表合并

## 思考2:

将两个非递减的有序链表合并为一个非递增的有序链表，如何实现？

要求结果链表仍使用原来两个链表的存储空间，不另外占用其它的存储空间。

表中允许有重复的数据。

## 【算法步骤】

## (1) Lc 指向 La

（2）依次从La或Lb中“摘取”元素值较小的结点插入到Lc表的表头结点之后，直至其中一个表变空为止

（3）继续将La或Lb其中一个表的剩余结点插入在Lc表的表头结点之后

(4) 释放 Lb 表的表头结点

```c
void MergeList_L_Descending(LinkList &La, LinkList &Lb, LinkList &Lc) {
    LNode *pa = La->next;
    LNode *pb = Lb->next;
    Lc = pc = La;
    pc->next = NULL; // 初始化 Lc 为仅含头结点的空表（关键步骤）
    LNode *temp; // 保存待插入节点的后续节点
    while (pa && pb) {
    if (pa->data <= pb->data) { // 取较小节点，头插
    temp = pa->next; // 保存 pa 的后续节点，避免 La 断链
    pa->next = pc->next; // 新节点的 next 指向原头结点后的节点
    pc->next = pa; // 头结点的 next 指向新节点（头插完成）
    pa = temp; // pa 移动到原后续节点
    } else { // 取 pb 节点，头插
    temp = pb->next;
    pb->next = pc->next;
    pc->next = pb;
    pb = temp;
    }
}
```

新东方在线

// 剩余节点头插接入

```txt
while (pa) {
    temp = pa->next;
    pa->next = pc->next;
    pc->next = pa;
    pa = temp;
}
while (pb) {
    temp = pb->next;
    pb->next = pc->next;
    pc->next = pb;
    pb = temp;
}
delete Lb; // 释放 Lb 头结点
```

时间复杂度仍为 $\mathbf{O}(\mathbf{m} + \mathbf{n})$ ，空间复杂度O(1)

## 本章学习要点

掌握线性表的逻辑结构特性是数据元素之间存在着线性关系，在计算机中表示这种关系的两类不同的存储结构是顺序存储结构（顺序表）和链式存储结构（链表）。

2. 熟练掌握这两类存储结构的描述方法，掌握链表中的头结点、头指针和首元结点的区别及循环链表、双向链表的特点等。

3. 熟练掌握顺序表的查找、插入和删除算法

4. 熟练掌握链表的查找、插入和删除算法

5.能够从时间和空间复杂度的角度比较两种存储结构的不同特点及其适用场合

## 新东方在线

<table><tr><td colspan="2"></td><td>顺序表</td><td>链表</td></tr><tr><td rowspan="2">空间</td><td>存储空间</td><td>预先分配,会导致空间闲置或溢出现象</td><td>动态分配,不会出现闲置或溢出现象</td></tr><tr><td>存储密度</td><td>不用为表示结点间的逻辑关系而增加额外的存储开销,存储密度等于1</td><td>需要借助指针来体现元素间的逻辑关系,存储密度小于1</td></tr><tr><td rowspan="2">时间</td><td>存取元素</td><td>随机存取,时间复杂度为O(1)</td><td>顺序存取,时间复杂度为O(n)</td></tr><tr><td>插入、删除</td><td>平均移动约表中一半元素,时间复杂度为O(n)</td><td>不需移动元素,确定插入、删除位置后,时间复杂度为O(1)</td></tr><tr><td colspan="2">适用情况</td><td>1 表长变化不大,且能事先确定变化的范围2 很少进行插入或删除操作,经常按元素序号访问数据元素</td><td>1 长度变化较大2 频繁进行插入或删除操作</td></tr></table>

3.1 考纲分析
3.2 栈
3.3 队列
3.4 栈和队列的应用
3.5 栈与递归的实现

栈
● 栈的基本概念与特性
● 栈的存储结构
顺序栈
链式栈
● 栈的基本操作

队列
● 队列的基本概念与特性
● 队列的存储结构
顺序队列
链式队列
● 队列的基本操作

栈与队列的应用

## 第三章 栈和队列

## 3.1 考纲分析

## 重点

√ 栈与队列的特性与应用

√ 栈与队列的基本操作

栈和队列都属于线性结构,但是是操作受到限制的线性结构。

它们的操作集合是线性表操作集合的子集。

栈和队列在程序设计中被广泛应用，是两种重要的结构类型。

线性表 栈 队列

Insert(L, i, x) Insert(S, n+1, x) Insert(Q, n+1, x)

Delete(L, i) Delete(S, n) Delete(Q, 1)

$1 \leqslant i \leqslant n$

## 3.2 栈

1. 栈的逻辑结构

栈：是限定仅在表尾进行插入或删除操作的线性表

栈顶：表尾端（允许插入和删除操作的一端）称为栈顶

栈底：表头端称为栈底。

空栈：栈顶和栈底重合时，栈中无元素。

栈的操作特性：后进先出（LIFO）

新东方在线

![](images/p01_97eb91edc3426b3af44a9725b1e0d2efcb6172a82d999e0953e88f1bcb105c54.jpg)

![](images/p01_e6af25d36df4256310da824c122993d6353d712e7210fa27ba3213a32ad4fa7c.jpg)

例题3-1:

已知一个栈的进栈序列是 $1,2,3,\cdots,n$ ，其输出序列为 $P_{1},P_{2},P_{3},\cdots,P_{m}$ ，若 $p_{1}=3$ ，则 $P_{2}$ 为( )。
A. 2或4,5, $\cdots$ ,n都有可能
B. 可能是1
C. 一定是2
D. 只可能是2或4

答案：A

## 1. 抽象数据类型栈的定义

ADT Stack {

数据对象：

$$
\mathrm{D} = \left\{\mathrm{a} _ {\mathrm{i}} \mid \mathrm{a} _ {\mathrm{i}} \in \text { ElemSet }, \mathrm{i} = 1, 2,..., \mathrm{n}, \quad \mathrm{n} \geq 0 \right\}
$$

数据关系：

$$
\mathrm{R} 1 = \{\langle a _ {i - 1}, a _ {i} \rangle | a _ {i - 1}, a _ {i} \in D, i = 2,..., n \}
$$

约定 $a_{n}$ 端为栈顶， $a_{1}$ 端为栈底。

基本操作：

} ADT Stack

## 2. 栈的基本操作

InitStack(&S) 操作结果：构造一个空栈 S。

DestroyStack(&S) 初始条件：栈 S 已存在. 操作结果：栈 S 被销毁.

StackEmpty(S) 初始条件：栈 S 已存在。操作结果：若栈 S 为空栈，则返回 TRUE，

否则FALSE

StackLength(S) 初始条件：栈 S 已存在。操作结果：返回 S 的元素个数，即栈的长度。

GetTop(S, &e) 初始条件：栈 S 已存在且非空。操作结果：用 e 返回 S 的栈顶元素。

ClearStack(&S) 初始条件：栈 S 已存在. 操作结果：将 S 清为空栈.

Push(&S, e) 初始条件：栈 S 已存在。操作结果：插入元素 e 为新的栈顶元素。

Pop(&S, &e) 初始条件：栈 S 已存在且非空。操作结果：删除 S 的栈顶元素，并用 e 返回其值。

NOTE: 上面的基本操作,无论是定义成函数还是过程,都只是一种形式定义,其实现依赖于栈所采用的存储结构。

## 3. 栈的顺序存储结构

栈的顺序存储结构是，使用一组地址连续的存储单元依次存放自栈底到栈顶的数据元素，同时设指针指示栈顶元素的当前位置。

在高级语言中,通常用数组类型来描述顺序存储结构的栈

#define STACK\_INIT\_SIZE 100 //栈存储空间初始分配量

#define STACKINCREMENT 10 //栈存储空间分配增量

typedef struct {

SElemType \*base; //栈底指针，构造之前和销毁之后 base=NULL

SElemType \*top; //栈顶指针，指向位置

int stacksize; // 当前已分配的存储空间（元素个数），以元素为单位。

}SqStack;

\- 空栈时：top = base（指针相等）；

\- 入栈时：\*top++ = e（先存元素，再移动指针）；

\- 出栈时： $\mathrm{e} = *(-\mathrm{top})$ （先移动指针，再取元素）；

\- 栈中元素个数：top-base（因为地址连续，指针相减得元素个数）。

---

<!-- 分块 02: p59-116 -->

下面是顺序存储结构的栈的基本操作的实现：

1). InitStack(&S) : 初始化操作,构造一个空栈;

核心：给数组分配空间，设置 top=base

Status InitStack(SqStack &S) { //构造一个空栈 S

S.base=(SElemType \*)malloc(STACK\_INIT\_SIZE\*sizeof(SElemType));

if(S.base==NULL) return ERROR; // 存储分配失败

S.top=S.base; // 空栈

S.stacksize=STACK\_INIT\_SIZE; // 初始化容量

return OK;

}//InitStack;

2). GetTop(S, &e) : 返回栈顶元素（不删除，只取值）。

核心：先判空，再取 top-1 位置的元素

Status GetTop( SqStack S,SElemType &e) {

if(S.top = S.base) return ERROR; //若栈不空，则用 e 返回栈顶元素，

并返回 OK, 否则，返回 ERROR;

e=\*(S.top-1); // top 指向栈顶下一个位置，所以要减 1

return OK;

} // GetTop;

3). Push(&S, e) : 进栈操作 把元素 e 插进栈 S 的栈顶位置

核心：先判满，满则扩容，再存元素，最后 top++

Status Push(SqStack &S, SElemType e) {//插入元素 e 为新的栈顶

if (S.top-S.base>=S.stacksize) { // 栈满判断（top-base == stacksize），追加存储空间

S.base=(SElemType \*)realloc(S.base, (S.stacksize+

```javascript
4). Pop(&S, &e) 出栈操作，若栈不空，删除 S 的栈顶元素，并用 e 返回其值。
核心：先判空，再移动 top 指针，再取元素
Status Pop(SqStack &S, SElemType &e) {
    if(S.top == S.base) return (ERROR); // 栈空，返回错误
    e = * (--S.top); // 若栈不空, 删除栈顶, 用 e 返回值（先移动指针，再取元素）
    return (OK);
} // Pop
```

```txt
STACKINCREMENT)*sizeof(SElemType));
if(!S.base) exit(OVERFLOW); //存储分配失败
S.top = S.base + S.stacksize; // 修正 top 指针
S.stacksize += STACKINCREMENT; //更新栈的总容量
}
*S.top++=e; //先存元素,再移动指针
return(OK);
*Push
```

DestroyStack(&S) 初始条件：栈 S 已存在. 操作结果：栈 S 被销毁.

StackEmpty(S) 初始条件：栈 S 已存在。操作结果：若栈 S 为空栈，则返回 TRUE，否则 FALSE（判空）

StackLength(S) 初始条件：栈 S 已存在。操作结果：返回 S 的元素个数，即栈的长度。

ClearStack(&S) 初始条件：栈 S 已存在. 操作结果：将 S 清为空栈.

优点：存储密度高，时间复杂度O(1)

缺点：预分配存储空间（溢出或浪费）

## 4. 栈的链式存储结构（链栈）

链式存储结构的栈在高级语言中可以描述成单链表。把单链表作为栈使用时,把链表的表头位置作为栈的栈顶,并且不设头结点。

下面是链栈操作示意图：

![](images/p02_f35d18f1c6c83b4b933452b2f1cb8a00a947326c7d680301098f93047f8cba5e.jpg)

核心：没有头结点，表头作栈顶，入栈头插法，出栈删表头

其结构描述如下：

```c
typedef struct LNode {
    ElemType data;
    // 数据域
    struct LNode *next;
    // 指针域
} LNode, *LinkList;
typedef LinkList Lstack;
```

```txt
1). InitStack(&S) : 初始化操作,构造一个空栈
Status InitStack(Lstack &S) { //构造一个空栈 S
    S=NULL;
    return OK;
} // InitStack;
```

```txt
return OK;
```

2). GetTop(S, &e) : 返回栈顶元素。

Status GetTop( Lstack S, ElemType &e) {

if (S==NULL) return ERROR; //先判空，若栈不空，则用 e 返回栈顶元素，并

返回 OK, // 否则，返回 ERROR;

e=S->data; // 栈顶是表头，直接取数据

```rust
} // GetTop;
```

3). Push(&S, e) : 进栈操作 把元素 e 插进栈 S 的栈顶位置（头插）

Status Push(Lstack &S, ElemType e) {//插入元素 e 为新的栈顶

P=(Lstack)malloc(sizeof(LNode)); // 分配新结点（malloc 的使用）

if (P==NULL) exit(OVERFLOW); //存储分配失败

//头插法的核心步骤

P->data=e; // 存元素

P->next=S; // 新结点指向原栈顶（头插法核心）

S=P; // S 指向新结点，成为新栈顶

```lua
return(OK);
```

}//Push

4). Pop(&S, &e) 出栈操作，若栈不空，删除 S 的栈顶元素，并用 e 返回其值。

Status Pop(Lstack &S, ElemType &e) {

//若栈不空,删除栈顶,用 e 返回值,返回 OK,

if(S = NULL) return (ERROR); // 判空，栈空不能出栈

e=S->data; // 取栈顶数据

p=S; // 保存原栈顶结点地址

S=S->next; // 栈顶指针下移

free(p); // 释放原栈顶结点

return(OK);

} //Pop

优点：动态分配存储空间，时间复杂度 O(1)

缺点：存储密度低（指针）

<table><tr><td>对比维度</td><td>顺序栈</td><td>链栈</td></tr><tr><td>存储方式</td><td>连续存储空间(数组)</td><td>离散存储空间(链表)</td></tr><tr><td>栈满条件</td><td>top - base == stacksize</td><td>无(动态扩容)</td></tr><tr><td>栈空条件</td><td>top == base</td><td>S == NULL</td></tr><tr><td>时间复杂度</td><td>入栈/出栈 O(1)(扩容 O(n))</td><td>入栈/出栈 O(1)</td></tr><tr><td>空间复杂度</td><td>预分配,可能浪费空间</td><td>按需分配,无浪费</td></tr><tr><td>适用场景</td><td>元素个数已知,操作频繁</td><td>元素个数不确定,避免溢出</td></tr></table>

## 3.3 队列

## 队列的逻辑结构

队列：是限定仅在表的一端进行插入，而在另一端进行删除的线性表.

队头：允许删除的一端称为队头

队尾：允许插入的一端称为队尾

队列的操作特性：先进先出(FIFO)

## 抽象数据类型队列的定义

## ADT Queue {

数据对象：

$$
\mathrm{D} = \{\mathrm{a} _ {\mathrm{i}} \mid \mathrm{a} _ {\mathrm{i}} \in \text { ElemSet }, \mathrm{i} = 1, 2,..., \mathrm{n}, \mathrm{n} \geq 0 \}
$$

数据关系：

$$
\mathrm{R1} = \{\langle a _ {i - 1}, a _ {i} \rangle | a _ {i - 1}, a _ {i} \in D, i = 2,..., n \}
$$

约定其中 a1 端为队列头，an 端为队列尾基本操作：

} ADT Queue

## 队列的基本操作

1) InitQueue(&Q) 操作结果：构造一个空队列 Q。

2) DestroyQueue(&Q) 初始条件：队列 Q 已存在。操作结果：队列 Q 被销毁，不再存在。

3) QueueEmpty(Q) 初始条件：队列 Q 已存在。操作结果：若 Q 为空队列，则返回 TRUE，否则返回 FALSE（判空）。

4) QueueLength(Q) 初始条件：队列 Q 已存在。操作结果：返回 Q 的元素个数，即队列的长度。

5) GetHead(Q, &e) 初始条件：Q 为非空队列。操作结果：用 e 返回 Q 的队头元素。

6) ClearQueue(&Q) 初始条件：队列 Q 已存在。操作结果：将 Q 清为空队列。

7) EnQueue(&Q, e) 初始条件：队列 Q 已存在。操作结果：插入元素 e 为 Q 的新的队尾元素。

8) DeQueue(&Q, &e) 初始条件：Q 为非空队列。操作结果：删除 Q 的队头元素，并用 e 返回其值。

9) QueueTravers(Q, visit(): 遍历队列

## 3.3.1 链队列一队列的链式表示与实现

用链表表示的队列称为链队列，链队列需要两个指针分别指向队头与队尾，链式存储结构的队列可以用带头结点的单链表来描述：

typedef struct QNode { // 结点类型

QElemType data;

struct QNode \*next;

![](images/p02_8863f49d269fddb4311bc0f87aa9e99cf21120aca18ce2b1c56101e169008bb9.jpg)

} QNode, \*QueuePtr;

typedef struct { // 链队列类型

QueuePtr front; // 队头指针

QueuePtr rear; // 队尾指针

} LinkQueue;

Q.front

Q.rear

![](images/p02_1a7abd9f7d89c2e6b2ac8a857375f8e4cfef77ff8b789d271965fae917466dcd.jpg)

## 链队列特点：

-空队列条件：front＝rear;

-队头元素：front->next->data;

-入队：队尾结点的 next 指向新结点，rear 指向新结点；

\- 出队：删除 front->next 结点，若删除后队空（front->next == NULL），则 rear = front。

下面是链式存储结构的队列的基本操作的实现：

1) InitQueue(&Q) 操作结果：构造一个空队列 Q。

Status InitQueue (LinkQueue &Q) {

//构造一个空队列Q

Q.front = Q.rear = (QueuePtr)malloc(sizeof(QNode));

新东方在线

if (!Q.front) exit (OVERFLOW); //存储分配失败

```txt
Q.front->next = NULL;
```

return OK;

Status EnQueue(LinkQueue &Q, QElemType e) {

// 插入元素 e 为 Q 的新的队尾元素

p = (QueuePtr)malloc(sizeof(QNode)); // 分配地址空间，与初始化一致；

if (!p) exit (OVERFLOW); //存储分配失败

p->data = e; p->next = NULL; //新结点为队尾，next为空

Q.rear->next = p;

Q.rear = p; // 原队尾结点指向新结点,更新队尾指针

return OK;

}

![](images/p02_1b9c02d467f072bde02e2ea7a9c4c1736d6d601b4422822b78dbaf98361fc172.jpg)

Status DeQueue (LinkQueue &Q, QElemType &e) {

// 若队列不空，则删除 Q 的队头元素，

//用 e 返回其值，并返回 OK；否则返回 ERROR

if (Q.front = Q.rear) return ERROR; //判空

p = Q.front->next; e = p->data; // p 指向队头结点,取队头数据

Q.front->next = p->next; // 头结点指向新队头

if (Q.rear = p) Q.rear = Q.front; // 若删除后队空，更新 rear

free (p);

}

## 3.4.3 循环队列一队列的顺序表示与实现

队列的顺序存储结构中，需要附设两个指针 front 和 rear 分别指向队列的头与队列的尾，为了在 C 语言中描述方便，初始化建立队列时，令 front=rear=0；每当插入新元素时，尾指针增 1，每当删除队列头元素时，头指针增 1，因此，队列头指针始终指向队列头元素，而队列尾指针始终指向队列尾元素的下一个位置。

![](images/p02_0dc0ca12382acf8ef83a31152681f24b01d3959020f3a0af61a69fcbb80df6f4.jpg)  
队列的顺序存储实现存在假溢出现象。

## 3.4.3 循环队列一队列的顺序表示与实现

顺序存储结构的队列存在假溢出问题, 可用循环队列来解决.

所谓循环队列,即仍然用一维数组来描述顺序存储结构的队列.只不过假设把数组的第一个单元看作是最后一个单元的后继,使数组首尾相接.下面是循环队列的操作示意图:

![](images/p02_44ae28712c39c37b86d34477c2c564e8d588a40507c0bccf372a993e48806984.jpg)

为了能够简单地区分队列满和空的两种状态,当队列中仍存在一个空单元时,认为队列已处于满状态.

![](images/p02_cf2ddf67b0302dd13d64138fbb7fd62af9e094d4d3db2fe1d6d7bd28fb4181a2.jpg)

新东方在线

![](images/p02_373e50f7be871f6278b7641c44b8f7cdceea0b2b66cb2c11ad2ab54f72f70e17.jpg)

![](images/p02_524074e503a566a1228970b28338c5161d4280cccc53f1f8b6b168c0d6aaea50.jpg)

循环队列特点：

1. 判空条件：front = rear（和顺序队列一致）；

2. 判满条件： $(\text{rear} + 1)\% \text{ MAXQSIZE} = \text{front}$ （留一个空单元区分空和满）；

3. 队列长度计算：(rear - front + MAXQSIZE) % MAXQSIZE（避免 rear < front 时出现负数）。

![](images/p02_dce64bacfc29048e5d35a14f6638a1a4216bdc6e06e2cd7a79727f3e3fc7b6f0.jpg)

“设循环队列的最大长度为8，front=3，rear=1，则队列中的元素个数是？”

答案： $(1-3+8)\%8=6$ （元素为索引3、4、5、6、7、0）

下面是循环队列的结构描述：

#define MAXQSIZE 100 //最大队列长度

typedef struct {

QElemType \*base; // 初始化的动态分配存储空间

int front; // 头指针，若队列不空，指向队列头元素

int rear; //尾指针,若队列不空,指向队列尾元素的下一个位置

} SqQueue;

1) Status InitQueue (SqQueue &Q){ // 构造一个空循环队列 Q

if(!Q.base) exit(OVERFLOW); //存储分配失败

```txt
return OK;
```

新东方在线

```javascript
Q.front=Q.rear=0; //初始化条件
```

```txt
2) int QueueLength(SqQueue Q) {
```

//返回 Q 的元素个数，即队列的长度。

return (Q.rear-Q.front+MAXQSIZE)%MAXQSIZE; //（计算公式务必记牢）

```txt
3) EnQueue(SqQueue &Q, QElemType e): 入队列操作
Status EnQueue(SqQueue &Q, QElemType e){
    // 插入元素 e 为 Q 的新的队尾元素
    if ((Q.rear + 1) % MAXQSIZE == Q.front) // 判满条件
    return ERROR;
    Q.base[Q.rear] = e; // 存入元素
    Q.rear = (Q.rear + 1) % MAXQSIZE; // 队尾指针后移（环形），重点
    return OK;
}
```

在此种结构中，求某个指针所指单元的下一个单元的计算方法为： $(\mathrm{rear} + 1)\%$ maxsize;

```txt
4) DeQueue(SqQueue &Q, QElemType &e): 出队列操作
Status DeQueue(SqQueue &Q, QElemType &e){
    //若队列不空，则删除 Q 的队头元素，
    //用 e 返回其值，并返回 OK；否则返回 ERROR
    if(Q.front == Q.rear) return ERROR;
    e = Q.base[Q.front];
}
```

Q.front = (Q.front + 1) % MAXQSIZE;

return OK;

在此种结构中，求某个指针所指单元的下一个单元的计算方法为： $(front+1)\%$ maxsize;

<table><tr><td>对比维度</td><td>循环队列</td><td>链队列</td></tr><tr><td>存储方式</td><td>连续存储空间(数组)</td><td>离散存储空间(链表)</td></tr><tr><td>判满条件</td><td>(rear+1)%MAXQSIZE == front</td><td>无(动态扩容)</td></tr><tr><td>判空条件</td><td>front == rear</td><td>front == rear</td></tr><tr><td>长度计算</td><td>(rear-front+MAXQSIZE)%MAXQSIZE(O(1))</td><td>遍历链表(O(n))或增设length字段</td></tr><tr><td>时间复杂度</td><td>入队/出队 O(1)</td><td>入队/出队 O(1)</td></tr><tr><td>空间复杂度</td><td>预分配,留一个空单元</td><td>按需分配,无浪费</td></tr><tr><td>适用场景</td><td>元素个数固定,操作频繁</td><td>元素个数不确定,无需预分配</td></tr></table>

## 3.4 栈和队列的应用

## 例一、数制转换

算法基本原理：除基取余法 $\mathrm{N} = (\mathrm{N}$ divd） $\times \mathrm{d} + \mathrm{N}$ modd

求：十进制数 10 转换成二进制数

1. 确定 “基”（转换目标进制的基数）：二进制基为 2，十六进制基为 16（注意：十六进制的余数可能是 0-15，其中 10-15 要对应转换成 A-F）；

2. 初始化一个空栈，用来存储每次得到的余数；

3. 用原始十进制数除以 “基”，得到商和余数；

4. 把余数入栈（这里要注意：余数必须是非负的，比如遇到负数转换，先处理绝对值，最后再补符号）；

5. 把商作为新的被除数，重复第三步和第四步，直到商为 0 为止；

6. 依次将栈中的余数出栈，拼接起来就是目标进制的数。

例如： $(1348)_{10}=(2504)_{8}$ ，其运算过程如下：

<table><tr><td></td><td>N</td><td>N div 8</td><td>N mod 8</td></tr><tr><td rowspan="4">计算顺序</td><td>1348</td><td>168</td><td>4</td></tr><tr><td>168</td><td>21</td><td>0</td></tr><tr><td>21</td><td>2</td><td>5</td></tr><tr><td>2</td><td>0</td><td>2</td></tr></table>

1. 确定 “基”（转换目标进制的基数）：转二进制基为 2，八进制基为 8，十六进制基为 16（注意：十六进制的余数可能是 0-15，其中 10-15 要对应转换成 A-F）；

2. 初始化一个空栈，用来存储每次得到的余数；

3. 用原始十进制数除以 “基”，得到商和余数；

4. 把余数入栈（这里要注意：余数必须是非负的，比如遇到负数转换，先处理绝对值，最后再补符号）；

5. 把商作为新的被除数，重复第三步和第四步，直到商为 0 为止；

6. 依次将栈中的余数出栈，拼接起来就是目标进制的数。

```txt
void conversion () {
    InitStack(S);
    scanf("%d", N);
    while (N != 0) { // 循环除法
    Push(S, N % 8);
    N = N / 8;
}
```

```txt
while (!StackEmpty(S)) { // 栈空判断
    Pop(S, e);
    printf("%d", e);
    }
} // conversion
```

## 例二、括号匹配的检验

假设在表达式中

（[]()）或[（[][]）]等为正确的格式，

[（）]或（[（））或(()]）

均为不正确的格式。

则检验括号是否匹配的方法可用

“期待的急迫程度”这个概念来描述。

分析可能出现的不匹配的情况：

● 到来的右括号非是所“期待”的;

● 到来的是 “不速之客”；

● 直到结束，也没有到来所“期待”的括号；

例 1: 考虑下列括号序列:

```txt
[ ( [ ] [ ] ) ]
1 2 3 4 5 6 7 8
```

算法的设计思想：

1）凡出现左括号，则进栈；

2）凡出现右括号，首先检查栈是否空

若栈空，则表明该“右括号”多余

否则和栈顶元素比较，若相匹配，则“左括号出栈”

否则表明不匹配

3）表达式检验结束时，

若栈空，则表明表达式中匹配正确

否则表明“左括号”有余

三种不匹配情况：

1. 右括号非期待：如“[（）”，栈顶是(，右括号是]；

2. 右括号多余：如“()”；

3. 左括号多余：如“（）”。

例 2：假设算术表达式中可包括三种括号， $(),[],\{\}$ ，可按任意次序嵌套使用，判别给定表达式中所含括号是否是配对出现的算法。

```txt
Status match() {
    InitStack(S);
    while((c=getchar())!='\n') // 读取表达式直到换行符
    if(In(c,force([{}]) Push(S, c); // 判断是否为括号字符，左括号入栈
    else if(In(c,force[i]]) { // 右括号
    if (StackEmpty(S)) return(ERROR); // 右括号多余
    else { Pop(S, a); // 弹出栈顶左括号
    if(!comp(a, c)) return(ERROR); // 括号不匹配
    }
    }
    if(!StackEmpty(S)) return(ERROR); // 左括号多余判断，遍历后判空
    else return(OK);
} // match;
```

例3：表达式求值

表达式求值是程序设计语言的编译程序中的一个最基本的问题.表达式求值有多种方法,利用栈对表达式求值是其中的一种,也是栈应用的一个典型例子

例：表达式： $4+5*4/(2+5)$ ;

“算符优先法”，就是利用栈结构来对表达式求值.其步骤如下：

1. 确定算符运算的优先顺序, 即算符的优先级, 这里假设只处理下面这些运算符:

\+ - \* / ()

一般地,假设表达式以界限符开始和结束：#，在运算的每一步，任意两个相继出现的运算符 $\theta_{1}$ 和 $\theta_{2}$ 之间的关系只有以下三种。 $\theta_{1}<\theta_{2}$ $\theta_{1}=\theta_{2}$ $\theta_{1}>\theta_{2}$

把运算符和界限符一起称算符,确定算符的优先级如下:

$3^{*}(3 + 4) + 5$

$$
6 + 4 - 3 ^ {*} 2
$$

$$
5 + 6 / 3 - 4 * 2
$$

<table><tr><td>θ2θ1</td><td>+</td><td>-</td><td>*</td><td>/</td><td>(</td><td>)</td><td>#</td></tr><tr><td>+</td><td>&gt;</td><td>&gt;</td><td>&lt;</td><td>&lt;</td><td>&lt;</td><td>&gt;</td><td>&gt;</td></tr><tr><td>-</td><td>&gt;</td><td>&gt;</td><td>&lt;</td><td>&lt;</td><td>&lt;</td><td>&gt;</td><td>&gt;</td></tr><tr><td>*</td><td>&gt;</td><td>&gt;</td><td>&gt;</td><td>&gt;</td><td>&lt;</td><td>&gt;</td><td>&gt;</td></tr><tr><td>/</td><td>&gt;</td><td>&gt;</td><td>&gt;</td><td>&gt;</td><td>&lt;</td><td>&gt;</td><td>&gt;</td></tr><tr><td>(</td><td>&lt;</td><td>&lt;</td><td>&lt;</td><td>&lt;</td><td>&lt;</td><td>=</td><td></td></tr><tr><td>)</td><td>&gt;</td><td>&gt;</td><td>&gt;</td><td>&gt;</td><td></td><td>&gt;</td><td>&gt;</td></tr><tr><td>#</td><td>&lt;</td><td>&lt;</td><td>&lt;</td><td>&lt;</td><td>&lt;</td><td></td><td>=</td></tr></table>

2. 按照确定的优先级,计算特定表达式的值.计算方法如下:

① 设定操作数栈 OPND 和运算符栈 OPTR, OPND 初始化为空, OPTR 初始化为只包含起始符“#”

## 新东方在线

② 自左至右,依次读入表达式中每个单词,若为操作数则进 OPND 栈,若为运算符,则转向 ③

③ 比较当前读入的运算符 $(\theta_{2})$ 和OPTR栈顶运算符 $(\theta_{1})$ 的优先级

$\theta_{2} < \theta_{1}$ ：栈顶元素优先级高，则分别将OPND栈顶和次栈顶元素出栈作为操作数，OPTR栈顶元素出栈作运算符,进行一次运算，并将运算结果进OPND栈,然后转向③

$\theta_{2} = \theta_{1}$ ：两者优先级相等若两者都为界限符"#"，则运算结束,OPND栈顶即为运算结果；否则脱括弧(OPTR栈顶元素出栈)，然后转向②

$\theta_{2} > \theta_{1}$ ：栈顶元素优先级低，则将当前读入的运算符进OPTR栈，然后转向②

表达式计算示例 $(3*(34-28)+7)/5-3$

<table><tr><td colspan="5">对表达式加上起始符和结束符: #(3*(34-28)+7)/5-3#</td></tr><tr><td>步骤</td><td>OPND</td><td>OPTR</td><td>当前读入 w</td><td>操作</td></tr><tr><td>11</td><td>18</td><td>#(+</td><td>7</td><td>7 进 OPND 栈</td></tr><tr><td>12</td><td>18 7</td><td>#(+</td><td>)</td><td>18 和 7 出栈 +出栈 18+7=25进 OPND 栈</td></tr><tr><td>13</td><td>25</td><td>#(</td><td>)</td><td>脱括弧</td></tr><tr><td>14</td><td>25</td><td>#</td><td>/</td><td>/ 进 OPTR 栈</td></tr><tr><td>15</td><td>25</td><td># /</td><td>5</td><td>5 进 OPND 栈</td></tr><tr><td>16</td><td>25 5</td><td># /</td><td>-</td><td>25 和 5 出栈 /出栈 25/5=5进 OPND 栈</td></tr><tr><td>17</td><td>5</td><td>#</td><td>-</td><td>- 进 OPTR 栈</td></tr><tr><td>18</td><td>5</td><td>#-</td><td>3</td><td>3 进 OPND 栈</td></tr><tr><td>19</td><td>5 3</td><td># -</td><td>#</td><td>5 和 3 出栈 - 出栈 5-3=2进 OPND 栈</td></tr><tr><td>20</td><td>2</td><td>#</td><td>#</td><td>运算结束</td></tr></table>

```txt
OperandType EvaluateExpression() {
//算法表达式求值的算符优先算法；设 OPTR, OPND 为运算符栈
// 和操作数栈，OP 为运算符的集合
InitStack(OPTR); Push(OPTR,"#"); // 运算符栈压入起始符#
InitStack(OPND); c=getitem(); // 读取第一个字符
while( c != '#' ||GetTop( OPTR )!='#' ) { // 循环条件：未到表达式结束（考点）
    if (!In(c,OP)) { Push( OPND, c ); c=getitem(); } // 不是运算符则进栈
else
    switch(precede (GetTop(OPTR), c)) {
    case '<': // 栈顶元素优先级低
    Push(OPTR, c), c=getitem();
    break;
    case '=' : // 脱扩号并接受下一个字符
    Pop(OPTR,x); c=getitem();
    break;
    case '>', // 栈顶算符优先级高,退栈并将运算结果入栈
    Pop(OPTR,theta);
    Pop(OPND,b);Pop(OPND,a); // 弹出运算符,弹出 b,弹出 a （考点）
    Push(OPND,operate(a, theta, b)); break; // 结果入栈
} // switch
}//while
return(GetTop(OPND))
}// EvaluateExpression
```

## 3.5 栈与递归的实现

当在一个函数的运行期间调用另一个函数时，在运行该被调用函数之前，需先完成三项任务：

\- 将所有的实在参数、返回地址等信息传递给被调用函数保存；

● 为被调用函数的局部变量分配存储区；

\- 将控制转移到被调用函数的入口。

从被调用函数返回调用函数之前，应该完成下列三项任务：

\- 保存被调函数的计算结果；

\- 释放被调函数的数据区；

\- 依照被调函数保存的返回地址将控制转移到调用函数。

多个函数嵌套调用的规则是：

后调用先返回！

此时的内存管理实行“栈式管理”

例如：

a(); b();

}//main    }// a    }// b

递归函数执行的过程可视为同一函数进行嵌套调用，例如：

递归工作栈：递归执行过程中占用的数据区。

递归工作记录：每一层的递归参数合成一个记录。

当前活动记录：栈顶记录指示当前层的执行情况。

当前环境指针：递归工作栈的栈顶指针。

## void hanoi (int n, char x, char y, char z) {

// 将塔座 x 上按直径由小到大且至上而下的 1 至 n 个圆盘按规则搬到塔座 z 上；
//每次只能移动一个圆盘，且大盘子不能放在小盘子上面，y 可用作辅助塔座。

```txt
1 {
2 if (n==1)
3 move(x, 1, z); // 将 1 个圆盘从 x 移到 z
4 else {
5 hanoi(n-1, x, z, y); // 将 x 上 1 至 n-1 个
// 圆盘移到 y, z 作辅助塔
6 move(x, n, z); // 将第 n 个圆盘从 x 移到 z
7 hanoi(n-1, y, x, z); // 将 y 上 1 至 n-1 个
// 圆盘移到 z, x 作辅助塔
8 }
9 } 函数的执行过程与递归工作栈
```

## 队列的应用：

1.计算机系统中的应用解决主机与外部设备间的速度匹配（主机与打印机）建立缓冲区，队列结构（FIFO）

2. 树的层次遍历（第五章 树与二叉树）

3. 其他应用

## 小结

1. 掌握栈和队列的特点，并能在相应的应用问题中正确选用

## 新东方在线

2. 熟练掌握栈的顺序栈和链栈的进栈出栈算法，特别应注意栈满和栈空的条件

3. 熟练掌握循环队列和链队列的进队出队算法，特别注意队满和队空的条件

4. 理解递归算法执行过程中栈的状态变化过程

5. 掌握表达式求值 方法

# 第四章 串、数组和广义表

4.1 考纲分析

4.2 串

4.3 串的模式匹配算法

4.4 数组（概念、顺序存储和压缩存储）

4.5 广义表

## 4.1 考纲分析

串：定义、表示方法和基本操作；模式匹配算法（暴力匹配、KMP 算法），理解 KMP 算法中 next 数组的构造原理。

\- 概念、表示与实现、串的基本操作

\- 模式匹配

简单模式匹配算法

KMP算法（难点且重点）

数组：定义、顺序存储结构；数组元素的存储地址（行序为主序、列序为主序）；稀疏矩阵的压缩存储方法（三元组顺序表、十字链表），稀疏矩阵转置的实现逻辑。

\- 概念、表示与实现

\- 矩阵的压缩存储及运算

\- 广义表的基本概念

\- 广义表的实现与基本操作

## 4.2 串

## 4.2.1 串类型的定义

1.串的逻辑结构定义

串：是由零个或多个字符组成的有限序列.

例： $S=“a_{1}a_{2}a_{3}......a_{n-1}a_{n}”\quad(n\geqslant0)$

NOTE: 串是数据对象为字符集的特殊的线性表

串的长度：串中字符的个数

空串：串中包含零个字符的串，“”表示空串，空串的长度为零。

空白串：由一个或多个空格符组成的串。

主串和子串：串中任意个连续的字符组成的子序列称为该串的子串,包含子串的串相应地称为主串

例：S=“DATA STRUCTURE” “DATA” 是 S 的子串，S 称为主串

## 串类型的定义

字符在串中的位置：字符在序列中的序号称为该字符在串中的位置

子串在主串中的位置: 以子串在主串中的第一次出现时, 子串的第一个字符在主串中的位置来表示

例：S=“ABCDEFGCDEHIE”；“CDE”在 S 中的位置是？

串相等：串长度相等，且对应位置上的字符相等。

ADT String {

数据对象：

数据关系：

$$
\mathbf {R} _ {1} = \left\{<   \mathbf {a} _ {\mathrm{i-1}}, \mathbf {a} _ {\mathrm{i}} > | \mathbf {a} _ {\mathrm{i-1}}, \mathbf {a} _ {\mathrm{i}} \in \mathbf {D}, \quad \mathrm{i=2,...,n} \right\}
$$

基本操作：

StrAssign (&T, chars) DestroyString(&S)

StrCopy (&T, S) StrLength(S)

StrCompare (S, T) Concat (&T, S1, S2)

StrDelete (&S, pos, len)

} ADT String

串是有限长的字符序列，由一对双引号相括，如："a string"

## 2.串的常见操作

NOTE: 下面的基本操作,都只是一种形式定义,其实现依赖于串所采用的存储结构。

1) StrAssign(&T, chars)初始条件: chars 是字符串常量。操作结果: 把 chars 值赋给 T。

2) StrCopy(&T, S)初始条件：串 S 存在。操作结果：由串 S 复制得串 T。

3) DestroyString(&S) 初始条件：串 S 存在。操作结果：串 S 被销毁。

4) StrEmpty(S) 初始条件：串 S 存在。操作结果：若 S 为空串，则返回 true，否则返回 false。

5) StrCompare(S, T)初始条件：串 S 和 T 存在。操作结果：若 S > T，则返回值 > 0；若 S = T，则返回值 = 0；若 S < T，则返回值 < 0

例如：StrCompare("data", "state") < 0

StrCompare("cat", "case") > 0

6) StrLength (S) 初始条件：串 S 存在。操作结果：返回 S 的元素个数，称为串的长度。

7) Concat(&T,S1,S2)初始条件：串 S1 和 S2 存在。操作结果：用 T 返回由 S1 和 S2 联接而成的新串。

例如：Concat(T, "man", "kind")

求得 $\mathrm{T} = ^{\prime \prime}$ mankind"

8) SubString(&Sub,S,pos,len)初始条件：串 S 存在，

$1 \leqslant \mathrm{pos} \leqslant \mathrm{StrLength}(\mathrm{S})$ 且

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$0 \leqslant \text{len} \leqslant \text{StrLength(S)} - \text{pos} + 1$。
</div>

操作结果：用 Sub 返回串 S 的第 pos 个字符起长度为 len 的子串. 子串为 “串” 中的一个字符子序列

```txt
例如：SubString( sub, " commander", 4, 3)
求得 sub = " man" ;
SubString( sub, " commander", 1, 9)
求得 sub = " commander"
SubString( sub, " commander", 9, 1)
求得 sub = " r"
```

9) Index (S, T, pos) 初始条件：串 S 和 T 存在，T 是非空串， $1 \leqslant \text{pos} \leqslant \text{StrLength}(S)$ 。

操作结果：若主串 S 中存在和串 T 值相同的子串，则返回它在主串 S 中第 pos 个字符之后第一次出现的位置；否则函数值为 0。

“子串在主串中的位置”意指子串中的第一个字符在主串中的位序。

```txt
假设 S = " abcaabcaaabc"，
T = " bca"
Index(S, T, 1) = 2;
Index(S, T, 3) = 6;
Index(S, T, 8) = 0;
10) Replace (&S, T, V)
```

初始条件：串 S, T 和 V 均已存在，且 T 是非空串。操作结果：用 V 替换主串 S 中出现的所有与（模式串）T 相等的不重叠的子串。

```txt
例如：假设 S = " abcaabcaaabca"，T = " bca"
若 V = " x "，则经置换后得到
S = " axaxaax "
若 V = " bc "，则经置换后得到
S = " abcabcaabc"
```

11) StrInsert(&S, pos, T)初始条件：串 S 和 T 存在，

$1 \leqslant \text{pos} \leqslant \text{StrLength}(S) + 1$ 。操作结果：在串 S 的第 pos 个字符之前插入串 T。

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
例如： $\mathrm{S} =$ "chater"， $\mathrm{T} =$ "rac"，
</div>

则执行 StrInsert(S, 4, T) 之后得到

```txt
S = " character "
```

```txt
12)StrDelete(&S,pos,len)
```

初始条件：串 S 存在 $1 \leqslant \text{pos} \leqslant \text{StrLength}(S) - \text{len} + 1$ 。

操作结果：从串 S 中删除第 pos 个字符起长度为 len 的子串。

13) ClearString(&S) 初始条件：串 S 存在。操作结果：将 S 清为空串。

对于串的基本操作集可以有不同的定义方法，在使用高级程序设计语言中的串类型时，应以该语言的参考手册为准。

例如：C 语言函数库中提供下列串处理函数：

gets(str) 输入一个串；puts(str) 输出一个串；

strcat(str1, str2) 串联接函数;

strcpy(str1, str2, k) 串复制函数;

strcmp(str1, str2) 串比较函数;

strlen(str) 求串长函数;

在上述抽象数据类型定义的 13 种操作中，

串赋值 StrAssign、串复制 Strcopy、

串比较 StrCompare、求串长 StrLength、

串联接Concat以及求子串 SubString

等六种操作构成串类型的最小操作子集。

即：这些操作不可能利用其他串操作来实现，

反之，其他串操作（除串清除 ClearString 和串销毁 DestroyString 外）可在这个最小操作子集上实现。

例如，可利用串比较、求串长和求子串等操作实现定位函数 Index(S, T, pos)。

算法的基本思想为：

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
StrCompare(SubString(S, i, StrLength(T)), T)  $\frac{2}{3}=0$
</div>

![](images/p02_8feccf0968eab646838d0257e54f80014282d3a6953aa6245a2813bd72d2c62d.jpg)

int Index (String S, String T, int pos) {

// T 为非空串。若主串 S 中第 pos 个字符之后存在与 T 相等的子串，

// 则返回第一个这样的子串在 S 中的位置，否则返回 0

```c
if (pos > 0) {
    n = StrLength(S);    m = StrLength(T);    i = pos;
    while (i <= n - m + 1) {
    SubString (sub, S, i, m);
    if (StrCompare(sub, T) != 0)    ++i;
    else return i; // 返回子串在主串中的位置
    } // while
    } // if
return 0;    // S 中不存在与 T 相等的子串
} // Index
```

又如串的置换函数：Replace (&S, T, V)

用V替换S中所有与T相等的不重叠子串

1. 循环查找与替换（SubString+StrCompare+Concat）

2. 拼接剩余后缀（SubString+Concat）

![](images/p02_62b041b9ed3971549b7d764b8d1579264acd5ded1657eaca2b2d719a484bcea7.jpg)

void Replace(String& S, String T, String V) {

```txt
void Replace(String& S, String 1, String V) {
    n=StrLength(S); m=StrLength(T); pos = 1;
    StrAssign(news, NullStr); i=1;
    while (pos <= n-m+1 && i) {
    i=Index(S, T, pos);
    if (i!=0) {
    SubString(sub, S, pos, i-pos); // 不置换子串
    Concat(news, news, sub, V);
    pos = i+m;
    }//if
    }//while
    SubString(sub, S, pos, n-pos+1); // 剩余串
    Concat(S, news, sub);
}
```

新东方在线

## 4.2.2 串的定长顺序存储表示

```c
#define MAXSTRLEN 255
```

// 用户可在 255 以内定义最大串长

```c
typedef unsigned char Sstring[MAXSTRLEN + 1];
```

```txt
//0号单元存放串的长度
```

## 特点：

串的实际长度可在这个预定义长度的范围内随意设定，超过预定义长度的串值则被舍

去，称之为“截断”

按这种串的表示方法实现的串的运算时，其基本操作为“字符序列的复制”

例如：串的联接算法中需分三种情况处理：

```txt
Status Concat(SString S1, SString S2, SString &T) {
```

// 用 T 返回由 S1 和 S2 联接而成的新串。若未截断，则返回 TRUE，否则 FALSE。

```txt
if (S1[0]+S2[0] <= MAXSTRLEN) { // 未截断
```

```javascript
T[1..S1[0]] = S1[1..S1[0]];
```

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\mathrm{T}[\mathrm{S}1[0] + 1..\mathrm{S}1[0] + \mathrm{S}2[0]] = \mathrm{S}2[1..\mathrm{S}2[0]]$
</div>

```txt
T[0] = S1[0]+S2[0]; uncut = TRUE; }
```

```javascript
else if (S1[0] <MAXSTRLEN) { // 截断
```

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\mathrm{T}[1..\mathrm{S}1[0]] = \mathrm{S}1[1..\mathrm{S}1[0]]$
</div>

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$\mathrm{T[S1[0] + 1..MAXSTRLEN] =}$
</div>

S2[1..MAXSTRLEN-S1[0]];

```txt
T[0] = MAXSTRLEN; uncut = FALSE; }
```

else { // 截断(仅取 S1)

```javascript
T[0..MAXSTRLEN] = S1[0..MAXSTRLEN];
```

```txt
// T[0] = S1[0] = MAXSTRLEN
```

```txt
uncut = FALSE; }
```

```javascript
if (pos < 1 || pos > S.length || len < 0 || len > S.length-pos + 1)
    return ERROR;
if (Sub.ch) free (Sub.ch); // 释放旧空间
if (!len)
{ Sub.ch = NULL; Sub.length = 0; } // 空子串
else { // 完整子串
    if (!(Sub.ch = malloc(len * sizeof(char)))) return ERROR;
    Sub.ch[0..len - 1] = S.ch[pos - 1..pos + len - 2];
```

```txt
return uncut;
```

```txt
} // Concat
```

## 4.2.3 串的堆分配存储表示

```txt
typedef struct {
```

```txt
char *ch;
```

// 若是非空串，则按串实用长度分配存储区，否则 ch 为 NULL

```txt
int length; // 串长度
```

```vhdl
} HString;
```

通常，C 语言中提供的串类型就是以这种存储方式实现的。系统利用函数 malloc() 和 free() 进行串值空间的动态管理，为每一个新产生的串分配一个存储区，称串值共享的存储空间为 “堆”。

C 语言中的串以一个空字符为结束符，串长是一个隐含值。

这类串操作实现的算法为:

先为新生成的串分配一个存储空间，然后进行串值的复制。

```txt
Status SubString(HString &Sub, HString S, int pos, int len) {
```

// 用 Sub 返回串 S 的第 pos 个字符起长度为 len 的子串

```javascript
Sub.length = len;
```

} // 完整子串

return OK;

} // SubString

\- 串的顺序存储表示也叫顺序串

\- 串的定长存储的数组的上界预先给出，故称为静态存储分配。

\- 串的变长存储仍用一组连续的存储单元来存放串，但存储空间是在程序执行过程中动态分配而得，故称为动态存储分配。

● 静态分配简单便捷，但所需空间需提前确定，且无法过程中追加。

● 动态分配不如静态使用简洁，但存储空间可动态追加。

● 实际使用时根据需求，二者灵活运用

## 4.2.4 串的块链存储表示

也可用链表来存储串值，由于串的数据元素是一个字符，它只有8位二进制数，因此用链表存储时，通常一个结点中存放的不是一个字符，而是一个子串；当链表中的一个结点包含多个字符时，存在“结点大小”的问题；即每个结点放几个字符。这种链结构称为块链结构.

![](images/p02_575a87a9fef6bede39bdfa55ba8cae94c67cc68563287fac56f5a3917f553d32.jpg)

#define CHUNKSIZE 4 // 可由用户定义的块大小

typedef struct Chunk { // 结点结构

char ch[CHUNKSIZE];

```txt
struct Chunk *next;
```

} Chunk;

typedef struct { // 串的链表结构

```txt
Chunk *head, *tail; // 串的头和尾指针
```

```txt
int curlen; // 串的当前长度
```

```vhdl
} LString;
```

实际应用时，可以根据问题所需来设置结点的大小。

例如：在编辑系统中，整个文本编辑区可以看成是一个串，每一行是一个子串，构成一个结点。即：同一行的串用定长结构(80个字符)，行和行之间用指针相联接。

## 4.3 串的模式匹配算法

这是串的一种重要操作，很多软件，若有“编辑”菜单项，则其中必有“查找”子菜单项。

首先，回忆一下串匹配(查找)的定义：

INDEX (S, T, pos)

初始条件：串 S 和 T 存在，T 是非空串， $1 \leqslant$ pos $\leqslant$ StrLength(S)。

操作结果: 若主串 S 中存在和串 T 值相同的子串返回它在主串 S 中第 pos 个字符之后第一次出现的位置; 否则函数值为 0。

<table><tr><td>组数</td><td>1</td><td>2</td><td>3</td></tr><tr><td>S串</td><td>‘XDFkaoyan’</td><td>‘XDFkaoyan’</td><td>‘XDFkaoyan’</td></tr><tr><td>T串</td><td>‘kaoyan’</td><td>‘xiaoqilaoshi’</td><td>‘XDFzaixian’</td></tr><tr><td>Index (S,T)值</td><td>4</td><td>0</td><td>0</td></tr></table>

设串 s='ababcabcacbab'，串 t='abcac'，下面给出的是匹配过程示意图：

新东方在线

```txt
第一趟
a b a b c a b c a c b a b
a b c a c
↓ i=3
↓ j=3
第二趟
a b a b c a b c a c b a b
a b c a c
↑ j=1
↓ i=7
第三趟
a b a b c a b c a c b a b
a b c a c
↑ j=5
↓ i=11
第六趟
a b a b c a b c a c b a b
a b c a c
↓ j=6
```

```txt
i = pos; j=1;
while (i <= S[0] && j <= T[0]) {
    if (S[i] == T[j]) { ++i; ++j; }
    else { i=i-j+2; j=1; }
} // while
if (j > T[0]) return i - T[0];
else return 0;
```

可见,在某趟匹配中，如果两串中当前比较的字符不相等，指针 i 和 j 需要回溯，重新开始下一趟比较.指针 i 回溯到此趟比较时的起始位置的下一个位置 $(i-j+2)$ ，指针 j 回溯到 1 即可。

```txt
int Index (String S, String T, int pos) { //BruteForce (BF)算法
```

//T为非空串。若主串S中第pos个字符之后存在与T相等的子串，

// 则返回第一个 这样的子串在 S 中的位置，否则返回 0

```txt
i = pos; j=1;
while (i <= S[0] && j <= T[0]) {
    if (S[i] == T[j]) {++i; ++j; } //继续比较后续字符
```

```txt
else return 0; // S 中不存在与 T 相等的子串
```

```javascript
else {i=i-j+2; j=1;} //指针后退，重新开始匹配
```

```txt
} // while
```

```javascript
if (j > T[0]) return i - T[0];
```

```txt
} // Index
```

算法的执行时间与具体的串值有关

```txt
例：{ strlen(s)=m; strlen(t)=n }
s= 'aaaaaaaaaaaaaaab' t= 'aab'; while 循环体的执行次数为：(m-n)*n
s= 'cccccccccccaab' t= 'aab'; while 循环体的执行次数为 m ;
算法的执行时间最坏为 O(m*n);
```

## 首尾匹配算法

先比较模式串的第一个字符，再比较模式串的最后一个字符，最后比较模式串中从第二个到第 n-1 个字符。

```c
int Index_FL(SString S, SString T, int pos) {
    sLength = S[0];    tLength = T[0];
    i = pos;
    patStartChar = T[1];    patEndChar = T[tLength];
    while (i <= sLength - tLength + 1) {
    if (S[i] != patStartChar) ++i;    //重新查找匹配起始点
    else    if (S[i + tLength - 1] != patEndChar) ++i;
    // 模式串的“尾字符”不匹配
    else {    检查中间字符的匹配情况 }
    }
    return 0;
}
```

新东方在线

k=1; j=2;

while (j < tLength && S[i+k] == T[j])

$\{++k; + + j;\}$

if (j = tLength) return i;

else ++i; // 重新开始下一次的匹配检测

KMP(D.E.Knuth,J.H.Morris,V.R.Pratt,)算法

KMP 算法的时间复杂度可以达到 O(m+n)

核心思想：主串指针 i 永不回溯，仅通过模式串的 “部分匹配信息”（next 数组）移动模式串指针 j.

最长相等前后缀：既是 T[1..j] 的前缀、又是其后缀的最长子串（前缀不包含最后一个字符，后缀不包含第一个字符）。

A B A B B B A A A B A B A B B A

A B A B A B B

例如：模式串 T="ABABABB"

<table><tr><td>子串</td><td>前缀</td><td>后缀</td><td>最长相等前后缀长度</td></tr><tr><td>A</td><td>A</td><td>-</td><td>0</td></tr><tr><td>AB</td><td>A</td><td>B</td><td>0</td></tr><tr><td>ABA.</td><td>A,AB</td><td>A,BA</td><td>1(A)</td></tr><tr><td>ABAB</td><td>A,AB,ABA</td><td>B,AB,BAB</td><td>2(AB)</td></tr><tr><td>ABABA</td><td>A,AB,ABA,ABAB,</td><td>A,BA,ABA,BABA,</td><td>3(ABA)</td></tr></table>

新东方在线

<table><tr><td>ABABAB</td><td>A,AB,ABA,ABAB,ABABA</td><td>B,AB,BAB,ABAB,BABAB,</td><td>4(ABAB)</td></tr><tr><td>ABABABB</td><td>A,AB,ABA,ABAB,ABABA,ABABAB</td><td>B,BB,ABB,BABB,ABABB,BABABB</td><td>0</td></tr></table>

<table><tr><td>下标</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td></tr><tr><td>子串</td><td>A</td><td>B</td><td>A</td><td>B</td><td>A</td><td>B</td><td>B</td></tr><tr><td>PM</td><td>0</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>0</td></tr><tr><td rowspan="2">Next[]</td><td>-1</td><td>0</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>0</td><td>1</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr></table>

串S: A B A B B B A A A B A B A B B A
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16
串T: A B A B A B B

<table><tr><td></td><td>指数</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr><tr><td rowspan="3">KMP</td><td>i</td><td>1</td><td>5</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td></td><td></td></tr><tr><td>j</td><td>1</td><td>3</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td></td><td></td></tr><tr><td>i</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr><tr><td>BF:</td><td>j</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr></table>

```cpp
int Index_KMP(String S, SString T, int pos) {
    // 1≤pos≤StrLength(S)
    i = pos;    j = 1;
    while (i <= S[0] && j <= T[0]) {
    if (j = 0 || S[i] == T[j]) { ++i; ++j; }
    // 继续比较后继字符
    else j = next[j];    // 模式串向右移动
```

## 新东方在线

```javascript
} //while
if (j > T[0]) return i-T[0];    // 匹配成功
else return 0;
} // Index_KMP
i = pos; j=1;
while (i <= S[0] && j<=T[0]) {
    if (S[i] == T[j]) { ++i; ++j; }
    else { i=i-j+2; j=1; }
} // while
if (j > T[0]) return i - T[0];
else return 0;
```

“通过模式串自我匹配，计算每个位置的最长相等前后缀长度”：

1. 变量 k 遍历模式串，j 记录最长相等前后缀长度；

2. 字符匹配时，延长前后缀长度，记录 next 值；

3.字符不匹配时，j通过next[j]回溯（利用历史匹配信息）；

4.最终生成的 next 数组，为 KMP 匹配时“模式串指针不回溯”提供依据。

```txt
void getNext(String subStr, int next[]) {
    int k = 1, j = 0;
    next[1] = 0;

    while (k < subStr.length) {
    if (j == 0 || subStr.ch[k] == subStr.ch[j]) {
    next[k + 1] = j + 1;
    ++j;
    ++k;
    } else {
    j = next[j];
    }
    }
}
```

已知字符串 S 为 “abaabaabacacaabaabcc”，模式串 t 为 “abaabc”。采用 KMP 算法进行匹配，第一次出现 “失配” (s[i]!=t[j]) 时，i=j=5,下次开始匹配时，i 和 j 的值分别是 (C)。
A. i=1, j=0    B. i=5, j=0    C. i=5, j=2    D. i=6, j=2

设主串 S="abaabaabcabaabc", 模式串 T="abaabc", 采用 KMP 算法进行模式匹配, 到匹配成功时为止, 在匹配过程中进行的单个字符间的比较次数是 (B)。
A.9 B.10 C.12 D.15

当前KMP算法是否完美？

<table><tr><td>下标</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><td>子串</td><td>A</td><td>A</td><td>A</td><td>A</td><td>A</td><td>B</td></tr><tr><td>Next[]</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr></table>

串 S: A A A A A C A A A A A A A A B
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16

串T：A A A A A B

缺陷：某些串时使用 next[] 数组回退过慢！

KMP 算法优化：nextval[]数组

<table><tr><td>下标</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><td>子串</td><td>A</td><td>A</td><td>A</td><td>A</td><td>A</td><td>B</td></tr><tr><td>Next[]</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>Nextval[]</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>5</td></tr></table>

\- 需要改进的地方：

next[5]=4 无用且费时，最好改成 next[5]=0

\- 不妨使用 nextval[们数组保存改进后的 next[]数组

\- 当前算法的核心就是求解 nextval[]数组

问题描述：已知 next[k]=j, 求 nextval[k]?

1. 若 $\mathrm{T}[\mathrm{k}] \neq \mathrm{T}[\mathrm{j}]$ , 则

nextval[k]next[k]

2. 若 $\mathrm{T}[\mathrm{k}] = \mathrm{T}[\mathrm{j}]$ , 则

nextval[k]nextval[j]=nextval[next[k]]

串 S: A A A A A C A A A A A A A A A B
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16

串T：A A A A A B

已知 next[k]=j, 求 nextval[k] 步骤:

1. 若 $\mathrm{T}[\mathrm{k}] \neq \mathrm{T}[\mathrm{j}]$ , 则

nextval[k]next[k]

2. 若 $\mathrm{T}[\mathrm{k}] = \mathrm{T}[\mathrm{j}]$ , 则

nextval[k]nextval[j]=nextval[next[k]]

时间复杂度：O（n），n为子串长度；

```txt
void getNextval(String subStr, int next[], int nextval[]) {
    int k = 1, j = 0;
    next[1] = 0;
    nextval[1] = 0;

    while (k < subStr.length) {
    if (j == 0 || subStr.ch[k] == subStr.ch[j]) {
    next[k + 1] = j + 1;

    if (subStr.ch[k + 1] != subStr.ch[next[k + 1]]) {
    nextval[k + 1] = next[k + 1];
    } else {
    nextval[k + 1] = nextval[next[k + 1]];
    }

    ++k;
    ++j;
    } else {
    j = nextval[j];
    }
    }
}
```

## 4.4 数组

## 4.4.1 数组的类型定义

ADT Array { //数组：多维线性结构

数据对象：

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$D=\{aj1,j2,\ldots,ji,jn|ji=0,\ldots,bi-1,\quad i=1,2,\ldots,n\}$
</div>

数据关系：

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$R=\{R1,R2,...,Rn\}$ $Ri=\{&lt;a_{j1,\ldots j i,\ldots j n},a_{j1,\ldots j i+1,\ldots j n}&gt;|0\leq j_{k}\leq b_{k}-1,$ $1 \leq k \leq n$  且  $k \neq i, \quad 0 \leq j_{i} \leq b_{i}-2, i=2,\ldots,n$
</div>

基本操作：

```txt
} ADT Array
```

二维数组的定义：

数据对象：

$$
\mathrm{D} = \left\{\mathrm{a} _ {\mathrm{ij}} \mid 0 \leq \mathrm{i} \leq \mathrm{b} _ {1} - 1, 0 \leq \mathrm{j} \leq \mathrm{b} _ {2} - 1 \right\}
$$

数据关系：

$$
\mathrm{R} = \{\text {   ROW,   COL   } \}
$$

$$
\mathrm{ROW} = \left\{\left. <   a _ {i, j}, a _ {i + 1, j} > \right| 0 \leq i \leq b _ {1} - 2, 0 \leq j \leq b _ {2} - 1 \right\}
$$

$$
\mathrm{COL} = \{\langle a _ {i, j}, a _ {i, j + 1} \rangle | 0 \leq i \leq b _ {1} - 1, 0 \leq j \leq b _ {2} - 2 \}
$$

基本操作

InitArray(&A, n, bound1, ..., boundn)

操作结果：若维数 n 和各维长度合法，则构造相应的数组 A，并返回 OK。

DestroyArray(&A)

操作结果：销毁数组 A。

Value(A, &e, index1, ..., indexn) \取值

操作结果：若各下标不超界，则 e 赋值为所指定的 A 的元素值，并返回 OK。

Assign(&A, e, index1, ..., indexn) \赋值

操作结果：若下标不超界，则将 e 的值赋给所指定的 A 的元素，并返回 OK。

## 4.4.2 数组的顺序表示和实现

类型特点：

1) 只有引用型操作，没有加工型操作；

2) 数组是多维的结构，而存储空间是一个一维的结构。

有两种顺序映象的方式：

1)以行序为主序(低下标优先); C、JAVA

2)以列序为主序(高下标优先); Fortran

以“行序为主序”的存储映象

例如：

![](images/p02_92534ecf87a925b66f2adc8dfb1e15033b8b6ec2a411038cc7e2c11e8c38e844.jpg)

二维数组 A 中任一元素 $a_{i,j}$ 的存储位置

$$
\begin{array}{c} \mathrm{LOC(i,j)} = \underline {{\mathrm{LOC(0,0)}}} + (\mathrm {b_ {2}} \times \mathrm{i+j}) \times \mathrm{L} \\ \uparrow \\ \text { 称为基地址或基址。 } \end{array}
$$

$$
\mathrm{LOC} (\mathrm{i}, \mathrm{j}) = \underline {{\mathrm{LOC} (0 , 0)}} + (\mathrm{b} _ {2} \times \mathrm{i} + \mathrm{j}) \times \mathrm{L}
$$

已知二维数组 A[3][5]（3 行 5 列），基地址 $\mathrm{LOC}(0,0)=1000$ ，每个元素占 4 个存储单元，求 A[2][3] 的存储地址

(行序为主序)

<table><tr><td> $a_{0,0}$ </td><td> $a_{0,1}$ </td><td> $a_{0,2}$ </td><td> $a_{0,3}$ </td><td> $a_{0,4}$ </td></tr><tr><td> $a_{1,0}$ </td><td> $a_{1,1}$ </td><td> $a_{1,2}$ </td><td> $a_{1,3}$ </td><td> $a_{1,4}$ </td></tr><tr><td> $a_{2,0}$ </td><td> $a_{2,1}$ </td><td> $a_{2,2}$ </td><td> $a_{2,3}$ </td><td> $a_{2,4}$ </td></tr></table>

$$
\mathrm{LOC} (\mathrm{i}, \mathrm{j}) = \underline {{\mathrm{LOC} (1 , 1)}} + (\mathrm{b} _ {2} \times (\mathrm{i} - 1) + (\mathrm{j} - 1)) \times \mathrm{L}
$$

以“列序为主序”的存储映象

例如：

<table><tr><td> $a_{0,0}$ </td><td> $a_{0,1}$ </td><td> $a_{0,2}$ </td></tr><tr><td> $a_{1,0}$ </td><td> $a_{1,1}$ </td><td> $a_{1,2}$ </td></tr></table>

<table><tr><td> $a_{0,0}$ </td><td> $a_{1,0}$ </td><td> $a_{0,1}$ </td><td> $a_{1,1}$ </td><td> $a_{0,2}$ </td><td> $a_{1,2}$ </td></tr></table>

二维数组 A 中任一元素 $a_{i,j}$ 的存储位置

$$
\mathrm{LOC} (\mathrm{i}, \mathrm{j}) = \underline {{\mathrm{LOC} (0 , 0)}} + (\mathrm{b} _ {1} \times \mathrm{j} + \mathrm{i}) \times
$$

三维数组 A[a][b][c] 地址计算：LOC(i,j,k) = LOC(0,0,0) + (i\*b\*c + j\*c + k)\*L

新东方在线

n 维: $\mathrm{LOC}(j1,j2,\ldots,jn)=\mathrm{LOC}(0,0,\ldots,0)+(j1*b2*b3*...*bn+j2*b3*...*bn+\ldots+jn-1*bn+jn)*L$

## 4.4.3 稀疏矩阵的压缩存储

何谓稀疏矩阵？

假设 $\mathbf{m}$ 行 $\mathbf{n}$ 列的矩阵含 $t$ 个非零元素，则称为稀疏因子

$\delta = \frac{t}{m\times n}$ 通常认为 $\delta \leq 0.05$ 的矩阵为稀疏矩阵

以常规方法，即以二维数组表示高阶的稀疏矩阵时产生的问题：

1) 零值元素占了很大空间;

2) 计算中进行了很多和零值的运算，遇除法，还需判别除数是否为零；

解决问题的原则：

1) 尽可能少存或不存零值元素；

2) 尽可能减少没有实际意义的运算；

3) 操作方便；即：

能尽可能快地找到与下标值 $(i,j)$ 对应的元素；

能尽可能快地找到同一行或同一列的非零值元；

最终目标：对多个值相同的元素只分配一个元素空间，节省存储空间

## 有两类稀疏矩阵：

## 1) 特殊矩阵

非零元在矩阵中的分布有一定规则例如：三角矩阵，对角矩阵

$$
\begin{array}{r l} & {\text {主对角线}} \\ & {\left( \begin{array}{l l l} {1} & {2} & {3} \\ {0} & {4} & {5} \\ {0} & {0} & {6} \end{array} \right)} \\ & {\text {主对角线}} \\ & {\left( \begin{array}{l l l} {1} & {0} & {0} \\ {2} & {4} & {0} \\ {3} & {5} & {6} \end{array} \right)} \\ & {D _ {n} = \left| \begin{array}{l l l l l l} {b _ {1}} & {a _ {2}} & {0} & {\dots} & {0} & {0} \\ {c _ {1}} & {b _ {2}} & {a _ {2}} & {\dots} & {0} & {0} \\ {0} & {c _ {2}} & {b _ {3}} & {\dots} & {0} & {0} \\ {\vdots} & {\vdots} & {\vdots} & {\ddots} & {\vdots} & {\vdots} \\ {0} & {0} & {0} & {\dots} & {b _ {n - 1}} & {a _ {n - 1}} \\ {0} & {0} & {0} & {\dots} & {c _ {n - 1}} & {b _ {n}} \end{array} \right|} \end{array}
$$

a) 上三角矩阵

b) 下三角矩阵

$$
\left[ \begin{array}{c c c} 2 1 & 6 & 8 7 \\ 6 & 3 2 & 4 9 \\ 8 7 & 4 9 & - 8 \end{array} \right]
$$

## 按行序存储下三角

<table><tr><td>21</td></tr><tr><td>6</td></tr><tr><td>32</td></tr><tr><td>87</td></tr><tr><td>49</td></tr><tr><td>-8</td></tr></table>

如何进行压缩存储，空间复杂度如何

找出特殊矩阵中值相同的矩阵元素的分布规律

## 2) 随机稀疏矩阵

非零元在矩阵中随机出现

随机稀疏矩阵的压缩存储方法：

1、顺序存储：三元组、伪地址

2、链式存储：邻接表、十字链表

$$
\left[ \begin{array}{c c c c c} 0 & 1 4 & 0 & 0 & - 5 \\ 0 & - 7 & 0 & 0 & 0 \\ 3 6 & 0 & 0 & 2 8 & 0 \end{array} \right]
$$

## 1. 三元组

非零元：（i,j,e），i是行下标，j是列下标，e是非零元的

int i, j; //该非零元的行下标和列下标

} Triple; // 三元组类型

mu=3, nu=5, tu=5

<table><tr><td>i</td><td>J</td><td>value</td></tr><tr><td>3</td><td>5</td><td>5</td></tr><tr><td>1</td><td>2</td><td>14</td></tr><tr><td>1</td><td>5</td><td>-5</td></tr><tr><td>2</td><td>2</td><td>-7</td></tr><tr><td>3</td><td>1</td><td>36</td></tr><tr><td>3</td><td>4</td><td>28</td></tr></table>

} TSMatrix; // 稀疏矩阵类型

## 2. 伪地址

定义：用（值，伪地址）形式对元素进行存储

伪地址：该元素在矩阵中按照行优先顺序存储的相对位置  
伪地址表示法第一行存储一般用来矩阵信息

即 (矩阵中非零元素个数，伪地址的最大值)

伪地址/列数=行号

伪地址%列数=列号

<table><tr><td>Value</td><td>location</td></tr><tr><td>5</td><td>14</td></tr><tr><td>14</td><td>1</td></tr><tr><td>-5</td><td>4</td></tr><tr><td>-7</td><td>3</td></tr><tr><td>36</td><td>10</td></tr><tr><td>28</td><td>13</td></tr></table>

## 3.邻接表

定义：创建一个一维数组，数组的下标与矩阵的行号相对应，而数组中的每个元素是一个指针，指针指向一个存储了相应行元素信息的线性表，其中的信息包括元素列号，元素值以及指向下一个元素的指针。

$$
\left[ \begin{array}{c c c c c} 0 & 1 4 & 0 & 0 & - 5 \\ 0 & - 7 & 0 & 0 & 0 \\ 3 6 & 0 & 0 & 2 8 & 0 \end{array} \right]
$$

![](images/p02_b2b79a9fa30087ce4722cec32ea42efa8f223d4945d9260d58dd284aa6bc45d6.jpg)

## 4. 十字链表

定义：每个非零元素在十字链表中都有一个结点，结点共有五个域，分别是在矩阵中的行数、列数、元素值、指向当前行下一个元素的指针以及指向当前列下一个元素的指针。

![](images/p02_31bbd2068acc6d8251415fce55714b6aabbe69aead2af2f33c7333d5ca545dda.jpg)

typedef struct OLNode{
    int row, col;
    ElemType value;
    struct OLNode \*right, \*down;
} OLNode;

三元组顺序表的转置

![](images/p02_e1015a827b6f841e35f09e5348785cd2c42e8e043f9e6e8e04ea5ae4e986ecd4.jpg)

如何求转置矩阵？

<table><tr><td>1</td><td>2</td><td>14</td></tr><tr><td>1</td><td>5</td><td>-5</td></tr><tr><td>2</td><td>2</td><td>-7</td></tr><tr><td>3</td><td>1</td><td>36</td></tr><tr><td>3</td><td>4</td><td>28</td></tr></table>

![](images/p02_a330bed0342649d82b2038eb3997a01c75ce329dddbfa3a4174e43a726ddc67c.jpg)

<table><tr><td>1</td><td>3</td><td>36</td></tr><tr><td>2</td><td>1</td><td>14</td></tr><tr><td>2</td><td>2</td><td>-7</td></tr><tr><td>4</td><td>3</td><td>28</td></tr><tr><td>5</td><td>1</td><td>-5</td></tr></table>

由A的三元组表得到B的三元组表有两种算法：

算法1：按照矩阵A的列序进行转置

新东方在线

在把 A 中的三元组写入 B 中时，B 中的三元组是按行序依次写入的.

$$
\left[ \begin{array}{c c c c c} 0 & 1 4 & 0 & 0 & - 5 \\ 0 & - 7 & 0 & 0 & 0 \\ 3 6 & 0 & 0 & 2 8 & 0 \end{array} \right]
$$

$$
\left[ \begin{array}{c c c} 0 & 0 & 3 6 \\ 1 4 & - 7 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 2 8 \\ - 5 & 0 & 0 \end{array} \right]
$$

$$
\mathrm{mu} = 3, \mathrm{nu} = 5, \mathrm{tu} = 5
$$

<table><tr><td>1</td><td>2</td><td>14</td></tr><tr><td>1</td><td>5</td><td>-5</td></tr><tr><td>2</td><td>2</td><td>-7</td></tr><tr><td>3</td><td>1</td><td>36</td></tr><tr><td>3</td><td>4</td><td>28</td></tr></table>

$$
\mathrm{mu} = 5, \mathrm{nu} = 3, \mathrm{tu} = 5
$$

<table><tr><td>1</td><td>3</td><td>36</td></tr><tr><td>2</td><td>1</td><td>14</td></tr><tr><td>2</td><td>2</td><td>-7</td></tr><tr><td>4</td><td>3</td><td>28</td></tr><tr><td>5</td><td>1</td><td>-5</td></tr></table>

两步工作：

① 将矩阵的行列值相互交换

② 将每个三元组中的下标值i和j相互交换,如果要求转置后的矩阵的三元组仍按行序存储,则

③ 对三元组按行序进行重排

Status trans\_posemat(TSMatrix M, TSMatrix &T) {// M 是原矩阵，T 是转置后的矩阵，Status 是函数返回状态（OK=1，ERROR=0）}

T.mu: =M.nu; T.nu: =M.mu; // 转置后行数=原矩阵列数

T.tu: =M.tu; // 非零元个数不变

if(T.tu) { // 若有非零元，执行转置

q=1; // q 是 T.data 的下标，从 1 开始存储

for( col=1; col<=M.nu ; ++col )// 按原矩阵的列序遍历

for (p=1; p<=M.tu; ++p) // 遍历原矩阵的所有非零元

if (M.data[p].j=col) {// 找到当前列的非零元

新东方在线

T.data[q].i=M.data[p].j; // 交换行下标

T.data[q].j=M.data[p].i; // 交换列下标

T.data[q].e=M.data[p].e; // 复制元素值

$q=q+1$ // T 的下标后移，保证行序存储

算法的时间复杂度：

O(nu\*tu);在最坏的情况下（稠密矩阵）tu=mu\*nu； O (mu \* nu²)

矩阵A的三元组M

矩阵B的三元组T

$$
\mathrm{mu} = 3, \mathrm{nu} = 5, \mathrm{tu} = 5
$$

<table><tr><td>1</td><td>2</td><td>14</td></tr><tr><td>1</td><td>5</td><td>-5</td></tr><tr><td>2</td><td>2</td><td>-7</td></tr><tr><td>3</td><td>1</td><td>36</td></tr><tr><td>3</td><td>4</td><td>28</td></tr></table>

mu=5, nu=3, tu=5

<table><tr><td>1</td><td>3</td><td>36</td></tr><tr><td>2</td><td>1</td><td>14</td></tr><tr><td>2</td><td>2</td><td>-7</td></tr><tr><td>4</td><td>3</td><td>28</td></tr><tr><td>5</td><td>1</td><td>-5</td></tr></table>

算法 2：按照矩阵 A 的行序进行转置  
这实际上就是按照A中三元组的次序来进行转置，用“三元组”表示时如何实现？

<table><tr><td>1 2 14</td></tr><tr><td>1 5 -5</td></tr><tr><td>2 2 -7</td></tr><tr><td>3 1 36</td></tr><tr><td>3 4 28</td></tr></table>

B 中三元组不是按行序依次写入的.因此需要事先知道 B 中每行的非零元的个数及每行第一个非零元的三元组在 B 中的存储位置,

也就是说,需要事先知道 A 中每列的非零元的个数及每列第一个非零元的三元组在 B 中的存储位置。

这只需附设两个向量便可以计算得到。

向量 num[col] 表示 A 矩阵中第 col 列中非零元的个数,

向量cpot[col]指示A中第col列的第一个非零元在B中的存储位置。

显然：

cpot[1]=1;

cpot[col] = cpot[ col-1 ] + num[ col-1], 2 <= col <= M.nu

对于上面的矩阵 A, 这两个向量的值如下表:

mu=3, nu=5, tu=5

<table><tr><td>1</td><td>2</td><td>14</td></tr><tr><td>1</td><td>5</td><td>-5</td></tr><tr><td>2</td><td>2</td><td>-7</td></tr><tr><td>3</td><td>1</td><td>36</td></tr><tr><td>3</td><td>4</td><td>28</td></tr></table>

<table><tr><td>col</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>Num[col]</td><td>1</td><td>2</td><td>0</td><td>1</td><td>1</td></tr><tr><td>Cpot[col]</td><td>1</td><td>2</td><td>4</td><td>4</td><td>5</td></tr></table>

<table><tr><td>col</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>num[col]</td><td>1</td><td>2</td><td>0</td><td>1</td><td>1</td></tr><tr><td>cpot[col]</td><td>1,2</td><td>2,3,4</td><td>4</td><td>4,5</td><td>5,6</td></tr></table>

算法的时间复杂度为 $O(nu+tu)$ 为 $O(m*n)$ ;

<table><tr><td>3</td><td>5</td><td>5</td></tr><tr><td>1</td><td>2</td><td>14</td></tr><tr><td>1</td><td>5</td><td>-5</td></tr><tr><td>2</td><td>2</td><td>-7</td></tr><tr><td>3</td><td>1</td><td>36</td></tr><tr><td>3</td><td>4</td><td>28</td></tr></table>

<table><tr><td>1</td><td>3</td><td>36</td></tr><tr><td>2</td><td>1</td><td>14</td></tr><tr><td>2</td><td>2</td><td>-7</td></tr><tr><td>4</td><td>3</td><td>28</td></tr><tr><td>5</td><td>1</td><td>-5</td></tr></table>

```javascript
Status fast_trans(TSMatrix M, TSMatrix &T) {
    T.mu=M.nu;    T.nu=M.nu;    T.tu=M.tu;
    if(T.tu) {
    // 第一步：初始化 num 数组，统计每列非零元个数
    for(col=1; col<=M.nu; col++) num[col]=0;
    for(t=1; t<=M.tu; t++) ++num[M.data[t].j];
    // 第二步：计算 cpot 数组，确定每列第一个非零元在 T 中的位置
    cpot[1]=1;
    for(col=2; col<=M.nu; ++col)
    cpot[col]=cpot[col-1]+num[col-1];
    for(p=1;p<=M.tu; ++p) { //第三步：遍历 M 的三元组，一次完成转置
    col=M.data[p].j;    q=cpot[col];
    T.data[q].i=M.data[p].j;
    T.data[q].j=M.data[p].i;
    T.data[q].e=M.data[p].e; ++cpot[col];
}
}//if
return OK; }
```

## 4.5 广义表

## 4.5.1 广义表的定义

广义表是线性表的推广，也称为列表（lists）

$$
\mathrm{LS} = \left(\alpha_ {1}, \alpha_ {2}, \dots , \alpha_ {\mathrm{n}}\right)
$$

其中： $\alpha_{i}$ 或为原子或为广义表（小写字母：原子类型；大写字母：列表）

任何一个非空广义表

均可分解为

表头 $\mathrm{Head}(\mathrm{LS}) = \alpha 1$ 和

表尾 Tail(LS) = (α2, ..., αn) 两部分

例如： $\mathrm{A} = (\quad)$ $\mathrm{B} = (\mathrm{d},\mathrm{e})$ $\mathrm{C} = (\mathrm{b},(\mathrm{c},\mathrm{d}))$

$$
\mathrm{E} = (\mathrm{a}, \mathrm{E}) = (\mathrm{a}, (\mathrm{a}, (\mathrm{a}, \dots , \quad))
$$

递归定义的线性结构

广义表 $\mathrm{LS} = (\alpha_{1},\alpha_{2},\dots,\alpha_{n})$ 的结构特点：

1) 广义表中的数据元素有相对次序；

2) 广义表的长度定义为最外层包含元素个数；

3) 广义表的深度定义为所含括弧的重数；

注意：“原子”的深度为0；

“空表”的深度为1。

<table><tr><td></td><td>长度</td><td>深度</td><td>表头</td><td>表尾</td></tr><tr><td>A=()</td><td>0</td><td>1</td><td>无定义</td><td>无定义</td></tr><tr><td>B=(d,e)</td><td>2</td><td>1</td><td>d</td><td>(e)</td></tr><tr><td>C=(b,(c,d))</td><td>2</td><td>2</td><td>b</td><td>((c,d))</td></tr><tr><td>D=(B,C)</td><td>2</td><td>3</td><td>B</td><td>(C)</td></tr><tr><td>E=(a,E)</td><td>2</td><td>无限深</td><td>a</td><td>(E)</td></tr></table>

## ADT Glist {

数据对象： $D=\{e_{i}\mid i=1,2,\ldots,n;\quad n\geq0;\quad e_{i}\in AtomSet$ 或

$e_{i} \in GList,$ AtomSet 为某个数据对象 }

数据关系：

$$
\mathrm{LR} = \{\langle \mathrm{e} _ {\mathrm{i} - 1}, \mathrm{e} _ {\mathrm{i}} > | \mathrm{e} _ {\mathrm{i} - 1}, \mathrm{e} _ {\mathrm{i}} \in \mathrm{D}, 2 \leq \mathrm{i} \leq \mathrm{n} \}
$$

```javascript
InsertFirst_GL(&L, e);
```

## 基本操作：

} ADT Glist

广义表中元素既可以是原子类型，也可以是列表；

当每个元素都为原子且类型相同时，就是线性表；

## - 结构的创建和销毁

InitGList(&L); DestroyGList(&L);

## - 状态函数

## - 插入和删除操作

## 遍历

Traverse\_GL(L, Visit());

## 4.5.2 广义表的存储结构

通常采用头、尾指针的链表结构

typedef enum {ATOM, LIST} ElemTag;

//ATOM=0: 原子, LIST=1: 子表

typedef struct GLNode {

ElemTag tag; // 标志域

union{

AtomType atom; // 原子结点的数据域

struct { struct GLNode \*hp, \*tp } ptr;

} \*GList;

表结点：

tag=1 hp tp

原子结点：

tag=0 atom

例：前面定义的几个列表的存储结构如下：

A=()

B=(e)

$C=(a,(b,c,d))$

$\mathrm{D} = (\mathrm{A},\mathrm{B},\mathrm{C})$

$\mathrm{E} = (\mathrm{a},\mathrm{E})$

![](images/p02_bac360224094837a50b8e245650ab98574e1192ec8df157976154d67238dfe3b.jpg)

## 4.5.3 广义表操作的递归函数

递归函数

一个含直接或间接调用本函数语句的函数被称之为递归函数，它必须满足以下两个条件：

1) 在每一次调用自己时，必须是(在某种意义上)更接近于解；

2) 必须有一个终止处理或计算的准则。

求广义表的深度：

广义表的深度为广义表中括弧的重数；递归定义为：

广义表 $\mathrm{L} = (\alpha 1, \alpha 2, \dots, \alpha n)$ 的深度DEPTH(L)递归定义为：

基本项： $\mathrm{DEPTH}(\mathrm{L})=1;\quad\mathrm{L}$ 为空表；

DEPTH(L)=0; L 为单元素（原子结点）

归纳项：DEPTH(L)=1+Max{DEPTH(αi) $1 \leqslant i \leqslant n$ } $n \geqslant 1$

设 L 为 GList 型的变量，L=NULL 空表；L->tag=0; 单元素。

```cpp
int GlistDepth(Glist L) {
    // 返回指针 L 所指的广义表的深度
    if (!L) return 1;
    if (L->tag == ATOM) return 0;
    for (max=0, pp=L; pp; pp=pp->ptr.tp){
    dep = GlistDepth(pp->ptr.hp);
    if (dep > max) max = dep;
    }
    return max + 1;
} // GlistDepth
```

```txt
例二 复制广义表
```

将广义表分解成表头和表尾两部分，分别(递归)复制求得新的表头和表尾，

新的广义表由新的表头和表尾构成。

核心思路为：

空表处理-新建结点-原子结点复制-表结点复制（递归）-表尾复制（递归）

```cpp
Status CopyGList(Glist &T, Glist L) {
    if (!L) T = NULL;    // 复制空表
    else {
    if (!(T=new GLNode)) exit(OVERFLOW);  // 建表结点
    T->tag = L->tag;
    if (L->tag == ATOM)
    T->atom = L->atom;    // 复制单原子结点
    else {    CopyGList(T->ptr.hp, L->ptr.hp);
    // 复制求得表头 L->ptr.hp 的一个副本 T->ptr.hp
    CopyGList(T->ptr.tp, L->ptr.tp);
    }    // 复制求得表尾 L->ptr.tp 的一个副本 T->ptr.tp
    } // else
    return OK;
} // CopyGList
```

小结

1.串

定义、链式存储、模式匹配（BF, KMP, KMP+）；

2.数组

定义、存储方式（行序、列序）；

3. 矩阵的压缩存储

对称矩阵、三角矩阵、对角矩阵、稀疏矩阵

4.广义表

定义、存储结构（头尾链表）

![](images/p02_452d31d212bd716935f2126bb7976df3e3b5d77d12c96c2265ca71df71775bcd.jpg)

包邮到家,线上5分/张打印
下单备注:有机研 送草稿纸

![](images/p02_69ae8b8415c0211814d515f8dc647c49a6d3d59093527900911a1ca0e26926a3.jpg)  
免费刷肖1000徐涛腿姐等18位名师题库支持错题导出、添加笔记、电脑端刷题...

## 第五章 树和二叉树

5.1 考纲分析

5.2 树

5.3 二叉树

5.4 树和二叉树的应用

## 5.1 考纲分析

知识点：

树的基本概念、存储结构、树和森林的遍历

二叉树的定义和性质、存储结构、遍历、线索二叉树

树与二叉树的相互转换

树与二叉树的应用：并查集、二叉排序树、平衡二叉树、哈夫曼树

重点：

二叉树的四种遍历、二叉树性质、二叉排序树、平衡二叉树、哈夫曼树

难点：

二叉树的后序遍历非递归实现、线索二叉树、平衡二叉树的平衡调整

## 5.2 树

1. 树的定义

树：是 $n(n \geqslant 0)$ 个结点的有限集.在任意一棵非空树中：

(1) 有且仅有一个特定的称为根（root）的结点；

(2) 当 $n > 1$ 时，其他结点可分为若干个互不相交的子集 $t1, t2, \ldots, tm$ ，每一个子集本身又是一棵树，称为根的子树

![](images/p02_270675e4aaa99720135e8253e86b9be59d42d572dcd83d14cba793b7865f99f7.jpg)

## 基本术语

结点：包含一个数据元素及若干个指向其子树的分支

结点的度：结点所拥有的子树的数目。

树的度：树内各结点的度的最大值。

分支结点(非终端结点): 度不为 0 的结点。

叶子结点(终端结点): 度为 0 的结点。

特点：递归、非线性结构，所有结点只有1个前驱结点（根除外），1个或多个后继结点（叶除外）。

祖先：是从根到该结点所经分支上的所有结点。

子孙：以某结点为根的子树中的任一结点都称为该结点的子孙。

孩子和双亲：结点的子树的根称为该结点的孩子，该结点称为孩子的双亲。

兄弟：同一个双亲的孩子之间互称兄弟。

堂兄弟：双亲在同一层的结点互称为堂兄弟。

结点的层次：根结点的层次为 1、根的孩子结点的层次为 2，以此类推。

树的深度(高度): 树中结点的最大层次。

树中两个结点之间所经过的结点序列构成两结点间的路径

路径长度是路径上所经过的边的个数

有序树：树中结点的各子树从左至右是有次序的树。

无序树：从左至右是无次序的，可以互换的树。

森林：是 $n(n > = 0)$ 棵互不相交的树的集合。

---

<!-- 分块 03: p117-174 -->

注意：

树中分支是有向的，树中路径也是从双亲指向孩子，

同一双亲节点的两个孩子节点间不存在路径

## 树的存储结构

## 1. 双亲表示法

采用一组连续空间来存储每个结点，同时在每个结点中增设一个伪指针，指示其双亲结点在数组中的位置；

<table><tr><td>Position</td><td>Data</td><td>parent</td></tr><tr><td>0</td><td>A</td><td>-1</td></tr><tr><td>1</td><td>B</td><td>0</td></tr><tr><td>2</td><td>C</td><td>0</td></tr><tr><td>3</td><td>D</td><td>0</td></tr><tr><td>4</td><td>E</td><td>1</td></tr><tr><td>5</td><td>F</td><td>1</td></tr><tr><td>6</td><td>G</td><td>2</td></tr><tr><td>7</td><td>H</td><td>3</td></tr><tr><td>8</td><td>I</td><td>3</td></tr></table>

```c
#define MAXSIZE 100
```

```txt
typedef struct {
    ElemType data;
    int parent;
} PTNode;
```

```objectivec
typedef struct {
    PTNode nodes[MAXSIZE];
    int n;
} PTree;
```

通过结点找双亲的时间复杂度 O(1);

通过双亲找结点的时间复杂度 O(n);

## 2. 孩子表示法

每一个节点的孩子节点，都是用单链表连接起来的一个线性结构。

<table><tr><td>Position</td><td>Data</td><td>next</td></tr><tr><td>0</td><td>A</td><td></td></tr><tr><td>1</td><td>B</td><td></td></tr><tr><td>2</td><td>C</td><td></td></tr><tr><td>3</td><td>D</td><td></td></tr><tr><td>4</td><td>E</td><td></td></tr><tr><td>5</td><td>F</td><td>^</td></tr><tr><td>6</td><td>G</td><td>^</td></tr><tr><td>7</td><td>H</td><td></td></tr><tr><td>8</td><td>I</td><td>^</td></tr></table>

![](images/p03_52737451bb32e83017910c9f1b3db03ed8e9b951b36050dfae52a357233ba235.jpg)

```txt
// 孩子节点链表的单个节点结构：用于串联某个节点的所有孩子
typedef struct CTNode {
    int child;    // 孩子节点在数组中的下标
    struct CTNode *next;    // 指向下一个孩子节点的指针
} CTNode, *ChildPtr;
```

```txt
// 树的表头节点结构：每个节点包含数据和第一个孩子的指针
typedef struct CTBox {
    ElemType data; // 节点存储的数据（需提前定义ElemType，如typedef int ElemType;）
    ChildPtr firstChild; // 指向该节点第一个孩子的指针
} CTBox;
```

```txt
// 树的孩子表示法整体结构：管理所有节点和节点数量
typedef struct CTree {
    CTBox nodes[MAXSIZE]; // 存储树所有节点的数组
    int n; // 树的实际节点个数
} CTree;
```

## 3. 孩子兄弟表示法

每个结点包含三部分内容：指向第一个孩子结点的指针、结点值、指向结点下一个兄弟结点的指针。

![](images/p03_c689df68dd46b3f5dba2ab5d9e195b0997d012af7d03831cae66d45b2c564dc5.jpg)

```txt
typedef struct CSNode {
    ElemType data;
    struct CSNode *firstchild, *nextsibling;
} CSNode, *CSTree;
```

又称：二叉树表示法

通过双亲找结点的时间复杂度 O(1);

通过结点找双亲的时间复杂度 O(n);

## 树与森林的遍历

## 1. 树的遍历

树的遍历操作是以某种方式访问树中每一个结点，且每个结点仅访问一次。

## - 先根遍历

若树非空，先访问根结点，再按从左到右的顺序遍历、根结点的每一棵子树

\- 后根遍历

若树非空，先按从左到右的顺序遍历根结点的每一棵子树，之后再访问根结点

## - 层次遍历

若树非空，先访问第一层结点，再访问下一层结点，对同一层结点，左边的优先访问

先根遍历：ABEKLFCGDHMIJ;

后根遍历：KLEFBGCMHIJDA

层序遍历：ABCDEFGHIJKLM

## 2. 森林的遍历

## - 先序遍历森林

-访问森林中第一棵树的根结点；

-先序遍历第一棵树根结点的子树森林

-先序遍历除第一棵树以外的剩余树构成的森林

## - 中序遍历森林

-中序遍历森林中第一棵树的根结点的子树森林

![](images/p03_f037ddf3074cba43b54e00ee8724df9f4624715e4d7b68a6e0d2a762d88536dd.jpg)

-访问第一棵树的根结点

-中序遍历除去第一棵树之后的剩余树构成的森林

先序遍历：ADEBCFGHK；中序遍历：DEABGHKFC

## 5.3 二叉树

## 二叉树的基本概念

## 1. 定义

二叉树是 $n (n \geqslant 0)$ 个结点的有限集合，特点是每个结点至多只有两棵子树，并且二叉树的子树有左右之分，次序不能颠倒

特点：

◆ n=0 时是一棵空二叉树，即二叉树可以为空

![](images/p03_67c58c3280bdfe0e46c2f9aaae9ee773f04dbc563b38db125cc3f0376c763ccc.jpg)

◆ 二叉树中不存在度大于 2 的结点

◆ 非空二叉树由一个根结点和两个互不相交的被称为根的左子树和右子树组成，左子树与右子树又分别是一棵二叉树

◆ 二叉树也是以递归的形式定义的

◆ 二叉树是有序树，其左右子树颠倒就成为另一棵不同的二叉树

## 2. 几个特殊的二叉树

\- 满二叉树：一棵高度为 $h$ ，并且含有2h-1个结点的二叉树

特点:

-叶子结点都集中在二叉树的最下一层

-除叶结点以外的每个结点度数均为2

\- 完全二叉树：深度为 $h$ 有 $n$ 个结点的二叉树，当且仅当其每一个结点都与深度为 $k$ 的满二叉树中编号从1至 $n$ 的结点一一对应

![](images/p03_92f8dde2267e13cfdf11366c8ca336ab90e451ea46d29afd4b45de24947ea6e4.jpg)

## 特点：

-叶子结点只能出现在层次最大的两层

-对于最大层次的叶子结点只能依次排列在该层最左端位置

-如果有度为1的结点，只可能有一个，且该结点只有左孩子没有右孩子

## 3.二叉树的存储结构

## - 顺序存储结构

用一组地址连续的存储单元依次自上而下、自左至右存储完全二叉树上的结点元素

<table><tr><td>1</td><td>2</td><td>3</td><td>0</td><td>4</td><td>5</td><td>0</td><td>0</td><td>0</td><td>6</td></tr></table>

注意：

![](images/p03_4eef51711e51794e3eab78438a34c208894e3a64c038cae22562d3ee2bfa091d.jpg)

-该存储方式比较适合完全二叉树和满二叉树；

一般的二叉树需要添加一些并不存在的空结点

-最坏情况下，一个高为 h 且只有 h 个结点的单支树却需要占据接近 2h-1 个存储单元，空间效率较低。

## - 链式存储结构

用一个链表来存储二叉树，每个结点用链表结点来存储，链表结点至少含3个域：左指针lchild、数据域data和右指针rchild

<table><tr><td>lchild</td><td>data</td><td>rchild</td></tr></table>

新东方在线

![](images/p03_1d86f28380e58ad72dfe9e417a76c2b7e3969184e9e5af1e5a12fc42207d42e2.jpg)

```c
typedef struct BiTNode {
    ElemType data;
    struct BiTNode *lchild, *rchild;
} BiTNode, *BiTree;
```

## 4.二叉树的遍历

## - 先序遍历

\- 访问根节点

\- 先序遍历左子树

\- 先序遍历右子树

```c
void PreOrder(BiTree T) {
    if (T != NULL) {
    visit(T);
    PreOrder(T->1child);
    PreOrder(T->rchild);
    }
}
```

先序遍历递归算法

先序遍历结果：12467358

```txt
void PreOrder2(BiTree T) {
    InitStack(S);
    BiTree p = T;
    while (p || !IsEmpty(S)) {
    if (p) {
    visit(p);
    Push(S, p);
    p = p->lchild;
    } else {
    Pop(S, p);
    p = p->rchild;
    }
    }
}
```

先序遍历非递归算法

![](images/p03_93f082862c3d3576312bce658db1cf75918e3165fdd1fe229947e2e2e0ba7c59.jpg)

非递归算法借助栈
时间复杂度：O(n)
空间复杂度：O(h)
最坏空间复杂度：O(n)

## - 中序遍历

中序遍历  
- 中序遍历左子树  
- 访问根节点  
- 中序遍历右子树中序遍历递归算法

```c
void InOrder(BiTree T) {
    if(T != NULL){
    InOrder(T->lchild);
    visit(T);
    InOrder(T->rchild);
    }
```

中序遍历结果：26471853

```txt
void InOrder2(BiTree T){
    Stack S;
    InitStack(&S);
    BiTree p = T;
    while(p || !IsEmpty(&S)){
    if(p){
    Push(&S, p);
    p = p->lchild;
    }else{
    Pop(&S, &p);
    visit(p);
    p = p->rchild;
    }
}
```

中序遍历非递归算法

## - 后序遍历

```c
- 后序遍历左子树
- 后序遍历右子树
- 访问根节点
void PostOrder(BiTree T){
    if(T!=NULL){
    PostOrder(T->lchild);
    PostOrder(T->rchild);
    visit(T);
    }
}
后序遍历递归算法
```

```c
后序遍历结果：67428531
void PostOrder_NonRecursive(BiTree T) {
    if (T == NULL) {
    return; // 空树直接返回
    }

    // 初始化栈（这里用数组模拟栈，也可用链式栈，核心逻辑一致）
    StackNode stack[100];
    int top = -1; // 栈顶指针初始化为 -1（空栈）

    BiTree p = T;
    // 核心循环：结点未遍历完 或 栈非空时继续
    while (p != NULL || top != -1) {
    // 1. 遍历左子树：将所有左孩子入栈（标记为未访问）
    while (p != NULL) {
    stack[++top].node = p;
    stack[top].is_visited = 0; // 首次入栈，未访问
    p = p->lchild; // 转向左孩子
    }

    // 2. 取出栈顶元素：判断是否已访问
    StackNode top_node = stack[top--]; // 出栈（先取后减）
    p = top_node.node;

    if (top_node.is_visited == 0) {
    // 首次访问：不输出，重新入栈（标记为已访问），再遍历右子树
    stack[++top].node = p;
    stack[top].is_visited = 1; // 标记为已访问
    p = p->rchild; // 转向右孩子
    } else {
    // 二次访问：右子树已遍历完成，输出根结点（后序遍历核心）
    printf("%d ", p->data);
    p = NULL; // 置空，避免再次遍历左子树
    }
    }
}
```

![](images/p03_0783e117483fbd48edff7617d0c207f3443d9c635513d2106bbe1c48f19b51f6.jpg)

非递归算法借助栈

时间复杂度：O(n)

空间复杂度：O(h)

最坏空间复杂度：O(n)

后序遍历非递归算法

## - 层序遍历

\- 从上到下、从左到右依次访问

## 递归遍历：

1. 先求树的深度；2. 逐层递归访问；3. 层序遍历主逻辑；

本质是：深度优先的方式实现广度优先遍历（代码略）

层序遍历结果：12345678

新东方在线

```c
void LevelOrder(BiTree T){
    Queue Q;
    InitQueue(&Q);
    BiTree p;
    EnQueue(&Q,T);
    while(!IsEmpty(&Q)){
    DeQueue(&Q,&p);
    visit(p);
    if(p->lchild!=NULL)
    EnQueue(&Q,p->lchild);
    if(p->rchild!=NULL)
    EnQueue(&Q,p->rchild);
    }
```

层序遍历非递归算法

![](images/p03_84b92b8f2786531f44c9c80c7f1710e97cdc0d709ff5f5536718676d1e5f710c.jpg)

非递归算法借助队列

时间复杂度：O(n)

空间复杂度：O(n)

最坏空间复杂度：O(n)

\- 由遍历序列构造二叉树

可唯一确定一棵二叉树的遍历序列：先序+中序；后序+中序；中序+层序

例题：

先序遍历结果：ABCDEFGHI

新东方在线

中序遍历结果：BCAEDGHFI

试构造上述遍历结果对应的二叉树

后序遍历结果：CBEHGIFDA

## 5.线索二叉树

\- 对一个非线性结构进行线性操作，直接前驱和

![](images/p03_cf94fdf5765969cb7df54b4a2af5affb145e5a7f9e7ea672fc7cc25ed99a1bd2.jpg)

直接后继；

-不能直接得到结点在遍历中的前驱和后继，大量空指针存在；

利用空链域存放结点的前驱或后继指针，从而加快查找结点前驱和后继的速度，这样的二叉树称为线索二叉树

![](images/p03_fae615085042e2f0ee4c0cf1af10b98e5fb00883f7dba67b2e8c80f3cf3e2afe.jpg)

<table><tr><td>Itag</td><td>lchild</td><td>data</td><td>rchild</td><td>rtag</td></tr></table>

线索二叉树的结点结构

## 标志域含义：

ltag: 0 指向左孩子，1 指向前驱；

rtag: 0 指向右孩子，1 指向后继；

typedef struct ThreadNode{
    ElemType data;
    struct ThreadNode \*lchild,\*rchild;
    int ltag,rtag;
}ThreadNode,\*ThreadTree;

## 线索二叉树构造（中序为例）

中序遍历结果：BDAEC

![](images/p03_2ac682299aa773c14cf184bfff1a1135432cb517621dd3ef764c04278c8c3670.jpg)  
中序线索二叉树

![](images/p03_e089789316bc0c20272d7c52d9013d26fbdeb96d9c9c04a02960e7f3555a8f73.jpg)

中序线索二叉树对应的二叉链表示

带线索的二叉链表也称为线索链表  
指向结点前驱和后继的指针叫做线索  
带线索的二叉树叫线索二叉树  
对二叉树以某种遍历次序添加线索的过程叫线索化有时会在二叉线索链表中引入头结点；

## 5.4 树和二叉树的应用

## 1. 树与二叉树的关系

都可采用二叉链表作为存储结构

![](images/p03_ecbc64afa8954c24c8d0bee9c54d836e17ea3026bf19390bbf9738518198f964.jpg)

## 树转化为二叉树的画法

■ 在兄弟结点之间加一条线

■ 对每个结点，只保留它与第一个孩子结点的连线，与其他子结点的连线全部抹掉

■ 以树根为轴心，顺时针旋转一定角度（45）。

新东方在线

![](images/p03_003feef0db852a7cc8e231ea2f6d7d2e60672b4a94a4557464f8b2e5359be900.jpg)

森林转化为二叉树的画法.

\- 将每棵树的根依次相连；

\- 将森林中的每棵树转化为对应的二叉树；

\- 以第一棵树的根为轴心，顺时针旋转一定角度（45）。

![](images/p03_ac23f18ca51b49a3e4e81f95e6709fd7196347d6c04eae4c71a2ca75ba89a81d.jpg)

## 2. 并查集

并查集是一种简单的集合表示，通常用树（森林）的双亲表示法作为并查集的存储结构，每个子集合以一棵树表示，所有表示子集合的树构成全集合的森林，存放在双亲表示数组内

设全集合 $S = \{A, B, C, D, E, F, G, H, I, J, K, L\}$ ，初始时每个元素自成一个单元素集合

<table><tr><td></td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr><tr><td>data</td><td>A</td><td>B</td><td>C</td><td>D</td><td>E</td><td>F</td><td>G</td><td>H</td><td>K</td><td>L</td></tr><tr><td>parent</td><td>-1</td><td>-1</td><td>-1</td><td>-1</td><td>-1</td><td>-1</td><td>-1</td><td>-1</td><td>-1</td><td>-1</td></tr></table>

经计算后合并成3个大的子集合：

$S1 = \{A, G, H, K\}, S2 = \{B, E, L\}, S3 = \{C, D, F\}$

此时并查集的树形表示:

![](images/p03_a7840c0ef7314862fd0cf098825d364de6ee1539effb4bf57e29e84accf37dbc.jpg)

<table><tr><td></td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr><tr><td>data</td><td>A</td><td>B</td><td>C</td><td>D</td><td>E</td><td>F</td><td>G</td><td>H</td><td>K</td><td>L</td></tr><tr><td>parent</td><td>-4</td><td>-3</td><td>-3</td><td>2</td><td>1</td><td>2</td><td>0</td><td>0</td><td>0</td><td>1</td></tr></table>

## S1 U S2 的表示方法

![](images/p03_3e013397416f1fe86dd1982ef5f3f9017305c5a9c678bb44e4b380b296037e24.jpg)

<table><tr><td></td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr><tr><td>data</td><td>A</td><td>B</td><td>C</td><td>D</td><td>E</td><td>F</td><td>G</td><td>H</td><td>K</td><td>L</td></tr><tr><td>parent</td><td>-7</td><td>0</td><td>-3</td><td>2</td><td>1</td><td>2</td><td>0</td><td>0</td><td>0</td><td>1</td></tr></table>

并查集 S 中查找指定元素 x 的树的根:

-查 x 元素的 parent 指针，然后沿此指针依次向上寻找

-直到parent $< 0$ 时，即找到

时间复杂度：O(1)

## 3. 二叉排序树（查找树）

二叉排序树也称二叉查找树，它或者是一棵空树或者是一棵具有如下性质的非空二叉树：

-若左子树非空，则左子树上所有结点关键字值都小于根结点的关键字  
-若右子树非空，则右子树上所有结点关键字值都大于根结点的关键字

新东方在线

-左右子树本身又分别是一棵二叉排序树

根据定义：

-左子树的值<根结点值<右子树的值

-对二叉排序树进行中序遍历可以得到一个递增的有序序列

-详细内容请关注第8章查找

![](images/p03_1726cee3268b5aade046a2cd4ecbd97f7bae4a740e240d2a31bd36df853395b7.jpg)

## 4. 平衡二叉树

平衡二叉树在二叉排序树的基础上进一步限制了一个条件：

-要保证任意结点的左、右子树高度差不超过1

平衡因子：结点左子树与右子树的高度差

-则平衡二叉树结点的平衡因子的值只能是-1，0，1

![](images/p03_a031ed5ca9eba44565d4355184132c0c776dd88c7f528e1dc145d97cebd57870.jpg)  
不平衡二叉树

![](images/p03_b08637672e5f53c578c23d6a8f0916d4d6f6a5557cadd76875109b85faedeee7.jpg)  
平衡二叉树

根据定义：

-左子树的值<根结点值<右子树的值

-对二叉排序树进行中序遍历可以得到一个递增的有序序列

-详细内容请关注第8章查找

## 5. 哈夫曼树与哈夫曼编码

-树中结点常常被赋予一个表示某种意义的数值，称为结点的权

-带权路径长度：从根结点到任意结点的路径长度（经过的边数）与该结点上权值的乘积

-树的带权路径长度：树中所有叶结点的带权路径长度之和记为：

$$
\mathrm{WPL} = \sum_ {i = 1} ^ {n} W _ {i} \times l _ {i}
$$

其中Wi是第i个叶结点所带的权值，li是该叶结点到根结点的路径长度

在含有 N 个带权叶子结点的二叉树中，带权路径长度(WPL)最小的二叉树称为哈夫曼树，也称最优二叉树

例如下图有3棵二叉树，都有4个叶结点a，b，c，d，分别带权7、5、2、4

![](images/p03_35947d24073d75645e0c8b6704146d1e338bbd2186ee76f001e20249d2b5940f.jpg)  
(a)

![](images/p03_9f1eefb8c77531eaafbac1768675da650df489abc28e8a6c60294bcc4d932d37.jpg)  
(b)

![](images/p03_6af20b803b695134f9e730f60ba1610047b1e9434c20cf5e8f37119213af9f5b.jpg)  
(c)

(a)WPL=7\*2+5\*2+2\*2+4\*2=36

$$
\mathrm{(b)} \mathrm{WPL} = 7 * 3 + 5 * 3 + 2 * 1 + 4 * 2 = 4 6
$$

$$
\mathrm{(c)} \mathrm{WPL} = 7 ^ {*} 1 + 5 ^ {*} 2 + 2 ^ {*} 3 + 4 ^ {*} 3 = 3 5
$$

## 哈夫曼树的构造

给定 N 个带权值的结点，通过哈夫曼算法构造哈夫曼树的算法描述如下：

①将这 N 个结点分别作为 N 棵仅含一个结点的二叉树，构成森林 F

②构造一个新结点，并从F中选取两棵根结点权值最小的树作为新结点的左右子树，并将新结点的权值置为左右子树上根结点的权值之和

③从 F 中删除刚才选出的两棵树，同时将新得到的树加入 F 中

④重复②③直到F中只剩下一个树为止。

![](images/p03_cb90ae57bd2eb3c53ff04aa80162394a70f35433fe60fae090a9e5e0c94424d2.jpg)

每个初始结点最终都成为叶结点，并且权值越小的结点到根结点的路径长度越大构造过程共新建了N-1个结点，因此哈夫曼树结点总数一定为2N-1

![](images/p03_e584aa8c4f290630577cbf65cf86a293aa6f67ff041166a14bab1327305f37c0.jpg)

## 哈夫曼编码

如果对每个字符用同样长度的二进制位来表示，称此编码方式为固定长度编码如允许对不同字符用不等长的二进制位来表示，称为可变长度编码

## 注意：

可变长度编码优于固定长度编码，其特点是对使用频率高的字符采用短编码，对频率低的字符采用长编码，从而使整个字符串的编码变短，起到压缩数据的效果

如果没有一个编码是另一个编码的前缀，则称这样的编码是前缀编码

如：

0、101 和 100 是前缀编码 1010100 可被唯一解析为 1010100

0、011 和 110 不是前缀编码 00110 解析会出现歧义：0 0 110 或 0 011 110

【例子】设一段要传送的字符串由 a, b, c, d, e, f 共 6 个字符随机排列组合构成，对应每个字符出现的次数分别是 45, 13, 12, 16, 9, 5. 则令此频率记为每个结点的权，可构造对应哈夫曼树如下图：

![](images/p03_37d430fc1c19b3678c535fcf29e72985d272d476d1825a8b62810a761faed42d.jpg)

这棵哈夫曼树的 WPL:

WPL=1\*45+3\*(13+12+16)+4\*(5+9)=224

此处的WPL可以看作是最终编码的二进制编码长度共224位

若采用定长编码，每个字符占3位二进制，则编码长度为 $3*100 = 300$ 位

由此可见哈夫曼编码共压缩了 $25\%$ 的数据

## 小结

一．树的基本概念、存储结构（双亲、孩子、孩子兄弟）

二．二叉树的基本概念、存储结构（顺序、链式）；

三．二叉树的遍历（先序、中序、后序、层序）

四．线索二叉树；

五．树与二叉树的关系

六．树的应用（并查集、二叉排序树、平衡二叉树、哈夫曼树和编码）

## 第六章 图

6.1 考纲分析

6.2 图的定义和基本术语

6.3 图的存储结构

6.4 图的遍历

6.5 图的应用

## 6.1 考纲分析

知识点：

图的基本概念；

存储结构：邻接矩阵、邻接表、十字链表、邻接多重表；

图的遍历：深度优先遍历：DFS算法、广度优先遍历：BFS算法；

图的应用：最小生成树(Prim，Kruskal)，最短路径(Dijkstra，Floyd)，拓扑排序(AOV网)，关键路径(AOE网)；

重点：

深度优先，广度优先，最小生成树，最短路径；

难点：

最短路径：Dijkstra，Floyd

## 6.2. 图的定义

图：由数据元素和连接数据元素的线构成。数据元素称为顶点，连接顶点的线称为边

图：Graph=(V, E)，或 G=(V(G), E(G));

V: 顶点(数据元素)的有穷非空集合； $V=\{V1, V2, V3, V4, V5\}$

E: 边的有穷集合。 $E=\{(V1, V2), (V2, V5), (V2, V3), (V3, V4), (V1, V4)\}$

注意：

图没有空图，顶点非空，边可为空；

|V|表示图中顶点个数，也称为图的阶；

|E|表示图中边的个数；

![](images/p03_ebabb05bb7f520acd4894a64d5fc364be08db61e3ea66ef5925b88af2609892e.jpg)

![](images/p03_e50511066a2451ff0340b9a14095aed5072bf983586a1f09fdaa3fc4a3721d36.jpg)

## 基本术语：

1.有向图：若E是有向边（也称弧）的有限集合，则图G为\~<v，w>：从顶点v到顶点w的弧，其

![](images/p03_78887962c3bf3a95a47e6211dbd0af7f66c69d320894c1158c0874a7080644ea.jpg)

中 $\mathbf{v}$ 是弧尾， $\mathbf{w}$ 是弧头（也称 $\mathbf{v}$ 邻接到 $\mathbf{w}$ ，或 $\mathbf{w}$ 邻接自 $\mathbf{v}$ ）；

2.无向图：若 E 是无向边（简称边）的有限集合，则图 G 为\~

3.简单图：同时满足①不存在重复边；②不存在顶点到自身的边的图

4. 多重图：图中某两个结点之间的边数多于一条，又允许顶点通过同一条边和自己关

5. 完全图（也称简单完全图）

![](images/p03_f805aa0c919757d8be2cb741fdb92780f5dcb18acdc6ebdf35a9621d3b42f201.jpg)

有向完全图：任意两个顶点之间都存在方向相反的两条弧的有向图

无向完全图：任意两个顶点之间都存在边的无向图

注意：

含有 n 个顶点的无向完全图有 $n(n-1)/2$ 条边

含有 $\mathbf{n}$ 个顶点的有向完全图有 $\mathbf{n}(\mathbf{n - 1})$ 条边

![](images/p03_71371577096cd459d8a9b2a3b5a9ae2d335a91956aa0846ee99dc0a0140db0fa.jpg)  
无向完全图

![](images/p03_02e9d6e7a4d6889bb21527a3d6f108c8efdfe08e872ee3b2e597b8e96ef8909b.jpg)  
有向完全图

6. 子图与生成子图：两个图 $G = (V, E)$ 和 $G' = (V', E')$ ，若 $V'$ 是 $V$ 的子集，且 $E'$ 是 $E$ 的子集，则称 $G'$ 是 $G$ 的子图；

若满足 $V(G')=V(G)$ 的子图 $G'$ ，则为 G 的生成子图；

![](images/p03_44c3fe2bbe02a5901d8a42348ff18f7c42fd66b667561cc93035883ae56f7675.jpg)  
图G

![](images/p03_bb6ab2647fdadd5d57afbce8c55daedacab81fbc22031a5caa6e3c7eb4b4abe2.jpg)  
图G的子图G'

![](images/p03_a43e45b6f97925270af79675f5f3850f75f5e903c3b96d31c184ad47cecc9fc1.jpg)  
图G的生成子图G'

7. 边的权和网：图中边或弧所具有的相关数称为权。表明从一个顶点到另一个顶点的距离或耗费。带权的图称为网。

8. 稀疏图：有很少边或弧的图；稠密图：有较多边或弧的图。

9. 连通图（强连通图）：在无（有）向图 $\mathbf{G} = (\mathbf{V}, \mathbf{E})$ 中，若对任何两个顶点 $\mathbf{v} 、 \mathbf{u}$ 都存在从 $\mathbf{v}$ 到 $\mathbf{u}$ 的路径，则称 $\mathbf{G}$ 是连通图（强连通图）。

![](images/p03_01405acdee009358de3d1f984c6dd949c3e5a1a12fdd3ff3b38fef489374d78e.jpg)  
非强连通图

10. 连通分量（强连通分量）：无（有）向图 G 的极大（强）连通子图称为 G 的（强）连通分量。极大连通子图：该子图是 G 连通子图，将 G 的任何不在该子图中的顶点加入，子图不再连通。

极大强连通子图：该子图是 G 的强连通子图，将 G 的任何不在该子图中的顶点加入，子图不再强连通。

![](images/p03_71c6965d6eb85fed5fd237c85c402cea7f64e75b3883dc9d86690cdb153c0fd4.jpg)

11. 极小连通子图：该子图是 G 的连通子图，在该子图中删除任何一条边，子图不再连通。

12. 生成树：包含无向图 G 所有顶点的极小连通子图。

13. 生成森林：对非连通图，由各个连通分量的生成树的集合。

![](images/p03_faa67719e8067e6f569fadd9c819b8237df208518d76bb2943e9f8f55ba1cd8d.jpg)  
连通图 G1

![](images/p03_0627b06d77e91d7d6dfbba7c0e556900f80f12bbb3b4704a7fb3572fc6a2c93d.jpg)  
G1的生成树

14. 顶点的度：与该顶点相关联的边的数目，记为 TD(v);

顶点 $\mathbf{v}$ 的入度是以 $\mathbf{v}$ 为终点的有向边的条数，记作 $\operatorname{ID}(\mathbf{v})$

顶点 $\mathbf{v}$ 的出度是以 $\mathbf{v}$ 为始点的有向边的条数，记作 $\mathrm{OD}(\mathbf{v})$

在有向图中，顶点的度等于该顶点的入度与出度之和。

15. 路径：接续的边构成的顶点序列。路径长度：路径上边或弧的数目/权值之和。回路(环)：第一个顶点和最后一个顶点相同的路径。

## 新东方在线

16. 简单路径: 除路径起点和终点可以相同外, 其余顶点均不相同的路径。简单回路(简单环): 除路径起点和终点相同外, 其余顶点均不相同的路径。

![](images/p03_d6bdeecf0de9b8df2b66abeaa5f4bdad6448cc451f354d645baa231eda709010.jpg)

有向树：有向图中1个顶点的入度为0，其余顶点入度均为1

![](images/p03_2e0cfb6e934b316e1276fc1984b4da9080fa314740f47e0b960d95f2a5ec6e68.jpg)

(a) 简单路径

![](images/p03_d01223954b3d7e0b1320267ac168084892916bb4d25cf5af565c33af28e64bff.jpg)  
(b) 非简单路径

![](images/p03_1067559bb2f12b60e161c06d120528facdbdb3e28edb1d33146fc9737c9eec85.jpg)  
(c) 回路

6.3 图的存储结构

## 顺序存储结构

数组表示法（邻接矩阵）

链式存储结构

多重链表

邻接表

邻接多重表

十字链表

## 重点介绍

邻接矩阵(数组)表示法

邻接表(链式)表示法

## 邻接矩阵法

建立一个顶点表（记录各个顶点信息）和一个邻接矩阵（表示各个顶点之间关系）。

设图 $\mathbf{A} = (V, E)$ 有 $\mathbf{n}$ 个顶点，则图的邻接矩阵是一个二维数组 A.Edge[n][n]，定义为：

$$
\mathbf {A}. E d g e [ i ] [ j ] = \left\{ \begin{array}{l l} 1, & \text {如果} <   i, j > \in E \text {或者} (i, j) \in E \\ 0, & \text {否则} \end{array} \right.
$$

## 无向图的邻接矩阵法

![](images/p03_cec0a9cc153c6dc8ea2ab6bcddaecb4416f8c17f2c5642c1897870279a8ec289.jpg)

顶点表：（v1 v2 v3 v4 v5）

邻接矩阵：

$$
A. E d g e =
$$

$$
\left[ \begin{array}{c c c c c} 0 & 1 & 0 & 1 & 0 \\ 1 & 0 & 1 & 0 & 1 \\ 0 & 1 & 0 & 1 & 1 \\ 1 & 0 & 1 & 0 & 1 \\ 0 & 1 & 1 & 1 & 0 \end{array} \right] \begin{array}{l} v 1 \\ v 2 \\ v 3 \\ v 4 \\ v 5 \end{array}
$$

分析 1：无向图的邻接矩阵是对称的；

分析 2：顶点 i 的度 = 第 i 行 (列) 中 1 的个数；

特别：完全图的邻接矩阵中，对角元素为0，其余1。

有向图的邻接矩阵法

![](images/p03_ac8373f5a0b1784cdcca31a18313530c2b08ac86298bc10bbb81c1d58d627bf1.jpg)

顶点表: (v1 v2 v3 v4)

A

邻接矩阵：

$$
A. E d g e =
$$

$$
\left[ \begin{array}{c c c c} \mathbf {0} & \mathbf {1} & \mathbf {1} & \mathbf {0} \\ \mathbf {0} & \mathbf {0} & \mathbf {0} & \mathbf {0} \\ \mathbf {0} & \mathbf {0} & \mathbf {0} & \mathbf {1} \\ \mathbf {1} & \mathbf {0} & \mathbf {0} & \mathbf {0} \end{array} \right] \begin{array}{l} \mathrm{v1} \\ \mathrm{v2} \\ \mathrm{v3} \\ \mathrm{v4} \end{array}
$$

注：在有向图的邻接矩阵中，

第 i 行含义：以结点 $v_{i}$ 为尾的弧(即出度边)；

第i列含义：以结点 $\mathbf{v}_{\mathrm{i}}$ 为头的弧(即入度边）。

分析1:

有向图的邻接矩阵可能不对称

分析2:

顶点的出度=第i行元素之和

顶点的入度=第i列元素之和

顶点的度=第i行元素之和+第i列元素之和

网（有权图）的邻接矩阵法

定义为：

![](images/p03_cbc3a707ea935c512417c9d25c965c61ec8410a401c4074dbba68f438f350827.jpg)

![](images/p03_6881668cad7f0a1c8c54957f3e2ee55a671ec57adf4cd4e7b131d3f5534bf678.jpg)

顶点表：（v1 v2 v3 v4 v5 v6）

邻接矩阵：

$$
A. E d g e =
$$

建立一个顶点表（记录各个顶点信息）和一个邻接矩阵（表示各个顶点之间关系）。

设图 $\mathbf{A} = (V,E)$ 有 $\mathbf{n}$ 个顶点，则图的邻接矩阵是一个二维数组A.Edge[n][n]，定义为：

//用两个数组分别存储顶点表和邻接矩阵

## 新东方在线

#define MaxVertexNum 100

//最大顶点数

typedef char VertexType; //假设顶点的数据类型为字符型

typedef int EdgeType; //假设边的权值类型为整型

typedef struct {

VertexType vexs[MaxVertexNum]; //顶点表

EdgeType Edge[MaxVertexNum][MaxVertexNum]; //邻接矩阵

int vexnum, arcnum; //图的当前点数和边数

}MGraph;

邻接矩阵法

优点：

容易实现图的操作；

求某顶点的度、判断顶点之间是否有边、找顶点的邻接点等等。

稠密图适合使用（完全图）

缺点：

n 个顶点需要 $n*n$ 个单元存储边;

空间效率为 $\mathrm{O}(\mathfrak{n}^2)$

对稀疏图而言尤其浪费空间（无向图-压缩存储）。

## 邻接表法（Adjacency List）

对每个顶点 vi 建立一个单链表，把与 vi 有关联的边（有向图中是以该点为尾的弧）的信息链接起来；

![](images/p03_764cb74ac108daa4da23d731a665c456f09c39030298a23365a39c50bc28ab4b.jpg)  
每个单链表的顶点表另外用顺序存储结构存储。

无向图的邻接表法

![](images/p03_1629ba9f9f2ce031044a3403b0580e400b35d9e73ce806f94020d9317aaa4c1b.jpg)

注：邻接表不唯一，因各个边结点的链入顺序是任意的

空间效率为 $O(n+2e)$ 。

若是稀疏图 $(\mathrm{e} <   <   \mathrm{n}^2)$ ，比邻接矩阵表示法 $\mathrm{O(n^2)}$ 省空间。

TD(Vi)=单链表中链接的结点个数

有向图的邻接表法

![](images/p03_5b15aaccd8116a823a2e2126822bfa4ada8f6c06f454902f9ca2034ff2de3158.jpg)

空间效率为 $O(n+e)$

出度 $\mathrm{OD(Vi)} =$ 单链出边表中链接的结点数

入度 $\mathrm{ID(Vi)} =$ 邻接点域为Vi的弧个数

度： $\mathrm{TD(Vi) = OD(Vi) + ID(Vi)}$

## 邻接表的存储表示

#define MaxVertexNum 100 //最大顶点数
typedef struct ArcNode{ //边结点
int adjvex; //该边所指向的顶点的位置
struct ArcNode \*next; //指向下一条边的指针
OtherInfo info; //和边相关的信息（网的权值）

typedef struct VNode{ //顶点表结点

## 邻接表法

优点：

空间效率高，容易寻找顶点的邻接点（时间复杂度O(1)）；

对稀疏图可极大的节省存储空间；

缺点：

判断两顶点间是否有边或弧，需搜索两结点对应的单链表，没有邻接矩阵方便（时间复杂度 O(n)）。

## > 十字链表法

十字链表是有向图的一种链式储存结构，对应有向图的弧和顶点都各有一个结点，其结构如下：

顶点表中的结点的表示:

<table><tr><td>data</td><td>firstin</td><td>firstout</td></tr></table>

data: 数据域，保存结点的数据值。

firstin: 指针域，给出自该结点出发的第一条弧的弧结点的地址。

firstout: 指针域，给出进入该结点的第一条弧的弧结点的地址。

弧结点表中的结点的表示：

<table><tr><td>info</td><td>tailvex</td><td>headvex</td><td>hlink</td><td>tlink</td></tr></table>

info: 弧结点的数据域，保存弧的权值等。

tailvex: 本条弧的出发结点的地址（弧尾）。

headvex: 本条弧的终止结点的地址（弧头）。

hlink: 终止结点相同的弧中的下一条弧的地址（弧头相同）。

tlink: 出发结点相同的弧中的下一条弧的地址（弧尾相同）。

![](images/p03_181f6bd3217279e05673734cdb35b40ef20230916674509a953630c17a524a3d.jpg)

(a)

![](images/p03_6be2264fd08a00be04cb173b407bfd0b6409f0f68b153444bd8bb56666bf32dd.jpg)  
(b)

十字链表的存储表示

#define MaxVertexNum 100 //最大顶点数

typedef struct ArcNode{ //边结点

int tailvex, headvex;

struct ArcNode \*hlink, \*tlink;

OtherInfo info;

}ArcNode;

//该弧所指向的顶点的位置
//指向下一条相同弧头、尾的指针
//和边相关的信息（网的权值）

typedef struct VNode{ //顶点表结点

VertexType data;

ArcNode \*firstin, \*firstout;

}VNode;

typedef struct {

Vnode xlist[MaxVertexNum];

}GLGraph;

//顶点信息

//指向第一条依附该顶点的弧头、尾指针

//邻接表
//图的当前顶点数和边数

## 邻接多重表

邻接多重表是无向图的一种链式储存结构，对应无向图的边和顶点都各有一个结点，其结构如下：

顶点表中的结点的表示:

<table><tr><td>data</td><td>firstedge</td></tr></table>

data: 结点的数据域，保存结点的数据值。

firstedge: 结点的指针域，给出自该结点出发的第一条边的边结点的地址。

边结点表中的结点的表示:

<table><tr><td>mark</td><td>ivex</td><td>ilink</td><td>jvex</td><td>jlink</td><td>info</td></tr></table>

mark: 边结点的标志域，用于标识该条边是否被访问过。

ivex: 本条边依附的一个结点的地址。

ilink: 依附于该结点（地址由ivex给出）的边中的下一条边的的地址。

jvex: 本条边依附的另一个结点的地址。

jlink: 依附于该结点（地址由 jvex 给出）的边中的下一条边的的地址。

info: 边结点的数据域，保存边的权值等。

![](images/p03_662935db246628aca829c6e7b860693d0f3e0586123dffb748ee0c311cb027e9.jpg)

![](images/p03_5d491cc9eeda9e8e232cefd7eafddf0494f00c68b45c91badbc067aed9108abe.jpg)

邻接多重表的存储表示

#define MaxVertexNum 100 //最大顶点数

typedef struct ArcNode{ //边结点

int visited, ivex, jvex; //该边所指向的两个顶点的位置，是否访问过

struct ArcNode \*ilink, \*jlink; //指向下一条边相同顶点的指针

OtherInfo info; //和边相关的信息（网的权值）

}ArcNode;

typedef struct VNode{ //顶点表结点

VertexType data; //顶点信息

ArcNode \*firstedge; //指向第一条依附该顶点的边指针

}VNode;

typedef struct{

Vnode adjmulist[MaxVertexNum]; //邻接表

int vexnum, arcnum; //图的当前顶点数和边数

}AMLGraph;

## 6.4 图的遍历

定义

从已给的连通图中某一顶点出发，沿着一些边访遍图中所有的顶点，且使每个顶点仅被访问一次，就叫做图的遍历

实质

找每个顶点的邻接点的过程

## 图的特点

可能存在回路；针对非连通图要特别处理。

怎样避免重复访问？

解决思路：设置辅助数组 visited [n]，用来标记每个被访问过的顶点。

√ 初始状态为0

√ i 被访问，改 visited[i]为 1，防止被多次访问

图常用的遍历：

√ 深度优先搜索

√ 广度优先搜索

深度优先遍历( DFS - Depth\_First Search)

基本思想：——仿树的先序遍历过程。

![](images/p03_5c0e1da3f72cd2fa42c6ea89d29460cf786654121069e3568925b3cdd34c8f9f.jpg)

深度优先遍历的步骤

简单归纳：

访问起始点 v;

若 v 的第 1 个邻接点没访问过，深度遍历此邻接点；

若当前邻接点已访问过，再找 v 的第 2 个邻接点重新遍历。

```txt
深度优先遍历( DFS)

bool visited[Max_Vex];    //访问标记数组

void DFSTraverse(Graph G){
    for (i=0;i<G.vexnum;++i)
    visited[i] = false;    //初始化标记数组
    for (v = 0; v<G.vexnum; ++v)
    if (!visited[v])    //如果 v 未被访问，则从 v 起开始遍历
    DFS(G, v);
}

void DFS(Graph G, int v){
    visit(v); visited[v] = true;    //访问结点并更改标记
    for (w = FirstNeighbor(G, v); w >= 0; w = NextNeighbor(G, v, w))
    if (!visited[w]) {
    DFS(G, w);
    }
}
```

DFS算法效率分析

![](images/p03_ebde147576d00b6c8ea1cd4e33e7f67a3d42b2513ff29034dd86e46bcf5765a5.jpg)

用邻接矩阵来表示图，遍历图中每一个顶点都要从头扫描该顶点所在行，时间复杂度为 $O(n^{2})$ 。

用邻接表来表示图，虽然有 2e 个表结点，但只需扫描 e 个结点即可完成遍历，加上访问 n 个头结点的时间，时间复杂度为 $O(n+e)$ 。

结论：

稠密图适于在邻接矩阵上进行深度遍历；

稀疏图适于在邻接表上进行深度遍历。

广度优先搜索(BFS - Breadth\_First Search)

基本思想：——仿树的层次遍历过程

![](images/p03_4c0904c8c4f352da705a15ec316fd96162611e377703f5de0b57c1de4bfdb1fc.jpg)  
BFS 结果

$$
\mathrm{v} 4 \rightarrow \mathrm{v} 5 \rightarrow \mathrm{v} 6 \rightarrow \mathrm{v} 7 \rightarrow \mathrm{v} 8
$$

## 广度优先遍历的步骤

简单归纳：

在访问了起始点 v 之后，依次访问 v 的邻接点；

然后再依次访问这些顶点中未被访问过的邻接点；

直到所有顶点都被访问过为止。

√ 广度优先搜索是一种分层的搜索过程，每向前走一步可能访问一批顶点，不像深度优先搜索那样有回退的情况。

√ 因此，广度优先搜索不是一个递归的过程，其算法也不是递归的。

## 【算法思想】

从图中某个顶点 v 出发，访问 v，并置 visited[v] 的值为 true，然后将 v 进队。

只要队列不空，则重复下述处理。

① 队头顶点 $u$ 出队。

②依次检查 $u$ 的所有邻接点 $w$ ，如果 visited[w] 的值为 false，则访问 $w$ ，并置 visited[w] 的值为 true，然后将 $w$ 进队。

```txt
广度优先遍历(BFS)
bool visited[Max_Vex];    //访问标记数组
void BFSTraverse(Graph G){
    for (i=0;i<G.vexnum;++i)
    visited[i] = false;    //初始化标记数组
    InitQueue(Q);
    for (v = 0; v<G.vexnum; ++v)
    if (!visited[v])    //如果 v 未被访问，则从 v 起开始遍历
    BFS(G, v);
}
```

```txt
void BFS (Graph G, int v){
    visit(v); visited[v] = true; EnQueue(Q, v); //访问结点并将结点入队
    while (!isEmpty(Q)){
    DeQueue(Q, v);
    for (w = FirstNeighbor(G, v); w >= 0; w = NextNeighbor(G, v, w))
    if (!visited[w]){
    visit(w); visited[w] = true; EnQueue(Q, w);
    }
    }
}
```

## BFS算法效率分析

如果使用邻接矩阵，则 BFS 对于每一个被访问到的顶点，都要循环检测矩阵中的整整一行（n 个元素），总的时间代价为 $\mathrm{O}(n^{2})$ 。

用邻接表来表示图，虽然有 2e 个表结点，但只需扫描 e 个结点即可完成遍历，加上访问 n 个头结点的时间，时间复杂度为 O(n+e)。

![](images/p03_1d9736803a5f2315ec71f54127e1a6f4f837ad137a62f2a90c60b32bde4a66d4.jpg)

## DFS与BFS算法效率比较

空间复杂度相同，都是 O(n)(借用了堆栈或队列)；

时间复杂度只与存储结构（邻接矩阵或邻接表）有关，而与搜索路径无关。

## 6.5 图的应用

## 6.5.1 最小生成树

极小连通子图：该子图是 G 的连通子图，在该子图中删除任何一条边，子图不再连通。

生成树：包含图G所有顶点的极小连通子图（n-1条边）。

![](images/p03_0c90ed05d41cbb6ee491ed407c71250434fb77b5a98325d3c166b6917339369e.jpg)  
连通图G1

![](images/p03_8c2c059041ff561f9f7066fdebf861cc88e9a30fcc873267c3e2d3310b4a0769.jpg)  
G1的生成树

## 求最小生成树

## 首先明确：

1. 使用不同的遍历图的方法，可以得到不同的生成树

2.从不同的顶点出发，也可能得到不同的生成树。

3. 按照生成树的定义，n 个顶点的连通网络的生成树有 n 个顶点、n-1 条边。
目标：

在网的多个生成树中，寻找一个各边权值之和最小的生成树。

构造最小生成树的准则：

必须只使用该网中的边来构造最小生成树；

必须使用且仅使用 $\mathbf{n - 1}$ 条边来联结网络中的 $\mathbf{n}$ 个顶点

不能使用产生回路的边

## 最小生成树的典型用途：

欲在 n 个城市间建立通信网，则 n 个城市应铺 n-1 条线路；但因为每条线路都会有对应的经济成本，而 n 个城市可能有 $n(n-1)/2$ 条线路，那么，如何选择 n-1 条线路，使总费用最少？

数学模型：

顶点——表示城市，有 n 个；

边——表示线路，有 n-1 条；

显然此连通网是一个生成树！

边的权值—表示线路的经济代价；

连通网——表示 n 个城市间通信网。

## 如何求最小生成树

Prim（普里姆）算法

Kruskal（克鲁斯卡尔）算法

Prim算法

归并顶点，与边数无关，适于稠密网。

Kruskal算法

归并边，适于稀疏网。

## 普里姆算法的基本思想——归并顶点

设连通网络 $N = \{V, E\}$

从某顶点 u0 出发，选择与它关联的具有最小权值的边(u0, v)，将其顶点加入到生成树的顶点集合 U 中

每一步从一个顶点在 U 中，而另一个顶点不在 U 中的各条边中选择权值最小的边(u,

v)，把它的顶点加入到U中

直到所有顶点都加入到生成树顶点集合 U 中为止

![](images/p03_c087223ad4888cd556d72f9495e575cf933270ad17306d47a0dbf12eac258abe.jpg)

0

①

②

![](images/p03_757e30b227aa0aa7307d6a7a2a25be06d3b73dead95465e5f964f3b04f47c2c9.jpg)

①

②

![](images/p03_36b960d36fbb654f3c4924c5a1bb1ba488fdaf9e639a1bb515c3989d641fcdc0.jpg)

(a)

![](images/p03_ca3abfae21141f88a39ac54bf525ef21ef35a8bd81ecec984687d49e15c43d1c.jpg)

(d)

(b)  
![](images/p03_9b808157f506084d893780d782f00f76d6daf97c8d93e1a8e27bb0cc41da4070.jpg)  
(c)

(e)

![](images/p03_78063a84d181a9eefc593f552a2dd91fc8b21c80337b6c030ea813d7b085ae8f.jpg)  
(f)

时间复杂度 $\mathrm{O}(|\mathrm{V}|^2)$ 适合顶点少但边稠密的图  
贪心策略：局部最优构成全局最优

## 克鲁斯卡尔算法的基本思想一归并边

设连通网络 $N = \{V, E\}$

构造一个只有 n 个顶点，没有边的非连通图 T = {V，}，每个顶点自成一个连通分量；

在 E 中选最小权值的边,若该边的两个顶点落在不同的连通分量上,则加入 T 中;否则舍去,重新选择;

重复下去，直到所有顶点在同一连通分量上为止。

![](images/p03_a1b0bc165104cc1381e79fa98ad213039e84b40cca60e7e7dd82c9bf7de4111c.jpg)

## 新东方在线

⑤

(a)

0

①

(c)

(b)

(e)

(f)

(g)

(h)

时间复杂度 $O(|E|\log |E|)$ 适合顶点多但边稀疏的图  
贪心策略：局部最优构成全局最优

## 6.5.2 最短路径

典型用途：交通问题。如：城市 A 到城市 B 有多条线路，但每条线路的交通费（或所需时间）不同，那么，如何选择一条线路，使总费用（或总时间）最少？

问题抽象：在带权有向图中 A 点（源点）到达 B 点（终点）的多条路径中，寻找一条各边权值之和最小的路径，即最短路径。

（注：最短路径与最小生成树不同，路径上不一定包含 n 个顶点）

## 最短路径

两种常见的最短路径问题：

一、单源最短路径（一顶点到其余各顶点）：用Dijkstra（迪杰斯特拉）算法二、所有顶点间（任意两顶点之间）的最短路径—用Floyd（弗洛伊德）算法

## Dijkstra 算法的思想——求某顶点到其他顶点最短路径

1. 初始化：先找出从源点 $v_{0}$ 到各终点 $v_{k}$ 的直达路径 $(v_{0}, v_{k})$ ，即通过一条弧到达的路径。

2. 选择：从这些路径中找出一条长度最短的路径（ $v_{0}, u$ ）。

3. 更新：然后对其余各条路径进行适当调整：

若在图中存在弧 $(u,v_{k})$ ，且 $(v_{0},u)+(u,v_{k})<(v_{0},v_{k})$ ，
则以路径 $(v_{0},u,v_{k})$ 代替 $(v_{0},v_{k})$ 。

在调整后的各条路径中，再找长度最短的路径，依此类推。

重要性质：两点之间的最短路径也包含了路径上其他顶点之间的最短路径

![](images/p03_43e72d92b076bdd40d4335173d13bfb1bda1a71bf512f4b88a88fb7d4235f4c2.jpg)

Dijkstra 算法思想  
![](images/p03_ec7c16feed7320bf7b457dff1ef6a2de8cebbd5ccdeac5293e80eb834cb91ba0.jpg)

![](images/p03_21a0fe4103ebde8a2001036782553b57ce824f9accb999dd62816e928af43277.jpg)

<table><tr><td>终点</td><td colspan="4">D[w] 从 $v_0$ 到各终点的长度和最短路径</td></tr><tr><td> $v_1$ </td><td>∞</td><td>∞</td><td>∞</td><td>∞</td></tr><tr><td> $v_2$ </td><td>10 $\{v_0, v_2\}$ </td><td></td><td></td><td>10 $\{v_0, v_2\}$ </td></tr><tr><td> $v_3$ </td><td>∞</td><td>60 $\{v_0, v_2, v_3\}$ </td><td>50 $\{v_0, v_4, v_3\}$ </td><td>50 $\{v_0, v_4, v_3\}$ </td></tr><tr><td> $v_4$ </td><td>30 $\{v_0, v_4\}$ </td><td>30 $\{v_0, v_4\}$ </td><td></td><td>30 $\{v_0, v_4\}$ </td></tr><tr><td> $v_5$ </td><td>100 $\{v_0, v_5\}$ </td><td>100 $\{v_0, v_5\}$ </td><td>90 $\{v_0, v_4, v_5\}$ </td><td>60 $\{v_0, v_4, v_3, v_5\}$ </td></tr><tr><td> $v_6$ </td><td> $v_2$ </td><td> $v_4$ </td><td> $v_3$ </td><td> $v_5$ </td></tr><tr><td>s</td><td> $\{v_0, v_2\}$ </td><td> $\{v_0, v_2, v_4\}$ </td><td> $\{v_0, v_2, v_4, v_3\}$ </td><td> $\{v_0, v_2, v_4, v_3, v_5\}$ </td></tr></table>

## Floyd算法的思想——求各顶点间最短路径

基本思想：递推产生一个 $\mathbf{n}$ 阶方阵序列

$$
A ^ {(- 1)}, A ^ {(0)},..., A ^ {(k)},..., A ^ {(n - 1)}, \text { 其 } A ^ {(k)} [ i ] [ j ]
$$

表示从顶点 $V_{i}$ 到顶点 $V_{j}$ 的路径长度，k 表示绕行第 k 个顶点的运算步骤。

定义一个 $\mathbf{n}$ 阶方阵序列：

$$
A ^ {(- 1)}, A ^ {(0)}, \dots A ^ {(k)}, \dots , A ^ {(n - 1)}
$$

$$
A ^ {(- 1)} [ i ] [ j ] = a r c s [ i ] [ j ]
$$

$$
A ^ {(k)} [ i ] [ j ] = M i n \{A ^ {(k - 1)} [ i ] [ j ], A ^ {(k - 1)} [ i ] [ k ] + A ^ {(k - 1)} [ k ] [ j ] \}, k = 0, 1, 2, \dots , n - 1
$$

![](images/p03_aef9ee2ec8dffcb00d5a8cd8db6bacbf96eafc72ace1618d8efb25093d3540b3.jpg)

$$
A = \left[ \begin{array}{c c c} 0 & 6 & 1 3 \\ 1 0 & 0 & 4 \\ 5 & \infty & 0 \end{array} \right]
$$

<table><tr><td>dist</td><td colspan="3"> $dist^{(-1)}$ </td><td colspan="3"> $dist^{(0)}$ </td><td colspan="3"> $dist^{(1)}$ </td><td colspan="3"> $dist^{(2)}$ </td></tr><tr><td></td><td>V0</td><td>V1</td><td>V2</td><td>V0</td><td>V1</td><td>V2</td><td>V0</td><td>V1</td><td>V2</td><td>V0</td><td>V1</td><td>V2</td></tr><tr><td>V0</td><td>0</td><td>6</td><td>13</td><td>0</td><td>6</td><td>13</td><td>0</td><td>6</td><td>10</td><td>0</td><td>6</td><td>10</td></tr><tr><td>V1</td><td>10</td><td>0</td><td>4</td><td>10</td><td>0</td><td>4</td><td>10</td><td>0</td><td>4</td><td>9</td><td>0</td><td>4</td></tr><tr><td>V2</td><td>5</td><td>∞</td><td>0</td><td>5</td><td>11</td><td>0</td><td>5</td><td>11</td><td>0</td><td>5</td><td>11</td><td>0</td></tr></table>

## 6.5.3 拓扑排序——有向无环图及其应用

有向无环（DAG）图：一个有向图中不存在环，称其为有向无环图

用 DAG 图来描述一个工程或系统的进行过程。

一个工程可以分为若干个子工程，只要完成了这些子工程（活动），就可以导致整个工程的完成。

① AOV 网(Activity On Vertices)—用顶点表示活动的网络

② AOE 网(Activity On Edges)—用边表示活动的网络

比如教学计划的制定

哪些课程是必须先修的，哪些课程是可以并行学习的。

## 拓扑排序算法的思想一重复选择没有直接前驱的顶点

1. 输入 AOV 网络。令 n 为顶点个数。

2. 在 AOV 网络中选一个没有直接前驱（入度为 0）的顶点，输出；

3.从图中删去该顶点，同时删去所有它发出的有向边；

4. 重复以上 2、3 步，直到：

√ 全部顶点均已输出，拓扑有序序列形成，拓扑排序完成；或：

√ 图中还有未输出的顶点，但已跳出处理循环。这说明图中还剩下一些顶点，它们都有直接前驱，再也找不到没有前驱的顶点了。这时 AOV 网络中必定存在有向环。

![](images/p03_6e71dc5ec1ab51bb4215f0088b39c48d95d9fa38e2b3caa0ca8360c61baaf801.jpg)

(a) 有向无环图

![](images/p03_a898801522cfacda4cf8629ce43346716e2b7852d2aa50cc3e0f7fb120f0deb2.jpg)

(b) 输出顶点C4

![](images/p03_35a0730cc0d7d05eab85a2ecf5dec8aeaf8d13719620e5cd4d770481a5f82ec0.jpg)

(c) 输出顶点 $C_0$

![](images/p03_d889e4bfde0cc16a3ad47d60d2e0fca1294cd1f1bb8080de2b284ed6c4b9c107.jpg)

(d) 输出顶点 $C_3$

![](images/p03_c4962b2400a46bd2dcd763e4ece9b064e3f9458dca154bb1aabad69cb417e34e.jpg)

(e) 输出顶点 $C_2$

![](images/p03_0e62e9077df55f03ef8ec50135c8c36b6c70f16f53afdba4a82d30d4dc85572a.jpg)

(f) 输出顶点 $C_1$

![](images/p03_bead438ddbc96d93f33cf20920de4702a73263b363a12ae82a1f12d58b5af150.jpg)

(g) 输出顶点 $C_5$

(h) 拓扑排序完成

最后得到拓扑序列 $\mathbf{C}_4, \mathbf{C}_0, \mathbf{C}_3, \mathbf{C}_2, \mathbf{C}_1, \mathbf{C}_5$ 。满足图中给出的所有前驱和后继关系，对于本来没有这种关系的顶点，如 $\mathbf{C}_4$ 和 $\mathbf{C}_2$ ，也排出了先后次序关系。

## 6.5.4 关键路径

AOE 网：在带权有向图中，以顶点表示事件，有向边表示活动，边上的权值表示完成该活动的开销 (比如花费的时间)，称这种有向图为用边表示活动的网络，简称 AOE 网 AOE 网有两个性质：

① 只有在某顶点所代表的事件发生后，该顶点出发的各有向边所代表的活动才能开始

② 只有在进入某一顶点的所有有向边活动都结束时，该顶点所代表的事件才能发生AOE网中仅有一个入度为0的顶点，称为开始顶点（源点），它表示整个工程的开始。AOE网中也仅存在一个出度为0的顶点，称为结束顶点（汇点），它表示整个工程的结束。

AOE 网中在不破坏上述性质的情况下多个活动可以并行。

## 求关键路径的算法步骤:

1. 求 AOE 网中所有事件的最早发生时间 ve(k);

2. 求 AOE 网中所有事件 Vk 的最迟发生时间 vl(k);

3. 求 AOE 网中所有活动 ai 的最早发生时间 e(i);

4. 求 AOE 网中所有活动 ai 的最迟发生时间 1(i);

5. 求 AOE 网中所有活动差额 d(i)，若 d(i)=0，则活动 ai 是关键活动；

![](images/p03_5d65a3165a595c63be36511e638c69b823dad9673979c5cba7e365ac66d523af.jpg)

<table><tr><td></td><td>V1</td><td>V2</td><td>V3</td><td>V4</td><td>V5</td><td>V6</td></tr><tr><td>ve(i)</td><td>0</td><td>3</td><td>2</td><td>6</td><td>6</td><td>8</td></tr><tr><td>vl(i)</td><td>0</td><td>4</td><td>2</td><td>6</td><td>7</td><td>8</td></tr></table>

<table><tr><td></td><td>a1</td><td>a2</td><td>a3</td><td>a4</td><td>a5</td><td>a6</td><td>a7</td><td>a8</td></tr><tr><td>e(i)</td><td>0</td><td>0</td><td>3</td><td>3</td><td>2</td><td>2</td><td>6</td><td>6</td></tr><tr><td>l(i)</td><td>1</td><td>0</td><td>4</td><td>4</td><td>2</td><td>5</td><td>6</td><td>7</td></tr><tr><td>d(i)</td><td>1</td><td>0</td><td>1</td><td>1</td><td>0</td><td>3</td><td>0</td><td>1</td></tr></table>

## 小结

一．图的基本概念、相关术语（有向图、无向图、简单图、多重图、完全图、子图、（强）连通图、（强）连通分量等16个概念）；

二．图的存储结构（邻接矩阵、邻接表、十字链表、邻接多重表）；

三．图的遍历（广度优先遍历 BFS，深度优先遍历 DFS）

四．最小生成树：Prim，Kruskal算法；

五．最短路径：Dijkstra，Floyd算法；

六．拓扑排序：AOV网

七．关键路径：AOE网

## 第七章 查找

7.1 考纲分析

7.2 顺序、折半、分块查找

7.3 二叉排序树、平衡二叉树、B与B+树

## 7.4 散列表

## 7.1 考纲分析

## 知识点：

线性结构查找（顺序、折半、分块）

树型结构查找（二叉排序树、平衡二叉树、B与B+树）

散列结构查找（散列表）

效率指标（平均查找长度 ASL）

难点：

平衡二叉树的平衡调整；

B 树与 B+树的定义、性质及相关操作

平均查找长度ASL计算

## 7.2 线性结构查找

\- 查找表：由同一类型的数据元素（或记录）构成的集合

● 静态查找表：查找的同时对查找表不做修改操作（如插入和删除）

● 动态查找表：查找的同时对查找表具有修改操作

\- 关键字：记录中某个数据项的值，可用来识别一个记录

\- 主关键字：唯一标识数据元素

\- 次关键字：可以标识若干个数据元素

关键字的平均比较次数，也称平均搜索长度ASL(Average Search Length)

$$
A S L = \sum_ {i = 1} ^ {n} p _ {i} c _ {i}
$$

## n: 记录的个数

pi: 查找第 i 个记录的概率（通常认为 pi=1/n）

ci: 找到第 i 个记录所需的比较次数

## 7.2.1 顺序查找

应用范围：

顺序表或线性链表表示的静态查找表，表内元素之间无序

## 基本思想：

1. 从线性表的一端开始，逐个检查关键字是否满足给定的条件；

2. 若查找到某元素的关键字满足给定条件，则查找成功，返回其位置下标；

3. 若已找遍整个线性表仍未找到符合条件的元素，则返回查找失败的信息；

```c
typedef struct
{
    ElemType *R; // 表基址
    int length; // 表长
} SSTable;
int LocateELem(SqList L, ElemType e)
{
    for (i = 0; i < L.length; i++)
    if (L.elem[i] == e) return i + 1;
    return 0;
```

改进：把待查关键字 key 存入表头（“哨兵”），从后向前逐个比较，可免去查找过程中每一步都要检测是否查找完毕，加快速度。

```c
int Search_Seq( SSTable ST, KeyType key )
{
```

//若成功返回其位置信息，否则返回0

```lisp
ST.R[0].key = key;
for(i=ST.length; ST.R[i].key!=key; --i);
//不用 for(i=n; i>0; --i) 或 for(i=1; i<=n; i++)
return i;
}
```

## 顺序查找的性能分析

1) 查找成功时的平均查找长度（设表中各记录查找概率相等）

```txt
ASL_s(n)=(1+2+ ... +n)/n = n(n+1)/2n=(n+1)/2
```

2) 查找不成功时的平均查找长度

```txt
ASL_f=n+1
```

特点：算法简单，对表结构无任何要求（顺序和链式）n很大时查找效率较低改进措施：非等概率查找时，可按照查找概率进行排序。

$$
\mathsf {A S L} _ {\mathrm{失败}} = \frac {n + \sum_ {i = 1} ^ {n} i}{n + 1} = \frac {n + \frac {n \times (n + 1)}{2}}{n + 1} = \frac {n}{n + 1} + \frac {n}{2}
$$

## 7.2.2 折半查找（二分查找）

![](images/p03_b624de02a167b5bd884c52cfbf86d6b54f1b3d38569986b5db8f99e548a47a2a.jpg)

若 k=R[mid].key，查找成功

若 $\mathrm{k} < \mathrm{R}[\mathrm{mid}]$ .key，则high=mid-1

若 $\mathrm{k} > \mathrm{R}[\mathrm{mid}]$ .key，则low=mid+1

找70

![](images/p03_72cbee8287f8993bed21dcc8f347772a5c2ee7cc9a42c3efa3825a6f39597407.jpg)  
直至 low>high 时，查找失败

![](images/p03_d0fc0879b162291a57eca103513896ef3fa1f460e9c1818d4e09962714b4becb.jpg)

1. 设表长为 n, low、high 和 mid 分别指向待查元素所在区间的上界、下界和中点, k 为给定值

2. 初始时，令 low=1, high=n, mid=(low+high)/2

3. 让 $\mathbf{k}$ 与 mid 指向的记录比较。

若 $\mathrm{k} = \mathrm{R}[\mathrm{mid}]$ .key，查找成功

若 $\mathrm{k} < \mathrm{R}[\mathrm{mid}]$ .key，则high=mid-1

若 k>R[mid].key，则 low=mid+1

4. 重复上述操作，直至 low>high 时，查找失败}
return 0; // 表中不存在待查元素

```txt
int Search_Bin(SSTable ST, KeyType key)
{
    //若找到，则函数值为该元素在表中的位置，否则为0
    low=1; high=ST.length;
    while(low<=high){
    mid=(low+high)/2;
    if(key==ST.R[mid].key) return mid;
    else if(key<ST.R[mid].key) high=mid-1;    //前一子表查找
```

## 折半查找的性能分析一判定树

![](images/p03_fe1e41d575ce15219eb217f5fa5f5494fd0a08428590dfe2f08e66c39be6ec81.jpg)

若所有结点的空指针域设置为一个指向一个方形结点的指针，称方形结点为判定树的外部结点；对应的，圆形结点为内部结点。

## 性能分析

查找过程：

每次将待查记录所在区间缩小一半，比顺序查找效率高,时间复杂度 $O(\log_{2} n)$

适用条件：

采用顺序存储结构的有序表，不宜用于链式结构

## 7.2.3 分块查找

分块有序，即分成若干子表，要求每个子表中的数值都比后一块中数值小（但子表内部未必有序）。

然后将各子表中的最大关键字构成一个索引表，表中还要包含每个子表的起始地址（即头指针）。

![](images/p03_42418261034362196b70cbe788f796e2f047a3dbff70cf31b0d3aa614c5b0053.jpg)

① 对索引表使用折半查找法（因为索引表是有序表）；

② 确定了待查关键字所在的子表后，在子表内采用顺序查找法（因为各子表内部是无序表）；

查找效率： $ASL=L_{b}+L_{w}$

## 对索引表查找的ASL

## 对块内查找的ASL

$$
A S L _ {b s} \cong \log_ {2} (\frac {n}{s} + 1) + \frac {s}{2} \quad (\log_ {2} n \leq A S L _ {b s} \leq \frac {n + 1}{2})
$$

s为每块内部的记录个数，n/s即块的数目

例如，当 $n = 9$ ， $\mathrm{s} = 3$ 时， $\mathrm{ASL}_{\mathrm{bs}} = 3.5,$ 而折半法为3.1,顺序法为5

优点：插入和删除比较容易，无需进行大量移动。

缺点：要增加一个索引表的存储空间并对初始索引表进行排序运算。

适用情况：如果线性表既要快速查找又经常动态变化，则可采用分块查找。

## 7.3 树型结构查找

表结构在查找过程中动态生成

对于给定值key

二叉排序树

若表中存在，则成功返回；

平衡二叉树

![](images/p03_f6a88dc7afdbaf61ae898c80e0f5b7bfb32c370a5cee79d5758de70a5953f237.jpg)

B-树

否则插入关键字等于 key 的记录 B $^{+}$ 树

## 7.3.1 二叉排序树

二叉排序树或是空树，或是满足如下性质的二叉树：

若其左子树非空，则左子树上所有结点的值均小于根结点的值；

若其右子树非空，则右子树上所有结点的值均大于等于根结点的值；

其左右子树本身又各是一棵二叉排序树

下列图形中，哪个不是二叉排序树？

![](images/p03_90e45ee6255456c74499e709799a21f173b09d93713081e422bf6dda486e7af0.jpg)

中序遍历二叉排序树后的结果有什么规律？

![](images/p03_6711217ffd1e7a0b68a2186ef26c9a59fbca6e2098b2d7ffe0b1e31e9b7a6be8.jpg)

3, 12, 24, 37, 45, 53, 61, 78, 90, 100

递增

得到一个关键字的递增有序序列

## 二叉排序树的操作一查找

若查找的关键字等于根结点，成功否则

若小于根结点，查其左子树
若大于根结点，查其右子树
在左右子树上的操作类似

## 7.3.1 二叉排序树-查找-算法思想

1. 若二叉排序树为空，则查找失败，返回空指针。

2. 若二叉排序树非空，将给定值 key 与根结点的关键字 T->data.key 比较：

若 key 等于 T->data.key，则查找成功，返回根结点地址；

![](images/p03_54a71039025158975df159f64e1465ee0a5768c5630a9060de8877799da5b80d.jpg)

若 key 小于 T->data.key，则进一步查找左子树；

若 key 大于 T->data.key，则进一步查找右子树。

## BSTree SearchBST(BSTree T, KeyType key)

if((!T) || key==T->data.key) return T;

else if (key<T->data.key) return SearchBST(T->lchild,key); //在左子树中继续查找
else return SearchBST(T->rchild,key); //在右子树中继续查找

## } // SearchBST

## 二叉排序树的操作一插入

若二叉排序树为空，则插入结点应为根结点否则，继续在其左、右子树上查找

√ 树中已有，不再插入

√ 树中没有，查找直至某个叶子结点的左子树或右子树为空为止，则插入结点应为该叶子结点的左孩子或右孩子

插入的元素一定在叶结点上

插入结点20

![](images/p03_3dbfdb334e7aab91cf15a431ba976e3af091a848151515c285c2d453efe0f93d.jpg)

---

<!-- 分块 04: p175-232 -->

## 二叉排序树的操作一生成

从空树出发，经过一系列的查找、插入操作之后，可生成一棵二叉排序树

{10, 18, 3, 8, 12, 2, 7}

![](images/p04_bdb83b976ec802b1b3491390588aafb58b99f2e285b649155a5a2ef8ecbbbc7b.jpg)

不同插入次序的序列生成不同形态的二叉排序树

40, 24, 12, 37, 55

12, 24, 37, 40, 55

![](images/p04_337e67bfa40a8de40425caebed629175425f4a147fcf09b7cd600af41a06da83.jpg)

## 二叉排序树的操作一删除

将因删除结点而断开的二叉链表重新链接起来防止重新链接后树的高度增加

\- 删除叶结点，只需将其双亲结点指向它的指针清零，再释放它即可。

\- 被删结点缺右子树，可以拿它的左子女结点顶替它的位置，再释放它。

\- 被删结点缺左子树，可以拿它的右子女结点顶替它的位置，再释放它。

\- 被删结点左、右子树都存在，可以在它的右子树中寻找中序下的第一个结点(关键码最小)，用它的值填补到被删结点中，再来处理这个结点的删除问题。

新东方在线

![](images/p04_112512ab84af8f3f45ce1172b24f2fcf264f13c01e31acde0545f460569e875b.jpg)

查找的性能分析

平均查找长度和二叉树的形态有关，即，

最好： $\log_2\mathbf{n}$ （形态匀称，与二分查找的判定树相似）

最坏： $(\mathbf{n} + 1) / 2$ （单支树）

第i层结点需比较i次。在等概率的前提下，上述两图的平均查找长度为：

$\sum_{i=1}^{n}p_{i}c_{i}=(1+2\times2+3\times2)/5=2.2$ （左图）时间复杂度：O(h);

$\sum_{i=1}^{n} p_i c_i = (1 + 2 + 3 + 4 + 5) / 5 = 3$ （右图）时间复杂度：O(n);

## 问题：

如何提高二叉排序树的查找效率？

尽量让二叉树的形状均衡

![](images/p04_bbe2e3a0bc478040670786fe1edca8d5f7241d5e1ab23bf738eb9b220d122337.jpg)

左、右子树是平衡二叉树；

所有结点的左、右子树深度之差的绝对值 $\leqslant 1$

平衡因子：该结点左子树与右子树的高度差

判断下列二叉树是否 AVL 树？

![](images/p04_7732a14e0ba9f0f6653c4c719fc779911752cb49e0c83f32de1b2fce718e9dfd.jpg)  
(a) 平衡树

![](images/p04_631f3aced90a09aca4602421895475a1141833f6a8c30b24e4b645644c78e127.jpg)  
(b) 不平衡树

## 7.3.2 平衡二叉树

如果在一棵 AVL 树中插入一个新结点，就有可能造成失衡，此时必须重新调整树的结构，使之恢复平衡。我们称调整平衡过程为平衡旋转。

√ LL 平衡旋转

√ RR 平衡旋转

![](images/p04_7c61f767dfccd7bf8a1fb798e42f04ed544cbedc1336c3c087388b9f8814509f.jpg)

√ LR 平衡旋转

√ RL 平衡旋转

1）LL 平衡旋转：

若在 A 的左子树的左子树上插入结点，使 A 的平衡因子从 1 增加至 2，需要进行一次顺时针旋转。

(以 B 为旋转轴)

![](images/p04_f91421998647bfd56f04ba0f1b726b65a41d5722d6cb5ffc1c1b733db29b8a9e.jpg)

2）RR平衡旋转：

若在 A 的右子树的右子树上插入结点, 使 A 的平衡因子从 -1 增加至

-2，需要进行一次逆时针旋转。

(以 B 为旋转轴)

![](images/p04_e0bc92d52dd2765d53f526d12b36fd352557e01c021a262f1afa9d2328402e87.jpg)

3）LR平衡旋转：

若在 A 的右子树的左子树上插入结点，使 A 的平衡因子从 -1 增加至 -2，需要先进行顺时针旋转，再逆时针旋转。

(以插入的结点 C 为旋转轴)

4）RL平衡旋转：

![](images/p04_a2f6e665b80edee6b2beb419ccd15e16edc645381d7dbee0f21174b551c7b337.jpg)

若在 A 的左子树的右子树上插入结点，使 A 的平衡因子从 1 增加至 2，需要先进行逆时针旋转，再顺时针旋转。

(以插入的结点 C 为旋转轴)

![](images/p04_3ddee3abc718f72198a7423474699ccc82b0ec08fa79d8d6fd7b45ee8f64bb28.jpg)

请将下面序列构成一棵平衡二叉排序树

(13, 24, 37, 90, 53)

↓ ↓ ↓ ↓ ↓请将下面序列构成一棵平衡二叉排序树（77,67,47,87,97,57,7,27,17,37）

![](images/p04_06582cae75249bdbc6c802c89a09a33785a9ed0d5f84d20093d4e6e1f210f13c.jpg)

![](images/p04_e9a31ed827a49138afea4b0a986dae369e2890b91bd5af70d4364cbec8563997.jpg)

## 7.3.3 B树

B 树（B-tree, B-树）是所有结点的平衡因子均等于 0 的多路查找树，下图是一棵 3 阶 B 树，其中底层方形结点表示叶结点，这些结点中实际没有存储任何信息

新东方在线

![](images/p04_f67e21e440fffe5efa28dd64020d6427ed8f451acdf28444e36794ec0aa52f0e.jpg)

![](images/p04_6774fcad6083b29998ab5451a7adb1d48d710d18eb52aa036a8b539e8f3f3280.jpg)

注意：

B 树查找主要适用于因数据量太大无法全部放入计算机内存的数据的查找

B 树是为磁盘访问设计的多路平衡搜索树，一个 B 树结点通常和一个完整的磁盘页一样大，每次查询到的结点深度即为 I/O 操作的次数

B 树每个结点都设关键字个数的上下限的原因是因为想尽可能保证一个结点就是一个完整磁盘页，从而降低 I/O 操作次数来保证效率

B 树（B-树）又称多路平衡查找树，B 树中所有结点的孩子结点的最大值为 B 树的阶，通常用 m 来表示，一棵 m 阶 B 树或者是空树，或者是满足下列特性的 m 叉树：

① 树中每个结点至多有 m 棵子树（即至多含有 m-1 个关键字）

② 若根结点不是终端结点，则至少有两棵子树

③ 除根结点外的所有非叶结点至少“.m/2.”棵子树（即至少有“.m/2.-1”个关键字）

④ 所有非叶结点结构如下：

$$
\mathsf {n} \quad P _ {0} \quad K _ {1} \quad P _ {1} \quad K _ {2} \quad P _ {2} \quad \dots \dots \quad K _ {n} \quad P _ {n}
$$

其中 Ki（i=1,2,...,n）为结点关键字，且满足 K1<K2<...<Kn；Pi(i=0,1,...,n)为指向子树根结点的指针，且 P(i-1)所指子树中所有结点的关键字均小于 Ki，Pi 所指子树中所有结点的关键字均大于 Ki；n 为结点中的关键字个数；

⑤ 所有叶结点都出现在同一层上，并且不带信息（可以看做是外部结点，实际这些结点不存在，指向这些结点的指针为空）

## B 树的高度（磁盘存取次数）

对任意一棵包含 $\mathbf{n}$ 个关键字，高度为 $\mathbf{h}$ 、阶数为 $\mathbf{m}$ 的B树有：

a)此B树每个结点最多有m棵子树，m-1个关键字，故有

$$
n \leq (m - 1) * (1 + m + m ^ {2} + \dots + m ^ {h - 1})
$$

$n \leq m^{h} - 1$ 可得： $h \geq \log_{m}(n + 1)$

b) 若让每个结点中关键字个数达到最少，则容纳同样多关键字的 B 树的高度达到最大，由 B 树定义有：第 1 层至少有 1 个结点，第 2 层至少 2 个结点，第 3 层至少有 $2\left[\frac{m}{2}\right]$ 个结点，第 4 层至少有 $2\left[\frac{m}{2}\right]^2$ 个结点，第 $h + 1$ 层至少有 $2\left[\frac{m}{2}\right]^{h - 1}$ 个结点，按最少的关键字（最高深度）求得的叶结点个数一定 $\leqslant$ 实际叶结点，即有 $2\left[\frac{m}{2}\right]^{h - 1} \leq n + 1$ 反求 $h$ 可得 $h \leq \log_{\left[\frac{m}{2}\right]} \left(\frac{n + 1}{2}\right) + 1$

注意：B树的高度不包括最后的不带任何信息的叶结点所处的那一层

## B树的查找

在 B 树上进行查找和二叉排序树很相似，只是每个结点都是多个关键字的有序表，在每个结点所做的不是两路分支决定，而是多路分支决定。

B 树查找的基本步骤:

① 从 B 树根结点开始，先在当前结点上进行查找（有序表的查找），若找到则查找成功

② 若没有找到，则按照对应的指针信息到所指的子树中进行查找，若找到则成功，没找到则继续深入到某子树查找，以此类推，直到查找为止

如查找：30 15 16 53

## B树的插入

在 B 树上进行插入和平衡二叉树插入很相似，也是先利用查找算法找到待插入位置，然后执行插入操作，不同于平衡二叉树每次插入检查平衡，B 树每次插入后要检查插入后结点是否满足 B 树定义（主要是关键字的上限）

将关键字 key 插入到 B 树的过程如下:

1. 利用 B 树查找算法，定位关键字 key 要插入的结点，该结点一定是最底层的非叶结点

2. 将 key 按照关键字大小关系，插入到指定位置，然后检查该结点关键字个数是否在“ $\left[\frac{m}{2}\right] - 1, m - 1$ ”区间内，若在则直接插入若超出范围，则执行分裂操作。

分裂操作：

取一个新结点，将插入 key 后的原结点从中间位置分为两个部分，左部分包含的关键字放在原结点中，右部分包含的关键字放在新结点中，中间位置的结点插入到原结点的父结点中。若插入父结点后导致父结点关键字个数超出上限，则继续对父结点执行分裂操作，直到所有结点的关键字都在区间 “ $\left[\frac{m}{2}\right]-1,m-1$ ” 内，若上述连续分裂操作执行到根结点，则 B 树高度增 1

【例】对 m=3 的 B 树，则关键字个数 n 取值区间为 $[1,2]$ ，如图所示，当插入关键字 60 后，显然关键字个数超出上限，故会有如下分裂操作：

![](images/p04_f03ae39e574cd369ad817a262a3405fc3c614067d8b91973b6369c0c16c8517a.jpg)

## B树的删除

与平衡二叉树上的删除类似，但要注意检查删除后的结点是否满足 B 树定义，即关键字个数在区间 “ $\left[\frac{m}{2}\right]-1,m-1$ ” 内，若超出下限，则进行合并操作。

当删除的关键字 key 不在终端结点（最底层非叶结点）时，有如下几种情况：

① 如果小于 key 的子树的关键字个数 $>[\frac{m}{2}] - 1$ ，则找到 k 的前驱值 k'，并用 k' 来取代 k，再递归的删除 k' 即可；

② 如果大于 key 的子树的关键字个数 $>\left[\frac{m}{2}\right]-1$ ，则找到 k 的后继值 $k'$ ，并用 $k'$ 来取代 k，再递归的删除 $k'$ 即可；

③ 如果前后两个子树的关键字均为 $\left[\frac{m}{2}\right] - 1$ ，则直接将两个子结点合并，再删除 $k$ 即可。

【例】某 4 阶 B 树的一部分如图，删除 70 结点的调整为：

![](images/p04_ccf80821a6ec13c035b60187e39d7fab6ce2fa6648a20e303d3b65d844a48d9f.jpg)

关键字 key 在终端结点（最底层非叶结点）时，有如下几种情况：

①关键字够多，直接删除关键字：关键字个数 $>\left[\frac{m}{2}\right]-1$ ，则表明删除该关键字后仍然满足B树定义，此时直接删除关键字即可；

②自身关键字不够，兄弟够借，借兄弟结点的关键字：删除前结点关键字个数

$= \left[\frac{m}{2}\right] - 1$ ，且结点相邻的右（左）兄弟结点的关键字个数 $> \left[\frac{m}{2}\right] - 1$ ，需要调整该结点、右（左）兄弟结点以及其父结点，以达到新的平衡；

【例】某 4 阶 B 树的一部分如图，删除 65 结点的调整为：

![](images/p04_6184fb83740fd757f9ca6d6d8d49a4c4e114a861a890642e28bea6f609984329.jpg)

③ 自身不够，兄弟也不够借，进行结点合并：此时被删除结点和其左右兄弟结点的关键字 $= \left[\frac{m}{2}\right] - 1$ 则将关键字删除后与右（左）兄弟结点及双亲结点的关键字进行合并。

【例】某4阶B树的一部分如图，删除5结点的调整为：

![](images/p04_2a19981bfb97af72d35279d249437c7c8ab734bc2e4e48b796d4f448d84f0c83.jpg)

在合并过程中，双亲结点的关键字会减少，若双亲结点关键字超出 B 树定义下限，则继续进行调整操作；

若上述合并操作一直持续到根结点，且令根结点的关键字减少到0，则直接将根结点删除，合并后的新结点是新的根结点，且此时B树高度-1

## 7.3.4 B+树

B + 树是应数据库所需而出现的一种 B 树的变形树, 一棵 m 阶的 B + 树满足下列条件:

① 每个分支结点最多有 m 棵子树（子结点）

② 若根结点不空则至少有两棵子树，其他每个分支结点至少有“[m/2]”棵子树

③ 结点的子树个数与关键字个数相等

④ 所有叶结点包含全部关键字及指向相应的记录的指针，而且叶结点中将关键字按大小顺序排列，并且相邻的结点按大小顺序相互链接起来

⑤ 所有分支结点（可看成索引的索引）中仅包含它的各个子结点（下一级索引块）中关键字的最大值及指向其子结点的指针

![](images/p04_1bb986e9b0c4a29b3e47c57fa95e5a9fded2504e91c39c906729c45f39be6f2d.jpg)

1. m 阶 B 树与 m 阶 B + 树的对比:

① 在 $\mathbf{B}+$ 树中具有 $\mathbf{n}$ 个关键字的结点只含有 $\mathbf{n}$ 棵子树，即每个关键字对应一棵子树；而 $\mathbf{B}$ 树中 $\mathbf{n}$ 个关键字的结点含有 $\mathbf{n}+1$ 棵子树

②在 $\mathbf{B} +$ 树中每个非根结点关键字个数 $\mathbf{n}$ 的范围是 $[\frac{m}{2}] \leq n \leq m$ （根结点 $1 \leqslant n \leqslant m$ ），而 $\mathbf{B}$ 树中 $\mathbf{n}$ 的范围是 $[\frac{m}{2}] - 1 \leq n \leq m - 1$ ，（根结点 $1 \leqslant n \leqslant m - 1$ ）；

③在 B + 树中叶结点包含信息，所有非叶结点仅起到索引作用；而 B 树中叶结点不包含任何信息，非叶结点本身就是记录，不再只是索引；

④ B + 树中叶结点包含了全部关键字，即非叶结点中出现的关键字也会出现在叶结点中；而在 B 树中，叶结点包含的关键字和其他结点的关键字不重复

![](images/p04_27430dfe1b762782e29892d131d7ea4e3fd61bf552e635535e672c8361339d15.jpg)

2. B+树的查找

B + 树中有两个头指针：一个指向根结点，另一个指向关键字最小的叶结点，因此可以对 B + 树执行两种查找算法：

① 按最小关键字开始进行顺序查找

② 从根结点开始进行多路查找

注意：

● B + 树的查找、插入和删除操作和 B 树基本类似；

\- 查找时的不同之处在于如果非叶结点上关键字的值等于给定值时并不终止，而是继续向下查找直到叶结点上的该关键字为止；

\- 因此在 $\mathrm{B}+$ 树查找时，无论查找成功与否，每次查找都是一条从根结点到叶结点的路径，始终有平均查找长度 $\mathrm{ASL}=\mathrm{O}\left(\mathrm{h}\right)$

## 7.4 散列表

基本思想：记录的存储位置与关键字之间存在对应关系，Loc(i)=Hash(key\_i)→散列(哈希)函数

散列表(哈希表): 按上述思想构造的表

![](images/p04_845bcc37dd3aecb9a50e183fbddff690a87df1926d54c3fbe5e94f45ab607926.jpg)

优点：查找速度极快 O(1)，查找效率与元素个数 n 无关

散列函数求得的地址不一定都是内存地址，也可以是数组下标、索引等

散列函数可能会把两个或多个不同的关键字映射到同一个地址，此时称为“冲突”，这些发生碰撞的不同关键字称为同义词

key1 ≠ key2，但 H(key1)=H(key2)

这些发生碰撞的不同关键字称为同义词(具有相同函数值的两个关键字)

为避免 “冲突”，我们要尽可能设计好的散列函数；

理想情况下，对散列表进行查找的时间复杂度为 O(1), 即与表中元素个数无关;

## 7.4.1 散列函数的构造

要求：

\- 散列函数的定义域必须包含全部需要存储的关键字，值域必须落在散列表的地址范围内；

\- 散列函数计算出来的地址应该能等概率、均匀的分布在整个地址空间，从而减少冲突的发生；

\- 散列函数本身要尽可能简单，能够在较短时间内计算出任一关键字对应的散列地址；

1. 直接定址法

2. 除留取余法

3. 数字分析法

4. 平方取中法

5.折叠法

## 1. 直接定址法：

Hash(key) = a · key + b (a、b 为常数)

优点：以关键码 key 的某个线性函数值为散列地址，不会产生冲突。

缺点：要占用连续地址空间，空间效率低。

例：{100，300，500，700，800，900}，散列函数 Hash(key)=key/100

![](images/p04_c69862a8203ae4a843e62356fc19819017a9603752836ac6f5a3768707e941ce.jpg)

## 2. 除留取余法：

Hash(key)=key % p (p 是一个整数)

关键：如何选取合适的 $\mathbf{p}$ ？

技巧：设表长为 $\mathbf{m}$ ，取 $p\leqslant m$ 且为质数

## 3. 数字分析法：

每次取 key 中分布均匀的若干位作为散列地址

例如每次取 key 中的百位和个位数字作为散列地址，

H(1234)=24, H(6457)=47, H(876543)=53

注意：

◆ 为保证等概率分布，选取的位必须保证关键字均匀分布

◆ 此方法适合于已知的关键字集合

◆ 若更换关键字集合，则需要重新构造新的散列函数

## 4. 平方取中法：

每次取关键字 key 的平方值的中间几位作为散列地址，具体位数取决于实际情况例如 $25^{2} = 625$ ， $\mathrm{H}(25) = 65$

注意：

此方法得到的散列地址与关键字的每一位都有关系，使得散列地址分布比较均匀适用于关键字位数过少或每一位取值不够均匀的情况

## 5. 折叠法：

将关键字分割成位数相同的几部分，然后取这几部分的叠加和作为散列地址例如分割位数取2，有 $\mathrm{H}(123456) = 12 + 34 + 56 = 102$

注意：

此方法适用于关键字位数多，且关键字每一位上数字分布大致均匀的情况。

构造散列函数考虑的因素：

① 执行速度（即计算散列函数所需时间）；

② 关键字的长度；

③ 散列表的大小；

④ 关键字的分布情况；

⑤ 查找频率。

例：{53,19,2,31,20,8,18}按散列函数 Hash(key)=key%13 构造散列表：

<table><tr><td rowspan="2">散列地址关键字</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td></tr><tr><td></td><td>53</td><td>2</td><td></td><td></td><td>31</td><td>19</td><td>20</td><td>8</td><td></td><td></td><td></td><td></td></tr></table>

H(31)=31%13=5;

H(18)=18%13=5;

“冲突”如何处理？

## 1. 开放定址法（开地址法）

基本思想：有冲突时就去寻找下一个空的哈希地址，只要哈希表足够大，空的哈希地址总能找到，并将数据元素存入。

$H_{i}=(Hash(key)+d_{i})\%\ m$ (1≤i<m)

1. 线性探测法

2. 平方探测法

3. 伪随机探测法

## ①线性探测法

关键码集为 $\{47, 7, 29, 11, 16, 92, 22, 8, 3\}$ ,

设：散列表表长为 m=11；

散列函数为 Hash(key)=key % 11

<table><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td></tr><tr><td>11</td><td>22</td><td></td><td>47</td><td>92</td><td>16</td><td>3</td><td>7</td><td>29</td><td>8</td><td></td></tr></table>

① 47、7、11、16、92 没有冲突

② Hash(29)=7，有冲突，由 H1=(Hash(29)+1)% 11=8，散列地址 8 为空，因此将 29 存入

## ③ 3 连续移动了两次

优点：只要散列表未被填满，保证能找到一个空地址单元存放有冲突的元素。

缺点：可能使第 i 个散列地址的同义词存入第 i+1 个地址，这样本应存入第 i+1 个散列地址的元素变成了第 i+2 个散列地址的同义词，……，产生“聚集”现象，降低查找效率。

解决方案：二次探测法

②平方探测法

关键码集为 $\{47, 7, 29, 11, 16, 92, 22, 8, 3\}$ ，设：

散列函数为 Hash(key)=key % 11

$H_{i}=(Hash(key)+d_{i})\%\ m$

其中：m 为散列表长度，m 要求是某个 $4k+3$ 的质数；

$d_{i}$ 为增量序列 $1^{2}$ , $-1^{2}$ , $2^{2}$ , $-2^{2}$ , ..., $q^{2}$

<table><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td></tr><tr><td>11</td><td>22</td><td>3</td><td>47</td><td>92</td><td>16</td><td></td><td>7</td><td>29</td><td>8</td><td></td></tr></table>

Hash(3)=3，散列地址冲突，由

$H_{1}=(Hash(3)+1^{2})\%\ 11=4$ ，仍然冲突；

$H_{2}=(Hash(3)-1^{2})\%\ 11=2$ ，找到空的散列地址，存入。

③伪随机序列法

$H_{i}=(Hash(key)+d_{i})\%\ m$ ( $1\leq i<m$ )

其中： $\mathbf{m}$ 为散列表长度

$d_{i}$ 为（伪随机序列）

## ④再散列法

$H_{i}=((Hash(key)+i*Hash2(key))\%\ m$

其中：m 为散列表长度，i 为冲突次数

## 2. 拉链法（链接法）

基本思想：相同散列地址的记录链成一单链表，m 个散列地址就设 m 个单链表，然后用一个数组将 m 个单链表的表头指针存储起来，形成一个动态的结构

关键码集为

$\{19,14,23,1,68,20,84,55,11,10,27,79\}$ ,

设：散列表表长为 $m = 13$

散列函数为 Hash(key)=key % 13

ASL\_s = (1\*6+2\*4+3\*1+4\*1) / 12 = 21/12 = 1.75;

ASL\_f=(4+2+2+1+2+1)/13=12/13=0.92;

![](images/p04_057f99317334fbe70e88286a6fe3a9ce15745bad3cdd8befd5f953ffdc3da7ce.jpg)

## 链地址法的优点：

非同义词不会冲突，无“聚集”现象

链表上结点空间动态申请，更适合于表长不确定的情况

## 7.4.2 散列表的查找和性能分析

ASL=(1\*6+2+3\*3+4+9)/12=2.5

已知一组关键字(19,14,23,1,68,20,84,27,55,11,10,79)

散列函数为：H(key)=key % 13，散列表长为 m=16，

设每个记录的查找概率相等

(1) 用线性探测再散列处理冲突，即 $\mathrm{Hi} = (\mathrm{H}(\mathrm{key}) + \mathrm{di})\% \mathrm{m}$

<table><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td></tr><tr><td></td><td>14</td><td>1</td><td>68</td><td>27</td><td>55</td><td>19</td><td>20</td><td>84</td><td>79</td><td>23</td><td>11</td><td>10</td><td></td><td></td><td></td></tr><tr><td>1</td><td>2</td><td>1</td><td>4</td><td>3</td><td>1</td><td>1</td><td>3</td><td>9</td><td>1</td><td>1</td><td>3</td><td></td><td></td><td></td><td></td></tr></table>

$\mathrm{H}(19) = 6$ $\mathrm{H}(27) = 1$ 冲突， $\mathrm{H}1 = (1 + 1)\% 16 = 2$

H(14)=1

冲突， $\mathrm{H2 = (1 + 2)\% 16 = 3}$

H(23)=10

冲突，H3=(1+3)%16=4

$\mathrm{H}(1) = 1$ 冲突， $\mathrm{H}1 = (1 + 1)\% 16 = 2$

H(68)=3

H(20)=7

(2) 用链地址法处理冲突

$$
\mathrm{ASL} = (1 ^ {*} 6 + 2 ^ {*} 4 + 3 + 4) / 1 2 = 1. 7 5
$$

关键字(19,14,23,1,68,20,84,27,55,11,10,79)

新东方在线

![](images/p04_13e84d5c7eaa1bb8ba6812dae32e40cad5e7ea1078c951a5d1d226d64c5a9e83.jpg)

使用平均查找长度 ASL 来衡量查找算法，ASL 取决于

$\checkmark$ 散列函数

√ 处理冲突的方法

![](images/p04_3a2cc5c414fbaeea1fc1774207b72df93b7dd584f5b6952f3034b218f6950a66.jpg)

√ 散列表的装填因子

$\alpha$ 越大，表中记录数越多，说明表装得越满，发生冲突的可能性就越大，查找时比较次数就越多。

$$
\alpha = \frac {\text {表中填入的记录数} \mathbf {n}}{\text {散列表的长度} \mathbf {m}}
$$

## 小结

1. 熟练掌握顺序表和有序表（折半查找）的查找算法及其性能分析方法；

2. 熟练掌握二叉排序树的构造和查找算法及其性能分析方法；

3. 熟练掌握二叉排序树的插入算法，掌握删除方法；

4. 掌握平衡二叉树、B 树、B+树的定义和性质；

5. 熟练掌握散列函数（除留余数法）的构造

6. 熟练掌握散列函数解决冲突的方法及其特点。

开放地址法（线性探测法、二次探测法）

链地址法

给定实例计算平均查找长度 ASL，ASL 依赖于装填因子 $\alpha$

## 第八章 排序

8.1 考纲分析

8.2 插入排序：直接插入、折半插入、希尔

8.3 交换排序：冒泡、快速

8.4 选择排序：简单选择、堆

8.5 归并排序与基数排序

## 8.1 考纲分析

知识点：

掌握排序的基本概念和各种排序方法的特点，并能加以灵活应用

熟练掌握直接插入排序、折半插入排序、冒泡排序、直接选择排序、快速排序的排序算法及其性能分析

掌握希尔排序、归并排序、堆排序、基数排序的方法及其性能分析

难点：

各种排序算法的比较：排序算法思想、过程、复杂度、稳定性

代码必须熟练

## 概述

1. 什么是排序？

将一组杂乱无章的数据按一定规律顺次排列起来。

![](images/p04_1b3f99f32e2da6af756d901dc740b1f648eb201685d11fd4112357e6d137f7ff.jpg)

![](images/p04_18313558f95397b1cc4a16157bd85aafe09cdb78a5098d14236c0149fc3eb8b4.jpg)

2. 排序的目的是什么？——便于查找！

3. 什么叫内部排序？什么叫外部排序？

若待排序记录都在内存中，称为内部排序；

若待排序记录一部分在内存，一部分在外存，则称为外部排序。

注：外部排序时，要将数据分批调入内存来排序，中间结果还要及时放入外存，显然外部排序要复杂得多。

4. 排序算法的好坏如何衡量？

## 时间效率

排序速度（比较次数与移动次数）

## 空间效率

占内存辅助空间的大小

## 稳定性

A 和 B 的关键字相等，排序后 A、B 的先后次序保持不变，则称这种排序算法是稳定的。

## 8.2 插入排序

## 基本思想：

每步将一个待排序的对象，按其关键码大小，插入到前面已经排好序的一组对象的适当位置上，直到对象全部插入为止。

即边插入边排序，保证子序列中随时都是排好序的

不同的具体实现方法导致不同的算法描述 最简单的排序法！

直接插入排序（基于顺序查找）

折半插入排序（基于折半查找）

希尔排序（基于逐趟缩小增量）

## 8.2.1 直接插入排序

例（13，6，3，31，9，27，5，11）

排序过程：整个排序过程为 n-1 趟插入，即先将序列中第 1 个记录看成是一个有序子序列，然后从第 2 个记录开始，逐个进行插入，直至整个序列有序。

【13】, 6, 3, 31, 9, 27, 5, 11  
【6, 13】, 3, 31, 9, 27, 5, 11  
【3, 6, 13】, 31, 9, 27, 5, 11  
【3, 6, 13, 31】, 9, 27, 5, 11  
【3, 6, 9, 13, 31】, 27, 5, 11  
【3, 6, 9, 13, 27, 31】, 5, 11  
【3, 5, 6, 9, 13, 27, 31】, 11  
【3, 5, 6, 9, 11, 13, 27, 31】

\*表示后一个25

(21, 25, 49, 25\*, 16, 08)

将序列存入顺序表 L 中，将 L.r[0]作为哨兵

初态：

## 完成!

$i = 2$ $i = 3$ $i = 4$ $i = 5$ $i = 6$

插入排序的基本步骤：

1. 在 R[1..i-1] 中查找 R[i] 的插入位置，

R[1..j].key < R[i].key < R[j+1..i-1].key;

2. 将 R[j+1..i-1] 中的所有记录均后移一个位置；

3. 将 R[i] 插入到 R[j+1] 的位置上。

void InsertSort(SqList &L)

{int i,j;
for(i=2;i<=L.length;++i)
    if(L.r[i].key<L.r[i-1].key)//将 L.r[i]插入有序子表
    {L.r[0]=L.r[i]; // 复制为哨兵
    L.r[i]=L.r[i-1];
    for(j=i-2; L.r[0].key<L.r[j].key;--j)
    L.r[j+1]=L.r[j]; // 记录后移
    L.r[j+1]=L.r[0]; //插入到正确位置
    }
}

## 算法分析

设对象个数为 $n$ ，则执行n-1趟比较次数和移动次数与初始排列有关最好（有序）情况下：每趟只需比较1次，不移动总比较次数为 $\mathbf{n - 1}$

for(i=2; i<=L.length; ++i)

if(L.r[i].key<L.r[i-1].key)

![](images/p04_e29c4ac9d85db88e4c580a844c20394d78d275ccdd8557209b5fb614a7c07ea7.jpg)

最坏（逆序）情况下：第 $i$ 趟比较 $i$ 次，移动 $i + 1$ 次

新东方在线

比较次数： $\sum_{i = 2}^{n}i = \frac{(n + 2)(n - 1)}{2}$

移动次数： $\sum_{i = 2}^{n}(i + 1) = \frac{(n + 4)(n - 1)}{2}$

if(L.r[i].key<L.r[i-1].key) { L.r[0]=L.r[i]; // 复制为哨兵 L.r[i]=L.r[i-1]; .... L.r[j+1]=L.r[0]; // 插入到正确位置 }

$\bullet$ 时间复杂度为 $\mathrm{O}(n^2)$

\- 空间复杂度为 O(1)

● 是一种稳定的排序方法

直接插入排序

![](images/p04_b977a792c1b7bb2ed60c56a73e2c27c7a9716b99f361ebac9080f2b3b62777a8.jpg)

折半插入排序

8.2.2 折半插入排序

![](images/p04_e21cb0bd1678b6a155129a3f26e4e0a26338453b927899d08dc104456f5d2f23.jpg)

![](images/p04_fd7f43bc844c4d3873a5853490f9c7229cd0bcd344f75f85bfcd51c4bb148616.jpg)

```txt
void BInsertSort (SqList &L)
{ for (i = 2; i <= L.length; ++i)
    { L.r[0] = L.r[i]; low = 1; high = i - 1;
    while (low <= high)
    { m = (low + high) / 2;
    if (L.r[0].key < L.r[m].key) high = m - 1;
    else low = m + 1;
    }
    for (j = i - 1; j >= high + 1; -- j) L.r[j + 1] = L.r[j];
    L.r[high + 1] = L.r[0];
    }
} // BInsertSort
```

新东方在线

![](images/p04_da941277842ac4b7348a9ce4006e503f9be9b330246cdccbf561d61d9431a744.jpg)

折半查找比顺序查找快，所以折半插入排序就平均性能来说比直接插入排序要快。

它所需要的关键码比较次数与待排序对象序列的初始排列无关，仅依赖于对象个数。

在插入第 $i$ 个对象时，需要经过 $\lfloor \log_2 i \rfloor + 1$ 次关键码比较，才能确定它应插入的位置。

当 $n$ 较大时，总关键码比较次数比直接插入排序的最坏情况要好得多，但比其最好情况要差

在对象的初始排列已经按关键码排好序或接近有序时，直接插入排序比折半插入排序执行的关键码比较次数要少

折半插入排序的对象移动次数与直接插入排序相同，依赖于对象的初始排列

\- 减少了比较次数，但没有减少移动次数

● 平均性能优于直接插入排序

时间复杂度为 $\mathrm{O}(n^2)$

空间复杂度为O(1)

是一种稳定的排序方法

## 8.2.3 希尔排序

算法思想的出发点：

直接插入排序在基本有序时，效率较高

在待排序的记录个数较少时，效率较高

## 基本思想：

先将整个待排记录序列分割成若干子序列，分别进行直接插入排序，待整个序列中的记录“基本有序”时，再对全体记录进行一次直接插入排序。

技巧：子序列的构成不是简单地“逐段分割”，而将相隔某个增量 dk 的记录组成一个子序列让增量 dk 逐趟缩短（例如依次取 5,3,1）直到 dk=1 为止。

优点：小元素跳跃式前移最后一趟增量为1时，序列已基本有序平均性能优于直接插入排序

例：关键字序列 T=(49, 38, 65, 97, 76, 13, 27, 49\*, 55, 04)

<table><tr><td>r[i]</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td></tr><tr><td>初态:</td><td></td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td><td>13</td><td>27</td><td>49*</td><td>55</td><td>04</td></tr><tr><td>第1趟 (dk=5)</td><td></td><td>13</td><td>27</td><td>49*</td><td>55</td><td>04</td><td>49</td><td>38</td><td>65</td><td>97</td><td>76</td></tr><tr><td>第2趟 (dk=3)</td><td></td><td>13</td><td>04</td><td>49*</td><td>38</td><td>27</td><td>49</td><td>55</td><td>65</td><td>97</td><td>76</td></tr><tr><td>第3趟 (dk=1)</td><td></td><td>04</td><td>13</td><td>27</td><td>38</td><td>49*</td><td>49</td><td>55</td><td>65</td><td>76</td><td>97</td></tr></table>

√ dk 值较大，子序列中对象较少，速度较快；

√ dk 值逐渐变小，子序列中对象变多，但大多数对象已基本有序，所以排序速度仍然很快。

dk 值依次装在 dlta[t] 中
void ShellSort(SqList &L, int dlta[], int t) { // 按增量序列 dlta[0...t-1] 对顺序表 L 作 Shell 排序

for(k=0; k<t; ++k)
ShellInsert(L, dlta[k]); //增量为dlta[k]的一趟插入排序

void ShellInsert(SqList &L, int dk) { //对顺序表 L 进行一趟增量为 dk 的 Shell 排序，dk 为步长因子

新东方在线

$\bullet$ 时间复杂度是 $\mathbf{n}$ 和 $\mathbf{d}$ 的函数：

$O(n^{1.25}) \sim O(1.6n^{1.25})$ —经验公式

\- 空间复杂度为 O(1)

$\bullet$ 是一种不稳定的排序方法

如何选择最佳d序列，目前尚未解决

最后一个增量值必须为1，无除1以外的公因子

不宜在链式存储结构上实现

## 8.3 交换排序

基本思想：

两两比较，如果发生逆序则交换，直到所有记录都排好序为止。

起泡排序 $\mathrm{O}(\mathbf{n}^2)$

快速排序 $\mathrm{O}(\mathrm{n}\log_2^{\mathrm{n}})$

## 8.3.1 冒泡排序

每趟不断将记录两两比较，并按“前小后大”规则交换

21, 25, 49, 25\*, 16, 08
21, 25, 25\*, 16, 08, 49
21, 25, 16, 08, 25\*, 49
21, 16, 08, 25, 25\*, 49
16, 08, 21, 25, 25\*, 49
08, 16, 21, 25, 25\*, 49

优点：每趟结束时，不仅能挤出一个最大值到最后面位置，还能同时部分理顺其他元素；

一旦下趟没有交换，还可提前结束排序

```c
void main()
{
    int a[11];    /*a[0]不用，只用 a[1]~a[10]*/
    int i,j,t;
    printf("\nInput 10 numbers: \n");
    for(i=1;i<=10;i++) scanf("%d",&a[i]); printf("\n");
    for(j=1;j<=9;j++)
    for(i=1;i<=10-j;i++)
    if(a[i]>a[i+1]) {t=a[i];a[i]=a[i+1];a[i+1]=t;} //交换
    for(i=1;i<=10;i++) printf("%d ",a[i]);
}
```

<table><tr><td>38</td><td>38</td><td>38</td><td>38</td><td>13</td><td>13</td><td>13</td><td>13</td></tr><tr><td>49</td><td>49</td><td>49</td><td>13</td><td>27</td><td>27</td><td>27</td><td>27</td></tr><tr><td>65</td><td>65</td><td>13</td><td>27</td><td>30</td><td>30</td><td>30</td><td></td></tr><tr><td>76</td><td>13</td><td>27</td><td>30</td><td>38</td><td></td><td></td><td></td></tr><tr><td>13</td><td>27</td><td>30</td><td>49</td><td>49</td><td></td><td></td><td></td></tr><tr><td>27</td><td>30</td><td>65</td><td>65</td><td></td><td></td><td></td><td></td></tr><tr><td>30</td><td>76</td><td>76</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>97</td><td>97</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>初始关键字n=8</td><td>第一趟</td><td>第二趟</td><td>第三趟</td><td>第四趟</td><td>第五趟</td><td>第六趟</td><td>第七趟</td></tr></table>

排序后序列为：13 27 30 38 49 65 76 97

```javascript
void bubble_sort(SqList &L)
{ int m,i,j,flag=1; RedType x;
m=L.length-1;
while((m>0)&&(flag==1))
{ flag=0;
for(j=1;j<=m;j++)
if(L.r[j].key>L.r[j+1].key)
{ flag=1;
x=L.r[j];L.r[j]=L.r[j+1];L.r[j+1]=x; //交换
}//endif
m--;
}//endwhile
}
```

冒泡排序-算法分析

## 08 16 21 25 25 49

设对象个数为 $\mathbf{n}$

比较次数和移动次数与初始排列有关

最好情况下：

只需1趟排序，比较次数为 $\mathbf{n - 1}$ ，不移动

最坏情况下：

![](images/p04_36140dcf4cc70a998ce7609963185372ffa200765e70581150f99a7db1e7c21a.jpg)

需 n-1 趟排序，第 i 趟比较 n-i 次，移动 3(n-i) 次

$$
\sum_ {i = 1} ^ {n - 1} (n - i) = \frac {1}{2} (n ^ {2} - n)
$$

$$
3 \sum_ {i = 1} ^ {n} (n - i) = \frac {3}{2} (n ^ {2} - n)
$$

时间复杂度 $\mathrm{O}(n^2)$

空间复杂度 O(1)

是一种稳定的排序方法

## 8.3.2 快速排序

基本思想：

■ 任取一个元素（如第一个）为中心（pivot）

■ 所有比它小的元素一律前放，比它大或相等的元素一律后放，形成左右两个子表；

■ 对各子表重新选择中心元素并依此规则调整，直到每个子表的元素只剩一个

![](images/p04_4313db606cf990360418563b9e173f62bc3dec25693b00a64f57227fc48b6894.jpg)

![](images/p04_98ccef5ec55ae1133c40f84b6892ed03847d18e3be6f1d80b84b9e2e53fdbeef.jpg)

![](images/p04_c8fb041ad05533db5c793e5c5505fda6bc7c337b71fa8091c5d68bb5e077c2f2.jpg)

![](images/p04_2c78e0b4fd8d7e573050c6e244f569c497805f42cb77e7369853f39fb318950a.jpg)

![](images/p04_4c4535272bb66ed50e9a60cb61c50701d61361634a84e83c04da20c8f70d025f.jpg)

![](images/p04_fc8818b7214dc17ce3b04f2386557c926480489796c0e1dca9da2c13d10ce74f.jpg)

## 新东方在线

![](images/p04_b01c34d18f6efd571bd11936f10f20a5222b2afcdc0ced812789ad3e2b737115.jpg)

## 8.3.2 快速排序

● 每一趟的子表的形成是采用从两头向中间交替式逼近法；

\- 由于每趟中对各子表的操作都相似，可采用递归算法。

```txt
void main ()
{ QSort (L, 1, L.length); }

void QSort (SqList &L, int low, int high)
{ if (low < high) //划分操作将 A[n]划分为满足条件的两个子表
{ pivotloc = Partition(L, low, high);
Qsort (L, low, pivotloc-1); //对两个子表递归调用快速排序
Qsort (L, pivotloc+1, high)
}
}

int Partition (SqList &L, int low, int high)
{ L.r[0] = L.r[low]; pivotkey = L.r[low].key; //设第一个元素为基准值
while (low < high)
{ while (low < high && L.r[high].key >= pivotkey) --high;
    L.r[low] = L.r[high]; //将比基准值小的元素移动到左端
    while (low < high && L.r[low].key <= pivotkey) ++low;
    L.r[high] = L.r[low]; //将比基准值大的元素移动到右端
}
L.r[low] = L.r[0]; //基准元素放到最终位置
return low; //返回基准元素的最终位置
}
```

## 快速排序-算法分析

最好

划分后，左侧右侧子序列的长度相同

## 最坏

从小到大排好序，递归树成为单支树，每次划分只得到一个比上一次少一个对象的子序列，必须经过 n-1 趟才能把所有对象定位，而且第 i 趟需要经过 n-i 次关键码比较才能找到第 i 个对象的安放位置。

$$
\sum_ {i = 1} ^ {n - 1} (n - i) = \frac {1}{2} n (n - 1) \approx \frac {n ^ {2}}{2}
$$

最大递归调用层次数与递归树的深度一致，因此，要求存储开销为 $O(\log_{2}n)$ 。

可以证明，平均计算时间是 $O(n \log_{2} n)$ 。

实验结果表明：就平均计算时间而言，快速排序是我们所讨论的所有内排序方法中最好的一个。

快速排序是递归的，需要有一个栈存放每层递归调用时参数（新的 low 和 high）。

1 时间效率： $O(n \log_{2} n)$ —每趟确定的元素呈指数增加

2 空间效率：O（ $\log_{2}n$ ）—递归要用到栈空间

3 稳定性：不稳定—可选任一元素为支点。

## 8.4 选择排序

基本思想：

每一趟在后面 $\mathbf{n - i} + 1$ 个中选出关键码最小的对象，作为有序序列的第i个记录

8.4.1 简单选择排序

![](images/p04_71f7cb65476f0492805d9fa50ba2b8c5f9e89cd47536a82a0e3b7fa1d7ed463a.jpg)  
各趟排序后的结果

```javascript
void SelectSort(SqList &K)
{
    for (i=1; i<L.length; ++i)
    { //在 L.r[i..L.length] 中选择 key 最小的记录
    k=i;
    for(j=i+1;j<=L.length ; j++)
    if(L.r[j].key<L.r[k].key) k=j;
    if(k!=i) swap(L.r[i],L.r[k]);
```

## 8.4.1 简单选择排序-算法分析

移动次数

最好情况：0

时间复杂度：O(n2)

最坏情况：3(n-1)

空间复杂度：O(1)

比较次数： $\sum_{i = 1}^{n - 1}(n - i) = \frac{1}{2} (n^2 -n)$

不稳定

## 8.4.2 堆排序

什么是堆？

n 个元素的序列 $\{k1,k2,\cdots,kn\}$ ，在排序时能按照完全二叉树的层序顺序存储，且满足下列关系时，称为堆：

①每个结点的值都大于或等于其左右孩子结点的值，此时称为大根堆（大顶堆）

②每个结点的值都小于或等于其左右孩子结点的值，此时称为小根堆（小顶堆）

\- 如果将序列看成一个完全二叉树，非终端结点的值均小于或大于左右子结点的值。

![](images/p04_7015db074b049952fa165cadad7684393bc169059ce51e0482fde0592dcbc476.jpg)

![](images/p04_1d69a7ed96f8c16bd65ef60696f8476bbf6341a88fdc4e334ad29d7f311127fe.jpg)

利用树的结构特征来描述堆，所以树只是作为堆的描述工具，堆实际是存放在线形空间中的。

(09,17,65,23,45,78,87,53,31)

(87,78,53,45,65,09,31,17,23)

![](images/p04_f693574a00dd1f4248168becf403b7a33cee4462fcbac62da673bd3b3c4e7d03.jpg)

堆顶元素（根）为最小值或最大值

判定(80,75,40,62,73,35,28,50,38,25,47,15)是否为堆

完全二叉树

![](images/p04_5b6d56ab688aa6daf818ec45dc70872908a258471668ea5ebfc1b3de7821b4e3.jpg)

基本思想：

将无序序列建成一个堆

## 输出堆顶的最小（大）值

使剩余的 n-1 个元素又调整成一个堆，则可得到 n 个元素的次小值

重复执行，得到一个有序序列

## 8.4.2 堆排序-无序序列建成堆（以大顶堆为例）

![](images/p04_2da06b4b05aa512cd280bc5ba6e360a0c79317a9a9a0a3ca809b4f9e4fb7ef33.jpg)

注意：自下而上依次调整子树使之成为堆，直到调整到根节点为止

![](images/p04_b007772e78a81b6dcc209e3432f7118aa76e206ddcc0ae1e2b6864fd1f61670f.jpg)

<table><tr><td>[1]</td><td>37</td></tr><tr><td>[2]</td><td>84</td></tr><tr><td>[3]</td><td>56</td></tr><tr><td>[4]</td><td>10</td></tr><tr><td>[5]</td><td>12</td></tr><tr><td>[6]</td><td>16</td></tr><tr><td>[7]</td><td>3</td></tr><tr><td>[8]</td><td>29</td></tr></table>

![](images/p04_fbbf8ceac04e5921d19e853afa4c7453899f2026fce8c27521befe091d2505fe.jpg)

![](images/p04_43698a5a29f72469e78a3ac7b6b735f9acd97b976e3410bee6e3f549a1928931.jpg)

![](images/p04_ba79647e4d69aa3ad00eff1d54d07aea105a4225ed28dbfee103468006726636.jpg)

![](images/p04_ae8f5e02b9f2ef6340d9bc00afccff5a2a25d131ced55e985de063ec0c52b3a3.jpg)

![](images/p04_fb6ebbaa44ca5692e838f1d37d07439bc63c54aa9c06847af9f06110dcbb6c16.jpg)

## 堆的重新调整

如何在输出堆顶元素后调整，使之成为新堆？

![](images/p04_bb9e01fc8c3cccb4a7aa38c4bb02137ba5040c388f1bab1ae02a4f9e34ab895a.jpg)

筛选

√ 将堆顶元素与堆中无序区最后一个元素互换

√ 从根结点开始，调整无序区使之满足堆的特性

√ 重复直至叶子结点，得到新的堆

![](images/p04_cac518198656ff32d225d2cbbe52b5b669103eb83e92d7c84655b54d4a4d3e6f.jpg)

![](images/p04_939207ae48d3c9b8856969a98824cb03c21f0459ef6c5004ce383222163ed829.jpg)

## 新东方在线

<table><tr><td>16</td></tr><tr><td>37</td></tr><tr><td>56</td></tr><tr><td>29</td></tr><tr><td>12</td></tr><tr><td>16</td></tr><tr><td>3</td></tr><tr><td>84</td></tr></table>

![](images/p04_9512e02a9113eb317d82b25a2ff8cd6f0ba7b943dfd39751bdee99c25ebd7c8f.jpg)

![](images/p04_feb00c2d0730fde01d53081af5f606083a526d321e7da49b75758012e8be91a7.jpg)

![](images/p04_30e6e163773f6d8e0cf6e1a5bb4c8db3d5fe629db380ca81b8836b24629e2c6b.jpg)

![](images/p04_292cf2fc806a9d860b2752a9e1df3828f9d51236b834af48c1917bc0327628ba.jpg)

![](images/p04_8441dabe95c0543c23f7333a68167b6fdb920a303371a3e83a28bf4e590c1de8.jpg)

![](images/p04_b41df78b05da3b2bbf6d1528d773fd2add06f323ffbe70ad0e69ba2e2ffb148e.jpg)

![](images/p04_15292fddfab7f6a71f6c67da0bcb625d690414c3eb00ea87d666e7fd7d01eee6.jpg)

![](images/p04_6f91507b8ce107e41de351e3d03d98081d5002c4b42977b47d1a01d7664af884.jpg)

![](images/p04_563e26ee8c07627e2c4125ba2191ca4c3eef396d565c2e6e05524388b1cd6661.jpg)

## 新东方在线

![](images/p04_7a177a6431f5dd75ccbed71a4f192c9ce5770b5be352f22e17f6449a55e0452a.jpg)

<table><tr><td>102</td></tr><tr><td>29</td></tr><tr><td>16</td></tr><tr><td>3</td></tr><tr><td>12</td></tr><tr><td>37</td></tr><tr><td>56</td></tr><tr><td>84</td></tr></table>

![](images/p04_399f0f7f0ec01336f3479a1eda488da2c23f4dde4a46144c3ff02683853279ef.jpg)

![](images/p04_4c02de37c82dce911e99dad75df591986a994c67901309246e57c6689c302cc1.jpg)

<table><tr><td>12</td></tr><tr><td>163</td></tr><tr><td>10</td></tr><tr><td>3</td></tr><tr><td>29</td></tr><tr><td>37</td></tr><tr><td>56</td></tr><tr><td>84</td></tr></table>

![](images/p04_f0ee4fc03e3fdb18c746d65f7ad63726de2a03b2381469bd1453fd031f810b51.jpg)

<table><tr><td>12</td></tr><tr><td>16</td></tr><tr><td>10</td></tr><tr><td>3</td></tr><tr><td>29</td></tr><tr><td>37</td></tr><tr><td>56</td></tr><tr><td>84</td></tr></table>

![](images/p04_b9ab452006a2249235ecdf7569bf6e704cf89d6d299c25d05874971b258c0913.jpg)

![](images/p04_1ac36435a6774b4489a9cbd81ec551b8f3f1a4405e9a3a4810bd4b5b2f24377f.jpg)

<table><tr><td>3</td></tr><tr><td>12</td></tr><tr><td>16</td></tr><tr><td>162</td></tr><tr><td>29</td></tr><tr><td>37</td></tr><tr><td>56</td></tr><tr><td>84</td></tr></table>

<table><tr><td>3</td></tr><tr><td>12</td></tr><tr><td>16</td></tr><tr><td>16*</td></tr><tr><td>29</td></tr><tr><td>37</td></tr><tr><td>56</td></tr><tr><td>84</td></tr></table>

<table><tr><td>3</td></tr><tr><td>12</td></tr><tr><td>16</td></tr><tr><td>16*</td></tr><tr><td>29</td></tr><tr><td>37</td></tr><tr><td>56</td></tr><tr><td>84</td></tr></table>

![](images/p04_d401e4769d684b0fce44187c331555ed94356b8a3de8f88b4cb1e5ded006b4db.jpg)  
4

![](images/p04_4b0928caeb8574e3235e5a97618362bf4e5306188ff761391fdaf6e6c514bd85.jpg)

![](images/p04_9dc563ffba65da3a3bdec6d234f40c1c1eb94522bb3c60cca718081450a6e478.jpg)

<table><tr><td>3</td></tr><tr><td>12</td></tr><tr><td>16</td></tr><tr><td>16*</td></tr><tr><td>29</td></tr><tr><td>37</td></tr><tr><td>56</td></tr><tr><td>84</td></tr></table>

<table><tr><td>3</td></tr><tr><td>12</td></tr><tr><td>16</td></tr><tr><td>16*</td></tr><tr><td>29</td></tr><tr><td>37</td></tr><tr><td>56</td></tr><tr><td>84</td></tr></table>

依次输出节点调整堆（大顶堆）：

降序排序序列：84 56 37 29 16\* 16 12 3

## 堆排序-算法分析

时间效率： $\mathrm{O(nlog_2n)}$

空间效率：O（1）

稳定性：不稳定

适用于 $\mathbf{n}$ 较大的情况

## 8.5 归并排序与基数排序

## 8.5.1 归并排序

归并：将两个或两个以上的有序表组合成一个新有序表

2-路归并排序

排序过程

√ 初始序列看成 n 个有序子序列，每个子序列长度为 1

√ 两两合并，得到 $\left\lfloor n/2\right\rfloor$ 个长度为2或1的有序子序列

√ 再两两合并，重复直至得到一个长度为 n 的有序序列为止

8.5.1 归并排序-将两个顺序表合并成一个有序表

![](images/p04_64a475430a21bbf56d78a70072d38328b39357a5c1f5931205f149c0152e9d22.jpg)

![](images/p04_62c76260bd777ad0fb1398a09a3e83b4d7195225ea39cc06db63ed19a8f22b29.jpg)

![](images/p04_27db9dbb6620f427c78544c3be7d348305b81cc0178e85b78e4083d4ad3294a5.jpg)

![](images/p04_bff060aab8e504ddd9cd0f56093ecf33babb8283ae6e42664cc7a972f7daceac.jpg)

![](images/p04_e13b8bcd4194110a672f4aba7eb677b70e26c6d0b3119817bb6a5c02d334a32f.jpg)

A  
![](images/p04_bed45cf7de9b99e4ca643c3216fa9f1c0a957b34475b844cfbb579b11a54a0d6.jpg)

B  
![](images/p04_0ea5a9fc84d65fb4de21510c341443286cf1294096ab7f2d89c6252c7a3ce7f3.jpg)  
C

0 1 2 3 4 5 6 7 ↓ k

![](images/p04_a32d59559e7a63c03a434aa3dd25c2ab9081579c9c9c1107530377e2fff6b158.jpg)

B 表的元素都已移入 C 表，只需将 A 表的剩余部分移入 C 表即可

![](images/p04_0f4e4243991aa78b4eb57e146c7d4febc6bf6b5e32212e4eef57b30d56a173de.jpg)

B  
![](images/p04_8e5172ee69b5932cb7cf7f063f0ac1f555b71e290c6418b6ad2e6a2e45e8f6a0.jpg)

C

<table><tr><td></td><td>7</td><td>13</td><td>49</td><td>65</td><td>76</td><td>80</td><td>97</td></tr></table>

初始关键字：[49] [38] [65] [97] [76] [13] [27]

一趟归并后：[38 49] [65] 97] [13 76] [27]

二趟归并后：[38 49 65 97] [13 27 76]

三趟归并后： [13 27 38 49 65 76 97]

---

<!-- 分块 05: p233-238 -->

时间效率： $O(n\log_{2}n)$

空间效率：O（n）

稳定性：稳定

## 8.5.2 基数排序

前面的排序方法主要通过关键字值之间的比较和移动，而基数排序不需要关键字之间的比较。

以扑克牌排序为例，每张扑克牌有两个“排序码”：

花色和面值。其有序关系为：

花色：♣＜♦＜♥＜♠

面值： $2 <   3 <   4 <   5 <   6 <   7 <   8 <   9 <   10 <   \mathrm{J} <   \mathrm{Q} <   \mathrm{K} <   \mathrm{A}$

可以把所有扑克牌排成以下次序：

♣ 2, ..., ♣ A, ♦ 2, ..., ♦ A, ♥ 2, ..., ♥ A, ♠ 2, ..., ♠ A 花色相同的情况下，比较面值。

## 8.5.2 基数排序-链式基数排序

链式基数排序：用链表作存储结构的基数排序

先决条件：

知道各级关键字的主次关系

知道各级关键字的取值范围

利用 “分配” 和 “收集” 对关键字进行排序

\- 过程

◆ 首先对低位关键字排序，各个记录按照此位关键字的值‘分配’到相应的序列里。

按照序列对应的值的大小，从各个序列中将记录‘收集’，收集后的序列按照此位关键字有序。

在此基础上，对前一位关键字进行排序。

初始状态:

## 新东方在线

063

930

![](images/p05_b2be4a6a76cceac56502aaa521a9bc8bf25f093534775c1c03a5f67458be6f14.jpg)

184

505

269

083

e[0]

e[1]

e[2]

e[3]

e[4]

e[5]

e[6]

e[7]

e[8]

e[9]

一趟分配

083

930

063

f[1]

184

f[2]

505

f[0]

f[3]

f[4]

f[5]

008

f[7]

278

589

f[8]

一趟收集：

109

930

063

083

e[0]

f[9]

![](images/p05_9cbce0da478acb370c8bb4f999bebc8dd024c8ca640137d84fe1cd11e6ac2201.jpg)

e[1]

e[2]

278

e[3]

008

e[5]

e[4]

e[6]

109

589

e[7]

269

109

e[9]

589

二趟分配

184

f[0]

f[1]

f[2]

f[3]

278

f[4]

f[5]

f[6]

083

f[7]

f[8]

f[9]

二趟收集：

![](images/p05_49f34ac209e2ce71826abc014617bb7bfb77f6ec6ad67e0d3acfed4bb3cb412f.jpg)

589

083

063

e[5]

184

e[6]

e[3]

e[4]

008

109

e[8]

269

f[i]

e[9]

f[2]

![](images/p05_3a06c235333d4885b6909235cdbb25ed316f9bb70740ecbcf157eb01e9010111.jpg)

505

f[3]

f[4]

f[5]

f[6]

f[7]

f[8]

三趟收集：

f[9]

008

![](images/p05_3768f1e8350d32e16dada96840b46db00cfacdb6ccf7a58bfdd54029ef6ee297.jpg)

109

184

269

930

## 8.5.2 基数排序-链式基数排序

设置10个队列，f[i]和e[i]分别头指针和尾指针

第一趟分配对最低位关键字（个位）进行，改变记录的指针值，将链表中记录分配至10个链队列中，每个队列记录的关键字的个位相同

第一趟收集是改变所有非空队列的队尾记录的指针域，令其指向下一个非空队列的队头记录，重新将10个队列链成一个链表

重复上述两步，进行第二趟、第三趟分配和收集，分别对十位、百位进行，最后得到一个有序序列

## 8.5.2 基数排序-算法分析

$\mathbf{n}$ 个记录

每个记录有 d 位关键字

关键字取值范围 r(如十进制为 10)

◆ 重复执行 d 趟 “分配” 与 “收集”

◆ 每趟对 n 个记录进行 “分配”，对 r 个队列进行 “收集”

◆ 需要增加 $n+2r$ 个附加链接指针。

√ 时间效率：O(d(n+r))

√ 空间效率： $O(n+r)$

√ 稳定性：稳定

## 总结

1. 熟练掌握直接插入排序、折半插入排序、冒泡排序、快速排序、直接选择排序的算法实现（代码）及其性能分析

2. 掌握希尔排序、归并排序、堆排序的方法及其性能分析

3. 各种内部排序方法的比较（时间、空间、稳定性、选择原则）

4. 堆的概念、判别方法、存储结构

<table><tr><td rowspan="2">排序方法</td><td rowspan="2">平均时间</td><td colspan="2">比较次数</td><td colspan="2">移动次数</td><td rowspan="2">稳定性</td><td rowspan="2">附加存储</td></tr><tr><td>最好</td><td>最差</td><td>最好</td><td>最差</td></tr><tr><td>直接插入</td><td> $n^{2}$ </td><td>n</td><td> $n^{2}$ </td><td>0</td><td> $n^{2}$ </td><td>√</td><td>1</td></tr><tr><td>折半插入</td><td> $n^{2}$ </td><td colspan="2"> $n\log_{2}n$ </td><td>0</td><td> $n^{2}$ </td><td>√</td><td>1</td></tr><tr><td>希尔排序</td><td> $n^{1.3}$ </td><td colspan="2"></td><td>0</td><td></td><td>×</td><td>1</td></tr><tr><td>冒泡排序</td><td> $n^{2}$ </td><td>n</td><td> $n^{2}$ </td><td>0</td><td> $n^{2}$ </td><td>√</td><td>1</td></tr><tr><td>快速排序</td><td> $n\log_{2}n$ </td><td> $n\log_{2}n$ </td><td> $n^{2}$ </td><td> $n\log_{2}n$ </td><td> $n^{2}$ </td><td>×</td><td> $\log_{2}n$ </td></tr><tr><td>简单选择</td><td> $n^{2}$ </td><td colspan="2"> $n^{2}$ </td><td>0</td><td>n</td><td>√</td><td>1</td></tr><tr><td>堆排序</td><td> $n\log_{2}n$ </td><td colspan="2"> $n\log_{2}n$ </td><td colspan="2"> $n\log_{2}n$ </td><td>×</td><td>1</td></tr><tr><td>归并排序</td><td> $n\log_{2}n$ </td><td colspan="2"> $n\log_{2}n$ </td><td colspan="2"> $n\log_{2}n$ </td><td>√</td><td>n</td></tr><tr><td>基数排序</td><td> $d(n+rd)$ </td><td colspan="4"></td><td>√</td><td> $n+rd$ </td></tr></table>

(数据不是顺次后移时将导致方法不稳定)

## 排序算法比较

按平均时间排序方法分为四类

$$
\mathrm{O} (\mathrm{n} ^ {2}) 、 \mathrm{O} (\mathrm{n} \log^ {\mathrm{n}}) 、 \mathrm{O} (\mathrm{n} ^ {1 + \varepsilon}) 、 \mathrm{O} (\mathrm{n})
$$

快速排序是基于比较的内部排序中平均性能最好的基数排序时间复杂度最低，但对关键字结构有要求

知道各级关键字的主次关系
知道各级关键字的取值范围

为避免顺序存储时大量移动记录的时间开销，可考虑用链表作为存储结构：直接插入排序、归并排序、基数排序不宜采用链表作为存储结构的折半插入排序、希尔排序、

![](images/p05_781cca3a5070f17ce6cebc29fe0a3af90361e60d549b8dca748acf8694ca9cb7.jpg)

## 排序算法选择规则

## $\mathbf{n}$ 较大时

（1）分布随机，稳定性不做要求，则采用快速排序

（2）内存允许，要求排序稳定时，则采用归并排序

（3）可能会出现正序或逆序，稳定性不做要求，则采用堆排序或归并排序

## $\mathbf{n}$ 较小时

（1）基本有序，则采用直接插入排序

（2）分布随机，则采用简单选择排序，若排序码不接近逆序，也可以采用直接插入排序

![](images/p05_03b6dcb27fe30e2d06dc512a4b7ab32245c46d28b9a088ca689e477233cf2180.jpg)

包邮到家,线上5分/张打印下单备注:有机研 送草稿纸

![](images/p05_5a9f8be31c8d500cb37a654993aa97b9463377081c4d9693fa46a6058dbfcb70.jpg)

## 最幸福的事， 就是陪你考上

官方订阅号

官方微博

---

<!-- 分块 06: p239-321 -->

![](images/p06_3d4815b35e9c6c95a0f4af115e66b4ff0c28664f398cd2a7e415602e9a91963d.jpg)

# 计算机组成原理学科专题讲义

新东方在线专业课教研中心 编著

专属讲义

## 《组成原理学科讲义》

使用说明：讲义与基础课程配合使用，该讲义并非老师逐字稿。请同学们

结合老师课程讲解，适当补充笔记。

祝备考顺利！

新东方在线

## 目录

计算机组成原理基础课程....1
一 计算机系统概论....2
0.前导课程回顾....2
1.1、计算机系统层次结构....6
1.2、计算机性能指标....18
二、 数据的表示和运算....22
2.1 数制与编码....23
2.2 运算方法和运算电路....49
2.3 整数的表示和运算....70
2.4 浮点数的表示和运算....73
三、 存储器层次结构....87
3.1 存储器分类....88
3.2 层次化存储器的基本结构....89
3.3 半导体随机存取存储器....92
3.4 主存储器....97
3.5 外部存储器....104
3.6 高速缓冲存储器（Cache）....109
3.7 虚拟存储器....129
四、 指令系统....138
4.1 指令系统的基本概念....138
4.2 指令格式....139
4.3 指令的寻址方式....145
4.4 数据的对齐和大/小端存放方式....156
4.5 CISC 和 RISC 的基本概念....158

## 新东方在线

4.6 高级语言程序与机器代码之间的对应....159
五、中央处理器（CPU）....171
5.1 CPU 的功能和基本结构....171
5.2 指令执行的过程....175
5.3 数据通路的功能和基本结构....178
5.4 控制器的功能和工作原理....191
5.5、异常和中断机制....216
5.6 指令流水线....220
5.7、多处理器的基本概念....231
六、总线和输入输出系统....235
6.1 总线概述....235
6.2 I/O 接口（I/O 控制器）....243
6.3 I/O 方式....247

![](images/p06_109ae85933d098bdf6ce3af6ecb30bce5cd98249b52bea06d166bd79e44293e5.jpg)

![](images/p06_b1a156afd5a2e14f7b382bba9f2527b8007d08debf32dbbc6a2438b970625130.jpg)

# 计算机组成原理基础课程

## 题型特点

## 选择题11个

## 1/3 概念题 1/3 计算题 1/3 综合题

## 应用题2个

跨章节 存储，总线，指令 三合一

跨学科 程序设计（C 语言，汇编语言） 操作系统

跨题号 一个题目背景，两个题目

## > 考试目标

1. 掌握单处理器计算机系统中主要部件的工作原理、组成结构以及相互连接方式。

2. 掌握指令集体系结构的基本知识和基本实现方法，对计算机相关问题进行分析，并能够对相关部件进行设计。

3. 理解计算机系统的整机概念，能够综合运用计算机组成的基本原理和基本方法，对高级编程语言（C 语言）程序中的相关问题进行分析，具备软硬件协同分析和设计能力。

## 参考教材

唐朔飞 计算机组成原理 第三版 高教

袁春风 计算机组成与系统结构 第三版 清华

经典黑书

《计算机组成与设计 硬件/软件接口》

MIPS 版，RISC-V 版

> 学习路线
基础-重视教材的阅读
强化-侧重习题的精炼

## 一 计算机系统概论

## （一）计算机系统层次结构

1. 计算机系统的基本组成

2. 计算机硬件的基本组成

3.计算机软件和硬件的关系

4. 计算机系统的工作原理

“存储程序”工作方式，高级语言程序与机器语言程序之间的转换，程序和指令的执行过程。

## （二）计算机性能指标

吞吐量、响应时间；CPU 时钟周期、主频、CPI、CPU 执行时间；MIPS、MFLOPS、GFLOPS、TFLOPS、PFLOPS、EFLOPS、ZFLOPS。

## 0.前导课程回顾

## 1门电路

基本逻辑门

与门 AND：当且仅当所有输入信号为 1 时，输出信号才为 1，运算符用乘点号 “•” 表示，称为与运算或者逻辑乘运算。

或门 OR：只要有一个输入信号为 1 时，输出信号就为 1。运算符用加号 “+” 表示，称为或运算或者逻辑加运算。

非门 NOT：输出信号是输入信号的相反值，也称反相器。运算符用上横线“—”表示，称为非运算或者取反运算。

新东方在线

逻辑与 100

$$
\begin{array}{c c c} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 0 \end{array}
$$

![](images/p06_dd6118c12f8a440bcd0b867fa7501f5bb57258ddab2a42acf082f36abba69705.jpg)

![](images/p06_1875c751607ccee702346380a4c6583b5076eab71dd74548ec5c4d6d10e53fc6.jpg)

$$
\begin{array}{c c c} 1 & 1 & 1 \end{array}
$$

逻辑或 101

$$
\begin{array}{c c c} 1 & 0 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{array}
$$

![](images/p06_1507a658cb9e77fb7149aaf95a9da75095138c63fa0600fabd6255af0fbdbc4c.jpg)

![](images/p06_ba00a4a899216bea8253f0874220c489dc58935b6460f59807db6d04e8e1510e.jpg)

$$
\begin{array}{c c c} 1 & 1 & 1 \end{array}
$$

逻辑非

$$
\begin{array}{c c} 1 & 0 \\ 0 & 1 \end{array}
$$

![](images/p06_3fe18a5ec8dc1f4f20c87df8318eac931b648b9bf894221c53983541a78b7404.jpg)

$$
\boxed {1}
$$

异或门 XOR

当两个输入不同时，输出为 1。

运算符用“ $\oplus$ ”表示

$$
\begin{array}{c c c} \text {0 0} & \text {0} \end{array}
$$

$$
\begin{array}{c c c} 0 & 1 & 1 \\ 1 & 0 & 1 \end{array}
$$

![](images/p06_f959bd86490bda9a010b387ffdddbd2661da051675d66e2bfc21e81183241610.jpg)

$$
\begin{array}{c c c} 1 & 1 & 1 \end{array}
$$

![](images/p06_47372269fa46e082e3a0f5c53b9eff365aacb7d12f0c1899ad8c1eca65fa2880.jpg)

## 2 逻辑代数表达式

布尔代数是数字系统的数学基础

用逻辑运算符表示输入逻辑变量与输出逻辑变量之间的关系

运算: NOT（非）, AND（与）, OR（或）

优先权：非最高，与次之，或最低

运算符: + (或/逻辑加), • (与/逻辑乘), ‘(一) (非/反)

$$
\mathrm{Y} = \mathrm{A} \cdot \mathrm{B} + \mathrm{B} \cdot \mathrm{C} + \mathrm{A} \cdot \mathrm{C}
$$

真值表

<table><tr><td>A B C</td><td>Y</td></tr><tr><td>0 0 0</td><td>0</td></tr><tr><td>0 0 1</td><td>0</td></tr><tr><td>0 1 0</td><td>0</td></tr><tr><td>0 1 1</td><td>1</td></tr><tr><td>1 0 0</td><td>0</td></tr><tr><td>1 0 1</td><td>1</td></tr><tr><td>1 1 0</td><td>1</td></tr><tr><td>1 1 1</td><td>1</td></tr></table>

## 0.3 组合逻辑

组合逻辑元件的输出只取决于当前的输入。

组合电路的定时不受时钟信号的控制，所有输入信号到达后，经过一定的逻辑门延迟，输出端的值被改变，并一直保持其值不变，直到输入信号改变。

多路选择器(MUX)

![](images/p06_11cfcf5ca0427de9accab6f0040680ad006b71f34d69dd9e60467955359b4276.jpg)

译码器(Decoder)

![](images/p06_15ccf711549469e7c0e60ae94935ce175f6f293ea9555aa40b3df76b60babab3.jpg)

加法器(Adder)

![](images/p06_ffb3b95af3a30aadd5c241a8445f305beef3cd989b37c85aeabb3fe6addfd471.jpg)

算术逻辑部件(ALU)

![](images/p06_49460027353760950fe486ba8fa898d577866a3cf94445288e625bcfa3974a8b.jpg)

## 0.4 时序逻辑

状态元件具有存储功能，输入状态在时钟控制下被写到电路中，并保持电路的输出值不变，直到下一个时钟到达。

输入端状态由时钟决定何时被写入，输出端状态随时可以读出。

D 触发器

![](images/p06_de7a2c228a9aefde30714fbfc56d47ca94b1b6ef183f16fedd53a52cf07e94f4.jpg)

寄存器是一种典型的状态存储元件

寄存器是用来暂存信息的逻辑部件

寄存器可直接由若干个触发器组成，比如由 n 个 D 触发器可构成一个 n 位寄存器。

![](images/p06_3f4a59dae03859b7f350ff002ce583b9ff673856cc61179ea15b262e107d3124.jpg)

## 1.1、计算机系统层次结构

## 1.1.1、计算机系统的基本组成

硬件 计算机的实体，如主机、外设等

计算机系统

由具有各类特殊功能的信息（程序）组成

PC主板

![](images/p06_b746b691276e0714ccbaf19535d826ea35f061a95bc8df472135d2c11e237351.jpg)

解剖一台计算机（分而治之）

How do you build systems with >1G components?

![](images/p06_09db2caf64348991fa9010e9470c75c5a1503c75e8632a7663e4047038ced15c.jpg)

系统软件 用来管理整个计算机系统

语言处理程序

数据库管理系统

应用软件 按任务需要编制成的各种程序

## 系统软件

语言处理程序 汇编程序 编译程序 解释程序

操作系统 DOS UNIX Windows

服务性程序 装配 调试 诊断 排错

数据库管理系统 数据库和数据库管理软件

网络软件

## 1.1.2、计算机硬件的基本组成

冯·诺依曼计算机的特点

(1)运算器、控制器、存储器、输入和输出设备。

(2) 采用存储程序的方式。

(3) 数据以二进制码表示。

(4) 指令由操作码和地址码组成。

(5) 指令在存储器中按执行顺序存放，由 PC 指明要执行的指令的单元地址，一般按顺序递增。

(6) 机器以运算器为中心。

1、运算器用来完成算术运算和逻辑运算，并将运算的中间结果暂存在运算器内。

2、存储器用来存放数据和程序。

3、控制器用来控制、指挥程序和数据的输入、运行以及处理运算结果。

4、输入设备用来将人们熟悉的信息形式转换为机器能识别的信息形式，常见的有键盘、鼠标等。

5、输出设备可将机器运算结果转换为人们熟悉的信息形式，如打印机输出、显示器输出等。

冯·诺依曼计算机硬件框图

![](images/p06_82f330362c84fd5555b3917313a91a181a5bbe6f42195058ecdb1ebceef379bd.jpg)

以存储器为中心的计算机硬件框图

![](images/p06_0086c8ece1fa06aef46aba25051ebc1fabaaa987e9bf37febcb017c4403ebc41.jpg)

现代计算机硬件框图

![](images/p06_613e5f1bbf42874b2929ee20aa1270205af3d56e5d04891e20e532237d993b79.jpg)

新东方在线

![](images/p06_3e762b2a7886f343816b490e6176fc8219ff4dfc2cf6b9d0238d940f5de8cb2a.jpg)

## 运算器

算术运算和逻辑运算  
在计算机中参与运算的数是二进制的  
运算器的长度一般是8、16、32或64位

机器字长

![](images/p06_45a8bc6dea152031d9038a6dfe7c5a7242c63c695f7e781a47483b3ac5a26307.jpg)

## 存储器

存储数据和程序（指令）

![](images/p06_8da14f1bf77bf97051f2c8e53b62c7d1a6821aefdbd2d92798106f1fef6bbf23.jpg)

存储体 - 存储单元 - 存储元件 （0/1）
大楼 - 房间 - 床位 （无人/有人）
存储单元 存放一串二进制代码
存储字长 存储单元中二进制代码的位数
按地址寻访 每个存储单元赋予一个地址号

> MAR 存储器地址寄存器
反映存储单元的个数

MDR 存储器数据寄存器
反映存储字长

> 存储容量 存放二进制信息的总位数
存储单元个数 × 存储字长
如 MAR MDR 容量

字节数

$$
1 \mathrm{B} = 2 ^ {3} \mathrm{b}
$$

▶ 辅存容量

字节数

80 GB

1GB=2 $^{30}$ B

存储器单位：

$$
2 ^ {1 0} \mathrm{byte} = 1 \mathrm{K}
$$

$$
2 ^ {1 0} \mathrm{K} = 1 \mathrm{M}
$$

$$
2 ^ {1 0} \mathrm{M=1G}
$$

$$
2 ^ {1 0} \mathrm{G} = 1 \mathrm{T}
$$

MAR 存地址

MDR 存数据

存储字长 按位 按字节 1B=8 位
必须是字节的整数倍

![](images/p06_d4cefb1637916ad703dcd913fbee49e1947056e50c7f815ef16e1eb84b8d9bbf.jpg)

<table><tr><td>地址 1</td><td>101</td><td>1001</td></tr><tr><td>2</td><td>011</td><td>1100</td></tr><tr><td>3</td><td>001</td><td>1010</td></tr><tr><td>4</td><td>010</td><td>1011</td></tr><tr><td>5</td><td>110</td><td>1101</td></tr><tr><td>6</td><td>111</td><td> $\times \times \times \times$ </td></tr><tr><td>7</td><td>000</td><td> $\times \times \times \times$ </td></tr><tr><td>8</td><td colspan="2"></td></tr><tr><td>9</td><td colspan="2"> $a$ (二进制数)</td></tr><tr><td>10</td><td colspan="2"> $b$ </td></tr><tr><td>11</td><td colspan="2"> $c$ </td></tr><tr><td>12</td><td colspan="2"> $x$ </td></tr><tr><td>13</td><td colspan="2"> $y$ </td></tr><tr><td> $\vdots$ </td><td colspan="2"></td></tr></table>

## 控制器

指令和程序

指令的形式（操作和地址码、存储程序的概念、指令中程序和数据的存放、指令系统）指令和数据存储

PC Program Counter

IR Instruction Register

CU Control Unit

基本任务：按照一定的顺序一条接着一条取指令、指令译码、执行指令。

取指周期和执行周期？指令字，还是数据字。

1、取指周期中从内存读出的信息流是指令流，流向控制器；

2、执行周期中从内存读出的信息流是数据流，流向运算器。

![](images/p06_b3bbe29df00bbffe9edf19c3ae8d5396c066938f0b77866ce0035a66dd9009b7.jpg)

![](images/p06_e46e46579890be6f3a94d827d358e3dd197c5e42a6b1849666cb8f1b43456065.jpg)

## 1.1.3 计算机软件和硬件的关系

机器语言 面向机器（二进制、机器能直接执行，速度快）

汇编语言 面向机器 （符号化机器语言，经汇编后执行）

高级语言 面向问题（类自然语言，经编译连接后执行）

FORTRAN 科学计算和工程计算

C语言 结构化程序设计

$\mathbf{C} + +$ 面向对象

Java 适应网络环境

计算机系统的层次结构

机器语言

微指令系统

软件和硬件具有逻辑等价性，

即软件能完成的工作硬件也能完成，

硬件能完成的工作软件大多也能完成。

1、用软件完成速度较慢，容易复制与修改

2、用硬件完成速度较快，复制与修改困难

## 1.1.4 计算机系统的工作原理

输入程序和数据

程序首地址 $\rightarrow$ PC

启动运行程序

取指令 PC → MAR → M → MDR → IR （PC）+1→PC

分析指令 $\mathrm{OP}(\mathrm{IR})\rightarrow \mathrm{CU}$

执行指令 $\mathrm{Ad}(\mathrm{IR})\rightarrow \mathrm{MAR}\rightarrow \mathrm{M}\rightarrow \mathrm{MDR}\rightarrow \mathrm{ACC}$

打印结果

停机

1. 上机前的准备

\- 建立数学模型

\- 确定计算方法

$$
\sin x = x - \frac {x ^ {3}}{3 !} + \frac {x ^ {5}}{5 !} - \frac {x ^ {7}}{7 !} + \frac {x ^ {9}}{9 !} - \dots
$$

$$
\sqrt {X} = \frac {1}{2} (y _ {n} + \frac {X}{y _ {n}}) (n = 0, 1, 2, \dots)
$$

\- 编制解题程序

程序——运算的全部步骤

指令——每一个步骤

计算 $\mathbf{ax}^2 +\mathbf{bx} + \mathbf{c} = (\mathbf{ax} + \mathbf{b})\mathbf{x} + \mathbf{c}$

取 $\mathbf{x}$ 至运算器中 取 $\mathbf{x}$ 至运算器中

乘以 $\mathbf{x}$ 在运算器中 乘以a在运算器中

乘以a在运算器中 加b 在运算器中

存 $\mathbf{ax}^2$ 在存储器中 乘以 $\mathbf{x}$ 在运算器中

取b 至运算器中 加c 在运算器中

乘以 $\mathbf{x}$ 在运算器中

加 $\mathbf{ax}^2$ 在运算器中

加c 在运算器中

指令格式举例

取数 $\alpha$ [α] $\rightarrow$ ACC

000001 0000001000

存数 $\beta$ [ACC] $\rightarrow$ $\beta$

加 $\gamma$ [ACC]+[γ] $\rightarrow$ ACC

乘 $\delta$ [ACC] $\times [\delta]$ $\rightarrow$ ACC

[σ] 打印机

停机

<table><tr><td rowspan="2">指令和数据存于主存单元的地址</td><td colspan="2">指令</td><td rowspan="2">注释</td></tr><tr><td>操作码</td><td>地址码</td></tr><tr><td>0</td><td>000001</td><td>0000001000</td><td>取数x至ACC</td></tr><tr><td>1</td><td>000100</td><td>0000001001</td><td>乘a得ax,存于ACC中</td></tr><tr><td>2</td><td>000011</td><td>0000001010</td><td>加b得ax+b,存于ACC中</td></tr><tr><td>3</td><td>000100</td><td>0000001000</td><td>乘x得(ax+b)x,存于ACC中</td></tr><tr><td>4</td><td>000011</td><td>0000001011</td><td>加c得 $ax^2 + bx + c$ ,存于ACC</td></tr><tr><td>5</td><td>000010</td><td>0000001100</td><td>将 $ax^2 + bx + c$ ,存于主存单元</td></tr><tr><td>6</td><td>000101</td><td>0000001100</td><td>打印</td></tr><tr><td>7</td><td>000110</td><td></td><td>停机</td></tr><tr><td>8</td><td colspan="2">x</td><td>原始数据x</td></tr><tr><td>9</td><td colspan="2">a</td><td>原始数据a</td></tr><tr><td>10</td><td colspan="2">b</td><td>原始数据b</td></tr><tr><td>11</td><td colspan="2">c</td><td>原始数据c</td></tr><tr><td>12</td><td colspan="2"></td><td>存放结果</td></tr></table>

<table><tr><td></td><td>ACC</td><td>MQ</td><td>X</td></tr><tr><td>加法</td><td>被加数和</td><td></td><td>加数</td></tr><tr><td>减法</td><td>被减数差</td><td></td><td>减数</td></tr><tr><td>乘法</td><td>乘积高位</td><td>乘数乘积低位</td><td>被乘数</td></tr><tr><td>除法</td><td>被除数余数</td><td>商</td><td>除数</td></tr></table>

![](images/p06_0a85f261f84df26ef485095bc79f2c8e17998f402d33e58fe3340626926a9c81.jpg)

## 控制器的基本组成

完成一条指令.

取指令

分析指令

执行指令

IR

CU

取指

执行 访存
访存

CU

![](images/p06_fa67dab0241571c99b6bc0a0232a447e70d454869758dddc9252fc4a6cea7ae4.jpg)

PC 存放当前欲执行指令的地址，具有计数功能（PC）+1→PC
IR 存放当前欲执行的指令
CU 控制单元

主机完成一条指令的过程 以存数指令为例

![](images/p06_d8ec736342f4f80b8485fc8ed0b1a2bde27f8f217362796c2e8c19f489ea8f89.jpg)

以存数指令为例

![](images/p06_e8f50369b8f4525d3cce0c618a3e0e946bf9896a4210eef07503c37608e2e92a.jpg)

<table><tr><td rowspan="2">指令和数据存于主存单元的地址</td><td colspan="2">指令</td><td rowspan="2">注释</td></tr><tr><td>操作码</td><td>地址码</td></tr><tr><td>0</td><td>000001</td><td>0000001000</td><td>取数x至ACC</td></tr><tr><td>1</td><td>000100</td><td>0000001001</td><td>乘a得ax,存于ACC中</td></tr><tr><td>2</td><td>000011</td><td>0000001010</td><td>加b得ax+b,存于ACC中</td></tr><tr><td>3</td><td>000100</td><td>0000001000</td><td>乘x得(ax+b)x,存于ACC中</td></tr><tr><td>4</td><td>000011</td><td>0000001011</td><td>加c得 $ax^2+bx+c$ ,存于ACC</td></tr><tr><td>5</td><td>000010</td><td>0000001100</td><td>将 $ax^2+bx+c$ ,存于主存单元</td></tr><tr><td>6</td><td>000101</td><td>0000001100</td><td>打印</td></tr><tr><td>7</td><td>000110</td><td></td><td>停机</td></tr><tr><td>8</td><td colspan="2">x</td><td>原始数据x</td></tr><tr><td>9</td><td colspan="2">a</td><td>原始数据a</td></tr><tr><td>10</td><td colspan="2">b</td><td>原始数据b</td></tr><tr><td>11</td><td colspan="2">c</td><td>原始数据c</td></tr><tr><td>12</td><td colspan="2"></td><td>存放结果</td></tr></table>

工作原理小结

1、“存储程序”工作方式

2、高级语言程序与机器语言程序之间的转换

![](images/p06_1e08449179ce9fe5c4a3735778eb90c4bffe1093905663c094f01c37c7bec613.jpg)

分别对应预处理，编译，汇编和链接，分别对应于预处理器，编译器，汇编器和链接器，

3、程序和指令的执行过程

## 1.2、计算机性能指标

机器字长是指参与运算的数的基本位数，它是由加法器、寄存器的位数决定的。

数据总线一次所能并行传送信息的位数，称为数据通路宽度。

一个主存储器所能存储的全部信息量称为主存容量。

以字节数来表示存储容量，也可以用字数乘以字长来表示存储容量

吞吐量是指系统在单位时间内处理请求的数量。

响应时间是指系统对请求作出响应的时间，

包括 CPU 时间（运行一个程序所花费的时间）与等待时间（用于磁盘访问、存储器访问、I/O 操作、操作系统开销等时间）的总和。

CPU 的主频又称为时钟频率，表示在 CPU 内数字脉冲信号振荡的速度。

主频的倒数就是 CPU 时钟周期，CPU 中最小的时间元素。

每个动作至少需要一个时钟周期。

主频 = 时钟周期数/s

CPI 是指每条指令执行所用的时钟周期数。

IPC 每个时钟周期执行的指令数

$$
\mathrm{CPI} = 1 / \mathrm{IPC}
$$

如何计算 CPI?

对于某一条特定的指令而言，其 CPI 是一个确定的值。对于某一个程序或一台机器而言，其 CPI 是一个平均值，表示该程序或该机器指令集中每条指令执行时平均需要多少时钟周期。

假定 $CPI_{i}$ 和 $C_{i}$ 分别为第 i 类指令的 CPI 和指令条数，则程序的总时钟数为：

$$
\text { 总时钟数 } = \sum_ {i = 1} ^ {n} C P I _ {i} \times C _ {i} \qquad \mathbf {C P U} \text {   时间 } = \text {   时钟周期   } \times \sum_ {i = 1} ^ {n} C P I _ {i} \times C _ {i}
$$

假定 CPIi、Fi 是各指令 CPI 和在程序中的出现频率，则程序综合 CPI 为:

$$
C P I = \sum_ {i = 1} ^ {n} C P I _ {i} \times F _ {i}
$$

CPU 执行时间

CPU 执行时间是指运行一个程序所花费的时间。
CPU 执行时间=IC\*CPI\*(1/G) IC 指令条数，G 主频

此式表明，CPU 的性能（CPU 执行时间）取决于 3 个要素：主频（时钟频率），每条指令执行所用的时钟周期数（CPI），指令条数。

CPI 越大，执行时间越长；主频越大，执行时间越短。

MIPS 表示每秒执行多少百万条指令

MIPS = 指令条数 / 执行时间 \* 10 $^{6}$ = 主频 / CPI
= 主频 \* IPC

MFLOPS表示每秒执行多少百万次浮点运算GFLOPS、TFLOPS、PFLOPS、EFLOPS、ZFLOPS。

【例】完整的计算机系统应包括（）。  
A. 运算器、存储器、控制器 B. 外部设备和主机  
C. 主机和实用程序 D. 配套的硬件设备和软件系统

参考答案：D

【例】由0、1代码组成的语言，称为（）。  
A. 汇编语言 B. 自然语言  
C. 机器语言 D. 高级语言

参考答案：C

【例】用于科学计算的计算机中，标志系统性能的主要参数是（）。A. 主频 B. 主存容量 C. MIPS D. MFLOPS

参考答案：D

【例】冯.诺依曼计算机中指令和数据均以二进制形式存放在存储器中，CPU 区分它们的依据是。
A. 指令操作码的译码结果 B. 指令和数据的寻址方式
C. 指令周期的不同阶段 D. 指令和数据所在的存储单元

参考答案：C

【例】假定基准程序 A 在某计算机上的运行时间为 100 秒，其中 90 秒为 CPU 时间，其余为 I/O 时间。若 CPU 速度提高 50%，I/O 速度不变，则运行基准程序 A 所耗费的时间是。
A. 55 秒 B. 60 秒 C. 65 秒 D. 70 秒

参考答案：D

【例】程序 P 在机器 A 上运行需 10 s，机器 A 的时钟频率为 400MHz。现在要设计一台机器 B，希望该程序在 B 上运行只需 6 s。机器 B 时钟频率的提高导致了其 CPI 的增加，使得程序 P 在机器 B 上时钟周期数是在机器 A 上的 1.2 倍。机器 B 的时钟频率达到 A 的多少倍才能使程序 P 在 B 上执行速度是 A 上的 10/6=1.67 倍？

CPU 时间 A = 时钟周期数 A / 时钟频率 A

时钟周期数 A = 10 sec x 400MHz = 4000M 个

$$
= 1. 2 \times 4 0 0 0 \mathrm{M} / 6 \sec = 8 0 0 \mathrm{MHz}
$$

【例】微机 A 和 B 是采用不同主频的 CPU 芯片，片内逻辑电路完全相同。

(1) 若 A 机的 CPU 主频为 8MHz, B 机为 12MHz, 则 A 机的 CPU 时钟周期为多少?

（2）如A机的平均指令执行速度为0.4MIPS，那么A机的平均指令周期为多少？

(3) B 机的平均指令执行速度为多少?

（1）A 机的 CPU 时钟周期为 $0.125 \mu s$ 。

(2) A 机的平均指令周期为 $2.5 \mu s$ 。

（3）B 机的平均指令执行速度为 0.6MIPS。

## 本章总结

1、冯氏原理-存储逻辑

2、性能指标

3、缩率词：PC，MAR，MDR,IR,

![](images/p06_586fb444be1983c8b49cbaef29f14a2dd4f4d19d7ac876af6d34aa80a3deae31.jpg)

线上5分/页打印，包邮到家操作简单，一看就会

## 二、数据的表示和运算

## （一）数制与编码

1. 进位计数制及其数据之间的相互转换

2.定点数的编码表示

## （二）运算方法和运算电路

1. 基本运算部件 加法器，算术逻辑部件（ALU）

2. 加/减运算 补码加/减运算器，标志位的生成

3. 乘/除运算

乘/除法运算的基本原理，乘法电路和除法电路的基本结构。

## （三）整数的表示和运算

1. 无符号整数的表示和运算

2. 带符号整数的表示和运算

## （四）浮点数的表示和运算

1.浮点数的表示

IEEE754 标准。

2.浮点数的加/减运算

## 2.1 数制与编码

## 2.1.1 进位计数制及其数据之间的相互转换

1）R 进制转换成十进制的方法

按权展开法：R=2，8，16

先写成多项式，后计算十进制结果

$$
\begin{array}{r l} \mathrm{N} & = \mathrm{d} _ {\mathrm{n-1}} \mathrm{d} _ {\mathrm{n-2}} \dots \dots \mathrm{d} _ {1} \mathrm{d} _ {0} \mathrm{d} _ {- 1} \mathrm{d} _ {- 2} \dots \dots \mathrm{d} _ {- \mathrm{m}} \\ & = \mathrm{d} _ {\mathrm{n-1}} \times \mathrm{R} ^ {\mathrm{n-1}} + \mathrm{d} _ {\mathrm{n-2}} \times \mathrm{R} ^ {\mathrm{n-2}} + \dots \mathrm{d} _ {1} \times \mathrm{R} ^ {1} + \mathrm{d} _ {0} \times \mathrm{R} ^ {0} + \mathrm{d} _ {- 1} \times \mathrm{R} ^ {- 1} + \mathrm{d} _ {- 2} \times \mathrm{R} ^ {- 2} + \dots \mathrm{d} _ {- \mathrm{m}} \times \mathrm{R} ^ {- \mathrm{m}} \end{array}
$$

## 2）十进制转换成二进制方法

一般分为两个步骤：

整数部分的转换

除 2 取余法（基数除法）

减权定位法

小数部分的转换

乘2取整法（基数乘法）

除基 2 取余法（整数部分）

## 除基取余法

把给定的十进制数除以基数，取余数作为最低位的系数，然后继续将商部分除以基数，余数作为次低位系数，重复操作直至商为0

例如：用基数除法将(327)10转换成二进制数

<table><tr><td>2</td><td>327</td><td>余数</td><td></td></tr><tr><td>2</td><td>163</td><td>1</td><td>整数最低位</td></tr><tr><td>2</td><td>81</td><td>1</td><td></td></tr><tr><td>2</td><td>40</td><td>1</td><td></td></tr></table>

<table><tr><td>2</td><td>20</td><td>0</td><td></td></tr><tr><td>2</td><td>10</td><td>0</td><td></td></tr><tr><td>2</td><td>5</td><td>0</td><td></td></tr><tr><td>2</td><td>2</td><td>1</td><td></td></tr><tr><td>2</td><td>1</td><td>0</td><td></td></tr><tr><td></td><td>0</td><td>1</td><td>高位</td></tr></table>

(327) $_{10}$ =(101000111) $_{2}$

## 减权定位法（整数部分）

将十进制数依次从二进制的最高位权值进行比较，若够减则对应位置1，减去该权值后再往下比较，若不够减则对应位为0，重复操作直至差数为0。

例如：将 $(327)_{10}$ 转换成二进制数 $256 < 327 < 512$

<table><tr><td>327-256=71</td><td>1</td><td>高位</td></tr><tr><td>71&lt;128</td><td>0</td><td></td></tr><tr><td>71-64=7</td><td>1</td><td></td></tr><tr><td>7&lt;32</td><td>0</td><td></td></tr><tr><td>7&lt;16</td><td>0</td><td></td></tr><tr><td>7&lt;8</td><td>0</td><td></td></tr><tr><td>7-4=3</td><td>1</td><td></td></tr><tr><td>3-2=1</td><td>1</td><td></td></tr><tr><td>1-1=0</td><td>1</td><td>低位</td></tr></table>

## 乘基取整法(小数部分的转换)

把给定的十进制小数乘以2，取其整数作为二进制小数的第一位，然后取小数部分继续乘以2，将所得整数部分作为第二位小数，重复操作直至得到所需要的二进制小数例如：将 $(0.8125)_{10}$ 转换成二进制小数。

<table><tr><td colspan="3">整数部分</td></tr><tr><td>2×0.8125=1.625</td><td>1</td><td>小数点后首位</td></tr><tr><td>2×0.625=1.25</td><td>1</td><td></td></tr><tr><td>2×0.25=0.5</td><td>0</td><td></td></tr><tr><td>2×0.5=1</td><td>1</td><td>低位</td></tr><tr><td>(0.8125)10=(0.1101)2</td><td></td><td></td></tr></table>

3）二进制、八进制和十六进制之间的转换

<table><tr><td>二</td><td>&lt;--&gt;八</td><td></td><td></td><td>二</td><td>&lt;--&gt;十六</td><td></td></tr><tr><td>000</td><td>0</td><td>0000</td><td>0</td><td>1000</td><td>8</td><td></td></tr><tr><td>001</td><td>1</td><td>0001</td><td>1</td><td>1001</td><td>9</td><td></td></tr><tr><td>010</td><td>2</td><td>0010</td><td>2</td><td>1010</td><td>A</td><td></td></tr><tr><td>011</td><td>3</td><td>0011</td><td>3</td><td>1011</td><td>B</td><td></td></tr><tr><td>100</td><td>4</td><td>0100</td><td>4</td><td>1100</td><td>C</td><td></td></tr><tr><td>101</td><td>5</td><td>0101</td><td>5</td><td>1101</td><td>D</td><td></td></tr><tr><td>110</td><td>6</td><td>0110</td><td>6</td><td>1110</td><td>E</td><td></td></tr><tr><td>111</td><td>7</td><td>0111</td><td>7</td><td>1111</td><td>F</td><td></td></tr></table>

以小数点为界，对小数点前后的数分别处理，不足的位数用0补足，对整数将0补在左侧，对小数将0补在右侧。

二进制转换成十六进制

例：(110110111.01101) $_{2}$

二进制: 1, 1011, 0111.0110, 1

二进制：0001，1011，0111.0110，1000

十六进制: 1 B 7 . 6 8

(10110111.01101) $_{2}$ =(1B7.68) $_{16}$

![](images/p06_e677063d6878ab61290d768eba95fc14a8c49cd4bfdb3f7cbc9dfe1a424c7551.jpg)

![](images/p06_27908f8d6368919b5ee9a74acf63c68d25ebf4d6182a8e70bc874d5253721f0c.jpg)

## 十六进制转换成二进制

例如: $(7AC.DE)_{16}$ $=(0111, 1010, 1100.1101, 1110)_{2}$ $=(11110101100.1101111)_{2}$

二进制用 “B” 表示；八进制用 “Q” 或 “O” 表示；

十进制用 “D” 表示；十六进制用 “H” 表示；

例如： $101011\mathrm{B} = 53\mathrm{Q(O)} = 43\mathrm{D} = 2\mathrm{BH}$

## 2.1.2 定点数的编码表示

(1)真值：正、负号加某进制数绝对值的形式称为真值。

$$
\mathrm{X} = + 1 0 1 1 \mathrm{B}
$$

Y=-1011B

(2)机器数：符号数码化的数称为机器数如：

$$
\mathrm{X} = 0 1 0 1 1
$$

Y=11011

一般用 “0” 表示 “+”，“1” 表示 “-”。
正 负

无符号数的表示---寄存器的位数

反映无符号数的表示范围

8 位

$0\sim 255$

16 位
0 \~ 65535

## 有符号数

机器数与真值

真值

机器数

带符号的数

符号数字化的数

+0.1011

小数点的位置

-0.1011

小数点的位置

+1100

小数点的位置

-1100

小数点的位置

## 定点表示

小数点按约定方式标出

![](images/p06_15f0d114f5290ba91afcfcbc42a54bc2b5cb79fa7824878fc21162cce4626ecc.jpg)

小数点位置

三种有符号数的表示方法：

原码、补码、反码。

正数的编码值与真值一样

负数具有不同的编码。

编码的最高位为符号位：

0 表示正

1 表示负

## 1、原码表示法

最高位作为符号位，用 “0” 表示正号，用 “1” 表示负号，有效值部分用二进制的绝对值表示。

简单地说：原码=符号+绝对值

定义

整数

$$
[ x ] _ {\text {原}} = \left\{ \begin{array}{l l} 0, x & 2 ^ {n} > x \geq 0 \\ 2 ^ {n} - x & 0 \geq x > - 2 ^ {n} \end{array} \right.
$$

如

$$
\begin{array}{l} x = + 1 1 1 0 \quad [ x ] _ {\text {原}} = 0, 1 1 1 0 \\ x = - 1 1 1 0 [ x ] _ {\text {原}} = 2 ^ {4} + 1 1 1 0 = 1, 1 1 1 0 \end{array} \text {用逗号将符号位和数值部分隔开}
$$

带符号的绝对值表示

小数

$$
[ x ] _ {\text {原}} = \left\{ \begin{array}{l l} x & 1 > x \geq 0 \\ 1 - x & 0 \geq x > - 1 \end{array} \right.
$$

如

x 为真值

$$
\begin{array}{l} x = \boxed {+ 0. 1 1 0 1} \quad [ x ] _ {\text {原}} = 0. 1 1 0 1 \quad \text {用小数点将符号} \\ x = - 0. 1 1 0 1 \quad [ x ] _ {\text {原}} = 1 - (- 0. 1 1 0 1) = 1. 1 1 0 1 \\ x = + 0. 1 0 0 0 0 0 0 \quad [ x ] _ {\text {原}} = 0. 1 0 0 0 0 0 \quad \text {用小数点将符号} \\ x = - 0. 1 0 0 0 0 0 0 \quad [ x ] _ {\text {原}} = 1 - (- 0. 1 0 0 0 0 0) = 1. 1 0 0 0 0 0 \end{array}
$$

新东方在线

$$
[ x ] _ {\text {原}} = \boxed {1. 0 0 1 1} \quad \text {求} x - 0. 0 0 1 1
$$

例 已知

解：由定义得

$$
x = 1 - [ x ] _ {\text {原}} = 1 - 1. 0 0 1 1 = - 0. 0 0 1 1
$$

例 已知

$$
[ x ] _ {\text {原}} = \boxed {1, 1 1 0 0} \text {求} x - 1 1 0 0
$$

解: 由定义得

$$
x = 2 ^ {4} - [ x ] _ {\text {原}} = 1 0 0 0 0 - 1, 1 1 0 0 = - 1 1 0 0
$$

例 已知 $[x]_{\text{原}} = 0.1101$ 求 $x$

根据 定义 $\because [x]_{\text{原}} = 0.1101$

$$
\therefore x = + 0. 1 1 0 1
$$

例 求 $x = 0$ 的原码

解: 设 $x = +0.0000$ $[+0.0000]_{\text{原}} = 0.0000$

$$
x = - 0. 0 0 0 0 \qquad [ - 0. 0 0 0 0 ] _ {\text {原}} = 1. 0 0 0 0
$$

同理，对于整数 $[+0]_{\text{原}} = 0,0000$

$$
[ - 0 ] _ {\text {原}} = 1, 0 0 0 0
$$

$$
\therefore \quad [ + 0 ] _ {\text {原}} \neq [ - 0 ] _ {\text {原}}
$$

## 真值零

小数 0 的原码有正零和负零两种形式:

$$
[ + 0 ] _ {\text {原}} = 0. 0 0 \dots 0 0
$$

$$
[ - 0 ] _ {\text {原}} = 1. 0 0 \dots 0 0
$$

↑

符号位

若字长为 $\mathbf{n} + 1$

原码小数的范围是

原码整数的范围是

原码的特点：简单、直观

但是用原码作加法时，会出现如下问题：

<table><tr><td>要求</td><td>数1</td><td>数2</td><td>实际操作</td><td>结果符号</td></tr><tr><td>加法</td><td>正</td><td>正</td><td>加</td><td>正</td></tr><tr><td>加法</td><td>正</td><td>负</td><td>减</td><td>可正可负</td></tr><tr><td>加法</td><td>负</td><td>正</td><td>减</td><td>可正可负</td></tr><tr><td>加法</td><td>负</td><td>负</td><td>加</td><td>负</td></tr></table>

能否 只作加法？

找到一个与负数等价的正数来代替这个负数

就可使 减 → 加

【例】8位原码能表示的不同数据的个数是（）。A. 15 B. 16 C. 255 D. 256

参考答案：C

## 2、补码表示法

![](images/p06_eeba8469834d686c2f7ffabd1a3a2b971f9dbd857b483e908f90be2faf340d1b.jpg)

## (1) 补的概念

时钟 逆时针 顺时针

$$
\frac {- 3}{3}
$$

可见 -3 可用 +9 代替 减法 → 加法

称 $+9$ 是-3以12为模的补数

记作 -3 ≡ +9 (mod 12)

同理 -4 ≡ +8 (mod 12)

\- 5 ≡ +7 (mod 12)

一个负数加上“模”即得该负数的补数

一个正数和一个负数互为补数时

它们绝对值之和即为模数

计数器（模16）1011 $\rightarrow$ 0000？

![](images/p06_df85ac06c9b6600a26200c9cb1224e886d01f011fb17cd5bdf66c59a3deb8736.jpg)

新东方在线

$$
\begin{array}{c c} \frac {1 0 1 1}{- 1 0 1 1} & \frac {1 0 1 1}{+ 0 1 0 1} \\ \hline 0 0 0 0 & \boxed {1 0 0 0 0} \\ & \text {自然去掉} \end{array}
$$

可见 -1011 可用 +0101 代替

$$
- 1 0 1 1 \equiv + 0 1 0 1
$$

同理

(mod $2^{3}$ )

$$
- 0. 1 0 0 1 \equiv + 1. 0 1 1 1
$$

(mod 2)

(2) 正数的补数即为其本身

$$
\begin{array}{r l} & {\text {两个互为补数的数} \boxed {- 1 0 1 1 \equiv + 0 1 0 1} (\mathrm{mod} 2 ^ {4})} \\ & {\text {分别加上模} \quad \frac {+ 1 0 0 0 0}{+ 0 1 0 1} \equiv \frac {+ 1 0 0 0 0}{+ 1 0 1 0 1}} \\ & {\text {结果仍互为补数} \quad \therefore + 0 1 0 1 \equiv + 0 1 0 1 \pmod {2 ^ {4}} \text {丢掉}} \\ & {\text {可见} + 0 1 0 1 \xrightarrow {?} + 0 1 0 1} \\ & {\quad ? \boxed {0}, 0 1 0 1 \longrightarrow + 0 1 0 1} \\ & {\quad ? \boxed {1}, 0 1 0 1 \longrightarrow - 1 0 1 1} \\ & {2 ^ {4 + 1} - 1 0 1 1 = 1 0 0 0 0 0 \pmod {2 ^ {4 + 1}}} \\ & {\qquad \frac {- 1 0 1 1}{1 , 0 1 0 1} \text {用逗号将符号位}} \\ & {\qquad \text {和数值部分隔开}} \end{array}
$$

补码定义

整数

$$
[ x ] _ {\text {补}} = \left\{ \begin{array}{l l} 0, x & 2 ^ {n} > x \geqslant 0 \\ 2 ^ {n + 1} + x & 0 > x \geqslant - 2 ^ {n} (\mathrm{mod} 2 ^ {n + 1}) \end{array} \right.
$$

$x$ 为真值 $n$ 为整数的位数

如 $x = +1010$ $x = -1011000$

$$
\begin{array}{l l} {[ x ] _ {\text {补}} = 0, 1 0 1 0} & {[ x ] _ {\text {补}} = 2 ^ {7 + 1} + (- 1 0 1 1 0 0 0)} \\ \uparrow & = 1 0 0 0 0 0 0 0 0 \\ \text {用逗号将符号位和数值部分隔开} & - 1 0 1 1 0 0 0 \\ & \frac {1 , 0 1 0 1 0 0 0}{1 , 0 1 0 1 0 0 0} \end{array}
$$

小数

$$
[ x ] _ {\text {补}} = \left\{ \begin{array}{l l} x & 1 > x \geqslant 0 \\ 2 + x & 0 > x \geqslant - 1 (\mathrm{mod} 2) \end{array} \right.
$$

$x$ 为真值

如 $x = +0.1110$ $x = -0.1100000$

$$
\begin{array}{r l} {[ x ] _ {\text {补}} = 0. 1 1 1 0} & {[ x ] _ {\text {补}} = 2 + (- 0. 1 1 0 0 0 0 0)} \\ & {= 1 0. 0 0 0 0 0 0 0} \\ & {- 0. 1 1 0 0 0 0 0} \\ & {\overline {{1 . 0 1 0 0 0 0 0}}} \end{array}
$$

和数值部分隔开

(3) 求补码的快捷方式

设 $x = -1010$ 时

$$
\begin{array}{r l} {\text {则} [ x ] _ {\text {补}} = 2 ^ {4 + 1} - 1 0 1 0} & {= 1 1 1 1 1 + 1 - 1 0 1 0} \\ {= 1 0 0 0 0 0} & {= 1 1 1 1 1 + 1} \\ {- 1 0 1 0} & {- 1 0 1 0} \\ {\hline = 1, 0 1 1 0} & {\boxed {1 0 1 0 1} + 1} \\ & {= 1, 0 1 1 0} \\ {\text {又} [ x ] _ {\text {原}} = \boxed {1, 1 0 1 0}} \end{array}
$$

当真值为负时，补码可用原码除符号位外

每位取反，末位加1求得

新东方在线

已知 $[x]_{\text{补}} = 0.0001$

求 $x$

解：由定义得 $x = +0.0001$

例

已知 $[x]_{\text{补}} = 1.0001$

$$
[ x ] _ {\text {补}} \xrightarrow {?} [ x ] _ {\text {原}}
$$

求 $x$

$$
[ x ] _ {\text {原}} = 1. 1 1 1 1
$$

解：由定义得

$$
\therefore x = - 0. 1 1 1 1
$$

$$
x = [ x ] _ {\text {补}} - 2
$$

$$
= 1. 0 0 0 1 - 1 0. 0 0 0 0
$$

$$
= - 0. 1 1 1 1
$$

已知 $[x]_{\text{补}} = 1,1110$

求 $x$

解：由定义得

$$
[ x ] _ {\text {补}} \xrightarrow {?} [ x ] _ {\text {原}}
$$

$$
x = [ x ] _ {\text {补}} - 2 ^ {4 + 1}
$$

$$
[ x ] _ {\text {原}} = 1, 0 0 1 0
$$

$$
= 1, 1 1 1 0 - 1 0 0 0 0 0
$$

$$
\therefore x = - 0 0 1 0
$$

$$
= - 0 0 1 0
$$

当真值为 负 时，原码 可用 补码除符号位外

每位取反，末位加1求得

新东方在线

<table><tr><td></td><td>[x]补</td><td>[x]原</td></tr><tr><td>x=+70 = +1000110</td><td>0, 1000110</td><td>0,1000110</td></tr><tr><td>x=-70 = -1000110</td><td>1, 0111010</td><td>1,1000110</td></tr><tr><td>x=+0.1110</td><td>0.1110</td><td>0.1110</td></tr><tr><td>x=-0.1110</td><td>1.0010</td><td>1.1110</td></tr><tr><td>x=+0.0000 [+0]补=[-0]补</td><td>0.0000</td><td>0.0000</td></tr><tr><td>x=-0.0000</td><td>0.0000</td><td>1.0000</td></tr><tr><td>x=-1.0000</td><td>1.0000</td><td>不能表示</td></tr></table>

由小数补码定义

$$
\begin{array}{r l} {[ x ] _ {\text {补}} =} & {\left\{ \begin{array}{l l} {x} & {1 > x \geq 0} \\ {2 + x} & {0 > x \geq - 1 (\mathrm{mod} 2)} \end{array} \right.} \\ {[ - 1 ] _ {\text {补}} =} & {2 + x = 1 0. 0 0 0 0 - 1. 0 0 0 0 = 1. 0 0 0 0} \end{array}
$$

求补码的方法：

正数补码等于其原码，符号+绝对值。

负数的补码：

1、先写出该数的原码，保持符号位不变，其余各位对应求反，且在末尾加1。

2、先写出与该负数对应的正数的补码表示，将其按位求反（包括符号位），且在末尾加1。

真值零的补码是唯一的

$[+0]$ 补 $= [-0]$ 补 $= 0\dots \dots 0$

## 3、反码表示法

整数

$$
[ x ] _ {\text {反}} = \left\{ \begin{array}{l l} 0, x & 2 ^ {n} > x \geq 0 \\ (2 ^ {n + 1} - 1) + x & 0 \geq x > - 2 ^ {n} (\mathrm{mod} 2 ^ {n + 1} - 1) \end{array} \right.
$$

$x$ 为真值 $n$ 为整数的位数

如 $x = +1101$

$$
x = - 1 1 0 1
$$

$$
\begin{array}{r l} & [ x ] _ {\text {反}} = 0, 1 1 0 1 \\ & \text {用逗号将符号位} \\ & \text {和数值部分隔开} \end{array} \quad \begin{array}{r l} & [ x ] _ {\text {反}} = (2 ^ {4 + 1} - 1) - 1 1 0 1 \\ & = 1 1 1 1 1 - 1 1 0 1 \\ & = 1, 0 0 1 0 \end{array}
$$

小数

$$
[ x ] _ {\text {反}} = \left\{ \begin{array}{l l} x & 1 > x \geq 0 \\ (2 - 2 ^ {- n}) + x & 0 \geq x > - 1 (\mathrm{mod} 2 - 2 ^ {- n}) \end{array} \right.
$$

$x$ 为真值 $n$ 为小数的位数

如

$$
\begin{array}{r l} & x = + 0. 1 1 0 1 \quad x = - 0. 1 0 1 0 \\ & [ x ] _ {\text {反}} = 0. 1 1 0 1 \quad [ x ] _ {\text {反}} = (2 - 2 ^ {- 4}) - 0. 1 0 1 0 \\ & \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \text {用 小数点 将符号位} \\ & \text {和数值部分隔开} \end{array}
$$

新东方在线

例 已知 $[x]_{\text{反}} = 0,1110$ 求 $x$

解：由定义得 $x = +1110$

例 已知 $[x]_{\text{反}} = 1,1110$ 求 $x$

解：由定义得

$$
x = [ x ] _ {\text {反}} - (2 ^ {4 + 1} - 1)
$$

$$
= 1, 1 1 1 0 - 1 1 1 1 1
$$

$$
= - 0 0 0 1
$$

例 求 0 的反码

解：设 $x = +0.0000$

$$
[ + 0. 0 0 0 0 ] _ {\text {反}} = 0. 0 0 0 0
$$

$$
x = - 0. 0 0 0 0
$$

$$
[ - 0. 0 0 0 0 ] _ {\text {反}} = 1. 1 1 1 1
$$

同理，对于整数 $[+0]_{\text{反}} = 0,0000[-0]_{\text{反}} = 1,1111$

$$
\therefore \quad [ + 0 ] _ {\text {反}} \neq [ - 0 ] _ {\text {反}}
$$

## 三种机器数的小结

\- 最高位为符号位，书写上用“,”（整数）或“.”（小数）将数值部分和符号位隔开

\- 对于正数，原码 $=$ 补码 $=$ 反码

\- 对于负数，符号位为1，其数值部分

原码除符号位外每位取反末位加 $1 \rightarrow$ 补码

原码除符号位外每位取反 → 反码

设机器数字长为 8 位（其中 1 位为符号位）对于整数，当其分别代表无符号数、原码、补码和反码时，对应的真值范围各为多少？

新东方在线

<table><tr><td>二进制代码</td><td>无符号数对应的真值</td><td>原码对应的真值</td><td>补码对应的真值</td><td>反码对应的真值</td></tr><tr><td>00000000</td><td>0</td><td>+0</td><td>+0</td><td>+0</td></tr><tr><td>00000001</td><td>1</td><td>+1</td><td>+1</td><td>+1</td></tr><tr><td>00000010</td><td>2</td><td>+2</td><td>+2</td><td>+2</td></tr><tr><td> $\vdots$ </td><td> $\vdots$ </td><td> $\vdots$ </td><td> $\vdots$ </td><td> $\vdots$ </td></tr><tr><td>01111111</td><td>127</td><td>+127</td><td>+127</td><td>+127</td></tr><tr><td>10000000</td><td>128</td><td>-0</td><td>-128</td><td>-127</td></tr><tr><td>10000001</td><td>129</td><td>-1</td><td>-127</td><td>-126</td></tr><tr><td> $\vdots$ </td><td> $\vdots$ </td><td> $\vdots$ </td><td> $\vdots$ </td><td> $\vdots$ </td></tr><tr><td>11111101</td><td>253</td><td>-125</td><td>-3</td><td>-2</td></tr><tr><td>11111110</td><td>254</td><td>-126</td><td>-2</td><td>-1</td></tr><tr><td>11111111</td><td>255</td><td>-127</td><td>-1</td><td>-0</td></tr></table>

设 $[y]_{\text{补}} = y_0. y_1 y_2 \cdots y_n$ 已知 $[y]_{\text{补}}$ 求 $[-y]_{\text{补}}$

<I> [y]补 = 0. y1y2 ... yn [y]补连同符号位在内，每位取反，

$$
y = 0. y _ {1} y _ {2} \dots y _ {n}
$$

末位加1

$$
- y = - 0. y _ {1} y _ {2} \dots y _ {n}
$$

$$
[ - y ] _ {\text {补}} = 1. \overline {{y _ {1}}} \overline {{y _ {2}}} \dots \overline {{y _ {n}}} + 2 ^ {- n}
$$

$$
\begin{array}{r l} {<   \Pi >} & {[ y ] _ {\text {补}} = 1. y _ {1} y _ {2} \dots y _ {n}} \\ & {[ y ] _ {\text {原}} = 1. \overline {{{y _ {1}}}} \overline {{{y _ {2}}}} \dots \overline {{{y _ {n}}}} + 2 ^ {- n}} \\ & {\quad y = - (0. \overline {{{y _ {1}}}} \overline {{{y _ {2}}}} \dots \overline {{{y _ {n}}}} + 2 ^ {- n})} \\ & {- y = 0. \overline {{{y _ {1}}}} \overline {{{y _ {2}}}} \dots \overline {{{y _ {n}}}} + 2 ^ {- n}} \end{array}
$$

$$
[ - y ] _ {\text {补}} = 0. \overline {{y _ {1}}} \overline {{y _ {2}}} \dots \overline {{y _ {n}}} + 2 ^ {- n}
$$

“某数的补码表示”与“变补”

一个负数由原码表示转换成补码表示时，符号位是不变的，仅对数值位各位变反，末位加“1”。

变补则不论这个数的真值是正是负，一律连同符号位一起变反（所有的二进制位一起变反），末位加“1”。

[Y] 补表示的真值如果是正数，则变补后 $[-Y]$ 补所表示的真值变为负数，反之亦然。

已知 Y = -0.0110，求[Y]原、[Y]补和[-Y]补。

[Y]原=1.0110,

[Y]补=1.1010,

$[-Y]$ 补 $= 0.0110$

已知 Y=0.0110，求[Y]原、[Y]补和[-Y]补。

[Y]原=0.0110,

[Y]补=0.0110,

$[-Y]$ 补 $= 1.1010$

![](images/p06_c5b0876577968da0ad1b827a1fcc9776cbe772d12a27169fe6dc6817f072851f.jpg)

设机器字长有 $\mathbf{n} + 1$ 位

原码定点小数范围： $-(1-2^{-n})\sim(1-2^{-n})$ ,

补码定点小数范围： $-1\sim(1-2^{-n})$ 。

若字长为8位

原码定点小数范围：-127/128～127/128，

补码定点小数范围：-1～127/128

设机器字长为 $\mathbf{n} + 1$ 位，

原码定点整数范围： $-(2^{n}-1)\sim(2^{n}-1)$

补码定点整数范围： $-2^{n}\sim(2^{n}-1)$ 。

若字长为8位

原码定点整数范围：-127～127

补码定点整数范围：-128～127。

## 4. 移码表示法

补码表示很难直接判断其真值大小

如十进制

$$
x = + 2 1
$$

$$
+ 1 0 1 0 1
$$

$$
x = - 2 1
$$

$$
- 1 0 1 0 1
$$

$$
x = + 3 1
$$

$$
+ 1 1 1 1 1
$$

$$
x = - 3 1
$$

$$
\begin{array}{r l} {x + 2 ^ {5}} & \\ {+ 1 0 1 0 1 + 1 0 0 0 0 0 = 1 1 0 1 0 1} & {\text {   大   }} \\ {- 1 0 1 0 1 + 1 0 0 0 0 0 = 0 0 1 0 1 1} & {\text {   正确   }} \\ {+ 1 1 1 1 1 + 1 0 0 0 0 0 = 1 1 1 1 1 1} & {\text {   大   }} \\ {- 1 1 1 1 1 + 1 0 0 0 0 0 = 0 0 0 0 0 1} & {\text {   正确   }} \end{array}
$$

(1) 移码定义

$$
[ x ] _ {\text {移}} = 2 ^ {n} + x (2 ^ {n} > x \geqslant - 2 ^ {n})
$$

$x$ 为真值， $n$ 为整数的位数

移码在数轴上的表示

![](images/p06_1585854adfa944e6b7018ef84d19376d9f1b70ed6b94cff0da29e082c3dd8b18.jpg)

如 $x = 10100$

$$
\begin{array}{r l} {[ x ] _ {\text {移}} = 2 ^ {5} + 1 0 1 0 0 = 1, 1 0 1 0 0} & \\ {x = - 1 0 1 0 0} & {\text {用逗号将符号位}} \\ {[ x ] _ {\text {移}} = 2 ^ {5} - 1 0 1 0 0 = 0, 0 1 1 0 0} & {\text {和数值部分隔开}} \end{array}
$$

(2) 移码和补码的比较

设

$$
\mathbf {x} = + 1 1 0 0 1 0 0
$$

$$
[ x ] _ {\text {移}} = 2 ^ {7} + 1 1 0 0 1 0 0 = 1, 1 1 0 0 1 0 0
$$

$$
[ x ] _ {\text {补}} = 0, 1 1 0 0 1 0 0
$$

设 $x = -1100100$

$$
[ x ] _ {\text {移}} = 2 ^ {7} - 1 1 0 0 1 0 0 = 0, 0 0 1 1 1 0 0
$$

$[x]_{\text{补}} = 1,0011100$

补码与移码只差一个符号位

(3) 真值、补码和移码的对照表

<table><tr><td>真值 $x$ ( $n = 5$ )</td><td> $[x]_{\text{补}}$ </td><td> $[x]_{\text{移}}$ </td><td> $[x]_{\text{移}}$ 对应的十进制整数</td></tr><tr><td>-100000</td><td>100000</td><td>000000</td><td>0</td></tr><tr><td>-11111</td><td>100001</td><td>000001</td><td>1</td></tr><tr><td>-11110</td><td>100010</td><td>000010</td><td>2</td></tr><tr><td>⋮</td><td>⋮</td><td>⋮</td><td>⋮</td></tr><tr><td>-00001</td><td>111111</td><td>011111</td><td>31</td></tr><tr><td>±00000</td><td>000000</td><td>100000</td><td>32</td></tr><tr><td>+00001</td><td>000001</td><td>100001</td><td>33</td></tr><tr><td>+00010</td><td>000010</td><td>100010</td><td>34</td></tr><tr><td>⋮</td><td>⋮</td><td>⋮</td><td>⋮</td></tr><tr><td>+11110</td><td>011110</td><td>111110</td><td>62</td></tr><tr><td>+11111</td><td>011111</td><td>111111</td><td>63</td></tr></table>

(4) 移码的特点

当 $x = 0$ 时

$$
[ + 0 ] _ {\text {移}} = 2 ^ {5} + 0 = 1, 0 0 0 0 0
$$

$$
[ - 0 ] _ {\text {移}} = 2 ^ {5} - 0 = 1, 0 0 0 0 0
$$

$$
\therefore [ + 0 ] _ {\text {移}} = [ - 0 ] _ {\text {移}}
$$

当 $n = 5$ 时最小的真值为 $-2^{5} = -100000$

$$
[ - 1 0 0 0 0 0 ] _ {\text {移}} = 2 ^ {5} - 1 0 0 0 0 0 \quad = \quad 0 0 0 0 0 0
$$

可见，最小真值的移码为全0

用移码表示浮点数的阶码

能方便地判断浮点数的阶码大小

## 小数点按约定方式标出

## 一、定点表示

![](images/p06_f55ba789ef662a40e2463614cba474822b1a07d3d0ae5daee1d9ac83564cd18d.jpg)

或

![](images/p06_4d519f22ad2683b64e4a3f4bcca6f83f2245bfff4f7bb58bcf0d008a513ad7ea.jpg)

定点机 小数定点机 整数定点机
原码 $-(1 - 2^{-n}) \sim +(1 - 2^{-n})$ $-(2^{n} - 1) \sim +(2^{n} - 1)$ 补码 $-1 \sim +(1 - 2^{-n})$ $-2^{n} \sim +(2^{n} - 1)$ 反码 $-(1 - 2^{-n}) \sim +(1 - 2^{-n})$ $-(2^{n} - 1) \sim +(2^{n} - 1)$

【例】在定点机中，下列说法错误的是（）。  
A.除补码外，原码和反码不能表示-1  
B.+0的原码不等于-0的原码  
C.+0的反码不等于-0的反码  
D.对于相同的机器字长，补码比原码和反码能多表示一个负数参考答案：A

【例】假定有4个整数用8位补码分别表示为r1=FEH, r2=F2H, r3=90H, r4=F8H,若将运算结果存放在一个8位寄存器中，则下列运算会发生溢出的是（）。A. r1×r2 B. r2×r3 C. r1×r4 D. r2×r4

参考答案：B

（1）求四个数的真值
r1=FEH=11111110B, r1 真值-0000010B=-2
r2=F2H=11110010B, r2 真值-0001110B=-14
r3=90H=10010000B, r3 真值-1110000B=-112

## (2) 计算结果

$$
\mathrm{r} 1 ^ {*} \mathrm{r} 2 = (- 2) * (- 1 4) = 2 8
$$

$$
\mathrm{r} 2 ^ {*} \mathrm{r} 3 = (- 1 4) * (- 1 1 2) = 1 5 6 8
$$

$$
\mathrm{r} 1 ^ {*} \mathrm{r} 4 = (- 2) * (- 8) = 1 6
$$

$$
\mathrm{r} 2 ^ {*} \mathrm{r} 4 = (- 1 4) * (- 8) = 1 1 2
$$

## (3) 分析

运算结果存放在一个8位的寄存器中，则运算结果的范围是-128--+127，其中 $r2^{*}r3$ 超出范围，发生溢出，答案为B。

## 5、移位运算

1）. 移位的意义

$$
1 5. \mathrm{m} = 1 5 0 0. \mathrm{cm}
$$

小数点右移2位

机器用语 15 相对于小数点 左移 2 位
( 小数点不动 )

左移 绝对值扩大右移. 绝对值缩小

在计算机中，移位与加减配合，能够实现乘除运算

2). 算术移位规则

新东方在线

<table><tr><td>真值</td><td>码制</td><td>添补代码</td></tr><tr><td>正数</td><td>原码、补码、反码</td><td>0</td></tr><tr><td rowspan="4">负数</td><td>原码</td><td>0</td></tr><tr><td rowspan="2">补码</td><td>左移 添 0</td></tr><tr><td>右移 添 1</td></tr><tr><td>反码</td><td>1</td></tr></table>

【例】设机器数字长为8位（含1位符号位），写出 $A = +26$ 时，三种机器数左、右移一位和两位后的表示形式及对应的真值，并分析结果的正确性。

解： $A = +26 = +11010$

则 $[A]_{\text{原}} = [A]_{\text{补}} = [A]_{\text{反}} = 0,0011010$

<table><tr><td rowspan="2">移位操作</td><td>机器数</td><td rowspan="2">对应的真值</td></tr><tr><td> $[A]_{原} = [A]_{补} = [A]_{反}$ </td></tr><tr><td>移位前</td><td>0,0011010</td><td>+26</td></tr><tr><td>左移一位</td><td>0,0110100</td><td>+52</td></tr><tr><td>左移两位</td><td>0,1101000</td><td>+104</td></tr><tr><td>右移一位</td><td>0,0001101</td><td>+13</td></tr><tr><td>右移两位</td><td>0,0000110</td><td>+6</td></tr></table>

【例】设机器数字长为 8 位（含 1 位符号位），写出 A = -26 时，三种机器数左、右移一位和两位后的表示形式及对应的真值，并分析结果的正确性。

解： $A = -26 = -11010$

<table><tr><td>移位操作</td><td>机器数</td><td>对应的真值</td></tr><tr><td>移位前</td><td>1,0011010</td><td>-26</td></tr><tr><td>左移一位</td><td>1,0110100</td><td>-52</td></tr><tr><td>左移两位</td><td>1,1101000</td><td>-104</td></tr><tr><td>右移一位</td><td>1,0001101</td><td>-13</td></tr><tr><td>右移两位</td><td>1,0000110</td><td>-6</td></tr></table>

<table><tr><td rowspan="6">补码</td><td>移位操作</td><td>机器数</td><td>对应的真值</td></tr><tr><td>移位前</td><td>1,1100110</td><td>-26</td></tr><tr><td>左移一位</td><td>1,1001100</td><td>-52</td></tr><tr><td>左移两位</td><td>1,0011000</td><td>-104</td></tr><tr><td>右移一位</td><td>1,1110011</td><td>-13</td></tr><tr><td>右移两位</td><td>1,1111001</td><td>-7</td></tr></table>

<table><tr><td>移位操作</td><td>机器数</td><td>对应的真值</td></tr><tr><td>移位前</td><td>1,1100101</td><td>-26</td></tr><tr><td>左移一位</td><td>1,1001011</td><td>-52</td></tr><tr><td>左移两位</td><td>1,0010111</td><td>-104</td></tr><tr><td>右移一位</td><td>1,1110010</td><td>-13</td></tr><tr><td>右移两位</td><td>1,1111001</td><td>-6</td></tr></table>

## 3) 算术移位的硬件实现

![](images/p06_43b0b8f3e327856abfc34b36f30985fe9f63c7a2c3bd2e2cf57451a19f79becb.jpg)

（a）真值为正 （b）负数的原码 （c）负数的补码 （d）负数的反码
←丢 1 出错    出错    正确    正确
→丢 1 影响精度    影响精度    影响精度    正确

4) 算术移位和逻辑移位的区别
算术移位 有符号数的移位
逻辑移位 无符号数的移位
逻辑左移 低位添 0，高位移丢
逻辑右移 高位添 0，低位移丢
例如 01010011

![](images/p06_8cf34d956ad96d56a25baad2dbd917473c0196c81180256a1f2e614a42decc12.jpg)

算术左移 01011001 算术右移 11011001（补码）

高位1移丢

![](images/p06_2cdf48a1c808a83a54675fb0872e099a2d0ae5d561a564c10ed2c2ffc063aade.jpg)

![](images/p06_d723a44d617766c09dab9baee2865b42be0fe77f60675e6c7fb4cf07ad12feb6.jpg)

![](images/p06_2a290789e47313443527b6f09f71c6b52fbab1d037473a5244cddbd723813ba1.jpg)

## 6、C语言中的数值表示

有符号数

```txt
短整型 short 16 位
```

整型 int 32位

长整型 long 或 long int 64 位

无符号数

```txt
关键字 unsigned
```

```txt
unsigned short
```

```txt
unsigned int
```

强制类型转换的结果是保持二进制各位的位值不变，

仅改变解释这些位的方式。

```txt
short x=-1;
unsigned short y=x;
x=-1, y=65535;
unsigned short x=65535;
short y=x;
x=65535,y=-1
```

位数相同的有符号数转换为无符号数时，符号位解释为数值的一部分，负数转换为无符号数时数值将发生变化。

```txt
int i=65535;
short s=i;
i=65535, s=-1
```

不同字长的整数之间进行类型转换。

小字长变量向大字长变量转换

若原数字是无符号整数，则进行零扩展，扩展后的高位部分用0填充。

若原数字是有符号整数，则进行符号扩展，扩展后的高位部分用原数字符号位填充。

正数补0，负数补1.

```txt
unsiged short us=65535;
int i=us;
us=65535,i=65535;
short s=-1;
int i=s;
s=-1,i=-1;
```

当长字长向小字长转换时，系统把多余的高位部分直接截断，低位部分直接赋值。

注意：先进行字长的转换，再进行符号的转换。

在32位机器上输出si,usi,i,ui的十进制（真值）和十六进制值（机器数）是什么？

```txt
short si = -32768;
unsigned short usi = si;
int i = si;
unsigned ui = usi;
真值 机器数
si = -32768 80 00
usi = 32768 80 00
```

新东方在线

i = -32768 FF FF 80 00

ui = 32768 00 00 80 00

提示：

$32768 = 2^{15}$

=1000 0000 0000 0000B

现象：

带符号整数：符号扩展

无符号数：0扩展

【例】一个8位二进制整数，若采用补码表示，且由4个1和4个0组成，则最小值为（）。A.-120 B.-7 C.-112 D.-121

参考答案：D

【例】8位补码10010011等值扩张为16位后，其机器码数为（）。  
A.1111111110010011 B.0000000010010011  
C.1000000010010011 D.1111111101101101

参考答案：A。

【例】将用8位二进制补码表示的十进制数-121，扩张成16位二进制补码，结果用十六进制表示为
A.0087H B.FF87H C.8079H D.FFF9H

参考答案：B。

# 2.2 运算方法和运算电路

## 2.2.1 基本运算部件

运算器由算术逻辑单元 (Arithmetic Logic Unit, ALU)、移位器、状态寄存器(PSW)和通用寄存器组等组成。

运算器的基本功能包括加，减，乘，除四则运算，与、或、非、异或等逻辑运算，以及移位、求补等操作。

ALU 的核心部件是加法器。

![](images/p06_ce799bdc5443309e904ef29c5b8235527757a1eab74e28054a7f3dcf62b1123b.jpg)  
(a)一位全加器的逻辑结构

![](images/p06_f1c776d032d4d297b5e7fdc30fa079932c5877305a5cea88b449c989e12243bd.jpg)  
(b) 逻辑符号

将 n 个全加器相连可得到 n 位加法器，称为串行进位加法器。

串行进位也称行波进位，每级进位直接依赖于前一级的进位，即进位信号是逐级形成的。

![](images/p06_0586ca2a2fa73512e234e3ef7c926559d071d45d32c1db739521440b84b18112.jpg)

并行进位(也称先行进位)加法器可以加快进位产生的速度，进而提升加法运算产生结果的速度。

![](images/p06_2ff04d49ccde8674a092fe9f5687b50bbf535b27fb1282525d831082b139072a.jpg)  
4位全先行进位加法器

## 2.2.2、加减法运算

1. 补码加减运算公式

(1) 加法

整数 $[A]_{\text{补}} + [B]_{\text{补}} = [A + B]_{\text{补}} (\mathrm{mod} 2^{n+1})$

小数 $[A]_{\text{补}} + [B]_{\text{补}} = [A + B]_{\text{补}}$ (mod 2)

(2) 减法

$$
A - B = A + (- B)
$$

整数 $[A - B]_{\text{补}} = [A + (-B)]_{\text{补}} = [A]_{\text{补}} + [-B]_{\text{补}} (\bmod 2^{n+1})$

小数

$$
[ A - B ] _ {\text {补}} = [ A + (- B) ] _ {\text {补}} = [ A ] _ {\text {补}} + [ - B ] _ {\text {补}} (\mathrm{mod} 2)
$$

连同符号位一起相加，符号位产生的进位自然丢掉

【例】设 A=0.1011, B=-0.0101

求 $[A + B]_{\text{补}}$

解：

验证

$$
\begin{array}{r l r} {[ A ] _ {\text {补}} =} & {0. 1 0 1 1} & {0. 1 0 1 1} \\ {+ [ B ] _ {\text {补}} =} & {1. 1 0 1 1} & {- 0. 0 1 0 1} \\ \hline {[ A ] _ {\text {补}} + [ B ] _ {\text {补}} = 1 0. 0 1 1 0 = [ A + B ] _ {\text {补}}} & & {0. 0 1 1 0} \\ {\therefore A + B =} & {0. 0 1 1 0} \end{array}
$$

例 设 $A = -9, B = -5$

求 $[A + B]_{\text{补}}$

解：

验证

$$
\begin{array}{r l r} {[ A ] _ {\text {补}} = 1, 0 1 1 1} \\ {+ [ B ] _ {\text {补}} = 1, 1 0 1 1} \\ {\overline {{[ A ] _ {\text {补}} + [ B ] _ {\text {补}} = 1 1 , 0 0 1 0}}} & {= [ A + B ] _ {\text {补}}} & {- 1 0 0 1} \\ {\therefore A + B = - 1 1 1 0} & & {- 1 1 1 0} \end{array}
$$

例 设机器数字长为 8 位（含 1 位符号位）

且 $A = 15, B = 24$ ，用补码求 $A - B$

解： $A = 15 = 0001111$

$$
B = 2 4 = \quad 0 0 1 1 0 0 0
$$

$$
\begin{array}{r l} {[ A ] _ {\text {补}} = 0, 0 0 0 1 1 1 1} & {[ B ] _ {\text {补}} = 0, 0 0 1 1 0 0 0} \\ {+ [ - B ] _ {\text {补}} = 1, 1 1 0 1 0 0 0} \\ \hline {[ A ] _ {\text {补}} + [ - B ] _ {\text {补}} = 1, 1 1 1 0 1 1 1 = [ A - B ] _ {\text {补}}} \end{array}
$$

$$
\therefore A - B = - 1 0 0 1 = - 9
$$

练习1

设 $x = \frac{9}{16}$ $y = \frac{11}{16}$ ，用补码求 $x + y$

$$
\mathrm{x+y=-0.1100=-} \frac {1 2}{1 6} \text {   错   }
$$

练习 2 设机器数字长为 8 位（含 1 位符号位）

且 $A = -97, B = +41$ ，用补码求 $A - B$

## 3. 溢出判断

## (1) 一位符号位判溢出

参加操作的 两个数（减法时即为被减数和“求补”以后的减数）符号相同，其结果的符号与原操作数的符号不同，即为溢出

硬件实现

如

```txt
【例】已知机器字长 n=8 位，x=120，y=10，求 x+y=?
x=+1111000, y=+0001010
[x]补=0111 1000
+[y]补=0000 1010
[x+y]补=1000 0010
```

(2) 两位符号位判溢出-变形补码，以 4 为模

$$
[ x ] _ {\text {补} ^ {\prime}} = \left\{ \begin{array}{l l} x & 1 > x \geqslant 0 \\ 4 + x & 0 > x \geqslant - 1 (\mathrm{mod} 4) \end{array} \right.
$$

$$
[ x ] _ {\text {补} ^ {\prime}} + [ y ] _ {\text {补} ^ {\prime}} = [ x + y ] _ {\text {补} ^ {\prime}} \pmod {4}
$$

$$
[ x - y ] _ {\text {补} ^ {\prime}} = [ x ] _ {\text {补} ^ {\prime}} + [ - y ] _ {\text {补} ^ {\prime}} \pmod {4}
$$

结果的双符号位相同 未溢出 00.××××

结果的双符号位 不同 溢出 10. ××××

最高符号位 代表其 真正的符号

已知 $\mathbf{x} = 0.1011, \mathbf{y} = 0.0111$ ，求 $\mathbf{x} + \mathbf{y} = ?$

[x]补=00.1011 [y]补=00.0111

两符号位为01，表示正向溢出

已知 x=-0.1011, y=0.0111，求 x-y=?
[x]补=11.0101 [-y]补=11.1001
[x]补=11.0101
[y]补=11.1001
[x-y]补=10.1110
两符号位为 10，表示负向溢出

## (3) 进位判断法

当两个单符号位的补码进行加减运算时，若最高数值位向符号位的进位值 C 与符号位产生的进位输出值 S 相同，则没有溢出发生。如果两个进位值不同，则有溢出发生。

其判断溢出的表达式为：

$$
\mathbf {V} = \mathbf {S} \oplus \mathbf {C}
$$

若 $\mathbf{V} = 1$ ，则有溢出发生；

若 $\mathrm{V} = 0$ ，则无溢出发生；

已知： $x=-0.0011,y=0.1001$ ,求 $x+y=?$

[x]补=1.1101 [y]补=0.1001

[x]补=1.1101

[y]补=0.1001

$[\mathbf{x} + \mathbf{y}]$ 补 $= 10.0110$

U

符号位有进位

最高有效位有进位

$\mathbf{V} = \mathbf{S}\oplus \mathbf{C} = 0$ ，所以无溢出。

已知： $x=-0.1011,y=-0.0111$ ,求 $x+y=$ ?

[x]补=1.0101 [y]补=1.1001

[x]补=1.0101

[y]补=1.1001

$[\mathbf{x} + \mathbf{y}]$ 补 $= 10.1110$

符号位有进位

最高有效位没有进位

$V=S\oplus C=1$ ，所以有溢出。

4. 补码加减法的硬件配置

![](images/p06_eb8449ecfcb3ed03f92085bd6ff32eb25ac2d2402570990657aabd08b0c9efe9.jpg)

A、X 均 $n+1$ 位

用减法标记 $G_{s}$ 控制求补逻辑

补码加减法运算器

![](images/p06_311eb0a84281a3e6477515422ca429a353f25c9fcd87e2e17bb7204d10660951.jpg)

零标志 ZF: ZF = 1 表示结果 F 为 0。

对于无符号数和有符号数的运算，ZF 都有意义。

溢出标志 OF:

判断有符号数运算是否溢出，它是符号位进位与最高数位进位的异或结果。

符号标志 SF:

表示结果的符号，即 F 的最高位。对于无符号数运算，SF 没有意义。

进/借位标志 CF:

表示无符号数运算时的进位/借位，判断是否发生溢出。

加法时， $\mathrm{CF} = 1$ 表示结果溢出，因此CF等于进位输出Cout。

减法时， $\mathrm{CF} = 1$ 表示有借位，即不够减，所以CF等于进位输出Cout取反。

综合可得 $\mathrm{CF} = \mathrm{Sub} \oplus \mathrm{Cout}$ 。

【例】一个 C 语言程序在一台 32 位机器上运行。程序中定义了三个变量 x、y、z，其中 x 和 z 是 int 型，y 为 short 型。当 x=127，y=-9 时，执行赋值语句 $z=x+y$ 后，x、y、z 的值分别是

A. X=0000007FH, y=FFF9H, z=00000076H

B. X=0000007FH, y=FFF9H, z=FFFF0076H

C. X=0000007FH, y=FFF7H, z=FFFF0076H

D. X=0000007FH, y=FFF7H, z=00000076H

参考答案D

1）转成32位补码

$[127]_{\text{补}} = [1111111B]_{\text{补}} = [+00000000000000000000000001111111B]_{\text{补}}$

=00000000000000000000000001111111B

=0000 007FH

$[-9]_{\text{补}} = [-1001\mathrm{B}]_{\text{补}}$

$= [-000000000000000000000000000001001B]_{\text{补}}$

=1111111111111111111111111110111B

=FFFF FFF7H

2）求 $\mathbf{x} + \mathbf{y}$ 的真值及补码

127+ (-9) = 118

$[118]_{\text{补}} = [1110110B]_{\text{补}} = [+00000000000000000000000001110110B]_{\text{补}}$

=00000000000000000000000001110110B

=00076H

或补码直接求和：

0000007FH+FFFFFFF7H=00000076H

新东方在线

## 2.2.3 乘除运算

乘法  
除法  
基本工作原理  
基本逻辑电路  
定点小数为例

## 一、乘法运算

1. 分析笔算乘法

$$
A = - 0. 1 1 0 1
$$

$$
B = 0. 1 0 1 1
$$

$A \times B = -0.10001111$ 乘积的符号心算求得

$$
\begin{array}{r} 0. 1 1 0 1 \\ \times 0. 1 0 1 1 \\ \hline 1 1 0 1 \\ 1 1 0 1 \\ 0 0 0 0 \\ 1 1 0 1 \\ \hline 0. 1 0 0 0 1 1 1 1 \end{array}
$$

√符号位单独处理

√ 乘数的某一位决定是否加被乘数

? 4 个位积一起相加

√ 乘积的位数扩大一倍

2. 笔算乘法改进

第一步 被乘数 $\mathbf{A} + 0$ ①

第二步 右移一位，得新的部分积 ②

第三步 部分积 + 被乘数 ③

第八步 右移一位，得结果 ⑧

3. 改进后的笔算乘法过程（竖式）

<table><tr><td>部分积</td><td>乘数</td><td>说明</td></tr><tr><td>0.0000+0.1101</td><td> $101\underline{1}$ </td><td>初态,部分积=0乘数为1,加被乘数</td></tr><tr><td>0.11010.0110+0.1101</td><td> $110\underline{1}$ </td><td>→1,形成新的部分积乘数为1,加被乘数</td></tr><tr><td>1.00110.1001+0.0000</td><td> $111\underline{0}$ </td><td>→1,形成新的部分积乘数为0,加0</td></tr><tr><td>0.10010.0100+0.1101</td><td> $111\underline{1}$ </td><td>→1,形成新的部分积乘数为1,加被乘数</td></tr><tr><td>1.00010.1000</td><td> $111$ </td><td>→1,得结果</td></tr></table>

## 小结

乘法运算可用加和移位实现 $n = 4$ ，加4次，移4次

由乘数的末位决定被乘数是否与原部分积相加，然后 $\rightarrow 1$ 位形成新的部分积，同时乘数 $\rightarrow 1$ 位（末位移丢），空出高位存放部分积的低位。

被乘数只与部分积的高位相加
硬件 3 个寄存器，具有移位功能
1 个全加器

## 4. 原码乘法

(1) 原码一位乘运算规则

以小数为例

设 $[x]_{\text{原}} = x_0.x_1x_2$

$$
[ y ] _ {\text {原}} = y _ {0}. y _ {1} y _ {2}
$$

$$
\begin{array}{r l} {[ x \bullet y ] _ {\text {原}} = (x _ {0} \oplus y _ {0}). (0. x _ {1} x _ {2} \dots x _ {n}) (0. y _ {1} y _ {2} \dots y _ {n})} \\ & {= (x _ {0} \oplus y _ {0}). x ^ {*} y ^ {*}} \end{array}
$$

式中 $x^{*}=0.x_{1}x_{2}\cdots x_{n}$ 为 x 的绝对值

$$
y ^ {*} = 0. y _ {1} y _ {2} \dots y _ {n}
$$

为 $y$ 的绝对值

乘积的符号位单独处理 $x_0 \oplus y_0$

数值部分为绝对值相乘 $x^{*} \cdot y^{*}$

(2) 原码一位乘递推公式

$$
\begin{array}{l} x ^ {*}. y ^ {*} = x ^ {*} (0. y _ {1} y _ {2} \dots y _ {n}) \\ \qquad = x ^ {*} (y _ {1} 2 ^ {- 1} + y _ {2} 2 ^ {- 2} + \dots + y _ {n} 2 ^ {- n}) \\ \qquad = 2 ^ {- 1} (y _ {1} x ^ {*} + 2 ^ {- 1} (y _ {2} x ^ {*} + \dots 2 ^ {- 1} (y _ {n} x ^ {*} + 0) \dots)) \\ \underbrace {\cdots \underbrace {(y _ {n} x ^ {*} + 0)} _ {z _ {0}}} _ {z _ {n}} \\ z _ {0} = 0 \\ z _ {1} = 2 ^ {- 1} (y _ {n} x ^ {*} + z _ {0}) \\ z _ {2} = 2 ^ {- 1} (y _ {n - 1} x ^ {*} + z _ {1}) \\ \vdots \\ z _ {n} = 2 ^ {- 1} (y _ {1} x ^ {*} + z _ {n - 1}) \end{array}
$$

已知 $\mathbf{x} = -0.1110\quad \mathrm{y} = 0.1101$ 求 $[x\cdot y]_{\text{原}}$

解：数值部分的运算

## 新东方在线

<table><tr><td></td><td>部分积</td><td>乘数</td><td>说明</td></tr><tr><td></td><td>0.0000+0.1110</td><td>110 $\underline{1}$ </td><td>部分积 初态  $z_0 = 0$ + $x^*$ </td></tr><tr><td>逻辑右移</td><td>0.11100.0111+0.0000</td><td>011 $\underline{0}$ </td><td>→1,得  $z_1$ +0</td></tr><tr><td>逻辑右移</td><td>0.01110.0011+0.1110</td><td>0101 $\underline{1}$ </td><td>→1,得  $z_2$ + $x^*$ </td></tr><tr><td>逻辑右移</td><td>1.00010.1000+0.1110</td><td>10110 $\underline{1}$ </td><td>→1,得  $z_3$ + $x^*$ </td></tr><tr><td>逻辑右移</td><td>1.01100.1011</td><td>1100110</td><td>→1,得  $z_4$ </td></tr></table>

结果

① 乘积的符号位 $x_0 \oplus y_0 = 1 \oplus 0 = 1$

② 数值部分按绝对值相乘

$$
x ^ {*} \cdot y ^ {*} = 0. 1 0 1 1 0 1 1 0
$$

$$
\text {则} [ x \bullet y ] _ {\text {原}} = 1. 1 0 1 1 0 1 1 0
$$

特点 绝对值运算

用移位的次数判断乘法是否结束

逻辑移位

(3) 原码一位乘的硬件配置

![](images/p06_e6c8ad886bf84412807cb3658b0a7a679c5d191069e147320067171949129ff1.jpg)

A、X、Q 均 $n+1$ 位

移位和加受末位乘数控制

## 原码一位乘法

1、被乘数和乘数的绝对值参加运算

2、符号位：同号为正，异号为负

3、乘积采用双倍字长

4、主要通过求和、右移操作完成乘法运算

5、结果不会溢出

5. 补码乘法

## 设被乘数

(1) 补码一位乘运算规则

以小数为例

设 被乘数 $[x]_{补}=x_{0}.x_{1}x_{2}\cdots x_{n}$

乘数 $[y]_{\text{补}} = y_0. y_1 y_2 \cdots y_n$

① 被乘数任意，乘数为正

同原码乘但加和移位按补码规则运算乘积的符号自然形成

② 被乘数任意，乘数为负

乘数 $[y]_{补}$ ，去掉符号位，操作同①

最后加 $[-x]_{\text{补}}$ ，校正

2）被乘数 $x$ 符号任意，乘数 $y$ 符号为负

则

$$
\begin{array}{r l} & {\left[ x \right] _ {\text {补}} = x _ {0}. x _ {1} x _ {2} \dots x _ {n}} \\ & {\left[ y \right] _ {\text {补}} = 1. y _ {1} y _ {2} \dots y _ {n} = 2 + y (\mathrm{mod} 2)} \\ & {\qquad y = \left[ y \right] _ {\text {补}} - 2 = 1. y _ {1} y _ {2} \dots y _ {n} - 2 = 0. y _ {1} y _ {2} \dots y _ {n} - 1} \\ & {\qquad x \cdot y = x (0, y _ {1} y _ {2} \dots y _ {n} - 1)} \\ & {\qquad = x (0, y _ {1} y _ {2} \dots y _ {n}) - x} \\ & {\left. x \cdot y \right] _ {\text {补}} = \left[ x (0, y _ {1} y _ {2} \dots y _ {n}) \right] _ {\text {补}} + \left[ - x \right] _ {\text {补}}} \end{array}
$$

故

将上式 $0.y_{1}y_{2}\cdots y_{n}$ 视为一个正数，正好与上述情况相同。

则 $[x(0, y_1 y_2 \cdots y_n)]_{\text{补}} = [x]_{\text{补}}(0, y_1 y_2 \cdots y_n)$

所以 $\left[x\cdot y\right]_{补}=\left[x\right]_{补}\left(0.y_{1}y_{2}\cdots y_{n}\right)+\left[-x\right]_{补}$

Booth 算法 （被乘数、乘数符号任意）

$$
\begin{array}{r l} & {\text {设} [ x ] _ {\text {补}} = x _ {0}. x _ {1} x _ {2} \dots x _ {n} \quad [ y ] _ {\text {补}} = y _ {0}. y _ {1} y _ {2} \dots y _ {n}} \\ & {\qquad [ x \cdot y ] _ {\text {补}} \qquad - [ x ] _ {\text {补}} = + [ - x ] _ {\text {补}}} \\ & {= [ x ] _ {\text {补}} (0. y _ {1} \dots y _ {n}) - [ x ] _ {\text {补}} \cdot y _ {0}} \\ & {= [ x ] _ {\text {补}} (y _ {1} 2 ^ {- 1} + y _ {2} 2 ^ {- 2} + \dots + y _ {n} 2 ^ {- n}) - [ x ] _ {\text {补}} \cdot y _ {0}} \\ & {= [ x ] _ {\text {补}} (- y _ {0} + y _ {1} 2 ^ {- 1} + y _ {2} 2 ^ {- 2} + \dots + y _ {n} 2 ^ {- n}) \qquad 2 ^ {- 1} = 2 ^ {0} - 2 ^ {- 1}} \\ & {= [ x ] _ {\text {补}} [ - y _ {0} + (y _ {1} - y _ {1} 2 ^ {- 1}) + (y _ {2} 2 ^ {- 1} - y _ {2} 2 ^ {- 2}) + \dots + (y _ {n} 2 ^ {- (n - 1)} - y _ {n} 2 ^ {- n}) ]} \\ & {= [ x ] _ {\text {补}} [ (y _ {1} - y _ {0}) + (y _ {2} - y _ {1}) 2 ^ {- 1} + \dots + (y _ {n} - y _ {n - 1}) 2 ^ {- (n - 1)} + (0 - y _ {n}) 2 ^ {- n}) ]} \\ & {= [ x ] _ {\text {补}} [ (y _ {1} - y _ {0}) + (y _ {2} - y _ {1}) 2 ^ {- 1} + \dots - (y _ {n + 1} - y _ {n}) 2 ^ {- n} ] \qquad \text {附加位} y _ {n + 1}} \\ & {\qquad y _ {1} 2 ^ {- 1} + \dots + y _ {n} 2 ^ {- n}} \end{array}
$$

Booth 算法递推公式

$$
\begin{array}{r l} & {[ z _ {0} ] _ {\text {补}} = 0} \\ & {[ z _ {1} ] _ {\text {补}} = 2 ^ {- 1} \{(y _ {n + 1} - y _ {n}) [ x ] _ {\text {补}} + [ z _ {0} ] _ {\text {补}} \} \qquad y _ {n + 1} = 0} \\ & {\quad \vdots} \\ & {[ z _ {n} ] _ {\text {补}} = 2 ^ {- 1} \{(y _ {2} - y _ {1}) [ x ] _ {\text {补}} + [ z _ {n - 1} ] _ {\text {补}} \}} \\ & {[ x \cdot y ] _ {\text {补}} = [ z _ {n} ] _ {\text {补}} + (y _ {1} - y _ {0}) [ x ] _ {\text {补}}} \end{array}
$$

最后一步不移位

如何实现

<table><tr><td colspan="2"> $y_{i}$   $y_{i+1}$ </td><td> $y_{i+1}-y_{i}$ </td><td>操作</td></tr><tr><td>0</td><td>0</td><td>0</td><td> $\rightarrow 1$ </td></tr><tr><td>0</td><td>1</td><td>1</td><td> $+[x]_{\text{补}} \rightarrow 1$ </td></tr><tr><td>1</td><td>0</td><td>-1</td><td> $+[-x]_{\text{补}} \rightarrow 1$ </td></tr><tr><td>1</td><td>1</td><td>0</td><td> $\rightarrow 1$ </td></tr></table>

已知 $x = +0.0011$ $y = -0.1011$ 求 $[x.y]_{\text{补}}$

解：

<table><tr><td></td><td>0 0 . 0 0 0 0+ 1 1 . 1 1 0 1</td><td>1 . 0 1 0 1</td><td>0+[-x]补</td><td>[x]补=0.0011</td></tr><tr><td>补码右移</td><td>1 1 . 1 1 0 11 1 . 1 1 1 0+ 0 0 . 0 0 1 1</td><td>1 1 0 1 0</td><td>1→1+[x]补</td><td>[y]补=1.0101[-x]补=1.1101</td></tr><tr><td>补码右移</td><td>0 0 . 0 0 0 10 0 . 0 0 0 0+ 1 1 . 1 1 0 1</td><td>11 1 0 1</td><td>0→1+[-x]补</td><td></td></tr><tr><td>补码右移</td><td>1 1 . 1 1 0 11 1 . 1 1 1 0+ 0 0 . 0 0 1 1</td><td>1 11 1 1 1</td><td>1→1+[x]补</td><td>∴ [x·y]补=1.11011111</td></tr><tr><td>补码右移</td><td>0 0 . 0 0 0 10 0 . 0 0 0 0+ 1 1 . 1 1 0 1</td><td>1 1 11 1 1 1</td><td>1→1+[-x]补</td><td></td></tr><tr><td></td><td>1 1 . 1 1 0 1</td><td>1 1 1</td><td></td><td>最后一步不移位</td></tr></table>

## Booth 算法的硬件配置

![](images/p06_d0e069374a7b949028ec005ca4ecec91e5e0ca2f0f3f199abb61bbb6f524426a.jpg)

A、X、Q 均 $n + 2$ 位

移位和加受末两位乘数控制

## 补码一位乘法

1、符号位和数值位一起参加运算

2、乘积采用双倍字长

3、主要通过求和、右移操作完成乘法运算

4、结果不会溢出

## 乘法小结

\- 整数乘法与小数乘法完全相同

可用逗号代替小数点

\- 原码乘 符号位 单独处理
补码乘 符号位 自然形成

\- 原码乘去掉符号位运算 即为无符号数乘法

●不同的乘法运算需有不同的硬件支持

## 二、除法运算

1. 分析笔算除法

$x = -0.1011$ $y = 0.1101$ 求

$x \div y$

0.1101) 0.10110
0.01101
0.010010
0.001101
0.00010100
0.00001101
0.00000111√商符单独处理

？心算上商

？余数不动低位补“0”减右移一位的除数

？上商位置不固定

$x\div y = -0.1101$ 商符心算求得

余数 0.00000111

## 2. 笔算除法和机器除法的比较

笔算除法 机器除法
商符单独处理 符号位异或形成
心算上商 |x| - |y| > 0 上商 1
|x| - |y| < 0 上商 0

余数不动低位补“0” 余数左移一位低位补“0”

减右移一位的除数 减除数

2 倍字长加法器 1 倍字长加法器
上商位置 不固定 在寄存器 最末位上商

3. 原码除法

以小数为例

$$
[ x ] _ {\text {原}} = x _ {0}. x _ {1} x _ {2} \dots x _ {n}
$$

$$
[ y ] _ {\text {原}} = y _ {0}. y _ {1} y _ {2} \dots y _ {n}
$$

$$
[ \frac {x}{y} ] _ {\text {原}} = (x _ {0} \oplus y _ {0}) \bullet \frac {x ^ {*}}{y ^ {*}}
$$

式中 $x^{*}=0.x_{1}x_{2}\cdots x_{n}$ 为 x 的绝对值 $y^{*}=0.y_{1}y_{2}\cdots y_{n}$ 为 y 的绝对值

商的符号位单独处理 $x_0 \oplus y_0$

数值部分为绝对值相除 $\frac{x^{*}}{y^{*}}$

约定小数定点除法 $x^{*} <   y^{*}$ 整数定点除法 $x^{*} > y^{*}$ 被除数不等于0 除数不能为0

(1) 恢复余数法

$$
x = - 0. 1 0 1 1 \qquad y = - 0. 1 1 0 1 \qquad \text {求} [ \frac {x}{y} ] _ {\text {原}}
$$

解： $[x]_{\text{原}} = 1.1011$ $[y]_{\text{原}} = 1.1101$ $[y^{*}]_{\text{补}} = 0.1101$ $[-y^{*}]_{\text{补}} = 1.0011$

① $x_0 \oplus y_0 = 1 \oplus 1 = 0$

②

<table><tr><td>被除数(余数)</td><td>商</td><td>说明</td></tr><tr><td>0.1011+1.0011</td><td>0.0000</td><td> $+[-y^{*}]_{补}$ </td></tr><tr><td>1.1110+0.1101</td><td>0</td><td>余数为负,上商0恢复余数  $+[y^{*}]_{补}$ </td></tr><tr><td>0.1011逻辑左移1.0110+1.0011</td><td>00</td><td>恢复后的余数 $\leftarrow 1$  $+[-y^{*}]_{补}$ </td></tr><tr><td>0.1001逻辑左移1.0010+1.0011</td><td>0101</td><td>余数为正,上商1 $\leftarrow 1$  $+[-y^{*}]_{补}$ </td></tr></table>

<table><tr><td>被除数(余数)</td><td>商</td><td>说明</td></tr><tr><td>0.0101</td><td>011</td><td>余数为正,上商1</td></tr><tr><td>0.1010</td><td>011</td><td>←1</td></tr><tr><td>+1.0011</td><td></td><td>+[-y*]补</td></tr><tr><td>1.1101</td><td>0110</td><td>余数为负,上商0</td></tr><tr><td>+0.1101</td><td></td><td>恢复余数+[y*]补</td></tr><tr><td>0.1010</td><td>0110</td><td>恢复后的余数</td></tr><tr><td>1.0100</td><td>0110</td><td>←1</td></tr><tr><td>+1.0011</td><td></td><td>+[-y*]补</td></tr><tr><td>0.0111</td><td>01101</td><td>余数为正,上商1</td></tr></table>

$$
\frac {x ^ {*}}{y ^ {*}} = 0. 1 1 0 1
$$

上商5次

$\therefore \left[\frac{x}{y}\right]_{\text{原}} = 0.1101$ 第一次上商判溢出

余数为正 上商1 移4次

余数为负 上商 0，恢复余数

(2) 不恢复余数法 （加减交替法）

\- 恢复余数法运算规则

余数 $R_{i} > 0$ 上商“1”， $2R_{i} - y^{*}$

余数 $R_{i}<0$ 上商 “0”， $R_{i}+y^{*}$ 恢复余数

$$
2 (R _ {i} + y ^ {*}) - y ^ {*} = 2 R _ {i} + y ^ {*}
$$

\- 不恢复余数法运算规则

上商“1” $2R_{i} - y^{*}$ 加减交替

上商“0” $2R_{i} + y^{*}$

$x = -0.1011$ $y = -0.1101$ 求 $[\frac{x}{y}]_{\text{原}}$

<table><tr><td></td><td>0.1011</td><td>0.0000</td><td></td></tr><tr><td></td><td>+1.0011</td><td></td><td> $+[-y^{*}]_{补}$ </td></tr><tr><td rowspan="3">逻辑左移</td><td>1.1110</td><td>0</td><td>余数为负,上商0</td></tr><tr><td>1.1100</td><td>0</td><td> $\leftarrow 1$ </td></tr><tr><td>+0.1101</td><td></td><td> $+[y^{*}]_{补}$ </td></tr><tr><td rowspan="3">逻辑左移</td><td>0.1001</td><td>01</td><td>余数为正,上商1</td></tr><tr><td>1.0010</td><td>01</td><td> $\leftarrow 1$ </td></tr><tr><td>+1.0011</td><td></td><td> $+[-y^{*}]_{补}$ </td></tr><tr><td rowspan="3">逻辑左移</td><td>0.0101</td><td>011</td><td>余数为正,上商1</td></tr><tr><td>0.1010</td><td>011</td><td> $\leftarrow 1$ </td></tr><tr><td>+1.0011</td><td></td><td> $+[-y^{*}]_{补}$ </td></tr><tr><td rowspan="3">逻辑左移</td><td>1.1101</td><td>0110</td><td>余数为负,上商0</td></tr><tr><td>1.1010</td><td>0110</td><td> $\leftarrow 1$ </td></tr><tr><td>+0.1101</td><td></td><td> $+[y^{*}]_{补}$ </td></tr><tr><td></td><td>0.0111</td><td>01101</td><td>余数为正,上商1</td></tr></table>

$$
[ x ] _ {\text {原}} = 1. 1 0 1 1
$$

$$
[ y ] _ {\text {原}} = 1. 1 1 0 1
$$

$$
[ x ^ {*} ] _ {\text {补}} = 0. 1 0 1 1
$$

$$
[ y ^ {*} ] _ {\text {补}} = 0. 1 1 0 1
$$

$$
[ - y ^ {*} ] _ {\mathrm{补}} = 1. 0 0 1 1
$$

结果
① $x_{0} \oplus y_{0}=1 \oplus 1=0$ ② $\frac{x^{*}}{y^{*}}=0.1101$ ∴ $\left[\frac{x}{y}\right]_{原}=0.1101$

特点 上商 $n + 1$ 次第一次上商判溢出移 $n$ 次，加 $n + 1$ 次用移位的次数判断除法是否结束

(3) 原码加减交替除法硬件配置

![](images/p06_0a2a5b4e712ddbf1fc59303c7e019acc26c76d6a13325f15f1288fba39854950.jpg)

A、X、Q 均 $n+1$ 位
用 $Q_{n}$ 控制加减交替

4. 补码除法
(1) 商值的确定
① 比较被除数和除数绝对值的大小
x 与 y 同号

新东方在线

$$
x = 0. 1 0 1 1
$$

$$
[ x ] _ {\text {补}} = 0. 1 0 1 1
$$

$$
[ x ] _ {\text {补}} = 0. 1 0 1 1 \qquad x ^ {*} > y ^ {*}
$$

$$
y = 0. 0 0 1 1
$$

$$
[ y ] _ {\text {补}} = 0. 0 0 1 1
$$

$$
\frac {+ [ - y ] _ {\text {补}} = 1 . 1 1 0 1}{[ R _ {i} ] _ {\text {补}} = 0 . 1 0 0 0}
$$

$$
[ R ] _ {\mathrm{补}} \mathrm{与} [ y ] _ {\mathrm{补}} \mathrm{同号}
$$

“够减”

$$
x = - 0. 0 0 1 1
$$

$$
[ x ] _ {\text {补}} = 1. 1 1 0 1
$$

$$
[ x ] _ {\text {补}} = 1. 1 1 0 1
$$

$$
x ^ {*} <   y ^ {*}
$$

$$
y = - 0. 1 0 1 1
$$

$$
[ y ] _ {\text {补}} = 1. 0 1 0 1
$$

$$
+ [ - y ] _ {\text {补}} = 0. 1 0 1 1
$$

$$
[ R _ {i} ] _ {\text {补}} = \boxed {0. 1 0 0 0}
$$

“不够减”

$\mathbf{x}$ 与 $\mathbf{y}$ 同号

$$
x = 0. 1 0 1 1
$$

$$
[ x ] _ {\text {补}} = 0. 1 0 1 1
$$

$$
[ x ] _ {\text {补}} = 0. 1 0 1 1
$$

$$
x ^ {*} > y ^ {*}
$$

$$
y = - 0. 0 0 1 1
$$

$$
[ y ] _ {\text {补}} = 1. 1 1 0 1
$$

$$
+ [ y ] _ {\text {补}} = 1. 1 1 0 1
$$

$$
[ R _ {i} ] _ {\text {补}} = 0. 1 0 0 0
$$

$$
x = - 0. 0 0 1 1
$$

$$
[ x ] _ {\text {补}} = 1. 1 1 0 1
$$

$$
y = 0. 1 0 1 1
$$

$$
[ x ] _ {\text {补}} = 1. 1 1 0 1
$$

$$
[ y ] _ {\text {补}} = 0. 1 0 1 1
$$

$$
x ^ {*} <   y ^ {*}
$$

$$
+ [ y ] _ {\text {补}} = 0. 1 0 1 1
$$

$$
[ R _ {i} ] _ {\text {补}} = 0. 1 0 0 0
$$

$[R]_{补}$ 与 $[y]_{补}$ 同号“不够减”

小结

<table><tr><td> $[x]_{补}$ 和 $[y]_{补}$ </td><td>求 $[R_i]_{补}$ </td><td> $[R_i]_{补}$ 与 $[y]_{补}$ </td></tr><tr><td>同号</td><td> $[x]_{补}-[y]_{补}$ </td><td>同号,“够减”</td></tr><tr><td>异号</td><td> $[x]_{补}+[y]_{补}$ </td><td>异号,“够减”</td></tr></table>

## 总结

补码除法共上商 $n+1$ 次（末位恒置 1）

第一次为商符

第一次商可判溢出

➢ 加 n 次 移 n 次

用移位的次数判断除法是否结束

精度误差最大为 2-n

## 补码除和原码除（加减交替法）比较

<table><tr><td></td><td>原码除</td><td>补码除</td></tr><tr><td>商符</td><td> $x_0 \oplus y_0$ </td><td>自然形成</td></tr><tr><td>操作数</td><td>绝对值补码</td><td>补码</td></tr><tr><td>上商原则</td><td>余数的正负</td><td>比较余数和除数的符号</td></tr><tr><td>上商次数</td><td> $n+1$ </td><td> $n+1$ </td></tr><tr><td>加法次数</td><td> $n+1$ </td><td> $n$ </td></tr><tr><td>移位</td><td>逻辑左移</td><td>逻辑左移</td></tr><tr><td>移位次数</td><td> $n$ </td><td> $n$ </td></tr><tr><td>第一步操作</td><td> $[x^*]_{\text{补}} - [y^*]_{\text{补}}$ </td><td>同号 $[x]_{\text{补}} - [y]_{\text{补}}$ 异号 $[x]_{\text{补}} + [y]_{\text{补}}$ </td></tr></table>

## 2.3 整数的表示和运算

## 2.3.1.无符号整数的表示和运算

无符号整数，所有位均为数值位, unsigned

加法和减法运算等同补码运算，采用同样的运算电路

加法溢出：CF位 $= 1$ 溢出

## 无符号整数的乘法

假定两个 n 位无符号整数 xu 和 yu 对应的机器数为 Xu 和 Yu, pu = xu × yu, pu 为 n 位无符号整数且对应的机器数为 Pu;

$\mathbf{X}^{*}\mathbf{Y}$ 的高 $\mathbf{n}$ 位可以用来判断溢出，规则如下：

无符号：若高 $\mathbf{n}$ 位全0，则不溢出，否则溢出

硬件可保留 2n 位乘积，故有些指令的乘积为 2n 位，可供软件使用

如果程序不采用防止溢出的措施，且编译器也不生成用于溢出处理的代码，就会发生一些由于整数溢出而带来的问题。

## 带符号整数的乘法

两个 n 位带符号整数 xs 和 ys 对应的机器数为 Xs 和 Ys, ps=xs×ys, ps 为 n 位带符号整数且对应的机器数为 Ps。

$\mathrm{X^{*}Y}$ 的高 $\mathbf{n}$ 位可以用来判断溢出，规则如下：

带符号：若高 n 位全 0 或全 1 且等于低 n 位的最高位，则不溢出。

![](images/p06_ac7a3b40e480a7901dabdc9f9549b9963681f750a5fbb3d592412ce626a77dfa.jpg)

## 快速乘法器-陈列乘法器

![](images/p06_0b6b53a6ffd927cb3be9a695bb4dc76a168d31dfc6289a3bce301dc1202335f3.jpg)

## 2.3.2.带符号整数的表示和运算

两个 $\mathbf{n}$ 位数相除的情况：

(1)定点正整数（即无符号数）相除：

在被除数的高位添 $\mathbf{n}$ 个0

(2)定点正小数（即原码小数）相除：

在被除数的低位添加 $\mathbf{n}$ 个0

这样，就将所有情况都统一为：

一个 $2\mathbf{n}$ 位数除以一个 $\mathbf{n}$ 位数

![](images/p06_a7537ccec60b7f6a524c064a7db007981178f92ce3e11ca70ea1eb885dec1405.jpg)

## 除法的异常问题

1、除数为0

2、溢出问题：

对于整数除法，只有当-147483648/-1时会发生溢出，其他情况下，因为商的绝对值不可能比被除数的绝对值更大，因而肯定不会发生溢出。

# 2.4浮点数的表示和运算

## 2.4.1.浮点数的表示

IEEE754 标准。

$N = S \times r^{j}$ 浮点数的一般形式

$S$ 尾数 $j$ 阶码 $r$ 基数（基值）

计算机中 $r$ 取2、4、8、16等

当 $r = 2$ $N = 11.0101$ 二进制表示

$$
= 0. 1 1 0 1 0 1 \times 2 \boxed {0}
$$

$$
= 1. 1 0 1 0 1 \times 2 ^ {1}
$$

$$
= 1 1 0 1. 0 1 \times 2 ^ {- 1 0}
$$

$$
= 0. 0 0 1 1 0 1 0 1 \times 2 ^ {1 0 0}
$$

计算机中 $S$ 小数、可正可负

$j$ 整数、可正可负

## 1. 浮点数的表示形式

![](images/p06_91216b42a318b6e9022ac0a2126e5c667b04ebda181266be6ecb4ee81a383e7e.jpg)

$S_{\mathrm{f}}$ 代表浮点数的符号

$n$ 其位数反映浮点数的精度

m 其位数反映浮点数的表示范围

$j_{\mathrm{f}}$ 和 $m$ 共同表示小数点的实际位置

## 2.浮点数的表示范围

上溢 阶码 $>$ 最大阶码

下溢 阶码 < 最小阶码 按 机器零 处理

![](images/p06_106f196cd9c7dd71909e6ad75490f6ffe526509f21b8166f3276b60d9f47988d.jpg)

设 $m = 4$

【例】设机器数字长为24位，欲表示 $\pm 3$ 万的十进制数，试问在保证数的最大精度的前提下，除阶符、数符各取1位外，阶码、尾数各取几位？

解：∵ $2^{14}=16384$ $2^{15}=32768$

∴ 15 位二进制数可反映 ±3 万之间的十进制数

![](images/p06_2bc21cd1f7e7580f367acd82fe4345ac166c0fac71cc554ca5d8257d5a4a4c6c.jpg)

$$
m = 4, 5, 6; \dots
$$

满足 最大精度 可取 $m = 4, n = 18$

3. 浮点数的规格化形式

r=2 尾数最高位为 1-规格化数

$r = 4$ 尾数最高2位不全为0

$r = 8$ 尾数最高3位不全为0

<table><tr><td colspan="2">4.浮点数的规格化</td><td>基数不同,浮点数的规格化形式不同</td></tr><tr><td rowspan="2">r=2</td><td>左规</td><td>尾数左移1位,阶码减1</td></tr><tr><td>右规</td><td>尾数右移1位,阶码加1</td></tr><tr><td rowspan="2">r=4</td><td>左规</td><td>尾数左移2位,阶码减1</td></tr><tr><td>右规</td><td>尾数右移2位,阶码加1</td></tr><tr><td rowspan="2">r=8</td><td>左规</td><td>尾数左移3位,阶码减1</td></tr><tr><td>右规</td><td>尾数右移3位,阶码加1</td></tr></table>

基数 $r$ 越大，可表示的浮点数的范围越大 基数 $r$ 越大，浮点数的精度降低

设 $m = 4$ ， $n = 10$ ， $r = 2$

尾数规格化后的浮点数表示范围

最大正数 $2^{+1111} \times 0. \underbrace{111111111111}_{10\text{个}1} = 2^{15} \times (1 - 2^{-10})$

最小正数 $2^{-1111} \times 0.1\underbrace{10000000000}_{9\text{个}0} = 2^{-15} \times 2^{-1} = 2^{-16}$

最大负数 $2^{-1111} \times (-0.1\underbrace{10000000000}_{9\text{个}0}) = -2^{-15} \times 2^{-1} = -2^{-16}$

最小负数 $2^{+1111} \times (-0\underbrace{11111111111}_{10\text{个} 1}) = -2^{15} \times (1 - 2^{-10})$

【例】将 $+\frac{19}{128}$ 写成二进制定点数、浮点数及在定点机和浮点机中的机器数形式。

其中数值部分均取10位，数符取1位，浮点数阶码取5位（含1位阶符）。

解：设 $x = +\frac{19}{128}$

二进制形式 $x = 0.0010011$

定点表示 $x = 0.0010011000$

浮点规格化形式 $x = 0.1001100000 \times 2^{-10}$

定点机中 $[x]_{\text{原}} = [x]_{\text{补}} = [x]_{\text{反}} = 0.0010011000$

浮点机中 $[x]_{\text{原}} = 1,0010; 0.1001100000$

$$
[ x ] _ {\text {补}} = 1, 1 1 1 0; \quad 0. 1 0 0 1 1 0 0 0 0 0
$$

$$
[ x ] _ {\text {反}} = 1, 1 1 0 1; \quad 0. 1 0 0 1 1 0 0 0 0 0
$$

【例】将 -58 表示成二进制定点数和浮点数，并写出它在定点机和浮点机中的三种机器数及阶码为移码、尾数为补码的形式（其他要求同上例）。

解：设 $x = -58$

二进制形式 $x = -111010$

定点表示 $x = -0000111010$

浮点规格化形式 $x = - (0.1110100000) \times 2^{110}$

定点机中

浮点机中

$$
[ x ] _ {\text {原}} = 1, 0 0 0 0 1 1 1 0 1 0 \qquad [ x ] _ {\text {原}} = 0, 0 1 1 0;   1.   1 1 1 0 1 0 0 0 0 0
$$

$$
[ x ] _ {\text {补}} = 1, 1 1 1 1 0 0 0 1 1 0 \qquad [ x ] _ {\text {补}} = 0, 0 1 1 0;   1.   0 0 0 1 1 0 0 0 0 0
$$

$$
[ x ] _ {\text {反}} = 1, 1 1 1 1 0 0 0 1 0 1
$$

$$
[ x ] _ {\text {反}} = 0, 0 1 1 0; 1. 0 0 0 1 0 1 1 1 1 1
$$

$$
[ x ] _ {\text {阶移、尾补}} = 1, 0 1 1 0; 1. 0 0 0 1 1 0 0 0 0 0
$$

【例】写出对应下图所示的浮点数的补码形式。

设 n=10, m=4，阶符、数符各取 1 位。

![](images/p06_5cc54b758b8248e8329d9930926246e7cb97504ad2dea5cb1dea28c83927d9d2.jpg)

新东方在线

解： 真值 补码

最大正数 $2^{15} \times (1 - 2^{-10})$ 0,1111; 0.1111111111

最小正数 $2^{-15} \times 2^{-10}$ 1,0001; 0.0000000001

最大负数 $-2^{-15} \times 2^{-10}$ 1,0001; 1.1111111111

最小负数 $-2^{15}\times(1-2^{-10})$ 0,1111; 1.0000000001

## 机器零

\- 当浮点数 尾数为0时，不论其阶码为何值按机器零处理

\- 当浮点数 阶码等于或小于它所表示的最小数时，不论尾数为何值，按机器零处理如 $m = 4$ $n = 10$

当阶码用移码，尾数用补码表示时，机器零为

×, × × × ×; 0.0 0 … 0

(阶码=-16) 1, 0 0 0 0 ; ×.×× … ×

当阶码和尾数都用补码表示时，机器零为
0,0000; 0.00 … 0
有利于机器中“判0”电路的实现

## 定点数和浮点数的对比：

1、当浮点机和定点机中数的位数相同时，浮点数的表示范围比定点数的大得多。

2、当浮点数为规格化数时，其相对精度远比定点数高。

3、浮点数运算要分阶码部分和尾数部分，而且运算结果都要求规格化，故浮点运算步骤比定点运算步骤多运算速度比定点运算的低运算线路比定点运算的复杂。

4、在溢出的判断方法上，浮点数是对规格化数的阶码进行判断，而定点数是对数值本身进行判断。

IEEE 754 标准

<table><tr><td>S</td><td>阶码(含阶符)</td><td>尾数</td></tr><tr><td>数符</td><td colspan="2">小数点位置</td></tr></table>

尾数为规格化表示一原码 1.ffff...ffff

非 “0” 的有效位最高位为 “1” （隐含）

<table><tr><td></td><td>符号位 S</td><td>阶码</td><td>尾数</td><td>总位数</td></tr><tr><td>短实数</td><td>1</td><td>8</td><td>23</td><td>32</td></tr><tr><td>长实数</td><td>1</td><td>11</td><td>52</td><td>64</td></tr><tr><td>临时实数</td><td>1</td><td>15</td><td>64</td><td>80</td></tr></table>

阶码一移码表示

32 位浮点数的移码（8 位）计算方法是：

E=e+127

即 $\mathbf{e} = \mathbf{E} - 127$

机器 0 阶码全 0 尾数为 0/非 0 非规格化

无穷大 阶码全 1 尾数为 0/非 0NaN

规格化数的阶码范围：[1，254]

一个非规格化的32位浮点数 $\mathbf{x}$ 的真值表示为：

$$
\mathrm{x} = (- 1) ^ {\mathrm{S}} \times (0. \mathrm{M}) \times 2 ^ {- 1 2 6}
$$

一个规格化的 32 位浮点数 x 的真值表示为:

$$
\mathrm{x} = (- 1) ^ {\mathrm{S}} \times (1. \mathrm{M}) \times 2 ^ {\mathrm{E-127}}
$$

e=E-127

64 位的浮点数中符号位 1 位，阶码域 11 位，尾数域 52 位，指数移码偏移值是 1023。

因此规格化的64位浮点数 $\mathbf{x}$ 的真值为：

$$
\mathrm{x} = (- 1) ^ {\mathrm{S}} \times (1. \mathrm{M}) \times 2 ^ {\mathrm{E-1023}}
$$

【例】将数 $(20.59375)_{10}$ 转换成754标准的32位浮点数的二进制存储格式。 $(20.59375)_{10}=10100.10011$ $10100.10011=1.010010011\times2^{4}$ S=0, E=4+127=131, M=010010011
32位浮点数的二进制存储格式为:
0100 0001 1010 0100 1100 0000 0000 0000
(4 1 A 4 C 0 0 0) $_{16}$

【例】若浮点数 x 的 754 标准存储格式为 $(41360000)_{16}$ ，求其浮点数的十进制数值。

0 100 0001 0 011 0110 0000 0000 0000 0000

1位 8位

IEEE754的32位浮点数表示的除0外绝对值最小的数：

s 00000001 0000 0000 0000 0000 0000 000

IEEE754 的 32 位浮点数表示的除 $\infty$ 外绝对值最大数:

s 11111110 1111 1111 1111 1111 1111 111

---

<!-- 分块 07: p322-404 -->

【例】float类型(即IEEE754单精度浮点数格式)能表示的最大正整数是A: $2^{126} - 2^{103}$ B: $2^{127} - 2^{104}$ C: $2^{127} - 2^{103}$ D: $2^{128} - 2^{104}$

## 参考答案：D

C 语言中有 float 和 double 类型，分别对应 IEEE 754 单精度浮点数格式和双精度浮点数格式

从 int 转换为 float 时，不会发生溢出，但可能有数据被舍入

从 int 或 float 转换为 double 时，因为 double 的有效位数更多，故能保留精确值

从 double 转换为 float 和 int 时，可能发生溢出，此外，由于有效位数变少，故可能被舍入

从 float 或 double 转换为 int 时，因为 int 没有小数部分，所以数据可能会向 0 方向被截断

## 4.4.2 浮点数加减运算

1）对阶，使两数的小数点位置对齐。

2）尾数求和，将对阶后的两尾数按定点加减运算规则求和（差）。

3）规格化，为增加有效数字的位数，提高运算精度，必须将求和（差）后的尾数规格化。

4）舍入，为提高精度，要考虑尾数右移时丢失的数值位。

5）溢出判断，即判断结果是否溢出。

$$
x = S _ {x} \cdot 2 ^ {j x}
$$

$$
y = S _ {y} \cdot 2 ^ {j y}
$$

1. 对阶

(1) 求阶差

新东方在线

$$
\Delta j = j _ {x} - j _ {y} = \left\{\begin{array}{l l}= 0&j _ {x} = j _ {y} \quad \text {已对齐}\\> 0&j _ {x} > j _ {y} \left\{\begin{array}{l l}x \text {向} y \text {看齐}&S _ {x} \leftarrow 1, j _ {x} - 1\\y \text {向} x \text {看齐}&S _ {y} \rightarrow 1, j _ {y} + 1\end{array}\right.\\<   0&j _ {x} <   j _ {y} \left\{\begin{array}{l l}x \text {向} y \text {看齐}&S _ {x} \rightarrow 1, j _ {x} + 1\\y \text {向} x \text {看齐}&S _ {y} \leftarrow 1, j _ {y} - 1\end{array}\right.\end{array}\right.
$$

(2) 对阶原则

小阶向大阶看齐

$$
x = 0. 1 1 0 1 \times 2 ^ {0 1} \quad y = (- 0. 1 0 1 0) \times 2 ^ {1 1}
$$

求 $x + y$

解： $[x]_{\text{补}} = 00,01;00.1101$ $[y]_{\text{补}} = 00,11;11.0110$

1. 对阶

① 求阶差

$$
\begin{array}{r l} {[ \Delta j ] _ {\text {补}} = [ j _ {x} ] _ {\text {补}} - [ j _ {y} ] _ {\text {补}}} & {= 0 0, 0 1} \\ & {+ 1 1, 0 1} \\ & {1 1, 1 0} \end{array}
$$

阶差为负（-2）∴ $S_{x} \rightarrow 2$ $j_{x} + 2$

② 对阶 $[x]_{\text{补}} = 00, 11; 00.0011$

2. 尾数求和

$$
\begin{array}{r l} {[ S _ {x} ] _ {\text {补}} ^ {\prime}} & {= 0 0. 0 0 1 1 \text {对阶后的} [ S _ {x} ] _ {\text {补}}} \\ {+ [ S _ {y} ] _ {\text {补}}} & {= 1 1. 0 1 1 0} \\ & {\hline 1 1. 1 0 0 1} \end{array}
$$

$$
\therefore [ x + y ] _ {\text {补}} = 0 0, 1 1; 1 1. 1 0 0 1
$$

3. 规格化

(1) 规格化数的定义

$$
r = 2
$$

$$
\frac {1}{2} \leqslant | S | <   1
$$

(2) 规格化数的判断

$$
S > 0
$$

规格化形式

$$
s <   0
$$

规格化形式

真值

$$
0. 1 \times \times \dots \times
$$

$$
\mathrm{真值}
$$

$$
- 0. 1 \times \times \dots \times
$$

原码

$$
0. 1 \times \times \dots \times
$$

原码

$$
1. 1 \times \times \dots \times
$$

补码

$$
0. 1 \times \times \dots \times
$$

补码

$$
1. 0 \times \times \dots \times
$$

反码

$$
0. 1 \times \times \dots \times
$$

反码

$$
1. 0 \times \times \dots \times
$$

原码 不论正数、负数，第一数位为1

补码 符号位和第一数位不同

特例情况：

$$
S = - \frac {1}{2} = - 0. 1 0 0 \dots 0
$$

$$
[ S ] _ {\text {原}} = 1. 1   0   0 \dots 0
$$

$$
[ S ] _ {\text {补}} = 1. 1   0   0   \dots   0
$$

∴ $\left[-\frac{1}{2}\right]_{补}$ 不是规格化的数

$$
S = - 1
$$

$$
[ S ] _ {\text {补}} = 1. 0 0 0 \dots 0
$$

$[-1]_{\text{补}}$ 是规格化的数

(3) 左规

尾数左移一位，阶码减1，直到数符和第一数位不同为止

上例 $[x + y]_{\text{补}} = 00, 11; 11.1001$

新东方在线

左规后 $[x + y]_{\text{补}} = 00, 10; 11.0010$

$$
\therefore x + y = (- 0. 1 1 1 0) \times 2 ^ {1 0}
$$

## (4) 右规

当尾数溢出（>1）时，需右规

即尾数出现 01. ×× … ×或 10. ××… ×时

尾数右移一位，阶码加1

$$
x = 0. 1 1 0 1 \times 2 ^ {1 0} \quad y = 0. 1 0 1 1 \times 2 ^ {0 1}
$$

求 $x + y$ （除阶符、数符外，阶码取3位，尾数取6位）

解： $[x]_{\text{补}} = 00,010;00.110100$

$$
[ y ] _ {\text {补}} = 0 0, 0 0 1; 0 0. 1 0 1 1 0 0
$$

① 对阶

$$
\begin{array}{r l} {[ \Delta j ] _ {\text {补}} = [ j _ {x} ] _ {\text {补}} - [ j _ {y} ] _ {\text {补}} = 0 0, 0 1 0} \\ & {\qquad \qquad \qquad + 1 1, 1 1 1} \\ & {\qquad \qquad \qquad \frac {1 0 0 , 0 0 1}{}} \end{array}
$$

阶差为 $+1$ $\therefore S_y \to 1, j_y + 1$

$$
\therefore [ y ] _ {\text {补} ^ {\prime}} = 0 0, 0 1 0; 0 0. 0 1 0 1 1 0
$$

② 尾数求和

$$
\begin{array}{r l} {[ S _ {x} ] _ {\text {补}}} & = 0 0. 1 1 0 1 0 0 \\ {+ [ S _ {y} ] _ {\text {补}}} & = 0 0. 0 1 0 1 1 0 \text {对阶后的} [ S _ {y} ] _ {\text {补}} \\ \hline & 0 1. 0 0 1 0 1 0 \text {尾数溢出需右规} \end{array}
$$

③ 右规

$$
[ x + y ] _ {\text {补}} = 0 0, 0 1 0; 0 1. 0 0 1 0 1 0
$$

右规后

$$
[ x + y ] _ {\text {补}} = 0 0, 0 1 1; 0 0. 1 0 0 1 0 1
$$

$$
\therefore x + y = 0. 1 0 0 1 0 1 \times 2 ^ {1 1}
$$

4.舍入

在对阶和右规过程中，可能出现尾数末位丢失引起误差，需考虑舍入

(1)0 舍 1 入法

(2) 恒置 “1” 法

$$
x = \left(- \frac {5}{8}\right) \times 2 ^ {- 5} \quad y = \left(\frac {7}{8}\right) \times 2 ^ {- 4}
$$

解： $x = (-0.101000)\times 2^{-101}$ $y = (0.111000)\times 2^{-100}$

$$
[ x ] _ {\text {补}} = 1 1, 0 1 1; 1 1. 0 1 1 0 0 0
$$

$$
[ y ] _ {\text {补}} = 1 1, 1 0 0; 0 0. 1 1 1 0 0 0
$$

① 对阶

$$
\begin{array}{r l} {[ \Delta j ] _ {\text {补}} = [ j _ {x} ] _ {\text {补}} - [ j _ {y} ] _ {\text {补}} =} & {1 1, 0 1 1} \\ & {+ 0 0, 1 0 0} \\ & {\hline 1 1, 1 1 1} \end{array}
$$

阶差为 -1 $\therefore S_{x}\rightarrow1,\quad j_{x}+1$

$$
\therefore [ x ] _ {\text {补} ^ {\prime}} = 1 1, 1 0 0; 1 1. 1 0 1 1 0 0
$$

② 尾数求和

$$
\begin{array}{r l} & {[ S _ {x} ] _ {\text {补}} = 1 1. 1 0 1 1 0 0} \\ & {+ [ - S _ {y} ] _ {\text {补}} = 1 1. 0 0 1 0 0 0} \\ & {\hline \boxed {1 1 0. 1 1 0 1 0 0}} \end{array}
$$

③ 右规

$$
[ x - y ] _ {\text {补}} = 1 1, 1 0 0; 1 0. 1 1 0 1 0 0
$$

右规后

$$
[ x - y ] _ {\text {补}} = 1 1, 1 0 1; 1 1. 0 1 1 0 1 0
$$

$$
\therefore x - y = (- 0. 1 0 0 1 1 0) \times 2 ^ {- 1 1}
$$

$$
= (- \frac {1 9}{3 2}) \times 2 ^ {- 3}
$$

## 5. 溢出判断

设机器数为补码，尾数为规格化形式，并假设阶符取2位，阶码的数值部分取7位，数符取2位，尾数取 $n$ 位，则该补码在数轴上的表示为

![](images/p07_545650090b2db868067ce780c5cfdb72798ef8892cb5dce75ff17ba543a3589d.jpg)

## 运算结果：

1、阶码上溢：一个正指数超过了最大允许值 $= \rangle +\infty / - \infty /$ 溢出

2、阶码下溢：一个负指数超过了最小允许值 $= \rangle +0 / - 0$

3、尾数溢出：最高有效位有进位 = 右规 结果不一定溢出

4、非规格化尾数：数值部分高位为 $0 = \rangle$ 左规右规或对阶时，右段有效位丢失 $= \rangle$ 尾数舍入

【例】在规格化浮点数表示中，保持其他方面不变，将阶码部分的移码表示改为补码表示，将会使数的表示范围（）
A. 增大    B. 减少    C. 不变    D. 以上都不对

参考答案：C。

## 本章总结

1、原、补、反、移

2、补码加减

3、浮点加减

4、注意乘除（booth/加减交替）

5、理解基本电路原理

## 三、存储器层次结构

（一）存储器的分类

（二）存储器的层次化结构

（三）半导体随机存取存储器

1. SRAM 存储器

2. DRAM 存储器

3. Flash 存储器

（四）主存储器

1.DRAM 芯片和内存条

2.多模块存储器

3.主存和CPU之间的连接

（五）外存储器

1.磁盘存储器 2.固态硬盘（SSD）

## （六）高速缓冲存储器（Cache）

1. Cache 的基本工作原理

2. Cache 和主存之间的映射方式

3. Cache 中主存块的替换算法

4. Cache 写策略

（七）虚拟存储器

1. 虚拟存储器的基本概念

2. 页式虚拟存储器

基本原理，页表，地址转换，TLB（快表）。

3. 段式虚拟存储器

4. 段页式虚拟存储器

## 3.1 存储器分类

1. 按存储介质分类

(1) 半导体存储器 TTL 双极型、MOS 易失

(2) 磁表面存储器 磁头、载磁体

(3) 磁芯存储器

硬磁材料、环状元件

(4) 光盘存储器

激光、磁光材料

2. 按存取方式分类

(1) 存取时间与物理地址无关（随机访问）

随机存储器 在程序的执行过程中 可读可写

只读存储器 在程序的执行过程中 只读

(2) 存取时间与物理地址有关（串行访问）

顺序存取存储器 磁带

直接存取存储器 磁盘

3. 按在计算机中的作用分类

![](images/p07_0f58574bb5821a17e9e8fc8a143fc35bc028cffbb0373ee29c34fb437608951f.jpg)

## 3.2 层次化存储器的基本结构

1. 存储器三个主要特性的关系

![](images/p07_f5619af1e3187c196a8ead92917bab4faa9fc2e3fb7a88919912376ac93f91c9.jpg)

2. 缓存—主存层次和主存—辅存层次

![](images/p07_a39864d413f447aecd8f194a3a624749291301d072abfdd70c097a9bbc691d73.jpg)

3. 主存的基本组成

![](images/p07_f731462ec287cc291706bc205eb1019a15d28255cb57eb1e561bc28d33c9f516.jpg)

## 4. 主存和 CPU 的联系

![](images/p07_3c5d3118b3011358079127b8e473cf8577403d439b95defa16b864add83b2716.jpg)

5. 主存的技术指标

(1) 存储容量 主存 存放二进制代码的总位数

(2) 存储速度

存取时间 存储器的 访问时间读出时间 写入时间

存取周期 连续两次独立的存储器操作（读或写）所需的最小间隔时间读周期 写周期

(3) 存储器的带宽 位/秒

6. 半导体存储芯片的基本结构片选线 $\overline{\mathrm{CS}}$ $\overline{\mathrm{CE}}$ 读/写控制线 $\overline{\mathrm{WE}}$ （低电平写 高电平读） $\overline{\mathrm{OE}}$ （允许读） $\overline{\mathrm{WE}}$ （允许写）

![](images/p07_440a822c21abcc25b7e375b9780f9159dadf4073ecc15c72f47aecb4a41ee783.jpg)

<table><tr><td>地址线(单向)</td><td>数据线(双向)</td><td>芯片容量</td></tr><tr><td>10</td><td>4</td><td> $1\mathrm{K} \times 4$ 位</td></tr><tr><td>14</td><td>1</td><td> $16\mathrm{K} \times 1$ 位</td></tr><tr><td>13</td><td>8</td><td> $8\mathrm{K} \times 8$ 位</td></tr></table>

7. 半导体存储芯片的译码驱动方式

(1) 线选法 16\*1 字节

![](images/p07_f91cf70913587b88432ffa7ec5e0cc68733f9585d57a9c739e3b8cfd75ef9bf6.jpg)

(2) 重合法 1k\*1bit 线选法 1024 根

![](images/p07_47499c46641239f3a3a98e0fb3bbd92c7d8911f9795719af8b626363b784616a.jpg)

## 3.3 半导体随机存取存储器

根据信息存储的机理不同可以分为两类：

静态读写存储器(SRAM): 由双稳态管做存储元件, 不掉电的前提下, 信息不会丢失, 存取速度快, 但不宜构造大容量存储器。

动态读写存储器(DRAM): 由电容做存储元件, 即使不掉电也需要通过刷新保持所存储的信息, 存取速度较慢, 易构造较大容量存储器。

## 3.3.1. 静态 RAM (SRAM)

(1) 静态 RAM 基本电路

![](images/p07_89eec260416aaee464e2a06365a8951e1d6f49c4afa22d14d375a72551e97cb2.jpg)

(2) 静态 RAM 芯片举例

① Intel 2114 外特性

![](images/p07_73efe8f4c79f8939c4c4cdb86a04694e9cb93385ac6851c979b8ba5b505cbf96.jpg)

(3) 静态 RAM 读时序

![](images/p07_ee9d39e867f56a293d40a883c45277187cfdcc3390b21e533b30263809962b51.jpg)

(4) 静态 RAM (2114) 写时序 写周期 twc

![](images/p07_6ae15ac80ab0edde021d9d5f7d5a2b7139c6f1f5bc330abb39d6055784d20398.jpg)

## 3.3.2 动态 RAM (DRAM)

(1) 动态 RAM 基本单元电路

![](images/p07_6cfec03c70a6d76e8e4119cfa5a74102928d083a1a31828613c35a65a244083a.jpg)  
读出与原存信息相反 读出时数据线有电流为“1”

写入与输入信息相同 写入时 $C_{s}$ 充电为 “1” 放电为 “0”

单管动态 RAM 4116 (16K × 1 位) 外特性

地址线行列 复用-7根

![](images/p07_3de08ee1b1480eba1eab6be3aacf48a541ad7dbd8a44f7adfb97b7e4cd79d7ea.jpg)

## 动态RAM时序

## 行、列地址分开传送

<table><tr><td colspan="3">读时序</td><td colspan="3">写时序</td></tr><tr><td>行地址</td><td>RAS</td><td>有效</td><td>行地址</td><td>RAS</td><td>有效</td></tr><tr><td>写允许</td><td> $\overline{WE}$ </td><td>有效(高)</td><td>写允许</td><td> $\overline{WE}$ </td><td>有效(低)</td></tr><tr><td>列地址</td><td>CAS</td><td>有效</td><td>数据</td><td> $D_{IN}$ </td><td>有效</td></tr><tr><td>数据</td><td> $D_{OUT}$ </td><td>有效</td><td>列地址</td><td>CAS</td><td>有效</td></tr></table>

(2) 动态 RAM 刷新 刷新与行地址有关 $2ms=4000*0.5$

① 集中刷新（存取周期为 $0.5\mu \mathrm{s}$ ）以 $128\times 128$ 矩阵为例

![](images/p07_00959357147a64f5827442c70440b806336124864a1ad19004fcdeef36075363.jpg)

![](images/p07_2cc4505efe2e9096b228506dd08af5555e83048ac980b66a8f418b367dd8f26c.jpg)

“死区”为 $0.5\mu \mathrm{s}\times 128 = 64\mu \mathrm{s}$

“死时间率”为 $128/4\ 000 \times 100\% = 3.2\%$

② 分散刷新（存取周期为 $1 \mu s$ ）

以 $128 \times 128$ 矩阵为例

![](images/p07_2bfa285a0330d31519fc0b488f95a4c0e164fc4961e4e4a5fb7f96e1fad41b80.jpg)

$t_{C}=t_{M}+t_{R}$ 无 “死区”
↓ ↓
读写 刷新 (存取周期为 $0.5 \mu s + 0.5 \mu s$ )

③ 分散刷新与集中刷新相结合（异步刷新）
对于 $128 \times 128$ 的存储芯片（存取周期为 $0.5 \mu s$ ）
若每隔 $15.6 \mu s$ 刷新一行 (2ms/128 = 15.6)

<table><tr><td>W/R</td><td>W/R</td><td>W/R</td><td>W/R</td><td>...</td><td>REF</td><td>W/R</td><td>W/R</td><td>W/R</td><td>W/R</td><td>...</td><td>REF</td></tr><tr><td> $t_C$ </td><td>0.5 μs</td><td colspan="3"></td><td>0.5 μs</td><td> $t_C$ </td><td colspan="4"></td><td>0.5 μs</td></tr><tr><td colspan="5">15.6 μs</td><td colspan="7">15.6 μs</td></tr></table>

每行每隔 2 ms 刷新一次 “死区” 为 0.5 μs

将刷新安排在指令译码阶段，不会出现“死区”

【例】动态 RAM 的刷新单位是（）。  
A. 存储单元 B. 行 C. 列 D. 存储位

参考答案：B

## 动态 RAM 和静态 RAM 的比较

<table><tr><td>主存</td><td>DRAM</td><td>SRAM</td><td>缓存</td></tr><tr><td>存储原理</td><td>电容</td><td>触发器</td><td></td></tr><tr><td>集成度</td><td>高</td><td>低</td><td></td></tr><tr><td>芯片引脚</td><td>少</td><td>多</td><td></td></tr><tr><td>功耗</td><td>小</td><td>大</td><td></td></tr><tr><td>价格</td><td>低</td><td>高</td><td></td></tr><tr><td>速度</td><td>慢</td><td>快</td><td></td></tr><tr><td>刷新</td><td>有</td><td>无</td><td></td></tr></table>

Flash Memory (闪速型存储器)

EPROM 价格便宜 集成度高

比EEPROM快 具备RAM功能【例】下述说法正确的是（）。  
A. Flash是可改写的，因而也是随机存储器的一种  
B. Flash是可改写的，但它不能作为随机存储器用  
C. Flash只能改写一次，故不能作为随机存储器用  
D. Flash是可重复改写的只读存储器

参考答案：B

## 3.4 主存储器

## 3.4.1 DRAM 芯片和内存条

内存条是由一个或多个芯片（DRAM）构成

受集成度和功耗等因素的限制，单个芯片的容量不可能很大，所以往往通过存储器芯片的扩展技术，将多个芯片做在一个主存模块(即内存条)上，然后由多个主存模块以及主板或扩充板上的 RAM 芯片和 ROM 芯片组成一台计算机所需的主存空间，再通过系统总线和 CPU 相连。

![](images/p07_f4784c149238be9e9d9e6591e3d7c535981684317ddebbc00bc10709489a8121.jpg)

现在的计算机中可以有多条存储器总线同时进行数据传输，支持两条总线同时进行传输的内存条插槽为双通道内存插槽，还有三通道、四通道内存插槽，其总线的传输带宽可以分别提存储器分层体系结构高到单通道的两倍、三倍和四倍。

![](images/p07_7de92cc4366bbf8c6752637a6da86570b76b2584651119f08b5b82ea4c9a3e26.jpg)

## 3.4.2 多模块存储器 --提高访存速度的措施

采用高速器件 调整主存结构

采用层次结构 Cache - 主存

1. 单体多字系统 增加存储器的带宽

![](images/p07_a65ae696c4f7b3df17175f67c9bd4a82307ffd722f30b6fc6cd8bb0d68a2efa9.jpg)

## 2. 多体并行系统

多体并行系统就是采用多体模块组成的存储器。

每个模块有相同的容量和存取速度，各模块各自都有独立的地址寄存器(MAR)、数据寄存器(MDR)、地址译码、驱动电路和读/写电路，它们能并行工作，又能交叉工作。

新东方在线

(1) 高位交叉 顺序编址

![](images/p07_1444d1b92442ebb0db9a788ee9435c2a808906badd6a0a3be8943a848d016208.jpg)

各个体并行工作

![](images/p07_96d4f45cd2689b448483088c1455e56eabf4a3efeae74374b542709df1da7034.jpg)

(2) 低位交叉

各个体轮流编址

新东方在线

![](images/p07_9f1c87c75b9017e6c956d4387fa3b4aef8ff820fc0f033230fb478b6e75a5a06.jpg)

低位交叉的特点

在不改变存取周期的前提下，增加存储器的带宽

![](images/p07_aebfa746a04c91253cc48527f66dd37fbc87b9dab00895f4deb7f0afcc3aa2f4.jpg)

设四体低位交叉存储器，存取周期为 T，总线传输周期为 $\tau$ ，为实现流水线方式存取，应满足 $T = 4\tau$ 。

![](images/p07_1247571549f96cbd31788a69bd9994de01e488b433c4ee0fdf1cd2a74e99aaa4.jpg)

连续读取4个字所需的时间为 $T + (4 - 1)\tau$

【例】四体存储结构，字长32位，存取周期200ns，总线带宽32位，总线传输周期50ns，求顺序和交叉存储下的带宽。

连续读取四个字的信息量 $32*4=128$

顺序

200ns\*4 128/800ns

交叉
200ns+50\*(4-1) 128/350ns

3.高性能存储芯片

(1) SDRAM (同步 DRAM)

在系统时钟的控制下进行读出和写入

CPU 无须等待

(2) RDRAM

由 Rambus 开发，主要解决存储器带宽问题

(3) 带 Cache 的 DRAM

在DRAM的芯片内集成了一个由SRAM组成的Cache，有利于猝发式读取

## 3.4.3 主存和 CPU 之间的连接

1. 存储器容量的扩展

(1) 位扩展 （增加存储字长）
用 ? 片 $1K \times 4$ 位 存储芯片组成 $1K \times 8$ 位 的存储器
用 2 片 $1K \times 4$ 位 存储芯片组成 $1K \times 8$ 位 的存储器
用 2 片 $1K \times 4$ 位 存储芯片组成 $1K \times 8$ 位 的存储器
用 2 片 $1K \times 4$ 位置存储芯片组成 $1K \times 8$ 位置存储器
用 2 片 $1K \times 4$ 位置存储芯片组成 $1K \times 8$ 位置存储器
用 2 片 $1K \times 4$ 位置存储芯片组成 $1K \times 8$ 位置存储器
用 2 片 $1K \times 4$ 位存储芯片组成 $1K \times 8$ 位存储器
用 2 片 $1K \times 4$ 位存储芯片组成 $1K \times 8$ 位存储器
用 2 片 $1K \times 4$ 位存储芯片组成 $1K \times 8$ 位存储器
用 2 片 $1K \times 4$ 位置存储芯片组成

![](images/p07_f84fd72e5c67cd0c500d38f84a7ec6e8ee2724521c0d46075a85ad418bbb489c.jpg)

(2) 字扩展（增加存储字的数量） 11 根地址线

用 2 片 1K × 8 位 存储芯片组成 2K × 8 位 的存储器

![](images/p07_8403a14b146d250e3b98b4d77c124b135bbd6bf58c0005598a9efe2a2036ea02.jpg)

## (3) 字、位扩展

用 8 片 1K × 4 位 存储芯片组成 4K × 8 位 的存储器

![](images/p07_8cf7af2da9519244d8c12d52594a7e5e1ae53203ff1c640cc08577dbabd54512.jpg)

2. 存储器与 CPU 的连接
(1) 地址线的连接
(2) 数据线的连接
(3) 读/写命令线的连接
(4) 片选线的连接
(5) 合理选择存储芯片
(6) 其他 时序、负载

【例】某计算机主存容量为 64KB，其中 ROM 区为 4KB，其余为 RAM 区，按字节编址。现要用 2K×8 位的 ROM 芯片和 4K×4 位的 RAM 芯片来设计该存储器，则需要上述规格的 ROM 芯片数和 RAM 芯片数分别是（）。A. 1、15 B. 2、15 C. 1、30 D. 2、30

参考答案：D

【例】地址总线 A0（高位）～A15（低位），用 $4K \times 4$ 的存储芯片组成 16KB 存储器，则产生片选信号的译码器的输入地址线应该是（）。  
A. A2 A3 B. A0A1 C. A12A13 D. A14A15

参考答案：A

## 3.5 外部存储器

## 3.5.1 磁盘存储器

磁盘存储器：以磁盘为存储介质的存储器

磁盘阵列：多台磁盘存储器组成的大容量外存系统，它实现数据的并行存储、交叉存储，单独存储，改善了 I/O 性能，增加了存储容量

光盘存储器：光盘上的信息以坑点形式分布，有坑点表示为“1”，无坑点表示为“0”，一系列的坑点(存储元)形成信息记录道。

磁盘存储设备

![](images/p07_e51ac8894ba46546d4b6d46623044d0e8f52b98ad236329c82fc7df50d2d5d29.jpg)

![](images/p07_7c0386e1b812be3546669a652d6c3af62e944a1b48d54b91cbe67d13e9182ccd.jpg)  
(b) 结构示意图

![](images/p07_4bb5bdb1f022d2f2d910bb247dc97e3145d7e77887e4c9397b74f1b96c2fee37.jpg)  
(a) 电路板

![](images/p07_7923cf08dd882ce210bc761977f8a91aceb39e3a29dd3f53d85f28d4898c2e40.jpg)  
(b) 磁盘控制器逻辑框图

## 磁盘存储器的组成::

磁盘存储器由磁盘驱动器、磁盘控制器和盘片组成。

磁盘驱动器：

驱动磁盘转动并在盘面上通过磁头进行读/写操作的装置。

磁盘控制器：

磁盘驱动器与主机的接口，负责接收并解释 CPU 发来的命令，向磁盘驱动器发出各种控制信号，并负责检测磁盘驱动器的状态。

![](images/p07_167d643381880c44f5dcc543b459f48cd7f7051ce9853fb9cf3849b22380d41e.jpg)

磁盘上信息的分布 记录面、圆柱面、磁道和扇区

盘片的上下两面都能记录信息，通常把磁盘片表面称为记录面。

记录面上一系列同心圆称为磁道。

同一个同心圆称为柱面。

每个盘片表面通常有几百到几千个磁道，每个磁道又分为若干个扇区。

磁盘上的这种磁道和扇区的排列称为格式。

## 温彻斯特盘的CHS编址

磁头数(Heads):

即记录面数，表示磁盘共有多少个磁头，磁头用于读取盘片上记录面的信息和写入信息，一个记录面对应一个磁头。

柱面数 (Cylinders):

表示磁盘每面盘面上有多少条磁道。

扇区数 (Sectors):

表示每条磁道上有多少个扇区。

数据在磁盘上的记录格式

<table><tr><td></td><td>头空</td><td>序标</td><td>数据(512个字节)</td><td>校验字</td><td>尾空</td><td>头空</td><td>序标</td><td>数据</td></tr><tr><td>磁道</td><td colspan="5">磁盘运动方向</td><td colspan="3">下一个扇区</td></tr></table>

主要技术指标

存储密度：

道密度：沿磁盘半径方向单位长度上的磁道数，单位为道/cm。

位密度：磁道单位长度上能记录的二进制代码位数，单位为位/cm。

面密度：位密度和道密度的乘积，单位为位/平方 cm。

存储容量：

一个磁盘存储器所能存储的字节总数，称为磁盘存储器的存储容量。

## 存取时间：

存取时间是指从发出读写命令后，磁头从某一起始位置移动至新的记录位置，到开始从盘片表面读出或写入信息加上传送数据所需要的时间。

1、寻道时间：磁头定位至磁道上所需的时间；

2、等待时间：磁道上访问的信息到达磁头下的时间。两个时间是随机变化的，使用平均值

3、平均找道时间：是最大找道时间与最小找道时间的平均值。

4、平均等待时间：和磁盘转速有关，它用磁盘旋转一周所需时间的一半来表示。

## 数据传输率：

磁盘存储器在单位时间内向主机传送数据的字节数，叫数据传输率，

传输率与存储设备和主机接口逻辑有关

从存储设备考虑，假设磁盘旋转速度为 r 转/秒，每条磁道容量为 N 个字节，则数据传输率：

## Dr=r·N(字节/秒)

【例】、磁盘组有6片磁盘，每片有两个记录面，最上最下两个面不用。存储区域内径22cm，外径33cm，道密度为40道/cm，内层位密度400位/cm，转速6000转/分。

(1)共有多少柱面?

(2)盘组总存储容量是多少?

(3)数据传输率多少?

(4)如果某文件长度超过一个磁道的容量，应将它记录在同一个存储面上，还是记录在同一个柱面上？

(1)有效存储区域=16.5-11=5.5(cm)

因为道密度=40 道/cm，所以 $40 \times 5.5 = 220$ 道，即 220 个圆柱面。

(2)内层磁道周长为 $2 \pi R = 2 \times 3.14 \times 11 = 69.08 \, (\text{cm})$

每道信息量=400 位/cm×69.08cm=27632 位=3454B

每面信息量=3454B×220=759880B

盘组总容量=759880B×10=7598800B

(3)磁盘数据传输率 $\mathrm{Dr} = \mathrm{rN}$

N 为每条磁道容量，N=3454B

r 为磁盘转速，r=6000 转/60 秒=100 转/秒

$$
\mathrm{Dr} = \mathrm{rN} = 1 0 0 \times 3 4 5 4 \mathrm{B} = 3 4 5 4 0 0 \mathrm{B/s}
$$

(4)如果某文件长度超过一个磁道的容量，应将它记录在同一个柱面上，因为不需要重新找道，数据读/写速度快。

## 3.5.2 固态硬盘（SSD）

一个 SSD 由一个或多个闪存芯片和闪存翻译层组成。

闪存芯片替代传统旋转磁盘面的机械驱动器，闪存翻译层将来自 CPU 的逻辑块读/写请求翻译成对底层物理设备的读/写控制信号，相当于磁盘控制器。

![](images/p07_45a147cdf84cee1a1011f55441b904bd51ffddc86824b44578e5506d77dfe866.jpg)

一个闪存向 B 个块组成，每块由 P 页组成。

数据是以页为单位读/写的。以块为单位擦除，只有在一页所属的块整个被擦除后，才能写这一页。

某个块进行了若干次重复写之后，就会磨损坏，不能再使用。

随机写很慢，有两个原因。

首先，擦除块比较慢，通常比访问页高一个数量级。

其次，若写操作试图修改一个包含已有数据的页时，则这个块内所有含有用数据的页都必须被复制到一个新(擦除过的)块中，然后才能进行对页进行写操作。

## 3.6 高速缓冲存储器 (CACHE)

## 一、概述

## 1. 问题的提出

避免 CPU “空等” 现象

CPU 和主存（DRAM）的速度差异

![](images/p07_1f4ce1b1925c0293dd708d0e3ed24cffdd29703ccedf74d3f18490bd250818f8.jpg)

## 1. 程序访问的局部性原理

1、时间局部性:如果程序中的某条指令一旦执行，则不久以后该指令可能再次执行；如果某数据被访问过，则不久以后该数据可能再次被访问。

典型原因是由于在程序中存在着大量的循环操作。

2、空间局部性:一旦程序访问了某个存储单元，在不久之后，其附近的存储单元也将被访问，即程序在一段时间内所访问的地址，可能集中在一定的范围之内，其典型情况便是程序的顺序执行。

$$
\text { for } (i = 0; i <   n; i + +)
$$

$$
\mathrm{sum} = \mathrm{sum} + \mathrm{a} [ \mathrm{i} ];
$$

2. Cache 的工作原理

(1) 主存和缓存的编址

![](images/p07_3beab4c28f8ce0034747105954993fcb021d68e900a7c3033afaaa355d0d107d.jpg)

![](images/p07_d049debbf4809ffbe8768c1965b8ec701da59077ee6bce2de075ab49a49766bb.jpg)

主存和缓存按块存储 块的大小相同 B 为块长

从功能上看，是主存的缓冲存储器，由高速的SRAM组成。  
Cache的设计依据  
局部性原理

CPU 这次访问过的数据，下次有很大的可能也是访问附近的数据。
CPU 与 Cache 之间的数据传送是以字为单位
主存与 Cache 之间的数据传送是以块为单位
主存称为块，Cache 称为行，实质相同

## 1）、并行工作模式

CPU 读主存时，便把地址同时送给 Cache 和主存，Cache 控制逻辑依据地址判断此字是否在 Cache 中，若在此字立即传送给 CPU，

否则，则用主存读周期把此字从主存读出送到 CPU，与此同时，把含有这个字的整个数据块从主存读出送到 cache 中。

## 新东方在线

## \*2）、串行工作模式

CPU 读主存时，先地址送给 Cache，Cache 控制逻辑依据地址判断此字是否在 Cache 中，若在此字立即传送给 CPU，

否则，再此字从主存读出送到 CPU，与此同时，把含有这个字的整个数据块从主存读出送到 cache 中。

## (2) 命中与未命中

缓存共有 $C$ 块

主存共有 M 块 $M \gg C$

命中 主存块 调入 缓存

主存块与缓存块 建立了对应关系

用 标记记录 与某缓存块建立了对应关系的 主存块号

未命中 主存块 未调入 缓存

主存块与缓存块 未建立 对应关系

## (3) Cache 的命中率

CPU 欲访问的信息在 Cache 中的 比率

命中率与Cache的容量与块长有关

一般每块可取 $4\sim 8$ 个字

块长取一个存取周期内从主存调出的信息长度

CRAY\_1 16体交叉 块长取16个存储字

IBM370/168 4体交叉 块长取 4个存储字

(64 位×4 = 256 位)

## 命中率

（并行访问）假设 Nc 为访问 Cache 的总命中次数，Nm 为访问内存的总次数，则命中率 h 为

$$
\mathrm{h} = \mathrm{Nc} / (\mathrm{Nc} + \mathrm{Nm})
$$

\*（串行访问）假设 N 是访问存储的总次数，Nc 为访问存储时在 Cache 命中的总次数，则命中率 h 为

h=Nc/N

设 Cache 命中率为 h，访问 Cache 的时间为 tc，访问主存的时间为 tm

平均访问时间（并行）=h × tc+(1-h)× tm

\* 平均访问时间（串行）=h+(1-h)× tm

(4) Cache - 主存系统的效率

效率 $e$ 与命中率有关

$$
e = \frac {\text { 访问 Cache 的时间 }}{\text { 平均访问时间 }} \times 100
$$

设 Cache 命中率为 h，访问 Cache 的时间为 $t_{c}$ ，

访问主存的时间为 $t_m$

$$
\text {则} e = \frac {t _ {c}}{h \times t _ {c} + (1 - h) \times t _ {m}} \times 100
$$

【例】假设某计算机的存储系统由 Cache 和主存组成。某程序执行过程中访存 1000 次，其中访问 Cache 缺失（未命中）50 次，则 Cache 的命中率是（）。A. 5% B. 9.5% C. 50% D. 95%

参考答案：D

## 3. Cache 的基本结构

![](images/p07_572d35f287ed3b88c40f412fdc12c306eaacc86bfe5831f6a5607d753d759eb9.jpg)

## 4. Cache 的读写操作

读 Cache 缺失，CPU 在从主存读取存储字的同时，由 Cache 替换部件把该存储字所在的主存块从主存装入到 Cache 中某行

![](images/p07_8a42d8fa38a05b3139bc6b153deefa3bbbcda0cebfcb5a92d0d98ddb9748c5ba.jpg)

写 Cache 和主存的一致性

● 写直达法（Write - through）

写操作时数据既写入 Cache 又写入主存

写操作时间就是访问主存的时间，读操作时不

涉及对主存的写操作，更新策略比较容易实现

● 写回法（Write-back） 脏位（dirty bit）1 位

写操作时只把数据写入 Cache 而不写入主存

当 Cache 数据被替换出去时才写回主存

写操作时间就是访问 Cache 的时间，

读操作 Cache 失效发生数据替换时，

被替换的块需写回主存，增加了 Cache 的复杂性

## - 写操作

写回法 脏位：一致性维护位，修改位

写操作有两种情况

1、写命中（Write Hit）：要写的单元已经在 Cache 中

2、写不命中（Write Miss）：要写的单元不在 Cache 中 Write Allocate（写分配）

1）、将主存块装入 Cache，然后更新相应单元

2）、利用空间局部性，但每次都要从主存读一个块 Not Write Allocate（非写分配）

直接写主存单元，不把主存块装入到 Cache

## 5. Cache 的改进

(1) 增加 Cache 的级数

片载（片内）Cache

片外 Cache

(2) 统一缓存和分立缓存

指令 Cache 数据 Cache

与主存结构有关

与指令执行的控制方式有关 是否流水

Pentium 8K指令Cache 8K数据Cache

PowerPC620 32K 指令 Cache 32K 数据 Cache

## 二、Cache - 主存的地址映射

## 1. 直接映射

![](images/p07_9abe3754fbdd926388383ef528477d403aaa04f666bc4dd874344191df1d8e0a.jpg)

每个缓存块 $i$ 可以和若干个主存块对应

每个主存块 $j$ 只能和一个缓存块对应

映射方法（一对多）如：

i=j mod m

主存第 j 块内容拷贝到 Cache 的 i 行

一般i和m都是 $2^{\wedge}\mathbf{n}$ 级

【例】cache 容量 16 字，主存容量 256 字，则地址 2, 18, 34……242 等都存放在 cache 的地址 2 中，如果第一次内存 2 单元在 cache 中，下次访问 34 单元内容，则不管 cache 其他位置的内容访问情况，都会引起 cache 第 2 块内容的替换

▶ 特点

优点：

比较电路少 m 倍线路，所以硬件实现简单，Cache 地址为主存地址的低几位，不需变换。

缺点：

冲突概率高（抖动）

## 应用场合

适合大容量 Cache

【例】假定主存和 Cache 之间采用直接映射方式，主存块大小为 512 字，Cache 容量（指数据区）为 8K 字，主存空间大小为 1M 字，按字编址。

(1) 主存地址如何划分?

（2）要求用图表示主存块和 Cache 行之间的映射关系，

（3）假定 Cache 当前为空，说明 CPU 对主存单元 0240CH 的访问过程。

![](images/p07_210850ae78bc68aef03f19051db45dc4cb1136aa920ea2ee4ad3f0a9cc804799.jpg)

主存单元0240CH的访问过程

## 2. 全相联映射

![](images/p07_51796d1b8b2d5fd48ea612f9b6eef15d2be2fe01cc5ab1d77f4e391c2c3098d9.jpg)

主存中的任一块可以映射到缓存中的任一块

特点：

优点：冲突概率小，Cache 的利用高。

缺点：比较器难实现，需要一个访问速度很快的相联存储器

应用场合：

适用于小容量的 Cache

【例】假定主存和 cache 之间采用全相联映射，块大小为 512 字。cache 容量（指数据区）为 8K 字，主存地址空间为 1M 字, 按字编址。

（1）主存地址如何划分？

（2）要求用图表示主存块和 cache 行之间的映射关系，

（3）说明CPU对主存单元0240CH的访问过程。

主存单元 0240CH 的访问过程

![](images/p07_4b774a75aabdf7b9f443a7c42122b60cbc13150147e97f2aa982e46067d63783.jpg)

## 3. 组相联映射

![](images/p07_6edd241e995c2aa174a5a7a84dd38741258cabd0f6b99162fe6c0b803c54d82f.jpg)

某一主存块 j 按模 Q 映射到缓存的第 i 组中的任一块

前两者的组合

Cache 分组，组间采用直接映射方式，组内采用全相联的映射方式

Cache 分 U 组，组内容量为 V

映射方法（一对多）

$q = j \mod U$

主存第 $j$ 块内容拷贝到Cache的 $\mathbf{q}$ 组中的某行

分析：比全相联容易实现，冲突低

$\mathbf{v} = 1$ ，则为直接相联映射方式

$\mathbf{u} = 1$ ，则为全相联映射方式

V 的值一般比较小，取 2 的幂，称之为 v 路组相联 cache.

如 2 路组相联，4 路组相联，8 路组相联

## 访问的过程

![](images/p07_989e2460d4edde4ede8f5fb5f2445635c51ecba10498a9b8f9415c443e12e653.jpg)

【例】假定主存和 cache 之间采用 2 路组相联映射，块大小为 512 字。cache 容量（指数据区）为 8K 字，主存地址空间为 1M 字，按字编址。

（1）主存地址如何划分？

（2）要求用图表示主存块和cache行之间的映射关系，

（3）说明CPU对主存单元0240CH的访问过程。主存地址如何划分？

主存单元0240CH的访问过程

## 新东方在线

![](images/p07_83e49e3a84b9d1d0cd961d2ea834e97e474a4fad143abdb707d392644b5277b1.jpg)

## 三、替换算法

1. 先进先出（FIFO）算法

2. 近期最少使用（LRU）算法

3. 最不经常用 LFU 算法

替换算法-先进先出（FIFO）

【例】假定主存中的5块{1,2,3,4,5}同时映射到Cache同一组中，对于同一地址流，考查3行/组、4行/组的情况。

![](images/p07_c1e5b9567dc289f07be50926452f0a343339b49deaab412a4c221b600af359b3.jpg)

由此可见，FIFO 不是一种栈算法，即命中率并不随组的增大而提高。

替换算法-最近最少用(LRU)

总是把最近最少用的那一块淘汰掉。

【例】假定主存中的5块{1,2,3,4,5}同时映射到Cache同一组中，对于同一地址流，考查3行/组、4行/组、5行/组的情况。

![](images/p07_ee9d6e462657c7ef981e0cbb5853bb0c37567769164f4b87066f9a941d12eff4.jpg)

LRU 具体实现时，并不是通过移动块来实现的，而是通过给每个 cache 行设定一个计数器，根据计数值来记录这些主存块的使用情况。

这个计数值称为 LRU 位。

二路组相联 LRU 位 1 位

四路组相联 LRU 位 2 位

八路组相联 LRU 位 3 位

小结

不灵活

成本高

直接

某一 主存块 只能固定 映射到 某一 缓存块

全相联 某一 主存块 能 映射到 任一 缓存块

组相联 某一 主存块 只能 映射到 某一 缓存 组 中的 任一块

【例】假设主存容量为 512KB，cache 容量为 4KB，每个字块为 16 个字，每个字 32 位，按字节编址.

(1) cache 地址有多少位？可容纳多少块？

(2) 主存地址有多少位？可容纳多少块？

（3）在直接映射方式下，主存的第几块映射到 cache 的第 5 块（假设开始字块为第 1 块）？

（4）画出直接映射方式下主存地址字段中各段的位数。

主存容量为 512KB，cache 容量为 4KB，每个字块为 16 个字，每个字 32 位.

(1) cache 地址有多少位？可容纳多少块？

$4\mathrm{KB} = 2^{12}$ 12位

4KB/(16\*4)=64

(2) 主存地址有多少位？可容纳多少块？

512KB=2^19 19位

512KB/(16\*4)=8192

（3）在直接映射方式下，主存的第几块映射到 Cache 的第 5 块（假设开始字块为第 1 块）

Cache共64块

第5块，第 $5 + 64$ 块 第 $5 + 64^{*}\mathrm{i}$ 块

(4) 主存地址字段

<table><tr><td>主存字块标记</td><td>缓存字块地址</td><td>字块内地址</td></tr><tr><td>7位</td><td>6位</td><td>6位</td></tr></table>

【例】假设主存容量为 $512\mathrm{K} \times 16$ 位，cache 容量为 $4096 \times 16$ 位，块长为 4 个 16 位字，访存地址为字地址。

（1）直接映射方式下，设计主存地址格式

（2）全相联映射方式下，设计主存地址格式

（3）二路组相联映射方式下，设计主存地址格式

（4）若主存容量为 $512K \times 32$ 位，块长不变，在四路组相联映射方式下，设计主存地址格式

（1）主存容量为 $512K \times 16$ 位，cache 容量为 $4096 \times 16$ 位，块长为 4 个 16 位字，访存地址为字地址。

直接映射方式 内存地址 19 位

<table><tr><td>主存字块标记</td><td>Cache 字块地址</td><td>字块内地址</td></tr><tr><td>7</td><td>10</td><td>2</td></tr></table>

（2）主存容量为 $512K \times 16$ 位，cache 容量为 $4096 \times 16$ 位，块长为 4 个 16 位字，访存地址为字地址。

<table><tr><td>主存字块标记</td><td>字块内地址</td></tr><tr><td>17</td><td>2</td></tr></table>

（3）主存容量为 $512K \times 16$ 位，cache 容量为 $4096 \times 16$ 位，块长为 4 个 16 位字，访存地址为字地址。

二路组相联映射方式，内存地址 19 位（4）若主存容量为 $512K \times 32$ 位，块长不变，在四路组相联映射方式下内存地址 20 位

<table><tr><td>主存字块标记</td><td>组地址</td><td>字块内地址</td></tr><tr><td>8</td><td>9</td><td>2</td></tr></table>

<table><tr><td>主存字块标记</td><td>组地址</td><td>字块内地址</td></tr><tr><td>10</td><td>8</td><td>2</td></tr></table>

【例】某计算机的主存地址位数为32位，按字节编址。假定数据 Cache 中最多存放128个主存块，采用4路组相联方式，块大小为64 Byte，每块设置了1位有效位。采用一次性写回策略，为此每块设置了1位“脏”位。要求：

（1）分别指出主存地址中标记（Tag）、组号（Index）和块内地址（Offset）3部分的位置和位数。

(2) 计算该数据 Cache 的总位数。

（1）标记字段在前，21位；组号字段居中，5位；块内地址字段在后，6位。

(2) 68480位。

【例】某计算机的主存地址空间大小为 256MB，按字节编址，指令 Cache 和 Cache 分离，均有 8 个 Cache 行，每个 Cache 行大小为 64B，数据 Cache 采用直接映射方式，现有两个功能相同的程序 A 和 B，其伪代码如下表所示：

<table><tr><td>程序 A:int a [256] [256]...int sum_array1 (){ int i, j, sum=0;for (i=0; i&lt;256; i++)for (j=0; j&lt;256; j++)sum+=a[i][j];</td><td>程序 B:int a [256] [256]...int sum_array2 (){ int i, j, sum=0;for (j=0; j&lt;256; j++)for (i=0; i&lt;256; i++)sum+=a[i][j];</td></tr></table>

新东方在线

<table><tr><td>return sum;}</td><td>return sum;}</td></tr></table>

假定 int 类型数据用 32 位补码表示，程序编译时 i,j,sum 均分配在寄存器中，数组 a 按行优先方式存放，其地址为 320（十进制数）

请回答下列问题，要求说明理由或给出计算过程。

（1）若不考虑用于 Cache 一致性维护和替换算法的控制位，则数据 Cache 的总容量为多少？

（2）数组元素 a[0][31] 和 a[1][1] 各自所在的主存块对应的 Cache 行号分别是多少（Cache 行号从 0 开始）？

（3）程序A和B的数据访问命中率各是多少？哪个程序的执行时间更短？

(1) 数据 Cache 的总容量 主存 256M

8个Cache行，每个Cache行大小为64B，数据Cache采用直接映射方式

块内地址 6bit 行号 3 bit 标记 28-9=19

主存地址格式是：标记+行号+块内偏移

Cache 地址格式：Cache 块号+块内偏移

直接映像时 Cache 的结构和容量。

直接映像时 CPU 访问主存时以主存地址的行号按地址访问 Cache，将主存地址的标记与对应 Cache 块的标记比较，相等，再看有效位是 1 则命中。

Cache 由以下几部分构成:

所有 Cache 块的数据信息

每一个 Cache 块的标记

Cache 一致性维护和替换算法的控制位及有效位

不考虑 Cache 一致性维护和替换算法的控制位时 Cache 的容量计算：

Cache 每块的大小为 64B

有效位为每块1位

每块对应的 Tag 标记位数等于主存地址的区号字段位数，为 19 位

Cache 总容量:

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
$8 \times (1 + 19 + 64 \times 8) = 4256 \text{ 位} = 532 \text{ 字节}$
</div>

(2) a[0][31]和 a[1][1]各自所在的主存块对应的 Cache 行号?

int a [256] [256]，数组a按行优先方式存放，其地址为320（十进制数）32位补码高级语言程序中定义的变量在机器中按其类型以机器数的形式存储在存储器中。

数组 a 的元素为 int 型，每个数组元素 32 位，即 4 个字节，并且编译时被分配在主存中，因此首先分析数组 a 在主存的存储情况：数组首地址为 320，按行优先方式存放

a[0][31]的地址 $= 320 + 31 \times 4 = 444$

a[1][1]的地址=320+1×256×4+1×4=1348

根据直接映像的地址格式计算数组元素 a[0][31] 和 a[1][1] 所在的主存块对应的 Cache 行号：

第一步：将地址写成2进制形式110111100和10101000100

第二步：求主存地址中个字段的长度

主存地址总位数：根据题意，主存空间大小为 256MB，按字节编址，则主存地址为 28 位；

块内偏移地址：每个 Cache 行大小为 64B，块内偏移地址为 6 位；

行号：数据 Cache 有 8 个 Cache 行，行号为 3 位

标记：高位为标记，位数等于28-6-3，即19位

第三步：得到数组无素 a[0][31] 和 a[1][1] 所在的主存块对应的 Cache 行号（即主存地址中区内块号部分的值）分别为 6 和 5。

1 1011 1100 和 101 0100 0100

## 新东方在线

![](images/p07_5724b2b9c1d7cfed45295c435ceeaab7c79c27d5548d85a327be53aa8deb7126.jpg)

a[0][31]的地址=320+31×4=444
a[1][1]的地址=320+1×256×4+1×4=1348
a[0][31]所在的主存块对应的 Cache 行号为
(320+31×4)/64% 8=6;
a[1][1]所在的主存块对应的 Cache 行号为
(320+256×4+1×4)/64% 8=5。

Cache 命中率计算。

Cache 命中率与程序访问的块地址流有关，还与 Cache 的块数及替换算法有关。根据数组元素在主存中的存储位置，结合程序执行过程，得到程序执行的块地址流。块的大小：

根据题意每个 Cache 块大小为 64B

每个数组元素：4个字节，按行优先存放，每块存放16个数组元素。

程序A的访问顺序：

程序A中访问顺序与数组在内存中的存放顺序相同，数组元素首地址320刚好位于一个主存块的边界，每块的第一个元素不命中，其余16次访问都命中，

因此，命中率为 $= 15 / 16 = 93.75\%$

另解（3）数组 a 的大小为 $256 \times 256 \times 4B = 2^{18}B$ ，占用 $2^{18}/64 = 2^{12}$ 个主存块，

按行优先存放，程序 A 逐行访问数组 a，共需访问的次数为 $(256*256)$ $2^{16}$ 次，未命中次数为 $2^{12}$ 次（即每个字块的第一个数未命中），

因此程序 A 的命中率为 $(2^{16}-2^{12})/2^{16}\times100\%=93.75\%$ .

## 程序B访问的顺序：

程序 B 中两次访问的数组元素位于相隔（256\*4=）1024 个单元，因此每访问都不命中，命中率为 0。

由于系统的等效访问时间与命中率有关，命中率越高等效访问时间越短，程序执行越快，因此，A 程序比 B 程序执行快。

## 程序的性能-指执行程序所用的时间

程序执行所用时间与程序执行时访问指令和数据所用的时间有很大关系，而指令和数据的访问时间与 cache 命中率、命中时间和缺失损失有关

对于给定的计算机系统而言，命中时间和缺失损失是确定的，因此，指令和数据的访存时间主要由cache命中率决定

cache 命中率主要由程序的空间局部性和时间局部性决定。因此，为了提高程序的性能，程序员须编写出具有良好访问局部性的程序

考虑程序的访问局部性通常在数据的访问局部性上下工夫

数据的访问局部性主要是指数组、结构等类型数据访问时的局部性，这些数据结构的数据元素访问通常是通过循环语句进行的，

所以，如何合理地处理循环对于数据访问局部性来说是非常重要的。

## 3.7 虚拟存储器

把地址空间和主存容量的概念区分开来。

程序员在地址空间里编写程序，而程序则在真正的内存中运行。

由一个专门的机制实现地址空间和实际主存之间的映射。

程序员在比实际主存空间大得多的逻辑地址空间中编写程序

程序执行时，把当前需要的程序段和相应的数据块调入主存，其他暂不用的部分存放在磁盘上

指令执行时，通过硬件将逻辑地址（也称虚拟地址或虚地址）转化为物理地址（也称主存地址或实地址）

在发生程序或数据访问失效(缺页)时，由操作系统进行主存和磁盘之间的信息交换

## 3.7.1 页式虚拟存储器

内存被分成固定长且比较小的存储块（页框、实页、物理页）

每个进程被划分成固定长的程序块（页、虚页、逻辑页）

程序块可装到存储器中可用的存储块中

无需用连续页框来存放一个进程

操作系统为每个进程生成一个页表

通过页表(page table)实现逻辑地址向物理地址转换

逻辑地址（Logical Address）：

程序中指令所用地址(进程所在地址空间)，也称为虚拟地址（Virtual Address，简称VA）

物理地址（Physical Address，简称 PA）：

存放指令或数据的实际内存地址，也称为实地址、主存地址。

## 新东方在线

采用 “按需调页 Demand Paging” 方式分配主存！这就是虚拟存储管理概念

![](images/p07_0e92ed275770082bad913aabb8baef351a5b866b8558b9323d00fbca9876185d.jpg)

程序员在比实际主存空间大得多的逻辑地址空间中编写程序

程序执行时，把当前需要的程序段和相应的数据块调入主存，其他暂不用的部分存放在磁盘上

指令执行时，通过硬件将逻辑地址（也称虚拟地址或虚地址）转化为物理地址（也称主存地址或实地址）

在发生程序或数据访问失效(缺页)时，由操作系统进行主存和磁盘之间的信息交换

虚拟存储技术的实质  
![](images/p07_0103882955bdcb5fe78556a39cc6146e3ca4e229025eb7d04396624591b633c9.jpg)

“主存--磁盘”层次

与“Cache--主存”层次相比：

页大小（2KB\~64KB）比 Cache 中的 Block 大得多！Why?

采用全相联映射！Why?

因为缺页的开销比 Cache 缺失开销大的多！

缺页时需要访问磁盘（约几百万个时钟周期），而 cache 缺失时，访问主存仅需几十到几百个时钟周期！因此，页命中率比 cache 命中率更重要！

“大页面”和“全相联”可提高页命中率。

通过软件来处理“缺页”！Why?

缺页时需要访问磁盘，慢！不能用硬件实现。

采用 Write Back 写策略！ Why?

避免频繁的慢速磁盘访问操作。

地址转换用硬件实现！Why?

加快指令执行

## 页表结构

<table><tr><td>页表首地址</td><td>装入位</td><td>修改位</td><td>替换控制位</td><td>其他</td><td>实页号(8进制)</td></tr><tr><td>0虚页</td><td>1</td><td></td><td></td><td></td><td>11</td></tr><tr><td>1虚页</td><td>1</td><td></td><td></td><td></td><td>13</td></tr><tr><td>2虚页</td><td>1</td><td></td><td></td><td></td><td>16</td></tr><tr><td>3虚页</td><td>1</td><td></td><td></td><td></td><td>10</td></tr><tr><td>4虚页</td><td>1</td><td></td><td></td><td></td><td>14</td></tr></table>

## 主存中的页表示例

<table><tr><td>装入位</td><td>修改位</td><td>使用位</td><td>存取权限位</td><td>禁止缓存位</td><td>存放位置</td></tr><tr><td>VP0</td><td>0</td><td></td><td></td><td></td><td>null</td></tr><tr><td>VP1</td><td>1</td><td></td><td></td><td></td><td></td></tr><tr><td>VP2</td><td>1</td><td></td><td></td><td></td><td></td></tr><tr><td>VP3</td><td>0</td><td></td><td></td><td></td><td></td></tr><tr><td>VP4</td><td>0</td><td></td><td></td><td></td><td>null</td></tr><tr><td>VP5</td><td>1</td><td></td><td></td><td></td><td></td></tr><tr><td>VP6</td><td>0</td><td></td><td></td><td></td><td></td></tr><tr><td>VP7</td><td>1</td><td></td><td></td><td></td><td></td></tr></table>

◆ 未分配页：进程的虚拟地址空间中“空洞”对应的页（如 VP0、VP4）

◆ 已分配的缓存页：有内容对应的已装入主存的页（如 VP1、VP2、VP5 等）

◆ 已分配的未缓存页：有内容对应但未装入主存的页（如 VP3、VP6）

逻辑地址转换为物理地址的过程

![](images/p07_b63bb0cdae1677a33d96fc10740ad4b14bdf6c16f019e36f635e0b14286022b5.jpg)

![](images/p07_d7e9b9909e508be203c79e016cc1a3141e780f43678b83a6a5a1a55c634af1a5.jpg)

可能有两种异常情况：

1）缺页（page fault）

产生条件：当 Valid（有效位 / 装入位）为 0 时

相应处理：从磁盘读到内存，若内存没有空间，则还要从内存选择一页替换到磁盘上，替换算法类似于 Cache，采用回写法，淘汰时，根据 “dirty” 位确定是否要写磁盘

当前指令执行被阻塞，当前进程被挂起，处理结束回到原指令继续执行

2）保护违例（protection\_violation\_fault）或访问违例

产生条件：当 Access Rights (存取权限)与所指定的具体操作不相符时

## TLB

假设页表已调入主存储器中，在访问存储器时，先访问一次主存去查页表，再访问主存才能取得数据，这就相当于主存速度降低了一倍.

把页表的最活动部分存放在快速存储器中组成快表，这是减少时间开销的一种方法。

快表由硬件组成，通常称为转换旁路缓冲器(translation lookaside table, TLB)，它是慢表(页表)的小小副本。

![](images/p07_20300d90ea931fd2bd763e2a8f26f7cd706861d46f470b552d8e9053aa60bc2f.jpg)

TLBs --- Making Address Translation Fast  
TLB中的页表项：tag+主存页表项

<table><tr><td>Virtual Address (tag)</td><td>Physical Address</td><td>Dirty</td><td>Ref</td><td>Valid</td><td>Access</td></tr><tr><td></td><td>对应物理页框号</td><td></td><td></td><td></td><td></td></tr></table>

CPU 访存时，地址中虚页号被分成 tag+index，tag 用于和 TLB 页表项中的 tag 比较，index 用于定位需要比较的表项

TLB 全相联时，没有 index，只有 Tag，虚页号需与每个 Tag 比较；TLB 组相联时，则虚页号高位为 Tag，低位为 index，用作组索引。

这里的TLB采用何映射方式？

virtual page # valid tag TLB page frame # 全相联！VP#需和每个tag比较

![](images/p07_c850ebb09ec7b1399071736f440c4b62970ff10eabd0d1784be058543da0e881.jpg)

![](images/p07_31d63574f5dc25ddb5d4b4595e9a31ca2cd7f6666f7f6d6257f481d6008e2588.jpg)

<table><tr><td>TLB</td><td>Page table</td><td>Cache</td><td>Possible? If so, under what circumstance?</td></tr><tr><td>hit</td><td>hit</td><td>miss</td><td>可能,TLB命中则页表一定命中,但实际上不会查页表</td></tr><tr><td>miss</td><td>hit</td><td>hit</td><td>可能,TLB缺失但页表命中,信息在主存,就可能在Cache</td></tr><tr><td>miss</td><td>hit</td><td>miss</td><td>可能,TLB缺失但页表命中,信息在主存,但可能不在Cache</td></tr><tr><td>miss</td><td>miss</td><td>miss</td><td>可能,TLB缺失页表缺失,信息不在主存,一定也不在Cache</td></tr><tr><td>hit</td><td>miss</td><td>miss</td><td>不可能,页表缺失,信息不在主存,TLB中一定没有该页表项</td></tr><tr><td>hit</td><td>miss</td><td>hit</td><td>同上</td></tr><tr><td>miss</td><td>miss</td><td>hit</td><td>不可能,页表缺失,信息不在主存,Cache中一定也无该信息</td></tr></table>

## 3.7.2 段式虚拟存储器

在段式虚拟存储器中，段是按照程序的逻辑结构划分的，各个段的长度因程序而异。虚地址由段号和段内地址组成。段式虚拟存储器通过段表实现。

![](images/p07_08c91e0112fb9bdcbc1f28f01681cd35c394b93c0c7298669a80c25443c86a29.jpg)

## 3.7.3 段页式虚拟存储器

在段页式虚拟存储器中，把程序按逻辑结构分段以后，再把每段分成固定大小的页。程序对主存的调入调出是按页面进行的，但它又可以按段实现共享和保护。

它可以兼取页式和段式系统的优点。

缺点是在地址映像过程中需要多次查表，在这种系统中，虚拟地址转换成物理地址是通过一个段表和一组页表来进行定位的。

## 新东方在线

![](images/p07_98b590fc06e3bcf36405b16fb50c2778832a1a78d058d2c4e811d18fa617fa73.jpg)

【例】虚拟存储器中的页表有快表和慢表之分，下面关于页表的叙述中正确的是（）。  
A. 快表与慢表都存储在主存中，但快表比慢表容量小  
B. 快表采用了优化的搜索算法，因此查找速度快  
C. 快表比慢表的命中率高，因此快表可以得到更多的搜索结果  
D. 快表采用快速存储器件组成，按照查找内容访问，因此比慢表查找速度快参考答案：D

## 本章总结

1、层次结构 Cache TLB  
2、存储器的构造  
3、多体交叉

## 四、指令系统

（一）指令系统的基本概念

（二）指令格式

（三）寻址方式

（四）数据的对齐和大/小端存放方式

（五）CISC和RISC的基本概念

（六）高级语言程序与机器代码之间的对应

1. 编译器、汇编器和链接器的基本概念

2. 选择结构语句的机器级表示

3. 循环结构语句的机器级表示

4. 过程（函数）调用对应的机器级表示

## 4.1 指令系统的基本概念

机器指令(简称指令)是指示计算机执行某种操作的命令。一台计算机的所有指令的集合构成该机的指令系统，也称指令集。

指令系统是指令集体系结构(ISA)中最核心的部分。

ISA 完整定义了软件和硬件之间的接口，是机器语言或汇编语言程序员所熟悉的。

ISA 规定的内容主要包括:

1）指令格式，指令寻址方式，操作类型，以及每种操作对应的操作数的相应规定。

2）操作数的类型，操作数寻址方式，以及是按大端方式还是按小端方式存放。

3）程序可访问的寄存器编号、个数和位数，存储空间的大小和编址方式。

4）指令执行过程的控制方式等，包括程序计数器、条件码定义等。

ISA 规定了机器级程序的格式，机器语言或汇编语言程序员必须对机器的 ISA 非常熟悉。

## 4.2 指令格式

## 4.2.1 指令的基本格式

## 一、指令的一般格式

<table><tr><td>操作码字段</td><td>地址码字段</td></tr></table>

1. 操作码 反映机器做什么操作

(1) 长度固定

用于指令字长较长的情况，RISC

如 IBM 370 操作码 8 位

(2) 长度可变

操作码分散在指令字的不同字段中

一条指令必须包含下列信息：

(1)操作码

(2)操作数的地址

(3)操作结果的存储地址

(4)下一条指令的地址.

一条指令实际上包括两种信息即操作码和地址码。

操作码用来表示该指令所要完成的操作；

地址码用来描述该指令的操作对象。

1) 零地址指令

格式：OPCODE

OPCODE——操作码

指令中只有操作码，而没有地址码。

## 2). 一地址指令

<table><tr><td>格式:</td><td>OPCODE</td><td>A</td></tr></table>

OPCODE——操作码

A——操作数的存储器地址或寄存器名

即可以是操作数的地址，又是操作结果的存储地址。

3）二地址指令

<table><tr><td>格式:</td><td>OPCODE</td><td>A1</td><td>A2</td></tr></table>

OPCODE——操作码

A1: 第一个源操作数的存储器地址或寄存器地址。

A2: 第二个源操作数和存放操作结果的存储器地址或寄存器地址。

4）三地址指令：

格式：

<table><tr><td>OPCODE</td><td>A1</td><td>A2</td><td>A3</td></tr></table>

OPCODE——操作码

$A_{1}$ ——第一个源操作数的存储器地址或寄存器地址

$A_{2}$ ——第二个源操作数的存储器地址或寄存器地址

$A_{3}$ ——操作结果的存储器地址或寄存器地址

5）多地址指令

大、中型机甚至高档小型机中，往往设置一些功能很强的，用于处理成批数据的指令。

4.2.2 定长操作码指令格式

操作码的长度

指令字长决定于

操作数地址的长度

操作数地址的个数

## 1. 指令字长 固定

指令字长 = 存储字长

若操作码长度为 K 位，最多只能有 $2^{k}$ 条不同指令

## 2. 指令字长 可变

按字节的倍数变化

## 4.2.3 扩展操作码指令格式

即操作码的长度可变，且分散地放在指令字的不同字段中。

操作码长度不固定将增加指令译码和分析的难度，使控制器的设计复杂化，因此对操作码的编码至关重要。

通常是在指令字中用一个固定长度的字段来表示基本操作码，而对于一部分不需要某个地址码的指令，把它们的操作码扩充到该地址码字段。

<table><tr><td>15</td><td>12 11</td><td>8 7</td><td>4 3</td><td>0</td></tr><tr><td>OPCODE</td><td>A1</td><td>A2</td><td>A3</td><td></td></tr></table>

若都是三地址指令，有16条。

若三地址指令需 15 条，两地址指令需要 15 条，一地址指令需要 15 条，零地址指令需要 16 条，共 61 条指令，则操作码的长度需向地址码扩展。

(1) 15 条三地址指令的操作码由 4 位基本操作码从 0000～1110 给出，

剩下一个码点（组合）1111用于把操作码扩展到 $A_{1}$ ，即4位扩展到8位；

(2) 15 条二地址指令的操作码由 8 位操作码从 11110000～11111110 给出，

剩下一个码点1111111用于把操作码扩展到 $\mathbf{A}_2$ ，即从8位扩展到12位；

(3) 15 条一地址指令的操作码由 12 位操作码从 111111110000～11111111110 给出，剩下一个码点 11111111111用于把操作码扩展到 $A_{3}$ ，即从 12 位扩展到 16 位；

(4) 16 条零地址指令的操作码由 16 位操作码从 1111111111110000～

111111111111111 给出。

操作码的位数随地址数的减少而增加

<table><tr><td></td><td>OP</td><td> $A_1$ </td><td> $A_2$ </td><td> $A_3$ </td><td></td></tr><tr><td rowspan="4">4位操作码</td><td>0000</td><td> $A_1$ </td><td> $A_2$ </td><td> $A_3$ </td><td rowspan="4">最多15条三地址指令</td></tr><tr><td>0001</td><td> $A_1$ </td><td> $A_2$ </td><td> $A_3$ </td></tr><tr><td>⋮</td><td>⋮</td><td>⋮</td><td>⋮</td></tr><tr><td>1110</td><td> $A_1$ </td><td> $A_2$ </td><td> $A_3$ </td></tr><tr><td rowspan="4">8位操作码</td><td>1111</td><td>0000</td><td> $A_2$ </td><td> $A_3$ </td><td rowspan="4">最多15条二地址指令</td></tr><tr><td>1111</td><td>0001</td><td> $A_2$ </td><td> $A_3$ </td></tr><tr><td>⋮</td><td>⋮</td><td>⋮</td><td>⋮</td></tr><tr><td>1111</td><td>1110</td><td> $A_2$ </td><td> $A_3$ </td></tr><tr><td rowspan="4">12位操作码</td><td>1111</td><td>1111</td><td>0000</td><td> $A_3$ </td><td rowspan="4">最多15条一地址指令</td></tr><tr><td>1111</td><td>1111</td><td>0001</td><td> $A_3$ </td></tr><tr><td>⋮</td><td>⋮</td><td>⋮</td><td>⋮</td></tr><tr><td>1111</td><td>1111</td><td>1110</td><td> $A_3$ </td></tr><tr><td rowspan="4">16位操作码</td><td>1111</td><td>1111</td><td>1111</td><td>0000</td><td rowspan="4">16条零地址指令</td></tr><tr><td>1111</td><td>1111</td><td>1111</td><td>0001</td></tr><tr><td>⋮</td><td>⋮</td><td>⋮</td><td>⋮</td></tr><tr><td>1111</td><td>1111</td><td>1111</td><td>1111</td></tr><tr><td></td><td>OP</td><td> $A_1$ </td><td> $A_2$ </td><td> $A_3$ </td><td></td></tr><tr><td rowspan="4">4位操作码</td><td>0000</td><td> $A_1$ </td><td> $A_2$ </td><td> $A_3$ </td><td rowspan="4">三地址指令操作码每减少一种可多构成 $2^4$ 种二地址指令</td></tr><tr><td>0001</td><td> $A_1$ </td><td> $A_2$ </td><td> $A_3$ </td></tr><tr><td>⋮</td><td>⋮</td><td>⋮</td><td>⋮</td></tr><tr><td>1110</td><td> $A_1$ </td><td> $A_2$ </td><td> $A_3$ </td></tr><tr><td rowspan="4">8位操作码</td><td>1111</td><td>0000</td><td> $A_2$ </td><td>A $_3$ </td><td></td></tr><tr><td>1111</td><td>0001</td><td> $A_2$ </td><td>A $_3$ </td><td rowspan="3">二地址指令操作码每减少一种可多构成 $2^4$ 种一地址指令</td></tr><tr><td>⋮</td><td>⋮</td><td>⋮</td><td>⋮</td></tr><tr><td>1111</td><td>1110</td><td> $A_2$ </td><td> $A_3$ </td></tr><tr><td rowspan="4">12位操作码</td><td>1111</td><td>1111</td><td>0000</td><td> $A_3$ </td><td></td></tr><tr><td>1111</td><td>1111</td><td>0001</td><td> $A_3$ </td><td></td></tr><tr><td>⋮</td><td>⋮</td><td>⋮</td><td>⋮</td><td></td></tr><tr><td>1111</td><td>1111</td><td>1110</td><td> $A_3$ </td><td></td></tr><tr><td rowspan="4">16位操作码</td><td>1111</td><td>1111</td><td>1111</td><td>0000</td><td></td></tr><tr><td>1111</td><td>1111</td><td>1111</td><td>0001</td><td></td></tr><tr><td>⋮</td><td>⋮</td><td>⋮</td><td>⋮</td><td></td></tr><tr><td>1111</td><td>1111</td><td>1111</td><td>1111</td><td></td></tr></table>

【例】设机器字长为32位，一个容量为16MB的存储器，CPU按半字寻址，其寻址单元数是（）。A. $2^{24}$ B. $2^{23}$ C. $2^{22}$ D. $2^{21}$

参考答案B

<table><tr><td>0</td><td>0</td><td>1</td><td>2</td><td>3</td></tr><tr><td>4</td><td>4</td><td>5</td><td>6</td><td>7</td></tr></table>

## 小结

\- 当用一些硬件资源代替指令字中的地址码字段后

◇ 可扩大指令操作数的寻址范围

☆ 可缩短指令字长

$\diamond$ 可减少访存次数

\- 当指令的地址字段为寄存器时

☆ 三地址 OP R1, R2, R3

☆ 二地址 OP R1, R2

◇ 一地址 OP R₁

◆ 可缩短指令字长

◆ 指令执行阶段不访存

## 补充 操作数类型和操作种类

## 一、操作数类型

地址 无符号整数

数字 定点数、浮点数、十进制数

字符 ASCII

逻辑数 逻辑运算

## 二、数据在存储器中的存放方式 0123H

<table><tr><td>字地址</td><td colspan="4">低字节</td></tr><tr><td>0</td><td>3</td><td>2</td><td>1</td><td>0</td></tr><tr><td>4</td><td>7</td><td>6</td><td>5</td><td>4</td></tr></table>

字地址为低字节地址，小端方式  
字地址为高字节地址，大端方式

## 三、操作类型

## 1. 数据传送

<table><tr><td>源</td><td>寄存器</td><td>寄存器</td><td>存储器</td><td>存储器</td></tr><tr><td>目的</td><td>寄存器</td><td>存储器</td><td>寄存器</td><td>存储器</td></tr><tr><td>例如</td><td>MOVE</td><td>STORE</td><td>LOAD</td><td>MOVE</td></tr><tr><td></td><td></td><td>MOVE</td><td>MOVE</td><td></td></tr><tr><td></td><td></td><td>PUSH</td><td>POP</td><td></td></tr></table>

置“1”，清“0”

## 2. 算术逻辑操作

加、减、乘、除、增1、减1、求补、浮点运算、十进制运算

与、或、非、异或、位操作、位测试、位清除、位求反

<table><tr><td>如 8086</td><td>ADD</td><td>SUB</td><td>MUL</td><td>DIV</td><td>INC</td><td>DEC</td><td>CMP</td><td>NEG</td></tr><tr><td></td><td>AND</td><td>OR</td><td>NOT</td><td>XOR</td><td>TEST</td><td></td><td></td><td></td></tr></table>

## 3. 移位操作

算术移位 逻辑移位

循环移位（带进位和不带进位）

4. 转移

(1) 无条件转移 JMP 如

<table><tr><td colspan="2">(2) 条件转移</td><td>完成触发器</td></tr><tr><td>结果为零转</td><td>(Z=1) JZ</td><td rowspan="3">300 $\vdots$ 305 SKP DZ D = 0 则跳306307</td></tr><tr><td>结果溢出转</td><td>(O=1) JO</td></tr><tr><td>结果有进位转</td><td>(C=1) JC</td></tr></table>

跳过一条指令 SKP

## 4.3 指令的寻址方式

寻址方式:确定本条指令的操作数地址及下一条欲执行指令的指令地址。

有效地址：操作数的真实地址称为有效地址，记作 EA。

寻址方式 $\left\{\begin{array}{l} 指令寻址  \\  数据寻址 \end{array}\right.$

有效地址的含义

操作数所在存储单元的地址（可能是逻辑地址或物理地址），可通过指令的寻址方式和地址码计算得到

基本寻址方式

立即/直接/间接/寄存器/寄存器间接/偏移（相对，变址和基址三种）/堆栈

寻址方式：

一、指令寻址

顺序 (PC) + 1 → PC

跳跃 由转移指令指出

![](images/p07_692b7b3748c9beaa20ca7936932ee5382bc4624be4d333d0e234a542f8760ee3.jpg)

## 二、数据寻址

<table><tr><td>操作码</td><td>寻址特征</td><td>形式地址 A</td></tr></table>

形式地址 指令字中的地址

有效地址 操作数的真实地址

约定 指令字长 $=$ 存储字长 $=$ 机器字长

## 寻址方式的确定

（1）没有专门的寻址方式位（由操作码确定寻址方式）

如：MIPS 指令，一条指令中最多仅有一个主(虚)存地址，且仅有一到两种寻址方式，Load/store 型机器指令属于这种情况。

## (2) 有专门的寻址方式位

如：X86 指令，一条指令中有多个操作数，且寻址方式各不相同，需要各自说明寻址方式，因此每个操作数有专门的寻址方式位。

## 1. 立即寻址

形式地址A就是操作数

![](images/p07_ce10af5bf4d094a2e56bdf5336b1ac4d21622463e21fb243e4fc9f94f73238ce.jpg)

\- 指令执行阶段不访存

A 的位数限制了立即数的范围

2. 直接寻址

$\mathrm{EA} = \mathrm{A}$ 有效地址由形式地址直接给出

新东方在线

![](images/p07_e0032e4ec4aeb33b0a718985571678d1072af63be8189fe5e1388c1c0a795048.jpg)

执行阶段访问一次存储器A的位数决定了该指令操作数的寻址范围操作数的地址不易修改（必须修改A）

## 3. 隐含寻址

操作数地址隐含在操作码中

![](images/p07_06d6083a10b80e0c3a3833c02621fda31438ea7d81c2acb8eaf750bad544c8f2.jpg)

如8086

MUL 指令 被乘数隐含在 AX（16 位）或 AL（8 位）中

MOVS 指令 源操作数的地址隐含在 SI 中
目的操作数的地址隐含在 DI 中

指令字中少了一个地址字段，可缩短指令字长

4. 间接寻址
EA = (A) 有效地址由形式地址间接提供

## 新东方在线

![](images/p07_c3350f6c1a19ac0ea571ade5a93c9639ae0bb0ef5fe3c852fabe2c3cb9a16f35.jpg)

执行指令阶段2次访存  
可扩大寻址范围 多次访存  
便于编制程序  
间接寻址编程举例

![](images/p07_94f79909e1ef4cd5c68e2d2e0e17054e128560d9b587f44683461db7f37951ae.jpg)

## 5. 寄存器寻址

$\mathrm{EA} = \mathbf{R}_i$ 有效地址即为寄存器编号

![](images/p07_21dc44dc21c0038a4254cc3e3982421bb243af42084aec11e1c293f2c2f4f930.jpg)

执行阶段不访存，只访问寄存器，执行速度快
寄存器个数有限，可缩短指令字长

## 6. 寄存器间接寻址

$EA = (R_i)$ 有效地址在寄存器中

![](images/p07_c13986461cb9a8f6c61fb7052b38f5019d289e16d96232bd137bd8c797329442.jpg)  
寄存器

有效地址在寄存器中，操作数在存储器中，执行阶段访存便于编制循环程序

## 7. 基址寻址

(1) 采用专用寄存器作基址寄存器 $EA=(BR)+A$ BR 为基址寄存器

![](images/p07_6541086bc6cf15296bc714a57aad1baaf0a16fc448e179d803c4f82e938e2a7e.jpg)

可扩大寻址范围  
有利于多道程序  
BR 内容由操作系统或管理程序确定  
在程序的执行过程中 BR 内容不变，形式地址 A 可变  
(2) 采用通用寄存器作基址寄存器

![](images/p07_df0683a27bf0e5225a528006b33178e78a7d6b2bac5802da911ecb6ae644257e.jpg)

由用户指定哪个通用寄存器作为基址寄存器  
基址寄存器的内容由操作系统确定  
在程序的执行过程中 $\mathbf{R}_0$ 内容不变，形式地址A可变

8. 变址寻址
EA = (IX) + A    IX 为变址寄存器（专用）
通用寄存器也可以作为变址寄存器

![](images/p07_8e4caa93e70a4720534c6c1e12a9bc4b2e854229e647db0d8a3d1b59a0cbab5b.jpg)

可扩大寻址范围
IX 的内容由用户给定
在程序的执行过程中 IX 内容可变，形式地址 A 不变
便于处理数组问题
设数据块首地址为 D，求 N 个数的平均值
直接寻址    变址寻址
LDA    D    LDA    #0

<table><tr><td>ADD</td><td>D+1</td><td></td><td>LDX</td><td>#0</td><td>X为变址寄存器</td></tr><tr><td>ADD</td><td>D+2</td><td>M</td><td>ADD</td><td>X,D</td><td>D为形式地址</td></tr><tr><td> $\vdots$ </td><td></td><td></td><td>INX</td><td></td><td>(X)+1→X</td></tr><tr><td></td><td></td><td></td><td>CPX</td><td>#N</td><td>(X)和#N比较</td></tr><tr><td>ADD</td><td>D+(N-1)</td><td></td><td>BNE</td><td>M</td><td>结果不为零则转</td></tr><tr><td>DIV</td><td>#N</td><td></td><td>DIV</td><td>#N</td><td></td></tr><tr><td>STA</td><td>ANS</td><td></td><td>STA</td><td>ANS</td><td></td></tr><tr><td colspan="3">共N+2条指令</td><td colspan="3">共8条指令</td></tr></table>

## 9. 相对寻址

$\mathrm{EA} = (\mathrm{PC}) + \mathrm{A}$

A 是相对于当前指令的位移量（可正可负，补码）

![](images/p07_8191ba3bd7d2584acd31f28f3360624210bedf9c8eec49fd9cb18f43085a540d.jpg)

● A 的位数决定操作数的寻址范围

\- 程序浮动

\- 广泛用于转移指令

按字节寻址的相对寻址举例

![](images/p07_eda86d98d278cfe657680bcce856511547338a5554998f0b5f04b42f8c6e331f.jpg)

![](images/p07_3e83e4142f84b04ac06a5a49e2150a84a9ee2861b7f33e9872a3f51d305263f7.jpg)

设 当前指令地址 PC = 2000H

转移后的目的地址为 2008H

因为 取出 $\mathrm{JMP}^{*} + 8$ 后 $\mathrm{PC} = 2002\mathrm{H}$

故 JMP \* + 8 指令 的第二字节为 2008H - 2002H = 06H

10. 堆栈寻址

(1) 堆栈的特点

堆栈\$\left\{\begin{array}{ll}\$硬堆栈 & 多个寄存器\\ 
& \\ 
软堆栈 & 指定的存储空间\end{array}\right.\$

先进后出（一个入出口） 栈顶地址 由 SP 指出

进栈 （SP）- 1 → SP 出栈 （SP）+ 1 → SP

![](images/p07_6b69cecffaef2a9efd178af3d13a6da2a08be532008527979166acc4f13507fc.jpg)

![](images/p07_ad096e752257644f5db7506ad48808e3340079e222577c73a500ceaad4c32200.jpg)

新东方在线

(2) 堆栈寻址举例

(3) SP 的修改与主存编址方法有关

① 按字编址

$$
\text { 进栈 } \boxed {(S P) - 1 \longrightarrow S P}
$$

出栈 $(SP) + 1 \rightarrow SP$

② 按 字节 编址

存储字长 16 位 进栈 (SP) - 2 → SP

$$
\text { 出栈 } \boxed {(S P) + 2 \longrightarrow S P}
$$

存储字长 32 位 进栈 (SP) -4 → SP

$$
\text { 出栈 } \boxed {(S P) + 4 \longrightarrow S P}
$$

A=地址字段值，R=寄存器编号，EA=有效地址，(X)=X中的内容

<table><tr><td>OP</td><td>R</td><td>A</td><td>...</td></tr></table>

<table><tr><td>方式</td><td>算法</td><td>主要优点</td><td>主要缺点</td><td>优缺点</td></tr><tr><td>立即</td><td>操作数=A</td><td>指令执行速度快</td><td colspan="2">操作数取值范围有限</td></tr><tr><td>直接</td><td>EA=A</td><td>有效地址计算简单</td><td colspan="2">地址范围有限</td></tr><tr><td>间接</td><td>EA=(A)</td><td>有效地址范围大</td><td colspan="2">多次存储器访问</td></tr><tr><td>寄存器</td><td>操作数=(R)</td><td>指令执行快,指令短</td><td colspan="2">地址范围有限</td></tr><tr><td>寄间接</td><td>EA=(R)</td><td>地址范围大</td><td colspan="2">额外存储器访问</td></tr><tr><td>偏移</td><td>EA=A+(R)</td><td>灵活</td><td colspan="2">复杂</td></tr><tr><td>堆栈</td><td>EA=栈顶</td><td>指令短</td><td colspan="2">应用有限</td></tr></table>

偏移方式：将直接方式和寄存器间接方式结合起来。

有：相对 / 基址 / 变址三种

指令中给出的地址码 A 称为形式地址

![](images/p07_60870a8136ec97079184095a9637166c007ab7df3ad09282a06f3db2c9db154a.jpg)

偏移寻址： $\mathrm{EA} = \mathrm{A} + (\mathrm{R})$ R可以明显给出，也可以隐含给出

R 可以为 PC、基址寄存器 B、变址寄存器 I

相对寻址：EA=A+(PC) 相对于当前指令处位移量为 A 的单元

● 基址寻址：EA=A+(B) 相对于基址(B)处位移量为 A 的单元

变址寻址： $\mathrm{EA} = \mathrm{A} + (\mathrm{I})$ 相对于首址A处位移量为(I)的单元

## 1、相对寻址

指令地址码给出一个偏移量，基准地址隐含由 PC 给出。

即：EA=(PC)+A (ex. MIPS's instruction: Beq)

可用来实现程序(公共子程序)的浮动或指定转移目标地址

2、基址寻址

指令地址码给出一个偏移量，基准地址明显或隐含由基址寄存器 B 给出。即：

$$
\mathrm{EA} = (\mathrm{B}) + \mathrm{A} \quad (\text { ex.   MIPS } ^ {\prime} \mathrm{s}: \mathrm{lw} / \mathrm{sw})
$$

可用来实现多道程序重定位或过程调用中参数的访问

![](images/p07_4830c9eb531edc8d9678a876a304409325f8278019db6c7dba980e833dbd3e9f.jpg)

## 3、变址寻址

指令地址码给出一个基准地址，而偏移量(无符号数)明显或隐含由变址寄存器 I 给出。即： $EA=(I)+A$

循环重复操作提供一种高效机制，如对线性表的方便操作

【例】一条双字长的 LOAD 指令存储在地址为 200 和 201 的存储位置，该指令将指定的内容装入累加器 AC 中。

指令的第一个字指定操作码和寻址方式，第二个字是地址部分。

寄存器与主存内容示意图如图

问在下列寻址方式中，装入 AC 的值。

1）直接寻址800

2）立即寻址500

3）间接寻址 300

PC 200

$R_{1}$ 400

XR 100

4）相对寻址325

5）变址寻址900

<table><tr><td>地址</td><td colspan="2">主存</td></tr><tr><td>200</td><td>LOAD</td><td>MOD</td></tr><tr><td>201</td><td colspan="2">500</td></tr><tr><td>202</td><td colspan="2"></td></tr><tr><td></td><td colspan="2"></td></tr><tr><td>300</td><td colspan="2">450</td></tr><tr><td></td><td colspan="2"></td></tr><tr><td>400</td><td colspan="2">700</td></tr><tr><td></td><td colspan="2"></td></tr><tr><td>500</td><td colspan="2">800</td></tr><tr><td>600</td><td colspan="2">900</td></tr><tr><td></td><td colspan="2"></td></tr><tr><td>702</td><td colspan="2">325</td></tr><tr><td></td><td colspan="2"></td></tr><tr><td>800</td><td colspan="2">300</td></tr></table>

6）寄存器R1寻址400

7）寄存器R1间接寻址

700

【例】堆栈寻址方式中，设 A 为累加器，SP 为堆栈指示器，MSP 为 SP 指示的栈顶单元，如果进栈操作的动作顺序是(A)→MSP，(SP) - 1→SP，那么出栈操作的动作顺序应为（）。

A. (MSP)→A, (SP)+1→SP

B. $(\mathrm{SP}) + 1\rightarrow \mathrm{SP},(\mathrm{MSP})\rightarrow \mathrm{A}$

C. (SP)-1→SP, (MSP)→A

D. 以上都不对

## 4.4 数据的对齐和大/小端存放方式

## 边界对齐

现代计算机都是按字节编址的，假设字长为 32 位，数据按边界对齐方式存放要求其存放的地址是自身大小的整数倍，半字地址一定是 2 的整数倍，字地址一定是 4 的整数倍，这样无论所取的数据是字节、半字还是字，均可一次访存取出。

当所在数据不满足上述要求时，可通过填充空白字节使其符合要求。

会浪费一些存储空间，但可以提高存取数据的速度。

![](images/p07_2152f4b5431f188b0c4b261b23e56e607b0e5adb863f9b64a009a80cd4c744d7.jpg)

![](images/p07_0b0b0f8ae8ba6c7426d8fd02fed68bb94050bd7a785e98ec3ebda173daf89bdd.jpg)  
(b) 不对准边界

在C语言的struct结构体，边界对齐有两个重要要求：

①每个成员按其类型的大小对齐，

char 型的对齐值为 1,

short 型的对齐值为 2,

int 型的对齐值为 4，单位为字节；

②struct 的长度必须是成员中最大对齐值的整数倍(不够就补充字节)。

大/小端存放方式

在存储数据时，数据从低位到高位可以按从左到右排列，也可以按从右到左排列。

最低有效字节(LSB) 和最高有效字节(MSB)分别表示数据的低位和高位。

1) 大端方式: 先存储高位字节, 后存储低位字节。字的字节顺序和原序列的相同。

2) 小端方式: 先存储低位字节, 后存储的高位字节, 字的字节顺序和原序列的相反。

## 在32位计算机中，一个int型变量i的机器数为

01 23 45 67H，其最高有效字节 MSB = 01H，

最低有效字节 LSB = 67H。

假设变量 i 的存储地址为 0800H，字节 01H、23H、45H、67H 各自有一个内存地址。

<table><tr><td></td><td colspan="2">08001I</td><td>08011I</td><td>08021I</td><td colspan="2">08031I</td></tr><tr><td>大端方式</td><td>...</td><td>01H</td><td>23H</td><td>45H</td><td>67H</td><td>...</td></tr><tr><td></td><td colspan="2">0800H</td><td>0801H</td><td>0802H</td><td colspan="2">0803H</td></tr><tr><td>小端方式</td><td>...</td><td>67H</td><td>45H</td><td>23H</td><td>01H</td><td>...</td></tr></table>

【例】某计算机存储器按字节编址，采用小端方式存放数据。假定编译器规定 int 型和 short 型长度分别为 32 位和 16 位，并且数据按边界对齐存储。某 C 语言程序段如下：

record.a=273; 若 record 变量的首地址为 0xC008，则地址 0xC008 中内容及 record.c 的地址分别为。
A.0x00、0xC00D B.0x00、0xC00E
C.0x11、0xC00D D.0x11、0xC00E

参考答案：D。

# 4.5 CISC 和 RISC 的基本概念

## 一、RISC的产生和发展

RISC (Reduced Instruction Set Computer)

CISC (Complex Instruction Set Computer)

80 — 20 规律 —— RISC 技术

典型程序中 80% 的语句仅仅使用处理机中 20% 的指令

执行频度高的简单指令，因复杂指令的存在，执行速度无法提高

？能否用 $20\%$ 的简单指令组合不常用的 $80\%$ 的指令功能

## 二、RISC 的主要特征

选用使用频度较高的一些简单指令，复杂指令的功能由简单指令来组合

指令长度固定、指令格式种类少、寻址方式少

只有 LOAD / STORE 指令访存

CPU 中有多个通用寄存器

采用流水技术一个时钟周期内完成一条指令

采用组合逻辑实现控制器

采用优化的编译程序

## 三、CISC 的主要特征

系统指令 复杂庞大，各种指令使用频度相差大

指令 长度不固定、指令格式种类多、寻址方式多

访存 指令 不受限制

CPU 中设有 专用寄存器

大多数指令需要 多个时钟周期 执行完毕

采用 微程序 控制器

难以用优化编译生成高效的目的代码

## 四、RISC和CISC的比较

1. RISC 更能 充分利用 VLSI 芯片的面积

2. RISC 更能 提高计算机运算速度

指令数、指令格式、寻址方式少，

通用寄存器多，采用组合逻辑，

便于实现 指令流水

3. RISC 便于设计，可降低成本，提高可靠性

4. RISC 有利于编译程序代码优化

5. RISC 不易 实现 指令系统兼容

## 4.6 高级语言程序与机器代码之间的对应

## 4.6.1. 编译器、汇编器和链接器的基本概念

![](images/p07_47d5f5fcd0995e78b768b8a89dbfb7ee7972c0c4477180011d6358afd2ae7256.jpg)

翻译过程可以分为4个阶段，分别对应

预处理，编译，汇编和链接，分别对应于

预处理器，编译器，汇编器和链接器，称为编译系统。

## (1) 预处理阶段。

预处理程序 cpp) 对源程序中以字符 # 开头的命令进行处理，

例如，将#include 命令后面的.h 文件内容嵌入到源程序文件中。

预处理程序的输出结果还是一个源程序文件，以 i 为扩展名。

## (2) 编译阶段。

编译程序(ccl)对预处理后的源程序进行编译，生成一个汇编语言源程序文件，以 s 为扩展名，例如，hello.s 是一个汇编语言程序文件。

## (3) 汇编阶段:

汇编程序(as)对汇编语言源程序进行汇编，生成一个可重定位目标文件(relocatable object file)，以 o 为扩展名，

例如，hello.o 是一个可重定位目标文件。

它是一种二进制文件(binary file)，因为其中的代码已经是机器指令，数据以及其他信息也都是用二进制表示的，所以它是不可读的，即打开显示出来的是乱码。

## (4) 链接阶段:

链接程序(ld)将多个可重定位目标文件和标准库函数合并成为一个可执行目标文件(executable object file)，可执行目标文件简称为可执行文件。

本例中，链接器将 hello.o 和标准库函数 printf 所在的可重定位目标模块 printf.o 进行合并，生成可执行文件 hello。

## (5) 常用汇编指令

统考大纲没有指定具体指令集，但历年统考真题主要考查的是 x86 汇编指令，主要介绍 x86 汇编指令。

## 1.相关寄存器

x86 处理器中有 8 个 32 位的通用寄存器,为了向后兼容,EAX、EBX、ECX 和 EDX 的高两位字节和低两位字节可以独立使用,E 表示 Extended,表示 32 位的寄存器。例如 EAX 的低两位字节称为 AX,

AX 的高低字节又可分别作为两个 8 位奇存器，分别称为 AH 和 AL。

## 主要寄存器及其说明

<table><tr><td colspan="3">16bit 32bit 说明</td></tr><tr><td colspan="3">AX EAX 累加器(Accumulator)</td></tr><tr><td colspan="3">BX EBX 基地址寄存器(Base Register)</td></tr><tr><td colspan="3">CX ECX 计数寄存器(Count Register)</td></tr><tr><td colspan="3">DX EDX 数据寄存器(Data Register)</td></tr><tr><td colspan="3">ESI 变址寄存器(Index Register)</td></tr><tr><td colspan="3">EDI</td></tr><tr><td colspan="3">EBP 堆栈基指针(Base Pointer)</td></tr><tr><td colspan="3">ESP 堆栈顶指针(Stack Pointer)</td></tr></table>

## 2. 汇编指令格式

AT&T 格式和 Intel 格式(统考采用 Intel 格式)

1）在 AT&T 格式中，第一个为源操作数，第一个为目的操作数，方向从左到右。在 Intel 格式中，第一个为目的操作数，第二个为源操作数，方向从右向左。

2) 在 AT&T 格式中, 寄存器需要加前缀"%", 立即数需要加前缀"\$"; 在 Intel 格式中, 寄存器和立即数都不需要加前缀。

3）在内存寻址方面，AT&T格式使用"("和")”，而Intel格式使用["和"]"
mov 指令用于内存和寄存器之间或者寄存器之间移动数据；

lea 指令用于将一个内存地址(而不是其所指的内容)加载到目的寄存器。

<table><tr><td>AT&amp;T 格式</td><td>Intel 格式</td><td>含义</td></tr><tr><td>mov $100, %eax</td><td>mov eax, 100</td><td>100→R[cax]</td></tr><tr><td>mov %eax, %ebx</td><td>mov ebx, eax</td><td>R[cax]→R[cbx]</td></tr><tr><td>mov %eax, (%ebx)</td><td>mov [ebx], eax</td><td>R[cax]→M[R[cbx]]</td></tr><tr><td>mov %eax, -8(%ebp)</td><td>mov [ebp-8], eax</td><td>R[cax]→M[R[cbp]-8]</td></tr><tr><td>lea 8(%edx,%eax,2), %eax</td><td>lea eax, [edx+eax*2+8]</td><td>R[cdx]+R[cax]*2+8→R[cax]</td></tr><tr><td>movl %eax, %ebx</td><td>mov dword ptr ebx, eax</td><td>长度为4字节的R[cax]→R[cbx]</td></tr></table>

## 3. 常用指令

汇编指令通常可分为数据传送指令、算术和逻辑运算指令和控制转移指令。

## mov 指令:

将第二个操作数(寄存器的内容、内存中的内容或常数值)复制到第一个操作数(寄存器或内存)。

mov eax, ebx #将 ebx 值复制到 eax

## push 指令:

将操作数压入内存的栈，常用于函数调用。

ESP 是栈顶，入栈前先将 ESP 值减 4（栈增长方向与内存地址增长方向相反），然后将操作数压入 ESP 指示的地址。push eax # 将 eax 值入栈

pop 指令:

与 push 指令相反，pop 指令执行的是出栈工作，出栈前先将 ESP 指示的地址中的内容出栈，然后将 ESP 值加 4。

add/sub 指令:

sub eax, 10 #eax <- eax - 10

inc/dec 指令:

dec eax

imul 指令：有符号整数乘法指令

imul eax, [var] #eax <- eax \* [var]

idiv 指令：有符号整数除法指令

and/or/xor 指令:

and、or、xor 指令分别是逻辑与、逻辑或、逻辑异或操作指令，用于操作数的位操作，操作结果放在第一个操作数中。

and eax, 00 00 00 0fH

---

<!-- 分块 08: p405-487 -->

新东方在线

#将 eax 中的前 28 位全部置为 0，最后 4 位保持不变

not 指令:

位翻转指令，将操作数中的每一位翻转。

shl/shr 指令:

逻辑移位指令，shl 为逻辑左移，shr 为逻辑右移，第一个操作数表示被操作数，第一个操作数指示移位的位数。

shl eax, 1 #将 eax 值左移 1 位

jmp 指令:

jmp 指令控制 IP，即 PC 转移到 label 所指示的地址(从 label 中取出指令执行)。

jmp begin #转跳到 begin 标记的指令执行

jcondition 指令:

条件转移指令，依据 CPU 状态字中的一系列条件状态转移。CPU 状态字中包括指示最后一个算术运算结果是否为 0，运算结果是否为负数等。

je <label> (jump when equal)

jz <label> (jump when last result was zero)

jne <label> (jump when not equal)

jg <label> (jump when greater than)

jge <label> (jump when greater than or equal to)

jl <label> (jump when less than)

jle <label> (jump when less than or equal to)

cmp 指令:

cmp 指令的功能相当于 sub 指令，用于比较两个操作数的值。不保存操作结果，仅根据运算结果设置 CPU 状态字中的条件码。

cmp dword ptr [var], 10

#将 var 指示的主存地址的 4 字节内容，与 10 比较

jne loop

#若相等则继续顺序执行；否则跳转到 loop 处执行

```txt
call/ret 指令:
```

分别用于实现子程序(过程、的数等)的调用及返回。

```txt
call <label>
ret
```

## 4.6.2、选择结构语句的机器级表示

选择结构语句有 if、if else 等。

编译器通过条件码(标志位)设置指令和各类转移指令来实现程序中的选择结构语句。

条件码描述了最近的算术或逻辑运算操作的属性，可以检测这些寄存器来执行条件分支指令，最常用的条件码有 CF，ZF, SF 和 OF。

```c
int test ( int a , int b )
{
    if (a > b)
    return b;
    else
    return a;
}
```

a 和 b 对应的实参已被压入调用函数的栈帧，它们对应的存储地址分别为 R[ebp]+8、R[ebp]+12 (EBP 指向当前栈帧底部)，返回结果存放在 EAX 中。

```txt
mov eax, dword ptr [ebp+8]
#R [eax] ←M[R[ebp] + 8]，即 R[eax]=a
mov edx, dword ptr [ebp+12]
```

```markdown
#R [edx] ←M [R[ebp] +12]，即 R[edx]=b
```

```txt
cmp eax, edx #比较 a 和 b，根据 a-b 的结果置标志
```

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
jle .L1 #若 $a &lt;= b$ ，则转标记L1处执行
</div>

```txt
mov eax, dword ptr [edx] # R[eax] =b
```

```txt
jmp .L2 #无条件跳转到标记 L2 执行
```

.L1:

```txt
mov eax, dword ptr [eax] #R [eax] = a
```

.L2:

## 4.6.3、循环结构语句的机器级表示

常见的循环结构语句有 while、for 和 do-while。

汇编中没有相应的指令存在，可以用条件测试和跳转指令组合起来实现循环的效果，

大多数编译器将这三种循环结构转换为 do-while 形式产生机器代码。

在循环结构中，通常使用条件转移指令来判断循环条件的结束。

```txt
int sum (int n) {  
    int i;  
    int result = 0;  
    for(i=1; i<=n; i++)  
    result +=i;  
    return result;  
}
```

已知 n 对应的实参已被压入调用函数的栈帧，其对应的存储地址为 R[ebp]+8，过程 sum 中的局部变量 i 和 result 被分别分配到寄存器 EDX 和 EAX 中，返回参数在 EAX 中。

```asm
mov ecx,dword ptr [ebp+8] # R [ecx]=n
mov eax, 0 #result=0
```

mov edx, 1 # i=1

cmp edx, ecx #比较 i 和 n 的大小 i-n

jg .L2 #i>n则跳转到L2

.L1

add eax, edx #result+=i;

add edx, 1 # i++

cmp edx, ecx #比较 i 和 n 的大小 i-n

jle.L1 #i<=n跳转到L1

.L2

## 4.6.4、过程（函数）调用对应的机器级表示

假定过程 P (调用者) 调用过程 Q (被调用者), 过程调用的执行步骤如下:

1) P 将入口参数(实参)放到 Q 能访问到的地方。

2) P 将返回地址在到特定的地方，然后将控制转移到 Q。

3) Q 保存 P 的现场(通用奇存器的内容)，并为自己的非静态局部变量分配空间。

4)执行过程Q。

5) Q 恢复 P 的现场，将返回结果放到 P 能访问到的地方，并释放局部变量所占空间。

6) Q 取出返回地址，将控制转移到 P。

步骤2) 是由 call 指令实现的，

步骤 6) 通过 ret 指令返回到过程 P。

在上述步骤中，需要为入口参数、返回地址、过程 P 的现场、过程 Q 的局部变量、返回结果找到存放空间。

每个过程都有自己的栈区，称为栈帧，

一个栈由若干栈帧，寄存器EBP指示栈帧的起始位置，寄存器ESP指示栈顶，

栈从高地址向低地址增长。

```lisp
int add(int x, int y)
{
    return x + y;
}
int caller () {
    int temp1 = 125;
    int temp2 = 80;
    int sum = add(temp1, temp2);
    return sum;
}
```

过程执行时，ESP 会随着数据的入栈而动态变化，而 EBP 固定不变。

当前栈帧的范围在 EBP 和 ESP 指向的区域之间。

<table><tr><td>...</td><td>高地址</td></tr><tr><td>调用者保存寄存器(必要时)</td><td>调用过程栈帧</td></tr><tr><td>参数n</td><td></td></tr><tr><td>...</td><td></td></tr><tr><td>参数1</td><td></td></tr><tr><td>返回地址</td><td></td></tr><tr><td>...</td><td></td></tr><tr><td>...</td><td></td></tr></table>

![](images/p08_b1966f453815bfcb950e962b45bf31f3e6b2b822dca4f400f0febe12793e7de8.jpg)

<table><tr><td>...</td><td>高地址</td></tr><tr><td>调用者保存寄存器(必要时)</td><td>调用过程栈帧</td></tr><tr><td>参数n</td><td></td></tr><tr><td>...</td><td></td></tr><tr><td>参数1</td><td></td></tr><tr><td>返回地址</td><td></td></tr><tr><td>...</td><td></td></tr><tr><td>...</td><td></td></tr></table>

```txt
caller 过程
caller:
push ebp
mov ebp, esp
```

![](images/p08_e9ab129a7236f7dd3a72a51408663aa7b925b3f08d2063bf1ed22983e01b5c9d.jpg)

## 新东方在线

sub esp,24

mov [ebp-12], 125

mov [ebp-8], 80

mov eax, dword ptr [ebp-8]

mov [esp+4], eax

mov eax, dword ptr [ebp-12]

mov [esp], eax

call add

mov [ebp-4],eax

mov eax, dword ptr [ebp-4]

leave

ret

add 过程对应的汇编代码如下所示:

push ebp

mov ebp, esp

mov eax,dword ptr [ebp+12]

mov edx,dword ptr [ebp+8]

lea eax, [edx+eax]

pop ebp

ret

一个过程对应的机器级代码都有三个部分:

准备阶段、过程体和结束阶段

第 5 行 lea 指令执行加法运算 R[edx] + R[eax] = x + y

push rbp

caller（）另一版本

mov rbp, rsp

sub rsp, 16

mov DWORD PTR [rbp-4], 125

mov DWORD PTR [rbp-8], 80

mov edx, DWORD PTR [rbp-8]

mov eax, DWORD PTR [rbp-4]

mov esi, edx

mov edi, eax

call add

mov DWORD PTR [rbp-12], eax

mov eax, DWORD PTR [rbp-12]

leave

ret

add ()

push rbp

mov rbp, rsp

mov DWORD PTR [rbp-4], edi

mov DWORD PTR [rbp-8], esi

mov edx, DWORD PTR [rbp-4]

mov eax, DWORD PTR [rbp-8]

add eax, edx

pop rbp

ret

【例】下列关于 RISC 的叙述中，错误的是
A: RISC 普遍采用微程序控制器
B: RISC 大多数指令在一个时钟周期内完成
C: RISC 的内部通用寄存器数量相对 CISC 多
D: RISC 的指令数、寻址方式和指令格式种类相对 CISC 少

参考答案：A

## 本章总结

1、寻址方式必考  
2、结合高级程序语言  
3、结合指令集  
4、构造指令集

## 五、中央处理器（CPU）

（一）CPU的功能和基本结构

（二）指令执行过程

（三）数据通路的功能和基本结构

（四）控制器的功能和工作原理

（五）异常和中断机制

1. 异常和中断的基本概念

2. 异常和中断的分类

3. 异常和中断的检测与响应

（六）指令流水线

1. 指令流水线的基本概念

2.指令流水线的基本实现

3. 结构冒险、数据冒险和控制冒险的处理

4.超标量和动态流水线的基本概念

（七）多处理器的基本概念

1.SISD、SIMD、MIMD、向量处理器的基本概念

2. 硬件多线程的基本概念

3. 多核（multi-core）处理器的基本概念

4. 共享内存多处理器（SMP）的基本概念

## 5.1 CPU 的功能和基本结构

## 一、CPU的功能

## 1. 控制器的功能

取指令 指令控制分析指令 操作控制执行指令，发出各种操作命令 时间控制

控制程序输入及结果的输出 处理中断

总线管理 数据加工

处理异常情况和特殊请求

## 2. 运算器的功能

实现算术运算和逻辑运算

## 二、CPU结构框图

## 1. CPU 与系统总线

指令控制 PC IR

操作控制 CU 时序电路

时间控制

数据加工 ALU 寄存器

处理中断 中断系统

![](images/p08_de2e1c1df4f69de1694c2efb0ebb8eaa810ccaac98b08e97f5aab5ab77be2e75.jpg)

## 2. CPU 的内部结构

![](images/p08_5b2bd0d2478caf3396160cd6d91026c0a757ce82d69b228f2c9da97b4f4adfc1.jpg)

## 三、CPU的寄存器

1. 用户可见寄存器

(1) 通用寄存器 存放操作数
可作 某种寻址方式所需的 专用寄存器

(2) 数据寄存器 存放操作数（满足各种数据类型）
两个寄存器拼接存放双倍字长数据

(3) 地址寄存器 存放地址，其位数应满足最大的地址范围
用于特殊的寻址方式 段基值 栈指针

(4) 条件码寄存器 存放条件码，可作程序分支的依据如正、负、零、溢出、进位等

2. 控制和状态寄存器

(1) 控制寄存器
PC MAR M MDR IR

控制CPU操作其中MAR、MDR、IR 用户不可见PC 用户可见

(2) 状态寄存器
状态寄存器 存放条件码
PSW 寄存器 存放程序状态字

CPU的主要寄存器程序计数器PC(Programming Counter)

1、用来存放正在执行的指令的地址或接着将要执行的下一条指令的地址

2、顺序执行时，每执行一条指令，PC的值应加1

3、转移类指令将转移目标地址送往PC，可实现程序转移

指令寄存器 IR(Instruction Register)

1、用来存放从存储器中取出的待执行的指令

2、在执行该指令的过程中，指令寄存器的内容不允许发生变化，以保证实现指令的全部功能

CPU的主要寄存器

程序状态字寄存器（PSW）

<table><tr><td></td><td>N</td><td>Z</td><td>V</td><td>P</td><td>C</td></tr><tr><td>0</td><td>非负</td><td>非零</td><td>无溢出</td><td>奇数个1</td><td>无进位</td></tr><tr><td>1</td><td>负数</td><td>零</td><td>溢出</td><td>偶数个1</td><td>有进位</td></tr></table>

指令译码器 ID(Instruction Decoder)

1、指令中的操作码经译码后才能识别出是一条怎样的指令

2、译码器经过对指令进行分析和解释，产生相应的控制信号

## 地址形成部件

1、根据指令的不同寻址方式，用来形成操作数的有效地址

2、指令流向的控制，即下条指令地址的形成控制

## 时序产生器

1、机器周期、工作节拍、脉冲及启停控制线路

2、由脉冲源产生一定频率的脉冲信号作为整个机器的时钟脉冲

## 微操作信号发生器

1、根据指令部件提供的操作信号、时序部件提供的时序信号、被控制功能部件所反馈的状态及条件综合形成真正控制各部件工作的微操作信号

## 5.2 指令执行的过程

指令周期：指取指令、分析指令到执行完该指令所需的全部时间

机器周期：通常把一条指令周期划分为若干个机器周期，每个机器周期完成一个基本操作

不同的指令，可能包含不同数目的机器周期

时钟周期：在一个机器周期内，要完成若干个微操作，因而需要分为若干个时间段，称为节拍，节拍的宽度取决于 CPU 完成一次基本的微操作的时间

## 一、指令周期的基本概念

## 1. 指令周期

取出并执行一条指令所需的全部时间

完成一条指令 $\left\{\begin{array}{l} 取指、分析 取指周期  \\  执行 执行周期 \end{array}\right.$

![](images/p08_f02014053c4ff36af67e9a4d175ef0fbe3ac9db61386c87f319ad654a56ed44c.jpg)

2. 每条指令的指令周期不同

![](images/p08_71505fb8613b7352e9a3b0d75e3789f91882713fc06dc99ab8a66f47034ee563.jpg)

![](images/p08_b769cca495a16a6098b991104ec9da134078e66cb34152f32aedb271db3854c4.jpg)

3. 具有间接寻址的指令周期

![](images/p08_570b002c2a8069256d7408b0c65d21769c815a3ccbaaa223af8842406b9cc695.jpg)

4. 带有中断周期的指令周期

![](images/p08_54fc861fcb3a016590dab7462fc17d9df7b01964818c5eb8f29716195bf41418.jpg)

5. 指令周期流程

![](images/p08_e47d5c98537d93a7713ae7d585c3db0fc50896fb6de039909570f5dd6c317b06.jpg)

6. CPU 工作周期的标志

CPU 访存有四种性质

取指令 取指周期

取 地址 间址周期 CPU 的

取 操作数 执行周期 4 个工作周期

![](images/p08_adfe9f491e45e64f4cd0163fcb75fed6c69e9a91c63e56759eb6a5ed7c74b241.jpg)

## 二、指令周期的数据流

## 1. 取指周期数据流

![](images/p08_07752b6f3ed7fef4d0d6b378f6d2babc178594265b70e7305eba3ce51e7ccaed.jpg)

## 2. 间址周期数据流

![](images/p08_30756c07fe7495a2599633cb1bf054302152eb7e95d75c7dc5aa6f5f0e17653f.jpg)

## 3. 执行周期数据流

不同指令的执行周期数据流不同

## 4. 中断周期数据流

![](images/p08_56bdbd521e43c3c5ed8b8b0a967babe254d2b1b87bce42453df15217cdf0def6.jpg)  
5.3 数据通路的功能和基本结构

指令执行过程中，数据所经过的路径，包括路径中的部件。

指令的执行部件。

MIPS 计算机系统

TEC-2008 计算机系统

TH-FPGA 计算机系统

操作命令的分析

完成一条指令分4个工作周期

取指周期
间址周期
执行周期
中断周期

## 一、取指周期

$\mathrm{PC}\rightarrow \mathrm{MAR}\rightarrow$ 地址线 $1\rightarrow \mathrm{R}$ $\mathrm{M}(\mathrm{MAR})\rightarrow \mathrm{MDR}$

![](images/p08_bdaef657b0fe383c297443be085ad8b5d31d25e37477dd2c7fb902800adc58a9.jpg)

OP (IR) $\rightarrow$ CU

(PC) + 1 → PC

## 二、间址周期

指令形式地址 $\rightarrow$ MAR  
Ad(IR) $\rightarrow$ MAR $1\to R$ M(MAR) $\rightarrow$ MDR  
MDR $\rightarrow$ Ad(IR)  
可省略

![](images/p08_20e19104cbe6cf244d4774f343859dae97957e0a3bbdf51ed7fa9ace1d2844cb.jpg)

## 三、执行周期

1. 非访存指令

(1) CLA 清 A 0→ACC

(2) COM 取反 $\overline{ACC} \rightarrow ACC$

(3) SHR 算术右移 $\mathrm{R}(\mathrm{ACC})\rightarrow \mathrm{L}(\mathrm{ACC}),\quad \mathrm{ACC}_{\mathrm{n - 1}}\rightarrow \mathrm{ACC}_{\mathrm{n}}$

(4) CSL 循环左移 $\mathrm{L(ACC)}\rightarrow \mathrm{R(ACC)},\quad \mathrm{ACC}_0\to \mathrm{ACC}_n$

(5) STP 停机指令 0→G

2. 访存指令

(1) 加法指令 ADD X
Ad(IR) → MAR
1→R
M(MAR) → MDR
(ACC) + (MDR) → ACC新东方在线

(2) 存数指令 STA X
Ad(IR)→MAR
1→W
ACC→MDR
MDR→M(MAR)

(3) 取数指令 LDA X
Ad (IR) → MAR
1→R
M (MAR) → MDR
MDR→ACC

3. 转移指令

(1) 无条件转 JMP X
Ad (IR) → PC

(2) 条件转移 BAN X （负则转） $A_{0} \cdot Ad(IR) + \overline{A}_{0}(PC) \rightarrow PC$

4. 三类指令的指令周期

![](images/p08_46529bc2afe405f008856dfa8d708b86ed2c69c7db7afa125d9c1ab5a497e2a6.jpg)

间接访存 指令周期 取指周期 间址周期 执行周期

间接转移 指令周期 取指周期 间址周期 执行周期

## 二、控制信号举例

1. 不采用 CPU 内部总线的方式

以ADD@X 为例

![](images/p08_a07cebefcfe94d221bb4f3ee4948571ae6086eacfc1cd6bef2467bfb7029a8da.jpg)

ADD@X 间址周期

![](images/p08_a7315d9cb161a3767f5407211459e9c86c9c422b36eea9d5f83befcf1016bfc5.jpg)

ADD @ X 执行周期

![](images/p08_62c09838772f2d11432eb39974c55eddb2d1a2f7f5d2e7e7a4b6b8f9921a839c.jpg)

2. 采用 CPU 内部总线方式

(1) ADD @ X 取指周期

$\mathrm{PC}\rightarrow \mathrm{MAR}\rightarrow$ 地址线

$PC_{0} MAR_{i}$

CU 发读命令 1→R

数据线 $\rightarrow$ MDR

MDR $\rightarrow$ IR

MDR0 IRi

OP (IR) → CU

(PC) + 1→PC

![](images/p08_f729c1151c47fa7e148f183f02723a25c8848812069a99bca0142ad1b3cfc389.jpg)

(2) ADD @ X 间址周期

形式地址 MAR

MDR → MAR→地址线

$MDR_{0}$ $MAR_{i}$

1 → R

数据线 $\rightarrow$ MDR

新东方在线

$$
\mathrm{MDR} \rightarrow \mathrm{IR}
$$

$\mathrm{MDR_0}$ $\mathrm{IR_i}$

有效地址 $\rightarrow$ Ad（IR）

(3) ADD @ X 执行周期

$$
\mathrm{MDR} _ {\mathrm{O}} \quad \mathrm{MAR} _ {\mathrm{i}}
$$

$$
1 \rightarrow \mathrm{R}
$$

$$
\text {   数据线   } \rightarrow \mathrm{MDR}
$$

$$
\mathrm{MDR} \rightarrow \mathrm{Y} \rightarrow \mathrm{ALU}
$$

$$
\mathrm{MDR} _ {0} \quad \mathrm{Y} _ {\mathrm{i}}
$$

$$
\mathrm{AC} \rightarrow \mathrm{ALU}
$$

$$
\mathrm{AC} _ {\mathrm{O}} \quad \mathrm{ALU} _ {\mathrm{i}}
$$

$$
(\mathrm{AC}) + (\mathrm{Y}) \quad \rightarrow \quad \mathrm{Z}
$$

$$
\mathrm{Z} \rightarrow \mathrm{AC}
$$

$$
\mathrm {Z_ {0} \qquad AC_ {i}}
$$

由一个模型机来介绍指令周期概念

![](images/p08_b451f4d07b9751ba711eea44af9d16b8614571f5dd107c62ac26321366c3855e.jpg)

## 新东方在线

数据总线DBUS  
![](images/p08_a54c80fb1a341ca9fab571a7f2453ee07d09da4be61453037a031dea2095f063.jpg)

MOV指令的指令周期

取指周期

执行周期

![](images/p08_b4b855b0e3dbbff9abccea24f18499df6d5889a883ab29b71bb2c46fac67b56d.jpg)

数据总线DBUS

<table><tr><td colspan="2"><img src="images/p08_09d5c28a8277fa03b4c502f7eeb70a292139c3fd399b88934329cda866e086e7.jpg"/></td></tr><tr><td>新規共性NDTC</td><td>指本共線IRTK</td></tr><tr><td colspan="2"><img src="images/p08_12709d5bc3c47b64de4cc605af9775ff48c27f760d2a9da84c5c8b9507113956.jpg"/></td></tr></table>

## 新东方在线

LAD 指令的指令周期

取指周期

执行周期

![](images/p08_2674ed3d15a5c5fa5668b4af7237f70b07739b6f9ea01f8113199229b0f800ab.jpg)

LAD 指令的指令周期

![](images/p08_ca1c2f2e6ffc2e9f0390259f3a4b66618b2bea7f4eaeee7bafa5fda4795ea129.jpg)

![](images/p08_7d5d6c54d66e79d82b1a2e8d4543ff1b960d0a086e489ceba08137fa70acd8c7.jpg)

![](images/p08_49d8ef4a600791cbdec31a4b82452fc16f9848dfee630337b482a794d539ec15.jpg)

![](images/p08_6d19934e3f68887e1ee7ba4f9d436146440d2ea8fba5e1275d601e9c53a844c8.jpg)

指令总线

![](images/p08_095071bbab327bbb5ec99c213ca5a5fb32d0ced66bd2453bf56a6831ded0da5e.jpg)

![](images/p08_318166cc186e728ecd4186aff0797636a065fd4748ecc9c865a637b7476cc5fb.jpg)

![](images/p08_4bf26235afdf6e0df7ce89d91894316e5621055317bb0f09cb2777e05f7b9f59.jpg)

用方框图语言表示指令周期

引入目的主要是为了教学目的（控制器设计）

方法：

指令系统设计（模型机的五指令系统）

方框——按CPU周期

方框内内容——数据通路操作或控制操作

菱形符号——判别或测试

\~——公操作，即一条指令执行完毕以后的一些操作，如中断处理，DMA 处理等（取指令也可认为是公操作）

方框图表示指令周期

![](images/p08_9ef95687eaab276b8b8e3442e8b0ad0e9526b07dbadf8e1aca4bc653993aa06f.jpg)

# 5.4 控制器的功能和工作原理

## 一、控制单元的外特性

![](images/p08_786584cf91f55cdded29c433c8afdebc6a23d78d7f2b96de7841595f0c4c3f8e.jpg)

1. 输入信号

(1) 时钟

CU 受标志控制

一个时钟脉冲

发一个操作命令或一组需同时执行的操作命令

(2) 指令寄存器 $\mathrm{OP}(\mathrm{IR}) \rightarrow \mathrm{CU}$

控制信号 与操作码有关

(3) 标志

CU 受时钟控制

(4) 外来信号

如 INTR 中断请求
HRQ 总线请求

2. 输出信号

(1) CPU 内的各种控制信号

$$
\mathrm{R} _ {i} \rightarrow \mathrm{R} _ {j}
$$

(PC) + 1 → PC

ALU +、一、与、或……

(2) 送至控制总线的信号

$\overline{\mathrm{MREQ}}$ 访存控制信号

$\overline{\mathrm{IO}} / \mathrm{M}$ 访IO/存储器的控制信号

$\overline{\mathbf{RD}}$ 读命令

$\overline{\mathbf{WR}}$ 写命令

INTA 中断响应信号

HLDA 总线响应信号

## 二、多级时序系统

1. 机器周期

(1) 机器周期的概念

所有指令执行过程中的一个基准时间

(2) 确定机器周期需考虑的因素

每条指令的执行 步骤

每一步骤 所需的 时间

(3) 基准时间的确定

以完成 最复杂 指令功能的时间 为准

以访问一次存储器的时间为基准

若指令字长 $=$ 存储字长

取指周期 $=$ 机器周期

2. 时钟周期（节拍、状态）

一个机器周期内可完成若干个微操作

每个微操作需一定的时间

将一个机器周期分成若干个时间相等的时间段（节拍、状态、时钟周期）

时钟周期是控制计算机操作的最小单位时间用时钟周期控制产生一个或几个微操作命令

![](images/p08_d6134fdf56c3eea6fa13b4ddb3362af7a5d3ad323bb196d14e39debdb289366c.jpg)

3. 多级时序系统
机器周期、节拍（状态）组成多级时序系统
一个指令周期包含若干个机器周期
一个机器周期包含若干个时钟周期

![](images/p08_dc3d34e56b6b5464ccb1e1f1beed48f67069e5834f2487a960c3dfb696798641.jpg)

4. 机器速度与机器主频的关系
机器的主频 f 越快机器的速度也越快
在机器周期所含时钟周期数相同的前提下，
两机 平均指令执行速度之比 等于 两机主频之比

$$
\frac {\mathrm{MIPS} _ {1}}{\mathrm{MIPS} _ {2}} = \frac {f _ {1}}{f _ {2}}
$$

机器速度不仅与主频有关，还与机器周期中所含时钟周期（主频的倒数）数以及指令周期中所含的机器周期数有关

## 三、控制方式

产生不同微操作命令序列所用的时序控制方式

1. 同步控制方式

任一微操作均由统一基准时标的时序信号控制

![](images/p08_22844173d59741132b347f70910126c74367c093cb7b18d4c57caa4072da0576.jpg)

(1) 采用定长的机器周期

以最长的微操作序列和最繁的微操作作为标准机器周期内节拍数相同

(2) 采用不定长的机器周期

机器周期内节拍数不等

![](images/p08_f11d1d433f0ae421d68b2748eb787fdbbd1cddd420223e423235c068e3d57c99.jpg)

(3) 采用中央控制和局部控制相结合的方法

![](images/p08_81cb81a188a5ef5afc650b7ec165e43dc841d7fa2df3f6711dd8ff4e1c119626.jpg)

## 组合逻辑设计

## 一、组合逻辑控制单元框图

1. CU 外特性

![](images/p08_785d816d79414312e3b8dc8f71a38997ee7abfe060dc803d4d58c2b0fce047a6.jpg)

## 2.节拍信号

![](images/p08_b4f51b411c864925710ee6877bdb53c69f30ebc61bd90419da3ebbcf236ce53c.jpg)

## 二、微操作的节拍安排

采用同步控制方式

一个机器周期内有 3 个节拍（时钟周期）

CPU 内部结构采用非总线方式

![](images/p08_bd0dac66525cad302abfc525041ff239222e18ee8fb6eab1ba66ecaf699b99ff.jpg)

1. 安排微操作时序的原则

原则一 微操作的先后顺序不得随意更改

原则二 被控对象不同的微操作
尽量安排在一个节拍 内完成

原则三 占用时间较短的微操作
尽量安排在一个节拍内完成
并允许有先后顺序

2. 取指周期微操作的节拍安排

$$
\begin{array}{c c c c}T _ {0}&\text {PC}&\rightarrow&\text {MAR}\\&1&\rightarrow&\text {R}\end{array}
$$

$T_{1}$ M(MAR) $\rightarrow$ MDR 原则二 $(\mathrm{PC}) + 1\rightarrow \mathrm{PC}$

$$
T _ {2} \quad \mathrm{MDR} \rightarrow \quad \mathrm{IR}
$$

$$
\mathrm{OP} (\mathrm{IR}) \rightarrow \mathrm{ID}
$$

3. 间址周期微操作的节拍安排 $T_{0}$ Ad(IR) → MAR
1 → R

$T_{1}$ M (MAR) $\rightarrow$ MDR $T_{2}$ MDR $\rightarrow$ Ad (IR)

4. 执行周期微操作的节拍安排

① CLA $T_{0}$ $T_{1}$ $T_{2}$ $0 \rightarrow AC$

② COM $T_{0}$ $T_{1}$ $T_{2} \overline{AC} \rightarrow \overline{AC}$

③ SHR $T_{0}$ $T_{1}$ $T_{2}$ L (AC) → R (AC) $AC_{0} \rightarrow AC_{0}$

④ CSL $T_{0}$ $T_{1}$ $T_{2}$ R (AC) → L (AC) $AC_{0} \rightarrow AC_{n}$

⑤ STP $T_{0}$ $T_{1}$ $T_{2}$ $0 \rightarrow G$

⑥ ADD X $T_{0}$ Ad(IR) → MAR 1 → R $T_{1}$ M(MAR) → MDR $T_{2}$ $(AC)+(MDR)$ → AC

$$
\begin{array}{c c c c c}\text {⑦ STA}&X&T _ {0}&\quad \operatorname{Ad} (\operatorname{IR}) \rightarrow \operatorname{MAR} 1 \rightarrow W\\&&T _ {1}&\quad \operatorname{AC} \rightarrow \operatorname{MDR}\\&&T _ {2}&\quad \operatorname{MDR} \rightarrow \operatorname{M} (\operatorname{MAR})\end{array}
$$

$$
\begin{array}{r l r l}\text {⑧ LDA}&\mathrm{X} T _ {0}&&\mathrm{Ad(IR)} \rightarrow \mathrm{MAR} 1 \rightarrow \mathrm{R}\\&T _ {1}&&\mathrm{M(MAR)} \rightarrow \mathrm{MDR}\\&T _ {2}&&\mathrm{MDR} \rightarrow \mathrm{AC}\end{array}
$$

$$
\begin{array}{c c c c c}\text {⑨}&\mathrm{JMP}&\mathrm{X}&T _ {0}\\&&&T _ {1}\\&&&T _ {2}&\operatorname{Ad} (\operatorname{IR}) \quad \rightarrow \quad \operatorname{PC}\end{array}
$$

⑩ BAN X $T_{0}$

有条件转移 $T_{1}$

BNE

$$
T _ {2} \quad \mathrm{A} _ {0} \cdot \mathrm{Ad} (\overline {{\mathrm{IR}}}) + \mathrm{A} _ {0} \cdot \mathrm{PC} \rightarrow \quad \mathrm{PC}
$$

## 5. 中断周期微操作的节拍安排

$T_{0}$ 0 → MAR 1 → W 硬件关中断

$$
\mathrm{T} _ {1} \quad \mathrm{PC} \rightarrow \mathrm{MDR}
$$

中断隐指令完成

## 三、组合逻辑设计步骤

1. 列出操作时间表

<table><tr><td>工作周期标记</td><td>节拍</td><td>状态条件</td><td>微操作命令信号</td><td>CLA</td><td>COM</td><td>ADD</td><td>STA</td><td>LDA</td><td>JMP</td></tr><tr><td rowspan="8">FE取指</td><td rowspan="2"> $T_0$ </td><td rowspan="2"></td><td>PC → MAR</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>1→R</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td rowspan="2"> $T_1$ </td><td rowspan="2"></td><td>M(MAR) → MDR</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>(PC) +1→PC</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td rowspan="4"> $T_2$ </td><td rowspan="2"></td><td>MDR→IR</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>OP(IR) → ID</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>I</td><td>1→IND</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>I</td><td>1 EX</td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

间址特征

<table><tr><td>工作周期标记</td><td>节拍</td><td>状态条件</td><td>微操作命令信号</td><td>CLA</td><td>COM</td><td>ADD</td><td>STA</td><td>LDA</td><td>JMP</td></tr><tr><td rowspan="5">IND间址</td><td rowspan="2"> $T_0$ </td><td rowspan="2"></td><td>Ad (IR) → MAR</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>1 → R</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td> $T_1$ </td><td></td><td>M(MAR) →MDR</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td rowspan="2"> $T_2$ </td><td></td><td>MDR → Ad (IR)</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>IND</td><td>1 → EX</td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

间址周期标志

<table><tr><td>工作周期标记</td><td>节拍</td><td>状态条件</td><td>微操作命令信号</td><td>CLA</td><td>COM</td><td>ADD</td><td>STA</td><td>LDA</td><td>JMP</td></tr><tr><td rowspan="9">EX执行</td><td rowspan="3"> $T_0$ </td><td rowspan="3"></td><td>Ad (IR) → MAR</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>1 → R</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>1 → W</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td rowspan="2"> $T_1$ </td><td rowspan="2"></td><td>M(MAR) → MDR</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>AC → MDR</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td rowspan="4"> $T_2$ </td><td rowspan="4"></td><td>(AC)+(MDR) → AC</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>MDR → M(MAR)</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>MDR → AC</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>0 → AC</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td rowspan="8">FE取指</td><td rowspan="2"> $T_0$ </td><td rowspan="2"></td><td>PC → MAR</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>1 → R</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td rowspan="2"> $T_1$ </td><td rowspan="2"></td><td>M(MAR) → MDR</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>(PC) +1 → PC</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td rowspan="4"> $T_2$ </td><td rowspan="2"></td><td>MDR → IR</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>OP(IR) → ID</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>I</td><td>1 → IND</td><td></td><td></td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>T</td><td>1 → EX</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr></table>

<table><tr><td>工作周期标记</td><td>节拍</td><td>状态条件</td><td>微操作命令信号</td><td>CLA</td><td>COM</td><td>ADD</td><td>STA</td><td>LDA</td><td>JMP</td></tr><tr><td rowspan="5">IND间址</td><td rowspan="2"> ${T}_{0}$ </td><td rowspan="2"></td><td>Ad (IR) → MAR</td><td></td><td></td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td> $1 \rightarrow R$ </td><td></td><td></td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td> ${T}_{1}$ </td><td></td><td>M(MAR) → MDR</td><td></td><td></td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td rowspan="2"> ${T}_{2}$ </td><td></td><td>MDR → Ad (IR)</td><td></td><td></td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>IND</td><td> $1 \rightarrow$  EX</td><td></td><td></td><td>1</td><td>1</td><td>1</td><td>1</td></tr></table>

<table><tr><td>工作周期标记</td><td>节拍</td><td>状态条件</td><td>微操作命令信号</td><td>CLA</td><td>COM</td><td>ADD</td><td>STA</td><td>LDA</td><td>JMP</td></tr><tr><td rowspan="9">EX执行</td><td rowspan="3"> $T_0$ </td><td rowspan="3"></td><td>Ad (IR)→MAR</td><td></td><td></td><td>1</td><td>1</td><td>1</td><td></td></tr><tr><td>1→R</td><td></td><td></td><td>1</td><td></td><td>1</td><td></td></tr><tr><td>1→W</td><td></td><td></td><td></td><td>1</td><td></td><td></td></tr><tr><td rowspan="2"> $T_1$ </td><td rowspan="2"></td><td>M(MAR)→MDR</td><td></td><td></td><td>1</td><td></td><td>1</td><td></td></tr><tr><td>AC→MDR</td><td></td><td></td><td></td><td>1</td><td></td><td></td></tr><tr><td rowspan="4"> $T_2$ </td><td rowspan="4"></td><td>(AC)+(MDR)→AC</td><td></td><td></td><td>1</td><td></td><td></td><td></td></tr><tr><td>MDR→M(MAR)</td><td></td><td></td><td></td><td>1</td><td></td><td></td></tr><tr><td>MDR→AC</td><td></td><td></td><td></td><td></td><td>1</td><td></td></tr><tr><td>0→AC</td><td>1</td><td></td><td></td><td></td><td></td><td></td></tr></table>

2. 写出微操作命令的最简表达式

$$
\begin{array}{r l}&\mathrm{M(MAR)} \quad \rightarrow \quad \mathrm{MDR}\\&= \mathrm{FE} \cdot T _ {1} + \mathrm{IND} \cdot T _ {1} (\mathrm{ADD} + \mathrm{STA} + \mathrm{LDA} + \mathrm{JMP} + \mathrm{BAN})\\&\qquad + \mathrm{EX} \cdot T _ {1} (\mathrm{ADD} + \mathrm{LDA})\\&= T _ {1} \{\mathrm{FE} + \mathrm{IND} (\mathrm{ADD} + \mathrm{STA} + \mathrm{LDA} + \mathrm{JMP} + \mathrm{BAN})\\&\qquad + \mathrm{EX} (\mathrm{ADD} + \mathrm{LDA}) \}\end{array}
$$

## 3. 画出逻辑图

![](images/p08_154ee17a358a8c86dc914ab43c125748af23530ac4a5de5e5af0afbe41bc5e5e.jpg)

## 特点：

思路清晰，简单明了

☆ 庞杂，调试困难，修改困难

◇ 速度快（RISC）

## 微程序设计

## 一、微程序设计思想的产生

1951 英国剑桥大学教授 Wilkes

![](images/p08_7c775302f8e9d34c9edbd861bcb5bc09d39c0b200da6f7168f7386545c6d058c.jpg)

一条机器指令对应一个微程序 存入 ROM
存储逻辑

## 1、微命令：

控制部件向执行部件发出的各种控制命令叫作微命令，它是构成控制序列的最小单位。

例如：打开或关闭某个控制门的电位信号、某个寄存器的打入脉冲等。

微命令是控制计算机各部件完成某个基本微操作的命令。

## 2、微操作：是微命令的操作过程。

微命令和微操作是一一对应的。

微命令是微操作的控制信号

微操作是微命令的操作过程。

微操作是执行部件中最基本的操作

## 微操作命令

由于数据通路的结构关系，微操作可分为相容的和互斥的两种：

1、互斥的微操作，

是指不能同时或不能在同一个节拍内并行执行的微操作。

可以编码表示。

## 2、相容的微操作，

是指能够同时或在同一个节拍内并行执行的微操作。

必须各占一位

## 3、微指令：

把在同一 CPU 周期内并行执行的微操作控制信息，存储在控制存储器里，称为一条微指令。

一条微指令通常至少包含两大部分信息：

1）操作控制字段，又称微操作码字段，用以产生某一步操作所需的各个微操作控制信号。

![](images/p08_bfea1ef83cfbf1f297c2f4744818847b9da09ea73a908c9c8e346acfcdad4ebd.jpg)

2）顺序控制字段，又称微地址码字段，用以控制产生下一条要执行的微指令地址。

## 4、微程序

一系列微指令的有序集合就是微程序。

一段微程序对应一条机器指令。

## 二、微程序控制单元框图及工作原理

## 1. 机器指令对应的微程序

中断周期微程序

对应LDA操作的微程序

对应STA操作的微程序

2. 微程序控制单元的基本框图

![](images/p08_e39274a5a6100c5798e1420cbeba6627ed5b1ebfe2cb0b27149baeb1f4b68e24.jpg)

控制存储器( $\mu$ CM)。

存放微程序。只读特性

微指令周期：

读出一条微指令并执行微指令的时间总和。

微指令寄存器( $\mu$ IR) CMDR + CMAR

分为两部分：

## - 微地址寄存器(μMAR)和微命令寄存器

微地址寄存器存放将要访问的下一条微指令地址

微命令寄存器存放一条微指令（包括操作控制字段和判别测试字段）

地址转移逻辑

如果微程序不出现分支：

下一条微指令地址直接由微地址寄存器给出

如果微程序出现分支:

通过判别测试字段 P 和执行部件的 “状态条件” 反馈信息，修改微地址寄存器内容。

## 二、微程序控制单元框图及工作原理

<table><tr><td>M</td><td></td><td>M+1</td></tr><tr><td>M+1</td><td></td><td>M+2</td></tr><tr><td rowspan="3">M+2</td><td></td><td> $\times \times \times$ </td></tr><tr><td colspan="2"> $\vdots$ 转执行周期微程序</td></tr><tr><td colspan="2"> $\vdots$ 转取指周期微程序</td></tr><tr><td>P</td><td></td><td>P+1</td></tr><tr><td>P+1</td><td></td><td>P+2</td></tr><tr><td>P+2</td><td></td><td>M</td></tr><tr><td>K</td><td></td><td>K+1</td></tr><tr><td>K+1</td><td></td><td>K+2</td></tr><tr><td rowspan="2">K+2</td><td></td><td>M</td></tr><tr><td colspan="2"> $\vdots$ </td></tr></table>

![](images/p08_61030a47ef24d5e6700601729208633322cf1bc7f59b811f76a82a4b072dced2.jpg)

取指周期 微程序

间址周期 微程序

中断周期 微程序

对应LDA操作的微程序

对应STA操作的微程序

![](images/p08_dfff0669f6f0528a439827349e1e4ee327202d2c49ef9387d1aa981d8720ffd2.jpg)

(1) 取指阶段 执行取指微程序

$$
\mathrm{M} \rightarrow \mathrm{CMAR}
$$

$$
\mathrm{CM} (\mathrm{CMAR}) \rightarrow \mathrm{CMDR}
$$

![](images/p08_91483898c25a6991f2989e9ea5668faf2288ebb08463abda0d09f1a6c062e6ad.jpg)

由CMDR发命令

形成下条微指令地址 $\mathbf{M} + 1$

$$
\operatorname{Ad} (\text { CMDR }) \rightarrow \text { CMAR }
$$

$$
\begin{array}{c}\text {(PC) + 1} \rightarrow \text {PC}\\M (\text {MAR}) \rightarrow \text {MDR}\\\uparrow\\M + 1 \boxed {0 1 0 0 \dots 1 0} \boxed {M + 2}\end{array}
$$

$$
\mathrm{CM} (\mathrm{CMAR}) \rightarrow \mathrm{CMDR}
$$

由CMDR发命令

形成下条微指令地址 M+2

$$
\operatorname{Ad} (\text { CMDR }) \rightarrow \text { CMAR }
$$

$$
\begin{array}{c}\text {MDR} \rightarrow \text {IR}\\\uparrow\\\text {M + 2} \boxed {0 0 1 0 0 \dots 0 0} \times \times \times\end{array}
$$

$$
\mathrm{CM} (\mathrm{CMAR}) \rightarrow \mathrm{CMDR}
$$

由CMDR发命令

(2) 执行阶段

$$
(P \longrightarrow C M A R)
$$

OP (IR) → 微地址形成部件 → CMAR

$$
\begin{array}{c c c c c} \text {Ad (IR)} \xrightarrow {} & \text {MAR} & & 1 \xrightarrow {} & \text {R} \\ \text {P} & 0 0 0 1 & \dots & 0 0 1 & \text {P+1} \end{array}
$$

$$
\mathrm{CM} (\mathrm{CMAR}) \rightarrow \mathrm{CMDR}
$$

由CMDR发命令

形成下条微指令地址 $\mathbf{P} + 1$

$$
\operatorname{Ad} (\text { CMDR }) \rightarrow \text { CMAR }
$$

$$
\mathrm{CM} (\mathrm{CMAR}) \rightarrow \mathrm{CMDR}
$$

![](images/p08_35f557965c95cc891847bbf092731f84723bc62417041ee19c14d548a8bb3bee.jpg)

由CMDR发命令

形成下条微指令地址 $\mathbf{P} + 2$

$$
\operatorname{Ad} (\text { CMDR }) \rightarrow \text { CMAR }
$$

![](images/p08_212207fdcc638391fcca4c5f0c290e445151eec567e5393f8755c3f943bb9d5d.jpg)

$$
\mathrm{CM} (\mathrm{CMAR}) \rightarrow \mathrm{CMDR}
$$

由CMDR发命令

形成下条微指令地址 M

$$
\operatorname{Ad} (\text { CMDR }) \rightarrow \text { CMAR } (M \rightarrow \text { CMAR })
$$

(3) 取指阶段 执行取指微程序

$$
\mathrm{M} \rightarrow \mathrm{CMAR}
$$

$$
\mathrm{CM} (\mathrm{CMAR}) \rightarrow \mathrm{CMDR}
$$

![](images/p08_ba1876fb62c319513dab5ed74510d1b3f12ba8539df04911d77a7763c63665f8.jpg)

由CMDR发命令

全部微指令存在 CM 中，程序执行过程中 只需读出

关键：

\- 微指令的操作控制字段如何形成微操作命令

\- 微指令的后续地址如何形成

## 三、微指令的编码方式（控制方式）

1. 直接编码（直接控制）方式

在微指令的操作控制字段中，

每一位代表一个微操作命令

![](images/p08_ad4ace952f2fd922be909bc7f816f2b0e62eb42091f27ee01c5f428a5ada7ee2.jpg)

某位为 “1” 表示该控制信号有效

## 2. 字段直接编码方式

将微指令的控制字段分成若干“段”，每段经译码后发出控制信号

![](images/p08_83c428eeb44790106a96f04916031931bff48889c226f10e90b5afe4dd1afa9b.jpg)

每个字段中的命令是互斥的

n 个微命令可以采用编码法表示，占 $\log_{2}n+1$ 位

缩短了微指令字长，增加了译码时间

3. 字段间接编码方式

![](images/p08_3cc889f7692627411c1516fb6cef4c0b1c140479924ef555e1e7fd47ac2c0df4.jpg)

## 4. 混合编码

直接编码和字段编码（直接和间接）混合使用

## 5. 其他

四、微指令序列地址的形成

新东方在线

1. 微指令的 下地址字段 指出

2. 根据机器指令的操作码形成

3. 增量计数器

(CMAR) + 1 → CMAR

4. 分支转移

<table><tr><td>操作控制字段</td><td>转移方式</td><td>转移地址</td></tr><tr><td>转移方式</td><td colspan="2">指明判别条件</td></tr><tr><td>转移地址</td><td colspan="2">指明转移成功后的去向</td></tr></table>

5. 通过测试网络

![](images/p08_a9f149691b2fd330a784c40aa06719096c784f9a5550494c720978bfd47be81d.jpg)

6. 由硬件产生微程序入口地址
第一条微指令地址 由专门硬件产生
中断周期 由硬件产生中断周期微程序首地址

7. 后续微指令地址形成方式原理图

![](images/p08_e889f9532a2abd31b73fd5dc3249049f70064af058915491173056cfbd97d817.jpg)

新东方在线

![](images/p08_c1f6c5d010e1b5ee47faf1f3cf1cb928da7fb6f5302bca415567aa0ac876c5e4.jpg)

【例】相对于微程序控制器，硬布线控制器的特点是（）。  
A. 指令执行速度慢，指令功能的修改和扩展容易  
B. 指令执行速度慢，指令功能的修改和扩展难  
C. 指令执行速度快，指令功能的修改和扩展容易  
D. 指令执行速度快，指令功能的修改和扩展难

参考答案：D

【例】下列叙述中正确的是（）。  
A.控制器产生的所有控制信号称为微指令  
B.微程序控制器比硬布线控制器更加灵活  
C.微处理器的程序称为微程序  
D.采用微程序控制器的处理器称为微处理器

参考答案：B

【例】微程序控制器中，形成微程序入口地址的是（）。A. 机器指令的地址码字段 B. 微指令的微地址码字段 C. 机器指令的操作码字段 D. 微指令的微操作码字段

参考答案：C

【例】某微程序控制器中，采用水平型直接控制（编码）方式的微指令格式，后续微指令地址由微指令的下地址字段给出。已知机器共有28个微操作命令，6个互斥的可判定的外部条件，控制存储器的容量为512\*40位。请设计器微指令格式。

参考答案:

28个微操作命令 $\rightarrow$ 控制字段28位

6 个互斥的. 外部条件→判定位 3 位

$512 = 2^{9} \rightarrow$ 下地址9位

【例】某机共有52个微操作控制信号，构成5个互斥类的微命令组，各组分别包含5，

8，2，15，22个微命令。已知可判定的外部条件有两个，微指令字长为28位

1、按水平型微指令设计微指令格式，要求下地址字段直接给出后续微指令地址。

2、给出控制存储器的容量

参考答案：

1、互斥性采用编码，实际编码6，9，3，16，23，对应3,4,2,4,5(18位)

条件测试字段 2 位

下地址 28-18-2=8 位

2、 $2^{8}=256$

控存容量 256\*28 位

## 五、微指令格式

1. 水平型微指令

一次能定义并执行多个并行操作

如 直接编码、字段直接编码、字段间接编码、

直接和字段混合编码

2. 垂直型微指令

类似机器指令操作码的方式

由微操作码字段规定微指令的功能

3. 两种微指令格式的比较

(1) 水平型微指令比垂直型微指令并行操作能力强，灵活性强

(2) 水平型微指令执行一条机器指令所要的微指令数目少，速度快

(3) 水平型微指令 用较短的微程序结构换取较长的微指令结构

(4) 水平型微指令与机器指令差别大

## 微程序设计举例

1. 写出对应机器指令的微操作及节拍安排  
假设 CPU 结构与组合逻辑相同

(1) 取指阶段微操作分析 3 条微指令 $T_{0}$ PC → MAR 1 → R

$T_{1}$ M(MAR) → MDR(PC) + 1 → PC $T_{2}$ MDR → IR OP(IR) → 微地址形成部件

若一个 $T$ 内安排一条微指令

则取指操作需3条微指令

还需考虑 如何读出 这 3 条微指令？

Ad(CMDR) $\rightarrow$ CMAR

OP (IR) → 微地址形成部件 → CMAR

(2) 取指阶段的微操作及节拍安排

考虑到需要形成后续微指令的地址

$T_{0}$ PC $\longrightarrow$ MAR 1 $\longrightarrow$ R $T_{1}$ Ad (CMDR) $\longrightarrow$ CMAR $T_{2}$ M (MAR) $\longrightarrow$ MDR (PC) + 1 $\longrightarrow$ PC $T_{3}$ Ad (CMDR) $\longrightarrow$ CMAR $T_{4}$ MDR $\longrightarrow$ IR OP (IR) $\longrightarrow$ 微地址形成部件 $T_{5}$ OP (IR) $\longrightarrow$ 微地址形成部件 $\longrightarrow$ CMAR

## (3) 执行阶段的微操作及节拍安排

考虑到需形成后续微指令的地址

取指微程序的入口地址 M 由微指令下地址字段指出

● 非访存指令
① CLA 指令 $T_{0}$ $0 \rightarrow AC$ $T_{1}$ Ad(CMDR) → CMAR
② COM 指令 $T_{0}$ $\overline{AC} \rightarrow AC$ $T_{1}$ Ad(CMDR) → CMAR
③ SHR 指令 $T_{0}$ L(AC)→R(AC) $AC_{0}$ → $AC_{0}$ $T_{1}$ Ad(CMDR) → CMAR
④ CSL 指令 $T_{0}$ R(AC)→L(AC) $AC_{0}$ → $AC_{n}$ $T_{1}$ Ad(CMDR) → CMAR
⑤ STP 指令 $T_{0}$ $0 \rightarrow G$ $T_{1}$ Ad(CMDR) → CMAR

新东方在线

\- 访存指令

⑥ ADD 指令

$T_{0}$ Ad (IR) $\rightarrow$ MAR 1 $\rightarrow$ R

$T_{1}$ Ad(CMDR) $\rightarrow$ CMAR

$T_{2}$ M(MAR) $\rightarrow$ MDR

$T_{3}$ Ad(CMDR) $\rightarrow$ CMAR

$T_{4}$ (AC) + (MDR) $\rightarrow$ AC

$T_{5}$ Ad(CMDR) $\rightarrow$ CMAR

⑦ STA 指令

$T_{0}$ Ad (IR) $\rightarrow$ MAR 1 $\rightarrow$ W

$T_{1}$ Ad(CMDR) $\rightarrow$ CMAR

$T_{2}$ AC $\rightarrow$ MDR

$T_{3}$ Ad(CMDR) $\rightarrow$ CMAR

$T_{4}$ MDR $\rightarrow$ M (MAR)

$T_{5}$ Ad(CMDR) $\rightarrow$ CMAR

⑧ LDA 指令

$T_{0}$ Ad (IR) $\rightarrow$ MAR 1 $\rightarrow$ R

$T_{1}$ Ad(CMDR) $\rightarrow$ CMAR

$T_{2}$ M(MAR) $\rightarrow$ MDR

$T_{3}$ Ad(CMDR) $\rightarrow$ CMAR

$T_{4}$ MDR $\rightarrow$ AC

$T_{5}$ Ad(CMDR) $\rightarrow$ CMAR

\- 转移类指令

⑨ JMP 指令

$T_{0}$ Ad (IR) $\rightarrow$ PC

$T_{1}$ Ad(CMDR) $\rightarrow$ CMAR

⑩ BAN 指令

$T_{0}$ $\mathrm{A_0\cdot Ad(IR) + \overline{\mathrm{A}}_0\cdot (PC)}\rightarrow \mathrm{PC}$

$T_{1}$ Ad(CMDR) $\rightarrow$ CMAR

全部微操作 20个

微指令 38 条

2. 确定微指令格式

(1) 微指令的编码方式

采用直接控制

(2) 后续微指令的地址形成方式

由机器指令的操作码通过微地址形成部件形成

由微指令的下地址字段直接给出

(3) 微指令字长

由20个微操作

确定 操作控制字段 最少 20 位

由38条微指令

确定微指令的 下地址字段 为 6 位

微指令字长 可取 $20 + 6 = 26$ 位

(4) 微指令字长的确定

38 条微指令中有 19 条

是关于后续微指令地址 $\rightarrow$ CMAR

其中 $\left\{\begin{array}{ll}1 条 & OP(IR) \rightarrow 微地址形成部件 \rightarrow CMAR \\ 18 条 & Ad(CMDR) \rightarrow CMAR\end{array}\right.$

若用 Ad(CMDR) 直接送控存地址线

则省去了输至CMAR的时间，省去了CMAR

同理 OP(IR)→微地址形成部件→控存地址线

可省去 19 条微指令，2 个微操作

$38 - 19 = 19$ $20 - 2 = 18$

下地址字段最少取 5 位 操作控制字段最少取 18 位

(5) 省去了 CMAR 的控制存储器

![](images/p08_7f20f73c4696ad3a0cf34a067fa47479b26a0e7da8d61a0f8bf143b04bd637c5.jpg)

(6) 定义微指令操作控制字段每一位的微操作.

0 1 2 ... 23 24 ... 29

## 3. 编写微指令码点

<table><tr><td rowspan="2">微程序名称</td><td rowspan="2">微指令地址(八进制)</td><td colspan="15">微指令(二进制代码)</td></tr><tr><td colspan="9">操作控制字段</td><td colspan="6">下地址字段</td></tr><tr><td></td><td></td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>...</td><td>10</td><td>...</td><td>23</td><td>24</td><td>25</td><td>26</td><td>27</td><td>28</td><td>29</td></tr><tr><td rowspan="2">取指</td><td>00</td><td>1</td><td>1</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td></tr><tr><td>01</td><td></td><td></td><td>1</td><td>1</td><td></td><td></td><td></td><td></td><td></td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td></tr><tr><td></td><td>02</td><td></td><td></td><td></td><td></td><td>1</td><td></td><td></td><td></td><td></td><td>×</td><td>×</td><td>×</td><td>×</td><td>×</td><td>×</td></tr><tr><td>CLA</td><td>03</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>COM</td><td>04</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td rowspan="2">ADD</td><td>10</td><td></td><td>1</td><td></td><td></td><td></td><td></td><td>1</td><td></td><td></td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>1</td></tr><tr><td>11</td><td></td><td></td><td>1</td><td></td><td></td><td></td><td></td><td></td><td></td><td>0</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td></tr><tr><td></td><td>12</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td rowspan="3">LDA</td><td>16</td><td></td><td>1</td><td></td><td></td><td></td><td></td><td>1</td><td></td><td></td><td>0</td><td>0</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>17</td><td></td><td></td><td>1</td><td></td><td></td><td></td><td></td><td></td><td></td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>20</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr></table>

## 5.5、异常和中断机制

## 5.5.1、异常和中断的基本概念

由 CPU 内部产生的意外事件被称为异常，有些教材也称内中断。

由来自 CPU 外部的设备向 CPU 发出的中断请求被称为中断，通常用于信息的输入和输出，有些教材也称外中断。

异常是 CPU 执行一条指令时，由 CPU 在其内部检测到的、与正在执行的指令相关的同步事件

中断是一种典型的由外部设备触发的、与当前正在执行的指令无关的异步事件。

异常和中断处理过程:

若 CPU 在执行用户程序的第 i 条指令时检测到一个异常事件, 或者执行第 i 条指令后发现一个中断请求信号, 则 CPU 打断当前程序, 然后转去执行相应的异常或中断处理程序。

若异常或中断处理程序能够解决相应的问题，则在异常或中断处理程序的最后，CPU通过执行异常或中断返回指令，回到被打断的用户程序的第i条指令或第 $\mathrm{i + 1}$ 条指令继续执行

若异常或中断处理程序发现是不可恢复的致命错误，则终止用户程序。

通常情况下，对异常和中断的具体处理过程由操作系统(和驱动程序)完成。

## 5.5.2、异常和中断的分类

## 1. 异常的分类

异常是由 CPU 内部产生的意外事件，分为硬故障中断和程序性异常。

硬故障中断是由硬连线出现异常引起的，如存储器校验错、总线错误等。

程序性异常也称软件中断，是指在 CPU 内部因执行指令而引起的异常事件。

如整除 0、溢出、断点、非法指令、栈溢出、地址越界、缺页等。

按异常发生原因和返回方式的不同，可分为故障、自陷和终止

## (1)故障(Fault)

指在引起故障的指令启动后、执行结束前被检测到的异常事件。

例如，指令译码时，出现“非法操作码”，取数据时，发生“缺段”或“缺页”，执行整数除法指令时，发现“除数0”等。

对于 “缺段” “缺页” 等异常事件，经处理后，可将所需的段或页而从磁盘调入主存，回到发生故障的指令继续执行，断点为当前发生故障的指令。

对于 “非法操作码” “除数为 0” 等，因为无法通过异常处理程序，恢复故障，因此不能回到断点执行，必须终止进程的执行。

## (2) 自陷(Trap)

自陷也称陷阱或陷入，是预先安排的一种"异常"事件，就像预先设定的"陷阱"一样。

处理方法: 事先在程序中用一条特殊指令或通过某种方式设定特殊控制标志来人为设置一个“陷阱”，当执行到被设置了“陷阱”的指令时，CPU 在执行完自陷指令后，自动根据不同“陷阱”类型进行不同的处理，然后返回到自陷指令的下一条指令执行。

在 x86 机器中，用于程序调试 “断点设置” 和单步跟踪的功能就是通过陷阱机制实现的。

此外，系统调用指令、条件自陷指令等都属于陷阱指令，

执行到这些指令时，无条件或有条件地自动调出操作系统内核程序进行执行。

## (3) 终止 (Abort)

若在执行指令的过程中发生了使计算机无法继续执行的硬件故障，

如控制器出错、存储器校验错、总线错误等，程序将无法继续执行，只能终止，此时，调出异常服务程序来重启系统。

这种异常与故障和自陷不同，不是由特定指令产生的，而是随机发生的。

## 2. 中断的分类

中断是指来自 CPU 外部、与 CPU 执行指令无关的事件引起的中断，

包括外部设备发出的外部中断(如键盘输入、打印机缺纸等)，或发生某种特殊事件(如用户按 Esc 键、定时器计数时间到)等。

外部设备通过特定的中断请求信号线向 CPU 提出中断请求，CPU 每执行完一条指令就检查中断请求信号线，如检测到中断请求，则进入中断响应周期。

中断可分为可屏蔽中断和不可屏蔽中断（此指外中断）。

## (1) 可屏蔽中断

通过可屏蔽中断请求线 INTR 向 CPU 发出的中断请求。

CPU 可以通过关中断方式不响应。

## (2) 不可屏蔽中断

通过专门的不可屏蔽中断请求线 NMI 向 CPU 发出的中断请求，通常是非常紧急的硬件故障，如电源掉电等。

这类中断请求信号不可被屏蔽，即使 CPU 处于关中断状态，也要响应，以让 CPU 快速处理这类紧急事件。

中断和异常在本质上是一样的，但它们之间有以下两个重要的不同点：

1) “缺页”或“溢出”等异常事件是由特定指令在执行过程中产生的，而中断不和任何指令相关联，也不阻止任何指令的完成。

2）异常的检测由 CPU 自身完成，不必通过外部的某个信号通知 CPU。

对于中断，CPU 必须通过中断请求线获取中断源的信息，才能知道哪个设备发生了何种中断。

## 5.5.3、异常和中断的检测与响应

CPU 执行指令时，若发生了异常或中断请求，必须进行相应的处理。

从 CPU 检测到异常或中断事件，到调出相应的处理程序，整个过程称为异常和中断响应。

CPU 对异常和中断响应的过程可分为关中断、保存断点和程序状态、识别异常和中断并转到相应的处理程序。

## (1) 关中断

在保存断点和程序状态期间，不能被新的中断打断，因此要禁止响应新的中断，即关中断。

通常通过设置“中断允许”(IF)触发器来实现，

若 IF 置为 1，则为允许中断，表示允许响应中断。

若 IF 置为 0，则表示关中断，表示不允许响应中断。

## (2) 保存断点和程序状态

为了能在异常和中断处理后正确返回到被中断的程序继续执行，必须将程序的断点(返回地址)送到栈或特定寄存器。

通常保存在栈内，这是为了支持异常或中断的嵌套。

异常和中断处理后可能还要回到被中断的程序继续执行，被中断时的程序状态字寄存器 PSW 的内容也需要保存在栈或特定寄存器，在异常和中断返回时恢复到 PSW 中。

## (3) 识别异常和中断并转到相应的处理程序

异常和中断源的识别有软件识别和硬件识别两种方式。异常大多采用软件识别方式中断可以采用软件识别方式或硬件识别方式。

软件识别方式是指 CPU 设置一个异常状态寄存器，用于记录异常原因。

操作系统使用一个统一的异常或中断查询程序，按优先级顺序查询异常状态寄存器，以检测异常和中断类型，先查询到的先被处理，然后转到内核中相同的处理程序。

硬件识别方式也称向量中断，异常或中断处理程序的入口地址称为中断向量，所有中断向量都存放在中断向量表中。

每一个异常或中断都被指定一个中断类型号。

在中断向量表中，类型和中断向量一一对应，因此可以根据类型号快速找到对应的处理程序。

# 5.6 指令流水线

## 一、如何提高机器速度

## 1. 提高访存速度

高速芯片 Cache 多体并行

2. 提高I/O和主机之间的传送速度

中断 DMA 通道 I/O 处理机 多总线

3. 提高运算器速度

高速芯片 改进算法 快速进位链

提高整机处理能力

高速器件 改进系统结构，开发系统的并行性

## 二、系统的并行性

## 1. 并行的概念

并行 $\left\{\begin{array}{ll}\text { 并发 } & \text { 两个或两个以上事件在 同一时间段 发生 } \\ & \\ \text { 同时 } & \text { 两个或两个以上事件在 同一时刻 发生 } \\ & \text { 时间上互相重叠 }\end{array}\right.$

2. 并行性的等级

过程级（程序、进程） 粗粒度 软件实现

指令级（指令之间） 细粒度 硬件实现

(指令内部)

## 三、指令流水原理

1. 指令的串行执行

<table><tr><td>取指令1</td><td>执行指令1</td><td>取指令2</td><td>执行指令2</td><td>取指令3</td><td>执行指令3</td><td>...</td></tr><tr><td>取指令</td><td colspan="2">取指令部件</td><td>完成</td><td>总有一个部件</td><td>空闲</td><td></td></tr><tr><td>执行指令</td><td colspan="2">执行指令部件</td><td>完成</td><td></td><td></td><td></td></tr></table>

2. 指令的二级流水

![](images/p08_82aeeb6c953e3c26478b932679f01a6d98633b79e89bf7397b040c81a9084b8a.jpg)

若取指和执行阶段时间上完全重叠指令周期减半速度提高1倍

3. 影响指令流水效率加倍的因素

(1) 执行时间 $>$ 取指时间

![](images/p08_25dc1402352240cd3dd365fcd45d9fbdb1fa8f394713e3ad428ae14c6a96d2f4.jpg)

(2) 条件转移指令 对指令流水的影响
必须等 上条 指令执行结束，才能确定 下条 指令的地址，
造成时间损失 猜测法
解决办法 ?

4. 指令的六级流水 取值-译码-计算操作数地址-取数-执行-写回

![](images/p08_cf8070fa209975ca87bd95c2d341839678e540bdc3a7a436d3bec91abe35f47d.jpg)

## 408 常考五级流水

假设流水线由 5 段组成，它们分别是取指令(IF)、指令译码/读寄存器(ID)、执行/访存有效地址计算(EX)、存储器访问(MEM)、结果写回寄存器(WB)。

<table><tr><td rowspan="2">流水段</td><td colspan="3">指令</td></tr><tr><td>ALU</td><td>取/存</td><td>转移</td></tr><tr><td>IF</td><td>取指</td><td>取指</td><td>取指</td></tr><tr><td>ID</td><td>译码读寄存器堆</td><td>译码读寄存器堆</td><td>译码读寄存器堆</td></tr><tr><td>EX</td><td>执行</td><td>计算访存有效地址</td><td>计算转移目标地址,设置条件码</td></tr><tr><td>MEM</td><td>—</td><td>访存(读/写)</td><td>若条件成立,将转移目标地址送PC</td></tr><tr><td>WB</td><td>结果写回寄存器堆</td><td>将读出的数据写入寄存器堆</td><td>—</td></tr></table>

每个流水段后都要增加一个流水段寄存器，用于锁存本段处理完的所有数据，以保证本段的执行结果能在下个时钟周期给下一流水段使用。

![](images/p08_9f64dc7d55eb051978f9b17ec984cf6c0ba1f63e8b7b3cbbcc5adfde7f0556ef.jpg)  
通常用时空图来直观地描述流水线的执行情况

![](images/p08_a5a82b42b7fd7dcad2f16de0e40f2561a11604b3e41398f3c3a5d46f18d11b74.jpg)

## 四、影响指令流水线性能的因素

## 1. 结构相关（冒险）

程序的相近指令之间出现某种关联

使指令流水出现停顿，影响流水线效率

<table><tr><td rowspan="2">指令</td><td colspan="8">时钟周期</td></tr><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>LOAD 指令</td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td><td></td><td></td></tr><tr><td>指令 $i+1$ </td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td><td></td></tr><tr><td>指令 $i+2$ </td><td></td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td></tr><tr><td>指令 $i+3$ </td><td></td><td></td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td></tr><tr><td>指令 $i+4$ </td><td></td><td></td><td></td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td></tr></table>

结构相关 不同指令争用同一功能部件产生资源冲突

<table><tr><td rowspan="2">指令</td><td colspan="9">时钟周期</td></tr><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr><tr><td>LOAD 指令</td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td><td></td><td></td><td></td></tr><tr><td>指令 $i+1$ </td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td><td></td><td></td></tr><tr><td>指令 $i+2$ </td><td></td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td><td></td></tr><tr><td>指令 $i+3$ </td><td></td><td></td><td></td><td>停顿</td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td></tr><tr><td>指令 $i+4$ </td><td></td><td></td><td></td><td></td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td></tr></table>

## 解决办法

\- 停顿

\- 指令存储器和数据存储器分开

\- 指令预取技术（适用于访存周期短的情况）

2. 数据相关（冒险）

<table><tr><td>ADD</td><td> $R_1, R_2, R_3$ </td><td> $;(R_2) + (R_3) \rightarrow R_1$ </td></tr><tr><td>SUB</td><td> $R_4, R_1, R_5$ </td><td> $;(R_1) - (R_5) \rightarrow R_4$ </td></tr></table>

<table><tr><td rowspan="2">指令</td><td colspan="6">时钟周期</td></tr><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><td>ADD</td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td></tr><tr><td>SUB</td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td></tr></table>

<table><tr><td>ADD  $R_1$ , $R_2$ , $R_3$ </td><td> $;(R_2)+(R_3)\rightarrow R_1$ </td></tr><tr><td>SUB  $R_4$ , $R_1$ , $R_5$ </td><td> $;(R_1)-(R_5)\rightarrow R_4$ </td></tr><tr><td>AND  $R_6$ , $R_1$ , $R_7$ </td><td> $;(R_1) AND (R_7)\rightarrow R_6$ </td></tr><tr><td>OR  $R_8$ , $R_1$ , $R_9$ </td><td> $;(R_1) OR (R_9)\rightarrow R_8$ </td></tr><tr><td>XOR  $R_{10}$ , $R_1$ , $R_{11}$ </td><td> $;(R_1) XOR (R_{11})\rightarrow R_{10}$ </td></tr></table>

<table><tr><td rowspan="2">指令</td><td colspan="9">时钟周期</td></tr><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr><tr><td>ADD</td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td><td></td><td></td><td></td></tr><tr><td>SUB</td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td><td></td><td></td></tr><tr><td>AND</td><td></td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td><td></td></tr><tr><td>OR</td><td></td><td></td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td></tr><tr><td>XOR</td><td></td><td></td><td></td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td></tr></table>

流水线停顿 3 个时钟周期。

<table><tr><td rowspan="2">指令</td><td colspan="12">时钟周期</td></tr><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td></tr><tr><td>ADD</td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>SUB</td><td></td><td>IF</td><td></td><td></td><td></td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td><td></td><td></td></tr><tr><td>AND</td><td></td><td></td><td>IF</td><td></td><td></td><td></td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td><td></td></tr><tr><td>OR</td><td></td><td></td><td></td><td>IF</td><td></td><td></td><td></td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td></tr><tr><td>XOR</td><td></td><td></td><td></td><td></td><td>IF</td><td></td><td></td><td></td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td></tr></table>

## 2. 数据相关

不同指令因重叠操作，可能改变操作数的读/写访问顺序

写后读相关（RAW）

$$
\mathsf {R} _ {1}, \mathsf {R} _ {2}, \mathsf {R} _ {3}
$$

$$
\mathrm{R} _ {4}, \mathrm{R} _ {5}, \mathrm{R} _ {1}
$$

$$
\left(R _ {2}\right) - \left(R _ {3}\right) \longrightarrow R _ {1}
$$

$$
\left(R _ {5}\right) + \left(R _ {1}\right) \longrightarrow R _ {4}
$$

读后写相关（WAR）

$$
\mathbf {M}, \mathbf {R} _ {2}
$$

$$
R _ {2}, R _ {4}, R _ {5}
$$

$$
\left(R _ {2}\right) \longrightarrow M
$$

$$
\left(R _ {4}\right) + \left(R _ {5}\right) \longrightarrow R _ {2}
$$

写后写相关（WAW）

MUL $R_{3}$ , $R_{2}$ , $R_{1}$ ; $(R_{2}) \times (R_{1}) \longrightarrow R_{3}$ SUB $R_{3}, R_{4}, R_{5}$ ; $(R_{4}) - (R_{5}) \longrightarrow R_{3}$

## - 后推法

·采用 旁路技术

上述三种数据相关在按序流动的流水线中，只可能出现 RAW 相关。

在非按序流动的流水线中，由于允许后进入流水线的指令超过先进入流水线的指令而先流出流水线，则既可能发生 RAW 相关，还可能发生 WAR 和 WAW 相关。

按序流动又称为按序发射，按序完成

无序流动又成为无序发射，无序完成

## 旁路技术

add R1,R2, R3 $\#(R2)+(R3)$ -> R1

sub R4,R1,R5 # (R1)-(R5)->R4

<table><tr><td rowspan="2">指令</td><td colspan="6">时钟周期</td></tr><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><td>add</td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td></tr><tr><td>sub</td><td></td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td></tr></table>

![](images/p08_80ab5fc76159131651cb30dc76b4f3c5627995c47c873829cebdb764efd2ac53.jpg)

load-use 数据冒险的处理

若 load 指令与其后紧邻的运算类指令存在数据相关，则无法通过转发技术来解决，称为 load-use 数据冒险。

## 无法用旁路技术解决冒险

I2 load r2, 12 (r1) # M[(r1)+12]->(r2)

I3 add r4,r 3,r 2 # (r3)+(r2) ->(r4)

<table><tr><td rowspan="2">指令</td><td colspan="7">时钟周期</td></tr><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td></tr><tr><td>load</td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td><td></td><td></td></tr><tr><td>add</td><td></td><td>阻塞</td><td>IF</td><td>ID</td><td>EX</td><td>MEM</td><td>WB</td></tr></table>

## 3. 控制相关

由转移指令引起

<table><tr><td>LDA</td><td>#0</td><td></td></tr><tr><td>LDX</td><td>#0</td><td>BNE指令必须等</td></tr><tr><td>ADD</td><td>X, D</td><td>CPX指令的结果</td></tr><tr><td>INX</td><td></td><td></td></tr><tr><td>CPX</td><td>#N</td><td>才能判断出</td></tr><tr><td>BNE</td><td>M</td><td>是转移</td></tr><tr><td>DIV</td><td>#N</td><td>还是顺序执行</td></tr><tr><td>STA</td><td>ANS</td><td></td></tr></table>

设 指令 3 是转移指令,等待指令 2 出来计算结果才能决定是否跳转  
![](images/p08_7aa0a4e3027023c18a606b77991f76b87ac617db6f83085484a2f0cd8d30c4f6.jpg)

新东方在线

<table><tr><td rowspan="6">8:sub</td><td>IF</td><td>ID</td><td>Ex</td><td>Mem</td><td>Wr</td><td></td><td></td><td></td></tr><tr><td rowspan="5">12:beq</td><td>IF</td><td>ID</td><td>Ex</td><td>Mem</td><td>Wr</td><td></td><td></td></tr><tr><td>16:ori</td><td>IF</td><td>ID</td><td>Ex</td><td>Mem</td><td>Wr</td><td></td></tr><tr><td rowspan="3">20:add</td><td>IF</td><td>ID</td><td>Ex</td><td>Mem</td><td>Wr</td><td></td></tr><tr><td>24:add</td><td>IF</td><td>ID</td><td>Ex</td><td>Mem</td><td>Wr</td></tr><tr><td>1000:1w</td><td>IF</td><td>ID</td><td>Ex</td><td>Mem</td><td>Wr</td></tr></table>

## 五、流水线性能

## 1. 吞吐率

单位时间内 流水线所完成指令或输出结果的数量

设 $m$ 段的流水线各段时间为 $\Delta t$ 最大吞吐率

最大吞吐率

$$
T _ {p m a x} = \frac {1}{\Delta t}
$$

实际吞吐率

连续处理 $n$ 条指令的吞吐率为

$$
T _ {p} = \frac {n}{m \cdot \Delta t + (n - 1) \cdot \Delta t}
$$

2. 加速比 $S_{p}$

m 段的流水线的速度与等功能的非流水线的速度之比

设流水线各段时间为 $\Delta t$

完成 $n$ 条指令在 $m$ 段流水线上共需

$$
\mathrm{T} = \mathrm{m} \cdot \Delta t + (\mathrm{n-1}) \cdot \Delta t
$$

完成 $n$ 条指令在等效的非流水线上共需

$$
\mathrm{T} ^ {\prime} = \mathrm{nm} \cdot \Delta t
$$

则

$$
S _ {p} = \frac {n m \cdot \Delta t}{m \Delta t + (n - 1) \cdot \Delta t} = \frac {n m}{m + n - 1}
$$

## 3. 效率

流水线中各功能段的利用率

由于流水线有建立时间和排空时间因此各功能段的设备不可能一直处于工作状态

![](images/p08_e86a8e043c029f3f52d6d8f657d0f55400211fab1ad3dd83f820eb25ade0228e.jpg)

$$
\begin{array}{r l} \text { 效率 } & = \frac {\text { 流水线各段处于工作时间的时空区 }}{\text { 流水线中各段总的时空区 }} \\ & = \frac {m n \Delta t}{m (m + n - 1) \Delta t} \end{array}
$$

![](images/p08_dbf0e6a19fa757b836a4b07707a51704e0424032d84a5a8713cdff83ea2d8327.jpg)

## 六、流水线的多发技术

## 1. 超标量技术

每个时钟周期内可并发多条独立指令  
配置多个功能部件  
不能调整指令的执行顺序  
通过编译优化技术，把可并行执行的指令搭配起来

![](images/p08_6b5f2702557975116e430d936cbe9b3945db4b8b3bf47291c9a26a8b6ecab9e7.jpg)

2. 超流水线技术  
在一个时钟周期内再分段（3段）  
在一个时钟周期内一个功能部件使用多次（3次）  
不能调整指令的执行顺序  
靠编译程序解决优化问题

![](images/p08_c88b698304d4e8ee27d2f9397f5ae53bc4b9a7f77dad104a1b42ffa35bea7592.jpg)

流水线速度是原来速度的3倍

3. 超长指令字技术  
由编译程序挖掘出指令间潜在的并行性，  
将多条能并行操作的指令组合成一条  
具有多个操作码字段的超长指令字（可达几百位）  
采用多个处理部件

![](images/p08_c021fbd902c3a6a1464509bead8fb6e9bbfea7eb318c4754a5abd83c094fb8ee.jpg)

## 七、流水线结构

## 1. 指令流水线结构

完成一条指令分7段，每段需一个时钟周期

![](images/p08_6f5b1d15eb794d8e792b09db12c1a335bbbebad4058dc7abd3541f18f6e30bf7.jpg)

若流水线不出现断流 1个时钟周期出1结果  
不采用流水技术 7个时钟周期出1结果

理想情况下，7级流水的速度是不采用流水技术的7倍

2. 运算流水线
完成 浮点加减 运算 可分
对阶、尾数求和、规格化 三段

![](images/p08_e62f042c6f7f68cdd96d16e13c6c8d666b479bf5857e9583492849004cfa8949.jpg)

分段原则 每段 操作时间 尽量 一致

【例】某计算机的指令流水线由四个功能段组成，指令流经各功能段的时间（忽略各功能段之间的缓存时间）分别为90ns、80ns、70ns和60ns，则该计算机的CPU时钟周期至少是（）。A. 90ns B. 80ns C. 70ns D. 60ns

参考答案：A

## 5.7、多处理器的基本概念

## 5.7.1、SISD、SIMD、MIMD、向量处理器的基本概念

基于指令流的数量和数据流的数量，将计算机体系结构分为 SISD、SIMD、MISD 和 MIMD 四类。

常规的单处理器属于 SISD，而常规的多处理器属于 MIMD。

## 1. 单指令流单数据流 (SISD) 结构

SISD 传统的串行计算机结构，通常仅包含一个处理器和一个存储器，处理器在一段时间内仅执行一条指令，按指令流规定的顺序串行执行指令流中的若干指令。

## 2. 单指令流多数据流 (SIMD) 结构

SIMD 是指一个指令流同时对多个数据流进行处理，一般称为数据级并行技术。

通常由一个指令控制部件、多个处理部件组成。

## 3. 多指令流单数据流 (MISD) 结构

MISD是指同时执行多条指令，处理同一个数据，实际上不存在这样的计算机。

## 4. 多指令流多数据流 (MIMD) 结构

MIMD 是指同时执行多条指令分别处理多个不同的数据，MIMD 分为多计算机系统和多处理器系统。

多计算机系统中的每个计算机节点都具有各自的私有存储器，并且具有独立的主存地址空间，不能通过存取指令来访问不同节点的私有存储器，而要通过消息传递进行数据传送，也称消息传递 MIMD。

多处理器系统是共享存储的多处理器 (SMP) 系统的简称，它具有共享的单一地址空间，通过存取指令来访问系统中的所有存储器，也称共享存储 MIMD。

## 向量处理器

是 SIMD 的变体，是一种实现了直接操作一维（多维）数组(向量)指令集的 CPU。

## 5.7.2、硬件多线程的基本概念

在支持硬件多线程的 CPU 中，必须为每个线程提供单独的通用寄存器组、单独的程序计数器等，线程的切换只需激活选中的寄存器，从而省略了与存储器数据交换的环节，大大减少了线程切换的开销。

## 1.细粒度多线程

多个线程之间轮流交叉执行指令，多个线程之间的指令是不相关的，可以乱序并行执行。

在这种方式下，处理器能在每个时钟周期切换线程。

## 2. 粗粒度多线程

连续几个时钟周期都执行同一线程的指令序列，仅在当前线程出现了较大开销的阻塞时才切换线程，如 Cache 缺失。

在这种方式下，当发生流水线阻塞时，必须清除被阻塞的流水线，新线程的指令开始执行前需要重载流水线，同此，线程切换的开销比细粒度多线程更大。

## 3. 同时多线程

同时多线程 (SMT) 是上述两种多线程技术的变体。

它在实现指令级并行的同时，实现线程级并行，也就是说，它在同一个时钟周期内，发射多个不同线程内的多条指令执行。

## 5.7.3、多核（multi-core）处理器的基本概念

多核处理器是指将多个处理单元集成到单一 CPU 中，每个处理单元称为一个核 (core)，通常也称片上多处理器。

每个核既可以有自己的 Cache，又可以共享同一个 Cache，所有核通常共享主存储器。

![](images/p08_0e92815adf4bcdbf8b857df5d9a842ada6cff5791b1c8c525ea9527548b47ccb.jpg)

在多核计算机系统中，如要充分发挥硬件的性能，必须采用多线程(或多进程)执行，使得每个核在同一时刻都有线程在执行。

## 5.7.4、共享内存多处理器（SMP）的基本概念

具有共享的单一物理地址空间的多处理器称为共享内存多处理器 (SMP)。

处理器通过存储器中的共享变量互相通信，所有处理器都能通过存取指令访问存储器的任何位置。

## 注意:

即使这些系统共享同一个物理地址空间，它们仍然可在自己的虚拟地址空间单独地运行程序。

单一地址空间的多处理器有两种类型:

## 1、统一存储访问 (UMA) 多处理器。

每个处理器对所有存储单元的访问时间是大致相同的，即访问时间与哪个处理器提出访存请求及访问哪个字无关。

2、非统一存储访问 (NUMA) 多处理器。

某些存储器的访存速度要比其他的快，具体取决于哪个处理器提出访问请求及访问哪个字，这是由于主存被分割分配给了不同处理器。

## 本章总结

1、数据通路是舞台  
2、指令系统是演员  
3、控制系统是导演  
4、我们要做最好的观众

## 六、总线和输入输出系统

## （一）总线

1.总线的基本概念

2.总线的组成及性能指标

3.总线事务和定时

（二）I/O 接口（I/O 控制器）

1.I/O 接口的功能和基本结构

2.I/O 端口及其编址

（三）I/O方式

1. 程序查询方式

2.程序中断方式

中断的基本概念，中断响应过程，中断处理过程，多重中断和中断屏蔽的概念。

3. DMA 方式

DMA 控制器的组成，DMA 传送过程。

## 6.1 总线概述

## 6.1.1 总线的基本概念

一、为什么要用总线

二、什么是总线

总线是连接各个部件的信息传输线，

是各个部件共享的传输介质

三、总线上信息的传送

![](images/p08_9ef22c327e9c5135acce521b94f2d196f8a74325c32a2a7d7e02673b54feecc3.jpg)

单总线（系统总线）  
![](images/p08_b79a5d572cb694ac4b21a2f919dddb5f5a059f507deec20d3e5a4e7eefde9b13.jpg)

【例】挂接在总线上的多个部件（）。  
A. 只能分时向总线发送数据，并只能分时从总线接收数据  
B. 只能分时向总线发送数据，但可同时从总线接收数据  
C. 可同时向总线发送数据，并同时从总线接收数据  
D. 可同时向总线发送数据，但只能分时从总线接收数据

参考答案B

## 6.1.2 总线的组成及性能指标

1. 片内总线 芯片内部的总线

2.系统总线 计算机各部件之间的信息传输线
数据总线 双向 与机器字长、存储字长有关
地址总线 单向 与存储地址、I/O 地址有关

控制总线 有入
中断请求、总线请求
有出
存储器读、存储器写总线允许、中断确认

3.通信总线

用于计算机系统之间或计算机系统与其他系统（如控制仪表、移动通信等）

串行通信总线

传输方式-

并行通信总线

4、总线物理实现

![](images/p08_53949a66fc61e495dfbfc59fbd05e37f0c535232758b91cf37ce3e6cb02cba71.jpg)

5、总线特性

1. 机械特性 尺寸、形状、管脚数 及 排列顺序

2. 电气特性 传输方向 和有效的 电平 范围

地址

3. 功能特性 每根传输线的功能

数据

控制

4. 时间特性 信号的 时序 关系

6、总线的性能指标

1. 总线宽度 数据线的根数

2. 总线带宽 每秒传输的最大字节数（MBps）
总线带宽=总线宽度×总线工作频率

3. 时钟同步/异步 同步、不同步

4. 总线复用 地址线 与 数据线 复用

5. 信号线数 地址线、数据线和控制线的 总和

6. 总线控制方式 并发、自动、仲裁、逻辑、计数

7. 其他指标 负载能力

## 7、总线结构

## 1）、单总线结构

![](images/p08_7bfab6d52e6f108a4ccec93d51be0dc3bae0c0379d2e1d20874e09501fd6aa06.jpg)

## 2）、多总线结构

1. 双总线结构

![](images/p08_76b6dec22f21a58abc2b9e2ab1a270d5eab372b543603e0815cd27b507965d6d.jpg)

## 2. 三总线结构

![](images/p08_f7ef4118bee3ca5609ccc6825e9e0a1c8b725e3bea48abfcc286cd8cabb56534.jpg)

## 3. 三总线结构的又一形式

![](images/p08_5d38d2dcdff449b591eb514d5796b6bfd848959c93fc23345e5ca74da987a896.jpg)

## 4. 四总线结构

![](images/p08_d7935d5202959ede48b877671d105d237ba0b2aa950858cd9ae857b6e3459e1f.jpg)

## 6.1.3 总线事务和定时 （总线通信控制）

1. 目的 解决通信双方 协调配合 问题

2. 总线传输周期

申请分配阶段 主模块申请，总线仲裁决定  
寻址阶段 主模块向从模块给出地址和命令  
传数阶段 主模块和从模块交换数据  
结束阶段 主模块撤消有关信息

3. 总线通信的四种方式

同步通信 由 统一时标 控制数据传送
异步通信 采用 应答方式，没有公共时钟标准潜力
半同步通信 同步、异步结合
分离式通信 充分 挖掘 系统 总线每个瞬间的

## (1) 同步式数据输入

![](images/p08_bd3253bdadfde69158c1f5018f5bd5bdbb6a302f0ad0eacde1d972cae94ca49e.jpg)

(2) 同步式数据输出

![](images/p08_b37fbdd725c78ee3d6635e88602bba8b289d0a34ee595528c5444cdc3bb17d1f.jpg)

(3) 异步通信

![](images/p08_84fd4b0819afaaa57b3b9c5939a8657358f668761b390b1ca3416811d3375d8b.jpg)

(4) 半同步通信

(同步、异步 结合)

同步 发送方 用系统 时钟前沿 发信号
接收方 用系统 时钟后沿 判断、识别

异步 允许不同速度的模块和谐工作

## 增加一条 “等待” 响应信号 WAIT

以输入数据为例的半同步通信时序

$T_{1}$ 主模块发地址

$T_{2}$ 主模块发命令

$T_{\mathrm{w}}$ 当 $\overline{\mathrm{WAIT}}$ 为低电平时，等待一个 $T$

$T_{\mathrm{w}}$ 当WAIT为低电平时，等待一个 $T$

$T_{3}$ 从模块提供数据

$T_{4}$ 从模块撤销数据，主模块撤销命令

(同步、异步 结合)

![](images/p08_2b097268de080e70577e4cae23936de6f3a989db85c51552baa694b630e2148b.jpg)

上述三种通信的共同点

一个总线传输周期（以输入数据为例）

■ 主模块发地址、命令 占用总线

■ 从模块准备数据 不占用总线 总线空闲

■ 从模块向主模块发数据 占用总线

(5) 分离式通信

充分挖掘系统总线每个瞬间的潜力

一个总线传输周期

子周期1 主模块申请占用总线，使用完后即放弃总线的使用权

子周期2 从模块申请占用总线，将各种信息送至总线上

主模块

分离式通信特点

1. 各模块有权申请占用总线

2. 采用同步方式通信，不等对方回答

3. 各模块准备数据时，不占用总线

4. 总线被占用时，无空闲

充分提高了总线的有效占用

总线标准

ISA

EISA

VESA(LV-BUS)

PCI 并行

PCI-E 串行

AGP

RS-232

USB 串行

![](images/p08_ad6b7b3b89434e33d347a7164601a5d1f5e1f8d219d110c83af17bc12255d509.jpg)

# 6.2 I/O 接口 (I/O 控制器)

## 6.2.1 I/O 接口的功能和基本结构

概述：

为什么要设置接口？

1. 实现设备的选择

2. 实现数据缓冲达到速度匹配

3. 实现数据串一并格式转换

4. 实现电平转换

5. 传送控制命令

6. 反映设备的状态（“忙”、“就绪”、“中断请求”）

## 一、输入输出系统的发展概况

1. 早期

分散连接

CPU 和 I/O 设备 串行 工作

程序查询方式

2. 接口模块和 DMA 阶段

总线连接
CPU 和 I/O 设备 并行 工作
中断方式
DMA 方式

3. 具有通道结构的阶段

4. 具有 I/O 处理机的阶段

## 二、输入输出系统的组成

1. I/O 软件

(1) I/O 指令 CPU 指令的一部分

## 操作码 命令码 设备码

(2) 通道指令 通道自身的指令

指出数组的首地址、传送字数、操作命令

如IBM/370通道指令为64位

2. I/O 硬件

设备 I/O 接口

设备 通道 设备控制器

## 三、I/O 设备与主机的联系方式

1. I/O 设备编址方式

(1) 统一编址 用取数、存数指令

(2) 不统一编址 有专门的 I/O 指令

2. 设备选址

用设备选择电路识别是否被选中

3. 传送方式

(1) 串行

(2) 并行

4. 联络方式

(1) 立即响应 (2) 异步工作采用应答信号

![](images/p08_0de25c873f5e388d549f71be9708646fa8c29b9d4de97444570feff977556c13.jpg)

(3)同步工作采用同步时标

5. I/O 设备与主机的连接方式

(1). 辐射式连接

![](images/p08_7284184b1e688902f191774c102b2d3b7aef1cfd52e4973a965558f80f0a295a.jpg)

控制线路和一组信号线

不便于增删设备

(2) 总线连接

便于增删设备

## 二、接口的功能和组成

1.总线连接方式的I/O接口电路

(1) 设备选择线

(2) 数据线

(3) 命令线

(4) 状态线

![](images/p08_825722ed14094ffd2f4a175adc06d839d6149076e891a32626a33367c643cdd2.jpg)

功能 组成  
选址功能 设备选择电路  
传送命令的功能 命令寄存器、命令译码器  
传送数据的功能 数据缓冲寄存器  
反映设备状态的功能 设备状态标记

完成触发器 D
工作触发器 B
中断请求触发器 INTR
屏蔽触发器 MASK

---

<!-- 分块 09: p488-514 -->

I/O 接口的基本组成

![](images/p09_7aab006c82985859955952a76b3bb143c4ce1d0d40628d03aaf76975fd62879d.jpg)

## 6.2.2 I/O 端口及其编址

1. I/O 端口

I/O 端口是指接口电路中可以被 CPU 直接访问的寄存器，

若干个端口加上相应的控制逻辑电路组成接口

2. I/O 端口编址方式

独立编址方式

统一编址方式。

【例】在统一编址的方式下，区分存储单元和I/O设备是靠（）。A. 不同的地址码 B. 不同的地址线C. 不同的控制线 D. 不同的数据线

参考答案A

# 6.3 I/O方式

1. 程序查询方式

2.程序中断方式

中断的基本概念，中断响应过程，中断处理过程，多重中断和中断屏蔽的概念。

3. DMA 方式

DMA 控制器的组成，DMA 传送过程。

## 6.3.1 程序查询方式

## 一、程序查询流程

1. 查询流程

![](images/p09_7672d68aa54c8702b504a16110802d12057d2aa0eb5075d162f201c36726e4f4.jpg)

## 2. 程序流程

![](images/p09_b993d09ea80b12d04f537b57e09d63ad65759d51f713db7c591473ccc934651e.jpg)

## 二、程序查询方式的接口电路

以输入为例

![](images/p09_c9efb8f73bcabda5427410eaee3a6b6545bb4bf4ef037df82edc39e9595f6271.jpg)

## 6.3.2 程序中断方式

## 一、中断的概念

![](images/p09_ff210ccd8e2fd3016db9e70ca181f1cf30e5b541fc43ccac0526f197077a5eb5.jpg)

## 程序中断方式

I/O 工作 $\left\{\begin{array}{ll}\text { 自身准备 } & \text { CPU 不查询 } \\ & \text { 与主机交换信息 } \text { CPU 暂停现行程序 }\end{array}\right.$

CPU 和 I/O 并行工作

![](images/p09_bbf0f8f98c8789c715088651738b73bdc28b5bcdd5f909f5804b0a46daa1a1d9.jpg)

没有踏步等待现象

中断现行程序

程序中断方式流程

![](images/p09_9c515fe4aae31f464aac995352fc636e6bbedc02ff466037bf5ee0c4e395a58a.jpg)

以打印机为例 CPU 与打印机并行工作

![](images/p09_fc51d1e107ae2aa05b7d691926cab0f9d6ee4df9787567e55bd69551e78404e2.jpg)

1. 引起中断的各种因素

(1) 人为设置的中断

如 转管指令

新东方在线

![](images/p09_870fa967679be167c7a677571f94d7ab62e9e76476c8e394aa75289390877260.jpg)

(2) 程序性事故 溢出、操作码不能识别、除法非法

(3) 硬件故障

(4) I/O 设备

(5) 外部事件 用 键盘中断 现行程序

2. 中断系统需解决的问题

(1) 各中断源 如何 向 CPU 提出请求？

(2) 各中断源 同时 提出 请求 怎么办？

(3) CPU 什么 条件、什么 时间、以什么 方式响应中断？

(4) 如何 保护现场？

(5) 如何 寻找入口地址？

(6) 如何恢复现场，如何返回？

(7) 处理中断的过程中又出现新的中断怎么办？

硬件 + 软件

## 主要部件

## 1、中断请求寄存器：INTR

中断系统为每一个中断源设置一个中断请求触发器。当某一个中断源有中断请求时，相应的中断请求触发器置成“1”状态。

多个中断请求触发器构成一个中断请求寄存器。

2、中断屏蔽寄存器：MASK

每个中断源对应一位屏蔽位，构成中断屏蔽寄存器，可以选择要响应和不响应的中断请求。

## 3、中断允许触发器：EINT

位于CPU内部的一个触发器，是CPU是否响应中断的标记。

中断响应的条件

1、中断源提出中断请求

2、中断未被屏蔽：中断屏蔽寄存器的相应位为0

3、中断源具有高的硬件优先级

4、CPU 允许中断（可屏蔽中断）

5、一条指令执行完毕（可屏蔽中断）

6、没有更高级的中断服务程序正在执行。

中断处理过程注意几个问题：

1、响应中断时机：外界中断请求是随机的，但CPU只有在当前指令执行完毕后，才转至公操作

2、断点保护问题（PC，寄存器内容和状态的保存）

3、原子操作：开中断和关中断问题。中断是由软硬件结合起来实现的

## 二、中断请求标记和中断判优逻辑

1. 中断请求标记 INTR
一个请求源 一个 INTR 中断请求标记触发器
多个 INTR 组成中断请求标记寄存器

新东方在线

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td colspan="2"></td><td></td><td>n</td></tr><tr><td>掉电</td><td>过热</td><td>主存读写</td><td>阶上溢</td><td>非法除法</td><td colspan="2"></td><td>键盘输入</td><td>打印机输出</td></tr></table>

INTR 分散 在各个中断源的 接口电路中
INTR 集中 在 CPU 的中断系统 内

程序中断方式的接口电路

1. 配置中断请求触发器和中断屏蔽触发器

![](images/p09_4ccbbe4181802ec772a3c1b9a88a86ef7266413a77482d981fcf46e31dd67131.jpg)

INTR
中断请求触发器
INTR = 1 有请求
MASK
中断屏蔽触发器
MASK = 1 被屏蔽
D 完成触发器

2. 中断判优逻辑

(1) 硬件实现（排队器）
① 分散 在各个中断源的 接口电路中 链式排队器
② 集中 在 CPU 内

![](images/p09_48f7d1c520a41159f67035579d5fb64fba2554e7e376afe06e2f5c0d81456f75.jpg)  
$INTR_{1}$ 、 $INTR_{2}$ 、 $INTR_{3}$ 、 $INTR_{4}$ 优先级按降序排列

## (2) 软件实现（程序查询）

## A、B、C 优先级按 降序 排列

![](images/p09_b883e6090a50a6c775a1383c9905c3cdab4cb235b58ba4f71b9919adc0254af9.jpg)

## 三、中断服务程序入口地址的寻找

1. 硬件向量法

![](images/p09_e31c697fe27a28b667407d80b04ec6ec9ff74ca7682ad37c1f8afb64b4e14ad7.jpg)

向量地址 12H、13H、14H

入口地址 200、300、400

## 2. 软件查询法

八个中断源 1, 2, 8 按降序排列

中断识别程序（入口地址 M）

<table><tr><td>地址</td><td>指令</td><td>说明</td></tr><tr><td rowspan="7">M</td><td>SKP DZ 1#</td><td>1# D = 0 跳(D为完成触发器)</td></tr><tr><td>JMP 1#SR</td><td>1# D = 1 转1#服务程序</td></tr><tr><td>SKP DZ 2#</td><td>2# D = 0 跳</td></tr><tr><td>JMP 2#SR</td><td>2# D = 1 转2#服务程序</td></tr><tr><td>:</td><td></td></tr><tr><td>SKP DZ 8#</td><td>8# D = 0 跳</td></tr><tr><td>JMP 8#SR</td><td>8# D = 1 转8#服务程序</td></tr></table>

## 四、中断响应

1. 响应中断的条件允许中断触发器 EINT = 1

2. 响应中断的时间

指令执行周期结束时刻由 CPU 发查询信号

![](images/p09_cf7c6852cda6e6203a74f173a43a65d15841c7a6f0b26e00c9d6ca27c4395bde.jpg)

3. 中断隐指令

(1) 保护程序断点
断点存于 特定地址（0 号地址）内断点进栈

(2) 寻找服务程序入口地址
向量地址→PC （硬件向量法）

中断识别程序入口地址 M→PC （软件查询法）

(3) 硬件 关中断

INT 中断标记

EINT 允许中断

R-S 触发器

4.中断服务程序流程

![](images/p09_5a81f57f9441cea55cfff2d8c21ddfb092dd3070bd8ef641e954207f50894065.jpg)

1. 中断服务程序的流程

(1) 保护现场

程序断点的保护 中断隐指令完成
寄存器内容的保护 进栈指令

(2) 中断服务

对不同的 I/O 设备具有不同内容的设备服务

(3) 恢复现场 出栈指令

(4) 中断返回 中断返回指令

五、保护现场和恢复现场

断点 中断隐指令完成

1. 保护现场

寄存器 内容中断服务程序完成

2. 恢复现场 中断服务程序 完成

中断服务程序

保护现场

其它服务程序

![](images/p09_14ffd0ca7fe2843088a8a61e7b7f3fde0344d0f264fc560f3c62931e12e20bd2.jpg)

恢复现场

中断返回

PUSH

视不同请求源而定

POP

## 中断处理过程总结

执行中断隐指令

保存断点、关中断、转入中断服务程序

转入中断服务程序

①保护现场：CPU 的主要状态，通用寄存器入栈保存

②开中断：为响应其他更高级别的中断请求，另外在中断服务程序执行完毕，再次响应

③中断处理：

④结尾部分：

关中断，以防止在恢复现场过程中被新的中断打断；

恢复现场；开放中断；中断返回。

![](images/p09_70153e0b6eb813598935495c186fcf0c3bdae821a3fa2a3cd1585c53c0931f86.jpg)

标号①～⑧表示由某一外设输入数据的控制过程。

①表示由程序启动外设，将该外设接口的“忙”标志 BS 置“1”，“准备就绪”标志 RD 清“0”；

②表示接口向外设发出启动信号；

③表示数据由外设传送到接口的缓冲寄存器；

④表示当设备动作结束或缓冲寄存器数据填满时，设备向接口送出一控制信号，将数据“准备就绪”标志RD置“1”；

⑤表示允许中断标志 EI 为 “1” 时，接口向 CPU 发出中断请求信号；

⑥表示在一条指令执行末尾 CPU 检查中断请求线，将中断请求线的请求信号接收到“中断请求”标志 IR；

⑦表示如果 “中断屏蔽” 标志 IM 为 “0” 时，CPU 在一条指令执行结束后受理外设的中断请求，向外设发出响应中断信号并关闭中断；

⑧表示转向该设备的中断服务程序入口；

⑨表示在中断服务程序通过输入指令把接口中数据缓冲寄存器的数据读至 CPU 中的寄存器；

⑩表示CPU发出控制信号C将接口中的BS和RD标志复位。

## 六、中断屏蔽技术

1. 多重中断的概念

![](images/p09_7de02df2d490e2ebe6af49f194216fdee1d0a14e9edbd8fb9bb79b3e6210ac66.jpg)

程序断点 $k + 1$ ， $l + 1$ ， $m + 1$

2. 实现多重中断的条件

(1) 提前 设置 开中断 指令

(2) 优先级别高的中断源有权中断优先级别低的中断源

![](images/p09_8f42d3e936fe4c78aefb584d9c9ae4e7ba1782389e20f6da7f116e6c85112dc0.jpg)

3. 单重中断和多重中断的服务程序流程

![](images/p09_00736b2c20ecd40ec681d35f2447ea6bae61a977c28aa2111ffcb83147236e6c.jpg)

## 4. 屏蔽技术

(1) 屏蔽触发器的作用

![](images/p09_96f973b8b6dddc863467b043866a798ab4a1773e8ebdae43c1e9b456c3394f4b.jpg)

MASK=0（未屏蔽） $MASK_{i}=1$ （屏蔽）

INTR 能被置 “1” $INTP_{i}=0$ （不能被排队选中）

## (2) 屏蔽字

16个中断源1，2，3，16按降序排列

<table><tr><td>优先级</td><td colspan="5">屏</td><td colspan="5">蔽</td><td colspan="5">字</td></tr><tr><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>2</td><td>0</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>3</td><td>0</td><td>0</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>4</td><td>0</td><td>0</td><td>0</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>5</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>6</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td> $\vdots$ </td><td></td><td></td><td></td><td></td><td></td><td></td><td> $\vdots$ </td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>15</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td></tr><tr><td>16</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr></table>

## (3) 屏蔽技术可改变处理优先等级

响应优先级 不可改变

处理优先级 可改变（通过重新设置屏蔽字）

<table><tr><td>中断源</td><td>原屏蔽字</td><td>新屏蔽字</td></tr><tr><td>A</td><td>1 1 1 1</td><td>1 1 1 1</td></tr><tr><td>B</td><td>0 1 1 1</td><td>0 1 0 0</td></tr><tr><td>C</td><td>0 0 1 1</td><td>0 1 1 0</td></tr><tr><td>D</td><td>0 0 0 1</td><td>0 1 1 1</td></tr></table>

响应优先级 A→B→C→D 降序排列
处理优先级 A→D→C→B 降序排列

![](images/p09_6d224cb725c565516240092b5ba8e05ef5b3071006bb74a53843619c0f2b027c.jpg)

CPU 执行程序轨迹（原屏蔽字）

处理优先级 A→D→C→B 降序排列

![](images/p09_3a021667503e9c6b5b7d2abea4a3bc8e05ee0a0f71d8745d5a9e49e50d5209f7.jpg)

CPU 执行程序轨迹（新屏蔽字）

<table><tr><td>中断源</td><td>新屏蔽字</td></tr><tr><td>A</td><td>1 1 1 1</td></tr><tr><td>B</td><td>0 1 0 0</td></tr><tr><td>C</td><td>0 1 1 0</td></tr><tr><td>D</td><td>0 1 1 1</td></tr></table>

## (4) 屏蔽技术的其他作用

可以人为地屏蔽某个中断源的请求便于程序控制

【例】下列选项中，能引起外部中断的事件是
A. 键盘输入    B. 除数为0
C. 浮点运算下溢    D. 访存缺页

参考答案：A

【例】中断屏蔽码的作用是（）。  
A.暂停外设对主机的访问  
B.暂停对某些中断的处理

C. 暂停对一切中断的处理  
D. 暂停CPU对主存的访问

参考答案：B

## 6.3.3 DMA 方式

## 一、DMA 方式的特点

1. DMA 和程序中断两种方式的数据通路

![](images/p09_640e69c6d315d88ae951c3ead4ec13c704c1fe1718f6086153f8a2b87f2bb5d2.jpg)

主存和 I/O 之间有一条直接数据通道

不中断现行程序

周期挪用（周期窃取）

CPU 和 I/O 并行工作

![](images/p09_cf148f90ef5c6bdd5f305d574b40b6ecdb6e913c72d9210fca7e2213de9511f6.jpg)

直接存储器访问（Direct Memory Access）DMA方式是为了在主存储器与I/O设备间高速交换批量数据而设置的。

基本思想：

通过硬件控制实现主存与 I/O 设备间的直接数据传送，在传送过程中无需 CPU 的干预。
数据传送是在 DMA 控制器控制下进行的，
优点：速度快。有利于发挥 CPU 的效率。

2. DMA 与主存交换数据的三种方式
(1) 停止 CPU 访问主存
控制简单
CPU 处于不工作状态或保持状态
未充分发挥 CPU 对主存的利用率

![](images/p09_dc9798d2faeb54f6f4bc6b3af3a464fe97d4a531e79398a5e658a629557e661f.jpg)

(2) 周期挪用（或周期窃取）
DMA 访问主存有三种可能
CPU 此时不访存
CPU 正在访存
CPU 与 DMA 同时请求访存
此时 CPU 将总线控制权让给 DM(3) DMA 与 CPU 交替访问

![](images/p09_bba13e2b71f38a96e6e57c11befb2f3ad1f312815951425be73dec5e29b6c69b.jpg)

![](images/p09_dd3e277756d1905f2ce00bdea6fe1273ec15b6bf1c45cf84b094599cd35313f9.jpg)

所有指令执行过程中的一个基准时间

![](images/p09_d6298ba58ab7f6d402becac37c852a7e55caf7e1b809e0f85e2363560173edaf.jpg)

不需要 申请建立和归还 总线的使用权

## 二、DMA 接口的功能和组成

1. DMA 接口功能

(1) 向 CPU 申请 DMA 传送

(2) 处理总线 控制权的转交

(3) 管理 系统总线、控制 数据传送

(4) 确定 数据传送的 首地址和长度

修正 传送过程中的数据 地址 和 长度

(5) DMA 传送结束时，给出操作完成信号

## 2. DMA 接口组成

![](images/p09_58945d9ae2d78ac7fae16944059e5117b5f582b571c7466147d79ee247cf80e9.jpg)

## 三、DMA 的工作过程

1. DMA 传送过程

预处理、数据传送、后处理

(1) 预处理

通过几条输入输出指令预置如下信息

通知 DMA 控制逻辑传送方向（入/出）

设备地址 $\rightarrow$ DMA 的 DAR

主存地址 $\rightarrow$ DMA 的 AR

传送字数 $\rightarrow$ DMA 的 WC

(2) DMA 传送过程示意

![](images/p09_4adbee1ab8bc8efe7fb4afaa7d48ca8577015b734b409eab409551aa0e13da6a.jpg)

## (3) 数据传送过程（输入）

![](images/p09_5c48476ecf7bfed2b4c5396501d718511fa7fb29177b7b87d4fb281bd7bca502.jpg)

## (4) 数据传送过程（输出）

![](images/p09_4c8ea37f44226f486458680d31cb1de5a79091a0c4b4b32903df70b2bb250fb7.jpg)

(5) 后处理

校验送入主存的数是否正确

是否继续用 DMA

测试传送过程是否正确，错则转诊断程序

由中断服务程序完成

## 2. DMA 接口与系统的连接方式

(1) 具有公共请求线的 DMA 请求

![](images/p09_99f7f9366ea5122ffb7822217f95f7f2e6b818bbf30f655efc6e010942a5a20d.jpg)

## (2) 独立的 DMA 请求

![](images/p09_ce8681ab38234abe5a1bf34cce47f8ef67e14b14a234ed09b847c66e18484cc7.jpg)

3. DMA 方式与程序中断方式的比较

(1) 数据传送 程序 硬件

(2) 响应时间 指令执行结束 存取周期结束

(3) 处理异常情况 能 不能

(4) 中断请求 传送数据 后处理

(5) 优先级 低 高

## 四、DMA 接口的类型

## 1. 选择型

在物理上连接多个设备

在逻辑上只允许连接一个设备

![](images/p09_84207a57fde68b14bf17399c2c291a3a84f1210fc2177bcef75d80222b5f5758.jpg)

## 2. 多路型

在物理上连接多个设备

在逻辑上允许连接多个设备同时工作

![](images/p09_ce6446c2a034e7aeb382fd28138d76829c68c7d373c7252cac4851e9973d7ff2.jpg)

3. 多路型 DMA 接口的工作原理

![](images/p09_7277f20c6ac13b23088f0695037c617c9d5d09e95c54899a326bc8ec4071ceb9.jpg)

三种方式的 CPU 工作效率比较

![](images/p09_93ba9dc079e1bc36daac88244664fd47472df8b0f3dcba7cee2a72b74426dedb.jpg)

【例】DMA方式将建立一条直接数据通路，它位于（）。A. I/O设备和主存之间 B. 两个I/O设备之间C. I/O设备和CPU之间 D. CPU和主存之间

参考答案：A

【例】某计算机的 CPU 主频为 500MHz，CPI 为 5（即执行每条指令平均需要 5 个时钟周期）。假定某外设的数据传输率为 0.5MB/s，采用中断方式与主机进行数据传送，以

32 位为传输单位，对应的中断服务程序包含 18 条指令，中断服务的其他开销相当于 2 条指令的执行时间。请回答下列问题，要求给出计算过程。

CPU 主频为 500MHz，CPI 为 5，外设的数据传输率为 0.5MB/s，以 32 位为传输单位，中断服务程序包含 18 条指令，其他开销相当于 2 条指令。

（1）在中断方式下，CPU 用于该外设 I/O 的时间占整个 CPU 时间的百分比是多少？

CPU 主频为 500MHz，CPI 为 5

(2)当该外设的数据传输率达到5MB/s时,改用DMA方式传送数据。假定每次DMA传送块大小为5000B,且DMA预处理和后处理的总开销为500个时钟周期,则CPU用于该外设I/O的时间占整个CPU时间的百分比是多少?（假定DMA与CPU之间没有访存冲突）

主频为 500MHz，CPI 为 5

数据传输率为 0.5MB/s，以 32 位为传输单位

中断服务程序 18 条指令，其他开销 2 条指令

当外设的数据传输率为 0.5MB/s，外设每秒申请的中断次数=0.5MB/4B=125000

每次中断的花费的时钟周期数：

(18+2) ×5=100

1秒钟内用于中断的开销 $= 100\times 125000 = 12500000$ 个时钟周期

CPU 每秒的时钟周期数=500M

CPU 用于该外设 I/O 的时间占整个 CPU 时间的百分比是：12.5M/500M=2.5%

DMA 传送开销：

每次DMA传送需要CPU开销 $= 500$ 个时钟周期

每秒 DMA 传送次数=5MB/5000B=1000 次

CPU 用于 DMA 的总开销=

$1000 \times 500 = 500000$ 个时钟周期

CPU 用于该外设 I/O 的时间占整个 CPU 时间的百分比是=0.5M/500M=0.1%

## 本章总结

1、性能计算

2、概念分析

3、常识问题

![](images/p09_a1180ce142559e7207e02636362ebe84b344f92ff6cbdaf49398795341c360a0.jpg)

包邮到家,线上5分/张打印
下单备注:有机研 送草稿纸

![](images/p09_412a7353b7be0fc8bb46dc58fc1398d7d88bba4ad67fa8c58822444f461b0ad9.jpg)

## 最幸福的事， 就是陪你考上

官方订阅号

官方微博

---

<!-- 分块 10: p515-574 -->

新东方在线

![](images/p10_f1287b3aa2b5f78c9c0ad90ea36f8b89fc6e5b36cca67133e4eb0c03deb47cae.jpg)

计算机习题带刷讲义

![](images/p10_beec6d596411a6d227f3ed575133a390f00242d212083f6900075d4823fa307b.jpg)

# 《计算机习题带刷课程讲义》

使用说明：讲义与基础课程配合使用，该讲义并非老师逐字稿。请同学们结合老师课程讲解，适当补充笔记。

祝备考顺利！

新东方在线

包邮到家,线上5分/张打印
下单备注:有机研 送草稿纸

配套课程公众号[研大] 联系微信1931637888

## 新东方在线

## 目录

数据结构习题带刷 …… 1
第一章 概述 …… 1
第一节 数据结构与算法的基本概念 …… 1
第二节 算法的效率度量 …… 2
第二章 线性表 …… 6
第一节 线性表的定义 …… 6
第二节 线性表的顺序表示和实现 …… 6
第三节 线性表的链式表示和实现 …… 7
第三章 栈和队列 …… 11
第一节 栈 …… 11
第二节 队列 …… 16
第四章 串 …… 21
第一节 串的基本定义和基本操作 …… 21
第二节 串的模式匹配-KMP算法 …… 22
第五章 数组和广义表 …… 24
第一节 数组 …… 24
第六章 树和二叉树 …… 27
第一节 树 …… 27
第二节 二叉树 …… 27
第三节 遍历二叉树和线索二叉树 …… 29
第四节 树和森林 …… 34
第五节 哈夫曼树及其应用 …… 35
第七章 图 …… 38
第一节 图的定义和术语 …… 38
第二节 图的存储结构 …… 39

## 新东方在线

第三节 图的遍历....41
第四节 最小生成树....43
第五节 有向无环图及其应用....45
第六节 最短路径....49
第八章 查找....51
第一节 查找相关概念....51
第二节 动态查找....52
第三节 哈希表（散列表）....55
第九章 排序....57
第一节 排序相关概念....57
第二节 插入排序....57
第三节 交换排序....59
第四节 选择排序....60
第五节 归并排序....61
第六节 内部排序方法比较....62
计算机组成原理习题带刷....66
第一章 计算机系统概述....68
考点聚焦 1、存储逻辑....68
考点聚焦 2、性能指标....70
第二章 数值的表示与计算....73
考点聚焦 1、定点数....73
考点聚焦 2、运算部件....78
考点聚焦 3、浮点数的表示和运算....79
考点聚焦 4、C语言中的数值计算....82
第三章 存储的层次结构....87
考点聚焦 1、DRAM 和 SRAM....87

考点聚焦 2、CPU 和存储器的连接....91
考点聚焦 3-1、多体交叉....93
考点聚焦 3-2、外存储器....94
考点聚焦 3-3、Cache（高速缓存）....95
考点聚焦 4、虚拟存储器....99
第四章 指令系统....108
考点聚焦 1、指令扩展....108
考点聚焦 2、寻址方式....110
考点聚焦 3、CISC 和 RISC....114
第五章 中央控制器....116
考点聚焦 1、数据通路....116
考点聚焦 2、微程序控制器....122
考点聚焦 3、指令流水线....124
第六章 总线和输入输出系统....139
考点聚焦 1、总线性能....139
考点聚焦 2、总线事务与定时....142
考点聚焦 3、IO 接口（控制器）....144
考点聚焦 4、中断和异常....145
考点聚焦 5、DMA....150
操作系统习题带刷....154
第一章 操作系统概述....155
考点聚焦 1、操作系统基本概念....155
考点聚焦 2、程序运行环境....160
考点聚焦 3、操作系统结构....164
考点聚焦 4、操作系统引导....166
第二章 进程管理....167

考点聚焦 1、进程概念....167
考点聚焦 2、进程的状态....171
考点聚焦 3、进程控制、组织和通信....173
考点聚焦 4、线程概念....175
考点聚焦 5、同步与互斥....179
考点聚焦 6、调度概念....187
考点聚焦 7、典型调度算法....190
考点聚焦 8、死锁....191
第三章 存储管理....194
考点聚焦 1、存储的基本概念....194
考点聚焦 2、连续分配方式....195
考点聚焦 3、离散分配方式....196
考点聚焦 4、虚拟存储管理....199
第四章 文件管理....204
考点聚焦 1、文件和目录概念....204
考点聚焦 2、文件的物理结构....206
第五章 输入输出管理....211
考点聚焦 1、I/O 控制方式....211
考点聚焦 2、I/O 软件层次结构....211
考点聚焦 3、磁盘存储器....213
计算机网络习题带刷....215
第一章 体系结构....216
考点聚焦 1 体系结构和参考模型....216
考点聚焦 2 网络协议分析—理论联系实际....218
第二章 物理层....236
考点聚焦 1 奈奎斯特定理和香农定理....236

## 新东方在线

考点聚焦2编码....237
考点聚焦3电路交换、报文交换和分组交换....237
考点聚焦4物理层设备....240
第三章 数据链路层....242
考点聚焦1滑动窗口....242
考点聚焦2随机访问介质访问控制....245
考点聚焦3数据链路层设备....247
第四章 网络层....250
考点聚焦1路由算法....250
考点聚焦2IPv4....252
考点聚焦3网络层协议....256
考点聚焦4路由协议....258
考点聚焦5网络层设备一路由器....260
第五章 传输层....265
考点聚焦1UDP....265
考点聚焦2TCP....267
第六章 应用层....272
考点聚焦1应用层....272

# 数据结构习题带刷

# 第一章 概述

## 第一节 数据结构与算法的基本概念

## 考点聚焦1 数据结构

1. 数据结构在计算机内存中的表示是指（）。  
A. 数据的存储结构 B. 数据结构  
C. 数据的逻辑结构 D. 数据元素之间的关系

2. 计算机内部数据处理的基本单位是（）。  
A. 数据 B. 数据元素  
C. 数据项 D. 数据库

3. 在数据结构中，从逻辑上可以把数据分为（）。  
A. 动态结构和静态结构 B. 紧凑结构和非紧凑结构  
C. 线性结构和非线性结构 D. 内部结构和外部结构

4. 数据结构是研究数据的（）以及它们之间的相互关系。
A. 理想结构, 物理结构
B. 理想结构, 抽象结构
C. 物理结构, 逻辑结构
D. 抽象结构, 逻辑结构

## 考点聚焦2算法

5. 计算机算法指的是（）。  
A. 计算方法 B. 排序方法  
C. 解决某一问题的有限运算 D. 调度方法

# 新东方在线

6.算法的计算量的大小称为计算的（ ）。A.效率 B.复杂性 C.现实性 D.难度

第一节参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><td>A</td><td>B</td><td>C</td><td>C</td><td>C</td><td>B</td></tr></table>

## 第二节 算法的效率度量

## 考点聚焦1时间复杂度

7.算法的时间复杂度取决于（ ）。A.问题的规模 B.待处理数据的初态C.A和B

8. 下面程序段的时间复杂度是（）。  
for(i=0;i<n;i++) {  
    for(j=1;j<m;j++) {  
    A[i][j]=0; }}  
A. 0(n) B. 0(m+n+1) C. 0(m+n) D. 0(m\*n)

9. 下面程序段的时间复杂度是（）。  
i=1;  
while(i<=n) {  
    i=i\*3;}

新东方在线 A. $0(n)$ B. $0(n \log (n))$ C. $0(\log (n))$ D. $0(\log_3 n)$

10. 下面程序段的时间复杂度是（）。  
for(i=1, s=0; i<=n; i++) {  
    t=1;  
    for(j=1; j<=i; j++) {  
    t=t\*j;  
    s=s+t;  
    }  
}  
A. 0(n) B. 0(n²) C. 0(n³) D. 0(n⁴)

11. 下面程序段的时间复杂度为（）。  
s=i=0;  
do{  
    i=i+1;  
    s=s+i;  
} while(i<=n);  
A. 0(n) B. $O(\log_{2}n)$ C. $O(n^{2})$ D. $O(n^{3/2})$

12. 下面程序段的时间复杂度为（）。  
for(i=0;i<m;i++) {  
    for(j=0;j<t;j++) {  
    c[i][j]=0;}}  
for(i=0;i<m;i++) {  
    for(j=0;j<t;j++) {

新东方在线

for $(k = 0; k < n; k++)$ {

c[i][j]=c[i][j]+a[i][k]\*b[k][j];}}   
A. $0(\mathfrak{m}*\mathfrak{n}\ast \mathfrak{t})$ B. $0(\mathfrak{m} + \mathfrak{n} + \mathfrak{t})$ C. $0(\mathfrak{m} + \mathfrak{n}\ast \mathfrak{t})$ D. $0(\mathfrak{m}*\mathfrak{n} + \mathfrak{t})$

13. 下面程序段的时间复杂度为（）。  
i=0, s=0;  
while(s<n){  
    s=s+i;  
    i++;  
    }  
A. $O(n^{1/2})$ B. $O(n^{1/3})$ C. $O(n)$ D. $O(n^{2})$

## 考点聚焦 2 空间复杂度

14.算法的空间复杂度指的是（ ）。A.算法执行过程中所需要的存储空间B.算法程序中指令一共有多少条C.算法程序所占的存储空间的大小D.算法程序的大小

15.算法原地工作是指 $S(n) = (\quad)$ 。A. $0(1)$ B. $0(n)$ C. $0(n\log_2n)$ D. $0(n^2)$

新东方在线

第二节参考答案:

<table><tr><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td></tr><tr><td>C</td><td>D</td><td>D</td><td>B</td><td>A</td><td>A</td><td>A</td><td>A</td><td>A</td></tr></table>

![](images/p10_54b7380aa2654a7c5821102d7efdb607cf81e2de0edc9997c178682d4db7abe8.jpg)

线上5分/页打印，包邮到家操作简单，一看就会

# 第二章 线性表

## 第一节 线性表的定义

## 考点聚焦1 线性表的基本概念

1. 线性表是具有 n 个（）的有限序列（n≥0）。
A. 表元素    B. 字符    C. 数据元素    D. 数据项

2. 在线性表中，除开始元素外，每个元素（）。  
A. 只有唯一的前趋元素 B. 只有唯一的后继元素  
C. 有多个前趋元素 D. 有多个后继元素

第一节参考答案:

<table><tr><td>1</td><td>2</td></tr><tr><td>C</td><td>A</td></tr></table>

## 第二节 线性表的顺序表示和实现

## 考点聚焦1 顺序表的基本概念

3. 线性表的顺序存储结构是一种（）。  
A. 随机存取的存储结构 B. 顺序存取的存储结构  
C. 索引存取的存储结构 D. 散列存取的存储结构

4. 一个顺序表所占用的存储大小与（）无关。
A. 表的长度    B. 元素的存放顺序
C. 元素的类型    D. 元素中各字段的类型

## 考点聚焦2 顺序表的基本操作

5. 在 n 个结点的顺序表中，算法的时间复杂度是 0(1) 的操作是（）。  
A. 访问第 i 个结点（1<=i<=n）和求第 i 个结点的直接前驱  
B. 在第 i 个结点后插入一个新结点（1<=i<=n）  
C. 删除第 i 个结点（1<=i<=n）  
D. 将 n 个结点从小到大排序

6. 从一个长度为 n 的顺序表中删除第 i 个元素（ $1 \leqslant i \leqslant n$ ）时，需向前移动（）个元素。
A. n-i B. $n-i+1$ C. n-i-1 D. i

7. 有 127 个元素的顺序表中插入一个新元素并保持原来顺序不变, 平均要移动 ( ) 个元素。
A. 8 B. 63.5 C. 63 D. 7

第二节参考答案:

<table><tr><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td></tr><tr><td>A</td><td>B</td><td>A</td><td>A</td><td>B</td></tr></table>

## 第三节 线性表的链式表示和实现

## 考点聚焦1链表的基本概念

8. 线性表采用链式存储时，其地址（）。  
A. 必须是连续的 B. 部分地址必须是连续的  
C. 一定是不连续的 D. 连续与否均可以

9. 线性表的链接实现有利于（）运算。
A. 读表元素 B. 插入 C. 查找 D. 定位

10. 线性表 L 在（）情况下适用于使用链式结构实现。
A. 需经常修改 L 中的结点
B. 需不断对 L 进行删除插入
C. L 中含有大量的结点
D. L 中结点结构复杂

## 考点聚焦2单链表的基本概念

11. 单链表中，增加一个头结点的目的是为了（）。  
A. 使单链表至少有一个结点 B. 标示表结点中首结点的位置  
C. 方便运算的实现 D. 说明单链表是线性表的链式存储

## 考点聚焦3单链表的基本操作

12. 已知单链表上一结点的指针为 p，则删除该结点后继的正确操作语句是（）。  
A. s = p->next; p = p->next; free(s);  
B. p = p->next; free(p);  
C. s = p->next; p->next = s->next; free(s);  
D. p = p->next; free(p->next);

13. 设单链表中指针 p 指着结点 A，若要删除 A 之后的结点（若存在），则需要修改指针的操作为（）。A. p->next=p->next->next B. p=p->next C. p=p->next->next D. p->next=p

## 考点聚焦4 双链表的基本概念

14. 若线性表最常用的操作是存取第 i 个元素及其前趋的值，则采用（）存储方式节省时间。
A. 单链表 B. 双链表 C. 单循环链表

## 考点聚焦5 双链表的基本操作

15. 在双向链表存储结构中，删除 p 所指的结点时须修改指针（）。  
A. p->next->prior=p->prior; p->prior->next=p->next;  
B. p->next=p->next->next; p->next->prior=p;  
C. p->prior->next=p; p->prior=p->prior->prior;  
D. p->prior=p->next->next; p->next=p->prior->prior;

16. 设指针变量 p 指向双向链表中结点 A，指针变量 s 指向被插入的结点 X，则在结点 A 的后面插入结点 X 的操作序列为（）。A. p->next = s; s->prior = p; p->next->prior = s; s->prior = p->next；B. s->prior = p; s->next = p->next；p->next = s；s->next->prior = s；C. p->prior = s; p->next ->prior = s; s->prior = p; s->next = p->prior；D. s->prior = p; s->next = p->next；p->next = s；p->next->prior = s；

## 考点聚焦6 单循环链表的基本概念

17. 非空的循环单链表 head 的尾结点 p 满足（）。  
A. p->next = head B. p->next = NULL  
C. p = NULL D. p = head

## 新东方在线

## 第三节参考答案：

<table><tr><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td><td>16</td></tr><tr><td>D</td><td>B</td><td>B</td><td>C</td><td>C</td><td>A</td><td>B</td><td>A</td><td>B</td></tr></table>

## 第三章 栈和队列

## 第一节 栈

## 考点聚焦1栈的定义

1. 栈的插入和删除操作在（）进行。
A. 栈顶    B. 栈底    C. 任意位置    D. 指定位置

2. 一个栈的进栈序列是 a, b, c, d, e，则栈的不可能的输出序列是（）。A. edcba B. decba C. dceab D. abcde

3. 设一数列的顺序为 1, 2, 3, 4, 5, 6，通过栈操作可以得到（）的输出序列。
A. 3, 2, 5, 6, 4, 1
B. 1, 5, 4, 6, 2, 3
C. 6, 4, 3, 2, 5, 1
D. 3, 5, 6, 2, 4, 1

4. 设 n 个元素 1, 2, …, n (n > 100)，按从小到大顺序进栈，出栈序列为 p1, p2, …, pn，若 p1 = 10，则 p2 的值不可能出现的元素个数为（）。A. n - 9 B. n - 10 C. 9 D. 8

5. 若让元素 1, 2, 3, 4, 5 依次进栈，则出栈次序不可能出现在（）种情况。
A. 5, 4, 3, 2, 1
B. 4, 3, 1, 2, 5
C. 2, 1, 5, 4, 3
D. 2, 3, 5, 4, 1

6. 若一个顺序栈中元素为 n 个，继续做进栈运算会发生上溢，则说明该栈的最大容量是（）。A. n-1 B. n C. n+1 D. n/2

## 考点聚焦3 顺序栈的基本操作

7. 顺序栈 s 的 GetTop(s, e) 操作是用 e 返回 s 的栈顶元素，则下列（）是正确的操作。
A. e=\*(s.top)    B. e=\*(s.top-1)
C. e=\*(-s.top)    D. e=s.top-1

8. 若一个栈以向量 V[1...n] 存储，初始栈顶指针 top 为 n+1，则下面 x 进栈的正确操作是（）。A. top=top+1; V[top]=x; B. V[top]=x; top=top+1; C. top=top-1; V[top]=x; D. V[top]=x; top=top-1;

9. 假设利用数组 a[n] 顺序存储一个栈，用 top 表示栈顶指针，用 top==-1 表示栈空，并已知栈未满，当元素 x 进栈时所执行的操作为（）。A. a[--top] = x B. a[top-->] = x C. a[++top] = x D. a[top++] = x

10. 设有一个空栈，栈顶指针为 1000H，每个元素需要一个存储空间，执行 push, push, pop, push, pop, push, pop, push 操作后，栈顶指针的值为（）。A. 1002H B. 1003H C. 1004H D. 1005H

## 考点聚焦4链栈的基本概念

11. 和顺序栈相比，链栈有一个比较明显的优势（）。  
A. 通常不会出现栈满的情况 B. 通常不会出现栈空的情况  
C. 插入操作更容易实现 D. 删除操作更容易实现

12. 设带有头结点的栈的链式存储结构，其头结点为 head，则其判空条件是（）。A. head == 0 B. head->next == 0 C. head->next == head D. head != 0

## 考点聚焦5链栈的基本操作

13. 向一个栈顶指针为 hs 的链栈中插入一个 s 结点时，应执行的操作为（）。A. hs->next = s; B. s->next = hs; hs = s; C. s->next = hs -> next; hs->next = s; D. s->next = hs; hs = hs->next;

14. 链栈执行 pop 操作，并将出栈的元素存在 x 中，应该执行（）。  
A. x=top; top=top->next B. x=top->data  
C. top=top->next; x=top->data D. x=top->data; top=top->next

## 考点聚焦6共享栈的基本概念

15. 由两个栈共享一个向量空间的好处是（）。  
A. 减少存取时间，降低下溢发生的几率  
B. 节省存储空间，降低上溢发生的几率  
C. 减少存取时间，降低上溢发生的几率  
D. 节省存储空间，降低下溢发生的几率

16. 若栈采用顺序存储方式存储, 现两栈共享空间 V[1..m], top[i] 代表第 i 个栈 (i=1,

2）栈顶，栈1的底在v[1]，栈2的底在V[m]，则栈满的条件是（ ）。A.top[2]-top[1]=0; B.top[1]+1=top[2];C.top[1]+top[2]=m; D.top[1]=top[2];

17. 设有一个顺序共享栈 Share[0:n-1]，其中第一个栈顶指针 top1 的初值为 n-1，第二个栈顶指针 top2 的初值为 0，则判断共享栈满的条件是（）。A. top2 - top1 == 1 B. top1 - top2 == 1 C. top1 == top2 D. 以上都不对

## 考点聚焦 7 括号匹配的检验

18. 设计一个判别表达式中左、右括号是否配对出现的算法，采用（）数据结构最佳。
A. 线性表的顺序存储结构 B. 队列
C. 线性表的链式存储结构 D. 栈

## 考点聚焦8表达式求值

19. 表达式 $3*2^{(4+2*2-6*3)-5}$ 求值过程中当扫描到 6 时，对象栈和算符栈为（），其中 ^ 为乘幂。
A. 3, 2, 4, 1, 1; (\*^ (+ \* - B. 3, 2, 8; (\*^- C. 3, 2, 4, 2, 2; (\*^- D. 3, 2, 8; \*^-

## 考点聚焦 9 中缀表达式转后缀表达式

20. 表达式 $a*(b+c)-d$ 的后缀表达式是（ ）。  
A. abcd\*+- B. abc\*\*d- C. abc\*\*d- D. -+\*abcd

## 考点聚焦10递归

21.执行完下列语句段后，i值为（）。  
int f(int x){  
return((x>0)?x\*f(x-1):2);  
}  
int i;  
i=f(f(1));  
A. 2 B. 4 C. 8 D.无限递归

22. 递归过程或函数调用时，处理参数及返回地址，要用一种称为（）的数据结构。
A. 队列    B. 多维数组    C. 栈    D. 线性表

23. 将递归算法转换成非递归算法时，除了单向递归和尾递归的情况外，通常需要使用（）保存中间结果。
A. 链表    B. 栈    C. 队列    D. 顺序表

第一节参考答案：

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr><tr><td>A</td><td>C</td><td>A</td><td>D</td><td>B</td><td>B</td><td>B</td><td>C</td><td>C</td></tr><tr><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td><td>16</td><td>17</td><td>18</td></tr><tr><td>A</td><td>A</td><td>B</td><td>B</td><td>D</td><td>B</td><td>B</td><td>A</td><td>D</td></tr><tr><td>19</td><td>20</td><td>21</td><td>22</td><td>23</td><td rowspan="2" colspan="4"></td></tr><tr><td>D</td><td>B</td><td>B</td><td>C</td><td>B</td></tr></table>

## 第二节 队列

## 考点聚焦1队列的定义

24. 栈和队列具有相同的（）。  
A. 抽象数据类型 B. 逻辑结构  
C. 存储结构 D. 运算

25. 栈和队列的共同点是（）。  
A. 都是先进后出 B. 都是后进先出  
C. 只允许在端点处插入和删除元素 D. 没有共同点

26. 队列操作的原则是（）。  
A. 先进先出 B. 后进先出 C. 只能进行插入 D. 只能进行删除

27. 若有一个栈的输入序列是 1, 2, 3, …, n，输出序列的第一个元素是 n，则第 i 个输出元素是（）。A. n-i B. n-i-1 C. n-i+1 D. 不确定

28. 设栈 S 和队列 Q 的初始状态为空，元素 e1、e2、e3、e4、e5 和 e6 依次进入栈 S，一个元素出栈后即进入 Q，若 6 个元素出队的序列是 e2、e4、e3、e6、e5 和 e1，则栈 S 的容量至少应该是（）。A. 2 B. 3 C. 4 D. 6

29. 依次读入数据元素序列 $\{a, b, c, d, e, f, g\}$ 进栈，每进一个元素，机器可要求下一个元素进栈或出栈，如此进行，则栈空时弹出的元素构成的序列是以下哪些序列（）。A. $\{d, e, c, f, b, g, a\}$ B. $\{f, e, g, d, a, c, b\}$ C. $\{e, f, d, g, b, c, a\}$ D. $\{c, d, b, e, f, a, g\}$

## 考点聚焦2 双端队列

30. 已知输入序列为 abcd 经过输出受限的双向队列后能得到的输出序列有（）。A. dacb B. cadb C. dbca D. bdac

31. 若以 1234 作为双端队列的输入序列，则既不能由输入受限的双端队列得到，也不能由输出受限的双端队列得到的输出序列是（）。A. 1234 B. 4132 C. 4231 D. 4213

## 考点聚焦3链队列的基本概念

32. 用单链表表示的链式队列的队头在链表的（）位置。
A. 链头    B. 链尾    C. 链中

33. 最不适合做链式队列的链表是（）。  
A. 只带队首指针的非循环双链表 B. 只带队首指针的循环双链表 C. 只带队尾指针的循环双链表 D. 只带队尾指针的循环单链表

## 考点聚焦4链队列的基本操作

34. 用链接方式存储的队列，在进行删除运算时（）。  
A. 仅修改头指针 B. 仅修改尾指针  
C. 头、尾指针都要修改 D. 头、尾指针可能都要修改

35. 在一个链队列中，假设队头指针为 front，队尾指针为 rear，s 所指向的元素需要入队，则需要执行的操作为（）。  
A. front = s; front = front -> next;  
B. s -> next = front -> next; front = s;  
C. rear -> next = s; rear = s;  
D. rear -> next = s; s -> next = null; rear = s;

## 考点聚焦5 循环队列的基本概念

36. 假设以数组 A[m] 存放循环队列的元素，其头尾指针分别为 front 和 rear，则当前队列中元素个数为（）。A. (rear-front+m)%m B. rear-front+1 C. (front-rear+m)%m D. (rear-front)%m

37. 设指针变量 p 指向双向链表中结点 A，指针变量 s 指向被插入的结点 X，则在结点 A 的后面插入结点 X 的操作序列为（）。A. p->next = s; s->prior = p; p->next->prior = s; s->prior = p->next；B. s->prior = p; s->next = p->next；p->next = s；s->next->prior = s；C. p->prior = s; p->next ->prior = s; s->prior = p; s->next = p->prior；D. s->prior = p; s->next = p->next；p->next = s；p->next->prior = s；

## 考点聚焦 6 循环队列的基本操作

38. 循环队列 A[0...m-1] 存放其元素值，用 front 和 rear 分别指向队头元素和队尾元素下一位，则当前队列中的元素数是（）。A. (rear-front+m)%m B. rear-front+1

C. rear-front-1 D. rear-front

39. 循环队列存储在数组 A[0....m] 中，则入队时的操作为（）。A. rear=rear+1 B. rear=(rear+1) mod (m-1) C. rear=(rear+1) mod m D. rear=(rear+1) mod (m+1)

40. 循环队列中是否可以插入下一个元素（）。  
A. 与曾经进行过多少次插入操作有关  
B. 只与队尾指针的值有关，与队头指针的值无关  
C. 只与数组大小有关，与队首指针和队尾指针的值无关  
D. 与队头指针和队尾指针的值有关

41. 若用数组 A[0..5] 来实现循环队列，且当前 rear 和 front 的值分别是 1 和 5。当从队列中删除一个元素，再加入两个元素后，rear 和 front 的值分别是（）。A. 3, 4 B. 3, 0 C. 5, 0 D. 5, 1

42. 在循环队列中，若 front 与 rear 分别表示队头元素和队尾元素的位置，则判断循环队列空的条件是（）。A. front==rear+1 B. rear==front+1 C. front==rear D. front==0

43. 循环队列用数组 A[0..m-1] 存放其元素值，已知其头尾指针分别是 front 和 rear，则当前队列中的元素个数是（）。A. (rear-front+m)%m B. rear-front+1 C. rear-front-1 D. rear-front

## 新东方在线

## 第二节参考答案:

<table><tr><td>24</td><td>25</td><td>26</td><td>27</td><td>28</td><td>29</td><td>30</td><td>31</td></tr><tr><td>B</td><td>C</td><td>A</td><td>C</td><td>B</td><td>AD</td><td>BD</td><td>C</td></tr><tr><td>32</td><td>33</td><td>34</td><td>35</td><td>36</td><td>37</td><td>38</td><td>39</td></tr><tr><td>A</td><td>A</td><td>D</td><td>D</td><td>A</td><td>B</td><td>A</td><td>D</td></tr><tr><td>40</td><td>41</td><td>42</td><td>43</td><td rowspan="2" colspan="4"></td></tr><tr><td>D</td><td>B</td><td>C</td><td>A</td></tr></table>

## 第四章 串

## 第一节 串的基本定义和基本操作

## 考点聚焦1 串的基本概念

1. 下面关于串的叙述中，哪一个是不正确的（）。  
A. 串是字符的有限序列  
B. 空串是由空格构成的串  
C. 模式匹配是串的一种重要运算  
D. 串既可以采用顺序存储，也可以采用链式存储

2.串是一种特殊的线性表，其特殊性体现在（）。A.数据元素是一个字符 B.可以顺序存储C.数据元素可以是多个字符 D.可以链接存储

3. 若串 S='software'，其子串的数目是（）。A. 8 B. 37 C. 36 D. 9

4.串的长度是指（ ）。A.串中所含不同字母的个数 B.串中所含字符的个数C.串中所含不同字符的个数 D.串中所含非空格字符的个数

## 考点聚焦 2 串的基本操作

5. 设有两个串 p 和 q，其中 q 是 p 的子串，求 q 在 p 中首次出现的位置的算法称为( )。
A. 求子串    B. 连接    C. 匹配    D. 求串长

新东方在线

第一节参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>B</td><td>A</td><td>B</td><td>B</td><td>C</td></tr></table>

## 第二节 串的模式匹配-KMP算法

考点聚焦 1 经典模式匹配算法-BRUTE FORCE

6. 设有两个串 S1 和 S2，求 S2 在 S1 中首次出现的位置的运算称为（）。A. 求子串 B. 判断是否相等 C. 模式匹配 D. 连接

## 考点聚焦 2 KMP 算法

7.串'ababaaababaa'的next数组为（ ）。  
A.012345678999 B.012121111212  
C.0123012322345 D.011234223456

8.串'ababaabab'的nextval为（ ）。A.010104101 B.010102101C.010100011 D.010101011

9. 模式串 = 'abcaabbcabcaabdab'，该模式串的 next 数组的值为（），nextval 数组的值为（）。A. 01112211123456712 B. 01112121123456112 C. 01110013101100701 D. 01112231123456712 E. 01100111011001701 F. 01102131011021701

10. 串'abaabcac'的nextval为（）。  
A. 01122312 B. 01021302  
C. 00011201 D. 01011201

## 第二节参考答案：

<table><tr><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td></tr><tr><td>C</td><td>D</td><td>A</td><td>DF</td><td>B</td></tr></table>

新东方在线

# 第五章 数组和广义表

## 第一节 数组

## 考点聚焦1 数组的定义

1. 数组 A[0…4, -1…-3, 5…7] 中含有的元素的个数（）。A. 55 B. 45 C. 36 D. 16

## 考点聚焦2 数组的存储

2. 假设以行序为主序存储二维数组 A=array[1..100, 1..100]，设每个数据元素占 2 个存储单元，基地址为 10，则 LOC[5, 5] = （）。A. 808 B. 818 C. 1010 D. 1020

3. 数组 A[0..5, 0..6] 的每个元素占五个字节，将其按列优先次序存储在起始地址为 1000 的内存单元中，则元素 A[5, 5] 的地址是（）。A. 1175 B. 1180 C. 1205 D. 1210

4. 数组 A[5][6] 的每个元素占 5 个字节，将其按行优先次序存储。假设 A[1][1] 元素的存储地址为 1000，则元素 A[5,5] 的存储地址为（）。A. 1140 B. 1145 C. 1120 D. 1125

5. 数组 A[0..7][0..9] 中，每个元素占用 3 个存储单元，起始存储地址是 1000，则数组元素 A[5][3] 的存储地址是（）。A. 1126 B. 1141 C. 1156 D. 1159

6. 若二维数组 A[0..7][0..4] 的首地址为 10000，以行优先顺序存储在计算机中，每个元素占用 5 个存储单元，则数组元素 A[4][3] 的存储地址是（）。

A. 10090 B. 10115 C. 10140 D. 10160

7. 设有数组 A[i, j]，数组的每个元素长度为 3 字节，i 的值为 1 到 8，j 的值为 1 到 10，数组从内存首地址 BA 开始顺序存放，当用以列为主存放时，元素 A[5,8] 的存储首地址为（）。A. BA+141 B. BA+180 C. BA+222 D. BA+225

8. 数组 A[1...10, -2...6, 2...8] 以行优先的顺序存储、设第一个元素的首地址是 100，每个元素占 3 个存储空间，则元素 A[5, 0, 7] 的存储地址为（）。A. 913 B. 916 C. 724 D. 727

9. 设三维数组 a[4][5][6]（下标从 0 开始），每个元素的长度是 2，则 a[2][3][4] 的地址是（）。（a[0][0][0] 的地址是 1000，数据是以行优先方式来存储）
A. 1220 B. 1174 C. 1218 D. 1172

10. 设四维数组 B[1..3, 2..8, 0..5, 1..8] 以行主序顺序方法存储在一个连续的存储空间内，每一个数据元素占一个存储单元，且 B[2, 5, 4, 3] 的存储地址是 10000，则 B[1, 2, 5, 4] 的存储地址是（）。A. 9058 B. 9529 C. 10471 D. 10942

## 考点聚焦 3 压缩存储

11. 稀疏矩阵一般的压缩存储方法有两种, 即: ( )。
A. 二维数组和三维数组 B. 三元组表和散列表

# 新东方在线

C. 三元组表和十字链表 D. 散列表和十字链表

12. 对于元素是整数(占2个字节)的对称矩阵A, 采用以行序为主的压缩存储方式(下三角), 若 A[0][0] 的地址是 400, 则元素 A[8][5] 的存储地址是 ( )。
A. 440 B. 480 C. 482 D. 582

13. 将一个 A[1…100, 1…100] 的三对角矩阵，按行优先存入一维数组 B[1…298] 中，A 中元素 A66, 65（即该元素下标 i=66, j=65），在 B 数组中的位置 K 为（）。A. 198 B. 195 C. 197 D. 196

14. 有一个 100\*90 的稀疏矩阵，非 0 元素有 10 个，设每个整型数占 2 字节，则用三元组表示该矩阵时，所需的字节数是（）。A. 60 B. 66 C. 18000 D. 33

第一节参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>B</td><td>B</td><td>A</td><td>A</td><td>D</td><td>B</td><td>B</td><td>A</td></tr><tr><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td rowspan="2" colspan="2"></td></tr><tr><td>C</td><td>B</td><td>C</td><td>C</td><td>B</td><td>B</td></tr></table>

## 第六章 树和二叉树

## 第一节 树

## 考点聚焦1 树的基本概念

1. 树最适合用来表示（）。  
A. 有序数据元素 B. 无序数据元素  
C. 元素之间具有分支层次关系的数据 D. 元素之间无联系的数据

## 考点聚焦2 树的存储结构

2. 下列存储形式中，（）不是树的存储形式？
A. 双亲表示法
B. 孩子链表表示法
C. 孩子兄弟表示法
D. 顺序存储表示法

第一节参考答案:

<table><tr><td>1</td><td>2</td></tr><tr><td>C</td><td>D</td></tr></table>

## 第二节 二叉树

考点聚焦1 二叉树的基本概念

3. 若一棵二叉树具有 10 个度为 2 的结点，5 个度为 1 的结点，则度为 0 的结点个数是（）。A. 9 B. 11 C. 15 D. 不确定

4. 一个具有 500 个结点的完全二叉树具有一个孩子的结点个数最多为（）。

A. 1 B. 250 C. 0 D. 249

5. 一个具有 1025 个结点的二叉树的高 h 为（）。  
A. 11 B. 10  
C. 11 至 1025 之间 D. 10 至 1024 之间

6. 任何一棵二叉树T，如果度为1的结点数为2，度为0结点数为11，其分支数为( )。
A. 23 B. 22 C. 24 D. 21

7. 深度为 k 的二叉树至多有（）个结点 $(k>=1)$ 。
A. 2k B. $2^{k}-1$ C. $2k+1$ D. 2k-1

8. 一棵完全二叉树上有 3001 个结点，其中叶子结点的个数是（）。A. 1500 B. 1501 C. 1000 D. 1001

9. 具有 529 个结点的完全二叉树，其叶子结点的个数（）。  
A. 256 B. 261 C. 263 D. 265

10. 已知一棵完全二叉树有 47 个结点，则该二叉树有（）个叶子结点。
A. 6 B. 12 C. 24 D. 48

11. 将有关二叉树的概念推广到三叉树，则一棵有 244 个结点的完全三叉树的高度（）。A. 4 B. 5 C. 6 D. 7

考点聚焦2 二叉树的存储结构

12. 设按照从上到下、从左到右的顺序从 1 开始对完全二叉树的结点进行顺序编号，则编号为 i 结点的左孩子结点的编号为（）。A. $2i+1$ B. 2i C. i/2 D. 2i-1

13.二叉树是非线性数据结构，所以（ ）。  
A.它不能用顺序存储结构存储  
B.它不能用链式存储结构存储  
C.顺序存储结构和链式存储结构都能存储  
D.顺序存储结构和链式存储结构都不能使用

14. 若二叉树采用二叉链表存储结构，要交换其所有分支结点左、右子树的位置，利用（）遍历方法最合适。
A. 先序    B. 中序    C. 后序    D. 层次

第二节参考答案:

<table><tr><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td></tr><tr><td>B</td><td>A</td><td>C</td><td>B</td><td>B</td><td>B</td><td>D</td><td>C</td></tr><tr><td>11</td><td>12</td><td>13</td><td>14</td><td rowspan="2" colspan="4"></td></tr><tr><td>C</td><td>B</td><td>C</td><td>C</td></tr></table>

## 第三节 遍历二叉树和线索二叉树

15. 任何一棵二叉树的叶子结点在前序、中序、后序遍历序列中的相对次序（）。  
A. 不变 B. 发生改变  
C. 不能确定 D. 以上全不对

16. 某二叉树的先序遍历序列为 abdgcefh，中序遍历序列为 dgbaechf，则它的左子树的结点数目为（）。A. 3 B. 4 C. 5 D. 6

17. 对二叉树的结点从 1 开始进行连续编号，要求每个结点的编号大于其左、右孩子的编号，同一结点的左右孩子中，其左孩子的编号小于其右孩子的编号，可采用（）次序来实现。
A. 先序
B. 中序
C. 从根开始按层次遍历
D. 后序

18. 已知二叉树的前序遍历序列为 ABCDEFG，中序遍历序列可能是（）。A. CABDEFG B. GFEDCBA C. DACEFBG D. ADCFEBGB

19. 对二叉树的结点从 1 开始进行连续编号，要求每个结点的编号大于其左、右孩子的编号，同一结点的左右孩子中，其左孩子的编号小于其右孩子的编号，可采用（）遍历实现编号。
A. 先序
B. 中序
C. 后序
D. 从根开始按层次遍历

20. 设二叉树的先序遍历序列和后序遍历序列正好相反，则该二叉树满足的条件是（）。

# 新东方在线

A. 空或只有一个结点 B. 高度等于其结点数 C. 任一结点无左孩子 D. 任一结点无右孩子

21. 一棵非空的二叉树的前序序列和后序序列正好相反，则该二叉树一定满足（）。  
A. 所有的结点均无左孩子 B. 所有结点均无右孩子  
C. 只有一个叶结点 D. 是任意一棵二叉树

22. 在二叉树结点的前序序列、中序序列和后序序列中，所有叶结点的先后顺序（ ）。  
A. 完全相同 B. 都不相同  
C. 前序和中序相同，而与后序不同 D. 中序和后序相同，而与前序不同

23. 求二叉树的前序序列和后序序列正好相反，则该二叉树一定是（）的二叉树。
A. 空或只有一个结点
B. 高度等于其结点数
C. 任一结点无左孩子
D. 任一结点无右孩子

24. 设有一表示算数表示的二叉树如下图，它所表示的算术表达式是（）。

![](images/p10_02f055dc6dffa4709536f21770f3d46679754003a5ed6029bce6c1e1b932b5f3.jpg)

A. A\*B+C/(D\*E)+(F-G) B. (A\*B+C)/(D\*E)+(F-G)
C. (A\*B+C)/(D\*E)+(F-G)) D. A\*B+C/D\*E+F-G

25. 假设二叉树采用顺序存储结构，如下图所示。

(1) 画出二叉树表示。

(2) 写出先序遍历，中序遍历，后序遍历的结果。

<table><tr><td>A</td><td>B</td><td>C</td><td>D</td><td></td><td>E</td><td>F</td><td></td><td>G</td><td>H</td><td>I</td></tr></table>

## 考点聚焦2 由遍历序列构造二叉树

26. 已知一棵二叉树结点的中序序列为 BDCEAFHG，后序序列为 DECBHGFA，则结点的先序序列为（）。A. ABCDEFGH B. DGBFHCA C. DECBGFAH D. CAFHGDB

27. 某二叉树中序序列为 A, B, C, D, E, F, G，后序序列为 B, D, C, A, F, G, E 则前序序列为（）。A. E, G, F, A, C, D, B B. E, A, C, B, D, G, F C. E, A, G, C, F, B, D D. 上面的都不对

28. 上题的二叉树对应的森林包括多少棵树（）。A. 1 B. 2 C. 3 D. 4

29. 已知一棵二叉树的中序为 CDBAGFHE，后序为 DCBGHFEA，画出这棵二叉树。

## 考点聚焦3 二叉树的线索化

30.二叉树的线索化的目的是（）。A.树的结构更完整 B.使得频繁进行求前趋和后继的操作方便

C. 使得频繁进行删除和插入方便 D. 使得便于排序

31. 线索二叉树是一种（）结构。
A. 逻辑    B. 逻辑和存储    C. 物理    D. 线性

32. 若使用二叉链表作为树的存储结构，在有 n 个结点的二叉链表中非空的链域的个数为（）。A. n-1 B. 2n-1 C. n+1 D. 2n+1

33.（）的遍历仍需要栈的支持。A. 前序线索树 B. 中序线索树 C. 后序线索树

34.二叉树在线索化后，仍不能有效求解的问题是（）。A.前序线索二叉树中求前序后继 B.中序线索二叉树中求中序后继C.中序线索二叉树中求中序前趋 D.后序线索二叉树中求后序后继

35. 将下面的森林转换为二叉树，并给出该二叉树的中序线索链表。

![](images/p10_05b217bdfbc51ec6613ba7456c0e02ae2eeb25f2436f4a7904cbf6af56bfacf8.jpg)

![](images/p10_cff8615f287216fc9126e393b54e28c762a402e461157830b0ffacc8e7b42122.jpg)

第三节参考答案:

<table><tr><td>15</td><td>16</td><td>17</td><td>18</td><td>19</td><td>20</td><td>21</td><td>22</td></tr><tr><td>A</td><td>A</td><td>D</td><td>BD</td><td>C</td><td>B</td><td>C</td><td>A</td></tr><tr><td>23</td><td>24</td><td>25</td><td>26</td><td>27</td><td>28</td><td>29</td><td>30</td></tr><tr><td>B</td><td>C</td><td>/</td><td>A</td><td>B</td><td>B</td><td>/</td><td>B</td></tr><tr><td>31</td><td>32</td><td>33</td><td>34</td><td>35</td><td></td><td></td><td></td></tr><tr><td>C</td><td>A</td><td>C</td><td>D</td><td>/</td><td></td><td></td><td></td></tr></table>

\*非选择答案参见课程

## 第四节 树和森林

## 考点聚焦1 森林与二叉树的转换

36. 设森林 F 对应的二叉树为 A，它有 n 个结点，A 的根为 q，q 的右子树结点个数为 m，森林 F 中第一棵树的结点个数是（）。A. n-m-1 B. n-m C. m+1 D. 无法确定

37. 设森林 F 中有三棵树，第一，第二，第三棵树的结点个数分别是 M1, M2 和 M3。与森林 F 对应的二叉树根节点的右子树上的结点个数是（）。A. M1 B. M1+M2 C. M3 D. M2+M3

38. 将下列由三棵树组成的森林转换成二叉树。

![](images/p10_1cfef8cdc3f669945c18b22e029a33427964f33b087cbb4235fd1d6c9de4f76e.jpg)

39. 已知二叉树的前序遍历序列是 AEFBGCDHIKJ，中序遍历序列是 EFAGBCHKIJD，求解下列问题：

(1) 画出此二叉树。

(2) 将该二叉树转换成森林。

40. 设一棵二叉树的先序序列：A B D F C E G H，中序序列：B F D A G E H C

（1）画出这棵二叉树。

(2) 画出这棵二叉树的后序线索树。

（3）将这棵二叉树转换成对应的树(或森林)。

第四节参考答案:

<table><tr><td>36</td><td>37</td><td>38</td><td>39</td><td>40</td></tr><tr><td>B</td><td>D</td><td>/</td><td>/</td><td>/</td></tr></table>

\*非选择答案参见课程

## 第五节 哈夫曼树及其应用

考点聚焦 1 哈夫曼树的基本概念

41. 设哈夫曼树中的叶子结点总数为 $\mathfrak{m}$ ，若用二叉链表作为存储结构，则该哈夫曼树中

总共有（）个空指针域。
A. 2m-1 B. 2m C. 2m+1 D. 4m

42. 下述编码中哪一个不是前缀码（）。  
A. $\{0, 10, 110, 1111\}$ B. $\{11, 10, 001, 101, 0001\}$ C. $\{00, 010, 0110, 1111\}$ D. $\{b, c, aa, ac, aba, abb, abc\}$

43.下述编码中哪一个不是前缀编码（ ）。A.00,01,10,11 B.0,1,00,11C.0,10,110,11 D.1,01,000,001

44. 由权为7,2,4,5的四个叶子结点构造一个哈夫曼树，该树的带权路径长度为( )。
A. 33 B. 36 C. 35 D. 34

第五节参考答案：

<table><tr><td>41</td><td>42</td><td>43</td><td>44</td></tr><tr><td>B</td><td>B</td><td>B</td><td>C</td></tr></table>

\*非选择答案参见课程

45. 设用于通信的电文由字符集 $\{a, b, c, d, e, f, g\}$ 中的字母构成，它们在电文中出现的频度分别为 $\{0.34, 0.12, 0.10, 0.08, 0.13, 0.20, 0.03\}$ ,

（1）如何为这7个字母设计二进制前缀编码使得电文总长最短，写出编码过程。

（2）简述赫夫曼编码的特点以及它试图达到目标。

46. 字符及其在报文中出现的频率如下表:

<table><tr><td>字符</td><td>C</td><td>A</td><td>S</td><td>T</td><td>E</td></tr><tr><td>频率</td><td>3</td><td>8</td><td>4</td><td>5</td><td>6</td></tr></table>

利用Huffman树，为这些字符设计一组最优二进制编码，要求：

（1）请在答题纸上绘出 Huffman 树，并且按 Huffman 编码规则在该树的每个分支上标上 “0” 或 “1”。

为了使答案唯一，请将Huffman树上每一层结点的权值按左小右大排列。

（2）并在答题纸上自行绘制和填写下表：

<table><tr><td>字符</td><td>C</td><td>A</td><td>S</td><td>T</td><td>E</td></tr><tr><td>Huffman 编码</td><td></td><td></td><td></td><td></td><td></td></tr></table>

（3）若接收到 1001100，这样一串 Huffman 编码，请写出其译码结果。

(4) 计算其 WPL 值。

# 第七章 图

## 第一节 图的定义和术语

## 考点聚焦1 图的定义

1. 图中有关路径的定义是（）。  
A. 由顶点和相邻顶点序列构成的边所形成的序列  
B. 由不同顶点所形成的序列  
C. 由不同边所形成的序列  
D. 上述定义都不是

2. 要连通具有 n 个顶点的有向图，至少需要（）条边。
A. n-1 B. n C. n+1 D. nlogn

3. 一个有 n 个结点的图，最少有（）个连通分量，最多有（）个连通分量。
A. 0 B. 1 C. n-1 D. n

4. 具有 8 个顶点的无向图至少应有（）条边才能确保是一个连通图。
A. 5 B. 6 C. 7 D. 8

5. 设某无向图中有 n 个顶点 e 条边，则该无向图中所有顶点的度之和为（）。A. n B. e C. 2n D. 2e

6. 具有 n 个顶点的连通图至少应有（）条边。
A. n-1 B. n C. $n(n-1)/2$ D. 2n

7. 具有 n 个顶点的完全有向图的边数为（）。

## 新东方在线

A. $n(n - 1) / 2$ B. $n(n - 1)$ C. $n^2$ D. $n^{2 - 1}$

8. 具有 6 个顶点的无向图至少应有（）条边才能确保是一个连通图。
A. 5 B. 6 C. 7 D. 8

9. 具有 n 个顶点的无向图至少应有（）条边才能确保是一个连通图。
A. n-1    B. n    C. n+1    D. 2n

第一节参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr><tr><td>A</td><td>B</td><td>BD</td><td>C</td><td>D</td><td>A</td><td>B</td><td>A</td><td>A</td></tr></table>

## 第二节 图的存储结构

## 考点聚焦 1 邻接矩阵（适用于稠密图）

10. 若使用邻接矩阵表示某有向图，则矩阵中非零元素的个数等于（）。  
A. 图中顶点的数目 B. 图中边的数目  
C. 图中边的数目的两倍 D. 无法确定

11. 下列哪一种图的邻接矩阵是对称矩阵（）。A. 有向图 B. 无向图 C. AOV 网 D. AOE 网

12. 对某个无向图的邻接矩阵来说（）。  
A. 第i行上的非零元素个数和第i列的非零元素个数一定相等  
B. 矩阵中的非零元素个数等于图中的边数

# C. 第 i 行上，第 i 列上非零元素总数等于顶点 vi 的度数

D. 矩阵中非全零行的行数等于图中的顶点数

13. 设用邻接矩阵 A 表示有向图 G 的存储结构，则有向图 G 中顶点 i 的入度为（）。  
A. 第 i 行非 0 元素的个数之和  
B. 第 i 列非 0 元素的个数之和  
C. 第 i 行 0 元素的个数之和  
D. 第 i 列 0 元素的个数之和

## 考点聚焦 2 邻接表（适用于稀疏图）

14. 设使用的邻接表表示某有向图，则顶点 vj 在表结点中出现的次数等于（）。  
A. 顶点 vj 的度 B. 顶点 vj 的出度  
C. 顶点 vj 的入度 D. 无法确定

15. 在用邻接表表示有向图的情况下, 假设 n 为图的顶点数目, e 为图的边数目, 建立图的算法的时间复杂度为 ( )。
A. $O(n+e)$ B. $O(n^{2})$ C. $O(n\times e)$ D. $O(n^{3})$

第二节参考答案:

<table><tr><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td></tr><tr><td>B</td><td>B</td><td>A</td><td>B</td><td>C</td><td>A</td></tr></table>

## 第三节 图的遍历

## 考点聚焦 1 其他存储结构

16. 在有向图的逆邻接表存储结构中，顶点 v 在表结点中出现的次数是（）。  
A. 顶点 V 的度 B. 顶点 V 的出度  
C. 顶点 V 的入度 D. 依附于顶点 V 的边数

17. 下面结构中最适于表示稀疏有向图的是（）。  
A. 邻接矩阵 B. 邻接表  
C. 邻接多重表 D. 十字链表

## 考点聚焦 2 深度优先遍历 (DFS)

18. 设无向图 G 中边的集合 $E=\{(a,b),(a,e),(a,c),(b,e),(e,d),(d,f),(f,c)\}$ ，则从顶点 a 出发进行深度优先遍历可以得到的一种顶点序列为（）。A. aebcfd B. acfebd C. aedfcb D. aedfbc

## 考点聚焦 3 广度优先遍历 (BFS)

19. 以下说法中不正确的是（）。  
A. 无向图中的极大连通子图称为连通分量  
B. 连通图的广度优先搜索中一般要采用队列来暂存刚访问过的顶点  
C. 图的深度优先搜索中一般要采用栈来暂存刚访问过的顶点  
D. 有向图的遍历不可采用广度优先搜索方法

## 第三节参考答案：

<table><tr><td>16</td><td>17</td><td>18</td><td>19</td></tr><tr><td>B</td><td>D</td><td>C</td><td>D</td></tr></table>

\*非选择答案参见课程

20. 将下图所示的无向图给出其存储结构的邻接表表示法，然后分别写出深度，广度优先遍历的结果。

![](images/p10_951c0f5a6e3fd4cf5afb5e7b2f250615291d4db890843748dc00f5ccfd3f1e7f.jpg)

21. 按下图所示，画出它的广度优先生成树和深度优先生成树

![](images/p10_9dac6e0bdd3b0f3c7196ff8844ceae6c65b7ef085e59955feeac6f8acf45001a.jpg)

22. 对下图所示的无向加权图完成下列要求：

(1) 写出它的邻接表;

（2）按克鲁斯卡尔（Kruskal）算法求其最小生成树，并给出其过程。

（3）给出从顶点a开始的深度优先搜索序列和深度优先生成树。

![](images/p10_ef6ce9b608300a0f559e3bf0a994673d9ba8c6f9e6387f39617586d466e75382.jpg)

## 第四节 最小生成树

## 考点聚焦 1 普里姆（PRIM）算法

23. 在图采用邻接表存储时，求最小生成树的 Prim 算法的时间复杂度为（）。A. $O(n)$ B. $O(n+e)$ C. $O(n^{2})$ D. $O(n^{3})$

参考答案：C

24. 使用 Prim 算法构造出下图所示的图 G 的一棵最小生成树（要求写出构造过程，设从 V1 顶点出发）。

![](images/p10_b93e0bf63e8c79b8739810aa107bee49ac98cfc00e78ee49f691878e93f3cc0e.jpg)

25. 对于下图完成下列指定操作。

（1）从顶点 A 出发，求它的深度优先搜索序列。

（2）从顶点 E 出发，求它的广度优先搜索序列。

（3）根据普利姆（Prim）算法，求它的最小生成树。

![](images/p10_839a05f6fbead5628ce3906de5bb2fbb03c82f07c7bfab1244c51ba10cfb8ee2.jpg)

## 考点聚焦2 克鲁斯卡尔（KRUSKAL）算法

26. 试写出克鲁斯卡尔算法构造下图的一棵最小生成树的过程。

![](images/p10_d8941645458290b921fc460cbfa6b57e80cf1a6f23c4761117bbbfd29ae475c9.jpg)

27. 使用克鲁斯卡尔算法构造出如图所示的图 G 的一棵最小生成树（要求写出构造过程）。

![](images/p10_f197042517a4992872a3900a523dcdbd3fb8c757971d4488ed45aaf10b552603.jpg)

28. 分别用 Prim 和 Kruskal 算法构造最小生成树。

![](images/p10_4374710216a0e2dd69e887a79531db3eb0dcfb0a26fe18394ab251f30c0b86c8.jpg)

29. 求下图的带权连通图 G 的最小生成树 (MST)，请回答下列问题：

（1）若使用克鲁斯卡尔(Kruskal)算法求图G的MST，请依次写出算法选出的边；

（2）若使用普利姆(Prim)算法，从顶点A开始求图G的MST，请依次写出算法选出的边；

(3) 图 G 的 MST 唯一吗?

![](images/p10_30458e605cd50d8a1bf68db67b61f45a43bd8c1927e876fbb57626803ebe727d.jpg)

（4）请说明在什么情况下带权连通图的 MST 才会唯一。

## 第五节 有向无环图及其应用

## 考点聚焦1 有向图描述含有公共子式的表达式

30. 用有向无环图描述表达式 $(A + B) * ((A + B) / A)$ ，至少需要顶点的数目为（ ）。  
A. 5 B. 6 C. 1 D. 4

考点聚焦 2 拓扑排序

新东方在线

31. 下图是一个有向无环图，其拓扑排序结果为（）。A. v0、v1、v2、v4、v5、v3、v6B. v1、v0、v3、v4、v5、v2、v6C. v1、v0、v3、v4、v5、v6、v2D. v1、v0、v3、v4、v6、v2、v5

![](images/p10_ee6db0fcef976c4fcb563a488efa66c2c4ffad977fb0c546136b45d7929eeb06.jpg)

32. 用 DFS 遍历一个无环有向图，并在 DFS 算法退栈返回时打印相应的顶点，则输出的顶点序列是（）。A. 逆拓扑排序 B. 拓扑排序 C. 无序的

33. 已知图的邻接矩阵为:

<table><tr><td></td><td>V1</td><td>V2</td><td>V3</td><td>V4</td><td>V5</td><td>V6</td><td>V7</td><td>V8</td><td>V9</td><td>V10</td></tr><tr><td>V1</td><td>0</td><td>1</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>V2</td><td>0</td><td>0</td><td>0</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>V3</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>V4</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>1</td><td>0</td><td>1</td><td>0</td></tr><tr><td>V5</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td></tr><tr><td>V6</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>1</td><td>0</td></tr><tr><td>V7</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td></tr><tr><td>V8</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td></tr><tr><td>V9</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td></tr><tr><td>V10</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr></table>

当用邻接表作为图的存储结构，且邻接表都按序号从大到小排序时，试写出：

（1）以顶点 V1 为出发点的唯一的深度优先遍历

（2）以顶点V1为出发点的唯一的广度优先遍历

（3）该图的拓扑序列

## 考点聚焦3 判断图中是否存在回路

34. 下面哪一方法可以判断出一个有向图是否有环（即回路）（）。  
A. 拓扑排序 B. 求最短路径  
C. 求最小生成树 D. 广度优先遍历

## 考点聚焦4关键路径

35. 在 AOE 网中，完成工程的最短时间是（）。  
A. 从源点到汇点的最长路径的长度 B. 从源点到汇点的最短路径的长度  
C. 最长的回路的长度 D. 最短的回路的长度

36. 下列关于 AOE 网的叙述中，不正确的是（）。  
A. 关键活动不按期完成就会影响整个工程的完成时间  
B. 任何一个关键活动提前完成，那么整个工程将会提前完成  
C. 所有的关键活动提前完成，那么整个工程将会提前完成  
D. 某些关键活动提前完成，那么整个工程将会提前完成

37. 关键路径是事件结点网络中（）。  
A. 最短的回路 B. 从源点到汇点的最短路径  
C. 最长的回路 D. 从源点到汇点的最长路径

38.下图所示AOE网中，其关键路径长度为（ ）。A.16 B.17 C.18 D.19

![](images/p10_5ef92925906af2e85a6f281c82f98f1fedae49f3ccc93e74f3f2cdef84b185c4.jpg)

39. 关键路径是 AOE 网络中（）。  
A. 从源点到汇点的最长路径 B. 最长回路  
C. 从源点到汇点的最短路径 D. 最短回路

40. 如下图所示的 AOE 网 (V1 表示工程的开始, V8 表示工程的结束), 假设工程从时间 0 开始, 求出所有事件和活动允许发生的最早及最晚时间, 并给出关键路径。

![](images/p10_6d1e3e11700fae2b1a8571235efd6ccb99f82bbc42e593638cb735ed00a1d36e.jpg)

41. 下列关于 AOE 网的叙述中，不正确的是（）。  
A. 某些关键活动提前，则整个工程将会提前完成  
B. 任一关键活动提前，则整个工程将会提前完成  
C. 所有关键活动提前，则整个工程将会提前完成  
D. 关键活动不按期完成会影响整个工程的完成时间

42. 有以下 AOE 网：
（1）求各事件的最早/迟发生时间 （2）求各活动的最早/迟开始时间
（3）给出其关键路径 （4）其拓扑序列共有多少种

新东方在线

![](images/p10_e430f9c70fd7683e50ccbc542b829b629f136daeead6ba43dcab5b00aaa44a2b.jpg)

第五节参考答案:

<table><tr><td>30</td><td>31</td><td>32</td><td>33</td><td>34</td><td>35</td><td>36</td><td>37</td></tr><tr><td>A</td><td>D</td><td>A</td><td>/</td><td>A</td><td>A</td><td>B</td><td>D</td></tr><tr><td>38</td><td>39</td><td>40</td><td>41</td><td>42</td><td rowspan="2" colspan="3"></td></tr><tr><td>C</td><td>A</td><td>B</td><td>A</td><td>/</td></tr></table>

\*非选择答案参见课程

## 第六节 最短路径

## 考点聚焦 1 迪杰斯特拉（DIJKSTRA）算法

43. 当各边上的权值（）时，BFS 算法可用来解决单元最短路径问题。
A. 均相等    B. 均互不相等    C. 不一定相等

参考答案：A

44. 下图的有向带权图，使用 Dijkstra（迪杰斯特拉）算法求出从顶点 0 到其余各顶点的最短路径，要求写出过程。

![](images/p10_0a94555d2dd617988f54040ed399d2e19d8b310ab8a7f22505ecddc5f1b7dcb4.jpg)

45. 用最短路径算法，求如下图中 a 到 z 的最短路径。

![](images/p10_fd4d5f780f0b838ca97bbe35d4a7b30250e9720aed5d2716d66bd06733c06e3d.jpg)

46. 试用迪杰斯特拉算法求下图中从 a 到其他顶点的最短路径。需要画图。

![](images/p10_15e965e66258778a0ad38b84f126c6c1e440ec961bfaa91152143692d15bfb71.jpg)

## 第八章 查找

## 第一节 查找相关概念

## 考点聚焦 1 顺序查找

1. 采用顺序查找法查找长度为 n 的线性表时，每个元素的平均查找长度为（）。A. n B. n/2 C. $(n+1)/2$ D. $(n-1)/2$

2. 将两个各有 n 个元素的递增有序的顺序表归并成一个有序表，最少的比较次数是（）。A. n-1 B. n C. 2n-1 D. 2n

## 考点聚焦 2 折半查找（二分查找）

3. 对具有 n 个结点的有序表中折半查找时，其时间复杂度是（）。A. $O(n \log_{2} n)$ B. $O(\log_{2} n)$ C. $O(n)$ D. $O(n^{2})$

4. 对线性表进行折半查找时, 要求线性表必须（）。  
A. 以顺序方式存储 B. 以顺序方式存储, 且结点按关键字有序排序  
C. 以链接方式存储 D. 以链接方式存储, 且结点按关键字有序排序

5. 用二分查找的速度比用顺序查找（）。  
A. 必然快 B. 必然慢 C. 相等 D. 不能确定

6. 具有 12 个关键字的有序表。折半查找的平均查找长度（）。A. 3.1 B. 4 C. 2.5 D. 5

## 考点聚焦 3 分块查找（索引顺序查找）

B. 数据分成若干块，每块内数据不必有序，但块间必须有序，每块内最大（或最小）的数据组成索引块。C. 数据分成若干块，每块内数据有序，每块内最大（或最小）的数据组成索引块D. 数据分成若干块，每块（除最后一块外）中数据个数需相同

8. 如果要求一个线性表既能较快的查找，又能适应动态变化的要求，则可采用（）。A. 分块查找 B. 顺序查找 C. 折半查找 D. 基于属性

第一节参考答案：

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>C</td><td>B</td><td>B</td><td>B</td><td>D</td><td>A</td><td>B</td><td>A</td></tr></table>

## 第二节 动态查找

## 考点聚焦1 二叉搜索树的基本操作

9. 在关键字随机分布的情况下，用二叉排序树方法进行查找，下列方法中与其平均查找长度数量级相当的是（）。A. 顺序查找 B. 折半查找 C. 分块查找 D. 均不正确

10. 设二叉排序树中关键字由 1 至 1000 的整数组成，现要查找关键字为 363 的结点，下面的关键字序列哪个不可能是在二叉排序树中查到的序列？说明原因。
(1) 51, 250, 501, 390, 320, 340, 382, 363

(2) 24, 877, 125, 342, 501, 623, 421, 363

11. 从空树起，依次插入关键字 40, 32, 12, 8, 90, 15, 62, 95, 70, 32, 14，构造一棵二叉排序树。

(1) 画出该二叉排序树

（2）画出删除该树中元素值为32的结点之后的二叉排序树。

## 考点聚焦 2 平衡二叉树 (AVL)

12. 如果希望对平衡二叉树遍历的结果是升序的，应采用（）遍历方法。
A. 先序    B. 中序    C. 后序    D. 层次

13. 平衡二叉树的平均查找长度是（）。A. $0(n^{2})$ B. $0(n \log_{2} n)$ C. $0(n)$ D. $0(\log_{2} n)$

14. 一棵深度为 $m$ 的平衡二叉树，其每个结点的平衡因子均为 0，则该树的结点个数是（）。A. $2^m$ B. $2^{m-1}$ C. $2^m - 1$ D. 无法确定

15. 在平衡二叉树中插入一个结点后造成了不平衡，设最低的不平衡结点为 A，并已知 A 的左孩子的平衡因子为 0，右孩子的平衡因子为 1，则应做（）型调整使其平衡。
A. LL    B. LR    C. RL    D. RR

16. 设有一组初始记录关键字为 $(3, 1, 4, 6, 8, 2, 5)$ ，要求构造一棵平衡二叉树，并给出构造过程。

---

<!-- 分块 11: p575-634 -->

17. m 阶 B-树是一棵（）。  
A. m 叉排序树  
B. m-1 叉平衡排序树  
C. m 叉平衡排序树  
D. m+1 叉平衡排序树

18. 在一棵非空 m 阶的 B-树上，除根之外的所有非终端结点（）。  
A. 至少有 $\lfloor m / 2 \rfloor$ 棵子树  
B. 至多有 $\lfloor m / 2 \rfloor$ 棵子树  
C. 至少有 $\lceil m / 2 \rceil$ 棵子树  
D. 至多有 $\lceil m / 2 \rceil$ 棵子树

19. 下面关于 B- 和 B+ 树的叙述中，不正确的是（）。  
A. B- 树和 B+ 树都是平衡的多叉树  
B. B- 树和 B+ 树都可用于文件的索引结构  
C. B- 树和 B+ 树都能有效地支持顺序检索  
D. B- 树和 B+ 树都能有效地支持随机检索

20. 在一棵具有 20 个关键字的 3 阶 B 树中，含关键字的结点个数至少是（）。A. 10 B. 11 C. 12 D. 13

第二节参考答案：

<table><tr><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td><td>16</td></tr><tr><td>B</td><td>/</td><td>/</td><td>B</td><td>D</td><td>C</td><td>C</td><td>/</td></tr><tr><td>17</td><td>18</td><td>19</td><td>20</td><td rowspan="2" colspan="4"></td></tr><tr><td>C</td><td>C</td><td>C</td><td>B</td></tr></table>

\*非选择答案参见课程

## 第三节 哈希表（散列表）

## 考点聚焦1 哈希表

21. 设有一组记录的关键字 $\{19, 14, 23, 1, 68, 20, 84, 27, 55, 11, 10, 79\}$ ，用链地址法构造散列表，散列函数为 H(key)=key MOD 13，散列地址为 1 的链中有（）个记录。
A. 1 B. 2 C. 3 D. 4

22. 对于线性表（7，34，55，25，64，46，20，10）进行散列存储时，若选用 H(K)=K %9 作为散列函数，则散列地址为 1 的元素有（）个。
A. 1 B. 2 C. 3 D. 4

23. 设哈希表长 M=14，哈希函数 $H(\text{key})=\text{key mod } 11$ ，表示已有 4 个元素，其关键字分别是 4, 27, 61, 84，如果用二次探测再散列处理冲突，关键字为 49 的结点的地址是（）。A. 9 B. 8 C. 3 D. 2

第三节参考答案:

<table><tr><td>21</td><td>22</td><td>23</td></tr><tr><td>D</td><td>D</td><td>A</td></tr></table>

\*非选择答案参见课程

24. 设关键字序列为 (64, 5, 95, 53, 18, 25, 65, 27, 16)，散列函数为 H(key)=key%7，采用链地址法解决冲突，请回答：

（1）画出散列表示意图（用头插法向单链表中插入结点）

（2）查找关键字 95 时，需要依次与哪些关键字比较

（3）求等概率下查找成功的平均查找长度

25. 设有一组关键字（71, 23, 73, 14, 55, 89, 33, 43, 48），采用哈希函数：

H(key)=key %10，采用开放地址的二次探测再散列方法解决冲突，试在散列地址空间中对该关键字序列(按从左到右的次序)构造哈希表，并计算在查找概率相等的前提下，成功查找的平均查找长度。

26. 设哈希 (Hash) 表的地址范围为 0～17，哈希函数为：H(K)=K MOD 16，K 为关键字，用线性探测再散列法处理冲突，输入关键字序列：(10,24,32,17,31,30,46,47,40,63,49) 构造哈希表，试回答下列问题：

（1）画出哈希表示意图。

（2）若查找关键字63，需要依次与哪些关键字比较？

（3）若查找关键字60，需要依次与哪些关键字比较？

（4）假定每个关键字的查找概率相等，求查找成功时的平均查找长度。

## 第九章 排序

## 第一节 排序相关概念

考点聚焦1 排序相关基本概念

1. 某内部排序方法的稳定性是指（）。  
A. 该排序算法不允许有相同的关键字记录  
B. 该排序算法允许有相同的关键字记录  
C. 平均时间为 $0(\mathrm{nlogn})$ 的排序方法  
D. 以上都不对

参考答案：D

## 第二节 插入排序

## 考点聚焦1 直接插入排序

2. 用直接插入排序算法对下列 4 个表进行(从小到大)排序, 比较次数最少的是( )。
A. 94, 32, 40, 90, 80, 46, 21, 69
B. 21, 32, 46, 40, 80, 69, 90, 94
C. 32, 40, 21, 46, 69, 94, 90, 80
D. 90, 69, 80, 46, 21, 32, 94, 40

参考答案：B

3. 给出关键字序列 $\{4, 5, 1, 2, 6, 3\}$ 的直接插入过程。

## 考点聚焦 2 折半插入排序

4. 折半插入排序的时间复杂度为（ ）。A. $O(n)$ B. $O(n \log n)$ C. $O(n^{2})$ D. $(n^{3})$

5. 给出关键字序列 $\{91, 65, 36, 78, 53, 98, 75\}$ 的折半插入排序过程。

## 考点聚焦 3 希尔排序（又称缩小增量排序）

6. 设一组初始记录关键字序列为(16, 25, 12, 30, 47, 11, 23, 36, 9, 18, 31)，则以增量 $d = 5$ 的一趟希尔排序结束后的结果为（）。A. 11, 23, 12, 9, 18, 16, 25, 36, 30, 47, 31B. 11, 23, 12, 9, 16, 18, 25, 36, 47, 30, 31C. 16, 23, 12, 9, 11, 18, 25, 36, 30, 47, 31C. 9, 11, 12, 16, 18, 23, 25, 30, 36, 47, 31

7. 已知序列(12, 18, 4, 3, 6, 13, 2, 9, 19, 8)。请给出采用希尔排序对该序列作升序排序的每一趟结果（步长分别为5, 3, 2, 1）

8. 对序列 $\{15, 9, 7, 8, 20, -1, 4\}$ 用希尔排序方法排序，经一趟后序列变为 $\{15, -1, 4, 8, 20, 9, 7\}$ 则该次采用的增量是（）。A. 1 B. 4 C. 3 D. 2

第二节参考答案：

<table><tr><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>C</td><td>/</td><td>A</td><td>/</td><td>B</td></tr></table>

\*非选择答案参见课程

## 第三节 交换排序

考点聚焦 1 冒泡排序

9. 一组记录（50，40，95，20，15，70，60，45，80）进行冒泡排序时，第一趟需进行相邻记录的交换的次数为（）。A. 5 B. 6 C. 7 D. 8

## 考点聚焦2快速排序

10. 快速排序在（）情况下最不利于发挥其长处。
A. 被排序的数据量太大    B. 被排序数据中含有多个相同的关键字
C. 被排序的数据完全无序    D. 被排序的数据已基本有序

11. 对下列关键字序列用快速排序法进行排序时，速度最快的情形是（）。A. $\{21, 25, 5, 17, 9, 23, 30\}$ B. $\{25, 23, 30, 17, 21, 5, 9\}$ C. $\{21, 9, 17, 30, 25, 23, 5\}$ D. $\{5, 9, 17, 21, 23, 25, 30\}$

12. 有一组数据(15,9,7,8,20,-1,7,4)，用快速排序的划分方法进行一趟划分后数据的排序为（）。A. 下面的 BCD 都不对 B. (9,7,8,4,-1,7,15,20) C. (20,15,8,9,7,-1,4,7) D. (9,4,7,8,7,-1,15,20)

第三节参考答案:

<table><tr><td>9</td><td>10</td><td>11</td><td>12</td></tr><tr><td>C</td><td>D</td><td>A</td><td>A</td></tr></table>

\*非选择答案参见课程

13. 关键字序列 $T = (63, 55, 48, 37, 20, 90, 84, 32)$ ，对其从小到大排序，以第一个关键字为枢轴（支点），写出快速排序具体实现过程。

14. 已知一个整数序列 $\{20\ 17\ 22\ 12\ 60\ 32\ 16\ 15\}$ ，请画出快速排序的过程和最后的结果。

## 第四节 选择排序

## 考点聚焦1 堆排序

15. 最坏情况下堆排序的时间复杂度是（）。A. $0(\log 2n)$ B. $0(\log 2n2)$ C. $0(n \log 2n)$ D. $0(n2)$

16. 下面的序列中，（）是堆。
A. 1, 2, 8, 4, 3, 9, 10, 5
B. 1, 5, 10, 6, 7, 8, 9, 2
C. 9, 8, 7, 6, 4, 8, 2, 1
D. 9, 8, 7, 6, 5, 4, 3, 7

17. 下面的序列中，（）是堆。
A. 12, 36, 27, 65, 40, 34, 98, 81, 73, 55, 49
B. 12, 36, 27, 65, 40, 14, 98, 81, 73, 55, 49
C. 12, 36, 27, 20, 40, 34, 98, 81, 73, 55, 49
D. 12, 36, 35, 65, 40, 34, 98, 81, 73, 55, 49

18. 若一组待排记录的关键字为(46, 79, 38, 40, 84)，利用堆排序建立的初始堆为（）。A. (38, 40, 46, 79, 84) B. (84, 79, 46, 40, 38)

C. (84, 79, 38, 46, 40)

D. (38, 40, 84, 79, 46)

第四节参考答案:

<table><tr><td>15</td><td>16</td><td>17</td><td>18</td></tr><tr><td>C</td><td>A</td><td>A</td><td>A</td></tr></table>

\*非选择答案参见课程

19. 设使用堆排序法对关键字序列 T=(10, 27, 5, 50, 60, 7, 40, 43, 75) 进行排序：

（1）画出初始大根堆对应的完全二叉树

(2) 写出大根堆序列

20. 已知一组关键值序列 $\{503, 87, 512, 61, 908, 170, 897, 275, 653, 462\}$ ，试采用堆排序法对该组序列进行降序排序，要求：

（1）对该组序列进行降序排序，建立的初始堆应为大根堆还是小根堆？

(2) 用二叉树的形式画出所建立的初始堆;

（3）画出第一次输出堆元素后，经过筛选调整之后的堆。

## 第五节 归并排序

## 考点聚焦1 归并排序

21. 归并排序的时间复杂度为（ ）。
A. $O(n^{2})$ B. $O(\log n)$ C. $O(n\log_{2}n)$ D. $O(n)$

22. 将两个各有 n 个元素的有序表归并成一个有序表，其最少的比较次数是（）。

A. n B. $2n - 1$ C. $2n$ D. $n - 1$

23. 若对 27 个元素只进行三趟多路归并排序，则选取的归并路数最少为（）。A. 2 B. 3 C. 4 D. 5

24.2-路归并排序中，归并趟数的数量级是（）。A. $0(n)$ B. $0(\log 2n)$ C. $0(n \log 2n)$ D. $0(n2)$

第五节参考答案:

<table><tr><td>21</td><td>22</td><td>23</td><td>24</td></tr><tr><td>C</td><td>A</td><td>B</td><td>B</td></tr></table>

\*非选择答案参见课程

## 第六节 内部排序方法比较

## 考点聚焦1 内部排序

25. 下列哪种排序需要的附加存储开销最大（）.
A. 快速排序 B. 堆排序 C. 归并排序 D. 插入排序

26. 在内部排序中, 排序时不稳定的有（）。  
A. 插入排序 B. 冒泡排序 C. 快速排序 D. 归并排序

27. 下列排序算法中，其中（）是稳定的。
A. 堆排序，冒泡排序
B. 快速排序，堆排序
C. 直接选择排序，归并排序
D. 归并排序，冒泡排序

28. 若需在 $0(\mathrm{n}\log_2\mathrm{n})$ 的时间内完成对数组的排序，且要求排序是稳定的，则可选择的排序方法是（ ）。A. 快速排序 B. 堆排序 C. 归并排序 D. 直接插入排序

29. 时间复杂度不受数据初始状态影响而恒定为 $O(n \log 2n)$ 的是（）。  
A. 堆排序 B. 冒泡排序 C. 希尔排序 D. 快速排序

30. 通过一趟排序就能从整个记录序列中选择出具有最大（或最小）关键字的记录，这种排序方法是（）。A. 归并排序 B. 快速排序 C. 直接插入排序 D. 堆排序

31. 从未排序序列中取出一个元素，并将其依次插入已排序序列的方法，称为（）。A. 希尔排序 B. 归并排序 C. 插入排序 D. 选择排序

32. 排序趟数与序列的原始状态有关的排序方法是（）排序法。
A. 插入    B. 选择    C. 冒泡    D. 快速

33. 下面给出的四种算法中，排序工程中的比较次数与排序方法无关的是（）。A. 选择排序法 B. 插入排序法 C. 快速排序法 D. 堆排序法

34. 在所有排序方法中，关键字的比较次数与记录的初始排列无关的是（）。A. 希尔排序 B. 冒泡排序 C. 直接插入排序 D. 直接选择排序

35. 在下列排序算法中，哪一个算法的时间复杂度与初始排序无关（）。A. 直接插入排序 B. 冒泡排序 C. 快速排序 D. 简单选择排序

36. 数据序列(8,9,10,4,5,6,20,1,2)只能是下列排序算法中的（）的两趟排序后的结果。
A. 选择排序    B. 冒泡排序    C. 插入排序    D. 堆排序

37. 数据序列(2,1,4,9,8,10,6,20)只能是下列排序算法中的（）的两趟排序后的结果。
A. 快速排序 B. 冒泡排序 C. 选择排序 D. 插入排序

38. 如果只想得到 1000 个元素组成的序列中第 5 个最小元素之前的部分排序的序列，用（）方法最快。
A. 冒泡排序 B. 快速排序 C. 希尔排序 D. 堆排序
E. 简单选择排序

39. 对一组数据(2, 12, 16, 88, 5, 10)进行排序，若前三趟排序结果如下：
第一趟排序结果：2, 12, 16, 5, 10, 88
第二趟排序结果：2, 12, 5, 10, 16, 88
第三趟排序结果：2, 5, 10, 12, 16, 88

则采用的排序方法可能是（）。A. 希尔排序 B. 起泡排序 C. 归并排序 D. 基数排序

40. 下列排序算法中（）不能保证每趟排序至少能将一个元素放到其最终的位置上。
A. 快速排序 B. 希尔排序 C. 堆排序 D. 冒泡排序

41. 设有 1000 个元素组成的无序序列，希望用最快的速度挑选出其中前 10 个（仅挑前 10 个）最大元素，以下几种排序方法中哪一种最合适？分析各排序算法，给出原因？

（1）简单选择排序；

(2) 冒泡排序;

（3）堆排序；

（4）归并排序

42. 已知序列 (142, 543, 123, 65, 453, 879, 572, 434, 111, 242, 811, 102)。

（1）采用希尔排序对该序列作升序排序，请给出第一趟排序的结果（初始步长为7）。

（2）采用堆排序对该序列作升序排序，请给出初始堆。

43. 对于下列七种排序算法：冒泡排序、插入排序、选择排序、基数排序、堆排序、归并排序、快速排序。请给出：

（1）在最佳情况下，哪些算法是 $0(n^2)$ ，哪些算法是 $0(n \log n)$ ，哪些算法是 $0(n)$ ?

(2) 在最差情况下，哪些算法是 $0(n^2)$ ，哪些算法是 $0(n \log n)$ ，哪些算法是 $0(n)$ ?

（3）在平均情况下，哪些算法是 $0(n^2)$ ，哪些算法是 $0(n\log n)$ ，哪些算法是 $0(n)$ ?

第六节参考答案:

<table><tr><td>25</td><td>26</td><td>27</td><td>28</td><td>29</td><td>30</td><td>31</td><td>32</td><td>33</td></tr><tr><td>C</td><td>C</td><td>D</td><td>C</td><td>A</td><td>D</td><td>C</td><td>D</td><td>A</td></tr><tr><td>34</td><td>35</td><td>36</td><td>37</td><td>38</td><td>39</td><td>40</td><td rowspan="2" colspan="2"></td></tr><tr><td>D</td><td>D</td><td>C</td><td>A</td><td>D</td><td>B</td><td>B</td></tr></table>

\*非选择答案参见课程

# 计算机组成原理习题带刷

## 刷题目标

1、聚焦常考点，必考点

2、习题带刷，强化知识

3、知其然，知其所以然

## 考试目标

1. 掌握单处理器计算机系统中主要部件的工作原理、组成结构以及相互连接方式。

2. 掌握指令集体系结构的基本知识和基本实现方法，对计算机相关问题进行分析，并能够对相关部件进行设计。

3. 理解计算机系统的整机概念，能够综合运用计算机组成的基本原理和基本方法，对高级编程语言（C语言）程序中的相关问题进行分析，具备软硬件协同分析和设计能力。

命题规律

应试教育重视历届真题

选择题：11个 知识点的基本原理及综合应用

应用题：知识点的综合应用

跨章节：

指令+CPU

指令+存储

数值计算无处不在

跨学科：计组+操作系统

参考教材

唐朔飞 计算机组成原理 第三版 高教

袁春风 计算机组成与系统结构 第三版 清华

必读章节

数值计算（第2-3章）

存储层次（第7章）

I0（第8章和操作系统结合）

# 第一章 计算机系统概述

题型---选择题

存储逻辑

层次结构

性能指标

## 考点聚焦1、存储逻辑

冯诺依曼机
输入 输出 存储器 控制器 运算器
指令 数据 二进制
（高级语言）编译 （汇编语言）汇编 链接
（机器语言）执行
存储逻辑. 取指令. 执行指令

1、下列关于冯.诺依曼结构计算机基本思想的叙述中，错误的是（）。  
A.程序的功能都通过中央处理器执行指令实现  
B.指令和数据都用二进制表示，形式上无差别  
C.指令按地址访问，数据都在指令中直接给出  
D.程序执行前，指令和数据需预先存放在存储器中

2、冯·诺依曼型计算机的设计思想主要有（）。  
I．存储程序 II．二进制表示  
III．微程序方式 IV．局部性原理  
A. I、III B. II、III C. II、IV D. I、II

3、CPU中不包括（）。A.操作码译码器 B.指令寄存器C.地址译码器 D.通用寄存器

4、只有当程序要执行时，它才会去将源程序翻译成机器语言，而且一次只能读取、翻译并执行源程序中的一行语句，此程序称为（）。A. 目标程序 B. 编译程序 C. 解释程序 D. 汇编程序

5、计算机硬件能够直接执行的是（）。I．机器语言程序 II．汇编语言程序

III. 硬件描述语言程序
A. 仅 I    B. 仅 I、II
C. 仅 I、III    D. I、II、III

6、（）可区分存储单元中存放的是指令还是数据。
A. 存储器    B. 运算器
C. 用户    D. 控制器

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><td>C</td><td>D</td><td>C</td><td>C</td><td>A</td><td>D</td></tr></table>

## 考点聚焦2、性能指标

主频 单位时间内的时钟周期数

CPI 指令平均时钟周期数等于程序所含时钟周期数除以程序所含指令条数，MIPS 表示每秒执行多少百万条指令。

$$
\begin{array}{r l} & \mathrm{MIPS=} \text {指令条数/（执行时间*10} ^ {6}) \\ & = \text {主频/（CPI*10} ^ {6}) \end{array}
$$

MFLOPS 表示每秒执行多少百万次浮点运算。

GFLOPS、TFLOPS、PFLOPS

1、某 CPU 在执行某段程序的统计情况如下：

<table><tr><td>指令类型</td><td>百分比</td><td>CPI</td></tr><tr><td>MOV 指令</td><td>40</td><td>15</td></tr><tr><td>双操作数指令</td><td>30</td><td>20</td></tr><tr><td>单操作数指令</td><td>20</td><td>15</td></tr><tr><td>转移指令</td><td>10</td><td>10</td></tr></table>

假设该程序由 200 个指令组成，CPU 通过执行该程序实现数据输出，每次可并行输出 4KB 数据，若 CPU 主频为 32MHz，求 IO 的带宽

参考答案:

$$
\text{平均} \mathrm{CPI} = 15 \times 40 \% + 20 \times 30 \% + 15 \times 20 \% + 10 \times 10 \% = 16
$$

程序机器数 200\*16=3200

I/0 带宽=32M÷3200×4KB=40MBps

2、某 CPU 的主频 8MHz，若已知每个机器周期平均包含四个时钟周期，该机的平均指令执行速度为 0.8MIPS

求平均指令周期和指令周期的机器周期数。

参考答案:

时钟周期=1/8=125ns

CPI=8MHz/0.8MIPS=10

平均指令周期 10\*125ns=1250ns

指令的机器周期数 10/4=2.5 个

3、程序 P 在机器 M 上的执行时间是 20 秒，编译优化后，P 执行的指令数减少到原来的 70%，而 CPI 增加到原来的 1.2 倍，则 P 在 M 上的执行时间是
A. 8.4 秒 B. 11.7 秒 C. 14.0 秒 D. 16.8 秒

4、若机器 M 的主频为 1.5GHz，在 M 上执行程序 P 的指令条数为 $5 \times 10^{5}$ ，P 的平均 CPI 为 1.2，则 P 在 M 的指令执行速度和用户 CPU 时间分别为
A. 0.8GIPS, 0.4ms
B. 0.8GIPS, 0.4μs
C. 1.25GIPS, 0.4ms
D. 1.25GIPS, 0.4μs

5、某计算机主频为 1GHz，程序 P 运行过程中，共执行了 10000 条指令，其中，80% 的指令执行平均需 1 个时钟周期，20% 的指令平均需 10 个时钟周期。程序 P 的平均 CPI 和 CPU 执行时间分别是（）
A. 2.8, 28us
B. 28, 28us
C. 2.8, 28ms
D. 28, 28ms

选择参考答案:

<table><tr><td>3</td><td>4</td><td>5</td></tr><tr><td>D</td><td>C</td><td>A</td></tr></table>

## 第二章 数值的表示与计算

题型---选择题 C 语言紧密结合

定点数的表示与加法运算

乘除法的基本原理

浮点数的表示与加法运算

IEEE 754

题型---应用题

int float 的基本运算

乘除法的基本原理

## 考点聚焦1、定点数

无符号数

原码、补码和反码 3 种形式，二进制数的最高位为符号位，“0”表示正号，“1”表示负号。

负数 补码 原码除符号位按位取反，加 1

负数 反码 原码除符号位按位取反

移码是一种特殊的机器数，

只用于表示定点整数，不用于表示定点小数，

违背了符号位的表示原则，无符号数

<table><tr><td>机器数</td><td>原码</td><td>补码</td><td>反码</td><td>移码</td></tr><tr><td>000</td><td>0</td><td>0</td><td>0</td><td>-4</td></tr><tr><td>001</td><td>1</td><td>1</td><td>1</td><td>-3</td></tr><tr><td>010</td><td>2</td><td>2</td><td>2</td><td>-2</td></tr><tr><td>011</td><td>3</td><td>3</td><td>3</td><td>-1</td></tr><tr><td>100</td><td>-0</td><td>-4</td><td>-3</td><td>0</td></tr><tr><td>101</td><td>-1</td><td>-3</td><td>-2</td><td>1</td></tr><tr><td>110</td><td>-2</td><td>-2</td><td>-1</td><td>.2</td></tr><tr><td>111</td><td>-3</td><td>-1</td><td>-0</td><td>3</td></tr><tr><td>真值</td><td>原码</td><td>补码</td><td>反码</td><td>移码</td></tr><tr><td>3</td><td>011</td><td>011</td><td>011</td><td>111</td></tr><tr><td>2</td><td>010</td><td>010</td><td>010</td><td>110</td></tr><tr><td>1</td><td>001</td><td>001</td><td>001</td><td>101</td></tr><tr><td>+0/-0</td><td>000/100</td><td>000</td><td>011/111</td><td>100</td></tr><tr><td>-1</td><td>101</td><td>111</td><td>110</td><td>011</td></tr><tr><td>-2</td><td>110</td><td>110</td><td>101</td><td>010</td></tr><tr><td>-3</td><td>111</td><td>101</td><td>100</td><td>001</td></tr><tr><td>-4</td><td>无</td><td>100</td><td>无</td><td>000</td></tr></table>

如用8位二进制数表示，则其表示范围如下：

无符号数：00000000～11111111 0～255

定点整数：

$$
1 1 1 1 1 1 1 1 _ {\text {原}} \sim 0 1 1 1 1 1 1 1 _ {\text {原}} - 1 2 7 \sim 1 2 7
$$

新东方在线

$10000000_{补} \sim 01111111_{补} - 128 \sim 127$

定点小数：

1. $1111111_{原} \sim 0.1111111_{原}$ $-(1-2^{-7}) \sim (1-2^{-7})$

1.0000000补 $\sim 0.1111111$ 补 -1 $\sim (1 - 2^{-7})$

补码加减运算公式

(1) 加法

整数 $[A]_{\text{补}} + [B]_{\text{补}} = [A + B]_{\text{补}} (\mod 2^{n+1})$

小数 $\left[A\right]_{补} + \left[B\right]_{补} = \left[A+B\right]_{补} \pmod{2}$

(2) 减法

$A - B = A + (B)$

整数 $\left[A-B\right]_{补}=\left[A+(-B)\right]_{补}=\left[A\right]_{补}+\left[-B\right]_{补}\pmod{2^{n+1}}$

小数 $\left[A-B\right]_{补}=\left[A+(-B)\right]_{补}=\left[A\right]_{补}+\left[-B\right]_{补}\pmod{2}$

连同符号位一起相加，符号位产生的进位自然丢掉

## 溢出判断 OF 位

1、数符位进位和最高数值位进位的异或

2、双符号位 00 01 10 11

1、假设寄存器的内容为 00000000，若它等于-128，则该机器采用了（）。A. 原码 B. 补码 C. 反码 D. 移码

2、下列说法正确的是（）。A.当机器采用补码表示时，0有两种编码方式

B. 当机器采用原码表示时，0有两种编码方式  
C. 当机器采用反码表示时，0有一种编码方式  
D. 无论机器数采用何种码表示，0都有两种编码方式

3、计算机系统中采用补码运算的目的是为了
A. 与手工运算方式保持一致    B. 提高运算速度
C. 简化运算器的设计    D. 提高运算的精度

4、机器运算发生溢出的根本原因是
A. 数据的位数有限    B. 运算中将符号位的进位丢弃
C. 运算中将符号位的借位丢弃    D. 数据运算中的错误

5、[x]补=1. x1x2x3x4，当满足下列（）时，x>-1/2 成立。
A. x1 必须为 1, x2\~x4 至少有一个为 1
B. x1 必须为 1, x2\~x4 任意
C. x1 必须为 0, x2\~x4 至少有一个为 1
D. x1 必须为 0, x2\~x4 任意

6、补码定点整数0101 0101左移两位后的值为（）。A.0100 0111 B.0101 0100C.0100 0110 D.0101 0101

7、补码定点整数 1001 0101 右移一位后的值为（）。  
A. 0100 1010 B. 1100 1010  
C. 1000 1010 D. 1100 1010

8、若采用双符号位，则两个正数相加产生溢出的特征时，双符号位为（）。A. 00 B. 01 C. 10 D. 11

9、判断加减法溢出时，可采用判断进位的方式，若符号位的进位为C0，最高位的进位为C1，则产生溢出的条件是（）。I. C0产生进位II. C1产生进位III. C0、C1都产生进位IV. C0、C1都不产生进位V. C0产生进位，C1不产生进位VI. C0不产生进位，C1产生进位A. I和II B. III C. IV D. V和VI

10、32 位补码所能表示的整数范围是（）
A. $-2^{32} \sim 2^{31}-1$ B. $-2^{31} \sim 2^{31}-1$ C. $-2^{32} \sim 2^{32}-1$ D. $-2^{31} \sim 2^{32}-1$

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>D</td><td>B</td><td>C</td><td>A</td><td>A</td></tr><tr><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td></tr><tr><td>B</td><td>D</td><td>B</td><td>D</td><td>B</td></tr></table>

## 考点聚焦 2、运算部件

补码加减法运算部件

![](images/p11_93ed5878e64483d54f20ec6a98c2e7aef8389ced3df495be955c73342e614cf5.jpg)

32 位补码一位乘逻辑部件

![](images/p11_49e1a2e4461324cf4a7d8551790a42e264e1731147fe28813449079f4ab1dbd3.jpg)

32 位除法运算部件

![](images/p11_522b324463deb6564b8342445950a00ca94e3dd329c1dff62ed3f99cc33664f9.jpg)

1、某计算机中有一个8位加法器，带符号整数x和y的机器数用补码表示，[X]补=F5H，[Y]补=7EH，如果在该加法器中计算x-y，则加法器的低位进位输入信息和运算后的溢出标志OF分别是（）。

A. 1、1 B. 1、0 C. 0、1 D. 0、0

2、已知 x、y 为 int 类型，当 x=100、y=200 时，执行 “x 减 y” 指令得到的溢出标志 OF 和借位标志 CF 分别为 0、1，那么，当 x=10、y=-20 时，执行该指令得到的 OF 和 CF 分别为
A. OF=0, CF=0    B. OF=0, CF=1
C. OF=1, CF=0    D. OF=1, CF=1

3、假设 8 位字长的计算机中，两个带符号整数 z 和 y 的补码表示分别为 [x] 补 = A3H 、 [y] 补 = 75H ，则通过补码加减运算器得到的 x-y 的值及 OF 标志分别为
A. 24, 0    B. 24, 1    C. 46, 0    D. 46, 1

4、下列关于整数乘法运算的叙述中，错误的是（）。  
A.用阵列乘法器实现乘运算可以在一个时钟周期内完成  
B.用ALU和移位器实现的乘运算无法在一个时钟周期内完成  
C.变量与常数的乘运算可以编译优化为若干条移位及加/减运算指令  
D.两个变量的乘运算无法编译转换为移位及加法等指令的循环实现

## 选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>A</td><td>B</td><td>D</td><td>D</td></tr></table>

## 考点聚焦3、浮点数的表示和运算

<table><tr><td>1位</td><td>k位</td><td>1位</td><td>n位</td></tr><tr><td>e</td><td>e</td><td>ms</td><td>m</td></tr><tr><td colspan="2">阶码部分E</td><td colspan="2">尾数部分M</td></tr></table>

R: 阶码底，隐含约定，一般为 2。

E: 阶码，为定点整数，补码或移码表示。

其位数决定数值范围；阶符表示数的大小。

M: 尾数，为定点小数，原码或补码表示。

其位数决定数的精度；数符表示数的正负。

尾数规格化，原码0.11.1补码0.11.0

IEEE 754 标准

<table><tr><td> $m_s$ </td><td>E</td><td>m</td></tr></table>

尾数 原码 1.xxx 隐藏 1

阶码 移码 e+127 (0111 1111)

机器零 尾数=0 阶码=0

无穷大 尾数=0 阶码=255

NaN 尾数=非全零 阶码=255

非规格化 尾数=非全零 阶码=0 阶码 -126 无隐藏 1

浮点数的加减运算步骤

(1) 对阶

对阶的规则是：小阶向大阶看齐。

(2) 尾数加/减运算

对阶之后，就可以进行尾数加/减。

（3）尾数结果规格化规格化的尾数 M 应满足： $1/2 \leqslant |M| < 1$ （4）舍入
（5）溢出判断

1、长度相同但格式不同的2种浮点数，假定前者阶码长、尾数短，后者阶码短、尾数长，其他规定均相同，则它们可表示的数的范围和精度为（）。A.两者可表示的数的范围和精度相同B.前者可表示的数的范围大但精度低C.后者可表示的数的范围大且精度高D.前者可表示的数的范围大且精度高

2、关于浮点数在 IEEE 754 标准中的规定，下列说法中错误的是（）。  
I．浮点数可以表示正无穷大和负无穷大两个值  
II．如果需要，也允许使用非格式化的浮点数  
III．对任何形式的浮点数都要求使用隐藏位技术  
IV．对 32 位浮点数的阶码采用了偏移值为 127 的移码表示，尾数用原码表示  
A. I、III B. II、III C. 只有III D. I、III、IV

3、在规格化浮点运算中，若某浮点数为 $1.10101 \times 2^{5}$ ，其中尾数为补码表示，则该数（）。A. 不需规格化 B. 需右移规格化 C. 需将尾数左移一位规格化 D. 需将尾数左移两位规格化

4、float 型数据通常用 IEEE 754 单精度浮点数格式表示。若编译器将 float 型变量 x 分配到一个 32 位浮点寄存器 FR1 中，且 x=-8.25，则 FR1 的内容是。
A. C104 0000H
B. C242 0000H
C. C184 0000H
D. C1C2 0000H

5、float 类型（即 IEEE754 单精度浮点数格式）能表示的最大正整数是。
A. $2^{126}-2^{103}$ B. $2^{127}-2^{104}$ C. $2^{127}-2^{103}$ D. $2^{128}-2^{104}$

6、float 型数据常用 IEEE 754 单精度浮点格式表示。假设两个 float 型变量 x 和 y 分别存放在 32 位寄存器 f1 和 f2 中，若 $(f1)=CC90\ 0000H,\quad(f2)=B0C0\ 0000H$ ，则 x 和 y 之间的关系为（）。A. x<y 且符号相同 B. x<y 且符号不同 C. x>y 且符号相同 D. x>y 且符号不同

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><td>B</td><td>C</td><td>C</td><td>A</td><td>D</td><td>A</td></tr></table>

## 考点聚焦4、C语言中的数值计算

无符号数 unsigned

带符号数 int short

浮点数 float double

字符 char ASCII 编码

1、假定编译器规定 int 和 short 型长度分别为 32 位和 16 位，执行下列 C 语言语句：
unsigned short x=65530;
unsigned int y=x;

得到 y 的机器数为。
A. 0000 7FFAH
B. 0000 FFFAH
C. FFFF 7FFAH
D. FFFF FFFAH

2、考虑以下c语言代码：
unsigned short usi = 65535;
short si = usi;
执行上述程序段后，si的值是
A.-1
B.-32767
C.-32768
D.-65535

3、有如下 C 语言程序段：
short si=-32767;
unsigned short usi=si;

执行上述两条语句后，usi 的值为（）。  
A. -32767 B. 32767 C. 32768 D. 32769

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td></tr><tr><td>B</td><td>A</td><td>D</td></tr></table>

4、假定在一个8位字长的计算机中运行如下类C程序段：

```txt
unsigned int x=134;
unsigned int y=246;
int m=x;
int n=y;
unsigned int z1=x-y;
unsigned int z2=x+y;
int k1=m-n;
int k2=m+n;
```

若编译器编译时将8位寄存器R1-R8分别分配至变量x、y、m、n、z1、z2、k1和k2。请回答下列问题。（提示：带符号整数用补码表示）

（1）执行上述程序段后，寄存器R1、R5和R6的内容分别是什么？（用十六进制表示）

（2）执行上述程序段后，变量 $\mathfrak{m}$ 和 $\mathrm{k}1$ 的内容分别是什么？（用十进制表示）

（3）上述程序段涉及带符号整数加/减运算、无符号整数加/减运算，这四种运算能否利用同一个加法器及辅助电路实现？阐述理由。

（4）计算机内部如何判断带符号整数加/减运算的结果是否发生溢出？上述程序段中，哪些带符号整数运算语句的执行结果会发生溢出？

参考答案:

（1） $134=128+6=1000\ 0110B$ ，x 的机器数为 1000 0110B，故 R1 的内容为 86H。
246=255-9=1111 0110B，y 的机器数为 1111 0110B。

x-y: 1000 0110+0000 1010= (0) 1001 0000，括弧中为加法器的进位，故 R5 的内容为 90H。

$x+y$ : 1000 0110+1111 0110= (1) 0111 1100，括弧中为加法器的进位，故 R6 的内容为 7CH。

（2）m 的机器数与 x 的机器数相同，皆为 86H=1000 0110B，解释为带符号整数 m（用补码表示）时，其值为 -111 1010B=-122。

m-n 的机器数与 x-y 的机器数相同，皆为 90H=1001 0000B，解释为带符号整数 k1（用补码表示）时，其值为 -111 0000B=-112。

## (3) 能。

n 位加法器实现的是模 $2^{n}$ 无符号整数加法运算。

对于无符号整数 a 和 b， $a+b$ 可以直接用加法器实现，而 a-b 可用 a 加 -b 的补数实现，即 $a-b=a+[-b]$ 补（mod 2^n），所以 n 位无符号整数加/减运算都可在 n 位加法器中实现。

由于带符号整数用补码表示, 补码加/减运算公式为: $[a+b]$ 补= $[a]$ 补+ $[b]$ 补 (mod 2^n), $[a-b]$ 补= $[a]$ 补+ $[-b]$ 补 (mod 2^n), 所以 n 位带符号整数加/减运算都可在 n 位加法器中实现。

（4）带符号整数加/减运算的溢出判断规则为：

若加法器的两个输入端（加法）的符号相同，且不同于输出端（和）的符号，则结果溢出，或加法器完成加法操作时，若次高位的进位和最高位的进位不同，则结果溢出。

最后一条语句执行时会发生溢出。

因为 1000 0110+1111 0110=（1）0111 1100，括弧中为加法器的进位，根据上述溢出判断规则，可知结果溢出。

5、假设有两个整数 x 和 y，x=-68，y=-80，采用补码形式（含一位符号位）表示，x 和 y 分别存放在寄存器 A 和 B 中。另外，还有两个寄存器 C 和 D。A、B、C、D 都是 8 位的寄存器。请回答下列问题：（要求最终用十六进制表示二进制序列）

（1）寄存器A和B中的内容分别是什么？

（2）x 和 y 相加后的结果存放在 C 寄存器中，寄存器 C 中的内容是什么？此时，溢出标志位 OF 是什么？符号标志位 SF 是什么？

（3）x 和 y 相减后的结果存放在 D 寄存器中，寄存器 D 中的内容是什么？此时，溢出标志位 OF 是什么？符号标志位 SF 是什么？

参考答案:

（1）寄存器A和B的内容分别是BCH和BOH

（2）寄存器C的内容是6CH， $0\mathrm{F} = 1$ ， $\mathrm{SF} = 0$

（3）寄存器 D 的内容是 OCH，OF=0，SF=0

## 总结

1、十进制运算，机器码分析

2、二进制运算，十进制分析

3、必考点 IEEE754

4、补码加减和浮点加减

5、了解乘除法的基本原理

## 第三章 存储的层次结构

## 题型---选择题

存储的分类，容量，扩展

多体交叉

Cache，工作原理，映射，命中率，

虚拟存储 地址映射过程

题型---应用题

虚拟存储，Cache，TLB 构成的层次结构

## 考点聚焦1、DRAM和SRAM

SRAM 存储器的记忆单元是用双稳态触发器来记忆信息的。

SRAM 的存取速度快，但集成度低，功耗也较大，所以一般用来组成高速缓冲存储器和小容量主存系统。

DRAM 存储器是利用记忆单元电路中栅极电容上的电荷来存储信息的，由于栅极电容上的电荷会随着时间的推移不断泄漏掉，所以每隔一定的时间必须向栅极电容补充一次电荷，这个过程称为“刷新”。

DRAM 集成度高，功耗小，但存取速度慢，一般用来组成大容量主存系统。

![](images/p11_8f54668e5025254af91243998821c3d1912e5e5332c6585c03c6147ce5f7f442.jpg)

![](images/p11_92122dfe500306eb312c0dc1c3f7f9d0684a6484b968c249e9568c3464ffec2d.jpg)

1、下列有关 RAM 和 ROM 的叙述中，正确的是。
Ⅰ．RAM 是易失性存储器，ROM 是非易失性存储器
Ⅱ．RAM 和 ROM 都采用随机存取方式进行信息访问
Ⅲ．RAM 和 ROM 都可用作 Cache

IV. RAM 和 ROM 都需要进行刷新
A. 仅 I 和 II    B. 仅 II 和 III
C. 仅 I、II 和 IV    D. 仅 II、III 和 IV

2、下列各类存储器中，不采用随机存取方式的是。
A. EPROM B. CDROM C. DRAM D. SRAM

3、关于SRAM和DRAM，下列叙述中正确的是（）。  
A.通常SRAM依靠电容暂存电荷来存储信息，电容上有电荷为1，无电荷为0  
B.DRAM依靠双稳态电路的两个稳定状态来分别存储0和1  
C.SRAM速度较慢，但集成度稍高；DRAM速度稍快，但集成度低  
D.SRAM速度较快，但集成度稍低；DRAM速度稍慢，但集成度高

4、下列关于闪存（Flash Memory）的叙述中，错误的是。
A. 信息可读可写，并且读、写速度一样快
B. 存储元由 MOS 管组成，是一种半导体存储器
C. 掉电后信息不丢失，是一种非易失性存储器
D. 采用随机访问方式，可替代计算机外部存储器

5、下述说法中正确的是（）。

I．半导体 RAM 信息可读可写，且断电后仍能保持记忆
II．动态 RAM 是易失性 RAM，而静态 RAM 中的存储信息是不易失的
III．半导体 RAM 是易失性 RAM，但只要电源不断电，所存信息是不丢失的

IV. 半导体 RAM 是非易失性的 RAM
A. I、II B. 只有III C. II、IV D. 全错

6、主存储器主要性能指标有（）。  
I．存储周期 II．存储容量  
III．存取时间 IV．存储器带宽  
A. I、II B. I、II、IV C. I、III、IV D. 全部都是

7、下列存储器中，在工作期间需要周期性刷新的是（）。A.SRAM B.SDRAM C.ROM D.Flash

8、DRAM的刷新是以（）为单位的。A.存储单元 B.行 C.列 D.存储字

9、动态 RAM 采用下列哪种刷新方式时，不存在死时间（）。  
A. 集中刷新 B. 分散刷新 C. 异步刷新 D. 都不对

10、下面是有关 DRAM 和 SRAM 存储器芯片的叙述，通常情况下，错误的是（）。  
I. DRAM 芯片的集成度比SRAM 芯片的高  
II. DRAM 芯片的成本比 SRAM 芯片的高  
III. DRAM 芯片的速度比 SRAM 芯片的快

IV. DRAM 芯片工作时需要刷新，SRAM 芯片工作时不需要刷新
A. I 和 II B. II 和 III C. III 和 IV D. I 和 IV

11、某机器的主存储器共32KB，由16片 $16\mathrm{K}\times 1$ 位（内部采用 $128\times 128$ 存储阵列）的DRAM芯片字和位同时扩展构成。若采用集中式刷新方式，且刷新周期为 $2\mathrm{ms}$ ，那么所有存储单元刷新一遍需要（）个存储周期。A.128 B.256 C.1024 D.16384

12、有一个 $1K \times 1$ 的 DRAM 芯片，芯片内是 $32 \times 32$ 结构，采用分散刷新方式，如果刷新间隔不超过 2ms，刷新信号的周期是（）。A. 62.5us B. 6.25us C. 0.625us D. 2ms

13、某容量为 256MB 的存储器由若干 4M×8 位的 DRAM 芯片构成，该 DRAM 芯片的地址引脚和数据引脚总数是（）。A. 19 B. 22 C. 30 D. 36

新东方在线

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td></tr><tr><td>A</td><td>B</td><td>D</td><td>A</td><td>B</td><td>D</td><td>B</td></tr><tr><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td rowspan="2"></td></tr><tr><td>B</td><td>B</td><td>B</td><td>A</td><td>A</td><td>A</td></tr></table>

## 考点聚焦 2、CPU 和存储器的连接

（1）位扩展

加大字长，而芯片的字数和存储器的字数是一致的。

(2) 字扩展

仅在字数方向扩展，而位数不变。

由片选信号来区分各个芯片。

（3）字和位同时扩展

当前两种扩展的组合

地址线：低位与存储芯片的地址线相连，高位用做片选信号。

数据线：数据位数与 CPU 数据线数相等

写命令线：直接与存储芯片的读写控制端相连。

片选线：高位地址必须和访存控制信号共同产生存储芯片的片选信号。通常还需要用到一些逻辑电路，如译码器及各种门电路，来产生片选有效信号。

1、某存储器容量为 $32K \times 16$ 位，则（）。  
A. 地址线为 16 根，数据线为 32 根  
B. 地址线为 32 根，数据线为 16 根

## C. 地址线为 15 根，数据线为 16 根

D. 地址线为 15 根，数据线为 32 根

2、用存储容量为 $16\mathrm{K}\times 1$ 位的存储器芯片来组成一个 $64\mathrm{K}\times 8$ 位的存储器，则在字方向和位方向分别扩展了（）倍。A.4，2 B.8，4 C.2，4 D.4，8

3、某计算机主存容量为64KB，其中ROM区为4KB，其余为RAM区，按字节编址。现要用 $2\mathrm{K}\times 8$ 位的ROM芯片和 $4\mathrm{K}\times 4$ 位的RAM芯片来设计该存储器，则需要上述规格的ROM芯片数和RAM芯片数分别是。A.1、15 B.2、15 C.1、30 D.2、30

4、地址线 A15～A0（低），若选取用 $16K \times 1$ 位存储芯片构成 64KB 存储器，则应由地址码（）译码产生片选信号。
A. A15、A14 B. A0、A1 C. A14、A13 D. A1、A2

5、在一个容量为 128KB 的 SRAM 存储器芯片上，按字长 32 位编址，其地址范围可从 0000H 到（）。A. 3fffH B. 7fffH C. 7ffffH D. 3ffffH

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>C</td><td>D</td><td>D</td><td>A</td><td>B</td></tr></table>

![](images/p11_dd444fad61c17eb043c010cdb723da9f6a81c3b2776203b03efadeea925e600d.jpg)

1、轮流启动 按每隔 $1 / \mathrm{m}$ 个存储周期轮流启动各模块进行读写

2、同时启动 同时启动所有模块进行读写。如果所有存储模块一次并行读写的总位数正好等于系统总线中的数据线数，则可采用同时启动方式。

1、采用8体并行低位交叉存储器，设每个体的存储容量为 $32\mathrm{K}\times 16$ 位，按16位字编址存储周期为400ns，下述说法中正确的是（）。A.在400ns内，存储器可向CPU提供 $2^{7}$ 位二进制信息B.在100ns内，每个体可向CPU提供 $2^{7}$ 位二进制信息C.在400ns内，存储器可向CPU提供 $2^{8}$ 位二进制信息D.在100ns内，每个体可向CPU提供 $2^{8}$ 位二进制信息

2、某计算机使用4体交叉编址存储器，假定在存储器总线上出现的主存地址（十进制）序列为8005，8006，8007，8008，8001，8002，8003，8004，8000，则可能发生访存冲突的地址对是（）

A.8004、8008 B.8002、8007 C.8001、8008 D.8000、8004

选择参考答案:

<table><tr><td>1</td><td>2</td></tr><tr><td>A</td><td>D</td></tr></table>

## 考点聚焦3-2、外存储器

机械盘 核心考点
基本结构 柱面（磁道）磁头（盘面）扇区
性能指标 访问时间
寻道，旋转延迟，读取

固态盘 概念

1、某磁盘的转速为 10000 转/分，平均寻道时间是 6 ms，磁盘传输速率是 20 MB/s，磁盘控制器延迟为 0.2 ms，读取一个 4 KB 的扇区所需平均时间约为
A. 9 ms    B. 9.4 ms    C. 12 ms    D. 12.4 ms

2、下列关于磁盘存储器的叙述中，错误的是  
A. 磁盘的格式化容量比非格式化容量小  
B. 扇区中包含数据、地址和校验等信息  
C. 磁盘存储器的最小读写单位为一个字节  
D. 磁盘存储器由磁盘控制器、磁盘驱动器和盘片组成

选择参考答案:

<table><tr><td>1</td><td>2</td></tr><tr><td>B</td><td>C</td></tr></table>

## 考点聚焦 3-3、CACHE（高速缓存）

## (1) 全相联映射

灵活，Cache 的块冲突概率最低、空间利用率最高，

地址变换速度慢，而且成本高，实现困难。

## (2) 直接映射

最简单的映射方式，成本低，易实现，地址变换速度快，

不够灵活，Cache 的块冲突概率最高、空间利用率最低。

![](images/p11_067b2dcd1f9452a90c507b1ceda9fffdb64d53bd727e558b8605af963f7a14e8.jpg)

## 新东方在线

![](images/p11_9df12bba34da32c55247415b5c8c0ca75a4a4ae5fa41c555ac98a4dcfff81528.jpg)

## (3) 组相联映射

将 Cache 空间分成大小相同的组，让主存中的一块直接映射 Cache 中对应组的任何一块位置上，

组间采取直接映射，而组内采取全相联映射。

组相联映像实际上是全相联映射和直接映射的折中方案，

当组数等于 1（不再分组），组相联映射就变成为全相联映射；

当组数等于 Cache 中块的数目，组相联映射就变成为直接映射。

![](images/p11_43f36f295992edd4b26bf6cfc330ec460831aade0996f7bf1c083123b2fd2d1a.jpg)

命中率 H= N1/(N1+N2)

读操作

写操作

替换算法 LRU

两级存储层次的等效访问时间 TA

1、假设 Cache 访问和主存访问是同时启动的
TA=H×TA1+(1-H)×TA2

2、假设 Cache 不命中时才启动主存，
TA=H×TA1+(1-H)×(TA1+TA2)
=TA1+(1-H)×TA2

12-17、假设某计算机按字编址，Cache有4个行，Cache和主存之间交换的块大小为1个字。若Cache的内容初始为空，采用2路组相联映射方式和LRU替换策略。访问的主存地址依次为0，4，8，2，0，6，8，6，4，8时，命中Cache的次数是。
A. 1 B. 2 C. 3 D. 4

参考答案：C

![](images/p11_2b558f20125955745e394696af3dd6ab0e2d17a20b6259b2bbc2e88d678fd970.jpg)

![](images/p11_ffb35b9557092269588e89abeb1e1c8fe969fa3e2785c31957787cfc0f31ad1c.jpg)

1、容量为64块的Cache采用组相联映射方式，字块大小为128个字，每4块为一组。如果主存为4K块，且按字编址，那么主存地址和主存标记的位数分别为（）。A. 16, 6 B. 17, 6 C. 18, 8 D. 19, 8

2、Cache 用组相联映射，一块大小为 128B, Cache 共 64 块, 4 块分一组，主存有 4096 块，主存地址共需（）位。
A. 19 B. 18 C. 17 D. 16

3、有效容量为 128KB 的 Cache，每块 16B，8 路组相联。字节地址为 1234567H 的单元调入该 Cache，其 tag 应为（）。A. 1234H B. 2468H C. 048DH D. 12345H

4、某32位计算机的Cache容量为16KB，Cache行的大小为16B，若主存与Cache地址映像采用直接映像方式，则主存地址为0x1234E8F8的单元装入Cache的地址是（）。A. 00 0100 0100 1101 B. 01 0001 0001 1010 C. 10 1000 1111 1000 D. 11 0100 1110 1000

5、假设主存按字节编址，Cache共有64行，采用四路组相联映射方式，主存块大小为32字节，所有编号都从0开始。则第2593号存储单元所在主存块的Cache组号是（）。A. 1 B. 17 C. 34 D. 81

6、有一主存-Cache 层次的存储器，其主存容量为 1MB，Cache 容量为 16KB，每块有 8 个字，每字 32 位，采用直接地址映像方式，Cache 起始字块为第 0 块，若主存地址为 35301H，且 CPU 访问 Cache 命中，则在 Cache 的第（）（十进制表示）字块中。
A. 152 B. 153 C. 154 D. 151

7、某存储系统中，主存容量是 Cache 容量的 4096 倍，Cache 被分为 64 个块，当主存地址和 Cache 地址采用直接映像方式时，地址映射表（控制阵列）的大小应为（）。（假设不考虑一致维护和替换算法位）
A. $6 \times 4097$ bit B. $64 \times 12$ bit C. $6 \times 4096$ bit D. $64 \times 13$ bit

8、假定主存地址为32位，按字节编址，主存和Cache之间采用直接映射方式，主存块大小为4个字，每字32位，采用回写（Write Back）方式，则能存放4K字数据的Cache的总容量的位数至少是（）
A. 146K B. 147K C. 148K D. 158K

9、假设主存地址位数为32位，按字节编址，主存和Cache之间采用全相联映射方式，主存块大小为1个字，每字32位，采用回写（write back）方式和随机替换策略，则能存放32K字数据的Cache的总容量至少应有（）位。
A. 1536K B. 1568K C. 2016K D. 2048K

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>D</td><td>A</td><td>C</td><td>C</td><td>A</td></tr><tr><td>6</td><td>7</td><td>8</td><td>9</td><td rowspan="2"></td></tr><tr><td>A</td><td>D</td><td>C</td><td>D</td></tr></table>

考点聚焦 4、虚拟存储器

建立在主存一外存层次上的由操作系统存储管理软件及附加硬件装置（存储器管理部件 MMU）组成的存储体系。

\*请求页式虚拟存储
程序 页 物理主存 页框

程序的逻辑地址称为虚地址  
程序的逻辑地址空间称为虚地址空间

主存的物理地址称为实地址
MMU 虚地址→实地址 页表

TLB 加速页表转换的方式 硬件

全相联映射

组相联映射

![](images/p11_0a936f46a46a166e0645c8fb81825555fea54a772513b11731d1e5be3033a341.jpg)

练习 1、某计算机采用页式虚拟存储管理方式，按字节编址，虚拟地址为 32 位，物理地址为 24 位，页大小为 8 KB；TLB 采用全相联映射；Cache 数据区大小为 64 KB，按 2 路组相联方式组织，主存块大小为 64 B。存储访问过程的示意图如下。

![](images/p11_75d7d773ed6ed4001bfa88521a48f162d9f7b70f90b868c230d3fb75649eb67a.jpg)  
请回答下列问题。

（1）图中字段 A～G 的位数各是多少?TLB 标记字段 B 中存放的是什么信息?

（2）将块号为4099的主存块装入到Cache中时，所映射的Cache组号是多少？对应的H字段内容是什么？

（3）Cache缺失处理的时间开销大还是缺页处理的时间开销大?为什么?

（4）为什么 Cache 可以采用直写（Write Through）策略，而修改页面内容时总是采用回写（Write Back）策略？

## 参考答案:

（1）页大小为8 KB，页内偏移地址为13位，故A=B=32-13=19；D=13；C=24-13=11；主存块大小为64 B，故G=6。2路组相联，每组数据区容量有64 B×2=128 B，共有64 KB/128 B=512组，故F=9；E=24-G-F=24-6-9=9。

因而 A=19, B=19, C=11, D=13, E=9, F=9, G=6。

TLB中标记字段B的内容是虚页号，表示该TLB项对应哪个虚页的页表项。

（2）块号 4099=00 0001 0000 0000 0011B，因此，所映射的 Cache 组号为 0 0000 0011B=3，对应的 H 字段内容为 0 0000 1000B。

（3）Cache缺失带来的开销小，而处理缺页的开销大。因为缺页处理需要访问磁盘，而Cache缺失只要访问主存。

（4）因为采用直写策略时需要同时写快速存储器和慢速存储器，而写磁盘比写主存慢得多，所以，在 Cache-主存层次，Cache 可以采用直写策略，而在主存-外存（磁盘）层次，修改页面内容时总是采用回写策略。

1、下列命中组合情况中，一次访存过程中不可能发生的是
A. TLB 未命中，Cache 未命中，Page 未命中
B. TLB 未命中，Cache 命中，Page 命中
C. TLB 命中，Cache 未命中，Page 命中
D. TLB 命中，Cache 命中，Page 未命中

2、常用的虚拟存储系统由（）两级存储器组成，其中后者是大容量磁表面存储器。
A. 主存和辅存
B. Cache 和主存
C. Cache 和辅存
D. 寄存器和主存

3、下列事件中，不是在 MMU 地址转换过程中检测的是（）。  
A. 访问越权 B. Cache 缺失  
C. 页面缺失 D. TLB 缺失

4、对于页式虚拟存储管理系统, 下列关于存储器层次结构的叙述中, 错误的是( )。
A. Cache-主存层次的交换单位为主存块，主存-外存层次的交换单位为页
B. Cache-主存层次替换算法由硬件实现，主存-外存层次替换算法由软件实现
C. Cache-主存层次可采用回写法写策略，主存-外存层次通常采用回写法写策略
D. Cache-主存层次可采用直接映射方式，主存-外存层次通常采用直接映射方式

选择参考答案：

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>D</td><td>A</td><td>B</td><td>D</td></tr></table>

5、某计算机存储器按字节编址，虚拟（逻辑）地址空间大小为16MB，主存（物理）地址空间大小为1MB，页面大小为4KB；Cache采用直接映射方式，共8行；主存与Cache之间交换的块大小为32B。系统运行到某一时刻时，页表的部分内容和Cache的部分内容分别如题a图、题b图所示，图中页框号及标记字段的内容为十六进制形式。

<table><tr><td>虚页号</td><td>有效位</td><td>页框号</td><td>...</td></tr><tr><td>0</td><td>1.</td><td>06</td><td>...</td></tr><tr><td>1</td><td>1</td><td>04</td><td>...</td></tr><tr><td>2</td><td>1</td><td>15</td><td>...</td></tr><tr><td>3</td><td>1</td><td>02</td><td>...</td></tr><tr><td>4</td><td>0</td><td>—</td><td>...</td></tr><tr><td>5</td><td>1</td><td>2B</td><td>...</td></tr><tr><td>6</td><td>0</td><td>—</td><td>...</td></tr><tr><td>7</td><td>1</td><td>32</td><td>...</td></tr></table>

a图页表的部分内容

<table><tr><td>行号</td><td>有效位</td><td>标记</td><td>...</td></tr><tr><td>0</td><td>1</td><td>020</td><td>...</td></tr><tr><td>1</td><td>0</td><td>—</td><td>...</td></tr><tr><td>2</td><td>1</td><td>01D</td><td>...</td></tr><tr><td>3</td><td>1</td><td>105</td><td>...</td></tr><tr><td>4</td><td>1</td><td>064</td><td>...</td></tr><tr><td>5</td><td>1</td><td>14D</td><td>...</td></tr><tr><td>6</td><td>0</td><td>—</td><td>...</td></tr><tr><td>7</td><td>1</td><td>27A</td><td>...</td></tr></table>

b图Cache的部分内容  
请回答下列问题。

（1）虚拟地址共有几位，哪几位表示虚页号？物理地址共有几位，哪几位表示页框号（物理页号）？

（2）使用物理地址访问 Cache 时，物理地址应划分成哪几个字段？要求说明每个字段的位数及在物理地址中的位置。

（3）虚拟地址001C60H所在的页面是否在主存中？若在主存中，则该虚拟地址对应的物理地址是什么？访问该地址时是否Cache命中？要求说明理由。

（4）假定为该机配置一个4路组相联的TLB，共可存放8个页表项，若其当前内容（十六进制）如题c图所示，则此时虚拟地址024BACH所在的页面是否存在主存中？要求说明理由。

<table><tr><td>组号</td><td>有效位</td><td>标记</td><td>页框号</td><td>有效位</td><td>标记</td><td>页框号</td><td>有效位</td><td>标记</td><td>页框号</td><td>有效位</td><td>标记</td><td>页框号</td></tr><tr><td>0</td><td>0</td><td>—</td><td>—</td><td rowspan="2"></td><td>1</td><td>001</td><td>15</td><td rowspan="2"></td><td>0</td><td>—</td><td>—</td><td rowspan="2"></td></tr><tr><td>1</td><td>1</td><td>013</td><td>2D</td><td>0</td><td>—</td><td>—</td><td>1</td><td>008</td><td>7E</td></tr></table>

c 图 TLB 的部分内容

参考答案:

（1）虚拟地址空间大小为 16MB，2^24  
主存（物理）地址空间大小为 1MB，2^20  
页面大小为 4KB; 2^12  
虚拟地址为 24 位，其中高 12 位为虚页号。物理地址为 20 位，其中高 8 位为物理页号。  
(2) Cache 采用直接映射方式，共 8 行； $2^{3}$  
主存与 Cache 之间交换的块大小为 32B。2^5  
块内地址 5 位 行号 3 位 标志 12 位  
20 位物理地址中，最低 5 位为块内地址，中间 3 位为 Cache 行号，高 12 位为标志。  
（3）虚拟地址 001C60H=0000 0000 0001 1100 0110 0000B，故虚页号为 0000 0000 0001B，查看 0000 0000 0001B=001H 处的页表项，由于对应的有效位为 1，故虚拟地址 001C60H 所在的页面在主存中。

<table><tr><td>虚页号</td><td>有效位</td><td>页框号</td><td>...</td></tr><tr><td>0</td><td>1</td><td>06</td><td>...</td></tr><tr><td>1</td><td>1</td><td>04</td><td>...</td></tr><tr><td>2</td><td>1</td><td>15</td><td>...</td></tr></table>

对于物理地址 0000 0100 1100 0110 0000B，所在主存块只能映射到 Cache 的第 3 行（即第 011B 行）；

由于该行的有效位=1，标记（值为 105H）≠04CH（物理地址高 12 位），访问该地址时 Cache 不命中。

<table><tr><td>行号</td><td>有效位</td><td>标记</td><td>...</td></tr><tr><td>0</td><td>1</td><td>020</td><td>...</td></tr><tr><td>1</td><td>0</td><td>—</td><td>...</td></tr><tr><td>2</td><td>1</td><td>01D</td><td>...</td></tr><tr><td>3</td><td>1</td><td>105</td><td>...</td></tr></table>

（4）虚拟地址 024BACH=0000 0010 0100 1011 1010 1100B，故虚页号为 0000 0010 0100B，共 12 位；

由于TLB只有 $8 / 4 = 2$ 个组，组内地址无，组号1位，故虚页号中高11位为TLB标记，最低1位为TLB组号，它们的值分别为00000010010B（即012H）和OB，因此，该页表项只可能映射到TLB的第0组。

<table><tr><td>组号</td><td>有效位</td><td>标记</td><td>页框号</td><td>有效位</td><td>标记</td><td>页框号</td><td>有效位</td><td>标记</td><td>页框号</td><td>有效位</td><td>标记</td><td>页框号</td></tr><tr><td>0</td><td>0</td><td>—</td><td>—</td><td rowspan="2"></td><td>1</td><td>001</td><td>15</td><td rowspan="2"></td><td>0</td><td>—</td><td>—</td><td rowspan="2"></td></tr><tr><td>1</td><td>1</td><td>013</td><td>2D</td><td>0</td><td>—</td><td>—</td><td>1</td><td>008</td><td>7E</td></tr></table>

TLB的部分内容

由于组 0 中存在有效位=1、标记=012H 的项，所以访问 TLB 命中，即虚拟地址 024BACH 所在的页面在主存中。

物理地址 1FBAC=0001 1111 1011 1010 1100

Cache没有命中

6、假定某计算机的 CPU 主频为 80MHz，CPI 为 4，平均每条指令访存 1.5 次，主存与 Cache 之间交换的块大小为 16B，Cache 的命中率为 99%，存储器总线宽带为 32 位。请回答下列问题。

1）该计算机的 MIPS 数是多少？平均每秒 Cache 缺失的次数是多少？在不考虑 DMA 传送的情况下，主存带宽至少达到多少才能满足 CPU 的访存要求？

2）假定在 Cache 缺失的情况下访问主存时，存在 0.0005% 的缺页率，则 CPU 平均每秒产生多少次缺页异常？若页面大小为 4KB，每次缺页都需要访问磁盘，访问磁盘时 DMA 传送采用周期挪用方式，磁盘 I/O 接口的数据缓冲寄存器为 32 位，则磁盘 I/O 接口平均每秒发出的 DMA 请求次数至少是多少？

3）CPU和DMA控制器同时要求使用存储器总线时，哪个优先级更高？为什么？

4）为了提高性能，主存采用4体低位交叉存储模式，工作时每1/4个存储周期启动一个体。若每个体的存储周期为50ns，则该主存能提供的最大带宽是多少？

## 参考答案:

1）主频为 80MHz，CPI 为 4，平均每条指令访存 1.5 次，主存与 Cache 之间交换的块大小为 16B，命中率为 99%，存储器总线宽带为 32 位

MIPS=主频/CPI=20

Cache缺失次数=MIPS\*1.5\*(1-99%)=300k

主存带宽=300k\*16=4.8MB/s

2）缺页异常 $300k*0.0005\%=1.5$

DMA 请求 1.5\*4K/4B=1.5K

3）CPU 和 DMA 控制器同时要求使用存储器总线时，DMA 请求优先级更高；因为 DMA 请求得不到及时响应，I/O 传输数据可能会丢失。

4）最大带宽=4\*4B/50ns=320MB/s

## 总结

1、概念多，考点杂

2、存储基本概念

3、存储层次结构

Cache 主存 辅存

# 第四章 指令系统

题型---选择题
指令的位数与扩展
寻址方式
题型---应用题
CPU 的指挥棒

## 考点聚焦1、指令扩展

各指令的位置、位数不固定，根据需要变化。

4位操作码

<table><tr><td>OP</td><td> $A_{1}$ </td><td> $A_{2}$ </td><td> $A_{3}$ </td></tr><tr><td>0000</td><td> $A_{1}$ </td><td> $A_{2}$ </td><td> $A_{3}$ </td></tr><tr><td>0001</td><td> $A_{1}$ </td><td> $A_{2}$ </td><td> $A_{3}$ </td></tr><tr><td>⋮</td><td>⋮</td><td>⋮</td><td>⋮</td></tr><tr><td>1110</td><td> $A_{1}$ </td><td> $A_{2}$ </td><td> $A_{3}$ </td></tr></table>

15 条三地址指令

8位操作码

<table><tr><td>1111</td><td>0000</td><td> $A_{2}$ </td><td> $A_{3}$ </td></tr><tr><td>1111</td><td>0001</td><td> $A_{2}$ </td><td> $A_{3}$ </td></tr><tr><td>⋮</td><td>⋮</td><td>⋮</td><td>⋮</td></tr><tr><td>1111</td><td>1110</td><td> $A_{2}$ </td><td> $A_{3}$ </td></tr></table>

15 条二地址指令

1、扩展操作码技术是（）。  
A. 操作码字段以外的辅助操作字段的代码  
B. 指令格式中不同字段设置的操作码  
C. 一种指令优化技术，加快指令的译码  
D. 一种指令优化技术，即让操作码的长度

D. 一种指令优化技术，即让操作码的长度随地址数的减少而增加，不同地址数的指令可以具有不同的操作码长度

2、在二地址指令中（）是正确的。
A. 指令的地址码字段存放的一定是操作数
B. 指令的地址码字段存放的一定是操作数地址
C. 运算结果通常存放在其中一个地址码所提供的地址中
D. 指令的地址码字段存放的一定是操作码

3、在各种寻址方式中，指令的地址码字段可能的情况有（）。  
I．寄存器编号 II．设备端口地址  
III．存储器的单元地址 IV．数值  
A. I、II B. I、II、III  
C. I、III D. I、II、III、IV

4、四地址指令 OP A1 A2 A3 A4 的功能为（A1）OP（A2）→A3，且 A4 给出下一条指令地址，假设 A1、A2、A3、A4 都为主存储器地址，则完成上述指令需要访存（）次。
A. 2 B. 3 C. 4 D. 5

5、某指令系统有 200 条指令, 对操作码采用固定长度二进制编码时, 最少需要用( )位。
A. 4 B. 8 C. 16 D. 32

6、在 CPU 执行指令的过程中，指令的地址由（）给出。
A. 程序计数器（PC）
B. 指令的地址码字段
C. 操作系统
D. 程序员

7、下列指令中不属于程序控制指令的是（）。

A.无条件转移指令 B.条件转移指令C.中断隐指令 D.循环指令

8、某指令系统指令字长为8位，每一地址码长3位，用扩展操作码技术。若指令系统具有两条二地址指令、10条零地址指令，则最多有（）条一地址指令。
A. 20 B. 14 C. 10 D. 6

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>D</td><td>C</td><td>D</td><td>C</td><td>B</td><td>A</td><td>C</td><td>B</td></tr></table>

## 考点聚焦 2、寻址方式

立即寻址
直接寻址
间接寻址 一级，二级
寄存器寻址
寄存器间接寻址
转移寻址（变址寻址、转移寻址（变址寻址、基址寻址、相对寻址）

1、在指令的地址字段中，直接给出操作数本身的寻址方式，称为（）。  
A. 隐含寻址 B. 立即寻址  
C. 寄存器寻址 D. 直接寻址

2、基址寻址方式中，操作数的有效地址是（）。A. 基址寄存器内容加上形式地址（位移量）

B. 程序计数器内容加上形式地址  
C. 变址寄存器内容加上形式地址  
D. 寄存器内容加上形式地址

3、偏移寻址通过将某个寄存器内容与一个形式地址相加而生成有效地址。下列寻址方式中，不属于偏移寻址方式的是。
A. 间接寻址    B. 基址寻址    C. 相对寻址    D. 变址寻址

4、假设某条指令的第一个操作数采用寄存器间接寻址方式，指令中给出的寄存器编号为8,8号寄存器的内容为1200H，地址为1200H的单元中的内容为12FCH，地址为12FCH的单元中的内容为38D8H，而地址为38D8H的单元中的内容为88F9H，则该操作数的有效地址为（）。A. 1200H B. 12FCH C. 38D8H D. 88F9H

5、假设相对寻址的转移指令占两个字节，第一个字节为操作码，第二个字节为位移量（用补码表示），每当CPU从存储器取出一个字节时，即自动完成（PC）+1→PC。若当前指令地址是3008H，要求转移到300FH，则该转移指令第二个字节的内容应为（）；若当前指令地址为300FH，要求转移到3004H，则该转移指令第二字节的内容为（）。A. 05H, F2H B. 07H, F3H C. 05H, F3H D. 07H, F2H

6、假设寄存器 R 中的数值为 200，主存地址为 200 和 300 的地址单元中存放的内容分别是 300 和 400，则（）方式下访问到的操作数为 200。
A. 直接寻址 200
B. 寄存器间接寻址（R）
C. 存储器间接寻址（200）
D. 寄存器寻址 R

7、相对寻址方式中，指令所提供的相对地址实质上是一种（）。  
A. 立即数  
B. 内存地址  
C. 以本条指令在内存中首地址为基准位置的偏移量  
D. 以下条指令在内存中首地址为基准位置的偏移量

8、设指令中的地址码为 A，变址寄存器为 X，程序计数器为 PC，则变址间址寻址方式的操作数的有效地址 EA 是（）。A. $(PC) + A$ B. $(X) + A$ C. $(X) + (A)$ D. $(X) + A$

9、在指令寻址的各种方式中，获取操作数最快的方式是（）。  
A. 直接寻址 B. 立即寻址  
C. 寄存器寻址 D. 间接寻址

10、为了缩短指令中某个地址段的位数，有效的方法是采取（）。  
A. 立即寻址 B. 变址寻址  
C. 基址寻址 D. 寄存器寻址

11、直接寻址的无条件转移指令的功能是将指令中的地址码送入（）。  
A. 程序计数器（PC） B. 累加器（ACC）  
C. 指令寄存器（IR） D. 地址寄存器（MAR）

12、下列关于各种寻址方式获取操作数快慢的说法中，正确的是（）。

I．立即寻址快于堆栈寻址
II．堆栈寻址快于寄存器寻址
III．寄存器一次间接寻址快于变址寻址
IV．变址寻址快于一次间接寻址
A. I、IV    B. II、III
C. I、III、IV    D. III、IV

13、寄存器间接寻址方式中，操作数在（）中。
A. 通用寄存器    B. 堆栈
C. 主存单元    D. 指令本身

14、假设某指令的一个操作数采用变址寻址方式，变址寄存器中的值为007CH，地址007CH中的内容为0124H，指令中给出的形式地址为B000H，地址B000H中的内容为C000H，则该操作数的有效地址为（）。A.B124HB.C124HC.B07CHD.C07CH

15、按字节编址的计算机中，某 double 型数组 A 的首地址为 2000H，使用变址寻址和循环结构访问数组 A，保存数组下标的变址寄存器初值为 0，每次循环取一个数组元素，其偏移地址为变址值乘以 sizeof（double），取完后变址寄存器内容自动加 1。若某次循环所取元素的地址为 2100H，则进入该次循环时变址寄存器的内容是
A. 25 B. 32 C. 64 D. 100

---

<!-- 分块 12: p635-694 -->

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>B</td><td>A</td><td>A</td><td>A</td><td>C</td><td>D</td><td>D</td><td>B</td></tr><tr><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td><td rowspan="2"></td></tr><tr><td>B</td><td>D</td><td>A</td><td>C</td><td>C</td><td>C</td><td>B</td></tr></table>

## 考点聚焦 3、CISC 和 RISC

1、指令数目  
2、指令格式  
3、寻址方式  
4、是否流水  
5、CU的设计

1、下列关于RISC的说法中，错误的是（）。  
A. RISC普遍采用微程序控制器  
B. RISC大多数指令在一个时钟周期内完成  
C. RISC的内部通用寄存器数量相对CISC多  
D. RISC的指令数、寻址方式和指令格式种类相对CISC少

2、下列对 RISC 的描述中，正确的有（）。  
I．支持的寻址方式更多  
II．大部分指令在一个机器周期完成  
III．通用寄存器的数量多  
IV．指令字长不固定  
A. I、IV B. II、III

C. I、II、III D. I、II、III、IV

3、下列给出的指令系统特点中，有利于实现指令流水线的是。
Ⅰ．指令格式规整且长度一致
Ⅱ．指令和数据按边界对齐存放
Ⅲ．只有 Load/Store 指令才能对操作数进行存储访问
A. 仅 I、Ⅱ B. 仅 II、Ⅲ
C. 仅 I、Ⅲ D. I、Ⅱ、Ⅲ

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td></tr><tr><td>A</td><td>B</td><td>D</td></tr></table>

## 总结

1、指令寻址的特定方式  
2、机器码和汇编指令的转换  
3、应用题的一部分  
4、“活”字当头

## 第五章 中央控制器

## 题型---选择题

CPU 的概念和功能

流水线的性能

微程序，微指令等概念

题型---应用题

数据通路 指令周期/流水线

微程序控制器

## 考点聚焦1、数据通路

CPU 中算术逻辑单元（ALU）、控制单元（CU）及寄存器之间的连接线路。

控制器在实现一条指令的功能时，总要把每条指令分解成一系列时间上先后有序的最基本、最简单的微操作，即微操作序列。

微操作序列是与 CPU 的内部数据通路密切相关的，不同的数据通路就有不同的微操作序列。

一般是在给出 CPU 的结构及数据通路框图之后，再写出对应指令的微操作序列。

如果 CPU 内部采用单总线结构，还要考虑总线冲突的问题，相应的微操作控制信号必须与给出的数据通路结构一致，且时序上要有先后顺序。

出发点：PC IR MEM ALU

MAR MDR 通用寄存器

MUX 三态门

![](images/p12_82ee46259c10f696af20607a025e672928117bf4b1e046d44482d0f18955a5ef.jpg)

1、条件转移指令执行时所依据的条件来自（）。  
A. 指令寄存器 B. 标志寄存器  
C. 程序计数器 D. 地址寄存器

2、下面有关程序计数器（PC）的叙述中，错误的是（）。  
A. PC中总是存放指令地址  
B. PC的值由CPU在执行指令过程中进行修改  
C. 转移指令时，PC的值总是修改为转移指令的目标地址  
D. PC的位数一般和存储器地址寄存器（MAR）的位数一样

3、程序计数器的位数取决于（）
A. 存储器的容量 B. 机器字长
C. 指令字长 D. 都不对

4、间址周期结束时，CPU内寄存器MDR中的内容为（）。  
A.指令 B.操作数地址  
C.操作数 D.无法确定

5、控制器的全部功能是（）。  
A. 产生时序信号  
B. 从主存中取出指令并完成指令操作码译码  
C. 从主存中取出指令、分析指令并产生有关的操作控制信号  
D. 都不对

6、在 CPU 的寄存器中，（）对用户是完全透明的。
A. 程序计数器
B. 状态寄存器
C. 指令寄存器
D. 通用寄存器

7、CPU中的通用寄存器，（）。  
A. 只能存放数据，不能存放地址  
B. 可以存放数据和地址  
C. 既不能存放数据，又不能存放地址  
D. 可以存放数据和地址，还可以替代指令寄存器

8、程序计数器 PC 用来存放指令地址，每当执行完一条指令后，通常由程序计数器提供后继指令地址，其位数和（）位数相同。
A. 指令寄存器 IR
B. 主存数据寄存器 MDR
C. 程序状态寄存器 PSWR
D. 主存地址寄存器 MAR

9、在间址周期中，（）。  
A. 所有指令的间址操作都是相同的  
B. 凡是存储器间接寻址的指令，它们的操作都是相同的  
C. 对于存储器间接寻址或寄存器间接寻址的指令，它们的操作是不同的  
D. 以上都不对

10、在计算机体系结构中，CPU 内部包括程序计数器（PC）、存储器数据寄存器（MDR）、指令寄存器（IR）和存储器地址寄存器（MAR）等。若 CPU 要执行的指令为 MOV RO. #100 （即将数值 100 传送到寄存器 RO 中），则 CPU 首先要完成的操作是（）。A. $100 \rightarrow \mathrm{RO}$ B. $100 \rightarrow \mathrm{MDR}$ C. $\mathrm{PC} \rightarrow \mathrm{MAR}$ D. $\mathrm{PC} \rightarrow \mathrm{IR}$

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>B</td><td>B</td><td>A</td><td>B</td><td>C</td></tr><tr><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td></tr><tr><td>C</td><td>B</td><td>D</td><td>C</td><td>C</td></tr></table>

11、某计算机的字长 16 位，采用 16 位定长指令字结构，部分数据通路结构如图所示，图中所有控制信号为 1 时表示有效，为 0 时表示无效，例如控制信号 MDRinE 为 1 表示允许数据从 DB 打入 MDR，MDRin 为 1 表示允许数据从内总线打入 MDR。假设 MAR 的输出一直处于使能状态。加法指令 “ADD （R1），R0” 的功能为 (R0) + ((R1)) -> (R1)，即将 R0 中的数据与 R1 的内容所指主存单元的数据相加，并将结果送入 R1 的内容所指主存单元中保存。

表 1 给出了上述指令取指和译码阶段每个节拍（时钟周期）的功能和有效控制信号，请按表中描述方式用表格列出指令执行阶段每个节拍的功能和有效控制信号。

<table><tr><td>时钟</td><td>功能</td><td>有效控制信号</td></tr><tr><td>C1</td><td>MAR←(PC)</td><td>PCout, MARin</td></tr><tr><td>C2</td><td>MDR←M(MAR)</td><td>MemR, MDRinE</td></tr><tr><td></td><td>PC←(PC)+1</td><td>PC+1</td></tr><tr><td>C3</td><td>IR←(MDR)</td><td>MDRout, IRin</td></tr><tr><td>C4</td><td>指令译码</td><td>无</td></tr></table>

![](images/p12_d9128a65817e0ad31e61fa906ac6300431eaedd0b76dd12ef1befb1ec4db09b3.jpg)

## （1）寻址方式：寄存器间接寻址

加法指令 “ADD（R1），R0” 中 R1 为寄存器间接寻址，内容为内存地址，R0 为寄存器直接寻址，为操作数据

## (2) 数据通路和指令功能

加法指令 “ADD （R1），R0” 的功能为 R0 + (R1) -> （R1），即将 R0 中的数据与 R1 的内容所指主存单元的数据相加，并将结果送入 R1 的内容所指主存单元中保存

完成指令 “ADD （R1），R0” 的功能，需要先将 R1 的内容作为内存地址，读取该单元内容到 CPU 的 MDR 中，为完成加法运算，读入的数据还需要从 MDR 送入运算器的 A 中，然后和 R0 中的数据求和，或 R0 内容先送入 A 中，再和 MDR 中数据求和，再将结果写入 R1 间接寻址的内存单元。

## （3）控制信号

1）R1的内容作为内存地址，功能为MAR<-（R1），所需控制信号为R1out，MARin。

2）读取内存单元内容到MDR中，功能为MDR<-M(MAR)，所需控制信号为MemR，MDRinE

3）RO 内容送 CPU 的 A 中，功能为 A<-（RO），所需控制信号为 R0out，Ain。

4）完成加法运算，功能为 AC<-(MDR)+(A)，所需控制信号为 MDRout，Add，ACin。

5）AC 中的数据送 MDR，功能为 MDR<-(AC)，所需控制信号为 ACout，MDRin。

6）结果写入 R1 间接寻址的内存单元，功能为 M（MAR）<-（MDR），所需控制信号为 MDRoutE，MemW。

方法1

<table><tr><td>时钟</td><td>功能</td><td>有效控制信号</td></tr><tr><td>C5</td><td>MAR←(R1)</td><td>R1out, MARin</td></tr><tr><td>C6</td><td>MDR←M(MAR)</td><td>MemR, MDRinE</td></tr><tr><td>C7</td><td>A←(MDR)</td><td>MDRout, Ain</td></tr><tr><td>C8</td><td>AC←(R0)+(A)</td><td>R0out, Add, ACin</td></tr><tr><td>C9</td><td>MDR←(AC)</td><td>ACout, MDRin</td></tr><tr><td>C10</td><td>M(MAR)←(MDR)</td><td>MDRoutE, MemW</td></tr></table>

<table><tr><td colspan="3">方法2</td></tr><tr><td>时钟</td><td>功能</td><td>有效控制信号</td></tr><tr><td>C5</td><td>MAR←(R1)</td><td>R1out, MARin</td></tr></table>

## 新东方在线

C6 MDR←M(MAR) MemR, MDRinE

C7 A←(R0) R0out, Ain

C8 AC←(MDR)+(A) MDRout, Add, ACin

C9 MDR←(AC) ACout, MDRin

C10 M(MAR) $\leftarrow$ (MDR) MDRoutE, MemW

## 方法3

时钟    功能    有效控制信号

C5 MAR←(R1) R1out, MARin

C6 MDR←M(MAR) MemR,MDRinE

A←(R0) R0out, Ain

C7 AC←(MDR)+ (A) MDRout, Add, ACin

-C8 MDR←(AC) ACout, MDRin

C9 M (MAR) ← (MDR) MDRoutE, MemW

## 考点聚焦 2、微程序控制器

## CPU 层次:

机器语言或汇编语言程序员所看到的传统机器层，包括机器指令、工作程序、主存储器；

CU 层:

机器设计者看到的微程序层，包括微命令，微操作，微指令、微程序和控制存储器。

在微程序控制的计算机中，将控制部件向执行部件发出的各种控制命令叫做微命令，微命令有兼容性和互斥性之分，

兼容性微命令是指那些可以同时产生并共同完成某一些微操作的微命令；

互斥性微命令是指在机器中不允许同时出现的微命令。

微指令是指为实现机器指令中某一步操作的若干个微命令的集合。

一条机器指令对应一段由若干条微指令系列组成的微程序，机器指令由微指令进行解释并执行。

微指令的操作控制字段可分为直接控制法、最短编码法和字段编码法。

1、在采用增量方式的微指令中，下一条微指令的地址（）。  
A. 在微指令计数器中 B. 在微指令寄存器中  
C. 在程序计数器中 D. 在本条微指令的顺序控制字段中

2、微程序控制器中，机器指令与微指令的关系是（）。  
A. 每一条机器指令由一组微指令编成的微程序来解释执行  
B. 每一条机器指令由一条微指令来执行  
C. 一段机器指令组成的程序可由一条微指令来执行  
D. 一条微指令由若干条机器指令组成

3、相对于微程序控制器，硬布线控制器的特点是。
A. 指令执行速度慢，指令功能的修改和扩展容易
B. 指令执行速度慢，指令功能的修改和扩展难
C. 指令执行速度快，指令功能的修改和扩展容易
D. 指令执行速度快，指令功能的修改和扩展难

4、微程序控制器的速度比硬布线控制器慢，主要是因为（）。  
A. 增加了从磁盘存储器读取微指令的时间  
B. 增加了从主存读取微指令的时间  
C. 增加了从指令寄存器读取微指令的时间

D. 增加了从控制存储器读取微指令的时间

5、在微程序控制器中，控制部件向执行部件发出的某个控制信号称为（）。A. 微程序 B. 微指令 C. 微操作 D. 微命令

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>A</td><td>A</td><td>D</td><td>D</td><td>D</td></tr></table>

## 考点聚焦 3、指令流水线

五级流水

Ifetch （取指）IF： 取指令并计算 PC+4

Reg/Dec （取数和译码） ID: 取数同时译码

Exec （执行）EX： 计算内存单元地址

Mem （存储器）ME：从数据存储器中读

Wr（写寄存器）WB：将数据写到寄存器中

## 新东方在线

![](images/p12_999324e81fbd8468b8fea3ed4b7909dfee11bca50ed2e2f3bab1bd2dd616f383.jpg)

## (1) 结构相关

由于多条指令在同一时刻争夺同一资源而形成的冲突称为结构相关，也称资源相关。

## (2) 数据相关

后续指令要使用前面指令的操作结果，而这一结果尚未产生或者未送到指定的位置，从而造成后续指令无法运行的局面称为数据相关。

## （3）控制相关

控制相关主要是由转移指令引起的，在遇到条件转移指令时，存在着是顺序执行还是转移执行两种可能，需要依据条件的判断结果来选择其一。又称为指令相关。

1、某计算机的指令流水线由四个功能段组成，指令流经各功能段的时间（忽略各功能段之间的缓存时间）分别为90 ns、80 ns、70 ns和60 ns，则该计算机的CPU时钟周期至少是。
A. 90 ns B. 80 ns C. 70 ns D. 60 ns

2、假定不采用 Cache 和指令预取技术，且机器处于“开中断”状态，则在下列有关指令执行的叙述中，错误的是。
A. 每个指令周期中 CPU 都至少访问内存一次
B. 每个指令周期一定大于或等于一个 CPU 时钟周期
C. 空操作指令的指令周期中任何寄存器的内容都不会被改变
D. 当前程序在每条指令执行结束时都可能被外部中断打断

3、下列选项中，不会引起指令流水线阻塞的是。
A. 数据旁路（转发） B. 数据相关
C. 条件转移 D. 资源冲突

4、设指令流水线把一条指令分为取指、分析、执行3部分，且3部分的时间分别是t取指=2ns，t分析=2ns，t执行=1ns，则100条指令全部执行完毕需（）。A. 163ns B. 183ns C. 193ns D. 203ns

5、在无转发机制的五段基本流水线（取指、译码/读寄存器、运算、访写回寄存器）中，下列指令序列存在数据冒险的指令对是（）。I1: add R1, R2, R3; (R2) + (R3) → R1
I2: add R5, R2, R4; (R2) + (R4) → R5
I3: add R4, R5, R3; (R5) + (R3) → R4
I4: add R5, R2, R6; (R2) + (R6) → R5
A. I1 和 I2    B. I2 和 I3    C. I2 和 I4    D. I3 和 I4

## 选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>A</td><td>C</td><td>A</td><td>D</td><td>B</td></tr></table>

6、某16位计算机中，带符号整数用补码表示，数据Cache和指令Cache分离。题表给出了指令系统中部分指令格式，其中Rs和Rd表示寄存器，mem表示存储单元地址，（x）表示寄存器x或存储单元x的内容。

<table><tr><td>名称</td><td>指令汇编形式</td><td>指令功能</td></tr><tr><td>加法指令</td><td>ADD Rs, Rd</td><td>(Rs) + (Rd) -&gt; Rd</td></tr><tr><td>算术/逻辑左移</td><td>SHL Rd</td><td>2*(Rd) -&gt; Rd</td></tr><tr><td>算术右移</td><td>SHR Rd</td><td>(Rd) / 2-&gt; Rd</td></tr><tr><td>取数指令</td><td>LOAD Rd, mem</td><td>(mem) -&gt; Rd</td></tr><tr><td>存数指令</td><td>STORE Rs, mem</td><td>(Rs) -&gt; mem</td></tr></table>

该计算机采用 5 段流水方式执行指令，各流水段分别是取指（IF）、译码/读寄存器（ID）、执行/计算有效地址（EX）、访问存储器（M）和结果写回寄存器（WB），流水线采用“按序发射，按序完成”方式，没有采用转发技术处理数据相关，并且同一个寄存器的读和写操作不能在同一个时钟周期内进行。请回答下列问题：

1）若 int 型变量 x 的值为 -513，存放在寄存器 R1 中，则执行指令 “SHR R1” 后，R1 的内容是多少？（用十六进制表示）

x 的机器码为 [x] 补 = 1111 1101 1111 1111B，即指令执行前（R1）= FDFFH，右移 1 位后为 1111 1110 1111 1111B，即（R1）= FEFFH。

2）若某个时间段中，有连续的4条指令进入流水线，在其执行过程中没有发生任何阻塞，则执行这4条指令所需的时钟周期数为多少？

至少需要 5+（4-1）=8 个时钟周期数。

3）若高级语言程序中某赋值语句为 $x = a + b$ ， $x$ 、 $a$ 和 $b$ 均为 int 型变量，它们的存储单元地址分别表示为 $[x]$ 、 $[a]$ 和 $[b]$ 。该语句对应的指令序列及其在指令流水线中的执行过程如下图所示。

I1 LOAD R1, [a]

I2 LOAD R2, [b]

I3 ADD R1, R2

I4 STORE R2, [x]

<table><tr><td>指令</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td></tr><tr><td>I1</td><td>IF</td><td>ID</td><td>EX</td><td>M</td><td>WB</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>I2</td><td></td><td>IF</td><td>ID</td><td>EX</td><td>M</td><td>WB</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>I3</td><td></td><td></td><td>IF</td><td></td><td></td><td></td><td>ID</td><td>EX</td><td>M</td><td>WB</td><td></td><td></td><td></td><td></td></tr><tr><td>I4</td><td></td><td></td><td></td><td></td><td></td><td></td><td>IF</td><td></td><td></td><td></td><td>ID</td><td>EX</td><td>M</td><td>WB</td></tr></table>

则这4条指令执行过程中，I3的ID段和I4的IF段被阻塞的原因各是什么？

I3 的 ID 段被阻塞的原因：因为 I3 与 I1 和 I2 都存在数据相关，需等到 I1 和 I2 将结果写回寄存器后，I3 才能读寄存器内容，所以 I3 的 ID 段被阻塞。

I4 的 IF 段被阻塞的原因: 因为 I4 的前一条指令 I3 在 ID 段被阻塞, 所以 I4 的 IF 段被阻塞。

4）若高级语言程序中某赋值语句为 $x = x * 2 + a$ ， $x$ 和 $a$ 均为 unsigned int 类型变量，它们的存储单元地址分别表示为 $[x]$ 、 $[a]$ ，则执行这条语句至少需要多少个时钟周期？要求模仿题图画出这条语句对应的指令序列及其在流水线中的执行过程示意图。

$x=x*2+a$ ，x 和 a 均为 unsigned int 类型变量，它们的存储单元地址分别表示为 [x]、[a]

2\*x 操作有左移和加法两种实现方法，指令序列为

I1 LOAD R1, [x]

I2 LOAD R2, [a]

I3 SHL R1 //或者 ADD R1, R1

I4 ADD R1, R2

I5 STORE R2, [x]

故执行 $x=x*2+a$ 语句最少需要 17 个时钟周期。

时间单元

<table><tr><td>指令</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td><td>16</td><td>17</td></tr><tr><td>I1</td><td>IF</td><td>ID</td><td>EX</td><td>M</td><td>WB</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>I2</td><td></td><td>IF</td><td>ID</td><td>EX</td><td>M</td><td>WB</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>I3</td><td></td><td></td><td>IF</td><td></td><td></td><td>ID</td><td>EX</td><td>M</td><td>WB</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>I4</td><td></td><td></td><td></td><td></td><td></td><td>IF</td><td></td><td></td><td></td><td>ID</td><td>EX</td><td>M</td><td>WB</td><td></td><td></td><td></td><td></td></tr><tr><td>I5</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>IF</td><td></td><td></td><td></td><td>ID</td><td>EX</td><td>M</td><td>WB</td></tr></table>

7、某程序中有如下循环代码段 P：“for (int i=0; i<N; i++) sum+=A[i];”，假设编译时变量 sum 和 i 分别分配在寄存器 R1 和 R2 中，常量 N 在寄存器 R6 中，数组 A 的首地址在寄存器 R3 中。程序段 P 起始地址为 0804 8100H，对应的汇编代码和机器代码如题表所示。

<table><tr><td>编号</td><td>地址</td><td>机器代码</td><td>汇编代码</td><td>注释</td></tr><tr><td>1</td><td>08048100H</td><td>00022080H</td><td>loop: sll R4,R2,2</td><td>(R2)&lt;&lt;2 → R4</td></tr><tr><td>2</td><td>08048104H</td><td>00083020H</td><td>add R4,R4,R3</td><td>(R4)+(R3) → R4</td></tr><tr><td>3</td><td>08048108H</td><td>8C850000H</td><td>load R5,0(R4)</td><td>((R4)+0) → R5</td></tr><tr><td>4</td><td>0804810CH</td><td>00250820H</td><td>add R1,R1,R5</td><td>(R1)+(R5) → R1</td></tr><tr><td>5</td><td>08048110H</td><td>20420001H</td><td>add R2,R2,1</td><td>(R2)+1 → R2</td></tr><tr><td>6</td><td>08048114H</td><td>1446FFFAH</td><td>bne R2,R6,loop</td><td>if(R2)!=(R6) goto loop</td></tr></table>

执行上述代码的计算机M采用32位定长指令字，其中分支指令bne采用如下格式

<table><tr><td>31</td><td>26</td><td>25</td><td>21</td><td>20</td><td>16</td><td>15</td><td>0</td></tr><tr><td colspan="2">OP</td><td colspan="2">Rs</td><td colspan="2">Rd</td><td colspan="2">OFFSET</td></tr></table>

OP 为操作码；Rs 和 Rd 为寄存器编号；OFFSET 为偏移量，用补码表示。请回答下列问题，并说明理由。

(1) M 的存储器编址单位是什么?

<table><tr><td>地址</td></tr><tr><td>08048100H</td></tr><tr><td>08048104H</td></tr><tr><td>08048108H</td></tr></table>

已知计算机 M 采用 32 位定长指令字，即一条指令占 4B，观察表中各指令的地址可知，每条指令的地址差为 4 个地址单位，即 4 个地址单位代表 4B，一个地址单位就代表了 1B，所以该计算机是按字节编址的。

(2) 已知 s11 指令实现左移功能，数组 A 中每个元素占多少位？

<table><tr><td>1</td><td>08048100H</td><td>00022080H</td><td>loop: sll R4,R2,2</td><td>(R2)&lt;&lt;2→R4</td></tr></table>

在二进制中某数左移二位相当于乘以四，由该条件可知，数组间的数据间隔为4个地址单位，而计算机按字节编址，所以数组A中每个元素占4B。

（3）题表中 bne 指令的 OFFSET 字段的值是多少? 已知 bne 指令采用相对寻址方式, 当前 PC 内容为 bne 指令地址, 通过分析题表中指令地址和 bne 指令内容, 推断出 bne 指令的转移目标地址计算公式。

<table><tr><td>1</td><td>08048100H</td><td>00022080H</td><td>loop: sll R4,R2,2</td><td>(R2)&lt;&lt;2 → R4</td></tr><tr><td colspan="5"></td></tr><tr><td>6</td><td>08048114H</td><td>1446FFFAH</td><td>bne R2,R6,loop</td><td>if(R2)!=(R6) goto loop</td></tr><tr><td>31</td><td>26 25</td><td>21 20 16</td><td>15</td><td>0</td></tr><tr><td>OP</td><td>Rs</td><td>Rd</td><td colspan="2">OFFSET</td></tr></table>

由表可知，bne 指令的机器代码为 1446 FFFAH，根据题目给出的指令格式，后 2B 的内容为 OFFSET 字段，所以该指令的 OFFSET 字段为 FFFAH，用补码表示，值为 -6。当系统执行到 bne 指令时，PC 自动加 4，PC 的内容就为 0804 8118H，而跳转的目标 loop 是 0804 8100H，两者相差了 18H，即 24 个单位的地址间隔，所以偏移址的移位即是真实跳转地址的 -24/-6=4 位。

可知 bne 指令的转移目标地址计算公式为（PC）+4+OFFSET\*4。

（4）若 M 采用如下“按序发射、按序完成”的 5 级指令流水线：IF（取指）、ID（译码及取数）、EXE（执行）、MEM（访存）、WB（写回寄存器），且硬件不采取任何转发措施，分支指令的执行均引起 3 个时钟周期的阻塞，则 P 中哪些指令的执行会由于数据相关而发生流水线阻塞？哪条指令的执行会发生控制冒险？为什么指令 1 的执行不会因为与指令 5 的数据相关而发生阻塞？

<table><tr><td>编号</td><td>地址</td><td>机器代码</td><td>汇编代码</td><td>注释</td></tr><tr><td>1</td><td>08048100H</td><td>00022080H</td><td>loop: sll R4,R2,2</td><td>(R2)&lt;&lt;2 → R4</td></tr><tr><td>2</td><td>08048104H</td><td>00083020H</td><td>add R4,R4,R3</td><td>(R4)+(R3) → R4</td></tr><tr><td>3</td><td>08048108H</td><td>8C850000H</td><td>load R5,0(R4)</td><td>((R4)+0) → R5</td></tr><tr><td>4</td><td>0804810CH</td><td>00250820H</td><td>add R1,R1,R5</td><td>(R1)+(R5) → R1</td></tr><tr><td>5</td><td>08048110H</td><td>20420001H</td><td>add R2,R2,1</td><td>(R2)+1 → R2</td></tr><tr><td>6</td><td>08048114H</td><td>1446FFFAH</td><td>bne R2,R6,loop</td><td>if(R2)!=(R6) goto loop</td></tr></table>

由于数据相关而发生阻塞的指令为第2、3、4、6条，因为第2、3、4、6条指令都与各自前一条指令发生数据相关。第6条指令会发生控制冒险。

当前循环的第五条指令与下次循环的第一条指令虽然有数据相关，由于第6条指令后有3个时钟周期的阻塞，消除该数据相关。

8、假设对于题7中的计算机M和程序段P的机器代码，M采用页式虚拟存储管理；P开始执行时， $(R1)=(R2)=0,\quad(R6)=1000$ ，其机器代码已调入主存但不在Cache中；数组A未调入主存，且所有数组元素在同一页，并存储在磁盘同一个扇区。请回答下列问题，并说明理由。

（1）P执行结束时，R2的内容是多少？

<table><tr><td>5</td><td>08048110H</td><td>20420001H</td><td>add R2,R2,1</td><td>(R2)+1→R2</td></tr></table>

R2 里装的是 i 的值，循环条件是 i<N（1000），即当 i 自增到不满足这个条件时跳出循环，程序结束，所以此时 i 的值为 1000。

$$
\text {   "for   } (i = 0; i <   N; i + +) \text {   sum+ = A[i];   }
$$

（2）M 的指令 Cache 和数据 Cache 分离。若指令 Cache 共有 16 行，Cache 和主存交换的块大小为 32 字节，则其数据区的容量是多少？若仅考虑程序段 P 的执行，则指令 Cache 的命中率为多少？

Cache 共有 16 行，每块 32 字节，所以 Cache 数据区的容量为 16\*32B=512B。

新东方在线

<table><tr><td>编号</td><td>地址</td><td>机器代码</td><td>汇编代码</td><td>注释</td></tr><tr><td>1</td><td>08048100H</td><td>00022080H</td><td>loop: sll R4,R2,2</td><td>(R2)&lt;&lt;2 → R4</td></tr><tr><td>2</td><td>08048104H</td><td>00083020H</td><td>add R4,R4,R3</td><td>(R4)+(R3) → R4</td></tr><tr><td>3</td><td>08048108H</td><td>8C850000H</td><td>load R5,0(R4)</td><td>((R4)+0) → R5</td></tr><tr><td>4</td><td>0804810CH</td><td>00250820H</td><td>add R1,R1,R5</td><td>(R1)+(R5) → R1</td></tr><tr><td>5</td><td>08048110H</td><td>20420001H</td><td>add R2,R2,1</td><td>(R2)+1 → R2</td></tr><tr><td>6</td><td>08048114H</td><td>1446FFFAH</td><td>bne R2,R6,loop</td><td>if(R2)!=(R6) goto loop</td></tr></table>

P 共有 6 条指令，占 24 字节，小于主存块大小（32B），其起始地址为 0804 8100H，对应一块的开始位置，由此可知所有指令都在一个主存块内。读取第一条指令时会发生 Cache 缺失，故将 P 所在的主存块调入 Cache 某一行，以后每次读取指令时，都能在指令 Cache 中命中。因此在 1000 次循环中，只会发生 1 次指令访问缺失，所以指令 Cache 的命中率为： $(1000 \times 6 - 1) / (1000 \times 6) = 99.98\%$ .

（3）P 在执行过程中，哪条指令的执行可能发生溢出异常？哪条指令的执行可能产生缺页异常？对于数组 A 的访问，需要读 TLB 至少多少次？

$$
\begin{array}{r l}&\mathrm{N=1000}\\&\text {   "for(i = 0;i <   N;i + + )sum+ = A[i];   }\\&\mathrm{i} \rightarrow \mathrm{R2} \quad \text { sum.R1 }\end{array}
$$

指令 4 为加法指令，即对应 sum+=A[i]，当数组 A 中元素的值过大时，则会导致这条加法指令发生溢出异常；而指令 2、5 虽然都是加法指令，但他们分别为数组地址的计算指令和存储变量 i 的寄存器进行自增的指令，而 i 最大到达 1000，所以他们都不会产生溢出异常。

只有访存指令可能产生缺页异常，即指令3可能产生缺页异常。因为数组A在磁盘的一页上，而一开始数组并不在主存中，第一次访问数组时会导致访盘，把A调入内存，而以后数组A的元素都在内存中，则不会导致访盘，所以该程序一共访盘一次。

<table><tr><td colspan="4">int fl(int n) {</td></tr><tr><td>1</td><td>00401000</td><td>55</td><td>push ebp</td></tr><tr><td></td><td></td><td></td><td></td></tr><tr><td colspan="4">if(n&gt;1)</td></tr><tr><td>11</td><td>00401018</td><td>83 7D 08 01</td><td>cmp dword ptr [ebp+8], 1</td></tr><tr><td>12</td><td>0040101C</td><td>7E 17</td><td>jle fl+35h (00401035)</td></tr><tr><td colspan="4">return n*fl(n-1);</td></tr><tr><td>13</td><td>0040101E</td><td>8B 45 08</td><td>mov eax, dword ptr [ebp+8)</td></tr><tr><td>14</td><td>00401021</td><td>83 E8 01</td><td>sub eax, 1</td></tr><tr><td>15</td><td>00401024</td><td>50</td><td>push eax</td></tr><tr><td>16</td><td>00401025</td><td>E8 D6 FF FF FF</td><td>call fl (00401000)</td></tr><tr><td></td><td></td><td></td><td></td></tr><tr><td>19</td><td>00401030</td><td>OF AF C1</td><td>imul eax. ecx</td></tr><tr><td>20</td><td>00401033</td><td>EB 05</td><td>jmp fl+3Ah(0040103a)</td></tr><tr><td colspan="4">else return 1;</td></tr><tr><td>21</td><td>00401035</td><td>B8 01 00 00 00</td><td>mov eax,1</td></tr><tr><td colspan="4">}</td></tr><tr><td></td><td></td><td></td><td></td></tr><tr><td>26</td><td>00401040</td><td>3B EC</td><td>cmp ebp, esp</td></tr><tr><td></td><td></td><td></td><td></td></tr><tr><td>30</td><td>0040104A</td><td>C3</td><td>ret</td></tr></table>

每访问一次内存数据就会查TLB一次，共访问数组1000次，所以此时又访问TLB1000次，还要考虑到第一次访问数组A，即访问A[0]时，会多访问一次TLB（第一次访问A[0]会先查一次TLB，然后产生缺页，处理完缺页异常后，会重新访问A[0]，此时又查TLB），所以访问TLB的次数一共是1001次。

9、已知， $f(n)=n!=n\times(n-1)\times(n-2)\times\cdots\times2\times1$ . 计算 $f(n)$ 的 c 语言函数 f1 的源程序（阴影部分）及其在 32 位计算机 M 上的部分机器级代码如下：

其中，机器级代码行包括行号、虚拟地址、机器指令和汇编指令，计算机M按字节编址，int型数据占32位。请回答下列问题：

（1）计算 f（10）需要调用函数 f1 多少次？执行哪条指令会递归调用 f1？

计算 f(10) 需要调用函数 f1 共 10 次，执行第 16 行的 call 指令会递归调用 f1。

（2）上述代码中，哪条指令是条件转移指令？哪几条指令一定会使程序跳转执行？

第 12 行的 jle 指令是条件转移指令。第 16 行的 call 指令为函数调用指令，第 20 行的 jmp 指令为无条件转移指令，第 30 行的 ret 指令为子程序的返回指令，这三条指令一定会使程序跳转执行。

（3）根据第16行call指令，第17行指令的虚拟地址应是多少？已知第16行call指令采用相对寻址方式，该指令中的偏移量应是多少（给出计算过程）？已知第16行call指令的后4字节为偏移量，M采用大端还是小端方式？

$$
\begin{array}{l l l l} 1 6 & 0 0 4 0 1 0 2 5 & \text {E8 D6 FF FF FF} & \text {call f1 (00401000)} \\ \dots \dots & & \dots \dots & \dots \dots \\ 1 9 & 0 0 4 0 1 0 3 0 & \text {OF AF C1} & \text {imul eax. ccx} \end{array}
$$

其长度计算机 M 上按字节编址，第 16 行的 call 指令的虚拟地址为 0040 1025H，长度为 5 字节，故第 17 行的指令的虚拟地址为 0040 1025H + 5 = 0040 102AH。第 16 行的 call 指令采用相对寻址方式，即目标地址 = (PC) + 偏移量，call 指令的目标地址为 0040 1000H，所以偏移量 = 目标地址 - (PC) = 0040 1000H - 0040 102AH = FFFF FFD6H。根据第 16 行的 call 指令的偏移量为 D6 FF FF FF，可以确定 M 采用小端方式。

(4) $f(13) = 6227020800$ ，但 $f1(13)$ 的返回值为 1932053504，为什么两者不相等？要使 $f1(13)$ 能返回正确的结果，应如何修改 $f1$ 源程序？

因为 $f(13) = 6227020800$ ，其结果超出了32位int型数据可表示的最大范围，因此 $f(13)$ 的返回值是一个发生了溢出的错误结果。为使 $f(13)$ 能返回正确结果，可将函数f1的返回值类型改为double（或long long，或long double，或float）型。

（5）第19行imul指令（带符号整数乘）的功能是 $\mathrm{R[eax] - R[eax]\times R[ecx]}$ ，当乘法器输出的高、低32位乘积之间满足什么条件时，溢出标志OF=1？要使CPU在发生溢出时转异常处理，编译器应在imul指令后加一条什么指令？

若乘积的高 33 位为非全 0 或非全 1，则 OF=1。

<table><tr><td colspan="4">16 00401025 E8 D6 FF FF FF call fl (00401000)</td></tr><tr><td colspan="4">int fl(int n) {</td></tr><tr><td>1 00401000</td><td>55</td><td>push ebp</td><td></td></tr><tr><td>......</td><td>......</td><td>......</td><td></td></tr><tr><td colspan="4">if(n&gt;1)</td></tr><tr><td>11 00401018</td><td>83 7D 08 01</td><td>cmp dword ptr [ebp+8], 1</td><td></td></tr><tr><td>12 0040101C</td><td>7E 17</td><td>jle fl+35h (00401035)</td><td></td></tr><tr><td colspan="4">return n*fl(n-1):</td></tr><tr><td>13 0040101E</td><td>8B 45 08</td><td>mov eax, dword ptr [ebp+8)</td><td></td></tr><tr><td>14 00401021</td><td>83 E8 01</td><td>sub eax, 1</td><td></td></tr><tr><td>15 00401024</td><td>50</td><td>push eax</td><td></td></tr><tr><td>16 00401025</td><td>E8 D6 FF FF FF</td><td>call fl (00401000)</td><td></td></tr><tr><td>......</td><td>......</td><td>......</td><td></td></tr><tr><td>19 00401030</td><td>OF AF Cl</td><td>imul eax. ecx</td><td></td></tr><tr><td>20 00401033</td><td>EB 05</td><td>jmp fl+3Ah(0040103a)</td><td></td></tr><tr><td colspan="4">else return 1:</td></tr><tr><td>21 00401035</td><td>B8 01 00 00 00</td><td>mov eax,1</td><td></td></tr><tr><td colspan="4">}</td></tr><tr><td>......</td><td>......</td><td>......</td><td></td></tr><tr><td>26 00401040</td><td>3B EC</td><td>cmp ebp, esp</td><td></td></tr><tr><td>......</td><td>......</td><td>......</td><td></td></tr><tr><td>30 0040104A</td><td>C3</td><td>ret</td><td></td></tr></table>

编译器应在 imul 指令后加一条 “溢出自陷指令”，使得 CPU 自动查询溢出标志 OF，当 OF=1 时调出 “溢出异常处理程序”。

10、对于题9，若计算机M的主存地址为32位，采用分页存储管理方式，页大小为4KB，则第1行push指令和第30行ret指令是否在同一页中（说明理由）？若指令Cache有64行，采用4路组相联映射方式，主存块大小为64B，则32位主存地址中，哪几位表示块内地址？哪几位表示Cache组号？哪几位表示标记（tag）信息？读取第16行call指令时，只可能在指令Cache的哪一组中命中（说明理由）？

因为页大小为 4KB，所以虚拟地址的高 20 位为虚拟页号。第 1 行的 push 指令和第 30 行的 ret 指令的虚拟地址的高 20 位都是 00401H，因此两条指令在同一页中。

指令 Cache 有 64 块, 采用 4 路组相联映射方式, 故指令 Cache 共有 64/4=16 组, Cache 组号共 4 位。主存块大小为 64B, 所以块内地址为低 6 位。综上所述, 在 32 位主存地址中, 低 6 位为块内地址, 中间 4 位为组号, 高 22 位为标记。

因为页大小为 4KB，所以虚拟地址和物理地址的最低 12 位完全相同，因而 call 指令虚拟地址 0040 1025H 中的 025H=0000 0010 0101B 为物理地址的低 12 位，对应的 7\~10 位为组号，故对应的 Cache 组号为 0。

11、假定计算机 M 字长为 32 位，按字节编址，采用 32 位定长指令字，指令 add、slli 和 lw 的格式、编码和功能说明如图所示。

<table><tr><td>指令</td><td>31</td><td>25</td><td>24</td><td>20</td><td>19</td><td>15</td><td>14</td><td>12</td><td>11</td><td>7</td><td>6</td><td>0</td><td>指令功能说明</td></tr><tr><td>add</td><td colspan="2">0000000</td><td colspan="2">rs2</td><td colspan="2">rs1</td><td colspan="2">000</td><td colspan="2">rd</td><td colspan="2">0110011</td><td>R[rd]←R[rs1]+R[rs2]</td></tr><tr><td>slli</td><td colspan="2">0000000</td><td colspan="2">shamt</td><td colspan="2">rs1</td><td colspan="2">010</td><td colspan="2">rd</td><td colspan="2">0010011</td><td>R[rd]←R[rs1]&lt;</td></tr><tr><td>lw</td><td colspan="4">imm</td><td colspan="2">rs1</td><td colspan="2">010</td><td colspan="2">rd</td><td colspan="2">0000011</td><td>R[rd]←M[R[rs1]+imm]</td></tr></table>

其中，R[x]表示通用寄存器x的内容，M[x]表示地址为x的存储单元内容，shamt为移位位数，imm为补码表示的偏移量，

![](images/p12_f7227d6eb08b0c621f7e552d4db430bba43aa337a6ef610257eed2c43eb81b8b.jpg)

题图给出了计算机 M 的部分数据通路及其控制信号（用带箭头虚线表示），其中，A 和 B 分别表示从通用寄存器 rs1 和 rs2 中读出的内容；IR[31: 20] 表示指令寄存器中的高 12 位；控制信号 Ext 为 0、1 时，扩展器分别实现零扩展、符号扩展，ALUctr 为 000、001、010 时，ALU 分别实现加、减、逻辑左移运算。

请回答下列问题。

（1）计算机M最多有多少个通用寄存器？为什么shamt字段占5位？

最多有 $2^{5} = 32$ 个通用寄存器。

M字长为32位，故通用寄存器宽度为32位，因此shamt字段占 $\log 32 = 5$ 位。

（2）执行 add 指令时，控制信号 ALUBsrc 的取值应是什么？若 rs1 和 rs2 寄存器内容分别是 8765 4321H 和 9876 5432H，则 add 指令执行后，ALU 输出端 F、OF 和 CF 的结果分别是什么？若该 add 指令处理的是无符号整数，则应根据哪个标志判断是否溢出？

控制信号 ALUBsrc=0。

F=1FDB 9753H; OF=1; CF=1;

根据 CF 判断是否溢出。

（3）执行 slli 指令时，控制信号 Ext 的取值可以是 0 也可以是 1，为什么？

因为 slli 指令的移位位数只使用 IR[31: 20] 中的低 5 位与高位 [31: 25] 及扩展出来的位无关，故 Ext 取值可以是 0 也可以是 1。

（4）执行 lw 指令时，控制信号 Ext、ALUctr 的取值分别是什么？
Ext=1; ALUctr=000。

（5）若一条指令的机器码是 A040 A103H，则该指令一定是 1w 指令，为什么？若执行该指令时，R[01H]=FFFF A2DOH，则所读取数据的存储地址是什么？

因为 A040 A103H=101000000100 00001 010 00010 000011B，根据指令格式中 IR[6:0]=0000011B，IR[14:12]=010B，可以判定该指令是 lw 指令。lw 指令所读取数据的存储地址为 FFFF 9CD4H。

## 总结

1、通路是根本-灵活性

2、流水是活性-综合性

## 第六章 总线和输入输出系统

题型

选择题

总线性能

I/0 接口（设备控制器）

中断和DMA的概念

应用题

中断/DMA 的工作原理

## 考点聚焦 1、总线性能

①总线宽度：地址线的宽度是直接访问存储器的地址空间范围，数据线的宽度表明了访问一次存储器或外设时能够交换的数据位数。

②总线带宽：每秒传输的字节数=总线宽度×总线工作频率

③总线负载：连接在总线上的最大设备数量。

④总线分时复用：在不同时段利用总线上同一个信号线传送不同信号，例如地址总线和数据总线共用一组信号线。

⑤总线猝发传输：在一个总线周期中可以传输多个存储地址连续的数据。

1、系统总线用来连接（）。A.寄存器和运算器部件 B.运算器和控制器部件C.CPU、主存和外设部件 D.接口和外部设备

2、间址寻址第一次访问内存所得到的信息经系统总线的（）传送到CPU。
A. 数据总线    B. 地址总线

C. 控制总线 D. 总线控制器

3、下列选项中，在 I/O 总线的数据线上传输的信息包括
I．I/O 接口中的命令字
II．I/O 接口中的状态字
III．中断类型号
A. 仅 I、II    B. 仅 I、III
C. 仅 II、III    D. I、II、III

4、不同信号在同一条信号线上分时传输的方式称为（）。  
A.总线复用方式 B.并串行传输方式C.并行传输方式 D.串行传输方式

5、若总线位宽为16位，总线时钟频率为8MHz，完成一次数据传送需2个总线时钟周期，则总线数据传输速率Q为（）。A. 16Mbit/s B. 8Mbit/s C. 16MB/s D. 8MB/s

6、某总线共有88根信号线，其中数据总线为32根，地址总线为20根，控制总线36根，总线工作频率为 $66\mathrm{MHz}$ ，则总线宽度为（），传输速率为（）。A. 32bit 264MB/s B. 20bit 254MB/s C. 20bit 264MB/s D. 32bit 254MB/s

7、在一个16位的总线系统中，若时钟频率为 $100\mathrm{MHz}$ ，总线周期为5个时钟周期传输一次数据，则总线带宽是（）。

A. 4MB/s B. 40MB/s C. 16MB/s D. 64MB/s

8、某同步总线采用数据线和地址线复用方式，其中地址/数据线有32根，总线时钟频率为66MHz，每个时钟周期传送两次数据（上升沿和下降沿各传送一次数据），该总线的最大数据传输率（总线带宽）是（）。A. 132MB/s B. 264MB/s C. 528MB/s D. 1056MB/s

9、某同步总线的时钟频率为 100MHz，宽度为 32 位，地址/数据线复用，每传输一个地址或数据占用一个时钟周期。若该总线支持突发（猝发）传输方式，则一次“主存写”总线事务传输 128 位数据所需要的时间至少是。
A. 20ns    B. 40ns    C. 50ns    D. 80ns

10、某机器 I/O 设备采用异步串行传送方式传送字符信息，字符信息格式为 1 位起始位、7 位数据位、1 位校验位和 1 位停止位。若要求每秒传送 480 个字符，则该设备的数据传输率为（）。A. 380b/s B. 4800B/s C. 480B/s D. 4800b/s

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>C</td><td>A</td><td>D</td><td>A</td><td>D</td></tr><tr><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td></tr><tr><td>A</td><td>B</td><td>C</td><td>C</td><td>D</td></tr></table>

# 考点聚焦2、总线事务与定时

## 总线事务（总线传输周期）

同步

异步

不互锁，全互锁，半互锁

1、同步控制是（）。  
A. 只适用于CPU控制的方式 B. 只适用于外围设备控制的方式  
C. 由统一时序信号控制的方式 D. 所有指令执行时间都相同的方式

2、在各种异步通信方式中，（）速度最快。
A. 全互锁    B. 半互锁    C. 不互锁

3、一次总线事务中，主设备只需给出一个首地址，从设备就能从首地址开始的若干连续单元读出或写入多个数据。这种总线事务方式称为（）。A. 并行传输 B. 串行传输 C. 突发传输 D. 同步传输

4、以下各项中，（）是同步传输的特点。
A. 需要应答信号
B. 各部件的存取时间比较接近
C. 总线长度较长
D. 总线周期长度可变

5、下列关于总线设计的叙述中，错误的是
A. 并行总线传输比串行总线传输速度快
B. 采用信号线复用技术可减少信号线数量

C. 采用突发传输方式可提高总线数据传输率  
D. 采用分离事务通信方式可提高总线利用率

6、总线的异步通信方式是（）。  
A.既不采用时钟信号，又不采用“握手”信号B.只采用时钟信号，不采用“握手”信号C.不采用时钟信号，只采用“握手”信号D.既采用时钟信号，又采用“握手”信号

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><td>C</td><td>C</td><td>C</td><td>B</td><td>A</td><td>C</td></tr></table>

![](images/p12_b862b8e58d44613ab4d39a6c628ea0f9983ca271f81e916cdd72f5859af11bb1.jpg)

1、当采用（）对设备端口进行编址情况下，不需要专门的I/O指令。  
A. 统一编址法 B. 独立编址法  
C. 前两者都是 D. 前两者都不是

2、I/O 的编址方式采用统一编址方式时，进行输入 / 输出的操作的指令是（）。  
A. 控制指令 B. 访存指令  
C. 输入/输出指令 D. 都不对

3、下列关于 I/O 端口和接口的说法中，正确的是（）。  
A. 按照不同的数据传送格式，可将接口分为同步传送接口和异步传送接口  
B. 在统一编址方式下，存储单元和 I/O 设备是靠不同的地址线来区分的  
C. 在独立编址方式下，存储单元和 I/O 设备是靠不同的地址线来区分的  
D. 在独立编址方式下，CPU 需要设置专门的输入/输出指令访问端口

4、下列功能中，属于I/O接口的功能的是（）。  
I．数据格式的转换  
II．I/O过程中错误与状态检测  
III．I/O操作的控制与定时  
IV．与主机和外设通信  
A. I、IV B. I、III、IV  
C. I、II、IV D. I、II、III、IV

5、下列有关 I/O 接口的叙述中，错误的是（）。  
A. 状态端口和控制端口可以合用同一个寄存器  
B. I/O 接口中 CPU 可访问的寄存器称为 I/O 端口  
C. 采用独立编址方式时，I/O 端口地址和主存地址可能相同  
D. 采用统一编址方式时，CPU 不能用访存指令访问 I/O 端口

6、I/0 指令实现的数据传送通常发生在（）。  
A. I/0 设备和 I/0 端口之间 B. 通用寄存器和 I/0 设备之间  
C. I/0 端口和 I/0 端口之间 D. 通用寄存器和 I/0 端口之间

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><td>A</td><td>B</td><td>D</td><td>D</td><td>D</td><td>D</td></tr></table>

## 考点聚焦 4、中断和异常

中断：外中断，来自 CPU 外部

异常：内中断，来自 CPU 执行指令

分为 故障，陷入和中止

从中断源发出中断请求开始，CPU响应这个请求，现行程序被中断，转至中断服务程序，直到中断服务程序执行完毕，CPU再返回原来的程序继续执行的整个过程。

中断全过程可分为5个阶段：

①中断请求，

②中断判优，

③中断响应，

④中断处理，

⑤中断返回。

CPU 响应中断的条件

① CPU 接收到中断请求信号。中断源要发出中断请求，同时 CPU 还要接收到这个中断请求信号。

② CPU 允许中断。开中断。通常，中断允许触发器由开中断指令来置位，由关中断指令或硬件自动使其复位。

③ 一条指令执行完毕。CPU 响应中断请求的时间限制条件。

<table><tr><td rowspan="2"></td><td>多重中断</td><td>单重中断</td></tr><tr><td>关中断</td><td>关中断</td></tr><tr><td rowspan="5">中断隐指令</td><td>保存断点及旧PSW</td><td>保存断点及旧PSW</td></tr><tr><td>取中断服务程序入口地址及新PSW</td><td>取中断服务程序入口地址及新PSW</td></tr><tr><td>保护现场</td><td></td></tr><tr><td>送新屏蔽字</td><td>保护现场</td></tr><tr><td>开中断</td><td></td></tr><tr><td rowspan="3">中断服务程序</td><td>服务处理</td><td>服务处理</td></tr><tr><td>(允许响应更高级别)</td><td>(不允许响应更高级别)</td></tr><tr><td>关中断</td><td></td></tr></table>

恢复现场及原屏蔽字 恢复现场  
开中断 开中断  
中断返回 中断返回

1、中断发生时，程序计数器内容的保护和更新是由（）完成的。
A. 硬件自动
B. 进栈指令和转移指令
C. 访存指令
D. 中断服务程序

2、以下给出的事件中，无须异常处理程序进行处理的是（）。  
A. 缺页故障 B. Cache缺失  
C. 地址越界 D. 除数为0

3、在具有中断向量表的计算机中，向量地址是（）。  
A.子程序入口地址 B.中断服务程序入口地址C.中断服务程序入口地址的地址 D.例行程序入口地址

4、关中断的功能可以由（）来完成。
A. 中断触发器
B. 中断允许触发器
C. 中断屏蔽触发器
D. 中断禁止触发器

5、在中断响应周期中，由（）将中断允许触发器置0。
A. 关中断指令    B. 中断隐指令
C. 开中断指令    D. 中断服务程序

6、下列操作中，不属于“中断隐指令”所完成的是（）
Ⅰ．关中断    Ⅱ．开中断
Ⅲ．保护现场

IV. 保存断点

V．将中断服务程序首地址送PC
A. I、II B. II、III、V
C. II、III D. III、V

7、以下关于“自陷”（Trap）异常的叙述中，错误的是（）。  
A. “自陷”是人为预先设定的一种特定处理事件  
B. 可由访管指令或自陷指令的执行进入“自陷”  
C. 一定是出现某种故障情况才会发生“自陷”  
D. “自陷”发生后CPU将进入操作系统内核程序执行

8、以下关于异常和中断响应的叙述中，错误的是（）。  
A. 异常事件检测由CPU在执行每一条指令的过程中进行  
B. 中断请求检测由CPU在每条指令执行结束、取下条指令之前进行  
C. CPU检测到异常事件后所做的处理和检测到中断请求后所做的处理完全相同  
D. CPU在中断响应时会关中断、保存断点和程序状态并转到相应的中断服务程序

9、中断工作方式的五个步骤：中断响应、中断排队、中断请求、中断返回、中断服务，其工作顺序是
A. 中断响应、中断排队、中断请求、中断返回、中断服务
B. 中断响应、中断请求、中断排队、中断服务、中断返回
C. 中断请求、中断响应、中断排队、中断服务、中断返回
D. 中断请求、中断排队、中断响应、中断服务、中断返回

10、下列选项中，能引起外部中断的事件是。
A. 键盘输入    B. 除数为 0

11、单级中断系统中，中断服务程序内的执行顺序是
I．保护现场 II．开中断 III．关中断
IV．保存断点 V．中断事件处理
VI．恢复现场 VII．中断返回
A. I -> V -> VI -> II -> VII    B. III -> I -> V -> VII
C. III -> IV -> V -> VI -> VII    D. IV -> I -> V -> VI -> VII

12、响应外部中断的过程中，中断隐指令完成的操作，除保护断点外，还包括。
Ⅰ．关中断
Ⅱ．保存通用寄存器的内容
Ⅲ．形成中断服务程序入口地址并送PC
A. 仅Ⅰ、Ⅱ B. 仅Ⅰ、Ⅲ
C. 仅Ⅱ、Ⅲ D. Ⅰ、Ⅱ、Ⅲ

13、某计算机有五级中断 L4～L0，中断屏蔽字为 M4M3M2M1M0，Mi=1（0≤i≤4）表示对 Li 级中断进行屏蔽。若要求中断处理优先级从高到低的顺序是 L4→L0→L2→L1→L3，则 L1 的中断处理程序中设置的中断屏蔽字是。
A. 11110 B. 01101 C. 00011 D. 01010

14、设置中断屏蔽标志可以改变（）。  
A. 多个中断源的中断请求优先级  
B. CPU 对多个中断请求响应的优先次序  
C. 多个中断服务程序开始执行的顺序  
D. 多个中断服务程序执行完的次序

15、某计算机处理器主频为 50MHz，采用定时查询方式控制设备 A 的 I/O，查询程序运行一次所用的时钟周期数至少为 500。在设备 A 工作期间，为保证数据不丢失，每秒需对其查询至少 200 次，则 CPU 用于设备 A 的 I/O 的时间占整个 CPU 时间的百分比至少是。
A. 0.02% B. 0.05% C. 0.20% D. 0.50%

16、某设备以中断方式与 CPU 进行数据交换，CPU 主频为 1 GHz，设备接口中的数据缓冲寄存器为 32 位，设备的数据传输率为 50 kB/s。若每次中断开销（包括中断响应和中断处理）为 1 000 个时钟周期，则 CPU 用于该设备输入 / 输出的时间占整个 CPU 时间的百分比最多是
A. 1.25% B. 2.5% C. 5% D. 12.5%

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>A</td><td>B</td><td>C</td><td>B</td><td>B</td><td>C</td><td>C</td><td>C</td></tr><tr><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td><td>16</td></tr><tr><td>D</td><td>A</td><td>A</td><td>B</td><td>D</td><td>D</td><td>C</td><td>A</td></tr></table>

## 考点聚焦5、DMA

在外设和主存储器之间开辟一条“直接数据通道”，在不需要 CPU 干预也不需要软件介入的情况下在两者之间进行的高速数据传送方式。

停止CPU访存

周期挪用

交替访问

工作过程：

![](images/p12_c3cb35bd6a2b5b00929b368a75add07f108e0ead055620e6d38fe36c104c1cc4.jpg)

## DMA 方式与程序中断方式的比较

(1) 数据传送 程序 硬件

(2) 响应时间 指令执行结束 存取周期结束

（3）处理异常情况 能 不能

(4) 中断请求 低 高

(5) 优先级 传送数据 后处理

1、主机与外围设备之间传送数据时，CPU工作效率最高的方式是（）。  
A. 程序查询方式 B. 中断方式  
C. DMA方式 D. 暂定访问方式

2、在DMA传送方式中，由（）发出DMA请求，在传送期间总线控制权由（）掌握。A.外部设备、CPU B.DMA控制器、DMA控制器C.外部设备、DMA控制器 D.DMA控制器、内存

3、以下有关DMA方式的叙述中，错误的是（）。  
A.在DMA方式下，DMA控制器向CPU请求的是总线使用权  
B.DMA方式可用于键盘和鼠标的数据输入  
C.在数据传输阶段，不需要CPU介入，完全由DMA控制器控制  
D.DMA方式要用到中断处理

4、下列叙述中，（）是正确的。
A. 程序中断方式和 DMA 方式中实现数据传送都需要中断请求
B. 程序中断方式中有中断请求，DMA 方式中没有中断请求
C. 程序中断方式和 DMA 方式中都有中断请求，但目的不同
D. DMA 要等指令周期结束时才可以进行周期窃取

5、下列关于 DMA 方式的叙述中，正确的是
I. DMA 传送前由设备驱动程序设置传送参数
II. 数据传送前由 DMA 控制器请求总线使用权
III. 数据传送由 DMA 控制器直接控制总线完成

IV. DMA 传送结束后的处理由中断服务程序完成
A. 仅 I、II B. 仅 I、III、IV
C. 仅 II、III、IV D. I、II、III、IV

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>C</td><td>C</td><td>B</td><td>C</td><td>D</td></tr></table>

6、假定一个字长为 32 位的 CPU 的主频为 500MHz，硬盘的传输速率为 4MB/s。

（1）采用中断方式进行数据传送，每次中断传输4字块数据。每次中断的开销（包括中断响应和中断处理的时间）是500个时钟周期，问CPU用于磁盘数据传送的时间占整个CPU时间的百分比是多少？

每次中断传输一个4字块（16个字节），则CPU每秒应该至少执行4MB/16B=250K中断，即每秒用于中断的时钟周期数为 $250K\times500=125\times10^{6}$ ，故CPU用于磁盘数据传送的时间占整个CPU时间的百分比为 $125\times10^{6}\div(500\times10^{6})=0.25=25\%$ .

（2）采用 DMA 方式进行数据传送，每次 DMA 传输的数据量为 8KB。如果 CPU 在 DMA 预处理时花了 1000 个时钟周期，在 DMA 后处理时花了 500 个时钟周期，问 CPU 用于磁盘数据传送的时间占整个 CPU 时间的百分比为多少？

4MB 需要 DMA 次数为 4MB/8KB=500 次

即每秒用于 DMA 上的时钟周期数为 $500 \times (1000 + 500) = 750 \times 10^{3}$ ，故 CPU 用于磁盘数据传送的时间占整个 CPU 时间的百分比为 $750 \times 10^{3} \div (500 \times 10^{6}) = 1.5 \times 10^{-3} = 0.15\%$ .

总结

1、总线性能 2、中断工作过程 异常
3、DMA 工作过程 4、综合应用题

# 操作系统习题带刷

## 强化目标

1、聚焦常考点，必考点

2、习题带刷，强化知识

3、知其然，知其所以然

## 考试目标

1. 掌握操作系统的基本概念、方法和原理，了解操作系统的结构、功能和服务，理解操作系统所采用的策略、算法和控制。

2. 能够从计算机系统的角度理解并描述应用程序、操作系统内核和计算机硬件协作完成任务的过程。

3. 能够运用操作系统的原理，分析并解决计算机系统中与操作系统相关的问题。

命题规律

历届真题，始于2009年

选择题

概念为主，计算为辅，原理灵活

应用题

八大策略

三剑客 同步与互斥（PV 操作），地址映射机制和文件物理结构（含磁盘）计算机组成原理的融合

虚拟存储 中断和 DMA 磁盘

## 第一章 操作系统概述

## 题型---选择题

基本特性 并发 共享 虚拟 异步

发展历程 批处理 分时 实时

运行环境 内核模式/用户模式

中断/异常

系统调用

结构

分层，模块化，宏内核，微内核，外核。

引导和虚拟机

## 考点聚焦1、操作系统基本概念

具有并发、共享、虚拟和异步四个基本特征

1. 并行与并发

并行性是指两个或多个事件在同一时刻发生。

并发性是指两个或多个事件在同一时间间隔内发生。

2. 互斥

共享方式和同时访问

发展历程

1、人工操作方式

2、单道批处理

3、多道批处理

4、分时系统

5、实时系统

接口

1. 用户接口

(1) 联机用户接口。
联机用户，命令接口和解释程序

(2) 脱机用户接口。
脱机用户，作业控制语言

(3) 图形用户接口。

2. 程序接口

程序接口是为用户程序在执行中访问系统资源而设置的，是用户程序取得操作系统服务的唯一途径。

由一组系统调用组成的，每一个系统调用都是一个能完成特定功能的子程序。

1、从用户的观点看，操作系统是（）。  
A.用户与计算机之间的接口  
B.控制和管理计算机资源的软件  
C.合理地组织计算机工作流程的软件  
D.由若干层次的程序按一定的结构组成的有机体

2、操作系统的两个最主要的特征是（）。  
A. 并发性和虚拟性 B. 并发性和共享性  
C. 共享性和异步性 D. 共享性和虚拟性

3、下列选择中，（）不是操作系统关心的主要问题。
A. 管理计算机裸机
B. 设计、提供用户程序与计算机硬件系统的界面
C. 管理计算机系统资源
D. 高级程序设计语言的编译器

4、在计算机系统中，操作系统是（）。  
A.处于裸机之上的第一层软件 B.处于硬件之下的底层软件C.处于应用软件之上的系统软件 D.处于系统软件之上的用户软件

5、所谓（）是指将一个以上的作业放入主存，并且同时处于运行状态，这些作业共享处理机和外围设备等其他资源。
A. 多重处理
B. 多道程序设计
C. 实时处理
D. 共同执行

6、（）不是分时系统的基本特征。
A. 同时性    B. 独立性    C. 实时性    D. 交互性

7、批处理系统的主要缺点是（）。A. CPU 的利用率不高 B. 失去了交互性C. 不具备并行性 D. 以上都不是

8、为了使系统中所有的用户都能得到及时地响应，该操作系统应该是（）。  
A. 多道批处理系统 B. 分时系统  
C. 实时系统 D. 网络系统

9、下面关于操作系统论述中正确的是（）。  
A. 批处理作业必须具有作业控制信息  
B. 分时系统不一定都具有人机交互功能

C. 从响应时间角度看，实时系统与分时系统相似  
D. 由于采用了分时技术，用户可以独占计算机资源

10、对系统的如下指标
Ⅰ．内存容量 Ⅱ．设备数量
Ⅲ．CPU速度 Ⅳ．中断响应时间

在多道程序设计中，道数限制要考虑的因素是（）。  
A. I和II B. II和IV  
C. III和IV D. I和IV

11、下列选项中，操作系统提供给应用程序的接口是（）。  
A.系统调用 B.中断C.库函数 D.原语

12、下列关于批处理系统的叙述中正确的是（）。  
I. 批处理系统允许多个用户与计算机直接交互  
II. 批处理系统分为单道批处理系统和多道批处理系统  
III. 中断技术使得多道批处理系统的 I/O 设备可与 CPU 并行工作  
A. 仅 II、III B. 仅 II  
C. 仅 I、II D. 仅 I、III

13、下列关于多任务操作系统的叙述中，正确的是（）。  
I.具有并发和并行的特点  
II.需要实现对共享资源的保护  
III.需要运行在多CPU的硬件平台上

A.仅I B.仅II C.仅I、II D.I、II、III

14、某单 CPU 系统中有输入和输出设备各 1 台，现有 3 个并发执行的作业，每个作业的输入、计算和输出时间均分别为 2ms、3ms 和 4ms，且都按输入、计算和输出的顺序执行，则执行完 3 个作业需要的时间最少是（）。A. 15ms B. 17ms C. 22ms D. 27ms

15、在下列选项中，（）不属于操作系统提供给用户的可使用资源。
A. 中断机制    B. 处理机
C. 存储器    D. I/O 设备

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>A</td><td>B</td><td>D</td><td>A</td><td>B</td><td>C</td><td>B</td><td>B</td></tr><tr><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td><td rowspan="2"></td></tr><tr><td>A</td><td>A</td><td>A</td><td>A</td><td>C</td><td>B</td><td>A</td></tr></table>

16、为何引入多道程序设计？在多道程序系统中，内存中作业的道数是否越多越好？请说明原因。

参考答案:

引入多道程序设计技术是为了提高计算机系统资源的利用率。

在多道程序系统中，内存中作业的道数并非越多越好。一个计算机系统中的内存、外设等资源是有限的，只能容纳适当数量的作业，当作业道数增加时，将导致对资源的竞争激烈，系统开销增大，从而导致作业的执行缓慢，系统效率下降。

## 考点聚焦2、程序运行环境

特权指令：有少数指令是为编制系统管理程序专门设置的。

如果用户误用这些特权指令，称为非法指令，将引发故障中断。

内核模式：核心态（管态、系统态）是系统管理程序执行时的状态。

具有较高的特权，能执行一切指令，访问所有的寄存器和存储区

用户模式：用户态（目态）是程序执行时的状态。

具有较低的特权，只能执行规定指令，访问指定的寄存器和存储区

## 中断与异常

所谓中断（interrupt）是指处理机对系统中或系统外发生的异步事件的响应。

异步事件是指无一定时序关系的随机发生的事件，如外部设备完成了数据传输任务，某一实时控制设备出现情况等。

异常（有时也称为陷阱 trap）是指由系统发起的一次确定的服务过程（有些地方也称为软中断，内中断和陷入）。

## 系统调用

在 OS 中提供系统调用的目的，是使应用程序可以通过它间接调用 OS 中的相关过程，取得相应的服务。

系统调用在本质上是应用程序请求 OS 内核完成某功能时的一种过程调用，但它是一种特殊的过程调用，它与一般的过程调用有下述几方面的明显差别：

(1) 运行在不同的系统状态。

(2) 状态的转换。

(3) 返回问题。

(4) 嵌套调用。

1、计算机系统中设置的访管指令，（）执行。
A. 只能在目态    B. 只能在管态
C. 既可在目态又可在管态    D. 在目态和管态下都不能

2、当硬件中断装置发现有事件发生，就会中断正在占用 CPU 的程序执行，让操作系统的（）占用 CPU。
A. 系统调用程序 B. 中断处理程序
C. 作业管理程序 D. 文件管理程序

3、为了使计算机在运行过程中能及时处理内部和外部发生的各种突发性事件，现代操作系统采用了（）机制。
A. 查询    B. 中断    C. 调度    D. 进程

4、下列选项中，不可能在用户态发生的事件是（）。  
A. 系统调用 B. 外部中断 C. 进程切换 D. 缺页

5、对如下中断事件
Ⅰ．时钟中断 Ⅱ．访管中断
Ⅲ．缺页中断 Ⅳ．控制台中断

能引起外部中断的事件是（）。  
A. I和II B. II和III C. III和IV D. I和IV

6、若一个用户进程通过 read 系统调用读取一个磁盘文件中的数据，则下列关于此过程的叙述中，正确的是（）。  
I．若该文件的数据不在内存，则该进程进入睡眠等待状态  
II．请求 read 系统调用会导致 CPU 从用户态切换到核心态  
III．read 系统调用的参数应包含文件的名称  
A. 仅 I、II B. 仅 I、III C. 仅 II、III D. I、II 和 III

7、中断处理和子程序调用都需要压栈以保护现场，中断处理一定会保存而子程序调用不需要保存其内容的是（）。A. 程序计数器 B. 程序状态字寄存器C. 通用数据寄存器 D. 通用地址寄存器

8、什么为核心态、用户态、特权指令？下列哪些指令为特权指令？
（1）改变存储器管理寄存器
（2）写程序计数器
（3）读日历钟
（4）改变处理器优先级

参考答案:

核心态是 CPU 运行操作系统代码，用户态是 CPU 运行用户程序代码的状态。特权指令是只能由操作系统而不是用户调用的指令。

(1) 是 (2) 否 (3) 否 (4) 是

9、下列选项中，通过系统调用完成的操作是（）。  
A.页置换 B.进程调度C.创建新进程 D.生成随机整数

10、下列指令中，只能在内核态执行的是（）。  
A. trap 指令 B.I/O 指令  
C. 数据传送指令 D. 设置断点指令

11、下列与中断相关的操作中，由操作系统完成的是（）。  
I. 保存被中断程序的断点 II. 提供中断服务  
III. 初始化中断向量表 IV. 保存中断屏蔽字  
A. 仅 I、II B. 仅 I、II、IV  
C. 仅 III、IV D. 仅 II、III、IV

12、下列关于系统调用的叙述中，正确的是（）。  
I. 在执行系统调用服务程序的过程中，CPU处于内核态  
II. 操作系统通过提供系统调用避免用户程序直接访问外设  
III. 不同的操作系统为应用程序提供了统一的系统调用接口  
IV. 系统调用是操作系统内核为应用程序提供服务的接口  
A. 仅I、IV B. 仅II、III  
C. 仅I、II、IV D. 仅I、III、IV

13、在中断发生后，进入中断处理的程序属于（）。  
A.用户程序  
B.可能是应用程序，也可能是操作系统程序  
C.操作系统程序  
D.既不是应用程序，也不是操作系统程序

14、用户程序在目态下使用特权指令引起的中断属于（）。  
A. 硬件故障中断 B. 程序中断  
C. 外部中断 D. 访管中断

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td></tr><tr><td>A</td><td>B</td><td>B</td><td>C</td><td>D</td><td>A</td><td>B</td></tr><tr><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td></tr><tr><td>/</td><td>C</td><td>B</td><td>D</td><td>C</td><td>C</td><td>B</td></tr></table>

## 考点聚焦 3、操作系统结构

分层，模块化，宏内核，微内核，外核。

1、下列选项中，（）不属于模块化操作系统的特点  
A、很多模块化的操作系统，可以支持动态加载新模块到内核，适应性强  
B、内核中的某个功能模块出错不会导致整个系统崩溃，可靠性高  
C、内核中的各个模块，可以相互调用，无需通过消息传递进行通信，效率高  
D、各模块间相互依赖，相比于分层式操作系统，模块化操作系统更难以调试和验证

2、用（）设计的操作系统结构清晰且便于调试。
A. 分层式构架
B. 模块化构架
C. 微内核构架
D. 宏内核构架

3、下列关于层次式结构操作系统的说法中，（）是错误的。
A. 各层之间只能是单向依赖或单向调用
B. 容易实现在系统中增加或替换一层而不影响其他层
C. 具有非常灵活的依赖关系
D. 系统效率较低

4、下列说法中，（）不适于描述微内核操作系统。
A. 内核足够小
B. 功能分层设计
C. 基于 C/S 模式
D. 策略与机制分离

5、关于操作系统外核，错误的是（）  
A、外核可以给用户进程分配未经抽象的硬件资源  
B、用户进程通过调用“库”请求操作系统外核的服务  
C、外核负责完成进程调度  
D、外核可以减少虚拟硬件资源的“映射”开销，提升系统效率

6、虚拟机的实现，离不开虚拟机管理程序（VMM），下列说法中正确的是（）。①第一类虚拟机管理程序直接运行在硬件之上，通常效率高于第二类虚拟机管理程序②由于虚拟机管理程序的上层需要支持操作系统的运行、应用程序的运行，因此实现虚拟机管理程序的代码量通常大于实现一个完整的操作系统③虚拟机管理程序可将一台物理机器虚拟化为多台虚拟机器④为了支持客户操作系统的运行，第二类虚拟机管理程序需要完全运行在最高特权级A、①②③ B、①③ C、①②③④ D、①③④

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><td>B</td><td>A</td><td>C</td><td>B</td><td>C</td><td>B</td></tr></table>

## 考点聚焦 4、操作系统引导

传统 MBR 引导 MBR 分区

现代 UEFI 引导 GPT 分区

1、某计算机用硬盘作为启动盘，硬盘第一个扇区存放主引导记录，其中包含磁盘引导程序和分区表。磁盘引导程序用于选择要引导哪个分区的操作系统，分区表记录硬盘上各分区的位置等描述信息。硬盘被划分成若干个分区，每个分区的第一个扇区存放分区引导程序，用于引导该分区中的操作系统。系统采用多阶段引导方式，除了执行磁盘引导程序和分区引导程序外，还需要执行 ROM 中的引导程序。请回答下列问题。

（1）系统启动过程中操作系统的初始化程序、分区引导程序、ROM中的引导程序、磁盘引导程序的执行顺序是什么？

参考答案:

（1）执行顺序依次是 ROM 中的引导程序、磁盘引导程序、分区引导程序、操作系统的初始化程序。

总结  
概念理解  
理解概念  
还是概念

## 第二章 进程管理

## 题型---选择题和综合应用题

选择题

进程，线程，同步，互斥，死锁，调度等概念

## 应用题

同步与互斥，软，硬，基本思想，wait signal 模型（PV 操作）

调度算法，

银行家算法

## 考点聚焦1、进程概念

（1）进程是程序的一次执行。

（2）进程是一个程序及其数据在处理机上顺序执行时所发生的活动。

（3）进程是具有独立功能的程序在一个数据集合上运行的过程，它是系统进行资源分配和调度的一个独立单位。

## (1) 动态性。

进程具有动态的地址空间（数量和内容），地址空间上包括：

代码（指令执行和 CPU 状态的改变）数据（变量的生成和赋值）系统控制信息（进程控制块的建立和系统收回）

（2）并发性。多个进程实体同存于内存中，且能在一段时间内同时运行；

（3）独立性。各进程的地址空间相互独立，除非采用进程间通信手段；

（4）异步性。各进程按各自独立的、不可预知的速度向前推进

1、引入进程概念的关键在于（）。  
A.共享资源 B.独享资源C.顺序执行 D.便于执行

2、在单一处理机上执行程序，多道程序的执行是在（）进行的。
A. 同一时刻
B. 同一时间间隔内
C. 某一固定时刻
D. 某一固定时间间隔内

3、程序运行时，独占系统资源，只有程序本身能改变系统资源状态，这是指（）。  
A. 程序顺序执行的再现性 B. 程序顺序执行的封闭性  
C. 并发程序失去封闭性 D. 并发程序失去再现性

4、一个进程是（）。A. 由协处理器执行的一个程序 B. 一个独立的程序 + 数据集 C. PCB 结构、程序和数据的集合 D. 一个独立的程序

5、进程具有的特性包括：（）。 $①$ 动态性 $②$ 共享性 $③$ 并发性 $④$ 相互制约性 $⑤$ 独立性 $⑥$ 静态性  
A. $①③④⑤$ B. $①②④⑤$ C. $②④⑤⑥$ D. $①②④⑥$

6、进程与程序之间有密切联系，但又是不同的概念。二者的一个本质区别是（）。  
A. 程序是静态概念，进程是动态概念。  
B. 程序是动态概念，进程是静态概念。  
C. 程序保存在文件中，进程存放在内存中。  
D. 程序顺序执行，进程并发执行。

7、并发进程执行的相对速度是（）。A. 由进程的程序结构决定的 B．由进程自己来控制的 C. 与进程调度策略有关的 D. 在进程被创建时确定的

8、下列选项中，导致创建新进程的操作是。
Ⅰ．用户登录成功 Ⅱ．设备分配
Ⅲ．启动程序执行
A. 仅Ⅰ和Ⅱ B. 仅Ⅱ和Ⅲ
C. 仅Ⅰ和Ⅲ D. Ⅰ、Ⅱ和Ⅲ

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>A</td><td>B</td><td>B</td><td>C</td><td>A</td><td>A</td><td>C</td><td>C</td></tr></table>

9、何谓并行？何谓并发？在单处理机系统中，下述并行和并发现象哪些可能发生，哪些不会发生？

（1）进程与进程之间的并行。

（2）进程与进程之间的并发。

（3）处理机与设备之间的并行。

（4）处理机与通道之间的并行。

（5）通道与通道之间的并行。

(6) 设备与设备之间的并行。

## 参考答案

所谓并行是指同一时刻同时进行，进程并行需要多处理器的支持。所谓并发，是指在一段时间内，多个进程都在向前推进。

进程与进程之间的并行不会发生，其他都会发生。

10、操作系统中为什么要引入进程的概念？为了实现并发进程间的合作和协调工作，以及保证系统的安全，操作系统在进程管理方面应做哪些工作？

## 参考答案

（1）操作系统引入进程，是为了让程序并发方式执行，能够充分利用系统资源，提高系统的处理能力。

但由于系统资源是有限的，诸多并发执行的程序在共享资源的同时，必将引起资源的竞争。

此时如果不制定特定的规则和方法，必将使这种共享和竞争呈现无序状态。

程序的执行结果也将不可避免地失去封闭性和可再现性，从而得不出正确的、预期的结果。

正因为如此，多道程序设计中需要引入一个能描述程序执行过程，且能用来共享资源的基本单位——那就是“进程”。

因此，进程可以被定义为“可并发执行的程序在一个数据集合上的执行过程”。

## （2）操作系统对进程管理方面应做如下工作：

进程控制。

包括进程创建与撤销，进程在运行过程中的状态转换，以及实现对进程控制块的维护等操作。

## 进程调度。

操作系统必须按一定算法在就绪进程中选择一个进程，把处理机分配给它，使它顺利地投入运行。为此，进程调度应具有 CPU 现场信息的保护和恢复功能。

进程同步。

对于一组合作的进程，它们的推进速度应当受到某种约束，以便协调一致地向前推进。因此系统必须设立同步控制机制，对所有进程的运行进行协调。协调方式包括进程互斥方式和进程同步方式。

进程通信。

在多道程序环境下，进程之间往往要互相发送一些信息。操作系统应提供有关的通信调用和通信规范，保证实现这些进程之间的信息交换。进程之间的通信种类是很多的，控制机制也有很多。

## 考点聚焦2、进程的状态

就绪态 执行态 阻塞态（等待）
Ready running block

1、系统在（）发生从目态到管态的转换。
A. 发出 P 操作时
B. 发出 V 操作时
C. 执行系统调用时
D. 执行置程序状态字时

2、支持多道程序设计的操作系统在运行过程中，不断地选择新进程运行来实现 CPU 的共享，但其中（）不是引起操作系统选择新进程的直接原因。
A. 运行进程的时间片用完
B. 运行进程出错
C. 运行进程要等待某一事件的发生
D. 有新进程进入就绪状态

3、进程状态从就绪态到运行态的转化工作是由（）完成的。
A. 作业调度
B. 中级调度
C. 进程调度
D. 设备调度

4、如果某一进程在运行时，因某种原因暂停，此时将脱离运行状态，而进入（）。  
A. 自由状态 B. 停止状态  
C. 阻塞状态 D. 静止状态

5、下列选项中，降低进程优先级的合理时机是（）。  
A. 进程的时间片用完 B. 进程刚完成I/O，进入就绪队列  
C. 进程长期处于就绪队列中 D. 进程从就绪状态转为运行状态

6、进程从运行态到阻塞态可能是（）。  
A. 运行进程执行了P操作 B．进程调度程序的调度  
C．运行进程的时间片用完 D. 运行进程执行了V操作

7、下列选项中，可能导致当前进程 P 阻塞的事件是（）。  
I. 进程 P 申请临界资源  
II. 进程 P 从磁盘读数据

III. 系统将 CPU 分配给高优先权的进程
A. 仅 I    B. 仅 II
C. 仅 I、II    D. I、II、III

8、下面关于进程的叙述中，正确的是（）。  
A. 进程获得CPU运行是通过进程调度程序得到的  
B. 优先级是进程调度的重要依据，一旦确定就不能改变  
C. 单CPU的系统中，任意时刻都有一个进程处于运行状态  
D. 进程申请CPU得不到满足时，其状态变为阻塞

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>C</td><td>B</td><td>C</td><td>C</td><td>A</td><td>A</td><td>C</td><td>A</td></tr></table>

9、请画出进程的状态转换图。并说明是什么事件引起每种状态的变迁？

参考答案:

阻塞→就绪：等待事件完成（如 I/O 结束）。

运行→终止：正常结束或异常退出。

## 考点聚焦 3、进程控制、组织和通信

1. 进程控制块

1）进程标识符

进程标识符用于唯一地标识一个进程。

2）处理机状态

3）进程调度信息

4）进程控制信息

2. 进程控制块的组织方式

（1）线性方式， （2）链接方式， （3）索引方式

2、进程控制一般是由 OS 的内核中的原语来实现的。

所谓原语即原子操作，要么全做，要么不做，一般是通过屏蔽中断来完成的。

1）进程创建。create

2）进程撤销。halt

3）进程阻塞。block

4）进程唤醒。wakeup

5）进程挂起。suspend

6）进程激活。activate

---

<!-- 分块 13: p695-754 -->

3、进程通信是指进程之间的信息交换。

wait() P、signal() V 操作称为低级通信。

高级通信是指进程之间以较高的效率传送大量数据的通信方式。

高级通信方式可分为三大类：

共享内存、消息传递以及管道机制。

1、在实现进程通信时会导致调用 Send 原语的进程被设置成“等信箱”状态的原因是（）。A. 指定的信箱不存在 B. 调用时没有设置参数C. 指定的信箱中无信件 D. 指定的信箱中存满了信件

2、对进程的管理和控制使用（）。A.指令 B.原语 C.信号量 D.信箱通信

3、下列操作中，操作系统在创建新进程时，必须完成的是（）。I. 申请空白的进程控制块 II. 初始化进程控制块

III. 设置进程状态为执行态
A. 仅 I    B. 仅 I、II    C. 仅 I、III    D. 仅 II、III

4、P、V操作是（）。A. 两条低级进程通信原语 B. 两组不同的机器指令C. 两条系统调用命令 D. 两条高级进程通信原语

5、用信箱实现进程间相互信息的通信机制要有两个通信原语，它们是（）。  
A. “发送”原语和“执行”原语  
B. “就绪”原语和“执行”原语  
C. “发送”原语和“接收”原语  
D. “就绪”原语和“接收”原语

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>D</td><td>B</td><td>B</td><td>A</td><td>C</td></tr></table>

6、进程之间有哪些基本的通信方式？它们分别有什么特点？适用于哪些场合？

进程通信根据交换信息量的多少分为高级通信和低级通信。低级通信一般只传送一个或几个字节的信息，以达到控制进程执行速度的作用（如 PV 操作）；

高级通信则要传送大量数据，目的不是为了控制进程的执行速度，而是为了交换信息。高级进程通信方式大致归为3类：共享存储器，管道文件，消息传递。

（1）共享存储器：在内存中分配一片空间作为共享存储区。需要进行通信的进程把它附加到自己的地址空间中，不需要则把它取消。

（2）管道文件：连接两个命令的一个打开文件。一个命令向该文件中写入数据，另一个命令从该文件中读出数据。

（3）消息传递：以消息为单位在进程间进行数据交换。

## 考点聚焦 4、线程概念

线程——作为调度和分派的基本单位

如何能使多个程序更好地并发执行，同时又尽量减少系统的开销，将进程的上述两个属性分开，由 OS 分开处理，

即并不把作为调度和分派的基本单位也同时作为拥有资源的单位，以做到“轻装上阵”；

1. 调度的基本单位 进程内切换代价低

在同一进程中，线程的切换不会引起进程的切换，但从一个进程中的线程切换到另一个进程中的线程时，将会引起进程的切换。

2. 并发性  
3. 拥有资源

线程自己不拥有系统资源，但它可以访问其隶属进程的资源4.独立性 相对进程来言，独立性低

5. 系统开销
切换代价而言，进程也是远高于线程的。
6. 支持多处理机系统
线程的实现机制
1、用户级线程；
2、内核支持线程；
3、两种类型的线程的融合—组合方式。

![](images/p13_7cac90cab8a2988619dfac05077b5135146fbc012ae43faa03c108357477fc7a.jpg)

线上5分/页打印，包邮到家操作简单，一看就会

1、下面关于线程的叙述中，正确的是（）。  
A.不论是系统支持线程还是用户级线程，其切换都需要内核的支持。  
B.线程是资源的分配单位，进程是调度和分配的单位。  
C.不管系统中是否有线程，进程都是拥有资源的独立单位。  
D.在引入线程的系统中，进程仍是资源分配和调度分派的基本单位。

2、下面关于进程和线程的说法，正确的是（）。

A. 线程是进程中可独立执行的子任务，一个进程可以包含一个或多个线程，一个线程可以属于一个或多个进程。  
B. 多线程技术具有明显的优越性，如速度快、通信简便、设备并行性高等。  
C. 由于线程不作为资源分配单位，线程之间可以无约束地并行执行。

D. 线程又称为轻型进程，因为线程都比进程小。

3、在支持多线程的系统中，进程P创建的若干个线程不能共享的是（）。  
A. 进程P的代码段 B. 进程P中打开的文件  
C. 进程P的全局变量 D. 进程P中某线程的栈指针

4、下列关于进程和线程的叙述中，正确的是（）。  
A. 不管系统是否支持线程，进程都是资源分配的基本单位  
B. 线程是资源分配的基本单位，进程是调度的基本单位  
C. 系统级线程和用户级线程的切换都需要内核的支持  
D. 同一进程中的各个线程拥有各自不同的地址空间

5、下列关于线程的叙述中，正确的是（）。

I. 在采用轮转调度算法时，一进程拥有 10 个用户级线程，则在系统调度执行时间上占用 10 个时间片
II. 属于同一个进程的各个线程共享栈空间
III. 同一进程中的线程可以并发执行，但不同进程内的线程不可以并发执行

IV. 线程的切换，不会引起进程的切换
A. 仅 I、II、III B. 仅 II、IV
C. 仅 II、III D. 全错

6、下列关于线程的描述中，错误的是（）。  
A. 内核级线程的调度由操作系统完成  
B. 操作系统为每个用户级线程建立一个线程控制块  
C. 用户级线程间的切换比内核级线程间的切换效率高

D. 用户级线程可以在不支持内核级线程的操作系统上实现

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><td>C</td><td>B</td><td>D</td><td>A</td><td>D</td><td>B</td></tr></table>

7、比较用户级线程与系统级线程间在以下方面的差别和各自的优缺点。

（1）创建速度；（2）切换速度；（3）并行性；（4）TCB的存储位置。

用户级线程由系统库支持。线程的创建和撤销，以及线程状态的变化都由库函数控制并在目态完成。与线程相关的控制结构 TCB 保存在目态空间，并由运行系统维护。

由于用户级线程对操作系统不可见，系统调度仍以进程为单位，核心栈的个数与进程个数相对应。

用户级线程的优点在于：

（1）线程不依赖于操作系统，可以采用与问题相关的调度策略，灵活性好；

（2）同一进程中的线程切换不需进入操作系统，因而实现效率较高。

用户级线程的缺点在于：

（1）同一进程中的多个线程不能真正并行，即使在多处理机环境中；

（2）由于线程对操作系统不可见，调度在进程级别，某进程中的一个线程通过系统调用进入操作系统受阻，该进程的其他线程也不能运行。

核心级别线程通过系统调用由操作系统创建，线程的控制结构 TCB 保存于操作系统空间，线程状态转换由操作系统完成。

由于系统调度以线程为单位，操作系统还需要为每个线程保持一个核心栈。

核心级线程的优点是并发性好，在多 CPU 环境中同一进程中的多个线程可以真正并行执行。

核心级别线程的缺点是线程控制和状态转换需要进入操作系统完成，系统开销比较大。

![](images/p13_eff88d3a32f8baf15cbf00f1ff2589846c1dfd5fadd348cb635a89a5df74019a.jpg)

## 考点聚焦5、同步与互斥

1. 两种形式的制约关系

1）间接相互制约关系

2）直接相互制约关系

2. 临界资源（Critical Resource）

诸进程间应采取互斥方式，实现对这种资源的共享。

3. 临界区（critical section）

人们把在每个进程中访问临界资源的那段代码称为临界区（critical section）。

4. 同步机制应遵循的规则

(1) 空闲让进。

(2) 忙则等待。

(3) 有限等待。

(4) 让权等待。

```c
5、PV 操作原语 wait signal
typedef struct {
    int value;
    struct PCB *list;
} semaphore;
wait(semaphore *S){
S->value--;
if (S->value<0)
    block(S->list);
}
signal(semaphore *S){
S->value++;
if (S->value≤0)
    wakeup(S->list); }
```

线上5分/页打印，包邮到家操作简单，一看就会

6、利用信号量实现进程互斥 mutex 作为互斥锁使用

```javascript
semaphore mutex=1;
```

```solidity
void P1(void) {
    while(1) {
    wait(mutex);
    critical section
    signal(mutex);
    }
}
```

7、利用信号量实现前趋关系

利用信号量来描述程序或语句之间的前趋关系。  
在进程 $\mathbb{P}_1$ 中，用 $\mathrm{S}_1;$ signal（S）；  
在进程 $\mathbb{P}_2$ 中，用wait（S）； $\mathrm{S}_2;$

8、经典问题

生产者和消费者  
读者与写者  
哲学家就餐  
扩展问题  
理发师问题  
独木桥问题

void P2(void) {
    while(1) {
    wait(mutex);
    critical section
    signal(mutex);
    }
}

1、两个进程合作完成一个任务。在并发执行中，一个进程要等待其合作伙伴发来消息，或者建立某个条件后再向前执行，这种制约性合作关系被称为进程的（）。A.同步 B.执行 C.互斥 D.调度

2、进程之间存在哪几种相互制约关系？各是什么原因引起的？下列活动分别属于哪种制约关系？

（1）若干同学去图书馆借同一本书。

（2）两队举行篮球比赛。

（3）流水线生产的各道工序。

（4）商品生产和消费。

## 参考答案:

同步问题是存在逻辑关系的进程之间相互等待产生的制约关系，互斥问题是相互无逻辑关系的进程间竞争使用相同的资源所发生的制约关系。

1, 2 互斥 3, 4 同步

3、下列准则中，实现临界区互斥机制必须遵循的是
I．两个进程不能同时进入临界区
II．允许进程访问空闲的临界资源
III．进程等待进入临界区的时间是有限的
IV．不能进入临界区的执行态进程立即放弃 CPU
A. 仅 I、IV    B. 仅 II、III
C. 仅 I、II、III    D. 仅 I、III、IV

4、我们把在一段时间内，只允许一个进程访问的资源，称为临界资源，因此，我们可以得出下列论述，正确的论述为（）。  
A. 对临界资源是不能实现资源共享的。  
B. 只要能使程序并发执行，这些并发执行的程序便可对临界资源实现共享。  
C. 为临界资源分配上相应的设备控制块后，便能被共享。  
D. 对临界资源，应采取互斥访问方式，来实现共享。

5、有三个进程共享同一段程序段，而每次最多允许两个进程进入该程序段，若用 PV 操作作为同步机制，而信号量 S 的取值范围为（）。A. 2, 1, 0, -1 B. 3, 2, 1, 0 C. 2, 1, 0, -1, -2 D. 1, 0, -1, -2

6、下面临界区概念论述正确的是（）。  
A.临界区是指进程中用于实现进程互斥的那段程序代码B.临界区是指进程中用于实现进程同步的那段程序代码C.临界区是指进程中用于实现进程通信的那段程序代码D.临界区是指进程中用于访问临界资源的那段程序代码

7、V原语对信号量做运算后，（）。A.当 $S <   0$ 时进程继续执行 B.当 $S <   0$ 时要唤醒一个就绪进程C.当 $S\leqslant 0$ 时要唤醒一个等待进程 D.当 $S\leqslant 0$ 时要唤醒一个就绪进程

8、对于有两个并发进程的系统，设互斥信号量为 mutex，若 mutex=0，则（）。  
A. 表示没有进程进入与 mutex 相关的临界区  
B. 表示有一个进程进入与 mutex 相关的临界区  
C. 表示有一个进程进入与 mutex 相关的临界区，另一个进程等待进入  
D. 表示有两个进程进入与 mutex 相关的临界区

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>A</td><td>/</td><td>C</td><td>D</td><td>A</td><td>D</td><td>C</td><td>B</td></tr></table>

9、简述信号量 S 的物理含义。

S>0 时，S 表示可使用的资源数；

S=0 时，表示无资源可供使用；或表示不允许进程再进入临界区。

S<0 时，-S 表示等待使用资源的进程个数或表示等待进入临界区的进程个数（假设每个进程只需要 1 个 S 资源）。

当 S>0 时，调用 P（S）的进程不会等待；调用 V（S）后使可用资源数加 1 或使可用资源的进程数加 1。

当 S<0 时，调用 P（S）的进程必须等待；调用 V（S）后将释放一个等待使用资源者或释放一个等待进入临界区域。

## 10、阅览室问题

假定一个阅览室最多可容纳 100 人，读者进入和离开阅览室时都必须在阅览室门口的一个登记表上进行登记，而且每次只允许一人进行登记操作，请用记录型信号量机制实现上述问题的同步。

```txt
semaphore empty=100, mutex=1;
while (true) {
    wait (empty);
    wait (mutex);
    进入登记；
    signal (mutex);
    阅读；
    wait (mutex);
    离开登记；
    signal (mutex);
    signal (empty); }
```

11、读者写者的变形，公平队列算法的设计思想是一个写者到达时，如果有正在工作的读者，该写者只要等待正在工作的读者完成就可以进行写操作，而不必等候其后面到来的读者也完成它们的工作。

该算法当一个写者在等待时，后到达的读者是在写者之后被挂起，而不是立即允许进入。

```c
while(true){    /*RRW    RWR    WRR*/
wait(wfirst);    Writer() {
wait(rmutex);    while(true) {
if( readcount==0)    wait(wfirst);
wait(wmutex);    wait(wmutex);
readcount =readcount+1;    perform write operation;
signal(rmutex);    signal(wmutex);
signal(wfirst);    signal(wfirst);
perform read operation;    }
wait(rmutex);    }
readcount=readcount-1;
if (readcount==0)
    signal(wmutex);
signal(rmutex);}
```

## 12、理发师问题（Barber Problem）

问题描述：理发店有一位理发师、一把理发椅和 n 把供等候理发的顾客坐的椅子。如果没有顾客，理发师便在理发椅上睡觉。一个顾客到来时，它必须叫醒理发师，如果理发师正在理发时，又有顾客来到，则如果有空椅子可坐，就坐下来等待，否则就离开。

```txt
int waiting=0;
semaphore customers=0, barbers=0, mutex=1;
void customer () {
    while (true) { void barber () {
    wait(mutex); while (true) {
```

```txt
if(waiting==N) wait(barbers)
{ signal(mutex), wait(mutex);
走人，return;} waiting=waiting-1;
else signal(mutex);
{ waiting=waiting+1; signal(customers);
signal(mutex);} }
signal(barbers);
wait(customers);
}
```

13、三个进程P1、P2、P3互斥使用一个包含N(N>0)个单元的缓冲区。P1每次用produce（）生成一个正整数并用put（）送入缓冲区某一空单元中；P2每次用getodd（）从该缓冲区中取出一个奇数并用countodd（）统计奇数个数；P3每次用geteven（）从该缓冲区中取出一个偶数并用counteven（）统计偶数个数。请用信号量机制实现这三个进程的同步与互斥活动，并说明所定义信号量的含义。要求用伪代码描述。

## 参考答案:

典型生产者和消费者的变形，P1 和 P2，P1 和 P3，生产者和消费者之间存在同步关系，资源数是 1，其次缓冲区显然是一个临界区，存在互斥关系。

定义信号量 odd 控制 P1 与 P2 之间的同步；even 控制 P1 与 P3 之间的同步；empty 控制生产者与消费者之间的同步；mutex 控制进程间互斥使用缓冲区。

```javascript
semaphore odd=0, even=0, empty=N, mutex=1;
```

P1 () {

x=produce（）；//生成一个数

wait（empty）；//判断缓冲区是否有空单元

wait（mutex）；//缓冲区是否被占用

Put (x) ;

signal (mutex); //释放缓冲区

```txt
if (x%2==0)
```

signal (even); //如果是偶数，向 P3 发出信号

```txt
else
    signal (odd); //如果是奇数，向P2发出信号
}
P2 () {
wait (odd); //收到P1发来的信号，已产生一个奇数
wait (mutex); //缓冲区是否被占用
getodd ();
signal (mutex); //释放缓冲区
signal (empty); //向P1发信号，多出一个空单元
countodd ();
}
```

```txt
P3 () {
wait (even); //收到 P1 发来的信号，已产生一个偶数
wait (mutex); //缓冲区是否被占用
geteven ();
signal (mutex); //释放缓冲区
signal (empty); //向 P1 发信号，多出一个空单元
counteven () ;
}
```

14、独木桥问题：东西向汽车过独木桥，为了保证安全，只要桥上无车，则允许一方的汽车过桥，待一方的汽车全部过完后，另一方的汽车才允许过桥。采用 PV 操作描述其过程。

```javascript
int count1=0, count2=0;
semaphore S=1; mutex1=1; mutex2=1;
void P左() {
    while(true) {
    wait(mutex1);
```

```txt
count1++;
if (count1==1) wait(S);
signal(mutex1);
过独木桥;
wait(mutex1);
count1--;
if(count1==0) signal(S);
signal(mutex1); } }
process P 右() {
while(true) {
    wait(mutex2);
    count2++;
    if (count2==1) wait(S);
    signal(mutex2);
    过独木桥;
    wait(mutex2);
    count2--;
    if(count2==0) signal(S);
    signal(mutex2);
}
```

## 考点聚焦6、调度概念

## 1、调度目标

(1) 资源利用率。CPU 利用率

(2) 公平性。

(3) 平衡性。I/0 计算

(4) 策略强制执行

批处理

1、周转时间小  
2、吞吐量大

3、CPU利用率高
分时系统 （1）响应时间快。（2）均衡性。
实时系统 （1）截止时间的保证。（2）可预测性。

2、调度实现-调度器 调度程序
排队器 分配器 上下文切换器

3、调度方式
抢占式
非抢占式

1、（）是指从作业进入系统到作业完成所经过的时间间隔；（）是从作业进入后备队列起，到被调度程序选中时的时间间隔。
A. 响应时间
B. 周转时间
C. 运行时间
D. 等待时间

2、作业调度是从输入井中处于（）状态的作业中选取作业调入主存运行。
A. 运行    B. 收容    C. 输入    D. 就绪

3、进程调度算法中的（）属于抢夺式的分配处理器的策略。
A. 时间片轮转算法    B. 非抢占式优先数算法
C. 先来先服务算法    D. 分级调度算法

4、下列事件中，可能引起进程调度程序执行的是（）。  
I.中断处理结束 II.进程阻塞  
III.进程执行结束 IV.进程的时间片用完  
A.仅I、III B.仅II、IV  
C.仅III、IV D.I、II、III和IV

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>BD</td><td>B</td><td>A</td><td>D</td></tr></table>

5、关于处理器调度，试问：  
1）什么是处理器的三级调度？  
2）处理器的三级调度分别在什么情况下发生？  
3）各级调度分别完成什么工作？

1）处理器的三级调度是指一个作业在运行过程中要遇到的高级调度（作业调度）、中级调度（进程对换）、低级调度（进程调度）。

不过，不是所有的操作系统都有三级调度，有些只实现其中的一级或两级，但是每个操作系统都有进程调度.

2）高级调度主要在需要从外存调入一个作业到内存中时发生；中级调度主要在内存紧张需要调出一些进程，或者内存空闲需要把先前调出的进程调回内存时发生，低级调度主要在正在执行的进程放弃 CPU 或者被其他优先级高的进程抢占 CPU 时发生。

3）高级调度的主要工作是决定外存的后备队列中哪个进程被调入到内存中，并给这个作业创建进程，给它分配必要的资源：中级调度的主要工作是在内存紧张时把就绪队列中暂时得不到执行的进程换到外存，也负责在内存较空闲时把换到外存的进程调进内存；低级调度的主要工作是决定把 CPU 分配给就绪队列中的哪个进程。

## 考点聚焦7、典型调度算法

(1) FIFO
(2) SJF/SPF
(3) 高响应比
(4) 优先级
(5) 多级反馈队列
(6) 时间片轮转

1、如果为每一个作业只建立一个进程，则为了照顾短作业用户，应采用（）；为了照顾紧急作业的用户，应采用（）；为能实现人机交互作用应采用（）；为了兼顾短作业和长时间等待的作业，应采用（）；为了使短作业、长作业及交互作业用户都比较满意，应采用（）；为了使作业的平均周转时间最短，应采用（）算法。
A. FCFS 调度算法    B. 短作业优先
C. 时间片轮转法    D. 多级反馈队列调度算法
E. 基于优先权的剥夺调度算法    F. 高响应比优先

2、现有3个同时到达的作业J1、J2和J3，它们的执行时间分别是T1、T2和T3，且 $\mathrm{T}1 < \mathrm{T}2 < \mathrm{T}3$ 。系统按单道方式运行且采用短作业优先算法，则平均周转时间是（）。A.T1+T2+T3 B.（T1+T2+T3）/3C.（3T1+2T2+T3）/3 D.（T1+2T2+3T3）/3

3、作业调度算法中所提到的响应比是指（）。  
A.作业等待时间与作业执行时间之比  
B.作业执行时间与作业等待时间之比  
C.作业执行时间与作业响应时间之比  
D.作业响应时间与作业执行时间之比

4、下列进程调度算法中，综合考虑进程等待时间和执行时间的是
A. 时间片轮转调度算法    B. 短进程优先调度算法
C. 先来先服务调度算法    D. 高响应比优先调度算法

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>B, E, C, F, D, B</td><td>C</td><td>D</td><td>D</td></tr></table>

## 考点聚焦8、死锁

在一组进程发生死锁的情况下，这组死锁进程中的每一个进程，都在等待另一个死锁进程所占有的资源。

如果一组进程中的每一个进程都在等待仅由该组进程中的其他进程才能引发的事件，那么该组进程是死锁的

死锁原因

1. 竞争不可抢占性资源引起死锁

2. 竞争可消耗资源引起死锁

3. 进程推进顺序不当引起死锁

必要条件

(1) 互斥条件。

(2) 请求和保持条件。

(3) 不可抢占条件。

(4) 循环等待条件。

死锁的处理方法

1、死锁预防

2、死锁避免

3、死锁检测

4、死锁解除

银行家算法

(1) 可利用资源向量 Available。

(2) 最大需求矩阵 Max。

(3) 分配矩阵 Allocation。

(4) 需求矩阵 Need。

安全性状态检测

work 向量
final 数组

1、某系统中有3个并发进程，都需要同类资源4个，则该系统不会发生死锁的最少资源数是（）个。
A. 9 B. 10 C. 11 D. 12

2、用银行家算法避免死锁时，检测到（）时才分配资源。
A. 进程首次申请资源时对资源的最大需求量超过系统现存的资源量
B. 进程已占用的资源数与本次申请资源数之和超过对资源的最大需求量
C. 进程已占用的资源数与本次申请的资源数之和不超过对资源的最大需求

C. 进程已占用的资源数与本次申请的资源数之和不超过对资源的最大需求量，且现存资源能满足所需的最大资源量
D. 进程已占用的资源数与本次申请的资源数之和不超过对资源的最大需求量，且现

D. 进程已占用的资源数与本次申请的资源数之和不超过对资源的最大需求量，且现存资源能满足本次申请量，但不能满足尚需的最大资源量

3、某系统采用了银行家算法，则下列叙述正确的是（）。

A. 系统处于不安全状态时一定会发生死锁  
B. 系统处于不安全状态时可能会发生死锁  
C. 系统处于安全状态时可能会发生死锁  
D. 系统处于安全状态时一定会发生死锁

4、某时刻进程的资源使用情况如下表所示。

<table><tr><td rowspan="2">进程</td><td colspan="3">已分配资源</td><td colspan="3">尚需分配</td><td colspan="3">可用资源</td></tr><tr><td>R1</td><td>R2</td><td>R3</td><td>R1</td><td>R2</td><td>R3</td><td>R1</td><td>R2</td><td>R3</td></tr><tr><td>P1</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td rowspan="4">0</td><td rowspan="4">2</td><td rowspan="4">1</td></tr><tr><td>P2</td><td>1</td><td>2</td><td>0</td><td>1</td><td>3</td><td>2</td></tr><tr><td>P3</td><td>0</td><td>1</td><td>1</td><td>1</td><td>3</td><td>1</td></tr><tr><td>P4</td><td>0</td><td>0</td><td>1</td><td>2</td><td>0</td><td>0</td></tr></table>

此时的安全序列是。
A. P1, P2, P3, P4
B. P1, P3, P2, P4
C. P1, P4, P3, P2
D. 不存在的

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>B</td><td>C</td><td>B</td><td>D</td></tr></table>

## 总结

1、进程和线程的概念  
2、PV操作  
3、调度算法  
4、死锁和银行家算法

## 第三章 存储管理

题型---选择题

地址映射机制

连续分配和离散分配

命中率，访问时间

题型---应用题

综合性（虚拟存储基本原理）

虚存和物理存储构成的层次结构

(计算机组成原理融合题型)

## 考点聚焦1、存储的基本概念

存储器的层次结构  
逻辑地址和物理地址  
地址映射机制  
内存保护机制  
内存共享机制

（1）静态重定位是在程序运行之前完成地址转换

动态重定位是将地址转换的时刻推迟到指令执行时进行。

（2）编译。由编译程序（Compiler）将用户源代码编译成若干个目标模块（Object Module）；

链接。由链接程序（Linker）将编译后形成的一组目标模块，以及它们所需要的库函数链接在一起，形成一个完整的装入模块（Load Module）；

装入。由装入程序（Loader）将装入模块装入内存。

1、静态重定位是在作业的（）中进行的，动态重定位是在作业的（）中进行的。
A. 编译过程
B. 装入过程

C. 修改过程 D. 执行过程

2、地址重定位的结果是得到（）。A.源程序 B.编译程序C.目标程序 D.执行程序

3、存储管理的目的是（）。A.方便用户 B.提高内存利用率C.方便用户和提高内存利用率 D.增加内存实际容量

4、（）是指目标模块装入内存时一次分配完作业所需的内存空间，不允许在运行过程中再分配内存。
A. 静态分配
B. 动态分配
C. 直接分配
D. 碎片拼接后再分配

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>B、D</td><td>D</td><td>C</td><td>A</td></tr></table>

## 考点聚焦 2、连续分配方式

单一连续分配、
固定分区分配
动态分区分配

首次适应算法，最佳适应算法、最坏适应算法和邻近适应算法

1、首次适应算法的空闲区是（）。A. 按地址递增顺序连在一起 B. 始端指针表指向最大空闲区 C. 按大小递增顺序连在一起 D. 寻找从最大空闲区开始

2、某基于动态分区存储管理的计算机，其主存容量为55MB（初始为空闲），采用最佳适配（Best Fit）算法，分配和释放的顺序为：分配15MB，分配30MB，释放15MB，分配8MB，分配6MB，此时主存中最大空闲分区的大小是（）。A. 7MB B. 9MB C. 10MB D. 15MB

选择参考答案:

<table><tr><td>1</td><td>2</td></tr><tr><td>A</td><td>B</td></tr></table>

## 考点聚焦 3、离散分配方式

基本分页存储管理方式、
基本分段存储管理方式
基本段页式存储管理方式

## 新东方在线

![](images/p13_b074e24edacc9a157b94758eed942dbc95028e442f395881c9a076c61258fe24.jpg)

![](images/p13_42f187710ca408379edbbb11637975cfb894e8e4dd3ae9f67bc92096105c10ac.jpg)

![](images/p13_40bc6cd447248c9fa785ced3423877021c9f89b9c9b3954bbe984494c474ca14.jpg)

![](images/p13_519f46226a98899a777714570c4286aea35a56a82b9b585cdf7be7e27acc0863.jpg)

1、操作系统为实现多道程序并发，对内存管理可以采用多种方式，其中代价最小的是（）。A. 分区管理 B. 分页管理 C. 分段管理 D. 段页式管理

2、分页式存储管理中，地址转换工作是由（）完成的。
A. 硬件 B. 地址转换程序 C. 用户程序 D. 装入程序

3、段式和页式存储管理的地址结构很类似，但是它们之间有实质上的不同。以下说法中，错误的是（）。A. 页式的逻辑地址是连续的，段式的逻辑地址可以不连续B. 页式的地址是一维的，段式的地址是二维的C. 分页是操作系统进行的，分段是用户确定的D. 页式采用动态重定位方式，段式采用静态重定位方式

4、在页式存储管理中，每个页表的表项实际上是用于实现（）。  
A. 访问内存单元 B. 静态重定位  
C. 动态重定位 D. 装载程序

5、下列措施中，能加快虚实地址转换的是（）。  
I．增大快表（TLB）容量 II．让页表常驻内存  
III．增大交换区（swap）  
A.仅I B.仅I、III C.仅I、II D.仅II、III

6、某计算机采用二级页表的分页存储管理方式，按字节编址，页大小为 $2^{10}\mathrm{B}$ ，页表项大小为2B，逻辑地址结构为：

## 页目录号 页号 页内偏移量

逻辑地址空间大小为 $2^{16}$ 页，则表示整个逻辑地址空间的页目录表中包含表项的个数至少是（）。A. 64 B. 128 C. 256 D. 512

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><td>A</td><td>A</td><td>D</td><td>C</td><td>C</td><td>B</td></tr></table>

## 考点聚焦4、虚拟存储管理

（1）虚拟扩充（只是逻辑上扩充了内存并非真正扩充了主存容量）、

（2）部分装入（每个作业不是全部一次性地装入内存，而是分成若干部分。在需要调入内存时，按部分装入内存）、

（3）离散分配（装入内存的作业部分不必占有连续的内存空间，而是“见缝插针”）、

（4）多次对换（作业运行时，程序和数据多次在主存和辅存之间对换）

请求调入和置换功能

页表项、缺页异常处理程序、地址转换机构

页面置换算法

1、最佳置换算法、

2、先进先出页面置换算法、

3、最近最久未使用页面置换算法

4、时钟页面置换算法

![](images/p13_5b394c3140e59b3528e7200a683da5c6b0f3f5939b4a6aad8413ef390b0418ff.jpg)

1、当系统发生抖动（thrashing）时，可以采取的有效措施是（）。I．撤销部分进程 II．增加磁盘交换区的容量

III. 提高用户进程的优先级
A. 仅 I    B. 仅 II    C. 仅 III    D. I、II

2、在请求分页管理中，若采用先进先出（FIFO）页面置换算法，可能会产生“FIFO异常”，“FIFO异常”指的是（）。

A.频繁地出页入页的现象  
B.分配的页面数增加，缺页中断的次数也可能增加  
C.进程交换的信息量过大导致系统工作区不足  
D.分配给进程的内存空间不足使进程无法正常工作

3、在虚拟存储系统中，若进程在内存中占3块（开始时为空），采用先进先出页面淘汰算法，但执行访问页号序列为1、2、3、4、1、2、5、1、2、3、4、5、6时，将产生（）次缺页中断。
A. 7 B. 8 C. 9 D. 10

4、下列说法正确的有（）。  
I.先进先出（FIFO）页面置换算法会产生Belady现象

11. 最近最少使用（LRU）页面置换算法会产生 Belady 现象

III. 在进程运行时，若它的工作集页面都在虚拟存储器内，则能够使该进程有效地运行，否则会出现频繁的页面调入/调出现象

IV. 在进程运行时, 若它的工作集页面都在主存储器内, 则能够使该进程有效地运行, 否则会出现频繁的页面调入/调出现象
A. I、III B. I, IV C. II、III D. II、IV

5、下面关于虚拟存储器的论述中，正确的是（）。

A. 在段页式系统中以段为单位管理用户的逻辑地址空间，以页为单位管理内存的物理地址空间，有了虚拟存储器才允许用户使用比内存更大的地址空间  
B. 为了提高请求分页系统中内存的利用率，允许用户使用不同大小的页面  
C. 为了能让更多的作业同时运行，通常只装入 $10\% - -30\%$ 的作业即启动运行  
D. 最佳置换算法是实现虚拟存储器的常用算法

## 选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>A</td><td>B</td><td>D</td><td>B</td><td>A</td></tr></table>

6、请求分页管理系统中，假设某进程的页表内容见表。

<table><tr><td>页号</td><td>页框号</td><td>有效位(存在位)</td></tr><tr><td>0</td><td>101H</td><td>1</td></tr><tr><td>1</td><td></td><td>0</td></tr><tr><td>2</td><td>254H</td><td>1</td></tr></table>

页面大小为 4KB，一次内存的访问时间为 100ns，一次快表（TLB）的访问时间为 10ns，处理一次缺页的平均时间为 $10^{8}$ ns（已含更新 TLB 和页表的时间），进程的驻留集大小固定为 2，采用最近最少使用置换算法（LRU）和局部淘汰策略。

假设①TLB初始为空；

②地址转换时先访问TLB，若TLB未命中，再访问页表（忽略访问页表之后的TLB更新时间）；

③有效位为 0 表示页面不在内存，产生缺页中断，缺页中断处理后，返回到产生缺页中断的指令处重新执行。

设有虚地址访问序列 2362H、1565H、25A5H，请问：

（1）依次访问上述三个虚地址，各需多少时间？给出计算过程。

（2）基于上述访问序列，虚地址 1565H 的物理地址是多少？请说明理由。

参考答案：（1）根据页式管理的工作原理，应先考虑页面大小，以便将页号和页内位移分解出来。页面大小为4KB，即 $2^{12}$ ，则得到页内位移占虚地址的低12位，页号占剩余高位。可得三个虚地址的页号P如下（十六进制的一位数字转换成4位二进制，因此，十六进制的低三位正好为页内位移，最高位为页号）：

2362H: P=2，访问快表 10ns，因初始为空，访问页表 100ns 得到页框号，合成物理地址后访问主存 100ns，共计 $10ns+100ns+100ns=210ns$ 。

1565H: P=1，访问快表 10ns，落空，访问页表 100ns 落空，进行缺页中断处理 $10^{8}$ ns，访问快表 10ns，合成物理地址后访问主存 100ns，共计 $10ns+100ns+10^{8}ns+10ns+100ns=100000220ns$ 。

25A5H: P=2，访问快表，因第一次访问已将该页号放入快表，因此花费 10ns 便可合成物理地址，访问主存 100ns，共计 $10ns+100ns=110ns$ 。

（2）当访问虚地址 1565H 时，产生缺页中断，合法驻留集为 2，必须从页表中淘汰一个页面，根据题目的置换算法，应淘汰 0 号页面，因此 1565H 的对应页框号为 101H。由此可得 1565H 的物理地址为 101565H。

## 总结

1、连续和离散  
2、页式、段式和段页式  
3、虚拟存储工作原理

# 第四章 文件管理

题型---选择题

文件 逻辑结构/物理结构 FCB

目录 树形

题型---应用题

文件的实现机制

## 考点聚焦 1、文件和目录概念

## 1、文件概念

逻辑结构和物理结构

顺序，索引和索引顺序

文件控制块 FCB (File Control Block)

通常应含有三类信息：

基本信息

存取控制信息

使用信息。

## 2、目录概念

简单的文件目录 单级文件目录/两级文件目录

树形结构目录

目录查询机制 索引结点的引入

3、文件共享

符号链接、硬链接（索引结点）

4、文件保护

访问控制表（列）/访问权限表（行）

1、下面说法正确的是（）。

A. 文件系统负责文件存储空间的管理但不能实现文件名到物理地址的转换  
B. 在多级目录结构中对文件的访问是通过路径名和用户目录名进行的  
C. 文件可以被划分成大小相等的若干物理块且物理块大小也可任意指定  
D. 逻辑记录是对文件进行存取操作的基本单位

2、按文件的物理组织结构可将文件分成（）等。
A. 数据文件，命令文件，文本文件
B. 命令文件，库文件，索引文件
C. 连续文件，链式文件，索引文件
D. 输入文件，输出文件，随机文件

3、逻辑文件是（）的文件组织形式。
A. 在外部设备上    B. 从用户观点看
C. 虚拟存储    D. 目录

4、如果允许不同用户的文件可以具有相同的文件名，通常采用（）来保证按名存取的安全。
A. 重名翻译机构
B. 建立索引表
C. 建立指针
D. 多级目录结构

5、操作系统中对目录管理的主要要求，不包括（）。  
A. 对文件实现按名存取 B. 节省文件存储空间  
C. 提高对目录的检索速度 D. 允许文件重名

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>D</td><td>C</td><td>B</td><td>D</td><td>B</td></tr></table>

## 考点聚焦2、文件的物理结构

磁盘块/物理块的管理方式

1、连续分配方式

2、链式 显式

隐式

3、索引

4、空闲磁盘的管理方式

![](images/p13_edefffe6ac59d1a2b6df8ceced301d53eb4d4028378161ac34750baa216c99bc.jpg)

![](images/p13_cad5101d43a8d4e7c0d514ef0589bd3a68ebe8a58ea43eef42ecd8eabe271ca8.jpg)

<table><tr><td>file</td><td>start</td><td>length</td></tr><tr><td>count</td><td>0</td><td>2</td></tr><tr><td>tr</td><td>14</td><td>3</td></tr><tr><td>mail</td><td>19</td><td>3</td></tr><tr><td>list</td><td>28</td><td>3</td></tr><tr><td>f</td><td>6</td><td>2</td></tr></table>

![](images/p13_229093776fd5c2e7269cdb2090ef7bd06c27681b1c605ccc66ba334dc4a84382.jpg)

![](images/p13_2aabf37394ee771c4583fce4140d49e9707838ad2f58f7e306fa64ae64e825dd.jpg)

1、位示图法可用于（）。  
A. 文件目录的查找  
B. 分页式存储管理中主存空闲块的分配和回收  
C. 磁盘空闲盘块的分配和回收  
D. 页式虚拟存储管理中的页面置换

2、UNIX 系统磁盘存储空间的管理采用（）的管理方法。
A. 位示图
B. 记录的成组操作
C. 空闲块表
D. 空闲块成组链接

3、下列文件物理结构中，适合随机访问且易于文件扩展的是（）。  
A. 连续结构 B. 索引结构  
C. 链式结构且磁盘块定长 D. 链式结构且磁盘块变长

4、设文件索引节点中有7个地址项，其中4个地址项是直接地址索引，2个地址项是一级间接地址索引，1个地址项是二级间接地址索引，每个地址项大小为4B。若磁盘索引块和磁盘数据块大小均为256B，则可表示的单个文件最大长度是（）。A. 33KB B. 519KB C. 1057KB D. 16513KB

5、现有一个容量为 10 GB 的磁盘分区，磁盘空间以簇（Cluster）为单位进行分配，簇的大小为 4 KB，若采用位图法管理该分区的空闲空间，即用一位（bit）标识一个簇是否被分配，则存放该位图所需簇的个数为（）。A. 80 B. 320 C. 80K D. 320K

6、若某文件系统索引结点（inode）中有直接地址项和间接地址项，则下列选项中与单个文件长度无关的因素是（）。A. 索引结点的总数 B. 间接地址索引的级数C. 地址项的个数 D. 文件块大小

7、下列选项中，支持文件长度可变、随机访问的磁盘存储空间分配方式是（）。  
A. 索引分配 B. 链接分配  
C. 连续分配 D. 动态分区分配

8、下列优化方法中，可以提高文件访问速度的是（）。  
I.提前读 II.为文件分配连续的簇。  
III.延迟写 IV.采用磁盘高速缓存  
A.仅I、II B.仅II、III  
C.仅I、III、IV D.I、II、III、IV

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>B、C</td><td>D</td><td>B</td><td>C</td><td>A</td><td>A</td><td>A</td><td>D</td></tr></table>

9、某文件系统空间的最大容量为 4TB（1TB=2^40），以磁盘块为基本分配单位。磁盘块大小为 1KB。文件控制块（FCB）包含一个 512B 的索引表区。请回答下列问题。

（1）假设索引表区仅采用直接索引结构，索引表区存放文件占用的磁盘块号，索引表项中块号最少占多少字节？可支持的单个文件最大长度是多少字节？

(2) 假设索引表区采用如下结构:

第 0\~7 字节采用<起始块号，块数>格式表示文件创建时预分配的连续存储空间，其中起始块号占 6B，块数占 2B；

剩余 504 字节采用直接索引结构，一个索引项占 6B，则可支持的单个文件最大长度是多少字节？为了使单个文件的长度达到最大，请指出起始块号和块数分别所占字节数的合理值并说明理由。

参考答案:

（1）文件系统中所能容纳的磁盘块总数为 $4TB/1KB=2^{32}$ 。要完全表示所有磁盘块，索引项中的块号最少要占 32/8=4B。而索引表区仅采用直接索引结构，故 512B 的索引表区能容纳 512B/4B=128 个索引项。每个索引项对应一个磁盘块，所以该系统可支持的单个文件最大长度是 $128\times1KB=128KB$ 。

（2）块号占6B、块数占2B时，共可以表示 $2^{16}$ 个磁盘块，即 $2^{26}=64MB$ ；直接索引区共504B/6B=84个索引项。所以该系统可支持的单个文件最大长度是 $2^{26B}+84KB=65620KB$ 。

合理的起始块号和块数所占字节数分别为 4, 4（或 1, 7 或 2, 6 或 3, 5）。

理由：块数占4B或以上，就可表示4TB大小的文件长度，达到文件系统的空间上限。

## 总结

1、文件目录概念多

2、物理结构技巧多

3、文件系统实用强

## 第五章 输入输出管理

题型---选择题

控制方式

软件层次结构

缓冲管理

设备管理

假脱机

考点聚焦1、I/O控制方式

① 采用轮询的可编程 I/O 方式；

② 采用中断的可编程 I/O 方式；

③ 直接存储器访问方式；

④ I/0 通道方式。

1、系统将数据从磁盘读到内存的过程包括以下操作：

①DMA 控制器发出中断请求

②初始化 DMA 控制器并启动磁盘

③从磁盘传输一块数据到内存缓冲区

④执行“DMA 结束”中断服务程序

正确的执行顺序是

A. ③→①→②→④ B. ②→③→①→④

C. ②→①→③→④

D. ①→②→④→③

参考答案：B

考点聚焦 2、I/O 软件层次结构产生I/O请求、格式化I/O、Spooling映射、保护、分块、缓冲、分配设置设备寄存器；检查状态

<table><tr><td>用户层软件</td></tr><tr><td>设备独立性软件</td></tr><tr><td>设备驱动程序</td></tr><tr><td>中断处理程序</td></tr><tr><td>硬件</td></tr></table>

执行I/O操作

（1）用户层 I/0。实现与用户交互的接口，用户可直接调用在用户层提供的、与 I/0 操作相关的库函数，对设备进行操作。

（2）设备无关的 I/O（设备独立性软件）。该层的基本功能是向上层提供统一的系统调用接口，对下通过设备驱动程序接口调用设备驱动程序。

该层的主要任务有两个：

一是设备命名及与设备驱动程序的映射，

二是对系统中各类设备采用预先设计的、统一的逻辑名称进行命名，所有软件都以逻辑名称访问设备。

（3）设备驱动程序。从与设备无关的软件中接收 I/O 请求并执行。设备驱动程序直接与硬件相关，负责具体实现系统对设备发出的操作指令，驱动 I/O 设备工作。

（4）中断处理程序。中断处理程序用于保存被中断进程的 CPU 环境，转入相应的中断处理程序进行处理，处理完成后恢复被中断进程的现场并返回被中断进程。

中断处理层主要完成以下工作：进行进程上下文切换；对处理中断信号源进行测试，读取设备状态和修改进行状态等。

1、本地用户通过键盘登录系统时，首先获得键盘输入信息的程序是（）。  
A.命令解释程序 B.中断处理程序  
C.系统调用服务程序 D.用户登录程序

2、用户程序发出磁盘 I/O 请求后，系统的正确处理流程是（）。A. 用户程序→系统调用处理程序→中断处理程序→设备驱动程序

B. 用户程序 $\rightarrow$ 系统调用处理程序 $\rightarrow$ 设备驱动程序 $\rightarrow$ 中断处理程序  
C. 用户程序 $\rightarrow$ 设备驱动程序 $\rightarrow$ 系统调用处理程序 $\rightarrow$ 中断处理程序  
D. 用户程序 $\rightarrow$ 设备驱动程序 $\rightarrow$ 中断处理程序 $\rightarrow$ 系统调用处理程序

选择参考答案:

<table><tr><td>1</td><td>2</td></tr><tr><td>B</td><td>B</td></tr></table>

## 考点聚焦 3、磁盘存储器

![](images/p13_8a84dfc024ebe488b7700d1824f3360c2fd6361e1571cc4b4e021d8eb5656410.jpg)

1. 磁盘访问时间

1）寻道时间 Ts：启动磁臂的时间 s 与磁头移动 n 条磁道所花费的时间之和

2）旋转延迟时间 Tr：磁盘旋转一周时间的一半

3）传输时间 Tt：数据从磁盘读出或向磁盘写入数据的时间。

2. 磁头调度算法

1）先来先服务（FCFS）

2）最短寻道时间优先（SSTF）

3）扫描（SCAN）算法

4）循环扫描（CSCAN）算法

1、会出现饥饿现象的磁盘调度算法是（）。A. FCFS B. SSTF C. SCAN D. CSCAN

2、假设磁头当前位于第105道，正在向磁道序号增加的方向移动。现有一个磁道访问请求序列为35，45，12，68，110，180，170，195，采用SCAN调度（电梯调度）算法得到的磁道访问序列是（）。A. 110, 170, 180, 195, 68, 45, 35, 12B. 110, 68, 45, 35, 12, 170, 180, 195C. 110, 170, 180, 195, 12, 35, 45, 68D. 12, 35, 45, 68, 110, 170, 180, 195

选择参考答案:

<table><tr><td>1</td><td>2</td></tr><tr><td>B</td><td>A</td></tr></table>

## 总结

1、基本概念是根本

2、原理理解是关键

# 计算机网络习题带刷

## 强化目标

1、聚焦常考点，必考点

2、习题带刷，强化知识

3、知其然，知其所以然

## 考试目标

1. 掌握计算机网络的基本概念、基本原理和基本方法。

2. 掌握典型计算机网络的结构、协议、应用以及典型网络设备的工作原理。

3. 能够运用计算机网络的基本概念、基本原理和基本方法进行网络系统的分析、设计和应用。

## 命题规律

应试教育重视历届真题

选择题

体系结构，物理层，应用层 各 1 个

传输层 1\~2 个

链路层 随机

网络层 随机

注意“黑马”

应用题

网络拓扑为主体

计算，协议分析为辅助

## 第一章 体系结构

## 题型---选择题为主

\- 概念为主

\- 协议的层次关系

\- 具体协议的功能

## 考点聚焦1体系结构和参考模型

层次: 网络体系结构中不同的系统分成相同的层次, 不同系统的最底层之间存在着“物理”通信, 而对等层之间存在“虚拟”通信。

协议：为网络数据交换而制定的规则、约定与标准，三要素，语义、语法和时序

接口：是同一结点内相邻层之间交换信息的连接点，

服务：低层向高层通过接口提供服务，只要接口条件不变，底层功能不变

![](images/p13_68fe304d78f16781c1948d7678aa92e75276d05d21749201fefd9c35106158fe.jpg)

1、在ISO/OSI参考模型中，实现两个相邻结点间流量控制功能的是（）。A.物理层 B.数据链路层 C.网络层 D.传输层

2、假设 OSI 参考模型的应用层欲发送 400B 的数据（无拆分），除物理层和应用层之外，其他各层在封装 PDU 时均引入 20B 的额外开销，则应用层数据传输效率约为（）。A. 80% B. 83% C. 87% D. 91%

3、TCP/IP参考模型的网络层提供的是（）。  
A.无连接不可靠的数据报服务  
B.无连接可靠的数据报服务  
C.有连接不可靠的虚电路服务  
D.有连接可靠的虚电路服务

4、在 TCP/IP 体系结构中，直接为 ICMP 提供服务的协议是（）。  
A. PPP B. IP C. UDP D. TCP

5、协议是指在（）之间进行通信的规则或约定（）。  
A同一节点的上下层 B不同节点  
C相邻实体 D不同节点对等实体

6、下述协议中，（）不属于数据链路层的协议标准。
A ICMP B HDLC C PPP D SLIP

7、下列 TCP/IP 应用层协议中，可以使用传输层无连接服务的是（）。  
A. FTP B. DNS C. SMTP D. HTTP

8、OSI 参考模型的第 5 层（自下而上）完成的主要功能是（）。  
A. 差错控制 B. 路由选择  
C. 会话管理 D. 数据表示转换

9、在 TCP/IP 参考模型中，由传输层相邻的下一层实现的主要功能是（）。  
A. 对话管理 B. 路由选择  
C. 端到端报文段传输 D. 结点到结点流量控制

10、将用户数据分成一个个数据块传输的优点不包括（）。  
A. 减少延迟时间  
B. 提高错误控制效率  
C. 使多个应用更公平地使用共享通信介质  
D. 有效数据在协议数据单元（PDU）中所占比例更大

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>B</td><td>A</td><td>A</td><td>B</td><td>D</td></tr><tr><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td></tr><tr><td>A</td><td>B</td><td>C</td><td>B</td><td>D</td></tr></table>

考点聚焦2网络协议分析—理论联系实际数据链路层

![](images/p13_d5183c528deb8ad6977355d0af25f4ff3158913e914f3082e2ecca15424d7f09.jpg)  
802.3 标准与 DIX Ethernet V2 标准的主要差别:

在 802.3 的 MAC 帧中的长度字段，在 DIX Ethernet V2 中为类型字段，0x0800，代表 IP 协议。

## IP 报文

![](images/p13_cc8c760c8827bbec89e2e8cb5bd4bf4a3b7b4b6282b813f88f10a63e9069770d.jpg)

ICMP 报文

![](images/p13_380601faa0beb31319c3adb97bc0fda4d5b3d9e23fde2f1271eca47b9905a27e.jpg)

ARP 报文

<table><tr><td colspan="2">硬件类型</td><td>协议类型</td></tr><tr><td>硬件地址长度</td><td>协议长度</td><td>操作类型</td></tr><tr><td colspan="3">发送方的硬件地址(0-3字节)</td></tr><tr><td colspan="2">源物理地址(4-5字节)</td><td>源IP地址(0-1字节)</td></tr><tr><td colspan="2">源IP地址(2-3字节)</td><td>目标硬件地址(0-1字节)</td></tr><tr><td colspan="3">目标硬件地址(2-5字节)</td></tr><tr><td colspan="3">目标IP地址(0-3字节)</td></tr></table>

DHCP 协议

<table><tr><td>op (1)</td><td>htype (1)</td><td>hlen (1)</td><td>hops (1)</td></tr><tr><td colspan="4">xid (4)</td></tr><tr><td colspan="2">secs (2)</td><td colspan="2">flags (2)</td></tr><tr><td colspan="4">ciaddr (4)</td></tr><tr><td colspan="4">yiaddr (4)</td></tr><tr><td colspan="4">siaddr (4)</td></tr><tr><td colspan="4">giaddr (4)</td></tr><tr><td colspan="4">chaddr (16)</td></tr><tr><td colspan="4">sname (64)</td></tr><tr><td colspan="4">file (128)</td></tr><tr><td colspan="4">options (variable)</td></tr></table>

## TCP 协议

<table><tr><td colspan="3">源端口(16位)</td><td colspan="2">目的端口(16位)</td></tr><tr><td colspan="5">序列号(32位)</td></tr><tr><td colspan="5">确认号(32位)</td></tr><tr><td>报头长度(4位)</td><td>保留(6位)</td><td>码位(6位)</td><td colspan="2">窗口尺寸(16位)</td></tr><tr><td colspan="3">校验和(16位)</td><td colspan="2">紧急指针(16位)</td></tr><tr><td colspan="4">任选项(长度不定)</td><td>填充</td></tr><tr><td colspan="5">数据</td></tr></table>

UDP 协议

![](images/p13_8993bed440aead3619607e28d2225504f3ff2b571ddd26148cdf3b70297951c4.jpg)

## DNS 协议

Ethernet II, Src: 50:78:1c:19:0f:76 (50:78:1c:19:0f:76), Dst: 50:78:1c:19:04:4a (50:78:1c:19:04:4a)
Internet Protocol, Src: 192.168.5.20 (192.168.5.20), Dst: 192.168.5.254 (192.168.5.254)
User Datagram Protocol, Src Port: 1029 (1029), Dst Port: domain (53)
Domain Name System (query)
Transaction ID: 0xb6dc
Flags: 0x0100 (Standard query)
Questions: 1
Answer RRs: 0
Authority RRs: 0
Additional RRs: 0
Queries
www.pku.edu.cn: type A, class IN

## FTP 协议

Ethernet II, Src: 50:78:1c:19:04:4a (50:78:1c:19:04:4a), Dst: 50:78:1c:19:0f:76 (50:78:1c:19:0f:76)
Internet Protocol, Src: 192.168.5.95 (192.168.5.95), Dst: 192.168.5.90 (192.168.5.90)
Transmission Control Protocol, Src Port: 1050 (1050), Dst Port: ftp (21), Seq: 1, Ack: 50, Len: 16
File Transfer Protocol (FTP)
USER anonymous\r\n
Request command: USER
Request arg: anonymous

## POP协议

Ethernet II, Src: 50:78:1c:19:04:4a (50:78:1c:19:04:4a), Dst: 50:78:1c:19:0f:76 (50:78:1c:19:0f:76)
Internet Protocol, Src: 192.168.5.95 (192.168.5.95), Dst: 192.168.5.90 (192.168.5.90)
Transmission Control Protocol, Src Port: 1034 (1034), Dst Port: pop3 (110), Seq: 1, Ack: 57, Len: 13
Post office Protocol
USER kaoyan\r\n

Request command: USER

Request parameter: kaoyan

## SMTP协议

Ethernet II, Src: 50:78:1c:19:04:4a (50:78:1c:19:04:4a), Dst: 50:78:1c:19:0f:76 (50:78:1c:19:0f:76)
Internet Protocol, Src: 192.168.5.95 (192.168.5.95), Dst: 192.168.5.90 (192.168.5.90)
Transmission Control Protocol, Src Port: 1038 (1038), Dst Port: smtp (25), Seq: 82, Ack: 254, Len: 3:
Simple Mail Transfer Protocol
Command: RCPT TO: <longfeibai@gmail.com>\r\n
Command: RCPT
Request parameter: TO: <longfeibai@gmail.com>

HTTP 协议

\- Ethernet II, Src: 50:78:1c:19:04:4a (50:78:1c:19:04:4a), Dst: Hangzhou\_20:6e:4a (00:0f:e2:20:6e:4a)
- Internet Protocol, Src: 192.168.5.254 (192.168.5.254), Dst: 119.75.217.56 (119.75.217.56)
- Transmission Control Protocol, Src Port: 1131 (1131), Dst Port: http (80), Seq: 1, Ack: 1, Len: 436
- Hypertext Transfer Protocol
- GET / HTTP/1.1\r\n
    Accept: image/gif, image/x-xbitmap, image/jpeg, image/pjpeg, application/x-shockwave-flash, appli
    Accept-Language: zh-cn\r\n
    Accept-Encoding: gzip, deflate\r\n
    User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; windows NT 5.1; SV1; .NET CLR 1.1.4322)\r\n
    Host: www.baidu.com\r\n
    Connection: Keep-Alive\r\n
    Cookie: BAIDUID=AB6602DEA46062E350E0236F3FE32AD8:FG=1\r\n
    \r\n

## 分析一次 Ping 过程中的 ARP 分组

ping 同一局域网内 IP 为 192.168.1.102 的主机

## 步骤：

1、查看并清空本地 ARP 高速缓存

2、执行 Ping 192.168.1.102，并捕获分组

3、分析ARP分组

![](images/p13_f8a75d73105cfcdbd54994c49cd9357d90cb824e2aa9b55471692b7751e4db9c.jpg)

![](images/p13_ef91ad047039c9685777f14bbe858d0b0d194b302d3ba1702c6c37cf7039d9ec.jpg)

## 分析 ARP 请求报文

![](images/p13_92e6ccc5e94a82e3b96d709d52347fd17db155a5f4db0c09dfe581e2fbd50e51.jpg)

由于 192.168.1.102 为局域网内 IP 并且本地主机 ARP 高速缓存无对应 IP-MAC 表项，故广播.

对应于前面 ARP 请求分组格式，可以看到报文一为 ARP 请求报文，

以太网目的地址为广播地址（ff:ff:ff:ff:ff:ff），

帧类型为 ARP（0x0806），

操作字段 op 为 ARP 请求（0x0001）

对照分组格式可以观察其他部分

## 分析 ARP 响应报文

![](images/p13_cdcad1dc7fe1a9c52492c3db535ba1979279c04273f9ef9375262c4c36f045fb.jpg)

192.168.1.102 主机接收到该 ARP 请求后，就发送一个 ARP 的 REPLY 命令，其中包含自己的 MAC 地址

对应于前面ARP请求分组格式，可以看到报文一为ARP应答报文，

以太网目的地址为192.168.1.188

发送端 IP 为 192.168.1.102，MAC 为 00:00:b4:9e:41:5c

帧类型为 ARP 请求或应答（0x0806），

操作字段 op 为 ARP 应答（0x0002）

对照分组格式可以观察其他部分

利用 wireshark 分析

DHCP 协议的工作原理

分析客户端获得 IP 地址的协议过程，

理解 DHCP 工作原理，

## 强化协议分析的细节

<table><tr><td>1 0.000000</td><td>0.0.0.0</td><td>255.255.255.255</td><td>DHCP</td><td>342 DHCP Discover - Transaction ID 0x910c3426</td></tr><tr><td>2 0.000191</td><td>192.168.5.254</td><td>255.255.255.255</td><td>DHCP</td><td>590 DHCP offer - Transaction ID 0x910c3426</td></tr><tr><td>3 2.996665</td><td>0.0.0.0</td><td>255.255.255.255</td><td>DHCP</td><td>342 DHCP discover - Transaction ID 0x910c3426</td></tr><tr><td>4 2.996860</td><td>192.168.5.254</td><td>255.255.255.255</td><td>DHCP</td><td>590 DHCP offer - Transaction ID 0x910c3426</td></tr><tr><td>5 7.782775</td><td>HuaweiTe_62:9c:dd</td><td>Broadcast</td><td>0x9001</td><td>60 Ethernet II</td></tr><tr><td>6 9.996828</td><td>0.0.0.0</td><td>255.255.255.255</td><td>DHCP</td><td>342 DHCP Discover - Transaction ID 0x910c3426</td></tr><tr><td>7 9.997021</td><td>192.168.5.254</td><td>255.255.255.255</td><td>DHCP</td><td>590 DHCP offer - Transaction ID 0x910c3426</td></tr><tr><td>8 9.997618</td><td>0.0.0.0</td><td>255.255.255.255</td><td>DHCP</td><td>342 DHCP Request - Transaction ID 0x910c3426</td></tr><tr><td>9 9.997713</td><td>192.168.5.254</td><td>255.255.255.255</td><td>DHCP</td><td>590 DHCP ACK - Transaction ID 0x910c3426</td></tr><tr><td>35 39.171759</td><td>192.168.5.4</td><td>192.168.5.254</td><td>DHCP</td><td>342 DHCP Request - Transaction ID 0xa51213d6</td></tr><tr><td>36 39.171950</td><td>192.168.5.254</td><td>255.255.255.255</td><td>DHCP</td><td>590 DHCP ACK - Transaction ID 0xa51213d6</td></tr><tr><td>37 67.788825</td><td>HuaweiTe_62:9c:dd</td><td>Broadcast</td><td>0x9001</td><td>60 Ethernet II</td></tr><tr><td>38 69.171903</td><td>192.168.5.4</td><td>192.168.5.254</td><td>DHCP</td><td>342 DHCP Request - Transaction ID 0xcb83fd63</td></tr><tr><td>39 69.172122</td><td>192.168.5.254</td><td>255.255.255.255</td><td>DHCP</td><td>590 DHCP ACK - Transaction ID 0xcb83fd63</td></tr><tr><td>40 71.309747</td><td>HuaweiTe_09:bc:f9</td><td>Spanning-tree-(for-0x88a7</td><td>136 Ethernet II</td><td></td></tr><tr><td>41 97.791574</td><td>HuaweiTe_62:9c:dd</td><td>Broadcast</td><td>0x9001</td><td>60 Ethernet II</td></tr><tr><td>42 99.174983</td><td>192.168.5.4</td><td>192.168.5.254</td><td>DHCP</td><td>342 DHCP Request - Transaction ID 0xe60b3cb</td></tr><tr><td>43 99.175175</td><td>192.168.5.254</td><td>255.255.255.255</td><td>DHCP</td><td>590 DHCP ACK - Transaction ID 0xe60b3cb</td></tr></table>

1 号、DHCP Discover 报文

source 端口为 68 dst 端口为 67

2 号、DHCP offer 报文

3467号 重复报文

8 号 客户端 DHCP Request 报文

9号 服务器 DHCP ACK 报文

User Datagram Protocol, Src Port: bootpc (68), Dst Port: bob
Bootstrap Protocol
Message type: Boot Request (1)
Hardware type: Ethernet
Hardware address length: 6
Hops: 0
Transaction ID: 0x910c3426
Seconds elapsed: 0
Bootp flags: 0x0000 (Unicast)
Client IP address: 0.0.0.0 (0.0.0.0)
Your (client) IP address: 0.0.0.0 (0.0.0.0)
Next server IP address: 0.0.0.0 (0.0.0.0)
Relay agent IP address: 0.0.0.0 (0.0.0.0)
Client MAC address: 50:78:1c:19:0f:76 (50:78:1c:19:0f:76)
Server host name not given
Boot file name not given
Magic cookie: (OK)
Option 53: DHCP Message Type = DHCP Discover
Option 116: DHCP Auto-Configuration (1 bytes)
Option 61: Client identifier
Option 50: Requested IP Address = 192.168.5.3
Option 12: Host Name = "3d"
Option 60: Vendor class identifier = "MSFT 5.0"
Option 55: Parameter Request List

0000 ff ff ff ff ff 50 78 1c 19 0f 76 08 00 45 00 ......Px ...V...E.
0010 01 48 00 6f 00 00 80 11 39 37 00 00 00 00 ff ff .H. D.... 97.....
0020 ff ff 00 44 00 43 01 34 ef ab 01 01 06 00 91 0c ..D.C.4 ....

Frame 4 (590 bytes on wire, 590 bytes captured)
Ethernet II, Src: 50:78:1c:19:04:4a (50:78:1c:19:04:4a), Dst: Broadcast (ff:ff:ff:ff:ff:ff)
Internet Protocol, Src: 192.168.5.254 (192.168.5.254), Dst: 255.255.255.255 (255.255.255.255)
User Datagram Protocol, Src Port: bootps (67), Dst Port: bootpc (68)
Bootstrap Protocol
Message type: Boot Reply (2)
Hardware type: Ethernet
Hardware address length: 6
Hops: 0
Transaction ID: 0x910c3426
Seconds elapsed: 768
Bootp flags: 0x0000 (unicast)
Client IP address: 0.0.0.0 (0.0.0.0)
Your (client) IP address: 192.168.5.4 (192.168.5.4)
Next server IP address: 192.168.5.254 (192.168.5.254)
Relay agent IP address: 0.0.0.0 (0.0.0.0)
Client MAC address: 50:78:1c:19:0f:76 (50:78:1c:19:0f:76)
Server host name not given
Boot file name not given
Magic cookie: (OK)
Option 53: DHCP Message Type = DHCP Offer
Option 54: Server Identifier = 192.168.5.254
Option 51: IP Address Lease Time = 1 minute
Option 1: Subnet Mask = 255.255.255.0
Option 3: Router = 192.168.5.1
Option 6: Domain Name Server = 202.112.128.50
End option
Padding

```txt
Frame 8 (342 bytes on wire, 342 bytes captured)
Ethernet II, Src: 50:78:1c:19:0f:76 (50:78:1c:19:0f:76), Dst: Broadcast (ff:ff:ff:ff:ff:ff)
Internet Protocol, Src: 0.0.0.0 (0.0.0.0), Dst: 255.255.255.255 (255.255.255.255)
User Datagram Protocol, Src Port: bootpc (68), Dst Port: bootps (67)
Bootstrap Protocol
Message type: Boot Request (1)
Hardware type: Ethernet
Hardware address length: 6
Hops: 0
Transaction ID: 0x910c3426
Seconds elapsed: 2560
Bootp flags: 0x0000 (Unicast)
Client IP address: 0.0.0.0 (0.0.0.0)
Your (client) IP address: 0.0.0.0 (0.0.0.0)
Next server IP address: 0.0.0.0 (0.0.0.0)
Relay agent IP address: 0.0.0.0 (0.0.0.0)
Client MAC address: 50:78:1c:19:0f:76 (50:78:1c:19:0f:76)
Server host name not given
Boot file name not given
Magic cookie: (OK)
Option 53: DHCP Message Type = DHCP Request
Option 61: Client identifier
Option 50: Requested IP Address = 192.168.5.4
Option 54: Server Identifier = 192.168.5.254
Option 12: Host Name = "3d"
Option 81: FQDN
Option 60: Vendor class identifier = "MSFT 5.0"
Option 55: Parameter Request List
```

```txt
Frame 9 (590 bytes on wire, 590 bytes captured)
Ethernet II, Src: 50:78:1c:19:04:4a (50:78:1c:19:04:4a), Dst: Broadcast (ff:ff:ff:ff:ff)
Internet Protocol, Src: 192.168.5.254 (192.168.5.254), Dst: 255.255.255.255 (255.255.255.255)
User Datagram Protocol, Src Port: bootps (67), Dst Port: bootpc (68)
Bootstrap Protocol
Message type: Boot Reply (2)
Hardware type: Ethernet
Hardware address length: 6
Hops: 0
Transaction ID: 0x910c3426
Seconds elapsed: 2560
Bootp flags: 0x0000 (Unicast)
Client IP address: 0.0.0.0 (0.0.0.0)
Your (client) IP address: 192.168.5.4 (192.168.5.4)
Next server IP address: 192.168.5.254 (192.168.5.254)
Relay agent IP address: 0.0.0.0 (0.0.0.0)
Client MAC address: 50:78:1c:19:0f:76 (50:78:1c:19:0f:76)
Server host name not given
Boot file name not given
Magic cookie: (OK)
Option 53: DHCP Message Type = DHCP ACK
Option 54: Server Identifier = 192.168.5.254
Option 51: IP Address Lease Time = 1 minute
Option 1: Subnet Mask = 255.255.255.0
Option 3: Router = 192.168.5.1
Option 6: Domain Name Server = 202.112.128.50
End Option
Padding
```

利用 wireshark 分析 TCP 连接的建立和释放过程

加深对TCP连接的建立三次握手过程和释放过程细节的掌握，

加深对TCP协议的理解，学会利用wireshark进行协议分析的方法。

TCP 报文段的首部

<table><tr><td>0</td><td>4</td><td colspan="2">8</td><td>16</td><td>31</td></tr><tr><td colspan="4">源端口</td><td colspan="2">目的端口</td></tr><tr><td colspan="6">序号</td></tr><tr><td colspan="6">确认号</td></tr><tr><td>TCP头长度</td><td colspan="2">保留</td><td>码位</td><td colspan="2">窗口大小</td></tr><tr><td colspan="4">校验和</td><td colspan="2">紧急指针</td></tr><tr><td colspan="6">可选项(0或更多的32位字)</td></tr><tr><td colspan="6">数据开始</td></tr></table>

端口：每个端口对应一个应用程序

序号：发送的字节序号，以字节为单位

确认号：接收方期待的下一字节序号

TCP头长度：以32位字为单位

码位

<table><tr><td>URG</td><td>ACK</td><td>PSH</td><td>RST</td><td>SYN</td><td>FIN</td></tr><tr><td colspan="6">URG:紧急指针有效</td></tr><tr><td colspan="6">ACK:确认号有效</td></tr><tr><td colspan="6">PSH:接收方请求数据一到,立即送往应用程序</td></tr><tr><td colspan="6">RST:复位由于主机崩溃或其他原因而出现的错误的连接</td></tr><tr><td colspan="6">SYN:用于建立连接</td></tr><tr><td colspan="6">FIN:用于断开连接</td></tr></table>

采用三步握手法，正常情况下建立 TCP 连接

![](images/p13_e37aaeb2825c75cea88f185271d1c5559e9ae4714c4bdfb424af008dfb1e9dbe.jpg)  
(a)

<table><tr><td>Time</td><td>Source</td><td>Destination</td><td>Protocol Length</td><td>Info</td></tr><tr><td>4 0.206568</td><td>192.168.5.254</td><td>192.168.5.20</td><td>TCP</td><td>62 1129 → 1234 [SYN] Seq-0 Win=65535 Len-0 MSS=1460 SACK_PERM</td></tr><tr><td>5 0.206742</td><td>192.168.5.20</td><td>192.168.5.254</td><td>TCP</td><td>62 1234 → 1129 [SYN, ACK] Seq-0 Ack-1 Win=65535 Len-0 MSS=1460 SACK_PERM</td></tr><tr><td>6 0.206772</td><td>192.168.5.254</td><td>192.168.5.20</td><td>TCP</td><td>54 1129 → 1234 [ACK] Seq-1 Ack-1 Win=65535 Len-0</td></tr><tr><td>7 0.208332</td><td>192.168.5.254</td><td>192.168.5.20</td><td>TCP</td><td>54 1129 → 1234 [FIN, ACK] Seq-1 Ack-1 Win=65535 Len-0</td></tr><tr><td>8 0.208524</td><td>192.168.5.20</td><td>192.168.5.254</td><td>TCP</td><td>60 1234 → 1129 [ACK] Seq-1 Ack-2 Win=65535 Len-0</td></tr><tr><td>9 5.209256</td><td>192.168.5.20</td><td>192.168.5.254</td><td>TCP</td><td>60 1234 → 1129 [FIN, ACK] Seq-1 Ack-2 Win=65535 Len-0</td></tr><tr><td>0 5.209321</td><td>192.168.5.254</td><td>192.168.5.20</td><td>TCP</td><td>54 1129 → 1234 [ACK] Seq-2 Ack-2 Win=65535 Len-0</td></tr><tr><td>4 0.206568</td><td>192.168.5.254</td><td>192.168.5.20</td><td>TCP</td><td>62 1129 → 1234 [SYN] Seq=0 Win=65535 Len=0 MSS=1460 SACK_PERM</td></tr><tr><td>5 0.206742</td><td>192.168.5.20</td><td>192.168.5.254</td><td>TCP</td><td>62 1234 → 1129 [SYN, ACK] Seq=0 Ack=1 Win=65535 Len=0 MSS=1460 SACK_PERM</td></tr><tr><td>6 0.206772</td><td>192.168.5.254</td><td>192.168.5.20</td><td>TCP</td><td>54 1129 → 1234 [ACK] Seq=1 Ack=1 Win=65535 Len=0</td></tr><tr><td>7 0.208332</td><td>192.168.5.254</td><td>192.168.5.20</td><td>TCP</td><td>54 1129 → 1234 [FIN, ACK] Seq=1 Ack=1 Win=65535 Len=0</td></tr><tr><td>8 0.208524</td><td>192.168.5.20</td><td>192.168.5.254</td><td>TCP</td><td>60 1234 → 1129 [ACK] Seq=1 Ack=2 Win=65535 Len=0</td></tr><tr><td>9 5.209256</td><td>192.168.5.20</td><td>192.168.5.254</td><td>TCP</td><td>60 1234 → 1129 [FIN, ACK] Seq=1 Ack=2 Win=65535 Len=0</td></tr><tr><td>10 5.209321</td><td>192.168.5.254</td><td>192.168.5.20</td><td>TCP</td><td>54 1129 → 1234 [ACK] Seq=2 Ack=2 Win=65535 Len=0</td></tr></table>

<table><tr><td>Time</td><td>Source</td><td>Destination</td><td>Protocol Length</td><td>Info</td></tr><tr><td>0.206563</td><td>192.168.5.254</td><td>192.168.5.20</td><td>TCP</td><td>62 1129 → 1234 [SYN] Seq=0 Win=65535 Len=0 MSS=1460 SACK_PERM</td></tr><tr><td>0.206742</td><td>192.168.5.20</td><td>192.168.5.254</td><td>TCP</td><td>62 1234 → 1129 [SYN, ACK] Seq=0 Ack=1 Win=65535 Len=0 MSS=1460 SACK_PERM</td></tr><tr><td>0.206772</td><td>192.168.5.254</td><td>192.168.5.20</td><td>TCP</td><td>54 1129 → 1234 [ACK] Seq=1 Ack=1 Win=65535 Len=0</td></tr><tr><td>0.208332</td><td>192.168.5.254</td><td>192.168.5.20</td><td>TCP</td><td>54 1129 → 1234 [FIN, ACK] Seq=1 Ack=1 Win=65535 Len=0</td></tr><tr><td>0.208524</td><td>192.168.5.20</td><td>192.168.5.254</td><td>TCP</td><td>60 1234 → 1129 [ACK] Seq=1 Ack=2 Win=65535 Len=0</td></tr><tr><td>0.209256</td><td>192.168.5.20</td><td>192.168.5.254</td><td>TCP</td><td>60 1234 → 1129 [FIN, ACK] Seq=1 Ack=2 Win=65535 Len=0</td></tr><tr><td>10.5.209321</td><td>192.168.5.254</td><td>192.168.5.20</td><td>TCP</td><td>54 1129 → 1234 [ACK] Seq=2 Ack=2 Win=65535 Len=0</td></tr></table>

<table><tr><td>Time</td><td>Source</td><td>Destination</td><td>Protocol Length</td><td>Info</td></tr><tr><td>4 0.208568</td><td>192.168.5.254</td><td>192.168.5.20</td><td>TCP</td><td>62 1129 → 1234 [SYR] Seq=0 Win=65535 Len=0 MSS=1460 SACK_PERM</td></tr><tr><td>5 0.206742</td><td>192.168.5.20</td><td>192.168.5.254</td><td>TCP</td><td>62 1234 → 1129 [SYN, ACK] Seq=0 Ack=1 Win=65535 Len=0 MSS=1460 SACK_PERM</td></tr><tr><td>6 0.206772</td><td>192.168.5.254</td><td>192.168.5.20</td><td>TCP</td><td>54 1129 → 1234 [ACK] Seq=1 Ack=1 Win=65535 Len=0</td></tr><tr><td>7 0.208133</td><td>192.168.5.254</td><td>192.168.5.20</td><td>TCP</td><td>54 1129 → 1234 [FIN, ACK] Seq=1 Ack=1 Win=65535 Len=0</td></tr><tr><td>8 0.208524</td><td>192.168.5.20</td><td>192.168.5.254</td><td>TCP</td><td>60 1234 → 1129 [ACK] Seq=1 Ack=2 Win=65535 Len=0</td></tr><tr><td>9 5.209255</td><td>192.168.5.20</td><td>192.168.5.254</td><td>TCP</td><td>60 1234 → 1129 [FIN, ACK] Seq=1 Ack=2 Win=65535 Len=0</td></tr><tr><td>10 5.209321</td><td>192.168.5.254</td><td>192.168.5.20</td><td>TCP</td><td>54 1129 → 1234 [ACK] Seq=2 Ack=2 Win=65535 Len=0</td></tr></table>

```txt
Sequence Number: 1 (relative sequence number)
Sequence Number (raw): 408797855
[Next Sequence Number: 2 (relative sequence number)]
Acknowledgment Number: 2 (relative ack number)
Acknowledgment number (raw): 358949909
0101 .... - Header Length: 20 bytes (5)
Flags: 0x011 (FIN, ACK)
000....... = Reserved: Not set
....0.... = Accurate ECH: Not set
....0.... = Congestion Window Reduced: Not set
....0.... = ECH-Echo: Not set
....0.... = Urgent: Not set
....1.... = Acknowledgment: Set
....0.... = Push: Not set
....0.... = Reset: Not set
....0.... = Syn: Not set
.......1 = Fin. Set
```

```txt
Sequence Number: 2 (relative sequence number)
Sequence Number (raw): 358949909
[Next Sequence Number: 2 (relative sequence number)]
Acknowledgment Number: 2 (relative ack number)
Acknowledgment number (raw): 408797856
0101 .... = Header Length: 20 bytes (5)
~ Flags: 0x010 (ACK)
000.... = Reserved; Not set.
...0.... = Accurate ECH: Not set
...0.... = Congestion Window Reduced: Not set
...0.... = ECH-Echo: Not set
...0.... = Urgent: Not set
...1.... = Acknowledgment: Set
...0.... = Push: Not set
...0.... = Reset: Not set
...0.... = Sym: Not set
...0.... = Fin: Not set
```

用 wireshark 分析 HTTP 协议

利用 wireshark 捕获一次网页打开的过程, 通过观察整个网页获得全过程, 加强对 HTTP 协议的理解, 通过观察捕获分组分析和理解 HTTP 协议细节和格式。

Browser/Server 模式

建立连接；提出请求；应答及传送；断开连接

一次性连接（HTTP1.0）和持续连接（HTTP1.1）

简单 请求方法简单，命令少

灵活 允许传输任意类型的数据对象

具有元信息 类似 MIME 的头部信息

一连接到 http://www.cs.sjtu.edu.cn/gk/gaikuang.htm

1、浏览器分析URL

2、浏览器向 DNS 请求解析 www.cs.sjtu.edu.cn 地址

3、DNS 解析出服务器 IP 地址是 202.120.1.155

4、浏览器与服务器通过握手建立 TCP 连接

5、浏览器发出取文件命令：GET/gk/gaikuang.html HTTP1.1

6、www.cs.sjtu.edu.cn 服务器响应：HTTP/1.1 200 OK

7、TCP 连接释放（对称释放）

8、浏览器显示文件 gaikuang.html 的所有文本和图像

![](images/p13_5356d236864d6ab8105373fc06909418e4740a16b494f79f1bd0059ba009a3af.jpg)  
报文 3，4，5 通过握手建立 TCP 连接

---

<!-- 分块 14: p755-796 -->

```txt
L 3 0.007401 192.168.1.188 www.cs.sjtu.edu.cn TCP 1501 > http [SYN], seq=0, Len=0 MSS=1400
4 0.017102 www.cs.sjtu.edu.cn 192.168.1.188 TCP http > 1501 [SYN, ACK] Seq=0 Ack=1 Win=1
5 0.017219 192.168.1.188 www.cs.sjtu.edu.cn TCP 1501 > http [ACK] Seq=1 Ack=1 Win=8192
Frame 3 (78 bytes on wire, 78 bytes captured)
Ethernet II, Src: Dell_17:34:e2 (00:15:c5:17:34:e2), Dst: D-Link_2d:00:cb (00:0f:3d:2d:00:cb)
Destination: D-Link_2d:00:cb (00:0f:3d:2d:00:cb)
Source: Dell_17:34:e2 (00:15:c5:17:34:e2)
Type: IP (0x0800)
Internet Protocol, Src: 192.168.1.188 (192.168.1.188), Dst: www.cs.sjtu.edu.cn (202:120.1.155)
Transmission Control Protocol, Src Port: 1501 (1501), Dst Port: http (80), Seq: 0, Len: 0
Source port: 1501 (1501)
Destination port: http (80)
Sequence number: 0 (relative sequence number)
Header length: 44 bytes
Flags: 0x0002 (SYN)
0... ... = Congestion window Reduced (CWR): Not set
.0... ... = ECN-Echo: Not set
..0... ... = Urgent: Not set
..0... ... = Acknowledgment: Not set
.... 0... = Push: Not set
.... .0... = Reset: Not set
.... .1... = Syn: Set
.... ... 0 = Fin: Not set
```

```csv
6 0.01/659 192.168.1.188 www.cs.sjtu.edu.cn HTTP GET /ok/gaikuang.htm http2/1
7 0,023410 www.cs.sjtu.edu.cn 192.168.1.188 HTTP HTTP/1.1 200 OK (text/html)
8 0,043B47 192.168.1.188 www.cs.sjtu.edu.cn HTTP GET /templates/top.dwt HTTP/1.1

Frame 6 (487 bytes on wire, 487 bytes captured)
Ethernet II, Src: Dell_17:34:e2 (00:15:c5:17:34:e2), Dst: D-Link_2d:00:cb (00:0f:3d:2d:00:cb)
Destination: D-Link_2d:00:cb (00:0f:3d:2d:00:cb)
Source: Dell_17:34:e2 (00:15:c5:17:34:e2)
Type: IP (0x0800)
Internet Protocol, Src: 192.168.1.188 (192.168.1.188), Dst: www.cs.sjtu.edu.cn (202.120.1.155)
Transmission Control Protocol, Src Port: 1501 (1501), Dst Port: http (80), Seq: 1, Ack: 1, Len: 421
Hypertext Transfer Protocol
GET /gk/gaikuang.htm HTTP/1.1\r\n
Request Method: GET HTTP协议细节
Request URI: /gk/gaikuang.htm
Request Version: HTTP/1.1
Host: www.cs.sjtu.edu.cn\r\n
User-Agent: Mozilla/5.0 (windows; U; windows NT 5.2; zh-CN; rv:1.8.1.3) Gecko/20070309 Firefox/2.0
Accept: text/xml,application/xml,application/xhtml+xml,text/html;q=0.9,text/plain;q=0.8,image/png,
Accept-Language: zh-cn,zh;q=0.5\r\n
Accept-Encoding: gzip, deflate\r\n
Accept-Charset: gb2312,utf-8;q=0.7,*;q=0.7\r\n
Keep-Alive: 300\r\n
Connection: keep-alive\r\n
\r\n
```

## 选取报文6，Follow Tcp Stream分析包含内容

```html
GET /gk/gaikuang.htm HTTP/1.1
Host: www.cs.sjtu.edu.cn
User-Agent: Mozilla/5.0 (windows; U; windows NT 5.2; zh-CN; rv:1.8.1.3) Gecko/20070309 Firefox/2.0.0.3
Accept: text/xml,application/xml,application/xhtml+xml,text/html;q=0.9,text/plain;q=0.8,image/png,*/*;q=0.5
Accept-Language: zh-cn,zh;q=0.5
Accept-Encoding: gzip,deflate
Accept-Charset: gb2312,utf-8;q=0.7,*;q=0.7
keep-Alive: 300
Connection: keep-alive

HTTP/1.1 200 OK
Server: Microsoft-IIS/5.0
Date: Wed, 25 Apr 2007 02:33:19 GMT
Content-Type: text/html
Accept-Ranges: bytes
Last-Modified: Tue, 04 Sep 2001 03:22:00 GMT
ETag: "07c51c2f034c11:dc7"
Content-Length: 587

<html>
<head>
<title>Untitled Document</title>
<meta http-equiv='Content-Type' content="text/html; charset=gb2312">
</head>
<frameset rows="116,213*" cols="*frameborder="No" border="0" framespacing="0">
<frame name="topFrame" scrolling="No" noresize_src="./Templates/top.dwt">
<frameset cols="149,514*" frameborder="No" border="0" framespacing="0" rows="*">
<frame name="leftFrame" noresize scrolling="No" src="left.htm">
<frame name="mainFrame" src="main.htm">
</frameset>
</frameset>
<noframes><body bgcolor="#FFFFFF">

</body></noframes>
</html>
GET /Templates/top.dwt HTTP/1.1
Host: www.cs.sjtu.edu.cn
User-Agent: Mozilla/5.0 (windows; U; windows NT 5.2; zh-CN; rv:1.8.1.3) Gecko/20070309 Firefox/2.0.0.3
Accept: text/xml,application/xml,application/xhtml+xml,text/html;q=0.9,text/plain;q=0.8,image/png,*/*;q= 0.5
Accept-Language: zh-cn, zh;q=0.5
```

7 0.023410 www.cs.sjtu.edu.cn 192.168.1.188 HTTP HTTP/1.1 200 OK (text/html)
8 0.043847 192.168.1.188 www.cs.sjtu.edu.cn HTTP GET /Templates/top.dwt HTTP/1.1
Frame 7 (878 bytes on wire, 878 bytes captured)
Ethernet II, Src: D-Link\_2d:00:cb (00:0f:3d:2d:00:cb), Dst: Dell\_17:34:e2 (00:15:c5:17:34:e2)
Destination: Dell\_17:34:e2 (00:15:c5:17:34:e2)
Source: D-Link\_2d:00:cb (00:0f:3d:2d:00:cb)
Type: IP (0x0800)
Internet Protocol, Src: www.cs.sjtu.edu.cn (202.120.1.155), Dst: 192.168.1.188 (192.168.1.188)
Transmission Control Protocol, Src Port: http (80), Dst Port: 1501 (1501), Seq: 1, Ack: 422, Len: 812
Hypertext Transfer Protocol
HTTP/1.1 200 OK\r\n
Request Version: HTTP/1.1
Response Code: 200
Server: Microsoft-IIS/5.0\r\n
Date: Wed, 25 Apr 2007 02:33:19 GMT\r\n
Content-Type: text/html\r\n
Accept-Ranges: bytes\r\n
Last-Modified: Tue, 04 Sep 2001 03:22:00 GMT\r\n
ETag: "07c51c2f034c11:dc7"\r\n
Content-Length: 587\r\n
\r\n
Line-based text data: text/html

HTTP/1.1 200 OK
Server: Microsoft-IIS/5.0
Date: Wed, 25 Apr 2007 02:33:19 GMT
Content-Type: text/html
Accept-Ranges: bytes
Last-Modified: Tue, 04 Sep 2001 03:22:00 GMT
ETag: "07c51c2f034c11:dc7"
Content-Length: 587

<title>untitled Document</title>
<meta http-equiv="Content-Type" content="text/html; charset=gb2312">
</head>

<frameset rows="116,213\*" cols="\*" frameborder="NO" border="0" framespacing="0">
    <frame name="topFrame" scrolling="NO" noresize src="../Templates/top.dwt">
    <frameset cols="149,514\*" frameborder="NO" border="0" framespacing="0" rows="\*">
    <frame name="leftFrame" noresize scrolling="NO" src="left.htm">
    <frame name="mainFrame" src="main.htm">
    </frameset>
</frameset>
<noframes><body bgcolor="#FFFFFF">
</body></noframes>
</html>

Frame 42 (bb bytes on wire, bb bytes captured)
Ethernet II, Src: Dell\_17:34:e2 (00:05:c5:17:34:e2), Dst: D-Link\_2d:00:cb (00:0f:3d:2d:00:cb)
Destination: D-Link\_2d:00:cb (00:0f:3d:2d:00:cb)
Source: Dell\_17:34:e2 (00:15:c5:17:34:e2)
Type: IP (0x0800)

## 总结

1、核心概念要分清

2、协议层次要牢记

3、理论实践拉拉手

## 第二章 物理层

## 题型---选择题

\- 两大定理的应用

\- 交换时间的计算

\- 核心概念的分析

## 考点聚焦1奈奎斯特定理和香农定理

$C=2\times H\times\log N$ （bps）注意单位是比特

H 为信道带宽，信道传输上、下限频率的差值，单位为 Hz；

N 为一个码元所取的离散值个数。

$C=H\times\log(1+S/N)$ (bps)

S 为信号功率，N 为噪声功率，S/N 为信噪比，信噪比表示成 10lg（S/N）分贝（dB）。

1、若某通信链路的数据传输速率为2400bps，采用4相位调制，则该链路的波特率是（）。A.600波特 B.1200波特 C.4800波特 D.9600波特

2、设信道的码元速率为600波特，采用8相DPSK调制，则信道的数据速率为（）bps。
A 4800 B 2400 C 1800 D 1200

3、若信道在无噪声情况下的极限数据传输速率不小于信噪比为 30 dB 条件下的极限数据传输速率，则信号状态数至少是（）。A. 4 B. 8 C. 16 D. 32

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td></tr><tr><td>B</td><td>C</td><td>D</td></tr></table>

## 考点聚焦2编码

1、曼彻斯特

2、差分曼彻斯特

1、下图为一段差分曼彻斯特编码信号波形，该编码的二进制串是（）。

A. 1011 1001

B. 1101 0001

C. 0010 1110

![](images/p14_cd4a3a87f78f8206f663c5f459b35f569fb93e81b34becc77793b146c7982c81.jpg)

D. 1011 0110

参考答案：A

## 考点聚焦 3 电路交换、报文交换和分组交换

1、计算机网络性能计算

2、传输时延，传播时延，排队时延

3、数据交换方式

4、数据报和虚电路

![](images/p14_52cc8ae1488878373f1821c5fc20dd07933e0c159fe3d4d8c5f3f1bb3034e617.jpg)

![](images/p14_bc2e8719a789f71a80a32c153fbfa0a60c39240ed4c0c74a1da9d655b7b8019b.jpg)

![](images/p14_fd08c8a1ebaf4d1e9941683830158ce5ef5c76bfb814bd2148546d92ea609e01.jpg)

![](images/p14_7883b8adc47441003524fb62765f49e4b868f5c2153bc54f8ecc8b7af4261d17.jpg)

1、在下图所示的采用“存储-转发”方式的分组交换网络中，所有链路的数据传输速率为100Mbps，分组大小为1000B，其中分组头大小20B，若主机H1向主机H2发送一个大小为980000B的文件，则在不考虑分组拆装时间和传播延迟的情况下，从H1发送开始到H2接收完为止，需要的时间至少是（）。A. 80ms B. 80.08ms C. 80.16ms D. 80.24ms

![](images/p14_3f4c473629def6fa155e8cf41f2a5132703c3ef090ec498598a8924362d92ed4.jpg)

2、有关交换技术的论述，错误的有（）。

A. 电路交换要求在通信的双方之间建立起一条实际的物理通路，但通信过程中，这条通路可以与别的通信方共享  
B. 报文交换不需要建立专门的物理通道，而且可以把多个报文发送到多个目的地  
C. 报文交换不能满足实时或交互式的通信要求  
D. 分组交换将一个大报文分割成分组，并以分组为单位进行存储转发，在接收端再

D. 分组交换将一个大报文分割成分组，并以分组为单位进行存储转发，在接收端再将各分组重新组装成一个完整的报文

3、以下各项中，不是数据报操作特点的是（）。  
A.每个分组自身携带有足够的信息，它的传送是被单独处理的  
B.在整个传送过程中，不需建立虚电路  
C.使所有分组按顺序到达目的端系统  
D.网络节点要为每个分组做出路由选择

4、下列关于虚电路网络的叙述中，错误的是（）。  
A.可以确保数据分组传输顺序  
B.需要为每条虚电路预分配带宽  
C.建立虚电路时需要进行路由选择  
D.依据虚电路号（VCID）进行数据分组转发

5、下列有关数据报和虚电路的叙述中，错误的是（）。  
A. 数据报方式中，某个节点若因故障而丢失分组，其他分组仍可正常传输  
B. 数据报方式中，每个分组独立地进行路由选择和转发，不同分组之间没有必然联  
C. 虚电路方式中，属于同一条虚电路的分组按照同一路由转发  
D. 尽管虚电路方式是面向连接的，但它并不保证分组的有序到达

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>C</td><td>A</td><td>C</td><td>B</td><td>D</td></tr></table>

## 考点聚焦 4 物理层设备

1、中继器

中继器是对信号进行再生和还原的网络设备

2、集线器

基本功能是信息分发，它把一个端口接收的所有信号向所有端口分发出去。

多端口的中继器

1、用集线器连接的工作站集合（）。  
A.属于同一个冲突域，也属于同一个广播域  
B.不属于一个冲突域，但属于同一个广播域  
C.不属于一个冲突域，也不属于一个广播域  
D.属于同一个冲突域，但不属于同一个广播域

2、下列选项中，不属于物理层接口规范定义范畴的是（）。  
A. 接口形状 B. 引脚功能  
C. 物理地址 D. 信号电平

3、100BaseT 快速以太网使用的导向传输介质是（）。  
A. 双绞线 B. 单模光纤  
C. 多模光纤 D. 同轴电缆

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td></tr><tr><td>A</td><td>C</td><td>A</td></tr></table>

## 总结

1、公式要牢记

2、过程要分清

## 第三章 数据链路层

题型---选择题和综合应用题

\- 选择题

\- 计算性质题目，滑动窗口，CSMA/CD

应用题

\- CSMA/CD，性能计算

\- 交换机原理分析

\- 滑动窗口

## 考点聚焦1滑动窗口

1、发送窗口，接收窗口

发送并确认的，发送尚未确认的，待发送，可以发送的

2、累积确认

窗口大小与二进制比特数

3、GBN SR

![](images/p14_bcad88277f043225fbc26ca98410704f18ad5cadc95ced257441348d6d410e85.jpg)  
(a) 无差错情况

![](images/p14_3a0af5201c77c522b09a9943927351ee2f4cf3b69f4b58908c31352836ee5a82.jpg)  
(b) 超时重传

![](images/p14_277b25f97f6cc2118acaf0c16e55bb53f2cc98a0188ed103d3e2f22b43a2a1ea.jpg)  
(a) 确认丢失

![](images/p14_16e9ef4c6b7ca239dffdc417dacf23080c0001886af20b3d720c5703c38307a8.jpg)  
(b) 确认迟到

信道利用率

Td/ (Td+RTT+Ta)

![](images/p14_8aaa377b9ab8b4353f2e9421009751fa2c1ec7fbc8423355e07ba36906cc2029.jpg)

1、数据链路层采用后退N帧（GBN）协议，发送方已经发送了编号为0\~7的帧。当计时器超时时，若发送方只收到0、2、3号帧的确认，则发送方需要重发的帧数是（）。A. 2 B. 3 C. 4 D. 5

2、数据链路层采用选择重传协议（SR）传输数据，发送方已发送了0\~3号数据帧，现已收到1号帧的确认，而0、2号帧依次超时，则此时需要重传的帧数是（）。A. 1 B. 2 C. 3 D. 4

3、节点1与节点2通过卫星链路通信时，假设传播延迟为250ms，数据速率为64Kbps，帧长8000bit，若采用停等流控协议通信，忽略确认帧传输时延，则最大链路利用率为( )。
A 0.125 B 0.2 C 0.333 D 0.375

4、在连续 ARQ 协议中，当滑动窗口序号位数为 n，则发送窗口最大尺寸为（）。A. $2^{n}-1$ B. $2^{n}(n-1)$ C. $2^{n}$ D. 2n

5、主机甲采用停--等协议向主机乙发送数据，数据传输速率是3 kbps，单向传播延时是200 ms，忽略确认帧的传输延时。当信道利用率等于40%时，数据帧的长度为（）。A. 240 比特 B. 400 比特 C. 480 比特 D. 800 比特

6、假设主机甲采用停-等协议向主机乙发送数据帧，数据帧长与确认帧长均为1000 B，数据传输速率是10 kbps，单向传播延时是200 ms，则甲的最大信道利用率为（）。A. 80% B. 66.7% C. 44.4% D. 40%

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><td>C</td><td>B</td><td>B</td><td>A</td><td>D</td><td>D</td></tr></table>

7、甲乙双方均采用后退N帧协议（GBN）进行持续的双向数据传输，且双方始终采用捎带确认，帧长均为1000 B。Sx，y和Rx，y分别表示甲方和乙方发送的数据帧，其中：x是发送序号；y是确认序号（表示希望接收对方的下一帧序号）；数据帧的发送序号和确认序号字段均为3比特。信道传输速率为100 Mbps，RTT=0.96 ms。下图给出了甲方发送数据帧和接收数据帧的两种场景，其中t0为初始时刻，此时甲方的发送和确认序号均为0，t1时刻甲方有足够多的数据待发送。

（1）对于图（a），t0时刻到t1时刻期间，甲方可以断定乙方已正确接收的数据帧数是多少？正确接收的是哪几个帧（请用Sx，y形式给出）？

![](images/p14_91f85bcb2d1610d22fe1d52f443a89527e63a4a2a3578ac751651fc951542046.jpg)  
(a)

![](images/p14_c3c3d91ae59161970a7f9e25609caa0684429621b632215f6ab6d6f334c37cf7.jpg)  
(b)

（2）对于图（a），从 t1 时刻起，甲方在不出现超时没收到乙方新的数据帧之前，最终还可以发送多少个数据帧？其中第一个帧和最后一个帧分别是哪个（请用 Sx，y 形式给出）？

（3）对于图（b），从 t1 时刻起，甲方在不出现新的超时且未收到乙方新的数据帧之前，需要重发多少个数据帧？重发的第一个帧是哪个（请用 Sx，y 形式给出）？

（4）甲方可以达到的最大信道利用率是多少？

## 参考答案:

（1）t0时刻到t1时刻期间，甲方可以断定乙方已正确接收了3个数据帧，分别是S0，0、S1，0、S2，0。

（2）从 t1 时刻起，甲方最多还可以发送 5 个数据帧，其中第一个帧是 S5，2，最后一个数据帧是 S1，2。

（3）甲方需要重发3个数据帧，重发的第一个帧是S2，3。

（4）甲方可以达到的最大信道利用率是：50%

## 考点聚焦 2 随机访问介质访问控制

## 1、CSMA

2、CSMA/CD
冲突时间点
冲突窗口

3、二进制退让算法

4、最小数据帧长-10BASE-T 以太网取 51.2 微秒
5、CSMA/CA

1、在一个采用 CSMA/CD 协议的网络中,传输介质是一根完整的电缆,传输速率为 1Gbps,电缆中的信号传播速度是 200000km/s。若最小数据帧长度减少 800 比特,则最远的两个站点之间的距离至少需要( )。
A. 增加 160m
B. 增加 80m
C. 减少 160m
D. 减少 80m

2、下列关于 CSMA/CD 协议的叙述中，错误的是（）。  
A. 边发送数据帧，边检测是否发生冲突  
B. 适用于无线网络，以实现无线链路共享  
C. 需要根据网络跨距和数据传输速率限定最小帧长  
D. 当信号传播延迟趋近 0 时候，信道利用率趋近 $100\%$

3、以太网的 MAC 协议提供的是（）。  
A. 无连接不可靠服务 B. 无连接可靠服务  
C. 有连接不可靠服务 D. 有连接可靠服务

4、下列选项中，对正确接收到的数据帧进行确认的 MAC 协议是（）。  
A. CSMA B. CDMA C. CSMA/CD D. CSMA/CA

5、CSMA/CD协议在站点发送数据时，（）。  
A.一直侦听总线活动  
B.仅发送数据，然后等待确认  
C.不侦听总线活动  
D.当数据长度超过1518字节时侦听总线活动

6、IEEE 802.11 无线局域网的 MAC 协议 CSMA/CA 进行信道预约的方法是（）。  
A. 发送确认帧连接 B. 采用二进制指数退避  
C. 使用多个 MAC 地址 D. 交换 RTS 与 CTS 帧

7、假设一个采用 CSMA/CD 协议的 100 Mbps 局域网，最小帧长是 128B，则在一个冲突域内两个站点之间的单向传播延时最多是（）。A. 2.56 μs B. 5.12 μs C. 10.24 μs D. 20.48 μs

8、在下列协议中，不会发生碰撞的是（）。A. TDM B. ALOHA C. CSMA D. CSMA/CD

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr><tr><td>D</td><td>B</td><td>A</td><td>D</td><td>A</td><td>D</td><td>B</td><td>A</td></tr></table>

## 考点聚焦3数据链路层设备

1、交换机的工作原理

## a、自学习建立转发表

查找转发表中与收到帧的源地址有无相匹配的项目。如没有，就在转发表中增加一个项目（源地址、进入的接口和时间）。

如有，则把原有的项目进行更新。

b、转发帧。

查找转发表中与收到帧的目的地址有无相匹配的项目

如没有，则通过所有其他接口（但进入交换机的接口除外）进行转发。

如有，则按转发表中给出的接口进行转发。

若转发表中给出的接口就是该帧进入交换机的接口，则应丢弃这个帧（因为这时不需要经过交换机进行转发）。

VLAN的工作原理 虚拟局域网物理上是连接的逻辑上是分开的VLAN标记

1、以太网交换机进行转发决策时使用的PDU地址是（）。  
A.目的物理地址 B.目的IP地址  
C.源物理地址 D.源IP地址

2、交换机从其某一端口收到正确的数据帧后，在其地址转发表中查找该帧要到达的目的站，若查找不到，则会（）。  
A.向除该端口以外的交换机的所有端口转发此帧  
B.向交换机的所有端口转发此帧  
C.仅向该端口转发此帧  
D.不转发此帧，而由交换机保存起来

3、以下关于以太网的说法中，正确的是（）。  
A. 以太网的物理拓扑是总线型结构  
B. 以太网提供有确认的无连接服务  
C. 以太网参考模型一般只包括物理层和数据链路层  
D. 以太网必须使用CSMA/CD协议

4、在以太网中，大量的广播信息会降低整个网络性能的原因是（）。  
A. 网络中的每台计算机都必须为每个广播信息发送一个确认信息  
B. 网络中的每台计算机都必须处理每个广播信息  
C. 广播信息被路由器自动路由到每个网段  
D. 广播信息不能直接自动传送到目的计算机

5、下列关于虚拟局域网（VLAN）的说法中，不正确的是（）。  
A. 虚拟局域网建立在交换技术的基础上  
B. 虚拟局域网通过硬件方式实现逻辑分组与管理  
C. 虚拟网的划分与计算机的实际物理位置无关  
D. 虚拟局域网中的计算机可以处于不同的局域网

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>A</td><td>A</td><td>C</td><td>B</td><td>B</td></tr></table>

## 总结

1、滑动窗口是关键  
2、CSMA是重点  
3、交换机原理是核心

## 第四章 网络层

题型---选择题和综合应用题

\- 选择题 单一知识点

\- IPv4地址，协议，路由，转发

\- 综合应用 协议的原理，多层协议分析

\- 拓扑类题目 路由表及应用

\- 设计性题目 子网

## 考点聚焦1路由算法

1、距离矢量路由算法：所使用的度量可能是跳数，或者是以毫秒计算的事件延迟，或者是沿着该路径排队的分组数目，或者是其他的相似的值

2、链路状态路由算法：Dijkstra 算法，其是典型最短路算法，用于计算一个结点到其他所有结点的最短路径。

1、下列关于路由算法的描述中，（）是错误的。  
A. 静态路由有时也称为非自适应的算法。  
B. 静态路由所使用的路由选择一旦启动就不能修改。  
C. 动态路由也称为自适应算法，会根据网络的拓扑变化和流量变化改变路由决策  
D. 动态路由算法需要实时获得网络的状态

2、动态路由选择和静态路由选择的主要区别是（）。

A. 动态路由选择需要维护整个网络的拓扑结构信息，而静态路由选择只需要维护部分拓扑结构信息

B. 动态路由选择可随网络的通信量或拓扑变化而自适应地调整，而静态路由选择则需要手工去调整相关的路由信息

C. 动态路由选择简单且开销小，静态路由选择复杂且开销大

D. 动态路由选择使用路由表，静态路由选择不使用路由表

3、下列关于路由器交付的说法中，错误的是（）。  
I.路由选择分直接支付和间接交付  
II.直接交付时，两台机器可以不在同一物理网段内  
III.间接交付时，不涉及直接交付  
IV.直接交付时，不涉及路由器  
A.II B.II III C.III IV D.IIV

4、某网络中的所有路由器均采用距离向量路由算法计算路由。若路由器E与邻居路由器A、B、C和D之间的直接链路距离分别是8、10、12和6，且E收到邻居路由器的距离向量如下表所示，则路由器E更新后的到达目的网络Net1-Net4的距离分别是（）。

<table><tr><td>目的网络</td><td>A距离向量</td><td>B距离向量</td><td>C距离向量</td><td>D距离向量</td></tr><tr><td>Net1</td><td>1</td><td>23</td><td>20</td><td>22</td></tr><tr><td>Net2</td><td>12</td><td>35</td><td>30</td><td>28</td></tr><tr><td>Net3</td><td>24</td><td>18</td><td>16</td><td>36</td></tr><tr><td>Net4</td><td>36</td><td>30</td><td>8</td><td>24</td></tr></table>

A.9, 10, 12, 6 B.9, 10, 28, 20 C.9, 20, 12, 20 D.9, 20, 28.20

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td></tr><tr><td>B</td><td>B</td><td>B</td><td>D</td></tr></table>

## 考点聚焦 2 IPv4

1、32 位的二进制数，二进制和点分十进制表示方式。

2、划分子网，是将一个 IP 地址中的主机号的前几位划分为 “子网号”，后面的仍然是主机号，这样 IP 地址就被划分为 3 个部分，分别为 “网络号”、“子网号” 和 “主机号”。

3、CIDR  
4、路由聚合/路由聚集  
5、最长前缀匹配  
6、NAT  
7、分组20B首部

1、若某主机的 IP 地址是 183.80.72.48，子网掩码是 255.255.192.0，则该主机所在网络的网络地址是（）。A. 183.83.0.0 B. 183.80.64.0 C. 183.80.72.0 D. 183.80.192.0

2、某路由表中有转发接口相同的4条路由表项，其目的网络地址分别为35.230.32.0/21、35.230.40.0/21、35.230.48.0/21和35.230.56.0/21，将该4条路由聚合后的目的网络地址为（）。A.35.230.0.0/19 B.35.230.0.0/20C.35.230.32.0/19 D.35.230.32.0/20

3、在子网 192.168.4.0/30 中，能接收目的地址为 192.168.4.3 的 IP 分组的最大主机数是（）。A. 0 B. 1 C. 2 D. 4

4、下列关于 IP 路由器功能的描述中，正确的是（）。  
I 运行路由协议，设置路由表  
II 监测到拥塞时，合理丢弃 IP. 分组  
III 对收到的 IP 分组头进行差错校验，确保传输的 IP 分组不丢失  
IV 根据收到的 IP 分组的目的 IP 地址，将其转发到合适的输出线路上  
A. 仅 III、IV B. 仅 I、II、III  
C. 仅 I、II、IV D. I、II、III、IV

5、某主机的 IP 地址为 180.80.77.55，子网掩码为 255.255.252.0。若该主机向其所在子网发送广播分组，则目的地址可以是（）。A. 180.80.76.0 B. 180.80.76.255 C. 180.80.77.255 D. 180.80.79.255

6、在互联网中，IP 数据报从源结点到目的结点可能需要经过多个网络和路由器。在整个传输过程中，IP 数据报报头中的（）。A. 源地址和目的地址都不会发生变化B. 源地址有可能发生变化而目的地址不会发生变化C. 源地址不会发生变化而目的地址有可能发生变化D. 源地址和目的地址都有可能发生变化

7、以下为源和目标主机的不同 IP 地址组合，其中（）组合可以不经过路由直接寻址。
A. 125. 2. 5. 3/24 和 136. 2. 2. 3/24
B. 125. 2. 5. 3/16 和 125. 2. 2. 3/16
C. 136. 2. 5. 3/16 和 136. 2. 2. 3/21
D. 125. 2. 5. 3/24 和 125. 2. 2. 3/24

8、在 IP 数据报报头中有两个有关长度的字段，一个为报头长度字段，一个为总长度字段。其中（）。A. 报头长度字段和总长度字段都以 8 比特为计数单位B. 报头长度字段以 8 比特为计数单位，总长度字段以 32 比特为计数单位C. 报头长度字段以 32 比特为计数单位，总长度字段以 8 比特为计数单位D. 报头长度字段和总长度字段都以 32 比特为计数单位

9、下图主机 A 发送一个 IP 数据报给主机 B，通信过程中以太网 1 上出现的以太网帧中承载一个 IP 数据报，该以太网帧中的目的地址和 IP 包头中的目的地址分别是（）。A. B 的 MAC 地址，B 的 IP 地址
B. B 的 MAC 地址，R1 的 IP 地址
C. R1 的 MAC 地址，B 的 IP 地址
D. R1 的 MAC 地址，R1 的 IP 地址

![](images/p14_bd8b2bcd7d198be8a2b139d66a487f157407df653e652d7412a8a27390b51b8c.jpg)

10、路由器 R 通过以太网交换机 S1 和 S2 连接两个网络，R 的接口、主机 H1 和 H2 的 IP 地址与 MAC 地址如下图所示。若 H1 向 H2 发送 1 个 IP 分组 P，则 H1 发出的封装 IP 的以太网帧的目的 MAC 地址、H2 收到的封装 IP 的以太网帧的源 MAC 地址分别是（）。

00-1a-2b-3c-4d-52

![](images/p14_8faca8414623f9c019a656b0f2832ba6c3739e19036168b711aaf747a0788147.jpg)

A. 00-a1-b2-c3-d4-62、00-1a-2b-3c-4d-52

B. 00-a1-b2-c3-d4-62、00-a1-b2-c3-d4-61

C. 00-1a-2b-3c-4d-51、00-1a-2b-3c-4d-52

D. 00-1a-2b-3c-4d-51、00-a1-b2-c3-d4-61

11、某单位分配了 1 个 B 类地址，计划将内部网络划分成 35 个子网，将来可能增加 16 个子网，每个子网的主机数目接近 800 台，则可行的掩码方案是（）。A. 255.255.248.0 C. 255.255.254.0 B. 255.255.252.0 D. 255.255.255.0

12、若路由器向 MTU=800B 的链路转发一个总长度为 1580B 的 IP 数据报（首部长度为 20B）时，进行了分片，且每个分片尽可能大，则第 2 个分片的总长度字段和 MF 标志位的值分别是（）。A.796,0 B.796,1 C.800,0 D.800,1

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><td>B</td><td>C</td><td>C</td><td>C</td><td>D</td><td>A</td></tr><tr><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td></tr><tr><td>B</td><td>C</td><td>C</td><td>D</td><td>B</td><td>B</td></tr></table>

## 考点聚焦 3 网络层协议

1、ARP
用广播报文查询目的 IP 主机，
目的 IP 主机用单播进行回复

2、DHCP
DHCP Discover
DHCP Offer
DHCP Request
DHCP ACK

3、ICMP 报文的种类有两种
ICMP 差错报告报文
ICMP 询问报文。

终点不可达（网络，主机，协议，端口）  
源点抑制（Source quench）（路由器拥塞丢弃报文）  
时间超过（TTL为零数据包丢弃，后发送）  
参数问题（首部字段值不正确）  
改变路由（重定向）（Redirect）（路由器改变报文路由）

1、若某路由器收到一个TTL值为1的IP数据报，则路由器的操作是（）。  
A.转发该IP数据包  
B.仅仅丢弃该IP数据包  
C.丢弃该IP数据包并向源主机发送类型为终点不可达的ICMP差错报告报文  
D.丢弃该IP数据报并向源主机发送类型为时间超过的ICMP差错报告报文

2、ARP 协议的功能是（）。

A. 根据 IP 地址查询 MAC 地址  
B. 根据 MAC 地址查询 IP 地址  
C. 根据域名查询 IP 地址  
D. 根据 IP 地址查询域名

3、以下关于 ICMP 差错报文的描述中，错误的是（）。  
A. 对于已经携带 ICMP 差错报文的分组，不再产生 ICMP 差错报文  
B. 对于已经分片的分组，只对第一个分片产生 ICMP 差错报文  
C. PING 使用了 ICMP 差错报文  
D. 对于组播的分组，不产生 ICMP 差错报文

4、下列情况需要启动 ARP 请求的是（）。  
A. 主机需要接收信息，但 ARP 表中没有源 IP 地址与 MAC 地址的映射关系  
B. 主机需要接收信息，但 ARP 表中已有源地址与 MAC 地址的映射关系  
C. 主机需要发送信息，但 ARP 表中没有目的地址与 MAC 地址的映射关系  
D. 主机需要发送信息，但 ARP 表中已有目的地址与 MAC 地址的映射关系

5、可以动态为主机配置地址的协议是（）。A. ARP B. RARP C. DHCP D. NAT

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>D</td><td>A</td><td>C</td><td>C</td><td>C</td></tr></table>

## 考点聚焦4路由协议

内部网关协议 IGP: RIP 和 OSPF—域内

外部网关协议 EGP: BGP--域间

## RIP三要素

1、仅和相邻路由器交换信息。

2、交换的信息是当前本路由器所知道的全部信息，即自己的路由表。

3、按固定的时间间隔交换路由信息，例如，每隔30秒。

## OSPF三要点

1、向本自治系统中所有路由器发送信息，这里使用的方法是洪泛法。

2、发送的信息就是与本路由器相邻的所有路由器的链路状态，但这只是路由器所知道的部分信息。

“链路状态”就是说明本路由器都和哪些路由器相邻，以及该链路的“度量”(metric)。

3、只有当链路状态发生变化时，路由器才用洪泛法向所有路由器发送此信息。

BGP 四个报文

（1）打开（OPEN）报文，用来与相邻的另一个 BGP 发言人建立关系。

（2）更新（UPDATE）报文，用来发送某一路由的信息，以及列出要撤销的多条路由。

（3）保活（KEEPALIVE）报文，用来确认打开报文和周期性地证实邻站关系。

（4）通知（NOTIFICATION）报文，用来发送检测到的差错

在 RFC2918 中增加了 ROUTE-REFRESH 报文，用来请求对等端重新通告。

1、以下关于自治系统的描述中，不正确的是（）。

A. 自治系统划分区域的好处是，将利用洪泛法交换链路状态信息的范围局限在每个区域内，而不是整个自治系统

B. 采用分层划分区域的方法使交换信息的种类增多，同时也使 OSPF 协议更加简单

C. OSPF 协议将一个自治系统再划分为若干更小的范围，称为区域

D. 在一个区域内部的路由器只知道本区域的网络拓扑，而不知道其他区域的网络拓扑的情况

2、下列不属于路由选择协议的是（）。A. RIP B.ICMP C.BGP D.OSPF

3、BGP协议的作用是（）。  
A.用于自治系统之间的路由器间交换路由信息  
B.用于自治系统内部的路由器间交换路由信息  
C.用于主干网中路由器之间交换路由信息  
D.用于园区网中路由器之间交换路由信息

4、下列关于 RIP OSPF 协议的叙述中，错误的是（）。  
A. RIPOSPF 协议都是网络层协议  
B. 在进行路由信息交换时，RIP 中的路由器仅向自己相邻的路由器发送信息，OSPF 协议中的路由器向本自治系统中的所有路由器发送信息  
C. 在进行路由信息交换时，RIP 中的路由器发送的信息是整个路由表，OSPF 协议中的路由器发送的信息只是路由表的一部分  
D. RIP 的路由器不知道全网的拓扑结构，OSPF 协议的任何一个路由器都知道自己所在区域的拓扑结构

5、以下关于OSPF协议特征的描述中，错误的是（）。  
A. OSPF协议将一个自治域划分成若干域，有一种特殊的域称为主干区域  
B. 域之间通过区域边界路由器互联

C. 在自治系统中有 4 类路由器 区域内部路由器、主干路由器、区域边界路由器和自治区域边界路由器
D. 主干路由器不能兼作区域边界路由器

6、BGP 交换的网络可达性信息是（）。  
A. 到达某个网络所经过的路径  
B. 到达某个网络的下一跳路由器  
C. 到达某个网络的链路状态摘要信息  
D. 到达某个网络的最短距离及下一跳路由器

7、以下关于 RIP 的描述中，错误的是（）。  
A. RIP 是基于距离-向量路由选择算法的  
B. RIP 要求内部路由器将它关于整个 AS 的路由信息发布出去  
C. RIP 要求内部路由器向整个 AS 的路由器发布路由信息  
D. RIP 要求内部路由器按照一定的时间间隔发布路由信息

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td></tr><tr><td>B</td><td>B</td><td>A</td><td>A</td><td>D</td><td>A</td><td>C</td></tr></table>

## 考点聚焦 5 网络层设备—路由器

（1）路由器不能传送数据链路层广播或组播的帧。

(2) 路由器通过基于路由选择算法的路由网络决定最优路径。

（3）路由器剥离数据链路层帧，转发基于网络层目的地址的数据包。

路由器，交换机，网络要求---设计题目  
路由器，拓扑结构----分析题目  
路由器----计算机网络核心设备

1、下列网络设备中，能够抑制广播风暴的是（）。  
I．中继器 II．集线器  
III．网桥 IV．路由器  
A．仅I和II B．仅III C．仅III和IV D．仅IV

2、某公司网络拓扑图如下图所示，路由器R1通过接口E1、E2分别连接局域网1、局域网2，通过接口L0连接路由器R2，并通过路由器R2连接域名服务器与互联网。R1的L0接口的IP地址是202.118.2.1；R2的L0接口的IP地址是202.118.2.2，L1接口的IP地址是130.11.120.1，E0接口的IP地址是202.118.3.1；域名服务器的IP地址是202.118.3.2。

R1 和 R2 的路由表结构为:

目的网络 IP 地址 子网掩码 下一跳 IP 地址 接口

（1）将 IP 地址空间 202.118.1.0/24 划分为两个子网，分配给局域网 1、局域网 2，每个局域网分配的地址数不少于 120 个，请给出子网划分结果。说明理由或给出必要的计算过程。

（2）请给出 R1 的路由表，使其明确包括到局域网 1 的路由、到局域网 2 的路由、域名服务器的主机路由和互联网的路由。

（3）请采用路由聚合技术，给出 R2 到局域网 1 和局域网 2 的路由。

![](images/p14_2791f0897c80273caf952a443a0b6248771eebed0c7d88079eb579869fef8149.jpg)

拓扑图告诉我们什么？

1 设备分类 主机 路由器 交换机

2 地址分类 网络划分

3 路由器 接口和地址 E 以太网 S 广域网

4 特殊主机 服务器 DNS FTP MAIL.

（1）该网络要划分为两个子网，每个子网要120台主机，因此主机位数X应满足三个条件：

X<8,

2 的 X 次方>120,

X 是整数 得到 X=7

子网掩码就是 11111111 11111111 11111111 10000000，即 255.255.255.128。

两个网段是：202.118.1.0/25与202.118.1.128/25。

(2) R1 路由表

<table><tr><td>目的网络 IP 地址</td><td>子网掩码</td><td>下一跳 IP 地址</td><td>接口</td></tr><tr><td>202.118.1.0</td><td>255.255.255.128</td><td>—</td><td>E1</td></tr><tr><td>202.118.1.128</td><td>255.255.255.128</td><td>—</td><td>E2</td></tr><tr><td>202.118.3.2</td><td>255.255.255.255</td><td>202.118.2.2</td><td>L0</td></tr><tr><td>0.0.0.0</td><td>0.0.0.0</td><td>202.118.2.2</td><td>L0</td></tr></table>

（3）局域网1和局域网2的地址可以聚合为202.118.1.0/24，而R2去往局域网1和局域网2都是同一条路径。因此，路由表里面只需要填写到202.118.1.0/24网络的路由即可，如下表所示：

<table><tr><td>目的网络 IP 地址</td><td>子网掩码</td><td>下一跳 IP 地址</td><td>接口</td></tr><tr><td>202.118.1.0</td><td>255.255.255.0</td><td>202.118.2.1</td><td>L0</td></tr></table>

3、某网络拓扑如题图所示，其中 R 为路由器，主机 H1～H4 的 IP 地址配置以及 R 的各接口 IP 地址配置如图中所示。现有若干台以太网交换机（无 VLAN 功能）和路由器两类网络互连设备可供选择。

![](images/p14_3965be2cd7b70c37ce5266411d3c7c30886145c15b279859bd711540250dfe1b.jpg)  
请回答下列问题:

1、设备 1、设备 2 和设备 3 分别应选择什么类型网络设备？

2、设备 1、设备 2 和设备 3 中，哪几个设备的接口需要配置 IP 地址？并为对应的接口配置正确的 IP 地址。

3、为确保主机 H1～H4 能够访问 Internet，R 需要提供什么服务？

4、若主机 H3 发送一个目的地址为 192.168.1.127 的 IP 数据报，网络中哪几个主机会接收该数据报？

## 参考答案:

1、设备 1：路由器，设备 2：以太网交换机，设备 3：以太网交换机。

2、设备1的接口需要配置IP地址；设备1的IF1、IF2和IF3接口的IP地址分别是：192.168.1.254、192.168.1.1和192.168.1.65。

3、R 需要提供 NAT 服务。

4、主机 H4 会接收该数据报。

## 总结

1、IPv4是核心，地址分组要牢记

2、路由协议分别对待

3、路由器原理要灵活掌握

# 第五章 传输层

题型---选择题

UDP 概念

TCP 可靠传输

TCP 流控和拥塞

TCP 连接

综合应用题

结合应用层 TCP 的综合

## 考点聚焦1UDP

1、UDP报文提供端到端、无连接的，不保证可靠性的数据报传输服务。

2、UDP 建立在 IP 协议之上，整个 UDP 用户数据报封装在 IP 数据报的数据区中传输，

3、UDP 报头协议类型字段为 17（TCP 协议号为 6，UDP 协议号为 17）

1、关于 TCP 和 UDP 端口，下列说法中正确的是（）。  
A. TCP 和 UDP 分别拥有自己的端口号，二者互不干扰，可以共存于同一台主机  
B. TCP 和 UDP 分别拥有自己的端口号，但二者不能共存于同一台主机  
C. TCP 和 UDP 的端口号没有本质区别，二者互不干扰，可以共存于同一台主机  
D. TCP 和 UDP 的端口号没有本质区别，但二者相互干扰，不能共存于同一台主机

2、关于 UDP 协议，下列说法正确的是（）。  
A. UDP 协议可提供可靠的数据流传输服务  
B. UDP 协议可提供面向连接的数据流传输服务  
C. UDP 协议可提供全双工的数据流传输服务  
D. UDP 协议可提供面向非连接的数据流传输服务

3、UDP协议实现分用（demultiplexing）时所依据的头部字段是（）。  
A.源端口号 B.目的端口号  
C.长度 D.校验和

4、下列关于 UDP 协议的叙述中，正确的是（）。  
I．提供无连接服务  
II．提供复用/分用服务  
III．通过差错校验，保障可靠数据传输

III. 通过差错校验，保障可靠数据传输
A. 仅 I    B. 仅 I、II
C. 仅 II、III    D. I、II、III

6、以下关于 UDP 校验和的说法中，错误的是（）。  
A. UDP 的校验和功能不是必需的，可以不使用  
B. 如果 UDP 校验和计算结果为 0，那么在校验和字段填充 0  
C. UDP 校验和字段的计算包括一个伪首部、UDP 首部和携带的用户数据  
D. UDP 校验和的计算方法是二进制反码运算求和再取反

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr><tr><td>A</td><td>D</td><td>B</td><td>B</td><td>B</td><td>B</td></tr></table>

## 考点聚焦2TCP

TCP 段

连接管理

滑动窗口

![](images/p14_488bfe2aa685f7dee5ffe78a9e0e1bb71093c97ad9f55d3705b676a882a78345.jpg)

![](images/p14_f7ac386907865b5ccadaeace55bc8e062ba808926f833feeb5dbb23841f00493.jpg)

滑动窗口

三个窗口 swnd=min[rwnd, cwnd]

发送窗口 swnd: 当前能够发送数据量的大小

接收窗口 rwnd: 根据自己的接收缓存的大小, 随时动态地调整发送端的发送窗口的上限值

拥塞窗口 cwnd：发送端根据其对当前网络拥塞程度的估计而确定的窗口值

流量控制

拥塞控制

两个数值，两个过程，两个关键点

1、主机甲向主机乙发送一个（SYN=1，seq=11220）的 TCP 段，期望与主机乙建立 TCP 连接，若主机乙接受该连接请求，则主机乙向主机甲发送的正确的 TCP 段可能是（）。A. (SYN=0, ACK=0, seq=11221, ack=11221) B. (SYN=1, ACK=1, seq=11220, ack=11220) C. (SYN=1, ACK=1, seq=11221, ack=11221) D. (SYN=0, ACK=0, seq=11220, ack=11220)

2、若客户首先向服务器发送 FIN 段请求断开 TCP 连接，则当客户收到服务器发送的 FIN 段并向服务器发送了 ACK 段后，客户的 TCP 状态转换为（）。  
A. CLOSE\_WAIT B. TIME\_WAIT  
C. FIN\_WAIT\_1 D. FIN\_WAIT\_2

3、假设客户 C 和服务器 S 已建立一个 TCP 连接，通信往返时间 RTT=50ms，最长报文段寿命 MSL=800ms，数据传输结束后，C 主动请求断开连接。若从 C 主动向 D 发出 FIN 段时刻算起，则 C 和 S 进入 CLOSED 状态所需的时间至少分别是（）。A. 850ms, 50ms B. 1650ms, 50ms C. 850ms, 70ms D. 1650ms, 75ms

4、以下关于 TCP 报头格式的描述中，错误的是（）。  
A. 报头长度为 20～60 B，其中固定部分为 20B  
B. 端口号字段依次表示源端口号与目的端口号  
C. 报头长度总是 4 的倍数个字节  
D. TCP 检验和伪首部中 IP 分组头的协议字段为 17

5、以下关于 TCP 工作原理与过程的描述中，错误的是（）。  
A. TCP 连接建立过程需要经过“三次握手”的过程  
B. TCP 传输连接建立后，客户端与服务器端的应用进程进行全双工的字节流传输  
C. TCP 传输连接的释放过程很复杂，只有客户端可以主动提出释放连接的请求  
D. TCP 连接的释放需要经过“四次挥手”的过程

6、下列关于 TCP 的拥塞控制机制，描述错误的是（）。  
A. TCP 刚建立连接进入慢开始阶段  
B. 慢开始阶段拥塞窗口指数级增加  
C. 超时发生时，新门限值（慢开始和拥塞避免阶段的分界点）等于旧门限值的一半  
D. 拥塞避免阶段拥塞窗口线性增加

7、若主机甲与主机乙已建立一条 TCP 连接，最大段长（MSS）为 1KB，往返时间（RTT）为 2ms，则在不出现拥塞的前提下，拥塞窗口从 8KB 增长到 32KB 所需的最长时间是（）。A. 4ms B. 8ms C. 24ms D. 48ms

8、若大小为 12B 的应用层数据分别通过 1 个 UDP 数据报和 1 个 TCP 段传输，则该 UDP 数据报和 TCP 段实现的有效载荷（应用层数据）最大传输效率分别是（）。A. 37.5%，16.7% B. 37.5%，37.5%
C. 60.0%，16.7% D. 60.0%，37.5%

9、若主机甲与主机乙建立 TCP 连接时，发送的 SYN 段中的序号为 1000，在断开连接时，甲发送给乙的 FIN 段中的序号为 5001，则在无任何重传的情况下，甲向乙已经发送的应用层数据的字节数为（）。A. 4002 B. 4001 C. 4000 D. 3999

选择参考答案:

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td></tr><tr><td>C</td><td>B</td><td>D</td><td>D</td><td>C</td><td>C</td><td>D</td><td>D</td><td>C</td></tr></table>

10、主机甲中的应用程序使用 TCP 协议向主机乙发送 20KB 的数据。在建立 TCP 连接后，主机甲按照慢启动（慢开始）和拥塞避免机制发送数据，其拥塞窗口初始值为 1，慢启动门限值 ssthresh 为 8，且每次发送 TCP 报文段均搭载 1KB 的用户数据。

1）如传输过程中未发生确认超时，且不考虑流量控制，则主机甲到第几轮次时能够完成题中所述20KB数据的发送？各轮次的拥塞窗口宽度是多少？

2) 如传输过程中未发生确认超时，主机乙返回的确认报文段中“窗口（Window size）”字段值始终为 6KB，则主机甲到第几轮次时能够完成题中所述 20KB 数据的发送？

1）主机甲到第5轮次时完成发送

<table><tr><td>轮次</td><td>Cwnd</td><td>发送数据</td><td>剩余数据</td><td>Ssthresh</td></tr><tr><td>1</td><td>1</td><td>1</td><td>19</td><td>8</td></tr><tr><td>2</td><td>2</td><td>2</td><td>17</td><td>8</td></tr><tr><td>3</td><td>4</td><td>4</td><td>13</td><td>8</td></tr><tr><td>4</td><td>8</td><td>8</td><td>5</td><td>8</td></tr><tr><td>5</td><td>9</td><td>5</td><td>0</td><td>8</td></tr></table>

2）主机甲到第6轮次时完成发送

<table><tr><td>轮次</td><td>Cwnd</td><td>发送数据</td><td>剩余数据</td><td>Ssthresh</td><td>接收窗口</td></tr><tr><td>1</td><td>1</td><td>1</td><td>19</td><td>8</td><td>6</td></tr><tr><td>2</td><td>2</td><td>2</td><td>17</td><td>8</td><td>6</td></tr><tr><td>3</td><td>4</td><td>4</td><td>13</td><td>8</td><td>6</td></tr><tr><td>4</td><td>6</td><td>6</td><td>7</td><td>8</td><td>6</td></tr><tr><td>5</td><td>6</td><td>6</td><td>1</td><td>8</td><td>6</td></tr><tr><td>6</td><td>6</td><td>1</td><td>0</td><td>8</td><td>6</td></tr></table>

## 总结

1、UDP 概念

2、TCP流控和拥塞

## 第六章 应用层

题型---选择题
单一应用核心知识点
网络应用行为的综合

## 考点聚焦1应用层

1）FTP 客户机/服务器模式，是基于 TCP 的协议。

FTP有两个端口

控制连接端口 21；数据传输端口 20。

控制连接端口在 FTP 整个工作过程中保持连接状态，数据传输则是在每传输一个文件时进行打开和关闭。

1、FTP 客户和服务器传输命令，所使用的连接（）。  
A. TCP 上的控制连接 B. TCP 上的数据连接  
C. UDP 上的控制连接 D. UDP 上的数据连接

2、下列关于 FTP 的说法，正确的是（）。  
A. 数据连接先于控制连接被建立，但是控制连接的关闭，在于数据连接关闭以后。  
B. 控制连接是由客户端发起的，而数据连接是由 FTP 服务器端发起的。  
C. 数据连接只能用于传送文件，控制连接既可用于传送控制信息，也可以用来传递

C. 数据连接只能用于传送文件，控制连接既可用于传送控制信息，也可以用来传输文件
D. FTP 不允许客户指明文件的类型和格式。
参考答案 B

2）HTTP WWW 浏览器和 WWW 服务器之间数据传输的协议，是基于 TCP 的协议，端口号为 80。

HTTP 是基于客户机/服务器模式的，信息传送的过程为：
a、建立连接、b、发送请求报文、c、发送响应报文、d、关闭连接。

1、使用浏览器访问某大学 Web 网站主页时，不可能使用到的协议是（）。  
A. PPP B. ARP C. UDP D. SMTP

参考答案D

2、在 Internet 中，某 WWW 服务器提供的网页地址为 http://www.126.com，其中的 “http” 指的是（）。A. WWW 服务器主机名 B. 访问类型为超文本传输协议 C. 访问类型为文件传输协议 D. WWW 服务器域名参考答案 B

## 3）电子邮件协议（POP，SMTP，MIME）

SMTP协议（简单邮件传输协议）是建立在TCP上，默认端口号为25。

要发送一个邮件，必须要有一个SMTP客户程序和一个SMTP服务器程序。

邮件读取协议有邮局协议 POP。建立在 TCP 上，目前被广泛使用的是其版本 3，即 POP3，默认端口号为 110。

1、若用户 1 与用户 2 之间发送和接收电子邮件的过程如下图所示，则图中①、②、③阶段分别使用的应用层协议可以是（）。A. SMTP、SMTP、SMTP B. POP3、SMTP、POP3 C. POP3、SMTP、SMTP D. SMTP、SMTP、POP3

参考答案 D

![](images/p14_9e8daf04b6966058142703370837ea982a12c05e1e5b5459e712fb23f9edb2f3.jpg)

5分/页，彩色黑白同价

2、无需转换即可由SMTP协议直接传输的内容是（）。A.JPEG图像 B.MPEG视频 C.EXE文件 D.ASCI文本

当主机解析器接收到一个域名查询时，它将查询传递给本地域名服务器。如果被查询的域名落在该域名服务器的管辖范围内，返回权威的资源记录。本地域名服务器依次请求根域名服务器，顶级域名服务器，权限域名服务器。

1、如果本地域名服务无缓存，当采用递归方法解析另一网络某主机域名时，用户主机、本地域名服务器发送的域名请求消息数分别为（）。A. 1条，1条 B. 1条，多条 C. 多条，1条 D. 多条，多条参考答案 A

2、关于DNS下列叙述错误的是（）。  
A.DNS系统运行在TCP协议之上  
B.DNS采用客户服务器工作模式  
C.域名的命名原则是采用层次结构的命名树  
D.域名不能反映计算机所在的物理地址

参考答案A

总结

1、四大应用  
2、协议分析

![](images/p14_a719e7846685e5a2c38450ebc62eba1e1f07b695c5fe7adb07856e4cd423fc29.jpg)

## 最幸福的事， 就是陪你考上

官方订阅号

官方微博