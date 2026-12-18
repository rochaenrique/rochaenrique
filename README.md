### Hi, I'm Enrique

**I build software from the metal up.**

I'm a software engineering student who likes knowing how things actually work: hand-rolled C desktop apps with almost no libraries, a disassembler for a 40-year-old CPU, and production web tools for real businesses.

*Mission: still taking over the world. First step: writing my own UI from scratch.*

🌐 **[enriquerb.com](https://enriquerb.com)** has the full story, with videos and live demos · 💼 [LinkedIn](https://www.linkedin.com/in/enriquerochabenatti/) · ✉️ contact@enriquerb.com
<br>Open to internships and junior roles.

---

### What I'm building right now

**[🌹 rose](https://github.com/rochaenrique/rose)** · *C · OpenGL / Vulkan · GLSL*
A calendar, task list and planner in one, written in C with no frameworks and no AI-written code. Platform layer, windowing, rendering, fonts and UI are all mine. It even has its own little expression language: views are defined by queries like `filter(events, now().date)`.

**[💸 financ](https://github.com/rochaenrique/financ)** · *TypeScript · Next.js · pdf-lib* · [live](https://financ-xi.vercel.app)
The quickest way to compare bank proposals. Built during an internship for a Brazilian business: a custom PDF table parser pulls the payment schedule straight out of the bank's document, so nobody retypes it into a spreadsheet again. Money math has to be right, so it's covered by 128 unit tests (94% coverage) and 17 end-to-end tests, all run in CI on every push.

**[🗓️ shed](https://github.com/rochaenrique/shed)** · *TypeScript · Next.js · HiGHS (WASM) · Tauri* · [site](https://enriquerb.com/shed)
Splits your hours across your deadlines. A mixed-integer model decides how many hours go to which task on each day, and says plainly what doesn't fit. It runs on HiGHS in the browser, or on shed's own solver in the Windows app, which re-solves about 4× faster after an edit that leaves the last plan valid. Plans are versioned like git, with end-to-end encrypted sync. It's my first big project built with an AI agent (Claude Code): I set the direction and the UX.

### From the workbench

Smaller things I built to learn how something works:

| | |
|---|---|
| [diasm8086](https://github.com/rochaenrique/diasm8086) | Intel 8086 disassembler in C, tested by reassembling with NASM |
| [bomber](https://github.com/rochaenrique/bomber) | An Atari 2600 game in 6502 assembly |
| [gauss-method](https://github.com/rochaenrique/gauss-method) | Linear systems and determinants in C, compiled natively and to WebAssembly |
| [cli.h](https://github.com/rochaenrique/cli.h) | Header-only command-line argument parser for C |
| [asteroid](https://github.com/rochaenrique/asteroid) | A small Asteroids-style game in Odin |
| [roulette](https://github.com/rochaenrique/roulette) | Pick-and-remove random chooser for the command line, in Odin |
| [tograyscale](https://github.com/rochaenrique/tograyscale) | Tiny image-to-grayscale CLI |

### Not on GitHub, but on [the site](https://enriquerb.com)

- **archtor**: crowd simulation for architects. Drop in a CAD floor plan and watch an ORCA-driven crowd move through it, all in WebAssembly.
- **ator**: the 3D Unity crowd simulator that came before it, with agents that get hungry, thirsty and caught in the rain.
- **Verdi Data**: analytics dashboard for Mercado Livre sellers, running with a real client.
- **TOK Object Generator**: a site for IB students, used by ~50,000 people since 2022.

---

<sub>C · TypeScript · React · Next.js · Node.js · OpenGL / GLSL · Odin · a bit of assembly</sub>
