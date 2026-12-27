# Matchaism Portal

[![pages-build-deployment](https://github.com/matchaism/website/actions/workflows/pages/pages-build-deployment/badge.svg?branch=deploy)](https://github.com/matchaism/website/actions/workflows/pages/pages-build-deployment) [![get-atcoder-user-history-json](https://github.com/matchaism/website/actions/workflows/get-atcoder-user-history-json.yml/badge.svg?branch=deploy)](https://github.com/matchaism/website/actions/workflows/get-atcoder-user-history-json.yml)

[Matchaism Portal](https://portal.matchaism.net/)で公開

## Structure

### `./*.html`

- 基本となるページは全てここに配置
- 英語版は`./eng/`直下に配置

### `./(lifehack|work)/*.html`

- 制作物(lifehack|work)の詳細を紹介するページはここに配置
- `./work.html`からジャンプ可能

### `./component/`

- `./component/header.html`: 各種ページ上部のヘッダー
- `./component/(lifehack|work)/`: `./work.html`に掲載するworkやlifehackの中身はここ

## Develop

- masterブランチへのmergeは、リポジトリ(GitHub)上で実施し、ローカルでは実施しないこと

1. 開発用ブランチを作成
   - ブランチ名: `develop/{branch-name}(#issue-no)`
     - 必要に応じて`#issue-no`を末尾に付与
2. 開発用ブランチで開発作業
   - masterブランチのcommitが先行した場合は差分を取り込むこと
     - `git rebase -i master`など
     - masterブランチへのPR/merge時のコンフリクト回避のため
3. リモートリポジトリへpush
4. 開発用ブランチからmasterブランチへPR/merge

## Deploy

1. masterブランチからdeployブランチへPR/merge
2. (任意)(自動) AtCoderの成績を取得するCIを実行
   - ワークフロー`get-atcoder-user-history-json`(`get-atcoder-user-history-json.yml`)を実行
     - deployブランチに対するpush時に自動実行
3. (自動) GitHub Pagesを更新するCIを実行
   - ワークフロー`pages-build-deployment`を実行
     - deployブランチに対するpush時に自動実行
4. deployブランチがmasterブランチから先行する場合、差分を取り込み
   - commitログをなるべく残さないように、差分を取り込むこと
     - 例1: `git rebase -i deploy`
     - 例2: `git merge --no-commit --no-ff deploy`

### 対象の外部サイトの投稿をArchiveページに反映

- 対象の外部サイトで実施した投稿に関する情報を、Archiveページに掲載
- 対象の外部サイト: hatena, Qiita, Docswell

#### はてなブログ

1. はてなブログへ投稿した記事情報を取得するCIを実行 (deployブランチで実施)
   - ワークフロー`Fetch Hatena Articles`(`fetch_hatena.yml`)を実行
     - `Hatena article URLs`: `{url}( {url} ...)`
2. はてなブログへ投稿した記事情報を、Archive Pagesに反映するCIを実行 (deployブランチで実施)
   - ワークフロー`Update Archive Pages`(`update_archive_pages.yml`)を実行
     - `Sites`: `{site}( {site} ...)`
       - `site`: `hatena`, `Qiita`, `Docswell`
     - `Years`: `{yyyy}( {yyyy} ...)`
3. Deployの手順2-3を実施
