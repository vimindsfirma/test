# VISCALE · Referenzen & Testimonials
**viminds · Intern · Stand 2026-06 · v12**

---

## Überblick

Jedes abgeschlossene viscale-Projekt wird auf sieben Referenzformate hin qualifiziert und systematisch bearbeitet. Ziel ist eine wachsende, aktiv gepflegte Referenz-Pipeline die Vertrieb und Marketing mit konkreten Beweisen versorgt.

---

## Die sieben Formate

| # | Format | Wo | Wer fragt | Wann |
|---|---|---|---|---|
| 1 | Case Study | PDF + Website | PM per Interview-Call (30 Min.) | Ende Phase 3 |
| 2 | HubSpot-Review | HubSpot Anbieterverzeichnis | PM per E-Mail | Ende Phase 2 |
| 3 | LinkedIn-Testimonial | LinkedIn (Kurz + Lang) | PM per E-Mail oder persönlich | Ende Phase 2 / 3 |
| 4 | Google Review | Google Business | PM per E-Mail | Ende Phase 2 |
| 5 | Testimonial Video | Website viscale · Social | PM persönlich | Ende Phase 3 |
| 6 | Web-Referenz | viminds.de/referenzen | PM | Ende Phase 3 |
| 7 | HubSpot Blog-Referenz | HubSpot Blog | PM via Command oder Artifact | Ende Phase 2 / 3 |

---

## Timing

**Ende Phase 2** — wenn das System läuft und erste Ergebnisse sichtbar sind.
HubSpot-Review + Google Review + LinkedIn-Kurzform + Blog-Referenz (DRAFT) per E-Mail anfragen.
Alle drei Links in einer Mail, kurze persönliche Ansprache, kein Template-Ton.

**Ende Phase 3** — wenn messbare Ergebnisse vorliegen.
Case Study + Testimonial Video + LinkedIn-Langform + Web-Referenz persönlich anfragen — nie per E-Mail.
Blog-Referenz auf PUBLISHED setzen wenn Case Study freigegeben.

---

## Ablage & Tracking

### Referenz-Pipeline Sheet

**Sheet-ID (AKTUELL):** `1vQwLbF3hSjMwMgdlX1gno-J5G0qep3y80pAl2moE848`
**URL:** https://docs.google.com/spreadsheets/d/1vQwLbF3hSjMwMgdlX1gno-J5G0qep3y80pAl2moE848/edit
**Backup (alt):** `1x44B4PBZ6KDhiTkcssbyAFVhzw-8mxTqZkI3etHfeCQ`

**Spaltenstruktur (12 Spalten · fest):**
A=KKZ · B=Kunde · C=Branche · D=Tier · E=Delivery Fokus · F=Phase/Status · G=HubSpot-Review · H=Google Review · I=Testimonial Video · J=Referenz (Web) · K=Referenz-Doc · L=Status-Notiz

**Feldbeschreibung:**
- **G HubSpot-Review** — Ja / Nein / – · manuell setzen wenn Kunde Review veröffentlicht hat
- **H Google Review** — Ja / Nein / – · manuell setzen wenn Kunde Review veröffentlicht hat
- **I Testimonial Video** — URL wenn Video im Kunden-Drive-Ordner vorhanden · sonst –
- **J Referenz (Web)** — URL zur publizierten Referenz auf viminds.de/referenzen/... · wird nach `blog-referenz [Kunde]` automatisch eingetragen
- **K Referenz-Doc** — Link zum Google Doc in 08-Referenzen · muss als erstes angelegt werden
- **L Status-Notiz** — Freitext für Prozessstatus · z.B. "E-Mail raus 12.06" · "Retro ausstehend" · "O-Ton + KPIs fehlen"

**Status-Werte für G/H:** `–` · `Ja` · `Nein`

### Sheet-Schutzregeln · IMMER einhalten

**Vor jedem Write:** `readSheet` → Header-Check (A1 = "KKZ") → Zielzeile per KKZ finden → gezielt schreiben.

**writeSheet funktioniert nur zuverlässig für:**
- Komplette Zeile ab A{n} schreiben — nie einzelne Spalten-Ranges wie `J19`
- Neue Zeilen via vollständige Zeile ab A{n}
- Header-Zeile neu setzen

