# First HTTP server practical

**Status:** Commands provided; execution/browser output not received. This is the current stopping point.

In Codespaces terminal:

```bash
mkdir -p /tmp/server-demo
cd /tmp/server-demo
echo "AI Video Platform - Server is running" > index.html
python3 -m http.server 8080 --bind 0.0.0.0
```

mkdir creates folder; cd changes directory; echo writes text to index.html (overwrites if present); python3 starts built-in HTTP server. Port 8080 is logical network endpoint; binding 0.0.0.0 listens on all IPv4 interfaces in that environment.

Open Ports tab, find 8080, choose Open in Browser. Keep visibility private. Expected text: `AI Video Platform - Server is running`.

```mermaid
flowchart LR
 A[Browser client] --> B[Codespaces forwarded port 8080]
 B --> C[Python HTTP server]
 C --> D[index.html]
 D --> C --> B --> A
```

Stop with Ctrl+C. Return to repository using `cd /workspaces/ai-video-sharing-platform`.

This temporary server is a learning experiment, not the production Java backend. No actual response has been verified yet.


[Day 01 index](README.md)
