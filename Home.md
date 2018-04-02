Welcome to the HiFramework_unity wiki!
# HiFramework_unity

框架启动:
```csharp
    void Start()
    {
        Framework.Init();

        Read();
    }
    void Update()
    {
        Framework.Tick();
    }

    void Read()
    {
        IIO io = Center.Get<IOComponent>();
        io.ReadFile("path");
    }
```


整个框架分为:
- Components:组件系统

- Extensions:扩展逻辑

- Core:核心功能

   

