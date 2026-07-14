# VISCALE · SOP · Projekt-Delivery & Projektmanagement
**viminds · Intern · Stand 2026-06 · v4.2**
**Primäre Orientierungsdatei für Delivery-Teams**

---

## Was dieses Dokument ist

Die SOP dokumentiert den exakten Ablauf eines viscale-Projekts — von der Sales-Übergabe bis zum laufenden Retainer. Sie zeigt welche Datei wofür zuständig ist, welche Commands wann ausgeführt werden und welche Qualitätsstandards immer gelten.

Operative Details stehen nicht hier — sie stehen in den referenzierten Dateien.
Marketing & Content: → `content-system.md`

---

## Projekt-Phasen im Überblick

```
PRE-SALES     PHASE 1          PHASE 2          PHASE 3          RETAINER
Übergabe   →  Foundation    →  Execution     →  Intelligence  →  Maintain /
              (Wochen 1–4)     (Wochen 5–8)     (Wochen 9–12)    Optimize /
                                                                  Accelerate

              KPI-Baseline     Erste KPI-       Vollst. Delta    Upsell-
              erfassen         Messung          + Referenz       Gespräch
```

Zwischen Phase 3 und Retainer liegt der **Maßnahmenkatalog** — der strukturierte Übergang.

---

## FILE MAP · Delivery

| Datei / Quelle | Funktion | Wann lesen |
|---|---|---|
| `SOP.md` | Diese Datei — Ablauf + Orientierung | Immer zuerst |
| `viscale_commands.md` | Alle Delivery-Commands mit exakten Schritten | Bei jedem Command-Trigger |
| `testimonials.md` | KPI-Erfassung, Referenz-System, Case Study — vollständiger Prozess | Ab Projektstart (Baseline) |
| Skill `drive-script` + `drive_config.md` | Drive Script: Endpoint, Token, alle 78 Actions | Vor jedem Drive-Aufruf |
| `drive_struktur.md` | Customer-Ordner-Soll-Struktur viscale (Pflicht-Ordner, Context-Docs, Audit-Regeln) | Vor `setupCustomer` + bei Audits |
| `viscale-brands.md` | Design + Voice — für alle Kundendokumente | Bei Dokument-Output |

Playbooks, Templates, E-Mail-Vorlagen liegen in Drive — Claude liest sie live. Kein Upload ins Project nötig.

---

## PRE-SALES · Sales-Übergabe

**Verantwortung:** Dennis (Sales)

Sales füllt vor Übergabe alle HubSpot-Deal-Properties aus:

| Property | Pflicht |
|---|---|
| Schmerzpunkt (in Kundenworten) | ✅ |
| Kaufauslöser | ✅ |
| Was wurde versprochen (Scope) | ✅ |
| Not-in-Scope | ✅ |
| Tier (START / CORE / SCALE) | ✅ |
| CRM-Ist-Zustand | ✅ |
| Datenmenge (Kontaktzahl) | ✅ |
| Integrationen | ✅ |
| Risiken & Interna | ✅ |
| Property "Übergabe bereit" → true | ✅ |

**Regel: Kein Kickoff ohne geklärten Lizenz-Plan.**
Der Tier muss vor dem Kickoff feststehen — nicht danach.

---

## PHASE 1 · PROJEKTSTART

### Trigger
`Neues Projekt: [Kunde]` oder `Projekt starten für [Kunde]`

### Command: PROJECT STARTER
→ Details: `viscale_commands.md` · Command 1

**Was passiert:**
1. HubSpot-Daten ziehen + PM-Briefing generieren
2. Website-Recherche (5–8 Sätze)
3. Drive-Ordnerstruktur via `setupCustomer` anlegen (legt `_kundenkontext` und Unit-Struktur `viscale` mit `_kontext / intern / shared` an)
4. Projektgedächtnis anlegen — REFERENZ-BASELINE sofort vormerken
5. Kundenwissen anlegen (leer)
6. Usertabelle in `viscale/intern/` kopieren
7. Weeklys-Ordner in `viscale/shared/` anlegen
8. ClickUp-Projekt anlegen
9. HubSpot-Project anlegen (wenn aktiviert)
10. 6 E-Mail-Templates vorbereiten

