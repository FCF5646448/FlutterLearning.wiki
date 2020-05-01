### Widget
我们在上一节《最简单的Flutter》中，初识了**widget**，**Flutter的核心思想就是‘一切皆widget’**。我的理解就是它就像是“细胞”的概念，widget之于Flutter就相当于细胞之于生物，细胞决定了生物的形态、行为等，widget同样包括了控件、事件、布局等方方面面。用官方的话来说，**widget是Flutter的抽象描述，是视图的配置信息，也是数据的映射**!

#### Widget的渲染过程 ———— 三棵树
Flutter所有组件都是widget，那Flutter的UI显示原始是什么呢，它是怎么渲染出来的？ 一切皆widget，但是Flutter的渲染工作却不是widget本身做的，而是通过Element来控制，RenderObject来"实施"来完成的。这种设计方式应该也类似iOS的UIView和Layer直接的关系，通过单一职责的设计原则进行设计。widget是我们代码手写的控件，在第一次调用build()时，Flutter会为widget生成对应的Element，然后放到对应的Element树中，Element才是屏幕中真正显示的元素。而RenderObject是Element的一个属性，它主要负责渲染和布局工作，所以也有对应的Render树。

通俗点讲解：Widget管理配置信息（boss），它把配置信息发送给Element（包工头），Element则将渲染的脏累活派给Render（农民工），Render则负责具体的渲染、纹理、光栅化等操作。注意了这样做的好处是：万一配置信息改变了，Element可以结合当前的进度来更新接下来的工作，减少推倒重建带来的工作量。

Flutter将widget声明为不可变的，（我猜想这么做的目的是为了安全性，类似于swift的let，这个只是猜想，待查证），如果需要更新信息，则会被销毁重建（这里可以看出来为什么要职责分离了，一个数据的销毁重建远比一个渲染对象的销毁重建成本低的多）。具体来说，如果一个widget发生了改变，Element会被标记成dirty，等下一次更新视图事，则只会更新修改的部分同步给RenderObject。

[渲染树](https://meandni.com/2019/05/05/flutter-principle/#%E8%87%AA%E5%AE%9A%E4%B9%89%E4%B8%80%E4%B8%AA-Center-%E6%8E%A7%E4%BB%B6)

