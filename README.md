![Agent Skills](.github/banner.jpg)

# Agent Skills

[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![Emojery](https://api.emojery.app/badge/github/khasky/agent-skills.svg)](https://emojery.app/react?t=github/khasky/agent-skills)

> [!NOTE]
> Agent Skills continues **[khasky/awesome-agent-skills](https://github.com/khasky/awesome-agent-skills)**, now archived. The plugin is renamed, and since 2.0.0 the skills carry no `awesome-` prefix: `awesome-code-review` is now `code-review`. Coming from the `awesome-agent-skills` plugin: uninstall it and install `agent-skills` as shown in [Install as a plugin](#install-as-a-plugin).

Skills for AI coding agents: code review, test writing, design docs, debugging, security audits, refactoring, and cleaning up AI-written code and text. Each skill is a folder with a `SKILL.md` in the [Agent Skills](https://agentskills.io) format, distilled from public collections and large open-source practice, then sharpened on real repositories.

Works with Claude Code, Claude.ai, OpenAI Codex, Gemini CLI, Cursor, GitHub Copilot, opencode, Amp, Windsurf, Antigravity, Kilo Code, Qwen Code, Kimi Code, Grok Build, and any other agent that supports the standard.

## Contents

- [Agent Skills](#agent-skills)
  - [Contents](#contents)
  - [Quick start](#quick-start)
  - [Install as a plugin](#install-as-a-plugin)
  - [Skills](#skills)
    - [Code review](#code-review)
    - [Code quality and refactoring](#code-quality-and-refactoring)
    - [Testing](#testing)
    - [Design and planning](#design-and-planning)
    - [Understanding a codebase](#understanding-a-codebase)
    - [Debugging and reliability](#debugging-and-reliability)
    - [Audits](#audits)
    - [Git and repository operations](#git-and-repository-operations)
    - [Agent maintenance](#agent-maintenance)
    - [Writing and text](#writing-and-text)
    - [Content marketing](#content-marketing)
  - [Usage examples](#usage-examples)
  - [Command-only skills](#command-only-skills)
  - [Skill dependencies](#skill-dependencies)
  - [Skill format](#skill-format)
  - [Contributing](#contributing)
  - [Related](#related)
  - [License](#license)

## Quick start

```bash
git clone https://github.com/khasky/agent-skills.git
cd agent-skills
npx skills add ./skills -g -s "*" -a claude-code codex gemini-cli -y
```

The [skills CLI](https://github.com/vercel-labs/skills) installs every skill globally into Claude Code, Codex, and Gemini CLI. Change `-a` to pick agents (`-a "*"` installs to every detected agent). To skip the clone, `npx skills add khasky/agent-skills` installs straight from GitHub.

Update with `git pull` in the clone, or `npx skills update -g` if the CLI copied instead of linking (check `ls -l ~/.agents/skills`: an entry with no link target is a copy). Re-run `skills add` to pick up new skills.

### A skill that shares a name with a built-in command

Since 2.0.0 the skills carry no prefix, and one of them, `code-review`, has the name of a command Claude Code ships. Installed as a plugin nothing collides: the skill is `/agent-skills:code-review` and the built-in `/code-review` stays as it was. The Quick start puts the folder at `~/.claude/skills/code-review`, and Claude Code then runs this skill for `/code-review` in place of its own.

The simplest way round it is the plugin. To keep a standalone install and both commands, leave that one skill out and add it under another name:

```bash
npx skills add ./skills -g -s "*" --exclude code-review -a claude-code -y
npx skills add ./skills -g -s code-review --rename change-review -a claude-code -y
```

The same two commands settle any other agent whose own command has a skill's name.

## Install as a plugin

The plugin installs every skill at once and updates with the repository. Pick the plugin or the Quick start, not both.

| Agent | Install | Update | Uninstall |
|---|---|---|---|
| Claude Code | `/plugin marketplace add khasky/agent-skills`, then `/plugin install agent-skills@khasky` | `/plugin marketplace update khasky`, or auto-update under `/plugin` → Marketplaces | `/plugin uninstall agent-skills@khasky` |
| Codex | `codex plugin marketplace add khasky/agent-skills`, then `codex plugin add agent-skills@khasky` | `codex plugin marketplace upgrade khasky`, then the `add` again | `codex plugin remove agent-skills@khasky` |
| GitHub Copilot CLI | `copilot plugin marketplace add khasky/agent-skills`, then `copilot plugin install agent-skills@khasky` | `copilot plugin update agent-skills` | `copilot plugin uninstall agent-skills` |
| Gemini CLI | `gemini extensions install https://github.com/khasky/agent-skills` (add `--auto-update` to follow the repository) | `gemini extensions update agent-skills` | `gemini extensions uninstall agent-skills` |
| Qwen Code | `qwen extensions install https://github.com/khasky/agent-skills` | `qwen extensions update agent-skills` | `qwen extensions uninstall agent-skills` |
| Kimi Code | `/plugins install https://github.com/khasky/agent-skills`, then `/reload` | the `/plugins` panel, Installed tab, then `/reload` | `/plugins remove agent-skills` |
| Grok Build | `grok plugin install khasky/agent-skills --trust` | `grok plugin update agent-skills` | `grok plugin uninstall agent-skills` |
| Cursor | `git clone https://github.com/khasky/agent-skills ~/.cursor/plugins/local/agent-skills`, then **Developer: Reload Window** | `git pull` in that folder | delete the folder |
| Antigravity CLI | clone the repository, then `agy plugin install <clone>` | `git pull` in the clone, then the `install` again | `agy plugin uninstall agent-skills` |
| Kilo Code CLI | clone the repository, then add its `skills` folder to `~/.config/kilo/kilo.jsonc`: `"skills": { "paths": ["C:/repos/agent-skills/skills"] }` | `git pull` in the clone | remove the path |

Qwen Code prefixes a plugin skill with the extension name: `agent-skills:code-review`. Kimi Code runs one as `/skill:agent-skills:code-review`. CI installs the plugin into Claude Code, Codex, Copilot CLI, Gemini CLI and Qwen Code on every push; the other rows follow each agent's documentation.

Plugin manifests live in `.claude-plugin/`, `.codex-plugin/`, `.grok-plugin/`, `plugin.json` (Agent Plugins 1.0, which Copilot CLI, Cursor and Antigravity read), `gemini-extension.json`, `qwen-extension.json` and `kimi.plugin.json`. Every version is tagged `vX.Y.Z` and published as a [release](https://github.com/khasky/agent-skills/releases); Kimi Code installs the latest one.

## Skills

### Code review

| Skill | What it does |
| --- | --- |
| [code-review](skills/code-review) | Reviews diffs and PRs for correctness, security, and team standards |
| [code-review-feedback](skills/code-review-feedback) | Responds to review feedback: verify before implementing, clarify, push back with reasoning |
| [code-review-jury](skills/code-review-jury) | Second opinion: blind reviewers on different models, a judge that cross-examines them and returns one verdict |

### Code quality and refactoring

| Skill | What it does |
| --- | --- |
| [code-standards](skills/code-standards) | Naming, structure, and patterns for consistent code across a team |
| [code-cleanup](skills/code-cleanup) | Behavior-preserving cleanup of AI-like code noise: comments, dead code, vague names, over-abstraction |
| [dependency-upgrade](skills/dependency-upgrade) | Executes dependency upgrades in risk-classified batches, with changelog-driven majors and verification between steps |

### Testing

| Skill | What it does |
| --- | --- |
| [test-writing](skills/test-writing) | Designs and writes tests that catch real regressions, every test proven able to fail |
| [regression-sweep](skills/regression-sweep) | Read-only verification sweep against a recorded baseline: typecheck, lint, tests, wire contracts, deploy drift |
| [test-gap-audit](skills/test-gap-audit) | Read-only audit of missing, weak, stale or mis-scoped tests, ranked P0–P3, with a worklist for test-writing |

### Design and planning

| Skill | What it does |
| --- | --- |
| [design-doc](skills/design-doc) | Design docs and ADRs: requirements first, real alternatives, a grounded recommendation, non-goals and rollout |
| [api-design](skills/api-design) | Designs or reviews HTTP API shape before code: resources, versioning, pagination, idempotency |
| [plan-simplify](skills/plan-simplify) | Simplifies a written plan against the code it changes: over-engineering, redundant guards, contradictions, as ranked cuts |

### Understanding a codebase

| Skill | What it does |
| --- | --- |
| [code-explainer](skills/code-explainer) | Explains how a codebase works as one illustrated page: purpose, stack, structure, main flow, where to start reading, every claim cited |
| [code-docs](skills/code-docs) | Generates a full technical documentation set along the dependency graph: architecture, per-module and API reference, flows, operations, how-to guides |

### Debugging and reliability

| Skill | What it does |
| --- | --- |
| [bug-fix](skills/bug-fix) | Reproduce → isolate root cause → fix → verify; no random edits |
| [performance-optimize](skills/performance-optimize) | Makes code measurably faster: Amdahl-ranked targets, fast proxy benchmarks checked by rank correlation, every gain confirmed on the full benchmark |
| [root-cause](skills/root-cause) | Root-cause analysis for incidents and process problems with no failing test: 5 Whys, fishbone, PDCA, A3 |
| [error-standards](skills/error-standards) | Consistent error handling, retries, and user-facing messages |
| [logging-standards](skills/logging-standards) | Structured logging, levels, and PII handling |

### Audits

All audits are read-only and end in a SHIP / FIX / BLOCK verdict where they gate a release.

| Skill | What it does |
| --- | --- |
| [architecture-audit](skills/architecture-audit) | Whole-project design: module boundaries, dependency direction, docs-vs-code drift, extensibility |
| [security-audit](skills/security-audit) | Injection, secrets, auth, dependency CVEs, CI/CD exposure, crypto misuse, with CWE-mapped fixes |
| [pentest](skills/pentest) | Authorization-gated penetration test per PTES and OWASP: scoping, recon, exploitation-to-proof, CWE/CVSS findings, retest |
| [leak-audit](skills/leak-audit) | What a public client (extension, app, SPA, CLI) reveals about the private backend; client hardening |
| [accessibility-audit](skills/accessibility-audit) | WCAG checks, each finding carrying its fix |
| [seo-audit](skills/seo-audit) | Crawling, indexing, on-page, structured data, rendering, hreflang, links, visibility to LLMs and agents |
| [performance-audit](skills/performance-audit) | Event loop, backpressure, memory and CPU, timeouts, retries, queues, Core Web Vitals, bundles |
| [database-audit](skills/database-audit) | Schema anti-patterns, query and index fit, integrity, concurrency, migrations, tenancy |
| [privacy-audit](skills/privacy-audit) | What personal data the code holds, where it flows, retention and deletion, consent, exposure |
| [dependency-audit](skills/dependency-audit) | Supply chain: lockfiles, typosquats, install scripts, CVE reachability, licenses |
| [landing-audit](skills/landing-audit) | Landing page conversion structure: primary CTA, form friction, message match, trust elements |
| [claims-audit](skills/claims-audit) | Public claims (site, README, store listing, privacy policy) against the code that decides them, then fixes drift |
| [slop-audit](skills/slop-audit) | AI-slop markers across code, tests, docs and CI, ranked and handed to code-cleanup |

### Git and repository operations

| Skill | What it does |
| --- | --- |
| [git-commit-plan](skills/git-commit-plan) | Plans a codebase as a bisectable commit series, each commit verified to build and test alone in a scratch clone |
| [git-history-reset](skills/git-history-reset) | Wipes a repo's history to a single Initial commit and force-pushes, behind a verified backup, secret scan and confirmation gate |
| [git-author-rewrite](skills/git-author-rewrite) | Rewrites a wrong author/committer identity across commits and force-pushes, behind the same gates |
| [git-history-rebuild](skills/git-history-rebuild) | Replays the same tree as a curated commit series from an approved plan, with a tree-hash proof that nothing was lost |
| [git-history-salvage](skills/git-history-salvage) | Read-only recovery of every commit a repo ever held, force-pushed history included |

### Agent maintenance

| Skill | What it does |
| --- | --- |
| [agents-md-generator](skills/agents-md-generator) | Writes an agent-agnostic `AGENTS.md` from the codebase's real commands, conventions and boundaries, with counted evidence |
| [skills-purge](skills/skills-purge) | Removes installed skills from every agent on the machine behind a keep list, an archive and a confirmation gate |

### Writing and text

| Skill | What it does |
| --- | --- |
| [copywriting](skills/copywriting) | Short product copy: headlines, descriptions, buttons, empty states, error messages, subject lines, CTAs |
| [humanize-en](skills/humanize-en) | Removes signs of AI generation from English text: cliches, filler, sycophancy, fake sources, chatbot markers |
| [document-style](skills/document-style) | Line-edits Markdown into clear, specific, publication-ready prose |
| [grammar-check](skills/grammar-check) | Advisory copy-edit: grammar, logic, and flow issues as suggestions, without rewriting |
| [translate-ru-en](skills/translate-ru-en) | Russian → English translation that preserves structure, formatting, and the author's voice |
| [style-mimic](skills/style-mimic) | Learns a website's writing style into a reusable style guide, then rewrites documents in that voice |

### Content marketing

| Skill | What it does |
| --- | --- |
| [content-voice](skills/content-voice) | Builds a reusable profile of the user's own writing voice from their posts, files, samples or an interview |
| [content-campaign](skills/content-campaign) | Plans a scheduled batch of platform-fit posts about a product, every claim traced to evidence |
| [content-repurpose](skills/content-repurpose) | Turns one text into three posts covering every platform: a long read, a regular and a short post |
| [content-image-adapter](skills/content-image-adapter) | Adapts one image into a horizontal 16:9 and a vertical 9:16 version for social platforms |
| [content-publisher](skills/content-publisher) | Publishes a post batch to the user's own accounts through their live browser, with dedup and scheduling |

## Usage examples

Skills trigger on intent, so plain requests work. Naming a skill makes the choice deterministic:

- "Use **code-review** on the diff against `main`."
- "**bug-fix** for this error: reproduce first, root cause before any fix — [paste logs]."
- "Audit this repo with **leak-audit** before we open-source it."
- "**humanize-en**: remove the AI voice from this draft."

They also chain: implement → **code-cleanup** → **code-review** before merge. Or: **content-campaign** → review the drafts → **content-publisher**.

## Command-only skills

Some skills never start on a matching request and run only when you name them. Each one changes something a wrong guess cannot take back, or costs far more than the request that would have set it off:

- **Rewrites a published history or posts to live accounts**: **git-history-reset**, **git-history-rebuild**, **git-author-rewrite**, **content-publisher**.
- **Deletes, probes or edits widely**: **skills-purge**, **pentest**, **dependency-upgrade**, **code-cleanup**.
- **Long or many-session runs**: **performance-optimize**, **code-review-jury**, **code-docs**, **git-commit-plan**, **content-campaign**, **style-mimic**.

In Claude Code these carry `disable-model-invocation: true`: type `/agent-skills:<skill>` after a plugin install, `/<skill>` after the Quick start. A skill that needs one of them says so and leaves the run to you. The field is Claude Code's, not part of the Agent Skills specification, so an agent that does not read it still matches these skills by description; there the confirmation gates inside each skill are what holds.

`scripts/lint.py` fails when this list and the skills' frontmatter disagree, and when a skill tells the agent to start one of them itself.


## Skill dependencies

Some skills read a reference file that ships with another skill instead of keeping their own copy, so one vocabulary or platform table has one source. The plugin and the Quick start install every skill, and nothing breaks. Installing a single skill (`npx skills add ... -s <name>`) leaves these links dangling: install the skills in its row too.

| Skill | Reads from other skills |
| --- | --- |
| code-cleanup | `architecture-audit/references/design-vocabulary.md`, `humanize-en/references/lexicon.md`, `humanize-en/references/spelling-variants.md` |
| code-standards | `humanize-en/references/lexicon.md` |
| content-campaign | `content-publisher/references/browser-interaction.md`, `humanize-en/references/lexicon.md`, `humanize-en/references/spelling-variants.md` |
| content-image-adapter | `content-campaign/references/platforms.md` |
| content-publisher | `content-campaign/references/platforms.md`, `content-repurpose/references/authored-style.md`, `content-repurpose/references/forms.md` |
| content-repurpose | `content-campaign/references/platforms.md`, `humanize-en/references/lexicon.md`, `humanize-en/references/spelling-variants.md` |
| content-voice | `content-publisher/references/browser-interaction.md` |
| document-style | `humanize-en/references/chatbot-artifacts.md`, `humanize-en/references/domain-*.md`, `humanize-en/references/language-patterns.md`, `humanize-en/references/lexicon.md`, `humanize-en/references/spelling-variants.md`, `humanize-en/references/structural-style-patterns.md` |
| git-commit-plan | `humanize-en/references/lexicon.md` |
| grammar-check | `humanize-en/references/spelling-variants.md` |
| pentest | `security-audit/references/checklists.md` |
| root-cause | `humanize-en/references/domain-postmortems.md` |
| slop-audit | `humanize-en/references/lexicon.md`, `humanize-en/references/spelling-variants.md` |
| style-mimic | `content-publisher/references/browser-interaction.md`, `humanize-en/references/spelling-variants.md` |
| test-writing | `architecture-audit/references/design-vocabulary.md` |
| translate-ru-en | `humanize-en/references/lexicon.md`, `humanize-en/references/spelling-variants.md` |

`scripts/lint.py` fails when this table and the links in the skills disagree.

## Skill format

Each skill follows the [Agent Skills specification](https://agentskills.io/specification):

```text
skills/<skill-name>/
├── SKILL.md          # required: YAML frontmatter (name, description) + instructions
└── references/       # optional: detailed docs the agent loads on demand
```

A skill is Markdown and nothing else: no scripts, templates or fixtures, so nothing here runs the author's code on your machine. The frontmatter `description` tells the agent when to activate; the body loads only on activation, and `references/` only when needed.

Reports share two vocabularies: findings are rated `Critical / High / Medium / Low / Informational`, and release-gating audits end in `SHIP / FIX / BLOCK`, paired with `NOT ASSESSED` for what could not be checked.

## Contributing

One gate, the same locally and in CI:

```bash
python3 scripts/lint.py          # run the gates by hand
python3 scripts/test_lint.py     # prove each gate fails on a broken copy
python3 scripts/install-hooks.py # once per clone: run them before every commit
```

Each skill went through three passes: a survey of public collections and documented practice (kernel patch rules, OWASP, WCAG, PTES, NIST SP 800-115), a distillation that keeps only what changes an agent's output, and rounds of use on real repositories. Skills are self-contained, portable, stack-agnostic, and end with the check that proves the claim.

## Related

- [Silverback](https://github.com/khasky/silverback) — the base, tool-agnostic ruleset every agent imports. Rules keep everyday work in line; skills here handle the jobs you name. Install both.
- [Agent MCP Integrations](https://github.com/khasky/agent-mcp-integrations) — MCP servers that connect agents to browsers, cloud, databases, infra, and domain APIs.
- [Claude Code Token Optimization](https://github.com/khasky/claude-code-token-optimization) — the token-efficiency layer.
- [Claude Code Security Audit](https://github.com/khasky/claude-code-security-audit) — the layered security-audit workflow.

## License

Released under the [MIT license](LICENSE). The [humanize-en](skills/humanize-en) skill adapts material from [humanizer-ru](https://github.com/Vladimir-Human/humanizer-ru) and, for its venue rules, editing-trace tests and evidence ledger, from [sepia](https://github.com/Nanako0129/sepia); [seo-audit](skills/seo-audit) cross-checked its Google-policy detail against [claude-seo](https://github.com/AgriciDaniel/claude-seo), from which it also took the falsifiability line on every recommendation, the fix-ordering rule and the refusal of unsafe fetch targets, and took its collection mechanics from [on-page-seo](https://github.com/AgriciDaniel/on-page-seo); its two-axis verdict follows [claude-seo-ai](https://github.com/Hainrixz/claude-seo-ai) and its evidence-and-confidence contract follows [Agentic-SEO-Skill](https://github.com/Bhanunamikaze/Agentic-SEO-Skill). [agents-md-generator](skills/agents-md-generator) takes its section set and its differences-only nested files from [agentseed](https://github.com/avinshe/agentseed), and its file format from [agents.md](https://agents.md/). [code-explainer](skills/code-explainer) takes its signals-first method, its input forms and its reading-path and open-questions sections from [ExplainThisRepo](https://github.com/calchiwo/ExplainThisRepo). [code-docs](skills/code-docs) takes its dependency-graph method — symbol resolution, topological order, bottom-up summaries — from [AutoDocs](https://github.com/TrySita/AutoDocs).
