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

Please make sure the *XCode Command Line Tools* are installed correctly.
```
xcode-select --install
```
Check that the `/usr/include` folder is present. If not, please install the following package.
```
cd /Library/Developer/CommandLineTools/Packages/
open macOS_SDK_headers_for_macOS_10.14.pkg
```
If the folder is missing, you might run into a missing-`stdio.h` build error as described [here](https://github.com/frida/frida/issues/338).
Fix tested in June 2019 under macOS 10.14.5.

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