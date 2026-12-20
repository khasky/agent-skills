# Contributing

[AGENTS.md](AGENTS.md) holds the rules a change has to meet, each with its reason. This page is the map to them.

## Skill format

Each skill follows the [Agent Skills specification](https://agentskills.io/specification):

```text
skills/<skill-name>/
├── SKILL.md          # required: YAML frontmatter (name, description) + instructions
└── references/       # optional: detailed docs the agent loads on demand
```

A skill is Markdown and nothing else: no scripts, templates or fixtures, so nothing here runs the author's code on your machine. The frontmatter `description` tells the agent when to activate; the body loads only on activation, and `references/` only when needed.

Reports share two vocabularies: findings are rated `Critical / High / Medium / Low / Informational`, and release-gating audits end in `SHIP / FIX / BLOCK`, paired with `NOT ASSESSED` for what could not be checked.

## The rules in short

- **Text only.** A skill folder holds `SKILL.md`, `references/` and the two `evals/` files, and nothing that runs.
- **Examples are abstract.** No real post, account, captured run or published text, in a skill or in an eval case.
- **A description triggers on a request.** It says what the skill does and what the user asks for, in 300 characters at most, and never names a situation the agent would have to infer.
- **Command-only where a wrong guess costs.** A skill that rewrites history, posts, deletes, probes a live target or runs for many sessions sets `disable-model-invocation: true` and joins the list in the README; no other skill may tell the agent to start it.
- **A claim about triggering is a number.** A new skill whose description overlaps an existing one, and any rewritten description, comes with an eval set; a rate is quoted only from a run.
- **The version moves with a release.** A commit leaves it alone, and the Claude Code manifest carries none, so a push to `main` reaches Claude Code users at once. A release raises it in the other six manifests: patch for wording, minor for a new skill, major for a removed or renamed one.

## Adding a skill

1. The folder `skills/<name>/` with a `SKILL.md` whose `name` is the folder name.
2. One row in the README table and one entry in `llms.txt`.
3. A row in [docs/skill-dependencies.md](docs/skill-dependencies.md) if it reads another skill's `references/`.
4. A line in [docs/SOURCES.md](docs/SOURCES.md) if it adapts someone's work.

## Checks

One gate, the same locally and in CI:

```bash
python3 scripts/lint.py          # run the gates by hand
python3 scripts/test_lint.py     # prove each gate fails on a broken copy
python3 scripts/install-hooks.py # once per clone: run them before every commit
```

Each skill went through three passes: a survey of public collections and documented practice (kernel patch rules, OWASP, WCAG, PTES, NIST SP 800-115), a distillation that keeps only what changes an agent's output, and rounds of use on real repositories. Skills are self-contained, portable, stack-agnostic, and end with the check that proves the claim.

## Releases

Every version is tagged `vX.Y.Z` on the commit that raised it and published as a [release](https://github.com/khasky/agent-skills/releases) whose notes say what changed for someone who has the plugin installed.
