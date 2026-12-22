+++
date = '2026-12-22T08:29:53-05:00'
draft = false
title = 'Linux x86 Boot Part 1: A Quick Tour from UEFI to start_kernel'
+++

I've always been most interested in the parts of software that directly interface
with the hardware. I believe you can learn a lot about things by looking at
how they behave at their boundaries, and system boot is exactly this kind of boundary.
(Possibly unrelated, but my favorite pastime is reading mystery novels.)
Once the system is up and running in its state of normal operation, you have a set of abstractions
that you can rely on to smooth over and hide many of the details of how the machine runs the code.
But at boot time none of these abstraction layers have been established yet, and the system has
to build them beneath itself as it's running. That's a great place to tease apart how those
layers really work.

I plan for this to be the first part of a series that looks at the Linux kernel boot process
on modern x86 systems that boot from UEFI firmware. AI has been very helpful in locating
information on various topics as I've been learning this. But when I started I relied
mostly on the excellent [Linux Insides](https://0xax.gitbook.io/linux-insides) and
[Linux Kernel Internals](https://kernel-internals.org/) websites along with the kernel documentation
and Intel developer manuals. And of course my primary source has been the code itself.

__Editorial warning:__

I have to warn the reader that I'm a compulsive editor and polisher. So there's a pretty good
chance that if you read this and then come back a week later the text and content might be slightly
different. I will try to not remove anything useful in that process, so hopefully later versions
will only be more readable and have more complete information.

## Cloning and building the kernel for study

I use my current system as a jumping off point when studying the kernel. So when I
want to look into a subystem or driver that can be configured in different ways, I'll look
at how that is configured on my system, and then use that to narrow down the pathways I study
in when looking at the code. The kernel can be configured in so many different ways that it's
useful to be able to single out some "normal" pathway as a starting point.

My primary system is a moderately high-performance Intel x86-64 laptop that is a couple of years
old. The operating system I'm using is Linux Mint 22.3, which is based on Ubuntu 24.04. That
probably makes it representative of what many desktop Linux users are running.

To get started we can clone the source:

```shell
git clone --depth=1 https://kernel.org
cd linux
```

We'll use the current system's kernel config as a starting point:

```shell
cp /boot/config-$(uname -r) .config
```

We'll disable signing certificates that are configured by Ubuntu, but which we don't have:

```shell
scripts/config --disable SYSTEM_TRUSTED_KEYS
scripts/config --disable SYSTEM_REVOCATION_KEYS
```

We'll update the config with defaults for any new variables added after our distro's kernel
version, and then build:

```shell
make olddefconfig
make -j$(nproc)
```

Note that unlike some complex C++ projects, the kernel build process doesn't use a lot of memory,
so it's safe to build on all cores.

Finally we'll generate a `compile_commands.json` file so we can use Clangd to help us navigate
the codebase:

```shell
make compile_commands.json
```

If you're exploring the kernel source you've already settled on a favorite text editor and toolset,
but I find VS Code with the Clangd extension to be both powerful and user-friendly.

## Brief background on UEFI boot

I won't go into details here, but the kernel build system produces a file `bzImage` that packages
the compiled kernel binary in a stripped and compressed form into a single file along with several
other pieces that aid in the boot process. These pieces include among other things standalone code
to decompress the binary, an EFI stub program that is the initial program UEFI runs before decompression,
and a PE/COFF boot header that points to the location of the EFI stub entrypoint.

There is much more that could be said about each of these things, but we won't get bogged down here
at this point. I plan to write more later that fills in various details. But we can mention that UEFI
is a system firmware that is stored in a non-volatile memory on the motherboard and that runs on the
processor when it is first powered up. It replaces the earlier BIOS firmware, and is responsible for
detecting and initially configuring the hardware in ways that are dependent on specific details of the
motherboard, processor, and peripherals. Microsoft played an active role in the early development of the
UEFI firmware standard, and it's probably not surprising that UEFI looks for an executable in the Microsoft
PE/COFF format when it starts an operating system binary.

UEFI does important things like handing the operating system a map of the physical memory addresses and
initializing the PCIe root complex. The specific details are mostly a black box, as they run as
implementations of UEFI services provided by vendors as compiled binaries. Of course, binaries can be
reverse-engineered, say by security researchers, but we won't do that here. One great benefit of UEFI
is that it takes the processor from 16-bit real mode to 64-bit long mode for you, ending with a set of
identity-mapped page tables in place (for which virtual and physical addresses are the same). Earlier
BIOS boot flows had to do all of this work manually, and _Linux Insides_ walks through the interesting
details, if you want to see them.

## The UEFI entry point

TODO.