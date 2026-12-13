# Follow-up practical: processes and memory

**Status:** Commands provided; execution output not received. Do not mark verified.

```bash
getconf PAGESIZE
ps -eo pid,ppid,nlwp,comm,%cpu,%mem --sort=-%mem | head -15
cat /sys/fs/cgroup/cpu.max
cat /sys/fs/cgroup/memory.max
uptime
```

- getconf: actual base page size in bytes.
- ps: process ID (PID), parent ID (PPID), thread count (NLWP), command name, CPU and memory usage. head limits output.
- cpu.max: cgroup CPU quota and period; max means no limit at that level.
- memory.max: cgroup memory limit in bytes or max. Parent limits may still apply.
- uptime: running duration and load averages.

These are read-only commands. Actual results pending; no fabricated output.


[Day 01 index](README.md)
