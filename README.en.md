# Raspberry Pi

[日本語](README.md) | **English** | [中文](README.zh-CN.md)

Class assignments and practice programs for driving GPIO and sensors on a Raspberry Pi.

## Assignments

| Assignment | Course code | Content | Folder | Parts |
|:---:|---|---|---|---|
| 1 | IO19-01 | Blink an LED every second with GPIO | [gpio_led_blink](gpio_led_blink/) | LED, resistor |
| 2 | IO19-02 | Toggle an LED on/off with one tactile switch (alternate action) | [gpio_button_led_toggle](gpio_button_led_toggle/) | LED, tactile switch |
| 5 | IO28-05 | Measure temperature and humidity every minute and log them to CSV | [ondo](ondo/#課題5温度湿度自動計測システム) | DHT11 |
| 6 | IO21-06 | Web-based temperature/humidity monitor (CSV shown as a graph in the browser) | [ondo/web](ondo/#課題6web版-温度湿度監視システム) | DHT11 |

## Practice and samples

| Folder / file | Content | Parts |
|---|---|---|
| [gpio_distance](gpio_distance/) | Show distance [cm] with a distance sensor (SPI) | GP2Y0A02, MCP3208 |
| [kyori](kyori/) | Practice copy of the distance sensor program | GP2Y0A02, MCP3208 |
| [ondo/sample.py](ondo/sample.py) | DHT11 check (prints every 5 seconds) | DHT11 |
| [plus1to5.py](plus1to5.py) | Python for-loop practice | none |

---

## Assignments in detail

### Assignment 1: Blinking LED

Turns the LED on GPIO26 on and off every second. → [gpio_led_blink](gpio_led_blink/)

### Assignment 2: Toggle an LED with a switch

Press the tactile switch once to turn the LED on, and again to turn it off (alternate action). The switch uses a pull-up circuit and is detected with an interrupt. → [gpio_button_led_toggle](gpio_button_led_toggle/)

### Assignment 5: Automatic temperature/humidity logging

Measures temperature and humidity with a DHT11 every minute and appends `time, temperature, humidity` to `kadai5.csv`. → [ondo](ondo/)

```
2026-10-16 10:58:50, 25.1, 53.6
2026-10-16 10:59:50, 25.2, 52.1
```

### Assignment 6: Web-based temperature/humidity monitor

Reads the CSV from assignment 5 with a Python CGI script, draws a graph image with matplotlib and shows it in the browser.
The web server is `python3 -m http.server --cgi 8080` on the Raspberry Pi. → [ondo/web](ondo/web/)

![Assignment 6: web-based temperature/humidity monitor](ondo/docs/screenshot.png)

---

## Requirements

- Raspberry Pi (Raspberry Pi OS)
- Python 3 (assignment 6 uses `http.server --cgi`, which works up to Python 3.14 and is removed in 3.15)
- RPi.GPIO (included in Raspberry Pi OS)

Extra packages needed by some folders:

```bash
sudo apt install python3-spidev       # gpio_distance, kyori (also enable SPI)
sudo apt install python3-matplotlib   # assignment 6 (graphs)
```

## Usage

```bash
git clone https://github.com/masteren/raspberry-pi.git
cd raspberry-pi/ondo        # go to the folder you want to run
python3 kadai5.py           # run (Ctrl+C to stop)
```

See the README in each folder (Japanese) for wiring and run details.

## Folder structure

```
raspberry-pi/
├── gpio_led_blink/           [Assignment 1] blinking LED
├── gpio_button_led_toggle/   [Assignment 2] toggle an LED with a switch
├── gpio_distance/            practice: distance sensor
├── kyori/                    practice: distance sensor (copy)
├── ondo/                     DHT11 temperature/humidity sensor
│   ├── sample.py             practice: check sample
│   ├── kadai5.py             [Assignment 5] measure and log to CSV
│   ├── kadai5_1016.csv       [Assignment 5] submitted data (every minute)
│   ├── kadai5.csv            [Assignment 6] demo data for the graph
│   ├── dht11/                DHT11 library
│   ├── web/                  [Assignment 6] web monitor
│   │   ├── index.html
│   │   ├── style.css
│   │   ├── update.js
│   │   └── cgi-bin/graph.py
│   └── docs/screenshot.png   [Assignment 6] screenshot
└── plus1to5.py               practice: for loop
```
