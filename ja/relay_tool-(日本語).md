<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/relay_tool) · [Deutsch](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29) · **日本語** · [简体中文](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

`relay_tool` を使うと、エージェントは[*ほかのセッション*](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を扱えます。セッションの一覧表示と読み取り、プロンプトの送信、新しいセッションの開始、返信の待機、相手のエージェントが出した質問への回答、セッションの停止やアーカイブができます。また、見守っているセッションで何かが起きたときに起こしてもらうよう依頼することもできます。<kbd>0.9.39 で追加</kbd> あなたが自分の Chrome から共有したタブでも作業します（[`browser`](#browser)）。

このツールが扱えるリレーは 2 種類です。

- **このリレー**：エージェント自身が動いているリレーです。エージェントは自分のタスクの一部を、ここにあるほかのセッションに任せられます。有効にするまではオフです。<kbd>0.9.7 で追加</kbd>
- **ペアリングしたリレー**：このリレーと[ペアリング](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#pairing)したほかの OAR リレーです。例：ワークステーションのリレーとサーバーのリレー。各会話では、あなたがそのリレーに言及するまでロックされています。

このツールは、これを備えたすべてのプロバイダーで共通です。どのプロバイダーがどの名前で備えているかは、[プロバイダー別](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%83%84%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#by-provider)を参照してください。

<a id="name"></a>

## 名前 <kbd>0.9.18 で追加</kbd>

0.9.17 までは、このツールは `remote_relay` という名前でした。現在はすべてのプロバイダーで `relay_tool` として提示され（Claude のエージェントからは `mcp__relay__relay_tool` に見えます）、アクションとフィールドは同じです。古い名前で記録されたツール行も、このツールとして表示されます。

- **更新時に実行中だったセッション。** セッションのエージェントは、ワーカーの起動時にツールの一覧を受け取ります。ワーカーはリレーの再起動をまたいで動き続けます。そのようなセッションのエージェントは、[**Kill session**](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#kill)（セッションを強制終了）の後などにワーカーが再び起動するまで、このツールを `remote_relay` として持ち続けます。その呼び出しはそのまま動作します。どちらの名前でも、同じ方法でリレーに届きます。リレーを Linux のサービスとして動かしている場合は、ワーカーがリレーと一緒に停止し、新しい名前で戻ってくることがあります。
- **OAR 独自の MCP サーバー**（Grok が使います）は、`remote_relay` の呼び出しを引き続き実行しますが、一覧には載せなくなりました。
- **あなた自身の指示。** 指示、権限ルール、フックで `remote_relay` または `mcp__relay__remote_relay` を指定している場合は、`relay_tool` または `mcp__relay__relay_tool` に変更してください。OAR の MCP サーバー以外では、古い名前は拒否されます。

<a id="what-you-see"></a>

## 表示される内容

- **承認カード。** [質問カード](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#approvals)が確認を求めるのは、会話の中でエージェントが最初のセッションを開始する前、初めてセッションを見守る前、そして会話が *ask* または *plan* の[リレーモード](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#agent-tools)にある間の書き込みアクションの前（毎回）です。
- **返信の中のツール呼び出し。** エージェントのアクティビティには、各呼び出しが 🛰️、アクション、リレー、セッションとともに表示されます。
- **"via agent"：** エージェントが開始したセッションには、[会話リスト](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%AA%E3%82%B9%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#row)とタイトルの下に **via agent · "title"**（エージェント経由 · 「title」）が表示され、エージェントが動いている会話の名前が示されます。<kbd>0.9.11 で追加</kbd> そのセッションは、その会話の下の[セッショングループ](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)に入ります。<kbd>0.9.16 で追加</kbd> エージェントがグループを指定した場合は、そのグループに入ります。
- **"↗ from …"**（… から）：エージェントが送ったプロンプトには、受け取った側で、送信元のリレー、セッション、モデルを示すバッジが付きます。
- **見守り。** ほかのセッションを見守っている会話のヘッダーには **watching N sessions**（N 件のセッションを監視中）が表示されます。[チップ](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E7%9B%A3%E8%A6%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#chip)にはその購読が一覧表示され、それぞれに **Unsubscribe**（購読を解除）ボタンがあります。見守られているセッションには [**watched**（監視中）バッジ](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E7%9B%A3%E8%A6%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#badge)が付きます。

<a id="setup"></a>

## 有効にする

<kbd>0.9.44 で追加</kbd> `relay_tool` は Claude Cloud を除くどのプロバイダーのどのセッションにもあり（そのサンドボックスにはこれまでどおりありません）、リレーはすべての呼び出しを判断します。エージェントがこのツールで何に届くかは、次のものによって決まります。

| エージェントに扱わせる対象 | 操作 |
|---|---|
| このリレー | **Settings → Relays → Agent sessions → Agents may start and use sessions on this relay**（設定 → リレー → エージェントのセッション → エージェントがこのリレーでセッションを開始・使用できる）をオンにします。既定ではオフです。 |
| ほかのリレー | **Settings → Relays** でそのリレーと[ペアリング](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#pairing)し、会話の中でそのリレーに[言及](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#unlock)します（`@name`）。 |
| <kbd>0.9.39 で追加</kbd> 自分の Chrome | **Settings → Browser link → Agents may use linked browsers**（設定 → ブラウザー連携 → エージェントが連携したブラウザーを使用できる）をオンにし、ブラウザーを連携します。そうすると、ペアリングしたリレーがなく、エージェントセッションがオフでも、`relay_tool` はそのブラウザーに届きます。[ブラウザー連携](https://github.com/oar-sh/oar/wiki/%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。 |

何もペアリングしておらず、エージェントセッションがオフなら、[`list_relays`](#list-relays) がそのことを伝えます。

0.9.44 より前は、セッションの CLI が起動時にこのツールを一覧に載せるかどうかをリレーに尋ね、上の表のいずれかが当てはまるときだけ載せていました。オンにしたときにすでに動いていた会話は、エージェントが起動し直してはじめてツールを持ち、リレーの再起動中やリレーが混み合っている間に起動した CLI は、CLI を再起動するまでツールを持ちませんでした。

<a id="relay"></a>

## リレーの指定

`list_relays` 以外のすべてのアクションは、`relay` で指定した 1 つのリレーに対して動作します。

- `"this"`、またはこのリレー自身の名前は、エージェントが動いているリレーを指します。言及は不要です。
- ペアリングしたリレーは、`list_relays` が示すとおりのリレー名またはホストで指定します。

4 つの購読アクション、<kbd>0.9.16 で追加</kbd> 3 つの予約アクション、3 つの質問アクションでは、`relay` を省略でき、その場合は `"this"` を意味します。予約はこのリレーでのみ動作します。

<a id="locked"></a>

### ロックとロック解除

[ペアリングしたリレー](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#unlock)は、次のいずれかが起きるまで、会話の中で**ロック**されたままです。

- あなたが自分のメッセージの中でそのリレーに言及する：`@` を入力して選ぶか、その名前またはホスト名を書きます。名前が IP アドレスまたは `localhost` のリレーは、先頭に `@` を付けた場合にだけ言及と見なされます。
- そのリレー上のエージェントが会話に書き込む。すると、こちらのエージェントが回答できるように、そのリレーが開かれます。

一度ロックが解除されると、その会話の残りの間は開いたままです。ロックされたリレーは `list_relays` 以外のすべてのアクションを拒否し、エージェントには、そのリレーに言及するようあなたに頼むよう伝えられます。

<a id="permissions"></a>

## 権限と承認

<a id="agents-may"></a>

### ペアリングしたリレーで許可されること

ペアリングした各リレーには、**Settings → Relays** に [**Agents may**](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#agents-may)（エージェントの権限）のレベルがあります。新しいペアリングは **Full**（フルアクセス）から始まります。

| レベル | アクション |
|---|---|
| **Read only**（読み取り専用）（`read`） | `relay_info`、`usage`、`list_sessions`、`read_session`、`read_task_output`、`wait`、`subscribe`、`unsubscribe`、`list_subscriptions`、`transfer_subscriptions` |
| **Read and prompt**（読み取りとプロンプト）（`prompt`） | 上記と `send` |
| **Full**（`full`） | 上記と `create_session`、<kbd>0.9.16 で追加</kbd> `update_session`、`stop`、`archive`、<kbd>0.9.39 で追加</kbd> `browser`。`answer_question` も含まれますが、<kbd>0.9.27 で追加</kbd> どの質問に対しても拒否されます（[下記](#answer-question)） |

`list_relays` にはレベルは不要です。このリレー自身は常に **Full** として扱われます。

相手側では、[**Accept prompts from other relays' agents**](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#inbound)（他のリレーのエージェントからのプロンプトを受け付ける）（ペアリングしたリレーの **Settings → Relays**）をオフにすると、ほかのリレーのエージェントがそこで変更または監視できることがすべて無効になります。プロンプトの送信、セッションの開始、回答、停止、アーカイブ、セッションの購読です。セッションの一覧表示と読み取り、タスク出力の読み取り、待機、`relay_info` と `usage` は引き続き動作します。

<a id="approvals"></a>

### 確認を求められるとき

| 状況 | 起きること |
|---|---|
| 会話が *ask* または *plan* の[リレーモード](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#agent-tools)にあり、エージェントが書き込みアクション（`send`、`create_session`、`update_session`、`answer_question`、`stop`、`archive`）を呼び出す | 質問カードが毎回確認します。 |
| <kbd>0.9.16 で追加</kbd> 会話で初めての `update_session` を、その会話が開始していないリレー上のセッション（あなたのもの、別のエージェントのもの、またはそのエージェントを開始したもの）に対して行う | カードに、そのセッションと何が変わるかが示されます。**Allow**（許可）は、その会話がそのリレー上のそのようなセッションに対して後で行う変更すべてに適用されます。**Deny**（拒否）はその呼び出しを拒否します。[`update_session`](#update-session) を参照してください。 |
| 会話の中で、このリレーに対する初めての `create_session` | [承認カード](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#approval)に、プロバイダー、フォルダーまたはリポジトリ、<kbd>0.9.16 で追加</kbd> 指定したグループ、プロンプトが示されます。**Allow** は、その会話のエージェントが後で開始するすべてのセッションに適用され、リレーの再起動後も有効です。**Deny** はその 1 回の呼び出しを拒否します。 |
| <kbd>0.9.34 で追加</kbd> **Create session groups**（セッショングループの作成）が **Ask**（確認する）で、その会話に **Allow for this session**（このセッションでは許可）がないときに、`create_session` または `update_session` がまだないセッショングループを指定した | エージェントのターンにカードが表示されます。**Allow once**（今回だけ許可）、**Allow for this session**、**Always allow**（常に許可）、**No**（いいえ）から選びます。[グループを作る](#create-group-new)を参照してください。 |
| 会話でのそのリレーに対する初めての `subscribe`、および `all` への `subscribe` のすべて | [承認カード](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E7%9B%A3%E8%A6%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#approval)に、セッションとリレーが示されます。 |
| `transfer_subscriptions` | 常に確認します。 |
| エージェントが、あなたからのメッセージなしにほかのエージェントへ 30 件のプロンプトを送った（[ループ防止](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#loop-guard)） | 次の 1 件は、どのモードでも先に確認します。**Allow** でカウントが最初からになります。<kbd>0.9.28 で追加</kbd> **Allow for this session**（このセッションでは許可）を選ぶと、**Settings → Relays** で取り消すまで、その会話では確認もしなくなります。件数はそこにある **Loop guard**（ループ防止）の設定で、0 にすると確認しません。<kbd>0.9.16 で追加</kbd> カウントをリセットするのは、あなたが書いたメッセージだけです。リレーイベント、使用量の上限後のフォローアップ、再起動後のメモではリセットされません。ほかのセッションへの予約も数えられます（[予約](#schedules)）。<kbd>0.9.28 で追加</kbd> 呼び出し元のエージェントを開始したセッションへの `send` は、呼び出し元のターンにそのセッションのプロンプトとあなた自身のメッセージしか含まれていない間は数えられません。 |
| <kbd>0.9.16 で追加</kbd> *ask* または *plan* モードでの、ほかのセッションに対する `schedule` | 質問カードに時刻とプロンプトが示されます。エージェント自身の会話に対する予約では何も確認しません。 |

<kbd>0.9.20 で追加</kbd> [プラン専用](#plan-only)の会話のエージェントは、これらのルールでは *plan* にいるものとして扱われます。**Approve plan**（プランを承認）の後の *agent* の 1 ターンの間も同じです。その `create_session` の既定も *plan* です。`send` のカードにモードが表示されるのは、エージェントがモードを指定した場合だけです。

<a id="local-rules"></a>

### このリレー上のセッションのルール

- **作業できるのは最大 4 つ。** 1 つの会話のエージェントが開始したセッションのうち、[ターンがキューに入っているか実行中](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%AD%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#queue)でいられるのは同時に 4 つまでです。5 つ目は、どれかが終わるまで拒否されます。
- **1 階層のみ。** エージェントが作成したセッションは、自分ではセッションを作成できません。<kbd>0.9.16 で追加</kbd> ただし、そのセッションに対してあなたが [**Agents in this conversation may start sessions**](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#may-create)（この会話のエージェントにセッションの開始を許可）をオンにした場合は別です。そのとき `list_sessions` と `read_session` には `"mayCreateSessions": true` が表示されます。このスイッチはどのエージェントも設定できません。
- **自分自身は対象外。** エージェントは、自分が動いている会話に対して `send`、`wait`、`stop`、`archive` を行うことも、自分の質問に回答することも、<kbd>0.9.16 で追加</kbd> その設定を変更することもできません。
- **あなたのアカウント。** エージェントが開始したセッションは、このリレーのプロバイダーアカウントを使い、その[使用状況](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)に計上されます。
- リレーがこれらのセッションを自動でアーカイブすることはありません。あなたがアーカイブまたは削除するか、エージェントがアーカイブするまで、一覧に残ります。

<a id="across-relays"></a>

### リレーをまたぐ場合

- すでに 2 つのリレーを経由したプロンプトは、あなた自身がロックを解除したリレーでない限り、3 つ目のリレーには渡されません。読み取りと待機は、この制限を受けません。
- <kbd>0.9.26 で追加</kbd> ペアリングしたリレーのエージェントが開始したセッションは、そのターンが自分のリレー上のセッションからのプロンプトも受けて動いている場合でも、自分を開始したセッションへいつでも `send` できます。そのリレー上のほかのセッション、3 つ目のリレー、`create_session` は、引き続き制限の対象です。
- 相手のエージェントが受け取るプロンプトは、別のエージェントが話しかけていることを示す行で始まります。
  `[Remote prompt from an agent on relay "…" · session "…" · model · acting for the user]`
- この方法で開始したターンでは、相手のリレーで「reply ready」の[通知](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%83%E3%82%B7%E3%83%A5%E9%80%9A%E7%9F%A5-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#events)は送られません。質問カードの通知は引き続き届きます。
- リモートの[アドレス](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#addresses)には `https://` を使う必要があります。プレーンな `http://` は、ループバックアドレスとプライベートネットワークの範囲でのみ受け付けられます。

<a id="actions"></a>

## アクション

どの呼び出しも `action` を指定します。表には、それぞれに必要なものを示します。レベルは、ペアリングしたリレーでそのアクションを許可する最も低い **Agents may** の設定です。

| アクション | 内容 | 必要なもの | レベル |
|---|---|---|---|
| [`list_relays`](#list-relays) | リレーと、それぞれのロックが解除されているか | | なし |
| [`relay_info`](#relay-info) | リレーのプロバイダー、モデル、フォルダー。要約または全体 | `relay` | read |
| [`usage`](#usage) | 各プロバイダーのプランの残り | `relay` | read |
| [`list_sessions`](#list-sessions) | セッションを探す | `relay` | read |
| [`read_session`](#read-session) | セッションの最近のメッセージを読む | `relay`、`session` | read |
| [`read_task_output`](#read-task-output) | バックグラウンドコマンドの出力の末尾を読む | `relay`、`session`、`task_id` | read |
| [`read_worker_log`](#read-worker-log) | <kbd>0.9.30 で追加</kbd> 呼び出し元のセッション自身のワーカーログの末尾を読む | `relay` `"this"` | このリレーのみ |
| [`send`](#send) | 既存のセッションにプロンプトを送る | `relay`、`session`、`text` | prompt |
| [`create_session`](#create-session) | 最初のプロンプトを付けてセッションを開始する | `relay`、`text` | full |
| [`update_session`](#update-session) | <kbd>0.9.16 で追加</kbd> 次のターン以降のセッションの設定を変更する | `relay`、`session`、設定 1 つ | full |
| [`wait`](#wait) | 返信を待ち続ける | `relay`、`session`、`message_id` | read |
| [`answer_question`](#answer-question) | 相手のエージェントが出した質問に回答する | `relay`、`question_id`、`answer` または `choices` | full |
| [`stop`](#stop) | 実行中のターンを停止する | `relay`、`session` | full |
| [`archive`](#archive) | セッションをアーカイブする | `relay`、`session` | full |
| [`subscribe`](#subscribe) | セッションのイベントで起こしてもらう | `sessions` | read |
| [`unsubscribe`](#unsubscribe) | 購読を終了する | `subscription_id` | read |
| [`list_subscriptions`](#list-subscriptions) | 購読を表示する | | read |
| [`transfer_subscriptions`](#transfer-subscriptions) | ほかの会話の購読を引き継ぐ | `from` | read |
| [`schedule`](#schedule) | <kbd>0.9.16 で追加</kbd> このリレーに、後でプロンプトを 1 回または繰り返しキューに入れさせる | `text`、`at` または `every_minutes` | このリレーのみ |
| [`list_schedules`](#list-schedules) | <kbd>0.9.16 で追加</kbd> 会話の予約を表示する | | このリレーのみ |
| [`unschedule`](#unschedule) | <kbd>0.9.16 で追加</kbd> 予約を終了する | `schedule_id` | このリレーのみ |
| [`ask`](#ask) | <kbd>0.9.16 で追加</kbd> 回答を待たずにあなたに質問する | `question` | 自分のセッションではなし、ほかのセッションでは prompt |
| [`list_questions`](#list-questions) | <kbd>0.9.16 で追加</kbd> 会話の ask を表示する | | read |
| [`withdraw`](#withdraw) | <kbd>0.9.16 で追加</kbd> ask を取り下げる | `question_id` | read |
| [`list_projects`](#projects) | <kbd>0.9.35 で追加</kbd> プロジェクトの一覧を取得する | | read |
| [`read_project`](#projects) | <kbd>0.9.35 で追加</kbd> プロジェクトのマイルストーン、スライス、リンク、最近の履歴を読む | `project` | read |
| [`next_slice`](#projects) | <kbd>0.9.35 で追加</kbd> 依存先がすべて検証済みの、最初の準備済みスライスを示す | `project` | read |
| [`update_slice`](#projects) | <kbd>0.9.35 で追加</kbd> スライスを進める、メモを変える、リンクを追加する | `project`、`slice` | prompt |
| [`update_project`](#projects) | <kbd>0.9.35 で追加</kbd> プロジェクトを作る、変更する、マイルストーンとスライスを計画する、マイルストーンを完了にする | `project` | full |
| [`browser`](#browser) | <kbd>0.9.39 で追加</kbd> 自分の Chrome から共有したタブで作業します | `relay`、`op` | full |
| [`list_pipelines`](#pipelines) | <kbd>0.9.45 で追加</kbd> パイプラインを一覧にする。それぞれ `use` 行付き | | read |
| [`read_pipeline`](#pipelines) | <kbd>0.9.45 で追加</kbd> パイプラインを読む。テキスト、問題、リビジョン、スイッチ、呼び出し | `pipeline` | read |
| [`update_pipeline`](#pipelines) | <kbd>0.9.45 で追加</kbd> パイプラインの作成、変更、有効化、削除、復元 | `pipeline`、`version`（`create` のときは不要） | full |
| [`run_pipeline`](#pipelines) | <kbd>0.9.45 で追加</kbd> 実行を開始し、`wait_seconds` で待つ | `pipeline` | prompt |
| [`read_run`](#pipelines) | <kbd>0.9.45 で追加</kbd> 実行とそのステップを読む、またはパイプラインの実行を一覧にする | `run` または `pipeline` | read |
| [`control_run`](#pipelines) | <kbd>0.9.45 で追加</kbd> 実行の一時停止、再開、キャンセル、停止、再試行、作業の差し戻し、パイプラインのスイッチの設定 | `run` と `control`、または `pipeline` と `controls` | prompt |
| [`step_result`](#pipelines) | <kbd>0.9.45 で追加</kbd> セッション自身のパイプラインのステップの結果を渡す。渡せるのはそのステップのセッションだけ | `run`、`step` | read |

<kbd>0.9.45 で追加</kbd> プロジェクトとパイプラインについては、それを保持するリレーもレベルを確認します。呼び出し側のリレーが何を許していても、そのリレーはペアリングしたリレーからの呼び出しを、この表のレベルに従って、そのリレーに対する自分の **Agents may** のレベルに制限します。コミットの確認の結果には *prompt* が必要で、プロジェクトの移動、担当の解除、グループの関連付けにはレベルは要りません。レベルに満たないときの答えは `REMOTE_RELAY_FORBIDDEN` で、必要な権限とレベルが示され、何も読まれず、何も変わりません。呼び出し側のエージェントには、そのリレーに禁止されたものとして見えます。権限なしで保存されたペアリングは *full* のままで、不明な権限は *read* として扱われます。

結果は JSON で、<kbd>0.9.32 で追加</kbd> インデントはありません。成功した呼び出しには `"ok": true`、対象の `relay`、1 行の `summary` が含まれます。失敗した呼び出しには `"ok": false`、`code`、`error` のテキストが含まれます（[エラー](#errors)）。以下の例では、架空の名前と ID を使って主なフィールドを示します。

<kbd>0.9.16 で追加</kbd> アクションが受け取らない引数が、何の知らせもなく捨てられることはありません。`create_session` と `update_session` は `REMOTE_RELAY_INVALID_INPUT` で呼び出しを拒否し、自分の引数を挙げ、何も変更しません。
`create_session does not take: session. Its arguments: relay, text, provider, model, cwd, repo, branch, mode, effort, title, group, wait_seconds, planOnly. Nothing was created.`
ほかのアクションはそのまま実行され、受け取らなかった引数を結果の `ignored` に最大 20 件まで挙げます。空の値（`null`、`""`、`false`、空のリスト）は引数なしと見なされます。プロバイダーによっては、すべてのフィールドを送ってくるためです。

<a id="finding"></a>

### リレーとセッションを探す

<a id="list-relays"></a>

#### `list_relays`

ペアリングしたリレーを、`name`、`url`、`online`、`version`、`permission`、`unlocked` とともに一覧表示します。エージェントセッションが有効なときは、このリレーが `"self": true` の印付きで先頭に来ます。このリレーの待機の上限も返します。言及なしでも、`relay` なしでも動作する唯一のアクションです。<kbd>0.9.44 で追加</kbd> 何もペアリングしておらず、エージェントセッションがオフのリレーでは、そのことを伝えます。
<kbd>0.9.46 で追加</kbd> `list_relays` と `relay_info` は、リレーの `storageHold` も示します。`null`、または[保留](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#storage-hold)とその原因、空き容量、開始時刻です。

```json
{ "action": "list_relays" }
```

```json
{
  "ok": true,
  "summary": "list_relays: 2 relays, 1 unlocked",
  "self": { "name": "desk" },
  "relays": [
    { "name": "desk", "self": true, "online": true, "version": "0.9.19", "permission": "full", "unlocked": true },
    { "name": "build-box", "url": "https://build-box.example.com", "online": true, "version": "0.9.19", "permission": "full", "unlocked": false }
  ],
  "limits": { "maxWaitSeconds": 600, "maxActiveSessions": 4 }
}
```

<a id="relay-info"></a>

#### `relay_info`

リレーが提供するものを返し、エージェントが新しいセッションのプロバイダー、モデル、フォルダーを選べるようにします。名前、バージョン、プラットフォーム、エージェントのプロンプトを受け付けるかどうか、各プロバイダーとそのモデル、reasoning effort、既定の作業フォルダーと最近の作業フォルダー、[リレーモード](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#modes)です。
<kbd>0.9.30 で追加</kbd> Copilot が[オフ](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#switch)になっているリレーは、Copilot（`github`）を設定されていないものとして示します。まだ 0.9.29 のリレーから見ると設定済みとして示されますが、Copilot がオフのそのリレーでの Copilot の `create_session` はやはり拒否され、何も作成されません。
<kbd>0.9.46 で追加</kbd> `toolKeys`、つまりセッションの [`tools`](#session-tools) で指定できるキーも一覧にします。

```json
{ "action": "relay_info", "relay": "build-box" }
```

<kbd>0.9.32 で追加</kbd> ほかの引数がなければ、要約を返します。プロバイダーごとに `modelCount` と、そのモデルが受け付ける `efforts` を含みますが、モデルの一覧は含みません（<kbd>0.9.43 で追加</kbd> `defaultModel` も含みません。既定のモデルを持つプロバイダーはないためです。0.9.43 より前は、要約に既定のモデルとそのモデルが受け付ける effort が含まれていました）。最近のアクティビティがある 15 件のセッショングループと、残りの数を示す `moreGroups`、最近のフォルダー 8 件、さらに詳しく得る方法を示す `hint` も含みます。`provider` を指定するとそのプロバイダーのモデルと、それぞれが受け付ける effort を一覧にし、`verbose: true` を指定すると 0.9.32 より前と同じく、すべての一覧を完全な形で返します。不明なプロバイダーは、名前の一覧とともに拒否されます。答えを組み立てるのはエージェントが動いているリレーなので、0.9.31 のペアリングしたリレーに対しても同じ答えになります。

```json
{ "action": "relay_info", "relay": "build-box", "provider": "claude" }
```

<kbd>0.9.16 で追加</kbd> リレーの[セッショングループ](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)も `groups` に挙げます。そこでの [`create_session`](#create-session) が指定できるグループです。それぞれに `id`、`name`（サイドバーに表示される名前。誰も名前を付けていないグループでは先頭セッションのタイトル）、`memberCount` があり、最近のアクティビティがあるグループから順に並びます。削除されていないセッションが少なくとも 1 つあるグループだけが、最大 50 件まで挙げられます。それより多い場合は、`groupsTotal` が総数を示します。<kbd>0.9.32 で追加</kbd> 要約に含まれるのはそのうち 15 件で、`verbose: true` ではすべてです。メンバーの ID とタイトルは含まれません。リレーのグループを読み取れない場合（例：古い OAR が動いている）、`groups` は `null` になり、`groupsNote` がその理由と、そこでは `create_session` が `group` を受け取れないことを示します。

```json
"groups": [
  { "id": "grp_…", "name": "Release 2.4", "memberCount": 3 },
  { "id": "grp_…", "name": "Review: server/", "memberCount": 2 }
]
```

<kbd>0.9.25 で追加</kbd> [画像チャット](#images)のために、リレーがプロンプトで画像を受け付けるかどうか（`imageInputs`）も示し、プロンプトで指定できるプリセットを `imagePresets` に挙げます。5 つの組み込みプリセットと、オーナー自身のプリセットです。

<a id="usage"></a>

#### `usage` <kbd>0.9.10 で追加</kbd>

リレー上の各プロバイダーのプランに何が残っているかを返します（[Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) を参照）。エージェントはこれで、コストのかかる作業を始める前に確認できます。プロバイダーごとのステータスとメーター（使用量、枠、残り、使用率、リセット時刻）、そこで Claude の[使用量の上限によってターンが一時停止](https://github.com/oar-sh/oar/wiki/%E4%BD%BF%E7%94%A8%E9%87%8F%E3%81%AE%E4%B8%8A%E9%99%90%E3%81%AB%E9%81%94%E3%81%97%E3%81%9F%E3%81%A8%E3%81%8D-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)しているかどうかです。設定されていないプロバイダーや追跡されていないプロバイダーは、そのように示されます。<kbd>0.9.30 で追加</kbd> リレーで Copilot が[オフ](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#switch)になっている間、応答に Copilot の項目はありません。<kbd>0.9.25 で追加</kbd> `openaiImages` は、リレーの今日の OpenAI の画像の支出、[1 日の上限](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#daily-cap)、残りの額を示します（例：`today USD 1.20 of the daily cap of USD 5.00 (24 %), USD 3.80 left`）。アカウント名、アドレス、トークンが含まれることはありません。

```json
{ "action": "usage", "relay": "this" }
```

<a id="list-sessions"></a>

#### `list_sessions`

セッションを、`id`、`title`、`provider`、`model`、`state`、`cwd`、最後のアクティビティの時刻、メッセージ数とともに一覧表示します。`state` は `running_turn`、`background_only`（エージェントは回答済みで、[バックグラウンドの作業](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)がまだ動いている）、`idle` のいずれかです。`tasks` には、バックグラウンドエージェントとシェルタスクが挙げられます。

<kbd>0.9.11 で追加</kbd> [セッショングループ](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)に入っているセッションには `group` もあります。その `id`、`name`、そのグループでのセッションの `role`（`head` または `member`）です。<kbd>0.9.16 で追加</kbd> `create_session` は、作成するセッションを既存のグループに入れられます。[`update_session`](#update-session) は、セッションをグループに移動したり、グループから外したりできます。<kbd>0.9.34 で追加</kbd> どちらも、新しいグループを作るのはあなたが[許可](#create-group-new)したときだけです。グループの名前変更、解除、並べ替えはあなたが行います。

<kbd>0.9.20 で追加</kbd> [プラン専用](#plan-only)のセッションには、ここでも `read_session` でも `"planOnly": true` があります。

<kbd>0.9.21 で追加</kbd> ワーカープロセスを持つセッションには、ここでも `read_session` でも `worker` があります。その `kind`、起動したときの `buildId`、そして `stale`（そのリレーと異なるコードで動いている間は `true`）です。リレーは、そのようなワーカーをセッションがアイドル状態になった時点で入れ替えます。[更新後のワーカー](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#recycle)を参照してください。0.9.21 より古いペアリングしたリレーでは、`buildId` は `null` になり、`stale` になることはありません。<kbd>0.9.48 で追加</kbd> 古いワーカーが待っている間は、`worker.hold` が何を待っているかを示します。`turn`、`question`、`compaction`、`background`、`settle`（ターン後の数秒間）、`quiet` のいずれかです。

| パラメーター | 型 | 既定値 | |
|---|---|---|---|
| `scope` | `active` \| `recent` \| `all` | `recent` | `active`：現在作業中。`recent`：新しい順。`all`：すべてをページ送りで取得。 |
| `query` | テキスト | | タイトルにこの文字列を含むセッションだけ |
| `limit` | 1–100 | 20 | ページサイズ。<kbd>0.9.43 で追加</kbd> `scope` が `all` のとき、1 ページは最後のセッションがあるグループの終わりまで続きます。`limit` を超えることもあり、大きなグループのセッションが飛ばされることはありません |
| `cursor` | テキスト | | 前のページの `nextCursor` |

```json
{ "action": "list_sessions", "relay": "build-box", "scope": "active" }
```

<a id="read-session"></a>

#### `read_session`

セッションの最近のメッセージを、そこで起きていることとあわせて読みます。`state`、まだ書かれている途中の返信（`inFlight`）、回答を待っている `pendingQuestions`（<kbd>0.9.16 で追加</kbd> それぞれに `kind` があり、[ask](#asks) なら `ask`、セッションが待っているカードなら `ask_user`）です。<kbd>0.9.11 で追加</kbd> グループに入っているセッションでは、`group` にほかのメンバーが最大 50 件まで加わります。それぞれに `id`、`title`、`role`、`state` があり、アーカイブされている場合は `archived` もあります。

| パラメーター | 型 | 既定値 | |
|---|---|---|---|
| `session` | ID | 必須 | `list_sessions` または `create_session` から |
| `last` | 1–50 | 10 | 最近のメッセージを何件読むか |
| `before` | テキスト | | さかのぼって読むための、前回の読み取りの `olderCursor` |
| `include_activity` | true \| false | false | 各返信のツールのアクティビティ行を含める |
| `max_chars` | 500–50000 | 12000 | 結果全体のテキスト量の上限。長いメッセージは切り詰められ、`truncated` の印が付きます |

```json
{ "action": "read_session", "relay": "build-box", "session": "3f9c…", "last": 5 }
```

<kbd>0.9.12 で追加</kbd> セッションの各 `tasks` には、`taskId` と `output`（[`read_task_output`](#read-task-output) で読める出力があるかどうか）もあります。出力がファイルに書かれるコマンドでは、実行中は `health` があり、`minutesSinceOutput`、`quiet`、`quietAfterMinutes`（リレーの[無出力の設定](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#quiet)）を示します。テスト実行の `counts` があれば、それも含まれます。

<a id="read-task-output"></a>

#### `read_task_output` <kbd>0.9.12 で追加</kbd>

バックグラウンドのシェルコマンドまたはモニターの出力の末尾を読みます。[タスクコンソール](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#console)に表示されるのと同じ出力で、タスクの実行中と、終了後 1 時間の間読めます。エージェントは、別のリレー上のビルドがまだ動いているか、無出力になったか、テストが失敗したかを、それを開始したエージェントに尋ねずに確認できます。

| パラメーター | 型 | 既定値 | |
|---|---|---|---|
| `session` | ID | 必須 | タスクを実行しているセッション |
| `task_id` | ID | 必須 | `read_session` の `tasks` にある `taskId` |
| `lines` | 1–500 | 200 | 最後の何行を読むか |

結果には次のものが含まれます。`task`（説明、種類、開始時刻、`status`、`exitCode`）、`tail`（行。色なしのプレーンテキストで、繰り返された行には `[×N]` の印が付きます）、その前にまだ行がある場合の `truncated`、タスクの実行中は `stall`（最後の出力からの分数と、リレーの設定に照らした `quiet`）、出力が[テスト実行](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#test-runs)の場合はランナーと、成功・失敗・スキップしたテストの数を示す `counts` です。認証情報はコンソールと同じように伏せられます。出力の末尾しか存在しない場合、出力がもう残っていない場合、エージェントのプロセスに出力を要求したため数秒後に呼び出しを繰り返すべき場合は、`note` がそのことを伝えます。

```json
{ "action": "read_task_output", "relay": "build-box", "session": "3f9c…", "task_id": "b7k2…", "lines": 50 }
```

```json
{
  "ok": true,
  "summary": "read_task_output → build-box session 3f9c2a1e task b7k2m9q4: 50 lines, running, last output 14 min ago, 412 passed, 2 failed",
  "task": { "id": "b7k2…", "description": "npm test", "type": "local_bash", "status": "running", "exitCode": null },
  "stall": { "minutes": 14, "since": "2026-10-18T09:12:00.000Z", "quiet": true, "quietAfterMinutes": 10 },
  "counts": { "runner": "vitest", "passed": 412, "failed": 2, "skipped": 0, "final": false },
  "tail": ["…"],
  "truncated": true
}
```

実行中ではなく、過去 1 時間以内に終了したのでもないタスクには `REMOTE_RELAY_NOT_FOUND` が返ります。0.9.12 より古いリレーは `REMOTE_RELAY_UNSUPPORTED` を返します。

<a id="read-worker-log"></a>

#### `read_worker_log` <kbd>0.9.30 で追加</kbd>

呼び出し元のセッションが動いているリレー上で、そのセッション自身のワーカーログの末尾を読みます。[**📜 Worker log**](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#worker-log) があなたに表示するのと同じログで、認証情報は伏せられます。エージェントは、自分のワーカーがなぜエラーを報告したかを、あなたにログを開いてもらわずに調べられます。

| パラメーター | 型 | 既定値 | |
|---|---|---|---|
| `relay` | `"this"` | 必須 | セッションが動いているリレーのみ |
| `lines` | 1–500 | 200 | 最後の何行を読むか |

結果には次のものが含まれます。`tail`（行。色なしのプレーンテキストで、繰り返された行には `[×N]` の印が付きます）、その前にまだ行がある場合の `truncated`、そして `log` です。これには、プロバイダー、セッション、ファイルの `path`、`size`、`lastWriteAt` と、`previous` に再起動時のローテーションで以前のログが移された古いファイル（`.1`）が入ります。まだ何も書いていないワーカーでは、`tail` が空で、ログのフォルダーと `note` が返ります。

`session` は受け付けません。ワーカーログを読めるのはその会話自身だけなので、セッションを指定すると `REMOTE_RELAY_INVALID_INPUT` で、別のリレーを指定すると `REMOTE_RELAY_UNSUPPORTED` で拒否されます。別のリレー上のセッションには、自分のログを読んで引用するよう頼めます。**Agent sessions** の設定は必要ありません。

```json
{ "action": "read_worker_log", "relay": "this", "lines": 100 }
```

<a id="prompting"></a>

### プロンプトの送信

<a id="send"></a>

#### `send`

既存のセッションにプロンプトをキューに入れ、返信を待ちます。

| パラメーター | 型 | 既定値 | |
|---|---|---|---|
| `session` | ID | 必須 | |
| `text` | テキスト、最大 100,000 文字 | 必須 | プロンプト |
| `wait_seconds` | 0–3600 | 120 | 返信を待つ時間。`0` ではすぐに戻ります。[待機](#waiting)を参照してください。 |
| `if_busy` | `queue` \| `fail` | `queue` | `queue` は、プロンプトを実行中のターンの後ろに追加するか、プロバイダーが対応していればそのターンを軌道修正します。`fail` は、セッションが作業中なら拒否します。 |
| `mode` | `plan` \| `ask` \| `agent` \| `autopilot` | セッション自身のモード | そのターンの[リレーモード](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)。<kbd>0.9.20 で追加</kbd> 指定しない場合、セッションのモードはそのままです。以前は、呼び出し元のセッションのモードでターンが実行されていました。[プラン専用](#plan-only)のセッションでは、`plan` 以外は拒否されます |
| `model` | テキスト | セッションのモデルのまま | セッションをこの[モデル](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)に切り替えます。<kbd>0.9.13 で追加</kbd> 先に確認されます。[受け付けられるモデル](#models)を参照してください。<kbd>0.9.43 で追加</kbd> 自身のモデルを持たないセッションは、そのメッセージが最後に指定したモデルを使います。それもなければ、Copilot のセッションへの送信は拒否されます（409 `CONVERSATION_MODEL_REQUIRED`、「Choose a model in ⚙ and send again. Nothing was sent.」） <kbd>0.9.45 で追加</kbd> 自身のモデルを持たない Claude、Claude API、DeepSeek のセッションは、固定されたモデルで、それもなければ保存済みのモデル設定で動き、そのモデルを固定します。どちらもなければ、送信は 409 `CONVERSATION_MODEL_REQUIRED` とそのプロバイダーのモデル一覧とともに拒否されます。これらのプロバイダーでは、保存済みまたは固定された `auto` はモデルなしとみなされます |
| `effort` | テキスト | セッションの設定のまま | [reasoning effort](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#effort)。例：`low`、`medium`、`high`。そのモデルが受け付けるかどうかは相手のリレーが判断します。DeepSeek のセッションは `low`、`high`、`max` で動作し、ほかの名前はそれらに対応付けます。例：`medium` は `high` になります（[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#reasoning-effort)） |
| `images` | 絶対パス、4 つまで | なし | <kbd>0.9.25 で追加</kbd> [画像セッション](#images)のみ：対象のリレー上の PNG、JPEG、WebP のファイルで、モデルが編集する、または元にするもの。最初のファイルがベースになります |
| `image` | オブジェクト | セッションの既定値 | <kbd>0.9.25 で追加</kbd> [画像セッション](#images)のみ：このターンの `size`、`quality`、`count`、`output_format`、`background`、`preset` |
| `provider` | `claude` \| `claude-api` | セッションの課金のまま | <kbd>0.9.18 で追加</kbd> Claude のセッションのみ：`claude`（サブスクリプション）または `claude-api`（API キー）。もう一方の課金を指定すると、このメッセージとともに、次のターンから[セッションが切り替わります](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#switch-billing)。[課金の切り替え](#send-billing)を参照してください |

```json
{ "action": "send", "relay": "build-box", "session": "3f9c…", "text": "Did last night's deploy go through? Answer in two lines." }
```

```json
{
  "ok": true,
  "relay": "build-box",
  "status": "done",
  "session": "3f9c…",
  "message_id": "b41e…",
  "reply": { "text": "Yes. The deploy finished at 02:14 and the health check is green.", "model": "…" }
}
```

<a id="send-billing"></a>

#### Claude セッションの課金の切り替え <kbd>0.9.18 で追加</kbd>

`provider` を付けた `send` は、Claude のセッションをサブスクリプションと Claude API キーの間で移し、メッセージを送ることを 1 回の呼び出しで行います。切り替えが拒否されれば何も送られず、メッセージが拒否されれば何も切り替わりません。もう一方の課金が、対象のリレーで設定されている必要があります。承認カードが出る場合、そこには `Switches billing to API key` または `Switches billing to subscription` と表示されます。

- 対象のリレーが切り替えを拒否した場合、そこで Claude API または Claude が設定されていないか[月間上限](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#monthly-cap)に達しているときは `REMOTE_RELAY_PROVIDER_UNAVAILABLE` が、セッションのモデルが相手側の一覧にないときは `REMOTE_RELAY_UNKNOWN_MODEL` が返ります。`remoteCode` には、そのリレー自身のコードが入ります。例：`CLAUDE_API_CAP_REACHED`。
- 0.9.18 より前のリレーは切り替えられません。呼び出しは `REMOTE_RELAY_UNSUPPORTED` で拒否され、何も送られません。
- `provider` がなければ、セッションは課金方法を維持します。上限に達している間に API キーで動くセッションへ `send` すると拒否され、何もキューに入りません。`provider: "claude"` を付けて送ってサブスクリプションに移すか、上限を引き上げるようユーザーに頼んでください。

<a id="create-session"></a>

#### `create_session`

新しいセッションを開始し、最初のプロンプトを渡します。新しいセッションは開始元の会話について何も知らないため、プロンプトはそれだけで意味が通じる必要があります。

`send` と同じく `text`、`wait_seconds`、`mode`、`model`、`effort` を受け取り、さらに下のパラメーターを受け取ります。`send` と違い、`mode` を省略すると呼び出し元のセッションのモードになります。

| パラメーター | 型 | 既定値 | |
|---|---|---|---|
| `provider` | `github` \| `openai` \| `claude` \| `cursor` \| `grok` \| `claude-cloud` \| `deepseek` <kbd>0.9.17 で追加</kbd> \| `claude-api` <kbd>0.9.18 で追加</kbd> | 呼び出し元のプロバイダー | 対象のリレーで[有効](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%83%90%E3%82%A4%E3%83%80%E3%83%BC%E3%81%AE%E6%A6%82%E8%A6%81-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#switching-on)になっている必要があります。<kbd>0.9.19 で追加</kbd> ツールはどのプロバイダー ID でも受け付けます。呼び出し元のセッションが動いているリレーが、[`relay_info`](#relay-info) が示す現在のプロバイダーと照合し、拒否するときはそれらを示します。対象のリレーでそのプロバイダーが有効になっている必要があるのは変わりません。そのため、0.9.19 以降で起動したセッションは、後の更新で加わったプロバイダーを再起動なしで使えます。<kbd>0.9.30 で追加</kbd> Copilot が[オフ](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#switch)になっているリレーでは、Copilot で動くことになる `create_session` は、Copilot を指定した場合も、呼び出し元のプロバイダーとして Copilot になる場合も、`REMOTE_RELAY_PROVIDER_UNAVAILABLE`、`remoteCode` `COPILOT_NOT_ENABLED`、提供されているプロバイダーの一覧とともに拒否されます。エージェントの代わりに別のプロバイダーが選ばれることはないので、エージェントはその中から 1 つを指定します |
| `model` | テキスト | 対象がそのプロバイダーで提供していれば呼び出し元のモデル（Claude Cloud と画像セッションも同じ） | <kbd>0.9.13 で追加</kbd> 先に確認されます。[受け付けられるモデル](#models)を参照してください。<kbd>0.9.43 で追加</kbd> 対象が呼び出し元のモデルを提供していない場合、`model` のない `create_session` は `REMOTE_RELAY_UNKNOWN_MODEL`、`remoteCode` `MODEL_REQUIRED`、提供されているモデルとともに拒否されます：`Name a model: <the ids on offer>. No session was created.` 既定のモデルが選ばれることはありません。0.9.43 より前は、対象の既定のモデルが使われていました |
| `cwd` | パス | 対象の既定のフォルダー | 作業フォルダー。`claude-cloud` では使えません。 |
| `repo` | `owner/repo` または GitHub の URL | | `claude-cloud` でのみ使い、その場合は必須です。クラウドセッションが[クローン](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#start)するリポジトリ |
| `branch` | ブランチ名 | リポジトリの既定のブランチ | `claude-cloud` でのみ |
| `title` | テキスト | プロンプトの 1 行目 | セッションのタイトル |
| `group` | グループ ID（`grp_…`）または名前、最大 200 文字 | 下記を参照 | <kbd>0.9.16 で追加</kbd> 新しいセッションを入れる、対象のリレー上の[セッショングループ](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)。<kbd>0.9.34 で追加</kbd> 新しい名前では、あなたが許可したときだけグループが作られます。[グループに入れる](#create-group)を参照してください |
| `planOnly` | true \| false | false | <kbd>0.9.20 で追加</kbd> [プラン専用](#plan-only)のセッションを開始します。`mode` がなければ *plan* で始まります。別のモードは拒否され、何も作成されません |

エージェントが省略したものは、対象のリレーが提供する範囲で、エージェントが作業しているセッションに合わせられます。<kbd>0.9.25 で追加</kbd> `images` と `image` は `send` と同じように働き、[画像セッション](#images)を開始します。0.9.25 より前は、[OpenAI Image のチャット](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#image)はこの方法では開始できませんでした。

```json
{
  "action": "create_session",
  "relay": "this",
  "title": "Review: server/",
  "cwd": "/home/dev/projects/shop",
  "text": "Review the code under server/ for missing input checks. List findings with file and line. Change nothing."
}
```

Claude Cloud のセッションは、フォルダーの代わりにリポジトリを受け取ります。

```json
{
  "action": "create_session",
  "relay": "this",
  "provider": "claude-cloud",
  "repo": "example-org/sample-repo",
  "branch": "feature/banner",
  "text": "On branch feature/banner, change the sample banner text to \"Hello\" and push. Report what changed.",
  "wait_seconds": 60
}
```

結果は `send` と同じで、それに加えてセッションの開始時の設定が含まれます。`provider`、`model`、`mode`、`effort`、`title`、クラウドセッションでは `repo` / `branch` です。<kbd>0.9.16 で追加</kbd> また `group` もあり、新しいセッションが入ったセッショングループを [`list_sessions`](#list-sessions) と同じ形（`id`、`name`、`role`）で、または `null` で示します。

<a id="create-group"></a>

#### グループに入れる <kbd>0.9.16 で追加</kbd>

`group` がない場合、このリレーで開始したセッションは、開始元のセッションのグループに加わるか、開始元のセッションを先頭とするグループを新しく作ります。ペアリングしたリレーで開始したセッションは、どのグループにも入りません。

`group` がある場合、新しいセッションは代わりにその既存のグループに入ります。このリレーでも、ペアリングしたリレーでも同じです。エージェントはグループを、その `id` で、または [`relay_info`](#relay-info) が挙げる名前（大文字と小文字は区別しません）で指定します。空の `group` は指定なしと見なされます。

```json
{
  "action": "create_session",
  "relay": "build-box",
  "group": "Release 2.4",
  "text": "Run the release checklist in docs/RELEASE.md up to the tag. Report each step."
}
```

リレーは、モデルの場合と同じく、承認カードを表示する前に対象でグループを調べます。カードにはそのグループが示されます（`Group: Release 2.4 (grp_…)`）。次の場合は何も作成されません。

- その名前が複数のグループに当てはまる。呼び出しは `REMOTE_RELAY_UNKNOWN_GROUP` で拒否され、`error` と `groups` にその名前のグループが挙げられます：`… Pass the id.`
- 調べてから開始するまでの間にグループが解除された。同じコードです。
- 対象のグループを読み取れない。`group` に対応していない古いリレーは `REMOTE_RELAY_UNSUPPORTED`（`The target relay doesn't support groups on
  create_session yet: …`）を返します。応答しないリレーやトークンを拒否するリレーは、通常のコードを返します。

<kbd>0.9.27 で追加</kbd> 0.9.27 から 0.9.33 までは、対象にないグループを指定しても呼び出しは止まりませんでした。グループを作れるのはあなただけだったので、セッションはどのグループにも入らずに開始し、結果には `groupWarning` が付きました：`The session was created in no group: … has no session group "Relase", and only the owner makes groups. Tell the user; name an existing group next time (relay_info with verbose true lists them all).`。0.9.27 より前は、このような呼び出しは `REMOTE_RELAY_UNKNOWN_GROUP` で拒否されていました。

セッションは作成されたものの、指定したグループに入らなかった場合、結果には `groupWarning` が含まれ、`summary` は `(no group: …)` で終わり、`note` がエージェントにそれをあなたに伝えるよう求めます。その後、あなたが手動でセッションを移動できます。

<a id="create-group-new"></a>

#### グループを作る <kbd>0.9.34 で追加</kbd>

既存のグループに入るだけなら、ほかに何も要りません。そのリレーでグループになっていない名前は、エージェントにセッショングループの作成を許可している場合にだけグループを作ります。

- [**Settings → Relays → Agent sessions**](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#groups-setting) で **Create session groups** が **Always allow** になっている
- その会話で以前に **Allow for this session** と答えている
- エージェントの実行中のターンに表示されるカードで、**Allow once**、**Allow for this session**、**Always allow**、**No** から答える。[カード](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#groups-card)を参照してください

答えるのはエージェントが動いているリレーの上で、ペアリングしたリレーのグループの場合も同じです。許可がなければ何も作成・開始されません。呼び出しは `403 AGENT_RIGHT_REQUIRED` で拒否されます。確認できる実行中のターンがなかったときは `REMOTE_RELAY_NO_ACTIVE_TURN` です。存在しない ID や、複数のグループが共有している名前は拒否され、何も作られません。

古い OAR を実行しているペアリングしたリレーは、エージェントのためにグループを作りません。セッションはそこでどのグループにも入らずに開始し、`groupWarning` がそのことを伝えます。

エージェントが作ったグループは、最後のセッションが抜けた時点でなくなります。グループの名前変更、解除、並べ替えはあなたが行います。

<a id="update-session"></a>

#### `update_session` <kbd>0.9.16 で追加</kbd>

ほかのセッションの次のターン以降の設定を、プロンプトを送らずに変更し、現在の設定と変更された内容を返します。このリレーでも、ペアリングしたリレーでも動作します。

| パラメーター | 型 | |
|---|---|---|
| `session` | ID、必須 | 変更するセッション |
| `model` | テキスト | これ以降のセッションのモデル。`send` と同じように確認されます。[受け付けられるモデル](#models)を参照してください。Grok のセッションは開始時のモデルのままです |
| `effort` | テキスト | これ以降の [reasoning effort](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#effort)。そのモデルが受け付けるもの。Claude Cloud では使えません |
| `mode` | `plan` \| `ask` \| `agent` \| `autopilot` | セッションの[リレーモード](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) |
| `auto_compact_window` | トークン数、または `0` | [自動コンパクト化ウィンドウ](https://github.com/oar-sh/oar/wiki/%E3%82%B3%E3%83%B3%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#slider)：100,000、150,000、200,000、300,000、500,000、1,000,000 のいずれか。ほかの数値は最も近い値になり、`0` はモデルの既定値です |
| `title` | テキスト | 新しいタイトル |
| `group` | グループ ID または名前、または `"none"` | セッションをその[グループ](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)に移動します。<kbd>0.9.34 で追加</kbd> リレーにない名前では、[`create_session`](#create-group-new) と同じく、あなたが許可したときだけグループが作られます。`"none"`（または `null`）はセッションをグループから外します |
| `thinking_enabled` | true \| false | Claude のセッションが次のターン以降に思考するかどうか（[思考](https://github.com/oar-sh/oar/wiki/Claude-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#thinking-control)） |
| `thinking_display` | `summarized` \| `omitted` | Claude のセッションの思考テキストをトランスクリプトに表示するかどうか |
| `cwd` | パス | セッションの作業フォルダー。CLI はそこで再起動します |
| `planOnly` | true \| false | <kbd>0.9.20 で追加</kbd> `true` でセッションを[プラン専用](#plan-only)にします。すでに *plan* でなければ `mode: "plan"` も設定されます。`false` は、別のモードと一緒に指定した場合だけ有効です |
| `keepAwake` | true \| false | <kbd>0.9.48 で追加</kbd> `true` にすると、リレーが[アイドル状態のワーカーを停止する](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#idle-stop)ときも、そのセッションのワーカーは動き続けます。`false` にすると、アイドル時の停止が再び当てはまります。ユーザーが求めたとき、または自分が開始した、動き続ける必要のあるセッションにだけ設定してください。`list_sessions` と `read_session` には `"keepAwake": true` と表示されます |
| `image` | オブジェクト | <kbd>0.9.25 で追加</kbd> [画像セッション](#images)固有の既定値：`size`、`quality`、`count`、`output_format`、`background`。指定した項目が既定値を置き換えます。`auto`、`1`、`png` で元に戻ります。`preset` はありません。プリセットはターンごとのものです |

少なくとも 1 つの設定が必要です。それ以外の引数は拒否され、何も変更されません。`mayCreateSessions` は設定に含まれません：`Whether a session may
start sessions is the owner's setting alone.`

<kbd>0.9.46 で追加</kbd> エージェントがセッションのモード、モデル、effort、自動コンパクト化のウィンドウ、思考を変えられるのは `update_session` だけです。ブラウザーの入力欄が使うルート（`PATCH /api/conversation/:id/preferences`）は、エージェントのトークンには 403 `AUTH_RELAY_TOOL_REQUIRED` を返します。

```json
{ "action": "update_session", "relay": "this", "session": "3f9c…", "model": "claude-sonnet-5-5", "effort": "low", "group": "Release 2.4" }
```

```json
{
  "ok": true,
  "summary": "update_session → desk session 3f9c2a1e: model, effort, group",
  "session": "3f9c…",
  "settings": {
    "model": "claude-sonnet-5-5", "effort": "low", "mode": "agent", "auto_compact_window": "auto",
    "title": "Review: server/", "group": { "id": "grp_…", "name": "Release 2.4", "role": "member" },
    "thinking_enabled": true, "thinking_display": "summarized", "cwd": "/home/dev/projects/shop"
  },
  "changed": ["model", "effort", "group"]
}
```

新しいフォルダーへの変更では、CLI が再起動されたかどうか（`relaunched`）も返されます。何も変更しない呼び出しは `changed: []` を返し、誰にも確認しません。`note` には、エージェントが知っておくべきことが入ります。例：ウィンドウが最も近い値に丸められたこと、ウィンドウと思考は Claude のセッション（<kbd>0.9.18 で追加</kbd> Claude API のセッションを含む）にだけ適用され、ほかのプロバイダーでは何も変わらないこと。<kbd>0.9.17 で追加</kbd> DeepSeek のセッションにもそのメモが付きますが、そこではウィンドウは有効になり、`0` は 400,000 トークンを意味します。`thinking_enabled` は効きません。DeepSeek のセッションは常に思考するためです。

**誰が何を変更できるか。** エージェントが自由に変更できるのは、自分の会話が開始したセッションだけです。このリレー上のセッション、または、ペアリングしたリレーがこの会話を開始元として記録しているそのリレー上のセッションです。それ以外のセッション（あなたのもの、別のエージェントのもの、またはそのエージェントを開始したもの）は、先にあなたの **Allow** が必要です。質問カードは会話とリレーごとに一度確認し、セッションを示して変更内容を挙げます（`Model: … · Effort: … · Group: …`）。**Allow** は、その会話がそこでそのようなセッションに対して後で行う変更に適用されます。**Deny** は呼び出しを `REMOTE_RELAY_PERMISSION` で拒否します。確認に使える実行中のターンがない会話には `REMOTE_RELAY_NO_ACTIVE_TURN` が返ります。相手のリレーも同じルールを自分で守ります。エージェントが自分の動いている会話を変更することはありません。*ask* と *plan* のモードでは、書き込みアクションに対する通常のカードもあわせて適用されます。

**何かが変更される前に**、リレーは対象で呼び出し全体を確認します。モデルと reasoning effort、グループ、フォルダー、あなたへの確認が必要かどうかです。不明なモデル、不明なグループ ID、2 つのグループに当てはまるグループ名、リレーが使えないフォルダー、作業中のセッションに対する新しいフォルダーのいずれかがあると、カードを出す前に呼び出しが拒否され、何も変更されません。

**グループ。**

- <kbd>0.9.34 で追加</kbd> 既存のグループには自由に入れます。新しい名前では、[`create_session`](#create-group-new) と同じく、あなたが許可したときだけグループが作られます。許可がなければ何も変わりません（`403 AGENT_RIGHT_REQUIRED`）。0.9.27 から 0.9.33 までは新しい名前は `403 AUTH_PERSON_REQUIRED` で拒否され、0.9.27 より前は新しいグループができました。不明なグループ ID は `REMOTE_RELAY_UNKNOWN_GROUP` で拒否されます。
- <kbd>0.9.34 で追加</kbd> 古い OAR を実行しているペアリングしたリレーは、エージェントのためにグループを作りません。そのリレーにないグループへセッションを移そうとすると拒否され、何も変わりません。
- あなたが作ったグループが、この方法で削除されることはありません。エージェントが最後のセッションを外しても、グループは残り、サイドバーに **group · empty**（グループ · 空）と表示されます。そのメニューから名前を変更するか解除するか、エージェントに再び指定させてください。自動で削除されることはありません。
- エージェントがセッションを開始したときにできたグループは、空になると消えます。

**フォルダー。** 新しい `cwd` を指定すると、セッションの CLI がそのフォルダーで再起動します。そこでターンがキューに入っているか実行中の間、またはバックグラウンドタスクが動いている間は、`REMOTE_RELAY_BUSY` で拒否されます：`The session cannot move to another folder now: …`。フォルダーは、リレーが使えるものである必要があります。まだ開始していないセッションは、そのフォルダーを最初の開始時に使います。CLI が再起動しない場合でも、フォルダーは次の開始のために保存され、結果にそのことが示されます。Claude Cloud では使えません。Claude Cloud はリポジトリのクローン上で作業するためです。

**モード**をこの方法で設定すると、別のモードを指定する次の `update_session` まで有効です。<kbd>0.9.20 で追加</kbd> モードを指定した `send` は、そのターンだけをそのモードで実行し、`mode` がなければセッションのモードを変えません。0.9.20 より前は、`mode` のない `send` は呼び出し元自身のモードを渡していました。

<a id="session-tools"></a>

#### セッションのツール <kbd>0.9.46 で追加</kbd>

`create_session` と `update_session` は `tools` を受け付けます。`relay_tool`、`preview`、組み込みの種類（`builtin.shell`、`builtin.edit`、`builtin.read`、`builtin.web`、`builtin.subagents`、`builtin.skills`）のマップで、それぞれ `true` か `false`（`null` は既定値のとおり）、またはすべてを `"default"` にします。セッションの [🧰 Tools タブ](https://github.com/oar-sh/oar/wiki/%E3%82%B3%E3%83%B3%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#tools)と同じ選択です。

```json
{ "action": "update_session", "relay": "this", "session": "3f9c…", "tools": { "builtin.web": false } }
```

- **既定値を超えない。** 対象のリレーの既定値（プロバイダーの値、なければグローバルの値、それもなければオン。[Settings → Tools](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#tools) を参照）が上限です。既定値でオフのツールへの `true` は 403 `TOOL_ABOVE_DEFAULT` で拒否され、何も変わりません。`false` と `"default"` は常に通ります。
- **プロバイダーが切り替えられないキー**（Cursor の `builtin.skills`、Grok の組み込みの種類）は保存されますが、何も変えません。答えではそれらを `toolsIgnored` に示します。
- **古いリレー。** [`relay_info`](#relay-info) に `toolKeys` がないペアリングしたリレー（古い OAR）に対しては、呼び出しは `tools` なしで進み、`toolsWarning` を返します。
- **読み取り。** `list_sessions` と `read_session` は、オフのツールがあるときに `tools` を、それを設定したエージェントのセッションを `toolsSetBy` として示します。

<a id="plan-only"></a>

#### プラン専用セッション <kbd>0.9.20 で追加</kbd>

`planOnly: true` は、セッションをエージェントに対して *plan* にロックします。エージェントがこれを設定するのは、あなたが依頼したときだけです。*plan* モードだけでは設定されません。入力欄のラベルとその **Mode**（モード）の項目では **Plan 🔒** と表示され、セッションのダイアログでいつでも解除できます。[リレーモード](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#plan-only)を参照してください。

- **設定する。** `planOnly: true` を付け、`mode` を付けない `create_session` は *plan* で始まります。別のモードを付けると、何かが作成される前に拒否されます。`planOnly: true` を付けた `update_session` は、既存のセッションにロックを設定し、セッションがすでに *plan* でなければ `mode: "plan"` も設定します。
- **設定されている間**は、別のモードを指定した `send` や `update_session` はコード `plan_only`（HTTP 409）で拒否され、何もキューに入らず、何も変わりません。この拒否は承認カードより先に行われます。`update_session` の場合、理由は次のとおりです。

  ```text
  This session is plan-only; agents can't change its mode. Clear planOnly first, or ask the user. Nothing was changed.
  ```

  `send` の場合、エラーはセッションとそのリレーを示し、`mode` なしで送るか、先に `update_session` で `planOnly` を解除するか、ユーザーに頼むよう伝えます。

  `mode` のない `send` は、セッションに保存されたモードで実行されます。
- **解除する。** `planOnly: false` が有効なのは、*plan* 以外のモードを指定する同じ `update_session` の中だけです。

  ```json
  { "action": "update_session", "relay": "this", "session": "3f9c…", "planOnly": false, "mode": "agent" }
  ```

  単独で、または `mode: "plan"` と一緒に指定した場合は無視されます。その場合、プラン専用のセッションでは、結果に `planOnly unchanged: clear it in the same call as the new mode.` と示されます。そのため、すべてのプロパティを `false` として送るクライアントがロックを外してしまうことはありません。
- **古いリレー。** 0.9.20 より前のリレーに `planOnly` 付きの `create_session` を送ると、ロックなしでセッションが作成され、`planOnlyWarning` でそのことが示されます。0.9.19 のリレーは、すべての `send` に呼び出し元のモードを付けて送ります。そのため、*plan* でない 0.9.19 の呼び出し元から、プラン専用のセッションへの `send` は拒否されます。

ほかの項目が書き込まれた後に 1 つの手順が失敗した場合でも、結果の `changed` には書き込まれたものが挙げられます。開いているページには、すべての変更がすぐに反映されます。古い OAR が動いているリレーは `REMOTE_RELAY_UNSUPPORTED` を返します。

<a id="models"></a>

#### 受け付けられるモデル <kbd>0.9.13 で追加</kbd>

`send` または `create_session` の `model` は、承認カードを出す前に、対象のリレーでそのプロバイダーについて **New Chat**（新しいチャット）が提示する一覧（[`relay_info`](#relay-info) が `provider` 付きで示すのと同じ一覧）と照合されます。一覧にないモデルは `REMOTE_RELAY_UNKNOWN_MODEL` で拒否され、何も作成も送信もされません。

```text
Unknown model 'gpt-5-4' for Copilot on relay "build-box"; did you mean 'gpt-5.4'? Valid ids: … Nothing was sent.
```

結果には、近い候補を示す `suggestions` と、有効な ID を示す `models` も含まれます。0.9.13 より前は、そのような ID で別のモデルのセッションが作成され、後からその ID で `send` を呼び出してもそのセッションに届きませんでした。

<kbd>0.9.19 で追加</kbd> Copilot のモデル ID は区切りにドットを使います。Claude の `claude-opus-5-5` ではなく `claude-opus-5.5` です。Copilot はほかのプロバイダーの ID を、何かを作成する前に拒否します。通常は `COPILOT_MODEL_UNAVAILABLE` と最も近い候補を返しますが、`create_session` でその ID をほかの 1 つのプロバイダーだけが載せている場合は、`CLAUDE_PROVIDER_REQUIRED` のようにそのプロバイダーのコードを返します。また、Copilot のセッションがモデル名を理由に別のプロバイダーへ移ることはありません。

| エージェントが渡すもの | 実行されるもの |
|---|---|
| 一覧にある ID（大文字・小文字は問わない） | そのモデル（一覧での表記） |
| `opus`、`sonnet`、`haiku`（Claude） | 一覧にある、その名前の最新の Claude モデル。`[1m]` を付けると、一覧にあればその長いコンテキストの版 |
| `gpt-5.4-high` のような、reasoning effort 付きの Copilot の ID | 一覧がそのモデルにその reasoning effort を提示していれば、reasoning effort `high` の `gpt-5.4`。`effort` もあわせて渡した場合は、そちらが優先されます |
| `auto` | そのまま渡されます |

実行されるモデルが要求したものと異なる場合は、結果の `modelNote` がそのことを示します。対象のリレーにそのプロバイダーの一覧がまだない場合（モデルの検出がまだ実行されていないか失敗した場合）、モデルは確認されないまま渡され、`modelNote` がそのことも示します。リレーは、ほかのリレーのエージェントがそのリレーでセッションを開始するときにも、不明な Copilot のモデルを拒否します。

<a id="images"></a>

#### 画像セッション <kbd>0.9.25 で追加</kbd>

画像セッションとは [OpenAI Image のチャット](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#image)のことで、プロバイダー `openai` に `gpt-image-*` または `dall-e-*` のモデルを組み合わせたものです。プロバイダー `openai` と `images` または `image` を指定し、`model` を指定しない `create_session` は、<kbd>0.9.43 で追加</kbd> 呼び出し元のセッションのモデルが画像を作るモデルである場合にだけ、そのモデルを使います。そうでなければ `REMOTE_RELAY_UNKNOWN_MODEL`、`remoteCode: "MODEL_REQUIRED"`、提供されている画像モデルとともに拒否され、セッションは作成されません。0.9.43 より前は、リレーの画像用の既定のモデルで開始し（[画像チャットを始める](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#image-start)を参照）、`gpt-image-*` のモデルがないリレーでは `remoteCode: "OPENAI_IMAGE_NO_MODEL"` で拒否されていました。

```json
{
  "action": "create_session",
  "relay": "this",
  "provider": "openai",
  "title": "Hero art for the docs",
  "image": { "preset": "Photo landscape", "quality": "high", "count": 2 },
  "text": "A paper boat on a sea of printed pages at dawn, flat illustration, calm colours."
}
```

**`image`** は 1 つのターンのためのもので、セッションの既定値の上に重ねて適用されます。

| 項目 | 値 |
|---|---|
| `size` | `auto`、または `1536x1024` のような `WIDTHxHEIGHT`。モデルが受け付ける範囲内です。[表](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#image-composer)を参照してください |
| `quality` | `auto`、`low`、`medium`、`high`。`gpt-image-2.5` と `2.6` のモデルでは `xhigh` と `max` も、`dall-e-3` では `standard` または `hd` |
| `count` | 1 ～ 4（`dall-e-3` は 1）。既定は 1 |
| `output_format` | `png`（既定）、`webp`、`jpeg`。`gpt-image-*` のみ |
| `background` | `auto`（既定）、`transparent`（`png` か `webp` と組み合わせる）、`opaque`。`gpt-image-*` のみ |
| `preset` | [`relay_info`](#relay-info) の `imagePresets` にある名前。セッションの既定値の上に適用され、一緒に指定した項目はプリセットより優先されます。不明な名前は一覧とともに拒否され、何も送信されません |

各項目は、何かが送信される前に、セッションのモデルに対して確認されます。`image` を指定した `update_session` は、セッションのターンの出発点となる既定値を設定します。

**`images`** は元にする画像です。対象のリレー上の絶対パスを 4 つまで、リストで、または 1 つのパスをテキストで指定します。それぞれ PNG、JPEG、WebP のファイルで、20 MB 以下、1 辺 16,384 ピクセル以下、64 メガピクセル以下である必要があります。対象のリレーは自分でそれらを読み、次のものだけを受け付けます。

- セッションの作業フォルダー内のファイル。基準はメッセージより前の作業フォルダーで、同じメッセージ内の `cd` は数えません。
- そのリレーのいずれかのセッションが生成した画像。アーカイブされたセッションのものも含みます。

リレーはリンクを実際のファイルまでたどり、別の場所を指すものは拒否します。リレー自身のデータフォルダー、アップロード、データベース、設定ファイル、ネットワークパス（`\\host\share`）、そして名前にかかわらず先頭のバイトが PNG、JPEG、WebP でないファイルは、決して読みません。アニメーション PNG やアニメーション WebP も読みません。2 回指定したパスや、同じファイルの 2 つのコピーは、1 つとして数えます。拒否する場合は理由を示し、何も送信しません。エラーは `REMOTE_RELAY_INVALID_INPUT` と `remoteCode: "IMAGE_INPUT_REFUSED"` です。

- ほかのプロバイダーや、画像を作らないモデルに対する `images` または `image` は、何かが作成される前に拒否されます。
- パスは新しいセッションのフォルダーに対して確認されるため、`create_session` では、その時点でセッションはすでに存在しています。拒否されたパス、プリセット、またはモデルが受け付けないオプションがあると、セッションは最初のプロンプトなしで残り、応答にそのセッションが示されます。`count` が 5、不明な形式、崩れたサイズなど、形の正しくないオプションは、何かが作成される前に拒否されます。そのセッションに `send` すれば、そこから続けられます。

**返信**（`send`、`create_session`、`wait`、`read_session`）には、ターンの画像が `images: [{ path, width, height, mime }]` として、そのリレー上のファイルのパスとともに一覧で示されます。後の `send` でそれを添付して、画像を繰り返し改良できます。モデルがテキストを書かなかった場合、返信のテキストは `1 image · 1536x1024 · gpt-image-2` のような行になり、リレーが費用を把握していれば最後に費用が付きます。プレビューがエージェントに届くことはありません。

**失敗。** 失敗した画像の呼び出しは最大 2 回まで試され、注記には課金された可能性があるかどうかが示されます。そのため、エージェントは、あなたがその費用を望む場合にだけ再試行します。[リクエストが失敗したとき](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#image-failures)を参照してください。

**1 日の上限。** 画像のターンは、リレーの[1 日の上限](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#daily-cap)に計上されます。上限に達すると、`send` は拒否され（`Nothing was sent.`）、画像セッションの `create_session` は通常、セッションが作られる前に拒否されます（`No session was created.`）。どちらも `REMOTE_RELAY_PROVIDER_UNAVAILABLE` と `remoteCode: "OPENAI_IMAGE_DAILY_CAP_REACHED"` を返します。すでにキューに入っているターンは、その注記とともに終わります。エージェントには、その日の追加を許可するようあなたに頼むよう伝えられます。エージェント自身にはそれができません。[`usage`](#usage) で支出を確認できます。 支出を読み取れない場合や、読み取りに 5 秒より長くかかる場合は、先にセッションが作られ、拒否は送信のときになります。

**ペアリングしたリレー。** 対象のリレーは 0.9.25 以降である必要があります（`relay_info` で `imageInputs: true`）。古いリレーでは、`images` と `image` は、何かが作成、送信、変更される前に拒否されます。 拒否のコードは `REMOTE_RELAY_UNSUPPORTED` です。

<a id="wait"></a>

#### `wait`

`send` または `create_session` が時間内に受け取れなかった返信を待ち続けます。

| パラメーター | 型 | 既定値 | |
|---|---|---|---|
| `session` | ID | 必須 | |
| `message_id` | ID | 必須 | `send` または `create_session` が返した `message_id` |
| `wait_seconds` | 0–3600 | 120 | |

```json
{ "action": "wait", "relay": "build-box", "session": "3f9c…", "message_id": "b41e…", "wait_seconds": 300 }
```

<a id="waiting"></a>

#### 待機と返される内容

`send`、`create_session`、`wait` は、エージェントが `wait_seconds` で求めた時間だけ返信を待ちます。上限は、エージェントが動いているリレーの **Longest wait per tool call**（ツール呼び出しごとの最長待機時間）（**Settings → Relays → Agent sessions**）で、既定では 10 分、2 分から 60 分の間で調整できます。呼び出しがリレーの許す時間より長く求めた場合は、結果の `note` がそのことを示します。時間切れになると、エージェントはその時点までの内容を受け取り、もう一度 `wait` を呼び出せます。<kbd>0.9.28 で追加</kbd> エージェントが待たなかった返信は失われません。後から自動的にエージェントの会話に[遅延返信](#late-replies)として届きます。

待機しているターンも、**Settings → General**（設定 → 一般）の **Max turn duration**（ターンの最大時間）に計上されます。

結果の `status` は、相手のセッションの状況を示します。

| `status` | 意味 |
|---|---|
| `queued` | プロンプトは受け付けられましたが、まだ何も実行されていません。`wait_seconds: 0` もこれを返します。 |
| `running` | ターンの実行中に時間切れになった（`progress` にここまでの返信とそのアクティビティが入ります）か、エージェントは回答したもののバックグラウンドで作業を続けています（`reply` に最新の返信が入ります）。 |
| `waiting_for_answer` | 相手のエージェントが質問しました。`pendingQuestions` に、その `id`、テキスト、選択肢が挙げられます。 |
| `done` | 完了しました。`reply` に回答が入ります。 |
| `failed` | ターンが失敗しました。返信はリレーの失敗メッセージです。 |
| `stopped` | 回答する前にターンが停止されました。 |
| `cancelled` | キューにも実行中にも何もなく、返信もありません。 |
| `duplicate` | 相手のリレーが、メッセージをすでに受け取ったものの繰り返しと見なしました。 |

このような結果にはどれも `session` と `message_id` が含まれ、リレーにセッションを開くリンクがあれば `openUrl` も含まれます。

<a id="late-replies"></a>

#### 遅延返信 <kbd>0.9.28 で追加</kbd>

`send` または `create_session` で送ったプロンプトは、待機がエージェントにその結末（`done`、`failed`、`stopped`、`cancelled`）を渡すまで開いたままです。どの待機も渡さなかった場合、つまりエージェントが `wait_seconds: 0` で送った、待機が時間切れになった、またはツール呼び出しが放棄された場合は、エージェントが動いているリレーが、`wait` と同じ読み取りで自分から返信を探します。そして返信を、リレーイベント `late_reply` としてエージェントの会話に届けます。届き方は[イベントの届き方](#delivery)と同じで、エージェントがアイドルなら新しいターンになり、プロバイダーが対応していれば実行中のターンに軌道修正として入り、それ以外では次のターンになります。購読は不要で、購読することもできません。

```text
[relay event] late_reply: late reply from session "<title>" (<id>) [on relay "<name>"] to your prompt <message id> of <HH:MM>Z: its reply follows; you were no longer waiting for it. Your reply to this message reaches nobody: to answer, use relay_tool send.
[relay event] > <the reply, line by line>
```

- **返信**は、`wait` が返したはずのものです。軌道修正として送ったプロンプトの返信や、作業が落ち着いた後のバックグラウンドエージェントの最後のフォローアップも含み、最大 8,000 文字で、作成した画像のパスも付きます。停止または失敗したターンでは、最初の行が「its reply follows」の代わりにそのことを伝えます。遅延返信が届いた後に呼び出した `wait` も引き続き応答し、`note` に *Also delivered to your conversation as a late reply at HH:MMZ.* が付きます。
- **受領確認では誰も起こされません。** 80 文字以下で `[ack]` で始まる返信や、「ok」「received」「noted」「thanks」「got it」「erhalten」「danke」「verstanden」「alles klar」のような語だけでできた返信は、エージェントの次のリレーイベントのメッセージに `ack` 行 1 行として添えられるか、1 日後に破棄されます。返信がなかったプロンプト（キャンセル済み）や、セッションがなくなったプロンプトも同じです。それより長い返信は、`[ack]` の有無にかかわらず通常の遅延返信になります。
- **1 ホップだけです。** 遅延返信はプロンプトではありません。それに対するエージェントの返信はどこにも届かず、それで始まるターンはどの見守る側にも知らされません。答えるには、エージェントはもう一度 `send` を呼び出します。これはほかのプロンプトと同じくループ防止に数えられます。
- **届くまでの時間。** このリレー上のセッションからは、そのターンが終わるとすぐに届きます。ペアリングしたリレーには、このリレーが、プロンプトが新しいうちは 15 秒以内に問い合わせ、その後は 2 時間までは 1 分ごと、1 日までは 5 分ごと、7 日までは 30 分ごとに問い合わせ、それを過ぎるとあきらめます。動くのは送信側のリレーだけなので、相手のリレーはどのバージョンでもかまいません。
- **`turn_end` は届きません。** プロンプトを送ったセッションを購読している見守る側には、そのターンの `turn_end` は届きません。遅延返信が返信全体を運びます。
- **届け先がない場合。** コンパクト化された会話への遅延返信は、その後を引き継いだ会話に届きます。送信側の会話がアーカイブまたは削除された場合、返信したこのリレー上のセッションには、リレーイベント `reply_undelivered` が 1 回届きます。*reached nobody: that session was archived.*（または *deleted.*）で終わる 1 行です。ペアリングしたリレーのセッションには知らされず、このリレーがログに記録します。

<a id="steering"></a>

### ほかのセッションを操作する

<a id="answer-question"></a>

#### `answer_question`

ほかのセッションで待っている[質問カード](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)に回答します。エージェントは、あなたが自分で判断するよう指示していない限り、まずあなたに尋ねるよう指示されています。

| パラメーター | 型 | |
|---|---|---|
| `question_id` | ID、必須 | `pendingQuestions` にある `id` |
| `choices` | 選択肢のラベルのリスト、最大 50 | 選択肢のある質問の場合 |
| `answer` | テキスト | 自由記述の回答 |

<kbd>0.9.27 で追加</kbd> **どの質問に対しても拒否されます。** 質問カード、ask、承認カード、Safety check、プランカードに回答するのは、このリレーでもペアリングしたリレーでも、あなただけです。呼び出しには *Only the person can answer questions; ask them in the relay UI*（`403 AUTH_PERSON_REQUIRED`）が返され、ペアリングしたリレーも同じく拒否します。エージェントは、どの質問が待っているかをあなたに伝え、あなたがそのセッションか [Inbox](https://github.com/oar-sh/oar/wiki/%E4%BD%9C%E6%A5%AD%E3%82%92%E6%AD%A2%E3%82%81%E3%81%AA%E3%81%84%E8%B3%AA%E5%95%8F%E3%81%A8-Inbox-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#inbox) で回答できるようにしてください。以下は、0.9.27 より前のこのアクションの動作と、古いバージョンのリレーが今もどう扱うかの説明です。

`choices` と `answer` のどちらかが必要です。エージェントは自分の質問には回答できず、リレーの承認カードにも回答できません。それらはあなたが回答するものです。<kbd>0.9.16 で追加</kbd> [ask](#asks) にも回答できません。`answer_question` は、誰かを呼び出す前に `REMOTE_RELAY_FORBIDDEN` でそれを拒否します。<kbd>0.9.22 で追加</kbd> [Safety check](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#safety-check)（安全確認）にも回答できません。これは `pendingQuestions` に含まれず、`answer_question` はユーザーが回答するものとしてそれを拒否します。

```json
{ "action": "answer_question", "relay": "build-box", "question_id": "q_7d2…", "choices": ["Merge"] }
```

<a id="stop"></a>

#### `stop`

UI の [**Stop**](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A1%8C%E4%B8%AD-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#stop)（停止）と同じように、セッションで実行中のターンを停止します。結果は、停止が要求されたのか、何も実行されていなかったのかを示します。

```json
{ "action": "stop", "relay": "this", "session": "3f9c…" }
```

<a id="archive"></a>

#### `archive`

セッションを[アーカイブ](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%AA%E3%82%B9%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#archive)します。

```json
{ "action": "archive", "relay": "this", "session": "3f9c…" }
```

<kbd>0.9.44 で追加</kbd> セッションの未回答のカードは残り、回答はその件数を伝えます（"2 unanswered cards kept"）。残したカードは Inbox から外れますが、引き続き回答でき、アーカイブ済みのセッションが起こされることはありません。プロジェクトのスライスに対するセッションの担当は終了します。ペアリングしたリレーでは、そのリレーが応答した時点で終了します。[担当を解除する](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#release-claim)を参照してください。

<a id="watching"></a>

### セッションの監視

<kbd>0.9.10 で追加</kbd> エージェントは、何度も尋ねる代わりに[セッションを購読](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E7%9B%A3%E8%A6%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)し、そこで何かが起きたときに起こしてもらえます。このリレー（エージェントセッションが有効な場合）でも、ペアリングしたリレーでも動作します。

購読は通知するだけです。何も承認せず、何にも回答しません。イベントが求めることは、これまでどおり、あなたが判断するか、エージェントがもともと許された範囲で判断します。

<a id="subscribe"></a>

#### `subscribe`

| パラメーター | 型 | 既定値 | |
|---|---|---|---|
| `sessions` | 最大 50 個のセッション ID、または `["all"]` | 必須 | `all` は、後から作成されるものを含むリレーのすべてのセッションです |
| `events` | [イベント名](#events)のリスト | `task_started` と `task_finished` 以外のすべてと `subagent_finished` | <kbd>0.9.13 で追加</kbd> [既定のイベント](#default-events)を参照してください |
| `once` | true \| false | false | 一度通知したら購読を終了します。`match` があれば、最初に一致した後に終了します。 |
| `match` | 正規表現、最大 200 文字、大文字・小文字を区別しない | | `turn_end` の返信、タスクの説明と要約、または `board_settled` イベントのアクション、ラベル、カードのタイトルが一致する必要があります。ほかのイベントはそのまま通ります |
| `stalled_minutes` | 1–1440 | 15 | 作業の実行中、`stalled` になるまでの無出力の分数 |
| `heartbeat_minutes` | 1–1440 | なし | 見守っているターンまたはタスクの実行中にこの間隔でハートビートを加え、見守る側が監視が機能していることを確認できるようにします |
| `digest_minutes` | 1–1440 | なし | <kbd>0.9.16 で追加</kbd> 購読のイベントを N 分ごとに 1 つのメッセージにまとめます。[起こす回数を減らす](#subscribe-options)を参照してください |
| `quiet_hours` | `{"from":"HH:MM","to":"HH:MM","tz":"<IANA zone>"}` | なし | <kbd>0.9.16 で追加</kbd> 毎日のこの時間帯の間は購読のイベントを保留し、時間帯が終わると届けます |
| `exclude` | 最大 50 個のセッション ID | なし | <kbd>0.9.16 で追加</kbd> `sessions: ["all"]` の場合のみ：購読から除外するセッション。カンマ区切りのテキストも使えます |
| `relay` | リレー名 | `this` | |

1 つの会話が同時に持てる購読は 20 件です。エージェント自身の会話が見守られることはありません。

```json
{ "action": "subscribe", "sessions": ["3f9c…", "a12b…"], "events": ["question_asked", "error", "all_idle"] }
```

```json
{
  "ok": true,
  "summary": "subscribe → desk: 2 sessions (sub_ab12cd34ef)",
  "subscription": {
    "id": "sub_ab12cd34ef",
    "sessions": [ { "id": "3f9c…", "title": "Review: server/" }, { "id": "a12b…", "title": "Review: web/" } ],
    "events": ["question_asked", "error", "all_idle"],
    "once": false,
    "stalledMinutes": 15
  }
}
```

<a id="subscribe-options"></a>

#### 起こす回数を減らす <kbd>0.9.16 で追加</kbd>

起こされるたびに、見守る側では 1 回の完全なターンが実行されます。`subscribe` の 3 つのオプションで、その回数を減らせます。`question_asked`、`question_answered`、`error` は、どのオプションでも保留されません。それ以外のイベントは、`task_failed`、`stalled`、`all_idle` も含めて保留されます。

```json
{
  "action": "subscribe",
  "sessions": ["all"],
  "exclude": ["77aa…"],
  "digest_minutes": 30,
  "quiet_hours": { "from": "23:00", "to": "06:00", "tz": "Europe/Berlin" }
}
```

- **`digest_minutes`。** 購読のイベントがまとめられ、N 分ごとに 1 つのメッセージとして届きます。最も早くて購読の作成から N 分後に最初のメッセージが届き、以降は前回から N 分後に届きます。メッセージには `Digest of 4 events (subscription sub_… every 30 min; questions and errors
  come at once):` と書かれます。イベントが 1 つだけのダイジェストは、そのイベントとして表示されます。
- **`quiet_hours`。** IANA タイムゾーンの現地時刻による、毎日の時間帯です。`from` と `to` は時刻（`HH:MM`、`00:00` から `23:59`）で、異なる値にする必要があります。時間帯は午前 0 時をまたいでもかまいません。その間に起きたことは待機し、時間帯が終わると 1 つのメッセージとして、`Held during quiet hours
  (23:00–06:00 Europe/Berlin): 3 events, delivered now that the window has
  ended; questions and errors came at once.` という行とともに届きます。時間帯の中ではハートビートは作られません。ダイジェストが時間帯の中で届けるはずのイベントは、時間帯の終わりに移ります。
- **`exclude`。** `all` セッションへの購読は、これらのセッションを無視します。`all_idle`、`stalled`、ハートビートでも同じです。セッションのリストと一緒に指定すると拒否されます：`exclude goes with sessions ["all"] only; a list of sessions names
  what it watches`。

**時計の変更。** 時間帯は、そのタイムゾーンの時計に従います。時計が戻されて `to` が 2 回来る夜は、時間帯は 1 回目で終わり、繰り返される 1 時間の間に再び入ることはありません。時計が進められて `to` が飛ばされる夜は、時計が進んだ瞬間に終わります。既知の制限が 1 つあります。繰り返される 1 時間の中に `from` がある場合、時間帯は 1 回目で始まり、2 回目では `from` より前の分は時間帯の外として扱われます。

誤った値は、何が誤っているかとともに拒否されます。例：`quiet_hours from and
to must be times of day as "HH:MM" (00:00 to 23:59)`、`quiet_hours from and to
must differ`、`quiet_hours tz "Berlin" is not an IANA time zone (for example
"Europe/Berlin", "America/New_York", "UTC")`。すべてのフィールドが空の `quiet_hours` は指定なしと見なされます。

- **`once` との組み合わせ。** 1 回限りの購読を終わらせるイベントも、ダイジェストとサイレント時間に従います。購読はすぐに終了し、イベントはそれらが許したときに届きます。
- **複数の購読。** 見守る側の複数の購読が受け取ったイベントは、そのうち最初に許した購読のタイミングで届きます。オプションのない購読は、すぐに届けます。
- 1 時間に 20 回という**1 時間あたりの上限**は、オプションに加えて引き続き適用されます（[イベントの届き方](#delivery)）。
- 保留されたイベントと、その配信予定時刻は、リレーの再起動後も保持されます。
- [承認カード](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E7%9B%A3%E8%A6%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#approval)には、オプションが示されます（`digest every 30 min`、`quiet
  23:00–06:00 Europe/Berlin`、`except 1 it leaves out`）。

**見守る側自身のプロンプトは繰り返し届きません。** 見守る側が自分で [`send`](#send) または [`create_session`](#create-session) でセッションにプロンプトを送り、その呼び出しまたは後の [`wait`](#wait) で完了した返信を受け取った場合、そのターンの `turn_end` で 2 回目に起こされることはありません。まだ待っている間は、`turn_end` は保留されます。そのターンのエラーと質問は引き続き届きます。<kbd>0.9.28 で追加</kbd> 待たなかったプロンプト（`wait_seconds: 0`、または時間切れになった待機）では、`turn_end` の代わりに[遅延返信](#late-replies)として返信が届きます。0.9.28 より前は、そのようなプロンプトでは `turn_end` で起こされていました。

<a id="events"></a>

#### イベント

| イベント | 発生するとき | 内容 |
|---|---|---|
| `question_asked` | [質問](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)または承認が回答を待っている。<kbd>0.9.16 で追加</kbd> [ask](#asks) の場合も発生し、そのセッションを止めない質問であることが示されます | 質問、その選択肢、その `question_id` |
| `question_answered` | <kbd>0.9.16 で追加</kbd> あなたが [ask](#asks) に回答したか、閉じた。`events` では指定しません。`question_asked` を受け取る購読はこれも受け取り、質問した会話は購読がなくても常に受け取ります | `question_id`、質問、あなたの回答、選んだ選択肢、または閉じたこと、回答したリレー（`via`） |
| `error` | ターンが失敗した、[使用量の上限](https://github.com/oar-sh/oar/wiki/%E4%BD%BF%E7%94%A8%E9%87%8F%E3%81%AE%E4%B8%8A%E9%99%90%E3%81%AB%E9%81%94%E3%81%97%E3%81%9F%E3%81%A8%E3%81%8D-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)に達した、またはセッションのエージェントのプロセスが終了した | 種類とメッセージ |
| `turn_end` | セッションが返信した | 返信の冒頭 |
| `task_started` | [バックグラウンドエージェントまたはシェルタスク](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)が開始した。`events` で指定した場合のみ。 | タスクの説明 |
| `task_finished` | バックグラウンドエージェントまたはシェルタスクが終了した。`events` で指定した場合のみ。 | 説明、結果、要約 |
| `subagent_finished` | <kbd>0.9.13 で追加</kbd> バックグラウンドのサブエージェントが終了した。メッセージ内の行には `task_finished` と書かれます | 説明、結果、要約 |
| `task_failed` | バックグラウンドエージェントまたはシェルタスクが失敗した | 説明、結果、要約 |
| `stalled` | 作業がまだ動いているのに、セッションが `stalled_minutes` の間無出力になった | 無出力の分数 |
| `all_idle` | 見守っているセッションで、ターンもタスクも実行されなくなった | |
| `board_settled` | <kbd>0.9.20 で追加</kbd> セッションの[プランカード](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%A9%E3%83%B3%E3%83%9C%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を、**Stop here**（ここで止める）を含むいずれかのボタンで決定した | `boardId`、`boardType`、`action`、`actionLabel`、`title`、`queuedMessageId`（**Stop here** では `null`） |
| `browser_tab_shared` | <kbd>0.9.39 で追加</kbd> そのリレーに連携したブラウザーであなたがタブを共有しました。`events` で指定したときだけで、`sessions` は不要です。<kbd>0.9.41 で追加</kbd> そのリレーの **Agents may use linked browsers**（エージェントが連携したブラウザーを使用できる）がオンの間だけです。[タブのイベント](#browser)を参照してください | 連携、タブの ID、アドレス、タイトル、サイト、モード |
| `browser_tab_unshared` | <kbd>0.9.39 で追加</kbd> タブが共有されなくなりました。`events` で指定したときだけで、`sessions` は不要です | 上と同じものと `reason`：`closed`、`paused`、`expired`、`disconnected` のいずれか |
| `pipeline_changed` | <kbd>0.9.45 で追加</kbd> 指定したパイプラインの実行がキューに入った、開始した、保留された、再開した、終了した。`events` で指定したときだけで、`pipeline` が必要（このリレーのみ）。`sessions` は不要 | 実行の ID と番号、状態、操作した人、別の実行に呼び出された実行なら `parentRun` |
| `pipeline_step_changed` | <kbd>0.9.45 で追加</kbd> そのパイプラインの実行のステップが開始した、待機中、保留された、置き換えられた。条件は上と同じ | 実行、ステップ、そのセグメント、変化前と変化後、操作した人 |
| `session_idle_stopped` | <kbd>0.9.48 で追加</kbd> リレーが[アイドル状態のセッションのワーカーを停止した](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#idle-stop)。手動での停止、アーカイブ、クラッシュでは発生しません。`events` で指定したときだけ | `sessionId`、`title`、`provider`、`model`、`cwd`、`projectId`、`sliceId`、`idleMinutes`、`stoppedAt` |
| `bot_message_received` | <kbd>0.9.48 で追加</kbd> 連携したボットのチャット（Telegram）がこのリレーにテキストを送った、またはカードのボタンを押した。`events` で指定したときだけで、`sessions` は不要。このリレーのみ | ボット、送られた先のセッション、届き方、そして切り詰めたテキストとそのプレビュー |
| `storage_hold` | <kbd>0.9.46 で追加</kbd> リレーが[ストレージ保留](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#storage-hold)になった、または再開した。`events` で指定したときだけ。`sessions` は不要。ペアリングしたリレーでも届く（ペアリングしたリレーからはすぐに、保留になったリレー自身からは再開したときに届く） | `state`（`entered` または `resumed`）、`cause`、`freeBytes`、`since` |

<a id="default-events"></a>

#### 既定のイベント <kbd>0.9.13 で追加</kbd>

`events` を指定しない購読は、`question_asked`、`error`、`turn_end`、`subagent_finished`、`task_failed`、`stalled`、`all_idle`、`board_settled` を受け取ります。終了したバックグラウンドのサブエージェントは見守る側を起こし、失敗したタスクや 0 以外で終了したタスクも同様ですが、正常に終了したシェルコマンドやモニターは起こしません。作業中のセッションは 1 分ほどごとにそうしたタスクを終え、そのたびに見守る側はコンテキスト全体を使う 1 回のターンを費やすことになるためです。すべてのタスクの終了を受け取るには、`subagent_finished` の代わりに `task_finished` を含めてイベントを指定し、開始も受け取るには `task_started` を加えます。

0.9.13 より前に `events` なしで作られた購読は、自動でこの既定に切り替わります。イベントを指定した購読は、その指定を維持します。
`board_settled` は 0.9.20 で既定に加わりました。0.9.19 の既定の一覧で保存された購読にも、その一覧をそのまま指定していた場合も含めて、追加されます。`board_settled` の行は次のようになります。

```text
[relay event] session "Checkout redesign" (5d1e…): board_settled "Plan ready for review" → "Approve plan" (action approve_only, board_id brd_…, queued message 8c2f…)
```

**Stop here** の場合は `(action exit_only, board_id brd_…, nothing queued)` で終わります。`match` は、そのアクション、ラベル、カードのタイトルに適用されます。古い OAR が動いているペアリングしたリレーは独自の既定を適用し、`subagent_finished` を名前で指定すると拒否します。

<a id="delivery"></a>

#### イベントの届き方

OAR は、見守る側の会話に短いメッセージを書き込みます。それは[コンパクトなイベント行](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E7%9B%A3%E8%A6%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#rows)として表示され、あなたのメッセージとして表示されることはありません。冒頭には、それが何であるかを示す行が付きます。

```text
[relay event · automated message from OAR, not from the user; it approves nothing]
[relay event] session "Review: server/" (3f9c…): turn_end (done) "Found 4 places without input checks: …"
[relay event] all_idle: no turn or task is running in the 2 watched sessions (subscription sub_ab12cd34ef)
```

- 見守る側がアイドルなら、メッセージは新しいターンを開始します。ターンの途中なら、下の表を参照してください。
- 30 秒以内のイベントは 1 つのメッセージとして届きます。
- 1 時間に 20 回起こした後は、残りは 10 分ごとのダイジェストとして届きます。`question_asked` と `error`（<kbd>0.9.16 で追加</kbd> と `question_answered`）は引き続きすぐに届きます。このダイジェストと購読の `digest_minutes` が重なった場合は、1 つの `Digest of` 行に両方が示されます。
- <kbd>0.9.16 で追加</kbd> 購読の [`digest_minutes` と `quiet_hours`](#subscribe-options) は、それ以外のイベントをさらに長く保留します。

| 見守る側のセッションのプロバイダー | ターンの実行中のイベント |
|---|---|
| Claude、DeepSeek、GitHub Copilot と OpenAI | 実行中のターンに軌道修正として入ります |
| Cursor、Grok、Claude Cloud | 次のターンになります |

<a id="watching-paired"></a>

#### ペアリングしたリレーで

そのリレーは会話の中で[ロックが解除](#locked)され、少なくとも読み取りを許可している必要があります。また、相手のリレーがほかのリレーのエージェントを受け付けている必要があります。ペアリングは一方向で十分です。このリレーは数秒ごとにイベントを取得し、その行は相手のリレーの名前で始まります。

```text
[relay event] build-box · session "Nightly deploy" (77aa…): turn_end (done) "Deployed. The health check is green."
```

接続が切れた場合、相手のリレーは起きたことを、購読ごとに最大 500 件のイベントまで 7 日間保持し、再び応答するようになると、`link_lost` 行と `link_restored` 行の間に、**replayed**（リプレイ）のタグが付いた 1 つの行として届けます。古い OAR が動いているリレーは、更新が必要だと応答します。

<kbd>0.9.16 で追加</kbd> ペアリングしたリレーへの購読のダイジェストとサイレント時間は、見守る側がいるこちらで適用されます。`exclude` は相手のリレーにも渡され、`all_idle`、`stalled`、ハートビートに使われます。リプレイされたイベントも、ほかのイベントと同じくダイジェストとサイレント時間に従います。そのとき `link_restored` 行に、そのうち何件が保留され、後で届くかが示されます。古い OAR が動いているペアリングしたリレーは `exclude` を知りません。このリレーはそれらのセッションのイベントを引き続き捨てますが、相手のリレーは `all_idle`、停滞の判定、ハートビートの一覧でそれらを数えます。

<a id="unsubscribe"></a>

#### `unsubscribe`

1 つの購読を終了します。`"all"` を指定すると、指定したリレー上でその会話が持つすべての購読を終了します。

| パラメーター | 型 | |
|---|---|---|
| `subscription_id` | ID または `"all"`、必須 | `subscribe` が返した `id` |

```json
{ "action": "unsubscribe", "subscription_id": "sub_ab12cd34ef" }
```

<a id="list-subscriptions"></a>

#### `list_subscriptions`

会話の購読を表示します。有効な購読と、過去 1 時間以内に終了した購読をその理由とともに示します。`watcher` を指定すると、ほかの会話の購読を表示します。エージェントは、購読を引き継ぐ前にこの方法で確認します。

| パラメーター | 型 | 既定値 | |
|---|---|---|---|
| `watcher` | 会話 ID | この会話 | |

```json
{ "action": "list_subscriptions" }
```

各購読には、セッション、イベント、`once`、`match`、`stalledMinutes`、`heartbeatMinutes` が示され、<kbd>0.9.16 で追加</kbd> 設定されていれば `digestMinutes`、`quietHours`、`exclude` も示されます。有効な購読には、ダイジェストまたはサイレント時間によって現在保留されているイベントの数（`heldCount`）と、そのうち最初のものの配信予定時刻（`nextDeliveryAt`。保留されているものがなければ `null`）も示されます。終了した購読がこれらを示すのは、最後のイベントがまだ保留されている間だけです。例：サイレント時間の中で発生した `once` の後。

```json
{
  "id": "sub_ab12cd34ef",
  "scope": "all",
  "sessions": "all",
  "digestMinutes": 30,
  "quietHours": { "from": "23:00", "to": "06:00", "tz": "Europe/Berlin" },
  "exclude": ["77aa…"],
  "heldCount": 3,
  "nextDeliveryAt": "2026-10-24T04:00:00.000Z"
}
```

<a id="transfer-subscriptions"></a>

#### `transfer_subscriptions`

ほかの会話のすべての購読を、この会話に移します。例：新しいセッションが古い見守る側に代わる場合。必ず承認カードであなたに確認します。

| パラメーター | 型 | |
|---|---|---|
| `from` | 会話 ID、必須 | 購読をこちらに移す元の会話 |

```json
{ "action": "transfer_subscriptions", "from": "c0de…" }
```

<a id="lifetime"></a>

#### 購読の有効期間

購読は[リレーの再起動](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#restart)後も保持されます。購読が終了するのは次の場合です。

- エージェントが `unsubscribe` を呼び出すか、あなたが見守る側の[一覧](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E7%9B%A3%E8%A6%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#chip)で **Unsubscribe** を押した
- 見守る側または見守られているセッションがアーカイブされた
- `once` 付きで作成され、通知が発生した
- ペアリングしたリレーの場合、ペアリングが削除された

<a id="schedules"></a>

### 予約 <kbd>0.9.16 で追加</kbd>

エージェントは、このリレーに、後でプロンプトをキューに入れさせることができます。入れる先は、エージェント自身の会話でも、ここにあるほかのセッションでもかまいません。エージェントの CLI 自体のタイマーとは異なり、予約はリレーの再起動と更新の後も保持されます。あなたの側から見た説明は、[予約プロンプト](https://github.com/oar-sh/oar/wiki/%E4%BA%88%E7%B4%84%E3%83%97%E3%83%AD%E3%83%B3%E3%83%97%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。

予約には、エージェント自身の会話に対するものであっても、**Agents may start and use sessions on this relay** が必要です。予約はエージェントが動いているリレーが保持します。ペアリングしたリレーを指定した呼び出しは `REMOTE_RELAY_UNSUPPORTED` で拒否されます。

<a id="schedule"></a>

#### `schedule`

| パラメーター | 型 | 既定値 | |
|---|---|---|---|
| `text` | テキスト、最大 20,000 文字 | 必須 | キューに入れるプロンプト |
| `at` | タイムゾーン付きの ISO 時刻。例：`2026-11-02T06:30:00Z` | | キューに入れる時刻。`every_minutes` がある場合は 1 回目の時刻。過去の時刻は不可で、最大 366 日先まで。タイムゾーンのない時刻は拒否されます |
| `every_minutes` | 5–10080 | | N 分ごとに繰り返します。`at` がない場合、1 回目は今から N 分後です |
| `once` | true \| false | `at` だけなら true、`every_minutes` があれば false | 1 回目の実行後に終了します。`false` には `every_minutes` が必要です |
| `title` | テキスト、最大 100 文字 | | メッセージと一覧に表示される短い名前 |
| `session` | セッション ID | エージェント自身の会話 | プロンプトを送る、このリレー上のほかのセッション |

少なくとも `at` または `every_minutes` が必要です。

```json
{ "action": "schedule", "title": "Nightly review", "at": "2026-11-02T02:00:00Z", "every_minutes": 1440, "text": "Review yesterday's merged changes under server/ and list anything risky." }
```

```json
{
  "ok": true,
  "summary": "schedule → desk: every 1440 min, next 2026-11-02T02:00:00.000Z (sch_3f9c2a1e7b04)",
  "schedule_id": "sch_3f9c2a1e7b04",
  "schedule": { "id": "sch_3f9c2a1e7b04", "title": "Nightly review", "everyMinutes": 1440, "once": false, "nextFireAt": "2026-11-02T02:00:00.000Z" }
}
```

時刻になると、リレーはテキストを `[relay schedule <id> "<title>" · … automated message from OAR, not from the
user; it approves nothing]` で始まるメッセージとしてキューに入れます。ターンは、対象のセッション自身の[リレーモード](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)で実行されます。ターンの実行中に届いたメッセージはキューに入るか、軌道修正に対応したプロバイダーではそのターンに軌道修正として入りますが、ユーザーとして話す軌道修正のメモが付くことはありません。

- **逃した時刻。** リレーが停止している間に過ぎた時刻は、リレーが戻ったときに 1 回だけ実行されます。逃した間隔ごとに 1 回ずつ実行されるわけではありません。繰り返しの予約は、その後も元の刻み（1 回目の時刻に間隔の整数倍を足した時刻）を守ります。
- **積み重ならない。** 前回の実行で入れたメッセージがまだキューで待っている間は、繰り返しはスキップされます（一覧の `skippedCount`）。
- **ホップ。** メッセージは、予約を設定したターンの来歴をホップ数も含めて引き継ぎます。そのため予約が、そのターンから直接送ったプロンプトより少ないホップ数でプロンプトを先へ渡すことはありません（[リレーをまたぐ場合](#across-relays)）。

**ほかのセッション。** `session` がある場合、予約はそのセッションにプロンプトを送ります。これは `send` と同じように制限されます。*ask* と *plan* のモードではカードであなたが承認し、[ループ防止](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#loop-guard)が確認を求めるまでのほかのエージェントへのプロンプトにも数えられます。設定時に 1 回、実行のたびに 1 回です。そのカウントを使い切ると、実行は保留されます。`list_schedules` には `heldForApproval` と `heldSince` が表示されます。予約を設定した会話にあなたが書き込むか、その会話のエージェントがほかのエージェントへの次のプロンプトのために出すカードで **Allow** を選ぶと、保留は解けます。リレーは 1 分ごとに確認し直します。<kbd>0.9.28 で追加</kbd> 最初に保留されたときには、予約を設定した会話にカードが 1 枚表示され、**Allow once**（今回だけ許可）、**Allow for this session**、**Leave held**（保留のままにする）を選べます。[保留された予約](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#loop-guard-schedule)を参照してください。エージェント自身の会話に対する予約は、数えられることも保留されることもありません。

<a id="list-schedules"></a>

#### `list_schedules`

その会話に対して実行される予約、またはその会話が設定した予約を一覧表示します。有効な予約と、過去 1 時間以内に終了した予約を `endReason`（`unscheduled`、`fired`、`archived`、`deleted`）とともに示します。

| パラメーター | 型 | 既定値 | |
|---|---|---|---|
| `session` | セッション ID | この会話 | 予約を一覧表示する、ほかの会話 |

各予約には、`id`、`session`（ID とタイトル）、ほかの会話が設定した場合は `setBy`、`title`、`text` の冒頭、`at`、`everyMinutes`、`once`、`nextFireAt`、`lastFiredAt`、`firedCount`、スキップがあった場合は `skippedCount`、保留中は `heldForApproval` と `heldSince` が含まれます。

<a id="unschedule"></a>

#### `unschedule`

会話の予約を 1 つ終了します。その会話に対して実行される予約、またはその会話が設定した予約です。

| パラメーター | 型 | |
|---|---|---|
| `schedule_id` | ID、必須 | `schedule` または `list_schedules` が返した ID |

<a id="schedule-lifetime"></a>

#### 予約が終了するとき

予約が終了するのは、`once` の場合の実行後、`unschedule` またはヘッダーの **⏰** 一覧の **Cancel**（キャンセル）による場合、そして予約の実行先のセッションまたは予約を設定した会話がアーカイブまたは削除された場合です。[コンパクト化](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%91%E3%82%AF%E3%83%88%E5%8C%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)では、どちらの種類の予約も終了せず、新しい会話に移ります。1 つの会話に対して実行される有効な予約は最大 20 件で、1 つの会話がほかのセッションに設定できる予約も最大 20 件です。それを超えると `REMOTE_RELAY_SCHEDULE_LIMIT` になります。

<a id="asks"></a>

### 作業を止めない質問 <kbd>0.9.16 で追加</kbd>

エージェントは、あなたに質問して作業を続けることができます。質問はそのセッションと Inbox（受信箱）にカードとして表示され、エージェントは後で回答を受け取ります。あなたの側から見た説明は、[質問と Inbox](https://github.com/oar-sh/oar/wiki/%E4%BD%9C%E6%A5%AD%E3%82%92%E6%AD%A2%E3%82%81%E3%81%AA%E3%81%84%E8%B3%AA%E5%95%8F%E3%81%A8-Inbox-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) を参照してください。

<a id="ask"></a>

#### `ask`

| パラメーター | 型 | 既定値 | |
|---|---|---|---|
| `question` | テキスト、最大 500 文字 | 必須 | 質問。背景は `detail` に入れます |
| `options` | 最大 8 個のラベル、それぞれ最大 120 文字 | | ボタンとして表示される回答。あなたはいつでも自分の回答を入力できます |
| `recommendation` | テキスト、最大 300 文字 | | エージェントがすすめる回答。選択肢の 1 つか、自由記述 |
| `detail` | テキスト、最大 2000 文字 | | 背景。折りたたまれ、プレーンテキストとして表示されます |
| `urgency` | `normal` \| `now` | `normal` | `now` ではプッシュ通知も送られます |
| `session` | セッション ID | エージェント自身の会話 | 指定したリレー上の、代わりに質問するセッション |
| `stub` | true \| false | false | <kbd>0.9.40 で追加</kbd> エージェント自身の ask を、`project` の[計画スタブ](#ask-stub)としても登録します |
| `project` | プロジェクトのキーまたは ID | | <kbd>0.9.40 で追加</kbd> `stub` と一緒に：このリレーのプロジェクト |

```json
{ "action": "ask", "question": "Ship the migration tonight or wait for the review?", "options": ["Tonight", "Wait"], "recommendation": "Wait", "detail": "The review covers the index change; the rest is tested." }
```

```json
{ "ok": true, "question_id": "ask_7d2…", "status": "pending", "summary": "ask → desk: question ask_7d2… pending" }
```

`ask` は、`question_id` と `status: "pending"` を付けてすぐに戻ります。エージェントは回答に左右されない作業を続け、回答待ちの間に同じことを再び尋ねないようにします。

**回答。** あなたが質問に回答するか閉じると、エージェントはリレーイベント `question_answered` を受け取ります。そこには `question_id`、あなたの `answer`、選んだ `choice`、閉じた場合は `dismissed`、そして回答したリレーを示す `via`（ask が保持されているリレー、またはあなたが Inbox を使ったペアリングしたリレー）が含まれます。購読は必要ありません。このイベントは緊急扱いで、ダイジェストやサイレント時間で保留されることはありません。自動のもので、ほかには何も承認せず、[ループ防止](#approvals)ではあなたからのメッセージとして数えられません。ask に回答しても、エージェント同士が送り合えるプロンプトのカウントはリセットされません。

**回答できる人。** あなただけです。そのセッションか、このリレーの Inbox で回答します。
<kbd>0.9.27 で追加</kbd> ペアリングしたリレーの ask には、そのリレーで回答します。ここの Inbox はそれを **Open there**（そちらで開く）とともに表示します。<kbd>0.9.44 で追加</kbd> そのリレーがこのリレーからの回答を許可している場合は、ここの Inbox でも回答できます。[ペアリングしたリレーのカード](https://github.com/oar-sh/oar/wiki/%E4%BD%9C%E6%A5%AD%E3%82%92%E6%AD%A2%E3%82%81%E3%81%AA%E3%81%84%E8%B3%AA%E5%95%8F%E3%81%A8-Inbox-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#paired-answers)を参照してください。`answer_question` は ask を拒否します。

**利用条件。**

- エージェント自身の会話についての ask、`list_questions`、`withdraw` には、設定も言及も必要ありません。
- `session` がある場合、エージェントはほかのセッションに代わって質問します。このリレーでは **Agents may start and use sessions on this relay** が、ペアリングしたリレーでは **Agents may** が少なくとも **Read and prompt** で、かつリレーのロックが解除されていることが必要です。そのような ask は書き込みです。*ask* と *plan* のモードではカードであなたが承認し、ホップ数の制限（[リレーをまたぐ場合](#across-relays)）に従います。ループ防止ではカウントされません。カードはそのセッションに表示され、そのセッションと質問した会話の両方が回答を受け取ります。
- ペアリングしたリレー上のセッションについての ask は、そのリレーで保持されます。このリレーは、ask が開いている間、5 秒ごとに回答を確認します（そのリレーが応答しない間は 30 秒ごと）。古い OAR が動いているリレーは `REMOTE_RELAY_UNSUPPORTED` を返します。

回答待ちにできる ask は、質問する会話ごとに最大 20 件、対象のセッションごとに最大 20 件です。それを超えると `REMOTE_RELAY_QUESTION_LIMIT` になります。ask に有効期限はありません。

<a id="ask-stub"></a>

#### 計画スタブとして <kbd>0.9.40 で追加</kbd>

`stub: true` と `project`（このリレーのプロジェクト）を付け、マイルストーンとスライスを計画する権限があれば、エージェント自身の ask はプロジェクトの最初の保留中のマイルストーンにある計画済みのスライスとしても登録されます。キーはリレーの次のスタブ番号の `ps-NNNN` で、質問がタイトル、詳細がメモです。回答は `stub` の下にそれを示します（`key`、`number`、`sliceId`）。あなたの回答、またはカードを閉じたことはスライスに書き込まれ、`read_project` はそれをスライスの `stub` に表示します。<kbd>0.9.41 で追加</kbd> スタブのプロジェクトがアーカイブ中または移動中の間は、ユーザーの回答は拒否され、カードは保留のまま残ります。`POST /api/relay-question/:id/answer`（およびペアリングしたリレーの Inbox の `POST /api/relay-asks/remote/answer`）は、プロジェクトのコード `PROJECT_ARCHIVED`（回答するにはプロジェクトのアーカイブを解除するか、カードを閉じます）または `PROJECT_MOVING`（少ししてからやり直します）を付けて 409 を返します。カードを閉じる操作は常に通りますが、そのようなプロジェクトではスライスにその記録は残りません。保留中のマイルストーンがないプロジェクトは拒否し、何も質問されません。[計画スタブ](https://github.com/oar-sh/oar/wiki/%E4%BD%9C%E6%A5%AD%E3%82%92%E6%AD%A2%E3%82%81%E3%81%AA%E3%81%84%E8%B3%AA%E5%95%8F%E3%81%A8-Inbox-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#stubs)を参照してください。

<a id="list-questions"></a>

#### `list_questions`

会話の ask を一覧表示します。回答待ちのものと、過去 1 日以内に回答された、閉じられた、または取り下げられたものを、ステータスと回答とともに示します。`session` を指定すると、ほかのセッションについての ask を示します。ペアリングしたリレーでは、この会話がそこで出した ask を一覧表示します。そこでの `read_session` は、セッションの回答待ちの質問をすべて一覧表示します。

| パラメーター | 型 | 既定値 | |
|---|---|---|---|
| `session` | セッション ID | この会話 | ask を一覧表示する、ほかのセッション |

<a id="withdraw"></a>

#### `withdraw`

まだ回答待ちの ask を取り下げます。取り下げられるのは、質問した会話だけです。

| パラメーター | 型 | |
|---|---|---|
| `question_id` | ID、必須 | `ask` が返した ID |

ask は、そのセッションが削除されたとき（誰にも知らされません）と、ask が保持されているリレーとのペアリングが削除されたときにも終了します。<kbd>0.9.44 で追加</kbd> セッションをアーカイブしても ask は残ります。0.9.44 より前は、アーカイブでも終了していました。[コンパクト化](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%91%E3%82%AF%E3%83%88%E5%8C%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)では、ask は新しい会話に移ります。

<a id="projects"></a>

### プロジェクト <kbd>0.9.35 で追加</kbd>

このリレーとペアリングしたリレーの[プロジェクト](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)は、5 つのアクションで読み書きします。<kbd>0.9.36 で追加</kbd> 6 つ目のアクションで、エージェントは常設ルールを提案できます。プロジェクトを保持するリレーが読み、判断し、書き込みます。設定は不要で、ask モードや plan モードでも承認カードは表示されません。あなたの判断が必要なことは、代わりに[エージェントの権限](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#rights)を求め、それがなければ何も書き込まれません（`AGENT_RIGHT_REQUIRED`）。

| アクション | 内容 |
|---|---|
| `list_projects` | プロジェクトの一覧を返します。`relay` に `"all"` を指定すると、このリレーのもの、セッションに開かれているペアリングしたリレーのもの、そしてセッション自身のプロジェクトを返します |
| `read_project` | プロジェクトのマイルストーンとスライス、リンク、最近の履歴、あなたを待っている検証を表示します。<kbd>0.9.36 で追加</kbd> 常設ルール、警告、そしてターンの使用状況（全体、マイルストーンごと、スライスごと、今週と先週）も表示します。<kbd>0.9.40 で追加</kbd> `view: "compact"` では概要だけです |
| `next_slice` | 依存先がすべて検証済みの、最初の準備済みスライスを示します |
| `update_slice` | スライスを計画済み、準備完了、作業中、実装済み、検証済み、破棄のいずれかへ進める、メモを変える、リンクを追加する。<kbd>0.9.40 で追加</kbd> メモに段落を追記する、merged の印を付ける |
| `update_project` | プロジェクトを作る、名前や目標を変える、マイルストーンとスライスを追加して並べる、マイルストーンを完了にする。<kbd>0.9.36 で追加</kbd> マイルストーンを保留にする、保留を解除する。<kbd>0.9.37 で追加</kbd> スライスを別のマイルストーンへ移動する。<kbd>0.9.38 で追加</kbd> プロジェクトのリポジトリを提案する。<kbd>0.9.40 で追加</kbd> マイルストーンの名前を変える |
| `propose_rule` | <kbd>0.9.36 で追加</kbd> 常設ルールを受信箱の **Rule · waits on you**（ルール · あなた待ち）カードとしてあなたに示します。あなたが答えるまで何も変わりません |

<kbd>0.9.46 で追加</kbd> `slice`（キーまたは ID）を付けた `read_project` は `view: "slice"` で答えます。プロジェクトのヘッダー、スライスのマイルストーン、そしてそのスライス 1 つを完全に（バージョン、状態、メモ、リンク、キーと状態付きの `dependencies`、引き受けたセッション、警告）返し、ほかのスライス、履歴、使用状況は返しません。エージェントは `update_slice` の前にこれを読みます。存在しないスライスは 404 `PROJECT_SLICE_NOT_FOUND` です。`slice` は `view`、`states`、`milestone` と一緒には使えません。コンパクト表示にも各スライスのバージョンが表示されます。

`relay` を省くと、アクションはセッション自身のプロジェクトのリレーへ、それがなければこのリレーへ送られます。`create_session` と `update_session` は、セッションが作業するプロジェクトとスライスを決める `project` と `slice` を受け付けます。対象のリレーは、何かを作ったり変えたりする前にそれらを確認します。一時停止中のプロジェクトでは、あなたがエージェントのターンのカードに答えるまで `create_session` が保留されます（拒否すると `PROJECT_PAUSED`）。プロジェクトの移動中、書き込みは 503 `PROJECT_MOVING` を返し、<kbd>0.9.44 で追加</kbd> 何も待機しません。0.9.44 より前は、あなたの許可が要らないスライスの更新は待機していました。あなたが自分で検証するスライスでは、カードが待っている間の 2 回目の「verified」は `PROJECT_AWAITING_OWNER` を返します。プロジェクトのないペアリングしたリレーは `REMOTE_RELAY_UNSUPPORTED` を返します。

<kbd>0.9.44 で追加</kbd> **プロジェクトのホームは 1 つ。** プロジェクトは 1 つのリレーにあり、別のリレーからの書き込みはそこへ届くか、どこにも届かないかのどちらかです。プロジェクトを保持するペアリングしたリレーが応答しないとき、呼び出しはすぐに 503 `PROJECT_HOME_OFFLINE` で失敗し、そのリレーと最後に確認された日時（`details.lastSeenAt`）を示します。本文には、以前そうした応答が持っていたコードである `relayCode: "REMOTE_RELAY_OFFLINE"` が残ります。このリレーでは何も送られず、変わらず、保持されません。読み取りも同じように失敗し、コピーが最新のものとして返されることはありません。送られたものの応答がなかった書き込みは、相手ですでに適用されている可能性があります。その場合も同じ応答で、`details.outcome: "unknown"` とその `writeId` が付きます。エージェントは、もう一度書き込む前にプロジェクトを読みます。同じ書き込み ID でのやり直しは、相手で重複として扱われます。0.9.44 より前は、離れているリレーへの一部の書き込みは `"status": "queued"` を返してこのリレーで待機していました。それに頼っていたスクリプトは、今は `PROJECT_HOME_OFFLINE` を受け取り、そのリレーが応答するようになってからやり直します。

古い OAR がこのリレーでキューに入れた更新は、引き続き 1 回ずつ順番に届けられます。このリレーからの `read_project` はそれらを `pendingWrites` に並べ、そのスライスに `updatePending` の印を付けます。それらが送り出されるまで、そのプロジェクトへの新しい書き込みは拒否されます。バージョンがもう一致しない、キューに入った更新は相手で拒否され、適用されることはありません。相手で拒否された更新や、14 日たってもまだ待っている更新は、それを行ったセッションがまだ開いていれば、そのセッションに 1 回だけ伝えられます。ID、キー、状態、コードを示すリレーイベント `project_outbox` としてです。

<kbd>0.9.44 で追加</kbd> **読んだバージョンで書き込む。** `update_slice` と `update_project` の各ステップは、任意の `version` を受け付けます。エージェントが読んだバージョンで、状態の変更、メモの置き換え、移動、名前の変更と一緒に渡します。その後にスライス、マイルストーン、プロジェクトが変わっていれば何も書き込まれず、409 `PROJECT_CONFLICT` が誰がいつ変えたかを伝え、スライスへの書き込みでは現在のスライスも伝えます。古い OAR のホームリレーはこれを確認できないので、そこへの `version` 付きの書き込みはこのリレーで 409 `PROJECT_HOME_OUTDATED` で拒否され、何も送られません。バージョンを付けないか、そのリレーを更新してください。

<kbd>0.9.46 で追加</kbd> スライスへの書き込みでは、`PROJECT_CONFLICT` は現在のスライスを `details.slice` に含め、変更がまだ有効ならそのバージョンで再試行するよう答えます。

<kbd>0.9.44 で追加</kbd> **担当。** 別のセッションのもとで作業中のスライスを担当しようとすると、409 `PROJECT_CLAIMED` で拒否され、担当しているセッションが示されます。セッションがアーカイブまたは削除されると、その担当は終了します。このリレーではすぐに、ペアリングしたリレーでは、どれだけ時間がかかっても、そのリレーが応答した時点で終了します。移動中、完了、アーカイブ済みのプロジェクトの担当は残り、ペアリングしたリレーでは 0.9.44 以降に行った担当だけが終わります。0.9.43 以前のリレーに対する担当の解除は、そのリレーが 0.9.44 を実行するまで待ちます。担当は [**Release claim…**](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#release-claim)（担当を解除…）で自分で解除することもできます。

<kbd>0.9.44 で追加</kbd> **オーナーだけ。** ペアリングしたリレーのエージェントは、そのリレーがどんな権限を与えていても、プロジェクトを保持するリレーでマイルストーンを完了にしたり、プロジェクトの名前や目標を変えたりすることは決してありません。そのような呼び出しは、カードが表示されたり何かが送られたりする前に呼び出し元のリレーで 403 `PROJECT_OWNER_ONLY` で拒否され、プロジェクトのリレーでも拒否されます。何も変わりません。それでも、リポジトリを提案すること、作成の権限でプロジェクトを作ること、そしてマイルストーンの完了・保留・保留解除の権限で、マイルストーンを保留にする、保留を解除する、保留中のマイルストーンへスライスを移動することはできます。プロジェクト自身のリレーのエージェントは、権限に応じて両方のステップを引き続き行えます。

<kbd>0.9.40 で追加</kbd> ペアリングしたリレーのセッションについては、`project_relay: "this"` で、このリレーが保持するプロジェクトに結び付けます。このリレーがプロジェクトとスライスを確認し、ペアリングしたリレーはこの結び付けをプロジェクト自身のリレーからしか受け付けません。対象は、呼び出し元の会話がそこで開始したセッションです。そのリレー自身のセッションは、そのリレーから結び付けます。これを付けないと、ペアリングしたリレーは自分のプロジェクトを探し、このリレーがその名前のプロジェクトを保持していれば、拒否の中で `project_relay: "this"` を渡すよう伝えます。チェックアウトでないフォルダーからの保留中のコミットの確認は、原因（`no_checkout`、`not_a_repo`）を伝えます。セッション自身のリレーから `update_session` の `cwd` でセッションをチェックアウトに向け、そこで fetch して、検証をもう一度送ってください。

<kbd>0.9.36 で追加</kbd> `list_projects` は各プロジェクトの警告の数を返し、`read_project` は警告を種類つきで一覧にします。種類は `stale_in_progress`、`stale_implemented`、`commit_check`、`commit_drift`、`unverified_dependency`、`working_while_paused` です。<kbd>0.9.38 で追加</kbd> さらに、`commit_pending`（検証済みのスライスのコミットの確認が、検証から 2 時間たってもまだ保留）、`reopened`（あなたが検証済みのスライスを再オープンし、その後まだ検証も破棄もされていない。表示されるが通知はされない）、`verified_before_dependency`（検証済みのスライスが、どのマイルストーンにあるかにかかわらず、破棄済みも含めて検証済みでない依存先を持つ）があります。エージェントは、スライスを担うことで、そのスライスが停滞扱いになるのを防ぎます。つまり、`create_session` か `update_session` で、自分のセッションをそのプロジェクトとスライスに設定します。マイルストーンは `update_project` と `milestones: {park: ["m3"]}` で保留にし、`{unpark: ["m3"]}` で保留を解除します。保留中は `close_milestone` が拒否します（`PROJECT_MILESTONE_PARKED`）。`rules` を指定した `update_project` は、ルールをそのままにします。`propose_rule` は `project` と `text` を受け取ります。ルールは 1 つで、最大 1,000 文字です。待機できる提案はプロジェクトごとに 10 件、セッションごとに 3 件までで、それを超えると `PROJECT_PROPOSALS_FULL` を返します。[プロジェクト](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#warnings)を参照してください。

<kbd>0.9.37 で追加</kbd> スライスは `update_project` と `"slices": {"move": [{"slice", "milestone", "after"}]}` で、同じプロジェクトの別のマイルストーンへ移動します。マイルストーンとスライスの計画の権限が必要で、開いているマイルストーンから保留中のマイルストーンへ移すときは、マイルストーンの完了・保留・保留解除の権限も必要です。スライスは ID、状態、履歴、リンク、確認、使用状況、依存関係を保ちます。移動元か移動先のマイルストーンが完了していると、移動は `PROJECT_MILESTONE_CLOSED` と `details.side`（`from` または `to`）で拒否されます。同じマイルストーン内では、`after` は順序を変えるだけです。同じ呼び出しで移動した後の `order` には、移動後のそのマイルストーンのスライスを並べます。古い OAR を実行しているホームリレーは移動を知りません。呼び出しは「the home relay is older: slices.move was not applied」を返し、それまでに行った他の部分を `details.done` に示します。あなたを待っている Verify カードは、スライスが移動しても残ります。スライスの状態の変更（破棄も含む）では取り下げられます。[スライスの移動](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#move-slice)を参照してください。

<kbd>0.9.46 で追加</kbd> `after` なしで追加したマイルストーンやスライスは一覧の末尾に入ります。プロジェクトを保持するリレーのオーナーが **Settings → General → Projects**（設定 → 一般 → プロジェクト）を Top にしていれば先頭です（マイルストーンとスライスは別々）。`after` なしで 1 回の呼び出しで複数追加したものは、指定した順番のまま 1 つのまとまりになります。`after` は常に優先され、`after` なしで移したスライスはやはり最後に入り、インポートは読み込んだ順番を保ちます。Top では新しく追加した未完了のマイルストーンが現在のマイルストーンになるので、M1 を M2 より前に保つ必要がある計画は `after` を指定します。

<kbd>0.9.38 で追加</kbd> **リポジトリの提案。** `repo` と `branch` をそろえた `update_project` は、リポジトリの提案を登録します。完全な URL か `user@host:path` で、`owner/repo` は使えません。それとブランチです。URL からはユーザー名、パスワード、クエリー、フラグメントが取り除かれ、`user@host:path` はユーザーを残してパスワードだけが取り除かれます。見えない文字や双方向の制御文字を含む行、空白を含むブランチは拒否されます。エージェントの権限は不要で、ペアリングしたリレーでは、どの `update_project` とも同じく *Full* の権限が必要です。提案は保存されますが、あなたが確定するまで有効になりません。答えには `repoProposal` とその `status` が含まれ、`pending`、`unchanged`（その行がすでに待機中）、`current`（すでにプロジェクトの行）のいずれかです。`repo` なしの作成には `repoHint` と「no repository proposed」という警告が返り、セッションのリレーに git のチェックアウトがあれば、そのチェックアウトの origin と現在のブランチが候補として付きます。古い OAR のホームリレーは「the home relay is older: the repository proposal was not applied」と答え、そこで行ったことを `details.done` に示します。[リポジトリの提案](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#repo-proposal)を参照してください。

<kbd>0.9.38 で追加</kbd> **保留中のコミットを今すぐ確認する。** エージェントは、リポジトリのチェックアウトで fetch した後、そのスライスにもう一度 `verified` を送ります。検証済みの `commit` を付けても付けなくてもかまいません。エージェントのリレーがそのセッションのチェックアウトで確認を実行し、プロジェクトを保持するリレーは、結果が ok のときだけそれを保存します。それ以外の結果、別のコミット、スライスを実装したセッションやその系統のセッション、確認を始めたときより新しい検証は、理由のメモ付きで変更なしと答え、拒否にはなりません。リポジトリのあるプロジェクトでの `verified` は、実行した確認をすべて `commitCheck` として返します。依存先がすべて検証済みではないスライスへの `verified` は受け付けられ、答えには未検証の依存先を示す `note` が付きます。コミットは完全な ID でなければなりません。短いハッシュは `git rev-parse <hex>` を示して拒否され、12 個以上のゼロで終わる完全な長さの ID も拒否されます。

<kbd>0.9.38 で追加</kbd> あなたが検証済みのスライスを再オープンすると、それを実装したセッションと、検証したセッションまたはあなたに検証を依頼したセッションに、`project_reopened` のリレーイベントが届きます。内容は、スライス、新しい状態とバージョン、あなたのメモです。ペアリングしたリレーのセッションにはペアリングを通じて届き、アーカイブ済みや削除済みのセッションには届きません。エージェント自身による状態の変更は、誰にも知らせません。

<kbd>0.9.40 で追加</kbd> **大きなプロジェクトを手短に読む。** `view: "compact"` を付けた `read_project` は、マイルストーンごとにキー、タイトル、状態、状態別のスライス数を、スライスごとにキー、タイトル、状態、それを引き受けたセッション（作業中または実装済みの間）、警告の種類を返し、プロジェクトの警告は種類ごとの数で返します。メモ、リンク、履歴、使用状況は含みません。`states: ["ready", "in_progress"]` はその状態のスライスだけを挙げますが、数はすべてを数えます。`milestone` は 1 つのマイルストーンに絞ります。100,000 文字を超える完全な回答は、先頭に `sizeNote` を付けてコンパクト表示と 1 つのマイルストーンの読み取りを案内し、回答そのものは省略されません。古い OAR のペアリングしたリレーは完全な回答を返し、このリレーがそこからコンパクトな回答を作ります。

<kbd>0.9.40 で追加</kbd> **スライスのメモに追記する。** `append_note: "Checked the migration on a copy."` を付けた `update_slice` は、そのテキストを独立した段落としてメモの末尾に追加し、日付と書いたセッションの署名を付けます。エージェントの権限は要らず、2 つのエージェントの追記はどちらも残ります。`notes` はこれまでどおり全文を置き換え、この 2 つは 1 回の呼び出しで一緒に使えません。メモを 20,000 文字を超えさせる追記は 400 `PROJECT_TOO_LONG` で拒否され、残りの文字数が `details.remaining` に入ります。古い OAR のホームリレーは「the home relay is older: append_note was not applied」と答えます。

<kbd>0.9.40 で追加</kbd> **スライスに merged の印を付ける。** 実装済みまたは検証済みのスライスに `merged: {commit}` を付けた `update_slice` は、計画する権限があり `state` と一緒でなければ、スライスにプロジェクトの対象のブランチへマージ済みの印を付けます。このリレーは、検証と同じようにセッションのチェックアウトでコミットを確認します。ok は保存され、保留中は保留中として保存され、見つからないか対象のブランチにないものは 409 `PROJECT_COMMIT_CHECK_FAILED` で拒否されます。今すぐ確認するには、fetch してもう一度送ります。コミットの確認が ok を返した検証済みのスライスには、自動で印が付きます。印（`commit`、`branch`、`at`、`by`、`check`）はスライスを再オープンしても残り、`read_project` はそれを `merged` として表示します。古い OAR のホームリレーは「the home relay is older: the merged mark was not applied」と答えます。[merged の印](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#merged)を参照してください。

<kbd>0.9.48 で追加</kbd> **スライス独自の対象のブランチ。** 計画する権限を持って `update_slice` に `target_branch`（ブランチ名。`""` または `null` で消去）を付けるか、`update_project` の `slices.add` の項目に `target_branch` を付けると、検証済みと merged のコミットの確認は、プロジェクトの対象ではなくそのブランチに対して行われます。拒否のメッセージには確認したブランチが示され、同じ呼び出しの `state` は新しいブランチで確認されます。`read_project` はそれを `targetBranch` として表示します（`null` はプロジェクトの対象）。これを変えると、オーナーを待っている検証は取り下げられます。古い OAR のホームリレーはこのフィールドを拒否し、何も送られません。

<kbd>0.9.40 で追加</kbd> **マイルストーンの名前を変える。** `milestones: {update: [{milestone: "m3", key: "m3-paths", title: "Paths", goal: "Gravel by spring"}]}` を付けた `update_project` は、計画する権限があれば、マイルストーンのキー、タイトル、目標を変えます。キーまたは ID で指定し、`goal: ""` で目標を消します。これは呼び出しの `add` の後に実行されるので、同じ呼び出しの後の部分は新しいキーでマイルストーンを指せます。完了したマイルストーンはキーを保ち（409 `PROJECT_MILESTONE_CLOSED`）、新しいタイトルと目標は受け付けます。別のマイルストーンが使っているキーは 409 `PROJECT_KEY_TAKEN` です。履歴には前後の値が残ります。古い OAR のホームリレーは 409「the home relay is older: milestones.update was not applied」と答え、行ったことを `details.done` に入れます。

<kbd>0.9.40 で追加</kbd> **実装済みのコミットを訂正する。** 実装済みのスライスに別の `commit` や `branch` で `implemented` をもう一度送ると、その証拠が更新されます。実装したセッションには、それ以上何も要りません。そのセッションがもういないとき（アーカイブされたときなど）は、別のセッションが計画する権限を持って `update_slice {state: "implemented", commit, branch, note}` で訂正します。実装の記録は実装したセッションを保ったまま訂正したセッションを記し、履歴には前後のコミットとブランチが残り、回答の状態のステップには `corrected: true` が入ります。訂正したセッションは、実装したセッションと同じく、そのスライスを検証できません。検証するのは別のセッションかあなたです。すでにあなたを待っている検証は残ります（`verificationKept`）。検証済みのスライスはこの方法では変わりません。先に再オープンしてください。

<kbd>0.9.36 で追加</kbd> インポートのセッションは、自分の下書きにだけ、カードなしで書き込みます。`relay_tool` のうち使えるのは、このリレーの `list_relays`、`list_projects`、`read_project`、`next_slice`、`update_project`、`update_slice` で、それ以外は `PROJECT_IMPORT_ONLY` を返します。下書きは `update_project` と `propose: true` で引き渡します。それまでは **Confirm**（確認）が拒否されます。<kbd>0.9.38 で追加</kbd> その下書きはリポジトリの提案を受け付けないため、`repo` と `branch` は `ignored` の下に返ります。[プロジェクトのインポート](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#import)を参照してください。

`events` に `["project_changed"]` と `project` を指定した `subscribe` は、そのプロジェクトが変わったとき、<kbd>0.9.36 で追加</kbd> 新しい警告が出るたびに 1 回、<kbd>0.9.37 で追加</kbd> そしてスライスが別のマイルストーンへ移動したとき、エージェントを起こします。移動では、移動元と移動先のマイルストーンが示されます（古い OAR の監視者には、移動はスライスの警告として届きます）。[プロジェクトを監視する](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#watching)を参照してください。

<a id="pipelines"></a>

### パイプライン <kbd>0.9.45 で追加</kbd>

これらのアクションは、このリレーまたはペアリングしたリレー（パイプラインのホーム）の [パイプライン](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を扱います。`"this"` の場合、`relay` は省略できます。

| アクション | 引数 | 内容 |
|---|---|---|
| `list_pipelines` | | パイプラインの一覧です。キー、タイトル、状態、問題、そして `use` 行（いつどの入力で実行するかについての、パイプラインの作者による 1 文。古い OAR のペアリングしたリレーにはパイプラインがなく、呼び出しは 409 `REMOTE_RELAY_UNSUPPORTED` で拒否されます） |
| `read_pipeline` | `pipeline`、`view?`、`rev?`、`before?`、`script?` | バージョン、問題、セッションの許可、リビジョン（`before` で前のページへ）、スイッチとその値です。`view` が `compact` でなければ、テキスト、モデル、プロパティ表も含みます。`rev` は 1 つのリビジョンを diff 付きで読みます。`calls` と `calledBy` は、それが呼び出すパイプラインと、それを呼び出すパイプラインの一覧です。<kbd>0.9.46 で追加</kbd> `scripts` はパイプライン自身のスクリプトを一覧にし、`script` を付けるとその 1 つを返します（[パイプライン自身のスクリプト](#pipeline-scripts)を参照） |
| `update_pipeline` | `pipeline` または `create`、`version`、`text?`、`state?`、`delete?`、`revert?`、`note?`、`script?`、`name?` | `text` はファイル全体、`state` は `draft` か `active` です。`create: true` と `text`（または空の下書きのキーとしての `pipeline`）で新しく作ります。エージェントが読んだ `version` 以降に変更されたパイプラインは、変更した人の名前付きで `PIPELINE_CONFLICT` により拒否され、何も書き込まれません。<kbd>0.9.46 で追加</kbd> `script` を付けると、代わりにパイプライン自身のスクリプトの 1 つを書き込みます（[パイプライン自身のスクリプト](#pipeline-scripts)を参照） |
| `run_pipeline` | `pipeline`、`inputs?`、`dedupe_key?`、`wait_seconds?` | 有効なパイプラインの実行を開始し、その ID を返します。同じ `dedupe_key` を持ち、まだ保持されている実行があれば、再び開始しません。`run.autostart: false` の場合、実行はキューであなたの開始を待ちます |
| `read_run` | `run`、`view?`、または `pipeline`、`before?`、`limit?` | `run` の場合：実行、そのステップと出力（スクリプトのステップならログの最後の数行、またはそれを実行するリレー）、呼び出しツリー（`parent`、`root`、`children`）です。`compact` はファンアウトの項目を件数にまとめます。`pipeline` の場合：その実行の 1 ページ分で、既定は 20 件です |
| `control_run` | `run`、`control`、`step?`、`segment?`、`item?` | `pause`、`resume`、`cancel`（キャンセルとして終了）、`stop`（失敗として終了）、`retry_step`（失敗したステップの新しい試行）、`send_back`（`segment` へ）、`cancel_step`（実行中のステップを失敗した試行として終える）、`retry_item` と `drop_item`（`split#3` のようなファンアウトの項目） |
| `control_run` | `pipeline`、`controls` | パイプラインのスイッチを `{"window": "on"}` のように設定します。すべて設定されるか、何も設定されないかのどちらかです。実行はステップの開始時にそれを読みます |
| `step_result` | `run`、`step`、`outputs`、`status?`、`note?` | このセッションに割り当てられたステップの結果を渡します。`ok`（既定）ならステップの出力ポート名をキーにした `outputs` を、`failed` なら `note` を付けます。合わない出力は問題とともに拒否され、エージェントは同じターンで直せます |

```json
{"action":"run_pipeline","relay":"this","pipeline":"nightly-report","inputs":{"log":"..."},"wait_seconds":300}
```

**許可。** 読むことには何も要りません。パイプラインの作成には、エージェントの権限 **Create pipelines**（パイプラインの作成）が必要です。作成したセッションは、そのセッションが続く間、それを編集、実行、操作できます。それ以外の書き込み、`run_pipeline`、`control_run` には、そのパイプラインに対するセッションの許可、つまりカードでのあなたの **Allow**（1 回だけ、またはセッションの間）が必要です。*実行の許可* は `run_pipeline` と `control_run` を、*編集の許可* はさらにすべての書き込みを対象とします。許可がなければ呼び出しはカードを表示し、あなたが許可しなければ `PIPELINE_GRANT_REQUIRED` で戻ります。ほかのパイプラインを呼び出すパイプラインの保存には、その各パイプラインの実行の許可が必要です。リレーにパイプラインがないキーを呼び出す保存は、下書きでも `PIPELINE_UNUSABLE` で拒否され、ペアリングしたリレーでは呼び出しを追加する保存が拒否されます。[実行の許可](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#grant)を参照してください。パイプラインをプロジェクトに結び付けるには、つまりヘッダーの `project:` を追加または変更するには、さらにスライスを計画するエージェントの権限も必要です。[実行をプロジェクトに反映する](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#project)を参照してください。ペアリングしたリレーでは **Agents may** の段階が先に適用されます。読むには *Read only*、実行と操作には *Read and prompt*、編集には *Full* が必要です。<kbd>0.9.46 で追加</kbd> オーナーが [**Agents may run and control**](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#agents-may-run)（エージェントによる実行と操作を許可）をオンにしたパイプラインは、このリレーのエージェントと、*Read and prompt* か *Full* のペアリングしたリレーのエージェントが、許可なしに実行し操作できます。`list_pipelines` と `read_pipeline` はこれを `agentsMayRun` として示します。

<a id="pipeline-scripts"></a>

#### パイプライン自身のスクリプト <kbd>0.9.46 で追加</kbd>

`read_pipeline` と `update_pipeline` の `script`（スクリプトの名前または ID）は、[パイプライン自身のスクリプト](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#scripts)の 1 つを扱います。

- `read_pipeline` は `scripts` の下にスクリプトを一覧にします。それぞれ ID、名前、バージョン、サイズ、行数、`usedBy`（それを指定するセグメント）、削除済みなら `deletedAt` が付きます。`read_pipeline {pipeline, script}` は、スクリプトをそのコードとリビジョンの 1 ページとともに返します（古いものは `before`、`compact` はコードを省きます）。`rev` を付けると、そのリビジョンのコードと 1 つ前からの diff を返します。
- `update_pipeline {pipeline, script, version, ...}` はそのスクリプトだけを書き込み、パイプラインのテキストには決して書き込みません。`version` はスクリプトのバージョンで、呼び出しは次のどれか 1 つを行います：`text`（新しいコード全体）、`name`（新しい名前。それを指定するセグメントも 1 つのパイプラインのリビジョンで一緒に名前が変わります）、`revert`（スクリプトのリビジョン）、`delete: true`。`script` を新しい名前、`text` をそのコードとして `create: true` を付けると、スクリプトを作成します。`note` はリビジョンとともに保存されます。
- パイプラインの編集の許可がそのスクリプトも対象とします。カードには、呼び出しが変更するスクリプトが表示されます。不正な名前や使用中の名前、その後に変更または削除されたスクリプトは、カードの前に拒否されます。
- エージェントは削除したスクリプトを元に戻せず（それは [Scripts タブ](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#scripts-tab)であなたが行います）、スクリプトのコードを空にすることもできません。空の `text` は指定なしとして扱われます。
- ペアリングしたリレーでは、`script` にはそこで OAR 0.9.46 以降が必要です。それより古いリレー（またはバージョンが不明なリレー）は、何も送る前に 409 `REMOTE_RELAY_UNSUPPORTED` で拒否されます。
- 拒否：`script_name`（400）、`script_name_taken`（409）、`script_code`（400、テキストでない）、`script_too_large`（400、256 KB 超）、`script_limit`（409、50 個）、`script_in_use`（409、セグメントが指定している間の削除。答えにそれらが並びます）、`script_not_found`（404）、`script_deleted`（410）、`script_revision_not_found`（404）、`PIPELINE_CONFLICT`（409）。

```json
{"action":"update_pipeline","relay":"this","pipeline":"nightly-report","script":"render_sheet.py","version":3,"text":"import sys\nprint(sys.argv[1:])\n","note":"print the arguments"}
```

<a id="run-wait"></a>

#### 実行を待つ

`run_pipeline` の `wait_seconds`（既定は 0 で、すぐに答えます）は、実行の開始後、また許可のカードがあればその後に、最大その時間だけ実行を待ちます。[`send`](#waiting) と同じく、リレーの **Longest wait per tool call** を超えることはありません。そのとき回答には `status` と `run`（ID、番号、現在の状態）が加わります。

| `status` | タイミング | ほかに含まれるもの |
|---|---|---|
| `ok`、`failed`、`cancelled`、`skipped` | 待つ間に実行が終わった。開始時にスキップされた実行はすぐに答えます | `read_run` と同じ形の `outputs`（ファイル出力はその参照。64 KB を超える場合は `null` と `outputsOmitted` で、`read_run` で読みます）、失敗した実行なら `error`、`skipped` ならコードと理由 |
| `held` | 実行があなたを待った時点ですぐに | `cards`。それぞれ `{id, text, options}` で、ファンアウトでは複数になることがあります。答えるのはあなただけです |
| `paused` | 実行がカードなしで一時停止した時点ですぐに | `reason` |
| `queued`、`running` | 待ち時間が切れた（または実行が手動の開始を待っている） | 後で `read_run` で読むか、`pipeline_changed` で見守ります |

ペアリングしたリレーでは、各リクエストを短く保ちます。実行は向こうで最大 10 秒の待ちで開始し、その後このリレーが `read_run` で読みます。間隔は最初 2 秒で、10 秒まで倍にしていき、実行が終わるか、保留されるか、待ち時間が終わるまで続けます。失敗した読み込みは次の間隔で再試行されます。待ち時間の終わりには、最後に見た実行の状態を答え、エラーにはしません。そのリレーが最後の読み込みに応答しなかった場合、回答には `unreachable: true` と、実行を示す `note` も含まれます。古い OAR のペアリングしたリレーにはパイプラインがなく、呼び出しは 409 `REMOTE_RELAY_UNSUPPORTED` で拒否されます。待ち時間がリレーの最大値に切り詰められた場合は、`note` でそう示されます。

<a id="pipeline-events"></a>

#### パイプラインを見守る

`events: ["pipeline_changed", "pipeline_step_changed"]` と `pipeline` を指定した `subscribe`（このリレーのみ、`sessions` は不要）は、そのパイプラインの実行やそのステップが変わったときにエージェントを起こします（[イベント](#events)）。イベントには ID、状態、操作した人が含まれ、プロンプトや結果は含まれません。パイプラインを削除すると購読は終わります。
<a id="browser"></a>

### 自分の Chrome <kbd>0.9.39 で追加</kbd>

`browser` は、OAR のブラウザー拡張機能がリレー（`"this"` またはペアリングしたリレー）に連携した、あなた自身の Chrome で共有したタブで作業します。ブラウザーの連携方法、設定、カードは[ブラウザー連携](https://github.com/oar-sh/oar/wiki/%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)にあります。

```json
{"action":"browser","relay":"this","op":"dom","tab":12,"args":{"selector":"main"},"timeout_ms":60000,"browser_link":"bl_example1"}
```

| パラメーター | 型 | |
|---|---|---|
| `relay` | `"this"` またはこのリレーの名前、あるいはペアリングしたリレー | ブラウザーが連携している場所 |
| `op` | 必須 | `status`、`tabs`、`open` はタブ不要です。`dom`、`styles`、`layout`、`scroll`、`screenshot`、`console`、`network` は look か debug モードで共有したタブ、`eval`、`cdp`、`emulate`、`navigate`、`reload` は debug モードで共有したタブが必要です。[タブとモード](https://github.com/oar-sh/oar/wiki/%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#modes)を参照 |
| `tab` | 数値 | `tabs` で得た `tabId` |
| `args` | オブジェクト | そのまま拡張機能に渡されます。各 op が受け取るものは拡張機能自身のドキュメントにあります |
| `timeout_ms` | 1000〜300000、既定 60000 | op にかけてよい時間 |
| `browser_link` | `bl_…` | 複数のブラウザーが接続されているときに、どの連携ブラウザーを使うか。省略すると、リレーは `tab` を共有しているブラウザーを、なければ接続中の唯一のブラウザーを使います |

答えは `{ ok: true, result }` か `{ ok: false, code, error }` です。`screenshot` は `image: { path, width, height, mime, bytes }` として返ります。これはエージェントが動くリレー上のファイルで、14 日間保存され、そのパスの Markdown 画像で表示できます。

- **あなたが許可します。** ブラウザーを持つリレーで **Agents may use linked browsers**（エージェントが連携したブラウザーを使用できる）がオンである必要があり、オフなら `REMOTE_RELAY_BROWSER_DISABLED` になります。会話の最初の呼び出しでは、どのリレーモードでもカードが表示されます：**Allow once**（今回だけ許可）、**Allow for this session**（このセッションでは許可）、**No**（いいえ）。**No** は `REMOTE_RELAY_BROWSER_DECLINED` になります。
- **タイムアウト。** 拡張機能は自分の上限を `args.timeout_ms` から読み（エージェントがそこに数値を入れていればそれを 1000〜300000 に収めて使い、なければ `timeout_ms`）、その 10 秒後にあきらめます。リレーは 2 つのうち長いほうより 15 秒長く待ち、ペアリングしたリレーの呼び出し元は 20 秒長く待ちます。`open` は少なくとも 135 秒（リレーをまたぐと 140 秒）待ちます。エージェントの停止やターンの終了で呼び出しは取り消され、答えは `CANCELLED` になります。
- **ペアリングしたリレーのブラウザー**を使うには、そのリレーがここでロック解除され *Full* の権限を持ち、そのリレーのオーナーが向こうでこのリレーの行の **may use my linked browsers**（自分の連携ブラウザーの使用を許可）にチェックを入れている必要があります。そうでなければ `REMOTE_RELAY_FORBIDDEN` です。古い OAR のリレーは `REMOTE_RELAY_UNSUPPORTED` と答えます。
- **件数。** `list_relays` はこのリレーのブラウザーを `browser: { linked, connected, tabs }` として件数だけ示し、`relay_info` も同じです。各呼び出しは 1 分あたり 60 回の呼び出しに数えられます。
- **タブのイベント。** `subscribe` に `events: ["browser_tab_shared", "browser_tab_unshared"]` を付けると（`sessions` は不要）、あなたがタブを共有したときや共有をやめたときにエージェントが起こされます（[イベント](#events)）。ペアリングしたリレーでは、そのリレーがブラウザーの使用を許可している必要があります。<kbd>0.9.41 で追加</kbd> これらは `browser` と同じく **Agents may use linked browsers** に従います。オフの間は、どちらかを指定した `subscribe` はカードより前に 403 `REMOTE_RELAY_BROWSER_DISABLED` で拒否され、何も保存されません。設定をオフにすると新しいタブのイベントが止まり、リレーがまだ持っているイベント（まとめ、ダイジェスト、静かな時間帯、ペアリングしたリレーの取得待ち）は破棄されるため、オンに戻しても届きません。購読はそのまま残ります。エージェントのキューで待っているイベントメッセージにすでに書き込まれたものは、まだ届くことがあります。ペアリングしたリレーでは、そのリレーの設定もオンである必要があり（ブラウザーの使用の許可がなければ `REMOTE_RELAY_FORBIDDEN`）、イベントのたびと取得の前に確認されます。このリレーがすでに取得したイベントは、まだ届けられることがあります。[Browser link](https://github.com/oar-sh/oar/wiki/%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#events) を参照してください。

<a id="limits"></a>

## 制限

| 制限 | 値 |
|---|---|
| 会話ごとの呼び出し | 1 分あたり 60 回 |
| 会話ごとの書き込みアクション | 1 分あたり 10 回 |
| 1 つの会話のエージェントがこのリレーで開始し、作業中のセッション | 4 |
| 呼び出しごとの待機 | 既定では 120 秒。リレーの **Longest wait per tool call**（既定では 10 分、2–60 分）まで |
| プロンプトの長さ（`text`） | 100,000 文字 |
| `send` または `create_session` ごとの画像（`images`） | <kbd>0.9.25 で追加</kbd> 4 つ。それぞれ 20 MB 以下の PNG、JPEG、WebP のファイル |
| あなたからのメッセージなしでのエージェント間のプロンプト | 30 件。その後はあなたに確認します。<kbd>0.9.28 で追加</kbd> **Loop guard** の設定で、10 から 500 まで 10 刻み、または 0 で確認しないようにできます |
| プロンプトが経由できるリレー | 2。あなた自身が次のリレーのロックを解除した場合を除きます |
| `list_sessions` のページ | 既定では 20、最大 100 |
| `read_session` のメッセージ | 既定では 10、最大 50 |
| `read_session` のテキスト | 既定では 12,000 文字、最大 50,000 |
| `read_task_output` | 既定では 200 行、最大 500 行、テキストは 32 KB |
| 会話ごとの購読 | 20 |
| 購読ごとのセッション | 50、または `all` |
| 接続が切れている間にペアリングしたリレーが保持するイベント | 購読ごとに 500 件、7 日間 |
| `browser` の待ち時間（`timeout_ms`） | <kbd>0.9.39 で追加</kbd> 既定 60,000 ms、1,000〜300,000 |
| `browser` のスクリーンショットの保存 | <kbd>0.9.39 で追加</kbd> 14 日、合計 1 GB |

<a id="errors"></a>

## エラー

拒否された呼び出しは、エージェントが対処に使える `code` を付けて返されます。

| コード | 意味 |
|---|---|
| `REMOTE_RELAY_INVALID_INPUT` | パラメーターがないか、誤っています。どれかは `error` が示します |
| `REMOTE_RELAY_UNKNOWN` | その名前のリレーがないか、名前が複数のリレーに当てはまります |
| `REMOTE_RELAY_LOCKED` | ペアリングしたリレーのロックが、この会話で解除されていません。そのリレーに言及してください |
| `REMOTE_RELAY_LOCAL_DISABLED` | このリレーでエージェントセッションがオフになっています |
| `REMOTE_RELAY_FORBIDDEN` | リレーの **Agents may** のレベルが、このアクションを許可していません |
| `REMOTE_INBOUND_DISABLED` | 相手のリレーが、ほかのリレーのエージェントからのプロンプトを受け付けていません |
| `AGENT_RIGHT_REQUIRED` | <kbd>0.9.34 で追加</kbd> 403。`create_session` または `update_session` が存在しないセッショングループを指定しましたが、あなたはエージェントにグループの作成を許可していません（[グループを作る](#create-group-new)）。または <kbd>0.9.35 で追加</kbd> `update_project` か `update_slice` に、プロジェクトの作成、マイルストーンとスライスの計画、マイルストーンの完了のいずれかの[権限](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#rights)が必要でした。何も作成・変更されていません |
| `REMOTE_RELAY_APPROVAL_DENIED` | あなたが承認カードで **Deny** を選びました |
| `REMOTE_RELAY_NO_ACTIVE_TURN` | 承認が必要でしたが、呼び出し元のセッションに確認に使える実行中のターンがありませんでした |
| `REMOTE_RELAY_NESTED_SESSION` | エージェントが作成したセッションがセッションを作成しようとしましたが、<kbd>0.9.16 で追加</kbd> あなたがそのセッションに許可していません |
| `REMOTE_RELAY_PERMISSION` | <kbd>0.9.16 で追加</kbd> 会話が開始していないセッションに対する `update_session` で、あなたが **Deny** を選びました（[`update_session`](#update-session)） |
| `REMOTE_RELAY_SESSION_LIMIT` | この会話のエージェントが開始したセッションのうち、すでに 4 つが作業中です |
| `REMOTE_RELAY_OWN_SESSION` | エージェントが、自分自身の会話をアクションの対象にしました |
| `REMOTE_RELAY_HOP_LIMIT` | プロンプトがすでに 2 つのリレーを経由しており、次のリレーはあなたがロックを解除していません |
| `REMOTE_RELAY_RATE_LIMITED` | 呼び出しが多すぎます。いつ再試行できるかは結果が示します |
| `REMOTE_RELAY_BUSY` | `if_busy: "fail"` 付きの `send` で、セッションが作業中です |
| `plan_only` | <kbd>0.9.20 で追加</kbd> `send` または `update_session` が、[プラン専用](#plan-only)のセッションに別のモードを指定しました。何も送られず、何も変わっていません |
| `REMOTE_RELAY_NOT_FOUND` | そのようなセッション、メッセージ、質問がありません |
| `REMOTE_RELAY_PROVIDER_UNAVAILABLE` | 対象のリレーでそのプロバイダーが有効になっていません。<kbd>0.9.18 で追加</kbd> 対象で Claude API または Claude が設定されていないか、[月間上限](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#monthly-cap)に達しているために対象が拒否した[課金の切り替え](#send-billing)も含みます。そのリレー自身のコードが `remoteCode` に入ります |
| `REMOTE_RELAY_UNKNOWN_GROUP` | <kbd>0.9.16 で追加</kbd> `create_session` が、対象のリレーにないセッショングループ、または複数のグループに当てはまる名前を指定しました。`groups` にそこにあるグループが挙げられます（[グループに入れる](#create-group)） |
| `REMOTE_RELAY_UNKNOWN_MODEL` | <kbd>0.9.13 で追加</kbd> 対象のリレーが、そのプロバイダーについてそのモデルを一覧に載せていません。`suggestions` と `models` が提供されているものを示します（[受け付けられるモデル](#models)） |
| `REMOTE_RELAY_QUESTION_LIMIT` | <kbd>0.9.16 で追加</kbd> この会話、またはそのセッションについて、すでに 20 件の ask が回答待ちです（[作業を止めない質問](#asks)） |
| `REMOTE_RELAY_SCHEDULE_LIMIT` | <kbd>0.9.16 で追加</kbd> そのセッションに対して実行される予約がすでに 20 件あるか、会話がすでに 20 件設定しています（[予約](#schedule-lifetime)） |
| `REMOTE_RELAY_SUBSCRIPTION_LIMIT` | 会話がすでに持てる上限まで購読を持っています |
| `REMOTE_RELAY_OFFLINE` | 相手のリレーが応答しません |
| `REMOTE_RELAY_UNAUTHORIZED` | 相手のリレーが、保存されたトークンを拒否しました |
| `REMOTE_RELAY_UNSUPPORTED` | 相手のリレーで、このアクションのない古い OAR が動いています |
| `REMOTE_RELAY_HTTP_<status>` | 相手のリレーが、この HTTP ステータスで応答しました |
| `REMOTE_RELAY_BROWSER_OFFLINE` | <kbd>0.9.39 で追加</kbd> 連携したブラウザーが 1 つも接続されていない、または指定したブラウザーが接続されていない（[`browser`](#browser)） |
| `REMOTE_RELAY_BROWSER_DISABLED` | <kbd>0.9.39 で追加</kbd> **Agents may use linked browsers**（エージェントが連携したブラウザーを使用できる）がオフ |
| `REMOTE_RELAY_BROWSER_DECLINED` | <kbd>0.9.39 で追加</kbd> ブラウザーのカードであなたが **No**（いいえ）を選んだ |
| `REMOTE_RELAY_BROWSER_AMBIGUOUS` | <kbd>0.9.39 で追加</kbd> 呼び出しを受けられるブラウザーが複数ある。`links` がそれらを挙げ、`browser_link` で 1 つを指定する |
| `REMOTE_RELAY_BROWSER_TIMEOUT` | <kbd>0.9.39 で追加</kbd> ブラウザーが時間内に応答しなかった |
| `NO_TAB`、`TAB_NOT_SHARED`、`DEBUG_MODE_REQUIRED`、… | <kbd>0.9.39 で追加</kbd> ブラウザー拡張機能自身のコード。そのまま渡される |
| `PIPELINE_CONFLICT` | <kbd>0.9.45 で追加</kbd> エージェントが読んだ `version` 以降にパイプラインが変更された。読み直してください（[パイプライン](#pipelines)） |
| `PIPELINE_GRANT_REQUIRED` | <kbd>0.9.45 で追加</kbd> 呼び出しにそのパイプラインの許可が必要で、あなたが許可しなかった。またはペアリングしたリレーからの保存が呼び出しを追加した |
| `PIPELINE_UNUSABLE` | <kbd>0.9.45 で追加</kbd> 保存が、このリレーにないパイプラインのキーを呼び出している（問題 `call_missing`） |
| `RELAY_STORAGE_HOLD` | <kbd>0.9.46 で追加</kbd> 503：リレーが[ストレージ保留](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#storage-hold)中で、新しいもの（`send`、`create_session`、スケジュール、実行、質問、購読）を何も受け付けません。読み取りはできます。`state: resumed` の `storage_hold` を待ってください |
| `TOOL_DISABLED` | <kbd>0.9.46 で追加</kbd> 403：呼び出したセッションの `relay_tool` が、その[ツールの選択](https://github.com/oar-sh/oar/wiki/%E3%82%B3%E3%83%B3%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#tools)でオフになっています |
| `REMOTE_RELAY_INTERNAL` | リレーの内部で問題が起きました |

---

<sub>このページは <a href="https://oar.sh/ja/docs/reference/agent-tools/remote-relay/">oar.sh/ja/docs/reference/agent-tools/remote-relay/</a> のコピーです。ここでの変更は上書きされます。</sub>
