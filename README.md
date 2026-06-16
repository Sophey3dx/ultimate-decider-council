# ⚖️ Ultimate Decider Council

Ein adversariales Entscheidungs-Gremium als Skill für **Claude Code** und **Codex** — nach
dem Muster eines Gerichtsverfahrens. Bei echten Feature-/Architektur-Gabeln streiten eine
**Pro-Seite (Advocate)** und eine **Contra-Seite (Critic)** in günstigen, isolierten
Agenten-Kontexten; das **stärkste Modell** urteilt als **Richter** und liefert ein klares
Verdict + Strategie-Empfehlung.

> **Leitsatz:** Zwei Seiten streiten, das beste Modell entscheidet — token-sparend.

## Warum

Beim Planen neuer Features gibt es oft echte Gabeln („X oder Y?", „lohnt sich Z?"), bei
denen ein einzelner Modell-Durchlauf zu einseitig urteilt. Das Council erzwingt eine
ehrliche Pro/Contra-Debatte, bevor entschieden wird — und hält dabei den Hauptkontext
schlank, weil die Debatte in separaten Agenten läuft und nur die destillierten Argumente
beim Richter ankommen.

## Funktionsweise (5 Phasen)

| Phase | Wer | Was |
|-------|-----|-----|
| 0 · Stärke wählen | — | Stärkestufe aus dem Aufruf ableiten (Default: Standard) |
| 1 · Falldefinition | Richter (inline) | Frage → klare Optionen + Kern-Tradeoff; optionaler Clerk sammelt Fakten |
| 2 · Eröffnung | Advocate + Critic (parallel) | Je ein knappes Plädoyer (harte Token-Caps) |
| 3 · Rebuttal | Advocate + Critic (parallel) | Eine Erwiderungsrunde auf die Gegenseite |
| 4 · Urteil | Richter | Verdict + Strategie-Empfehlung + „im Auge behalten" |
| 5 · Übergabe | — | Optional: Urteil fließt in Plan / Brainstorming |

## Stärkestufen

| Stufe | Trigger | Debattierende | Richter | Runden |
|-------|---------|--------------|---------|--------|
| ⚡ **Leicht** | `/council quick` | Haiku · Low | Sonnet · High | nur Eröffnung |
| ⚖️ **Standard** | `/council` | Sonnet · Medium | Opus · High | + 1 Rebuttal |
| 🏛️ **Maximal** | `/council deep` | **Opus · High** | **Fable 5 · High** | + 1 Rebuttal (bei Dissens: 2.) |

Der Richter ist immer das stärkste Modell der gewählten Stufe. Er läuft **inline**, wenn die
Session bereits auf diesem Modell ist, sonst als ein isolierter Richter-Agent.

## Token-Ersparnis

- Debattierende laufen in **isolierten Agenten-Kontexten** → ihr Reasoning landet nie im Hauptkontext.
- Der Richter konsumiert nur ~4 × wenige hundert Tokens destillierter Argumente statt Rohdateien.
- **Strikte Output-Caps** in jedem Agenten-Prompt + **Parallel-Dispatch** (spart Zeit).

## Auto-Angebot in Planungsphasen (opt-in)

Stößt das Modell beim Planen/Brainstorming auf eine echte Entscheidungsgabel mit Tragweite,
**bietet es das Council von selbst an** — fragt einmal mit Stufenauswahl. Sagt man „direkt",
geht es normal weiter. Die always-on-Trigger-Zeile dafür gehört in die globale `CLAUDE.md`
(siehe Installation).

## Installation

### Claude Code

```bash
git clone https://github.com/Sophey3dx/ultimate-decider-council.git \
  ~/.claude/skills/ultimate-decider-council
```

Damit der `/council`-Trigger und das Auto-Angebot greifen, in die globale `~/.claude/CLAUDE.md`:

```markdown
# ultimate-decider-council
- **ultimate-decider-council** (`~/.claude/skills/ultimate-decider-council/SKILL.md`) - adversariales Entscheidungsgremium, token-sparend, Stärkestufen Leicht/Standard/Maximal. Trigger: `/council` (optional `/council quick` | `/council deep`)
When the user types `/council`, invoke the Skill tool with `skill: "ultimate-decider-council"` before doing anything else.
- **Auto-Angebot in Planungsphasen:** Bei einer echten Entscheidungsgabel mit Tragweite EINMAL anbieten, das Council tagen zu lassen (mit Stufenauswahl). Sagt der Nutzer „direkt"/„nein", normal weitermachen. Nicht bei Einzeiler-Fixes oder reinem Q&A.
```

### Codex

```bash
git clone https://github.com/Sophey3dx/ultimate-decider-council.git \
  ~/.codex/skills/ultimate-decider-council   # oder dein Codex-Skill-Pfad
```

Subagent-Dispatch in `~/.codex/config.toml` aktivieren:

```toml
[features]
multi_agent = true
```

Auf Codex mappen die Stärkestufen auf Reasoning-Effort (Leicht→low, Standard→medium,
Maximal→high); Fable 5 ist dort nicht verfügbar — der Richter ist die Hauptsession mit
höchstem Effort. Details in [`references/platform-mapping.md`](references/platform-mapping.md).

## Verwendung

```
/council Monolith oder Microservices für unser neues Backend?
/council deep Sollen wir auf eine eigene Auth-Lösung oder einen Managed-Provider setzen?
/council quick Tabs oder Spaces im neuen Modul?
```

## Dateien

```
SKILL.md                       # Protokoll, Stärkestufen, Auto-Intercept, Triggerdisziplin
references/role-prompts.md     # Prompt-Vorlagen: Clerk / Advocate / Critic / Rebuttal / Richter
references/platform-mapping.md # Claude Code ↔ Codex Tool-Mapping + Fallback
```

## Lizenz

MIT — siehe [LICENSE](LICENSE).
