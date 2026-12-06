# Holzlinge App — Zweck & Use Cases (Rebuild-Brief)

**Rolle dieses Dokuments:** Kanonischer **Rebuild-Brief**. Es beschreibt Zweck, Akteure, Fachbegriffe, Fähigkeiten und Regeln so, dass eine neue App denselben Zweck erfüllen kann — **ohne** Software-Architektur, Tech-Stack, Layout oder Komponentenwahl.

**Quellen (gelesen, nicht erfunden):** `PROJECT.md`, `CONTEXT.md`, `ROADMAP.md`, ADRs unter `docs/adr/`, Store-Docs (`grill-*`, `*-mvp.md`, Production-/Team-/Sales-Dokumente, Glossare). Bevorzugt wurden Entscheidungen und gewünschtes Verhalten, nicht Implementierungsdetails.

---

## 1. Zweck / Kontext

Die App unterstützt die Holzmanufaktur **Holzlinge** (Claus & Simona) in Werkstatt und Planung:

- **Inventar:** Materialien und lagergeführte Produkte mit Beständen je Standort, Stücklisten, Fertigen, Umbuchen, Umwandeln.
- **Sets:** Shop-Zusammenstellungen ohne eigenen Lagerbestand; Baubarkeit und Zusammenstellen aus Lagerteilen.
- **Bestellungen:** Eingang (Shopify, Etsy-Mail, manuell), Prüfung, Werkstatt-Todos, Versandstatus — lokal, ohne Zurückschreiben in die Shops.
- **Einkauf:** Mindestbestand → Einkauf-Todos, Bezugsquellen, Materialbedarf-Export, Einkaufsassistent (Stückpreis aus Packungspreis ÷ Ausbeute).
- **Produktion:** Zeit- und Kosten-Tracking von Läufen/Prozessen (Arbeit + Maschine), entkoppelt vom Fertigen/Bestand.
- **Team:** Gemeinsame Pinnwand + Scratchpad (Claus | Simona).
- **Verkauf:** Stückzahlen aus versendeten Bestellungen (Ranking / Picker-Hilfe).

Zielbild: schlanke interne Werkstatt-App — Desktop für Planung, Mobile für Überblick und Nutzung. Keine Reservierungs- oder Verschnittlogik.

---

## 2. Akteure

| Akteur | Rolle (produktbezogen) |
|--------|------------------------|
| **Claus** | Mitbetreiber; typisch Admin: Stammdaten, Kataloge, Bestellprüfung/-edit, Benutzer, Maschinen/Tarife, Exporte. |
| **Simona** | Mitbetreiberin; nutzt dieselben Kernflows; Team-Pinnwand-Absender wie Claus (Namen-Schalter, nicht Login). |
| **Admin** (Rolle) | Volle App: Benutzerverwaltung, kritische Stammdaten, Shop-Abrufe/Parse, Bestell-Edit, Maschinen-/Tarif-Stammdaten. |
| **Mitarbeiter** (Rolle) | Eingeschränkt: u. a. „Bei Mitarbeitern“ (inkl. Uni→Vintage), Todos anlegen/bearbeiten/erledigen, Produktions-Board/Timer, Team-Pinnwand, Verkaufsstatistik lesen. |
| **Kunde** (indirekt) | Erscheint nur als Bestelldaten (Name, Positionen, Personalisierung in Notiz) — kein Kundenportal. |
| **Shops** (indirekt) | Shopify (API-Abruf auf Knopfdruck), Etsy (Mail-Warteschlange bis ggf. API) — Lesen/Import, kein Write-back von Bestell-Edits. |

Zugang: Pflicht-Login (Benutzername/Passwort). Erster Admin beim Start konfigurierbar; weitere Benutzer durch Admin. Eigenes Passwort änderbar; Admin setzt Passwörter und kann Benutzer deaktivieren.

---

## 3. Domain-Glossar (nur Begriffe)

