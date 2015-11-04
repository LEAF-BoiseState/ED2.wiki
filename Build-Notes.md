The HDF5 targets need to be set in the appropriate include.mk.opt.*.  For Ubuntu, `sudo apt-get install libhdf5-openmpi-dev`, and set the HDF5 stuff to:

    HDF5_HOME=/usr
    HDF5_LIBS=${HDF5_HOME}/lib/x86_64-linux-gnu/libhdf5_fortran.a \
    ${HDF5_HOME}/lib/x86_64-linux-gnu/libhdf5.a \
    ${HDF5_HOME}/lib/x86_64-linux-gnu/libhdf5_hl.a -lz

On R1, load the appropriate modules:

    [kshannon@r1 ~]$ module load hdf5_18/1.8.14 
    [kshannon@r1 ~]$ echo $HDF5 <tab>
    $HDF5DIR      $HDF5INCLUDE  $HDF5LIB

and use the appropriate environment variables in the mk.opt file.  For both systems, I used `ED/build/bin/include.mk.opt.gfortran`.  I edited the file to produce debug binaries (`-O0`) and had to add the flag `-ffree-line-length-none` to compile.



