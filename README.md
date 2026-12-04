# Raspberry Pi

**日本語** | [English](README.en.md) | [中文](README.zh-CN.md)

Raspberry Pi で GPIO やセンサーを動かす授業の課題と練習用プログラム。

| 課題 | 内容 | フォルダ | 部品 |
|:---:|---|---|---|
| 1 | LED を 1 秒ごとに点滅 | [gpio_led_blink](gpio_led_blink/) | LED、抵抗 |
| 2 | スイッチで LED をオン／オフ（割り込み） | [gpio_button_led_toggle](gpio_button_led_toggle/) | LED、タクトスイッチ |
| 5 | 温度・湿度を 1 分ごとに CSV に記録 | [ondo](ondo/) | DHT11 |
| 6 | CSV をグラフにしてブラウザに表示（CGI + matplotlib） | [ondo/web](ondo/web/) | DHT11 |
| 練習 | 距離センサー（SPI） | [gpio_distance](gpio_distance/) | GP2Y0A02、MCP3208 |

![課題6 の画面](ondo/docs/screenshot.png)

## 使い方

```bash
cd raspberry-pi/ondo
python3 kadai5.py
```

課題6 の `http.server --cgi` は Python 3.14 まで（3.15 で削除）。詳細は各フォルダの README。
