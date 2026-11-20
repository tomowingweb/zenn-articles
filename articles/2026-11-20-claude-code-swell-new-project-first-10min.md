---
title: "GitHubテンプレートから新規SWELL案件を立ち上げる：Claude Codeとの最初の10分間"
emoji: "⚡"
type: "tech"
topics: ["wordpress", "swell", "claudecode", "childtheme", "github"]
published: false
---

## はじめに

[前回の記事](https://zenn.dev/tomowingweb/articles/2026-11-13-claude-code-swell-template-repo-new-project)では、CLAUDE.md＋プロンプトテンプレートをGitHubのテンプレートリポジトリ化し、新規案件のセットアップを「コマンド数本＋TODO埋め」で完了させる仕組みを紹介しました。

本記事では、実際にそのテンプレートを使って新規案件を立ち上げるシナリオを再現します。**Claude Codeを起動してからセットアップが完了するまでの約10分間のやりとり**を通じて、テンプレートリポジトリ＋CLAUDE.md連携の実用性を確認します。

想定シナリオは「地元の接骨院サイトをリニューアルする副業案件を受注した」です。

## 環境

- WordPress 6.x + SWELL子テーマ
- MAMP 6.x（ローカル開発環境）
- レンタルサーバー：エックスサーバー
- Claude Code on the Web
- GitHub CLI（`gh`）
- テンプレートリポジトリ：`tomowingweb/swell-child-theme-template`

## 実装内容

### Step 1：テンプレートからリポジトリを作成する（約2分）

案件情報が決まったら、まずGitHub CLI でリポジトリを作成します。

```bash
gh repo create seikotsu-tanaka-child-theme \
  --template tomowingweb/swell-child-theme-template \
  --private \
  --clone

cd seikotsu-tanaka-child-theme
```

これだけで以下のファイルが揃った状態のリポジトリができあがります。

```
seikotsu-tanaka-child-theme/
├── .github/
│   └── ISSUE_TEMPLATE/
│       └── setup-checklist.md
├── inc/
│   └── .gitkeep
├── prompts/
│   ├── 01-setup.md
│   ├── 02-debug.md
│   ├── 03-customize.md
│   └── 04-handover.md
├── CLAUDE.md              ← TODO: が4箇所残っている
├── README.md
├── functions.php
└── style.css              ← TODO: が2箇所残っている
```

CLAUDE.md と style.css には `TODO:` プレースホルダーが残っています。これを手動で埋めても良いのですが、ここからClaude Codeに任せます。

### Step 2：Claude Codeを起動する（約1分）

```bash
claude
```

起動直後、Claude Codeは自動的に `CLAUDE.md` を読み込みます。すると次のようなメッセージが来ます（実際のやりとりを再現）：

```
Claude: CLAUDE.mdを確認しました。
        案件固有の変数に未設定のTODOが見つかりました。

        以下の情報を教えていただければ、CLAUDE.mdとstyle.cssを
        まとめて更新してコミットします。

        1. 案件スラッグ（例: seikotsu-tanaka）
        2. 関数名プレフィックス（例: st_）
        3. ローカル（MAMP）のPHPバージョン
        4. 本番サーバーの種類（エックスサーバー / さくらサーバー / 他）
        5. style.cssに設定するTheme Name
        6. 作者名（Author）
```

質問が一度にまとまっています。前回説明したとおり、CLAUDE.mdの `TODO:` プレースホルダーがClaudeへの暗黙の指示として機能しています。

### Step 3：案件情報を一括回答する（約2分）

```
User: では以下でお願いします。

      1. 案件スラッグ: seikotsu-tanaka
      2. 関数名プレフィックス: st_
      3. PHPバージョン（ローカル・本番ともに）: 8.2
      4. 本番サーバー: エックスサーバー
      5. Theme Name: SWELL Child by Tanaka Seikotsu
      6. 作者名: tomowingweb
```

これに対してClaudeは以下を実行します：

1. `CLAUDE.md` の `TODO:` 行を案件情報で書き換え
2. `style.css` の `TODO:` 行をTheme Name・Authorで書き換え
3. `git add` → `git commit -m "chore: 案件固有変数を設定"` を実行

```
Claude: CLAUDE.mdとstyle.cssを更新してコミットしました。

        更新内容：
        - CLAUDE.md: 案件スラッグ、関数名プレフィックス、PHPバージョン、
                     本番サーバー、子テーマTheme Nameを設定
        - style.css: Theme Name、Authorを設定

        $ git log --oneline -3
        a1b2c3d chore: 案件固有変数を設定
        9e8f7a6 Initial commit from template
```

セットアップの核心部分が完了しました。

### Step 4：セットアップチェックIssueを発行する（約1分）

続けてGitHub Issueでセットアップチェックリストを発行します。これはClaude Codeから指示しても良いですし、GitHubのWeb UIから手動で発行しても構いません。

```
User: セットアップチェックリストのIssueを発行してください。
```

```
Claude: gh issue create を実行します。

        $ gh issue create \
          --title "新規案件セットアップ: seikotsu-tanaka-child-theme" \
          --template setup-checklist.md

        Issue #1 を作成しました。
        URL: https://github.com/tomowingweb/seikotsu-tanaka-child-theme/issues/1
```

これにより、以降のセットアップ作業はIssue上でチェックを入れながら進められます。

### Step 5：子テーマの初期ファイルを生成する（約4分）

案件変数のセットアップが完了したので、いよいよ本来の作業に入ります。

```
User: この案件は接骨院のコーポレートサイトです。
      必要な機能は「スタッフ紹介カスタム投稿タイプ」と
      「Contact Form 7によるお問い合わせフォーム」です。
      prompts/01-setup.mdのテンプレートに沿って
      子テーマの初期ファイルを生成してください。
```

ClaudeはCLAUDE.mdの案件固有変数を参照し、`prompts/01-setup.md` のテンプレートに沿って生成します。

```
Claude: prompts/01-setup.mdを参照します。
        案件固有変数（st_プレフィックス、PHP 8.2対応）を使って
        以下のファイルを生成します。

        生成ファイル：
        - inc/register-cpt-staff.php   # スタッフ紹介CPT
        - inc/cf7-custom.php           # CF7カスタマイズ
        - README.md                    # カスタマイズ一覧を更新

        生成が完了したらgit commitします。よろしいですか？

User: お願いします。

Claude: 3ファイルを生成してコミットしました。

        $ git log --oneline -3
        d4e5f6g feat: スタッフ紹介CPTとCF7初期設定を追加
        a1b2c3d chore: 案件固有変数を設定
        9e8f7a6 Initial commit from template
```

ここまでで、**リポジトリ作成からClaude Codeを用いた初期ファイル生成まで、約10分で完了**しました。

### テンプレートを経由しない場合との比較

テンプレートリポジトリ化前のフローと比較すると：

| 作業 | Before（テンプレートなし） | After（テンプレートあり） |
|---|---|---|
| リポジトリ作成 | 手動でファイルを用意（15〜30分） | `gh repo create --template` 1コマンド（1分） |
| CLAUDE.md作成 | ゼロから記述（20〜40分） | TODOを埋めるだけ（2分） |
| prompts/整備 | 毎回コピー＆修正（10〜20分） | テンプレートに含まれている（0分） |
| Claudeへの説明 | セッションのたびに実施 | CLAUDE.mdが自動で提供（0分） |
| 初期ファイル生成 | テンプレート参照しながら依頼（10〜20分） | 一言依頼で完了（4分） |
| **合計** | **55〜130分** | **約10分** |

案件立ち上げの時間コストが劇的に削減されました。

## ポイント

### 「TODO:」プレースホルダーがClaudeを能動的にする

セットアップ情報の聞き出しをClaudeが自発的に行ったのは、CLAUDE.mdに `TODO:` プレースホルダーがあったからです。

Claudeは「TODO:が残っている = 未設定の必須情報がある = ユーザーに確認が必要」と解釈します。これはプロンプトに明示的な指示を書かなくても機能します。**プレースホルダーそのものがClaudeへの指示**になっています。

逆に、テンプレート設計時に `TODO:` を使わず `例:` や `デフォルト値:` を入れてしまうと、Claudeは「既に値が入っている」と解釈してそのまま使ってしまうことがあります。ここは設計上の注意点です。

### 質問は一度にまとめて来る

Claudeが6項目を一度にまとめて質問したのは意図的な動作です。CLAUDE.mdには「セッション開始時に最初にすること」として「TODO:の確認」が書かれており、Claudeはその指示に従って必要な情報をすべて洗い出してから一括で聞いてきます。

毎回1問ずつ聞いてくるUIは会話としては自然ですが、副業の作業効率的には「一括で答えられる方が速い」です。CLAUDE.mdの書き方でこの挙動をコントロールできます。

### チェックリストIssueは手を動かすトリガーになる

GitHub IssueのセットアップチェックリストはClaude Codeとは直接関係ありませんが、副業では重要です。複数案件を並走させていると「あの案件、MAMPへのWordPressインストールどこまでやったっけ」という状態になりがちです。

Issueのチェックリストは「次に何をすべきか」が一目でわかるので、週1〜2時間しか作業時間が取れない副業スタイルでも進捗を管理できます。

### テンプレートの限界：案件ごとの差分をどう扱うか

今回の接骨院案件では「スタッフ紹介CPT」と「CF7」でしたが、案件によっては「ECサイト機能（WooCommerce）」「会員サイト機能（MemberPress）」など、テンプレートに含めると肥大化するオプション機能が出てきます。

これらは `prompts/` に「オプション機能追加手順」として別ファイルで持ち、必要なときだけClaudeに参照させる運用が現実的です。テンプレート本体はミニマムに保ちつつ、ナレッジはプロンプトファイルとして蓄積する構造が、長期的に使い続けられる設計です。

## まとめ

GitHubテンプレートリポジトリ＋CLAUDE.mdの組み合わせにより、**新規SWELL案件の立ち上げが約10分で完了する**ようになりました。

シリーズを振り返ると：

| 記事 | 解決した課題 |
|---|---|
| [プロンプトテンプレート](https://zenn.dev/tomowingweb/articles/2026-10-30-claude-code-swell-prompt-templates) | 毎回ゼロからプロンプトを書くコスト |
| [CLAUDE.md統合](https://zenn.dev/tomowingweb/articles/2026-11-06-claude-code-claudemd-prompt-integration) | セッション開始のオリエンテーションコスト |
| [テンプレートリポジトリ化](https://zenn.dev/tomowingweb/articles/2026-11-13-claude-code-swell-template-repo-new-project) | 新規案件ごとのCLAUDE.md作成コスト |
| **今回（ライブシナリオ）** | **全体の流れを通した時間コストの実証** |

副業でWordPress案件を継続的にこなす上で、**繰り返し発生する定型コストを一度の投資で除去する**という考え方が大切です。Claude Codeはその「一度の投資」を加速するツールとして機能しています。

次回は、このシリーズで構築した仕組みを運用して数ヶ月が経った視点から**「実際に効いたカスタマイズ」と「効かなかったカスタマイズ」**を振り返る予定です。
