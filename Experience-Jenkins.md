配置Jenkins
---

- 安装 Unity3d 插件

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/PluginManager.png]]
  
- Manage Jenkins -> Global Tool Configuration

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/GlobalToolConfiguration.png]]
  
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
  
  遇到的一些问题：
  
  **Cannot run program "nohup"**
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/nohup.png]]
  
  添加以下路径到系统环境变量**PATH**
  - `C:\Program Files\Git\bin`
  - `C:\Program Files\Git\usr\bin`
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