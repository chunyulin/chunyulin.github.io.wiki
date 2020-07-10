# Overview
* Login Node : Fujitsu PRIMERGY server
* Compute node : "FX1000" 48 nodes
* CPU : A64FX, 2.2 GHz, 48+2 assistance cores, MEMORY : 32 GB
* OS : RHEL 8.0 for compute nodes, RHEL7 for login node [[Official info]](https://postk-web.r-ccs.riken.jp/spec.html#SystemConfiguration)
* File Server (FEFS) : Fujitsu PRIMERGY server-based file server
* VPN device : FortiGate 
* Compilers: fcc(px), C++ FCC(px), frt(px)
* Batch: q48node, max 3 hours @ 48 nodes, default 10 mins
* Batch op: `pjstat -A`, `pjsub run.sh`, `pjdel <jid>`
* 100GB quota for home + work.

# Submission script:
```
#!/bin/bash
#PJM -L "rscunit= rscunit_ft01"
#PJM -L "rscgrp=q48node" # Queue name
#PJM -L "elapse=600"     # Time in seconds
#PJM -L "node=4"         # Number of nodes (up to 48)

export BASEDIR=/opt/FJSVxtclanga/tcsds-1.2.25
export TCS=${BASEDIR}/bin
export PATH=$TCS:$PATH
export LD_LIBRARY_PATH=${BASEDIR}/lib64:$LD_LIBRARY_PATH
cd ${PJM_O_WORKDIR}
# Change directory to t he working directory
hostname
mpiexec ./a.out
```



# Compile scripts:
## Install CMAKE
Compiled with default compiler on FX1000: `./bootstrap --prefix=${HOME}/local/cmake; make`

## Install Dendro-5
```
~/local/cmake/bin/cmake  ../   \
          -DCMAKE_C_COMPILER=fccpx   -DCMAKE_CXX_COMPILER=FCCpx   -DCMAKE_Fortran_COMPILER=frtpx \
          -DMPI_C_COMPILER=mpifccpx  -DMPI_CXX_COMPILER=mpiFCCpx  -DMPI_Fortran_COMPILER=mpifrtpx \
          -DMPI_fjstring_internal_LIBRARY=/opt/FJSVxtclanga/tcsds-1.2.25/lib64/libfjstring_internal.so \
          -DDENDRO_VTK_ZLIB_COMPRES=ON -DNUM_NPES_THRESHOLD=2   \
          -DENABLE_DENDRO_PROFILE_COUNTERS=ON -DALLTOALL_SPARSE=ON -DRUN_WEAK_SCALING=ON \
          -DNLSM_NONLINEAR=ON    -DUSE_64BIT_INDICES=ON \
          -DRK_SOLVER_OVERLAP_COMM_AND_COMP=ON \
          -DCMAKE_CXX_FLAGS="-O3 -DNLSM_PROFILE_HUMAN_READABLE  -U__SIZEOF_INT128__" \
          -DWITH_BLAS_LAPACK=ON \
          -DLAPACK_LIBRARIES="-L/opt/FJSVxtclanga/tcsds-1.2.25/lib64 -lfjlapack_ilp64 -lfj90f -lfj90i -lfjsrcinfo" \
          -DBLAS_LIBRARIES="-lfj90f"
```

To install on our ARM cluster, use
```
cmake ../ \
          -DCMAKE_C_COMPILER=gcc   -DCMAKE_CXX_COMPILER=g++   -DCMAKE_Fortran_COMPILER=gfortran   \
          -DMPI_C_COMPILER=mpicc   -DMPI_CXX_COMPILER=mpicxx  -DMPI_Fortran_COMPILER=mpif90       \
          -DDENDRO_VTK_ZLIB_COMPRES=ON -DNUM_NPES_THRESHOLD=2   \
          -DENABLE_DENDRO_PROFILE_COUNTERS=ON -DALLTOALL_SPARSE=ON -DRUN_WEAK_SCALING=ON \
          -DNLSM_NONLINEAR=ON    -DUSE_64BIT_INDICES=ON    \
          -DRK_SOLVER_OVERLAP_COMM_AND_COMP=ON \
          -DCMAKE_CXX_FLAGS="-O3 -DNLSM_PROFILE_HUMAN_READABLE  -U__SIZEOF_INT128__" \
          -DWITH_BLAS_LAPACK=ON
```

Note on FX1000:
* Modified `__int128` to `long long` as the `fcc` compiler does not support it.
* Use `FJLAPACK` on system: `fccpx blas_example.c -L/opt/FJSVxtclanga/tcsds-1.2.25/lib64 -lfjlapack -lfj90f -lfj90i -lfjsrcinfo`
* Care about the blas function: `DSYEV(...work...)` vs `DSYEV(...work[0]...)`

## Install FFTW
```
CONFIG="--enable-shared --enable-threads --enable-openmp --host=aarch64-unknown-linux-gnu"
export CC=fccpx
export F77=frtpx
export MPICC=mpifccpx

./configure --prefix=${HOME}/local  ${CONFIG}
make -j8; make install

make clean
./configure --prefix=${HOME}/local --enable-float ${CONFIG}
make -j8; make install
```

## OpenBLAS
Submit compilation to worker nodes, and modify `-march=armv8.2-a` in `Makefile.arm64`
```
make -j8 CC=fcc FC=frt TARGET=ARMV8
make PREFIX=${HOME}/local  install
```

## PAPI
```
CC=fccpx F77=frtpx ./configure --prefix=${HOME}/local --with-ffsll -with-walltimer=cycle -with-tls=__thread  --with-CPU=arm64 --with-virtualtimer=perfctr --host=aarch64-unknown-linux
```

## Some FX1000 Build-in libraries:
* PAPI: `/opt/FJSVxos/devkit/aarch64/rfs/usr/{lib64, inculde}
* BLAS/Lapack: `/opt/FJSVxtclanga/tcsds-1.2.25/(lib64,include}`, `-lfjlapack(sve) -lfjscalapack -lfjomp`