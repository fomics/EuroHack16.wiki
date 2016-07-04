## Compiling with PGI 16.7

There is a prerelease 16.7 compiler installed on Piz Daint and available for your use, in `/scratch/daint/hck39/pgi.`  You can use this directly by adding `/scratch/daint/hck39/pgi/linux86-64/16.7/bin` to your $PATH and `/scratch/daint/hck39/pgi/linux86-64/16.7/lib` to your $LD_LIBRARY_PATH.  Alternatively, see below.

### Module command

The default programming environment on Piz Daint uses the Cray compilers.  To use PGI, you need to unload the Cray environment and load the PGI one: 

    module switch PrgEnv-cray PrgEnv-pgi
    module switch pgi pgi/16.3.0

To use the latest 16.7 prerelease PGI compiler, you need to do two things.  First, copy the `.mypgirc` file from `/home/hck39/.mypgirc` to your home `/users/hcknn/` directory.  This is a text file that creates a new flag, -VV, to allow you to use the 16.7 compiler version within the Cray build environment.  Second, add the new license file to the head of the license file search list:

    export PGROUPD_LICENSE_FILE=/scratch/daint/hck39/pgi/license.dat:/opt/pgi/license.dat

Then you can use `pgf90 -VV16.7` or the Cray command `ftn -VV16.7` to use the new version.

Another method is to make the 16.7 version the default.  In the `/users/hck39` directory, I created a script `pgisetup.sh` that does the following setup steps; feel free to copy this, executing with `. pgisetup.sh` in your bash shell.

   * switches PrgEnv-cray with PrgEnv-pgi
   * changes the default PGI version to 16.3
   * explicitly changes the environment variables PGI, PGI_VERSION, PATH and LD_LIBRARY_PATH to use the PGI 16.7 versions.

After this, you can use pgcc, pgc++, pgf90 or ftn to get to the 16.7 versions.
