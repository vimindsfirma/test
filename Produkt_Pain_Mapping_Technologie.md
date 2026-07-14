# Produkt · Pain/Gain-Mapping · Lückenanalyse · Wertwahrnehmung

Stand: Mai 2026 · viminds · Intern — Produktentwicklung & Positionierung · Technologie-Fokus

---

## Zweck

Dieses Dokument beantwortet drei Fragen:

· Welchen Pain löst welche Leistung — und wie vollständig?
· Wo existieren Lücken zwischen Kundenproblem und Produktangebot?
· Was ist der wahrgenommene Wert im Sweet Spot — und wie weit ist der aktuelle Preis davon entfernt?

---

# TEIL 1 · LEISTUNGSÜBERSICHT NACH PHASEN

## Phase 1 · Foundation — Das System bauen

| Modul | Leistung | START | CORE | SCALE |
|---|---|---|---|---|
| A · CRM Infra | HubSpot Core Config (DNS, Tracking, DSGVO, DOI, Branding) | ✅ | ✅ | ✅ |
| A · CRM Infra | Role-Based Access Control & Teamstrukturen | ✅ | ✅ | ✅ |
| A · CRM Infra | Custom Properties | ~10 | ~30 | Unlimited |
| A · CRM Infra | Custom Objects | — | 2 Standard | max. 4 Enterprise |
| B · Kommunikation | E-Mail-Integration (Gmail / Outlook) | ✅ | ✅ | ✅ |
| B · Kommunikation | Kalender-Integration | ✅ | ✅ | ✅ |
| B · Kommunikation | Telefonie / CTI-Anbindung | ✅* | ✅* | ✅* |
| C · Sales Basis | Pipeline Setup | 2 | 6 | Unlimited |
| C · Sales Basis | CPQ Grundgerüst & Angebotsvorlagen | 1 | max. 3 | max. 3 |
| Begleitung | Check-in Call wöchentlich 45 Min. | ~4 Calls | ~8–10 Calls | ~12–16 Calls |

**Tech-Hinweis Phase 1:** Bei IT-Dienstleistern und SaaS-Unternehmen ist die Renewal-Pipeline
als Pflichtbestandteil ab Phase 1 zu definieren — nicht als nachträgliches Add-on.
Stack-Integration (Jira, Ticketsystem, eigene Tools) als eigener Scope-Punkt im Kickoff.

## Phase 2 · Execution — Den Prozess ins System bringen

| Modul | Leistung | START | CORE | SCALE |
|---|---|---|---|---|
| A · Lead-Management | Sales-Automationen / Workflows | 1 Thema | bis 4 Themen | ~10 Themen |
| A · Lead-Management | Follow-up Sequenzen | — / 1* | max. 3 | max. 6 |
| A · Lead-Management | Lead-Scoring | — | regelbasiert | + Predictive |
| A · Lead-Management | Meeting Links | Ja | Ja, in LPs eingebettet | Ja, in LPs eingebettet |
| A · Lead-Management | Playbooks | BANT-Standard | 1 individuell | max. 3 individuell |
| A · Lead-Management | Prospecting Workspace | — | ✅ | ✅ |
| B · Deal-Management | CPQ Integration & Quote-to-Cash | Basic | Automation & Integration | Automation & Integration |
| B · Deal-Management | e-Signatur | — | ✅ | ✅ |
| B · Deal-Management | CPQ komplex (Genehmigungen, bedingte Preise) | — | — | ✅ |
| B · Deal-Management | Wiederkehrende Deals / Subscriptions | — | — | ✅ |
| B · Deal-Management | Partner Management / Reseller | — | — | ✅ |
| Begleitung | Check-in Call 14-tägig 45 Min. | ~2 Calls | ~4–5 Calls | ~6–8 Calls |

**Tech-Hinweis Phase 2:** Wiederkehrende Deals / Subscriptions ist aktuell nur in SCALE
verfügbar. Für IT-Dienstleister und SaaS ist das ein CORE-relevanter Pain (Renewal-Prozess).
Entweder als CORE-Ergänzung prüfen oder als explizites Add-on aktiv kommunizieren —
nie stillschweigend als SCALE-Voraussetzung behandeln.

## Phase 3 · Intelligence — Das System steuern & optimieren

