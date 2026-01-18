# Environment Setup

## **0. homebrewとgitをインストール**
### HomebrewとGitの確認
以下を実行してバージョンが表示されたなら、以下のインストールはSkipしてOK。
```bash
$ brew -v
$ git -v
```

### インストール方法
```bash
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
$ brew install git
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
aliasを設定することで、コマンドを短縮できる。上記のように設定することで、例えば`git checkout branch-a`を`git co branch-a`とできる。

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
```

## **3. ローカルでアプリケーションを起動**
```bash
$ npm run dev
```
[http://localhost:3000](http://localhost:3000)にアクセスする。

## **4. コード成形: Prettier + ESlint の設定方法**
コードスタイルは人によって様々で、それをPRで指摘されてしまうのはストレスなので、自動成形ルールを定めてこれを解決する。
1. プロジェクトのルートディレクトリ(`mahjong-record-app`のこと)に `.vscode/settings.json` を作成。ちなみにこの`.vscode/settings.json`はバージョン管理されないようにしているので、好きにいじってOK。内容は以下の通り。
```json
{
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ],
  "files.eol": "\n",
  "prettier.requireConfig": true,
  "prettier.tabWidth": 2,
  "editor.defaultFormatter": "rvest.vs-code-prettier-eslint",
  "editor.tabSize": 2
}
```
2. 以下の VScode 拡張機能をインストール。
  - [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
  - [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
  - [Prettier-ESLint](https://marketplace.visualstudio.com/items?itemName=rvest.vs-code-prettier-eslint)
3. `npm i` か `npm ci` を実行。多分前者で十分。
4. VScode を再起動。
5. 改行をいっぱい入れたり、適当なコンポーネントの import order をいじってみて、保存する。ファイルが正しく成形されたら成功。
6. (上記で動作しない場合)VScodeの設定を開き(cmd + ,)、検索ボックスに"format"などと入れる。タブを"ワークスペース"に設定した上で以下のFormat On Saveにチェックし、Default FormatterをPrettier ESLintに設定する。
<img width="1196" height="779" alt="image" src="https://github.com/user-attachments/assets/d6e22e60-f75e-468f-9703-1c09185efa54" />

## **5. githooksの有効化**
4.のlinterが正常に動作しなかった場合でもコードの自動補完ルールが保たれるようにするため、コミット前にprettierとeslintによる成形を自動で行うカスタムフックを追加した。これを利用するためには、各自のローカル環境で.githooksディレクトリにパスを通す必要がある。
```sh
$ git config core.hooksPath .githooks
```

## **6. Optional**
おすすめのVScode拡張機能。
- [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens): 各行の変更が誰の変更かがわかりやすくなる。
- [Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme): なんかVScodeのファイルアイコンがいい感じになる。