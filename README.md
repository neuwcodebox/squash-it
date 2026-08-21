# Squash It

![A PR removes Dongpo pork but keeps explaining the Dongpo pork](assets/squash-it-origin-story.png)[^image-source]

Keep revised artifacts coherent by collapsing conversational revision history into
the current intended state.

The canonical skill is `skills/squash-it/SKILL.md`. Codex and Claude Code both load
that same skill package.

## Codex

```bash
codex plugin marketplace add neuwcodebox/squash-it
codex plugin add squash-it@squash-it
```

Start a new thread after installation.

## Claude Code

```bash
claude plugin marketplace add neuwcodebox/squash-it
claude plugin install squash-it@squash-it
```

The same commands are available interactively:

```text
/plugin marketplace add neuwcodebox/squash-it
/plugin install squash-it@squash-it
```

Start a new session after installation.

## License

MIT

[^image-source]: [@songkeys on X](https://x.com/songkeys/status/2090416137720999992)
