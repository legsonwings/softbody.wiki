# Softbody Demo
Demo showcasing simulation and rendering of deformables using free from deformations.
Deformations are based on Free-Form Deformation of Solid Geometric Models[Sederberg 86].

## Highlights
### Bezier Library
The bezier maths namespace has functions to evaluate and operate on bezier curves, surfaces(triangular and tensor), volumes(tensor) of arbitrary degree.
The evaluations use De-Casteljau scheme.
The quadratic volume has SIMD optimized functions for much faster evaluation.

### Fixed Form Deformations
The basic idea behind these deformations is to place the polygons inside a volume(trivariate-bezier) and deform the space rather than the polygons directly.
This turns out to be much simpler as manipulating bezier control points is quite easy. Once the volume is deformed all we have to do is map(evaluate) the ploygon data to new deformed space.
