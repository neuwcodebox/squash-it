# Squash It

[한국어 README](README.ko.md)

![A PR removes Dongpo pork but keeps explaining the Dongpo pork](assets/squash-it-origin-story.png)[^image-source]

Keep revised artifacts coherent by collapsing conversational revision history into
the current intended state.

The canonical skill is `skills/squash-it/SKILL.md`. Codex and Claude Code both load
that same skill package.

## Before and after

In a controlled multi-turn test, the same documentation package evolved from a
hosted reporting service into a small local JSON-to-CSV utility. Both final results
described the new utility correctly, and neither retained explicit names from the
discarded designs.

Without Squash It, the documentation also described features outside the final
program by listing what `j2c` does not support. With Squash It, it focused on the
interface and process boundaries the current program actually provides.

These excerpts are reproduced without shortening or recombining their text. This
is one controlled trial, not a general performance guarantee.

### Command interface

Before — without Squash It:

> There are exactly two positional arguments: the JSON input-file path and the CSV
> output-file path. `j2c` reads no configuration, does not accept standard input or
> standard output, and makes no network requests.

After — with Squash It:

> The command accepts exactly two positional arguments: one JSON input-file path
> followed by one CSV output-file path.

The final interface is two file paths. The first version also inventories three
interfaces the program lacks; the second ends after stating the interface it has.

### Process boundary

Before — without Squash It:

> Security boundary
>
> The converter interprets input only as JSON data. It has no network client,
> extension mechanism, template evaluator, or shell integration. Operating-system
> permissions control access to the input, temporary file, and output. Spreadsheet
> formula interpretation occurs only in downstream software and is outside `j2c`;
> values are deliberately preserved rather than rewritten.

After — with Squash It:

> Process boundaries
>
> - `j2c` uses the invoking user's filesystem permissions.
> - The input file is opened read-only and is never modified.
> - Conversion performs no network access.
> - No child process or external runtime is required.
> - Diagnostics identify the error location but do not print complete input objects.

Both versions retain relevant safety constraints. The first additionally surveys
unavailable extension and evaluation mechanisms plus downstream spreadsheet
behavior; the second organizes the boundary around the process that actually runs.

## Codex

To install Squash It as a standalone skill, run this in Codex:

```text
$skill-installer Install https://github.com/neuwcodebox/squash-it/tree/main/skills/squash-it
```

Start a new thread after installation. The skill is then available as
`$squash-it`.

Alternatively, install it as a plugin:

```bash
codex plugin marketplace add neuwcodebox/squash-it
codex plugin add squash-it@squash-it
```

The plugin version is available as `$squash-it:squash-it`. Start a new thread
after installation.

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
