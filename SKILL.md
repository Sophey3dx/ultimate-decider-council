---
name: ultimate-decider-council
description: >
  Ultimate Decider Council — ein adversariales Entscheidungsgremium nach dem
  Muster eines Gerichtsverfahrens. Bei echten Feature-/Architektur-Gabeln streiten
  eine Pro-Seite (Advocate) und eine Contra-Seite (Critic) in günstigen, isolierten
  Agenten-Kontexten; das beste Modell urteilt als Richter und liefert Verdict +
  Strategie-Empfehlung. Token-sparend: nur die destillierten Argumente erreichen
  den Richter. Drei Stärkestufen (Leicht / Standard / Maximal); Maximal nutzt
  Fable 5 als Richter und Opus High als Debattierende. Trigger: /council
  (optional /council quick | deep). Bietet sich AUCH in der Planungsphase neuer
  Features von selbst an, wenn eine Entscheidung mit Tragweite zwischen mehreren
  ernsthaften Optionen ansteht („sollen wir X oder Y?", „lohnt sich Feature Z?",
  Architektur-Tradeoffs) — fragt dann, ob das Council tagen soll.
  NICHT für Einzeiler-Fixes, reines Q&A oder Aufgaben ohne echte Entscheidungsgabel.
---

# Ultimate Decider Council

**Zwei Seiten streiten, das beste Modell entscheidet — günstig.**

Eine Pro-Seite und eine Contra-Seite debattieren wie vor Gericht. Die Debatte läuft
in **separaten, isolierten Agenten-Kontexten**, damit ihr langes Argumentieren nie den
Hauptkontext flutet. Der **Richter** (das stärkste Modell der gewählten Stärkestufe — in
Maximal **Fable 5**) liest nur die destillierten Plädoyers und fällt das Urteil. Das ist
die Token-Ersparnis. Drei **Stärkestufen** (Leicht / Standard / Maximal) regeln, wie stark
die Modelle und wie gründlich das Verfahren ist (siehe unten).

Dies ist die adversariale Schwester von [`ccpm`](../ccpm/SKILL.md): billige Agenten
arbeiten, bestes Modell entscheidet.

---

## 🛑 Auto-Intercept (Planungsphase)

Das Council muss nicht explizit gerufen werden. **Wenn du beim Planen eines Features
(Brainstorming, `EnterPlanMode`, Architektur-Diskussion) auf eine echte Entscheidungs-
gabel mit Tragweite stößt — zwei oder mehr ernsthaft vertretbare Optionen, schwer zu
revidieren — biete das Council von selbst an**, bevor du dich auf eine Seite festlegst:

> ⚖️ **Council-Angebot:** Hier gibt es eine echte Gabel (*<Option A> vs. <Option B>*).
> Soll das Ultimate Decider Council tagen? Stärke: **Leicht** (schnell) · **Standard** (empfohlen) · **Maximal** (Fable 5 als Richter, Opus zum Diskutieren).
> Oder ich entscheide direkt — dann sag „direkt".

