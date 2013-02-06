# CMake についてのあれこれ

## CMakeLists.txt への変更やパラメータの変更がうまく反映されない!

ある程度のことは普通に make って叩くだけで必要な部分は regenerate してくれるぽいですが、それでもおかしければ

    $ rm CMakeCache.txt

でだいたいの問題は解決するはずです。もっと色々消したければ

    $ rm -fr **/CMakeCache.txt **/CMakeFiles  # zsh

## 実際に実行されているコマンドを知りたい

    $ make VERBOSE=1

ninja なら

    $ ninja -v

## Release or Debug

デフォルトではデバッグ情報つき Release build (-O3 -DNDEBUG) になっています。
デバッグビルドをしたい場合は

    $ rm CMakeCache.txt
    $ cmake . -DCMAKE_BUILD_TYPE=Debug

Release にすれば -g がつかない -O3 -DNDEBUG になるはず。

http://www.cmake.org/Wiki/CMake_Useful_Variables

## テストを走らせる

    $ make test
    $ ninja test

など。 ninja だと ninja help でターゲット一覧が出る

## ninja を使う

    $ rm CMakeCache.txt
    $ cmake . -G Ninja

比較的最近の cmake が必要。

make clean 相当は

    $ ninja -t clean

## 使うコンパイラを指定したい

例えば clang を使いたければ

    $ rm -fr **/CMakeCache.txt **/CMakeFiles  # zsh
    $ cmake . -DCMAKE_CXX_COMPILER=clang++

## cpu/*/CMakeLists.txt

ターゲット名がかぶると怒られるので、適当にラッパを作って各自の名前空間に押しこめるようにしています。 cpu_setup("hoge") などとして namespace を登録しておいて、 cpu_target_link_libraries 、 cpu_add_executable 、それと cpu_add_test を使ってもらう感じになっています。これらの 3 種に関して、 cpu_ prefix がつかないものを使うと global なターゲットの名前空間が汚れるので(例えば cpu ってバイナリを普通に作ると他の人とかぶる)、なにか作る場合は自分の名前をターゲット名に含むようにして下さい (hamaji_lib は OK)。

## CXXFLAGS 相当を追加したい

    $ cmake . -G Ninja -DCMAKE_CXX_FLAGS=-std=c++0x