**Wenn Spalte J (Referenz-Web) gesetzt werden soll:**
```python
# Komplette Zeile lesen, J ersetzen, zurückschreiben
result = drive("readSheet", {"sheetId": SHEET_ID, "range": f"A{row_num}:L{row_num}"})
row = result.get("values", [[]])[0]
while len(row) < 12: row.append("")
row[9] = blog_url  # J = Index 9
drive("writeSheet", {"sheetId": SHEET_ID, "range": f"A{row_num}", "values": [row]})
```

**ACHTUNG:** `writeSheet` meldet success:true auch wenn der Write nicht durchgeht — immer danach `readSheet` zur Verifikation aufrufen. Wenn Wert nicht übernommen: Zeile komplett neu schreiben (komplette Zeile lesen → J ersetzen → zurückschreiben).

---

## Format 1 · CASE STUDY

### Was eine Case Study ist

Eine Case Study erzählt Transformation — nicht Technik. Der Kern ist immer der Vorher/Nachher-Zustand der Arbeitsrealität. Keine Feature-Liste, kein Prozessbericht.

**Die fünf Fragen:**
1. **Situation** — Wo stand der Kunde vorher.
2. **Auslöser** — Warum jetzt, warum viscale.
3. **Umsetzung** — Was konkret gemacht wurde.
4. **Ergebnis** — Konkrete Zahlen oder Vorher/Nachher.
5. **Statement** — O-Ton des Entscheiders.

### Die acht Pain/Gain-Achsen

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

### Tonalität

Transformation der Arbeitsrealität · Sprache des GF · kein Ausrufezeichen · kein Superlativ · keine Floskeln

### Datenvalidierung · Pflicht

Branche immer gegen aktuelle Kundenwebsite prüfen — nie aus alten Docs übernehmen. Zahlen nur wenn bestätigt.

---

## Format 2 · HUBSPOT-REVIEW

**Wann:** Ende Phase 2 · per E-Mail zusammen mit Google Review und LinkedIn-Kurzform
**Skill:** `HubSpot-Bewertung [Kunde]` → strukturierte Abfrage → fertiger Text + Tätigkeitsliste

---

## Format 3 · LINKEDIN-TESTIMONIAL

**Kurzform** (150–300 Zeichen) · Ende Phase 2 · O-Ton als eigenständiger Post
**Langform** (800–1.500 Zeichen) · Ende Phase 3 · Before/After-Geschichte von viminds

---

## Format 4 · GOOGLE REVIEW

**Wann:** Ende Phase 2 · gleiche Mail wie HubSpot-Review
Vorschlagstext in Kundenstimme · 3–5 Sätze · direkt kopierbar

---

## Format 5 · TESTIMONIAL VIDEO

**Wann:** Ende Phase 3 · persönlich ansprechen — nie per E-Mail
60–90 Sek. · Hochformat für Social · Querformat für Website

**Leitfragen je ICP:**
- ICP-1/2: Wie hat euer Vertrieb vor viscale funktioniert? Was hat sich konkret verändert?
- ICP-3: Wann hast du gemerkt dass das kein Zustand ist? Was bedeutet es dass es heute ohne dich läuft?

---

## Format 6 · WEB-REFERENZ

`web-referenz [Kunde]` → produziert alle Sektionen auf Basis der Case-Study-Daten

**Pflicht vor Go-Live:**
- Branche gegen aktuelle Website validiert
- Mind. 2 Herausforderungen in Kundensprache
- Mind. 3 Ergebnisse (1 mit Zahl)
- O-Ton mit Name + Rolle (ohne O-Ton kein Go-Live)

---

## Format 7 · HUBSPOT BLOG-REFERENZ

### Was das ist

Vollständige HubSpot Blog-Referenz — direkt als DRAFT via API angelegt. Nutzt das viminds-Referenz-Template mit allen Custom-Widgets. Projektinfos aus Drive, Bilder gecrawlt oder KI-generiert, Texte durch Wingman geschärft.

### Wann verwenden

- Ende Phase 2 → als DRAFT anlegen
- Ende Phase 3 → DRAFT auf PUBLISHED setzen wenn Case Study freigegeben
- Wenn Web-Referenz noch nicht live ist und schnell ein Online-Asset gebraucht wird

