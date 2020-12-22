Rendering with Replaced Shaders
---

有时候有些效果可能会需要让同一个物体在不同的摄像机下呈现出完全不同的效果

这个时候你可以尝试使用 **Camera.RenderWithShader** 或 **Camera.SetReplacementShader**方法

ShaderLab
---

- [着色器变体](https://docs.unity3d.com/Manual/SL-MultipleProgramVariants.html)
    - shader_feature 和 multi_compile 之间的区别：
    
      shader_feature和multi_compile非常的相似，唯一的区别是使用shader_feature的变体如果没有被使用到则不会被加入构建
      
      因此，你应该使用shader_feature如果keywords从材质球设置而来，而从脚本设置而来的keywords更适合用multi_compile
      
      下面是一个使用shader_feature的简单例子：
      
      ```
      Shader "Custom/Example"
      {
          Properties
          {
              // Will set "FANCY_STUFF" shader keyword when set
              [Toggle(FANCY_STUFF)] _Fancy ("Fancy?", Float) = 0
          }
          SubShader
          {
              Tags { "Queue"="Opaque" }
      
              Pass
              {
                  CGPROGRAM
                  #pragma shader_feature FANCY_STUFF
      
                  #include "UnityCG.cginc"
      
                  ...
              }
          }
      }
      ```
      
[预计算实时光照（全局光照）](https://learn.unity.com/tutorial/precomputed-realtime-gi-global-illumination#)
---

- 生成光照贴图

  因为烘培的光照贴图是储存到模型的uv2中的，所以如果你导入的模型并没有分uv2，那么你需要启用**Generate Lightmap UVs**，如下图所示：
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/GenerateLightmapUVs.png]]
  
- 可以通过调节渲染组件上的Scale In Lightmap参数来优化烘培的光照贴图的质量或大小

  [https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/ScaleInLightmap.png]]
  
- 间接光照分辨率，一般建议室内设置在2~3像素，室外则应保持在0.5~1像素，而地形的话则应该在0.1~0.5像素

  [https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/indirect_resolution.jpg]]
  
- 直接光照分辨率，建议是间接光照分辨率的10倍左右
- 环境光遮蔽，在光照效果调试阶段一般建议禁用
- 实时光照，在移动平台不建议开启

烘培光照经验总结
---

- 首选线性空间作为项目的开发环境，Gamma空间适合Opengl3.0之前的项目
- 在线性空间下，Direction light（主光源）白天强度在1.5-1.8之间，夜间月光在0.4-0.7之间
- 在Gamma空间下，Direction light（主光源）白天强度在0.5-1之间，夜间月光在0.2－0.5之间
- 光照的间接光强度不能高过直接光的强度，在线性空间下间接光一般小于1
- 在Englighten渲染模式下，尽可能的降低植被的Cluster Resolution，提高渲染效率
- 静态物体尽可能优化掉不需要烘焙的部分，提高重要物体的Lightmap精度。不参与烘焙的物体使用Light Probe照明
- 优化UV Chart，单个物体UV Chart越少越好
- 优化不同种类的Cluster Resolution，保证不同种类的物体都有合理的计算分辨率
- 混合光照手机平台建议实时阴影距离不超过20米
- 使用Unity提供的Procudral Skybox进行烘焙光照贴图。可以获得更真实的Lightmap
- 不轻易的调整Unity的Albedo boost和Indirect intensity参数。尽可能的保证Albedo boost=1, indirect intensity=1

烘培光照参考文章
---

- [Unity的光照烘焙技术（上）](https://connect.unity.com/p/unityde-guang-zhao-hong-bei-ji-zhu-shang)
- [Unity的光照烘焙技术（下）](https://connect.unity.com/p/unityde-guang-zhao-hong-bei-ji-zhu-xia)
- [光照探针](https://connect.unity.com/p/guang-zhao-tan-zhen)
- [使用光照探针实现静态光照](https://connect.unity.com/p/guang-zhao-tan-zhen-de-jing-tai-guang-zhao)