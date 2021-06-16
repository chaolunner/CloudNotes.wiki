常见问题总结
---

- 面向对象 - 抽象，封装，继承，多态
- 值类型和引用类型的区别 - 值类型变量直接把变量的值保存在堆栈中，引用类型的变量把实际数据的地址保存在堆栈中，而实际数据则保存在堆中
- 协同程序 - 迭代器，分帧，延时
- 物理碰撞 - OBB（本地坐标），AABB（世界坐标）
- 脚本生命周期 - Awake->OnEnable->Start->Update->FixedUpdate->LateUpdate->OnGUI->OnDisable->OnDestroy
- FixedUpdate - 帧率过低时，通过多次执行FixedUpdate方法来模拟真实的物理时间
- 向量的点乘 - 点乘描述了两个向量的相似程度，结果越大两向量越相似，还可表示投影
- 向量的叉乘 - 叉乘得到的向量垂直于原来的两个向量
- 向量的归一化 - 标准化向量，用在只关心方向，不关心大小的时候
- Unity引擎使用的坐标系 - 左手坐标系
- 四元数 - 避免万向锁
- material 和 shareMaterial 区别 - Renderer.material每次调用都会生成一个新的material到内存中去，这在销毁物体的时候需要我们手动去销毁该material，否则会一直存在内存中。也可以在场景替换的时候使用Resources.UnloadUnusedAssets去统一释放。Renderer.sharedMaterial并不会生成新的material，而是直接在原material上修改，并且修改后的设置会被保存到工程中

资源加载
---

··· | Resources | AssetBundle
-|-|-
同步加载 | Resources.Load(string path); <br> Resources.LoadAll(string path); </br> | AssetBundle.LoadFromFile(string path, uint crc = 0, ulong offset = 0); <br> 可以加载Application.persistentDataPath目录下的AssetBundle，在采用LZMA格式压缩的情况下，数据将被解压缩到内存中。未压缩和用LZ4格式压缩的AssetBundle可以直接从磁盘读取。 在Android下不能加载Application.streamingAssetsPath下的AssetBundle。 </br> <br> </br> <br> AssetBundle.LoadFromMemory(byte[] binary, uint crc = 0); </br> <br> 可以从未加密的字节创建AssetBundle。 </br> <br> </br> <br> AssetBundle.LoadFromStream(Stream stream, uint crc = 0, uint managedReadBufferSize = 0); </br> <br> 在采用LZMA格式压缩的情况下，数据将被解压缩到内存中。未压缩和用LZ4格式压缩的AssetBundle可以直接从文件流读取。 |
异步加载 | Resources.LoadAsync(string path); | AssetBundle.LoadFromFileAsync(string path, uint crc = 0, ulong offset = 0); <br> <br> </br> AssetBundle.LoadFromMemoryAsync(byte[] binary, uint crc = 0); </br> <br> </br> <br> AssetBundle.LoadFromStreamAsync(Stream stream, uint crc = 0, uint managedReadBufferSize = 0); </br> <br> </br> <br> WWW LoadFromCacheOrDownload(string url, CachedAssetBundle cachedBundle, uint crc); 不推荐使用（使用UnityWebRequest） </br> <br> 此API可用于从远程服务器下载资产绑定或加载本地资产绑定。它是UnityWebRequest API的旧版本，也是不太理想的版本。 </br> <br> 从远程位置加载资产包将自动缓存资产包。如果资产包被压缩，则工作线程将启动以解压资产包并将其写入缓存。一旦一个包被解压并缓存，它将加载完全类似于AssetBundle.LoadFromFile </br> <br> **注意，在WWW对象中缓存AssetBundle’s bytes的内存开销（即，WWW www；www.bytes 将占用额外的内存）** </br> <br> </br> <br> UnityWebRequest有一个特定的API调用来处理资产包。首先，您需要使用UnityWebRequest.GetAssetBundle创建Web请求。在返回请求后，将请求对象传递到 DownloadHandlerAssetBundle.GetContent(UnityWebRequest)。此GetContent调用将返回AssetBundle对象。 </br> |
资源卸载 | Resources.UnloadAsset(Object assetToUnload); <br> Resources.UnloadUnusedAssets(); </br> | AssetBundle.Unload(bool unloadAllLoadedObjects); <br> 当unloadAllLoadedObjects为false时，将卸载包内资源的压缩文件数据，但已从此包加载的任何实际对象都将保持不变。当然，您将无法从这个包中加载更多的对象。 </br> <br> 当unloadAllLoadedObjects为true时，从该包加载的所有对象也将被销毁。如果场景中有游戏对象引用这些资源，则对它们的引用将丢失。 </br> |
压缩 |  | LZMA（Ziv-Markov chain algorithm）格式 <br> Unity打包成AssetBundle时的默认格式，会将序列化数据压缩成LZMA流，使用时需要整体解包。优点是打包后体积小，缺点是解包时间长，且占用内存。 </br> <br> </br> <br> LZ4格式 </br> <br> 5.3新版本添加的压缩格式，压缩率不及LZMA，但是不需要整体解压。LZ4是基于chunk的算法，加载对象时只有响应的chunk会被解压。 </br> |

