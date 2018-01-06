clang-p9 is an attempt to add Plan 9 extensions to Clang.

## Background

[Plan 9 C compiler][p9comp] implements an extension of ANSI C dialect. GCC supports it (some of it?) through `-fplan9-extensions` switch. It would be useful to have it in Clang as well.

## Scope of work

Add Plan 9 extensions to Clang, both as a command-line switch and also as "driver" mode.

In order to upstream the extension it should meet Clang's [criteria][upstream].

## Specification

[Plan 9 C compilers][p9comp] paper outlines the language features. In addition to that sources of Plan 9 utilities are the guide.

## See also

- [Plan 9 compilers][p9comp]
- [Clang - Get Involved][upstream]
- [Plan9 extension (Stackoverflow)][so]

[p9comp]: https://9p.io/sys/doc/compiler.html
[upstream]: http://clang.llvm.org/get_involved.html
[so]: https://stackoverflow.com/questions/7060949/equivalent-to-fplan9-extensions-in-clang