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