| Begriff | Kurzbedeutung |
|---------|----------------|
| **Material** | Rohstoff/Zulieferteil auf Lager; in Stücklisten; Einkauf = Packungsmenge + Preis. |
| **Produkt** | Lagergeführtes Einzelteil der Manufaktur; eigener Bestand; Verkaufspreis. |
| **Artikel** | Sammelbegriff Material oder Produkt (nicht Set, nicht Bestellung). |
| **Set** | Verkaufte Zusammenstellung aus Lagerprodukten/-materialien; **kein** eigener Lagerbestand. |
| **Variante** | Konkrete Set-Konfiguration (Shop-Optionen) mit Stückliste. |
| **Stückliste** | Was in welcher Menge nötig ist — Produkt: Material und/oder Komponenten-Produkt; Set/Variante: Material und/oder Produkt. |
| **Fertigen** | Produktbestand erhöhen; Stücklistenzeilen am Standort abbuchen (eine Ebene, nicht rekursiv). |
| **Zusammenstellen** | Bei Set-Bestellung Komponenten laut Varianten-Stückliste abbuchen (kein Set-Bestand). |
| **Produktion / Produktionslauf / Prozess** | Zeittracking: Lauf mit Prozessen darunter; Arbeit-/Maschinenzeit; Kosten — **kein** Fertigen. |
| **Standort** | Physisch: Hamburg, Dahlenburg; virtuell: In Bearbeitung, MA1, MA2, Ausschuss. |
| **Mindestbestand / kritisch** | Untergrenze; Unterschreitung oder ≤0 / Negativ (ohne Ausschuss) → kritisch; Materialien → Einkauf-Todos. |
| **Baubare Variante** | Zusammenstellbare Stückzahl aus summiertem Bestand (ohne Ausschuss). |
| **Einkaufsmenge / Bestellmenge / Zuletzt bestellt** | Packungsgröße; typische Nachbestellmenge; letzte verbuchte Einkaufsmenge (Fallback-Kette für Todo-Menge). |
| **Bezugsquelle / Shop (Einkauf)** | Shop-Link(s) am Material; einer bevorzugt; Shop-Name gruppiert. |
| **Ausbeute / Einkaufsassistent** | Stück pro Einkaufseinheit; Stückpreis = Einkaufspreis ÷ Ausbeute. |
| **Verkaufspreis / Materialherstellkosten** | Verkaufspreis am Produkt; Herstellkosten = Summe Materialkosten aus Stückliste. |
| **Unvollständigkeit** | Fehlende Pflichtinfos → System-Tags `fehlt …` (ignorierbar bis Feld wieder unvollständig). |
| **Medium / Farbe / Tag / Familie** | Kataloge: Medium→Farben; Tags; Material-/Produktfamilien (Eltern + eine Unterebene). |
| **Vorlage / Serienanlage / On-Demand** | Musterartikel; Serie aus Farben; On-Demand = vor allem auf Bestellung fertigen. |
| **Bestellung / Herkunft / Status** | Kundenauftrag; Herkunft Shopify\|Etsy\|Manuell; Status zur Prüfung → offen → versandbereit → versendet. |
| **Bestellposition** | Zeile: Produkt, Set-Variante, Material oder unzugeordnet. |
| **Shop-Zuordnung** | Gemerkte Shop-Identität → Lagerprodukt (nach menschlicher Bestätigung). |
| **Todo** | Aufgabe: Artikel anlegen / Fertigen / Zusammenstellen / Einkauf; manuell oder auto. |
| **Tageslage** | Tages-Kennzahlen + generierter Text/Spruch/Nächste Schritte (Cache pro Kalendertag). |
| **Team-Pinnwand / Notizen** | Flache Nachrichten Claus\|Simona + ein gemeinsames Scratchpad. |
| **Verkaufsstatistik** | Stückzahlen aus **versendeten** Bestellungen (Gesamt); Sets über BOM-Produkte. |
| **Umwandlung** | Uni→Vintage am selben Standort (Name-Ersetzung); kein Fertigen. |
| **Datensicherung** | JSON Export/Import für Inventar/Kataloge/Bestände/Sets (nicht Bestellungen/Todos/Benutzer). |

Vollständige Avoid-/Detailregeln: Repo-`CONTEXT.md`.

---

## 4. Capabilities / Use Cases nach Bereich

### 4.1 Materialien

