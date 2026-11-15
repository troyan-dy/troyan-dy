<p align="center"><b>English</b> · <a href="README.ru.md">Русский</a></p>

# Dmitriy Troyan

Python developer and team lead from Moscow. I design high-load services and build frameworks and tools for other developers. Lately a lot of my time goes into AI coding agents: I write skills and plugins for Claude Code and Codex, and make small browser games together with them.

I write Python (asyncio, FastAPI), some Rust where Python is too slow, and TypeScript for games.

Reach me on [Telegram](https://t.me/troyandu).

## Games

All three run in the browser, nothing to install.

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
      A tycoon about building an AI startup alone. Mix a trendy idea, assemble the product from blocks with a team of Claude agents and get profitable before the savings run out. In Russian.
      <br>
      <a href="https://troyan-dy.github.io/b2b-saas/">Play</a> · <a href="https://github.com/troyan-dy/b2b-saas">Source</a>
    </td>
  </tr>
</table>

## Python libraries

| Library | PyPI | What it does |
| --- | --- | --- |
| [nuke-di](https://github.com/troyan-dy/nuke-di) | [![PyPI](https://img.shields.io/pypi/v/nuke-di)](https://pypi.org/project/nuke-di/) | Dependency injection for async Python on plain type hints. Builds the dependency tree, creates every client once and drives its connect and disconnect. Plugs into FastAPI, Litestar, FastStream, aiogram, MCP tools and taskiq. |
| [matchapi](https://github.com/troyan-dy/matchapi) | [![PyPI](https://img.shields.io/pypi/v/matchapi)](https://pypi.org/project/matchapi/) | A one-file HTTP framework for granian over RSGI. A service is one function, and `match` replaces the router. |
| [fastotel](https://github.com/troyan-dy/fastotel) | [![PyPI](https://img.shields.io/pypi/v/fastotel)](https://pypi.org/project/fastotel/) | A Rust-backed drop-in for the OpenTelemetry Python SDK. Batching, encoding and export of spans run on a thread that never takes the GIL. Pre-alpha. |
| [fastapi-depends](https://github.com/troyan-dy/fastapi-depends) | [![PyPI](https://img.shields.io/pypi/v/fastapi-depends)](https://pypi.org/project/fastapi-depends/) | FastAPI dependencies outside of FastAPI applications. |

## Tools for AI coding agents

- [cross-review](https://github.com/troyan-dy/cross-review): a Claude Code plugin for cross-vendor code review. Claude and Codex review the same change, check each other's findings against the code, and a moderator settles what they still disagree on.
- [codex-collab](https://github.com/troyan-dy/codex-collab): a Claude Code skill that makes Claude talk a plan, a technical choice or finished code through with Codex in a visible dialogue before acting.
- [remplanner-skills](https://github.com/troyan-dy/remplanner-skills): agent skills for planning an apartment layout. Trace the floor plan, tell the agent how you live, get layouts checked for ergonomics and open each one in RemPlanner. In Russian.

## Experiments

- [asyncio-vs-free-threaded](https://github.com/troyan-dy/asyncio-vs-free-threaded): reproducible benchmarks of what dropping the GIL gives a web service. One FastAPI service under event loops, threads and processes on regular and free-threaded CPython 3.14. In Russian.
- [flatinfo](https://github.com/troyan-dy/flatinfo): rent or buy. Enter an address and get a month-by-month comparison of net worth for a renter and a buyer.
- [tg_agg](https://github.com/troyan-dy/tg_agg): a bot that runs several Telegram channels on autopilot. For each channel it reads an RSS feed, picks the most important story with an LLM and posts it in the channel's own tone.
