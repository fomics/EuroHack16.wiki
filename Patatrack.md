The application is few thousand lines of code. 
It's reconstructing trajectories of particles, helices, produced in a proton-proton collisions in the CMS detector at the LHC (CERN). 
It's written in C++ and CUDA.
At the moment it takes tens of milliseconds on the CPU, the porting to CUDA has already started (the core algorithms are written in CUDA). 
It's open source. 
The size of the community is around 4000 people, and it will accelerate the track reconstruction on the grid for all the users. We just started a CMS@home volunteer computing project, so it may have a larger impact 

[Patatrack Final Presentation](https://github.com/fomics/EuroHack16/blob/master/doc/Patatrack_Final.pdf)