<div align="center">

# ☂️ Umbrella Corp Shipping Seal Generator
### 生化危机 · 保护伞公司快递单防拆封口贴生成器

**Print-Ready Biohazard Courier Waybill & Tamper-Evident Box Seal Designer**  
**符合《生化危机》世界观的可定制快递面单 + 连体防拆封口贴 · 支持 300 DPI 打印与 3D 贴箱预览**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-C8102E?style=for-the-badge)](https://roninb0y.github.io/umbrella-corp-shipping-seal/)
[![License: MIT](https://img.shields.io/badge/License-MIT-111317?style=for-the-badge)](./LICENSE)
[![Print Ready](https://img.shields.io/badge/Print-300%20DPI%20PNG%20%26%20SVG-C8102E?style=for-the-badge)](#)

> 🔗 **在线体验 / Live Interactive Designer**：[https://roninb0y.github.io/umbrella-corp-shipping-seal/](https://roninb0y.github.io/umbrella-corp-shipping-seal/)

</div>

---

## ✨ 视觉预览 / Preview

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./assets/umbrella-seal-single.svg" alt="Umbrella Corp Single-Sheet Standard Shipping Label (100x150mm)" width="250" />
      <br />
      <sub><b>单张标准面单 (100 × 150 mm)</b><br/>无折线平贴 · 适配标准热敏一联单</sub>
    </td>
    <td align="center" width="33%">
      <img src="./assets/umbrella-seal-vertical.svg" alt="Umbrella Corp Vertical Shipping Label & Tamper-Evident Seal (100x220mm)" width="250" />
      <br />
      <sub><b>竖版连体折页款 (100 × 220 mm)</b><br/>箱顶面单 + 90° 弯折正面防拆舌片</sub>
    </td>
    <td align="center" width="34%">
      <img src="./assets/umbrella-seal-horizontal.svg" alt="Umbrella Corp Horizontal Box Seam Seal (220x85mm)" width="100%" />
      <br />
      <sub><b>横版跨缝封箱款 (220 × 85 mm)</b><br/>正中八边形保护伞徽标跨箱缝贴合</sub>
    </td>
  </tr>
</table>

---

## 🔥 核心特性 / Features

- **📦 真实快递单 × 防拆封口贴融合设计**：参考现实冷链/特快面单规范（大字三段分拣码、Code-128 风格条形码、U-NET 溯源二维码、收寄信息栏、ISO 生物危害与储运警示图标、倾斜查验章），连体延伸防拆锯齿折线与 `VOID IF BROKEN · 拆封即毁` 安全水印舌片。
- **🧬 5 套高还原《生化危机》世界观一键预设**：
  1. **NEST 地下实验室 · T-病毒原型冷链单**（`1998-09-22` · 阿克雷研究所 → 威廉·柏金博士）
  2. **里昂彩蛋 · RE2 警局入职第一天**（`1998-09-29` · 艾达匿名转寄 → R.P.D. 西侧办公室 / 桌锁 `NED/MRG`）
  3. **里昂彩蛋 · RE4 西班牙特勤空投**（`2004-09-28` · 武器商人/艾达代发 → 瓦尔德洛博斯村 / `BINGO APPROVED`）
  4. **U.S.S. 阿尔法小队 · G-病毒回收封条**（`1998-09-29` · 代号「死神」HUNK → 保护伞欧洲总部）
  5. **保护伞制药 · 民用伪装医药特快**（`Aqua Cure` 民用伪装批号 · 可直接改字用于日常真实寄快递）
- **✏️ 14 项内容全量实时自定义**：三段码、服务等级标签、单号、封签号、收寄地址、温控要求、安全等级、重量、揽收时间、托寄物申报与查验印章全部实时生效，条形码与二维码随单号动态生成。
- **🧊 纯 CSS 3D 贴箱效果预览**：一键切换平面印刷视图 / 3D 瓦楞纸箱立体贴箱预览，支持拖动滑块旋转观察 90° 弯折封口效果。
- **🖨️ 印刷级多格式导出**：
  - **经典红黑企业彩印版**（铜版/哑光不干胶彩印） & **纯黑热敏面单版**（适配 100mm 热敏快递打印机）
  - 一键导出 **300 DPI 高清 PNG**（所见即所得，打印店不跑版不缺字体）、**矢量 SVG** 或直接浏览器打印。
- **⚡ 零依赖单文件运行**：纯 HTML + SVG + Vanilla JS，无需构建工具或后端，下载后双击 `index.html` 即可离线使用。

---

## 🚀 快速使用 / Quick Start

1. **直接在线使用 / 本地打开**：克隆或下载本仓库后，直接用浏览器打开 [`index.html`](./index.html)。
2. **选择版式与预设**：在左侧面板切换「单张标准面单 / 竖版连体 / 横版跨缝」「红黑彩印 / 纯黑热敏」与 5 套生化危机世界观预设。
3. **自定义文本**：修改收件人、地址、托寄物（例如给朋友准备生日礼物彩蛋）。
4. **导出打印**：点击右上角 **「导出高清 PNG (300 DPI)」** 发送给图文店或淘宝印制。

---

## 🖨️ 实体打印建议 / Printing Guide

| 项目 | 推荐配置 |
| :--- | :--- |
| **推荐材质** | **哑光铜版纸不干胶 / 哑光书写纸不干胶**（最接近真实快递面单，拒绝亮膜反光）；追求收藏质感可选**哑光合成纸**；硬核玩法可选**易碎纸不干胶** |
| **单张标准面单尺寸** | 默认 **`100 × 150 mm`**（300 DPI：`1181 × 1772 px`，对齐标准热敏一联单，A4 纸可拼 2 张）；小礼盒可等比缩至 **`75 × 112 mm`** 左右 |
| **竖版连体折页尺寸** | 默认 **`100 × 220 mm`**（300 DPI：`1181 × 2598 px`，适合箱顶宽 ≥ 12cm、箱高 ≥ 10cm 的中大号箱，A4 纸可左右双拼 2 张）；小礼盒可等比缩至 **`75 × 165 mm`** ～ **`80 × 176 mm`** |
| **横版跨缝封箱尺寸** | 默认 **`220 × 85 mm`**（300 DPI：`2598 × 1004 px`，适合横向跨贴在中大号纸箱顶盖中缝或翻盖礼盒正面，A4 纸可拼 2～3 张）；小礼盒可等比缩至 **`160 × 62 mm`** 左右 |
| **交付格式** | 强烈推荐发 **300 DPI PNG** 给打印店（避免缺字体跑版）；需要异形刀模切割时再附带 **SVG** |

---

## 📁 目录结构 / Project Structure

```text
umbrella-corp-shipping-seal/
├── index.html                        # 完整交互式设计与导出工坊（支持 GitHub Pages）
├── assets/
│   ├── umbrella-seal-single.svg      # 单张标准平贴面单矢量源文件 (100×150mm，无折线)
│   ├── umbrella-seal-vertical.svg    # 竖版连体封口贴矢量源文件 (100×220mm)
│   └── umbrella-seal-horizontal.svg  # 横版跨缝封箱贴矢量源文件 (220×85mm)
├── README.md
└── LICENSE
```

---

## ⚠️ 免责声明 / Disclaimer

本项目为《生化危机（Resident Evil / Biohazard）》粉丝同人创意与道具打印工具，仅供个人 DIY、礼物包装、Cosplay 道具与学习交流使用。*Resident Evil* 及 *Umbrella Corporation* 相关设定与商标版权归 CAPCOM Co., Ltd. 所有。

## 📄 License

Released under the [MIT License](./LICENSE).
