批处理
---

- **for语句**遍历的文本路径存在空格怎么办

    ```
    1. for /f %%i in (文件名) do (……)
    2. for /f %%i in ('命令语句') do (……)
    3. for /f %%i in ("字符串") do (……)
    4. for /f "usebackq" %%i in ("文件名") do (……)
    5. for /f "usebackq" %%i in (`命令语句`) do (……)
    6. for /f "usebackq" %%i in ('字符串') do (……)
    ```

    ```
    @echo off
    @set currentDirectory=%~dp0%
    @echo Changed directory to %currentDirectory%...
    for /f "usebackq" %%i in ("%currentDirectory%example.txt") do (
        @echo %%i...
    )
    ::@timeout 10
    @pause
    ```

- 怎么运行python脚本

    ```
    <python.exe地址> <python脚本地址> <命令行参数>
    ```

    ```
    @echo off
    "%cd%\venv\Scripts\python.exe" "%cd%\main.py" -path %cd%\example\
    exit  
    ```