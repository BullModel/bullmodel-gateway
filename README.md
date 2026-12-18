# BullModel API Hub & Pricing (`bullmodel-gateway`)

[![Orca Plugin](https://img.shields.io/badge/Orca-Plugin%20v1.0.1-84cc16)](https://orca.dev/plugins/bullmodel/bullmodel-gateway)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Free, zero-permission (`sandboxed-ui`) Orca sidebar plugin for developers using **BullModel** ([bullmodel.com](https://www.bullmodel.com/?utm_source=orca&utm_medium=github)) inside Orca (`Claude Code`, `Codex CLI`, `DeepSeek Harness`, `WorkBuddy`).

- **Install in Orca**: [Open BullModel API Hub on Orca Directory](https://orca.dev/plugins/bullmodel/bullmodel-gateway)

## Features

- **1-Click Setup Generator**: Copy ready-to-run environment variables and config snippets for Claude Code, Codex CLI, DeepSeek Harness, WorkBuddy, and OpenAI Python SDK.
- **244+ Live Models & `$1` Token Calculator**: Browse bundled pricing across GPT, Claude, DeepSeek, Gemini, Mistral (`mistral-5-nano`), Muse Ember (`1,472+ tok/s`), and our 27-model Uncensored pool.
- **Zero Host Permissions (`capabilities: []`)**: Runs completely inside Orca's isolated `sandboxed-ui` panel without touching your filesystem or secrets.

## Live Pricing Snapshot (Reference)

| Model ID | Input / 1M | Output / 1M | Cache Read / 1M | Speed |
| --- | ---: | ---: | ---: | ---: |
| `deepseek-v4.1-flash-1017` | `$0.007892` | `$0.03683` | `$0.000158` | `180.3 tok/s` |
| `deepseek-v4.1-flash-1214` | `$0.017958` | `$0.074822` | `$0.00036` | `243.4 tok/s` |
| `mistral-5-nano` | `$0.02688` | `$0.0768` | `$0.0032` | `1M ctx` |
| `muse-ember-1.1` | `$0.0336` | `$0.168` | `$0.00096` | `1472.8 tok/s` |
| `deepseek-v4-1-flash-1017-uncensored` | `$0.264` | `$1.056` | `$0.0066` | `243.4 tok/s` |
| `gpt-5.2-codex` | `$2.38` | `$19.04` | `$0.238` | `808.4 tok/s` |
| `claude-haiku-4.5` | `$0.485298` | `$2.42649` | `$0.04853` | `180.3 tok/s` |

> Live prices auto-sync every 2 minutes at [bullmodel.com/models](https://www.bullmodel.com/models/?utm_source=orca&utm_medium=github).

## Links & Community

- Console & API Keys: [https://www.bullmodel.com/console/](https://www.bullmodel.com/console/?utm_source=orca&utm_medium=github)
- Client Docs: [https://www.bullmodel.com/docs/](https://www.bullmodel.com/docs/?utm_source=orca&utm_medium=github)
- Discord Community (**Verified Orca members receive a `$1` welcome promo code**): [https://discord.gg/gaygPaP4kV](https://discord.gg/gaygPaP4kV)
- First Deposit Bonus: **+10% extra credits** (`$10+`, up to `+$100` bonus)
