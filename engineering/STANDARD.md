---
domain: engineering
universal: 2
applies_to:
  - "**/*"
phase: [implement, review]
summary: Rules for every change — fit the architecture, stay compatible, meet performance budgets, keep changes small and reviewable.
---

# Engineering standard

Rules that hold for every code change, whatever file it is in. The `comments` standard applies
as well.

## Rules

### Fit the architecture

- **Ask the owner for its data.** Find which part of the system owns the data you need, and
  get it through that part's public interface. Never read another service's tables.
- **Reuse the existing pattern before inventing one.** Look for how the system already does
  this job, and extend that. Don't build a second mechanism beside it.
- **Read structured text with its parser.** To decide something from YAML, JSON or similar,
  parse it and check the result. A regex over the lines misses quoted keys, odd indentation
  and invalid input.
- **A lookup that failed means "unknown", not "none".** Before code deletes, overwrites or
  skips a safety step because a lookup found nothing, it checks that the lookup worked. If it
  didn't, stop, change nothing and say why. Test the failure as well as the empty answer.
- **New infrastructure is its own decision.** Never add a datastore, queue, service or heavy
  dependency as a detail of a feature. Raise it and justify it separately.
- **Changing what someone else owns is its own decision.** If a change can stop or alter
  another user's or service's processes, records or files, raise that before the design is
  approved, with a narrower option beside it.
- **Prove what a design rests on.** When a decision depends on how a platform or tool behaves,
  run a small check and quote its output in the decision.

### Compatibility and rollout

- **Add; don't break.** Add fields and types. Don't remove or repurpose ones that others use.
  A breaking change that is really needed gets its own ticket and a migration path.
- **Every risky change has a way back.** Name its feature flag, its backfill if it moves data,
  and how to turn it off.
- **Version stored state.** When the shape or meaning of stored data changes, version it, so
  data already in flight can still be read.
- **Migrate before you remove a fallback.** Before deleting an old path, config key or alias,
  read the code that moves its users across. It must read the old value before it deletes it.
  Test with a value that isn't the default.
- **A migration never overwrites a newer value.** When a value moves to a new place, fill only
  the gaps there. Test with a different value already in the new place.

### Performance

- **No query per item.** Don't run one query for each item in a list. Batch them.
- **The index ships with the query.** If a query needs an index, add it in the same change.
- **State the budget and test it.** If a path has a latency limit, the design names it and a
  test checks it. The first connection counts too.

### Smallest change

- **Make the smallest change that fully solves the problem.** Extend what exists. A rewrite
  needs its own reason, and "the old code is awkward" isn't one. Don't build for needs nobody
  has yet.
- **Read the diff after a bulk rename.** Find-and-replace also changes prose and names you
  meant to keep.

### Reviewable pull requests

- **One pull request, one story, one sitting.** Split a larger change into an ordered series
  that can each merge alone. Keep unrelated refactoring out of a feature.

## Don't

- Don't add a datastore, service or heavy dependency inside a feature change.
- Don't remove or repurpose a field that others use without a migration path.
- Don't merge code that runs a query per item, or a query without the index it needs.
- Don't open a pull request that is too large to review in one sitting.
