# Corporate IS — Django + PostgreSQL + DRF

CRM для отдела продаж: Django-проект, подключённый к PostgreSQL (через Docker Compose), с REST API на Django REST Framework.

Модели: `Department` (отделы) и `Employee` (сотрудники), связанные через ForeignKey.

## Стек

- Python 3.12, Django 5.1
- PostgreSQL 16 (Docker Compose)
- Django REST Framework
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
   pip install django djangorestframework psycopg2-binary python-dotenv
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

   - Admin-панель: http://127.0.0.1:8000/admin/
   - REST API: http://127.0.0.1:8000/api/

## REST API

| Метод | URL | Действие |
|---|---|---|
| GET | `/api/employees/` | список сотрудников |
| POST | `/api/employees/` | создать сотрудника |
| GET | `/api/employees/{id}/` | один сотрудник |
| PATCH | `/api/employees/{id}/` | частично обновить |
| DELETE | `/api/employees/{id}/` | удалить |
| GET | `/api/departments/` | список отделов |

Пример создания сотрудника:

```
curl -X POST http://127.0.0.1:8000/api/employees/ \
  -H "Content-Type: application/json" \
  -d '{"full_name": "Иванова Анна", "position": "Менеджер", "hired_at": "2026-09-15", "department": 1}'
```

## Идея мини-ИС (итоговый проект)

CRM для отдела продаж: учёт сотрудников, отделов, клиентов и сделок. Уже реализованы отделы (`Department`) и сотрудники (`Employee`) со связью ForeignKey; дальше добавятся клиенты, сделки и аутентификация в API.
