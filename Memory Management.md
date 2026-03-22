## `mmu.c`

### Page Table Mappings

The identity and higher-half mapping is illustrated below:

![Identity and higher-half mapping](media/out/identity_higher_half_mapping.svg)

**L1 block size:** `1 GiB`  
**L2 block size:** `2 MiB`

### Page Table Entry Fields

- Valid
- Table
- Access flag
- Inner share
- AttrIndx
- PXN
- UXN

### Enable MMU

- **Set `MAIR_EL1`**

  - Device Memory (Attribute 0)
    - Non-gathering
    - Non-reordering
    - Non-early write acknowledgment

  - Normal Memory (Attribute 1)
    - Outer write-back
      - Non-transient
      - Read-allocate
      - Write-allocate
    - Inner write-back
      - Non-transient
      - Read-allocate
      - Write-allocate

- **Set `TCR_EL1`**
  - Set T0SZ = 16 (use 48-bit virtual addresses for TTBR0)
  - Set T1SZ = 16 (use 48-bit virtual addresses for TTBR1)
  - Set TG0 = 4 KiB (granule size)
  - Set TG1 = 4 KiB (granule size)

- **Set `TTBR0_EL1`**
  - Set TTBR0_EL1 to the base physical address of the root (L0) translation table used for identity mapping

- **Set `TTBR1_EL1`**
  - Set TTBR1_EL1 to the base physical address of the root (L0) translation table used for higher-half mapping

- **Set `SCTLR_EL1`**
  - Enable MMU
  - Enable data cache
  - Enable instruction cache

## `tlb.h`

### TLB Flush All

- Invalidate all Stage 1 translations

## References

- [Table Descriptor Format Documentation](https://developer.arm.com/documentation/ddi0487/maa/-Part-D-The-AArch64-System-Level-Architecture/-Chapter-D8-The-AArch64-Virtual-Memory-System-Architecture/-D8-3-Translation-table-descriptor-formats/-D8-3-1-VMSAv8-64-descriptor-formats)
- [Device Memory Documentation](https://developer.arm.com/documentation/107565/0101/Memory-system/Memory-types-and-attributes/Device-memory)
- [MAIR_EL1 Documentation](https://developer.arm.com/documentation/ddi0601/2025-12/AArch64-Registers/MAIR-EL1--Memory-Attribute-Indirection-Register--EL1-)
- [TCR_EL1 Documentation](https://developer.arm.com/documentation/ddi0601/2025-12/AArch64-Registers/TCR-EL1--Translation-Control-Register--EL1-)
- [Virtual Address Size Documentation](https://developer.arm.com/documentation/101811/0105/Address-spaces/Size-of-virtual-addresses)
- [SCTLR_EL1 Documentation](https://developer.arm.com/documentation/ddi0601/2025-12/AArch64-Registers/SCTLR-EL1--System-Control-Register--EL1-)
- [VMALLE1S Documentation](https://developer.arm.com/documentation/ddi0601/2025-12/AArch64-Instructions/TLBI-VMALLE1IS--TLBI-VMALLE1ISNXS--TLB-Invalidate-by-VMID--All-at-stage-1--EL1--Inner-Shareable)
