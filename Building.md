## How to build libslax

Building libslax invokes four steps: 
- installing prerequisite software
- downloading software
- building libslax binaries
- installing libslax

### Prerequisites

libslax, like any complex piece of software, depends on a number of
other software packages.  On many systems, these packages are already
installed, but some systems require manual installation of some
prerequisites.

#### Prerequisites for Cygwin

- Under category "Devel", install the packages make, gcc, bison, and
libxml2-devel.

- Under category "GNOME", install the package libxslt-devel.

- Under category "Web" or "Net", install the package libcurl-devel.

#### Prerequisites for Ubuntu

- Install libxml2-dev and libxslt-dev.

### Retrieving the source code

[Note: for Solaris users, the "tar" command lacks the "-z" flag,
so you'll need to substitute "gzip -dc `file` | tar xf -" instead of
"tar -zxf `file`".]

You can retrieve the source for libslax in two ways:

A) Use a "distfile" for a specific release.  We use
github to maintain our releases.  Visit
[github release page](https://github.com/Juniper/libslax/releases)
to see the list of releases.  To download the latest, look for the
release with the green "Latest release" button and the green
"libslax-RELEASE.tar.gz" button under that section.

After downloading that release's distfile, untar it as follows:

<pre>
tar -zxf libslax-RELEASE.tar.gz
cd libslax-RELEASE
</pre>

B) Use the current build from github.  This gives you the most recent
source code, which might be less stable than a specific release.  To
build libslax from the git repo:

<pre>
git clone https://github.com/Juniper/libslax.git
cd libslax
</pre>

### Building libslax

To build libslax, you'll need to set up the build, run the `configure`
script, run the `make` command, and run the regression tests.

The following is a summary of the commands needed.  These commands are
explained in detail in the rest of this section.

<pre>
sh bin/setup.sh
cd build
../configure
make
make test
sudo make install
</pre>

#### Setting up the build

[If you downloaded a distfile, you can skip this step.]

Run the "setup.sh" script to set up the build.  This script runs the
"autoreconf" command to generate the `configure` script and other
generated files.

<pre>
sh bin/setup.sh
</pre>

Note: We're are currently using autoreconf version 2.69.

#### Running the `configure` Script

Configure (and autoconf in general) provides a means of building
software in diverse environments.  Our configure script supports
a set of options that can be used to adjust to your operating
environment. Use "configure --help" to view these options.

We use the "build" directory to keep object files and generated files
away from the source tree.

To run the configure script, change into the `build` directory, and
run the `configure` script.  Add any required options to the
"../configure" command line.

<pre>
% cd build
% ../configure
</pre>

By default, libslax installs architecture-independent files, including
extension library files, in the /usr/local directories. To specify an
installation prefix other than /usr/local for all installation files,
include the --prefix=prefix option and specify an alternate
location. To install just the extension library files in a different,
user-defined location, include the --with-extensions-dir=dir option
and specify the location where the extension libraries will live.
 
<pre>
% cd build
% ../configure [OPTION]... [VAR=VALUE]...
</pre>

#### Running the `make` command

Once the `configure` script is run, build the images using the `make`
command:

<pre>
% make
</pre>

#### Running the Regression Tests

libslax includes a set of regression tests that can be run to ensure
the software is working properly.  These test are optional, but will
help determine if there are any issues running libslax on your
machine.  To run the regression tests:

<pre>
% make test
</pre>

### Installing libslax

Once the software is built, you'll need to install libslax using the
"make install" command.  If you are the root user, or the owner of the
installation directory, simply issue the command:

<pre>
% make install
</pre>

If you are not the "root" user and are using the `sudo` package, use:

<pre>
% sudo make install
</pre>

Verify the installation by viewing the output of "slaxproc --version":

<pre>
% slaxproc --version
libslax version 0.16.6
Using libxml 20900, libxslt 10128 and libexslt 817
slaxproc was compiled against libxml 20900, libxslt 10128 and libexslt 817
libxslt 10128 was compiled against libxml 20900
libexslt 817 was compiled against libxml 20900
</pre>

### Additional Information

If you have trouble installing libslax or have an issue that needs
addressed, please use the
[libslax mailing list](mailto:libslax@googlegroups.com)
or open an issue on the
[libslax github](https://github.com/Juniper/libslax/issues)
page.
