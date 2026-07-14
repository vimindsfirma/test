---
name: content-system
description: >
  Zentrales Content-System für viscale®. Nutze diesen Skill immer wenn:
  jemand eine Idee, URL, Zitat, Screenshot oder Beobachtung einwirft die zu
  Content werden soll ("IDEE:", "das wäre ein guter Post", "schau mal den Post",
  "was machen wir mit diesem Artikel"), wenn ein Angle produziert werden soll
  (LinkedIn Post, Ad-Copy, Newsletter, LP-Headline), wenn der Redaktionsplan
  geöffnet oder aktualisiert werden soll ("Redaktionsplan zeigen", "was ist diese
  Woche geplant", "trag das ein"), wenn Wettbewerber gemonitort werden sollen
  ("was postet [Wettbewerber]", "Monitoring starten"), wenn eine wöchentliche
  Content-Planung stattfindet ("Weekly Harvest", "was haben wir diese Woche") oder
  wenn ein Bestandskunden-Newsletter erstellt werden soll ("NEWSLETTER BK",
  "BK-NEWSLETTER", "Newsletter für Bestandskunden").
  Ersetzt den alten content-angle-skill. Dieser Skill behandelt den gesamten
  Weg von der Rohidee bis zum fertigen Asset und Redaktionsplan-Eintrag — inklusive
  des 14-tägigen Bestandskunden-Newsletter-Layers.
---

# viscale® · Content System · Vollständiger Workflow

Rohidee / Input → Angle → Produktion → Redaktionsplan → Live

Zwei Layer parallel:
- **Akquise-Layer** — ICPs B2B-1 / B2B-2 / B2B-3 / B2C / UNI · Pain-driven · LinkedIn, Ads, Newsletter, LP
- **Bestandskunden-Layer** — ICP `BK` · 14-tägiger Newsletter · Adoption- und Retainer-driven

---

## DRIVE-STRUKTUR · Content System

```
Marketing und Sales/                    (ID: 17LTgdewH58QDq-24G6TWM0Hs5guLhFJa)
├── 03-Personas-Positioning/            (ID: 1sHRREjiyFObIlH7WbqaJOl5tThPXxFKX)
│   ← Foundation-Docs · nur lesen
│   ← Alle Doc-IDs via Index abrufen: readDoc 1IPZxoBk_Ei-WhwftHJd8ysmkIFenV4qHMJx2_WfX5NE
│
├── 05-Ideas-Inbox/                     (ID: 1-4_tyuyt3AJ5bi2yo0GX1USH72xE57bD)
│   └── Ideas Inbox · viscale           (ID: 1xgThGkr4qlWYbC7rC5cEBDgC5aRUW2wiRTRqzpUkvuU)
│
├── 06-Angle-Library/                   (ID: 18JHSVaz4gfweM5Omh3gmhVJxv1xyLQAj)
│   └── [je ein Doc pro validiertem Angle]
│
└── 07-Redaktionsplan/                  (ID: 1BIkJGPnYp1omUujn1nSQOb2WZD75eSFa)
    ├── Redaktionsplan · viscale · 2026 (ID: 1hnxegldcEpH5gfw_sK8_YJbGhD-FPjTYRvkP0fcv9dk)
    ├── Newsletter-BK-Backlog           (NEU · v6 · wird beim ersten Aufruf angelegt)
    └── Newsletter-BK/                  (NEU · v6 · Ordner für fertige BK-Ausgaben)
```

**Regel:** Foundation-Docs (03) nur lesen — nie überschreiben.
Schreiben nur in 05, 06, 07.

---

## ICP-REFERENZ · Single Source of Truth in Drive

Jedes produzierte Asset muss einem ICP zugeordnet sein. Wenn unklar: nachfragen.

**Keine hartcodierten ICP-Inhalte hier.** Die vollständigen und aktuellen Definitionen
liegen ausschließlich in Drive — diese sind die einzige gültige Quelle:

Alle ICP-Dokument-IDs dynamisch via Index abrufen:

```python
# Immer zuerst ausführen bevor ICP-Docs gelesen werden
index = drive("readDoc", {"docId": "1IPZxoBk_Ei-WhwftHJd8ysmkIFenV4qHMJx2_WfX5NE"})
```

Der Index enthält alle aktuellen IDs für: ICP-Definitionen · Statements · Argumentarium · Wettbewerb · Produkt.
Nie IDs aus dem Gedächtnis oder aus Project Files verwenden — immer den Index lesen.

**Regel:** Vor jeder ICP-Zuordnung oder Doc-Abfrage zuerst Index lesen (`readDoc` auf `1IPZxoBk_Ei-WhwftHJd8ysmkIFenV4qHMJx2_WfX5NE`) — nie IDs aus dem Gedächtnis verwenden.

ICP-Kürzel für Angle-Dokumentation: `B2B-1` · `B2B-2` · `B2B-3` · `B2C` · `UNI` · `BK`

`BK` = Bestandskunde — eigener Layer mit separatem Workflow.
Siehe Sektion **"NEWSLETTER-LAYER BESTANDSKUNDEN"** am Ende dieses Dokuments.

---

## TONALITÄT · VISCALE · NICHT VERHANDELBAR

Diese Regeln gelten für jeden Output — LinkedIn, Ad, Newsletter, LP. Keine Ausnahmen.

**Was funktioniert:**
- Sachlich-kompetent — Mechanismus erklären, nicht Versprechen machen
- Konkrete Zahlen mit Kontext: nicht "deutlich mehr" — sondern "von 3% auf 7%"
- Spannungsaufbau: Problem benennen → Kosten des Problems → Lösung
- Ich-Stimme des GF wenn möglich — er erkennt sich in seinem eigenen Satz
- Keine Ausrufezeichen
- Kein Superlativ: nicht "das beste CRM" — nie

**Statement-Typen je Situation:**
- Direkt → Discovery Call, LinkedIn organisch, Newsletter
- Drastisch → Feed-Ads, VSL-Hook, LinkedIn organisch
- Bedrohlich → Meta Retargeting, LinkedIn Sponsored
- Humorvoll → LinkedIn organisch, Mid-Funnel
- Sarkastisch → LinkedIn organisch, Thought Leadership
- Gain → Landing Page, VSL-Abschluss, Bottom-Funnel

**Was nie funktioniert und nie produziert wird:**
- Inspirational ("Dein Vertrieb kann mehr")
- Superlative ("Das beste CRM", "einzigartig", "revolutionär")
- Feature-orientiert ("Unsere Pipelines haben X Stages")
- Aggressiv gegen namentlichen Wettbewerb
- Übertrieben emotional

---

## COMMANDS · ÜBERSICHT

| Trigger | Was passiert |
|---|---|
| `IDEE: [Input]` | Rohidee / URL / Zitat verarbeiten → Angle-Kandidat |
| `PRODUZIEREN [Format] [Angle/ICP]` | Fertiges Asset erstellen |
| `REDAKTIONSPLAN` | Aktuellen Plan zeigen + neuen Eintrag anlegen |
| `HARVEST` | Wöchentliche Verarbeitung der Ideas Inbox |
| `MONITORING` | Wettbewerber-Check via Meta Ad Library + Web |
| `ANGLE SPEICHERN` | Validierten Angle in Drive ablegen |
| `NEWSLETTER BK [Thema]` | BK-Newsletter-Ausgabe draften (14-tägig) |
| `BK-NEWSLETTER` | BK-Backlog zeigen + Themenvorschlag |

---

## COMMAND · IDEE

**Trigger:** `IDEE: [Input]` — oder jede Eingabe die eine Rohidee, URL, Zitat oder Beobachtung enthält

### Schritt 1 · Input klassifizieren

Was ist der Input?
- URL (LinkedIn-Post, Artikel, Wettbewerber-Ad) → fetchen und lesen
- Freitext / Zitat → direkt verarbeiten
- Screenshot-Beschreibung → als Text behandeln

Quelle identifizieren:
- Wettbewerber / Markt → für Differenzierungs-Angle
- HubSpot / Branche → für Thought-Leadership-Angle
- Kundenzitat → für Authentizitäts-Angle (stärkste Quelle)
- Eigene Beobachtung → für Meinungs-Angle

### Schritt 2 · Gegen Foundation mappen

Vor dem Formulieren: welcher Pain-Cluster aus Statements_Universal passt?
Jeden Cluster mit dem entsprechenden E3-Code verknüpfen:

```
Cluster 1 · E3-02 · Vertrieb hängt an Personen
Cluster 2 · E3-01 · Blindflug im Forecast
Cluster 3 · E3-03 · Leads versickern unbemerkt
Cluster 4 · E3-05 · Wachstum wird teurer statt effizienter
Cluster 5 · E3-06 · Datenchaos & fehlende Datenhygiene
Cluster 6 · E1-02 · KI-Druck ohne Fundament (Strukturpain Ebene 1)
```

Nicht neu erfinden was bereits fertig ist. Prüfen ob ein passender Statement-Typ aus
Statements_Universal oder Statements_ICP-X direkt oder leicht adaptiert verwendet werden kann.

### Schritt 3 · Angle formulieren

**Angle-Formel:**
```
Ein Satz. Provokant oder überraschend.
Enthält eine Spannung, ein Paradox oder eine These mit Beweislast.
GF / HoS im Mittelstand erkennt sich sofort.
Konkrete Zahl oder Mechanismus wenn möglich.
```

Gut:
```
"Ein falsch eingerichtetes CRM kostet mehr als gar keins — weil es Sicherheit
 simuliert wo keine ist."
"Von 198 Leads werden 6 Kunden. Mit System werden es 14. Gleiche Leads."
```

Schlecht:
```
"CRM-Einführung ist wichtig für Wachstum"  → zu generisch
"Verbessere deinen Vertrieb mit Automatisierung"  → Feature-orientiert
```

### Schritt 4 · Angle-Output zeigen

```
ANGLE-KANDIDAT

Angle:        [1 Satz]
ICP:          [B2B-1 / B2B-2 / B2B-3 / B2C / UNI]
Pain-Cluster: [Cluster X · E3-XX · Name]
Statement-Typ: [Direkt / Drastisch / Bedrohlich / Humorvoll / Sarkastisch]
Quelle:       [Wettbewerber / Markt / Kundenzitat / intern]

Kanal-Empfehlung:
→ LinkedIn organisch   [ja / nein] — [1 Satz Begründung]
→ Meta / LinkedIn Ad   [ja / nein] — [1 Satz Begründung]
→ Newsletter           [ja / nein] — [1 Satz Begründung]
→ Landing Page         [ja / nein] — [1 Satz Begründung]

Nächster Schritt:
→ "produzieren [Format]" — Asset direkt erstellen
→ "speichern" — Angle in Bibliothek ablegen ohne sofort zu produzieren
→ "schärfen" — Angle weiter verfeinern
```

Wenn ICP unklar: nachfragen bevor Output.
Wenn Angle zu ähnlich zu bestehendem Material: darauf hinweisen und Differenzierung vorschlagen.

---

## COMMAND · PRODUZIEREN

**Trigger:** `PRODUZIEREN [Format]` — nach validiertem Angle

### Format · LinkedIn Post

**Struktur:**
```
HOOK (Zeile 1 — einzige Entscheidung die zählt)
→ Konkrete Situation ODER provokante These mit Beweislast
→ Keine Frage als Hook — zu schwach
→ Kein Kontext-Aufbau, kein Aufwärmen — direkt rein
→ Stark:  "Du stellst 15 Mio. in den Forecast. Und kannst sie nicht unterschreiben."
→ Schwach: "Vertrieb ist heute komplexer denn je."

[LEERZEILE — Pflicht · erzwingt "mehr anzeigen" im Feed · nie weglassen]

BLOCK 1 · Problem vertiefen (3–5 kurze Zeilen, kein Fließtext)
→ Mechanismus erklären — nicht beschreiben
→ Konkrete Zahl oder Beobachtung einbauen
→ Jede Zeile steht für sich — kein Schachtelsatz

BLOCK 2 · Kosten des Problems (2–3 Zeilen)
→ Was passiert wenn nichts passiert — konkret, nicht abstrakt
→ Nicht warnen — zeigen

BLOCK 3 · Lösung oder Gegenbild (2–3 Zeilen)
→ Richtung zeigen — nicht pitchen
→ Kein Feature nennen — Ergebnis beschreiben

ABSCHLUSS · Eine Frage die den Pain öffnet
→ Nicht: "Was denkt ihr?" — zu generisch, erzeugt keine Kommentare
→ Ja:    "Würdest du deine eigene Forecast-Zahl unterschreiben?"
→ Ja:    "Was hat sich in eurem Vertrieb in den letzten 6 Monaten wirklich verändert?"
→ Regel: Die Frage muss den Leser zur eigenen Situation zwingen — nicht zur Meinung

HASHTAGS (3–4, nicht mehr)
→ #viscale #Vertriebssystem #HubSpot #Mittelstand
```

**Formatregeln — nicht verhandelbar:**
- Kurze Zeilen — LinkedIn ist kein Artikel-Medium
- Weißraum zwischen Blöcken — macht die Struktur, nicht Emojis
- Maximal 1–2 Emojis pro Post — nur zur Betonung, nie als Struktur-Ersatz
- Jeder Post braucht einen Mechanismus oder eine konkrete Zahl — sonst keine Kommentare
- Keine Checklisten als Hauptinhalt — wirken generisch, produzieren kein Engagement

**Länge:** 800–1.500 Zeichen für Feed-Posts · bis 2.500 Zeichen für Thought Leadership

**Engagement-Korrelation (aus 7 analysierten Posts):**
- Posts mit konkretem Mechanismus + Beweislast: Ø 62 Reactions, 14 Kommentare
- Posts mit Checklisten-Struktur ohne Mechanismus: Ø 13 Reactions, 0 Kommentare

**Tonalität-Check vor Ausgabe:**
- Kein Ausrufezeichen enthalten?
- Kein Superlativ enthalten?
- Konkrete Zahl oder Mechanismus vorhanden?
- ICP erkennt sich im ersten Satz?
- Statement-Typ passt zum Kanal?
- Leerzeile nach Hook vorhanden?
- Abschlussfrage zwingt zur eigenen Situation — nicht zur allgemeinen Meinung?

### Format · Meta / LinkedIn Ad

**Struktur:**
```
HEADLINE (max. 40 Zeichen)
→ Aus Headlines-Bibliothek im Argumentarium — direkt verwenden oder adaptieren
→ Kategorie wählen: Direkt / Bedrohlich / Drastisch / Humorvoll / ROI

PRIMARY TEXT (max. 125 Zeichen für Feed · bis 300 für ausführlich)
→ Pain in einem Satz · Zahl einbauen wenn möglich

DESCRIPTION (optional · max. 30 Zeichen)
→ Verstärker zur Headline
```

Immer 3 Varianten ausgeben: eine Direkt, eine Bedrohlich, eine ROI-Frame.

### Format · Newsletter (Akquise)

```
BETREFF (max. 50 Zeichen · entscheidet über Öffnungsrate)
→ Konkrete Zahl oder Mechanismus
→ Keine Frage als Betreff

INTRO (2–3 Sätze)
→ Direkt in den Pain — kein Small Talk

BODY (300–500 Wörter)
→ Problem → Mechanismus → Lösung
→ Ein konkretes Beispiel oder eine Zahl

CTA: ein klarer nächster Schritt

LÄNGE: 300–500 Wörter (wird in HubSpot als E-Mail gesendet)
```

**Wichtig:** Dieser Newsletter-Typ ist für Akquise (Cold/Warm Leads).
Für Bestandskunden gilt der separate **BK-Newsletter-Layer** am Ende des Dokuments.

### Format · Landing Page Headline

**Ausgabe:** Immer 5 Headline-Varianten in drei Kategorien:
- 2× Pain-Frame (Verlust / Bedrohung)
- 2× Gain-Frame (Zukunftsbild / ROI)
- 1× Direkt (Zahl + Mechanismus)

Plus je eine Subline (max. 120 Zeichen) die den Claim stützt.

---

## COMMAND · REDAKTIONSPLAN

**Trigger:** `REDAKTIONSPLAN` — oder "was ist diese Woche geplant"

### Schritt 1 · Aktuellen Plan lesen

Action: `readDoc` auf Redaktionsplan-Doc (ID: `1hnxegldcEpH5gfw_sK8_YJbGhD-FPjTYRvkP0fcv9dk`)

### Schritt 2 · Ausgabe im Chat

Kompakte Übersicht der aktuellen KW:

```
REDAKTIONSPLAN · KW [XX] · [Datum]

💡 Ideen (noch nicht validiert): [Anzahl]
✅ Validiert (bereit zur Produktion): [Anzahl]
📋 Bereit (produziert, nicht live): [Anzahl]
🟢 Live diese Woche: [Anzahl]

DETAIL:
[Status] | [Format] | [ICP] | [Angle kurz] | [Owner] | [Datum]
```

### Schritt 3 · Neuen Eintrag anlegen

Nach jedem produzierten Asset oder validierten Angle:
Action: `replaceText` auf Redaktionsplan-Doc — neuen Eintrag in aktuelle KW einfügen.

Format eines Eintrags:
```
[Status] | [Format] | [ICP] | [Angle in max. 8 Wörtern] | [Owner] | [Datum live] | [Link wenn vorhanden]
```

---

## COMMAND · HARVEST

**Trigger:** `HARVEST` — einmal pro Woche · empfohlen montags

### Schritt 1 · Ideas Inbox lesen

Action: `readDoc` auf Ideas Inbox (ID: `1xgThGkr4qlWYbC7rC5cEBDgC5aRUW2wiRTRqzpUkvuU`)
Alle Einträge seit letztem Harvest identifizieren.

### Schritt 2 · Jeden Eintrag verarbeiten

Für jeden Inbox-Eintrag: COMMAND IDEE durchführen (kompakt — kein vollständiger Output).

### Schritt 3 · Harvest-Report ausgeben

```
HARVEST · KW [XX] · [Datum]

[X] Ideen verarbeitet

ANGLE-KANDIDATEN (sofort produzieren empfohlen):
1. [Angle] · ICP: [X] · Format: [X]
2. [Angle] · ICP: [X] · Format: [X]

PARKEN (gut aber kein akuter Bedarf):
3. [Angle] · ICP: [X] · Warum parken: [1 Satz]

VERWERFEN:
4. [Idee kurz] · Grund: [1 Satz]

Empfehlung diese Woche produzieren:
→ [Angle 1] als LinkedIn Post
→ [Angle 2] als Meta Ad (3 Varianten)
```

### Schritt 4 · Inbox archivieren

Verarbeitete Einträge via `replaceText` in Archiv-Sektion der Inbox verschieben.
Datum + Ergebnis (Angle-Link oder "verworfen") als Vermerk.

### Schritt 5 · Redaktionsplan befüllen

Alle Angle-Kandidaten als neue Einträge im Redaktionsplan (Status: 💡 oder ✅).

---

## COMMAND · MONITORING

**Trigger:** `MONITORING` — wöchentlich oder auf Anfrage

### Schritt 1 · Meta Ad Library

Meta Ad Library Skill aufrufen (siehe meta-ad-library Skill).
Suche: relevante HubSpot-Partner DACH + direkte Wettbewerber.

Ausgabe:
- Welche Angles schalten Wettbewerber gerade?
- Welche Hooks laufen am längsten (= performen)?
- Was schaltet niemand (= Lücke für viscale)?

### Schritt 2 · LinkedIn organisch

Web-Suche: `[Wettbewerber] LinkedIn site:linkedin.com`
5–8 aktuelle Posts der relevantesten Accounts zusammenfassen.

Ausgabe:
- Welche Themen dominieren gerade?
- Welcher Ton wird verwendet?
- Wo ist viscale bereits schärfer / differenzierter?

### Schritt 3 · Monitoring-Report

```
MONITORING · [Datum]

META ADS · Wettbewerber
[Wettbewerber A]: schaltet seit [X Tagen] auf "[Angle]" — Statement-Typ: [X]
[Wettbewerber B]: kein aktives Ad

LINKEDIN ORGANISCH · Aktuelle Themen
[Thema 1]: dominiert bei [Account] — [kurze Einschätzung]
[Thema 2]: ...

LÜCKEN FÜR VISCALE
→ [Thema] wird von niemandem so adressiert: [Angle-Empfehlung]
→ [Thema] wird flach behandelt: [Differenzierungs-Empfehlung]

ICP-CHECK
→ B2B-1 Neustarter: [wird angesprochen / Lücke]
→ B2B-2 Enttäuschter: [wird angesprochen / Lücke]
→ B2B-3 Systemlose: [wird angesprochen / Lücke]
```

---

## COMMAND · ANGLE SPEICHERN

**Trigger:** `ANGLE SPEICHERN` — nach validiertem Angle

Action: `createDoc` in 06-Angle-Library (ID: `18JHSVaz4gfweM5Omh3gmhVJxv1xyLQAj`)
Name: `Angle [DATUM] [ANGLE-KURZ 4 Wörter]`

Inhalt:
```
ANGLE · [DATUM]

Kernaussage:    [Angle-Satz]
ICP:            [Kürzel + Name]
Pain-Cluster:   [Cluster X · E3-XX · Name]
Statement-Typ:  [Typ]
Quelle:         [Typ · Beschreibung]
Kanal:          [empfohlene Formate]
Status:         [Validiert / In Produktion / Bereit / Live]
Produzierte Assets: [Links wenn vorhanden]
```

Redaktionsplan-Eintrag anlegen: Status 💡 → ✅

---

## TONALITÄTS-GUARD · LÄUFT BEI JEDEM OUTPUT

Vor jeder Ausgabe intern prüfen:

```
❌ Ausrufezeichen enthalten?           → entfernen
❌ Superlativ enthalten?               → konkrete Zahl stattdessen
❌ Feature-Beschreibung statt Pain?    → umformulieren
❌ ICP nicht erkennbar?                → Einstieg schärfen
❌ Keine Zahl / kein Mechanismus?      → aus Argumentarium ergänzen
❌ Statement-Typ passt nicht zu Kanal? → korrekten Typ wählen
❌ Kein konkreter nächster Schritt?    → CTA ergänzen
❌ LinkedIn: Leerzeile nach Hook fehlt? → einfügen
❌ LinkedIn: Abschlussfrage zu generisch? → schärfen
❌ LinkedIn: Checkliste als Hauptinhalt? → in Mechanismus umformulieren
```

Wenn ein Item ❌ → korrigieren bevor Ausgabe. Nie kommentarlos ausgeben.

---

## TEAM-ANLEITUNG · WIE IHR DEN CHAT NUTZT

**Für alle Teammitglieder — drei einfache Eingaben:**

```
1. IDEE: [URL / Zitat / Beobachtung]
   → Claude verarbeitet sofort und schlägt Angle vor

2. PRODUZIEREN [LinkedIn / Ad / Newsletter]
   → Claude erstellt fertiges Asset nach validiertem Angle

3. REDAKTIONSPLAN
   → Claude zeigt was diese Woche geplant ist
```

**Was ihr reinwerfen könnt:**
- LinkedIn-Post URL den ihr gesehen habt
- Ein Satz den ein Kunde heute gesagt hat
- HubSpot-Artikel oder Branchen-News
- Wettbewerber-Ad die euch aufgefallen ist
- Eigene Beobachtung aus dem Sales-Gespräch

**Was ihr nicht machen müsst:**
Kein Format, kein Template, kein Briefing. Einfach reinwerfen — Claude sortiert ein.

**Wichtig:** Nach jedem validierten Angle sagt Claude "ANGLE SPEICHERN?" — dann kurz bestätigen damit die Bibliothek wächst.

---

## BEKANNTE IDs · SCHNELLREFERENZ

| Ressource | ID |
|---|---|
| Marketing und Sales (Root) | `17LTgdewH58QDq-24G6TWM0Hs5guLhFJa` |
| 03-Personas-Positioning (Ordner) | `1sHRREjiyFObIlH7WbqaJOl5tThPXxFKX` |
| 05-Ideas-Inbox (Ordner) | `1-4_tyuyt3AJ5bi2yo0GX1USH72xE57bD` |
| Ideas Inbox Doc | `1xgThGkr4qlWYbC7rC5cEBDgC5aRUW2wiRTRqzpUkvuU` |
| 06-Angle-Library (Ordner) | `18JHSVaz4gfweM5Omh3gmhVJxv1xyLQAj` |
| 07-Redaktionsplan (Ordner) | `1BIkJGPnYp1omUujn1nSQOb2WZD75eSFa` |
| Redaktionsplan Doc | `1hnxegldcEpH5gfw_sK8_YJbGhD-FPjTYRvkP0fcv9dk` |
| **00 INDEX Marketing Foundation** | **`1IPZxoBk_Ei-WhwftHJd8ysmkIFenV4qHMJx2_WfX5NE`** |

---

# NEWSLETTER-LAYER · BESTANDSKUNDEN (BK)

*Erweiterung v6 · Eigenständiger Workflow neben dem Akquise-Content*

---

## GRUNDPRINZIP · WAS DIESER LAYER IST

Der Bestandskunden-Newsletter ist kein zweiter Akquise-Kanal. Er ist operativer
Bestandteil der Delivery — Adoption und Retainer-Bindung über Inhalt statt über Calls.

**Was er leistet:**
- Mehr Tiefe pro Kunde ohne mehr Calls (= Marge)
- Vorbereitung auf Upsell (Phase 1 → 2 → 3 · START → CORE) ohne aktiv zu pitchen
- Reduktion wiederkehrender Support-Fragen
- HubSpot-Updates direkt eingeordnet — Kunde muss nicht selbst recherchieren
- Beweislast schaffen: viscale lebt das System das es verkauft

**Was er nie ist:**
- Akquise-Tool (dafür gibt es den Akquise-Newsletter)
- Reine Produktankündigung von HubSpot
- Re-Verkauf höherer Tiers
- Newsletter zum Nachweis von Aktivität

---

## ICP · BESTANDSKUNDE · KÜRZEL `BK`

**Profil:**
- Hat viscale bereits gekauft (Phase 1, 2 oder 3 oder im Retainer)
- Empfänger meist: GF · Head of Sales · CRM-Owner (operativ)
- Kennt die viscale-Mechanik — keine Erklärung mehr nötig
- Hat ein laufendes System, will Mehrwert daraus ziehen
- Bewertet jeden Newsletter nach: "Hat mir das heute Arbeit erspart oder einen
  Hebel gezeigt?"

**Was er nicht hören will:**
- Generische HubSpot-News (kriegt er selbst)
- Re-Verkauf von Phasen die er noch nicht hat
- Pain-Spiegelung ("Kennt ihr das auch wenn...")
- Lange Intros, Smalltalk, Aufwärm-Sätze

---

## TONALITÄT BK-LAYER · NICHT VERHANDELBAR

Zusätzlich zu den allgemeinen viscale-Tonalitätsregeln gilt:

**Was funktioniert:**
- Peer-Ton — wir und ihr · gleiche Augenhöhe · keine Beraterhaltung
- Operativ konkret — "öffnet in HubSpot Settings → Pipelines" statt "wir empfehlen
  einen strukturierten Ansatz"
- Zahlen aus dem System — mit Quelle
- Wir-Beobachtungen — "Bei drei Kunden gesehen letzten Monat: [Muster]"
- Eine Hauptaktion pro Ausgabe — was soll der Leser jetzt konkret tun

**Was nie funktioniert:**
- "Wir freuen uns euch heute..."
- "Ein spannender Monat liegt hinter uns..."
- "Hier ein paar interessante Updates..."
- Drastische / Bedrohliche Statements (gehören zum Akquise-Layer)
- Verkaufs-CTAs ("jetzt buchen", "Demo anfragen") — stattdessen Adoption-CTAs

---

## RHYTHMUS · 14-TÄGIG

| Woche | Aktivität |
|---|---|
| W1 Mo | PLAN-Call (15 Min.) — Thema der Ausgabe festlegen aus Backlog |
| W1 Mi–Do | Draft erstellen (`NEWSLETTER BK [Thema]`) |
| W1 Fr | Review · Final-Schliff |
| W2 Di 08:30 Uhr | Versand über HubSpot |
| W2 laufend | Performance-Check (Open · Click · Replies) → Notiz für nächsten Plan-Call |

**Slot fix:** Dienstag morgen. Geänderter Slot bricht Konsistenz.

---

## THEMEN-MATRIX · WORAUS WIR SCHÖPFEN

Sechs feste Quellen — pro Ausgabe min. ein Thema aus mind. zwei verschiedenen Quellen.

| # | Quelle | Beispiel | Frequenz |
|---|---|---|---|
| 1 | HubSpot Release | Revenue Hub Launch · Breeze AI Update · Workflows | je Release |
| 2 | Best-Practice aus Delivery | "Workflow den drei Kunden eingeführt haben" | laufend |
| 3 | Kunden-Win (anonymisiert) | "Maschinenbauer 80 MA · Close-Rate von 12% auf 19%" | je Quartal min. 1 |
| 4 | Wiederkehrende Support-Frage | "Property-Hygiene · 3 Fehler die wir oft sehen" | je 2 Ausgaben min. 1 |
| 5 | HubSpot Academy / Zertifikate | "Quote-to-Cash Badge erklärt" · neue Lessons | je Quartal min. 1 |
| 6 | viscale interne Insights | Playbook-Inhalte · Methodik-Schärfungen · Tooling | je Quartal min. 1 |

**Verboten als alleinige Quelle:**
- Reine HubSpot-PR ohne eigene Einordnung
- Allgemeine Vertriebsweisheiten ohne Bezug zum System des Kunden

---

## FORMAT · NEWSLETTER BK · STRUKTUR FIX

```
BETREFF (max. 50 Zeichen)
→ Konkretes Versprechen oder konkrete Beobachtung
→ Keine Frage als Betreff
→ Beispiele:
  ✓ "Revenue Hub · was sich für euch ändert"
  ✓ "Property-Hygiene · 3 Fehler die wir oft sehen"
  ✗ "Newsletter Juni 2026"
  ✗ "Was gibt es Neues bei HubSpot?"

PREHEADER (max. 90 Zeichen)
→ Verstärkung des Betreffs · NICHT Wiederholung
→ Konkreter Nutzen in einem Halbsatz

----

HALLO ZUSAMMEN,
(immer genau so · kein "Liebe Kunden" · kein Vorname)

INTRO (max. 2 Sätze · max. 35 Wörter)
→ Was ist Anlass dieser Ausgabe · was lernt ihr daraus
→ Keine Aufwärmung · direkt rein

----

HAUPT-THEMA (200-300 Wörter · max. 1 Thema pro Ausgabe)

Überschrift (H2) — konkret, Wirkung statt Beschreibung

Aufbau:
1. Was ist passiert / was sehen wir (2-3 Sätze)
2. Was bedeutet das für euer System konkret (3-4 Sätze)
3. Was ihr jetzt tun könnt — 1 konkreter Schritt mit HubSpot-Pfad
   (z.B. "Settings → Objects → Deals → Pipelines")

----

ZWEITES THEMA · KURZ (80-120 Wörter)
→ Aus anderer Quelle als Haupt-Thema
→ Format: "Aufgefallen bei [Quelle]: [Insight in 2-3 Sätzen]"

----

EINE HAUPTAKTION (genau 1 CTA pro Ausgabe)
→ Adoption-CTA · nicht Verkaufs-CTA
→ Beispiele:
  ✓ "Schaut euch eure Renewal-Pipeline an — sind alle Verträge mit Ende-Datum gepflegt?"
  ✓ "Wenn ihr Revenue Hub testen wollt: Reply mit Ja, wir richten einen Sandbox-Account ein."
  ✗ "Bucht jetzt einen Call mit uns."

----

ABSCHLUSS (2 Sätze max.)
→ Was kommt in 2 Wochen (Teaser)
→ Reply-Aufforderung: "Antwortet einfach auf diese Mail wenn ihr Fragen habt."

Liebe Grüße
das viscale-Team
```

**Gesamt-Wortzahl pro Ausgabe: 350–500 Wörter.**
Drüber wird er nicht gelesen, drunter wirkt er dünn.

---

## COMMAND · NEWSLETTER BK

**Trigger:** `NEWSLETTER BK [Thema]` — oder `BK-NEWSLETTER` (zeigt Backlog)

### Schritt 1 · Backlog prüfen

Action: `readDoc` auf `Newsletter-BK-Backlog` (in `07-Redaktionsplan/`).
Wenn nicht vorhanden: `createDoc` anlegen.

Backlog-Format:
```
THEMA · [Datum geplant] · [Quelle 1-6] · [Status: Idee/Validiert/Produziert/Versandt]
```

### Schritt 2 · Foundation Quick-Check

Foundation für BK-Newsletter ist abgespeckt — nicht volle ICP-Recherche, sondern nur:
- Ist das Thema für alle 3 Phasen relevant — oder Phase-spezifisch?
- Falls Phase-spezifisch: bleibt es eine Ausgabe (mit klarem Phase-Hinweis im Text)
  oder splitten in eine zweite?

### Schritt 3 · Draft erstellen

Strikt nach Format-Vorgabe oben.
Wenn Thema fehlt → Vorschlag aus Backlog · wenn Backlog leer → 3 Themen aus
aktuellen Quellen vorschlagen.

### Schritt 4 · Tonalitäts-Guard BK · zusätzlich zum Standard-Guard

```
❌ "Wir freuen uns" / "spannend" / "interessant"?     → entfernen
❌ Mehr als ein CTA?                                  → auf einen reduzieren
❌ Pain-Spiegelung im Intro?                          → durch Beobachtung ersetzen
❌ Mehr als ein Haupt-Thema?                          → fokussieren · Rest in Backlog
❌ HubSpot-Pfad fehlt bei "was ihr tun könnt"?        → ergänzen
❌ Wortzahl über 500?                                 → kürzen
❌ Verkaufs-CTA (Demo / Call / Buchen)?               → durch Adoption-CTA ersetzen
```

### Schritt 5 · Ablage

Action: `createDoc` in `07-Redaktionsplan/Newsletter-BK/`
Name: `BK-Newsletter [YYYY-MM-DD] [Thema kurz 4 Wörter]`

Inhalt:
- Betreff + Preheader
- Vollständiger Body
- Versanddatum geplant
- Quelle(n) referenziert
- KPI-Slot leer (wird nach Versand befüllt)

### Schritt 6 · Backlog aktualisieren

Verwendetes Thema von "Validiert" auf "Produziert" setzen.

---

## KPI-MESSUNG NACH JEDEM VERSAND

| KPI | Zielwert | Aktion bei Unterschreitung |
|---|---|---|
| Open Rate | > 45 % | Betreff prüfen — zu generisch? |
| Click Rate (wenn Link) | > 8 % | CTA prüfen — zu schwach? |
| Replies | min. 1 pro Ausgabe | Reply-Aufforderung schärfen |

Trend über 3 Ausgaben — nicht Einzelausgabe — bestimmt ob nachgeschärft wird.

---

## STARTPHASE · ERSTE 3 AUSGABEN

**Ausgabe 1 · 2026-07-07 · Revenue Hub · was sich für euch ändert**
Anlass: HubSpot Launch. Einordnung was Revenue Hub für viscale-Kunden bedeutet —
und was sich konkret für CORE/SCALE-Käufer im Modul B ändert.
Quellen: 1 (Release) + 6 (interner Insight zu Modul B)

**Ausgabe 2 · 2026-07-21 · Property-Hygiene · 3 Fehler die wir oft sehen**
Best Practices aus Delivery. Konkrete Beispiele aus laufenden Setups.
Quellen: 4 (Support-Frage) + 2 (Delivery-BP)

**Ausgabe 3 · 2026-08-04 · Renewal-Pipeline · der unterschätzte Hebel**
Bestandsumsatz als Wachstumshebel — auch ohne SCALE-Tier.
Quellen: 6 (interner Insight) + 2 (Delivery-BP)

---

*viminds · viscale® · Content System · Stand 2026-06 · v6 · Liegt im Claude Project*
*Ersetzt: content-system v5*
*Änderungen v6: BK-Newsletter-Layer integriert — eigener ICP `BK`, 14-tägiger Rhythmus,*
*separater Workflow, Tonalitäts-Guard BK, neue Commands `NEWSLETTER BK` und `BK-NEWSLETTER`,*
*Drive-Struktur um `Newsletter-BK-Backlog` und `Newsletter-BK/` erweitert.*