- Material anlegen/bearbeiten/löschen (Name, Einheit, Nachkommastellen, Einkaufsmenge/-preis, optional Mindestbestand/Bestellmenge, Tags, Farbe/Medium, Familie, Vorlage-Flag, Alternativen-Freitext, Produktbezug-Notiz).
- Bestand je physischem Standort pflegen; Einkauf buchen (Bestand += Menge, Preis aktualisieren, „zuletzt bestellt“).
- Bezugsquellen pflegen (mehrere, eine bevorzugt; Gruppierung nach Shop).
- Serienanlage aus Katalogfarben (mit/ohne Vorlage).
- Listen: Filter (Medium/Farbe, Familie, Tag, Freitext, Negativbestand); Extra-Blöcke Kritisch / Unvollständig; Mehrfachbearbeitung ausgewählter Felder.
- Unvollständigkeit: fehlt Mindestbestand / fehlt Einkaufspreis (=0).

### 4.2 Produkte

- Produkt anlegen/bearbeiten (Name, optional SKU, Verkaufspreis, Mindestbestand, Farbe/Medium, Tags, Familie, Vorlage, On-Demand).
- Stückliste: Material **oder** Komponenten-Produkt je Zeile + Menge; Materialherstellkosten daraus.
- **Fertigen:** Menge + Standort → Produktbestand +, Stücklistenzeilen − (eine Ebene).
- Bestände an allen Standorten inkl. virtuell; Umbuchen mit Historie; Umwandlung Uni→Vintage wenn Namensregel greift und Ziel existiert.
- Serienanlage; Mehrfachbearbeitung; Extra-Blöcke Kritisch / Unvollständig (`fehlt Mindestbestand`, `fehlt Stückliste`, `fehlt Verkaufspreis`).
- Überblick **Bei Mitarbeitern:** Produkte mit Bestand an MA1/MA2; Umwandeln; Bewegungshistorie; keine Stammdaten-Pflege von dort.

### 4.3 Standorte & Bestände

- Bestände Material/Produkt je Standort; **Negativbestand erlaubt** (mit Warnung).
- Umbuchen Quelle→Ziel (inkl. virtuelle Standorte); Ausschuss zählt zur Gesamtmenge, nicht als verfügbarer/baubarer Bestand.
- Kritische Artikel: Gesamt ≤ 0 oder unter Mindestbestand (Summe ohne Ausschuss); Standort-Negativ (ohne Ausschuss) löst Einkauf-Todos für Materialien aus.
- Einzelne kritische Einträge ignorierbar (Übersicht und Listen, dieselbe Ignorierliste).

### 4.4 Sets, Varianten, Baubarkeit

- Sets und Varianten (Optionen) pflegen; Varianten-Stückliste Material und/oder Produkt.
- Options-Zuordnung Shop-Option → Lagerinhalt (Medium, Vorlage/Familie, Artikel-Typ); Menge in der Zuordnung typisch 1; Farb-Matching inkl. Aliase/Mehrdeutigkeit klären.
- Flag je Set: ob Materialzeilen in die Baubarkeit zählen.
- Baubare Menge = Minimum über floor(Bestand/Menge) der relevanten Zeilen; Bestandssumme **ohne Ausschuss**.
- Sets haben keinen Verkaufspreis in der App und keinen Lagerbestand.

### 4.5 Kataloge & Import

- Kataloge: Medien, Farben (Hex), Tags, Materialfamilien, Produktfamilien (Eltern + eine Unterebene).
- **Shopify-CSV-Assistent:** pro Handle Set / Serie Produkt|Material / On-Demand / ignorieren; Ignorieren-Liste dauerhaft pro Handle; Verkaufspreis aus Variant Price (leer füllen; Abweichung mit Nachfrage).
- **Import-Warteschlange:** Serie/On-Demand → Serienanlage (Medium wählen, Farben mappen, Basisname); erledigt/verwerfen; On-Demand setzt Produkt-Flag.
- **Datensicherung:** JSON Export/Import Inventar (Ersetzen oder Zusammenführen); Bewegungs-Historie optional; Bestellungen/Todos/Shop-Zuordnungen/Tageslage/Benutzer nicht Teil dieses Exports.

### 4.6 Bestellungen

