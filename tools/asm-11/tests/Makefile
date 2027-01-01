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
MAC_all   = $(sort $(wildcard *.mac))
LDA_all   = $(MAC_all:.mac=.lda)
COF_all   = $(MAC_all:.mac=.cof)
LST_all   = $(MAC_all:.mac=.lst)
LDART_all = $(MAC_all:.mac=.ldart)
LSTRT_all = $(MAC_all:.mac=.lstrt)
EXPORT_all = $(MAC_all:.mac=.export)
#
include ${RETROBASE}/tools/make/generic_asm11.mk
#
.PHONY : def alllda allcof alllst allrt allexp allexport alllist clean cleanrt distclean
#
def : alllda
#
alllda : $(LDA_all)
#
allcof : $(COF_all)
#
alllst : $(LST_all)
#
allrt : $(LSTRT_all)
#
allexp : $(LST_all)
	@ asm-11_expect $^
#
# check -E: the export must give the same code, also without lib and mlib
#
allexport : $(EXPORT_all)
#
# check .list and .nlist: compare listing with a reference
#
alllist : test_0490_list.lst
	@ diff test_0490_list.lstref $<
	@ echo "asm-11 .list: $< OK"
#
.PHONY : $(EXPORT_all)
$(EXPORT_all) : %.export : %.mac
	@ $(ASM11) --olsm=$*.tmp_ref $<
	@ $(ASM11) -E $< > $*.tmp_exp
	@ env -u RETROBASE $(ASM11) --olsm=$*.tmp_new $*.tmp_exp
	@ cmp $*.tmp_ref $*.tmp_new
	@ rm -f $*.tmp_ref $*.tmp_exp $*.tmp_new
	@ echo "asm-11 -E: $< OK"
#
clean :
	@ rm -f $(LDA_all)
	@ echo "Object files removed"
	@ rm -f $(COF_all)
	@ echo "Compound files removed"
	@ rm -f $(LST_all)
	@ echo "Listing files removed"
	@ rm -f *.tmp_ref *.tmp_exp *.tmp_new
	@ echo "Export test files removed"

cleanrt :
	@ rm -f $(LDART_all) $(LSTRT_all)
	@ echo "RT-11 generated files removed"

distclean : clean cleanrt
