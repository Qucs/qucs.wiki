Here are my notes on how to compile Qucs 0.0.17 on OS X 10.8.2.

Install the latest XCode and Command Line Tools.
Use [Homebrew](http://mxcl.github.com/homebrew/) to install most of the other dependencies. They provide instructions on how to get it setup.

~ not complete ~ work in progress ~

## Dependencies:
We need to compile Qt 4 in order to get the Qt3Support (the bottled version doesn't have it). The current version is Qt 4.8.3.

`brew install qt --with-qt3support`

I haven't tried with the official SDK [dmg package](http://qt-project.org/downloads) for Mac.

The OS X shipped pkg-config, autoconf, automake might need and update (not sure!, I had them already).
`brew install pkg-config autoconf automake`

## Getting the Qucs Source.
The official Qucs repository has not received attention in a while. Currently some activity concerning the Qt4 -> Qt3Support is taking place on the following repository: [fransschreuder/qucs](https://github.com/fransschreuder/qucs).

Either clone or download a tarball of the `qucs-qt4-qt3support` branch.

Place/extract the code somewhere. Something like:
<pre>
cd ~
mkdir build; cd build
clone https://github.com/fransschreuder/qucs.git
git checkout qucs-qt4-qt3support
</pre>

The configure needs some adjustments so that it can find the Qt headers and libraries.
See changes on my branch `qt3support-osx` (haven't pushed yet). Perhaps [fransschreuder/qucs](https://github.com/fransschreuder/qucs) will pull it.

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

The Qucs-core code depends on [adms](http://sourceforge.net/projects/mot-adms/) to compile, which in turn depends on flex for its code generation. amds also makes use of the GD Perl module which might need to be installed.

If you don't want to mess with the shipped Perl, I suggest you to `brew install perl`.

<pre>
brew install gd `#needed by the module`
cd ~/build
wget http://search.cpan.org/CPAN/authors/id/L/LD/LDS/GD-2.46.tar.gz
tar xvfj GD-2.46.tar.gz 
cd GD-2.46
perl Makefile.PL 
make
make test
make install
</pre>

To install adms, follow the step 5 on the adms README. Note that `glibtoolize` is used instead:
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
`# I will install into Homebrew, it makes it easy to link/remove later on`
sh configure --prefix=/usr/local/Cellar/adms/2.30 && make && make install && brew link amds
brew link adms
</pre>

Try `admsXml` on the terminal.

Let's go back to qucs-core. Again following the [original instructions](http://qucs.sourceforge.net/download.html).
<pre>
cd ~/buils/qucs/qucs-core
sh autogen.sh
./configure --prefix=/Users/[username]/local/qucs --enable-maintainer-mode
make && make install
</pre>

Now the GUI should be able to reach the core solver. **Enjoy your Qucs simulations!**

## Documentation
Haven't build them yet...

## OS X bundle
Haven't looked into this yet...

***
That is it for now...