# Fitmen

**Fitmen** — фитнес-приложение для тренировок, прогресса, питания и напоминаний.

## Что внутри

- React + Vite
- Тренировки и план занятий
- Учет прогресса
- Питание
- Добавки
- Напоминания
- Мобильный дизайн
- Готовые настройки для Vercel и GitHub Pages

## Запуск локально

```bash
npm install
npm run dev
```

## Сборка

```bash
npm run build
```

## Деплой на Vercel

Настройки проекта:

```text
Framework Preset: Vite
Root Directory: ./
Install Command: npm install
Build Command: npm run build
Output Directory: dist
```

## Загрузка в GitHub

```bash
git init
git add .
git commit -m "Initial Fitmen app"
git branch -M main
git remote add origin https://github.com/Zhengisbek01/Fitmen.git
git push -u origin main
```

## Важно

В этом архиве **нет package-lock.json**. Это сделано специально, чтобы Vercel не падал на `npm install` из-за старых ссылок на внутренний registry.

Файл `.npmrc` принудительно использует официальный npm registry:

```text
registry=https://registry.npmjs.org/
```
