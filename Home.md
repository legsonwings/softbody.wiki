# Softbody Demo
This is a demo showcasing simulation and rendering of deformables using free from deformations.
Deformations are based on "Free-Form Deformation of Solid Geometric Models[Sederberg 86]".

It uses DirectX12 mesh shaders along with C++20 and AVX2 intrinsics so it should be compiled using /arch:AVX2.
I have attemped to use C++20 modules in the project though at the time, IDE support for modules was minimal which made it quite unappealing to convert the rest of the code to modules.

Note : One of the main goal is to keep things as simple as possible and avoid any optimizations that would significantly complicate things including storing indices instead of duplicate vertexes. The gfx "module" could use a lot of memory optimizations as lot of data is being sent to the GPU every frame.

![](https://github.com/legsonwings/softbody/blob/main/bezballs.PNG)

## Highlights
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

## Documentation

### beziermaths
Bezier maths has structures for curve, surfaces and volume. These are minimal in nature and only store control nets.

_decasteljau_  
This class contains functions that can be used to subdivide a bezier geometry. This is used by evaluations of beziers of arbitrary degree, though these evaluations can be optimized if degree is fixed.

_evaluate_  
evaluate family of functions use decasteljau for the most part to evaluate points and normals at a parametric coordinate.

_degree elevation_  
The function elevate can be used to elevate the degree of a given triangular patch. Elevation functions for other constructs should be straightforward to implement.

### stdx  
stdx is a namespace containing useful functions that could have been a part of a general language utility library.

_join_  
Join is a class that allows iteration of a sequence of containers storing heterogenous types using a base pointer. This is handy with range based loops because of its much nicer syntax to avoid code duplication.

_triidx and hypercubeidx_  
triidx represents a index into a triangular array and hypercubeidx represents index into a n-d array(square). Hypercube index can represent arbitrary dimensions and degree.

_ext_  
ext allows extension of objects. It stores two objects of specified types.
The base object can be used/accessed more naturally than with a std::pair, which makes this a convenient option in some cases.
