# Änderungsverlauf

<p align="right"><a href="CHANGELOG.md">English</a> · <b>Deutsch</b></p>

Alle Versionen von Swipe Scout. Die Nummern folgen dieser Regel:

- **Erste Zahl** (z.B. 2.0 → 3.0): große Änderung – viele neue Funktionen oder ein neuer Auftritt.
- **Zweite Zahl** (z.B. 2.0 → 2.1): kleine Änderung – Verbesserungen und Fehlerkorrekturen.

Jede Version lässt sich unter [Releases](https://github.com/hyperflux22/SwipeScout/releases) als APK herunterladen.

## 6.1 – Windows-Installer

- **Neuer Windows-Installer `SwipeScout-Installer.exe`** (ersetzt `SwipeScout.exe`):
  - öffnet Swipe Scout **automatisch**, sobald die Installation fertig ist – und sagt das im Installer;
  - ist diese Version schon installiert, **öffnet er einfach die App**;
  - installiert immer **genau seine Version** (auch eine ältere) und sucht nie nach Updates;
  - ohne Administratorrechte, in deiner Sprache; eine ältere MSI-Installation wird ersetzt, damit die App nur einmal da ist.
- Die Programmdatei heißt jetzt `SwipeScout.exe`.
- Update in der App unter Windows nutzt den neuen Installer: stille Installation, die neue Version öffnet sich von selbst (kein Skript mehr).
- Weniger Fehlalarme von Virenscannern wie Avira: weit verbreitete Installer-Technik (Inno Setup) mit vollständigen Versionsangaben.
- `SwipeScout.msi` gibt es weiterhin als Alternative.

## 6.0 – Hyper Search & Aufräum-Hilfen

- **Hyper Search:** Suche und Bild-Analyse nutzen jetzt jeden Thread des Prozessors (Dateien werden mit doppelt so vielen
  Threads gelesen, wie Prozessoren da sind – so bleiben alle Kerne beschäftigt). Zeigt die geschätzte Restzeit. Abschaltbar.
- **Schneller zweiter Scan:** unveränderte Dateien werden vom letzten Scan übernommen statt neu gelesen.
- **Ordner ausschließen:** Ordner, die nie durchsucht werden.
- **Groß & alt:** Filter für Dateien über 50 MB, seit über einem Jahr unverändert.
- **Leere Ordner:** werden einzeln gezeigt – rechts wischen = löschen, links = behalten; gelöscht wird nur, wenn der Ordner noch leer ist.
- **Monate in der Übersicht:** Überschriften wie „Juli 2024“.
- **Mehrere Dateien umbenennen** mit Nummer (und wahlweise Datum), mit Vorschau.
- **Bildschirmfotos aufräumen:** Bildschirmfotos älter als 30 Tage auf einen Blick.
- **Videos verkleinern:** neu gespeichert in H.265 (HEVC) über den Hardware-Encoder (sonst H.264); Originale in den Papierkorb.
- **Speicher-Bericht (PDF):** optional – speichern, wo du willst, oder teilen.
- Schnellere Bild-Analyse auf PC/Mac (JPEGs werden verkleinert dekodiert).

## 5.0 – Data Scout: 2 in 1

- **Neu: Data Scout.** Eine Taste schaltet Swipe Scout (Bilder & Videos) auf Data Scout um – dieselbe App für **alle Dateien**:
  Dokumente, PDFs, Tabellen, Präsentationen, Archive, Installer, Abbilder, Musik, Sprachnachrichten, E-Books …
  Erkannt wird am Inhalt (auch ein PDF oder ZIP ohne Endung wird gefunden).
- **Wozu ist die Datei da?** Die Sortier-Ansicht zeigt **Pfad, Name, letzte Änderung, Alter und Nutzen** jeder Datei
  (z.B. „Installationsdatei – nach der Installation meist überflüssig“, „Cache – wird automatisch neu erstellt“) mit Hinweis:
  meist sicher löschbar, vorher ansehen oder persönliche Datei.
- **Speicher als Blöcke:** Ordner und Dateien als Blöcke, so groß wie der belegte Platz; Ordner per Tipp öffnen,
  oder Blöcke nach Dateiart anzeigen.
- Neue Filter: Dateiart und **nur sicher löschbare**; die Suche nach Doppelten funktioniert für alle Dateien.
- Pfad, Alter und Nutzen jetzt auch bei Bildern und Videos.
- Auf Android, Windows und Mac. Downloads: `.apk`, `.msi`, `.exe`, `.dmg`.

## 4.1 – Mehr Download-Formate

- Windows: neben dem Installer **`SwipeScout.msi`** gibt es jetzt auch **`SwipeScout.exe`** (Setup-Programm).
- Mac: **`SwipeScout.dmg`** (Apple Silicon) ist jetzt in jedem Release enthalten.
- Jedes Release enthält `.apk` (Android), `.msi` und `.exe` (Windows) und `.dmg` (Mac).
- Kleinerer Windows-Installer (etwa 90 MB statt 160 MB).

## 4.0 – Windows & Mac, Updates

- **Neu: Swipe Scout für Windows und Mac** mit allen Funktionen der Handy-App.
  - Sortieren mit den **Pfeiltasten** (← behalten, → aussortieren, ↑ später, ↓ / Strg+Z zurück).
  - **Ans Fenster anpassen** – kleine Bilder werden zuverlässig auf Fenstergröße vergrößert (abschaltbar); Zoom mit
    Mausrad oder + / −, Verschieben mit der Maus, Doppelklick für 100 %.
  - Voller Speicherort, Quelle, Abmessungen und Datum immer sichtbar; **Im Ordner zeigen**, **Pfad kopieren**,
    **Mit Standardprogramm öffnen**.
  - Suche im Benutzerordner, auf **allen Laufwerken** oder in gewählten Ordnern; versteckte Dateien inkl. Windows-Attribut.
  - Videos und HEIC/AVIF über einen eingebauten Player.
- **Update-Prüfung** auf Android, Windows und Mac: fragt beim ersten Start; „Neue Version verfügbar“ → **Jetzt aktualisieren**.
  Windows/Mac installieren und starten automatisch neu; Android öffnet den Installer (ein Tipp).
- Gemeinsamer Kern für Handy und Computer (gleiche Erkennung, Filter, Duplikat-Suche und Papierkorb).
- Neue Quellen: Schreibtisch, Dokumente, Cloud (OneDrive, iCloud …).

## 3.2 – Wartung

- Interne Aufräumarbeiten, keine sichtbaren Änderungen. Lässt sich wie gewohnt über 3.1 installieren.

## 3.1 – Neues Icon, „Über“, ordentlichere Kästchen

- **Neues App-Icon:** eine Foto-Karte, die gewischt wird, auf blauem Verlauf.
- **Über Swipe Scout** im Menü ⋮: Version, Link zur Webseite mit Downloads, Fehler oder Idee melden.
- Die Kästchen auf einer Karte (Format, Größe, Quelle, versteckt …) rutschen jetzt in eine zweite Zeile, statt abgeschnitten zu werden.

## 3.0 – Papierkorb, intelligente Suche, Statistik, Hell/Dunkel

- **Papierkorb:** Löschen verschiebt zuerst in den Papierkorb; wiederherstellbar.
  Frist einstellbar: 5/10/20/30 Tage, 1/2/3 Monate oder benutzerdefiniert (Stunden, Tage, Wochen, Monate).
- **Intelligente Suche:** doppelte Dateien, ähnliche Fotos, unscharfe Fotos – mit „Automatisch auswählen“.
- **Sortierung:** Standard (neueste zuerst), größte, kleinste, älteste zuerst.
- **Speicherstatistik:** Größe nach Art und Quelle, bisher frei gemachter Speicher.
- **Design:** wie das System (Standard), hell oder dunkel.
- **Menü ⋮:** Neu scannen, Papierkorb, Statistik, Design, Sprache.
- Kleine Handys und große Schrift: nichts bricht mehr um.

## 2.1 – Korrekturen

- Unterstützt Android 16.
- „3 aussortiert“ bricht nicht mehr in mehrere Zeilen um.
- Am Tab „Sortieren“ steht die volle Zahl statt „999+“.

## 2.0 – Swipe Scout

- **Neuer Name:** aus „Bilder“ wird „Swipe Scout“.
- **10 Sprachen:** Englisch, Deutsch, Spanisch, Französisch, Italienisch, Portugiesisch, Niederländisch,
  Polnisch, Türkisch, Russisch – folgt dem Handy, in der App änderbar.
- **Neue Aktionen:** in Ordner kopieren (auch SD-Karte/USB), als ZIP speichern, teilen, doch behalten.
- Klarere Begriffe: Behalten / Später / Aussortieren.
- Neue README mit Bildschirmfotos auf Deutsch und Englisch.

## 1.2 – Übersichtlichere Oberfläche

- Lautsprecher-Schalter (Standard aus, bleibt gespeichert).
- Vor dem Scan: Alles / Nur Bilder / Nur Videos, je mit „Auch versteckte suchen“.
- Filter in einem eigenen Fenster, aktive Filter als Chips.
- Fortschrittsbalken, drei große Entscheidungs-Knöpfe, einheitliches dunkles Design.

## 1.1 – Videos

- Videos finden (MP4, MOV, 3GP, MKV, WebM, AVI) und automatisch abspielen, auch beim Wischen.
- Filter nach dem Scan: versteckt / nicht versteckt, Bilder / Videos, Quelle (Kamera, WhatsApp …).
- Knopf „Neu scannen“.

## 1.0 – Erste Version

- Durchsucht den ganzen Speicher, auch versteckte Ordner.
- Erkennt Bilder am Inhalt statt an der Endung (auch `.bng` oder ohne Endung).
- Wischen: links behalten, rechts auswählen, oben später.
- Raster mit Ankreuzen; ausgewählte Bilder löschen oder verschieben.
