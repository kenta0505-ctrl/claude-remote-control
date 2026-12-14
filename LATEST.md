<!-- このファイルは scripts/finalize.sh が自動生成します。直接編集しないでください。 -->
<!-- 編集する場合は digests/2026-12-15.md を直してから finalize.sh を再実行してください。 -->

# Claude まわりの今日の更新（2026-12-15 JST）

## ① 今日の要点

- Claude Code **2.1.347**。**109件**（うち修正41件）。VS Code 拡張の19件を除いて **90件**です。**npm も同日に 2.1.347 になりました**（CHANGELOG と一致）。
- **いちばん大きいのは、`rm`（削除コマンド）の安全検査が入ったことです。** ホームフォルダ・ディスク全体・システムの最上位フォルダを消そうとすると、**スクリプトの中からでも拒否される**ようになりました。
- **auto モードに関わる変更が3件**あります。うち1つは**ブロックされた操作をその場で許可できる確認が出るようになった**というもので、原さんの使い方に直接関わります。
- **破壊的な変更（これまで動いていたものが動かなくなる変更）が4件**あります（②の4）。
- **スキルに書いた `$20` のような金額が、引数で上書きされてしまう不具合が直りました。** 原さんはスキルの中に金額を書くことがあるはずなので、関わる可能性があります（②の5）。
- Platform（API）側は **12月14日の更新が1件**。**プラグインの API がベータを終えました**。それにともない**ドキュメントが26ページ増え、1ページ減りました**。
- **Claude Code のドキュメントが1ページ減りました。** `communications-kit`（広報用の資料）のページが、**ドキュメントからヘルプセンターへ移った**ようです（③(2)）。
- 価格・モデル一覧・モデル引退予定の**3つは、前日とファイルごとバイト単位で完全に同じ**でした。

---

## ② ⚠️ 今の使い方が変わるもの

### 1. `rm` でホームフォルダやディスク全体を消そうとすると、拒否されるようになりました

> Added a check on macOS, Linux and WSL that refuses to `rm` your home folder, the whole disk or a top-level system folder, even in a script; not on self-hosted runners or with a temporary config folder（CHANGELOG 2.1.347）

- `rm` ＝ファイルやフォルダを削除するコマンドです。
- **ホームフォルダ（自分の書類などが全部入っている場所）・ディスク全体・システムの最上位フォルダ**を消そうとすると、**拒否される**ようになりました。
- **「スクリプトの中からでも」**と書かれています。これが肝心なところで、コマンドを直接打った場合だけでなく、**Claude がスクリプトを書いてその中で `rm` を実行した場合も止まります。**
- 対象は macOS・Linux・WSL（Windows の中の Linux）です。**セルフホストの実行役と、一時的な設定フォルダを使っている場合は対象外**と書かれています。
- 関連して、この検査のために **Claude が使う `PATH`（コマンドを探す場所）が変わりました**。Bazel 8 以前のビルド道具を使っていて、Claude と交互に作業するとビルドし直しが起きる場合は、設定に `--action_env=PATH=<自分の PATH>` と `--host_action_env=PATH=<自分の PATH>` を足すように、と書かれています（④66番）。

### 2. auto モードが3件変わりました。1つは「その場で許可できる」ようになったことです

> Added a prompt to allow an action that auto mode blocked, shown when Claude stops without it. For a command in the terminal, press `ctrl+x y` to always allow it or `ctrl+x o` to allow it once（CHANGELOG 2.1.347）
> Fixed auto mode ignoring what you say when it decides what to allow: to a running subagent, in the terminal when you decline a prompt or plan, and, behind gateways, in answer to Claude's questions（CHANGELOG 2.1.347）
> Fixed `WebFetch` allow rules not covering pages that Claude reads through a subagent: auto mode reviewed each one, and an `ask` rule for `Agent` made them ask, or fail in `claude -p`（CHANGELOG 2.1.347）

原さんの環境は auto モードなので、3つとも関わります。

- **1つめ（追加）**: **auto モードが操作をブロックして Claude が止まったとき、その場で「許可しますか」と聞いてくれる**ようになりました。ターミナルのコマンドなら **`ctrl+x y` で常に許可、`ctrl+x o` で1回だけ許可**です。
  - これまでは「ブロックされて止まった」で終わっていたものが、**止まった場所から進められる**ようになります。
- **2つめ（修正）**: **auto モードが、許可を決めるときにこちらの発言を無視していた**不具合が直りました。3つの場面が挙がっています。**動いているサブエージェントへ言ったこと**、**ターミナルで確認や計画を断ったとき**、**gateway 越しで Claude の質問に答えたとき**です。
- **3つめ（修正）**: **`WebFetch`（ウェブページの取得）の許可ルールが、サブエージェント経由で読むページには効いていなかった**不具合が直りました。これまでは auto モードが1ページずつ審査していて、`Agent` に「毎回聞く」ルールを置いていると毎回聞かれたり、`claude -p`（画面なしの実行）では失敗したりしていました。

### 3. 記憶とまとめ直しで、データが失われる・指示が歪む不具合が2件直りました

> Fixed Claude overwriting saved memories that it hadn't read, or lines that another session had added to `MEMORY.md`（CHANGELOG 2.1.347）
> Fixed Claude being told to carry on with its last task and ask you nothing after `/compact`, or when a compaction runs just before your new prompt（CHANGELOG 2.1.347）

- **1つめ**: **Claude が、自分で読んでいない保存済みの記憶を上書きしてしまう**不具合と、**別のセッションが `MEMORY.md` に足した行を上書きしてしまう**不具合が直りました。**記憶が消える系です。**
- **2つめ**: `/compact`（会話のまとめ直し）の後、または**新しい指示の直前にまとめ直しが走ったとき**、**Claude に「前の作業を続けて、何も聞くな」と伝わってしまう**不具合が直りました。
  - これは厄介な種類です。**「何も聞くな」と内部で指示されていた**ので、確認してほしい場面でも確認なしで進んでいた可能性があります。

### 4. 破壊的な変更が4件あります

これまで動いていたものが動かなくなる変更です。4件とも「(breaking)」と明記されています。