### Dann: KICKOFF GUIDE
**Trigger:** `Kickoff vorbereiten für [Kunde]`
→ Details: `viscale_commands.md` · Command 2

Kickoff-Guide landet in `viscale/shared/` — Kunde hat Zugang.
Phasen-Grafik manuell einfügen (Drive · Marketing und Sales · Brand).

### Im Kickoff-Call: KPI-BASELINE erfassen

PM stellt diese 5 Fragen im Gespräch — kein Formular, kein Aufwand für den Kunden:

```
1. Von 10 Leads die ankommen — wie viele werden zu Kunden?
2. Wie lange dauert ein typischer Deal von Erstkontakt bis Auftrag?
3. Wie viele Angebote pro Monat — wie viele werden Aufträge?
4. Was ist euer durchschnittlicher Auftragswert?
5. Wie oft liegt euer Monats-Forecast richtig?
   (auch "gar nicht / manchmal / oft" ist verwertbar)
```

Antworten direkt ins Projektgedächtnis — Sektion REFERENZ-BASELINE.
Schätzwerte sind verwertbar. Ohne Baseline kein Delta — ohne Delta keine Case Study und kein ROI-Nachweis.

**O-Ton Entscheider im Kickoff festhalten.**
Der Schmerz ist zu diesem Zeitpunkt am frischesten — die Formulierungen des Kunden sind die stärkste Grundlage für spätere Referenz-Assets.

---

## PHASE 1–3 · WÖCHENTLICHER RHYTHMUS

### Weekly Check-in (45 Min. · jede Woche)

**Trigger:** `Weekly für [Kunde]`
→ Details: `viscale_commands.md` · Command 4

**Was passiert:**
1. Projektgedächtnis lesen
2. PM gibt Stichpunkte: Projektstatus / Diskussionspunkte / Nächste Schritte
3. PPTX generieren (Basis: `viscale_weekly_template.pptx`)
4. In `viscale/shared/Weeklys/` ablegen
5. Projektgedächtnis aktualisieren — AKTUELLER STAND + HISTORIE + REFERENZ-MOMENTE
6. Changelog-Eintrag

**REFERENZ-MOMENTE wöchentlich erfassen** (läuft automatisch im Gedächtnis-Update):
- Was hat sich diese Woche messbar verändert?
- Was hat der Kunde konkret gesagt — in seinen Worten?
- Was funktioniert diese Woche zum ersten Mal?

### Bei Kunden-Upload
**Trigger:** `Lies Kunden-Upload [Kunde]`
→ Details: `viscale_commands.md` · Command 5

### Bei Bedarf: Projektgedächtnis aktualisieren
**Trigger:** `Projektgedächtnis aktualisieren [Kunde]`
→ Details: `viscale_commands.md` · Command 6

---

## PHASEN-ÜBERGANG · Kein schriftliches Abnahmedokument

Es gibt keine formale schriftliche Phasenabnahme durch den Kunden.

Der Phasen-Übergang besteht aus zwei Elementen:

**1 · Austausch im Weekly**
Im Weekly-Call wird gemeinsam besprochen ob die Ziele der Phase erreicht wurden.
PM präsentiert den Status — Kunde bestätigt mündlich.

**2 · Ziele-Bestätigung per E-Mail**
PM schickt im Anschluss eine kurze E-Mail: was wurde erreicht, was ist der nächste Schritt.
Kein Vertragscharakter — nur Dokumentation und nächster Schritt.

Template: E-06 Phasen-Abschluss-Benachrichtigung
→ Details: `viscale_commands.md` · E-MAIL-TEMPLATES

---

## WORKFLOW LIFECYCLE · BUILD → HOSTING-ÜBERGABE

Sobald in einem Projekt n8n-Workflows entstehen, greift parallel der Hosting-Vertrag.
Der Übergabepunkt zwischen Delivery (Build) und Hosting (Betrieb) ist juristisch
relevant — er bestimmt ab wann ein Workflow in die Staffel-Vergütung einfließt.

### Drei Workflow-Zustände

| Zustand | Beschreibung | Staffel-relevant |
|---|---|---|
| **Entwurf** | In Entwicklung, getestet im viminds-System, nicht produktiv | Nein |
| **Staging** | Produktivsystem, deaktiviert oder pausiert · finale Abstimmung | Nein |
| **Produktiv** | Aktiv im Produktivsystem mit dediziertem Trigger-Knoten | Ja |

