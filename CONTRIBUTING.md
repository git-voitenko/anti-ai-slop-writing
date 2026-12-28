# Contributing

The word lists are the part that is never finished. If you caught a phrase that
gives a model away in English, Russian or Ukrainian, that is the most useful
pull request this repository can get, and it is a one-line change.

## Setup

```bash
git clone https://github.com/git-voitenko/anti-ai-slop-writing.git
cd anti-ai-slop-writing
npm run check    # tests, skill validation, self-scan – no install step, no dependencies
```

Node 18 or newer. There is nothing to `npm install`: the detector uses only the
standard library, and the tests run on `node:test`.

## Adding a banned word or phrase

Everything lives in `references/<lang>/banned.md`. The detector parses that file
at runtime, so the detector needs no code change. The repository also ships a copy
of the skill under `skills/`, and the counts in README are checked, so finish with
the commands below.

Vocabulary goes in the comma-separated list under the vocabulary heading.
Phrases and openers are one bullet each. Four things the parser understands:

```markdown
delve / delves / delving          → three separate patterns
landscape (figurative)            → a condition it cannot verify; severity drops to low
данный (→ этот)                   → the arrow becomes the suggested replacement
эпоха («в эпоху»)                 → the quoted form replaces the bare word as the pattern
```

A gloss is safe: `производить (в значении «делать»)` bans `производить` and
leaves the ordinary word `делать` alone, because the parser only promotes a
quoted example when it is built from the term itself.

Three rules of thumb before you add an entry:

1. **Never add a synonym as the fix.** «стоит отметить» → «нельзя не упомянуть»
   is the same slop wearing a hat. If a word needs replacing, the thought needs
   rewriting, and the entry should say so or say nothing.
2. **Mark the condition when there is one.** A word banned only in its figurative
   sense gets `(figurative)` or `(переносное)`, and the detector drops it to
   `low` instead of shouting at every use.
3. **Check the register.** Канцелярит belongs in legal and official documents.
   If your entry would break those, it belongs in the "what not to flag" section
   of `SKILL.md` rather than in `banned.md`.

After the edit:

```bash
npm run stats               # confirms the entry parsed and prints the new counts
npm run sync:codex-plugin   # refreshes the copy under skills/
npm run check
```

If the counts changed, update the table in README by hand, together with the
"entries per language" range below it when the smallest or largest total moved.
`npm run stats` only prints the numbers. Never edit `skills/` by hand. The same
sync step is needed after any change to `SKILL.md` or `references/`.

## Adding a rewrite pair

`references/<lang>/patterns.md` holds before/after pairs. Copy the existing
heading format, keep the "after" concrete, and do not invent a fact to make the
rewrite look better – a fabricated specific is the defect this skill exists to
prevent. A new numbered pair changes the rewrite count in the README table, so run
the same commands as after a banned entry.

## Changing the detector

Rules live in `detector/rules/`, one file per family. Every rule change needs a
test in `test/`, and the test has to work in both directions: the pattern is
caught in a slop fixture, and ordinary writing in `test/fixtures/human/` stays
clean. The human fixtures are the load-bearing half. A rule that flags real
prose is worse than a rule that misses slop, because it teaches the writer to
flatten sentences that were fine.

Severity conventions:

| Severity | Meaning |
| --- | --- |
| `high` | unconditional. A banned phrase, a credential opener, three same-length sentences in a row. |
| `medium` | carries a suggested replacement, or narrows the word to the exact banned form. |
| `low` | banned in one sense only, and no regex can tell which sense this is. |

## Adding a language

See [docs/adding-a-language.md](docs/adding-a-language.md). Short version:
create `references/<lang>/` with the same three modules, add a routing line to
`SKILL.md`, add a slop fixture and a human fixture, register the language in the
detector, tests and scripts, then sync the copy under `skills/`. The linked page
lists every file.

## Before you open the pull request

```bash
npm run check
```

That runs the tests, validates the skill structure, compares the copy under
`skills/` with its sources, and re-checks the documentation against the budget in
[PROOF.md](PROOF.md). If you edited README
or docs and the self-scan went over budget, fix the prose rather than raising
the number. Raising it deliberately is fine when the added text genuinely earns
it, but the commit should say why.

The validator also keeps the documentation honest about itself. It compares the
counts table in README against the reference files, so adding a banned entry
without updating the table fails the build. It resolves every relative link
in README, CONTRIBUTING and docs. And it rejects any line telling a reader to
install `aislop` through npm. That name belongs to an unrelated package, and
this project installs from the repository.

Update `CHANGELOG.md` under `## [Unreleased]`. A release bumps the version in
`SKILL.md`, `package.json`, `CHANGELOG.md` and `.codex-plugin/plugin.json`
together, and `package-lock.json` follows `package.json`. The validator fails if
the first three disagree. It reads neither `plugin.json` nor the lock file, so
check those by hand.

## How a pull request lands

`main` changes only through a pull request: GitHub refuses direct pushes,
force pushes and branch deletion. A merge needs two green checks on the exact
head commit. `verify` is GitHub Actions running `tools/verify.sh --fast`.
`agent-review` is a review of that commit published by the
`dmi-labs-agent-reviewer` app. Pushing a new commit to the branch leaves the
old review behind, so a fix means a second review. Only merge commits are
allowed, and the branch is deleted after the merge.
