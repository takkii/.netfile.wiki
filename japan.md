### 日本語で書きます。

※ プログラミング言語は各自インストールしてください。

```markdown
# 環境
・ Windows 11 Home (メイン、こちらで使ってください)
・ WSL2、各ディストロで使えますが、設定すると単語辞書を読めない状態です。解消するか未定。
・ Use Scoop (Neovim / Goneovim / deno / ruby)
```

この設定ファイルは、私が普段使っていて全て整っています。

※ 自分用にNeovimプロジェクトを、任意で外しまたは追加することができます。

#### 使い方

> :MasonInstall solargraph

```markdown
# ターミナル、LSPが起動しないとき明示的に起動します。
solargraph.bat stdio
```

※ 実行し上記メッセージで待機します

```markdown
# PID=xxxx, 実行時動的です。固定ではありません。
Solargraph is listening on stdio PID=5668
```

※ Windows11でLSPは動作します。補完リストが流れるまでかなり時間がかかります。

![solagraph_windows](https://github.com/takkii/.netfile/blob/main/images/LSP.gif)

- [vim-plug](https://github.com/junegunn/vim-plug)、プラグインマネージャーを利用します。

※ 設定はリンク先を読んでください。

```markdown
# Windows / ($HOME)ホームフォルダに.netfileを複製します

C:/Users/user
```

※ userはユーザ名です。

> cd $HOME

> git clone https://github.com/takkii/.netfile.git

私は、[Goneovim](https://github.com/akiyosi/goneovim)を利用していますが他の([neovim-qt](https://github.com/equalsraf/neovim-qt))などでも動作します。

Neovimを起動したら、最初は:PlugInstallをしてください。

全て入ったら、Neovimを終了し再度起動してください。

#### 必要に応じて自動化ツールを活用します。Rubyで書きました。

> cd .netfile

> cd C:/Users/user/.netfile/goneovim/

> ruby settings_move.rb

※ settings.tomlを指定のフォルダに複製します。

> ruby settings_delete.rb

※ settings.tomlを指定のフォルダから削除します。

> cd C:/Users/user/.netfile/lua/

> ruby lua_folder_move.rb

※ 設定ファイルを指定のフォルダへ複製します。

> ruby lua_folder_delete.rb

※ 設定ファイルを指定のフォルダから全削除します。

> cd C:/Users/user/.netfile/neovim/

> ruby init_create.rb

※ init.vimを作成します。(ファイル/フォルダ)

> ruby init_delete.rb

※ init.vimを削除します。(ファイル/フォルダ)

これで終わりです。これ以外のツールは開発版です。通常使いません。

#### 自作 [neoruby-debugger](https://github.com/takkii/neoruby-debugger) は、

Rubygems/[debug](https://rubygems.org/gems/debug?locale=ja)に依存していますが、

それは、rubyに標準で入っているかもしれません。

※ 他のデバッガーも、母体となるライブラリをインストールしてお使いください。

![zinbeijett](https://github.com/takkii/.netfile/blob/main/images/rubycoding.gif)

※ Dictionaryで読み込んでいるruby_method.txt、

個人的にruby辞書を入れていますが日本語でも英語でも、

母国語を単語帳のように補完リストをカスタマイズもありだと想います。

試行を繰り返し、自分専用のエディタに変えていきます。この設定ファイルは私用です。参考程度に閲覧してください。