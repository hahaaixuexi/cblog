# 程龙 · 机器视觉应用工程师作品集与技术博客

> VisionPro / HALCON / VisionMaster · 工业光学选型与打光 · C# WinForms / WPF（MVVM） · PLC / 机械手通讯联调

[![GitHub](https://img.shields.io/badge/GitHub-hahaaixuexi%2Fcblog-black?logo=github)](https://github.com/hahaaixuexi/cblog) [![GitHub Pages](https://img.shields.io/badge/Pages-Live%20Site-165DFF?logo=githubpages&logoColor=white)](https://hahaaixuexi.github.io/cblog/) [![HTML5](https://img.shields.io/badge/-HTML5-E34F26?logo=html5&logoColor=white)]() [![CSS3](https://img.shields.io/badge/-CSS3-1572B6?logo=css3&logoColor=white)]() [![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?logo=javascript&logoColor=black)]()

## 🌐 在线访问

- **主站（作品集 & 技术博客）**：[https://hahaaixuexi.github.io/cblog/](https://hahaaixuexi.github.io/cblog/)
- **项目经历（5 个脱敏工业视觉项目）**：[https://hahaaixuexi.github.io/cblog/#projects](https://hahaaixuexi.github.io/cblog/#projects)
- **技术栈速查（24 张卡片 + 命令检索）**：[https://hahaaixuexi.github.io/cblog/#techstack](https://hahaaixuexi.github.io/cblog/#techstack)
- **视觉工程师在线工具箱**：[https://hahaaixuexi.github.io/cblog/guides/vision-tools.html](https://hahaaixuexi.github.io/cblog/guides/vision-tools.html)（镜头选型 / Modbus 四字节序换算 / RTU CRC16 / 运动拖影与景深）
- **留言板（Giscus）**：[https://hahaaixuexi.github.io/cblog/#guestbook](https://hahaaixuexi.github.io/cblog/#guestbook)
- **生活与随记（独立子页）**：[https://hahaaixuexi.github.io/cblog/life.html](https://hahaaixuexi.github.io/cblog/life.html)（生活指南 / 旅行足迹 / 名山大川）

## ✨ 项目简介

这是一个**零构建、纯原生 HTML + CSS + JavaScript** 的静态个人作品集与技术博客，托管于 GitHub Pages。主站聚焦求职与技术展示，生活类内容拆分至独立子页 `life.html`，互不干扰。

### 核心亮点

- **简历视角 Hero**：提炼 4 项核心交付指标（`全链路交付`、`±0.15 mm`、`120 件/分`、`2~3 天`），提供在线工具箱直达、一键复制邮箱、GitHub 链接与专用 `@media print` 导出 PDF 简历。
- **5 个核心脱敏工业视觉项目 + 4 个 VisionMaster 快交付小工位案例**：覆盖汽车内饰件视觉引导贴合、IC 引脚缺陷检测（SOP-28）、锂电极片涂布在线检测、精密零件多视角在线尺寸测量、电子连接件快交付工位，以及读码 OCR / 线束防呆 / 背光计数 / 胶路密封圈检测工位；核心卡片配有 **核心 KPI 标签条 + 脱敏 SVG 系统架构流程图**。
- **24 张技术栈速查卡片**：支持 5 大分类筛选（工业视觉 / 深度学习与 AI / 上位机开发 / 工业通讯 / 基础与运维）、命令关键词搜索与 `#tech-<id>` 深链分享。
- **12 篇技术文章**：涵盖工业视觉打光抗反光、C# 与 PLC 通讯稳定性、Halcon / VisionMaster 深度学习、VisionPro 二次开发、YOLO11 边缘部署、Linux 与 MySQL 速查；支持分类筛选、全文检索、自动文内目录、上一篇/下一篇切换及 `#article-<id>` 深链。
- **视觉工程师在线工具箱**（`guides/vision-tools.html`）：离线纯前端实现相机/镜头选型计算（含光路 SVG 示意）、Modbus 32 位四字节序双向换算、RTU CRC16 校验码生成与报文拆解、运动拖影与景深估算。
- **体验与工程细节**：亮/暗主题无闪烁切换（主站与子页共享 `localStorage.theme`）、One Dark 语法高亮、代码一键复制、Giscus 留言板主题联动、Vercount PV/UV 访问统计、无障碍键盘导航与完整 SEO 元数据（OG / Twitter Card / JSON-LD / sitemap.xml）。

## 📂 目录结构

```
cblog/
├── index.html              # 主站：求职作品集 & 技术博客（Hero / 经历 / 项目 / 技术栈 / 文章 / 教育 / 留言板）
├── life.html               # 独立子页：生活指南入口、旅行足迹（本地软锁）与 271 处名山大川检索
├── guides/                 # 独立交互页面
│   ├── vision-tools.html   # 视觉工程师在线工具箱（镜头选型 / Modbus / CRC16 / 拖影与景深）
│   ├── tax.html            # 买东西要交多少税
│   ├── health.html         # 日常健康指南
│   ├── taidiao.html        # 台钓调漂指南
│   ├── solar.html          # 小功率太阳能入门
│   └── swim.html           # 游泳入门指南
├── og-cover.png            # 社交分享封面（1200×630）
├── robots.txt              # 搜索引擎抓取规则
├── sitemap.xml             # 站点地图
└── README.md               # 项目说明文档
```

## 🛠️ 技术栈覆盖

`VisionPro` `HALCON` `Halcon 深度学习` `VisionMaster` `VM 深度学习` `C#` `WinForm` `WPF (MVVM)` `C++` `Modbus TCP/RTU` `西门子 S7` `欧姆龙 FINS` `TCP Socket` `海康相机` `相机 · 镜头 · 光源` `正运动 ZMC` `YOLO` `Python` `Linux` `MySQL` `Git` `Docker` `香橙派` `XShell`

## 📝 技术文章列表（12 篇）

| # | 日期 | 分类 | 标题 |
|---|:----:|:----:|------|
| 1 | 2026-12-26 | 机器视觉 | [工业视觉打光与抗反光实战：低角度条形光、正交偏振与频闪](https://hahaaixuexi.github.io/cblog/#article-11) |
| 2 | 2026-12-26 | 机器视觉 | [C# 上位机与 PLC 通讯稳定性设计：Modbus 字节序、防重入与断线重连](https://hahaaixuexi.github.io/cblog/#article-12) |
| 3 | 2026-12-25 | 深度学习 | [Halcon 深度学习实战：分类、分割、异常检测与 C# 部署](https://hahaaixuexi.github.io/cblog/#article-9) |
| 4 | 2026-12-25 | 深度学习 | [VisionMaster 深度学习落地：传统定位 + DL 缺陷检测混合方案](https://hahaaixuexi.github.io/cblog/#article-10) |
| 5 | 2026-10-26 | 机器视觉 | [Halcon 常用算子速查：从 Blob 分析到模板匹配](https://hahaaixuexi.github.io/cblog/#article-7) |
| 6 | 2026-10-22 | 机器视觉 | [VisionPro 二次开发入门：ToolBlock 脚本与 .NET 上位机](https://hahaaixuexi.github.io/cblog/#article-8) |
| 7 | 2026-10-09 | AI 工具 | [主流 Agent 工具介绍](https://hahaaixuexi.github.io/cblog/#article-1) |
| 8 | 2026-10-09 | AI 工具 | [国内外主流大模型介绍](https://hahaaixuexi.github.io/cblog/#article-2) |
| 9 | 2026-06-15 | 机器视觉 | [YOLO11 在边缘设备上的部署实践](https://hahaaixuexi.github.io/cblog/#article-3) |
| 10 | 2026-05-20 | 机器视觉 | [VisionPro 实践：PMAlign 模板匹配与 Blob 检测流程](https://hahaaixuexi.github.io/cblog/#article-4) |
| 11 | 2026-04-08 | 工程基础 | [AI 开发者必备的 Linux 命令行技巧](https://hahaaixuexi.github.io/cblog/#article-5) |
| 12 | 2026-03-12 | 工程基础 | [MySQL 实用速查：数据类型、常用语句与增删改查](https://hahaaixuexi.github.io/cblog/#article-6) |

## 🚀 本地运行与部署

```bash
# 克隆仓库
git clone https://github.com/hahaaixuexi/cblog.git
cd cblog

# 本地预览（也可直接双击 index.html 打开）
python -m http.server 8080
# 访问 http://localhost:8080
```

推送到 `main` 分支后，GitHub Pages 会自动完成构建与发布。

## 👤 关于作者

**程龙** — 机器视觉应用工程师（本科 · 河南工学院 · 人工智能）

专注工业机器视觉方案选型、算法调试、C# 上位机开发与产线设备通讯联调。

- 📧 邮箱：`cheng66da@163.com`
- 💻 GitHub：[https://github.com/hahaaixuexi/cblog](https://github.com/hahaaixuexi/cblog)
- 🌐 在线主页：[https://hahaaixuexi.github.io/cblog/](https://hahaaixuexi.github.io/cblog/)

## 📄 License

MIT License
