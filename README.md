# UX Research OS

Ein strukturiertes Betriebssystem für KI-gestützten UX-Research — aufgebaut für Solo-Researcher.

---

## Was ist das?

UX Research OS ist eine Sammlung von Methoden-Files, Artefakt-Templates und KI-Skills, die den UX-Research-Prozess vom Problem Statement bis zur Synthese strukturieren. Es verbindet zwei methodische Grundlagen — Lean UX (Gothelf/Seiden) und das CUXD-Prozessmodell (Steimle, Wallach) — in einer einheitlichen, KI-lesbaren Dateistruktur.

Das OS ist kein Framework das man vollständig anwenden muss. Es ist ein Werkzeugkasten: man nimmt was man braucht und lässt weg was nicht passt.

---

## Für wen ist es?

**Primär: Solo UX Researcher**

Die meisten UX-Prozessmodelle gehen von einem Team aus — Stakeholder-Workshops, Synthese-Workshops, Review-Runden. Die Realität für viele UX-Praktizierende, insbesondere in kleinen Organisationen oder im Freelance-Kontext, sieht anders aus: eine Person trägt den gesamten Research-Prozess.

Das bringt spezifische Herausforderungen:
- Kein Team für kollaborative Workshops — Synthesis passiert alleine
- Erhöhtes Risiko für Confirmation Bias — niemand hinterfragt die eigenen Annahmen
- Kein internes Methodenwissen — man muss sich Terminologie und Struktur selbst erarbeiten

Dieses OS adressiert genau diese Lücken. KI übernimmt Rollen die sonst das Team übernehmen würde: als Methoden-Sparring, als strukturierter Gegenpol bei der Synthese, und als Hüter der methodischen Sauberkeit.

**Sekundär: Teams die KI in UX-Research einsetzen wollen**

Die File-Struktur ist so aufgebaut, dass sie auch im Team-Kontext funktioniert — als gemeinsame Wissensbasis und als strukturierter Input für KI-gestützte Synthese.

---

## Warum dieses OS?

### Das Problem mit Ad-hoc KI-Nutzung im UX-Research

KI-Tools werden heute im UX-Research oft ad hoc eingesetzt — man fragt, bekommt eine Antwort, fragt weiter. Das funktioniert, hat aber strukturelle Schwächen:

**Kein Gedächtnis über Sessions hinaus.** KI-Modelle haben keinen persistenten Kontext. Wer heute Annahmen formuliert und morgen Forschungsfragen ableitet, muss den Kontext jedes Mal neu aufbauen — oder verliert die Verbindung zwischen den Artefakten.

**Keine Traceability.** Welche Forschungsfrage adressiert welche Annahme? Welche Observation bestätigt oder widerlegt welche Hypothese? Ohne strukturierte Daten ist diese Verbindung nur im Kopf des Researchers — nicht im System.

**KI als Problemlöser statt als Methoden-Partner.** Ohne methodischen Rahmen tendiert KI dazu, direkt Lösungen vorzuschlagen statt den Prozess zu stützen. Das ist im Explore-Modus nützlich, im Understand-Modus schädlich.

### Die Lösung: strukturierte Daten als gemeinsame Sprache

Wenn Persona, Annahmen, Forschungsfragen und Observations in strukturierten, referenzierbaren Files liegen, kann KI:
- Verbindungen zwischen Artefakten explizit machen
- Lücken in der Annahmen-Abdeckung erkennen
- Observations automatisch gegen Annahmen abgleichen
- Canvas-Anpassungen aus Synthese-Ergebnissen vorschlagen

Das ist der Unterschied zwischen KI als Gesprächspartner und KI als integriertem Forschungsassistenten.

### Grundregel: Confirmation Bias aktiv gegensteuern

Das grösste methodische Risiko für Solo-Researcher ist Confirmation Bias — die Tendenz, Bestätigungen stärker zu gewichten als Widerlegungen. Im CLAUDE.md ist das als explizite Grundregel hinterlegt: KI ist instruiert, bei der Synthese Widerlegungen gleich stark zu gewichten wie Bestätigungen. Das ist kein Selbstläufer — es muss strukturell erzwungen werden.

---

## Methodologische Grundlage

Das OS stützt sich auf zwei komplementäre Modelle:

### Lean UX (Gothelf/Seiden, 3. Auflage)
- Lean UX Canvas als zentrales Hypothesen-Artefakt
- Annahmen entsprechen den "granularen Hypothesen" nach Gothelf
- Problem Statement → Hypothese → Annahmen als klare Hierarchie
- Iterativer Canvas: V1 vor Research, V2 nach Synthese mit Delta-Dokumentation

### CUXD-Prozessmodell (Steimle, Wallach)
- Understand → Explore als Grundstruktur
- Dieses OS fokussiert auf Understand (Scoping bis Synthese)
- Unterscheidung interne Forschung (Stakeholder/Annahmen) vs. externe Forschung (User Research)
- Beobachtung → Insight → Opportunity Area als Synthese-Kette

