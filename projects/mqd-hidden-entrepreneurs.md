# MQD Hidden Entrepreneurs — Data Science

> 🔒 **Приватный репозиторий** · [GitHub](https://github.com/SmeshTV/mqd-hidden-entrepreneurs)

## Что это

Data science проект для хакатона Mastercard Data Quest 2026: супервизированный классификатор, отделяющий потребительские платёжные карты от бизнес-карт по транзакционному поведению, и поиск «скрытых предпринимателей» — потребительских карт, ведущих себя как бизнес-карты, как проспектов для банковских продуктов.

## Для кого и зачем

Для банков и финтехов, которым нужны данные-дривен сегменты клиентов. Также учебный референс по feature engineering на транзакционных данных.

## Основные возможности

- Бинарная классификация на уровне карты: бизнес (1) vs потребитель (0)
- 35 поведенческих признаков в семействах: Clockwork Buyer, Off-Hours Operator, Expense Ratio Inversion, Token Wholesale, Supplier Fingerprint, Last-Mile Echo, Spending Burst Periodicity, Inventory Pulse и базовые агрегаты
- SHAP-интерпретация моделей
- CatBoost / градиентный бустинг
- Артефакты анализа (без исходных транзакционных данных)

## Стек

Python, pandas, CatBoost, SHAP, Jupyter Notebooks.

## Как запустить

```bash
git clone https://github.com/SmeshTV/mqd-hidden-entrepreneurs.git
cd mqd-hidden-entrepreneurs
pip install -r requirements.txt  # если есть
jupyter notebook
```

Исходные транзакционные данные в репозитории не включены.

## Польза от проекта

- Готовый пайплайн feature engineering для транзакционных данных
- Пример интерпретируемого ML с SHAP
- Идеи признаков для банковского сегментирования

## Статус

🧪 Хакатон-проект (Mastercard Data Quest 2026).

## Лицензия

Не указана.
