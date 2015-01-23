At least once:
* Check if documentation is available and correct (e.g. version numbers)
* Check if splash screens of visual tools have correct version number

For every platform, architecture and KNIME please check:
* Ensure that you use a **clean installation of your operating system** (e.g. in a virtual machine) as missing dependencies (e.g. to runtime libraries) are not properly detected otherwise
* Check if displayed license text on installation is correct (e.g. version, copyright year)
* Check if all installed tools can be executed
* Check that no third party executables (e.g. search/inference engines) are forgotten or remove them if deprecated
* Check if all third party executables (search engines, proteowizard) work
* Check if tutorial pipelines run. This includes.
* Convert several raw files (ideally different instruments and the ones used for our tutorials) using the * proteowizard version. (windows only)
* Please keep the updated tutorial workflows so we can use them in the next user meeting.
* Check if interactive applications work correctly (e.g. TOPPView, TOPPAS, INIFileEditor, IDEvalutator ...)
* Check if automatic update in KNIME works

Please report bugs as an issue in github and label it with the appropriate version e.g. "**OpenMS 2.0.0 RC1**"