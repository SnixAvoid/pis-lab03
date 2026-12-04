# Лабораторная работа №3

Создал модель Article и архив. Три записи добавил через /admin/. Скрипт sqlite_practice.py меняет две записи и добавляет ещё одну.

## Запуск

```
python -m pip install -r requirements.txt
cd blog
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Откройте http://127.0.0.1:8000/.

Для проверки SQLite добавьте записи «Тропа у реки», «Старая станция» и ещё одну статью. Затем выполните `python sqlite_practice.py --author ИМЯ_ПОЛЬЗОВАТЕЛЯ`.
