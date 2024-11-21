# Learning Journey - Building a Knowledge Base for My 3D Library

While working on the library project, I didn't document my learning process as comprehensively as I had initially planned. This means I missed out on building a robust knowledge base that could have been valuable for future reference.

To address this, I'm creating this document to compile my primary learning resources and gradually construct a knowledge base specifically for my 3D library. It will serve as a central hub for understanding the key concepts and functionalities within the library.

**Core Concepts and Resources**

## Subdivision Surfaces: 

Understanding the principles of subdivision surfaces is crucial for creating smooth, organic shapes. 

**Subdivision Surfaces (Part 1 & 2):**

* [Subdivision Surfaces Part 1](https://www.youtube.com/watch?v=9uscFr2Hht0&t=443s)
* [Subdivision Surfaces Part 2](https://www.youtube.com/watch?v=THiF7-QxKXk)
* (These resources provide an in-depth explanation of subdivision surfaces, a fundamental technique used in many 3D modeling applications.)

https://de.wikipedia.org/wiki/Catmull%E2%80%93Clark_Subdivision_Surface

https://en.wikipedia.org/wiki/Doo%E2%80%93Sabin_subdivision_surface

## Polyhedral Geometry:

**Platonic Solids:** These regular polyhedra form the basis for many 3D models, including the icosahedron, which is often used as a starting point for spherical meshes.

https://en.wikipedia.org/wiki/Platonic_solid

**Archimedean Solids:** Understanding these semi-regular polyhedra can help in creating complex shapes with uniform edge lengths.

https://en.wikipedia.org/wiki/Archimedean_solid

**Catalan Solids:** These dual polyhedra of Archimedean solids offer unique geometric properties that can be exploited in 3D modeling.

https://en.wikipedia.org/wiki/Catalan_solid

**Conway Polyhedron Notation:** This notation system provides a concise way to describe complex polyhedra and can be used to generate various shapes.

https://en.wikipedia.org/wiki/Conway_polyhedron_notation

related to: ```mesh.conway```

**Dual Polyhedron:** 

https://en.wikipedia.org/wiki/Dual_polyhedron

https://mathworld.wolfram.com/DualPolyhedron.html

related to: ```mesh.creator.special.DualCreator```

**Antiprism:**

https://en.wikipedia.org/wiki/Antiprism

https://mathworld.wolfram.com/Antiprism.html

related to: ```mesh.creator.special.AntiprismCreator```

## Specific Implementations:

* **Ported Cube:** 

[https://www.youtube.com/playlist?list=PL3Aot9dMXzXZ21MXAzvirExu0sfsWWSHT](https://www.google.com/url?sa=E&source=gmail&q=https://www.youtube.com/playlist?list=PL3Aot9dMXzXZ21MXAzvirExu0sfsWWSHT)

## Surfaces

**Möbius Strip:**

https://en.wikipedia.org/wiki/M%C3%B6bius_strip

## Blender Adaptions

The functionality included within ```.mesh.creator.beam.*``` was heavily inspired by the "Add Mesh: Extra Objects" addon in Blender. By analyzing the behavior and implementation of the beam creation tool within this addon, I was able to port and adapt the core concepts to the MeshCreator concept. This approach allowed me to create a similar, yet integrated, beam creation tool within my library.

https://docs.blender.org/manual/en/4.1//addons/add_mesh/mesh_extra_objects.html

## Wavefront OBJ

https://en.wikipedia.org/wiki/Wavefront_.obj_file

**Call to Action:**

As I continue to explore and develop the library, I'll keep adding resources and explanations to this document. Feel free to contribute if you have any relevant information or suggestions!

## Knowledge for future features

**MTL File Format Specification**

An MTL file, or Material Template Library file, is a text-based file format used to define the material properties of 3D objects. It's often used in conjunction with the OBJ file format, which defines the geometry of the object.

**Basic Structure:**

An MTL file consists of a series of keywords and values, defining properties like color, texture maps, and illumination models. Here's a breakdown of the common keywords:

```
newmtl material_name
    Ka r g b  # Ambient color
    Kd r g b  # Diffuse color
    Ks r g b  # Specular color
    Ns  n     # Specular exponent
    Tr  f     # Transparency
    illum  i  # Illumination model
    map_Ka file_name  # Ambient texture map
    map_Kd file_name  # Diffuse texture map
    map_Ks file_name  # Specular texture map
    map_Ns file_name  # Specular exponent map
    map_d file_name  # Alpha map
```

**Explanation of Keywords:**
* **newmtl material_name:** Defines a new material with the specified name.
* **Ka r g b:** Sets the ambient color of the material.
* **Kd r g b:** Sets the diffuse color of the material.
* **Ks r g b:** Sets the specular color of the material.
* **Ns n:** Sets the specular exponent, which controls the shininess of the material.
* **Tr f:** Sets the transparency of the material.
* **illum i:** Sets the illumination model, which determines how light interacts with the material. Common values are 1 (diffuse) and 2 (specular).
* **map_Ka, map_Kd, map_Ks, map_Ns, map_d:** Specifies the file paths for texture maps that modify the corresponding material properties.

**Additional Notes:**
* Comments: Lines beginning with # are treated as comments.
* Whitespace: Whitespace (spaces and tabs) is used to separate keywords and values.
* File Paths: Texture file paths can be relative or absolute.
* Material Libraries: Multiple materials can be defined within a single MTL file.

https://en.wikipedia.org/wiki/Wavefront_.obj_file#Material_template_library
