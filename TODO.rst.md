Here is a TODO list for the OM developers: (Check as well TODO flags in the code)


Major:
======

- compute high resolution FEM forward problems for non-nested geometries and validate BEM results taking the FEM as reference.

Minor:
======

CMake
-----
- Add option for removing clapack tests if wanted
- Option Use_VTK is only visible in Toggle CMake mode
- Modify tests/CMakeLists.txt for comparing the non nested models NNa1, NNb1 and NNc1 when the user did not specify (USE_VTK). (( These non-nested models are run but not compared with analytical solutions (due to the architecture of the file tests/CMakeLists.txt) ))
- In tests/CMakeLists.txt: Making EPS parameter (tolerance) smaller when the geometry precision increases (Head1, Head2, Head3), so that less tests will be supposed to fail, and more accurate tests for bigger problems.
- Solve CMake warnings at configuration step

Cpp
---
- Decide wheather or not we keep vertex normals associated to vertices (memory expense ?).
- tools/make_nerve.cpp check if it works and gives the same results as before.
- Solve compiler warnings

Files
-----
- src/inversers.h has been deleted since we decided to drop the inverse problem part in OpenMEEG. 
  Mistake: the GMres solver has been deleted, it might be useful for very very large adjoint problem. (see src/gain.h:79)

- license: it is written: 
"
The OpenMEEG software is a C++ package for solving the forward/inverse
problems of electroencephalography and magnetoencephalography.
"
change into
"
The OpenMEEG software is a C++ package for solving the forward
problems of electroencephalography and magnetoencephalography.
"
since inverse part has been removed.

- check the tests/initialTest/Head1* matrices which may contain small errors. (I(Emmanuel) generated those before correcting a bug in operators).

Continuous integration
----------------------
- put the content of the Jenkins/jobs in script inside ci/ folder, check the cdash part and then remove the pipol folder.
