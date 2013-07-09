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

## New Features in SLAX-1.1

### New Statements for Existing XSLT Elements

SLAX-1.1 includes complete support for all XSLT elements.

#### apply-imports

The `apply-imports` statement applies any templates imported from other files.

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#apply-imports).

#### attribute

The `attribute` statement creates an attribute, giving the name and
value for the attribute.  This is used when the attribute name is not
static.

    <data> {
        attribute $type _ $number {
            expr value;
        }
    }

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#attribute).

#### attribute-set

The `attribute-set` statement defines a set of attributes.

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#attribute-set).

#### copy-node

The `copy-node` statement copies a node, while allowing additional
content to be supplied.

    copy-node . {
        <new> "content";
    }

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#copy-node).

#### decimal-format

The `decimal-format` statement defines details about the formatting of
numbers. 

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#decimal-format).

#### element

The `element` statement creates an element, giving a name and contents
for that element.  This is used when the element name is not static.

    element $type _ $number {
        expr "content";
    }

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#element).

#### fallback

The `fallback` statement is used when an extension element or function
is not available.

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#fallback).

#### key

The `key` statement defines a key.

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#key).

#### message

The `message` statement generates an output message.

    message "testing " _ this;

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#message).

#### number

The `number` statement emits a number.

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#number).

#### output-method

The `output-method` statement declares the output method to use when
generating the results of the transformation.

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#output-method).

#### preserve-space

The `preserve-space` statement defines elements for which internal
whitespace is to be preserved.

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#preserve-space).

#### sort

The `sort` statement defines the order in which the `for-each` or
`apply-templates` statements visit a set of nodes.

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#sort).

#### strip-space

The `strip-space` statement defines elements for which internal
whitespace is to be removed.

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#strip-space).

#### terminate

The `terminate` statement terminates a script, giving a message.

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#termiante).

#### uexpr

The `uexpr` statement emits a values which is not escaped.

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#uexpr).

#### use-attribute-sets

The `use-attribute-sets` statement uses the set of attributes defined
by an `attribute-set` statement.

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#use-attribute-sets).

### Mutable Variables

SLAX-1.1 introduces mutable variables, whose values can be changed.
Mutable variables are not part of XSLT and their use can make your
script unportable to other XSLT engines.  See
[Mutable Variables](https://github.com/Juniper/libslax/wiki/ImmutableVariables)
for associated issues.

#### append

The `append` statement appends a value to a mutable variable.

    append $mvar += <new> "content";

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#append).

#### mvar

The `mvar` statement declares a _mutable_ variable.

    mvar $mvar;

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#mvar).

#### set

The `set` statement sets the value of a mutable variable.

    set $mvar = <my> "content";

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#set).

#### while

The `while` statement is a control statement that loops until the text
expression is false.  Note that this is only possible if the test
expression contains a mutable variable.

    while (count($mvar) < 10) {
        /* do more work */
    }

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#while).

### New SLAX Statements

SLAX-1.1 defines a new set of statements, providing additional
functionality for SLAX scripts.

#### for

The `for` statement is a control statement that iterates thru a set of
values, assigning each to a variable before evaluating a block of statements.

    for $i ($min ... $max) {
        <elt> $i;
    }

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#for).

#### function

The `function` statement defines an extension function, usable in
XPath expressions.

    function my:lesser ($a, $b) {
        if ($a < $b) {
            result $a;
        } else {
            result $b;
        }
    }

Functions use the
[EXSLT](http://exslt.org)
[function package](http://exslt.org/func/).

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#function).

#### result

The `result` statement defines the result value for a function.

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#result).

#### trace

The `trace` statement allows trace data to be written to the trace
file.

    trace "my debug value is " _ $debug;
    trace {
        if ($debug/level > 4) {
            <debug> {
                copy-of $data;
            }
        }
    }

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#trace).

### New SLAX Operators

#### Sequences ("...")

The sequence operator ("...") creates a sequence of elements between
two integer values.  Two values are used, with the "..." operator
between them.  The values are both included in the range.  If the
first value is less than the second one, the values will be in
increasing order; otherwise the order is decreasing.

    for $tens (0 ... 9) {
        message "... " _ tens _ "0 ...";
        for $ones (0 ... 9) {
            call test($value = $tens * 10 + $ones);
        }
    }

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#dotdotdot).

#### Node-set Assignment (":=")

The node-set assignment operator (":=") assigns a node-set while
avoiding the evils of RTFs.  This allows the assigned value to be
used directly without the need for the node-set() function.

    var $data := {
        <one> 1;
        <two> 2;
        <three> 3;
        <four> 4;
    }

    var $name = $data/*[. == $count];

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#colon-equals).

#### Ternary Operator ("?:")

The ternary operator ("?:") makes a simple inline if/else test, in
the pattern of C/Perl.  Two formats are supported.  The first format
gives a condition, the value if the condition is true, and the value
if the condition is false.  The second format uses the first value if
the condition is true and the second if it is false.

   var $class = (count(items) < 10) ? "small" : "large";
   var $title = data/title ?: "unknown";

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#ternary-operator).

#### Pound-Bang ("#!")

SLAX supports the use of "#!/path/to/slaxproc" as the first
line of a SLAX script.  This allows scripts to be directly
executable from the unix shell.

Read more in [the docs](http://juniper.github.io/libslax/slax-manual.html#pound-bang).