---

### VOLLSTÄNDIGER WORKFLOW · blog-referenz [Kunde]

#### SCHRITT 1 · Projektinfos laden

- Referenz-Pipeline Sheet lesen (ID: `1vQwLbF3hSjMwMgdlX1gno-J5G0qep3y80pAl2moE848`) → KKZ, Referenz-Doc-Link (Spalte K), Referenz-Web-Status (Spalte J)
- Referenz-Doc laden (`readDoc`) → Ausgangslage, Lösung, Ergebnisse, O-Ton, Branche extrahieren
- Prüfen: existiert bereits ein Blog-Post in Spalte J? → wenn ja PM fragen ob Update oder Neuanlage

#### SCHRITT 2 · Website crawlen (Sub-Skill: web-scraper)

`view /mnt/skills/organization/web-scraper/SKILL.md` laden.

**Warum Browserless statt BeautifulSoup:**
Die meisten Unternehmenswebsites laden Bilder lazy via JavaScript. BeautifulSoup sieht nur leere `src=""`-Attribute. Browserless rendert die Seite vollständig inkl. JavaScript, scrollt die Seite und gibt alle geladenen Bild-URLs zurück.

**Vorgehen:**
```python
code = """
export default async ({ page }) => {
  await page.goto(URL, { waitUntil: 'networkidle2', timeout: 25000 });
  await new Promise(r => setTimeout(r, 4000));
  await page.evaluate(() => window.scrollTo(0, document.body.scrollHeight));
  await new Promise(r => setTimeout(r, 2000));
  const imgs = await page.evaluate(() => {
    return Array.from(document.querySelectorAll('img')).map(img => ({
      src: img.currentSrc || img.src || '',
      alt: img.alt || '',
      w: img.naturalWidth, h: img.naturalHeight
    })).filter(i => i.src && i.w > 80 && i.h > 80);
  });
  return { data: imgs, type: 'application/json' };
};
"""
```

**Was extrahieren:**
- Logo: `og:image` → `apple-touch-icon` → `img[alt*=logo]` → erste valide URL
- Branche: aus `meta[name=description]` via Claude extrahieren
- Fotos: alle Bilder > 200x150px ohne logo/icon/favicon im Pfad — herunterladen und PM zeigen

**Wenn kein Logo direkt zugänglich:**
Vollständige URL aus Browserless-Rendering holen — Dateinamen sind oft abgeschnitten. Vollständige URL mit Extension (.jpg/.svg/.png) ausprobieren. Als letzter Ausweg: Screenshot via Browserless mit 2x deviceScaleFactor → Logo oben links ausschneiden (PIL crop).

**Wenn CDN Logo blockiert (403):**
```python
# Screenshot mit 2x Auflösung
r = requests.post(f"{BL_URL}/screenshot?token={BL_TOKEN}",
    headers={"Content-Type": "application/json"},
    json={"url": URL, "options": {"fullPage": False, "type": "jpeg", "quality": 90},
          "viewport": {"width": 1440, "height": 900, "deviceScaleFactor": 2}}, timeout=30)
img = Image.open(io.BytesIO(r.content))
logo = img.crop((20, 20, 500, 130))  # Oben links anpassen
```

**Bilder direkt herunterladen:**
```python
headers = {"User-Agent": "Mozilla/5.0", "Referer": "https://kundenwebsite.de/"}
r = requests.get(img_url, headers=headers, timeout=15)
```

PM zeigt gefundene Bilder — PM entscheidet welche verwendet werden.

**Entscheidung Bildstrategie (PM fragt):**
1. Echtes Kundenfoto direkt verwenden → wenn Auflösung ausreicht (min. 1200px Breite für Header)
2. Echtes Foto als Basis → KI-Upscale via ESRGAN wenn zu klein
3. KI-Bild generieren → wenn kein passendes Foto vorhanden oder Thema zu abstrakt
4. PDF-Broschüre crawlen → Seiten als hochauflösende Bilder rendern (pypdfium2, scale=4.0) → PM wählt

**PDF als Bildquelle:**
```python
import pypdfium2 as pdfium
pdf = pdfium.PdfDocument(pdf_path)
page = pdf[4]  # 0-basiert
bitmap = page.render(scale=4.0)
img = bitmap.to_pil()
# Dann PIL crop für gewünschten Bereich
```

