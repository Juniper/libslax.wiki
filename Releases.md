<!---
# $Id$
#
# Copyright 2013, Juniper Networks, Inc.
# All rights reserved.
# This SOFTWARE is licensed under the LICENSE provided in the
# ../Copyright file. By downloading, installing, copying, or otherwise
# using the SOFTWARE, you agree to be bound by the terms of that
# LICENSE.
#-->

## Release Management

We are following the branching scheme from:

<pre>
http://nvie.com/posts/a-successful-git-branching-model/
</pre>

This means we will do development under the "develop" branch, and
release from the master.  This makes the release process:

<pre>
- commit any changes
  - gt commit
- move to master branch
  - gt br master
- merge development changes into master
  - gt merge-from develop
- bump version number in configure.ac
  - manually, using [Semantic Versioning](http://semver.org/)
- autoreconf
- run configure
  - cd build ; ../configure
- build and test
  - make clean && make && make install && make test && make dist
- Commit any changes
  - gt commit
- upload any documentation changes to gh-pages/
  - make upload
- add the release tag
  - gt tag <version>
- publish packaging data to gh-pages/
  - make packages
- move back to develop branch
  - gt br develop
- pick up changes for configure.ac
  - gt merge-from master
- goto https://github.com/Juniper/libslax/releases
  - create release notes
    - gt diff <prev>...<cur>
  - drag-n-drop distfile into the release
</pre>

Simple, eh?  I've coded this into the script bin/new-release, since
it's become annoying long.  The script will walk you thru these
steps, and "new-release -d" will write this list on stdout, suitable
for adding to this file.  The script should be run the the "build"
directory.