**(a) `CLAUDE_CONFIG_DIR` を設定していると、`~/.claude` の指示が読み込まれなくなりました**

> Changed (breaking) `CLAUDE_CONFIG_DIR`: when it's set, `~/.claude` instructions stop loading. To keep them, add `@~/.claude/CLAUDE.md` to its `CLAUDE.md` and link its `rules` to `~/.claude/rules`

- 設定フォルダの置き場所を自分で指定していると、**もともとの `~/.claude` にある指示（CLAUDE.md やルール）が読み込まれなくなります。**
- 残したいときは、指定先の `CLAUDE.md` に `@~/.claude/CLAUDE.md` と書き、`rules` を `~/.claude/rules` にリンクさせる、と手順が書かれています。

**(b) `Bash(rm *)` のような許可ルールが、`xargs` 経由では効かなくなりました**

> Changed (breaking) Bash allow rules such as `Bash(rm *)` and `Bash(sed *)` to no longer cover those commands when `xargs` runs them: they now ask, or are refused in `claude -p`

- `xargs` ＝別のコマンドの出力を受け取って、それを引数にしてコマンドを実行する仕組みです。
- `rm` や `sed` に許可を出していても、**`xargs` 経由で実行される場合は許可の対象外**になりました。毎回聞かれるか、`claude -p` では断られます。
- ②の1の `rm` の検査と合わせて、**「消すコマンドの抜け道をふさぐ」方向の変更が今日2件**ある形です。

**(c) TLS が、CA の印が付いていない証明書を拒否するようになりました**

> Changed (breaking) TLS to refuse trusted root and intermediate certificates that aren't marked as a certificate authority, or that are limited to another use. Reissue them and remove old copies

- **TLS** ＝通信を暗号化する仕組みです。**証明書**はその相手が本物かを示す電子的な身分証です。
- 信頼する証明書のうち、**「これは認証局（CA）です」という印が付いていないもの**、または**別の用途に限定されているもの**は、**拒否される**ようになりました。
- 対処は「**発行し直して、古い写しを削除すること**」と書かれています。
- 会社が独自の証明書を配っている環境の話で、原さんには関わらないはずです。

**(d) Agent SDK と GitHub Actions で、シェル構文を含む読み取り専用のコマンドに許可が必要になりました**

> Changed (breaking) Agent SDK apps and Claude Code GitHub Actions: read-only Bash commands with shell syntax, such as `$` or brackets, now need the app's permission or a `Bash` allow rule

- 読み取るだけのコマンドでも、**`$` やかっこといったシェルの記号が入っていると、許可が必要**になりました。
- プログラムから Claude を組み込んでいる場合の話です。

### 5. スキルに書いた `$20` のような金額が、引数で上書きされる不具合が直りました

