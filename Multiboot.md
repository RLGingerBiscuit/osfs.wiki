Multiboot is a stupid simple bootloader for x86. To keep things simple, I'm using Multiboot 1 (and that's what I mean when I use Multiboot from hereon).

A Multiboot-compatible bootloader (such as Grub) searches the first 8KiB of the executable for it's header by using a specific magic number (`0x1BADB002`). Once found, it reads the rest of the Multiboot header, containing things such as configuration flags and simple checksum, alongside a number of optional fields depending on the flags set.

In the current state of my OS, all that is needed are `MB_ALIGN` (`1<<0`), ensuring all modules are 4KiB aligned (which makes for nice paging later on), and `MB_MEMINFO` (`1<<1`), which provides a full map of both available and reserved memory.