## Table of Contents 

* Introduction
    * [Setup](#general_setup)
* 32 Bit builds
    * [Python 2.7 (MSVS 2008)](#32bit_2008)
    * [Python 3.3 and 3.4 (MSVS 2010)](#32bit_2010)
* 64 Bit builds
    * [Python 2.7 (MSVS 2008)](#64bit_2008)
    * [Python 3.3 and 3.4 (MSVS 2010)](#64bit_2010)
    * [Python 3.3 and 3.4 (MSVS 2010)](#64bit_2015)

# Introduction

Building pyOpenMS on Microsoft Windows is generally no easy task. You will first of all need MSVS 2008 to build Python 2.7 extensions (as this is the compiler used for the official Python 2.7 binary) and in general follow the [Windows build instructions](http://ftp.mi.fu-berlin.de/pub/OpenMS/develop-documentation/html/install_win.html). Here is a short write up of one such build:

## <a name="general_setup"></a> General setup

1. Open up in a web browser (this will come in handy) http://ftp.mi.fu-berlin.de/pub/OpenMS/develop-documentation/html/install_win.html

2. Obtain the Python headers from https://www.microsoft.com/en-us/download/details.aspx?id=44266

3. Download cmake 

4. Download 7zip 

5. Install "GNU patch"

6. Install Qt (use fox example 4.8.4 from http://download.qt.io/archive/qt/4.8/4.8.4/ ). While it may be tempting to use the pre-built version for MSVS 2008 (qt-win-opensource-4.8.4-vs2008.exe), these did not work and do not contain `.dll` files which are required later on. So therefore download qt-everywhere-opensource-src-4.8.4.zip and unzip it somewhere

7. Download OpenMS sources https://github.com/OpenMS/OpenMS/archive/Release2.0.1.zip and https://github.com/OpenMS/contrib/archive/master.zip (do not use the sourceforge version, it is badly broken) and move to build folder. For a specific version of contrib that worked here, use https://github.com/OpenMS/contrib/archive/5e94cfab56e8c06ea2ac94bf1c4713ccf1714f3c.zip

8. Download Python 2.7, 3.3 and 3.4 from https://www.python.org/downloads/

## <a name="patch"></a> Patch the source

For some reason, the `OpenMS-2.0.1-sources.tar.gz` release is broken. You have to apply the following patches

- https://github.com/OpenMS/OpenMS/pull/2040 which fixes the Wm5 build system (may not be necessary after manually creating the debug and release dlls)
- https://github.com/OpenMS/OpenMS/pull/2041 which adds a flag for incremental linking, necessary on Win 32bit with small memory
- https://github.com/OpenMS/OpenMS/pull/2046 fixes some compile bugs where MSVS 2008 complains
- https://github.com/OpenMS/OpenMS/pull/2047 patches MANIFEST.in to make smaller egg / wheel files and to adopt the paths of dlls in the `bin` folder
- https://github.com/OpenMS/OpenMS/pull/2058

Furthermore, you should change the places where `OPEN_MS_LIB`, `OPEN_SWATH_ALGO_LIB` and `SUPERHIRN_LIB` are set if you use nmake as it will not create a Debug and Release directory.

# 32 bit builds

## <a name="32bit_2008"></a> 32 bit Windows 7 (MSVS 2008 Express)


### Setup for build

1. Download MSVS 2008 Express edition (install the C++ edition), get the ISO from one of the links, e.g. 
  - http://stackoverflow.com/questions/17108102/download-and-install-visual-studio-2008#answer-37018436
  - http://download.microsoft.com/download/E/8/E/E8EEB394-7F42-4963-A2D8-29559B738298/VS2008ExpressWithSP1ENUX1504728.iso

2. start the "Visual Studio 2008 Command Prompt" (thats the one you got with MSVS 2008 Express Edition) as admin, and source `vcvarsall.bat`

```
    "C:\Program Files\Microsoft Visual Studio 9.0\VC\vcvarsall.bat"
```
### Build Qt

10. First we will build qt (as we cannot use the binary installer). For this, unpack the qt zip file somewhere, for example in `C:\qtbuild\src\` and then build it, this generally goes well:

```
cd C:\qtbuild\src\qt-everywhere-opensource-src-4.8.4
mkdir C:\qtbuild\build
configure.exe -opensource -nomake demos -nomake examples -no-script -webkit -prefix C:\qtbuild\build
nmake
nmake install
```

note that the configure command is from the [Windows build instructions](http://ftp.mi.fu-berlin.de/pub/OpenMS/develop-documentation/html/install_win.html).


### Build contrib

To build the contrib libs, go to the openms build folder (e.g. `C:\openms\`) where you also have the 2.0.1 sources in a folder (e.g. in `C:\openms\OpenMS-2.0.1`):

- first patch macros.cmake in the source dir https://github.com/OpenMS/contrib/pull/20

```
mkdir C:\openms\contrib_build
cd C:\openms\contrib_build
::cmake -DBUILD_TYPE=LIST -G "Visual Studio 9 2008" ..\OpenMS-2.0.1\contrib
cmake -DBUILD_TYPE=ALL -G "Visual Studio 9 2008" ..\OpenMS-2.0.1\contrib
copy lib\libboost_regex-mt.lib lib\libboost_regex-vc90-mt-1_52.lib
```

This should produce the release dlls for all OpenMS dependencies. You need to use the VS generator (-G) otherwise the release dlls will not be produced. Make sure you have in the `lib` folder the Wildmagic, libSVM and Bzip2 release dlls (`libsvm.lib`, `libbz2.lib` etc). If not, you will have to make them yourself by going into each source folder

### Prepare Python
Install the following

```
C:\Python27\Scripts\pip.exe install autowrap
C:\Python27\Scripts\pip.exe install -U setuptools 
C:\Python27\Scripts\pip.exe install wheel
C:\Python27\Scripts\pip.exe install nose
C:\Python27\Scripts\pip.exe install numpy
```

### Build OpenMS

To build OpenMS, go to the openms build folder (e.g. `C:\openms\`) where you also have the 2.0.1 sources in a folder (e.g. in `C:\openms\OpenMS-2.0.1`):

```
mkdir C:\openms\openms_build
cd C:\openms\openms_build
"C:\Program Files\CMake 2.8\bin\cmake.exe" -D CMAKE_PREFIX_PATH="C:\openms\contrib_build" -G "NMake Makefiles" -DQT_QMAKE_EXECUTABLE=C:\qtbuild\build\bin\qmake.exe -DCMAKE_BUILD_TYPE=Release -DPYOPENMS=On -DMT_ENABLE_OPENMP=Off ..\OpenMS-2.0.1
```

this should work and all libs / Python executables etc should be found (hopefully). If you forgot the patches to the source above, then there may be an error regarding WildMagic.

then start building

```
nmake pyopenms
:: here it will fail when copying OpenSwathAlgo.dll after linking, with "Error copying file". No problem, just restart
nmake pyopenms
:: here it will fail when copying OpenMS.dll after linking, just restart
:: you can also look at the link command and check that all is well (the right libs are selected, just delete bin/OpenMS.dll and rerun with VERBOSE=1)
nmake pyopenms
:: here it will fail when copying SuperHirn.dll after linking
```
In the second step, when linking OpenMS, make sure it really links to the Release `dll`s and not the debug ones. Check with `VERBOSE=1` what gets linked Specifically, there should be no warning regarding wrong runtime libraries. If you do get such warnings (e.g. "LINK : warning LNK4098: defaultlib ..." or similar, you cannot proceed as there is likely a mixup between default and release libraries. In this case, go back and make sure qt and contrib is correctly built). Also, at this point you should check the `pyOpenMS/env.py` file and make sure the paths to the libraries are correct.  We can go on and really build pyopenms:

```
copy src\openms\OpenMS.lib bin\
copy src\openswathalgo\OpenSwathAlgo.lib bin\
copy src\superhirn\SuperHirn.lib bin\
nmake pyopenms
```

now you can perform the final build of the wheels and eggs

```
cd pyOpenMS
:: potentially save some space
del pyopenms\QtGui4.dll
del pyopenms\QtSql4.dll
setup.py build_ext
setup.py bdist_egg
setup.py bdist_wheel
setup.py bdist --format=zip
setup.py build_ext --inplace
```


## <a name="32bit_2010"></a> 32 bit Windows (MSVS 2010)

Follow the [General setup from above](#general_setup)

Get the MSVS 2010 (the redistributable binaries are probably not needed)
- http://stackoverflow.com/questions/3061811/how-to-get-download-link-to-vs2010-express-for-use-in-a-download-manager
- http://download.microsoft.com/download/1/E/5/1E5F1C0A-0D5B-426A-A603-1798B951DDAE/VS2010Express1.iso
- we may need this at it installs the runtime libraries https://www.microsoft.com/en-US/download/details.aspx?id=5555 

we may need `MSVCR100.DLL` for Python 3.3 / 3.4: http://stackoverflow.com/questions/30643564/py2exe-python-3-4-what-dll

### Build QT

You have to be very careful here as Qt by default uses the _lower_ compiler if it finds two compilers on your system. Thus make sure you use the Visual Studio 2010 command prompt for everything. Also, do _not_ use the same sources that you already used for another install, rather extract the qt zip file to a new location and then configure with the new compiler.

```
configure.exe -opensource -nomake demos -nomake examples -no-script -webkit -platform win32-msvc2010 -prefix C:\qtbuild\build_vs2010
nmake
nmake install
```

Make sure during configuration that the correct compiler was selected!

###  <a name="pyinstall_3"></a>Install Python

Download and install Python 3.3 and 3.4
- https://www.python.org/downloads/release/python-343/
- https://www.python.org/downloads/release/python-335/

then install all the Python packages:
```
:: make sure it installs Cython <= 0.23
C:\Python34\Scripts\pip.exe install autowrap
C:\Python34\Scripts\pip.exe install -U setuptools 
C:\Python34\Scripts\pip.exe install nose
C:\Python34\Scripts\pip.exe install numpy
C:\Python34\Scripts\pip.exe install wheel
```

for Python 3.3., first get pip: http://stackoverflow.com/questions/4750806/how-do-i-install-pip-on-windows by downloading and installing get-pip.py https://bootstrap.pypa.io/get-pip.py

### Install contrib

```
cmake -DBUILD_TYPE=ALL -G "Visual Studio 10 2010"  ..\OpenMS-2.0.1\contrib
copy lib\libboost_regex-mt.lib lib\libboost_regex-vc100-mt-1_52.lib
```

note that in my run, Eigen refused to work with MSVS 2010 but since it is header-only you can simply copy the headers from another contrib (e.g. from MSVS 2008) and then it should work. 

Also, you will need to copy and rename all boost math libs that have vc90 in them and change it to vc100.

### Build OpenMS

first, edit `src/pyOpenMS/CMakeLists.txt` and remove the fatal error on line 70.

Next remove the search for `InstallRequiredSystemLibraries` and set the two dll variables to `set(MSVCP90DLL "C:/openms/dummy.txt")` and `set(MSVCR90DLL "C:/openms/dummy.txt")`

Then configure and build
```
"C:\Program Files\CMake 2.8\bin\cmake.exe" -DCMAKE_PREFIX_PATH="C:\openms\win32_msvc2010_contrib1" -G "NMake Makefiles" -DQT_QMAKE_EXECUTABLE=C:\qtbuild\build_vs2010\bin\qmake.exe -DPYTHON_EXECUTABLE:FILEPATH=C:\Python34\python.exe -DCMAKE_BUILD_TYPE=Release -DPYOPENMS=On -DMT_ENABLE_OPENMP=Off ..\src_2.0.1\OpenMS-Release2.0.1
:: repeat until pyopenms is built
nmake pyopenms
```

You will still be missing the libs:
```
copy src\openms\OpenMS.lib bin\
copy src\openswathalgo\OpenSwathAlgo.lib bin\
copy src\superhirn\SuperHirn.lib bin\
nmake pyopenms
```


Then copy the right dlls and re-build
```
copy C:\Windows\System32\msvcp100.dll pyOpenMS\build\lib.win32-3.4\pyopenms
copy C:\Windows\System32\msvcr100.dll pyOpenMS\build\lib.win32-3.4\pyopenms
del pyOpenMS\build\lib.win32-3.4\pyopenms\dummy.txt
```


now you can perform the final build of the wheels and eggs

```
cd pyOpenMS
:: potentially save some space
del pyopenms\QtGui4.dll
del pyopenms\QtSql4.dll
setup.py build_ext
setup.py bdist_egg
setup.py bdist_wheel
setup.py bdist --format=zip
setup.py build_ext --inplace
```

# 64 bit builds

Follow the [General setup from above](#general_setup) and patch the sources

## <a name="64bit_2008"></a> 64 bit Windows 7 (MSVS 2008 Express)

This is next to impossible to do with MSVS 2008 Express as this is specifically not designed to do this. One of the major caveats is that you accidentially will build 32bit files. To check what you built, use `dumpbin /headers myfile.dll` which should tell you `x64` somewhere.

Install the following:

Get MSVS 2008 Pro instead of Express (Trial version):
- http://download.microsoft.com/download/8/1/d/81d3f35e-fa03-485b-953b-ff952e402520/VS2008ProEdition90dayTrialENUX1435622.iso
- Get MSVS 2010 Express edition 

Download MSVS and other fixes
- get SDK 7.1 https://www.microsoft.com/en-us/download/details.aspx?id=8279
- get fix for SDK 7.1  https://www.microsoft.com/en-us/download/details.aspx?id=4422

note that multiple sources on the internet say that using MSVS 2008 Express edition for 64 bit builds will very likely not work (see for yourself: https://github.com/enGits/engrid/wiki/Configure-Microsoft-Visual-Studio-2008-Express-to-also-build-for-Windows-x64 ).

Now open the MSVS 2008 Pro Command line for 64 bit:

- install qt
- build contrib using the "MSVS 2008 Win64" generator
- build OpenMS as above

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



