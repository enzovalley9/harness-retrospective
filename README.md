# Harness Retrospective

> Turn repeated agent friction into a few high-leverage fixes.

## INIT PROMPT

Copy this prompt into any agentic LLM session that has filesystem access to this repository:

```text
Install the "harness-retrospective" skill from this repository for the agent environment in which you are running.

Read this README and plugins/harness-retrospective/skills/harness-retrospective/SKILL.md first. Treat plugins/harness-retrospective/skills/harness-retrospective as the canonical skill directory. Detect whether the current environment is Claude Code, Codex, or another agent that supports directory-based skills. Prefer the environment's native plugin or marketplace installation command when available. Otherwise, copy or symlink the canonical skill directory into the documented user skill directory, such as ~/.claude/skills/harness-retrospective for Claude Code or ~/.codex/skills/harness-retrospective for Codex.

Before making changes, inspect existing installations and preserve user-owned files. Do not overwrite an existing skill without explicit approval. Do not install unrelated components, commit, push, publish, or edit the skill's behavior. After installation, verify that the installed SKILL.md is readable, that its frontmatter name is "harness-retrospective", and that the agent can discover the skill. Report the exact installation method and destination path. If this environment cannot install directory-based skills, explain the exact limitation and stop.
```

## What it does

Harness Retrospective reviews recent feedback, handoffs, skill usage, memory freshness, and repeated blockers, then proposes at most three evidence-backed improvements for human approval.

## Why it exists

Agent setups tend to grow through anecdotal rules. Without periodic review, memory becomes stale, skills duplicate each other, and the same user correction keeps recurring.

## Capabilities

- Uses a bounded review window and explicit evidence sources.
- Separates repeated patterns from isolated annoyances.
- Distinguishes instruction, retrieval, skill-trigger, tool, planning, and external blockers.
- Reviews instructions, skills, memory, handoffs, verification, and automation.
- Ranks at most three changes by value and maintenance cost.
- Names components that should remain unchanged.

## What it is not

- A cron job.
- Automatic permission to edit the harness.
- A reason to remove rarely used safety controls.
- A requirement to propose changes when the week was clean.

## Workflow

1. Choose the review window and evidence sources.
2. Identify repeated or unusually costly patterns.
3. Diagnose the root cause category.
4. Evaluate current harness components.
5. Propose at most three small, verifiable changes.
6. Wait for explicit approval before implementation.

## Safety model

The retrospective is read-only and deliberately capped. It does not mutate rules, memory, skills, hooks, schedules, or external trackers without approval.

## Repository layout

```text
.
├── .agents/plugins/marketplace.json       # Codex marketplace
├── .claude-plugin/marketplace.json        # Claude Code marketplace
├── plugins/harness-retrospective/
│   ├── .codex-plugin/plugin.json          # Codex plugin
│   ├── .claude-plugin/plugin.json         # Claude Code plugin
│   └── skills/harness-retrospective/
│       ├── SKILL.md                       # shared behavior
│       ├── agents/openai.yaml              # Codex UI metadata
│       ├── evals/evals.json
│       └── assets/                         # when bundled
├── AGENTS.md
├── CONTRIBUTING.md
├── SECURITY.md
├── CHANGELOG.md
└── LICENSE
```

The behavioral source of truth is [SKILL.md](plugins/harness-retrospective/skills/harness-retrospective/SKILL.md). Both Claude Code and Codex load this same file. Codex-specific UI metadata lives in [openai.yaml](plugins/harness-retrospective/skills/harness-retrospective/agents/openai.yaml).

## Bundled resources

- `assets/RETROSPECTIVE.md` - decision-ready review template.

## Local installation in Codex

From this repository:

```bash
codex plugin marketplace add .
codex plugin add harness-retrospective@harness-retrospective
```

To remove it later:

```bash
codex plugin remove harness-retrospective
codex plugin marketplace remove harness-retrospective
```

## Local installation in Claude Code

From this repository:

```bash
claude plugin marketplace add .
claude plugin install harness-retrospective@harness-retrospective
```

To remove it later:

```bash
claude plugin uninstall harness-retrospective@harness-retrospective
claude plugin marketplace remove harness-retrospective
```

Both local marketplace flows use the same canonical `SKILL.md` and do not require a GitHub remote.

## Installation from GitHub

Codex:

```bash
codex plugin marketplace add enzovalley9/harness-retrospective --ref main
codex plugin add harness-retrospective@harness-retrospective
```

Claude Code:

```bash
claude plugin marketplace add enzovalley9/harness-retrospective
claude plugin install harness-retrospective@harness-retrospective
```

Public repository: <https://github.com/enzovalley9/harness-retrospective>

## Manual skill installation

Directory-based agents can use the skill without a marketplace. From the repository root, link it into one or both supported user directories:

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
ln -s "$(pwd)/plugins/harness-retrospective/skills/harness-retrospective" ~/.codex/skills/harness-retrospective
ln -s "$(pwd)/plugins/harness-retrospective/skills/harness-retrospective" ~/.claude/skills/harness-retrospective
```

Install only the path needed by the target agent. Use a copy instead of a symlink if the environment cannot follow links, and inspect any existing destination before replacing it.

## Evaluation

Initial review prompts live in [evals/evals.json](plugins/harness-retrospective/skills/harness-retrospective/evals/evals.json). They cover intended triggers, important safety boundaries, and at least one near-miss or proportionality case.

The eval prompts are included for maintainer review. They have not yet been benchmarked against a baseline, so this draft does not claim an eval score.

## Automated validation

Run the same structural checks used by CI:

```bash
bash scripts/validate.sh
```

The included GitHub Actions workflow validates the Codex and Claude Code marketplace and plugin manifests, shared skill frontmatter, Codex UI metadata, and eval structure, then runs a secret scan.

## Contributing

Before publication or a pull request:

1. Keep examples fictional and organization-neutral.
2. Validate the marketplace JSON and plugin manifest with `jq`.
3. Parse the `SKILL.md` YAML frontmatter.
4. Search for credentials, personal data, private paths, and internal identifiers.
5. Run or review the bundled eval scenarios.
6. Record behavior changes in `CHANGELOG.md`.

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).
