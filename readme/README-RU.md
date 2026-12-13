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

[English](../README.md) | [中文](./README-CN.md) | [日本語](./README-JP.md)

> Минимальный стартовый шаблон Vue 3 + Tailwind CSS 4 на Rsbuild.

![Vue Tailwind](../assets/readme/hero.svg)

![Превью Vue Tailwind](../assets/readme/preview.jpeg)

## 🚀 Демо

[trapar-waves.github.io/vue-tailwind](https://trapar-waves.github.io/vue-tailwind/)

![Features](../assets/readme/headers/features.svg)

- **Vue 3**: Используйте последние возможности Vue для создания пользовательских интерфейсов.
- **Tailwind CSS v4**: CSS-фреймворк с подходом utility-first для быстрой разработки UI.
- **TypeScript**: Строгая типизация для лучшего качества кода и опыта разработки.
- **Rsbuild**: Быстрый и эффективный инструмент сборки для современной веб-разработки.
- **@vueuse/core**: Коллекция основных утилит композиции Vue.
- **Интеграция Iconify**: Легко используйте иконки из Iconify с Tailwind CSS.
- **ESLint & Конфигурация Antfu**: Принудительное соблюдение стиля кода и лучших практик.
- **PostCSS**: Обработка CSS с `@tailwindcss/postcss` для оптимальной интеграции Tailwind.

![Tech Stack](../assets/readme/headers/tech-stack.svg)

- **Фреймворк**: [Vue 3](https://v3.vuejs.org/)
- **Стилизация**: [Tailwind CSS v4](https://tailwindcss.com/)
- **Управление состоянием**: [VueUse](https://vueuse.org/)
- **Инструмент сборки**: [Rsbuild](https://rsbuild.dev/)
- **Язык**: [TypeScript](https://www.typescriptlang.org/)
- **Линтинг**: [ESLint](https://eslint.org/) с [конфигурацией Antfu](https://github.com/antfu/eslint-config)
- **Иконки**: [Iconify](https://iconify.design/) с [плагином Tailwind](https://docs.iconify.design/)

Полный список зависимостей смотрите в [package.json](../package.json).

![Getting Started](../assets/readme/headers/getting-started.svg)

### Предварительные требования

- Node.js >= 24
- pnpm, npm или bun

### Установка

```bash
pnpm create trapar-waves
```

Другие менеджеры пакетов:

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

Затем выберите шаблон `vue-tailwind`, установите зависимости через `pnpm install` и запустите `pnpm dev`.

### GitHub Pages

Отправка тега версии, соответствующего `v*`, запускает [`.github/workflows/pages.yml`](../.github/workflows/pages.yml): сборка идёт с `BASE_PATH=/<repository-name>/`, `dist/index.html` копируется в `dist/404.html` для SPA-роутинга, затем результат публикуется на GitHub Pages. В настройках репозитория **Settings → Pages** один раз укажите **Source** = **GitHub Actions**.

```bash
BASE_PATH=/vue-tailwind/ pnpm run build && pnpm preview
```

PowerShell:

```powershell
$env:BASE_PATH="/vue-tailwind/"; pnpm run build; pnpm preview
```

### Разработка

```bash
pnpm dev
```

### Сборка

```bash
pnpm build
```

### Предпросмотр

```bash
pnpm preview
```

### Линтинг

```bash
pnpm lint
```

![Project Structure](../assets/readme/headers/project-structure.svg)

```
├── src/                # Исходный код
│   ├── App.vue         # Корневой компонент
│   ├── index.css       # Глобальные стили (импорт Tailwind)
│   └── index.ts        # Точка входа
├── assets/             # Графика для README
├── rsbuild.config.ts   # Конфигурация Rsbuild
├── tsconfig.json       # Конфигурация TypeScript
├── eslint.config.js    # Конфигурация ESLint
└── package.json        # Зависимости и скрипты проекта
```

## 🧹 Чек-лист

- [ ] Измените `name` и `description` в `package.json`
- [ ] Замените заголовок страницы и favicon
- [ ] Укажите своего правообладателя в `LICENSE`
- [ ] Удалите `release.yml` (он публикует пакет в npm) и ненужный `pages.yml`
- [ ] Задайте `BASE_PATH`, если сайт разворачивается по подпути
- [ ] Удалите демонстрационные данные

## 🧭 Какой шаблон выбрать

| Шаблон | Когда выбирать |
|---|---|
| React Tailwind | нужен минимальный каркас React + Tailwind |
| React Mantine Tailwind | нужны готовые компоненты Mantine вместе с утилитами Tailwind |
| React TanStack | нужны типобезопасный роутинг и кэш серверного состояния |
| React Ant Design Pro | нужен корпоративный каркас админки или дашборда |
| React Three MapLibre | нужны 3D-карты на MapLibre |
| React VisGL MapLibre | нужна масштабная геовизуализация на Deck.gl |
| Vue Tailwind | нужен минимальный каркас Vue 3 |
| CLI Template | нужен CLI на Node с бандлингом и цветными логами |
| LLM Template | нужно типизированное AI-приложение с тестами |

![Contributing](../assets/readme/headers/contributing.svg)

Вклад приветствуется! Вот как вы можете поучаствовать:

1. Сделайте форк репозитория
2. Создайте ветку с функцией (`git checkout -b feature/amazing-feature`)
3. Зафиксируйте изменения (`git commit -m 'Add some amazing feature'`)
4. Отправьте изменения в ветку (`git push origin feature/amazing-feature`)
5. Откройте Pull Request

Убедитесь, что ваш код соответствует руководящим принципам по стилю проекта и проходит все тесты.

![License](../assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 Автор

- **Rikka:** [admin@rikka.cc](mailto:admin@rikka.cc)
- **Профиль GitHub:** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 Ссылки

- **Репозиторий:** https://github.com/Trapar-waves/vue-tailwind
- **Issues:** https://github.com/Trapar-waves/vue-tailwind/issues
- **Сайт:** https://trapar-waves.github.io/website/
- **Документация:** https://trapar-waves.github.io/website/docs/

---

Название вдохновлено волнами трапар из «Эврики 7» — мы просто делаем шаблоны, которые на них катаются.
