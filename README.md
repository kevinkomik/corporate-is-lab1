# Corporate IS — Lab 1

Первое приложение на Django, подключённое к PostgreSQL (который поднимается через Docker Compose). Создана первая модель предметной области — «Сотрудники» (Employee), зарегистрированная в admin-панели.

## Стек

- Python 3.12, Django 5.1
- PostgreSQL 16 (Docker Compose)
- psycopg2-binary, python-dotenv

## Как запустить

1. Поднять базу данных:

   ```
   docker compose up -d
   ```

2. Установить зависимости (если окружение ещё не настроено):

   ```
   python -m venv venv --system-site-packages
   venv\Scripts\activate          # Windows
   pip install django psycopg2-binary python-dotenv
   ```

3. Создать файл `.env` с параметрами подключения (см. `.env.example`). Сам `.env` в репозиторий не коммитится.

4. Применить миграции и создать суперпользователя:

   ```
   python manage.py migrate
   python manage.py createsuperuser
   ```

5. Запустить сервер разработки:

   ```
   python manage.py runserver
   ```

   Admin-панель: http://127.0.0.1:8000/admin/

## Идея мини-ИС (итоговый проект)

CRM для отдела продаж: учёт сотрудников, отделов, клиентов и сделок. Модель `Employee` из этой лабораторной станет базой для сущности «Сотрудник», позже добавятся связи с отделами (ForeignKey) и заказами.
