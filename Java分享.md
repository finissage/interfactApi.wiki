# Java 分享第一期（基础）

## 国际惯例Hello World
```java
public class HelloWorld{
     public static String main(String[] arge){
          System.out.println("hello world!");
     }
}
```

## Java 语法

### 基本数据类型
* 基本数据类型  
     * 数值型  
          * 整数类型  
          * byte  
          * short  
          * int  
          * long  
     * 浮点类型  
          *  float  
          * double  
     * 字符型  
          * char  
     * 布尔型  
          * boolean  
* 引用数据类型  
     * 类     class  
     * 接口     interface  
     * 数组  

|数据类型|包装类型|大小|范围|默认值|  
|:---:|:---:|:---:|:---:|:---:|  
|byte(字节)|Byte|8|-128 ~ 127|0|  
|short(短整型)|Short|16|-32768 ~ 32768|0|  
|int(整型)|Integer|32|-2147483648 ~ 217483648|0|  
|long(长整型)|Long|64|-9233372036854477808 ~ 9233372036854477808|0|  
|float(浮点型)|Float|32|-3.40292347E+38 ~ 3.40292347E+38|0.0f|  
|double(双精度)|Double|64|-1.79769313486231570E+308 ~ 1.79769313486231850E+308|0.0d|  
|char(字符型)|Character|16|\u0000 ~ \uffff|\u0000|  
|boolean(布尔型)|Boolean|1|true/false|false|


## Java 修饰符

#### 访问权限修饰符
|修饰符|当前类|同包|子孙类|其他包|
|:---|---:|---:|---:|---:|
|public|✔|✔|✔|✔|
|protected|✔|✔|✔|✘|
|default|✔|✔|✘|✘|
|private|✔|✘|✘|✘|  

#### 非访问权限修饰符  

`statis`
* 静态变量：
     * static 关键字用来声明独立于对象的静态变量，无论一个类实例化多少对象，它的静态变量只有一份拷贝。 静态变量也被称为类变量。局部变量不能被声明为 static 变量  
* 静态方法：
     * static 关键字用来声明独立于对象的静态方法。静态方法不能使用类的非静态变量。静态方法从参数列表得到数据，然后计算这些数据。

`final`
* 变量：
     * 最终的，变量一旦赋值不能修改，必须显示赋值。
* 方法： 
     * 方法可以被子类继承，但是不能被子类修改。声明 final 方法的主要目的是防止该方法的内容被修改。  
* 类： 
     * final 类不能被继承。

`absract`
* 抽象方法：
     * 抽象类不能用来实例化对象，声明抽象类的唯一目的是为了扩充。不能同`final`同时出现。
* 抽象类：
     * 抽象方法是一种没有任何实现的方法，该方法的的具体实现由子类提供。
     * 不能同`final`和 `statis` 同时出现
     * 子类必须实现所有抽象方法，否则子类也必须是抽象类

`synchronized`  
synchronized 关键字声明的方法同一时间只能被一个线程访问。synchronized 修饰符可以应用于四个访问修饰符。

`volatile`  
volatile 修饰的成员变量在每次被线程访问时，都强制从共享内存中重新读取该成员变量的值。而且，当成员变量发生变化时，会强制线程将变化值回写到共享内存。这样在任何时刻，两个不同的线程总是看到某个成员变量的同一个值。

## 运算符  
### 算数运算符  
|操作符|描述|实例|
|:---:|:---:|:---:|
|+|加法:累计两边的值之和| 1 + 1 = 2|
|-|减法:左边减去右边得出差| 2 - 1 = 1|
|*|乘法:相乘操作符两侧的| 2 * 5 = 10|
|/|除法:左操作数除以右操作数| 20 / 2 = 10|
|%|取余:左操作数除以右操作数的余数| 10 % 3 = 1|
|++|自增| a++ 或 ++a|
|--|自减| a-- 或 --a|

```java
  public void fun() {
     int a = 10;
     int b = 20;
     int c = 25;
     int d = 25;
     System.out.println("a + b = " + (a + b) );
     System.out.println("a - b = " + (a - b) );
     System.out.println("a * b = " + (a * b) );
     System.out.println("b / a = " + (b / a) );
     System.out.println("b % a = " + (b % a) );
     System.out.println("c % a = " + (c % a) );
     System.out.println("a++   = " +  (a++) );
     System.out.println("a--   = " +  (a--) );
     // 查看  d++ 与 ++d 的不同
     System.out.println("d++   = " +  (d++) );
     System.out.println("++d   = " +  (++d) );
  }

// 自增自减需要单独说明一下
  public void fun1() {
     int a = 3;//定义一个变量；
     int b = ++a;//自增运算
     int c = 3;
     int d = --c;//自减运算
     System.out.println("进行自增运算后的值等于"+b);
     System.out.println("进行自减运算后的值等于"+d);
  }
```

### 关系运算符  
|运算符|描述|实例|
|:---:|:---:|:---:|
|==|检查如果两个操作数的值是否相等，如果相等则条件为真。|	（A == B）为假。|
|!=|检查如果两个操作数的值是否相等，如果值不相等则条件为真。|	(A != B) 为真。|
|>|检查左操作数的值是否大于右操作数的值，如果是那么条件为真。|	（A> B）为假。|
|<|检查左操作数的值是否小于右操作数的值，如果是那么条件为真。|	（A <B）为真。|
|>=|检查左操作数的值是否大于或等于右操作数的值，如果是那么条件为真。|	（A> = B）为假。|
|<=|检查左操作数的值是否小于或等于右操作数的值，如果是那么条件为真。|	（A <= B）为真。|

