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

7. Install Qt (use fox example 4.8.4 from http://download.qt.io/archive/qt/4.8/4.8.4/ ). While it may be tempting to use the pre-build version for MSVS 2008 (qt-win-opensource-4.8.4-vs2008.exe), these did not work and do not contain `.dll` files which are required later on. So therefore download qt-everywhere-opensource-src-4.8.4.zip and unzip it somewhere

8. Download OpenMS sources (should contain contrib), (we will use 2.0.1 as our example): http://sourceforge.net/projects/open-ms/files/OpenMS/OpenMS-2.0.1/

9. start the "Visual Studio 2008 Command Prompt" (thats the one you got with MSVS 2008 Express Edition) as admin, and source `vcvarsall.bat`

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

- NOTE: before you do that, you have to patch `C:\openms\OpenMS-2.0.1\contrib\CMakeLists.txt` line 266 and remove the fatal error, replace it with `set(TMP_MSVC_VERSION "9")`

```
mkdir C:\openms\contrib_build
cd C:\openms\contrib_build
cmake -DBUILD_TYPE=LIST ..\OpenMS-2.0.1\contrib
cmake -DBUILD_TYPE=ALL ..\OpenMS-2.0.1\contrib
copy lib\libboost_regex-mt.lib lib\libboost_regex-vc90-mt-1_52.lib
```

This will not produce the release dlls yet for all OpenMS dependencies. Some of them you have to build yourself:

```
:: create release dlls for Wildmagic
cd src\WildMagic5\build
cmake -DCMAKE_BUILD_TYPE=Release -G "NMake Makefiles" ..\
nmake
:: then copy these to ./lib (probably as below)
copy LibCore\Wm5Core.lib ..\..\..\lib
copy LibMathematics\Wm5Mathematics.lib ..\..\..\lib
cd ..\..\..
:: for libSVM 
cd src\libsvm-3.12
cmake -DCMAKE_BUILD_TYPE=Release -G "NMake Makefiles" 
nmake
copy libsvm.lib ..\..\lib
:: do the same for BZIP2 
cd src\bzip2-1.0.5\
cmake -DCMAKE_BUILD_TYPE=Release -G "NMake Makefiles" 
nmake
copy libbz2.lib ..\..\lib
copy libbz2.dll ..\..\lib
copy libbz2.exp ..\..\lib
```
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
- download and copy these three files into your source folder (e.g. `C:\openms\OpenMS-2.0.1\src\pyOpenMS\pxds`:
    - https://raw.githubusercontent.com/OpenMS/OpenMS/Release2.0.1/src/pyOpenMS/pxds/TransformationModelBSpline.pxd
    - https://raw.githubusercontent.com/OpenMS/OpenMS/Release2.0.1/src/pyOpenMS/pxds/ConsensusMapNormalizerAlgorithmThreshold.pxd
    - https://raw.githubusercontent.com/OpenMS/OpenMS/Release2.0.1/src/pyOpenMS/pxds/ConsensusMapNormalizerAlgorithmMedian.pxd

### Build OpenMS

To build OpenMS, go to the openms build folder (e.g. `C:\openms\`) where you also have the 2.0.1 sources in a folder (e.g. in `C:\openms\OpenMS-2.0.1`):


```
mkdir C:\openms\openms_build
cd C:\openms\openms_build
"C:\Program Files\CMake 2.8\bin\cmake.exe" -D CMAKE_PREFIX_PATH="C:\openms\contrib_build" -G "NMake Makefiles" -DQT_QMAKE_EXECUTABLE=C:\qtbuild\build\bin\qmake.exe -DCMAKE_BUILD_TYPE=Release -DPYOPENMS=On -DMT_ENABLE_OPENMP=Off ..\OpenMS-2.0.1
```

this should work and all libs / Python executables etc should be found (hopefully).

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
In the second step, when linking OpenMS, make sure it really links to the Release `dll`s and not the debug ones. 

now you should have 3 dlls in `./bin`: `OpenSwathAlgo.dll OpenMS.dll SuperHirn.dll` and we can go on and really build pyopenms:

```
copy src\openms\OpenMS.lib bin\
copy src\openswathalgo\OpenSwathAlgo.lib bin\
copy src\superhirn\SuperHirn.lib bin\
nmake pyopenms
```