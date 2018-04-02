Welcome to the HiFramework_unity wiki!
# HiFramework_unity

## 项目介绍
基于组件的项目管理框架,组件使用如下:
```csharp
        var io = Center.Get<IOComponent>();
        var file = io.ReadFile("path");
```


## 使用方法

从此地址下载unitypackage:[![Github Releases](https://img.shields.io/github/downloads/atom/atom/total.svg)](https://github.com/hiramtan/HiFramework_unity/releases) 

ps.允许工程使用**unsafe**代码(项目中有对指针进行操作的逻辑).

----
## 功能列表
- 组件列表
    - 异步任务   
    - 事件系统
    - 依赖注入
    - 文件管理
    - 主线程切换
    - 网络模块
    - 对象池
    - 消息系统
    - 压缩模块
    - 加密模块

- 扩展列表
    - 自定义浮点数
    - 单例
    - 对象基类
    - 跨平台输入