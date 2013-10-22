Here is a TODO list for the OM developers: (Check as well TODO flags in the code)


Major:
======

- compute high resolution FEM forward problems for non-nested geometries and validate BEM results taking the FEM as reference.

Minor:
======

CMake
-----
- Modify tests/CMakeLists.txt for comparing the non nested models NNa1, NNb1 and NNc1 when the user did not specify (USE_VTK). (( These non-nested models are run but not compared with analytical solutions (due to the architecture of the file tests/CMakeLists.txt) ))
- In tests/CMakeLists.txt: Making EPS parameter (tolerance) smaller when the geometry precision increases (Head1, Head2, Head3), so that less tests will be supposed to fail, and more accurate tests for bigger problems.
- Solve CMake warnings at configuration step, such as CPack.cmake included twice (clapack/CMakeLists.txt)

Cpp
---
- Decide weather or not we keep vertex normals associated to vertices (memory expense ?).
- tools/make_nerve.cpp check if it works and gives the same results as before.
- Solve compiler warnings

Files
-----
- check the tests/initialTest/Head1* matrices which may contain small errors. (I(Emmanuel) generated those before correcting a bug in operators).

Continuous integration
----------------------
- put the content of the Jenkins/jobs in script inside ci/ folder, check the cdash part and then remove the pipol folder.
