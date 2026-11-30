# Overview

This application demonstrates how to establish a Wi-Fi connection and communicate with an MQTT broker using the **Zephyr RTOS** networking stack. It connects to a configured wireless network, initializes an MQTT client, subscribes to user-defined topics, and periodically publishes messages using Zephyr's system work queue

## Key Kconfig Options

To build and run this application, ensure the following Kconfig symbols are defined in your `prj.conf`:

* `CONFIG_WIFI_CREDENTIALS_STATIC_SSID` – Target Wi-Fi network SSID.
* `CONFIG_WIFI_CREDENTIALS_STATIC_PASSWORD` – Target Wi-Fi network WPA2-PSK password.
* `CONFIG_NET_SAMPLE_MQTT_PUB_TOPIC` – MQTT topic used for outgoing messages.
* `CONFIG_NET_SAMPLE_MQTT_PUBLISH_INTERVAL` – Interval (in seconds) between periodic MQTT publish events.


## Prerequisites for the Pico W

Building for the Raspberry Pi Pico W requires the AIROC binary blobs provided by Infineon. Run the command below to retrieve those files:

```bash
west blobs fetch hal_infineon
```

## Prerequisites for the ESP32

Building for the ESP32 requires Espressif HAL requires RF binary blobs. Run the command below to retrieve those files:

```bash
west blobs fetch hal_espressif
```

## Building and Running

Verify the board and chip you are targeting provide Wi-Fi support.

For instance you can use RP-Pico W by selecting the rpi_pico/rp2040/w board.

```bash
# Prestine build with Pico W board 
west build -b rpi_pico/rp2040/w -p
```

To flash using BlackMagicProbe:

```bash
# Flashing the device using BMP debugger 
west flash --runner blackmagicprobe --gdb-serial /dev/ttyACM0
```

Tip: the first flash command probably will fail. See this BlackMagick Probe [bug report](https://github.com/blackmagic-debug/blackmagic/issues/1985).

For esp32s3-dev-kit:

```bash
west build -b esp32s3_devkitc/esp32s3/procpu -p
```

To flash using internal debug probe (USB-C):

```bash
west flash --esp-device /dev/ttyACM0
```

To open espressif monitor:

```bash
west espressif monitor -p /dev/ttyACM0
```

Tip: look into esp32s3 overlay and change "chosen node" if you want to use uart0 for log messages.

## Sample console interaction

After boot, we can see the following console output:

```
*** Booting Zephyr OS build v4.4.0 ***
I: MQTT sample.
I: Initializing Wi-Fi driver
I: Connecting to WiFi...

[13832] Function whd_wifi_join failed at line 2179 checkres = 33555438 
E: Failed to connect with network
E: Connecting to Wi-Fi failed, err: -11
E: New try in 5s.
I: Connecting to WiFi...

[28692] Function whd_wifi_join failed at line 2179 checkres = 33555457 
E: Failed to connect with network
E: Connecting to Wi-Fi failed, err: -11
E: New try in 5s.
I: Connecting to WiFi...
I: Waiting to connect!
W: DHCP server provided more DNS servers than can be saved
W: DHCP server provided more DNS servers than can be saved
I: Received: 192.168.0.99
I: Network connected
I: Connecting to MQTT broker @ 54.36.178.49
I: Connect completed
I: Connected to MQTT broker!
I: Hostname: test.mosquitto.org
I: Client ID: rpi_pico_31
I: Port: 1883
I: TLS: Disabled
I: Subscribing to 1 topic(s)
I: SUBACK packet ID: 5841
I: Published Hello! to topic 'zephyr_juca_sample/sensor', QoS 1
I: PUBACK packet ID: 1
I: Published Hello! to topic 'zephyr_juca_sample/sensor', QoS 1
I: PUBACK packet ID: 2
```

If a messge is published, the board will report as following:

```
I: MQTT payload received!
I: topic: 'zephyr_juca_sample/command', payload: Hello from broker
I: On MQTT msg callback!
I: Topic: zephyr_juca_sample/command.
I: Paylod: Hello from broker.
```

If you are using mosquitto clients, the board topic can be subscribed using:

```bash
mosquitto_sub -h test.mosquitto.org -t zephyr_juca_sample/sensor
```

To send a command to the board:

```bash
mosquitto_pub -h test.mosquitto.org -t zephyr_juca_sample/command -m "Hello from broker"
```
