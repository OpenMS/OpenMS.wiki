With the move to github actions we now store the RC builds in the same place as the release builds, but don't link them to latest. You can find them at the locations below under the version folder for the new release:

Release Candidate Installers:
https://abibuilder.cs.uni-tuebingen.de/archive/openms/OpenMSInstaller/release/

Release Candidate KNIME update site:
https://abibuilder.cs.uni-tuebingen.de/archive/openms/knime-plugin/updateSite/release/

Tutorial data and workflows:
https://abibuilder.cs.uni-tuebingen.de/archive/openms/Tutorials/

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

# Testing the KNIME installation:
* Please keep the updated tutorial workflows (https://github.com/OpenMS/Tutorials) so we can use them in the next user meeting. The data can be found at https://abibuilder.cs.uni-tuebingen.de/archive/openms/Tutorials/Data/latest/
* Additionally check if the automatic update in KNIME works

# Testing the python wheels:
* you can directly download the wheels from the github action and install them with: pip install pyopenms.whl
* For testing wheel functionality, you can for example run the python cli and execute
```python
import pyopenms
seq = pyopenms.AASequence.fromString("DFPIANGER")
print(seq.toString())
seq.getMonoWeight()
```

# Testing the conda packages:
Take the update instructions from your recipe update: (see e.g. bottom, https://github.com/bioconda/bioconda-recipes/pull/24604 how this could look like)
* install miniconda if not already installed on your system
* create an empty test environment for a specific python version: conda create -n openms26test python=3.6
* only if miniconda is freshly installed: initialize your shell via e.g.,: conda init bash (close and reopen shell afterward)
* activate your environment: conda activate openms26test 
* test if you can create the conda packages. Note: the conda CI creates two special channels (one for Linux, one for MacOS) for the recipe update (here we call it $prlink) with the novel package. Replace the placeholder $prlink with the link provided by the CI system so conda will find the package and call:
conda install -c $prlink -c bioconda -c conda-forge openms-thirdparty pyopenms

* if the novel packages are already merged into bioconda this one-line-command can be used to create a conda environment and test the appropriate pyopenms version (here: pyopenms 2.6.0 with python 3.7):

```
conda create --name conda_pyopenms_test_37 python=3.7 -y && conda activate conda_pyopenms_test_37 && conda install -c bioconda -c conda-forge pyopenms==2.6.0 -y && python -c "exec(\"import pyopenms\nprint(pyopenms.EmpiricalFormula(\'C6H12O6\').getMonoWeight())\")"
```

Please report bugs as an issue in Github and label it with the appropriate version e.g. "**OpenMS 2.0.0 RC1**"