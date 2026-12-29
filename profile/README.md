<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/temsel/.github/main/brand/logo/temsel-logo-dark.svg">
  <img alt="Temsel" src="https://raw.githubusercontent.com/temsel/.github/main/brand/logo/temsel-logo-light.svg" width="320">
</picture>

**A CI made for AI agents.** The good pass, the bad stay out.

Agents send in more changes than people can check. Temsel checks them in batches and
tells the agent in a few lines what broke, so that it can fix it and try again.

- **Short answers.** What failed, where, and whether this change is to blame.
- **No repeated work.** A check runs again only if a file that it has read changed.
- **No AI in the decision.** Checks decide what passes.

```console
$ temsel run
cart: FAIL, caused by this change (0.1 s)
  AssertionError: 8 != 7
  repeat: temsel run cart   log: temsel log 97be32ddae
login: pass (reused, saved 0.1 s)
```

Temsel is open source and in early development. It runs on one Linux machine today.
Checking GitHub pull requests directly and merging by itself are still in the works.

[Code and how to use it](https://github.com/temsel/temsel) · [YouTube](https://www.youtube.com/@temselci)
