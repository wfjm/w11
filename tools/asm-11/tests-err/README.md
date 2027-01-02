This directory holds asm-11 error response test bench files.

This fileset tests the error response of asm-11.
All test cases are expected to compile with errors.
The test bench files are self-checking and annotated with the expected
compilation result for checking with [asm-11_expect](../../bin/asm-11_expect).
The listing files have the file type `.lsterr`, the make rule for that file type
ignores the non-zero exit code of asm-11.

The [Makefile](Makefile) provides the targets
```
  make alllda           ; create all .lda files
  make allcof           ; create all .cof files
  make alllst           ; create all .lsterr files
  make allexp           ; check all .lsterr files with asm-11_expect
  make allexport        ; check exit status of option -E
  make allnolst         ; check error output without listing (check_nolst)
  make allfatal         ; check nesting limits and write errors (check_fatal)
  make allrt            ; create all .ldart and .lstrt files with MACRO-11
  make cleanrt          ; remove all .ldart and .lstrt files
  make distclean        ; remove all generated files
```

The `allrt` target uses [mac2lda](../../bin/mac2lda) to process the files with
the original MACRO-11 assembler under RT-11 V4.0 in SimH. This needs the
[rt11-40_rk](../../oskit/rt11-40_rk) oskit and the Perl module `Expect`,
see `man mac2lda`.
