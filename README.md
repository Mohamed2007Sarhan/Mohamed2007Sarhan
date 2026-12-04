<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1220,100:1f3a5f&height=140&section=header&animation=fadeIn" width="100%" alt="" />

# Mohamed Sarhan

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3200&pause=900&color=3B82F6&vCenter=true&width=560&lines=Software+engineer;AI+and+LLM+internals;Blockchain;Security+research)](https://git.io/typing-svg)

**Software engineer** working across AI and LLM internals, blockchain and security research. I build backends, tooling and AI systems, read source for bugs in software people actually run, report them upstream, and write about how to architect AI.

Python and C, mostly. Go and TypeScript when a project needs a backend or a UI. I speak Arabic, English and German.

## Book

**[Clean Layer Architecture: A Modular Approach to Artificial Intelligence Systems](https://github.com/Mohamed2007Sarhan/CLA)** (2026, 13 chapters). Currently under review at Mansoura University, Egypt. Not yet published. Reference implementation: [CLA-Library](https://github.com/Mohamed2007Sarhan/CLA-Library).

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
- **[RBF](https://github.com/Mohamed2007Sarhan/RBF)** — blockchain: a Bitcoin Testnet visualizer for Replace-By-Fee, mempool ancestry and double-spend dynamics. Related: [RBF-GUI](https://github.com/Mohamed2007Sarhan/RBF-GUI), [RBF-Files](https://github.com/Mohamed2007Sarhan/RBF-Files).
- **[lockswap](https://github.com/Mohamed2007Sarhan/lockswap)** — change the lock on encrypted data without losing the data: staged, resumable migration from legacy RSA/OpenSSL to hybrid post-quantum (X25519 + ML-KEM-768), in Go.
- **kaevex** (private for now) — the firewall of the future. Details stay under wraps. Next up is **Outh**: fine-grained permission boundaries between AI and everything else, so you decide exactly what it can reach.

## Currently

LLM internals (weight editing, model merging), Bitcoin transaction mechanics and vulnerability research.

## Languages and tools

Python · C · C++ · Go · TypeScript · Linux · Docker

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/mohamed-sarhan-a18530383) · [Portfolio](https://mohamed-sarhan-2007.netlify.app/) · [X](https://x.com/MohamedSarh8) · [Email](mailto:prof7mohamedsarhan@gmail.com)
