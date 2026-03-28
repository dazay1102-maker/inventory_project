# Inventory Management System (FastAPI)

Простой REST API сервис для управления складскими запасами.

## Технологии
* **Python 3.10+**
* **FastAPI** (Web framework)
* **SQLAlchemy** (ORM)
* **SQLite** (Database)

## Как запустить
1. Установите зависимости: `pip install -r requirements.txt`
2. Запустите сервер: `uvicorn main:app --reload`
3. Откройте документацию: `http://127.0.0.1:8000/docs`

## Функционал
- Добавление нового товара в базу
- Просмотр списка всех товаров
- Поиск товара по ID
