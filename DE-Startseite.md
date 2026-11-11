# StarAberrationDiagnostics

Diagnose des optischen Systems anhand der Sternformen über das ganze Bildfeld - ein Script für
[PixInsight](https://pixinsight.com/). **[English version](Home)**

![Dialog von StarAberrationDiagnostics mit der Vorschau der Vektorkarte](https://raw.githubusercontent.com/wiki/Trickx/StarAberrationDiagnostics/images/StarAberrationDiagnostics.png)

## Was das Script macht

- Vektorkarte der Elongation jedes Sterns, mit Stromlinien und einer Orientierungs-Heatmap
- Sensorverkippung aus der FWHM über das Bildfeld (Quadranten wie in Siril, 11×11-Raster, Kippachse, Δz und Kippwinkel)
- Korrektorabstand und Bildfeldwölbung aus dem radialen/tangentialen Muster am Bildrand
- Komafeld und komafreier Punkt aus der Asymmetrie jedes Sterns, für die Kollimation
- Der allen Sternen gemeinsame Nachführfehler, gemessen und optional abgezogen
- Eine Bewertung der Ergebnisse mit Korrekturvorschlägen, in der Reihenfolge, in der man sie abarbeiten sollte
- Eine Serienanalyse von Aufnahmen vor und nach dem Meridian-Flip, einschließlich der Plate-Solve-Verzeichnung

## Installation in PixInsight

1. Resources > Updates > Manage Repositories
2. Repository hinzufügen: `https://tricx.de/pi-scripts/StarAberrationDiagnostics/`
3. Check for Updates ausführen
4. Starten über Script > Tricx > StarAberrationDiagnostics

## Handbuch: So funktioniert die Diagnose

Die Kapitel erklären jede Berechnung des Scripts: was jeder Fehler mit den Sternen macht und wie das
Script ihn mathematisch erfasst. Sie bauen aufeinander auf, lassen sich aber auch einzeln lesen.

0. [Projektstatus und Haftungsausschluss](DE-00-Projektstatus-und-Haftungsausschluss)
1. [Projektidee](DE-01-Projektidee)
2. [Sterne als Sonde der Optik](DE-02-Sterne-als-Sonde-der-Optik)
3. [Sterne finden und vermessen](DE-03-Sterne-finden-und-vermessen)
4. [Die Form eines Sterns beschreiben](DE-04-Die-Form-eines-Sterns-beschreiben)
5. [Nachführ- und Guidingfehler](DE-05-Nachf%C3%BChr-und-Guidingfehler)
6. [Vektorkarte, Stromlinien und Heatmap](DE-06-Vektorkarte-Stromlinien-und-Heatmap)
7. [Fokus, Sensorverkippung und Bildfeldwölbung](DE-07-Fokus-Sensorverkippung-und-Bildfeldw%C3%B6lbung)
8. [Radiale und tangentiale Muster: der Korrektorabstand](DE-08-Radiale-und-tangentiale-Muster-der-Korrektorabstand)
9. [Koma und Kollimation](DE-09-Koma-und-Kollimation)
10. [Die Bewertung und die Reihenfolge der Korrekturen](DE-10-Die-Bewertung-und-die-Reihenfolge-der-Korrekturen)
11. [Serien: vor und nach dem Meridian-Flip](DE-11-Serien-vor-und-nach-dem-Meridian-Flip)
12. [Plate-Solve-Verzeichnung (SIP)](DE-12-Plate-Solve-Verzeichnung-SIP)
13. [Grenzen und gute Praxis](DE-13-Grenzen-und-gute-Praxis)

Vertiefung: [Koma - wie sie entsteht](https://tricx.de/pi-scripts/StarAberrationDiagnostics/de/koma.html), mit berechneten Strahlengängen und einem
Simulator, und [Typische Fehler eines Newton-Teleskops](https://tricx.de/pi-scripts/StarAberrationDiagnostics/de/newton.html), mit berechneten Sternbildern.
Die Dialogreferenz mit interaktiven Simulatoren der Karten: [https://tricx.de/pi-scripts/StarAberrationDiagnostics/de/dialog/](https://tricx.de/pi-scripts/StarAberrationDiagnostics/de/dialog/).
