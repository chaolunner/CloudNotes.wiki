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
 
 Python
 ---
 
- 怎么下载Google Sheets
 
    [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/python-google-sheets-download.png]]
 
    ```
    import requests
   
    url = str.format('https://docs.google.com/spreadsheets/d/{0}/export?format=xlsx&id={0}', '131TMF9DbpSCaDUawGTCyW6SSeqDLsm1NkSc35r17Hr8')
    res = requests.get(url)
    with open('test.xlsx', 'wb') as file:
        file.write(res.content)
    ```
   
- 怎么读取xlsx表
 
    ```
    import openpyxl
   
    with open('test.xlsx', 'rb') as file:
        sheets = openpyxl.load_workbook(filename=file, data_only=True)
        worksheet1 = sheets.get_sheet_by_name('工作表1')
        a1 = worksheet1.cell(row=1, column=1).value
        print(a1)
    ```
   
- 打印显示颜色

    显示方式 | 显示效果
    -|-
    0 | 默认值
    1 | 高亮
    4 | 下划线
    5 | 闪烁
    7 | 反显
    8 | 不可见
    
    前景色 | 背景色 | 颜色说明
    -|-|-
    30 | 40 | 黑色
    31 | 41 | 红色
    32 | 42 | 绿色
    33 | 43 | 黄色
    34 | 44 | 蓝色
    35 | 45 | 紫红色
    36 | 46 | 青蓝色
    37 | 47 | 白色

    ```
    import colorama
  
    colorama.init(autoreset=True) # 支持Win10控制台
    # \033[显示方式;字体色;背景色m ... [\033[0m
    print('\033[31m红色\033[0m')
    ```
  
- 正则表达式

    语法 | 描述
    -|-
    '^[\\[\\(]\d*,\d*[\\]\\)]$' | 区域
    '^(.+,.+;)*(.+,.+;?)$' | 键值对

    ```
    import re
  
    if re.match('^[\[\(]\d*,\d*[\]\)]$', '[0,1)') is None:
        print('匹配失败')
    else
        print('匹配成功')
    ```
     
- 怎么将python转成exe格式
 
    - 下载、安装pyinstaller
      
      [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/pycharm-pyinstaller.png]]
      
    - 下载、安装pyinstaler运行时所需要的windows扩展pywin32
          
      [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/pycharm-pywin32.png]]
      
    - 添加、配置Pyinstaller EXE
    
      [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/pycharm-add-external-tools-pyinstaller.png]]
      
      [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/pycharm-edit-external-tools-pyinstaller.png]]
      
    - 运行Tools -> External Tools -> PyInstaller EXE
    - 在你的工程目录下会生成**build**和**dist**文件夹，可执行文件就在**dist**文件夹下
  
[FlatBuffers](https://google.github.io/flatbuffers/index.html#flatbuffers_overview)
---

- Writing a schema

    ```
    namespace MyGame;
    
    enum PhoneType : int {
      MOBILE = 0,
      HOME = 1,
      WORK = 2,
    }
    
    table PhoneNumber {
      number:string (required);
      type:int;
    }
    
    table People {
      name:string;
      age:int;
      phone:[PhoneNumber];
    }
    
    table AddressBook {
      people:[People];
    }
    root_type AddressBook;
    ```
 
- Generate Code

    执行命令行： **flatc.exe --csharp -o Resource/Sample Sample.fbs** 则可以生成目标语言的代码。
    
    –csharp 指定了编译的目标语言。-o 则用于指定输出文件路径，如果没有提供则将当前目录作为输出目录。最后，则是.fbs文件路径。
  
- 二进制文件生成Json文件

    执行命令行： **flatc.exe --raw-binary -t Sample.fbs -- AddressBook.ab** 则可以生成一个名叫**AddressBook.json**的文件，方便查看生成的二进制文件是否正确。
    
    **注意：AddressBook.ab前面有一个空格。**
    
[Go](https://golang.org/)
---

- 环境配置

    - [下载安装包](https://golang.org/dl/)
    - Windows 下可以使用 .msi 后缀(在下载列表中可以找到该文件，如go1.4.2.windows-amd64.msi)的安装包来安装。
      
      默认情况下 .msi 文件会安装在 c:\Go 目录下。你可以将 c:\Go\bin 目录添加到 Path 环境变量中。添加后你需要重启命令窗口才能生效。

- 测试

    - 创建工程目录
    - 创建文件**test.go**
    
    ```
    package main
    
    import "fmt"
    
    func main() {
       fmt.Println("Hello, World!")
    }
    ```
  
    - 命令行到工程目录，执行：**go run test.go**
    - 输出 Hello, World!
    
- 生成可执行文件

    - 命令行到工程目录的上级，执行：**go build test.exe**
    - 你会在工程目录下找到 test.exe 可执行文件。
