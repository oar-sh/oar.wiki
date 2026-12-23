<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Grok) · [Deutsch](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29) · **日本語** · [简体中文](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Grok プロバイダーは、リレーのマシンで Grok CLI を操作します。Grok は CLI がサインインしているアカウントを使い、CLI のインストールとサインインはブラウザーから行えます。<kbd>0.9.41 で追加</kbd> 代わりに xAI API キーを OAR に保存することもできます（[xAI API キー](#api-key)を参照）。

Grok には[質問カード](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)も[軌道修正](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A1%8C%E4%B8%AD-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#sending)もなく、OAR が強制できるプランモードもありません。全プロバイダーの比較表は[プロバイダーの概要](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%83%90%E3%82%A4%E3%83%80%E3%83%BC%E3%81%AE%E6%A6%82%E8%A6%81-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#matrix)にあります。

<a id="need"></a>

## 必要なもの

- リレーが動くマシン上の Grok CLI（`grok`）。OAR がインストールすることもできます（[Grok CLI の行](#cli)を参照）。
- そのマシンでサインインした Grok アカウント。サインインはブラウザーから（[サインイン](#sign-in)を参照）、またはそのマシンで `grok login` を実行して行えます。CLI がサインインを `~/.grok/auth.json` に保持します。<kbd>0.9.41 で追加</kbd> または、同じタブに保存した xAI API キー（[xAI API キー](#api-key)を参照）か、リレーの環境に設定した `XAI_API_KEY` でも構いません。

**Grok CLI** の行は、`grok` をリレーの `PATH` で探し、次に `~/.grok/bin`、`~/.local/bin`、`/usr/local/bin` を探します。セッション、サインイン、モデルの検出では、`PATH` の `grok`、または `GROK_CLI_COMMAND` で指定したバイナリを起動します（[環境変数](#environment)を参照）。

<a id="cli"></a>

### Grok CLI の行

[**Settings → Providers → Grok**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#grok)（設定 → プロバイダー → Grok）の一番上にある **Grok CLI** の行には、CLI がインストールされているかが表示されます。インストールされている場合は、バージョン、場所、インストール方法、最新かどうかが表示されます。たとえば `1.0.13 · ~/.grok/bin/grok · native · up to date` のように表示され、新しいバージョンがあるときは `update available (…)` と表示されます。ボタンは状態によって変わります。

| ボタン | 表示される条件 | 動作 |
|---|---|---|
| **Install**（インストール） | CLI が見つからない | 実行するコマンドと書き込み先のフォルダーを示して確認を求め、xAI 自身のインストーラーをリレーのユーザーとして実行します。Linux と macOS では `curl -fsSL https://x.ai/cli/install.sh \| bash` で `~/.grok/bin` にインストールし、Windows では `irm https://x.ai/cli/install.ps1 \| iex` です。 |
| **Update**（更新） | CLI が見つかった | 確認を求めた後、`grok update` を実行します。インストーラーをもう一度実行することはありません。 |
| **Cancel**（キャンセル） / **Dismiss**（閉じる） | 実行中 / 終了後 | 実行を止めます / 結果を消します。 |

出力は **Install log**（インストールログ）としてパネルに流れ、ほかのデバイスでも見られます。リレーで同時に実行できるインストールは 1 つだけで、10 分を超えて実行されたものは停止されます。コマンドはリレーに固定されていて、`sudo` で実行されることはありません。インストールや更新の後、新しいセッションはすぐに新しいバイナリを使い、リレーは再起動後もそれを覚えています。実行中のセッションは、起動時のバイナリを使い続けます。[プロバイダーの CLI のインストールと更新](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%83%90%E3%82%A4%E3%83%80%E3%83%BC%E3%81%AE%E6%A6%82%E8%A6%81-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#cli)も参照してください。

<a id="setup"></a>

## 有効にする

Grok は既定ではオフです。**Settings → Providers → Grok** を開きます。**Grok** の下に次の項目があります。

| 項目 | 既定 | 動作 |
|---|---|---|
| **Enable Grok for New Chat model selection**（新しいチャットのモデル選択で Grok を有効にする） | Off | **New Chat**（新しいチャット）で Grok を選べるようにし、モデルの検出を実行します。切り替えた時点で適用されます。 |

<kbd>0.9.43 で追加</kbd> **Grok model ID**（Grok モデル ID）と **Save Grok settings**（Grok の設定を保存）はなくなりました。チャットは、指定したモデルで始まります。0.9.43 より前は、モデル ID で既定のモデル `grok-4.5` を設定していました。

項目の下の 1 行に、Grok の現在の状態が表示されます。Grok をオフにすると、**New Chat** から Grok がなくなります。<kbd>0.9.30 で追加</kbd> 会話は移動しません。まだメッセージを送っていない会話も Grok のままです。0.9.30 より前は、そうした会話は Copilot に移っていました。また、Grok をオンにすると、空の Copilot のチャットが Grok に移っていました。[会話を始める](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#switched-off)を参照してください。

同じパネルのさらに下に **Grok monthly plan allowance**（Grok の月間プラン枠）があります（[使用状況](#usage)を参照）。

<a id="sign-in"></a>

## サインイン

CLI の行の下にあるアカウントの行には、アカウントの状態が表示されます。サインインしているときは、CLI の課金情報から得た内容が表示されます。たとえば `70% of weekly quota used` で、製品がちょうど 1 つのときはその前に製品名が付きます。サインインしていないときは `Not signed in` と表示されます。期限が切れたトークンでは `token expired, may need a new
sign-in` と表示されますが、通常は CLI が自分で更新します。この行が認識するのは、CLI で行ったサインインだけです。

<a id="credential"></a>

### どの認証情報が使われるか

<kbd>0.9.41 で追加</kbd> Grok のチャットは、次のうち最初に見つかったものでサインインします。

1. **Settings → Providers → Grok** に保存した **xAI API key**（xAI API キー）。[xAI API キー](#api-key)を参照してください。
2. リレーの環境の `XAI_API_KEY`
3. ホストの `grok login`

tmux の下（Linux、macOS）では、どちらのキーもない場合、`~/.profile` や tmux サーバーの環境にある `XAI_API_KEY` がサインインより先に使われます。タブからはそのキーが見えないため、サインインと表示されたままです。

キーの欄の下の行には、キーが保存されているかと、どの認証情報が使われているかが表示されます。`In use: the saved xAI API key.`、`In use: XAI_API_KEY in the relay's environment.`、`In use: the host's grok login.` のいずれかです。どれもない場合は `No Grok credential found on the relay: …` と表示されます。

<a id="api-key"></a>

### xAI API キー

<kbd>0.9.41 で追加</kbd> アカウントの行の下にある **xAI API key** の欄には、xAI のコンソールで作ったキーを入力します。貼り付けて **Save key**（キーを保存）を押します。キーは空白を含まない 8～512 文字の印字可能な ASCII 文字でなければならず、それ以外は `The xAI API key has an invalid format` で拒否されます。キーを保存すると、欄には `Key saved — paste a new one to replace it` と表示され、**Remove saved key**（保存したキーを削除）が現れます。削除の前に確認があります。

- **キーはリレーに残ります。** ページが知るのはキーが保存されているかどうかだけで、キーが再表示されることはありません。Grok のチャットのエージェントが出力した内容からは、DeepSeek や Claude API のキーと同じようにキーが取り除かれ、モデルの検出に失敗したときもキーは引用されません。
- **届くのは Grok のチャットだけです。** リレーの環境の `XAI_API_KEY` と同じく Grok のワーカーにだけ渡され、tmux の下ではリレーのユーザーだけが読めるファイルを通じて渡されます（[環境変数](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E5%A4%89%E6%95%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#workers)を参照）。
- **別のキーを保存するか削除すると**、実行中の Grok のチャットは次のメッセージで再起動します。
- **コンテナーでは**、保存したキーをコンテナーの環境の `XAI_API_KEY` の代わりに使えます。

アカウントの行と Check Usage の週間のバーは、引き続き CLI のサインインだけを読み取ります。

<a id="login"></a>

### Sign in（サインイン）

1. **Sign in** を押します。リレーがそのマシンで `grok login --device-auth` を実行します。
2. パネルに `Starting the Grok sign-in on the relay host…` と表示され、続いて x.ai のサインインリンクが **Copy link**（リンクをコピー）ボタンと一緒に表示されます。その隣に `XXXX-XXXX` の形式のコードが表示されます。
3. 任意のデバイス（たとえばスマートフォン）でリンクを開き、ブラウザーで確認します。ブラウザーに表示されたコードがパネルのコードと同じであることを確かめてください。コードはすでにリンクに含まれているので、入力するものはありません。
4. パネルの表示は自動で `Signed in to Grok.` に変わり、少しするとサインインの領域が折りたたまれます。OAR に貼り付けて戻すものはありません。CLI が x.ai を待って自分で完了します。新しくモデルの検出が実行されるので、リレーを再起動する必要はありません。

**Cancel** でサインインを中止します。完了しないサインインは 10 分後に `Grok login timed out after 600s` で終了します。1 つのリレーで同時に実行できるサインインは 1 つだけで、開いているすべてのブラウザーから見えるので、あるデバイスで始めて別のデバイスで完了できます。失敗すると、パネルにエラーと **Dismiss** ボタンが表示されます。

<a id="logout"></a>

### Sign out（サインアウト）

**Sign out** を押すと確認が開き、アカウント名と、実行中の Grok ワーカーの数が表示されます。**Sign out** で確定します。その後の Grok の新しいターンは、再びサインインするまで失敗します。サインインの途中や、アカウントがサインインしていないときは、このボタンは使えません。

実行中の Grok セッションは、ワーカープロセスが終了するまで以前のアカウントを使い続けます。新しいセッションは新しいアカウントを使います。

<a id="failure-buttons"></a>

### 失敗した返信のボタン

CLI がない、またはサインインしていないためにターンが失敗すると、失敗した返信に、対処へ進むボタンが付きます。

| 返信の内容 | ボタン |
|---|---|
| `Grok CLI was not found on PATH. Install it from Settings → Providers → Grok.` | **Install Grok CLI**（Grok CLI をインストール）、**Grok settings**（Grok の設定）。**Install Grok CLI** は **Install** ボタンと同じ確認を開きます。 |
| `Grok authentication failed. Sign in from Settings → Providers → Grok, or run `grok login` on the relay host / set XAI_API_KEY.` | **Sign in to Grok**（Grok にサインイン）、**Grok settings**。**Sign in to Grok** は設定を開いてサインインを始めます。 |

インストールかサインインが済んだら、メッセージをもう一度送ります。

<a id="models"></a>

## モデル

Grok を有効にすると、CLI が提供するモデルが検出され、選択欄に追加されます。リレーが CLI に問い合わせるのは、Grok を有効にしたとき、サインインの後、パネルからのインストールの後です。<kbd>0.9.43 で追加</kbd> CLI がモデルを報告しない場合は、リレーが持っていた一覧がそのまま残ります。0.9.43 より前は、その場合 `grok-4.5` と自分のモデル ID だけが表示されました。[**Select Models**](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#select-models)（モデルを選択）では、**Grok** タブでそのうちどれを入力欄に表示するかを選び、**💾 Save enabled models**（有効なモデルを保存）を押します。0.9.43 より前は、既定のモデルは常に有効のままでした。

<a id="fixed"></a>

### モデルは固定

Grok の会話は 1 つのモデルを使い続けます。**New Chat** で選んだモデルはセッションの開始時に CLI に渡され、CLI はセッションの途中でモデルを切り替えられません。最初のメッセージを送った後は、入力欄で **Model**（モデル）の項目が固定され、リレーは別のモデルを *Grok model switching requires creating a new Grok conversation* で拒否します。別のモデルを使うには、別の会話を始めます。[会話を始める](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#provider)を参照してください。

<a id="effort"></a>

### reasoning effort

[reasoning effort](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#effort) の項目には、`none`、`low`、`medium`、`high` と、CLI がそのモデルについて報告するほかのレベルが表示されます。OAR は選んだレベル（`none` を除く）を、各メッセージにヒントとして付けて送ります。対応していない CLI のビルドはこれを無視するので、回答を変える手段としては当てにしないでください。

<a id="features"></a>

## 使えることと使えないこと

- **ストリーミング、思考、Stop。** 返信とエージェントの思考はライブで流れます。[**Stop**](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A1%8C%E4%B8%AD-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#stop)（停止）でターンを取り消します。
- **権限。** OAR は、エージェントのすべての権限リクエストに、どのモードでも *allow once*（今回のみ許可）で応答します。確認を求められることはありません。
- **質問カード。** ありません。Grok のプロトコルには質問する方法がありません。エージェントは返信の本文で質問し、次のメッセージを待つことしかできません。[ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) を参照してください。
- **リレーモード。** *ask*、*autopilot*、*plan* は、モードが変わったときにメッセージの前に付く `[Relay mode: ...]` の行としてエージェントに届きます。強制する仕組みはありません。[リレーモード](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#grok)を参照してください。
- **プランボード。** *plan* モードでは、最終的な返信にプランの手順らしい行が 2 行以上あると、[**Plan ready for review**](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%A9%E3%83%B3%E3%83%9C%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)（プランのレビュー準備完了）ボードが表示されます。待つべきプランツールはありません。
- **軌道修正なし。** ターンの間に送ったメッセージはその後ろで待ち、送信ボタンは **Queue**（キューに入れる）と表示されます。[ターンとキュー](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%AD%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。
- **OAR のエージェントツール。** Grok には `preview` が渡され、リレーがペアリングされているかエージェントセッションが有効なときは `relay_tool` も渡されます。これらは、OAR がすべての Grok セッションに接続する小さな MCP サーバーから提供されます。Grok CLI での名前は `oar__preview` と `oar__relay_tool` です。<kbd>0.9.32 で追加</kbd> 新しいチャットの最初のプロンプトは、そのサーバーが接続されるまで最大 10 秒待つので、最初の呼び出しが失敗することはなくなりました。また CLI は、65,536 バイトまでのツールの結果をそのまま渡します。以前は 20,000 バイトで切り、残りをファイルに保存していました。`OAR_MCP_SERVER=0` にするとサーバーは接続されず、`relay_tool` はなくなり、エージェントには代わりにプレビュー API の呼び出し方が伝えられます。[エージェントツール → プロバイダー別](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%83%84%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#by-provider)を参照してください。Grok の会話は、ほかのエージェントから[監視](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E7%9B%A3%E8%A6%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)することもできます。
- **添付ファイル。** ファイルは内容としてではなく、本文の後の `[Attached file: <path>]` という行としてエージェントに届きます。エージェントは自分でファイルを読む必要があります。
- **サブエージェント。** Grok のタスクやエージェントツールの呼び出しは、状態付きの[サブエージェント](https://github.com/oar-sh/oar/wiki/%E3%82%B5%E3%83%96%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)のチップとして表示されます。<kbd>0.9.46 で追加</kbd> Grok が自分で始めたサブエージェントは、ターンの吹き出しにサブエージェントの実行として、また[タスクパネル](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#panel)に行として表示されます。バックグラウンドのサブエージェントの行は、ターンが終わった後もサブエージェントが終わるまで残ります。その後は、そのコンソールとサブエージェントビューアーでの実行に最終的な出力が残り、終了はほかのバックグラウンドタスクと同じく通知として届きます。サブエージェントを待っている間は、アクティビティに *Waiting for N sub-agents* と表示されます。タスクパネルのその行には **Stop** がありません。Grok には個々のサブエージェントを止める方法がないためです。ターンの吹き出しの中の実行には、実行中のほかのサブエージェントと同じく **Stop** が表示されます。ターンの実行中に押すと Grok のワーカーがそれを拒否し、ボタンは **Stop unavailable**（停止できません）に変わり、サブエージェントはそのまま動き続けます（[サブエージェントの停止](https://github.com/oar-sh/oar/wiki/%E3%82%B5%E3%83%96%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#stopping)を参照）。Grok エージェントを閉じると、まだ開いているサブエージェントも終わります。

- **バックグラウンドタスク。** <kbd>0.9.12 で追加</kbd> [タスクパネル](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#panel)には、エージェントが開いたターミナルのうち 2 秒より長く実行されるものがすべて、**Stop** と出力の[コンソール](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#console)付きの **Bash** 行として表示されます。エージェントがそのターミナルを使い終えるか、コマンドが終了すると、パネルから消えます。[**Background task timeout**](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#timeout)（バックグラウンドタスクのタイムアウト）は Grok には適用されません。
- **コンテキスト。** [**🧠** ボタン](https://github.com/oar-sh/oar/wiki/%E3%82%B3%E3%83%B3%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#dialog)には、直近のターンのトークン（入力、キャッシュ、出力）が表示されます。モデルのウィンドウサイズがわかっている場合は、ウィンドウに対する割合も表示されます。カテゴリはありません。
- **コンパクト化。** OAR は Grok の自動コンパクト化を設定も表示もせず、ウィンドウの設定もありません。[会話のコンパクト化](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%91%E3%82%AF%E3%83%88%E5%8C%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#by-provider)を参照してください。
- **無出力とターンの上限時間。** 長く何も出力しないターンは失敗します。処理中のものがないときは 120 秒、モデルリクエスト中は 300 秒、ツールの実行中は 30 分です。エージェントが `relay_tool` の呼び出しを待っている間や、リレーがエージェントのために実行していて直近 5 分以内に何か出力したコマンドを待っている間は、無出力の時間に数えられません。ターンは [**Max turn duration**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#general)（ターンの最大時間）でも制限され、プロンプトの開始から数えます。これに達した Grok のターンは、キューに戻らずに失敗します。許容時間、その変更方法、上限は[ターンとキュー](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%AD%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#stuck)にあります。
- **再起動の後。** リレーは Grok のセッション ID を保存し、ワーカーが再び起動したときにそのセッションを読み込みます。CLI が読み込めない場合はメモでその旨が伝えられ、ターンは以前のコンテキストなしの新しいセッションで始まります。[再起動と再開](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#by-provider)を参照してください。
- **使用状況。** Grok の返信には使用状況の行がありません。[使用状況](#usage)を参照してください。

<a href="https://oar.sh/assets/shots/grok-subagents.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/grok-subagents.png?v=0.9.46"><img src="https://oar.sh/assets/shots/grok-subagents.light.png?v=0.9.46" alt="OAR で実行中のターンがある Grok の会話：spawn_subagent のツール行が 2 つ、Waiting for 2 sub-agents、ターンの吹き出しの中に 2 つのサブエージェントの実行。その下でバックグラウンドタスクのパネルが開き、2 つのサブエージェントが行として並び、grok-4.5、Subagent、実行時間が表示され、Stop はありません"></picture></a>

<a id="usage"></a>

## 使用状況

[**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#grok)（使用状況の確認）には、Grok が有効な間 **Grok** カードがあります。表示される内容は次のとおりです。

- **Weekly plan usage**（週間のプラン使用状況）：リセット日付きのライブの割合バーで、CLI のサインインを使って読み取ります。CLI のサインインがないとバーは表示されず、カードには下の推定値が表示されます。
- **Latest turn**（直近のターン）：コスト（推定）、モデル、入力・出力・キャッシュ・推論のトークン、API で費やした時間、エージェントのターン数、そして **By model (last turn)**（モデル別、直近のターン）の内訳です。
- **Current cycle (local)**（現在のサイクル、ローカル）：前回の課金のリセット以降の推定支出、記録したターン数、トークンで、このリレーの Grok のターンから合計したものです。

カードは xAI のコンソールにリンクしています。コストはエージェント自身の報告から取得し、推定と表示されます。

<kbd>0.9.20 で追加</kbd> カードには、どのタブにもある[トークンのセクション](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#tokens)もあります。このリレーの Grok のターンを今日、今月、全期間とモデル別に示し、キャッシュの書き込みと読み取りは分けて表示します。

<a id="allowance"></a>

### 月間の枠

Grok は残りのクレジットを OAR に報告しないので、OAR は自身の推定を、指定した予算と比べることができます。**Grok monthly plan allowance** の下に次の項目があります。

| 項目 | 既定 | 動作 |
|---|---|---|
| **Monthly allowance (USD)**（月間の枠、USD） | 空 | 月間の予算です。設定すると、カードに **Estimated monthly spend**（推定月間支出）のメーターが加わります。空欄または `0` は枠なしを意味します。 |
| **Billing resets on day of month**（課金のリセット日、毎月） | `1` | サイクルが始まる日で、1〜31 です。 |
| **Save allowances**（枠を保存） | | 両方の欄を保存します。 |
| **Reset tracked spend**（記録した支出をリセット） | | 確認の後、現在のサイクルで数えた支出を消去します。プランやアカウントを変えた後に使います。 |

<a id="environment"></a>

## 環境変数

リレーを起動する環境で設定します。

| 変数 | 動作 |
|---|---|
| `GROK_CLI_COMMAND` | `PATH` の `grok` の代わりに使う Grok のバイナリです。パネルからインストールや更新をすると自動で設定されます。設定されていないときは `GROK_COMMAND` が読み込まれます。セッション、サインイン、モデルの検出はこれを使いますが、**Grok CLI** の行は使いません。 |
| `OAR_MCP_SERVER` | `0` にすると OAR は MCP サーバーを接続しないので、Grok には `relay_tool` がなく、プレビューの手順がテキストで渡されます。 |
| `GROK_MAX_MCP_OUTPUT_BYTES` | <kbd>0.9.32 で追加</kbd> CLI がツールの結果をそのまま渡すバイト数です。ワーカーの環境にこの変数か `MAX_MCP_OUTPUT_BYTES` がすでにある場合を除き、OAR は `65536` を設定します。 |

無出力の許容時間には専用の変数があり、[ターンとキュー](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%AD%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#stuck)に一覧があります。

`XAI_API_KEY` は Grok CLI が読み込みます。<kbd>0.9.41 で追加</kbd> リレーはこれを Grok のワーカーにだけ渡し、tmux の下でも同じです。他のワーカーには渡されなくなりました。タブに保存したキーが優先されます（[どの認証情報が使われるか](#credential)を参照）。アカウントの行と週間のバーはこれを無視します。0.9.41 より前は、リレーは tmux の下ではどのワーカーにも渡さず、tmux なしではすべてのワーカーに渡していました。

<a id="limits"></a>

## 制限

- モデルは会話ごとに固定され、別のアカウントは新しいセッションにだけ適用されます。
- サインインはデバイスコードフローだけです。CLI のブラウザーコールバックによるサインインとエンタープライズ向けのサインインは提供されません。
- アンインストールのボタンはなく、CLI のバージョンを固定する方法もありません。

<a id="troubleshooting"></a>

## トラブルシューティング

失敗した返信は `Error code: relay.<code>.` で終わります。下のコードが変わらない部分です。

| 問題 | 対処 |
|---|---|
| **New Chat** に Grok がない | **Settings → Providers → Grok** で **Enable Grok for New Chat model selection** をオンにします。 |
| CLI の行に **Not installed**（未インストール）と表示される | **Install** を押すか、`grok` をリレーの `PATH` に置いてから、設定を開き直します。`GROK_CLI_COMMAND` だけでは行の表示は変わりません。 |
| `Grok CLI was not found on PATH`（`relay.grok-cli-missing`） | 失敗した返信の **Install Grok CLI** を押します。リレーの再起動は必要ありません。本文に「not found」や「spawn」を含むほかの失敗もこのように表示されるので、CLI がインストールされている場合は、CLI 自身のエラーを読んでください。 |
| `Grok authentication failed`（`relay.grok-authentication-failed`） | 失敗した返信の **Sign in to Grok** を押し、ブラウザーでコードを確認します。実行中のセッションは、ワーカーが終了するまで古いトークンを使い続けます。サインインした後、メッセージをもう一度送ります。 |
| アカウントの行に `Not signed in` と表示される | **Sign in** を押します。 |
| `Grok login timed out after 600s` | 10 分以内に誰もコードを確認しませんでした。もう一度 **Sign in** を押します。 |
| `Grok login exited with code …` | CLI が拒否したか失敗しました。その後に続くテキストは CLI の最後の出力です。**Dismiss** を押してから、もう一度 **Sign in** を押します。 |
| `Grok model discovery failed. Cached Grok models were kept: …` | **Select Models** で **Refresh**（再読み込み）を押した後の通知です。CLI が 20 秒以内に応答しなかったか、サインアウトしています。サインインしてから Grok をオフにしてオンに戻すか、もう一度 **Refresh** を押します。 |
| `Grok model switching requires creating a new Grok conversation` | モデルは固定されています。使いたいモデルで新しい Grok の会話を始めます。 |
| `the Grok runtime sent nothing for 120s…`（`relay.grok-turn-stalled`） | 無出力の許容時間が切れました。メッセージをもう一度送ります。 |
| `grok turn exceeded the 60-minute turn ceiling`（`relay.grok-turn-stalled`） | **Max turn duration** に達しました。新しいメッセージを送るか、設定の値を大きくします。 |
| `System note: the previous Grok session could not be restored…` | CLI が保存されたセッションを読み込めませんでした。ターンは以前のコンテキストなしで新しく始まりました。 |
| エージェントが質問しても何も起きない | Grok にはカードがありません。入力欄で回答します。 |
| `Error code: relay.grok-turn-error` | CLI からのその他のエラーで、コードの前に CLI 自身のテキストが付きます。メッセージをもう一度送ります。繰り返す場合は、リレーのマシンの CLI を確認します。 |

---

<sub>このページは <a href="https://oar.sh/ja/docs/providers/grok/">oar.sh/ja/docs/providers/grok/</a> のコピーです。ここでの変更は上書きされます。</sub>
