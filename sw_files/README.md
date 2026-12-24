# 3.5 寸四旋翼机架 · SolidWorks 2024

**当前阶段：试飞优化。** 香橙派 5 和达妙 Orin NX 共用同一套结构件，切换平台时选用对应孔位和支撑柱。当前 [整机装配体](assembly.SLDASM) 采用达妙 Orin NX、RealSense D435i、40 mm 相机保护板和 1300 mAh 120C 6S 电池。

最新设计以本目录的 SolidWorks 源文件为准，根目录 FreeCAD 文件为早期存档。这里记录当前结构和最近一次修改，详细物料清单、装配顺序和问题记录见 Notion「3.5寸机 · 设计与装配」。

## 2026-12-24 试飞后的结构调整

| 试飞或装配发现 | 本次修改 |
| --- | --- |
| 机头原来只有一根铝柱，试飞时底座在连接处出现断裂 | 机头改用双铝柱，底座和下底板同步改孔，整圈由 7 处支撑增至 8 处 |
| 飞控抵住底座，装配受力后容易变形 | 底座中心下沉 1 mm，给飞控留出间隙 |
| 新增支撑需要安装空间 | 取消 40 mm 相机保护板底部中间的固定孔，下底板同步取消对应孔，保留左右两孔 |
| 改为双柱后，无法再凭单孔辨认机头 | 底座和下底板中心均开勒洛三角形方向孔，尖端指向机头 |
| 取消光流模块 | 移除底座上的 MTF-02P 安装槽，现有模块模型仅作存档 |

**待复验**　重新装机后检查飞控与底座的间隙、相机固定情况，并在后续试飞中观察机头双柱连接处是否再次开裂。

## 当前结构件

### 底座与桨叶护圈

![底座俯视图，中心为机头方向孔](img/base_protector.png)

PA6-DF 一体打印，四个护圈包围桨叶。底座通过 **8 根 18 mm 铝柱** 与下底板连接，每根铝柱上侧用 M3×8、下侧用 M3×12 固定。

> 装配体配置中目前可读到 9 个 L18 铝柱实例，设计用量为 8 根。多出的实例待在 SolidWorks 中核查。

### 下底板

| 正面（机载电脑侧） | 背面（飞控侧） |
| --- | --- |
| ![下底板正面](img/cam_computer_board.png) | ![下底板背面](img/cam_computer_board_bottom.png) |

碳纤维板，约 124 × 124 × 3 mm。上方安装机载电脑和相机保护板，下方安装四个 SpeedyBee 2006 1950KV 电机及 MicoAir 55A 飞塔。电调在上，MicoAir743 V2 飞控在下。电机使用 M2 安装孔，飞塔保留 20 × 20 mm 和 30.5 × 30.5 mm 两组孔位。

### 40 mm 相机保护板

![相机保护板，底部保留左右两个固定孔](img/cam_protector.png)

PA6-DF 打印。底部用两颗 M3×12 螺丝和两颗锁紧螺母固定到下底板，背部用两颗 M3×6 螺丝固定 D435i。合盖后上盖板抵住保护板顶面。45 mm 版保留为旧版备选，本次双孔调整仅适用于 40 mm 版。

### 上盖板与双平台支撑

![上盖板俯视图](img/upper_protector.png)

PA6-DF 打印，约 110 × 100 × 2 mm。前侧通过两根 40 mm 铝柱连接下底板，顶面用魔术贴绑带固定电池。两种机载电脑下方均使用四根 5 mm 尼龙柱，上盖板保留两套安装孔。

| 机载电脑 | 电脑上方至上盖板的支撑 |
| --- | --- |
| 达妙 Orin NX | 4 根 32 mm 铝柱，配橡胶垫圈 |
| 香橙派 5 | 4 根 28 mm 尼龙柱 |

## 模型与导出文件

| 结构件 | SolidWorks | STEP |
| --- | --- | --- |
| 底座 | [base&protector.SLDPRT](base&protector.SLDPRT) | [下载](steps/base&protector.STEP) |
| 下底板 | [camera&computer-board.SLDPRT](camera&computer-board.SLDPRT) | [下载](steps/camera&computer-board.STEP) |
| 相机保护板 40 mm | [cameraprotector_40mm.SLDPRT](cameraprotector_40mm.SLDPRT) | [下载](steps/cameraprotector_40mm.STEP) |
| 上盖板 | [upperprotector.SLDPRT](upperprotector.SLDPRT) | [下载](steps/upperprotector.STEP) |
| 旧版相机保护板 45 mm | [cameraprotector_45mm.SLDPRT](cameraprotector_45mm.SLDPRT) | [下载](steps/cameraprotector_45mm.STEP) |

[电子设备模型](components/) 和 [连接件模型](connectors/) 用于装配参考。桨叶、相机 M3×6 螺丝、28 mm 尼龙柱及亚克力隔离板等未建模。
