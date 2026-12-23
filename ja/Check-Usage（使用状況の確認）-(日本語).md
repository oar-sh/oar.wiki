<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Check-Usage) · [Deutsch](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29) · **日本語** · [简体中文](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**Check Usage**（使用状況の確認）が答える問いは 1 つです。各プロバイダーのプランがどれだけ残っていて、いつ補充されるかです。プロバイダーごとに 1 つのタブがあり、上限のメーター、そのリセット時刻、その下に折りたたまれた詳細があります。長い作業を始める前や、ターンが拒否された理由を確かめるときに使います。1 つの会話のコンテキストウィンドウがどれだけ埋まっているかを表示する **🧠** ボタンとは別物です。[コンテキストウィンドウ](https://github.com/oar-sh/oar/wiki/%E3%82%B3%E3%83%B3%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。

<a id="open"></a>

## 開き方

[会話のヘッダー](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#icons)の **📊** をクリックします。ツールチップは *Check usage*（使用状況の確認）です。<kbd>0.9.21 で追加</kbd> ヘッダーに表示する余地がないときは、代わりに [`︙` メニュー](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#menu)で **📊 Check Usage** を選びます。会話を開いているかどうかにかかわらず使えます。[共有された読み取り専用ビュー](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#viewer)にはありません。ダイアログのタイトルは **Plan usage**（プランの使用状況）です。サブタイトルには、メーターを報告しているプロバイダーの数と次のリセットが表示されます。例：`3 providers
reporting · next reset in 2 h 10 min`。

タブは次の順に並びます。

| タブ | 表示 |
|---|---|
| **Copilot** | <kbd>0.9.30 で追加</kbd> Copilot がオンの間 |
| **Claude** | 常に |
| **Claude Cloud** | Claude Cloud がオンの間のみ |
| **Claude API** | <kbd>0.9.18 で追加</kbd> Claude API キーが保存されている間。Claude API がオフでも表示されます |
| **Cursor** | 常に |
| **Grok** | Grok がオンの間のみ |
| **DeepSeek** | <kbd>0.9.17 で追加</kbd> DeepSeek がオンの間のみ |
| **OpenAI images**（OpenAI の画像） | <kbd>0.9.25 で追加</kbd> OpenAI のキーが保存されている間、または今月の画像のターンに費用が発生しているとき |

ダイアログは、開いている会話のタブで開きます。Claude Cloud のチャットなら **Claude Cloud**、Claude API のチャットなら **Claude API**、<kbd>0.9.25 で追加</kbd> 画像チャットなら **OpenAI images** で開きます。会話を開いていないとき、または会話のプロバイダーにタブがないとき（自分のキーで使う OpenAI のチャット、Claude Cloud がオフの間の Claude Cloud のチャット）は、最初のタブの **Copilot** で開きます。[OpenAI](#openai) を参照してください。

<a id="card"></a>

## カードの読み方

各カードには、タイトル、バッジ、メーター、詳細を収めた折りたたみセクションがあります。メーターは、割合付きのバー、`120 of 1500 used · 1380 left` のような行、リセットまでのカウントダウン（`resets in 3 d 4 h`、14 日より先なら日付）で構成されます。完全に終了するクレジットでは、`resets` の代わりに `expires` と表示されます。バーは 50% 未満では緑で、50% と 75% で色が変わり、90% で赤になります。推定値のメーターには小さな *estimated*（推定）の印が付きます。上限が近いときは、プロバイダー自身の警告の語が付きます。カードの最後には `Updated <date> <time> UTC` の行があり、プロバイダー自身の使用状況ページまたは課金ページへのリンクがあります。

バッジはカードの種類を示します。

| バッジ | 意味 |
|---|---|
| プラン名 | プロバイダーが報告するプランです。ライブのバーがない Cursor では **Manual allowance**（手動の枠）と表示されます。 |
| **Live**（ライブ） | プロバイダーのアカウントから読み取った値です |
| **Cached**（キャッシュ済み） | 以前のターンの読み取り値を再表示しています |
| **From last turn**（直近のターンから） | 数値は、このプロバイダーの直近のターンが書き込んだものです |
| **Estimated**（推定） | 入力した数値をもとに OAR が算出した値です |
| **Partial**（一部）、**Unavailable**（利用不可）、**Not configured**（未設定）、**Error**（エラー） | カードの一部または全部を埋められませんでした。理由はタイトルの下の行に表示されます |

**Updated**（更新済み）の時刻は、メーターの元になった読み取りの時刻です。例外が 2 つあります。Cursor では OAR が最後に計上したターンの時刻、Grok では最後に記録したターンの時刻で、ライブのバーが表示されていても同じです。報告するものがないカードには時刻がありません。

<a id="charts"></a>

## すべてのタブのグラフ <kbd>0.9.28 で追加</kbd>

メーターの下、トークンのセクションの前に、各タブには、このリレーでそのプロバイダーのターンにかかった費用または実行した量が描かれます。モデルごとに積み上げた 1 日 1 列の**日別のグラフ**と、同じ期間の**モデル別の内訳**です。モデル別の内訳は 1 本の帯をすべてのモデルに切り分けたもので、各部分の長さはそのモデルの割合に比例し、その下に各モデルの値と割合が多い順に並びます。どちらも[トークンのセクション](#tokens)と同じ記録から、リレーの日付で作られます。

<a href="https://oar.sh/assets/shots/usage-charts.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-charts.png?v=0.9.46"><img src="https://oar.sh/assets/shots/usage-charts.light.png?v=0.9.46" alt="OAR の Check Usage の Claude タブ。7 日、30 日、90 日の選択欄の下に、API 価格での使用量をモデルごとに積み上げた日別のグラフがあり、最も多い日、合計、各モデルの合計が示されている。その下には 1 本の帯にまとめたモデル別の内訳があり、すべてのモデルが金額と割合とともに並んでいる"></picture></a>

グラフの上にある **Window**（期間）で、直近 **7 days**（7 日間）、**30 days**（30 日間）、**90 days**（90 日間）のどれを表示するかを選びます。最初は 30 日間です。選択はすべてのタブに適用され、このブラウザーに記憶されるので、更新、開き直し、再読み込みの後も保たれます。

タブが何をグラフにするかは、プロバイダーが何を報告するかによります。

| タブ | グラフ | 表示する内容 |
|---|---|---|
| Claude API、Grok、OpenAI Image | **Daily spend**（日別の支出）、**Where the money goes**（支出の内訳） | 金額です。キーについての Claude Code の推定、Grok のエージェントがターンごとに報告する費用、画像の呼び出しごとの OAR の推定です |
| Claude、Claude Cloud | **Daily use at API prices**（API 価格での日別の使用量）、**Where it would go at API prices**（API 価格での内訳） | API 価格での Claude Code の数値です。サブスクリプションでは、この金額は請求されません |
| Copilot、Cursor | **Daily tokens**（日別のトークン）、**Where the tokens go**（トークンの内訳） | トークンです。これらのプロバイダーはターンごとの費用を報告しないためです。新規の入力、出力、キャッシュの書き込み、キャッシュの読み取りを示します |
| DeepSeek | 専用のグラフ | [DeepSeek の使用状況カード](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#usage-card)を参照してください |

- 各グラフのタイトルには期間が入ります。例：*Daily spend, last 30 days*。どのグラフにも、その下に同じ数値の **As a table**（表で表示）があります。
- どちらのグラフにもすべてのモデルが表示されます。モデルの色は 90 日間の順位で決まり、両方のグラフで同じで、どの期間でも変わりません。8 色を使い、それ以降は灰色になります。**Other models**（その他のモデル）にまとめられるモデルはありません。
- 日別のグラフの上の行には最も多い日と期間の合計が、凡例には各モデルの合計が示されるので、ツールチップを開かなくても数値がわかります。狭い画面では列が高くなります。
- ターンのない日は空の列になります。料金のないトークンは注記に名前が示され、$0 として描かれることはありません。ターンに費用がまったく含まれていない費用のタブでは、トークンをグラフにし、その理由を示します。
- グラフにするものがない期間では、たとえば *Nothing to chart in the last 7 days.* と表示されるので、より長い期間を選べます。90 日間に何もないタブには、グラフがありません。
- Copilot タブには、自分の OpenAI キー用のもう 1 組のグラフがあり、タイトルは *… — own OpenAI key* です。
- 集計は 0.9.20 から始まったため、2027 年 1 月下旬までは 90 日間の一部が空になります。注記には、そのタブがいつから集計しているかが示されます。

<a id="tokens"></a>

## すべてのタブのトークン <kbd>0.9.20 で追加</kbd>

どのタブにも、このリレーでそのプロバイダーのターンが使ったトークンが、2 つのセクションに表示されます。どちらもダイアログを開いたときに開いています。

- **Tokens**（トークン）：**Today**（今日）、**This month**（今月）、**All time**（全期間）。それぞれ、入力のうちキャッシュが提供した割合も示します。例：`45% of input from the cache`。
- **Tokens by model, this month**（モデル別のトークン、今月）：モデルごとに 1 行で、そのモデルの今日と全期間の合計も横に示します。

どの数値も同じように分けて表示されます。

```text
in 1.2M · out 340k · cache w 1.1M · cache r 45.3M
```

| 部分 | 数えるもの |
|---|---|
| `in` | 新規の入力：キャッシュから来なかった入力 |
| `out` | 出力 |
| `cache w` | キャッシュの書き込み：プロバイダーのキャッシュに書き込まれた入力 |
| `cache r` | キャッシュの読み取り：キャッシュが提供した入力 |

プロバイダーが報告しない数値は `—` と表示され、セクションの下の注記にその理由が示されます。例：「OpenAI does not report cache writes.」。一部のターンがその数値を報告しなかったことが示される場合もあります。`0` は、常にプロバイダーがゼロを報告したことを意味します。注記には、タブがいつから数えているかも示されます。日と月は、リレーの時計とタイムゾーンに従います。それ以降にそのプロバイダーのターンが 1 つも実行されていないタブには、トークンのセクションはありません。

モデルは、タブがほかの場所で使っているのと同じ名前で表示されます。日付付きと日付なしの Claude の ID のように、同じ名前を持つ 2 つのモデル ID は 1 行にまとめられ、トークンは合算されます。行をポイントすると ID が表示されます。

Copilot タブでは、自分の OpenAI キーで実行したターンは独立したグループになり、**Tokens — own OpenAI key**（トークン、自分の OpenAI キー）と **Tokens by model, this month — own OpenAI key**（モデル別のトークン、今月、自分の OpenAI キー）に表示されます。プランの数値と混ざることはありません。Claude API と DeepSeek のタブでは、0.9.20 へのアップグレード前の日が 1 回だけコピーされます。そのときキャッシュの書き込みは `in` に含まれ、注記にはそれがいつまでかが示されます。

数え始めるのは、リレーのセッションワーカーが 0.9.20 で動き始めたときです。チャットを削除すると、そのチャット自身のトークンの記録も消えますが、日ごとの合計は残ります。2 つのターンの間に終わる Copilot のコンパクト化と、新しいプロセスで再開した Claude のチャットの最初のターンでサブエージェントが使った分は、数えられません。**ℹ️ About OAR**（OAR について）には、各プロバイダーの全期間のトークンが表示されます。[会話メニュー](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#about)を参照してください。

<a id="refresh"></a>

## 再読み込みと数値の鮮度

ダイアログは、すべてのプロバイダーを待つわけではありません。前回表示した読み取り値をすぐに表示し（ブラウザーのタブを閉じるまでブラウザーが保持します）、開いているタブのプロバイダーだけをライブで読み取ります。回答が届くまで、カードのタイトルの横に `updating…` と表示されます。リレーに以前の回答がないプロバイダーも、一度読み取られます。

- 上部の **Refresh**（再読み込み）は、開いているタブをライブで読み取ります。ほかは何も再読み込みしません。
- 別のタブに切り替えると、そのプロバイダーの読み取り値が 1 分より古い場合はライブで読み取ります。
- 開いていないタブには、そのプロバイダーについてリレーが最後に受け取ったライブの回答が表示されます。そのため、まだ見ていないというだけでカードが空になることはありません。

ライブの読み取りに失敗すると、カードは手元にある値に切り替えます（ある場合）。

- **Claude**：直近の Claude のターンの読み取り値です。`Live account usage
  could not be read, so this is the reading of the last Claude turn.` と理由が表示されます。読み取りは 3 秒で打ち切られます。
- 課金の詳細がない **Copilot**：`Detailed billing data unavailable` と理由が表示され、メーターは残ります。割り当て自体を読み取れない場合、カードは理由とともに **Error** を表示し、以前の割り当ては表示しません。
- **Claude Cloud**、**Cursor**、**Grok**：OAR が自分で数えた支出です。
- **DeepSeek**：最後に読み取った残高とその時刻、および OAR が自分で数えた支出です。

表示するものがないカードは、タイトルの下の行に理由を示し、**Error**、**Unavailable**、**Not configured** のいずれかのバッジが付きます。

<a id="by-provider"></a>

## プロバイダー別

<a id="copilot"></a>

### GitHub Copilot

<kbd>0.9.30 で追加</kbd> このタブは、Copilot が[オン](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#switch)の間にあります。オフの間、リレーは Copilot アカウントから何も読み取りません。

カードは、Copilot アカウントの割り当てを読み取ります。リレーの環境に `GH_TOKEN` または `GITHUB_TOKEN` が設定されていればそれを使い、なければリレーのマシンでの `gh` のサインインを使います。バッジは、GitHub が報告するプラン名と **Live** です。タブを再読み込みするたびにライブで読み取るため、**Cached** が付くことはありません。

| メーター | 内容 |
|---|---|
| **AI credits**（AI クレジット）または **Premium requests**（プレミアムリクエスト） | プランの従量制の割り当てです。ラベルは、GitHub がそのプランで計測する単位に従います。 |
| **Plan quota**（プランの割り当て） | プラン自体の枠で、単位は同じです |
| **Chat & completions**（チャットと補完） | 小さめのメーターです。無制限のときは `Included with your plan` と表示されます。 |

各メーターには、使用量、枠、残り、リセット日が表示されます。GitHub は暦日を報告し、OAR はそれを UTC の午前 0 時から数えます。

折りたたみセクションには次の内容が加わります。

- **Billed usage this period**（今期の課金対象の使用状況）、**By model**（モデル別）、**By product**（製品別）：その期間の費用をドルで示します。GitHub のトークンに個人の課金情報を読む権限がある場合にだけ表示されます。通常の `gh` のトークンには権限がないことが多いですが、これらがなくてもメーターは完全です。
- **Last SDK worker turn**（直近の SDK ワーカーのターン）：その 1 ターンが使った AI クレジット、入力・出力・コンテキストのトークン、モデル呼び出し、超過分を、モデルと取得からの経過時間とともに示します。1 ターン分の数値で累計ではなく、7 日後に消えます。

Copilot の各返信の下の行（`+N` クレジット、`month N% left`）はその 1 ターンのものです。カードはアカウントの現在の状態です。[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#usage) を参照してください。

<a id="claude"></a>

### Claude

Claude カードには、Claude のサブスクリプションの上限がメーターとして表示されます。

| メーター | 内容 |
|---|---|
| **Current session (5 h)**（現在のセッション、5 時間） | 5 時間の枠。Claude があなたのアカウントについて報告する場合だけ |
| **Weekly limit**（週間上限） | プラン全体の週間の枠 |
| **Weekly**（週間）とモデル名または製品名。たとえば **Weekly Fable**（週間 Fable）、**Weekly Sonnet**（週間 Sonnet）、**Weekly Opus**（週間 Opus）、**Weekly (OAuth apps)**（週間、OAuth アプリ） | プランにある場合の、モデル別・製品別の週間の枠 |
| **Extra usage credits**（追加使用量のクレジット） | 追加使用量の支出を月間上限と比べたもの、または `Extra usage is disabled for this account` |

各メーターには、その枠をどれだけ使ったかと、いつリセットされるかが、たとえば *57% used · resets in 2 d 6 h*（57% 使用済み · 2 日 6 時間後にリセット）のように表示され、割合は名前の横に示されます。カードのタイトルの下には、サインインしている Claude アカウントが表示されます（[ダイアログに表示されるあなたの情報](#privacy)を参照）。折りたたみセクションには、コスト、API と実時間、変更行数を示す **Latest session totals**（最新セッションの合計）、トークン付きの **By model (session)**（モデル別、セッション）、過去 24 時間と 7 日間の **What is driving usage**（使用状況の内訳）が表示されます。最後のものはおおよその値で、リレーのマシン上のトランスクリプトだけから数えています。<kbd>0.9.32 で追加</kbd> この集計は時間がかかるため、ターンが終わるたびに行うことはなくなりました。リレーが最大で 30 分に 1 回、Claude のワーカー 1 つに、専用の Claude Code プロセスで集計させます。カードはその結果を最大 1 時間保持します。

情報源は 2 つあり、どちらを見ているかはバッジでわかります。

- **直近のターン。** Claude Cloud がない場合、数値は Claude のターンの終わりにライブのセッションから読み取られます。リレーが数値を更新するために隠れたターンを始めることはないので、読み取り値は最後の Claude のターンの時点のもので、バッジは **Cached** になります。最初のターンの前は、まだ使用状況が取得されていないとカードに表示されます。API キーやサードパーティのプロバイダーでサインインしたセッションにはプランの上限がなく、セッションのコストだけが表示されます。<kbd>0.9.32 で追加</kbd> 読み取りがタイムアウトした、または答えに枠が欠けていたために、すべての上限を読み取れなかったターンでは、その前のターンのバーが残ります。そのようなバーは、どれだけ古いかを示す注記とともに、その枠がリセットされるまで残ります。リセットを過ぎたバーは描かれません。サインインにプランの上限がない、または別のプランであることを示す読み取り値は、すぐにバーを置き換えます。バーのないカードには、その理由が表示されます。
- **Live** <kbd>0.9.7 で追加</kbd>。[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) がオンの場合、ダイアログが Claude タブまたは Claude Cloud タブを読み取るときに、ターンを介さずにアカウントから上限を読み取ります（1 分間保持）。カードには **Live** バッジ、上限が近いときのプロバイダーの警告の語、Claude Code、チャット、その他の製品が週に占める割合を示す **This week by product**（今週の製品別）、および組織に **Prepaid credits**（前払いクレジット）がある場合はその値が付きます。上限のリセットは claude.ai にだけ表示されます。カードにはそこへのリンクがあります。

上限に達したターンは一時停止し、リセット後に続行します。[使用量の上限に達したとき](https://github.com/oar-sh/oar/wiki/%E4%BD%BF%E7%94%A8%E9%87%8F%E3%81%AE%E4%B8%8A%E9%99%90%E3%81%AB%E9%81%94%E3%81%97%E3%81%9F%E3%81%A8%E3%81%8D-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。

<a id="claude-cloud"></a>

### Claude Cloud

**Claude Cloud** タブは、[**Settings → Providers → Claude Cloud**](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#providers)（設定 → プロバイダー → Claude Cloud）の **Enable Claude Cloud for New
Chat**（新しいチャットで Claude Cloud を有効にする）スイッチがオンの間だけ表示されます。このスイッチは、リレーが Claude CLI のサインインでアカウントの数値を読み取ることも許可します。[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#usage) を参照してください。

カードには次の内容があります。

- アカウントが保有するドル建てのクレジットごとのメーター：使用量、残り、有効期限。
- **Cloud spend (OAR sessions)**（クラウドの支出、OAR のセッション）：Anthropic がクラウドセッションごとに報告するコストを、このリレーにまだあるクラウドの会話について合計したもの。クラウドのチャットからダイアログを開くと、折りたたみセクションにはそのチャット自体のコストも表示されます。
- **Latest cloud session report**（最新のクラウドセッションレポート）：報告されたコストと時間、およびトークン付きの **By model
  (latest cloud session report)**（モデル別、最新のクラウドセッションレポート）。

これらは Anthropic が報告するコストで、請求書ではありません。ほかの場所で開始したセッションは数えられません。提供されているがまだ受け取っていないクレジットは、claude.ai へのリンクとともに示されます。クラウドのターンはまずクラウドのクレジットを使い、クレジットがなければ Claude タブの Claude の上限に計上されます。アカウントを読み取れない場合、カードには `The account usage could not be
read, so a cloud credit is not shown.` と表示され、把握している支出は残ります。

<a id="claude-api"></a>

### Claude API <kbd>0.9.18 で追加</kbd>

**Claude API** タブは、[**Settings → Providers
→ Claude API**](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#api-key)（設定 → プロバイダー → Claude API）にキーが保存されている間、Claude API がオフでも表示されるので、その月の支出を確認し続けられます。このカードは金額を扱います。このリレーのキーでのターンに、今日と今月どれだけ費用がかかったかの推定をモデル別に示し、上限を設定している場合は **Monthly cap**（月間上限）のバーを表示します。<kbd>0.9.20 で追加</kbd> トークンは、キャッシュの書き込みを分けて[トークンのセクション](#tokens)に表示されます。数値は Claude Code 自身の料金表による推定です。実際の数値と残高は、カードの **Console billing**（Console の課金）からリンクされている Console の課金ページにあります。Claude Code が料金を知らないモデルは $0 ではなく `no price known` と表示されます。バッジは **From last turn** です。

カードのすべての項目は、[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#usage-card) で[月間上限](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#monthly-cap)とあわせて説明しています。

<a id="cursor"></a>

### Cursor

Cursor はプランに含まれる内容を OAR に伝えないため、カードには情報源が 2 つあり、どちらを使ったかを表示します。設定、プール、トークンについては [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#usage) で説明しています。Cursor がオフの間、カードには `Cursor is not enabled in provider settings.` と表示されます。

- **OAR が記録した支出（推定）。** 各ターンの後、OAR はエージェントの課金対象の支出を現在の課金サイクルに記録します。実行したモデルに応じて、**Cursor Models**（Cursor モデル）または **Other Models** のプールに振り分けます。3 つ目の **Unclassified**（未分類）は、OAR が振り分けられない支出があるときだけ表示されます。プールに月間の枠を入力していれば、メーターは使用量と残りを示し、入力していなければ支出だけを示します。メーターはモデルの生のコストを測ります。折りたたみセクションには Cursor が実際に請求した額が表示され、プランに含まれる利用では $0.00 になることがよくあります。バッジは **Manual allowance** と **Estimated** で、カードは正確な情報源である Cursor の Spending ダッシュボードにリンクしています。
- **ダッシュボードから取得するライブのプランバー。** ダッシュボードのセッショントークンがあると、カードには Cursor からライブで読み取った **Plan usage (total)**（プランの使用状況、合計）、**Auto + Composer**、**API** のバー、プラン名のバッジ、プランに含まれる支出とオンデマンドの支出を示す **Plan (live)**（プラン、ライブ）セクション、サイクルの実際の日付が加わります。バッジは **Live** になり、プールのメーターは補助的な表示に下がります。Cursor がトークンを拒否した場合、またはトークンが見つからない場合は、カードにそう表示され、推定に戻ります。

<a id="grok"></a>

### Grok

**Grok** タブは、Grok がオンの間だけ表示されます。設定は [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#usage) にあります。

- **Weekly plan usage**（週間のプラン使用状況）は、リセット時刻付きのライブの割合で、リレーのマシンでの Grok CLI のサインインを使って読み取ります。アカウントが報告する場合は、製品ごとの割合も表示されます。別の期間のプランでは **Plan usage** と期間が表示されます。CLI のサインインがない場合、またはアカウントがそのような数値を報告しない場合、バーは表示されません。<kbd>0.9.32 で追加</kbd> その場合、カードにはその理由が、最後に試した日時とともに表示されます。リレーで Grok にサインインしていない、xAI がこのサインインからのリクエストを拒否した（サブスクリプションがないか、サインインの期限切れである可能性が高い）、リクエストが失敗またはタイムアウトした、xAI が OAR の知らない形式で答えた、のいずれかです。
- **Estimated monthly spend**（推定月間支出）は、**Settings → Providers → Grok**（設定 → プロバイダー → Grok）で **Monthly allowance
  (USD)**（月間の枠、USD）を入力すると表示されます。OAR 自身が集計した Grok のターンを予算と比べ、推定であることが示されます。Grok はドル建ての残高を報告しません。ライブの数値が表示されていないとき、バッジは **Estimated** になります。
- **Latest turn**（直近のターン）と **By model (last turn)**（モデル別、直近のターン）は、エージェントによる直近のターンの報告から取得します。コスト（推定）、モデル、トークン、API の時間です。**Current
  cycle (local)**（現在のサイクル、ローカル）は、課金のリセット以降のこのリレーの Grok のターンを合計します。

ライブの数値もターンもまだない場合、カードには Grok の使用状況がまだ取得されていないと表示されます。

<a id="deepseek"></a>

### DeepSeek

<kbd>0.9.17 で追加</kbd> **DeepSeek** タブは、DeepSeek がオンの間だけ表示されます。このカードは上限ではなく金額を扱います。保存したキーで読み取ったアカウントの残高と、このリレーの DeepSeek のターンにかかった費用を表示します。費用は、DeepSeek が公開している料金から OAR が推定します。同じキーでほかの場所から行ったターンは数えられません。カードには、残高のバー、[Window](#charts) の選択欄で選んだ直近 7 日間、30 日間、90 日間の日別の支出 <kbd>0.9.28 で追加</kbd>、モデルごとの支出の内訳、予算を設定した場合は月間予算のバーが表示されます。DeepSeek の使用状況ページとチャージのページへのリンクがあります。DeepSeek の設定タブで取り込んだ使用状況エクスポートの対象日については、推定の代わりに DeepSeek 自身の数値が表示されます。[使用状況のエクスポートを取り込む](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#import-usage-export)を参照してください。

カードのすべての項目は、[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#usage-card) で、[月間予算](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#monthly-budget)、[初期残高](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#starting-balance)、[推定](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#estimate)の算出方法と含まれないものとあわせて説明しています。

<a id="openai"></a>

### 自分のキーで使う OpenAI

自分のキーで使う OpenAI には専用のタブがありません。OAR はその支出を計測せず、支出はプロバイダー自身のダッシュボードに表示されます。<kbd>0.9.20 で追加</kbd> トークンは **Copilot** タブの **Tokens — own OpenAI key** の下に表示されます。[トークン](#tokens)を参照してください。OpenAI のチャットから開くと、**Check
Usage** は最初のタブの **Copilot** で開き、ほかのタブに切り替えられます。OpenAI のターンでは、返信の下に使用状況の行もありません。[OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) を参照してください。

<a id="openai-images"></a>

### OpenAI の画像 <kbd>0.9.25 で追加</kbd>

OAR が算出した、このリレーでの[画像のターン](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#image-costs)の費用と、リレーの[1 日の上限](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#daily-cap)です。1 日はリレーのローカルの日付で区切ります。

- **Today**：今日の支出を上限に対して示すバーです。実行中の画像のターンも含み、80% の位置に印があります。上限がない場合、カードには `No daily cap is set for OpenAI images on this relay.` と表示されます。
- **This month** と **Daily cap**（1 日の上限）。上限が 0 の場合は *No cap*（上限なし）と表示されます。
- **In progress**（進行中）、**Estimated**、**Unknown price**（価格不明）：該当するものがあるときに表示されます。それぞれ、いま実行中の試行、OpenAI が使用量を報告しなかったため推定で計上した試行、OAR に価格のないモデルの試行です。
- **Past the cap today**（今日の上限超過）：*Not allowed*（許可なし）です。今日は上限を超えて画像のターンを許可した後は *Allowed since 14:05*（14:05 から許可）のようになります。
- **This chat**（このチャット）：画像チャットから開いたときに、そのチャットの画像にかかった費用を示します。
- 80% 以降は `Today's OpenAI image spend: USD 4.10 of 5.00.` のようなメッセージが表示され、上限に達すると、それが何を意味するかも表示されます。

カードのタイトルの横には、**Cap reached**（上限に到達）または **Allowed today**（今日は許可済み）のバッジが付きます。カードは、画像のターンが終わるたびに、再読み込みしなくても更新されます。カードの **OpenAI usage**（OpenAI の使用状況）のリンクは、OpenAI 自身の使用状況ページを開きます。そこには、そのキーのすべてのリクエストが載っています。

<a id="summary"></a>

### まとめ

| プロバイダー | 数値の出どころ | 追加の設定 |
|---|---|---|
| GitHub Copilot | アカウントのライブの割り当て。詳細として直近の SDK のターン | GitHub のサインイン（`gh`）または `GH_TOKEN` / `GITHUB_TOKEN`。課金対象の使用状況のセクションには、課金情報を読めるトークン |
| Claude | 直近の Claude のターン。Claude Cloud がオンならアカウントからライブで取得 | ライブの上限には Claude Cloud のスイッチ |
| Claude Cloud | アカウントのライブのクレジット。クラウドのチャットについて Anthropic が報告するコスト | Claude Cloud のスイッチ |
| Claude API | このリレーのキーでのターンについての Claude Code の推定 | API キー。そのバーが必要なら Claude API タブで月間上限 |
| Cursor | 入力した枠に対する、OAR 自身の集計による推定。ダッシュボードのトークンがあればライブのバー | プールの枠。Cursor アプリのないホストではトークン |
| Grok | アカウントが報告する場合はライブの週間のプラン使用状況。直近のターン。予算に対する推定 | Grok CLI のサインイン。推定には月間の枠 |
| DeepSeek | アカウントのライブの残高。DeepSeek の料金から算出した、このリレーの DeepSeek の支出の推定。取り込んだ使用状況エクスポートの対象日は DeepSeek 自身の数値 | API キー。そのバーが必要なら DeepSeek タブで月間予算と初期残高 |
| OpenAI（自分のキー） | トークンのみ、Copilot タブに表示 | なし |

<a id="privacy"></a>

## ダイアログに表示されるあなたの情報

画面共有中にダイアログが表示されることもあるため、ここでは表示されるあなたの情報をすべて挙げます。

> [!WARNING]
> **Claude カードにはメールアドレスが表示されます**
>
> Claude カードのタイトルの下には、リレーのマシンでの Claude のサインインのメールアドレスとプランが表示されます。例：`you@example.com · max`、または `Not logged in`。Claude カードが読み取られると表示されるので、そのタブを開いている間は常に画面に出ています。画面を共有する前に、ダイアログを閉じるか別のタブに切り替えてください。

- **プラン名。** 各カードのバッジには、GitHub Copilot、Claude、Cursor のプランなど、プロバイダーが報告するプランが表示されます。
- **支出と使用状況。** 金額、クレジット、割合、モデル名、トークン数、Claude Cloud ではこのチャットのコスト、DeepSeek ではアカウントの残高です。Claude API のカードに残高は表示されません。Claude の前払いクレジットは組織のものです。
- **それ以外は表示されません。** API キー、サインインのトークン、セッショントークンを表示するカードはなく、GitHub や xAI のアカウント名を表示するカードもありません。Cursor のダッシュボードのトークンと Claude CLI のサインインはリレーにとどまります。

すべての数値は、リレーが使うアカウントのものです。推定はこのリレーで実行したターンだけを数えます。ライブのバーはアカウント全体のものです。

<a id="agents"></a>

## エージェントから見えるもの

エージェントは、[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#usage) の `usage` アクションで同じ数値を読み取れます。自分のリレーでも、[ペアリングした](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)リレーでも使えます。プロバイダーごとのステータス、プラン名、メーター（使用量、枠、残り、使用率、リセット時刻）、カードのメッセージと注記、折りたたみセクションの行、そこで Claude の使用量の上限によってターンが一時停止しているかどうかです。すべてのプロバイダーをライブで問い合わせるため、数秒かかることがあります。

エージェントが受け取る情報は、あなたが見るものより少なくなります。アカウント名、メールアドレス、リンクは見えないので、Claude のアカウントの行がエージェントに届くことはありません。アドレスや長いトークンのような文字列を含むテキストでは、その部分が `[address]` または `[hidden]` に置き換えられます。設定されていないプロバイダーは、そのステータスで返されます。各テキストは 300 文字で切り詰められ、返答に含まれるのは最大で 12 のプロバイダー、プロバイダーごとに 12 のメーター、8 つの詳細セクションです。

---

<sub>このページは <a href="https://oar.sh/ja/docs/usage/check-usage/">oar.sh/ja/docs/usage/check-usage/</a> のコピーです。ここでの変更は上書きされます。</sub>
