+++
date = '2026-12-23T18:27:02-05:00'
draft = false
title = 'Linux x86 Boot Part 2: A Quick Tour from startup_64 to start_kernel'
+++

The is the second post in the series on the Linux x86 UEFI boot process. Last
time we quickly discussed UEFI firmware and saw the path of execution from the
EFI stub entry point to the place where we jump to the kernel entry point
`startup_64`. This time, we'll start at `startup_64` and follow the code path
until we reach the function `start_kernel`.

## Hitting the High Points from `startup_64` to `start_kernel`

In this first section we'll just look at the bare minimum that is needed to
effectively trace the code path. In a later post we'll take a second pass and
look more closely at the things that happen along the way.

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
It also does work that only needs done by the boot CPU, as secondary CPUs don't
run this code.

For our purposes in this first pass, what we care most about is how we get to
the next function. At the end of the function we see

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
actual virtual address at link time. But recall from last time that symbols that
store virtual addresses will need to be fixed up after the KASLR shift is
applied. When the kernel is linked the `--emit-relocs` flag is passed so that
the records of symbols that need link-time relocation are kept instead of
discarded. This is the _relocation table_ that we mentioned, and this is the
example of such a symbol that we promised in the last post.

In this instance, we define the local symbol `.Lcommon_startup_64` to hold the
virtual address of `common_startup_64` so that we can jump directly to it with
an indirect `jmp`. The reason this symbol exists is exactly so that the linker
can fill in the intended runtime virtual address of `common_startup_64`. By
jumping directly to that address, we transition the processor's `%rip` program
counter register to an address in the high kernel virtual address range, instead
of the low identity mapping range that we've been working in.

We can also mention that `startup_64` and `common_startup_64` are placed in
different sections of the kernel binary. Specifically,  `startup_64` goes in the
`.init.text` section of the binary, which is freed by `free_initmem` later in
initialization. But `secondary_startup_64` is placed in the `.text` section and
so is kept in memory. This is so it can be used by things like CPU hot plugging
or resuming from certain sleep modes.

It is worth noticing here that we switch page tables, with:

```asm
	leaq	early_top_pgt(%rip), %rcx
	addq	%rcx, %rax
	...
	/*
	 * Switch to early_top_pgt which still has the identity mappings
	 * present.
	 */
	movq	%rax, %cr3
```

The register `%rax` holds bit flags if Secure Memory Encryption (SME) is
enabled, set as the return value of `__startup_64` called just above.

The page table entries below the PGD (top-level) table at `early_top_pgt` are
statically populated with enough high-memory mappings for early initialization,
later in the same file `head_64.S`. And, they are updated earlier in
`startup_64` with the KASLR physical offset and populated with as many
identity-mappings as are needed for the transition to high memory. So this
intermediate page table structure bridges the gap between the identity mapping
and the full runtime tables pointed to by `init_top_pgt` that we'll see more of
later.

I think it's also worth taking a closer look at the instruction

```asm
jmp	*.Lcommon_startup_64(%rip)
```

It turns out there is a specific variant of the binary `jmp` instruction for
this case: We're making an indirect jump that sets `%rip` to an address that's
stored at another address, which is itself specified relative to the current
`%rip`. I think that can be slightly hard to parse from a first glance at the
assembly.

### From `common_startup_64` to the C Function `x86_64_start_kernel`

The label `common_startup_64` that we jump to is actually an inner label defined
just after the start of the assembly function `secondary_startup_64`. The names
here  makes perfect sense once you see where they come from: We are currently
running code on just one CPU core. Most systems these days have more than one
CPU core, and those have to go through a boot process too (we'll look at that
later). So the code here after `common_startup_64` is the common pathway that
all CPUs must follow during initialization.

The function `secondary_startup_64` is fairly long. As we've said we won't dig
into details here, but some of the things it does include: Setting some CPU
configuration using control registers; updating the global and interrupt
descriptor tables (GDT and IDT; more on this later); loading segment registers
related to privilege level and per-CPU variables (CS and GS: more on this
later); and switching the stack pointer to the high runtime virtual address.
Yes, that's a lot of things, and we didn't even list all of them. But we plan to
come back and look at some of these steps more closely later.

At the end of `secondary_startup_64` we see

```asm
.Ljump_to_C_code:
	xorl	%ebp, %ebp	# clear frame pointer
	ANNOTATE_RETPOLINE_SAFE
	callq	*initial_code(%rip)
	ud2
```

In this case we jump indirectly to the function address stored at the symbol
`initial_code`. Here we use an indirect jump because the point we jump to will
be different depending on whether we're in a virtualized environment or whether
we're running on the boot CPU or a secondary CPU. The `ud2` instruction triggers
an invalid opcode instruction, in case the `callq` somehow falls through.

In our case, running directly on hardware on the boot CPU, we jump to the C
function

```c
asmlinkage __visible void __init __noreturn x86_64_start_kernel(char * real_mode_data)
```

in the file

```
arch/x86/kernel/head64.c
```

The `asmlinkage` macro expands to nothing on our architecture, but it still
helps indicate to the reader that this is a function that is called from
assembly.

### From `x86_64_start_kernel` to `start_kernel`

As you can tell from the function names and filepath, we're currently in code
that is specific to the x86 architecture. However, even when we get to code
that's shared across architectures later, there will still be many
architecture-specific implementations of functions that perform various
low-level tasks. (And here low-level is a relative term.) The initialization
done by `x86_64_start_kernel` includes some further (but not at all final) setup
of the IDT, and some further work on the current early page tables and the
eventual runtime page tables. It then jumps to `x86_64_start_reservations`,
which is a separate function to allow older Xen paravirtualized platforms to
specialize earlier steps.

Then `x86_64_start_reservations` sets up some legacy device configuration and
ends by calling the common initialization function `start_kernel` in the file

```
init/main.c
```

The `start_kernel` function does _many_ fundamental set up steps, including
calling `setup_arch`, initializing the memory manager and schedule, the time-
keeping subsystem, and much more.

## Next Installment

This seems to be a reasonable amount to study in one sitting, so we'll stop here
for now. Next time we'll start on a second pass that goes into more details of
some of the many important steps we skipped over in this quick overview. We'll
also explain some of the important concepts we've seen, like CPU descriptor
tables. We could easily write a post on each of the things done in
`start_kernel`, and we will probably write a few future posts that try to look
more closely at some of them.
