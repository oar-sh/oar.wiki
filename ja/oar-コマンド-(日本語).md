<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-oar-command) · [Deutsch](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29) · **日本語** · [简体中文](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

`oar` は、リレーを動かすマシンのコマンドラインです。設定ファイルを書き込み、リレーを起動・停止し、ブラウザーで開くアドレスを表示し、ログイン時に起動するサービスをインストールし、[OAR を更新](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)し、インストールを確認し、またインストールを削除します。このコマンドは、起動元のインストールに対して、それを実行したマシン上で動作します。別のマシンのリレーとは通信しません。

何も付けずに `oar` を実行するとメニューが、`oar help` を実行すると使い方のテキストが表示されます。OAR のインストール方法は[インストール](https://github.com/oar-sh/oar/wiki/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)に、初めての起動は[初回起動](https://github.com/oar-sh/oar/wiki/%E5%88%9D%E5%9B%9E%E8%B5%B7%E5%8B%95-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)にあります。

<a id="commands"></a>

## コマンド一覧

| コマンド | 動作 |
|---|---|
| [`oar`](#menu) | ターミナルではメニューを、それ以外では状態と使い方のテキストを表示します |
| [`oar setup`](#setup) | アクセス（このマシンのみか LAN か）とポートを設定ファイルに書き込み、リレートークンを作ります。Windows では自動起動のモードも書き込みます |
| [`oar start`](#start) | リレーをバックグラウンドで起動します。<kbd>0.9.46 で追加</kbd> `--force` を付けると、動いている古いリレーの横でも起動します |
| [`oar stop`](#stop) | 実行中のターンがなくなったらリレーを停止します |
| [`oar restart`](#restart) | 実行中のリレーを再起動します。停止中のリレーは起動します |
| [`oar status`](#status) | リレーが動いているかと、<kbd>0.9.46 で追加</kbd> この `oar` のバージョンと並べてリレーのバージョンを表示します。終了コードは 0、3、4 のいずれかです |
| [`oar url`](#url) | リレーのアドレスを表示し、スマートフォンで使える場合は QR コードも表示します。`--sign-in` は 1 回限りのサインインリンクを表示します |
| [`oar agent-token`](#agent-token) | <kbd>0.9.27 で追加</kbd> リレーホスト上のスクリプト用にエージェントトークンを表示します |
| [`oar update`](#update) | 最新のリリース、または指定したリリースをインストールし、リレーを再起動します |
| [`oar build-native`](#build-native) | <kbd>0.9.23 で追加</kbd> ビルド済みのものが同梱されていない環境で SQLite バインディングをビルドします：Termux、32 ビット ARM、FreeBSD |
| [`oar sdk`](#sdk) | <kbd>0.9.24 で追加</kbd> リレーがオンデマンドでダウンロードするエージェント SDK を表示するか、リレーなしで 1 つをインストールします |
| [`oar service`](#service) | ログイン時に起動するサービスのインストール、削除、状態の表示を行います |
| [`oar autostart`](#autostart) | <kbd>0.9.15 で追加</kbd> リレーが自動で起動する方法（サインイン時、起動時、オフ）を切り替えます |
| [`oar uninstall`](#uninstall) | <kbd>0.9.15 で追加</kbd> 自動起動のエントリとパッケージを削除します。`--purge` を付けない限り、データは残ります |
| [`oar doctor`](#doctor) | インストール、設定ファイル、見つかったプロバイダーの CLI を表示します |
| [`oar backup`](#backup) | <kbd>0.9.20 で追加</kbd> リレーの動作中でも、データベースをバックアップのフォルダーにコピーします |
| [`oar help`](#help) | 使い方のテキストを表示します |
| [`oar version`](#help) | バージョンを表示します |

ほとんどのメッセージは `[oar]` で始まります。エラーは標準エラー出力に、通常の出力は標準出力に書き出されます。

<a id="version-check"></a>

## バージョンの確認 <kbd>0.9.46 で追加</kbd>

`oar` は各コマンドの前に、自分とリレーを比べます。動いているリレーのバージョンとスキーマと比べ、応答するリレーがなければ、データベースに記録されたスキーマのバージョンを、変更せずに読んで比べます。

- リレーまたはデータベースのスキーマより**古い** `oar` は、`start`、`restart`、`update`、`backup`、`setup`、`service`、`autostart`、`uninstall`、`build-native`、`sdk` を拒否します。終了コード 78 と `CLI_VERSION_MISMATCH` で終了し、両方のバージョンとこの `oar` のパスを示します。回避する方法はありません。リレーに付属していた `oar` を使うか、これをそれ自身の Node.js の npm で入れ直してください（`npm install -g @oar-sh/oar`。チェックアウトでは `git pull`）。[このマシンにある別の oar](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#another-oar) を参照してください。
- 動いているリレーより**新しい** `oar` が拒否するのは `start` だけです。横で 2 つ目のリレーを動かすことになるからです（`--force` を付けると起動します）。`restart` と `update` は進みます。これらがリレーを新しいバージョンにする方法だからです。停止しているリレーで、データベースのほうが古い場合は、`start` はいつもどおり動き、リレーがデータベースを移行します。
- 応答しないままロックを保持していて、プロセスが生きている古い OAR のリレーは、動いている古いリレーとして扱われます。`start`（`--force` 付きでも）、`restart`、`update` は終了コード 78 と `CLI_VERSION_MISMATCH` で拒否し、そのプロセスとロックファイルを示し、ロックには手を付けません。そのリレーは、それを起動した `oar` で停止してください。プロセスがリレーでなければ、ロックファイルを削除します。
- それ以外の不一致や、それ以外のコマンド（`status`、`stop`、`url`、`agent-token`、`doctor`、`help`、`--version`、メニュー）では、警告を 1 行表示して続行します。メニューは、各項目を選んだときに確認します。

0.9.45 以前の `oar` は確認しません。

<a id="parsing"></a>

## コマンドラインの解釈

- コマンドは、オプションではない最初の単語です。オプションはコマンドの前に置いてもかまいません。`oar --port 3400 setup` は `oar setup --port 3400` と同じです。
- `--port`、`--migrate-from`、`--to`、`--autostart`、<kbd>0.9.20 で追加</kbd> `--reason` は値を取ります。値は次の単語として、または `--port=3400` の形で指定します。値がないと、`oar` は `--port needs a value.` と表示して終了コード 2 で終了します。`oar update --to` では、スペースで区切る形を使ってください。そのコマンドの注意書きを参照してください。
- `--` より前にある `--help` または `-h` は、その行にほかに何があっても使い方のテキストを表示し、終了コード 0 で終了します。
- `--setup`、`--start`、`--stop`、`--status` は、ほかにコマンドが指定されていないときにコマンドを指定します。`oar --setup --start` は `oar setup --start` と同じです。
- コマンドなしの `--version` または `-v` は、バージョンを表示します。<kbd>0.9.28 で追加</kbd> コマンドなしの `--migrate-from` は `--migrate-from needs a command.` と表示します（これは `oar setup` のオプションです）。コマンドなしの `--` の部分、`--install-extension`、`--no-install-extension` には、削除された [`oar copilot`](#copilot) の行が表示されます。
- 各コマンドは、そのコマンド自身のオプションだけを受け付けます。それ以外の場合は、次のいずれかのメッセージ（標準エラー出力）の後に使い方のテキストを表示し、終了コード 2 で終了します。

```text
[oar] Unknown command: restore
[oar] Unknown option: --verbose
[oar] Unknown option for oar start: --port
[oar] Unexpected argument: extra
[oar] --lan needs a command.
[oar] oar start takes no "--" part.
```

`--` の部分を受け付けるコマンドはありません。

<a id="menu"></a>

## メニュー：`oar`

ターミナルでは、`oar` はバージョン、リレーが動いているかどうか、URL（トークンなし）、ポート、アクセス、サービスの状態、警告があればその警告を表示し、続いて次の項目を表示します。

| キー | 項目 | 実行するコマンド |
|---|---|---|
| `1` | Start（起動） | `oar start` |
| `2` | Stop（停止） | `oar stop` |
| `3` | Restart（再起動） | `oar restart` |
| `4` | Show URL and QR code（URL と QR コードを表示） | `oar url` |
| `5` | Settings（設定） | `oar setup`（質問あり） |
| `6` | Install or remove the service（サービスをインストールまたは削除） | サービスがインストールされていなければ `oar service install`。インストールされていれば、`Remove the service? [y/N]` の後に `oar service remove`。サービスを使えない環境では `oar service status` |
| `7` | Update（更新） | `oar update`。更新に成功するとメニューは閉じます。メニュー自身のファイルが置き換えられるためです |
| `8` | Doctor（診断） | `oar doctor` |
| `q` | Quit（終了） | |

矢印キー（または `j` と `k`）で移動して Enter を押すか、数字または `q` を押します。<kbd>0.9.28 で追加</kbd> 最後の項目より大きい数字を押しても何も起きません。項目の実行後は、任意のキーでメニューに戻ります。質問中に Ctrl+C を押すとメニューに戻り、メニューで押すと終了コード 130 で `oar` が終了します。環境変数 `NO_COLOR` を設定すると、色が付かなくなります。1 文字ずつキーを読み取れないターミナルでは、同じ一覧が `Choose (1-8, q):` というプロンプトとともに表示されます。0.9.28 より前は、メニューに 9 番目の項目 **Copilot session**（Copilot セッション、`oar copilot`）がありました。

標準入力または標準出力がターミナルでない場合、`oar` は [`oar status`](#status) と同じ内容、空行、使い方のテキストを表示し、状態にかかわらず終了コード 0 で終了します。

<a id="setup"></a>

## `oar setup`

```bash
oar setup [--port <port>] [--lan | --local] [--new-token] [--autostart signin|boot|off] [--defaults] [--start] [--migrate-from <dir>]
```

OAR の状態フォルダーに `config.json` を書き込みます（[`oar` がファイルを置く場所](#files)を参照。キーは [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) にあります）。インストール後と、ポート、アクセス、トークンを変えたいときに実行します。既存の設定ファイルでは、このコマンドが扱わない設定はそのまま残ります。

ターミナルで実行し、`--port`、`--lan`、`--local`、`--new-token`、`--autostart`、`--defaults` のどれも指定しなかった場合は、3 つの質問をし、現在の値を角かっこ内に表示します。Enter を押すと、その値のままになります。<kbd>0.9.15 で追加</kbd> Windows では、4 つ目の質問でリレーの起動方法を尋ねます。既定値は現在有効なモードです。起動タスクを読み取れないときは、この質問は省かれます。[初回起動](https://github.com/oar-sh/oar/wiki/%E5%88%9D%E5%9B%9E%E8%B5%B7%E5%8B%95-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)で、これらの質問を順に説明しています。

```text
New relay token? The current one stops working. [y/N]
Access: 1 = this machine only, 2 = LAN (other devices on your network) [1]:
Port [3333]:
Autostart: 1 = at sign-in, 2 = at boot, before anyone signs in (one administrator prompt), 3 = off [3]:
```

| オプション | 値 | 既定値 | 効果 |
|---|---|---|---|
| `--port` | 数字、1〜65535 | 設定ファイルのポート。新しい設定ファイルでは、3333 から順に探して最初に見つかった空きポート（20 個試して見つからなければ 3333） | 質問せずにポートを設定します。ほかのものが使っているポートは拒否されます |
| `--lan` | なし | 設定ファイルのアクセス | ネットワーク上のほかのデバイスからのアクセスを許可します（`localhostOnly: false`）。`--local` とは併用できません |
| `--local` | なし | 設定ファイルのアクセス。新しい設定ファイルでは *this machine only*（このマシンのみ） | このマシンからのアクセスだけを許可します |
| `--new-token` | なし | トークンを維持。新しいインストールにはランダムなトークン | 新しいリレートークンを作ります。<kbd>0.9.27 で追加</kbd> 入力と出力にターミナルが必要で、`Type NEW to make a new relay token (the current one stops working):` と尋ねます。`NEW` 以外を入力すると何も変わりません（終了コード 1）。古いトークンは使えなくなりますが、サインイン中のブラウザーはサインインしたままで、エージェントも動作を続けます |
| `--autostart` | `signin`、`boot`、`off` | 現在有効なモード | <kbd>0.9.15 で追加</kbd> [`oar autostart`](#autostart) と同じように、質問せずに自動起動を切り替えます。Windows ではサインイン時のエントリまたは起動タスク（管理者確認が 1 回）、Linux ではサービスです。グローバルインストールのみ：git チェックアウトでは拒否され、何も書き込まれません |
| `--defaults` | なし | オフ | ターミナルでも何も質問せず、実行中のリレーを確認なしで再起動します |
| `--start` | なし | オフ | グローバルインストールのみ（インストーラーが使います）。systemd のユーザーセッションがある場合はサービスのユニットも書き込み、その後リレーを起動します。サービスがあれば、サービス経由で起動します。git チェックアウトでは無視されます |
| `--migrate-from` | フォルダー | なし | プロジェクトの名前が変わる前の git チェックアウトの状態（`<folder>/server`）を、OAR の状態フォルダーにコピーします。コピー元は変更されません。コピー元からまだリレーが動いていると、コピーできません。グローバルインストールのみ。フォルダーを指定するたびに実行されます。すでに移行済みでデータベースが残っているフォルダーでは、`<state folder> is already migrated from <folder>; nothing to do.` と表示するだけです。移行するものがないフォルダーはエラーになります（`Nothing to migrate from <folder>: <reason>.`）。データベースにすでに会話がある状態フォルダーでは拒否され、何も上書きされません。[ファイルとフォルダー](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#migrate)を参照してください |

ポートが空いているとは、そのポートで何も応答せず、このマシンでバインドできることです。このインストール自身の実行中のリレーのポートは、空きとして扱われます。WSL では、Windows が使っているポートも拒否されます。新しい設定ファイルでポート 3333 が使われている場合、setup は `Port 3333 is in use — using <port>.` と表示します。グローバルインストールでは、オプションを指定しなくても、以前の管理対象の設定フォルダーから状態を 1 回だけ引き継ぎます。

実行する処理：

1. 古い状態を移行します（グローバルインストール）。以前の管理対象の設定フォルダーは 1 回だけ自動で移行し、`--migrate-from` を指定した場合はそのフォルダーを移行します。`[oar] Migrated <folder or "earlier relay state"> into <state folder> (<n> items, sources untouched; receipt in backups/MIGRATION.md).`
2. `config.json` を書き込み（Windows 以外ではパーミッション 600）、`[oar] Wrote <path>` と表示します。新しい設定ファイルには、`port`、`localhostOnly`、`pollIntervalMs`（3000）、`processingTimeoutMs`（600000）、`conversationSessionMode`（`isolated`）が入ります。<kbd>0.9.27 で追加</kbd> トークンは入りません。setup はリレートークンのハッシュをデータフォルダーの `relay-secrets.json` に保存し、以前のバージョンの `authToken` を設定ファイルから取り除きます。
3. <kbd>0.9.15 で追加</kbd> `--autostart` または質問の答えに従って、自動起動を切り替えます（グローバルインストール）。そのモードで [`oar autostart`](#autostart) を実行し、その出力を表示します。
4. リレーが動いていて、トークン、ポート、アクセスのいずれかが変わった場合は、リレーを再起動し、新しい設定で応答するまで待ちます。ターミナルでは `The relay is running. Restart it now to apply the change? [Y/n]` と尋ね、no と答えると `The running relay keeps its earlier settings until it restarts: oar restart` と表示します。ターミナルがない場合は、確認なしで再起動します。
5. リレーの URL を表示し、スマートフォンがそのアドレスに到達できる場合（LAN アクセスで、WSL 内部ではないネットワークアドレスがある場合）は QR コードも表示します。<kbd>0.9.27 で追加</kbd> 作ったばかりのトークンは 1 回だけそのアドレスに入り、続けて専用の行に `Relay token (shown once, keep it in your password manager): <token>` と表示されます。出力先がターミナルでない場合、setup はトークンを表示せず、`A new relay token was made and stored as a hash; it is not printed without a terminal. To get one you can see, run in a terminal on this host: oar setup --new-token` と表示します。自動起動の手順がうまくいかなかった場合は、その後に `The config is written; the autostart step did not go through (see above).` と表示し、終了コード 1 で終了します。
6. リレーが動いていない場合は、起動方法を示します。`oar start`（サービスがなければ `oar service install` のヒント付き）、git チェックアウトでは `npm start` です。

| 終了コード | 条件 |
|---|---|
| 0 | 設定ファイルを書き込み、求められた再起動または起動も成功した |
| 1 | ポートが使われている、リレーが再起動または起動しなかった、移行が拒否されたか失敗した（コピー元から、または状態フォルダー上でリレーが動いている、データベースにすでに会話がある、指定したフォルダーに移行するものがない）、自動起動の手順がうまくいかなかった、git チェックアウトで `--autostart` を指定した |
| 2 | `--port` が 1〜65535 の数値でない（`--port expects a number from 1 to 65535.`）、`--autostart` が `signin`、`boot`、`off` のいずれでもない（`--autostart expects signin, boot or off.`）、または `--lan` と `--local` の両方を指定した |
| 130 | 質問中に Ctrl+C を押した |

<a id="start"></a>

## `oar start`

```bash
oar start [--force]
```

リレーをバックグラウンドで起動し、リレーの URL を表示します（<kbd>0.9.27 で追加</kbd> トークンなし、QR コードなし）。<kbd>0.9.46 で追加</kbd> 動いている古いリレーがあると、終了コード 78 で拒否します。代わりにそのリレーをこの `oar` で再起動するか、`--force` を付けてそれでも起動します（[バージョンの確認](#version-check)を参照）。設定ファイルが必要で、ない場合は `No config yet — run: oar setup` と表示します。専用のサービスがない git チェックアウトでは拒否されます（`This is a git checkout — start the relay with: npm start, or run it as a service: node bin/oar.js service install`）。どちらも終了コード 1 です。<kbd>0.9.20 で追加</kbd> サービスがインストールされているチェックアウトでは、`node bin/oar.js start` がそのサービスを起動します（[`oar service`](#service-linux)）。

- すでに応答しているリレーには何もしません：`The relay is already running. It keeps the version and settings it started with until you restart it: oar restart`。
- `oar setup` より前の設定でリレーが動いている場合、`oar start` はそのことを伝え、`oar restart` を案内します。
- systemd のユーザーサービスがインストールされている場合（Linux）は、サービスを有効にして起動します。それ以外の場合は、ターミナルを閉じても動き続けるバックグラウンドプロセスとしてリレーを起動し、ログフォルダーに `server.log` と `server-err.log` を書き込みます。マシンの再起動後は、もう一度 `oar start` を実行するか、[ログイン時の起動](#service)を設定してください。
- リレーが応答するまで最大 20 秒待ちます。起動したプロセスが終了した場合は、早めに待つのをやめます。その場合は `The relay did not come up — see <log folder>/server-err.log` と表示します（サービス経由の場合は `see journalctl --user -u oar`）。<kbd>0.9.14 で追加</kbd> 稼働中のリレーがロックを保持している場合は、2 行目でロックを示し、対処方法を伝えます：`The lock <path> is held by relay process <pid> (started <time>): oar stop, or end process <pid>.`。ロックに記録されたプロセスがリレーかどうか判別できない場合は、`The lock <path> names process <pid>, which cannot be told to be a relay: if no relay is running, end process <pid> or delete the lock.` と表示します。
- <kbd>0.9.14 で追加</kbd> これまで使っていたデータベースをまだ移行中のリレー（0.9.14 への更新後の最初の起動）は、失敗とは見なされません。`oar start` は `The relay (process <pid>) is bringing over the database it ran on until now (…) and is still running; it answers once that is done.` と表示し、そのログを示します。<kbd>0.9.20 で追加</kbd> 新しいバージョンのマイグレーションの前にリレーがデータベースをバックアップしている間（`is backing up its database … before this version's migrations`）や、コピーを書き込んでいる [`oar backup`](#backup) を待っている間も同じです。
- まだ起動中のリレーのロックは、最大 5 秒待ちます。以前のバージョンのロックで、そのリレーが応答しないものは削除されます（`Removing a leftover relay lock`）。<kbd>0.9.14 で追加</kbd> このバージョンが書いたロックはリレーに任せます。古くなったロックは、リレー自身が判断します（[データフォルダーごとに 1 つのリレー](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#lock)を参照）。
- ほかのプログラムがポートを使っている場合、または別のトークンのリレーの場合は、`Port <port> is in use by another program, or by a relay with another token.` と表示し、`oar setup --port <port>` で別のポートを選ぶようヒントを出します。
- WSL では、Windows がポートを使っていると警告します（[WSL](#wsl)）。

終了コード 0 は、リレーが動いているか、まだデータベースを移行中の場合です。終了コード 1 は、設定ファイルがない、git チェックアウトである、ポートが使われている、またはリレーが起動しなかった場合です。

<a id="stop"></a>

## `oar stop`

```bash
oar stop [--now] [--yes]
```

設定ファイルが必要です（ない場合は終了コード 1）。

- リレー自身のインターフェースを通じて停止を依頼します。リレーは、実行中のターンがなくなると停止します。ターンが実行中の場合は、`Waiting for the relay's running turns to finish …` と表示されます。`oar stop` は最大 30 秒待ち、`The relay is stopped.` または `The relay is still busy; it stops by itself when its running turns finish (at once: oar stop --now).` と表示します。どちらも終了コード 0 です。
- <kbd>0.9.20 で追加</kbd> systemd のサービスの下でも同じです。ユニットは有効のままで、`The service stays enabled: it starts again at the next boot, or with: oar start` という行が加わります。0.9.20 より前は、サービスはすぐに停止していました。
- `--now` は待ちません。サービスの下では `systemctl --user stop oar` を実行して実行中のターンを終了させ、`The relay service is stopped. It starts again at the next boot (without lingering: at the next login); to take it out: oar service remove` と表示します。サービスがない場合は、すぐに停止するようリレーに依頼します。サービスの下で応答しないリレーも、同じように `systemctl` で停止します。
- <kbd>0.9.27 で追加</kbd> `--now` は、ターミナルではまず `Stop the relay now? Running turns are cut off. [y/N]` と尋ねます。ターミナルがない場合は `--yes` が必要で、ないと `No terminal to ask on. To go ahead without the question, run: oar stop --now --yes` と表示します（終了コード 1）。これはうっかりミスを防ぐためのもので、保護ではありません。
- <kbd>0.9.27 で追加</kbd> サービスがない場合、`oar` は自分の[エージェントトークン](#agent-token)を使い、ループバックで直接リレーに依頼します。以前のバージョンのリレーや、プロキシを通る呼び出しは `The relay refused: stopping it is for you to do in the web UI (︙ → Restart web relay), since the oar command holds an agent token, not the relay token.` と応答します。
- リレーが動いていない場合：`The relay is not running.`、終了コード 0。
- ほかのものがポートを使っている場合：`Port <port> is in use by another program, or by a relay with another token.`、終了コード 1。ロックファイルにこのインストールの稼働中のプロセスが記録されていれば、2 行目でそのプロセス ID を示し、その Web UI の [**︙ → Restart web relay**](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#restart)（︙ → Web リレーを再起動）で再起動するか、そのプロセスを終了するよう伝えます。
- `The relay did not accept the stop request.`、または `systemctl` の失敗：終了コード 1。

Windows の場合と、サービスがインストールされていても動いていない場合は、リレー自身のインターフェースを通じて停止します。そこでの `--now` は、待たないようリレーに依頼します。停止が実行中のターンに与える影響は、[リレーの再起動](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#restart)を参照してください。

<a id="restart"></a>

## `oar restart`

```bash
oar restart [--now] [--yes]
```

実行中のリレーを再起動して、新しいバージョンを読み込ませ、設定ファイルを読み直させてから、リレーの URL を表示します。停止中のリレーは、[`oar start`](#start) と同じように起動します。設定ファイルが必要です。

- <kbd>0.9.20 で追加</kbd> systemd のサービスが動いている場合も、リレーに依頼し、リレーは実行中のターンを待ちます。その後、再起動を systemd に引き渡し、systemd がディスク上のコードでサービス全体を新しく起動します。0.9.20 より前は、systemd がすぐに再起動し、実行中のターンは終了していました。
- `--now` は待ちません。サービスの下では、ユニットの再起動のバックオフをクリアしてから `systemctl --user restart oar` を実行し、実行中のターンは終了します（[リレーの再起動](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#restart)）。サービスがない場合は、**Restart now**（今すぐ再起動）と同じように、リレーがすぐに再起動します。サービスの下で応答しない、または拒否するリレーも、同じように `systemctl` で再起動します。<kbd>0.9.27 で追加</kbd> `oar stop --now` と同じく、ターミナルでは `Restart the relay now? Running turns are cut off. [y/N]` と尋ね、ターミナルがない場合は `--yes` が必要です。
- リレーには再起動を依頼し、リレーは実行中のターンを待ちます。コマンドは、リレーが設定ファイルのポートで設定ファイルのトークンを使って応答するまで最大 60 秒待ち、`The relay restarted.` と表示します。ターンがまだ実行中の場合は `The relay is still busy; it restarts by itself when its running turns finish.` と表示し、終了コード 0 で終了します。<kbd>0.9.13 で追加</kbd> 再起動は **🌄 Restart web relay** と同じようにキューに入ります。ブラウザーにはそのバナーが表示され、**Ask after a queued relay restart has waited**（キューに入れたリレー再起動の待機後に確認する）の時間が過ぎると、今すぐ再起動するか、待ち続けるか、取り消すかをブラウザーで尋ねます（[再起動の待機](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#queued)）。
- 終了コード 1 と `The relay came back on its earlier port and token: it was started with fixed ones (on its command line). Stop it, then run: oar start`：コマンドラインでポートとトークンを指定して起動したリレー（たとえば以前のバージョンの [`oar copilot`](#copilot) で起動したもの）は、それを維持します。
- 終了コード 1 と `The relay did not accept the restart request. Restart it from the web UI (︙ → Restart web relay).`（[Restart web relay](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#restart)）、`systemctl --user restart oar failed`、または `The relay did not come back — see <log folder>/server-err.log`（サービス経由の場合は `see journalctl --user -u oar`）。
- ほかのものがポートを使っている場合：[`oar stop`](#stop) と同じメッセージ、終了コード 1。

<a id="status"></a>

## `oar status`

```bash
oar status
```

リレーの状態を表示し、スクリプトで判定できる終了コードで終了します。<kbd>0.9.46 で追加</kbd> 読み取るだけで、何も起動せず、リレーのロックを含めてファイルの書き込みも削除もしません。

```text
[oar] OAR 0.9.46, schema 75
[oar] Relay: 0.9.46, schema 75
[oar] The relay is running on port 3333 (this machine only): http://localhost:3333/
[oar] Service: installed, running
[oar] Owner token: set (hashed)
```

| 行 | 意味 |
|---|---|
| `Not set up yet — run: oar setup` | 設定ファイルがありません。この行の前には、バージョンの行だけが表示されます |
| `OAR <version>, schema <n>` | <kbd>0.9.46 で追加</kbd> この `oar` のバージョンと、それが知っているスキーマです |
| `Relay: <version>, schema <n>` | <kbd>0.9.46 で追加</kbd> 動いているリレーのものです。応答するリレーがない間は `Database: schema <n> (<path>)` で、変更せずに読みます。スキーマ 0 は、0.9.46 以降が一度も起動していないデータベースです。ロックを保持していて応答しない古いリレーでは `Relay: an older OAR, version unknown (process <pid> holds its lock)` です |
| `The relay is running on port <port> (<access>): <url>` | リレーが `oar` のトークンに応答しています。*Access* の部分は *LAN access*（LAN アクセス）または *this machine only* です。URL にはトークンが含まれません |
| `The relay is not answering (port <port>, <access>): process <pid> holds its lock, started <time> ago. …` | <kbd>0.9.46 で追加</kbd> 生きているプロセスがリレーのロックを保持していますが、リレーが応答しません。起動中、復旧中、または起動に失敗しています。この行はその `relay-console.log` を示します |
| `The relay is on hold since <time>: <cause>, <n> MB free. Nothing new is accepted; reading works.` | <kbd>0.9.46 で追加</kbd> リレーは動いていますが、そのディスクが書き込みを受け付けません。[リレーの保留](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#storage-hold)を参照してください |
| `This oar (…) is older than …` / `is newer than …` | <kbd>0.9.46 で追加</kbd> バージョンが一致しません。[バージョンの確認](#version-check)を参照してください |
| `The relay is stopped (port <port>, <access>). Start it with: oar start` | ポートで何も応答していません |
| `Port <port> is in use by another program, or by a relay with another token.` | 何かが応答していますが、このトークンを持つこのリレーではありません |
| `Owner token: <state>` | <kbd>0.9.27 で追加</kbd> リレートークンが設定されているかどうか：`set (hashed)`。トークン自体は決して表示しません |
| `Service: <state>` | *installed, running*（インストール済み、実行中）、*installed*、*not installed*（未インストール）のいずれかです。<kbd>0.9.20 で追加</kbd> ユニットが別のインストールのものである場合は *not installed (oar.service belongs to another OAR install)*（未インストール、oar.service は別の OAR インストールのもの）です。報告することがない場合は省かれます：macOS、systemd のユーザーセッションがない Linux、Linux 以外の git チェックアウト |
| `Tunnel: <state>` | 設定ファイルで組み込みの Cloudflare トンネルがオンの場合だけ表示されます。実行中のリレーでは `running`、`not connected`、`not connected (<reason>)`、`off: <reason>` のいずれかです。それ以外では `managed (cloudflared: <path>)` または `managed, cannot start: <reason>` です |
| 警告 | ポートまたはトークンを変更した `oar setup` の後は `The relay runs with its earlier settings; restart it to apply the new ones.` です。WSL では、Windows がポートを使っているという警告です |

終了コード 0 は、リレーが動いている場合です（<kbd>0.9.46 で追加</kbd> 保留中も含みます）。終了コード 3 は、リレーが停止している、ほかのものがポートを使っている、または設定ファイルがない場合です。
<kbd>0.9.46 で追加</kbd> 終了コード 4 は、生きているリレーのプロセスがロックを保持しているのに応答しない場合です。

<a id="url"></a>

## `oar url`

```bash
oar url [--sign-in]
```

ブラウザーで開くアドレスを、`oar setup` の最後と同じように表示します。<kbd>0.9.27 で追加</kbd> トークンは表示しません。リレーはそのハッシュしか持たないので、表示できるトークンを持つファイルはありません。設定ファイルが必要です（ない場合は終了コード 1）。それ以外は終了コード 0 です。

```text
[oar] Relay URL: http://localhost:3333/
[oar] This machine only. For a phone, switch on LAN access (oar setup --lan) or use a tunnel (README: Remote access).
[oar] Sign in with your relay token (keep it in your password manager). Lost it? oar setup --new-token
```

- LAN アクセスの場合、アドレスはマシンの最初の内部でない IPv4 アドレスで、1 行目の後にその QR コードが続きます。
- LAN アクセスなのにネットワークアドレスがない場合：`LAN access is on, but this machine has no network address.`。WSL の既定（NAT）のネットワークでは、アドレスは WSL 内部のものです。出力ではそのことを伝え、回避策としてトンネルまたはミラーモードのネットワークを示します。これらの場合、QR コードは表示されません。
- 実行中のリレーがトンネルのアドレスを報告している場合は、`Tunnel URL:` の行と、その QR コードが続きます。
- 最後の行は `The relay is not running. Start it with: oar start` です。設定の変更後であれば、`oar restart` までリレーが以前の設定で動いていることを伝えます。

<a id="sign-in"></a>

### `oar url --sign-in` <kbd>0.9.27 で追加</kbd>

リレートークンなしで、10 分以内に 1 回だけ、ブラウザー 1 つをサインインさせるサインインリンクと、その QR コードを表示します。

```text
[oar] Sign-in link: https://relay.example.com/?signin=oarc1_…
[oar] Works once, until 14:32. Anyone who sees this can sign in as you.
```

- リンクは、スマートフォンが届くアドレス用です。トンネルがあればトンネル、なければ LAN のアドレスです。アクセスがこのマシンのみの場合は `That address is this machine's only; a phone needs LAN access (oar setup --lan) or a tunnel.` と表示します。
- ターミナルでだけ動作します。入力と出力がターミナルでない場合は `oar url --sign-in prints a sign-in link only in a terminal (stdin and stdout); --yes does not change that. In the web UI: Settings → Security → Sign in another device.` と表示します。`OAR_AGENT_TOKEN` が設定されている場合（エージェントのシェル）と、リレーが動いていない場合も拒否します。
- 新しいリンクは前のリンクを置き換え、前のリンクはそれ以降使えなくなります。コマンドもそのことを表示します。
- リレーがこのようなリンクを作るのは、10 分間に最大 3 回です。サインイン中の他のすべてのブラウザーに新しいサインインが知らされ（[新しいサインインの通知](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#new-signins)）、ブラウザーの一覧では、そのブラウザーに *from the terminal (oar url --sign-in)* と表示されます。
- これらはどれも、同じマシン上のエージェントに対する境界ではありません。[保護の及ばない範囲](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#not-closed)を参照してください。

<a id="agent-token"></a>

## `oar agent-token` <kbd>0.9.27 で追加</kbd>

```bash
oar agent-token
```

リレーホスト上のスクリプト用に、エージェントトークン（`oara1_…`）を表示します。`Authorization: Bearer <token>` として送ってください。これで開けるのは、`relay_tool` や再起動のキューへの追加など、エージェントが使えるルートだけで、あなた専用のルートは開けません（[エージェントにできること](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#agent-tokens)を参照）。<kbd>0.9.47 で追加</kbd> これでセッションにプロンプトを送るのは `relay_tool` の `send` を通してです。直接の `POST /api/message` は、**Settings → Security → Direct prompts from host scripts**（設定 → セキュリティ → ホストスクリプトからの直接プロンプト）がオンの間だけ使えます（[エージェントとスクリプトからのプロンプト](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#prompts)を参照）。これはリレートークンではありません。リレートークンはどのファイルにもありません。セッションの中では、`OAR_AGENT_TOKEN` がすでに設定されています。リレーの初回起動前は `No agent token yet: the relay makes its agent key at its first start (oar start).` と表示し、終了コード 1 で終了します。

<a id="update"></a>

## `oar update`

```bash
oar update [--beta] [--to <version>]
```

npm から OAR の新しいリリースをインストールし、実行中のリレーに再起動を依頼します。**Settings → General**（設定 → 一般）にある **Update**（更新）ボタンのターミナル版です（[OAR の更新](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#web)）。git チェックアウトでは `This install runs from a git checkout — update with git pull, then restart the relay.` と表示し、終了コード 1 で終了します。

| オプション | 値 | 既定値 | 効果 |
|---|---|---|---|
| `--beta` | なし | オフ | 更新マニフェストから beta チャンネルのバージョンを取得します（[チャンネル](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#channels)）。指定しない場合、beta 版は beta チャンネルに、それ以外は stable に従います。バージョンのないチャンネルは stable にフォールバックします |
| `--to` | `X.Y.Z`、プレリリース付きも可（`X.Y.Z-beta.N`） | チャンネルの最新版 | マニフェストを使わず、このバージョンを npm から直接インストールします。古いバージョンも指定できます。実行中のバージョンとは比較しません |

> [!WARNING]
> **--to はスペースを空けて書く**
>
> `--to 0.9.2` は動作します。`--to=0.9.2` はコマンドラインのチェックを通りますが無視され、`oar update` はチャンネルの最新リリースをインストールします。

実行する処理：

1. `--to` がない場合は、Web UI の[自動確認](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#check)がオンかどうかにかかわらず、毎回 `https://oar.sh/latest.json` を取得します（5 秒）。
2. チャンネルのバージョンが実行中のものより新しくない場合：`Already up to date (<version>).`、終了コード 0。
3. `Updating @oar-sh/oar <old> -> <new> ...` と表示し、`npm install -g @oar-sh/oar@<version>` を実行します。Windows 以外では、`oar` を実行している Node.js と同じ場所にある npm を、パッケージがあるプレフィックスに対して実行します。Windows では `npm.cmd` を使います。npm は自身の出力を表示し、その後に `Installed @oar-sh/oar@<version>.` と表示されます。<kbd>0.9.24 で追加</kbd> 0.9.24 にはインストールスクリプトを持つパッケージがないため、`--allow-scripts` は渡しません。0.9.23 は `--allow-scripts=koffi` を渡します。<kbd>0.9.33 で追加</kbd> `--ignore-scripts` を渡します。[npm 12 とインストールスクリプト](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#allow-scripts)と、`--to 0.9.23` については[0.9.23 に戻す](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#downgrade-0-9-23)を参照してください。
4. <kbd>0.9.23 で追加</kbd> Termux、32 ビット ARM、FreeBSD では、[`oar build-native`](#build-native) と同じように SQLite バインディングをビルドします。<kbd>0.9.33 で追加</kbd> 手順 3 の前に、node-gyp、Python 3、make（FreeBSD では `gmake`）、C++ コンパイラーがあるかを確認します。足りないものがあると、`Not updated to <version>: its SQLite binding could not be built here (…).` と、インストールすべきものを表示して終了コード 1 で終了し、何もインストールされません。ビルドに失敗したときは、better-sqlite3 が同じバージョンなら実行中のバインディングをそのまま使い、そうでなければ実行中のバージョンをもう一度インストールします：`Not updated: <version> cannot run here without that build, so <running> is installed again, whole. The relay keeps running it.`、終了コード 1。それも失敗したときだけ：`The relay keeps running the version it has loaded. Run oar build-native, then restart it.`、終了コード 1。失敗したあとは再起動を依頼しません。
5. <kbd>0.9.28 で追加</kbd> 以前のバージョンの `oar copilot` が `~/.copilot/extensions/web-relay/` に書き込んだ Copilot CLI 拡張機能のラッパーを削除します。このラッパーは今では Copilot CLI を起動するたびに失敗するためです：`Removed the Copilot CLI wrapper an earlier version wrote: <path>`。手で編集したラッパーや、読み込む拡張機能がまだあるもの（以前のバージョンの別のインストール）は残ります。
6. リレーが動いていれば、キューがアイドルになったら再起動するよう依頼します（`Relay restart requested — it restarts once the queue is idle.`）。リレーがなければ、`No running relay detected — the update loads on the next start.` と表示します。依頼が拒否されると、`Could not request a relay restart; restart it manually to load the update.` と表示します。<kbd>0.9.27 で追加</kbd> 依頼には `oar` 自身の[エージェントトークン](#agent-token)を使います。

> [!NOTE]
> **systemd サービスなしで 0.9.26 以前から更新する場合**
>
> 0.9.27 に更新した後、`oar start` で起動したリレー（macOS、またはユーザーサービスのない Linux）、Windows の自動起動で起動したリレー、以前のバージョンの `oar copilot` で起動したリレーは、一度だけ自分で停止して起動し直す必要があります。監視しているプロセスのコマンドラインに、古いリレートークンがまだ残っているからです。[0.9.27 のアップグレードの注意点](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#upgrade-0-9-27)を参照してください。

終了コード 0 は、インストールした場合か、すでに最新の場合です。終了コード 1 は、git チェックアウトである、`--to` が `0.9.2` のようなバージョンでない、マニフェストを取得できない（`Could not fetch <url>.`）か `schemaVersion` が 1 以外か使えるバージョンがない、`npm install` が失敗した（`the running install is unchanged`）、または <kbd>0.9.23 で追加</kbd> SQLite バインディングをビルドできなかった場合です。

| 変数 | 効果 |
|---|---|
| `OAR_NO_UPDATE_CHECK=1` | マニフェストの取得を禁止します。その場合 `oar update` は終了コード 1 で終了し、`oar update --to X.Y.Z` を案内します。こちらは引き続き動作します |
| `OAR_UPDATE_MANIFEST_URL` | 代わりにこの URL からマニフェストを読み込みます |

<a id="build-native"></a>

## `oar build-native` <kbd>0.9.23 で追加</kbd>

```bash
oar build-native [--force]
```

インストール済みのパッケージ内で、better-sqlite3 の SQLite バインディングをビルドします。better-sqlite3 は x64 と arm64 の Linux、macOS、Windows 向けにビルド済みのバインディングを同梱しています。これらの環境では、コマンドは `better-sqlite3 ships a prebuilt SQLite binding for <platform>-<arch>; nothing to build.` と表示して終了コード 0 で終了するので、インストーラーはどこでもこのコマンドを実行できます。それ以外の環境、つまり Android の Termux、32 ビット ARM、FreeBSD では、node-gyp でバインディングをコンパイルします。使うのは npm に付属する node-gyp で、なければ<kbd>0.9.33 で追加</kbd> グローバルにインストールしたもの（`npm install -g --ignore-scripts node-gyp`）です。`npx --yes node-gyp` にはもうフォールバックしません。Python 3、make、C++ コンパイラーが必要です。Termux では `pkg install python clang make` でインストールします。git チェックアウトでは `node bin/oar.js build-native` です。

| オプション | 値 | 既定値 | 効果 |
|---|---|---|---|
| `--force` | なし | オフ | ビルド済みのバインディングが同梱されている環境でもビルドします。これはビルドツールを試すだけです。better-sqlite3 は、ビルド済みのバインディングを先に読み込みます |

`Building the SQLite binding of better-sqlite3 for <platform>-<arch> in <folder>; this takes a few minutes.` と表示し、ビルド自体の出力に続いて、新しいバインディングでデータベースを開いて確認し、最後に `The SQLite binding is built.` と表示します。ビルドは最大 30 分で打ち切られます。失敗すると `The build of the SQLite binding failed: <reason>.` と表示し、ツールが足りない場合は何をインストールすればよいかも表示します。Termux では `Install the build tools first: pkg install python clang make, then run oar build-native again.`、それ以外では `Install Python 3, make and a C++ compiler (build-essential on Debian and Ubuntu), then run oar build-native again.` です。そうしたヒントがない場合は、ビルドの出力の末尾を表示します。

**Update** ボタンと [`oar update`](#update) は、これらの環境ではリレーが再起動する前に同じビルドを自動で行います。バインディングなしで起動したリレーは、次のように表示して終了します。

```text
[startup] better-sqlite3 has no prebuilt SQLite binding for android-arm64, and it has not been built here yet.
[startup] Build it with: oar build-native
[startup] It needs Python 3, make and a C++ compiler: pkg install python clang make
```

終了コード 0 は、ビルドした場合か、ビルドするものがない場合です。終了コード 1 は、ビルドに失敗した場合か、ビルドしたバインディングが読み込めない場合です。

<a id="sdk"></a>

## `oar sdk` <kbd>0.9.24 で追加</kbd>

```bash
oar sdk [status]
oar sdk install claude [--reinstall]
oar sdk install cursor [--reinstall]
oar sdk install koffi [--reinstall]
```

リレーは[エージェント SDK](https://github.com/oar-sh/oar/wiki/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#agent-sdks)をオンデマンドでダウンロードします。`oar sdk` と `oar sdk status` は、[`oar doctor`](#doctor) のエージェント SDK の部分と同じ行を、ディスクだけから読み取って表示し、終了コード 0 で終了します。

`oar sdk install` は、Web UI が問題になっているヘッドレスのホストのために、リレーなしで今すぐ SDK を 1 つインストールします。`claude` は Claude、Claude API、DeepSeek のチャットが使う Claude Agent SDK、`cursor` は Cursor SDK、`koffi` は Windows ヘルパーで、Windows 専用です。リレーと同じフォルダー、バージョン、制限、ロックを使うため、その間にリレーが同じ SDK をインストールしていれば、それを待ちます。npm の出力はターミナルに流れます。git チェックアウトでは `node bin/oar.js sdk install …` です。

| オプション | 値 | 既定値 | 効果 |
|---|---|---|---|
| `--reinstall` | なし | オフ | 固定されたバージョンがすでにインストールされている場合も、もう一度インストールします |

最後に `[oar] <SDK> <version> is ready in <folder>.` と表示し、終了コード 0 で終了します。インストールに失敗すると、SDK とエラーを表示して終了コード 1 で終了します。例：`[oar] Windows helper (koffi) is not available on this platform (linux-x64).` SDK を指定しないと、`[oar] oar sdk install needs the SDK: claude,
cursor or koffi.` と表示して終了コード 2 で終了します。<kbd>0.9.27 で追加</kbd> `--reinstall` が失敗した場合はそのことを伝え、引き続き使われるフォルダーを `[oar] <SDK>: the reinstall failed: <reason>. The installed folder <folder> stays in use.` と示して、終了コード 1 で終了します。以前は、SDK の準備ができたと表示していました。

<a id="service"></a>

## `oar service`

```bash
oar service [install | remove | status] [--replace]
```

ログインのたびにリレーを起動します。`oar service` だけを実行すると、`oar service status` と同じです。git チェックアウトでは拒否されます（終了コード 1）。<kbd>0.9.20 で追加</kbd> ただし Linux は例外です。[リレーを自動で起動する](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E8%87%AA%E5%8B%95%E3%81%A7%E8%B5%B7%E5%8B%95%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)のページでは、オーナーの視点からサービスを説明しています。

<a id="service-linux"></a>

### Linux

systemd の*ユーザー*ユニット `oar.service` を、`~/.config/systemd/user/` に置きます。このユニットは、このインストールの設定、データ、ログのフォルダーと、シェルの `PATH` に `~/.local/bin` と使用中の Node.js のフォルダーを加えたものでリレーを実行します。
<kbd>0.9.20 で追加</kbd> クラッシュ後は、リレー自身のスーパーバイザーが 2 回起動し直します。その後は systemd が 2 秒後に起動し、待ち時間を最大 5 分まで延ばしながら、あきらめずに起動し続けます。254 より前の systemd では 10 秒ごとです。0.9.19 までは、systemd はクラッシュの 5 秒後にリレーを再起動していました。

| 単語 | 動作 |
|---|---|
| `install` | 設定ファイルが必要です。ユニットを書き込み、ログアウト後もリレーが動き続けるように `loginctl enable-linger` を実行し（失敗した場合は、自分で実行するコマンドを表示します）、systemd を再読み込みし、サービスがポートを使えるように手動で起動したリレーを停止し、サービスを有効にして起動します。そのリレーが停止しない場合、サービスは有効になり、次回のマシン起動時（lingering がなければ次回のログイン時）、またはそのリレーが停止した後に `oar start` を実行したときに引き継ぎます。サービスがすでに動いていてユニットが変わった場合は `The new unit applies at the next restart: oar restart --now` と表示します |
| `remove` | サービスを無効にして停止し、ユニットを削除し、systemd を再読み込みします。サービスがない場合は `The service is not installed.` と表示します |
| `status` | `Service: installed, running`、`installed, not running`、`not installed`、または <kbd>0.9.20 で追加</kbd> `not installed for this install` のいずれかです。続いて `Unit: <path> (<whose>)`、`oar.service.d/` のファイルごとに 1 行の `Drop-in: <file> (your own settings, kept)`、lingering がオフなら `Lingering is off: the relay stops when you log out.` を表示します |

<kbd>0.9.20 で追加</kbd> *Whose* は `written by OAR for this install`、`written by an earlier OAR version`、`written by OAR for another install (<folder>)`、`hand-made` のいずれかです。手製のユニットや別のインストールのユニットは、`install`、`remove`、`oar setup --start` がそのままにして名前を示します。その場合、`install` と `remove` は終了コード 1 で終了します。

```text
[oar] Left as it is: /home/dev/.config/systemd/user/oar.service (hand-made). To replace it with this install's, keeping a copy: oar service install --replace
```

| オプション | 効果 |
|---|---|
| `--replace` | <kbd>0.9.20 で追加</kbd> 隣にコピーを残したうえで、手製のユニットをこのインストールのものに置き換えるか（`install`）、削除します（`remove`）。コピーの名前は `oar.service.bak` で、その名前が使われている場合は `oar.service.bak-2` です。表示は `Kept a copy of <unit> as <copy>` です |

<kbd>0.9.20 で追加</kbd> git チェックアウトでは、`node bin/oar.js service install` は、`npm start` と同じく、チェックアウト自身の設定、データ、ログを使ってチェックアウト内で `node server/server.js` を実行するユニットを書き込みます。シェルで設定した `COPILOT_WEB_RELAY_DATA_DIR` などの変数は引き継がれません。`install` がそれぞれの名前を示し、`oar.service.d/` のファイルに書くよう伝えます。手製のユニットがチェックアウトのサービスと見なされるのは、その `ExecStart` が `<checkout>/server/server.js` を実行する場合だけです。

systemd のユーザーセッションがない場合は、そのことを伝えて終了コード 1 で終了します。WSL では、systemd を有効にする方法もメッセージに含まれます：`/etc/wsl.conf` の `[boot]` の下に `systemd=true` を書き、Windows から `wsl --terminate <distro>` を実行します。

<a id="service-windows"></a>

### Windows

スタートアップフォルダーのエントリが、サインイン時にリレーを起動します。

| 単語 | 動作 |
|---|---|
| `install` | 設定ファイルが必要です。サインイン時の起動をオンにします。リレーはすぐには起動しません（`Start it now with: oar start`） |
| `remove` | サインイン時の起動をオフにします：`Autostart is off. A running relay keeps running; stop it with: oar stop` |
| `status` | `Autostart: on, at sign-in`、`on, at boot (scheduled task)`、`off` のいずれかです |

スケジュールされたタスクによる起動時の開始は、[`oar autostart boot`](#autostart) または Web UI の **Settings → General → Autostart (Windows)**（設定 → 一般 → 自動起動、Windows）で設定します（[Windows](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E8%87%AA%E5%8B%95%E3%81%A7%E8%B5%B7%E5%8B%95%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#windows-boot)）。そのタスクが準備完了の状態にある間、`install` と `remove` は `The relay starts at boot through a scheduled task. Change that with oar autostart signin|off, or in the web UI: Settings → General → Autostart (Windows).` と表示して拒否します（終了コード 1）。`status` はそのタスクを報告します。

<a id="service-macos"></a>

### macOS

`The service is not supported on macOS yet. Start the relay with: oar start` と表示し、どの単語でも終了コード 1 で終了します。

終了コード 0 は、完了した場合か `status` の場合です。終了コード 1 は、Linux 以外の git チェックアウト、macOS、systemd のユーザーセッションがない、`install` で設定ファイルがない、`--replace` なしの手製のユニット、Windows でスケジュールされた起動タスクがある、または `install` の後にリレーが起動しなかった場合です。終了コード 2 は、3 つ以外の単語、または 2 つ目の単語がある場合です。

<a id="autostart"></a>

## `oar autostart` <kbd>0.9.15 で追加</kbd>

```bash
oar autostart [signin | boot | off | status] [--replace]
```

このインストールのリレーが自動で起動する方法を切り替えます。`oar autostart` だけを実行すると、`oar autostart status` と同じです。git チェックアウトでは拒否されます（`This is a git checkout — autostart is for global installs.`、終了コード 1）。`signin` と `boot` には設定ファイルが必要で、`off` と `status` には不要です。[自動起動](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E8%87%AA%E5%8B%95%E3%81%A7%E8%B5%B7%E5%8B%95%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#windows)では、オーナーの視点からモードを説明しています。

<a id="autostart-windows"></a>

### Windows

| 単語 | 動作 |
|---|---|
| `signin` | スタートアップフォルダーにエントリを書き込み、起動タスクがあれば削除します（管理者確認が 1 回）。`The relay starts when you sign in to Windows.` と表示します。リレーはすぐには起動しません |
| `boot` | スケジュールされたタスク `oar-relay` とそのランチャーを登録し（管理者確認が 1 回：`Confirm the administrator prompt to register the boot task …`）、サインイン時のエントリを削除します。`The relay starts at boot, before anyone signs in (scheduled task \oar-relay).` と表示します。すでに起動時モードの場合は何も変更せず、確認も求めません。生成されたランチャーがないか、以前のバージョンのものであれば、管理者確認を 1 回行ってタスクを登録し直します |
| `off` | 起動タスク（管理者確認が 1 回）とサインイン時のエントリを削除します。`Autostart is off. A running relay keeps running; stop it with: oar stop` |
| `status` | モードとすべてのエントリを、それぞれ `(generated by OAR)` または `(hand-made)` を付けて表示します。[状態](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E8%87%AA%E5%8B%95%E3%81%A7%E8%B5%B7%E5%8B%95%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#windows-status)を参照してください |

管理者確認は PC 自身のデスクトップに表示され、最大 2 分待ちます。管理者権限で実行されるのは、`schtasks` の呼び出しだけです。確認を拒否すると、何も変更されません（`Nothing changed: the administrator prompt was declined.`）。`--replace` を付けて切り替えた後は、各コピーが示されます：`Kept a copy of <entry> as <copy>`。確認の後に切り替えが失敗した場合は、削除したタスクを元に戻し、エラー行の最後に `Copies kept: …` が付きます。

削除や上書きの対象は、OAR が生成したエントリだけです。手動で作成または編集したエントリが新しいモードと並んで残る場合や、新しいモードに置き換えられる場合は、何も変更せず、そのエントリを示します。[OAR が作成していないエントリ](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E8%87%AA%E5%8B%95%E3%81%A7%E8%B5%B7%E5%8B%95%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#windows-hand-made)を参照してください。

| オプション | 効果 |
|---|---|
| `--replace` | 手動で作成したエントリを、OAR のエントリに置き換えます。その前に、それぞれのコピーを `<name>.bak` として OAR フォルダーに保存します。ランチャーのコピーはランチャーの横に、タスクはエクスポートした XML（`<task>.task.xml.bak`）を、スタートアップのエントリはそのコピーを保存します。`--replace` がなければ、手動で作成したエントリが変更されることはありません |

起動タスクを読み取れない場合は、`--replace` を付けていても、すべての切り替えが止まります（`Nothing changed: the boot task could not be read (<reason>).`）。たとえば *Access is denied*（アクセスが拒否されました）の場合です。

<a id="autostart-other"></a>

### Linux と macOS

Linux では、単語は [`oar service`](#service) に対応します。`signin` と `boot` は `oar service install` を、`off` は `oar service remove` を、`status` は `oar service status` を実行します。lingering が有効なら、サービスはマシンの起動時に開始します。macOS では `Autostart is not supported on macOS yet. Start the relay with: oar start` と表示し、終了コード 1 で終了します。

終了コード 0 は、完了した場合か `status` の場合です。終了コード 1 は、git チェックアウト、macOS、`signin` または `boot` で設定ファイルがない、手動で作成したエントリが妨げになる、管理者確認が拒否されたか失敗した、起動タスクを読み取れない、またはサインイン時のエントリを変更できない場合です。Linux では `oar service` の場合と同じです。終了コード 2 は、ほかの単語、2 つ目の単語、またはほかのオプションがある場合です。

<a id="uninstall"></a>

## `oar uninstall` <kbd>0.9.15 で追加</kbd>

```bash
oar uninstall [--purge] [--yes]
```

データを残したまま、OAR をマシンから取り除きます。git チェックアウトでは拒否されます（`This is a git checkout — there is no global package to uninstall.`、終了コード 1）。<kbd>0.9.27 で追加</kbd> ターミナルでは、まず `Uninstall OAR? The relay stops and the package is removed (the data stays unless --purge). [y/N]` と尋ねます。ターミナルがない場合は `--yes` が必要です。`--purge` を付けると、次にその質問をします（下記）。その後、次の順に処理します。

1. [`oar stop`](#stop) と同じようにリレーを停止します。実行中のターンを待ちます。その後もリレーがまだ処理中なら、コマンドは終了し（`The relay finishes its running turns first; it stops by itself after them.`）、ほかには何も変更しません。データベースの移行中や起動中で、ロックを保持したまま応答しないリレーの場合も終了します：`The relay (process <pid>) is bringing over its database and does not answer yet; once oar status says it runs, run oar uninstall again.`、または `A relay (process <pid>) holds <lock> without answering; stop it (oar stop, or end process <pid>).`
2. OAR がこのインストール用に生成した自動起動のエントリを削除します。Windows では起動タスク（管理者確認が 1 回）とそのランチャーとタスクの XML、およびサインイン時のエントリです。Linux では、`oar service install` が書いたものであれば systemd のユニットです。続いて、以前のバージョンの `oar copilot` がこのインストール用に書いた `~/.copilot/extensions/web-relay/` の Copilot CLI 拡張機能ラッパーを削除します。手動で作成または変更したエントリやラッパー、あるいは別のインストールのものは残り、その名前が示されます（`Left as it is: <path> (hand-made)`）。
3. `--purge` を付けた場合は、データを削除します（下記）。
4. `oar` を実行している Node.js と同じ場所にある npm を使って（Windows では `npm.cmd`）、パッケージがあるプレフィックスに対して `npm uninstall -g @oar-sh/oar` をバックグラウンドで開始します。npm は実行中のパッケージを削除できないため、`oar` が終了するまで（最大 2 分）待ってから、npm の結果を `oar-uninstall.log` に書き込みます。場所は OAR の `logs` フォルダー、`--purge` の場合は一時フォルダーです。

最後に、実行した内容を表示します。

```text
[oar] Done: stopped the relay.
[oar] Done: removed C:\Users\dev\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\oar-web-relay.cmd.
[oar] Your data stays in C:\Users\dev\AppData\Roaming\oar (config, database, uploads, logs). A later install picks it up again; delete the folder yourself if you no longer need it.
[oar] npm removes @oar-sh/oar once this command has ended (log: C:\Users\dev\AppData\Roaming\oar\logs\oar-uninstall.log).
```

データフォルダーが状態フォルダーの外にある場合は、この行に両方が示されます。セッションワーカーはリレーが停止しても動き続け、npm は実行中のプログラムが使っているファイルを削除できません。パッケージからまだプログラムが動いている場合、コマンドはそれらのプロセス ID を示し、npm はそれらのファイルを、パッケージがあった場所の横にある隠しフォルダー `.oar-*` に残します。ログにはそのフォルダーが示されます。それらのプログラムが終了したら、遅くともマシンの再起動後に、そのフォルダーを削除してください。

ある手順が失敗すると、コマンドは理由（たとえば `Uninstall stopped: <reason>.` や `The relay did not stop.`）を示して止まり、続いて `Done: …` と `Not done: the autostart entries; the package.`（`--purge` の場合は `the data` も）、そして `Run oar uninstall again once that is sorted out.`（`--purge` の場合は `oar uninstall --purge`）を表示します。

| オプション | 効果 |
|---|---|
| `--purge` | 状態フォルダーも完全に削除します。対象は設定ファイル、すべての会話を含むデータベース、<kbd>0.9.20 で追加</kbd> そのバックアップ、アップロード、ログ、<kbd>0.9.24 で追加</kbd> そして `sdks/` のエージェント SDK です。`OAR_SDK_DIR` で状態フォルダーの外に置いたフォルダーは残ります。まず `--purge deletes <folder> for good: …` と表示し、`delete` と入力するよう求めます（`Type "delete" to confirm: `）。それ以外を入力すると、`Not confirmed. Nothing was changed.` と表示して終了します。Ctrl+C を押すか、読み取る入力がない場合は、何も変更せずに終了コード 130 で終了します |

`--purge` では、`delete` の後に、いくつかのフォルダーについて個別の質問（`[y/N]`）があります。git チェックアウトの中にある状態フォルダー、`rescued-package-data`（以前のバージョンがパッケージ内に保存していたデータ）、状態フォルダーの外にあるデータフォルダー（設定ファイルの `dataDir`、または `COPILOT_WEB_RELAY_DATA_DIR`）です。何を入力しても、状態フォルダーが次のいずれかであれば、`--purge` はその中の何も削除しません：ドライブまたはファイルシステムのルート、ホームフォルダーまたはその上位のフォルダー、システムフォルダーまたはその上位のフォルダー、Windows フォルダー内のフォルダー、git チェックアウト、OAR の設定ファイルもデータベースも含まないフォルダー。その場合は `--purge deletes nothing in <folder> (<reason>). Nothing was changed.` と表示します。このような追加のフォルダーは、削除の選択肢に出ません（`Not deleted, and not offered: …`）。
<kbd>0.9.20 で追加</kbd> 状態フォルダーの外にある `dbBackups.dir` のバックアップは削除されません：`Not deleted: the database backups in <folder> (dbBackups.dir in the config); delete them yourself if you want them gone.`

終了コード 0 は、パッケージの削除を開始した場合です。終了コード 1 は、git チェックアウト、`--purge` が拒否する状態フォルダー、`delete` が入力されなかった、リレーが停止しなかったかロックを保持したまま応答しない、自動起動のエントリを削除できなかった（確認が拒否された、起動タスクを読み取れない）、フォルダーを削除できなかった、npm を起動できなかった（`remove it yourself: npm uninstall -g @oar-sh/oar`）場合です。終了コード 2 はほかのオプションがある場合、終了コード 130 は質問中に Ctrl+C を押した場合です。

<a id="copilot"></a>

## `oar copilot`

0.9.28 で、このコマンドが開いていた Copilot のターミナルセッションとともに削除されました。Copilot はリレーの Web ページで動きます。リレーは [`oar start`](#start) または[サービス](#service)で起動してください。`oar copilot`、`oar -- <args>`、`--install-extension`、`--no-install-extension` は現在、次の行の後に使い方のテキストを表示し、終了コード 2 で終了します。

```text
[oar] oar copilot was removed: Copilot runs in the relay's web page. Start the relay with: oar start
```

[`oar update`](#update) とリレーの最初の起動は、`oar copilot` が `~/.copilot/extensions/web-relay/` に書き込んだラッパーを削除します。[ファイルとフォルダー](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#outside)を参照してください。

<a id="doctor"></a>

## `oar doctor`

```bash
oar doctor
```

`oar` が見つけたものを表示します。オプションはなく、何も変更せず、終了コード 0 で終了します。

```text
OAR 0.9.28
  node          : v22.13.0 (linux)
  mode          : global install
  state root    : /home/dev/.oar
  config        : /home/dev/.oar/config.json
  port          : 3333 (localhostOnly: yes)
  owner token   : set (hashed)
  tunnel        : disabled
  database      : /home/dev/.oar/data/copilot.db (12.4 MB)
  backups       : /home/dev/.oar/backups
                  at start: on, keep 2
                  last: written oar-0.9.23-20261108-091500-pre-update.db (12.1 MB), 3 h ago
                  this relay's (1 of 2):
                    oar-0.9.23-20261108-091500-pre-update.db  12.1 MB, 3 h ago
                  other files here (not rotated):
                    MIGRATION.md  0.0 MB
  provider CLIs :
    copilot       : GitHub Copilot CLI 1.0.82.
    claude        : 2.1.0 (Claude Code)
    grok          : not found
  agent SDKs    : /home/dev/.oar/sdks
    claude        : 0.3.319 ready
    cursor        : 1.3.1 not installed (installs on first setup or first chat)
```

| 行 | 意味 |
|---|---|
| `mode` | `global install` または `git checkout` |
| `state root` | 状態フォルダー。git チェックアウトでは `(repo-local server/)` |
| `config` | 設定ファイルのパス。ない場合は `(missing — run: oar setup)` が付き、`port`、`owner token`、`tunnel` は省かれます |
| `port` | 設定ファイルのポート。`localhostOnly: yes` はこのマシンのみ、`no` はネットワークです |
| `owner token` | <kbd>0.9.27 で追加</kbd> リレーがトークンのハッシュを保存している場合は `set (hashed)`。トークン自体は決して表示しません。0.9.27 より前は、この行は `auth token` で、`set` または `MISSING` でした |
| `tunnel` | `disabled`、`managed (cloudflared: <path>)`、`managed, cannot start: <reason>` のいずれか |
| `database` | パスと MB 単位のサイズ、または `(not created yet)`。<kbd>0.9.20 で追加</kbd> ファイルは `oar.db` で、0.9.20 より前からのインストールでは `copilot.db` です。その下の行には、おかしな点が示されます。`oar.db` の隣にある `copilot.db`（次の起動で 2 つを比較します）や、データベースのない `-wal` または `-shm` です |
| `backups` | <kbd>0.9.20 で追加</kbd> バックアップのフォルダー、またはそこに何も書き込まれない理由です。その下に、リレーが起動時にバックアップするかどうかと保持する数、最後の結果（`written <file>`、または理由付きの `skipped:` か `failed:`）、このリレー自身のバックアップ、フォルダー内のローテーションされないほかのファイルが表示されます。[バックアップ](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#backup)を参照してください |
| `provider CLIs` | `copilot`、`claude`、`grok` では、`<cli> --version` の 1 行目（60 文字で切り詰め）です。出力がなければ `installed`、コマンドが失敗するか存在しなければ `not found` です（制限時間 5 秒。<kbd>0.9.28 で追加</kbd> `copilot` は 30 秒です。インストールや更新の後の最初の実行で展開されるためです）。0.9.28 より前は、1 行目は GitHub CLI の `gh (Copilot)` でした。<kbd>0.9.24 で追加</kbd> Cursor の行はここにはありません。CLI が不要で、その SDK は `agent SDKs` の下にあるためです |
| `agent SDKs` | <kbd>0.9.24 で追加</kbd> SDK のフォルダーと、SDK ごとに 1 行、このリリースが固定しているバージョンとその状態です。状態は `ready`、`not installed (installs on first setup or first chat)`、更新後の `<version> installed; the relay installs <pinned> at its next start or first chat`、`not available on this platform` のいずれかです。`koffi` は Windows でのみ表示されます。devDependencies を実行する git チェックアウトでは、1 行目が `from the checkout's node_modules (OAR_AGENT_SDK_SOURCE=store uses the store)` となり、各 SDK は `from the checkout (devDependency)` となります。[エージェント SDK](https://github.com/oar-sh/oar/wiki/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#agent-sdks)を参照してください |
| `warning` | WSL で、Windows がリレーのポートを使っている場合 |

<a id="backup"></a>

## `oar backup` <kbd>0.9.20 で追加</kbd>

```bash
oar backup [--reason <text>]
```

リレーのデータベースを、リレーの動作中でも安全にバックアップのフォルダーにコピーします。コピーの名前は `oar-<version>-<time>-manual.db` です。理由を指定すると `manual` の代わりにそれが使われます。指定は `--reason before-cleanup` または `--reason=before-cleanup` で、英小文字、数字、ハイフンだけに縮められます。新しいバージョンの起動時にリレーが作るコピーと同じく `dbBackups.keep` に数えられ、同じローテーションと省略の条件が適用されます。[バックアップ](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#backup)を参照してください。git チェックアウトでも `node bin/oar.js backup` として動作します。

データベースを作成することはありません：`No database in <folder> to back up (neither oar.db nor copilot.db).`。同じデータベースの別のバックアップが実行中の場合：`Not backing up now: another backup of this database is running (process <pid>); run oar backup again once it is done.`

終了コード 0 は、コピーを書き込んだか、警告付きで省略した場合です（ディスクの空き不足、`DO_NOT_TOUCH` ファイルのあるフォルダー）。終了コード 1 は、コピーを作れなかった場合です。

<a id="help"></a>

## `oar help` と `oar version`

```bash
oar help          # also: oar --help, oar -h, oar <command> --help
oar version       # also: oar --version, oar -v
```

`help` は使い方のテキストを、`version` はインストールされているバージョン（例：`0.9.20`）を表示します。どちらも終了コード 0 で終了します。`--version` と `-v` は、コマンドがない場合にだけ動作します。

<a id="files"></a>

## `oar` がファイルを置く場所

`oar` が扱うのは 1 つのインストール、つまり起動元のパッケージとその状態フォルダーです。

| インストール | 状態フォルダー | 設定ファイル | データ | ログ |
|---|---|---|---|---|
| グローバル、macOS と Linux | `~/.oar` | その中の `config.json` | `data/` | `logs/` |
| グローバル、Windows | `%APPDATA%\oar` | その中の `config.json` | `data\` | `logs\` |
| git チェックアウト | チェックアウトの `server/` | `server/config.json` | `server/data/` | `~/.config/copilot-remote/logs`（Windows：`%LOCALAPPDATA%\copilot-remote\logs`）。`npm start` は `server/logs` に書き込みます |

`OAR_STATE_ROOT` で、グローバルインストールの状態フォルダーを移動できます。`.git` を含むパッケージフォルダーは、git チェックアウトとして扱われます。データフォルダーには、データベース（<kbd>0.9.20 で追加</kbd> `oar.db`、古いインストールでは `copilot.db`）、ロックファイル `relay-server.lock`、そして `oar setup` からそれを適用する再起動までの間は `relay-previous.json` が置かれます。ログは `server.log` と `server-err.log` です。`oar` が書き込むその他の場所は、`~/.config/systemd/user/oar.service`（Linux のサービス）、Windows のスタートアップフォルダーの `oar-web-relay.cmd`、`%APPDATA%\oar` 内の `oar-web-relay-launcher.cmd`、起動タスクの XML、`oar-relay-elevate.ps1`、`oar-web-relay.log`、`oar-web-relay-launcher.log` です。以前のバージョンの `oar copilot` が書き込んだ `~/.copilot/extensions/web-relay/extension.mjs` は、`oar update` と `oar uninstall` が削除します。<kbd>0.9.15 で追加</kbd> `oar autostart --replace` はコピーを状態フォルダーに `<name>.bak` として保存し、<kbd>0.9.20 で追加</kbd> `oar service --replace` はコピーをユニットの隣に `oar.service.bak` として保存し、`oar backup` は状態フォルダーの `backups/` に書き込み、`oar uninstall` は `oar-uninstall.log` をログフォルダー（`--purge` の場合は一時フォルダー）に書き込みます。

<a id="env"></a>

### 環境変数

| 変数 | 使用するコマンド | 効果 |
|---|---|---|
| `OAR_STATE_ROOT` | すべて | グローバルインストールの状態フォルダー |
| `OAR_SDK_DIR` | `sdk`、`doctor` | <kbd>0.9.24 で追加</kbd> リレーと同じく、状態フォルダーの `sdks` の代わりに使うエージェント SDK のフォルダー |
| `OAR_AGENT_SDK_SOURCE` | `sdk`、`doctor` | <kbd>0.9.24 で追加</kbd> `store` にすると、git チェックアウトが SDK のフォルダーを使い、手作業で `node_modules` に入れた SDK のパッケージを無視します。<kbd>0.9.42 で追加</kbd> そうしたパッケージがなければ、チェックアウトはどのみち SDK のフォルダーを使います |
| `OAR_NO_UPDATE_CHECK` | `update` | `1` でマニフェストの取得を禁止します。`--to` は引き続き動作します |
| `OAR_UPDATE_MANIFEST_URL` | `update` | マニフェストの別の URL |
| `COPILOT_WEB_RELAY_LOG_DIR` | すべて | 別のログフォルダー |
| `COPILOT_WEB_RELAY_DATA_DIR` | `start`、`restart`、`setup`、`uninstall`、Windows の自動起動 | これらがリレーを起動するときに、データフォルダーとしてリレーに渡されます（Linux のサービスによる起動を除く）。`setup` はそこに移行し、`uninstall` はそれを示して、`--purge` で削除の選択肢に含めます。`oar` 自身は、既定のデータフォルダーでロックファイルを探します |
| `COPILOT_CLOUDFLARED_MODE`、`COPILOT_CLOUDFLARED_TOKEN`、`COPILOT_CLOUDFLARED_BINARY` | `status`、`doctor` | リレーの[トンネル](https://github.com/oar-sh/oar/wiki/Cloudflare-Tunnel-%E7%B5%8C%E7%94%B1%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を変えるのと同じように、`status` の `Tunnel:` 行と `doctor` の `tunnel` 行を変えます |
| `COPILOT_CONFIG_HOME` | `update`、`uninstall` | 以前の `oar copilot` が書き込んだラッパーを探す Copilot のホームフォルダー。既定は `~/.copilot` |
| `APPDATA`、`USERPROFILE`、`LOCALAPPDATA`、`XDG_CONFIG_HOME` | すべて | Windows と従来のフォルダーの場所 |
| `NO_COLOR` | メニュー | 色を付けなくします |
| `PATH` | `service install` | サービスは、この `PATH` に `~/.local/bin` と Node.js のフォルダーを加えたものを受け取ります |

<a id="finding"></a>

### `oar` がリレーを見つける方法

`oar` は、インストールの `config.json` からポートを読み取り、トークンを付けて `http://localhost:<port>/api/status` に問い合わせます。<kbd>0.9.27 で追加</kbd> そのトークンは専用の[エージェントトークン](#agent-token)で、リレーのデータフォルダーにあるキーから作られます。リレートークンを持つファイルはないからです。

| 応答 | `oar` の解釈 |
|---|---|
| リレーの状態 | リレーが動いている |
| それ以外の応答（誤ったトークン、別のプログラム）、または 2.5 秒以内に応答なし | ほかのプログラム、または別のトークンのリレーがポートを使っている |
| 接続が拒否される | リレーが停止している |

ロックファイルは、リレーが動いている証拠にはなりません。リレーより長く残ることがあるからです。`oar start` は、ロックを保持していてまだ応答しないリレーを待ち、以前のバージョンが書いたロックだけを削除します。`oar update` は、有効なロックを実行中のリレーと見なします。`oar uninstall` は、稼働中のプロセスがロックを保持している間は先に進みません。ポートまたはトークンを変更した `oar setup` から、それを適用する再起動までの間、リレーは古い値で応答し続けます。`oar` は `relay-previous.json` を通じてそのリレーを見つけ、以前の設定で動いていることを伝えます。

Linux でサービスがインストールされている場合、`start` は systemd を経由し、<kbd>0.9.20 で追加</kbd> `stop` と `restart` もリレー自身のインターフェースを通じてリレーに依頼します。こちらは、実行中のターンがなくなるまで待ちます。すぐに systemd を経由するのは、`--now` の場合と、リレーが応答しない場合だけです。サービスがない場合、`start` はデタッチされたプロセスを起動し、`stop` と `restart` はリレー自身のインターフェースを使います。Windows では、`start` に自動起動が関わることはありません。自動起動または起動タスクがオンのとき、`status` は `Service: installed` と表示します。

<a id="wsl"></a>

### WSL

WSL では、`oar` はディストリビューションを検出し（`WSL_DISTRO_NAME` または `WSL_INTEROP`、あるいはカーネルのリリース）、どのプログラムがポートを使っているかを Windows に問い合わせます。`oar setup` は、Windows が使っているポートを拒否します。`oar setup`、`start`、`status`、`doctor` は `Windows holds port <port> (<program>): a browser on Windows reaches that program, not this relay. Pick another port: oar setup --port N` と表示します。WSL の既定のネットワークで LAN アクセスがオンの場合、`oar url` はアドレスが WSL 内部のものであることを伝えます。

<a id="exit-codes"></a>

## 終了コード

| コード | 意味 | コマンド |
|---|---|---|
| 0 | 完了。`stop` と `restart` では、リレーがまだ処理中で、自分で完了する場合も含みます | すべて。`status` はリレーが動いている場合のみ |
| 1 | コマンドが求められたことを実行できなかった：設定ファイルがない、git チェックアウト、ポートが使われている、リレーが起動しなかったか依頼を受け付けなかった、`npm install` が失敗した、<kbd>0.9.23 で追加</kbd> SQLite バインディングをビルドできなかった、<kbd>0.9.24 で追加</kbd> エージェント SDK をインストールできなかった、管理者確認が拒否された、手動で作成した自動起動のエントリやユニットが妨げになる、`--purge` が確認されなかった、バックアップを作れなかった。予期しないエラーも含みます | `setup`、`start`、`stop`、`restart`、`url`、`update`、`build-native`、`sdk install`、`service`、`autostart`、`uninstall`、`backup` |
| 2 | 使い方の誤り：不明なコマンドまたはオプション、値がない、不正な `--port` または `--autostart`、`--lan` と `--local` の併用、<kbd>0.9.24 で追加</kbd> SDK を指定しない `oar sdk install`、<kbd>0.9.28 で追加</kbd> 削除された `oar copilot` | すべて |
| 3 | リレーが動いていない（停止している、ほかのものがポートを使っている、または未設定） | `status` のみ |
| 4 | <kbd>0.9.46 で追加</kbd> 生きているリレーのプロセスがロックを保持しているが応答しない | `status` のみ |
| 78 | <kbd>0.9.46 で追加</kbd> `CLI_VERSION_MISMATCH`：この `oar` がリレーまたはデータベースと一致しない（[バージョンの確認](#version-check)を参照） | `start`、`restart`、`update`、`backup`、`setup`、`service`、`autostart`、`uninstall`、`build-native`、`sdk` |
| 130 | 質問中またはメニューで Ctrl+C を押した | `setup`、`uninstall`、メニュー |

---

<sub>このページは <a href="https://oar.sh/ja/docs/reference/oar-command/">oar.sh/ja/docs/reference/oar-command/</a> のコピーです。ここでの変更は上書きされます。</sub>
