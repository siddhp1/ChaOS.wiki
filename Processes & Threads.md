## `task.c`

### Task Fields

- `state`: task state (`TASK_READY`, `TASK_RUNNING`, `TASK_BLOCKED`, `TASK_ZOMBIE`, `TASK_SLEEPING`)
- `pid`: task PID
- `fn`: pointer to task entry function
- `arg`: arguments for entry function
- `stack`: virtual address of kernel stack page
- `irq_sp`: virtual address of IRQ frame on kernel stack
- `time_slice`: number of ticks remaining in time slice
- `wakeup_tick`: system tick when the task is to be woken up from sleep
- `mode`: task mode (`TASK_MODE_KERNEL`, `TASK_MODE_USER`)
- `TTBR0`: physical address of page directory
- `exit_status`: task exit status code
- `parent`: pointer to the parent task
- `first_child`: pointer to the first child
- `sibling_next`: pointer to the next sibling
- `next`: pointer to the next task in the queue that the task is in

### Allocate Task

- Allocates a page, and then creates and returns a task structure on that page with all fields zeroed

### Allocate Stack

- Allocates and returns a page to be used as the kernel stack

### Create IRQ Frame

- Places the entry function and user stack top (if applicable) in the tasks IRQ frame (located at the top of the task's kernel stack) at the `ELR` and `SP_EL0` offsets respectively
- Sets `SPSR_EL1` to use the `SP_EL1` stack pointer register for the trampoline functions

### Destroy Task

- Disconnects all familial relationships
- Frees page directory if task is a user process
- Frees kernel stack and task

## `pid.c`

### `pid_alloc`

- Returns a new pid for each call, ensuring unique PIDs for each task

## `kthread.c`

### Create Kernel Thread

- Initializes the kernel stack
- Assigns a unique PID
- Sets pointers to the assigned function and its arguments
- Sets `irq_sp` to NULL
- Initializes the time slice to the default time slice value
- Sets task mode to `TASK_MODE_KERNEL`
- Creates an IRQ frame for the task, setting up the kernel stack and entry point to the trampoline
- Enqueues the task into the scheduler for execution

### Kernel Thread Entry Trampoline

- Trampoline function calls the actual thread function with its args
- After thread function returns, the task is added to the zombie queue and its time slice is yielded

## `user_thread.c`

### Create User Thread

- Calls load user image
- Adds the task as a child of the parent task (task from which the create call originates)
- Initializes the kernel stack
- Sets pointers to the trampoline function (no arguments)
- Sets `irq_sp` to NULL
- Initializes the time slice to the default time slice value
- Sets task mode to `TASK_MODE_USER`
- Creates an IRQ frame for the task, setting up the kernel stack, entry point (to the trampoline) and the user stack to the virtual address of the user stack page
- Enqueues the task into the scheduler for execution

The user process family tree is illustrated below:

![Family tree](media/family_tree.svg)

### Load User Image

- Allocates a new page directory for the process
- Loads the code passed into the function into the process' address space (starting at `USER_VIRT_ENTRY`)
- Allocates a user stack page
- Sets the `TTBR0` member to the process' L0 table base physical address, and updates the `TTBR0` register if the task is the current task (used if execve is called)

### Enter User Mode Trampoline

- Sets `TTBR0` to the process' page directory base
- Calls an assembly helper in `enter_user_mode.S` to set `SPSR_EL1` to EL0, set `ELR_EL1` to `USER_VIRT_ENTRY`, set `SP_EL0` to `USER_STACK_TOP`, and clearing all general-purpose registers before executing eret

## `scheduler.c`

The scheduler flow is illustrated below:

![Scheduler flow](media/scheduler.svg)

### Run Task

- The `schedule` function is called every time an interrupt request is issued. If `need_schedule` is true (either by a task yielding or through time slice expiry) the task at the head of the ready queue is ran
- Tasks are ran by setting the `TTBR0` register to the process' L0 table base physical address (if it is a user process) and returning their `irq_sp`, which is used to restore registers from the task's IRQ frame
- At the beginning of an interrupt request, the currently executing task's context is stored into its IRQ frame. At the end of the IRQ, the next task's context is restored from its IRQ frame (see `vectors.S`)

### Boot/Idle Task

- On `scheduler_init`, the kernel entry function is initialized as the boot task with PID 0
- This task is used as the idle task whenever the ready queue is empty

## `wait.c`

- When a task is put into a wait state, its state is set to `TASK_BLOCKED`, and it is added to the end of the wait queue
- On unwait, the task is removed from the wait queue, added to the ready queue, and its state is set to `TASK_READY`
- `unwait_all` will remove all tasks from the wait queue and enqueues them into the ready queue

## `sleep.c`

- When a task is put to sleep, its state is set to `TASK_SLEEPING`, and it is added to the end of the sleep queue. The task will remain in the sleep queue until the system tick reaches the task's `wakeup_tick`, at which point it will be removed from the sleep queue, added to the ready queue, and its state will be set to `TASK_READY`.

## `reaper.c`

- When a task exits or destroyed, its state is set to `TASK_ZOMBIE`, and it is added to the end of the zombie queue. The reaper will periodically check the zombie queue, and when `system_tick` % `REAP_TICKS` == 0, it will free any tasks in the queue, allowing their resources to be reclaimed by the system.

## References

- [SPSR_EL1 Documentation](https://developer.arm.com/documentation/ddi0601/2026-03/AArch64-Registers/SPSR-EL1--Saved-Program-Status-Register--EL1-)
