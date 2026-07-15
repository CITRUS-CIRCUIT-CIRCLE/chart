# chart

AnyChart 8.14.1 を使ったシンプルなレーダーチャートのサンプルです。

## 動作確認環境

- 静的な `index.html` 1ファイル構成
- AnyChart の CDN を利用
- ローカル確認時は簡易HTTPサーバを使用

## 使い方

### 1. clone

```bash
git clone git@github.com:CITRUS-CIRCUIT-CIRCLE/chart.git
cd chart
```

### 2. ローカルサーバを起動

このプロジェクトは `index.html` をブラウザで直接開くのではなく、HTTPサーバ経由で確認してください。

```bash
npx serve .
```

起動後、ターミナルに表示されるURL（例: `http://localhost:3000`）をブラウザで開きます。

## 注意点

- `index.html` を Finder でダブルクリックして `file:///...` で開かないこと
- ローカル確認は `npx serve .` などのHTTPサーバ経由で行うこと
- AnyChart はモジュール構成のため、レーダーチャート表示には `anychart-core.min.js` と `anychart-radar.min.js` の両方が必要
- CDN を利用しているため、実行時にはインターネット接続が必要

## 更新方法

編集後は以下で再確認できます。

```bash
npx serve .
```

## GitHub へ反映

```bash
git add .
git commit -m "Update chart"
git push
```
