## `kernel_linker.ld`

### Memory Layout

The kernel memory layout is illustrated below:

![Kernel memory layout](media/out/kernel_linker.svg)

**Base physical address:** `0x4000 0000`  
**Higher-half offset:** `0xFFFF 0000 0000 0000`

### Alignment Requirements

- **Stack Pointer**
  - Must be double word-aligned
  - Refer to: [ARM Procedure Call Standard](https://developer.arm.com/documentation/107656/0101/Getting-started-with-Armv8-M-based-systems/Procedure-Call-Standard-for-Arm-Architecture--AAPCS-)

- **`.text`**
  - Aligned to `0x800` (exception vector alignment)
  - Defined in `vectors.S`

- **`.bss`**
  - Aligned to `0x1000` (page boundary)
  - Defined in `mmu.c`

- **`.initramfs`**
  - Aligned to `0x1000` (page boundary)

## `kernel_boot.S`

### Boot Process

1. Load stack pointer
2. Disable FP/NEON
3. Zero `.bss` section
4. Initialize MMU
5. Jump to higher-half addresses
6. Zero TTBR0
7. Flush TLB
8. Jump to `kernel_entry`

### Notes

- **FP/NEON Disabled**
  - Not currently used, so disabled during boot

- **TTBR0 Zeroed**
  - Not needed after switching to higher-half addressing

- **TLB Flush**
  - Performed for the local core since only one core is active during boot
