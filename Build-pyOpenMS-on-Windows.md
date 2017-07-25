## Table of Contents 

* Introduction
    * [Setup](#general_setup)
* 32 Bit builds
* 64 Bit builds
    * [Python 2.7 (MSVS 2008)](#64bit_2008)
    * [Python 3.3 and 3.4 (MSVS 2010)](#64bit_2010)
    * [Python 3.3 and 3.4 (MSVS 2010)](#64bit_2015)

# Introduction

Building pyOpenMS on Microsoft Windows is generally no easy task. This document describes the steps you need to follow for the OpenMS 2.2 release. It was originally designed for OpenMS 2.0, you can find the 2.0 original instructions [here](https://github.com/OpenMS/OpenMS/wiki/Build-pyOpenMS-on-Windows/a48ec32d101aedd09cc86f6e529e660e03fa5e68). In order for any Python extension to work, it is important to know which compilter version was used for CPython itself, you can check that [here](https://wiki.python.org/moin/WindowsCompilers#Which_Microsoft_Visual_C.2B-.2B-_compiler_to_use_with_a_specific_Python_version_.3F). Note that OpenMS 2.2 and higher dont support MSVS 2008 any more due to the use of C++11.  In general it is useful to follow the [OpenMS Windows build instructions](http://ftp.mi.fu-berlin.de/pub/OpenMS/develop-documentation/html/install_win.html).  Here is a short write up of one such build:

## <a name="general_setup"></a> General setup

1. Open up in a web browser (this will come in handy) http://ftp.mi.fu-berlin.de/pub/OpenMS/develop-documentation/html/install_win.html

2. Obtain the Python 2.7 headers from https://www.microsoft.com/en-us/download/details.aspx?id=44266

3. Download cmake

4. Download 7zip 

5. Install "GNU patch"

6. Install Qt (use 4.8.7 from https://download.qt.io/official_releases/qt/4.8/4.8.7/ which also works with MSVS 2015). While it may be tempting to use the pre-built version for MSVS 2008 (qt-win-opensource-4.8.4-vs2008.exe), these did not work and do not contain `.dll` files which are required later on. So therefore download qt-everywhere-opensource-src-4.8.7.zip and unzip it somewhere.

7. Download OpenMS sources https://github.com/OpenMS/OpenMS/archive/Release2.2.0.zip and move to build folder. Also get the contrib from https://github.com/OpenMS/contrib/archive/Release2.2.0.zip 

8. Download Python 3.3, 3.4, 3.5 and 3.6 from https://www.python.org/downloads/

## <a name="patch"></a> Patch the source

The Release 2.2 wont compile without these patches:

- ~~https://github.com/OpenMS/OpenMS/pull/2040 which fixes the Wm5 build system (may not be necessary after manually creating the debug and release dlls)~~
- ~~https://github.com/OpenMS/OpenMS/pull/2041 which adds a flag for incremental linking, necessary on Win 32bit with small memory~~
- ~~https://github.com/OpenMS/OpenMS/pull/2046 fixes some compile bugs where MSVS 2008 complains~~
- ~~https://github.com/OpenMS/OpenMS/pull/2047 patches MANIFEST.in to make smaller egg / wheel files and to adopt the paths of dlls in the `bin` folder~~
- https://github.com/OpenMS/OpenMS/pull/2058 This is not strictly necessary
- https://github.com/OpenMS/OpenMS/pull/2743 This is not strictly necessary

Furthermore, you should change the places where `OPEN_MS_LIB`, `OPEN_SWATH_ALGO_LIB` and `SUPERHIRN_LIB` are set if you use nmake as it will not create a Debug and Release directory.

# 32 bit builds

See [here](https://github.com/OpenMS/OpenMS/wiki/Build-pyOpenMS-on-Windows/a48ec32d101aedd09cc86f6e529e660e03fa5e68) for the original instructions for a 32bit build. 

# 64 bit builds

Follow the [General setup from above](#general_setup) and patch the sources

## <a name="64bit_2008"></a> 64 bit Windows 7 (MSVS 2008 Express)


This is next to impossible to do with MSVS 2008 Express as this is specifically not designed to do this. One of the major caveats is that you accidentially will build 32bit files. To check what you built, use `dumpbin /headers myfile.dll` which should tell you `x64` somewhere.

See [here](https://github.com/OpenMS/OpenMS/wiki/Build-pyOpenMS-on-Windows/a48ec32d101aedd09cc86f6e529e660e03fa5e68) for the original instructions for a 64bit build using MSVS 2008. 

## <a name="64bit_2010"></a> 64 bit Windows 7 (MSVS 2010 Express)

This is still hard, especially as Windows will always try to create 32bit builds and you have to be very careful to check that it really builds 64bit. After installing SDK 7.1 etc, you can

```
CALL "C:\Program Files\Microsoft SDKs\Windows\v7.1\Bin\SetEnv.cmd" /x64
```

which should then say that you are all set up for 64 bit builds.

### Build qt
```
configure.exe -opensource -nomake demos -nomake examples -no-script -webkit -prefix C:\qtbuild\build_vs2010_64
nmake
nmake install
```

Make sure during configuration that the correct compiler was selected!

###  Install Python
Follow the [Install instructions for Python 3 as above](#pyinstall_3)

### Build contrib
```
"C:\Program Files (x86)\CMake 2.8\bin\cmake.exe" -DBUILD_TYPE=ALL  -G "Visual Studio 10 Win64" ..\contrib-master
```

### Build OpenMS
First, edit `src/pyOpenMS/CMakeLists.txt` and remove the fatal error on line 70.

Next remove the search for `InstallRequiredSystemLibraries` and set the two dll variables to `set(MSVCP90DLL "C:/openms/dummy.txt")` and `set(MSVCR90DLL "C:/openms/dummy.txt")`

Then configure and build

```
"C:\Program Files (x86)\CMake 2.8\bin\cmake.exe" -D CMAKE_PREFIX_PATH="C:\openms\contrib_build_2010_64" -G "NMake Makefiles" -DQT_QMAKE_EXECUTABLE=C:\qt\qtbuild2010_x64\bin\qmake.exe -DCMAKE_BUILD_TYPE=Release -DPYOPENMS=On -DMT_ENABLE_OPENMP=Off ..\OpenMS-Release2.0.1
nmake pyopenms
nmake pyopenms
nmake pyopenms
copy src\openms\OpenMS.lib bin\
copy src\openswathalgo\OpenSwathAlgo.lib bin\
copy src\superhirn\SuperHirn.lib bin\
nmake pyopenms
```

now you will have to go to the contrib lib folder and rename all `vc90` to `vc100` files and create one for regex (copy `libboost_regex-mt.lib` to `libboost_regex-vc100-mt-1_52.lib`).


Then copy the right dlls and re-build
```
copy C:\Windows\SysWOW64\msvcp100.dll pyOpenMS\pyopenms
copy C:\Windows\SysWOW64\msvcr100.dll pyOpenMS\pyopenms
del pyOpenMS\build\lib.win32-3.4\pyopenms\dummy.txt
nmake pyopenms
```

actually, this may be wrong: you may potentially have to use
```
copy C:\Windows\System32\msvcp100.dll pyOpenMS\pyopenms
copy C:\Windows\System32\msvcr100.dll pyOpenMS\pyopenms
```
, see http://stackoverflow.com/questions/949959/why-do-64-bit-dlls-go-to-system32-and-32-bit-dlls-to-syswow64-on-64-bit-windows


### Run the tests

To ensure that all modules were built correctly and can be imported, run
```
cd pyOpenMS
C:\Python33\Scripts\nosetests.exe tests
```


## <a name="64bit_2015"></a> 64 bit Windows 7 (MSVS 2015)

Using MSVS 2015 you can build for Python 3.5 and 3.6. 

### Install compiler

First, get and download the "Visual C++ 2015 Build Tools" from
http://landinghub.visualstudio.com/visual-cpp-build-tools and make sure you
install *both*, the Win8 and Win10 SDK - otherwise you will run into trouble as
the installer is broken if you only install v8. 

### Build qt
```
configure.exe -opensource -nomake demos -nomake examples -no-script -webkit -prefix C:\qtbuild\build_vs2015_64
nmake
nmake install
```

Make sure during configuration that the correct compiler was selected!

###  Install Python
Follow the [Install instructions for Python 3 as above](#pyinstall_3)

### Build contrib
```
"C:\Program Files (x86)\CMake 2.8\bin\cmake.exe" -DBUILD_TYPE=ALL  -G "Visual Studio 14 Win64" ..\contrib
```

copy the boost libs so that the final Python linking step can find them:

```
copy lib\libboost_regex-mt.lib lib\libboost_regex-vc140-mt-1_61.lib
copy lib\libboost_math_c99-mt.lib lib\libboost_math_c99-vc140-mt-1_61.lib
copy lib\libboost_math_c99f-mt.lib lib\libboost_math_c99f-vc140-mt-1_61.lib
copy lib\libboost_math_c99l-mt.lib lib\libboost_math_c99l-vc140-mt-1_61.lib
copy lib\libboost_math_tr1-mt.lib lib\libboost_math_tr1-vc140-mt-1_61.lib
copy lib\libboost_math_tr1f-mt.lib lib\libboost_math_tr1f-vc140-mt-1_61.lib
copy lib\libboost_math_tr1l-mt.lib lib\libboost_math_tr1l-vc140-mt-1_61.lib
```

### Build OpenMS
First, edit `src/pyOpenMS/CMakeLists.txt` and remove the fatal error on line 70.

Next remove the search for `InstallRequiredSystemLibraries` and set the two dll variables to `set(MSVCP90DLL "C:/openms/dummy.txt")` and `set(MSVCR90DLL "C:/openms/dummy.txt")`

Then configure and build

```
"C:\Program Files (x86)\CMake3.4\bin\cmake.exe" -D CMAKE_PREFIX_PATH="C:\openms\contrib_build_2015x64" -G "NMake Makefiles" -DQT_QMAKE_EXECUTABLE=C:\qt\qtbuild_vs2015_64\bin\qmake.exe -DCMAKE_BUILD_TYPE=Release -DPYOPENMS=On -DMT_ENABLE_OPENMP=Off -DPYTHON_EXECUTABLE:FILEPATH=C:/Python35/python.exe ..\src2.2\OpenMS-Release2.2.0\
nmake SuperHirn
copy src\openms\OpenMS.lib bin\
copy src\openswathalgo\OpenSwathAlgo.lib bin\
copy src\superhirn\SuperHirn.lib bin\
nmake pyopenms
```

Then copy the right dlls and re-build (also copy sqlite3 if you build pyOpenMS > 2.2)
```
copy "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\redist\x64\Microsoft.VC140.CRT\msvcp140.dll" pyOpenMS\pyopenms\
copy "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\redist\x64\Microsoft.VC140.CRT\vcruntime140.dll" pyOpenMS\pyopenms\
copy C:\openms\contrib_build_2015x64\lib\sqlite3.dll pyOpenMS\pyopenms\
del pyOpenMS\build\lib.win32-3.5\pyopenms\dummy.txt
```

then you can go and build the eggs/wheels:
```
cd pyOpenMS
del pyopenms\QtGui4.dll
del pyopenms\QtSql4.dll
C:\Python35\python.exe setup.py build_ext
C:\Python35\python.exe setup.py bdist_egg
C:\Python35\python.exe setup.py bdist_wheel
C:\Python35\python.exe setup.py bdist --format=zip
C:\Python35\python.exe setup.py build_ext --inplace

```

### Run the tests

To ensure that all modules were built correctly and can be imported, run
```
cd pyOpenMS
C:\Python35\Scripts\nosetests.exe tests
```



