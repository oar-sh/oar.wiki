<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/GitHub-Copilot) · [Deutsch](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29) · **日本語** · [简体中文](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

GitHub Copilot は、リレーのホストでサインイン済みの Copilot CLI を使います。<kbd>0.9.30 で追加</kbd> ほかのプロバイダーと同じようにスイッチがあります。使用中だったリレーではオンのままで、新しいリレーでは Copilot CLI がインストールされ、一度実行されているときだけオンで始まります（[Copilot のオンとオフ](#switch)を参照）。各会話は、Copilot CLI に付属する SDK で動くヘッドレスワーカーで実行されます。軌道修正、[バックグラウンドタスクのパネル](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#panel)、[複数選択の質問](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#several)が使えます。

自分のキーで使う OpenAI と OpenAI Image も同じワーカーで動くため、このページの CLI とワーカーに関する部分はそれらにも当てはまります。キーとモデルについては [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) のページを参照してください。

<a id="needs"></a>

## 必要なもの

- **Copilot CLI**：リレーのホストにインストールし、サインインしておきます。[**Settings → Providers → Copilot**](#install)（設定 → プロバイダー → Copilot）からインストールするか、`npm install -g @github/copilot` でインストールし、リレーのホストのターミナルで `copilot` を一度実行してサインインします。GitHub アカウントには、Copilot CLI を含む Copilot プランが必要です。OpenAI と OpenAI Image のチャットには、CLI がインストールされ一度実行されていることが必要ですが、サインインは不要です。
- **Copilot CLI 1.0.113 以降。** <kbd>0.9.33 で追加</kbd> Copilot SDK は 1.0.113 でセッションの設定方法を変えており、OAR はその方式だけを扱います。古い CLI では、Copilot、OpenAI、OpenAI Image のターンが *The installed Copilot SDK … is older than 1.0.113, which this OAR needs. Update the Copilot CLI …* で失敗し、モデル一覧とセッションのインポートも同じメッセージで止まります。[**Settings → Providers → Copilot**](#install) の **Update**（更新）で更新するか、リレーのホストで `copilot update` を実行してから、もう一度送信してください。リレーの再起動は不要です。
- **リレーの再起動は不要。** <kbd>0.9.28 で追加</kbd> リレーは Copilot、OpenAI、OpenAI Image の会話のワーカーが起動するたびに CLI のランタイムを探します。そのため、リレーの実行中にインストールまたは更新した CLI は、次のチャットで使われます。
- **サインイン済みの GitHub CLI（`gh`）**（任意）：[**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#copilot)（使用状況の確認）の Copilot カードにだけ必要です。代わりに `GH_TOKEN` または `GITHUB_TOKEN` のトークンでもかまいません。

<a id="install"></a>

### 設定から CLI をインストール・更新する <kbd>0.9.28 で追加</kbd>

[**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#copilot) の一番上にある **GitHub Copilot CLI** の行には、CLI がインストールされているか、そのバージョン、場所が表示されます。ボタンは状態によって変わります。

| ボタン | 表示されるとき | 動作 |
|---|---|---|
| **Install**（インストール） | CLI が見つからない | 実行するコマンドと書き込み先のフォルダーを示して確認を求めます。Linux と macOS では GitHub のインストールスクリプト（`curl -fsSL https://raw.githubusercontent.com/github/copilot-cli/main/install.sh \| bash`）を実行し、`copilot` を `~/.local/bin` に置きます。Windows では `npm install -g @github/copilot` を実行します。 |
| **Update**（更新） | CLI が見つかった | 確認を求めてから、`copilot update` を実行します。 |
| **Cancel**（キャンセル） / **Dismiss**（閉じる） | 実行中 / 実行の終了後 | 実行を止めます / 結果を消します。 |

- **確認済みのダウンロードだけ。** Linux と macOS では、スクリプトがダウンロードをリリースのチェックサムファイルと照合しない限り、何もインストールされません。そのために、リレーのホストには `sha256sum` か `shasum` が必要です。照合が行われなかった場合、インストールは失敗し、以前の `copilot` はそのまま残ります。Windows では、npm がパッケージをレジストリの整合性ハッシュと照合します。
- **ターミナルなし、プロファイルの編集なし。** スクリプトはターミナルなしで実行されるため、シェルのプロファイルの編集を求めることはありません。リレーは、`~/.local/bin` が `PATH` に含まれていなくても、そこにある `copilot` を見つけます。
- **初回の実行。** SDK は CLI を初めて実行したあとにしか存在しません。インストールや更新のあと、リレーは `copilot --version` を一度実行します。これで CLI が展開されるため、数秒かかることがあります。リレーは、その後に SDK が見つかった場合にだけ実行が完了したと見なします。それ以降に開始した Copilot のチャットは、その SDK を使います。
- **別の方法でインストールしたコピー。** `copilot update` は CLI のインストール先のフォルダーではなく、ユーザーのキャッシュに書き込みます。そのため、npm や Homebrew でインストールした CLI や、システムのフォルダーにインストールした CLI でも **Update** が使えます。そうしたコピーをパネルから再インストールしたり削除したりはできず、行にもそう表示されます。リレーの `PATH`、`~/.local/bin`、`/usr/local/bin`、Windows では `%APPDATA%\npm` のどこにもない `copilot` は、インストールされていないものとして表示され、**Install** を押すと、ログインとキャッシュを共有する 2 つ目のコピーが追加されます。
- **ログインはターミナルで。** パネルではサインインしません。リレーのホストのターミナルで `copilot` を一度実行し、そのログイン手順に従ってください。

出力は **Install log**（インストールログ）としてパネルに流れ、ほかのデバイスからも見られます。[プロバイダーの CLI のインストールと更新](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%83%90%E3%82%A4%E3%83%80%E3%83%BC%E3%81%AE%E6%A6%82%E8%A6%81-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#cli)も参照してください。

<a id="finding"></a>

### OAR が CLI を見つける方法

ワーカーは、Copilot CLI に付属するランタイムを動かします。CLI のバージョンフォルダーの 1 つにある `copilot-sdk` フォルダーです。リレーは Copilot のために何もダウンロードしません。次のフォルダーを探し、見つかった中で最新のバージョンを使います。

| システム | フォルダー |
|---|---|
| Linux | `~/.cache/copilot/pkg`、`~/.copilot/pkg`、次に `~/.local/share/copilot/pkg` |
| macOS | `~/Library/Caches/copilot/pkg`、`~/.copilot/pkg`、次に `~/Library/Application Support/copilot/pkg` |
| Windows | `%LOCALAPPDATA%\copilot\pkg`、次に `~/.copilot/pkg` |

Linux では、`XDG_CACHE_HOME` と `XDG_DATA_HOME` を設定していれば、フォルダーはそれに従います。探すフォルダーを追加するには `COPILOT_PKG_DIR` を、ランタイムの `copilot-sdk` ディレクトリを直接指定するには `COPILOT_SDK_PATH` を設定します。0.9.28 より前は、macOS で `~/Library/Application Support/copilot/pkg` を探していましたが、CLI はそこにバージョンを置きません。

何も見つからない場合、ワーカーは起動せず、ターンは探したフォルダーを示すメッセージで失敗します。

```text
Copilot SDK not found. Install the GitHub Copilot CLI and run it once (copilot --version); no relay restart is needed. Looked in: …
```

<a id="switch"></a>

## Copilot のオンとオフ <kbd>0.9.30 で追加</kbd>

[**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#copilot)（設定 → プロバイダー → Copilot）の一番上にある **Enable GitHub Copilot**（GitHub Copilot を有効にする）は、ほかのプロバイダーのスイッチと同じようにこのプロバイダーをオンとオフに切り替えます。その下の行に、どちらの状態かが表示されます。

```text
Copilot is on: its models are in New Chat. It runs on the GitHub Copilot CLI and its login on the relay host.
Copilot is off: its models are not in New Chat, and Copilot chats take no messages until it is switched on again.
```

- **0.9.30 への更新後**、使用中だったリレー（会話があるか、自分で変更した設定がある）では Copilot はオンのままです。何も変わりません。
- **新しいリレー**は、初回起動時に一度だけ決めます。Copilot CLI がインストールされていて一度実行されている、つまりそのバージョンフォルダーが CLI の[パッケージキャッシュ](#finding)に展開されている（`copilot --version` でそうなります）ときはオン、そうでなければオフです。`COPILOT_SDK_PATH` はこの判定に含まれません。後から CLI をインストールしてもオンにはなりません。そのとき CLI の行には *Switch Copilot on above to use it.*（使うには上で Copilot をオンにしてください。）と表示されます。必要なのは、ここでオンにすることだけです。
- <kbd>0.9.31 で追加</kbd> 0.9.31 以降のいずれかの起動時に、使用中のリレーで Copilot をオンのままにする**データベースの更新が失敗した場合**、後の起動でその更新が適用されるか、ここでオンにするまで、Copilot はオフのままです。リレーのログには *migration 0043 failed* と表示されます。その間、CLI の状態からスイッチが決められることはありません。
- **オンにする**と、Copilot のモデル一覧をもう一度読み込みます。

Copilot がオフの間は、次のようになります。

- [**New Chat**](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#provider) に表示されず、そのモデルはモデル一覧と [**🤗 Select Models**](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#select-models) からなくなり、[**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#copilot) に Copilot タブがありません。
- リレーは、起動時にも CLI のインストール後にも、[Copilot のセッションの取り込み](#import)や Copilot のモデル一覧の読み込みを行いません。
- Copilot のチャットは履歴を保ちますが、メッセージを受け付けません。入力欄は *Copilot is switched off on this relay. Switch it on in Settings → Providers → Copilot to continue this chat.*（このリレーでは Copilot がオフになっています。このチャットを続けるには、Settings → Providers → Copilot でオンにしてください。）と表示してロックされ、ボタンは **Copilot settings**（Copilot の設定）になります。エージェントの `send` は `409 COPILOT_SWITCHED_OFF` で拒否されます。ほかの方法（スケジュール、リレーイベント、プランカードのアクション、再開されたターン）でキューに入ったメッセージや、すでにキューに入っていたメッセージは、同じ案内と **Copilot settings** ボタンを表示して失敗します。Copilot をオンにして、メッセージをもう一度送信してください。別のプロバイダーに移されるものはありません。
- オフの間は Copilot のワーカーは起動しません。リレーの起動時も、Copilot のチャットのアーカイブを解除したときも、手動での起動時も起動せず、手動の起動は `409 COPILOT_SWITCHED_OFF` で拒否されます。代わりに、そのチャットの待機中のメッセージがスイッチの案内とともに失敗します。<kbd>0.9.31 で追加</kbd> これは、スイッチがオフになる直前に受け取ったメッセージにも当てはまります。また、更新後にリレーが置き換える Copilot のワーカーは停止され、再び起動されることはありません。
- <kbd>0.9.31 で追加</kbd> [**Delete**](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%AA%E3%82%B9%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#delete) は、Copilot を起動せずに Copilot のチャットを削除します。そのセッションは Copilot CLI のセッションフォルダーに残ります。Copilot からチャットの履歴を再読み込みする操作は、理由を示して拒否されます。
- <kbd>0.9.31 で追加</kbd> Copilot のチャットでの [`/compact`](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%91%E3%82%AF%E3%83%88%E5%8C%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#refused) は、理由を示して拒否されます。何も作成もアーカイブもされません。ほかのプロバイダーのチャットのコンパクト化には影響しません。
- チャットが開いていないとき、入力欄は自分からチャットを始めません。ボタンは **New chat**（新しいチャット）になり、New Chat を開きます。そこでプロバイダーを選びます。
- 0.9.30 以降の[ペアリングしたリレー](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)とそのエージェントには、Copilot は設定されていないものとして見えます。まだ 0.9.29 のリレーでは設定済みとして表示されますが、Copilot での [`create_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#create-session) はやはり拒否され、何も作成されません。

[OpenAI と OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) には独自のスイッチがあります。この 2 つには Copilot CLI のインストールが必要ですが、Copilot のスイッチもそのログインも必要ありません。CLI がない間、**OpenAI** のサブタブには *Needs the GitHub Copilot CLI: OpenAI chats run in its worker. No Copilot login is needed.*（GitHub Copilot CLI が必要です。OpenAI のチャットはそのワーカーで動きます。Copilot へのログインは不要です。）と **Install**（インストール）ボタンが表示されます。

<a id="worker"></a>

## Copilot の動作

Copilot の会話にはそれぞれ、リレーのホスト上に専用のワーカープロセスがあり、ターミナルなしで Copilot CLI のランタイムを動かします。次の機能が使えます。

- <kbd>0.9.3 で追加</kbd> [**Steer**](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A1%8C%E4%B8%AD-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#sending)（軌道修正）：ターン中に送ったメッセージは、実行中のターンに入ります。質問カードや承認が開いているとき、ターンがコンパクト化中のとき、ツール呼び出しの実行中は、ボタンが **Queue**（キューに入れる）と表示されます。
- <kbd>0.9.3 で追加</kbd> バックグラウンドエージェントとデタッチされたシェルが入力欄の[タスクパネル](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#panel)に表示され、それぞれの **Stop**（停止）が機能します。返信の **Stop** は返信だけを終了し、バックグラウンドエージェントはそれぞれの **Stop** の下で動き続けます。
- <kbd>0.9.3 で追加</kbd> 複数選択の質問：モデルは質問を複数選択にでき、選択肢カードには **Select several**（複数選択）スイッチがあります。カードは回答を 8 時間待ちます。
- ツールとしての [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)。[`preview`](https://github.com/oar-sh/oar/wiki/preview-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) については、リレーのプレビュー API の呼び出し方がエージェントに伝えられます。
- ネイティブの plan モードと autopilot モード：*plan* は読み取り専用でない操作をすべて拒否し、*ask* はそうした操作の前に毎回確認します。[リレーモード](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。
- コンテキストウィンドウの 80% でのバックグラウンドのコンパクト化と、95% でのブロックするコンパクト化。[コンパクト化](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%91%E3%82%AF%E3%83%88%E5%8C%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。
- 無出力が 120 秒（モデルへのリクエスト中は 300 秒、ツールの実行中は 30 分）続くとターンを失敗にする無出力の監視。[ターンとキュー](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%AD%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#stuck)を参照してください。
- **Check Usage** の Copilot カードの **Last SDK worker turn**（直近の SDK ワーカーのターン）。

ワーカーにはターミナル（TUI）の表示も、Copilot CLI に組み込まれたスラッシュコマンドもありません。出力は[ログフォルダー](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#logs)のそのワーカーの `worker-<session>.log` に書き込まれます。

<a id="settings"></a>

## 設定

**Settings → Providers → Copilot** には、<kbd>0.9.30 で追加</kbd> **Enable GitHub Copilot**（[Copilot のオンとオフ](#switch)を参照）と **GitHub Copilot CLI** の行があります。[設定から CLI をインストール・更新する](#install)を参照してください。0.9.28 より前は、**Copilot engine**（Copilot エンジン）の選択欄と **Save Copilot settings**（Copilot の設定を保存）もありました。[0.9.28 で削除されたもの](#removed)を参照してください。

Copilot のセッションに関係するその他の設定は、別の場所にあります。

| 設定 | 既定 | Copilot への影響 |
|---|---|---|
| [**Settings → General → Background task timeout**](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#timeout)（設定 → 一般 → バックグラウンドタスクのタイムアウト） | 4 時間 | 返信の後、バックグラウンドエージェントとデタッチされたシェルだけでセッションを動かし続けられる時間です。時間を過ぎると停止されます。0 は無制限で、最大値は 10 時間です。 |
| [**Settings → General → Max turn duration**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#general)（設定 → 一般 → ターンの最大時間） | 60 分 | 1 ターンを実行できる最長時間です。過ぎるとリレーがターンをキューに戻します。 |

<a id="models"></a>

## モデル

リレーは、起動の数秒後に、インストール済みの Copilot CLI のランタイムからモデル一覧を読み込みます。各モデルには、ランタイムが報告する reasoning effort とコンテキストウィンドウが表示されます。一覧は `auto` から始まり、続いてベンダーごとにモデルがまとめられ（OpenAI、Anthropic、Google、xAI、Microsoft、Azure OpenAI、Moonshot AI、その他はアルファベット順）、それぞれ新しいバージョンが先に並びます。

最初のモデルの検出が終わるまで、新しいリレーは `gpt-5.4`、`gpt-5.4-mini`（既定）、`gpt-5.3-codex`、`claude-sonnet-4.6`、`claude-haiku-4.5` を提供します。

<kbd>0.9.25 で追加</kbd> ランタイムは画像モデル（`gpt-image-*` と `dall-e-*`）も一覧に載せますが、それらを実行することはできません。これらは Copilot の一覧から除かれます。そのようなモデルで開始した Copilot のチャットや、そのようなモデルに切り替えた Copilot のチャットは、`"gpt-image-2" makes images: start an OpenAI Image chat (provider openai) for it.` というメッセージで拒否されます。画像は [OpenAI Image のチャット](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#image)で作ります。

会話の `︙` メニューにある [**🤗 Select Models → Copilot**](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#select-models)（モデルを選択 → Copilot）で入力欄に表示するモデルを選び、**💾 Save enabled models**（有効なモデルを保存）を押します。**Refresh**（再読み込み）は一覧をもう一度読み込みます。一覧が古いと思われる場合は **Refresh** を押してください。

<a id="usage"></a>

## 使用状況

- **返信の下**には、Copilot のターンが使った量が表示されます。クレジットを示す `+N`（括弧内は月間プランに対する割合）と、`month N% left` です。`stale`（古い）タグは、そのターンの数値を更新できなかったことを示します。この行が表示されるのは Copilot のターンだけです。OpenAI を含む他のプロバイダーは Copilot のクレジットを使いません。
- **ヘッダー**では、セッションの行が会話全体の合計を示します。例：`Session: 1.25 AIC used`。
- **Check Usage では**、`︙` メニューで [**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#copilot) を開き、Copilot タブを選ぶと、ライブの割り当て（AI クレジットまたはプレミアムリクエスト、チャット、プラン）が表示されます。**Last SDK worker turn** も追加されます。そのターンが実際に使ったクレジット、トークン、モデル呼び出しです。これは 1 ターン分の数値で、累計ではありません。このセクションは 7 日後に消えます。
- <kbd>0.9.20 で追加</kbd> **トークン。** Copilot タブにも、どのタブにもある[トークンのセクション](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#tokens)があります。このリレーの Copilot のターンを今日、今月、全期間とモデル別に示し、キャッシュの書き込みと読み取りは分けて表示します。自分の OpenAI キーで実行したターンは、**Tokens — own OpenAI key**（トークン、自分の OpenAI キー）という別のグループになります。
- <kbd>0.9.28 で追加</kbd> **グラフ。** Copilot はターンごとのコストを報告しないため、タブの[グラフ](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#charts)には **Daily tokens**（日別のトークン）と **Where the tokens go**（トークンの内訳）が表示され、自分の OpenAI キー用にもう 1 組あります。

Copilot カードは `gh` を通じてアカウントを読み取ります。`gh` を使わない場合は、リレーの環境に `GH_TOKEN` または `GITHUB_TOKEN` を設定してください。

<a id="import"></a>

## 既存のセッションの取り込み

リレーは起動時に、ホストに保存されている Copilot のセッションを取り込みます。取り込んだセッションは履歴付きで[会話リスト](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%AA%E3%82%B9%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#import)に表示されます。取り込みには、インストール済みの Copilot ランタイムを使います。ランタイムが使えない場合、取り込みは失敗として報告されます。リレーがファイルから推測することはありません。<kbd>0.9.30 で追加</kbd> Copilot がオフの間は、何も取り込まれません。

こうしたセッションを削除しても、非表示になるだけです。リレーが実行したセッションではないため、Copilot CLI 側のセッションは残ります。

<kbd>0.9.28 で追加</kbd> リレーが実行した Copilot、OpenAI、OpenAI Image の会話を削除すると、その Copilot CLI のセッションも一度だけ削除されます。それが失敗しても会話は削除され、リレーのログに *[delete] Copilot session … was not deleted: …* と記録され、セッションの状態は `~/.copilot/session-state/` に残ります。再試行はされません。

<a id="environment"></a>

## 環境変数

これらはリレーのプロセスの環境に設定し、リレーを再起動してください。

| 変数 | 動作 |
|---|---|
| `COPILOT_SDK_PATH` | パッケージキャッシュ内の最新のものの代わりに使う、Copilot CLI のランタイムの `copilot-sdk` ディレクトリ |
| `COPILOT_PKG_DIR` | ランタイムを探す追加のパッケージキャッシュ |
| `GH_TOKEN`、`GITHUB_TOKEN` | `gh auth token` の代わりに、**Check Usage** の Copilot カードに使う GitHub トークン |

<a id="limits"></a>

## 制限

- 接続できるターミナルはありません。
- リレーはターンを失敗にするまでに、何も実行していない状態で 2 分、モデルへのリクエスト中は 5 分、ツールの実行中は 30 分の無出力を許容します。質問カードで待っているターンは、停滞とは見なされません。許容時間は[ターンとキュー](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%AD%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#stuck)にあります。
- 自分のキーで使う OpenAI の会話も同じワーカーで動きますが、消費するのは自分のキーなので、そのターンには Copilot の使用状況の行が付きません。

<a id="removed"></a>

## 0.9.28 で削除されたもの

- **拡張機能エンジン**と、**Save Copilot settings** 付きの **Copilot engine** の選択欄。Copilot は上で説明したワーカーだけで動きます。Extension（拡張機能）に設定されていたリレーはワーカーで動き、起動時にそのことをログに一度記録します。更新後もまだ動いている旧エンジンの Copilot CLI のセッションには、それ以上ターンが渡されず、その会話が次のターンを受け取ったときに停止されます。更新前に読み込んだページには、再読み込みするまで選択欄が表示され、変更すると *Failed to update Copilot settings* と表示されます。
- **SDK が見つからないときの拡張機能エンジンへのフォールバック。** そうしたリレーでは、CLI をインストールして一度実行するまで Copilot は使えません。
- **`oar copilot`**：リレーを接続した Copilot のターミナルセッションです。リレーは `oar start` かサービスで起動してください。[`oar copilot`](https://github.com/oar-sh/oar/wiki/oar-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#copilot) を参照してください。
- **Copilot のセッションのターミナル表示**と **🖥️ Inspect tmux console**（tmux コンソールを確認）。[tmux コンソール](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#tmux)を参照してください。
- 入力欄での **Copilot CLI のスラッシュコマンド**と、自分の Copilot CLI のセッションを会話に接続する機能。

<a id="troubleshooting"></a>

## うまくいかないとき

| 起きること | 理由と対処 |
|---|---|
| Copilot、OpenAI、OpenAI Image のチャットが *Copilot SDK not found* で失敗する | リレーが、メッセージに示されたフォルダーで Copilot CLI のランタイムを見つけられませんでした。[**Settings → Providers → Copilot**](#install) の **Install** または **Update** を使うと CLI の初回実行も行われます。npm でインストールして `copilot --version` を実行してもかまいません。そのあともう一度送信してください。リレーの再起動は不要です。 |
| <kbd>0.9.33 で追加</kbd> ターンが *The installed Copilot SDK … is older than 1.0.113, which this OAR needs* で失敗する | リレーのホストの Copilot CLI が 1.0.113 より古いものです。設定の [**Update**](#install) か `copilot update` で更新してから、もう一度送信してください。[必要なもの](#needs)を参照してください。 |
| Copilot CLI を更新した直後からチャットが失敗する | SDK は、リレー自身の Node.js で CLI のランタイムを実行します。その Node.js が、その CLI のリリースが必要とするバージョン以上かを確認してください。 |
| **Install** が *did not check the download against its checksum file* または *neither sha256sum nor shasum is installed* で失敗する | リレーは、スクリプトが照合したダウンロードしかインストールしません。リレーのホストに `sha256sum`（coreutils）か `shasum` をインストールするか、GitHub が応答するようになってから再試行してください。以前の `copilot` はそのまま残ります。 |
| Copilot のランタイムが認証できなかったと返信に表示される | リレーのホストで `copilot` を実行してサインインし、メッセージをもう一度送信してください。 |
| この課金期間の AI クレジットが GitHub Copilot に残っていないと返信に表示される | プランを使い切っています。**Check Usage** でリセット時刻を確認してその後に再試行するか、会話を別のプロバイダーに切り替えてください。リレーはこの場合に自動で再試行しません。 |
| <kbd>0.9.30 で追加</kbd> Copilot のチャットに *Copilot is switched off on this relay*（このリレーでは Copilot がオフになっています）と表示される | Copilot のスイッチがオフです。[**Settings → Providers → Copilot**](#switch) でオンにして、メッセージをもう一度送信してください。新しいリレーでは、初回起動時に CLI がインストールされていなかったか、一度も実行されていなかった場合、Copilot はオフで始まります。 |
| <kbd>0.9.30 で追加</kbd> **New Chat** に Copilot がない | Copilot がオフになっています。[Copilot のオンとオフ](#switch)を参照してください。 |
| `oar copilot` がコマンドは削除されたと表示する | Copilot はリレーの Web ページで動きます。`oar start` でリレーを起動してください。 |
| モデル一覧が古い、または正しくない | **🤗 Select Models → Refresh**（モデルを選択 → 再読み込み）を使います。 |
| 返信の下に使用状況の行がない | 使用状況が記録されるのは Copilot のターンだけです。 |

プロバイダーに関係しないエージェントセッション、リレーモード、その他の動作は、[セッション](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)と[エージェントの連携](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%81%AE%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)のページで説明しているとおりに動きます。

---

<sub>このページは <a href="https://oar.sh/ja/docs/providers/github-copilot/">oar.sh/ja/docs/providers/github-copilot/</a> のコピーです。ここでの変更は上書きされます。</sub>
