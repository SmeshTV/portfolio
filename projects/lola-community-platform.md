# LOLA — Discord Community Platform

> 🔒 **Приватный репозиторий** · [GitHub](https://github.com/SmeshTV/lola-community-platform)

## Что это

Веб-платформа и Discord-бот для сообщества **LOLA**: Discord OAuth, прогрессия (XP + 🍄 грибы), казино, магазин с выдачей реальных Discord-ролей, игровые комнаты, тикеты, варны, события, админ-панель.

## Для кого и зачем

Для Discord-сообществ, которым нужен свой «хаб»: участники зарабатывают XP/грибы за активность, тратят в магазине на роли и бусты, играют в мини-игры, а админы управляют всем из веб-панели. Бот сам выдаёт роли по покупкам и следит за истечением подписок.

## Основные возможности

**Веб-приложение:**
- Авторизация через Discord OAuth (Supabase Auth)
- Дашборд: XP, уровень, баланс грибов, история игр
- Двойная прогрессия: Discord XP (активность) + Site XP (игры)
- Казино: монетка, кости, рулетка (house edge, streak-защита, дневной лимит потерь)
- Магазин: VIP, радужный ник, бусты XP ×2/×3, рамки аватара — бот выдаёт роли
- Лидерборд по грибам и XP
- Игровые комнаты: камень-ножницы-бумага, шашки онлайн
- Тикеты, варны, события с отзывами, заявки на роли
- Мониторинг сервера, админ-панель (10+ вкладок)
- PWA, светлая/тёмная тема

**Discord-бот (discord.js v14):**
- Награды за голос (+1 XP/мин, +1 🍄/15 мин) и сообщения (+1–3 XP, кулдаун 3 мин)
- Команды: `/rank`, `/leaderboard`, `/link`, `/sync`, `/restore-role`
- Авто-выдача ролей по покупкам, снятие по истечении, mute-свип
- Бан-роль по флагу `is_banned`

## Стек

React 19, TypeScript, Vite 8, Tailwind 4, Supabase (Postgres/Auth/Realtime/Edge Functions), discord.js 14, Node.js.

## Как запустить

Веб:
```bash
git clone https://github.com/SmeshTV/lola-community-platform.git
cd lola-community-platform
npm install
cp .env.example .env   # VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY
npx vite
```

Бот:
```bash
cd bot
npm install
cp .env.example .env   # DISCORD_TOKEN, CLIENT_ID, GUILD_ID, SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY
npm start
```

БД: применить `database/schema.sql` + миграции из `database/migrations/` и `supabase/migrations/`. Edge Functions: 11 функций в `supabase/functions/`.

## Польза от проекта

- Готовый шаблон Discord-сообщества с экономикой и прогрессией
- Пример связки веб-приложения + бота через общую БД
- Паттерн «магазин → бот выдаёт роль» с истечением подписок

## Статус

🧪 Прототип. Функционал широкий, но авторизация клиентская (не на уровне БД), нет CI. См. Security posture в README.

## Лицензия

Не указана.
