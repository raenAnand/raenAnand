### Hi, I'm Abhishek

Engineering lead in Bangalore, working remotely for a US fintech since 2024. I design Flutter apps and the quality systems that keep them honest, lead the engineers who build them, and build AI-agent workflows that do real work, often on real hardware: card terminals, registers, Raspberry Pis.

**What I work on**

- **AI agents with guardrails.** Multi-agent build workflows (builder, reviewer and QA agents, a second model as blind reviewer, human approval gates, cost per round). I also decide where a model must *not* decide: in a payment test suite I designed, a program calls pass or fail, never an LLM.
- **Flutter at scale.** App architecture (BLoC, go_router, get_it), a shared design system used by three apps, a checkout engine behind three sale flows, and a 1,800-file GetX-to-BLoC migration.
- **AI test generation.** A generator that ships a test suite only if it catches 80% of planted bugs and covers 90% of lines: about 350 to 11,800 tests in six months.
- **Test automation.** Flutter integration tests with Patrol on device clouds, nightly end-to-end runs where QA fixes what it finds.
- **Devices.** Android terminals over adb, edge camera software on Jetson Nano and Raspberry Pi, and code-first CAD with 3D printing.

**Open source**

- [flutter/flutter#196861](https://github.com/flutter/flutter/issues/196861): reported a Flutter web-engine bug with a root cause and repro, now fixed upstream
- [OpenDisplay #480](https://github.com/peetzweg/opendisplay/pull/480): macOS virtual-display fix, merged
- [Patrol](https://github.com/leancodepl/patrol/pulls?q=is%3Apr+author%3AraenAnand): pull requests adding web-testing features: [mobile device emulation](https://github.com/leancodepl/patrol/pull/3405), [remote Playwright browsers](https://github.com/leancodepl/patrol/pull/3406), and clearer failure reporting ([#3408](https://github.com/leancodepl/patrol/pull/3408), [#3410](https://github.com/leancodepl/patrol/pull/3410))

**Built in my own time**

- An LLM agent (pydantic-ai, 22 tools) on a Raspberry Pi that keeps an unattended site's network up. It power-cycles hung gear through smart plugs, and checks the hardware's identity before every power action.
- An agentic job-search system: an MCP server with 31 tools, Supabase and a Flutter app, where every generated claim has to cite a real record.

**Stack:** Dart/Flutter · Python · TypeScript · Go · Postgres · Supabase · Claude Code and Codex · Patrol · Playwright

[LinkedIn](https://www.linkedin.com/in/raenanand/)

<sub>Older repos here (2018–2021) are learning projects from university: ML notebooks and first Flutter apps.</sub>
