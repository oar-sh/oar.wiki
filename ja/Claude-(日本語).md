<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Claude) · [Deutsch](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29) · **日本語** · [简体中文](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Claude プロバイダーは、Anthropic の Claude Code エージェントを Claude Agent SDK を通じてリレーのマシンで動かします。OAR は会話ごとに 1 つのワーカープロセスを起動します。入力する API キーはありません。Claude はリレーのマシンの Claude のサインインを使い、そのサインインはブラウザーから変更できます。

[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) は、Claude Code を自分のマシンではなく Anthropic のサンドボックスで動かします。専用の設定を持つ別のプロバイダーです。<kbd>0.9.18 で追加</kbd> [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) は、同じ Claude のチャットをサブスクリプションではなく Claude Console の API キーで動かします。Claude のチャットはこの 2 つを切り替えられます。

<a id="need"></a>

## 必要なもの

- リレーが動くマシンでの Claude のサインイン。リレーは Claude のキーを保存しません。サインインは Claude CLI が保持し、OAR はそれを操作するだけです。サインインはブラウザーから（[Claude のアカウント](#account)を参照）、またはそのマシンで `claude` を一度実行して行えます。
- そのマシン上の Claude Code CLI（`claude`）。ブラウザーからのサインインとアカウントの行に必要です。Claude のターンには必要ありません。ターンは Agent SDK に付属する Claude Code のビルドで動きます。OAR は CLI をインストールでき、それ以降の新しいセッションはそのコピーを使います。
- <kbd>0.9.24 で追加</kbd> Claude Agent SDK。リレーが OAR のバージョンごとに 1 回、npm からダウンロードします。[Claude Agent SDK](#agent-sdk)を参照してください。

<a id="cli"></a>

### Claude Code CLI の行

[**Settings → Providers → Claude**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#claude)（設定 → プロバイダー → Claude）の一番上にある **Claude Code CLI** の行には、CLI がインストールされているか、そのバージョン、場所、最新かどうかが表示されます。ボタンは状態によって変わります。

| ボタン | 表示される条件 | 動作 |
|---|---|---|
| **Install**（インストール） | CLI が見つからない | 実行するコマンドと書き込み先のフォルダーを示して確認を求め、Anthropic 自身のインストーラーをリレーのユーザーとして実行します。Linux と macOS では `curl -fsSL https://claude.ai/install.sh \| bash`、Windows では `irm https://claude.ai/install.ps1 \| iex` です。 |
| **Update**（更新） | CLI が見つかった | `claude update` を実行します。 |
| **Switch to native installer**（ネイティブインストーラーに切り替え） | CLI が npm で、リレーのユーザーが書き込めないフォルダーにインストールされている | `claude install` を実行します。npm のコピーはそのまま残り、`PATH` ではネイティブのビルドが優先されます。 |
| **Cancel**（キャンセル） / **Dismiss**（閉じる） | インストールの実行中 / 終了後 | 実行を止めます / 結果を消します。 |

インストールの出力は **Install log**（インストールログ）としてパネルに流れます。設定を閉じても残り、別のデバイスから見ることもできます。リレーで同時に実行できるインストールは 1 つだけです。入力した内容がシェルに届くことはありません。コマンドはリレーに固定されています。

OAR は `claude` をリレーの `PATH` で探し、次に `~/.local/bin` と `/usr/local/bin` を探します。インストールや更新の後は新しいバイナリをすぐに使い、再起動後も覚えているので、リレーを再起動する必要はありません。すでに実行中のセッションは、起動時のバイナリを使い続けます。

<a id="agent-sdk"></a>

### Claude Agent SDK <kbd>0.9.24 で追加</kbd>

SDK は OAR のパッケージには含まれていません。リレーは、サインインしたときや Claude をオンにしたとき、最初の Claude のチャットのとき、そして Claude が使われている間のリレーの起動時に、約 360–370 MB、macOS arm64 では 345–350 MB の SDK をダウンロードします。最初のチャットはすぐに開き、`⏳ Installing the Claude Agent SDK on the relay host, once for this version.` と表示して、ダウンロードが終わると実行されます。CLI の行の下にある **Claude Agent SDK** の行にはその状態と、**Install**、**Cancel**、**Retry**（再試行）、**Reinstall**（再インストール）のいずれかが表示されます。Claude API と DeepSeek のチャットも同じ SDK を使います。Android の Termux、32 ビット ARM、FreeBSD 向けのビルドはなく、Claude のチャットは利用できません。[エージェント SDK](https://github.com/oar-sh/oar/wiki/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#agent-sdks)を参照してください。

<a id="setup"></a>

## 有効にする

Claude は既定ではオフです。**Settings → Providers → Claude** を開きます。**Claude SDK** の下に次の項目があります。

| 項目 | 既定 | 動作 |
|---|---|---|
| **Enable Claude for New Chat model selection**（新しいチャットのモデル選択で Claude を有効にする） | Off | **New Chat**（新しいチャット）で Claude を選べるようにし、モデルの検出を実行します。**Save Claude settings**（Claude の設定を保存）を押さなくても、切り替えた時点で適用されます。 |
| **Commit attribution**（コミットの帰属表示） | **OAR** | コミットとプルリクエストに書かれる内容です。[コミットの帰属表示](#attribution)を参照してください。これも **Save Claude settings** が必要です。 |

<kbd>0.9.43 で追加</kbd> **Claude model ID**（Claude モデル ID）はなくなりました。チャットは、指定したモデルで始まります。0.9.43 より前は、これで既定のモデル `claude-sonnet-5` を設定していました。

項目の下の 1 行に、Claude の現在の状態が表示されます。Claude をオフにすると、**New Chat** から Claude がなくなります。<kbd>0.9.30 で追加</kbd> 会話は移動しません。まだメッセージを送っていない会話も Claude のままです。0.9.30 より前は、そうした会話は Copilot に移っていました。

<a id="models"></a>

### モデル

Claude を有効にすると、Agent SDK が提供するモデルが検出され、その `claude-*` の ID が選択欄に追加されます。そのうちどれを入力欄に表示するかは [**Select Models → Claude SDK**](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#select-models)（モデルを選択 → Claude SDK）で選びます。0.9.43 より前は、既定のモデルは常に有効のままでした。

`claude-opus-5[1m]` のような長いコンテキストのバリアントは、別のモデルとしては表示されません。**New Chat** と入力欄の設定で、元のモデルの [**Context window**（コンテキストウィンドウ）の項目](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#context-size)に 1M の選択肢として表示されます。

> [!NOTE]
> **新しいモデルは OAR の更新とともに届きます**
>
> 検出では Agent SDK に同梱された Claude Code のビルドに問い合わせるので、`claude update` だけでは新しい Claude のモデルは表示されません。新しいモデルは OAR の更新とともに届きます。

<kbd>0.9.46 で追加</kbd> OAR は Claude Agent SDK 0.3.354 と Claude Code 2.1.354 に固定されています。検出は、起動時、バックグラウンドの確認、**🤗 Select Models** の **Refresh**（再読み込み）で行われ、Claude Opus 5.6 と Claude Sonnet 5.6 を、Claude Code が報告する effort のレベルとともに見つけます。5.5 のモデルは残ります。

<a id="account"></a>

## Claude のアカウント

CLI の行の下にあるアカウントの行には、サインイン中のアカウントとそのプランが表示されます。たとえば `Account: dev@example.com · Max plan`、または `Not logged in` です。

<a id="relogin"></a>

### Relogin（再ログイン）

1. **Relogin** を押します。リレーがそのマシンで Claude CLI のサインインを実行します。
2. **Open the Claude login page**（Claude のサインインページを開く）リンクが、**Copy link**（リンクをコピー）ボタンと一緒に表示されます。任意のデバイスでリンクを開き、claude.ai で承認します。
3. Claude.ai にコードが表示されます。それを **Paste the code from claude.ai**（claude.ai のコードを貼り付け）の欄に貼り付け、**Submit code**（コードを送信）を押します（または Enter）。
4. パネルに `Logged in as …` と表示されます。新しくモデルの検出が実行されるので、リレーを再起動する必要はありません。

**Cancel** でサインインを中止します。誰も完了しないサインインは 10 分後に終了します。1 つのリレーで同時に実行できるサインインは 1 つだけです。サインインは開いているすべてのブラウザーに送られるので、あるデバイスで始めて別のデバイスで完了できます。設定を閉じても失われません。

リレーは Claude のシークレットを保持しません。CLI は新しいサインインを、リレーのマシンの Claude 設定フォルダー（`~/.claude`、または `CLAUDE_CONFIG_DIR` のフォルダー）に書き込みます。

<a id="logout"></a>

### Logout（ログアウト）

**Logout** を押すと **Log out of Claude**（Claude からログアウト）が開き、アカウント名と、実行中の Claude ワーカーの数が表示されます。**Log out** で確定します。その後の Claude の新しいターンは、再びサインインするまで失敗します。

<a id="running"></a>

### 実行中のセッション

実行中の Claude セッションは、ワーカープロセスが終了するまで以前のアカウントを使い続けます。新しいセッションは新しいアカウントを使います。

<a id="attribution"></a>

## コミットの帰属表示

Claude Code は通常、エージェントが作るコミットに独自の `Co-Authored-By: Claude …` 行を追加し、プルリクエストの本文にも 1 行を追加します。OAR では次の中から選べます。

| 選択肢 | コミット | プルリクエスト |
|---|---|---|
| **OAR**（既定） | 末尾に `Co-authored-by: Open Agent Relay (<model>) <no-reply@oar.sh>` が付き、括弧の中にモデル名が入ります（例：`Claude Fable 5.1`）。 | 末尾に `🤖 Generated with [Open Agent Relay](https://oar.sh)` が付きます。 |
| **Vanilla**（標準） | Claude Code 自身の行です。 | Claude Code 自身の行です。 |
| **Off**（オフ） | 帰属表示の行はありません。 | 帰属表示の行はありません。 |

OAR と Off では、セッションへのリンクもコミットとプルリクエストの本文に入りません。

リレー全体の選択は **Settings → Providers → Claude → Commit attribution**（設定 → プロバイダー → Claude → コミットの帰属表示）で設定します。選択欄の下に、コミットに書かれる内容の例が 1 行表示されます。

<a id="folder"></a>

### フォルダーごと

Claude の会話の [**🧠** コンテキストボタン](https://github.com/oar-sh/oar/wiki/%E3%82%B3%E3%83%B3%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#dialog)には、会話のフォルダーの **Commit attribution** が選択欄付きで表示されます。選択肢は **Inherit (provider: …)**（継承、プロバイダー：…）、**OAR**、**Vanilla**、**Off** です。ここでの選択は、そのフォルダーのすべての Claude セッションに適用されます。**Inherit**（継承）はリレー全体の設定に戻します。

変更は、実行中のセッションには次のメッセージで届きます。vanilla に切り替えると、ターンの合間にセッションの CLI が再起動します。Claude Cloud の会話もリレー全体の設定に従います。<kbd>0.9.18 で追加</kbd> [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#shared) のチャットは Claude のセッションなので、ほかと同じようにフォルダーの選択に従います。<kbd>0.9.17 で追加</kbd> フォルダー内の [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#attribution) の会話もフォルダーの選択に従いますが、**Vanilla** は **OAR** として扱われます。DeepSeek のリレー全体の設定は **DeepSeek** サブタブにあります。ほかのプロバイダーには影響しません。

<a id="background-limit"></a>

## バックグラウンドコマンドの上限 <kbd>0.9.12 で追加</kbd>

**Settings → Providers → Claude → Claude background command limit**（設定 → プロバイダー → Claude → Claude のバックグラウンドコマンド上限）は、Claude がコマンドに独自のタイムアウトを指定しないとき、Claude がバックグラウンドで実行するコマンドを Claude Code が止めるまでの時間を設定します。スライダーは 30 分から 8 時間まで 30 分刻みで、既定は 2 時間です。**Save Claude settings** で保存します。それでも Claude は、1 つのコマンドに最大 8 時間を求めることができます。

- Claude がフォアグラウンドで実行したコマンドは 2 分後にバックグラウンドへ移るので、実行中もターンは続きます。そのコマンドはコンソール付きで[タスクパネル](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)に表示されます。
- `sleep` で始まるコマンドとサブエージェントのコマンドはフォアグラウンドのままなので、上限までターンを止めることがあります。
- Claude には上限が伝えられ、長いコマンドの出力全体は `tail` や `head` にパイプせずログファイルに書くこと、セッションの再起動後も続ける必要がある実行は `nohup` でデタッチして起動することも指示されます。
- CLI は起動時に上限を読み込みます。変更は保存後に起動した Claude セッションに適用され、実行中のセッションは再起動するまで以前の上限のままです。Claude Cloud のチャットには影響しません。<kbd>0.9.17 で追加</kbd> [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#folder-and-session) と <kbd>0.9.18 で追加</kbd> [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#shared) のチャットも Claude Code で動くので、同じ上限を使います。

OAR は上限を `BASH_DEFAULT_TIMEOUT_MS` として Claude Code に渡し、`BASH_MAX_TIMEOUT_MS` を 8 時間、`CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` を 2 分に設定します。この 3 つは OAR が起動するすべての Claude セッションに設定されるので、リレーの環境に同じ変数があっても効果はありません。

<a id="thinking"></a>

## reasoning effort と思考

<a id="effort"></a>

### reasoning effort

[reasoning effort](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#effort) はメッセージごとに設定するもので、ターンの合間に変更できます。**Effort**（reasoning effort）の項目の選択肢は `none` と、モデルが報告するレベル（`low`、`medium`、`high`、`xhigh`、`max`）です。`xhigh` に対応するモデルには **Ultracode** が表示されます。これは `xhigh` の reasoning effort にマルチエージェントのワークフローのオーケストレーションを組み合わせたもので、はるかに多くのトークンを使います。

<a id="context"></a>

### コンテキストウィンドウ

1M のバリアントがあるモデルでは、**Context window** の項目に、モデルの既定のウィンドウ（SDK のカタログに数値がないため `—` と表示）と `1M` が表示されます。1M のバリアントとしてのみ提供されるモデルでは、それだけが表示されます。

<a id="thinking-control"></a>

### 思考

**🧠** コンテキストボタンには、Claude だけの設定も 2 つあり、会話ごとに設定します。

| 項目 | 選択肢 | 既定 |
|---|---|---|
| **Thinking**（思考） | **On**（オン）、**Off** | On |
| **Thinking text**（思考テキスト） | **Summarized**（要約）、**Hidden**（非表示） | Summarized |

思考をオンにすることと、テキストの表示の変更は、次のメッセージから適用されます。思考をオフにすると、次の CLI セッションから適用されます。**Hidden** はテキストを隠すだけで、モデルは引き続き思考し、そのトークンも数えられます。トークンを節約できるのは **Off** のほうです。

<a id="features"></a>

## Claude で特によく機能すること

- **軌道修正。** 実行中のターンの間に送ったメッセージは、そのターンに入ります。送信ボタンは **Steer**（軌道修正）と表示されます。[ターンとキュー](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%AD%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)と[ターンの実行中](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A1%8C%E4%B8%AD-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#sending)を参照してください。
- **モード。** *plan* は SDK 自身のプランモードを使い、Claude のプランツールによる **Plan ready**（プランの準備完了）ボードで終わります。[リレーモード](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#claude)を参照してください。
- **質問カード。** Claude の `AskUserQuestion` は、複数選択も含めてカードになります。[ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) を参照してください。
- **安全確認。** <kbd>0.9.22 で追加</kbd> OAR は Claude のツール呼び出しを許可します。ただし、作業フォルダーの `rm -rf` のように、Claude Code が本人専用と判定した呼び出しは例外です。その呼び出しは **Allow once**（今回だけ許可）と **Deny**（拒否）のある **Safety check**（安全確認）カードで待機し、回答できるのはあなただけです。[Safety check](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#safety-check) を参照してください。
- **バックグラウンドタスクとサブエージェント。** バックグラウンドに移したコマンド、サブエージェント、モニター、ワークフローは、それを始めた返信が終わった後も動き続け、入力欄の[タスクパネル](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#panel)に表示されます。サブエージェントのタイトルを押すと、その[記録全体](https://github.com/oar-sh/oar/wiki/%E3%82%B5%E3%83%96%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#viewer)が開きます。単独で停止できるのは、バックグラウンドに移したサブエージェントだけです。現在のターンの中で動いているサブエージェントは、ターンと一緒に止まります。[**Settings → General → Background task timeout**](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#timeout)（設定 → 一般 → バックグラウンドタスクのタイムアウト）は、バックグラウンドタスクだけでセッションを動かし続けられる時間を制限します（既定 4 時間）。
- **正確なコンテキストの内訳。** **🧠** ボタンには、SDK が報告するカテゴリが表示されます。
- **自動コンパクト化。** Claude は長いセッションを自分でコンパクト化します。**🧠** モーダルには **Auto-compact window**（自動コンパクト化ウィンドウ）のスライダーがあり、**Auto**（自動）、100k、150k、200k、300k、500k、1M から選べます。[会話のコンパクト化](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%91%E3%82%AF%E3%83%88%E5%8C%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#window)を参照してください。
- **使用量の上限での一時停止。** サブスクリプションの使用量の上限に達したターンは一時停止し、リセット後に再開します。[使用量の上限に達したとき](https://github.com/oar-sh/oar/wiki/%E4%BD%BF%E7%94%A8%E9%87%8F%E3%81%AE%E4%B8%8A%E9%99%90%E3%81%AB%E9%81%94%E3%81%97%E3%81%9F%E3%81%A8%E3%81%8D-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。
- **セッションの継続性。** SDK のセッション ID が保存されるので、ワーカーが再起動した後も会話を再開できます。
- **添付ファイル。** 5 MB までの画像はメッセージに埋め込んで送られます。それより大きい画像やその他のファイルは、Claude が読むためのパスとして渡されます。

Claude のターンでは、返信の下に使用状況の行はありません。Claude のプランの上限は [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#claude)（使用状況の確認）にあります。

<a id="session"></a>

## セッションの保存場所

[ファイルブラウザー](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#drives)の **Session root**（セッションのルート）ボタン（🕵️）は、Agent SDK のプロジェクト領域にあるセッション自身のフォルダーを開きます。場所は `~/.claude/projects` の中（または `CLAUDE_CONFIG_DIR` の中）です。トランスクリプトは、そのフォルダーの隣にある `.jsonl` ファイルです。フォルダーはセッションにサブエージェントやツール結果のファイルがあるときにだけ作られるので、始まったばかりの会話では空のことがあります。会話を削除すると、そのトランスクリプトも削除されます。

<a id="environment"></a>

## 環境変数

リレーを起動する環境で設定します。

| 変数 | 動作 |
|---|---|
| `CLAUDE_CONFIG_DIR` | `~/.claude` の代わりに使う Claude の設定フォルダーです。サインインと、セッションのフォルダーを探す場所に使われます。 |
| `CLAUDE_CODE_EXECUTABLE` | Agent SDK に同梱されたビルドの代わりにワーカーが使う Claude Code のバイナリです。パネルからインストールや更新をすると自動で設定されます。 |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | 自動コンパクト化ウィンドウを上書きします。そのときスライダーの下の行には、この変数が値の出どころとして表示されます。Claude Code 自身が読み込みます。セッションが tmux の下で動く場合、リレーに設定しても届きません（[エージェントに届く変数](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E5%A4%89%E6%95%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#workers)を参照）。 |
| `BASH_DEFAULT_TIMEOUT_MS`、`BASH_MAX_TIMEOUT_MS`、`CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` | <kbd>0.9.12 で追加</kbd> リレーの環境からは読み込まれません。OAR が[バックグラウンドコマンドの上限](#background-limit)からすべての Claude セッションに設定します。 |
| `CLAUDE_CODE_OAUTH_TOKEN` | CLI のサインインファイルの代わりに使うサインイントークンです。[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) と、ローカルの Claude のチャットに使われます。ローカルのチャットの CLI は、サインインファイルよりこちらを優先します。<kbd>0.9.17 で追加</kbd> これを受け取るのは Claude と Claude Cloud のワーカーだけで、tmux の下ではリレーのユーザーだけが読めるファイルを通じて渡されます。DeepSeek を含むほかのプロバイダーのワーカーには渡されません。 |
| `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN` | <kbd>0.9.17 で追加</kbd> ワーカーには渡されません。Claude のチャットは Claude のサインインで動き、リレーの環境にあるキーでは動きません。0.9.17 より前は、Claude Code がサインインよりこうしたキーを優先していました。Claude API のチャットは **Settings → Providers → Claude API**（設定 → プロバイダー → Claude API）に保存したキーで動き、これらの変数は使いません。 |

<kbd>0.9.18 で追加</kbd> **サブスクリプションのチャットが API キーで動くことはありません。** Claude Code は、自身の設定のいずれかが API キーを渡すと、Claude のサインインよりそのキーを優先します。該当するのは、`~/.claude/settings.json` またはチャットのフォルダーの `.claude/settings*.json` にある `env.ANTHROPIC_API_KEY`、`apiKeyHelper`、Console のサインインです。以前はそうしたチャットがそのキーで動き、キーの所有者に課金されていました。現在は Claude Code の起動時にターンが止まり、出どころと削除すべき設定を示すメモと、コード `relay.subscription-key-source` が表示されます。Claude Code は起動の少し後に最初のモデルリクエストを送るので、その前にキーで送られるモデルリクエストは最大 1 件です。チャットを API キーで動かすには、[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) とその課金の切り替えを使います。

<a id="troubleshooting"></a>

## トラブルシューティング

| 問題 | 対処 |
|---|---|
| **New Chat** に Claude がない | **Settings → Providers → Claude** で **Enable Claude for New Chat model selection** をオンにします。 |
| CLI の行に **Not installed**（未インストール）と表示される、またはアカウントの行がアカウントを読み取れない | ブラウザーからのサインインとアカウントの行には、リレーのマシンに `claude` が必要です。**Install** を押すか、自分でインストールしてから設定を開き直します。 |
| `Not logged in` と表示される、または返信に Claude が認証できないと書かれている | 失敗した返信の **Claude settings**（Claude の設定）を押し、次に **Relogin** を押します（またはそのマシンで `claude` を実行します）。その後、メッセージをもう一度送ります。 |
| サインインの有効期限が切れた | 上と同じです。実行中のセッションは、ワーカーが終了するまで古いトークンを使い続けます。サインインした後、メッセージをもう一度送ります。 |
| 返信が課金、サブスクリプション、組織に関する問題を示している | パネルに表示されたアカウントの、サブスクリプション、支払い方法、組織が Claude Code を許可しているかを確認します。**Relogin** で別のアカウントにサインインできます。 |
| ターンが使用量の上限で一時停止した | リセットを待つか、バナーの **Resume now**（今すぐ再開）または **Cancel** を使います。[使用量の上限に達したとき](https://github.com/oar-sh/oar/wiki/%E4%BD%BF%E7%94%A8%E9%87%8F%E3%81%AE%E4%B8%8A%E9%99%90%E3%81%AB%E9%81%94%E3%81%97%E3%81%9F%E3%81%A8%E3%81%8D-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。 |
| 新しいモデルが **Model**（モデル）の一覧にない | モデルは SDK に同梱された Claude Code のビルドから届きます。新しいモデルは `claude update` ではなく、OAR の更新とともに届きます。 |
| チャットが `Installing the Claude Agent SDK` で待つ、または **Claude Agent SDK** の行に *Install failed*（インストールに失敗しました）や *Not available on this platform*（このプラットフォームでは利用できません）と表示される | <kbd>0.9.24 で追加</kbd> トラブルシューティングの[エージェント SDK](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#agent-sdks)を参照してください。 |
| <kbd>0.9.18 で追加</kbd> `Claude Code took an API key for this subscription turn (source "…"), so the turn was stopped`（`relay.subscription-key-source`） | Claude Code の設定（`~/.claude/settings.json`、またはフォルダーの `.claude/settings*.json`）の `env` から `ANTHROPIC_API_KEY` を削除する、`apiKeyHelper` を削除する、または Console のサインインからサインアウトしてから、メッセージをもう一度送ります。Settings に保存したキーでチャットを動かすには、[API キーに切り替えます](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#switch-billing)。 |
| Windows で **Relogin** が失敗する | サインインの流れは Linux と macOS 向けに作られており、Windows ではベストエフォートでの対応です。代わりにターミナルで `claude` を実行します。 |

---

<sub>このページは <a href="https://oar.sh/ja/docs/providers/claude/">oar.sh/ja/docs/providers/claude/</a> のコピーです。ここでの変更は上書きされます。</sub>
