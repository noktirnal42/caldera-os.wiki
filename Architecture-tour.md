# Architecture tour
- **Boot:** a UEFI loader reads the kernel from the EFI volume, exits boot services and jumps to a freestanding AArch64 kernel (`bootloader/`, `kernel/arch/aarch64/`).
- **Memory:** bitmap page allocator, page tables with W^X and guard pages, a boundary-tag heap; each process has a private page-table tree.
- **Scheduling:** preemptive round-robin from a timer interrupt (GICv2), IRQ-masking locks, 12 tasks.
- **Processes:** EL0 programs loaded from the FAT disk as static ELF files; `spawn`/`wait`/`kill`; capabilities (`DEBUG`, `SPAWN`, `NET`) that can only be narrowed when passed down.
- **Files:** GPT + FAT32, a VFS with per-process descriptors, pipes and the console.
- **Network:** virtio-net, an IPv4 stack (ARP, ICMP, UDP, DHCP, DNS, TCP) behind a socket API (`socket`, `connect`, `listen`, `accept`, `sendto`, `recvfrom`).
- **Userland:** a small libc, a shell with pipes, redirection, `if`/`while`/`for`, `$(...)` and globbing, about 30 tools, an HTTP client (`fetch`), web server (`httpd`) and updater (`update`).
- **Graphics:** a clipped 2D library and a static desktop preview drawn on the firmware framebuffer.
Details: `docs/ARM64_BOOT.md` and `docs/ROADMAP.md` in the repository.
