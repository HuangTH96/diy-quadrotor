# 3.5 寸机结构件与装配（SolidWorks 2024）

本目录是 3.5 寸四轴（香橙派 5 / 达妙 Orin NX 通用结构）的 SolidWorks 2024 源文件：结构件、整机装配体、电子设备与连接件模型，以及结构件的 STEP 导出。仓库根目录的 FreeCAD 模型是早期香橙派 5 版本，仅作存档；最新结构与装配以本目录的 SolidWorks 文件为准。

![整机装配（Orin NX 版）](img/assembly.png)

*当前整机装配：达妙 Orin NX + RealSense D435i + 1300mAh 120C 6S 电池 + 40mm 相机保护板。*

## 1. 当前装配概览

`assembly.SLDASM` 为最新整机装配体（2026-12-18 整理），实测包含 **20 种零件、78 个组件实例**：

- **结构件（4 层）**：底座、下底板、相机保护板（40mm）、上盖板。
- **电子设备**（按 Notion「电子设备」）：四个电机 SpeedyBee 2006 1950kv、飞控板 MicoAir743 V2 55A飞塔、电调板、机载电脑（达妙 Orin NX / 香橙派 5）、相机 RealSense D435i、电池 1300mAh 120C 6s。
- **连接件**（按 Notion「零件与连接件清单」）：M3×6 / M3×8 / M3×12 / M3×20 螺丝、M3 紧固螺母、19mm / 40mm 铝柱、5mm / 28mm / 33mm 尼龙柱、m3×3 尼龙柱、橡胶垫圈、30×30 亚克力隔离板等（详见第 4 节）。

> 当前装配体为 **达妙 Orin NX 版**。香橙派 5 模型（`components/orange_pi_5.SLDPRT`）、45mm 相机保护板（`cameraprotector_45mm.SLDPRT`）与光流模块 `components/mtf-02P.SLDPRT` 保留在目录中备用，未装入当前装配体。

## 2. 结构件

### 2.1 底座 `base&protector`

![底座俯视](img/base_protector.png)

- 最底层大件，PA6-DF 3D 打印；包裹桨叶并承载全部机上结构，电机腔与护圈一体。
- 与下底板通过 7 个 M3 连接孔固定；内凹曲边菱形区域已填充，连接孔结构已优化。
- 中心新增 `mtf-02P` 光流模块安装槽位。
- 只有一个 M3 螺丝安装孔位的一侧为机头方向。

### 2.2 下底板 `camera&computer-board`

正面（俯视）：

![下底板正面](img/cam_computer_board.png)

背面（仰视）：

![下底板背面](img/cam_computer_board_bottom.png)

- 碳纤维板，厚 3mm，包络约 124×124mm；承上启下：上方装机载电脑与相机保护板，下方装电调、飞控并固定四个电机。
- 电机安装孔 M2，其余连接孔 M3；电机孔位已与底座护圈圆心对齐。
- 飞控在下、电调在上；飞控 / 电调连接孔为沉头 1.5mm，安装处挖空以便走线。
- 相机安装孔位只保留一套，最近一次调整后移 2mm；飞控安装孔径 2.2mm。
- 与底座连接：外围共 7 个连接孔，配 19mm 铝柱与 M3×8 / M3×12（见第 4 节）。
- 前侧：2 个 40mm 铝柱支撑上盖板，3 个 M3 连接相机保护板。

### 2.3 相机保护板 `cameraprotector_40mm`

![相机保护板](img/cam_protector.png)

- 当前装配使用 40mm 版本；另保留 45mm 版本（`cameraprotector_45mm.SLDPRT`）作备选。
- PA6-DF 3D 打印；底部 3 个 M3 与下底板连接，背部 2 个 M3 固定 RealSense D435i（孔口沉头 2mm，配 M3×6 螺丝）。
- 除固定相机外，还给机载电脑提供上限位；合盖后上盖板需顶住保护板顶面。

### 2.4 上盖板 `upperprotector`

![上盖板俯视](img/upper_protector.png)

- 最顶层结构件，PA6-DF 3D 打印，厚 2mm（原 3mm）；扩大开孔减重，包络约 110×100mm。
- 与下底板连接：机载电脑侧 4 个 33mm 尼龙柱（Orin NX 版；香橙派 5 版用 28mm 尼龙柱）+ 前侧 2 个 40mm 铝柱；合盖后同时抵住相机保护板。
- 顶面通过魔术贴绑带固定 1300mAh 120C 6S 电池。
- 预留 **Orin NX** 与 **香橙派 5** 两套连接柱孔位；当前装配使用 Orin NX 一侧孔位。

### 2.5 整机俯视图与孔位标注

![整机俯视标注](img/assembly_top_notes.png)

- 红圈：与 Orin NX 连接柱固定；绿圈：与香橙派 5 连接柱固定。
- 上方红色箭头为机头方向；顶部红圈为通过 40mm 铝柱与下底板连接的位置；红线框为绑电池区域。

