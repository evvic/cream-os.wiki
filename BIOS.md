> 8086 x86 architecture

- When the computer first boots, it enters BIOS (Basic Input Output System)
- BIOS contains utilities and tools that allow the OS to perform HW initialization

# BIOS Startup
1. BIOS will look for the OS to boot from on any bootable disks
1. Takes each of the bootable devices and loads them into memory at a specific location (`0x7c00`)
1. Will load the first segment of the disk into it (segment is 512 bytes)
1. Checks for the boot signature (`0xaa55`)
1. Starts executing from the start of this loaded data segment

# Setting up real mode
- Real mode is the compatibility mode where 

## Setup
```asm
org 0x7c00       ; offset/relative to 0x7c00, aka where the bootloader is loaded into memory
BITS 16          ; start in a 16-BIT mode (move into 32 or 64 after everything is up and running)
```
- `org`: do all of the addressing relative to this address

## Padding and Boot Signature
- At the very end of this bootloader assembly file will be:
```asm
times 510-($-$$) db 0
dw 0xaa55
```
- This fills the remaining segment size with nulls (`0`) up until it is 512 bytes
  - `$-$$` how many bytes the program currently takes
  - Subtract the program bytes size by 510 to get the amount of _nulls_ to append
    - It is 510 instead of 512 because the 2 byte boot signature still needs to be added at the very end

## Something
```asm
main:
    hlt         ;
```
- `HLT`: pause the CPU, generally pauses until it receives a certain interrupt

## 