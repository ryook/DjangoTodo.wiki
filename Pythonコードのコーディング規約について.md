# はじめに
pythonにはpep8といわれるコーディング規約があります。
pepというのは、Python Enhancement Proposalsというドキュメント集です。
RFCのように pep + 数字で開発に関わるドキュメントがオープンに管理されています。
https://www.python.org/dev/peps/
その中のpep8というのがコーディング規約にあたります。

余談ですが、pep20にpythonの設計や基本的な考え方が載っています。別名「The Zen of Python」
これは IDEで`import this`で表示されます

# pep8
pep20でも言及されているが、読みやすさを重要視しています。
pep8の目的はコードを読みやすくするとともに、Pythonで書かれた幅広いコードのスタイルを一貫させることです。
でも、重要なのは一貫性にこだわりすぎないこと。
「一貫性にこだわりすぎるのは、狭い心の現れである」

読みにくくなる、プロジェクト的に問題がある場合は、従わなくてもOK
そのあたりはプロジェクトごとに決めましょう。

ルールは
http://pep8-ja.readthedocs.io/ja/latest/

# Lint tool
- pep8: スタイルについて言及する
- pyflakes: スタイルに言及せずに、論理的エラー(未定義の変数とか)のみ言及する
- flake8: pep8, pyflakesのラッパー

基本的にはflake8を使っておけばOK

# flake8
ライブラリをインストールしましょう
`pip install flake8`

projectのディレクトリで`flake8`
で以下みたいにずらっと出てくるはず

```
$ flake8 
./parse.py:2:1: F401 'logging' imported but unused
./parse.py:3:1: E302 expected 2 blank lines, found 0
./parse.py:3:15: F821 undefined name 'ScrapyCommand'
./parse.py:6:5: E303 too many blank lines (2)
./parse.py:7:24: W291 trailing whitespace
./parse.py:8:15: E221 multiple spaces before operator
./parse.py:9:18: E701 multiple statements on one line (colon)
./parse.py:10:13: E701 multiple statements on one line (colon)
./parse.py:15:1: W391 blank line at end of file
```

設定も可能。なので、一番上の階層プロジェクトディレクトリと同じ階層に`setup.cfg`を作成して
以下をコピペしてください

```
[flake8]
max-line-length = 99
exclude = myTodo/*/migrations/*,myTodo/myTodo/wsgi.py,myTodo/manage.py
```

# エラーのよみかた
./parse.py:2:1: F401 'logging' imported but unused
ファイル名:行数:位置　エラーコード　エラー内容


