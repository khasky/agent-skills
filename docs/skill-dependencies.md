# Skill dependencies

Some skills read a reference file that ships with another skill instead of keeping their own copy, so one vocabulary or platform table has one source. The plugin and the full manual install bring every skill, and nothing breaks. Installing a single skill (`npx skills add ... -s <name>`) leaves these links dangling: install the skills in its row too.

| Skill | Reads from other skills |
| --- | --- |
| code-cleanup | `architecture-audit/references/design-vocabulary.md`, `humanize-en/references/lexicon.md`, `humanize-en/references/spelling-variants.md` |
| code-standards | `humanize-en/references/lexicon.md` |
| content-campaign-plan | `content-publish/references/browser-interaction.md`, `humanize-en/references/lexicon.md`, `humanize-en/references/spelling-variants.md` |
| content-image-adapt | `content-campaign-plan/references/platforms.md` |
| content-image-create | `content-campaign-plan/references/platforms.md` |
| content-publish | `content-campaign-plan/references/platforms.md`, `content-repurpose/references/authored-style.md`, `content-repurpose/references/forms.md` |
| content-repurpose | `content-campaign-plan/references/platforms.md`, `humanize-en/references/lexicon.md`, `humanize-en/references/spelling-variants.md` |
| content-video-create | `content-image-create/references/visual-rules.md`, `content-image-create/references/scene-3d.md` |
| content-voice-learn | `content-publish/references/browser-interaction.md` |
| document-edit | `humanize-en/references/chatbot-artifacts.md`, `humanize-en/references/domain-*.md`, `humanize-en/references/language-patterns.md`, `humanize-en/references/lexicon.md`, `humanize-en/references/spelling-variants.md`, `humanize-en/references/structural-style-patterns.md` |
| git-commit-plan | `humanize-en/references/lexicon.md` |
| grammar-check | `humanize-en/references/spelling-variants.md` |
| pentest | `security-audit/references/checklists.md` |
| root-cause-analyze | `humanize-en/references/domain-postmortems.md` |
| slop-audit | `humanize-en/references/lexicon.md`, `humanize-en/references/spelling-variants.md` |
| social-warmup | `content-publish/references/platform-posting.md` |
| style-mimic | `content-publish/references/browser-interaction.md`, `humanize-en/references/spelling-variants.md` |
| test-write | `architecture-audit/references/design-vocabulary.md` |
| translate-ru-en | `humanize-en/references/lexicon.md`, `humanize-en/references/spelling-variants.md` |

`scripts/lint.py` fails when this table and the links in the skills disagree.
