# LS_CC2500-Lichtsteuerung

ESPHome-Firmware für einen ESP8266 (D1 mini) mit CC2500-Funkmodul. Sie empfängt Pakete auf 2,4 GHz, um das Funkprotokoll einer L&S-Emotion-Küchenbeleuchtung zu untersuchen.

**Stand:** Das Gerät ist stillgelegt. Die Firmware ist ein reiner Empfänger zur Analyse. Senden und damit das Schalten der Leuchten ist noch nicht eingebaut.

## Dateien

| Datei | Inhalt |
|-------|--------|
| `cc2500-8266.yaml` | ESPHome-Konfiguration |
| `ext/cc2500_ls_debug.h` | CC2500-Treiber: SPI-Suche, Empfang, Kanalwechsel |

## Verdrahtung

| CC2500 | D1 mini | GPIO |
|--------|---------|------|
| CSN | D8 | 15 |
| PA_EN | D0 | 16 |
| RX_EN | D3 | 0 |
| SCK | D5 | 14 |
| MISO | D6 | 12 |
| MOSI | D7 | 13 |

CSN, PA_EN und RX_EN setzt `set_pins(15, 16, 0)` in der YAML-Datei. Ist SCK, MISO oder MOSI vertauscht, hilft die Taste "CC2500 SPI Scan": sie probiert die möglichen Belegungen durch.

## Einrichten

1. `secrets.yaml` neben die YAML-Datei legen (steht in `.gitignore`):

   ```yaml
   wifi_ssid: "..."
   wifi_password: "..."
   ap_password: "..."
   ota_password: "..."
   api_encryption_key: "..."
   ```

2. Für `api_encryption_key` einen eigenen Schlüssel erzeugen: `openssl rand -base64 32`. Der Schlüssel aus älteren Ständen dieses Repos ist öffentlich und darf nicht verwendet werden.

3. Bauen und flashen:

   ```bash
   esphome run cc2500-8266.yaml
   ```

## In Home Assistant

- **CC2500 Chip OK / Chip Info / Status:** Wird der Chip erkannt (erwartet: PARTNUM 0x80, VERSION 0x04)?
- **CC2500 Letztes Paket, RSSI, Kanal, RX Zähler:** Empfang. Solange kein Paket ankommt, wechselt die Firmware alle 3 Sekunden den Kanal.
- **CC2500 Neu initialisieren / SPI Scan:** Tasten zur Fehlersuche.

## License

Copyright 2026 thelad-dev. Licensed under the Apache License 2.0, see [LICENSE](LICENSE).
