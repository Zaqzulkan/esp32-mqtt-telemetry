# ESP32 MQTT Telemetry

Firmware for a XIAO ESP32S3 that reads an SHT31 and publishes temperature and humidity to an EMQX broker every 5 seconds. I made it to try the EMQX, InfluxDB and Grafana setup. Only the firmware is in this repo, the server side isn't.

The topic is `devices/<client id>/telemetry` and the payload looks like this:

```json
{"temp": 27.41, "hum": 63.20}
```

The client ID comes from the MAC address, so you can flash the same code to more than one board.

## Setup

1. Open the folder in PlatformIO.
2. Change the broker address, user and password in `src/main.cpp`.
3. Upload.
4. Connect to the WiFi called `MyDevice` with your phone and choose your network there. This is done with WiFiManager, so the WiFi password isn't in the code.

Serial monitor is 115200.

## Files

- `main.cpp` has the settings and the loop
- `wifi_manager.cpp` for the WiFi portal and reconnecting
- `MQTT.cpp` for connecting to the broker and publishing
- `sensor.cpp` for the SHT31 (0x44)

It uses port 1883 without TLS, so only use it on your own network for now.
