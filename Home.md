<a id="top"></a>

# githubの使い方などについて

## 目次
1. [概要](#overview)
2. [使い方](#howTo)
3. [gitコマンド](#gitCommand)

<a id="overview"></a>

## 1. 概要〜githubとは〜
GitHubとは、Gitの仕組みを利用して、世界中の人々が自分の作品(プログラムコードやデザインデータなど)を保存、公開できるようにしたウェブサービスの名称。<br>
その名の通り、「Git」の「ハブ：拠点・中心・集まり」という意味である。GitHubは、GitHub社によって運営されており、個人・企業問わず無料で利用が可能。<br>
GitHubに作成されたリポジトリ（保存庫のようなもの）は、基本的にすべて公開されるが、指定したユーザーからしかアクセスができないプライベートなレポジトリを作ったりできる。<br>
また、各プロジェクトにwiki（メモ書き）やタスク管理ツールなど、コラボレーションのための機能も充実しているのが特徴。<br>
※詳細については、[GitHubとは何か](https://www.sejuku.net/blog/7901)参照。<br>
余談として、GitHubには個人向けの他に組織（チーム）でリポジトリ管理するための **「organization」** が存在する。<br>
ここで活用しているサービスは「organization」である。<br>
※詳細については、[Organizationとは](https://tonari-it.com/github-organization/)参照。

<a id="howTo"></a>

## 2. 使い方
### 2-1. 事前準備
  * gitインストール<br>
  →[公式サイト](https://git-scm.com/)よりダウンロード及びインストール
  * エディタのインストール<br>
  →vs codeなど<br>

### 2-2. リポジトリの作成〜削除
2-2-1-1. リポジトリの作成<br>
下記いずれかより実施<br>
  * Overviewより「New」をクリック<br>
  ![Overviewからリポジトリ作成](https://user-images.githubusercontent.com/15711628/159696623-dc088184-6889-4703-aef0-746a4a970430.jpg)
  * Repositoriesより「New repository」をクリック<br>
  ![Repositoriesよりリポジトリ作成](https://user-images.githubusercontent.com/15711628/159696782-f71bdab0-ccec-403b-95a2-1b31b93d55d7.jpg)<br>
2-2-1-2. リポジトリ名などの設定<br>
  * Owner: リポジトリ所有者を選択<br>
  1. Repository name: リポジトリの名称<br>
  →あとから変更可能（2-2-1-4）参照
  2. Description: リポジトリの概要(任意)<br>
  3. Public/Private: リポジトリの公開/非公開設定<br>
  4. Initialize this repository with: 予めGitHubがテンプレファイルを用意してくれる(任意)
  ![リポジトリ名などの設定](https://user-images.githubusercontent.com/15711628/159696967-afd9f7bb-b7b8-4837-b12f-9a059bbbaf08.jpg)
2-2-1-3. セットアップ<br>
※2-2-1-2でREADMEやLICENCEの選択などを行った場合は不要<br>
![セットアップ](https://user-images.githubusercontent.com/15711628/159697097-e2f39c79-8ec8-40f2-9e49-7dd9c61adac4.jpg)<br>
2-2-1-4. リポジトリ名変更及び削除<br>
2-2-1-4-1. リポジトリ名変更<br>
![リポジトリ名変更](https://user-images.githubusercontent.com/15711628/159697229-17315cbe-5cd4-402e-b432-1506816dd735.jpg)<br>
2-2-1-4-2. リポジトリの公開/非公開設定<br>
![リポジトリの公開/非公開設定](https://user-images.githubusercontent.com/15711628/159697335-93d3eef3-e76c-4dfe-9f40-ae825ebdc5bd.jpg)<br>
2-2-1-4-3. リポジトリの削除<br>
![リポジトリの削除](https://user-images.githubusercontent.com/15711628/159697508-81be54d5-5efd-4fbc-a4a2-3068ca3f37b7.jpg)<br>

### 2-3. リポジトリのソース取得〜更新
2-3-1. ソース取得<br>
2-3-1-1. 取得したリポジトリのページで「①Code」→「②HTTPS」→③でリポジトリURLコピー<br>
※取得方式で②の選択は変わる<br>
![リポジトリURLコピー](https://user-images.githubusercontent.com/15711628/159697778-6ca75282-0464-44a0-9c25-b03420f72732.jpg)<br>
2-3-1-2. gitクローン<br>
gitBashやターミナルソフト（Windowsであれば、PowerShellなど）で下記コマンド入力

```
git clone <コピーしたURL>
例
git clone https://github.com/develop-consultation/sample.git
```
![gitクローン](https://user-images.githubusercontent.com/15711628/159697927-3e6fad4a-c57a-4662-8014-92a6aaacca34.jpg)<br>
2-3-2. ソース更新<br>
2-3-2-1. フォルダのファイル状況確認<br>
クローンしたリポジトリのフォルダ配下で下記コマンド入力<br>

```
git status
```
![gitステータスなし](https://user-images.githubusercontent.com/15711628/159698043-cc463da7-48bf-4f30-bd7c-1a98614f12c6.jpg)<br>
※ない場合<br>
![gitステータスなし](https://user-images.githubusercontent.com/15711628/159698135-bf8579fb-cddb-4ab0-b525-6a486110fadc.jpg)<br>
2-3-2-2. ファイルを追加<br>
vsCodeでやる場合<br>
「①ソース管理」→「②ファイル追加」→「③コメント入力」→ Ctrl+Enterキー押下 →「 Sync Changes」押下<br>
![vsCodeでgitにファイル追加](https://user-images.githubusercontent.com/15711628/159698382-ed9c0fc9-e408-4b4c-ad5e-e71adfd2bead.jpg)<br>
コマンドでやる場合<br>
クローンしたリポジトリのフォルダ配下で下記コマンド入力<br>

```
①git add <ファイル>
②git commit -m <コメント>
③git push <対象ブランチ>
```
![vsCodeでgitにファイル追加](https://user-images.githubusercontent.com/15711628/159698466-6c44586a-54e7-4e4f-8435-c2c8e1e0ccae.jpg)<br>

<a id="gitCommand"></a>

## 3. gitコマンド
* [【初心者】Gitコマンドの使い方を体系的に覚える【一覧あり】](https://kitsune.blog/git-command)<br>
* [よく使うGitコマンド19選！使い方を初心者向けにわかりやすく解説](https://www.sejuku.net/blog/5816)<br>
* [Gitでよく使うコマンド一覧](https://qiita.com/uhooi/items/c26c7c1beb5b36e7418e)<br>
* [gitコマンド チートシート](https://qiita.com/TaaaZyyy/items/b2b68aec99789374a204)

[トップに戻る](#top)
