Djangoのtemplateを作る際の準備をしましょう。

# template dirの設定
まずはtemplateを設定するディレクトリを設定します。設定はsettingsに追加しましょう

myTodo/myTodo/settings.py

```
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [os.path.join(BASE_DIR, 'templates')],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]
```

# templates ディレクトリの作成
次にtemplateディレクトリを作成します

- プロジェクトのルート階層, manage.pyのある階層にtemplatesディレクトリを作成してください。
- myTodo/templates以下にbase.htmlを作成しましょう。これを今後作成するテンプレートのベースにしてください。

# templatesディレクトリの場所を変更したら？
settings のTEMPLATESのDIRSの設定を変更しましょう。