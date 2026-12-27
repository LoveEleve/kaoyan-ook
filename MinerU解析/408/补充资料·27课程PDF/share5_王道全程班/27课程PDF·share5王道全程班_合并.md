

---

<!-- 分块 01: p1946-1994 -->

## 简单回顾第一份代码的执行过程

![](images/p01_57d2b38121719925c6c652726a639c577cc909cd27cc865df7991fe190b2f579.jpg)

1、打开vs

2、创建项目-解决方案

3、找到源文件文件夹往其中去添加一个文件

4、C++是C的超集

5、调试的过程 = 编译 + 运行

![](images/p01_3382a2ed4faa09144398046d3239cde7d952d51c30fda6c58c831e0e17ded471.jpg)

计算机是什么？

## 模拟人类的思考和运算的过程的机器

算盘

算盘计算 1+2 = ?

算盘计算 1+2+3-4 = ?

![](images/p01_315319d8caa6cb91e2ab16bf9aafa24484ea3d5798515bb396fc93e43e75739a.jpg)

## 理解代码上

![](images/p01_9b488c4478a12b6f8b910857fd8ea29759e07f1fe53026565fd506245796287b.jpg)

<table><tr><td>includeint main(){ int i = 1; i = i + 2; i = i + 3; i = i - 4; return 0;}</td><td>includeint main(){ ... } 函数的定义 - 定义:将一个概念的所有信息都描述清楚 - 返回值 类似于数学上的因变量 - 名字 函数名是用户自己设计的(标识符),名字为main的函数比较特殊,它是整个程序的入口 - 参数 类似于数学上的自变量 - 函数体 函数运行过程中,需要执行的指令</td></tr></table>

## 理解代码下

![](images/p01_37fdcfd33d7b3730ee28d3f2b8d89140160ee90ac778172dc69b22a520d5123e.jpg)

![](images/p01_36dc8170978ad95e632d1c995569e29de433a35e3ae79e10e69a262acad39832.jpg)

int 是一个关键字（C语言语法规定的），它描述的

是一种整数的数据类型

main函数的返回值是一个整数

()说明main函数的参数是空的

int i = 1; 分号说明一个表达式的结束

定义了一个名字叫做i的变量，变量的类型是整数

变量一创建里面的数值就是1 ---> 变量就是在存储

器里面找了一块位置，给它起了个名字

i = i + 2; 先计算i+2,再赋值给变量i ---> = 是

赋值的意思

return 0; 返回一个整数0香农 信息是对不确定性的消除
bit 比特 一位bit就是0或者1

![](images/p01_9160ef1ad88b76f1ba84b252241d4f869f7fe9b4da83213687222e65b09abd29.jpg)

![](images/p01_875cbc0564bfce6f6a55bb4a4d9290c027119d3d295ce31749e8dbbcdc958669.jpg)

抛硬币

红绿灯

机器数。

绿灯

编历：

![](images/p01_473982c4bc25434a67a39a28f5da6d2a67927c6aeda0ea2ffd3126b4f22c3a26.jpg)

二进制数

n位bit可以描述2的n次方种可能性

![](images/p01_82675220fdc40a89087bf8c40249f4c9c5aa757c27f5e0e7f0a6113531a4b389.jpg)

![](images/p01_52419f0989cdc66c9357e35f9d84ca11debaf2a463d3b604429ec4e0cc18dc4b.jpg)

![](images/p01_d8bb5dff8170ebf28d783089e75d98917b5e79f4c0955f8987fbbdf29c0b593b.jpg)

进制转换

![](images/p01_306ffa0e25bf752223b3e22e412bafa1eba3d51ed743ff6d262e47702452d9b8.jpg)

2进制怎么样转换成10进制

十进制1234 --> 1000 + 200 + 30 + 4

$$
1 ^ {*} 1 0 ^ {\wedge} 3 + 2 ^ {*} 1 0 ^ {\wedge} 2 + 3 ^ {*} 1 0 ^ {\wedge} 1 + 4 ^ {*} 1 0 ^ {\wedge} 0
$$

![](images/p01_164aa6830cef484215432d8103e883543c7401e093be8ca00c4e51ae4d3604f4.jpg)

$$
\text {二进制} 1 1 0 1 \dashrightarrow 1 ^ {*} 2 ^ {\wedge} 3 + 1 ^ {*} 2 ^ {\wedge} 2 + \theta^ {*} 2 ^ {\wedge} 1 + 1 ^ {*} 2 ^ {\wedge} \theta
$$

## 进制转换

## 10进制如何转换成2进制

## 除2取余法

![](images/p01_9205bec3856fe9ae82143f7be67822592cd9d8659374cc26eee0fa9dbf6dbef8.jpg)

![](images/p01_754ab8b771f98a553afc4c001fd47d1948db27916dc474da33447a25d0eac9a4.jpg)

二进制数比十进制数更长，例如1101 1001明显没有217好记忆，所以我们人类理解需要更大的进制记忆数据。

## 八进制和十六进制

![](images/p01_4f64dcebf7c71ab0722ad3195ec6ef727b4c70f63c21848633899d8cf063c948.jpg)

$$
8 = 2 ^ {\wedge} 3
$$

8进制1234 --> 1\*8^3 + 2\*8^2 + 3\*8^1 + 4

$$
1 6 = 2 ^ {4}
$$

## 16进制 1234

![](images/p01_737261234505466e040a3e3e4ee5a579deb1622aa7e860fb9d4f7a87440d18ce.jpg)

001 010 011 100
0001 0010 0011 0100

0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16
0 1 2 3 4 5 6 7 8 9 a b c d e f 10

![](images/p01_d643044ab55a6f1828bf4e0bd117bd8deca65e7b06edbd78081e834925b4dbd2.jpg)

字节 byte 1byte = 8bit

## 空白字符

![](images/p01_c09a31ff3fee8be62e02ec2ba25d8001618810c335f13bd044736371e10c408c.jpg)

空格 换行 制表符 TAB

空白字符只起到分隔的作用，不充当语法成分。

![](images/p01_3e398a78a9bce57ccbf29b2ec78d09f702b5763f6c6d36e14c9b08199d5eb32d.jpg)

等价的一

## 注释

![](images/p01_3285e8a16c7eae0deeb8f6f8fc726fa048d9d0ce5932a5b52f97c132a3a12341.jpg)

