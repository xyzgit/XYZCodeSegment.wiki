> 在iOS开发过程中，搭建自己的私有Framework时，想用CocoaPods引入私有Framework，于是要搭建自己私有的CocoaPod仓库，现总结搭建流程如下：

1. 在git上创建源代码仓库source.git，用来存储Framework源代码。
    * git提交时需要打上tag

2. 创建用于存放Specs文件的git仓库specs.git

3. 添加私有repo到CocoaPods中
   pod repo add your-name your-specs-git-url(specs.git)

4. 在源代码目录中创建Specs文件，*.podspec
   pod spec create your-specs-file your-sour-git-url(source.git)

5. 编辑.podspec文件

6. 验证.podspec文件
