# pipのインストール

Python3.3.5にはpipが標準で含まれていないので、手作業でインストール。 https://pip.pypa.io/en/latest/installing からget-pip.pyの中身をコピーし、上記のPythonフォルダ内に保存する。

次に下のコマンドを実行する。

```
./python.exe get-pip.py

Collecting pip
  Downloading pip-9.0.1-py2.py3-none-any.whl (1.3MB)
    100% |################################| 1.3MB 869kB/s
Collecting setuptools
  Downloading setuptools-28.8.0-py2.py3-none-any.whl (472kB)
    100% |################################| 481kB 2.0MB/s
Collecting wheel
  Using cached wheel-0.29.0-py2.py3-none-any.whl
Installing collected packages: pip, setuptools, wheel
Successfully installed pip-9.0.1 setuptools-28.8.0 wheel-0.29.0
```

こんな感じに表示されたらインストール成功。あとはいつも通りに実行するだけ。

```
.\Scripts\pip3.exe install numpy
```

…のはずなんだけど、Visual Studio 10.0 C++ Common Toolsでビルドできずにコケた。

コンパイラ周りの設定いじればなんとかなるはずだけど、面倒なのでここで匙投げ。Pythonのバージョン上げてくれねーかなぁ…。