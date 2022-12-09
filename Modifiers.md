# CatmullClarkModifier

```java
import mesh.Mesh3D;
import mesh.modifier.subdivision.CatmullClarkModifier;

Mesh3D mesh = new CubeCreator().create();
CatmullClarkModifier modifier = new CatmullClarkModifier();
modifier.setSubdivisions(2);
modifier.modify(mesh);
```