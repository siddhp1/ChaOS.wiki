## `syscall.c`

### Handling EL0 Synchronous Exceptions

- On EL0 synchronous exceptions, the process' state is stored in a trapframe (same structure as `irq_frame`) at the top of its kernel stack
- If the error code of the exception is 0b10101, the source is an SVC instruction, and the syscall handler is called
- The syscall handler updates the process' `irq_sp` field with the new address of the trapframe, extracts the syscall number and arguments from the frame, and dispatches the syscall handler based on the syscall number
- After the syscall is handled, the return value is set in the trapframe's `x0` field, and the trapframe is restored into the process' registers

### Syscall Dispatch

- Function pointers to syscall handlers are registered in the `syscall_table`
- The `syscall_dispatch` function checks that the syscall number is valid and then calls the respective handler

## `sys_execve.c`

- Replaces current user process with a new initramfs program
- Copies and validates user-provided path safely from user space
- Looks up file in initramfs (allows leading slash in filepath)
- Loads the file's raw contents into memory
- Resets execution context
  - `ELR`is set to `USER_VIRT_ENTRY`
  - `SP_EL0` is set to `USER_STACK_TOP`
- Switches page tables (`TTBR0`) to the task's new memory image

## `sys_exit.c`

- Sets the task's exit status to the provided status code
- Adds the task to the zombie queue and yields the time slice, allowing the scheduler to clean up the task and free its resources

## `sys_fork.c`

- Creates a new task with its own kernel stack and page directory
- Adds the task as a child of the parent task (task from which the fork call originates)
- Copies the parent's page directory into the child's page directory
- Copies the parent's CPU context (`irq_frame`) into the child's kernel stack, with the exception of the return value register (`x0`), which is set to 0 in the child and the child's PID in the parent
- Enqueues child task for scheduling

## `sys_read.c`

- Returns an error if the file descriptor is not 0 (stdin) or the buffer is not within the userspace address range
- Gets the characters from UART, adds them to the buffer, and outputs them back to UART
- If the character is a carriage return, newline or backspace/delete, it is not added to the buffer
- Returns the number of characters read once complete

## `sys_write.c`

- Returns an error if the file descriptor is not 1 (stdout)
- Returns success early if the length passed in is not positive
- Otherwise, copies the userspace buffer to a temporary kernel buffer in 128 byte chunks using `copy_from_user` and iterates through the temporary buffer character-by-character and outputs to UART
- Returns the number of characters outputted once complete

## `libc`

### Syscall Helper

- The `syscall` function is a helper that executes `svc #0` with the arguments `a0`-`a5` and the syscall number (`nr`) placed in registers `x0`-`x5` and `x8`, respectively

### Syscall Wrappers

- The files in `libc` that correspond to syscall handlers are all userspace wrappers for their respective syscalls

## References

- [ESR_EL1 Documentation](https://developer.arm.com/documentation/ddi0601/2026-03/AArch64-Registers/ESR-EL1--Exception-Syndrome-Register--EL1-)
