# Minecraft Aternos Keepalive Bot

> 🔒 **Приватный репозиторий** · [GitHub](https://github.com/SmeshTV/minecraft-aternos-keepalive)

## Что это

Mineflayer-бот, который заходит на Minecraft-сервер и остаётся онлайн, чтобы серверы, выключающиеся при пустоте (бесплатные Aternos), не останавливались. Переподключается при обрывах, Express-сервер отдаёт статус для health-checks.

## Для кого и зачем

Для владельцев бесплатных Aternos-серверов, которым нужен «живой» игрок, чтобы сервер не засыпал. Бот занимает обычный слот, не обходит очередь/лимиты Aternos.

## Основные возможности

- Подключение к серверу и удержание сессии
- Мелкие idle-движения, чтобы AFK-кикер не кикал
- Автоматическое переподключение при рестарте/обрыве
- Express health-check endpoint
- Уведомления в Discord через webhook (опционально)
- Поддержка auth-плагинов (`/register`, `/login`)
- Работа с cracked и premium аккаунтами

## Стек

Node.js, mineflayer, mineflayer-pathfinder, minecraft-data, Express.

## Как запустить

```bash
git clone https://github.com/SmeshTV/minecraft-aternos-keepalive.git
cd minecraft-aternos-keepalive
npm install
# задать env: MC_HOST, MC_PORT, MC_USERNAME, MC_AUTH, DISCORD_WEBHOOK (опц.)
node index.js
```

## Польза от проекта

- Готовое решение для Aternos keepalive
- Пример Mineflayer-бота с reconnect-логикой
- Health-check endpoint для хостинга (Render/Railway)

## Статус

🧪 Утилита. Узкая задача, без тестов.

## Лицензия

Не указана.
