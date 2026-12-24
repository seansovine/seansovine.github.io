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
Insides](https://0xax.gitbook.io/linux-insides), [Linux Kernel
Internals](https://kernel-internals.org/), and [Linux Kernel
 Labs](https://linux-kernel-labs.github.io/refs/heads/master/) sites along with
the kernel documentation and Intel developer manuals. And of course my primary
source has been the code itself. I have not contributed to the kernel; at this
point learning about it has been a hobby and a personal interest. If you see any
problem or have any suggested improvements on what's written here, please feel
free to create an issue on the [GitHub
page](https://github.com/seansovine/seansovine.github.io) for this site.

I plan for this to be the first part of a series that looks at the Linux kernel
boot process on modern x86 systems that boot from UEFI firmware. The first few
installments will follow the code path at a high-level, before diving into many
specific initialization details.

## Cloning and Building the Kernel for Study

I use my current system as a jumping-off point when studying the kernel. So when
I want to look at a driver for a certain device or a subsystem that can be
configured in different ways, I'll first look at which driver is used or how
that subsystem is configured on my system. Then I'll use my system's
configuration to narrow down the pathways I study in the code. The kernel can be
configured in so many different ways that it's useful to be able to single out
some particular pathway as a starting point.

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

## Brief Background on UEFI Boot

I won't go into details here, but the kernel build system produces a file
`bzImage` that packages the compiled kernel binary in a stripped and compressed
form along with several other pieces that aid in the boot process into a single
file. These pieces include standalone code to decompress the binary, an EFI stub
program that is the initial program UEFI runs before decompression, and a
PE/COFF boot header that points to the location of the EFI stub entry point.

There is much more that could be said about each of these things, but we won't
get bogged down at this point. I plan to write more on this later that will fill
in various details. Here we can mention that UEFI is a system firmware that is
stored in a non-volatile memory on the motherboard and runs on the processor
when it is first powered on. It replaces the earlier BIOS firmware, and is
responsible for detecting and initially configuring the hardware in ways that
are dependent on specific details of the motherboard, processor, and
peripherals. Microsoft played an active role in the early development of the
UEFI standard, so it's probably not surprising that UEFI looks for an executable
in the Microsoft PE/COFF format when it starts an operating system binary.

UEFI does important things like handing the operating system a map of the
physical memory addresses and initializing the PCIe root complex. The specific
details of how it does this are mostly a black box, because they run as
implementations of UEFI services provided by vendors as compiled binaries. Of
course, binaries can be reverse-engineered, say by security researchers, but we
won't do that here. One great benefit of UEFI is that it takes the boot
processor from 16-bit real mode to 64-bit long mode for you, ending with a set
of identity-mapped page tables in place (for which virtual and physical
addresses are the same). Earlier BIOS boot flows had to do all of this work
manually, and _Linux Insides_ walks through the interesting details of that
process in Linux, if you want to see them.

The secondary processors still have to go through the transition from 16-bit
real mode through 32-bit protected mode into 64-bit long mode. This process is
called the "trampoline", and is run from the `kernel_init` process after some
setup is done earlier in initialization. The `kernel_init` process has PID 1 and
eventually replaces itself with the userspace init process, which is systemd on
our system. We'll eventually add a post that goes through more details on this,
because they are interesting.

## The UEFI Entry Point

My system uses the GRUB 2 bootloader, as configured in the Mint install image.
GRUB 2 is implemented as a UEFI application, and the way it starts the Linux
kernel has evolved over time. Ubuntu and its derivatives now use the most recent
incarnation of that process, the EFI boot stub, which we can verify with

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
as active in some `#ifdef` sections in the kernel code.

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
`sys_table_arg`, points to an EFI system table structure, which contains among
other things pointers to UEFI service functions and a pointer the ACPI tables.

We won't go into details here, but ACPI tables are how UEFI passes information
about the hardware configuration of the system to the operating system. In
particular it contains all the information the system needs to communicate with
the PCIe root complex and enumerate PCI devices later in the system
initialization. ACPI is itself a complex specification, and the kernel includes
a copy of the ACPICA reference implementation in the source tree. The kernel
command line arguments are also retrieved by calling a UEFI service, and are
used throughout the rest of the boot process.

As we can see, this entry point function immediately calls `efi_stub_entry`.
This function does several important things, including getting boot parameter
data from UEFI and using the UEFI boot services to initialize the graphics and
PCI subsystems. But perhaps most importantly, it calls

```c
status = efi_decompress_kernel(&kernel_entry, boot_params);
```

to decompress the kernel binary contained in `bzImage` and load it into memory.
In doing so it sets `kernel_entry` to the physical memory address of the entry
point of the decompressed kernel. In principle it is able to get the runtime
virtual address of this entry point from the `e_entry` field of the ELF header.
But there is one important wrinkle, which we'll now discuss.

### KASLR and Virtual Address Fixups

In a way the linker will be the main character of this part of the story. The
kernel is linked so that it expects to be loaded at runtime virtual address
`0xffffffff81000000 `. We could go into great detail on this as well, but we'll
just mention that in Linux the upper half of the virtual address space is
reserved for use by the kernel. It is mapped into the address space of every
process, through shared page table structures below the top level, while the
lower half is mapped uniquely for each process.

We'll briefly note that on an x86 machine the special register `cr3` holds a
pointer to the base page table, and all other page table levels are referenced
hierarchically by following entry pointers starting from the base table down to
the lowest level.

But, recall that UEFI starts with a set of _identity mapped_ page tables loaded.
 This introduces a complication because the kernel is loaded into memory at a
low physical address. This means that when the kernel starts the CPU state (for
example the current instruction pointer register `%rip`) is running as if the
kernel was also loaded at a low *virtual* address. It turns out we can mostly
get away with this because x86 code typically uses relative offsets in jump and
function call addresses. But there are cases where specific virtual addresses
must be referenced, so eventually we need the CPU to run from the higher virtual
address space that the kernel is linked to be loaded at.

Now, to make this part of the process even more complicated, we have the
security feature Kernel Address Space Layout Randomization (KASLR). This feature
shifts both the physical and virtual addresses at which the kernel is loaded by
a random amount on each boot. This prevents having stable addresses that would
allow attackers to use exploits that rely on important kernel code and data
being at predictable locations. However, it means that when page tables with
actual runtime kernel addresses are built, they have to account for these
offsets.

We'll discuss some more implications of this later, but here we'll mention that
it requires _relocation fixups_. For various reasons there are places in the
kernel binary that store the specific virtual addresses of other code and data
in the binary. Instructions can then reference these stored virtual addresses at
runtime, for example when it is required to jump to an address directly instead
of by a relative offset. When the linker constructs the final binary it uses
relative code offsets in the linked binary and a known load offset to fill in
these hard-coded virtual addresses appropriately. The build process includes the
location of all such stored virtual addresses in a _relocation table_ that is
appended to the linked kernel binary. However, the KASLR virtual address shift
isn't included in these stored addresses, as that shift isn't known at link
time.

The kernel's solution to this is to iterate through the relocation table entries
and add the KASLR offset to the virtual address stored at the location specified
by each entry. This is feasible because most compiled x86 code uses relative
offsets, so that specific virtual addresses are rarely needed in the compiled
code, except in certain specific cases like statically-initialized function
pointer values in operation table structs. This is true even given that the
kernel is not compiled with position-independent code.

The relocations are applied by

```c
static void handle_relocations(void *output, unsigned long output_len,
			       unsigned long virt_addr)
```

which is called by `decompress_kernel`. I haven't gotten around to looking at
how this works on other platforms like ARM.

This can all be quite confusing, but we'll see a specific example of a
relocation variable in the next post, which will help make things clearer.

### Finishing the Stub Entrypoint and Jumping into the Kernel

The last thing the EFI entry point does is call `exit_boot`, which shut downs
the UEFI boot services and transitions to runtime services, and triggers any
final hardware boot initialization processes.

Then it finally jumps to the kernel entry point with a call to

```c
static void __noreturn enter_kernel(unsigned long kernel_addr,
				    struct boot_params *boot_params)
{
	/* enter decompressed kernel with boot_params pointer in RSI/ESI */
	asm("jmp *%0"::"r"(kernel_addr), "S"(boot_params));

	unreachable();
}
```

Note that this uses the kernel physical load address stored in `kernel_address`,
and that the `*` after the `jmp` mnemonic means we're using an indirect jump. An
indirect jump replaces `%rip` with the value contained at the operand's memory
address, as opposed to a relative jump which adds an offset to `%rip`. The `"r"`
in the inline assembly indicates that the `kernel_address` value will first be
moved into a general purpose register, and then `jmp` will reference the value
in that register. The "S" says that `boot_params` should be stored in the `%rsi`
register, where the kernel entry point expects to find them.

Note also that addresses in long-mode assembly are always virtual addresses, but
this code works because we currently have the identity-mapped page tables
loaded.

## In the next Installment

We'll stop here for now, where we jump into the kernel entry point. But looking
forward, that entry point is located at the symbol `startup_64` in the assembly
file `head_64.S`. In the next post we'll look at what happens along the pathway
from `startup_64` to `start_kernel` where most of the significant system
initialization takes place. This will include such highlights as the use of a
jump to a relocation variable address to transition the processor from the
identity address space to the final high virtual address space, and the point
where we jump from the initial assembly code back into C code.

There are many things (like initramfs) we have skipped or glossed over here that
we might try to come back to later as well. But that's all for now. To be
continued soon...
