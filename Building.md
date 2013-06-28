## How to build libslax

### Retrieving the source code

You can retrieve the source for libslax in three ways:

A) Use a pre-built tarball for a specific release.  We use
dropbox.com to maintain the set of pre-built releases.  Visit
[the list](https://www.dropbox.com/sh/krw6ddg5sdkf97z/3KoP-2fLaL)
to find the most recent libslax release and download it.

After downloading that release, untar it as follows:

```
   tar zxf libslax-RELEASE.tar.gz
   cd libslax-RELEASE
```

B) Use a specific release from github.  Find the release name, and use
that release in an URL, like:

```
   https://github.com/Juniper/libslax/archive/RELEASE.tar.gz
```

After downloading that release, untar it as follows:

```
   tar zxf libslax-RELEASE.tar.gz
   cd libslax-RELEASE
```

C) Use the current build from github.  This will give you the most
recent source code, which might be less stable than a specific release.
To build libslax from the git repo:

```
    git clone https://github.com/Juniper/libslax.git
    cd libslax
```

### Building libslax

2) To build libslax, run the following commands:

    sh ./bin/setup.sh
    cd build
    ../configure
    make
    make test
    make install

We use "build" to keep object files and generated files away from the
source tree.  We're using autoreconf version 2.69.
