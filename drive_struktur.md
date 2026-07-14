# Drive-Struktur · viscale Customer-Ordner
**Stand: 2026-06 · v1.3**

Diese Datei definiert die Soll-Struktur eines viscale-Kundenordners. Sie wird von Claude gelesen bei:

- `setupCustomer` / PROJECT STARTER → Soll-Zustand wird angelegt
- Audits → Vergleich Soll vs. Ist im Bestand
- Strukturänderungen → einzige Quelle die angefasst wird (kein Apps-Script-Deploy nötig)

Das Apps Script kennt diese Struktur nicht — sie wird ihm bei jedem Aufruf als Input mitgegeben. Damit ist Strukturänderung ein reiner Doku-Edit.

---

## Customer-Ordner-Schema

```yaml
unit: viscale
version: 2026-06
naming_scheme: "{Kundenname} / {KKZ}"   # mit Slash, Beispiel: "Heimathafen Touristik GmbH / HHT"
bestand_legacy: "{KKZ} - {Kundenname}"  # alte Schreibweise, wird beim Lookup auch erkannt

# ============================================================
# PFLICHT-STRUKTUR
# Wird bei jedem setupCustomer angelegt — idempotent
# ============================================================

customer_root:
  - name: _kundenkontext
    visibility: intern
    purpose: "Cross-Unit-Wissen über den Kunden — gilt für alle Units"
    children:
      - name: 01-Briefings
        purpose: "Discovery-Calls, Sales-Briefings, Übergabe-Dokumente"
      - name: 02-Brand
        purpose: "Logo, Farben, Fonts, Brand-Assets des Kunden"
      - name: 03-Produkt-und-Markt
        purpose: "Produktinfos, ICP, Wettbewerb, Marktposition"
      - name: 04-Vertragliches
        purpose: "Verträge, AGB, NDAs, DPAs"
      - name: 05-Zugaenge-und-Tools
        purpose: "Tool-Zugänge, Account-IDs, Integrations-Listen (KEINE Passwörter)"
      - name: 06-Kommunikation
        purpose: "E-Mail-Historie, Call-Notes, wichtige Threads"

  - name: viscale
    visibility: unit
    purpose: "Unit-Container für alles viscale-spezifische"
    children:

      - name: _kontext
        visibility: intern
        purpose: "Claude-Gehirn — Projektgedaechtnis + Kundenwissen"

      - name: intern
        visibility: intern
        purpose: "PM-Arbeitsbereich, Drafts, Workflow-Verzeichnis"

      - name: shared
        visibility: shared
        purpose: "Kunde hat Zugang — Liefer-Dokumente, Kunden-Uploads"
        children:
          - name: Weeklys
            purpose: "Weekly-Präsentationen je Kalenderwoche"
          - name: Dokumentation
            purpose: "Delivery-Videos und Übersicht — Pflicht für alle Kunden"
            children:
              - name: Videos
                purpose: "Im Delivery erstellte Videos (Loom etc.)"

# ============================================================
# CONTEXT-DOCS
# Werden bei setupCustomer + PROJECT STARTER automatisch angelegt
# ============================================================

context_docs:

  # Unit-spezifisch: Wissen über die viscale-Lieferung
  - name: "Projektgedaechtnis {KKZ} (viscale)"
    location: viscale/_kontext
    scope: unit
    type: doc
    template_id: null   # wird via Template-Inhalt befüllt, kein Drive-Template
    sections:
      - REFERENZ-BASELINE
      - AKTUELLER STAND
      - HISTORIE
      - REFERENZ-MOMENTE
      - MODULSTATUS
      - OFFENE FRAGEN

  # Cross-Unit: Wissen über den Kunden — gilt unabhängig von der Unit
  - name: "Kundenwissen {KKZ}"
    location: _kundenkontext
    scope: cross_unit
    type: doc
    template_id: null
    sections:
      - Unternehmen-Überblick
      - Geschäftsmodell und ICP
      - Entscheider und Ansprechpartner
      - Website-Recherche
      - Sales-Übergabe
      - Kunden-Uploads
      - Sonstige Quellen
    bemerkung: >
      Sammeldokument auf oberster Ebene von _kundenkontext. Wenn einzelne
      Themen stark wachsen, können sie in die Substruktur (01-Briefings etc.)
      ausgegliedert werden — das Sammeldokument bleibt als Index.

  # Unit-spezifisch: Übersicht über alle Delivery-Videos
  - name: "Video-Übersicht {KKZ}"
    location: viscale/shared/Dokumentation
    scope: unit
    type: doc
    template_id: null
    sections:
      - Übersicht
    bemerkung: >
      Pflege fortlaufend bei jedem neuen Video. Enthält Verlinkung zum
      Video in viscale/shared/Dokumentation/Videos sowie Kurzbeschreibung
      was das Video zeigt.

# ============================================================
# OPTIONAL-FILES
# Werden trigger-gesteuert reinkopiert, nicht bei jedem Setup
# ============================================================

optional_files:

  - name: "Usertabelle_{KKZ}_{Kundenname}"
    location: viscale/intern
    type: sheet
    template_id: 1SIh8bQGurOr7clHXOoKKs-U8vKYrKb_Um-FA2D1a_LE
    trigger: PROJECT_STARTER
    purpose: "User- und Lizenz-Übersicht für HubSpot-Onboarding"

  - name: "Workflow-Verzeichnis {KKZ}"
    location: viscale/intern
    type: sheet
    template_id: 1Qbq7nH-l5fbSxXybJbMnP5MAuBjNCaQwwMV_MdnW_8A
    trigger: WORKFLOW_GO_LIVE
    purpose: "Anlage 1 zum Hostingvertrag — Staffel-Berechnung"

  - name: "Kickoff-Guide {Kundenname}"
    location: viscale/shared
    type: doc
    template_id: null   # wird via KICKOFF GUIDE Command erzeugt
    trigger: KICKOFF_GUIDE

# ============================================================
# VISIBILITY-MAPPING
# Steuert Drive-Permissions beim Anlegen
# ============================================================

visibility:
  intern:
    description: "Nur viminds — Kunde sieht es nie"
    permissions:
      - viminds: read+write
      - kunde: none
  unit:
    description: "Container — selbst nicht freigegeben, Inhalte je nach Sub-Visibility"
    permissions:
      - viminds: read+write
      - kunde: none
  shared:
    description: "viminds + Kunde — Kunde kann lesen und hochladen"
    permissions:
      - viminds: read+write
      - kunde: read+upload

# ============================================================
# NAMING-REGELN
# ============================================================

naming:
  trennzeichen:
    ordner: "-"              # z.B. "Phase-1-Foundation"
    kundendokumente: "_"     # z.B. "D1_Kickoff_BrandtGmbH_2025-04"
    systemdateien: "_"       # z.B. "drive_config"
    doc_titel: " "           # Leerzeichen erlaubt, z.B. "Kickoff-Guide Brandt GmbH"
  verboten:
    - "·"     # mittiger Punkt nie in Ordner-/Dateinamen
  platzhalter:
    "{KKZ}": "3-4 Buchstaben Großbuchstaben (Umlaute erlaubt) — aus Master-Sheet"
    "{Kundenname}": "voller Firmenname wie in HubSpot Company"

# ============================================================
# AUDIT-REGELN
# Was bei Soll-Ist-Abgleich geprüft wird
# ============================================================

audit:
  pflicht_vorhanden:
    - _kundenkontext
    - _kundenkontext/01-Briefings
    - _kundenkontext/02-Brand
    - _kundenkontext/03-Produkt-und-Markt
    - _kundenkontext/04-Vertragliches
    - _kundenkontext/05-Zugaenge-und-Tools
    - _kundenkontext/06-Kommunikation
    - "_kundenkontext/Kundenwissen {KKZ}"
    - viscale
    - viscale/_kontext
    - viscale/intern
    - viscale/shared
    - viscale/shared/Weeklys
    - viscale/shared/Dokumentation
    - viscale/shared/Dokumentation/Videos
    - "viscale/_kontext/Projektgedaechtnis {KKZ} (viscale)"
    - "viscale/shared/Dokumentation/Video-Übersicht {KKZ}"
  ignorieren:
    - "**/*.DS_Store"
    - "**/Thumbs.db"
  warnen_wenn:
    - "shared enthält Datei ohne Präfix D1_/D2_/D3_/D4_/Kickoff-Guide/Weekly"
    - "viscale/_kontext enthält andere Dateien als Projektgedaechtnis"
    - "_kundenkontext enthält Kundenwissen-Doc mit Suffix (viscale) — gehört cross-unit, ohne Suffix"
```

