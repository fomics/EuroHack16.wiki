Our application is a set of multi-platform libraries (GridTools, approximately 50K LOC, C++), meant to help the domain scientists implementing numerical algorithms such as finite differences, finite volumes and finite elements on structured grids. It has a backend for CPUs and for Nvidia GPGPUs, and provides a backend-agnostic API for stencil computations. The library is under development and it is planned to be released with an open source licence next year. 

The CUDA backend still misses some funcitonalities and optimizations.
Optimizations missing are e.g. improvement of ILP, use of constant memory cache, implementation of software caches for generic multidimensional arrays.
Functionalities missing are, e.g., the implementation of an efficient CUDA backend for non structured grids (e.g. icosahedral, sphered cube), the extension of the Generic Communication Layer (GCL) to handle halo-exchange between arbitrary multidimensional arrays.


[Rocket Final Presentation](https://github.com/fomics/EuroHack16/blob/master/doc/Rocket_Final.pdf)