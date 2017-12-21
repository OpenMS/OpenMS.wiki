pyOpenMS are the Python bindings to the OpenMS library. See the following link for further information on how to wrap new classes and functions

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