资源路径
---

路径属性 | 路径说明 | Unity Editor | Android | IOS | Win/Linux player | Mac player
-|-|-|-|-|-|-
Application.dataPath | 程序的数据文件所在文件夹的路径（移动平台只读） | \<path to project folder\>/Assets | APK路径，如果你使用了 split binary build 则返回OBB路径 | \<path to player app bundle\>/\<AppName.app\>/Data | \<path to executablename_Data folder\> | \<path to player app bundle\>/Contents |
Application.streamingAssetsPath | 放在StreamingAssets文件夹中的资源，发布后都可以通过这个路径读取出来（只读） | \<path to project folder\>/Assets/StreamingAssets | jar:file://<APK或OBB路径>/!/assets（只能用WWW加载） | \<path to player app bundle\>/\<AppName.app\>/Data/Raw | \<path to executablename_Data folder\>/StreamingAssets | \<path to player app bundle\>/Contents/Resources/Data/StreamingAssets |
Application.persistentDataPath | <br> 持久化数据存储目录路径，在该路径中存储要在两次运行之间保留的数据。 </br> <br> 发布程序时会根据Bundle Identifier生成一个GUID， </br> <br> 这个GUID或者Bundle Identifier会是persistentDataPath的一部分， </br> <br> 只要保持你的Bundle Identifier不变，程序更新之后依然会访问相同的地址。 </br> | C:/Users/\<UserName\>/AppData/LocalLow/\<CompanyName\>/\<ProductName\> | /storage/emulated/0/Android/data/\<PackageName\>/files | /var/mobile/Containers/Data/Application/\<GUID\>/Documents | C:/Users/\<UserName\>/AppData/LocalLow/\<CompanyName\>/\<ProductName\> | ~/Library/Application Support/\<CompanyName\>/\<ProductName\> |
Application.temporaryCachePath | 临时数据的缓存目录 | C:/Users/\<UserName\>/AppData/Local/Temp/\<CompanyName\>/\<ProductName\> | /storage/emulated/0/Android/data/\<PackageName\>/cache | /var/mobile/Containers/Data/Application/\<GUID\>/Caches | C:/Users/\<UserName\>/AppData/Local/Temp/\<CompanyName\>/\<ProductName\> | /var/folders/\<id1\>/\<id2\>/T/\<CompanyName\>/\<ProductName\> |

UI
---

