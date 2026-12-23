<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image) · [Deutsch](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29) · **日本語** · [简体中文](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR には、自分の OpenAI API キーで動くプロバイダーが 2 つあり、キーは両方のために一度保存するだけです。

- **OpenAI (BYOK)** はコーディングエージェントです。GitHub Copilot のランタイムを、Copilot プランのモデルではなく、自分のキーで OpenAI API（または互換エンドポイント）に向けたものです。Copilot の会話と同じように、ファイルを読み、コマンドを実行し、コードを編集します。
- **OpenAI Image (BYOK)** はエージェントではありません。すべてのメッセージが OpenAI Images API へのリクエストになり、すべての返信が 1 枚以上の画像になるチャットです。<kbd>0.9.25 で追加</kbd> ほかのセッションのエージェントがこのチャットを操作することもできます。[画像チャットでのエージェント](#image-agents)を参照してください。

どちらも自分の OpenAI アカウントに課金されます。どちらも、リレーのホストに GitHub Copilot CLI がインストールされ、一度実行されている必要があります。サインインは不要で、<kbd>0.9.33 で追加</kbd> バージョンは 1.0.113 以降です。OpenAI のエージェントは Copilot のランタイムで動き、画像チャットのワーカーも Copilot のものだからです（画像自体はリレーが作ります）。CLI は **Settings → Providers → Copilot**（設定 → プロバイダー → Copilot）からインストールできます。[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#install) を参照してください。

<a id="setup"></a>

## 設定する

[**Settings → Providers → OpenAI**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#openai)（設定 → プロバイダー → OpenAI）を開きます。

| 項目 | 内容 | 既定 |
|---|---|---|
| **OpenAI API key**（OpenAI API キー） | 自分のキーです。キーを保存するまでは、プレースホルダーに OpenAI のキーの先頭部分が表示されます。保存後は `Saved API key (enter to replace)`（保存済みの API キー、入力すると置き換え）と表示されます。 | なし |
| **Enable OpenAI API key for New Chat model selection**（新しいチャットのモデル選択で OpenAI API キーを有効にする） | **New Chat**（新しいチャット）に OpenAI (BYOK) と OpenAI Image (BYOK) を表示します。キーを保存するとすぐにオンになり、キーがない間は使えません。 | 最初の保存後はオン |
| **Base URL**（ベース URL）（任意） | リクエストの送り先です。OpenAI 自身を使う場合は空のままにします。 | `https://api.openai.com/v1` |

<kbd>0.9.43 で追加</kbd> **OpenAI model ID**（OpenAI モデル ID）の欄はなくなりました。チャットは、指定したモデルで始まります。0.9.43 より前は、この欄で既定のモデル `gpt-4o` を設定していました。

**Save OpenAI settings**（OpenAI の設定を保存）を押します。リレーはエンドポイントにモデルの一覧（ベース URL の下の `/models`）を問い合わせ、見つかったものをモデルの選択欄に追加します。失敗した場合も設定は保存され、通知に理由が表示されます。以前のモデルは残ります。

キーは、ホスト上のリレーの[データベース](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#database)に保存されます。入力欄にキーが再び表示されることはありません。キーを保存すると、プレースホルダーには `Saved API key (enter to replace)` と表示されます。保存済みのキーをそのまま使うには空のままにし、置き換えるには新しいキーを入力します。

入力欄の下のステータス行に、現在の状態が表示されます。

```text
OpenAI API is enabled. Select OpenAI in New Chat to use it.
API key saved but currently disabled. Enable it to allow OpenAI selection in New Chat.
Not configured.
```

<kbd>0.9.46 で追加</kbd> キーの下の状態表示は、キーが使えるかどうかを示します。キーで呼び出しが行われるまでは *saved, not tested yet*（保存済み、未テスト）で、その後は最後の実際の呼び出し（モデル一覧、画像のターン、パイプラインの音声ステップ）の結果が表示され、失敗した場合は OpenAI のエラーも表示されます。新しいキーやベース URL は再び未テストになります。OpenAI のエラーにキーの一部が表示されることはありません。キーが間違っているときの OpenAI の応答はマスクしたキーを引用しますが、その引用は削られ、保存したキーのより長い断片も同様に削られます。

<kbd>0.9.30 で追加</kbd> Copilot CLI がない間、このサブタブには *Needs the GitHub Copilot CLI: OpenAI chats run in its worker. No Copilot login is needed.*（GitHub Copilot CLI が必要です。OpenAI のチャットはそのワーカーで動きます。Copilot へのログインは不要です。）という表示と **Install**（インストール）ボタンもあります。このボタンは [Copilot サブタブ](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#install)と同じように CLI をインストールします。OpenAI に Copilot の[スイッチ](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#switch)は必要ありません。

<a id="off"></a>

### 無効にする、またはキーを削除する

| 操作 | 結果 |
|---|---|
| 有効化のスイッチをオフにする | **New Chat** に両方のプロバイダーが表示されなくなります。キーとモデルの一覧は保存されたままです。まだメッセージを送っていない会話はそのままです。 |
| **Remove saved key**（保存したキーを削除）を押す | 確認の後、キーとモデルの一覧が削除され、OpenAI がオフになります。<kbd>0.9.24 で追加</kbd> どのモデルがオンだったかは、後で追加するキーのために保持されます。<kbd>0.9.30 で追加</kbd> 会話は移動しません。まだメッセージを送っていない会話は OpenAI のままで、キーをもう一度保存するまで、その最初のメッセージはワーカーで失敗します。0.9.30 より前は、そうした会話は Copilot に移っていました。 |
| OpenAI の会話にメッセージまたはキューの項目がある間に **Remove saved key** を押す | 拒否されます。`Cannot remove OpenAI API key while N active OpenAI conversation(s) still exist. Disable OpenAI for new conversations instead.` というアラートが表示され、キーは残ります。 |

ここでは、画像チャットも OpenAI の会話として数えられます。実際には、メッセージのある OpenAI と OpenAI Image の会話をすべて削除して初めて、キーを削除できます。新しい OpenAI のチャットを止めたいだけなら、代わりにスイッチをオフにします。ほかのプロバイダーの会話は関係ありません。

<a id="base-url"></a>

## 別のエンドポイント

OpenAI API に対応した任意のエンドポイントのアドレスを **Base URL** に入れ（例：`https://llm.example.com/v1`）、そのエンドポイントが求めるキーを **OpenAI API key** に入れます。会話ではエージェントがそのエンドポイントと通信し、モデルの検出と画像ではリレーが通信します。既定のアドレスをもう一度保存すると、保存されている値が消去されます。

エージェントには、ツール呼び出しとストリーミングに対応したモデルが必要です。最良の結果を得るには、コンテキストウィンドウが 128k トークン以上のモデルを使います。これは自分のキーを使うモデル全般に対する Copilot CLI の要件で、OAR は確認しません。画像チャットには、画像生成のルートと、編集の場合は画像編集のルートを持ち、画像モデルを一覧に載せているエンドポイントが必要です。

<a id="agent"></a>

## エージェントとしての OpenAI

**New Chat** で **Provider**（プロバイダー）に **OpenAI (BYOK)** を選びます。モデルの一覧は、キーに対して保存された一覧です。<kbd>0.9.24 で追加</kbd> そのうちどのモデルを選択欄に表示するかは [**🤗 Select Models → OpenAI**](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#select-models)（モデルを選択 → OpenAI）で選びます。その後の会話は Copilot の会話と同じように動作します。同じ **Mode**（モード）の項目、キュー、軌道修正、質問カード、ファイルツールがあります。ダイアログについては[会話を始める](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を、モードについては[リレーモード](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。

Copilot のランタイムで動くことから、次のことが言えます。

- **Copilot と同じワーカー。** 各会話は、Copilot CLI に付属する SDK で動くヘッドレスワーカーで実行されます。そのため、Copilot と同じく[軌道修正](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A1%8C%E4%B8%AD-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#sending)、[バックグラウンドタスクのパネル](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#panel)、[質問カード](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)があります。[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#worker) を参照してください。
- **モデルは固定されます。** 最初のメッセージの後、入力欄は会話を始めたときのモデルにロックされ、入力欄の設定で **Model**（モデル）の下にあるロックの注記に、そのモデルの名前が表示されます。
- **reasoning effort はモデルによって変わります。** **Reasoning effort** の選択肢はモデルの名前に従います。前回ほかの選択肢を使っていなければ、最初の選択肢があらかじめ選ばれています。

  | モデル名の先頭 | 選択肢 |
  |---|---|
  | `gpt-5`、`codex` | `none`、`low`、`medium`、`high`、`xhigh` |
  | `o1`、`o3`、`o4` | `low`、`medium`、`high` |
  | それ以外 | `none` |

- **ワイヤーフォーマット。** `gpt-5`、`codex-`、`o1`、`o1-`、`o3`、`o3-`、`o4-` のモデルは Responses API を使い、それ以外は Chat Completions を使います。エンドポイントがどちらか一方にしか対応していない場合に関係します。
- **プランの使用状況はありません。** OpenAI のターンでは、返信の下に使用状況の行がなく、[**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#openai)（使用状況の確認）にも項目がありません。これらは Copilot 専用です。コンパクト化、再起動、再開は Copilot と同じように動作します。[コンパクト化](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%91%E3%82%AF%E3%83%88%E5%8C%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)と[再起動と再開](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。

<a id="image"></a>

## 画像チャットとしての OpenAI Image

画像チャットは、説明から画像を作ったり作り直したりするためのものです。エージェントはありません。リレーはメッセージを Images API に送り、返ってきたものをチャットに表示します。

<a id="image-start"></a>

### 画像チャットを始める

1. **New Chat** を開き、**Provider** を **OpenAI Image (BYOK)** にします。OpenAI が有効になると、**OpenAI (BYOK)** の隣に表示されます。
2. **Model** を選びます。表示されるのは画像モデル、つまり名前が `gpt-image-` または `dall-e-` で始まるモデルだけです。リレーのモデルの検出では、名前が `gpt-`、`chatgpt-`、`o1`、`o3`、`o4-`、`codex-`、`openai/` で始まるものだけが残ります。そのため `gpt-image-*` のモデルはエンドポイントから見つかりますが、`dall-e-*` のモデルは見つかりません。0.9.43 より前は、`dall-e-*` のモデルは、その ID を **OpenAI model ID** に入力すると表示されました。画像モデルが 1 つも表示されない場合は、選べるものがありません。
3. **Quality**（品質）と **Size**（サイズ）を設定します。
4. **Start chat**（チャットを開始）を押し、画像の内容を説明します。

画像モデル以外のモデルでのチャットは拒否されます：`OpenAI image provider requires an image model (received "model-name")`

| 選択欄 | 選択肢 | 既定 |
|---|---|---|
| **Quality** | `auto`、`low`、`medium`、`high` | 前回使った選択肢（**Reasoning effort** と記憶を共有します）。なければ `auto` |
| **Size**、`gpt-image-*` とその他の画像モデル | `auto`、`1024x1024`、`1536x1024`、`1024x1536` | 前回使ったサイズ。なければ `auto` |
| **Size**、`dall-e-3` | `1024x1024`、`1792x1024`、`1024x1792` | 前回使ったサイズ（提供されている場合）。なければ `1024x1024` |
| **Size**、`dall-e-2` | `256x256`、`512x512`、`1024x1024` | 前回使ったサイズ（提供されている場合）。なければ `256x256` |

「前回使った」ものは、ブラウザーごとに記憶されます。開いているチャットでは、そこから先は入力欄の[設定](#image-composer)が引き継ぎます。サイズの選択肢が増え、最新のモデルでは品質の選択肢も増え、1 つのメッセージで最大 4 枚の画像を作れます。品質とサイズの設定については、[会話を始める](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#image)でも説明しています。

<kbd>0.9.43 で追加</kbd> エージェントがモデルを指定せずに画像チャットを開始すると、自分のセッションのモデルが画像を作るモデルであれば、そのモデルになります。そうでなければ何も作成されず、拒否の応答に提供されている画像モデルが一覧で示されます。0.9.43 より前は、そうしたチャットは `gpt-image-2.5-flare`、その日付付きのスナップショット、`gpt-image-2` のうち、キーのモデル一覧にある最初のもので動き、どれもなければ一覧にある最初の `gpt-image-*` のモデルで動きました。

<a id="image-composer"></a>

### 画像チャットの入力欄 <kbd>0.9.25 で追加</kbd>

画像チャットの入力欄で **⚙** を開きます。[チャットの設定](https://github.com/oar-sh/oar/wiki/%E5%85%A5%E5%8A%9B%E6%AC%84-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#settings)には、**Mode** と **Model** の隣に、次の画像用の項目があります。

| 項目 | 選択肢 | 設定する内容 |
|---|---|---|
| **Preset**（プリセット） | **None**（なし）、5 つの組み込みプリセット、自分のプリセット | 1 回選ぶだけで下の項目を埋めます。**Save as preset…**（プリセットとして保存…）は、項目をいまの値のまま保存します。[プリセット](#image-presets)を参照してください。 |
| **Quality**（**Effort** の位置） | `auto`、`low`、`medium`、`high`。`gpt-image-2.5` と `gpt-image-2.6` のモデルでは `xhigh` と `max` も | 各画像にかける手間です。 |
| **Image size**（画像サイズ）、**Context window**（コンテキストウィンドウ）の位置に表示 | モデルのサイズ。`gpt-image-*` のモデルでは **Custom…**（カスタム…）も | 各画像のサイズです。 |
| **Count**（枚数） | 1 ～ 4 | メッセージごとの画像の枚数です。`dall-e-3` は 1 枚しか作らないため表示されません。 |
| **Format**（形式） | **PNG**、**WebP**、**JPEG** | OpenAI が返すファイルの種類です。`gpt-image-*` のモデルのみです。 |
| **Background**（背景） | **Auto**（自動）、**Transparent**（透明）、**Opaque**（不透明） | 画像の背景を透明にできるかどうかです。**Transparent** には PNG か WebP が必要です。JPEG ではグレー表示になり、JPEG を選ぶと **Auto** になります。`gpt-image-*` のモデルのみです。 |

**Custom…** を選ぶと、選択欄の下に `2048x1152` というヒントの入った入力欄が開きます。幅と高さをピクセル単位で、`x` でつないで入力します。入力欄は入力中にサイズを確認し、問題があればその内容を示します（例：`Enter WIDTHxHEIGHT, e.g. 2048x1152`）。モデルが受け付けないサイズで送ったメッセージは送信されません。メッセージは入力欄に残り、入力欄に理由が表示されます。

各モデルファミリーが受け付ける値は次のとおりです。入力欄でもエージェントからでも同じです。

| | `gpt-image-*` | `dall-e-3` | `dall-e-2` |
|---|---|---|---|
| サイズ | `auto`、または任意の幅 × 高さ。両辺が 16 の倍数で、長い辺が 3840 以下、総ピクセル数が 3840 × 2160 以下、縦横比が 1:3 から 3:1 の間であることが条件です。`gpt-image-2` 以降の 2.x のモデルでは 655,360 ピクセル以上が必要です（例：1024x640） | `1024x1024`、`1792x1024`、`1024x1792` | `256x256`、`512x512`、`1024x1024` |
| 品質 | `auto`、`low`、`medium`、`high`。2.5 と 2.6 のモデルでは `xhigh` と `max` も | `standard`、`hd` | `standard` |
| メッセージごとの画像の枚数 | 1 ～ 4 | 1 | 1 ～ 4 |
| 形式と背景 | PNG、WebP、JPEG。自動、透明（PNG か WebP）、不透明 | なし | なし |

`dall-e-*` のモデルでは、サイズや品質に `auto` を指定すると値が送られないため、OpenAI 自身の既定値が適用されます。

サイズ、枚数、形式、背景、プリセットは、このブラウザーがチャットごとに保持します。そのため、チャットは前回そのチャットで使った値で開きます。品質はチャット自体と一緒に保存されます。

<a id="image-presets"></a>

### プリセット <kbd>0.9.25 で追加</kbd>

プリセットは、名前を付けた画像オプションの組み合わせです。組み込みのものが 5 つあります。

| プリセット | サイズ | 品質 | 形式と背景 |
|---|---|---|---|
| **Draft square**（下書き・正方形） | `1024x1024` | `low` | |
| **Photo landscape**（写真・横長） | `1536x1024` | `medium` | |
| **Portrait**（縦長） | `1024x1536` | `medium` | |
| **Wallpaper 4K**（壁紙 4K） | `3840x2160` | `high` | |
| **Sticker**（ステッカー） | `1024x1024` | `medium` | PNG、透明な背景 |

**Preset** でプリセットを選ぶと、そのプリセットが指定する項目が設定され、選択欄の下の注記に、何を設定したかが表示されます。チャットのモデルが受け付けない項目は値がそのまま残り、注記にその項目が示されます：`Not for dall-e-3: size 3840x2160. Those fields keep what they show.` プリセットを選んだ後に変更した値は、プリセットより優先されます。

**Save as preset…** は名前を尋ね、項目に表示されているサイズ、品質、枚数、形式、背景を保存します。前に使った名前の場合は、先に確認を求めます：`A preset "Name" exists. Replace it with the options shown now?`

- 自分のプリセットは 30 個まで、名前は 40 文字までです。
- 組み込みプリセットと同じ名前は、大文字と小文字の違いにかかわらず使えません。制御文字や不可視の文字も含められません。
- 自分のプリセットはリレーに保存されるので、どのブラウザーでもどの画像チャットでも選べ、エージェントも指定できます。
- 削除するには、[**Settings → Providers → OpenAI**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#openai) の **Image presets**（画像のプリセット）の一覧で、各プリセットの横にある **Delete**（削除）を押します。組み込みプリセットには *built-in*（組み込み）のタグが付いており、削除できません。

メッセージは送信時のオプションを保ちます。後でプリセットを変更または削除しても、キューで待機中のメッセージは変わりません。

<a id="image-progress"></a>

### 画像の作成中 <kbd>0.9.25 で追加</kbd>

返信のバブルに、画像ができていく様子が表示されます。

1. **Making the image**（画像を作成中）、タイマー（`0:12`）、サイズ・品質・枚数・モデルを示す行（例：`1536x1024 · high · 2 images · gpt-image-2.5-flare`）。その下に、画像ごとに、指定したサイズの形をしたタイルが並ぶので、画像が届いても表示がずれません。
2. OpenAI がストリームで送ってくるプレビュー（画像ごとに 2 枚）。それぞれが、タイル内の前のプレビューと置き換わります。`dall-e-*` のモデルはプレビューを送りません。
3. 返信としての完成した画像。

最初の試行が失敗して 2 回目が始まると、タイマーの横に *trying again*（再試行中）と表示され、タイルは最初からやり直しになります。

プレビューは、開いているブラウザーにだけ表示されます。トランスクリプト、[共有ビュー](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)、[メディアギャラリー](https://github.com/oar-sh/oar/wiki/%E7%94%BB%E5%83%8F%E3%80%81%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%80%81%E6%95%B0%E5%BC%8F-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#gallery)、エージェントが読む内容のいずれにも含まれません。プレビューのファイルは、ターンが成功したかどうかにかかわらず、ターンの終了時に削除されます。

<a id="image-edit"></a>

### 編集と続きのメッセージ

新しいメッセージは新しい画像になります。すでにある画像を作り直すには、その下の **Edit this image**（この画像を編集）を使います。

1. 画像の下の **Edit this image** を押します。入力欄の上に、*Editing*（編集中）と画像の名前を示すチップが、取り消し用のボタンとともに表示されます。入力欄には `Describe how to edit this image…` と表示されます。
2. 変更したい内容を入力して送信します。リレーはその画像そのものとテキストを Images API の編集ルートに送り、新しい画像が返信として表示されます。
3. 新しい画像にも **Edit this image** があり、元の画像に戻る **Edited from previous image**（前の画像から編集）のリンクもあります。

編集はボタンを押した下の画像から始まるので、分岐させることができます。後の画像を引き継がずに、古い画像をもう一度編集できます。チップはメッセージの送信後に消えます。

画像チャットのメッセージには、自分の[画像を添付](https://github.com/oar-sh/oar/wiki/%E5%85%A5%E5%8A%9B%E6%AC%84-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#attachments)することもできます。<kbd>0.9.25 で追加</kbd> 添付した画像はすべて、添付した順に編集に使われ、最初の画像がベースになります。0.9.25 より前は最初の 1 枚だけが使われていました。設定した形式と背景も OpenAI に送られます。

0.9.28 より前は、[**Settings → Features**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#features)（設定 → 機能）の *Generated-image continuity*（生成画像の継続性）で **Edit this image** をオフにできました。このスイッチはなくなり、ボタンは常に表示されます。

<a id="image-storage"></a>

### 画像の保存場所

リレーは生成した画像をそれぞれファイルとしてホストに保存します。場所は Copilot CLI のセッション状態フォルダー（`~/.copilot/session-state`、または `COPILOT_SESSION_STATE_DIR` で指定したフォルダー）の、会話の下です。チャットではそこから画像を表示し、[共有の読み取り専用リンク](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)でも表示されます。画像は会話がある限り残ります。会話を削除すると、その画像も削除されます。<kbd>0.9.25 で追加</kbd> 実行中のターンのプレビューは、ターンが終わるまで、その横の `partials` フォルダーに置かれます。画像は[メディアギャラリー](https://github.com/oar-sh/oar/wiki/%E7%94%BB%E5%83%8F%E3%80%81%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%80%81%E6%95%B0%E5%BC%8F-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#gallery)にも ✨ の印付きで表示されます。

<a id="image-failures"></a>

### リクエストが失敗したとき <kbd>0.9.25 で追加</kbd>

1 つのメッセージで OpenAI に送るリクエストは、最大 2 回です。

- **時間。** OpenAI に与えられる時間は、新しい画像で 3 分、編集で 5 分です。プレビューのストリームも含みます。この 2 つの制限は、`config.json` の [`openaiImageGenerateTimeoutMs` と `openaiImageEditTimeoutMs`](https://github.com/oar-sh/oar/wiki/config.json-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#turns) です。
- **もう一度だけ試す。** タイムアウト、サーバーエラー、接続やプレビューのストリームが途中で切れた場合は、2 回目を試します。それも失敗すると、リクエストが課金された可能性があるかどうかを示す注記とともにターンが終わります（例：`OpenAI did not answer within 180 s (tried twice); the request may have been billed; retry the message.`）。
- **再試行しない。** OpenAI による拒否は、レート制限や使い切ったクォータも含め、OpenAI のメッセージとともにすぐにターンを終わらせます：`OpenAI refused the image request (400): …`。例外が 1 つあります。ストリームの項目を拒否する OpenAI 互換エンドポイントには、その項目を外してもう一度リクエストを送ります。それが 2 回目のリクエストになります。
- **両方が課金された可能性。** OpenAI に届いた可能性のある 1 回目の後に 2 回目が成功した場合、返信の行の後にそのことが示されます：`Note: OpenAI did not answer the first try within 180 s; it was sent once more and the first try may have been billed as well.` 接続できないエンドポイントも、もう一度だけ試します。OpenAI にまったく接続できなかった場合は、このような注記はありません：`OpenAI could not be reached; nothing was billed; retry the message.`
- **キューには戻さない。** リクエストを送信した画像のターンはキューに戻りません。呼び出し中にリレーが再起動すると、「may have been billed」の注記とともにターンが終わります。0.9.25 より前は、失敗した画像のターンは最大 5 回までキューに戻り、そのたびに新しいリクエストを送って、「Relay timeout after 5 attempts」で終わっていました。

<a id="image-not"></a>

### 画像チャットにないもの

リクエストに含まれるのは、テキストと、編集の場合は画像だけです。そのため、読み書きする作業フォルダー、ツール、エージェントからの質問、実行中のターンの軌道修正、バックグラウンドタスク、コンパクト化はありません。**Mode** の項目は表示されますが、効果はありません。[リレーモード](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#openai-image)を参照してください。リレーのホストで動くのはリクエストだけです。

<a id="image-agents"></a>

### 画像チャットでのエージェント <kbd>0.9.25 で追加</kbd>

ほかのセッションのエージェントは、このリレーでもペアリングしたリレーでも、`relay_tool` で画像チャットを開始してプロンプトを送れます。ターンごとにサイズ、品質、枚数、形式、背景、またはプリセットを指定でき、リレーのファイルにある画像を編集用に渡すこともできます。エージェントのターンにも費用がかかり、あなたのターンと同じく[1 日の上限](#daily-cap)に計上されます。[エージェントセッション](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#images)と [`relay_tool` のリファレンス](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#images)を参照してください。

<a id="costs"></a>

## 費用

どちらのプロバイダーも、自分の OpenAI アカウント、またはエンドポイントが属するアカウントに課金されます。OpenAI のエージェントは OAR では計測されません。そのターンには費用の行がなく、トークンは [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#tokens) の **Copilot** タブに表示されます。その支出はプロバイダーのダッシュボードで確認してください。エージェントのターンは、ツールの各ステップが 1 回の往復になるため、多数のモデルリクエストを行うことがあります。

<a id="image-costs"></a>

### 画像のターンの費用 <kbd>0.9.25 で追加</kbd>

リレーは、画像のターンの各試行が終わるたびに、その費用を算出します。基にするのは、OpenAI が報告する使用量と、そのモデルについて OpenAI が公開している料金で、料金は OAR が独自の表に持っています。費用は 3 か所に表示されます。

- **返信の行**の最後に費用が付きます：`2 images · 1536x1024 · gpt-image-2.5-flare · ~USD 0.42`。一部が推定の場合は *(estimate)*（推定）が、表にないモデルの場合は *(price unknown, estimated)*（価格不明、推定）が付きます。[1 日の上限](#daily-cap)の 80% からは、今日の支出も示されます：`· today USD 4.10 of 5.00 (82 %)`
- **会話の `︙` メニュー**には、そのチャットの画像の費用を示す行があります：`OpenAI images: USD 0.84 in this chat (4 images)`
- **[Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#openai-images)** には **OpenAI images**（OpenAI の画像）タブがあり、今日、今月、上限が表示されます。

課金された可能性があるのに OpenAI が使用量を報告しない試行（タイムアウト、サーバーエラー、切れた接続やストリーム）については、リレーはモデル、サイズ、品質から推定した額を計上します。内訳は、画像の出力、届いたプレビュー 1 枚ごとに 100 出力トークン、そして入力分の見込みです。OpenAI は入力の数を公開していないため、入力分はプロンプトに 500 トークン、添付した画像 1 枚ごとに 4,000 トークンとします。表にないモデルは、そのサイズと品質について表にある最も高い価格で計上されます。これらは OAR の数値であり、OpenAI の請求額ではありません。OpenAI の使用状況ページには、そのキーのすべてのリクエストが載っています。

<a id="daily-cap"></a>

### 1 日の上限 <kbd>0.9.25 で追加</kbd>

画像のターンの費用が 1 日で **USD 5** に達すると、リレーは画像のターンを止めます。上限は [**Settings → Providers → OpenAI → Daily image cap (USD)**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#openai)（設定 → プロバイダー → OpenAI → 1 日の画像の上限、USD）で変更できます。`0` は上限なしを意味します。<kbd>0.9.46 で追加</kbd> それ以外の上限は USD 0.01 以上です（以前は、それより小さい値は 0 に丸められ、上限なしになっていました）。1 日はリレーのローカルの日付で、深夜 0 時にリセットされます。
<kbd>0.9.46 で追加</kbd> パイプラインの[音声ステップ](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#audio)には独自の上限 **Daily audio cap (USD)**（1 日の音声の上限、USD）があり、既定は USD 2 で、同じように働きます。

- **各リクエストの前に**、リレーはそのリクエストの推定額を、今日すでにかかった費用に加えます。今日の費用には、推定分と実行中のリクエストも含まれます。合計が上限を超える場合、リクエストは送信されず、ターンは `Today's estimated OpenAI image spend on this relay, USD 4.95, and this turn's estimate, USD 0.17, would pass the daily cap of USD 5.00, so nothing was sent to OpenAI.` のような注記とともに終わります。注記には、設定を開く **OpenAI image cap**（OpenAI の画像の上限）ボタンが付きます。
- **上限に達すると**、画像モデルへの新しいメッセージは、あなたからでもエージェントからでも、キューに入る前に拒否され、`Nothing was sent.` と表示されます。すでに実行中のターンは最後まで実行されます。ほかのモデルのチャットが影響を受けることはありません。
- **警告。** 上限の 80% からは、画像チャットの入力欄の上に今日の支出が琥珀色で表示されます：`Today's OpenAI image spend: USD 4.10 of 5.00`。上限に達すると赤に変わります：`Daily image cap reached: image turns are refused until tomorrow (relay time) or until you allow more today in Settings → Providers → OpenAI`
- **今日の分を許可する。** 上限の欄の下、説明文と今日の支出の行のさらに下にある **Allow past the cap for today**（今日は上限を超えて許可）を押すと、リレーの時刻で深夜 0 時まで画像のターンを実行できます。上限に達した後は、このボタンは **Allow for today**（今日は許可）になります。**Stop allowing**（許可をやめる）で取り消せます。これができるのはあなただけで、設定から行います。エージェントもペアリングしたリレーもできません。

<a id="compare"></a>

## 比較

| | OpenAI (BYOK) | OpenAI Image (BYOK) |
|---|---|---|
| 動くもの | Copilot のランタイム（自分のキーを使用） | リレー（Images API を呼び出す） |
| Copilot CLI が必要 | インストールして一度実行 | インストールして一度実行 |
| 返信 | テキスト、コード、ツールのアクティビティ | メッセージごとに画像 1 ～ 4 枚と費用の行 |
| モデル | 検出されたチャットモデル | `gpt-image-*` と `dall-e-*` |
| New Chat の選択欄 | **Reasoning effort** | **Quality** と **Size** |
| 入力欄の設定 | **Effort** | **Preset**、**Quality**、**Image size**、**Count**、**Format**、**Background** |
| ツール、作業フォルダー、リレーモード | はい | いいえ（**Mode** の項目は効果なし） |
| 軌道修正、バックグラウンドタスク、質問カード | はい | いいえ |
| 続きのメッセージ | 会話が続く | **Edit this image**、または添付した画像 |
| 支出 | OAR では計測しない | ターンごとに費用を算出、[1 日の上限](#daily-cap)あり |

<a id="troubleshooting"></a>

## うまくいかないとき

| 表示される内容 | 原因と対処 |
|---|---|
| **Provider** に OpenAI (BYOK) と OpenAI Image (BYOK) がない | キーが保存されていないか、有効化のスイッチがオフです。**Settings → Providers → OpenAI** を開きます。 |
| チャットの開始時に `OpenAI API key is not configured` と表示される | キーが保存されていません。もう一度保存します。 |
| `Save an OpenAI API key before enabling OpenAI.` | キーを保存していない状態でスイッチをオンにしました。キーを入力し、**Save OpenAI settings** を押します。 |
| 保存後に、モデルの検出が失敗したという通知が表示される（例：`OpenAI model discovery failed (401)`） | エンドポイントがキーを拒否したか、ベース URL が間違っています。設定は保存されています。キーまたは URL を直して、もう一度保存します。 |
| `OpenAI model "name" is not available` | そのモデルが保存済みの一覧にありません。エンドポイントのモデル一覧を確認するか、[**Select Models**](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#select-models)（モデルを選択）で **Refresh**（再読み込み）を押します。 |
| 画像チャットで選べるモデルがない | エンドポイントが `gpt-image-*` や `dall-e-*` のモデルを一覧に載せていません。 |
| `Name a model: … No session was created.` | <kbd>0.9.43 で追加</kbd> エージェントがモデルを指定せずに画像チャットを開始し、そのエージェント自身のセッションのモデルが画像を作らないモデルでした。拒否の応答に示された画像モデルのどれかを指定するか、[**Select Models → OpenAI**](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#select-models) でモデルをオンにします。 |
| `OpenAI refused the image request (401): …` などのステータス | エンドポイントがリクエストを拒否しました。ステータスの後に OpenAI のメッセージが続きます。よくある原因は、キーが正しくない、そのモデルへのアクセス権がない、サイズや品質が拒否された、のいずれかです。 |
| `OpenAI could not be reached; nothing was billed; retry the message.` | リレーがエンドポイントに接続できませんでした。ベース URL とホストのネットワークを確認します。 |
| 返信の最後が `the request may have been billed; retry the message.` になっている（例：`OpenAI did not answer within 180 s (tried twice); …`） | OpenAI が時間内に応答しなかったか、サーバーエラーを返したか、接続が切れたか、呼び出し中にリレーが再起動しました。リレーが試すのは最大 2 回で、3 回目はありません。費用に問題がない場合にだけ再試行してください。応答の遅いエンドポイントには、[`openaiImageGenerateTimeoutMs` と `openaiImageEditTimeoutMs`](https://github.com/oar-sh/oar/wiki/config.json-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#turns) で最大 5 分まで時間を与えられます。[リクエストが失敗したとき](#image-failures)を参照してください。 |
| **Custom…** の下に赤い行が出て、メッセージが入力欄に残る | そのサイズはモデルが受け付けるものではありません。[画像チャットの入力欄](#image-composer)の表を参照してください。 |
| **Preset** の下に `Not for <model>: …` と表示される | プリセットが、そのモデルの受け付けない項目を指定しています。その項目は値がそのまま残ります。 |
| 入力欄の上に *Daily image cap reached*（1 日の画像の上限に到達）と表示される、返信の最後が `… would pass the daily cap of USD 5.00, so nothing was sent to OpenAI.` になっている、またはエージェントの送信が `OPENAI_IMAGE_DAILY_CAP_REACHED` で拒否される | 今日の画像の支出が[1 日の上限](#daily-cap)に達しています。失敗した返信の **OpenAI image cap** を押すか、**Settings → Providers → OpenAI** を開いて、**Daily image cap (USD)** を引き上げるか **Allow for today** を押します。上限はリレーの時刻で深夜 0 時にリセットされます。 |
| `gpt-image-*` のモデルでの Copilot のチャットが拒否される：`"gpt-image-2" makes images: start an OpenAI Image chat (provider openai) for it.` | <kbd>0.9.25 で追加</kbd> Copilot のランタイムは画像を作れません。Copilot のモデル一覧からはこれらのモデルが除かれています。OpenAI Image のチャットを開始してください。 |
| 編集で `The parent generated image is unavailable` と表示される | 画像のファイルがホストからなくなっています。新しい画像から始めます。 |
| `Cannot remove OpenAI API key while N active OpenAI conversation(s) still exist…` | [無効にする、またはキーを削除する](#off)を参照してください。 |
| OpenAI のエージェントが起動しない | ホストに Copilot CLI がインストールされていること（[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#install) を参照）と、モデルがエンドポイントに合っていること（上記のワイヤーフォーマットを含む）を確認します。 |
| チャットが *Copilot SDK not found. Install the GitHub Copilot CLI and run it once (copilot --version); no relay restart is needed. Looked in: …* で失敗する | <kbd>0.9.28 で追加</kbd> リレーが Copilot CLI のランタイムを見つけられませんでした。OpenAI と OpenAI Image のチャットにもこれが必要です。**Settings → Providers → Copilot** から CLI をインストールするか、自分でインストールして `copilot --version` を一度実行してから、もう一度送信します。[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#install) を参照してください。 |

---

<sub>このページは <a href="https://oar.sh/ja/docs/providers/openai/">oar.sh/ja/docs/providers/openai/</a> のコピーです。ここでの変更は上書きされます。</sub>
