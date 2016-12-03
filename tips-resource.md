# リソースファイルを参照する

Fusion 360上でスクリプトを実行するときのcurrent directoryは`AppData\Local\Autodesk\webdeploy\production\~~~~~~`になる。

そのため、リソースファイルにアクセスするには絶対パスを取得する必要がある。

## ディレクトリ構造の例

```
Project
├ main.py
└ resources
  └ hoge.csv
```

## 例

main.pyからresourcesディレクトリのhoge.txtを読み込む例。

```py
from os import path

#resourcesディレクトリの絶対パスを取得
resources_dir = path.join(path.dirname(__file__), 'resources')

#hoge.txtの中身を返す関数
def read_hoge():
    with open(path.join(resources_dir, 'hoge.csv'), 'r') as f:
        return f.readlines()

#メインの処理
def run(context):
    ui = None
    try:
        app = adsk.core.Application.get()
        ui  = app.userInterface
                .
                .
                .
```