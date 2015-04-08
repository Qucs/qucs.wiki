
# Build Instructions - Windows 8.1 - MinGW 4.8.2 - Qt 4.8.6

This page contains instructions on how to build and install with the Autotools and CMake build systems.
The install path can be any of your choice, were we use ``C:\qucs-auto\`` and ``C:\qucs-cmake`` to make a distinction. 

Tested with [Windows 8.1 Enterprise 90-day evaluation version](http://technet.microsoft.com/en-US/evalcenter/hh699156.aspx?ocid=wc-mscom-ent), installed on a [Virtual box instance](instructions http://betanews.com/2013/10/21/install-windows-8-1-on-oracle-virtualbox/).

# Dependencies

## MinGW compiler

* Use the same version used to compile the Qt libraries.

* Compiler of choice (for Qt 4.8.6) [i686-4.8.2-release-posix-dwarf-rt_v3-rev3.7z](http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/4.8.2/threads-posix/dwarf/i686-4.8.2-release-posix-dwarf-rt_v3-rev3.7z/download)

* Get a tool to extract the compressed file, [7-Zip](http://www.7-zip.org/) for instance.

* Extract it to `C:\`

* Add `C:\mingw32\bin` to the Windows `PATH` environment variable

## Qt

* We will be using a snapshot release of Qt 4.8.6.
  This version is compiled against the above MinGW 4.8.2.

* Download the latest snapshot/or stable release if available [http://download.qt-project.org/official_releases/qt/4.8/4.8.6/] - 326MB

* Execute the installer
 
* When asked, point the Qt installer to the location of MinGW in `C:\mingw32`

* Add it to path

* Make sure `C:\Qt\4.8.6\bin` is on the `PATH`

## Git

* [Git for Windows](http://git-scm.com/downloads). Only in case you want to clone the repository.

* Note that Git on Windows provides also `flex`, `bison`.
  In case you want to use these tools you to have add `C:\Program Files (x86)\Git\bin` to the Windows `PATH`.

## Get pre-compiled `gperf` and `admsXml`

* From the [GnuWin](http://www.gnuwin32.sourceforge.net/) project, download [gperf 3.0.1](http://www.gnuwin32.sourceforge.net/packages/gperf.htm)

* From the [NGspice adms how-to](http://ngspice.sourceforge.net/admshowto.html), download [admsXml 2.3.0](http://ngspice.sourceforge.net/adms2/adms-admsXml-Win32-bin.zip)

* Extract both packages.

* Locate `gperf.exe` and  `admsXml.exe`.
* Copy them into `C:\mingw32\bin`.

---

# Get the Qucs source code

Either (1) clone the Git repository or (2) download a repository snapshot.

## Clone repository

```
  cd \
  mkdir git; cd git
  git clone git://git.code.sf.net/p/qucs/git qucs
```

## Repository snapshot

* Download a snapshot from the repository:

* <https://sourceforge.net/p/qucs/git/ci/master/tarball>

* Extract to `C:\git\qucs\`


---

# Build with Autotools / MSYS


## Install MSYS terminal and further development tools

* Download and run [mingw-get installer](http://www.mingw.org/wiki/Getting_Started)
  
* Select `mingw-developer-tool`, _apply changes_ to install

* When asked point to the installation to `C:\mingw32`
  
* Make sure  `C:\mingw32\bin` is on the Windows `PATH`

* You might need to include `C:\mingw32\msys\1.0\bin` to path (for flex, bison)

* Copy `gperf.exe`, `admsXml.exe` into `C:\mingw\bin`

* Launch `C:\mingw32\msys\1.0\msys.bat`

*  run `mount -r  C:/mingw32   /mingw` (you might need to use the long format options style `mount --replace  C:/mingw32   /mingw`)


## Build Qucs GUI (and tools)

```
  export QTDIR=/c/Qt/4.8.6/
  cd /c/git/qucs/qucs
  sh autogen.sh
  ./configure --enable-maintainer-mode --prefix=/c/qucs-auto/
  make
  make install
```

## Build Qucs Core

```
  cd /c/git/qucs/qucs-core
  sh bootstrap.sh
  ./configure --enable-maintainer-mode --with-mkadms=/mingw/bin/admsXml.exe --prefix=/c/qucs-auto/
  make
  make install
```

After `install`, remember to copy `amdsXml.exe` also into `C:\qucs-auto\bin` so it can be used by Qucs.


# Test

From the MSYS terminal

```
  export QUCSDIR=c:\qucs-auto
  /c/qucs-auto/bin/qucs
```

* To launch from Windows Explorer it will be necessary to add a Windows environment variable `QUCSDIR=c:\qucs-auto`.


---

# Build with Cmake / `cmd` terminal



## Build Qucs GUI (and tools)


Open a `cmd` window

```
  cd C:\git\qucs\qucs
  mkdir build
  cd build
  cmake .. -G "MinGW Makefiles" -DCMAKE_INSTALL_PREFIX=C:\qucs-cmake
  make install
```

## Build Qucs Core

```
  cd C:\git\qucs\qucs-core
  mkdir build
  cd build
  cmake .. -G "MinGW Makefiles" -DCMAKE_INSTALL_PREFIX=C:\qucs-cmake
  make install
```

* In case `admsXml.exe` is not found, let CMake know about its location with `-DADMSXML_DIR=C:\MinGW\bin`

* After `install`, remember to copy `amdsXml.exe` also into `C:\qucs-cmake\bin` so it can be used by Qucs.


# Test

From the `cmd` terminal

```
  set QUCSDIR=c:\qucs-cmake
  c:\qucs-cmake\bin\qucs.exe
```

* To lauch from Windows Explorer it will be necessary to add a Windows environemnt variable `QUCSDIR=c:\qucs-cmake`.

---

# Debug

The debug messages on Windows are normally sent to the debugger, not the console. Qucs has a redirection routine to handle the situation (see `qucs/main.cpp` method `qucsMessageOutput`). 

The user has to install the [DebugView](http://technet.microsoft.com/en-us/sysinternals/bb896647.aspx) tool to intercept the debug messages from Qucs. Open DebugView before running Qucs. It should capture the debug messages that are normally printed to the console on Linux/OSX.

# Final notes

* Note that the `CMakeLists.txt` files can be used as projects on the QtCreator IDE. It makes it easier for new contributors.

