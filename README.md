# 13e7 plugins

The Claude Code marketplace for plugins by 13e7. Each plugin lives in its own repository and is included here as a git submodule.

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

A plugin reaches users when this repository records its new commit:

```sh
git submodule update --remote quickpaction
git commit -am "chore: update quickpaction"
git push
```
