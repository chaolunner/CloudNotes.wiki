模型空间-世界空间-观察空间-裁剪空间
---

从模型空间到世界空间的变换，叫做**模型变换**。

Unity的Shader中，模型空间的坐标由Renderer直接提供，作为顶点着色器的输入，[语义](https://docs.unity3d.com/Manual/SL-ShaderSemantics.html)为POSITION。如：
```
struct appdata
{
    float4 vertex : POSITION; // 把模型空间下的顶点坐标填充给vertex属性
    float3 normal : NORMAL;      // 把模型空间下的法线方向填充给normal属性
    float4 texcoord : TEXCOORD0; // 把第一套纹理坐标填充给texcoord属性
}
```

我们能看到的渲染图像均是通过摄像机得到的，为了方便后续裁剪、投影等操作，所以在将模型从模型空间变换到世界空间之后，还需要将其转换到观察空间。所谓的观察空间，就是以摄像机位置为原点，摄像机局部坐标轴为坐标轴的坐标系。

从世界空间到观察空间的变换，叫做 **观察变换（视图变换）**h。

坐标转换到观察空间后，由于直接使用摄像机的 **平截头体（Frustums表示一个头部被截取的棱椎,代表了一个可视区域或是一个投影）** 进行裁剪比较复杂（平截头体的边界方程求交困难），所以需要将其转化到裁剪空间。裁剪空间变换的思路是，对平截头体进行缩放，使近裁剪面和远裁剪面变成正方形，使坐标的w分量表示裁剪范围，此时，只需要简单的比较x,y,z和w分量的大小即可。

从观察空间到裁剪空间的变换，叫做**投影变换**。

注意，虽然叫做投影变换，但是投影变换并没有进行真正的投影。

在顶点着色器中，模型、观察、裁剪空间的相关变换矩阵一般为以下几个：

别名|定义|含义
-|-|-
UNITY_MATRIX_M|unity_ObjectToWorld|模型变换矩阵
UNITY_MATRIX_V|unity_MatrixV|视图变换矩阵
UNITY_MATRIX_P|glstate_matrix_projection|投影变换矩阵
UNITY_MATRIX_VP|unity_MatrixVP|视图投影变换矩阵
UNITY_MATRIX_MV|mul(unity_MatrixV, unity_ObjectToWorld)|模型视图变换
UNITY_MATRIX_MVP|mul(unity_MatrixVP, unity_ObjectToWorld)|模型视图投影变换

注意，最新版本中，Unity官方建议将坐标点从模型空间转换到裁剪空间时，应使用UnityObjectToClipPos方法，该方法内部定义为：

`mul(UNITY_MATRIX_VP, mul(unity_ObjectToWorld, float4(pos, 1.0));`

上述方法比起下面的顺序更有效率。

`mul(UNITY_MATRIX_MVP,  appdata.vertex);`

屏幕空间
---

经过裁剪操作之后，我们需要将裁剪空间的坐标投影到屏幕空间。

这里主要分成两个步骤：

- 齐次除法：
  使用xyz分别除以w分量，得到NDC（归一化设备坐标），经过这一步，能够看到的坐标点变成了一个xy边长为1，z为-1到1的立方体。
- 屏幕映射：
  使用NDC坐标和屏幕长宽像素直接映射，得到屏幕空间下的xy坐标。注意，虽然屏幕空间没有深度，但屏幕空间下的坐标仍然保留了z的深度值，可以进行深度检测或其他处理。

  从裁剪空间到屏幕空间由Unity直接进行。这里还要记住，从裁剪空间到屏幕空间，插值是硬件直接进行的。

  之后我们从像素着色器中获得的语义为[system-value semantics](#SV_POSITION)的输入，其坐标基本没有太多用处了。

  如果希望获得此时的屏幕坐标，可以使用VPOS</a>或者WPOS，在Unity中，这两者同义。当然，使用上述语义需要

  `#pragma target 3.0`

  [vpos](#VPOS)中的xy代表屏幕空间中的像素坐标，注意，这里的像素坐标是中心点坐标，不是整数，如屏幕分辨率为400*300，则x的范围为[0.5, 400.5]，y的范围为[0.5, 300.5]。z的范围为[0, 1]，0是近裁剪面，1是远裁剪面。w的范围需要根据摄像机投影类型划分，如果是透视投影，则其范围为[1/near，1/far]，如果是正交投影，则恒为1。

这里还需要注意的是，如果使用[vpos](#VPOS)或者WPOS作为fs（处理像素）的输入，就无法同时使用SV_POSITION作为输入，所以vs（处理顶点）和fs（处理像素）需要写成如下方式：

```
Shader "Unlit/Screen Position"
{
    Properties
    {
        _MainTex ("Texture", 2D) = "white" {}
    }
    SubShader
    {
        Pass
        {
            CGPROGRAM
            #pragma vertex vert
            #pragma fragment frag
            #pragma target 3.0

            // note: no SV_POSITION in this struct
            struct v2f {
                float2 uv : TEXCOORD0;
            };

            v2f vert (
                float4 vertex : POSITION, // vertex position input
                float2 uv : TEXCOORD0, // texture coordinate input
                out float4 outpos : SV_POSITION // clip space position output
                )
            {
                v2f o;
                o.uv = uv;
                outpos = UnityObjectToClipPos(vertex);
                return o;
            }

            sampler2D _MainTex;

            fixed4 frag (v2f i, UNITY_VPOS_TYPE screenPos : VPOS) : SV_Target
            {
                // screenPos.xy will contain pixel integer coordinates.
                // use them to implement a checkerboard pattern that skips rendering
                // 4x4 blocks of pixels

                // checker value will be negative for 4x4 blocks of pixels
                // in a checkerboard pattern
                screenPos.xy = floor(screenPos.xy * 0.25) * 0.5;
                float checker = -frac(screenPos.r + screenPos.g);

                // clip HLSL instruction stops rendering a pixel if value is negative
                clip(checker);

                // for pixels that were kept, read the texture and output it
                fixed4 c = tex2D (_MainTex, i.uv);
                return c;
            }
            ENDCG
        }
    }
}
```

算法图解：

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/checkerboard.png]]

效果图：

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/SemanticsScreenPosition.png]]

