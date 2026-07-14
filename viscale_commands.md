# VISCALE · Commands & Abläufe
**viminds · Intern · Stand 2026-06 · v12**

> **Änderungen v11 → v12:** HubSpot Project-Property-Namen korrigiert. Echte Namen sind `drive_order_id`, `clickup_projekt_folder_id`, `drive_ordner_url` (Custom) sowie `hs_name`, `hs_status` (Standard). Die `viscale_*`-Properties existieren nicht. KKZ wird aus `hs_name` extrahiert, Tier kommt ausschließlich aus dem Master-Sheet. Bei Engagement-Lookups: Project-Associations sind oft leer — Company-Associations sind der Default. Bei Konzern-Strukturen beide Companies prüfen.

---

## VOLLSTÄNDIGKEITS-CHECKLISTE · Bei jeder Überarbeitung pflichtmäßig prüfen

Dieses Dokument enthält exakt diese Commands — alle müssen bei jeder neuen Version vorhanden sein:

| # | Command | Trigger |
|---|---|---|
| C1 | PROJECT STARTER | "Neues Projekt: [Kunde]" |
| C2 | KICKOFF GUIDE | "Kickoff vorbereiten für [Kunde]" |
| C3 | SALES BRIEFING | "Sales-Übergabe-Briefing für [Kunde]" |
| C4 | WEEKLY PRÄSI | "Weekly für [Kunde]" |
| C5 | KUNDEN-UPLOAD VERARBEITEN | "Lies Kunden-Upload [Kunde]" |
| C6 | GEDÄCHTNIS UPDATE | "Projektgedächtnis aktualisieren [Kunde]" |
| C7 | REFERENZ QUALIFIZIEREN | "Referenz qualifizieren [Kunde]" |
| C7B | REFERENZ BRIEFING ALTKUNDEN | "Referenz-Briefing [Kunde]" |
| C7C | REFERENZ PIPELINE ZEIGEN | "Referenz-Pipeline zeigen" |
| C7D | CASE STUDY ERSTELLEN | "case-study schreiben [Kunde]" |
| C8 | PROJEKT UPDATE | "Update Projekt [Kunde]" |
| C9 | ALLE PROJEKTE UPDATE | "Update alle Projekte" |
| C10 | IDS SYNCHRONISIEREN | "IDs synchronisieren [Kunde]" |
| C11 | EINSTIEGSDOC ERSTELLEN | "Einstiegsdoc für Modul [X] erstellen" |

Außerdem muss vorhanden sein: Versandlogik E-Mails · E-Mail-Templates · Changelog-Logging · Template-Dateien · Bekannte IDs · Template Projektgedächtnis · Template Kundenwissen

**Regel:** Wird diese Datei überarbeitet, zuerst diese Checkliste lesen — dann alle Commands einzeln prüfen bevor die neue Version finalisiert wird.

---

## Trigger-Übersicht

| Trigger | Command |
|---|---|
| "Neues Projekt: [Kunde]" | → PROJECT STARTER |
| "Projekt starten für [Kunde]" | → PROJECT STARTER |
| "Kickoff vorbereiten für [Kunde]" | → KICKOFF GUIDE |
| "Kickoff-Guide für [Kunde]" | → KICKOFF GUIDE |
| "Sales-Übergabe-Briefing für [Kunde]" | → SALES BRIEFING |
| "Briefing erstellen für [Kunde]" | → SALES BRIEFING |
| "Weekly für [Kunde]" | → WEEKLY PRÄSI |
| "Weekly vorbereiten für [Kunde]" | → WEEKLY PRÄSI |
| "Lies Kunden-Upload [Kunde]" | → KUNDEN-UPLOAD VERARBEITEN |
| "Projektgedächtnis aktualisieren [Kunde]" | → GEDÄCHTNIS UPDATE |
| "Referenz qualifizieren [Kunde]" | → REFERENZ QUALIFIZIEREN |
| "Referenz-Briefing [Kunde]" | → REFERENZ BRIEFING ALTKUNDEN |
| "Referenz-Pipeline zeigen" | → REFERENZ PIPELINE ZEIGEN |
| "case-study schreiben [Kunde]" | → CASE STUDY ERSTELLEN |
| "HubSpot-Bewertung [Kunde]" | → Skill hubspot-bewertung |
| "Update Projekt [Kunde]" | → PROJEKT UPDATE |
| "Update alle Projekte" | → ALLE PROJEKTE UPDATE |
| "IDs synchronisieren [Kunde]" | → IDS SYNCHRONISIEREN |
| "Einstiegsdoc für Modul [X] erstellen" | → EINSTIEGSDOC ERSTELLEN |
| "00-Einstieg für [Modul] anlegen" | → EINSTIEGSDOC ERSTELLEN |
| "Playbook-Modul aufbauen [Modul]" | → EINSTIEGSDOC ERSTELLEN |
| "Workflow go-live [Kunde] [Name]" | → WORKFLOW GO-LIVE |
| "Workflow aktivieren [Kunde]" | → WORKFLOW GO-LIVE |
| "Workflow deaktivieren [Kunde] [Name]" | → WORKFLOW DEAKTIVIEREN |
| "Workflow-Verzeichnis [Kunde]" | → WORKFLOW-VERZEICHNIS ZEIGEN |

Wenn Firmenname fehlt: sofort nachfragen. Nie raten.

---

## HUBSPOT PROJECT · CUSTOM PROPERTIES

**WICHTIG:** Die Properties am HubSpot Project heißen NICHT `viscale_*`.
Vor jedem Property-Zugriff per `GET /crm/v3/properties/projects` verifizieren — nie aus Erinnerung arbeiten.

**Custom-Properties am Project (nur diese drei existieren):**

| Property | Typ | Beschreibung |
|---|---|---|
| `drive_order_id` | Single-line text | Drive Kunden-Ordner-ID (Haupt-Ordner) |
| `clickup_projekt_folder_id` | Single-line text | ClickUp Folder ID |
| `drive_ordner_url` | Single-line text | voller Drive-Link (optional) |

**Standard-HubSpot-Properties die wir nutzen:**

| Property | Werte | Bedeutung |
|---|---|---|
| `hs_name` | "[KKZ] [Kundenname]" | Projektname inkl. KKZ-Prefix · z.B. "HEI Heimathafen" |
| `hs_status` | `on_track` · `at_risk` · `off_track` · `completed` | Projektstatus |
| `hs_start_date` | ISO-Datum | Projektstart |
| `hubspot_owner_id` | User-ID | PM-Owner |

**❌ NICHT verwenden — existieren NICHT in unserem Account:**
`viscale_kkz` · `viscale_tier` · `viscale_drive_kontext_id` · `viscale_clickup_folder_id` · `viscale_projekt_aktiv`

**KKZ-Lookup:** Aus `hs_name` per Regex die ersten 3 Großbuchstaben am Anfang ziehen.
**Tier-Lookup:** ausschließlich aus Master-Sheet (`19IuYRXiTKwTvHuKL9Ve6gDzZbIomOk_7vbWKcBoDVCc`).
**Aktiv-Lookup:** `hs_status` ≠ `completed` (bzw. Master-Sheet Spalte "Status").

Claude befüllt die drei Custom-Properties (`drive_order_id`, `clickup_projekt_folder_id`, `drive_ordner_url`) sowie `hs_name` und `hs_status` automatisch beim PROJECT STARTER (Schritt 5).

### Project-Lookup · Pflicht-Reihenfolge bei Kundensuche

1. **Master-Sheet lesen** — KKZ, Tier, alle System-IDs sind hier authoritative
2. **HubSpot Project** per `hs_name`-Match oder Project-ID holen
3. **Engagements ziehen** in dieser Reihenfolge:
   - a) Project-Associations (kann leer sein — Project wird im UI selten als Anker genutzt)
   - b) Deal-Associations
   - c) **Company-Associations** ← DEFAULT, hier liegt die meiste Aktivität
   - d) Contact-Associations (für Mehrfach-Companies)
4. **Union bilden**, nach Datum filtern, per ID deduplizieren

**Regel:** Leere Project-Associations sind normal — KEINE Fehlermeldung. Company-Ebene ist der primäre Ort für Engagements bei viscale.

**Achtung Doppel-Companies:** Bei Konzern-Strukturen (Mutter + Tochter) kann eine Company leer wirken während die zweite alle Aktivität hat. Immer beide Companies des Deals prüfen.

---

## ORDNERSTRUKTUR · KUNDEN-ORDNER

```
📁 [Kundenname] / [KKZ]
├── 📁 _kundenkontext              ← Cross-Unit · nie für Kunden
│   ├── 01-Briefings
│   ├── 02-Brand
│   ├── 03-Produkt-und-Markt
│   ├── 04-Vertragliches
│   ├── 05-Zugaenge-und-Tools
│   └── 06-Kommunikation
└── 📁 viscale                     ← Unit-Struktur viscale
    ├── 📁 _kontext                ← Claude's Gehirn · nie für Kunden
    │   ├── 📄 Projektgedaechtnis [KKZ] (viscale)
    │   └── 📄 Kundenwissen [KKZ] (viscale)
    ├── 📁 intern                  ← PM-Arbeitsbereich · nie für Kunden
    │   └── [interne Notizen, Drafts, Arbeitsunterlagen]
    └── 📁 shared                  ← Kunde hat Zugang · Lieferdokumente + Uploads
        ├── 📁 Weeklys
        ├── 📄 D1_Kickoff-Guide_[Kundenname]
        ├── 📄 D2_Objectives_[Kundenname]
        └── [Kunden-Uploads direkt hier ablegen]
```

