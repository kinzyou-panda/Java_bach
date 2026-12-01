# バッチ処理研修 テンプレート

Java でバッチ処理を作る研修で使うプロジェクトです。
研修では、`src/main/java` に Java ファイルを自分で作りながら進めていきます。

## 前提環境

- WSL（Ubuntu など）
- Java 21
- PostgreSQL（DB 接続の回で使用）
- Mailpit（エラー通知メールの回で使用）

Maven は、プロジェクトに入っている Maven Wrapper（`./mvnw`）を使います。別途インストールする必要はありません。

## はじめに

WSL のホームディレクトリなど、Linux 側のフォルダに clone してください。
（`/mnt/c/...` のような Windows 側のフォルダに clone すると、`./mvnw` が動かないことがあります）

```sh
git clone <このリポジトリのURL>
cd batch_basic
```

研修で使うライブラリをダウンロードします。

```sh
./mvnw dependency:resolve
```

初回は Maven 本体のダウンロードも行うため、少し時間がかかります。

## フォルダ構成

```
batch_basic/
├── pom.xml                 … 使用するライブラリやビルドの設定
├── mvnw / mvnw.cmd         … Maven Wrapper（Maven を実行するスクリプト）
└── src/main/
    ├── java/
    │   └── App.java        … 最初のサンプル。研修で作るファイルもここに置きます
    └── resources/
        ├── application.properties … DB の接続情報
        └── logback.xml            … ログの出力設定
```

## 研修で使うライブラリ

`pom.xml` に設定済みです。

| 用途 | ライブラリ |
|---|---|
| ログ出力 | SLF4J + Logback |
| メール送信 | Jakarta Mail |
| API 通信 / JSON 処理 | Jackson |
| DB 接続 | PostgreSQL JDBC Driver |

## 設定ファイル

### application.properties

DB の接続情報です。研修環境の PostgreSQL に合わせてあります。自分の環境が違う場合は書き換えてください。

```properties
db.url=jdbc:postgresql://localhost:5432/student
db.username=postgres
db.password=postgres
```

### logback.xml

ログの出力先を設定しています。

- ファイル出力：`logs/batch.log`（日付ごとに切り替わり、30 日分を保存）
- メール出力：ERROR のログが出ると、Mailpit（`localhost:1025`）にメールを送信

`logs/` フォルダはログ出力時に自動で作られます。Git の管理対象外です。

## jar ファイルを作る

`BatchCronSample.java` を作った後に行います。
（それより前に実行すると、`BatchCronSample` クラスがないためエラーになります）

```sh
./mvnw package
```

`target/batch-java.jar` が作られます。依存ライブラリもすべて含まれているので、次のコマンドだけで実行できます。

```sh
java -jar target/batch-java.jar
```

## うまく動かないとき

### `./mvnw` で `permission denied` と出る

実行権限を付けてください。

```sh
chmod +x mvnw
```

### `./mvnw` で `/bin/sh^M: bad interpreter` と出る

ファイルの改行コードが Windows 形式（CRLF）になっています。Windows 側のフォルダに clone したり、Windows のエディタで `mvnw` を保存したりすると起こります。WSL の Linux 側のフォルダに clone し直してください。
