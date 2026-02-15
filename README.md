# AutoRestart

Ein Minecraft Plugin mit konfigurierbarer automatischer Server-Restart Funktion zu bestimmten Uhrzeiten mit Countdown-Warnungen.

## Features

- ⏰ Automatische Server-Restarts zu konfigurierbaren Uhrzeiten
- ⚠️ Countdown-Warnungen für Spieler
- 🎨 Anpassbare Nachrichten und Zeiten
- 🔧 Einfache Konfiguration via config.yml
- 📋 Admin-Befehle zum Verwalten

## Befehle

- `/autorestart reload` - Lädt die Config neu
- `/autorestart info` - Zeigt nächsten Restart-Zeitpunkt
- `/autorestart now` - Startet sofortigen Restart

## Installation

1. Lade die neueste **AutoRestart.jar** aus den [Releases](../../releases) herunter
2. Kopiere die JAR in den `plugins` Ordner deines Servers
3. Starte den Server neu
4. Konfiguriere `plugins/AutoRestart/config.yml`

## Konfiguration

```yaml
restart-times:
  - "03:00"
  - "15:00"

warnings:
  - 3600  # 1 Stunde
  - 1800  # 30 Minuten
  - 600   # 10 Minuten
  - 300   # 5 Minuten
  - 60    # 1 Minute
  - 30    # 30 Sekunden
  - 10    # 10 Sekunden
```

## Kompilieren

```bash
mvn clean package
```

Die fertige JAR befindet sich dann in `target/AutoRestart-1.0.jar`

## Anforderungen

- **Minecraft**: 1.16 - 1.21.4+
- **Java**: 21
- **Server**: Spigot/Paper

## Support

Bei Fragen oder Problemen öffne ein [Issue](../../issues).

## Lizenz

Erstellt von **dev.luke16**
