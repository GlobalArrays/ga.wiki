We recommend using MPI-Progress Ranks (PR) port for compilation and evaluation on NERSC Cori KNL

## Compiling GA

    cd ga
    mkdir build
    cd build
    ../configure --with-mpi-pr --prefix=$PWD && make -j 4 && make install 