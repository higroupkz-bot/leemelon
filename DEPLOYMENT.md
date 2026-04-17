# 🚀 Deployment Guide - Vercel

## Как развернуть на Vercel

### Вариант 1: Через Vercel Dashboard (БЫСТРО И ПРОСТО)

1. **Откройте** https://vercel.com/new
2. **Нажмите** "Import Git Repository"
3. **Авторизуйтесь** с GitHub аккаунтом
4. **Найдите и выберите** репозиторий `higroupkz-bot/leemelon`
5. **Настройки проекта** (оставить по умолчанию):
   - **Framework Preset**: None (или Static Site)
   - **Root Directory**: ./
   - **Build Command**: оставить пусто
   - **Install Command**: оставить пусто
   - **Output Directory**: оставить пусто

6. **Нажмите** "Deploy"

✅ **Готово!** Vercel создаст URL: **`leemelon.vercel.app`**

**Каждый `git push` будет автоматически деплоиться!**

---

### Вариант 2: Через Vercel CLI (если установлен Node.js)

```bash
# Установить Vercel CLI
npm i -g vercel

# Перейти в папку проекта
cd "/Users/dastan/Desktop/leemelon курс"

# Развернуть
vercel --prod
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
