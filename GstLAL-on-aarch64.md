Memo of building GstLAL in an aarch64 machine, similar but slightly more complex than on an usual x86 machine

1) Firstly, install framecpp from the LDAS_tool gitlab repository:
* I need to build Boost-1.73 first since I don't have that in my system.
* git clone LDAS_Tool from https://git.ligo.org/ldastools/LDAS_Tools and build. 

2) Install gstreamer
* D/L gstreamer, and plugin-base, plugin-good, plugin-bad
* Config/Install them as std procedure.

3) Install LAL
* Install libframe, metaio, lal

4) Install GstLAL, the additional plugin in gstreamer 
* In the order of gstlal, gstlal-ugly, gstlal-calibration, gstlal-inspiral.
* gstlal-inspiral seems cannot find Py_TPFLAGS_CHECKTYPES (when compiled by python3)
* gstlal : ImportError: /usr/lib64/gobject-introspection/giscanner/_giscanner.so: undefined symbol: PyUnicodeUCS4_DecodeUTF8 (when compiled by py2) --> I should compile Python with --enable-unicode=ucs4

## Build Condor.   
1) install boost169-devel from epel
2) Run `configure_redhat` in the htcondor folder.
3) `make package` or `make rpm`

