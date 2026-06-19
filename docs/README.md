# Architecture Glossary

## Host Process

The host process is the main entrypoint of the emulator. This runs on the host side and manages files, graphics, sound, input, networking, etc. The host process also shares FCRAM and VRAM with the guest processes.

## Guest Environment

The guest environment is where the Nintendo 3DS processes and threads run natively. The environment is separate namespace to protect the host environment from tampering. The host filesystem and networking is inaccessible, and the process namespace is separate. There are no libraries (e.g. libc) or executables (e.g. bash, busybox) available.

## Resident Kernel

The emulated Nintendo 3DS kernel is present in all guest processes at `0x4000_0000`. Each guess process has a process private `.data` section and private heap, though the heap is rarely used.

The guest processes share FCRAM and VRAM. An emulated physical memory region exists at offset `0x6000_0000`. Emulated FCRAM is therefore mapped at `0x8000_0000`.

The kernel intercepts all syscalls in guest code (below the kernel base address) using `seccomp` and `SIGSYS` signals.

The kernel allocates all memory in FCRAM (similar to the official Nintendo 3DS kernel), so all kernel state and objects are directly visible from all guest processes. Therefore it works within the constraints of the actual 3DS' FCRAM. The hardware being emulated is the New Nintendo 3DS (with 256mb of FCRAM). There are no plans to support the original Nintendo 3DS' FCRAM size since the New Nintendo 3DS is backwards compatible with it.

The host process does not interface directly with the emulated kernel through FCRAM, as this would complicate the host to guest interface and the kernel code itself.

### `#![no_std]`

The emulated Nintendo 3DS kernel cannot depend on system libraries like `libc` as they are not typically available for 32-bit ARM on ARM64 devices. Additionally it avoids headaches with unavailable system call wrappers in certain `libc` implementations and versions.

### Synchronization Objects

Kernel synchronization objects, like `KMutex` and `KEvent`, are implemented on top of a wait queue + per-thread futex. This avoids most Linux syscall overhead, and unlike eventfd or unix domain sockets it does not require passing file descriptors between guest processes.

### Zygote Process

The kernel implements `svcCreateProcess` by placing newly created `KProcess` references into a queue. The zygote process, which is a blank slate from the guest standpoint, reads from this queue and forks itself. The forked zygote process then "becomes" the newly created guest process by mapping in the initial memory regions, then jumps to guest code.

### Per-Process Management Thread

The Nintendo 3DS kernel has the ability to map memory from one process to another via IPC or various syscalls. And when `KThread`s are disposed of they kill the thread.

We cannot directly support this when running under the Linux kernel, so each process has a dedicated thread that synchronizes the memory map or kills threads on request.

## Fake Modules and Host I/O

On the Nintendo 3DS there are several services (`gsp`, `pxi`, `mic`, ...) that access I/O registers directly. Emulating MMIO in Linux userspace is quite slow, and so Citrux reimplements these services. These fake modules communicate with the host process, which then emulates said hardware.

To support this, a new handle type `KHostIO` has been added to the resident kernel, along with new system calls `svcHostSend`, `svcHostRecv`, and `svcHostOpen`. `KHostIO` is internally a process-local Unix Domain Socket.

These syscalls exchange physical FCRAM addresses, rather than writing bytes into the Unix Domain Socket. The guest side allocates contiguous buffers in FCRAM using `svcControlMemory`, and the host acquires ownership of sent buffers. `svcHostRecv` has extra parameters to receive addresses and sizes of released buffers from the host.

Since kernel objects cannot be accessed by the host process, `KHostIO` is not a traditional synchronization object like `KMutex`, `KServerSession`, etc. `svcHostSend` usually should not block, but `svcHostRecv` blocks. Therefore fake modules must spawn a separate thread to receive messages from the host process.

## `citrux_ctr`

`citrux_ctr` is a helper library used by the kernel and fake modules (in guest mode) to share data structures, constants, and bit flags. In fake modules and unit tests (generally _any_ guest code) the library also exposes Nintendo 3DS kernel syscall wrappers, handle wrappers, and an extensive IPC wrapper.

---

# Logging

There are plans to add an extensive logging and introspection framework. This will include structured IPC interception.

---

# Security

Security is not a priority within the guest environment.

The guest, of course, should not be able to escape its environment. However there are no protections from emulated kernel memory tampering from malicious guest code. Malicious guest code can, with some work, execute Linux syscalls. Therefore Linux kernel vulnerabilities could be accessible from malicious guest code. There isn't much that can be done about this. Linux syscalls could be allowlisted in the `seccomp` BPF code, but this would not protect against vulnerabilities in allowed syscalls.

For better sandboxing, consider keeping your kernel up to date, or use a different emulator.
