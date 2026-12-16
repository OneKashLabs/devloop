[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](plugins/devloop/LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Plugin-blueviolet.svg)](https://claude.com/claude-code)
[![Codex](https://img.shields.io/badge/Codex-Plugin-10A37F.svg)](https://developers.openai.com/plugins/build/plugins)

# devloop

A test-driven development loop for
[Claude Code](https://docs.anthropic.com/en/docs/claude-code) and
[Codex](https://developers.openai.com/plugins/build/plugins):
specify, plan, implement, with independent review agents that catch
design bugs before coding and correctness bugs before commit.

**Read the full guide in [plugins/devloop/README.md](plugins/devloop/README.md)**:
how the loop works, what the review agents check, install, configuration,
and autonomy settings. The site is https://devloop.onekash.org.

## Install

**Plugin directory.** Once devloop is live in Claude's plugin directory, add
it from there.

**Claude Code marketplace.**

```
/plugin marketplace add OneKashLabs/devloop
/plugin install devloop@onekashlabs
```

Claude Code auto-discovers the three skills and two agents under
`plugins/devloop/`; the manifest is `plugins/devloop/.claude-plugin/plugin.json`.
To vendor the plugin instead, copy `plugins/devloop/skills/` and
`plugins/devloop/agents/` into your project's `.claude/` directory.

**Codex.**

```
codex plugin marketplace add OneKashLabs/devloop
codex plugin add devloop@onekashlabs
```

Codex reads `plugins/devloop/.codex-plugin/plugin.json` and its own catalog
(`.agents/plugins/marketplace.json`). Both harnesses use the same three
skills. A Codex plugin carries skills, MCP servers, assets and hooks but not
agents (Codex custom agents are TOML files in `.codex/agents/`), so the two
review agents ship as prompt files: the skills spawn them as subagents where
the harness supports delegation, and otherwise fall back to the in-context
self-check the gates document.

**Other Agent Plugins clients.** `plugins/devloop/plugin.json` is in the
vendor-neutral [Agent Plugins](https://agent-plugins.org) 1.0.0 format, so
the three skills install on clients that support the standard (Kiro, for
one, has [announced support](https://kiro.dev/blog/powers-supports-plugins/)).
Clients that support subagent delegation get the isolated-context review;
the rest degrade to the self-check, the same as Codex.

**Optional: rung.** [rung](https://github.com/rung-dev/rung) records whether
checks really ran (see the plugin README). It is a separate
`pip install rung-ai` CLI or GitHub Action: wrap the regression run in
`rung run --rung 1` and gate CI on `rung gate` (exit `0` is the only pass).

## Repository layout

```text
plugins/devloop/       the plugin: skills, review agents, manifests, README
.claude-plugin/        Claude Code marketplace catalog
.agents/plugins/       Codex marketplace catalog
examples/<stack>/      example configs to copy into your project's .devloop/
.devloop/              this repository's own devloop config
CHANGELOG.md           changes in each release
validate.sh            structural checks; run before every commit
AGENTS.md              rules for agents working in this repository
```

## License

Apache 2.0. See [LICENSE](plugins/devloop/LICENSE).
