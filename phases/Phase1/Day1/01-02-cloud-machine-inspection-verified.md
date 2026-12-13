# Cloud machine inspection

**Status:** Commands executed; output received.

```bash
whoami
hostname
pwd
cat /etc/os-release
uname -a
nproc
lscpu
free -h
df -h
```

| Command | Purpose | Observed result |
|---|---|---|
| whoami | Linux user | codespace |
| hostname | Environment name | codespaces-e21b76 |
| pwd | Current directory | /workspaces/ai-video-sharing-platform |
| cat /etc/os-release | Distribution | Ubuntu 24.04.5 LTS |
| uname -a | Kernel and architecture | 6.8.0-1070-azure, x86_64 |
| nproc | Available logical CPUs | 2 |
| lscpu | CPU details | AMD EPYC 7763, Microsoft hypervisor |
| free -h | Memory | 7.8 GiB total, 5.8 GiB available, no swap |
| df -h | Filesystem space | workspace 32G, 19G available |

Physical server actual hardware hai. Virtual machine (VM) software-based computer hai jise hardware resources allocate kiye jaate hain. Hypervisor VMs aur hardware resources manage karta hai. Container isolated application environment hai jo host kernel share karta hai.

```mermaid
flowchart TD
 A[Physical server] --> B[Hypervisor]
 B --> C[Virtual machine]
 C --> D[Linux kernel]
 D --> E[Development container]
 E --> F[Code and tools]
```

Reported resources dedicated physical hardware ki guarantee nahi hain. Container limits separately verify karni hain.


[Day 01 index](README.md)
