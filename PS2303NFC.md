# Features

* Raw PIO CMD/ADDR/DATA ports
* Self-timed async CMD/ADDR operations
* DMA RAM DATA transfers

# Registers

## 000 RAWCMD

Direct CMD port

## 004 RAWADDR

Direct ADDR port

## 008 RAWDATA

Direct DATA port

## 009 ?

Another DATA port ?

## 01E STATUS

Bit 0 - NAND R/nB port

## 041 DMASIZE

DMA transfer size in 1K units

## 043 DMAMODE

DMA mode

Bits | Description
-----|------------
5..0 | ?
6    | Direction. 0 - NAND->RAM, 1 - RAM->NAND
7    | Pointer select. 0 - use PTR0, 1 - use PTR1

## 05C ASYNCCMD

Asynchronous CMD port

## 060 DMACMD

DMA command

Bits | Description
-----|------------
0    | Go. Set to 1 to start DMA DATA operation. Wait until cleared
7..1 | ?

## 06C DMAPAGE1

DMA PTR1 start RAM PA in 512 byte units. Autoincrements.

## 070 DMAPAGE0

DMA PTR0 start RAM PA in 512 byte units. Autoincrements.

## 077-074 DMAPTR1

DMA PTR1 start RAM PA in bytes. This is pseudo register that writes to DMAPAGE1 actually. RAZ.

## 07B-078 DMAPTR0

DMA PTR0 start RAM PA in bytes. This is pseudo register that writes to DMAPAGE0 actually. RAZ.

