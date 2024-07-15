# Requirements:
- Atlas or atlas-dev source code: `git clone https://github.com/totallynotdrait/atlas-dev`
- Cross-compiler: (see [this tutorial](https://www.youtube.com/watch?v=-v6uRjpR_0M&list=PLxN4E629pPnKKqYsNVXpmCza8l0Jb6l8-&index=6&ab_channel=Poncho) on how you can install it)
- qemu-system-x86_64: On linux do `sudo apt install qemu-system`, on Windows see [this tutorial](https://www.youtube.com/watch?v=cJzBHXZWxy4&ab_channel=HikmatEUstad) on how you can install it
- If you are on Window, you'll need to install Windows Subsystem for Linux, see [this tutorial](https://www.youtube.com/watch?v=mpPbKEeWIHU&list=PLxN4E629pPnJxCQCLy7E0SQY_zuumOVyZ&ab_channel=Poncho) on how you can install it

# Building:
First need to make sure to update your system.
You can build Atlas and the bootloader using Makefile or using the batch or shell scripts which they will build the kernel and bootloader automatically.

- `kernel/build.sh`: Builds the Bootloader, Kernel and makes the image to be runned with QUMU.
- `kernel/mkiso.sh`: Experimental script using xorriso to make a ISO image.