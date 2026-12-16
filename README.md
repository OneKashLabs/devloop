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

Claude Code:

```
/plugin marketplace add OneKashLabs/devloop
/plugin install devloop@onekashlabs
```

Codex:

```
codex plugin marketplace add OneKashLabs/devloop
codex plugin add devloop@onekashlabs
```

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
