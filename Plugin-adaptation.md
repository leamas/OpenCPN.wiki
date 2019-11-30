Adapting plugins to the installer
---------------------------------

In order to work with the installer plugins needs to be modified. The
changes includes some general updates & cleanup:

  - Updating to the latest plugin API v 1.16 (as of 5.0.0).
  - Using the new function GetPluginDatadir instead of previous 
    GetpSharedDataLocation(). This is so that the plugin can find it's 
    own data directory even if relocated to a new location.
  - Ensure that LD_LIBRARY_PATH is not overwritten by plugin if it's already set.
  - Use the new find_in_path() function to locate binary helpers as a 
    fallback if hardcoded paths does not work.
  - Ensure that plugin does not link to libraries outside the git tree, in
    particular the msvc opencpn.lib import library.
  - Ensure that plugin is installed in sane paths, in particular on Mac.

And some new code:

  - Build a .tar.gz bundle together with the tradtional installer.
  - Add support for building a plugin metadata XML file.
  - Give the package a more unique name. This is a requirement from 
    deployment sites like bintray where all plugins share a common namespace.
  - Add continous integration support (if not already in place).
  - Add support for building a flatpak plugin.

This list is supposed to be exhaustive -- many plugins are simple enough.

There are two examples on the this process

  - [oesenc_pi](https://github.com/leamas/oesenc_pi/). This is as complicated
    as it gets with binary helpers, extra libs and data. The README.md contains
    more info on the changes.
  - [radar_pi](https://github.com/leamas/radar_pi/) is simpler example, but
    still complex enough to cover most plugin cases.


Testing a new or modified plugin
--------------------------------

The item to test is a tarball. In order to be testable, the tarball must available
on an url and a new catalog containing metadata for the new tarball must be
in place.

The simplest way is to create (manually or using ci scripts) an xml file similar 
to the sources in the [plugins project](https://github.com/opencpn/plugins). Then,
use tooling and docs in the same project to create a complete ocpn-plugins.xml:

     $ git clone https://github.com/OpenCPN/plugins
     $ cp plugins/ocpn-plugins.xml .
  
Now, in the ocpn-plugins.xml copy-paste a new `<plugin version="1">...</plugin>
an existing one as template. Modify the different tags to match the plugin to 
be tested and then copy it to the [user config directory](Terminology#User-config-path)

The modified ocpn-plugins.xml (the catalog) should be installed in the
[User data directory](Terminology#user-config-path) where it will override
the possible system copy.


