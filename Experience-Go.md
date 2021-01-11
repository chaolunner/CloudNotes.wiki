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
