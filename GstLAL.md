This is my note of building GstLAL in an aarch64 machine. It is similar but slightly more complex than on a usual x86 machine, as some default package on aarch64 OS is not new or missing and has to be built by ourselves.

Env: CentOS7 + gcc 4.8.5 + python 2.7.18.

The installation sequence are:
- metaio libframe gsl hdf5
- python
  - python-ligo-lw
  - LDAS_framecpp
  - gstreamer + plugins
  - lalsuite
       - gstlal



# Install Python-2
```
CC=icc  \
    ./configure --prefix=${HOME}/pkg/Python/2.7.18 --enable-optimizations --with-ensurepip --enable-shared \
    --with-icc --with-cxx-main=icpc --with-threads --enable-unicode=ucs4
make; make install
```

# Install Boost
```
./bootstrap.sh --prefix=${HOME}/pkg/boost-1.75
./b2
./b2 headers
./b2 install
```
# Install python-ligo-lw
```
python setup.py install
```

# Install Framecpp
```
#git clone https://git.ligo.org/ldastools/LDAS_Tools.git
#set python env
sed -i "s/^set(installDir.*)/set(installDir /pkg/lsc)/g" CMakeLists.txt 
cmake -DBUILD_FRAMECPP_ONLY=ON \
      -DBOOST_LIBRARYDIR=${HOME}/pkg/boost-1.75/lib     \
      -DBOOST_INCLUDEDIR=${HOME}/pkg/boost-1.75/include .
```

# Install gstreamer (>1.16.3)
- Compile gstreamer, plugin-base, plugin-good, plugin-bad. 
```
# yum install libxml2-devel glib2-devel bison flex orc-devel openssl-devel

export PKG_CONFIG_PATH=${HOME}/local/lib/pkgconfig
VER=1.16.3
PREFIX=${HOME}/pkg/gstreamer-${VER}

make_all() {
  code=$1
  extra=$2
  ver=${VER}
  curl -O https://gstreamer.freedesktop.org/src/${code}/${code}-${VER}.tar.xz
  unxz ${code}-${VER}.tar.xz
  tar xvf ${code}-${VER}.tar
  ( cd ${code}-${VER}; CC=icc CXX=icpc ./configure --prefix=${PREFIX} ${extra}; make -j; make install )
}

make_all gstreamer
make_all gst-plugins-base
make_all gst-plugins-good --disable-x
make_all gst-plugins-bad
```
# Install framel, metaio
```
module load cmake

PREFIX=${HOME}/local
make_metaio() {
 curl -O http://software.igwn.org/lscsoft/source/metaio-8.5.1
 tar zxvf metaio-8.5.1.tar.gz
 ( cd metaio-8.5.1; ./configure --prefix=${PREFIX}; make -j; make install )
}
make_framel() {
  curl -O http://software.igwn.org/lscsoft/source/framel-8.40.1.tar.xz
  unxz framel-8.40.1.tar.xz
  tar xvf framel-8.40.1.tar
  ( cd framel-8.40.1; cmake -DCMAKE_INSTALL_PREFIX=${HOME}/local .. ; make -j; make install )
}
make_gsl() {
 curl -O https://mirror.ossplanet.net/gnu/gsl/gsl-2.6.tar.gz
 tar zxvf gsl-2.6.tar.gz
 ( cd gsl-2.6; CC=icc ./configure --prefix=${HOME}/pkg/gsl-2.6; make -j6; make install )
}

make_metaio
make_framel
make_gsl
```

# Install LAL
```
#export PATH=/pkg/kagra/local/bin:${PATH}
## sed -i "s/-lfftw3/-mkl/g" lalpulsar/configure
## sed -i "s/-lfftw3f/-mklf/g" lalpulsar/configure

PREFIX=${HOME}/local
export LD_LIBRARY_PATH=${HOME}/local/lib:${PREFIX}/lib64:${LD_LIBRARY_PATH}
export PYTHON_ROOT=${HOME}/pkg/Python/2.7.18
export PKG_CONFIG_PATH=${PREFIX}/lib/pkgconfig:${PREFIX}/lib64/pkgconfig:${PYTHON_ROOT}/lib/pkgconfig:${HOME}/pkg/gsl-2.6/lib/pkgconfig

CC=icc CXX=icpc F77=ifort \
CFLAGS="-I${PYTHON_ROOT}/include/python2.7 -I${PREFIX}/include" \
FFTW3_CFLAGS="-mkl -I/zfs/pkg/intel/compilers_and_libraries_2019.4.243/linux/mkl/include/fftw" \
FFTW3_LIBS="-mkl" \
./configure --prefix=${HOME}/pkg/lal_icc --enable-openmp --enable-python --disable-swig  \
                                         --enable-intelfft  --disable-static --enable-shared
##            --with-hdf5=${PREFIX}/hdf5-1.10.4/bin/h5cc
```

# Install GstLAL, the additional plugin in gstreamer 
- Install gstlal, gstlal-ugly, gstlal-calibration, gstlal-inspiral.
- Need gstreamer > 1.14.
```
##yum install cairo-devel cairo-gobject-devel gobject-introspection-dev pygobject3-devel

#!/bin/bash
#git clone https://git.ligo.org/lscsoft/gstlal
TARGET="gstlal gstlal-ugly gstlal-calibration gstlal-burst gstlal-inspiral"

GST=/pkg/lsc
LAL=/pkg/lsc/lal

module purge
module load gcc9/gsl gcc9/fftw
module load gcc9/python/armpl
source ${GST}/init

export XDG_DATA_DIRS=${GST}/share
export GI_TYPELIB_PATH=${GST}/lib/girepository-1.0
export GST_PLUGIN_PATH=${GST}/lib/gstreamer-1.0

export LD_LIBRARY_PATH=${GST}/lib:${GST}/lib64:${LAL}/lib:${LD_LIBRARY_PATH}
export PKG_CONFIG_PATH=${GST}/lib/pkgconfig:${GST}/lib64/pkgconfig:${LAL}/lib/pkgconfig:${PKG_CONFIG_PATH}

for i in ${TARGET}; do
  (cd ${i}; echo | ./00init.sh; ./configure --prefix=${GST} --without-doxygen; make -j; make install )
  if [ ! $? -eq 0 ]; then exit -1;  fi
done
```
*** GSTLAL-INSPIRAL: to make target `lnP_template_signal_BBH_logm_reweighted_mchirp.hdf5', needed by `all-am'.  Stop. ***

# Misc
- For GWDA, ```pip install pyRXP, lscsoft-glue, ligo.segments```
- When compile gstlal by python2, I encounter 
```
ImportError: /usr/lib64/gobject-introspection/giscanner/_giscanner.so: undefined symbol: PyUnicodeUCS4_DecodeUTF8
```
The error disappear by recompiling Python2 with --enable-unicode=ucs4. (Note: PYTHONHOME/PATH is not needed usually)
- ImportError: /pkg/gcc9/Python/3.8.5_armpl/lib/python3.8/site-packages/PIL/_imaging.cpython-38-aarch64-linux-gnu.so: ELF load command alignment not page-aligned. Upgrade Pillow would solve this issue.

