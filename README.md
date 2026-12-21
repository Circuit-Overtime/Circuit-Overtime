<div align="center">

# Ayushman Bhattacharya

### Product Developer at [Myceli AI](https://myceli.ai) · Maintainer at [Pollinations.AI](https://github.com/pollinations) · GitHub Maintainer Advisory member · Founder of [Elixpo](https://github.com/elixpo)

I build public developer infrastructure, autonomous-agent systems, operated
open-source services, reproducible research, and the contribution machinery
that helps projects move from an interesting repository to a usable release.

[![Elixpo](https://img.shields.io/badge/Elixpo-open--source_project_foundry-076b46?style=for-the-badge)](https://elixpo.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-me.elixpo.com%2Fayushman-243b67?style=for-the-badge)](https://me.elixpo.com/ayushman)
[![Research](https://img.shields.io/badge/Open_research-research.elixpo.com-3159a7?style=for-the-badge)](https://research.elixpo.com)
[![Writing](https://img.shields.io/badge/Writing-LixBlogs-f15d42?style=for-the-badge)](https://blogs.elixpo.com/elixpohere)
[![Debian](https://img.shields.io/badge/Debian-contributor-a80030?style=for-the-badge&logo=debian&logoColor=white)](https://contributors.debian.org/contributor/elixpo@salsa/)

</div>

> Most of my active work is published through the
> [Elixpo](https://github.com/elixpo) and
> [Pollinations](https://github.com/pollinations) organizations. The projects
> below are the best map of that work; they will not all appear in my personal
> repository list.

## What I am building

I founded and coordinate **Elixpo**, an open-source project foundry for active
software, public research, operated services, and attributable releases. I work
across its technical direction, project infrastructure, research surfaces,
automation, release systems, and community programme.

| Selected work | What it does | Public record |
| --- | --- | --- |
| **Crumb** | A self-hosted autonomous Rust agent harness and natural-language terminal powered by Pollinations. Now in Debian testing ([tracker](https://tracker.debian.org/pkg/crumb)). | [Source](https://github.com/elixpo/crumb.elixpo) · [Product direction](https://github.com/elixpo/crumb.elixpo/blob/main/docs/product/direction.md) · [Debian packaging](https://salsa.debian.org/elixpo/crumb) |
| **Elixpoo** | Elixpo's bounded GitHub project-management agent for triage, exact-mention assistance, evidence-grounded reviews, Discussions, and merged-change memory. | [Source](https://github.com/elixpo/agent.elixpo) · [Documentation](https://agent.elixpo.com/docs) |
| **OreoLook** | An open answer engine for cited web research, structured reports, and reproducible evaluation. | [Live service](https://search.elixpo.com) · [Research record](https://research.elixpo.com/oreolook) |
| **LixBlogs** | An operated open publishing system for technical writing, rich documents, diagrams, equations, media, and CLI automation. | [Live service](https://blogs.elixpo.com) · [Source](https://github.com/elixpo/blogs.elixpo) |
| **LixSketch** | An open SVG whiteboard engine and React canvas with a hand-drawn visual system. | [Live canvas](https://sketch.elixpo.com) · [Source](https://github.com/elixpo/sketch.elixpo) |
| **Elixpo Accounts** | Shared OAuth 2.0 and OpenID Connect identity infrastructure for supported Elixpo services. | [Live service](https://accounts.elixpo.com) · [Source](https://github.com/elixpo/accounts.elixpo) |
| **Elixpo Packages** | Signed APT distribution and public catalogue for Elixpo's Linux packages, selected for the XERJ Corpus Hub. | [Catalogue](https://packages.elixpo.com) · [Source](https://github.com/elixpo/packages.elixpo) |
| **Falera** | An open ESP32-S3 hardware badge running FaleraOS, a MicroPython OS with apps, OTA updates and KiCad hardware. | [Live site](https://falera.elixpo.com) · [Source](https://github.com/elixpo/falera) |
| **Plumlang** | A statically typed, memory-safe programming language with a plain-English syntax, written from scratch in C: typed bytecode VM, built-in HTTP server and one dependency-free binary. Built with Subhro, Rohan and Anwesha. | [Website](https://plum.elixpo.com) · [Source](https://github.com/plumlang/plumlang) · [Playground](https://plum.elixpo.com/playground/) |

**Also active:** [Lixrl](https://elixpo.com/services/lixrl) ·
[Elixpo Mails](https://elixpo.com/services/mails) ·
[Elixpo Status](https://elixpo.com/services/status) ·
[Elixpo Payouts](https://elixpo.com/services/payouts) ·
[Elixpo Admin](https://elixpo.com/services/admin) ·
[Elixpo Members](https://elixpo.com/services/members) ·
[Elixpo Chapter](https://github.com/elixpo/elixpo_chapter), the public record of
reviewed contributions and releases.

Explore the complete, lifecycle-aware directory at
**[elixpo.com/projects](https://elixpo.com/projects)**. It includes active,
incubating, paused, maintenance, completed, and archived work instead of hiding
projects when their status changes.

## Research and open hardware

My research work connects papers to source, artifacts, limitations, citation
metadata, and reproducible evidence.

- **[MonoDiffuse](https://doi.org/10.5281/zenodo.23424654)** — native
  binary-weight training for MNIST diffusion, with repeated-seed artifacts,
  model releases, checksums, and a runnable
  [Diffuino demonstration](https://huggingface.co/spaces/elixpo/diffuino).
- **[OreoLook caching architecture](https://arxiv.org/abs/2609.05463)** — a
  three-layer cache for low-latency LLM web search on commodity CPU hardware,
  accompanied by a public
  [evaluation dataset](https://huggingface.co/datasets/p-research/oreolook-research-evals).
- **[RV565](https://arxiv.org/abs/2610.35935)** — frame-independent RGB565 video
  playback on MicroPython-class ESP32-S3 hardware, co-authored with Anwesha
  Chakraborty, with firmware, measurements and analysis in a
  [Zenodo artifact](https://doi.org/10.5281/zenodo.23543367). It powers
  [FaleraOS](https://falera.elixpo.com)'s video pipeline.
- **[QFabric](https://github.com/elixpo/qfabric)** — contract-driven task
  recovery across Linux and RTOS domains on Arduino UNO Q, with replayable
  decisions, evidence, a technical report, and a released Python package.
- **[OctaBit](https://github.com/elixpo/octabit)** — a documented RISC-style
  eight-bit breadboard computer built with transistor and TTL logic, EEPROM
  microcode, schematics, and a
  [published paper](https://elixpo.com/research/octabit).
- **[Flappy6502](https://github.com/elixpo/flappy6502)** — Flappy Bird on a
  breadboard R6502 driving an SPI LCD in hand-tuned ca65 assembly, listed in
  [6502.org's Homebuilt Projects](https://6502.org/homebuilt/).
- **[WozFormer](https://github.com/elixpo/wozformer)** — an active investigation
  of language-model inference on a 1 MHz 6502 under severe SRAM and EEPROM
  constraints.

The canonical publication records live at
**[research.elixpo.com](https://research.elixpo.com)** and distinguish released
papers, preprints, technical reports, active experiments, and unreviewed work.

## Open-source maintenance at Pollinations.AI

I have maintained projects at [Pollinations.AI](https://github.com/pollinations)
since 2024 and work on the contributor and release infrastructure around its
open generative-AI ecosystem. That work includes:

- contributor onboarding and issue/PR operations;
- the Pollen-Quest contribution and payout workflow;
- project-management and app-submission automation;
- release and GitHub Actions infrastructure; and
- the public [Pollinations CLI](https://www.npmjs.com/package/@pollinations_ai/cli).

I am part of GitHub's **Maintainer Advisory community** and work in developer
relations at [Myceli AI](https://myceli.ai), the company behind Pollinations.AI,
where I have also been a Product Engineer since 2025.

## Community and speaking

- **GDG on Campus Lead at JIS University** — led a 21-event 2025–26 season of
  developer workshops, hackathons, and community programmes.
- **Kolkata Hacktoberfest 2025** — co-hosted the community meetup for
  approximately 270 participants.
- **Community Strategist at OWASP JIS University** — contributes to the student
  chapter's security and developer-community programme.
- **Elixpo Hacktoberfest project administration** — maintained public project
  contribution cycles in 2024 and 2025, including prepared issues, reviews,
  acceptance records, and contributor attribution.
- **Mentorship** — GSSoC 2025 and OSCI 2025.
- **GitHub Maintainer Month 2026** — spoke about sustainable contributor
  pipelines and maintainer infrastructure.
- **[GitHub Open Source Friday 2026](https://www.youtube.com/watch?v=apxwKja5JWE)**
  — presented *Building the Contributor Pipeline at Pollinations.ai*.
- **[Open Source Connect India 2026](https://www.youtube.com/watch?v=pPYALGPVhb8)**
  — presented *GitHub Actions Is Your First Reviewer*.
- **React Kolkata 2026** — presented *The Client Boundary: What `"use client"`
  Really Does in Modern React* (August) and *Why Hacktoberfest Stopped Counting
  Pull Requests in the Age of AI Agents* (October,
  [demo](https://github.com/Circuit-Overtime/react-kolkata-pr-ownership-demo)).
- **Hackathon judging** — Hacktoberfest '26 × GDGoC GCELT, Hacktoberfest Hack
  Day Kolkata × ByteMonk, and GenAI Sprint 1.0, the online cloud and AI hackathon
  by the AWS Student Builder Group at JIS University.
- **Know Your Terminal** — delivered a hands-on Bash workshop with GDG JIS
  University and GDG UEM.

## Current focus

```text
open-source governance       autonomous agent harnesses
GitHub Actions and releases  reproducible ML/systems research
Cloudflare infrastructure    contributor tooling and public evidence
Rust, TypeScript and Python  developer communities
```

I care about systems that remain understandable after the demo: visible
ownership, explicit permissions, reproducible releases, honest lifecycle
states, and credit connected to the people who did the work.

## Selected writing

- [Jev: Typesafe AI](https://blogs.elixpo.com/elixpohere/what-the-heck-is-jev)
- [Leading GDG on Campus JIS University](https://blogs.elixpo.com/elixpohere/dscjisu26-report)
- [The maintainer's mentality](https://blogs.elixpo.com/elixpohere/maintainers-mentality)

## Find me

- Portfolio and publications: **[me.elixpo.com/ayushman](https://me.elixpo.com/ayushman)**
- Writing: **[blogs.elixpo.com/elixpohere](https://blogs.elixpo.com/elixpohere)**
- LinkedIn: **[linkedin.com/in/elixpo](https://www.linkedin.com/in/elixpo/)**
- YouTube: **[@elixpo](https://youtube.com/@elixpo)**
- Instagram: **[@elixpo_](https://www.instagram.com/elixpo_/)**
- Email: **ayushman@pollinations.ai**

<div align="center">

### Build in public. Preserve the evidence. Credit the people.

</div>
