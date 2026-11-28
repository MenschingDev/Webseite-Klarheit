# Design: Foto-Dokumentation Baustellen / Objektpflege

Stand: 28.11.2026 – abgestimmt im Brainstorming, **noch nichts gebaut**.

## 1. Anlass

Auftrag: Außenanlagenpflege der ehemaligen Sondermülldeponie Münchehagen
(Gräben mit Freischneider und Ausleger mähen, Zaun freischneiden, Deponiefläche mähen,
Parkplatz reinigen, Wildkrautbürste).

Vom Auftraggeber gemeldete Schäden, die unsere Mitarbeiter nicht bemerkt hatten:

- Scheibe am Bürogebäude gesplittert (evtl. Wildkrautbürste/Freischneider auf dem Parkplatz)
- Froschklappen an Grabenausläufen kaputt gemäht
- Laterne auf dem Parkplatz krumm gefahren
- Schild krumm gefahren
- Ventil eines Gasbrunnens abgefahren

**Ziel:** Morgens und beim Verlassen des Geländes werden 10–15 markante Prüfpunkte fotografiert,
mit GPS und Zeit, offline auf dem Handy. Daraus entsteht ein Tagesprotokoll (PDF) im
Mensching-Portal, das an den Auftraggeber gehen kann. Wiederverwendbar für andere Objekte.

**Grenzen (bewusst festgehalten):**

- Fotos verhindern keine Schäden. Schutzmaßnahmen beim Arbeiten bleiben nötig
  (Schutzwand bei Freischneider/Wildkrautbürste nahe Glas, Markierstäbe an Froschklappen und Ventilen, Einweisung).
- Zeit und GPS kommen vom Handy und sind nicht fälschungssicher. Die GPS-Genauigkeit liegt
  geschätzt bei wenigen bis ca. 15 m.
- Die Doku belegt auch selbst verursachte Schäden. Das ist gewollt.

## 2. Entscheidungen

| Thema | Entscheidung |
|---|---|
| Handys | gemischt Android + iPhone, Firmen- und Privatgeräte |
| Technik Handy | Offline-Web-App (PWA), kein App Store |
| Prüfpunkte | feste Liste je Objekt (im Portal gepflegt) + freie Zusatzfotos |
| Ablage / Versand | Mensching-Portal, Bereich „Baustellen“, Protokoll-Ablage je Objekt, Versand von dort |
| Portal-Umsetzung | macht ein anderer Entwickler; dieses Dokument ist die Vorgabe |
| Anmeldung Handy | Geräte-Schlüssel per QR-Code, nur Lesen der Objekte + Hochladen, sperrbar |
| Schaden festgestellt | Pflicht-Markierung + Beschreibung, Meldung an Disponent sobald Netz |
| Fehlende Prüfpunkte | warnen, aber Abschluss erlauben; im Protokoll rot |
| Beweiskraft | nur Live-Kamera, Stempel ins Bild, GPS-Abstandsprüfung (~30 m), Musterbild einblenden |
| Team | mehrere Handys parallel, jeder nimmt freie Punkte; Portal führt zusammen |
| Musterbild | festes Referenzbild je Prüfpunkt aus dem Portal (nicht das Morgenfoto eines anderen Handys) |

## 3. Ablauf Mitarbeiter (Handy-App)

**Einmalig (mit Netz):** Link öffnen → App installieren → QR-Code aus dem Portal scannen
(Geräte-Schlüssel) → Objekte, Prüfpunkte und Musterbilder werden geladen.

**Auf dem Objekt (offline):**

1. Objekt wählen, eigenen Namen eintragen.
2. „Start-Rundgang“ → Liste der Prüfpunkte, nach Entfernung sortiert.
3. Punkt antippen → Musterbild sehen → Live-Kamera → Foto. Stempel ins Bild:
   Datum, Uhrzeit, GPS, Objekt, Prüfpunkt.
4. Mehr als ca. 30 m vom Soll-Punkt entfernt → Warnung, Speichern trotzdem möglich.
5. Status **OK** oder **Schaden**. Bei Schaden ist eine Beschreibung Pflicht.
6. „+ Zusatzfoto“ jederzeit möglich (ebenfalls Stempel + GPS).
7. „Rundgang beenden“ zeigt fehlende Punkte an, blockiert aber nicht.
8. Abends „End-Rundgang“ genauso.

**Hochladen:** automatisch, sobald Netz da ist, Foto für Foto. Anzeige „X Fotos noch nicht
hochgeladen“. Lokal gelöscht wird erst nach Empfangsbestätigung des Portals.