- **Schnellerfassung (manuell):** direkt Status offen; Datum+Uhrzeit; ≥1 Position; Kunde/Nummer optional.
- **Shopify abrufen** (nur Knopfdruck): bezahlt, nicht voll erfüllt, nicht storniert; alle Positionen eindeutig gematcht → offen + Todos; sonst **zur Prüfung**.
- **Etsy-Mail:** IMAP-Warteschlange; Parse (Admin) → immer zur Prüfung; Doppel/Fehler behandeln.
- Herkunft folgt dem Eingang; gleiche Herkunft+Nummer = dieselbe Bestellung.
- Statusfluss: zur Prüfung → (Abnicken) offen → versandbereit (keine offenen Todos) → versendet (manuell).
- **Zur Prüfung:** Zuordnung Produkt/Material/Set-Variante; unzugeordnet: Produkt erzeugen oder Auf Liste (Todo Artikel anlegen); Shop-Zuordnung merken; optional KI-Vorschlag (nur Vorschlag, Übernehmen manuell); Abnicken Pflicht.
- **Bestell-Edit (Admin):** Positionen + Notiz bei offen/Prüfung/versandbereit; Todos neu syncen; **kein** Shop-Write.
- Personalisierung in Bestell-Notiz; Löschen nur nach Bestätigung; bleibt sichtbar bis versendet.
- Listen: zur Prüfung getrennt; Aktuelle = offen + versandbereit; versendete ausklappbar.

### 4.7 Todos / Werkstatt

- Eigene Todo-Seite; Filter Werkstatt vs. Einkauf (Standard Werkstatt).
- Arten: **Artikel anlegen**, **Fertigen**, **Zusammenstellen**, **Einkauf**.
- Auto aus Bestellung (pro Position, nicht über Bestellungen mergen): Set → Zusammenstellen; Produkt bei Bedarf Fertigen; unzugeordnet → Artikel anlegen; lagernd ohne Unterdeckung → kein Auto-Werkstatt-Todo.
- Manuelle Todos (Admin + Mitarbeiter): Art, Titel, Menge; optional Bestellung/Artikel-Referenz; Sync fasst manuelle nicht an.
- Offene Todos halten Bestellung auf **offen** (nicht versandbereit).
- Zusammenstellen: Standort + BOM-Vorschau; leere Stückliste blockiert.
- Übersicht zeigt offene Werkstatt-Todos (mit/ohne Bestellung).

### 4.8 Einkauf

- Einkauf-Todos nur für **Materialien** aus Mindestbestand / ≤0 / Standort-Negativ (ohne Ausschuss); höchstens eines offen pro Material; Auto erledigen/neu bei Bestandsänderung; Bulk-Knopf; Ignorierte kritische überspringen (Knopf fragt).
- Todo-Menge: Bestellmenge → sonst zuletzt bestellt → sonst Einkaufsmenge.
- Abhaken → Einkauf-Dialog; Speichern erledigt; optional Bestellmenge anpassen.
- **Materialbedarf-Export:** offene Einkauf-Todos als CSV/PDF (Material, Menge, Einheit, Bestand, Mindestbestand, bevorzugte Bezugsquelle).
- **Einkaufsassistent:** Preis + Ausbeute je Produkt → Stückpreis; Scratch nur rechnen; Übernehmen speichert Preis, Stücklistenmenge 1/N, Ausbeuten; kann Material anlegen; schreibt keine Verkaufspreise/Shopify.

### 4.9 Produktion (Tracking)

- Stammdaten: Maschinen (inkl. Leistung W), Stundensätze, Stromtarif; Default-Stundensatz am Benutzer.
- **Produktionslauf** mit freiem Namen; optional mehrere Produkte und/oder Familien; darunter Prozesse (Tätigkeiten) mit Mengen.
- Parallele Zeitspuren Arbeit | Maschine; Schätzung + Messung (Messung bevorzugt für Kosten/Anzeige).
- Produktkosten pro Typ: Ø-Zeiten × aktuelle Tarife; nach Abschluss Snapshot für alle verknüpften Typen; Familien-Ø filterbar.
- **Abgeschlossen-Historie:** Filter Abgeschlossen; Prozess-Vorlage gruppiert Läufe; Zeile mit Zeitstempel/Notiz/Kurzwerte; Detail; **Erneut timen** = neuer aktiver Lauf unter derselben Vorlage; Archiv-Meta editierbar, gemessene Zeiten/Struktur unveränderlich.
- Entkoppelt von Fertigen/Lager; kein Shopify-Write.