---

## Wie Claude diese Datei verwendet

### Beim PROJECT STARTER (Command 1)

1. `drive_struktur.md` lesen — Soll-Struktur in Variable laden
2. `setupCustomer` aufrufen mit Kundenname + Tier → Apps Script legt Wurzel-Ordner an
3. Pflicht-Substruktur durchgehen, fehlende Ordner via `createFolder` anlegen
4. `context_docs` durchgehen, fehlende Docs via `createDoc` anlegen + Sektionen befüllen
5. `optional_files` mit `trigger: PROJECT_STARTER` reinkopieren

### Bei Audits

1. `drive_struktur.md` lesen → Soll-Liste
2. Kundenordner via `listFolderTree` ziehen → Ist-Liste
3. Diff bilden:
   - Pflicht fehlt → ERROR
   - Optional fehlt → INFO (je nach Trigger-Status)
   - Unbekannter Ordner/Datei → WARNUNG (gegen `audit.warnen_wenn` prüfen)
4. Report ausgeben

### Bei Strukturänderung

1. Nur diese Datei editieren
2. Bei nächstem `setupCustomer` greift die neue Struktur automatisch
3. Für Bestandskunden: separate Migration-Aufgabe per Audit-Befund

---

## Pflege

| Wer | Wann |
|---|---|
| PM | Bei jeder Strukturänderung |
| Claude | Nutzt sie als Input — verändert sie nicht selbst |