## 3. 叠层与装配关系

以下按 Notion「电子设备」与「零件与连接件清单」整理。主体叠层（自下而上）：

`底座` → 7×19mm 铝柱 → `下底板（3mm）` → 4×5mm 尼龙柱 → `机载电脑（达妙 Orin NX / 香橙派 5）` → 4×（橡胶垫圈 + 33mm 尼龙柱，Orin NX 版；香橙派 5 版为 28mm 尼龙柱）→ `上盖板（2mm）` → `1300mAh 120C 6s 电池`

- **底座↔下底板**：7 颗 M3×8 自上向下穿入底板与底座的连接孔位，7 颗 M3×12 自下向上穿入，配 7 个 19mm 铝柱。
- **下底板下方**：四角 4×电机（SpeedyBee 2006 1950kv，配对应电机安装件）；飞控在下、电调在上，用 m3×3 尼龙柱（4 颗）架起飞控与电调；30×30 亚克力隔离板隔离电调与下底板。
- **下底板前侧**：2 颗 M3×12 自下向上穿入，配 40mm 铝柱支撑上盖板；3 颗 M3×12 自下向上连接相机保护板（配 M3 紧固螺母 3 颗）；相机保护板背部用 M3×6 螺丝（2 颗）固定相机，顶部抵住上盖板。
- **机载电脑**：四角下方用 5mm 尼龙柱（4 颗）架起；4 颗 M3×20 自底板机载电脑侧自下向上穿入固定；上方经橡胶垫圈（4 个）与 33mm 尼龙柱（4 根，Orin NX 版）接到上盖板。
- **上盖板**：6 颗 M3×8 安装上盖板；前侧 2 个 40mm 铝柱，机载电脑侧 4 个 33mm 尼龙柱（Orin NX 版）；合盖后同时抵住相机保护板。
- **飞控与电调**：4 颗 M3×20 从底板自上而下穿入安装，配 4 颗 M3 紧固螺母。
- **电池与桨叶**：电池 1300mAh 120C 6s 置于上盖板顶面，通过魔术贴绑带固定；桨叶为 3.5 寸，2 正 2 反。

## 4. 电子设备与连接件清单（按 Notion 文档）

以下名称、数量与备注均按 Notion「3.5寸机 · 设计与装配」的「机上各部件 / 电子设备」与「零件与连接件清单」整理；最后一列注明 `sw_files` 中对应的 SolidWorks 模型。

### 4.1 电子设备


| 名称                              | 数量 | 备注                                                                                                    | SolidWorks 模型                                                                            |
| ----------------------------------- | ------ | --------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| 四个电机：SpeedyBee 2006 1950kv   | 4    | 配对应电机安装件                                                                                        | `components/speedybee_2006_motor.SLDPRT` ×4                                               |
| 飞控板：MicoAir743 V2 55A飞塔     | 1    | 飞控                                                                                                    | `components/micoair743_v2_fc.SLDPRT` ×1                                                   |
| 电调板                            | 1    | 四合一；电源线从底板后侧挖空处穿出                                                                      | `components/micoair_55a_esc.SLDPRT` ×1                                                    |
| 机载电脑：达妙 Orin NX / 香橙派 5 | 1    | 含散热器                                                                                                | `components/dm_orin_nx_v2.SLDPRT` ×1（当前装配）；`components/orange_pi_5.SLDPRT`（备选） |
| 相机：RealSense D435i             | 1    | 含相机安装部件                                                                                          | `components/realsense_d435i.SLDPRT` ×1                                                    |
| 电池：1300mAh 120C 6s             | 1    | 见「电源相关配件」                                                                                      | `components/battery_1300mah_120C_6s.SLDPRT` ×1                                            |
| 电源相关配件                      | 1    | 1300mAh 120C 6s；带有560μF电容的总电源线；15cm Orin电脑电源线；1000μF电容；供香橙派使用的UBEC降压模块 | —（未建模）                                                                               |
| 桨叶                              | 4    | 3.5 寸，2 正 2 反                                                                                       | —（未建模）                                                                               |

> 备选模块 `components/mtf-02P.SLDPRT`（光流模块）未列入 Notion「电子设备」，当前未装入装配体；底座中心预留其安装槽位。

### 4.2 连接件


