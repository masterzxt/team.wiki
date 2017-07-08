### [node 官网](https://nodejs.org)

# 下载
* [node版本下载链接](https://nodejs.org/dist/)

* 这里以v6.11.0 windows_x64 环境为例 下载zip或msi文件
```
https://nodejs.org/dist/v6.11.0/node-v6.11.0-win-x64.zip
https://nodejs.org/dist/v6.11.0/node-v6.11.0-x64.msi
ps: 区别 zip文件需要设置环境变量      msi文件自动设置了环境变量
这里以https://nodejs.org/dist/v6.11.0/node-v6.11.0-win-x64.zip做演示
```
1. 解压 node-v6.11.0-win-x64.zip 到 D:\nodejs\node-v6.11.0-win-x64
2. 设置环境变量 此电脑->高级系统设置->环境变量->环境变量->Path->新建 在输入框中填入node解压的目录

![PATH](http://7xo6kd.com1.z0.glb.clouddn.com/upload-ueditor-image-20170707-1499405318156017997.png)

3. 验证 cmd中  输入 node -v 出现结果：v6.11.0 表示node 安装成功

## more
* 镜像修改
```
npm config set registry https://registry.npm.taobao.org（永久修改）
npm --registry https://registry.npm.taobao.org install cordova(临时修改)
```
* 查看镜像
```
npm config get registry
```



