# The Minimal Observability Infrastructure

Finch is a self-hosted observability stack you can deploy to any Linux server with a single
command. No Kubernetes, no cloud vendor, no expertise required.

It ships a secure, production-ready stack - logs, metrics, and profiling - and a lightweight
CLI to manage it all.

## What's inside

| | |
|---|---|
| **[Stack](stack/index.md)** | What services run and how they fit together |
| **[Deployment](deployment/workflow.md)** | How `finchctl service deploy` works step by step |
| **[Finch Service](finch/agent-management.md)** | Agent management, authentication, dashboard |
| **[Agent](agent/options.md)** | Enroll agents, configure log, metric, and profiling sources |
| **[Security](security.md)** | mTLS, JWT, token lifecycle, and rotation |
| **[CLI Reference](reference/cli.md)** | Every command, every flag |
| **[Tutorials](tutorials/index.md)** | Step-by-step guides for common operations |
| **[Gloassary](glossary.md)** | Key terms and concepts |

## Quick links

- [Deploy the stack](deployment/workflow.md)
- [Enroll an agent](agent/options.md)
- [Recover a compromised agent token](tutorials/recover-agent-breach.md)
- [Rotate mTLS certificates](tutorials/rotate-certificates.md)