... | NGUI | UGUI
-|-|-
元素更新 | UIPanel.LateUpdate采用轮询的方式，每帧都会执行，并且每帧都会有UIPanel.UpdateWidgets这个函数的调用，做的事情就是对这些UI元素的位置、缩放等信息的获取，也就是即使没有变化的UI元素，也会有正常的轮询操作的开销。 | Canvas.SendWillRenderCanvas则不是通过轮询的方式，而是通过两个队列：m_LayoutRebuildQueue和m_GraphicRebuildQueue。这两个队列会分别记录Layout和外观（Graphic）发生变化的UI元素，在渲染之前，会在这个回调函数里去处理这两个队列里的元素，即分别进行Rebuild。 所以，在UGUI中如果有大量UI元素但是是静态的，则不会有持续开销。 |
对动态HUD缓存机制的影响（缓冲池） | 适量元素（比如子弹需要20、30个让它在池子中，不停出现消失的话）可直接通过Color.alpha = 0去隐藏。这样UI元素的顶点数可被移除掉，也可节省一部分SetActive的开销。 <br> 若有大量激活的UI元素在缓冲池中，开销较大，这时可以考虑二级缓存，在进入战斗的时候依旧可以通过上边的让alpha=0或1的方式去切换。当退出战斗后再让缓冲池里的元素按批的去SetActive（false）禁用掉，这样就可以保证，出了战斗之后，这些缓冲池里的元素不会有持续的开销。 </br> <br> </br> <br> **注意：尽量不用Scale = 0 ，这仅仅把网格Scale为0，但顶点数还在，DC依旧会提交！** </br> | Scale = 0，或挂一个Alpha Group = 0，这两种均可去掉元素的顶点，且无SetActive这种额外开销。 <br> </br>  <br> **注意：但尽量不用Color.alpha = 0这种把透明度设为0的方式，因为这相当于贴了一个透明面片还是会被画到场景中，对DC和OverDraw无影响。** </br> |
DrawCall合并规则以及渲染顺序 | 通过手动去设置Depth的值，NGUI就会根据值的大小以UIPanel为单位进行一个排序，相同材质的去做合并 | 按GameObject的前后顺序进行排序，多个Canvas可以根据Order in Layer值的大小进行排序 <br> 相邻的层级如果它们的texture在一个atlas中，就会被batching到一起 </br> <br> 在同一个层级区间并且没有交叉区域的物体（遮挡会按组件的transform的矩形区域计算），如果texture在一个atlas中，就会被batching到一起。 </br> |

图片压缩
---

平台 | 颜色模式 | 不压缩 | 一般质量压缩（默认） | 高质量压缩 | 低质量压缩（更好的性能）
-|-|-|-|-|-
Windows，Linux，macOS，PS4，XBox One | RGB | RGB 24 bit | RGB Compressed DXT1 | RGB(A) Compressed BC7 | RGB Compressed DXT1
... | RGBA | RGBA 32 bit | RGBA Compressed DXT5 | RGB(A) Compressed BC7 | RGBA Compressed DXT5
... | HDR | RGBA Half | RGB Compressed BC6H | RGB Compressed BC6H | RGB Compressed BC6H
WebGL | RGB | RGB 24 bit | RGB Compressed DXT1 | RGB Compressed DXT1 | RGB Compressed DXT1
... | RGBA | RGBA 32 bit | RGBA Compressed DXT5 | RGBA Compressed DXT5 | RGBA Compressed DXT5
Android (default subTarget) | RGB | RGB 24 bit | RGB Compressed ETC | RGB Compressed ETC | RGB Compressed ETC
... | RGBA | RGBA 32 bit | RGBA Compressed ETC2 | RGBA Compressed ETC2 | RGBA Compressed ETC2
iOS | RGB | RGB 24 bit | RGB Compressed PVRTC 4 bits | RGB Compressed PVRTC 4 bits | RGB Compressed PVRTC 2 bits
... | RGBA | RGBA 32 bit | RGBA Compressed PVRTC 4 bits | RGBA Compressed PVRTC 4 bits | RGBA Compressed PVRTC 2 bits
tvOS | RGB | RGB 24 bit | RGB Compressed ASTC 6x6 block | RGB Compressed ASTC 4x4 block | RGB Compressed ASTC 8x8 block
... | RGBA | RGBA 32 bit | RGBA Compressed ASTC 6x6 block | RGBA Compressed ASTC 4x4 block | RGBA Compressed ASTC 8x8 block
... | RGBA | RGBA 32 bit | RGBA 16 bit | RGBA 16 bit | RGBA 16 bit

