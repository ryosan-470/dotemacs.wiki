[emacs-clang-complete-async](https://github.com/Golevka/emacs-clang-complete-async)はEmacs上でC/C++を用いる際にlibclangを使ってauto completeできる機能です.

これを用いるためには各環境でLLVM-clangのインストールとそれらによるビルドが必要です.

あまり説明が無いため,調べてみたものを載せています.

# Ubuntu
Ubuntu 14.04上で確認しています.

```sh
$ sudo apt-get install clang libclang-dev llvm-dev
$ cd /path/to/emacs-clang-complete-async
$ make  # make LLVM_CONFIG=llvm-config-3.4
```

もしもmakeしたときに```llvm-config```が見つからない時はmakeのオプションをつければいいと思います.

# Mac OSX
## Homebrew
Homebrewを使えば一瞬でインストールできますし楽です.

```sh
$ brew install emacs-clang-complete-async
$ ln -s /usr/local/Cellar/emacs-clang-complete-async/clang-complete ~/.emacs.d/clang-complete
```

## Manual installation
Homebrewを導入していなかったり,または自分でインストールしたいという場合は頑張るしかありませんw

まずOSXでは```binutils```が必要になりますので別途インストールしてください

次にソースコードをダウンロードしてきてビルドします.まずMakefileを書き換えます.

```Makefile
    LLVM_CONFIG    := /usr/local/Cellar/llvm/3.4.2/bin/llvm-config
```

これで```make```を実行します.ここでエラーなどで```FILE```がないみたいなことを言ってコンパイルが通らない場合はエラーが出てきているファイルの```#include```部に```#include <stdio.h>```を追加して```make```を再度行います.

うまいこと生成されたらLinuxでは```ldd```コマンドでリンクできるのですがOSXには見当たりません.そこで```otool```を用います.

```sh
$ otool -L clang-complete
```

こうすればうまいこと生成されると思います.

実行環境: Mac OSX Yosemite 10.10.1 

