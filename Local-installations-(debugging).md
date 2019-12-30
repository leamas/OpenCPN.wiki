## General

It is sometimes possible to use cmake to install plugins directly from the build directory to the locations used by the installer. The intended workflow is

    $ cmake [options]
    $ make
    $ make DESTDIR=[platform dir] install
    - Start opencpn and debug, plugin is installed
    - Exit opencpn
    $ make DESTDIR=[platform dir] uninstall

This workflow has been explored on linux. It offers a much simplified way of debugging compared to the build, package, upload and download mechanics.

## Add uninstall support
In order to make experiments with local installations a working `make uninstall` is required.
First add a file `cmake/uninstall.cmake` like:
```
#  https://gitlab.kitware.com/cmake/community/wikis/FAQ#can-i-do-make-uninstall-with-cmake

if (NOT EXISTS "@CMAKE_BINARY_DIR@/install_manifest.txt")
  message(FATAL_ERROR
      "Cannot find install manifest: @CMAKE_BINARY_DIR@/install_manifest.txt")
endif ()

file(READ "@CMAKE_BINARY_DIR@/install_manifest.txt" files)
string(REGEX REPLACE "\n" ";" files "${files}")
foreach (file ${files})
  message(STATUS "Uninstalling $ENV{DESTDIR}${file}")
  if (IS_SYMLINK "$ENV{DESTDIR}${file}" OR EXISTS "$ENV{DESTDIR}${file}")
    exec_program(
      "@CMAKE_COMMAND@" ARGS "-E remove \"$ENV{DESTDIR}${file}\""
      OUTPUT_VARIABLE rm_out
      RETURN_VALUE rm_retval
      )
    if (NOT "${rm_retval}" STREQUAL 0)
      message(FATAL_ERROR "Problem when removing $ENV{DESTDIR}${file}")
    endif ()
  else ()
    message(STATUS "File $ENV{DESTDIR}${file} does not exist.")
  endif ()
endforeach(file)
```

Then add the following snippet to the end of CMakeLists.txt
```
# uninstall target
if(NOT TARGET uninstall)
    configure_file(
        "${CMAKE_SOURCE_DIR}/cmake/uninstall.cmake.in"
        "${CMAKE_BINARY_DIR}/uninstall.cmake"
        IMMEDIATE @ONLY)

    add_custom_target(uninstall
        COMMAND ${CMAKE_COMMAND} -P ${CMAKE_BINARY_DIR}/uninstall.cmake)
endif()
```

## Linux
 
####  Configuration (cmake)
cmake needs options for CMAKE_INSTALL_PREFIX  when building. How this is handled differs between 
plugins. A typical invocation is 

    `cmake -DCMAKE_INSTALL_PREFIX="/"  ..`

To test before actual use run *make DESTDIR=$PWD/install install*  which will build and install 
into the directory `install/`. There must be no `install/usr` directory; normally there should be
`install/share` and `install/lib`.

#### Installation
After a successful build the plugin can be installed using:

    make DESTDIR=$HOME/.local install

After restarting opencpn the plugin should be available. Uninstall using: 

    make DESTDIR=$HOME/.local uninstall