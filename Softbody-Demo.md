This is a demo showcasing simulation and rendering of deformables using free from deformations.
Deformations are based on "Free-Form Deformation of Solid Geometric Models[Sederberg 86]".

It uses DirectX12 mesh shaders along with C++20 and AVX2 intrinsics so it should be compiled using /arch:AVX2.
I have attemped to use C++20 modules in the project though at the time, IDE support for modules was minimal which made it quite unappealing to convert the rest of the code to modules.

Note : This project was primarily a learning exercise things are as simple as possible and any optimizations that would significantly complicate things have been avoided. The gfx "module" in particular could use a lot of memory optimizations.

![](https://github.com/legsonwings/softbody/blob/main/bezballs.PNG)

## Content
### Bezier Library
The bezier maths namespace has functions to evaluate and operate on bezier curves, surfaces(triangular and tensor), volumes(tensor) of arbitrary degree.
The evaluations use De-Casteljau scheme.
The quadratic volume has SIMD optimized functions for much faster evaluation.

### Geometry algorithms
In addition to bezier there are some geometry classes with algorithms such as intersection tests(line, triangles), bounding box tests, barycentric computation, triangulations(cube, sphere) etc

### Fixed Form Deformations(FFD)
The basic idea behind these deformations is to place the polygons inside a volume(trivariate-bezier) and deform the space rather than the polygons directly.
This turns out to be much simpler as manipulating bezier control points is quite easy. Once the volume is deformed all we have to do is map(evaluate) the ploygon data to new deformed space. 

### Collisions
All of the polygons are triangulated spheres. Collision involves testing the bounding boxes followed by testing triangle bounds and finally doing tri-tri intersections. A complete solution to tri-tri intersection is found and the resulting line segments clustered to form multiple contact points shared by two ffd objects. After this all we have to do is apply impulse at the control points based on the contacts. Impulse is also applied to the whole object. Control points are connected to the center using springs so they will settle at rest position eventually.

## References

"Free-Form Deformation of Solid Geometric Models" [Sederberg 86]

Curves and Surfaces for CAGD: A Practical Guide [Gerald Farin]

https://www.ryanjuckett.com/damped-springs/