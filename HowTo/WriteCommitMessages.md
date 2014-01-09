= HowTo: Write Commit Messages =

Based on the work of the [http://trac.seqan.de/wiki/HowTo/WriteCommitMessages SeqAn project].

[[PageOutline]]

== Format ==

On every commit to our revision control system please provide a commit message of the following form:

{{{
[CLASS1,CLASS2,...] Short description

Optional long description
}}}

 * The first line starts with an arbitrary number of tags in square brackets, e.g. `[CLASS1]` or `[CLASS1,CLASS2]`.
   See below for a [#PossibleClasses list of classes].
 * These tags are followed by a short description, try to keep the first line below 120 characters, 80 if possible.
 * You can add an optional long description after an empty line.

== Possible Classes ==

 NOP ::
  Only whitespace changes.[[BR]]
  e.g. removed trailing whitespace, replaced tabs by spaces, changed indentation
 DOC ::
  Changes in the user documentation.[[BR]]
  This includes changes to the doxygen documentation, README files etc.
 COMMENT ::
  Changes in the source documentation.[[BR]]
  These changes are not visible to the users.
  This includes `// TODO(${name}):` statements.
 API ::
  Changes to the API.[[BR]]
  These changes classically break backward compatibility.[[BR]]
  e.g. renaming of function names, changing of function parameter order.[[BR]]
  This tag is to be used for the C++ API only! For changes to the interface of executables (TOPP/UTILS tools) use "IOFORMAT"!
 INTERNAL ::
  Changes in the implementation.[[BR]]
  These changes do not influence the public the API.[[BR]]
  e.g. renaming of variable names, simplification of code
 FEATURE ::
  A user-visible feature.[[BR]]
  e.g. extension of an interface, measurable performance improvement[[BR]]
  ''If the change is also API breaking the classes FEATURE '''and''' API must be used.''
 FIX ::
  Bug removal.[[BR]]
  If one or more bugs from the ticket tracker are removed then this should be written as `[FIXED-#7,#35]` where `#7` and `#35` are ticket numbers.
 TEST ::
  Addition or changes of tests.[[BR]]
  All code changes that are accompanied with tests must provide the original and the TEST class.[[BR]]
  Don't consider this as a coercion but as a privilege to use both classes!
 FORMAT ::
  Changes to the supported file formats.[[BR]]
  All changes related to XML formats should be marked with this tag, e.g., a new format was added to OpenMS or the version of an existing format is increased.[[BR]]
  Also changes relating the general support of an existing format should be added here (e.g., support for storing mzq).
 PARAM ::
  Change to the parameters of a program or algorithm.[[BR]]
  In general every change to parameters stored in the Param class should be marked with this tag.[[BR]]
  e.g. changes to the params a program or algorithm accepts, change to the documentation of the parameter [[BR]]
 IO ::
  Changes to the in- or output parameters of tools.[[BR]]
  For instance if a new in- or output parameter was added (e.g., a tool outputs an additional file with different information).[[BR]]
  Also, changes to file restrictions (e.g. "-in" restrictions to "mzML only") should be marked with this tag.[[BR]]
  This tag usually implies [DOC] as such changes should always be well documented in the code as well as in the user documentation.
 LOG ::
  Change of output for developers or very advanced users.[[BR]]
  This is the output that is meant for debugging or detailed introspection that is excluded from `CLI`.[[BR]]
  Such output is usually printed to `stderr`.
 GUI ::
  Changes to the look and feel of GUI components (e.g., changing a label, new 2D view or another font). Use this tag in combination with other tags (e.g., FIX or FEATURE).
 RESOURCE ::
  Updates to resource files like the controlled vocabularies.
 BUILD ::
  Changes to the build system.

=== Other locations ===

 For other targets in the SVN use these (self-explanatory) tags:

 WEBSITE ::

 WININSTALLER ::

== Examples ==

=== Example: API Changes ===

API change with tests and detailed description of changes.

{{{
[API,TEST] Large changes of Feature class 

This is a large patch that mostly updates the feature module:
 
 * a detailed list of all changes
}}}

=== Example: Bug Fixes ===

A fix that solves two tickets:

{{{
[FIX-#240,#356] Fixed bugs in the Logging classes.

Quite involved fix that allows improves the logging classes.
}}}

A fix that does not have a ticket:

{{{
[FIX] Fixed unreported error in KERNEL/MSSpectrum.h.

A detailed description of the bug and how it was resolved.
}}}

A fix that corrects a previous commit:

{{{
[FIX] Fixed error introduced in [9758].

A short description of the problem introduced in the commit.
}}}

=== Example: Internal Changes ===

An internal change, reordering of code without changing the public API.

{{{
[INTERNAL] Moving private code out of MapAlignerBase to a separate class.
}}}

An internal change might include test and improved comments.

{{{
[INTERNAL,TEST,COMMENTS] Restructured MapAligner classes.

Restructured the whole internal structure of the classes, adding a large number of tests
and improving the source-level documentation.  
}}}

=== Example: Changes To Params and Logging ===

Changes to the command parameters exposed by an algorithm or tool:

{{{
[PARAM] Updated parameter documentation and constraints for parameter X.
}}}

Changes to logging in an app:

{{{
[LOG] Improved logging in MapAlignerPoseClustering.

Much more detailed logging allows easier debugging.  Part of this should probably be
commented out before the next stable release once the dust has settled and most
bugs have been removed.
}}}