# Features

* SS/HS/FS bus speeds
* 4 user endpoints
* Fast DMA interface to RAM endpoint buffers
* Bytewise PIO interface to endpoint FIFOs

# Registers

All register addresses are hex offsets from module's base address defined at top level memory map

## Miscellaneous registers

### 000 REGBANK

Selects register bank seen at offsets 8-3FF

Bits | Default | Description
-----|---------|------------
2..0 | 0       | Bank
7..3 | 0       | Reserved

Bank 0 - normal USB/EP registers   
Other banks - some rarely used configuration registers

### 008 USBCTL

USB bus control

Bits | Default | Description
-----|---------|------------
2..0 | ?       | Bus speed. 4 - SS, 0 - HS, 1 - FS
6..3 | ?       | Reserved
7    | ?       | Attach. 1 - attach, 0 - detach

USB soft reconnect: write 0, delay, write 84.

### 009 USBSTAT

USB bus status. See USBCTL bits description.

### 020 EPIRQ

Endpoint IRQ status. Write ones to reset bits.

Bits | Default | Description
-----|---------|------------
7..2 | 0       | ?
1    | 0       | EP2IRQ
0    | 0       | ?

### 027 USBIRQ

USB bus events IRQ status. Write ones to reset bits.

Bits | Default | Description
-----|---------|------------
6..0 | ?       | ?
7    | ?       | Attach event

### 030 EPIE

Endpoint IRQ enable. See EPIRQ bits description.

### 048 EP0CS

Endpoint 0 control/status

Bits | Default | Description
-----|---------|------------
0    | 0       | ACK. Send ACK
1    | 0       | NAK. Send NAK
2    | 0       | IN. Accept IN data
3    | 0       | STALL. Send STALL
6..4 | ?       | ?
7    | 0       | SUDAV. SETUP data available

### 080-087 

Some USB bus IRQ status bits

### 0B8-0BF SETUPDAT

EP0 SETUP data buffer

## Endpoint registers

### 1C0-1FF EP0

Endpoint 0 register block

### 200-23F EP1

Endpoint 1 register block

### 240-27F EP2

Endpoint 2 register block

### 280-2BF EP3

Endpoint 3 register block

### 2C0-2FF EP4

Endpoint 4 register block

All endpoints have the same register structure:

Offset | Description
-------|------------
0-4    | ?
5      | DMA base bits 15-8
6      | DMA base bits 23-16
7      | DMA base bits 31-24 (ignored, RAM is not so big)
8-9    | ?
A      | DMA offset bits 16-9
B      | ?
C      | Transfer length bits 7-0
D      | Transfer length bits 15-8
E      | Transfer length bits 23-16
F-12   | ?
13     | Ctrl/Stat
14-19  | ?
1A     | FIFO byte count
1B     | ?
1C     | FIFO port
1D-1F  | ?

DMA endpoint buffer RAM physical address is calculated as base+offset. Base is specified in 256 bytes increments (bits 7-0 are not visible in any register and equal to zero). Offset is specified in 512 bytes increments (one sector). Is there an offset autoincrement ?