# DVWA ハンズオン資料

プログラミング初学者の会向け、DVWAを使ったWebセキュリティ入門ハンズオンの資料です。

## 構成

- [`slides/01_lecture.md`](slides/01_lecture.md) — 講義スライド(1時間想定)
- [`slides/02_handson_guide.md`](slides/02_handson_guide.md) — 実習ガイドスライド(2時間想定)
- [`scripts/dvwa_client.py`](scripts/dvwa_client.py) — ログイン・Security Level設定などを共通化した小さなヘルパー
- [`scripts/brute_force.py`](scripts/brute_force.py) — Stage 1: `admin`を対象にした総当たり攻撃のデモスクリプト
- [`scripts/enumerate_and_spray.py`](scripts/enumerate_and_spray.py) — Stage 2: Authorisation Bypass(`get_user_data.php`)でユーザー名を洗い出し、Password Sprayingで複数アカウントに広げるデモスクリプト
- [`scripts/sqli_dump.py`](scripts/sqli_dump.py) — Part 4: SQL Injection(UNION SELECT)で全ユーザーのログインID・パスワードハッシュを直接ダンプし、ワードリストでクラックするデモスクリプト
- [`scripts/wordlists/rockyou-sample.txt`](scripts/wordlists/rockyou-sample.txt) — rockyou.txt風の代表的なパスワード36件(本物の説明はファイル冒頭のコメント参照)

スライドはいずれも[Marp](https://marp.app/)形式のMarkdownです。

## スライドの見方 / 出力方法

### VSCode拡張機能で見る場合

1. VSCodeに[Marp for VS Code](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode)拡張機能をインストール
2. `.md` ファイルを開き、右上のプレビューアイコンでスライド表示

### CLIでPDF/HTML/PPTXに出力する場合

```sh
npx @marp-team/marp-cli slides/01_lecture.md -o lecture.pdf
npx @marp-team/marp-cli slides/02_handson_guide.md -o handson_guide.pdf
```

## Brute Forceデモスクリプトの実行方法

標準ライブラリのみで書かれているため、参加者のPCにPythonが入っていなくても
Dockerさえあれば実行できます(DVWAコンテナが `docker compose up -d` で起動している前提)。

```sh
# Stage 1: admin を対象にパスワードを総当たり
docker run --rm \
  --add-host=host.docker.internal:host-gateway \
  -v "$(pwd)/handson/scripts:/scripts" \
  -w /scripts \
  python:3-slim \
  python brute_force.py

# Stage 2: 氏名からユーザー名を推測し、複数アカウントに広げる
docker run --rm \
  --add-host=host.docker.internal:host-gateway \
  -v "$(pwd)/handson/scripts:/scripts" \
  -w /scripts \
  python:3-slim \
  python enumerate_and_spray.py

# Part 4: SQL Injection (UNION SELECT) で全ユーザーを直接ダンプ+クラック
docker run --rm \
  --add-host=host.docker.internal:host-gateway \
  -v "$(pwd)/handson/scripts:/scripts" \
  -w /scripts \
  python:3-slim \
  python sqli_dump.py
```

- `--add-host=host.docker.internal:host-gateway` は、コンテナからホスト上の
  DVWA(`127.0.0.1:4280`)へ到達するためのおまじないです。Docker Desktop
  (Mac/Windows)では無くても動きますが、Linux上のDocker Engineでは必須なので
  常につけておくと環境差を気にせず済みます。
- ローカルにPython 3が入っていれば、`python3 scripts/brute_force.py`
  (スクリプト内のURLを `http://127.0.0.1:4280` に書き換えて)でも直接実行できます。
- デフォルトでは同梱の `wordlists/rockyou-sample.txt`(36件)を使いますが、
  第1引数に別のワードリストファイルを渡せば差し替えられます:
  `python brute_force.py /path/to/rockyou.txt`
  (本物のrockyou.txtは[SecLists](https://github.com/danielmiessler/SecLists)や
  Kali Linux `/usr/share/wordlists/rockyou.txt.gz` から入手できますが、
  140万行あるため全件試すと時間がかかります)
- `enumerate_and_spray.py` は5アカウント中3アカウント(`admin`, `gordonb`, `pablo`)
  しか見つけられません。残り2つ(`1337`, `smithy`)はニックネーム由来で命名規則から
  外れているためで、これは意図した挙動です。
- `sqli_dump.py` はSQL Injection(UNION SELECT)で5アカウント全員の
  ログインIDとパスワードハッシュを直接ダンプし、同じワードリストでMD5を
  クラックして平文パスワードまで特定します。`enumerate_and_spray.py` が
  見つけられなかった `1337` / `smithy` も含め、100%正確に判明します。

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
