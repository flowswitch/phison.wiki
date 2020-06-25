# Features

* RAM remap
* Clocks
* GPIO
* Write protect
* PRAM/BootROM switch

# Registers

## 014 GPIO0

GPIO0 pin (T5) IO

Bit | Description
----|------------
7   | In. Reflects pin state
6-3 | ?
2   | Pullup enable. 0-disable, 1-enable
1   | Direction. 0-input, 1-output
0   | Out. Pin output value

## 015 GPIO1

GPIO1 pin (LED) IO. See GPIO0 description.

## 016 GPIO2

GPIO2 pin (write protect switch) IO. See GPIO0 description.

## 019 WP ?

NAND nWP control ?

## 038 WARMSTAT

Warm start status. Bit 2=1 indicates that this is a warm start (i.e. BootROM jumps to loaded RAM code), so USB is already initialized, host expects a CSW response to "Go" CDB.

## 041-040 BANK0PA

RAM BANK0 PA in 512 byte units. BANK0 starts at VA 0000, size is limited by BANK1/BANK2 position.

## 042 BANK1VA

RAM BANK1 VA in 256 byte units (bit 0 is forced to 0). Defines BANK1 start address in XDATA space.

## 044-043 BANK1PA

RAM BANK1 PA in 512 byte units. Maps to BANK1VA address. Size is limited by BANK2 position.

## 045 BANK2VA

RAM BANK2 VA in 256 byte units (bit 0 is forced to 0). Defines BANK2 start address in XDATA space.

## 047-046 BANK2PA

RAM BANK2 PA in 512 byte units. Maps to BANK2VA address. Size is up to VA F000.

In overlapped configrations higher banks has higher priorities.

## 048 PRAMCTL

PROM/PRAM swtich control. Bit 0 = 0 - run from PROM (mask BootROM mapped to CODE VA 0000), 1 - run from PRAM (RAM PA 0 mapped to CODE VA 0000). Changing this bit initiates CPU reset !

## 060 CORECLKDIV

Core clock divisor. Only bits 3-0 are used. Divisor = CORECLKDIV+2 (so 0x0F means 1 - maximum speed)

## 061 ?

Some peripherial clock divisor. Same format as CORECLKDIV

## 062 ?

Some peripherial clock divisor. Same format as CORECLKDIV

## 064 ?

Some NAND-related clock divisor. Divisor = reg+1

## 065 NFC0CLKDIV

NFC0 clock divisor. Divisor = NFC0CLKDIV+1 (so 0x00 means 1 - maximum speed)

## 066 ?

Some NAND-related clock divisor. Divisor = reg+1

## 067 ?

Some NAND-related clock divisor. Divisor = reg+1

## 068 CORECLKSRC

Core clock divider source. Bit 3 = 0 - oscillator (30MHz ?), = 1 - multiplier (250MHz ?).

## 069 ?

Some peripherial clock divider source. Bit 3 = 0 - oscillator (30MHz ?), = 1 - multiplier (250MHz ?).

## 06A NFC0CLKSRC

NFC0 clock divider source. Bit 3 = 0 - oscillator (30MHz ?), = 1 - multiplier (250MHz ?).

## 06B ?

Some peripherial clock divider source. Bit 3 = 0 - oscillator (30MHz ?), = 1 - multiplier (250MHz ?).
