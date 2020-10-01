Release Candidate Installers:
https://abibuilder.informatik.uni-tuebingen.de/archive/openms/OpenMSInstaller/RC/2.?.? // add version

Release Candidate KNIME update site:
https://abibuilder.informatik.uni-tuebingen.de/archive/openms/knime-plugin/updateSite/RC/2.?.?

Tutorial data and workflows:
https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Tutorials/

At least once:
* Check if documentation is available and correct (e.g., version numbers)
* Check if splash screens of visual tools have the correct version number

For every platform, architecture, and KNIME please check:
* Ensure that you use a **clean installation of your operating system** (e.g., in a virtual machine) as missing dependencies (e.g., runtime libraries) are not properly detected otherwise
* Check if displayed license text on installation is correct (e.g., version, copyright year)
* Check that (ideally all) installed tools can be executed
* Check that all third party executables (e.g. search/inference engines) are installed
* Check if all third party executables (search engines, proteowizard) shipped for your platform work
* Check if **tutorial pipelines** run. This includes.
  * Converting several raw files (ideally different instruments and the ones used for our tutorials) using the * proteowizard version. (Windows only)
  * Converting a Thermo Raw File using the OpenMS FileConverter
* Check if interactive applications work correctly (e.g., TOPPView, TOPPAS, INIFileEditor, IDEvalutator ...)
* In TOPPAS, check if "Open containing folder" on the resulting files work (This tests for a regression where this functionality did not work on Mac if OpenMS was installed from the install package)

If you test the KNIME installation:
* Please keep the updated tutorial workflows (https://github.com/OpenMS/Tutorials) so we can use them in the next user meeting. The data can be found at https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Tutorials/Data/latest/
* Additionally check if the automatic update in KNIME works

Testing the conda packages:
Take the update instructions from your recipe update: (see e.g. bottom, https://github.com/bioconda/bioconda-recipes/pull/24604 how this could look like)
Note: the conda CI creates a special channel (here we call it $prlink) with the novel package. Replace the placeholder $prlink with the link provided by the CI system so conda will find the package.  

* to test if you can create the conda packages for different python versions you can run a script like
`
for py in 2.7,3.6,3.7,3.8 ; do conda create -n openms26test python=$py ; conda install -c $prlink -c bioconda -c conda-forge openms-thirdparty pyopenms ; done
`

Please report bugs as an issue in Github and label it with the appropriate version e.g. "**OpenMS 2.0.0 RC1**"