> Fixed prices such as `$20` in skills and commands being overwritten by arguments; `$N` is now one digit, so use `$ARGUMENTS[10]` for later ones (anthropics/claude-code#87109)（CHANGELOG 2.1.347）
> Changed a `$N` written after one or two capitals, such as `ID$1`, to stay as written in skills and commands; use `$ARGUMENTS[1]` instead（CHANGELOG 2.1.347）
> Fixed subagents being unable to write `.md` files whose names start with report, summary, findings or analysis (anthropics/claude-code#44657, anthropics/claude-code#81475)（CHANGELOG 2.1.347）

原さんはスキルを多数お持ちなので、3つとも関わる可能性があります。

- **1つめ**: スキルやコマンドの文章に **`$20` のような金額を書くと、それが「20番目の引数」と解釈されて上書きされていました。** 直りました。
  - **ただし仕様が変わっています。** `$N`（引数の番号）は**1桁だけ**になりました。10番目以降を使いたいときは **`$ARGUMENTS[10]`** と書きます。
  - **つまり、`$10` 以降を引数として使っていたスキルがあれば、今日から意味が変わります。** 原さんのスキルにそういう書き方があるかは、私は見ていないので分かりません。
  - これは GitHub の報告番号付き（#87109）です。
- **2つめ**: **`ID$1` のように、大文字1〜2文字の直後に書いた `$N`** は、**そのままの文字として残る**ようになりました。引数として使いたいときは `$ARGUMENTS[1]` と書きます。
- **3つめ**: **サブエージェント（下請けの Claude）が、`report`・`summary`・`findings`・`analysis` で始まる名前の `.md` ファイルを書けない**不具合が直りました。報告番号が2つ付いています（#44657、#81475）。
  - 日本語の名前なら当たりませんが、**英語で `report-xxx.md` のような名前を付けさせていたなら、書けていなかった**ことになります。

### 6. 定期タスクが「完了」と誤表示される不具合が直りました

> [Claude Code on the web] Fixed scheduled tasks showing a run as completed when it had ended with a question from Claude（CHANGELOG 2.1.347）

- **Claude が質問を出して終わった定期タスクの実行が、「完了」と表示されていた**不具合が直りました。
- 原さんは定期実行が中心なので、**「終わったと出ているのに、実は質問で止まっていた」**ということがあったなら、これが原因の候補です。

### 7. 保存したファイルが、自分だけ読める形になりました

> Changed files that Claude saves from connectors and the web, when you're signed in to Claude: only you can read them on macOS and Linux, and macOS and Windows mark them as downloaded（CHANGELOG 2.1.347）

- **コネクタ（Square・Gmail・Google ドライブ・Google カレンダーなど）やウェブから Claude が保存したファイル**の扱いが変わりました。
- **macOS と Linux では、自分だけが読める権限**になります。
- **macOS と Windows では、「ダウンロードしたファイル」という印が付きます**（開くときに確認が出るたぐいの印です）。
- 原さんはコネクタを4つつないでいるので、**Claude が保存したファイルがこの扱いになります。**

### 期限の数え直し（JST 2026-12-15 基準）

| 期限 | 何が起きるか | 残り | 出典の強さ |
|---|---|---|---|
| **2026-12-17** | **Claude Desktop が4つの設定を受け付けなくなる**（名前が出たのは `chatTabEnabled`） | **2日** | 一次情報（CHANGELOG 2.1.340） |
| 2027-01-22 | Opus 4.5 の API 引退 | **38日** | 一次情報 |

**12月14日に期限だった2つについて**

- **単体版 Claude Design の終了** と **`limited` ネットワークのサンドボックスからの Claude API 呼び出し**は、どちらも昨日（12月14日）が期限でした。
- **今日取得した一次情報には、どちらについても「終わりました」という記述はありません。** リリースノートにも CHANGELOG にも触れられていません。
- 今日の検索では「**claude.ai/design は本日12月14日に閉じます**」という記述が出ましたが、**Anthropic のブログ記事のほうには「単体で Claude Design を使っている場合は、これまでどおり動き続けます」と書かれている**という指摘もありました。**検索結果自身が「変更履歴のほうがこのサイトについては具体的で新しいので、ブログの記述は慎重に扱ってください」と書いています。**
- **つまり、終わったのかどうかを私は確かめられていません。** 期限表からは外しましたが、**未確認の項目としては残します。**

---

## ③ 今日の変更（説明つき）

### (1) プラグインの API がベータを終えました（12月14日）

> The Plugins API is out of beta and no longer requires the `ce-plugins-2026-09-01` beta header. A request without the header must include a valid `anthropic-version` header. Its response has `content_scan.reason` values with underscores in place of hyphens, such as `credential_exposure` for `credential-exposure`. SDK and `ant` CLI releases that send the header get hyphens, so check code that compares these values before you upgrade.（Platform リリースノート 2026年12月14日）

- **プラグイン**＝Claude Code に機能を足すための、まとまった拡張です。その**一覧を取ったり、新しい版を公開したり、誰が使えるかを決めたりする API** です。
- **ベータ用のヘッダー（`ce-plugins-2026-09-01`）が不要**になりました。付けずに呼ぶときは、**`anthropic-version` ヘッダーを正しく付ける**必要があります。
- **ここが注意点です。** 応答の中の `content_scan.reason`（中身の検査で引っかかった理由）の値が、**ハイフンからアンダースコアに変わりました。** 例: `credential-exposure`（認証情報の露出）→ **`credential_exposure`**。
- **ベータ用ヘッダーを送る SDK や `ant` コマンドの版では、これまでどおりハイフンが返ります。** つまり**同じ API が、呼び方によって違う文字列を返す**状態です。
- リリースノート自身が「**更新する前に、この値を比べているコードを確認してください**」と書いています。
- できるようになることとして「Claude Enterprise の組織は、この API で**自社のプラグインの棚卸しをし、自社の仕組みから新しい版を公開し、誰が各プラグインを使えるかを管理できる**」と書かれています。
- **ドキュメントが26ページ増え、1ページ減りました。** ベータの置き場所（`api/beta/organization/plugins/...`）とは別に、**正式版の置き場所（`api/organization/plugins/...`）ができた**形です。
  - 増えたページ: プラグイン本体17ページ（一覧・取得・作成・更新・削除、版の一覧・取得・作成・ダウンロード、導入設定の一覧・更新・削除、共有の一覧など）、**配布元（marketplace）6ページ**（一覧・取得・更新、**アーカイブの検証**、**リポジトリの検証**）、API キーの削除2ページ、ベータ側の導入設定の更新1ページ
  - 減ったページ: ベータ側の `plugins/installation_settings/set`（「設定する」が「更新する」に置き換わった形）
- 原さんの使い方には関わりません（会社契約の管理者向けです）。

### (2) Claude Code のドキュメントが1ページ減りました

**この連載で、Claude Code のドキュメントからページが減ったのは今日が初めてです。**

- 消えたのは **`communications-kit`**（広報用の資料一式）のページです。
- **今日その場で確かめました。** そのアドレスは今も生きていますが、**HTTP 307（一時的な転送）**を返し、転送先は **`support.claude.com/en/articles/14555877-claude-code-communications-kit`** でした。
- つまり**ページが消えたのではなく、ドキュメントサイトからヘルプセンターへ移った**ということです。
- **転送先の `support.claude.com` は、このクラウド環境からは開けません。** 中身は確認できていません。
- これにともない、ドキュメントの数が **228ページ → 227ページ**（索引の全リンクは 239 → 238）になり、**11か国語すべての表示も 228 → 227 に同時に更新されました**。

### (3) `/eval-builder` が有料プランでベータ提供開始になりました

> Added `/eval-builder` (beta on paid Claude plans) to test `/code-review` on your past pull requests and see if a `REVIEW.md` change helps（CHANGELOG 2.1.347）

- 一昨日（12月12日）にドキュメントのページだけが先に出ていたものです。**今日、機能そのものが有料プランでベータ提供開始**になりました。
- 中身は「**過去のプルリクエスト（変更の提案）で `/code-review`（Claude によるレビュー）を試し、`REVIEW.md` にルールを足すと見逃しが減るかを確かめる**」というものです。
- プログラムを書く人向けの機能です。

### (4) Claude のアーティファクトを、タイトルで検索できるようになりました

> Added search to Claude's Artifact tool, so that it can find your artifacts by title（CHANGELOG 2.1.347）

- **アーティファクト**＝Claude が作る、文書・表・ページなどの成果物です。
- **Claude がアーティファクトを扱う道具に検索が付き、タイトルで自分のアーティファクトを探せる**ようになりました。
- つまり「前に作ったあれを直して」と言ったときに、**Claude 自身が探せる**ようになったということです。

### (5) `/ultrareview` を Esc で止めたのに、実は走っていて課金される可能性があった不具合が直りました

> Fixed Esc while `/ultrareview` starts saying "cancelled" when the review still ran and could bill you; it now stops it, or says that it couldn't（CHANGELOG 2.1.347）

- `/ultrareview` ＝念入りにレビューするコマンドです。
- **起動中に Esc を押すと「cancelled（中止しました）」と出るのに、実際にはレビューが走っていて、料金がかかる可能性があった**という不具合です。
- 今日から、**本当に止めるか、止められなかったときはその旨を言う**ようになりました。
- **「止めたつもりが課金されていた」**という種類なので、関係が薄そうでも書いておきます。

### (6) `/code-review` の対象と指摘のラベルが変わりました

> Changed `/code-review` with no target to review only the current branch of a Graphite or git-town stack. For all of it: `/code-review origin/main...HEAD plus uncommitted changes`（CHANGELOG 2.1.347）
> Changed `/code-review`'s findings: ones about security or your `REVIEW.md` are labeled, and "Important" is gone, because any finding with no label is important（CHANGELOG 2.1.347）

- **1つめ**: Graphite や git-town という道具で変更を積み重ねている場合、**対象を指定しないと「今いる枝だけ」をレビューする**ようになりました。全部見たいときは `/code-review origin/main...HEAD plus uncommitted changes` と書きます。
- **2つめ**: 指摘につくラベルが変わりました。**セキュリティに関するものと、自分の `REVIEW.md` のルールに関するものにはラベルが付きます。** そして**「Important（重要）」というラベルは無くなりました**。理由も書かれています。「**ラベルの付いていない指摘は、すべて重要だから**」。

---

## ④ 一行で流すもの（全72件）

### Claude Code 2.1.347 — サインイン・認証・組織（7件）

1. VS Code と裏セッションで、会話が**始めたときと違うアカウントや組織**で続こうとする前に確認が出るようになった（順次展開）
2. 端末管理（device management）経由の会社サインインを追加。会社の設定に `inferenceIdpOidc` と `ANTHROPIC_BASE_URL` を入れると、**`apiKeyHelper` のスクリプトなしで**自社の認証サービス経由でサインインできる
3. Enterprise の管理コンソールのサインインの期限が切れる**7日前から警告**が出るようになった（起動時、`claude -p` では標準エラー出力、`claude auth status` には日付で）
4. `/logout` と `claude auth logout` に、**取り消せなかった MCP サーバーのログインの名前を挙げる**警告を追加
5. ファイアウォール・プロキシ・会社の方針がリクエストを断った（403）とき、Claude Code が「`/login` を実行してください」と言ってしまう不具合を修正
6. 管理者がサーバー側の設定から `disableSideloadFlags` を外した後も、`--plugin-dir`・`--mcp-config`・`--agents` を付けたセッションが断られ続ける不具合を修正
7. `/logout` と `claude auth logout` が、**最近使った MCP サーバーのログインを取り消すよう頼む**ようになった（できる場合）。サーバーによっては**他のパソコンでもサインアウトされる**

### Claude Code 2.1.347 — MCP・スキル・プラグイン（6件）

8. Bedrock・Vertex・Foundry などのクラウドでも、**MCP サーバー由来のスキル**が使えるようになった（ベータ。`claude -p` を除く。管理者が会社の設定で `disableDirectMcpSkills` を `false` にした場合）
9. **MCP タスク（長く走るツールの呼び出し）**を、分岐・VS Code と Claude Desktop のサブエージェント・両アプリの Bedrock/Vertex/Foundry でも使えるようになった。`CLAUDE_CODE_DISABLE_MCP_TASKS=1` でオフにできる
10. プラグインの配布元を削除するときや `claude plugin prune` を実行するときに、**保存されたオプションや秘密を消せない場合に警告**を出すようになった
11. `/mcp` の「Re-authenticate（認証し直す）」が、一部のサーバーからサインアウトさせてしまう不具合を修正。古いトークンを取り消したいときは先に「Clear authentication」を選ぶ（anthropics/claude-code#113862）
12. HTTP の MCP サーバーが最初に出す道具の一覧が途中で切れたとき、または Claude Code が読み込んでいる最中に道具が変わったときに、**そのセッションの間ずっと道具が足りない・古いままになる**不具合を修正
13. 自分の `enabledPlugins` の設定に書いたプラグインが、まだパソコンに無いと読み込まれない不具合（anthropics/claude-code#76759）と、短い `claude -p` の実行で claude.ai のプラグインが一度も読み込まれない不具合を修正

### Claude Code 2.1.347 — セッション・会話・再開（6件）

14. チャンネル（`--channels`）からのメッセージが、Claude Code が道具を並べ終える前に届くとターミナルで失われる不具合を修正
15. worktree（作業用の複製）で `claude --continue` すると Claude Desktop の会話の古い写しが開く不具合と、`/resume` が止まった裏の会話を2回並べる・Claude に古い `CLAUDE.md` を渡す不具合を修正
16. `/rewind`（巻き戻し）が、消したメッセージが起動したエージェントを動いたまま残す不具合と、**ファイルに使える控えが無いときにそれを言わない**不具合を修正。`--rewind-files` は、何も戻せなかったときに終了コード1で終わるようになった
17. 細胞（セル）に ID が無い Jupyter ノートブックで、**Claude が違うセルを消したり上書きしたりする**不具合を修正
18. 止めたサブエージェントが、Claude アプリから遅れて届いたメッセージで再開してしまう不具合と、「Send now」がサブエージェントを裏に回すのではなく止めてしまうことがある不具合を修正
19. Claude が作業している最中に送った画像を、サブエージェントや道具が開けない不具合を修正

### Claude Code 2.1.347 — hooks・設定（4件）

20. `CLAUDE_ENV_FILE` に追記する `SessionStart` hook が、**再開するたび・まとめ直すたびに同じ行を足してしまう**不具合を修正（**これが積もると Bash のコマンドが全部失敗することがありました**）
21. `/clear` の後に `SessionStart` hook のメッセージが出ない不具合、指示に付けた `mcp_tool` hook のただの文字が Claude に届かない不具合、プラグインの `InstructionsLoaded` hook が `claude -p` の起動時に動かない不具合を修正
22. hook の `watchPaths` にとても大きなフォルダを指定していると**入力が数秒固まる**不具合と、キー割り当てのファイルがとても大きいと起動時に固まる不具合を修正
23. リポジトリの `core.hooksPath` が `~` で始まっていると、Claude Code が worktree を作った後に**そのリポジトリの git hook が動かなくなる**不具合を修正

### Claude Code 2.1.347 — 表示・入力・画面読み上げ（8件）

24. 起動時にメッセージを送ろうと Enter を押すと、**「全画面を試しませんか」という誘いを受け入れたことになって Claude Code が再起動し、メッセージが失われる**不具合を修正
25. `@./` のようなパスの一覧で、Windows では Tab が一覧を閉じてしまう不具合と、Enter や Tab が別の語を上書きする・似た名前のファイルを選んでしまう不具合を修正
26. 全画面モードでコピーした文字に、`@` や `/` のメニューの裏にある余分な行が混じる不具合と、「Jump to bottom」の表示の下の語が抜ける不具合を修正
27. 狭いウィンドウで `/memory` のファイル名と `/model` の既定のモデルが切れる不具合と、ウェブ検索の「don't ask again」が隠れる不具合を修正
28. 画面読み上げモード: 裏セッションの確認が Esc しか受け付けない不具合と、macOS のターミナルで VoiceOver が新しい文字を飛ばす不具合を修正
29. 全画面モードのマウス操作の改善: スクロールバー・パネルを閉じるボタン・スライダーの矢印がクリックしやすくなった
30. 画面読み上げモードの改善: 見出しと引用が「見出しです」「引用です」と言うようになり、`/` と `@` が候補の数を言うようになり、macOS のターミナルの VoiceOver は返答が終わってから読むようになった
31. tmux と iTerm2 のパネルで作業している仲間（teammates）が、そこで `←` を押したり `/background`・`/tui`・`/setup-bedrock`・`/setup-vertex` を実行するとチームから外れてしまう不具合を修正

### Claude Code 2.1.347 — 費用・記録（5件）

32. OpenTelemetry（動作記録の規格）の HTTP 送信に、**集約先に届かないときの再試行**を追加。あわせて IPv6 のアドレスと、接続先に `user:password@` を書く形に対応
33. Claude が助言役（advisor）に尋ねた後、`/cost` と状態表示が**実際には起きていないプロンプトキャッシュの取り逃し**を報告する不具合を修正（anthropics/claude-code#114031）
34. 赤い「Auto-update failed（自動更新に失敗しました）」の行が、**後の更新確認が成功しても終了するまで消えない**不具合を修正
35. OpenTelemetry の `claude_code.llm_request` の記録を変更: `gen_ai.request.model` から `[1m]` の印が外れ、`gen_ai.response.id` は**メッセージの ID** になった（失敗したリクエストには入らない）
36. mods（Claude の見た目や動きを変える拡張）向けの修正: まとめ直しの hook が消したメッセージが再開時に戻ってくる不具合、一部の他社モデルからの道具の呼び出しが失われる不具合、claude.ai のコネクタが2回目のサインインを求める不具合

### Claude Code 2.1.347 — プロバイダ・ネットワーク（10件）

37. `/effort` やまとめ直しの後に、**効き方の設定を落としたり書き換えたりする gateway の後ろで、毎回のやりとりが失敗する**不具合を修正。LiteLLM が古いモデルに切り替わったときに失敗する不具合も修正
38. **対応する IP アドレスを限定している会社の証明書**の後ろで、接続が失敗する不具合を修正
39. macOS: ワイルドカード（`*`）を使った `Read` の拒否ルールがあると、**ネットワークドライブやクラウドドライブでサンドボックスのコマンドの起動に数分かかる**不具合を修正（2.1.346 で起きていたもの）
40. Linux: `personality` というシステムの呼び出しを seccomp（システム呼び出しの制限）が塞いでいる環境で、Claude Code が起動時に落ちる不具合を修正
41. Bedrock・Google Cloud・Claude アプリの gateway での `/effort` と `ultrathink` の改善: **新しいモデルでは、効き方を変えてもプロンプトキャッシュが保たれる**ようになり、`ultrathink` はそのやりとりを **xhigh** で実行するようになった
42. Bedrock・Vertex・Foundry、および記録送信を切っている場合の読み取りの改善: **@ で指定した短い PDF を開き、長い PDF は最初の10ページを読み、一度に最大500ファイルまで探せる**ようになった
43. 同じ環境でのまとめ直しの改善: **途中で切られたスキルがどれかを Claude に伝える**ようになり、読み込み直せるようになった
44. gateway の後ろや Bedrock・Vertex・Foundry で、**理由の分からない 400 エラーからの立ち直り方を変更**。1回やり直し、それでも駄目なら `/clear` するまで任意の API 機能をオフにする
45. Bedrock・Google Cloud・Claude アプリの gateway へのリクエストに、**ベータ用のヘッダーが1つ増えた**。プロキシが断る場合は通すか、`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` で全部外す
46. 独自の接続先・gateway・Bedrock・Vertex・Foundry での**最初の応答を待つ時間が、5〜6分から5分ちょうど**になった。長く待ちたいときは `CLAUDE_STREAM_IDLE_TIMEOUT_MS` を上げる

### Claude Code 2.1.347 — その他の修正（6件）

47. `claude -p` の plan モードが、**存在しない道具を探してやりとりを浪費してから**計画を出す不具合を修正
48. `claude purge`（データの消去）が、**実際には残す記憶（worktree のものなど）まで「削除します」と言う**不具合を修正。残すものを警告するようになった
49. `/design-sync` が一部のフォント・部品・ドキュメントを取りこぼす不具合と、一部の通知やダイアログが切れる不具合を修正
50. ディスクが**空き inode（ファイルの管理枠）の数を報告しない**とき、失敗したコマンドの原因を「inode 不足」のせいにしてしまう不具合を修正（anthropics/claude-code#113387）
51. Windows: Astrill VPN が入っていると起動時に落ちる不具合を修正
52. Windows: フォルダとファイルのリンクが、**見えない Explorer のウィンドウで開く**不具合を修正

### Claude Code 2.1.347 — その他の変更（7件）

53. API キーまたは Console のアカウントでサインインしている人向けに `/desktop` と `claude --desktop` を追加。**`/desktop` はセッションを Claude Desktop へ写す前に確認する**
54. plan モードが、**こちらの希望がはっきりしないときは、計画を立てる前により多く確認する**ようになった
55. `/remote-control <メッセージ>` が、Remote Control をオンにしてそのメッセージを Claude に送るようになった。セッションに名前を付けるには `/rename`。オフにするには `/remote-control off`
56. `claude remote-control --only-plugins claude-science` の変更: root でも `--dangerously-skip-sandbox` を付ければ使え、ジョブスケジューラがある環境では GPU について確認し、ほとんどの更新では確認しなくなった
57. この `rm` の検査のために Claude の `PATH` を変更。Bazel 8 以前が Claude と交互の作業中にビルドし直す場合は、設定に `--action_env=PATH=<自分の PATH>` と `--host_action_env=PATH=<自分の PATH>` を足す
58. gateway 向けのヒントのヘッダーの変更: tmux や iTerm2 のパネルの仲間は、`x-claude-code-request-class` に `main` ではなく **`subagent`** を送るようになった
59. mods の読み込み・読み込み直しのような**定型の行を記録から外す**ようになった（失敗は今までどおり出ます）

### Claude Code 2.1.347 — セルフホスト実行役（4件）

60. **再起動なしでの秘密情報の入れ替え**に対応。指揮役が `--environment-secret-file` から新しい秘密情報を拾う
61. Linux のメモリ不足について、ログの警告と `/metrics` の計測値2つを追加。`GET /healthz` に `connected` と `last_error` を追加し、**実行役が受け取りに行かない理由**が分かるようになった
62. 1つのセッションの出力の読み取りに失敗すると、**実行役が終了して全セッションを止めてしまう**不具合を修正
63. （互換性のない変更）`--nested-model-access` とサーバー側の設定を使うセッションの中で、**古い Claude Code を起動すると断られる**ようになった。更新するか、この設定をオフにする

### Claude Code 2.1.347 — クラウドセッション・Remote Control（6件）

64. Team と Enterprise の所有者向けの設定を追加。**個人のクラウド環境を使えなくして、組織で共有している環境でしか新しいセッションを始められないようにする**
65. クラウドセッションで Claude が複数のファイルを送ってきたときのための「**Download all（全部ダウンロード）**」ボタンを追加
66. セルフホストの実行役のセッションで、**MCP サーバーのフォームやリンクの要求が表示されない**不具合を修正（Claude が時間切れまで待ち続けることがありました）
67. 一部のクラウドセッションが、**保存できない環境設定の編集を持ちかけてくる**不具合を修正
68. Remote Control: **Claude が取りかかる前に Stop を押したのにメッセージが走ってしまう**不具合と、auto モードの確認が待っている間に Claude Desktop と VS Code のセッションが「待機中」と表示される不具合を修正
69. [Remote Control] 切断されたターミナルのセッションで、**メッセージを送ると Claude が返答しているように見えてしまう**不具合を修正。ページに「再接続するまでメッセージは待ちます」と出るようになった

### Claude Code 2.1.347 — Windows（1件）

70. Windows: **ネットワークドライブに割り当てたフォルダ**のプロジェクトで、起動が速くなった

### ドキュメントの数（2件）

71. Claude Code のドキュメント索引で、**11か国語すべての表示が 228ページ → 227ページ** に更新された（③(2) の削除にともなうもの。英語も 228 → 227）
72. Platform のドキュメント索引で、**英語が 1,126 → 1,151ページ**（+25）。**11か国語の表示は 417ページのまま**で、**翻訳はまだ追いついていません**

### 件数の内訳

2.1.347 は全109件。VS Code 拡張の19件を除いて**90件**です。そのうち**②と③で本文として説明したのが20件**で、**残り70件を上に全部書いています**。

**70 + 20 = 90。VS Code 拡張の19件以外は1件も落としていません。**

④ の72件の内訳は、この **70件** ＋ **ドキュメントの数の2件**です。Platform リリースノートの12月14日の1件と、増えた26ページ・減った1ページは ③(1) で、Claude Code の減った1ページは ③(2) で扱っています。

**VS Code 拡張の19件について**: 原さんのプロフィールで「省いてよい」とされている範囲なので中身は追っていません。**件数だけ記録します。**

---

## ⑤ 📊 定点観測

| 項目 | 今日 | 前日 |
|---|---|---|
| Claude Code CHANGELOG の最新版 | **2.1.347** | 2.1.346 |
| npm で公開されている版 | **2.1.347**（同日に一致） | 2.1.346 |
| 実際に出たのに npm に無い版 | **0件**（3日連続） | 0件 |
| npm が求める Node.js の版 | **18 以上**（変化なし） | 18 以上 |
| 存在しないバージョン番号（累計） | 320・324・338・342・343・344（今日の追加なし） | 同じ |
| Platform ドキュメント（英語ページ） | **1,151**（+25） | 1,126 |
| Platform ドキュメント（索引の全リンク） | **1,157** | 1,132 |
| Platform ドキュメント（各言語の表示） | **417**（据え置き・追いついていない） | 417 |
| Claude Code ドキュメント（英語ページ） | **227**（**−1。この連載で初めて減りました**） | 228 |
| Claude Code ドキュメント（索引の全リンク） | **238** | 239 |
| Claude Code ドキュメント（各言語の表示） | **227**（英語と同時に更新） | 228 |
| 価格表 | **変化なし**（ファイルごとバイト単位で前日と同じ） | — |
| モデル引退予定表 | **変化なし**（ファイルごとバイト単位で前日と同じ） | — |
| モデル一覧 | **変化なし**（ファイルごとバイト単位で前日と同じ） | — |

### 日付が決まっていないもの

- **auto モードの「組み込みの安全確認」の終了** → 2.1.339 から警告が出ていますが、**2.1.347 に `safety check` は0件**で、日付も書かれていません。今日は auto モードに別の変更が3件入りました（②の2）
- Sonnet 4.5 の Amazon Bedrock 上での停止日 → **未発表**
- 会社配布プラグインの自動更新が既定になる「2026-11-30 以降のリリース」→ **2.1.347 でも切り替わっていません**（`extraKnownMarketplaces` が0件）
- Claude Haiku 4.5 は「2026-10-15 より早くは引退しない」日を過ぎて **61日**。引退予定表では今日も **Active**
- Ultra プランの**開始日**は今日も記録されず **51日**

### 数日で向きが変わった変更（累計12件。今日1件追加）

1. セルフホスト実行役の終了コード 1 → 0（321/322）→ 1（323）
2. セッション間メッセージ上限 10 → 20（11/10）→ 100,000（11/13）
3. `max_tokens` の自動やり直し 追加（326）→ 削除（329）→ 復活（330）
4. Code Mode の「Agent stalled」: 332 で修正 → 333 で再発 → 334 で再修正
5. セッションが無言で答えなくなる不具合: 335 で発生 → 336 で修正
6. `--allowedTools` / `--tools` の一覧で起動が止まる不具合: 333 で発生 → 337 で修正
7. 利用上限時のクラウドセッションの繰り返し拒否要求: 337 で修正 → 339 で取り消し → 340・341 で修正
8. プラグインが更新で切れる不具合: 339 で発生 → 340 で修正
9. Vertex のリクエストが断られる不具合: 340 で発生 → 341 で修正
10. macOS の管理用プロファイルの `cleanupPeriodDays`: 341 で効くようにした → 345 で「また無視する」に戻した
11. Claude Desktop のサンドボックスと保存済みログイン: 341 で読めなくした → 345 で一部「また読める」に戻した
12. **macOS で、ワイルドカードの `Read` 拒否ルールがあるとサンドボックスのコマンドの起動が遅くなる不具合: 346 で発生 → 347 で修正**（今日追加。④39番。CHANGELOG 自身が「regression in 2.1.346」と書いています）

### 連続して直されている系統

- **Stop まわり: 3日ぶりに再開**（340 → 341 → 345 → 346 → 12月14日は新リリースなし → **347 で Remote Control の2件**。④68・69番）
- **auto モードの締め直し: 今日は「締める」ではなく「使いやすくする」方向**（ブロックされた操作をその場で許可する確認の追加）
- **「消すコマンドの抜け道」: 今日2件**（`rm` の安全検査、`xargs` 経由の許可ルールの無効化）

### Code Mode 関連の累計修正件数

**91件（6日連続で同じ）。2.1.347 に Code Mode の項目は0件**でした。

### 今日の不具合報告番号付きの修正（10件）

GitHub の報告番号が付いた修正が今日は**10件**ありました。**この連載で最多です。**

- #87109 スキルの `$20` が引数で上書きされる（②の5）
- #44657・#81475 サブエージェントが report などで始まる `.md` を書けない（②の5）
- #113862 `/mcp` の Re-authenticate がサインアウトさせる（④11番）
- #76759 `enabledPlugins` のプラグインが読み込まれない（④13番）
- #114031 `/cost` が起きていないキャッシュの取り逃しを報告（④33番）
- #113387 inode 不足のせいにされる（④50番）
- #115157・#116606・#91945 **VS Code 拡張の19件のうちの3件**（中身は追っていません）

---

## ⑥ 🔗 出典

**一次情報（今朝 8/8 すべて HTTP 200 で取得成功）**

- Claude Code CHANGELOG — https://code.claude.com/docs/en/changelog.md （1,640,502バイト・+16,461）
- Claude Code ドキュメント索引 — https://code.claude.com/docs/en/llms.txt （54,803バイト・**−247**）
- Platform リリースノート — https://platform.claude.com/docs/en/release-notes/api.md （169,060バイト・+687）
- Platform ドキュメント索引 — https://platform.claude.com/docs/en/llms.txt （132,025バイト・+2,659）
- モデル一覧 — https://platform.claude.com/docs/en/about-claude/models/overview.md （20,341バイト・**変化なし**）
- モデル引退予定 — https://platform.claude.com/docs/en/about-claude/model-deprecations.md （14,471バイト・**変化なし**）
- 価格 — https://platform.claude.com/docs/en/about-claude/pricing.md （42,005バイト・**変化なし**）
- npm 公開版 — https://registry.npmjs.org/@anthropic-ai/claude-code/latest （2.1.346 → **2.1.347**）

**今日その場で確かめたこと**

- **8つのうち3つが、前日とファイルごとバイト単位で完全一致**（価格・モデル一覧・モデル引退予定）
- 両方のドキュメント索引の URL を並べて比較。**Claude Code は1ページ減（追加0）、Platform は26ページ増・1ページ減**
- **減った `communications-kit` のページを直接取得して確認。HTTP 307（一時的な転送）で、転送先は `support.claude.com/en/articles/14555877-claude-code-communications-kit`**（その先は読めません）
- 2.1.347 に `extraKnownMarketplaces` が**0件**、`Code Mode` が**0件**、`safety check` が**0件**であることを確認
- プラグイン API の説明ページを直接取得（HTTP 200・169,102バイト）。**今日のリリースノートに書かれている内容と同じ範囲のページであることを確認**（全文は読んでいません）

**今日の検索（二次情報・未確認）**

昨日が期限だった単体版 Claude Design について検索しました。

- 「**claude.ai/design は本日12月14日に閉じるので、それまでにプロジェクトを移すかダウンロードしてください**」という記述が出ました。
- 一方で「**Anthropic のブログ記事には『単体で Claude Design を使っている場合は、これまでどおり動き続けます』と書かれていて、変更履歴の12月14日の終了日と食い違う**」という指摘も同じ検索結果に出ました。**検索結果自身が「変更履歴のほうがこのサイトについては具体的で新しい通知なので、ブログの記述は慎重に扱ってください」と書いています。**
- Cowork については「Pro と Max で今後数週間かけて順次展開、他のプランは後から」「**Claude Docs と Claude Slides をベータで出した**」「**Claude Design・Slides・Docs で作ったものは、1つの共有できるリンクに置かれ、スマホからも開ける**」という記述が出ました。
- **どれも一次情報では確認できていません。**

参考にした検索結果のページ: [Claude Design が Claude の中に移りました（変更履歴）](https://claude.com/changelog?feature=artifacts)、[Claude Cowork とチャットは1つの Claude になりました（ブログ）](https://claude.com/blog/cowork-is-now-claude)、[同（記事版）](https://claude.com/resources/articles/cowork-is-now-claude)、[Claude Cowork](https://www.claude.com/cowork)、[VentureBeat](https://venturebeat.com/ai/anthropic-is-killing-off-cowork-and-folding-it-into-claude-launching-claude-docs-and-claude-slides)、[absolutegeeks](https://www.absolutegeeks.com/tech-news/anthropic-kills-standalone-claude-cowork-and-puts-everything-inside-claude/)、[The New Stack](https://thenewstack.io/anthropic-claude-unified-interface/)（いずれもこの環境からは開けず、検索結果の要約だけを見ています）

**未確認のまま持ち越しているもの（出典つき）**

| 項目 | 出典 | なぜ未確認か |
|---|---|---|
| **単体版 Claude Design は昨日で終わったのか** | **今日の検索（変更履歴は「12月14日に閉じる」、ブログは「これまでどおり動く」）** | **出典どおしが食い違ったまま。一次情報のどちらのページも読めない** |
| **`limited` サンドボックスからの Claude API 呼び出しが昨日で断られるようになったのか** | 12月13日に取得した一次情報の期限記述 | 今日のリリースノートにも CHANGELOG にも、実施されたという記述がない |
| **`communications-kit` ページの中身と、ヘルプセンターへ移った理由** | **今日の HTTP 307 の確認** | 転送先の `support.claude.com` が読めない |
| **プラグイン API の `content_scan.reason` が、どの SDK の版からアンダースコアになるのか** | **Platform リリースノート 2026年12月14日** | 「ヘッダーを送る版はハイフン」としか書かれておらず、版の番号がない |
| **`$10` 以降を引数に使っているスキルがあるかどうか** | **CHANGELOG 2.1.347** | 原さんのスキルの中身を見ていない |
| Cowork のアーティファクトが正式版になった日 / デスクトップのアーティファクトアプリの日付 / ZDR の組織での有効化の日 | 12月14日の検索1件ずつ | 日付が出ていない |
| Cowork とチャットの統合の3つの日付（9/16 発表・10/23 Enterprise・11/12 Team） | 12月14日の検索1件 | 一次情報が読めない |
| Claude Docs と Claude Slides のベータ | 12月11日・14日・15日の検索 | 一次情報が読めない |
| Claude Design の6月17日の大型更新 | 12月14日の検索1件 | 12月6日に拾った「4月に登場」との関係が判断できない |
| Node の必要版が下がったことと、「6月の版が入る」修正が同じ原因か | npm の情報（12月13日）＋ CHANGELOG 2.1.346 | 2つを結びつけて書いた文章がどこにもない（私の推測） |
| `limited-sandbox-api-calls` の残り3ページの中身 | 新ページ（12月13日） | 概要1ページしか読んでいない |
| 「プロジェクトタグでコストコード別に支出を追う」（11月・ベータ） | 12月13日の検索1件 | 日付も一次情報も確認できない |
| Cowork が組織のモデル一覧未読込でタスクを始めない不具合の修正 | 12月13日の検索 | どのリリースか特定できない |
| Cowork の定期タスクの不具合修正2件の日付 | 12月12日の検索 | 日付が特定できず、一次情報も読めない |
| 「Security posture」が「Security center」に改名された理由 | 12月9日の節の書き換え（12月11日に発見） | 書き換えの説明がない |
| auto モードの「組み込みの安全確認」が終わる日付 | CHANGELOG 2.1.339 | 2.1.347 にも日付が書かれていない |
| 原さんの環境が auto モードなのは設定か、12月10日に直った不具合によるものか | CHANGELOG 2.1.341 | 原さんの設定ファイルを見ていない |
| 12月17日に受け付けられなくなる残り3つの設定（**あと2日**） | CHANGELOG 2.1.340 | 4つのうち `chatTabEnabled` しか名前が出ていない |
| `eligibility_lists`（対象者一覧）が何のための一覧か | 新ページ4つ（12月9日）＋説明ページ1つ（12月10日） | `check-eligibility` をまだ読んでいない |
| 過去に二重に数えられた利用量がどうなるのか | CHANGELOG 2.1.339 | 書かれていない |
| 12月9日に Team 契約で「月次まとめ」が既定オンになったか | 12月7日・10日・11日の検索（4回中3回が「月次まとめ」） | 一次情報に該当の記述が0件 |
| Claude Desktop のリリースチャンネルが出た日付 | 11月17日と11月24日で食い違い | 日付が載るページが読めない |
| zstd のセキュリティ問題の中身 | CHANGELOG 2.1.325 | 記述が一行のみ。CVE 番号も詳細もない |
| 自前の環境の実行役が設定を Anthropic に通知する目的 | CHANGELOG 2.1.337 | 何のために送るのか書かれていない |
| Console の旧 URL がまだ生きているか | 12月4日の差分 | 確認していません |
| 「アカウントの作成日」を基準にする説明が外された理由 | 12月3日・4日の差分 | 理由が書かれていない |
| Claude Code の Slack のページが目次から外れた理由 | 12月3日の差分 | ページ自体は HTTP 200 で生きている |
| Fable 5.2 のリリースノートから段落が消えた理由 | 12月3日の差分 | 理由が書かれていない |
| Claude Sonnet 4 が Bedrock で止まったのか | 12月3日のラベル変更 | 告知文がない |
| Sonnet 4.5 が Amazon Bedrock で止まる日 | 引退予定表の注記 | 日付が書かれていない |
| チャットと Cowork で記憶が共通になった（2026-08-25） | 11月30日の検索結果1件 | 一次情報が読めない |

**読めなかったもの**

このクラウド環境からは `www.anthropic.com` / `www.claude.com` / `claude.com` / `support.claude.com` / `status.anthropic.com` が開けません。**今日ドキュメントから消えた `communications-kit` の転送先も、まさにその `support.claude.com` です。**

---

気になるものがあれば、そのまま聞いてください。

---

過去のダイジェスト一覧は [INDEX.md](INDEX.md) を参照してください。