| 名称              | 数量 | 备注                                                                                            | SolidWorks 模型                                              |
| ------------------- | ------ | ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| m3x6螺丝          | 2    | 连接相机与相机保护板                                                                            | —（未建模）                                                 |
| m3×8 螺丝        | 13   | 自上向下穿入底板与底座的连接孔位，7颗；安装上盖板，6颗                                          | `connectors/M3x8_hex_socket_head_cap_screw.SLDPRT` ×13      |
| m3×12 螺丝       | 12   | 底板前侧自下向上穿入，配 40mm 铝柱，2颗；自下向上穿入底座与底板的连接孔位，7颗；连接相机板，3颗 | `connectors/M3x12_socket_head_cap_screw.SLDPRT` ×12         |
| m3×20 螺丝       | 8    | 固定机载电脑，底板机载电脑侧自下向上穿入，4颗；安装飞控与电调，安装处从底板自上而下穿入，4颗    | `connectors/M3x20_socket_head_cap_screw.SLDPRT` ×8          |
| m3 紧固螺母       | 7    | 配合飞控、电调的 m3×20 螺丝，4颗；连接相机保护板，3颗                                          | `connectors/M3_hex_lock_nut_nylon_insert.SLDPRT` ×7         |
| 19mm 铝柱         | 7    | 从下侧紧固底板与底座的 7 颗 m3×8 螺丝                                                          | `connectors/alu_standoff_D5_L18.SLDPRT` ×7（模型长度 18mm） |
| 40mm 铝柱         | 2    | 底板前侧，支撑底板前侧与上盖板                                                                  | `connectors/alu_standoff_D5_L40.SLDPRT` ×2                  |
| 5mm 尼龙柱        | 4    | 机载电脑四角架起                                                                                | `connectors/nylon_hex_standoff_AF5_L5.SLDPRT` ×4            |
| m3×3 尼龙柱      | 4    | 架起飞控与电调                                                                                  | `connectors/nylon_hex_standoff_AF5_L3.SLDPRT` ×4            |
| 28mm 尼龙柱       | 4    | 香橙派 5 版本，机载电脑四角                                                                     | —（未建模）                                                 |
| 33mm 尼龙柱       | 4    | Orin NX 版本，机载电脑四角                                                                      | —（未建模）                                                 |
| 橡胶垫圈          | 4    | 隔离 orin 板和 32mm 支撑铝柱                                                                    | `connectors/3mm_rubber_ring.SLDPRT` ×4                      |
| 30x30亚克力隔离板 | 1    | 隔离电调和下底板                                                                                | —（未建模）                                                 |

> **SolidWorks 模型补充**：当前 `assembly.SLDASM` 已建模 20 种零件 / 78 个实例；Notion 清单中的 m3x6 相机螺丝、28mm / 33mm 尼龙柱、30×30 亚克力隔离板等未建模。机载电脑上方当前使用 `connectors/alu_standoff_D5_L32.SLDPRT`（32mm 铝柱，即 Notion 橡胶垫圈备注中的“32mm 支撑铝柱”）×4，与 `connectors/3mm_rubber_ring.SLDPRT` ×4 配合。

## 5. 近期改动（截至 2026-12-18）

- **整机装配落地**：`assembly.SLDASM` 补齐 78 个组件实例（20 种零件），加入 Orin NX、飞控 / 电调、相机、4 个电机、电池及全部连接件的装配关系。
- **新增模型**：`battery_1300mah_120C_6s.SLDPRT`、`3mm_rubber_ring.SLDPRT`；同步更新 `dm_orin_nx_v2`、`speedybee_2006_motor`、`camera&computer-board` 与 M3×8 / M3×12 / M3×20 螺丝等模型。
- **结构件**：底座新增光流 `mtf-02P` 安装槽位并填充内凹曲边菱形；下底板相机安装孔位只保留一套并后移 2mm，飞控 / 电调处挖空继续优化；上盖板厚度 3→2mm 并扩大减重开孔。

## 6. 文件清单

```text
sw_files/
├── assembly.SLDASM                    # 整机装配体（当前 Orin NX 版）
├── base&protector.SLDPRT              # 底座
├── camera&computer-board.SLDPRT       # 下底板
├── cameraprotector_40mm.SLDPRT        # 相机保护板（当前装配用）
├── cameraprotector_45mm.SLDPRT        # 相机保护板（45mm 备选）
├── upperprotector.SLDPRT              # 上盖板
├── components/                        # 电子设备与备选模块（8 个 SLDPRT）
├── connectors/                        # 紧固件、铝柱、尼龙柱、橡胶垫圈（10 个 SLDPRT）
├── steps/                             # 结构件 STEP 导出
├── img/                               # README 截图
└── README.md
```


| 部件       | SolidWorks 源                                                | STEP 导出                                                            |
| ------------ | -------------------------------------------------------------- | ---------------------------------------------------------------------- |
| 底座       | `base&protector.SLDPRT`                                      | `steps/base&protector.STEP`                                          |
| 下底板     | `camera&computer-board.SLDPRT`                               | `steps/camera&computer-board.STEP`                                   |
| 相机保护板 | `cameraprotector_40mm.SLDPRT`、`cameraprotector_45mm.SLDPRT` | `steps/cameraprotector_40mm.STEP`、`steps/cameraprotector_45mm.STEP` |
| 上盖板     | `upperprotector.SLDPRT`                                      | `steps/upperprotector.STEP`                                          |
