# Features

* ECC
* Pseudorandom XOR scrambler
* NAND chip select port

# Registers

## 008 NANDCSOUT

NAND chip select output port. Each bit controls one of 8 nCSx pins.

## 018 NANDCSOE

NAND chip select output enable. Each bit controls one of 8 nCSx pins output enable. 0 - disable, 1 - enable.

## 01C SPAREMODE

NAND spare data (block id ?) size/position. Bits 7-4 - spare data size, bits 3-0 - position? Set to 00 for raw operation.

## 01D ECCMODE

NAND subpage/ECC size. Bit 7 - subpage size, 0 - 1024 bytes, 1 - 512 bytes. Bits 6-0 - ECC size code, set to 0 for raw operation.

## 038 SCRAMMODE

Scrambler mode. Clear bit 7 and set bits 3, 4 to bypass scrambler.

## 04D ECCSTAT

NAND ECC status. Bit 0==1 - ECC error detected.
