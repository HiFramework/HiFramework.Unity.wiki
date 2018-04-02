Welcome to the HiFramework_unity wiki!
# HiFramework_unity
整个框架分为:
- Components
组件系统
- Extensions
扩展逻辑
- Core
 核心功能
    - 框架基础逻辑
    - 组件维护
    - Tick管理
    - Ticker组件
    - 断言.

-----

#### 组件扩展
组件在初次调用时初始化并缓存供再次使用,组件之间各自独立存在.

框架会在组件创建时调用OnInit方法,组件销毁时调用OnClose方法.

开发者可以基于框架方便的扩展自己的组件,使用框架维护项目模块.

扩展组件需要继承Component类,并且需要实现OnInit()和OnClose()方法.

继承ITick接口,实现Tick()方法后自动获得Tick功能.