# AI Skills

My personal Claude skills. Each skill lives unpacked in its own folder in the root, with a `SKILL.md` and any supporting files, so you can read it directly.

Four folders are not part of the main list:

- [`global/`](global/) holds my global agent instructions (see [Global instructions](#global-instructions)).
- [`artifacts/`](artifacts/) holds example output from my explainer skills, grouped by the skill that made them.
- `skills library/` archives copies of other people's skills, so a working version survives if the original changes or disappears. Its [`.skillignore`](.skillignore) entry keeps skill tools from installing them.
- `alternate files archive/` holds alternate versions of my own skills, including the packaged single-file versions (`.skill` and `.zip`).

## Skills

| Skill | Version | Summary |
| --- | --- | --- |
| [daily-js](daily-js/) | 1.0 | Daily JavaScript practice drill. Picks a random topic from a curated beginner-to-advanced list and generates a 5–10 minute exercise or Q&A, followed by feedback. |
| [daily-se](daily-se/) | 1.0 | Daily software-architecture refresher, about 75% front-end and 25% back-end. Runs a 5–10 minute Q&A, design-scenario or spot-the-decision drill built around the RADIO framework. |
| [daily-ts](daily-ts/) | 1.0 | Daily TypeScript practice drill. Picks a random topic from a curated foundations-to-mastery list (plus tooling) and generates a 5–10 minute exercise or Q&A, followed by feedback. |
| [explainer-artifact](explainer-artifact/) | 1.0 | House style for a published HTML page that explains a tool, system, API or concept: a short overview, then one labelled reference section holding all the depth. Built to be reopened and shared, not printed. |
| [explainer-sheet](explainer-sheet/) | 1.0 | Builds a printable explainer or cheatsheet that teaches mainly through diagrams, at a chosen reading level. Fits it to a page budget by measuring rendered pages. |
| [handoff](handoff/) | 1.0 | Compacts the current conversation into a handoff document so a fresh agent can continue the work, including suggested skills to invoke. |
| [kiss](kiss/) | 1.0 | Keep It Simple mode. Every answer is cut to the tl;dr: essentials only, cleanly spaced and easy to scan. |
| [onboard-docs](onboard-docs/) | 1.0 | Analyses a codebase and writes 1–4 skimmable onboarding docs under `/docs/onboard/`, covering topology, sequence diagrams, logic flowcharts and testing. |
| [se-tag](se-tag/) | 1.0 | Tags software-engineering topics with an emoji, category and subtopic prefix from a fixed 13-category taxonomy, e.g. `[⚙️ BE › HTTP] Top 9 HTTP Request Methods`. Handles single topics or whole lists. |

## Global instructions

[`global/AGENTS.md`](global/AGENTS.md) is not a skill. It is the instruction file every agent session loads, whatever the project: answer in KISS style, take multi-step work one item at a time with a progress tracker, and keep token cost down.

| File | Version | Summary |
| --- | --- | --- |
| [global/AGENTS.md](global/AGENTS.md) | 1.0 | How agents communicate with me (KISS answers, one step at a time, progress tracker) and keep token cost down (new sessions, `/compact`, `/handoff`). |

It is written as `AGENTS.md` so any agent can use it. Claude Code reads `~/.claude/CLAUDE.md` instead, so that file only imports this one. Set it up once per machine:

```sh
echo '@~/Code/ai-skills/global/AGENTS.md' > ~/.claude/CLAUDE.md
```

Edits here then apply to every new Claude Code session, with nothing to copy. Adjust the path if you cloned this repo elsewhere.

## Versioning

Each skill's version is stored in its `SKILL.md` frontmatter, and `global/AGENTS.md` uses the same frontmatter:

```yaml
metadata:
  version: "1.0"
```

When you change a skill or `global/AGENTS.md`, bump its version here and in its frontmatter.

Copies uploaded to claude.ai have to be updated by hand. Compare their version with this README to spot an outdated one: a copy with no version predates `1.0`.

## Keeping this repo clean

Skills and artifacts often start life in real work, so everything is scrubbed before it is committed: no employer or client names, real people, internal links, ticket IDs, credentials or private paths. Generic stand-ins (`Acme`, `Jane Doe`, `example.com`) take their place.

- Unscrubbed originals stay in `X LOCAL only/`, which is gitignored.
- [`AGENTS.md`](AGENTS.md) gives AI agents working in this repo the full scrub checklist, so a session that edits a skill or artifact cleans it before committing. `CLAUDE.md` only imports it for Claude Code. It is separate from `global/AGENTS.md`, which applies to every session.
- A pre-commit hook in [`.githooks/`](.githooks/) only lets commits through from a Claude Code session, and blocks obvious leaks such as private paths, real emails and API tokens. Turn it on after cloning with `git config core.hooksPath .githooks`.

If you fork this repo to share your own skills, the same habit is worth keeping.