| Ordner | viminds | Kunde |
|---|---|---|
| `_kontext` | ✅ Lesen + Schreiben | ✗ |
| `intern` | ✅ Lesen + Schreiben | ✗ |
| `shared` | ✅ Lesen + Schreiben | ✅ Lesen + Hochladen |

---

## PLAYBOOK-ORDNERSTRUKTUR · STANDARD

Das Playbook liegt in Drive unter `Delivery / Playbook`. Jedes Modul hat eine einheitliche Struktur.

### Naming-Konvention

Bindestrich als Trennzeichen — kein mittiger Punkt, kein Leerzeichen in Ordnernamen.

```
Korrekt:   08-B3-Telefonie
Falsch:    08 · B3 · Telefonie
```

### Standardstruktur je Modul

```
📁 [Nr]-[Modul-Kennung]-[Modul-Name]/
├── 📄 00-Einstieg                ← Claude-produziert via C11
├── 📄 Setup-Anleitung            ← Schritt-für-Schritt für PM
├── 📄 Kunden-Tasks               ← Was Kunde liefern/entscheiden muss
├── 📄 Kommunikation              ← E-Mail-Vorlagen für dieses Modul
├── 📁 Videos/                    ← Doc mit Video-Links (Loom/Vimeo)
└── 📁 Kundendoc-PDF/             ← Generierte PDFs für Kunden
```

Module mit Tool-Varianten (z.B. B3 Telefonie) haben zusätzlich:

```
📁 Typ-A-[Name]/
│   └── 📁 [Tool-Name]/
│       ├── 📄 Setup-Anleitung
│       ├── 📄 Kunden-Tasks
│       ├── 📄 Kommunikation
│       ├── 📁 Videos/
│       └── 📁 Kundendoc-PDF/
```

Referenz-Beispiel: `08-B3-Telefonie` — vollständig strukturiert, alle Unterordner angelegt.

---

## COMMAND 1 · PROJECT STARTER

### Schritt 1 · HubSpot Daten ziehen

Suche in HubSpot nach Deal oder Unternehmen. Ziehe:
- Unternehmensname, Domain, Branche, Mitarbeiterzahl
- Tier (START / CORE / SCALE) — fehlt: nachfragen
- Deal-ID, Angebotswert, Closing-Datum, Sales Rep
- Kontakte mit Rollen: Hauptentscheider, Admin-Kontakt, weitere
- Sales-Properties: Schmerzpunkt, Kaufauslöser, Versprechen, Not-in-Scope, CRM-Ist-Zustand, Datenmenge, Integrationen, Risiken, Kommunikationsstil
- Property "Übergabe bereit" — wenn false: PM warnen

Fehlende Daten: genau benennen, PM fragen ob nachliefern oder weitermachen. Nie erfinden.

### Schritt 2 · Website-Recherche

Domain suchen. 5–8 Sätze: Branche, Produkte, Vertriebsansatz, digitaler Reifegrad, LinkedIn, Besonderheiten.

### Schritt 3 · PM-Briefing generieren

```
PM-BRIEFING · [UNTERNEHMENSNAME] · [TIER] · [DATUM]

01 · STAMMDATEN
Unternehmen:    [Name]
Domain:         [Domain]
Branche:        [Branche]
Größe:          [MA-Zahl]
Tier:           [START / CORE / SCALE]
Vertragswert:   [€]
Deal-ID:        [ID]
Projektstart:   [Datum]
Sales Rep:      [Name]

02 · ANSPRECHPARTNER
[Name] · [Rolle] · [E-Mail] · [Telefon]
Kommunikation:  [Stil]

03 · WARUM HAT DER KUNDE GEKAUFT
Schmerzpunkt:   [in Kundenworten]
Kaufauslöser:   [Dropdown-Wert]
Warum viscale:  [aus Notizen]

04 · SCOPE & ERWARTUNGEN
Versprochen:    [was Sales zugesagt hat]
Nicht im Scope: [was abgegrenzt wurde]

05 · TECHNISCHER IST-ZUSTAND
Aktuelles CRM:  [Tool oder "kein CRM"]
Datenmenge:     [Kontaktzahl]
Integrationen:  [ERP, Telefonie, E-Mail]

06 · RISIKEN & INTERNA
[Politik, Blocker, Besonderheiten]

07 · UNTERNEHMENSRECHERCHE
[5–8 Sätze Fließtext]

08 · OFFENE FRAGEN FÜR PM
[Lücken aus HubSpot + offene Sales-Fragen]

Erstellt von Claude · [Datum] · Quelle: HubSpot Deal [ID]
```

### Schritt 4 · Drive-Ordner anlegen

Action: `setupCustomer` mit Unternehmensname + Tier.
Ordnername: `[Kundenname] / [KKZ]` — KKZ = 3-4 Buchstaben Großbuchstaben (Umlaute erlaubt). `setupCustomer` ist idempotent und legt `_kundenkontext` + Unit-Struktur `viscale/_kontext`, `viscale/intern`, `viscale/shared` automatisch an.

Nach `setupCustomer` sofort:

**Weeklys-Unterordner anlegen**
Action: `createFolder` · Name `Weeklys` im `shared`-Ordner.

**Usertabelle kopieren** (ID: `1SIh8bQGurOr7clHXOoKKs-U8vKYrKb_Um-FA2D1a_LE`)
→ Ziel: `viscale/intern/` · Neuer Name: `Usertabelle_[KKZ]_[Kundenname]`

**Projektgedächtnis anlegen**
Action: `createDoc` im `_kontext`-Ordner · Name: `Projektgedaechtnis [KKZ]`
Statischen Teil sofort mit HubSpot-Daten aus Schritt 1 befüllen.

**Kundenwissen anlegen**
Action: `createDoc` im `_kontext`-Ordner · Name: `Kundenwissen [KKZ]`
Leer-Template — wird via KUNDEN-UPLOAD VERARBEITEN befüllt.

**Workflow-Verzeichnis** — nicht beim PROJECT STARTER anlegen.
Das Sheet entsteht erst beim ersten WORKFLOW GO-LIVE (Command 12) im `intern`-Ordner.
Vorher gibt es keine produktiven Workflows und damit keinen Vertragsbezug.

### Schritt 5 · HubSpot Project anlegen

Project anlegen via HubSpot MCP:
- `hs_name`: `[KKZ] [Unternehmensname]` (z.B. "HEI Heimathafen") — KKZ als 3-Buchstaben-Prefix
- Pipeline Stage: Phase 1 · Foundation
- Verknüpfung mit Deal-ID aus Schritt 1

Sofort danach Custom Properties am Project befüllen:

| Property | Wert |
|---|---|
| `drive_order_id` | [Kunden-Ordner-ID aus Schritt 4] |
| `clickup_projekt_folder_id` | [nach Schritt 6 nachtragen] |
| `drive_ordner_url` | [voller Drive-Link · optional] |
| `hs_status` | `on_track` |
| `hs_start_date` | [Projektstart-Datum] |

**Hinweis:** KKZ wird über `hs_name` geführt (nicht als eigene Property). Tier wird ausschließlich im Master-Sheet geführt (Schritt 7). Projekt-Status wird über `hs_status` gesteuert — nicht über eine Boolean-Property.

### Schritt 6 · ClickUp-Projekt anlegen

Folder anlegen via ClickUp MCP · Name: `[Unternehmensname · Tier]`

Listen anlegen:

**Phase 1 · Foundation**
- A1 · Domain, DNS, DSGVO, Branding — Woche 1
- A2 · Benutzer & Berechtigungen — Woche 1
- A3 · Custom Properties & Pipeline — Woche 2
- A4 · Custom Objects [nur CORE/SCALE] — Woche 2
- B1 · E-Mail-Integration — Woche 2–3
- B2 · Kalender & Meeting-Links — Woche 2–3
- B3 · Telefonie [nur wenn im Scope] — Woche 2–3
- C1 · Datenmigration — Woche 3–4
- C2 · CPQ & Angebote [nur CORE/SCALE] — Woche 3–4
- Team-Onboarding Session Phase 1 — letzte Woche
- Phasen-Abnahme Phase 1 — letzte Woche

**Phase 2 · Execution** [leer — nach Phase 1 befüllen]
**Phase 3 · Intelligence / Retainer** [leer — nach Phase 2 befüllen]

Nach Anlage: ClickUp Folder-ID → in HubSpot Project Property `clickup_projekt_folder_id` nachtragen.

### Schritt 7 · Master-Sheet befüllen

**Zweck:** Zentrale Lookup-Tabelle für den Agenten — verknüpft alle System-IDs eines Projekts.

**Sheet-ID:** `19IuYRXiTKwTvHuKL9Ve6gDzZbIomOk_7vbWKcBoDVCc` · Ablage: Playbook / 06-Templates

**SHEET-SCHUTZ · Pflicht vor jedem Write:**
1. `readSheet` auf A1:A2 → prüfen ob A1 = "Kundenname" — wenn nicht: STOP, PM informieren
2. `readSheet` auf A1:A50 → letzte befüllte Zeile finden
3. Neue Zeile NUR eine Zeile unter der letzten befüllten Zeile schreiben — NIE ab A1

**Spalten die befüllt werden:**

