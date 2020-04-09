### Flutter的布局
Flutter的一切都是组件Widget。包括图片、图标、文字等内容，用于排列、对齐、限制的行、列、网格等！
Flutter使用的是CSS的Flex盒子模型的布局方式。有关flex布局更详细的课程，可以查看[阮一峰Flex布局教程](https://www.ruanyifeng.com/blog/2015/07/flex-grammar.html)

### 布局步骤：
* 1、选择用来容纳组件的布局组件，比如Center、Container、Row、Column等；
* 2、创建用于容纳可见内容的组件，比如Text、Image、Icon等；
* 3、将可见组件添加到布局组件里，通过传递给其属性child或children；
* 4、将布局组件添加到页面组件里，一般在其build方法里完成。



