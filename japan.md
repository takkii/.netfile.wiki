### 日本語で書きます。

※ プログラミング言語は各自インストールしてください。

```markdown
# 環境
・ Windows11、メインで構成されています。
・ WSL2、使用可。(注意、エラーが解決できないときdictionaryの本体と設定を消してください。)
・ Use Scoop (Neovim / Goneovim / deno / ruby など)
```

#### 指定フォント

> [白源](https://github.com/yuru7/HackGen/releases)を利用しています。

#### 起動時、エラーメッセージを解決するには依存ライブラリをインストールします。

> gem install neovim

この設定ファイルは、私が普段使っていて全て整っています。

※ Neovim専用IDE(統合開発環境)です。勿論、カスタマイズも可能です。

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
# 複製先、~/はホームフォルダ、.neovim/pluggedは無ければ手動で作成してください。
mkdir -p ~/.neovim/plugged/
cd ~/.neovim/plugged/
git clone https://github.com/takkii/.netfile.git

# 環境変数、HOMEを追加しホームフォルダを明示的に書きます。
C:\Users\user

※ userはユーザ名です。OS登録時に設定したユーザ名に置き換えてください。
```

私は、[Goneovim](https://github.com/akiyosi/goneovim)を利用しています。

Neovimを起動したら、最初は:PlugInstallをしてください。

全て入ったら、Neovimを終了し再度起動してください。

#### 自動化ツールを活用します。Rubyで書きました。

> cd ~/.neovim/plugged/.netfile/goneovim

> ruby settings_move.rb

※ settings.tomlを指定のフォルダに複製します。

> ruby settings_delete.rb

※ settings.tomlを指定のフォルダから削除します。

> cd ~/.neovim/plugged/.netfile/lua/

> ruby lua_folder_move.rb

※ 設定ファイルを指定のフォルダへ複製します。

> ruby lua_folder_delete.rb

※ 設定ファイルを指定のフォルダから全削除します。

> cd ~/.neovim/plugged/.netfile/neovim/

> ruby init_create.rb

※ init.vimを作成します。(ファイル/フォルダ)

> ruby init_delete.rb

※ init.vimを削除します。(ファイル/フォルダ)

これで終わりです。これ以外のツールは、通常使いません。

![neoruby-debugger](https://github.com/takkii/.netfile/blob/main/images/neoruby-debugger.gif)

#### 自主制作 [neoruby-debugger](https://github.com/takkii/neoruby-debugger) は、

Rubygems/[debug](https://rubygems.org/gems/debug?locale=ja)に依存していますが、

それは、rubyに標準で入っているかもしれません。

※ 他のデバッガーも、母体となるライブラリをインストールしてお使いください。

![zinbeijett](https://github.com/takkii/.netfile/blob/main/images/rubycoding.gif)

※ Dictionary、~/.neovim/plugged/[dict](https://github.com/takkii/dict)/load/ruby/neovim/ruby_method.txtを指定しています。

```markdown
# プラグイン設定用
PHP_PATH: ~/.neovim/plugged/dict/load/php/php_dict_read.txt
JS_PATH: ~/.neovim/plugged/dict/load/js/javascript.txt
```

入力補完辞書には、Ruby/Node.js/PHPがあります。

その他、単語帳のように母国語を補完リストに追加するカスタマイズもありだと想います。

.gitフォルダを消して自分のプロジェクトに派生することで、

試行を繰り返し、自分専用のエディタに変えていきます。

### この設定ファイルは私個人用です。参考程度に閲覧してください。