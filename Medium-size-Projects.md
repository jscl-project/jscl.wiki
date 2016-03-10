# Type system

[Henry Baker](http://home.pipeline.com/~hbaker1/Subtypep.html) discussion on how to implement `subtypep` may be of help

[Discuss further](https://github.com/davazp/jscl/issues/192)

# Source map

Commonly source positions are tracked in Lisp by a list of numbers where each number is form and each successive number indices a subform in the previous one. So `(3)` refers to the third top level form in file and `(2 3)` refers to the 3rd subform in the second top level form of a file. The reader could keep track of forms in this format and later when the compiler is generating code emit a sourcemap in the line and column number format.

- [Source map specs and Standards](https://github.com/ryanseddon/source-map/wiki/Source-maps%3A-languages%2C-tools-and-other-info)
- [parenscript sourcemap WIP branch](https://gitlab.common-lisp.net/parenscript/parenscript/commit/053e9d45633d83d0fffce32cfa5417b325043949)
- [Slime source path parser](https://github.com/capitaomorte/sly/blob/master/slynk/slynk-source-path-parser.lisp)

[Discuss further](https://github.com/davazp/jscl/issues/79)

# Incremental compilation

The idea is that when a file is compiled we first look for a file with the same name and a jso extension and only if the modification date of the file being compiled is more recent than the jso file the compiler is called. Otherwise the jso file included as is.

- [WIP branch](https://github.com/orodley/jscl/tree/obj-files)

[Discuss here](https://github.com/davazp/jscl/issues/130)

# CLOS

- [A 'tacky' Object system](https://github.com/pnathan/jscl/tree/streams-bug-56-wip)

[Discuss futher](https://github.com/davazp/jscl/issues/96)

# Implement the Loop Macro

- [A WIP branch to port the Symbolics Loop implementation](https://github.com/orodley/jscl/tree/symbolics-loop-port)
- [A WIP brach to port the MIT Loop implementation](https://github.com/davazp/jscl/commits/loop)

[Discuss further](https://github.com/davazp/jscl/issues/76)

# Implement reader macros.

Currently the JSCL's reader does not support reader macros. The `#j` syntax for FFI is hardcoded into the reader.

# A javacript pretty printer

[Discuss here](https://github.com/davazp/jscl/issues/134)