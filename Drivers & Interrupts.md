## `gic.c`

### Initialization

- Enables the system register interface to the GIC CPU interface by setting bit 0 of `ICC_SRE_EL1` to 1
- Allows all interrupt priorities through by setting `ICC_PMR_EL1` to 0xFF
- Enables Group 1 interrupts at the CPU interface by setting `ICC_GRPEN1_EL1` to 1
- Enables the distributor and busy-waits until no register write pending
- Wakes the redistributor for the current CPU
- Configures interrupt ID 27 (timer interrupt `CNTVIRQ`) with priority 0x80 and enables it

### Acknowledge

- Returns the interrupt ID in `ICC_IAR1_EL1`

### End of Interrupt

- Writes the interrupt ID back to `ICC_EOIR1_EL1` to signal to GIC that the interrupt is finished

## `irq.c`

### Initialization

- Clears the table of IRQ handlers
- Handlers are able to register with an IRQ number and handler function

### Dispatch

- Gets the IRQ number from the GIC, ignoring spurious interrupts
- Dispatches to the handler function for that specific IRQ number
- Acknowleges the IRQ is complete when the handler returns

## `timer.c`

### Initialization

- Reads the system counter frequency from `CNTFRQ_EL0` to determine clock rate
- Calculates timer interval ticks based on desired frequency (10 Hz by default)
- Programs the virtual timer countdown by writing `timer_interval_ticks` to `CNTV_TVAL_EL0`
- Enables the virtual timer interrupt by setting bit 1 of `CNTV_CTL_EL0`
- Registers `timer_interrupt()` as the handler for IRQ `TIMER_IRQ`

### Timer Interrupt Handler

- Re-arms the timer immediately by writing `timer_interval_ticks` to `CNTV_TVAL_EL0` (schedules the next timer interrupt)
- Increments the global tick counter `system_tick`
- Calls `scheduler_tick()` to let the scheduler account for the tick (e.g., for preemption/time-slice updates, waking sleeping tasks, etc.)

## `uart.c`

### `uart_getc`

- Busy-waits until receive FIFO has data (polls `RXFE` flag)
- Reads and returns one character from `UART_DR`

### `uart_putc`

- Busy-waits until transmit FIFO has space (polls `TXFF` flag)
- Writes character to `UART_DR`

## References

- [ICC_SRE_EL1 Documentation](https://developer.arm.com/documentation/ddi0601/2026-03/AArch64-Registers/ICC-SRE-EL1--Interrupt-Controller-System-Register-Enable-Register--EL1-)
- [ICC_PMR_EL1 Documentation](https://developer.arm.com/documentation/ddi0601/2026-03/AArch64-Registers/ICC-PMR-EL1--Interrupt-Controller-Interrupt-Priority-Mask-Register)
- [ICC_IGRPEN1_EL1 Documentation](https://developer.arm.com/documentation/ddi0601/2026-03/AArch64-Registers/ICC-IGRPEN1-EL1--Interrupt-Controller-Interrupt-Group-1-Enable-Register)
- [ICC_IAR1_EL1 Documentation](https://developer.arm.com/documentation/ddi0601/2026-03/AArch64-Registers/ICC-IAR1-EL1--Interrupt-Controller-Interrupt-Acknowledge-Register-1)
- [ICC_EOIR1_EL1 Documentation](https://developer.arm.com/documentation/ddi0601/2026-03/AArch64-Registers/ICC-EOIR1-EL1--Interrupt-Controller-End-Of-Interrupt-Register-1)
- [CNTFRQ_EL0 Documentation](https://developer.arm.com/documentation/ddi0601/2026-03/AArch64-Registers/CNTFRQ-EL0--Counter-timer-Frequency-Register)
- [CNTV_CTL_EL0 Documentation](https://developer.arm.com/documentation/ddi0601/2026-03/AArch64-Registers/CNTV-CTL-EL0--Counter-timer-Virtual-Timer-Control-Register)
- [CNTV_TVAL_EL0 Documentation](https://developer.arm.com/documentation/ddi0601/2026-03/AArch64-Registers/CNTV-TVAL-EL0--Counter-timer-Virtual-Timer-TimerValue-Register)
