### 1、环境变量的设置
由于外网问题，我们需要先设置一下环境变量：
```
export PUB_HOSTED_URL=https://pub.flutter-io.cn
export FLUTTER_STORAGE_BASE_URL=https://storage.flutter-io.cn
```
然后下载FLutter SDK，设置路径
```
FlutterPATH=/Users/xx/Documents/Flutter/flutter/bin
```
安装设置完之后，运算flutter doctor，查看安装结果。

### 2、报错'Android license status unknow'
安装完成Android studio之后，运行flutter doctor，仍然一直报'Android license status unknow'。

首先要检查你的Android studio版本是不是够，需不需要升级；

如果安装好了Android studio，那就去检查Android SDK有没有tools文件夹（最新版的Android SDK里的tools文件应该是需要格外下载的)

如果没有，就去https://developer.android.google.cn/studio找到Command line tools only。然后把对应的文件夹下载下来，放到对应的SDK文件下。

然后设置好对应的环境变量：
```
export AndroidHome=/Users/xxx/Library/Android/sdk
export PATH=$PATH:$AndroidHome/platform-tools
export PATH=$PATH:$AndroidHome/tools
```

安装好后再运行flutter doctor及接下来的命令就好了。


### 3、环境搭建好了，使用Android Studio创建工程的时候，一直卡在Creating flutter project
原因还没搞明白，但是解决方法就是使用命令创建项目，然后再打开。之后第二次就不会卡在那里了。





