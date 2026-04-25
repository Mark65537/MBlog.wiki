## Как использовать

.env

```bash
DATABASE_URL=postgresql://postgres:postgres@db:5432/mblog_db
```

после 

```bash
docker compose up --build
```

нужно вручную ввести

```bash
docker compose exec web python manage.py migrate
```

и вручную создать суперпользователя так как это не безопасно хранить пароль в коде

```bash
docker compose exec web python manage.py createsuperuser
```

