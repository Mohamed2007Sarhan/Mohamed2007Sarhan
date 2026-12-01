<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1220,100:1f3a5f&height=140&section=header&animation=fadeIn" width="100%" alt="" />

# Mohamed Sarhan

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3200&pause=900&color=3B82F6&vCenter=true&width=560&lines=Security+research;LLM+internals;Bugs+reported+upstream)](https://git.io/typing-svg)

Security research and software. I read source, look for bugs in software people actually run, report them upstream, and build the tools I need along the way.

Python and C, mostly. Go and TypeScript when a project needs a backend or a UI.

## Upstream security work

**ProFTPD** — two reports in a server tree a lot of the internet depends on.

- Found and responsibly reported an authentication bypass caused by backend error mishandling: [issue #2497](https://github.com/proftpd/proftpd/issues/2497), fixed and backported.
- Found further `<Limit>` policy edge cases in `mod_copy`, credited in [commit aab3f55](https://github.com/proftpd/proftpd/commit/aab3f559e1e19e786e3897f8812835af222667a7).

Careful bugs, reported the right way, fixed upstream. That is the part of the work I care most about.

## Selected projects

- **[Marge-LLM](https://github.com/Mohamed2007Sarhan/Marge-LLM)** — merges language models with nine merge methods (linear, SLERP, TIES, DARE and others), picks the best one automatically, and lets you chat with the result.
- **[NeuroScalpel](https://github.com/Mohamed2007Sarhan/NeuroScalpel)** — real-time edits to LLM weights through PyTorch hooks, aimed at hallucinations and catastrophic forgetting.
- **[CLA-Library](https://github.com/Mohamed2007Sarhan/CLA-Library)** and **[CLA](https://github.com/Mohamed2007Sarhan/CLA)** — a Python implementation and a draft book for Clean Layer Architecture: behaviour lives in the model backend instead of being hardcoded in the app.
- **[VulnIntel](https://github.com/Mohamed2007Sarhan/VulnIntel)** — defensive vulnerability intelligence: pulls CVEs from NVD and GitHub Advisories, checks public exploit sources, and drafts Sigma and YARA rules.
- **[chimera-hanybot](https://github.com/Mohamed2007Sarhan/chimera-hanybot)** — a Docker-ready honeypot that watches for intruders and keeps them occupied.
- **[kaevex](https://github.com/Mohamed2007Sarhan/kaevex)** — the firewall of the future. Details stay under wraps for now. Next up is **Outh**: fine-grained permission boundaries between AI and everything else, so you decide exactly what it can reach.

## Currently

LLM internals (weight editing, model merging) and vulnerability research.

## Languages and tools

Python · C · C++ · Go · TypeScript · Linux · Docker

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/mohamed-sarhan-a18530383) · [Portfolio](https://mohamed-sarhan-2007.netlify.app/) · [Email](mailto:prof7mohamedsarhan@gmail.com)
