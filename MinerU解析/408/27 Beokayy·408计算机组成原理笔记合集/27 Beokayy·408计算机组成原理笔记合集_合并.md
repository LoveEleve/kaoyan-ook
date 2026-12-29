

---

<!-- 分块 01: p1-98 -->

# 计算机组成原理

# Part I 计算机发展历程

计算机系统=硬件+软件

实体
↓
↓
程序

软件系统软件:用来管理整个计算机系统

应用软件:按任务需要编制成的各种程序

硬件发展：

<table><tr><td>发展阶段</td><td>时间</td><td>逻辑元件</td><td>速度(次/秒)</td><td>内存</td><td>外存</td></tr><tr><td>第一代</td><td>1946-1957</td><td>电子管</td><td>几千-几万</td><td>汞延迟线、磁鼓</td><td>穿孔卡片、纸带</td></tr><tr><td>第二代</td><td>1958-1964</td><td>晶体管</td><td>几万-几十万</td><td>磁芯存储器</td><td>磁带</td></tr><tr><td>第三代</td><td>1964-1971</td><td>中小规模集成电路</td><td>几十万-几百万</td><td>半导体存储器</td><td>磁带、磁盘</td></tr><tr><td>第四代</td><td>1972-现在</td><td>大规模、超大规模集成电路</td><td>上千万-万亿</td><td>半导体存储器</td><td>磁盘、磁带、光盘、半导体存储器</td></tr></table>

# Part Ⅱ 计算机系统层次结构

## 1. 计算机硬件的基本组成

早期冯诺依曼机

“存储程序”概念: 将指令以二进制的形式事先输入计算机的主存储器, 然后按其在存储器中的首地址执行程序的第一条指令, 以后按程序的规定顺序执行其他指令, 直至程序执行结束

![](images/p01_dc9d61803eaaaf25e11e344113b800e15e7824b31fed05397ec93fde8195dc61.jpg)

在计算机系统中,软件和硬件在逻辑上是等效的

冯诺依曼机特点S计算机由五大部件组成

指令和数据以同等地位存于存储器，可按地址寻访

指令和数据用二进制表示

指令由操作码和地址码组成

存储程序

以运算器为中心

现代计算机结构：

以存储器内中心

![](images/p01_ccf272af15e6de31f058b18ce461ce66e7b6cfbed604a895f1f75b961211ad9a.jpg)

![](images/p01_4352e28a045057d93d00e19436005afdc61265697a4e3deedeff8a850a7d8b86.jpg)

## 2. 各个硬件的工作原理

①王存储器的基本组成：

根据MAR中的地址从存储体中取出对应的数据, 放到MDR中, 最后从MDR中取定数据

存放数据,且数据在存储体内拖地迁移储

存储单元: 每个存储单元存放一串二进制代码
存储字: 存储单元中二进制代码的组合
存储字长: 存储单元中二进制代码的位数
存储元: 存储二进制的电子元件, 每个存储元可存1bit

eg: MAR = 4位 → 有 ${2}^{4}$ 个存储单元
MDR = 16位 → 每个存储单元可存放16bit ↔ 一个字 = 16bit

![](images/p01_8e45801ac765d4fc3da4b385697e2b9ee7fa202223020c95dbb1eaa9bdc83130.jpg)

② 运算器的基本组成：

![](images/p01_c20b864553d8856924e82fa26abb5d10e1040ff65554f539cf6b3abf24bd3ec5.jpg)

ACC:累加器,用于存放操作数,或运算结果

MQ: 乘商寄存器, 乘、除运算时, 用于存放操作数或运算结果

X: 通用的操作数寄存器, 用于存放操作数

ALU:算术逻辑单元,通过内部复杂的电路实现算术运算、逻辑运算

<table><tr><td></td><td>加</td><td>减</td><td>乘</td><td>除</td></tr><tr><td>ACC</td><td>被加数、和</td><td>被减数、差</td><td>乘积高位</td><td>被除数、余数</td></tr><tr><td>MQ</td><td></td><td></td><td>乘数、乘积低位</td><td>商</td></tr><tr><td>X</td><td>加数</td><td>减数</td><td>被乘数</td><td>除数</td></tr></table>

③控制器的基本组成：

控制器

CU
控制
单元

CU: 控制单元, 分析指令, 给出控制信号

IR: 指令寄存器,存放当前执行的指令

PC: 程序计数器, 存做下一条指令地址, 有自动+功能

${PC}$ (取指令) $\rightarrow  {IR}$ (分析指令) $\rightarrow  {CU}$ (执行指令)

④计算机的工作过程：取拍

分析: OP(IR) → CU

$(PC) + 1 \rightarrow PC$ 执行 $\left\{\begin{array}{l} Ad(IR) \rightarrow MAR \\ M(MAR) \rightarrow MDR \\ MDR) \rightarrow ACC\end{array}\right.$

## 3.计算机软件

①应用软件: 内解决某个应用领域的问题而编制的项链

②系统软件:负责管理硬件资源,并向上层应用程序提供基础服务
→eg:操作系统、数据库管理系统、标准程序库、网名软件、语言处理程序、服务程序

③三种级别的语言:高级语言:Cl/C++、Java、Python $\frac{\text{解释程序}}{(\text{解释器})}>$ 二进制代码

编译程序
↓(编译器)
汇编语言:助记符
↓汇编程序
↓(汇编器)
机器语言:二进制代码编译程序(编译器)

编评程序：全部翻评.回执行

解释程序:翻译一句、执行一句

④软件和硬件的逻辑功能等价性:同一个功能,既可以用硬件实现,也可用软件

4.计算机系统的多级层次结构

虚拟机器 M4 (高级语言机器)

用编译程序翻译成汇编语言程序

![](images/p01_1ef627251f35ff31b37b866842ebe75cc1f54a6806dec0785d7e6fa20e659fc5.jpg)

下层是上层的基础,上层是下层的扩展

程序灵不可见: IR、MAR、MDR

## Part Ⅲ计算机的性能指标

## 1. 存储器的性能指标

MAR位数: 反映存储单元个数

$$
M D R \mathrm{位数} = \mathrm{存储字长} = \mathrm{每个存储单元大小}
$$

$$
\begin{array}{r l} {\mathrm{总容量}} & {= \mathrm{存储单元个数} \times \mathrm{存储字长} \mathrm{bit}} \\ & {= \mathrm{存储单元个数} \times \mathrm{存储字长} 1 8 \mathrm{Byte}} \end{array}
$$

$$
1 \text {   Byte   } = 8 \text {   bit   }
$$

eg: MAR为32位,MDR为8位 $\Rightarrow$ 总容量 $= 2^{32} \times 8$ bit = 4GB

$2^{10} : K \quad 2^{20} : M \quad 2^{30} : G \quad 2^{40} : T$

<table><tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td></tr><tr><td>2</td><td>4</td><td>8</td><td>16</td><td>32</td><td>64</td><td>128</td><td>256</td><td>512</td><td>1024</td><td>2048</td><td>4096</td><td>8192</td><td>16384</td><td>32768</td></tr></table>

## 2.CPU的性能指标

①CPU主频: CPU内数字脉冲信号振荡的频率

![](images/p01_bf554b19f256c3fe1d8fa1e097db5ca1475b39635e345578df06d9c141bd9e5d.jpg)

