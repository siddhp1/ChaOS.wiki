## `kernel_linker.ld`

### Memory Layout

The kernel memory layout is illustrated below:

![Kernel memory layout](media/kernel_linker.svg)

Base physical address: `0x4000 0000`  
Higher-half offset: `0xFFFF 0000 0000 0000`

### Alignment Requirements

- Stack Pointer
  - Must be double word-aligned
  - Refer to: [ARM Procedure Call Standard](https://developer.arm.com/documentation/107656/0101/Getting-started-with-Armv8-M-based-systems/Procedure-Call-Standard-for-Arm-Architecture--AAPCS-)

- `.text`
  - Aligned to `0x800` (exception vector alignment)
  - Defined in `vectors.S`

- `.bss`
  - Aligned to `0x1000` (page boundary)
  - Defined in `mmu.c`

- `.initramfs`
  - Aligned to `0x1000` (page boundary)

## `kernel_boot.S`

### Boot Process

1. Park secondary cores
2. Load stack pointer
3. Detect EL and drop to EL1 if in EL2
4. Disable FP/NEON
5. Zero `.bss` section
6. Initialize MMU
7. Jump to higher-half addresses
8. Zero TTBR0
9. Flush TLB
10. Jump to `kernel_entry`

### Notes

- Secondary cores are parked as they are unused
- FP/NEON is disabled as it is unused
- TTBR0 is zeroed as it is not needed after switching to higher-half addressing
- TLB flush is only performed for core 0 (active core)
