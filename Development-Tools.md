## Basic Tools

### Findlib/ocamlfind

`ocamlfind` could be said to be a `pkg-config` for OCaml. It is a tool for locating OCaml libraries on users' systems, so that users do not have to specify the location of each library themselves. `ocamlfind` is commonly used by other, more complex tools of all kinds, including build systems and the ocaml REPL.

## Build Systems
*Some of the following is taken from http://ocaml.org/learn/tutorials/dev_tools.html#Compilationtools*

The default way to build medium to large projects on Unix platforms has long since been the [GNU Make](http://en.wikipedia.org/wiki/Make_%28software%29) utility. This method, however, tends to be error-prone, and requires careful (and sometimes tedious) management of files. As a result, several tools have been developed to make building OCaml projects easier.

### ocamlbuild

### oasis

### OCamlMakefile

### OMake

[OMake](http://omake.metaprl.org/index.html) is a build system designed for scalability and portability. It uses a syntax similar to make utilities you may have used, but it features many additional enhancements.

See the [guide](http://omake.metaprl.org/manual/omake.html).
