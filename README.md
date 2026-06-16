# ⚖️ Ultimate Decider Council

An adversarial decision-making council as a skill for **Claude Code** and **Codex** —
modeled on a courtroom trial. When you hit a real feature/architecture fork, an
**Advocate (pro side)** and a **Critic (con side)** argue it out in cheap, isolated agent
contexts; the **strongest model** then rules as the **Judge** and delivers a clear verdict
plus a strategy recommendation.

> **Motto:** Two sides argue, the best model decides — token-efficient.

## Why

When planning new features there are often real forks ("X or Y?", "is Z worth it?") where a
single model pass judges too one-sidedly. The Council forces an honest pro/con debate before
deciding — and keeps the main context lean, because the debate runs in separate agents and
only the distilled arguments reach the Judge.

## How it works (5 phases)

| Phase | Who | What |
|-------|-----|------|
| 0 · Pick strength | — | Derive the strength tier from the invocation (default: Standard) |
| 1 · Frame the case | Judge (inline) | Question → clear options + core trade-off; optional Clerk gathers facts |
| 2 · Opening | Advocate + Critic (parallel) | One concise plea each (hard token caps) |
| 3 · Rebuttal | Advocate + Critic (parallel) | One round of replies to the other side |
| 4 · Verdict | Judge | Verdict + strategy recommendation + "keep an eye on" |
| 5 · Handoff | — | Optional: verdict feeds into a plan / brainstorming |

## Strength tiers

| Tier | Trigger | Debaters | Judge | Rounds |
|------|---------|----------|-------|--------|
| ⚡ **Light** | `/council quick` | Haiku · Low | Sonnet · High | opening only |
| ⚖️ **Standard** | `/council` | Sonnet · Medium | Opus · High | + 1 rebuttal |
| 🏛️ **Maximum** | `/council deep` | **Opus · High** | **Fable 5 · High** | + 1 rebuttal (2nd on real disagreement) |

The Judge is always the strongest model of the chosen tier. It runs **inline** when the
session is already on that model, otherwise as a single isolated Judge agent.

## Token savings

- Debaters run in **isolated agent contexts** → their reasoning never enters the main context.
- The Judge consumes only ~4 × a few hundred tokens of distilled arguments instead of raw files.
- **Strict output caps** in every agent prompt + **parallel dispatch** (saves wall-clock time).

## Auto-offer during planning (opt-in)

When the model hits a real, consequential decision fork while planning/brainstorming, it
**offers the Council on its own** — asking once, with a tier choice. Say "direct" and it
proceeds normally. The always-on trigger line for this belongs in your global `CLAUDE.md`
(see Installation).

## Installation

### Claude Code

```bash
git clone https://github.com/Sophey3dx/ultimate-decider-council.git \
  ~/.claude/skills/ultimate-decider-council
```

To wire up the `/council` trigger and the auto-offer, add this to your global
`~/.claude/CLAUDE.md`:

```markdown
# ultimate-decider-council
- **ultimate-decider-council** (`~/.claude/skills/ultimate-decider-council/SKILL.md`) - adversarial decision council, token-efficient, strength tiers Light/Standard/Maximum. Trigger: `/council` (optional `/council quick` | `/council deep`)
When the user types `/council`, invoke the Skill tool with `skill: "ultimate-decider-council"` before doing anything else.
- **Auto-offer during planning:** On a real, consequential decision fork, offer ONCE to convene the Council (with a tier choice). If the user says "direct"/"no", proceed normally. Not for one-line fixes or pure Q&A.
```

### Codex

```bash
git clone https://github.com/Sophey3dx/ultimate-decider-council.git \
  ~/.codex/skills/ultimate-decider-council   # or your Codex skill path
```

Enable subagent dispatch in `~/.codex/config.toml`:

```toml
[features]
multi_agent = true
```

On Codex the strength tiers map to reasoning effort (Light→low, Standard→medium,
Maximum→high); Fable 5 is not available there — the Judge is just the main session at the
highest effort. Details in [`references/platform-mapping.md`](references/platform-mapping.md).

## Usage

```
/council Monolith or microservices for our new backend?
/council deep Should we build our own auth or use a managed provider?
/council quick Tabs or spaces in the new module?
```

> Note: the skill instructions (`SKILL.md`) are written in German, but the protocol works
> independent of language — invoke it in any language you like.

## Files

```
SKILL.md                       # Protocol, strength tiers, auto-intercept, trigger discipline
references/role-prompts.md     # Prompt templates: Clerk / Advocate / Critic / Rebuttal / Judge
references/platform-mapping.md # Claude Code ↔ Codex tool mapping + fallback
```

## License

MIT — see [LICENSE](LICENSE).
