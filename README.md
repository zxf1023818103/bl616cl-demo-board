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

| 前侧（TF / 双 Type-C） | 右侧（下沉式 RJ45） |
| :---: | :---: |
| ![Front View](docs/render_front.png) | ![Right View](docs/render_right.png) |
| **左侧（模组 / 按键）** | **后侧（天线镂空槽）** |
| ![Left View](docs/render_left.png) | ![Back View](docs/render_back.png) |

> *注：以上 8 张效果图由 **Blender 5.3 Cycles（AgX 色彩管理）** 物理路径追踪渲染；全板 76 颗器件均已按实单规格书与高清实拍图校色并写入 `3dmodels/`（23 个 `.wrl` + 6 个同步 `COLOUR_RGB` 的自定义 `.step`）：载板绿油 + 有铅喷锡（`HAL SnPb`，无沉金）；`U1` 洋白铜屏蔽盖 + 黑色模组 PCB + 镀金 IPEX/邮票孔；`J1`/`J2` Type-C 为 201 不锈钢镀镍 50µ" 外壳 + C2680（H65）镍底镀金 0.5µ" 端子；`J3` 富港 `FG-RJ-050-2` 为黄铜镀镍锡外壳 + 磷铜镀金触点 + 左黄/右绿未点亮半透 LED；`J4` 汉博 `TF-015` 为不锈钢外壳 + 黑色 LCP；`SW1`/`SW2` 讯普 `TS-1088-AR` 为 SUS 镀镍盖板 + 黑色 LCP 按钮/基座 + 黄铜镀银端子；`D3`/`D4` 为水清透明胶体 LED；`X1`/`L1`/`FB1`/MLCC/电阻/IC 均按介质与表面镀层独立建模；`T1`/`U2`/`U3`/`U4`/`D1`/`D2`/`X1`/`R21` 顶面丝印/镭雕均按实单规格书与立创高清实拍图按 1 脚/阴极朝向补齐（周期/批次号为按规格书格式填入的示意码）；已补充全板 274 处 SMD 凹面回流焊点与 44 处通孔焊点、`H1~H4`/`SG1` 等空焊盘不平整凝固喷锡波纹、`D3`/`D4`/`J3` 低过曝透明 LED 内部 PN 结晶圆与金丝键合线，并移除 `J3` 网口背面 `LCEDA` 水印。*

### 通电 LED 全亮效果（暗棚）

<p align="center">
  <img src="docs/render_lit_iso_right.png" alt="BL616CL Demo Board All LEDs Lit" width="100%">
</p>

| 前左斜视（`D4` 宝蓝 / `D3` 翠绿） | 正面俯视（Top） |
| :---: | :---: |
| ![Lit Hero](docs/render_lit_hero.png) | ![Lit Top](docs/render_lit_top.png) |

<p align="center">
  <img src="docs/render_lit_right.png" alt="RJ45 Status LEDs Lit (Left Yellow / Right Green)" width="90%">
</p>

---

## 硬件特性

| 模块 | 主要器件 / 位号 | 说明 |
|---|---|---|
| **主控模组** | `U1` — Ai-Thinker `Ai-M64P-32S` | BL616CL（4MB Flash + 4MB PSRAM）；顶部 PCB 预留 `20.0 × 8.0 mm` U 型天线镂空槽及 4 层全净空区 |
| **有线以太网** | `U3` — Microchip `LAN8720A`（QFN-24）<br>`X1` — 25MHz 无源晶振（3225-4P，18pF）<br>`T1` — SOP-16 百兆网络变压器<br>`J3` — 下沉式带灯 RJ45（`FG-RJ-050-2`） | 10/100Base-TX RMII 接口；内部 1.2V LDO 使能（`REGOFF=0`），`nINTSEL=0` 工作于 **50MHz REF_CLK Out 模式**；含 Bob-Smith 端接（`4×75Ω` + `2×1nF/2kV`）、`1MΩ` 1206 泄放电阻与 `SG1`（`0.3 mm` 放电尖端） |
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

