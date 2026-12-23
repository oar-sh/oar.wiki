<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/ask_user) · [Deutsch](https://github.com/oar-sh/oar/wiki/ask_user-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/ask_user-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/ask_user-%28FR%29) · **日本語** · [简体中文](https://github.com/oar-sh/oar/wiki/ask_user-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/ask_user-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

エージェントがあなたの判断を必要とするときは、[**質問カード**](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)で尋ねます。カードには質問、選択肢ごとのボタン、自由記述で回答する欄があります。どのデバイスからでも 1 回のタップで回答でき、エージェントはその回答を受けて作業を続けます。

カードの背後には、エージェントが呼び出すツールがあります。どのツールかはプロバイダーによって異なります。独自の質問ツールを持つプロバイダーもあり、OAR はそれをカードに変換します。それ以外のプロバイダーには、OAR が `ask_user` というツールを提供します。プロバイダーごとの違いが名前だけにとどまらないエージェントツールは、これだけです。

<a id="what-you-see"></a>

## 表示される内容

- 会話の中に、質問と選択肢を載せたカードが表示されます。選択肢は 1 回のクリックで回答になります。
- 複数の回答を許す質問では、チェックマークと **Reply with selection**（選択内容で返信）ボタンが 1 つ表示されます。返信には、チェックしたすべての選択肢と、入力したテキストが含まれます。
- 複数の値を一度に求める依頼は、値ごとに 1 つの入力欄があるフォームとして表示されます。
- 質問の[プッシュ通知](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%83%E3%82%B7%E3%83%A5%E9%80%9A%E7%9F%A5-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)をオンにしていれば、通知が届きます。
- カードが開いている間、ターンは待機します。カードを待っているターンが[停滞しているとみなされる](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%AD%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#stuck)ことはありません。

<a id="by-provider"></a>

## プロバイダー別

| プロバイダー | カードの背後にあるツール | 複数の回答 | 1 回の呼び出しで複数の質問 |
|---|---|---|---|
| Claude、Claude Cloud | Claude 独自の `AskUserQuestion` | 対応 | 対応、1 枚ずつ順にカードを表示 |
| DeepSeek <kbd>0.9.17 で追加</kbd> | Claude Code の `AskUserQuestion`（Claude と同じ） | 対応 | 対応、1 枚ずつ順にカードを表示 |
| GitHub Copilot と OpenAI | 組み込みのツールの代わりに OAR の `ask_user` | 対応。`multi_select` <kbd>0.9.3 で追加</kbd> を指定したとき、または質問に「select all that apply」とあるとき | 非対応 |
| Cursor | OAR の `ask_user` | 対応、`multiSelect` を指定 | 対応、1 ～ 4 件、1 枚ずつ順にカードを表示 |
| Grok | なし | | |

**Grok には質問カードがありません。** Grok のエージェントプロトコルにはユーザーに質問する手段がないため、Grok のエージェントは返信のテキストで尋ね、次のメッセージを待つことしかできません。

Copilot では、選択肢が 2 つ以上あるカードにはすべて **Select several**（複数選択）スイッチもあるので、エージェントが求めていなくても複数の回答を返せます。

<a id="timeout"></a>

## カードの待機時間

カードは回答を 8 時間待ちます。0.9.28 より前は、Copilot の拡張機能エンジンのカードは 2 時間待ちました。待機時間が過ぎると、エージェントには誰も回答しなかったことが伝えられ、エージェントは会話の[リレーモード](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#agent-tools)に従って作業を続けます。

<a id="guidance"></a>

## エージェントへの指示

- 質問は返信の中のプレーンテキストではなく、必ず質問ツールで行うこと。プレーンテキストの質問にはボタンが表示されず、ターンが終わってしまいます。
- 短い選択肢のリストを示すこと。選択肢を省くのは、回答が自由記述でなければならない場合だけにすること。
- *autopilot*（[リレーモード](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#modes)）でも、あなたの入力が本当に必要なときは質問すること。

<a id="parameters"></a>

## パラメーター

<a id="copilot"></a>

### Copilot での OAR の `ask_user`

| パラメーター | 型 | |
|---|---|---|
| `question` | テキスト、必須 | 質問 |
| `choices` | テキストのリスト | 選択肢ごとのボタン。リレーは最初の 8 件を残し、残りは捨てます |
| `multi_select` | true \| false | 複数選べます。回答には選んだものがすべて `, ` 区切りで入ります |

```json
{
  "question": "Which database should the new service use?",
  "choices": ["PostgreSQL", "SQLite", "Keep the current one"]
}
```

エージェントには `User selected: PostgreSQL` が返ります。自由記述の回答では `User responded: …` が返ります。

<a id="cursor"></a>

### Cursor での OAR の `ask_user`

| パラメーター | 型 | |
|---|---|---|
| `questions` | 1 ～ 4 件の質問のリスト、必須 | |
| `questions[].question` | テキスト、必須 | 質問 |
| `questions[].header` | テキスト | 質問の上に表示する短いラベル |
| `questions[].options` | 2 ～ 6 件のリスト、必須 | それぞれ `label`（必須）と `description` を持ちます |
| `questions[].multiSelect` | true \| false、既定は false | 複数選べます |

```json
{
  "questions": [
    {
      "header": "Database",
      "question": "Which database should the new service use?",
      "options": [
        { "label": "PostgreSQL", "description": "What the other services use" },
        { "label": "SQLite", "description": "No server to run" }
      ]
    }
  ]
}
```

選択肢を選ぶ代わりに、いつでも自由記述で回答できます。エージェントには、各質問がその回答とともに返ります。

<a id="own-tools"></a>

### プロバイダー独自のツール

Claude の `AskUserQuestion`（Claude Code で動く DeepSeek のチャットでも使われます）と Copilot の組み込みの `ask_user` は、それぞれのプロバイダーのものです。パラメーターはプロバイダーが定義し、プロバイダーの更新で変わることがあります。OAR はプロバイダーから渡されたとおりに質問を受け取ってカードを表示し、あなたの回答をプロバイダーが期待する形式で返します。

<a id="other-sessions"></a>

## ほかのセッションからの質問

[エージェントがほかのセッションと連携する](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)ことを許可している場合、質問カードには別のエージェントも回答できます。使うのは `relay_tool` の [`answer_question`](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#answer-question) です。エージェントは、自分で判断するよう指示されていない限り、まずあなたに尋ねるよう指示されています。リレー自身の[承認カード](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#approval)（セッションの開始や[セッションの監視](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E7%9B%A3%E8%A6%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#approval)の承認、*ask* と *plan* の承認）には、あなただけが回答できます。

---

<sub>このページは <a href="https://oar.sh/ja/docs/reference/agent-tools/ask-user/">oar.sh/ja/docs/reference/agent-tools/ask-user/</a> のコピーです。ここでの変更は上書きされます。</sub>
