在iOS开发过程中，搭建自己的私有Framework时，想用CocoaPods引入私有Framework，于是要搭建自己私有的CocoaPod仓库，现总结搭建流程如下：

1. 在git上创建源代码仓库source.git，用来存储Framework源代码。
    
   git提交时需要打上tag

2. 创建用于存放Specs文件的git仓库specs.git

3. 添加私有repo到CocoaPods中
   
   `pod repo add your-cocoa-name your-specs-git-url(specs.git)`

4. 在源代码目录中创建Specs文件，*.podspec
   
   `pod spec create your-specs-file your-source-git-url(source.git)`

5. 编辑.podspec文件

6. 验证.podspec文件
   
   `pod lib lint --verbose --allow-warnings`

7. 提交Spec
   
   `pod repo push your-cocoa=name *.podspec`

8. 使用私有库
   
   `source 'your-specs-git-url(specs.git)'`

   `pod your-cocoa-name``


主要流程参考了_还是不懂的文章，地址为：[http://www.cnblogs.com/dokaygang128/p/5031223.html](http://www.cnblogs.com/dokaygang128/p/5031223.html)

官网文档：[Making CocoaPods](https://guides.cocoapods.org/making/index.html)