## PCB 叠层与设计参数

- **外形尺寸**：`72.0 × 50.0 mm`（4 个 M2 固定孔 `H1~H4`，孔径 `Ø2.2 mm`，孔距 `65.0 × 35.0 mm`）
- **叠层结构（华秋 `04161H05-7628`，4 层 `1.6 mm` FR-4）**：
  - `L1 (F.Cu)`：`1 oz` 顶层信号与器件面
  - `L2 (In1.Cu)`：`0.5 oz` 完整 `GND` 参考地平面
  - `L3 (In2.Cu)`：`0.5 oz` `+3V3` 电源平面
  - `L4 (B.Cu)`：`1 oz` 底层信号与铺铜
- **差分阻抗与等长**：
  - USB 差分（`90Ω`，`B.Cu`）：`W = 0.22 mm / S = 0.16 mm`（`MCU_USB` 差值 `~0.004 mm`，`USB_UART` 差值 `~0.07 mm`）
  - 以太网差分（`100Ω`，`F.Cu`）：`W = 0.19 mm / S = 0.20 mm`
- **加工能力**：最小过孔钻径 `0.30 mm` / 最小线宽线距 `5.0 / 5.0 mil`（`0.127 mm`）
- **表面工艺**：工程默认 **有铅喷锡（`HAL SnPb`）**（与 `V1.0` 实单一致）；如后续追求更高平整度与长期防氧化（`U3` QFN-24 盘中热过孔及 `SG1` 裸铜放电尖端），可选 **沉金（ENIG）+ 盘中孔（树脂塞孔电镀填平）**

---

## 目录结构

```text
.
├── bl616cl-demo-board.kicad_pro                               # KiCad 10 工程文件
├── bl616cl-demo-board.kicad_sch                               # 顶层原理图
├── Power.kicad_sch                                            # 电源子图（双 USB OR-ing + RT8059）
├── BL616CL_Module.kicad_sch                                   # Ai-M64P-32S 模组、按键与 LED 子图
├── Ethernet_RMII.kicad_sch                                    # LAN8720A + 网络变压器 + RJ45 子图
├── USB_UART.kicad_sch                                         # 双 Type-C + CH340C 自动下载子图
├── TF_Card.kicad_sch                                          # 4-bit SDH TF 卡座子图
├── bl616cl-demo-board.kicad_pcb                               # 4 层 PCB 文件
├── bl616cl-demo-board_sch.kicad_wks                           # 原理图图框模板
├── bl616cl-demo-board_pcb.kicad_wks                           # PCB 图框模板
├── bl616cl-demo-board.kicad_sym                               # 自定义符号库
├── bl616cl-demo-board.pretty/                                 # 自定义封装库
├── 3dmodels/                                                  # 3D 模型（6 颗自定义 STEP/WRL + smd/ 17 颗规格书校色 WRL）
├── fp-lib-table / sym-lib-table                               # 项目级库表（${KIPRJMOD} 相对路径）
├── docs/                                                      # 3D 渲染效果图（主视 / 正反 / 斜视 / 四向侧面）
└── fabrication/huaqiu/
    ├── bl616cl-demo-board_Huaqiu_7628_Gerber.zip              # Gerber + PTH/NPTH 钻孔
    ├── Huaqiu_SMT_BOM.{xlsx,csv}                              # 原始导出参考 BOM（35 种 / 76 颗）
    ├── Huaqiu_SMT_BOM_Selected_BA12612150904.xlsx             # 华秋后台最终选型归档 BOM（实单）
    ├── Huaqiu_SMT_CPL.{xlsx,csv}                              # SMT 贴片坐标文件
    └── 华秋7628工艺与下单说明.txt                               # 下单工艺说明
```

---

## 打样与贴片记录（`V1.0`）

