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

### Mailpit
http://localhost:8025/

### 参考
- [Django 公式ドキュメント Sending email](https://docs.djangoproject.com/en/5.2/topics/email/)
- [DjangoからAmazon SES経由でメール送信する](https://dev.classmethod.jp/articles/sending-mail-from-django-through-amazon-ses/)¥
- [django-ses/django-ses](https://github.com/django-ses/django-ses)

### Memo
- SES サンドボックスから本番環境に移行
  - 送信ドメインを検証
    - SES で表示されるIDをドメイン管理サービス(ex. Route53 ) に登録
      - SESで表示されるIDは、 「 xxxx.com 」 を含んでいるが、レコード名にはドメイン名 「 xxxx.com 」はカットした部分を登録する
      - SES 設定 ID で、DKIM、カスタム MAIL FROM ドメイン を有効化する
