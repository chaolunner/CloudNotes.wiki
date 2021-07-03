[Rider](https://www.jetbrains.com/rider/)
---

EmmyLua
---

- 安装EmmyLua插件（测试版本1.3.5.194-IDEA203）
- 添加调试器
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/emmy-configurations.png]]
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/emmy-debugger.png]]
  
- 下载[EmmyLua-AttachDebugger](https://ci.appveyor.com/project/EmmyLua/emmylua-attachdebugger/build/artifacts)（测试版本1.0.0.7）
- 解压EmmyLua-AttachDebugger到`C:\Program Files\JetBrains\JetBrains Rider 2020.3.2\plugins`
- 关联Unity.exe
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/emmy-attach-to-process.png]]
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/emmy-attach-with-unity.png]]
  
- 打断点调试
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/emmy-debug.png]]

- 无法断点的情况
  - 使用了自定义加载
    ```
    private void Start () 
    {
        luaenv = new LuaEnv();
        luaenv.AddLoader(LuaLoader);
        luaenv.DoString 
            (
                @"
                require 'Lua.<ModuleName>.<ScriptName>'
                 "
            );    
    }

    private byte[] LuaLoader(ref string filepath)
    {
        string path = filepath.Replace(".", "/") + ".lua.txt";
        // 错误：像这样在获取到正确的路径之后，没有将值赋回给filepath，就会导致无法断点！
        scriptPath = Path.Combine(<RootPath>, path);
        byte[] result = File.ReadAllBytes(scriptPath);
        // 正确
        filepath= Path.Combine(<RootPath>, path);
        byte[] result = File.ReadAllBytes(filepath);
        return result;
    }
    ```