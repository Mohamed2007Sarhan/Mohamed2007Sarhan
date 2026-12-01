# Mohamed Sarhan

Security research and software engineering. I read source, look for bugs in software people actually run, report them upstream, and build the tooling I need along the way.

Most of my public work is Python and C, with Go and TypeScript when a project needs a backend or a UI.

## Upstream security work

**[ProFTPD](https://github.com/proftpd/proftpd)**

- Discovered and responsibly reported an authentication bypass caused by backend error mishandling: [issue #2497](https://github.com/proftpd/proftpd/issues/2497), fixed and backported.
- Found further `<Limit>` policy edge cases in `mod_copy`, credited in [commit aab3f55](https://github.com/proftpd/proftpd/commit/aab3f559e1e19e786e3897f8812835af222667a7).

Two reports in an upstream tree used by a lot of servers. That's the part of my work I care most about.

## Selected projects

- **[Marge-LLM](https://github.com/Mohamed2007Sarhan/Marge-LLM)** — merges language models using 9 merge methods (linear, SLERP, TIES, DARE and others), with automatic method selection, model comparison and a chat interface for the result.
- **[NeuroScalpel](https://github.com/Mohamed2007Sarhan/NeuroScalpel)** — real-time edits to LLM weights through PyTorch hooks, aimed at hallucinations and catastrophic forgetting.
- **[CLA-Library](https://github.com/Mohamed2007Sarhan/CLA-Library)** and **[CLA](https://github.com/Mohamed2007Sarhan/CLA)** — a Python implementation and a draft book for Clean Layer Architecture, a way of structuring AI systems so behaviour lives in the model backend instead of hardcoded in the app.
- **[VulnIntel](https://github.com/Mohamed2007Sarhan/VulnIntel)** — defensive vulnerability intelligence: pulls CVEs from NVD and GitHub Advisories, checks public exploit sources, and drafts Sigma and YARA detection rules.
- **[chimera-hanybot](https://github.com/Mohamed2007Sarhan/chimera-hanybot)** — a Docker-ready honeypot that watches for intruders and engages them.
- **[kaevex](https://github.com/Mohamed2007Sarhan/kaevex)** — an experimental native Win32/C security console for Windows. Its README says plainly what is implemented and what is not; read that before judging it.

## Currently

LLM internals (weight editing, model merging) and vulnerability research.

## Languages and tools

Python · C · C++ · Go · TypeScript · Linux · Docker

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/mohamed-sarhan-a18530383) · [Portfolio](https://mohamed-sarhan-2007.netlify.app/) · [Email](mailto:prof7mohamedsarhan@gmail.com)
