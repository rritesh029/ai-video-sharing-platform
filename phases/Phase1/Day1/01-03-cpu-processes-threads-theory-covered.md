# CPU, processes and threads

**Status:** Theory covered; follow-up practical output pending.

CPU instructions execute karta hai. Core processing unit hai. Hardware thread logical execution unit hai; software thread program ke andar execution ka flow hai. Hamare output mein 2 logical CPUs, 1 reported core aur 2 threads per core hain. AMD EPYC model 64-core hai, lekin humein 64 cores allocate nahi hue.

Program saved code hai; process uska running instance hai. Process ke threads memory aur resources share kar sakte hain. OS scheduler runnable threads ko CPU time deta hai. Hundreds of Java threads ka matlab hundreds of CPUs nahi hai.

```mermaid
flowchart TD
 A[Java program] --> B[Running process]
 B --> C[Software threads]
 C --> D[OS scheduler]
 D --> E[Logical CPU 0]
 D --> F[Logical CPU 1]
```

Project use: login, search, upload aur AI analysis concurrent tasks honge. CPU limited hone par tasks compete karenge. Java backend, database aur AI services separate processes ho sakte hain.


[Day 01 index](README.md)
