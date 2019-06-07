## pyOpenMS for users

Please see the [official pyOpenMS online documentation](https://pyopenms.readthedocs.io/) and consult the [pyOpenMS Manual](http://proteomics.ethz.ch/pyOpenMS_Manual.pdf) for a full documentation of the API. 

Please use the mailing list or the github issue tracking system for questions or feature requests (for more information on these, see [the OpenMS documentation](https://github.com/OpenMS/OpenMS/wiki#--for-users)).

## Table of Contents 

* [Develop Instructions](#developers)
    * [Testing](#test)
    * [Building](#build)
        * [Building on Windows](#build-win)
        * [Building under macOS](#build-mac)
    * [Wrapping](#wrap)
    * [Misc](#misc)


# <a name="developers"></a> For developers

## <a name="test"></a>  Testing
You have changed some OpenMS code but are not sure whether the Python bindings still work? Use the following docker container to check your code:

```
git clone https://github.com/hroest/docker_files.git && \
cd docker_files/openms/pyopenms && \
docker build --build-arg branch=my_branch_name --build-arg repo=my_account/OpenMS .
```

where you will have to replace `my_branch_name` with the name of your branch and `my_account/OpenMS` with the github location of the repository (e.g. `OpenMS/OpenMS`).

## <a name="build"></a>  Building

See the [official documentation](http://ftp.mi.fu-berlin.de/pub/OpenMS/release-documentation/html/pyOpenMS.html) for further information. If you have configured your system correctly, you should then be able to use

```
  cmake -DPYOPENMS=ON /path/to/OpenMS
  make pyopenms
```

to build pyOpenMS. 

### <a name="build-win"></a>  Building on Windows

Please see [[Building on MS Windows page|Build pyOpenMS on Windows]] for build instructions on Windows.

### <a name="build-mac"></a>  Building under macOS

Incorrect configuration of the *XCode Command Line Tools* might result in the following build `stdio.h` error.
```
creating build/temp.macosx-10.14-intel-2.7/pyopenms
/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/c++ -fno-strict-aliasing -fno-common -dynamic -g -Os -pipe -fno-common -fno-strict-aliasing -fwrapv -DENABLE_DTRACE -DMACOSX -DNDEBUG -Wall -Wstrict-prototypes -Wshorten-64-to-32 -DNDEBUG -g -fwrapv -Os -Wall -Wstrict-prototypes -DENABLE_DTRACE -pipe -arch x86_64 -DBOOST_ALL_NO_LIB -Iextra_includes -I/Users/lars/Code/OpenMS-develop/OpenMS-build/pyopenms_venv/lib/python2.7/site-packages/numpy/core/include -I/Users/lars/Code/OpenMS-develop/OpenMS/src/openswathalgo/include -I/Users/lars/Code/OpenMS-develop/OpenMS-build/src/openswathalgo/include -I/Users/lars/Code/OpenMS-develop/OpenMS/src/openswathalgo/thirdparty/MIToolbox/include -I/Users/lars/Code/OpenMS-develop/OpenMS/src/openswathalgo/thirdparty/MIToolbox/src -I/Users/lars/Code/OpenMS-develop/contrib-build/include -I/Users/lars/Code/OpenMS-develop/OpenMS/src/openms/include -I/Users/lars/Code/OpenMS-develop/OpenMS-build/src/openms/include -I/Users/lars/Code/OpenMS-develop/contrib-build/include/eigen3 -I/Users/lars/Code/OpenMS-develop/contrib-build/include/WildMagic -I/Library/Frameworks/Mono.framework/Headers -I/usr/local/Cellar/qt/5.10.1/lib/QtCore.framework -I/usr/local/Cellar/qt/5.10.1/lib/QtCore.framework/Headers -I/usr/local/Cellar/qt/5.10.1/.//mkspecs/macx-clang -I/usr/local/Cellar/qt/5.10.1/lib/QtNetwork.framework -I/usr/local/Cellar/qt/5.10.1/lib/QtNetwork.framework/Headers -I/Users/lars/Code/OpenMS-develop/OpenMS/src/openms/thirdparty/json -I/Users/lars/Code/OpenMS-develop/OpenMS/src/superhirn/include -I/Users/lars/Code/OpenMS-develop/OpenMS-build/src/superhirn/include -I/usr/local/Cellar/qt/5.10.1/include -I/Users/lars/Code/OpenMS-develop/OpenMS-build/pyopenms_venv/lib/python2.7/site-packages/autowrap/data_files/autowrap -I/Users/lars/Code/OpenMS-develop/OpenMS/src/pyOpenMS/pxds -I/System/Library/Frameworks/Python.framework/Versions/2.7/include/python2.7 -c pyopenms/pyopenms_1.cpp -o build/temp.macosx-10.14-intel-2.7/pyopenms/pyopenms_1.o -Qunused-arguments -std=c++11 -stdlib=libc++ -mmacosx-version-min=10.7 -Wno-redeclared-class-member -Wno-unused-local-typedefs -Wno-deprecated-register -Wdeprecated-declarations -Wno-sign-compare -Wno-unknown-pragmas -Wno-header-guard -Wno-unused-function -Wno-deprecated-declarations -Wno-missing-declarations
In file included from pyopenms/pyopenms_1.cpp:4:
In file included from /System/Library/Frameworks/Python.framework/Versions/2.7/include/python2.7/Python.h:33:
/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/include/c++/v1/stdio.h:108:15: fatal error: 'stdio.h'
      file not found
#include_next <stdio.h>
              ^~~~~~~~~
1 error generated.
```
The cause is a missing `/usr/include` folder as described [here](https://github.com/frida/frida/issues/338). Installing the following package fixes the problem.
```
cd /Library/Developer/CommandLineTools/Packages/
open macOS_SDK_headers_for_macOS_10.14.pkg
```

## <a name="wrap"></a>  Wrapping classes

In OpenMS, the easiest way to get a template for a new class is to use

```
make doc_xml
python tools/PythonExtensionChecker.py --bin_path build/path --src_path src/path \
  --pxds-out /tmp/  --generate_pxd_for CLASS_NAME
```
Where `CLASS_NAME` is the name of your class. 

See the following link for further information on how to wrap new classes and functions: https://pyopenms.readthedocs.io/en/latest/wrap_classes.html

## <a name="misc"></a>  Misc Information

In order to check the current status and coverage of the library, run

```
make doc_xml
python tools/PythonExtensionChecker.py --bin_path build/path --src_path src/path \
  --ignore-file tools/pychecker_ignore.yaml
```

in order to make the .egg files smaller, you can use 

```
rm -rf `find -name HMDB2StructMapping.tsv`
rm -rf `find -name examples`
strip -d --strip-unneeded pyopenms/libOpenMS.so 

python setup.py build_ext
python setup.py bdist_egg
python setup.py bdist_wheel
python setup.py bdist --format=zip
python setup.py build_ext --inplace
```