AndroidStudio 升级到3.1后，使用Gradle 4.4版本进行项目构建时，总是报如下错误：

> error: unknown element <uses-library> found.	

解决这个问题，需要了解Manifest文件的合并机制，官网介绍地址如下：

[manifest-merge](https://developer.android.com/studio/build/manifest-merge.html#_10)

从文中得知 Merged Manifest 视图可以快速找到错误来自那个库的Manifest文件