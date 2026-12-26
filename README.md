# DeepSeek × Claude 双面蓝油沉金 PCB 谷子

**🔗 在线联动：** [立创开源硬件平台（OSHWHub）](https://oshwhub.com/eda_daiofzcg/project_nzozhnus) ｜ [嘉立创 EDA 专业版在线打开](https://pro.lceda.cn/editor#id=812cce7b64bc4afab38b2d94ae981767)

![DeepSeek x Claude 双面蓝油沉金实物实拍](docs/images/real_photos/real_cover_front_back_23x16.jpg)

> **同人二创开源硬件项目** · 角色：**DeepSeek 娘 × Claude 娘**  
> **开源协议**：[`CC BY-NC-SA 4.0`](LICENSE)（署名-非商业性使用-相同方式共享）—— 欢迎同好个人免费打样收藏与学习交流，**严禁任何形式的商业售卖与倒卖**。

---

## ✨ 核心特性

- **纯四色 PCB 工艺美学**：无彩色 UV 印刷，100% 依靠 **蓝油无铜深蓝底 + 蓝油盖铜浮雕亮蓝 + 1u" ENIG 沉金 + 纯白丝印** 四种物理材质层叠直出质感。
- **双面异构构图（16:9 横屏 × 9:16 竖屏）**：
  - **正面（16:9 横屏）**：DeepSeek 娘与 Claude 娘双人主图，保留蓝发金丝高光、纯白几何晶面裙摆、围裙沉金小鲸鱼，右侧融合 QFP 沉金引脚芯片、45° 秩序平行总线走线与 `"i'm ok / HAPPY EVERYDAY"` 铭文。
  - **背面（9:16 竖屏）**：冬日公交站热饮暖心日常，蒸汽云内部暗藏 PCB 电路树走线，搭配沉金站牌/雨棚细线与飘雪白丝印。
  - **自然翻面朝向**：双手横持正面，顺时针转 90° 再左右翻面，背面恰好正向直立不倒置、不镜像。
- **嘉立创免费沉金券实测 0 元打样收货**：整板 `99.50 × 56.00 mm`（圆角 `R = 2.50 mm`），正反面 + 4 颗 M2 金属化孔壁裸沉金合计 **`13.69 cm²`**（预估 CAM **`16.16 cm² ≤ 20.00 cm²`**），已实测使用嘉立创「2-4 层沉金 EDA 专用券」免费打样并收货（5 片）。

---

## 📸 实物打样验证实拍（蓝油 + 白字 + 1u" 沉金）

![正反细节实拍组合](docs/images/real_photos/real_front_back_detail_combo.jpg)

| 正面 16:9 实拍特写 | 背面 9:16 竖屏实拍特写 |
| :---: | :---: |
| ![正面特写](docs/images/real_photos/real_front_closeup.jpg) | ![背面特写](docs/images/real_photos/real_back_closeup_upright.jpg) |

<details>
<summary>🖼️ 展开查看工艺仿真与四层掩膜拆解图</summary>

- **正面实物低对比仿真**：![正面仿真](docs/images/sim_front_low_contrast.png)
- **正面 2×2 四层掩膜拆解**：![正面2x2](docs/images/sim_front_2x2.png)
- **背面 2×2 四层掩膜拆解**：![背面2x2](docs/images/sim_back_2x2.png)

</details>

---

## 📐 关键硬件与工艺参数

| 参数项 | 实测规格 |
| :--- | :--- |
| **板框尺寸** | `99.500 × 56.000 mm`（四角 `R = 2.500 mm` 闭合矢量圆角） |
| **板材 / 层数 / 板厚** | `FR-4` · `2 层板` · `1.6 mm` |
| **推荐配色与表面处理** | **蓝色阻焊** · **白色丝印** · **1u" 沉金（ENIG）**（亦可直接换哑黑 / 紫色阻焊） |
| **安装 / 挂绳孔** | `4 × M2` 多层金属化通孔（钻孔 `Ø2.20 mm`，焊盘外径 `Ø3.20 mm`），四角同心对称 |
| **整板沉金面积** | 裸算 **`13.69 cm²`**（正面 `6.84` + 背面 `6.41` + 4孔壁 `0.44`）/ 预估 CAM **`16.16 cm² ≤ 20.00 cm²`** |
| **客编处理** | 顶层丝印内置 `JLCJLCJLCJLC` 占位（下单选「指定位置添加」，实印 `15161040A_Y1_261222` 干净贴边） |

---

## 📂 仓库结构

```text
.
├── eda_exports/
│   ├── ProPrj_DeepSeek_x_Claude_PCB谷子_2026-12-21.epro2   # 嘉立创 EDA 专业版工程（已脱敏）
│   └── README_导出说明.txt
├── layers_png_dxf/
│   ├── EDA导入_0_纯矢量板框_BoardOutline_R12_99.50x56.00mm.dxf
│   ├── EDA导入_1_顶层铜皮_TopLayer.png
│   ├── EDA导入_2_顶层阻焊开窗_TopSolderMask.png
│   ├── EDA导入_3_顶层丝印_TopSilkLayer.png
│   ├── EDA导入_4_底层铜皮_BottomLayer_转置镜像.png
│   ├── EDA导入_5_底层阻焊开窗_BottomSolderMask_转置镜像.png
│   ├── EDA导入_6_底层丝印_BottomSilkLayer_转置镜像.png
│   ├── EDA导入_全图层精确尺寸与坐标速查表.csv
│   ├── EDA导入_钻孔与水印坐标表_4孔M2.csv
│   └── 嘉立创EDA导入与打样下单全流程指南.md
├── docs/images/
│   ├── real_photos/                                       # 带 tachi-sheri 原创水印的实拍图
│   └── sim_*.png                                          # 正反面工艺仿真与 2×2 掩膜预览
├── EXPORT_CHECKSUMS.sha256
├── LICENSE                                                # CC BY-NC-SA 4.0
└── NOTICE.md
```

---

## 🛠️ 嘉立创一键打样与过券避坑指南

1. **一键打样入口**：直接打开 [OSHWHub 工程主页](https://oshwhub.com/eda_daiofzcg/project_nzozhnus) 点击「在编辑器中打开」，或将本仓库 [`eda_exports/ProPrj_DeepSeek_x_Claude_PCB谷子_2026-12-21.epro2`](eda_exports/ProPrj_DeepSeek_x_Claude_PCB谷子_2026-12-21.epro2) 导入嘉立创 EDA 专业版，选择 **「下单 → PCB下单」**。
2. **推荐下单参数**：`FR-4` · `2 层` · `1.6 mm` · `单片出货` · `5 片` · 阻焊 **`蓝色`**（也可切换哑黑/紫色）· 丝印 **`白色`** · 焊盘喷镀 **`沉金（1u"）`**。
3. **客编与省钱提醒**：
   - 客编位置务必选择 **`指定位置添加（文件已有位置）`**；
   - 品质赔付改为 **`按标准合约常规处理`**（避免默认多收 ¥10 保费）；
   - 使用「2-4 层沉金 EDA 专用券」前请确认账号已绑定嘉立创微信公众号，并从嘉立创 EDA 专业版一键发起下单。
4. **如需自行导入图层二创**：请严格按 [`layers_png_dxf/EDA导入_全图层精确尺寸与坐标速查表.csv`](layers_png_dxf/EDA导入_全图层精确尺寸与坐标速查表.csv) 填写 EasyEDA Pro 自动裁边后的 `宽 × 高` 与左上角 `起点X / 起点Y`（背面 3 层导入时将 `镜像` 设为 `是`）。

---

## 📜 开源协议与声明

本项目采用 **[CC BY-NC-SA 4.0](LICENSE)** 协议开源，详见 [`NOTICE.md`](NOTICE.md)。所有实物实拍图归作者 `tachi-sheri` 所有，禁止去水印搬运、盗印或任何商业用途。
