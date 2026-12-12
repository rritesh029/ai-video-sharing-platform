# Infrastructure

Baseline v0.2 — proposed; no implementation or tests executed.

AWS screenshot: Free Plan, $165.54 remaining, 78 days at capture, expires 26 Feb 2027; current month $3.89, forecast $12.19. Region shown us-east-1. Existing EC2/VPC costs; inspect before provisioning. No account identifiers retained. Current balance not verified.

Proposed credit caps: compute $50; storage/delivery $25; distributed experiments $20; existing/other $15; reserve $55.54. Not price estimates or hard billing caps. GitHub Codespaces cloud coding, AWS cloud execution; verify quotas, service eligibility and actual cost before use. No paid upgrade. Use private DB ports, restricted SSH, IAM roles, encrypted EBS/S3, resource tags, budget alerts and teardown of temporary resources. Alerts do not stop spending. No local infrastructure. Free hostname and TLS approach pending. Backup to independent cloud before expiry; restore test required. Permanent zero-cost public hosting after expiry not verified. No provisioning performed.

## AI resource controls
CPU-first private Python worker; run heavyweight models sequentially with explicit memory and time caps. Store models and artifacts in S3; reuse approved model versions. Benchmark real EC2 CPU/RAM and credit consumption before choosing instance types. No GPU or paid API assumed. Existing $165.54 is historical, expires 26 Feb 2027 per screenshot; current balance, Free Plan eligibility and post-expiry hosting unverified. Original credit allocation is superseded as a proposal requiring re-estimation for AI; no new spending authorization.
