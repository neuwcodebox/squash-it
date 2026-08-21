---
name: squash-it
description: Keep revised artifacts coherent by collapsing conversational revision history into the current intended state. Use when revising code, prose, prompts, documentation, configuration, plans, or other artifacts after feedback, especially when later instructions supersede earlier decisions and the result should read as if the current requirements had been known from the start.
---

# Squash It

Treat the conversation as revision history and the artifact as the current `HEAD`.

When feedback changes an earlier decision, update the artifact to represent the resolved current state. The path taken to reach that state is not part of the artifact unless it still serves a present purpose.

## Core principle

Treat feedback as an update to the desired state, not as additional content to preserve.

- Apply the latest intent together with earlier requirements that are still valid.
- Preserve existing material when it still serves the current result; reshape or remove it when it does not.
- Preserve unrelated behavior and decisions that remain valid.
- Express the current state directly instead of letting superseded decisions continue to shape explanations, structure, naming, or behavior.

Before finishing, ask:

> **If this artifact had been created from scratch with the current requirements, would this element still exist in this form?**

If not, resolve the residue.

Keep history when the history itself has a current purpose in the artifact.

## Examples

### Content

**Existing**

> The system automatically executes every approved operation to minimize user intervention.

**Feedback**

> Execution should require explicit user approval. Automation isn't the goal here.

**Poor revision**

> Rather than minimizing user intervention through automatic execution, the system requires explicit user approval before execution.

The superseded framing still determines the sentence.

**Resolved state**

> The system requires explicit user approval before execution.

### Structure

**Existing**

```text
Request
  → TransformationService
      → Parser
```

**Feedback**

> The parser now produces the final representation directly. The transformation layer no longer has a role.

**Poor revision**

```text
Request
  → TransformationService
      → Parser

TransformationService now only forwards the parsed result.
```

The old structure survives even though it no longer serves the current design.

**Resolved state**

```text
Request
  → Parser
```

### Naming and presentation

**Existing**

> CSV Export with ZIP Packaging

**Feedback**

> ZIP packaging isn't useful here. Just export the CSV.

**Poor revision**

> CSV Export without ZIP Packaging

The discarded requirement still shapes the name.

**Resolved state**

> CSV Export