备注：

- <a id="sv">sv</a>：

  Direct3D 10定义了一种新的语义类型，叫做系统数值语义（system-value semantics），它们都是以SV_打头。例如POSITION对应SV_POSITION，COLOR对应SV_Target，DEPTH对应SV_Depth（深度）。

- <a id="vpos">vpos</a>：

  屏幕像素坐标，用于片段着色器，需要添加`#pragma target 3.0`编译指令。

  VPOS语义修饰的屏幕坐标变量类型是float4，但是对于Direct3D9确实float2，所以要使用**UNITY_VPOS_TYPE**这个宏来作为screenPos的类型。

视口空间
---

熟悉OpenGL编程的都知道gl接口有一个glViewport，该接口其实就是确定视口空间。视口空间是一个将屏幕坐标对应到(0, 0)到(1, 1)范围内的空间。

如果想得到视口空间坐标，则可以通过下面两种方法。
```
fixed4 frag(float4 sp : VPOS) : SV_Target {
    return fixed(sp.xy/_ScreenParams.xy, 0.0, 1.0);
}
```
屏幕的宽度和高度值存储在变量_ScreenParams中。 该变量在UnityCG.cginc文件中声明。

另一种方法如下：
```
struct vertOut {
    float4 pos : SV_POSITION;
    float4 srcPos : TEXCOORD0;
};

vertOut vert(appdata_base v) {
    vertOut o;
    o.pos = UnityObjectToClipPos(v.vertex);
    o.srcPos = ComputeScreenPos(o.pos);
    return o;
}

fixed4 frag(vertOut i) : SV_Target {
    float2 wcoord = (i.srcPos.xy/i.scrPos.w);
    return fixed4(wcoord, 0.0, 1.0);
}
```
这里，ComputeScreenPos并没有直接进行透视除法，原因是插值是线性的，必须在透视除法之后进行，所以，我们必须在fs（处理像素）中手动进行。

