We recommend using MPI-Progress Ranks (PR) port in GA for compilation and evaluation on NERSC Cori KNL system. 

## Compiling GA on NERSC Cori

    cd ga
    mkdir build
    cd build
    ../configure --with-mpi-pr --prefix=$PWD && make -j 4 && make install 

## Suggested Performance Optimizations

Disabling the following environment variable establishes connections statically.

    export MPICH_GNI_DYNAMIC_CONN=disabled