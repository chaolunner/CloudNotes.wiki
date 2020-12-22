开始之前
---

- [Jenkins 下载](https://www.jenkins.io/download/)
- [Blue Ocean 插件安装](https://www.jenkins.io/doc/book/blueocean/)

  Blue Ocean 提升 Jenkins 原有流水线的可视化程度

创建一条流水线
---

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/jenkins-open-blue-ocean.png]]

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/jenkins-create-pipeline.png]]

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/jenkins-connect-repository.png]]

在开始构建之前，你需要创建一个**Jenkinsfile**文件到你要构建的分支的根目录下面。

下面是一个简单的测试用例：

```
pipeline {
	agent any
	stages {
		stage('Hello World') {
			steps {
				echo 'Hello World'
			}
		}
	}
}
```

**这里还要注意一点**，如果你的项目启用了**LFS**功能，那么你务必要添加 **Git LFS pull after checkout** Behaviours（如下图所示）。

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/jenkins-git-lfs-pull-after-checkout.png]]

不然的话，Jenkins可能会一直卡死在checkout（如下图所示）。

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/jenkins-checkout-timeout.png]]

执行Unity脚本
---

```
pipeline
{
  agent any

  environment
  {
      projectPath = "'${WORKSPACE}'"
      unityPath = "'C:/Program Files/Unity/Hub/Editor/2019.4.10f1/Editor/Unity.exe'"
      executeMethod = "BuildUtility.Build"
  }

  stages
  {
    stage('Unity Build')
    {
      steps
      {
          script
          {
              def buildCommand = "${unityPath} -quit -batchmode"
              buildCommand += " -executeMethod ${executeMethod}"
              buildCommand += " -projectPath ${projectPath}"
              buildCommand += " -logFile build.log"
              echo buildCommand
              sh buildCommand
          }
      }
    }
  }
}
```

遇到的一些问题：

**Cannot run program "nohup"**

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/nohup.png]]

添加以下路径到系统环境变量**PATH**
- `C:\Program Files\Git\bin`
- `C:\Program Files\Git\usr\bin`

选择参数
---

```
def buildCommand // 全局变量
pipeline
{
  agent any
  environment // 全局环境变量，但是在input下不可用，未来Jenkins可能会修复
  {
    UNITY_PATH = "'C:/Program Files/Unity/Hub/Editor/2019.4.10f1/Editor/Unity.exe'"
    EXECUTE_METHOD = 'BuildUtility.Build'
  }
  stages
  {
    stage('Options')
    {
      input
      {
        message "Should we continue?"
        ok 'Yes, we should.'
        parameters // 局部参数，只能在当前stage下使用
        {
          string(name: 'Command', defaultValue: 'env.UNITY_PATH -quit -batchmode -executeMethod env.EXECUTE_METHOD -projectPath env.PROJECT_PATH -logFile build.log', description: 'run Unity from the command line')
        }
      }
      steps
      {
        script
        {
          buildCommand = "${Command}"
          def projectPath = "${WORKSPACE}"
          projectPath = projectPath.replaceAll("\\\\", "/") // 将\替换成/，默认得到的工作路径是反斜杠，在下面替换时会被移除，导致路径错误，所以事先处理一下
          buildCommand = buildCommand.replaceAll("env.PROJECT_PATH", projectPath)
          buildCommand = buildCommand.replaceAll("env.UNITY_PATH", "$env.UNITY_PATH")
          buildCommand = buildCommand.replaceAll("env.EXECUTE_METHOD", "$env.EXECUTE_METHOD")
          echo buildCommand
        }
      }
    }
    stage('Unity Build')
    {
      steps
      {
        script
        {
          sh buildCommand
        }
      }
    }
  }
}
```