[Shader variants and keywords](https://docs.unity3d.com/Manual/SL-MultipleProgramVariants.html)
---

- 定义：用于预处理指令#pragma multi_compile 或者 #pragma shader_feature 中，通过编译产生不同的Shader Variants。比如：#pragma multi_compile FANCY_STUFF_OFF FANCY_STUFF_ON 预处理指令中，FANCY_STUFF_OFF 和 FANCY_STUFF_ON 就是两个Shader Keywords，在编译后会生成两个Shader Variants。
- 用法：在运行时，从Material关键字（Material.EnableKeyword和DisableKeyword）或全局着色器关键字（Shader.EnableKeyword和DisableKeyword）中选取适当的着色器变体。
- 优点：提升Shader代码的复用性。
- 缺点：过多的关键字组合会导致编译出的过多冗余的Shader Variants，造成编译时间过长，包体过大，加载变慢等问题。

优化Shader加载时间
---

- 使用#pragma shader_feature的着色器，如果所使用的Material都不使用特定的Variant，则它不会包含在构建中。
- 如果场景中没有用到Fog 和 Lighting，则相应的 Shader Variants 不会包含在构建中。
- ShaderVariantCollision是一种资产，包含着着色器列表，以及每个要加载Shader的Pass类型和Shader keywords组合的列表。主要用于提前加载该列表中的shader variants，从而避免在运行时使用到该variant再进行加载造成卡顿。

遮挡透明
---

效果图：

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/occlusion-shader-effect.png]]

当被遮挡时，遮挡部分透明处理，那么需要涉及渲染深度的知识。引擎是如何判断哪个物体在前面哪个物体在后面呢？

- **深度**：每个像素有自己的深度值，离摄像机近的深度小，远的深度大。

- **深度缓冲区**：存储每个像素的深度。

- **颜色缓冲区**：存储每个像素的颜色。

过程：首先比较像素的深度与深度缓冲区同一位置的深度，如果前者大于后者，则未通过深度测试。否则，通过深度测试，将前者写入后者，将该像素的颜色写入到颜色缓冲区。将颜色缓冲区像素颜色显示到屏幕上。

　　通过这个过程即可把深度大的像素剔除掉，将深度小的显示到屏幕上，从而实现物体的前后顺序。



ShaderLab 提供了 **ZWrite** 和 **ZTest** 对应 深度写入 和 深度测试。

- **深度测试**：将像素的深度与深度缓冲的深度进行比较。如果通过了深度测试，就有机会去改写深度缓冲的对应值，否则该像素会被舍弃。

  语法如下：

  ZTest Less | Greater | LEqual | GEqual | Equal | NotEqual | Always

  默认值为LEqual，小于等于。即表示如果像素的深度小于等于深度缓冲的深度，则通过了深度测试。

- **深度写入**：是否要将像素的深度写入到深度缓冲中。前提是通过了深度测试。

  语法如下：

  ZWrite On | Off

  默认值为On，即写入深度缓冲。

那么可以得到一种实现思路，用两个PASS：

- 第一个PASS：ZTest 为 Greater，ZWrite 为 Off，当该像素被遮挡即深度大于深度缓冲区对应位置深度时执行该PASS，那么就可以在该PASS中实现被遮挡像素的效果。

- 第二个PASS：ZTest为LEqual，ZWrite 为 On，这个PASS与上述PASS是互斥的，在这个PASS中实现未被遮挡像素的效果。

设置ZWrite 是为了防止两个PASS都执行，如果第一个PASS的ZWrite为On，某一像素未被遮挡时，执行第一个PASS，将像素深度写入深度缓冲区，然后轮到第二个PASS进行深度测试时也会通过，因为小于等于嘛。