#### SCHRITT 3 · Bildstrategie umsetzen

**Größenprüfung vor Verwendung:**
- Header-Bild: mind. 1200px Breite — kleiner → upscalen
- Card-Bilder (viminds-fx-cards): 800x1067px (Hochformat) oder quadratisch
- Logo: SVG bevorzugt — PNG mind. 275px Breite

**KI-Upscale wenn nötig:**
```python
# ESRGAN via fal.ai — base64 Input
import base64
with open(img_path, "rb") as f:
    img_b64 = base64.b64encode(f.read()).decode()
img_data_url = f"data:image/jpeg;base64,{img_b64}"

r = requests.post("https://queue.fal.run/fal-ai/esrgan",
    headers={"Authorization": f"Key {FAL_KEY}", "Content-Type": "application/json"},
    json={"image_url": img_data_url, "scale": 2}, timeout=30)
# status_url + response_url aus Queue-Response verwenden
```

**KI-Bild generieren (FLUX Pro für Finalbilder):**
```python
# Immer requests verwenden — nie urllib für fal.ai
FAL_KEY = "29ca4b9c-5d1b-4d82-850e-e2cc42b329cc:5dde8c9b319f9cfd32ba7582227eda18"
HEADERS = {"Authorization": f"Key {FAL_KEY}", "Content-Type": "application/json"}

r = requests.post("https://queue.fal.run/fal-ai/flux-pro/v1.1",
    headers=HEADERS,
    json={"prompt": prompt, "image_size": {"width": w, "height": h}, "num_images": 1},
    timeout=30)
q = r.json()
status_url   = q["status_url"]    # DIREKT aus Response — nie selbst zusammenbauen
response_url = q["response_url"]  # DIREKT aus Response

while True:
    time.sleep(5)
    s = requests.get(status_url, headers=HEADERS, timeout=15).json()
    if s.get("status") == "COMPLETED":
        result = requests.get(response_url, headers=HEADERS, timeout=15).json()
        url = result["images"][0]["url"]
        break
```

**Prompt-Regeln für Card-Bilder:**
- Immer thematisch passend zum Card-Inhalt — nicht generisch
- Kein Text, kein Logo, keine erkennbaren Personen mit Gesicht
- Stil: fotorealistisch, clean, corporate, warm light
- Card-Format: Hochformat (800x1067) oder quadratisch

**Bilder in HubSpot hochladen:**
```python
boundary = "----FormBoundary7MA4YWxkTrZu0gW"
options = '{"access":"PUBLIC_INDEXABLE"}'
pre  = (f"--{boundary}\r\nContent-Disposition: form-data; name=\"file\"; filename=\"{filename}\"\r\nContent-Type: {mime}\r\n\r\n").encode()
post = (f"\r\n--{boundary}\r\nContent-Disposition: form-data; name=\"folderPath\"\r\n\r\nviscale-referenzen\r\n--{boundary}\r\nContent-Disposition: form-data; name=\"options\"\r\n\r\n" + options + f"\r\n--{boundary}--\r\n").encode()
req = urllib.request.Request("https://api.hubapi.com/files/v3/files",
    data=pre+img_bytes+post,
    headers={"Authorization": f"Bearer {HS_TOKEN}", "Content-Type": f"multipart/form-data; boundary={boundary}"},
    method="POST")
# Gibt URL zurück: https://viminds.de/hubfs/viscale-referenzen/dateiname.jpg
```

#### SCHRITT 4 · Wingman-Qualitätsprüfung

Für jedes Modul: Claude prüft extrahierten Text. Wenn zu dünn oder zu generisch → max. 2 Rückfragen. Wenn gut → geschärfte Version vorlegen → PM bestätigt.

| Modul | Mindestanforderung |
|---|---|
| Ausgangslage | Branchenspezifisch · mind. 2 konkrete Probleme · kein Feature-Report |
| Lösung | Mechanismus beschrieben · viscale® + HubSpot-Produkte genannt |
| Ergebnisse/KPIs | Mind. 1 Zahl oder konkreter Zustand · outcome-orientiert |
| Herausforderungen | Direkte Gegenüberstellung Problem → Lösung · je 4 Punkte |
| O-Ton | Vorher/Nachher oder Zahl · Name · Rolle |

