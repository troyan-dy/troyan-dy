<p align="center"><b>English</b> · <a href="README.ru.md">Русский</a></p>

# Dmitriy Troyan

Python developer and team lead from Moscow. I design high-load services and build frameworks and developer tools. Lately much of my work focuses on AI coding agents — writing skills, plugins and benchmarks for Claude Code, Codex and OpenCode, and building small browser games with them.

Stack: Python (`asyncio`, FastAPI), Rust where Python hits a ceiling, and TypeScript for browser games and UI plugins.

Reach me on [Telegram](https://t.me/troyandu).

## Python libraries

| Library | PyPI | What it does |
| --- | --- | --- |
| [nuke-di](https://github.com/troyan-dy/nuke-di) | [![PyPI](https://img.shields.io/pypi/v/nuke-di)](https://pypi.org/project/nuke-di/) | Zero-dependency DI for async Python on plain type hints. Builds the dependency tree, creates every client once and runs `connect()` / `disconnect()` concurrently. Plugs into FastAPI, Litestar, FastStream, aiogram, MCP tools and taskiq. |
| [matchapi](https://github.com/troyan-dy/matchapi) | [![PyPI](https://img.shields.io/pypi/v/matchapi)](https://pypi.org/project/matchapi/) | A one-file HTTP framework for granian over RSGI. A service is one function, and `match` replaces the router. |
| [fastotel](https://github.com/troyan-dy/fastotel) | [![PyPI](https://img.shields.io/pypi/v/fastotel)](https://pypi.org/project/fastotel/) | A Rust-backed drop-in for the OpenTelemetry Python SDK. Batching, encoding and export of spans run on a thread that never takes the GIL. Pre-alpha. |
| [fastapi-depends](https://github.com/troyan-dy/fastapi-depends) | [![PyPI](https://img.shields.io/pypi/v/fastapi-depends)](https://pypi.org/project/fastapi-depends/) | FastAPI dependencies outside of FastAPI applications. |

## Tools for AI coding agents

- [cross-review](https://github.com/troyan-dy/cross-review): a Claude Code plugin for cross-vendor code review. Claude, Codex and optionally Gemini via MCP review the same change in a configurable panel, check each other's findings against the code, and a moderator settles remaining disagreements.
- [codex-collab](https://github.com/troyan-dy/codex-collab): a Claude Code skill that makes Claude talk a plan, a technical choice or finished code through with Codex in a visible dialogue before acting.
- [agentic-gateflow](https://github.com/troyan-dy/agentic-gateflow): a reference FastAPI backend with a phase-based agentic SDLC orchestrator and 3-layer quality gates.
- **OpenCode Desktop plugins**: UI extensions for OpenCode Desktop — [agent tree](https://github.com/troyan-dy/opencode-desktop-agent-tree), [panel appearance](https://github.com/troyan-dy/opencode-desktop-panel-appearance), [One Dark Pro palette](https://github.com/troyan-dy/opencode-desktop-vscode-palette), [compact quota](https://github.com/troyan-dy/opencode-desktop-compact-quota), [left panel](https://github.com/troyan-dy/opencode-desktop-left-panel) and [chat wordmark](https://github.com/troyan-dy/opencode-desktop-chat-wordmark).
- [remplanner-skills](https://github.com/troyan-dy/remplanner-skills): agent skills for planning an apartment layout. Trace the floor plan, tell the agent how you live, get layouts checked for ergonomics and open each one in RemPlanner. In Russian.

## Benchmarks and experiments

- [llm-land-water-benchmark](https://github.com/troyan-dy/llm-land-water-benchmark): can an LLM reconstruct a world map from coordinates alone? Benchmarks 16,200 latitude–longitude points against Natural Earth through OpenAI Codex (`gpt-6.2-sol` reached 98.56% accuracy) and renders prediction and disagreement maps.
- [asyncio-vs-free-threaded](https://github.com/troyan-dy/asyncio-vs-free-threaded): reproducible benchmarks of what dropping the GIL gives a web service. One FastAPI service under event loops, threads and processes on regular and free-threaded CPython 3.14. In Russian.
- [flatinfo](https://github.com/troyan-dy/flatinfo): rent or buy. Enter an address and get a month-by-month comparison of net worth for a renter and a buyer.
- [tg_agg](https://github.com/troyan-dy/tg_agg): a bot that runs several Telegram channels on autopilot. For each channel it reads an RSS feed, picks the most important story with an LLM and posts it in the channel's own tone.

## Browser games

All run in the browser, nothing to install.

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://troyan-dy.github.io/yes-driven-development/"><img src="assets/ydd.webp" alt="Yes-Driven Development, the city screen: a developer at a desk in the middle of the companies he works for"></a>
      <br>
      <b>Yes-Driven Development</b>
      <br>
      A clicker about a methodology where the human makes one decision: Yes. Claude does the rest. Eight screens, from a terminal to a cable around the Earth.
      <br>
      <a href="https://troyan-dy.github.io/yes-driven-development/">Play</a> · <a href="https://github.com/troyan-dy/yes-driven-development">Source</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://troyan-dy.github.io/td-game/"><img src="assets/necropolis.webp" alt="Necropolis: necromancer towers along a road through a dark forest, knights marching to the crypt"></a>
      <br>
      <b>Necropolis</b>
      <br>
      Tower defense in dark pixel fantasy. Seven necromancer towers, 20 waves with two bosses, a new map on every run. In Russian.
      <br>
      <a href="https://troyan-dy.github.io/td-game/">Play</a> · <a href="https://github.com/troyan-dy/td-game">Source</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://troyan-dy.github.io/b2b-saas/"><img src="assets/b2b-saas.webp" alt="B2B SaaS: a product assembled from isometric blocks, agents at their desks and a city of paying clients"></a>
      <br>
      <b>B2B SaaS</b>
      <br>
      A tycoon about building an AI startup alone. Mix a trendy idea, assemble the product from blocks with a team of Claude agents and get profitable before the savings run out.
      <br>
      <a href="https://troyan-dy.github.io/b2b-saas/">Play</a> · <a href="https://github.com/troyan-dy/b2b-saas">Source</a>
    </td>
  </tr>
</table>

- **VELOCITY** ([Play](https://troyan-dy.github.io/VELOCITY/) · [Source](https://github.com/troyan-dy/VELOCITY)): a WebGL 2 time-trial racer over the ocean — 6.43 km, 36 gates, built as a single offline HTML file.
- **Tramway Bureau** ([Play](https://troyan-dy.github.io/tramway-bureau/) · [Source](https://github.com/troyan-dy/tramway-bureau)): a browser game about managing Primorsk's tramway network. In Russian.

## Warcraft III maps & AI

- [wc3-castle-fight-perks-131](https://github.com/troyan-dy/wc3-castle-fight-perks-131): Castle Fight: Perks Edition for Warcraft III 1.31.1 — building drafts, 76 perks and AI bots. In Russian.
- [wc3-holy-war-bots](https://github.com/troyan-dy/wc3-holy-war-bots): a Warcraft III Holy Wars map mod with 22-archetype AI bots, a tournament overhaul and Unlimited Mode.
