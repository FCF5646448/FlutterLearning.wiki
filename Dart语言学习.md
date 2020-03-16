学习Dart可以直接去官网查看相关语法，Dart提供了相关的在线编译工具https://dartpad.cn/来在线编辑。

### 概念
* 一切变量都是对象，包括数字、函数、null;
* 对象是类的实例，所有类都继承自Object;
* 强类型语言，但支持类型推断;
* dynamic关键字是类似OC的id、swift的any的存在;
* 支持泛型，List<int>, List<dynamic>;
* 支持全局函数、类方法、实例方法和嵌套函数(与swift基本一致);
* 支持全局变量、类变量、实例变量、局部变量;

### 内置类型
* 数字:

  num是int和double的基类；int为64位整型，double为64位浮点型；

* 字符串:

  字符串是utf-16字符组成；
  字符可以使用单引号或者双引号表示；
  使用${}来插入字符串，如果不与后续字符混淆的话，可以省去{};
  可以使用+来拼接字符串;
  使用三重引号来定义多行字符串;
  
* bool布尔:

  只有true和false两个值;
  
* List数组:

  类似swift的Array;

* Map哈希表:

  类似swift的[:];

* Rune字符:

  类似swift的character;


### 变量
Dart是强类型语言。
1、**所有未初始化的变量默认值都是null，包括数字**;
2、和swift一样，使用var来定义一个变量，然后使用final定义一个常量，使用const定义一个常值（const和final的区别就是：const的值必须在编译的事情就确定，但是final的值可以在运行时确定，比如final可以接收一个表达式的值，类似swift的let）;

```
void main() {
  var name = '肖流平';
  
  print("hello $name");
  print('hello ${name}xxx');
  
  //定义一个浮点型
  double a = 1;
  print(a);
  //字符串转整型
  var a1 = int.parse('1');
  print(a1);
  //字符串转浮点型
  var a2 = double.parse('1.1');
  print(a2);
  //整型转字符串
  var s = 1.toString();
  print(s);
  //浮点型转字符串，且保留两个小数
  var s1 =  3.1415926.toStringAsFixed(2);
  print(s1);
  
  print('xxx$s');
  print('xxx${s}xx');
  print('xxx$s+$s1');
  print('xxx${s+s1}');
  
  
  //逻辑运算
  print(3 << 1);
  print(3 >> 1);
  print(3 | 4);
  
  //除0不抛异常
  var c = 0/0;
  print(c.isNaN);
  
  //数组
  var list = [1,2,3];
  print(list[0]);
  list[1] = 3;
  print(list);
  
  //定义一个不可更改的数组
  var constlist = const [1,2,3];
  print(constlist);
  
  //map
  var dic = {'0':0,'1':1,'2':2,'3':3};
  print(dic);
  print(dic.keys);
  
  var dic1 = {0:'0',1:'1',2:'2'};
  print(dic1);
  print(dic1.values);
  
  var dic2 = Map();
  dic2[0] = 0;
  dic2[1] = 1;
  dic2[2] = 2;
  print(dic2);
  print(dic2.length);
  
  //Runes
  Runes r = Runes('\u2665 \u{1f605} \u{1f47b}');
  print(r);
  //将字符转成普通字符串
  print(String.fromCharCodes(r));

}
```
### 函数