Definition "Produktiv" gemäß Hostingvertrag §2 Abs. 1:
Eigenständiger n8n-Workflow mit dediziertem Trigger-Knoten (Webhook, Zeitplan, API),
aktiv im Produktivsystem. Entwürfe und pausierte Workflows zählen nicht.

### Meilenstein "Go-Live"

Der Wechsel von Staging → Produktiv ist der Go-Live-Meilenstein.
Er ist ein PM-Akt — nicht automatisch.

**Trigger:** PM hat den Workflow final freigegeben und aktiviert ihn im Produktivsystem.

**PM-Handlung:** `Workflow go-live [Kunde] [Workflow-Name]` im Chat → Claude führt
den Command WORKFLOW-GO-LIVE aus (siehe `viscale_commands.md`).

**Was passiert dann:**
1. Eintrag im Workflow-Verzeichnis des Kunden (Anlage 1 zum Hostingvertrag)
2. Prüfung der aktuellen Staffel-Stufe vs. neue Anzahl
3. Bei Stufenwechsel: PM-Hinweis mit Vorschlagstext für Kundenkommunikation
4. Bei keinem Stufenwechsel: stille Aktualisierung des Verzeichnisses

### Stufenwechsel-Logik

Erhöhung greift ab dem auf den Go-Live folgenden Kalendermonat.
Reduzierung greift frühestens im übernächsten Monat nach schriftlicher Bestätigung
durch den Kunden — keine Rückwirkung.

### Workflow-Verzeichnis · Anlage 1

Pro Kunde wird ein Workflow-Verzeichnis als Google Sheet im Kunden-Ordner geführt.
Es ist die einzige verbindliche Quelle für die Staffel-Berechnung.

Ablage: `Kundenname / KKZ / viscale / intern / Workflow-Verzeichnis [KKZ]`

Spalten: Nr · Bezeichnung · Trigger-Typ · Inbetriebnahme · Status · Deaktivierung

Das Verzeichnis wird auf Kunden-Anfrage in Textform innerhalb von 5 Werktagen
ausgehändigt (siehe Hostingvertrag §6 Abs. 3).

---

## KPI-MESSUNG · DREI MESSPUNKTE

KPIs werden an drei festen Zeitpunkten gemessen. Alle anderen Messungen sind optional.

### Messpunkt 0 · Kickoff — Baseline (manuell)

Quelle: PM-Interview, 5 Fragen (s.o.)
Ablage: REFERENZ-BASELINE im Projektgedächtnis

| KPI | Tier |
|---|---|
| Conversion Rate (Leads → Kunden) | alle |
| Ø Deal-Laufzeit | alle |
| Abschlussquote (Won / Won+Lost) | alle |
| Ø Deal-Wert | alle |
| Forecast-Qualität (qualitativ) | alle |
| Forecast-Genauigkeit (quantitativ) | CORE / SCALE |
| Pipeline-Volumen | CORE / SCALE |

### Messpunkt 1 · Ende Phase 2 — Erste HubSpot-Messung

Quelle: HubSpot-Daten via MCP (Deals letzte 60 Tage)
Command: `Referenz qualifizieren [Kunde]`

Claude zieht automatisch:
- Won / Lost / Open Verteilung
- Ø Laufzeit gewonnener Deals
- Abschlussquote
- Vergleich mit Baseline → erstes Delta

### Messpunkt 2 · Ende Phase 3 — Vollständiges Delta

Quelle: HubSpot-Daten + PM-Input
Command: `Referenz qualifizieren [Kunde]`

Vollständiger Delta-Report:
- Alle Output-KPIs vs. Baseline
- Stärkste Kennzahl identifiziert
- ROI-Nachweis für Retainer-Gespräch
- Case-Study-Potenzial bewertet

---

## MASSNAHMENKATALOG · ÜBERGANG SETUP → RETAINER

Der Maßnahmenkatalog ist das zentrale Instrument am Ende von Phase 3.
Er zeigt was erreicht wurde, was noch offen ist — und bildet die Grundlage für das Retainer-Gespräch.