CPU主频(时钟频率) $= \frac{1}{\mathrm{{CPU}}$ 时钟周期 单位: 赤兹(Hz)

②CPI: 执行一条指令所需时钟周期数

不同的指令，CPI不同，甚至相同的指令，CPI也有可能有变化

③ 执行一条指令的耗时 = CPI × CPU 时钟周期

④CPU执行时间(整个程序耗时)=CPU时钟周期数/主频
=指令条数×CPI/主频

⑤IPS:每秒执行多少条指令=主频/平均CPI

⑥FLOPS:每枚执行为1次浮点.运算

$$
\rightarrow k = 4 = 1 0 ^ {3}, M = \mathrm{百万} = 1 0 ^ {6}, G = + \mathrm{亿} = 1 0 ^ {9}, T = \mathrm{万亿} = 1 0 ^ {2}
$$

3.系统整体的性能指标

①数据通路带宽: 数据总线一次所能并传送信息的位数

②吞吐量：指系统在单位时间内处理请求的数量

③响应时间:从用户向计算机发送一个请求,到系统对该请求做出响应并获得它所需要的结果的等待时间

4.系统整体的性能测试

基准程序:用来测量计算机处理速度

描述存储变量、文件大小时： $k=2^{10}$ ， $M=2^{20}$ ， $G=2^{30}$ ， $T=2^{40}$

描述频率、速率时： $K = 10^{2}$ , $M = 10^{6}$ , $G = 10^{9}$ , $T = 10^{12}$ , $P = 10^{15}$ , $E = 10^{18}$ , $z = 10^{21}$

1. 2017年，公司与上海浦东发展银行股份有限公司签订了《关于为控股子公司上海浦东发展银行股份有限公司提供担保的协议》。

## Part I 数制与编码

## 1. 进位计数制

①十进制计数法： $k_{1}k_{n-1}\cdots k_{2}k_{1}k_{0}=k_{n}\times10^{n}+k_{n-1}\times10^{n-1}+\cdots+k_{2}\times10^{2}+k_{1}\times10^{1}+k_{0}\times10^{0}$ $k_{-1}k_{-2}\cdots k_{-m}=k_{-1}\times10^{-1}+k_{-2}\times10^{-2}+\cdots+k_{-m}\times10^{-m}$ 位权 $\rightarrow$ 连十进一

②r进制计数法: $k_n k_{n-1} \cdots k_2 k_1 k_0 k_{-1} k_{-2} \cdots k_{-m}$ $= k_n x r^n + k_{n-1} x r^{n-1} + \cdots + k_2 x r^2 + k_1 x r' + k_0 x r^0$ $+ k_{-1} x r^{-1} + k_{-2} x r^{-2} + \cdots + k_{-m} x r^{-m}$

r进制→基数为r

③任意进制→十进制 $\left\{\begin{array}{l} \text { 二进制: } 10010010.11 \longrightarrow + \text { 进制: } 1\times2^{7}+1\times2^{4}+1\times2^{1}+1\times2^{-1}+1\times2^{-2}=146.75 \\ \text { 八进制: } 251.5 \longrightarrow + \text { 进制: } 2\times8^{2}+5\times8^{1}+1\times8^{0}+5\times8^{-1}=169.25 \\ \text { 十六进制: } AE86.1 \longrightarrow + \text { 进制: } 10\times16^{3}+14\times16^{2}+8\times16^{1}+6\times16^{0}+1\times16^{-1}=44678.0625\end{array}\right.$

④二进制→八进制: 3位一组, 每组转换成对应的八进制符号

$$
e g = \frac {0 0 1}{1} \frac {1 1 1}{7} \frac {0 0 0}{0} \frac {0 1 0}{2} \cdot \frac {0 1 1}{3} \frac {0 1 0}{2} = 1 7 0 2. 3 2
$$

⑤二进制→十六进制:4位一组,每组转换成对应的八进制符号

$$
e g = \frac {0 0 1 1}{3} \frac {1 1 0 0 0}{c} \frac {0 0 1 0}{2} \cdot \frac {0 1 1 0}{b} \frac {1 0 0 0}{8} = 3 c 2. 6 8
$$

⑥八进制→二进制:每位八进制对应3位二进制

$$
e g: (2 5 1. 5) _ {8} = (0 1 0 1 0 1 0 0 1. 1 0 1) _ {2}
$$

⑦十六进制→二进制:每位十六进制对应4位二进制
eg:(AE86.1) $_{16}$ →(100||100|0000||0.0001) $_{2}$

⑧十进制→任意进制:整数部分:除基取余 小数部分:乘基取整

eg: +进制 → 二进制: 75.3

整数部分: $75 = (1001011)_2$

小数部分: $0.3 = (0.01001 \ldots)_{2}$

$$
\begin{array}{l l l l} {\mathrm{除基}} & {\mathrm{取余}} & {\mathrm{禾基}} & {\mathrm{取整}} \\ {\hline 2 \vert 7 5} & {1} & {0. 3} & \\ {\hline 2 \vert 3 7} & {1} & {\frac {x - 2}{0 . 6}} & {0} \\ {\hline 2 \vert 1 8} & {0} & {\frac {x - 2}{1 . 2}} & {1} \\ {\hline 2 \vert 9} & {1} & {0. 2} & \\ {\hline 2 \vert 4} & {0} & {\frac {x - 2}{0 . 4}} & {0} \\ {\hline 2 \vert 2} & {0} & {x - 2} & {0} \\ {\hline 2 \vert 1} & {1} & {0. 8} & {0} \\ {\hline 0} & & & \end{array}
$$

⑨十进制→二进制(拼凑法):eg:260.75=(100000100.11) $_{2}$

$$
2 6 0 = 2 5 6 + 4 = 2 ^ {8} + 2 ^ {2} \quad 0. 7 5 = 0. 5 + 0. 2 5 = 2 ^ {1} + 2 ^ {- 2}
$$

⑩真值和机器数 eg: +15 → 01111
-8 → 11000
真值 机器数

2. 定点数的编码表示

①定点数:小数点位置固定不变
无符号数
有符号数
原码
反码
补码
移码

②无符号数:没有符号位,相当于数的绝对值
n位无符号数表示范围: $0 \sim 2^{n-1}$

③有符号数的定点表示

小数点位置(隐含)

数值部分(先数)

④原码:用尾数表示其值的绝对值,符号位“0/1”对应“正负”
若机器字长为n+1位,则尾数占n位
eg: +19: 0,0010011
-19: 1,0010011
+0.75: 0.1100000
-0.75: 1.1100000

若机器字长为n+1位,原码整数表示范围: $-(2^{n}-1)\leq x\leq2^{n}-1$

$$
\left\{ \begin{array}{l l} + 0: 0, 0 0 \dots 0 \\ - 0: 1, 0 0 \dots 0 \end{array} \right.
$$

若机器字长为 $n + 1$ 位,原码小数表示范围： $- \left( {1 - {2}^{-n}}\right)  \leq  x \leq  1 - {2}^{-n}$

$$
\left\{ \begin{array}{l l} + 0: 0. 0 0 \dots 0 \\ - 0: 1. 0 0 \dots 0 \end{array} \right.
$$

⑤反码{若符号位为0,则反码与原码相同
若符号位为1,则数值位全部取反
eg: +19:0,0010011
-19:1,1101100
+0.75:0.1100000
-0.75:1.0011111

若机器字长为 $n + 1$ 位,反码整数表示范围： $-(2^{n} - 1) \leq x \leq 2^{n} - 1$

$$
\left\{ \begin{array}{l l} + 0: 0, 0 0 \dots 0 \\ - 0: 1, 1 1 \dots 1 \end{array} \right.
$$

若机器字长为 $n + 1$ 位,反向小数表示范围： $-(1 - 2^{-n}) \leq x \leq 1 - 2^{-n}$

$$
\left\{ \begin{array}{l l} + 0 = 0. 0 0 \dots 0 \\ - 0 = 1. 1 1 \dots 1 \end{array} \right.
$$

⑥补码{正数补码=原码
    负数补码=反码末位+1
    [+0]补=[-0]补=0.00…0
补码作用:减法操作→加法操作

+0.75: 0.1100000

-0.75: 1.0100000

各机器字长为 $n+1$ 位，补码整数表示范围： $-2^{n} \leq x \leq 2^{n}-1$ (多一个 $-2^{n}$ )

若机器字长为 $n + 1$ 位,补码小数表示范围： $- 1 \leq  x \leq  {1.2}^{-n}$ (多一个-1)

⑦移码: 补码基础上符号值取反 → 只表示整数

eg: +19:1,0010011
-19:0.1101101 ->作用:方便整数比大小

若机器字长为 $n + 1$ 位,移码整数表示范围: $- {2}^{n} \leq  x \leq  {2}^{n} - 1$

⑧ [x]补 → [-x]补：符号位、数值位全部取反，末位 +1

![](images/p01_465d2ec5033032f0ddee5a3b35b79d9f77c76db01abe433c5085a0fa21242866.jpg)

原码和反码的真值0有两种表示；补码和移码的真值0只有一种表示。若机器字长为 $n+1$ 位，则：

原码和反码 ——整数表示范围 $-(2^{n}-1)\leq x\leq2^{n}-1$ ；小数表示范围 $-(1-2^{-n})\leq x\leq1-2^{-n}$ 补码 ——整数表示范围 $-2^{n}\leq x\leq2^{n}-1$ ；小数表示范围 $-1\leq x\leq1-2^{-n}$ 移码 ——整数表示范围 $-2^{n}\leq x\leq2^{n}-1$ ；移码全0真值最小，移码全1真值最大

# Part II 运算方法和运算电路

## 1. 定点数的移位运算

① 原码的算术移位：符号位保持不变，反对数值位移位

eg: 原码: 10010100. -20D

算术右移: 10001010.0 -10D 右移1位: $-20 \div 2'$

10000101.00 -5D右移2位： $-20\div2^{2}$

100000010.100-2D

右移:高位补0,低位合并§若合并位=0,相当于÷2

若合并位≠0，则会丢失精度

算术左移:

-40D 左移1位: $-20 \times 2'$

-80D 左移2位: $-20 \times 2^{2}$

-32D

左移:低位补0,高位合并{若合并位=0,相当于×2
若合并位≠0,则会有严重误差

②反码的异术移位(正数)右移:高位补0.低位合并

左移: 低位补0, 高位合并

负数{右移:高位补1,低位合并

左移:低位补1,高位合并

③补码的异术格位s正数s右移:高位补0.低位解

左移: 低位补0, 高位合并

负数{右移:高位补1,低位合并(同反码)

左移:低位补0,高位合并(同原码)

<table><tr><td></td><td>码制</td><td>添补代码</td></tr><tr><td>正数</td><td>原码、补码、反码</td><td>0</td></tr><tr><td rowspan="4">负数</td><td>原码</td><td>0</td></tr><tr><td rowspan="2">补码</td><td>左移添0</td></tr><tr><td>右移添1</td></tr><tr><td>反码</td><td>1</td></tr></table>

④逻辑移位 $\left\{\begin{array}{l}\text {右移: 高位补0, 低位合并 } \\ \text {左移: 低位补0, 高位合并 }\end{array}\right.$ $\rightarrow$ 看作“无符号数”的算术移位

⑤循环移位

![](images/p01_77b418df39ede0d01dd6b6a6767a9245d095f02cc4d7c59ef5a3183a80056289.jpg)

2. 定点数的加减运算

①原码的加法运算

正+正→绝对值做加法，后果为正？可能溢出

负+负→绝对值做加法,结果为负

正+欠→绝对值大的减绝对值小的,有号同绝对值大的

负+正→绝对值大的减绝对值小的,有号同绝对值大的

②原码的减法运算：“减数”符号取反,转变均为加法

正一负→正+正 灵-正→负+负

正一正→正+负 负一负→负+正

③补码的加减运算:符号位参与运算

eg: A=15 B=-24. 求 $[A+B]$ 补和 $[A-B]$ 补

$$
A = 1 5 = (1 1 1 1) _ {2} \rightarrow [ A ] \mathrm{原} = 0. 0 0 0 1 1 1 1 \rightarrow [ A ] \mathrm{补} = 0, 0 0 0 1 1 1
$$

$$
B = - 2 4 = (1 1 0 0 0) _ {2} \rightarrow [ B ] \mathrm{原} = 1. 0 0 1 1 0 0 0 \rightarrow [ B ] _ {\mathrm{补}} = 1, 1 1 0 1 0 0 0
$$

$$
[ A + B ] _ {\mathrm{补}} = [ A ] _ {\mathrm{补}} + [ B ] _ {\mathrm{补}} = 0. 0 0 0 1 1 1 1 + 1. 1 1 0 1 0 0 0 = 1. 1 1 1 0 1 1 1
$$

$$
[ A - B ] _ {\mathrm{补}} = [ A ] _ {\mathrm{补}} + [ - B ] _ {\mathrm{补}} = 0. 0 0 0 1 1 1 1 + 0. 0 0 1 1 0 0 0 = 0. 0 1 0 0 1 1 1
$$

④溢出判断

只有“正+正”才会上溢——正+正=负

只有“负+负”才会下溢——负+负=正

方法一：采用一位符号位

A符号为As. B符号为Bs, 运算结果符号为Ss. 则溢出逻辑表达式为

$V = A_s B_s \overline{S}_s + \overline{A}_s \overline{B}_s S_s \quad s \quad V = 0$ ,无溢出

$v = 1$ ，有溢出

与: $ABC$ 即 $A$ 与 $B$ 与 $C\{A, B, C \text{ 均有 }\} 时, ABC$ 有 1

A, B, C中有1个或多个为0，则ABC为0

或: $A + B + C$ 即 $A$ 或 $B$ 或 $C$ $\{A, B, C\}$ 为 $0$ 时, $A + B + C$ 才为 $0$

$\left| {A,B,C\text{ 有}}\right|$ 个或多个为1,则 $A + B + C$ 为1

非：A 即 A 非 $\{A=0 \Rightarrow A=1\}$

$$
A = 1 \Rightarrow \overline {{A}} = 0
$$

方法二：采用一位符号位，根据数据位进位判断溢出

符号位的进位 ${C}_{s}$ 数值位的进位 ${C}_{1}$

![](images/p01_9f8b6c16ac0d08c3316e8e4a4b6569339fd070c278f619528ddc36e51a671128.jpg)

即： $C_{s}$ 和 $C_{1}$ 不同时有溢出 $\Longleftrightarrow V = C_{s} \oplus C_{1}$ $\xi V = 0$ ，无溢出

异或：⊕处理“不同”的逻辑符号

$V = 1$ ，有溢出

$\rightarrow$ 不同为1,相同为0

方法三：采用双符号位：正数：00 负数：11

运算结果{01.上溢

10, 下溢

记两个符号位为 $S_{s1}S_{s2}$ ，则 $V=S_{s1}\oplus S_{s2}\left\{\begin{array}{l}V=0,\\V=1,\end{array}\right.$ 无溢出

## 3. 定点数原码乘法运算

原码一位乘法：符号位单独处理⊕，数值位取绝对值进行乘法运算

eg:设机器字 $k{n} + 1 = 5$ 位, $\left\lbrack  x\right\rbrack  \mathrm{原} = {1.1101},\left\lbrack  y\right\rbrack  \mathrm{原} = {0.1011}$ ,采用原写一位乘法求 $x \cdot  y$ 连接方程 $\Rightarrow  \left\lbrack  {{1 \times  }1}\right\rbrack  \mathrm{原} = {00.1101}\;\left\lbrack  {y\mid  }\right\rbrack  \mathrm{原} = {00.1011}$

先加法画构位,重复n次

<table><tr><td>高位部分积</td><td>低位部分积/来数</td><td></td></tr><tr><td>00.0000</td><td>1011 丢失位</td><td></td></tr><tr><td>+|x| 00.1101</td><td></td><td> $C_{4}=1$  则 +|x|</td></tr><tr><td>00.1101</td><td></td><td></td></tr><tr><td>右移 00.0110</td><td>11011</td><td>右移,高位补0</td></tr><tr><td>+|x| 00.1101</td><td></td><td> $C_{4}=1$  则 +|x|</td></tr><tr><td>01.0011</td><td></td><td></td></tr><tr><td>右移 00.1001</td><td>111011</td><td>右移,高位补0</td></tr><tr><td>+0 00.0000</td><td></td><td> $C_{4}=0$  则 +0</td></tr><tr><td>00.1001</td><td></td><td></td></tr><tr><td>右移 00.0100</td><td>1111011</td><td>右移高位补0</td></tr><tr><td>+|x| 00.1101</td><td></td><td> $C_{4}=1$  则 +|x|</td></tr><tr><td>01.0001</td><td></td><td></td></tr><tr><td>右移 00.1000</td><td>11111011</td><td>右移,高位补0</td></tr><tr><td colspan="3">结果的绝对值</td></tr></table>

符号位： $1 \oplus 0 = 1$ 则 $x \cdot y = -0.1000111$

## 4. 补码的乘法运算

补码一位乘法:进行n轮加法、移位,最后再多来一次加法

{辅助位-MQ中最低位=1,(ACC)+[X]补}

辅助位初始为0,每次右移会

辅助位-MQ中最低位=0,(Acc)+0

使MQ的最低位顶替辅助位

辅助位-MQ中最低位=-1， $(ACC)+[-X]$ 补

符号位参与运算,每次格位是“补码的算术右移”

eg: 设机器字长为5位, $x = -0.1101$ , $y = +0.1011$ , 采用 Booth 等法求 $x \cdot y$

$\left\lbrack  x\right\rbrack  \text{补} = {1.0011}\;\left\lbrack  {-x}\right\rbrack  \text{补} = {0.1101}\;\left\lbrack  y\right\rbrack  \text{补} = {0.1011}$

正补0,负补1

高位部分积

低位部分积乘数

0 去失位
→ 辅助位

$$
Y _ {4} Y _ {5} = 1 0, Y _ {5} - Y _ {4} = - 1, + [ - x ]
$$

$$
1 0. 1 0 \underline {{1}} \underline {{1}} 0
$$

$$
\gamma_ {4} \gamma_ {5} = 1 1, \gamma_ {5} - \gamma_ {4} = 0, + 0
$$

$$
0. 1 0 1 0 \vdots 1 1 0
$$

$$
Y _ {4} Y _ {5} = 0, Y _ {5} - Y _ {4} = 1, + [ X ] \mathrm{补}
$$

$$
0 0 1 0. 1 \vdots 0 1 1 0
$$

$$
Y _ {4} Y _ {5} = 1 0, Y _ {5} - Y _ {4} = - 1, + [ - X ] k _ {1}
$$

$$
Y _ {4} Y _ {5} = 0, Y _ {5} - Y _ {4} = 1. + [ X ] x
$$

$$
[ x \cdot y ] _ {\mathrm{补}} = 1 1. 0 1 1 1 0 0 0 1 \longrightarrow x \cdot y = - 0. 1 0 0 0 1 1 1 1
$$

## 5. 定点数原码除法运算

恢复余数法: 符号单独处理, 符号值 = $x_{s} \oplus y_{s}$ 数值位取绝对值进行除法计算

eg: 设机器字长为5位, $x = {0.1011},y = {0.1101}$ ,采用原码恢复余数法求 $x \mid  y$

$$
\vert x \vert = 0. 1 0 1 \vert y \vert = 0. 1 1 0 \vert [ | y | ] _ {\mathrm{补}} = 0. 1 1 0 \vert [ - | y | ] _ {\mathrm{补}} = 1. 0 0 1
$$

被陈权

商

$$
x _ {s} \oplus y _ {s} = 0 \oplus 0 = 0
$$

<table><tr><td></td><td>1.1110</td><td rowspan="8">余数内正,有1不用恢复余数01</td></tr><tr><td>+[|y|]补</td><td>0.1101</td></tr><tr><td></td><td>0.1011</td></tr><tr><td>左移</td><td>1.0110</td></tr><tr><td>+[-|y|]*补</td><td>1.0011</td></tr><tr><td></td><td>0.1001</td></tr><tr><td>左移</td><td>1.0010</td></tr><tr><td>+[|y|]*补</td><td>1.0011</td></tr><tr><td></td><td>0.0101</td><td rowspan="3">有1 011</td></tr><tr><td>左移</td><td>0.1010</td></tr><tr><td>+[-|y|]*补</td><td>1.0011</td></tr><tr><td></td><td>1.1101</td><td rowspan="5">余数内负,有0恢复余数0110</td></tr><tr><td>+[|y|]*补</td><td>0.1101</td></tr><tr><td></td><td>1.1010</td></tr><tr><td>左移</td><td>1.0100</td></tr><tr><td>+[|y|]*补</td><td>1.0011</td></tr><tr><td></td><td>0.0111</td><td>有1 01101</td></tr></table>

![](images/p01_8c7197f2bd4f002963820867b5b1e3249692154b54a30264552d03a328efbac8.jpg)

$$
x / y = + 0. 1 1 0 1
$$

$$
0. 0 1 1 1 \times 2 ^ {- 4}
$$

加减交替法(不恢复余数法): 若余数内负, 则可直接向 0 , 并让余数左移 1 位, 加上
|余数|

eg: 设机器字长为5位, $x = {0.1011},y = {0.1101}$ ,采用原码加减交替法求 $x \mid  y$

$$
x / y = + 0. 1 1 0 1
$$

$$
0. 0 1 1 1 \times 2 ^ {- 4}
$$

石最后一步,余数内负,带向0,并+[y]补得到正确系数

![](images/p01_d23c3b4a94ed2cfe39350398766d5fa5e2457deb97eb0db817a709331ed2911b.jpg)

<table><tr><td></td><td>被除数/余数</td><td>商</td><td></td></tr><tr><td></td><td>00.1000</td><td></td><td></td></tr><tr><td>+[y]补</td><td>11.0101</td><td></td><td rowspan="2">被除数和除数同号,则被除数一除数异号,则被除数+除数</td></tr><tr><td></td><td>11.1101</td><td>1</td></tr><tr><td>左移</td><td>11.1010</td><td></td><td rowspan="2">余数和除数同号,商1,余数左移1位,减除数</td></tr><tr><td>+[y]补</td><td>00.1011</td><td></td></tr><tr><td></td><td>00.0101</td><td>10</td><td rowspan="2">余数和除数并号,商0,余数左移1位,加除数</td></tr><tr><td>左移</td><td>00.1010</td><td></td></tr><tr><td>+[y]补</td><td>11.0101</td><td></td><td>重复n次</td></tr><tr><td></td><td>11.1111</td><td>101</td><td></td></tr><tr><td>左移</td><td>11.1110</td><td></td><td>[x|y]补=1.0101 余:0.0111×24</td></tr><tr><td>+[y]补</td><td>00.1011</td><td></td><td></td></tr><tr><td></td><td>00.1001</td><td>1010</td><td></td></tr><tr><td>左移</td><td>01.0010</td><td></td><td></td></tr><tr><td>+[y]补</td><td>11.0101</td><td></td><td></td></tr><tr><td></td><td>00.0111</td><td colspan="2">1010[→未位角恒置]</td></tr></table>

## 6. 补码的除法运算

加减交替法：符号位参与运算，采用双符号位。

eg: 设机器字长为5位, $x = +0.1000$ , $y = -0.1011$ , 采用补码加减交替法求 $x \mid y$

<table><tr><td rowspan="2">除法类型</td><td rowspan="2">符号位参与运算</td><td rowspan="2">加减次数</td><td colspan="2">移位</td><td rowspan="2">上商、加减原则</td><td rowspan="2">说明</td></tr><tr><td>方向</td><td>次数</td></tr><tr><td>原码加减交替法</td><td>否</td><td>N+1或N+2</td><td>左</td><td>N</td><td>余数的正负</td><td>若最终余数为负,需恢复余数</td></tr><tr><td>补码加减交替法</td><td>是</td><td>N+1</td><td>左</td><td>N</td><td>余数和除数是否同号</td><td>商末位恒置1</td></tr></table>

## 7. 数据的存储和排列

①大小筛模式：最高有效字节
01234567H
//最低有效字节

<table><tr><td></td><td>0800H</td><td>0801H</td><td>0802H</td><td>0803H</td><td></td></tr><tr><td>大端:</td><td>...</td><td>01H</td><td>23H</td><td>45H</td><td>67H</td></tr><tr><td rowspan="2">小端:</td><td>...</td><td>0800H</td><td>0801H</td><td>0802H</td><td>0803H</td></tr><tr><td>...</td><td>67H</td><td>45H</td><td>23H</td><td>01H</td></tr></table>

→最高有效字节存在低地址部分
最低有效字节存在高地址部分

② 边界对齐：

<table><tr><td>字节1</td><td>字节2</td><td>字节3</td><td>填充</td></tr><tr><td colspan="2">半字1</td><td colspan="2">半字2</td></tr><tr><td colspan="2">半字3</td><td colspan="2">填充</td></tr><tr><td colspan="4">字1</td></tr></table>

图 2.10 边界对齐方式

访问一个字/半字都只需一次访存

<table><tr><td>字节1</td><td>字节2</td><td>字节3</td><td>半字1-1</td></tr><tr><td>半字1-2</td><td colspan="2">半字2</td><td>半字3-1</td></tr><tr><td>半字3-2</td><td colspan="3">字1-1</td></tr><tr><td>字1-2</td><td colspan="3"></td></tr></table>

图2.11 边界不对齐方式

访问一个字/半字可能要两次访存

# Part Ⅲ浮点数的表示和运算

## 1.浮点数的表示

![](images/p01_e2be24379ffa1cceaa367b88e31332a7515338c4d58d26b15dfddd5411a47eac.jpg)

所有阶码数值部分数值尾数的数值部分阶码反映浮点数的表示范围及小数点的实际位置尾数反映浮点数的精度

$$
\Rightarrow e g: + 3. 0 2 6 \times 1 0 ^ {1 1} \Longrightarrow + 1 1 + 3. 0 2 6
$$

阶码:常用补码或移码表示的定点整数

尾数:常用原码或补码表示的定点小数

浮点数真值: $N = \frac{r^{E} \times M}{r^{E}}$ , 阶码的底, 通常取 2

尾数给出一个小数，阶码指明了小数点要向前/后移几位

eg: 阶码.尾数均用补码表示,求a,b真值

$$
\begin{array}{l l} {a = \underbrace {0 . 0 1} _ {+ 1}; \underbrace {1 . 1 0 0 1} _ {1. 1 0 0 1} \xrightarrow {\text {原}} 1. 0 1 1 1 \to - (2 ^ {- 2} + 2 ^ {- 3} + 2 ^ {- 4})} & {b = \underbrace {0 . 1 0} _ {+ 2}; \underbrace {0 . 0 1 0 0 1} _ {+ (2 ^ {- 2} + 2 ^ {- 5})}} \\ {\implies a = 2 ^ {1} \times (- 0. 0 1 1 1) = - 0. 1 1 1} & {\implies b = 2 ^ {2} \times (+ 0. 0 1 0 0 1) = + 1. 0 0 1} \end{array}
$$

## 浮点数尾数的规格化：

$$
e q: b = 0, \vert 0; 0. 0 \vert 0 0 \vert \implies \boxed {0} \boxed {1} \boxed {0} \boxed {0} \boxed {0} \boxed {1} \boxed {0} \boxed {0}
$$

$\Rightarrow  {01001001}$ 尾数算术左移1位,阶码减1,直到尾数最高位是有效值

规格化浮点数: 规走尾数的最高数值位必须是一个有效值

左规:尾数异术左移1位,阶码减1

右规:尾数算术右移1位,阶码加1→当浮点数运算结果尾数出现溢出(01/10)

$$
= 2 ^ {3} \times 0 0. 1 0 1 0
$$

溢出，进行右规

## 规格化浮点数特点：

用原码表示的尾数进行规范化s正数:0.1×…x 最大:0.11…1 最小:0.10…0

$$
\Longrightarrow \mathrm{范围}: \frac {1}{2} \leq M \leq (1 - 2 ^ {- n})
$$

负数: 1.1×…× 最大: 1.10…0 最小: 1.1…1
⇒ 范围: $-(1-2^{-n}) \leq M \leq -\frac{1}{2}$

用补码表示的尾数进行规格化证数:同原码

负数: 1.0x…x 最大: 1.01…1 最小: 1.00…0
⇒ 范围: -1 ≤ M ≤ - (½ + 2 $^{-n}$ )

## 2.浮点数标准IEEE754

移码二具值+偏置值 $(2^{n-1})$

→eg:真值:-127=-1111111B $\Longrightarrow$ 移码 = -1111111 + 10000000 = 00000001
偏置值也可以取其他值 $\Longrightarrow 2^{n-1}-1$

<table><tr><td rowspan="2">类型</td><td rowspan="2">数符</td><td rowspan="2">阶码</td><td rowspan="2">尾数数值</td><td rowspan="2">总位数</td><td colspan="2">偏置值</td></tr><tr><td>十六进制</td><td>十进制</td></tr><tr><td>短浮点数</td><td>1</td><td>8</td><td>23</td><td>32</td><td>7FH</td><td>127</td></tr><tr><td>长浮点数</td><td>1</td><td>11</td><td>52</td><td>64</td><td>3FFH</td><td>1023</td></tr><tr><td>临时浮点数</td><td>1</td><td>15</td><td>64</td><td>80</td><td>3FFFH</td><td>16383</td></tr></table>

$$
\begin{array}{l} \text {   :   } (- 1) ^ {s} \times 1. M \times 2 ^ {E - 1 2 7} \\ (- 1) ^ {s} \times 1. M \times 2 ^ {E - 1 0 2 3} \end{array}
$$

eg: 将 + 进制数 - 0.75 转换归 IEEE 754 的单精度浮点数格式

$$
(- 0. 7 5) _ {1 0} = (- 0. 1 1) _ {2} = (- 1. 1) _ {2} \times 2 ^ {- 1}
$$

$\Rightarrow$ 数符=1,尾数部分: $100\cdots$ 阶码具值=-1 $\Rightarrow$ �数码: $-1+1\vert\vert\vert\vert\vert\vert=0\vert\vert\vert\vert\vert\vert$

IEEE 754单精度浮点数 COAO 0000H 的值是多少

$\Rightarrow$ 数符=1=次数 尾数: 1.010...0 = 1.25

$$
| 0 0 0 0 0 0 | - 1 1 1 1 1 1 1 = 1 2 9 - 1 2 7 = 2
$$

$\Rightarrow$ 真值: $-1.25 \times 2^{2} = -5.0$

IEEE754单精度浮点型s最小绝对值:尾数全0,阶码:-126,对应真值为 $(1.0)_2 \times 2^{126}$ 最大绝对值:尾数全1,阶码:+127,对应真值为 $(1.1...1)_2 \times 2^{127}$

<table><tr><td>格式</td><td>规格化的最小绝对值</td><td>规格化的最大绝对值</td></tr><tr><td>单精度</td><td> $E=1, M=0: 1.0 \times 2^{1-127} = 2^{-126}$ </td><td> $E=254, M=.11...1: 1.11...1 \times 2^{254-127} = 2^{127} \times (2-2^{-23})$ </td></tr><tr><td>双精度</td><td> $E=1, M=0: 1.0 \times 2^{1-1023} = 2^{-1022}$ </td><td> $E=2046, M=.11...1: 1.11...1 \times 2^{2046-1023} = 2^{1023} \times (2-2^{-52})$ </td></tr></table>

## 3.浮点数的加减运算

步骤：①对阶：阶数小——>阶数大、小阶向大所有并

②尾数加减

③规格化

④舍入

⑤判溢出

$$
x = - 1 0 1 \times 2 ^ {- 5} = - 0. 1 0 1 \times 2 ^ {- 8} = - 0. 1 0 1 \times 2 ^ {- 1 0 1} \Longrightarrow 1 1, 0 1 1, 1 1. 0 1 1 0 0 0 0 0 0
$$

$$
Y = + 1 1 1 0 1 1 \times 2 ^ {- 1 0} = + 0. 1 1 1 0 1 1 \times 2 ^ {- 4} = + 0. 1 1 1 0 1 1 \times 2 ^ {- 1 0 0} \Longrightarrow 1 1, 1 0 0, 0 0, 1 1 1 0 1 1 0 0 0
$$

①对价：求价差： $[\Delta E]_{A}=11011-11100=11011+00100=11111\rightarrow\Delta E=-1$

$$
x = - 0. 0 1 0 1 \times 2 ^ {- 1 0 0}
$$

②尾数加减: -Y = 11.100, 11,000 | 0 | 000 $\Longrightarrow X - Y = X + (-Y) : 11101100000$ + 11000 | 0 | 000

1011000 | 000

③规格化: $x - y = 11, 100, 10, 110001000$ 底数右移 $\frac{原数右移}{原数+1} \rightarrow 11, 101, 11, 011000100$

④舍入：无舍入

⑤溢出:无溢出,结果真值为 $2^{-3} \times (-0.1001111)_{2}$

→“0”含“1”入法{尾数右移时,被移去的最高数值位为0,则舍去

尾数右移时,被移去的最高数值位为1,则尾数的末位加1

→可能会使尾数又溢出,此时需要再做一次右规

恒置“1”法:不论去掉的是0/1,即使右移后的尾数末位恒置“1”

强制类型转换: char → int → long → double
float → double
{int → float: 可能会损失精度
float → int: 可能会溢出, 也可能损失精度

Part 工存储器根无述

1. 存储器的层次化结构

![](images/p01_f30c1a560a233df66f5eb168a6e993af20fe20bf15aca397b05be7820e7d4cd3.jpg)

→硬件+操作系统

解决主存与CPU速度不匹配

解决容量不够问题

![](images/p01_6f22bf41d484b258b5efb58d43e0ffc93c4cd810e6005786047198340ffb6eed.jpg)

速度

容量 价格

外存←

2. 存储器的分类

按层次

\$高速缓存Cache

可直接被cpu读写

主存、内存

辅存、外存

按存储介质

以半导体器件存储信息:半导体存储器(主存、Cache)

以磁性材料存储信息:磁表面存储器(磁盘、磁带)

以光介质存储信息: 光存储器

按存取方式

SH道机存取存储器RAM

顺序存取存储器SAM

串行访问存储器：读取某个存储单元时

直接存取存储器DAM

间与存储单元物理位置有关

$\rightarrow$ 既有随机存储特性,又有顺序存取特性

相关存储器CAM: 按内容检索到存储位置进行读写

eg: 快表

按信息可更改性

读与存储器：Cache、内存、磁盘

只读存储器ROM

按信息可保存性

易失性存储器:主存.Cache

非易失性存储器:磁盘、九盘

破坏性使出：DRAM

非破坏性读出：SRAM、磁盘、光盘

3.存储器的性能指标

$$
\mathrm{存储容量} = \mathrm{存储字数} \times \mathrm{存储字长}
$$

单位成本二总成本/总容量

$$
\mathrm{存储速度:数据传输率} = \mathrm{数据亮度/存储周期}
$$

$$
\begin{array}{c} (存 偏 字 长) \\ 存 取 时 间 + 恢 多 时 间 \end{array}
$$

主字符串=数据传输率 单位:字/秒、字节/秒、位/秒

# Part II 主存储器

## 1. 主存储器的基本组成

基本的半导体元件及原理：

![](images/p01_e84bbeef3ed64b473c0749424016b8d310650cdd48221f72431da816607c234e.jpg)

存储芯片的基本原理：

![](images/p01_41dc074f80f309aa96f71024a7725470c97205a400111c7a17586900bebd75eb.jpg)

![](images/p01_3edb3c2c0cac38bdf65fc62a2662f995560bc005ad7e0c6dee1cfb6ce901b73c.jpg)

寻址: eg=总容量|KB $\Rightarrow$ 拨字节寻址:1K个单元

括字寻址：256个单元

摇牛字寻址: 512个单元

拉双字寻址: 128个单元

2.SRAM和DRAM

<table><tr><td>类型特点</td><td>SRAM(静态RAM)</td><td>DRAM(动态RAM)</td></tr><tr><td>存储信息</td><td>触发器</td><td>电容</td></tr><tr><td>破坏性读出</td><td>非</td><td>是</td></tr><tr><td>读出后需要重写?(再生)</td><td>不用</td><td>需要</td></tr><tr><td>运行速度</td><td>快</td><td>慢</td></tr><tr><td>集成度</td><td>低</td><td>高</td></tr><tr><td>发热量</td><td>大</td><td>小</td></tr><tr><td>存储成本</td><td>高</td><td>低</td></tr><tr><td>易失/非易失性存储器?</td><td>易失(断电后信息消失)</td><td>易失(断电后信息消失)</td></tr><tr><td>需要“刷新”?</td><td>不需要</td><td>需要</td></tr><tr><td>送行列地址</td><td>同时送</td><td>分两次送</td></tr><tr><td></td><td>常用作Cache</td><td>常用作主存</td></tr></table>

DRAM 地址线复用技术: 地址线减半  
![](images/p01_3e936493baeb94b0744787eb53b499269e47378a4b01ff29270470fae0d9e22f.jpg)  
行、列地址分两次送，可使地址线更少，芯片引脚更少

## 3.只读存储器ROM

NROM掩模式只读存储器：在生产过程中直接写入信息，不可至写

→可靠性高、灵活性差、生产周期长、只适合批量生产

PROM可编程只读存储器:用户可用专门的PROM写入器写入信息,写一次性就不可更改EPROM可擦除可编程只读存储器:允许用户写入信息,之后用某种方法擦除数据可进行多次重写

Flash Memory 闪速存储器: 断电后也能保存信息, 可进行多次快速擦除重写
SSD固态硬盘: 可进行多次快速擦除重写

4. 双端口RAM和多模块存储器

①双端口RAM：

![](images/p01_b63b7b304422b9ee407ee4e0c17bbd2863c00f281db0c2a05d0a4a97db3c94ef.jpg)

需要有两组完全独立的数据线、地址线、控制线

②多体并行存储器 $\left\{\begin{array}{l} 高位交叉偏址  \\  低位交叉偏址 \end{array}\right.$

高位交叉偏趾：

![](images/p01_93b09fa132249cd13f9c7740b1a3572b371f94e65ef0936fb22f84854ec5ba48.jpg)

## 低位交叉编址：

![](images/p01_104ea55dbecedd8aec8b597a243af6145ea5321bd3658289b486ee6b794fb096.jpg)

![](images/p01_5857147d31f70e23456a2bf4bb8fb7a16b1640502c376c83f34cf5acc2aad117.jpg)

![](images/p01_09970248099a6e4706e440e00dec32aa5be3dcd54cb23eaf1f34855111991791.jpg)

连续取n个存储字,耗时 $T+(n-1)r$ 存取周期为T，存取时间内r，扫使流水线不间断，应保证模块数 $m\geq T/r$ 存取周期为T，总线传输周期为r，扫使流水线不间断，应保证模块数 $m\geq T/r$ 如果给走一个地址X，如何确定它离于第几个存储体？

①地址x→二进制，根据体号判断
②xm

③单体多字存储器：

<table><tr><td>1个字</td><td>1个字</td><td>1个字</td><td>1个字</td></tr><tr><td></td><td></td><td></td><td></td></tr><tr><td colspan="4">:</td></tr><tr><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td></tr></table>

→每个存储单元有m个字
总线亮度也为m个字
一次并行读出m个字
每次只能同时取m个字,不能单独取某个字
指令和数据在主存内必须是连续存放的

8片 8k×1位的存储芯片 $\Longrightarrow$ 8k×8位的存储器

# PartⅢ主存储器与CPU的连接

## 1. 存储芯片的输入输出信号

![](images/p01_d07a90954f10a43957886a27d0605d545775963b7363776ec7db187501c4fddf.jpg)

2. 增加主存的存储字长一位扩展

![](images/p01_0e2876d282ea339d51cac5a796c423ffd18b18db27df6095a8386059192b4577.jpg)

3. 增加主存的存偶字数一字扩展

![](images/p01_f1581638fe05b733ef7f593692efb54f6387901d35c62aa8ffff2d1358a725c2.jpg)  
→线选法
A4Al3只能内01/10
n和线→n个选N信号

地址:01XXXXXXXX

最低地址: 010 0000 0000 0000

最高地址: 0111111111111

→地址:10x xxxx xxxx xxxx

最低:1000000000000000

最高: 1011111111111

![](images/p01_c3e142aabbc2a0857cf23e8f0aaa2d40013c4389bca64795fbcf70196aa5d231.jpg)

→ 片选法
n条线 → 2个选片传号

地址: 1XXXXXXXXXXXXX

最低: 10000000000000

→地址:0xxxxxxxxxxxxxx

最高：|||||||||||||

最低:0000 0000 000000

最高：|||||||||||||||

![](images/p01_f1a359e7cce05babc509102495c278c1b0c883fa94eba4c56e7fb0db58ec79e5.jpg)

<table><tr><td>线选法</td><td>译码片选法</td></tr><tr><td>n条线→n个选片信号</td><td>n条线→2^n个选片信号</td></tr><tr><td>电路简单</td><td>电路复杂</td></tr><tr><td>地址空间不连续</td><td>地址空间可连续</td></tr></table>

## 4. 主存容量扩展一字位同时扩展

![](images/p01_50525ed3997021c9c901ef4cb6b50920f024e33816b9246bb20057b2f6f21ad6.jpg)

# Part 4 外部存储器

## 1. 磁盘存储器

优点：存储容量大、位价低

记录介质可以重复使用

记录信息可以长期保存而不丢失,甚至可以脱机存档

非破坏性读出，读出时不需要再生

缺点，\$存取速度慢

机械结构复杂

对工作环境要求高

组成：

① 存储区域

一块硬盘含有若干个记录面，每个记录面划分为若干条磁道，而每条磁道又划分为若干个扇区，扇区（也称块）是磁盘读写的最小单位，也就是说磁盘按块存取。

磁头数（Heads）即记录面数，表示硬盘总共有多少个磁头，磁头用于读取/写入盘片上记录面的信息，一个记录面对应一个磁头。

柱面数（Cylinders）表示硬盘每一面盘片上有多少条磁道。在一个盘组中，不同记录面的相同编号（位置）的诸磁道构成一个圆柱面。

扇区数（Sectors）表示每一条磁道上有多少个扇区。

![](images/p01_47b8e5423fd08da295b697f87f8986a0468b38c9b66d185691a0381f33017d03.jpg)

② 硬盘存储器

硬盘存储器由磁盘驱动器、磁盘控制器和盘片组成。

磁盘驱动器：核心部件是磁头组件和盘片组件，温彻斯特盘是一种可移动头固定盘片的硬盘存储器。  
磁盘控制器：是硬盘存储器和主机的接口，主流的标准有IDE、SCSI、SATA等。

性能指标容量非格式化:磁表面可利用的磁化单元总数

格式化: 按某种特定的记录格式所能存储信息的总量

记录密度

道密度:沿半径方向单位长度上的磁道数

位密度: 磁道单位长度上能记录的二进制代码位数

面密度: 位密度×道密度

越内侧的磁道,位越坡越大

平均存取时间=寻道时间+旋转延迟时间+传输时间

移动到目的磁道

磁头定位南区

传输数据时间

数据传输率: 磁盘转数为r/秒, 每条磁道容量为N个字节, 则数据传输率=r/N

磁盘地址：驱动器号 柱面(磁道)号 星面号 闸区号

工作过程: 寻址 → 读盘 → 写盘

$\rightarrow$ 读写操作是串行的, 不可在同一时刻既读又写

## 2. 磁盘阵列

RAID廉价冗余磁盘阵列: 将多个独立的物理磁盘组成一个独立的逻辑盘, 数据在物理盘上分割交叉存储、并行访问, 具有更好的存储性能、可靠性、安全性

![](images/p01_23afe077415ca4073ba3e272ee2946f8b115d3e644ecf3a16eff2faaa49c5fd9.jpg)

RAID3:位交叉奇偶校验的磁盘阵列

RAID4: 块交叉奇偶校验的磁盘阵列

RAID5: 无独立校验的奇偶校验磁盘阵列

## 3.固态硬盘SSD

![](images/p01_759b37baca0ef27ccf8e12580db9105873cd5818a807e9b8131383cfa9babdde.jpg)

## 1. Cache的基本原理

## Part 5 高速缓冲存储器

![](images/p01_00074d9ad68cc43ff6aa53f7185f1a52fabb924fa07d465267a404db525e8451.jpg)

## 数组元素:顺序执行的程序代码

局部性原理 $S$ 空间局部性: 在最近的未来要用列的信息, 很有可能与现在正在使

用的信息在存储空间上是邻近的时间局即性:在最近的未来要用到的信息,很可能是现在正在用到的信息

> 循环结构的指令代码

→基于局部性原理,可以把CPU目前访问的地址“周围”的部分数据放到Cache中

性能分析: 设 tc 内访问一次 Cache 所带时间, tm 内访问一次主存所需时间

命中率 $H: \mathrm{CPU}$ 让访问的信息已在 Cache 中的比率

缺失率 $M = 1 - H$

对Cache-主存系统的平均访问时间 $t = H \cdot  {tc} + \left( {1 - H}\right) \left( {{tc} + {tm}}\right)$

先访问 Cache. 若 Cache 未命中再访问主存

或 $t = {Htc} + \left( {1 - H}\right) {tm} \rightarrow$ 同时访问 Cache 和主存,若 Cache 命中,立即停止

Cache块号  
![](images/p01_ba404a3ad1132976ebb2f5fb0e43b78fac4d01c431c9279082f73cb148c4bbde.jpg)

![](images/p01_f53eed843485ad6fb005c5f509ed81b0d13535007cedf036cd97016fbf8a174d.jpg)

将主存的存储空间“分块”，主存和Cache之间以“块”为单位进行数据交换

$\Rightarrow$ 主存: $4M = 2^{22}$ 一块: $1KB = 2^{10}B$

主存分块数: $4M/1K = 2^{12} = 4096$ 块

则主存地址：块号(12位) 块内地址(10位)

![](images/p01_065d6e95315994573fec36b1831b62e346fe1134b06f24f45949b03f373e0f7e.jpg)

2. Cache和主存的映射方式

标记: Cache块对应主存哪一块的副本

有效位: Cade块中的信息是否有效

![](images/p01_8a353fa2be9288b51dde368af673fc56dc5d200cc9f7fd6b09aed12c8f5e75f0.jpg)

![](images/p01_5a4dab659cf73782b3afdf508e800a565b6a961cd96aed3772db480f32ed2666.jpg)

${256M} = {2}^{28} \Rightarrow$ 主有地址 28 位

①全相联映射

假设某计算机的主存地址空间为256MB，按字节编址，其数据Cache中有8个Cache行，行长为64B

即为Cache块，与主存块大小相等

$$
\Longrightarrow 2 ^ {2 8} / 6 4 = 2 ^ {2 8} / 2 ^ {6} = 2 ^ {2 2} \mathrm{块} \Longrightarrow
$$

<table><tr><td>主存块号</td><td>块内地址</td></tr><tr><td>22位</td><td>6位</td></tr></table>

![](images/p01_fe095fcf8f112dbdc97e0ac1d42a01303b26452af3be6ae525ee66666708a895.jpg)

内存过程:主存地址前22位,对比Cache中所有块的标记

若标记匹配且有效位=1,则Cache命中,访问块内地址所对应的单元

若未命中或有效位为0，则正常访问主存

② 直接映射: 主存块在 Cache 中的位置 = 主存块号 % Cache 总块数

<table><tr><td>有效位</td><td>标记(22位)</td><td>Cache</td><td>块号</td><td>主存</td><td>每住存块的地址范围</td></tr><tr><td>1</td><td>0...00000</td><td></td><td>0</td><td></td><td>0...00000000000~0...00001</td></tr><tr><td>0</td><td></td><td>1</td><td>1</td><td></td><td>0...00010000000~0...00011</td></tr><tr><td>0</td><td></td><td>2</td><td>2</td><td></td><td>0...00100000000~0...00101</td></tr><tr><td>0</td><td></td><td>3</td><td>3</td><td></td><td>0...00110000000~0...00111</td></tr><tr><td>0</td><td></td><td>4</td><td></td><td>:</td><td></td></tr><tr><td>0</td><td></td><td>5</td><td></td><td>:</td><td></td></tr><tr><td>0</td><td></td><td>6</td><td> $2^{22}-3$ </td><td></td><td>1...11010000000~1...11011</td></tr></table>

![](images/p01_e42b2a56c6005305c277dc75c49c60a9b13c1e1ec959c3467962515e83037c28.jpg)

<table><tr><td>有效位</td><td>(22位)标记</td></tr><tr><td>0</td><td></td></tr><tr><td>0</td><td></td></tr><tr><td>0</td><td></td></tr><tr><td>0</td><td></td></tr><tr><td>0</td><td></td></tr></table>

![](images/p01_cb47232202b2ac6442135bf54f2d719ecc30cc93d624884731c1b33a9e74bbfc.jpg)

若Cache总块数= $2^{n}$ 则主存块号末尾n位直接反映它在Cache中

的位置

其余位用作标记

m个

<table><tr><td colspan="2">主仔块号</td><td>块内地址</td></tr><tr><td colspan="2">22位</td><td>6位</td></tr><tr><td>19位林记</td><td>3位竹号</td><td>6位块内地址</td></tr></table>

访存过程:根据主存块号的后n位确定Cache行

若主存块号的前 m-n 位与 Cache 标记匹配且有效位为 1，则命中访问对应块

若未命中或标记位为0,则正常访问主存

③组相联映射:所属分组=主存块号/分组数

![](images/p01_5583f5831b537f71f8129459a8efffb9b3ba3f391f1b764bbfed7d72cee11afc.jpg)

2段组相联映射-2块1组共4组

![](images/p01_7330cb70a7902fb27c2a616de4972fef592955d02bb6ad1b29e7929fd4342544.jpg)

仿存过程:根据主存状况后n位,确定阶离分组号右主存块号前m-n位与分组内某个标记匹配且有效位为1，则Cache命中，访问对应地址

若未命中或有效位内0，则访问主存

优缺点s全相联{Cache存储空间利用充分,命中率高}

查找“标记”最慢

直接{对于任何一个地址,反寄对比1个标记,速度最快

Cache存储空间利用不充分,命中率低。

组相联：综合效果最好

## 3. Cache 替换算法

①随机算法——若Cache已满，则随机选择一块进行替换访问 $\left\lbrack  {1,2,3,4,1,2,5,1,2,3,4,5}\right\rbrack$

<table><tr><td>访问主存块</td><td>1</td><td>2</td><td>3</td><td>4</td><td>1</td><td>2</td><td>5</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>Cache #0</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>4</td><td>4</td></tr><tr><td>Cache #1</td><td></td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td></tr><tr><td>Cache #2</td><td></td><td></td><td>3</td><td>3</td><td>3</td><td>3</td><td>5</td><td>5</td><td>5</td><td>5</td><td>5</td><td>5</td></tr><tr><td>Cache #3</td><td></td><td></td><td></td><td>4</td><td>4</td><td>4</td><td>4</td><td>4</td><td>4</td><td>3</td><td>3</td><td>3</td></tr><tr><td>Cache命中?</td><td>否</td><td>否</td><td>否</td><td>否</td><td>是</td><td>是</td><td>否</td><td>是</td><td>是</td><td>否</td><td>否</td><td>是</td></tr><tr><td>Cache替换?</td><td>否</td><td>否</td><td>否</td><td>否</td><td>否</td><td>否</td><td>是</td><td>否</td><td>否</td><td>是</td><td>是</td><td>否</td></tr></table>

实现简单,但完全没考虑、局部性原理,命中率低,实际效果很不稳定
②先进先出(FIFO)一若Cache已满,则替换最先被调入Cache的块

<table><tr><td>访问主存块</td><td>1</td><td>2</td><td>3</td><td>4</td><td>1</td><td>2</td><td>5</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>Cache #0</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>5</td><td>5</td><td>5</td><td>5</td><td>4</td><td>4</td></tr><tr><td>Cache #1</td><td></td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>1</td><td>1</td><td>1</td><td>1</td><td>5</td></tr><tr><td>Cache #2</td><td></td><td></td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>3</td><td>2</td><td>2</td><td>2</td><td>2</td></tr><tr><td>Cache #3</td><td></td><td></td><td></td><td>4</td><td>4</td><td>4</td><td>4</td><td>4</td><td>4</td><td>3</td><td>3</td><td>3</td></tr><tr><td>Cache命中?</td><td>否</td><td>否</td><td>否</td><td>否</td><td>是</td><td>是</td><td>否</td><td>否</td><td>否</td><td>否</td><td>否</td><td>否</td></tr><tr><td>Cache替换?</td><td>否</td><td>否</td><td>否</td><td>否</td><td>否</td><td>否</td><td>是</td><td>是</td><td>是</td><td>是</td><td>是</td><td>是</td></tr></table>

实现简单,依然没考虑、局部性原理

抖动:频繁的换入换出

③近期最少使用(LRV):为每个Cache块设置一个计数器,用于记录每个
Cache块已经有多久没被访问了.当Cache满后,
Cache块总数= $2^{n}$ ,计数器只需n位替换“计数器”最大的

<table><tr><td>计数器</td><td>访问主存块</td><td>1</td><td>2</td><td>3</td><td>4</td><td>1</td><td>2</td><td>5</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>0←3</td><td>Cache #0</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>5</td></tr><tr><td>3 2</td><td>Cache #1</td><td></td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td></tr><tr><td>1 0</td><td>Cache #2</td><td></td><td></td><td>3</td><td>3</td><td>3</td><td>3</td><td>5</td><td>5</td><td>5</td><td>5</td><td>4</td><td>4</td></tr><tr><td>2 1</td><td>Cache #3</td><td></td><td></td><td></td><td>4</td><td>4</td><td>4</td><td>4</td><td>4</td><td>4</td><td>3</td><td>3</td><td>3</td></tr><tr><td></td><td>Cache命中?</td><td>否</td><td>否</td><td>否</td><td>否</td><td>是</td><td>是</td><td>否</td><td>是</td><td>是</td><td>否</td><td>否</td><td>否</td></tr><tr><td></td><td>Cache替换?</td><td>否</td><td>否</td><td>否</td><td>否</td><td>否</td><td>否</td><td>是</td><td>否</td><td>否</td><td>是</td><td>是</td><td>是</td></tr></table>

命中时,所命中的行的计数器清零,比其低的计数器加1,其余不变未命中且还有空余行时,新装入的计数器置0,其余非空闲行全加1未命中且无空闲行时,计数器最大行的信息块被淘汰,新装入的块计数器置0,其余全加1

基于“局部性原理”，实际运行效果优秀，Cache命中率高

右频繁被访问的主存失数量>Cache 行数，则有可能发生“抖动”

④最不经常使用(LFU):为每个Cache块设置一个计数器,用于记录每个Cache块被访问过几次.当Cache满后,替换“计数器”最小的

<table><tr><td>计数器</td><td>访问主存块</td><td>1</td><td>2</td><td>3</td><td>4</td><td>1</td><td>2</td><td>5</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>2</td><td>Cache #0</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>2</td><td>Cache #1</td><td></td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td><td>2</td></tr><tr><td>0</td><td>Cache #2</td><td></td><td></td><td>3</td><td>3</td><td>3</td><td>3</td><td>5</td><td>5</td><td>5</td><td>3</td><td>3</td><td>5</td></tr><tr><td rowspan="3">1</td><td>Cache #3</td><td></td><td></td><td></td><td>4</td><td>4</td><td>4</td><td>4</td><td>4</td><td>4</td><td>4</td><td>4</td><td>4</td></tr><tr><td>Cache命中?</td><td>否</td><td>否</td><td>否</td><td>否</td><td>是</td><td>是</td><td>否</td><td>是</td><td>是</td><td>否</td><td>是</td><td>否</td></tr><tr><td>Cache替换?</td><td>否</td><td>否</td><td>否</td><td>否</td><td>否</td><td>否</td><td>是</td><td>否</td><td>否</td><td>是</td><td>否</td><td>是</td></tr></table>

新调入的决计数器=0，之后每被访问1次计数器加1，需要替换时，选择计数器最小的一行

没有遵循局部性原理，LFU实际运行效果不如LRU

## 4. Cache写策略

写命中S写回法:当CPU对Cache写命中时,只修改Cache内容,不立即写回主存,只有当

此块被换出时才写回主存

增加1位脏位,表示是否被修改过

→减少了仿存次数,但存在数据不一致的隐患、

全写法(写直通法): 当CPU对Cache写命中时, 必须把数据同时写入Cache和主存, 一般使用写缓冲

→访存次数增加,速度变慢,但可保证数据一致性

![](images/p01_31e6178a13ed6ae6703a4c52951ca3919658601fa598cd5956837b451ef193a7.jpg)

使用与缓冲,若与操作不频繁,则效果很好,若频繁,会造成因为与缓冲饱和而造成的阻塞

写不命中s写分配法:当CPU对Cache写不命中时,把主存中的块调入

Cache. 在 Cache 中修改

→搭配写回法

非写分配法: 当CPU对Cache写不命中时,只写入主存,不调入Cache

→搭配全马法

多级Cache {各级Cache间:全写法+非写分配法

Cache和主存间:写回法+写分配法

## Part I 拍令系统

1. 指令的基本格式

①指令格式：操作码 地址码
用户要干什么 对谁进行操作

$A_{1}$ : 地址 $(A_{1})$ : 地址中的内容

②零址址指令：OP

\- 不需要操作数,如空操作、停机、关中断

一堆栈计算机，两个操作数隐含在栈顶和次栈顶，计算结果压回栈顶

③ 一地址指令 OP A1

$1$ 3次访存,取指 $\rightarrow$ 读 ${A}_{1} \rightarrow$ 写 ${A}_{1}$

\- 只需要单操作数, 拍令含义: $OP(A_{1}) \rightarrow A_{1}$ , eq: 加1, 减1, 求反.求补

一. 带要两个操作数，但其中一个操作数包含在某个寄存器，指令含义： $(Acc)OP(A_{1})\rightarrow Acc$

→2次访存:取指→读A₁

④二地拉指令：OP A1(目的操作数) A2(源操作数)

常用于两个操作数的异术运算、逻辑运算

指令名 $\dot{X} : (A_{1}) \text{OP}(A_{2}) \rightarrow A_{1}$

4次访存：取指→读 ${A}_{1}$ →读 ${A}_{2}$ →写 ${A}_{1}$

⑤三地址指令: OP A₁ A₂ A₃(结果)

→常用于两个操作数的异术运算、逻辑运算

指令含义： $(A_{1})OP(A_{2})\rightarrow A_{3}$ 4次访存：取指 $\rightarrow$ 读 $A_{1}\rightarrow$ 读 $A_{2}\rightarrow$ 与 $A_{3}$

⑥四地址指令：OP A1 A2 A3(结果) A4(下址)

指令含义: $(A_{1})OP(A_{2})\rightarrow A_{3},A_{4}$ =下一条要执行的指令的地址

4次仿存: 取指→读 ${A}_{1}$ →读 ${A}_{2}$ →写 ${A}_{3}$

执行指令后,将 $P_{C}$ 的值修改为 $A_{4}$ 所指地址

若指令总长度不变,则地址码数量越多,寻址能力越差

⑦ 指令按指令长度分类：

§ 拍令字长: 一条指令的总长度 (可能会变)

机器字长: CPU 进行一次整数运算所能处理的二进制数据的位数 (与 ALU 有关)

存储字长: 一个存储单元中的二进制代码位数 (与MDR位数相同)

半字长指令、单字长指令、双字长指令——指令长度是机器字长的多少倍

指令字长会影响取指令所带的时间 eg: 机器字长=存储字长=16bit, 则取一条双字长指令要访问2次

定长指令字结构: 指令系统中所有指令的长度都相等

变长指令字结构:指令系统中各种指令的长度不等

控制器的译码电路简单.但灵活性低

⑧ 按操作码长度分类

定长操作码: 指令系统中所有指令的操作码长度都相同.

变氏操作码:指令系统中各指令的操作码长度可变)

控制器的译码电路复杂,但灵活性高

⑨ 按操作类型分类

数据传送 $\{LOAD\}$ : 把存储器中的数据放到寄存器中

STORE: 把寄存器中的数据放到存储器中

算术逻辑运算{加、减、乘、除、增1，减1、求补、浮点运算、十进制

匀、或、非、异或、位操作

移位操作:异术移位.逻辑移位.循环移位

转移操作{无条件转移}JMP

条件转移

调用和返回

陷阱

输入输出操作

2. 扩展操作码指令格式

扩展操作码:定长指令字结构+可变长操作码

指令长度为16位,每个地址点4位 $\Longrightarrow$ OP(4位) A1(4位) A2(4位) A3(4位)

<table><tr><td rowspan="4">→4位操作码</td><td>0000</td><td>A1</td><td>A2</td><td>A3</td><td>15条三地址指令</td></tr><tr><td>0001</td><td>A1</td><td>A2</td><td>A3</td><td>1111留作扩展操作码</td></tr><tr><td>:</td><td>:</td><td>:</td><td>:</td><td></td></tr><tr><td>1110</td><td>A1</td><td>A2</td><td>A3</td><td></td></tr><tr><td rowspan="4">8位操作码</td><td>1111</td><td>0000</td><td>A2</td><td>A3</td><td>15条二地址指令</td></tr><tr><td>1111</td><td>0001</td><td>A2</td><td>A3</td><td>11111111留作扩展操作码</td></tr><tr><td>:</td><td>:</td><td>:</td><td>:</td><td></td></tr><tr><td>1111</td><td>1110</td><td>A2</td><td>A3</td><td></td></tr><tr><td rowspan="4">12位操作码</td><td>1111</td><td>1111</td><td>0000</td><td>A3</td><td>15条一地址指令</td></tr><tr><td>1111</td><td>1111</td><td>0001</td><td>A3</td><td>11111111留作扩展操作码</td></tr><tr><td>:</td><td>:</td><td>:</td><td>:</td><td></td></tr><tr><td>1111</td><td>1111</td><td>1110</td><td>A3</td><td></td></tr><tr><td rowspan="2">16位操作码</td><td>1111</td><td>1111</td><td>1111</td><td>0000</td><td>16条零地址指令</td></tr><tr><td>1111</td><td>1111</td><td>1111</td><td>0001</td><td></td></tr></table>

要求：短操作码不能与长操作码的前面部分的代码相同

各指令的操作码一定不能重复

对使用频率较高的指令,分配较短的操作码,反之分配较长的操作码,
从而减少指令译码和分析的时间

## eg: 设指令字长固定为16位, 则:

<table><tr><td>15条三地址指令:</td><td></td><td>0000-1110</td><td> $A_1$ </td><td> $A_2$ </td><td> $A_3$ </td></tr><tr><td>12条二地址指令:</td><td>1111×...×</td><td>1111</td><td>0000-1011</td><td> $A_1$ </td><td> $A_2$ </td></tr><tr><td>62条一地址指令:</td><td>111111×...×</td><td>1111</td><td>1100-11101111</td><td>0000-11110000-1101</td><td> $A_1$ </td></tr><tr><td>32条零地址指令:</td><td>11111111111×...×</td><td>1111</td><td>1111</td><td>1110-1111</td><td>0000-1111</td></tr></table>

设地址长度为 $n$ , 上一层留出 $m$ 种状态, 则下一层可扩展出 $m \times 2^n$ 种状态.

原则：把不同类型的指令都变成一类指令（如都变为零地址指令）  
![](images/p01_71f533713f7f9a69dc27de66384dd9d8b2e2ccfdf1e5e0e9ace29c43b3d8c4b2.jpg)

![](images/p01_e3a921cdecae0470c7a3c25d45198c39bf35273897fe11142278b4af1ebd1499.jpg)

1条二地址指令 $= 2^{\mathrm{t}}$ 条一地址指令

1条一地址指令 $= 2^{\mathrm{t}}$ 条零地址指令

指令长度为n位，每个地址占t位，有a条零地址指令、b条一地址指令、c条二地址指令、d条三地址指令有式子 $a+b*2^{t}+c*2^{2t}+d*2^{3t}\leq2^{n}$

考试考察：a、b、c、d、t、n中只有一个未知，即一元一次不等式

## 题型1：求x地址指令条数

16. 某指令系统指令长为 8 b，每一地址码长 3 b，用扩展操作码技术。若指令系统具有 2 条二地址指令、20 条零地址指令，则最多有（）条一地址指令。
A. 12 B. 13 C. 14 D. 15

如果问的是x地址指令条数，则都转成x地址指令a=20, b=?，c=2, d=0, t=3, n=8 $20+b*2^{3}+2*2^{2*3}+0*2^{3*3}\leq2^{n}$ 2条二地址指令相当于 $2*2^{3}=16$ 条一地址指令
20条零地址指令相当于 $[20/2^{3}]=3$ 条一地址指令
假设都是一地址指令则最多有 $2^{8}/2^{3}=32$ 条
32-16-3=13条，所以最多有13条一地址指令

## 题型2：求指令长度n或地址字段位数t

【2017 统考真题】某计算机按字节编址，指令字长固定且只有两种指令格式，其中三地址指令 29 条、二地址指令 107 条，每个地址字段为 6 位，则指令字长至少应该是（）。 A. 24 位 B. 26 位 C. 28 位 D. 32 位

如果问的是指令长度n或地址字段位数t，则可以转成任意x地址指令
a=b=0, c=107, d=29, t=6, n=? $0+0*3^{6}+107*3^{2*6}+29*2^{3*6}\leqslant2^{n}$

# Part II 指令的寻址方式

## 1. 指令寻址

如何确定下一条指令的存放位置？ $\left\{\begin{array}{l}\text { 顺序寻址 } \\ \text { 跳跃寻址 }\end{array}\right.$

顺序导址: $(PC) + "1" \rightarrow PC$

1个指令字长

跳跃寻址: 由转杨指令指出

## 2. 数据寻址：

确定本条指令的地址码指明的真实地址

数据寻址：隐含寻址：0000

寄存器寻址: 0100

变址寻址:1000

立即寻址:0001

寄存器间接寻址: 0101

堆栈寻址: 1001

直接寻址:0010

相对寻址:0110

间接寻址:0011

基址寻址: 0111

操作码(op) 寻址特征 形式地址A

求出操作数的真实地址称为有效地址(EA)

①直接寻址：指令中的形式地址A，即EA=A

![](images/p01_8fb649f764fa5815e05ebc549574fef7d5c88cf67143be72740515f3a301bb51.jpg)

取指访存1次共访存2次
执行访存1次

优点:简单,指令执行阶段反仿存1次,不需要专门计算操作数的地址

缺点：A的位置决定了指令操作数的寻址范围，操作数的地址不易更改

②间搅寻址:指令的地址码给出的形式地址是操作数有效地址所在的存储

单元的地址即操作数地址的地址 ${EA} = \left( A\right)$

![](images/p01_3eb3d6061e9345abfe2dbe5fa004527d136e7dac89536e238e62c31acb056300.jpg)

取指仿存1次
执行仿存2次 } 共3次仿存

优点：可扩大寻址范围，便于编制程序

缺点：指令在执行阶段要多次访存

③寄存器寻址：指令字中地址码给出的是操作数所在的寄存器编号即 ${EA} = {Ri}$

![](images/p01_4c88d6e5244942cc38bda649df674a3ca8035fee1a92b29b3a4ba392326f726e.jpg)

取指访存1次
执行访存0次 }共1次访存

优点: 指令在执行阶段不访问主存, 只访问寄存器, 指令字短且执行速度快支持向量/矩阵运算

缺点:寄存器价格昂贵,所以个数有限

④寄存器间接寻址:寄存器 $R_i$ 中给出的是操作数所在主存单元的地址
即 $EA=(R_i)$

![](images/p01_e49a98abe37d56bc2f81604189589d0653c2c8b777c635cbbc5da3f6a7198fa4.jpg)

取指前存1次
执行的存1次

特点: 比一般间接寻址速度更快,但指令执行阶段要访问存

⑤隐含寻址:在指令中隐含着操作数的地址

![](images/p01_ce973c7a6b2b25109c02481e3cc3409e09356d5c8cb2eaaf6a6c4f442dd45da0.jpg)

优点:有利于缩短指令字长

缺点:带增加存储操作数或隐含地址的硬件

⑥立即寻址：形式地址A就是操作数本身，又称为立即数，一般采用补码表示
→寻址特征：# 取指令：仿存一次 共的存1次

优点: 指令执行阶段不用误存, 执行时间最短

缺点：A的位数限制了立即数的范围

3. 数据寻址 — 偏移寻址

基址寻址 $EA=(BR)+A$ 执行访存1次
变址寻址 $EA=(IX)+A$ 相对寻址 $EA=(PC)+A$

→区别：偏移的起点不一样

① 基址寻址：将CPU中基址寄存器(BR)的内容，加上指令格式中的形式地址A，形成操作数的有效地址，即 $EA=(BR)+A$ 拍明器将哪个通用寄存器作为基

![](images/p01_484f50baafbfd63b1ccfd806ace1c9b9936bfeb6c339a32c9e3b379adc3473a6.jpg)

优点：便于程序浮动，方便实现多道程序并发执行，可扩大寻址范围。基址寄存器是面向操作系统的，其内容由操作系统或管理程序确定在程序执行过程中，BR内容不变，形式地址可变。

② 变址寻址：有效地址EA等于指令字中的形式地址A与变址寄存器IX的内容相加
即 $EA=(IX)+A$

![](images/p01_6a13256dcd4b636f2e054aa50c368a302cbe49711ee4ee988a6d52d8634f1be7.jpg)

变址寄存器I X是面向用户的,在程序执行过程中,变址寄存器内容可由用户改变,形式地址A不变(作为基地址) 6. 作为偏移量

优点: 在数组处理过程中,可设定A为数组的首地址,不断改变IX的内容,
很容易形成数组中任一数据的地址,特别适合循环程序

③相对寻址：把PC的内容加上指令格式中的形式地址A形成有效地址

即 $\left( {PC}\right)  + A = {EA}$ $A$ : 位极量,可正可逆,补码表示

![](images/p01_686fd998d54b6ceaa6209240708fe256043cf107748db1fd9afb84057aac90a2.jpg)

## 优点:便于程序浮动,广久应用于转移指令

硬件视角：

\- 通过"cmp指令"比较a和b（如cmp a, b），实质上是用a-b

\- 相减的结果信息会记录在程序状态字寄存器中（PSW）

有的机器把PSW称为“标志寄存器”

\- 根据PSW的某几个标志位进行条件判断，来决定是否转移

PSW中有几个比特位记录上次运算的结果

\- 进位/借位标志 CF: 最高位有进位/借位时 $CF = 1$

\- 零标志ZF: 运算结果为0则ZF=1, 否则ZF=0

\- 符号标志 SF: 运算结果为负, $\mathrm{{SF}} = 1$ ,否则为0

\- 溢出标志 OF: 运算结果有溢出 $O F = 1$ 否则为 0

## 4. 数据寻址—堆栈寻址

操作数存放在堆栈中，隐含使用堆栈指针(sp)作构操作数地址

奇存器

出栈: $(Msp) \rightarrow ACC$ 桭顶在小

栈顶←

sp 假设sp指向栈顶元素

$$
(s p) ^ {\prime} + 1 \rightarrow s p
$$

地址方向

入栈: $(sp)-1 \rightarrow sp$ $(Y) \rightarrow Msp$

栈底←R3|0|0|

记栈顶拍针为Msp

楼顶在大地址方向入栈: $(sp)+1 \rightarrow sp$ $(Y) \rightarrow sp$

![](images/p01_360b92ecbeee28c9a214bc5a43bc4bdea5c996048ddacd43a4d497c89a23a3df.jpg)

$$
P o P A C C
$$

$$
\begin{array}{l}(M s p) \rightarrow A C C\\(S P) + 1 \rightarrow S P\end{array}
$$

![](images/p01_bffab58db5117b73880a6a5a6ce978fc3ecd1266727f8e765042aab4f40319e3.jpg)

$$
P o P \times
$$

$$
(M s p) \rightarrow X
$$

$$
(s p) + 1 \rightarrow s p
$$

硬堆栈：成本高、速度快

ADD Y

$$
(A C C) + (X) \rightarrow Y
$$

Push Y

$$
\begin{array}{l}(s p) - 1 \rightarrow s p\\(Y) \rightarrow M s p\end{array}
$$

![](images/p01_8f4671ce923e983560b84bd568cfda3bf91c88bc423db9635c7624b4c4b2ab75.jpg)

0100110001 SP

→软堆栈：成本低、速度慢

<table><tr><td rowspan="11">偏移寻址</td><td>寻址方式</td><td>有效地址</td><td>访存次数(指令执行期间)</td></tr><tr><td>隐含寻址</td><td>程序指定</td><td>0</td></tr><tr><td>立即寻址</td><td>A即是操作数</td><td>0</td></tr><tr><td>直接寻址</td><td>EA=A</td><td>1</td></tr><tr><td>一次间接寻址</td><td>EA=(A)</td><td>2</td></tr><tr><td>寄存器寻址</td><td> $EA = R_i$ </td><td>0</td></tr><tr><td>寄存器间接一次寻址</td><td> $EA = (R_i)$ </td><td>1</td></tr><tr><td>转移指令 相对寻址</td><td> $EA = (PC)+A$ </td><td>1</td></tr><tr><td>多道程序 基址寻址</td><td> $EA = (BR)+A$ </td><td>1</td></tr><tr><td>循环程序 变址寻址 数组问题</td><td> $EA = (IX)+A$ </td><td>1</td></tr><tr><td>堆栈寻址</td><td>入栈/出栈时EA的确定方式不同</td><td>硬堆栈不访存,软堆栈访存1次</td></tr></table>

## PartⅢ 程序的机器代码表示

## 1. 高级语言与机器级代码之间的对应

![](images/p01_a946ee85612008863e20a2610541f47d7d823a05b3abc6c839a66896598b80c3.jpg)

怎么处理？

X86架构,有哪些寄存器?

通用寄存器

支址寄存器

可用于线性表、字符串处理

<table><tr><td></td><td>AX</td></tr><tr><td></td><td>BX</td></tr><tr><td></td><td>CX</td></tr><tr><td></td><td>DX</td></tr></table>

堆栈基指针
堆栈顶指针

通用寄存器，低16bit

堆栈寄存器可用于实现函数调用

![](images/p01_c18dd78f159d5363270042f2b677b5d7ee2773c4eca669a5a5a4f097480f09a1.jpg)

## 2. 常用的×86汇编指令

①常用的算术运算指令 目的操作数d,不可以是常量

<table><tr><td>功能</td><td>汇编指令</td><td>注释</td></tr><tr><td>加</td><td>add d.s</td><td>#计算d+s,各尾存入d</td></tr><tr><td>减</td><td>sub d,s</td><td>#计算d-s,结果存入d</td></tr><tr><td>乘</td><td>mul d,s/imul d,s</td><td>#无/有符号数d*s,结果存入d</td></tr><tr><td>除</td><td>div s/idiv s</td><td>#无/有符号数除法edx:eax/s,商存入eax,余数存入edx</td></tr><tr><td>取负数</td><td>neg d</td><td>#将d取负数,结果存入d</td></tr><tr><td>自增++</td><td>inc d</td><td>#将d++,结果存入d</td></tr><tr><td>自减--</td><td>dec d</td><td>#将d--,结果存入d</td></tr></table>

<reg>: 寄存器 <mem>: 内存 <con>: 常数

②常用的逻辑运算指令

<table><tr><td>功能</td><td>汇编指令</td><td>注释</td></tr><tr><td>与</td><td>and d,s</td><td>将d、s逐位相与,结果放回d</td></tr><tr><td>或</td><td>or d,s</td><td>将d、s逐位相或,结果放回d</td></tr><tr><td>非</td><td>not d</td><td>将d逐位取反,结果放回d</td></tr><tr><td>异或</td><td>xor d,s</td><td>将d、s逐位异或,结果放回d</td></tr><tr><td>左移</td><td>shl d,s</td><td>将d逻辑左移s位,结果放回d</td></tr><tr><td>右移</td><td>shr d,s</td><td>将d逻辑右移s位,结果放回d</td></tr></table>

③其他指令

用于实现分支结构、循环结构的指令: cmp、test、jmp、jxxx

用于实现函数调用的指令: push、pop、call、ret

用于实现数据转移的指令: mov

## 3. AT&T 格式和 Intel 格式

<table><tr><td></td><td>AT&amp;T格式</td><td>Intel格式</td></tr><tr><td>目的操作数d.源操作数s</td><td>ops,d源操作数在左、目的操作数在右</td><td>op d.s源操作数在右、目的操作数在左</td></tr><tr><td>寄存器的表示</td><td>mov %ebx, %eax寄存器名之前必须加“%”</td><td>mov eax, ebx直括号寄存器名即可</td></tr><tr><td>立即数的表示</td><td>mov $985,%exa立即数久前必须加“$”</td><td>mov exa, 985直括号数字即可</td></tr><tr><td>主存地址的表示</td><td>mov %exa, (af996h)用“小括号”</td><td>mov [af996h], eax用“中括号”</td></tr><tr><td></td><td>movb $5, (af996h)movw $5, (af996h)</td><td>mov byte ptr [af996h], 5mov word ptr [af996h], 5</td></tr></table>

![](images/p01_4a311a0896d9716693f2ac16bd4aa4703dc59f8d77909b2eb133e3e092a6d2d7.jpg)

<table><tr><td>读写长度的表示</td><td>movl $5, (af996h)addb $4, (af996h)指令后加b、w、l分别表示读写长度byte、word、dword</td><td>mov dword ptr [af996h], 5add byte ptr [af996h], 4在主存地址前说明读写长度byte、word、dword</td></tr><tr><td>主存地址偏移量的表示</td><td>movel -8 (%ebx), %eax偏移量(基址)movl 4 (%ebx, %ecx, 32), %eax偏移量(基址,变址,比例因子)</td><td>mov eax, [ebx -8][基址+偏移量]mov eax, [ebx +ecx * 32 + 4][基址+变址*比例因子+偏移量</td></tr></table>

## 4. 选择语句的机器级表示

①无条件转移指令jmp : jmp <地址) #PC无条件转移主<地址>

eg: jmp 128 #<地址>可以用常数给出

eax 井 <地址>可以来自寄存器

jmp [999]井<地址>可以来自于主存

jmp NEXT #<地址>可用"标号"锚定

## ②条件转移指令——jxxx

cmp a,b #比较a,b两个数

je <地址> #jump when equal, 若 a==b 则跳转

jne <地址> #jump when not equal, 若 a!=b 则跳转

jg <地址> #jump when greater than, 若 a > b 则跳转

jge <地址> #jump when greater than or equal to, 若a > b则跳转

jl <地址> #jump when less than, 若 a<b 则跳转

jle <地址> #jump when less than or equal to, 若 a<=b 则跳转

mov eax,7 #假设变量a=7,存入eax

mov ebx,6 #假设变量b=6,存入ebx

cmp eax, ebx #比较变量a和b

if 部分的逻辑

jle NEXT #若a≤b，转移到NEXT:

mov ecx, eax

\# 假设用ecx存储变量c，令c=a

jmp END

#无条件转移到END:

else 部分的逻辑

NEXT:

END:

mov ecx, ebx #假设用ecx存储变量c，令c=b

## 5. 循环语句的机器级表示

## 用loop指令实现循环

} //循环500轮

理论上，能用 loop 指令实现的功能一定能用条件转移指令实现

使用loop指令可能会使代码更清晰简洁

补充：loopx 指令——如 loopnz, loopz
loopnz——当 ecx!=0 && ZF==0 时，继续循环
loopz——当 ecx!=0 && ZF==1 时，继续循环

做某些处理

loop Looptop #ecx--, 若ecx!=0, 跳转到Looptop

等价于:
dec ecx
cmp ecx,0
jne Looptop

## 6. 函数调用机器级表示

## ① call 指令和 ret 指令

IP旧值 $\rightarrow$ mov [ebp-4],eax  
mov eax,[ebp-4]  
leave  
ret

![](images/p01_825254ebf8f5199bfc714ff1e144537fda0a74061a74be325a08918caf0d520b.jpg)

## 调用者：

函数调用指令: call <函数名>
函数返回指令: ret

从函数的栈帧顶部找到IP旧值，将其出栈并恢复IP寄存器

## ②如何访问枝帧

标记栈帧范围 $\{ebp\}$ 寄存器: 指向当前栈帧的底部”

lesp寄存器:指向当前栈帧的“顶部”

![](images/p01_84115791e212d1b28ac3309a2e66c0cf0787d8449db569187187b30e529448e6.jpg)

访问成效数据: push、pop 指令 (默认以4字节为单位)

Push // 先让esp减4，再将 🙏 压入

Pop //栈顶元素出栈写入，再让 esp加4

注1: 可以是立即数、寄存器、主存地址

注2: 可以是寄存器、主存地址

访问栈帧数据:mov指令,结合esp、ebp拍针访问用sub/add修改栈帧拍针esp的值

③如何切换栈帧？

{push ebp 并保存上一层函数的栈帧基址(lebp旧值)

![](images/p01_2e8d9e7ef679d0ebad44181311cd2031e78d33583e9924691d1142568bb4b8a3.jpg)

mov ebp, esp #设置当前函数的栈帧基址(ebp新值)

{mov esp, ebp #让esp指向当前枝帧的底部

pop ebp #将esp所指元素出栈,写入寄存器ebp

![](images/p01_adc1ab1f412ec238b0261465f24b2674b61cce6e52d5f59ba360529b8f60976a.jpg)

## ④一个栈便内可能包括哪些内容？

ebp旧值

IP(返回地址)上一层栈帧基址每个函数开头都要执行：push ebp  
mov ebp, esp

一定存在。用于恢复上一层函数的栈帧

若干个局部变量 局部变量。C语言中越靠前定义的局部变量越靠近栈顶

不一定存在。有些函数可能不定义局部变量

栈帧结构

未使用的区域

栈帧大小为16B整数倍，因此可能产生未使用区域

不一定存在。如果其他部分刚好是16B整数倍，则不会留下“零头”

若干个调用参数调用参数。参数列表中越靠前的参数越靠近栈顶

不一定存在。有些函数调用不需要传参数

IP(返回地址)

上一层栈帧基址

函数调用时，call指令将IP寄存器值（返回地址）压栈保存一定存在（发生调用时）。但凡调用其他函数，就必须记录返回地址

## 调用者：

## 被调用者:

......

push ebp
mov ebp, esp
或：enter指令

如 eax、edx、ecx- 保存上一层函数栈帧，设置当前函数栈帧

保存必要的寄存器

可用 push 或 mov 指令实现- 初始化局部变量

[ebp-4]、[ebp-8]...

\- 将调用参数写入当前栈帧的顶部区域

\- 一系列处理逻辑

返回地址压入栈顶、并跳转到被调用函数第一条指令

执行 call 指令

\- 向上层函数传递返回值

通过eax寄存器

使用返回值

通过eax寄存器

\- 恢复上一层函数的栈帧

mov esp, ebp
pop ebp
或：leave指令恢复必要的寄存器

\- 执行 ret 指令从栈顶找到返回地址，出栈并恢复IP值

函数调用机器级代码
重要概念
栈帧 在函数调用栈中，一个栈帧对应一层函数，用于存储每层函数相关的一些信息
栈底在高地址方向、栈顶在低地址方向。以4字节为单位操作栈帧
ebp、esp寄存器 标记了当前正在执行的函数栈帧范围
ebp指向当前函数栈帧底部4字节、esp指向当前函数栈帧顶部4字节
push、pop指令 push指令将数据压入栈顶，并将esp减4
pop指令将栈顶元素出栈，并将esp加4
如何切换栈帧 在每个函数开头，需例行执行enter指令——等价于push ebp mov ebp,esp
每个函数ret之前，需例行执行leave指令——等价于mov esp,ebp pop ebp

发起调用、返回 call指令 ①将IP旧值压栈保存（保存在函数的栈帧顶部）
②设置IP新值，无条件转移至被调用函数的第一条指令
ret指令 从函数的栈帧顶部找到IP旧值，将其出栈并恢复IP寄存器
如何传递参数、返回值 在call指令前，将调用参数写入栈帧顶部区域
在ret指令前，将函数返回值写入eax寄存器

如何访问栈帧内数据 访问当前函数的局部变量 —— [ebp-4]、[ebp-8]...
访问上一层函数传过来的参数 —— [ebp+8]、[ebp+12]...

一个栈帧包含哪些内容（自底向顶） —— ①上一层栈帧的基地址（ebp旧值）；②若干个局部变量；③未使用区；
④部分寄存器值；⑤若干个调用参数；⑥返回地址（IP旧值）

## Part 4. CISC 和 RISC

<table><tr><td>对比项目\类别</td><td>CISCComplex2</td><td>RISCreduced</td></tr><tr><td>指令系统</td><td>复杂,庞大</td><td>简单,精简</td></tr><tr><td>指令数目</td><td>一般大于200条</td><td>一般小于100条</td></tr><tr><td>指令字长</td><td>不固定</td><td>定长</td></tr><tr><td>可访存指令</td><td>不加限制</td><td>只有Load/Store指令</td></tr><tr><td>各种指令执行时间</td><td>相差较大</td><td>绝大多数在一个周期内完成</td></tr><tr><td>各种指令使用频度</td><td>相差很大</td><td>都比较常用</td></tr><tr><td>通用寄存器数量</td><td>较少</td><td>多</td></tr><tr><td>目标代码</td><td>难以用优化编译生成高效的目标代码程序</td><td>采用优化的编译程序,生成代码较为高效</td></tr><tr><td>控制方式</td><td>绝大多数为微程序控制</td><td>绝大多数为组合逻辑控制</td></tr><tr><td>指令流水线</td><td>可以通过一定方式实现</td><td>必须实现</td></tr></table>

## Part I CPU的功能与基本结构

1. cpu的功能

![](images/p01_9a238fefe9ec25a194d025fde18ac3243e55ea44edcf0eda1f90b7c3d16c9668.jpg)  
CPU

1. 指令控制: 完成取指令、分析指令和执行指令操作, 即程序的顺序控制

2. 操作控制: CPU 管理并产生由内存取出的每条指令的操作信号, 把各种操作信号送往相应部件. 从而控制这些部件按指令的要求进行动作

3. 时间控制: 为每条指令按时间顺序提供应有的控制信号

4. 数据加工: 对数据进行异术和逻辑运算

5. 中断处理: 对计算机运行过程中出现的异常情况和特殊请求进行处理

2. 运算器和控制器的功能

运算器

，对数据进行加工

控制器

$$
\nearrow P C + “ 1 ”
$$

CPU

取指令:自动形成指令地址,自动发出取指令的命令分析指令{根据操作码分析本条指令要完成什么操作根据地址码产生操作数的有效地址}

执行指令:根据分析指令得到的“操作命令”和“操作数地址”形成操作信号控制序列,控制运算器、存储器及I/O设备完成相应工作

中断处理：管理总线及输入输出，处理异常情况和特殊请求

3. 运弃器的基本结构

![](images/p01_6be673e18ed291b998a29997347aa093aff9ffd8024c69ec4777a88503ee3784.jpg)

算术逻辑单元ALU：进行算术.逻辑运算通用寄存器组: $A X, B X, C X, D X, S P$ 用于存放操作数和各种地址信息等,

如果直接用导线连接,相当于多个寄存器同时并且一直向ALU传输数据

方法一:使用多路选择器根据控制信号选择一路输出
方法二:使用三总门可以控制每一路是否输出

![](images/p01_16f7f3d53d687592c4cae4a8d5b69bb25cc7407040b50db698d8aac97aafa7d6.jpg)

$R O_{out}$ 为1时 $R_{0}$ 中的数据输出到A端 $R O_{out}$ 为0时 $R_{0}$ 中的数据无法输出到B端

![](images/p01_ca71ff06df804c41d6ca3f4ccca8fd9bed69cc6b533498ae1637f92a6a8190cb.jpg)

专用数据通路: 根据指令的执行过程中的数据和地址的流动方向安排连接线路

>性能较高,基本不存在数据冲突现象.但结构复杂,硬件重大,不易失现

![](images/p01_1050b18a2614aea69f46ba3e665d7f3260d118b7df6d228a2b0de828a7ffc8e1.jpg)

CPU内部单总线方式: 将所有寄存器的输入输出端

都连接到一条公共的通路上→结构简单,容易失现、但数据传输存在较多冲突,性能较低

暂存寄存器: 用于暂存从主存读来的数据, 这个数据不能存放在通用寄存器中, 另则会破坏其原有内容

果加寄存器:用于暂时存放ALU运算的结果信息,用于实现加法运算

程序状态、字寄存器：保留状态、信息、

OP: 溢出标志 SF: 符号标志

ZF:零标志、CF:进位标志

移位器: 对运并结果进行移位运算

计数器: 控剑来陈运异的操作步骤

## 4. 控制器的基本结构

程序计数器:用于指出下一条指令在主存中的存放地址

\- CPU根据 pc 中的内容云主存取指令

指令寄存器:用于保存当前正在执行的指令

指令译码器:仅对操作码字段进行译码,向控制器提供特定的操作信号

微操作信号发生器:根据IR的内容,PSW的内容及

时序信号,产生控制整个计算机系统所需的各种控制信号

结构s组合逻辑型

牙陈逻辑型

时序系统：用于产生各种时序信号，它们都是由

![](images/p01_ba955a06fbdb1b5cd5cfd73c2f6be9cd2631d17362119bf64ad23004619d89b4.jpg)

统一时钟分频得到

存储器地址奇有器:用于存放所要访问的生存单元的地址

存储器数据寄存器:用于存放向主存写入的信息、或从主存读出的信息、

![](images/p01_cf224def05a879811f7be57477d23227667ee283629353126b43f13dd2ed5019.jpg)

# Part Ⅱ 指令执行过程

## 1. 指令周期

指令周期: cpu从主存中每取出并执行一条指令所需的全部时间

指令周期常用若干机器周期(CPU周期)来表示

![](images/p01_45dff2b477e66eb5e2d3a46987223ead1105218f45ed8ca8e4cdecf6f91108c0.jpg)

每个指令周期内机器周期数可以不相等,每个机器周期内的节拍数也可以不相等

![](images/p01_fb0b3cb665d72d60ea3354cabf0c63cd6d1e64ed9b4a9b8e6c35d0139fc5856c.jpg)

![](images/p01_d1de445d8177e80fe99c3e71959a847d7e58d0d4726b7e1b08b45674ff946e19.jpg)

2. 指令周期流程

![](images/p01_a75679f84a7f63b8f5d704515598458f4cab4993713940fe3da8e05984f4121c.jpg)

![](images/p01_73e3eba26ae3417e4f2c5bf75fa480f6c066b5a0f0a264282743ce9fe8fdaf3d.jpg)

<table><tr><td>取指周期:</td><td>1</td><td>0</td><td>0</td><td>0</td></tr><tr><td>间址周期:</td><td>0</td><td>1</td><td>0</td><td>0</td></tr><tr><td>执行周期:</td><td>0</td><td>0</td><td>1</td><td>0</td></tr><tr><td>中断周期:</td><td>0</td><td>0</td><td>0</td><td>1</td></tr></table>

取指: 取指令 间址: 取有效地址 执行: 取操作数 中断: 保存程序断点、

## 3. 取指周期

![](images/p01_e4dd85635347af5eed82a88a56e09845303db1dcc397d1ad535f797a5fdbf7be.jpg)

①当前指令地址送至MAR：(PC)→MAR

②CU发出控制信号,经控制总线.传到主存:1→R

③将MAR所指的主存中的内容经数据总线送到MDR: $M(MAR) \rightarrow MDR$

④将MDR中的内容送入IR: (MDR)→IR

⑤CU发出控制信号,形成下一条指令地址: $(PC)+1 \rightarrow PC$

4. 间隔周期

![](images/p01_0b0ef9ee7534eaf0f0005b5e26f82156905f3f5c5d56fb0bcdea1814ba789d4a.jpg)

①将指令的地址码送入MAR: Ad(IR)→MAR或Ad(MDR)→MAR

②CU发出控制信号,启动主存做块操作:1→R

③将MAR所指主存中的内容经数据总线送入MDR: M(MAR) → MDR

[④ 将有效地址送主指令的地址码字段: MDR) → Ad(IR)]

5.中断周期

![](images/p01_fd4edb9bbd8864e041f77b20655d8eb4e90bd9f545cacd994925e3976e75ca6b.jpg)

中断: 曾侍当前任务去完成其他任务, 走保存断点、

使用堆栈保存断点，假设SP指向栈顶元素，进栈：先修改指针，后存入数据

①CU控制将SP减1,修改后的地址送入MAR: $(sp)-1 \rightarrow sp,(sp) \rightarrow MAR$

②CU发出控制信号,启动主存做写操作:1→W

③ 将断点(PC内容)送入MDR: (PC) → MDR

④CU控制将中断程序的入口地址送入PC:向量地址→PC

6. 指令执行方案

![](images/p01_55a88816e03cacb6c8ce14486f5af615dd56d45fd08fa6991258aa5d4e1200d8.jpg)

方案3. 流水线方案

在每一个时钟周期启动一条指令，尽量让多条指令同时运行，但各自处在不同的执行步骤中。

指令之间并行执行。

方案1. 单指令周期

对所有指令都选用相同的执行时间来完成。

指令之间串行执行；指令周期取决于执行时间最长的指令的执行时间。

对于那些本来可以在更短时间内完成的指令，要使用这个较长的周期来完成，会降低整个系统的运行速度。

方案2. 多指令周期

对不同类型的指令选用不同的执行步骤来完成。 指令之间串行执行：可选用不同个数的时钟周期来完成不同指令的执行过程。

需要更复杂的硬件设计。

Part Ⅲ数据通路的功能和基本结构

## 1. 数据通路

数据在功能部件之间的传送路径

2. CPU内部单总线方式

![](images/p01_e84173384ed90e0e3a2891ea67b6a8fe7b19e43f043386ec794932f7585a3f30.jpg)

![](images/p01_b7197c9887e1922dde2b9a65796341444723babab31d7dcfea2438589ec47ec5.jpg)

![](images/p01_9114ec67e41c74fa17bb0380946a6c55b7c214d515955917bbd0b6ee012a18d4.jpg)

①寄存器与寄存器之间数据传送

eq: 将PC内容选至MAR中

$$
P C \rightarrow B u s
$$

$$
B u s \rightarrow M A R
$$

PCout 有效, PC 内寄送至总线

MARin有效,总线内容送至MAR

②主存与CPU之间的数据传送

eg-CPU从主存读取指令

$$
(P C) \rightarrow B u s \rightarrow M A R
$$

$$
1 \rightarrow R
$$

$$
M E M (M A R) \rightarrow M D R
$$

$$
M D R \rightarrow B u s \rightarrow I R
$$

PCout 和 MARin 有效

现行指令地址→MAR

CU发出读命令

MDRin有效

MDRout, IRin有效

现行指令→IR

③执行算术运算或逻辑运算

eq: 一条加法指令

$$
A d (I R) \rightarrow B u s \rightarrow M A R
$$

$$
1 \rightarrow R
$$

MEM(MAR)→数据总线→MDR

$$
M D R \rightarrow B u s \rightarrow Y
$$

$$
(A C C) + (Y) \rightarrow z
$$

$$
z \rightarrow A C C
$$

MDRout, MARin有效

CU发出读命令

MDRin有效

MDRout.Yin有效

操作数 → Y

${AC}{C}_{out}$ 、 ${ALU}$ in有效

CU向ALU发送加命令

Zout. ACC in 有效

结果→ACC

## 3.专用数据通路结构

![](images/p01_bed3e4ad656396d7e980414b58a2a8cf5221ece2406d78187472a6d102bd1f2d.jpg)

取指周期：(PC)→MAR C。有效

$$
(M A R) \rightarrow M D R
$$

$$
1 \rightarrow R
$$

$$
M (M A R) \rightarrow M D R
$$

$$
(M D R) \rightarrow I R
$$

C1有效

CU向主存发送读命令

$C_{2}$ 有效

$C_3$ 有效

$$
(p c) + 1 \rightarrow p c
$$

$$
O _ {P} (I R) \rightarrow C U
$$

$C_{4}$ 有效,指令操作码部分送至 $CU$ . 进行译码

## Part 4 硬布线控制器的设计

![](images/p01_42772c800371d9802a6dca50660ef8c0dc614324ff892d3f135f8d50844f35ed.jpg)

标志(来自执行单元的反馈信息)

每个输出的控制信号对在一个微命令,即

$M(MAR) \rightarrow MDR$ 的微操作命令的逻辑表达式：

加法/取数的执行阶段的T,节拍

$$
F E \cdot T _ {1} + I N D \cdot T _ {1} (A D D + S T A + L D A + J M P + B A N) + E X \cdot T _ {1} (A D D + L D A)
$$

$FE=1: \text{取指} \left\{\begin{array}{l}(PC) \rightarrow MAR \\ M(MAR) \rightarrow MDR \end{array}\right. \quad T_0 \quad T_1$

![](images/p01_a67ce6192ae998728d0d40387407a14948a7295b1daa7f16b57471158f8ff5f5.jpg)

## 设计步骤：

1. 分析每个阶段的微操作序列

<table><tr><td>取指周期:(PC)→MAR(都一样)1→R $M(MAR)$ →MDR $MDR$ →IR $OP(IR)$ →ID(PC)+1→PC</td><td>间址周期:Ad(IR)→MAR(都一样)1→R $M(MAR)$ →MDR $MDR$ →Ad(IR)有效地址覆盖指令地址码部分</td></tr><tr><td colspan="2">执行周期:CLA:D→ACC</td></tr></table>

$$
M (M A R) \rightarrow M D R
$$

$$
n D R \rightarrow A C C
$$

$$
J M P: X: A d (I R) \rightarrow P C
$$

$$
B A N X = A _ {0} \cdot A d (I R) + \overline {{A}} _ {0} (P C) \rightarrow P C
$$

## 2. 选择CPU的控制方式

假设采用同步控制方式，一个机器周期内3个节拍

3.安排微操作时序

原则一:微操作的先后顺序不得随意更改原则二: 被控对象不同的微操作尽量安排在一个节拍内完成原则三:占用时间较短的微操作尽量安排在一个节拍内完成,并允许有先后顺序

eg: 取指周期: $T_{0}$ (1)(PC)→MAR $T_{0}$ (2) 1→R $T_{1}$ (3) M(MAR)→MDR $T_{1}$ (6)(PC)+1→PC $\left\{\begin{array}{l}T_{2}\text{(4)}MDR\rightarrow IR\\T_{2}\text{(5)}OP(IR)\rightarrow ID\end{array}\right.$

存储器空闲即可

$$
(1) A d (I R) \rightarrow M A R
$$

$$
1 \rightarrow R
$$

$$
M (M A R) \rightarrow M D R
$$

们存指令

$$
T _ {2} \rightarrow 0 \rightarrow A C C
$$

$$
T _ {1} M (M A R) \rightarrow M D R
$$

$$
T _ {2} (A C) + (M D R) \rightarrow A C
$$

$$
T _ {2} \overline {{A C C}} \rightarrow A C C
$$

$$
A d (I R) \rightarrow M A R
$$

$$
T _ {i}
$$

$$
A d (I R) \rightarrow M A R
$$

$$
T _ {2} A C C _ {0} \rightarrow A C C _ {0}
$$

<table><tr><td>工作周期标记</td><td>节拍</td><td>状态条件</td><td>微操作命令信号</td><td>CLA</td><td>COM</td><td>SHR</td><td>CSL</td><td>STP</td><td>ADD</td><td>STA</td><td>LDA</td><td>JMP</td><td>BAN</td></tr><tr><td rowspan="8">FE取指</td><td rowspan="2"> $T_0$ </td><td rowspan="2"></td><td>PC→MAR</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>1→R</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td rowspan="2"> $T_1$ </td><td rowspan="2"></td><td>M(MAR)→MDR</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>(PC)+1→PC</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td rowspan="4"> $T_2$ </td><td rowspan="2"></td><td>MDR→IR</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>OP(IR)→ID</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>I</td><td>1→IND</td><td></td><td></td><td></td><td></td><td></td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>T</td><td>1→EX</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>工作周期标记</td><td>节拍</td><td>状态条件</td><td>微操作命令信号</td><td>CLA</td><td>COM</td><td>SHR</td><td>CSL</td><td>STP</td><td>ADD</td><td>STA</td><td>LDA</td><td>JMP</td><td>BAN</td></tr><tr><td rowspan="5">IND间址</td><td rowspan="2"> $T_0$ </td><td rowspan="2"></td><td>Ad(IR)→MAR</td><td></td><td></td><td></td><td></td><td></td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>1→R</td><td></td><td></td><td></td><td></td><td></td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td> $T_1$ </td><td></td><td>M(MAR)→MDR</td><td></td><td></td><td></td><td></td><td></td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td rowspan="2"> $T_2$ </td><td></td><td>MDR→Ad(IR)</td><td></td><td></td><td></td><td></td><td>?</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>IND</td><td>1→EX</td><td></td><td></td><td></td><td></td><td></td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td colspan="14">间址周期标志</td></tr><tr><td>工作周期标记</td><td>节拍</td><td>状态条件</td><td>微操作命令信号</td><td>CLA</td><td>COM</td><td>ADD</td><td>STA</td><td>LDA</td><td>JMP</td><td>BAN</td><td></td><td></td><td></td></tr><tr><td rowspan="12">EX执行</td><td rowspan="3"> $T_0$ </td><td rowspan="3"></td><td>Ad(IR)→MAR</td><td></td><td></td><td></td><td>1</td><td>1</td><td>1</td><td></td><td></td><td></td><td></td></tr><tr><td>1→R</td><td></td><td></td><td></td><td>1</td><td></td><td>1</td><td></td><td></td><td></td><td></td></tr><tr><td>1→W</td><td></td><td></td><td></td><td></td><td>1</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td rowspan="2"> $T_1$ </td><td rowspan="2"></td><td>M(MAR)→MDR</td><td></td><td></td><td></td><td>1</td><td></td><td>1</td><td></td><td></td><td></td><td></td></tr><tr><td>AC→MDR</td><td></td><td></td><td></td><td></td><td>1</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td rowspan="7"> $T_2$ </td><td rowspan="6"></td><td>(AC)+(MDR)→AC</td><td></td><td></td><td></td><td>1</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>MDR→M(MAR)</td><td></td><td></td><td></td><td></td><td>1</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>MDR→AC</td><td></td><td></td><td></td><td></td><td></td><td>1</td><td></td><td></td><td></td><td></td></tr><tr><td>0→AC</td><td>1</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td> $\overline{AC}$ →AC</td><td></td><td></td><td>1</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Ad(IR)→PC</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>1</td><td></td><td></td></tr><tr><td> $A_0$ </td><td>Ad(IR)→PC</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>1</td><td></td></tr></table>

$$
\begin{array}{l} {F E \cdot T _ {1} + I N D \cdot T _ {1} (A D D + S T A + L D A + J M P + B A N) + E X \cdot T _ {1} (A D D + L D A)} \\ {= T _ {1} \left\{F E + I N D (A D D + S T A + L D A + J M P + B A N) + E X \cdot (A D D + L D A) \right\}} \end{array}
$$

特点: 指令越多、设计和实现越复杂,因此一般用于RISC,扩充指令困难,执行速度快,微操作控制信号由组合逻辑电路即时产生

Part 5 微程序控制器

1. 微程序控制器的基本原理

微操作(微命令)

微于指令

微操作

编写

一并机器指令

微于指令

个微文库房产

敬于指令

敬于指令

控制防雷器CM

设计思路：采用“存储程序”的思想，CPU在出厂前将所有指令的“微程序”存入

“控制器存储器”中

微程序: 由微指令序列组成, 每一种指令对应一个微程序

$\therefore$ 对指令执行步骤的描述

微命令与微操作一一对应，微指令可能包含多个微操作（微命令）

① 分数地址：序放微指令的CM的单元地址

② 微指令：{操作控制手段(微操作码)：产生操作控制信号}

顺序控制字段(微地地理): 控制产生下一条要执行

的微指令地址.

⑤ 微周期: 从CM中读取一并做指令并执行相应应做操作所采时间

④ 控制存储器 CM: 存放微程序, 在 CPU 内部

⑤微地化寄存器CMAP:用于存放CM的读写微指令的地址、

⑥ 张文指令寄改器 CMPR | μ2R: 用于存放从 CM 中读出的微指令.

基本结构：至CPU内部和系统总线的控制信号

![](images/p01_d657a90dc1079816ed4644af3fc0474010d805852f456b7f1fe320c1a5bbf659.jpg)

用于存放各指令对应的微程序, CM 可用 ROM 构成

若某指令系统中有n余机器指令,对CM中微程序个数至少有 $n+1$ 个微程序控制器的工作过程

① 取分数指针

机器开始运行时,自动将取指微程序的入口地址送入CMAR,并从CM中读出取指微程序中的微指令送入CMPR

② 机器指令的DP字段→分放地址形成部件，产生该机器指令对应的微程序的入口地址，送入CMAR.

③ 从CM中逐条取出对应的微指令并执行.

④ 执行完对应于一条机器指令的一个统驭程序后,又回到取手指统驭程序的入口地址,继读①,以完成取下一条指令的公共操作.

## 2. 微指令的设计

① 微指令的格式

水平型微指令: 一条微指令能定义多个并行的微命令

![](images/p01_a308ce9d5f66c9d3ae53ebf094a58fcc5848db8aaed89e91f423201c6bbb9fe1.jpg)

优：微程序短，执行速度快

缺: 微指令长, 编写微程序麻烦

垂直型微指令：一条微指令只能定义一个微命令，由操作码字段规定

![](images/p01_dedbd6aa4ce0efa14715ab554599d1a1672fe7a8c5ac47f4c6597a68932707e8.jpg)

优：微指令短、简单、规整，便于编写微程序

混合型微指令：

缺: 微程序长、执行速度慢
工作效率低

在垂直型的基础上增加一些不太复杂的并行操作

微指令较短，仍便于编写；微程序不长，执行速度加快

## ②微指令的编码方式

(1) 直接编码（直接控制）方式

在微指令的操作控制字段中，每一位代表一个微操作命令某位为 “1” 表示该控制信号有效

![](images/p01_8b37bcfcdfda88f9dee5b370c2b29af3b5ddbfa83240704f0befedac1cbf82a4.jpg)

优:简单、直观、执行速度快,操作并行性好
快:微指令字长过长,n个微命令要求操作字段有n位,造成控存容量极大

## (2) 字段直接编码方式

将微指令的控制字段分成若干 “段”，每段经译码后发出控制信号微命令字段分段的原则：

① 互斥性微命令分在同一段内，相容性微命令分在不同段内。

②每个小段中包含的信息位不能太多，否则将增加译码线路的复杂性和译码时间。

③一般每个小段还要留出一个状态，表示本字段不发出任何微命令。因此，当某字段的长度为3位时，最多只能表示7个互斥的微命令，通常用000表示不操作。

![](images/p01_0699802fbda5b528e711d373de275de17ace031f69b12d7b3bb3114445c38de2.jpg)

某计算机的控制器采用微程序控制方式，微指令中的操作控制字段采用字段直接编码法，共有33个微命令，构成5个互斥类，分别包含7、3、12、5和6个微命令，则操作控制字段至少有多少位？

第1个互斥类有7个微命令，要留出1个状态表示不操作，所以需要表示8种不同的状态，故需要3个二进制位。

故操作控制字段的总位数为 $3 + 2 + 4 + 3 + 3 = 15$ 位

以此类推，后面4个互斥类各需要表示4、13、6、7种不同的状态，分别对应2、4、3、3个二进制位。

Tips: 若采用直接编码方式，则控制字段需要33位

## 优:可以缩短微指令的字长

缺:要通过停码电路后才能发出微命令,比直接编码慢

(3) 字段间接编码方式
一个字段的某些微命令需由另一个字段中的某些微命令来解释，由于不是靠字段直接译码发出的微命令，故称为字段间接编码，又称隐式编码。

![](images/p01_da64743836a11272fd1b2e49ec5ab8d045331293daa48c7b88c4921d0698ea0c.jpg)

优:可进一步缩短微指令字长
缺:削弱了微指令的并行控制能力

③微指令的地址形成方式

<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;">
取指周期-微程序控制器的节拍安排
$T_0$ PC → MAR
$T_0$ 1 → R
微指令a
$T_1$ Ad (CMDR) → CMAR → 用当前微指令的下地址表示找到下一条微指令
$T_2$ M (MAR) → MDR
$T_2$ (PC) + 1 → PC
微指令b
$T_3$ Ad (CMDR) → CMAR
$T_4$ MDR → IR
微指令c
$T_5$ OP (IR) → 微地址形成部件 → CMAR
取指周期最后一条微指令完成后，用一个特殊的微操作确定执行周期的微程序首地址
</div>

1. 微指令的 下地址字段 指出 微指令格式中设置一个下地址字段，由微指令的下地址字段直接指出后继微指令的地址，这种方式又称为断定方式。

2. 根据机器指令的操作码形成 当机器指令取至指令寄存器后，微指令的地址由操作码经微地址形成部件形成。

3. 增量计数器法 (CMAR) + 1 → CMAR

4. 分支转移 转移方式：指明判别条件；转移地址：指明转移成功后的去向。

<table><tr><td>操作控制字段</td><td>转移方式</td><td>转移地址</td></tr></table>

5. 通过测试网络

6. 由硬件产生微程序入口地址
第一条微指令地址 由专门 硬件 产生（用专门的硬件记录取指周期微程序首地址）
中断周期 由 硬件 产生 中断周期微程序首地址（用专门的硬件记录）

## 3. 微程序控制单元的设计

①分析每个阶段的微操作序列

②写出对应机器指令的微操作命令及节拍安排

(1) 写出每个周期所需要的微操作(参照硬布线)

(2)补充微程序控制器特有的微操作：

每条微指令结束之后都需要进行a. 取指周期：

Ad (CMDR) → CMAR

OP (IR) → 微地址形成部件 → CMAR

取指周期的最后一条微指令完成后，要根据指令操作码确定其执行周期的微程序首地址每条微指令结束之后都需要进行b. 执行周期：

Ad(CMDR) → CMAR

## ③确定微指令格式

根据微操作个数决定采用何种编码方式，以确定微指令的操作控制字段的位数。根据CM中存储的微指令总数，确定微指令的顺序控制字段的位数。最后按操作控制字段位数和顺序控制字段位数就可确定微指令字长。

④确定微指令码点、

## 4. 微程序设计的分类

1. 静态微程序设计和动态微程序设计

静态 微程序无需改变，采用 ROM

动态 通过 改变微指令 和 微程序 改变机器指令有利于仿真，采用 EPROM

2. 毫微程序设计

毫微程序设计的基本概念

微程序设计 用 微程序解释机器指令

毫微程序设计 用 毫微程序解释微程序

毫微指令与微指令的关系好比 微指令与机器指令的关系

<table><tr><td>类别对比项目</td><td>微程序控制器</td><td>硬布线控制器</td></tr><tr><td>工作原理</td><td>微操作控制信号以微程序的形式存放在控制存储器中,执行指令时读出即可</td><td>微操作控制信号由组合逻辑电路根据当前的指令码、状态和时序,即时产生</td></tr><tr><td>执行速度</td><td>慢</td><td>快</td></tr><tr><td>规整性</td><td>较规整</td><td>烦琐、不规整</td></tr><tr><td>应用场合</td><td>CISC CPU</td><td>RISC CPU</td></tr><tr><td>易扩充性</td><td>易扩充修改</td><td>困难</td></tr></table>

## Part 6 指令流水线

## 1. 指令流水线的基本概念和性能指标

设取指、分析、执行3个阶段的时间都相等,用t表示则执行n条指令顺序执行方式总耗时: $T=n\times3t=3n t$

<table><tr><td>取指k</td><td>分析k</td><td>执行k</td><td>取指k+1</td><td>分析k+1</td><td>执行k+1</td></tr></table>

传统冯·诺依曼机采用顺序执行方式，又称串行执行方式

优：控制简单，硬件代价小

缺: 拍令执行速度较慢, 在任何时候, 处理机中只有一条指令在执行, 各功能部件利用率很低

一次重叠方式： $T = {3t} + \left( {n - 1}\right)  \times  {2t} = \left( {1 + {2n}}\right) t$

<table><tr><td rowspan="2" colspan="4"></td><td>取指k+2</td><td>分析k+2</td><td>执行k+2</td></tr><tr><td>取指k+1</td><td>分析k+1</td><td>执行k+1</td></tr><tr><td>取指k</td><td>分析k</td><td>执行k</td><td></td><td></td><td></td><td></td></tr></table>

优：程序执行时间缩短了 $\frac{1}{2}$ ，各功能部件利用率明显提高

缺:需要付出硬件上较大开销的代价,控制过程也比顺序执行更多乐

二次重叠方式: $T = 3t + (n-1) \times t = (2+n)t$

<table><tr><td rowspan="2" colspan="2"></td><td>取指k+2</td><td>分析k+2</td><td>执行k+2</td></tr><tr><td>取指k+1</td><td>分析k+1</td><td>执行k+1</td></tr><tr><td>取指k</td><td>分析k</td><td>执行k</td><td></td><td></td></tr></table>

优：与顺序执行方式相比，指令执行时间缩短了言流水线的表示方法：

① 指令执行过程图：

<table><tr><td rowspan="3">第k+2条指令 $I_{k+2}$ 第k+1条指令 $I_{k+1}$ 第k条指令 $I_k$ </td><td rowspan="2"></td><td></td><td>取指 $k+2$ </td><td>分析 $k+2$ </td><td>执行 $k+2$ </td></tr><tr><td>取指 $k+1$ </td><td>分析 $k+1$ </td><td>执行 $k+1$ </td><td></td></tr><tr><td>取指k</td><td>分析k</td><td>执行k</td><td></td><td></td></tr></table>

![](images/p01_3e6e341840c57ff0e621ea4127222c1078e3015d3d79b307c7fffb8f92687495.jpg)

一条指令的执行分为 $k$ 个阶段，每个阶段耗时 $\Delta t$ ，一般取 $\Delta t =$ 一个时钟周期

(2)加速比:完成同一批任务,不使用流水线所用的时间与使用流水线所用时间之比

$$
S = \frac {I _ {0}}{T _ {k}} > \mathrm{顺序执行所用时间}
$$

理想情况下，流水线的时空图如下：

![](images/p01_b7efa3b641d0be29906f2a9eaa5f77eee659e99bc9bfdfa46d117f95c49eae8a.jpg)

单独完成一个任务耗时为 $k\Delta t$ ，则顺序完成n个任务耗时 $T_0 = nk\Delta t$

$$
T _ {k} = (k + n - 1) \Delta t
$$

实际加速比为

$$
S = \frac {k n \Delta t}{(k + n - 1) \Delta t} = \frac {k n}{k + n - 1}
$$

③效率: 流水炙的设备的利用率

$E = \frac{n \text{个任务占用} k \text{时空区有效面积}}{n \text{个任务所用时间与} k \text{个流水段所围成的时空区总面积}} = \frac{T_0}{k T_k}$

理想情况下，流水线的时空图如下：

![](images/p01_036c0020a33949ce4f6bbb3a292908e8a82fabe20eead937f96b24c0c7bd79f1.jpg)

当连续输入的任务 $n\to\infty$ 时，最高效率为 $E_{max}=1$ 。

## 2. 指令流水线的影响因素和分类

①机器周期的设置：

![](images/p01_86461fd8e12f94b485ec1864ff46ba335516723448f133796761b9aee780dd6c.jpg)  
为方便流水线的设计，将每个阶段的耗时取成一样，以最长耗时为准。即此处应将机器周期设置为100ns。

流水线每一个功能段部件后面都要有一个缓冲寄存器，或称为锁存器，其作用是保存本流水段的执行结果，提供给下一流水段使用。

## ②影响流水线的因素：

结构冲突(资源冲突): 多条指令在同一时刻争用同一资源而形成的冲突

![](images/p01_89d4622ca3e30c0cd3916ffa7d015664721c539216062eaf2b2a788e82eddf00.jpg)

2. 资源重复配置：数据存储器+指令存储器

## 数据相关(数据冲突): 在一个程序中, 存在必须导前一个指令执行完才能执行后一个指令的情况

![](images/p01_0fc0c6351609193f44428b599c6802f83e40ad5f32712577974c25cdc89762a1.jpg)

## 解决办法:

1. 把遇到数据相关的指令及其后续指令都暂停一至几个时钟周期，直到数据相关问题消失后再继续执行。可分为硬件阻塞(stall)和软件插入“NOP”两种方法。

3. 编译优化：通过编译器调整指令顺序来解决数据相关。

## 控制相关(控制冲突): 当流水线遇到转移指令和其他改变 PC 值的指令而造成断流

![](images/p01_fa7f0b05dcacfa8116a7cdff7f461636cf87cdcd734191e701d2f5985e5e6cfa.jpg)

## 解决办法:

1. 转移指令分支预测。简单预测（永远猜ture或false）、动态预测（根据历史情况动态调整）

2. 预取转移成功和不成功两个控制流方向上的目标指令

3. 加快和提前形成条件码

4. 提高转移方向的猜准率

## ③流水笼的分类

## 1. 部件功能级、处理机级和处理机间级流水线

根据流水线使用的级别的不同，流水线可分为部件功能级流水线、处理机级流水线和处理机间流水线。部件功能级流水就是将复杂的算术逻辑运算组成流水线工作方式。例如，可将浮点加法操作分成求阶差、对阶、尾数相加以及结果规格化等4个子过程。

处理机级流水是把一条指令解释过程分成多个子过程，如前面提到的取指、译码、执行、访存及写回5个子过程。

处理机间流水是一种宏流水，其中每一个处理机完成某一专门任务，各个处理机所得到的结果需存放在与下一个处理机所共享的存储器中。

## 2. 单功能流水线和多功能流水线

按流水线可以完成的功能，流水线可分为单功能流水线和多功能流水线。

单功能流水线指只能实现一种固定的专门功能的流水线；

多功能流水线指通过各段间的不同连接方式可以同时或不同时地实现多种功能的流水线。

## 3. 动态流水线和静态流水线

按同一时间内各段之间的连接方式，流水线可分为静态流水线和动态流水线。

静态流水线指在同一时间内，流水线的各段只能按同一种功能的连接方式工作。

动态流水线指在同一时间内，当某些段正在实现某种运算时，另一些段却正在进行另一种运算。这样对提高流水线的效率很有好处，但会使流水线控制变得很复杂。

## 4. 线性流水线和非线性流水线

按流水线的各个功能段之间是否有反馈信号，流水线可分为线性流水线与非线性流水线。

线性流水线中，从输入到输出，每个功能段只允许经过一次，不存在反馈回路。

非线性流水线存在反馈回路，从输入到输出过程中，某些功能段将数次通过流水线，这种流水线适合进行线性递归的运算。

## ④流水线的多发技术

超标量技术：

![](images/p01_1696f816687cf4af1c5552bcb3ef09c7cd8fa676ebca8354dce1f3c4be82454a.jpg)

不能调整指令的执行顺序

每个周期内司并发执行多余独立指令，要配置多个功能部件

![](images/p01_e042585d8579188b6a84f12effd07ee554f1bcb8440f6a1556b86fdbd8cc703c.jpg)

不能调整拍令的执行顺序
流水线速度是原来的3倍

![](images/p01_5f7eb4a165aa2da8b4b757979a617747f36e960bb997e7dc0bcc8b889f56e88c.jpg)

由编伴程序挖掘出指令间潜在的并行性
将多朱能并行操作的指令合成一条
具有多个操作码字段的超长指令字
采用多个处理部件

## 3.五段式指令流水线

①运算类指令的执行过程

![](images/p01_3506dc6255550b738923b77dc3c705a13eea67505584df3b7492d6d69781523a.jpg)  
①IF取指 → ②ID译码&取数 → ③EX执行 → ④M访存 → ⑤WB写回寄存器

注： $R_{s}$ 指源操作数（source） $R_{d}$ 指目的操作数（destination）

运算类指令
IF: 根据PC从指令Cache取指令至IF段的锁存器
ID: 取出操作数至ID段锁存器
EX: 运算, 将结果存入EX段锁存器
M: 空段
WB: 将运算结果写回指定寄存器

## ②LOAD指令执行过程

![](images/p01_718f9ad6104fd21d22c198dd480b3c314e1c962266f329ac260526825fa34cf4.jpg)

IF：根据PC从指令Cache取指令至IF段的锁存器

ID: 将基址寄存器的值放到锁存器A, 将偏移量的值放到Imm

## LOAD指令

EX：运算，得到有效地址

M：从数据Cache中取数并放入锁存器  
WB：将取出的数写回寄存器

①IF取指 → ②ID译码&取数 → ③EX 执行 → ④M访存 → ⑤WB写回寄存器
指令的汇编格式 功能
LOAD Rd,996(Rs) (996+(Rs))→Rd 通常，RISC “存数STOP”
或简写为： 基址寻址
LOAD Rd.mem (mem)→Rd

## ②STORE指令执行过程

![](images/p01_bc9fa2d54edd60c854fbe183b7845b67416223ad852028ecded56d14a1878832.jpg)

通常，RISC处理器只有“取数LOAD”和“存数STORE”指令才能访问主存

①IF取指 → ②ID译码&取数 → ③EX执行 → ④M访存 → ⑤WB写回寄存器
指令的汇编格式    功能
STORE Rs,996(Rd)    Rs→(996+(Rd))

## STORE指令

IF：根据PC从指令Cache取指令至IF段的锁存器  
ID：将基址寄存器的值放到锁存器A，将偏移量的值放到Imm。将要存的数放到B  
EX：运算，得到有效地址。并将锁存器B的内容放到锁存器Store。  
M：写入数据Cache  
WB：空段

或简写为:
STORE Rs,mem    Rs→(mem)

## ④条件转移指令的执行过程

![](images/p01_ca0071d59d4103bf3650cd3913e6b41d93e9904c63f936852b3b2dbabeb83255.jpg)

①IF取指 → ②ID译码&取数 → ③EX执行 → ④M访存 → ⑤WB写回寄存器

功能

条件转移指令

## 转移类指令常采用相对寻址

IF：根据PC从指令Cache取指令至IF段的锁存器

ID：进行比较的两个数放入锁存器A、B；偏移量放入Imm

EX: 运算，比较两个数

指令的汇编格式
beq Rs, Rt, #偏移量
bne Rs, Rt, #偏移量

M: 将目标PC值写回PC（左图没画全）
WB: 空段

很多教材把写回PC的功能段称为“WrPC段”，其耗时比M段更短，可安排在M段时间内完成

注：通常在IF段结束止之后PC就会自动 + “1”

若 $(Rs)==(Rt)$ ，则 $(PC)+$ 指令字长+ $(偏移量\times指令字长)\rightarrow PC$ ；否则 $(PC)+$ 指令字长 $\rightarrow PC$ 若 $(Rs) !=(Rt)$ ，则 $(PC)+$ 指令字长+ $(偏移量\times指令字长)\rightarrow PC$ ；否则 $(PC)+$ 指令字长 $\rightarrow PC$

## ⑤无条件转移指令的执行过程

![](images/p01_b1251cbf24dba4ab39e2eb13d909f43015edc9004d38a0af69743125c5ee5618.jpg)  
①IF取指 → ②ID译码&取数 → ③EX执行 → ④M访存 → ⑤WB写回寄存器

指令的汇编格式 功能
jmp #偏移量 $\frac{(PC)+\text{指令字长}+(\text{偏移量}\times\text{指令字长})\rightarrow PC}{PC+“1”}$

## 转移类指令常采用相对寻址

## 无条件转移指令

IF：根据PC从指令Cache取指令至IF段的锁存器

ID: 偏移量放入 Imm

EX: 将目标PC值写回PC（左图没画全）
M: 空段

WB: 空段

“WrPC段”耗时比EX段更短，可安排在EX段时间内完成。WrPC段越早完成，就越能避免控制冲突。当然，也有的地方会在WB段时间内才修改PC的值

# Part 7 多处理器

1. 多处理器的基本概念

选择

① SISD(单指令流单数据流)

\- 特性{各指令只能并发,不能并行,每条指令处理一两个数据

不是数据级并行技术

\- 硬件组成{一个处理器}+一个主存储器

若采用指令流水线,需设置多个功能部件,采用多模块交叉存储

②SIMD(单指令流多数据流)

\- 特性s各指令只能并发,不能并行,但每条指令可同时处理多个有相同特征的数据是一种数据级并行技术

\- 硬件组成s一个指令控制部件(CU)+多个处理单元√执行单元+多个局部存

储器+一个主存储器

每个执行单元有各自的寄存器组、局部存储器、地址寄存器

(不同执行单元执行同一条指令,处理不同数据

③MISD(多指令流单数据流): 多条指令并行执行, 处理同一个数据 (不存在)
④MIND(多指令流多数据流):

特性
{
    各指令序列并行执行，分别处理多个不同的数据
    是一种线程级并行、甚至是线程级以上并行技术
}

![](images/p01_ed4b0b9febbc5d2b110ba5a769a6a2f459092e174d7b230cbe5ab45e2e8c8096.jpg)

⑤向量处理机(SIMD进阶)

一条指令的处理对象是“向量”

特性

擅长对向量型数据并行计算、浮点数运算，常被用

于超级计算机中，处理科学研究中巨大运算量

多个处理单元，多组“向量寄存器”

硬件组成

主存储器应采用“多个端口同时读取”的交叉多模块存储器

主存储器大小限定了机器的解题规模，因此要有大容量的、集中式的主存储器

## ⑥共享内存多处理器和多核处理器

![](images/p01_7e416e2b670b2093e07423578cdedf8f351c629f0d2cfa3dd4e29dd136bd54dd.jpg)

## 2. 硬件多线程

<table><tr><td colspan="4">硬件多线程</td></tr><tr><td></td><td>细粒度多线程</td><td>粗粒度多线程</td><td>同时多线程(SMT)</td></tr><tr><td>指令发射</td><td>轮流发射各线程的指令(每个时钟周期发射一个线程)</td><td>连续几个时钟周期,都发射同一线程的指令序列,流水线阻塞时,切换另一个线程</td><td>一个时钟周期内,同时发射多个线程的指令</td></tr><tr><td>线程切换频率</td><td>每个时钟周期切换一次线程</td><td>只有流水线阻塞时才切换一次线程</td><td>NULL</td></tr><tr><td>线程切换代价</td><td>低</td><td>高,需要重载流水线</td><td>NULL</td></tr><tr><td>并行性</td><td>指令级并行,线程间不并行</td><td>指令级并行,线程间不并行</td><td>指令级并行,线程级并行</td></tr></table>

Part I 总线概述

数据总线:同一时刻只能有一个部件发送数据,但可有多个部件接收数据
1. 总线的定义

一组能为多个部件分时共享的公共信息、传送线路

![](images/p01_ae7548241ec8bb57c50b23d2763d534de444e3b97afb46407a3b0987d6b3d972.jpg)

分时:同一时刻只允许有一个部件向总线发送信息.

共享: 这线上可以挂多个部件, 各个部件之间互相交换的信息都可以通过这组线路分时共享

2. 总线的特性

①机械特性:尺寸、形状、齿脚数、排列顺序

②电气特性:传输方向、有效的电平范围

③功能特性:每根传输线的功能

④时间特性: 信号的时序关系

3. 总线的分类

① 拨数据传输格式 {串行总线并行总线} 并行总线一定比串行总线速度更快 ×

![](images/p01_5611df5e0b1b229a467d7527fe25058c2bf4d5da30f3ee826c03f23ed2e1d233.jpg)

优：只需一条传输线，成本低廉。广泛应用于长距离传输，应用于计算机内部时，可以节省布线空间

缺: 在数据发送和接收时,要进行拆卸和装配,要考虑串行一并行转换

![](images/p01_ced0746ce34eec01e503f752ad95b238b870afe5686a59756837b6deefdb8d9a.jpg)

优先级的逻辑时序比较简单,电路实现起来比较容易

缺: 信号线数量多,占用更多的布线空间,远距离传输成本高

② 拼总线功能连接部件{片内总线系统总线通信总线

片内总线是芯片内部的总线,是CPU芯片内部寄存器与寄存器、寄存器与ALU之间的公共连接线

通信总线是用于计算机系统之间或计算机系统与其他系统之间
传递信息的总线，也称外部总线

永先总线是计算机永先内部多功能部件之间相互连接的总线

→按传输信息不同s数据总线DB

地主总线AB

控制总线CB

1) 数据总线用来传输各功能部件之间的数据信息, 它是双向传输总线, 其位数与机器字长、存储字长有关。

2) 地址总线用来指出数据总线上的源数据或目的数据所在的主存单元或I/O端口的地址, 它是单向传输总线, 地址总线的位数与主存地址空间的大小有关。

3) 控制总线传输的是控制信息, 包括CPU送出的控制命令和主存 (或外设) 返回CPU的反馈信号。

## →结构:单总线结构:

![](images/p01_f65113d0e225de9267e9c447797255637a814baaded3eaaff6f7013b630a4f06.jpg)

\- 结构：CPU、主存、I/O设备（通过I/O接口）都连接在一组总线上，允许I/O设备之间、I/O设备和CPU之间或I/O设备与主存之间直接交换信息。

\- 优点：结构简单，成本低，易于接入新的设备。

\- 缺点：带宽低、负载重，多个部件只能争用唯一的总线，且不支持并发传送操作。

## 双总、线结构：

![](images/p01_f06bbec7b6a695b87aa7d1925a7edd871afc044438d65adeff4c10e64603febb.jpg)  
- 结构：双总线结构有两条总线，一条是主存总线，用于CPU、主存和通道之间进行数据传送；另一条是I/O总线，用于多个外部设备与通道之间进行数据传送。  
- 优点：将较低速的I/O设备从单总线上分离出来，实现存储器总线和I/O总线分离。

\- 缺点：需要增加通道等硬件设备。

## 三总线结构：

![](images/p01_edf193e621d9b32d503e165747e23f31b9dfeb51a5bf4d0ff6e8f53ddf868ef9.jpg)

\- 结构：三总线结构是在计算机系统各部件之间采用3条各自独立的总线来构成信息通路，这3条总线分别为主存总线、I/O总线和直接内存访问DMA总线。

\- 优点：提高了I/O设备的性能，使其更快地响应命令，提高系统吞吐量。

\- 缺点：系统工作效率较低。→3条线，同一时刻只能有1个工作

③ 拨时序控制方式 $\left\{\begin{array}{l} 同步总线 \\ 异步总线 \end{array}\right.$

# Part II 总线的性能指标

## 1. 总线的传输周期(总线周期)

包括申请阶段、寻址阶段、传输阶段、总末阶段 由若干总线时钟周期构成

## 2. 总线时钟周期

即机器的时钟周期

3. 总先的工作频率 = 总线周期的倒数

总线周期 $= N$ 个时钟周期,则工作频率 $=$ 时钟频率 $/N$

指一秒内传送几次数据

## 4. 总线的时钟频率二时钟周期的倒数

时钟周期为T则时钟频率=1/t 指一秒内有多少个时钟周期

## 5.总线亮度

指总线上同时能够传输的数据位数 = 数据总线根数

## 6. 总线带宽

即总线的数据传输率,单位时间内总线上可传输数据的位数

单位: 字节/秒 (B/s)

$$
\begin{array}{r l} {\mathrm{总线带宽}} & {= \mathrm{总线工作频率} \times \mathrm{总线亮度(bit/s)}} \\ & {= \mathrm{总线工作频率} \times \mathrm{总线亮度/8(B/s)}} \\ & {= \mathrm{总线亮度/总线周期(bit/s)}} \end{array}
$$

注：总线带宽是指总线本身所能达到的最高传输速率。

在计算实际的有效数据传输率时，要用实际传输的数据量除以耗时。

例. 某同步总线采用数据线和地址线复用方式，其中地址/数据线有32根，总线时钟频率为66MHz，每个时钟周期传送两次数据(上升沿和下降沿各传送一次数据)。

1）该总线的最大数据传输率（总线带宽）是多少？

2）若该总线支持突发（猝发）传输方式，传输一个地址占用一个时钟周期，则一次“主存写”总线事务传输128位数据所需要的时间至少是多少？

1) 每个时钟周期传送两次数据 $\rightarrow$ 总线工作频率是时钟频率的两倍

总线工作频率 = 2 × 66MHz = 132MHz

总线宽度 = 32bit = 4B

$$
\text {总线带宽} = \text {总线工作频率} \times \text {总线宽度} = 1 3 2 \times 4 \mathrm{MB/s} = 5 2 8 \mathrm{MB/s}
$$

2) 突发(猝发)传输方式：一次总线事务中，主设备只需给出一个首地址，从设备就能从首地址开始的若干连续单元读出或写入多个数据。

发送首地址占用1个时钟周期，128位数据需传输4次，占用2个时钟周期

$$
\text {一个时钟周期} = 1 / 6 6 \mathrm{MHz} \approx 1 5 \mathrm{ns} \quad \text {总耗时} = (1 + 2) \times 1 5 \mathrm{ns} = 4 5 \mathrm{ns}
$$

## 速度？

## 总线带宽 = 总线工作频率 × 总线宽度（bit/s）

1. 工作频率相同时，串行总线传输速度比并行总线慢。

2. 并行总线的工作频率无法持续提高，而串行总线可以通过不断提高工作频率来提高传输速度，最终超过并行总线。

![](images/p01_6b33fc046a3d1c3f747131960de3592c5f82e1c8b7e11bf9b10bf166d44cced0.jpg)

![](images/p01_994b746facea85e43b06e1f9568378a0955fcfec60025a37ee3175f0acf466c7.jpg)

## 7. 总线复用

指一种信号在不同的时间传输不同的信息、

## 8. 信号残数

地址总线数+数据总线数+控制总线数

# Part Ⅲ总线操作和定时

## 1. 总线传输的四个阶段

1）申请分配阶段：由需要使用总线的主模块（或主设备）提出申请，经总线仲裁机构决定将下一传输周期的总线使用权授予某一申请者。也可将此阶段细分为传输请求和总线仲裁两个阶段。

2）寻址阶段：获得使用权的主模块通过总线发出本次要访问的从模块的地址及有关命令，启动参与本次传输的从模块。

3）传输阶段：主模块和从模块进行数据交换，可单向或双向进行数据传送。

4）结束阶段：主模块的有关信息均从系统总线上撤除，让出总线使用权。

## 2.总线定时

## ①同步通信：由统一时钟控制数据传送

总线控制器采用一个统一的时钟信号来协调发送和接收双方的传送定时关系。

![](images/p01_971d9757455e1365ed656ca0cb9c71cb970e8499bcde8171bd562b47ecfcb2bd.jpg)  
假设：CPU作为主设备，某个输入设备作为从设备  
1）CPU在T1时刻的上升沿给出地址信息

2）在T2的上升沿给出读命令（低电平有效），与地址信息相符合的输入设备按命令进行一系列的内部操作，且必须在T3的上升沿来之前将CPU所需的数据送到数据总线上。

3）CPU在T3时钟周期内，将数据线上的信息传送到其内部寄存器中。

4）CPU在T4的上升沿撤销读命令，输入设备不再向数据总线上传送数据，撤销它对数据总线的驱动。

如果从设备跟不上节奏，在T3给不出数据，就哦豁了\~

若干时钟产生相等的时间间隔,每个时间间隔构成一个总发周期

在一个总线周期中，发送方和接收方可进行一次数据传送

优:传送速度快,具有较高的传输速率,总线控制逻辑简单

缺: 主从设备属于强制性同步, 不能及时进行数据通信的有效性考验, 可靠性较差

适用:总线长度较短及总线所涉部件的存取时间较近的系统

②异步走时方式：

在异步定时方式中，没有统一的时钟，也没有固定的时间间隔，完全依靠传送双方相互制约的“握手”信号来实现定时控制。

主设备提出交换信息的“请求”信号，经接口传送到从设备；从设备接到主设备的请求后，通过接口向主设备发出“回答”信号。

根据 “请求” 和 “回答” 信号的撤销是否互锁，分为以下3种类型。

1）不互锁方式

2）半互锁方式

3）全互锁方式

优点：总线周期长度可变，能保证两个工作速度相差很大的部件或设备之间可靠地进行信息交换，自动适应时间的配合。

缺点：比同步控制方式稍复杂一些，速度比同步定时方式慢。

![](images/p01_d17d2dec4b3a7c2e69539adfcde4bcaa6ea629c9a3b7944348dd0ed0de1231a8.jpg)

1）不互锁方式 速度最快 可靠性最差

主设备发出 “请求” 信号后，不必等到接到从设备的 “回答” 信号，而是经过一段时间，便撤销 “请求” 信号。

而从设备在接到“请求”信号后，发出“回答”信号，并经过一段时间，自动撤销“回答”信号。双方不存在互锁关系。

![](images/p01_ad35afba69c3d5ba87eaeb4b967c76326c1e80cb1c9bcd545a0c8ab955c45536.jpg)

2）半互锁方式

主设备发出 “请求” 信号后，必须待接到从设备的 “回答” 信号后，才撤销 “请求” 信号，有互锁的关系。

而从设备在接到 “请求” 信号后，发出 “回答” 信号，但不必等待获知主设备的 “请求” 信号已经撤销，而是隔一段时间后自动撤销 “回答” 信号，不存在互锁关系。

![](images/p01_1bd67610f9071cac01f7bfbff5e56517b37a34655bb49c2cd261fc74801497a5.jpg)

3）全互锁方式 最可靠 速度最慢

主设备发出 “请求” 信号后，必须待从设备 “回答” 后，才撤销 “请求” 信号；

从设备发出 “回答” 信号，必须待获知主设备 “请求” 信号已撤销后，再撤销其 “回答” 信号。双方存在互锁关系。

③半同步通信

半同步通信：统一时钟的基础上，增加一个“等待”响应信号WAIT

![](images/p01_668275ca4ad10d9bb766ad485a3e846b5ffc679db8ac37b21af4277ff33bd57a.jpg)

## ④分离式通信

分离式通信的一个总线传输周期

子周期1 主模块申请占用总线，使用完后放弃总线的使用权

子周期2 从模块申请占用总线，将各种信息送至总线上

特点:

1. 各模块均有权申请占用总线

2. 采用同步方式通信，不等对方回答

3. 各模块准备数据时，不占用总线

4. 总线利用率提高

1. 输入输出系统和 I/O 控制方式

![](images/p01_f38713dc8a566a934ef6c5f428f684fae29e00c3892867be94b1a3cb1971caa9.jpg)

负责协调主机与外部设备之间的数据传输

![](images/p01_ed6936b8006644d41d54a408afed5f03b9072250a71178b9431375e21231edc9.jpg)

程序查询方式: CPU不断轮调检查I/O控制器中的“状态寄存器”, 检测到状态为“已完成”后, 再从数据寄存器中输出数据

![](images/p01_ae61d955dfa9ba2c4332e89ccaaddd28edcada8278eb62eb1397443e7a1e544c.jpg)

程序中断方式:等待键盘I/O时,CPU可以先去执行其他程序,键盘I/O完成后,I/O控制器向CPU发出中断请求,CPU响应中断请求,并取走输入数据

![](images/p01_c8d44e1f18b8bdfd128b8e1ad3de19b3babe3b5a2e93cf47e1770d39e5caa283.jpg)

## ② DMA控制方式

![](images/p01_b95fda4e5b2fb6225b5c9fbb2556efb02406a3b596fde5e699bc9fb33d6daaa9.jpg)

DMA控制方式:主存与高速I/O设备之间有一条DMA总线、CPU向DMA接口发出“读/写”命令,并指明主存地址、磁盘地址、读写数据量等参数

DMA接口自动控制磁盘与主存的数据读写,每完成一整次数据读写,才向CPU发出一次中断请求

## ③通道控制方式

![](images/p01_46499466f1bed4dba0c70d4c41f5e297af06d137104397364c0430122481e5e8.jpg)

## ④ I10系统的基本组成

I10硬件：I10接口、I10总线外部设备等

![](images/p01_16a6c4c68bedcbcaf5d93a9e56ffe5be030431b7f1d2d304f1594c176639c7a1.jpg)

I10 软件：驱动设备、用户程序等

![](images/p01_0adade8423a549e688ddddc6fde520912f75ddb763d75e6bd75b46e3d82c0f31.jpg)

2. 外部设备 $s$ 输入设备: 向计算机系统输入命令、文本等信息的部件

输出设备: 将计算机系统中的信息、输出到计算机外部进行显示、交换等部件
外存设备: 除计算机内存及CPU缓存等以外的存储器

①输入设备：

![](images/p01_8b95ecbd4a2f247fd42477ed4feb237e08fa78a91147cb00f6b254c4ebe40cd9.jpg)

键盘是最常用的输入设备，通过它可发出命令或输入数据。每个键相当于一个开关，当按下键时，电信号连通；当松开键时，弹簧把键弹起，电信号断开。

键盘输入信息可分为3个步骤:

①查出按下的是哪个键；

②将该键翻译成能被主机接收的编码，如ASCII码；

③将编码传送给主机。

鼠标是常用的定位输入设备，它把用户的操作与计算机屏幕上的位置信息相联系。常用的鼠标有机械式和光电式两种。

工作原理：

当鼠标在平面上移动时，其底部传感器把运动的方向和距离检测出来，从而控制光标做相应运动。

![](images/p01_c0bbf3bc55d40f938bd3617b73295de6739630c578b307578861b1600be50a43.jpg)

## ②输出设备：

显示器

<table><tr><td>屏幕大小</td><td>以对角线长度表示,常用的有12~29英寸等。</td></tr><tr><td>分辨率</td><td>所能表示的像素个数,屏幕上的每一个光点就是一个像素,以宽、高的像素的乘积表示,例如, $800 \times 600$ 、 $1024 \times 768$ 和 $1280 \times 1024$ 等。</td></tr><tr><td>灰度级</td><td>灰度级是指黑白显示器中所显示的像素点的亮暗差别,在彩色显示器中则表现为颜色的不同,灰度级越多,图像层次越清楚逼真,典型的有8位(256级)、16位等。n位可以表示2n种不同的亮度或颜色。</td></tr><tr><td>刷新</td><td>光点只能保持极短的时间便会消失,为此必须在光点消失之前再重新扫描显示一遍,这个过程称为刷新。刷新频率:单位时间内扫描整个屏幕内容的次数,按照人的视觉生理,刷新频率大于30Hz时才不会感到闪烁,通常显示器刷新频率在60~120Hz。</td></tr><tr><td rowspan="2">显示存储器(VRAM)</td><td>也称刷新存储器,为了不断提高刷新图像的信号,必须把一帧图像信息存储在刷新存储器中。其存储容量由图像分辨率和灰度级决定,分辨率越高,灰度级越多,刷新存储器容量越大。</td></tr><tr><td>VRAM容量 = 分辨率 × 灰度级位数VRAM带宽 = 分辨率 × 灰度级位数 × 帧频</td></tr></table>

![](images/p01_c64874d9b9fa2914f334e438005d3c667b7468bbb824091f90ef06e893756c38.jpg)

## 打印机：

<table><tr><td colspan="2">按印字原理不同可分为</td></tr><tr><td>击打式打印机:利用机械动作使印字机构与色带和纸相撞而打印字符优:设备成本低印字质量好缺:噪声大速度慢</td><td>如:机打发票银行回执单(防伪性好)</td></tr><tr><td>非击打式打印机:采用电、磁、光、喷墨等物理、化学方法来印刷字符优:速度快噪声小缺:成本高</td><td></td></tr></table>

<table><tr><td colspan="2">按打印机工作方式不同可分为</td></tr><tr><td>串行打印机:</td><td>逐字打印速度慢</td></tr><tr><td>行式打印机:</td><td>逐行打印速度快</td></tr></table>

<table><tr><td>按工作方式可分为</td></tr><tr><td>针式打印机原理:在联机状态下,主机发出打印命令,经接口、检测和控制电路,间歇驱动纵向送纸和打印头横向移动,同时驱动打印机间歇冲击色带,在纸上打印出所需内容。特点:针式打印机擅长“多层复写打印”,实现各种票据或蜡纸等的打印。它工作原理简单,造价低廉,耗材(色带)便宜,但打印分辨率和打印速度不够高。</td></tr><tr><td>喷墨式打印机原理:带电的喷墨雾点经过电极偏转后,直接在纸上形成所需字形。彩色喷墨打印机基于三基色原理,即分别喷射3种颜色墨滴,按一定的比例混合出所要求的颜色。特点:打印噪声小,可实现高质量彩色打印,通常打印速度比针式打印机快;但防水性差,高质量打印需要专用打印纸。</td></tr><tr><td>激光打印机原理:计算机输出的二进制信息,经过调制后的激光束扫描,在感光鼓上形成潜像,再经过显影、转印和定影,便在纸上得到所需的字符或图像。特点:打印质量高、速度快、噪声小、处理能力强;但耗材多、价格较贵、不能复写打印多份,且对纸张的要求高。激光打印机是将激光技术和电子显像技术相结合的产物。感光鼓(也称为硒鼓)是激光打印机的核心部件。</td></tr></table>

![](images/p01_5dc4dfe95d849724df940110cdc96d5917a28ddd8a0effb2987f0fb78a5492a1.jpg)

## Part II I/O接口

## 1. 工口进口的作用

\- 数据缓冲：通过数据缓冲寄存器（DBR）达到主机和外设工作速度的匹配

\- 错误或状态监测：通过状态寄存器反馈设备的各种错误、状态信息，供CPU查用

\- 控制和定时：接收从控制总线发来的控制信号、时钟信号

\- 数据格式转换：串-并、并-串等格式转换

\- 与主机和设备通信：实现主机—I/O接口—I/O设备之间的通信

## 2. 工口接口的结构

## 3. I/O接口工作原理

![](images/p01_4ec41bfa0f590971c02e75da0d47e3b2daac27d9b92b3956a1511920afa032be.jpg)

①发命令：发送命令字到I/O控制寄存器，向设备发送命令（需要驱动程序的协助）
②读状态：从状态寄存器读取状态字，获得设备或I/O控制器的状态信息
③读/写数据：从数据缓冲寄存器发送或读取数据，完成主机与外设的数据交换

## 如何确定要操作的设盘？

每个设备对应一组寄存器，操作不同的寄存器就是操作不同的设备

## 4. 携口与端口

I0端口是指接口电路中可以被CPU直接访问的寄存器

接口s端口s数据端口 读&与
控制端口 写
状态端口 读
控制逻辑

每一个端口对应一个端口地址
CPU通过端口地址访问端口

## 5. 统一编址 VS 独立编址

![](images/p01_6801fb62495e61ebb1586adb57d9652d736b472ed84fc342cf416324ce8b39ec.jpg)

## 1. 统一编址

把I/O端口当做存储器的单元进行地址分配，用统一的访存指令就可以访问I/O端口，又称存储器映射方式。

靠不同的地址码区分内存和I/O设备，I/O地址要求相对固定在地址的某部分。

优点：

不需要专门的输入/输出指令，所有访存指令都可直接访问端口，程序设计灵活性高

端口有较大的编址空间

读写控制逻辑电路简单

缺点：

端口占用了主存地址空间，使主存地址空间变小外设寻址时间长（地址位数多，地址译码速度慢）

## 6. I/O接口的分类

按数据传送方式可分为

并行接口：一个字节或一个字所有位同时传送。

串行接口：一位一位地传送。→USB

按主机访问I/O设备的控制方式可分为

程序查询接口

中断接口

DMA接口

按功能选择的灵活性可分为

可编程接口

不可编程接口

注：这里所说的数据传送方式指的是外设和接口一侧的传送方式，而在主机和接口一侧，数据总是并行传送的。接口要完成数据格式转换。

## 2. 独立编址

I/O端口地址与存储器地址无关，独立编址CPU需要设置专门的输入/输出指令访问端口，又称I/O映射方式。靠不同的指令区分内存和I/O设备。

优点：

使用专用I/O指令，程序编制清晰  
I/O端口地址位数少，地址译码速度快  
I/O端口的地址不占用主存地址空间

缺点：

I/O指令类型少，一般只能对端口进行传送操作，程序设计灵活性差

需要CPU提供存储器读/写、I/O设备读/写两组控制信号，增加了控制逻辑电路的复杂性

## 1. 程序查询方式

## Part III I/O方式

![](images/p01_0d6cf18780f2c94bfba2db30520243a74971d7fc7702e205ccb381861b674c13.jpg)

CPU一旦启动I/O，必须停止现行程序的运行，并在现行程序中插入一段程序。主要特点：CPU有“踏步”等待现象，CPU与I/O串行工作。

优点：接口设计简单、设备量少。

缺点：CPU在信息传送过程中要花费很多时间用于查询和等待，而且在一段时间内只能和一台外设交换信息，效率大大降低。

例: 在程序查询方式的输入/输出系统中, 假设不考虑处理时间, 每一个查询操作需要100个时钟周期, CPU的时钟频率为50MHz。现有鼠标和硬盘两个设备, 而且CPU必须每秒对鼠标进行30次查询, 硬盘以32位字长为单位传输数据, 即每32位被CPU查询一次, 传输率为 $2 \times 2^{20} \mathrm{~B} / \mathrm{s}$ 。求CPU对这两个设备查询所花费的时间比率, 由此可得出什么结论?

## 时间角度：

一个时钟周期为 $1/{50}\mathrm{{MHz}} = {20}\mathrm{{ns}}$

一次查词耗时: $100 \times 20$ ns = 2000 ns

独占查询：CPU 100%的时间都在查询I/O状态，完全串行

1. 鼠林：

定时查询：在保证数据不丢失的情况下，每隔一段时间CPU就查询一次I/O状态。查询的间隔内CPU可以执行其他程序

每枚查词耗时: $30 \times 2000$ ns = 60000 ns

查询所花费时间比率: 60000ns/1s = 0.0067

对鼠标的查询基本不影响cpV性能

2: 硬盘：

自秒查词耗时: $(2 \times 2^{20} B / 4 B) \times 2000 \text{ns} \approx 1.05 \times 10^{9} \text{ns}$

时间比率: $1.05 \times 10^{9} \text{ns}/\text{IS} = 105\%$

CPU将全局时间用于对硬盘的查询也不能满足

磁盘传输要求

## 2. 中断的作用和原理

①中断的基本概念

程序中断是指在计算机执行现行程序的过程中，出现某些急需处理的异常情况或特殊请求，CPU暂时中止现行程序，而转去对这些异常情况或特殊请求进行处理，在处理完毕后CPU又自动返回到现行程序的断点处，继续执行原程序。

工作流程：

![](images/p01_1f3816f4b5c304fbacee035b6822e04aa74d3570442f531a9dcd73ef1a605f7e.jpg)

1. 中断请求

中断源向CPU发送中断请求信号。

2.中断响应

响应中断的条件。

中断判优：多个中断源同时提出请求时通过中断判优逻辑响应一个中断源。

3.中断处理

中断隐指令。→修改PC值
中断服务程序。

## ②中断请求分类

![](images/p01_cd37356449134120cc84f23c0c0ae8e8677a87f20ca310e1cf2bab3716471433.jpg)

非屏蔽中断：关中断时也会被响应（如：掉电）eg：强制关机

可屏蔽中断：关中断时不会被响应

IF=1表示开中断（允许中断）
IF=0表示关中断（不允许中断）

<table><tr><td>15</td><td>14</td><td>13</td><td>12</td><td>11</td><td>10</td><td>9</td><td>8</td><td>7</td><td>6</td><td>5</td><td>4</td><td>3</td><td>2</td><td>1</td><td>0</td></tr><tr><td></td><td></td><td></td><td></td><td>OF</td><td>DF</td><td>IF</td><td>TF</td><td>SF</td><td>ZF</td><td></td><td>AF</td><td></td><td>PF</td><td></td><td>CF</td></tr></table>

## ③中断请求标记—判断哪个设备发来的中断信号

为了记录中断事件并区分不同的中断源，中断系统需对每个中断源设置中断请求标记触发器INTR，当其状态为“1”时，表示中断源有请求。

这些触发器可组成中断请求标记寄存器，该寄存器可集中在CPU中，也可分散在各个中断源中。

中断请求标记寄存器

<table><tr><td>INTR1</td><td>INTR2</td><td>INTR3</td><td>INTR4</td><td>INTRn-1</td><td>INTRn</td></tr><tr><td>0</td><td>0</td><td>0</td><td>1</td><td>...</td><td>0</td></tr><tr><td>掉电</td><td>过热</td><td>鼠标</td><td>键盘</td><td>扫描仪</td><td>打印机</td></tr></table>

对于外中断，CPU是在统一的时刻即每条指令执行阶段结束前向接口发出中断查询信号，以获取I/O的中断请求，也就是说，CPU响应中断的时间是在每条指令执行阶段的结束时刻。

CPU响应中断必须满足以下3个条件：

① 中断源有中断请求。

② CPU允许中断即开中断。

③一条指令执行完毕，且没有更紧迫的任务。

## ④中断判优—优先处理哪个中断信号

中断判优既可以用硬件实现，也可用软件实现：

硬件实现是通过硬件排队器实现的，它既可以设置在CPU中，也可以分散在各个中断源中；软件实现是通过查询程序实现的。

<table><tr><td>INTR1</td><td>INTR2</td><td>INTR3</td><td>INTR4</td><td>INTRn-1</td><td>INTRn</td></tr><tr><td>0</td><td>0</td><td>0</td><td>1</td><td>...</td><td>0</td></tr><tr><td>掉电</td><td>过热</td><td>鼠标</td><td>键盘</td><td>扫描仪</td><td>打印机</td></tr></table>

![](images/p01_d51d000ba6622cfbec90c74d5f31eabd94b7338c1461d844861d3f12bde2ef6f.jpg)

## 优先级设置：

1. 硬件故障中断属于最高级,其次是软件中断

2.非屏蔽中断优于屏蔽中断

3. DMA请求优于I/O设备传送的中断请求

4.高速设备优于低速设备

5.输入设备优于输出设备

6. 实时设备优于普通设备

⑤中断处理过程

![](images/p01_51801b4b1734e0b96201a4362fdff6aa4f7af1d8bd9b03fdbe2273b2ef060adc.jpg)

中断隐指令的主要任务:

①关中断。在中断服务程序中，为了保护中断现场（即CPU主要寄存器中的内容）期间不被新的中断所打断，必须关中断，从而保证被中断的程序在中断服务程序执行完毕之后能接着正确地执行下去。

② 保存断点。为了保证在中断服务程序执行完毕后能正确地返回到原来的程序，必须将原来程序的断点（即程序计数器（PC）的内容）保存起来。可以存入堆栈，也可以存入指定单元。

③引出中断服务程序。引出中断服务程序的实质就是取出中断服务程序的入口地址并传送给程序计数器（PC）。

![](images/p01_8353b8726d9b5975fa0ef918248e4db7df4ccf3128b2b9ecf167b53747e251ca.jpg)

软件查询法

硬件向量法

## ⑥中断服务程序

中断服务程序的主要任务:

## ① 保护现场

保存通用寄存器和状态寄存器的内容（eg：保存ACC寄存器的值），以便返回原程序后可以恢复CPU环境。可使用堆栈，也可以使用特定存储单元。

## ② 中断服务(设备服务)

主体部分，如通过程序控制需打印的字符代码送入打印机的缓冲存储器中（eg：中断服务的过程中有可能修改ACC寄存器的值）

## ③ 恢复现场

通过出栈指令或取数指令把之前保存的信息送回寄存器中（eg：把原程序算到一般的ACC值恢复原样）

## ④中断返回

通过中断返回指令回到原程序断点处。

![](images/p01_6284b3b0e32ccf1b3c813a1a31aef3dc2e9b77f6ba2ff7b33eb0b72307eef48e.jpg)

## 3. 多重中断

![](images/p01_76e2620a801d49a3498fe1ee94523b70032899975961e2d5ee5150fdbce31641.jpg)  
(a) 单重中断

中断服 中断服 中断服
主程序 务程序1 务程序2 务程序3

![](images/p01_9454d94ea33813ae86e18e98e6b18dcdd0b94ca5b0ac45b43dc1d5755eaef5a1.jpg)

<table><tr><td></td><td>单重中断</td><td>多重中断</td></tr><tr><td rowspan="3">中断隐指令</td><td>关中断</td><td>关中断</td></tr><tr><td>保存断点(PC)</td><td>保存断点(PC)</td></tr><tr><td>送中断向量</td><td>送中断向量</td></tr><tr><td rowspan="7">中断服务程序</td><td>保护现场</td><td>保护现场和屏蔽字</td></tr><tr><td>-</td><td>开中断</td></tr><tr><td>执行中断服务程序</td><td>执行中断服务程序</td></tr><tr><td>-</td><td>关中断</td></tr><tr><td>恢复现场</td><td>恢复现场和屏蔽字</td></tr><tr><td>开中断</td><td>开中断</td></tr><tr><td>中断返回</td><td>中断返回</td></tr></table>

(b) 多重中断

## 中断屏蔽技术：

中断屏蔽技术主要用于多重中断，CPU要具备多重中断的功能，须满足下列条件。

① 在中断服务程序中提前设置开中断指令。

②优先级别高的中断源有权中断优先级别低的中断源。

每个中断源都有一个屏蔽触发器，1表示屏蔽该中断源的请求，0表示可以正常申请，所有屏蔽触发器组合在一起，便构成一个屏蔽字寄存器，屏蔽字寄存器的内容称为屏蔽字。

## 屏蔽字设置的规律：

1. 一般用‘1’表示屏蔽，‘0’表示正常申请

2. 每个中断源对应一个屏蔽字(在处理该中断源的中断服务程序时, 屏蔽寄存器中的内容为该中断源对应的屏蔽字)。

3. 屏蔽字中'1'越多，优先级越高。每个屏蔽字中至少有一个'1'(至少要能屏蔽自身的中断)。

![](images/p01_24896216b3c2f29679aeeac7527f0da2c4c74b7ab4f9a7bb7a0e75b4898c78cf.jpg)  
调整多重中断的优先级

![](images/p01_f43c5c8c5f9b32563d8d91ae807be53f6bb0b0f6fc971d9a55b0f3e506a9926d.jpg)

设某机有4个中断源A、B、C、D，其硬件排队优先次序为A>B>C>D，现要求将中断处理次序改为D>A>C>B。

1）写出每个中断源对应的屏蔽字。

2) 按下图所示的时间轴给出的4个中断源的请求时刻, 画出CPU执行程序的轨迹。设每个中断源的中断服务程序时间均为20us。

![](images/p01_68c3642ce8578c6a395dd0cd173015a651405df3ec5a36f98853fd041b1c5605.jpg)

<table><tr><td rowspan="2">中断源</td><td colspan="4">屏蔽字</td></tr><tr><td>A</td><td>B</td><td>C</td><td>D</td></tr><tr><td>A</td><td>1</td><td>1</td><td>1</td><td>0</td></tr><tr><td>B</td><td>0</td><td>1</td><td>0</td><td>0</td></tr><tr><td>C</td><td>0</td><td>1</td><td>1</td><td>0</td></tr><tr><td>D</td><td>1</td><td>1</td><td>1</td><td>1</td></tr></table>

中断源A的屏蔽字为1110  
中断源B的屏蔽字为0100  
中断源C的屏蔽字为0110  
中断源D的屏蔽字为1111

## 4. 程序中断方式

![](images/p01_293430e72b809d9511989cf6630498430182b10afddfe9007883b7a2a74cea29.jpg)

![](images/p01_4931c271424d744604487b7ccf9dafe1e827283c681cacacd90e21d0e18d75ec.jpg)

例: 假定CPU主频为50MHz，CPI为4。设备D采用异步串行通信方式向主机传送7位ASCII字符，通信规程中有1位奇校验位和1位停止位，从D接收启动命令到字符送入I/O端口需要0.5ms。请回答下列问题，要求说明理由。

1）每传送一个字符，在异步串行通信线上共需传输多少位？在设备D持续工作过程中，每秒钟最多可向I/O端口送入多少个字符？

2）设备D采用中断方式进行输入/输出，示意图如下：

![](images/p01_cc8ba8342b125449573e2cb3320b9a526cd1b5fde6a5b135ab50d85f2f43e17b.jpg)

I/O端口每收到一个字符申请一次中断，中断响应需10个时钟周期，中断服务程序共有20条指令，其中第15条指令启动D工作。若CPU需从D读取1000个字符，则完成这一任务所需时间大约是多少个时钟周期？CPU用于完成这一任务的时间大约是多少个时钟周期？在中断响应阶段CPU进行了哪些操作？

![](images/p01_62a1d28725bcb8e9e3431866343b04bb9a2233fc512466657978e1a115437053.jpg)

1. 关中断

2. 保存断点

2. 主频: 50MHz $\Longrightarrow$ 时钟周期: $1/50MHz = 20\mathrm{NS}$

3. 引出中断服务

0.5ms 对应 0.5ms/20ns = 25000 个时钟周期

>传1个字符时钟周期数为：

$$
2 5 0 0 0 + 1 0 + 1 5 \times 4 = 2 5 0 7 0
$$

程序

$\Rightarrow$ 完成任务需 $25070 \times 1000 = 25070000$ 个时钟周期
CPU完成任务所需 $1000 \times (10 + 20 \times 4) = 9 \times 10^{4}$ 个时钟周期

## 5. DMA 方式

## ①DMA控制器

![](images/p01_2f693cadcbab16a3ecc391e8cce132bae5c2218f16c224a3d75e0c2e1ef3384d.jpg)  
CPU向DMA控制器指明要输入还是输出；要传送多少个数据；数据在主存、外设中的地址。

传送前 {1) 接受外设发出的DMA请求（外设传送一个字的请求），并向CPU发出总线请求。  
2) CPU响应此总线请求，发出总线响应信号，接管总线控制权，进入DMA操作周期。  
传送时 {3) 确定传送数据的主存单元地址及长度，并能自动修改主存地址计数和传送长度计数。  
4) 规定数据在主存和外设间的传送方向，发出读写等控制信号，执行数据传送操作。  
传送后 5) 向CPU报告DMA操作的结束。

![](images/p01_cba9ce333cd0874989b90a7088fcfc3a9aaacf50507add5708c3b3b517c92461.jpg)

## ②DMA传送过程

## 已经反完一个数据

![](images/p01_0ff783b7e2e64f62470e8d2397e42f08537fa5814cc19a4e1d8e8e266d36d177.jpg)

![](images/p01_5df4f3cd6eaeaf1caadee01ba2936d49be962375c59e9e07898b1bd4090f97c8.jpg)

主存和DMA控制器之间有一条数据通路，因此主存和I/O设备之间交换信息时，不通过CPU。但当I/O设备和CPU同时访问主存时，可能发生冲突，为了有效地使用主存，DMA控制器与CPU通常采用以下3种方法使用主存。

(1) 停止CPU访问主存

(3) 周期挪用(周期窃取)

DMA 访问主存有三种可能:

CPU 此时不访存（不冲突）

CPU 正在访存（存取周期结束让出总线）

CPU 与 DMA 同时请求访存（I/O 访存优先）

## ③DMA方式特点、

主存和DMA接口之间有一条直接数据通路。

由于DMA方式传送数据不需要经过CPU，因此不必中断现行程序，I/O与主机并行工作，程序和传送并行工作。

DMA方式具有下列特点:

① 它使主存与CPU的固定联系脱钩，主存既可被CPU访问，又可被外设访问。

② 在数据块传送时，主存地址的确定、传送数据的计数等都由硬件电路直接实现。

③ 主存中要开辟专用缓冲区，及时供给和接收外设的数据。

④ DMA传送速度快，CPU和外设并行工作，提高了系统效率。

⑤ DMA在传送开始前要通过程序进行预处理，结束后要通过中断方式进行后处理。

<table><tr><td></td><td>中断</td><td>DMA</td></tr><tr><td>数据传送</td><td>程序控制程序的切换→保存和恢复现场</td><td>硬件控制CPU只需进行预处理和后处理</td></tr><tr><td>中断请求</td><td>传送数据</td><td>后处理</td></tr><tr><td>响应</td><td>指令执行周期结束后响应中断</td><td>每个机器周期结束均可,总线空闲时即可响应DMA请求</td></tr><tr><td>场景</td><td>CPU控制,低速设备</td><td>DMA控制器控制,高速设备</td></tr><tr><td>优先级</td><td>优先级低于DMA</td><td>优先级高于中断</td></tr><tr><td>异常处理</td><td>能处理异常事件</td><td>仅传送数据</td></tr></table>

→eg: 直接程序传送、程序中断、通道控制