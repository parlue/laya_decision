# LayA Decision: Modellstände

Stand: 27.12.2026 · Fassung 1.

Dieses Repository dokumentiert unsere LayA-Trainingsversuche, Modellidentitäten und Prüfentscheidungen. Die maschinenlesbare Übersicht steht in [model-registry.json](model-registry.json). Keine Modellgewichte oder Trainingsdokumente enthalten. Lizenzentscheidung offen; keine neue Lizenz für Ausgangsgewichte abgeleitet.

## Aktueller Modellstand

- **Champion Runde 49:** ausgewählte experimentelle Ausgangsbasis, keine Produktivfreigabe.
- **Corpus v4, Encoder:** auf neuer synthetischer Auswahl 89,6 → 98,6 % bei 500 Entscheidungen aus 100 Kandidatenfällen; Brier 0,1643 → 0,0270. Nicht übernommen: auf alter Auswahl 93 → 83,75 %. Die Auswahlbestände sind unterschiedlich und keine gemeinsame Lernkurve.
- **Namen v5:** gezielter Versuch mit 635 Trainingsfällen, darunter 132 neue Beispiele; 216 Auswahlfälle. Kopf-/Encodervergleich ab Champion 49, eine Epoche. Phase zur Momentaufnahme siehe Registry; kein vorweggenommenes Ergebnis.
- **PASS-Pilot:** Kalibrierung wählte Rohgrenze 0,15. Getrennte Kontrolle: 8 von 25 Dokumenten hätten passiert, darunter ein geschütztes Dokument. Regel verworfen, keine automatische Weiterleitung freigegeben.

## Anwendung und weitere Prüfung

Ziel: geprüfte unauffällige Fälle weiterleiten, übrige Fälle mit Original-/Ersetzungsvorschau, Checkboxen und protokollierter Nutzerentscheidung prüfen. Eine produktiv bestätigte PASS-Grenze fehlt noch. Nutzerfeedback wird erst nach Prüfung zu Trainingsmaterial. Kein automatischer Modellwechsel.

## Belege und Fassungen

Die Registry enthält nur ausgewählte Metadaten und Aggregatwerte aus den lokalen Originalberichten: `runs/controlled-v3/comparison.json`, `runs/corpus-v4/comparison.json`, `reports/v4-review/regression-summary.json`, `reports/pass-policy-v1/result.json`, `data/prepared/names-v5/plan.json` und `runs/names-v5/status.json`. Diese Originaldateien bleiben lokal. Gewichtshashes identifizieren Checkpoints; sie sind keine Qualitätsfreigabe.

Künftige Modellstände erhalten eigene Kennung, Basismodell, Daten-/Konfigurationsfassung, getrennte Ergebnisse und Freigabestatus. Abgeschlossene Ergebnisse werden durch neue Versionen ergänzt; laufende Phasen sind datierte Momentaufnahmen. Zugangsdaten, personenbezogene Originalwerte, Prüfkorpora und Nutzer-Audits werden nicht hochgeladen.
