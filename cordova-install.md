### [cordova官网](http://cordova.apache.org)
# cordova 安装 
* node
```
npm install -g cordova
```
# Android
* [JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
```
https://services.gradle.org/distributions/
```
* [Android Studio](http://www.android-studio.org/)
* [maven-3.3.9](http://maven.apache.org/download.cgi)
* [gradle-3.4.1](https://services.gradle.org/distributions/)

1. gradle环境变量
```
GRADLE_HOME=/opt/gradle/gradle-4.0.1/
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

```
# IOS

# Browser
```
cordova create MyApp
cordova platform add browser
cordova run browser
```
