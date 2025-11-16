```sh
$ uv sync

$ uv run django-admin startproject config .

$ uv run python manage.py makemigrations
$ uv run python manage.py migrate

$ touch .envrc
$ cp .envrc.example .envrc
$ direnv allow
$ uv run manage.py createsuperuser --noinput

$ touch .envrc
$ cp .envrc.example .envrc
$ direnv allow
$ uv run manage.py createsuperuser --noinput

$ uv run python manage.py runserver

# メール送信、別ウィンドウで `mailpit`を実行
$ uv run python manage.py send_mail

# app 追加
$ mkdir mail
$ uv run django-admin startapp mail mail

# ruff によるフォーマッターの実行
$ uv run ruff format
# ruff によるリンターの実行
$ uv run ruff check --fix

# mypy による型ヒントチェック
$ uv run mypy .
```

# Mailpit
http://localhost:8025/
