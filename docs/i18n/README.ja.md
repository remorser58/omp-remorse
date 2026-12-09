# omp-remorse / omp-ulw — 概要と使い方

[English](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.en.md) · [日本語](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.ja.md) · [한국어](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.ko.md) · [简体中文](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.zh-CN.md)

omp-remorse には omp-ulw 拡張が収録されています。OMP のモデル別プロンプトと、計画・実行・調査・レビューに使うセッション単位の ULW ワークフローを提供します。

このフォークの概要です。既存 README 全文の翻訳ではありません。

このリポジトリは次のプロジェクトの公開フォークです: [dbc-hbin/omp-superkit](https://github.com/dbc-hbin/omp-superkit).

## 主な機能

- セッションで ULW を有効にし、必要なときに専門ワークフローのコマンドを選べます。
- モデル別プリセットと Markdown のワークフローテンプレートを分けて管理します。
- OMO のワークフローを OMP に適用するときも、プロジェクトの指示と既存の権限範囲を維持します。

## 始め方

先に OMP を導入してこのリポジトリを複製し、拡張フラグで index.ts を読み込みます。複製したリポジトリのディレクトリで次のコマンドを使ってください。スラッシュコマンドの一覧はメイン README にあります。

```sh
omp -e ./index.ts
```

## 動作条件と範囲

既存の OMP 環境に追加する拡張であり、単独のモデルサービスではありません。互換性はホストの拡張 API に依存します。出典と個別リソースのライセンスは upstream/ と各スキルのディレクトリを参照してください。

## よくある質問

### /ulw はすべての専門ワークフローを自動で呼び出しますか。

いいえ。通常の /ulw は専門ワークフローを自動で有効にしないと README に明記されています。目的に合うコマンドを選んでください。

### モデル用プロンプトはどこにありますか。

実行時のプリセットは upstream/presets.js、OMP 向けの調整は presets.ts にあります。prompts/ はワークフロー呼び出し用のテンプレートです。

## 元のドキュメント

- [README.md](https://github.com/remorser58/omp-remorse/blob/main/README.md)
- [index.ts](https://github.com/remorser58/omp-remorse/blob/main/index.ts)
- [presets.ts](https://github.com/remorser58/omp-remorse/blob/main/presets.ts)
- [upstream/presets.js](https://github.com/remorser58/omp-remorse/blob/main/upstream/presets.js)
- [upstream](https://github.com/remorser58/omp-remorse/tree/main/upstream)

参照したソース: [45cd8398d5ac](https://github.com/remorser58/omp-remorse/commit/45cd8398d5acfd644f6e2920671b157c39627296).
