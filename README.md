# BL616CL Demo Board (`Ai-M64P-32S`)

基于安信可 **`Ai-M64P-32S`**（BL616CL，4MB Flash + 4MB PSRAM）设计的紧凑型 **4 层** 评估与开发板（`72.0 × 50.0 mm`，`V1.0`），集成 **10/100M RMII 以太网**、**双 USB Type-C**（自动下载串口 + 原生 USB 2.0）与 **4-bit SDH MicroSD/TF 卡座**。

使用 **KiCad 10.0** 设计，仓库内已自包含全部自定义符号库、封装库及 3D 模型（均通过 `${KIPRJMOD}` 相对路径引用）。

<p align="center">
  <img src="docs/render_hero.png" alt="BL616CL Demo Board Hero Render" width="100%">
</p>

## 3D 效果图

| 正面视图（Top） | 背面视图（Bottom） |
| :---: | :---: |
| ![Top View](docs/render_top.png) | ![Bottom View](docs/render_bottom.png) |

<p align="center">
  <img src="docs/render_iso_right.png" alt="BL616CL Demo Board RJ45 Side View" width="90%">
</p>

---

## 硬件特性

| 模块 | 主要器件 / 位号 | 说明 |
|---|---|---|
| **主控模组** | `U1` — Ai-Thinker `Ai-M64P-32S` | BL616CL（4MB Flash + 4MB PSRAM）；顶部 PCB 预留 `20.0 × 8.0 mm` U 型天线镂空槽及 4 层全净空区 |
| **有线以太网** | `U3` — Microchip `LAN8720A`（QFN-24）<br>`X1` — 25MHz 无源晶振（3225-4P，18pF）<br>`T1` — SOP-16 百兆网络变压器<br>`J3` — 下沉式带灯 RJ45（`FG-RJ-050-2`） | 10/100Base-TX RMII 接口；内部 1.2V LDO 使能（`REGOFF=0`），`nINTSEL=0` 工作于 **50MHz REF_CLK Out 模式**；含 Bob-Smith 端接（`4×75Ω` + `2×1nF/2kV`）、`1MΩ` 1206 泄放电阻与 `SG1`（`0.3 mm` 沉金放电尖端） |
| **USB 转串口** | `J1` — `TYPE-C-31-M-12`<br>`U4` — WCH `CH340C`（SOP-16） | 内置晶振，3.3V 供电；接 `UART0`，`DTR#`/`RTS#` 经 `1kΩ`（`R28`/`R29`）直连 `BOOT`/`EN` 支持串口自动下载 |
| **原生 USB** | `J2` — `TYPE-C-31-M-12` | 直连 BL616CL 原生 USB 2.0（`IO32`/`IO33`）；`J1`/`J2` 均配备独立 `5.1kΩ` CC1/CC2 下拉（支持 C-to-C 线缆 5V 取电） |
| **电源管理** | `U2` — Richtek `RT8059GJ5`（TSOT23-5）<br>`D1`/`D2` — `SS34`（SMA）<br>`FB1` — TDK `600Ω@100MHz 1A`（0603） | 双路 USB-C 经 `SS34` OR-ing 防倒灌供电；1.5MHz/1A 同步降压 Buck 输出约 `3.33V`（`R1=100kΩ 1%`、`R2=22kΩ 1%`、`L1=2.2µH`、`2×22µF 0805`）；`+3V3_ETH` 经磁珠 `FB1` 独立隔离滤波 |
| **TF 卡座** | `J4` — 9-Pin 自弹式 MicroSD 卡座 | 4-bit SDH 总线 + 机械插卡检测 `TF_CD`（插卡拉低至 GND，全部信号线均带 `10kΩ` 上拉） |
| **按键与指示灯** | `SW1`（RST）、`SW2`（BOOT）<br>`D3`（3V3 绿）、`D4`（USR 蓝） | `RST` 低电平复位（`C7=1µF`）；`BOOT` 按下经 `1kΩ` 上拉至 `+3V3`（常态 `10kΩ` 下拉）；`D3` 电源常亮（`1kΩ`），`D4` 由 `IO22` 高电平驱动（`330Ω`）；`J3` 集成绿/黄状态灯（`330Ω`） |

