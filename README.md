# Best Invidious

`invidious-best` sucht eine aktuell erreichbare, schnelle öffentliche
Invidious-Instanz mit API-Unterstützung.

## Quick Start
```
wget -qO- https://raw.githubusercontent.com/actionschnitzel/invidious-best/refs/heads/main/invidious-best | python3
```

## Wie die beste Instanz gesucht wird

1. Das Skript lädt die offizielle Instanzliste von
   `https://api.invidious.io/instances.json?sort_by=health`.
2. Es prüft parallel die darin aufgeführten HTTPS-Instanzen. Die
   tatsächliche API-Erreichbarkeit wird direkt über den Statistik-Endpunkt
   geprüft.
3. Für jede passende Instanz ruft es `/api/v1/stats` ab. Eine Instanz gilt als
   erreichbar, wenn sie innerhalb des Timeouts antwortet und die Antwort
   Invidious-Statistiken enthält.
4. Die Antwortzeiten werden sortiert. Standardmäßig gibt das Skript die Top 3
   mit gemessener Antwortzeit und Verbindungsqualität aus; mit `--list` werden
   alle erreichbaren Instanzen angezeigt.

Die Messung ist eine Momentaufnahme: Netzwerkbedingungen und die Verfügbarkeit
der Instanzen können sich jederzeit ändern. Die Antwortzeit des Statistik-
Endpunkts ist außerdem kein umfassender Geschwindigkeitstest aller Funktionen
einer Instanz.

## Voraussetzungen

- Python 3
- Eine Internetverbindung

Es werden ausschließlich Module aus der Python-Standardbibliothek verwendet;
eine Installation zusätzlicher Pakete ist nicht nötig.

## Benutzung

Im Verzeichnis dieses Projekts:

```sh
./invidious-best
```

Das Skript gibt standardmäßig die drei schnellsten erreichbaren Instanzen mit
Verbindungsqualität aus, zum Beispiel:

```text
1. https://example.org    141 ms    Sehr gut
2. https://example.net     912 ms    Mittel
3. https://example.com    1173 ms    Schwach
```

Die Verbindungsqualität wird aus der Antwortzeit bestimmt:

- Unter 200 ms: Sehr gut
- Unter 500 ms: Gut
- Unter 1000 ms: Mittel
- 1000 ms und darüber: Schwach

Alle erreichbaren Instanzen mit Antwortzeit anzeigen:

```sh
./invidious-best --list
```

Timeout pro Instanz und maximale Anzahl paralleler Prüfungen anpassen:

```sh
./invidious-best --timeout 5 --workers 20
```

- `--timeout SEKUNDEN`: Timeout für jede Instanz; Standard ist `8`.
- `--workers ANZAHL`: maximale Anzahl paralleler Prüfungen; Standard ist `10`.
- `--list`: alle erreichbaren Instanzen nach Antwortzeit sortiert ausgeben.
- `--help`: Hilfe zu den Optionen anzeigen.

Bei ungültigen Werten für Timeout oder Worker-Anzahl (Werte kleiner oder gleich
0), einem Fehler beim Abrufen der Instanzliste oder wenn keine passende Instanz
erreichbar ist, zeigt das Skript eine Fehlermeldung an und beendet sich mit
einem Fehlerstatus.
