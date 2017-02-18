We recommend using MPI-Multithreaded (MT) port in GA for compilation and evaluation on ALCF Mira System. 

## Compiling GA 

    cd ga
    mkdir build
    cd build
    ../configure --with-mpi-mt --prefix=$PWD && make -j 4 && make install 