| Modul | Leistung | START | CORE | SCALE |
|---|---|---|---|---|
| A · Reporting | Sales Reporting | Basic | Advanced 4-Rollen | Advanced + 4 Custom |
| A · Reporting | Pipeline Hygiene & Coaching | — | ✅ | ✅ |
| B · Breeze AI | Autonomous Data Enrichment | — | — | ✅ |
| B · Breeze AI | AI-Based Prospecting Agent | — | — | ✅ |
| B · Breeze AI | Predictive Forecasting | — | — | ✅ |
| Begleitung | Check-in Call 14-tägig 45 Min. | ~6 Sessions | ~6 Sessions | ~6 Sessions |

## Systembegleitung / Retainer (nach Projektabschluss)

| | Maintain | Optimize | Accelerate |
|---|---|---|---|
| Preis | 590 €/Mo. | 1.490 €/Mo. | 2.490 €/Mo. |
| SLA | 48h | 24h | Same Day |
| Stundensatz intern | 180 €/Std. | 165 €/Std. | 150 €/Std. |
| Leistungsstunden ca. | ~2h | ~7h | ~14h |

---

# TEIL 2 · PAIN/GAIN-MAPPING · ICP-DIMENSIONIERT

Bewertung Abdeckung: ✅ vollständig · ⚠️ teilweise · ❌ nicht abgedeckt
Relevanz je ICP: ★★★ sehr hoch · ★★ hoch · ★ mittel · — nicht relevant

---

## Übersichtsmatrix · Alle Pains × Alle ICPs · Drei Ebenen

### Ebene 1 · Kontextpains · Extern · Strukturell

| Pain | ICP-1 Neustarter | ICP-2 Enttäuschter | ICP-3 Systemlose | Universal? | Produkt adressiert? |
|---|---|---|---|---|---|
| E1-01 · Fachkräftemangel | ★★★ | ★★★ | ★★★ | ✓ | ⚠️ indirekt — via Onboarding + Playbook |
| E1-02 · KI-Orientierungslosigkeit | ★★ | ★★ | ★★★ | ✓ | ⚠️ SCALE (Breeze AI) · CORE kein KI |
| E1-03 · Finanzielle Risiken | ★★★ | ★★★ | ★★★ | ✓ | ⚠️ via ROI-Kalkulator — fehlt noch |
| E1-04 · Gesellschafterdruck | ★★ | ★★★ | ★★ | ✓ | ✅ via 4-Rollen-Reporting |
| E1-05 · Wettbewerbsdruck | ★★ | ★★ | ★★ | ✓ | ✅ via Speed-to-Lead Automation |

### Ebene 2 · Strategische Pains · Intern · Führungsrelevant

| Pain | ICP-1 Neustarter | ICP-2 Enttäuschter | ICP-3 Systemlose | Universal? | Produkt adressiert? |
|---|---|---|---|---|---|
| E2-01 · Kontrollverlust über Vertrieb | ★★ | ★★★ | ★★★ | ✓ | ✅ Pipeline + Reporting + Hygiene |
| E2-02 · Strukturelle Personenabhängigkeit | ★★★ | ★★ | ★★★ | ✓ | ✅ Playbook + Video-Doku + Prozess |
| E2-03 · Wachstum ohne Skalierbarkeit | ★★★ | ★★★ | ★★★ | ✓ | ✅ Automation + CPQ + Sequenzen |

### Ebene 3 · Operative Pains · Sichtbar · Benennbar

| Pain | ICP-1 Neustarter | ICP-2 Enttäuschter | ICP-3 Systemlose | Universal? | Produkt adressiert? |
|---|---|---|---|---|---|
| E3-01 · Blindflug im Forecast | ★★ | ★★★ | ★★★ | ✓ | ✅ CORE · ✅ SCALE + KI |
| E3-02 · Vertrieb hängt an Personen | ★★★ | ★★ | ★★★ | ✓ | ✅ CORE |
| E3-03 · Leads versickern | ★★ | ★★ | ★★ | ✓ | ✅ CORE |
| E3-04 · Verwaltung statt Verkauf | ★★ | ★★★ | ★★ | ✓ | ✅ CORE |
| E3-05 · Wachstum wird teurer | ★★★ | ★★ | ★★★ | ✓ | ✅ CORE |
| E3-06 · Datenchaos / Migration | ★★ | ★★★ | ★★★ | ✓ | ⚠️ Add-on strukturiert |
| CRM-Adoption gescheitert | — | ★★★ | — | ✗ nur ICP-2 | ✅ CORE |
| Schlechter Vorpartner | — | ★★★ | ★ | ✗ primär ICP-2 | ⚠️ Assessment fehlt als Produkt |
| Marketing-Sales-Übergabe | ★★ | ★★ | — | ✗ nicht ICP-3 | ⚠️ nur mit Marketing Hub Add-on |
| Investoren- / Beiratsdruck | ★★ | ★★ | ★★ | ✓ | ✅ CORE Basis · ✅ SCALE vollständig |
| Fehlende Skalierbarkeit | ★★★ | ★★ | ★★★ | ✓ | ✅ CORE |