### 4.10 Team-Pinnwand & Notizen

- Flache Nachrichten: Text, Zeitstempel, Absender **Claus | Simona** (Namen-Schalter ≠ Login-User).
- Nachrichten anlegen, bearbeiten, löschen.
- Ein gemeinsames Scratchpad (beide sehen/bearbeiten denselben Text).
- Verfügbar überall nach Login (Desktop dauerhaft erreichbar; Mobile über eigenen Zugang).
- Kein Ungelesen, Push, Telegram, Threads, Objekt-Kommentare.

### 4.11 Verkaufsstatistik

- Nur Bestellungen Status **versendet**; Metrik **Stückzahl**; Zeitraum **Gesamt** (all-time in App-Daten).
- Direktprodukt: Menge; Set: BOM-Produkte × quantity_required; BOM-Materialien und reine Material-/Freitext-Positionen zählen nicht.
- Top-N auf Übersicht + volle Rangliste unter Statistik; nur Produkte mit Verkäufen > 0 in der Statistik-Liste.
- Opt-in „nach Verkauf sortieren“ an Produkt-Auswahlen (Standard aus).
- Lesbar für Admin und Mitarbeiter; keine Write-API; kein Telegram/Shop-Write/Rolling-Fenster/Order-Count.

### 4.12 Übersicht & Tageslage

- Übersicht: Aktuelle Bestellungen + offene Werkstatt-Todos (standard offen); Tageslage; kritische Artikel; Unvollständigkeit; Verkaufs-Top (soweit eingeführt).
- Kritische als Aktionskarten (Bearbeiten/Ignorieren); keine vollständige Materialverwaltung auf dieser Seite.
- **Tageslage:** berechnete Kennzahlen + einmal/Kalendertag generierter Text, Spruch, 2–3 „Als Nächstes“ (echte Todos zuerst; sonst Motivationsideen ohne neue Todos); manuell neu laden; ohne KI: Kennzahlen + Fallback aus Todos.

### 4.13 Benutzer & Zugang (als Produktbedarf)

- Pflicht-Anmeldung; Rollen Admin / Mitarbeiter mit den oben genannten Befugnissen.
- Admin: Benutzer anlegen, Passwörter setzen, deaktivieren.
- Alle Nutzer: eigenes Passwort ändern.
- Kein anonymer LAN-Zugriff als Produktziel; OAuth nicht Pflicht.

---

## 5. Querschnittliche Regeln & Invarianten

1. **Kein Verschnitt, keine Reservierung** von Bestand.
2. **Negativbestand** ist erlaubt; Warnung; löst Einkauf-Todos (Material) aus.
3. **Sets** haben keinen Lagerbestand und keinen App-Verkaufspreis; Zusammenstellen ≠ Fertigen.
4. **Fertigen** bucht eine Stücklistenebene am gewählten Standort; Komponenten-Produkte werden nicht rekursiv in Materialien aufgelöst.
5. **Baubarkeit / kritischer verfügbarer Bestand** ohne Standort **Ausschuss**.
6. **Shop-Eingang** nur auf Knopfdruck (kein Hintergrund-Poll); **kein Write-back** von Bestell-Edits nach Shopify/Etsy.
7. **KI (Gemini)** optional: nur Vorschläge / Tageslage-Text; kein Gedächtnis; setzt nichts still.
8. Shop-Zuordnung entsteht nur durch **menschliche Bestätigung**; Herkunft Shopify und Etsy getrennt.
9. Offene Todos ⇒ Bestellung bleibt **offen**, nicht versandbereit; Positionen ohne Todo gelten als erfüllt für Versandbereit.
10. Pro Bestellposition höchstens die nötigen **Auto**-Todos; manuelle Todos bleiben vom Auto-Sync unangetastet.
11. Einkauf-Todos nur Materialien; Auto erledigen wenn Mindestbestand erfüllt und kein Standort negativ (ohne Ausschuss).
12. Unvollständigkeits-Tags `fehlt …` sind kataloggeschützt; bewusstes Abwählen = ignorieren bis Feld wieder unvollständig wird.
13. Produkte Mengen ganzzahlig; Materialien 0–3 Nachkommastellen (am Material).
14. Familien: genau ein Knoten (Eltern oder Unter); Material- und Produktfamilien getrennte Kataloge; max. eine Unterebene.
15. Umwandlung nur bei „Uni“ im Namen → „Vintage“-Zielprodukt; gleiche Farbe/Standort; ohne Materialabbuchung.
16. Produktion schreibt in Slice 1–2 **keinen** Bestand; Archiv-Zeiten sind unveränderlich (nur Re-Time).
17. Team-Absender ≠ Session-User; ein gemeinsames Notiz-Pad.
18. Verkaufsstatistik nur aus **versendet**; Sets nur über BOM-Produkte.
19. Datensicherung-JSON deckt Inventar/Kataloge ab, nicht den gesamten Betriebszustand (Bestellungen/Benutzer).
20. Einheitliche Einheitenliste: Stk, m, kg, g, m², l, ml.

