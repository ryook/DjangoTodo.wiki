実際に電子版でも使っているsearch-apiを使ってみましょう。


以下の関数を使って,モデルから呼び出していた記事と置き換えてください

```
def get_articles():
    # import requests/
    # res = requests.get('http://search.dev.n8s.jp', )
    # APIGW経由
    res = [
        {
            "title": "search1",
            "body": "body1",
            "kiji_id": "s1"
        },
        {
            "title": "search2",
            "body": "body2",
            "kiji_id": "s2"
        },
        {
            "title": "search3",
            "body": "body3",
            "kiji_id": "s3"
        }
    ]
    return res
```