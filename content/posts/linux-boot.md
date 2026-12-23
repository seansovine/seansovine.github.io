+++
date = '2026-12-22T08:29:53-05:00'
draft = false
title = 'Linux x86 Boot Part 1: A Quick Tour from UEFI to startup_64'
+++

I've always been most interested in the parts of software that directly
interface with the hardware. I believe you can learn a lot about things by
looking at how they behave at their boundaries, and system boot is exactly that
kind of boundary. (Possibly unrelated, but one of my favorite pastimes is
reading mystery novels.) Once the system is up and running in its state of
normal operation, you have a set of abstractions that you can rely on to smooth
over and hide many of the details of how the machine runs the code. But at boot
time none of these abstraction layers have been established yet, and the system
has to build them beneath itself as it's running. That's a great place to start
teasing apart how those abstraction layers really work.

AI has recently been very helpful in locating information on various topics as
I've been learning this. When I started I relied mostly on the excellent [Linux
Insides](https://0xax.gitbook.io/linux-insides) and [Linux Kernel
Internals](https://kernel-internals.org/) websites along with the kernel
documentation and Intel developer manuals. And of course my primary source has
been the code itself. I have not contributed to the kernel; at this point
learning about it has been a hobby and a personal interest. If you see any
problem or have any suggested improvements on what's written here, please feel
free to create an issue on the [GitHub
page](https://github.com/seansovine/seansovine.github.io) for this site.

I plan for this to be the first part of a series that looks at the Linux kernel
boot process on modern x86 systems that boot from UEFI firmware. The first few
installments will follow the code path at a high-level, before diving into many
specific initialization details.

__Editorial warning:__

I have to warn the reader that I'm a compulsive editor and polisher. So there's
a pretty good chance that if you read this and then come back a week later the
text and content might be slightly different. I will try to not remove anything
useful in that process, so hopefully later versions will only be more readable
and have more complete information.

## Cloning and building the kernel for study

I use my current system as a jumping off point when studying the kernel. So when
I want to look into a subystem or driver that can be configured in different
ways, I'll look at how that is configured on my system, and then use that to
narrow down the pathways I study in when looking at the code. The kernel can be
configured in so many different ways that it's useful to be able to single out
some "normal" pathway as a starting point.

My primary system is a moderately high-performance Intel x86-64 laptop that is a
couple of years old. The operating system I'm using is Linux Mint 22.3, which is
based on Ubuntu 24.04. That probably makes it representative of what many
desktop Linux users are running.

To get started we can clone the source:

```shell
git clone --depth=1 https://kernel.org
cd linux
```

We'll use the current system's kernel config as a starting point:

```shell
cp /boot/config-$(uname -r) .config
```

We'll disable signing certificates that are configured by Ubuntu, but which we
don't have:

```shell
scripts/config --disable SYSTEM_TRUSTED_KEYS
scripts/config --disable SYSTEM_REVOCATION_KEYS
```

We'll update the config with defaults for any new variables added after our
distro's kernel version, and then build:

```shell
make olddefconfig
make -j$(nproc)
```

Note that unlike some complex C++ projects, the kernel build process doesn't use
a lot of memory, so it's safe to build on all cores.

Finally we'll generate a `compile_commands.json` file so we can use Clangd to
help us navigate the codebase:

```shell
make compile_commands.json
```

If you're exploring the kernel source you've almost surely already settled on a
favorite text editor and set of development tools, but I find VS Code with the
Clangd extension to be both powerful and easy to use.

## Brief background on UEFI boot

I won't go into details here, but the kernel build system produces a file
`bzImage` that packages the compiled kernel binary in a stripped and compressed
form into a single file along with several other pieces that aid in the boot
process. These pieces include among other things standalone code to decompress
the binary, an EFI stub program that is the initial program UEFI runs before
decompression, and a PE/COFF boot header that points to the location of the EFI
stub entrypoint.

There is much more that could be said about each of these things, but we won't
get bogged down here at this point. I plan to write more later that fills in
various details. But we can mention that UEFI is a system firmware that is
stored in a non-volatile memory on the motherboard and that runs on the
processor when it is first powered up. It replaces the earlier BIOS firmware,
and is responsible for detecting and initially configuring the hardware in ways
that are dependent on specific details of the motherboard, processor, and
peripherals. Microsoft played an active role in the early development of the
UEFI firmware standard, and it's probably not surprising that UEFI looks for an
executable in the Microsoft PE/COFF format when it starts an operating system
binary.

UEFI does important things like handing the operating system a map of the
physical memory addresses and initializing the PCIe root complex. The specific
details of how it does this are mostly a black box, as they run as
implementations of UEFI services provided by vendors as compiled binaries. Of
course, binaries can be reverse-engineered, say by security researchers, but we
won't do that here. One great benefit of UEFI is that it takes the processor
from 16-bit real mode to 64-bit long mode for you, ending with a set of
identity-mapped page tables in place (for which virtual and physical addresses
are the same). Earlier BIOS boot flows had to do all of this work manually, and
_Linux Insides_ walks through the interesting details, if you want to see them.

## The UEFI entry point

My system uses the GRUB 2 bootloader, as configured on the Mint install image.
The GRUB bootloader is implemented as a UEFI application, and the way it starts
the Linux kernel has been an evolving thing. Ubuntu and its derivatives now use
the most current incarnation, the EFI boot stub, which we can verify with

```shell
grep CONFIG_EFI_STUB /boot/config-$(uname -r)
```

Confusingly,

```shell
grep CONFIG_EFI_HANDOVER_PROTOCOL /boot/config-$(uname -r)
```

also returns "y", indicating that support for the older, deprecated handover
protocol is also enabled. Apparently this is done for backwards compatibility on
some systems, but it's worth noting because it can be confusing when it shows up
in some `#ifdef` sections in the kernel code.

Given that we use the boot stub, when UEFI starts the kernel binary it calls the
function

```C
efi_status_t __efiapi efi_pe_entry(efi_handle_t handle,
				   efi_system_table_t *sys_table_arg)
{
	efi_stub_entry(handle, sys_table_arg, NULL);
}
```

whose signature matches what is expected by the UEFI spec. Note that the offset
of this function in the `bzImage` binary is stored in the aforementioned PE/COFF
header. It's done this way so that GRUB can use UEFI services to actually load
and start the kernel. Among other things this allows the use of standardized
Secure Boot.

Note that UEFI hands this function two parameters. The first, `handle`, acts as
an identifier to the any UEFI firmware services we might call, to identify the
application on behalf of which the service is being called. The second,
`sys_table_arg` points to an EFI system table structure, which contains both
pointers to UEFI service functions and a pointer the ACPI tables. We won't go
into details here, but ACPI tables are how UEFI passes information about the
hardware configuration of the system to the operating system. In particular it
has all the information the system needs to communicate with the PCI root hub
and enumerate PCI devices later in the system initialization. The kernel command
line arguments are also retrieved by calling a UEFI service, and are used
throughout the rest of the boot process.

As we can see, this entry point function immediately calls `efi_stub_entry`.
This function does several important things, including getting boot parameter
data from EFI and using the still-running EFI boot services to initialize the
graphics and PCI subsystems. But perhaps most importantly, it calls

```c
status = efi_decompress_kernel(&kernel_entry, boot_params);
```

to decompress the kernel binary contained in `bzImage` and load it into memory.
In doing so it sets `kernel_entry` to the physical memory address of the entry
point decompressed kernel. In principle it is able to get the address of this
entry point (relative to the start of the ELF binary) from the `e_entry`  field
of the ELF header. But there is one important wrinkle, which we'll now discuss.

### KASLR and virtual address fixups

In a way the linker will be the main character of this story. The kernel is
linked so that it expects to be loaded at address `0xffffffff81000000 `. We
could go into great detail on this as well, but we'll just mention that in Linux
the upper half of the virtual address space is reserved for use by the kernel.
It is mapped into the address space of every process, through shared page tables
below the top level, while the lower half is mapped uniquely for each process.

But recall that UEFI starts with a set of _identity mapped_ page tables loaded.
We'll briefly also note that on an x86 machine the special register `cr3` holds
a pointer to the base page table, and all other page table levels are referenced
hierarchically starting form the base table. This introduces a complication
because the kernel is loaded into memory at a low physical address. This means
that when the kernel starts the CPU state (for example the current instruction
pointer register `%rip`) is running as if the kernel was also loaded at a low
virtual address. It turns out we can mostly get away with this because x86 code
typically uses relative offsets in jump and function call addresses. But there
are cases where specific virtual addresses must be referenced; we'll discuss
those below.

Now, to make this part of the process even more complicated, we have the
security feature Kernel Address Space Layout Randomization (KASLR). This shifts
the physical address at which the kernel is loaded by a random amount, and also
shifts the virtual addresses of the kernel by a random amount. This prevents
having stable addresses that would allow attackers to find important kernel code
and data at predictable locations. However, it means that when page tables with
actual runtime kernel addresses are built, they have to account for these
offsets.

We'll discuss some implications of this more later. But here we'll mention that
it requires _relocation fixups_. Specifically, for various reasons there are
places in the kernel binary where specific virtual addresses of other code and
data are stored. This works on the assumption that when the linker constructs
the final binary it will use relative code offsets in the binary and a known
load offset to fill in these hard-coded virtual addresses appropriately. This
means when the binary is loaded, the referenced pieces of code and data will
actually be at those stored virtual addresses the rest of the code thinks
they'll be at. By itself, though, the KASLR shift breaks that.

The kernel solution is to create a list of all the data symbols that reference
locations where these offsets are stored, called the _relocation table_, and
then to go through these locations and update the stored location by adding the
KASLR offset to each one. This is also feasible because most compiled x86 code
uses relative offsets or dynamic indirection mechanisms (with dynamically loaded
objects), so that specific virtual addresses are rarely needed in the compiled
code. These relocations are done by

```c
static void handle_relocations(void *output, unsigned long output_len,
			       unsigned long virt_addr)
```

which is called by `decompress_kernel`. I haven't gotten around to looking at
how this works on other platforms like ARM.

This is all really confusing, but in the next post we'll see a specific example
of a relocation variable, which will help make things more clear.

### Finishing the stub entrypoint and jumping into the kernel

The last thing the EFI entry point does is call `exit_boot` to shut down the
UEFI boot services and transition to runtime services, and trigger any final
hardware boot initialization processes.

Then, we jump to the kernel entry point with

```c
static void __noreturn enter_kernel(unsigned long kernel_addr,
				    struct boot_params *boot_params)
{
	/* enter decompressed kernel with boot_params pointer in RSI/ESI */
	asm("jmp *%0"::"r"(kernel_addr), "S"(boot_params));

	unreachable();
}
```

Note that this is using the kernel physical load address in `kernel_address`,
and that the `*` after the `jmp` mnemonic means we're using an indirect jump. An
indirect jump replaces `%rip` with the value contained at the operand's memory
address, as opposed to a relative jump which adds an offset to `%rip`. And, the
`"r"` in the inline assembly indicates that the `kernel_address` value will
first be moved into a general purpose register, and then `jmp` will reference
the value in that register.

Note also that addresses in long-mode assembly are always virtual addresses, but
this works because we currently have the identity-mapped page tables loaded.

## In the next installment

We'll stop here for now, where we jump into the kernel entry point, which is at
the symbol `startup_64` in the assembly file `head_64.S`. Next time, we'll look
at what happens there along the pathway from `startup_64` to `start_kernel`
where most of the significant system initialization takes place. This will
include such highlights as the point where we use a relocation variable to
transition the processor from the low identity-address space to the runtime
virtual address space, and the point where we jump from initial assembly code
back into C code.

There are many things we've skipped or glossed over here (like initramfs) that
we might try to come back to later as well. But that's it for now. To be
continued soon...