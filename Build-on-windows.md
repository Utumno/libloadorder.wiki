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
 [Creating a pull request to update the fork from the github web gui](
http://stackoverflow.com/q/7244321/281545) is just noise to me.
1. Download and install CMake: http://www.cmake.org/download/
2. Download Boost 1.56.0: http://sourceforge.net/projects/boost/files/boost/1.56.0/.
Unzip it. It's half a Gigabyte. You have to perform the following hocus pocus to build it
(in cmd, in the folder where you unzipped it):
 ```
> bootstrap.bat
> b2 toolset=msvc threadapi=win32 link=static runtime-link=static variant=release address-model=32 --with-filesystem --with-locale --with-regex --with-system --with-iostreams
 ```

3. Download Google Test:
https://code.google.com/p/googletest/downloads/detail?name=gtest-1.7.0.zip.
You must build it - did not go into this.

Now on to generating MSVS project files(some info from
http://www.opentissue.org/mediawiki/index.php/Using_CMake).

4. Run CMake (for instance from the start menu) and point it to source and
build dirs:

  ![paths and variables](images/paths.jpg)
  Then click configure, let it create the build dir and choose:

  ![msvc2013](images/generator.jpg)
 if you want to respecify these options go to File > Delete Cache. Add the
`BOOST_ROOT` (_case sensitive_) variable of type PATH - point it to the folder
that contains `boost.png` - see the first pic. Reclick configure again - get:
 ```
Boost version: 1.56.0
Found the following Boost libraries:
  locale
  regex
  filesystem
  system
  iostreams
Could NOT find GTest (missing:  GTEST_LIBRARY GTEST_INCLUDE_DIR GTEST_MAIN_LIBRARY)
Configuring done
 ```
 Could not find GTest cause I did not build it.

5. Hit Generate

6. Done ! Double click`libloadorder\build\libloadorder.sln`.

NB: I am using Visual Studio 2013 - the above procedure builds a libloadorder.lib.
Still not found how to build the dlls.