### Wann erstellen

Im letzten Weekly von Phase 3 — vor dem Retainer-Gespräch.
Nicht nach dem Gespräch.

### Inhalt

```
MASSNAHMENKATALOG · [Kundenname] · [Datum]

1 · WAS WURDE ERREICHT
   KPI-Delta (Messpunkt 2 vs. Baseline)
   Abgeschlossene Module je Phase
   Wichtigste Systemveränderungen

2 · WAS NOCH OFFEN IST
   Module die nicht abgeschlossen wurden (mit Begründung)
   Bekannte Lücken die im Retainer geschlossen werden sollten
   Risiken wenn nicht weitergemacht wird

3 · EMPFOHLENE NÄCHSTE MASSNAHMEN
   Konkrete Maßnahmen mit Aufwandsschätzung
   Priorisierung: muss / sollte / kann
   Zuordnung: Maintain / Optimize / Accelerate

4 · RETAINER-EMPFEHLUNG
   Welches Paket passt zu den offenen Maßnahmen
   Begründung in 2–3 Sätzen
   Monatlicher Wert (Pricing: → strategie_pricing_v2.html)
```

### Wie er entsteht

Claude liest automatisch:
- Projektgedächtnis (MODULSTATUS + OFFENE FRAGEN + REFERENZ-MOMENTE)
- KPI-Delta aus Messpunkt 2
- ClickUp-Aufgabenstatus (offene + nicht gestartete Module)

PM ergänzt:
- Einschätzung Kundenbereitschaft für Retainer
- Spezifische Kundenwünsche aus Gesprächen

### Im Retainer-Gespräch

Maßnahmenkatalog wird dem Kunden im letzten Phase-3-Weekly präsentiert.
Kein Sales-Pitch — Fakten zeigen, nächsten Schritt vorschlagen.

---

## UPSELL-VORGEHEN · ERSTER ANSATZ

### Grundprinzip

Der erste Upsell-Ansatz kommt nicht am Ende von Phase 3 — er kommt am Ende von Phase 2.

Warum: Zu diesem Zeitpunkt sind erste Ergebnisse sichtbar, der Kunde ist engagiert und der Kontakt ist warm. Wer bis Phase 3 wartet, riskiert dass der Schwung weg ist.

### Timing

| Zeitpunkt | Aktion |
|---|---|
| Ende Phase 1 | Orientierungsgespräch: läuft alles wie geplant? Scope-Änderungen nötig? |
| Ende Phase 2 | Erster Upsell-Hinweis: "Was wir in Phase 3 angehen werden..." + Ausblick Retainer |
| Woche 10–11 | Maßnahmenkatalog vorbereiten |
| Letztes Phase-3-Weekly | Maßnahmenkatalog präsentieren + Retainer-Paket vorschlagen |

### Wie der erste Hinweis klingt

Nicht: "Möchten Sie einen Retainer abschließen?"
Sondern: "Wir sehen gerade dass [KPI-Verbesserung]. Um das nachhaltig zu halten und [nächste Ausbaustufe] anzugehen, würde ich euch das folgende Paket empfehlen..."

Grundlage: Maßnahmenkatalog + KPI-Delta + konkrete nächste Schritte.

---

## REFERENZ & TESTIMONIALS · ABLAUF

Der Referenz-Prozess startet nicht am Ende — er startet im Kickoff.

### Übersicht

| Zeitpunkt | Was | Command |
|---|---|---|
| Kickoff | KPI-Baseline erfassen + O-Ton festhalten | Im Kickoff-Call |
| Jedes Weekly | REFERENZ-MOMENTE erfassen | Automatisch via GEDÄCHTNIS UPDATE |
| Ende Phase 2 | Delta messen + HubSpot-Review + Google-Review anfragen | `Referenz qualifizieren [Kunde]` |
| Ende Phase 3 | Vollst. Delta + Testimonial Video + Case Study anfragen | `Referenz qualifizieren [Kunde]` |

### Referenzformate

| Format | Wann anfragen | Wie |
|---|---|---|
| HubSpot-Review | Ende Phase 2 | E-Mail mit direktem Link — persönlich formuliert |
| Google Review | Ende Phase 2 | Gleiche E-Mail wie HubSpot |
| Testimonial Video | Ende Phase 3 | Persönlich im Gespräch — nie per E-Mail |
| Case Study | Ende Phase 3 | Interview-Call ca. 30 Min. · Freigabe durch Kunden |

