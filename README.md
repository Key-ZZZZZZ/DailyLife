<p align="center">
  <img src="https://img.shields.io/badge/版本-1.0-c2623a?style=flat-square" alt="version"/>
  <img src="https://img.shields.io/badge/许可-MIT-4a9670?style=flat-square" alt="license"/>
  <img src="https://img.shields.io/badge/部署-Vercel-000000?style=flat-square&logo=vercel" alt="deploy"/>
  <img src="https://img.shields.io/badge/无需后端-纯前端-d4843f?style=flat-square" alt="frontend only"/>
</p>

<h1 align="center">日迹 — 让每一天都有意义</h1>

<p align="center">
  一款轻量、优雅的每日任务管理与复盘工具。<br/>
  无需注册、无需下载、打开即用，帮助你规划每一天、专注每一刻、沉淀每一步成长。
</p>

<p align="center">
  <a href="#-快速开始">快速开始</a> · 
  <a href="#-核心功能">核心功能</a> · 
  <a href="#-使用指南">使用指南</a> · 
  <a href="#-部署">部署</a> · 
  <a href="#-常见问题">常见问题</a>
</p>

---

## 🌟 项目简介

**日迹**是一个面向个人的每日效率工具，围绕「计划 → 专注 → 复盘」三步闭环设计，帮助用户养成高效的一天。

- **零门槛**：纯前端单页应用，无需注册账号，打开浏览器即可使用
- **隐私优先**：所有数据保存在浏览器本地（localStorage），不上传任何服务器
- **极致轻量**：单个 HTML 文件，无框架依赖，加载速度极快

---

## ✨ 核心功能

### 📋 今日计划

管理每天的待办任务，支持三级优先级标记：

| 优先级 | 标记 | 含义 |
|--------|------|------|
| 🔴 重要 | 红色 | 今天必须完成 |
| 🟡 普通 | 黄色 | 正常安排 |
| 🟢 可推迟 | 绿色 | 有时间再做 |

- 快速添加任务（支持 `Enter` 键快捷添加）
- 实时显示完成进度
- 已完成任务折叠收纳，保持界面清爽

### ⏱ 番茄专注

内置番茄钟计时器，帮助你进入深度专注状态：

- **多种时长预设**：25 分钟 / 45 分钟 / 15 分钟
- **可视化计时环**：直观显示剩余时间
- **关联任务**：从今日任务中选择专注对象
- **专注记录**：自动记录每次专注的时长和完成时间
- **番茄计数**：累计今日番茄数，可视化你的专注投入

### 📝 今日复盘

每天花 5 分钟，回顾和沉淀：

- **今日数据总览**：任务完成数、专注时长、完成率、番茄数一目了然
- **心情记录**：用表情记录今天的心情（😩 😕 😐 🙂 😄）
- **结构化反思**：
  - ✦ 今天做得好的
  - ↗ 明天可以改进的
  - ◎ 明日计划预告

### 📊 统计看板

用数据看见自己的进步：

- **本周完成率柱状图**：直观展示一周内每天的任务完成情况
- **连续打卡天数**：记录你的坚持
- **历史复盘回顾**：翻阅过往每天的心情与感悟

---

## 📖 使用指南

### 第一步：列出今日计划（早晨）

1. 打开日迹，点击 **「开始今天的清单」**
2. 在输入框中写下今天要做的事情
3. 点击优先级按钮，为任务标记重要程度
4. 点击 **「添加」** 或按 `Enter` 键添加任务
5. 建议每天列出 **3~5 件**最重要的事

### 第二步：番茄专注（白天）

1. 切换到 **「专注」** 页面
2. 从下拉菜单中选择要专注的任务
3. 选择专注时长（推荐 25 分钟）
4. 点击 **「开始」**，进入专注模式
5. 完成后回到计划页面，勾选已完成的任务

### 第三步：复盘沉淀（晚上）

1. 切换到 **「复盘」** 页面
2. 查看今日数据总览
3. 选择今天的心情
4. 填写做得好的地方、可以改进的地方、明天的计划
5. 点击 **「保存今日复盘」**

### 第四步：查看统计（随时）

切换到 **「统计」** 页面，查看本周完成率趋势和连续打卡天数，回顾历史复盘记录。

---

## 🚀 部署

### 方式一：直接打开

双击 `index.html` 文件即可在浏览器中使用（本地使用）。

### 方式二：Vercel 部署（推荐）

1. Fork 本仓库到你的 GitHub 账号
2. 登录 [Vercel](https://vercel.com)，点击 **New Project**
3. 导入你 Fork 的仓库
4. 无需任何配置，直接点击 **Deploy**
5. 部署完成后即获得一个公网访问地址

### 方式三：GitHub Pages

1. 进入仓库 **Settings** → **Pages**
2. Source 选择 **main** 分支
3. 保存后等待几分钟，即可通过 `https://你的用户名.github.io/仓库名/` 访问

### 方式四：Netlify

1. 登录 [Netlify](https://netlify.com)，拖拽项目文件夹上传
2. 自动部署，获得公网地址

---

## 🔧 技术栈

| 类别 | 技术 |
|------|------|
| 结构 | 纯 HTML5 单文件 |
| 样式 | 原生 CSS（CSS Variables、Grid、Flexbox、动画） |
| 逻辑 | 原生 JavaScript（ES6+、async/await） |
| 存储 | 浏览器 localStorage |
| 字体 | Google Fonts（Lora、Noto Serif SC、Noto Sans SC、JetBrains Mono） |
| 依赖 | **无任何第三方依赖** |

---

## ❓ 常见问题

<details>
<summary><b>数据保存在哪里？安全吗？</b></summary>
<br/>
所有数据保存在你的浏览器本地存储（localStorage）中，不会上传到任何服务器。数据完全属于你自己，只有你能看到。
</details>

<details>
<summary><b>换了浏览器或设备后数据还在吗？</b></summary>
<br/>
由于数据存储在浏览器本地，更换浏览器或设备后数据不会自动同步。建议固定使用同一个浏览器访问。
</details>

<details>
<summary><b>清除浏览器缓存会丢失数据吗？</b></summary>
<br/>
会的。清除浏览器数据（特别是「网站数据」或「本地存储」）会导致日迹数据丢失。请谨慎操作。
</details>

<details>
<summary><b>支持手机使用吗？</b></summary>
<br/>
支持。日迹采用响应式设计，可以在手机浏览器中正常使用。建议将网页添加到手机主屏幕，获得类似 App 的体验。
</details>

<details>
<summary><b>可以离线使用吗？</b></summary>
<br/>
首次加载需要网络（加载 Google 字体）。加载完成后，核心功能可以离线使用。
</details>

---

## 📁 项目结构

```
Daily Life/
├── index.html    # 应用主文件（HTML + CSS + JS 全部内联）
└── README.md     # 项目说明文档
```

---

## 🤝 参与贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建你的功能分支：`git checkout -b feature/your-feature`
3. 提交你的修改：`git commit -m 'Add your feature'`
4. 推送到分支：`git push origin feature/your-feature`
5. 提交 Pull Request

---

## 📄 开源许可

本项目采用 [MIT License](LICENSE) 开源许可证。

---

<p align="center">
  <b>日迹</b> — 让每一天都有意义<br/>
  <sub>用最简单的方式，过最有章法的一天</sub>
</p>
