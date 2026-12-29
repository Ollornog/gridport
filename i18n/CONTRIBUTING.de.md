# Mitwirken

<a href="../CONTRIBUTING.md">English</a> · <b>Deutsch</b>
<br /><br />

Danke, dass du dir die Zeit nimmst. Das Projekt ist klein, die Regeln sind kurz.

## Bevor du Code schreibst

**Öffne zuerst ein Issue**, wenn es um mehr als einen Tippfehler oder einen offensichtlichen Bug geht. Die Gründe
hinter dem Entwurf stehen in [`backlog/`](../backlog/) als Entscheidungen, lies bitte die passende, bevor du sie ändern willst.

## Ablauf

- Arbeite auf einem **Feature-Branch**, nicht auf `main`.
- Fahre vor dem Push die Prüfungen: `scripts/check.sh` (braucht Go und Python 3). Die volle Suite läuft im Pull Request noch einmal.
- gridport nutzt nur die Go-Standardbibliothek (`TestOnlyTheStandardLibrary`); eine Änderung, die eine Abhängigkeit
  braucht, braucht zuerst ein Issue.
- Doku und `CHANGELOG.md` gehören in **denselben Commit** wie die Änderung, die sie beschreiben.
- Code, Kommentare, Commits und Doku sind Englisch. Deutsch gibt es nur als Übersetzung.
- Testdateien sind für den Test gemacht oder von LibreOffice aus erfundenen Daten (`testdata/`), nie von echten Menschen.

## Was die Suite prüft

Neben den Go-Tests prüft die Suite die Repo-Hygiene: Pflichtdateien, gepinnte GitHub Actions, Workflow-Rechte,
CHANGELOG-Aufbau und gleiche Gestalt der deutschen und englischen Dokumente. Schlägt sie an, behebe die Ursache,
statt die Prüfung zu umgehen.

## Sicherheitsrelevante Änderungen

Alles an einer Grenze, an Ausgeblendetem, am Entschärfen oder am geschriebenen XML braucht einen Test, der das
behobene Problem gefunden hätte. Hast du eine Schwachstelle gefunden, folge bitte [SECURITY](SECURITY.de.md), statt
einen Pull Request zu öffnen.

## Verhaltenskodex

Mit deiner Mitwirkung stimmst du dem [Verhaltenskodex](CODE_OF_CONDUCT.de.md) zu.

<br /><br />
<p align="right"><img src="../docs/gridport.png" alt="gridport" width="60" height="60"></p>
