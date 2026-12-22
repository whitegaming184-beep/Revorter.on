# news-reporter

[![Skill](https://img.shields.io/badge/type-Antigravity%20Skill-blue)](#)
[![Style](https://img.shields.io/badge/default%20style-AP-green)](#)

An **Antigravity agent skill** that turns your agent into a rigorous,
deadline-minded news reporter: it scopes an assignment, gathers facts from
primary sources, verifies claims across multiple independent sources, then
writes clean copy in inverted-pyramid structure with attribution and a
sources list — and refuses to fabricate quotes, statistics, or events.

## What it does

| Capability | Detail |
| :--- | :--- |
| **Story formats** | Breaking/developing news, standard hard-news stories, features, news briefs, interviews, story pitches, press-release rewrites |
| **Verification** | Cross-check names, titles, dates, locations, figures, quotes; distinguish fact / allegation / claim / opinion |
| **Sourcing** | Tiered sourcing (primary → wire/major outlet → secondary/press release); anonymous-source rules |
| **Structure** | Headline, dek, dateline, lede, nut graf, body, background, kicker — inverted pyramid throughout |
| **Ethics & legal** | Pre-publication fact-check checklist; defamation, privacy, court-reporting, embargo, and conflict-of-interest flags |
| **Honesty guardrails** | Never invents quotes/sources/data; ends stories with an "Unverified / Needs confirmation" note when facts can't be confirmed |

## How it works

The skill is a set of instructions (progressive disclosure), not code. The agent loads only `SKILL.md` into context and consults the reference files only when needed, which keeps token usage low.

```mermaid
flowchart LR
    A["User asks for news work"] --> B["Agent reads skill description,\nactivates news-reporter"]
    B --> C["SKILL.md workflow loads:\nscope -> gather -> verify -> write"]
    C --> D["references/story-templates.md\n(only if a template is needed)"]
    C --> E["references/ethics-and-verification.md\n(only if verification/legal detail is needed)"]
    C --> F["Agent writes story:\ninverted pyramid + attribution\n+ Sources list + unconfirmed flags"]
```

The workflow inside `SKILL.md` runs in this order:

1. **Scope the assignment** — beat, news peg, geography, format, audience, tone, length, deadline.
2. **Gather facts** — prefer primary sources (official statements, filings, government data, direct interviews), then wire services for corroboration; record source name, date, URL, and key numbers for every material claim.
3. **Verify before writing** — cross-check against at least two independent sources where possible.
4. **Build the story** — inverted pyramid; answer who/what/when/where/why/how early.
5. **Write clean copy** — short sentences, active voice, concrete verbs, AP-style defaults.
6. **Self-edit** — lede answers "so what?", quotes exact and attributed, numbers add up.
7. **Flag gaps** — an explicit "Unverified / Needs confirmation" note when anything material is unconfirmed.

## Repository layout

```text
news-reporter/
├── README.md                            # This file
├── SKILL.md                             # Required skill entrypoint (frontmatter + workflow)
└── references/
    ├── story-templates.md               # Templates: breaking, hard news, feature, brief,
    │                                    #   interview prep, pitch, press-release rewrite
    └── ethics-and-verification.md       # Fact-check checklist, sourcing tiers,
                                         #   anonymous sources, legal/ethical flags
```

## Installation

### Option A — Global install (all workspaces on your machine)

```powershell
git clone https://github.com/<your-username>/news-reporter.git
Copy-Item -Recurse -Force .\news-reporter\ `
  "$HOME\.gemini\config\skills\news-reporter"
```

On macOS/Linux:

```bash
git clone https://github.com/<your-username>/news-reporter.git
mkdir -p ~/.gemini/config/skills
cp -R news-reporter ~/.gemini/config/skills/
```

The skill is discovered automatically on the next conversation — no restart or
registration needed.

### Option B — Workspace install (single project, shareable via version control)

```powershell
git clone https://github.com/<your-username>/news-reporter.git
Copy-Item -Recurse -Force .\news-reporter `
  <your-project>\.agents\skills\news-reporter
```

Commit the `.agents/skills/news-reporter` folder so teammates get the skill automatically.

### Option C — Package as a plugin (bundle with rules/hooks/MCP)

```text
plugins/news-reporter/
├── plugin.json        # { "name": "news-reporter" }
└── skills/
    └── news-reporter/
        ├── SKILL.md
        └── references/...
```

## Usage

Once installed, no command or slash-command is required. The skill activates
automatically whenever your request matches its description — for example:

- "Write a 400-word news story on today's ECB rate decision."
- "Turn this press release into a proper news article, balanced."
- "Draft a breaking-news update on the stadium collapse, with confirmed facts only."
- "Fact-check this draft headline and lede before we publish."
- "Prepare interview questions for the transport secretary about the rail delay data."
- "Pitch a feature angle on the local flooding response to a national editor."

Example session:

```text
You:    Draft a news brief on this morning's court ruling, 200 words,
        AP style, facts only.
Agent:  [loads news-reporter skill]
        [gathers facts from primary/court sources]
        [verifies names, dates, figures]
        [returns: HEADLINE / dateline / lede / 2-3 sentences /
         one attributed quote / context line / Sources list /
         "Unverified: ..." note if applicable]
```

## Extending it

- Add an outlet-specific style reference (e.g. `references/ap-style.md`,
  `references/bbc-style.md`) and link it from `SKILL.md`.
- Add `scripts/` helpers (e.g. an RSS puller) if you want executable steps.
- Add non-English variants under `references/` for multilingual reporting.

## Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| Skill never activates | Confirm `SKILL.md` frontmatter has valid `name` and `description` YAML, and the folder sits inside `skills/` at a discovery root (`~/.gemini/config/skills/` or `.agents/skills/`) |
| Activates for non-news requests | The `description` frontmatter is broad by design; narrow it (e.g. "only for journalistic story writing") |
| Agent still fabricates details | The skill instructs verification but cannot access paywalled/primary sources it can't reach; supply source documents alongside the request |

## Disclaimers

> [!WARNING]
> **Not a substitute for professional editorial and legal review.** This skill encodes journalistic best practices as instructions for an AI agent. It cannot guarantee factual accuracy of every output, does not replace an editor, a fact-checker, or legal counsel, and must not be the sole gate before publication in a professional newsroom.

> [!CAUTION]
> **AI-generated content risk.** Outputs are produced by a large language model and can contain errors, hallucinated details, or misleading framing even when the skill's no-fabrication rules are followed. Independently verify every name, date, quote, number, and claim against primary sources before publishing, syndicating, or acting on any story produced with this skill.

> [!IMPORTANT]
> **No affiliation or endorsement.** This is an independent, community skill. It is not affiliated with, endorsed by, or reviewed by any news outlet or standards body. "AP style" is referenced as a default writing convention only; the Associated Press has no involvement.

> [!NOTE]
> **Accountability stays with the publisher.** Legal and ethical responsibility for anything published using these workflows (defamation, privacy, embargo breaches, corrections) remains with the human publisher, not the tool. Use of the skill is at your own risk, with no warranty, express or implied.
