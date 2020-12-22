安装Win10
---

- [访问Win10下载页](https://www.microsoft.com/en-us/software-download/windows10)
- [3种学习的方法](https://www.passfab.com/product-key/windows-10-pro-product-key-crack.html)

修复Cortana搜索不能使用的问题
---

- 使用**Win+R**打开运行对话框，输入**regedit**，点击确定打开注册表。
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/win10-regedit.png]]
- 找到`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\FolderTypes\{ef87b4cb-f2ce-4785-8658-4ca6c63e38c6}\TopViews\{00000000-0000-0000-0000-000000000000}` 然后右键 `{00000000-0000-0000-0000-000000000000}` 删除。
- 找到`HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Explorer\FolderTypes\{ef87b4cb-f2ce-4785-8658-4ca6c63e38c6}\TopViews\{00000000-0000-0000-0000-000000000000}` 然后右键 `{00000000-0000-0000-0000-000000000000}` 删除。
- 重启

怎么查看网络设备的IP地址
---

- 运行命令行 `net use`
- 在资源管理器下，选择**网络**，**查看**方式选择**详细信息**，然后右键添加一栏**Network location**
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/network-drive-network-location.png]]

Win10任务栏没有反应怎么办
---

打开任务管理器，找到资源管理器并重启。

[[https://github.com/chaolunner/CloudNotes/wiki/Images/restart-windows-explorer-to-fix-frozen-taskbar.png]]

Chrome浏览器无法使用，并出现**STATUS_INVALID_IMAGE_HASH**错误
---

- 使用**Win+R**打开运行对话框，输入**regedit**，点击确定打开注册表。
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/win10-regedit.png]]
- 找到**HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome**目录，若**Policies**文件夹下没有**Google\Chrome**路径，则自己新建**项**，按照对应路径名称进行命名，注意层级关系。
- 右键单击**Chrome**项，新建**DWORD(32位)值**，将新值名称改为**RendererCodeIntegrityEnabled**，将数值数据项改为 0（虽然默认值就是0）。
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/renderer-code-intergrity-enabled.png]]
- 重新启动Chrome，发现浏览器已经可以正常运行啦。