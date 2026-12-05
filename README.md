# Mike Olivares

**Manufacturing IT infrastructure and AI reliability engineering**

I support the networks and Windows systems people depend on to keep a factory running. I built patching tools, documented recurring fixes, and mentored technicians as our team brought its ticket backlog from more than 170 to fewer than 20. [Production systems case study](https://ninja-ops-guy.github.io/theemrld-portfolio/#/case-study/production-systems)

I also created and maintain **RESIDUAL**. It grew out of a question I recognize from site operations. When a worker says a job is done, what can the next person check? In RESIDUAL, an AI worker proposes a change, a verifier checks it, and the system records the decision. I use AI tools in development and own the design decisions and maintainer review. [RESIDUAL](https://github.com/ninja-ops-guy/residual-agent-harness) · [Project origin](https://github.com/ninja-ops-guy/residual-agent-harness/blob/main/docs/open-source/PROJECT_ORIGIN.md)

## Two examples from the engineering record

- **Safer installation, merged.** I changed the native setup so the service starts on a loopback address by default, keeps its state between sessions, and asks before adding a shell shortcut. The pull request shows the implementation and the regression checks. [Read the change](https://github.com/ninja-ops-guy/residual-agent-harness/pull/200)
- **Worker recovery, research prototype.** In a scripted offline trial, the first worker returned “ready” for every input. A replacement recovered the failed check after a process restart. The run retained both the original failure and the corrected result. [Inspect the recorded run](https://github.com/ninja-ops-guy/residual-agent-harness/blob/8d94b39ddd27b38672ac2e0aa42f847999eb899e/evidence/shared-memory/recovery-demo.json) · [Review the prototype](https://github.com/ninja-ops-guy/residual-agent-harness/pull/573)

## Other work

- **Anki Vector.** I connected a voice command to a Windows game emulator and converted its video frames for a robot’s 184 × 96 display. My separate Vector project gives coding agents tools for controlling the robot at runtime. [Display implementation](https://github.com/ninja-ops-guy/streetfighter-for-vector/blob/085ed8bd5ad563bd7e6ecc7f427f6462406d0bc8/beam_video.py#L89-L135) · [Agent-control case study](https://ninja-ops-guy.github.io/theemrld-portfolio/#/case-study/vector-wirepod)
- **Computer-vision research.** I set the screening criteria before evaluating 64 candidate designs. None qualified to advance, so I closed the experiment at that stage and published the result. [Experiment record](https://github.com/ninja-ops-guy/adversarial-clothing-pipeline/blob/main/evidence/d2-0007/stage1-screening-closure.json)
- **TechOps Hero.** I turned the troubleshooting decisions I know from site support into a playable game. Its browser tests exercise what a player actually experiences, including whether a retry restores the campaign. [Play](https://ninja-ops-guy.github.io/techops-hero/) · [Game source](https://github.com/ninja-ops-guy/techops-hero)

For RESIDUAL’s interfaces and integration examples, see the [specification](https://github.com/ninja-ops-guy/residual-spec), [Python SDK](https://github.com/ninja-ops-guy/residual-sdk), [LangChain adapter](https://github.com/ninja-ops-guy/residual-langchain), and [CrewAI adapter](https://github.com/ninja-ops-guy/residual-crewai).

[Engineering portfolio](https://ninja-ops-guy.github.io/theemrld-portfolio/#/) · [Creative work on K Terminal](https://kterminal.site/)
