# Plattform-Mapping

`SKILL.md` nutzt Claude-Code-Toolnamen. Auf anderen Plattformen das jeweilige Äquivalent
verwenden.

## Claude Code (Standard)

| SKILL.md | `model:` | Aktion |
|----------|----------|--------|
| Clerk (optional) | `"haiku"` | Faktensammler |
| Debattierende Leicht | `"haiku"` | Advocate / Critic |
| Debattierende Standard | `"sonnet"` | Advocate / Critic |
| Debattierende Maximal | `"opus"` | Advocate / Critic (High Effort) |
| Richter Leicht | `"sonnet"` | Richter-Agent |
| Richter Standard | `"opus"` | inline (falls Opus-Session) sonst Agent |
| Richter Maximal | `"fable"` | **Fable 5** Richter-Agent |
| Parallel-Dispatch | — | mehrere `Agent`-Calls in **einer** Nachricht |

`model: "fable"` adressiert **Fable 5** (`claude-fable-5`) — das stärkste Modell, in der
Maximal-Stufe der Richter. `"opus"` debattiert dort mit High Effort. Ersparnis kommt aus
**isolierten Kontexten** (das Debatten-Reasoning landet nie im Hauptkontext) und in den
unteren Stufen zusätzlich aus **günstigeren Modellen**.

Der Richter läuft **inline**, wenn die Session bereits auf dem Richter-Modell der Stufe ist
(z. B. Standard in Opus-Session); andernfalls als **ein** Richter-Agent.

## Codex

| SKILL.md (Claude Code) | Codex-Äquivalent |
|------------------------|------------------|
| `Agent`-Dispatch | `spawn_agent` |
| Mehrere `Agent`-Calls parallel | Mehrere `spawn_agent`-Calls |
| Agent-Rückgabe abwarten | `wait_agent` |
| Agent-Slot freigeben | `close_agent` |
| Richter = bestes Modell | Hauptsession mit höchstem Reasoning-Effort |

Voraussetzung — in `~/.codex/config.toml`:

```toml
[features]
multi_agent = true
```

**Wichtige Differenz:** Codex-Subagenten laufen i. d. R. auf **demselben Modell** — es gibt
kein „Sonnet für die Debatte, Opus/Fable für das Urteil". Die Stärkestufen mappen auf
**Reasoning-Effort** statt auf Claude-Modelle: Leicht → low, Standard → medium,
Maximal → high. **Fable 5 ist kein Codex-Modell** — in Maximal ist der Richter einfach die
Hauptsession mit höchstem Reasoning-Effort. Die Token-Ersparnis kommt hier allein aus den
**isolierten Kontexten** (nur die Zusammenfassung kehrt in den Hauptkontext zurück).

## Fallback (keine Agent-Unterstützung)

Wenn keine Subagent-Dispatch-Möglichkeit besteht (z. B. einfache Codex-Builds ohne
`multi_agent`, Copilot CLI ohne Task-Tool): Das beste Modell spielt **beide Seiten selbst**
in klar getrennten, beschrifteten Abschnitten durch (erst vollständig Advocate, dann
vollständig Critic, dann Rebuttals), und urteilt anschließend. Der adversariale Nutzen
bleibt erhalten; die Token-Ersparnis entfällt, da alles im selben Kontext passiert. In
diesem Modus die Output-Caps trotzdem einhalten, um den Kontext schlank zu halten.