**Nicht in der App:** keine Karte (offline nicht möglich), kein PDF (macht das Portal),
keine Ablage in der privaten Galerie.

**Bekanntes Risiko:** iOS kann Offline-Daten von Web-Apps bei längerer Nichtnutzung löschen
(ich glaube, nach einigen Wochen). Deshalb sofort hochladen und Speicher als dauerhaft anfordern.

## 4. Anforderungen an das Portal

**Bereich „Baustellen / Objekte“**

- Objekt: Name, Auftraggeber, Adresse.
- Prüfpunkte je Objekt: Name, Beschreibung, GPS, Musterbild, Reihenfolge, aktiv ja/nein.
  GPS kann aus dem ersten Foto übernommen werden.

**Geräte**

- „Handy hinzufügen“ → QR-Code mit Geräte-Schlüssel (Rechte: Objekte lesen, Fotos hochladen).
- Geräteliste: Name, letzte Verbindung, „Sperren“.

**Annahme der Fotos** (eine Route, je Foto ein Aufruf)

- Felder: Objekt, Prüfpunkt (oder „Zusatzfoto“), Rundgang (Start/Ende), Status (OK/Schaden),
  Notiz, Mitarbeitername, Aufnahmezeit (Gerät), GPS + Genauigkeit + Abstand zum Soll,
  Geräte-ID, eindeutige Foto-ID (vom Handy erzeugt), Bild (JPEG).
- **Wiederholbar:** dieselbe Foto-ID zweimal → kein Duplikat, gleiche Antwort.
- Portal speichert zusätzlich die **Empfangszeit**, damit falsche Geräteuhren auffallen.
- Status „Schaden“ → sofort eine Meldung an den Disponenten (bestehender Bereich „Meldungen“ prüfen).

**Tagesprotokoll je Objekt und Tag**

- Führt alle Handys des Tages zusammen.
- Tabelle je Prüfpunkt Vorher/Nachher; fehlend und Schaden rot.
- Karte (OpenStreetMap) mit allen Fotos.
- „PDF erzeugen“ → Ablage in der Protokoll-Ablage des Objekts, Versand von dort.

**Offen für den Portal-Entwickler**

- Aufbewahrungsdauer der Fotos. Speicherbedarf grob geschätzt:
  30 Fotos/Tag × 0,5 MB = 15 MB/Tag; × 250 Arbeitstage = 3.750 MB ≈ 3,75 GB pro Objekt und Jahr.
- PDF-Versand direkt aus dem Portal (später).
- Heute (Schnittstellen-Doku Stand 20.10.2026) kennt das Portal keinen Bereich „Baustellen“.
  Dokumente hängen nur an `policy`, `loan`, `machine`, `damage`, `inbox`. Es braucht also ein
  neues Ziel (z. B. `site`) bzw. eigene Tabellen.

## 5. Tages-PDF

**Seite 1 – Übersicht:** Objekt, Auftraggeber, Datum; Mitarbeiter und Handys; Beginn/Ende der
Rundgänge (erstes/letztes Foto); Ampel OK / Schaden / nicht fotografiert; **Schäden zuerst**
mit Beschreibung und Seitenverweis; kleine Karte als Bild.

**Je Prüfpunkt:** Vorher- und Nachher-Foto nebeneinander; darunter Uhrzeit, Mitarbeiter, GPS mit
Abstand zum Soll, Status. Markiert: Abstand über 30 m, fehlendes Foto, Schaden.

**Am Ende:** Zusatzfotos mit Zeit, GPS, Notiz. Hinweis „Zeitangaben laut Gerät;
Empfangszeit im Portal gespeichert“.

**Umfang:** 15 Punkte bei 2–3 Punkten je Seite → 15 / 2,5 ≈ 6 Seiten, plus Übersicht und
Zusatzfotos ≈ 6–8 Seiten. Fotos im PDF verkleinert, Originale im Portal.

## 6. Nächste Schritte

1. Dieses Dokument an den Portal-Entwickler, Rückfragen klären.
2. Schnittstelle (Routen, Felder, Geräte-Schlüssel) gemeinsam festlegen.
3. Prüfpunkte Münchehagen erfassen (Name, Musterbild, GPS).
4. Umsetzungsplan für die Handy-App schreiben, erst dann bauen.
5. Hosting der App klären (HTTPS nötig für Kamera, GPS, Offline).
