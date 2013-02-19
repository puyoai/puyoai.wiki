# 必要な環境
以下のツールをインストールしてください。インストール方法は適当に OS 名とツール名でググればいいと思います。
* cmake
* GNU make (on MacOSX / Linux / cygwin)
* Visual Studio (on Windows)

あと可能なら以下のライブラリ群があると便利です。
* [gflags](https://code.google.com/p/gflags/)
* [glog](https://code.google.com/p/google-glog/)
* [gtest](https://code.google.com/p/googletest/)

# ビルド方法
`cmake` で Makefile を作って `make`　するだけ。
```
$ cmake .
$ make
```

# 実行方法
CPU を 2 つ引数に指定して duel server を走らせてください。サンプル AI 同士を戦わせるんなら以下の様に。
```
$ ./duel/duel cpu/sample/run.sh cpu/sample/run.sh
```