---

## 模组引脚分配（`U1: Ai-M64P-32S`）

| 模组引脚 | GPIO / 名称 | 连接网络 | 功能说明 |
| :---: | :---: | --- | --- |
| `1` | `GND` | `GND` | 系统地 |
| `2` | `VCC_3V3` | `+3V3` | 3.3V 主电源输入 |
| `3` | `EN` | `/MCU_EN` | 使能 / 复位（`SW1` 拉低、`CH340C RTS#` 经 `R29=1kΩ`） |
| `10` | `IO16` | `/TF_CD` | TF 卡检测（插卡短接 GND，低有效） |
| `17` | `IO22` | `D4`（USR） | 蓝色用户 LED（高电平点亮） |
| `18` | `IO9` | `/SDH_CLK` | SDH 时钟 |
| `19` | `IO8` | `/SDH_CMD` | SDH 命令 |
| `20` | `IO10` | `/SDH_DAT0` | SDH 数据 0 |
| `21` | `IO7` | `/SDH_DAT3` | SDH 数据 3 |
| `22` | `IO11` | `/SDH_DAT1` | SDH 数据 1 |
| `23` | `IO6` | `/SDH_DAT2` | SDH 数据 2 |
| `24` | `IO32` | `/MCU_USB_DP` | 原生 USB `D+`（`J2`） |
| `25` | `IO33` | `/MCU_USB_DM` | 原生 USB `D-`（`J2`） |
| `27` | `IO36` | `/MCU_BOOT` | 启动模式（`SW2` 按下拉高、`CH340C DTR#` 经 `R28=1kΩ`） |
| `28` | `IO23` | `/M_RMII_MDIO` | 以太网 SMI 数据（`R8=1.5kΩ` 上拉） |
| `29` | `IO24` | `/M_RMII_MDC` | 以太网 SMI 时钟 |
| `30` | `IO25` | `/M_RMII_TX_EN` | RMII 发送使能 |
| `31` | `IO26` | `/M_RMII_TXD1` | RMII 发送数据 1 |
| `32` | `IO27` | `/M_RMII_TXD0` | RMII 发送数据 0 |
| `33` | `IO28` | `/M_RMII_REF_CLK` | 50MHz RMII 参考时钟输入（来自 `LAN8720A REFCLKO` 经 `R7=33Ω`） |
| `34` | `IO29` | `/M_RMII_RXD1` | RMII 接收数据 1 |
| `35` | `IO30` | `/M_RMII_RXD0` | RMII 接收数据 0 |
| `36` | `IO35` | `/UART0_RX` | 串口接收（`CH340C`） |
| `37` | `IO34` | `/UART0_TX` | 串口发送（`CH340C`） |
| `38` | `IO31` | `/M_RMII_RX_DV` | RMII 接收数据有效 |
| `39` | `IO1` | `/M_PHY_nRST` | `LAN8720A` 硬件复位（低有效，`R9=10kΩ` 上拉） |

---

## PCB 叠层与制板参数

- **外形尺寸**：`72.0 × 50.0 mm`（4 个 M2 固定孔 `H1~H4`，孔径 `Ø2.2 mm`，孔距 `65.0 × 35.0 mm`）
- **层数 / 板厚 / 工艺**：4 层 FR4、`1.6 mm`、**沉金（ENIG）**、绿油白字、过孔盖油（建议选树脂塞孔 + 电镀填平，以配合 `U3` QFN-24 盘中热过孔）
- **推荐叠层（华秋 4 层 1.6mm 7628 标准叠层）**：
  - `L1 (F.Cu)`：`1 oz` 顶层信号与器件面
  - `L2 (In1.Cu)`：`0.5 oz` 完整 `GND` 参考地平面
  - `L3 (In2.Cu)`：`0.5 oz` `+3V3` 电源平面
  - `L4 (B.Cu)`：`1 oz` 底层信号与铺铜
