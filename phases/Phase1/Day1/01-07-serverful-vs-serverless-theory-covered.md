# Serverful vs serverless architecture

**Status:** Theory covered; architecture proposal, not finalized.

Client request bhejta hai; server request process karke response deta hai. Example: browser Java tutorial search karta hai, backend database se matching videos retrieve karta hai aur response return karta hai.

Serverful: EC2 jaisi virtual machine par backend continuously chal sakta hai. OS configuration, updates, deployment, security aur scaling ham manage karte hain. Idle running compute bhi charge ho sakta hai.

Serverless: Lambda jaisi service mein underlying servers provider manage karta hai. Request/event par execution environment prepare ya reuse hota hai, function execute hota hai aur result return hota hai. Cold start naya environment initialize hone ka extra delay hai; warm execution existing environment reuse karti hai. Billing generally requests, duration aur allocated resources par depend karti hai.

| Aspect | Serverful | Serverless (Lambda example) |
|---|---|---|
| Control | More infrastructure control | Provider-managed infrastructure |
| Execution | Long-running process possible | Event-driven, execution limits |
| Scaling | Configure ourselves | Provider manages within limits |
| Cost | Running resources | Mainly requests and execution |

```mermaid
flowchart TD
 A[Video platform] --> B[EC2: Java, AI, FFmpeg, DB, queues]
 A -. Proposed .-> C[Lambda: lightweight events and cleanup]
```

Hybrid design proposed: long-running Java/AI/video workers serverful; lightweight upload events, cleanup, notification triggers and reports may use Lambda if cost and necessity verified. No AWS resource created in this exercise.


[Day 01 index](README.md)
