General
-------

The general contract is that a plugin is made up of four kinds of files:

  - The dynamic library(.so/.dll/.dylib), the only mandatory item.
  - Optional helper binaries.
  - Data files
  - Translations

The tarball is the output from *make install* where these files are located
in the [System Install Dir](Terminology.md#system-install-path). In other words,
the plugin should work as expected if the tarball is extracted on the system.

The plugin installer works by translating these typically read-only paths to
the rw [User Install path](Terminology.md#user-install-path). For example, on
linux:

    /usr/share/opencpn   =>  ~/.local/share/opencpn
    /usr/bin             =>  ~/.local/bin
    /usr/lib/opencpn     =>  ~/.local/lib/opencpn

The corresponding substitutions are made on other platforms. For this to
work the tarball needs to have a specific layout like in examples below.


Example macos layout
--------------------

    oesenc\_pi-1.2.0-2/OpenCPN.app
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
oesenc\_pi-flatpak-1.2.0/

    ├── bin
    │   ├── ip
    │   ├── oeserverd
    │   └── oeserverd.prog
    ├── lib
    │   └── opencpn
    │       └── liboesenc\_pi.so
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

    oesenc\_pi-1.2.0-2\_ubuntu-16.04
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

    oesenc\_pi-1.2.0-2\_msvc-10.0.14393
    ├── plugins
    │   ├── oesenc\_pi
    │   │   ├── data
    │   │   │   ├── license.txt
    │   │   │   └── SymbolPatch5.xml
    │   │   ├── msvcp140.dll
    │   │   ├── oeserverd.exe
    │   │   └── vcruntime140.dll
    │   └── oesenc\_pi.dll
    └── share
        └── locale
            ├── ar_SA
            │   └── LC_MESSAGES
            │       └── opencpn-oesenc_pi.mo
            └── bg_BG
                └── LC_MESSAGES
                    └── opencpn-oesenc_pi.mo
