# DVWA ハンズオン資料

プログラミング初学者の会向け、DVWAを使ったWebセキュリティ入門ハンズオンの資料です。

## 構成

- [`slides/01_lecture.md`](slides/01_lecture.md) — 講義スライド(1時間想定)
- [`slides/02_handson_guide.md`](slides/02_handson_guide.md) — 実習ガイドスライド(2時間想定)

いずれも[Marp](https://marp.app/)形式のMarkdownです。

## スライドの見方 / 出力方法

### VSCode拡張機能で見る場合

1. VSCodeに[Marp for VS Code](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode)拡張機能をインストール
2. `.md` ファイルを開き、右上のプレビューアイコンでスライド表示

### CLIでPDF/HTML/PPTXに出力する場合

```sh
npx @marp-team/marp-cli slides/01_lecture.md -o lecture.pdf
npx @marp-team/marp-cli slides/02_handson_guide.md -o handson_guide.pdf
```

## 想定タイムテーブル

| 時間 | 内容 |
|------|------|
| 60分 | 講義(`01_lecture.md`) |
| 120分 | 実習(`02_handson_guide.md`) |

実習は、環境構築(Part 0-1)は運営と参加者全員で進め、
Brute Force 〜 XSS(Part 2-5)は運営と並走、
早く終わった参加者は発展課題(Part 6)へ自分のペースで進む構成にしています。

## 事前準備(参加者への案内)

- VSCodeのインストール
- Docker / Docker Composeのインストール
- (可能であれば)このリポジトリの事前clone
