> _**目录**_
> * [开发教程](#开发教程)
> * [添加WSCraft为插件依赖](#添加WSCraft为插件依赖)
> * [指令](#指令)
> * [注意](#注意)
***

# 开发教程
这里使用IDEA来编写一个依赖WSCraft的插件

服务端使用spigot-1.16.2.jar

JDK为1.8

## 添加WSCraft为插件依赖
首先将WSCraft添加到IDEA项目依赖
[![](https://z3.ax1x.com/2021/03/28/cSgVIK.png)](https://z3.ax1x.com/2021/03/28/cSgVIK.png)

插件检测服务器是否安装了WSCraft，有两种方法：
1. 在 `plugin.yml`中添加 `softdepend` ：

```yaml
 name: Test
 main: cc.qianmo.testcase.Main
 version: 0.0.1
 softdepend:
   - WSCraft
```

2.在插件主类`onLoad()`方法添加检测 ：
```java
public void onLoad() {
        getLogger().info("加载中");
        if(!getServer().getPluginManager().isPluginEnabled("WSCraft")) {
            getLogger().info("没有检测到WSCraft!");
            getServer().getPluginManager().disablePlugin(this);
        }
    }
```