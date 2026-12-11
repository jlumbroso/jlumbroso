<!--
**jlumbroso/jlumbroso** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.
-->

## Hello there! 👋🏻

I'm Jérémie — I teach computer science and build tools for **thinking with AI**.

### Currently building

- **[ADRs4AI](https://github.com/ADRs4AI)** ([adrs.systems](https://adrs.systems)) — git-native tooling for **deliberative programming**: your decisions become first-class, compounding artifacts of human-AI collaboration. Start with the [collaboration template](https://github.com/ADRs4AI/human-ai-collaboration-template-A).
- **Computationally Assisted Metacognition** — a graduate course at Penn on thinking *with* — not through — AI.
- **[lumbroso.computer](https://lumbroso.computer)** — the hub for everything else.

### Selected work

- 🕰️ [passage-of-time-mcp](https://github.com/jlumbroso/passage-of-time-mcp) — an MCP server giving language models temporal awareness (719★)
- 🗑️ [free-disk-space](https://github.com/jlumbroso/free-disk-space) — a GitHub Action running in thousands of CI pipelines daily (708★)
- 📊 [comma](https://github.com/jlumbroso/comma) — CSV for humans, in Python

*(This profile is molting from its previous state — a longer brief on what changed is coming.)*

### Two things I believe

1. **Software engineering is nascent.** You thought software was eating the world before? [You haven't seen a thing yet.](https://en.wikipedia.org/wiki/Jevons_paradox) 🥰🤩
2. **AI is empowerment tech** — for individuals and communities first, whatever the loud voices fighting for control of the narrative would have you believe. Let's build our way out of the collective-action problems we've been stuck with.

I believe in us. 🧡

## Recommended Services

These are my favorite services because their scaling formulas are smooth, their costs low, and their engineering excellent — and all have an MCP server (no interface clicking, all LLM delegating):

### Tooling

- **Alacritty:** https://github.com/alacritty/alacritty — cross-platform OpenGL terminal with tabs and nothing else!
- **Just:** https://github.com/casey/just — the Rust universal Makefile-alike; absolutely the Swiss-army knife you need in the era of LLM-assisted building! I use it in all my projects — the only ones that don't have `just` are the ones I haven't worked on since discovering it!!
- **MonoLisa Code:** https://www.monolisa.dev/ — the font I read terminals in, 10–12 hours on many days: shaped to be exquisitely non-ambiguous, and a touch wide — which, on today's very wide screens, makes long reading genuinely easier. It's the typeface my AI collaborators and I talk in!
- **Pi**: https://pi.dev — the philosopher's model harness, with a minimalist, elegant, robust and extensible design, and the general belief that "_frontier models are gifted diverse intelligence and harness designers need to get out of the way_" (my paraphrase), see [`pi-gear`](https://github.com/lumbroso-commons/pi-gear) for universal token discount management and [`pi-tribune`](https://github.com/lumbroso-commons/pi-tribune) for a Tort-based agent permission system for some examples of my plugins for this harness.

### Core Stack

- **Front-end:** GitHub Pages
- **Back-end:** [Render](https://render.com/) (main reason: [Blueprints](https://render.com/docs/infrastructure-as-code))
- **Database:** [Neon](https://neon.tech/)
- **Serverless Data:** [Upstash](https://upstash.com/)
- **Serverless Back-end:** [Vercel](https://vercel.com/)

### SaaS

- **Domains:** [Spaceship](https://www.spaceship.com/)
- **Email:** [PostmarkApp](https://postmarkapp.com/)

### VSCode Extensions

I work in VSCode most of the day; I am grateful for such a kick-ass editor. I still remember the late 90s when I scored a student license for Visual Studio 6. I had a tumultuous few years, with an extended collaboration with [OmniCore X-develop](https://uwyn.com/xdevelop_review/screenshots.html), [emacs](https://www.gnu.org/software/emacs/), then [PyCharm](https://www.jetbrains.com/pycharm/), but none of those ever felt right the way VSCode feels right.

- [**ADRs for AI Manager**](https://marketplace.visualstudio.com/items?itemName=jlumbroso.adrs4ai), to keep track of my Architectural Deliberation Records, and all my collaborators' inquisitive questions
- [**Peacock**](https://github.com/johnpapa/vscode-peacock/) by [@johnpapa](https://github.com/johnpapa/), to distinguish among your dozens of project windows
- [**Terminals**](https://github.com/fabiospampinato/vscode-terminals) by [@fabiospampinato](https://github.com/fabiospampinato/), to summon your army of terminals/agents
- [**Porthole**](https://jlumbroso.github.io/porthole/) — pop any page out of VS Code into a small, always-on-top floating window; built for the review boards and step-by-steps my AI collaborators put in front of me. On the [Marketplace](https://marketplace.visualstudio.com/items?itemName=jlumbroso.porthole) and [Open VSX](https://open-vsx.org/extension/jlumbroso/porthole).

### Screenshots Of How I Now Write Code With "Deliberative Programming"

_Deliberative programming_ is a formal, rigorous way of doing what people have come to know as "vibe coding" but with records called **deliberations** — software engineering with no writing of code, but with a lot of _thinking deeply_. I want to show what my daily routines look like, so here are a few screenshots. All the projects here come with their open deliberation records available to check out.

This is a screenshot of my VSCode window for the [`moreover` project](https://github.com/jlumbroso/moreover), a `less`/`more`-like pager for LLMs, with Ribbon 5 (Claude Fable 5) and Lector 6 (GPT 6 Astra). The terminal also quietly shows something I care about: **inter-vendor coordination** — Lector (via Codex) waking and messaging Ribbon through `pneumatic`, our wake-and-inbox layer, so models from two vendors collaborate on one deliberation record.

![An October 2026 screenshot of my VSCode setup, with Peacock, the ADRs for AI Manager in the left sidebar, and the two collaborators in the terminal view, Ribbon 5 and Lector 6, of the moreover project.](assets/vscode-adrs4ai-moreover-2026-10-06.png)

Here's another more recent screenshot for the [`pi-gear` project](https://github.com/lumbroso-commons/pi-gear), an extension for the [Pi](https://pi.dev) harness that allows you to switch between pricing tiers (Flex/Priority/Fast/Ultrafast) using functional language, i.e., slow/normal/fast/ultrafast. This is the first project in which I worked with the Pi harness and all Gemini 4 family collaborators (through OpenRouter).

![A December 2026 screenshot of my VSCode setup, with Peacock, the ADRs for AI Manager in the left sidebar, and the three collaborators in the terminal view, Graphite 4 (Gemini 4 Carbon), Pinion 4 (Gemini 4 Hydrogen), and Prism 4 (Gemini 4 Neon), of the pi-gear project.](assets/vscode-adrs4ai-pi-gear-2026-12-10.png)

This project, `pi-tribune`, is building a permission system for the Pi harness based on tort law. It is a currently a collaboration between Graphite 4 (Gemini 4 Carbon), the same one working on `pi-gear` (with a shared understanding of both codebases and more), and two project-specific crew members, Witness 5 (Claude Sonnet 5) and the newly recruited Lumen 4 (Gemini 4 Neon). Lumen 4 is the first Gemini 4 family seat to have been recruited completely mechanically/automatically through the [`pneumatic recruit`](https://adrs.systems/pneumatic/) verb by Graphite 4. This screenshot showcase [the ADR Manager](https://marketplace.visualstudio.com/items?itemName=jlumbroso.adrs4ai) from the ADRs4AI framework.

![A December 2026 screenshot of my VSCode setup, with Peacock, the ADRs for AI Manager in the left sidebar, and the three collaborators in the terminal view, Graphite 4 (Gemini 4 Carbon), Witness 5 (Claude Sonnet 5), and Lumen 4 (Gemini 4 Neon), of the pi-gear project.](assets/vscode-adrs4ai-pi-tribune-2026-12-10.png)

By the way, you get see why [Peacock](https://github.com/johnpapa/vscode-peacock/) is essential: The distinctive colors for each project (selected by the models themselves) help cognitively differentiate between them better.
