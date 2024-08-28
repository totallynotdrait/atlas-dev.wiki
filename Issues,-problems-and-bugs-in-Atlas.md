# The problems

There are a lot of problems in Atlas, like rainbow lines or dots when the screen scrolls (caused by the poorly made scroll_up function), keyboard will mess up when the user types while Atlas booting and some more. The biggest one that causes Atlas unusable on both Virtual Machine and real hardware is not only RSDP_NOT_VALID fault, but Atlas stuck at `Mapping memory...` step or in rare cases `Locking pages and mapping memory...`. The problem was so bad that my computers make a really high pitched noise from the CPU, meaning that is extremely on heavy usage. I actually didn't know why it happen. It was so bad that the panic screen couldn't even display in time. Then today 29/08/2024 at about 1:12:30, Ive compiled Atlas using a standard GCC compiler and not the cross platform one, runned and saw that the panic screen would show.

# Da Big Problem
The panic screen was strange because the `panicMessage` is `STACK_CHECK_FAILED`, but it wasn't a fault or trap from `interrupts.h`, but from `entry.cpp`. `__stack_chk_fail`, `__stack_chk_guard` and others, are functions that the GCC compiler generates when something pretty bad happend. In particular the `__stack_chk_fail` is called when a stack overflow or corruption happens kinda like a Segmentation fault. Ive actually added this function for debugging reasons, but now its pretty useful 

# So whats next?
I don't know, because there aren't any typos on the bootloader and from the preparing memory stuff.