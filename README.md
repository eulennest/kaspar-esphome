# Kaspar Voice - ESPHome Edition

ESPHome-basierte Firmware für Kaspar Voice Assistant mit ES8388 Audio Codec.

## Hardware

- **Board:** ESP32-S3 DevKit
- **Audio Codec:** ES8388 (I2C 0x18)
- **I2C:** GPIO14 (SCL), GPIO15 (SDA)
- **I2S:**
  - MCLK: GPIO16
  - BCLK: GPIO9
  - LRCLK: GPIO45
  - DIN (Mic): GPIO10
  - DOUT (Speaker): GPIO8

## Setup

### 1. ESPHome installieren

```bash
pip3 install esphome
```

### 2. Secrets konfigurieren

Bearbeite `secrets.yaml` und trage WiFi-Daten ein.

### 3. Kompilieren & Flashen

```bash
# Erstmaliges Flashen (via USB)
esphome run kaspar-voice.yaml

# Oder nur kompilieren
esphome compile kaspar-voice.yaml

# OTA-Update (wenn bereits geflasht)
esphome upload kaspar-voice.yaml --device kaspar-voice.local
```

### 4. Home Assistant Integration

Nach dem ersten Flash wird das Gerät automatisch in Home Assistant erkannt.

**Conversation Agent konfigurieren:**

1. **In Home Assistant:**
   - Gehe zu **Einstellungen → Voice Assistants**
   - Erstelle/wähle einen Conversation Agent (z.B. OpenAI, Google Gemini, oder Home Assistant Assist)
   - Konfiguriere STT (Speech-to-Text) und TTS (Text-to-Speech) Engines

2. **ESPHome Device zuweisen:**
   - Gehe zu **Einstellungen → Geräte & Dienste → ESPHome**
   - Wähle "Kaspar Voice Assistant"
   - Unter **Voice Assistant** die erstellte Pipeline auswählen

3. **Konversation starten:**
   - Button drücken (GPIO0) ODER
   - Service Call: `esphome.kaspar_voice_start_voice_assistant`
   - Sprechen → Home Assistant verarbeitet → Antwort über Speaker

## Features

✅ **Native ES8388 Unterstützung** - Kein manueller Low-Level Code  
✅ **Home Assistant Conversation Agent** - Nutzt HA's AI (OpenAI, Gemini, etc.)  
✅ **Media Player** - Audio über Speaker abspielen  
✅ **Microphone** - 4-Kanal Mic-Array (16kHz)  
✅ **Push-to-Talk Button** - GPIO0 startet Konversation  
✅ **OTA Updates** - Wireless Firmware-Updates  
✅ **Web Interface** - Debug-Interface auf Port 80

## Audio testen

Nach dem Flash:

```bash
# ESPHome Logs ansehen
esphome logs kaspar-voice.yaml

# Oder via IP
esphome logs kaspar-voice.yaml --device 192.168.x.x
```

Im Home Assistant kannst du dann Audio über den Media Player abspielen.

## Vorteile vs. Arduino/PlatformIO

- ✅ Native ES8388 Driver (kein Reverse Engineering nötig)
- ✅ Home Assistant Integration out-of-the-box
- ✅ Voice Assistant Framework bereits integriert
- ✅ Einfache YAML-Config statt C++ Code
- ✅ OTA Updates standardmäßig
- ✅ Web Interface für Debugging

## Debugging

```bash
# I2C Scan (checkt ob ES8388 gefunden wird)
# Sollte 0x18 zeigen

# Logs live ansehen
esphome logs kaspar-voice.yaml
```
