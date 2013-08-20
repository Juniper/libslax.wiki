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

## Welcome to the libslax wiki!

![SLAX Logo](https://raw.github.com/Juniper/libslax/master/doc/slax.png)

Welcome to libslax, an open-source implementation of the SLAX
language.  SLAX is an alternative syntax for XSLT which is tailored
for readability and familiarity, following the style of C and Perl.
If you like:

    if ($this == that) {
        expr the/other;
    } else {
        expr "neither";
    }

more than:

    <xsl:choose>
      <xsl:when test="$this = that">
        <xsl:value-of select="the/other"/>
      </xsl:when>
      <xsl:otherwise>
        <xsl:text>neither</xsl:text>
      </xsl:otherwise>
    </xsl:choose>

please consider using SLAX.

## News

### 2013-07-09

Consider it done: We are now moved over to github and are functioning
well, but some blurriness remains.

Check out our
[source code](https://github.com/Juniper/libslax),
[documentation](http://juniper.github.io/libslax/slax-manual.html),
[wiki articles](https://github.com/Juniper/libslax/wiki), and
[releases](https://github.com/Juniper/libslax/releases).  We're
following the
[nvie.com](http://nvie.com/posts/a-successful-git-branching-model/)
branching model, so we're doing development under the `develop`
branch, and will use `master` as a more stable build.

If you see issues remaining, please raise them and I'll address them
ASAP.

### 2013-06-28

libslax is in the process of moving from googlecode to
github.  This move is taking longer than expected, but
should be completed shortly.

## Helpful Information

The following information will be helpful for new SLAX users:

- [Introduction to SLAX](https://github.com/Juniper/libslax/wiki/Intro)

- [Documentation for the SLAX language](http://juniper.github.io/libslax/slax-manual.html)

- [New Features in SLAX-1.1](https://github.com/Juniper/libslax/wiki/NewIn1-1)

- [Origins of SLAX](https://github.com/Juniper/libslax/wiki/Origins)

- [List of releases](https://github.com/Juniper/libslax/releases)

- [Building libslax](https://github.com/Juniper/libslax/wiki/Building)

## Other Useful Links

- The [TODO page](https://github.com/Juniper/libslax/wiki/TODO)
lists remaining work.

- A
[Quick Reference Card](https://raw.github.com/Juniper/libslax/master/doc/slax-quick-reference.pdf)
is available, along with
[assembly instructions](https://github.com/Juniper/libslax/wiki/QRCPrintHelp).

- A [discussion group](mailto:libslax@googlegroups.com)
and [archive](http://groups.google.com/group/libslax)
are available.

- See also the
[List of Wiki Topics](https://github.com/Juniper/libslax/wiki/List).

- Build Status

  - Master Branch: [![master](https://travis-ci.org/Juniper/libslax.png?branch=master)](https://travis-ci.org/Juniper/libslax?branch=master)
  - Develop Branch: [![develop](https://travis-ci.org/Juniper/libslax.png?branch=develop)](https://travis-ci.org/Juniper/libslax?branch=develop)
