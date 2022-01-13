配置Jenkins
---

- 安装 Git 插件

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/jenkins-git-plugin.png]]

- 安装 Pipeline 插件

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/jenkins-pipeline-plugin.png]]

- 安装 Unity3d 插件

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/jenkins-unity-plugin.png]]
  
- Manage Jenkins -> Global Tool Configuration

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/GlobalToolConfiguration.png]]

  这里需要注意的是，如果你的项目开启了LFS功能，而你并没有安装git lfs的话，那么你可能会遇到以下错误：
  ```
  hudson.plugins.git.GitException: Command "/usr/bin/git checkout -f 73df1c09462e5ba09801205b05d0d24290784635" returned status code 128:
  stdout:
  stderr: git-lfs filter-process: git-lfs: command not found
  fatal: the remote end hung up unexpectedly
  ```
  
  **解决方法：**
  
  - 使用命令 `$ which git-lsf` 查看是否安装了LFS
  - 如果没有安装，则执行如下命令
    ```
    $ brew install git-lfs
    $ git lfs install
    ```
  - 如果已经安装，则通过如下命令
    ```
    $ git --exec-path
    ```
    获得git的默认访问路径，将 git-lfs 移动到该路径下
  
- 添加 Android Sdk

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/EnvironmentVariables.png]]
  
- 如果你的项目包含SubModules，那么你需要勾选红框内的两个选项

- 创建并选择相应的证书

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/SourceCodeManagement.png]]
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/JenkinsCredentialsProvider.png]]
  
- 构建命令
    - [Unity3dBuilder Plugin](https://wiki.jenkins.io/display/JENKINS/Unity3dBuilder+Plugin)
    - [Command line arguments](https://docs.unity3d.com/Manual/CommandLineArguments.html)
    
    [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/Build.png]]

- 重置Jenkins的build序号

  Manage Jenkins -> Script Console

  ```
  item = Jenkins.instance.getItemByFullName("<你创建的打包管线的名称>")
  // 清除所有的历史记录重新开始
  item.builds.each() { build ->
    build.delete()
  }
  item.updateNextBuildNumber(1)
  ```
  
Blue Ocean
---

- 开始之前
  - [Jenkins 下载](https://www.jenkins.io/download/)
  - [Blue Ocean 插件安装](https://www.jenkins.io/doc/book/blueocean/)

    Blue Ocean 提升 Jenkins 原有流水线的可视化程度
  
- 创建一条流水线
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/jenkins-open-blue-ocean.png]]
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/jenkins-create-pipeline.png]]
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/jenkins-connect-repository.png]]
  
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
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/jenkins-git-lfs-pull-after-checkout.png]]
  
  不然的话，Jenkins可能会一直卡死在checkout（如下图所示）。
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/jenkins-checkout-timeout.png]]
- 执行Unity脚本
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
  
- 选择参数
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

踩过的坑
---

- Cannot run program "nohup"

    [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/nohup.png]]
    
    添加以下路径到系统环境变量**PATH**
    - `C:\Program Files\Git\bin`
    - `C:\Program Files\Git\usr\bin`
    
- 使用Java Web连接的节点，控制台输出的中文乱码

    使用命令行启动并在命令行中添加`-Dfile.encoding=UTF-8`

- 如何根据不同平台设置不同的环境变量

    ```
    agent any
    
    stages {
        stage('设置环境') {
            when {
                equals expected: "Windows_NT", actual: env.OS
            }
            
            steps {
                script {
                    env.Path = "C:\\Program Files (x86)\\Common Files\\Oracle\\Java\\javapath;C:\\Windows\\system32;C:\\Windows;C:\\Windows\\System32\\Wbem;C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\;C:\\Windows\\System32\\OpenSSH\\;C:\\Program Files (x86)\\NVIDIA Corporation\\PhysX\\Common;C:\\Program Files\\Git\\cmd;C:\\Program Files\\Git\\bin;C:\\Program Files\\Git\\usr\\bin;C:\\Program Files\\TortoiseGit\\bin;C:\\Users\\user\\AppData\\Local\\Programs\\Python\\Python37;C:\\Python27"
                }
            }
        }
    }
    ```

- 不同平台下的节点怎么选择Git

    Dashboard -> Nodes -> <Node Name> -> Configure -> Tool Locations 添加Git（例：`"C:\Program Files\Git\cmd\git.exe"`）

- 如何安全的切换节点

    ```
    def agentLabel = "master"
    
    if (env.node) {
        agentLabel = "${node}"
    }
    
    pipeline {
    }
    ```

- `$BUILD_USER_ID` 环境变量不可用

    需要安装**Jenkins user build vars plugin**插件
    
    在Pipeline中使用如下方法调用：
    ```
    steps {
        wrap([$class: 'BuildUser']) {
            sh 'echo "${BUILD_USER}"'
        }
    }
    ```

- 如何使用Python脚本获取当前构建的日志

    ```
    import requests
    from requests.auth import HTTPBasicAuth
    
    def get_log():
        url = <${BUILD_URL}> + "consoleText"
        r = requests.get(url=url, auth=HTTPBasicAuth('<Username>', '<Password>'), verify=False)
        r.encoding = "utf-8"
        text = r.text.replace("\ufffd", "")
        return text
    ```

