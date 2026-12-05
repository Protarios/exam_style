# THWS-Style für Klausuren und Übungsblätter

Das Repository im Dokumentprojekt als `_style/` auschecken. Die bestehenden Dokumentklassen `article` und `scrartcl` können im Hauptdokument stehen bleiben.

| Format | Präambel | Nach `\begin{document}` |
| --- | --- | --- |
| Klausur | `\usepackage{_style/thws-exam}` | `\input{_style/titlepage.tex}` |
| Übung | `\usepackage{_style/thws-exercise}` | `\input{_style/titlepage-exercise.tex}` |

Bestehende Klausuren können das Paket weiterhin über `\input{_style/header.tex}` laden. Dokumentdaten und Schalter wie `\isenglish`, `\showsolutions` und `\showresults` bleiben im jeweiligen Dokument.

- In Klausuren gilt `\aufgabe{Titel}[Punkte]`. Eine positive Summe aus `\teilaufgabe{Text}[Punkte]` zählt für die Titelseite. Bei einer Abweichung steht die Vorgabe der Hauptaufgabe rot neben der berechneten Summe. Ist die Summe null, gilt die Vorgabe, sofern sie gesetzt ist. Die Titelseite verwendet die Werte aus der AUX-Datei. Deshalb mit Latexmk bauen oder LaTeX mehrfach ausführen.
- In Übungen gilt `\aufgabe` oder `\aufgabe[Titel]`. Alte optionale Punktangaben lassen sich weiterhin drucken. Der Übungsheader summiert sie nicht und verwendet keine Punkte-AUX-Einträge.
- Für Übungen verwendet der Style `biblatex` und Biber. Mit `\addbibresource{bibfile.bib}` die Bibliografie im Dokument angeben und mit `\printbibliography` ausgeben. Klausuren behalten `natbib`.

## Paketaufbau

- `thws_packages.sty` und `thws-common.sty` liefern die Paketbasis und Inhaltsbefehle aus dem Beamer-Style.
- `thws-paper-packages.sty` ergänzt die Abhängigkeiten für Druckvorlagen. `thws-paper-addons.sty` enthält das Drucklayout, Aufgabenbefehle und Antwortboxen.
- `thws-exam.sty` enthält die Punktewertung für Klausuren. `thws-exercise.sty` lädt die Aufgabenbefehle für Übungen und richtet deren Bibliografie ein.

Die beiden Basisdateien, `thws-colors.sty`, `thws-logo-tikz.sty`, `thws-bibliography.sty` sowie die drei Listings für Python, Terminal und C++ werden in [beamer_style](https://github.com/Protarios/beamer_style) auf `gpt` gepflegt und unverändert in dieses Repository übernommen.

Die optionale `tabularray`-Bibliothek `tikz` kann bei Bedarf mit
`\UseTblrLibrary{tikz}` geladen werden. Sie ändert die Breitenmessung
in Tabellenzellen, insbesondere bei verschachtelten Tabellen.
