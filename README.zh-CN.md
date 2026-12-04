# Raspberry Pi

[日本語](README.md) | [English](README.en.md) | **中文**

在 Raspberry Pi 上驱动 GPIO 和传感器的课程作业与练习程序。

| 作业 | 内容 | 文件夹 | 元件 |
|:---:|---|---|---|
| 1 | LED 每秒闪烁 | [gpio_led_blink](gpio_led_blink/) | LED、电阻 |
| 2 | 用开关切换 LED（中断） | [gpio_button_led_toggle](gpio_button_led_toggle/) | LED、轻触开关 |
| 5 | 每分钟把温湿度记录到 CSV | [ondo](ondo/) | DHT11 |
| 6 | 把 CSV 画成图表显示在浏览器（CGI + matplotlib） | [ondo/web](ondo/web/) | DHT11 |
| 练习 | 距离传感器（SPI） | [gpio_distance](gpio_distance/) | GP2Y0A02、MCP3208 |

![作业6 画面](ondo/docs/screenshot.png)

## 使用方法

```bash
cd raspberry-pi/ondo
python3 kadai5.py
```

作业6 的 `http.server --cgi` 只能用到 Python 3.14（3.15 已移除）。细节见各文件夹的 README（日文）。
