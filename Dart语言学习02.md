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

### 异步

### 生成器

### 可调用类

### 类型定义

### 元数据

### 注释