Änderungen → Eintrag im Changelog unten + im Drive-Changelog-Doc.

---

## Migrations-Mapping · Alt → Neu (Juni 2026)

Dokumentation der durchgeführten Bestands-Migration. Falls Claude einen alten Pfad findet oder ein altes Schema referenziert sieht, gilt diese Übersetzungstabelle.

### Schema-Migration

| Alt-Schema | Neu-Schema | Begründung |
|---|---|---|
| `[KKZ] - [Kundenname]` (Bindestrich) | `[Kundenname] / [KKZ]` (Slash) | Bestand mit Bindestrich wird beim Lookup weiterhin erkannt (siehe `bestand_legacy`) |
| `[KKZ] - [Kundenname] / _kontext` | `[Kundenname] / [KKZ] / viscale / _kontext` | Unit-Ebene eingezogen |
| `[KKZ] - [Kundenname] / intern` | `[Kundenname] / [KKZ] / viscale / intern` | Unit-Ebene eingezogen |
| `[KKZ] - [Kundenname] / shared` | `[Kundenname] / [KKZ] / viscale / shared` | Unit-Ebene eingezogen |
| `Kundenwissen [KKZ] (viscale)` in `_kontext/` | `Kundenwissen [KKZ]` in `_kundenkontext/` | Cross-Unit statt unit-spezifisch (v1.1) |
| `Projektgedaechtnis [KKZ]` in `_kontext/` | `Projektgedaechtnis [KKZ] (viscale)` in `viscale/_kontext/` | Suffix für Unit-Klarheit |

