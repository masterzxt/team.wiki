### [cordova官网](http://cordova.apache.org)
# cordova 安装 
* node
```
npm install -g cordova
```
# Android
* [JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
1. java 环境变量
```
JAVA_HOME=D:\dev\java\jdk1.8.0_121
PATH 添加
PATH=%JAVA_HOME%/bin
```
2. 验证
```
java -version
java version "1.8.0_121"
Java(TM) SE Runtime Environment (build 1.8.0_121-b13)
Java HotSpot(TM) 64-Bit Server VM (build 25.121-b13, mixed mode)
```
* [Android Studio](http://www.android-studio.org/)
1. PATH 添加
```
D:\work\android\sdk\tools
D:\work\android\sdk\platform-tools
```
2. 验证
```
android -help
**************************************************************************
The "android" command is deprecated.
For manual SDK, AVD, and project management, please use Android Studio.
For command-line tools, use tools\bin\sdkmanager.bat
and tools\bin\avdmanager.bat
**************************************************************************

Invalid or unsupported command "-help"

Supported commands are:
android list target
android list avd
android list device
android create avd
android move avd
android delete avd
android list sdk
android update sdk
```
* [eclipse Gradle](http://www.vogella.com/tutorials/EclipseGradle/article.html)   
1.直接看文章，没什么鸡巴好讲的
* [maven-3.3.9](http://maven.apache.org/download.cgi)
1. maven环境变量
```
MAVEN_HOME=D:\dev\maven\apache-maven-3.3.9
PATH 添加
PATH=%MAVEN_HOME%/bin
```
2. 验证
```
mvn -v
Apache Maven 3.3.9 (ff8f5e7444045639af65f6095c62210b5713f426; 2017-04-04T03:39:06+08:00)
Maven home: D:\dev\maven\apache-maven-3.3.9\bin\..
Java version: 1.8.0_121, vendor: Oracle Corporation
Java home: D:\dev\java\jdk1.8.0_121\jre
Default locale: zh_CN, platform encoding: GBK
OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"
```
* [gradle-3.4.1](https://services.gradle.org/distributions/)

1. gradle环境变量
```
GRADLE_HOME=D:\dev\gradle\gradle3.4.1\gradle-3.4.1
PATH 添加
PATH=%GRADLE_HOME%/bin
```
2. 完成之后
```
gradle -v
 ------------------------------------------------------------
Gradle 3.4.1
------------------------------------------------------------

Build time:   2017-03-03 19:45:41 UTC
Revision:     9eb76efdd3d034dc506c719dac2955efb5ff9a93

Groovy:       2.4.7
Ant:          Apache Ant(TM) version 1.9.6 compiled on June 29 2015
JVM:          1.8.0_121 (Oracle Corporation 25.121-b13)
OS:           Windows 10 10.0 amd64
```
* 环境安装之后
```
cordova create MyApp
cordova platform add android
cordova run android    真机运行
cordova run --emulator 模拟器运行 
```
# IOS

# Browser
```
cordova create MyApp
cordova platform add browser
cordova run browser
```
