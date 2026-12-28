# w11: PDP-11/70 CPU and SoC

VHDL implementation of a PDP-11/70 system for FPGAs, plus the C++/Tcl backend
that emulates all device I/O on a PC. See README.md.

## Ground rules
- The project is moving from SVN to git in small steps. Git is the reference.
- Don't touch `$Id$` lines and `Revision History` blocks: no edits, no new
  entries, no cleanup. They will be removed in a separate step.
- New files get the SPDX and copyright lines, but no `$Id$` and no revision
  history.
- Never change the git state unless asked. This covers everything beyond
  editing files: `add`, `commit`, `push`, `stash`, `reset`, `checkout`, `mv`,
  `rm`, branches, tags. Read-only commands such as `status`, `diff` and `log`
  are fine.
- Frozen legacy, don't edit: ISE flow (`rtl/make_ise`, `Makefile.ise`),
  Spartan boards (s3board, nexys2, nexys3), Cypress FX2 (`tools/fx2`,
  `rtl/bplib/fx2*`, `tst_rlink_cuff`). If a change in shared code would force
  an edit there, ask first.
- Differences to a real 11/70 listed in `doc/w11a_known_differences.md` are
  accepted behavior, and open issues are in `doc/README_known_issues.md`.
  Don't "fix" or report them as new.

## Architecture
- CPU core `rtl/w11a/pdp11_core.vhd`: decoder, sequencer (one large state
  machine, not microcoded), data path, and vmbox (MMU, bus and memory
  interface). Shared types are in `pdp11.vhd`.
- ibus: connects the CPU to its registers and devices, UNIBUS-like cycles
  (`rtl/ibus/iblib.vhd`).
- rbus: lets an external master control the CPU and access registers and memory
  (`rtl/vlib/rbus`). It has a window into the ibus address space.
- rlink: carries rbus over a byte stream, usually a serial port
  (`rtl/vlib/rlink`).
- I/O emulation: a device raises an attention, and the backend handles it with
  remote register accesses and block transfers. Remote (`racc`) and CPU access
  to the same register can differ on purpose.
- An emulated device spans several places; check all of them for a change:
  `rtl/ibus/ibdr_*.vhd`, `tools/src/librw11/Rw11Cntl*`,
  `tools/src/librwxxtpp/RtclRw11Cntl*`, `tools/tcl/ibd_*`, `tools/tbench/*`

More: https://wfjm.github.io/home/w11/impl/architecture.html

## Environment
- Reference tools: GHDL 6.1.0, Vivado 2023.1
- Needs `RETROBASE`, `TCLINC`, `TCLLIBNAME`, `XTWV_PATH`, plus `tools/bin` and
  `.` in `PATH`, and `tools/lib` in `LD_LIBRARY_PATH` (see `doc/INSTALL.md`)
- Don't source the Vivado settings scripts, `xtwv` handles that.

## Build and test
```
make -j 4 -C tools/src              # C++ backend
make all_tcl                        # Tcl package index files
tbrun --dry --tag=.*                # list all tests
tbrun --tag=w11a                    # core unit tests, < 1 s run time
tbrun --tag=sys_w11a,c7             # full system on Cmod A7, about 100 s
tbfilt -all -sum -comp              # summary of all test logs
make -C tools/tcode cpu_mmu.tw11    # one CPU test code in GHDL
make -C tools/tcode cpu_mmu.tsim    # the same on SimH
make -C rtl/sys_gen/w11a/arty sys_w11a_arty.bit   # bit file, slow
```
- `tbrun` rebuilds outdated models unless `-nomake` is given.
- CI uses prebuilt models and does not test VHDL changes. Run GHDL locally.
- Say which tests were run and which were not.

## Conventions
- Each VHDL entity has a `.vbom` manifest. Update it when instantiated
  components or libraries change (`man vbom`, `man vbomconv`).
- VHDL: architecture `syn` for synthesis, `sim` for simulation only. State is
  kept in a `regs_type` record with `R_REGS`/`N_REGS` and the processes
  `proc_regs`/`proc_next`. Test benches are in `tb/`.
- C++: namespace `Retro`, constants `kXxx`, Doxygen comments.
- Follow the style of the surrounding file.
