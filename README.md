# 13e7 plugins

The Claude Code marketplace for plugins by 13e7. Each plugin lives in its own repository; this one only lists where to find them.

```sh
claude plugin marketplace add onethreeeseven/plugins
claude plugin install gitto@13e7
claude plugin install monkeys@13e7
claude plugin install quickpaction@13e7
```

| Plugin | Repository | |
| --- | --- | --- |
| gitto | [eastriverlee/gitto](https://github.com/eastriverlee/gitto) | Copy-on-write clones of a working directory |
| monkeys | [eastriverlee/monkeys](https://github.com/eastriverlee/monkeys) | Secrets from your vault, one command at a time |
| quickpaction | [eastriverlee/quickpaction](https://github.com/eastriverlee/quickpaction) | Compaction that keeps the conversation |

## Releasing a plugin update

Push to the plugin's own repository. `claude plugin update` picks up its latest commit.
