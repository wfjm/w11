# $Id: Makefile 1356 2023-01-26 15:10:23Z mueller $
# SPDX-License-Identifier: GPL-3.0-or-later
# Copyright 2013-2023 by Walter F.J. Mueller <W.F.J.Mueller@gsi.de>
#
#  Revision History: 
# Date         Rev Version  Comment
# 2023-01-26  1356   1.1.1  add distclean
# 2018-11-03  1065   1.1    sort file list
# 2013-03-22   496   1.0    Initial version
#---
#
MAC_all    = $(sort $(wildcard *.mac))
LSTERR_all = $(MAC_all:.mac=.lsterr)
LDART_all  = $(MAC_all:.mac=.ldart)
LSTRT_all  = $(MAC_all:.mac=.lstrt)
#
include ${RETROBASE}/tools/make/generic_asm11.mk
#
.PHONY : def alllst allrt allexp allexport allnolst allfatal clean cleanrt distclean
#
def : alllst
#
alllst : $(LSTERR_all)
#
allrt : $(LSTRT_all)
#
allexp : $(LSTERR_all)
	@ asm-11_expect $^
#
# check -E: a macro that isn't found must give exit status 1
#
allexport : testerr_0720_Uerror_mcall.mac
	@ if $(ASM11) -E $< > /dev/null 2>&1; then \
	    echo "asm-11 -E: $< FAILED, exit status 0"; exit 1; \
	  else echo "asm-11 -E: $< OK"; fi
#
# check error output on stderr when no listing is requested
#
allnolst : $(LSTERR_all)
	@ ./check_nolst --asm11=$(ASM11) $^
#
# check several input files, nesting limits and write errors
#
allfatal :
	@ ./check_fatal --asm11=$(ASM11)
#
clean :
	@ rm -f $(LSTERR_all)
	@ echo "Listing files removed"

cleanrt :
	@ rm -f $(LDART_all) $(LSTRT_all)
	@ echo "RT-11 generated files removed"

distclean : clean cleanrt
