# Raspberry Pi

[日本語](README.md) | [English](README.en.md) | **中文**

在 Raspberry Pi 上驱动 GPIO 和传感器的课程作业与练习程序。

## 作业一览

| 作业 | 科目代码 | 内容 | 文件夹 | 使用的元件 |
|:---:|---|---|---|---|
| 作业1 | IO19-01 | 用 GPIO 让 LED 每秒闪烁 | [gpio_led_blink](gpio_led_blink/) | LED、电阻 |
| 作业2 | IO19-02 | 用一个轻触开关切换 LED 开／关（交替式） | [gpio_button_led_toggle](gpio_button_led_toggle/) | LED、轻触开关 |
| 作业5 | IO28-05 | 每分钟测量温湿度并记录到 CSV | [ondo](ondo/#課題5温度湿度自動計測システム) | DHT11 |
| 作业6 | IO21-06 | 网页版温湿度监控系统（在浏览器里把 CSV 显示成图表） | [ondo/web](ondo/#課題6web版-温度湿度監視システム) | DHT11 |

## 练习・示例

| 文件夹 / 文件 | 内容 | 使用的元件 |
|---|---|---|
| [gpio_distance](gpio_distance/) | 用距离传感器显示距离 [cm]（SPI） | GP2Y0A02、MCP3208 |
| [kyori](kyori/) | 距离传感器的练习副本 | GP2Y0A02、MCP3208 |
| [ondo/sample.py](ondo/sample.py) | DHT11 运行确认（每 5 秒显示一次） | DHT11 |
| [plus1to5.py](plus1to5.py) | Python for 循环练习 | 无 |

---

## 各作业介绍

### 作业1：LED 闪烁

让接在 GPIO26 上的 LED 每秒亮灭一次。→ [gpio_led_blink](gpio_led_blink/)

### 作业2：用开关切换 LED

按一下轻触开关 LED 亮，再按一下熄灭（交替式）。开关用上拉电路连接，通过中断检测。→ [gpio_button_led_toggle](gpio_button_led_toggle/)

### 作业5：温湿度自动测量系统

用 DHT11 每分钟测量一次温度和湿度，以 `时间, 温度, 湿度` 的格式追加到 `kadai5.csv`。→ [ondo](ondo/)

```
2026-10-16 10:58:50, 25.1, 53.6
2026-10-16 10:59:50, 25.2, 52.1
```

### 作业6：网页版温湿度监控系统

用 Python 的 CGI 读取作业5的 CSV，用 matplotlib 生成图表图片并显示在浏览器中。
Web 服务器是 Raspberry Pi 上的 `python3 -m http.server --cgi 8080`。→ [ondo/web](ondo/web/)

![作业6 网页版温湿度监控系统的画面](ondo/docs/screenshot.png)

---

## 运行环境

- Raspberry Pi（Raspberry Pi OS）
- Python 3（作业6 使用的 `http.server --cgi` 只能用到 Python 3.14，3.15 中已移除）
- RPi.GPIO（Raspberry Pi OS 自带）

部分文件夹额外需要：

```bash
sudo apt install python3-spidev       # gpio_distance, kyori（还要启用 SPI）
sudo apt install python3-matplotlib   # 作业6（生成图表）
```

## 使用方法

```bash
git clone https://github.com/masteren/raspberry-pi.git
cd raspberry-pi/ondo        # 进入要运行的文件夹
python3 kadai5.py           # 运行（Ctrl+C 结束）
```

接线和运行方法的细节请看各文件夹的 README（日文）。

## 文件夹结构

```
raspberry-pi/
├── gpio_led_blink/           【作业1】LED 闪烁
├── gpio_button_led_toggle/   【作业2】用开关切换 LED
├── gpio_distance/            练习：距离传感器
├── kyori/                    练习：距离传感器（副本）
├── ondo/                     温湿度传感器 DHT11
│   ├── sample.py             练习：运行确认用示例
│   ├── kadai5.py             【作业5】测量并记录到 CSV
│   ├── kadai5_1016.csv       【作业5】提交的测量数据（每分钟）
│   ├── kadai5.csv            【作业6】用于图表的演示数据
│   ├── dht11/                DHT11 库
│   ├── web/                  【作业6】网页版监控系统
│   │   ├── index.html
│   │   ├── style.css
│   │   ├── update.js
│   │   └── cgi-bin/graph.py
│   └── docs/screenshot.png   【作业6】画面截图
└── plus1to5.py               练习：for 循环
```
