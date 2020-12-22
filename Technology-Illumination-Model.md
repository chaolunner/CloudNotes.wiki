标准光照模型
---
光照模型有不同种类，而游戏引擎中往往只使用一个光照模型，我们称之为标准光照模型。一般光照模型会包含以下几个要素：

- 自发光（Emission）：用于描述当给定一个方向时，一个表面本身会向该方向发射多少辐射量。
- 环境光（Ambient）：在现实世界中无论多么黑暗，世界都会有一些光亮（月光、远处的光）在照亮物体，环境光就是用于模拟无论什么情况都会给物体颜色的这种情况。
- 漫反射（Diffuse）：模拟一个发光物体对物体的方向性影响，面向光的一面会比另一面更亮。
- 高光反射（Specular）：模拟有光泽物体表面上的亮点，其颜色更倾向于光的颜色而不是物体表面的颜色。

标准光照模型只关心直接光照，下面说一下标准光照模型的历史。

Lambert模型
---
Lambert是理想的漫反射模型，他表现的材质较为均匀，不能反映粗糙度带来的变化。

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/diffuse.png]]

同等数量的光照射的面积越小，单位表面积收到的光的能量越多，这个原则也构成了Lambert定律：

`Lambert定律：反射光照的强度与表面法线和光源方向夹角的余弦值成正比`

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/lambert-model.png]]

因此Lambert对应的公式为：

`Diffuse = LC * MD * max(0, dot(N, L))`

其中LC(Light Color)是光照颜色和强度，MD(Material Diffuse)是材质的漫反射颜色,N(Normal)是表面法线向量，L(Light)是光源的单位矢量。max函数是为了防止法线和光源点乘结果为负，可防止物体被后面的光照照亮。

max也可以用saturate代替，saturate可以理解为Mathf.Clamp01()，即只返回0~1。

Phong（冯氏光照模型）(1975)
---

冯氏光照模型引入了高光来增强渲染真实感，从下图可以看到，他引入了观察者视角这一参数，反射向量R与视角向量V的夹角决定了高光的强度。

`Phong = Ambient（环境光）+ Diffuse（漫反射） + Specular（高光）`

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/phong.png]]

从上图可以看到，Phong氏光照模型由三个部分组成：环境光、漫反射、高光反射。其中的Diffuse在上面已经讲过了，而Specular（高光反射）则是一个与用户视线相关的值，通过反射光线的向量与视线方向的点积来影响高光的值，如果反射光线与视线方向的夹角越小，则高光的作用越大。同时还加入了一个发光值（Shiness），来控制高光扩散程度。下面是Phong模型的数学展示图。

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/phong-model.png]]

计算高光反射需要知道表面法线、视角方向、光源方向、反射方向，其中反射方向可以通过其他三个向量计算得到。计算公式如下：

`R = 2 * dot(N,L) * N - L`

其中N(Normal)是表面法线向量，L(Light)是光源的单位矢量，dot(N,L)是光源在法线上投影的长度的乘积。

`Specular = LC * MS * pow(max(0, dot(V, R)), MG)`

其中LC(Light Color)是光照颜色和强度，MS(Material Spscular)是材质的高光反射颜色，V(View)是视角方向，R(Reflect)是反射方向，MG(Material Gloss)是材质的反光度(Shininess)。同样，这里也要防止dot(V, R)的结果为负。

下面看下不同的反光度(Shininess)对Phong的影响，可以看到反光度越大，散射得越少，高光点越小。

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/phong-shininess.png]]

Phong模型是在片段着色器中实现的，而在早期的光照着色器中，开发者在顶点着色器中实现冯氏光照，这种模型叫Gouraud 高洛德光照模型（即逐顶点光照模型），下面是这两者的区别。

- Phong模型：在片段着色器中实现，效果好，效率相对低。
- Gouraud模型：在顶点着色器中实现，效果差，效率相对高。

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/gouraud.png]]

Blinn-Phong(1977)
---

Phong模型效果不错，性能也较高，但是，如果光源在靠近视野的位置的话就会出现反射向量与视线向量的夹角大于90度，从上面的Specular公式可以知道，Phong模型不允许两向量的点积值小于0，也就是不允许他们的夹角大于90度。

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/blinn-phong-1.png]]

上面这种情况会导致镜面区域边缘迅速减弱并截止，如下图远处的暗处：

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/blinn-phong-2.png]]

1977年James F. Blinn引入了Blinn-Phong着色，它扩展了我们目前所使用的Phong着色。Blinn-Phong模型很大程度上和Phong是相似的，不过它稍微改进了Phong模型，使之能够克服我们所讨论到的问题。

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/blinn-phong-3.png]]

Blinn-Phong中引入了半程向量这一概念，半程向量h是视线向量与光线方向向量的和归一化后的结果，将这个值与表面法线进行点乘得到结果。

`H = normalize(L + V)`

`Specular = LC * MS * pow(max(0, dot(N, H)), MG)`

在摄像机和光源距离物体足够远的情况下，Blinn-Phong模型会快于Phong模型，因为H将是一个常量。当V或者L不是定值的时候，Phong模型反而会更快一点。

引入半程向量来计算镜面反射后，我们再也不会遇到Phong着色的截止问题了，下面是对比图：

[[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/blinn-phong-4.png]]

可以看到截止的问题已经消失了，整个过渡更加的真实。
