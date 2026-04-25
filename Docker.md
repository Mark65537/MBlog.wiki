## Как использовать

.env

```bash
DATABASE_URL=postgresql://postgres:postgres@db:5432/mblog_db
```

после 

```bash
docker compose up --build
```

Все следующие команды нужно выполнять в директории проекта

нужно вручную ввести

```bash
docker compose exec web python manage.py migrate
```

потом добавить статику, иначе не загрузятся стили

```bash
docker compose exec web python manage.py collectstatic --noinput
```
и вручную создать суперпользователя так как это не безопасно хранить пароль в коде

```bash
docker compose exec web python manage.py createsuperuser
```