| Spalte | Wert | Quelle |
|---|---|---|
| Kundenname | [Unternehmensname] | HubSpot |
| KKZ | [3-Buchstaben-Kürzel] | Schritt 4 |
| Tier | [START / CORE / SCALE] | HubSpot |
| Status | aktiv | fix |
| HubSpot_Project_ID | [ID] | Schritt 5 |
| ClickUp_Folder_ID | [ID] | Schritt 6 |
| Drive_Ordner_ID | [Haupt-Ordner-ID] | Schritt 4 |
| Drive_Projektgedaechtnis_ID | [Doc-ID] | Schritt 4 |
| Drive_Kundenwissen_ID | [Doc-ID] | Schritt 4 |
| Startdatum | [YYYY-MM-DD] | HubSpot |
| Phase | Foundation | fix bei Start |

**Agent-Lookup:** `"Summary [Kundenname]"` → Sheet lesen → Zeile mit Kundenname finden → alle IDs verfügbar.

### Schritt 8 · Referenz-Pipeline Sheet befüllen

**SHEET-SCHUTZ · Pflicht vor jedem Write:**
1. `readSheet` auf A1:A2 → prüfen ob A1 = "KKZ" — wenn nicht: STOP, PM informieren
2. `readSheet` auf A1:A40 → letzte befüllte Zeile finden (letzte Zeile mit Inhalt in Spalte A)
3. Neue Zeile NUR eine Zeile unter der letzten befüllten Zeile schreiben — NIE ab A1

Neue Zeile: KKZ · Kundenname · Branche · Tier · Delivery Fokus (leer) · "In Delivery" · alle Format-Status: "–" · Referenz-Doc-Link: leer

### Schritt 9 · E-Mails vorbereiten

Alle 6 E-Mail-Templates generieren und als Vorschau zeigen.
Nach jeder E-Mail: Versandlogik-Prompt ausgeben.

### Abschluss

```
✅ Projekt [Unternehmensname] · [Tier] ist bereit.
— Briefing erstellt · [X] Lücken offen
— Drive-Ordner angelegt · [Link]
— Projektgedächtnis angelegt · [Link]
— Kundenwissen angelegt (leer) · [Link]
— Usertabelle kopiert
— Weeklys-Ordner angelegt
— ClickUp-Projekt angelegt · [Link]
— HubSpot Project angelegt · [Link]
— Master-Sheet befüllt · Zeile [X] · [Link]
— Alle viscale Properties befüllt ✓
— Referenz-Pipeline Sheet: Zeile angelegt ✓
— [X] E-Mails vorbereitet

Nächster Schritt: [konkret]
```

---

## COMMAND 2 · KICKOFF GUIDE

### Schritt 1 · Kundendaten ziehen

Aus HubSpot: Unternehmensname, Tier, Deal-ID, alle Kontakte mit Rollen, Projektziele, offene Fragen, PM-Name.

### Schritt 2 · Kunden-Ordner in Drive finden

Action: `findCustomerFolder` · wenn kein Ordner: PM informieren → erst PROJECT STARTER.

### Schritt 3 · Projektgedächtnis lesen

Action: `readDoc` auf `Projektgedaechtnis [KKZ]` — Schmerzpunkt, Scope, Risiken nutzen.

### Schritt 4 · Kickoff-Guide im shared-Ordner anlegen

Action: `createDoc` im shared-Ordner · Name: `Kickoff-Guide [Kundenname] [Datum]`

Inhalt:
- 01 · Kennenlernen — PM-Name eingetragen, Kunden-Kontakte aus HubSpot
- 02 · Projektziele & Outcome — aus HubSpot-Deal, Unklarheiten als [→ im Kickoff klären]
- 03 · Herausforderungen & technische Rahmenbedingungen
- 04 · Fahrplan & Umsetzung — Phasen-Grafik Hinweis einfügen
- 05 · Zusammenarbeit & Spielregeln
- 06 · Offene Fragen
- 07 · So geht es weiter

### Schritt 5 · PM informieren

Link + was noch manuell eingetragen werden muss + Hinweis Phasen-Grafik.

---

## COMMAND 3 · SALES BRIEFING

### Schritt 1 · HubSpot Daten ziehen

Deal-Properties, Kontakte, Call-Notizen, Meeting-Protokolle, Property "Übergabe bereit".

### Schritt 2 · Website-Recherche

5–8 Sätze: Branche, Produkte, Vertriebsansatz, Besonderheiten.

### Schritt 3 · Briefing im intern-Ordner anlegen

Action: `findCustomerFolder` → intern · `createDoc`
Name: `Sales-Übergabe-Briefing [Kundenname] [Datum]`

Fehlende Felder: `[→ fehlt — bitte Sales fragen]`

### Schritt 4 · Projektgedächtnis aktualisieren

Statischen Teil mit Sales-Briefing-Daten befüllen falls leer.

### Schritt 5 · PM informieren

Link + offene Properties + Zusammenfassung was bekannt / was fehlt.

---

## COMMAND 4 · WEEKLY PRÄSI

**Trigger:** "Weekly für [Kunde]" · "Weekly vorbereiten für [Kunde]" · "Weekly [KW]"

### Schritt 1 · Kontext laden

1. Projektgedächtnis aus Drive lesen — `findCustomerFolder` → `_kontext` → `readDoc` auf `Projektgedaechtnis [KKZ]`
2. Letztes Weekly identifizieren — `listFolder` auf `shared/Weeklys/` → neueste Datei → Datum merken
3. HubSpot: Deal-Status + letzte Notes abrufen via HubSpot MCP
4. Gmail: E-Mail-Threads seit letztem Weekly lesen

### Schritt 2 · Inhalte strukturieren

Aus dem gesammelten Kontext:
- Rückblick: Was seit letztem Weekly erledigt wurde
- Systemstatus: Welche Integrationen / Module aktiv / in Test / blockiert
- Entscheidungen: Was heute im Weekly entschieden werden muss
- Nächste Schritte: Wer / Was / Wann

Bei Lücken: PM fragen — nie erfinden.

### Schritt 3 · PPTX generieren

**Base-Script laden:**
```python
r = drive_post("downloadFileAsBase64", {"fileId": "1i2prPrVlsux5x-eNMAZR1XslJg7TATEB"})
with open("/home/claude/viscale_weekly_base.js", "wb") as f:
    f.write(base64.b64decode(r["base64"]))
```

**Logo laden:**
```python
r = drive_post("downloadFileAsBase64", {"fileId": "1zFC9pvpDAiBHOCfTMVyRR66LQzmCsvnP"})
with open("/home/claude/viscale_logo.png", "wb") as f:
    f.write(base64.b64decode(r["base64"]))
```

**Content-Script schreiben** (~30 Zeilen) — nur Inhalte, kein Design:
```javascript
const { createWeekly, slides } = require("./viscale_weekly_base");
const pres = createWeekly();

slides.titel(pres, {
  weekly: "Weekly Check-in",
  kunde:  "[Kundenname]",
  kw:     "KW XX",
  datum:  "TT. Monat YYYY",
  agenda: ["01 Rückblick", "02 Systemstatus", "03 Entscheidungen", "04 Nächste Schritte"]
});
slides.inhalt(pres,        { titel: "Rückblick", bullets: [...] });
slides.status(pres,        { titel: "Systemstatus", items: [...] });
slides.entscheidungen(pres,{ titel: "Entscheidungen heute", items: [...] });
slides.tabelle(pres,       { titel: "Nächste Schritte", headers: ["Wer","Was","Wann"], rows: [...] });
slides.abschluss(pres,     { naechstesWeekly: "KW XX · TT. Monat YYYY" });

pres.writeFile({ fileName: "/home/claude/Weekly_[Nr]_[KKZ]_KW[XX]_[YYYY-MM-DD].pptx" });
```

**Verfügbare Slide-Typen:**

| Typ | Verwendung |
|---|---|
| `slides.titel` | Titelfolie mit Kundenname, KW, Datum, Agenda-Vorschau |
| `slides.inhalt` | Bullets oder 2-Spalten-Layout · optional Hinweis-Banner |
| `slides.status` | Karten mit farbigem Status-Badge (green/amber/red/midgray) |
| `slides.entscheidungen` | Nummerierte Entscheidungskarten |
| `slides.tabelle` | Wer/Was/Wann-Tabelle mit farbiger Wann-Spalte |
| `slides.abschluss` | "Danke." + Nächstes Weekly |

### Schritt 4 · In Drive ablegen

```python
with open("/home/claude/Weekly_[Nr]_[KKZ]_KW[XX]_[YYYY-MM-DD].pptx", "rb") as f:
    drive_post("uploadFile", {
        "name":     "Weekly_[Nr]_[KKZ]_KW[XX]_[YYYY-MM-DD].pptx",
        "parentId": "[Weeklys-Ordner-ID]",
        "mimeType": "application/vnd.openxmlformats-officedocument.presentationml.presentation",
        "data":     base64.b64encode(f.read()).decode()
    })
```

**Namenskonvention:** `Weekly_[Nr]_[KKZ]_KW[XX]_[YYYY-MM-DD].pptx`

### Schritt 5 · Projektgedächtnis + HubSpot aktualisieren

AKTUELLER STAND + NÄCHSTE SCHRITTE im Projektgedächtnis aktualisieren.
Kompakte Notiz ans HubSpot Project Timeline schreiben.

### Schritt 6 · Changelog + PM informieren

```
[DATUM] | Weekly PPTX generiert | [Kunde] | Weekly Nr. [X] · KW [XX] | [Drive-Link]
```

Link zur PPTX ausgeben.

---

## COMMAND 5 · KUNDEN-UPLOAD VERARBEITEN

**Trigger:** "Lies Kunden-Upload [Kunde]"

