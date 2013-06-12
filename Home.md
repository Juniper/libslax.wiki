# Welcome to the libslax wiki!

![SLAX Logo](https://raw.github.com/Juniper/libslax/master/doc/slax.png)

Welcome to libslax, an open-source implementation of the SLAX
language.  SLAX is an alternative syntax for XSLT which is tailored
for readability and familiarity, following the style of C and Perl.
Programming constructs and XPath expressions are moved from the XML
elements and attributes used in XSLT to first class language
constructs.  The overabundance of angle brackets and quotes is
replaced by the parentheses and curly braces which programmers have
enjoyed since the birth of "C".

SLAX allows you to:

- Use if/then/else instead of `<xsl:choose>` and `<xsl:if>` elements
- Put test expressions in parentheses
- Use "==" to test equality (to avoid building dangerous habits)
- Use curly braces to show containment instead of closing tags
- Perform concatenation using the underscore operator
- Write text strings using quotes instead of the `<xsl:text>` element
- Simplify invoking named templates with a syntax resembling a function call
- Simplify defining named template with a syntax resembling a function
definition
- Simplify namespace declarations
- Reduce the clutter in scripts, allowing the important parts to be more
obvious to the reader
- Write more readable scripts

The benefits of SLAX are particularly strong for new developers, since
it puts familiar constructs in familiar syntax, allowing them to
concentrate in the new topics introduced by XSLT.

Here is a simple example script:

```
version 1.1;            /* All scripts start with "version" */

param $name = "Poe";    /* Script parameters with default values */

var $favorites := {     /* ":=" avoids RTFs */
    <name hidden="yes"> "Spillane";
    <name> "Doyle";     /* Creates elements and attributes */
    <name> "Poe";
}

match / {               /* A match template */
    <out> {
        /* Parameters are passed by name to templates */
        call test($elt = "author", $name);
    }
}

template test ($name, $elt = "default") {
    for $this ($favorites/name) {
        if ($name == $this && not($this/@hidden)) {
            element $elt {
                copy-of .//author[name/last == $this];
            }
        } else if ($name == $this) {
            message "Hidden: " _ $name;
        }
    }
}
```

The XSLT version of this script is also
[available](https://github.com/Juniper/libslax/wiki/SLAXExample)
and the "slaxproc" program can be used to easily convert between the
two formats.

Complete documentation for the SLAX language is available at:

  http://libslax.googlecode.com/files/slax-manual-0.11.10.html

libslax includes the "slaxproc" utility, which can be used to run
scripts and to convert between XSLT and SLAX.  "slaxproc" also
includes a gdb-like debugger and a simple profiler.

## Origins of SLAX

SLAX was originally developed as part of the
[Juniper Networks' JUNOS Operating System](https://www.juniper.net/us/en/community/junos/script-automation/).
It is used for on-box scripting to allow
[users to customize and enhance the CLI](http://junoscriptorium.googlecode.com).
- Configuration data can be restricted by adding rules to the configuration
checkout process
- Configuration data can be expanded using macro-like facilities
- New CLI commands can be added to perform custom diagnosis, display, or
task-oriented operations
- Scripts can be triggered by events within the system, to respond
automatically to problems as they occur

Our customers were unhappy with the XSLT syntax and wanted something
simpler and more readable.  With SLAX, we were able to give them that,
and are now happy to be able to share this as an open-source project.

libslax is written in C, and is built on top of Daniel Veillard's most
excellent libxml2 and libxslt libraries (for which I give massive
thanks!!)  libslax is implemented as an alternate parser on top of
libxml2 and libxslt, using the xsltSetLoaderFunc() hook.  The library
must be explicitly enabled using the slaxEnable() call.

libslax includes the "slaxproc" command, which is used to run scripts,
as well as convert between SLAX and XSLT.

## Building libslax

To build libslax from the git repo:

    git clone https://github.com/Juniper/libslax.git
    cd libslax
    mkdir build
    autoreconf --install
    cd build
    ../configure

We use "build" to keep object files and generated files away from the
source tree.

(FYI: we're using autoreconf version 2.69)

## Links

The [TODO page](https://raw.github.com/Juniper/libslax/master/TODO)
lists remaining work.

The SLAX documentation is available in either
[HTML](http://libslax.googlecode.com/files/slax-manual-0.11.10.html)
or
[text](https://raw.github.com/Juniper/libslax/master/doc/slax.txt)
formats.

A
[Quick Reference Card](https://raw.github.com/Juniper/libslax/master/doc/slax-quick-reference.pdf)
is available, along with
[assembly instructions](https://github.com/Juniper/libslax/wiki/QRCPrintHelp).

A [discussion group](mailto:libslax@googlegroups.com)
and [archive](http://groups.google.com/group/libslax)
are available.

See also the
[List of Wiki Topics](https://github.com/Juniper/libslax/wiki/List).
