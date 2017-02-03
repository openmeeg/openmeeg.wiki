
* Why do the installed OpenMEEGConfig.cmake does not include absolute path ? is that wanted for some reason ([relocatable](https://cmake.org/cmake/help/git-master/manual/cmake-packages.7.html#id19)?,.. ?) or bug? : for ex:

> \# The OpenMEEG include file directories.

> set(OpenMEEG_INCLUDE_DIRS "include/openmeeg;/usr/include/vtk;/usr/include")

* Do we keep the name "OpenMEEG-superproject" ? or change as suggested there:

> CMakeLists.txt:project(OpenMEEG-superProject ${PROJECT_VERSION})  \# XXX don't call it super project

