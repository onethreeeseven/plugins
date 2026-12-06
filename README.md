# 13e7 plugins

Plugins by 13e7 for Claude Code and Codex. Each one lives in its own repository; this one only says where to find them.

| Plugin | | Claude Code | Codex |
| --- | --- | :---: | :---: |
| [gitto](https://github.com/eastriverlee/gitto) | Copy-on-write clones of a working directory | ✓ | ✓ |
| [monkeys](https://github.com/eastriverlee/monkeys) | Secrets from your vault, one command at a time | ✓ | ✓ |
| [quickpaction](https://github.com/eastriverlee/quickpaction) | Compaction that keeps the conversation | ✓ | |

## Claude Code

```sh
claude plugin marketplace add onethreeeseven/plugins
claude plugin install gitto@13e7
```

## Codex

```sh
codex plugin marketplace add onethreeeseven/plugins
codex plugin add gitto@13e7
```

## Releasing

Push to the plugin's repository. `claude plugin update <name>@13e7` and `codex plugin marketplace upgrade 13e7` pick up its latest commit.
