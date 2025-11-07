# Environment Setup

## **0. homebrewとgitをインストール**
### インストール方法
これらが入ってないことは多分ないと思うが、念の為インストール方法を示しておく。
```bash
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
$ brew install git
```
以下を実行してバージョンが表示されたなら、上記のインストールはスキップしてOK。
```bash
$ brew -v
$ git -v
```
### `.gitconfig`の設定
```bash
$ cd ~
$ vim ~/.gitconfig
```
開いたエディタに以下を貼り付けた上で、nameとemailのところを自分のgithubのアカウントに合わせて設定する。
```sh
[user]
    name = your.github.username
    email = your.github.email@xxx.com
[alias]
    cm = commit
    co = checkout
    br = branch
```

## **1. リポジトリをクローン** 
```bash
$ git clone https://github.com/tatsuyano9/mahjong-record-app.git
$ cd mahjong-record-app
$ git pull
```

## **2. 必要なパッケージをインストール**
```bash
$ brew install nvm
$ nvm install $(cat .nvmrc)
$ nvm use $(cat .nvmrc)
$ nvm alias default $(cat .nvmrc)
$ npm install
$ npm run husky:prepare
```

## **3. ローカルでアプリケーションを起動**
```bash
$ npm run dev
```
[http://localhost:3000](http://localhost:3000)にアクセスする。