<div align="center">

# Skillfactory CI/CD

Учебный проект по настройке CI на GitHub Actions для React-приложения

[![Build CI](https://github.com/KreidaAntonReact/skillfactory_ci-cd/actions/workflows/build-and-lint.yaml/badge.svg)](https://github.com/KreidaAntonReact/skillfactory_ci-cd/actions/workflows/build-and-lint.yaml)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-11-F69220?logo=pnpm&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22-5FA04E?logo=nodedotjs&logoColor=white)

</div>

---

## 📑 Содержание

- [Выбранный проект](#-выбранный-проект)
- [Стек](#-стек)
- [Быстрый старт](#-быстрый-старт)
- [CI: workflow Build CI](#-ci-workflow-build-ci)
  - [События-триггеры](#события-триггеры)
  - [Схема пайплайна](#схема-пайплайна)
  - [Джоба lint](#джоба-lint)
  - [Джоба build](#джоба-build)
  - [Composite action init](#composite-action-init)
  - [Используемые GitHub Actions](#используемые-github-actions)

---

## 📦 Выбранный проект

Стартовое SPA-приложение на **React**, созданное из шаблона Vite `react-ts`. Приложение состоит из одной страницы со счётчиком и собирается в статические файлы в папку `dist/`.

## 🛠 Стек

| Категория | Технологии |
| :-- | :-- |
| **UI-библиотека** | React 19, React DOM 19 |
| **Язык** | TypeScript 6 |
| **Сборщик и dev-сервер** | Vite 8, `@vitejs/plugin-react` |
| **Линтинг** | ESLint 10, `typescript-eslint`, `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh` |
| **Пакетный менеджер** | pnpm 11 |
| **Среда выполнения** | Node.js 22 |
| **CI** | GitHub Actions |

## 🚀 Быстрый старт

```bash
pnpm install   # установка зависимостей
pnpm dev       # запуск dev-сервера
```

| Скрипт | Что делает |
| :-- | :-- |
| `pnpm dev` | Запуск dev-сервера |
| `pnpm lint` | Проверка кода ESLint |
| `pnpm build` | Проверка типов (`tsc -b`) и production-сборка (`vite build`) |
| `pnpm preview` | Локальный просмотр собранной версии |

---

## ⚙️ CI: workflow `Build CI`

> Файл workflow: [`.github/workflows/build-and-lint.yaml`](.github/workflows/build-and-lint.yaml)

### События-триггеры

| Событие | Ветка |
| :-- | :-- |
| `push` | `main` |
| `pull_request` | `main` |

### Схема пайплайна

Workflow состоит из двух джоб, которые выполняются **последовательно** на раннере `ubuntu-latest`: `build` запускается только после успешного завершения `lint` (`needs: lint`).

```mermaid
flowchart LR
    T(["push / pull_request<br/>в main"]) --> L["🔍 lint"]
    L -- "needs: lint" --> B["🏗 build"]
    B --> A[("📦 artifact project<br/>./dist/")]
```

### Джоба `lint`

Проверяет код линтером.

| # | Шаг | Что используется |
| :-: | :-- | :-- |
| 1 | Клонирование репозитория | `actions/checkout@v7` |
| 2 | Установка окружения и зависимостей | `./.github/actions/init` |
| 3 | Линтинг | `pnpm lint` |

### Джоба `build`

Ждёт успешного завершения `lint`, собирает проект и сохраняет результат.

| # | Шаг | Что используется |
| :-: | :-- | :-- |
| 1 | Клонирование репозитория | `actions/checkout@v7` |
| 2 | Установка окружения и зависимостей | `./.github/actions/init` |
| 3 | Проверка типов и сборка Vite | `pnpm build` |
| 4 | Загрузка `./dist/` как артефакта `artifact project` | `actions/upload-artifact@v7` |

> [!NOTE]
> Если после сборки папка `dist/` пустая, шаг загрузки завершается ошибкой (`if-no-files-found: error`).

### Composite action `init`

Чтобы не дублировать установку окружения в каждой джобе, она вынесена в [`.github/actions/init/action.yml`](.github/actions/init/action.yml):

| # | Шаг | Что делает |
| :-: | :-- | :-- |
| 1 | `pnpm/action-setup@v6` | Устанавливает pnpm 11 |
| 2 | `actions/setup-node@v7` | Устанавливает Node.js 22 и включает кеширование pnpm store (`cache: 'pnpm'`) |
| 3 | `pnpm install --frozen-lockfile` | Устанавливает зависимости строго по lock-файлу |

> [!TIP]
> Ключ кеша строится из хеша `pnpm-lock.yaml`, поэтому пока зависимости не меняются, пакеты берутся из кеша, а не скачиваются заново.

### Используемые GitHub Actions

| Action | Назначение |
| :-- | :-- |
| [`actions/checkout@v7`](https://github.com/actions/checkout) | Клонирование репозитория на раннер |
| [`pnpm/action-setup@v6`](https://github.com/pnpm/action-setup) | Установка pnpm |
| [`actions/setup-node@v7`](https://github.com/actions/setup-node) | Установка Node.js и кеширование зависимостей |
| [`actions/upload-artifact@v7`](https://github.com/actions/upload-artifact) | Загрузка собранного проекта как артефакта |
