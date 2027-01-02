This directory holds asm-11 test bench files.

The test bench files are self-checking and annotated with the expected
compilation result for checking with [asm-11_expect](../../bin/asm-11_expect).
All test cases are expected to compile without errors.
The error response is tested in a separate test bench fileset located
in the [tests-err](../tests-err) directory.

The [Makefile](Makefile) provides the targets
```
  make alllda           ; create all .lda files
  make allcof           ; create all .cof files
  make alllst           ; create all .lst files
  make allexp           ; check all .lst files with asm-11_expect
  make allexport        ; check option -E, export must give the same code
  make alllist          ; check .list and .nlist, compare with test_0490_list.lstref
  make allrt            ; create all .ldart and .lstrt files with MACRO-11
  make cleanrt          ; remove all .ldart and .lstrt files
  make distclean        ; remove all generated files
```

The `allrt` target uses [mac2lda](../../bin/mac2lda) to process the files with
the original MACRO-11 assembler under RT-11 V4.0 in SimH. This needs the
[rt11-40_rk](../../oskit/rt11-40_rk) oskit and the Perl module `Expect`,
see `man mac2lda`.
