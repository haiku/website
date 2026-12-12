+++
type = "blog"
title = "Haiku Activity & Contract Report, November 2026"
author = "waddlesplash"
date = "2026-12-12 18:20:00-05:00"
tags = ["contractor", "activity report"]
+++

This report covers hrev60317 through hrev60523.

There was a Haiku coding sprint in Poland the first week of November; you can read all about it in [PulkoMandy's report](https://www.haiku-os.org/blog/pulkomandy/2026-11-10-gdansk_coding_sprint_report/). Since there's no need to be redundant, this report omits most of the changes that were done at the coding sprint: you can just read the coding sprint report to learn about those.

Also worth noting is that there are now a lot of changes appearing in Haiku that are due to developers noticing problems being fixed (or "fixed", i.e. incorrectly, in many cases) in the pro-LLM forks of Haiku. While Haiku does not accept any LLM-generated code and all changes are thus hand-written, a bug is a bug no matter how it's discovered, so we consider this "fair game".

But don't take this as an invitation to post LLM-generated bug reports to the bug tracker or forums: while "LLM-generated" tests may be tolerated if they're attached to tickets (they still won't be allowed in the source tree), LLM-generated *text* (prose) is not allowed in bug reports or forum posts. If you have a problem that you are experiencing, then describe it in your own words; if you have a problem the LLM is 'reporting', but you can't describe it in your own words (and especially if you don't have anything showing it's actually a practical problem), then please don't file a ticket about it.

With all that being said, on to the report!

<!--more-->

### Applications

AutumnMeowMeow continued work on Terminal, updating and improving support for mouse events, fixing "bright" colors (the ones from the color scheme weren't actually used), adjusting how bold text is handled, and more.

apl cleaned up the HaikuDepot protocol schema generation rules, paving the way for some upcoming schema changes and implementing more validations. He also fixed a problem with its "system clock out of sync" message.

waddlesplash fixed some problems with folder background images in Tracker, where they wouldn't get loaded, drawn, or unloaded properly in many circumstances. He also fixed a potential use-after-free in the thumbnail generation code.

nipos added support for setting the Deskbar to "mini mode" via its preflet (previously it was only possible to do this by dragging the Deskbar around.)

jscipione implemented support for registering disk images by asking to open them with DriveSetup. (PulkoMandy came by later and fixed a logic error in the new code.)

korli fixed the NTP implementation in Time's accounting for network delay, and made it set the system time with microsecond accuracy.

phoudoin fixed a number of crashes and other problems in TextSearch.

### Command line tools

sleipbyte fixed `listattr`'s error messages when it can't read all of an attribute's data (and also added an implementation of `listattr` for the `fs_shell` used in the build system and for testing.)

korli added support for dumping `msghdr` contents to `strace`.

### Kits

looncraz fixed a use-after-free leading to a crash in `BMenuField`.

jackburton79 fixed a number of problems in the FFmpeg media add-on, including memory leaks, potential crashes, incorrect timestamps, and more.

waddlesplash fixed some problems with handling of nested `BPicture`s that were leading to crashes.

waddlesplash completed and merged a change that had been started by X512 and jscipione to support multibyte (Unicode) shortcuts in menu items. This finally makes it possible for standard menus to have non-ASCII keyboard shortcut characters.

waddlesplash introduced a new variant of `BMessage::Unflatten` that takes a size parameter. Previously, there were only two versions of this API: one that took a raw buffer (`void*`), and one that took a `BDataIO`, going all the way back to BeOS. The `BDataIO` version did bounds checking, as if there wasn't enough message data in the `BDataIO`, it would error out; but if the raw buffer had less data than the message header claimed to have, we would overrun the buffer and crash (or cause other problems.) After introducing the new API call, he updated most places across the source tree that used the raw-buffer version to use the new one, and then marked the old one deprecated, so that compiler warnings (or errors) will be generated if it's attempted to be used. He also made a number of other cleanups and error handling fixes to the BMessage implementation, as well as some fixes to `BDataIO`'s convenience routines.

nipos, following the `Unflatten` changes, came by and adjusted a lot of code to use `BStackOrHeapArray` instead of the stack or heap directly, improving efficiency and error handling or making code much simpler in many cases.

waddlesplash fixed some signal handling problems in the Network Kit, fixing some long-standing issues with `pkgman`'s download operations.

axeld fixed a buffer sizing problem in the "driver settings" format parser.

waddlesplash made some changes towards support for live font changes.

phoudoin reworked the Print Preview window to use layouts and a toolbar.

phoudoin fixed a keymap-handling regression that was breaking window management shortcuts.

### Servers

phoudoin changed the "Line Printer" print add-on to use the Layout Kit for its setup window.

jscipione made `Shift+Opt+Tab` go backwards through a set of stacked windows.

X512 fixed some drawing artifacts in `app_server`'s drawing engine.

waddlesplash fixed some flag mixups that were causing bitmap tiling to behave incorrectly in `app_server`.

waddlesplash reworked how the `block_thread` syscall (which is used to implement userland `rwlock`s) operates, fixing a number of error conditions and other problems.

waddlesplash dropped the MD5 implementation that was specific to the POP3 and SMTP implementations, and used a generic shared one instead. This seems to have fixed a number of problems, as the mail MD5 implementation was old and used incorrect types for 64-bit machines. He also fixed some problems with error handling in the SMTP implementation.

waddlesplash added an internal API to fetch boolean safe-mode options, and refactored most things that were fetching them manually to use the new simple API. He then changed app_server to use the API to detect when safe-mode is enabled, and not load decorator add-ons in that case.

kallisti5 adjusted the icons of some more servers, including the Bluetooth and Keystore servers, to look more like that of the other servers.

k32n13 fixed subpixel ordering in some blending routines in app_server, fixing some rendering problems visible in various applications.

phoudoin fixed some problems, some with SysEx buffers, in the MIDI server, and also added `device:product` to MIDI endpoint properties when available.

korli fixed some problems with environment management in launch_daemon.

nathan242 fixed cursors jumping after a 2-finger touchpad scroll.

### File systems

sleipbyte fixed reading attributes on XFS, added support for the kernel's "entry cache" (to speed up file lookups), implemented support for "large extents", and fixed some memory leaks.

Jim906 fixed the handling of non-ASCII filename and label characters on FAT. mattlacey came by later and fixed a buffer management problem.

waddlesplash fixed the handling of the root node's reference count in RAMFS, fixing unmount.

Some more of the old changes from axeld made while working towards resize support for BFS were merged.

korli fixed a problem in the EXT2/3/4 driver related to allocating space in a corner case.

waddlesplash fixed a number of problems with handling incorrectly sized keys (e.g. `B_INT32_TYPE` that's not 4 bytes) in the generic query code and also BFS's index management, fixing a number of potential (or actual) problems that could result in index corruption or mishandled queries. In the process, he discovered and fixed a missing reset in a "revert changes on failure" codepath that could've caused disk corruption in some rare circumstances.

### Drivers

waddlesplash fixed some logic errors or race conditions in the HDA, PS/2 drivers, USB & PC serial, and other drivers (and the kernel itself, too).

waddlesplash, following a problem reported by X512 from the RISC-V port, refactored how PCI configuration is accessed during bus initialization, fixing problems on non-x86 systems. He also fixed a problem where it wrote to status bits that were read-only, which some PCI implementations appear to have rejected as invalid, leading to apparent boot failures.

waddlesplash synchronized NVMM with upstream, bringing in some fixes and reducing the number of `#ifdef __HAIKU__` blocks, as upstream has made adjustments to be more OS-agnostic in response to Haiku's needs. He also fixed a race condition that was leading to KDLs especially on Intel systems.

korli fixed some problems in the UNIX domain sockets implementation, bringing it more in line with the POSIX specification and also behaviors from other OSes. He also implemented support for `MSG_CTRUNC`.

korli fixed an incorrect handling of ancillary data in the UDP module.

korli implemented support for ICMPv6 error replies, based on the ICMP implementation. He fixed some other issues in the ICMPv6 module, too.

waddlesplash fixed some memory leaks in the FreeBSD compatibility layer's buffer management.

jackburton79 fixed "scan done" notifications not being sent from OpenBSD WiFi drivers. They now are, fixing auto-join on that hardware. waddlesplash adjusted the scan logic to avoid unnecessary scans in many cases, improving performance.

X512 fixed a NULL dereference when trying to read data from a SCSI device with no media present.

jackburton79 fixed some problems with brightness control in the `intel_extreme` driver. korli also applied some fixes to it.

waddlesplash made a number of fixes to the ACPI bus manager and drivers, including to ignore devices that don't have a "Functioning" status.

phoudoin fixed a missing bounds check in the XHCI driver.

phoudoin fixed a memory leak in an error case in the ARP module. waddlesplash fixed some buffer management issues, and also fixed updating ARP cache entries if we get newer information.

waddlesplash improved UDP performance by avoiding buffer copies in most cases.

### libroot & kernel

waddlesplash made a variety of fixes to `O_CLOEXEC` handling in the kernel and some userspace applications, fixing various race conditions.

waddlesplash added some more debug assertions in a variety of different parts of the kernel, to catch potential bugs (or which would have caught potential bugs that were fixed recently.)

waddlesplash fixed the device manager re-initating device probes before its initialization was complete, fixing boot failures on some devices. phoudoin fixed some problems with how the device manager was iterating over child nodes. korli fixed a problem with device removal.

waddlesplash implemented calibration for the TSC (the main system monotonic clock on x86) via the HPET (another x86 timing facility, one that comes with its calibration pre-defined.) This means that on most systems, the legacy "PIT" timer won't ever be used for calibration now, potentially improving behavior on more recent x86 systems where such legacy functions seem to be being phased out.

waddlesplash fixed some page state management issues in `VMCache`, fixing some KDLs. He also fixed some problems with cache management in `set_memory_protection` and `madvise`.

waddlesplash applied some fixes to signal handling, including FPU state handling on x86_64; however, after discovering that the kernel did not properly validate signal frames modifed by userspace code, he instead refactored the kernel portion of the signal handler to do most of its work in userspace instead. This means that instead of invalid signal frames crashing the kernel or causing process termination immediately, now they'll trigger `SIGSEGV`, potentially allowing the application to recover. This matches the behavior seen on Linux and elsewhere, and besides being much safer, it's also more performant than doing signal restoration in the kernel, where more data has to be copied back from userland in order to do it. For the moment, this refactor was only done on x86_64, but there's an open ticket about doing it on other architectures (including 32-bit x86.)

korli continued work on implementing support for binaries with GNU hash and without SysV hash tables, adding support to various runtime_loader functions for this case.

waddlesplash fixed a "bootloader hangs until a key is pressed" regression seen on some x86 BIOS hardware, by porting over some code from the EFI loader.

korli fixed pipe (FIFO) creation hanging when the file descriptors table was full, instead of erroring out.

waddlesplash added some size overflow detection to the guarded (debug) heap.

waddlesplash refactored the `CPUSet` class into a generic `FixedSizeBitmap<>`, which korli then used to implement support for more than 64 I/O APIC entries on x86.

waddlesplash fixed some race conditions in locale initialization in libroot.

axeld adjusted the file data writing system to not delay writing data forever, even if there's only a small amount of it to be written.

waddlesplash added or improved a variety of permissions, validity, and access checks to the kernel and various drivers, and also fixed a number of bugs some of these uncovered (or would've uncovered, if they'd been implemented before now.)

waddlesplash fixed a bug in the `poll` implementation that allowed it to return flags the client application hadn't set, triggering problems in `libevent`.

waddlesplash implemented alignment for thread-local-storage blocks in the runtime_loader.

waddlesplash made `malloc` usable after `vfork` (which on Haiku isn't a real `vfork`, but just a reduced `fork`), as `exec` needs it at present. He also fixed some other logic errors and locking order problems in `malloc`, and also in runtime_loader.

waddlesplash fixed some inconsistencies and cleaned up some code with enabling some CPU features on x86 during the boot process.

waddlesplash fixed a variety of problems with thread affinity and CPU enabling/disabling in the thread scheduler. This makes both of these operations much more reliable; however, it appears there's still more to be done here.

waddlesplash fixed a vnode mixup when deleting files that was leading to worse performance.

waddlesplash made the kernel ELF loader for userspace programs use less areas, fixing some problems in corner cases.

korli made the `posix_spawn` implementation handle `EINTR` better. He also adjusted `sigaction`'s behavior to be more in line with what other OSes do, improving the behavior of `POSIX_SPAWN_SETSIGDEF`.

waddlesplash added some checks that significantly improve `memcpy` performance on AMD CPUs in some non-optimal cases (while unfortunately reducing it a bit on some Intel CPUs; in the future, we will likely want to provide CPU-specific memcpy implementations.) He also adjusted the generic (architecture-independent) `memcpy` and `memset` routines to be better optimizable by GCC, and made the ARM port use them (as it doesn't have anything better right now.)

waddlesplash fixed a KDL or hang that could occur on low-memory conditions when trying to reserve memory.

waddlesplash fixed some incorrect handling of `vsnprintf`'s return values in libroot, which return the number of bytes it would've written at most, which could be larger than the buffer size if the buffer was too small.

### Build system

waddlesplash fixed some error handling problems in the `libroot_build` compatibility library, fixing some spurious build failures.

KapiX continued work on modernizing the test suite, refactoring the tests for BApplication, BClipboard, BCursor, BLooper, BHandler, BMessage, and BRoster. He also fixed a number of bugs in the testsuite uncovered while experimenting with it.

Various developers, including waddlesplash, X512, and others, made fixes to improve GCC 15 compatibility and fix warnings and errors.

waddlesplash fixed some definition flags not being properly set on some kernel headers.

waddlesplash implemented proper bounce buffering in the EFI loader's I/O operations, fixing stack overflows on some RISC-V devices.

rogan297 (a new contributor!) fixed an incorrect error check in the `fs_shell` leading to spurious errors creating files.

### Documentation

phoudoin removed some redundant information and made some updates to the MIDI Kit documentation.

### ARM, RISC-V, SPARC

DigitalBox98 fixed some problems with ARM64 on the Raspberry Pi 4, getting us into the kernel (and with SMP support, too), but we can't currently mount a boot device, though they also did some work to improve SDHCI support.

### Whew, that was a lot!

Yes, and December's shaping up to be even bigger! At time of writing, I'm at 300 commits exactly over the past 30 days (371 total for all of November and December so far), mostly due to the sheer number of bugs that are being discovered by LLMs. (This might be some kind of personal record, but I haven't checked.)

At the beginning, we were mostly keeping up with the stream of LLM-discovered bugs, but at this point we're falling behind somewhat. I suppose that was to be expected, seeing as there's a lot of people generating changes with LLMs on the various forks now, and while a lot of the bugs are small and can be knocked out quickly, some are larger and require careful analysis, testing, and more significant changes.

On the whole, I don't think we should be too worried about all this. There can only be a finite amount of bugs in any given line of code, and while we're seeing a steady stream of them now, eventually it'll calm down, I expect; and if you came to Haiku to try and escape the "grind" of such things, then feel free to ignore all of that; after all, since I'm paid to work on Haiku, doing the "boring stuff" is somewhat part of my 'job description', so that everyone else can spend more time doing the "fun stuff". :)

I also don't think we should worry too much about being "left behind" or becoming "irrelevant" (was Haiku ever "relevant" in the first place?). Haiku is an operating system targeted at "personal computing", as our mission statement on our homepage says; and ceding development to machines, even for minor patches and bugfixes, sounds rather "impersonal" to me (besides all the other concerns, of course.) Code can be a form of human art, too, not just a sort of "magic incantation" used to "get things done". I think as long as there are people who think that way, or who want an operating system created by humans and for humans, to do the sorts of things humans have been using computers for since the beginning, then there'll be a place for Haiku.

Thanks to all who contribute to Haiku, and especially those donors who make my contract possible!
