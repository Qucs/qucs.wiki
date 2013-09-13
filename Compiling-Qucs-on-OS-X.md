Here are my notes on how to compile Qucs 0.0.18 (master) on OS X 10.8.4.

Install the latest XCode and/or Command Line Tools.
The compilation toolchain can be obtained by downloading [XCode](http://developer.apple.com/xcode/), the smaller [Command Line Tools](https://developer.apple.com/downloads/) (free Apple account required). 

I used [Homebrew](http://mxcl.github.com/homebrew/) to install most of the other dependencies. They provide instructions on how to get it setup.

_You can also get the dependencies from [MacPorts](http://www.macports.org/). The available Qucs Port should be updated as soon as there is new stable release of 0.0.17 (volunteers here?)_

## Dependencies:
You need to have Qt4 with Qt3Support. The latest version is Qt 4.8.5.

With Homebrew you need to compile Qt4 to get Qt3Support (the bottled version doesn't have it). 

`brew install qt --with-qt3support`

_The Qt4 official SDK [dmg package](http://qt-project.org/downloads) is also fine. However the current autotools build is based on pkg-config which is by default not available on the official Qt for Mac. There is some initial work with CMake to overcome this limitation._

The OS X shipped pkg-config, autoconf, automake might need and update, you will get complains about versions. (I don't know what are the minimum versions, I had the latest already installed). You also need git for the source code repository.

`brew install pkg-config autoconf automake git`

## Getting the Qucs Source.
The official Qucs repository lives on Sourceforge [Qucs git repo](https://sourceforge.net/p/qucs/git/ci/master/tree/).

There is also a official mirror on Github [fransschreuder/qucs](https://github.com/fransschreuder/qucs).

You can get the master branch with:
<pre>
cd ~
mkdir git; cd git
git clone git://git.code.sf.net/p/qucs/git qucs-git
</pre>


## Compiling the Qucs GUI and tools
With the above dependencies and the code, it is a matter of configure/make/install. Just follow the [Build Development Sources from Git Repository](http://qucs.sourceforge.net/build.shtml).

<pre>
cd ~/git/qucs-git/qucs
sh autogen.sh
./configure --prefix=/usr/local --enable-maintainer-mode
make
make install
</pre>

The GUI should be functional, try to run `/usr/local/bin/qucs`.

There should be also a alias created under **/Applications/qucs**.

However, the core solver still needs to be compiled for simulations to work. 

## Compiling the Qucs core

You might need a newer version of flex for compilation, just `brew install flex`.

To compile qucs-core:
<pre>
cd ~/git/qucs-git/qucs-core/
sh autogen.sh
./configure --prefix=/usr/local --enable-maintainer-mode
make
make install
</pre>

Now the GUI should be able to reach the core solver. **Qucs should be ready to run simulations!**

## Other tools
Qucs can make use ASCO for optimization. It can also use FreeHDL and Icarus Verilog to run digital simulations.
(I'm preparing instructions for these) 

## Qucs Documentation
You need LaTex and ??? not sure... it's been a while I don't compile the documentation

Just like the original instructions
<pre>
cd ~/git/qucs-git/qucs-doc/
sh autogen.sh
./configure --prefix=/usr/local --enable-maintainer-mode
make
make install
</pre>

## OS X package
There are configuration files for PackageMaker under ~/git/qucs-git/qucs/contrib/pm/.

Running them should collect all the installed files into a package.

There is also a uninstall script on the above directory.

## Bundles
The current build already creates bundles for the GUI applications during install.

The build with CMake only bundles: qucs, qucsattenuator, qucstrans