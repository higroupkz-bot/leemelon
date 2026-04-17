# 🚀 Deployment Guide - Vercel

## Как развернуть на Vercel

### Вариант 1: Автоматическое развертывание (Рекомендуется)

1. Перейдите на https://vercel.com
2. Нажмите "New Project" → "Import Git Repository"
3. Выберите репозиторий `higroupkz-bot/leemelon`
4. Настройки развертывания:
   - **Framework Preset**: Static Site
   - **Root Directory**: ./
   - **Build Command**: (оставить пусто)
   - **Output Directory**: . (текущая директория)
5. Нажмите "Deploy"

Vercel автоматически создаст URL вида: `leemelon.vercel.app`

### Вариант 2: Через Vercel CLI (если установлен Node.js)

```bash
npm i -g vercel
vercel
```

Затем следуйте инструкциям в терминале.

## Переменные окружения

Если нужно использовать Google Stitch API, добавьте в Vercel Dashboard:

**Settings → Environment Variables:**
```
GOOG_API_KEY = your_api_key_here
```

## Custom Domain (Опционально)

В Vercel Dashboard:
1. Перейдите в Project Settings
2. Domains → Add Domain
3. Следуйте инструкциям по настройке DNS

## Автоматическое развертывание

После подключения к Vercel, каждый push в `main` ветку akan автоматически деплоится!

---

**GitHub Repository**: https://github.com/higroupkz-bot/leemelon