### Case Study — was gebraucht wird

PM bereitet vor dem Interview folgende Infos vor:

```
Pflicht:
- Branche + Tier + Hauptschmerzpunkt
- Messbare Ergebnisse (Zahl oder qualitatives Vorher/Nachher)
- O-Ton Entscheider (aus Projektgedächtnis oder frisch im Interview)

Optional aber wertvoll:
- Warum viscale® statt Alternative
- Was den Entscheider am meisten überrascht hat
- Besondere Herausforderung im Projekt
```

Interview-Fragen (ca. 30 Min.):
1. Wo stand Ihr Vertrieb bevor wir gestartet haben? Was hat konkret nicht funktioniert?
2. Was hat Sie dazu gebracht, jetzt zu handeln? Warum haben Sie sich für viscale® entschieden?
3. Was war die wichtigste Veränderung im Prozess? Was hat Sie überrascht?
4. Was hat sich messbar verändert? Gibt es Zahlen die Sie nennen dürfen?
5. Wie würden Sie viscale® einem Kollegen in zwei Sätzen beschreiben?

Vollständiger Produktionsprozess (HTML-Dokument, Web-Version, LinkedIn-Post) → `testimonials.md`

### Referenz-Tracking

Ablage: Drive · `Delivery / 00-Referenzen / Referenz-Pipeline viscale`
Doc-ID: `1mpSqgR1v9UI_OK7WntmcQDoStF9tJdPqqv0YyOB39Xw`

Status-Werte: `In Delivery` → `Qualifiziert` → `Angefragt` → `Erhalten` → `Veröffentlicht` → `Abgelehnt`

---

## RETAINER · PHASE 4

**Pakete:** Maintain / Optimize / Accelerate
**Pricing:** → `strategie_pricing_v2.html` (Drive · Marketing und Sales · 02-Angebote-Pricing)

Weekly-Rhythmus bleibt — Format und Frequenz je nach Paket.
KPI-Tracking läuft weiter — monatliche Messung empfohlen.

---

## ORDNERSTRUKTUR · KUNDEN-ORDNER

Kundenordner liegen im Customer-Root (Shared Drive `0AFbFvObKGtk2Uk9PVA`).
Naming-Schema: `Kundenname / KKZ` (mit Slash). Bestand mit `Kundenname - KKZ` (Bindestrich) wird ebenfalls erkannt.

```
📁 Kundenname / KKZ
├── 📁 _kundenkontext                ← Cross-Unit · nie für Kunden
│   ├── 01-Briefings
│   ├── 02-Brand
│   ├── 03-Produkt-und-Markt
│   ├── 04-Vertragliches
│   ├── 05-Zugaenge-und-Tools
│   └── 06-Kommunikation
├── 📁 viscale                       ← Unit-Struktur viscale
│   ├── 📁 _kontext                  ← Claude's Gehirn · nie für Kunden
│   │   ├── Projektgedaechtnis KKZ (viscale)
│   │   └── Kundenwissen KKZ (viscale)
│   ├── 📁 intern                    ← PM-Arbeitsbereich · nie für Kunden
│   │   ├── Usertabelle KKZ
│   │   └── Workflow-Verzeichnis KKZ (bei Hosting)
│   └── 📁 shared                    ← Kunde hat Zugang
│       ├── 📁 Weeklys
│       ├── 📁 Dokumentation         ← Delivery-Videos + Video-Übersicht
│       │   ├── 📁 Videos/             ← im Delivery erstellte Videos (Loom etc.)
│       │   └── Video-Übersicht KKZ    ← Doc mit Verlinkungen zu allen Videos
│       ├── Kickoff-Guide Kundenname
│       └── [Kunden-Uploads]
├── 📁 vitalents                     ← falls Cross-Unit-Kunde
└── 📁 growth                        ← falls Cross-Unit-Kunde
```

