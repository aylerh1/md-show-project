# 项目经验总结

## 一、项目经验总结

### （1）项目介绍
本项目是一个基于 React 19、TypeScript 和 Vite 构建的 Markdown 多文档动态展示与查看器系统。主要解决前端在展示多个静态 Markdown 文档时需手动编码注册、增删文件维护成本高及缺乏异步加载容灾机制的问题。
输入与数据流动：构建与开发阶段通过 Node.js 预处理脚本扫描 `public/md_files` 目录下的 `.md` 文件并自动生成 `index.json` 索引；运行时通过自定义 Hook (`useMdFiles`) 优先以 HTTP Fetch 异步并发获取索引及 Markdown 原文，加载失败时自动降级采用 Vite 的 `import.meta.glob` 引擎批量载入模块。
输出：通过 Ant Design 的 Tabs 选项卡组件实时绑定文档列表，结合 `react-markdown` 解析渲染为结构化的 DOM 视图。

### （2）总体技术架构
采用现代 SPA 前端架构与构建预处理链：
- 前端核心：React 19 + TypeScript 5.8
- 构建与开发工具：Vite 6 + Node.js (fs/path 预处理脚本)
- UI 组件库与样式：Ant Design 4 (Tabs) + Vanilla CSS 模块
- Markdown 渲染引擎：react-markdown 10 + marked 15
- 数据加载层：Custom Hook (`useMdFiles`) + Fetch API + Vite `import.meta.glob` 降级策略

### （3）总体功能架构
- 自动化文件扫描与索引生成模块：构建期通过 Node.js 提取 `.md` 文件元数据并完成优先级排序（README 优先）。
- 多源容灾异步加载模块：运行时具备 Fetch 动态加载索引与 Vite 原生模块扫描双通道机制。
- 卡片式多标签切换模块：基于 Ant Design Tabs 实现多文档无缝卡片式切换与默认首视图自动选中。
- Markdown 语法解析渲染模块：实时解析 Markdown 文本为 HTML DOM 结构。

### （4）项目优点
- 零手动配置扩展：新增 `.md` 文档只需放入指定目录，构建/开发服务自动扫描注册，极大降低运维成本。
- 双通道加载高可用：设计 Fetch 静态索引与 Vite `import.meta.glob` 运行时降级加载双重保障，适配多种部署环境。
- 解耦与类型安全：基于 TypeScript 严格模式定义接口，Custom Hook 实现数据获取与 UI 渲染彻底解耦。

### （5）项目缺点
- 大文本并发带宽占用：初始化时并发请求所有文档全文，文档量大时可能产生较多网络请求与内存开销。
- 语法扩展较单一：仅支持基础 Markdown 解析，尚未集成 GFM 表格扩展、KaTeX 公式及代码高亮插件。

---

## 二、项目经验的简历式总结

- **项目名称**：md-show-project (Markdown多文档动态展示与查看器系统)
- **担任角色**：核心开发者（负责总体架构设计和核心算法优化）
- **时间段**：2025年6月 - 2025年7月
- **项目描述**：
  本项目是一个基于 Vite 6、React 19 和 TypeScript 构建的高效 Markdown 多文档卡片式查看系统。为解决静态文档展示需手动配置路由或组件硬编码的维护痛点，设计并实现了基于 Node.js (`fs`/`path`) 的 `predev/prebuild` 自动化文件索引生成机制，在编译阶段自动提取 `public/md_files` 元数据生成 `index.json`；前端封装 Custom Hook (`useMdFiles`)，采用 Fetch 异步加载与 Vite `import.meta.glob` 模块级动态匹配的双通道容灾策略；UI 层接入 Ant Design (`Tabs`) 组件与 `react-markdown` 转换引擎，实现多文档实时解析与流畅的卡片式标签切换体验。
- **项目业绩**：
  - 研发 Node.js 构建预处理脚本，实现静态 Markdown 文档自动化扫描与索引排序，消除了人工注册文档的重复劳动。
  - 架构 Fetch 异步请求与 Vite `import.meta.glob` 的容灾双通道加载模式，保障了开发模式与生产部署环境下的加载高可用性。
  - 运用 TypeScript 5.8 严格类型定义与自定义 Hook 封装，实现数据逻辑与视图组件的解耦，大幅提升代码复用率与维护效率。

---

## 三、项目经验的一句话总结

基于React、Vite与Node.js的Markdown多文档展示系统：以MD和JSON格式为中心，实现静态文档自动索引与卡片式标签预览，主要解决多文档前端手动配置繁琐与加载缺乏回退机制的问题。
