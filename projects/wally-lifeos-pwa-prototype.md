# Wally LifeOS — PWA Prototype

> 🔒 **Приватный репозиторий** · [GitHub](https://github.com/SmeshTV/wally-lifeos-pwa-prototype)

## Что это

Одностраничный дашборд продуктивности: дневной планировщик, списки задач, трекер привычек, статистика, цели, проекты и Pomodoro-таймер. Всё в одном HTML-файле. Без сборки, фреймворков и сервера.

Offline-first: после первой загрузки работает из кэша service worker, данные в `localStorage`. Опционально можно включить синхронизацию с Supabase. UI на русском.

## Для кого и зачем

Для тех, кто хочет личный дашборд продуктивности без аккаунтов и облака. Также пример полностью самодостаточного PWA на vanilla JS в одном файле.

## Основные возможности

- Дневной планировщик с задачами
- Трекер привычек
- Статистика и графики
- Цели и проекты
- Pomodoro-таймер
- Offline-first (service worker + localStorage)
- Опциональная синхронизация с Supabase

## Стек

HTML, CSS, Vanilla JS, PWA (service worker), localStorage, опционально Supabase.

## Как запустить

```bash
git clone https://github.com/SmeshTV/wally-lifeos-pwa-prototype.git
cd wally-lifeos-pwa-prototype
python -m http.server 8000
# открыть http://localhost:8000
```

## Польза от проекта

- Самодостаточный PWA-шаблон в одном файле
- Пример offline-first без фреймворков
- Быстрый старт личного дашборда

## Статус

🧪 Прототип. Нет бэкенда, аккаунтов, AI.

## Лицензия

Не указана.
