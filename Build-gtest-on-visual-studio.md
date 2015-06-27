In libloaorder readme we [read](https://github.com/WrinklyNinja/libloadorder/blob/ddb53c7dd99e7e186d1fee84a2fff587cadfb7a5/README.md)

> Just generate an MSVC solution using Google Test's CMake config,
and build the gtest-main project.

I do not know why it is not advised to use the msvc solutions that
come _with_ gtest (in `gtest-1.7.0\msvc`) but let's build this using CMake:

1. run CMake (from start menu for instance) specify the paths then hit configure:

  ![paths and variables](images/cmake-google-test-paths+configure.jpg)
  I specified the output directory as `build` - could not find standard
  practices on this

2. Specify the python path then rehit configure:

  ![python cmake](images/cmake-Python.jpg)

3. Finally hit generate. This will create MSVS solution files in gtest-1.7.0/build
  directory.

4. Doubleclick on `gtest.sln` and build it in Visual Studio - both release and debug
are useful I think but I only built release.
Go to `build/Release` folder grab gtest.lib and gtest_main.lib _and drop them into
gtest-1.7.0/._ This last step will make CMake for libloadorder pick them up.

Best practices are on the TODO list
