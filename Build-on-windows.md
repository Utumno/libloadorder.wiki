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

NB: I am using Visual Studio 2013

The above procedure builds a libloadorder.lib. _**To build the dlls**_ you have to right
click on solution > Configuration Manager > change to
a _Release_ build (or from toolbar) - the default (_Debug_) build will fail screaming:

> 2>LINK : fatal error LNK1104: cannot open file 'libboost_filesystem-vc120-mt-sgd-1_58.lib'

(note the 1.58 boost version, recommended since I wrote this guide).

I asked about this [here](
http://stackoverflow.com/questions/29809014/2link-fatal-error-lnk1104-cannot-open-file-libboost-filesystem-vc120-mt-sgd)

Still the dlls are not the same size as those posted by wrinkly ninja (see for instance
https://github.com/wrye-bash/wrye-bash/commit/b79a4c2d23348c8824cc7a22e9b55b37a1abae8b)

Investigating...
