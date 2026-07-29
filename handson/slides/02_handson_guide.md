---
marp: true
theme: default
paginate: true
size: 16:9
---

# 実習ガイド
## DVWAで攻撃を体験する

このスライドを見ながら、各自のPCで手を動かしていきます。

---

## 進め方のルール

- **Part 0〜1(環境構築)は全員で一緒に**進めます。困ったら遠慮なく声を上げてください
- **Part 2〜5(4つの攻撃)は運営と並走**します
  - 「まずやってみる」→「View Sourceでコードを見る」→「なぜ効いたか確認する」の3ステップを毎回やります
- **早く終わった人はPart 6(発展課題)へ**進んでOKです。答えは教えないので、View Sourceを見ながら自分で考えてみてください

---

# Part 0. 事前確認

---

## 事前確認

以下がインストール・起動できることを確認してください。

```sh
code --version
docker --version
docker compose version
```

うまく表示されない場合は、その場で運営に声をかけてください。

---

# Part 1. 環境構築(全員で)

---

## 1-1. リポジトリのclone

```sh
git clone git@github.com:Shisei-Technologies/DVWA.git
cd DVWA
```

(SSH鍵を設定していない場合は、HTTPS版のURLを運営から共有します)

---

## 1-2. コンテナの起動

```sh
docker compose up -d
```

- DVWA本体(PHP/Apache)と、データベース(MariaDB)のコンテナが起動します
- 初回はイメージのダウンロードに数十秒〜数分かかります

```sh
docker compose ps
```

で2つのコンテナが `running` になっていればOKです。

---

## 1-3. ブラウザでアクセス

<http://127.0.0.1:4280> を開いてください。

ログイン画面が表示されればここまでOKです。

---

## 1-4. データベースのセットアップ

