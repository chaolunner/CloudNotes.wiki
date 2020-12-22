- [技术文档](https://github.com/chaolunner/CloudNotes/wiki/Documents/easy_decal_doc.pdf)
- 踩过的坑1：为什么Box模式无法正常工作？

  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/box-projector-problem.png]]
  
  解决方案：因为Box模式需要获取模型的切线方向，所以模型必须是可读可写的而且游戏对象必须带有碰撞（Collider）和渲染（MeshRenderer）组件
  
  [[https://github.com/chaolunner/CloudNotes/wiki/Images/Experience/box-projector-mesh-read-write-enabled.png]]