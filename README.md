# Sensor to Dashboard: ESP32, EMQX, InfluxDB, Grafana

The firmware half of a small IoT pipeline. A Seeed XIAO ESP32S3 reads temperature and humidity and sends them to an EMQX broker. From there the data is meant to go to InfluxDB, and Grafana draws the pretty lines.

The name says dummy because it is a practice run. The code tries to behave like an adult anyway.

```
SHT31 -> XIAO ESP32S3 -> MQTT -> EMQX -> InfluxDB -> Grafana
         (this repo)            (your server)
```

## What it does

- Opens its own Wi-Fi portal called `MyDevice` when it knows no network, so no Wi-Fi password lives in the code.
- Builds its MQTT client ID from the MAC address. Two devices never fight over the same name.
- Reads the SHT31 every 5 seconds and skips the reading when it is not a number.
- Connects again by itself when Wi-Fi or the broker goes away.

Topic: `devices/<client id>/telemetry`

```json
{"temp": 27.41, "hum": 63.20}
```

The message is retained, so a new subscriber gets the last value at once.

## Files

| File | Job |
|---|---|
| `src/main.cpp` | Settings and the main loop |
| `src/wifi_manager.cpp` | Portal, connection, reconnection |
| `src/MQTT.cpp` | Broker, topic and payload |
| `src/sensor.cpp` | SHT31 on I2C, address 0x44 |

## Build it

1. Open the folder in PlatformIO. The libraries install themselves.
2. Put the address and the login of your broker in `src/main.cpp`.
3. Upload, connect your phone to `MyDevice` and choose your Wi-Fi.
4. Watch the serial monitor at 115200 baud.

The server side is not in this repo. You need a broker, a rule that writes to InfluxDB and a Grafana panel.

## Next

TLS on port 8883. Plain MQTT is fine on a desk and nowhere else.