### Technologie-spezifische Pains · Ergänzung

| Pain | Cluster 1 IT-DL | Cluster 2 Agentur | Cluster 3 SaaS | Cluster 4 Consulting | Produkt adressiert? |
|---|---|---|---|---|---|
| E3-07 · Renewal liegt brach | ★★★ | ★ | ★★★ | ★★ | ⚠️ nur SCALE · CORE-Lücke |
| E3-08 · Techniker adoptiert kein CRM | ★★★ | ★★★ | ★★ | ★★★ | ⚠️ kein explizites Deliverable |
| E3-09 · Angebotsverzögerung / CPQ-Lücke | ★★ | ★ | ★ | ★ | ✅ CORE CPQ · ✅ SCALE komplex |
| E3-10 · Multi-Stakeholder unkontrolliert | ★★ | ★ | ★★ | ★★★ | ⚠️ kein explizites Deliverable |
| E3-11 · Techniker-Wissen nie dokumentiert | ★★★ | ★★★ | ★★ | ★★★ | ⚠️ indirekt via Playbook · nicht explizit |

**E3-07 · Renewal liegt brach**
IT-Dienstleister und SaaS haben Renewal-Zyklen — aber keinen Prozess. Verlängerungen
passieren zufällig. Churn durch Inaktivität statt Unzufriedenheit. Aktuell nur in SCALE
mit "Wiederkehrende Deals" adressiert — für CORE-IT-Kunden eine kritische Lücke.

**E3-08 · Techniker adoptiert kein CRM**
Tech-Teams kennen viele Tools — nutzen keines konsequent. Adoption scheitert nicht an
Unwillen sondern an fehlender Prozess-Einbettung. Technikaffinität ist kein Schutz —
sie ist oft der Grund für Adoption-Versagen. Kein explizites Deliverable im aktuellen
Produktumfang. Adressierung: Adoption-by-Design als Designprinzip in Phase 2.

**E3-09 · Angebotsverzögerung / CPQ-Lücke**
Besonders Tech-Distribution und VAR: Angebote dauern 2–4 Tage weil Preise manuell
zusammengestellt werden. Adressiert durch CORE CPQ — muss im Sales-Gespräch aktiv
als Hebel kommuniziert werden.

**E3-10 · Multi-Stakeholder unkontrolliert**
IT-Beratung und Consulting: Deals scheitern nicht in der Evaluation sondern in der
Nachphase weil kein strukturiertes Stakeholder-Tracking existiert. Indirekt adressiert
durch Pipeline-Stages und Custom Properties — kein explizites Deliverable.

**E3-11 · Techniker-Wissen nie dokumentiert**
Wenn der Techniker-Vertriebler kündigt, geht nicht nur seine Pipeline — es gehen
Jahre Kundenhistorie. Adressiert durch CRM-Einrichtung und Playbook — aber nicht
als expliziter Onboarding-Schwerpunkt kommuniziert.

### Kritische Lücken auf einen Blick

| Ebene | Pain | Lücke |
|---|---|---|
| E1 | Finanzielle Risiken | ROI-Kalkulator fehlt — Pain wird benannt aber nicht mit Zahlen beantwortet |
| E1 | KI-Orientierungslosigkeit | Nur in SCALE adressiert — CORE-Kunden ohne KI-Antwort |
| E3 | Schlechter Vorpartner | Assessment kein eigenständiges Produkt |
| E3 | Marketing-Sales-Übergabe | Nur mit Add-on lösbar — muss früh kommuniziert werden |
| E3-07 | Renewal liegt brach | Nur SCALE · CORE-IT-Kunden ohne Lösung |
| E3-08 | Techniker adoptiert nicht | Kein explizites Adoption-by-Design Deliverable |

