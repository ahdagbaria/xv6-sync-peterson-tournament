# xv6 OS — Synchronization & Tournament Tree

Implementation of **Peterson locks** and a **tournament tree** synchronization mechanism in the xv6 teaching operating system (RISC-V). Built as a partner project for the *Operating Systems* course at Ben-Gurion University.

**Authors:** Ahd Agbaria & Hadeel Ganem

---
## ✨ Features
- **Peterson Lock (Kernel)**
  - `peterson_create`, `acquire`, `release`, `destroy`
  - CPU-friendly (uses `yield` instead of busy waiting)
  - Ensures atomicity with memory barriers

- **Tournament Tree (Userspace)**
  - Built on Peterson locks
  - Supports up to 16 processes
  - Guarantees mutual exclusion at scale

---

## How to run it

xv6 runs in QEMU:

```bash
make qemu
```

Then in the xv6 shell:

​```bash
$ petersontest      # two-process Peterson lock test
$ tournament 16     # tournament tree with 16 processes
​```
---