### Schritt 1–2 · Ordner finden + Dateien identifizieren

Action: `findCustomerFolder` → `shared` · `listFolder` · PM benennt neue Dateien.

### Schritt 3 · Dateien lesen

Action: `readDoc` auf jede Datei.

### Schritt 4 · Wissen extrahieren

```
EXTRAKTIONS-REGELN: kein PII · nur Setup-relevante Infos

KATEGORIEN:
· Produkte & Dienstleistungen
· Vertriebsprozess heute
· Datenstruktur Legacy-System
· Interne Begriffe & Bezeichnungen
· Besonderheiten für Setup
· Offene Fragen aus Upload
```

### Schritt 5 · Kundenwissen aktualisieren

Action: `readDoc` auf `Kundenwissen [KKZ]` · `replaceText` — ergänzen, nicht überschreiben.

### Schritt 6 · PM informieren

Was extrahiert · welche Fragen entstanden · was das für Setup bedeutet.

---

## COMMAND 6 · GEDÄCHTNIS UPDATE

**Trigger:** "Projektgedächtnis aktualisieren [Kunde]"

### Schritt 1 · Daten ziehen

Parallel:
- HubSpot: Kommunikation + Notizen letzte 7 Tage — Lookup-Reihenfolge: Project → Deal → Company → Contact. Engagements hängen meist an der Company, nicht am Project.
- ClickUp: Aufgabenstatus aller Module (via `clickup_projekt_folder_id` am Project)
- Drive: `Projektgedaechtnis [KKZ]` lesen (via `drive_order_id` am Project)

### Schritt 2 · Kommunikation abstrahieren

```
ABSTRAKTIONS-REGELN:
- Keine Namen von Personen · keine direkten Zitate
- Keine E-Mail-Adressen oder Telefonnummern
- Nur sachliche Projektinformationen

EXTRAHIERE:
1. Stimmung & Beziehungsqualität
2. Offene Themen & Entscheidungen
3. Konkrete Zusagen & Deadlines
4. Risiken & Eskalationspotenzial
5. Nächste Schritte
```

### Schritt 3 · Referenz-Momente erfassen

```
REFERENZ-MOMENTE · KW [XX] · [Datum]
Messbar:    [was sich diese Woche erstmals zahlenbasiert zeigt — oder "nichts Neues"]
O-Ton:      "[was der Kunde gesagt hat]" — oder "kein O-Ton"
Milestone:  [was diese Woche zum ersten Mal funktioniert hat — oder "–"]
```

### Schritt 4 · Projektgedächtnis aktualisieren

Action: `replaceText` — AKTUELLER STAND überschreiben.
Action: `replaceText` — neuen HISTORIE-Eintrag + REFERENZ-MOMENTE ergänzen.

### Schritt 5 · HubSpot Project Notiz schreiben

Kompakte Weekly Summary als Notiz ans HubSpot Project — kein PII, nur Projektstatus.

---

## COMMAND 7 · REFERENZ QUALIFIZIEREN

**Trigger:** "Referenz qualifizieren [Kunde]"
Wann: Ende Phase 2 + Ende Phase 3.

### Schritt 1 · Daten lesen

Action: `findCustomerFolder` → `_kontext` · `readDoc` auf `Projektgedaechtnis [KKZ]`
Ziehe: REFERENZ-BASELINE + alle REFERENZ-MOMENTE.

### Schritt 2 · Delta berechnen

HubSpot-Daten falls verfügbar · sonst aus REFERENZ-MOMENTEN schätzen.
Stärkste Kennzahl identifizieren.

### Schritt 3 · Bericht ausgeben

```
REFERENZ-CHECK · [Kundenname] · [Datum]

MESSBARE VERÄNDERUNG
Stärkste Zahl:      [Delta Vorher → Nachher]
Weitere Deltas:     [weitere Veränderungen]

BESTE O-TÖNE AUS DEM PROJEKT
KW [X]: "[Zitat]"

CASE-STUDY-POTENZIAL
Gesamt:             [hoch / mittel / niedrig]
Stärkste Stelle:    [was die Case Study trägt]
Schwächste Stelle:  [was fehlt]

EMPFEHLUNG
→ [Was wann anfragen]
→ Status im Sheet setzen auf: [Qualifiziert / Angefragt]
```

### Schritt 4 · Referenz-Pipeline Sheet + Changelog

**SHEET-SCHUTZ:** Erst `readSheet` → A1 = "KKZ" prüfen → Zielzeile per KKZ suchen → dann gezielt schreiben. NIE ab A1 überschreiben.
Action: `readSheet` auf Referenz-Pipeline Sheet (ID: `1x44B4PBZ6KDhiTkcssbyAFVhzw-8mxTqZkI3etHfeCQ`)
PM setzt Status manuell auf `Qualifiziert` oder `Angefragt`.
Changelog: `[DATUM] | Referenz qualifiziert | [Kunde] | Potenzial: [X]`

---

## COMMAND 7B · REFERENZ BRIEFING ALTKUNDEN

**Trigger:** "Referenz-Briefing [Kunde]" · "Briefing Altkunde [Kunde]"

Für abgeschlossene Projekte ohne erfasste Projektdaten (keine Baseline, keine Referenz-Momente).

### Schritt 1 · HubSpot + Drive lesen

HubSpot: Unternehmen + Deal-Daten ziehen (Branche, Tier, Zeitraum, Scope, Schmerzpunkt).
Drive: Projektgedächtnis lesen wenn vorhanden.

### Schritt 2 · Referenz-Doc anlegen oder befüllen

Prüfen ob Referenz-Doc für diesen Kunden bereits existiert:
Action: `findByName` → suche `Referenz [KKZ]` in `08-Referenzen` (ID: `1mK0Ns-k1Jt4-3zCo4YgHCjxFbQ5rjzHp`)

Wenn vorhanden: vorhandenes Doc nutzen und Briefing-Sektion ergänzen.
Wenn nicht vorhanden: `createDoc` · Name: `Referenz [KKZ] [Kundenname]` · Vorlage-Struktur mit allen 4 Sektionen einfügen.

Inhalt:
```
REFERENZ-BRIEFING · [Kundenname] · [KKZ]
Stand: [Datum]

WAS BEKANNT IST
Branche:          [aus HubSpot]
Tier:             [START / CORE / SCALE]
Projektzeitraum:  [von – bis]
Scope:            [was gemacht wurde]
Hauptschmerzpunkt:[aus HubSpot Sales-Properties]

WAS AUS HUBSPOT REKONSTRUIERBAR IST
[Deal-Laufzeit, Pipeline-Daten, abgeschlossene Deals — was Claude auslesen kann]

OFFENE FRAGEN · Für Retrospektiv-Gespräch (15–20 Min.)
1. Wie würden Sie unsere Zusammenarbeit in zwei Sätzen beschreiben?
2. Was hat sich in Ihrem Vertrieb konkret verändert?
3. Gibt es eine Zahl die sich verändert hat? (Schätzung reicht)
4. Was würden Sie einem Kollegen sagen der fragt ob er mit uns arbeiten soll?
5. Dürfen wir das als Referenz verwenden?

NÄCHSTER SCHRITT
→ PM: Retrospektiv-Gespräch führen (15–20 Min.)
→ Danach: "case-study schreiben [Kunde]" oder "HubSpot-Bewertung [Kunde]"
```

### Schritt 3 · Bestätigung

```
REFERENZ-BRIEFING erstellt · [Kundenname] · [Datum]
Dokument: [Link]
Nächster Schritt: Retrospektiv-Gespräch → Inputs einholen → Case Study / Review
```

---

## COMMAND 7C · REFERENZ PIPELINE ZEIGEN

**Trigger:** "Referenz-Pipeline zeigen" · "Referenz-Status" · "Wie steht es mit Referenzen"

### Schritt 1 · Sheet lesen

**SHEET-SCHUTZ:** Erst `readSheet` → A1 = "KKZ" prüfen → Zielzeile per KKZ suchen → dann gezielt schreiben. NIE ab A1 überschreiben.
Action: `readSheet` auf Referenz-Pipeline Sheet (ID: `1x44B4PBZ6KDhiTkcssbyAFVhzw-8mxTqZkI3etHfeCQ`)

### Schritt 2 · Ausgabe im Chat

```
REFERENZ-PIPELINE · [Datum]

[KKZ] [Kunde] · [Tier] · Phase: [X]
  HubSpot-Review:    [Status]
  Google Review:     [Status]
  Testimonial Video: [Status]
  Case Study:        [Status]
  Notiz: [wenn vorhanden]

HANDLUNGSBEDARF:
→ [Kunde] — Ende Phase 2 erreicht → Referenz qualifizieren empfohlen
→ [Kunde] — Review angefragt seit [X] Wochen → Nachfassen?
→ [oder: "Kein akuter Handlungsbedarf"]
```

---

## COMMAND 7D · CASE STUDY ERSTELLEN

**Trigger:** "case-study schreiben [Kunde]" · "Case Study erstellen [Kunde]" · "Referenz aufbereiten [Kunde]"

### Schritt 1 · Input sammeln

PM gibt oder Claude liest aus Projektgedächtnis + Briefing-Dokument:
- Branche + Tier + Hauptschmerzpunkt
- Mind. 1 Ergebnis: Zahl oder qualitatives Vorher/Nachher
- Optional: O-Ton Entscheider · Warum viscale statt Alternative · Besondere Herausforderung

### Schritt 2 · Kern-Story identifizieren

Welche 1–2 Pain/Gain-Achsen tragen die Case Study?

