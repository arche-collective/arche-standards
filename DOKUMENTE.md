# Dokumente und Dateien

## Kennzeichnung

Jedes Dokument trägt den Schriftzug A.R.C.H.E. bzw. den Satz „Eine Ausgabe von A.R.C.H.E.“ sowie Ausgabe (Monat Jahr) und Version.

## Dateinamen

`Typ-Version-Inhalt.Endung`

| Beispiel | Bedeutung |
| --- | --- |
| `PG-1-v3-Bauanleitung.pdf` | Bauanleitung zu PG-1, Version 3 |
| `PG-1-v3-Druck-Einseitig.pdf` | Druckvorlage einseitig |
| `PG-1-v3-Gerber.zip` | Fertigungsdaten |
| `ARCHE-Produktlinien-v2.pdf` | übergreifendes Dokument, Präfix ARCHE |

- Neue Fassungen immer mit neuer Versionsnummer, nie überschreiben.
- Keine Umlaute, Leerzeichen oder Sonderzeichen in Dateinamen (ae, oe, ue, ss).
- Jede neue Datei wird in [REGISTER.md](REGISTER.md) eingetragen.

## Versionen

Die Versionsnummer im Dateinamen ist die Version des Produkts (Hardware). Neue Fassungen eines Dokuments zur selben Hardware stehen in der Ausgabe auf dem Titelblatt (Monat Jahr) und im Register.

## Ablage in arche-public

```
arche-public/
├── README.md
├── ARCHE-*.pdf              übergreifende Dokumente (Übersichten, Kataloge)
├── <bereich>/<typ>/         je Produkt ein Ordner, z. B. power-systems/pg-1/
│   ├── README.md            Kurzbeschreibung, Dateiliste, Kennwerte
│   └── <Typ>-<Version>-*    Bauanleitung, Druckvorlagen, Trägerblatt, Gerber
└── anleitungen/             übergreifende Verfahren
```

- Bereichsordner klein, wie der Bereichsname, mit Bindestrich: `power-systems`, `defence-systems`, `fabrication`, `rf-systems`.
- Produktordner = Typ in Kleinbuchstaben: `pg-1`, `ag-1`.
- Übergreifende Verfahren liegen in `anleitungen/`.
- Jeder Ordner hat eine README.md.

## Sprache

- Sachlich und vollständig formulieren, in ganzen Sätzen oder klaren Anweisungen.
- Keine Werbesprache, keine Schlagworte, keine Umgangssprache (z. B. „Absaugung einschalten“ statt „Absaugung an“).
- Anweisungen im Infinitiv: „In Originalgröße (100 %) und ohne Spiegelung drucken.“
- Fachbegriffe einheitlich verwenden; Abkürzungen beim ersten Auftreten erklären.
- Jede Datei wird vor der Veröffentlichung auf Standard und Formulierung geprüft.

## Metadaten

Vor der Veröffentlichung werden alle Metadaten entfernt:

- PDF: nur Titel und Autor „A.R.C.H.E.“; keine Software-, Datums- oder XMP-Angaben.
- Fotos: EXIF-Daten (Ort, Gerät, Zeit) entfernen, auf das Objekt zuschneiden; keine Personen, Hände nur soweit unvermeidbar, keine erkennbaren Räume oder Orte.
- Archive (Zip): einheitliches Datum, Gerber-Kopfzeile `A.R.C.H.E.` statt Programmname.
- Commits nur über das Konto arche-steward mit der GitHub-noreply-Adresse.

## Dokumentarten

| Art | Inhalt |
| --- | --- |
| Übersicht | Bereiche, Produkte, Regeln |
| Katalog | Bauteile mit Kennwerten, Anschlüssen, Einsatz, Herkunft, Alternativen, Warnhinweis |
| Bauanleitung | Funktion, Teileliste, Bestückung, Anschluss, Test |
| Druckvorlage | je eine A4-Seite, zwei Versuche je Lage, 50-mm-Prüfbalken; nur kleine Kopfzeile (Schriftzug, Titel, Druckhinweis) und Fußzeile, keine Farbflächen |
| Anleitung | Verfahren Schritt für Schritt mit Sicherheitshinweisen |
