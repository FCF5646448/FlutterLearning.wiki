### Dart的线程：
Dart是基于单线程模型的语言，也就是说它同时只在一个线程上运行，只能执行一个任务。它本身也有一些自己的类似线性的机制，叫**isolate**。其中flutter的入口main函数就是一个isolate。开发者可以通过‘dart:isolate’来创建自己的isolate，对多核CPU来说，多个isolate可以显著提高运行效率。但是**isolate**之间是无法共享内存的，只允许isolate api进行通信。除了有明确指出运行在额外的isolate中的代码外（比如Dart命令行应用），所有的应用代码都应该是运行在main isolate中的。

为了处理不同的任务，dart提供了一个**消息循环**和**消息队列**。
* 消息循环（event loop）：就是不断地对队列中的消息进行处理，直到为空为止。
* 消息队列： 消息队列分为两种：**event queue**和**microtask queue**。**event queue**用于装载所有外来事件：mouse events，drawing events，timers，isolate之间的message等。**microtask queue**则是一种优先级比event高的队列，用于装载需要马上处理的消息。一般来讲：event队列包含Dart和来自系统其它位置的事件；microtask队列包含来自当前isolate的内部代码。

所有消息循环的机制是：先执行microtask消息，直到所有microtask消息执行完毕后，才开始执行event消息。所以插入的microtask的优先级永远是最高的。
![](https://user-gold-cdn.xitu.io/2018/4/15/162c9218b810b52e?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

### 使用
dart使用new Future或者 new Future.delayed()来向队列中添加事件。
```

```