格式 | 说明 | 内存占用 | 质量 | 二次方大小 | 平台支持 | 建议使用场合
-|-|-|-|-|-|-
RGBA 32 bit | 具有alpha通道的高质量无压缩 | 1 | ★★★★★ | 无需（Non Power Of 2） | 全平台 | 清晰度要求极高 |
RGBA 16 bit | 具有alpha通道的中质量中压缩（默认压缩） | 1/2 | ★★★ | 无需（NPOT） | 全平台 | UI，头像，卡牌，不带渐变，颜色不丰富，需要拉伸放大 |
RGB Compressed BC6H（RGBA Half） | 没有alpha通道的无符号浮点或者高动态范围图像（HDR）压缩 | 1/4 | ★★★ | 无需 | Windows Direct3D 11，OpenGL 4，Linux <br> </br> <br> 在以下平台，运行时会被解压为 RGBA Half </br> <br> - 使用 OpenGL 的macOS </br> <br> - 使用 Direct3D 10 Shader Model 4 的平台 </br> <br> - 使用 OpenGL 3 GPUs 的平台 </br> | 尽可能默认使用，在质量不满足时再考虑使用其他的格式 |
RGBA Compressed ETC2 | 具有alpha通道的低质量高压缩 | 1/4 | ★★★ |  需要（Power Of 2），长宽可不一样 | Android，iOS，tvOS 且 GPU 必须支持 OpenGL ES 3.0 | 尽可能默认使用，在质量不满足时再考虑使用其他的格式 |
RGBA Compressed PVRTC 4 bits | 具有alpha通道的低质量高压缩 | 1/8 | ★★ | 需要（POT），长宽一样 | Android (PowerVR)，iOS，tvOS | 尽可能默认使用，在质量不满足时再考虑使用其他的格式 |
RGBA Compressed PVRTC 2 bits | 具有alpha通道的低质量高压缩 | 1/16 | ★ | 需要（POT），长宽一样 | Android (PowerVR)，iOS，tvOS | 尽可能默认使用，在质量不满足时再考虑使用其他的格式 |
RGB(A) Compressed BC7 | 具有alpha通道的高质量无符号整数单位化压缩 | 1/4 | ★★★ | 无需 | Windows Direct3D 11，OpenGL 4，Linux <br> </br> <br> 在以下平台，运行时会被解压为 RGBA 32 bit </br> <br> - 使用 OpenGL 的macOS </br> <br> - 使用 Direct3D 10 Shader Model 4 的平台 </br> <br> - 使用 OpenGL 3 GPUs 的平台 </br> | 尽可能默认使用，在质量不满足时再考虑使用其他的格式 |
RGB 24 bit | 没有alpha通道的高质量无压缩 | 3/4 | ★★★★★ | 无需 | 全平台 | 清晰度要求极高 |
RGB Compressed DXT1 | 没有alpha通道的低质量高压缩 | 1/8 | ★★ | 无需 | Windows，Linux，macOS，PS4，XBox One，Android (Nvidia Tegra and Intel Bay Trail)，WebGL | 尽可能默认使用，在质量不满足时再考虑使用其他的格式 |
RGB Compressed ETC | 没有alpha通道的低质量高压缩 | 1/8 | ★★ | 需要（Power Of 2），长宽可不一样 | Android，iOS，tvOS 以及所有支持 OpenGL ES 2.0 的 GPU | 尽可能默认使用，在质量不满足时再考虑使用其他的格式 |
RGB Compressed PVRTC 4 bits | 没有alpha通道的低质量高压缩 | 1/8 | ★★ | 需要（POT），长宽一样 | Android (PowerVR)，iOS，tvOS | 尽可能默认使用，在质量不满足时再考虑使用其他的格式 |
RGB Compressed PVRTC 2 bits | 没有alpha通道的低质量高压缩 | 1/16 | ★ | 需要（POT），长宽一样 | Android (PowerVR)，iOS，tvOS | 尽可能默认使用，在质量不满足时再考虑使用其他的格式 |
RGB Compressed ASTC 8x8 block | 没有alpha通道的低质量高压缩 | 1/16 | ★ | 无需 | tvOS (all)，iOS (A8)，Android (PowerVR 6XT，Mali T600 series，Adreno 400 series，Tegra K1) | 尽可能默认使用，在质量不满足时再考虑使用其他的格式 |
RGB Compressed ASTC 6x6 block | 没有alpha通道的低质量高压缩 | 5/32 | ★★ | 无需 |  tvOS (all)，iOS (A8)，Android (PowerVR 6XT，Mali T600 series，Adreno 400 series，Tegra K1)  | 尽可能默认使用，在质量不满足时再考虑使用其他的格式 |
RGB Compressed ASTC 4x4 block | 没有alpha通道的中质量中压缩 | 1/4 | ★★★ | 无需 |  tvOS (all)，iOS (A8)，Android (PowerVR 6XT，Mali T600 series，Adreno 400 series，Tegra K1)  | 尽可能默认使用，在质量不满足时再考虑使用其他的格式 |
