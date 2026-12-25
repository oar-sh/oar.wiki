<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Settings) · [Deutsch](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29) · **日本語** · [简体中文](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**Settings**（設定）は、プロバイダーをオンにし、リレーが動作するときの制限を設定し、リレーをペアリングし、デバイスでの通知方法を選ぶダイアログです。このページは参照用の表で、コントロールごとに 1 行あります。機能の仕組みは、各行のリンク先のページで説明しています。

<a id="opening"></a>

## 開き方

チャットのヘッダーの `︙` メニューを開き、**⚙️ Settings**（設定）を選びます。会話を開いている必要はありません。新規インストールでは、空の画面に **Open Settings**（設定を開く）ボタンがあります。また、準備のできたプロバイダーがない間は **New Chat**（新しいチャット）に **Open Settings → Providers**（設定を開く → プロバイダー）が表示されるため、最初のチャットの前にプロバイダーをオンにできます。

ダイアログには 11 個のタブがあり、順番は **General**（一般）、**Appearance**（外観） <kbd>0.9.26 で追加</kbd>、**Providers**（プロバイダー）、**Tools**（ツール） <kbd>0.9.46 で追加</kbd>、**Relays**（リレー）、**Security**（セキュリティ） <kbd>0.9.27 で追加</kbd>、**Browser link**（ブラウザー連携） <kbd>0.9.39 で追加</kbd>、**Previews**（プレビュー）、**Sharing**（共有） <kbd>0.9.11 で追加</kbd>、**Notifications**（通知）、**Bots**（ボット） <kbd>0.9.42 で追加</kbd> です。<kbd>0.9.42 で追加</kbd> タブの列は、どのウィンドウ幅でも端をフェードさせて横にスクロールするので、狭いウィンドウや大きめの文字サイズでも最後のタブが切れなくなりました。0.9.28 より前は、9 つ目のタブ [**Features**](#features)（機能）がありました。ダイアログは最後に使ったタブで開き、**Providers** は最後に使ったサブタブで開きます。どちらもブラウザーが記憶します。共有された会話の読み取り専用ビューには、Settings はありません。

<kbd>0.9.26 で追加</kbd> Web UI の見た目には専用のタブ [Appearance](#appearance) があり、リレー名と 2 つの再起動の設定は [Relays](#relays) の先頭にあります。0.9.26 より前は、これらはすべて **General** にありました。どの設定も、値と既定値はそのままです。

<a id="stored"></a>

## 設定の保存先

| 保存先 | 意味 |
|---|---|
| **リレー** | リレーのデータベースに保存されます。このリレーに接続するすべてのブラウザーに適用されます。 |
| **このブラウザー** | 使用中のブラウザーに保存されます。ほかのブラウザーやデバイスは、それぞれ独自の値を保持します。 |
| **リレー（デバイスごと）** | リレーに保存されますが、通知を購読したデバイスごとに別々に保存されます。 |

ブラウザーに保存されるコントロールは、**Theme**（テーマ）、**Text scaling**（文字の拡大縮小）、<kbd>0.9.22 で追加</kbd> **Expand thoughts while an agent works**（エージェントの作業中は思考を展開する）、**Tool lines shown while an agent works**（エージェントの作業中に表示するツール行）、**Stream view: thoughts, tool calls and the reply in order**（ストリーム表示：思考、ツール呼び出し、返信を順番に）、**Show Suspend host action**（「ホストをスリープ」アクションを表示）、**Jump to the end when I send a message**（メッセージ送信時に末尾へ移動）、**Messages kept per conversation for switching back**（切り替えて戻るために会話ごとに保持するメッセージ数）の 8 つだけです。最初の 6 つが [Appearance](#appearance) タブを構成し、最後の 2 つは **General** にあります。それ以外はすべてリレーの設定です。

<a id="saving"></a>

## 変更の保存方法

- **General**、**Appearance**、**Relays**、**Sharing**、**Notifications** のスイッチ、スライダー、選択欄、オプションは、変更した時点で保存されます。短いメッセージか、コントロールの下の 1 行で保存を確認できます。
- テキスト欄は、欄から離れたときに保存されます。**General** の **Default CWD for new sessions**（新しいセッションの既定の作業フォルダー）、**Relays** の **Relay name**（リレー名）と **Public address**（公開アドレス）です。
- **Providers** のサブタブでは、テキスト欄と選択欄の保存に、サブタブ自身の **Save …**（… を保存）ボタンが必要です。そこにある有効化のスイッチは、すぐに保存されます。

<a id="general"></a>

## General（一般）

<kbd>0.9.22 で追加</kbd> このタブは、見出し付きのセクションに分かれています：**Reading**（閲覧）、**Turns and tasks**（ターンとタスク）、<kbd>0.9.24 で追加</kbd> **Models**（モデル）、<kbd>0.9.26 で追加</kbd> **This computer**（このコンピューター）、**Updates**（更新）。ほとんどの行には保存先が書かれています。リレーの設定のヘルプ行は「A setting of this relay.」（このリレーの設定です。）で終わり、ブラウザーの設定のヘルプ行は「Saved in this browser.」（このブラウザーに保存されます。）で終わります。

<kbd>0.9.26 で追加</kbd> **Appearance** セクションは、独立したタブ [Appearance](#appearance) になりました。**Relay name**、**After a relay restart, tell interrupted sessions to carry on**（リレーの再起動後、中断されたセッションに続行を指示する）、**Ask after a queued relay restart has waited**（キューに入れたリレー再起動の待機後に確認する）は [Relays](#relays) に移り、**This relay**（このリレー）セクションの残りは見出しが **This computer** になりました。

<a id="general-reading"></a>

### Reading（閲覧）

| コントロール | 種類、保存先 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Jump to the end when I send a message** | スイッチ、このブラウザー | オン | | <kbd>0.9.11 で追加</kbd> メッセージを送ると、会話の末尾に移動します。オフにすると、読んでいる位置にとどまります。上の方を読んでいる間、トランスクリプトが勝手に動くことはありません。[スクロール](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%B3%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%82%92%E8%AA%AD%E3%82%80-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#scrolling)を参照してください。 |
| **Messages kept per conversation for switching back** | スライダー、このブラウザー | 200 件 | 100 ～ 1,000（100 刻み）、その後 *No limit* | <kbd>0.9.12 で追加</kbd> 直近の 8 つの会話それぞれについて、読んでいた位置の周りに保持する読み込み済みメッセージの数です。これにより、[会話に戻ったとき](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%B3%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%82%92%E8%AA%AD%E3%82%80-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#position)に、読み込んでいた古いメッセージとともにその位置に戻ります。*No limit* はすべて保持しますが、その分ページのメモリを使います。 |

<a id="general-turns"></a>

### Turns and tasks（ターンとタスク）

| コントロール | 種類、保存先 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Max turn duration**（ターンの最大時間） | スライダー、リレー | 60 分 | 0 ～ 600 分、5 刻み。0 は *No limit* と表示 | 1 つのターンが実行できる最長時間で、これを超えるとリレーはターンをキューに戻します。[ターンとキュー](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%AD%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#stuck)を参照してください。 |
| **Background task timeout**（バックグラウンドタスクのタイムアウト） | スライダー、リレー | 4 時間 | 0 ～ 600 分、5 刻み。0 は *No limit* と表示 | 返信の後、[バックグラウンドの作業](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#timeout)だけでセッションを動かし続けられる時間です。この時間が過ぎると、タスクは停止されます。[ターンとキュー](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%AD%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#stuck)を参照してください。 |
| **Mark a background task as quiet after**（バックグラウンドタスクを無出力と見なすまでの時間） | スライダー、リレー | 10 分 | 1 ～ 120 分、1 刻み | <kbd>0.9.12 で追加</kbd> 実行中のシェルコマンドやモニターがこの時間何も書き込まないと、その行とコンソールに琥珀色の `no output for N min` が表示されます。[無出力のタスク](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#quiet)を参照してください。 |
| **Stop idle session workers after**（アイドル状態のセッションのワーカーを停止するまでの時間） | スライダー、リレー | Never（しない） | 1 ～ 24 時間、1 時間刻み。24 時間の次の 1 段階が *Never* | <kbd>0.9.48 で追加</kbd> この時間アイドル状態だったセッションのワーカーを停止し、メモリーを空けます。セッションは残り、次のメッセージで起動します。🧠 の設定で **Keep awake**（起こしたままにする）がオンのセッションと、ほかのセッションを見守っているセッションやリレーの予約を受け取るセッションは、停止されません。[アイドル状態のワーカーの停止](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#idle-stop)を参照してください。 |
| **Keep sub-agent tool output**（サブエージェントのツール出力を保持） | 選択欄、リレー | 90 days（90 日） | 7 days（7 日）、14 days（14 日）、30 days（30 日）、90 days、Always（無期限） | この日数が過ぎると、リレーは終了した[サブエージェント](https://github.com/oar-sh/oar/wiki/%E3%82%B5%E3%83%96%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#retention)の記録からツールの入力と結果を削除します（1 日 1 回）。思考、返信、メモ、各呼び出しの 1 行の要約は残ります。 |

<a id="general-models"></a>

### Models（モデル） <kbd>0.9.24 で追加</kbd>

| コントロール | 種類、保存先 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Check for new models**（新しいモデルを確認） | スイッチ、リレー | オン | | リレーが、オンになっている各プロバイダーに、自分からモデルリストを問い合わせます。[新しいモデルの確認](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#model-refresh)を参照してください。 |
| **How often**（頻度） | 選択欄、リレー | Every 24 h | Every 6 h、Every 12 h、Every 24 h、Every 3 days、Every 7 days | プロバイダーのリストが変わらないまま、どれだけの時間が過ぎたらリレーがもう一度問い合わせるかです。スイッチがオフの間は無効です。 |
| **Check …**（… を確認） | オンになっているプロバイダーごとに 1 つのチェックボックス、リレー | オン | | チェックを外すと、そのプロバイダーを確認から外します。それぞれの横には、`Last checked 3 h ago` のような `Last checked …`、`Last check failed …: <error>`、`Not checked yet`、またはキーや CLI のないプロバイダーでは `Not set up` が表示されます。そのようなプロバイダーは、それらが揃うまで確認されません。 |

新しいモデルを最初からオンにするかどうかは、プロバイダーごとに [**Select Models**](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#new-models)（モデルを選択）で設定します。

<a id="general-projects"></a>

### Projects（プロジェクト） <kbd>0.9.46 で追加</kbd>

<a href="https://oar.sh/assets/shots/settings-projects.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-projects.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-projects.light.png?v=0.9.46" alt="OAR の設定の General タブの Projects：New milestones が Top、New slices が Bottom で、その下に新しいマイルストーンやスライスが入る位置についての説明文があります"></picture></a>

| コントロール | 種類、保存先 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **New milestones**（新しいマイルストーン） | 選択、リレー | Bottom（末尾） | Bottom、Top（先頭） | 位置を指定せずに追加したマイルストーンが、プロジェクトの一覧のどこに入るか。プロジェクトのページから、エージェントから、パイプラインからの追加が対象です。 |
| **New slices**（新しいスライス） | 選択、リレー | Bottom | Bottom、Top | マイルストーン内の新しいスライスについて同じことを決めます。 |

エージェントが指定した位置（`after`）は常に優先されます。別のマイルストーンへ移したスライスはやはり最後に入り、インポートは読み込んだ順番を保ちます。現在のマイルストーンと、エージェントに渡される次のスライスは一覧の順番に従うので、Top では新しいマイルストーンが現在のマイルストーンになります。別のリレーが保持するプロジェクトでは、そのリレーの設定が使われます。[ページでプロジェクトを変更する](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#edit)を参照してください。

<a id="general-computer"></a>

### This computer（このコンピューター）

| コントロール | 種類、保存先 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Default CWD for new sessions** | テキスト、リレー | 空（リレーのワークスペースのルート） | リレーのマシン上のフォルダーのパス | フォルダーを選ばなかったときに、新しいセッションが開始する作業フォルダーです。[会話を始める](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。 |
| **Autostart (Windows)**（自動起動、Windows） | 3 つの選択肢、リレー | オフ | Off（オフ）；At sign-in — visible terminal after you log on；At system startup — headless, no logon needed | リレーを自動で起動します。リレーが Windows で動作しているときだけ表示されます（ラジオボタンのグループで、ほかのシステムでは非表示です）。*At system startup*（起動時）への切り替え、またはそこからの切り替えでは、PC 本体で管理者の確認が 1 回求められます。確認を拒否した場合は何も変わりません。<kbd>0.9.15 で追加</kbd> ルールは [`oar autostart`](https://github.com/oar-sh/oar/wiki/oar-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#autostart) と同じです。OAR が作っていないエントリ（手で編集した起動タスクやランチャー、ほかの人が作ったタスク、手作りのスタートアップのエントリ）は決して削除も置き換えもされず、それが妨げになる切り替えは理由とともに拒否されます。`oar autostart <mode> --replace` は、コピーを残したうえでそれを置き換えます。[自動起動](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E8%87%AA%E5%8B%95%E3%81%A7%E8%B5%B7%E5%8B%95%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#windows)を参照してください。 |
| **Windows helper (koffi)**（Windows ヘルパー、koffi） | ステータス行 | | | <kbd>0.9.24 で追加</kbd> Windows のみです。リレーの[ロックのチェック](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#lock)がオンデマンドでダウンロードする koffi の状態を表示し、インストールに失敗した後は **Retry**（再試行）が表示されます。[エージェント SDK の行](#agent-sdk-rows)を参照してください。 |

<a id="general-updates"></a>

### Updates（更新）

| コントロール | 種類、保存先 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Check for updates automatically**（自動で更新を確認） | スイッチ、リレー | オフ | | オンにすると、リレーは 1 日に約 2 回、最新バージョンを [oar.sh に問い合わせます](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#check)。オフの場合、OAR は何も送信しません。リレーの環境に `OAR_NO_UPDATE_CHECK` が設定されていると、ロックされます。 |
| **Check for updates**（更新を確認） | ボタン | | | スイッチの状態にかかわらず、今すぐ確認します。隣の行に、最後に確認した日時が表示されます。`OAR_NO_UPDATE_CHECK` が設定されていると無効になります。 |
| **Update**（更新） | ボタン | | | 新しいバージョンが見つかると、**release notes**（リリースノート）のリンクとともに表示されます。npm でインストールし、実行中のターンがなくなったらリレーを再起動します（[OAR の更新](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#web)）。グローバルな npm インストールでのみ表示されます。git チェックアウトでは、代わりにプルして再起動するよう促すヒントが表示されます。 |
| **Dismiss**（閉じる） | ボタン | | | より新しいバージョンが出るまで、見つかったバージョンを非表示にします。重大な更新では表示されません。 |
| **Cancel update**（更新を取り消す） | ボタン | | | 更新のインストール中に表示され、インストールを止めます。下に **Update log**（更新ログ）を展開できます。 |

更新後は、`Updated to <version>.` という行、または更新が適用されなかったことを示す行が表示されます。**Dismiss** で消せます。更新ボタンに対応するターミナルのコマンドは [`oar update`](https://github.com/oar-sh/oar/wiki/oar-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#update) です。

自動コンパクト化ウィンドウはここにはありません。これは会話ごとの設定です。[コンパクト化](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%91%E3%82%AF%E3%83%88%E5%8C%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#window)を参照してください。

<a id="appearance"></a>

## Appearance（外観） <kbd>0.9.26 で追加</kbd>

このデバイスでの Web UI の見た目と、実行中のターンの表示方法です。タブの冒頭には *These settings are kept in this browser; other devices keep their own.*（これらの設定はこのブラウザーに保存されます。ほかのデバイスはそれぞれ独自の値を保持します。）という行があります。

<a href="https://oar.sh/assets/shots/settings-appearance.ja.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-appearance.ja.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-appearance.ja.light.png?v=0.9.46" alt="OAR の設定の Appearance タブ。Theme は Dark、Text scaling は 100%、Expand thoughts while an agent works はオン、Tool lines shown while an agent works は 50 行、Stream view はオフ、Show Suspend host action はオン"></picture></a>

| コントロール | 種類 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Theme** | 選択欄 | Dark（ダーク） | Dark、Light（ライト） | Web UI の色です（[外観](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A6%B3%E3%81%A8%E3%82%AD%E3%83%BC%E3%83%9C%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#theme)）。インストールしたアプリのアイコンとツールバーの色も設定します。 |
| **Text scaling** | 選択欄 | 100% | 50% ～ 150%、10% 刻み | <kbd>0.9.21 で追加</kbd> [インターフェース全体をズームします](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A6%B3%E3%81%A8%E3%82%AD%E3%83%BC%E3%83%9C%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#text-size)。文字、ボタン、余白、メニュー、ダイアログが対象です。Ctrl（または Cmd）を押しながらマウスホイールを回すか、2 本指でピンチしても、同じ 50% ～ 150% の範囲で変更できます。その場合、選択欄には中間の値が表示されます。 |
| **Expand thoughts while an agent works** | スイッチ | オン | | <kbd>0.9.22 で追加</kbd> ライブのターン、サブエージェントのバブル、サブエージェントビューアーで、思考を開いた状態で表示します。オフにすると、折りたたまれた状態で始まります。手動で折りたたんだり開いたりした思考は、そのまま保たれます。**🧠** ダイアログにも、同じ選択が **💭 Thoughts**（思考）としてあります。[エージェントの作業中の思考](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A1%8C%E4%B8%AD-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#thoughts)を参照してください。 |
| **Tool lines shown while an agent works** | スライダー | 50 行 | 10 ～ 500 行（10 刻み）、その後 *No limit*（上限なし） | <kbd>0.9.22 で追加</kbd> エージェントごとの設定です。メインエージェントと各サブエージェントが、ライブのバブルにそれぞれこの数だけ最新のツール行を保ちます。リレーは、エージェントごとに最大 500 行を保持します。[ツール行](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A1%8C%E4%B8%AD-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#tool-lines)を参照してください。 |
| **Stream view: thoughts, tool calls and the reply in order** | スイッチ | オフ | | <kbd>0.9.22 で追加</kbd> ターンの思考とツール呼び出しを、起きた順に 1 つのリストとして表示し、返信を最後に置きます。0.9.22 より前に記録されたターンは、グループにまとめたレイアウトのままです。**🧠** ダイアログにも、同じ選択が **🧵 Stream view**（ストリーム表示）としてあります。[ストリーム表示](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A1%8C%E4%B8%AD-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#stream-view)を参照してください。 |
| **Show Suspend host action** | スイッチ | オン | | `︙` メニューの **💤 Suspend host**（ホストをスリープ）を表示または非表示にします（[ホストのスリープ](https://github.com/oar-sh/oar/wiki/%E3%83%9B%E3%82%B9%E3%83%88%E3%81%AE%E3%82%B9%E3%83%AA%E3%83%BC%E3%83%97-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#entry)を参照）。この項目は、リレーが何で動いていても既定で表示され、自動で隠されることはありません。この操作はリレーが Windows で動作しているときだけ機能し、ほかのシステムではウィンドウに「Host suspend is only available when the relay runs on Windows.」（ホストのスリープはリレーが Windows で動作しているときだけ使えます。）と表示され、ボタンは **Close**（閉じる）だけです。そのようなリレーでは、このスイッチをオフにしてください。 |

<a id="providers"></a>

## Providers（プロバイダー）

プロバイダーごとに 1 つのサブタブがあり、順番は **Copilot**、**OpenAI**、**Claude**、**Claude API** <kbd>0.9.18 で追加</kbd>、**Claude Cloud**、**Grok**、**Cursor**、**DeepSeek** <kbd>0.9.17 で追加</kbd> です。各プロバイダーのページで、そのコントロールを詳しく説明しています。オンにする方法は[プロバイダー](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%83%90%E3%82%A4%E3%83%80%E3%83%BC%E3%81%AE%E6%A6%82%E8%A6%81-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#switching-on)で説明しています。

これらのサブタブのコントロールは、すべてリレーに保存されます。

<a id="agent-sdk-rows"></a>

### エージェント SDK の行 <kbd>0.9.24 で追加</kbd>

**Claude**、**Claude API**、**DeepSeek** のサブタブには **Claude Agent SDK** の行が、**Cursor** のサブタブには **Cursor SDK** の行があります。これらの行は、リレーがそのプロバイダーのためにダウンロードする SDK を表示します。[エージェント SDK](https://github.com/oar-sh/oar/wiki/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#agent-sdks)を参照してください。Claude の 3 つの行は、同じ 1 つの SDK を表示します。

| 状態 | ボタン | 補足 |
|---|---|---|
| **Not installed**（未インストール） | **Install**（インストール） | プロバイダーを設定したときや、その最初のチャットのときにも、リレーがインストールします |
| **Installing…**（インストール中…） | **Cancel**（キャンセル） | 同じ SDK フォルダーで別のリレーや `oar sdk install` がインストールしている場合は **Installing by another OAR process (pid …)…**（別の OAR プロセスがインストール中、pid …） |
| **Installed**（インストール済み） | **Reinstall**（再インストール） | |
| **Install failed**（インストールに失敗しました） | **Retry** | エラーと、ネットワークの障害の後は `Next automatic retry at <time>.` |
| **Not available on this platform**（このプラットフォームでは利用できません） | なし | リレーのホスト向けのベンダーのビルドがありません。再試行は行われません |

状態の後に、この行には、このリリースが固定しているバージョンとインストール済みのバージョンが表示されます。例：`Installed · pinned 1.3.1 · installed 1.3.1`。その下に、npm の出力を含む **Install log**（インストールログ）を展開できます。<kbd>0.9.27 で追加</kbd> **Reinstall** が失敗すると、行の下に `Reinstall failed: <reason>. <folder> stays in use.` と表示され、行は **Installed** のままで、インストールログが開きます。**General** の下にある **Windows helper (koffi)** の行も同じように動作しますが、**Reinstall** はありません。

<a id="copilot"></a>

### Copilot

| コントロール | 種類 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Enable GitHub Copilot**（GitHub Copilot を有効にする） <kbd>0.9.30 で追加</kbd> | スイッチ | オン。新しいリレーでは、初回起動時に Copilot CLI がインストールされていて一度実行されていればオン | | **New Chat**、モデル一覧、**Check Usage** に Copilot を表示します。オフの間、Copilot のチャットは履歴を保ちますが、メッセージを受け付けません。[Copilot のオンとオフ](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#switch)を参照してください。 |
| **GitHub Copilot CLI** | ボタン付きのステータス行 | | **Install**、**Update**、**Cancel**、**Dismiss** | CLI が[見つかったか](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#finding)どうか、そのバージョン、場所を表示します。<kbd>0.9.28 で追加</kbd> CLI がなければ **Install**、あれば **Update** が表示され、どちらもコマンドを示す確認の後に実行されます。出力は **Install log** として展開できます。[Settings から CLI をインストール、更新する](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#install)を参照してください。 |

0.9.28 より前は、このサブタブに **Copilot engine**（Copilot エンジン）と **Save Copilot settings**（Copilot の設定を保存）もありました。現在の Copilot は 1 種類のワーカーだけで動きます。[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#removed) を参照してください。

<a id="openai"></a>

### OpenAI

| コントロール | 種類 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| *Needs the GitHub Copilot CLI*（GitHub Copilot CLI が必要です） <kbd>0.9.30 で追加</kbd> | **Install** 付きのステータス行 | | Copilot CLI がない間に表示 | OpenAI のチャットは Copilot CLI のワーカーで動くため、CLI が必要です。ただし Copilot へのログインも Copilot のスイッチも必要ありません。**Install** は [Copilot サブタブ](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#install)と同じように動作します。 |
| **OpenAI API key**（OpenAI API キー） | パスワード欄 | 空 | | 自分のキーです。保存済みのキーをそのまま使うには、空のままにします。 |
| **Enable OpenAI API key for New Chat model selection**（新しいチャットのモデル選択で OpenAI API キーを有効にする） | スイッチ | 最初の保存後にオン | キーを保存するまで利用不可 | [**New Chat**](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#provider) に OpenAI と [OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#image) を表示します。 |
| **Base URL**（ベース URL） | テキスト | `https://api.openai.com/v1` | 任意 | [別の](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#base-url) OpenAI 互換エンドポイントです。 |
| **Save OpenAI settings**（OpenAI の設定を保存） | ボタン | | | 入力欄を保存し、エンドポイントのモデルリストを読み込みます。 |
| キーの状態 <kbd>0.9.46 で追加</kbd> | ステータス行 | | | キーが使えるかどうか。キーで呼び出しが行われるまでは *saved, not tested yet*（保存済み、未テスト）で、その後は最後の実際の呼び出し（モデル一覧、画像のターン、パイプラインの音声ステップ）の結果を、失敗した場合は OpenAI のエラーとともに示します。キーの一部が表示されることはありません。新しいキーやベース URL は再び未テストになります。 |
| **Remove saved key**（保存したキーを削除） | ボタン | | | 確認の後、キーを削除して OpenAI をオフにします。OpenAI の会話にメッセージがある間は拒否されます。<kbd>0.9.24 で追加</kbd> どのモデルがオンだったかは、後で追加するキーのために保持されます。 |
| **Daily image cap (USD)**（1 日の画像の上限、USD） <kbd>0.9.25 で追加</kbd> | 数値 | 5 | 0、または <kbd>0.9.46 で追加</kbd> 0.01 ～ 10,000、小数点以下 2 桁まで。0 は上限なし | このリレーで画像のターンに 1 日あたりかけられる金額です。日はリレーの時刻で区切り、推定分も含みます。今日の支出がこの額に達すると、新しい画像のターンは拒否されます。[1 日の上限](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#daily-cap)を参照してください。 |
| **Save cap**（上限を保存） <kbd>0.9.25 で追加</kbd> | ボタン | | | 上限を保存します。`Daily image cap saved: USD 5.00.` と表示され、0 の場合は `Daily image cap off: image turns are not stopped by spend.` と表示されます。 |
| 今日の支出 <kbd>0.9.25 で追加</kbd> | ステータス行 | | | 今日の支出と上限、今月の支出です。例：`Today USD 1.20 of 5.00 · this month USD 7.80`。80% から琥珀色に、上限で赤になります。 |
| **Allow past the cap for today**（今日は上限を超えて許可） <kbd>0.9.25 で追加</kbd> | ボタン | | 上限があり、今日を許可していないときに表示。上限に達した後は **Allow for today**（今日は許可） | リレーの時刻で深夜 0 時まで、上限を超えて画像のターンを実行できるようにします。 |
| **Stop allowing**（許可をやめる） <kbd>0.9.25 で追加</kbd> | ボタン | | 今日を許可している間、これだけが表示 | 画像のターンが再び上限で止まるようになります。今日を許可している間は、上限を超えても支出の行は琥珀色のままです。 |
| **Daily audio cap (USD)**（1 日の音声の上限、USD） <kbd>0.9.46 で追加</kbd> | 数値と **Save cap** | 2 | 0、または 0.01 ～ 10,000、小数点以下 2 桁まで。0 は上限なし | パイプラインの[音声ステップ](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#audio)がこのリレーで 1 日に使ってよい費用です。リレーの時刻で数え、見積もりも含みます。超えると、深夜 0 時まで、または今日の分をさらに許可するまで、音声ステップは失敗します。画像の上限と同じく、専用の *Today USD x of y* の行と **Allow past the cap for today** があります。 |
| **Image presets**（画像のプリセット） <kbd>0.9.25 で追加</kbd> | リスト | 5 つの組み込みプリセット | 自分のものは 30 個まで | 画像チャットとエージェントが指定できる[プリセット](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#image-presets)です。自分のプリセットには **Delete**（削除）があります。自分のプリセットは、画像チャットの ⚙ の設定で **Save as preset…**（プリセットとして保存…）を使って保存します。 |

0.9.43 より前は、このサブタブに既定のモデルを設定する **OpenAI model ID**（OpenAI モデル ID）もありました。<kbd>0.9.43 で追加</kbd> 既定のモデルを持つプロバイダーはありません。チャットは、指定した[モデル](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#sources)で始まります。

[OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#setup) を参照してください。

<a id="claude"></a>

### Claude

| コントロール | 種類 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Claude Code CLI** | ステータス行 | | | CLI の状態を表示します。状態に応じて **Install**、**Update**、**Switch to native installer**（ネイティブインストーラーに切り替え）、**Cancel**、**Dismiss** のボタンが表示され、**Install log** を展開できます。 |
| **Claude Agent SDK** | ステータス行 | | | <kbd>0.9.24 で追加</kbd> Claude のチャットが動作する SDK です。[エージェント SDK の行](#agent-sdk-rows)を参照してください。 |
| **Relogin**（再ログイン） | ボタン | | | ブラウザーから Claude アカウントへの[サインイン](https://github.com/oar-sh/oar/wiki/Claude-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#relogin)を開始します。サインインページを開き、**Paste the code from claude.ai**（claude.ai のコードを貼り付け）欄にコードを貼り付けて、**Submit code**（コードを送信）を押します。**Copy link**（リンクをコピー）と **Cancel** も同じ場所にあります。 |
| **Logout**（ログアウト） | ボタン | | | 確認の後、リレーのホストを Claude から[サインアウト](https://github.com/oar-sh/oar/wiki/Claude-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#logout)させます。 |
| **Enable Claude for New Chat model selection**（新しいチャットのモデル選択で Claude を有効にする） | スイッチ | オフ | | **New Chat** に Claude を表示します。すぐに適用されます。 |
| **Commit attribution**（コミットの帰属表示） | 選択欄 | OAR | OAR — Co-authored-by: Open Agent Relay (model)；Vanilla — Claude Code's own attribution；Off — no attribution | Claude が作る[コミットとプルリクエスト](https://github.com/oar-sh/oar/wiki/Claude-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#attribution)に、作成者についてどう記載するかを選びます。 |
| **Claude background command limit**（Claude のバックグラウンドコマンド上限） <kbd>0.9.12 で追加</kbd> | スライダー | 2 時間 | 30 分 ～ 8 時間、30 分刻み | Claude がコマンドに独自のタイムアウトを指定しないとき、Claude がバックグラウンドで実行するコマンドを Claude Code が止めるまでの時間です。<kbd>0.9.17 で追加</kbd> 同じく Claude Code で動く DeepSeek チャットにも適用され、<kbd>0.9.18 で追加</kbd> Claude API チャットにも適用されます。[バックグラウンドコマンドの上限](https://github.com/oar-sh/oar/wiki/Claude-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#background-limit)を参照してください。 |
| **Save Claude settings**（Claude の設定を保存） | ボタン | | | 帰属表示とバックグラウンドコマンドの上限を保存します。 |

0.9.43 より前は、このサブタブに **Claude model ID**（Claude モデル ID）もありました。

[Claude](https://github.com/oar-sh/oar/wiki/Claude-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#setup) とその [CLI の行](https://github.com/oar-sh/oar/wiki/Claude-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#cli)を参照してください。

<a id="claude-api"></a>

### Claude API <kbd>0.9.18 で追加</kbd>

| コントロール | 種類 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Claude Agent SDK** | ステータス行 | | | <kbd>0.9.24 で追加</kbd> Claude API のチャットが動作する SDK で、**Claude** サブタブのものと同じです。[エージェント SDK の行](#agent-sdk-rows)を参照してください。 |
| **Enable Claude API for New Chat and the billing switch**（新しいチャットと課金の切り替えで Claude API を有効にする） | スイッチ | 最初の保存後にオン | キーを保存するまで利用不可 | [**New Chat**](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#provider) に Claude API を表示し、Claude のチャットに[課金の切り替え](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#switch-billing)を表示します。すぐに適用されます。 |
| **Claude API** の下のキー入力欄（*Claude Console API key…*） | パスワード欄 | 空 | | 自分のキーです。リレーに保存され、ブラウザーには送られません。キーを保存すると、入力欄には *Saved API key (enter to replace)*（保存済みの API キー、入力すると置き換え）と表示されます。保存済みのキーをそのまま使うには、空のままにします。 |
| **Monthly cap in US dollars (optional)**（米ドルでの月間上限、任意） | 数値 | 空：*No cap*（上限なし） | 0.01 ～ 1,000,000 | 今月の推定支出が上限に達すると、そのキーでの新しいターンを拒否します。[月間上限](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#monthly-cap)を参照してください。 |
| **Save Claude API settings**（Claude API の設定を保存） | ボタン | | | 入力欄を保存します。新しいキーの場合は、そのキーで使えるモデルを読み込みます。 |
| **Refresh models**（モデルを再読み込み） | ボタン | | | キーで使えるモデルを Anthropic にもう一度問い合わせます。 |
| **Remove saved key** | ボタン | | | 確認の後、キーを削除して Claude API をオフにします。Claude API の会話にメッセージかキューに入ったメッセージがある間は拒否されます。<kbd>0.9.24 で追加</kbd> どのモデルがオンだったかは、後で追加するキーのために保持されます。 |
| **Claude tab**（Claude タブ） | ボタン | | | **Claude** サブタブを開きます。コミットの帰属表示、バックグラウンドコマンドの上限、reasoning effort のレベル、圧縮ウィンドウは Claude と共有され、そちらで設定します。 |

0.9.43 より前は、このサブタブに **Default model**（既定のモデル）もありました。

[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#api-key) を参照してください。

<a id="claude-cloud"></a>

### Claude Cloud

| コントロール | 種類 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Enable Claude Cloud for New Chat**（新しいチャットで Claude Cloud を有効にする） | スイッチ | オフ | ホストに Claude のサインイン情報がない間は拒否 | **New Chat** に Claude Cloud を表示し、[**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#claude-cloud)（使用状況の確認）でアカウントのライブの数値をオンにします。 |
| **Claude login**（Claude のサインイン） | ボタン | | | サインインを変更できる **Claude** サブタブに移動します。設定が読み込まれると、アカウントの行とともに表示されます。 |
| **Cloud environment**（クラウド環境） | 選択欄 | アカウントの最初のアクティブな環境（Claude Cloud をオンにしたときに保存） | アカウントの環境（名前と ID で表示） | 新しいクラウドセッションが[動作する](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#start)環境です。 |
| **Save Claude Cloud settings**（Claude Cloud の設定を保存） | ボタン | | | 環境を保存します。 |
| **Open claude.ai/code**（claude.ai/code を開く） | リンク | | | 新しいタブで claude.ai/code を開きます。 |

0.9.43 より前は、このサブタブに **Default model**（既定のモデル）もありました。

[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#setup) を参照してください。

<a id="grok"></a>

### Grok

| コントロール | 種類 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Grok CLI** | ステータス行 | | | CLI の状態を表示し、状態に応じて **Install**、**Update**、**Switch to native installer**、**Cancel**、**Dismiss** が表示されます。 |
| **Sign in**（サインイン） | ボタン | | | リレーのホストで[デバイスコードによるサインイン](https://github.com/oar-sh/oar/wiki/Grok-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#login)を開始します。この欄に、リンク、**Copy link**、確認するコード、**Cancel** が表示されます。 |
| **Sign out**（サインアウト） | ボタン | | | 確認の後、リレーのホストを Grok から[サインアウト](https://github.com/oar-sh/oar/wiki/Grok-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#logout)させます。 |
| **xAI API key**（xAI API キー） | パスワード欄 | 空 | 空白を含まない 8～512 文字の印字可能な ASCII 文字 | <kbd>0.9.41 で追加</kbd> Grok のチャット用の [xAI API キー](https://github.com/oar-sh/oar/wiki/Grok-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#api-key)で、`XAI_API_KEY` や `grok login` より先に使われます。**Save key**（キーを保存）で保存し、キーが保存されると表示される **Remove saved key**（保存したキーを削除）は、先に確認します。キーはリレーに残り、再表示されることはありません。欄の下の行には、キーが保存されているかと、どの認証情報が使われているかが表示されます。別のキーを保存するか削除すると、実行中の Grok のチャットは次のメッセージで再起動します。 |
| **Enable Grok for New Chat model selection**（新しいチャットのモデル選択で Grok を有効にする） | スイッチ | オフ | | **New Chat** に Grok を表示します。すぐに適用されます。 |
| **Monthly allowance (USD)**（月間の枠、USD） | 数値 | 空 | 0 以上、セント単位 | 月間予算で、[**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#grok) の推定残量メーターに使われます。 |
| **Billing resets on day of month**（課金のリセット日、毎月） | 数値 | 1 | 1 ～ 31 | 課金サイクルが始まる日です。 |
| **Save allowances**（枠を保存） | ボタン | | | 両方の欄を保存します。 |
| **Reset tracked spend**（記録した支出をリセット） | ボタン | | | 確認の後、そのサイクルで数えた支出をクリアします。プランやアカウントを変更した後に使います。 |

0.9.43 より前は、このサブタブに **Grok model ID**（Grok モデル ID）と **Save Grok settings**（Grok の設定を保存）もありました。

[Grok](https://github.com/oar-sh/oar/wiki/Grok-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#setup) とその[枠](https://github.com/oar-sh/oar/wiki/Grok-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#allowance)を参照してください。

<a id="cursor"></a>

### Cursor

| コントロール | 種類 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Cursor SDK** | ステータス行 | | | <kbd>0.9.24 で追加</kbd> Cursor のチャットが動作する SDK です。[エージェント SDK の行](#agent-sdk-rows)を参照してください。 |
| **Cursor API key**（Cursor API キー） | パスワード欄 | 空 | | 自分のキーです。リレーに保存され、ブラウザーには送られません。保存済みのキーをそのまま使うには、空のままにします。 |
| **Enable Cursor for New Chat model selection**（新しいチャットのモデル選択で Cursor を有効にする） | スイッチ | 最初の保存後にオン | キーを保存するまで利用不可 | **New Chat** に Cursor を表示します。 |
| **Save Cursor settings**（Cursor の設定を保存） | ボタン | | | キーを保存し、そのキーで使えるモデルを読み込みます。 |
| **Remove saved key** | ボタン | | | 確認の後、キーを削除して Cursor をオフにします。Cursor の会話にメッセージがある間は拒否されます。<kbd>0.9.24 で追加</kbd> どのモデルがオンだったかは、後で追加するキーのために保持されます。 |
| **Cursor Models pool (USD)**（Cursor Models プール、USD） | 数値 | 空 | 0 以上、セント単位 | Cursor Models プールの月間の枠です。 |
| **Other Models pool (USD)**（Other Models プール、USD） | 数値 | 空 | 0 以上、セント単位 | Other Models プールの月間の枠です。 |
| **Billing resets on day of month** | 数値 | 1 | 1 ～ 31 | 課金サイクルが始まる日です。 |
| **Save allowances** | ボタン | | | 3 つの欄を保存します。 |
| **Reset tracked spend** | ボタン | | | 確認の後、記録の基準をリセットします。プランやアカウントを変更した後に使います。 |
| **Dashboard session token (live plan bars)**（ダッシュボードのセッショントークン、ライブのプランバー） | パスワード欄 | 空、またはホストで見つかった値 | | `WorkosCursorSessionToken` Cookie の値です。[**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#cursor) のライブの *Included in plan*（プランに含まれる）バーを利用できるようにします。 |
| **Save token**（トークンを保存） / **Remove**（削除） | ボタン | | | トークンを保存するか、確認の後に削除します。 |

0.9.43 より前は、このサブタブに **Cursor model ID**（Cursor モデル ID）もありました。

[Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#setup) とその[使用状況](https://github.com/oar-sh/oar/wiki/Cursor-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#usage)を参照してください。

<a id="deepseek"></a>

### DeepSeek <kbd>0.9.17 で追加</kbd>

| コントロール | 種類 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Claude Agent SDK** | ステータス行 | | | <kbd>0.9.24 で追加</kbd> DeepSeek のチャットが動作する SDK で、**Claude** サブタブのものと同じです。[エージェント SDK の行](#agent-sdk-rows)を参照してください。 |
| **Enable DeepSeek for New Chat model selection**（新しいチャットのモデル選択で DeepSeek を有効にする） | スイッチ | 最初の保存後にオン | キーを保存するまで利用不可 | [**New Chat**](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#provider) に DeepSeek を表示します。すぐに適用されます。 |
| **DeepSeek** の下のキー入力欄（*DeepSeek API key…*） | パスワード欄 | 空 | | 自分のキーです。リレーに保存され、ブラウザーには送られません。キーを保存すると、入力欄には *Saved API key (enter to replace)* と表示されます。そのキーをそのまま使うには、空のままにします。[API キー](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#api-key)を参照してください。 |
| **Commit attribution** | 選択欄 | OAR | *OAR: Co-authored-by: Open Agent Relay (DeepSeek …)*；*Off: no attribution*（オフ：帰属表示なし） | DeepSeek チャットで作られたコミットに、作成者についてどう記載するかを選びます。 |
| **Monthly budget (optional)**（月間予算、任意） | 数値 | 空 | 0 以上、セント単位。予算なしにするには空または 0 | [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#deepseek) のカードが、今暦月（UTC）の推定支出を測る基準となる予算です。[月間予算](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#monthly-budget)を参照してください。 |
| **Budget currency**（予算の通貨） | 選択欄 | 新しい予算では USD ($) | USD ($)；CNY (¥)；The balance's currency (may change)（残高の通貨、変わる場合があります） | 月間予算の通貨です。 |
| **Starting balance (optional)**（初期残高、任意） | 数値 | 空 | 0 以上、セント単位。リレーが確認した最後のチャージ後の残高から測るには空または 0 | カードの残高バーが基準とする金額で、残高の通貨で指定します（例：最初のチャージ額）。保存すると残高を読み込みます。その後チャージすると置き換えられ、金額を入力し直すまで使われていないことがタブに表示されます。[初期残高](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#starting-balance)を参照してください。 |
| **Advanced → Base URL**（詳細設定 → ベース URL） | URL | 空：`https://api.deepseek.com` | `https://`、またはこのマシン上でのみ `http://`。ユーザー名、パスワード、クエリ、フラグメントは不可 | DeepSeek の API の別のアドレスです（例：プロキシ）。キーはそこにだけ送られ、ほかには送られません。 |
| **Save DeepSeek settings**（DeepSeek の設定を保存） | ボタン | | | 入力欄を保存します。新しいキーまたはベース URL の場合は、DeepSeek が一覧にするモデルを読み込みます。 |
| **Remove saved key** | ボタン | | | 確認の後、キーを削除して DeepSeek をオフにします。DeepSeek の会話にメッセージかキューに入ったメッセージがある間は拒否されます。<kbd>0.9.24 で追加</kbd> どのモデルがオンだったかは、後で追加するキーのために保持されます。 |
| **Import usage export**（使用状況のエクスポートを取り込む） | **Amount file**（金額ファイル）と **Cost file**（コストファイル）の 2 つのファイル欄、およびボタン | | DeepSeek の使用状況エクスポートの 2 つの CSV ファイル | ファイルが対象とする日について、DeepSeek 自身の数値を使用状況カードに取り込みます。下の行に、取り込んだ内容が表示されます。[使用状況のエクスポートを取り込む](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#import-usage-export)を参照してください。 |

0.9.43 より前は、このサブタブに **Default model**（既定のモデル）もありました。

[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) を参照してください。

<a id="tools"></a>

## Tools（ツール） <kbd>0.9.46 で追加</kbd>

新しいセッションが受け取るツールを決めます。OAR 自身のツール（`relay_tool` と `preview`）と、CLI の組み込みツールの種類です。組み込みツールは **Shell**、**Edit files**（ファイルの編集）、**Read files**（ファイルの読み取り）、**Web**、**Sub-agents**（サブエージェント）、**Skills**（スキル）です。表にはツールごとの行と、**Global**（グローバル）および設定済みの各プロバイダー（Claude、Claude API、DeepSeek、Copilot、Cursor、Grok）の列があります。プロバイダーのセルは **On**（オン）、**Off**（オフ）、**Global**（グローバルの列に従う）のいずれかで、そのプロバイダーの組み込みツールを切り替えられない場合は **—** です。Claude Cloud と OpenAI Image のセッションには OAR のツールがないので、ツールの選択もありません。リレーに保存されます。

<a href="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-tools.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46" alt="OAR の設定の Tools タブ：行が relay_tool、preview、Shell、Edit files、Read files、Web、Sub-agents、Skills、列が Global、Claude、Claude API、DeepSeek、Copilot、Cursor、Grok の表。DeepSeek は Shell が Off、Grok は組み込みツールに、Cursor は Skills にダッシュが表示され、各プロバイダーの下に Apply ボタン、いちばん下に Set all sessions to default があります"></picture></a>

- **変更は新しいセッションに適用されます。** セッションは作成時のツールを保ちます。**Set all sessions to default**（すべてのセッションを既定値にする）と **Apply to <provider> sessions**（<provider> のセッションに適用）は、変わる数を示す確認の後で、開いているセッションにこの既定値を適用します。実行中のターンは、終わるまでそのツールを保ちます。
- [Providers](#providers) の各プロバイダーのサブタブには、新しいセッションが何を受け取るかが表示されます。例：*Tools for new sessions: built-in tools on*。
- 1 つのセッションのツールは、その 🧠 モーダルの **🧰 Tools** タブで切り替えます。[コンテキストウィンドウ](https://github.com/oar-sh/oar/wiki/%E3%82%B3%E3%83%B3%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#tools)を参照してください。
- リレーは、`relay_tool` と `preview` をオフにしたセッションからのそれらの呼び出しを拒否します（403 `TOOL_DISABLED`）。オーナーの呼び出しには影響しません。Claude、Claude API、DeepSeek のセッションは、オフのツールをエージェントから隠しもします。選択が変わると、その CLI は再開の形で 1 回再起動します。
- **Copilot、Cursor、Grok** も、同じセッションの次のターンから、オフのものを除外します。Copilot は、オフの種類の組み込みツールを除外し、その呼び出しを拒否します。Cursor はエージェントのツールセットからそれらを外します。そのサブエージェントは、**Sub-agents** もオフでない限り自分のツールを保ち、**Skills** はそこでは切り替えられません。画像生成はワークスペースに画像を書き込むので **Edit files** として扱われます。Grok 自身の組み込みツールは切り替えられませんが、その `relay_tool` と `preview` は切り替えられます。
- **エージェント**は `relay_tool` でセッションのツールを設定できますが、この既定値を超えることはできません。[セッションのツール](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#session-tools)を参照してください。
- **選択であって、サンドボックスではありません。** リレーは上のスイッチを強制しますが、**Shell** がオンのセッションは、コマンドで同じ作業の多くをこなせます。[保護の及ばない範囲](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#not-closed)を参照してください。

<a id="relays"></a>

## Relays（リレー）

このリレー自身の設定、ほかの OAR リレーとのペアリング、リレーをまたいでエージェントに許可する操作です。すべてのコントロールはリレーに保存されます。<kbd>0.9.26 で追加</kbd> タブの先頭には、このリレーの名前とアドレス、そして 2 つの再起動の設定があります。

| コントロール | 種類 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Relay name** | テキスト | 空 | 最大 60 文字 | すべてのデバイスでの[インストールしたアプリ](https://github.com/oar-sh/oar/wiki/OAR-%E3%82%92%E3%82%A2%E3%83%97%E3%83%AA%E3%81%A8%E3%81%97%E3%81%A6%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#name)の名前で、[ペアリングしたリレー](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#identity)がこのリレーを識別する名前でもあります。空の間は、アプリの名前は `OAR` になり、ペアリングしたリレーにはマシンのホスト名が表示されます。<kbd>0.9.26 で追加</kbd> 空の欄には、以前の `OAR` に代わってそのホスト名がプレースホルダーとして表示されます。また、ほかのデバイスで変えた名前は、開いている Settings に開き直さなくても反映されます。欄から離れると保存されます。空にするとリセットされます。 |
| **Public address** | テキスト | 空。入力欄のプレースホルダーには、開いているページのアドレスが表示されます（`localhost` の場合を除く） | `https://` のアドレス（素の `http://` はループバックとプライベートネットワークでのみ） | ほかのリレーがこのリレーに到達するためのアドレスです。欄から離れると保存されます。**Also add this relay there**（このリレーを相手側にも追加）に必要です。リレーを追加するときにまだ空の場合は、ペアリング操作をしたページのアドレスが保存されます。[リモートリレー](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#identity)を参照してください。 |
| **After a relay restart, tell interrupted sessions to carry on** | スイッチ | オフ | | <kbd>0.9.13 で追加</kbd> リレーの再起動でターンが完全に打ち切られたセッションは、リレーが復帰すると、リレーからメモを 1 つ受け取ります。メモは、何をしていたかを確認して続行するようエージェントに求めます。あなたのメッセージが再送されることはありません。アイドル中、アーカイブ済み、一時停止中のセッションには何も送られません。[中断されたセッションに続行を指示する](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#carry-on)を参照してください。 |
| **Ask after a queued relay restart has waited** | 選択欄 | 30 min | 5 min、10 min、15 min、30 min、1 h、2 h、4 h、No limit | <kbd>0.9.13 で追加</kbd> キューに入れたリレーの再起動は、実行中のターンを待ち、その間の新しいメッセージを保留します。この時間が過ぎると、バナーが今すぐ再起動するか、待ち続けるか、キャンセルするかを尋ねます。ターンの実行中に再起動することはなく、ターンが終われば引き続きすぐに再起動します。*No limit* では、ターンが終わるまで待ちます。[待機が長いとき](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#max-wait)を参照してください。 |
| **Accept prompts from other relays' agents**（他のリレーのエージェントからのプロンプトを受け付ける） | スイッチ | オン | | オフにすると、ペアリングしたリレーのエージェントは、ここのセッションを読むことはできますが、プロンプトの送信、セッションの開始、質問への回答、ターンの停止はできません。[リモートリレー](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#inbound)を参照してください。 |
| **Agents may start and use sessions on this relay**（エージェントがこのリレーでセッションを開始・使用できる） | スイッチ | オフ | | エージェントが `relay_tool` ツールで、このリレーのほかのセッションを開始して使えるようにします。会話の中で最初の呼び出しには、あなたの[承認](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#approval)が必要です。リレーが設定を返すと表示されます。[エージェントセッション](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#setup)を参照してください。 |
| **Longest wait per tool call**（ツール呼び出しごとの最長待機時間） | スライダー | 10 分 | 2 ～ 60 分、1 分刻み | エージェントが 1 回の呼び出しで、このリレーまたはペアリングしたリレーの[セッションを待てる](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#waiting)時間です。上のスイッチがオンかどうかにかかわらず機能します。スイッチの横の注記に、会話ごとに同時に動作できるセッションの数が示されます。 |
| **Loop guard**（ループ防止） | 数値 | 30（*Ask after 30 prompts*、30 プロンプト後に確認） | 0、または 10 ～ 500 の 10 刻み。0 は *Never ask*（確認しない） | <kbd>0.9.28 で追加</kbd> 会話のエージェントが、ここまたはペアリングしたリレーのほかのエージェントに、あなたからのメッセージなしで送れるプロンプトの数です。これを超えると、次のプロンプトであなたに確認します。変更はすぐに適用されます。上のスイッチがオンかどうかにかかわらず機能します。[ループ防止](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#loop-guard-setting)を参照してください。 |
| **Loop guard off for:**（ループ防止をオフにした会話） | リスト | 空 | | <kbd>0.9.28 で追加</kbd> ループ防止のカードで **Allow for this session**（このセッションでは許可）と答えた会話が並びます。それぞれに **Revoke**（取り消す）があり、押すとその会話でループ防止が再び確認するようになります。 |
| **Agent rights: Create session groups**（エージェントの権限：セッショングループの作成） | 2 つの選択肢 | Ask（確認する） | Ask、Always allow（常に許可） | <kbd>0.9.34 で追加</kbd> セッションを開始または移動するときに、エージェントがまだないセッショングループを作れるかどうかです。**Ask** ではエージェントのターンにカード（**Allow once**、**Allow for this session**、**Always allow**、**No**）が表示されます。**Always allow** では、このリレーのすべてのエージェントが確認なしでグループを作れます。[エージェントとセッショングループ](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#groups)を参照してください。 |
| **Create session groups allowed for:**（セッショングループの作成を許可した会話） | リスト | 空 | | <kbd>0.9.34 で追加</kbd> そのカードで **Allow for this session** と答えたセッションが新しい順に並びます。それぞれに **Revoke** があり、押すとそこで再びカードが確認するようになります。このようなセッションは、その会話をアーカイブまたは削除すると終わります。 |
| **Agent rights: Create projects**（エージェントの権限：プロジェクトの作成） | 2 つの選択肢 | Ask | Ask、Always allow | <kbd>0.9.35 で追加</kbd> エージェントがこのリレーでプロジェクトを作れるかどうかです。**Ask** ではエージェントのターンにカードが表示されます。**Always allow** では、このリレーのすべてのエージェントが確認なしで作れます。 その下に、**Allow for this session** と答えたセッションが新しい順に並び、それぞれに **Revoke** があります。[あなたの許可が必要なこと](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#rights)を参照してください。 |
| **Agent rights: Plan milestones and slices**（エージェントの権限：マイルストーンとスライスの計画） | 2 つの選択肢 | Ask | Ask、Always allow | <kbd>0.9.35 で追加</kbd> エージェントがプロジェクトを計画できるかどうかです。名前や目標の変更、マイルストーンとスライスの追加、並べ替え、破棄、破棄したスライスを戻すこと、スライスのメモの変更が含まれます。<kbd>0.9.45 で追加</kbd> ヘッダーの `project:` でパイプラインをプロジェクトに結び付けることも含まれます。[実行をプロジェクトに反映する](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#project)を参照してください。**Ask** と **Always allow** は上と同じです。 その下に、**Allow for this session** と答えたセッションが新しい順に並び、それぞれに **Revoke** があります。[あなたの許可が必要なこと](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#rights)を参照してください。 |
| **Agent rights: Close, park and unpark milestones**（エージェントの権限：マイルストーンの完了・保留・保留解除） | 2 つの選択肢 | Ask | Ask、Always allow | <kbd>0.9.35 で追加</kbd> エージェントがマイルストーンを完了にできるかどうか、<kbd>0.9.36 で追加</kbd> そして保留にし、保留を解除できるかどうかです。0.9.36 より前の名前は **Close milestones**（マイルストーンの完了）でした。**Ask** と **Always allow** は上と同じです。 その下に、**Allow for this session** と答えたセッションが新しい順に並び、それぞれに **Revoke** があります。[あなたの許可が必要なこと](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#rights)を参照してください。 |
| **Agent rights: Create pipelines**（エージェントの権限：パイプラインの作成） | 2 択 | Ask | Ask、Always allow | <kbd>0.9.45 で追加</kbd> エージェントがこのリレーでパイプラインを作成してよいかどうかです。**Ask**（確認する）はエージェントのターンにカードを表示します（**Allow once**、**Allow for this session**、**Always allow**、**No**）。**Always allow**（常に許可）にすると、このリレーのすべてのエージェントが尋ねずに作成できます。既存のパイプラインの変更、実行、操作は、別のカードで尋ねます。[実行の許可](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#grant)を参照してください。 |
| **Remote relays**（リモートリレー） | リスト | 空 | | ペアリングしたリレーです。各行に **Agents may**（エージェントの権限）メニューと、**Check**（確認）、**Remove** ボタンがあり、リレーに使えるアドレスがある場合は **Open**（開く）リンクもあります。メニューの選択肢は *Read only*（読み取り専用）、*Read and prompt*（読み取りとプロンプト）、*Full*（フルアクセス）です。[リモートリレー](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#agents-may)を参照してください。<kbd>0.9.27 で追加</kbd> タグは、そのリレーがどのようにサインインするかを示します：**Keyed**（キーでペアリング済み）、**Legacy token**（旧トークン）、**Old version**（旧バージョン）、**One way**（一方向）、**Inbound only**（受信のみ）、**Re-add from link**（リンクから再追加）。拒否があった場合は *N refused claims since start* も表示されます。**Re-pair**（再ペアリング）、**Renew key**（キーを更新）、**Revoke key**（キーを取り消す）のボタンはキーを操作し、**Confirm**（確認）は変わったアドレスやリレー ID を受け入れます。[キーと再ペアリング](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#keys)を参照してください。 <kbd>0.9.39 で追加</kbd> 各行（受信のみの行も含む）には **may use my linked browsers**（自分の連携ブラウザーの使用を許可）があり、既定ではオフです。オンにすると、そのリレーのエージェントがこのリレーに連携したブラウザーを使えます。それでも向こうのユーザーが会話ごとにカードで許可します。[ブラウザー連携](https://github.com/oar-sh/oar/wiki/%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#paired)を参照してください。 <kbd>0.9.45 で追加</kbd> 各行には **run pipeline scripts for it**（そのリレーのためにパイプラインスクリプトを実行。既定はオフ）もあります。そのリレーのパイプラインが、このリレーのユーザーとして、ここでスクリプトのステップを実行し、このリレーのパイプラインを呼び出せるようになります。双方向で *Full* が必要です。ここでのそのリレーに対する権限 *Full* と、そのリレーのこのリレーに対する権限 *Full* です。[ペアリングしたリレーでのステップ](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#paired)を参照してください。 |
| **This browser on your paired relays**（ペアリングしたリレー上のこのブラウザー） | リスト | | | <kbd>0.9.27 で追加</kbd> ペアリングしたリレーごとに **Sign in there**（そちらでサインイン）と **Turn on push there**（そちらでプッシュ通知をオンにする）があり、どちらも新しいウィンドウで開きます。各リレーは、それぞれ独自のサインインとプッシュ通知のデバイスを持つからです。このページと同じホストで別のポートのリレーには印が付きます。2 つは 1 つのサインイン Cookie を共有し、互いをサインアウトさせてしまいます。 |
| **Add a relay**（リレーを追加） | テキスト | 空 | | 相手のリレーの Web アドレスです。Enter か **Add**（追加）を押します。 |
| **Token of the other relay**（相手のリレーのトークン） | パスワード欄 | 非表示 | | **Use a different token**（別のトークンを使う）を押したとき、または相手のリレーがこのリレーの送ったものを受け付けなかったときに表示されます。<kbd>0.9.27 で追加</kbd> 貼り付けたアドレスに `?token=` がない場合に必要です。このリレーが自分のトークンを送ることはありません。1 回だけ使われ、保存されません。 |
| **Use a different token** | ボタン | | | トークン欄を表示します。 |
| **Also add this relay there** | チェックボックス | オン | | 双方向でペアリングします。相手のリレーは、このリレーの公開アドレスを受け取ります。<kbd>0.9.27 で追加</kbd> 両方が 0.9.27 以降なら、その後は各リレーが自分のキーで相手にサインインします。チェックを外すとペアリングは一方向になり、相手のリレーはこのリレーにキーを渡して **Inbound only** として一覧に表示します。 |
| **Add** | ボタン | | | リレーをペアリングします。 |

<a id="security"></a>

## Security（セキュリティ） <kbd>0.9.27 で追加</kbd>

誰がこのリレーを使えるかを扱います。サインインしたブラウザー、もう 1 台のデバイス用のサインインリンク、リレートークンです。エージェントとペアリングしたリレーは、このタブを開けません。仕組みは[セキュリティ](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)で説明しています。 <kbd>0.9.45 で追加</kbd> パイプラインのシークレットとパイプラインフォルダーもここにあります。

| 項目 | 種類 | 既定 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Browsers signed in**（サインイン中のブラウザー） | リスト | | | ここにセッションを持つすべてのブラウザーです。このブラウザーが先頭で、*this browser* の印が付きます。名前、いつどの方法でサインインしたか、最後に確認された日時、最後のアドレスが表示されます。リレーホスト上のプロキシやトンネルを通って届いたブラウザーには、最後のアドレスの代わりに *this host (forwarded for …)*（このホスト、… からの転送）と表示されます。各行に **Rename**（名前を変更）と **Sign out** があります。[ブラウザーセッション](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#settings)を参照してください。 |
| **Sign out all other browsers**（他のすべてのブラウザーをサインアウト） | ボタン | | | 確認の後、このブラウザー以外のすべてのセッションを終了します。 |
| **Sign out this browser**（このブラウザーをサインアウト） | ボタン | | | 確認の後、このブラウザーのセッションを終了し、サインインボックスを表示します。 |
| **Make a sign-in link**（サインインリンクを作成） | ボタン | | | もう 1 つのブラウザーを 10 分以内に 1 回だけサインインさせるリンクを作ります。**Copy**（コピー）と **Show QR code**（QR コードを表示）があります。新しいリンクを作ると前のリンクは無効になります。[別のデバイスをサインインする](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#another-device)を参照してください。 |
| **Generate new relay token**（新しいリレートークンを生成） | ボタン | | | まず確認し、その後で新しいリレートークンを 1 回だけ表示します。**Show**（表示）、**Save in password manager**（パスワードマネージャーに保存）、**Copy**、**Copy pairing link**（ペアリングリンクをコピー）と、まだそれを必要とするペアリングしたリレーが表示されます。古いトークンはすぐに使えなくなります。新しいトークンが推奨される間は、横に *Recommended*（おすすめ）のタグが付きます。[新しいリレートークンを生成する](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#rotate)を参照してください。 |
| **Secrets**（シークレット） | 一覧とフォーム | 空 | **Name**（名前）：大文字 1 文字、続いて最大 63 文字の大文字、数字、`_`。**Value**（値）：最大 8,192 文字。シークレットは 200 個まで | <kbd>0.9.45 で追加</kbd> パイプラインの http ステップが `{{ secret.NAME }}` として使う値です。**Save**（保存）で名前と値を保存し、既存の名前を保存するとその値を置き換えます。一覧には名前と、それぞれの設定、変更、最終使用の日時だけが表示され、値は二度と表示されません。<kbd>0.9.47 で追加</kbd> 各名前の下には独自の説明（どのボットか、どのプラットフォームか）を、最大 200 文字のプレーンテキストで付けられます。クリックすると編集でき、Enter かフィールドを離れると保存、Escape で元のまま、空にすると消えます。[パイプライン](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#file)を参照してください。 |
| **Safe folders**（安全なフォルダー） <kbd>0.9.46 で追加</kbd> | リストとフォーム：**Folder**（フォルダー）、**Label**（ラベル）、**Add**（追加） | 空 | 完全なパス（Windows ではドライブ付き）。ネットワークやデバイスのパス、`.git` を含むパス、ルート、ホームフォルダーやそれを含むフォルダー、リレーのデータフォルダーや設定フォルダーは不可 | Claude Code が承認を求める削除（`rm`、`rmdir`、`Remove-Item`）が、指定するすべてのパスがこれらのいずれかの厳密に下にある完全なパスであるとき、Safety check（安全確認）カードなしで実行されるフォルダーです。それ以外の Safety check はカードのままです。Claude、Claude API、DeepSeek のセッションのみ。[安全なフォルダー](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#safe-folders)を参照してください。 |
| **Pipeline folder**（パイプラインフォルダー） | テキスト | 空：ワークスペースのルート | 既存のフォルダーの絶対パス。Windows ではドライブレターかネットワーク共有付き | <kbd>0.9.45 で追加</kbd> パイプラインの作業を閉じ込めるフォルダーです。スクリプトのステップ、プレースホルダーを含むエグゼキューターの作業フォルダー、ミラーファイルは、ワークスペースのルートの代わりにこの中になければなりません。**Save** で、その後に始まるステップに適用されます。空にするとワークスペースのルートに戻ります。`COPILOT_PIPELINE_ROOT` で設定されている場合は読み取り専用です。`config.json` に `pipelineRoot` として保存されます。[パイプラインフォルダー](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#folder)を参照してください。 |
| **Direct prompts from host scripts**（ホストスクリプトからの直接プロンプト） <kbd>0.9.47 で追加</kbd> | スイッチ | オフ | | CLI トークン（`oar agent-token`）を使うこのマシン上のスクリプトが、`relay_tool` を使わずに `POST /api/message` でセッションにプロンプトを送れるようにします。そのようなプロンプトは、ループガード、ホップとレートの制限、ask モードのカード、モデルの確認を通らず、セッションの今の状態のままキューに入ります。セッション自身のエージェントトークンは引き続き拒否されます。このマシンでシェルを使えるエージェントも CLI トークンを表示できます。[エージェントとスクリプトからのプロンプト](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#prompts)を参照してください。 |

<a id="browser-link"></a>

## Browser link（ブラウザー連携） <kbd>0.9.39 で追加</kbd>

このマシンの OAR ブラウザー拡張機能をリレーに連携し、そこで共有したタブをエージェントが見られるようにします。仕組みは[ブラウザー連携](https://github.com/oar-sh/oar/wiki/%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)にあります。

| コントロール | 種類 | 既定値 | 範囲・選択肢 | 何をするか |
|---|---|---|---|---|
| **Agents may use linked browsers**（エージェントが連携したブラウザーを使用できる） | スイッチ | オフ | | リレーに保存されます。オンでも、会話の中でエージェントが最初に `browser` を呼び出すと、カードであなたに確認します：**Allow once**（今回だけ許可）、**Allow for this session**（このセッションでは許可）、**No**（いいえ）。オフなら、どの呼び出しも拒否されます。<kbd>0.9.41 で追加</kbd> タブのイベント（`browser_tab_shared`、`browser_tab_unshared`）もこれに従います。オフの間はどのエージェントもこれらを購読できず、オフにすると、このリレーでまだ待っているイベントは破棄されます。[設定とカード](https://github.com/oar-sh/oar/wiki/%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#allow)を参照してください。 |
| **Make a pairing code**（ペアリングコードを作成） | ボタン | | | **Link a browser**（ブラウザーを連携）の下にあります。拡張機能用のコードを作り、**Copy**（コピー）が付きます。コードは 1 回だけ、10 分間有効で、新しいコードは前のコードを置き換えます。 |
| **Relay URL for the extension**（拡張機能に入力するリレーの URL） | テキスト | | | 拡張機能に入力するアドレスで、`127.0.0.1` 上のものです。拡張機能はループバック経由でのみ連携します。 |
| **Linked browsers**（連携済みのブラウザー） | リスト | 空 | | 連携した各ブラウザー：ラベル、*Connected* または *Not connected*（接続中・未接続）、連携した日時と最後に確認した日時、拡張機能の ID、接続中なら共有しているタブとそのサイト、タイトル、モード（*look* または *debug*、*paused*）。**Revoke**（取り消す）は連携を削除し、その接続を閉じます。<kbd>0.9.44 で追加</kbd> 接続しておらず、同じブラウザー名でその後にペアリングされたものがあるエントリーは、*replaced*（置き換え済み）とそのペアリングの日時を示します。それ以外のエントリーにはどれも *Share from the copy with this ID. Another copy of the extension cannot reach agents.* と表示されます。同じ名前で接続しているブラウザーが 2 つあれば、どちらも動いており、どちらにも印は付きません。[ブラウザーを連携する](https://github.com/oar-sh/oar/wiki/%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#linking)を参照してください。 |

<a id="previews"></a>

## Previews（プレビュー）

| コントロール | 種類 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Maximum live previews**（ライブプレビューの上限） <kbd>0.9.32 で追加</kbd> | スライダー | 8、または `previews.maxLive` | 0 ～ 128 | リレー全体で、同時にライブにできる[プレビュー](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#manage)の数です。再起動なしに、すぐに反映されます。下げても何も閉じません。ライブの数が下回るまで、新しいプレビューが拒否されます。0 では新しいプレビューは公開されません。保存すると、`config.json` の `previews.maxLive` より優先されます。変更できるのはあなただけです。 |
| **Live previews**（ライブプレビュー） | リスト | 空 | | このリレーで公開されたすべての[プレビュー](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#manage)で、すべての会話にわたります。各行に **Open**、**Copy link**、**Close** があり、<kbd>0.9.11 で追加</kbd> プレビューを公開した日時と最後に開いた日時が表示されます。リレーが起動時に確認できなかったプレビューは、提供されていないものとして表示されます。プレビューは自動で期限切れにならず、リレーを再起動しても残ります。閉じるか、その会話を削除するまで存続します。リンクはすべて公開されています。 |

<a id="sharing"></a>

## Sharing（共有） <kbd>0.9.11 で追加</kbd>

自分の[共有した会話](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)と、そのリンクに表示される内容です。すべてのコントロールはリレーに保存され、すべてのリンクに適用されます。

| コントロール | 種類 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Shared conversations**（共有した会話） | リスト | 空 | | リンクのあるすべての会話で、共有した日時、最後に開かれた日時、開かれた回数、閲覧者の数が表示されます。各行に **Copy link**、**Renew link**（リンクを更新）、**Stop sharing**（共有を停止）、**Access log**（アクセスログ）があります。[共有中のリンク](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#manage)を参照してください。 |
| **Store viewer IP addresses**（閲覧者の IP アドレスを保存） | スイッチ | オン | | 新しい[アクセスログ](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#access-log)のエントリに、閲覧者の IP アドレスを残すかどうかです。オフにすると、すでに保存されているアドレスを削除するか尋ねられます。 |
| **Paths and file names**（パスとファイル名） | 3 つの選択肢 | Hide the path, show the file name（パスを隠してファイル名を表示） | Show every path and file name（すべてのパスとファイル名を表示）；Hide the path, show the file name；Hide paths and file names（パスとファイル名を隠す） | 共有リンクに、リレーのホストのパスをどこまで表示するかを選びます。[パスとファイル名](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#paths)を参照してください。 |

プレビューは、先にリレーでの設定が必要です。[preview](https://github.com/oar-sh/oar/wiki/preview-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#setup) を参照してください。

<a id="notifications"></a>

## Notifications（通知）

[プッシュ通知](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%83%E3%82%B7%E3%83%A5%E9%80%9A%E7%9F%A5-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)はデバイスごとに設定します。ページを HTTPS（または `localhost`）で開いていて、ブラウザーが Web Push に対応している必要があります。そうでない場合は、このセクションに使えない理由が表示されます。通知は、アプリをフォアグラウンドで開いているデバイスがない間だけ送られます。すべてのコントロールは、リレーにデバイスごとに別々に保存されます。

| コントロール | 種類 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Enable push notifications on this device**（このデバイスでプッシュ通知を有効にする） | スイッチ | オフ | | ブラウザーに権限を求め、このデバイスを購読させます。オフにすると、購読は保持したまま送信を止めます。 |
| **Include conversation title**（会話のタイトルを含める） | スイッチ | オフ | | 通知に会話のタイトルを加えます。 |
| **Message preview**（メッセージのプレビュー） | 選択欄 | None (generic text)（なし、汎用テキスト） | None (generic text)；Truncated（切り詰め）；Full text（全文） | 通知にメッセージをどこまで表示するかを選びます。 |
| **Preview length (characters)**（プレビューの長さ、文字数） | 数値 | 80 | 20 ～ 500 | 切り詰めたプレビューの長さです。**Truncated** のときだけ有効です。 |
| **Questions from the agent**（エージェントからの質問） | スイッチ | オン | | エージェントがあなたに[質問](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)したときに通知します。短い選択肢（3 つまで）は、通知のボタンになります。 |
| **Turn completed**（ターン完了） | スイッチ | オン | | ターンが終わったときに通知します。ほかのリレーのエージェントが開始したターンや、リレーイベントに応答するターンでは送られません。 |
| **Turn failed**（ターン失敗） | スイッチ | オン | | ターンが失敗したときに通知します。例外は **Turn completed** と同じです。 |
| **Boards (plan reviews)**（ボード、プランのレビュー） | スイッチ | オン | | [プランボード](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%A9%E3%83%B3%E3%83%9C%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#notifications)がレビュー待ちになったときに通知します。 |
| **CLI went offline**（CLI がオフラインになった） | スイッチ | オフ | | リレーが CLI ホストとの接続を失ったときに通知します。常に汎用テキストです。 |
| **Host suspend fired or was dropped**（ホストのスリープが実行または破棄された） | スイッチ | オン | | キューに入った[ホストのスリープ](https://github.com/oar-sh/oar/wiki/%E3%83%9B%E3%82%B9%E3%83%88%E3%81%AE%E3%82%B9%E3%83%AA%E3%83%BC%E3%83%97-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#notification)が実行されたとき、または破棄されたときに通知します。その本文は、**Message preview** の設定にかかわらず表示されます。 |
| **A new browser signed in (sent even while the app is open)**（新しいブラウザーのサインイン、アプリを開いているときも送信） | スイッチ | オン | | <kbd>0.9.27 で追加</kbd> 別のブラウザーがこのリレーにサインインしたときに通知します。デバイスでアプリを開いているときも通知しますが、新しいブラウザーには通知しません。**Sign it out**（サインアウトさせる）アクションがあります。[新しいサインインの通知](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#new-signins)を参照してください。 |
| **Relay on hold (its disk does not take writes) and resumed**（リレーの保留、ディスクが書き込みを受け付けない、と再開） | スイッチ | オン | | <kbd>0.9.46 で追加</kbd> リレーが保留になったとき（多くても 15 分に 1 回）と再開したときに通知します。[リレーの保留](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#storage-hold)を参照してください。 |
| **Queued relay restart waited its maximum time**（キュー中のリレー再起動が最大待機時間に達した） | スイッチ | オン | | <kbd>0.9.13 で追加</kbd> キューに入れたリレーの再起動が [**Ask after a queued relay restart has waited**](#relays) の時間だけ待ち、どうするかを尋ねたときに通知します。その本文は、**Message preview** の設定にかかわらず表示されます。 |
| **Devices**（デバイス） | リスト | 空 | | 購読しているすべてのデバイスと、その最終配信です。各行に **Rename** と **Revoke**（取り消す）があります。 |

イベントのスイッチと内容のコントロールは、このデバイスを有効にするまで無効です。

<a id="bots"></a>

## Bots（ボット） <kbd>0.9.42 で追加</kbd>

このリレーの [Telegram ボット](https://github.com/oar-sh/oar/wiki/Telegram-%E3%83%9C%E3%83%83%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)で、ボットごとに 1 枚のカードがあります。ここの内容はすべてリレーに保存され、ボットのトークンはリレーのシークレットファイルに置かれます。

| コントロール | 種類 | 既定値 | 範囲または選択肢 | 動作 |
|---|---|---|---|---|
| **Bot token**（ボットトークン）、**Add bot**（ボットを追加） | パスワード欄、ボタン | 空 | `<digits>:<secret>` | トークンでボットを追加します。リレーはトークンを Telegram で確認します。トークンは二度と表示されず、欄はすぐに空になります。 |
| **Name (optional)**（名前、任意） <kbd>0.9.43 で追加</kbd> | テキスト | 空：Telegram でのボットの名前 | 60 文字まで | ボットに付ける独自の名前で、**Bot token** の下にあります。空のままにすると、BotFather で設定した名前、なければユーザー名になります。0.9.43 より前は、フォームの最初に **Name** がありました。 |
| **Make a start code**（開始コードを作成） | ボタン | | | 1 回だけ、10 分間有効なコードを `t.me` のリンク付きで作り、[チャットを連携](https://github.com/oar-sh/oar/wiki/Telegram-%E3%83%9C%E3%83%83%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#link)します。連携済みのボットには代わりに **Unlink chat**（チャットの連携を解除）があります。 |
| ポーリングの状態、**Restart polling**（ポーリングを再開） | 状態の行、ボタン | | | ボットが Telegram をポーリングしているかどうかです。止まっているときは、その理由といつからかが表示されます。 |
| **Forward urgent cards**（緊急カードを転送） | スイッチ | オン | | エージェントが緊急とした質問です。[ボットが送るもの](https://github.com/oar-sh/oar/wiki/Telegram-%E3%83%9C%E3%83%83%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#notices)を参照してください。 |
| **Forward all ask cards**（すべての質問カードを転送） | スイッチ | オフ | | エージェントからのすべての質問です。 |
| **Forward errors**（エラーを転送） | スイッチ | オフ | | 失敗したターンと停止したワーカーです。 |
| **Skip while the app is open**（アプリを開いている間は送らない） | スイッチ | オフ | | OAR がブラウザーで開いている間は何も送りません。 |
| **Linked sessions**（連携したセッション） <kbd>0.9.47 で追加</kbd> | 選択肢の一覧 | **Every reply**（すべての返信） | **Every reply**、**Agent decides**（エージェントが決める） | ボットに連携したセッションごとに 1 行で、そのセッションが送るものです。[連携モード](https://github.com/oar-sh/oar/wiki/Telegram-%E3%83%9C%E3%83%83%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#link-mode)を参照してください。 |
| **Switch to webhook**（Webhook に切り替え）、**Switch to polling**（ポーリングに切り替え） | ボタン | ポーリング | | [Webhook モード](https://github.com/oar-sh/oar/wiki/Telegram-%E3%83%9C%E3%83%83%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#webhook)を参照してください。 |
| **Replace token**（トークンを置き換え） | ボタン | | | BotFather で取り消した後のボットの新しいトークンです。チャットは連携したままです。 |
| **Remove bot**（ボットを削除） | ボタン | | | 確認の後、ボット、そのトークン、連携をすべて削除します。 |

<a id="features"></a>

## Features（機能）

**Features** タブは 0.9.28 で削除されました。そのスイッチ **Session worker routing**（セッションワーカーのルーティング）、**Continuation answer routing**（継続応答のルーティング）、**Generated-image continuity**（生成画像の継続性）は常にオンです。つまり、どの会話にも専用の[ワーカープロセス](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#worker)があり、質問への回答は質問の会話、継続、ワーカーと照合され、[**Edit this image**](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#image-edit)（この画像を編集）は常に表示されます。効果のなかった予約済みの **Worker fallback restart**（ワーカーのフォールバック再起動）もなくなりました。

保存していた値、`COPILOT_REMOTE_…` 変数、`config.json` の `features` キーは無視されます。スイッチをオフにしていたリレーはオンのまま動き、起動時にそのことをログに 1 回記録します。更新前に読み込んだページでは、再読み込みするまで Features タブに *Failed to load feature flags from the relay.* と表示されます。[環境変数](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E5%A4%89%E6%95%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#flags)を参照してください。

<a id="restart"></a>

## 再起動が必要な変更

| 変更 | 適用されるタイミング |
|---|---|
| **Loop guard** <kbd>0.9.28 で追加</kbd> | すぐに適用されます。すでに進行中のカウントにも適用されます。 |
| **Relogin**、**Logout**、**Sign in**、**Sign out** | 新しいセッションに適用されます。実行中の Claude や Grok のセッションは、ワーカーが再起動するまで以前のアカウントを使い続けます。 |
| **Max turn duration**、**Background task timeout** | 再起動なしで、すぐに適用されます。実行中のワーカーは、次のメッセージで新しいタイムアウトを取り込みます。 |
| **Commit attribution** | 実行中の Claude、Claude API、DeepSeek のセッションでは、次のメッセージから適用されます。 |
| 新しい **DeepSeek API key**（DeepSeek API キー） <kbd>0.9.17 で追加</kbd> | 実行中の DeepSeek のワーカーはターンの途中でも停止され、次のメッセージで新しいキーを使って起動します。 |
| 新しい **Claude API key**（Claude API キー） <kbd>0.9.18 で追加</kbd> | 実行中の Claude API のワーカーはターンの途中でも停止され、次のメッセージで新しいキーを使って起動します。 |
| **Enable … for New Chat**（新しいチャットで … を有効にする）、キー | 新しい会話に適用されます。まだメッセージを送っていない会話がどうなるかは、各プロバイダーのページで説明しています。 |
| **Update** | 実行中のターンがなくなると、リレーが自分で再起動します。 |
| その他すべて | すぐに適用されます。 |

---

<sub>このページは <a href="https://oar.sh/ja/docs/reference/settings/">oar.sh/ja/docs/reference/settings/</a> のコピーです。ここでの変更は上書きされます。</sub>
