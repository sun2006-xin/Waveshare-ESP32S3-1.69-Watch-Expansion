# 微雪 ESP32-S3-Touch-LCD-1.69 智能手表全单面 4 层拓展板 (V2.0)

> **本开源硬件项目为 [微雪（Waveshare）ESP32-S3-Touch-LCD-1.69](https://docs.waveshare.net/ESP32-S3-LCD-1.69/) 智能手表开发板的专用拓展电路板（Expansion Board V2.0）**。
> 全程使用 **嘉立创 EDA 专业版（EasyEDA Pro V3）原生绘制**，完整支持 **嘉立创每月免费 4 层 PCB 打板券**，全单面顶层贴片（底层 0 元器件全平贴合主控板），国产低价 BOM 方案，开箱即可打板复刻。
>
> *An open-source, 100% single-sided 4-layer smartwatch expansion board natively designed in **EasyEDA Pro V3** specifically for the **Waveshare `ESP32-S3-Touch-LCD-1.69` V2.1** development board.*

---

## 预览效果 | Visual Showcase

### 3D 装配渲染图（顶层贴腕面，100% 单面贴片）
![3D Top Render](docs/images/pcb_3d_top.png)

### 4 层 PCB 走线、圆弧泪滴、全过孔盖油与四层 Wi-Fi 天线净空
| 顶层走线与泪滴 (L1 Top) | 底层全平防反接丝印 (L4 Bottom, 0 器件) |
| :---: | :---: |
| ![Top Layer](docs/images/pcb_top_layer.png) | ![Bottom Layer](docs/images/pcb_bottom_layer.png) |

| L2 完整参考地平面 (Inner1_GND) | L3 电源干线与信号总线 (Inner2_PWR_SIG) |
| :---: | :---: |
| ![Inner1 GND](docs/images/pcb_inner1_gnd.png) | ![Inner2 PWR SIG](docs/images/pcb_inner2_pwr_sig.png) |

### 局部放大（U1 居中贴腕 + U9 QFN 棋盘扇出 + U2 对称 I2S 过孔 + 100% 圆弧泪滴）
![Closeup Teardrops](docs/images/pcb_closeup_teardrops.png)

### 中文原理图总览（点击查看高清矢量 PDF：[智能手表拓展板_V2.0_中文原理图.pdf](智能手表拓展板_V2.0_中文原理图.pdf)）
![Chinese Schematic](docs/images/sch_v2_chinese.png)

---

## 核心硬件特性 | Key Features

本拓展板严格复用微雪 `ESP32-S3-Touch-LCD-1.69` 左侧原生 **11-Pin（2.15mm 间距）** 排针接口（无需飞线改板），在 **37.12 × 29.83 mm（R3.5 圆角）** 空间内实现旗舰智能手表级拓展：

1. **100% 全单面顶层贴片（Bottom = 0 器件）**
   - 76 颗元器件全部集中于顶层（贴腕面），底层 100% 全平无件 + 对称抗翘曲完整 GND 屏蔽面，可直接与微雪主控板背面极薄堆叠，同时大幅降低 SMT / 加热台焊接成本。
2. **严格居中贴腕健康传感区**
   - **心率/血氧传感器 `U1 (MAX30102)`** 精确锁定在板框几何中心 **`(18.560, 14.915 mm)`**，配独立 `1.8V` 低噪声 LDO（`ME6211C18M5G`）与屏蔽过孔围栏。
   - **高精度皮肤体温传感器 `U6 (TMP102)`** 紧贴其正下方 **`(18.560, 9.600 mm)`**，与功放 `U2` 保持 `> 15.4 mm` 热隔离距离。
3. **双源理想 OR-ing 防反灌电源架构（攻克主控 LDO 供电瓶颈）**
   - 仅利用 11-Pin 原生 `5V` 与 `3V3`：插 USB 调试/充电时，由 `D1 (B5819W)` 经 `5V` 直供大电流执行器总线 `PWR_ACT`，同时 `Q1 (AO3401A)` 栅极拉高自动关断，**对微雪主控 3.3V LDO 零负担**；拔掉 USB 电池供电时，`R14 (100k)` 拉低栅极使 `Q1` 导通（`Rds(on) ≈ 60mΩ` 几乎零压降），配合 **4×47µF 0805（总计 188µF，高度仅 1.25mm）** 低 ESR 储能电容阵吸收功放与马达瞬态峰值电流。
   - 模拟传感器电源 `3V3_ANA` 经 `FB2 (100Ω@100MHz)` 磁珠 + `47µF` 独立隔离。
4. **全双工 I2S 音频外放 + MEMS 数字麦克风**
   - **功放 `U2 (NS4168)`**：国产 2.5W 免滤波 D 类 I2S 功放，直驱 8Ω 1W 贴片喇叭（支持语音播报/闹钟/AI 对话）。
   - **数字麦克风 `U3 (MSM261S4030H0R)`**：国产高信噪比 I2S MEMS 麦克风，与功放共享 `WS`/`BCLK` 实现全双工同时收放。
5. **9 轴空间导航 + 气压高度 + 线性马达 + 双界面 NFC + 旋转表冠 + 可关断 GPS**
   - **三轴地磁计 `U4 (QMC5883P)`**：放置于右下角安静区（远离功放与马达 `> 20 mm`），与主控板 `QMI8658C` 组成完整 9 轴姿态航向。
   - **气压/海拔计 `U5 (SPA06-003)`**：歌尔国产高精度气压计，支持爬楼/登山海拔监测。
   - **线性马达驱动 `U8 (DRV2605L)`**：支持 LRA 线性马达与 ERM 马达，内置 123 种旗舰触觉波形库。
   - **双界面 NFC `U10 (NT3H2111)`**：预留外接 2-Pin FPC NFC 线圈焊盘 `J4`，支持手机一碰配网/门禁/电子名片。
   - **16 路 IO 扩展中枢 `U9 (XL9555)`**：释放所有使能与中断脚，自带硬件 RC 消抖驱动 **旋转表冠编码器（`J3`）**。
   - **零待机功耗 GPS 接口（`J2` + `Q2 AO3401A`）**：通过 `XL9555 P02 (GPS_EN_N)` 高边开关彻底切断外部 GPS 模组待机电流，复用 UART0 (`GPIO43/44` 串 `1k` 隔离电阻不干扰串口下载)。
6. **旗舰级 4 层 DFM 与射频防护**
   - **右上角 Wi-Fi/BLE 天线四层全净空区**（`X: 30.72~37.12mm, Y: 12.20~29.83mm`）：4 层均严格禁铜、禁线、禁孔、禁件，完全对齐微雪主控板右上角陶瓷天线。
   - **全板 169 个过孔 100% ≥ `0.30 mm (12 mil)` 钻孔、100% 阻焊盖油（Tented Vias）**（164 个 `12/24 mil` + 5 个 `12/22 mil`），杜绝手焊/加热台高温脱孔掉皮风险。
   - **100% 全板圆弧泪滴（焊盘 + 过孔 + 走线 + T 形连接）**，嘉立创 EDA 严格 DRC **0 错误 0 警告**。

---

## 10 路 I2C 总线零冲突地址分配表 | Zero-Collision I2C Map

所有设备挂载在微雪主控板 `GPIO10 (I2C_SCL)` 与 `GPIO11 (I2C_SDA)` 上（主控板已内置上拉电阻，拓展板预留 `R10/R11` 默认不焊 DNP）：

| 7-bit 地址 | 归属 | 位号 | 芯片型号 | 功能 |
| :---: | :---: | :---: | :--- | :--- |
| `0x15` | 微雪主控板 | — | CST816T | 1.69" 电容触控芯片 |
| `0x51` | 微雪主控板 | — | PCF85063 | RTC 实时时钟 |
| `0x6B` | 微雪主控板 | — | QMI8658C | 6 轴加速度计 + 陀螺仪 IMU |
| **`0x20`** | **拓展板** | **`U9`** | **XL9555QF24** | **16 路 I2C IO 扩展中枢** |
| **`0x2C`** | **拓展板** | **`U4`** | **QMC5883P** | **三轴电子罗盘 / 地磁传感器** |
| **`0x48`** | **拓展板** | **`U6`** | **TMP102AIDRLR** | **高精度贴腕皮肤温度传感器** |
| **`0x55`** | **拓展板** | **`U10`** | **NT3H2111W0FHKH** | **NFC 双界面标签 / 透传芯片** |
| **`0x57`** | **拓展板** | **`U1`** | **MAX30102EFD+T** | **居中贴腕心率 / 血氧 PPG 传感器** |
| **`0x5A`** | **拓展板** | **`U8`** | **DRV2605LDGSR** | **LRA / ERM 线性马达触觉驱动** |
| **`0x77`** | **拓展板** | **`U5`** | **SPA06-003** | **高精度气压计 / 海拔计** |

### 11-Pin 主控接口与 XL9555 端口映射

- **微雪 11-Pin 对接排针 (`J1`, 2.15mm 间距)**：`1: GPIO18 (I2S_WS)` · `2: GPIO17 (I2S_BCLK)` · `3: GPIO3 (I2S_DIN 麦克风)` · `4: GPIO2 (I2S_DOUT 功放)` · `5: GPIO10 (I2C_SCL)` · `6: GPIO11 (I2C_SDA)` · `7: U0TXD (GPS_RXD 经 1k)` · `8: U0RXD (GPS_TXD 经 1k)` · `9: 3V3` · `10: GND` · `11: 5V (VBUS)`
- **XL9555 (`0x20`) 端口分配**：`P00: PA_CTRL`（功放使能，高有效） · `P01: HAPTIC_EN`（马达使能，高有效） · `P02: GPS_EN_N`（GPS 高边电源开关，**低有效**） · `P03~P05: ENC_A / ENC_B / ENC_SW`（旋转表冠 + 按键，带 10k+10nF 硬件消抖） · `P06: PPG_INT`（心率中断） · `P07: NFC_FD`（NFC 场强检测中断）

---

## 目录结构 | Repository Structure

```text
.
├── README.md                                        # 项目说明（本文档）
├── LICENSE                                          # CERN-OHL-P v2 / MIT 开源协议
├── 智能手表拓展板_V2.0_中文原理图.pdf                 # 嘉立创EDA原生矢量中文原理图 PDF
├── 1_嘉立创免费4层打板制造文件/
│   ├── Waveshare_ESP32S3_Watch_Exp_V2_Gerber.zip    # 4层板 Gerber（支持嘉立创免费4层券！）
│   ├── Waveshare_ESP32S3_Watch_Exp_V2_BOM.xlsx      # 嘉立创EDA原生立创商城 BOM（Excel）
│   ├── Waveshare_ESP32S3_Watch_Exp_V2_BOM.csv       # BOM 清单（CSV）
│   ├── Waveshare_ESP32S3_Watch_Exp_V2_CPL.csv       # SMT 贴片坐标文件
│   └── Waveshare_ESP32S3_Watch_Exp_V2_3D.step       # 3D STEP 装配体模型（用于画表壳）
├── 2_嘉立创EDA专业版原生工程/
│   └── Waveshare_ESP32S3_Watch_Exp_V2.eprj2         # 嘉立创EDA专业版 V3 原生工程文件
├── 3_文档与国产BOM清单/
│   ├── 01_V2.0硬件架构与工程设计规格书.md
│   ├── 02_V2.0国产低价替代BOM清单.csv
│   └── 03_嘉立创免费4层打板与焊接测试指南.md
└── docs/images/                                     # 原理图、4层 PCB 与 3D 渲染预览图
```

---

## 嘉立创免费 4 层打板指引 | JLCPCB Free 4-Layer Ordering

本项目全程在 **嘉立创 EDA 专业版 V3** 原生创建并导出制造文件，**直接满足嘉立创每月免费 4 层沉金/喷锡打板券条件**（板框 `37.12 × 29.83 mm < 50 × 50 mm`，4 层沉金亦可免费！）：

1. 登录 **嘉立创下单助手** 或官网，领取本月 **EDA 专属 4 层免费打板券**。
2. 直接上传 [`1_嘉立创免费4层打板制造文件/Waveshare_ESP32S3_Watch_Exp_V2_Gerber.zip`](1_嘉立创免费4层打板制造文件/Waveshare_ESP32S3_Watch_Exp_V2_Gerber.zip)（或在嘉立创 EDA 专业版打开 [`Waveshare_ESP32S3_Watch_Exp_V2.eprj2`](2_嘉立创EDA专业版原生工程/Waveshare_ESP32S3_Watch_Exp_V2.eprj2) 点击一键 PCB 下单）。
3. 推荐制版参数：**4 层板** · 板厚 **1.0 mm**（或 1.2 mm，推荐 1.0 mm 减小整表厚度） · 表面工艺 **沉金（ENIG，单面贴片焊接 QFN/LGA 极其友好，4 层免费券内支持！）** · 过孔处理 **过孔盖油（默认）** · 阻焊颜色 **沉金黑油或哑光蓝（与微雪主控一致）**。
4. 完整元器件立创编号清单与焊接测试步骤详见 [`3_文档与国产BOM清单/02_V2.0国产低价替代BOM清单.csv`](3_文档与国产BOM清单/02_V2.0国产低价替代BOM清单.csv) 与 [`3_文档与国产BOM清单/03_嘉立创免费4层打板与焊接测试指南.md`](3_文档与国产BOM清单/03_嘉立创免费4层打板与焊接测试指南.md)。

---

## 致谢与声明 | Attribution & License

- **适配开发板**：微雪电子 [Waveshare ESP32-S3-Touch-LCD-1.69](https://docs.waveshare.net/ESP32-S3-LCD-1.69/)（V2.1）。本项目为社区第三方开源硬件拓展板，非微雪官方出品。
- **开源协议**：硬件设计文件采用 **CERN-OHL-P v2**，文档与脚本采用 **MIT License**，欢迎个人学习、复刻与二次开发。