| Ordner | viminds | Kunde |
|---|---|---|
| `_kundenkontext` | ✅ Lesen + Schreiben | ✗ |
| `viscale/_kontext` | ✅ Lesen + Schreiben | ✗ |
| `viscale/intern` | ✅ Lesen + Schreiben | ✗ |
| `viscale/shared` | ✅ Lesen + Schreiben | ✅ Lesen + Hochladen |

Customer-Anlage immer via `setupCustomer` (idempotent — keine Duplikate, ergänzt nur fehlende Unit-Struktur).
Bestandskunden mit alter Struktur (`KKZ - Kundenname` ohne Unit-Ebene) werden bei Migration auf neue Struktur überführt — bis dahin Bestandsschutz.

**Pflicht: `Dokumentation`-Ordner in `viscale/shared`.**
In jedem Kundenordner wird unter `viscale/shared` ein Ordner `Dokumentation` geführt. Darin:
- `Videos/` — alle im Delivery erstellten Videos (Loom o. ä.) werden hier abgelegt, nicht verstreut in Modul-Ordnern
- `Video-Übersicht KKZ` — ein übergeordnetes Doc mit Verlinkungen zu allen Videos, inkl. Kurzbeschreibung was das Video zeigt

Gilt für alle Kunden, unabhängig vom Tier. Bei Bestandskunden ohne diesen Ordner: bei nächster Gelegenheit (z. B. Audit oder nächstes Video) nachziehen.

---

## PLAYBOOK-STRUKTUR · STANDARD

Das Playbook liegt in Drive unter `VIM / viscale / Delivery / Playbook`. Jedes Modul hat eine einheitliche Ordner- und Dokumentstruktur. Claude produziert und befüllt diese Struktur — PMs legen keine Docs manuell an.

### Naming-Konvention

Alle Ordnernamen ausschließlich mit Bindestrich als Trennzeichen — kein mittiger Punkt.

```
Korrekt:   08-B3-Telefonie / 01-A1-Domain-DNS-DSGVO-Branding
Falsch:    08 · B3 · Telefonie / 01 · A1 · Domain DNS DSGVO
```

### Standardstruktur je Modul

Jedes Modul-Ordner enthält:

```
📁 [Nr]-[Modul-Kennung]-[Modul-Name]/
├── 📄 00-Einstieg                ← Einstiegsdoc · Claude-produziert
├── 📄 Setup-Anleitung            ← Schritt-für-Schritt Anleitung für PM
├── 📄 Kunden-Tasks               ← Was der Kunde liefern muss
├── 📄 Kommunikation              ← Relevante E-Mail-Vorlagen
├── 📁 Videos/                    ← Doc mit Video-Links (Loom etc.)
└── 📁 Kundendoc-PDF/             ← Generierte Kundendokumente als PDF
```

Module mit Varianten (z.B. B3 Telefonie mit Typ A/B/C) haben zusätzlich Unterordner je Tool:

```
📁 Typ-A-Cloud-Telefonie/
│   ├── 📁 [Tool-Name]/
│   │   ├── 📄 Setup-Anleitung
│   │   ├── 📄 Kunden-Tasks
│   │   ├── 📄 Kommunikation
│   │   ├── 📁 Videos/
│   │   └── 📁 Kundendoc-PDF/
```

### 00-Einstieg · Produktionsanweisung

Das Einstiegsdoc wird von Claude produziert — nicht manuell befüllt.

**Trigger:** `Einstiegsdoc für Modul [Kennung] erstellen` oder `00-Einstieg für [Modul] anlegen`

**Claude-Ablauf:**
1. Produktionsanweisung lesen: Drive · Playbook / 06-Templates · `Playbook-Einstiegsdoc-Produktionsanweisung`
   Doc-ID: `1GXvmNOuXy3NfxyEbb1xSyquvfMt9-94DgWz9JB9gj_E`
2. Pflichtfelder prüfen — fehlende benennen und beim PM erfragen
3. `00-Einstieg`-Doc im Modul-Ordner anlegen
4. 10 Sektionen in Reihenfolge befüllen (Sektion 4 nur bei Modulen mit Varianten)
5. Changelog-Eintrag schreiben

**Referenz-Beispiel** fertiges Einstiegsdoc: Modul B3 Telefonie
Doc-ID: `1iHm8_81gf3Fa5D2aBL_Y-wfZhE6jMYkIKsXF7Yd-qvU`

