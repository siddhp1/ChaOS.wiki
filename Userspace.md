## `initramfs.c`

- Initializes an in-memory filesystem from a kernel-linked cpio newc binary blob (`initramfs_start` to `initramfs_end`)
- Parses the binary blob into an array of `initramfs_file` structures (name, size, data pointer)
- Performs file lookup using linear search with string comparison on filenames (`initramfs_lookup`)
- Loads initial user process (`bin/init`) from initramfs and creates its user task via `create_user_process()`

## `user_linker.ld`

- Sets program load address to `0x00400000`
- Defines entry point as `_start`
- Memory layout sections:
  - `.text`: executable code
    - `.text.boot` first (boot/entry code)
    - then all other `.text*` code
  - `.rodata`: read-only constants (strings, literals)
  - `.data`: initialized global/static variables
  - `.bss`: uninitialized globals (zero-initialized at runtime)
    - marked `NOLOAD` since it doesn’t occupy space in the binary image
    - includes `COMMON` symbols

## `user_boot.S`

- Jumps to the main function in `init.c`
- If the main function returns, triggers an SVC with `x8` = `SYS_EXIT`, exiting the main init process

## `init.c`

- Prints out the ChaOS ASCII art using write syscalls
- Starts an infinite shell loop that reads from UART
  - If the inputted string is "hello", the shell forks and executes `hello.c`
  - If the inputted string is "exit", the shell exits with status code 0
  - Otherwise, the shell outputs an error with the unknown input string

## References

- [cpio Initramfs Buffer Documentation](https://www.kernel.org/doc/Documentation/early-userspace/buffer-format.txt)