被遮挡像素透明实现用了边缘光使得更炫酷。边缘光公式大概如下：

```
fixed rim = 1 - saturate(dot(worldNormalDir,worldViewDir));
fixed3 finalCol = _RimColor.xyz * pow(rim,_RimPower) * _RimIntensity;
```

通过第一个式子可以得到一个参数rim，顶点法线方向与视角方向契合度越高则rim越小，否则rim越大，即越靠近边缘rim越大。

第二个式子中pow是为了提高边缘光硬度。

**代码**：

```
Shader "Custom/Rim"
{
    Properties
    {
        _MainTex ("Texture", 2D) = "white" {}
        _RimColor("Rim Color",Color)=(1.0,1.0,1.0,1.0) // 边缘光颜色
        _RimPower("Rim Power",Range(0.1,10))=3.0 // Pow参数
        _RimIntensity("Rim Intensity",Range(0,100))=10 // 边缘光强度
    }
    SubShader
    {
        // 当所有不透明物体渲染后开始渲染此物体
        Tags{"Queue"="Geometry+50" "RenderType"="Opaque"}
        LOD 100

        Pass
        {
            Blend SrcAlpha OneMinusSrcAlpha
            Cull Off
            ZWrite Off
            ZTest Greater

            CGPROGRAM
            #pragma vertex vert
            #pragma fragment frag
            #include "UnityCG.cginc"

            fixed4 _RimColor;
            float _RimPower;
            float _RimIntensity;

            struct a2v{
                float4 vertex:POSITION;
                float3 normal:NORMAL;
            };

            struct v2f{
                float4 pos:SV_POSITION;
                float4 worldPos:TEXCOORD0;
                float3 worldNormal:TEXCOORD1;
            };

            v2f vert(a2v v){
                v2f o;
                o.pos=UnityObjectToClipPos(v.vertex);
                o.worldPos=mul(unity_ObjectToWorld,v.vertex);
                o.worldNormal=UnityObjectToWorldNormal(v.normal);
                return o;
            }

            fixed4 frag(v2f i):SV_TARGET{
                fixed3 worldNormalDir=normalize(i.worldNormal);
                fixed3 worldViewDir=normalize(UnityWorldSpaceViewDir(i.worldPos));
                fixed rim=1-saturate(dot(worldNormalDir,worldViewDir));

                fixed3 col=_RimColor.xyz*pow(rim,_RimPower)*_RimIntensity;
                return fixed4(col,0.3);
            }
            ENDCG
        }

        Pass
        {
            Tags{"LightMode"="ForwardBase"}
            ZWrite On
            ZTest LEqual
            CGPROGRAM
            #pragma vertex vert
            #pragma fragment frag
            #include "UnityCG.cginc"
            #include "Lighting.cginc"
            #include "AutoLight.cginc"

            sampler2D _MainTex;
            float4 _MainTex_ST;

            struct a2v{
                float4 vertex:POSITION;
                float2 texcoord:TEXCOORD0;
            };

            struct v2f{
                float4 pos:SV_POSITION;
                float2 uv:TEXCOORD0;
            };

            v2f vert(a2v v){
                v2f o;
                o.pos=UnityObjectToClipPos(v.vertex);
                o.uv=v.texcoord*_MainTex_ST.xy+_MainTex_ST.zw;
                return o;
            }

            fixed4 frag(v2f i):SV_TARGET{
                fixed3 col=tex2D(_MainTex,i.uv).rgb;
                return fixed4(col,1);
            }
            ENDCG
        }
    }
}
```

描边 + 半兰伯特光照
---

效果图：

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/outline-shader-effect.png]]

**代码**：