### Dokument-Typen · Zweck

| Doc | Inhalt | Zielgruppe |
|---|---|---|
| `00-Einstieg` | Zweck, Entry Conditions, Varianten, Timing, Kunden-Tasks, Kommunikation, PM-Hinweise | PM + Claude |
| `Setup-Anleitung` | Schritt-für-Schritt mit Screenshots | PM |
| `Kunden-Tasks` | Was Kunde liefern/entscheiden muss + Fristen | PM (für Kundenkommunikation) |
| `Kommunikation` | E-Mail-Vorlagen spezifisch für dieses Modul | PM |
| `Videos/` | Doc mit Loom/Vimeo-Links + Beschreibung | PM + Kunde |
| `Kundendoc-PDF/` | Generierte PDFs für Kunden (Onboarding, Anleitungen) | Kunde |

### Pilot-Modul · B3 Telefonie

Das Modul `08-B3-Telefonie` ist das Referenz-Beispiel für die neue Struktur.
Alle anderen Module werden schrittweise auf diesen Standard gebracht.

---

## DRIVE-SCRIPT · WICHTIGSTE IDs

Quelle für alle Drive-Aufrufe: Skill `drive-script` — parametrisiert durch `drive_config.md` im Projekt-Knowledge. Vor jedem Aufruf wird der Skill konsultiert.

### Roots

| Ressource | ID |
|---|---|
| Customer-Root (Shared Drive) | `0AFbFvObKGtk2Uk9PVA` |
| Products-Root | `114CTBTNRUG-wIcyc08RdgREN-OlCdosh` |
| VIM / viscale | `1ylPXh4ZgoC2zGS6qMCFJw2X4_f5Cy032` |

### viscale-spezifische Templates & Referenz-Docs

| Ressource | ID |
|---|---|
| Master-Sheet (KKZ + Tier + alle System-IDs) | `19IuYRXiTKwTvHuKL9Ve6gDzZbIomOk_7vbWKcBoDVCc` |
| Marketing Foundation Index | `1IPZxoBk_Ei-WhwftHJd8ysmkIFenV4qHMJx2_WfX5NE` |
| Playbook / 06-Templates | `1OOunTxCgEgqhzwQg2ixTxJ7X8umFfDXX` |
| Playbook-Einstiegsdoc-Produktionsanweisung | `1GXvmNOuXy3NfxyEbb1xSyquvfMt9-94DgWz9JB9gj_E` |
| B3 Telefonie · Referenz-Einstiegsdoc | `1iHm8_81gf3Fa5D2aBL_Y-wfZhE6jMYkIKsXF7Yd-qvU` |
| Delivery / 00-Referenzen | `1rA3nrVZi-4lg_cfTPUVMApSbpcXIKF-1` |
| Referenz-Pipeline Doc | `1mpSqgR1v9UI_OK7WntmcQDoStF9tJdPqqv0YyOB39Xw` |
| Usertabelle Template | `1SIh8bQGurOr7clHXOoKKs-U8vKYrKb_Um-FA2D1a_LE` |
| Weekly Template PPTX | `1rmlk44GqFBu0DGOSX0y8Yl159mOlDpSaVb4_CmmDE24` |
| Changelog Doc | `1mVyl42o8gEG4RfhWew_kUQWkNV-1ce1mTyjJsNPnSpY` |

---

## QUALITÄTS-GUARD · DELIVERY

Gilt bei jedem Output — keine Ausnahmen:

```
Daten
✅ Kein PII in Projektgedächtnis und Kundendokumenten
✅ Fehlende Daten benennen — nie erfinden
✅ Kundennamen intern nur als Kürzel [KKZ]

Drive-Aktionen
✅ Changelog-Eintrag bei jeder Drive-Aktion
✅ Nur in Kunden-Ordnern und erlaubten Ordnern schreiben
✅ Vorlagen nie überschreiben — nur kopieren
✅ Customer-Anlage nur via setupCustomer — nie direkt createFolder unter Customer-Root

HubSpot / ClickUp
✅ E-Mail nie senden ohne explizites "senden" vom PM
✅ Keine neuen ClickUp-Aufgaben anlegen — nur lesen
✅ HubSpot-Deals und Kontakte nur lesen — nie verändern
✅ Project-Properties immer per /crm/v3/properties/projects verifizieren

Dokumente
✅ viscale-Design: nur Farben aus CSS-Token-Palette
✅ Kein mittiger Punkt (·) in Ordner- oder Dateinamen
✅ Kundendokumente: Sie-Form, kein Ausrufezeichen

Playbook
✅ Einstiegsdocs immer über Produktionsanweisung anlegen — nie frei erfinden
✅ Naming-Konvention Bindestrich — kein Punkt, kein Leerzeichen in Ordnernamen
✅ Videos-Ordner und Kundendoc-PDF-Ordner in jedem Modul vorhanden
```

