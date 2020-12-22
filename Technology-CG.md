图形学
---

OpenGL
---

- 流程

  | 步骤 | 介绍 | 参考图 |
  |-|-|-|
  | VBO/VAO （顶点缓冲区对象或顶点数组对象） | 是CPU提供给GPU的顶点信息，包括了顶点的位置、颜色（只是顶点的颜色，和纹理的颜色无关）、纹理坐标（即UV，用于纹理贴图）。 | [VBO/VAO 详解](#vbo) |
  | VertexShader（顶点着色器） | 顶点着色器是处理VBO/VAO提供的顶点信息的程序。VBO/VAO提供的每个顶点都执行一遍顶点着色器。Uniforms（一种变量类型）在每个顶点保持一致，Attribute每个顶点都不同（可以理解为输入顶点属性）。执行一次VertexShader输出一个Varying和gl_positon。 |   [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/opengl-vertex-shader.png]] |
  | PrimitiveAssembly（图元装配） | 图元（prmitive）是三角形、直线或者点精灵等几何对象。这个阶段，把顶点着色器输出的顶点组合成图元。 | [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/opengl-principle-reference.png]] |
  | Rasterization（光栅化） | 光栅化是将图元转化为一组二维片段的过程，然后，这些片段由片段着色器处理（片段着色器的输入）。这些二维片段代表着可在屏幕上绘制的像素。用于从分配给每个图元顶点的顶点着色器输出生成每个片段值的机制称作插值（Interpolation）。这就解释了从CPU提供的分散的顶点信息是如何变成屏幕上密集的像素的，图元装配后，顶点可以理解成变为图形，光栅化时可以根据图形的形状，插值出那个图形区域的像素（纹理坐标v_texCoord、颜色等信息）。注意，此时的像素并不是屏幕上的像素，是不带有颜色的。 | 可参考上图 |
  | FragmentShader（片段着色器） | 片段着色器为片段（像素）上的操作实现了通用的可编程方法，光栅化输出的每个片段都执行一遍片段着色器，对光栅化阶段生成每个片段执行这个着色器，生成一个或多个（多重渲染）颜色值作为输出。 | [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/opengl-fragment-shader.png]] |
  | Per-Fragment Operations（逐片段操作） | 在片段数据存储到帧缓冲区之前， 将要执行一系列的操作。这些操作可能会修改甚至丢弃这些片断（所有这些操作都是可选的）。如果一个片断无法通过一个启用的测试，它的连续处理过程可能会被中断。最后，经过完整处理的片断就被绘制到适当的缓冲区，最终成为一个像素并到达它的终点。 | [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/opengl-per-fragment-operations.png]] |

- <a id="vbo">VBO/VAO</a> （顶点缓冲区对象或顶点数组对象）

  | 步骤 | 介绍 | 参考图 |
  |-|-|-|
  | 模型顶点构建 | 模型顶点都是相对模型自己的坐标构建的，即物体坐标。只能表达模型的形状，无法得到它的位置和姿态，这就必须引入世界坐标。 | [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/opengl-vbo-vao-1.png]] |
  | 变换到世界坐标 | 世界坐标表达一个更大的坐标域，模型的每个顶点都可以由世界坐标表达出来，由物体坐标到世界坐标，需乘以一个世界矩阵，这样就得到了相对世界坐标的模型。 | [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/opengl-vbo-vao-2.png]] |
  | 世界坐标变换相机坐标 | 世界坐标变换相机坐标，由物体坐标到世界坐标，需乘以一个观察矩阵，这样就得到了相对于相机坐标的模型。 | [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/opengl-vbo-vao-3.png]] |
  | 相机坐标变换屏幕坐标1 | 相机坐标变换屏幕坐标。任何三维模式都是以二维形式（屏幕）显示的。所以三维模型通常要转化为二维。首先要以相机为原点构建视锥体。 | [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/opengl-vbo-vao-4.png]] |
  | 相机坐标变换屏幕坐标2 | 接下来模型的三维坐标就要变换到二维坐标了，需乘以透视矩阵，最终得到一个投影于视锥体近平面的二维模型。 | [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/opengl-vbo-vao-5.png]] |

- Per-Fragment Operations（逐片段操作）

  | 步骤 | 介绍 | 参考图 |
  |-|-|-|
  | PixelOwnerShipTest（像素归属测试） | 这个用来确定帧缓冲区中位置（x，y）的像素是不是归当前上下文所有。例如，如果一个显示帧缓冲区窗口被另一个窗口所遮蔽，则窗口系统可以确定被遮蔽的像素不属于此opengl的上下文，从而不显示这些像素。 | |
  | ScissorTest（剪裁测试） | 如果该片段位于剪裁区域外，则被抛弃。 | |
  | StencilTest （模板测试） and DepthTest（深度测试） | 模板缓冲一般为8位的，存贮整数，最大值为255。在使用的过程中步骤一般是，开启模板缓冲，绘制一个物体作为我们的模板，这个过程实际上就是写入模板缓冲的过程。接着我们利用模板缓冲中的值决定是丢弃还是保留后续绘图中的片段。<br> </br> <br> 深度测试，若片段着色器返回的深度小于缓冲区中的深度，则舍弃。</br> | [[https://github.com/chaolunner/CloudNotes/wiki/Images/Technology/stencil-buffer.png]] |
  | Blending（混合） | 将新生成的片段颜色值与保存在帧缓冲区的颜色值组合起来，产生新的RGBA。 | |
  | Dithering（抖动） | 抖动是一种有意应用的噪声形式，用于随机化量化误差，防止图像中出现色带等大规模图案。抖动通常用于处理数字音频和视频数据，通常是将音频刻录到CD的最后步骤。<br> </br> <br> 抖动的一个常见用途是将灰度图转为黑白图像，以便新图像中黑点的密度接近原始图像中的平均灰度。</br> | [Dither Wikipedia](https://en.wikipedia.org/wiki/Dither) |
