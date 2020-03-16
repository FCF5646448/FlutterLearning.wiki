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
  var name = 'xxx';
  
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
  
  //定义一个动态类型的数组，不像其他语言，必须统一类型
  List<dynamic> l4 = [1,'a',3,'b'];
  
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
每个程序都有一个main函数，它是整个程序的入口。
函数也是一种对象，类型为Function，所以它可以作为参数传递，也可以赋值给变量；
闭包是一个能访问其外层作用域变量的函数。

函数参数和返回值类型可省略，如果函数体只有一句表达式，可使用=>来定义；
如果函数没有指定返回值，则默认返回null，如果确实不想返回任何值，则可定义为void。
参数：可选参数使用{}来指定，并且可使用注解@required标注为必须；可选位置参数使用[]来指定；可选参数默认使用=来指定，如未指定，则默认值为null；
```
void main() {
  //函数
  print(isNoble(1));
  print(isNoble1(2));
  print(isNoble2(3));
  f1(p1:1,p2:2);
  f2('1','2');
  f2('1','2','3');
  f3(s2:'2');
  
  //
  var l1 = [1,2,3];
  l1.forEach(printe);
  
  //匿名函数
  l1.forEach((e){
    print(e);
  });
  
  //函数赋值给变量
  var fc = (msg) => print(msg);
  fc('123');
  
  //闭包
  Function add(num n) {
    return (num i) => n + i;
  }
  
  //先定义函数
  var f4 = add(2);
  var f5 = add(3);
  print(f4(3));
  print(f5(4));
  
}

//函数
bool isNoble(int n){
  return n == 1;
}

//省去返回值类型
isNoble1(n) {
  return n == 2;
}

//单行表达式
isNoble2(n) => n == 3;

//可选参数函数,函数调用时得指定参数名
void f1({int p1, int p2, int p3}) {
  print(p1);
  print(p2);
  print(p3);
}

//不确定参数，
void f2(String s1,String s2,[String s3]) {
  if (s3 == null) {
    print(s1 + s2);
  }else{
    print(s1 + s2 + s3);
  }
}

//参数有默认值,注意，要使用{}括起来
void f3({String s1 = '1',String s2}) {
  print(s1 + s2);
}


//函数作为参数传递
void printe(int e) {
  print(e);
}
```

### 操作符
* ?? 如果某一个变量为null，才会执行之后的赋值，类似swift的可选型判断：var b; b ?? 2;
* is 用于判断类型，as 用于转换类型
* .. 双点号操作符，用于对象的连续调用。
```
//定义一个动态类型的数组
  List<dynamic> l4 = [1,'a',3,'b'];
  if(l4[1] is String) {
    print(l4[1].toUpperCase());
  }
  print((l4[1] as String)); //注意得是字符串才能这样转，如果是l4[0]则还是无法转成字符串

//双点号操作符 .. :sb和sb1的结果是一致的。
  var sb = StringBuffer();
  sb.write('a');
  sb.write('b');
  print(sb);
  
  var sb1 = StringBuffer();
  sb1..write('a')..write('b');
  print(sb1);
 
// 双点号通常用于数据解析里面：
final addressBook = (AddressBookBuilder()
                       ..name = 'xxx'
                       ..email = 'xxx@qq.com'
                       ..phone = (PhoneBuilder()
                                  ..num = '444-222-444'
                                  ..label='home')
                       .builder()).builder();


```

### 控制流程
略，基本和swift一样。没什么区别

### 异常
略，基本和swift一样。没什么区别





