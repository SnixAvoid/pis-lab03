# ПИС — ЛР №3

Джума Даниэль Анасович, БСТ2355.


В админке создайте три статьи: «Тропа у реки», «Старая станция» и «Сосновая поляна»,
заполните автора и текст. Затем запустите `python sqlite_practice.py --author ИМЯ`.
Скрипт меняет текст первой, переименовывает вторую и добавляет ещё одну.
Архив на / строится по текущим данным базы.

## Как запустить

Python 3.12 и Django 5.2. Создайте окружение: `python -m venv .venv`.
Активируйте его с помощью `.venv\Scripts\activate.bat` в cmd,
`.venv\Scripts\Activate.ps1` в PowerShell или `source .venv/bin/activate` в Linux.

```text
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Откройте http://127.0.0.1:8000/. Для входа в /admin/ создайте
суперпользователя командой `python manage.py createsuperuser`.
SQLite создаётся локально при миграции.

Для быстрого просмотра после миграций можно выполнить `python manage.py seed_demo`.
Команда создаёт три демонстрационные статьи без пароля и прав администратора у их автора.
