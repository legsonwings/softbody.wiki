## Documentation

### beziermaths
Bezier maths has structures for curve, surfaces and volume. These are minimal in nature and only store control nets.

_decasteljau_  
This class contains functions that can be used to subdivide a bezier geometry. This is used by evaluations of beziers of arbitrary degree, though these evaluations can be optimized if degree is fixed.

_evaluate_  
evaluate family of functions use decasteljau for the most part to evaluate points and normals at parametric coordinates.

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
