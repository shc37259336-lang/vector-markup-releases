# Vector Markup

**面向工程图纸审查、建筑机电（MEP）与设计协作的轻量级桌面矢量标注工具**  
*A Lightweight Desktop Vector Markup & Engineering Drawing Review Tool for AEC, MEP, and Design Collaboration*

[![Latest Release](https://img.shields.io/github/v/release/shc37259336-lang/vector-markup-releases?label=Download%20Latest&color=2563eb)](https://github.com/shc37259336-lang/vector-markup-releases/releases/latest)
![Platform](https://img.shields.io/badge/Platform-Windows%20x64%20Portable-0ea5e9)

> 💡 **关于本仓库 / About This Repository**  
> 本仓库为 **Vector Markup** 的官方公开发布与版本更新分发仓库，提供最新绿色便携版安装包下载及应用内自动更新清单。  
> *This repository serves as the official public release and update distribution hub for **Vector Markup**, hosting portable binaries and in-app update manifests.*

---

## 📖 软件简介 / Overview

**Vector Markup** 是一款专为工程建设、半导体及洁净室厂房设计、建筑机电（MEP）审图与日常图纸批注打造的轻量级桌面应用程序。它摒弃了传统大型 CAD/PDF 套件的臃肿体积与复杂学习成本，以绿色免安装的单包形态提供毫秒级图纸响应、CAD 级精准实体捕捉与可二次编辑的矢量标注工作流。

**Vector Markup** is a lightweight desktop application purpose-built for engineering drawing review, high-tech facility & MEP design coordination, and daily technical markup. Ditching the bloat of heavyweight CAD/PDF suites, it delivers instant cold startup, CAD-grade geometric snapping, and reversible vector annotations in a zero-install portable package.

---

## ✨ 核心功能 / Key Features

- **极速渲染与大尺寸工程图流畅浏览 / High-Speed Rendering & Smooth Navigation**
  - 支持 **PDF** 与 **SVG** 矢量工程底图，针对大型施工图（总图、单线图、暖通与工艺管线图）优化视口局部瓦片高清重绘，放大查看细小字号依然锐利清晰。
  - *Supports **PDF** and **SVG** vector drawings with viewport-aware high-DPI tile re-rendering—keeping tiny engineering annotations crisp at any zoom level.*
- **一体化无边框工作台与三模外观切换 / Seamless Frameless Workspace & Tri-Mode Appearance**
  - 采用 **Chrome 风格单行一体化无边框顶栏**（左对齐多文档标签页 + 快捷蓝色导出入口），搭配全屏满铺工作区，最大化笔记本屏幕纵向看图面积；
  - 提供 **浅色工作台**、**深蓝灰工程护眼工作台** 及 **自动昼夜切换** 三档外观模式（支持菜单一键双向对切），外围面板沉稳护眼的同时确保 **PDF/SVG 工程图纸底图与标注保持 100% 原始色彩**；起始页内置互斥切换的“详细信息列表”与“预览网格”双视图，快速检索最近工程项目。
  - *Features a **Chrome-style single-row frameless tab bar** over a full-bleed canvas to maximize vertical viewing space, alongside **Light**, **cool slate Dark**, and **Auto (Day/Night)** appearance modes that keep underlying engineering drawings 100% color-accurate, plus mutually exclusive Detail List and Preview Grid views on the start hub.*
- **CAD 级高精度实体捕捉与智能对齐 / CAD-Grade Geometric Snapping & Alignment**
  - 基于空间索引引擎（BVH），在绘制及**整体拖动已有标注**时，均可自动吸附底图与标注的**交点、端点、中点**，并支持**平行边共线自动对齐**与正交锁定。
  - *Powered by a spatial index (BVH), supporting real-time snapping to **intersections, endpoints, and midpoints**, as well as **edge-to-edge collinear alignment** during both drawing and whole-entity dragging.*
- **完备的工程审图与测量工具集 / Comprehensive Engineering Markup & Measurement Tools**
  - 内置审图云线（Revision Cloud）、矩形、多边形、引线标注（Callout）、箭头、文本框、比例尺校准与尺寸测量、手写签名及图层管理，配备双列紧凑属性栏（支持 Scrubby 拖拽调值与高频 8 色块）、常用样式工具箱（Tool Chest）与可筛选导出（CSV）的审图标记清单（Markups List）。
  - *Includes revision clouds, rectangles, polygons, leader callouts, arrows, text boxes, scale calibration & measurement, handwritten signatures, layer management, a scrubby dual-column inspector, customizable Tool Chest, and filterable Markups List with CSV export.*
- **可逆标注保存与高清交付导出 / Reversible Marked PDF & High-DPI Delivery Export**
  - **保存 / 另存为（`Ctrl+S` / `Ctrl+Shift+S`）**：将底图与完整矢量批注数据结构存入 PDF，再次打开可继续选中、修改或删除任意标注；
  - **交付导出**：支持一键导出**不可逆压平（Flattened）交付版 PDF**、**300 DPI 高清重绘底图的 Office/PowerPoint 兼容 SVG** 及多倍率高清 PNG。
  - *Save as **reversible marked PDFs** for continuous editing, or export **flattened delivery PDFs**, **300 DPI Office/PowerPoint-compatible SVGs**, and high-resolution PNGs.*
- **绿色便携与无缝应用内热更新 / Portable & Seamless In-App Updates**
  - 解压即用，后台静默检测到新版本时自动在右下角常驻提醒并支持**一键热更新重启**（亦可手动关闭暂缓），完整保留本机历史记录、偏好设置与授权状态。
  - *Zero-installation portable distribution with silent background update checks, dismissible persistent one-click in-app hot-patching, and full preservation of local history, preferences, and activation state.*

---

## 🚀 快速开始 / Quick Start

1. 前往右侧 **[Releases](https://github.com/shc37259336-lang/vector-markup-releases/releases/latest)** 页面，下载最新的 **`VectorMarkup-vX.X.X-win64-portable.zip`**。
2. 解压至本地任意文件夹（请保持压缩包内的 `vector-markup.exe` 与 `vm-mupdf-worker.exe` 位于同一目录下）。
3. 双击运行 **`vector-markup.exe`** 即可开始审图与标注。

---

## 💡 设计理念与致谢 / Design Philosophy & Acknowledgments

- **独立研发与 AI 协同创造 / Solo-Built with AI Assistance**  
  本软件由开发者在 **AI 编程助手** 的深度协同下独立完成架构设计、核心算法实现与工程打磨，致力于探索工程建设领域从业者自主打造专业生产力工具的实践路径。  
  *This software was independently architected, engineered, and refined by a solo developer with the deep assistance of **AI coding agents**, exploring how domain practitioners can build tailored professional productivity tools.*
- **产品交互借鉴 / Product & UX Inspiration**  
  在交互与工作流设计过程中，借鉴了 **Bluebeam Revu** 在工程审图领域的标记清单（Markups List）、样式工具箱（Tool Chest）与审图导航逻辑，现代工程制图软件的沉稳深蓝灰工作台与项目起始页效率布局，以及 **Figma** 克制聚焦的双列属性面板与拖拽微调（Scrubby Inputs）交互美学。  
  *Its workflow and visual ergonomics draw inspiration from **Bluebeam Revu** (Markups List and Tool Chest), modern engineering drafting workspaces (cool slate dark theme and project start hub), and **Figma** (compact dual-column inspector and scrubby inputs).*
- **开源引擎致谢 / Open-Source Acknowledgments**  
  衷心感谢 **Artifex Software** 及其开源的高性能渲染引擎 **[MuPDF](https://mupdf.com/)** 为本软件的 PDF 高精度解析与光栅化提供了坚实底层支撑。  
  *Special thanks to **Artifex Software** and the **[MuPDF](https://mupdf.com/)** open-source engine for powering high-precision PDF parsing and rasterization.*

---

## ⚖️ 许可与合规声明 / License & Compliance Notice

- **主程序 / Main Application**：`vector-markup.exe` 为专有商业软件，保留所有权利（All Rights Reserved）。
- **独立渲染辅助组件 / Independent PDF Rendering Sidecar**：随包附带的独立命令行辅助进程 `vm-mupdf-worker.exe` 基于 Artifex MuPDF 构建，遵循 **GNU Affero General Public License v3 (AGPLv3)** 开源协议，协议全文（`LICENSE-AGPLv3.txt`）已随发行压缩包一并提供。
