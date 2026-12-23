<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel) · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-Cloudflare-Tunnel-%28FR%29) · **日本語** · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%80%9A%E8%BF%87-Cloudflare-Tunnel-%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%80%8F%E9%81%8E-Cloudflare-Tunnel-%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Cloudflare Tunnel を使うと、自分のサーバーを持たず、ルーターでポートを開けることもなく、リレーに公開の HTTPS アドレスを与えられます。OAR は Cloudflare の `cloudflared` プログラムを代わりに実行できます。リレーとともに起動し、切れたら再起動し、その状態を[ステータスドット](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A6%B3%E3%81%A8%E3%82%AD%E3%83%BC%E3%83%9C%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#status-dot)に表示します。Cloudflare 上にドメインがあり、スマートフォンや別のネットワークからリレーに接続したい場合や、[ページをアプリとしてインストールする](https://github.com/oar-sh/oar/wiki/OAR-%E3%82%92%E3%82%A2%E3%83%97%E3%83%AA%E3%81%A8%E3%81%97%E3%81%A6%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)ためや[プッシュ通知](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%83%E3%82%B7%E3%83%A5%E9%80%9A%E7%9F%A5-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)のために HTTPS が必要な場合に選んでください。

`cloudflared` は Cloudflare に向けて外向きに接続します。リレーはこのマシンだけで待ち受けたまま（`localhostOnly` は `true` のまま）で、Cloudflare があなたのホスト名へのリクエストをその接続を通じてリレーのポートまで運びます。

<a id="requirements"></a>

## 必要なもの

- Zero Trust を使える Cloudflare アカウントと、公開ホスト名用にそのアカウント上にあるドメイン（ゾーン）。
- リレーを実行するマシンにインストールされた `cloudflared`。OAR には同梱されておらず、OAR がインストールすることもありません。
- Cloudflare で作成したトンネル。OAR はトンネルのトークンからそれを実行します。

リレーは `cloudflaredTunnel.binary` で指定されたプログラムを実行し、指定がなければ `PATH` 上で見つけた `cloudflared` を実行します。インストール方法は次のとおりです。

| システム | インストール方法 |
|---|---|
| Windows | `winget install --id Cloudflare.cloudflared` |
| macOS | `brew install cloudflared` |
| Linux | Cloudflare のパッケージリポジトリ（Debian、Ubuntu、RHEL）：[pkg.cloudflare.com](https://pkg.cloudflare.com/) |

Windows では、`.cmd` や `.bat` のランチャーは使えません。OAR が起動するのは `.exe` または `.com` のファイルです。

> [!NOTE]
> **1 種類のトンネルのみ**
>
> OAR が対応しているのは、トークンから実行するトンネル（Cloudflare がリモート管理トンネルと呼ぶ種類）です。認証情報ファイルやトンネル名を指定する設定はなく、ランダムなアドレスのクイックトンネルの設定もありません。そうしたトンネルを自分で実行する場合は、`cloudflared` を OAR の外で起動してください。その場合、OAR はそのトンネルについて何も知りません。

<a id="setup"></a>

## 設定する

1. Cloudflare Zero Trust のアカウントでトンネルを作成し、そのトークンをコピーします。
2. トンネルにゾーン上の公開ホスト名（例：`relay.example.com`）を割り当て、`http://localhost:3333` に向けます。`config.json` で `port` を変更している場合は、そのポートを使います。このルーティングは、あなたのマシンではなく Cloudflare 側にあります。
3. トークンを入れた `cloudflaredTunnel` ブロックを `config.json` に追加します（[設定ファイルのキー](#config)を参照）。
4. [`oar restart`](https://github.com/oar-sh/oar/wiki/oar-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#restart) でリレーを再起動します。

ブラウザーで `https://relay.example.com/` を開きます。いつもどおり[アクセストークン](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%A8%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%A7%E3%81%8D%E3%82%8B%E7%AF%84%E5%9B%B2-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#present)でサインインするか、<kbd>0.9.27 で追加</kbd> [サインインリンク](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#another-device)でサインインします。`oar url --sign-in` がトンネルのアドレス用のリンクを作ります。

<a id="config"></a>

## 設定ファイルのブロック

```json
{
  "cloudflaredTunnel": {
    "mode": "managed",
    "required": false,
    "token": "<tunnel token>",
    "binary": "cloudflared",
    "extraArgs": []
  }
}
```

| キー | 型 | 既定値 | 動作 |
|---|---|---|---|
| `mode` | `"disabled"` または `"managed"` | `"disabled"` | `managed` にすると、リレーが `cloudflared` を実行します。 |
| `token` | 文字列 | なし | トンネルのトークンです。`managed` の場合は必須です。ない場合、トンネルはオフのままになり、ログに理由が出ます。 |
| `required` | 真偽値 | `false` | トンネルが接続されていない間、リレーはキューからメッセージを取り出すのを一時停止します。[必須のトンネル](#required)を参照してください。 |
| `binary` | 文字列 | `cloudflared` | プログラムです。絶対パスか、`PATH` 上で探す名前で指定します。パスは実行可能なファイルを指している必要があります。フォルダーを含む相対パスはリレーのプログラムのフォルダーを基準にするので、絶対パスを使ってください。 |
| `extraArgs` | 文字列の配列 | `[]` | `cloudflared tunnel run --token <token>` の後に追加する引数です。空のエントリは取り除かれます。 |

古い形式の `"enabled": true` も、`mode: "managed"` として引き続き使えます。3 つの環境変数がファイルより優先されます。`COPILOT_CLOUDFLARED_MODE`、`COPILOT_CLOUDFLARED_TOKEN`、`COPILOT_CLOUDFLARED_BINARY` です。[config.json のリファレンス](https://github.com/oar-sh/oar/wiki/config.json-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#cloudflared-tunnel)にはほかのトンネルの設定とともにキーが、[環境変数](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E5%A4%89%E6%95%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)のページには変数が記載されています。

リレーはトークンを、環境変数ではなくコマンドラインの引数として `cloudflared` に渡します（`cloudflared tunnel run --token <token>`）。そのため、ほかのユーザーがいるマシンでは、実行中のプロセスの一覧にトークンが表示されることがあります。リレーのログでは `<redacted>` と表示されます。

<a id="behavior"></a>

## 動作

- **起動と停止。** リレーは、起動するときに `cloudflared` を起動し、終了するときにそれを停止します（終了シグナル）。
- **接続。** `cloudflared` が登録済みの接続を報告したとき、またはそれがない場合は 5 秒間動作したときに、トンネルが接続されたとみなします。
- **切断。** `cloudflared` が終了すると、リレーは約 5、10、20、40、そして 60 秒の待ち時間の後に再び起動します。それぞれ最大 20% が加算されます。30 秒より長く続いた接続の後は、段階が最初からやり直しになります。
- **誤ったトークンや削除されたトンネル。** `cloudflared` が 3 回続けて 10 秒以内に終了すると、リレーはエラー `auth-or-config` を報告し、それ以降は約 1 分に 1 回だけ再試行します。
- **`cloudflared` がない場合。** リレーは通常どおり起動し、トンネルはオフのままです。リレーは 1 分ごとに確認し直し、プログラムが見つかるとトンネルを起動します。リレーの `PATH` にないフォルダーにインストールした場合は、リレーを再起動してください。

<a id="required"></a>

### 必須のトンネル

`required: true` の場合、トンネルが接続されていない間、リレーはキューからメッセージを取り出しません。これには、最初に接続するまでの時間と、`cloudflared` やトークンがない場合も含まれます。外部から接続できなければリレーが役に立たないときに使ってください。メッセージはキューで待ち、トンネルが接続されると実行されます（[ターンとキュー](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%AD%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照）。

<a id="state"></a>

### 状態を見る

| 場所 | 表示内容 |
|---|---|
| ステータスドット | トンネルが接続されている間は琥珀色で、ツールチップは *Web relay reachable via Cloudflare Tunnel*（Cloudflare Tunnel 経由で Web リレーに到達できます）です。設定されているが接続されていないときは緑色で、ツールチップは *Web relay reachable; Cloudflare tunnel disconnected (<error>)*（Web リレーには到達可能、Cloudflare トンネルは切断：<error>）、または `cloudflared` がない場合は *Cloudflare tunnel off: <reason>*（Cloudflare トンネルはオフ：<reason>）です。リレーは引き続き応答します。[メニュー](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)と[外観](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A6%B3%E3%81%A8%E3%82%AD%E3%83%BC%E3%83%9C%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。 |
| `oar status` | トンネルがオンのときの `Tunnel:` の行です。`running`、`not connected`、`not connected (<reason>)`、`off: <reason>` のいずれかです。リレーが停止しているときは、`oar doctor` と同じ文言を表示します。[`oar status`](https://github.com/oar-sh/oar/wiki/oar-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#status) を参照してください。 |
| `oar doctor` | `disabled`、`managed (cloudflared: <path>)`、`managed, cannot start: <reason>` のいずれかです。設定ファイルを読むだけで、何も変更しません。[`oar doctor`](https://github.com/oar-sh/oar/wiki/oar-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#doctor) を参照してください。 |
| ログ | `[cloudflared-tunnel]` で始まる行です。コマンド（トークンは `<redacted>` と表示）、`Tunnel connected`、終了と再接続までの待ち時間、`cloudflared` 自身の出力が出ます。 |

公開ホスト名のルーティングは Cloudflare 側にあるため、リレーはそのホスト名を知りません。そのため、上記のどれにもホスト名は表示されません。

<a id="marker"></a>

## トンネル経由のトラフィックを見分ける

Cloudflare は、転送するすべてのリクエストに `cf-ray` ヘッダーを付け加えます。リレーはこれを使って、トンネル経由で来たリクエストと、このマシン上で行われたリクエストを見分けます。自分のエッジが付け加えるヘッダーも同じように扱うには、それらを `tunnelMarkerHeaders` に記載します。`publicHostnames` にはリレーに到達するホスト名を記載し、`trustProxy` では、転送元のアドレスについてリレーがどのプロキシを信頼するかを指定します。既定値の `"loopback"` は、同じマシン上の `cloudflared` に適しています。3 つとも [config.json のリファレンス](https://github.com/oar-sh/oar/wiki/config.json-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)にあります。

<a id="previews"></a>

## プレビュー用の 2 つ目のホスト名

[プレビュー](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)には専用のホスト名が必要です。これにより、プレビューしたアプリがリレーとログインの Cookie を共有することはありません。同じトンネルに 2 つ目の公開ホスト名として追加し、プレビューのリスナー（既定では `http://127.0.0.1:3334`）に向けてください。[プレビューのページ](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#proxy)に、イングレスの例と `previews` ブロックがあります。リレーのホスト名は `publicHostnames` に入れてください。

<a id="access"></a>

## リレーの前段に置く Cloudflare Access

リレーのホスト名に設定した Cloudflare Access のアプリケーションは、[共有した会話](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)の閲覧者を含む、すべての訪問者に適用されます。例外を設けないと、閲覧者はサインインを求められ、リンクが機能しません。`/shared/*` と `/api/shared/*` は、ログインなしで通すようにしてください。

`/api/shared/*` に Cloudflare のキャッシュルールを追加しないでください。共有ページは会話を追うためにそのアドレスを再読み込みするので、キャッシュされた応答だと古い状態が表示され続けてしまいます。リレーは、すべての API の応答に `Cache-Control: no-store` を付け、すべての応答で `CDN-Cache-Control` と `Cloudflare-CDN-Cache-Control` を `no-store` に設定します。Cloudflare は、ゾーン内のキャッシュルールよりもこの 2 つを優先します。

<a id="security"></a>

## セキュリティ

トンネルは、リレーを公開のインターネット上に置きます。ほかの人を締め出しているのはアクセストークンです。[アクセストークンとリレーに接続できる範囲](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%A8%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%A7%E3%81%8D%E3%82%8B%E7%AF%84%E5%9B%B2-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)と [OAR が公開するもの](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%8C%E5%85%AC%E9%96%8B%E3%81%99%E3%82%8B%E3%82%82%E3%81%AE%E3%80%81%E3%81%97%E3%81%AA%E3%81%84%E3%82%82%E3%81%AE-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。

リレーのセッションワーカーは、このマシン上でだけ動作するソケットで接続します。公開のトンネルはすべてのパスを転送するため、リレーは、それらのパスへのリクエストで `cf-ray` か `tunnelMarkerHeaders` のいずれかを含むものに `403` を返し、ログに `[tunnel-guard]` として記録します。ログインなしでトンネル経由で届く共有リンクは影響を受けません。

<a id="troubleshooting"></a>

## トラブルシューティング

| 表示 | 対処 |
|---|---|
| ツールチップに *Cloudflare tunnel off: cloudflared is not installed*（Cloudflare トンネルはオフ：cloudflared がインストールされていません）と出る（その後にインストール方法が続く）、または `oar doctor` に `cloudflared is not installed` と出る | `cloudflared` をインストールします（[必要なもの](#requirements)を参照）。1 分以内にトンネルが起動します。 |
| `cloudflared was not found as configured (<path>)` | `cloudflaredTunnel.binary` が何も指していません。パスを直すか、キーを空にして `PATH` 上の `cloudflared` を使います。 |
| `cloudflaredTunnel.token is required when cloudflaredTunnel.mode is "managed"` | 設定ファイルにトークンを追加するか、`COPILOT_CLOUDFLARED_TOKEN` を設定します。 |
| `Tunnel: not connected (auth-or-config)` | `cloudflared` がすぐに終了し続けています。トークンと、トンネルが Cloudflare にまだ存在することを確認します。ログに `cloudflared` 自身のメッセージがあります。 |
| `Tunnel: not connected (exit:<code>)` | `cloudflared` がその終了コードで終了しました。リレーは再試行しています。ログを読んでください。 |
| トンネル経由でリレーを開いたのに、ドットが緑のまま | リレー側から見て、トンネルが接続されていません。ツールチップと `oar status` を確認します。 |
| メッセージが実行されず、キューが一時停止している | `required` が `true` で、トンネルが接続されていません。トンネルを直すか、`required` を `false` に設定します。 |
| 共有リンクで閲覧者にサインインが求められる | Cloudflare Access が妨げています。`/shared/*` と `/api/shared/*` を通すようにします。 |
| 共有ページに古い状態が表示される | キャッシュルールが `/api/shared/*` を対象にしています。削除します。 |
| セッションワーカーのパスで `403` | 想定どおりです。それらのパスはトンネル経由のトラフィックに対して閉じられています。 |
| `cloudflared` はインストールされているのに、トンネルが起動しない | リレーが `PATH` 上でそれを見つけられていない可能性があります。`binary` にフルパスを設定し、`oar restart` を実行します。 |

---

<sub>このページは <a href="https://oar.sh/ja/docs/remote-access/cloudflare-tunnel/">oar.sh/ja/docs/remote-access/cloudflare-tunnel/</a> のコピーです。ここでの変更は上書きされます。</sub>
