# nodebrew

https://github.com/hokaccha/nodebrew


## Homebrewをインストール

### Homebrew で nodebrew をインストール

```
$ brew install nodebrew
$ nodebrew setup
```

### Homebrewを使わない場合

```
$ curl -L git.io/nodebrew | perl - setup
```

## nodebrewのパスを通す

```
$ echo 'export PATH=$HOME/.nodebrew/current/bin:$PATH' >> ~/.bash_profile
$ exec $SHELL -l
$ nodebrew help
```


## node.jsをインストール


### バージョンを指定してインストール

- 偶数バージョンは長期サポート版
- 奇数バージョンは最新機能版

```
$ nodebrew ls-remote
$ nodebrew install-binary v8.3.0
```

### 安定版、最新版を指定してインストール

- stable: 安定版 （偶数バージョン）
- latest: 最新版 （奇数バージョン）

```
$ nodebrew install-binary stable
```


## バージョンを切り替える

```
$ nodebrew ls
$ nodebrew use v8.3.0
$ node -v
v8.3.0
```
