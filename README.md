![FileCrawler-Icon](https://raw.githubusercontent.com/uhl70/FileCrawler/main/FileCrawlerIconKlein.png)

# FileCrawler v1.4.0 Beta

**Schnelle Dateisuche, Verzeichnisanalyse und Dateivergleiche für Windows – kostenlos, portabel und ohne Internetverbindung.**

FileCrawler durchsucht auch Dateibestände mit mehreren Millionen Einträgen. Gespeicherte Scans ermöglichen die Suche auf externen Datenträgern, ohne dass diese mit dem Computer verbunden sein müssen.

## Neu in Version 1.4.0 Beta (31.12.2026)

- **QuickSort MT II:** Deutlich schnellere Sortierung großer Dateilisten durch parallele Verarbeitung, einen optimierten seriellen Sortierkern und zufällige Pivot-Auswahl (Random-Pivot).
- Die in den Einstellungen festgelegte Anzahl der CPU-Kerne wird jetzt auch bei der Dateilistensortierung berücksichtigt.
- **Parallele Dublettenvergleiche:** Mehrere Dateivergleiche können gleichzeitig ausgeführt und über eine gemeinsame Schaltfläche abgebrochen werden. Die Anzahl laufender Vergleichsthreads wird angezeigt.
- **Verbessertes Drag & Drop:** Einfügelinie und automatisches Scrollen beim Umsortieren von Scanpfaden, ausgeschlossenen Ordnern, Dateitypgruppen, Dateiendungen und CSV-Spalten.
- Flüssigere Fortschrittsanzeigen beim Laden und bei Mengenberechnungen.
- Überarbeitete Thread- und Speicherverwaltung, geordnetes Beenden laufender Hintergrundaufgaben sowie zahlreiche Fehlerkorrekturen und interne Codeverbesserungen mit Unterstützung von KI.
- Weiterentwicklung mit Delphi 13 Community Edition.

## Performance

Vergleich der bisherigen Sortierung (v1.3.9 Beta, Singlethread) mit QuickSort MT II (v1.4.0 Beta):

| Einträge | Dateiname | Dateigröße | Datum |
| ---: | ---: | ---: | ---: |
| 100.000 | 3,79× | 6,83× | 5,73× |
| 500.000 | 6,07× | **13,93×** | 9,89× |
| 1.000.000 | 5,27× | 13,45× | 10,52× |

Eine Million Einträge nach Dateigröße zu sortieren dauerte im Benchmark nur noch **44,937 ms statt 604,305 ms**.

Messbedingungen: Win64 Release ohne Debugger, identische deterministisch erzeugte Eingangsdaten, Median aus drei Durchläufen je Messreihe, Threadbudget 16 einschließlich des aufrufenden Threads. Gemessen wurde ausschließlich die Dateilistensortierung. Die Ergebnisse sind hardware- und datenabhängig und berücksichtigen sowohl die serielle Optimierung als auch die Parallelisierung.

Insgesamt wurden 258 automatisierte Sortierprüfungen erfolgreich durchgeführt (51 mit der bisherigen und 207 mit der neuen Implementierung). Auch im praktischen Einsatz mit über 2,56 Millionen Einträgen zeigte sich bereits im Debug-Modus ein flüssigeres Bediengefühl.

## Funktionsumfang

- Paralleles Einlesen von Verzeichnissen einschließlich UNC-Pfaden; einzelne Ordner können ausgeschlossen werden.
- Multithreaded Live-Suche nach Dateien und/oder Ordnern mit Wildcards und ODER-Verknüpfungen.
- Individuell definierbare **Dateitypgruppen** als Suchfilter.
- **Thumbnail-Vorschau** mit Strg + Mausbewegung; bei Mengenfunktionen zusätzlich mit Umschalt + Mausbewegung für die zweite Quelle.
- Berechnung von Verzeichnisinformationen: Größe, Anzahl der Unterordner und Dateien.
- Speichern, Öffnen und Anfügen komprimierter **FCZ-Dateien**; Anzeige als Liste oder in einer hierarchischen Ordneransicht.
- Offline-Suche in gespeicherten Scans, auch ohne angeschlossenen Datenträger.
- **Typanalyse** mit Speicherplatzbelegung der Dateitypen aus einem Scan oder einer geladenen FCZ-Datei.
- **Dublettenanalyse** mit byteweisem Dateivergleich sowie Erkennung potenziell identischer Ordner anhand ihrer Größe.
- **Mengenfunktionen** auf Basis zweier Quellen: Schnittmenge und Differenzmengen, absoluter oder relativer Vergleich.
- Konfigurierbarer **CSV-/TXT-Export** (CSV mit BOM).
- DPI-Skalierung für Monitore mit unterschiedlicher Auflösungseinstellung.
- Autostart und optionaler Betrieb im Infobereich (System Tray).
- Speicherung der Einstellungen in einer INI-Datei.

FileCrawler behandelt die eingelesenen Dateien nur lesend. Einstellungen und vom Anwender veranlasste Exporte bzw. Scan-Dateien werden separat gespeichert. Die Anwendung selbst tauscht keine Daten mit dem Internet aus.

## Systemvoraussetzungen und Download

Lauffähig unter Windows 7, 10 und 11 (jeweils 64 Bit).

- [Download bei GitHub](https://github.com/uhl70/FileCrawler/releases)
- [Download bei Heise](https://www.heise.de/download/product/filecrawler)

Die portable Anwendung benötigt keine Installation. Das deutschsprachige Benutzerhandbuch erläutert die Bedienung und die Einstellungen.

## VirusTotal

Die Release-Datei `FileCrawler.exe` wurde am 31.12.2026 mit VirusTotal geprüft: **0 von 69 Sicherheitsprogrammen meldeten eine Erkennung.** Das Ergebnis ist eine Momentaufnahme und keine absolute Sicherheitsgarantie.

[Prüfbericht bei VirusTotal](https://www.virustotal.com/gui/file/d3e5c7aecfbe59920befd3c09bc122844c999c79776a8ce6a3d1618f9f4c1bd9)

## FileCrawler – Freeware License

Copyright (c) 2026 Ulrich Daugs

Dieses Programm ist Freeware. Es darf kostenlos genutzt, kopiert und unverändert weitergegeben werden. Die Lizenz ist in der Anwendung und Benutzerhandbuch enthalten.

Nutzung:

- Die Software darf für private und berufliche Zwecke verwendet werden.
- Eine kommerzielle Weiterverbreitung oder der Verkauf ist nicht gestattet ohne vorherige Zustimmung des Autors.
- Änderungen am Programm oder an den Begleitdateien sind nicht erlaubt.

Haftungsausschluss:

Diese Software wird "wie sie ist" bereitgestellt, ohne jegliche Garantie. Der Autor haftet nicht für Schäden, die direkt oder indirekt durch die Nutzung dieser Software entstehen.

Kontakt: filecrawler@np-doc.de

Stand: Dezember 2026

**Let’s Crawl!**
