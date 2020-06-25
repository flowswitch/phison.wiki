# Features

* Fast RAM copy
* Fast RAM fill
* 8/16/32-bit modes

All pointers/sizes are aligned to 8-byte boundaries (lower 3 bits are forced to 0)

# Registers

## 002-000 DMASRC

COPY *source* address bits 23-0 (lower 3 bits are forced to 0). For FILL operation this is *destination* address.

## 006-004 DMADST

COPY *destination* address bits 23-0 (lower 3 bits are forced to 0).

## 00A-008 DMASIZE

Transfer *length* bits 23-0 (lower 3 bits are forced to 0).

## 00F-00C DMAFILL

FILL *value* bits 31-0. For 8-bit fills only bits 7-0 (reg 00C) are used. For 16-bit fills only bits 15-0 (regs 00D-00C) are used, MSB goes to *even* addresses. For 32-bit fills bits 31-0 are used, MSB goes to lower addresses.

## 030 DMACMD

DMA mode/command/status

Bits | Description
-----|------------
2..0 | Command. 2 - COPY, 4 - FILL
5..3 | ?
7..6 | Width. 0 - 8bit, 1 - 16bit, 2 - 32bit

There are some other unknown commands that use bits 5-3 and can end with DMASIZE!=0 (some external stop condition ?).   

# COPY operation

* Set SRC, DST, SIZE
* Set CMD=2
* Wait until CMD & 7 == 0

# FILL operation

* Set SRC (!), SIZE, FILL value
* Set CMD=4
* Wait until CMD & 7 == 0