---

# TEIL 2B · GAINS · POSITIVER ZIELZUSTAND · ICP-DIMENSIONIERT

## Gain-Matrix · Übersicht

| Gain | Universal | ICP-1 | ICP-2 | ICP-3 | B2C | Produkt-Hebel |
|---|---|---|---|---|---|---|
| G1 · Mehr Umsatz bei gleicher Mannschaft | ★★★ | ★★★ | ★★★ | ★★★ | ★★★ | Automation + CPQ + Sequenzen |
| G2 · GF raus aus dem Tagesgeschäft | ★★★ | ★★ | ★★★ | ★★★ | ★★★ | Pipeline + Reporting + Playbook |
| G3 · Vertrieb läuft wenn Top-Performer geht | ★★★ | ★★★ | ★★ | ★★★ | ★★★ | Playbook + Video-Doku + CRM |
| G4 · Mitarbeiterbindung steigt | ★★ | ★★ | ★★★ | ★★ | ★★ | Adoption + Prospecting Workspace |
| G5 · Neuer Vertriebler in 4 Wochen produktiv | ★★★ | ★★★ | ★★ | ★★★ | ★★ | Playbook + Onboarding-Struktur |
| G6 · Ein System statt fünf Tools | ★★★ | ★★ | ★★★ | ★★★ | ★★★ | HubSpot-Konsolidierung |
| G7 · KI-ready während Wettbewerb noch aufräumt | ★★ | ★★ | ★★ | ★★★ | ★★ | SCALE Breeze AI + Datenfundament |
| G8 · Lohnkosten steigen nicht — Umsatz schon | ★★★ | ★★★ | ★★★ | ★★★ | ★★ | Effizienz-Hebel ohne Headcount |
| G9 · Forecast belastbar — Planung auf Datenbasis | ★★★ | ★★ | ★★★ | ★★★ | ★★ | Reporting + Stage-Definitionen |
| G10 · Bestandsumsatz wächst systematisch | ★★ | ★★ | ★★ | ★★★ | ★★ | Renewal-Pipeline + Trigger-Automation |
| G11 · Angebote in Stunden statt Tagen | ★★ | ★★ | ★ | ★ | ★ | CPQ + Quote-to-Cash |

## Gain-Formulierungen · Direkt verwendbar in Sales und Marketing

**G1:** "Gleiche 5 Vertriebler. Gleiche Leads. Mehr Abschlüsse — weil das System jetzt arbeitet, nicht die Person."

**G2:** "Der erste Blick morgens dauert 30 Sekunden. Der GF sieht den Status jedes Deals — ohne einen Anruf."

**G3:** "Wenn Ihr bester Vertriebler kündigt — läuft der Laden weiter."

**G4:** "Vertriebler bleiben länger wenn das System ihnen hilft statt im Weg zu stehen."

**G5:** "Kein 'lern mal von den Kollegen ab'. Neuer Rep folgt dem System — produktiv ab Woche 4."

**G6:** "Was vorher in Excel, WhatsApp und Outlook verteilt war — an einem Ort. Kein Datensilo, kein Suchen, kein Verlust wenn jemand geht."

**G7:** "76 % der KMU scheitern an Datenqualität wenn sie KI einsetzen wollen. Wer viscale durchläuft hat das Fundament — während Wettbewerber noch aufräumen."

**G8:** "Fachkräfte werden teurer. Stellen werden knapper. Die einzige Alternative: mehr Umsatz pro Kopf. Das ist der Hebel. 5 Reps × 28k€ Effizienzlücke = 140k€/Jahr zurückholbar."

**G9:** "Montag, 8:00 Uhr. Kein Telefonmarathon. Kein Schätzen. Der GF sieht in 30 Sekunden was diese Woche schließt — und was nicht."

**G10 · Technologie-spezifisch:** "Wartungsverträge verlängern sich nicht mehr zufällig wenn der Kunde anruft — sondern systematisch 30 Tage vorher. Renewal-Rate von 70% auf 95%+."

**G11 · Technologie-spezifisch:** "Ein Angebot in 4 Stunden statt 3 Tagen. Der Wettbewerber der schneller schickt gewinnt den Deal — unabhängig vom Preis."