- **日期 / 厂家**：`2026-12-15` · 华秋电路（HQPCB）
- **订单编号**：PCB `3922391` ｜ SMT+BOM `BA12612150904`
- **贴片范围**：单板共 76 颗器件，实际 SMT 贴装 **74 颗**，**2 颗不贴**（`U1` `Ai-M64P-32S` 模组、`J3` 下沉式 RJ45，回板自焊）；5 片物料选型小计约 `￥144.96`（含备损/最小起订量），完整实单表见 [Huaqiu_SMT_BOM_Selected_BA12612150904.xlsx](fabrication/huaqiu/Huaqiu_SMT_BOM_Selected_BA12612150904.xlsx)。

### 实单 PCB 审核参数（订单 `3922391`）

| 参数 | 下单参数 | 华秋审核参数 | 备注 |
|---|---|---|---|
| **板材 / 层数 / 板厚** | FR-4（TG135）/ 4 层 / `1.6 mm` | 同左 | 叠层 `04161H05-7628` |
| **铜厚** | 外层 `1 oz` / 内层 `0.5 oz` | 同左 | 面铜、孔铜常规 |
| **交货形式 / 数量** | 单片出货 / `5` 片 | **拼板出货** / `5` 大片（`1×1`） | 加工艺边便于 SMT 过轨，接受打叉板 |
| **板子大小 / 工艺边** | `7.2 × 5.0 cm` / 无 | **`7.2 × 6.0 cm` / 上下 `5.00 mm`** | **V 割**分板 |
| **最小线宽线距 / 过孔** | `6.0 / 6.0 mil` / `0.30 mm` | **`5.0 / 5.0 mil`** / `0.30 mm` | 孔环 `4.0 mil`，PTH 孔 `≤ 6.0 mm` |
| **表面处理** | 有铅喷锡 | 同左 | — |
| **阻焊 / 字符 / 过孔** | 绿油 / 白字 / 过孔盖油 | 同左 | **盘中孔：无** |
| **阻抗管控** | 无要求 | 同左 | 按 7628 叠层走线宽度设计 |
| **测试与标识** | 样品免费飞针测试 | 同左 | 华秋 UL + 周期（年/周）、加客编 |

### 实单关键选型与替代料号（订单 `BA12612150904`）

| 位号 | 华秋编码 | 实际选型型号（品牌） | 规格说明 |
| :---: | :---: | --- | --- |
| `X1` | `G11500473` | `XL2RI-111-25M`（YXC 扬兴） | **无源晶振** `25MHz ±10ppm 18pF 50Ω SMD3225-4P`（同原 `X322525MRB4SI`，匹配 `C9`/`C12=27pF`） |
| `T1` | `G55632118` | `HSW-H1216S`（HSW 华升微） | 10/100M 单口 SOP-16 网络变压器（替代 `HST-0032SXCR`，脚位与封装 100% 兼容） |
| `J4` | `G4652332` | `TF-015`（Hanbo 汉博） | 9-Pin 自弹式 TF 卡座（替代 `TFW1X-9P`，焊盘与定位孔 100% 兼容） |
| `J1`/`J2` | `G4191933` | `TYPE-C-31-M-12`（HRO 韩荣） | Type-C 16P 卧贴母座（`5A / 20V`） |
| `L1` | `G4202516` | `MHCD201610A-2R2M-A8S`（Chilisin 奇力新） | 2016 功率电感 `2.2µH ±20%`（`Isat=2.0A / Irms=1.3A / 170mΩ`） |
| `FB1` | `G0089355` | `MPZ1608S601ATA00`（TDK） | 0603 磁珠 `600Ω@100MHz ±25% 150mΩ 1A` |
| `SW1`/`SW2` | `G4689680` | `TS-1088-AR02526`（XUNPU 讯普） | 2 脚 `3×4mm` 轻触开关（高 `2.5 mm`，2.6N） |
| `U2` | `G0069673` | `RT8059GJ5`（Richtek 立锜） | TSOT23-5 1A 同步降压 Buck |
| `U3` | `G1802886` | `LAN8720A-CP-TR`（Microchip） | QFN-24（4×4）10/100M RMII PHY |
| `U4` | `G3322488` | `CH340C`（WCH 沁恒） | SOP-16 USB 转串口（内置晶振） |
