# EU AI Act Compliance Classifier

Dieses Tool klassifiziert KI-Systeme nach der EU-KI-Verordnung (EU AI Act, Verordnung (EU) 2024/1689). Es ermittelt die Risikoklasse sowie die geltenden Pflichten und Rechte.

> **Hinweis:** Dieses Tool ist ein Legal-Tech-Prototyp. Es ersetzt keine Rechtsberatung. Die Ergebnisse sind vor jeder Verwendung fachlich zu prüfen.

---

## 1. Starten der Anwendung (plattformübergreifend)

Die Anwendung läuft lokal im Webbrowser. Es ist keine manuelle Einrichtung von Python-Umgebungen oder Paketinstallationen erforderlich. Das Startskript übernimmt dies vollautomatisch.

Voraussetzung: Python 3.10 oder neuer.

### Windows
- Mache einfach einen **Doppelklick** auf die Datei [start_windows.bat](start_windows.bat).
- Ein Terminal öffnet sich, richtet die Python-Pakete ein und startet das Tool im Webbrowser.

### macOS (MacBook)
- Öffne das Terminal im Projektverzeichnis.
- Mache die Datei ausführbar (einmalig nötig):
  ```bash
  chmod +x start_mac.sh
  ```
- Starte das Skript mit:
  ```bash
  ./start_mac.sh
  ```

---

## 2. Kompilieren zu einer eigenständigen Anwendung

Wenn du die Anwendung weitergeben oder nutzen möchtest, ohne dass Python auf dem Zielsystem installiert sein muss, kannst du sie zu einer eigenständigen ausführbaren Datei (Executable) kompilieren.

*Hinweis: Windows-Executables (`.exe`) können nur auf Windows gebaut werden; macOS-Anwendungen nur auf macOS.*

### Windows (erzeugt `.exe`)
- Mache einen **Doppelklick** auf [build_windows.bat](build_windows.bat).
- Nach Abschluss der Kompilierung befindet sich die eigenständige Datei im neu erstellten Ordner: `dist\EU_AI_Act_Classifier.exe`.

### macOS (erzeugt alleinstehende Mac-App)
- Öffne das Terminal im Projektverzeichnis.
- Mache das Build-Skript ausführbar:
  ```bash
  chmod +x build_mac.sh
  ```
- Starte das Skript:
  ```bash
  ./build_mac.sh
  ```
- Die fertige App befindet sich im Ordner `dist/EU_AI_Act_Classifier`.

---

## 3. Projektstruktur

- `app.py`: Hauptanwendung (Streamlit Wizard)
- `run_app.py`: Plattformunabhängiger Starter (Browser-Integration & Standalone-Modus)
- `src/`: Modulare Anwendungslogik (Schritte, Komponenten, Datenmodelle & Exporte)
- `src/data/`: Rechtstexte, Infotexte, Pflichten- und Rechtekataloge als JSON
- `build_*.sh/bat`: Skripte zur Erstellung eigenständiger Executables
- `backlog.md`: Gesammelte Erweiterungsideen

Die rechtlichen und erklärenden Texte lassen sich in [`src/data/`](src/data/README.md) anpassen, ohne den Anwendungscode zu ändern.
