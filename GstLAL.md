This is my memo of building GstLAL in an aarch64 machine. It is similar but slightly more complex than on a usual x86 machine. Becasue some package is not new or missing and has to be built by ourselves.

Env: CentOS7 + gcc 4.8.5 + python 2.7.18

# Install framecpp from the LDAS_tool gitlab repository:
* I need to build Boost-1.73 first since I don't have that in my system.
* git clone LDAS_Tool from https://git.ligo.org/ldastools/LDAS_Tools and build. 

# Install gstreamer
* D/L gstreamer, and plugin-base, plugin-good, plugin-bad
* Config/Install them as std procedure.

# Install LAL
* Install libframe, metaio, lal

# Install GstLAL, the additional plugin in gstreamer 
* In the order of gstlal, gstlal-ugly(need framecpp), gstlal-calibration, gstlal-inspiral.
* gstlal-inspiral seems cannot find Py_TPFLAGS_CHECKTYPES (when compiled by python3)
* When compile gstlal by python2, I encounter 
```
ImportError: /usr/lib64/gobject-introspection/giscanner/_giscanner.so: undefined symbol: PyUnicodeUCS4_DecodeUTF8
```
So, I recompile Python2 with --enable-unicode=ucs4

