# Sicherheitsrichtlinie

<a href="../SECURITY.md">English</a> · <b>Deutsch</b>
<br /><br />

## Eine Schwachstelle melden

Bitte melde Sicherheitsprobleme **vertraulich**, nicht als öffentliches Issue.

- Bevorzugt: GitHubs [vertrauliche Schwachstellenmeldung](https://github.com/Ollornog/gridport/security/advisories/new)
- Alternativ per E-Mail: mail@ollornog.de

Bitte nenne, was du getan hast, was du erwartet hast und was stattdessen passiert ist, dazu die geprüfte
Version oder den Commit. Am meisten hilft eine Datei, die das Problem zeigt; mach sie aus erfundenen Daten.

## Was du erwarten kannst

- **Eine Eingangsbestätigung innerhalb von 14 Tagen.** Das Projekt pflegt eine Person in ihrer Freizeit.
- Eine Bewertung der Meldung und, falls bestätigt, einen Fix oder eine dokumentierte Abhilfe.
- Eine Nennung in den Release-Notizen, wenn du das möchtest.

## Unterstützte Versionen

Solange das Projekt unter 1.0 liegt, bekommt nur das neueste Release Korrekturen.

## Geltungsbereich

gridport liest Dateien, die Menschen hochladen, und behandelt deshalb jede Datei als Angriff. Besonders willkommen
sind Meldungen zu:

- Einer Datei, die gridport weit mehr Speicher oder Zeit kosten lässt, als seine Grenzen erlauben, oder es an seiner
  Absicherung vorbei abstürzen lässt.
- Einer Datei, deren ausgeblendete Blätter, Zeilen oder Spalten in einem Raster, einer CSV oder einer geschriebenen
  Datei erscheinen.
- Einer Zelle, die ein Tabellenprogramm in einer von gridport geschriebenen CSV, XLSX oder ODS für eine Formel hält.
- Einem Formatcode oder Text, der das XML einer geschriebenen Datei bricht oder Markup hineinbringt.

<br /><br />
<p align="right"><img src="../docs/gridport.png" alt="gridport" width="60" height="60"></p>