```
Shader "Custom/Outline"
{
    Properties
    {
        _Diffuse("Diffuse", Color) = (1,1,1,1)
        _MainTex ("Texture", 2D) = "white" {}
        _OutlineColor("Outline Color", Color) = (0,0,0,1)
        _OutlineFactor("Outline Factor", Range(0,1)) = 0.2
    }
    SubShader
    {
        Tags { "RenderType"="Opaque" }
        LOD 100

        // 描边使用两个Pass，第一个pass沿法线挤出一点，只输出描边的颜色
        Pass
        {
            // 剔除正面，只渲染背面，对于大多数模型适用，不过如果需要背面的，就有问题了
            Cull Front
            // 控制深度偏移，描边Pass远离相机一些，防止与正常Pass穿插
            Offset 1,1

            CGPROGRAM
            #pragma vertex vert
            #pragma fragment frag

            #include "UnityCG.cginc"

            fixed4 _OutlineColor;
            float _OutlineFactor;

            struct v2f
            {
                float4 pos : SV_POSITION;
            };

            v2f vert(appdata_full v)
            {
                v2f o;
                // 在顶点着色阶段，每个顶点按照法线的方向偏移一部分，不过这种会造成近大远小的透视问题
                o.pos = UnityObjectToClipPos(v.vertex);
                // 将法线方向转换到视空间
                float3 vnormal = mul((float3x3)UNITY_MATRIX_IT_MV, v.normal);
                // 将视空间法线xy坐标转化到投影空间，只有xy需要，z深度不需要了
                float2 offset = TransformViewToProjection(vnormal.xy);
                // 在最终投影阶段输出进行偏移操作
                o.pos.xy += offset * _OutlineFactor;
                return o;
            }

            fixed4 frag(v2f i) : SV_Target
            {
                // 这个Pass直接输出描边颜色
                return _OutlineColor;
            }
            ENDCG
        }

        Pass
        {
            CGPROGRAM

            // 使用vert函数和frag函数
            #pragma vertex vert
            #pragma fragment frag

            // 引入头文件
            #include "Lighting.cginc"

            // 定义Properties中的变量
            fixed4 _Diffuse;
            sampler2D _MainTex;
            // 使用了TRANSFROM_TEX宏就需要定义XXX_ST
            float4 _MainTex_ST;

            // 定义结构体：顶点着色阶段输出的内容
            struct v2f
            {
                float4 pos : SV_POSITION;
                float3 worldNormal : TEXCOORD0;
                float2 uv : TEXCOORD1;
            };

            // 定义顶点着色，参数直接使用appdata_base（包含position, noramal, texcoord）
            v2f vert(appdata_base v)
            {
                v2f o;
                o.pos = UnityObjectToClipPos(v.vertex);
                // 通过TRANSFORM_TEX宏转化纹理坐标，主要处理了Offset和Tiling的改变，默认时等同于o.uv = v.texcoord.xy;
                o.uv = TRANSFORM_TEX(v.texcoord, _MainTex);
                o.worldNormal = mul(v.normal, (float3x3)unity_WorldToObject);
                return o;
            }

            // 定义片段着色
            fixed4 frag(v2f i) : SV_Target
            {
                // UNITY_LIGHTMODEL_AMBIENT 该变量表示系统的环境光
                fixed3 ambient = UNITY_LIGHTMODEL_AMBIENT.xyz * _Diffuse.xyz;
                // 归一化法线，即使在vert归一化也不行，从vert到frag阶段有差值处理，传入的法线方向并不是顶点着色直接传出的
                fixed3 worldNormal = normalize(i.worldNormal);
                // 把光照方向归一化
                fixed3 worldLightDir = normalize(_WorldSpaceLightPos0.xyz);
                // 根据半兰伯特模型计算像素的光照信息
                fixed3 lambert = 0.5 * dot(worldNormal, worldLightDir) + 0.5;
                // _LightColor0 该变量表示第一个直射光的颜色
                fixed3 diffuse = lambert * _Diffuse.xyz * _LightColor0.xyz + ambient;
                // 进行纹理采样
                fixed4 color = tex2D(_MainTex, i.uv);
                color.rgb = color.rgb* diffuse;
                return fixed4(color);
            }
            ENDCG
        }
    }
    FallBack "Diffuse"
}
```
