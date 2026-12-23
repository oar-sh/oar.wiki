<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/What-OAR-exposes%2C-and-what-it-does-not) · [Deutsch](https://github.com/oar-sh/oar/wiki/Was-OAR-offenlegt-und-was-nicht-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Qu%C3%A9-expone-OAR-y-qu%C3%A9-no-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Ce-qu%E2%80%99OAR-expose%2C-et-ce-qu%E2%80%99il-n%E2%80%99expose-pas-%28FR%29) · **日本語** · [简体中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%9A%B4%E9%9C%B2%E4%BB%80%E4%B9%88%E3%80%81%E4%B8%8D%E6%9A%B4%E9%9C%B2%E4%BB%80%E4%B9%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%9C%83%E6%9A%B4%E9%9C%B2%E4%BB%80%E9%BA%BC%E3%80%81%E4%B8%8D%E6%9C%83%E6%9A%B4%E9%9C%B2%E4%BB%80%E9%BA%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

このページでは、OAR が公開するものとしないものを 1 か所にまとめます。それぞれの事実の詳しい説明は別のページにあり、各セクションの最後にそのページへのリンクがあります。要点は次のとおりです。リレーはあなたとして動作し、リレートークンはリレーを完全に制御する権限であり、あなたが作る一部のリンクは意図的に公開されます。<kbd>0.9.27 で追加</kbd> 誰がどの認証情報を持ち、エージェントに何ができないかは、[セキュリティ](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)で説明しています。

<a id="trust"></a>

## 信頼モデル

リレーはオペレーティングシステムのユーザーとして動作し、そのエージェントも同じユーザーとして、そのユーザーの権限で動作します。あなたがマシン上でできることは何でも、エージェントに頼めば実行されます。エージェントのシェルを制限するものはありません。エージェントはデータベース（プロバイダーのキーとペアリングしたリレー用の認証情報を含む）とプロバイダーのログインファイルを読めます。<kbd>0.9.27 で追加</kbd> リレートークンはもう見つけられません。リレーはそのハッシュだけを保存し、各セッションに専用の[エージェントトークン](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#agent-tokens)を渡します。このトークンでは、あなたのカードに回答することも、設定やペアリングを変更することもできません。リレートークンはリレーを完全に制御する権限であり、したがってそのエージェントにできることすべてを制御できます。これを持つ人は、エージェントにホスト上でコマンドを実行させられます。OAR はこれらのエージェントに届く範囲を加えますが、サンドボックスは加えません。[保護の及ばない範囲](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#not-closed)を参照してください。

唯一の例外は Claude Cloud です。そのエージェントは、あなたのマシンではなく、Anthropic のサンドボックス内で GitHub リポジトリのクローンを使って作業します（[マシンの外に出るもの](#leaves)を参照）。

<a id="touch"></a>

### エージェントが触れられるもの

作業フォルダーはエージェントが作業する場所であり、壁ではありません。OAR が強制するものとしないものは次のとおりです。

| OAR が強制するもの | OAR が強制しないもの |
|---|---|
| `workspaceRootAllowList` は、会話を開始できるフォルダーと、[**Change CWD**](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#change-cwd)（作業フォルダーを変更）で移動できるフォルダーを制限します。未設定の場合は、存在するどのフォルダーも許可されます。 | エージェントのシェルを作業フォルダー内に制限するものはありません。リレーのユーザーが読み書きできる場所ならどこでも読み書きできます。 |
| リレーモードは、エージェントにどこまで自由に動いてよいかを伝えます。一部のプロバイダーはその一部を強制します。GitHub Copilot と OpenAI は、*plan* では読み取り専用でない操作をすべて拒否し、*ask* では先に確認を求めます。 | Claude と <kbd>0.9.17 で追加</kbd> DeepSeek は、すべてのモードで、確認なしにすべてのツールを実行します。<kbd>0.9.22 で追加</kbd> ただし、Claude Code が本人専用と判定した呼び出しと、<kbd>0.9.27 で追加</kbd> すべてのモードで、Claude Code がセンシティブと判定したファイルの編集は例外で、[Safety check](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#safety-check)（安全確認）で待機します。Grok の権限リクエストはすべて承認されます。 |
| <kbd>0.9.45 で追加</kbd> [パイプラインフォルダー](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#folder)を設定すると、パイプラインのスクリプトのステップ、プレースホルダーを含むエグゼキューターの作業フォルダー、ミラーファイルはその中に、設定しなければワークスペースのルートの中になければなりません。設定できるのはあなただけです。 | パイプラインフォルダーが閉じ込めるのはステップの作業フォルダーで、そのプログラムやプログラムの動作ではありません。スクリプトはリレーのユーザーとして実行されます。セッション、ファイルブラウザー、プレビューはワークスペースのルートのままです。 |
| [静的プレビュー](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#static)が提供できるのは、作業フォルダー内のフォルダーだけです。 | 許可リストは **Default**（既定）のフォルダーを確認せず、参照できる範囲も制限しません。 |

詳細：[チャットを開始できる場所の制限](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#allow-list)、[リレーモード](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#by-provider)、[エージェントとトークン](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%A8%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%A7%E3%81%8D%E3%82%8B%E7%AF%84%E5%9B%B2-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#agents)。

<a id="public"></a>

## サインインなしで届くもの

会話、ファイル、設定、エージェントを読んだり変更したりするものは、すべてリレートークンか、リレーが発行した認証情報を必要とします。例外は次のとおりです。

| 対象 | 公開されるもの | オフにする方法 |
|---|---|---|
| サインインページと静的なアプリ | Web アプリとそのサインイン欄です。あなたのデータは何も含みません。 | オフにはできません。リレーをインターネットから切り離す（`localhostOnly`）か、前段にアクセスルールを置いてください。 |
| 共有リンク（`/shared/…`） | 会話のトランスクリプトです。読み取り専用で、各メッセージのモデルも表示されます。リレーホストのパスは[フィルター](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#paths)されます（既定ではファイル名のみ）。また、[隠した](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#hide)メッセージは送られません。開かれるたびに[記録](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#access-log)されます。 | **Settings → Sharing**（設定 → 共有）で **Stop sharing**（共有を停止）または **Renew link**（リンクを更新）を使うか、会話を削除します。古いアドレスはその後、ただの 404 を返します。リンクに有効期限はありません。 |
| パイプラインの Webhook（`/api/pipelines/hooks/…`） | <kbd>0.9.45 で追加</kbd> JSON の本文を入力として、その [パイプライン](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#running)の実行を開始します。本文は最大 256 KB、フックごとに 1 分あたり 30 回までです。`X-OAR-Hook-Secret` ヘッダーにフックのシークレットが必要です。誤ったシークレットやシークレットなし、不明なフック、パイプラインのファイルが指定していないフックは、どれも同じ空の `401` を受け取ります。 | パイプラインの **Triggers**（トリガー）タブでフックを作るまでは存在しません。**New secret**（新しいシークレット）でシークレットを置き換え、**Delete…**（削除…）でフックを終わらせます。 |
| プレビューのリンク | プレビューした開発サーバーまたはフォルダーです。リンクのランダムなトークンが唯一の保護です。 | プレビューの **Close**（閉じる）を押すか、`/preview close` を使います。レーンは設定するまでオフです。プレビューはリレーの再起動後も残り、閉じるか会話を削除したときに終わります。 |

リレーの前段に置いた Cloudflare Access のアプリケーションは、`/shared/*` と `/api/shared/*` を通さない限り、共有リンクの閲覧者も止めてしまいます。この 2 つのパスを通すと、それらは意図的に公開されることになります（[Cloudflare Access](https://github.com/oar-sh/oar/wiki/Cloudflare-Tunnel-%E7%B5%8C%E7%94%B1%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#access)）。

詳細：[共有中のリンク](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#manage)、[閲覧者に見えるもの](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#viewer)、[プレビュー](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)、[トークンが必要なもの](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%A8%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%A7%E3%81%8D%E3%82%8B%E7%AF%84%E5%9B%B2-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#table)。

<a id="signed-in"></a>

## サインインしたブラウザーが届く範囲

サインインしたブラウザーは、リレー上のすべての会話を開け、ファイルブラウザーも使えます。Linux と macOS では、ドライブのルートが、作業フォルダーの内外を問わず、リレーのユーザーが読めるあらゆるファイルを提供します。名前の変更と削除は、そのユーザーが書き込める場所ならどこでも働き、削除したものはごみ箱に入りません。Windows では、ブラウザーはリレーが一覧に出すドライブに限られます。エージェントの画像を表示するメディアのルートも同じように動作します。リレーのユーザーが読めるあらゆる絶対パスを提供しますが、トークンかブラウザーのセッション Cookie を含むリクエストに対してだけです。

詳細：[ファイルブラウザー](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#drives)、[画像とメディア](https://github.com/oar-sh/oar/wiki/%E7%94%BB%E5%83%8F%E3%80%81%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%80%81%E6%95%B0%E5%BC%8F-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#limits)。

<a id="secrets"></a>

## シークレット

| シークレット | 保存場所 |
|---|---|
| リレートークン | <kbd>0.9.27 で追加</kbd> ハッシュだけが、データフォルダーの `relay-secrets.json` に、オーナーだけが読める状態で保存されます。トークンはパスワードマネージャーに保管してください。ブラウザーは専用のセッションを、エージェントはエージェントトークンを持ち、リレートークンは持ちません。 |
| Cloudflare トンネルのトークン | `config.json`（`cloudflaredTunnel.token`）または環境変数です。 |
| OpenAI、Cursor、<kbd>0.9.17 で追加</kbd> DeepSeek、<kbd>0.9.18 で追加</kbd> Claude API のキー | データベースです。ブラウザーには一切送られません。それぞれ自分のプロバイダーのワーカーにだけ届きます。DeepSeek のキーがマシンの外に出るのは DeepSeek のベース URL に対してだけで、Claude API のキーは `https://api.anthropic.com` に対してだけです。 |
| ペアリングしたリレーのキー、または 0.9.27 より古いリレーのトークン | データベースです。ブラウザーにもエージェントにも一切送られません。キーで開けるのは相手側のリレー用のルートだけです。リレーが保存してから後で削除したトークンは、SQLite がその領域を再利用するまで、データベースの空きページに読み取れる形で残ることがあります。 |
| 共有リンクのトークン、プッシュのキー | データベースです。 |
| パイプラインのシークレット | <kbd>0.9.45 で追加</kbd> データベースに、暗号化されずにそのまま保存されます。**Settings → Security → Secrets**（設定 → セキュリティ → シークレット）で設定し、二度と表示されません。埋め込むのは http ステップだけで、リレーの外には出ません。エージェントとペアリングしたリレーは設定も読み取りも一覧もできませんが、エージェントはデータベースを読めます。[パイプライン](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#pipelines)を参照してください。 |
| Claude、Grok、GitHub Copilot のログイン | マシン上の各プロバイダー自身のフォルダー（`~/.claude`、`~/.grok`、Copilot CLI のログイン）です。OAR はどれも保存しません。DeepSeek のチャットはどれも使いません。<kbd>0.9.18 で追加</kbd> Claude API のチャットは Claude のフォルダーを共有しますが、ログインではなく保存したキーで動作します。 |
| リレーの環境にある Claude のログイントークン（`CLAUDE_CODE_OAUTH_TOKEN`） | <kbd>0.9.17 で追加</kbd> どのプラットフォームでも、Claude と Claude Cloud のワーカーにだけ渡されます。以前は、ほかのワーカーも受け取ることがありました。 |
| リレーの環境にある Anthropic のキーまたはトークン（`ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN`） | <kbd>0.9.17 で追加</kbd> どのワーカーにも渡されません。以前はすべてのワーカーが受け取り、Claude のチャットは Claude のログインではなくそれで動作していました。<kbd>0.9.18 で追加</kbd> サブスクリプションでの Claude のチャットが、Claude Code 自身の設定にある API キーで起動した場合も停止されます。[Claude](https://github.com/oar-sh/oar/wiki/Claude-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#environment) を参照してください。 |

エージェントはリレーと同じユーザーとして動作します。そのため、「オーナーのみ」とするファイルモードではエージェントを締め出せません。エージェントは `config.json`、データベース、プロバイダーのフォルダーを読めます。OAR にはそれらをエージェントから隠す仕組みはありません。<kbd>0.9.27 で追加</kbd> OAR のファイルルートは、リレーのシークレット、データベース、設定ファイルを決して配信しません。そのため、ファイルのリンクやペアリングしたリレーがそれらを取得することはできませんが、エージェントのシェルは今も取得できます。[リレーが配信しないファイル](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#protected-files)を参照してください。リレー自身のワーカーと、エージェントがリレーに接続するために使うツールは、セッションのエージェントトークンでリレーを呼び出します。`relay_tool` がエージェントに別のリレーのキーやトークンを渡すことはありません。呼び出しはあなたのリレーを経由し、リレーがそれを付け加えます。それでも、エージェントはそれをデータベースから読むことはできます。データベースのバックアップには上記のキーとトークンが含まれるので、状態フォルダーと同じように非公開にしてください。

<kbd>0.9.17 で追加</kbd> DeepSeek のチャットのエージェントは、自分の環境から DeepSeek のキーを読めます。リレーは、セッションワーカーが送る内容を保存または表示する前に、その中のキーを `[redacted]` に置き換えます。これでキーはトランスクリプトに残りませんが、キーを手に入れようとするエージェントを止めることはできません。[キーの保存場所](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#key-storage)を参照してください。

<kbd>0.9.18 で追加</kbd> Claude API のチャットでの Claude API のキーにも、同じことが言えます。このチャットは Claude のログインがある Claude のフォルダーを共有するため、リレーは保存したキーを設定内のどの認証情報よりも優先させ、Claude Code がキーの取得元として別のものを報告したターンを停止します。Claude Code は、その報告の少し後に最初のモデルリクエストを送ります。そのため、停止する前に 1 回のモデルリクエストが別の認証情報ですでに送られている可能性があります。このチェックは、誤った認証情報の使用をその 1 回のモデルリクエストに抑えるもので、防ぐものではありません。[Claude API → セキュリティ](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#security)を参照してください。

<kbd>0.9.18 で追加</kbd> リレーが保持するキーで動作する DeepSeek と Claude API のチャットでは、Claude Code はすべてのフックとステータスラインをオフにして起動します。あなたのものもチャットのフォルダーのものも同様で、環境にキーがある状態でそれらが実行されることはありません。管理された設定にあるフックは引き続き実行されます。Claude のログインで動作するチャットでは、フックとステータスラインはそのまま有効です。

<kbd>0.9.17 で追加</kbd> Claude Code のセッションの中（例：エージェントのシェル）から起動したリレーは、そのセッションの変数（セッション ID、メッセージング用のソケットとトークンを含む）をワーカーに渡さなくなりました。[Claude Code の中から起動したリレー](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E5%A4%89%E6%95%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#host-session)を参照してください。

詳細：[シークレットの保存場所](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#secrets)、[エージェントのワーカーに届く変数](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E5%A4%89%E6%95%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#workers)。

<a id="relays"></a>

## リレー間

<kbd>0.9.27 で追加</kbd> ペアリングしたリレーは、それぞれのキーで互いにサインインします。キーで開けるのはリレー同士が呼び出し合うルートだけで、設定、ファイル、ペアリング、カードへの回答は決して開けません。ペアリングでトークンが渡されることはなく、プロンプトの送信元は、それをサインインさせたキーのリレーです。キーのないリレーは *claimed*（未検証）と表示され、何も開けません。[ペアリングしたリレー](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#paired-relays)を参照してください。[**Agents may**](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#agents-may)（エージェントの権限）のレベルと [**Accept prompts from other relays' agents**](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#inbound)（他のリレーのエージェントからのプロンプトを受け付ける）が制限するのは、エージェントがツールを通じて行うことであり、トークンを持つ人が直接行うことではありません。レベルは **Read only**（読み取り専用）、**Read and prompt**（読み取りとプロンプト）、**Full**（フルアクセス）で、新しいペアリングは **Full** から始まります。ペアリングしたリレーは、[会話の中でメンションするまでロックされています](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#unlock)。2 つのリレーを経由したプロンプトは 3 つ目には渡されません。また、あなたからのメッセージがないまま 30 回プロンプトが続くと（[ループ防止](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#loop-guard)）、次のプロンプトではカードで確認を求められます。

<kbd>0.9.45 で追加</kbd> ペアリングしたリレーのパイプラインがここでスクリプトのステップを実行したり、このリレーのパイプラインを呼び出したりするのは、あなたがその行で **run pipeline scripts for it**（そのリレーのためにパイプラインスクリプトを実行）にチェックを入れ、双方向で **Full**（ここでのそのリレーに対する権限が **Full** で、そのリレーのこのリレーに対する権限も **Full**）にしている場合だけです。[パイプライン](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#pipelines)を参照してください。

詳細：[リモートリレーとペアリング](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)。

<a id="sessions"></a>

## 1 つのリレー上のエージェント間

[エージェントセッション](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#setup)は既定でオフです。オンにすると、エージェントは会話の中で最初のセッションを開始する前にあなたに確認を求める必要があり、同時に作業できるそのエージェントのセッションは最大 4 つで、エージェントが開始したセッションは自分でセッションを開始できません。*ask* と *plan* のモードでは、すべての書き込みアクションで先に確認を求められます。

承認カードには、そのボタンで答えてください。OAR 自身の承認カードには返信ボックスがなく、リレーはこれらのカードに入力されたテキストを受け付けません。

詳細：[エージェントセッション](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#rules)、[承認カード](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#approvals)。

<a id="network"></a>

## ネットワーク

- **接続できる人。** `localhostOnly` は既定で `true` で、リレーを `127.0.0.1` にバインドします。それ以外の値ではすべてのインターフェースにバインドし、リレーはリクエストの送信元を確認しません。LAN アクセスはただの `http` なので、トークンは暗号化されずにネットワークを通ります（[接続できる人](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%A8%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%A7%E3%81%8D%E3%82%8B%E7%AF%84%E5%9B%B2-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#network)）。
- **トンネル。** 自分のネットワークの外からは、トンネルまたはプロキシを通じて HTTPS を使ってください。[SSH トンネル](https://github.com/oar-sh/oar/wiki/SSH-%E3%83%88%E3%83%B3%E3%83%8D%E3%83%AB%E7%B5%8C%E7%94%B1%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)、[Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Cloudflare-Tunnel-%E7%B5%8C%E7%94%B1%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)、[リバースプロキシ](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%90%E3%83%BC%E3%82%B9%E3%83%97%E3%83%AD%E3%82%AD%E3%82%B7%E3%81%AE%E8%83%8C%E5%BE%8C%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)。
- **サインイン。** <kbd>0.9.11 で追加</kbd> 1 つのアドレスから 1 分以内に 10 回誤ったトークンが送られると、そのアドレスはその 1 分の残りの間締め出され（`429`）、拒否はログに記録されます。リレー自身のマシンからのリクエストで、何も転送していないものは締め出されません。ロックアウトは推測を遅くするだけで、保護の要はあくまで長いランダムなトークンです（[保護の仕組み](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%A8%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%A7%E3%81%8D%E3%82%8B%E7%AF%84%E5%9B%B2-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#protections)）。<kbd>0.9.27 で追加</kbd> Cookie が持つのはトークンではなくブラウザーのセッションで、セッションの証明キーも必要です。別のサイトからそれを使った書き込みには `403` が返ります（[ブラウザーセッション](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#browser-sessions)）。
- **アドレス内のトークン。** `?token=` はページのアドレスでだけ働きます。ページはヘッダーでサインインし、アドレスからトークンを取り除きます。それでも、その最初のアドレスはブラウザーの履歴や、プロキシやトンネルのログに残ることがあります（[トークンの提示方法](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%A8%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%A7%E3%81%8D%E3%82%8B%E7%AF%84%E5%9B%B2-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#present)）。
- **ライブ接続。** <kbd>0.9.11 で追加</kbd> リレー自身のオリジンからのブラウザーだけを受け付けるため、別のサイトのページがあなたのサインインの Cookie に便乗して接続することはできません。`Host` ヘッダーを書き換えるプロキシの背後では、公開オリジンを [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%90%E3%83%BC%E3%82%B9%E3%83%97%E3%83%AD%E3%82%AD%E3%82%B7%E3%81%AE%E8%83%8C%E5%BE%8C%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#allowedorigins) に記載してください。
- **転送ヘッダー。** <kbd>0.9.11 で追加</kbd> `X-Forwarded-For`、`X-Forwarded-Host`、`X-Forwarded-Proto`、`X-Real-IP` は、リレーが [`trustProxy`](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%90%E3%83%BC%E3%82%B9%E3%83%97%E3%83%AD%E3%82%AD%E3%82%B7%E3%81%AE%E8%83%8C%E5%BE%8C%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#trustproxy) で信頼するプロキシ（既定ではループバック上のもの）から来た場合にだけ有効です。クライアントのアドレス（ロックアウト、レート制限、共有のアクセスログ）と、新しい共有リンクのホストとスキームはこの設定を通して読み取られるので、直接接続したクライアントはこれらを選べません。
- **再起動とキューを空にする操作。** 再起動、再起動の取り消し、[**Empty queue**](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%AD%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#empty)（キューを空にする）に必要なのはトークンだけで、どのデバイスからでも使えます。リモートのユーザーに使わせたくない場合は、プロキシで拒否してください（[リレーのマシンだけが使えるエンドポイント](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%90%E3%83%BC%E3%82%B9%E3%83%97%E3%83%AD%E3%82%AD%E3%82%B7%E3%81%AE%E8%83%8C%E5%BE%8C%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#localhost-only)）。
- **セッションワーカーのパスガード。** エージェントのワーカーが使うパスと、画像操作の実行は、トンネルのマーカー（`cf-ray`、または `tunnelMarkerHeaders` にあるもの）も `X-Forwarded-For`、`Forwarded`、`X-Real-IP` も含まないリクエストを送るループバックのピアにだけ応答します。これらを何も付け加えない転送（SSH のリバーストンネルなど）はローカルに見えます。その場合、パスを守るのはトークンだけです（[パスガード](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%90%E3%83%BC%E3%82%B9%E3%83%97%E3%83%AD%E3%82%AD%E3%82%B7%E3%81%AE%E8%83%8C%E5%BE%8C%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#path-guard)）。
- **Cloudflare トンネルのトークン。** コマンドラインで `cloudflared` に渡されるため、マシンのほかのユーザーはプロセスの一覧でそれを見られます（[Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Cloudflare-Tunnel-%E7%B5%8C%E7%94%B1%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)）。
- **SSH トンネルのクリーンアップ。** `autoReclaimPort`（既定でオン）は、リモートのポートを保持している自分の SSH ログインのプロセスを終了します。`reclaimStaleSshSessions` は、そこにある自分のアイドル状態の SSH セッションも終了します（[リモートのポートが使われているとき](https://github.com/oar-sh/oar/wiki/SSH-%E3%83%88%E3%83%B3%E3%83%8D%E3%83%AB%E7%B5%8C%E7%94%B1%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#reclaim)）。

<a id="page-policy"></a>

## ページ自身のオリジンだけ <kbd>0.9.33 で追加</kbd>

- **ページポリシー。** アプリのページ、共有リンクの閲覧画面、**Preview as shared** は `Content-Security-Policy` を送り、ページが読み込みと接続を行える先を自分自身のオリジンだけに制限します。対象はスクリプト、スタイル、フォント、画像、リクエスト、ライブ接続、Service Worker、フォームで、ページ自身が使う `data:` と `blob:` の画像も含みます。ホスト、アドレス、ポートの名前は含まず、設定も読まないので、IP アドレス、単語 1 つだけのホスト名、自己署名証明書の HTTPS の背後、パスのプレフィックスの下でも同じように動きます。ページ自身のインラインスクリプトは引き続き実行されます。ブロックされるのは、ページがほかのサイトからコードを読み込まされたり、ほかのサイトへデータを送らされたりすることです。
- **ほかのサイトによるフレーム表示の禁止。** 同じポリシーに `frame-ancestors 'self'` があり、すべての応答の `X-Frame-Options: SAMEORIGIN` と合わせて、ほかのサイトがアプリをおとりの下に重ねてクリックさせることはできません。
- **ほかのサイトの画像はリンクになります。** エージェントの返信にある、ほかのサイトのアドレスの画像、動画、音声は、そのアドレスがデータを外へ持ち出せるため読み込まれず、返信にはリンクが表示されます（[画像、メディア、数式](https://github.com/oar-sh/oar/wiki/%E7%94%BB%E5%83%8F%E3%80%81%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%80%81%E6%95%B0%E5%BC%8F-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#media-in-replies)）。
- **整合性ハッシュ付きのライブラリー。** marked、KaTeX、highlight.js は OAR に同梱され、リレーから読み込まれて、それぞれハッシュで確認されます。JavaScript を書き換えるプロキシやトンネルは、Markdown の描画を壊します（[リバースプロキシ](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%90%E3%83%BC%E3%82%B9%E3%83%97%E3%83%AD%E3%82%AD%E3%82%B7%E3%81%AE%E8%83%8C%E5%BE%8C%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)）。
- **ページのテンプレート。** リレーはページをアプリ自身のルートからだけ提供し、ページはベースパスをリレー自身のホストのアドレスからだけ受け取ります。0.9.33 より前は、細工したリンクをリレーに向けると、ページがスクリプトをほかのサイトから読み込むようにできました。`:` を含むパスは、ページのフォルダーからは提供されません（Windows ではファイルのストリームを指せてしまいます）。

<a id="leaves"></a>

## マシンの外に出るもの

OAR にテレメトリーはありません。リレーは OAR にもほかの誰にも使用データを送りません。リレーが接続するのは次のホストで、次の目的に限られます。

- **oar.sh（オプトインした場合のみ）。** **Settings → General**（設定 → 一般）の **Check for updates automatically**（自動で更新を確認）は既定でオフです。オンにすると、リレーはすぐに `https://oar.sh/latest.json` に問い合わせ、その後は起動のたびと、約 12 時間ごとに問い合わせます。リクエストはただの `GET` で、`Accept: application/json` と、一度応答を受け取った後は `If-None-Match` を付けます。バージョン、トークン、アカウント、マシンの情報は一切含みません。**Check for updates**（更新を確認）ボタンと、`--to` なしの `oar update` も同じファイルを読みます。リレーの環境に `OAR_NO_UPDATE_CHECK=1` を設定すると、これらはすべて止まります。[更新の確認](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#check)を参照してください。
- **npm（更新するとき）。** `npm install -g` は npm レジストリと通信します。
- **各プロバイダー（ターンごと）。** あなたのメッセージと、エージェントがタスクのために読んだものは、会話の背後にあるプロバイダーに送られます。GitHub Copilot、OpenAI（または設定したベース URL）、Claude、Claude API、Cursor、Grok、DeepSeek（または設定したベース URL）です。適用されるのは OAR の規約ではなく、それらのプロバイダーの規約です。
- **DeepSeek。** <kbd>0.9.17 で追加</kbd> リレーは DeepSeek のキーを `https://api.deepseek.com`、または **Settings → Providers → DeepSeek**（設定 → プロバイダー → DeepSeek）の **Advanced**（詳細設定）で設定したベース URL（`https`、または同じマシン上に限り `http`）に送り、ほかのホストには送りません。送るのは、キーやベース URL を保存したときや **🤗 Select Models**（モデルを選択）で一覧を再読み込みしたときにモデルを一覧するため、そして残高を読むため（下記）です。DeepSeek のチャットの Claude Code は、ほかの Claude Code のチャットと同じセッションコンテキストで、そのアドレスの下の `/anthropic` にターンを送ります。OAR は Claude Code 自身の Anthropic への通信（更新、テレメトリー）をオフにします。[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#folder-and-session) を参照してください。
- **Claude API。** <kbd>0.9.18 で追加</kbd> リレーは Claude API のキーを `https://api.anthropic.com` に送り、ほかのホストには送りません。送るのは、キーを保存したとき、Claude API をオンにしたとき、一覧を再読み込みしたときに、そのキーのモデルを一覧するためです。Claude API のチャットの Claude Code は、そのキーを使ってそこにターンを送ります。[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#security) を参照してください。
- **Claude Cloud。** エージェントは Anthropic で、あなたのリポジトリのクローンを使って動作します。リレーは Claude のログイントークンを `https://api.anthropic.com` に送り、ほかのホストには送りません。[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) を参照してください。
- **プランの使用状況（Check Usage を開いたとき）。** リレーは、マシン上で見つけたログインを使ってアカウントを読みます。GitHub（`api.github.com`。`GH_TOKEN`、`GITHUB_TOKEN`、または `gh` のログインを使用）、Grok（`cli-chat-proxy.grok.com`。Grok CLI のログインを使用）、Anthropic（Claude Cloud がオンの場合）、<kbd>0.9.17 で追加</kbd> DeepSeek（残高。DeepSeek がオンの間、保存したキーで DeepSeek のベース URL から読み取り）、そしてダッシュボードのセッショントークンを入力した場合に限り `cursor.com` です。[Check Usage（使用状況の確認）](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。
- **GitHub Actions。** スリープの確認のために、リレーは作業フォルダーのリポジトリに対して `gh run list` を実行します（[ホストのスリープ](https://github.com/oar-sh/oar/wiki/%E3%83%9B%E3%82%B9%E3%83%88%E3%81%AE%E3%82%B9%E3%83%AA%E3%83%BC%E3%83%97-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)）。
- **ペアリングしたリレー。** エージェントが `relay_tool` を通じて送るものは、そのリレーのトークンとともに、そのリレーのアドレスに送られます（[リモートリレー](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)）。
- **プロバイダーのインストーラー（確認したとき）。** Claude または Grok の **Install**（インストール）は、プロバイダー自身のインストーラースクリプト（`claude.ai`、`x.ai`）をリレーのユーザーとして実行します（[Claude](https://github.com/oar-sh/oar/wiki/Claude-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)、[Grok](https://github.com/oar-sh/oar/wiki/Grok-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)）。<kbd>0.9.28 で追加</kbd> GitHub Copilot の **Install** は、Linux と macOS では `raw.githubusercontent.com` から GitHub のインストールスクリプトを、Windows では `npm install -g @github/copilot` を実行します。**Update**（更新）は `copilot update` を実行します（[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#install)）。
- **プッシュ通知。** ブラウザーのベンダーのプッシュサービスを経由します。別の設定を選ばない限り、テキストは汎用的なものです（[通知に表示される内容](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%83%E3%82%B7%E3%83%A5%E9%80%9A%E7%9F%A5-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#content)）。

<kbd>0.9.33 で追加</kbd> Markdown、数式、ハイライトのライブラリーは OAR に同梱されていて、ページはそれらをリレーから読み込むので、アプリを開いてもほかのホストには接続しません。0.9.33 より前は、アプリを開くすべてのブラウザーが `cdn.jsdelivr.net` と `cdnjs.cloudflare.com` から読み込んでいました。[画像、メディア、数式](https://github.com/oar-sh/oar/wiki/%E7%94%BB%E5%83%8F%E3%80%81%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%80%81%E6%95%B0%E5%BC%8F-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)を参照してください。

<a id="logs"></a>

## ログ

リレーは自分のコンソールを、状態フォルダーの `logs/relay-console.log` に、行ごとのタイムスタンプ付きでコピーします。5 MB でローテーションし、古いファイルを 3 つ残します。行を書き込む前に、リレーはあなたのリレートークンと、`?token=` や `&token=` の後の値を `[token]` に置き換えます。<kbd>0.9.27 で追加</kbd> リレーが発行したすべての認証情報（エージェントトークン、ブラウザーセッション、サインインリンク、リレーのキー）も、その形から切り取ります。`OAR_NO_CONSOLE_LOG=1` でこのファイルをオフにできます。1 回だけの誤ったトークンは記録されませんが、締め出されたアドレスは `[auth]` で始まる行で記録されます。プレビューは短いハッシュで示され、トークンで示されることはありません。共有の閲覧は閲覧者のアドレスとともに記録され、**Store viewer IP addresses**（閲覧者の IP アドレスを保存）がオフの場合は `not stored` と記録されます。

ワーカーのログ（`worker-<session>.log`）には各セッションワーカーの出力が入っており、ワーカー自身が書き込むため、上記の置き換えを通りません。削除した会話のファイルは残ります。リレーの前段にあるリバースプロキシやトンネルは独自のログを持ち、そこには `?token=` 付きのアドレスが残ることがあります。管理対象の Cloudflare トンネルは、トークンを `<redacted>` と表示します。すべてのログを非公開として扱い、どこかに投稿する前には内容を読んでください。

詳細：[ログ](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#logs)。

<a id="checklist"></a>

## リレーを公開する前に

1. トークンはランダムにしてパスワードマネージャーに保管し、共有するアドレスに含めないでください。漏れた場合は[新しいトークンを生成](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#rotate)し、**Settings → Security**（設定 → セキュリティ）で心当たりのないブラウザーをサインアウトさせます。0.9.27 に更新した後、以前からこのリレーでエージェントを動かしていたなら、トークンを一度置き換えてください。
2. リレーには HTTPS（トンネルまたはリバースプロキシ）で接続してください。プロキシやトンネルが同じマシンで動作する場合は、`localhostOnly` をオンのままにします。
3. 別のマシンにあるプロキシの背後では、`trustProxy` をそのプロキシに設定し、`Host` を書き換える場合は `allowedOrigins` も設定します（[別のマシン上のプロキシ](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%90%E3%83%BC%E3%82%B9%E3%83%97%E3%83%AD%E3%82%AD%E3%82%B7%E3%81%AE%E8%83%8C%E5%BE%8C%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#other-host)）。ヘッダーを一切付け加えない転送には、`tunnelMarkerHeaders` にマーカーのヘッダーが必要です。リモートのユーザーにリレーを再起動させたくない場合は、プロキシでそれらのエンドポイントを拒否します。
4. リレーは、その権限、ファイル、ログインをエージェントに与えてもよいユーザーとして実行してください。会話を特定のフォルダーでだけ開始させたい場合は `workspaceRootAllowList` を設定し、それがシェルを制限しないことを覚えておいてください。
5. 会話は、[**Preview as shared**](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E5%85%B1%E6%9C%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#preview)（共有時の表示を確認）で読んでから共有し、含めてはいけないものは隠してください。自由記述のテキストでは、パスのフィルターはベストエフォートです。不要になったリンクは **Settings → Sharing** で停止してください。
6. [プレビュー](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#keep-in-mind)を公開するのは、リンクを持つ誰に見せてもよいものだけにし、終わったら閉じてください。プレビューはリレーの再起動後も残ります。
7. [エージェントセッション](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)は、必要でない限りオフのままにしてください。[ペアリングしたリレー](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#limits)では、**Agents may** のレベルを意図して選び、必要でない場合は **Accept prompts from other relays' agents** をオフにしてください。まだ **Legacy token**（旧トークン）や **Old version**（旧バージョン）と表示されているリレーは、両方が 0.9.27 で動くようになったら再ペアリングしてください。
8. [承認カード](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29#approvals)ではボタンをクリックしてください。
9. oar.sh と一切通信したくない場合は、`OAR_NO_UPDATE_CHECK=1` を設定してください。

---

<sub>このページは <a href="https://oar.sh/ja/docs/remote-access/security/">oar.sh/ja/docs/remote-access/security/</a> のコピーです。ここでの変更は上書きされます。</sub>
