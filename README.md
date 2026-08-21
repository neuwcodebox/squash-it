# Squash It

[한국어 README](README.ko.md)

![A PR removes Dongpo pork but keeps explaining the Dongpo pork](assets/squash-it-origin-story.png)[^image-source]

Keep revised artifacts coherent by collapsing conversational revision history into
the current intended state.

The canonical skill is `skills/squash-it/SKILL.md`. Codex and Claude Code both load
that same skill package.

## Before and after

In a controlled multi-turn test, the same documentation package evolved from a
hosted reporting service into a small local JSON-to-CSV utility. These are excerpts
from matching sections of the two final architecture documents. Each section is
reproduced in full without shortening or recombining its text.

This result comes from one controlled trial; it illustrates the intended effect,
not a general performance guarantee.

*Italic: removed in After.* **Bold: improved in After.**

### Arguments and paths

| Before — without Squash It | After — with Squash It |
|---|---|
| Argument and path validation<br><br>- Accepts exactly two positional arguments; additional or missing arguments are usage errors.<br>- *Treats `-` as a literal filename rather than a standard-stream marker.*<br>- **Resolves paths** *without altering the input* **and rejects an input/output collision.**<br>- **Checks output-parent access before conversion begins.** | Argument handling<br><br>The command requires exactly two positional arguments. **The first resolves to a readable regular file; the second resolves to a distinct output file whose parent directory exists and is writable.** Missing arguments, extra arguments, **an unreadable input,** or **paths identifying the same file** are usage errors. |

The revision drops side notes about `-` and input preservation, then states the
accepted files and path constraints more precisely.

### Column discovery

| Before — without Squash It | After — with Squash It |
|---|---|
| Column discovery<br><br>- **Creates the union of top-level keys in first-seen order.**<br>- *Does not flatten dotted keys or nested structures.*<br>- *Distinguishes a missing property from a present value during row construction, while both missing and `null` map to an empty CSV field.* | Column discovery<br><br>**`j2c` walks objects in array order and keys in their source order. The first occurrence of a top-level key adds that key to the column list. Later occurrences reuse the existing column. Column names are the exact JSON key strings, including case.** |

The revision replaces peripheral exclusions and value edge cases with the exact
column-discovery behavior.

### Runtime boundary

| Before — without Squash It | After — with Squash It |
|---|---|
| Security boundary<br><br>*The converter interprets input only as JSON data.* It has **no network client**, *extension mechanism, template evaluator,* or **shell integration**. **Operating-system permissions control access to the input,** *temporary file,* **and output.** *Spreadsheet formula interpretation occurs only in downstream software and is outside `j2c`; values are deliberately preserved rather than rewritten.* | Process boundaries<br><br>- **`j2c` uses the invoking user's filesystem permissions.**<br>- **The input file is opened read-only and is never modified.**<br>- **Conversion performs no network access.**<br>- **No child process or external runtime is required.**<br>- **Diagnostics identify the error location but do not print complete input objects.** |

The revision removes the catalog of absent mechanisms and downstream behavior,
keeping the boundary tied to the process that actually runs.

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