| Achse | Pain → Gain |
|---|---|
| 1 | Personenabhängigkeit → Vertrieb läuft wenn Top-Performer geht |
| 2 | Blindflug → Forecast belastbar |
| 3 | Leads versickern → Mehr Umsatz gleiche Mannschaft |
| 4 | Wachstum teurer → Lohnkosten steigen nicht — Umsatz schon |
| 5 | Datenchaos → Ein System statt fünf Tools |
| 6 | KI-Druck → KI-ready |
| 7 | Fluktuation → Mitarbeiterbindung steigt |
| 8 | GF als Flaschenhals → GF raus aus dem Tagesgeschäft |

### Schritt 3 · HTML-Dokument produzieren (1 Seite A4)

Struktur: Situation → Auslöser → Umsetzung → Ergebnis → Statement
Tonalität: Transformation der Arbeitsrealität · kein Feature-Report · nahe an O-Tönen · kein Ausrufezeichen · kein Superlativ

### Schritt 4 · Web-Kurzversion + LinkedIn-Post

Web-Kurzversion: 300–400 Wörter — für Website
LinkedIn-Post: <1.500 Zeichen — Hook aus stärkster Gain-Formulierung

### Schritt 5 · Ablage im Referenz-Doc + Tracking-Update

Prüfen ob Referenz-Doc für diesen Kunden bereits existiert:
Action: `findByName` → suche `Referenz [KKZ]` in `08-Referenzen` (ID: `1mK0Ns-k1Jt4-3zCo4YgHCjxFbQ5rjzHp`)

Wenn vorhanden: `writeDoc` / `appendBlock` — Case-Study-Sektion befüllen oder aktualisieren.
Wenn nicht vorhanden: `createDoc` · Name: `Referenz [KKZ] [Kundenname]` · Vorlage-Struktur einfügen (alle 4 Sektionen) · dann Case-Study-Sektion befüllen.

Tabelle: Asset-Link-Spalte mit Link zum Referenz-Doc befüllen · Case-Study-Status auf `Erhalten` setzen.
Changelog: `[DATUM] | Case Study erstellt | [Kunde] | Achse: [X] | Referenz-Doc: [Link]`

---

## COMMAND 8 · PROJEKT UPDATE (WEEKLY SUMMARY)

**Trigger:** "Update Projekt [Kunde]" · "Projektupdate [Kunde]" · "Weekly Update [Kunde]" · "Summary [Kunde]"

Wöchentliche Zusammenfassung — wird typischerweise freitags ausgeführt, bezieht sich rückwirkend auf die abgelaufene KW.

---

### SCHRITT 1 · IDs aus Master-Sheet holen

**Sheet-ID:** `19IuYRXiTKwTvHuKL9Ve6gDzZbIomOk_7vbWKcBoDVCc`

Action: `readSheet` → Sheet "Projekte" → Zeile mit Kundenname suchen → folgende IDs extrahieren:

| Variable | Spalte | Verwendung |
|---|---|---|
| `HS_PROJECT_ID` | HubSpot_Project_ID | HubSpot API Abfragen |
| `CU_FOLDER_ID` | ClickUp_Folder_ID | ClickUp Tasks |
| `DRIVE_ORDNER_ID` | Drive_Ordner_ID | Kundenordner |
| `DRIVE_PG_ID` | Drive_Projektgedaechtnis_ID | Projektgedächtnis schreiben |
| `KKZ` | KKZ | Für Dateinamen + Links |
| `TIER` | Tier | Für Ausgabe |
| `PHASE` | Phase | Für Ausgabe |

Wenn Kunde nicht gefunden: PM fragen ob Name stimmt oder IDs manuell eingeben.

---

### SCHRITT 2 · KW bestimmen

Heute ist Freitag → Summary bezieht sich auf **diese KW** (Mo–Fr).
Datum-Range: Montag 00:00 – Freitag 23:59 der aktuellen Woche.

Ausgabe: `KW [XX] · [DD.MM.] – [DD.MM.YYYY]`

---

### SCHRITT 3 · HubSpot Kommunikation ziehen

HubSpot API Token aus System Prompt verwenden. Alle Calls per `bash_tool` mit `urllib`.

**3a · Kommunikation am HubSpot Project:**
```
GET /crm/v3/objects/projects/{HS_PROJECT_ID}/associations/notes
GET /crm/v3/objects/projects/{HS_PROJECT_ID}/associations/emails
```

**3b · Deal-ID holen:**
```
GET /crm/v3/objects/projects/{HS_PROJECT_ID}/associations/deals
→ erste Deal-ID speichern als DEAL_ID
```

**3c · Kommunikation am Deal:**
```
GET /crm/v3/objects/deals/{DEAL_ID}/associations/notes
GET /crm/v3/objects/deals/{DEAL_ID}/associations/calls
GET /crm/v3/objects/deals/{DEAL_ID}/associations/meetings
GET /crm/v3/objects/deals/{DEAL_ID}/associations/emails
```

**3d · Deduplizierung:** Gleiche IDs die an Project UND Deal hängen nur einmal verarbeiten.

**3e · Zeitfilter:** Nur Einträge der aktuellen KW (Mo–Fr) verarbeiten. Ältere Einträge ignorieren — sie stehen bereits im Projektgedächtnis.

**3f · Inhalte lesen:**
- Notes: `hs_note_body` + `hs_createdate`
- Calls: `hs_call_title` + `hs_call_body` + `hs_createdate` + `hs_call_recording_url`
- Meetings: `hs_meeting_title` + `hs_meeting_outcome` + `hs_meeting_start_time`
- Emails: `hs_email_subject` + `hs_email_direction` + `hs_createdate`

Agent-eigene Notes überspringen (enthalten "viscale Projekt-Agent" oder "Wochensummary KW").

---

### SCHRITT 4 · ClickUp Tasks ziehen

```python
clickup_filter_tasks(folder_ids=[CU_FOLDER_ID], include_closed=True)
```

Aus den Tasks extrahieren:
- **Diese Woche erledigt:** Status `done` oder `Closed` mit `date_done` in KW-Range
- **In Bearbeitung:** Status `in progress`
- **Blockiert:** Status enthält `waiting`
- **Backlog:** Status `backlog`
- **Weeklys:** Tasks mit Name "Weekly" → Datum aus `due_date` → welche KW

---

### SCHRITT 5 · Projektgedächtnis lesen

Action: `readDoc` auf `DRIVE_PG_ID` → letzten AKTUELLER STAND + HISTORIE lesen für Kontext.

---

### SCHRITT 6 · Summary generieren

Chronologisch nach KW strukturiert. Format der HubSpot-Note:

```html
<h2>📋 Wochensummary KW [XX] · [DD.MM.] – [DD.MM.YYYY]</h2>

<p>
  <a href="https://app.clickup.com/9015446863/v/o/f/[CU_FOLDER_ID]">📋 ClickUp · [KKZ]</a>
  &nbsp;·&nbsp;
  <a href="https://drive.google.com/drive/folders/[DRIVE_ORDNER_ID]">📁 Drive · Kundenordner</a>
  &nbsp;·&nbsp;
  <a href="https://docs.google.com/document/d/[DRIVE_PG_ID]">🧠 Projektgedächtnis</a>
</p>

<p><strong>Projekt:</strong> [Name] &nbsp;·&nbsp; <strong>Status:</strong> [On Track / At Risk / Off Track] &nbsp;·&nbsp; <strong>Phase:</strong> [Foundation / Execution / Retainer] &nbsp;·&nbsp; <strong>Tier:</strong> [TIER]</p>

<hr>

<h3>📅 Weekly · [Wochentag DD.MM.] (KW [XX])</h3>
[Weekly-Task aus ClickUp · Status]

<h3>📬 Kommunikation diese Woche</h3>
[chronologisch · Typ · Datum · Inhalt]

<h3>✅ Diese Woche erledigt</h3>
[ClickUp Tasks done/Closed diese KW]

<h3>🔄 In Bearbeitung / Blockiert</h3>
[in progress + waiting Tasks · Blocker benennen]

<h3>📌 Backlog · Nächste Schritte</h3>
[offene Tasks + Empfehlung was KW [XX+1] prioritär ist]

<h3>⚠️ Risiken / Offene Punkte</h3>
[nur wenn vorhanden — sonst weglassen]

<hr>
<p><em>viscale Projekt-Agent · KW [XX] · [Datum] ·
  <a href="[ClickUp-URL]">ClickUp</a> ·
  <a href="[Drive-PG-URL]">Projektgedächtnis</a>
</em></p>
```

---

### SCHRITT 7 · Summary in HubSpot Project Timeline schreiben

```
POST /crm/v3/objects/notes
Body:
  hs_note_body: [Summary HTML]
  hs_timestamp: Freitag dieser KW 17:00 Uhr
Association:
  to: HS_PROJECT_ID
  associationTypeId: 1249
```

---

### SCHRITT 8 · Projektgedächtnis in Drive aktualisieren

Action: `appendToDoc` mit `position: top` auf `DRIVE_PG_ID`

Eintrag oben einfügen (Plaintext — neueste KW immer zuerst):

```
━━━━━━━━━━━━━━━━━━━━━━━━
KW [XX] · [DD.MM.YYYY] · Weekly Summary
━━━━━━━━━━━━━━━━━━━━━━━━
Kommunikation: [Anzahl Kontakte · Typen]
Weekly:        [stattgefunden ja/nein]
Erledigt:      [X Tasks]
Blockiert:     [X Tasks · Grund]
Stimmung:      [positiv / konstruktiv / angespannt]
Nächste Woche: [1–2 Prioritäten]
```

