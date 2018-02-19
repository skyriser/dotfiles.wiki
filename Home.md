## Vim

初回起動時

```
:call dein#install()
```

## anyenv

*env系は全てanyenvでまとめているが、envのインストールは今のところ手動

```
anyenv install rbenv
anyenv install ndenv
anyenv install phpenv
```

### rbenv

```
rbenv install X.X.X
rbenv global X.X.X
```

### phpenv

```
phpenv install X.X.X --with-openssl
phpenv rehash
composer --version
```