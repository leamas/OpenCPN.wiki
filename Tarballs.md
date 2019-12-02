General
-------

The general contract is that a plugin is made up of four kinds of files:

  - The dynamic library(.so/.dll/.dylib), the only mandatory item.
  - Optional helper binaries.
  - Data files
  - Translations

The tarball is the output from *make install* where these files are located
in the [System Install Dir](Terminology#system-install-path). In other words,
the plugin should work as expected if the tarball is extracted on the system.

The plugin installer works by translating these typically read-only paths to
the rw [User Install path](Terminology#user-install-path). For example, on
linux:

    /usr/share/opencpn   =>  ~/.local/share/opencpn
    /usr/bin             =>  ~/.local/bin
    /usr/lib/opencpn     =>  ~/.local/lib/opencpn

The corresponding substitutions are made on other platforms. For this to
work the tarball needs to have a specific layout like in examples below. The example
plugins contains:

  - A mandatory dynamic library oesenc (with platform dependent mutatiosn.)
  - A helper binary oeserverd
  - Data files: SymbolPatch5.xml and license.txt
  - Translations 

Here is just a few file(s) of each kind mentioned; there are mane more of the in the 
actual plugin.


Example macos layout
--------------------

    oesenc_pi-1.2.0-2/OpenCPN.app
        └── Contents
            ├── PlugIns
            │   ├── liboesenc_pi.dylib
            │   └── oeserverd
            ├── Resources
            │   ├── ar_SA.lproj
            │   │   └── opencpn-oesenc_pi.mo
            │   ├── bg_BG.lproj
            │   │   └── opencpn-oesenc_pi.mo
            └── SharedSupport
                └── plugins
                    └── oesenc_pi
                        └── data
                            ├── license.txt
                            └── SymbolPatch5.xml
        

Example flatpak layout
----------------------
oesenc_pi-flatpak-1.2.0/

    ├── bin
    │   ├── ip
    │   ├── oeserverd
    │   └── oeserverd.prog
    ├── lib
    │   └── opencpn
    │       └── liboesenc_pi.so
    ├── manifest.json
    └── share
        ├── locale
        │   ├── ar_SA
        │   │   └── LC_MESSAGES
        │   │       └── opencpn-oesenc_pi.mo
        │   └── ca_ES
        │       └── LC_MESSAGES
        │           └── opencpn-oesenc_pi.mo
        └── opencpn
            └── plugins
                └── oesenc_pi
                    └── data
                        ├── license.txt
                        └── SymbolPatch5.xml

Example Ubuntu layout
---------------------

    oesenc_pi-1.2.0-2_ubuntu-16.04
        usr
        ├── bin
        │   └── oeserverd
        ├── lib
        │   └── opencpn
        │       ├── liboesenc_pi.so
        │       └── libsgllnx64-2.29.02.so
        └── share
            ├── locale
            │   ├── ar_SA
            │   │   └── LC_MESSAGES
            │   │       └── opencpn-oesenc_pi.mo
            │   └── bg_BG
            │       └── LC_MESSAGES
            │           └── opencpn-oesenc_pi.mo
            └── opencpn
                └── plugins
                    └── oesenc_pi
                        └── data
                            ├── license.txt
                            └── SymbolPatch5.xml


Example windows layout
----------------------

    oesenc_pi-1.2.0-2_msvc-10.0.14393
    ├── plugins
    │   ├── oesenc_pi
    │   │   ├── data
    │   │   │   ├── license.txt
    │   │   │   └── SymbolPatch5.xml
    │   │   ├── msvcp140.dll
    │   │   ├── oeserverd.exe
    │   │   └── vcruntime140.dll
    │   └── oesenc_pi.dll
    └── share
        └── locale
            ├── ar_SA
            │   └── LC_MESSAGES
            │       └── opencpn-oesenc_pi.mo
            └── bg_BG
                └── LC_MESSAGES
                    └── opencpn-oesenc_pi.mo
