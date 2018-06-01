# Summary
pyOpenMS are the Python bindings to the OpenMS library. 

The pyOpenMS package contains Python bindings for a large part of the OpenMS library (http://www.open-ms.de) for mass spectrometry based proteomics. It thus provides providing facile access to a feature-rich, open-source algorithm library for mass-spectrometry based proteomics analysis. These Python bindings allow raw access to the data-structures and algorithms implemented in OpenMS, specifically those for file access (mzXML, mzML, TraML, mzIdentML among
others), basic signal processing (smoothing, filtering, de-isotoping and peak-picking) and complex data analysis (including label-free, SILAC, iTRAQ and SWATH analysis tools).

The pyOpenMS package runs - like OpenMS - on Windows, Linux and OSX.

## Table of Contents 

* [Installation](#install)
* [User Instructions](#users)
  * [User Manual](#manual)
  * [Questions and Getting Help](#help)
* [Develop Instructions](#developers)
    * [Testing](#test)
    * [Building](#build)
    * [Wraping](#wrap)

# <a name="install"></a> Installation

To install pyOpenMS, simply use 

```
pip install numpy
pip install pyopenms
```


# <a name="users"></a> For users
## <a name="manual"></a> Manual

Please have a look at the [pyOpenMS Manual](http://proteomics.ethz.ch/pyOpenMS_Manual.pdf) as well as the [pyOpenMS online documentation](https://pyopenms.readthedocs.io/).

## <a name="help"></a> Questions and feature requests
Please use the mailing list or the github issue tracking system for questions or feature requests (for more information on these, see [the OpenMS documentation](https://github.com/OpenMS/OpenMS/wiki#--for-users)).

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

See [[these instructions|Build pyOpenMS on Windows]] for build instructions on Windows and the [official documentation](http://ftp.mi.fu-berlin.de/pub/OpenMS/release-documentation/html/pyOpenMS.html) for further information. If you have configured your system correctly, you should then be able to use

```
  cmake -DPYOPENMS=ON /path/to/OpenMS
  make pyopenms
```

to build pyOpenMS. 

## <a name="wrap"></a>  Wrapping classes

See the following link for further information on how to wrap new classes and functions

http://ftp.mi.fu-berlin.de/pub/OpenMS/release-documentation/html/pyOpenMS.html

In order to check the current status and coverage of the library, run

```
make doc_xml
python tools/PythonExtensionChecker.py --bin_path build/path --src_path src/path --ignore-file tools/pychecker_ignore.yaml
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
