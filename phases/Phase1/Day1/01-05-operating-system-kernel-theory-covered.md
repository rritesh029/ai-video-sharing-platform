# Operating system and kernel

**Status:** Theory covered; Ubuntu and kernel versions observed.

Ubuntu Linux distribution hai. Kernel OS ka central component hai jo CPU scheduling, memory, files aur networking manage karta hai. Application kernel se service maangne ke liye system calls use karti hai. Example: Java file read request mein kernel permissions aur filesystem access manage karta hai.

```mermaid
flowchart TD
 A[Java / Python / Database] <--> B[System calls]
 B <--> C[Linux kernel]
 C <--> D[CPU / RAM / Storage / Network]
```

Observed Ubuntu 24.04.5 LTS and Linux 6.8.0-1070-azure. Container ka distribution aur shared kernel alag layers hain.


[Day 01 index](README.md)
