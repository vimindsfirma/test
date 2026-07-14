# Drive-Config · viscale Claude-Projekt
**Stand: 2026-06 · v11.0.3**

Diese Datei liegt im Knowledge des viscale-Projekts und gibt Claude die
projekt-spezifischen Defaults für Drive-Operationen. Der Skill `drive-script`
liest diese Datei vor jedem Drive-Call.

---

## Endpoint

```yaml
scriptUrl: https://script.google.com/macros/s/AKfycbw-W6PQoBb1OONtY53COlgLVCXLbP3qbUW93zF7UqlDdRVloOPE4agk44-cwdWHe9mm/exec
token:     REDACTED_DRIVE_TOKEN
```

## Defaults

```yaml
defaultUnit:  viscale          # wird verwendet wenn unit nicht explizit gesetzt
allowedUnits: [viscale, vitalents, growth]   # Cross-Unit erlaubt
```

## Verhalten

- **Standard-Workflow** ist viscale → `unit` Parameter weglassen
- **Cross-Unit-Zugriff** (z.B. vitalents-Folder ansprechen) → `unit: "vitalents"` explizit setzen
- **Customer-Operationen** → setupCustomer / findCustomerFolder nutzen, NICHT direkt Ordner anlegen

## Conventions für viscale

- KKZ-Format: 3-4 Buchstaben Großbuchstaben (Umlaute erlaubt)
- Neue Kundenordner: `Name / KKZ`
- viscale-Substruktur pro Kunde: `_kontext`, `intern`, `shared/Weeklys`
- Context-Docs: `Projektgedaechtnis KKZ (viscale)`, `Kundenwissen KKZ (viscale)` in `_kontext/`

## Safety

- `setupCustomer` ist idempotent — keine Duplikate möglich
- `deleteFile` / `deleteTab` brauchen `confirmed: true`
- Bei Fuzzy-Match warnt setupCustomer und verlangt explizite Entscheidung

---

*viminds · viscale · v11.0.3 · 2026-06*
