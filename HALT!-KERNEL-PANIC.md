# Definition

A Kernel Panic in Atlas happens when a instruction or a machine check (in some cases) caused a irreversible damage to the machine, so KAta as default will prompt a kernel panic screen with different technical information and it repeatedly halts the CPU, particularly with the `panic_screen` variable set to 0 build it will display:

- STOP CODE: Prompts the actual cause of the kernel panic
- ERROR CODE: Prompts the error code
- FPU STATE: Not really a useful information but indicateds the FPU state (no way)
- INT NUMBER: Prompts the Interrupt Number
- RFLAGS: Prompts the current state of the CPU
- SYSTEM UPTIME: Literally the systems uptime in seconds


## STOP CODE

There are a lot of stop codes that are implemented in Atlas, so yeah this are all of them (source from osdev fault handlers)

| STOP CODE| HEX VECTOR VALUE  |
| :---------------- | :------: |
| PAGE_FAULT        |   0xE    |
| DOUBLE_FAULT      |   0x8|
| TRIPLE_FAULT      |  ??   |
| GENERAL_PROTECTION_FAULT |  0xD   |
| DIVISION_ERROR|  0x0   |
| DEBUG|  0x1   |
| BREAKPOINT|  0x3   |
| OVERFLOW|  0x4   |
| BOUND_RANGE_EXCEEDED|  0x5   |
| INVALID_OPCODE|  0x6   |
| DEVICE_NOT_AVAILABLE|  0x7   |
| INVALID_TSS|  0xA   |
| SEGMENT_NOT_PRESENT|  0xB   |
| STACK-SEGMENT_FAULT|  0xC   |
| x87_FLOATING-POINT_EXCEPTION|  0x10   |
| ALIGNMENT_CHECK|  0x11   |
| MACHINE_CHECK|  0x12   |
| SIMD_FLOATING-POINT_EXCEPTION|  0x13   |
| VIRTUALIZATION_EXCEPTION|  0x14   |
| CONTROL_PROTECTION_EXCEPTION|  0x15   |
| HYPERVISOR_INJECTION_EXCEPTION|  0x1C   |
| VMM_COMMUNICATION:EXCEPTION|  0x1D   |
| SECURITY_EXCEPTION|  0x1E|

## ERROR CODE

There aren't any real usage on errors codes, the only thing that might be true that each error code is associated with the interrupt.


## DIVISION_ERROR

This error is actually strange. Instead of making a black hole in your system, when there is a division by zero it might be panic to INVALID_OPCODE, panic to a another fault or do nothing.


## RSDP_NOT_VALID

Usually happens after compiling Atlas, rebooting solves the issue.


# The Green HALT! KERNEL PANIC

To cause it you'll need to some how mess up the PrepareInterrupts function in `kataUtil.cpp`

# The Red KERNEL PANIC

Recently added, it's a new kernel panic screen that can be changed by setting `panic_screen` to 1 in panic.cpp

![Screenshot 2024-08-16 163041](https://github.com/user-attachments/assets/a85c6fae-2602-4808-947e-1193edefbbe9)

