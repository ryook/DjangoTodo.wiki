# API
- REST実装
## インターフェイス
- GET・POST・PUT・DELETE
- CRUDとの対応
  - create: POST
  - read: GET
  - update: PUT
  - delete: DELETE

# Djangoで開発するなら(pyQのwebAPIでは)
- require_http_methodsに対応するメソッド記述
- request.methodで条件分岐
- formでバリデーション
- 返す値の実装(Model.objects.get(pk=1)とか)
- 認証とか自分でチェック

# Django rest frameworkとは
Djangoの機能と合わせて作ることで簡単にRESTtfulなAPIをつくることができるライブラリです。
巷では爆速でAPI作成できるともっぱら噂です。
モデルに対して取得・更新・削除をやるようなAPIは簡単にできます。

# TodoApp
`GET /tasks`: 一覧作成
`POST /tasks`: タスク追加
`GET /tasks/<id>`: 特定のタスク取得
`POST /tasks/<id>`: 特定のタスク更新
`DELETE /tasks/<id>`: 特定のタスク削除

#　作ってみる
## ライブラリインストール
`pip install djangorestframework`

## installed_appに追加
myTodo/settingsのINSTALLED_APPSに`rest_framework`追加
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'task',
    'rest_framework'
]
```

## 必要なものと用語説明
- Serializer
  - Modelをどのようにシリアライズ(・デシリアライズ)するかを決めるためのもの
- Viewset
  - APIのクエリーをどう解釈するかを決めるためのもの
- URL Pattern
  - DjangoにURLのパターンを教えるためのもの
## api アプリケーションの作成
apiというアプリケーションを作りましょう。
- myTodoの下に`api`というディレクトリを作成
- api/__init__.py作成
- INSTALLED_APPSに`api`追加

## serializer
今回はmodelを使ったmodel serializerを使います

api以下にserializer.pyを作りましょう
serializer.pyに以下を記述してください。

```
from rest_framework import serializers
from task.models import Task


class TaskSerializer(serializers.ModelSerializer):
    class Meta:
        model = Task
        fields = ('id', 'name', 'text', 'created_at')
```

## viewset
api以下にviews.pyを作りましょう

```
from rest_framework import viewsets
from .serializer import TaskSerializer
from task.models import Task


class TaskListViewSet(viewsets.ModelViewSet):
    queryset = Task.objects.all()
    serializer_class = TaskSerializer
```

## url
api以下にurls.pyを作成

```
from rest_framework import routers
from .views import TaskListViewSet


router = routers.DefaultRouter()
router.register(r'task', TaskListViewSet)
```

myTodo/urls.pyを以下のように変更
```
from django.conf.urls import include, url
from django.contrib import admin

from api.urls import router

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^api/', include(router.urls)),
    url(r'', include('task.urls')),
]
```

## runserver
`python manage.py runserver`

http://127.0.0.1:8001/api/task/
![2018-04-25 1 34 22](https://user-images.githubusercontent.com/2770046/39201062-d30aebc2-4828-11e8-8b5a-b378b16f3124.png)


- postを試してみる
- 今追加したtaskのページを見てみる　ex. http://127.0.0.1:8001/api/task/6
- updateを試してみる
- deleteを試してみる

## APIにリクエストを送ってみる
GETをしてみる
`curl -X GET http://127.0.0.1:8000/api/task/`

間違った値でPOSTしてみる
ex.` curl -X POST http://127.0.0.1:8001/api/task/ -d '{"title": "aaa"}'`


