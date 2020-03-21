### Dart的线程：
Dart是基于单线程模型的语言，也就是说它同时只在一个线程上运行，只能执行一个任务。它本身也有一些自己的类似线性的机制，叫**isolate**。其中flutter的入口main函数就是一个isolate。开发者可以通过‘dart:isolate’来创建自己的isolate，对多核CPU来说，多个isolate可以显著提高运行效率。但是**isolate**之间是无法共享内存的，只允许isolate api进行通信。除了有明确指出运行在额外的isolate中的代码外（比如Dart命令行应用），所有的应用代码都应该是运行在main isolate中的。

为了处理不同的任务，dart提供了一个**消息循环**和**消息队列**。
* 消息循环（event loop）：就是不断地对队列中的消息进行处理，直到为空为止。
* 消息队列： 消息队列分为两种：**event queue**和**microtask queue**。**event queue**用于装载所有外来事件：mouse events，drawing events，timers，isolate之间的message等。**microtask queue**则是一种优先级比event高的队列，用于装载需要马上处理的消息。一般来讲：event队列包含Dart和来自系统其它位置的事件；microtask队列包含来自当前isolate的内部代码。

所有消息循环的机制是：先执行microtask消息，直到所有microtask消息执行完毕后，才开始执行event消息。所以插入的microtask的优先级永远是最高的。
![](https://user-gold-cdn.xitu.io/2018/4/15/162c9218b810b52e?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)


### Event队列

### Microtask队列
使用new Future或者new Future.delayed()来向event队列中添加事件。
```
new Future((){
});
```
使用then链式输出
```
new Future(()=>2).then((v)=>v*2).then((v)=>print(v));
```
使用delayed延时
```
new Future.delayed(const Duration(seconds:1),(){
});
```
注意几点：
* 被添加到then()的方法会在future中立即执行，它不是一个任务，只是一个回调而已；
* Future和Future.delayed()方法不会立即执行，只是会添加到队列中而已；
* Future.value()构造方法会在一个microtask中完成；
* Future.sync()构造方法会立马执行，并在microtask中完成

### Microtask队列：scheduleMicrotask()方法
```
scheduleMicrotask((){
});
```

### 使用
eg1:
```
import 'dart:async';
main() {
  print('main #1 of 2');
  scheduleMicrotask(() => print('microtask #1 of 2'));

  new Future.delayed(new Duration(seconds:1),
                     () => print('future #1 (delayed)'));
  new Future(() => print('future #2 of 3'));
  new Future(() => print('future #3 of 3'));

  scheduleMicrotask(() => print('microtask #2 of 2'));

  print('main #2 of 2');
}

//答案：
main #1 of 2
main #2 of 2
microtask #1 of 2
microtask #2 of 2
future #2 of 3
future #3 of 3
future #1 (delayed)

```
eg2:
```
import 'dart:async';
main() {
  print('main #1 of 2');
  scheduleMicrotask(() => print('microtask #1 of 3'));

  new Future.delayed(new Duration(seconds:1),
      () => print('future #1 (delayed)'));

  new Future(() => print('future #2 of 4'))
      .then((_) => print('future #2a'))
      .then((_) {
        print('future #2b');
        scheduleMicrotask(() => print('microtask #0 (from future #2b)'));
      })
      .then((_) => print('future #2c'));

  scheduleMicrotask(() => print('microtask #2 of 3'));

  new Future(() => print('future #3 of 4'))
      .then((_)=>print('future 3a'))
      .then((_) => new Future(
                   () => print('future #3b (a new future)')))
      .then((_) => print('future #3c'));

  new Future(() => print('future #4 of 4'))
    .then((_){
      print('future #4a');
      scheduleMicrotask(() => print('microtask #0 (from future #4a)'));
    });
  scheduleMicrotask(() => print('microtask #3 of 3'));
  print('main #2 of 2');
}

//答案：
main #1 of 2
main #2 of 2
microtask #1 of 3
microtask #2 of 3
microtask #3 of 3
future #2 of 4
future #2a
future #2b
future #2c
microtask #0 (from future #2b)
future #3 of 4
future 3a
future #4 of 4
future #4a
microtask #0 (from future #4a)
future #3b (a new future)
future #3c
future #1 (delayed)
```
结果细细品味！！！
