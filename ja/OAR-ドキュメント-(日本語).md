<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/OAR-documentation) · [Deutsch](https://github.com/oar-sh/oar/wiki/OAR-Dokumentation-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Documentaci%C3%B3n-de-OAR-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Documentation-d%E2%80%99OAR-%28FR%29) · **日本語** · [简体中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%96%87%E6%A1%A3-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%96%87%E4%BB%B6-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR はセルフホスト型のリレーで、自分のマシンにあるコーディングエージェントを任意のブラウザーから操作できます。これらのページでは、その仕組みを説明し、コマンド、設定、エージェントツールの正確なリファレンスを示します。

<a id="start-here"></a>

## ここから始める

- [インストール](https://github.com/oar-sh/oar/wiki/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)：`oar` コマンドをマシンに導入します。
- [初回起動](https://github.com/oar-sh/oar/wiki/%E5%88%9D%E5%9B%9E%E8%B5%B7%E5%8B%95-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)：セットアップし、リレーを起動してサインインします。
- [プロバイダーの概要](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%83%90%E3%82%A4%E3%83%80%E3%83%BC%E3%81%AE%E6%A6%82%E8%A6%81-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)：OAR で実行できるエージェントと、それぞれに必要なもの。
- [会話を始める](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)：New chat（新しいチャット）ダイアログを項目ごとに説明します。
- [エージェントの連携](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%81%AE%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)：互いにセッションを開始し、メッセージを送り、見守り合うエージェント。
- [トラブルシューティング](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)：最初に試すことと、症状別の対処。

<a id="sections"></a>

## セクション

- **[はじめに](https://github.com/oar-sh/oar/wiki/%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)**: OAR をインストールし、リレーを起動し、ブラウザーで開いて動かし続けるまでを、最初のコマンドから最初の会話まで説明します。
- **[プロバイダー](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%83%90%E3%82%A4%E3%83%80%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)**: OAR で実行できる 8 つのエージェント、GitHub Copilot、OpenAI（OpenAI Image を含む）、Claude、Claude API、Claude Cloud、Cursor、Grok、DeepSeek について、それぞれの設定方法と違いを説明します。
- **[セッション](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)**: OAR の会話の始まりから終わりまで：開始、リレーモード、ターンとキュー、再起動、一覧とセッショングループ、アーカイブ、コンパクト化。
- **[会話の中で](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%81%AE%E4%B8%AD%E3%81%A7-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)**: OAR でエージェントと作業する方法：ターンを追う、軌道修正する、質問に答える、プラン、バックグラウンドの作業、入力欄、トランスクリプト。
- **[ファイルとプレビュー](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%97%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)**: OAR からワークスペースを参照し、ファイルを表示し、Git の変更を確認し、エージェントが作ったものの Web プレビューを公開します。
- **[エージェントの連携](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%81%AE%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)**: OAR のエージェントがほかのセッションと連携する方法を説明します。1 つのリレー上やペアリングしたリレー間で作業の一部を任せることと、セッションの監視についてです。
- **[パイプライン](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)**: OAR のパイプラインについて説明します。パイプラインとは何か、Pipelines ビューとエディター、ファイルの概要、実行の開始と実行の許可、実行の確認と保留への回答、スイッチ、ペアリングしたリレーでのステップと呼び出し、画像ステップ、パイプライン自身のスクリプト、パイプラインフォルダー、エージェントツールです。
- **[使用状況とコンテキスト](https://github.com/oar-sh/oar/wiki/%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%A8%E3%82%B3%E3%83%B3%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)**: プロバイダーのプランと残高に何が残っているか、会話のコンテキストウィンドウがどれだけ埋まっているか、その両方について OAR が何を表示するかを説明します。
- **[デバイス](https://github.com/oar-sh/oar/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)**: スマートフォンや 2 台目のコンピューターから OAR を使う方法を説明します。アプリとしてのインストール、プッシュ通知、外観、ホストのスリープです。
- **[リモートアクセスとセキュリティ](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E3%81%A8%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)**: ネットワークの外からリレーに接続する方法（リレートークン、トンネル、リバースプロキシ）と、そのときに何が公開されるかを説明します。
- **[セキュリティ](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)**: リレーで誰が何をしてよいかを説明します。エージェントトークン、ブラウザーセッションとサインインリンク、ハッシュとして保存されるリレートークン、ペアリングしたリレーそれぞれのキー、そして保護の及ばない範囲です。
- **[更新](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)**: リレーが OAR の新しいリリースを見つけてインストールする仕組み（オプトインの更新確認、Update ボタン、oar update、チャンネル、更新で変わらないもの）を説明します。
- **[リファレンス](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)**: OAR の正確な参照資料です。エージェントに提供するツールを、すべてのアクション、パラメーター、制限、エラーとあわせて掲載しています。
- **[トラブルシューティング](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)**: OAR がうまく動かないときの出発点：oar status と oar doctor、ログ、セッションやリレーの再起動、症状から対処法をたどれる表。

<a id="about-these-pages"></a>

## これらのページについて

- 最新のリリースについて説明しています。リリースは上部バーの **Docs**（ドキュメント）の横に表示されます。<kbd>0.9.10 で追加</kbd> のようなバッジは、その機能が加わったバージョンを示します。
- OAR は 8 つのプロバイダーのエージェントを実行します：GitHub Copilot、OpenAI（OpenAI Image を含む）、Claude、Claude API、Claude Cloud、Cursor、Grok、DeepSeek。各ページではすべてに共通する点を説明し、違いがある箇所には **プロバイダー別** の表を載せています。
- ボタンや設定の名前は、アプリの表示どおりに記載しています。例：**Settings → Relays**（設定 → リレー）。

---

<sub>このページは <a href="https://oar.sh/ja/docs/">oar.sh/ja/docs/</a> のコピーです。ここでの変更は上書きされます。</sub>
