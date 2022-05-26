_Preparing your own KNIME package is quite involved. The following guidelines should help in preparing the package. If you still encounter any errors, please contact the developer mailing list._

## Prerequisites 

 * **KNIME SDK** You can download it from the [KNIME Download Site](http://www.knime.org/downloads/overview) (at the end of the page). We will use Version 2.9.2 (We assume that you have installed it to `~/Development/knime/eclipse_knime_2.9.2` but it could be anywhere).
 * **Apache Ant** The Generic KNIME Plugins project uses Apache Ant as the build system. On Linux and Mac, you should be able to install it through your package manager. For Windows, see the [Apache Ant Downloads](http://ant.apache.org/bindownload.cgi). For macOS, `brew install ant`.
 * A clone of OpenMS and a compiled contrib should be available on your system. Please check the OpenMS documentation for instructions how to compile OpenMS. For simplicity we will assume that the OpenMS build tree is located in `~/Development/OpenMS/build`.

## Prepare your build environment and create the plugin directory

Before we can generate the source code of the OpenMS KNIME plugin, we need to prepare our build environment. For this, we have to download a recent version of the search engines distributed with OpenMS. You can checkout the tested versions of the binaries matching your system from the OpenMS subversion repository at sourceforge. We will assume that the search engines are located in `~/Development/knime/SEARCHENGINES/`

```
svn export --force https://github.com/OpenMS/THIRDPARTY/trunk/All ~/Development/knime/SEARCHENGINES_ALL
svn export --force https://github.com/OpenMS/THIRDPARTY/trunk/Linux/64bit ~/Development/knime/SEARCHENGINES
mv "~/Development/knime/SEARCHENGINES_ALL/LuciPHOr2" "~/Development/knime/SEARCHENGINES_ALL/MSGFPlus" "~/Development/knime/SEARCHENGINES/"
```
to get the search engines for 64bit linux build. Supported builds can be found in the [thirdparty tool repository](https://github.com/OpenMS/THIRDPARTY). 
Ensure that in "~/Development/knime/SEARCHENGINES" you now have multiple folders (one per searchengine) that each immediately contain the respective binaries (and metafiles) for all searchengines.

After downloading the search engines we can activate the knime preparation in the OpenMS build system by calling cmake with some specific arguments in the build directory. 

```
$ cd ~/Development/OpenMS/build
$ cmake -D SEARCH_ENGINES_DIRECTORY=$HOME/Development/knime/SEARCHENGINES/ -D ENABLE_PREPARE_KNIME_PACKAGE=On . 
```

now you can execute the `prepare_knime_package` target, e.g., 

```
$ make prepare_knime_package
```

if you used the Makefile Generator. This should recompile OpenMS and construct all the necessary input files for the KNIME plugin generation in the directory `~/Development/OpenMS/build/ctds`.

## Generate the plugin source code

Based on the files generated in the previous step we can now generate the source code of the KNIME plugin using the GenericKNIMENodes NodeGenerator tool. We start by cloning the latest version of the GenericKNIMENodes into the directory `~/Development/knime/GenericKnimeNodes`

```
$ cd ~/Development/knime 
$ git clone git://github.com/genericworkflownodes/GenericKnimeNodes.git
```

The node generator can easily be called using `ant`.

```
$ cd ~/Development/knime/GenericKnimeNodes
$ ant -Dplugin.dir=$HOME/Development/OpenMS/build/ctds -Dcustom.plugin.generator.target=$HOME/Development/knime/openms_plugin/
```

This will generate the source code of the OpenMS plugin in the directory `~/Development/knime/openms_plugin/`.

## Compiling and running the OpenMS plugin 

Before we can compile and test the OpenMS KNIME plugin we have to install some additional plugins necessary for building the OpenMS nodes. For this we start the previously downloaded KNIME SDK and click on `Help -> Install New Software...`. In the now open dialog we select the `KNIME Desktop Update Site`

![Select KNIME Update Site](https://raw.github.com/wiki/OpenMS/OpenMS/knime_images/1_use_update_site.png)

From the list below we select the `KNIME File Handling Nodes`, the `KNIME Build System`, and the `KNIME Testing Framework`. 

*After version 3.5.0: `KNIME Build System` and `KNIME Testing Framework` (ships with KNIME SDK) are probably not necessary to install.

![Select File Handling Nodes](https://raw.github.com/wiki/OpenMS/OpenMS/knime_images/2_select_filehandling_for_install.png)

![Select KNIME Build System and Testframework](https://raw.github.com/wiki/OpenMS/OpenMS/knime_images/3_select_testing_for_install.png)

Now follow the installation procedure by clicking on `Next`. 

Now that your KNIME SDK is properly setup you can import the GenericKNIMENodes plugin and the generated OpenMS plugin by clicking on `File -> Import...`. First select `Existing Projects into Workspace` and select the GenericKNIMENodes directory (`~/Development/knime/GenericKnimeNodes`). Repeat those steps with the OpenMS plugin directory (`~/Development/knime/openms_plugin/`). 

![Import Existing Projects into Workspace](https://raw.github.com/wiki/OpenMS/OpenMS/knime_images/4_import_first_step.png)

![Import plugins](https://raw.github.com/wiki/OpenMS/OpenMS/knime_images/5_import_select_root.png)

This should add the base plugin and the OpenMS plugin to your build environment.
Note that it is necessary to copy both `de.openms.*` and `com.genericworkflownodes.*` into the same subfolder.

Now you can simply start a KNIME instance from within the SDK by clicking on `Run -> Run Configurations...`. Double click on `Eclipse Application` to create a new run configuration. 

![Create new Run Configuration](https://raw.github.com/wiki/OpenMS/OpenMS/knime_images/6_new_run_configuration.png)

Rename the run configuration (e.g., KNIME Testing) and select `org.knime.product.KNIME_PRODUCT` in `Run a product`. 

![Customise Run Configuration](https://raw.github.com/wiki/OpenMS/OpenMS/knime_images/7_run_configuration_select_product.png)

To ensure that KNIME runs correctly please add the following VM arguments by clicking on the `Arguments` tab `-ea -Xmx512M -XX:MaxPermSize=192m`. Please check also the [KNIME developer guide](http://tech.knime.org/test-your-node) for more details.

![Customise VM Arguments of the Run Configuration](https://raw.github.com/wiki/OpenMS/OpenMS/knime_images/8_run_configuration_add_vm_args.png)

After clicking `Run` a new KNIME instance should start containing the OpenMS KNIME nodes.

Automated recipe/script (work in progress):
```
#git clone https://github.com/OpenMS/OpenMS

#cd OpenMS
#git submodule update --init contrib

#cd ..
#mkdir contrib-build

#cd contrib-build
#cmake -DBUILD_TYPE=ALL -DNUMBER_OF_JOBS=4 -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_C_COMPILER=clang /Users/lars/Code/OpenMS-develop/OpenMS/contrib

## update OpenMS
cd ~/Code/OpenMS-develop/OpenMS
git fetch --all
git pull

## build OpenMS
cd ~/Code/OpenMS-develop/OpenMS-build
cmake -DOPENMS_CONTRIB_LIBS="~/Code/OpenMS-develop/contrib-build" ../OpenMS
make -j 8

# Knime Plugin Build

# generate ctd files
cd ~/Code/OpenMS-develop/OpenMS-build
cmake -D SEARCH_ENGINES_DIRECTORY="~/Code/OpenMS-develop/knime/SEARCHENGINES" -D ENABLE_PREPARE_KNIME_PACKAGE=On .
make prepare_knime_package

# generate Knime plugin source
cd ~/Code/OpenMS-develop/knime
# git clone git://github.com/genericworkflownodes/GenericKnimeNodes.git
cd GenericKnimeNodes
ant -Dplugin.dir="../../OpenMS-build/ctds" -Dcustom.plugin.generator.target="../openms_plugin"


## build Knime plugin (eclipse stuff)

# copy all folders from ~/Code/OpenMS-develop/knime/GenericKnimeNodes over to ~/Code/OpenMS-develop/knime/openms_plugin
# such that "~/Code/OpenMS-develop/knime/openms_plugin" contains folders with all sources

# start Eclipse SDK in: /home/admin/Applications/Eclipse_KNIME_SDK_3_5_3

# Import -> Existing Projects -> ~/Code/OpenMS-develop/knime/openms_plugin

# Run -> Run Configurations.... Double click on Eclipse Application to create a new run configuration.

# select org.knime.product.KNIME_PRODUCT in "Run a product".

# To ensure that KNIME runs correctly please add the following VM arguments by clicking on the "Arguments" tab:
# 	-ea -Xmx512M -XX:MaxPermSize=192m
```