**Freigabe-Logik:**
- Wenn O-Ton fehlt → PM fragen ob DRAFT trotzdem anlegen (O-Ton Platzhalter) oder warten
- Wenn KPIs fehlen → Platzhalter `[Zahl einfügen]` setzen · PM trägt Zahlen direkt im HubSpot-Editor ein
- Nie erfundene Zahlen einsetzen

#### SCHRITT 5 · Blog-Post anlegen (HubSpot API)

**API-Endpunkt:** `POST https://api.hubapi.com/blogs/v3/blog-posts`
**Blog-ID:** `170557364592` (viminds Referenz-Blog)

**Titel-Regeln:**
- `name` = nur `name` setzen — `htmlTitle` NIE explizit im POST angeben, folgt automatisch
- Wenn sie auseinanderlaufen: HubSpot sperrt `htmlTitle` → "Überschrift ist Pflichtfeld" beim Veröffentlichen → einziger Fix: Post löschen + neu anlegen
- Titel NIE im HubSpot-Editor manuell anfassen — entkoppelt `htmlTitle` sofort
- Kein "viscale® Referenz" im Titel — outcome-orientiert
- Format: `[Kundenname] · [Transformation in 5–7 Wörtern]`
- Beispiel gut: `AlsterText · KI im Produkt, System im Vertrieb`
- Beispiel schlecht: `viscale® Referenz · AlsterText · KI-Software & Medizinische Dokumentation`

**Widget-Struktur (HubSpot Referenz-Template):**

Das Template nutzt Custom-Module — nicht `postBody`. Alle Inhalte gehen in `widgets`.

**KRITISCH — PUT-Regel:**
HubSpot Blog API überschreibt bei PUT alle nicht gesendeten Widgets mit leeren Werten.
```python
# 1. Post vollständig lesen
post = hs_get(f"/blogs/v3/blog-posts/{POST_ID}")
widgets = copy.deepcopy(post.get("widgets", {}))

# 2. Nur die zu ändernden Widgets ersetzen
widgets["zu-aenderndes-widget"] = { ... }

# 3. PUT mit ALLEN Widgets + Meta
result = hs_put(f"/blogs/v3/blog-posts/{POST_ID}", {**post, "widgets": widgets})
```

**Widget-Übersicht:**

| Widget | Inhalt | module_id |
|---|---|---|
| `logo` | Kundenlogo · spacing margin-top: 2rem, margin-bottom: 3rem | 164008357694 |
| `viminds-cs-feature` | Hauptbild + Sidebar (Branche, Leistungen, Link) | 180599315715 |
| `viminds-rich-text` | Über Kunde + Haupttext | 164007363128 |
| `viminds-fx-cards` | Effect Cards (3 Themenblöcke) | 183020741039 |
| `viminds-challenges-2024` | Herausforderungen & Lösungen | 182085376795 |
| `viminds-kpi-compact` | KPI-Zahlen (3 Kacheln) | 169943231154 |
| `viminds-cs-testimonial` | O-Ton + Autorenbild + Logo | 180599412319 |
| `experts-headline` | Headline über Kontakt-Sektion · individuell formulieren | 162404656562 |
| `experts-local` | Team-Kontakte Dennis/Tim/Andrea · von SKC kopieren | – |
| `t_testimonial` | Testimonial-Sektion an/aus | – |
| `t_phone_mockup` | Phone-Mockup · false für Referenz-Posts | – |
| `t_viminds_cs_metrics` | KPI-Sektion an/aus · true | – |
| `viminds-similar-references` | Ähnliche Referenzen · von SKC kopieren | – |

**viminds-fx-cards Struktur (Effect Cards):**
```json
{
  "module_id": 183020741039,
  "cards": [
    {
      "image": { "src": "URL", "alt": "...", "width": 800, "height": 1067,
                 "max_width": 800, "max_height": 1067, "size_type": "auto_custom_max", "loading": "eager" },
      "contents": {
        "text": "<div>Card-Titel</div><p>Beschreibung...</p>",
        "list": [
          {"item_name": "Bullet 1"},
          {"item_name": "Bullet 2"},
          {"item_name": "Bullet 3"}
        ],
        "button": { "buttontext": "Mehr erfahren",
          "buttonlink": {"no_follow": false, "open_in_new_tab": false,
            "url": {"href": "", "type": "EXTERNAL"}}}
      }
    }
  ]
}
```

