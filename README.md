# 程 龙 - 个人技术博客 🚀

> AI & 机器视觉方向 · 机器视觉应用工程师

[![GitHub](https://img.shields.io/badge/GitHub-hahaaixuexi%2Fcblog-black?logo=github)](https://github.com/hahaaixuexi/cblog) [![HTML5](https://img.shields.io/badge/-HTML5-E34F26?logo=html5&logoColor=white)]() [![CSS3](https://img.shields.io/badge/-CSS3-1572B6?logo=css3&logoColor=white)]() [![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?logo=javascript&logoColor=black)]()

## ✨ 简介

这是一个纯 **HTML + CSS + JavaScript** 实现的单页面个人技术博客，无需任何构建工具或后端服务，直接打开 `index.html` 即可运行。

- 🎨 精心设计的 UI，支持**亮色 / 暗色模式**切换
- 📱 全响应式布局，适配桌面端、平板、手机
- ⚡ 首屏加载快，无框架依赖
- 🔍 技术栈卡片交互式展示，点击查看详细命令速查

## 🌐 在线访问

直接访问 [https://hahaaixuexi.github.io/cblog/](https://hahaaixuexi.github.io/cblog/)（GitHub Pages 自动部署，支持亮色 / 暗色模式与移动端适配），或直达：

- [视觉工程师在线工具箱](https://hahaaixuexi.github.io/cblog/guides/vision-tools.html)（镜头选型 / Modbus 字节序换算 / RTU CRC16 / 拖影与景深）
- [留言板](https://hahaaixuexi.github.io/cblog/#guestbook)（Giscus · GitHub Discussions）

## 🛠️ 技术栈

本博客自身使用的技术：

| 技术 | 用途 |
|------|------|
| HTML5 | 页面结构 |
| CSS3 | 样式、动画、响应式布局、暗色模式 |
| JavaScript (原生) | 交互逻辑：弹窗、阅读进度条、滚动动画、代码高亮 |

博客内容覆盖的技术领域：

`Linux` `MySQL` `Git` `Python` `YOLO` `VisionPro` `Halcon` `Halcon 深度学习` `VisionMaster` `VM 深度学习` `C++` `C#` `WinForm` `WPF` `Modbus` `西门子 S7` `欧姆龙 FINS` `TCP Socket` `海康相机` `相机 · 镜头 · 光源` `正运动 ZMC` `Docker` `香橙派` `XShell`

## ✅ 功能特性

### 页面功能

- **Hero 区域** — 渐变文字头像 + 脉冲动画 + 网格背景装饰 + 一键「打印 / 导出简历」（专用 `@media print` 样式）
- **技术文章板块** — 10 篇文章卡片，收敛为 4 大类（深度学习 / 机器视觉 / AI 工具 / 工程基础）筛选 + 全文关键词搜索；弹窗内自动生成文内目录、支持上一篇 / 下一篇切换与 `#article-<id>` 深链
- **工作经历时间线** — 展示公司、岗位与职责（视觉方案、算法应用、上位机开发、设备联调）
- **教育经历** — 按简历公开展示：河南工学院 · 人工智能 · 本科 · 2020.09—2024.06
- **项目经历** — 左侧彩色装饰条的项目卡片，覆盖 5 个机器视觉项目
- **技术栈网格** — 24 个技术卡片，支持 5 类筛选（工业视觉 / 深度学习与 AI / 上位机开发 / 工业通讯 / 基础与运维）+ 命令关键词搜索 + `#tech-<id>` 深链分享
- **视觉工程师在线工具箱** — 独立页面 `guides/vision-tools.html`：相机/镜头选型计算器、Modbus 32 位四字节序双向换算、RTU CRC16 校验码与报文拆解、运动拖影与景深估算
- **生活指南** — 5 张入口卡片，新标签页打开 `guides/` 下的独立长文页面
- **旅行足迹** — 去过的按时间线排、准备去的排成清单，**页面上带输入框可直接添加/删除**，改动存在浏览器里；进区块要先输访问密码（见下节）
- **名山大川** — 271 处中国名山、名川与各地热门景点，支持按类别（名山 74 / 名川 31 / 热门景点 166）、地区（跨省双匹配）、关键词筛选与一键重置，每页 30 条分页加载
- **留言板 & 访问统计** — 基于 Giscus（GitHub Discussions）支持亮/暗主题同步切换，页脚集成 Vercount PV/UV 统计
- **导航栏** — 精简 8 项入口（`生活 ▾` 下拉收纳指南/旅行/名山）+ 毛玻璃效果 + 滚动时阴影变化 + 自动高亮当前位置 + 窄屏折叠菜单
- **阅读进度条** — 页面顶部显示当前阅读进度

### 交互细节

- 🌙 一键切换亮色 / 暗色主题
- 📖 文章阅读时长估算（"约 X 分钟阅读"）
- 🏷️ 代码块自动语言检测标签（Python / SQL / C++ / C# / XAML / XML / Halcon / Bash / Git / Docker）
- 📋 代码块一键复制按钮
- 🔤 代码块语法高亮（One Dark 配色方案）
- 🔗 社交分享按钮（微博 / Twitter / 复制链接）
- ↩️ 返回顶部按钮（滚动后出现）
- ♿ 无障碍支持（Skip-link 键盘跳转、文章卡片可 Tab 聚焦 + 回车打开、弹窗关闭后不残留焦点）
- 🎯 文章卡片按 `data-article-id` 绑定内容，不再依赖 DOM 顺序

### SEO 与性能

- ✅ Semantic HTML 语义化标签
- ✅ Open Graph + Twitter Card 元数据
- ✅ 内联 SVG Favicon（零请求）
- ✅ Canonical URL（指向真实可访问的 GitHub Pages 地址）
- ✅ JSON-LD 结构化数据（Person Schema）
- ✅ robots.txt + sitemap.xml
- ✅ 系统字体栈，无需网络字体请求（零外部字体请求）

## 📂 目录结构

```
cblog/
├── index.html          # 博客主文件（单文件：HTML + CSS + JS 全在里面）
├── guides/             # 独立子页面（生活指南 + 视觉工程师工具箱）
│   ├── vision-tools.html # 视觉工程师在线工具箱（镜头选型 / Modbus / CRC16 / 景深拖影）
│   ├── tax.html        # 买东西要交多少税
│   ├── health.html     # 日常健康指南
│   ├── taidiao.html    # 台钓调漂指南
│   ├── solar.html      # 小功率太阳能入门
│   └── swim.html       # 游泳入门指南
├── og-cover.png        # 社交分享封面（1200×630，Open Graph 用）
├── robots.txt          # 搜索引擎抓取规则
├── sitemap.xml         # 站点地图
└── README.md           # 本文件
```

主体是单个自包含的 `index.html`；`guides/` 下是 5 篇同样自包含的独立页面（各有自己的样式和脚本，不共享 `index.html` 的 CSS/JS）；`og-cover.png`、`robots.txt`、`sitemap.xml` 是部署用的静态资源，不参与页面渲染逻辑。

## 🚀 本地运行

```bash
# 方式一：直接双击 index.html 在浏览器中打开

# 方式二：用本地服务器（推荐，避免部分浏览器安全限制）
# Python
python -m http.server 8080
# 然后访问 http://localhost:8080

# Node.js
npx serve .
# 然后访问 http://localhost:3000
```

## ☁️ 部署

### GitHub Pages

1. Fork 或 Clone 本仓库
2. 将修改后的 `index.html` 推送到 `main` 分支
3. 进入仓库 Settings → Pages → Source 选 `Deploy from a branch` → Branch 选 `main` → Save
4. 几分钟后即可通过 `https://你的用户名.github.io/cblog/` 访问

### 腾讯云 EdgeOne（CDN 加速）

1. 在腾讯云控制台创建 EdgeOne 站点
2. 源站地址配置为 GitHub Pages 地址
3. 绑定自定义域名，CNAME 指向 EdgeOne 分配的地址
4. 开启 HTTPS 和缓存优化

详细配置步骤见仓库 Wiki 或联系作者。

## 🔄 更新博客

```bash
# 1. 克隆仓库（如果还没有）
git clone https://github.com/hahaaixuexi/cblog.git
cd cblog

# 2. 修改 index.html（用编辑器直接改，或用我帮你改）

# 3. 提交并推送
git add index.html
git commit -m "更新了什么内容"
git push origin main

# 4. GitHub Pages 会自动部署（通常 1~2 分钟生效）
```

## 📝 文章列表

单页博客，点文章卡片即可在弹窗中阅读全文（下方链接跳到站内「技术文章」区块）。

| # | 日期 | 分类 | 标题 |
|---|:----:|:----:|------|
| 1 | 2026-12-25 | 深度学习 | [Halcon 深度学习实战：分类、分割、异常检测与 C# 部署](#article-9) |
| 2 | 2026-12-25 | 深度学习 | [VisionMaster 深度学习落地：传统定位 + DL 缺陷检测混合方案](#article-10) |
| 3 | 2026-10-26 | 机器视觉 | [Halcon 常用算子速查：从 Blob 分析到模板匹配](#article-7) |
| 4 | 2026-10-22 | 机器视觉 | [VisionPro 二次开发入门：ToolBlock 脚本与 .NET 上位机](#article-8) |
| 5 | 2026-10-09 | AI 工具 | [主流 Agent 工具介绍](#article-1) |
| 6 | 2026-10-09 | AI 工具 | [国内外主流大模型介绍](#article-2) |
| 7 | 2026-06-15 | 机器视觉 | [YOLO11 在边缘设备上的部署实践](#article-3) |
| 8 | 2026-05-20 | 机器视觉 | [VisionPro 新手入门：从零搭建硬币检测系统](#article-4) |
| 9 | 2026-04-08 | 工程基础 | [AI 开发者必备的 Linux 命令行技巧](#article-5) |
| 10 | 2026-03-12 | 工程基础 | [MySQL 实用速查：数据类型、常用语句与增删改查](#article-6) |

## 📚 生活指南

技术之外的一些实用手册，都是**独立的完整页面**（自带样式与交互），放在 `guides/` 目录下，从首页「生活指南」区块点开，在新标签页阅读。

| # | 分类 | 标题 | 内容概要 |
|---|:----:|------|------|
| 1 | 财税 | [买东西要交多少税](guides/tax.html) | 一件商品含税价里的增值税、消费税、购置税、契税怎么算，附税率速查与税费计算器 |
| 2 | 健康 | [日常健康指南](guides/health.html) | 180cm / 75kg 男生的坐姿与桌椅高度、每日营养摄入基线、衣物换洗频率 |
| 3 | 垂钓 | [台钓调漂指南](guides/taidiao.html) | 浮漂当秤用：八个名词、灵钝坐标系、「调四钓二」七步法、鱼情调目起点表 |
| 4 | 折腾 | [小功率太阳能入门](guides/solar.html) | 从一块板子到一盏灯：板子 / 控制器 / 蓄电池 / 逆变器选型接线，300W 实战配置 |
| 5 | 运动 | [游泳入门指南](guides/swim.html) | 180cm / 75kg 从零开始的 12 周计划，主攻自由泳、保底蛙泳 |

> 这 5 篇原先是各自独立的单文件 HTML，为保留其自带的计算器、计时器、目录导航等交互，没有内联进 `index.html`，而是整体放进 `guides/` 并以卡片形式提供入口。

## 🧳 旅行足迹

首页「旅行足迹」区块分两块：**去过的地方**按时间线排、**准备去的地方**排成清单。整块内容默认上锁，输入访问密码后才显示。

解锁后在页面上直接填、直接删，不用改代码：

- **去过的地方** — 上面四个框：地名（必填）、时间、一句话、标签（逗号分隔），点「添加」就排进时间线最上面；
- **准备去的地方** — 地名（必填）+ 为什么想去，点「添加」；
- 每条卡片右下角有「删除」；
- 改动存在浏览器的 `localStorage`（键 `cblog.travel.data`），**同一浏览器刷新不丢**，换设备/清缓存就回到 `travelData` 的出厂内容；
- 想永久保存：点页面底部「复制数据」，把复制到的 `const travelData = {...};` 整段贴回 `index.html` 的 `travelData`，提交推送后所有人都能看到。

`travelData` 是"出厂数据"，源码里长这样：

```js
const travelData = {
  visited: [
    { place: "青岛", year: "2025 暑假", note: "第一次看海。", tags: ["毕业旅行", "海边"] }
  ],
  planned: [
    { place: "云南", note: "想沿洱海骑一次车。" }
  ]
};
```

| 字段 | 用在哪 | 说明 |
|------|--------|------|
| `place` | 两块都要 | 地名，必填 |
| `year` | `visited` | 时间，随便写（`"2025 暑假"`、`"2024 春"`），按写入顺序显示 |
| `note` | 两块都要 | 一句话备注，可省 |
| `tags` | `visited` | 标签数组，可省 |

两个计数徽章、空状态提示也都由同一段脚本渲染；没有记录时显示「在上面填个地名，点添加」的提示，而不是留白。所有写入的内容渲染时都过 `esc()` 转义，地名里带 `<` `&` `"` 不会破坏结构，也不会被当成 HTML 执行。

### 🔒 访问密码

旅行足迹默认上锁，进区块要先输入访问密码。解锁状态记在 `sessionStorage` 键 `cblog.travel.unlocked`，点「锁定」后两块内容一起回锁。顶部「教育经历」区块不加密、公开展示简历里的学历。密码不是明文存的，校验全在浏览器本地做：

- 密码以 SHA-256 摘要写在 `index.html` 的 `TRAVEL_PWD_HASH` 常量里；
- 解锁状态记在 `sessionStorage`（键名 `cblog.travel.unlocked`），所以**刷新不用重输、关掉标签页就重新上锁**；
- 解锁后区块右上角有「锁定」按钮，可以手动立刻回锁。

换密码的步骤：把新密码做一次 SHA-256，取小写十六进制，替换 `TRAVEL_PWD_HASH` 的值即可。

```bash
# 生成新密码的 SHA-256（任一方式）
python -c "import hashlib;print(hashlib.sha256('你的新密码'.encode()).hexdigest())"
# 或
node -e "console.log(require('crypto').createHash('sha256').update('你的新密码').digest('hex'))"
```

> ⚠️ 这是一把**软锁**，不是内容加密。页面是纯静态站，数据本来就写在 `index.html` 里，会看源码或直接搜索文件的人仍然能拿到内容；它挡住的是随手点进来的访客。真要私密，得把这块数据挪到需要后端鉴权的地方。

## 👤 关于作者

**程龙** — 机器视觉应用工程师

专注于计算机视觉与 AI 应用开发，具备从模型训练到边缘部署的完整工程能力。

📧 cheng66da@163.com

## 📄 License

MIT License — 自由使用、修改、分发。

---

<p align="center">
  Built with ❤️ using pure HTML/CSS/JS · No frameworks, no build tools, no dependencies.
</p>
