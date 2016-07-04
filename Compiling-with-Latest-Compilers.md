## Compiling with PGI 16.7

There is a prerelease 16.7 compiler installed on Piz Daint and available for your use, in `/scratch/daint/hck39/pgi.`  You can use this directly by adding `/scratch/daint/hck39/pgi/linux86-64/16.7/bin` to your $PATH.  Alternatively, see below.

### Module command

The default programming environment on Piz Daint uses the Cray compilers.  To use PGI, you need to unload the Cray environment and load the PGI one: 

    module unload PrgEnv-cray
    module load PrgEnv-pgi

To use the latest PGI compiler, you need to do two things.  First, copy the `.mypgirc` file from `/home/hck39/.mypgirc` to your home `/users/hcknn/` directory.  This is a text file that creates a new flag, -VV, to allow you to use the 16.7 compiler version within the Cray build environment.  Second, add the new license file to the head of the license file search list:

    export PGROUPD_LICENSE_FILE=/scratch/daint/hck39/pgi/license.dat:/opt/pgi/license.dat

In my directory, I created a script `pgisetup.sh` that does the module unload, module load and export commands.
If you use the module command, as is typical, 
