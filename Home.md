## rbenv (2017/01)

rbenv周りのインストール方法がまだ確立出来てないので、当面はマニュアルインストール。
zshrcへの展開はdotfilesが担当。

### Linux

```
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
git clone https://github.com/sstephenson/rbenv-gem-rehash.git ~/.rbenv/plugins/rbenv-gem-rehash
git clone https://github.com/ianheggie/rbenv-binstubs.git "$(rbenv root)/plugins/rbenv-binstubs"
```

### Mac OS

```
brew install rbenv ruby-build rbenv-gem-rehash
git clone https://github.com/ianheggie/rbenv-binstubs.git "$(rbenv root)/plugins/rbenv-binstubs"
```