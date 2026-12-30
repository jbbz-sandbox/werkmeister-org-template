---
domain: comments
universal: 1
applies_to:
  - "**/*"
phase: [implement, review]
summary: Universal comment rubric — comments explain the why, never the what.
---

# Code comments

Comments explain the **why**, never the **what**. The code itself carries the *what*,
through good names, clear types and small functions. A comment earns its place only when it
tells the reader something the code cannot.

## Rules

1. **Delete comments that restate the code.** They add nothing, and they are the first thing
   to go wrong when the code changes.
2. **Keep comments that explain what a reader couldn't work out.** The reason behind a
   decision, a hidden constraint, units, required order, a quirk of an outside system, an edge
   case, or a ticket reference (e.g. `PROJ-1234`).
3. **Cut what is left to one short, useful line.** No banners, no restating types, no history
   that git already records. Keep a docstring that adds something; drop one that only repeats
   the signature.
4. **Prefer clearer code over a comment.** A well-named variable, a constant or a small
   function often removes the need for one.

## The test

Before writing a comment, ask: *"Could a competent reader work this out from the code alone?"*
If yes, improve the code instead. If no, write the shortest comment that closes the gap.

## Examples

```ts
// Bad — restates the code
// set the collection name
const collection = COLLECTION_NAME;

// Good — explains a reason the code can't show
// The payment provider resends a webhook that takes over 5 s to answer, so queue the event
// and answer first. Handling it here would charge some customers twice.
await queue.add(event);

// Best — a precise name, so no comment is needed
const isColdConnect = elapsedMs > COLD_CONNECT_THRESHOLD_MS;
```

## Don't

- Don't write a comment that only repeats the line below it.
- Don't leave commented-out code behind. Git keeps the old version.
