+++
date = '2026-12-23T18:27:02-05:00'
draft = false
title = 'Linux x86 Boot Part 2: A Quick Tour from startup_64 to start_kernel'
+++

The is the second post in the series on the Linux x86 UEFI boot process. Last
time we quickly discussed UEFI firmware saw the path of execution from the EFI
stub entry point to the place where the kernel entry point `startup_64` is
called. This time, we'll start at `startup_64` and follow the code path until we
reach the function `start_kernel`.

## Hitting the High Points from `startup_64` to `start_kernel`

In this first section we'll just look at the bare minimum that is needed to
effectively trace the code path. Then we'll take a second pass and look more
closely at the things that happen along the way.

Recall that at the very end of `efi_stub_entry` we jumped to the physical
address of the kernel entry point, which we got from the decompressor. We were
able to use the physical address because we were operating with the identity
mapped page tables that were set up by the UEFI firmware.

### From `startup_64` to `common_startup_64`

Now let's take a look at `startup_64`, which is found in the file

```shell
arch/x86/kernel/head_64.S
```

This assembly function performs all the steps that need to happen before we jump
to the high memory virtual address where the kernel will reside until shutdown.

For our purposes in this first pass, what we care about his how we get to the
next function. At the end of the function we see

```asm
	/* Branch to the common startup code at its kernel virtual address */
	ANNOTATE_RETPOLINE_SAFE
	jmp	*.Lcommon_startup_64(%rip)
```

where just after the function we have the definition

```asm
	__INITRODATA
SYM_DATA_LOCAL(.Lcommon_startup_64, .quad common_startup_64)
```

At first glance this might seem a bit strange, since we're just storing the
address of another function defined not far below in the same file. But the
comment gives away the real significance. (And maybe it should have a few
exclamation marks after it!)

Because we're storing the virtual address of a symbol here, the assembler will
generate a relocation entry so that the linker can go back and fill in the
actual virtual address at link time. *But* recall from last time that symbols
that store virtual addresses will need to be fixed up after the KASLR shift is
applied. When the kernel is linked the `--emit-relocs` flag is passed so that
the records of the symbols that need link-time relocation are kept instead of
discarded. This is the _relocation table_ that we mentioned, and this is the
example of such a symbol that we promised in the last post.

In this instance, we define the local symbol `.Lcommon_startup_64` to hold the
virtual address of `common_startup_64` exactly so we can jump directly to it
with an indirect `jmp`. The reason this symbol exists is exactly so that the
linker can fill in the intended runtime virtual address of `common_startup_64`
By jumping directly to that address, we effectively transition the processor's
execution state to working relative to addresses in that range, instead of the
low direct mapping range that we've been working in.

It is worth noticing here that we switch page tables, with:

```asm
	leaq	early_top_pgt(%rip), %rcx
	addq	%rcx, %rax
```
The tables below the PGD (top-level page table) at `early_top_pgd` are
statically populated with enough high-memory mappings, and updated earlier in
this function with the physically KASLR offset and populated with as many
identity-mappings as are needed. So this intermediate page table structure
bridges the gap between the identity mapping and the full runtime tables.

I think it's also worth taking a closer look at the instruction

```asm
jmp	*.Lcommon_startup_64(%rip)
```

It turns out there is a specific variant of the binary instruction for this
case: We're making an indirect jump that sets `%rip` to an address that's stored
at another address, which is itself specified relative to the current `%rip`. I
think that can be slightly hard to parse at first glance.

### From `common_startup_64` to the C Function `x86_64_start_kernel`

The label `common_startup_64` is actually an inner label defined just after the
start of the assembly function `secondary_startup_64`. The names here are
slightly cryptic at first glance, but it makes perfect sense once you see where
they come from: We are currently running code on _just one_ CPU core. Most
systems these days have more than one CPU core, as you know, and those have to
go through a boot process too, to set up their page tables, descriptor tables
(we'll get to these later), and so on. So the code here after
`common_startup_64` is the common pathway that all CPUs must follow to reach the
destination of normal operation. But we'll get to that later too.

`secondary_startup_64` is quite a long function. As we've said we won't dig in
here, but we can mention that among the things it does are: Sets some CPU
configuration using control registers; updates the global and interrupt
descriptor tables (GDT and IDT; more on this later); updates segment registers
related to privilege level and per-CPU variables (CS and GS: more on this
later); and switching the stack pointer to the high runtime virtual address.
Yes, that's a lot of things, and we didn't list all of them. But we plan to come
back and look them more closely later.

At the end of `secondary_startup_64` we see

```asm
.Ljump_to_C_code:
	xorl	%ebp, %ebp	# clear frame pointer
	ANNOTATE_RETPOLINE_SAFE
	callq	*initial_code(%rip)
	ud2
```

In this case we jump indirectly to the function address stored at the symbol
`initial_code` because the point it jumps to will be different depending on
whether we're in a virtualized environment or whether we're running the code on
the boot CPU or a secondary CPU. In our case, running directly on hardware on
the boot CPU, we jump to the C function

```c
asmlinkage __visible void __init __noreturn x86_64_start_kernel(char * real_mode_data)
```

in the file `arch/x86/kernel/head64.c`. The `asmlinkage` macro expands to
nothing on our architecture, but it indicates to the reader that this is a
function called from assembly. (I had to straighten Gemini out on this point.
When I asked a question about it, it seemed to reference an older kernel version
or a different architecture.)

## Next Installment

This seems to be a good enough amount to cover at once.
