We recommend using MPI-Two Sided (TS) port in GA for compilation and evaluation on Linux/MacOS systems. 

## Compiling GA 

    cd ga
    mkdir build
    cd build
    ../configure --with-mpi-ts --prefix=$PWD && make -j 4 && make install 
