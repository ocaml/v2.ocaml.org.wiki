## Overview

* [asmcomp](#asmcomp)
  * amd64
  * arm
  * i386
  * power
  * sparc
* [asmrun](#asmrun)
* [boot](#boot)
* [build](#build)
* [bytecomp](#bytecomp)
* [byterun](#byterun)
* [compilerlibs](#compilerlibs)
* [config](#config)
* [debugger](#debugger)
* [driver](#driver)
* [emacs](#emacs)
* [experimental](#experimental)
* [lex](#lex)
* [man](#man)
* [ocamlbuild](#ocamlbuild)
* [ocamldoc](#ocamldoc)
* [otherlibs](#otherlibs)
  * bigarray
  * dynlink
  * graph
  * num
  * str
  * systhread
  * threads
  * unix
  * win32graph
  * win32unix
* [parsing](#parsing)
* [stdlib](#stdlib)
* [testsuite](#testsuite)
* [tools](#tools)
* [toplevel](#toplevel)
* [typing](#typing)
* [utils](#utils)
* [yacc](#yacc)

## Details

### [asmcomp](https://github.com/ocaml/ocaml/tree/trunk/asmcomp)
Native-code compiler and linker
* [asmgen.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/asmgen.ml) / [asmgen.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/asmgen.mli)
* [asmlibrarian.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/asmlibrarian.ml) / [asmlibrarian.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/asmlibrarian.mli)
* [asmlink.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/asmlink.ml) / [asmlink.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/asmlink.mli) 
* [asmpackager.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/asmpackager.ml) / [asmpackager.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/asmpackager.mli)
* [clambda.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/clambda.ml) / [clambda.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/clambda.mli)
* [closure.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/closure.ml) / [closure.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/closure.mli)
* [cmm.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/cmm.ml) / [cmm.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/cmm.mli)
* [cmmgen.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/cmmgen.ml) / [cmmgen.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/cmmgen.mli)
* [cmx_format.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/cmx_format.mli)
* [codegen.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/codegen.ml) / [codegen.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/codegen.mli)
* [coloring.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/coloring.ml) / [coloring.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/coloring.mli)
* [comballoc.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/comballoc.ml) / [comballoc.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/comballoc.mli)
* [compilenv.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/compilenv.ml) / [compilenv.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/compilenv.mli)
* [debuginfo.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/debuginfo.ml) / [debuginfo.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/debuginfo.mli)
* [emit.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/emit.mli)
* [emitaux.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/emitaux.ml) / [emitaux.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/emitaux.mli)
* [interf.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/interf.ml) / [interf.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/interf.mli)
* [linearize.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/linearize.ml) / [linearize.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/linearize.mli)
* [liveness.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/liveness.ml) / [liveness.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/liveness.mli)
* [mach.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/mach.ml) / [mach.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/mach.mli)
* [printclambda.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/printclambda.ml) / [printclambda.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/printclambda.mli)
* [printcmm.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/printcmm.ml) / [printcmm.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/printcmm.mli)
* [printlinear.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/printlinear.ml) / [printlinear.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/printlinear.mli)
* [printmach.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/printmach.ml) / [printmach.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/printmach.mli)
* [proc.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/proc.mli)
* [reg.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/reg.ml) / [reg.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/reg.mli)
* [reload.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/reload.ml) / [reload.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/reload.mli)
* [reloadgen.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/reloadgen.ml) / [reloadgen.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/reloadgen.mli)
* [schedgen.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/schedgen.ml) / [schedgen.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/schedgen.mli)
* [scheduling.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/scheduling.ml) / [scheduling.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/scheduling.mli)
* [selectgen.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/selectgen.ml) / [selectgen.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/selectgen.mli)
* [spill.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/spill.ml) / [spill.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/spill.mli)
* [split.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/split.ml) / [split.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/split.mli)
* [strmatch.ml](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/strmatch.ml) / [strmatch.mli](https://github.com/ocaml/ocaml/tree/trunk/asmcomp/strmatch.mli)

### [asmrun](https://github.com/ocaml/ocaml/tree/trunk/asmrun)
Native-code runtime library

### [boot](https://github.com/ocaml/ocaml/tree/trunk/boot)
Bootstrap compiler

### [build](https://github.com/ocaml/ocaml/tree/trunk/build)

### [bytecomp](https://github.com/ocaml/ocaml/tree/trunk/bytecomp)
Bytecode compiler and linker

### [byterun](https://github.com/ocaml/ocaml/tree/trunk/byterun)
Bytecode interpreter and runtime system

### [config](https://github.com/ocaml/ocaml/tree/trunk/config)
Autoconfiguration stuff

### [debugger](https://github.com/ocaml/ocaml/tree/trunk/debugger)
Source-level replay debugger 

### [driver](https://github.com/ocaml/ocaml/tree/trunk/driver)
Driver code for the compilers

### [lex](https://github.com/ocaml/ocaml/tree/trunk/lex)
Lexer generator

### [man](https://github.com/ocaml/ocaml/tree/trunk/man)
Man pages

### [ocamlbuild](https://github.com/ocaml/ocaml/tree/trunk/ocamlbuild)
The OCamlBuild build system

### [ocamldoc](https://github.com/ocaml/ocaml/tree/trunk/ocamldoc)
Documentation generator

### [otherlibs](https://github.com/ocaml/ocaml/tree/trunk/otherlibs)
Several external libraries

### [parsing](https://github.com/ocaml/ocaml/tree/trunk/parsing)
Syntax analysis
* [asttypes.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/asttypes.mli): Utility types for the parse tree and typed parse tree
* [lexer.mll](https://github.com/ocaml/ocaml/tree/trunk/parsing/lexer.mll) / [lexer.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/lexer.mli): The lexer
* [location.ml](https://github.com/ocaml/ocaml/tree/trunk/parsing/location.ml) / [location.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/location.mli): The location type and utilities
* [longident.ml](https://github.com/ocaml/ocaml/tree/trunk/parsing/longident.ml) / [longident.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/longident.mli): The longident type (for e.g. `M.N.F(X).t`) and utilities
* [parse.ml](https://github.com/ocaml/ocaml/tree/trunk/parsing/parse.ml) / [parse.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/parse.mli): Entry points for the parser
* [parser.mly](https://github.com/ocaml/ocaml/tree/trunk/parsing/parser.mly): The parser
* [parsetree.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/parsetree.mli): The parsetree
* [pprintast.ml](https://github.com/ocaml/ocaml/tree/trunk/parsing/pprintast.ml) / [pprintast.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/pprintast.mli): Pretty printer for the parsetree
* [printast.ml](https://github.com/ocaml/ocaml/tree/trunk/parsing/printast.ml) / [printast.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/printast.mli): Debug printer for the parsetree
* [syntaxerr.ml](https://github.com/ocaml/ocaml/tree/trunk/parsing/syntaxerr.ml) / [syntaxerr.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/syntaxerr.mli): Type and printer for syntax errors

### [stdlib](https://github.com/ocaml/ocaml/tree/trunk/stdlib)
Standard library

### [tools](https://github.com/ocaml/ocaml/tree/trunk/tools)
Various utilities

### [toplevel](https://github.com/ocaml/ocaml/tree/trunk/toplevel)
Interactive system 

### [typing](https://github.com/ocaml/ocaml/tree/trunk/typing)
Typechecking

* [annot.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/annot.mli): Output ".annot" files
* [btype.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/btype.ml) / [btype.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/btype.mli): Basic operations on core types
* [cmi_format.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/cmi_format.ml) / [cmi_format.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/cmi_format.mli): The format of ".cmi" files
* [cmt_format.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/cmt_format.ml) / [cmt_format.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/cmt_format.mli): The format of ".cmt" files
* [ctype.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/ctype.ml) / [ctype.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/ctype.mli): Operations on core types (including expansion, unification, subtyping, etc.)
* [datarepr.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/datarepr.ml) / [datarepr.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/datarepr.mli): Compute constructor and label descriptions from type declarations, determining their representation.
* [envaux.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/envaux.ml) / [envaux.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/envaux.mli): Auxiliary operations on environments
* [env.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/env.ml) / [env.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/env.mli): The environment
* [ident.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/ident.ml) / [ident.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/ident.mli): Identifiers (unique names)
* [includeclass.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/includeclass.ml) / [includeclass.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/includeclass.mli): Inclusion checks on class types
* [includecore.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/includecore.ml) / [includecore.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/includecore.mli): Inclusion checks on core types
* [includemod.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/includemod.ml) / [includemod.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/includemod.mli): Inclusion checks on module types
* [mtype.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/mtype.ml) / [mtype.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/mtype.mli): Operations on module types
* [oprint.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/oprint.ml) / [oprint.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/oprint.mli): Pretty printer for outcome trees
* [outcometree.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/outcometree.mli): Results displayed at the top level
* [parmatch.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/parmatch.ml) / [parmatch.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/parmatch.mli): Exhaustivity checks for pattern matching
* [path.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/path.ml) / [path.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/path.mli): Operations on paths (unique long identifiers)
* [predef.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/predef.ml) / [predef.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/predef.mli): Defines the predefined types
* [primitive.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/primitive.ml) / [primitive.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/primitive.mli): Operations on primitive (external) values
* [printtyped.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/printtyped.ml) / [printtyped.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/printtyped.mli): Debug printer for the typed tree
* [printtyp.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/printtyp.ml) / [printtyp.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/printtyp.mli): Pretty printer for types
* [stypes.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/stypes.ml) / [stypes.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/stypes.mli): Recording and dumping (partial) type information for ".annot" files
* [subst.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/subst.ml) / [subst.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/subst.mli): Path substitutions 
* [typeclass.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/typeclass.ml) / [typeclass.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/typeclass.mli): Type-checking of classes
* [typecore.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/typecore.ml) / [typecore.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/typecore.mli): Type-checking of expressions and patterns
* [typedecl.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/typedecl.ml) / [typedecl.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/typedecl.mli): Type-checking of declarations
* [typedtreeIter.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/typedtreeIter.ml) / [typedtreeIter.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/typedtreeIter.mli): Iterator functor for the typed tree
* [typedtreeMap.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/typedtreeMap.ml) / [typedtreeMap.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/typedtreeMap.mli): Map functor for the typed tree 
* [typedtree.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/typedtree.ml) / [typedtree.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/typedtree.mli): The typed tree
* [typemod.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/typemod.ml) / [typemod.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/typemod.mli): Type-checking of modules
* [types.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/types.ml) / [types.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/types.mli): The types
* [typetexp.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/typetexp.ml) / [typetexp.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/typetexp.mli): Type-checking of type expressions

### [utils](https://github.com/ocaml/ocaml/tree/trunk/utils)
Utility libraries 

### [yacc](https://github.com/ocaml/ocaml/tree/trunk/yacc)
Parser generator 