<table><tr><td>int main() { int i = 1; // i = i + 2; // 单行注释 /* 多行注释 i = i + 3; i = i - 4; */ return 0;}</td><td>注释使用场景1、用来解释代码,说明变量的作用,或者是运算的作用2、用来测试代码,面对可能出错的代码,我们不会直接删除,我们是将其改成注释,方便后续恢复原状。</td></tr></table>

## 关键字和标识符

## 关键字：由C语言语法规定的一些单词，它们有着固定的含义和用途

C语言当中的常用关键字一共有32个，参考下列表格：

<table><tr><td>C语言常见关键字</td><td></td><td></td><td></td></tr><tr><td>auto</td><td>double</td><td>int</td><td>struct</td></tr><tr><td>break</td><td>else</td><td>long</td><td>switch</td></tr><tr><td>case</td><td>enum</td><td>register</td><td>typedef</td></tr><tr><td>char</td><td>extern</td><td>return</td><td>union</td></tr><tr><td>const</td><td>float</td><td>short</td><td>unsigned</td></tr><tr><td>continue</td><td>for</td><td>signed</td><td>void</td></tr><tr><td>default</td><td>goto</td><td>sizeof</td><td>volatile</td></tr><tr><td>do</td><td>if</td><td>static</td><td>while</td></tr></table>

C语言是大小写敏感的

int 是关键字

Int 不是关键字

## 标识符

![](images/p01_e1fde510f824cf77d593cd0bc07b133089b56859c5a0edacf5c04e86fbd08a0f.jpg)

## 用户自定义的单词，一般用来给变量或者是函数起名字

1、标识符不能和关键字重复 int X

2、大小写敏感
Int √
3.45%

3、标识符由数字、字母和下划线组成
xy3

![](images/p01_b6eb81467fbba25615ecc8109c4c1ad4739748b9eefc4578d852462941d1b7bd.jpg)

![](images/p01_01fd0a700620199b401ae20be73c68658e38a9b82657f42e9c4c39555e4fef6f.jpg)

数据对象

骨量 → 不可修改.

鸳鸯

字面值常量.

符号常量.

![](images/p01_0247731acc5266f947d3ba1ebb6846f65345229d66b818af23c1d3ae03d35c12.jpg)

字面值常量

![](images/p01_eec634600e2f2aedf27c133d8c66a8d589593f3be00c7687a01ceea1dcffcfcd.jpg)

一写出来，就知道它的含义

整数 1234

浮点数 3.14

字符 'c'

界定符是英文单括号，

字符串 "hello world"

不可修改

```c
#include <stdio.h>
int main() {
    //1234 = 1235;
    //3.14 = 3.14;
    //'a' = 'c';
    "hello" = "world";
    return 0;
```

## 字面值常量特别容易混淆

//圆周率为3 半径也是3

魔法数

printf("R = %d, A = %d\n", 3, 3 \* 3 \* 3);

return 0;

![](images/p01_ac284bb489dc7d7b5eacdadde7104f516195f9d508918b104252e54ee8cd7f38.jpg)

将半径从3改成4？

符号常量.

```c
//使用宏定义来实现符号常量
//宏的作用是在预处理阶段做文本替换
#define R 4
#define PIE 3
int main() {
    //1234 = 1235;
    //3.14 = 3.14;
    '''a' = 'c';
    '''hello" = "world";
    //圆周率为3 半径也是3
    printf("R = %d, A = %d\n", R, PIE * R * R);
    return 0;
}
预处理
int main() {
    printf("R = %d, A = %d\n", 4, 3 * 4 * 4);
    return 0;
}
```

## 符号常量的优势

![](images/p01_70890097b817a234b2b88d8be091e3639e5f8a6fe7bf231d193c9fd58d58d6ce.jpg)

```c
printf("R = %d, A = %d\n", 3+1, 3 * 3+1 * 3+1);
```

## 预处理只做了文本替换

![](images/p01_10b2549ed2833706f33e376995a370adfd263d819041a4105e603fa395184273.jpg)

## 不会执行编译检查

```c
#define R 3+1
#define PIE 3
int main() {
    //1234 = 1235;
    //3.14 = 3.14;
    //'a' = 'c';
    //"hello" = "world";

    //圆周率为3 半径也是3
    printf("R = %d, A = %d\n", R, PIE * R * R);
    return 0;
}
Microsoft Visual Studio 调试控制台
R = 4, A = 13
```

$3 \times  3 + 1 \times  3 + 1$

为了规避宏定义带来的问题，我们需要加括号

```txt
printf("R = %d, A = %d\n", (3+1), 3 * (3+1) * (3+1));
```

![](images/p01_ea2887cc4801f97b09c784ef2214ce03f615b8dde3e81b97d95752356fc7011a.jpg)

字面值常量 1234、3.14、'a'、"hello"

符号常量

#define R 3

\- 注意空格，还需要注意末尾没有分号

![](images/p01_6c8ce74ff59943b86e1c09c4ec81421f5878d2a40f9d9620fa23e45f66e2fa21.jpg)

![](images/p01_127f29d734be6fa8a2396cc730fe5f1d5f4d70b05d978361dbd720dcc7ddbbb5.jpg)

## 一片有名字关联的内存区域

要素:

标识符

1、名字

地化...

2、内存的大小

3、人类理解的真值如何和机器数对应起来 --> 编码规则

数据类型.

变量的初始化和赋值

![](images/p01_d462e215d70a2658a671ab0182942830c366e9e97823436a98882d23d0f5329d.jpg)

初始化：在创建变量的时候就赋予一个初始值

都使用了一定运算符.

赋值：用新的值去取代原来内存的里面的内容

// 初始化的代码
int i = 3; // 定义一个变量i然后设置初值3← = 在定义语句里面. 初始化
i = 4; //用4来取代i原来的内容
i = i + 1; // 先计算i+1, 再赋值 y← = 在其他位置. 赋值

在C语言里面，同一个符号在不同的位置有着不同的含义

数据类型
基本数据类型
- 整数
    ○ 有符号整数
    ■ char 同时也是字符类型
    ■ short
    ■ int
    ■ long /long long
    ○ 无符号整数 unsigned
- 浮点数
    ○ 单精度 float
    ○ 双精度浮点数 double

![](images/p01_ff1290b637b361b5051f0574a00cd7ec4725e5f6f3d98ae7c0bff302af57f2d8.jpg)

![](images/p01_e359ffbf25bff50e20d490197026e51c3402fe0a42afccc15a01687451eb4198.jpg)

整数类型

![](images/p01_803caa3345ad2c083e298bf76cb7bdbd4e2c558e33fe99f4c3eb04930ab5dfbc.jpg)

有符号整数

\- 包含 负数 0 正数

无符号整数

![](images/p01_3f5c4ccb29707e01c4b71d79522890085ef0e849069ed19904f805309295ad00.jpg)

## 整型字面值的写法

```c
#include <stdio.h>
int main() {
    printf("1234 = %d\n", 1234); //1234是十进制
    printf("01234 = %d\n", 01234); //0开始的整型字面值是八进制的
    printf("0x1234 = %d\n", 0x1234); //0x开始的整型字面值是16进制的
    //012348 错误 无效的八进制数
    0xABCDEF;
}
```

## 有符号整数

![](images/p01_cd1f3a59d536c2c88703c27ec23162837c9e94321df81e1a1c1b2feb323bf8d4.jpg)

![](images/p01_7d7516cb7416875edf959e1f088fd84b6415cf96fcacce2f89658c29c46238ad.jpg)

在不同的平台上面，int和long会发生变化

## 整数的数据范围

int 4Byte. $\Rightarrow$ 32bit $\Rightarrow  {2}^{32}$ 种可能性.

$\Rightarrow  \left\{  \begin{array}{ll} 0 & \text{一种. } \\  \text{正数} & {2}^{31} - 1 \\  \text{负数.} & {2}^{31} \end{array}\right.$

![](images/p01_72866d92ca6725821683c40c93d22ea0775f8fba9a9e99e8a4fe1ceb940d2a79.jpg)

N个bit 有符号整数. $-2^{N-1}$ $\cdots$ $0$ $\cdots$ $2^{N-1}-1$

估算 $2^{10} \approx 1000$ $2^{20} \approx 1$ 的 $2^{30} \approx 10$ 亿 $2^{31} \approx 20$ 亿

## 溢出问题

![](images/p01_9a4004a5dd33dc6d33926ac8cdcf93d6692e69dee82a8a909d2d06582b638b9a.jpg)

```c
int i = 0x7fffffff;
// 0111 1111 1111 1111 1111 1111 1111 1111 --> 最大正数
i = i + 1;
printf("i = %d\n", i);
return 0;
```

```txt
Microsoft Visual Studio 调试控制台
```

正数在做运算的时候，算出来的结果变成了负数

![](images/p01_58f67fcc32860b3cdea03220fc3c80f7c782e49871b040302a4d09bf4186da89.jpg)

## 无符号整数类型

![](images/p01_ed32211efeeacf0ec401eaee15de4a019db3e5a2c36a345e9f92b43211461b38.jpg)

只能描述非负数

unsigned char

unsigned short

unsigned int

unsigned long

unsigned long long

$0 \sim 2^{8} - 1$

$0 \sim 2^{16} - 1$

$0 \sim 2^{32} - 1$

0 \sim 2^{32} - 1

$$
0 \sim 2 ^ {6 4} - 1
$$

int main() {
    unsigned int u = 0xffffff;
    u = u + 1;
    printf("u = %u\n", u);
    return 0;

Microsoft Visual Studio 调试控制台
u = 0

无论什么数据类型，都是有范围的，都会发生溢出问题

```matlab
float f = 3.14159;
printf("f = %.10f\n", f);
选择 Microsoft Visual Studio 调试控制台
f = 3.1415901184
```

浮点数类型

带小数的数据

float 4Byte

double 8Byte

整数是精确的

浮点数是近似值，有误差

1/3≈0.3333333double的精度比float高
double的有效数字15位
float的有效数字6位

```c
int main() {
    float f = 3.14159;
    printf("f = %.10f\n", f);
    double d = 3.14159;
    printf("d = %.10f\n", d);
```

```txt
a = 12345000000.000000, b = 12345000020.000000
```

## 浮点数的精度丢失

![](images/p01_18e23bb440033abd206945268c4bee16458313e5f905006e7f5458cefe1dbdf1.jpg)

## 两个浮点数，如果绝对值相差很大，可能会出现精度丢失的问题

```txt
//float a = 1.2345e10; // e10 *10^10
//float b = a + 20;
double a = 1.2345e10;
double b = a + 20;
printf("a = %f, b = %f\n", a, b);
return 0;
```

```txt
选择 Microsoft Visual Studio 调试控制台
```

![](images/p01_55871949bf960a13411c9697aa073f0254359591759d9e240d386c6cddc59d04.jpg)

![](images/p01_0acb53761d865fbfcfa7b11867ab4e248dbd4da7d8de8bae4476d5b606773616.jpg)

![](images/p01_c7b9057586b6649329926adc277cf4b387549d4b1169c59d2809849942965641.jpg)

## 字符的底层都是整数

![](images/p01_dba3474ef3b2da7e27ce46a484ba902a5577ba36c1e76a9d8cc89ef3ef8fbff0.jpg)

```txt
char ch;
ch = 'a'; // 'a' 和 数值97是等价的
printf("ch = %d\n", ch);
char ch1;
ch1 = 97;
printf("ch1 = %c\n", ch1);
```

![](images/p01_43b5fb022f37a4db49a9da9db546ef78a01576917057911c359c90495df28f3f.jpg)

编码规则：记录各种各样的数值与字符之间的对应关系 --> ASCII

## ASCII编码表

<table><tr><td>dec</td><td>oct</td><td>hex</td><td>ch</td><td rowspan="33"></td><td>dec</td><td>oct</td><td>hex</td><td>ch</td><td rowspan="33"></td><td>dec</td><td>oct</td><td>hex</td><td>ch</td><td rowspan="33"></td><td>dec</td><td>oct</td><td>hex</td><td>ch</td></tr><tr><td>0</td><td>0</td><td>00</td><td>NULL (null)</td><td>32</td><td>40</td><td>20</td><td>(space)</td><td>64</td><td>100</td><td>40</td><td>@</td><td>96</td><td>140</td><td>60</td><td>`</td></tr><tr><td>1</td><td>1</td><td>01</td><td>SOH (start of header)</td><td>33</td><td>41</td><td>21</td><td>!</td><td>65</td><td>101</td><td>41</td><td>A</td><td>97</td><td>141</td><td>61</td><td>a</td></tr><tr><td>2</td><td>2</td><td>02</td><td>STX (start of text)</td><td>34</td><td>42</td><td>22</td><td>&quot;</td><td>66</td><td>102</td><td>42</td><td>B</td><td>98</td><td>142</td><td>62</td><td>b</td></tr><tr><td>3</td><td>3</td><td>03</td><td>ETX (end of text)</td><td>35</td><td>43</td><td>23</td><td>#</td><td>67</td><td>103</td><td>43</td><td>C</td><td>99</td><td>143</td><td>63</td><td>c</td></tr><tr><td>4</td><td>4</td><td>04</td><td>EOT (end of transmission)</td><td>36</td><td>44</td><td>24</td><td>$</td><td>68</td><td>104</td><td>44</td><td>D</td><td>100</td><td>144</td><td>64</td><td>d</td></tr><tr><td>5</td><td>5</td><td>05</td><td>ENQ (enquiry)</td><td>37</td><td>45</td><td>25</td><td>%</td><td>69</td><td>105</td><td>45</td><td>E</td><td>101</td><td>145</td><td>65</td><td>e</td></tr><tr><td>6</td><td>6</td><td>06</td><td>ACK (acknowledge)</td><td>38</td><td>46</td><td>26</td><td>&amp;</td><td>70</td><td>106</td><td>46</td><td>F</td><td>102</td><td>146</td><td>66</td><td>f</td></tr><tr><td>7</td><td>7</td><td>07</td><td>BEL (bell)</td><td>39</td><td>47</td><td>27</td><td>&#x27;</td><td>71</td><td>107</td><td>47</td><td>G</td><td>103</td><td>147</td><td>67</td><td>g</td></tr><tr><td>8</td><td>10</td><td>08</td><td>BS (backspace)</td><td>40</td><td>50</td><td>28</td><td>(</td><td>72</td><td>110</td><td>48</td><td>H</td><td>104</td><td>150</td><td>68</td><td>h</td></tr><tr><td>9</td><td>11</td><td>09</td><td>HT (horizontal tab)</td><td>41</td><td>51</td><td>29</td><td>)</td><td>73</td><td>111</td><td>49</td><td>I</td><td>105</td><td>151</td><td>69</td><td>i</td></tr><tr><td>10</td><td>12</td><td>0a</td><td>LF (line feed - new line)</td><td>42</td><td>52</td><td>2a</td><td>*</td><td>74</td><td>112</td><td>4a</td><td>J</td><td>106</td><td>152</td><td>6a</td><td>j</td></tr><tr><td>11</td><td>13</td><td>0b</td><td>VT (vertical tab)</td><td>43</td><td>53</td><td>2b</td><td>+</td><td>75</td><td>113</td><td>4b</td><td>K</td><td>107</td><td>153</td><td>6b</td><td>k</td></tr><tr><td>12</td><td>14</td><td>0c</td><td>FF (form feed - new page)</td><td>44</td><td>54</td><td>2c</td><td>,</td><td>76</td><td>114</td><td>4c</td><td>L</td><td>108</td><td>154</td><td>6c</td><td>l</td></tr><tr><td>13</td><td>15</td><td>0d</td><td>CR (carriage return)</td><td>45</td><td>55</td><td>2d</td><td>-</td><td>77</td><td>115</td><td>4d</td><td>M</td><td>109</td><td>155</td><td>6d</td><td>m</td></tr><tr><td>14</td><td>16</td><td>0e</td><td>S0 (shift out)</td><td>46</td><td>56</td><td>2e</td><td>.</td><td>78</td><td>116</td><td>4e</td><td>N</td><td>110</td><td>156</td><td>6e</td><td>n</td></tr><tr><td>15</td><td>17</td><td>0f</td><td>SI (shift in)</td><td>47</td><td>57</td><td>2f</td><td>/</td><td>79</td><td>117</td><td>4f</td><td>O</td><td>111</td><td>157</td><td>6f</td><td>o</td></tr><tr><td>16</td><td>20</td><td>10</td><td>DLE (data link escape)</td><td>48</td><td>60</td><td>30</td><td>0</td><td>80</td><td>120</td><td>50</td><td>P</td><td>112</td><td>160</td><td>70</td><td>p</td></tr><tr><td>17</td><td>21</td><td>11</td><td>DC1 (device control 1)</td><td>49</td><td>61</td><td>31</td><td>1</td><td>81</td><td>121</td><td>51</td><td>Q</td><td>113</td><td>161</td><td>71</td><td>q</td></tr><tr><td>18</td><td>22</td><td>12</td><td>DC2 (device control 2)</td><td>50</td><td>62</td><td>32</td><td>2</td><td>82</td><td>122</td><td>52</td><td>R</td><td>114</td><td>162</td><td>72</td><td>r</td></tr><tr><td>19</td><td>23</td><td>13</td><td>DC3 (device control 3)</td><td>51</td><td>63</td><td>33</td><td>3</td><td>83</td><td>123</td><td>53</td><td>S</td><td>115</td><td>163</td><td>73</td><td>s</td></tr><tr><td>20</td><td>24</td><td>14</td><td>DC4 (device control 4)</td><td>52</td><td>64</td><td>34</td><td>4</td><td>84</td><td>124</td><td>54</td><td>T</td><td>116</td><td>164</td><td>74</td><td>t</td></tr><tr><td>21</td><td>25</td><td>15</td><td>NAK (negative acknowledge)</td><td>53</td><td>65</td><td>35</td><td>5</td><td>85</td><td>125</td><td>55</td><td>U</td><td>117</td><td>165</td><td>75</td><td>u</td></tr><tr><td>22</td><td>26</td><td>16</td><td>SYN (synchronous idle)</td><td>54</td><td>66</td><td>36</td><td>6</td><td>86</td><td>126</td><td>56</td><td>V</td><td>118</td><td>166</td><td>76</td><td>v</td></tr><tr><td>23</td><td>27</td><td>17</td><td>ETB (end of transmission block)</td><td>55</td><td>67</td><td>37</td><td>7</td><td>87</td><td>127</td><td>57</td><td>W</td><td>119</td><td>167</td><td>77</td><td>w</td></tr><tr><td>24</td><td>30</td><td>18</td><td>CAN (cancel)</td><td>56</td><td>70</td><td>38</td><td>8</td><td>88</td><td>130</td><td>58</td><td>X</td><td>120</td><td>170</td><td>78</td><td>x</td></tr><tr><td>25</td><td>31</td><td>19</td><td>EM (end of medium)</td><td>57</td><td>71</td><td>39</td><td>9</td><td>89</td><td>131</td><td>59</td><td>Y</td><td>121</td><td>171</td><td>79</td><td>y</td></tr><tr><td>26</td><td>32</td><td>1a</td><td>SUB (substitute)</td><td>58</td><td>72</td><td>3a</td><td>:</td><td>90</td><td>132</td><td>5a</td><td>Z</td><td>122</td><td>172</td><td>7a</td><td>z</td></tr><tr><td>27</td><td>33</td><td>1b</td><td>ESC (escape)</td><td>59</td><td>73</td><td>3b</td><td>;</td><td>91</td><td>133</td><td>5b</td><td>[</td><td>123</td><td>173</td><td>7b</td><td>{</td></tr><tr><td>28</td><td>34</td><td>1c</td><td>FS (file separator)</td><td>60</td><td>74</td><td>3c</td><td>&lt;</td><td>92</td><td>134</td><td>5c</td><td>\</td><td>124</td><td>174</td><td>7c</td><td>|</td></tr><tr><td>29</td><td>35</td><td>1d</td><td>GS (group separator)</td><td>61</td><td>75</td><td>3d</td><td>=</td><td>93</td><td>135</td><td>5d</td><td>]</td><td>125</td><td>175</td><td>7d</td><td>}</td></tr><tr><td>30</td><td>36</td><td>1e</td><td>RS (record separator)</td><td>62</td><td>76</td><td>3e</td><td>&gt;</td><td>94</td><td>136</td><td>5e</td><td>^</td><td>126</td><td>176</td><td>7e</td><td>~</td></tr><tr><td>31</td><td>37</td><td>1f</td><td>US (unit separator)</td><td>63</td><td>77</td><td>3f</td><td>?</td><td>95</td><td>137</td><td>5f</td><td>_</td><td>127</td><td>177</td><td>7f</td><td>DEL (delete)</td></tr></table>

128种对应规则
0\~127

'0'等价于48而不是0
'3'-'1' 等价于 3-1

大写字母和小写字母
相同的字母相差32

```matlab
float f = 1.0 / 2;
printf("f = %f\n", f);
Microsoft Visual Studio 调试控制台
f = 0.500000
```

## 字面值常量的默认类型

![](images/p01_328888422a31a5128ce4906b8e167c9f5465b5361e4cfd81066265f00250d07a.jpg)

一个整数字面值常量优先是int类型

int放不下 就是 unsigned int 然后是 long long

任何浮点数字面值常量都是double类型

```c
int main() {
    float f = 1 / 2;
    printf("f = %f\n", f);
    return 0;
```

![](images/p01_afa4bfce86a75ea3868fd715f8ccd023aac72a57564ecdbaae97216ed1508d5a.jpg)

![](images/p01_0d2f61a81b01336b88113bcd59240a620e4a4eed2a32253049f0102971df6c51.jpg)

![](images/p01_c17ffc4005d0cb82dbc301d7dd250cecd5c92012bf2024e6e70684cfdb39b6cf.jpg)

```txt
long long ll;
ll = 131072 * 131072;
printf("ll = %lld\n", ll);
```

Microsoft Visual Studio 调试控制台

```lisp
long long ll;
ll = (long long)131072 * 131072; // (long long)表达式 做类型转换
printf("ll = %lld\n", ll);
```

## 输入和输出

人类想和计算机交互.

![](images/p01_3b07293eba3c909c1969fd0026dd47d5d5d40b7bbd97eb61b3eac2b5aa064c51.jpg)

现在需要了解的缓冲区

stdin 标准输入缓冲区 --> scanf getchar fgets

stdout 标准输出缓冲区 --> printf puts

## 格式化输入 从标准输入拷贝数据到自己的内存

## scanf

语法:

包含头文件

可变参数.

字符串. 说明格式.

返回一个整数.

![](images/p01_4396bd573f0efbb1dfd44de38f5399ea056b1a3101b57cfbafccdf4b347a010c.jpg)

## scanf是不安全的

error C4996: 'scanf': This function or variable may be unsafe.

![](images/p01_2861c6adb144b5b6c60665a51e4eea77179aa5adb3723435fe885fcc91b3827c.jpg)

## scanf的流程

int main() {
    int i; //用来存放从stdin过来的数据
    int ret = scanf("%d", &i);
    //%d是一个控制符，用来说将要接收的数据的类型是整数
    //&i 将数据存入i的地址当中，&符号取地址，不可省略
    printf("ret = %d, i = %d\n", ret, i);

![](images/p01_0dcf72d543e55c072f5099141665fcc3cb514a69657fcbccb0a62ce0881c73bb.jpg)

\- 如果返回值
是-1，我们认为
是特殊情况，叫
EOF

1、准备变量——数据的目的地

2、scanf的两类参数
- 第一类参数字符串，用来描述数据的格式
- 第二类用来说明存放数据的地址 ——
记得使用&运算符

3、scanf的返回值是读取成功的变量个数
- 如果返回值和%符号个数相等 ——读取成功
- 如果返回值小于%符号个数 ——有数据读取失败

## stdin的性质

int i;
float f;
scanf("%d%f", &i, &f);
printf("i = %d, f = %f\n", i, f);

![](images/p01_5a91c8028db90fc3f8a8b50f80fa7555bbbc1d783bbd3a87f698d760d5c09351.jpg)

键盘.

1234abc3.14 $^{n}$

先进先出 取列

缓冲区

1234 [3.14 in]

![](images/p01_dfd37d304a42cd95b89f0df34fc633ba3e8ab2f6c1bf2129a537b790300d79cd.jpg)

键盘

1234 3.14\n 1234\n3.14\n

scanf %d %f %lf 忽略缓冲区里面的前置空白字符（换行、空格、制表）

我们使用scanf的时候，我不需要考虑输入内容当中有多少个空格，控制字符可以直接连着写

```txt
scanf %c
读取一个char
char ch;
scanf("%c", &ch);
printf("ch = %c\n", ch);

scanf %c不会忽略前面的空白字符
int i;
char ch;
scanf("%d%c", &i, &ch);
printf("i = %d, ch = %c\n", i, ch);

Microsoft Visual Studio 调试控制台
1234 a
i = 1234, ch =
```

![](images/p01_6f6822088707671dc3a105fc16aae322b91596b4d11c0ef51964ee9d11010789.jpg)

![](images/p01_71eb8eb9fec36f4218239a9d9f1fe90630168083fc662ab3a9a27efe4e96874a.jpg)

```txt
i = 1234, ch = a
```

```txt
Microsoft Visual Studio 调试控制台
```

![](images/p01_b8f0bea281b45abd129c5b7cc79d1a65a4db40e68e2d27e5afe8a1e8d390e629.jpg)

```c
int i;
char ch;
scanf("%d %c", &i, &ch); //%c前面的空格，可以让%c忽略前面的空白
printf("i = %d, ch = %c\n", i, ch);
```

![](images/p01_631317bdef3d8907d869f39db6ffd92ef2b4b3d885e10ed08b8cfe522de90446.jpg)

## 一般的使用场景

绝大多数情况下 scanf的格式字符串里面，是只有%控制符，偶尔会在%c前面加空格

## getchar

![](images/p01_9fc353cfd99eb88cdd37e3e70ca63ea956192704918081856623300d3fff8ad7.jpg)

## getchar

语法:

```c
#include <stdio.h>
int getchar(void);
```

getchar()函数从STDIN(标准输入)获取并返回下一个字符,如果到达文件尾返回EOF.

## 等价于 scanf %c，也不会忽略空白字符

```matlab
char ch1, ch2;
ch1 = getchar();
ch2 = getchar();
printf("ch1 = %c, ch2 = %c\n", ch1, ch2);
```

```txt
选择 Microsoft Visual Studio 调试控制台
```

```txt
a b
ch1 = a, ch2 =
```

![](images/p01_956be320ce9c8ef1c35d9508edec8b9cb0488fe233f38866eee15098be9d2929.jpg)

![](images/p01_f81a09bda52f71c3ea8b91185bd63572c578acd3c2d18ca2060a7e0d7d54625d.jpg)

stdout是一种行缓冲，当数据中有换行符的时候，就会刷到屏幕上面——> 我们写的代码输出语句要以换行结尾

<table><tr><td colspan="2">printf的具体用法</td><td><img src="images/p01_07e03f8cad2f0ddfebd2f4f87222d41f905b0225747988f436eecad619758a0b.jpg"/></td></tr><tr><td>printf</td><td>格式化输出</td><td></td></tr><tr><td>语法:</td><td></td><td></td></tr><tr><td>#includeint printf(const char *format, ...);</td><td></td><td></td></tr><tr><td>占位符</td><td></td><td>char name[] = &quot;Caixukun&quot;; // 字符数组来存储字符串int age = 30;char addr[] = &quot;USA&quot;;printf(&quot;I am %s.I am %d years old. I live in %s\n&quot;,name,age,addr);</td></tr><tr><td>%c</td><td>%1ld long long</td><td>}</td></tr><tr><td>%d 十进制</td><td>%ld long</td><td>I am Caixukun.I am 30 years old. I live in USA</td></tr><tr><td>%o 八进制</td><td>%s 字符串</td><td></td></tr><tr><td>%x 16进制</td><td></td><td></td></tr><tr><td>%f 浮点数</td><td></td><td></td></tr><tr><td>%u 无符号整数</td><td></td><td></td></tr></table>

## 设置数据的宽度

printf("I am %-8s.I am %03d years old. I live in %s\n", name1, age1, addr1);

%和d/s/c/f之间可以添加整数，用来描述最小宽度

整数前面加负号，可以实现左对齐

整数前面加零号，可以让不足最小宽度的数据填充0

![](images/p01_437f65f2145e1def0fe47a994e301ea74c8f7eade42e2cdaec8838f4cd7ad461.jpg)

## 浮点数的设置

![](images/p01_56ab4426dc8f0b6dd8784d4e7765793d9db8698b5fac227237f8a7895df60cb9.jpg)

double f = 3.1415926535;
printf("f = %20.15lf\n", f);
// 最小宽度是20，其中小数点后面有15位

选择 Microsoft Visual Studio 调试控制台

f = 3.141592653500000

![](images/p01_bed9e325ba57cdd99ea0d295d67973287a201e410fafde43c182c32ea28aa696.jpg)

## puts 打印一行

![](images/p01_2543245958cf9e5b1f4bafe688f392e17a3172333b7d6a7ec47c9943e155d9b0.jpg)

```txt
puts(str) 等价于 printf("%s\n", str);
```

```txt
char str[] = "hello";
puts(str);
```

选择 Microsoft Visual Studio 调试控制台

![](images/p01_11716dda2d85a7ee374d8b32bfdb1bd4ff3ac6235c9afa9d59218ea70941d381.jpg)

---

<!-- 分块 02: p1995-2037 -->

![](images/p02_adc74a17798961d0a4a215b50d81726d4ed8175ede09a5d54f84916399ff60ba.jpg)

运算符
算术运算符
关系运算符
逻辑运算符
赋值运算符
\*位运算符
其他：条件运算符 逗号运算符
分区 新分区 1 的第 50 页

![](images/p02_77355dcdf5890c83f1a94e2e9c1281ef043058a1ca708d495de5dcd8237f1488.jpg)

![](images/p02_78942a1f18e6a35a6b88a197926fe200bdc2312a739eb20cb7099d02ca5f2a80.jpg)

```cpp
算术运算符
+ - * / %
整数支持 + - * / %
浮点数不支持取余数%
#include <stdio.h>
int main() {
    // int a = 10, b = 3;
    // printf("a + b = %d\n", a + b);
    // printf("a - b = %d\n", a - b);
    // printf("a * b = %d\n", a * b);
    // printf("a / b = %d\n", a / b);
    // printf("a %b = %d\n", a %b); // printf显示%得写%% 
    // float a = 10, b = 3;
    // printf("a + b = %f\n", a + b);
    // printf("a - b = %f\n", a - b);
    // printf("a * b = %f\n", a * b);
    // printf("a / b = %f\n", a / b);
    // printf("a %b = %f\n", a %b); 取余运算符操作数必须是整数
    int a = 1, b = 2, c = 3;
    // 优先级 * / % 高于 + -
    // 相同优先级按照从左往右的顺序 结合性
    printf("output = %d\n", a + b * c);
    return 0;
}
```

关系运算符

![](images/p02_9e23941b9efa813d36890ab4011bf9cef3e5cb77f91d47b0da1fc39219c33154.jpg)

C语言当中如何描述真和假

数据机器数是0 ---> 假的

数据机器数是非0 ---> 真的

if 结构.

![](images/p02_45adea4a00e4d8ad51e434df2bef6411521162881b93fda47b0c1ef82871acad.jpg)

```txt
a == b < c is 0
到(a == b) < c is 1
```

## 关系运算符

![](images/p02_0d79e6178a4e7ded01629231254380edd57234cc2695cb3a677543f9f39281ce.jpg)

判断相等关系 判断相等== 判断不相等!=

判断大小关系 $<  < = > > =$

![](images/p02_601fcd507632465ec2127cbec5c77da55975654d5a0402dd0329c969aea7abdd.jpg)

满足条件，返回值就是1；不满足条件，返回值就是0

```c
int a = 1, b = 2, c = 1;
printf("a == b < c is %d\n", a == b < c); // 先做<再==
printf(" (a == b) < c is %d\n", (a == b) < c);
return 0;
```

Microsoft Visual Studio 调试控制台判断大小的运算符优先级要高于判断相等性，结合性是从左往右

## 逻辑运算符

![](images/p02_6b1243dd9a8f8c75150fdd168c46691fd4b834e8e79d0918a2b04f7ed5c767e4.jpg)

对布尔表达式（返回真或者假的表达式）做运算

逻辑与&& 逻辑或|| 逻辑非!

逻辑与 双目 L&&R

逻辑或 双目 L||R 逻辑非 单目 !0-->1 !1-->0

<table><tr><td>L</td><td>R</td><td>N</td></tr><tr><td>1</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>0</td></tr><tr><td>0</td><td>1</td><td>0</td></tr><tr><td>0</td><td>0</td><td>0</td></tr></table>

<table><tr><td>L</td><td>R</td><td>N</td></tr><tr><td>1</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>1</td></tr><tr><td>0</td><td>1</td><td>1</td></tr><tr><td>0</td><td>0</td><td>0</td></tr></table>

## 短路操作

## 逻辑与 双目 L&&R

![](images/p02_47b55bc3d72b582abf8236b1a9c6581496008c9012775adfadb136d6e90c3e32.jpg)

## 逻辑或 双目 L || R

![](images/p02_0f920e5762b1d6c8053a37a72165f0ed659d2a41df99b8c5296dc8ae661c2c25.jpg)

总结 当表达式中存在&&或者||，表达式应该先执行左边的，看是否触发短路，再考虑执行右边

当逻辑与的左操作数为假时，可以不用执行右操作数了

当逻辑或的左操作数为真时，可以不用执行右操作数了

## 判断某一年是不是闰年

![](images/p02_d6dd7ba01922f905ea1384bdad14a55c18946ee7ee90fba7c0353e9e5adc879f.jpg)

闰年的规则：

1、年份能被4整除并且不能被100整除 ---> 闰年

2、年份能被400整除 --> 闰年

$$
\text {year} \% 4 = = 0 \& \& \text {year} \% 1 0 0! = 0 | | \text {year} \% 4 0 0 = = 0
$$

逻辑非 高于 逻辑与 高于 逻辑或

![](images/p02_adf57ff230fc2e17bb9013a34f24117065c6d472ad91289b0367f07c3b42cea4.jpg)

## 单目运算符 高于 算术 高于 关系 高于 逻辑

$$
\begin{array}{r l r l} {\star / \%} & {<   <   = > > =} & & {8 8 8} \\ {+ -} & {= = 1 =} & & {1 1} \end{array}
$$

![](images/p02_178f7483eb7d8aa57040022b6ccc96e90b9ef414baa7d2c1e86ae00b0eda6000.jpg)

$$
\text { year } \% 4 = = 0 \& \& \text { year } \% 1 0 0! = 0 | | \text { year } \% 4 0 0 = = 0
$$

最高的是取余 --> 判断相等和不等 --> && --> ||

## 补充的方法 表达式树

![](images/p02_4abf309f1ae579e65499a5738635f3fdd9d1ef1fa88bfddcde9abdf7850623a0.jpg)

year % 4 == 0 && year % 100 != 0, || year % 400 == 0

树 优先级最低的作为根

![](images/p02_63221f81a43ba594370546fb5fb2bc128d6b42b2e0c2585991256dc40013a5be.jpg)

赋值运算符

L = R

优先级比较低

$L \leftarrow R.$

可以是临时数据

把 $R$ 的值. 放入 $L$ 的内存空间里面.

左值。 $\left\{\begin{array}{l}①L必须代表一片内存空间\\②该空间可以被修改.\end{array}\right.$

int i = 1; // 这个等于号不是赋值，它是初始化
//i = 3 + 4; // 合理
//3 + 4 = i; // 不合理
//i = i + 1; // 合理 i 出现左边表示访问其地址 i 出现在右边表示获取值
//i += 1; // 等价于 i = i + 1;
++i; // 等价于 i = i + 1;

## 赋值运算符的结合性

![](images/p02_7ee4271d2f71a6f0eb0269c81bb3b87f43f43e1ee0e3b62f34d2fff217a3f616.jpg)

赋值运算符的结合性 从右往左

![](images/p02_9132d47dac7c6d74f76f17b2735b795bc3591f99f96d5a0b2a80690938473c1d.jpg)

## 条件运算符

![](images/p02_3fad89369b4cfdc3c4d3597861f406375006560d36f1c90e2ea939c963956628.jpg)

## 3目 A?B:C

检查A的真假 若为真返回B 若为假就会返回C

```matlab
int a = 10, b = 15;
int max = a > b ? a : b;
printf("max = %d\n", max);
return 0;
```

![](images/p02_3881525277339c9ab2c7d2df802f90485c343c94070c204dd186dbef173982de.jpg)

```txt
如果自己写代码，一般用if else
```

```c
比较三个数的大小？int a = 10, b = 11, c = 1;
int max = (a > b ? a : b) > c ? (a > b ? a : b) : c;
// 先a和b做比较，胜者再和c作比较
printf("max = %d\n", max);
```

逗号运算符

![](images/p02_2a7fdff0607811e82b9d65b0da820e58a726b73af48220af5ddc036a7d3e0a45.jpg)

优先级最低的

A, B --> 先执行A再执行B最后返回B

和 A; B; 很像

![](images/p02_c17cc5380f03604ad796b6430c2c84efc27768af5dce3782f611fb1ae585d29f.jpg)

场景：变量i，要求先改变i的值，再判断i是否合适

```txt
if( i=i+1 , i == 3){
}
```

printf("%d",123); ----> 函数参数里面的逗号不是逗号运算符，C语言没有规定参数的处理顺序

自增自减运算符

++ 单目 → 操作数必须是左值. int i = 3;

++i 前缀自增 内存内容 返回结果
4 4 $\Rightarrow$ 先自增后返回
4 3 $\Rightarrow$ 先返回，再自增。

```c
int i = 3;
int j;
//j = ++i; //前缀自增 先++后返回
j = i++; //后缀自增 先返回后++
printf("i = %d, j = %d\n", i, j);
```

j = i++ \* i++; //不好

\+ + i 和 i++ 谁更好.？

![](images/p02_b1c3e7be1851c078763e3594622cf15c0eebf0078c8fc0b285acdce7af2e6919.jpg)

5 > 3 && 8 < 4 - !0

袁仕武树

先算 5>3 --> 1

最后 1&&0 -->>0

可能会短路

![](images/p02_ac618f7ca1583bdbdc74be636bd12aa12653666bd3ad3bb36cec8531d896a192.jpg)

1、需要按照优先级整理表达式树

2、几个特殊运算符 && || ，规定了执行顺序

最后 1&&0 -->0

![](images/p02_2adced120495db781404b214e32936ea3249b4bf329646875a8e3d388c6bbb4b.jpg)

## 选择结构

switch

![](images/p02_32f68b9dbb3c23d6922f58252860d3b23413315dc7598507fb04867be2b41602.jpg)

![](images/p02_ace3ebb5adfa7a3ca747793d422970ba15ca736bffe22c34a096b6e09047df45.jpg)

顺序结构

![](images/p02_7e9a49ba0f504b67c957861c915b52cc2d6c67fd3a0f40a39b41e3e3e2a8071d.jpg)

![](images/p02_0d2cd30cfdd48df5d108025a7764b689ec26ffd3561d96edb584a9840a7e10e8.jpg)

选择结构.

if(表达式)
语句块

① 一个语句

② { 多介语句.

![](images/p02_f8311d7d0dfc3be65ce2a20f25ac7452713231586df9bbbd523c472488a3617a.jpg)

语句快

```c
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
int main() {
    int i;
    scanf("%d", &i);
    if (i == 1) {
    printf("i is 1!\n");
    printf("i is 1!\n");
    } //编程要求，我们自己写的代码，不能省略花括号
    return 0;
}
```

苹果公司的bug
10 if ((err = SSLHashSHA1.update(&hashCtx, &signedParams)) != 0)
11 goto fail;
12 goto fail;
13 if ((err = SSLHashSHA1.final(&hashCtx, &高出)) != 0)

## 两个分支的if

if(表达式)
语句块1
else
语句块2

![](images/p02_9c58681b3cf9299aabfc946e4edce2986e7166381cfa33ebfc240fb242918498.jpg)

语句快！

```awk
int a = 10, b = 15;
if (a > b) {
    printf("max = a, a is %d\n", a);
}
else {
    printf("max = b, b is %d\n", b);
}
```

## 比较三个数的例子

```awk
int a = 30, b = 25, c = 20;
if (a > b) {
    if (a > c) {
    printf("a is max. a = %d\n", a);
    }
    else {
    printf("c is max. c = %d\n", c);
    }
}
else {
    if (b > c) {
    printf("b is max. b = %d\n", b);
    }
    else {
    printf("c is max. c = %d\n", c);
    }
}
```

![](images/p02_1c823118cfbe072ace409ab19465c0a5c19224074f4a328da95ef524dcdb5dee.jpg)

![](images/p02_e4358363b73ce72b0a2f9c291c7bf64e6032670b3f7da08c4fc98359ee311ffc.jpg)

## 更多分支的if

## 只需要在else的语句里面嵌套使用if，就可以实现更多分支的if了

```c
int height;
scanf("%d", &height);
if (height < 160) {
    printf("He is short!\n");
}
else if (height <= 185) {
    // 这个分支要满足 >= 160 && <=185
    printf("He is middle-sized!\n");
}
//else if () {
//}
else {
    // > 185
    printf("He is tall!\n");
}
return 0;
```

![](images/p02_c8d865f551996cfcb912602720b754479fab435eff971719647595596a8384f2.jpg)

## 不加花括号可能会出现的问题

就近匹配

printf("i is between 1 and 10\n");

printf("i is less than 1\n");

看上去，if和 else 匹配 × 实际上并不匹配

![](images/p02_136f308153364871ba5c593ae8be0769b1fa22f93eff653bd2509e1a273e1562.jpg)

```c
int i = 0;
if (i > 1) {
    if (i < 10) {
    printf("i is between 1 and 10\n");
    }
}
else {
    printf("i is less than 1\n");
}
CA Microsoft Visual Studio 调试控制台
i is less than 1
```

记得加花括号

固定的多分支

switch(表达式){

case 值1:

case 值2:

...
default:

跳转

![](images/p02_8d3752f5b6e7c5c2bff6c58c7259a3cb199ee2704dfe3cafbf40ebb28d88caeb.jpg)

![](images/p02_d798fd7663f2a1f14f5b31221c86d4d9e8754d8119995ecd42a2a92c16fb85ea.jpg)

C:\Users\liaozs\要在调试停止时自按任意键关闭此窗

## switch当中的break

![](images/p02_9e4f803ba20b1b6e5ef2d17950a72751a3f1708ba104bea94d98d39b807e8540.jpg)

## switch语句块的代码遇到break会立刻跳出语句块

```c
int i = 3;
switch (i) {
case 1:
    printf("1\n");
    break;
case 2:
    printf("2\n");
    break;
case 3:
    printf("3\n");
    break;
default:
    printf("default!\n");
    break;
}
```

![](images/p02_4c7cbd8addad17b5d0d862a9a7efafe7f98bc017173bc913d8167ff17b2723f4.jpg)

## 场景题

```c
给出年份和月份，求这个月有多少天？

1 3 5 7 8 10 12 ==> 31天

4 6 9 11 ==> 30天

2 ==> 28或者是29天

int year, mon;
scanf("%d%d", &year, &mon);
int dom;
switch (mon) {
case 1: case 3: case 5:
case 7: case 8: case 10:
case 12:
    dom = 31;
    printf("dom = %d\n", dom);
    break;
case 4: case 6: case 9: case 11:
    dom = 30;
    printf("dom = %d\n", dom);
    break;
case 2:
    dom = 28 + (year % 400 == 0 || year % 4 == 0 && year % 100 != 0);
    printf("dom = %d\n", dom);
    break;
default:
    printf("error!\n");
}
```

![](images/p02_79ac0edc59ee8097692228346e6f3cbf86a7ac9e4bf3bdb514941f0b00d2eb03.jpg)

## 实现函数内部的跳转 --> 重复做一些事情（循环结构）

```c
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
int main() {
    int i = 1;
    int total = 0;
label:
    total += i;
    ++i;
    if (i <= 100) {
    goto label;
    }
    printf("total = %d\n", total);
}
Microsoft Visual Studio 调试控制台
total = 5050
```

先写标签，再写goto，可以实现循环

goto语句应该要放在if结构里面，否则会产生死循环（死循环需要用任务管理器排除）

## goto 实现循环的问题

![](images/p02_fe401106b381642dd193d7e2f4c62ef33eeb9586bb5fb3b9da9ee6b81ac49fda.jpg)

迪杰斯特拉 goto有害

1、代码的可读性下降

2、性能问题（破坏了局部性）

我们一般情况不使用goto，就算是用goto，也不会用它来实现循环

goto一般的场景是做快速跳转——可以用goto离开多重循环，我们希望只用goto做向后跳转。

## while循环

while(表达式)

语句块

循环体.

入口条件

① 单个句子
② {多个句子}

![](images/p02_a1886520ac8b840d29782731bb7a23200232c2be56e9c3f66c02475c8eab7cb2.jpg)

离开循环.

为什么它会死循环？

while (i <= 100); { //先写循环体，再写入口条件 }

total += i;
++i;

离开循环.

如果不需要一个死循环, 那么我们需要让循环体去改变入口条件, 让它趋向于假.

## 题目 翻转整数

![](images/p02_6b7cff02b5f1994e525da067e997dd19077ae64086de653692332b543f325231.jpg)

## 输入一个整数，然后输出翻转之后的结果

1234 --> 4321

12345 --> 54321

先写循环体

![](images/p02_2e7fe12dffd701ee11b7bc8ad0e6be282aa23a5cf55769ba685cee908325a489.jpg)

![](images/p02_daafc1cdc47d9b94e9a9fc542f1dc033579b2d0eb18dfa92c55a7d7b25f2bd13.jpg)

使用循环解决问题的思路

1、代码中肯定存在重复的行为

2、先想循环体，把问题的中间状态列一个表格，观察各个数据的变化，设计合理的变量

3、入口条件，重点关注最后一次循环体（边界问题）

## 代码

```c
//翻转整数
int num;
scanf("%d", &num);
int input = num;
int output = 0;
while (input > 0) {
    output *= 10;
    output += input % 10;
    input /= 10;
}
printf("output = %d\n", output);
```

![](images/p02_407c4fd075eb7e53c82b82aaced4cff1db60eb96c83bccb61fe9389d3b12fd14.jpg)

![](images/p02_8e5aa48aa54d15c55001e21b5eee5e402a0e6a63a9fbca17328609ccdb483c31.jpg)

## 题目 小写转大写

![](images/p02_31957069a01da1c9a09e6f6c6f6d449cfb1824a303e6f6d249f98fe6f81572bd.jpg)

输入一行字符串，将其中的小写字母转成大写字母

hello world --> HELLO WORLD

NiHao123 --> NIHA0123

![](images/p02_12b6c4846fa16aaad39d0439c41f60f615d58420c74dd3f878e3cf2e55434ea9.jpg)

一个表达式. 挑行多个语句. $\Rightarrow$ 延号运算符.

## 入口条件做多件事情可以依靠逗号运算符

```c
//读取一行
char ch;
while (scanf("%c", &ch), ch != '\n') {
    if (ch >= 'a' && ch <= 'z') {
    ch -= 32; //小写字母 转成 大写字母
    }
    printf("%c", ch);
}
printf("\n");
return 0;
```

![](images/p02_b6408a6613556bf28152a91c8d4fbcf53f276d0104a98e2dcb4fc4b187ee4755.jpg)

![](images/p02_da88bac72d7164519ef82569877cab24900806a29e108e92c722703896f729a6.jpg)

```txt
① int i = 0;
while(i < 100){
// 循环体
++i;
}
②
```

执行100次的循环

for希望将循环的代码和主业务的代码分离更加清晰，方便阅读
for(初始化;入口条件;循环变量迭代)
语句块

```c
int total = 0;
for (int i = 1; i <= 100; ++i) {
    total += i;
}
printf("total = %d\n", total);
CA Microsoft Visual Studio 调试控制台
total = 5050
```

![](images/p02_c41bfbcc5ca09a2d9835dcaeed246360fe94552b8a58acf9c4a3683078995b5a.jpg)

![](images/p02_4c10d05088017ca7874ac2cdb243adffda80bad6e2ad5f9e941a2065bf13403e.jpg)

## do while循环

![](images/p02_9205b16117ac35c40be092a5f1f1e37c2b8a835ffd093fe20723081e85c33af7.jpg)

while(条件);

## 先执行语句块，再检查条件

int total = 0;
int i = 1;
do {
    total += i;
    ++i;
} while (i <= 100);
printf("total = %d\n", total);

## continue关键字

```txt
continue用在循环体里面
程序运行的时候遇到continue，就会跳过本次循环体，
直接开始下一次循环体
```

![](images/p02_1026c367ed3d116e8bdf46cc99eed1f9dcca6fa0c7c97c50aa44b75020bf01f7.jpg)

```c
场景：从2，4，6，8 ... 100
int i = 1;
int total = 0;
while (i <= 100) {
    if (i % 2 != 0) {
    ++i;
    continue; //continue之前记得迭代条件
    }
    total += i;
    ++i;
}
printf("total = %d\n", total);
```

```c
int total = 0;
for (int i = 1; i <= 100; ++i) {
    if (i % 2 != 0) {
    continue;
    }
    total += i;
}
printf("total = %d\n", total);
```

```c
举例子 1+2+3+4+5+...+n > 200
不确定次数的循环
int total = 0;
int i = 1;
while (1) {
    // 死循环 + 循环体里面break ==> 不确定次数的循环
    total += i;
    if (total > 200) {
    break;
    }
    ++i;
}
printf("total = %d, i = %d\n", total, i);
return 0;
```

## break关键字

![](images/p02_3c004a9e7cd7f72820f61962ce82a4c34afbe1924cd346708b15e96f08cd1029.jpg)

break之前在switch里面用过

现在是一种新用法

break只能出现循环体里面

当程序运行到break的时候，程序会跳出单层循环

![](images/p02_98dd86401d42c1ea587aa3462aeaeaed8e793f45660d9c5bd025a3f5c5ab7a6f.jpg)

枚举思想

![](images/p02_6b49a7becc97a8ee07eabb01f008e8d89ad9a21def76f24771379d6dfa8ba9e8.jpg)

面对一个问题的时候，直接将问题的所有可能性全部列出来，一个一个地去检查是否符合题目的要求 --> 暴力

循环

![](images/p02_252792371d94f6285b1b1f5d3931a4a0bbdb3d66565bd143a0ae98499a6df182.jpg)

<table><tr><td colspan="2">Description“水仙花数”是指一个三位数,其各位数字的立方和等于该数本身。例如,153是一个水仙花数,因为 $1^{3} + 5^{3} + 3^{3} = 153$ 。请编写程序,找出所有的三位水仙花数。</td></tr><tr><td>100 ~ 999</td><td><img src="images/p02_95cb944d022096f332b6714bd1474929d8e42fe2bf6c740b8b34dad79e4cfdbe.jpg"/></td></tr><tr><td>a 百b 十c 个.</td><td> $\overline{abc} = 100 * a + 10 * b + c$ .  $\stackrel{?}{=} a^{3} + b^{3} + c^{3}$  $a \in q$ . $b \in q$ 三幂循环.</td></tr></table>

## 水仙花数

![](images/p02_4397299d913bb0f027948600e2359bd86651adc76a157f58071dfa1a51c5feb5.jpg)

![](images/p02_e2de4380241f0a4c637e0ec10e7e297e85e14c90c1ef01f49c2a4fb6860d2bd3.jpg)

## 找完数

## Description

完数是指除本身以外的因子之和等于其本身的数。

任给一个自然数n,求n以内的所有完数。如果找不到，则输出"No"
    1 \~ n

Input一行：一个整数n. (0<n<10000)

## Output

有若干行：每一行一个完数。如果没有完数，则输出No

Sample Input 1

10

# 检查一个数是否为质数

![](images/p02_525e8cf2dac11dd154701bd075fa4ac10c20aaa5039e02d54ab0e1aa761e7c39.jpg)

Description
输入一个正整数，检查该数是否为质数

Input输入一个正整数

Output
输出Y或者N

![](images/p02_200ada08e792a2c475207c496e0475d091d6f1376150604652b433db89c969fc.jpg)

![](images/p02_097f2bcc0ae1defffa10a5201c46f99dc19dafcbf89ed16d3c4bda61ae2dbb7e.jpg)

Sample Input 1

Sample Output 1

能不能优化

从 2 \~ n-1 ----> 有没有办法少检查几次

假如一个数不是质数 x = a\*b (a, b不是1也不是x)

不可能 a > 根号x 并且 b > 根号x ===> 假如一个数

x不是质数，那么它至少有一个约数是小于等于根号x

![](images/p02_42ab78b5f1e82fb198ca17061ce8ea88db7653e956009bb437b1894bb0c3d01a.jpg)

---

<!-- 分块 03: p2038-2066 -->

## 函数

## 直觉:

\- 函数大概有什么用?

○ 参数 --> 函数体里面的指令 --> 返回

○ 把函数看成是程序的组件：

■ 可以把函数看成是小的子程序

■ 可以程序看成是不同的函数组合起来

\- 使用函数有什么好处?

○ 减少重复代码的冗余

![](images/p03_aa7d140b739564813033efe8d22ab55fa09e1e933ee309a11d0765c03fb9840b.jpg)

<table><tr><td>例子</td><td><img src="images/p03_4ee45d9775ddcf3bdacfce35086defa7652c4ebb7e4889d83ca00070cec14f35.jpg"/></td><td></td></tr><tr><td>现在有三组,每组里面有3个整数,请问每组里面的数据能否作为三角形的边长?</td><td></td><td></td></tr><tr><td>1,2,3</td><td rowspan="3">任意两边之和要大于第三边</td><td rowspan="3"><img src="images/p03_d91744103d4a5b5e14a8f70ec136d0b200ec75bc52e933717181fb1ea7cb97b1.jpg"/></td></tr><tr><td>2,3,4</td></tr><tr><td>4,5,6</td></tr></table>

![](images/p03_0d93c3af685f526532e52d89556465359a75c7b956787297c9c31e5351958b5d.jpg)

![](images/p03_627b646ca784d7ac2031a613dcb1ee2fa802b27ac32bde57a45baf3dd6656c42.jpg)

```c
int main() {
    int a1 = 1, b1 = 2, c1 = 3;
    int a2 = 2, b2 = 3, c2 = 4;
    int a3 = 4, b3 = 5, c3 = 6;
    if (a1 + b1 > c1 && a1 + c1 > b1 && b1 + c1 > a1) {
    printf("Is triangle!\n");
    }
    else {
    printf("Not triangle!\n");
    }
    if (a2 + b2 > c2 && a2 + c2 > b2 && b2 + c2 > a2) {
    printf("Is triangle!\n");
    }
    else {
    printf("Not triangle!\n");
    }
    if (a3 + b3 > c3 && a3 + c3 > b3 && b3 + c3 > a3) {
    printf("Is triangle!\n");
    }
    else {
    printf("Not triangle!\n");
    }
    return 0;
}
```

## 使用函数以后代码很精简

![](images/p03_bd06a36fd61ee94f9b8e4cd4b3bc4f7b01628670bfd712e357d7e8e53ceac1e9.jpg)

```c
// 暂时先把函数写在main函数的前面
// 返回值类型 函数名字 函数参数 函数体
void is_triangle(int a, int b, int c) {
    if (a + b > c && a + c > b && b + c > a) {
    printf("Is triangle!\n");
    }
    else {
    printf("Not triangle!\n");
    }
}
int main() {
    int a1 = 1, b1 = 2, c1 = 3;
    int a2 = 2, b2 = 3, c2 = 4;
    int a3 = 4, b3 = 5, c3 = 6;
    is_triangle(a1, b1, c1);
    is_triangle(a2, b2, c2);
    is triangle(a3, b3, c3);
```

![](images/p03_cf9aa7a99488815a2148ed6e918f490983893650b4e1f05b973209c769b25829.jpg)

![](images/p03_9df7b8a639f36a186633836b33df63b0fe85856c01dcd6d490001156c1552d4a.jpg)

## 函数的声明

通知编译器函数的一些信息：返回值类型、函数名、形式参数

在使用函数之前，必须有函数的声明

```c
void is_triangle(int a, int b, int c); //函数的声明
void is_triangle(int a, int b, int c); //声明可以多次
int main() {
    int a1 = 1, b1 = 2, c1 = 3;
    int a2 = 2, b2 = 3, c2 = 4;
    int a3 = 4, b3 = 5, c3 = 6;
    is_triangle(a1, b1, c1);
    is_triangle(a2, b2, c2);
    is_triangle(a3, b3, c3);
```

声明可以多次

![](images/p03_7159408499e0e11f8590db17fdf6fbb29ff02e2ceb26cce04422e3ad1376f0e6.jpg)

## 函数的定义

## 函数的定义就是把一个函数的所有信息全部描述出来 返回值类型 函数名字 形参列表 函数体

```txt
void is_triangle(int a, int b, int c) {
    if (a + b > c && a + c > b && b + c > a) {
    printf("Is triangle!\n");
    }
    else {
    printf("Not triangle!\n");
    }
}
函数定义会自带一次声明
函数定义在一个程序当中，只能有一次
```

![](images/p03_dd78b53effdbe6842d34b1a18a966f18b971c26257bea8463ac5838a6b7e0051.jpg)

<table><tr><td>函数调用</td><td><img src="images/p03_4ee45d9775ddcf3bdacfce35086defa7652c4ebb7e4889d83ca00070cec14f35.jpg"/></td></tr><tr><td colspan="2">函数调用语句之前,必须要先有函数声明</td></tr><tr><td colspan="2">is_triangle(a1, b1, c1);is_triangle(a2, b2, c2);is_triangle(a3, b3, c3);</td></tr><tr><td colspan="2">调用函数时,先写函数的名字,再写一对圆括号,在圆括号里面写传入的参数(实际参数实参)</td></tr><tr><td colspan="2">主调方:调用函数的这一方</td></tr><tr><td colspan="2">被调方:被调用的函数</td></tr><tr><td colspan="2">流程:主调方先准备实参,然后传入给被调方,调用被调函数,被调方执行函数体,返回之后将返回值给主调方</td></tr></table>

## 调试函数调用过程

主调方 main

被调方 is\_triangle

![](images/p03_b586f6642943729e110a7bd22964cbf0d378e1987f589fc3657a5fb2788bda39.jpg)

1、调试函数的时候要使用F11
而不是F10

2、主调函数去调用被调函数的时候，指令位置会跳转到被调函数，等被调函数返回之后，再回到主调方

```txt
void func1() {
}
void func2() {
    func1();
}
int main() {
    func1(); 
    func2();
    return 0;    已用时间 <= 1ms
}
```

main

![](images/p03_fce94f61e08778fcba28ff48ba9fd1e7c722ad31933cf0d7ff32a534059fde51.jpg)

后调用的函数先返回

## 函数调用的内存原理

内核区

![](images/p03_04323f6fa9c12dd106bc0404b889ad1c32b70cc54d1551198d68d49d47e90fc1.jpg)

由操作系统管理的

用户区

函数调用影响的是栈区

栈区有一个特征：后进先出每次调用函数，会开辟一个栈帧
栈帧会压入栈区；
每次函数返回，会弹出一个栈帧

![](images/p03_233ca42eb8bff6d3566e708eaec43ca74db5a81e460b3c8889c495732aa57a3d.jpg)

栈区的特征是后进先出

```txt
变量的作用域是以{}作为边界的
外部变量在内部依然可以生效
内部变量在外部不生效
C语言不支持函数嵌套定义：
- 函数外部的叫做全局
- 函数内部的叫做局部
```

![](images/p03_1e701512208032f68f3f88ac110667bf52e27f67692a11ba2befc7b0746dfea8.jpg)

## 描述变量的有效范围

```c
int a = 1;
void func() {
    int b = 2;
}
int main() {
    int c = 3;
    {
    int d = 4;
    // a b c d
    }
    // a b c d
    return 0;
}
```

![](images/p03_846896d9f1cf519eaf0019310e90e61289247f12142e4ea8eec4cdb3f43bf1ab.jpg)

int a = 1;
void func() {
    int b = 2;
}
int main() {
    int c = 3;

int d = 4;
int a = 2;
a = 3;
// a b c d --> 除了b

在内部作用域里面，可以起一个和外部变量重名的变量 ---> 隐藏

当程序运行到内部作用域的时候，外部变量就被藏起来了

全局a被藏起来了。在这个作用域中，只能访问内部a。

## 生存期

![](images/p03_d4357ee665e079bcb4ab37786bdef7b63c20143c358be969e537a58d2f8282eb.jpg)

程序运行的时候，变量申请内存和释放内存的时机

作用域，在写代码的时候考虑的

生存期，是在程序运行的时候考虑的

![](images/p03_a33cd6c216467cfb169458472e43d82c69f05e8ae71ffca09b0f724a1c1a635b.jpg)

## 示意图

程序一启动就有效
程序经也失效.

局部变量在栈帧里面.
函数调用时分配内存
函数定时释放内存。

![](images/p03_6853bb7cded8e4591b5e894a8a9c07300b582ebf00e20a846cea765b207704db.jpg)

用户区 存指令和数据

$$
\text { printf("swap, a = \%d, b = \%d\n", a, b) ; }
$$

$$
\text { printf } (" \text { main }, a = \% d, b = \% d \backslash n", a, b);
$$

在swap函数里面，交换成功

在main函数里面，交换失败

值传递.

![](images/p03_8b2c93a64a72717942eaa2a9d68f67b9854adb842bc4c548b65f23ad477d2e4d.jpg)

## 场景：

\- 如果需要5个变量？int a1,a2,a3,a4,a5;

\- 如果需要10个变量? int a1, ... a10;

\- 如果需要100个变量?

int arr[5];

![](images/p03_ff22f74922d90b2f100baa5f3acab644a54be56b12566802e9f1056bd448d020.jpg)

聚合数据结构 --> 数组

\- 连续

![](images/p03_c658c5ffaaf050f19e878f898d2c76f8a2bf26fdc205448fb5c5f2041466866c.jpg)

\- 元素的数据类型一致

\- 元素的下标是有序的 arr[0] arr[1] arr[2] arr[3] arr[4]

![](images/p03_a926514a990cc390f785c64b245c85d9b94eae5670e2a27d6fcf117949630f7c.jpg)

下标/索引. 从口开始计数。

## 数组的定义

![](images/p03_50452ff5ee53b4dc8ee302b46623c5012e9082bf509dbd00a96b60477265ad53.jpg)

## 元素的数据类型 数组名[数组长度];

```c
#define LEN 5
int main() {
    //数组的长度必须大于0&&是一个整数
    int arr[LEN]; //数组元素类型是int 长度为5 数组名是arr
    //下面是不推荐的写法 数组长度不应该是变量
    // int len = 5;
    // int arr[len];
    return 0;
```

数组的初始化

![](images/p03_19134733613029df99a95a66efc7e7c56ae5625b1fc02466d6260e9e1fab9c7e.jpg)

就是在定义的时候，就给数组的元素设置好值

![](images/p03_ce246b1002142c9d29380ff0e3dad3f5cc8a5d99d57aca156d5e23e1a50d6e74.jpg)

访问数组元素

int arr[5] = {1,2,3,4,5}

// 下标运算符 []

arr[0] arr[1] ... arr[4] // 范围是0 \~ N-1

→ 一个元素. 可以当成一个变量. ① 里面有值
② 有内存空间

![](images/p03_b6be22785021c4203869bd211d3f53355526bc0d13cfd18e19a8961c046eb06a.jpg)

## 数组元素的内存布局

```txt
int arr[5]
```

① 延续.

② 类型相同.

![](images/p03_3424fb994d56e8eb7a0779f907be5bb217b403e6e712134700d224444e159e87.jpg)

<table><tr><td>0x0000007F87F0F578</td><td>01</td><td>00</td><td>00</td><td>00</td></tr><tr><td>0x0000007F87F0F57C</td><td>02</td><td>00</td><td>00</td><td>00</td></tr><tr><td>0x0000007F87F0F580</td><td>03</td><td>00</td><td>00</td><td>00</td></tr><tr><td>0x0000007F87F0F584</td><td>04</td><td>00</td><td>00</td><td>00</td></tr><tr><td>0x0000007F87F0F588</td><td>05</td><td>00</td><td>00</td><td>00</td></tr></table>

1、数组的首地址和arr[0]的首地址是一样的

2、arr[i]的地址 = 数组首地址 + i\*sizeof(元素类型) ==> 如果想要访问某个元素，不需要知道数组的长度

3、[]运算符的本质：是先计算地址、再访问元素

![](images/p03_f4ff6f2f3c02e017ebf0ac83757c7ff4284d43b68ffffbbcfe7ac9134e4c92e3.jpg)

## 数组越界的例子

![](images/p03_e9838e990570bff657d53b10c5f05827166b322ff1bce9f48a35623c453eb36f.jpg)

```c
int arr[5] = { 1,2,3,4,5 };
int a = 20;
for (int i = 0; i < 13; ++i) {
    arr[i] = i + 1;
}
printf("a = %d\n", a);
```

<table><tr><td>已引发异常</td></tr><tr><td>Run-Time Check Failure #2 - Stack around the variable &#x27;arr&#x27; was corrupted.</td></tr><tr><td>使用 Copilot 分析 | 显示调用堆栈 | 复制详细信息 | 启动 Live Share 会话...</td></tr></table>

## 栈帧的大小限制

![](images/p03_1259f9e300ed7c0950127131ea39cdb1672fb31495d98b3c0c2023ca7e17d563.jpg)

只要是局部的变量，无论是单一变量还是数组，都分配在栈帧上面，数组的长度有没有限制？

## //char arr[1000000]; char arr[1200000];

必须大于all是一个数针
未经处理的异常

0x00007FF6351D1B97 处有未经处理的异常(在 017\_数组.exe 中):
0xC00000FD: Stack overflow (参数: 0x0000000000000001, 0x00000029F8E03000)。

使用 Copilot 分析 | 显示调用堆栈 | 复制详细信息 | 启动 Live Share 会话...
异常设置

![](images/p03_5a9719647aaa25e0a4fe0a275a79ad2fd4d23fe2f2bf52cd6471e2d45cf9754b.jpg)

## 修改栈帧的大小限制

![](images/p03_2e672ac45aa97cdfa5799b49237644559a33a7bedaa1bc4c0800f9e8d35d2140.jpg)

<table><tr><td>子系统</td><td>控制台 (/SUBSYSTEM:CONSOLE)</td></tr><tr><td>所需的最低版本</td><td></td></tr><tr><td>堆保留大小</td><td></td></tr><tr><td>堆提交大小</td><td></td></tr><tr><td>堆栈保留大小</td><td>2000000</td></tr><tr><td>堆栈提交大小</td><td></td></tr><tr><td>启用大地址</td><td></td></tr><tr><td>终端服务器</td><td></td></tr><tr><td>从CD交换运行</td><td>否</td></tr><tr><td>从网络交换运行</td><td>否</td></tr><tr><td>驱动程序</td><td>未设置</td></tr></table>

![](images/p03_ed8586830dc058215ff3a93dd3f3b74c7ba153598e2de4dc4c10688457fd1175.jpg)

## 使用函数传递数组

## []运算符

arr[i]的原理 先根据数组首地址、元素类型和下标i去计算一个地址，再根据地址去访问内存 --> 数组的长度没用的信息

C语言的作者在设计数组参数的时候，决定丢弃掉长度信息

![](images/p03_796b749c47fe4b5ae39d95f514585e75390ad65155727857b4a30051bff25e90.jpg)

```c
#include <stdio.h>
#define LEN 5
void func(int *arr, int length) { // length补充的参数
    //在被调函数中，数组会退化成一个地址，丢失了长度信息
    printf("func sizeof(arr) = %d\n", sizeof(arr));
    for (int i = 0; i < length; ++i) {
    printf("%3d", arr[i]); //[]运算符不需要长度信息
    }
    printf("\n");
```

```c
int main() {
    //在主调函数的位置，我们是知道数组的长度信息
    int arr[LEN] = { 1,2,3,4,5 };
    printf("main sizeof(arr) = %d\n", sizeof(arr));
    for (int i = 0; i < sizeof(arr)/sizeof(int); ++i) {
    printf("%3d", arr[i]);
    }
    printf("\n");
    func(arr, sizeof(arr)/sizeof(int)); //数组这个整体作为实参时，不需要[] return 0;
```

## 二维数组

一维数组 ---> 向量

二维数组 ---> 矩阵

int a[2][3]

int arr[M][N] M行数 N列数$a[0][0] \quad a[0][1] \quad a[0][2]$ $a[1][0] \quad a[1][1] \quad a[1][2]$

从计算机角度来看．二维数组也是一组数组元素类型是数组 → “数组的数组”
长度是行数.

int a[2][3]. 长度为2的数组，数组元素也是长度为3的数组

![](images/p03_5ccec31afc4018625bf7b9608bdbe7dee681ac1e478b14dd8482ccd1837b065f.jpg)  
$a[0][0] \quad a[0][1] \quad a[0][2] \quad a[1][0] \quad a[1][1] \quad a[1][2]$

→ 按照行优先存储

int arr[2][3]

arr[i][j]的地址如何计算?

行数不需要，列数需要。

先找arr[i][0]，再偏移

![](images/p03_78eb006dc79ea1e93c909142826c57d28db53b48f7525adba4df9ccf3aaaf275.jpg)

arr首地址 + i \* sizeof(int) \*3 + j \*sizeof(int)

---

<!-- 分块 04: p2067-2090 -->

地址、指针和指针变量

内存模型

![](images/p04_e3a2cd716720aebd637650b8603e513ef5d9f044dfa51e6c6d8b604e8d29f644.jpg)

我们想根据地址来访问内存中的数据

指针就是地址

指针变量是一个变量，变量的内存里面存储了一个指

针

![](images/p04_f7e6658ac6a64857e02118790b960d72f9fefd8932a482cdd35c7c5f2494411e.jpg)

指针变量的定义和初始化

![](images/p04_7644b0ca07f485cd3c059aaa33c921be576e1a87af85b93841c4f15cedaea415.jpg)

前提：先给目标申请内存，然后再来创建指针变量

基类型 \*指针变量名

![](images/p04_d94d7d7bc65c684c5ade947a72bfc915b11bd3ec8bce6b76b3be6da19b06da73.jpg)

基类型决定.

![](images/p04_3e6b5927369bf510fc2537c61623cb2e1c47a975cceacd73eb74bee0f7b0a2b1.jpg)

![](images/p04_ca560746d6d9aaf862a7c7317540675bab12ebade2ddb08f65bec618b2bd0bd5.jpg)

<table><tr><td>int main( ) { int i = 10; //int* p; // 不推荐这种写法 //int* p, q; //q是一个int //int *p, *q; //推荐将*和变量名写在一起 //int *p; // &amp;运算符出现在非定义语句里面,表示取地址的意思 //p = &amp;i; //p里面存储的地址值是i的地址 p指向i // 对指针变量赋值可以修改指针的指向 int *p = &amp;i; //定义一个指针变量p,初始化为指向i return 0; 已用时间&lt;=1ms }</td><td>c000000D8F575FBD4 0a 00 00 00 c000000D8F575FBD8 cc cc cc cc c000000D8F575FBDC cc cc cc cc c000000D8F575FBE0 cc cc cc cc c000000D8F575FBE4 cc cc cc cc c000000D8F575FBE8 cc cc cc cc c000000D8F575FBEC cc cc cc cc c000000D8F575FBF0 cc cc cc cc c000000D8F575FBF4 cc cc cc cc c000000D8F575FBF8 d4 fb 75 f5 c000000D8F575FBFC d8 00 00 00 c</td></tr></table>

## 间接访问

int i
int \*p = &i; //定义一个指针变量p，初始化为指向i

$$
\operatorname{printf} \left(" * p = \% d \backslash n", (* p)\right);
$$

// \*运算符出现非定义语句里面，解引用/间接访问

## 流程：

## 1、给目标去申请内存

2、准备一个指针变量，通过赋值or初始化的方式，让指针变量去指向目标

3、使用解引用运算符去间接访问目标

## 两种用途

![](images/p04_221de869c2090594487dd49fd8a055914559f484f5098272b411447d73cc9578.jpg)

1、传递指针和函数配合

2、偏移 指针和数组配合

![](images/p04_5d678d895720d8b85ef5048da0b692d5a9c6badea5ec9defb314abc3b57b473a.jpg)

## 指针的传递

```c
#include <stdio.h>
void swap(int a, int b) {
    int temp = a;
    a = b;
    b = temp;
    printf("swap a = %d, b = %d\n", a, b);
}
int main() {
    int a = 10, b = 5;
    swap(a, b);
    printf("main a = %d, b = %d\n", a, b);
}
```

![](images/p04_7591f8b2184c846511bf2adbc2b07eafeee85fb913183cb782c089766483c346.jpg)

由于值传递机制，被调函数中没有办法修改主调函数栈帧里面的内容

## \* 解引用/例按方向

```c
void swap(int* pa, int* pb) {
    int temp = *pa;
    *pa = *pb;
    *pb = temp;
    printf("swap *pa = %d, *pb = %d\n", *pa, *pb);
}

int main() {
    int a = 10, b = 5;
    int *pa, *pb;
    pa = &a;
    pb = &b;
    swap(pa, pb);
    printf("main a = %d, b = %d\n", a, b);
}
```

![](images/p04_b6b56adcdadb20fe780628c6b9070822afb4eed0db769c6873c31817240655cf.jpg)

## 指针的传递

## 指针的传递可以用来在被调函数中去修改主调函数栈帧的数据

1、主调方先给被修改的数据申请内存

2、被调方需要用数据的指针作为参数

3、被调方需要用解引用运算符去间接访问内存，修改内容

![](images/p04_b4fa8faabb40d139399139c95fc96db6f673f634f206cd1dfb93e5ff86af6360.jpg)

```c
对指针变量做加减法（只能加减整数）
int *p p和p+1有什么关系？

int main() {
    int i = 10;
    double d = 3.14;
    int* pi = &i;
    double* pd = &d;
    printf("pi = %p, pi+1 = %p\n", pi, pi+1); // 指针可以用%p作为占位符
    printf("pd = %p, pd+1 = %p\n", pd, pd+1);
    return 0;
} 选择 Microsoft Visual Studio 调试控制台
pi = 000000FDDE99F594, pi+1 = 000000FDDE99F598
pd = 000000FDDE99F5B8, pd+1 = 000000FDDE99F5C0
```

## 指针的偏移

![](images/p04_7138ef29bcd64515f9bdb1854b8519b2e9a13b2b91f510993de3d497f724bf57.jpg)

![](images/p04_21ee573b40461c863460bad8f97e67236527f9707c417022515bb10f0862b027.jpg)

```c
int arr[] = { 1,2,3,4,5 };
int* p = &arr[0];
for (int i = 0; i < 5; ++i) {
    printf("i = %d, p+i = %p, &arr[i] = %p\n", i, p+i, &arr[i]);
    printf("i = %d, *(p+i) = %d, arr[i] = %d\n", i, *(p+i), arr[i]);
```

## Microsoft Visual Studio 调试控制台

```python
i = 0, p+i = 000000BDD875FC08, &arr[i] = 000000BDD875FC08
i = 0, *(p+i) = 1, arr[i] = 1
i = 1, p+i = 000000BDD875FC0C, &arr[i] = 000000BDD875FC0C
i = 1, *(p+i) = 2, arr[i] = 2
i = 2, p+i = 000000BDD875FC10, &arr[i] = 000000BDD875FC10
i = 2, *(p+i) = 3, arr[i] = 3
i = 3, p+i = 000000BDD875FC14, &arr[i] = 000000BDD875FC14
i = 3, *(p+i) = 4, arr[i] = 4
i = 4, p+i = 000000BDD875FC18, &arr[i] = 000000BDD875FC18
i = 4, *(p+i) = 5, arr[i] = 5
```

![](images/p04_64632d9b60a020e31a8cb7055586699ebd185dafbbc4b218cbced592bf03defc.jpg)

## 指针和数组更加有意思的关联

```c
int arr[] = { 1,2,3,4,5 };
//int* p = &arr[0];
int* p = arr; //数组名赋值给指针变量
for (int i = 0; i < 5; ++i) {
    printf("i = %d, p+i = %p, &arr[i] = %p\n", i, p+i, &arr[i]);
    printf("i = %d, *(p+i) = %d, arr[i] = %d\n", i, *(p+i), arr[i]);
    printf("i = %d, p[i] = %d, *(arr+i) = %d\n", i, p[i], *(arr+i));
```

```python
i = 0, p+i = 0000005DBFAFFC28, &arr[i] = 0000005DBFAFFC28
i = 0, *(p+i) = 1, arr[i] = 1
i = 0, p[i] = 1, *(arr+i) = 1
i = 1, p+i = 0000005DBFAFFC2C, &arr[i] = 0000005DBFAFFC2C
i = 1, *(p+i) = 2, arr[i] = 2
i = 1, p[i] = 2, *(arr+i) = 2
i = 2, p+i = 0000005DBFAFFC30, &arr[i] = 0000005DBFAFFC30
i = 2, *(p+i) = 3, arr[i] = 3
i = 2, p[i] = 3, *(arr+i) = 3
i = 3, p+i = 0000005DBFAFFC34, &arr[i] = 0000005DBFAFFC34
i = 3, *(p+i) = 4, arr[i] = 4
i = 3, p[i] = 4, *(arr+i) = 4
i = 4, p+i = 0000005DBFAFFC38, &arr[i] = 0000005DBFAFFC38
i = 4, *(p+i) = 5, arr[i] = 5
i = 4, p[i] = 5, *(arr+i) = 5
printf("sizeof
```

1、数组不是指针，指针也不是数组

2、数组的数组名可以赋值给一个指针变量；也可以做加减法 --> 数组的数组名可以退化成&arr[0]

3、指针可以使用[]运算符

p[i] 等价于 $*(p+i)$

## 使用指针的原则

![](images/p04_0bc29bc0cc2df79c6480ee8a47defeb919a9ded41a664f7275e3eae23ea234da.jpg)

指针非常容易犯错

原则：我们必须先确保目标的存在，再考虑指向它的指针

![](images/p04_eb96249c702b771c928a24a52f6d640b39a1543c3e3e7e5ae88536edf6a52dcb.jpg)

$$
\operatorname{arr} [ ] = \{1, 2, 3 \};
$$

$$
(\text { int } i = 0; i <   3; + + i) \{
$$

$$
\text { printf("func arr[i] = \%d\n", arr[i]); }
$$

$$
\text { int } ^ {*} \text { p } = \text { func(); }
$$

$$
i = 0; i <   3; (+ + i) \{
$$

$$
\left(" \text { main } p [ i ] = \% d \backslash n", p [ i ]\right);
$$

![](images/p04_9f4591509967470066bab0817c778745a121327e3b9fd52a2df362b60dc1d824.jpg)

结论:
函数的返回值不能返
回指向自己局部变量
的指针

## 堆空间

malloc 申请内存
free 释放内存栈区：函数调用的时候申请内存
函数返回的时候释放内存

![](images/p04_3cf930c25f3cf14b373eb1aa03cb80eefebd153c044c38c1ac1a475b726ef23d.jpg)

数据段：放全局变量
程序运行的时候申请内存
程序结束的时候释放内存

堆区：由用户自己决定什么时候申请内存，什么时候释放内存

## malloc

![](images/p04_3c8704a86c334920d347d4edf53622912036424334d95257a704a5e3900867c1.jpg)

malloc

语法:

#include <stdlib.h>
void \*malloc(size\_t size);

功能：函数指向一个大小为size的空间，如果错误发生返回NULL。

![](images/p04_80387ace520527345215af38adac8514f2eb7eac0548c74eecb29798e83c10e2.jpg)

1、添加一个#include<stdlib.h>

2、函数名是malloc

参数是一个size\_t类型 无符号的8字节整数--- > 描述申请空间的大小
返回值是一个void \* (基类型还没有确定的指针，void \*类型的指针变量在解引用和偏移之前必须先强转成其他类型) ---> 描述申请空间的首地址

## 动态数组

```txt
int* func() {
    int* arr = (int*)malloc(3 * sizeof(int));
    arr[0] = 1;
    arr[1] = 2;
    arr[2] = 3;
    for (int i = 0; i < 3; ++i) {
    printf("func arr[i] = %d\n", arr[i]);
    }
    return arr;
}

int main() {
    int* p = func();
    for (int i = 0; i < 3; ++i) {
    printf("main p[i] = %d\n", p[i]);
    }
    free(p); //避免内存泄漏

}
```

![](images/p04_b9ef5298cea4212c6a0c4b13db62160de4502f832520e6653994a29f3f10a4fd.jpg)

堆空间的长度是可以在运行的时候确定的

## 空指针和野指针

![](images/p04_1d9c4b379b8f9795bd9daa0ff0b84aad8ace46a7d479aba39e0e355da2725c5f.jpg)

```c
void func(int* pi) {
    *pi = 100;
}
int main() {
    //int* p;
    //p = (int*)0x12345678;
    /// 这是一个野指针
    /**p = 100;
    //printf("*p = %d\n", *p);

    //int* p = NULL; //NULL底层就是0 --> 空指针
    //int i = 101;
    //p = &i;
    /**p = 100;

    int* p = NULL;
    int i = 100;
    p = &i;
    func(p);
    return 0;
}
```

![](images/p04_974cdffcec1aad1c847954dc845e918bfaae80c5eb2ef071f2b6b933b9e51782.jpg)

C风格的字符串

![](images/p04_a25d97339aff938bcdcb1ae65c9231248f25790c354843a38014a6ea20e8f34b.jpg)

字符串由一个或者多个字符组成的字符序列

C语言没有原生的字符串类型

![](images/p04_579b849b21844b41a4544393256c2daff6cf06d318f4fccacca3628e373582c4.jpg)

C语言的字符串是基于字符数组 char数组

C字符串 = 字符数组 + 在字符串的有效内容之后，要额外加一个ASCII码为0的终止符('\0')作为结尾

## 和字符串相关的函数

![](images/p04_23b7a921decd2439529bc1d88929849921f33009932e9b8521f74e5480e2be1f.jpg)

```txt
char str[10] = "hello"; // 数组长度 大于等于 有效长度+1 即可
printf("strlen(str) = %d, sizeof(str) = %d\n", strlen(str), sizeof(str));
return 0;
Microsoft Visual Studio 调试控制台
strlen(str) = 5, sizeof(str) = 10
```

## strcpy 拷贝字符串

```c
char to[10];
char from[10] = "hello";
// to = from; 数组是不能赋值的
strcpy(to, from);
printf("to = %s\n", to);
return 0;
CA Microsoft Visual Studio 调试控制台
to = hello
```

## strcpy是有风险的

![](images/p04_d4134586b299ccb89340ff1980831ab9826cbd5b2e2a5691c9bf928061c99b91.jpg)

```txt
char to[5];
char from[10] = "hello";
// to = from; 数组是不能赋值的
strcpy(to, from);
printf("to = %s\n", to);
return 0;
```

<table><tr><td colspan="4">已引发异常</td></tr><tr><td colspan="4">Run-Time Check Failure #2 - Stack around the variable &#x27;to&#x27; was corrupted.</td></tr><tr><td>使用 Copilot 分析</td><td>显示调用堆栈</td><td>复制详细信息</td><td>启动 Live Share 会话...</td></tr></table>

![](images/p04_255f976ed08f08567030855b93b810af5f938892200a089cb8d306464775ed73.jpg)

```c
#include <string.h>
int strcmp( const char *str1, const char *str2 );
```

```txt
str1 vs str2 = -1
str2 vs str1 = 1
str1 vs str3 = 0
```

![](images/p04_38ed1294d29cc0cb7bdd75d9654be9ab3b066c5efa2cf9ac528261992298d6ed.jpg)

字典序

```matlab
char str1[] = "back";
char str2[] = "backward";
char str3[] = "back";
printf("str1 vs str2 = %d\n", strcmp(str1, str2));
printf("str2 vs str1 = %d\n", strcmp(str2, str1));
printf("str1 vs str3 = %d\n", strcmp(str1, str3));
return 0;
```

![](images/p04_31c51c59b8f6be6a3ab004713158f9b8062600e3864b728048ba82c75921ef85.jpg)

返回值 解释
less than 0 str1 is less than str2
equal to 0 str1 is equal to str2
greater than 0 str1 is greater than str2

<table><tr><td>strcat 字符串拼接</td><td><img src="images/p04_0d22d340183a63acee32580670e4632ab741069f5f0291b3c6be886d45d89650.jpg"/></td></tr><tr><td>&quot;how&quot; &quot;ever&quot; --&gt; &quot;however&quot;</td><td></td></tr><tr><td>strcat</td><td rowspan="3">char str1[20] = &quot;how&quot;;char str2[] = &quot;ever&quot;;strcat(str1, str2);printf(&quot;str1 = %s\n&quot;, str1);Microsoft Visual Studio 调试控制台<img src="images/p04_0f457c58fd671e7a706e963d8877cde2d0291840ad5d24009ab91ecd7209ff38.jpg"/></td></tr><tr><td>语法:</td></tr><tr><td>#include &lt;string.h&gt;char *strcat( char *str1, const char *str2 );</td></tr></table>

```txt
从标准输入中读取字符串

scanf %s ----> 读取一个单词 ----> 以空白字符为边界，换行、空格、制表符

fgets ----> 读取一行句子 ----> 以换行为边界

//char str[20];
//scanf("%s", str); //str是一个数组 退化成指针
//printf("str = %s\n", str);

char str[20];
fgets(str, 20, stdin); //从stdin中读取一行到str，最大长度是20
int idx = strlen(str) - 1;
if (str[idx] == '\n') {
    str[idx] = '\0';
}
printf("str = %s\n", str);
```

![](images/p04_c5e0ce14abedc96ee3c7feb0e16ed3e024f36ac2b1cd260924edd2bc21e83b70.jpg)

## scanf和fgets的安全性

![](images/p04_f9d0e3ad3319a97565876f520b530537b422f5f80c742bab6190ec134fb6e71f.jpg)

## scanf的参数里面没有长度信息 --> 不安全

```perl
char str[4];
scanf("%s", str);
printf("str = %s\n", str);
return 0;
```

```txt
已引发异常
Run-Time Check Failure #2 - Stack around the variable 'str' was corrupted.
使用 Copilot 分析 | 显示调用堆栈 | 复制详细信息 | 启动 Live Share 会话...
```

```txt
fgets是否安全?
    char str[10];
    fgets(str, 10, stdin);
    printf("str = %s\n", str);
    return 0;
```

Microsoft Visual Studio 调试控制台

how are you
str = how are y

![](images/p04_c88bb0cfd290e158d955318f816806f5932aab6988f08786e300ba192bc3fdf4.jpg)

---

<!-- 分块 05: p2091-2105 -->

![](images/p05_4a78efb6da851c5b4d8943400c5d8f16330c014161e730bc1986072959766faa.jpg)

设计一个函数func的函数定义，在func的函数体里面，去调用func函数本身 --> 递归

void func() {
    foo();
}

![](images/p05_53990e0fa4bb3420df840b91990997fc992b6f1900be2e116da141c09c5fa041.jpg)

void func() {
    func();

![](images/p05_39d7806714304909f016a486d94425a2c41ee680953bd4197bf95c843a404dda.jpg)

<table><tr><td>void func(int i) {
    printf(&quot;i = %d\n&quot;, i);
    func(i - 1);
}
int main() {
    func(4);
    return 0;
}</td><td>{return _stdio_common_vfprintf(_CRT_INTERNAL_LO)
} #endif
_CL
_CL
#end if
未经处理的异常
0x00007FF93AA4A5A5 (ucrtbased.dll) (029_递归.exe 中)处有未经处理的异常: 0xC00000FD: Stack overflow (参数: 0x00000000000000001, 0x000000DC116F3FF8)。
使用 Copilot 分析 | 显示调用堆栈 | 复制详细信息 | 启动 Live Share 会话...
异常设置
const
const
va_list
关问题</td></tr></table>

## 无限递归带来的问题

![](images/p05_621ab63aafbd61f5b09bc17aa8eb600945297661c3a9d37db33016969d43a9c8.jpg)

由于栈区里面的栈帧太多，导致了栈溢出问题。

## 合理地设置递归出口

```c
void func(int i) {
    printf("i = %d\n", i);
    // 避免无限递归触发栈溢出，我们可以设计一个递归出口
    if (i <= 0) {
    return;
    }
    else {
    func(i - 1);
    }
}
int main() {
    func(4);
    return 0;
}
```

![](images/p05_f0479d07ff2a09e592cf55916fa93d27a4615c266099b6bb1e90a29404a64829.jpg)

![](images/p05_49e6aa580462944690b044f0601990ea2c0e9ab5a9a9ee01d6662edbf005978a.jpg)

## 爬楼梯问题

假设你正在爬一个楼梯。它总共有n阶台阶。每次你只能爬1阶或者爬2阶。

问：你有多少种不同的方法可以爬到楼顶？

![](images/p05_f197ea006b852a6a96c7c90cba0aedce104f52b97a42748fa46b536ea97b1d0c.jpg)

我们从传统的全局视角当中，很难去找到问题的解决方案

局部解决：把一个规模大一点的问题转移成规模小一点的问题

## 分治法

递推 回归

分而治之 divide and conquer

假设 num=1,2,3,4,...,n-1 都已经被解决了前面的基础上，去解决num = n的问题

组合计数问题-加法原理

num为n的数量 = num为n-1的数量 + num为n-2的数量

在

大问题可以转移成小问题

$$
\begin{array}{l} \text {n - - > n - 1 n - 2} \\ \text {n - 1 - - > n - 2 n - 3} \\ \text {n - 2 - - > n - 3 n - 4} \end{array}
$$

```c
int f(int n) {
    if (n > 2) {
    // 大问题 --> 小问题 --> 递归
    int result = f(n - 1) + f(n - 2);
    return result;
    }
    // 最小问题的解决方案
    else if (n == 2) {
    return 2;
    }
    else if (n == 1) {
    return 1;
    }
    }
    int main() {
    int n = 4;
    printf("f(n) = %d\n", f(n));
    return 0;
}
```

![](images/p05_21809e2fb4d72eac60c14bee50362613b24836d80937717fe535aa5ebba700b6.jpg)

![](images/p05_fe0be4b60efdb9ab130a7ced8a365a8da9c58b6a8c432fd4e0f02f279902d37f.jpg)

递归

大问题-->小问题 递推

问题的边界 回归

## 汉诺塔问题

现在有n个从小到大排列个圆盘，我们需要将圆盘全部移动到另一个柱子上，并遵守以下规则：

1. 每次只能移动一个圆盘

2. 移动过程中，大盘不能放在小盘上面

3. 只能移动最顶端的圆盘

![](images/p05_8b06281ccfba657a5dc6356f26fc416b1fb00e7f5fb325b72ef5b45747c0a61b.jpg)

## 汉诺塔问题的分而治之方案

1、将上面的前n-1个盘子 从 A移动到B

2、将最底下的第n个盘子 从 A移动到C

3、再将B上面的前n-1个盘子 从B移动到C

如果n为1，那么直接移动即可

![](images/p05_2adc555c5895bb28c7c17f8ddf997b3cade076a67f0531913a327e529fa2cce8.jpg)

## 汉诺塔代码

![](images/p05_b878560e08d15518213446398d8fb7cd4a28bd02cb380f2ee5f36588f47bf8e1.jpg)

```c
void hanoi(int n, char from, char buffer, char to) {
    // from 圆盘的原来位置
    // to 圆盘的最终位置
    // buffer 临时借用的位置
    if (n > 1) {
    // 前n-1个圆盘从 from 到 buffer
    hanoi(n - 1, from, to, buffer);
    hanoi(1, from, buffer, to);
    // 前n-1个圆盘从 buffer到to
    hanoi(n - 1, buffer, from, to);
    }
    else if (n == 1) {
    printf("move %c to %c\n", from, to);
    }
}

int main() {
    int n = 5;
    hanoi(n, 'A', 'B', 'C');
    return 0;
}
```

利用分而治之的思想进行排序

![](images/p05_28f741fa930b6c5a508a09adcc8bb1cb581067b3f4f67a739dad5d2505ae17f6.jpg)

现有一个无序的数组 （i < j 不一定有 a[i] < a[j]）

给出两个有序的小数组，如何可以合并成一个大的有

序数组

![](images/p05_a0204e55a9937bd112c810357480551a0fadbb8070d507cbede0660831650623.jpg)

![](images/p05_0beab1789c9906f9440be65a9588d599a7359786f0dcacf2e5d8b8795134845b.jpg)

1、将大问题转移成小问题

![](images/p05_8e2891c4da7a86bb869ebf7da82e8378c78ac8c6cb116e1c6d451434ee37b8fb.jpg)

2、最小问题的解决方案

有房

的

异数组有0 or 1个元亨时，
数组的自然有序。

合并有序数组

## 合并的功能

给出一个数组arr left, mid 有序 mid+1, right 有序

## 准备一个临时数组temp

![](images/p05_0423d87ecfff8193df86ff9c3d78e7f4209549e85e9a59d57a96dd6bd0cd6cef.jpg)

![](images/p05_1395a167a1853ed124362047f1f5a197adb252dca2306453e69f0d82f69679a4.jpg)

![](images/p05_7fb1c669fff3dc793de7d6168c2187802688c270dd2700c1da3e8de98cdd0a07.jpg)

```txt
void merge(int* arr, int* temp, int left, int mid, int right) {
    // arr[left] ~ arr[mid] 和 arr[mid+1] ~ arr[right] 进行合并
    // 1 将arr的内容备份到temp里面
    for (int i = left; i <= right; ++i) {
    temp[i] = arr[i];
    }
    // i访问左半边 j访问右半边 k存放结果
    int i, j, k;
    for (i = left, j = mid + 1, k = left; i <= mid && j <= right; ++k) {
    if (temp[i] < temp[j]) {
    arr[k] = temp[i];
    ++i;
    }
    else {
    arr[k] = temp[j];
    ++j;
    }
    }
    while (i <= mid) {
    arr[k] = temp[i];
    ++i;
    ++k;
    }
    while (j <= right) {
    arr[k] = temp[j];
    ++j;
    ++k;
    }
```

![](images/p05_d6e08f90233b573ca94a54679ab101a03f1ca075206ec12de1f779d33e3c392e.jpg)

![](images/p05_f5bffbac49eb20672ede399b08acfa91a565748fc1a6e0b5fab0212beb297c45.jpg)

![](images/p05_1864f9dee6b6d199406c501eb72f131243df563045feeb42087d5fd8248c9ccf.jpg)

```c
//归并排序
void mergeSort(int *arr, int *temp, int left, int right) {
    if (left < right) {
    int mid = (left + right) / 2;
    mergeSort(arr, temp, left, mid);
    mergeSort(arr, temp, mid + 1, right);
    merge(arr, temp, left, mid, right);
    }
}
int main() {
    int arr[] = {3,87,2,93,78,56,61,38,12,40};
    int temp[10];
    mergeSort(arr, temp, 0, 9);
    return 0;
}
```

![](images/p05_43f8b31bb6fcee878d12c8d738368a581f36aedc69ca2377a233579f0f976194.jpg)

---

<!-- 分块 06: p2106-2131 -->

## 结构体

![](images/p06_ecd4e1eaebcf911ed31595a25a8f3e0f36e70eaa155ddc37e3387c4fb174ecdd.jpg)

数据类型

基本数据类型 int\double\float\char

复合数据类型 数组\指针\结构体

结构体是一种由用户自定义的新的类型，它可以把多个不同类型的成员打包在一起组合成一个新的类型

## 结构体类型定义

![](images/p06_067f5a05c5d29667b87b30c140cc5a05d35b082498383a564accea60078ee8ec.jpg)

## //定义结构体类型

struct student\_s { // struct student\_s 是结构体类型的名字
    int id;
    char name[25];
    char gender;
    float Chinese;
    float Math;
    float English;
}; //分号是不可省略的

![](images/p06_41915620c09ad7ec59ff2514df9bba13da6a42b2dfe44cb08f77378c5bc79348.jpg)

## 结构体变量定义和初始化

![](images/p06_c53efb01ed3ac7e698dc709933ce5c633fb6be85cd9a32b2de7ae044bcc693c3.jpg)

```txt
int main() {
    //struct student_s stu; //结构体类型的变量
    struct student_s stu = {1001,"Caixukun", 'm',77.7,66.6,88.8};
    return 0; 已用时间 <= 1ms
}
```

![](images/p06_b182de84c6afcef9f41c7bab90f099cf21d18187f91dc3a0650e07c233cd5636.jpg)

## sizeof 计算占据空间大小

![](images/p06_d16882a5549860d62ac0a837e67f2f166d7430f259eb4a6517a024f7f678007e.jpg)

<table><tr><td>e9</td><td>03</td><td>00</td><td>00</td></tr><tr><td>43</td><td>61</td><td>69</td><td>78</td></tr><tr><td>75</td><td>6b</td><td>75</td><td>6e</td></tr><tr><td>00</td><td>00</td><td>00</td><td>00</td></tr><tr><td>00</td><td>00</td><td>00</td><td>00</td></tr><tr><td>00</td><td>00</td><td>00</td><td>00</td></tr><tr><td>00</td><td>00</td><td>00</td><td>00</td></tr><tr><td>00</td><td>6d</td><td>cc</td><td>cc</td></tr><tr><td>66</td><td>66</td><td>9b</td><td>42</td></tr><tr><td>33</td><td>33</td><td>85</td><td>42</td></tr><tr><td>9a</td><td>99</td><td>b1</td><td>42</td></tr></table>

## 内存对齐

![](images/p06_764cbab4bca225e1d87971147e5a494b41aad94b29b01938d9fcdaf162a11b00.jpg)

![](images/p06_3e9c6c211c4a8ca2cfa496f94f0f31fd493b8dba3085e855a715f318278fcf06.jpg)

## ->运算符

![](images/p06_64d611675b8f0ce69a3994fc44246da9aa3030e485807a5c3c27b37a34d501c2.jpg)

struct student\_s\* pstu = &stu;
// \*运算符的优先级低于.运算符
// ->运算符 先解引用再访问成员
// (\*pstu).id pstu->id
printf("\*pstu).id = %d, pstu->id = %d\n", (\*pstu).id, pstu->id);

Microsoft Visual Studio 调试控制台

stu = 1001 Caixukun m 77.699997 66.599998 88.800003

stu1 = 1001 Caixukun m 77.699997 66.599998 88.800003

(\*pstu).id = 1001, pstu->id = 1001

![](images/p06_0a6e56cebbddc7fa8ec118c74ca6e5ea5b760a9caa013c84d85468d122774364.jpg)

![](images/p06_cf7a4c807415262a1e1c02c704bdf8a219eb90ee7eedf577899c564f9d6aac92.jpg)

## 给类型起别名

```c
typedef int type_t; //给int起了别名叫type_t
//定义结构体类型
typedef struct { // struct student_s 是结构体类型的名字
    type_t id; //4+25+1+4+4+4
    char name[25];
    char gender;
    float Chinese;
    float Math;
    float English;
```

```txt
} student_t; //分号是不可省略的
```

```c
//typedef struct student_s student_t;
int main() {
    //struct student_s stu; //结构体类型的变量
    student_t stu = {1001,"Caixukun", 'm', 77.7, 66.6, 88.8};
```

![](images/p06_342ba1e8c0c4b9de7a4fc240c7b3d693a0c7a5d8a6ea68ffa923ce2f0b0e2340.jpg)

## 引用机制

![](images/p06_cbfb87e10e6dddc48f8b8779a21a036aad65946b2bac5a8ce9332f47cd5c59bf.jpg)

## C++的语法，简化指针的阅读难度

![](images/p06_616b43508ffabd36c8675be1775e0bd132fbd3f7d2558e1653c931dafc798fd9.jpg)

数组的特征

√ - 相同的元素类型

\- 连续存放

\- 有序的

![](images/p06_a107d775d92a4a0c33f1dccc322fb5da0d920817a70bbea0d6b98630806b6eeb.jpg)

随机访问

顺序线性取.

链表 也是一个线性表，它是一种链式结构，而不是顺序结构

## 链表的模型

![](images/p06_30c6d2ab1c5dabaf16c20781609297db5577860b1e9bb765f7e265747c1ec041.jpg)

在内存中，元素可以不是连续的

特征：

\- 访问某个元素的效率低

\- 空间利用率低

## - 插入和删除的效率高

![](images/p06_8054604f024ba7f02a67ead78adccee5ab11c403e25d30d6354b0236bb0babd0.jpg)

## 链表的代码实现

## 不带头结点 带头指针和尾指针 单链表

![](images/p06_a752b46084085807917a109f99120e2461253a2b28c731f569d7979a06875b89.jpg)

## 这种写法不对

```txt
struct node_s {
    int data; // 数据域
    struct node_s next; // 指针域 单链表只有一个指针域
} node_t;
```

结构体在设计的时候需要能够知道它的大小 ----> 结构体定义的时候不能嵌套同名结构体 ----> 但是可以放指针

## 链表的设计

![](images/p06_e59293e09f19aea935354bbfbb8a889b8d10b86b2368637cf051b30915a799dd.jpg)

![](images/p06_ee871100e38992b62664b597b9f8951c9eeae32f11eeeb17272023907302f461.jpg)

![](images/p06_451ecfbcb38bbaab12fbe251ec16bc490a13afed487533dace40a3c54a842f94.jpg)

```c
typedef struct link_list_s {
    node_t* phead;
    node_t* ptail;
} link_list_t;
```

## 最开始链表为空 phead和ptail的指向都是NULL就可以

了  
![](images/p06_15da57d7102f31dff359fe6840a7a1d141910b26bb775d16e4640eed16da2099.jpg)

a、将新统领的梯针成。指向原来的phead.

b. 将 phead 改成指向新结论。

![](images/p06_a6294e97dcf02e65345687778e08d2e16aa00980b276b612fa26647795c77ad6.jpg)

![](images/p06_06dea01f8514cc56beef288647cc4e33ae25cfd5d1bba65b42eca189cff33fa1.jpg)

![](images/p06_0286eaa0f051282d2d5e96522ea6650625be1f6d620d646924ad29234bf53ead.jpg)

![](images/p06_f174240f8ae4166b2d0db78609328ce92db27747e4bc8ec819d1b260bc20a42f.jpg)

## 头插法代码

![](images/p06_5d3e06419fd1f1035d112895d1a5f2d05df5a6a5184a0b86c9066c1487e9e3b7.jpg)

```c
void head_insert(link_list_t* plist, int data) {
    // 1 给新结点申请内存&&初始化
    node_t* pnew_node = (node_t *)malloc(sizeof(node_t));
    pnew_node->next = NULL; //新结点的指针域一开始总是NULL
    pnew_node->data = data;

    // 2 分类讨论
    if (plist->phead == NULL) {
    plist->phead = pnew_node;
    plist->ptail = pnew_node;
    }
    else {
    pnew_node->next = plist->phead;
    plist->phead = pnew_node;
    }
}
```

## 尾插法

![](images/p06_9c3eacaea24de1aa9991618a9bc7fcdc3b6a5a1cdbf1f786fc95971530f4ef77.jpg)

## 尾插法代码

![](images/p06_6b0c6bb9328c45e9dbebf82d98ee8e1e41c223790d3ba047fc3d7cc52c4aec25.jpg)

```c
void tail_insert(link_list_t* plist, int data) {
    // 1 给新结点申请内存&&初始化
    node_t* pnew_node = (node_t*)malloc(sizeof(node_t));
    pnew_node->next = NULL; // 新结点的指针域一开始总是NULL
    pnew_node->data = data;

    // 2 分类讨论
    if (plist->phead == NULL) {
    plist->phead = pnew_node;
    plist->ptail = pnew_node;
    }
    else {
    plist->ptail->next = pnew_node;
    plist->ptail = pnew_node;
    }
}
```

![](images/p06_2f5d4d0120e8f7153012a463f3e87ca3340bdb78abf983c35b58c84c0840e3b7.jpg)

头插张

![](images/p06_007485f48f214a8f7aa6e27699e2fee5dfaee56a557e0ec2edc40c08d88f77f7.jpg)

如果我们需要在一个结点的前面做插入，其关键是修改该结点前驱的指针域

双指针法：需要同时找两个指针

## 有序插入代码1

```c
void sort_insert(link_list_t* plist, int data) {
    // 1 给新结点申请内存&&初始化
    node_t* pnew_node = (node_t*)malloc(sizeof(node_t));
    pnew_node->next = NULL; // 新结点的指针域一开始总是NULL
    pnew_node->data = data;

    // 2 分类讨论
    if (plist->phead == NULL) { // 没有结点的情况下不能用双指针
    plist->phead = pnew_node;
    plist->ptail = pnew_node;
    }
    else if (plist->phead->data > data) {
    // 插入的结点比第一个结点都还要小，退化成头插法
    pnew_node->next = plist->phead;
    plist->phead = pnew_node;
    }
```

![](images/p06_e6691ae7bb28e232547d238031170d386467124cb6627c9cd3ddc9f8d731be06.jpg)

```c
else { //使用双指针法寻找待插入的位置
    node_s* ppre = plist->phead;
    node_t* pcur = ppre->next;
    while (pcur != NULL) {
    if (pcur->data > data) {
    ppre->next = pnew_node;
    pnew_node->next = pcur;
    break;
    }
    ppre = ppre->next;
    pcur = pcur->next;
    }
    if (pcur == NULL) { //尾插法
    plist->ptail->next = pnew_node;
    plist->ptail = pnew_node;
    }
}
```

![](images/p06_9afa18108f0e186634d46866c5c6b121cc3b678d653092e334ccada5494c04f8.jpg)

## 链表的删除

1、链表为空

2、删除链表第一个结点

3、删除其他结点

![](images/p06_ae3607f396bc05a2695032c54e6258314c12c158948f7e4361909d831d700011.jpg)

![](images/p06_b400d76ba43bb4bc7ed0be247c798103cbc7df72c2f5de7873aafd223318b890.jpg)

## 链表删除代码1

![](images/p06_4ae5898a243ec719c6845b96ac0e6763ef2d3656184bb37f2d9e67f2ef6f2129.jpg)

```c
void list_delete(link_list_t* plist, int data) {
    node_t* pcur = plist->phead; //pcur用来记录待删除结点的地址
    if (plist->phead == NULL) {
    printf("Error:list is empty!\n");
    return;
    }
    else if (pcur->data == data) { //头部删除
    plist->phead = pcur->next;
    if (plist->phead == NULL) { //删除了之后，链表为空
    plist->ptail = NULL;
    }
    }
}
```

![](images/p06_f565fac6a0bc0c5951b5e31e570a581adcf96b62dfa581c83f6e563de54cbe7a.jpg)

## 链表删除代码2

![](images/p06_8d047803f81f6a8a6019c8c43f9afcb5174b210508654e07ce4de4ebf38165fa.jpg)

```c
else { // 某一个结点的指针域会发生改变，用双指针法
    node_t* ppre = plist->phead;
    pcur = ppre->next;
    while (pcur != NULL) {
    if (pcur->data == data) {
    ppre->next = pcur->next;
    break;
    }
    ppre = ppre->next;
    pcur = pcur->next;
    }
    if (pcur == NULL) { //待删除的结点不存在，报错
    printf("Error:no such node!\n");
    return;
    }
    if (pcur == plist->ptail) {
    plist->ptail = ppre;
    }
}
free(pcur);
pcur = NULL;
```

---

<!-- 分块 07: p2132-2144 -->

![](images/p07_ea7385ecf0d353fe49968e1aa448272950135885f1f51357fdc9cced13dd3759.jpg)

# 王道 27 考研数据结构期中考试

## 考试说明

考试说明：考察前五章小题，难度接近真题。满分 100 分，共 20 道选择题，每题 5 分。请在 60 分钟内完成。

## 题目

1. 下列程序段的时间复杂度是（）
1 x=91; y=1;
2 while (y<n){
3 if (x>100) {x=x-10; y=2\*y}
4 else x++;
5 }
A. O(1)
B. O(log₂n)
C. O(n¹/²)
D. O(n)

后续关注公众号[研大]
A. O(1)
B. O(log₂n)
C. O(n¹/²)
D. O(n)

2. 不同程序的时间函数如下，当 n 足够大时，时间复杂度最大的是（）
A T(n)=logn+5000n
B T(n)=n²-8000n
C T(n)=n³+5000n
D T(n)=2nlogn-1000n

3.下列叙述中正确的是（）
①线性表在链式存储时，查找第i个元素的时间同i的值成正比
②线性表在链式存储时，查找第i个元素的时间同i的值无关
③线性表在顺序存储时，查找第i个元素的时间同i的值成正比
A. 仅①
B. 仅②
C. 仅③
D. ⑩⑪

![](images/p07_2f780e54f7b96ae0c9e902d59cdd6fddd670617918899cf371de71f15669e3e4.jpg)

4.若线性表最常用的操作是存取第i个元素及其前驱和后继元素的值，为节省时间应采用的存储方式（）。  
A.单链表  
B.双向链表  
C.单循环链表  
D.顺序表

5.在单向链表中，执行哪项操作的效率最低，通常需要遍历大部分链表？
A.在一个已知位置的结点后插入一个新结点
B.删除链表的头结点
C.删除链表的尾结点
D.在链表头部插入一个新结点

6.对于不带头结点的链栈 L（next 域表示该结点下一个元素），top 指针指向栈顶元素（栈顶在链头方向），则 x 结点进栈操作为
A top->next=x;top=x;
B top=x;top-next=x;
C top=x;x->next=top;
D x->next=top;top=x;

7. 在散列表中，解决冲突的开放定址法与链地址法相比，其主要缺点是什么？
A. 链地址法的实现比开放定址法复杂得多。
B. 链地址法需要更多的存储空间。
C. 开放定址法更容易出现“聚集”现象，影响性能。
D. 开放定址法无法处理哈希表被填满的情况。

8.已知一算术表达式的中缀形式为 A+B\*C-D/E，后缀形式为 ABC\*+DE/-，其前缀形式为（）
A . -A+B\*C/DE
B . -A+B\*CD/E
C . -+\*AB/CDE
D . -+A\*BC/DE

9.使用栈 S 进行括号匹配，括号序列为“{{}([()])[])”，则栈 S 的容量至少是（）
A. 2
B. 3

![](images/p07_4b72dcbd746305a8005a7a4402e7efb24d4ac8751bab48316b0c63dd50124d38.jpg)

C. 4
D. 5

10. 已知初始为空的队列 Q 的一端能进行入队操作又能进行出队操作，另一端只能进行入队操作。若 a 的入队序列是 1, 2, 3, 4, 5。则不能得到的出队序列是（）
A. 5, 4, 3, 1, 2
B. 5, 3, 1, 2, 4
C. 4, 2, 1, 3, 5
D. 4, 1, 3, 2, 5

11.有一个 10 阶的三对角矩阵 M，其元素 $m_{i,j}$ ( $1 \leq i, j \leq 10$ ) 按列优先依次压缩存入下标从 0 开始的一维数组 A 中，则 A[20] 对应的元素是（）

A. $m_{7,7}$ B. $m_{8,8}$ C. $m_{8,7}$ D. $m_{7,8}$

12.采用 KMP 算法进行模式匹配。主串 S='ABCABCDABABCDABCDABDE'，模式串 T='ABCDABD'。当第三次发生“失配”（S[i]≠T[j]）时，单个字符间的累计比较次数是（）
A. 14
B. 13
C. 12
D. 6

13.对于根结点编号为 1 的完全二叉树，编号为 i (i≠0) 的结点父结点的编号为（）
A. (i+1)/2
B. i/2
C. (i-1)/2
D. i/2+1

14. 已知一棵完全二叉树中共有 626 个结点，叶子结点的个数应为（）。  
A. 311  
B. 312  
C. 313  
D. 314

![](images/p07_686226685a7d4ca4a8c0e4357d8df2cef32c651e0a3b87f79006aef38a9d94d5.jpg)

15.具有 300 个结点的二叉树，其高度至少应为（）。A. 10 B. 7 C. 8 D. 9

16.二叉树 T 共有 4 个结点，若采用顺序存储结构保存，每个结点占 1 个存储单元，则存放该二叉树需要的存储单元数量最多是（）
A. 4
B. 7
C. 8
D. 15

17. 某森林 F 对应的二叉树为 T，若 T 的先序遍历序列是 a, b, d, c, e, g, f，中序遍历序列是 b, d, a, e, g, c, f，则 F 中树的棵数是（）
A. 1
B. 2
C. 3
D. 4

18.下列关于并查集的说法中，正确的是（）
A、并查集是双亲表示法存储的树
B、并查集是孩子表示法存储的树
C、并查集的效率和树的高度无关
D、并查集可以用于迪杰斯特拉算法求最短路径

19. 分别以 6, 3, 8, 12, 5, 7 对应叶结点的权值构造的哈夫曼树的深度为（）
A. 6
B. 5
C. 4
D. 3

20. 对于 $n (n \geq 2)$ 个字符构造的二叉哈夫曼树，每个字符结点的权值都大于 0（但各结点权值可能相等）。则下列叙述错误的是（）
A. 树中两个权值最小的结点一定是兄弟结点
B. 该哈夫曼树的最大高度是 n
C. 该哈夫曼树的结点总数为 2n-1

D. 所有非叶结点的权值之和不小于所有叶结点的权值之和

![](images/p07_c34477f98c875914f5a8e30a2189447b788184fba49851f8ac14172b20aba0ab.jpg)

## 答案解析

1. 下列程序段的时间复杂度是（）

A. $O(1)$ B. $O(\log_2 n)$ C. $O(n^{1/2})$ D. $O(n)$

参考答案：B

本题要求具备一定的代码阅读能力。x 的初值为 91，每执行 10 次 x++，就执行一次 y=2\*y，且 x 恢复为初值 91。也就是说，每 11 次循环，会导致 y=2\*y。当 y≥n 时停止 while 循环，因此时间复杂度为 O(11log₂n) = O(log₂n)。

2. 不同程序的时间函数如下，当 n 足够大时，时间复杂度最大的是（）
A T(n)=logn+5000n
B T(n)=n²-8000n
C T(n)=n³+5000n
D T(n)=2nlogn-1000n

参考答案：C

本题考察时间复杂度，多个项相加时，只保留最高阶项由于巴啦啦能量——“常<对<幂<指<

阶”，因此

![](images/p07_105a67bae81a030d67271391aa3b2c71c8edbe23e95e245678bd0c852d1e5df9.jpg)

$T(n)=\log n+5000n=O(n)$ $T(n)=n^{2}-8000n=O(n^{2})$ $T(n)=n^{3}+5000n=O(n^{3})$ $T(n)=2n\log n-1000n=O(n\log n)$ 所以 $O(n^{3})$ 复杂度最大，选 C。

3.下列叙述中正确的是（）
①线性表在链式存储时，查找第i个元素的时间同i的值成正比
②线性表在链式存储时，查找第i个元素的时间同i的值无关
③线性表在顺序存储时，查找第i个元素的时间同i的值成正比
A. 仅①
B. 仅②
C. 仅③
D. ⑩⑪

参考答案：A

线性表在链式存储时，查找第i个元素的时间同i的值成正比。线性表在顺序存储时，查找第i个元素的时间同i的值无关

4. 若线性表最常用的操作是存取第 i 个元素及其前驱和后继元素的值，为节省时间应采用的存储方式（）。  
A. 单链表  
B. 双向链表  
C. 单循环链表  
D. 顺序表  
参考答案：D

注意到，题目要求存取第i个元素及其前驱和后继，ABC三个选项找到第i个元素的时间复杂度均为 $O(n)$ ，而D选项对于这3个位置的存取的时间复杂度均为 $O(1)$ ，故选D。

5.在单向链表中，执行哪项操作的效率最低，通常需要遍历大部分链表？
A.在一个已知位置的结点后插入一个新结点
B.删除链表的头结点
C.删除链表的尾结点
D.在链表头部插入一个新结点
参考答案：D

要删除尾结点必须要从头结点开始遍历整个链表找到倒数第二个结点才能操作。

![](images/p07_c1f1f0f79a4c28d1a8a92adcaa7b92d01d663bcd18bcb83f07340575985083a1.jpg)

6.对于不带头结点的链栈 L（next 域表示该结点下一个元素），top 指针指向栈顶元素（栈顶在链头方向），则 x 结点进栈操作为
A top->next=x;top=x;
B top=x;top-next=x;
C top=x;x->next=top;
D x->next=top;top=x;

## 参考答案：D

## 本题考察链栈的操作

x 入栈之后 x 下一个元素为原来的 top，所以先把 x->next=top，然后更新 top，栈顶元素指向 x。

7. 在散列表中，解决冲突的开放定址法与链地址法相比，其主要缺点是什么？
A. 链地址法的实现比开放定址法复杂得多。
B. 链地址法需要更多的存储空间。
C. 开放定址法更容易出现“聚集”现象，影响性能。
D. 开放定址法无法处理哈希表被填满的情况。

## 参考答案：C

开放定址法可能导致已占用的位置连成一片，是的后续插入和查找的探查序列变长，从而性能下降。而链地址法会生成新的链表结点，不会导致聚集现象。

8.已知一算术表达式的中缀形式为 A+B\*C-D/E，后缀形式为 ABC\*+DE/-，其前缀形式为（）
A . -A+B\*C/DE
B . -A+B\*CD/E
C . -+\*AB/CDE
D . -+A\*BC/DE

## 参考答案：D

中缀表达式转后缀/前缀表达式有两种实现代码，一种是基于“栈”进行表达式转化，另一种是基于“表达式树”进行转化。本题给出了中缀形式、后缀形式，是在暗示可以使用“表达式树”。

可将算术表达式的中缀形式作为一棵二叉树（表达式树）的中序遍历序列，将后缀形式作为这棵二叉树的后序遍历序列，再由二叉树的中序遍历序列和后序遍历序列唯一的确定这棵二叉树，在对其进行先序遍历，就可得出算术表达式的前缀形式。表达式树如下所示：

![](images/p07_278491527cf2ce0f134e3c16215d06e81e6823f3f117ed57bf1fdcb243c739ca.jpg)

![](images/p07_73752471386832430bd1067b73ef99fe08d2b99b794f880dda3a177b884d5bc5.jpg)

对表达式树进行前序遍历，得到前缀表达式：-+A\*BC/DE

注：用“表达式树”进行中缀转后缀，得到的结果与用“栈”转的后缀是一样的。但用“表达式树”进行中缀转前缀，得到的结果与用“栈”转的前缀有所区别。如果用“栈”实现中缀转前缀，那么得到的前缀表达式应该是：+A-\*BC/DE。

前缀表达式并不唯一，上面提到的两种形式都正确，只是转化算法导致了结果差异。

9.使用栈 S 进行括号匹配，括号序列为“{{}([()])[])”，则栈 S 的容量至少是（）
A. 2
B. 3
C. 4
D. 5

参考答案：C

括号匹配的过程中，扫描到左括号，则入栈，扫描到右括号，则弹出栈顶左括号，并与右括号进行匹配。栈 S 的变化如下：

①入栈，②入栈，③出栈，④入栈，⑤入栈，⑥入栈，⑦出栈，⑧出栈，⑨入栈，⑩出栈，
[入栈，[出栈，（出栈，{出栈
当运行到第⑥步时，栈内元素最多，共4个，因此栈的大小至少为4

10. 已知初始为空的队列 Q 的一端能进行入队操作又能进行出队操作，另一端只能进行入队操作。若 a 的入队序列是 1, 2, 3, 4, 5。则不能得到的出队序列是（）
A. 5, 4, 3, 1, 2
B. 5, 3, 1, 2, 4
C. 4, 2, 1, 3, 5
D. 4, 1, 3, 2, 5

参考答案：D

题目应是一种输出受限的双端队列，因此根据选项 C 和 D，若 4 是第一个出队的元素，那么至少 1，2，3，4 已全部入队，则队列中 2 应该与 1 相邻，出队时顺序也应该相邻，所以选项 D 错误。

11.有一个 10 阶的三对角矩阵 M，其元素 $m_{i,j}$ （ $1 \leq i, j \leq 10$ ）按列优先依次压缩存入下标从 0 开始的一维数组 A 中，则 A[20] 对应的元素是（）
A. $m_{7,7}$ B. $m_{8,8}$ C. $m_{8,7}$ D. $m_{7,8}$

![](images/p07_b2c309ab505ef43f5f19dad074b0c313671fb4793a080791c00a49eba86726c1.jpg)

参考答案：D

三对角矩阵按列优先方式压缩存储。A[20] 是第 21 个元素。三对角矩阵的前 7 列共 $2 + 3 \times 6 = 20$ 个元素。因此第 21 个元素刚好是第八列的第一个元素，即 $m_{7,8}$

12.采用KMP算法进行模式匹配。主串S='ABCABCDABABCDABCDABDE'，模式串T='ABCDABD'。当第三次发生“失配”（S[i]≠T[j]）时，单个字符间的累计比较次数是（）
A. 14
B. 13
C. 12
D. 6

参考答案：C

处理这个题目，并不需要求 next 数组，发生失配的时候，模式串往后滑就行。可以快速做题
S: ABCABCDABABCDABCDABDE
T: ABCDABD
第一次发生失配，累计比较了 4 次字符
S: ABCABCDABABCDABCDABDE
T: ABCDABD
第二次发生失配，累计比较了 4+7 次字符
S: ABCABCDABABCDABCDABDE
T: ABCDABD

第三次发生失配，累计比较了 $4+7+1$ 次字符，即累计对比 12 次

13.对于根结点编号为 1 的完全二叉树，编号为 i（i≠0）的结点父结点的编号为（）
A. (i+1)/2
B. i/2
C. (i-1)/2
D. i/2+1

参考答案：B本题考察完全二叉树

在完全二叉树中，如果根结点为 1，那编号为 k 结点的左儿子为 2k，右儿子为 2k+1，所以父结点编号=子结点编号/2，可以采用特殊值检验，根结点左儿子为2，右儿子为3满足i/2，选B注：很多同学的疑问点在于，i/2是不是应该向下取整？当然，向下取整是可以的。不过在C语言中，如果两个整数相除，默认只会保留整数部分，也就是天然地做了“向下取整”。因此此题答案可以结合“C语言整数相除”来理解。有时候出题老师不会把所有问题都说明白，大家要注意结合一些专业课常识来做题。

![](images/p07_10bdb57799064d24548301f0e5400e2ff51db012a1e2c4aba2bc4819af04c6c6.jpg)

14. 已知一棵完全二叉树中共有 626 个结点，叶子结点的个数应为（）。  
A. 311  
B. 312  
C. 313  
D. 314

## 参考答案：C

首先根据完全二叉树的树高公式 $h = \left|log_2(n + 1)\right|$ ，可得 $h = 10$ ，根据满二叉树的结点数与树高的关系，得到高为9的满二叉树的结点数为511，那么说明该完全二叉树第10层的结点数为115个，又因为满二叉树的第h层的结点个数，故该树第9层的结点个数为256，第10层的结点是第9层的前58个结点的孩子，也就是说第9层有198个叶结点（256 - 58），而第10层有115个叶结点，则该树共有313个叶结点，故选C。

另一种更快的做法：用 n0、n1、n2 表示度为 0、1、2 的结点的个数，则：对于完全二叉树，n1 只可能是 1 或 0。若结点总数为偶数，则 n1=1，若结点总数为奇数，则 n1=0。显然，本题中，n1=1。由于结点总数=总度数+1，因此 $626 = n1 + 2n2 + 1 = 1 + 2n2 + 1$ 。解得 n2=312，n0=626-n2-n1=313。

15.具有 300 个结点的二叉树，其高度至少应为（）。  
A. 10 B. 7 C. 8 D. 9

参考答案：D

题目说高度至少为，那这棵树越矮越好，也即每一层的结点数越多越好，总结点数相同时完全二叉树的树高是最小的，完全二叉树的树高为 ，代入题目数值，得 h = 9 ，故答案选择 D。

16.二叉树 T 共有 4 个结点，若采用顺序存储结构保存，每个结点占 1 个存储单元，则存放该二叉树需要的存储单元数量最多是（）
A. 4
B. 7
C. 8
D. 15

参考答案：D

二叉树的顺序存储，需要将结点与“完全二叉树”对应。当每个分支结点都只有右孩子时，所需要的存储单元数量最多。二叉树的形态如下：

![](images/p07_1baa48649aab6d532416e0b36ac0757c2f6c9c202a765b520667aee9a3f4f28c.jpg)

![](images/p07_8f8cab6fa2d87149899502490bfd26dacba825775144d105a916699a491493ea.jpg)

此题可以利用完全二叉树结点编号之间的关系来推导，对于一棵完全二叉树，若根结点编号从1开始，则每个分支结点i的右孩子编号为 $2i+1$ 。由此可得，最下层的叶子结点对应完全二叉树的结点编号为15。因此，该二叉树需要的存储单元数量最多是15。

当然，也可以用另一个思路来计算，h 层的满二叉树有总共有 $2^{h}-1$ 个结点，因此四层满二叉树总共有 15 个结点。

17. 某森林 F 对应的二叉树为 T，若 T 的先序遍历序列是 a, b, d, c, e, g, f，中序遍历序列是 b, d, a, e, g, c, f，则 F 中树的棵数是（）
A. 1
B. 2
C. 3
D. 4

参考答案：C 永久微信1931637888

现根据先序、中序遍历序列，恢复出二叉树如下图所示。在森林对应的二叉树中，一个结点的左孩子是其孩子，一个结点的右孩子是其兄弟（辈分相同）。森林对应的二叉树中，从根结点开始，一路往走，每个结点对应一棵树的根。因此森林 F 共有 3 棵树，树根分别是 a、c、f。

![](images/p07_84a2228624cc312da3416dbbc86542231ad43d6f782bb764f895610ae8f42de9.jpg)

18. 下列关于并查集的说法中，正确的是（）
A、并查集是双亲表示法存储的树
B、并查集是孩子表示法存储的树

![](images/p07_c42a35f86793bd2b0ed9a1961d85228429556e618001dc3f48766a22076d6bb4.jpg)

C、并查集的效率和树的高度无关  
D、并查集可以用于迪杰斯特拉算法求最短路径

参考答案：A

并查集是双亲表示法存储的树，Find 查找操作的效率和树的高度相关，树越矮，效率越高，A 正确，BC 错误。并查集的常见应用：①克鲁斯卡尔算法求最小生成树；②求无向图的连通分量；③判断无向图的连通性。并查集不会用于迪杰斯特拉算法，D 错误。

19. 分别以 6, 3, 8, 12, 5, 7 对应叶结点的权值构造的哈夫曼树的深度为（）
A. 6
B. 5
C. 4
D. 3

参考答案：C

按照哈夫曼树构造方法手动模拟即可得答案。哈夫曼树的一种可能形态如下图所示：

![](images/p07_09d9aaa07f2969c10383edf4a271c4d2eecbc0f0f17d55ac9a027f4eaae4223b.jpg)

20. 对于 $n (n \geq 2)$ 个字符构造的二叉哈夫曼树，每个字符结点的权值都大于 0（但各结点权值可能相等）。则下列叙述错误的是（）
A. 树中两个权值最小的结点一定是兄弟结点
B. 该哈夫曼树的最大高度是 n
C. 该哈夫曼树的结点总数为 2n-1
D. 所有非叶结点的权值之和不小于所有叶结点的权值之和

参考答案：A

A 选项：该选项不严谨，若各个字符结点的权值都为 1，则所有的结点都是“权值最小的结点”，但不一定都是兄弟。
B 选项：根据哈夫曼树的构造过程，包含 n 个叶结点的哈夫曼树，最大高度为 n。
C 选项：二叉哈夫曼树中，只有度为 2 和度为 0 的结点。度为 0 的结点数为 n，假设度为 2 的结点数为 m，则 $2m+1=m+n$ ，即 m=n-1。因此该哈夫曼树的结点总数为 2n-1。
D 选项：根据哈夫曼树的构造过程可知，单独一个根结点的权值，就等于所有叶子结点的权值之和，再加上其他非叶结点的权值，一定大于所有叶子结点的权值之和。

![](images/p07_2931ac0aeee106299ad03bc3f3bde8d9866c3601464f2add51e7dd13b6b27126.jpg)

后续关注公众号[研大]永久微信1931637888

---

<!-- 分块 08: p2145-2153 -->

# 王道 27 考研数据结构期末考试

## 考试说明

考试说明：考察前八章小题（主要考后三章），难度接近真题。满分 100 分，共 20 道选择题，每题 5 分。请在 60 分钟内完成。

## 题目

1. 如果无向图 G 必须进行两次广度优先搜索才能访问其所有顶点，则下列说法中不正确的是（）。  
A. G 肯定不是完全图 B. G 中一定有回路  
C. G 一定不是连通图 D. G 有 2 个连通分量

2. 为什么 B 树（B-Trees）特别适合用于管理存储在磁盘等二级存储设备上的数据？
A. B 树的结构与红黑树完全相同，但更易于实现。
B. B 树大大减少了树的高度，从而减少了磁盘 I/O 操作的次数。
C. B 树不支持删除操作，这使其在静态数据库中非常稳定。
D. B 树的节点只能存储两个键，这简化了磁盘块的读取。

3. 关键路径是 AOE 网中（）。  
A. 从始点到终点的最短路径  
B. 从始点到终点的最长路径  
C. 从始点到终点的边数最多的路径  
D. 从始点到终点的边数最少的路径

4．静态链表中 next 域表示的是（）。A. 下一个元素的地址 B. 下一个元素的值 C. 当前元素的值 D. 下一个元素在数组中的位置

5．下列关于图的说法错误的是（）。  
I若一个有向图无环，则它一定有唯一的拓扑序列。  
Ⅱ不是所有的有向图都存在拓扑序列。  
Ⅲ拓扑排序的有向图中，至少存在一条环路。  
A.仅I Ⅱ B.仅I ⅢC.仅Ⅱ D.仅Ⅱ Ⅲ

6．给定一个有向无环图（DAG），要计算其中每个顶点的最迟发生时间（Ve），通常采用什么方法？
A. 根据拓扑序列依次计算。

B. 使用 Dijkstra 算法计算从源点到各顶点的最短路径。
C. 对所有顶点执行深度优先搜索（DFS）。
D. 根据逆拓扑序列依次计算。

7．若有序表的关键字序列为（b, c, d, e, f, g, q, r, s, t），则在二分查找关键字 b 的过程中，先后进行比较的关键字依次为（）。A. f, c, b B. f, d, b C. g, c, b D. g, d, b

8. 折半查找过程所对应的判定树是一棵（）。A. 最小生成树 B. 平衡二叉树 C. 完全二叉树 D. 哈夫曼树

9. 在构造散列表方面，下面的说法正确的是（）。  
A. 链地址法在处理冲突时会产生聚集。  
B. 线性探测再散列在处理冲突时会产生聚集。  
C. 好的哈希函数可以完全避免冲突。  
D. 在哈希表中进行查找是不需要关键字的比较的。

10．对于结点个数为 n 的红黑树在最坏的情况下，红黑树的删除结点操作的时间复杂度是（）。A.O(logn) B. O(n) C. O(n $^{1/2}$ ) D. O(n $^{2}$ )

11. 给定平衡 叉树如下图所示，插 关键字 23 后根节点中的关键字是（）。

![](images/p08_edf7267ec725517e8bb0ca9e0ec38aa37c538683408177e9038557d438307987.jpg)

A. 16 B. 20 C. 23 D. 25

12．下面给出的四种排序法中，（）排序法是不稳定性排序法。
A. 插入    B. 冒泡    C. 二路归并    D. 堆

13．下列内部排序算法中，平均时间复杂度不是 O(nlogn)的是( )。
A. 折半插入排序    B. 快速排序    C. 堆排序    D. 归并排序

14．对一组数据(84, 47, 25, 15, 21)排序，数据的排列次序在排序的过程中的变化为
(1) 84 47 25 15 21
(2) 15 47 25 84 21

![](images/p08_28bf22a373d5a4b1a10c3c5fb01b9d66e7e2259609d359afc166d5e625d9ad4a.jpg)

(3) 15 21 25 84 47 (4) 15 21 25 47 84

则采用的排序是( )。
A. 选择排序    B. 冒泡排序    C. 快速排序    D. 插入排序

15．在下列排序方法中，（）方法可能出现这种情况：在最后一趟开始之前，所有的元素都不在其最终应在的正确位置上。
A. 快速排序    B. 冒泡排序    C. 堆排序    D. 插入排序

16．对序列（2，12，16，70，5，10）按值从小到达进行排序，前三趟排序的结果分别为：（2，12，16，5，10，70）、（2，12，5，10，16，70）、（2，5，10，12，16，

70）。由此可以断定，该排序过程采用的排序方法是（）。  
A.插入排序法 B.选择排序法 C.冒泡排序法 D.快速排序法

17. Dijkstra 算法用于求解单源最短路径时，要求图中的边权满足（）。  
A. 必须全部为正数  
B. 必须全部为负数  
C. 不能有负权边  
D. 可以有负权边但不能有负权回路

18．哈夫曼编码（Huffman Coding）是一种用于无损数据压缩的算法。它的策略基于什么原则？
A. 将短的码字分配给文件中先出现的字符。
B. 将所有字符分配给相同长度的码字。
C. 将出现次数多的字符分配给短的码字。
D. 将出现次数多的字符分配给长的码字。

19. 某森林 F 对应的 叉树为 T，若 T 的先序遍历序列是 a, b, d, c, e, g, f，中序遍历序列是 b, d, a, e, g, c, f，则 F 中树的棵数是（）。  
A. 1 B. 2 C. 3 D. 4

20．已知一个小根堆的序列为(5,8,12,19,28,20,15,22)，现向堆中插入新元素3，在执行向上调整后，得到的新的小根堆序列是（）。  
A.(3,5,12,8,28,20,15,22,19)  
B.(3,8,12,5,28,20,15,22,19)  
C.(3,5,12,19,28,20,15,22,8)  
D.(5,8,12,3,28,20,15,22,19)

![](images/p08_da6d91d1adcd132c93b5d1a9e9a4c7ca095abd9815448513c2ca150152e18589.jpg)

## 答案解析

1. 如果无向图 G 必须进行两次广度优先搜索才能访问其所有顶点，则下列说法中不正确的是（）。  
A. G 肯定不是完全图  
B. G 中一定有回路  
C. G 一定不是连通图  
D. G 有 2 个连通分量  
1. B

【解析】无向图 G 必须进行两次广度优先搜索才能 访问其所有顶点，图 G 中不一定有回路。例如只有两个孤立点的图就没有回路，所以 B 错误。
(A) B

2. 为什么 B 树（B-Trees）特别适合用于管理存储在磁盘等二级存储设备上的数据？
A. B 树的结构与红黑树完全相同，但更易于实现。
B. B 树大大减少了树的高度，从而减少了磁盘 I/O 操作的次数。
C. B 树不支持删除操作，这使其在静态数据库中非常稳定。
D. B 树的节点只能存储两个键，这简化了磁盘块的读取。

2. B

【解析】B 树可以看作有多个分支的查找树，因此树高较低，用作磁盘查找时 I/O 次数少。
3. 关键路径是 AOE 网中（）。A. 从始点到终点的最短路径 B. 从始点到终点的最长路径 C. 从始点到终点的边数最多的路径 D. 从始点到终点的边数最少的路径
3. B

【解析】关键路径是 AOE 网中从起点到终点距离最远的路径，即最长路径，与边数无关，B 选项正确。

![](images/p08_9dc1350e6b37bce5d969115ad8e25d002e6158aeb60d8b9aadfcaaded3d5f0f6.jpg)

4. 静态链表中 next 域表示的是（）。  
A. 下一个元素的地址 B. 下一个元素的值  
C. 当前元素的值 D. 下一个元素在数组中的位置  
4. D

【解析】本题考察静态链表

静态链表一般保存在数组中，它和链表最大的区别是静态链表占用一段固定的区间，所以 next 域只需要表示下一个元素在数组中的下标即可而不是表示下一个元素的地址，选 D。

5．下列关于图的说法错误的是（）。  
I若一个有向图无环，则它一定有唯一的拓扑序列。  
Ⅱ不是所有的有向图都存在拓扑序列。  
Ⅲ拓扑排序的有向图中，至少存在一条环路。  
A.仅I Ⅱ B.仅I ⅢC.仅Ⅱ D.仅Ⅱ Ⅲ5.B

【解析】有向图无环是拓扑序列存在的充要条件，与拓扑序列的唯一性无关，I说法错误；无环的有向图才存在拓扑序列，Ⅱ说法正确；拓扑排序的有向图中无环路存在，否则不能进行拓扑排序，Ⅲ说法错误。Ⅰ Ⅲ错误，选 B。

6. 给定一个有向无环图（DAG），要计算其中每个顶点的最迟发生时间（Ve），通常采用什么方法？
A. 根据拓扑序列依次计算。
B. 使用 Dijkstra 算法计算从源点到各顶点的最短路径。
C. 对所有顶点执行深度优先搜索（DFS）。
D. 根据逆拓扑序列依次计算。
6. D

【解析】关键路径的过程：

(1) 先进行拓扑排序，得到拓扑序列；

(2) 根据拓扑序列，正向计算每个顶点的最早发生时间 ve；

(3) 根据拓扑序列反过来逆向计算每个顶点的最迟发生时间 $vl$ ;

（4）依次判断每条边 u-v：若某活动的最早时间 ve(u) 等于最迟时间 vl(v)-w(u,v)，则为关键活动。

ve 应该根据逆拓扑序列计算。

7．若有序表的关键字序列为（b, c, d, e, f, g, q, r, s, t），则在二分查找关键字 b 的过程中，先后进行比较的关键字依次为（）。A. f, c, b B. f, d, b C. g, c, b D. g, d, b 7．A

【解析】选项A，第1次查找比较的元素为f是向下取整；第2次查找比较的元素为c，是向下取整；第3次查找比较的元素为b，是向下取整，查找成功，符合二分查找。选项B，第1次查找比较的元素为f是向下取整；第2次查找比较的元素为d，是向上取整，不符合二分查找。选项C，第1次查找比较的元素为g，是向上取整；第2次查找比较的元素为c，不符合二分查找。选项D，第1次查找比较的元素为g，是向上取整；第2次查找比较的元素为d，是正中间元素；第3次查找比较的元素是b，是向下取整，不符合二分查找。

8. 折半查找过程所对应的判定树是一棵（）。  
A. 最小生成树 B. 平衡二叉树 C. 完全二叉树 D. 哈夫曼树  
8. B

【解析】判定树和最小生成树以及哈夫曼树是不同的概念，查找长度最小，叶子结点只在最下面两层上，但不一定是完全二叉树，仅从结点的平衡因子角度看是平衡二叉树。选 B。

9. 在构造散列表方面，下面的说法正确的是（）。  
A. 链地址法在处理冲突时会产生聚集。  
B. 线性探测再散列在处理冲突时会产生聚集。  
C. 好的哈希函数可以完全避免冲突。  
D. 在哈希表中进行查找是不需要关键字的比较的。

【解析】链地址法（拉链法）把哈希函数值相等的关键字存储在链表中，表项仅向同义词开放，不会产生聚集现象，A选项错误；线性探测再散列法处理冲突时会产生聚集现象，B选项正确；好的哈希函数只能尽可能减少冲突，并不能完全避免，C选项错误；哈希表虽然基于随机存取，但是由于表项可能对同义词或非同义词开放，导致在查找过程中不可避免的要进行关键字的比较，D选项错误。选B。

10. 对于结点个数为 $n$ 的红黑树在最坏的情况下, 红黑树的删除结点操作的时间复杂度是 ( )。 A. O(logn) B. O(n) C. O( $n^{1/2}$ ) D. O( $n^2$ )

【解析】n 个结点的红黑树高度 h\~logn，删除结点时首先定位到结点，查找操作的时间复杂度为 O(logn)，为维护红黑树的特性，删除过程中可能会包含调整操作，时间复杂度也为 O(logn)，故红黑树的删除结点操作的时间复杂度为 O(logn)。

11．给定平衡 叉树如下图所示，插 关键字 23 后根节点中的关键字是（）。

![](images/p08_4da3d7b2daee5ec06cc2037fe6fe11bf6c2bef019b2fc150a9e11a4d7941aa40.jpg)

![](images/p08_b9f20d1bb1aebf1d3f4282a727bf8d584583cc51cab133089282749e763c71d4.jpg)

A. 16 B. 20 C. 23 D. 25

11 . D

【解析】将关键字 23 插 作为关键字 25 所在结点的左孩 后，该 叉树失衡，经过平衡调整后，该平衡二叉树变为如下图所示结构，根节点中的关键字为 25。

![](images/p08_77bec4540ca97d55585819a1607706c52b40659046f4727e1ca1d77a73d66c81.jpg)

12. 下面给出的四种排序法中，（）排序法是不稳定性排序法。
A. 插入    B. 冒泡    C. 二路归并    D. 堆

【解析】本题考查关于稳定排序的概念，不稳定的排序有希尔排序、快速排序、简单选择排序、堆排序。

13．下列内部排序算法中，平均时间复杂度不是 O(nlogn)的是( )。
A. 折半插入排序    B. 快速排序    C. 堆排序    D. 归并排序

13. A

【解析】折半插入排序是简单插入排序在有序顺序表上的改进，折半插入减少了寻找插入位置的比较次数，并没有减少移动元素的次数，平均时间复杂度仍为 $O(n^{2})$ ；快速排序、堆排序、归并排序平均情况下时间复杂度均为 $O(n\log n)$ ，选择 A 选项。

14．对一组数据(84, 47, 25, 15, 21)排序，数据的排列次序在排序的过程中的变化为
(1) 84 47 25 15 21 (2) 15 47 25 84 21
(3) 15 21 25 84 47 (4) 15 21 25 47 84

则采用的排序是( )。
A. 选择排序    B. 冒泡排序    C. 快速排序    D. 插入排序

【解析】每次选择无序序列的最小元素加入有序序列中，采用的排序方法为选择排序；冒泡排序第一趟的排序结果应为 15 84 47 25 21，B 选项错误；快排选择最左端元素为枢轴，每一趟确定枢轴元素的最终位置，且枢轴左边元素小于枢轴，右边元素大于枢轴，C 选项错误；插入排序第一趟把 47 插入到 84 前，结果应为 47 84 25 15 21，D 选项错误。选 A。

15．在下列排序方法中，（）方法可能出现这种情况：在最后一趟开始之前，所有的元素都不在其最终应在的正确位置上。
A. 快速排序    B. 冒泡排序    C. 堆排序    D. 插入排序

【解析】快速排序每趟会把枢轴元素放到正确的位置上；冒泡排序每趟会把当前最大或最小的元素“浮上水面”，因此得名冒泡；堆排序每趟会选出当前最大或最小的元素，排除 ABC；插入排序每趟将待插入元素插入到有序子序列中，但这个有序子序列不是全局有序的，可能会出现这种情况：最后一个待插入元素是全局最小的，最后一趟开始之前，所有的元素都不在正确位置上，答案选 D。

16．对序列（2，12，16，70，5，10）按值从小到达进行排序，前三趟排序的结果分别为：（2，12，16，5，10，70）、（2，12，5，10，16，70）、（2，5，10，12，16，70）。由此可以断定，该排序过程采用的排序方法是（）。A. 插入排序法 B. 选择排序法 C. 冒泡排序法 D. 快速排序法

16. C

【解析】对于此类题，先看备选项排序算法，再看排序过程中排序过程是否符合这一算法的特征，挨个排除。插入排序的特点是：第i趟排序后，前i+1个元素的相对顺序是正确的。选择排序的特点是：第i趟排序后，最小的i个元素或最大的i个元素，已经处于最终位置。冒泡排序的特点是：第i趟排序后，最小的i个元素或最大的i个元素，已经处于最终位置。快速排序的特点是：第i趟排序后，至少有i个元素已经处于最终位置。结合各种排序算法的特征，可以排除一些选项，剩余的选项再带入排序算法的具体步骤进行验证。

17. Dijkstra 算法用于求解单源最短路径时，要求图中的边权满足（）。  
A. 必须全部为正数  
B. 必须全部为负数  
C. 不能有负权边  
D. 可以有负权边但不能有负权回路

17. C

【解析】Dijkstra 算法在存在负权边的情况下无法保证得到正确结果。

18．哈夫曼编码（Huffman Coding）是一种用于无损数据压缩的算法。它的策略基于什么原则？
A. 将短的码字分配给文件中先出现的字符。
B. 将所有字符分配给相同长度的码字。
C. 将出现次数多的字符分配给短的码字。
D. 将出现次数多的字符分配给长的码字。

18. C

【解析】哈夫曼编码基于哈夫曼树，通过反复合并频率最低的两个节点来构建编码树，因此出

现次数越多的字符结点在树中离根结点越近，其编码越短。

19. 某森林 F 对应的 叉树为 T，若 T 的先序遍历序列是 a, b, d, c, e, g, f，中序遍历序列是 b, d, a, e, g, c, f，则 F 中树的棵数是（）。  
A. 1 B. 2 C. 3 D. 4

【解析】由于二叉树的前序遍历和中序遍历序列能确定唯一的一棵二叉树，因此本题可以确定二叉树 T 的结构。逐层断掉 T 中最右侧的右子树，即得到三棵树，因此森林 F 中树的棵数是 3。

![](images/p08_341db520804953e5d92f9a05c612c0f7f8a0a4f539c10aaeb0bd673b771ad264.jpg)

20．已知一个小根堆的序列为(5,8,12,19,28,20,15,22)，现向堆中插入新元素3，在执行向上调整后，得到的新的小根堆序列是（）。  
A.(3,5,12,8,28,20,15,22,19)  
B.(3,8,12,5,28,20,15,22,19)  
C.(3,5,12,19,28,20,15,22,8)  
D.(5,8,12,3,28,20,15,22,19)  
20.A

【解析】新元素 3 插入末尾后，与父节点 19 交换，再与新的父节点 5 交换，最终 3 到达堆顶。