- **差分阻抗与等长**：
  - USB 差分（`90Ω`，`B.Cu`）：`W = 0.22 mm / S = 0.16 mm`（`MCU_USB` 差值 `~0.004 mm`，`USB_UART` 差值 `~0.07 mm`）
  - 以太网差分（`100Ω`，`F.Cu`）：`W = 0.19 mm / S = 0.20 mm`
- **最小加工能力**：最小过孔钻径 `0.30 mm` / 最小线宽 `0.16 mm` / 最小净距 `0.127 mm`

---

## 目录结构

```text
.
├── bl616cl-demo-board.kicad_pro       # KiCad 10 工程文件
├── bl616cl-demo-board.kicad_sch       # 顶层原理图
├── Power.kicad_sch                    # 电源子图（双 USB OR-ing + RT8059）
├── BL616CL_Module.kicad_sch           # Ai-M64P-32S 模组、按键与 LED 子图
├── Ethernet_RMII.kicad_sch            # LAN8720A + 网络变压器 + RJ45 子图
├── USB_UART.kicad_sch                 # 双 Type-C + CH340C 自动下载子图
├── TF_Card.kicad_sch                  # 4-bit SDH TF 卡座子图
├── bl616cl-demo-board.kicad_pcb       # 4 层 PCB 文件
├── bl616cl-demo-board_sch.kicad_wks   # 原理图图框模板
├── bl616cl-demo-board_pcb.kicad_wks   # PCB 图框模板
├── bl616cl-demo-board.kicad_sym       # 自定义符号库
├── bl616cl-demo-board.pretty/         # 自定义封装库
├── 3dmodels/                          # 自定义 3D 模型（STEP / WRL）
├── fp-lib-table / sym-lib-table       # 项目级库表（${KIPRJMOD} 相对路径）
├── docs/                              # 3D 渲染效果图
└── fabrication/huaqiu/                # 华秋 7628 生产文件（Gerber / BOM / CPL / 下单说明）
```

---

## 打样与贴片记录

| 版本 | 日期 | 厂家 | 订单编号 | 备注 |
| :---: | :---: | :---: | --- | --- |
| `V1.0` | `2026-12-15` | 华秋电路（HQPCB） | PCB：`3922391`<br>SMT+BOM：`BA12612150904` | 4 层 1.6mm 7628 沉金绿油；`U1`（模组）与 `J3`（下沉式 RJ45）设为不贴，回板自焊；详细工艺参数见 [华秋7628工艺与下单说明.txt](fabrication/huaqiu/华秋7628工艺与下单说明.txt) |

**V1.0 实际贴片已核验替代料号（相对原始 BOM）：**
- `J4`（TF 卡座）：汉博 `TF-015`（替代惠灵 `TFW1X-9P`，焊盘与定位孔 100% 兼容）
- `T1`（网络变压器）：华升微 `HSW-H1216S`（替代 `HST-0032SXCR`，引脚定义与封装 100% 兼容）
- `L1`（2.2µH 电感）：奇力新 `MHCD201610A-2R2M-A8S`（`Isat=2.0A / Irms=1.3A / 170mΩ`）
- `SW1`/`SW2`（轻触开关）：讯普 `TS-1088-AR02526`（2 脚 `3×4mm`，高度 `2.5mm`）
- `X1`（25MHz 晶振）：扬兴 `YSX321SL` 系列 **无源** `3225-4P`（注：务必选用无源 `18pF/20pF` 款以匹配 `C9`/`C12 = 27pF`）

> 华秋后台最终选型导出的 BOM 表格待后续补充归档至 `fabrication/huaqiu/`。
