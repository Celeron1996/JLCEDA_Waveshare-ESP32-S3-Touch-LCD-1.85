# Waveshare ESP32-S3-Touch-LCD-1.85 原理图

嘉立创EDA专业版（LCEDA Pro）重建的 **Waveshare ESP32-S3-Touch-LCD-1.85** 原理图工程。

## 打开方式

用嘉立创EDA专业版打开：

```
Waveshare-ESP32-S3-Touch-LCD-1.85-SCH.eprj3
```

## 图页

| 图页 | 内容 |
| --- | --- |
| `POWER` | USB-C、ETA6098 充电、电池切换/锁存、3.3V LDO、电量 ADC、指示灯 |
| `ESP32` | ESP32-S3R8 主控、Flash/PSRAM、去耦、复位/BOOT |
| `DISPLAY_SD` | ST77916 QSPI 屏、CST816S 触摸、TF 卡、背光 |
| `SENSORS_IO` | TCA9554、QMI8658A、PCF85063ATL、RTC 晶振/电池 |
| `AUDIO` | PCM5101 I2S DAC、APA2068 功放、ICS-43434 麦克风 |
| `CONNECTORS` | I2C/UART 排针、U.FL/天线焊盘、测试点 |

## 引脚依据

- 官方 ESP-IDF 示例：`ESP32-S3-Touch-LCD-1.85-Test`
- 官方原理图：`ESP32-S3-Touch-LCD-1.85_V2.1.pdf`

关键修正：J4 FPC 的 QSPI 脚为 **25~30**（25=SDA3 … 30=SCK），触摸脚为 **34~38**；不是 26~31 / 35~39。

## 配套固件

固件工程与引脚表：

- https://github.com/Celeron1996/ds-balance
- `hardware/schematic/pin_map.md`

## 说明

本工程是功能级重建，尚未打样验证。电源局部无源网络、天线 π 型匹配、APA2068 音量分压等仍需按实物/PDF 复核；详见固件仓库的 `pin_map.md`。
