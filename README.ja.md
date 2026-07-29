# DAMN VULNERABLE WEB APPLICATION

Damn Vulnerable Web Application (DVWA) は、意図的に脆弱性を持たせたPHP/MariaDB製のWebアプリケーションです。セキュリティ専門家が合法的な環境でスキルやツールを試せるようにすること、Web開発者がWebアプリケーションのセキュリティ対策プロセスをより深く理解できるようにすること、そして学生と教師が管理された教室環境でWebアプリケーションセキュリティについて学べるようにすることを主な目的としています。

DVWAの狙いは、**さまざまな難易度**で、シンプルで分かりやすいインターフェースを通じて**代表的なWeb脆弱性を実際に体験する**ことです。
なお、このソフトウェアには**ドキュメント化された脆弱性と、ドキュメント化されていない脆弱性の両方**が含まれています。これは意図的なものです。できるだけ多くの問題を自分で見つけてみることをお勧めします。
- - -

## 警告!

Damn Vulnerable Web Applicationは、その名の通り危険なほど脆弱です! **ホスティングサービスの公開用フォルダやインターネットに公開されたサーバーにアップロードしないでください**。侵害されてしまいます。仮想マシン(NATネットワークモードに設定した[VirtualBox](https://www.virtualbox.org/)や[VMware](https://www.vmware.com/)など)を使用することを推奨します。ゲストマシン内であれば、Webサーバーとデータベース用に[XAMPP](https://www.apachefriends.org/)をダウンロードしてインストールできます。

### 免責事項

私たちは、このアプリケーション(DVWA)の使われ方について一切の責任を負いません。アプリケーションの目的は明確にしており、悪意を持って使用されるべきではありません。DVWAを本番のWebサーバーにインストールしないよう、警告を行い対策も講じています。DVWAのインストールによってWebサーバーが侵害された場合、それは私たちの責任ではなく、アップロード・インストールを行った人物の責任です。

- - -

## ライセンス

このファイルはDamn Vulnerable Web Application (DVWA) の一部です。

Damn Vulnerable Web Application (DVWA) はフリーソフトウェアです。フリーソフトウェア財団が公表するGNU General Public Licenseバージョン3、または(あなたの選択により)それ以降のバージョンの条項の下で、再配布や改変を行うことができます。

Damn Vulnerable Web Application (DVWA) は有用であることを願って配布されていますが、**いかなる保証もありません**。商品性や特定目的への適合性についての黙示の保証も含め、一切保証されません。詳細はGNU General Public Licenseを参照してください。

このプログラムとともにGNU General Public Licenseのコピーを受け取っているはずです。受け取っていない場合は<https://www.gnu.org/licenses/>を参照してください。

- - -

## 多言語対応

このファイルは複数の言語で提供されています:

- Arabic: [العربية](README.ar.md)
- Chinese: [简体中文](README.zh.md)
- French: [Français](README.fr.md)
- Japanese: [日本語](README.ja.md)
- Korean: [한국어](README.ko.md)
- Persian: [فارسی](README.fa.md)
- Polish: [Polski](README.pl.md)
- Portuguese: [Português](README.pt.md)
- Spanish: [Español](README.es.md)
- Turkish: [Türkçe](README.tr.md)
- Indonesia: [Indonesia](README.id.md)
- Vietnamese: [Vietnamese](README.vi.md)
- Italian: [Italiano](README.it.md)
- Ukrainian: [Українська](README.uk.md)
- Russian: [Русский](README.ru.md)

翻訳を追加したい場合は、PRを送ってください。ただし、Google翻訳などにそのままかけただけの翻訳は却下されるのでご注意ください。翻訳版は `README.xx.md` という新しいファイル名で追加してください(`xx`は[ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)に基づく2文字の言語コードです)。

- - -

## ダウンロード

DVWAにはさまざまなバージョンが出回っていますが、サポート対象は公式GitHubリポジトリの最新ソースのみです。以下のコマンドでリポジトリをクローンできます:

```sh
git clone https://github.com/digininja/DVWA.git
```

または、[ZIPファイルをダウンロード](https://github.com/digininja/DVWA/archive/master.zip)することもできます。

- - -

## インストール

### 自動インストール 🛠️

**これは公式のDVWAスクリプトではなく、[IamCarron](https://github.com/iamCarron/)氏によって作成されたものです。作成時点で悪意のある処理は含まれていませんでしたが、念のため実行前にスクリプトの内容を確認することを推奨します。バグ報告はこちらではなく[IamCarron](https://github.com/iamCarron/)氏へお願いします。**

Debian系(Kali、Ubuntu、Kubuntu、Linux Mint、Zorin OSなど)向けの自動設定スクリプトです。

**注意: このスクリプトはroot権限が必要で、Debian系システム向けに作られています。必ずrootユーザーとして実行してください。**

#### インストール要件

- **OS:** Debian系システム(Kali、Ubuntu、Kubuntu、Linux Mint、Zorin OS)
- **権限:** rootユーザーとして実行

#### インストール手順

##### ワンライナー

以下は[@IamCarron](https://github.com/IamCarron)氏が作成したインストールスクリプトをダウンロードして自動実行するものです。作者とスクリプトの内容(確認した時点のもの)を信頼しているからこそ掲載していますが、他人のコードを確認せずに実行するのが不安な場合は、手動での手順に従ってダウンロード後に内容を確認してください。

```sh
sudo bash -c "$(curl --fail --show-error --silent --location https://raw.githubusercontent.com/IamCarron/DVWA-Script/main/Install-DVWA.sh)"
```

##### スクリプトを手動で実行する

1. **スクリプトをダウンロード:**

   ```sh
   wget https://raw.githubusercontent.com/IamCarron/DVWA-Script/main/Install-DVWA.sh
   ```

2. **実行権限を付与:**

   ```sh
   chmod +x Install-DVWA.sh
   ```

3. **rootとしてスクリプトを実行:**

   ```sh
   sudo ./Install-DVWA.sh
   ```

### インストール解説動画

- [VirtualBox上のKaliへのDVWAインストール](https://www.youtube.com/watch?v=WkyDxNJkgQ4)
- [XAMPPを使ったWindowsへのDVWAインストール](https://youtu.be/Yzksa_WjnY0)
- [Windows 10へのDamn Vulnerable Web Application (DVWA) のインストール](https://www.youtube.com/watch?v=cak2lQvBRAo)

### Windows + XAMPP

まだWebサーバー環境がない場合、最も簡単なDVWAのインストール方法は[XAMPP](https://www.apachefriends.org/)をダウンロード・インストールすることです。

XAMPPは、Linux、Solaris、Windows、Mac OS X向けの非常に簡単にインストールできるApacheディストリビューションです。Apache Webサーバー、MySQL、PHP、Perl、FTPサーバー、phpMyAdminが含まれています。

この[動画](https://youtu.be/Yzksa_WjnY0)ではWindowsでのインストール手順を解説していますが、他のOSでも概ね同様です。

### Docker

[hoang-himself](https://github.com/hoang-himself)氏と[JGillam](https://github.com/JGillam)氏のおかげで、`master`ブランチへのコミットのたびにDockerイメージがビルドされ、GitHub Container Registryから取得できるようになっています。

提供されているイメージについて詳しくは、[ビルド済みDockerイメージ](https://github.com/digininja/DVWA/pkgs/container/dvwa)を参照してください。

#### はじめに

前提条件: DockerとDocker Compose。

- Docker Desktopを使用している場合、どちらもすでにインストールされているはずです。
- Linuxで Docker Engine を使う場合は、公式の[インストールガイド](https://docs.docker.com/engine/install/#server)に従ってください。

**上記の最新Dockerリリースについてサポートを提供しています。**
Linuxでパッケージマネージャー経由のDockerを使用している場合もおそらく動作しますが、サポートはベストエフォートとなります。

パッケージマネージャー版からアップストリーム版へのアップグレードには、[Ubuntu](https://docs.docker.com/engine/install/ubuntu/#uninstall-old-versions)、[Fedora](https://docs.docker.com/engine/install/fedora/#uninstall-old-versions)などのマニュアルにあるように、古いバージョンのアンインストールが必要です。
Dockerのデータ(コンテナ、イメージ、ボリュームなど)には影響しないはずですが、問題が発生した場合は[Dockerに報告](https://www.docker.com/support)し、その間は検索エンジンで解決策を探してください。

それでは始めましょう:

1. `docker version` と `docker compose version` を実行し、DockerとDocker Composeが正しくインストールされているか確認してください。出力にバージョンが表示されるはずです。

    例:

    ```text
    >>> docker version
    Client:
     [...]
     Version:           23.0.5
     [...]

    Server: Docker Desktop 4.19.0 (106363)
     Engine:
      [...]
      Version:          23.0.5
      [...]

    >>> docker compose version
    Docker Compose version v2.17.3
    ```

    何も表示されない、あるいはコマンドが見つからないというエラーが出る場合は、前提条件に従ってDockerとDocker Composeをセットアップしてください。

2. このリポジトリをクローンまたはダウンロードして展開します([ダウンロード](#ダウンロード)参照)。
3. お好みのターミナルを開き、作業ディレクトリをこのフォルダ(`DVWA`)に変更します。
4. `docker compose up -d` を実行します。

これでDVWAは `http://localhost:4280` でアクセスできるようになります。

**コンテナでDVWAを実行する場合、Webサーバーは通常のポート80ではなくポート4280でリッスンしていることに注意してください。**
この選択の理由については、[別のポートでDVWAを実行したい](#別のポートでdvwaを実行したい)を参照してください。

#### ローカルビルド

ローカルで変更を加えて、そこからプロジェクトをビルドしたい場合は、`compose.yml` を開き、`pull_policy: always` を `pull_policy: build` に変更してください。

`docker compose up -d` を実行すると、レジストリの内容に関わらずローカルからイメージがビルドされます。

参考: [`pull_policy`](https://github.com/compose-spec/compose-spec/blob/master/05-services.md#pull_policy)

#### ローカルファイルを直接使う

ローカルで変更を加えるたびにビルドし直したくない場合:
1. `compose.yml` を開き、以下をコメントアウト解除します:
    ```
        # volumes:
        #   - ./:/var/www/html
    ```
2. `cp config/config.inc.php.dist config/config.inc.php` を実行し、デフォルトの設定ファイルをコピーします。
3. `docker compose up -d` を実行すると、ローカルファイルへの変更がコンテナに反映されるようになります。

### PHPバージョン

このアプリは最新の安定版PHPで開発・テストされているため、基本的にはそちらの使用を推奨します。

PHP 5.xの利用についてはサポートを行いません。

7.3未満のバージョンには既知の問題があり、多くの機能は動作するものの、一部の挙動がおかしくなることがあります。特別な理由がない限り、古いバージョンについてはサポートしません。

### Linuxパッケージ

Debian系のLinuxディストリビューションを使用している場合、以下のパッケージ(または相当するもの)をインストールする必要があります:

- apache2
- libapache2-mod-php
- mariadb-server
- mariadb-client
- php php-mysqli
- php-gd

最新版を確実に取得するため、事前にアップデートしておくことをお勧めします。

```sh
apt update
apt install -y apache2 mariadb-server mariadb-client php php-mysqli php-gd libapache2-mod-php
```

MySQLでも動作しますが、MySQLを正しく動作させるには追加の設定変更が必要になるため、MariaDBを強く推奨します(そのままで動作します)。

### Apacheモジュール

APIラボを使用する場合は、Apacheモジュール `mod_rewrite` を有効にする必要があります。Linuxでは以下を実行してください:

```
a2enmod rewrite
```

その後、以下でApacheを再起動します:

```
apachectl restart
```

### ベンダーファイル

APIモジュールを使用する場合、[Composer](https://getcomposer.org/)を使って一連のベンダーファイルをインストールする必要があります。

まずComposerがインストールされていることを確認してください。後方互換性の問題があるようなので、常に以下から最新版を取得することをお勧めします:

https://getcomposer.org/doc/00-intro.md

サイトの指示に従ってインストールしてください。

次に `vulnerabilities/api` ディレクトリに移動し、以下を実行します:

```
composer.phar install
```

Composerをシステムパスにインストールしていない場合は、フルパスで指定してください。

## 設定

### 設定ファイル

DVWAにはダミーの設定ファイルが同梱されているので、それをコピーして適切な変更を加える必要があります。Linuxの場合、DVWAディレクトリにいる前提で以下のように行います:

`cp config/config.inc.php.dist config/config.inc.php`

Windowsの場合、ファイル拡張子が非表示になっていると少しわかりにくいことがあります。不明な場合は以下のブログ記事で詳しく解説されています:

[Windowsでファイル拡張子を表示する方法](https://www.howtogeek.com/205086/beginner-how-to-make-windows-show-file-extensions/)

### 環境変数による設定

設定ファイルを直接編集する代わりに、多くの設定を環境変数で指定することもできます。DockerやKubernetesでのデプロイでは、新しいDockerイメージを作らずに設定を変更できて便利です。変数の一覧は[config/config.inc.php.dist](config/config.inc.php.dist)ファイルにあります。

デフォルトのセキュリティレベルを「low」にしたい場合、[compose.yml](./compose.yml)ファイルに以下の行を追加するだけです:

```yml
environment:
  - DB_SERVER=db
  - DEFAULT_SECURITY_LEVEL=low
```

### データベースのセットアップ

データベースをセットアップするには、メインメニューの `Setup DVWA` ボタンをクリックし、次に `Create / Reset Database` ボタンをクリックするだけです。これによりデータが投入された状態でデータベースが作成/リセットされます。

データベース作成中にエラーが出る場合は、`./config/config.inc.php` 内のデータベース認証情報が正しいか確認してください。_これは例示用ファイルであるconfig.inc.php.distとは異なります。_

各変数のデフォルト値は以下の通りです:

```php
$_DVWA[ 'db_server'] = '127.0.0.1';
$_DVWA[ 'db_port'] = '3306';
$_DVWA[ 'db_user' ] = 'dvwa';
$_DVWA[ 'db_password' ] = 'p@ssw0rd';
$_DVWA[ 'db_database' ] = 'dvwa';
```

なお、MySQLではなくMariaDB(Kaliではデフォルト)を使用している場合、データベースのrootユーザーは使用できないため、新しいデータベースユーザーを作成する必要があります。rootユーザーとしてデータベースに接続し、以下のコマンドを実行してください:

```mariadb
MariaDB [(none)]> create database dvwa;
Query OK, 1 row affected (0.00 sec)

MariaDB [(none)]> create user dvwa@localhost identified by 'p@ssw0rd';
Query OK, 0 rows affected (0.01 sec)

MariaDB [(none)]> grant all on dvwa.* to dvwa@localhost;
Query OK, 0 rows affected (0.01 sec)

MariaDB [(none)]> flush privileges;
Query OK, 0 rows affected (0.00 sec)
```

### 認証を無効化する

一部のツールは認証とうまく連携できず、DVWAで使用できないことがあります。これを回避するため、認証チェックを無効化する設定オプションがあります。設定ファイルに以下を記述してください:

```php
$_DVWA[ 'disable_authentication' ] = true;
```

また、行いたいテストに応じたセキュリティレベルも設定する必要があります:

```php
$_DVWA[ 'default_security_level' ] = 'low';
```

この状態では、ログインやクッキーの設定なしにすべての機能へアクセスできます。

### フォルダの権限

- `./hackable/uploads/` - Webサービスから書き込み可能である必要があります(File Upload用)。

### PHPの設定

Linuxシステムでは、多くの場合 `/etc/php/x.x/fpm/php.ini` または `/etc/php/x.x/apache2/php.ini` にあります。

- リモートファイルインクルージョン(RFI)を許可する場合:
  - `allow_url_include = on` [[allow_url_include](https://secure.php.net/manual/en/filesystem.configuration.php#ini.allow-url-include)]
  - `allow_url_fopen = on` [[allow_url_fopen](https://secure.php.net/manual/en/filesystem.configuration.php#ini.allow-url-fopen)]

- PHPがすべてのエラーメッセージを表示するようにする場合:
  - `display_errors = on` [[display_errors](https://secure.php.net/manual/en/errorfunc.configuration.php#ini.display-errors)]
  - `display_startup_errors = on` [[display_startup_errors](https://secure.php.net/manual/en/errorfunc.configuration.php#ini.display-startup-errors)]

変更後は必ずphpサービスまたはApacheを再起動してください。

### reCAPTCHA

これは「Insecure CAPTCHA」ラボでのみ必要です。そのラボを使わない場合はこのセクションを読み飛ばして構いません。

<https://www.google.com/recaptcha/admin/create>からAPIキーのペアを生成してください。

生成したキーは `./config/config.inc.php` の以下の項目に設定します:

- `$_DVWA[ 'recaptcha_public_key' ]`
- `$_DVWA[ 'recaptcha_private_key' ]`

### デフォルトの認証情報

**デフォルトユーザー名 = `admin`**

**デフォルトパスワード = `password`**

_...簡単にブルートフォース攻撃できます ;)_

ログインURL: <http://127.0.0.1/login.php>

_注: 別のディレクトリにDVWAをインストールした場合はURLが異なります。_

- - -

## トラブルシューティング

以下はDebian、Ubuntu、KaliなどDebian系ディストリビューションを前提としています。他のディストリビューションを使用している場合も、適宜コマンドを読み替えて進めてください。

文章より動画で見たい方は、[Fixing DVWA Setup Issues](https://youtu.be/C-kig5qrPSA?si=_a4Bop505-1tXb_F)にてよくある問題が解説されています。

### コンテナ

#### ログを確認したい

Docker Desktopを使用している場合、GUIアプリケーションからログにアクセスできます。
バージョンによって細部が異なることがありますが、アクセス方法自体は同じです。

![DVWA composeの概要](./docs/graphics/docker/overview.png)
![DVWAログの表示](docs/graphics/docker/detail.png)

ターミナルからもログにアクセスできます。

1. ターミナルを開き、作業ディレクトリをDVWAに変更します
2. 統合されたログを表示します

    ```sh
    docker compose logs
    ```

   ログを `dvwa.log` などのファイルに出力したい場合:

   ```sh
   docker compose logs > dvwa.log
   ```

#### 別のポートでDVWAを実行したい

デフォルトでポート80を使用しない理由はいくつかあります:

- すでにポート80で何か別のものを動かしているユーザーがいる可能性があるため。
- Podmanのようなrootlessコンテナエンジンを使用している場合、ポート80は特権ポート(< 1024)であるため。追加設定(`net.ipv4.ip_unprivileged_port_start` の設定など)が必要ですが、これは各自で調べる必要があります。

`compose.yml` ファイルのポートバインディングを変更することで、別のポートでDVWAを公開できます。
例えば以下を

```yml
ports:
  - 127.0.0.1:4280:80
```

以下のように変更します

```yml
ports:
  - 127.0.0.1:8806:80
```

これでDVWAは `http://localhost:8806` でアクセスできるようになります。

自分のデバイスだけでなく、ローカルネットワーク上からもアクセスできるようにしたい場合(例えばワークショップ用にテストマシンをセットアップする場合など)は、ポートマッピングから `127.0.0.1:` を削除する(またはLANのIPアドレスに置き換える)ことで、すべてのデバイスからリッスンするようになります。安全のため、デフォルトでは常にローカルループバックデバイスのみでリッスンするようにしておくべきです。何しろこれは、あなたのマシン上で動く「めちゃくちゃ脆弱な」Webアプリケーションなのですから。

#### Docker起動時にDVWAが自動起動する

同梱の[`compose.yml`](./compose.yml)ファイルは、Docker起動時にDVWAとそのデータベースを自動的に実行するようになっています。

これを無効化するには、[`compose.yml`](./compose.yml)ファイル内の `restart: unless-stopped` の行を削除またはコメントアウトしてください。

一時的にこの動作を無効化したい場合は、`docker compose stop` を実行するか、Docker Desktopで `dvwa` を探してStopをクリックしてください。
また、`docker compose down` でコンテナ自体を削除することもできます。

### ログファイル

Linuxシステムでは、デフォルトでApacheが `access.log` と `error.log` という2つのログファイルを生成し、Debian系システムでは通常 `/var/log/apache2/` に置かれます。

エラー報告や問題を提出する際は、これら各ファイルの最後の5行を必ず添付してください。Debian系システムでは以下のように取得できます:

```sh
tail -n 5 /var/log/apache2/access.log /var/log/apache2/error.log
```

### サイトにアクセスしたら404やApache2のデフォルトページが表示された

[動画での解説](https://youtu.be/C-kig5qrPSA?si=wTS3Aj8fycW3Idfr&t=141)

この問題が発生している場合は、ファイルの配置場所を理解する必要があります。デフォルトでは、Apacheのドキュメントルート(Webコンテンツを探し始める場所)は `/var/www/html` です。このディレクトリに `hello.txt` というファイルを置いた場合、`http://localhost/hello.txt` でアクセスできます。

ディレクトリを作成してその中にファイルを置いた場合 - `/var/www/html/mydir/hello.txt` - `http://localhost/mydir/hello.txt` にアクセスする必要があります。

Linuxはデフォルトで大文字小文字を区別するため、上記の例で以下のいずれかにアクセスしようとすると `404 Not Found` になります:

- `http://localhost/MyDir/hello.txt`
- `http://localhost/mydir/Hello.txt`
- `http://localhost/MYDIR/hello.txt`

これがDVWAにどう影響するのでしょうか。多くの人はgitを使ってDVWAを `/var/www/html` にクローンするため、その中に全てのDVWAファイルが入った `/var/www/html/DVWA/` というディレクトリができます。そして `http://localhost/` にアクセスして `404` かApacheのデフォルトのウェルカムページを目にすることになります。ファイルはDVWAディレクトリの中にあるので、`http://localhost/DVWA` にアクセスする必要があります。

もう一つのよくある間違いは `http://localhost/dvwa` にアクセスすることです。これも `404` になります。なぜなら、Linuxのディレクトリマッチングにおいて `dvwa` は `DVWA` とは異なるためです。

つまり、セットアップ後にサイトにアクセスして `404` が出た場合は、ファイルをどこにインストールしたか、ドキュメントルートからの相対位置はどうか、使用したディレクトリ名の大文字小文字はどうかを確認してください。

### サイトにアクセスしたら真っ白な画面が表示された

[動画での解説](https://youtu.be/C-kig5qrPSA?si=wTS3Aj8fycW3Idfr&t=243)

これは通常、ある設定の問題が別の問題を隠してしまっているケースです。デフォルトではPHPはエラーを表示しないため、セットアップ時にエラー表示をオンにし忘れていると、データベースへの接続失敗などの問題が起きてもアプリが読み込まれず、何が問題かを示すメッセージも表示されません。

これを解決するには、[PHPの設定](#phpの設定)で説明した通り `display_errors` と `display_startup_errors` を設定し、Apacheを再起動してください。

### セットアップ実行時の「Access denied」

セットアップスクリプト実行時に以下が表示される場合、設定ファイル内のユーザー名またはパスワードがデータベースに設定されているものと一致していません。[動画での解説](https://youtu.be/C-kig5qrPSA?si=_a4Bop505-1tXb_F&t=973)

```mariadb
Database Error #1045: Access denied for user 'notdvwa'@'localhost' (using password: YES).
```

このエラーは、ユーザー名 `notdvwa` を使用していることを示しています。

以下のエラーは、設定ファイルが誤ったデータベースを指していることを示しています。[動画での解説](https://youtu.be/C-kig5qrPSA?si=_a4Bop505-1tXb_F&t=630)

```mariadb
SQL: Access denied for user 'dvwa'@'localhost' to database 'notdvwa'
```

これは、ユーザー `dvwa` を使ってデータベース `notdvwa` に接続しようとしていることを示しています。

まず、設定ファイルに実際に入力した内容が想定通りかどうかを再確認してください。

想定通りであれば、次にコマンドラインからそのユーザーでログインできるか確認してください。データベースユーザーが `dvwa`、パスワードが `p@ssw0rd` の場合、以下を実行します:

```sh
mysql -u dvwa -pp@ssw0rd -D dvwa
```

_注: `-p` の後にスペースはありません_

以下のように表示されればパスワードは正しいです:

```mariadb
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 14
Server version: 10.3.22-MariaDB-0ubuntu0.19.10.1 Ubuntu 19.10

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [dvwa]>
```

コマンドラインから接続できる場合、設定ファイルの何かが間違っている可能性が高いです。再度確認し、それでも解決しない場合はチケットを立ててください。

以下のように表示される場合、使用しているユーザー名またはパスワードが間違っています。[データベースのセットアップ](#データベースのセットアップ)の手順を繰り返し、一連の作業を通して同じユーザー名とパスワードを使用するようにしてください。

```mariadb
ERROR 1045 (28000): Access denied for user 'dvwa'@'localhost' (using password: YES)
```

以下が表示される場合、ユーザー認証情報自体は正しいものの、そのユーザーがデータベースにアクセスできる権限を持っていません。再度セットアップ手順を実行し、使用しているデータベース名を確認してください。

```mariadb
ERROR 1044 (42000): Access denied for user 'dvwa'@'localhost' to database 'dvwa'
```

最後に考えられるエラーは以下です:

```mariadb
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (2)
```

これは認証の問題ではなく、データベースサーバー自体が起動していないことを示しています。以下で起動してください

```sh
sudo service mysql start
```

### Connection Refused

[動画での解説](https://youtu.be/C-kig5qrPSA?si=_a4Bop505-1tXb_F&t=444)

以下のようなエラー:

```mariadb
Fatal error: Uncaught mysqli_sql_exception: Connection refused in /var/sites/dvwa/non-secure/htdocs/dvwa/includes/dvwaPage.inc.php:535
```

これは、データベースサーバーが起動していないか、設定ファイルのIPアドレスが間違っていることを示しています。

設定ファイルの以下の行を確認し、データベースサーバーがどこにあると想定されているか確認してください:

```php
$_DVWA[ 'db_server' ]   = '127.0.0.1';
```

次にそのサーバーへ行き、実際に起動しているか確認してください。Linuxでは以下で確認できます:

```sh
systemctl status mariadb.service
```

以下のような、`active (running)` と表示されるものを探してください。

```sh
● mariadb.service - MariaDB 10.5.19 database server
     Loaded: loaded (/lib/systemd/system/mariadb.service; enabled; preset: enabled)
     Active: active (running) since Thu 2024-03-14 16:04:25 GMT; 1 week 5 days ago
```

起動していない場合は、以下で起動できます:

```sh
sudo systemctl stop mariadb.service 
```

`sudo` を忘れずに、求められた場合はLinuxユーザーのパスワードを入力してください。

Windowsの場合は、XAMPPコンソールでステータスを確認してください。

### Unknown authentication method

最近のバージョンのMySQLでは、デフォルト設定のままだとPHPがデータベースと通信できなくなります。セットアップスクリプトを実行して以下のメッセージが表示される場合、この設定が原因です。

```mariadb
Database Error #2054: The server requested authentication method unknown to the client.
```

対応方法は2つあります。最も簡単なのはMySQLをアンインストールしてMariaDBをインストールすることです。以下はMariaDBプロジェクトの公式ガイドです:

<https://mariadb.com/resources/blog/how-to-migrate-from-mysql-to-mariadb-on-linux-in-five-steps/>

もしくは、以下の手順に従ってください:

1. rootとして以下のファイルを編集します: `/etc/mysql/mysql.conf.d/mysqld.cnf`
1. `[mysqld]` の行の下に以下を追加します:
  `default-authentication-plugin=mysql_native_password`
1. データベースを再起動します: `sudo service mysql restart`
1. データベースユーザーの認証方式を確認します:

    ```sql
    mysql> select Host,User, plugin from mysql.user where mysql.user.User = 'dvwa';
    +-----------+------------------+-----------------------+
    | Host      | User             | plugin                |
    +-----------+------------------+-----------------------+
    | localhost | dvwa             | caching_sha2_password |
    +-----------+------------------+-----------------------+
    1 rows in set (0.00 sec)
    ```

1. おそらく `caching_sha2_password` と表示されるはずです。その場合は以下のコマンドを実行してください:

    ```sql
    mysql> ALTER USER dvwa@localhost IDENTIFIED WITH mysql_native_password BY 'p@ssw0rd';
    ```

1. 再度確認すると、今度は `mysql_native_password` と表示されるはずです。

    ```sql
    mysql> select Host,User, plugin from mysql.user where mysql.user.User = 'dvwa';
    +-----------+------+-----------------------+
    | Host      | User | plugin                |
    +-----------+------+-----------------------+
    | localhost | dvwa | mysql_native_password |
    +-----------+------+-----------------------+
    1 row in set (0.00 sec)
    ```

以上の作業の後、セットアップ処理は通常通り動作するはずです。

詳しくは以下のページを参照してください: <https://www.php.net/manual/en/mysqli.requirements.php>

### Database Error #2002: No such file or directory

データベースサーバーが起動していません。Debian系ディストリビューションでは以下で起動できます:

```sh
sudo service mysql start
```

### "MySQL server has gone away" と "Packets out of order" エラー

これらのエラーが発生する理由はいくつか考えられますが、最も可能性が高いのは、使用しているデータベースサーバーのバージョンがPHPのバージョンと互換性がないことです。

これは、最新版のMySQLを実行している場合によく見られます。PHPとの相性が良くないためです。ベストな対処法は、MySQLをやめてMariaDBをインストールすることです。これはサポート対象外の組み合わせです。

詳しくは以下を参照してください:

<https://www.ryadel.com/en/fix-mysql-server-gone-away-packets-order-similar-mysql-related-errors/>

### CentOSでデータベースに接続できないのはなぜ?

SELinuxが原因である可能性があります。SELinuxを無効化するか、以下のコマンドでWebサーバーからデータベースへの通信を許可してください:

```sh
setsebool -P httpd_can_network_connect_db 1
```

### MariaDBのDockerコンテナが起動しない

Dockerログに以下のようなエラーが表示される場合、ホストマシンのメモリ不足が原因である可能性が高いです。ホスティング環境で使用している場合は、マシンサイズを上げてメモリを増やし、再度試すのが最善の解決策です。

```
[Note] [Entrypoint]: Entrypoint script for MariaDB Server 1:10.11.15+maria~ubu2204 started.
[Warn] [Entrypoint]: /sys/fs/cgroup///memory.pressure not writable, functionality unavailable to MariaDB
```

`compose.yml` ファイルのvolumesセクションに以下の行を追加する必要がある場合もあります:

```
- /sys/fs/cgroup/memory.pressure:/sys/fs/cgroup/memory.pressure
```

これにより、デフォルト設定ファイルのvolumesセクションは以下のようになります:

```
     volumes:
       - dvwa:/var/lib/mysql
       - /sys/fs/cgroup/memory.pressure:/sys/fs/cgroup/memory.pressure
```

これがなぜ有効なのかについては、[このissue](https://github.com/MariaDB/mariadb-docker/issues/626)を参照してください。

### その他

最新のトラブルシューティング情報については、gitリポジトリのオープン・クローズ済みチケットを両方お読みください:

<https://github.com/digininja/DVWA/issues>

チケットを提出する前に、リリース版ではなく、masterブランチの最新コードを実行していることを確認してください。

チケットを提出する際は、少なくとも以下の情報を含めてください:

- OS
- エラー発生直後のWebサーバーエラーログの最後の5行
- データベース認証の問題であれば、上記の手順を実行し各ステップのスクリーンショットを撮ってください。それらに加えて、設定ファイルのデータベースユーザーとパスワードが表示されている部分のスクリーンショットも提出してください。
- 何が起きているか、何を期待していたか、修正のために何を試したかについての詳しい説明。「ログインが壊れている」だけでは問題を理解し解決の手助けをすることができません。

- - -

## チュートリアル

いくつかの脆弱性を実際に検出し、悪用する方法を紹介するチュートリアル動画をいくつか用意する予定です。これまでに作成したものは以下の通りです:

[Reflected XSSの発見と悪用](https://youtu.be/V4MATqtdxss)

- - -

## SQLite3 SQLインジェクション

_こちらのサポートは限定的です。issueを立てる前に、自分でデバッグ作業を行う準備ができていることを確認してください。単に「動かない」とだけ書かれても対応できません。_

デフォルトでは、SQLiとBlind SQLiはサイトが使用するMariaDB/MySQLサーバーに対して行われますが、代わりにSQLite3に対してテストするように切り替えることも可能です。

ここではPHPでSQLite3を動作させる方法までは解説しませんが、`php-sqlite3` パッケージをインストールして有効化するだけの簡単な作業のはずです。

切り替えるには、設定ファイルを編集して以下の行を追加または変更してください:

```php
$_DVWA["SQLI_DB"] = "sqlite";
$_DVWA["SQLITE_DB"] = "sqli.db";
```

デフォルトでは `database/sqli.db` ファイルが使用されます。おかしくなってしまった場合は、`database/sqli.db.dist` を上書きコピーしてください。

課題の内容自体はMariaDBの場合と全く同じで、SQLite3に対して実行されるだけです。

- - -

👨‍💻 コントリビューター
-----

このプロジェクトへの貢献と継続的な更新に感謝します。:heart:

アイデアや改善案がある方、単に協力したいという方も、ぜひプロジェクトへの参加・貢献をお待ちしています。お気軽にPRを送ってください。

<p align="center">
<a href="https://github.com/digininja/DVWA/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=digininja/DVWA&max=500">
</a>
</p>

- - -

## 脆弱性の報告について

端的に言うと、やめてください!

1年に1回程度、このアプリで見つけた脆弱性についての報告が送られてきます。中には、有料のペネトレーションテストの報告書よりもよく書かれたものもありますが、単に「ヘッダーが足りない、金を払え」といったものもあります。

2023年には、ある人物がこの脆弱性の一つに対してCVEを申請するという事態にまで発展し、[CVE-2023-39848](https://nvd.nist.gov/vuln/detail/CVE-2023-39848)が発行されました。この件では大きな笑いが起き、修正のために時間が無駄になりました。

このアプリには意図的に脆弱性が仕込まれています。ほとんどはレッスンとして取り組むためによく文書化されたものですが、中には自分で見つけるための「隠された」ものもあります。隠された追加要素を見つけるスキルを本当に披露したいのであれば、ブログ記事や動画を作成してください。あなたがどうやって見つけたのかに興味を持つ人がきっといるはずです。リンクを送ってもらえれば、参考資料として掲載することもあります。

## リンク

プロジェクトホーム: <https://github.com/digininja/DVWA>

_Created by the DVWA team_
