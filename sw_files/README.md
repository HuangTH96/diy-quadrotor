# 3.5 寸四旋翼机架 · SolidWorks 2024

**当前阶段：试飞优化。** 香橙派 5 和达妙 Orin NX 共用同一套结构件，切换平台时选用对应孔位和支撑柱。当前 [整机装配体](assembly.SLDASM) 采用达妙 Orin NX、RealSense D435i、40 mm 相机保护板和 1300 mAh 120C 6S 电池。

最新设计以本目录的 SolidWorks 源文件为准，根目录 FreeCAD 文件为早期存档。这里记录当前结构和最近一次修改，详细物料清单、装配顺序和问题记录见 Notion「3.5寸机 · 设计与装配」。

## 2026-12-28 结构调整

| 部位 | 本次修改 |
| --- | --- |
| 底座 | 取消中心区域的 1 mm 下沉，中心改为 Ø25 mm 圆形通孔，取消底座机头标识。保留 8 处铝柱支撑。 |
| 前侧支撑 | 为 D435i 的 USB Type-C 插头和线缆让位，上盖板与下底板的两处 40 mm 铝柱孔同步向外各移 8 mm、向机头移 1 mm，孔距由 94 mm 增至 110 mm。 |
| 下底板 | 相机保护板的两个固定孔同步向机尾移约 2.33 mm，孔距仍为 20 mm。中心保留勒洛三角形方向孔。 |
| 上盖板 | 调整外轮廓与减重孔，外形由约 110 × 100 × 2 mm 改为 126 × 100 × 3 mm。 |
| 45 mm 相机保护板 | 取消底部中间固定孔，与 40 mm 版一样采用左右两孔固定。 |

**装机复验**　取消下沉后，先检查飞控底面是否与底座接触。再接入实际使用的 Type-C 线，确认插头能完全插入、拔出，合盖后线缆不受铝柱挤压。后续试飞继续观察机头双柱连接处是否开裂。

## 当前结构件

### 底座与桨叶护圈

![底座俯视图，中心为圆形通孔](img/base_protector.png)

**底座只分上下，无需区分机头机尾。** 以中心孔轴线为轴，将底座 STEP 实体分别旋转 90°、180°、270°，在 0.001 mm 容差下均与原实体重合。8 个 Ø3.4 mm 安装孔分布在四个方向，距中心分别为 44 mm 和 54 mm，均与下底板对应。保持安装面朝向下底板，四种转向均可装配。整机朝向以下底板勒洛三角形尖端和相机安装侧为准。

PA6-DF 一体打印，四个护圈包围桨叶。底座通过 **8 根 18 mm 铝柱** 与下底板连接，每根铝柱上侧用 M3×8、下侧用 M3×12 固定。

> 装配体配置中目前可读到 9 个 L18 铝柱实例，设计用量为 8 根。多出的实例待在 SolidWorks 中核查。

### 下底板

| 正面（机载电脑侧） | 背面（飞控侧） |
| --- | --- |
| ![下底板正面](img/cam_computer_board.png) | ![下底板背面](img/cam_computer_board_bottom.png) |

碳纤维板，约 124 × 124 × 3 mm。上方安装机载电脑和相机保护板，下方安装四个 SpeedyBee 2006 1950KV 电机及 MicoAir 55A 飞塔。电调在上，MicoAir743 V2 飞控在下。电机使用 M2 安装孔，飞塔保留 20 × 20 mm 和 30.5 × 30.5 mm 两组孔位。

### 40 mm 相机保护板

![相机保护板，底部保留左右两个固定孔](img/cam_protector.png)

PA6-DF 打印。底部用两颗 M3×12 螺丝和两颗锁紧螺母固定到下底板，背部用两颗 M3×6 螺丝固定 D435i。合盖后上盖板抵住保护板顶面。45 mm 版为备选，当前整机使用 40 mm 版。

### 上盖板与双平台支撑

![上盖板俯视图](img/upper_protector.png)

PA6-DF 打印，约 126 × 100 × 3 mm。前侧通过两根 40 mm 铝柱连接下底板，顶面用魔术贴绑带固定电池。两种机载电脑下方均使用四根 5 mm 尼龙柱，上盖板保留两套安装孔。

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
| 备选相机保护板 45 mm | [cameraprotector_45mm.SLDPRT](cameraprotector_45mm.SLDPRT) | [下载](steps/cameraprotector_45mm.STEP) |

[电子设备模型](components/) 和 [连接件模型](connectors/) 用于装配参考。桨叶、相机 M3×6 螺丝、28 mm 尼龙柱及亚克力隔离板等未建模。
