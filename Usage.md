## Usage

The first thing to do is to save the sources of the project by clicking the
second button. This should create a directory called _<Workbook/AddinName>.src_
with all components of your project as text files in it (named _*.bas_ for plain
modules, _*.cls_ for classes, _*.frm/*.frx_ for userforms and _*.xwk_ for the
Workbook's and Worksheet's code). So essentially everything you would get when
exporting your components individually. 

Then you should import BOTH the _Workbook/Addin_ AND the _<Workbook/AddinName>.src_
folder into a repository of your choice (on Sourceforge.net or your
private/local one (that's when you need to download SVN itself, in case you
don't want/need a repository for yourself, forget the SVN download, Tortoise is
enough).

After that, DELETE the _Workbook/Addin_ AND the _*.src_ folder (or better, move them
into a safe place, if the following checkout fails). Once you have deleted these
files/folder, then CHECKOUT the files you have just imported into the folder (or
any other folder, but that means you're changing the location of your
addin/workbook).

Bear in mind, this is ALL still done OUTSIDE the **Sourcetool**, using plain
TortoiseSVN functionality.  Now you're ready to use the **SourceTool**: Simply edit
your project in the way you were used to, once finished click the commit button
on the sourcetool toolbar in the VBA-IDE (button six) and you'll be presented
the Tortoise commit dialog, showing either:

1. All the components that changed since the last update (in case you selected
   the project node)
2. Just the component that you selected (if changed, if it's up to date,
   Tortoise will tell you so)

Updating your Project/single Component is done by pressing the fifth button,
which downloads the latest version from the repository and imports the component
file(s) into your project.


## Known Issues/Limitations

If a generic (shell called) version client shall be used, further entry dialogs
(e.g. for entering the log messages) have to be added.


## Points of Interest

* The great version tool [subversion](http://subversion.tigris.org) and its cool Windows Explorer-based client
  [tortoiseSVN](http://tortoisesvn.tigris.org) , which I use now heavily for VBA source code versioning.

* Also see [Rob Bovey's site](http://www.appspro.com) with the **CodeCleaner** addin (now also available as a
  COM component) that forms the basis for the source code saving.