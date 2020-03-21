### Dart的线程：
Dart是基于单线程模型的语言，也就是说它同时只在一个线程上运行，只能执行一个任务。它本身也有一些自己的类似线性的机制，叫**isolate**。其中flutter的入口main函数就是一个isolate。开发者可以通过‘dart:isolate’来创建自己的isolate，对多核CPU来说，多个isolate可以显著提高运行效率。但是**isolate**之间是无法共享内存的，只允许isolate api进行通信。

所以在使用Flutter时，我们知道它只是在执行一个isolate。所以为了处理不同的任务，dart提供了一个**消息循环**和**消息队列**。
* 消息循环（event loop）：就是不断地对队列中的消息进行处理，直到为空为止。
* 消息队列： 消息队列分为两种：**event queue**和**microtask queue**。**event queue**用于装载所有外来事件：I/O、鼠标、定时器、进程间通信信息、UI绘制等。**microtask queue**则是一种优先级比event高的队列。
所有消息循环的机制是：先执行microtask消息，直到所有microtask消息执行完毕后，才开始执行event消息。所以插入的microtask的优先级永远是最高的。
