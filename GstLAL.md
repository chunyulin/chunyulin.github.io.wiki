This is my note of building GstLAL in an aarch64 machine. It is similar but slightly more complex than on a usual x86 machine, as some default package on aarch64 OS is not new or missing and has to be built by ourselves.

Env: CentOS7 + gcc 4.8.5 + python 2.7.18

# Install framecpp from the LDAS_tool gitlab repository:
* Need to build Boost-1.73 first.
* git clone LDAS_Tool from https://git.ligo.org/ldastools/LDAS_Tools and build. 

# Install gstreamer (>1.16.3)
- Compile gstreamer, plugin-base, plugin-good, plugin-bad. 
```
# yum install libxml2-devel glib2-devel bison flex orc-devel openssl-devel
export PKG_CONFIG_PATH=${HOME}/local/lib/pkgconfig
...
wget https://gstreamer.freedesktop.org/src/gst-plugins-bad/gst-plugins-bad-1.18.3.tar.xz
unxz gst-plugins-bad-1.18.3.tar.xz
tar xvf gst-plugins-bad-1.18.3.tar
( cd ii; ./configure --prefix=${HOME}/local; make -j; make install )
```

# Install LAL
* Install libframe, metaio, lal

# Install GstLAL, the additional plugin in gstreamer 
* In the order of gstlal, gstlal-ugly(need framecpp), gstlal-calibration, gstlal-inspiral.
```
yum install pygobject3-devel
./configure --prefix=${HOME}/local --without-doxygen
```

* gstlal-inspiral seems cannot find Py_TPFLAGS_CHECKTYPES (when compiled by python3)
* When compile gstlal by python2, I encounter 
```
ImportError: /usr/lib64/gobject-introspection/giscanner/_giscanner.so: undefined symbol: PyUnicodeUCS4_DecodeUTF8
```
So, I recompile Python2 with --enable-unicode=ucs4

