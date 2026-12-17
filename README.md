# BullModel API Hub & Pricing (`bullmodel-gateway`)

[![Orca Plugin](https://img.shields.io/badge/Orca-Plugin%20v1.0.0-84cc16)](https://orca.dev/plugins)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Free, zero-permission (`sandboxed-ui`) Orca sidebar plugin for developers using **BullModel** (`https://www.bullmodel.com`) inside Orca (`Claude Code`, `Codex CLI`, `DeepSeek Harness`, `WorkBuddy`).

## Features

- **1-Click Setup Generator**: Copy ready-to-run environment variables and config snippets for Claude Code, Codex CLI, DeepSeek Harness, WorkBuddy, and OpenAI Python SDK.
- **244+ Model Directory & `$1` Token Calculator**: Browse bundled pricing, cache-hit rates, and measured TPS (`tokens/s`), and estimate token output per budget dollar before launching agents.
- **Zero Host Permissions (`capabilities: []`)**: Runs completely inside Orca's isolated `sandboxed-ui` panel without touching your filesystem or secrets.

## Live Pricing Snapshot (Reference)

| Model ID | Input / 1M | Output / 1M | Cache Read / 1M | Speed |
| --- | ---: | ---: | ---: | ---: |
| `deepseek-v4.1-flash-1017` | `$0.008582` | `$0.040622` | `$0.000171` | `133.6 tok/s` |
| `deepseek-v4.1-flash-1214` | `$0.0192` | `$0.0864` | `$0.000384` | `243.4 tok/s` |
| `deepseek-v4-1-flash-1017-uncensored` | `$0.27192` | `$1.08768` | `$0.006798` | `180.3 tok/s` |
| `gpt-5.2-codex` | `$1.96` | `$15.68` | `$0.196` | `808.4 tok/s` |
| `claude-haiku-4.5` | `$0.587282` | `$2.93641` | `$0.058728` | `133.6 tok/s` |

> Live prices auto-sync every 2 minutes at [bullmodel.com/models](https://www.bullmodel.com/models).

## Links & Community

- Console & API Keys: [https://www.bullmodel.com/console/](https://www.bullmodel.com/console/)
- Client Docs: [https://www.bullmodel.com/docs](https://www.bullmodel.com/docs)
- Discord Community (**Verified members receive a `$1` welcome promo code**): [https://discord.gg/7Ga5FXStjb](https://discord.gg/7Ga5FXStjb)
- First Deposit Bonus: **+10% extra credits** (`$10+`, up to `+$100` bonus)
