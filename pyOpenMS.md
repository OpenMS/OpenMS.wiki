pyOpenMS are the Python bindings to the OpenMS library. See the following link for further information on how to wrap new classes and functions

http://ftp.mi.fu-berlin.de/pub/OpenMS/develop-documentation/html/pyOpenMS.html

In order to check the current status and coverage of the library, run

```
make doc_xml
python tools/PythonExtensionChecker.py --bin_path build/path --src_path src/path --ignore-file tools/pychecker_ignore.yaml
```