怎么确定一个物体在视野中
---

- 使用渲染组件的**Renderer.isVisible**参数
- 或者使用如下方式：
  ```
  public bool I_Can_See(GameObject go)
  {
      Plane[] planes = GeometryUtility.CalculateFrustumPlanes(Camera.main);
      Collider col = go.GetComponent<Collider>();
  
      if (GeometryUtility.TestPlanesAABB(planes, col.bounds))
      {
  　　　     return true;
      }
  　　 else
      {
  　　　     return false;
      }
  }
  ```