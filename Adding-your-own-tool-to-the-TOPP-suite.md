## TOPP/UTILS

<a name="add_tool"></a>
### What do I have to do to add a new TOPP tool?

 * Add the code to `src/topp/` and register it in `src/topp/executables.cmake`
 * Add your tool (with the correct category) to `getTOPPToolList()` in `src/openms/source/APPLICATIONS/ToolHandler.cpp` This creates a doxygen page with the `–help` output of the tool (using `TOPPDocumenter`). This page must be included at the end of the doxygen documentation of your tool (see other tools for an example).
 * Add it to the TOPP docu page (in `doc/doxygen/public/TOPP.doxygen`)
 * Add the name to `src/topp/executables.cmake`
 * Write a TOPP test (add it to `src/tests/topp/CMakeLists.txt`)

Warning: handle any kind of input files to your TOPP tool via command line flags and use the `${DATA_DIR_TOPP}` prefix. You can use ini-files to specify output-files, but not input-files. Doing otherwise will break out-of-source builds.
_Hint_: add `-test` to the call of your TOPP tool and also create the expected output that you put in `src/tests/topp` with that flag active. The flag ensures that UniqueId's, dates etc are equal no matter where and when the tool is run.

<a name="add_util"></a>
### What do I have to do to add a new UTILS tool?

 * Add the code to `src/utils/` and register it in `src/utils/executables.cmake`
 * Add your tool to `getUtilList()` in `src/openms/source/APPLICATIONS/ToolHandler.cpp` This creates a doxygen page with the –help output of the tool (using TOPPDocumenter).  This page must be included at the end of the doxygen documentation of your tool (see other tools for an example).
 * Add it to the UTILS docu page (in `doc/doxygen/public/UTILS.doxygen`)
 * Write a test (this is optional for UTILS). See TOPP tools above and add the test to the bottom of `src/tests/topp/CMakeLists.txt`.

<a name="add_topptest"></a>
### How do I add a new TOPP test?
Add commands to `src/tests/topp/CMakeLists.txt` (where it fits alphabetically).

<a name="add_fileadapter"></a>
### I want to implement a new file adapter. What is to be done?

First you should add a file adapter class to the ```include/OpenMS/FORMAT/``` and ```source/FORMAT/``` folders. The file adapter should implement a default constructor, a load method and a store method. Make sure your code conforms to the OpenMS Coding conventions.
For automatic file type recognition, you need to
* register your new file type at the Type enum in ```/include/OpenMS/FORMAT/FileTypes.h```,
* flag the file type as supported in the isSupported method of ```/source/FORMAT/FileHandler.C```
* register the file extension in the getTypeByFileName method of ```/source/FORMAT/FileHandler.C```.

If the new file is a peak or feature file format you should also add it to loadExperiment or loadFeatures, respectively, of the FileHandler class.
To add the file format to the TOPPView open dialog, you have to modify the file ```/source/APPLICATIONS/TOPPViewBase.C```. 
* Add the file extensions to the filter_all and filter_single variables of the getFileList_ method.

To add your format to TOPP applications: 
* add the file extension to the extensions list of the respective parameter:
```
e.g. setValidStrings_("in_type", StringList::create("mzData,mzXML,mzML")); in FileInfo
```

<a name="add_toppicon"></a>
### How to create an icon file for a TOPP tool under Windows?

* Create an .ico file:
first, you need some graphics program (The GIMP is recommended)
think of a motive and remind yourself that you have limited space. http://msdn2.microsoft.com/en-us/library/ms997636.aspx gives some useful hints.
create at least a 16x16, 32x32, 48x48 and 64x64 pixel version and save each of them in a separate layer of the respective size. Do not add any larger sized layers, since Win XP will not display any icon then.
when saving your image as type .ico the GIMP will ask you for the color depth of each layer. As it is recommended to have multiple color depths of each icon-size, go back to the layers and duplicate each layer twice. That should give you 12 layers.
now save the image as <binaryname>.ico (e.g. TOPPView.ico) file, giving each group of equal sized layers a 32bit (8bit transparency), 8bit (1bit transparency), 4bit (1bit transparency) color depth. 
Attention: make sure to assign the higher color depth to the upper layers as Windows will not pick the highest possible color otherwise.
* Create a resource file:
Create a text file named <binaryname>.rc (e.g. TOPPView.rc)
Insert the following line:
101 ICON "TOPPView.ico"
, replacing TOPPView with your binary name.
Put both files in OpenMS/source/APPLICATIONS/TOPP/ (you should find some similar files for other TOPP tools already present).
Re-run cmake and re-link your TOPP tool.
Voila. You should have an iconized TOPP tool.
