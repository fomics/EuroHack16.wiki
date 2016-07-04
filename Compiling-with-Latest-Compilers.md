## Compiling with PGI 16.7

There is a prerelease 16.7 compiler installed on Piz Daint and available for your use, in /scratch/daint/hck39/pgi.  You can use this directly by adding /scratch/daint/hck39/pgi/linux86-64/16.7/bin to your $PATH.  Alternatively, see below.

### Module command

The default programming environment on Piz Daint uses the Cray compilers.  To use PGI, you need to unload the Cray environment and load the PGI one: 
`module unload PrgEnv-cray
module load PrgEnv-pgi`
To use
If you use the module command, as is typical, 