1. ログイン画面で適当な情報を入力して送信 → `setup.php` に自動遷移します
   (または直接 <http://127.0.0.1:4280/setup.php> へアクセス)
2. `Create / Reset Database` ボタンをクリック
3. 完了したらログイン画面へ戻り、以下でログイン
   - ユーザー名: `admin`
   - パスワード: `password`

---

## 1-5. Security Levelを Low に設定

1. 左メニューの `DVWA Security` を開く
2. `Security Level` を **Low** に設定して `Submit`

> Security Levelを上げると同じ攻撃が効かなくなるように対策コードに切り替わります。
> 慣れてきたらMedium/Highでどう対策されているかも見比べてみましょう。

---

# Part 2. Brute Force

---

## この章の流れ

- **Stage 1**: パスワードを総当たりする(Brute Force本体)
- **Stage 2**: そもそも「ユーザーID」をどう特定するか(別の脆弱性 Authorisation Bypass)

---

## スクリプトの実行方法(共通)

Stage 1・2とも、Dockerの公式Pythonイメージでそのまま実行できます
(参加者のPCにPythonが無くてもOK):

```sh
docker run --rm \
  --add-host=host.docker.internal:host-gateway \
  -v "$(pwd)/handson/scripts:/scripts" \
  -w /scripts \
  python:3-slim \
  python <スクリプト名>.py
```

---

## 2-1. まずは手動でやってみる

1. 左メニューの `Brute Force` を開く
2. Username: `admin`、Password: 適当な値でログインを試す(失敗するはず)
3. 大量のパスワード候補を自動的に送り続ければ、いずれ正解に辿り着く

---

## 2-2. スクリプトで自動化する(Stage 1)

`brute_force.py` を実行(`python <スクリプト名>.py` の部分を `python brute_force.py` に):

- ターゲットは `admin` 固定(削除されずに残りがちな、価値の高いデフォルト管理者アカウント)
- パスワードは `wordlists/rockyou-sample.txt`(rockyou.txt風、36件)を1行ずつ試す
  - rockyou.txt: 2009年のRockYou社のSQL Injection被害で流出した実パスワード集。
    ペネトレーションテストの定番辞書
- 流れ: admin/passwordでログイン → Security LevelをLowに設定 → 総当たり実行

> 発展: 第1引数に別ファイルを渡せば、本物のrockyou.txt([SecLists](https://github.com/danielmiessler/SecLists)等)にも差し替え可能

---

## 2-3. View Sourceで確認

ページ下部の `View Source` ボタンを押し、Lowレベルのコードを見てみましょう。

チェックポイント:

- ログイン失敗の回数を数えている処理はあるか?
- 一定回数失敗したらブロックする処理はあるか?
- パスワードの複雑さを強制する仕組みはあるか?

---

## 2-4. なぜ効いてしまうのか

- 試行回数の制限(レートリミット)が **一切ない**
- 何回失敗してもアカウントがロックされない
- → 攻撃者は時間さえかければ、機械的に正解を見つけられる

**対策のヒント**: 試行回数制限、アカウントロック、CAPTCHA、多要素認証

---

## Stage 2. でも "admin" だと、なぜ分かったのか?

`admin` というアカウントが存在すること自体、本来は攻撃者にはわからないはずです。
実はこのDVWAには、それを教えてしまう **別の脆弱性(Authorisation Bypass)** があります。

---

## 2-5. get_user_data.phpでユーザー名を洗い出す

`enumerate_and_spray.py` を実行(`python <スクリプト名>.py` の部分を `python enumerate_and_spray.py` に):

- `get_user_data.php` は本来admin専用のはずの「全利用者の氏名一覧API」だが、
  Low/Mediumでは誰でも呼べる
- 氏名から命名規則(頭文字+苗字など)でログインIDを推測し、
  少数のパスワードを全員に試す(**Password Spraying**)

---

## 2-6. 結果を確認する

5アカウント中3つ(`admin`, `gordonb`, `pablo`)を発見できます。

残り2つ(`1337`, `smithy`)はニックネーム由来で命名規則から外れるため未発見です。

→ この限界を超える方法は、Part 4のSQL Injectionで扱います
(`users`テーブルを直接ダンプすれば100%正確に取れます)。

---

## 2-7. 実務ではどうするか

- **Burp Suite**(Community Edition)の `Intruder` 機能
- **Hydra** などのCLI総当たりツール
- **username-anarchy** — 氏名からログインID候補を大量生成する専用ツール

いずれも「入力値を差し替えて大量に送り、結果を見比べる」という、
今回のスクリプトと考え方は同じです。

---

# Part 3. Command Injection

---

## 3-1. まずやってみる

1. 左メニューの `Command Injection` を開く
2. IPアドレス欄に `127.0.0.1` と入力して送信 → ping結果が表示される
3. 次に以下を入力してみてください:

```
127.0.0.1 && whoami
```

```
127.0.0.1 ; ls
```

ping結果に加えて、別のコマンドの結果が表示されるはずです。

---

## 3-2. View Sourceで確認

Lowレベルのコードで、ユーザーの入力がどう使われているか確認してください。

チェックポイント:

- 入力値をそのまま `shell_exec()` などに渡していないか?
- `;` や `&&` のような **シェルの特殊文字** を除去・チェックしているか?

---

## 3-3. なぜ効いてしまうのか

- 「ユーザーが入れたIPアドレス」と「実行するコマンド」を
  **単純な文字列連結** で組み立てている
- シェルにとって `;` や `&&` は「コマンドの区切り」を意味する特殊文字
- → 入力の中に紛れ込ませることで、**任意のコマンドを追加実行** できてしまう

**対策のヒント**: 入力値のホワイトリスト検証、シェルを経由しないAPIの利用

---

# Part 4. SQL Injection

---

## 4-1. まずやってみる

1. 左メニューの `SQL Injection` を開く
2. User ID欄に `1` と入力 → 1人分の氏名が表示される
3. 次に以下を入力してみてください:

```
1' OR '1'='1
```

**全ユーザー**の氏名が一度に表示されるはずです。

---

## 4-2. UNION SELECTでユーザー一覧を直接ダンプする

表示されるのは実は「氏名」の2列だけ(`first_name`, `last_name`)。
そこで **UNION SELECT** で好きな列に差し替えます:

```
%' UNION SELECT user, password FROM users#
```

`admin`, `gordonb`, `1337`, `pablo`, `smithy` — **5アカウント全員**の
ログインIDとパスワードハッシュがそのまま出てきます。
Part 2のPassword Spraying(命名規則からの推測)では見つけられなかった
`1337`と`smithy`も、これで100%正確に取れます。

---

## 4-3. スクリプトでハッシュもクラックする

ハッシュのままではログインに使えないので、`sqli_dump.py` で:

1. 上記のUNION SELECTで全アカウントの `user` / `password`(MD5)を取得
2. Stage 1と同じワードリストでMD5を総当たり(オフラインなのでDB越しの
   Brute Forceよりずっと高速)

```sh
docker run --rm \
  --add-host=host.docker.internal:host-gateway \
  -v "$(pwd)/handson/scripts:/scripts" \
  -w /scripts \
  python:3-slim \
  python sqli_dump.py
```

5アカウント全員のパスワードが平文で判明します(`admin`/`smithy`は
同じハッシュ = 同じパスワードを使い回している、という発見つきです)。

---

## 4-4. View Sourceで確認

Lowレベルのコードを見て、SQL文がどう組み立てられているか確認してください。

チェックポイント:

- SQL文を **文字列連結** で作っていないか?
- ユーザー入力をエスケープ・検証する処理はあるか?
- プレースホルダ(`?` やプリペアドステートメント)を使っているか?

---

## 4-5. なぜ効いてしまうのか

実際に組み立てられているSQLはこうです:

```sql
SELECT first_name, last_name FROM users WHERE user_id = '1';
```

入力を `1' OR '1'='1` にすると:

```sql
SELECT first_name, last_name FROM users WHERE user_id = '1' OR '1'='1';
```

`'1'='1'` は常に真なので **全行が条件に一致**。
UNION SELECTでは、この同じ隙間に **別のSELECT文を丸ごと連結** して、
好きな列(`user`, `password`)を割り込ませています。

**対策のヒント**: プレースホルダ(プリペアドステートメント)で「データ」と「SQL構文」を分離する

---

# Part 5. XSS(Cross-Site Scripting)

---

## 5-1. まずやってみる(Reflected XSS)

1. 左メニューの `XSS (Reflected)` を開く
2. 入力欄に以下を入力して送信:

```html
<script>alert('XSS')</script>
```

アラートダイアログが表示されれば成功です。

---

## 5-2. まずやってみる(Stored XSS)

1. 左メニューの `XSS (Stored)` を開く
2. ゲストブックのメッセージ欄に同じく `<script>alert('XSS')</script>` を投稿

Reflectedとの違いに注目してください:
- Reflectedはこのリクエストを送った**自分にだけ**表示される
- Storedはデータベースに保存され、**そのページを見た全員に**表示される
  (=他人にも攻撃が届く、より深刻な脆弱性)

---

## 5-3. View Sourceで確認

Lowレベルのコードで、入力された値がどう画面に出力されているか確認してください。

チェックポイント:

- ユーザーの入力をそのまま `echo` / HTMLに埋め込んでいないか?
- `htmlspecialchars()` のようなエスケープ処理を通しているか?

---

## 5-4. なぜ効いてしまうのか

- ブラウザは受け取ったHTMLの中の `<script>` タグを見つけると **実行してしまう**
- 本来「ただの文字列(データ)」であるべきユーザー入力が、
  エスケープされずに **「実行可能なコード」としてそのまま出力** されている
- → SQL Injectionと同じ構造:「データ」と「命令」の境界が壊れている

**対策のヒント**: 出力時に必ずHTMLエスケープする、Content Security Policy (CSP) の活用

---

# Part 6. 発展課題(早く終わった人向け)

---

## 発展課題:自分で挑戦してみよう

ヒントだけ出します。答えは教えません — View Sourceを読んで、
「なぜ効くのか」を自分の言葉で説明できるようになるまで考えてみてください。

- **CSRF**:ログイン中の別サイトから、本人の意図しないリクエストを送らせられないか?
- **File Upload**:アップロードされるファイルの中身や拡張子は、ちゃんとチェックされているか?
- **File Inclusion**:ページ切り替えに使われているパラメータを操作すると、サーバー内の別のファイルを読み込ませられないか?
- **Insecure CAPTCHA / CSP Bypass**:見た目は対策されていても、裏側の実装に穴はないか?

---

## 困ったときは

- View Sourceの下部にヒント(Solution)が用意されている脆弱性もあります
- それでも詰まったら遠慮なく運営に質問してください

---

# Part 7. まとめ

---

## 今日のまとめ

- Brute Force以外の3つ(Command Injection / SQL Injection / XSS)は、
  **「ユーザーの入力」と「システムが実行する命令」を区別できていない** という共通の構造から生まれていた
- これは特別なバグではなく、**普段のコーディングで誰もが踏みうるミス**
- だからこそ、実装するときに
  「この入力、そのまま信じて使っていないか?」と一呼吸置くことが大切

---

## 次のステップ

- DVWAはMedium / Highレベルでどう対策されているかも見比べてみましょう
- より体系的に学びたい人向け:
  - [OWASP Top 10](https://owasp.org/www-project-top-ten/)
  - [PortSwigger Web Security Academy](https://portswigger.net/web-security)(無料・実践的)
- 今日使った環境は `docker compose down` で停止できます

お疲れ様でした!