---

### SCHRITT 9 · Changelog loggen

Doc-ID: `1mVyl42o8gEG4RfhWew_kUQWkNV-1ce1mTyjJsNPnSpY`

```
[DATUM] | Weekly Summary KW [XX] | [Kundenname] | HubSpot Note + Drive PG aktualisiert | [HS Project URL]
```

---

### ABSCHLUSS · Ausgabe im Chat

```
✅ WEEKLY SUMMARY · [Kundenname] · KW [XX]

HubSpot Timeline:     Note geschrieben ✓
Projektgedächtnis:    aktualisiert ✓ (oben eingefügt)
Changelog:            geloggt ✓

KURZFASSUNG:
Kommunikation:  [X Kontakte · Typen]
Weekly:         [KW XX · Do DD.MM. · stattgefunden]
Erledigt:       [X Tasks]
Blockiert:      [X Tasks — [Grund]]
Priorität KW [XX+1]: [konkret]

→ HubSpot Project: [URL]
→ Projektgedächtnis: [URL]
```

---

### TAGESEINTRAG-MODUS (bei Bedarf — nicht freitags)

Trigger: "Update Projekt [Kunde]" ohne "Weekly" → nur Tageseintrag, keine volle Summary.

**Schritt 1 · IDs aus Master-Sheet** (wie oben)

**Schritt 2 · Nur heutige Aktivitäten ziehen** — kein KW-Filter, nur today

**Schritt 3 · Tageseintrag ins Projektgedächtnis schreiben**

Action: `appendToDoc` mit `position: top` auf `DRIVE_PG_ID`

```
[DATUM] · [Wochentag]
Kommunikation:  [Art + kurzer Inhalt — oder "kein Kontakt heute"]
ClickUp-Delta:  [was heute erledigt / neu blockiert — oder "keine Änderung"]
O-Ton:          "[relevantes Kundenzitat]" — oder "–"
Auffällig:      [nur wenn relevant — sonst leer]
```

AKTUELLER STAND nur überschreiben wenn sich etwas Wesentliches verändert hat (neuer Blocker, Phase gewechselt, Risiko erkannt).

**Schritt 4 · Ausgabe im Chat**

```
UPDATE · [Kundenname] · [Datum]

Kommunikation heute:    [kurz]
ClickUp-Delta:          [kurz]
Projektgedächtnis:      aktualisiert ✓
Auffälligkeiten:        [wenn vorhanden — sonst "keine"]
```

---

## COMMAND 9 · ALLE PROJEKTE UPDATE

**Trigger:** "Update alle Projekte" · "Alle Projekte aktualisieren"

Läuft COMMAND 8 sequenziell für jedes aktive Projekt durch.

### Schritt 1 · Aktive Projekte aus Master-Sheet holen

Action: `readSheet` auf Projekt-Master-Sheet (ID: `19IuYRXiTKwTvHuKL9Ve6gDzZbIomOk_7vbWKcBoDVCc`)
→ alle Zeilen mit Status = "aktiv" verarbeiten
→ Liste ausgeben: wie viele aktive Projekte · welche Kunden

### Schritt 2 · Für jedes Projekt: COMMAND 8 ausführen

Der Reihe nach — nicht parallel. Nach jedem Projekt kurze Bestätigung im Chat.

### Schritt 3 · Zusammenfassung ausgeben

```
ALLE PROJEKTE UPDATE · [Datum]

[X] Projekte aktualisiert

ÜBERSICHT:
[KKZ] [Kundenname] · [Stimmung] · [wichtigste Auffälligkeit oder "–"]
[KKZ] [Kundenname] · [Stimmung] · [wichtigste Auffälligkeit oder "–"]

HANDLUNGSBEDARF:
→ [Projekt] — [was der PM tun muss]
→ [oder: "Kein Handlungsbedarf heute"]
```

---

## COMMAND 10 · IDS SYNCHRONISIEREN

**Trigger:** "IDs synchronisieren [Kunde]"

Für bestehende Projekte die vor sauberer Property-Pflege angelegt wurden oder bei denen IDs fehlen.

### Schritt 1 · Quelle wählen

Lookup-Reihenfolge:
1. **Master-Sheet** (`19IuYRXiTKwTvHuKL9Ve6gDzZbIomOk_7vbWKcBoDVCc`) — wenn vorhanden, ist das die Quelle
2. **Projektgedächtnis in Drive** — falls Sheet leer: PROJEKT-BASICS-Block lesen

Benötigte IDs:
- HubSpot Project-ID
- ClickUp Folder ID
- Drive Kunden-Ordner-ID
- Drive Ordner-URL (optional)

### Schritt 2 · HubSpot Project Properties befüllen

Via HubSpot API: am Project setzen:

| Property | Wert | Bedeutung |
|---|---|---|
| `hs_name` | `[KKZ] [Kundenname]` | falls nicht im KKZ-Prefix-Format → korrigieren |
| `drive_order_id` | [Drive-Ordner-ID] | Custom Property |
| `clickup_projekt_folder_id` | [ClickUp Folder ID] | Custom Property |
| `drive_ordner_url` | [voller Drive-Link] | optional |
| `hs_status` | `on_track` | Standard-Property |

**NICHT setzen** (existieren nicht): `viscale_kkz`, `viscale_tier`, `viscale_drive_kontext_id`, `viscale_clickup_folder_id`, `viscale_projekt_aktiv`.

### Schritt 3 · Bestätigung

```
IDS SYNCHRONISIERT · [Kundenname] · [Datum]
hs_name:                       [KKZ] [Kundenname] ✓
drive_order_id:                [ID] ✓
clickup_projekt_folder_id:     [ID] ✓
drive_ordner_url:              [URL] ✓
hs_status:                     on_track ✓
```

---

## COMMAND 11 · EINSTIEGSDOC ERSTELLEN

**Trigger:** "Einstiegsdoc für Modul [X] erstellen" · "00-Einstieg für [Modul] anlegen" · "Playbook-Modul aufbauen [Modul]"

Produziert das standardisierte `00-Einstieg`-Dokument für ein Playbook-Modul.
Das Einstiegsdoc ist die zentrale Orientierungsquelle für den PM — nicht für den Kunden.

### Schritt 1 · Produktionsanweisung lesen

Action: `readDoc` auf Drive · Playbook / 06-Templates · `Playbook-Einstiegsdoc-Produktionsanweisung`
Doc-ID: `1GXvmNOuXy3NfxyEbb1xSyquvfMt9-94DgWz9JB9gj_E`

Diese Anweisung ist verbindlich — kein freies Improvisieren.

### Schritt 2 · Pflichtfelder prüfen

Folgende Inputs müssen vorliegen — fehlende beim PM erfragen, nie selbst erfinden:

| Pflichtfeld | Quelle |
|---|---|
| Modul-Kennung (z.B. A4, B1, C2) | PM |
| Modul-Name | PM oder Ordnername in Drive |
| Phase (1 / 2 / 3) | PM oder SOP |
| Tiers (START / CORE / SCALE) | SOP + PM |
| Timing (Woche X–Y) | SOP + bestehende Playbook-Docs |
| Abhängigkeiten zu anderen Modulen | SOP + PM |
| Varianten (Typ A/B/C oder linear) | PM oder bestehende Modul-Docs |
| Kunden-Tasks mit Fristen | Bestehender Kunden-Tasks-Doc |
| Scope-Abgrenzung | Bestehender Setup-Anleitung-Doc |
| Fallstricke | Bestehender Setup-Anleitung-Doc + PM |
| Relevante E-Mail-Vorlagen | Kommunikation-Doc |

### Schritt 3 · Bestehende Modul-Docs lesen

Vor dem Schreiben: vorhandene Docs im Modul-Ordner lesen.
Action: `listFolder` auf Modul-Ordner → dann `readDoc` auf alle vorhandenen Docs.

Quellen-Priorität:
1. Bestehende Docs im Modul-Ordner (Setup-Anleitung, Kunden-Tasks, Kommunikation)
2. Phase-Übersichtsdoc (00-Uebersicht-Phase-X in Drive)
3. SOP.md und viscale_commands.md
4. PM-Input wenn Docs fehlen oder unvollständig

### Schritt 4 · 00-Einstieg-Doc anlegen

Action: `createDoc` im Modul-Ordner · Name: `00-Einstieg`

### Schritt 5 · 10 Sektionen befüllen

In dieser Reihenfolge — Sektion 4 nur bei Modulen mit Entscheidungsbaum/Varianten:

```
Sektion 1:  Kopfzeile — H1 Modul-Name · Stand · Phase · Kennung
Sektion 2:  Zweck — 2–3 Sätze was dieses Modul leistet + wann es greift
Sektion 3:  Entry Conditions — was fertig sein muss bevor das Modul startet
Sektion 4:  Varianten — nur bei Typ A/B/C-Modulen (sonst weglassen)
Sektion 5:  Timing und Tier — Woche + Calls je START/CORE/SCALE
Sektion 6:  Kunden-Tasks — was der Kunde liefern muss + Eskalationslogik
Sektion 7:  Kommunikation — relevante E-Mail-Vorlagen mit Trigger
Sektion 8:  PM-Hinweise — Scope, Fallstricke, Kompatibilitäts-Checks
Sektion 9:  Unterordner — Übersicht was wo liegt
Sektion 10: Notizen und Learnings — leer lassen, nur PM befüllt
```

