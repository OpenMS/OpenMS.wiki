scripts courtesy of pieter DOT kelchtermans AT ugent.be

## Use wine to convert raw files

```
wine /home/compomics/.wine/drive_c/Program\ Files/ProteoWizard/ProteoWizard\ 3.0.4323/msconvert.exe "$@"
```

## Use OpenMS tools like a linux tool

```bash
#!/bin/zsh
# This script makes OpenMS tools accept stdin input and stdout output (to chain them as normal Unix tools)
if [ $# -eq 0 ] ; then
    echo "usage: $0 OpenmsTool -ini OpenmsTool.ini < infile > outfile"
    exit 0
fi
# You'll want to have a tmpfs (RAM + SWAP if needed) disk configured with about half the size of your RAM in /etc/fstab: tmpfs /tmp tmpfs defaults,noatime,mode=1777,nosuid,size=16G 0 0
# This makes for very fast access speeds, in this case for a file collection up to about 16GB. This script makes the OpenMS tools write only to this RAM-disk, and then outputs that file to stdout

# Since /tmp is configured to be a RAM(+SWAP)-disk, let's create a random directory,
TDIR=$(mktemp -d)

# and make sure it gets deleted even if this script terminates unexpectedly.
trap "{ cd - ; rm -rf $TDIR; exit 255; }" SIGINT

# ${cat} reads stdin (binary and text data), this is then echoed into a file called "in", in this fast tmp directory
echo "$(cat)" > $TDIR/in

# $@ are the arguments of this tool, which should be equivalent to the OpenMS line you'd normally use, minus the -in and -out parameters, since those now point to temporary files on a ramdisk
# also redirect OpenMS stdout log messages to stderr, we only want the outfile on stdout of this script
# when the tool completes successfully, spew the outfile to stdout with cat
"$@" -in $TDIR/in -out $TDIR/out 1>&2 && cat $TDIR/out

# remove the temporary directory with everything in it
rm -rf $TDIR
# and get the hell out of here!
exit 0
```

## Run external tools from OpenMS
```
Using *.ttd files OpenMS can be instructed to run external tools (like msconvert from Proteowizard) in a convenient way.
Each *.ttd file can contain one or more <tool> sections, each telling OpenMS how to call the respective tool.
You can then use our TOPP tool

  GenericWrapper

to run the external tool.
GenericWrapper will dynamically change its available '-type' parameter list, depending on the *.ttd files present in this folder.

The name of the *.ttd file does not really matter, but it should be descriptive.

This way you can now easily integrate external tools into TOPPAS, by just adding a GenericWrapper node of the desired '-type'.

===============
== For Users ==
===============

If you want to add a custom *.ttd file (obtainable from our website or other users), simply add it to this folder.
Some tools (like 'mail' on linux), might only be available on certain Operating Systems. In this case you should
place them in the respective subfolder. The folder of this ReadMe and the subfolder matching your Operating System will be
scanned for *.ttd files.
Additionally you can create an environment variable OPENMS_TTD_PATH and use it to point to one (!) custom directory of your choice.
This is useful when upgrading OpenMS to another version while keeping all your custom *.ttd files.

If you encounter a bug, mail to the developers at
  General OpenMS discussion <open-ms-general@lists.sourceforge.net>
, and provide the output of GenericWrapper (ideally with '-debug 10' option enabled) and your input files (if applicable).

After adding/removing *.ttd files you need to restart any open instances of TOPPAS to see the updated list of types for GenericWrapper.


===========================
== For experienced Users ==
===========================

Hints -- read(!):
 - When mapping filenames while building the command line in 'cloptions', wrap them in QUOTES! (to avoid the 'spaces in filenames' problem)
 - Find a good name for <type> - it should be descriptive duplicate names are not allowed

If you want to wrap your own tools and write custom *.ttd files,
a good starting point is the 

  TEMPLATE.ttd_

file. See description inside the file.

The template's suffix is 'ttd_' in order to disregard it as an active *.ttd file.
Make a copy of it and modify to your needs.

Once you are done, place the new *.ttd in either this folder (for all Operating Systems) or the correct subfolder.

You can also have a look at existing wrappers and get inspiration.

A note on using more complicated shell commands (e.g. piping):
  - as we use QProcess to call the external tool, no piping and shell internal commands (such as 'echo' on Windows) are supported
    To work around this you have to specify the command tool itself, e.g.
	
	<path>cmd</path>
	<cloptions>/C "echo ""bla bla"" > testfile"</cloptions>
	
	or
	
	<path>sh</path>
	<cloptions>-c "echo """%2""" > testfile"</cloptions>
                  
	Note that escaping of internal quotes works different on each platform. You need to test this!
```