**viminds-kpi-compact Regeln:**
- `arrow`: immer `"up"` wenn keine echten Zahlen — nie `"down"` ohne Kontext
- `number`: echte Zahl wenn bekannt, sonst `0` als Platzhalter
- Wenn keine Zahlen: Platzhalter-Text in `text` Feld

**experts-headline:**
- Muss echten individuellen Text enthalten — referenz-spezifisch, nie leer lassen
- Ist die Headline der Kontakt-Sektion — nicht doppeln mit Template-Text

**t_testimonial:**
- `false` solange kein O-Ton vom Kunden vorhanden
- Erst auf `true` setzen wenn Zitat, Name und Rolle bestätigt

**Pflicht-Widgets die immer mitgesendet werden müssen:**
- `experts-local` — von SKC (ID: `183181092766`) kopieren
- `viminds-similar-references` — von SKC kopieren
- `blogAuthorId: "10479981582"` (viminds Online-Redaktion) immer setzen

#### SCHRITT 6 · Nachbereitung

- Referenz-Pipeline Sheet Spalte J: Blog-Post-URL eintragen (komplette Zeile lesen → J ersetzen → zurückschreiben)
- Referenz-Doc (08-Referenzen): Format-7-Sektion mit Post-ID + URL ergänzen
- Changelog-Eintrag: `[DATUM] | Blog-Referenz DRAFT | [KKZ] · [Kunde] | Post-ID: [ID] | URL: [URL]`

---

### QUALITÄTSCHECK vor Go-Live

```
☐ Titel: outcome-orientiert — kein "viscale® Referenz" im Namen
☐ name = htmlTitle — nie htmlTitle explizit setzen, nie im Editor anfassen
☐ blogAuthorId: 10479981582 (viminds Online-Redaktion) gesetzt
☐ Hauptbild: min. 1200px Breite — kleiner → upscalen
☐ Logo: gecrawlt + validiert + in HubSpot hochgeladen (nicht direkt verlinkt)
☐ Branche: gegen aktuelle Kundenwebsite validiert
☐ Ausgangslage: beginnt mit Problem — kein Feature-Report
☐ viscale® + HubSpot-Produktnamen im Fließtext vorhanden
☐ Effect Cards: 3 Cards · je thematisch passendes Bild + 3 Bullets
☐ Card-Bilder: thematisch passend — nicht generisch
☐ KPI-Pfeile: alle "up" wenn keine echten Zahlen
☐ Herausforderungen: direkte Gegenüberstellung · je 4 Punkte
☐ O-Ton: wenn vorhanden → Vorher/Nachher + Name + Rolle
☐ O-Ton: wenn nicht vorhanden → t_testimonial: false
☐ experts-headline: individueller referenz-spezifischer Text — nie leer
☐ experts-local + viminds-similar-references: immer mitgesendet
☐ Post-Status: DRAFT — nie PUBLISHED ohne PM-Freigabe
☐ Pipeline-Sheet Spalte J: URL eingetragen + verifiziert
☐ Changelog: Eintrag gesetzt
```

---

### BEKANNTE BUGS & LÖSUNGEN

