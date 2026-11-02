# KBTU Underground Events — Платформа событий университета

> 🔒 **Приватный репозиторий** · [GitHub](https://github.com/SmeshTV/kbtu-underground-events)

## Что это

Full-stack платформа событий для KBTU: студенты просматривают и ищут кампусные события, публикуют свои, оставляют отзывы. Backend на Django REST Framework, frontend на Angular, JWT-аутентификация.

## Для кого и зачем

Для университетского сообщества: единая точка, где видно все мероприятия, можно фильтровать по категории/цене/дате, оставлять отзывы с рейтингом, а организаторы — создавать события. Хороший пример связки Angular + Django + JWT.

## Основные возможности

**Backend (Django 5.1 + DRF):**
- CRUD событий, owner-only edit/delete
- Категории (создание только staff)
- Поиск и фильтрация: текст, категория, бесплатно/платно, диапазон дат, завершённые/предстоящие
- Отзывы: один на пользователя на событие, рейтинг 1–5 + комментарий; `reviews_count`, `avg_rating`
- Профили пользователей (bio, Telegram, avatar URL)
- JWT с ротацией refresh-токенов + регистрация
- Django admin, seed-команда (6 категорий, 6 событий, demo-пользователь)

**Frontend (Angular 21):**
- Главная с хайлайтами и категориями
- Список событий с поиском и фильтрами
- Деталь события: инфо, рейтинг, отзывы, форма отзыва
- Создание события
- Логин/регистрация, профиль с отзывами
- JWT interceptor

## Стек

Angular 21, TypeScript, RxJS; Django 5.1, DRF 3.15, SimpleJWT; SQLite.

## Как запустить

Backend:
```bash
cd backend
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
export DJANGO_SECRET_KEY=...
export DJANGO_DEBUG=true
python manage.py migrate
python manage.py seed
python manage.py runserver   # :8000
```

Frontend:
```bash
cd frontend/kbtu-web
npm install
npm start   # :4200
```

API base URL захардкожен на `http://localhost:8000/api` — для деплоя править источник.

## Польза от проекта

- Чистый пример Angular + Django REST с JWT
- Seed-данные и Postman-коллекция из коробки
- Паттерн owner-only permissions на уровне сериализатора

## Статус

🧪 Прототип/учебный. Нет тестов/CI, SQLite only, нет UI редактирования событий.

## Лицензия

Не указана.
