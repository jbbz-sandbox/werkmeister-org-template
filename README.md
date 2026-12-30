# Our werkmeister organization repo

This repo holds the [werkmeister](https://github.com/jbbz-sandbox/werkmeister) config our whole
team shares: coding standards, shared projects and shared service defaults.

It started as a copy of a template. The copy is yours: change anything. Nothing updates it
later. New starter standards are announced in werkmeister's release notes, for you to copy in
by hand if you want them.

## Never put secrets here

No passwords, tokens, API keys or other secrets, in any file. Also leave out:

- email addresses
- paths on your own machine
- ports
- `services.local.yaml`

These belong in `~/.werkmeister/` on each person's machine. Tokens go in
`~/.werkmeister/secrets.env`. Werkmeister does not check every file here for secrets, so look
for them when you review a change.

## What each folder is for

| Path | Holds |
|---|---|
| `comments/STANDARD.md` | when a code comment is worth writing |
| `engineering/STANDARD.md` | rules for every change: design, compatibility, size |
| `testing/STANDARD.md` | what to test, and how to keep tests reliable |
| `.werkmeister/services.yaml` | archetypes: named sets of defaults that several services share |
| `.werkmeister/projects.yaml` | shared projects: which issue tracker, project key and board |
| `CODEOWNERS` | who approves changes to this repo |
| `LICENSE` | the template's licence |

You can add two more folders when you need them:

| Path | Holds |
|---|---|
| `.werkmeister/workflows/<type>/` | your own work types |
| `.werkmeister/skills/<name>/SKILL.md` | skills that an archetype's `skills:` names |

Services don't go here. Define each one in the repo that holds its code.

## Set up the repo (once)

1. On GitHub, press **Use this template** and create the repo in your organization. Make it
   private unless you want its text to be public.
2. Delete `LICENSE`, or replace it with your own. The template's licence lets you do either.
3. In `CODEOWNERS`, replace the placeholder with a person or team that has write access.
4. Read the three standards. Change or delete the rules that don't fit your team. Keep at least
   one standard, or `werkmeister standards check` fails.
5. If you use Jira or GitHub issues, fill in the example in `.werkmeister/projects.yaml`.
6. Rewrite this README's first paragraphs for your team.
7. If your GitHub plan allows it, protect `main` so every change needs a pull request and a
   code owner's approval.

## Set up a machine (each person)

1. New to werkmeister? Run `npx werkmeister machine setup` from your home folder first. It
   creates `~/.werkmeister/config.yaml`.
2. Clone this repo directly under your repos folder (`paths.repos_root` in that file).
   Werkmeister looks for archetypes only there.
3. In the same file, point `overrides.standards_dir` at your clone:

   ```yaml
   overrides:
     standards_dir: ~/repos/YOUR-REPO
   ```

4. Run `werkmeister machine setup` again. If you use Claude Code, say yes when it offers read
   access to the standards.
5. Run `werkmeister registry sync` to pick up the archetypes.
6. If your team shares projects, run `werkmeister project add`. It asks only for what is
   missing, such as your email.
7. Run `werkmeister standards check`. The last line should say the standards are well-formed.
   Warnings that a built-in archetype "lists unknown standard" are fine: werkmeister's own
   archetypes name some standards this repo doesn't have.

A merged change reaches a machine when someone pulls this clone. Some workspaces read the
standards straight from it, so pull between pieces of work, not in the middle of one.

## Write a standard

Each standard is a folder with a `STANDARD.md`. The file starts with a header:

```yaml
---
domain: testing              # required: the folder's name
summary: What to test.       # required: one line
applies_to:                  # required: the files it applies to
  - "**/*.test.ts"
phase: [implement, review]   # optional: must be a list
universal: 1                 # optional: applies to every repo; the number is the load order
---
```

`comments` and `engineering` are universal. A repo can opt out of any standard with
`standards_remove` in its own `.werkmeister/services.yaml`.

Longer examples can go in `<standard>/references/`. Link each one from its `STANDARD.md`.

Before you open a pull request, check your change:

```sh
werkmeister standards check --tree .
```

It checks the standards only. Read changes to the two YAML files with care.

## More

- [Werkmeister for teams](https://github.com/jbbz-sandbox/werkmeister/blob/main/docs/teams.md)
- [Archetypes](https://github.com/jbbz-sandbox/werkmeister/blob/main/docs/registry-fragments.md#archetypes)
- [Shared projects](https://github.com/jbbz-sandbox/werkmeister/blob/main/docs/configuration.md#shared-projects)
