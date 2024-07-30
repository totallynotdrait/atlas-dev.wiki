# Definition

A Kernel Panic in Atlas happens when a instruction or a machine check (in some cases) caused a irreversible damaged to the machine, so KAta as default will prompt a kernel panic screen with different technical information, particulary in the latest build it will display:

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
| DOUBLE_FAULT      |   True   |
| TRIPLE_FAULT      |  ??   |
| GENERAL_PROTECTION_FAULT |  False   |
| GENERAL_PROTECTION_FAULT |  False   |
| GENERAL_PROTECTION_FAULT |  False   |
| GENERAL_PROTECTION_FAULT |  False   |
| GENERAL_PROTECTION_FAULT |  False   |
| GENERAL_PROTECTION_FAULT |  False   |
| GENERAL_PROTECTION_FAULT |  False   |
| GENERAL_PROTECTION_FAULT |  False   |
| GENERAL_PROTECTION_FAULT |  False   |
| GENERAL_PROTECTION_FAULT |  False   |
| GENERAL_PROTECTION_FAULT |  False   |
| GENERAL_PROTECTION_FAULT |  False   |
| GENERAL_PROTECTION_FAULT |  False   |
| GENERAL_PROTECTION_FAULT |  False   |
| GENERAL_PROTECTION_FAULT |  False   |
| GENERAL_PROTECTION_FAULT |  False   |