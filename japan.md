### 日本語で書きます。

```markdown
# 環境
・ Windows 11 Home
・ Use Scoop (Neovim / Goneovim)
```

この設定ファイルは、私が普段使っていて全て整っています。

※ 自分用にNeovimプロジェクトを、任意で外しまたは追加することができます。

#### 使い方

- [vim-plug](https://github.com/junegunn/vim-plug)、プラグインマネージャーを利用します。

※ 設定はリンク先を読んでください。

- C:/Users/user(Windows)、ホームフォルダに.netfileを複製してください。

> git clone https://github.com/takkii/.netfile.git

私は、[Goneovim](https://github.com/akiyosi/goneovim)を利用していますが他の([neovim-qt](https://github.com/equalsraf/neovim-qt))などでも動作します。

Neovimを起動したら、最初は:PlugInstallをしてください。

全て入ったら、Neovimを終了し再度起動してください。

これで終わりです。

#### 自作 [neoruby-debugger](https://github.com/takkii/neoruby-debugger) は、

Rubygems/[debug](https://rubygems.org/gems/debug?locale=ja)に依存していますが、

それは、rubyに標準で入っているかもしれません。

※ 他のデバッガーも、母体となるライブラリをインストールしてお使いください。

_以上_