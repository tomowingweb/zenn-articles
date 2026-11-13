---
title: "SWELL子テーマのCLAUDE.md＋プロンプト構成をGitHubテンプレートリポジトリ化して新規案件を即起動する"
emoji: "🚀"
type: "tech"
topics: ["wordpress", "swell", "claudecode", "childtheme", "github"]
published: false
---

## はじめに

[前回の記事](https://zenn.dev/tomowingweb/articles/2026-11-06-claude-code-claudemd-prompt-integration)では、`CLAUDE.md` にプロンプトテンプレートへの参照と案件固有変数を持たせることで、**セッション開始直後からClaudeが「このプロジェクトの文脈を理解した状態」で動ける**仕組みを紹介しました。

ところが、この仕組みを新規案件ごとにゼロから作るのは手間です。「次の案件でも同じ構成を使いたいけれど、また `prompts/` ディレクトリを手動でコピーするのか…」という問題が出てきます。

本記事では、**前回構築した `CLAUDE.md` ＋ `prompts/` の構成をGitHubのテンプレートリポジトリとして公開し、新規案件のセットアップ時間をコマンド数分に短縮する**方法を紹介します。

## 環境

- WordPress 6.x + SWELL子テーマ（GitHub: `tomowingweb/claudecode`）
- MAMP 6.x（ローカル開発環境）
- レンタルサーバー：エックスサーバー
- Claude Code on the Web
- GitHub CLI（`gh`）

## 実装内容

### テンプレートリポジトリ化の基本構成

GitHubにはリポジトリを「テンプレートリポジトリ」として設定する機能があります。これを使うと、`gh repo create --template` で既存リポジトリのファイル構成をそのままコピーした新しいリポジトリを作れます。

今回作るテンプレートリポジトリのファイル構成は以下のとおりです。

```
swell-child-theme-template/
├── .github/
│   └── ISSUE_TEMPLATE/
│       └── setup-checklist.md   # 新規案件セットアップのチェックリスト
├── inc/
│   └── .gitkeep                 # 機能別PHPファイルを置く場所
├── prompts/
│   ├── 01-setup.md              # セットアップ時のプロンプトテンプレート
│   ├── 02-debug.md              # デバッグ・レビュー時のプロンプトテンプレート
│   ├── 03-customize.md          # 機能追加・カスタマイズ時のプロンプトテンプレート
│   └── 04-handover.md           # 引き継ぎドキュメント生成時のプロンプトテンプレート
├── CLAUDE.md                    # Claudeへの仕様書（変数はプレースホルダー）
├── README.md                    # 人間向けのプロジェクト説明
├── functions.php                # requireのみ（ロジックは書かない）
└── style.css                    # 子テーマの必須ヘッダー
```

ポイントは `CLAUDE.md` の変数部分を**プレースホルダー**にしておくことです。

### CLAUDE.mdのプレースホルダー設計

テンプレート用の `CLAUDE.md` では、前回の案件固有変数を以下のようにプレースホルダーに置き換えます。

```markdown
## 3. 案件固有の変数（このプロジェクトの固定値）

Claudeへ：以下の値を、プロンプトテンプレートの `[角括弧]` 変数の代わりに使ってください。
新規案件セットアップ後、`TODO:` の行を必ず書き換えてください。

| 変数名 | 値 |
|---|---|
| `[案件スラッグ]` | `TODO: 案件スラッグを設定（例: wingweb）` |
| `[関数名プレフィックス]` | `TODO: 関数名プレフィックスを設定（例: wingweb_）` |
| `[PHPバージョン（ローカル）]` | `TODO: MAMPのPHPバージョンを確認して設定（例: 8.2）` |
| `[PHPバージョン（本番）]` | `TODO: 本番サーバーのPHPバージョンを設定（例: 8.2）` |
| `[WordPressバージョン]` | `TODO: インストール済みのWordPressバージョンを設定` |
| `[SWELLバージョン]` | `TODO: インストール済みのSWELLバージョンを設定` |
| `[本番サーバー]` | `TODO: 本番サーバーを設定（例: エックスサーバー）` |
| `[子テーマのTheme Name]` | `TODO: style.cssのTheme Nameを設定` |
| `[style.cssのTemplate値]` | `swell`（固定値・小文字） |
```

`TODO:` を使うことで、テンプレートから作成した直後に何を書き換えるべきかがClaudeにも人間にも一目瞭然になります。

### GitHubテンプレートリポジトリの設定手順

1. GitHubでテンプレート用の新規リポジトリ（例: `swell-child-theme-template`）を作成します。
2. 上記のファイル構成をプッシュします。
3. リポジトリの Settings → General の「Template repository」チェックボックスをオンにします。

これで、テンプレートリポジトリが完成します。

### 新規案件のセットアップフロー

テンプレートリポジトリができたら、新規案件のセットアップは以下のコマンドで完了します。

```bash
# 1. テンプレートから新規リポジトリを作成
gh repo create <新規案件スラッグ>-child-theme \
  --template tomowingweb/swell-child-theme-template \
  --private \
  --clone

# 2. ローカルへ移動
cd <新規案件スラッグ>-child-theme

# 3. Claude Codeを起動
claude
```

Claude Codeを起動すると、`CLAUDE.md` を自動で読み込みます。`TODO:` の行を見つけたClaudeは「案件固有の変数が未設定です。以下を教えてください」と自動的に確認してきます。

### Claude Codeとのセットアップ会話例

```
Claude: CLAUDE.mdを確認しました。案件固有の変数にTODOが残っています。
        以下を教えていただければ、CLAUDE.mdを更新します。

        1. 案件スラッグ（例: client-yamada）
        2. 関数名プレフィックス（例: yamada_）
        3. ローカル（MAMP）のPHPバージョン
        4. 本番サーバーの種類
        5. 子テーマのTheme Name（style.cssのTheme Nameフィールド）

User: スラッグは yokohama-dental、プレフィックスは yd_、
      PHPはローカル・本番ともに8.2、サーバーはエックスサーバー、
      Theme Nameは "SWELL Child by YD" でお願いします。

Claude: CLAUDE.mdを更新します。
        [変数を書き換えてgit commitまで実行]
```

この会話だけで、案件固有変数の設定とコミットが完了します。前回記事で紹介した「6ステップの手順」がさらに短縮されました。

### style.cssと functions.php のプレースホルダー

テンプレートの `style.css` も同様にプレースホルダーを入れておきます。

```css
/*
Theme Name: TODO: テーマ名を設定（例: SWELL Child by YD）
Theme URI:
Description: SWELL Child Theme
Author: TODO: 作者名を設定
Author URI:
Version: 1.0.0
Template: swell
Text Domain: swell-child
*/
```

`functions.php` は最初から空のrequireテンプレートにしておきます。

```php
<?php
/**
 * SWELL Child Theme functions and definitions
 * Template: https://github.com/tomowingweb/swell-child-theme-template
 */

// 機能追加時はここに require_once を追記する
// 例: require_once get_stylesheet_directory() . '/inc/admin-ui.php';
```

### .github/ISSUE_TEMPLATE でチェックリストを管理

新規案件ごとにGitHub Issueでセットアップチェックリストを発行すると、抜け漏れを防げます。`.github/ISSUE_TEMPLATE/setup-checklist.md` に以下を用意します。

```markdown
---
name: 新規案件セットアップチェックリスト
about: 新規案件開始時に使用するチェックリスト
---

## セットアップチェックリスト

### リポジトリ
- [ ] テンプレートから新規リポジトリを作成済み
- [ ] CLAUDE.mdの`TODO:`をすべて書き換え済み
- [ ] style.cssの`TODO:`をすべて書き換え済み

### ローカル環境（MAMP）
- [ ] WordPressをインストール済み
- [ ] SWELLをインストール・有効化済み
- [ ] 子テーマをインストール・有効化済み

### 本番環境（エックスサーバー）
- [ ] ドメイン・SSL設定済み
- [ ] WordPressをインストール済み
- [ ] SWELLとライセンスを設定済み

### Claude Code
- [ ] `claude` を起動してCLAUDE.mdの読み込みを確認済み
- [ ] セットアップ完了の旨をIssueにコメント済み
```

## ポイント

### テンプレートリポジトリは「過去の自分からの贈り物」

新規案件のセットアップで毎回同じ手順を踏むのは、**既に解決した問題を再び解決している**ことです。テンプレートリポジトリは、過去の自分が解決した問題の答えを未来の自分に渡す仕組みです。

副業でWordPress案件を複数こなしていると、「SWELL子テーマのセットアップ手順」は完全に定型化されます。これをリポジトリとして固めることで、次の案件は「テンプレートから作ってClaude Codeを起動する」だけで動き始めます。

### `TODO:` プレースホルダーはClaudeへのヒントになる

CLAUDE.mdの `TODO:` プレースホルダーは人間のための視認性だけでなく、Claude Codeへの**暗黙の指示**にもなります。Claudeは「`TODO:`が残っているなら、ここは確認が必要な項目だ」と解釈して、能動的にユーザーへの確認を促します。

明示的な指示がなくても自律的に動いてくれるのは、`CLAUDE.md` を「Claudeへの仕様書」として書いていることの恩恵です。

### テンプレートを更新する習慣

テンプレートリポジトリは作ったら終わりではありません。案件をこなすたびに「このチェックリストに項目を追加すべきだった」「このプロンプトテンプレートをもっと汎用的にできる」という気づきが生まれます。

案件完了後に**テンプレートリポジトリを更新するリマインダーを設定しておく**と、ナレッジが蓄積されていきます。たとえばGitHub Issuesに「案件完了後：テンプレート更新タスク」を自動作成するGitHub Actionsを仕込むことも可能です。

### テンプレートの限界：案件特有の複雑さには適用しない

テンプレートが有効なのは、**繰り返し発生する定型作業**に限られます。たとえば「WooCommerce連携」や「会員サイト機能」のような、すべての案件に共通しない機能は、テンプレートに無理に入れない方がいいです。

テンプレートを肥大化させると、使いにくくなります。「SWELL子テーマのミニマムな出発点」だけをテンプレートに入れ、オプション機能はprompts/に「追加手順」として書いておくのが現実的なバランスです。

## まとめ

CLAUDE.md＋プロンプトテンプレートをGitHubのテンプレートリポジトリ化することで、**新規案件のセットアップが数分で完了する**ようになりました。

変化のまとめ：

| ステップ | Before | After |
|---|---|---|
| リポジトリ作成 | 手動でファイルを用意 | `gh repo create --template` 1コマンド |
| CLAUDE.md設定 | ゼロから記述 | TODOを埋めるだけ |
| prompts/整備 | 毎回コピー＆ペースト | テンプレートに含まれている |
| Claudeへの説明 | セッションのたびに実施 | CLAUDE.mdが自動で提供 |

副業で複数案件を並走させていると、セットアップ作業の「地味な時間コスト」が積み重なります。一度テンプレートを整備すれば、以降の全案件でその投資が回収できます。

次回は、このテンプレートを使って**実際に新規案件を立ち上げるライブシナリオ**を通じて、Claude Codeとの「最初の10分間」のやりとりを詳しく紹介します。