## Gain-Zuordnung nach Phase

| Gain | Wann sichtbar | Tier |
|---|---|---|
| G9 · Forecast belastbar | Phase 1 Ende | CORE+ |
| G6 · Ein System | Phase 1 Ende | alle |
| G5 · Onboarding in 4 Wochen | Phase 1–2 | CORE |
| G11 · CPQ-Geschwindigkeit | Phase 2 | CORE |
| G3 · Top-Performer geht — läuft weiter | Phase 2 Ende | CORE |
| G10 · Bestandsumsatz wächst | Phase 2 Ende | CORE (mit Add-on) · SCALE |
| G2 · GF raus aus Tagesgeschäft | Phase 2–3 | CORE |
| G1 · Mehr Umsatz gleiche Mannschaft | Phase 2–3 messbar | CORE |
| G4 · Mitarbeiterbindung | Phase 3 messbar | CORE |
| G8 · Lohnkosten/Umsatz-Ratio | Phase 3 messbar | CORE |
| G7 · KI-ready | Phase 3 + Retainer | SCALE |

---

# TEIL 3 · LÜCKEN-ZUSAMMENFASSUNG · ICP-DIMENSIONIERT

## Priorisierung nach Häufigkeit, Dringlichkeit und ICP-Relevanz

### P1 · Kritisch — sofortige Produktentwicklung sinnvoll

| Lücke | Betroffene Pains | ICP-Relevanz | Empfehlung |
|---|---|---|---|
| HubSpot Assessment als eigenständiges Produkt | Vorpartner-Pain · Tech-Schulden | ICP-2 ★★★ · Tech-Cluster IT-Beratung ★★★ | Pre-Produkt: 2–3 Tage · 2.500–4.500 € · Audit-Report + Roadmap · besonders relevant für IT-Beratung, Systemhäuser, SaaS mit bestehendem Setup |
| Renewal-Pipeline in CORE | E3-07 · Renewal brach | IT-DL ★★★ · SaaS ★★★ | Wiederkehrende Deals als CORE-Modul prüfen oder explizites Add-on mit Preis kommunizieren |
| Adoption-by-Design für Tech-Teams | E3-08 · Techniker adoptiert nicht | Tech alle Cluster ★★★ | Explizites Deliverable: Prozess-Einbettungs-Strategie für technische Teams als Phase-2-Bestandteil |
| Datenmigration-Überraschung im Sales | E3-06 · Datenchaos | alle · ICP-3 ★★★ | Sales aktiv kommunizieren: Migration ist Add-on |
| ROI-Kalkulator fehlt | alle Pains | alle · CFO universal | Berechnungsmodell als Angebots-Bestandteil |

### P2 · Relevant — mittelfristig schließen

| Lücke | Betroffene Pains | ICP-Relevanz | Empfehlung |
|---|---|---|---|
| Adoption-Monitoring nach Go-Live | CRM-Adoption | ICP-2 ★★★ · Tech ★★★ | Login-Rate + Deal-Updates als Phase-3-KPI |
| Video-Dokumentation nicht standardisiert | E3-02 · Personenabhängigkeit | alle | Format, Anzahl, Qualität als Deliverable |
| Lead-Quellen-Mapping fehlt | E3-03 · Leads versickern | ICP-3 ★★★ · ICP-1 ★★ | Als Phase-1-Worksheet |
| Multi-Stakeholder-Tracking | E3-10 · Consulting-Pain | IT-Beratung ★★★ | Custom Properties + Stage-Definition für mehrstufige Deals |
| Techniker-Wissen-Dokumentation | E3-11 | IT-DL ★★★ · Agentur ★★★ | Als expliziter Onboarding-Schwerpunkt in Phase-1-Kickoff |
| Marketing-Sales-Alignment Workshop | Marketing-Attribution | ICP-1 ★★ · ICP-2 ★★ | Optionales Phase-2-Modul |
| Sales-Onboarding neuer MA nach Monat 6 | Personenabhängigkeit | alle | Als Retainer-Leistung |
| Qualifizierungsframework als Deliverable | E3-01 · Blindflug | alle | BANT / MEDDIC als Playbook-Submodul |

### P3 · Nice-to-have — langfristig

