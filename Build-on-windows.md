Sparing the time to others like me who did not use CMake before.

0. Clone libloadorder, and libespm to the same directory - note that for forks
you should [add the original project as a remote](
https://robots.thoughtbot.com/keeping-a-github-fork-updated):

 ```
Welcome to Git (version 1.9.5-preview20141217)

MrD@MRSD /c/Dropbox/eclipse_workspaces/c++/_LIBLO
$ git clone git@github.com:WrinklyNinja/libespm.git
Cloning into 'libespm'...
$ git clone git@github.com:Utumno/libloadorder.git
Cloning into 'libloadorder'...
$ cd libloadorder
MrD@MRSD /c/Dropbox/eclipse_workspaces/c++/_LIBLO/libloadorder (master)
$ git remote add upstream git@github.com:WrinklyNinja/libloadorder.git
$ git pull upstream
$ git rebase upstream/master
 ```

1. Download and install CMake: http://www.cmake.org/download/
2. Download Boost 1.58.0: http://sourceforge.net/projects/boost/files/boost/1.58.0/.
Unzip it. It's half a Gigabyte. You have to perform the following hocus pocus to build it
(in cmd, in the folder where you unzipped it):
 ```
> bootstrap.bat
> b2 toolset=msvc threadapi=win32 link=static runtime-link=static variant=release address-model=32 --with-filesystem --with-locale --with-regex --with-system --with-iostreams
 ```

3. Download Google Test:
https://code.google.com/p/googletest/downloads/detail?name=gtest-1.7.0.zip.
You must build it: https://github.com/Utumno/libloadorder/wiki/Build-gtest-on-visual-studio

Now on to generating MSVS project files for liblo (some info from
http://www.opentissue.org/mediawiki/index.php/Using_CMake).

_NB: I am using Visual Studio 2013_

4. Run CMake (for instance from the start menu) and point it to source and
build dirs:

  ![paths and variables](images/paths.jpg)
  Then click configure, let it create the build dir and choose:

  ![msvc2013](images/generator.jpg)
 if you want to respecify these options go to File > Delete Cache.
 It will error out as it can't find boost and warn that it can't find GTEST too.
 So add the `BOOST_ROOT` (_case sensitive_) variable of type PATH - point it to
 the folder that contains `boost.png`. Also add the `GTEST_ROOT` variable
 pointing it to, well, the root of your gtest unzip. Finally check
 `BUILD_SHARED_LIBRARIES` if you want to build the dlls (you want) - otherwise
 VS will build a libloadorder.lib.

 Reclick configure again - get:

 ![paths and DONE](images/configuring-done-PATHS.jpg)

 Pheeew.

5. Hit Generate

6. Done ! Double click`libloadorder\build\libloadorder.sln`.

Notes:

- First time I tried (I had no gtest) the default (_Debug_) build failed screaming:

 > 2>LINK : fatal error LNK1104: cannot open file
'libboost_filesystem-vc120-mt-sgd-1_58.lib'

 I asked about this [here](
http://stackoverflow.com/questions/29809014/2link-fatal-error-lnk1104-cannot-open-file-libboost-filesystem-vc120-mt-sgd)

 It was solved by changing the Debug build to a _Release_ build.

- Both the BUILD_SHARED_LIBRARIES=ON and OFF debug builds fail for me to build
the tests - I guess because I do not link to the debug version of gtest. Still
unfortunately the Release build of the tests fails also for the (interesting)
case of BUILD_SHARED_LIBRARIES=ON.

  ```
3>------ Build started: Project: tests, Configuration: Release Win32 ------
3>  Building Custom Rule C:/Dropbox/eclipse_workspaces/c++/_LIBLO/libloadorder/CMakeLists.txt
3>  CMake does not need to re-run because C:\Dropbox\eclipse_workspaces\c++\_LIBLO\libloadorder\build\CMakeFiles\generate.stamp is up-to-date.
3>  main.cpp
3>C:\Dropbox\eclipse_workspaces\c++\_LIBLO\libloadorder\src\tests/fixtures.h(116): warning C4244: 'argument' : conversion from 'std::streamoff' to 'unsigned int', possible loss of data
3>main.obj : error LNK2019: unresolved external symbol "public: __thiscall liblo::Plugin::Plugin(class std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> > const &)" (??0Plugin@liblo@@QAE@ABV?$basic_string@DU?$char_traits@D@std@@V?$allocator@D@2@@std@@@Z) referenced in function "protected: virtual void __thiscall OblivionOperationsTest::AssertInitialState(void)const " (?AssertInitialState@OblivionOperationsTest@@MBEXXZ)
3>main.obj : error LNK2019: unresolved external symbol "public: class std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> > __thiscall liblo::Plugin::Name(void)const " (?Name@Plugin@liblo@@QBE?AV?$basic_string@DU?$char_traits@D@std@@V?$allocator@D@2@@std@@XZ) referenced in function "protected: virtual void __thiscall OblivionOperationsTest::AssertInitialState(void)const " (?AssertInitialState@OblivionOperationsTest@@MBEXXZ)
3>main.obj : error LNK2019: unresolved external symbol "public: bool __thiscall liblo::Plugin::IsValid(struct _lo_game_handle_int const &)const " (?IsValid@Plugin@liblo@@QBE_NABU_lo_game_handle_int@@@Z) referenced in function "protected: virtual void __thiscall OblivionOperationsTest::AssertInitialState(void)const " (?AssertInitialState@OblivionOperationsTest@@MBEXXZ)
  ```

- You can see the build output and the CMake generated files in this branch:

  [`https://github.com/Utumno/libloadorder/tree/msvc`](
https://github.com/Utumno/libloadorder/tree/msvc)

- The dlls are not the same size as those posted by wrinkly ninja (see for instance
https://github.com/wrye-bash/wrye-bash/commit/b79a4c2d23348c8824cc7a22e9b55b37a1abae8b)
but this seems normal.
