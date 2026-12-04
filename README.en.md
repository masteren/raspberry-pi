# Raspberry Pi

[日本語](README.md) | **English** | [中文](README.zh-CN.md)

Class assignments and practice programs for GPIO and sensors on a Raspberry Pi.

| Assignment | Content | Folder | Parts |
|:---:|---|---|---|
| 1 | Blink an LED every second | [gpio_led_blink](gpio_led_blink/) | LED, resistor |
| 2 | Toggle an LED with a switch (interrupt) | [gpio_button_led_toggle](gpio_button_led_toggle/) | LED, tactile switch |
| 5 | Log temperature and humidity to CSV every minute | [ondo](ondo/) | DHT11 |
| 6 | Show the CSV as a graph in the browser (CGI + matplotlib) | [ondo/web](ondo/web/) | DHT11 |
| Practice | Distance sensor (SPI) | [gpio_distance](gpio_distance/) | GP2Y0A02, MCP3208 |

![Assignment 6](ondo/docs/screenshot.png)

## Usage

```bash
cd raspberry-pi/ondo
python3 kadai5.py
```

Assignment 6's `http.server --cgi` works up to Python 3.14 (removed in 3.15). See each folder's README (Japanese) for details.
