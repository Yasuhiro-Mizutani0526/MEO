# HALUX ローカル集客改善パッケージ 収益性シミュレーター

GitHub Pages でそのまま公開できる、静的HTML版の収益性シミュレーターです。

## 使い方

1. このフォルダ内の `index.html` と `.nojekyll` をGitHubリポジトリのルートにアップロードします。
2. GitHubのリポジトリで `Settings` → `Pages` を開きます。
3. `Build and deployment` を `Deploy from a branch` にします。
4. `Branch` を `main` / `/root` に設定して保存します。
5. 数十秒〜数分後に表示されるURLから利用できます。

## 特徴

- 外部ライブラリなし。GitHub Pagesでそのまま動作します。
- 初期構築プラン、月額プラン、成果報酬プランをまとめてシミュレーションできます。
- 代理店経由率、代理店手数料、工数単価、固定費、成約率、継続率を変更できます。
- 12か月の売上、粗利、営業利益、MRR、損益分岐月を確認できます。
- 入力内容はブラウザのlocalStorageに保存されます。
- CSV出力に対応しています。

## ファイル構成

- `index.html`：本体。CSSとJavaScriptをすべて内包しています。
- `.nojekyll`：GitHub Pagesでそのまま静的配信するための空ファイルです。
- `README.md`：この説明ファイルです。