| Lücke | Betroffene Pains | ICP-Relevanz | Empfehlung |
|---|---|---|---|
| Data Governance Guidelines | E3-06 · Datenchaos | ICP-2 ★★ · ICP-3 ★★ | Phase-3-Modul optional |
| Emotionaler Onboarding-Moment | Vorpartner-Pain | ICP-2 ★★★ | Kickoff-Design "Wir starten anders" |
| CFO-Dashboard-Template | Investorendruck | alle | Custom-Dashboard-Vorlage je Geschäftsmodell |
| Wettbewerbs-Differenzierung Tech-spezifisch | alle | Tech alle Cluster | Differenzierungsmatrix gegen HubSpot-Partner mit IT-Fokus + RevOps-Agenturen |

---

# TEIL 4 · GESAMTBEWERTUNG & OFFENE LÜCKEN

## Coverage-Score je ICP

| Pain | ICP-1 CORE | ICP-2 CORE | ICP-3 CORE | SCALE |
|---|---|---|---|---|
| E3-01 · Forecast | ✅ | ✅ | ✅ | ✅ |
| E3-02 · Personenabhängigkeit | ✅ | ✅ | ✅ | ✅ |
| E3-03 · Leads versickern | ✅ | ✅ | ✅ | ✅ |
| E3-04 · Verwaltung statt Verkauf | ✅ | ✅ | ✅ | ✅ |
| E3-05 · Wachstum teurer | ✅ | ✅ | ✅ | ✅ |
| E3-06 · Datenchaos | ⚠️ | ⚠️ | ⚠️ | ⚠️ |
| E3-07 · Renewal brach | ⚠️ | ⚠️ | ⚠️ | ✅ |
| E3-08 · Techniker adoptiert nicht | ⚠️ | ⚠️ | ⚠️ | ⚠️ |
| E2-01 · Kontrollverlust | ✅ | ✅ | ✅ | ✅ |
| E1-02 · KI-Druck | ⚠️ Fundament | ⚠️ Fundament | ⚠️ Fundament | ✅ |
| Coverage gesamt | 7/10 ✅ | 7/10 ✅ | 7/10 ✅ | 9/10 ✅ |

Fazit: viscale® CORE löst 7 von 10 Kern-Pains vollständig — inkl. Technologie-Pains.
E3-06 (Datenchaos), E3-07 (Renewal) und E3-08 (Adoption Tech) sind die drei
systematischen Lücken. SCALE schließt 9/10 — nur E3-08 bleibt ohne explizites Deliverable.

## Offene P1-Lücken · Handlungsrelevant

| Priorität | Lücke | Betroffene Pains | Empfehlung |
|---|---|---|---|
| P1 | Data Governance Standard fehlt | E3-06 alle ICPs | Datenhygiene-Checkliste + Verantwortlichkeits-Template als Phase-3-Deliverable |
| P1 | ROI-Tracking-Template fehlt | Anja Kessler Gain | Standard-Report nach 3/6/12 Mo.: Effizienzgewinn, Forecast-Abweichung, Lead-Reaktionszeit |
| P1 | Assessment als Pre-Produkt | E3-06 ICP-2 · Tech-Schulden | HubSpot Audit eigenständig: 2–3 Tage · 2.500–4.500 € · Output: Report + Roadmap |
| P1 | Renewal-Pipeline in CORE | E3-07 IT-DL · SaaS | Wiederkehrende Deals als CORE-Modul oder Add-on mit Preis kommunizieren |
| P1 | Adoption-by-Design Tech | E3-08 Tech alle Cluster | Prozess-Einbettungs-Strategie als explizites Phase-2-Deliverable |
| P2 | Video-Dokumentation nicht standardisiert | E3-02 · E2-02 | Format, Anzahl, Qualitätsstandard als Deliverable definieren |
| P2 | Adoption-Monitoring nach Go-Live | CRM-Adoption ICP-2 | Login-Rate + Deal-Updates als Phase-3-KPI |
| P2 | Lead-Quellen-Mapping fehlt | E3-03 ICP-3 | Als Phase-1-Worksheet explizit machen |
| P2 | Multi-Stakeholder-Tracking | E3-10 IT-Beratung | Custom Properties + Stage-Definition für mehrstufige Deals |

---

Stand: Mai 2026 · viscale® · viminds · Intern · Technologie-Fokus
Basis: strategie_pricing_v2 · Dok 05/06/07 · F02 Personas · Marktdaten DACH 2026
