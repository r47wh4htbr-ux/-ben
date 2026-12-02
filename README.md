# Klangwerkstatt – Euphonium

Übungs- und Mess-App für das kompensierte Euphonium (4 Ventile, Trigger):
**Tonqualität, Tonhöhe, Fingerfertigkeit**, 3 × pro Woche je 15 Minuten.

## Starten
`index.html` in **Chrome, Edge oder Firefox** öffnen (Laptop/Tablet) und das Mikrofon erlauben.
Die App läuft komplett offline im Browser. Deine Daten bleiben auf deinem Gerät
(unter Einstellungen → „Sicherung herunterladen“ kannst du sie sichern).

## Ablauf einer Sitzung (~15 min)
1. Ankommen: Atmung, Stimmton
2. Klangqualität: lange Töne B→F abwärts, c–f aufwärts (Reinheit, Stabilität, Ansprache)
3. Tonhöhe & Höhe: Lippenbindungen 2.↔3. Teilton bei 60 BPM, Höhen-Test
4. Intonation: Referenz hören, nachspielen (erster Moment & eingeschwungener Ton)
5. Fingerfertigkeit: F-Dur / Terzen / chromatisch im Wechsel, Tempo passt sich an
6. Ausklang: leiser tiefer Ton

## 12-Wochen-Plan mit Zielen
Start: Standortbestimmung (= Startwert). Danach 3 Phasen à 12 Einheiten, an freien Tagen (Ziel 3 pro Woche):

| Phase | Wochen | Inhalt |
|---|---|---|
| Fundament | 1–4 | Lange Töne 8 s mf, Bindungen in Halben @60, Hören & Treffen mit Referenz |
| Aufbau | 5–8 | Schwelltöne 10 s pp→f→pp, Bindungen in Vierteln @60 |
| Festigen | 9–12 | Lange leise Töne 12 s, Bindungen @76, Töne aus dem Gedächtnis |

Nach jeder Phase: Zwischenprüfung gegen Zielwerte (aus dem Startwert berechnet).
Laufende Überwachung: Status je Ziel (auf Kurs / knapp / hinterher), Ziellinien in den Kurven,
Regelmäßigkeit pro Kalenderwoche. Phase bei Bedarf um 2 Wochen verlängerbar.

## Einzelübungen, Dauer, Stufen
- Reiter **Übungen**: jeder Block einzeln startbar, mit eigenen Einstellungen (zählt nicht in Plan/Zielkurven).
- **Tonumfang** Standard G–f¹ mit einstellbaren Problemzonen (tief: Rauschen bis d, hoch: eng ab d¹).
- **Dauer** je Training wählbar: 15 / 20 / 30 / 45 min. Die Blöcke laufen auf Zeit, mindestens so lange wie gewählt.
- **Fingerübung in Stufen**: Leicht (Viertel), Mittel (Achtel), Schwer (Sechzehntel), jeweils mit eigenem Tempo.

## Noten & Passagen-Trainer
- Reiter **Noten**: PDF oder Foto hinzufügen, schwierige Stellen markieren (mehrere Zeilen nacheinander, auch über Seiten;
  die Ausschnitte werden untereinander zu einem Bild zusammengesetzt),
  Töne einspielen oder eintippen (z. B. `F G A B c d es f`), Zieltempo festlegen.
- **Rhythmus**: Jeder Ton hat seinen Notenwert (inkl. Pausen). Eingabe per Tippen (`F4 G8 A8 B4. c16 r8`),
  Einspielen mit Metronom (Raster 16tel/Achtel/Triolen), Antippen-Editor oder MusicXML-Import (Taktbereich).
  Geprüft wird der Einsatz jedes Tons gegen das Metronom; gleichbleibende Verzögerung (z. B. Bluetooth) wird herausgerechnet.
- Übungsprogramm je Passage: Lesen & greifen → Rhythmus auf einem Ton → langsam → Häppchen von hinten →
  Tempo-Treppe (hoch erst bei ≥ 90 % Töne und ≥ 80 % Rhythmus).
  Im Training kann der Fingerblock die fällige Passage üben.
- **Datenschutz/Urheberrecht:** Noten liegen nur im Browser-Speicher (IndexedDB) des Geräts. Die App darf
  per Content-Security-Policy keine Daten senden. `.gitignore` hält Notendateien aus dem Repository fern.
- PDF-Anzeige mit [pdf.js](https://github.com/mozilla/pdf.js) 3.11.174 (Apache-2.0), lokal unter `vendor/pdfjs/`.

## Umschreiben & an den Tonumfang anpassen
- Je Passage (auch ganze Stücke per MusicXML „Alle Takte“): **Transponieren** mit automatischen Vorschlägen
  (wenigste Töne außerhalb, kleine Verschiebung, einfache Tonart), danach wahlweise:
  - **Neu setzen** (Standard): Die Melodie wird im Zielumfang neu geführt. Rhythmus bleibt gleich; Tonhöhen werden
    per Viterbi-Optimierung so gewählt, dass Melodierichtung, Intervallgrößen, Harmonie (Akkordtöne auf betonten
    Zeiten, Akkorde aus der Melodie geschätzt) sowie Phrasenenden und Schlusston erhalten bleiben.
    Einzelne Töne lassen sich festlegen, der Rest wird neu berechnet. Anzeige: Charakter-Kennzahlen.
    **Dur/Moll** wird automatisch erkannt (Leitton, Schlusston, Gewichtung von Grundton/Dominante) oder aus MusicXML
    übernommen und ist manuell einstellbar. In Moll: Harmonik i, iv, V (mit Leitton), VI, III, VII; erhöhte 6./7. Stufe.
  - **Nur oktavieren** (phrasenweise) oder **nur transponieren**.
- Notenbild (Bass- oder B♭-Violinschlüssel) mit markierten Änderungen; Speichern als neue Übungspassage;
  Export als MusicXML (z. B. für MuseScore). Notensatz mit [VexFlow](https://github.com/0xfe/vexflow) 4.2.3 (MIT), lokal unter `vendor/vexflow/`.
