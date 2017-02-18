## Downloading GA

    git clone https://github.com/GlobalArrays/ga

Please refer to release pages for specific branches

## Compiling GA

### We recommend using system specific compilation steps available in GA wiki

### General steps are presented below

    cd ga
    mkdir build
    cd build
    ../configure --prefix=$PWD && make -j 4 && make install 