<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki) · [Deutsch](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28FR%29) · **日本語** · [简体中文](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

# Open Agent Relay

**コーディングエージェントの舵を、どこからでも。**

手元のマシンで動くコーディングエージェントを、スマートフォン、タブレット、別のパソコンなど、あらゆるブラウザーから操作できるセルフホスト型の Web リレーです。

**macOS / Linux**

```sh
curl -fsSL oar.sh/install | sh
```

**Windows**

```powershell
irm oar.sh/install.ps1 | iex
```

実行する前に<a href="https://oar.sh/install">スクリプトを読んで</a>ください。Linux と macOS では Node.js は不要です。見つからない場合や古すぎる場合は、インストーラーが専用の Node.js を用意します。Windows では Node.js 22.13 以降が必要です。

パッケージは npm で公開しています：<a href="https://www.npmjs.com/package/@oar-sh/oar">@oar-sh/oar</a>

<a href="https://github.com/oar-sh/oar">GitHub で見る</a> · <a href="#quickstart">クイックスタート</a> · <a href="#changelog">新着情報 · 0.9.47</a>

<p><a href="https://oar.sh/assets/shots/pipeline-run.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-run.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pipeline-run.light.png?v=0.9.47" alt="OAR の Pipelines 画面: Demo Shop のリリースチェックが途中まで進んだところ。ビルドとリリースノートは完了し、unit・API・browser の各テストが並行して走り、レビューのゲートが Ship it と Hold を添えて「Ship Demo Shop 1.4.0?」と尋ねている"></picture></a><br><sub>Pipelines — スクリプト、エージェント、そしてあなたの承認を、見守れるひとつの実行に。</sub></p>

セルフホスト · あなたのマシン、あなたのキー · MIT · リレーにテレメトリーなし

<a id="changelog"></a>

## 新着情報

<a href="https://oar.sh/ja/changelog/#v0-9-47">0.9.47</a> 2026-12-24

エージェントがセッションにプロンプトを送るのは、ループガード、制限、カードを備えた relay_tool を通してだけになり、変更できるのは自分のセッションだけです。Telegram ボットに連携モード Agent decides が加わり、エージェントはそこであなたにメッセージを書けるようになり、返信は書式付きで届きます。パイプラインのエディターはパイプラインを列に並べ、線はカードを避けて引かれます。失敗したステップは、実行を止める代わりにスキップできます。

<a href="https://oar.sh/ja/changelog/#v0-9-47">0.9.47 →</a> <a href="https://oar.sh/ja/changelog/">All releases</a>

**対応プロバイダー**

- <a href="https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29">GitHub Copilot</a>
- <a href="https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29">OpenAI</a>
- <a href="https://github.com/oar-sh/oar/wiki/Claude-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29">Claude</a>
- <a href="https://github.com/oar-sh/oar/wiki/Cursor-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29">Cursor</a>
- <a href="https://github.com/oar-sh/oar/wiki/Grok-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29">Grok</a>
- <a href="https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29">DeepSeek</a>

各社による提携・推奨を示すものではありません。名称とロゴは各社に帰属します。

<a id="features"></a>

## OAR でできること

- <strong>インストールできる PWA</strong>: ホーム画面に追加すれば、アプリのように使えます。実際にアプリだからです。
- <strong>ターンの途中で軌道修正</strong>: エージェントの作業中でも送信できます。メッセージは実行中のターンに加わります。
- <strong>バックグラウンドエージェント</strong>: エージェントを並列に走らせ、パネルで作業の様子を見守れます。
- <strong>質問カード</strong>: エージェントはターンの途中で質問します。答えは 1 つでも複数でも、ソファからどうぞ。
- <strong>デバイスをまたぐ下書き</strong>: ノートパソコンで書き始めたメッセージを、スマートフォンで書き上げられます。
- <strong>ファイルとプレビュー</strong>: チャットを離れずに、ワークスペースを見て回り、ファイルをプレビューできます。
- <strong>プレビューレーン</strong>: 開発サーバーを、会話の中からそのまま公開 URL で公開できます。
- <strong>プッシュ通知</strong>: ターンが終わったときや、エージェントがあなたを必要としているときに知らせます。
- <strong>フォルダー操作も</strong>: ファイルブラウザーで、フォルダーを作成し、ファイルとフォルダーの名前を変更、削除できます。スマートフォンでは長押しで。
- <strong>最新の位置へ</strong>: 上にスクロールしていても、⌄ ボタンがその間に届いた件数を示し、末尾まで連れ戻します。
- <strong>読むための余白</strong>: モード、モデル、effort はメッセージ欄の上の ⚙ ラベル 1 つにまとまり、ヘッダーのボタンは場所が足りなくなると ︙ に移ります。ピンチすればアプリ全体をズームできます。
- <strong>戻るは戻る</strong>: 戻ると進むで、開いたセッションを行き来できます。メニューやダイアログが開いていれば、戻るはまずそれを閉じます。
- <strong>アーカイブの前に確認</strong>: プロセスがまだ動いているセッションをアーカイブしようとすると、先に確認します。
- <strong>最初から設定を</strong>: 最初のチャットを作る前から Settings を開けるので、インストール直後でもプロバイダーを有効にできます。
- <strong>保存期間は自分で</strong>: サブエージェントのツール出力を残す期間を選べます。1 週間から 90 日まで、または無期限に。
- <strong>メディアギャラリー</strong>: すべてのセッションの画像を 1 つのグリッドに、ファイルは一覧に。1 つのセッションの分は、その 🧠 ダイアログで。
- <strong>エージェントも画像を</strong>: エージェントが画像チャットを開始し、ファイルを受け取ります。返信ごとに費用が表示され、1 日の上限の範囲で動きます。
- <strong>プランの残りもエージェントが</strong>: コストのかかる作業を始める前に、エージェントが各プロバイダーのプランの残りを確認できます。このリレーでも、ペアリングしたリレーでも。

<a id="in-use"></a>

## どこにいても、本物の仕事を

OAR 自身の開発履歴を再現したものです。Cloudflare 上のメールサーバーとマルチプレイヤーゲームを、ブラウザーから動かしています。エージェントの思考を読み、質問に答え、ターンの途中で軌道修正できます。

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/project-import-draft.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/project-import-draft.png?v=0.9.47"><img src="https://oar.sh/assets/shots/project-import-draft.light.png?v=0.9.47" alt="OAR のプロジェクトページ: 取り込んだプロジェクト Demo Shop が Confirm と Discard を添えた下書きとして待っている。マイルストーンは Catalog、Checkout、Launch で、2 つのスライスは実装済み、インポートのセッションはまだ作業中"></picture></a><br><sub>Import a project — 既存のフォルダーとその git 履歴を、あなたが確認する下書きにします。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-tools.png?v=0.9.47"><img src="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.47" alt="OAR の設定の Tools タブ: OAR のツールと、組み込みツールの種類 Shell、Edit files、Read files、Web、Sub-agents、Skills が並び、それぞれに Global 列とプロバイダーごとの列があり、DeepSeek では Shell がオフ、下に Set all sessions to default がある"></picture></a><br><sub>ツールを選ぶ — 新しいセッションが使えるものを、全プロバイダー向けにも、プロバイダーごとにも。</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-scripts-tab.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.47" alt="OAR のパイプラインエディターの Scripts タブ: パイプラインの 2 つのスクリプトとそれを使うステップが並び、Python スクリプトが色分けされたエディターで開かれ、History、メモ、Save script がある"></picture></a><br><sub>パイプラインの中のスクリプト — パイプラインと一緒に保存され、それぞれに履歴があります。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-mobile.ja.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-mobile.ja.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-mobile.ja.light.png?v=0.9.47" alt="スマートフォンで表示した OAR: 3 つのサブエージェントが依存ゼロの SMTP クライアントを完成させ、1,105 件のテストがグリーンになったとエージェントが報告し、それに「テストしたら動いた」と返信している" width="300"></picture></a><br><sub>スマートフォンで — 席を外している間に、3 つのエージェントが SMTP クライアントを仕上げました。</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-steering.ja.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-steering.ja.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-steering.ja.light.png?v=0.9.47" alt="実行中のターンを軌道修正する OAR: 前の追加メッセージにはターンの途中で取り込まれ、返信とまとめて処理されたことを示す印が付き、新しいリクエストは Stop ボタン付きで実行中、下書きのメッセージは Steer ボタンでの送信を待っている"></picture></a><br><sub>ターンの途中で軌道修正 — 次の思いつきが、進行中の作業にそのまま加わります。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-multi-select.ja.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-multi-select.ja.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-multi-select.ja.light.png?v=0.9.47" alt="OAR の複数選択の質問カード: エージェントがどのメールボックスイベントで Web Push を送るかを尋ね、4 つの選択肢のうち 3 つにチェックが入り、Select several がオンで、Reply with selection でまとめて送信できる"></picture></a><br><sub>答えが 1 つとは限らない質問もあります — 当てはまるものをすべて選び、返信は 1 回。</sub></td></tr>
</table>

<a id="agents"></a>

## 1 つのターンに、クルー全員

エージェントは作業をサブエージェントに分け、並列に進められます。OAR はそのすべてを画面に表示します。使っているモデル、いま実行しているコマンド、リアルタイムのトークン数、経過時間、そしてスマートフォンからも押せる Stop ボタン。

- バックグラウンドタスクは、読んでいる間も、軌道修正している間も、席を離れている間も動き続けます。
- サブエージェントは 1 つずつ追跡でき、個別に中止できます。
- Claude と Copilot のタスクシステムにそのまま対応しています — バックグラウンドエージェントにも、切り離されたシェルにも。

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-agents.ja.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-agents.ja.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-agents.ja.light.png?v=0.9.47" alt="3 つのバックグラウンドサブエージェントが SMTP クライアント、API と送信経路、設定 UI を並列に進めている Claude セッションを表示する OAR。それぞれにリアルタイムのトークン数、経過時間、Stop ボタンがある"></picture></a><br><sub>3 つのエージェントが 1 つの仕事を分担 — リアルタイムのトークン数と、それぞれの Stop ボタン。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pingcf-copilot-background.ja.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pingcf-copilot-background.ja.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pingcf-copilot-background.ja.light.png?v=0.9.47" alt="Copilot のバックグラウンドタスクを実行する OAR: GPT-5.6-sol と Haiku 4.5 で動く 2 つのバックグラウンドエージェントと、監視中の Bash シェル。それぞれに実行中のコマンド、トークン数、経過時間、Stop ボタンがあり、その上にバックグラウンド継続の返信が表示されている"></picture></a><br><sub>Copilot でも同じクルー — バックグラウンドエージェントとシェル、それぞれにモデルと Stop。</sub></td></tr>
</table>

<a id="watching"></a>

## エージェントを見守るエージェント

エージェントは、同じリレー上やペアリングしたリレー上のほかのセッションを購読でき、そこで何かが起きると起こされます。きっかけは、回答を待っている質問、エラー、返信、完了したバックグラウンドタスク、静かになったセッションです。ポーリングは要りません。OAR が見守る側の会話に短いメモを書き込み、そこから先はエージェントが引き受けます。

- 購読は通知するだけです。イベントが何かを承認したり、何かに回答したりすることはありません。エージェントにできることは、購読する前とまったく同じです。
- 会話で最初の購読は、カードであなたが承認します。その後、ヘッダーに <em>watching N sessions</em>（スマートフォンでは <em>👁 N</em>）と表示され、購読ごとに Unsubscribe があります。
- ペアリングしたリレーをまたいでも使えます。各イベントにはリレーの名前が付き、接続が切れていた間の出来事は、まとめて 1 行で再送されます。
- 立て続けのイベントは 1 通のメッセージに、慌ただしい 1 時間はダイジェストにまとまります。それでも質問とエラーはすぐに届きます。
- エージェント同士のやり取りでは、メモと返信が 1 行に折りたたまれます。どのサブエージェントも、その完全な記録をワンクリックで開けます。

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pagewright-watching.ja.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pagewright-watching.ja.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pagewright-watching.ja.light.png?v=0.9.47" alt="OAR: リリース用のセッションが、ほかの 2 つのセッションを見守っています。完了した返信はコンパクトなリレーイベントの行として届き、「watching 2 sessions」の一覧が Unsubscribe 付きで開いています。ペアリングしたリレー上のセッションも見守りたいというエージェントの依頼が、Allow / Deny のカードで承認を待っています"></picture></a><br><sub>ほかの 2 つのセッションを見守るセッション。イベントはコンパクトな行で届き、新しい購読はあなたの Allow を待ちます。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pagewright-exchange.ja.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pagewright-exchange.ja.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pagewright-exchange.ja.light.png?v=0.9.47" alt="OAR: 返信には、実行した 2 つのサブエージェントがモデル、トークン数、実行時間とともに並びます。その下では、ペアリングしたリレー上のエージェントからのプロンプトとその返信が 1 行に折りたたまれています（「note from ci-box · 夜間ベンチマーク · replied」）"></picture></a><br><sub>サブエージェントは行として報告を返し、開けば完全な記録が読めます。別のリレーのエージェントからのメモとその返信は、1 行に折りたたまれます。</sub></td></tr>
</table>

<a id="pictures"></a>

## 画像を作り、すべて残す

エージェントが画像を作れるようになりました。OpenAI Image のチャットを開始し、必要なサイズ、品質、枚数を指定して、できたファイルを受け取り、プロジェクトで使います。そのチャットでは、完成する前にタイマーと 2 枚のプレビューが表示され、画像ができていく様子を見られます。セッションが作ったもの、受け取ったもの、つまりアップロード、返信内のスクリーンショット、生成した画像は、すべて 1 つのギャラリーに集まります。

- ︙ メニューの <em>🖼️ Media</em> は、すべてのセッションの画像をフィルターと検索付きで表示します。各セッションの 🧠 ダイアログにも専用の Media タブがあります。
- 画像をタップすると、すべての画像をスワイプで見たり、元のメッセージに移動したり、パスをコピーしたりできます。
- カスタムサイズ、メッセージごとに最大 4 枚の画像、形式、背景、プリセット。あなたからでもエージェントからでも使えます。
- 画像の返信にはそれぞれ費用が表示されます。1 日の上限（変更しなければ USD 5）に達すると、その日の追加を許可するまで画像のターンは止まります。

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/media-view.ja.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/media-view.ja.png?v=0.9.47"><img src="https://oar.sh/assets/shots/media-view.ja.light.png?v=0.9.47" alt="OAR のリレー全体の Media ビュー。All、Mine、Agent、Generated のフィルターチップ、プロバイダーとセッションの選択欄、検索欄、月の見出しの下に並ぶ複数のセッションの画像のグリッド。各タイルには出どころを示すバッジが付いています"></picture></a><br><sub>すべてのセッションの画像を 1 つのグリッドに。アップロード、返信内のスクリーンショット、生成した画像を、フィルターと検索で。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/image-turn.ja.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/image-turn.ja.png?v=0.9.47"><img src="https://oar.sh/assets/shots/image-turn.ja.light.png?v=0.9.47" alt="OAR：エージェントが開始した OpenAI Image のチャット。ヘッダーに via agent の表示、生成された 2 枚のヒーローイラスト、サイズ、モデル、ターンの費用を示す返信の行"></picture></a><br><sub>エージェントが画像チャットにヒーロー画像を 2 枚依頼。返信にはサイズ、モデル、費用が表示されます。</sub></td></tr>
</table>

<a id="runtimes"></a>

## 1 つのリレー、8 つのランタイム

ランタイムは会話ごとに選べます。キューも、履歴も、UI も 1 つです。

- <strong>GitHub Copilot</strong>: ターン中の軌道修正とバックグラウンドエージェントに対応、CLI は設定からインストール可能
- <strong>Claude</strong>: Agent SDK。ターン中の軌道修正と思考の制御に対応
- <strong>Claude API</strong>: Console の API キーで Claude を利用、月間上限も設定可能
- <strong>Claude Cloud</strong>: 実験的機能。Anthropic のサンドボックスで、GitHub リポジトリに対して Claude Code を実行
- <strong>Cursor</strong>: サブエージェントのモデルを固定できるエージェント
- <strong>Grok</strong>: ACP プロトコル経由
- <strong>OpenAI</strong>: 自分のキーで利用、画像にも対応、エージェントからも
- <strong>DeepSeek</strong>: DeepSeek のモデルで考える Claude Code、自分のキーで利用

<p><a href="https://oar.sh/assets/shots/deepseek-websearch.ja.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/deepseek-websearch.ja.png?v=0.9.47"><img src="https://oar.sh/assets/shots/deepseek-websearch.ja.light.png?v=0.9.47" alt="OAR のデスクトップ画面。Agent モードで deepseek-flash を使う DeepSeek のチャット: プロンプトは DeepSeek に関する今日の主なニュースを出典付きで求め、返信は短い箇条書き 3 つと DeepSeek の API ドキュメントへのリンク 6 つを示し、ツールアクティビティには WebSearch の呼び出しが 3 回（うち 1 回は中国語）並んでいる"></picture></a><br><sub>DeepSeek も使えます。DeepSeek の API 上で動く Claude Code で、ここでは deepseek-flash。Web 検索を 3 回（うち 1 回は中国語）行い、出典付きで答えます。</sub></p>

<a id="usage"></a>

## プランの残りを、いつでも把握

OAR はプロバイダーごとにプランの使用状況を追跡し、1 つのモーダルにまとめます。ターンの途中でも「Check Usage」を開けば、今夜のエージェント作業がまだプランに収まるかどうかがわかります。プロバイダーに止められる前に、エージェントを操作しているのと同じブラウザータブで確認できます。

- Claude のサブスクリプション: 週間の上限、モデルごとのセッションコスト。
- Copilot: AI クレジットの月間枠と、SDK ワーカーのターンごとの詳細 — AI クレジット、トークン、モデル呼び出し。
- DeepSeek: 残高、任意の月間予算、日別・モデル別の推定支出、そして Web 検索の回数。
- Claude API: 今日と今月のモデル別の推定支出、そして任意の月間上限のバー。
- Cursor と Grok にも専用のカードがあり、同じパネルから情報が届きます。
- 数値はワーカー自身の報告とプロバイダーのクォータ API から取得し、作業に合わせて更新されます。

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-claude-mobile.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-claude-mobile.png?v=0.9.47"><img src="https://oar.sh/assets/shots/usage-claude-mobile.light.png?v=0.9.47" alt="スマートフォンで表示した OAR の使用状況モーダル、Max プランの Claude カード: 週間の上限が 41 パーセント、週間 Fable が 23 パーセントで、その下に直近 30 日分として、API 価格での日ごとの利用額をモデル別に積み上げたグラフと、モデルごとの金額と割合を示す内訳が表示されている" width="300"></picture></a><br><sub>スマートフォンで見る Max プランの Claude — 週間の上限の 41%、週間 Fable の 23% を使用。直近 30 日の利用額も API 価格で、日ごと・モデルごとに。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-copilot-compact.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-copilot-compact.png?v=0.9.47"><img src="https://oar.sh/assets/shots/usage-copilot-compact.light.png?v=0.9.47" alt="スマートフォンで表示した OAR の使用状況モーダル、Pro+ プランの GitHub Copilot カード: AI クレジットは 3,900 中 2,418 を使用、チャットと補完は無制限で、その下に直近 30 日分として、日ごとのトークン数をモデル別に積み上げたグラフと、モデルごとのトークン数と割合を示す内訳が表示されている" width="300"></picture></a><br><sub>Pro+ プランの Copilot — AI クレジットは 3,900 中 2,418 を使用。直近 30 日のトークン数も、日ごと・モデルごとに。</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-deepseek.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-deepseek.png?v=0.9.47"><img src="https://oar.sh/assets/shots/usage-deepseek.light.png?v=0.9.47" alt="OAR の使用状況モーダル、DeepSeek のカード: 開始時の残高 $25.00 のうち $6.60 を使用、月間予算 $10.00 のうち $3.60、DeepSeek Flash と DeepSeek V4 Pro の日別支出を示す 30 日間のグラフ、キャッシュヒット・キャッシュミス・出力に分けた支出、そして検索 6 回を数える Search 行のあるモデル別の推定支出"></picture></a><br><sub>DeepSeek — 開始時の残高に対する現在の残高、月間予算、日別・モデル別の支出、そして Web 検索の回数まで。</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/context-window.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/context-window.png?v=0.9.47"><img src="https://oar.sh/assets/shots/context-window.light.png?v=0.9.47" alt="OAR のコンテキスト使用状況モーダル: 1M のコンパクション枠のうち 318.4k トークンを使用。内訳はシステムとツール、メッセージ、空き容量、自動コンパクト用の予約分で、自動コンパクト枠のスライダーと、思考および思考テキストの切り替えがある"></picture></a><br><sub>コンテキストウィンドウも — Claude が思考するかどうか、その思考を読むかどうかも選べます。</sub></td></tr>
</table>

ひとつだけ、はっきりお伝えします。これは請求明細ではありません。クォータの数値はプロバイダーから取得していますが、セッションコストは OAR がトークン数からクライアント側で算出した推定値です。請求書ではなく、目安としてご覧ください。

<a id="quickstart"></a>

## クイックスタート

1. すでに使っているプロバイダーの CLI が少なくとも 1 つ必要です（Copilot、Claude、Cursor、Grok のいずれか、または OpenAI、DeepSeek、Claude Console の API キー）。Linux と macOS ではほかに何も要りません。Windows では <strong>Node.js ≥ 22.13</strong> も必要です。
2. ワンライナーを実行します。Linux と macOS では、これから行う内容を表示し、一度だけ確認を求めます。お使いの Node.js が十分に新しければそれを使い、そうでなければ OAR 専用の Node.js をダウンロードしてから、<code>@oar-sh/oar</code> をホームディレクトリにインストールします。root 権限は一切要りません。macOS での動作はまだテストしていません。
3. インストーラーは設定ファイルを書き出し、リレートークンを作って 1 回だけ表示します（パスワードマネージャーに保管してください）。続いてリレーを起動し、リレーの URL と QR コードを表示します。開けばすぐに使えます。systemd がユーザーセッションを動かしている環境では、リレーはサービスとして動き、再起動後も自動で立ち上がります。Windows では、インストーラーが <code>oar setup</code> に処理を引き継ぎ、アクセス範囲とポートを尋ねて、新しいトークンを 1 回だけ表示します。そのあと <code>oar start</code> でリレーを起動してください。
4. オプション（既定ではオフ）: スマートフォンから直接つなぐための LAN アクセスは <code>oar setup</code> で有効にできます。ネットワークの外からアクセスするためのトンネルは設定ファイルで指定し、あなたがインストールした <code>cloudflared</code> を使います。その後は <code>oar</code> だけでメニューが開き、起動、停止、再起動、状態、URL、サービスを選べます。

続きはドキュメントの <a href="https://github.com/oar-sh/oar/wiki/%E5%88%9D%E5%9B%9E%E8%B5%B7%E5%8B%95-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29">初回起動</a> へ — サインイン、スマートフォンでリレーを開く方法、そしてその先のすべてを説明しています。

<a id="security"></a>

## セキュリティについて、率直に

OAR はあなたのハードウェア上で動き、既定では localhost にのみバインドします。リレートークンはローカルで生成され、1 回だけ表示されたあとはハッシュとしてのみ保存されます。エージェントは専用のトークンを受け取りますが、それではあなたの質問に答えることも設定を変えることもできません。各ブラウザーはサインアウトさせられるセッションを持ちます。リモートアクセスはオプトインで、あなたが管理するトンネルを経由します。ひとつだけ、はっきり認識しておいてください。リレーするエージェントは、あなたのユーザー権限で動作します。OAR が広げるのは手の届く範囲であって、サンドボックスを提供するわけではありません。

<a id="faq"></a>

## よくある質問

**Copilot のサブスクリプションは必要ですか？**<br>
いいえ。ランタイムが 1 つあれば十分です。OAR は、すでにお持ちのエージェントをそのままリレーします。

**作業中のエージェントにメッセージを送れますか？**<br>
はい。Claude と Copilot では、送信した内容はターンの終了を待たずに、実行中のターンに加わります。エージェントが質問への回答を待っている場合は、メッセージはキューに入り、回答の直後に処理されます。

**Windows で動きますか？**<br>
はい。リレーは Windows、macOS、Linux で動作し、ブラウザー側はどこでも動きます。

**OAR は私のコードをどこかに送信しますか？**<br>
OAR 自体は何も送信しません。コードが送られるのは、あなたが呼び出したモデルプロバイダーだけで、各プロバイダーの CLI から使う場合とまったく同じです。

**アップデートの仕組みは？**<br>
確認はオプトインです。設定で有効にするか「Check now」を押すまで、リレーはどこにも接続しません。新しいバージョンが表示されたら、タップして更新します。再起動するのは、ターンの途中のエージェントがいないときだけです。自動で更新されることはありません。

**VPS やホームラボで動かせますか？**<br>
はい。Node が動く場所ならどこでも動きます。リレートークンはパスワードマネージャーに保管し、ポートを開放するよりトンネルを使ってください。

---

<sub>このページは <a href="https://oar.sh/ja/">oar.sh/ja/</a> のコピーです。ここでの変更は上書きされます。</sub>