```java
public void fun2(){
     int a = 10;
     int b = 20;
     System.out.println("a == b = " + (a == b) );
     System.out.println("a != b = " + (a != b) );
     System.out.println("a > b = " + (a > b) );
     System.out.println("a < b = " + (a < b) );
     System.out.println("b >= a = " + (b >= a) );
     System.out.println("b <= a = " + (b <= a) );
}
```

### 位运算符

|操作符|描述|实例|
|:---:|:---:|:---:|
|＆|	如果相对应位都是1，则结果为1，否则为0|	（A＆B），得到12，即0000 1100|
|`|`|	如果相对应位都是0，则结果为0，否则为1|	（A | B）得到61，即 0011 1101|
|^|	如果相对应位值相同，则结果为0，否则为1|	（A ^ B）得到49，即 0011 0001|
|〜|	按位取反运算符翻转操作数的每一位，即0变成1，1变成0。|	（〜A）得到-61，即1100 0011|
|<<| 	按位左移运算符。左操作数按位左移右操作数指定的位数。|	A << 2得到240，即 1111 0000|
|>>| 	按位右移运算符。左操作数按位右移右操作数指定的位数。|	A >> 2得到15即 1111|
|>>>| 	按位右移补零操作符。左操作数的值按右操作数指定的位数右移，移动得到的空位以零填充。	A>>>2得到15即0000 1111|

```java
public void fun3() {
     int a = 60; /* 60 = 0011 1100 */ 
     int b = 13; /* 13 = 0000 1101 */
     int c = 0;
     c = a & b;       /* 12 = 0000 1100 */
     System.out.println("a & b = " + c );
 
     c = a | b;       /* 61 = 0011 1101 */
     System.out.println("a | b = " + c );
 
     c = a ^ b;       /* 49 = 0011 0001 */
     System.out.println("a ^ b = " + c );
 
     c = ~a;          /*-61 = 1100 0011 */
     System.out.println("~a = " + c );
 
     c = a << 2;     /* 240 = 1111 0000 */
     System.out.println("a << 2 = " + c );
 
     c = a >> 2;     /* 15 = 1111 */
     System.out.println("a >> 2  = " + c );
  
     c = a >>> 2;     /* 15 = 0000 1111 */
     System.out.println("a >>> 2 = " + c );
}
```

### 逻辑运算符
|操作符	|描述	|实例|
|:---:|:---:|:---:|
|&&|	称为逻辑与运算符。当且仅当两个操作数都为真，条件才为真。|	（A && B）为假。|
|`||`|	称为逻辑或操作符。如果任何两个操作数任何一个为真，条件为真。|	（A `||` B）为真。|
|！|	称为逻辑非运算符。用来反转操作数的逻辑状态。如果条件为true，则逻辑非运算符将得到false。|	！（A && B）为真。|

```java 
public void fun4() {
     boolean a = true;
     boolean b = false;
     System.out.println("a && b = " + (a&&b));
     System.out.println("a || b = " + (a||b) );
     System.out.println("!(a && b) = " + !(a && b));
}
```

### 赋值运算符

|操作符|	描述|	例子|
|:---:|:---:|:---:|
|=|简单的赋值运算符，将右操作数的值赋给左侧操作数|	C = A + B将把A + B得到的值赋给C|
|+ =|	加和赋值操作符，它把左操作数和右操作数相加赋值给左操作数|	C + = A等价于C = C |+ A|
|- =|	减和赋值操作符，它把左操作数和右操作数相减赋值给左操作数|	C - = A等价于C = C - A|
|* =|	乘和赋值操作符，它把左操作数和右操作数相乘赋值给左操作数|	C * = A等价于C = C * A|
|/ =|	除和赋值操作符，它把左操作数和右操作数相除赋值给左操作数|	C / = A等价于C = C / A|
|（％）=|	取模和赋值操作符，它把左操作数和右操作数取模后赋值给左操作数|	C％= A等价于C = C％A|
|<< =|	左移位赋值运算符|	C << = 2等价于C = C << 2|
|>> =|	右移位赋值运算符|	C >> = 2等价于C = C >> 2|
|＆=|	按位与赋值运算符|	C＆= 2等价于C = C＆2|
|^ =	|按位异或赋值操作符|	C ^ = 2等价于C = C ^ 2|
|`| =`|	按位或赋值操作符|	C `| =` 2等价于C = C `|` 2|

### 条件运算符（三元运算符）
variable x = (expression) ? value if true : value if false  
```java
public void fun6() {
     int a , b;
      a = 10;
      // 如果 a 等于 1 成立，则设置 b 为 20，否则为 30
      b = (a == 1) ? 20 : 30;
      System.out.println( "Value of b is : " +  b );
 
      // 如果 a 等于 10 成立，则设置 b 为 20，否则为 30
      b = (a == 10) ? 20 : 30;
      System.out.println( "Value of b is : " + b );
}
```

### instanceof 运算符
该运算符用于操作对象实例，检查该对象是否是一个特定类型（类类型或接口类型）。  
```java
public void fun7() {
     String name = "James";
     boolean result = name instanceof String; // 由于 name 是 String 类型，所以返回真
}
```

## 流程控制   
### 条件语句
```java
public void fun8() {
     // if 
     int x = 10;
     if( x < 20 ){
          System.out.print("这是 if 语句");
     }

     // if... else ...
     int i = 30;
     if( i < 20 ){
         System.out.print("这是 if 语句");
     }else{
         System.out.print("这是 else 语句");
     }

     // if...else if...else 
     int y = 30;
      if( y == 10 ){
         System.out.print("Value of Y is 10");
      }else if( y == 20 ){
         System.out.print("Value of Y is 20");
      }else if( y == 30 ){
         System.out.print("Value of Y is 30");
      }else{
         System.out.print("这是 else 语句");
      }
}

```