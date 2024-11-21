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

**Call to Action:**

As I continue to explore and develop the library, I'll keep adding resources and explanations to this document. Feel free to contribute if you have any relevant information or suggestions!
