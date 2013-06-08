Here are my notes on how to compile Qucs 0.0.17 on OS X 10.8.2.

Install the latest XCode and Command Line Tools.
I use [Homebrew](http://mxcl.github.com/homebrew/) to install most of the other dependencies. They provide instructions on how to get it setup.

_You can also get the dependencies from [MacPorts](http://www.macports.org/). The available Qucs Port should be updated as soon as we get a new stable release of 0.0.17_

## Dependencies:
We need to have Qt4 with Qt3Support. The latest version is Qt 4.8.4.

With Homebre you have to compile Qt4 to get Qt3Support (the bottled version doesn't have it). 

`brew install qt --with-qt3support`

I haven't Qt4 for Mac from the official SDK [dmg package](http://qt-project.org/downloads). I expect it to have Qt3Support in it.

The OS X shipped pkg-config, autoconf, automake might need and update (not sure!, I had them already installed).
`brew install pkg-config autoconf automake`

## Getting the Qucs Source.
The official Qucs repository has not received attention in a while. Currently some activity concerning the Qt4 -> Qt3Support is taking place on the following repository: [fransschreuder/qucs](https://github.com/fransschreuder/qucs).

Either clone or download a tarball of the `qucs-qt4-qt3support` branch.

Place/extract the code somewhere. Something like:
<pre>
cd ~
mkdir build; cd build
git clone https://github.com/fransschreuder/qucs.git
git checkout qucs-qt4-qt3support
</pre>


## Compiling the Qucs GUI
With the above adjustments, just configure, compile and install. Just follow the [original instructions](http://qucs.sourceforge.net/download.html).

<pre>
cd qucs/
sh autogen.sh
./configure --prefix=/Users/[username]/local/qucs --enable-maintainer-mode
make && make install
cd ..
</pre>

The GUI should be functional, try to run `/Users/[username]/local/qucs/qucs.app/Contents/MacOS/qucs`

## Compiling the Qucs core

The Qucs-core code depends on [adms](http://sourceforge.net/projects/mot-adms/) to compile. 

Loosely follow step 5 on the adms README. Note that `glibtoolize` is used instead:
<pre>
cd ~/build
wget http://downloads.sourceforge.net/project/mot-adms/adms-source/2.3/adms-2.3.0.tar.gz
tar xvfz adms-2.3.0.tar.gz
cd adms_2.30_1180
autoheader 
aclocal
glibtoolize --force --ltdl -c
automake -a -c 
autoconf
chmod +x ./configure
chmod +x auxconf/install-sh 
`# I will install into Homebrew, it makes it easy to link/remove later on`
./configure --prefix=/usr/local/Cellar/adms/2.30 && make && make install && brew link adms
</pre>

Try `admsXml` on the terminal.

Let's go back to qucs-core. Again following the [original instructions](http://qucs.sourceforge.net/download.html).
It depends on a newer version of flex for compilation, just `brew install flex`.

<pre>
cd ~/buil/qucs/qucs-core
sh autogen.sh
./configure --prefix=/Users/[username]/local/qucs --enable-maintainer-mode
make && make install
</pre>

Now the GUI should be able to reach the core solver. **Enjoy your Qucs simulations!**

## Qucs Documentation
Just like the original instructions
<pre>
cd ~/build/qucs/qucs-doc/
sh autogen.sh 
./configure --prefix=/Users/[username]/local/qucs --enable-maintainer-mode
make && make install
</pre>

## OS X bundle
Haven't looked into this yet...

***
That is it for now...