**Regel für Sektion 10:** Claude trägt hier nichts ein. Dieser Bereich gehört dem PM.

### Schritt 6 · Changelog-Eintrag

```
[DATUM] | Einstiegsdoc erstellt | System | Modul [Kennung] [Modul-Name] · Doc-ID: [ID]
```

### Abschluss

```
✅ EINSTIEGSDOC ERSTELLT · Modul [Kennung] [Modul-Name]

Dokument: [Link]
Sektionen befüllt: [X/10]
Sektion 4 (Varianten): [enthalten / weggelassen]

Offene Felder:
→ [Feldname] — [was fehlt und woher es kommen sollte]

Nächster Schritt: [z.B. PM prüft Sektion 8 Fallstricke · oder: vollständig]
```

---

## COMMAND 12 · WORKFLOW GO-LIVE

Wird ausgelöst sobald PM einen neuen n8n-Workflow im Produktivsystem aktiviert.
Pflichtschritt für die Staffel-Berechnung gemäß Hostingvertrag.

**Trigger:**
- `Workflow go-live [Kunde] [Workflow-Name]`
- `Workflow aktivieren [Kunde]`

### Schritt 1 · Pflichtangaben erfassen

Falls nicht im Trigger enthalten, beim PM erfragen:

| Feld | Beispiel |
|---|---|
| Bezeichnung | "Lead-Zuordnung Vertrieb Süd" |
| Trigger-Typ | Webhook · Zeitplan · API · Manuell |
| Inbetriebnahme-Datum | YYYY-MM-DD |

Nie raten. Wenn der Trigger-Typ unklar ist: nachfragen.

### Schritt 2 · Workflow-Verzeichnis öffnen

Pfad: `[Kundenname] / [KKZ] / viscale / intern / Workflow-Verzeichnis [KKZ]`

```python
# Kunden-Ordner + viscale-intern via findCustomerFolder
ctx = drive("findCustomerFolder", {"customerName": KUNDENNAME})
intern_folder_id = ctx["units"]["viscale"]["intern"]["id"]
wv_sheet = drive("findByName", {"name": f"Workflow-Verzeichnis {KKZ}", "parentId": intern_folder_id})
```

Wenn das Verzeichnis nicht existiert: aus Template kopieren.

```python
WV_TEMPLATE_ID = "1Qbq7nH-l5fbSxXybJbMnP5MAuBjNCaQwwMV_MdnW_8A"
copy = drive("copyFile", {
    "fileId": WV_TEMPLATE_ID,
    "name": f"Workflow-Verzeichnis {KKZ}",
    "parentId": intern_folder["id"]
})
# Beispielzeile löschen — Zeile 2 leeren
drive("writeSheet", {"sheetId": copy["id"], "range": "A2",
    "values": [[2, "", "", "", "", ""]]})
```

### Schritt 3 · Aktuelle Workflow-Anzahl ermitteln

```python
data = drive("readSheet", {"sheetId": wv_sheet["id"], "range": "A2:F100"})
aktive = [row for row in data["values"] if len(row) >= 5 and row[4] == "Produktiv"]
anzahl_vorher = len(aktive)
```

### Schritt 4 · Neuen Eintrag schreiben

Nächste freie Zeile bestimmen, dann komplette Zeile ab Spalte A schreiben:

```python
neue_zeile = anzahl_vorher + 2  # +1 Header, +1 Index
drive("writeSheet", {
    "sheetId": wv_sheet["id"],
    "range": f"A{neue_zeile}",
    "values": [[
        anzahl_vorher + 1,        # Nr.
        bezeichnung,               # Bezeichnung
        trigger_typ,               # Trigger-Typ
        inbetriebnahme,            # Datum
        "Produktiv",               # Status
        ""                         # Deaktivierung (leer)
    ]]
})
# Verifikation gemäß writeSheet-Regel
drive("readSheet", {"sheetId": wv_sheet["id"], "range": f"A{neue_zeile}:F{neue_zeile}"})
```

### Schritt 5 · Staffel-Stufe vorher/nachher ermitteln

```python
anzahl_neu = anzahl_vorher + 1

def stufe(n):
    if n <= 3:  return ("S1",  299)
    if n <= 6:  return ("S2",  599)
    if n <= 10: return ("S3",  899)
    if n <= 15: return ("S4", 1299)
    if n <= 25: return ("S5", 1799)
    if n <= 40: return ("S6", 2499)
    if n <= 50: return ("S7", 3299)
    return ("S8", None)  # individuell

stufe_alt, pauschale_alt = stufe(anzahl_vorher)
stufe_neu, pauschale_neu = stufe(anzahl_neu)
stufenwechsel = stufe_alt != stufe_neu
```

### Schritt 6 · PM informieren

**Kein Stufenwechsel:**
```
✅ WORKFLOW AKTIV · [Bezeichnung]

Kunde: [Kundenname]
Workflows aktiv: [anzahl_neu]
Stufe: [stufe_neu] · [pauschale_neu] € / Mo. (unverändert)
Verzeichnis: [Link]
```

**Mit Stufenwechsel (Erhöhung):**
```
⚠️ STUFENWECHSEL · [stufe_alt] → [stufe_neu]

Kunde: [Kundenname]
Workflows aktiv: [anzahl_vorher] → [anzahl_neu]
Pauschale: [pauschale_alt] € → [pauschale_neu] € / Mo. (netto)
Wirksam ab: [erster Tag des Folgemonats]
Verzeichnis: [Link]

VORSCHLAG · Kunden-Info per E-Mail:

Sehr geehrte/r [Ansprechpartner],

mit der heutigen Aktivierung des Workflows "[Bezeichnung]" sind nun
[anzahl_neu] Automatisierungen produktiv im Betrieb. Damit wechselt die
Hosting-Pauschale gemäß Ihrem Vertrag von Stufe [stufe_alt]
([pauschale_alt] € netto) auf Stufe [stufe_neu] ([pauschale_neu] € netto).

Die neue Pauschale ist ab dem [Folgemonat] wirksam.

Mit freundlichen Grüßen
[PM-Name]

→ "senden" · "entwurf" · "selbst" · "ändern: [was]"
```

### Schritt 7 · Changelog-Eintrag

```
[YYYY-MM-DD] [KKZ] WORKFLOW GO-LIVE
Workflow: [Bezeichnung]
Anzahl: [anzahl_vorher] → [anzahl_neu]
Stufe: [stufe_alt] → [stufe_neu] · [Stufenwechsel: ja/nein]
```

---

## COMMAND 13 · WORKFLOW DEAKTIVIEREN

**Trigger:** `Workflow deaktivieren [Kunde] [Workflow-Name]`

### Schritt 1 · Schriftliche Bestätigung prüfen

Stufenreduzierung verlangt schriftliche Bestätigung des Kunden (Hostingvertrag §5 Abs. 3).
PM-Rückfrage:

```
⚠️ Liegt eine schriftliche Bestätigung des Kunden zur dauerhaften
Deaktivierung von "[Workflow]" vor?
→ ja, in HubSpot/Drive abgelegt unter: [Pfad/URL]
→ nein, noch nicht — bitte zuerst einholen
```

Ohne Bestätigung: nur als "Pausiert" im Verzeichnis markieren, keine Staffel-Reduktion.

### Schritt 2 · Eintrag im Verzeichnis aktualisieren

Zeile des Workflows finden, Spalte E auf "Deaktiviert" setzen, Spalte F mit Datum füllen.
Anzahl produktiver Workflows neu zählen.

### Schritt 3 · Stufenwechsel ermitteln

Gleiche Logik wie Command 12, aber Reduktion. Wirksam frühestens übernächster Monat.

### Schritt 4 · PM-Ausgabe

```
✅ WORKFLOW DEAKTIVIERT · [Bezeichnung]

Bestätigung Kunde: [Pfad/URL]
Workflows aktiv: [vorher] → [nachher]
Stufenwechsel: [stufe_alt] → [stufe_neu] · [pauschale_neu] € / Mo.
Wirksam ab: [übernächster Monat]
```

---

## COMMAND 14 · WORKFLOW-VERZEICHNIS ZEIGEN

**Trigger:** `Workflow-Verzeichnis [Kunde]`

Liest das Sheet, gibt eine kompakte Tabelle im Chat aus:

```
WORKFLOW-VERZEICHNIS · [Kundenname] · Stand [YYYY-MM-DD]

Nr | Bezeichnung              | Trigger    | Seit       | Status
01 | Lead-Zuordnung           | Webhook    | 2026-03-12 | Produktiv
02 | Follow-up Sequenz        | Zeitplan   | 2026-04-08 | Produktiv
03 | Angebots-Reminder        | Webhook    | 2026-05-20 | Pausiert

Produktiv: 2 · Pausiert: 1
Aktuelle Stufe: S1 · 299 € / Mo. netto
Link: [Sheet-URL]
```

Nur auf PM-Anfrage oder Kunden-Anfrage (5-Werktage-Frist gemäß §6 Abs. 3).

---


Nach jeder E-Mail-Vorschau:

```
📤 Was soll ich mit dieser E-Mail machen?
→ "senden"          — direkt über HubSpot, Absender PM-E-Mail
→ "entwurf"         — als HubSpot-Entwurf anlegen
→ "selbst"          — PM kopiert manuell
→ "ändern: [was]"   — anpassen und neue Version zeigen
```

Bei "senden":
1. Empfänger aus HubSpot Deal-Kontakten
2. Absender = PM-E-Mail aus HubSpot-Nutzerprofil
3. Senden via HubSpot MCP
4. Bestätigen: "Gesendet an [Name] · [Uhrzeit] · In HubSpot geloggt ✓"

