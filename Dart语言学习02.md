这里学习Dart语言的一些面向对象特性

### 类
#### 类的定义及构造函数
eg1:
```
//创建一个最简单的类：
class Dog {  
}
void main() {
  Dog d = new Dog();
}
```
eg2:
```
//给类添加实例变量和构造函数,注意这个this的使用以及关键字new，和C++语言一致：
class Dog {
  String name;
  int age;
  Dog(String name, int age){
    this.name = name;
    this.age =age;
  }
}
void main() {
  Dog d = new Dog('duoge',2);
  print(d.name);
}
```
eg3:
```
//更直接简单的构造函数
lass Dog {
  String name;
  int age;
  Dog(this.name,this.age);
}
void main() {
  Dog d = new Dog('duoge',2);
  print(d.name);
}
```
eg4:
```
//Dart的命名构造函数，为了处理有多个构造函数的状况
class Dog {
  String name;
  int age;
  Dog.newInit(){
    name = 'cafe';
    age  = 10;
  }
}
void main() {
  Dog d = new Dog.newInit();
  print(d.name);
}
```
#### 类的继承：extends
* 注意子类中super和this的使用
* 使用@override关键字进行继承。
```
class Dog {
  String name;
  int age;
  Dog(this.name,this.age);
  Dog.newInit(){
    name = 'cafe';
    age  = 10;
  }
  brak(){
    print('wow');
  }
}

class Pug extends Dog {
//根据参数，使用super来调用父类不用的构造函数
  Pug(String name, int age): super(name, age);
  Pug.init(): super.newInit();
   
//使用this来调用当前类的不同构造函数
  Pug.new0(String name, int age): this(name,age);
  Pug.new1(String name, int age): this.new0(name,age);

  @override
  brak(){
    print('${this.name} wow1');
  }
}

void main() {
  Pug p = new Pug('Duffy',3);
  print(p.name);
  Pug p1 = new Pug.init();
  print(p1.name);
  Pug p2 = new Pug.new1('犬夜叉',2);
  print(p2.name); 
  p2.brak();
}
```
#### Getter 和 Setter
//自定义属性，但是不能是已存在的属性，比如不能给name添加set\get方法。
```
  String get newName {
    return 'get name';
  }
  
  set newName(String n){
    name = n;
  }

  Pug p = new Pug.new1('犬夜叉',2);
  p.newName = 'xxx';
  print(p.newName);

```
#### 访问控制
Dart默认的所有属性和方法都是public的，但是也可以在属性和方法名前添加'_'使其私有化。比如给name加上'_',那如果外部要访问的话，就可以重写一个set、get方法来实现私有化。

#### 抽象类和方法
使用关键字 abstract 声明抽象类；抽象类方法只声明不实现。
```
abstract class Animal {
  void bark();
  void _hidden();
}
```
#### 静态方法
在属性或者方法前添加static关键字实现静态化；

### 泛型
```
class DataHolder<T> {
  T data;
  DataHolder(this.data);
}

void main() {
  Pug p = new Pug.new1('犬夜叉',2); 
  DataHolder<Pug> p2 = new DataHolder(p);
  print(p2.data.name); 
}
```

### 库
* Dart的库使用import导入；
* 内置库的URI前缀是dart:，由包管理工具提供的库的URI前缀是package:；
* 如果导入的多个库之间出现标识符冲突，可使用as来给某个库命名；
* 如果只想使用某个库里的部分内容，可以使用show或hide来展示或隐藏；
* 如果要延时加载，可以使用deferred as来延迟加载库；
```
import 'dart:math'; //导入某一个库
import 'dart:math' as m; //给math库取一个别名，主要是可能存在mathku里的命名和本地代码命名有冲突的情况
import 'dart:math' show sqrt;//只使用math库里的sqrt分支，这样就只会导入这个分支；
import 'dart:math' deferred as m;//延迟加载。
```