- **Einmal fragen, dann respektieren.** Sagt der Nutzer „direkt" / „nein", normal weitermachen, in dieser Planung nicht erneut fragen.
- **Nur bei echter Gabel.** Kein Angebot bei offensichtlichen Entscheidungen, Einzeiler-Fixes oder reinem Q&A (siehe „Wann NICHT einberufen").
- **Default-Stärke Standard**, wenn der Nutzer zustimmt ohne Stufe zu nennen.

Die always-on-Trigger-Zeile dafür steht in der globalen `CLAUDE.md`, damit das Angebot
auch ohne expliziten `/council`-Aufruf greift.

---

## Das Verfahren (5 Phasen)

Lege beim Start eine TodoWrite-Liste mit diesen Phasen an und arbeite sie ab.

### Phase 0 — Stärke wählen

Lies das Trigger-Argument: `quick` → Leicht, `deep` → Maximal, sonst **Standard**. Beim
Auto-Intercept nennt der Nutzer die Stufe (oder du nimmst Standard). Die gewählte Stufe
bestimmt Modelle und Rundenzahl (siehe „Stärkestufen" unten). Nenne die gewählte Stufe kurz.

### Phase 1 — Falldefinition (Richter, inline)

Das beste Modell formt die offene Frage in eine **klare Entscheidung**:

- Welche **Optionen** stehen zur Wahl? (A vs. B, oder „X tun: ja/nein")
- Was sind die **Erfolgskriterien** und **Rahmenbedingungen**?
- Was ist der **Kern-Tradeoff**?

Schreibe das als kurzen „Case Brief" (≤ 8 Zeilen) auf, bevor du dispatcht. Beide Seiten
debattieren später genau diese Optionen — keine verschwommene Frage.

**Optionaler Clerk-Schritt:** Wenn die Seiten Code-/Faktenkontext brauchen, um aus der
Realität statt aus Vermutungen zu argumentieren, dispatche **einen** Clerk-Agenten
(Haiku, Low) der knappe Fakten sammelt (relevante Dateien, Constraints, Ist-Zustand).
Nur einsetzen, wenn nötig — das kostet Tokens. Sein Ergebnis fließt in beide Plädoyer-Prompts.

### Phase 2 — Eröffnungsplädoyers (parallel, Debattierenden-Modell der Stufe)

Dispatche **in einer Nachricht** zwei Agenten parallel — Modell gemäß gewählter Stufe
(Leicht → Haiku, Standard → Sonnet, Maximal → Opus High):

- **Advocate** — argumentiert FÜR den Vorschlag: Nutzen, Chancen, warum es der richtige Zug ist.
- **Critic** — argumentiert DAGEGEN: Risiken, Kosten, Failure-Modes, einfachere Alternativen.

Prompts aus [`references/role-prompts.md`](references/role-prompts.md). **Harte Token-Caps**
im Prompt (≤ 6 Punkte, ≤ 150 Wörter pro Seite). Jeder gibt nur sein strukturiertes
Statement zurück — keine Rohdateien, kein Roh-Reasoning.

### Phase 3 — Rebuttal-Runde (parallel, Debattierenden-Modell der Stufe)

**Stufe Leicht überspringt diese Phase** und geht direkt zum Urteil. Sonst: Dispatche
erneut beide Seiten parallel. Jede bekommt das **Eröffnungsstatement der Gegenseite** und
schreibt **eine** Erwiderung, die nur deren stärkste Punkte adressiert (≤ 4 Punkte,
≤ 100 Wörter). Eine Runde — bei **Maximal** und echtem, ungelöstem Dissens ist eine
**zweite** Rebuttal-Runde erlaubt, sonst nicht.

### Phase 4 — Urteil (Richter, Opus, inline)

Der Richter liest **nur** die vier destillierten Statements (Eröffnung + Rebuttal je Seite),
nie Rohdateien oder Roh-Debatte. Er liefert:

1. **Verdict** — die gewählte Option mit Begründung (welche Argumente den Ausschlag gaben).
2. **Strategie-Empfehlung** — empfohlene Vorgehensweise / nächste Schritte.
3. **Im Auge behalten** — die 2–3 stärksten Gegenargumente, die trotz Urteil gelten.

Wenn die Entscheidung knapp ist, sag das ehrlich und nenne, was sie kippen würde.

### Phase 5 — Übergabe (optional)

Das Urteil kann direkt in einen Plan (`ExitPlanMode` / [`ccpm`](../ccpm/SKILL.md)) oder
die Brainstorming-Phase einfließen. Standard: eigenständige Ausgabe.

---

## Stärkestufen

Beim Aufruf wird eine **Stärke** gewählt (Default: Standard). Sie bündelt Modelle, Effort
und Rundenzahl. Je höher die Stufe, desto stärker die Modelle und desto gründlicher das
Verfahren — und desto teurer.

| Stufe | Trigger | Debattierende (Advocate/Critic) | Richter | Runden |
|-------|---------|-------------------------------|---------|--------|
| ⚡ **Leicht** | `/council quick` | Haiku 4.5 · Low | Sonnet 4.6 · High | nur Eröffnung (kein Rebuttal) |
| ⚖️ **Standard** | `/council` (Default) | Sonnet 4.6 · Medium | Opus · High | Eröffnung + 1 Rebuttal |
| 🏛️ **Maximal** | `/council deep` | **Opus · High** | **Fable 5 · High** | Eröffnung + 1 Rebuttal (bei echtem Dissens: 2. Runde) |

Clerk (optional) läuft auf jeder Stufe als **Haiku 4.5 · Low**.

**Modell-Zuordnung beim Dispatch** (`Agent`-Tool, `model`-Parameter):

| Modell | `model:` | Rolle |
|--------|----------|-------|
| Haiku 4.5 | `"haiku"` | Clerk; Debattierende in Leicht |
| Sonnet 4.6 | `"sonnet"` | Debattierende in Standard; Richter in Leicht |
| Opus | `"opus"` | Debattierende in Maximal; Richter in Standard |
| Fable 5 | `"fable"` | Richter in Maximal |

**So läuft der Richter:**
- **Wenn die Session bereits auf dem Richter-Modell der Stufe läuft** → Urteil **inline**
  (kein Agent, spart einen Dispatch). Beispiel: Standard-Stufe in einer Opus-Session.
- **Sonst** → **ein** Richter-Agent mit dem Stufen-Modell dispatchen, der nur die vier
  destillierten Statements bekommt und das Urteil zurückgibt. Beispiel: Maximal-Stufe →
  Richter-Agent `model: "fable"`; Leicht → Richter-Agent `model: "sonnet"`.

**Effort im Prompt:** Medium → „Arbeite das sorgfältig durch."; High → „Erwäge mehrere
Ansätze, denke Edge-Cases durch, bevor du entscheidest."

Der Richter ist **immer** das stärkste Modell der gewählten Stufe — nicht verhandelbar.
Plattform-Mapping (Codex, Fable-Verfügbarkeit) siehe
[`references/platform-mapping.md`](references/platform-mapping.md).

---

## Token-Spar-Mechanik (das Herzstück)

- Debattierende laufen in **isolierten Agenten-Kontexten** → ihr Reasoning landet nie bei dir.
- Der Richter konsumiert nur ~4 × wenige hundert Tokens destillierter Argumente.
- **Strikte Output-Caps** in jedem Agenten-Prompt.
- **Parallel-Dispatch** (Advocate + Critic gleichzeitig) spart Wall-Clock-Zeit.

---

## Wann NICHT einberufen

Triggerdisziplin (analog `ccpm`). Das Gremium kostet 4 Agenten — nur bei Entscheidungen
mit echter Tragweite einberufen:

| Einberufen | NICHT einberufen |
|------------|------------------|
| „Sollen wir X oder Y?" mit echtem Tradeoff | Einzeiler-Fix, Typo, Rename |
| „Lohnt sich Feature Z?" | Reines Q&A / „wie funktioniert X?" |
| Architektur-Gabel, schwer zu revidieren | Offensichtliche Entscheidung ohne Gegenseite |
| Umstrittene Vorgehensweise im Planungs-Phase | Aufgabe ohne Alternativen |

**Sanity-Check:** Gäbe es vor Gericht überhaupt zwei vertretbare Seiten? Wenn nein, antworte
normal — kein Gremium.