**Wichtige Ergänzung für Solo-Researcher:** Dort wo das CUXD-Modell kollaborative Workshops vorsieht (Annahmen-Workshop, Synthese-Workshop), übernimmt in diesem OS die KI-gestützte Analyse mit strukturierten Daten eine vergleichbare Funktion. Die Ergebnisqualität ist anders — nicht schlechter, aber der methodische Unterschied muss transparent dokumentiert werden.

---

## Inhalt

```
ux-research-os/
├── CLAUDE.md                      # Methodologie-Layer für KI
├── README.md                      # Dieses Dokument
│
├── project/                       # Projekt-Artefakte (pro Projekt befüllen)
│   ├── 01-problem-statement.md    # Vision, Problem Statement, Hypothese
│   ├── 02-persona.md              # Persona mit strukturierten Attributen
│   ├── 03-lean-canvas.md          # Canvas V1 + V2 mit Delta
│   ├── 04-assumptions.md          # Annahmen mit Mapping-Status
│   ├── 05-research-questions.md   # Forschungsfragen + Interviewfragen
│   ├── 06-observations.md         # Findings aus Interviews
│   └── 07-insights.md             # Synthese: Insights + Opportunities
│
├── interviews/                    # Raw Material (Transkripte, Notizen)
│   └── interview-template.md      # Vorlage für strukturierte Notizen
│
└── skills/                        # KI-Skills
    ├── skill-synthese.md          # Observations → Insights → Canvas Delta
    └── skill-leitfaden.md         # Annahmen → Interviewfragen
```

---

## Schnellstart

### Neues Projekt starten

1. Repository klonen oder forken
2. `project/`-Ordner mit dem Projektnamen umbenennen oder einen neuen Unterordner anlegen
3. Mit `01-problem-statement.md` beginnen — Problem Statement und erste Hypothese formulieren
4. Files der Reihe nach befüllen; die Nummerierung gibt die Prozessreihenfolge vor

### Mit Claude Code arbeiten

CLAUDE.md wird von Claude Code automatisch als Kontext geladen. Die progressive Disclosure-Regeln darin stellen sicher, dass nur relevante Files pro Aufgabe geladen werden.

```bash
# Beispiel: Annahmen prüfen
# Claude liest CLAUDE.md + 04-assumptions.md automatisch
claude "Prüfe ob alle kritischen Annahmen durch Forschungsfragen abgedeckt sind"

# Synthese starten
claude "Führe den Synthese-Skill aus"
```

### Skills manuell nutzen

Skills funktionieren auch ohne Claude Code — den Inhalt des Skill-Files als Prompt verwenden, zusammen mit den relevanten Daten-Files.

---

## Bekannte Limitationen

**Understand-Fokus.** Das OS deckt den Understand-Teil des UX-Prozesses ab. Explore (Prototyping, Wireframes, Validierung) ist bewusst ausgeschlossen — dort sind andere Tools und Methoden besser geeignet.

**Kein Ersatz für echte Interviews.** KI kann Beobachtungen analysieren und Muster erkennen, aber keine Interviews führen. Die zwischenmenschlichen Nuancen eines Gesprächs — Zögern, Körpersprache, implizite Bedeutungen — bleiben menschliche Kompetenz.

**Qualität abhängig von Strukturiertheit der Observations.** Der Synthese-Skill ist nur so gut wie die Daten in `06-observations.md`. Unstrukturierte oder zu verdichtete Observations reduzieren die Analyse-Qualität.

**Solo-Bias nicht vollständig eliminierbar.** KI kann Confirmation Bias reduzieren, aber nicht vollständig ersetzen was ein kritisches Team-Mitglied in einem Workshop leisten würde. Die methodische Limitation muss in jeder Arbeit transparent ausgewiesen werden.

---

## Entstehungskontext

Dieses OS entstand als Begleitprojekt zu einer CAS UX-Abschlussarbeit (CAS UX, MAS HCID). Der gesamte UX-Research-Prozess — von Canvas V1 über User Interviews bis zur Synthese — wurde mit KI-Unterstützung durchgeführt und dokumentiert. Das OS ist die systematisierte Version der dabei gemachten Erfahrungen.

Die zentrale Erkenntnis: KI war im Prozess hauptsächlich **Methoden-Tutor** (Struktur, Terminologie, Lücken aufzeigen) und gelegentlich **Content-Sparring** (Ergänzungen vorschlagen, Zuordnungen prüfen) — aber nie **Analyst** im eigentlichen Sinne. Das Potenzial für KI-gestützte Synthese wurde mangels strukturierter Datenbasis nicht voll ausgeschöpft. Dieses OS adressiert genau diese Lücke.

---

## Lizenz

MIT — frei verwendbar, anpassbar, weiterzugeben.

---

_Methodologische Grundlagen: Lean UX (Gothelf/Seiden), CUXD-Prozessmodell (Steimle)_