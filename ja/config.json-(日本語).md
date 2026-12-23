<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/config.json) · [Deutsch](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29) · **日本語** · [简体中文](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

`config.json` はリレー自身の設定ファイルです。ポート、リレーに接続できる範囲、ターンが停滞したとみなされるタイミングを決めるタイマー、任意のトンネルと[プレビューレーン](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を保持します。作成するのは `oar setup` です。セットアップが尋ねない項目は、すべて手で編集します。

Web UI で設定するもののほとんどは、このファイルにはありません。[Web UI と環境での設定](#ui-and-env)を参照してください。

<a id="location"></a>

## ファイルの場所

| インストール | パス |
|---|---|
| macOS、Linux、WSL でのグローバルインストール | `~/.oar/config.json` |
| Windows でのグローバルインストール | `%APPDATA%\oar\config.json` |
| `OAR_STATE_ROOT` を設定したグローバルインストール | そのフォルダーの `config.json` |
| git チェックアウト | チェックアウト内の `server/config.json` |

`OAR_STATE_ROOT` は、グローバルインストールの状態フォルダー全体（設定ファイル、データ、ログ）を移動します。[OAR がファイルを置く場所](https://github.com/oar-sh/oar/wiki/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#files)を参照してください。

`COPILOT_WEB_RELAY_CONFIG` は、場所に関係なくリレーを 1 つのファイルに向けます。ただし、`oar` 自身のランチャーを使わずに `node server/server.js` でリレーを起動した場合に限ります。`oar setup`、`oar start`、`oar restart` とサービスは、この変数の値にかかわらず、常にインストール自身の `config.json` を使います。[環境変数](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E5%A4%89%E6%95%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。

リレーはファイルをオーナーだけが読める状態に保ちます（macOS と Linux ではモード `0600`）。<kbd>0.9.27 で追加</kbd> ファイルにトークンは入っていません。リレーはトークンのハッシュだけを、データフォルダーの `relay-secrets.json` に保存します（[リレートークン](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#relay-token)を参照）。以前のバージョンのファイルのコピーには、まだトークンが平文で入っています。そのようなコピーはパスワードと同じように扱ってください。

<a id="writers"></a>

## 書き込むもの

- **`oar setup`** は `localhostOnly` と `port` を書き込み、ほかのキーはすべて見つけたとおりに残します。作成したファイルや、これらのキーがないファイルには、`pollIntervalMs`、`processingTimeoutMs`（`600000`）、`conversationSessionMode` も書き込みます。[`oar setup`](https://github.com/oar-sh/oar/wiki/oar-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#setup) と[初回起動](https://github.com/oar-sh/oar/wiki/%E5%88%9D%E5%9B%9E%E8%B5%B7%E5%8B%95-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#setup)を参照してください。
- **リレー**は、**Settings**（設定）からプロバイダーの CLI をインストールまたは更新したときに `cliBinaries` を書き込みます。変更するのはこのキーだけです。ファイルを JSON として読めない場合は書き込みを拒否し、その結び付けは実行中のプロセスの中だけで保持します。
- **リレー**は、起動時にファイルがなければ作成します。内容はポート `3333`、`localhostOnly: true`、`pollIntervalMs`、`conversationSessionMode` です。<kbd>0.9.28 で追加</kbd> 古いリリースから残った `features` キーは、もう削除しません（[非推奨、無視されるキー、内部用のキー](#legacy)を参照）。
- **あなた**が、任意のテキストエディターで書き込みます。

<a id="editing"></a>

## 手で編集する

ファイルは 1 つの JSON オブジェクトです。省いたキーは既定値になり、`previews` のような入れ子のブロックはまとめて 1 つとして読み込まれます。編集したら、リレーを再起動します。**リレーがファイルを読み込むのは起動時の 1 回だけです。** ファイルを保存しても、実行中のリレーが保持している内容は何も変わりません。再起動は `oar restart`（グローバルインストール）か、会話の [`︙` メニュー](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#restart)の **🌄 Restart web relay**（Web リレーを再起動）で行います。

- **不明なキー**は無視され、そのまま残ります。セットアップやリレー自身の書き込みでも残ります。
- **不正な JSON** でもリレーは止まりません。`Failed to read config.json, using defaults.` とログに出し、既定値で動作します。つまりポート 3333 と、このマシンのみです。<kbd>0.9.27 で追加</kbd> トークンは影響を受けません。このファイルには入っていないからです。もう 1 つの読み取り処理、つまりデータフォルダーを選ぶ処理は、既定のフォルダーに戻ります。リレーは壊れたファイルには触れません。
- **誤った値**はキーごとに扱われます。下の既定値は、タイマーや上限の値がないか使えないときにリレーが使う値です。トンネルとプレビューレーンはオフのままになり、理由をログに出します。リレー自体は動作し続けます。
- **1 回の実行に限り、コマンドラインがファイルより優先されます。**`node server/server.js` の `--port <number>` は `port` を上書きし、ファイルには保存されません。1 ～ 65535 の数値でない `--port` は、警告を出して無視されます。<kbd>0.9.27 で追加</kbd> `--token <value>` が読み取られるのは、まだトークンが保存されていない最初の起動のときだけで、それがリレートークンになります。それ以降は警告とともに無視されます。

> [!WARNING]
> **JSON として正しくないファイルに対して oar setup を実行しないでください**
>
> `oar setup` は、解析できないファイルをないものとして読みます。その上で新しい `config.json` で上書きするので、古いファイルのほかのキーはすべて失われます。先に JSON を直してください。手で編集するファイルは、コピーを取っておいてください。

<a id="network"></a>

## ネットワークとアクセス

| キー | 型 | 既定値 | 動作 |
|---|---|---|---|
| `authToken` | 文字列 | なし | <kbd>0.9.27 で追加</kbd> 廃止されました。起動時にここで見つかったもの（以前のバージョンのもの、または手で戻したもの）は、ハッシュとして `relay-secrets.json` に移され、ファイルから取り除かれます。手で戻したものは *The relay token was changed outside OAR* として報告されます。[リレートークン](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#relay-token)を参照してください。 |
| `port` | 数値 | `3333` | HTTP と WebSocket のポートです。1 ～ 65535 の整数です。 |
| `localhostOnly` | 真偽値 | `true` | `true` にするとリレーを `127.0.0.1` にバインドし、このマシンからだけ接続できるようにします。それ以外の値（`false`、`null`、`1`、`"yes"` を含む）では、すべてのインターフェース（`0.0.0.0`）にバインドし、LAN から接続できるようにします。オンとみなされるのは `true` とテキストの `"true"`（大文字小文字は問わない）だけです。既定値が使われるのは、キーがない場合だけです。下のトンネルには影響しません。 |
| `remotePath` | 文字列 | `""` | [リバースプロキシ](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%90%E3%83%BC%E3%82%B9%E3%83%97%E3%83%AD%E3%82%AD%E3%82%B7%E3%81%AE%E8%83%8C%E5%BE%8C%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)がリレーをサブパスで提供するときのパスのプレフィックスです（例：`/oar`）。先頭のスラッシュは補われ、末尾のスラッシュは取り除かれます。リレーは受け取ったリクエストからプレフィックスを外し、サインインの Cookie のパス、ソケットのパス、ファイルと[共有リンク](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)のアドレスにプレフィックスを付けます。 |
| `trustProxy` | Express の `trust proxy` の値 | `"loopback"` | リレーが信頼する `X-Forwarded-*` ヘッダーを設定できるプロキシです。クライアントのアドレス（レート制限、[サインインのロックアウト](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%A8%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%A7%E3%81%8D%E3%82%8B%E7%AF%84%E5%9B%B2-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#protections)、[共有のアクセスログ](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#access-log)）と、新しい共有リンクのホストとスキームは、この設定を通して読み取られるので、直接接続したクライアントはこれらを偽装できません。<kbd>0.9.27 で追加</kbd> サインイン用 Cookie に `Secure` を付けるかどうかも同様です。HTTPS を終端するプロキシの背後では、そのプロキシがここで信頼されていて `X-Forwarded-Proto: https` を送る場合にだけ付きます。既定値は、同じマシン上のプロキシやトンネルに適しています。別のホストのプロキシがリレーに転送する場合は、ホップ数（`1`）、アドレスやサブネット（`"10.0.0.0/8"`）、またはそれらのリストを使います（[リバースプロキシ](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%90%E3%83%BC%E3%82%B9%E3%83%97%E3%83%AD%E3%82%AD%E3%82%B7%E3%81%AE%E8%83%8C%E5%BE%8C%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#trustproxy)）。 |
| `allowedOrigins` | 文字列の配列 | `[]` | <kbd>0.9.11 で追加</kbd> リレー自身のオリジンに加えて、ライブの Socket.IO 接続が受け付け、<kbd>0.9.27 で追加</kbd> サインイン用 Cookie で書き込みができるブラウザーのオリジン（スキーム、ホスト、既定以外のポート。例：`"https://relay.example.com"`）です。`Host` ヘッダーを書き換えるプロキシで必要です。[リバースプロキシ](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%90%E3%83%BC%E3%82%B9%E3%83%97%E3%83%AD%E3%82%AD%E3%82%B7%E3%81%AE%E8%83%8C%E5%BE%8C%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#allowedorigins)を参照してください。 |
| `publicHostnames` | 文字列の配列 | `[]` | リレー自体に到達するホスト名です。プレビューレーンは、これらのいずれか（および `localhost` と `127.0.0.1`）を使う `previews.publicBaseUrl` を拒否します。これにより、プレビューしたアプリがリレーとサインインの Cookie を共有することはありません。 |
| `tunnelMarkerHeaders` | 文字列の配列 | `[]` | [トンネル](https://github.com/oar-sh/oar/wiki/Cloudflare-Tunnel-%E7%B5%8C%E7%94%B1%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)のエッジがトラフィックに付け加える追加のヘッダー名です。`cf-ray` かこれらのヘッダーのいずれかを含むリクエストは、セッションワーカーのパス（自分のエージェントのワーカーが使うソケットで、このマシン上でだけ動作します）に到達できません。`cf-ray` は常にリストに入っています。カンマ区切りの文字列も使えます。環境変数 `COPILOT_TUNNEL_MARKER_HEADERS`（カンマ区切り）の名前はこれらに追加されます。ここを空のリストにしても、それらは無効になりません。 |
| `pushVapidSubject` | 文字列 | `mailto:copilot-remote@example.com` | リレーが Web Push のリクエストとともにプッシュサービスに送る連絡先アドレスです（[通知](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%83%E3%82%B7%E3%83%A5%E9%80%9A%E7%9F%A5-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)）。自分の `mailto:` アドレスに設定してください。 |
| `sharedPresenceMaxPerConversation` | 数値 | `200` | 1 つの[共有した会話](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#watchers)のリンクで数えるライブの閲覧者の最大数です。1 以上です。上限に達すると、最も長くアイドル状態の閲覧者が外され、空きが作られます。 |
| `sharedPresenceMaxGlobal` | 数値 | `5000` | 数えるライブの共有リンク閲覧者の合計の最大数です。ルールは同じです。会話ごとの上限より低くなることはありません。 |

最初の接続、トークン、LAN アクセスについては、[初回起動](https://github.com/oar-sh/oar/wiki/%E5%88%9D%E5%9B%9E%E8%B5%B7%E5%8B%95-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。

<a id="turns"></a>

## ターンとタイマー

| キー | 型 | 既定値 | 動作 |
|---|---|---|---|
| `processingTimeoutMs` | 数値（ミリ秒） | `600000` | ワーカーから動作の兆候がないまま、リレーがターンをキューに戻すまでの時間です。ターンの長さの上限ではありません。0 以下の値では既定値が使われます。[ターンが停滞したとき](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%AD%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#stuck)を参照してください。 |
| `maxRequeueRetries` | 数値 | `5` | 1 つのメッセージを試行できる回数です。これを超えると最終的に失敗します。1 以上です。[キューへの戻し](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%AD%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#requeue)を参照してください。 |
| `openaiImageGenerateTimeoutMs` | 数値（ミリ秒） | `180000` | <kbd>0.9.25 で追加</kbd> [OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#image-failures) のターンが、OpenAI が新しい画像を作るのを待つ時間です。プレビューのストリームも含みます。この時間を過ぎるともう一度だけ試し、それでも応答がなければ打ち切ります。`300000` を超えると、Node の HTTP クライアントが先にリクエストを終わらせることがあります。応答のヘッダーを待つのは最大 5 分です。0 以下の値では既定値が使われます。リレーの起動時に読み込まれます。 |
| `openaiImageEditTimeoutMs` | 数値（ミリ秒） | `300000` | <kbd>0.9.25 で追加</kbd> 編集の場合の同じ設定です。編集とは、画像を添付したターン、または生成した画像を使うターンです。 |
| `contextIndicatorMode` | `"default"` または `"bar"` | `"default"` | 入力欄が[コンテキスト](https://github.com/oar-sh/oar/wiki/%E3%82%B3%E3%83%B3%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#indicator)の埋まり具合を、上端に沿った線でどう表示するかです。`default` は全幅の線で、コンテキストが埋まるにつれて色が緑から赤に変わります。`bar` は同じ線が、使用したコンテキストの割合まで左から伸びます。それ以外の値は、大文字小文字にかかわらず `default` になります。 |

ターンの最大時間、バックグラウンドタスクのタイムアウト、停滞の監視はここにはありません。[ターンが停滞したとき](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%AD%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#stuck)を参照してください。

<a id="restart"></a>

## 再起動とシャットダウン

リレー自身の再起動（[**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#restart)、`oar restart`）の動作を決めるキーは、ここにはありません。[再起動と再開](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。

0.9.28 より前は、`restartShutdownTimeoutMs`、`restartGracefulTimeoutMs`、`restartSpawnTimeoutMs`、`restartRebindTimeoutMs`、`restartReadyCooldownMs`、`restartMaxAttempts`、`restartRetryBackoffMs` がセッションの Copilot CLI の再起動を調整していました。これを使っていたのは削除された拡張機能エンジンだけです。現在は警告なしに無視されるので、削除してかまいません。

<a id="memory"></a>

## メモリ <kbd>0.9.19 で追加</kbd>

| キー | 型 | 既定値 | 動作 |
|---|---|---|---|
| `heapLimitMb` | 数値（MB） | RAM の 60%、2,048〜8,192 | リレーのヒープ上限です。512 以上の整数で指定します。リレーのどの起動方法でも読み込まれます：`oar start`、systemd サービス、Windows の自動起動。次回の起動から有効です。512 以上の整数でない値はログに 1 行残して無視され、マシンの RAM、またはコンテナーのメモリ制限を超える値は、その大きさまで下げられます。`NODE_OPTIONS` の `--max-old-space-size`、または `server.js` を起動する `node` のコマンドラインにあるものが優先されます。[リレーのメモリ不足](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#out-of-memory)を参照してください。 |

<a id="workspace"></a>

## ワークスペースとデータ

| キー | 型 | 既定値 | 動作 |
|---|---|---|---|
| `workspaceRootAllowList` | 文字列の配列 | 未設定 | [会話を開始できる](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#folder)絶対パスのフォルダーです。その中にあるものもすべて含みます。未設定または空の場合は、存在する任意のフォルダーを許可します。存在するフォルダーでない要素は、ログに出して除外します。環境変数 `COPILOT_WORKSPACE_ROOT_ALLOW_LIST` が設定されていれば、そちらが優先されます。[チャットを開始できる場所の制限](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#allow-list)を参照してください。 |
| `pipelineRoot` | string | 未設定 | <kbd>0.9.45 で追加</kbd> [パイプラインフォルダー](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#folder)です。既存のフォルダーの絶対パス（例：`/home/dev/pipelines`。Windows ではドライブレターかネットワーク共有付き）で、パイプラインのスクリプトのステップ、プレースホルダーを含むエグゼキューターの作業フォルダー、ミラーファイルは、ワークスペースのルートの代わりにこの中になければなりません。未設定ならワークスペースのルートです。**Settings → Security → Pipeline folder**（設定 → セキュリティ → パイプラインフォルダー）が書き込み、すぐに適用します。手で編集した場合は次回の起動時に読まれます。環境変数 `COPILOT_PIPELINE_ROOT` が設定されていれば、そちらが優先されます。 |
| `dataDir` | 文字列 | サーバーの隣の `data/` | データベースとリレーのロックファイル、<kbd>0.9.17 で追加</kbd> [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#folder-and-session) のチャットの Claude Code の状態である `deepseek-claude` を置く場所です。相対パスは `config.json` を含むフォルダーを基準にします。アップロードもこれに従い、その中の `uploads/` に置かれます。アップロードをサーバーの隣の `uploads/` に置くのは、`COPILOT_WEB_RELAY_DATA_DIR` を使わず、既定のサーバーの隣の `data/` を使うリレーだけです。`COPILOT_WEB_RELAY_DATA_DIR` が設定されていれば、そちらが優先されます。`oar start`、`oar restart`、Linux の systemd サービスは常にこの変数を設定する（`~/.oar/data`、`%APPDATA%\oar\data`、または自分で設定した値）ので、そのように起動したリレーではこのキーは効果がありません。このキーは、直接起動するチェックアウト向けです。Windows の起動時のランチャーが固定するのは設定ファイルだけで、この変数は固定しません。 |

<a id="db-backups"></a>

## データベースのバックアップ <kbd>0.9.20 で追加</kbd>

リレーは、新しいバージョンを初めて起動したとき、マイグレーションの前にデータベースをバックアップします。[バックアップ](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#backup)を参照してください。キーは 1 つのオブジェクト `dbBackups` にまとめられています。

```json
{
  "dbBackups": { "enabled": true, "keep": 2 }
}
```

| キー | 型 | 既定値 | 動作 |
|---|---|---|---|
| `dbBackups.enabled` | 真偽値 | `true` | `false` にすると、新しいバージョンの起動時のバックアップを止めます。`oar backup` は引き続き使えます。`true` と `false` 以外の値は `true` として扱われ、ログに 1 行記録されます。 |
| `dbBackups.keep` | 数値 | `2` | リレー自身のバックアップをいくつ残すかです。1 以上の整数です。それ以外の値では 2 が使われ、ログに 1 行記録されます。削除されるのは、リレー自身が書き込んだファイルだけです。 |
| `dbBackups.dir` | 文字列 | 状態フォルダーの `backups/`。git チェックアウトでは `server/backups/` | 別のバックアップフォルダーを絶対パスで指定します。相対パスは拒否されます。その場合バックアップは書き込まれず、ログ、**ℹ️ About OAR**（OAR について）、`oar doctor` がその理由を示します。データフォルダー自体に書き込まれることはありません。状態フォルダーの外にあるフォルダーは、`oar uninstall --purge` でも削除されません。 |

<a id="providers"></a>

## プロバイダーの CLI

| キー | 型 | 既定値 | 動作 |
|---|---|---|---|
| `cliBinaries` | オブジェクト | リレーが書き込む | プロバイダーごとの CLI のパスです（`claude` と `grok`）。**Settings** からのインストールでパスが確定したときにリレーが書き込み、次の起動時にこれを使って同じプログラムを再び見つけます。パスを手で設定することもできます。実行可能ファイルでない要素は、ログに出して無視されます。それ以外の名前は、`copilot` も含めて使われません。 |
| `sdkPath` | 文字列 | 自動検出 | Copilot SDK の `index.js` へのパスです。インストール済みの Copilot CLI の検索が省かれるのは、`sdkPath` と `cliPath` の両方が設定されているときだけです。単独で設定した場合は、Copilot のワーカーが受け取る SDK のバージョンも決めます。ワーカーについては、リレーの環境にある `COPILOT_SDK_PATH` が両方より優先されます。 |
| `cliPath` | 文字列 | 自動検出 | Copilot CLI のランタイムのエントリ（`app.js`）へのパスです。`sdkPath` と一緒に、リレー自身がランタイムを使うときに使います。ワーカーはこれを受け取りません。ワーカーは自分の SDK フォルダーの隣にある `app.js` を起動します。 |
| `sdkVersion` | 文字列 | 見つかった最新のもの | `1.0.63` のような正確なバージョンです。インストール済みの Copilot CLI の検索で、そのバージョンだけを受け付けます。`sdkPath` と `cliPath` の両方が設定されている場合は無視されます。 |

これらのキーが関係するのは、リレーがインストール済みの Copilot CLI と直接やり取りする場合です。たとえば[既存の Copilot セッションの取り込み](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#import)やモデルの一覧の取得です。検索では Copilot CLI のパッケージキャッシュを探します（`COPILOT_PKG_DIR` で、最初に探すフォルダーを 1 つ追加できます）。[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) を参照してください。

<a id="previews"></a>

## プレビュー

`previews` ブロックは[プレビューレーン](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#config)を有効にします。プレビューレーンは専用のポートとホスト名を持つ 2 つ目のリスナーで、ローカルの開発サーバーとフォルダーを公開します。セットアップ、ホスト名、前段のプロキシについては、[preview ツールのページ](https://github.com/oar-sh/oar/wiki/preview-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#setup)にあります。

| キー | 型 | 既定値 | 動作 |
|---|---|---|---|
| `previews.enabled` | 真偽値 | `false` | レーンを有効にします。有効とみなされるのは `true` だけです。 |
| `previews.port` | 数値 | リレーの `port` + 1 | プレビューのリスナーのポートです。1024 以上で、リレーのポート以外にします。`0` にすると、起動のたびに空いているポートを選びます。 |
| `previews.bindHost` | 文字列 | `127.0.0.1` | リスナーがバインドするアドレスです。ループバック以外のアドレスには `previews.allowPublicBind` が必要です。 |
| `previews.allowPublicBind` | 真偽値 | `false` | ループバック以外の `previews.bindHost` を許可します。その場合、すべてのプレビューに、前段のプロキシを通さずにネットワークから到達できるようになります。 |
| `previews.publicBaseUrl` | 文字列 | なし | レーンの公開 `http(s)` アドレスです。プレビューが有効なときは必須です。ホスト名はリレーのものと異なる必要があります（`publicHostnames` を参照）。末尾のスラッシュは取り除かれます。 |
| `previews.allowedTargetHosts` | 文字列の配列 | `[]` | このマシン以外に、ポートのプレビューが向けられるホストです。たとえばコンテナーや VM のアドレスです。 |
| `previews.maxLive` | 数値 | `8` | リレー全体で同時に存在できるプレビューの最大数です。0 以上の整数でない値では 8 が使われます。<kbd>0.9.32 で追加</kbd> `0` は新しいプレビューを作らないことを意味します。以前は 8 を意味していました。これは **Settings → Previews**（設定 → プレビュー）の **Maximum live previews**（ライブプレビューの上限）の初期値にすぎません。そのスライダーを保存すると、スライダーが優先されます。 |

プレビューが有効なときにこれらのルールのいずれかを満たさないと、リレーは理由とともに `PREVIEW LANE disabled` とログに出し、レーンをオフのままにして動作を続けます。

次の環境変数は、対応するキーを上書きします。`COPILOT_PREVIEWS_ENABLED`（`1`、`true`、`0`、`false`）、`COPILOT_PREVIEWS_PORT`、`COPILOT_PREVIEWS_BIND_HOST`、`COPILOT_PREVIEWS_PUBLIC_BASE_URL`、`COPILOT_PREVIEWS_ALLOWED_TARGET_HOSTS`（カンマ区切り）です。

<a id="tunnels"></a>

## トンネル

ネットワークの外からリレーに到達するためのトンネルは 2 種類あります。互いに独立していて、同時に動かせます。どちらも既定ではオフで、必須の値が欠けている管理対象のトンネルはオフのままになり、理由をログに出します。

<a id="ssh-tunnel"></a>

### sshTunnel

自分のサーバーへのリバース SSH トンネルです。[SSH トンネル](https://github.com/oar-sh/oar/wiki/SSH-%E3%83%88%E3%83%B3%E3%83%8D%E3%83%AB%E7%B5%8C%E7%94%B1%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。

| キー | 型 | 既定値 | 動作 |
|---|---|---|---|
| `sshTunnel.mode` | `"disabled"` または `"managed"` | `"disabled"` | `managed` にすると、リレーがトンネルを実行し、再起動します。 |
| `sshTunnel.required` | 真偽値 | `false` | 管理対象のトンネルが接続されていない間（最初に接続する前や、必須の値が欠けている場合を含む）、リレーはキューからメッセージを取り出すのを一時停止します。 |
| `sshTunnel.user` | 文字列 | なし | サーバー上の SSH ユーザーです。管理対象の場合は必須です。 |
| `sshTunnel.host` | 文字列 | なし | サーバーのホスト名またはアドレスです。管理対象の場合は必須です。 |
| `sshTunnel.remotePort` | 数値 | なし | サーバー上で開くポートです（1 ～ 65535）。管理対象の場合は必須です。 |
| `sshTunnel.remoteBind` | `"loopback"` または `"public"` | `"loopback"` | リモートのポートをサーバー自身でだけ開くか、サーバーのすべてのインターフェースで開くかです。`localhostOnly` とは独立しています。 |
| `sshTunnel.command` | 文字列 | `ssh` | SSH のプログラムです。`PATH` 上の名前か絶対パスを使います。相対パスは、リレーのプログラムのフォルダーを基準にします。 |
| `sshTunnel.identityFile` | 文字列 | なし | 使用する秘密鍵です。`~` は展開されます。指定しない場合、SSH はエージェントか既定の鍵を使います。 |
| `sshTunnel.autoReclaimPort` | 真偽値 | `true` | リモートのポートがすでに使われているとき、サーバー上でクリーンアップを実行して再試行します。オフになるのは `false` のときだけです。 |
| `sshTunnel.reclaimStaleSshSessions` | 真偽値 | `false` | そのクリーンアップの一部として、サーバー上で何も実行していない自分の SSH セッションも終了します。 |
| `sshTunnel.remoteCleanupCommand` | 文字列 | 組み込み | 組み込みのものの代わりにサーバー上で実行する、自分のクリーンアップコマンドです。 |

<a id="cloudflared-tunnel"></a>

### cloudflaredTunnel

Cloudflare の `cloudflared` を実行します。これは自分でインストールするもので、OAR には同梱されていません。[Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Cloudflare-Tunnel-%E7%B5%8C%E7%94%B1%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) を参照してください。

| キー | 型 | 既定値 | 動作 |
|---|---|---|---|
| `cloudflaredTunnel.mode` | `"disabled"` または `"managed"` | `"disabled"` | `managed` にすると、リレーが `cloudflared` を実行します。`COPILOT_CLOUDFLARED_MODE` で上書きされます。 |
| `cloudflaredTunnel.required` | 真偽値 | `false` | 管理対象のトンネルが接続されていない間（必須の値が欠けている場合を含む）、リレーはキューからメッセージを取り出すのを一時停止します。 |
| `cloudflaredTunnel.token` | 文字列 | なし | 自分の Cloudflare トンネルのトークンです。管理対象の場合は必須です。`COPILOT_CLOUDFLARED_TOKEN` で上書きされます。 |
| `cloudflaredTunnel.binary` | 文字列 | `cloudflared` | プログラムです。絶対パスか、`PATH` 上で探す名前で指定します。`COPILOT_CLOUDFLARED_BINARY` で上書きされます。 |
| `cloudflaredTunnel.extraArgs` | 文字列の配列 | `[]` | `cloudflared tunnel run --token <token>` の後に追加する引数です。 |

<a id="ui-and-env"></a>

## Web UI と環境での設定

**Web UI での設定はこのファイルにはありません。** プロバイダーのスイッチとキー、モデルの一覧、[ターンの最大時間とバックグラウンドタスクのタイムアウト](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#general)は、データフォルダーにあるリレーのデータベースに保存されます。ファイルが保持するのは、データベースを開く前にリレーが必要とするもの（データフォルダー、ポート、トークン）と、マシンに関する事実（CLI のパス、トンネル）です。UI がファイルに書き込むのは `cliBinaries` だけです。<kbd>0.9.17 で追加</kbd> DeepSeek のキーもここにはありません。DeepSeek の API キー、ベース URL、予算は、**Settings → Providers → DeepSeek**（設定 → プロバイダー → DeepSeek）からデータベースに保存されます。

**環境変数。** 完全な一覧は[環境変数](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E5%A4%89%E6%95%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)にあります。キーに対応する変数がある場合、変数がファイルより優先されます。該当するのは `COPILOT_WEB_RELAY_DATA_DIR`（`dataDir`）、`COPILOT_WORKSPACE_ROOT_ALLOW_LIST`、`COPILOT_CLOUDFLARED_*`、`COPILOT_PREVIEWS_*`（それぞれのセクションに記載）です。`COPILOT_TUNNEL_MARKER_HEADERS` は例外で、その名前は `tunnelMarkerHeaders` に追加されます。1 回の実行に限り、`--port` のオプションがその両方より優先されます。`COPILOT_WEB_RELAY_CONFIG` 自体については、[ファイルの場所](#location)で説明しています。

<a id="example"></a>

## 例

値はすべて架空のものです。使わないブロックは削除してください。

```json
{
  "port": 3333,
  "localhostOnly": false,
  "remotePath": "",
  "trustProxy": "loopback",
  "allowedOrigins": [],
  "publicHostnames": ["relay.example.com"],
  "tunnelMarkerHeaders": ["x-edge-request-id"],
  "processingTimeoutMs": 600000,
  "maxRequeueRetries": 5,
  "contextIndicatorMode": "bar",
  "workspaceRootAllowList": ["/home/dev/projects", "/srv/sites"],
  "dataDir": "data",
  "cliBinaries": {
    "claude": "/home/dev/.local/bin/claude",
    "grok": "/home/dev/.grok/bin/grok"
  },
  "previews": {
    "enabled": true,
    "port": 3334,
    "bindHost": "127.0.0.1",
    "allowPublicBind": false,
    "publicBaseUrl": "https://preview.example.com",
    "allowedTargetHosts": [],
    "maxLive": 8
  },
  "sshTunnel": {
    "mode": "managed",
    "required": false,
    "user": "ubuntu",
    "host": "vps.example.com",
    "remotePort": 4444,
    "remoteBind": "loopback",
    "identityFile": "~/.ssh/id_ed25519"
  },
  "cloudflaredTunnel": {
    "mode": "disabled",
    "token": "",
    "binary": "cloudflared",
    "extraArgs": []
  }
}
```

<a id="legacy"></a>

## 非推奨、無視されるキー、内部用のキー

ファイルにこれらのキーがあっても、残しておいても削除してもかまいません。

| キー | 内容 |
|---|---|
| `features` | 0.9.28 以降は無視されます。このキーが保持していたスイッチは常にオンです。キーにまだオフと書かれているリレーは、起動時にそのことをログに 1 回記録します。以前のバージョンは、これをデータベースにコピーしてファイルから削除していました。[Features](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#features) を参照してください。 |
| `sshTunnel.enabled`、`cloudflaredTunnel.enabled` | `mode` の古い形式です。`true` は `managed` を意味し、`mode` が `disabled` でも `managed` でもない場合にだけ読み込まれます。 |
| `pollIntervalMs` | 新しいファイルに書き込まれますが、リレーは読み込みません。効果はありません。 |
| `conversationSessionMode` | `isolated` または `shared` です。新しいファイルに書き込まれます。リレーは値を各セッションのレコードに保存し、ステータスで報告しますが、OAR のどの部分もどちらの値でも動作は変わりません。あなたにとって効果はありません。 |
| `cliPort`、`model` | 0.9.28 以降は警告なしに無視されます。手で起動するスタンドアロンモードが読み込んでいましたが、そのモードは削除されました。`cliPort` があっても、プレビューレーンがそのポートを避けることはなくなりました。 |
| `restartShutdownTimeoutMs`、`restartGracefulTimeoutMs`、`restartSpawnTimeoutMs`、`restartRebindTimeoutMs`、`restartReadyCooldownMs`、`restartMaxAttempts`、`restartRetryBackoffMs` | 0.9.28 以降は警告なしに無視されます。[再起動とシャットダウン](#restart)を参照してください。 |
| `host` | セッションワーカーだけが、使用するアドレスを組み立てるために読み込みます。リレー自身のリスナーは無視します（`localhostOnly` を参照）。省いてください。 |

---

<sub>このページは <a href="https://oar.sh/ja/docs/reference/config-json/">oar.sh/ja/docs/reference/config-json/</a> のコピーです。ここでの変更は上書きされます。</sub>
