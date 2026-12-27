# AWTRIX NG Wetter – Home Assistant Blueprint (Ulanzi TC001)

Home-Assistant-Blueprint, der eine Wetter-App auf einer **AWTRIX NG**-Uhr (32×8, Ulanzi TC001) anzeigt. Er ist inspiriert vom Skript „Weather Script“ von .hank_the_tank (AWTRIX Hub, v3.7) und ist **kein 1:1-Port**. Das Original ist ein Berry-Skript, das Open-Meteo direkt abfragt. Dieser Blueprint schickt dagegen Daten aus Home Assistant per MQTT als „Pushed App“ an die Uhr.

## Anzeige

| Bereich | Inhalt |
|---|---|
| Links | Wetter-Icon (aus dem Zustand der `weather.*`-Entität) |
| Mitte | Aktuelle Temperatur (aus einer frei wählbaren HA-Entität), farbcodiert |
| Rechts | Mondphase (in HA berechnet) |
| Unten | 15 Pixel mit der farbcodierten Stundenvorhersage |
| Veraltet | Bleiben Updates aus, bekommt die App einen dunkelroten Rahmen |

Temperaturfarben: unter −10 °C violett, unter 0 blau, unter 8 hellblau, unter 18 grün, unter 25 gelb, unter 30 orange, ab 30 rot.

## Voraussetzungen

- Ulanzi TC001 mit AWTRIX NG
- MQTT-Broker (zum Beispiel Mosquitto). Uhr und Home Assistant nutzen denselben Broker und die MQTT-Integration ist in HA eingerichtet
- Eine `weather.*`-Entität mit **stündlicher Vorhersage** (zum Beispiel DWD oder Open-Meteo)
- Ein Temperatursensor als Entität
- Diese Icon-IDs müssen auf der Uhr gespeichert sein. Du findest sie als Anhänge auf der Seite des Original-Skripts:
  - Wetter: 53386, 2286, 53384, 17055, 2720, 2289, 49300, 29839, 36637
  - Mond: 2314, 2315, 2316, 2317, 2318, 2319, 2320, 2321

## Installation

1. Lege die Datei `awtrix_ng_weather.yaml` an unter  
   `config/blueprints/automation/DEIN_USER/awtrix_ng_weather.yaml`.
2. Gehe zu Einstellungen → Automationen → Blueprints und lade neu, falls nötig.
3. Erstelle eine Automation aus dem Blueprint und wähle Temperatursensor, Wetterdienst und MQTT-Präfix. Das Präfix findest du in den MQTT-Einstellungen der Uhr, der Standard ist `awtrixNG`.

Import per Button:

[![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FDEIN_USER%2FDEIN_REPO%2Fblob%2Fmain%2Fawtrix_ng_weather.yaml)

## Einstellungen

| Eingabe | Standard | Bedeutung |
|---|---|---|
| `temp_entity` | – | Sensor der aktuellen Temperatur |
| `weather_entity` | – | Wetterdienst für Zustand und Vorhersage |
| `mqtt_prefix` | `awtrixNG` | MQTT-Präfix der Uhr |
| `app_name` | `weather` | Name der Pushed App |
| `update_minutes` | 5 | Aktualisierungsintervall |
| `stale_minutes` | 20 | Danach erscheint der rote Rahmen |
| `icon_*` | siehe Datei | Icon-IDs je Wetterlage |
| `moon_icons` | `2318,2319,2320,2321,2314,2315,2316,2317` | 8 Mond-Icons, Neumond bis abnehmende Sichel |

## Bekannte Einschränkungen

- Die Reihenfolge der Mond-Icons ist eine Annahme. Stimmen die Phasen nicht, ändere `moon_icons`.
- Ohne stündliche Vorhersage bleibt die Pixelzeile leer. Temperatur, Icon und Mond erscheinen trotzdem.
- Die Position des Textes lässt sich bei Bedarf mit `textOffsetX` im Payload anpassen.
- Nicht auf echter Hardware getestet. Positionen und Farben können Feinschliff brauchen.
