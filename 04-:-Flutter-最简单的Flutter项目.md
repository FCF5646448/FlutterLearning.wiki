
### 最简单的Flutter项目
```
import 'package:flutter/material.dart';
void main() => runApp(MyApp());
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return const Text('hello flutter1', textDirection:TextDirection.ltr); //注意这个direction不能去掉
  }
}
```
讲解：这是一个只显示一个Text的Flutter项目。material是一个组件框架，类似于iOS原生的UIKit框架。mian函数返回了一个MyApp的实例，MyApp继承(extends)了StatelessWidget，然后类里重写了父类Widget的构造方法。这就充分说明整个项目都是一个Widget。

