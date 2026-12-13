<p align="center">
  <img src="../assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# @trapar-waves/vue-tailwind

[![npm version](https://img.shields.io/npm/v/@trapar-waves/vue-tailwind)](https://www.npmjs.com/package/@trapar-waves/vue-tailwind)
[![npm downloads](https://img.shields.io/npm/dm/@trapar-waves/vue-tailwind)](https://www.npmjs.com/package/@trapar-waves/vue-tailwind)
[![License](https://img.shields.io/github/license/Trapar-waves/vue-tailwind)](https://github.com/Trapar-waves/vue-tailwind/blob/main/LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/Trapar-waves/vue-tailwind)](https://github.com/Trapar-waves/vue-tailwind/commits/main)
[![CI Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/vue-tailwind/release.yml?label=CI)](https://github.com/Trapar-waves/vue-tailwind/actions/workflows/release.yml)
[![Renovate](https://img.shields.io/badge/renovate-enabled-blue)](https://renovatebot.com/)

[English](../README.md) | [日本語](./README-JP.md) | [Русский язык](./README-RU.md)

> 基于 Rsbuild 的极简 Vue 3 + Tailwind CSS 4 启动模板。

![Vue Tailwind](../assets/readme/hero.svg)

![Vue Tailwind 预览](../assets/readme/preview.jpeg)

## 🚀 在线演示

[trapar-waves.github.io/vue-tailwind](https://trapar-waves.github.io/vue-tailwind/)

![Features](../assets/readme/headers/features.svg)

- **Vue 3**: 利用 Vue 的最新特性构建用户界面。
- **Tailwind CSS v4**: 实用优先的 CSS 框架，用于快速 UI 开发。
- **TypeScript**: 强类型检查，提升代码质量和开发体验。
- **Rsbuild**: 快速高效的现代 Web 开发构建工具。
- **@vueuse/core**: 重要的 Vue 组合式 API 工具集。
- **Iconify 集成**: 通过 Tailwind CSS 轻松使用 Iconify 图标。
- **ESLint & Antfu 配置**: 强制代码风格和最佳实践。
- **PostCSS**: 使用 `@tailwindcss/postcss` 实现最佳的 Tailwind 集成。

![Tech Stack](../assets/readme/headers/tech-stack.svg)

- **框架**: [Vue 3](https://v3.vuejs.org/)
- **样式**: [Tailwind CSS v4](https://tailwindcss.com/)
- **状态管理**: [VueUse](https://vueuse.org/)
- **构建工具**: [Rsbuild](https://rsbuild.dev/)
- **语言**: [TypeScript](https://www.typescriptlang.org/)
- **代码检查**: [ESLint](https://eslint.org/) 与 [Antfu's Config](https://github.com/antfu/eslint-config)
- **图标**: [Iconify](https://iconify.design/) 与 [Tailwind 插件](https://docs.iconify.design/)

完整依赖列表参见 [package.json](../package.json)。

![Getting Started](../assets/readme/headers/getting-started.svg)

### 前提条件

- Node.js >= 24
- pnpm、npm 或 bun

### 安装

```bash
pnpm create trapar-waves
```

其他包管理器：

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

接着选择 `vue-tailwind` 模板，用 `pnpm install` 安装依赖，再用 `pnpm dev` 启动。

### GitHub Pages

推送匹配 `v*` 的版本标签会触发 [`.github/workflows/pages.yml`](../.github/workflows/pages.yml)：它以 `BASE_PATH=/<repository-name>/` 构建，把 `dist/index.html` 复制为 `dist/404.html` 以支持 SPA 路由，然后部署到 GitHub Pages。在仓库 **Settings → Pages** 中把 **Source** 设为 **GitHub Actions** 即可。

```bash
BASE_PATH=/vue-tailwind/ pnpm run build && pnpm preview
```

PowerShell:

```powershell
$env:BASE_PATH="/vue-tailwind/"; pnpm run build; pnpm preview
```

### 开发

```bash
pnpm dev
```

### 构建

```bash
pnpm build
```

### 预览

```bash
pnpm preview
```

### 代码检查

```bash
pnpm lint
```

![Project Structure](../assets/readme/headers/project-structure.svg)

```
├── src/                # 源代码
│   ├── App.vue         # 根组件
│   ├── index.css       # 全局样式（Tailwind 导入）
│   └── index.ts        # 入口点
├── assets/             # README 视觉资源
├── rsbuild.config.ts   # Rsbuild 配置
├── tsconfig.json       # TypeScript 配置
├── eslint.config.js    # ESLint 配置
└── package.json        # 项目依赖和脚本
```

## 🧹 使用清单

- [ ] 修改 `package.json` 的 `name` 与 `description`
- [ ] 替换页面标题与 favicon
- [ ] 修改 `LICENSE` 中的版权持有人
- [ ] 删除 `release.yml`（会发布到 npm）与不需要的 `pages.yml`
- [ ] 部署到子路径时设置 `BASE_PATH`
- [ ] 清掉示例数据

## 🧭 选哪个

| 模板 | 适用场景 |
|---|---|
| React Tailwind | 需要最小的 React + Tailwind 基座 |
| React Mantine Tailwind | 需要现成的 Mantine 组件与 Tailwind 工具类 |
| React TanStack | 需要类型安全路由与服务端状态缓存 |
| React Ant Design Pro | 需要企业级中后台骨架 |
| React Three MapLibre | 需要基于 MapLibre 的 3D 地图 |
| React VisGL MapLibre | 需要 Deck.gl 大规模地理可视化 |
| Vue Tailwind | 需要最小的 Vue 3 基座 |
| CLI Template | 需要带打包与彩色日志的 Node CLI |
| LLM Template | 需要带测试的类型化 AI 应用 |

![Contributing](../assets/readme/headers/contributing.svg)

欢迎贡献！您可以通过以下方式参与：

1. Fork 本仓库
2. 创建功能分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'Add some amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 发起 Pull Request

请确保您的代码遵循项目风格指南并通过所有测试。

![License](../assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 作者

- **Rikka：** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub 主页：** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 链接

- **仓库：** https://github.com/Trapar-waves/vue-tailwind
- **Issues：** https://github.com/Trapar-waves/vue-tailwind/issues
- **网站：** https://trapar-waves.github.io/website/
- **文档：** https://trapar-waves.github.io/website/docs/

---

名字取自《交响诗篇》中的 trapar 波——我们只是造一些能乘上它们的模板。