### Pfad-Migration

| Alt | Neu | Status |
|---|---|---|
| `VIM/viscale/Delivery/Kunden/` | Customer-Root `0AFbFvObKGtk2Uk9PVA` | Bestand archiviert als `_ARCHIV_Kunden_alt_2026-06` |
| 4 Kundenordner in altem Pfad | je nach Kunde gemerged oder als neuer Ordner überführt | siehe unten |

### Migrierte Kunden (Juni 2026)

| KKZ | Alter Pfad | Neuer Pfad | Hinweis |
|---|---|---|---|
| JUG | `_ARCHIV_Kunden_alt/_MIGRIERT_JUG_Jungmann-Systemtechnik_2026-06` | `Jungmann Systemtechnik / JUG` | Merge mit bestehendem Customer-Root-Ordner |
| STA | `_ARCHIV_Kunden_alt/_MIGRIERT_STA_Staalfabrik_2026-06` | `Staalfabrik GmbH / STA` | Merge + KKZ-Korrektur SST→STA in Doc-Namen |
| SHX → SCH | `_ARCHIV_Kunden_alt/_MIGRIERT_SHX_Schulte-Hallenheizung_2026-06` | `Schulte GmbH / SCH` | KKZ-Vereinheitlichung SHX → SCH; Doc-Inhalte ggf. noch SHX |
| HEI | `_ARCHIV_Kunden_alt/_MIGRIERT_HEI_Heimathafen_2026-06` | `Heimathafen Touristik GmbH / HEI` | HHT-Doublette aufgelöst, HHT-Ordner umbenannt; HubSpot `drive_order_id` muss von alter auf neue ID umgestellt werden |

### Aufräum-Aktionen

| Wann | Aktion |
|---|---|
| nach 4 Wochen ohne Probleme | `_MIGRIERT_*`-Hüllen löschen |
| nach 4 Wochen ohne Probleme | `_ARCHIV_Kunden_alt_2026-06` löschen (inkl. `_Vorlage Kundenordner` — Vorlage liegt im Skill) |
| sobald passend | KKZ in Doc-Inhalten von SHX-Bestand auf SCH umstellen (manuelle Bearbeitung) |

---

## Changelog

**v1.3 · 2026-06**
- `Dokumentation`-Ordner (mit `Videos/`) als Pflicht-Substruktur unter `viscale/shared` ergänzt
- Neues Context-Doc `Video-Übersicht {KKZ}` in `viscale/shared/Dokumentation` — Verlinkung aller Delivery-Videos
- Audit-Pflichtliste entsprechend erweitert

**v1.2 · 2026-06**
- Migrations-Mapping-Sektion ergänzt (Alt-Schema → Neu-Schema, migrierte Kunden, Aufräum-Plan)
- Dokumentiert die durchgeführte Bestandsmigration der 4 viscale-Pilotkunden

**v1.1 · 2026-06**
- `Kundenwissen` neu klassifiziert: cross-unit statt unit-spezifisch
- Location-Änderung: `viscale/_kontext` → `_kundenkontext` (oberste Ebene)
- Name-Änderung: Suffix `(viscale)` entfernt, da das Doc unit-übergreifend gilt
- Sektionen ausgebaut um cross-unit-relevante Themen (Unternehmen-Überblick, Entscheider, ICP)
- `scope`-Feld eingeführt (`unit` / `cross_unit`) für klarere Semantik
- Audit-Regeln entsprechend angepasst — Bestand mit altem Schema wird per Warnung erkannt

**v1.0 · 2026-06**
- Erste vollständige Definition der viscale-Customer-Substruktur
- Trennt Pflicht-Struktur, Context-Docs, Optional-Files
- Audit-Regeln für Soll-Ist-Abgleich
- Naming-Regeln aus System-Prompt v9 übernommen

---

*viminds · viscale · drive_struktur · v1.3 · 2026-06*
