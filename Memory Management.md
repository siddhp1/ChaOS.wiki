## `mmu.c`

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

## `page.c`

### Page Array and Free List

The page array and free list is illustrated below:

![Page array and free list](media/free_list.svg)

## `kmap.c`

### kmap

- Physical pages are mapped to kernel virtual addresses by adding `0xFFFF 0000 0000 0000` to the physical address and vice versa

## `pgtable.c`

### Identity and Higher-Half Mapping

The identity and higher-half mapping is illustrated below:

![Identity and higher-half mapping](media/identity_higher_half_mapping.svg)

### L3 Mapping

The L3 mapping used by user processes and kernel heap is illustrated below:

![L3 mapping](media/pgtable.svg)

### Block Sizes

- L0 block size: `512 GiB`  
- L1 block size: `1 GiB`  
- L2 block size: `2 MiB`  
- L3 block size: `4 KiB`

### Page Table Entry Fields

- Valid
- Table
- Access flag
- Inner share
- AttrIndx
- PXN
- UXN

## `user_pgtable.c`

### Copy Page Directory

- Recursively copies page tables and page table entries
- For each page table, iterate through the entries. If an entry points to another table, a new table is created, and the contents are copied recursively. Otherwise, a new page is allocated, and its contents are copied from the original page.
- If the copying fails at any point, the entire copied directory is deleted

### Free Page Directory

- Recursively frees page tables
- For each page table, iterate through the entries. If an entry points to another table, that table is freed recursively. Otherwise, the page is freed.
- After all of the page table entries are freed, the page itself is freed

## `user_access.c`

### User Range Check

- Checks that user virtual addresses are within the correct boundaries

### Copy From User

- Copies data from user-mapped addresses into kernel-mapped memory for safe access

## `fault.c`

### Data Abort Handler

- Dumps ELR, ESR, FAR, SPSR registers and panics

### Prefetch Abort Handler

- Dumps ELR, ESR, FAR, SPSR registers and panics

## References

- [Table Descriptor Format Documentation](https://developer.arm.com/documentation/ddi0487/maa/-Part-D-The-AArch64-System-Level-Architecture/-Chapter-D8-The-AArch64-Virtual-Memory-System-Architecture/-D8-3-Translation-table-descriptor-formats/-D8-3-1-VMSAv8-64-descriptor-formats)
- [Device Memory Documentation](https://developer.arm.com/documentation/107565/0101/Memory-system/Memory-types-and-attributes/Device-memory)
- [MAIR_EL1 Documentation](https://developer.arm.com/documentation/ddi0601/2025-12/AArch64-Registers/MAIR-EL1--Memory-Attribute-Indirection-Register--EL1-)
- [TCR_EL1 Documentation](https://developer.arm.com/documentation/ddi0601/2025-12/AArch64-Registers/TCR-EL1--Translation-Control-Register--EL1-)
- [Virtual Address Size Documentation](https://developer.arm.com/documentation/101811/0105/Address-spaces/Size-of-virtual-addresses)
- [SCTLR_EL1 Documentation](https://developer.arm.com/documentation/ddi0601/2025-12/AArch64-Registers/SCTLR-EL1--System-Control-Register--EL1-)
- [VMALLE1S Documentation](https://developer.arm.com/documentation/ddi0601/2025-12/AArch64-Instructions/TLBI-VMALLE1IS--TLBI-VMALLE1ISNXS--TLB-Invalidate-by-VMID--All-at-stage-1--EL1--Inner-Shareable)