### 异步
Future 表示未来要执行的某一步操作。
#### Future的基础使用:
```
//注意 Future是一个异步对象，切忌与swift的block关联
import 'dart:async';

//未来会得到一个字符串类型的值。Future是支持泛型的，所以可以使用这个格式。
Future<String> getVersion() async => '1.0.0';

//定义一个异步函数
Future<String> getJocker(){
  return new Future<String>((){
    return "This is a jocker";
  });
}

main() async{
  
  //最简单的Future
  Future((){});
  Future((){print('hi');});
  Future(()=>print('hi1'));//简化版
  
  //Future.value 指定value值
  var future = Future.value(1);
  print(future);
  
  //带返回值的Future
  var p = await Future((){
    return 'xxxx1';
  });
  print(p);
  
  
  //使用then
  Future((){
    return 'xxxx';
  }).then((a){
    print(a);
  });
  
  Future(()=>1)
    .then((v)=>v*2)
    .then((v)=>print(v));
  
  //延时
  Future.delayed(new Duration(seconds: 2),(){
    return "hello world";
  }).then((data){
    print(data);
  });
  
  //使用函数
  getJocker().then((value){
    print(value);
  });
}
```
#### Future的高级用法
* **Future.foreach(Iterable elements, FutureOr action(T element))**
根据某个集合，创建一系列的Future，并按顺序执行这些future。
```
//生成逐个Future并执行
  Future.forEach({1,2,3},(num){
    return Future.delayed(Duration(seconds:2),()=>print(num));
  });
```
* **Future.wait ( Iterable<Future> futures,{bool eagerError: false, void cleanUp(T successValue)})**
等待多个Future执行完成，并收集它们的结果。如果都执行完成，则会返回所有future的结果集合，如果其中有一个执行失败，则只会返回那个error。
```
//使用wait获取多个执行结果
  var future1 = Future.delayed(Duration(seconds:1),()=>1);
  var future2 = Future.delayed(Duration(seconds:2),()=>2);
  var future3 = Future.delayed(Duration(seconds:3),()=>3);
  Future.wait({future1,future2,future3}).then(print).catchError(print);
//答案：[1,2,3]

  var future1 = Future.delayed(Duration(seconds:1),()=>1);
  var future2 = Future.delayed(Duration(seconds:2),()=>throw 'throw error2');
  var future3 = Future.delayed(Duration(seconds:3),()=>3);
  Future.wait({future1,future2,future3}).then(print).catchError(print);
//答案：throw error2
```
* **Future.any(futures)**
返回第一个执行完成的future的结果
```
//使用any返回第一个执行完毕的结果
  Future
      .any([1, 2, 5].map(
          (delay) => new Future.delayed(new Duration(seconds: delay), () => delay)))
      .then(print)
      .catchError(print);
//答案：1
```
* **Future.doWhile()**
循环执行，直到返回false或者Future
```
void futureDoWhile(){
  var random = new Random();
  var totalDelay = 0;
  Future
      .doWhile(() {
    if (totalDelay > 10) {
      print('total delay: $totalDelay seconds');
      return false;
    }
    var delay = random.nextInt(5) + 1;
    totalDelay += delay;
    return new Future.delayed(new Duration(seconds: delay), () {
      print('waited $delay seconds');
      return true;
    });
  })
      .then(print)
      .catchError(print);
}
```
#### 总结：
使用三种方法来监听Future的结果：Future.then()、Future.cathcError()、Future.whenComplete()
* Futuren.then() then()的返回值也是Future，所以可以将前一个Future的输出结果作为后一个Future的输入。实现链式调用。
* Future.cathcError() 用于捕获异常
* Future.whenComplete() 总是在Future完成之后调用，无论future的结果是正确的还是错误的。
* Future自动就是异步执行的，可以查看[Dart的消息循环机制](https://github.com/FCF5646448/FlutterLearning/wiki/Dart%E8%AF%AD%E8%A8%80%E8%BF%9B%E9%98%B6%E2%80%94%E2%80%94%E6%B6%88%E6%81%AF%E5%BE%AA%E7%8E%AF%E6%9C%BA%E5%88%B6)里Future的使用方法。但是一味地使用链式编程让代码难以理解，所以可以使用**async**和**wait**.注意：await只能在async函数出现，async函数返回一个Future对象，如果没有返回Future对象，则将自动包装成Future对象。


### 生成器
生成器是一种惰性地产生序列值。
生成器分为同步生成器Iterable和异步生成器Stream；
使用sync*/yield来定义同步生成器，使用async*/yield来定义异步生成器，使用yield*来优化从嵌套的生成器里读取序列值。
```
//同步生成器
Iterable<int> naturalsTo(int n) sync* {
  int k = 0;
  while(k<n) yield k++; 
}

//异步生成器
Stream<int> asyncNaturalsTo(int n) async* {
  int k = 0;
  while(k<n) yield k++; 
}

//递归
Iterable<int> naturalsTo2(int n) sync* {
  if(n > 0){
    yield n; //先返回n
    yield*  naturalsTo2(n-1); //递归执行n-1
  }
}

main(){
  for(var n in naturalsTo(3)){
    print(n);
  }
  
  await for(var n in asyncNaturalsTo(3)){
    print(n);
  }
  
  for(var n in naturalsTo2(3)){
    print(n);
  }
}

```

### 可调用类
如想让类像函数一样执行，这可以用call定义一个可以调用类：
```
class WannaFunc{
  call(int a,int b)=>a+b;
}
mian(){
  var wf = WannaFunc();
  print(wf(1,2));
}
```

### 函数类型 Function
略
### 元数据
略
### 注释
略
