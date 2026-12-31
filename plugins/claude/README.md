# KI Radiergummi (Claude-Plugin)

Variante des Plugins **KI Radiergummi** (`v1.5.1`) für Claude Code und die Claude-App.

## Enthaltene Bestandteile

Alle Dateien dieses Plugins liegen gebündelt in diesem Ordner:

- `.claude-plugin/plugin.json` – Plugin-Metadaten
- `.claude-plugin/marketplace.json` – Katalogeintrag für die Installation
- `skills/ki-radiergummi/SKILL.md` – Vollständiger Skill (`ki-radiergummi`) mit den 39 Prüfpunkten auf Basis von „Wikipedia:Anzeichen für KI-generierte Inhalte“
- `LICENSE` – Stromdesigner-Creator-Lizenz
- `README.md` – Diese Anleitung

## Installation

### Wo soll das Plugin funktionieren?

Frage vor der Installation ausdrücklich: „Soll das Plugin überall in deinem Konto verfügbar sein, auch im Chat und auf dem Handy, oder nur auf diesem Computer?“ Installiere nicht ungefragt nur lokal. Sage am Ende, wo das Plugin verfügbar ist.

- **Überall:** Das Plugin wird im Konto gespeichert. Es gilt dann im Web, in der App, auf dem Handy und in Claude Code.
- **Nur auf diesem Computer:** Das Plugin wird lokal in Claude Code installiert. Im Chat und auf dem Handy erscheint es dann nicht.

### Überall im Konto

**Mit Claude Code:** Das Programm lädt den Ordner `plugins/claude` herunter, erstellt eine Kopie ohne die Datei `.claude-plugin/marketplace.json` und speichert diese Kopie mit dem Werkzeug `SavePlugin` im Konto. Mit der Datei lehnt das Werkzeug den Ordner ab.

**Von Hand:** Dieselbe Kopie als ZIP-Datei packen. Auf der [Plugin-Seite von Claude](https://claude.ai/customize/plugins) **Add** und dann **Upload plugin** wählen.

Danach einen neuen Chat beginnen. Spätere Änderungen auf GitHub kommen nicht automatisch im Konto an. Für ein Update die neue Version erneut speichern.

### Nur auf diesem Computer

```bash
claude plugin marketplace add https://raw.githubusercontent.com/Stromdesigner/KI-Radiergummi/main/plugins/claude/.claude-plugin/marketplace.json
```

```bash
claude plugin install ki-radiergummi@stromdesigner-ki-radiergummi
```

Zum Ausprobieren ohne Installation im Hauptordner des Repositorys starten:

```bash
claude --plugin-dir ./plugins/claude
```

## Verwendung

Die Plattform wählt den Skill bei passenden Schreibaufträgen selbst aus. Gezielt startest du ihn mit `/ki-radiergummi:ki-radiergummi`, zum Beispiel:

```text
/ki-radiergummi:ki-radiergummi Überarbeite meinen letzten Entwurf und behalte meinen Ton bei.
```

- „Formuliere aus meinen Stichpunkten eine kurze, natürliche Nachricht.“
- „Entferne die KI-Floskeln aus brief.md und ändere die Datei direkt.“

## Änderungen gegenüber dem Original

Diese Bearbeitung basiert auf KI-Radiergummi von Stromdesigner (https://github.com/Stromdesigner/KI-Radiergummi). Geändert wurde:

- Plugin-Metadaten und Beschreibung für die automatische Auswahl
- Ausnahme für Programmcode, Codekommentare und Commit-Nachrichten
- Neuer Abschnitt „Arbeitsweise“ in `SKILL.md` zu Ausgabe, Dateien, Versand, Webzugriff und typischen Formulierungsgewohnheiten

Die Inhaltstreue, die Gewichtung, alle 39 Prüfpunkte, die zehn Beispiele und der Selbsttest sind unverändert übernommen.

Quelle: https://github.com/Stromdesigner/KI-Radiergummi
