Building pyOpenMS on Microsoft Windows is generally no easy task. You will first of all need MSVS 2008 to build Python 2.7 extensions (as this is the compiler used for the official Python 2.7 binary) and in general follow the [Windows build instructions](http://ftp.mi.fu-berlin.de/pub/OpenMS/develop-documentation/html/install_win.html). Here is a short write up of one such build:

## 32 bit Windows 7 (MSVS 2008 Express)

1. Open up in a web browser (this will come in handy) http://ftp.mi.fu-berlin.de/pub/OpenMS/develop-documentation/html/install_win.html

2. Obtain the Python headers from https://www.microsoft.com/en-us/download/details.aspx?id=44266

3. Download MSVS 2008 Express edition (install the C++ edition), get the ISO from one of the links, e.g. 
  - http://stackoverflow.com/questions/17108102/download-and-install-visual-studio-2008#answer-37018436
  - http://download.microsoft.com/download/E/8/E/E8EEB394-7F42-4963-A2D8-29559B738298/VS2008ExpressWithSP1ENUX1504728.iso

4. Download cmake 

5. Download 7zip 

6. Install "GNU patch"

7. Install Qt (use fox example 4.8.4 from http://download.qt.io/archive/qt/4.8/4.8.4/ ). While it may be tempting to use the pre-built version for MSVS 2008 (qt-win-opensource-4.8.4-vs2008.exe), these did not work and do not contain `.dll` files which are required later on. So therefore download qt-everywhere-opensource-src-4.8.4.zip and unzip it somewhere

8. Download OpenMS sources https://github.com/OpenMS/OpenMS/archive/Release2.0.1.zip and https://github.com/OpenMS/contrib/archive/master.zip (do not use the sourceforge version, it is badly broken) and move to build folder. For a specific version of contrib that worked here, use https://github.com/OpenMS/contrib/archive/5e94cfab56e8c06ea2ac94bf1c4713ccf1714f3c.zip

9. start the "Visual Studio 2008 Command Prompt" (thats the one you got with MSVS 2008 Express Edition) as admin, and source `vcvarsall.bat`

```
    "C:\Program Files\Microsoft Visual Studio 9.0\VC\vcvarsall.bat"
```
### Build Qt

10. First we will build qt (as we cannot use the binary installer). For this, unpack the qt zip file somewhere, for example in `C:\qtbuild\src\` and then build it, this generally goes well:

```
cd C:\qtbuild\src\qt-everywhere-opensource-src-4.8.4
mkdir C:\qtbuild\build
configure.exe -opensource -nomake demos -platform= -nomake examples -no-script -webkit -prefix C:\qtbuild\build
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
C:\Python27\Scripts\pip.exe install nose
C:\Python27\Scripts\pip.exe install numpy
C:\Python27\Scripts\pip.exe install wheel
```

### Patch the source

For some reason, the `OpenMS-2.0.1-sources.tar.gz` release is broken. You have to apply the following patches

- https://github.com/OpenMS/OpenMS/pull/2040 which fixes the Wm5 build system (may not be necessary after manually creating the debug and release dlls)
- https://github.com/OpenMS/OpenMS/pull/2041 which adds a flag for incremental linking, necessary on Win 32bit with small memory
- https://github.com/OpenMS/OpenMS/pull/2046 fixes some compile bugs where MSVS 2008 complains
- https://github.com/OpenMS/OpenMS/pull/2047 patches MANIFEST.in to make smaller egg / wheel files and to adopt the paths of dlls in the `bin` folder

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
In the second step, when linking OpenMS, make sure it really links to the Release `dll`s and not the debug ones. Specifically, there should be no warning regarding wrong runtime libraries. We can go on and really build pyopenms:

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


## 32 bit Windows (MSVS 2010)

Get the MSVS 2010 (the redistributable binaries are probably not needed)
- http://stackoverflow.com/questions/3061811/how-to-get-download-link-to-vs2010-express-for-use-in-a-download-manager
- http://download.microsoft.com/download/1/E/5/1E5F1C0A-0D5B-426A-A603-1798B951DDAE/VS2010Express1.iso
- we may need this at it installs the runtime libraries https://www.microsoft.com/en-US/download/details.aspx?id=5555 

we may need `MSVCR100.DLL` for Python 3.3 / 3.4: http://stackoverflow.com/questions/30643564/py2exe-python-3-4-what-dll

### Install Python

https://www.python.org/downloads/release/python-343/


```
:: make sure it install Cython <= 0.23
C:\Python34\Scripts\pip.exe install autowrap
C:\Python34\Scripts\pip.exe install -U setuptools 
C:\Python34\Scripts\pip.exe install nose
C:\Python34\Scripts\pip.exe install numpy
C:\Python34\Scripts\pip.exe install wheel
```