# Cavium / ThunderX2
- ```armclang++ -Ofast -march=armv8.1-a -mcpu=native -ffast-math -fopenmp```
- ```g++ -Ofast -march=armv8.1-a -mcpu=thunderx2t99 -mtune=thunderx2t99 -fopenmp -funroll-loops```

# Benchmark
## HPL 2.2 with GCC8
- Full-cluster HPL test up to ~ 1 TFlops:
```
$ mpirun -np 384 /pkg/xhpl

================================================================================
N      :    4096     8192    16384    32768    65536   131072
NB     :      64       80
PMAP   : Row-major process mapping
P      :      12       24
Q      :      30       15
PFACT  :    Left    Crout    Right
NBMIN  :       2        4
NDIV   :       2
RFACT  :    Left    Crout    Right
BCAST  :   1ring
DEPTH  :       0
SWAP   : Mix (threshold = 64)
L1     : transposed form
U      : transposed form
EQUIL  : yes
ALIGN  : 8 double precision words
================================================================================
T/V                N    NB     P     Q               Time                 Gflops
--------------------------------------------------------------------------------
WR00R2C2        4096    80    12    30               0.43             1.0627e+02
WR00R2C2        8192    80    12    30               1.34             2.7344e+02
WR00R2C2       16384    80    12    30               5.91             4.9641e+02
WR00R2C2       32768    80    12    30              33.54             6.9930e+02
WR00R2C2       65536    80    12    30             243.22             7.7155e+02
WR00R2C2      131072    80    12    30            1633.52             9.1901e+02
================================================================================
```

# Ref:
- [Best practice of ARM64](https://www.researchgate.net/publication/332190244_Best_Practice_Guide_-_ARM64) by PRACE.