- 在MacOS的外接硬盘上构建安卓工程时报错
    
    ```
    FAILURE: Build failed with an exception.

    * Where:

    Build file '/Volumes/T7/workspace/garden_affairs_Android_Develop_QA2/GGXCUnity/Temp/gradleOut/launcher/build.gradle' line: 3
    
    * What went wrong:

    A problem occurred evaluating project ':launcher'.

    > Failed to apply plugin [class 'org.gradle.api.plugins.BasePlugin']

        > Could not create service of type OutputFilesRepository using ExecutionServices.createOutputFilesRepository().
    ```

    **Java没有全磁盘访问权限**

    [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/java-full-disk-access.png]]

iOS构建
---

- [注册一个新的Identifier](https://developer.apple.com/account)

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/apple-app-identifier.png]]
  
- [注册一个新的Provisioning Profile](https://developer.apple.com/account)

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/apple-app-store-profile.png]]
  
- 如果你安装了两个版本的XCode你可能会遇到下面的问题：

  `ld: could not reparse object file in bitcode bundle: 'Invalid bitcode version (Producer: '1001.0.46.4.0_0' Reader: '1000.11.45.5_0')', using libLTO version 'LLVM version 10.0.0, (clang-1000.11.45.5)' for architecture arm64`

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/xcode-command-line-tools.png]]
  
  需要如下图所示这样，设置正确的环境变量来解决
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/xcode-developer-dir.png]]
  
- 构建并导出

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/xcode-ios-build.png]]
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/jenkins-command-line-build-ios.png]]
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/xcode-export-config.png]]
  
  ```
  echo "Remove old build data"
  rm -rf ./Builds/UnityBuild
  mkdir ./Builds/UnityBuild
  mkdir ./Builds/${BUILD_NUMBER}
  echo "Environment Variables"
  env
  ```
  
  ```
  -quit -batchmode -nographics -executeMethod Jenkins.CommandLineBuildiOS
  ```
  
  ```
  cd "${WORKSPACE}/Builds/UnityBuild/"
  
  xcodebuild -scheme "Unity-iPhone" archive \
  -archivePath "${WORKSPACE}/Builds/UnityBuild/Unity-iPhone.xcarchive"\
  -allowProvisioningUpdates \
    #ENABLE_BITCODE="No" \
    
  xcodebuild -exportArchive \
  -archivePath "${WORKSPACE}/Builds/UnityBuild/Unity-iPhone.xcarchive" \
    -allowProvisioningUpdates \
    -exportPath "${WORKSPACE}/Builds/${BUILD_NUMBER}" \
    -exportOptionsPlist "${HOME}/.jenkins/ExportOptions/${ProjectName}.plist"
  ```
  
  如果出现如下错误，那么你可能需要取消对`#Enabled ENABLE_BITCODE="No"`这一行的注释：
  
  'Invalid bitcode version (Producer: '1001.0.46.4.0_0' Reader: '1000.11.45.5_0')' happened and you don't set the DEVELOPER_DIR or you have third part library that don't support bitcode!
  
TestFlight
---

- [创建新的应用在App Store Connect](https://appstoreconnect.apple.com)

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/app-store-connect-new-app.png]]
  
- 设置上传TestFlight的配置文件

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/xcode-upload-config.png]]
  
- 通过Jenkins上传
  ```
  #Xcode10 or before
  #ALTOOLPATH=/Applications/Xcode.app/Contents/Applications/Application\ Loader.app/Contents/Frameworks/ITunesSoftwareService.framework/Versions/A/Support/altool
  #"${ALTOOLPATH}" --upload-app --file "${WORKSPACE}/Builds/${BUILD_NUMBER}/Unity-iPhone.ipa" --username user@apple.id --password @keychain:"Application Loader: user@apple.id"
  
  #Xcode11 or later
  xcrun altool --upload-app --file "${WORKSPACE}/Builds/${BUILD_NUMBER}/Unity-iPhone.ipa" --username user@apple.id --password @keychain:"Application Loader: user@apple.id"
  ```
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/xcode-upload-command.png]]
  
  **如果你的账号开启了二次验证，那么你需要为你的应用程序生成专用密码**
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/generate-app-specific-password.png]]
  
  不然的话你可能会收到如下报错：
  
  "Error Domain=NSCocoaErrorDomain Code=-1011 \"Authentication failed\" UserInfo={NSLocalizedDescription=Authentication failed, NSLocalizedFailureReason=Unable to get authorization for username 'user@apple.id' and password provided.}"

怎么通过网页下载应用
---

- 创建一个HTML脚本
  ```
  <link rel="apple-touch-icon" sizes="128x128" href="https://.../image512x512.png">
  <a href="itms-services://?action=download-manifest&url=https://.../manifest.plist">Install APP</a>
  ```
- [XCode build with exportOptionsPlist](https://github.com/chaolunner/CloudNotes/wiki/Experience-XCode) 

  添加一个manifest键值对到exportOptionsPlist
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/xcode-manifest-plist.png]]
  
[Publish Over FTP Plugin](https://wiki.jenkins.io/display/JENKINS/Publish+Over+FTP+Plugin)
---

可以参考下图所示设置：

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/jenkins-ftp-transfers.png]]

Source files栏，需要填相对于工作空间的路径

Remove prefix栏，不填的话你会得到这样的路径：`/htdocs/builds/TAYCAN/Builds/${BUILD_NUMBER}/**`