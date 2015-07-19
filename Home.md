## Introduction

**Sourcetool** is a utility-addin for:

1. Extracting and loading source code from and to Excel workbooks, templates and add-ins
2. Comparing source code between different versions of above
3. Committing, updating, reverting and comparing source code into a version
   control system different from vss (currently only svn through tortoisesvn is
   supported)

Most of the functionality builds upon Rob Boveys famous **CodeCleaner** addin,
which was abused as a "SourceStripper" here.

The various functions can be accessed in the VBA IDE from the toolbar "Source":

[[/images/clip_image002.jpg|alt=Image toolbar]]

* The first button is used to open a project or a selected component of a
	project (common module, class module or userform). When opening, a folder
	selection dialog allows to choose the directory where to load the components
	from, saving is automatically done into a folder called <excelfilename>.src in
	the same directory as the Excel file:
	
	[[/images/clip_image004.jpg|alt=Dialog select project]]

* The second button is used to save a project or a selected component of a
	project (common module, class module or user form).
* The third button allows to select a different version of the selected project
	(this only works for projects as a whole) and shows the differences using a
	pre-configured difference viewer (currently winmerge 2.4.6).

After the separator, the rest of buttons are all used for version control:

* The fourth button invokes the tool to check for differences between the
	current copy (in memory) of the whole project or selected component with the
	base version in the repository.
* The fifth button updates the whole project or selected component from the
	repository, notifying any conflicts.
* The sixth button commits the whole project or selected component to the
	repository, asking for a log message before.
* Finally, the seventh button reverts the whole project or selected component
	from the repository.