---

## 6. Explizit außerhalb / zurückgestellt

| Thema | Status |
|-------|--------|
| Telegram / Webhook bei kritischem Mindestbestand | Frozen (kein aktueller Bedarf, 2026-10) |
| Barcode-/QR-Scanning Lager | Frozen |
| Shopify/Etsy **Write-back** (Bestell-Edits, Status sync zurück) | Abgelehnt / nicht Ziel |
| Live-Shopify-Hintergrund-Poll | Abgelehnt (nur Knopfdruck) |
| Reservierungs- / Verschnittlogik | Explizit out of scope |
| Etsy-API (statt Mail) | Optional „falls/wenn Freigabe“ — noch nicht Produktpflicht |
| CSV-Bestellexport als Eingang | Abgelehnt |
| Team: Ungelesen, Push, Threads, DMs, Objekt-Kommentare | Out of MVP / nicht gewünscht im aktuellen Schnitt |
| Verkaufsstatistik: Rolling-Fenster, Order-Count, Material-Sales, Set-Varianten als eigene Ranking-Zeile | Out of MVP |
| Produktion: Diff/Trend-Vergleich, eigene Historie-Seite, Zeiten im Archiv korrigieren, „aus Prozess fertigen“ | Out of aktuellem Schnitt |
| Großes BI / Kosten je physischem Einzelstück als Pflicht | Nicht Ziel |

---

## 7. Offene / unfertige Wünsche (dokumentiert)

- **Historie/Audit-Log** aller Fertigungsvorgänge und manuellen Bestandsänderungen — einziges offenes Near-Term-Backlog in `ROADMAP.md`.
- **Etsy-API** als Ersatz/Ergänzung zur Mail-Brücke — nur bei Freigabe.
- **Produktion Backlog:** Gemini-/Vorlagen-Schrittvorschläge; Material-/Werkzeug-Haltbarkeit und Verschleißkosten am Prozess; Kopplung Produktion→Fertigen/Bestand.
- **On-Demand:** Anzeige/Badge und Machbarkeits-Übersicht in der Produktliste als späterer Feinschliff dokumentiert.
- **Tageslage** später erweiterbar um Preise/Kosten/Zeiten.
- **Verkaufsstatistik** optional später: persistenter Cache; (nicht MVP) Zeitraumfilter etc.
- Team später optional: Realtime — nicht Teil des MVP-Freeze.
- Frozen bleiben bis Bedarf neu bewertet: Barcode/QR, Telegram-Mindestbestand.

---

## Anhang: Phasen-/Slice-Überblick (Was der Zweck abdeckt)

Bereits als fachlich umgesetzt dokumentiert (Stand PROJECT/ROADMAP/Store-MVPs): Inventar & Stücklisten; Standorte/Sets/Baubarkeit; Bestellungen & Auth; Einkauf & Einkaufsassistent; Produktions-Tracking inkl. Abgeschlossen-Historie; Team-Pinnwand; Verkaufsstatistik.

Dieses Dokument ersetzt keine ADRs für technische Entscheidungen — es ist die **zweckbezogene Spezifikation für einen Neuaufbau**.