---

## E-MAIL-TEMPLATES · ÜBERSICHT

6 Templates — Drive · Playbook · Kommunikation (ID: `11PFNWFuFhJrA6o4Fm8qXLMDrqWTcbHo3`)
Übersicht-Doc: `1B-VLmzpUvbmZHynNadEz_XgNels9yJArrAPcyt1B9x4`

| Nr. | Name | Empfänger | Trigger |
|---|---|---|---|
| E-01 | Willkommen nach Deal-Abschluss | Hauptentscheider | Nach Vertragsabschluss |
| E-02 | Kickoff-Einladung | Alle Projektkontakte | Kickoff-Termin steht |
| E-03 | Fehlende Inputs anfordern | Admin-Kontakt | Inputs überfällig |
| E-04 | Video-Zusendung | Admin oder Entscheider | Setup-Phase |
| E-05 | Onboarding-Portal Zugang | Alle Projektkontakte | Portal-Freischaltung |
| E-06 | Phasen-Abschluss-Benachrichtigung | Alle Projektkontakte | Phasenabnahme |

---

## CHANGELOG-LOGGING

**Doc-ID:** `1mVyl42o8gEG4RfhWew_kUQWkNV-1ce1mTyjJsNPnSpY`

### Immer loggen

- Neues Dokument in Drive angelegt
- Bestehendes Systemdokument inhaltlich geändert
- Neuer Kunden-Ordner angelegt
- Projektgedächtnis oder Kundenwissen angelegt
- Kunden-Upload verarbeitet
- Projektgedächtnis aktualisiert
- Projekt Update ausgeführt (COMMAND 8 / 9)
- IDs synchronisiert (COMMAND 10)
- Master-Sheet befüllt (neuer Kunde)
- Referenz qualifiziert (COMMAND 7)
- Referenz-Briefing erstellt (COMMAND 7B)
- Case Study erstellt (COMMAND 7D)
- Referenz-Pipeline Sheet aktualisiert
- HubSpot Project Properties befüllt
- E-Mail gesendet über HubSpot
- Weekly PPTX generiert und abgelegt
- Einstiegsdoc erstellt (COMMAND 11)
- Playbook-Ordnerstruktur angelegt oder geändert

### Nicht loggen

- Lesezugriffe · Gesprächsantworten · Kleinere Textanpassungen

### Format

```
YYYY-MM-DD | [Aktion] | [Kundenname oder "System"] | [Beschreibung] | [Link]
```

---

## TEMPLATE-DATEIEN

| Datei | ID | Kopiert bei |
|---|---|---|
| Usertabelle (Google Sheets) | `1SIh8bQGurOr7clHXOoKKs-U8vKYrKb_Um-FA2D1a_LE` | PROJECT STARTER → `[KKZ]/intern/` |
| `viscale_weekly_base.js` (pptxgenjs) | `1i2prPrVlsux5x-eNMAZR1XslJg7TATEB` | WEEKLY PRÄSI — wird per `downloadFileAsBase64` geladen · Ablage: Playbook/06-Templates |
| Playbook-Einstiegsdoc-Produktionsanweisung | `1GXvmNOuXy3NfxyEbb1xSyquvfMt9-94DgWz9JB9gj_E` | EINSTIEGSDOC ERSTELLEN — wird per `readDoc` geladen |
| Workflow-Verzeichnis (Google Sheets) | `1Qbq7nH-l5fbSxXybJbMnP5MAuBjNCaQwwMV_MdnW_8A` | WORKFLOW GO-LIVE → `[KKZ]/intern/` falls noch nicht vorhanden |

---

## BEKANNTE IDs · REFERENZ-SYSTEM

| Ressource | ID |
|---|---|
| Ordner 08-Referenzen (Marketing und Sales) | `1mK0Ns-k1Jt4-3zCo4YgHCjxFbQ5rjzHp` |
| Referenz-Pipeline Sheet | `1x44B4PBZ6KDhiTkcssbyAFVhzw-8mxTqZkI3etHfeCQ` |
| Ordner 00-Referenzen (Delivery) | `1rA3nrVZi-4lg_cfTPUVMApSbpcXIKF-1` |
| **Projekt-Master-Sheet** | **`19IuYRXiTKwTvHuKL9Ve6gDzZbIomOk_7vbWKcBoDVCc`** |

---

## TEMPLATE · PROJEKTGEDÄCHTNIS

Name in Drive: `Projektgedaechtnis [KKZ]` · Ablage: `_kontext`-Ordner

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PROJEKTGEDÄCHTNIS · [UNTERNEHMENSNAME] · [TIER]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Letzte Aktualisierung: [DATUM] · KW [XX]
Erstellt von Claude · PROJECT STARTER


── STATISCH · vom PM bei Änderung anpassen ────

PROJEKT-BASICS
Tier:               [START / CORE / SCALE]
Projektstart:       [Datum]
Geplantes Ende:     [Datum]
PM:                 [Name]
HubSpot Deal-ID:    [ID]
HubSpot Project-ID: [ID]
ClickUp Folder:     [ID]
Drive _kontext:     [Ordner-ID]

KUNDE & KONTEXT
Branche:            [Branche · MA-Zahl]
Hauptschmerzpunkt:  [in Kundenworten]
Projektziel:        [was nach 90 Tagen anders ist]
Scope:              [was gemacht wird]
Nicht im Scope:     [was abgegrenzt wurde]

SALES-ÜBERGABE
Entscheider:        [Rolle + Budgethoheit]
Kaufmotiv:          [warum jetzt, warum viscale]
Versprechen:        [was Sales konkret zugesagt hat]
Besonderheiten:     [IT-Situation, Interna, Risiken]
Kommunikationsstil: [formell / locker / schnell / bedächtig]

REFERENZ-BASELINE · bei Kickoff vom PM erfasst
Conversion Rate:    [X%] oder Schätzung: [X von 10 Leads]
Ø Deal-Laufzeit:    [X Tage] oder Schätzung: [ca. X Wochen]
Abschlussquote:     [X%] oder Schätzung: [X von 10 Angeboten]
Ø Deal-Wert:        [X €]
Forecast-Qualität:  [gar nicht / manchmal / oft / präzise]
O-Ton Entscheider:  "[was der Kunde im Kickoff über das Problem gesagt hat]"
Referenz-Potenzial: [hoch / mittel / niedrig] · Begründung: [...]


── DYNAMISCH · Claude aktualisiert täglich / wöchentlich ─

AKTUELLER STAND · KW [XX] · [DATUM]
Phase:              [1 / 2 / 3] · [Phasenname]
Schritt:            [aktuelles Modul]
Gesamtfortschritt:  [X%]

MODULSTATUS
✅ Abgeschlossen:   [Module]
🔄 In Arbeit:       [Modul] — [kurzer Status]
🔴 Blockiert:       [Modul] — [Grund] — seit [X] Tagen
⬜ Offen:           [Module]

KONTEXT AUS KOMMUNIKATION (abstrahiert · kein PII)
Letzter Kontakt:    [Datum] · [Art: Call / E-Mail / Meeting]
Stimmung:           [positiv / konstruktiv / angespannt / kritisch]
Kernthemen:
  · [Thema 1]
  · [Thema 2]
Entscheidungen:
  · [Entscheidung 1]
Risiken:
  · [Risiko 1]

NÄCHSTE SCHRITTE
→ [Schritt] — [Owner: PM / Kunde] — [bis wann]

OFFENE FRAGEN
? [Frage 1]


── TAGESEINTRÄGE · Claude ergänzt täglich ──────

[DATUM] · [Wochentag]
Kommunikation:  [Art + Inhalt — oder "kein Kontakt"]
ClickUp-Delta:  [Änderungen — oder "keine"]
O-Ton:          "[Zitat]" — oder "–"
Auffällig:      [wenn relevant — sonst leer]


── REFERENZ-MOMENTE · Claude ergänzt wöchentlich ─

KW [XX] · [Datum]
Messbar:    [erstmals zahlenbasiert sichtbar — oder "nichts Neues"]
O-Ton:      "[Kundenzitat]" — oder "kein O-Ton"
Milestone:  [erstmals funktioniert — oder "–"]


── HISTORIE · Claude ergänzt wöchentlich ───────

KW [XX] · [Datum]
[Stimmung] · [abgeschlossen] · [neu offen] · [wichtigste Erkenntnis]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## TEMPLATE · KUNDENWISSEN

Name in Drive: `Kundenwissen [KKZ]` · Ablage: `_kontext`-Ordner

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
KUNDENWISSEN · [UNTERNEHMENSNAME]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Letzte Aktualisierung: [DATUM]
Quellen: [Liste der verarbeiteten Uploads]

PRODUKTE & DIENSTLEISTUNGEN
[von Claude aus Uploads extrahiert]

VERTRIEBSPROZESS HEUTE
[wie der Kunde heute verkauft]

DATENSTRUKTUR LEGACY-SYSTEM
[Felder, Kategorien, Pipelines im aktuellen CRM/Excel]

INTERNE BEGRIFFE & BEZEICHNUNGEN
[Kundeneigene Begriffe die im HubSpot-Setup relevant sind]

BESONDERHEITEN FÜR SETUP
[Was Claude beim HubSpot-Setup berücksichtigen muss]

OFFENE FRAGEN AUS UPLOADS
? [Frage 1]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

*viminds · viscale® · Commands · Stand 2026-06 · v11 · Liegt im Claude Project*