| Problem | Ursache | Fix |
|---|---|---|
| Alle Widgets leer nach PUT | Nur Teilwidgets gesendet | Erst lesen → mergen → PUT mit allen Widgets |
| Bilder nicht sichtbar im Editor | Falsche Widget-Struktur (`postBody` statt `widgets`) | Referenz-Template nutzt Custom-Widgets — nie `postBody` |
| Effect Cards zeigen Dummy-Inhalt | `viminds-phone` statt `viminds-fx-cards` | Korrektes Widget: `viminds-fx-cards` mit `module_id: 183020741039` |
| Pfeil nach unten bei KPI ohne Zahl | `arrow: "down"` gesetzt | Immer `"up"` wenn keine echten Zahlen |
| Bild leer im cs-feature Widget | `size_type` falsch oder Dimensionen fehlen | `size_type: "auto"` + width/height angeben |
| Logo-URL lädt nicht | Direkt von Kundenwebsite verlinkt | Immer in HubSpot File Manager hochladen → HubSpot-URL verwenden |
| Logo CDN 403 | Webflow/andere CDNs sperren direkte Downloads | Browserless Screenshot 2x → PIL crop oben links |
| Bilder lazy-loaded, BeautifulSoup sieht sie nicht | JavaScript-Rendering nötig | Browserless verwenden + 4s warten + einmal scrollen |
| fal.ai 403 mit urllib | urllib wird geblockt für fal.ai | Immer `requests` für fal.ai — nie `urllib` |
| fal.ai Poll-Fehler | Endpunkt selbst zusammengebaut | `status_url` + `response_url` direkt aus Queue-Response nehmen |
| HubSpot Blog-API 404 | Falscher Endpunkt `/cms/v3/blogs/posts` | Korrekter Endpunkt: `/blogs/v3/blog-posts` |
| CMS-Scope fehlt | Private App Token ohne content-Scope | HubSpot → Settings → Integrations → Private Apps → CMS-Scope aktivieren |
| htmlTitle Pflichtfeld-Fehler beim Veröffentlichen | `name` und `htmlTitle` auseinander | Nur `name` setzen — nie `htmlTitle` explizit. Wenn entkoppelt: Post neu anlegen |
| Titel im Editor manuell geändert → htmlTitle gesperrt | HubSpot entkoppelt `htmlTitle` sofort | Titel NIE im Editor anfassen — einziger Fix: Post neu anlegen |
| "Überschrift ist Pflichtfeld" obwohl Titel korrekt | `experts-headline` leer oder Whitespace | Muss echten individuellen Text enthalten |
| `experts-local` und `viminds-similar-references` fehlen | Beim PUT nicht mitgesendet | Immer von SKC (ID: `183181092766`) kopieren |
| experts-headline doppelt mit Template-Headline | Generischer Text statt individueller | `experts-headline` = Headline der Kontakt-Sektion — individuell formulieren |
| writeSheet meldet success aber schreibt nichts | Script-Bug bei Spalten-Range-Writes | Komplette Zeile lesen → Wert ersetzen → komplette Zeile zurückschreiben |
| Sheet-Header korrumpiert durch falschen Write | writeSheet auf A1 mit falschen Daten | Vor jedem Write: Header-Check A1 = "KKZ" |

---

### SUB-SKILL LOADING

| Sub-Skill | Wann laden | Pfad |
|---|---|---|
| Web Scraper | Schritt 2 · immer | `view /mnt/skills/organization/web-scraper/SKILL.md` |
| Image Generation | Schritt 3 · wenn KI-Bild gewünscht | `view /mnt/skills/organization/image-generation/SKILL.md` |
| Video Generation | Optional | `view /mnt/skills/organization/video-generation/SKILL.md` |
| HubSpot-Bewertung | Wenn gleichzeitig Format 2 | `HubSpot-Bewertung [Kunde]` Skill |

---

### ARTIFACT · Referenz Builder

Für Tabea und Andrea: React-Artifact `referenz-builder-v2` im viscale Project-Chat.

- Schritt 0: KKZ eingeben → Projektgedächtnis laden → alle Module vorausgefüllt
- Schritt 1: Kunde + Logo crawlen (Browserless)
- Schritte 2–6: Wingman aktiv · Rückfragen wenn Inhalt zu dünn
- Schritt 7: Bilder — Hero + Extras via fal.ai
- Schritt 8: Preview → HubSpot DRAFT anlegen

---

## Referenz-Dokument-Struktur · Vorlage

Pro Kunde ein Google Doc in `Marketing und Sales / 08-Referenzen`.
Name: `Referenz [KKZ] [Kundenname]`

