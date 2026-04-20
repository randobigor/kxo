# KXO — Комната хранения оружия

Внутренняя веб-система для учёта и выдачи оружия (десктопный ЛК сотрудника КХО). Часть проекта «762».

## Стек

- **Vite 8** + **React 19** + **TypeScript 6** (strict, `verbatimModuleSyntax: true` — импорты типов через `import type`)
- **shadcn/ui** (preset Nova, base Radix) — UI-компоненты копируются в `src/components/ui/`, не тянутся из node_modules
- **Radix UI** — примитивы a11y
- **Tailwind CSS v4** (через `@tailwindcss/vite`, CSS-first конфиг в `src/index.css`)
- **tw-animate-css** — анимации
- **Lucide React** — иконки
- **React Router v7** — роутинг
- **react-hook-form** + **zod** + `@hookform/resolvers` — формы и валидация
- **Geist Variable** — основной шрифт (через `@fontsource-variable/geist`)

Alias: `@/*` → `src/*`.

## Дизайн-система

Источник токенов — Figma `762-ЛК`, fileKey `0diHL270RIfl2fSY71Y1jp`.

- **UI-Kit**: node `22:23` — типографика (Inter, но используем Geist), Header, Statuses (чипы клиентов)
- **КХО (раздел 7)**: node `2265:222` — экраны расписания, выдачи/возврата оружия

Primary из Figma — `#006fee` (синий). Переопределён в `src/index.css` через `--primary` и `--ring`. Остальные токены — дефолтные shadcn Nova (neutral base, OKLCH).

## Структура

```
src/
  main.tsx            — корень + BrowserRouter
  App.tsx             — Routes (/login + fallback)
  index.css           — @import tailwindcss, tw-animate-css, shadcn theme, Geist
  lib/
    utils.ts          — cn() = clsx + tailwind-merge
  components/
    ui/               — shadcn-компоненты (копии в репо)
      button.tsx, input.tsx, label.tsx
  pages/
    LoginPage.tsx     — экран авторизации (email + пароль, full-bleed split)
```

## Добавление новых shadcn-компонентов

```bash
npx shadcn@latest add <name>   # e.g. dialog, dropdown-menu, select, table
```

Компоненты попадают в `src/components/ui/` как редактируемые файлы — можно свободно править под дизайн.

## Флоу авторизации

Только логин, регистрации нет (учётки заводит админ). Референс макета — в `docs/auth-reference.md`.

Форма: email + пароль → `console.log` (бэкенда пока нет). TODO: `AuthContext` + `/api/auth/login` + `ProtectedRoute`.

## Команды

```bash
npm run dev      # vite dev server
npm run build    # tsc -b && vite build
npm run lint     # eslint
```

## Важно для Claude

- **shadcn/ui — не библиотека.** Компоненты живут в `src/components/ui/` как обычный код. Редактировать свободно. Обновления — `npx shadcn@latest add <name>` перезаписывает.
- **Tailwind v4 CSS-first.** Нет `tailwind.config.js`. Вся конфигурация — в `src/index.css` через `@import`, `@theme inline`, `@custom-variant`, CSS-переменные.
- **TS strict.** `import type { ... }` обязателен для type-only импортов.
- **Цвета shadcn** через CSS-переменные: `bg-primary`, `text-destructive`, `border-border`, `text-muted-foreground` и т.д. Темы в `:root` и `.dark` в `index.css`.
- **react-hook-form**: спред `{...register('name')}` работает напрямую со shadcn `Input` (plain `<input>`), `Controller` нужен только для компонентов без нативного value/onChange (Select, Checkbox, DatePicker).
- **Примитивы Radix** идут через единый пакет `radix-ui`: `import { Slot, Label as LabelPrimitive } from "radix-ui"`.