---

## COMMANDS · ÜBERSICHT

| Command | Trigger | Details |
|---|---|---|
| PROJECT STARTER | "Neues Projekt: [Kunde]" | `viscale_commands.md` C1 |
| KICKOFF GUIDE | "Kickoff vorbereiten für [Kunde]" | `viscale_commands.md` C2 |
| SALES BRIEFING | "Sales-Übergabe-Briefing für [Kunde]" | `viscale_commands.md` C3 |
| WEEKLY PRÄSI | "Weekly für [Kunde]" | `viscale_commands.md` C4 |
| KUNDEN-UPLOAD | "Lies Kunden-Upload [Kunde]" | `viscale_commands.md` C5 |
| GEDÄCHTNIS UPDATE | "Projektgedächtnis aktualisieren [Kunde]" | `viscale_commands.md` C6 |
| REFERENZ QUALIFIZIEREN | "Referenz qualifizieren [Kunde]" | `viscale_commands.md` C7 |
| EINSTIEGSDOC ERSTELLEN | "Einstiegsdoc für Modul [X] erstellen" | `viscale_commands.md` C11 |

---

## DATEI-PFLEGE

| Datei | Wer | Wann |
|---|---|---|
| `SOP.md` | PM | Bei Ablaufänderungen |
| `viscale_commands.md` | PM + Claude | Bei neuen oder geänderten Commands |
| `testimonials.md` | PM | Bei Prozessänderungen im Referenz-System |
| `drive_config.md` | PM | Bei neuem Script-Deploy oder Token-Rotation |
| `drive_struktur.md` | PM | Bei jeder Strukturänderung am Kundenordner-Schema |

Alle Änderungen → Changelog-Eintrag (Drive · Delivery · 00 · Changelog).

---

## CHANGELOG

**v4.2 · Juni 2026**
- `Dokumentation`-Ordner (mit `Videos/` + Video-Übersicht-Doc) als Pflicht in `viscale/shared` ergänzt — Delivery-Videos zentral statt verstreut in Modul-Ordnern
- Ordnerstruktur-Baum und Quality Guard entsprechend aktualisiert

**v4.1 · Juni 2026**
- `drive_struktur.md` als neue Pflicht-Quelle für Customer-Ordner-Struktur in File Map + Datei-Pflege aufgenommen
- Trennt Config (Token/Endpoint) von Struktur (Soll-Schema) — Strukturänderungen ohne Apps-Script-Deploy möglich

**v4 · Juni 2026**
- File Map bereinigt: `intern_drive_script.md`, `intern_readme_tool_architektur.md`, `viscale_readme_tools.md` entfernt — ersetzt durch Skill `drive-script` + `drive_config.md`
- Kunden-Root korrigiert: alter Pfad `1eQS...` (5 Bestandsordner) raus, echter Customer-Root `0AFbFvObKGtk2Uk9PVA` (Shared Drive) authoritative
- Naming-Schema vereinheitlicht: `Kundenname / KKZ` als Standard, `KKZ - Kundenname` als Bestandsschutz
- Kunden-Substruktur an Skill-Architektur angepasst: `_kundenkontext` + Unit-Ebenen (`viscale / _kontext / intern / shared`)
- Quality Guard ergänzt: setupCustomer-Pflicht, Project-Property-Verifikation
- Drive-Script-IDs-Tabelle nach Roots, Templates und Referenz-Docs getrennt

**v3 · Mai 2026**
- Basisversion

---

*viminds · viscale® · SOP · Delivery & PM · Stand 2026-06 · v4.2*