```
REFERENZ-DOC · [KKZ] · [Kundenname]
Stand: [Datum] · Status: [Entwurf / Freigegeben]

── STAMMDATEN ──────────────────────
Kunde:            [Name]
Branche:          [Branche]
Delivery Fokus:   [HubSpot-Module]
Tier:             [START / CORE / SCALE]
Projektzeitraum:  [von – bis]

── 1 · CASE STUDY ──────────────────
── 2 · HUBSPOT-REVIEW ──────────────
── 3 · LINKEDIN-TESTIMONIAL ────────
── 4 · GOOGLE REVIEW ───────────────
── 5 · TESTIMONIAL VIDEO ───────────
── 6 · WEB-REFERENZ ────────────────
── 7 · HUBSPOT BLOG-REFERENZ ───────
Status:           [– / DRAFT / Freigegeben / PUBLISHED]
HubSpot Post-ID:  [numerische ID]
URL:              [viminds.de/referenzen/...]
```

---

## Commands · Übersicht

| Trigger | Was passiert |
|---|---|
| `blog-referenz [Kunde]` | Format 7 vollständiger Workflow |
| `Referenz qualifizieren [Kunde]` | Projektgedächtnis → Delta + O-Töne + Empfehlung |
| `case-study schreiben [Kunde]` | Vollständiger Case-Study-Prozess |
| `web-referenz [Kunde]` | Website-Sektionen produzieren |
| `Referenz-Pipeline zeigen` | Sheet lesen → Status aller Kunden |
| `Referenz-Briefing [Kunde]` | Retrospektives Briefing (Altkunden) |
| `HubSpot-Bewertung [Kunde]` | Text für Anbieterverzeichnis |

---

## KPI-Vorschläge · Wenn keine Zahlen vorliegen

| Metrik | Realistischer Bereich |
|---|---|
| Lead-Reaktionszeit | von 4–48h auf <5 Min. |
| Close Rate Steigerung | +2–4 Prozentpunkte |
| Deal-Laufzeit Reduktion | 15–30 % kürzer |
| Angebotserstellung (CPQ) | 50–70 % Zeitersparnis |
| Forecast-Genauigkeit | von Bauchgefühl auf ±15 % |

---

## Warum nicht alle Formate bei jedem Kunden

| Situation | Empfehlung |
|---|---|
| Erste Ergebnisse, Kunde engagiert | HubSpot-Review + Google Review + LinkedIn-Kurzform + Blog-DRAFT |
| Messbare KPI-Verbesserung | Case Study + LinkedIn-Langform + Blog PUBLISHED |
| Starke persönliche Beziehung | Testimonial Video |
| Kurzprojekt / wenig Ergebnisse | Nur Reviews |
| Kunde zögerlich | Nur Google Review |

---

## Bekannte IDs

| Ressource | ID |
|---|---|
| Ordner 08-Referenzen (Marketing) | `1mK0Ns-k1Jt4-3zCo4YgHCjxFbQ5rjzHp` |
| Referenz-Pipeline Sheet (AKTUELL) | `1vQwLbF3hSjMwMgdlX1gno-J5G0qep3y80pAl2moE848` |
| Referenz-Pipeline Sheet (BACKUP alt) | `1x44B4PBZ6KDhiTkcssbyAFVhzw-8mxTqZkI3etHfeCQ` |
| Format-7-Skill-Doc (Drive) | `1aa_8MfRlJD01iNHJj1DDRi6Jqpgb-k7ViyNlrv-EfBQ` |
| HubSpot Referenz-Blog-ID | `170557364592` |
| HubSpot Account-ID | `5713393` |
| HubSpot File-Ordner | `viscale-referenzen` (unter `viminds.de/hubfs/`) |
| HubSpot Blog-Autor viminds Online-Redaktion | `10479981582` |
| SKC Post (Referenz-Template-Basis) | `183181092766` |
| AlsterText Blog-Post-ID | `214906777382` · `viminds.de/referenzen/referenz-alstertext-ki-produkt-system-vertrieb` |
| Jungmann Blog-Post-ID | `214913216046` · `viminds.de/referenzen/referenz-jungmann-systemtechnik-vom-datensilo-zum-vertriebssystem` |
| Vioma Blog-Post-ID | `214908514983` · `viminds.de/referenzen/referenz-vioma-drei-tools-raus-ein-system-rein` |
| BM Property Partners Blog-Post-ID | `214912147564` · `viminds.de/referenzen/referenz-bm-property-partners-hubspot-prozesse` |

---

*viminds · viscale · Intern · Stand 2026-06 · v12*
