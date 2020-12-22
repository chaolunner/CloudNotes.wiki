Windows Mixed Reality
---

- [XR Plug-in Framework](https://docs.unity3d.com/Manual/XRPluginArchitecture.html)
- [Unity development overview](https://docs.microsoft.com/en-us/windows/mixed-reality/unity-development-overview)
- [MixedRealityToolkit](https://github.com/Microsoft/MixedRealityToolkit-Unity)
- [Package a UWP app with Visual Studio](https://docs.microsoft.com/en-us/windows/uwp/packaging/packaging-uwp-apps#configure-an-app-package)

  可能出现的错误1：Selected Visual Studio is missing required components and may not be able to build the generated project.
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/missing-c++-universal-windows-platform-tools.png]]
  
  解决方案：
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/install-c++-universal-windows-platform-tools.png]]
  
  可能出现的错误2：
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/communication-blocking-file-conflict.png]]
  
  解决方案：删除 Windows.ApplicationModel.CommunicationBlocking.CommunicationBlockingContract.winmd 文件
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/delete-communication-blocking-file.png]]
  
- [Using SteamVR with Windows Mixed Reality](https://docs.microsoft.com/en-us/windows/mixed-reality/enthusiast-guide/using-steamvr-with-windows-mixed-reality)

Magic Leap
---

- [Setting up your device for development](https://developer.magicleap.com/en-us/learn/guides/setting-up-your-device-for-development)
- [Install the Tools](https://developer.magicleap.com/en-us/learn/guides/develop-setup)
- [Get a Developer Certificate](https://developer.magicleap.com/en-us/learn/guides/developer-certificates)
- [Deploy Unity Apps to Device](https://developer.magicleap.com/en-us/learn/guides/sdk-deploy-unity-app-to-device)

[AR Foundation](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@4.1/manual/index.html)
---

- iOS AR 无法正常的显示环境反射

  Environmental Reflection Source 使用 Skybox 并赋予材质球，但材质球在构建后失 - Unity2019.2 版本有此问题

暂时的解决方案是 使用 Custom 并赋予 Cubemap来解决

[使用Vive手柄不需连接头显](https://github.com/sergiobd/ViveTrackerUtilities)
---