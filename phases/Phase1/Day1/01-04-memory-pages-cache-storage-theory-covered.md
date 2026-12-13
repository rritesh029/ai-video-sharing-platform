# Memory, pages, cache and storage

**Status:** Theory covered; initial resource output verified; page size and container limits pending.

RAM running programs ki temporary working memory hai. Observed total 7.8 GiB, used 1.9 GiB, free 426 MiB, buff/cache 5.8 GiB, available 5.8 GiB. Linux reclaimable cache release kar sakta hai; available memory application capacity ka better estimate hai. Categories rounded hain aur overlap kar sakti hain. Swap zero reported hai; excessive memory pressure process termination ka risk badhata hai.

Virtual memory har process ko separate address space deti hai. Pages fixed-size blocks hain. Page tables virtual pages ko physical memory frames se map karti hain; CPU memory management hardware translation karta hai. Physical frames continuous hona zaruri nahi. Typical base page size 4 KiB hai, actual verification pending.

```mermaid
flowchart LR
 A[Virtual address] --> B[Page table mapping] --> C[Physical RAM frame]
```

CPU cache frequently needed instructions/data processor ke paas rakhti hai. Reported L1: 32 KiB data + 32 KiB instructions; L2: 512 KiB; L3: 32 MiB. Cache generally faster aur smaller hoti hai. Redis/CDN mein similar broad caching principle use hoga, implementation different hai.

| Mount | Total | Available |
|---|---|---|
| / | 32G | 19G |
| /workspaces | 32G | 19G |
| /vscode | 29G | 14G |
| /tmp | 44G | 38G |

Mount sizes add nahi karne: underlying storage share ho sakti hai. Project files workspace mein, temporary experiments /tmp mein. AI models aur video processing ke liye RAM/storage constraints important hain.


[Day 01 index](README.md)
