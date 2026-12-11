<!-- このファイルは scripts/finalize.sh が自動生成します。直接編集しないでください。 -->
<!-- 編集する場合は digests/2026-12-12.md を直してから finalize.sh を再実行してください。 -->

# Claude まわりの今日の更新（2026-12-12 JST）

## ① 今日の要点

- Claude Code **2.1.346**。**83件**（うち修正37件）。VS Code 拡張の16件を除いて **67件**です。
- **変わったのは3つだけ**です。Claude Code の CHANGELOG と、両方のドキュメント索引。**Platform のリリースノート・価格・モデル一覧・モデル引退予定・npm の5つは、前日とバイト単位で完全に同じ**でした。
- **データが消える系の不具合が2件直っています。** 裏セッションを削除すると**別のセッションが使っている作業フォルダを、未コミットの変更ごと消してしまう**不具合と、**一部の行だけを指摘すると Claude が自分の編集を取り消してしまう**不具合です。
- **単体版 Claude Design の終了まであと2日**（12月14日）。今日の検索で**移行の中身がかなり分かりました**（②の1）。**チャットとコメントは移りません。プロジェクトも移行ツールでは移らず、終了後に削除されると書かれています。**
- **サンドボックス（Claude のコマンドを囲いの中で動かす仕組み）の説明ページが4ページまとめて新設**されました。そのページに「**サンドボックスはセキュリティの境界ではありません**」とはっきり書かれています（③(1)）。
- npm で公開されている版は **2.1.341 のまま**。出たのに npm に無いのは 2.1.345 と 2.1.346 の2件です。

---

## ② ⚠️ 今の使い方が変わるもの

### 1. 【あと2日】単体版 Claude Design の移行について、今日かなり分かりました

**12月14日に claude.ai/design が終了します。残り2日です。** これは一次情報（CHANGELOG 2.1.302）で日付が確定している唯一の近い期限です。移行の中身はずっと「未確認」で持ち越していましたが、今日の検索で以下が出ました。**すべて二次情報（検索結果）で、一次情報のページは読めていません。**

検索結果が言っていること:

- **デザインシステム**（色・書体などのまとまり）→ **公式の移行ツールが運びます。** 「Migrate again（もう一度移行する）」というやり直しの選択肢があり、**Claude の中で編集したものは2回目の移行で「飛ばされた」と出る**ので、編集が上書きされないようになっているそうです。
- **プロジェクト** → **移行ツールでは運ばれません。** 終了日まではそのまま使えて、**終了後に削除される**と第三者の案内が書いています。一方で Anthropic の変更履歴には「プロジェクトを移す選択肢がある」と書かれていて、**有料プランに順次展開中**とのことです。**ここは食い違っています。**
- **チャットとコメント** → **移りません。** 「Claude とのチャットと、プロジェクト・デザインシステムへのコメントは単体版に残り、終了後に削除される」と書かれています。**これまで「移らない可能性」と書いていたものが、「移らない」とはっきり書かれた形です。**
- **一括ダウンロード** → **出典が食い違っています。** ある案内は「一括ダウンロードが順次展開中」と言い、別の案内は「一括ダウンロードは無い」と言っています。**複数の出典が「プロジェクトごとの ZIP 書き出し」を代わりの手段として挙げています**（特に無料プランの場合）。Anthropic の変更履歴にも「**所有者は12月14日より前に ZIP でダウンロードできる**」とあります。
- 終了後は claude.ai/design が Claude 本体に転送されます。Claude Design は **Claude の中の「アーティファクトの種類」の1つ**として、全プランで使えるようになったそうです。

**検索結果自身が「詳しい案内のほとんどは第三者のサイトからなので、Anthropic のヘルプ記事と変更履歴で確かな手順を確認してください」と書いています。** そのヘルプ記事（`support.claude.com`）は、このクラウド環境からは開けません。

原さんが単体版 Claude Design を使っていたかは私には分かりません。**使っていなければ何もすることはありません。**

### 2. 裏セッションの削除で、別のセッションの作業フォルダが消えてしまう不具合が直りました

> Fixed deleting a background session in `claude agents` also deleting a worktree that another session uses, with its uncommitted changes（CHANGELOG 2.1.346）

- **worktree（作業フォルダ）**＝同じリポジトリを別の場所にもう1つ広げた、作業用の複製です。
- `claude agents` の画面で裏セッションを削除すると、**別のセッションが使っている作業フォルダまで、保存していない（コミットしていない）変更ごと消えていました。**
- **作業内容が失われる不具合です。** 直りました。

### 3. 一部の行だけを指摘すると、Claude が自分の編集を取り消してしまう不具合が直りました

> Fixed Claude sometimes undoing your edits to a file it wrote, after you mention only some lines of that file（CHANGELOG 2.1.346）

- Claude が書いたファイルについて、**その一部の行だけを指摘すると、Claude が（原さんが加えた）編集を取り消してしまう**ことがありました。
- これも**書いたものが消える**系です。直りました。

### 4. Esc と Stop のまわりが2件直りました

> Fixed Claude often ignoring your next message after you press Esc on `/compact` or a `!` command, or `/rewind` to a command（CHANGELOG 2.1.346）
> Fixed cloud and self-hosted sessions sometimes running an old message again after you press Stop, and Stop not ending a `/loop` that sets its own pace（CHANGELOG 2.1.346）

- 1つめ: `/compact`（会話のまとめ直し）や `!` で始めるコマンドの途中で **Esc を押すと、その後の自分のメッセージがよく無視されていた**不具合が直りました。コマンドへの `/rewind`（巻き戻し）でも同じでした。
- 2つめ: **Stop を押したあと、クラウドとセルフホストのセッションが古いメッセージをもう一度走らせてしまう**不具合と、**自分でペースを決める `/loop`（繰り返し実行）を Stop で止められない**不具合が直りました。
- Stop まわりの修正は**4日連続**です（2.1.340 → 341 → 345 → 346）。同じ系統が場所を変えて何度も直されています。

### 5. auto モードが、hook が実行するスクリプトへの編集も検査するようになりました

> Changed auto mode to check Claude's edits to scripts that your `PreToolUse` and `PermissionRequest` hooks run（CHANGELOG 2.1.346）

- **hook**＝Claude が何かする前後に自動で走らせる、自分用の処理です。`PreToolUse` は「道具を使う前」、`PermissionRequest` は「許可を求めるとき」に走ります。
- auto モードは今日から、**その hook が実行するスクリプト自体への Claude の編集も検査する**ようになりました。
- 昨日の2件（スキルの hook からの承認を無視する／サンドボックスの Bash も同じように検査する）に続く**3件目の締め直し**です。「hook を書き換えて検査をすり抜ける」経路をふさいだ形です。

### 6. CLAUDE.md が大きいと長い会話が落ちる不具合が直りました

> Fixed long conversations failing with "Prompt is too long" after a large `CLAUDE.md` changes, and summaries being cut off at the end when the model reaches its output limit（CHANGELOG 2.1.346）

- **CLAUDE.md**＝そのプロジェクト用の指示をまとめて書いておくファイルです。
- **大きな CLAUDE.md が変わった後に、長い会話が「Prompt is too long（指示が長すぎます）」で失敗する**不具合が直りました。
- あわせて、**モデルの出力上限に達したときに要約が末尾で切れてしまう**不具合も直りました。
- 昨日は「MCP の道具が大きすぎて同じエラーで固まる」不具合が直っています。**同じエラーの別の原因が、2日続けて1つずつ直っている**形です。

### 7. スキルとコマンドの取り違えが3件直りました

> Fixed picking a built-in command such as `/login` in the `/` menu running a skill of the same name（CHANGELOG 2.1.346）
> Fixed `cp` and `sed` asking for permission to edit files in skill, agent, command and `--plugin-dir` folders when they only read them（CHANGELOG 2.1.346）
> Fixed skills with `context: fork` reporting only success when their agent hit `maxTurns`, or when `general-purpose` ran because their agent wasn't loaded（CHANGELOG 2.1.346）

原さんはスキルを多数お持ちなので、3つとも関わる可能性があります。

- **1つめ**: `/` のメニューで `/login` のような**組み込みのコマンドを選んだのに、同じ名前のスキルが走ってしまう**不具合が直りました。
- **2つめ**: `cp`（コピー）や `sed`（置換）が、スキル・エージェント・コマンドのフォルダのファイルを**読むだけなのに「編集の許可」を求めてくる**不具合が直りました。確認が1つ減ります。
- **3つめ**: `context: fork` を付けたスキル（別の作業場所で動かすスキル）が、**やりとりの上限（`maxTurns`）に達したときや、指定したエージェントが読み込まれず汎用のものが代わりに走ったときに、「成功」しか報告しない**不具合が直りました。**失敗が成功として返ってきていた**わけで、気づきにくい類です。

### 8. 定期実行に関わる2件が直りました

> Fixed subagents ending early, without a result, after they start a Monitor, and sometimes losing their task when they're resumed（CHANGELOG 2.1.346）
> Fixed commands with a `timeout` over 10 minutes being stopped early in `claude -p`, the Agent SDK and cloud sessions（CHANGELOG 2.1.346）

- 1つめ: **サブエージェント（下請けの Claude）が Monitor（見張りの仕組み）を起動した後、結果を出さずに早く終わってしまう**不具合と、**再開したときに自分のタスクを忘れてしまう**不具合が直りました。
- 2つめ: **10分より長い時間制限（`timeout`）を付けたコマンドが、早く止められてしまう**不具合が直りました。対象は `claude -p`（画面なしの実行）、Agent SDK、**クラウドセッション**です。
- 原さんは定期実行が中心なので、**長い処理が途中で切られていたなら、この2件が原因の候補です。**

### 9. 秘密の値が隠れるようになり、プラグイン削除に警告が付きました

> Changed `claude mcp get` to hide secret header and environment values, such as `Authorization` tokens; scripts that read them now get `[REDACTED]`（CHANGELOG 2.1.346）
> Added a warning to `claude plugin uninstall` and `/plugin` when a plugin's saved options or secrets may not have been deleted, with what to do next（CHANGELOG 2.1.346）

- 1つめ: `claude mcp get`（つないだ道具の設定を表示するコマンド）が、**`Authorization` トークンなどの秘密の値を `[REDACTED]`（伏せ字）にする**ようになりました。**それを読んでいたスクリプトがあれば動かなくなります。**
- 2つめ: プラグインを削除するとき、**保存されたオプションや秘密が消えていないかもしれない場合に警告が出て、どうすればよいかも表示される**ようになりました。
- どちらも「鍵が残る・漏れる」方向を締めた変更です。

### 期限の数え直し（JST 2026-12-12 基準）

| 期限 | 何が起きるか | 残り | 出典の強さ |
|---|---|---|---|
| **2026-12-14** | **単体版 Claude Design（claude.ai/design）の終了。チャットとコメントは移らず、終了後に削除される** | **2日** | **日付は一次情報（CHANGELOG 2.1.302）。移行の中身は今日の検索（二次情報）** |
| **2026-12-17** | **Claude Desktop が4つの設定を受け付けなくなる**（名前が出たのは `chatTabEnabled`） | **5日** | 一次情報（CHANGELOG 2.1.340） |
| 2027-01-22 | Opus 4.5 の API 引退 | **41日** | 一次情報 |

---

## ③ 今日の変更（説明つき）

### (1) サンドボックスの説明ページが4ページまとめて新設されました

ここ数日サンドボックス（Claude のコマンドを囲いの中で動かす仕組み）の変更が続いていましたが、今日**説明ページが4ページ増えました**。今日その場で2ページ読みました。

- `sandbox-setup`（設定の仕方・HTTP 200・15,238バイト）
- `sandbox-admin-config`（会社の管理者向けの設定・HTTP 200・17,374バイト）
- `sandbox-reference`（設定項目の一覧）
- `sandbox-troubleshooting`（困ったとき）

ページの書き出しに、**はっきり書かれていることがあります。**

> Bash sandboxing limits where Claude's shell commands can write and which websites and servers they can connect to. Use this page to turn it on and change those limits. **Bash sandboxing isn't a security boundary.**
> （Bash のサンドボックスは、Claude のシェルコマンドが**どこに書き込めるか**と**どのウェブサイトやサーバーにつなげるか**を制限します。このページでオンにしたり制限を変えたりします。**Bash のサンドボックスはセキュリティの境界ではありません。**）

- **「セキュリティの境界ではない」**＝悪意のあるものを確実に止める壁としては作られていない、という意味です。あくまで**事故を減らすための囲い**だ、と公式が書いています。
- 必要なものは OS ごとに違います。**macOS は何も入れずに動きます。** Linux と WSL2 は `bubblewrap` と `socat` という2つのプログラムを入れてから Claude Code を再起動します。

今日のサンドボックス関連の変更も6件ありました。

- `sandbox.allowNewRepositories` を macOS 向けに追加。オンにすると、囲いの中のコマンドが**プロジェクトの中に git リポジトリを作ったり clone したりできる**ようになります。
- （**互換性のない変更**）Linux で、囲いは **PATH（コマンドを探す場所）の先頭に別のものがあっても、システムの `bwrap` と `socat` を使う**ようになりました。別のものを使いたいときは会社の設定の `sandbox.bwrapPath` / `sandbox.socatPath` で指定します。
- 囲いが **Claude Code 自身のプログラムを読み取り専用に保つ**ようになりました。**プロジェクトが Claude Code や Agent SDK をインストールする作りなら、`npm ci` や更新は囲いの外で実行する**必要があります。
- 鍵に `allowRead`（読み取り許可）を付けていても、`~/.ssh` やその中のファイルがリンク（symlink）のとき、または `allowRead` に `~` も入れているときに、囲いの中の Git over SSH が失敗する不具合が直りました。
- macOS: 囲いが許している `hw.ncpu`（CPU の数）などの値でも `sysctl` が失敗する不具合が直りました。許していない値は、エラーを出さずに出力から外れるようになりました。
- Linux: 囲いの中のコマンドが、**隠しフォルダの `~/.ssh`・`~/.aws`・`~/.okta` に書いたものを黙って失っていた**不具合が直りました。今はほとんどの場合**エラーになって失敗する**ようになりました（黙って消えるより分かる、ということです）。

### (2) 記録（OpenTelemetry）まわりが4件変わりました。うち1つは「どのアプリから来たか」が付く話です

**OpenTelemetry**＝プログラムの動きを記録して外の監視ツールに送るための共通規格です。

- **`cc_entrypoint` が付くようになりました。**

> Added `cc_entrypoint`, the name of the Claude Code app in use, to `metadata.user_id` in requests through an LLM gateway; `CLAUDE_CODE_ATTRIBUTION_HEADER=0` leaves it out

  - **LLM gateway**＝会社が社員の Claude へのリクエストをまとめて1か所に通す仕組みです。
  - その gateway を通るリクエストの `metadata.user_id` に、**使っている Claude Code アプリの名前（ターミナルなのか、デスクトップアプリなのか等）が入る**ようになりました。
  - **外したいときは `CLAUDE_CODE_ATTRIBUTION_HEADER=0` を設定します。**
  - 原さんは個人の契約で gateway を通していないはずなので、対象外と思われます。ただし「**どのアプリから使ったかがリクエストに付く**」という話なので、関係が薄そうでも書いておきます。

- **`OTEL_LOG_SYSTEM_PROMPTS` が追加されました（既定はオフ）。** オンにすると、**自分で書いた・追加したシステムプロンプト（Claude への前置きの指示文）が記録に載ります**。対象はターミナルと SDK のセッションです。
- 記録に `error.type`（エラーの種類）・リクエストの設定・道具の名前が追加されました。**失敗したやりとりの状態が `error` になる**ので、それを数えている監視の設定があれば見直しが必要、と書かれています。
- `OTEL_LOG_TOOL_DETAILS` が、**モデルに提示した道具の名前も記録に載せる**ようになりました。

### (3) 昨日の「プロジェクトタグ」の API ページが11ページ増えました

昨日、プロジェクトタグ（利用量と費用を案件ごとに分類する札）を Admin API から管理できるようになった、とお伝えしました。**今日その API のページが11ページ増えました。**

`api/beta/organization/apps/` の下にできています。

- `apps`（目次）/ `apps/project_tag_keys`（札の種類の目次・一覧・取得）/ `apps/project_tag_keys/values`（札の値の目次・作成・一覧）= 7ページ
- `apps/projects`（プロジェクトの目次）/ `apps/projects/tags`（プロジェクトに付いた札の目次・取得・更新）= 4ページ

Claude Enterprise の契約向けで、原さんの使い方には関わりません。**中身はまだ読んでいません。**

### (4) `/eval-builder` という新しいコマンドのページができました

今日その場で読みました（HTTP 200・9,473バイト）。

> `/eval-builder` shows you which of your repository's past bugs `/code-review` misses, and helps you write `REVIEW.md` rules so that it catches more of them.

- `/code-review` ＝変更内容を Claude がレビューする（点検する）コマンドです。
- `/eval-builder` は、**「過去に自分のリポジトリで起きた不具合のうち、どれを `/code-review` が見逃すか」を調べる**コマンドです。
- やり方が3段階で書かれています。
  1. **過去の不具合を見つける**: Claude が「不具合を持ち込んで、後で直した」プルリクエスト（変更の提案）を Git の履歴から探し、テスト用のまとまりとして保存します。
  2. **レビューを試す**: `/code-review` が、それぞれを**取り込んだ当時の状態で**レビューし、どの不具合を捕まえるかを見せます。
  3. **穴をふさぐ**: 見逃した不具合について `REVIEW.md`（レビュー専用のルールを書くファイル）にルールを足し、もう一度テストして効いたか確かめます。
- Claude Approvals（Claude による承認の仕組み）の独自の判定器を試すこともできる、と書かれています。
- これはプログラムを書く人向けの機能です。

### (5) 裏で動く道具の結果が大きいと、ファイルに保存されるようになりました

> Changed results of background MCP tools over 50,000 characters to be saved to a file, to use less context; a tool can raise this with `anthropic/maxResultSizeChars`（CHANGELOG 2.1.346）

- 裏で動く MCP の道具（外のサービスにつなぐ仕組み）の結果が **5万文字を超えると、会話に全部載せるのではなくファイルに保存される**ようになりました。
- 理由は「**context（Claude が一度に抱えられる文章量）を節約するため**」と書かれています。
- 道具の側で `anthropic/maxResultSizeChars` を指定すれば、この5万文字を引き上げられます。
- 原さんのコネクタ（Square・Gmail・Google ドライブ・Google カレンダー）は裏で動く設定ではないはずですが、**大きな結果の扱いが変わった**という話なので書いておきます。

### (6) effort の上限と Ultracode のオフが、効かない場面が直りました

> Fixed an organization's effort cap of `low` or `medium` not applying when `CLAUDE_CODE_EFFORT_LEVEL` is `auto` or `unset`, or effort is a number（CHANGELOG 2.1.346）
> Fixed Claude still starting workflows after you turn Ultracode off in a conversation that was compacted（CHANGELOG 2.1.346）

- **effort**＝Claude がどれだけ時間をかけて考えるかの段階です。原さんの環境は **high** です。
- 会社が effort の上限を `low` か `medium` に決めている場合、`CLAUDE_CODE_EFFORT_LEVEL` が `auto` か未設定のとき、または effort を数字で指定しているときに、**その上限が効いていなかった**不具合が直りました。
- **Ultracode** ＝Claude がより強く作業するモードです。**会話をまとめ直した（compact した）後にオフにしても、Claude がワークフローを始めてしまう**不具合が直りました。
- 原さんは個人の契約なので、会社の上限は関わらないはずです。Ultracode の方は、**オフにしたのに動いていたなら今日から止まります。**

---

## ④ 一行で流すもの（全41件）

### Claude Code 2.1.346 — 会話・ファイル・編集（5件）

1. `/rewind` の「Summarize from here（ここから要約）」で、より前にある要約より手前のメッセージを選ぶと、会話の一部が失われる不具合を修正
2. VS Code の差分画面で加えた変更が、ターミナル側で Yes と答えると捨てられてしまう不具合と、承認待ちの編集が別のエージェントの完了で却下されてしまう不具合を修正
3. `@` で選ぶ一覧が、非英語の文字・記号・空白を含む名前のとき、**違うファイルを添付する／何も添付しない**不具合を修正
4. Windows 形式の改行（CRLF）のファイルで、Grep が行末の一致を見落とす不具合を修正
5. Jupyter ノートブックが大きすぎて全部読めないとき、Claude が一部も読めない不具合を修正

### Claude Code 2.1.346 — コマンド・hook・指示ファイル（4件）

6. `UserPromptSubmit` hook に新しいメッセージが割り込むと、`/plan` や `/goal` などの組み込みコマンドが2回走る不具合を修正
7. `/cd` でフォルダに入った後、そのフォルダの `AGENTS.md` が Claude に渡らない不具合と、下のフォルダの `AGENTS.md` について `InstructionsLoaded` hook が動かない不具合を修正
8. 最初のメッセージを送る前に `/desktop` を実行すると失敗する不具合を修正
9. `/btw`（ついでの質問）を `f` で分岐すると、同じ質問が2回されてしまう不具合を修正

### Claude Code 2.1.346 — ログイン・モデル・gateway（5件）

10. IP アドレスがブロックされているなど別の理由で API がリクエストを断ったときに、Claude Code が「`/login` を実行してください」と言ってしまう不具合を修正
11. モデルに独自の名前を付けている gateway 越しに会話を再開すると、**それまでの思考内容とプロンプトキャッシュ（使い回しのための保存）が失われる**不具合を修正
12. ターミナルで `claude plugin eval` が、自分が断った `ANTHROPIC_API_KEY` を claude.ai のログインの代わりに使ってしまう不具合を修正
13. `ANTHROPIC_AUTH_TOKEN` に Claude アプリの gateway のトークンが入っているとき、gateway モード以外で起動時に**課金される余分なリクエストが1回出る**不具合を修正。そういうセッションの支出の警告は、最初の返答を待つようになった
14. Vertex AI で、Claude Code がモデル ID を知らないとウェブ検索が 400 エラーで失敗する不具合を修正

### Claude Code 2.1.346 — プロバイダ（2件）

15. Bedrock で、接続先が `eager_input_streaming` という項目を拒否すると、道具を使うリクエストが失敗する不具合を修正
16. AWS GovCloud の Bedrock（`ANTHROPIC_BEDROCK_BASE_URL` でホストを指定している場合）で、長いファイルの書き込みが書かれていく途中から見えるようになった。`CLAUDE_CODE_ENABLE_FINE_GRAINED_TOOL_STREAMING=0` でオフにできる

### Claude Code 2.1.346 — プラグイン（3件）

17. `bitbucket.org` と `ssh.bitbucket.org` の片方だけを信頼しているパソコンで、Bitbucket のプラグイン配布元が SSH で失敗する不具合を修正
18. Anthropic のウェブアドレスをプラグインの配布元として追加しようとしたときのエラーを修正。**代わりに追加すべき公式の配布元の名前が出る**ようになった（anthropics/claude-code#64795）
19. `claude plugin validate`（プラグインの点検）が、プラグインの `bin/` フォルダのファイルを警告ではなく注記として報告するようになった。`--strict` でも失敗しなくなる

### Claude Code 2.1.346 — セッション管理・消去（2件）

20. `claude agents` が、再開した裏セッションを2回表示する不具合と、古くなったセッションのエラーが**再起動用の `claude respawn` コマンドを教えてくれない**不具合を修正
21. `claude purge`（データの消去）が、記録のフォルダを読めないのに成功と報告する不具合を修正。そのフォルダを一覧し、終了コード1で終わるようになった

### Claude Code 2.1.346 — MCP・コードレビュー（2件）

22. MCP サーバーが `tools.listChanged`（道具が変わったことを知らせる仕組み）を名乗っていないとき、**つなぎ直すまで道具の変更が Claude に見えない**不具合を修正
23. 浅いクローン（履歴を一部だけ取ったコピー）のブランチを `/code-review` すると、**そのブランチが加えていない変更まで報告される**不具合を修正

### Claude Code 2.1.346 — 表示・入力・mods（3件）

24. 全画面モードで、選択中に端を越えてスクロールやドラッグをしたとき、またウィンドウを縦に縮めたときに、コピーした文字の行が抜ける・重複する不具合を修正
25. MCP サーバーのフォームが待っている間、入力中にカーソルが入力欄から飛び出してしまう不具合を修正
26. mods（Claude の見た目や動きを変える拡張）の浮いた枠が警告や待機中のメッセージを覆ってしまう不具合と、VS Code のターミナルの全画面で mods がクリックできる部品を出しているとき、クリックが違う行に当たる不具合を修正

### Claude Code 2.1.346 — macOS・Windows（5件）

27. macOS: キーチェーン（鍵の保管庫）が遅いときに起動時に「Not logged in（ログインしていません）」と出る不具合と、遠くの MCP サーバーがサインインを求め直す不具合を修正。パスワードを入れた後にキーチェーンがまた施錠される不具合も修正
28. macOS: ホームフォルダの検索で「他のアプリのデータへのアクセス」の確認が出にくくなった。Claude 内蔵の `rg`（検索コマンド）が `~/Library/Containers` と `~/Library/Group Containers` を飛ばすようになった
29. Windows: PowerShell 5.1 で Claude が別のプログラムに渡すスクリプトの**最初のコマンドが失われる**不具合と、古い Windows Terminal の全画面でマウスの重ね合わせが効かない不具合を修正
30. Windows: ターミナルで追加した MCP サーバーが、同じフォルダの VS Code に出てこない不具合（逆方向も）を修正
31. Windows: Bedrock・Vertex・Foundry のとき、また記録送信を切っているときに、PowerShell のコマンドが始まるまでが速くなった。`CLAUDE_CODE_DISABLE_SHELL_HEAD_START=1` でオフにできる

### Claude Code 2.1.346 — Remote Control（2件）

32. ターミナルで打ったメッセージが、Claude アプリが同じ会話をもう一度開くと失われる不具合を修正
33. 保存されたサインインの期限が切れた後、**通知が来るたびに失敗するやりとりが始まってしまう**不具合を修正（ターミナルと `claude -p` のセッション）

### Claude Code 2.1.346 — 改善・変更（3件）

34. npm 12 での導入の改善: npm が Claude Code の導入スクリプトを飛ばしたとき、エラーに**直すためのコマンドが出る**ようになり、`claude` は終了コード126で終わるようになった
35. クラウドセッションの改善: ネットワークの設定でサイトが遮られているとき、Claude が**同じものを許可された公式の情報源から取れる**ようになり、取れなければ**そのサイトの許可を求める**ようになった
36. `claude -p` で文字または JSON の出力を使っているとき、スキルや自作コマンドが指示文を組み立てられなかった場合（中のシェルコマンドが失敗したときなど）、終了コードが 0 ではなく **1** になった

### Claude Code 2.1.346 — セルフホスト実行役（5件）

37. 環境の秘密情報の期限が切れる**30日前から毎日ログに警告**を出すようになり、期限の時刻を示す計測値も追加
38. 各実行役の `/metrics` に `claude_code_self_hosted_runner_session_queue_wait_seconds`（セッションが実行役を待った時間）を追加
39. git の認証情報が無くてセッションが起動できないとき、どうすればよいかを示すログ行を追加
40. 保存したディスクを使い回して再開したセッションが**他の人の作業を打ち消してしまう**問題を、ほとんどの場合で修正。そのブランチが追加したファイルの内容が違う場合や git のフィルタを使っている場合は、元のブランチからやり直すようになった
41. 利用者の設定で「裏で実行」、プロジェクトの設定で「手前で実行」と書かれた setup / Stop hook が、**同時に2回走ってしまう**不具合を修正

### 件数の内訳

2.1.346 は全83件。VS Code 拡張の16件を除いて**67件**です。そのうち**②と③で本文として説明したのが26件**で、**残り41件を上に全部書いています**。

**41 + 26 = 67。VS Code 拡張の16件以外は1件も落としていません。**

**VS Code 拡張の16件について**: 原さんのプロフィールで「省いてよい」とされている範囲なので中身は追っていません。**件数だけ記録します（16件＝今回のリリースで最多のまとまり）。**

Platform のリリースノートは**今日は追記も変更もありません**（ファイルがバイト単位で前日と同じ）。増えたドキュメント16ページ（Platform 11・Claude Code 5）は ③(1)(3)(4) で扱っています。

---

## ⑤ 📊 定点観測

| 項目 | 今日 | 前日 |
|---|---|---|
| Claude Code CHANGELOG の最新版 | **2.1.346** | 2.1.345 |
| npm で公開されている版 | **2.1.341**（据え置き） | 2.1.341 |
| 実際に出たのに npm に無い版 | **2.1.345・2.1.346 の2件** | 1件 |
| 存在しないバージョン番号（累計） | 320・324・338・342・343・344（**今日の追加なし**） | 同じ |
| Platform ドキュメント（英語ページ） | **1,122** | 1,111 |
| Platform ドキュメント（索引の全リンク） | **1,128** | 1,117 |
| Claude Code ドキュメント（英語ページ） | **228** | 223 |
| Claude Code ドキュメント（索引の全リンク） | **239** | 234 |
| Platform リリースノート | **変化なし**（ファイルごとバイト単位で前日と同じ） | — |
| 価格表 | **変化なし**（ファイルごとバイト単位で前日と同じ） | — |
| モデル引退予定表 | **変化なし**（ファイルごとバイト単位で前日と同じ） | — |
| モデル一覧 | **変化なし**（ファイルごとバイト単位で前日と同じ） | — |

### 日付が決まっていないもの

- **auto モードの「組み込みの安全確認」の終了** → 2.1.339 から警告が出ていますが、**2.1.346 に `safety check` は0件**で、日付も書かれていません。なお今日、auto モードには別の締め直しが1つ入りました（②の5）
- Sonnet 4.5 の Amazon Bedrock 上での停止日 → **未発表**
- 会社配布プラグインの自動更新が既定になる「2026-11-30 以降のリリース」→ **2.1.346 でも切り替わっていません**（`extraKnownMarketplaces` が0件）
- Claude Haiku 4.5 は「2026-10-15 より早くは引退しない」日を過ぎて **58日**。引退予定表では今日も **Active**
- Ultra プランの**開始日**は今日も記録されず **48日**

### 数日で向きが変わった変更（累計。今日の追加なし）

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

### 連続して直されている系統（今日も続いたもの）

- **Stop まわり: 4日連続**（340 クラウド → 341 クラウドと Remote Control → 345 許可の確認 → **346 古いメッセージの再実行と `/loop`**）
- **「Prompt is too long」: 2日連続**（345 MCP の道具が大きい → **346 CLAUDE.md が大きい**）
- **auto モードの締め直し: 2日連続で計3件**（345 スキルの hook の承認を無視／サンドボックスの Bash も検査 → **346 hook が実行するスクリプトへの編集も検査**）
- **セルフホスト実行役「他人の作業を打ち消す」: 2日連続**（345 で「セッションごとに新しいディスクを使うこと」という注意 → **346 でほとんどの場合を修正**）

### Code Mode 関連の累計修正件数

**91件（3日連続で同じ）。2.1.346 に Code Mode の項目は0件**でした。

### 今日の不具合報告番号付きの修正（2件）

- #64795 Anthropic のウェブアドレスをプラグイン配布元に追加したときのエラー（④18番）
- #58886 VS Code で、ファイルを閉じても選んだ行が次のメッセージに付いたまま残る（VS Code 拡張の16件のうち1件）

---

## ⑥ 🔗 出典

**一次情報（今朝 8/8 すべて HTTP 200 で取得成功）**

- Claude Code CHANGELOG — https://code.claude.com/docs/en/changelog.md （1,624,041バイト・+11,459）
- Claude Code ドキュメント索引 — https://code.claude.com/docs/en/llms.txt （55,050バイト・+1,096）
- Platform リリースノート — https://platform.claude.com/docs/en/release-notes/api.md （167,861バイト・変化なし）
- Platform ドキュメント索引 — https://platform.claude.com/docs/en/llms.txt （128,726バイト・+1,242）
- モデル一覧 — https://platform.claude.com/docs/en/about-claude/models/overview.md （20,341バイト・変化なし）
- モデル引退予定 — https://platform.claude.com/docs/en/about-claude/model-deprecations.md （14,471バイト・変化なし）
- 価格 — https://platform.claude.com/docs/en/about-claude/pricing.md （42,005バイト・変化なし）
- npm 公開版 — https://registry.npmjs.org/@anthropic-ai/claude-code/latest （2.1.341・変化なし）

**今日その場で確かめたこと**

- **8つのうち5つが、前日とファイルごとバイト単位で完全一致**（Platform リリースノート・価格・モデル一覧・モデル引退予定・npm）
- 両方のドキュメント索引の URL を並べて比較し、**Platform は11ページ増・Claude Code は5ページ増、減ったページはどちらも0**であることを確認
- 2.1.346 に `extraKnownMarketplaces` が**0件**、`Code Mode` が**0件**、`safety check` が**0件**であることを確認
- 増えたページのうち3ページを直接取得（sandbox-setup 15,238バイト／sandbox-admin-config 17,374バイト／eval-builder 9,473バイト、いずれも HTTP 200）

**今日の検索（二次情報・未確認）**

- **単体版 Claude Design の移行について検索しました。** 内容は ②の1 に全部書きました。**チャットとコメントが移らないこと**、**プロジェクトの扱いが出典どおしで食い違っていること**、**ZIP での書き出しが代わりの手段として挙がっていること**が分かりました。**検索結果自身が「詳しい案内のほとんどは第三者のサイトなので、Anthropic のヘルプ記事と変更履歴で確かな手順を確認してください」と書いています。**
- **Cowork まわりも検索しました。** 12月11日付の項目は見つかりませんでしたが、新しい情報が2つ出ました。
  - **12月1日**: 月次まとめが**クラウドで動かした Cowork のタスクも拾えるようになった**。あわせて「**アーティファクトをアプリとして入れる**」ベータも出た。保存したまとめをページから削除できるようになった。
  - **Claude Desktop の変更履歴**に Cowork の修正が載っていた（日付は特定できず）。**「最初の1回を実行した後に定期タスクを編集できない」不具合**と、**「起動中にアプリが読み込み直されると新しいタスクの最初のメッセージが失われる」不具合**の修正です。**原さんは定期実行が中心なので、この2つは関わる可能性があります。** ただし**日付も一次情報も確認できていません。**
  - **Claude Desktop のリリースチャンネルの日付は「11月17日」と出ました。** これまで11月17日と11月24日で食い違っていた項目です。今日は11月17日側です。**一次情報は読めていないので、まだ未確認のままにします。**

参考にした検索結果のページ: [単体版 Claude Design からの移行（Anthropic ヘルプ）](https://support.claude.com/en/articles/17440474-migrate-from-standalone-claude-design-to-claude)、[Claude Design が Claude の中に移りました（変更履歴・2026-12-01）](https://claude.com/changelog/claude-design-has-moved-into-claude)、[Claude Design](https://claude.com/design)、[Claude Design の紹介（Anthropic Labs）](https://www.anthropic.com/news/claude-design-anthropic-labs)、[tygartmedia（移行の手順の解説）](https://tygartmedia.com/claude-design-standalone-closes-december-14-migration/)、[Claude リリースノート（support.claude.com）](https://support.claude.com/en/articles/12138966-release-notes)、[Cowork の変更履歴](https://claude.com/docs/cowork/changelog)、[Claude Desktop の変更履歴](https://claude.com/docs/cowork/claude-desktop-changelog)（いずれもこの環境からは開けず、検索結果の要約だけを見ています）

**未確認のまま持ち越しているもの（出典つき）**

| 項目 | 出典 | なぜ未確認か |
|---|---|---|
| **単体版 Claude Design でプロジェクトが移るのか（あと2日）** | **今日の検索（第三者の案内は「移らず削除」、Anthropic の変更履歴は「移す選択肢が順次展開中」）** | **出典どおしが食い違っている。ヘルプ記事が読めない** |
| **Cowork の定期タスクの不具合修正2件の日付** | **今日の検索（Claude Desktop の変更履歴）** | 日付が特定できず、一次情報も読めない |
| **「アーティファクトをアプリとして入れる」ベータ（12月1日）** | **今日の検索1件** | 一次情報が読めない |
| 「Security posture」が「Security center」に改名された理由 | 12月9日の節の書き換え（12月11日に発見） | 書き換えの説明がない |
| Claude Docs と Claude Slides のベータ | 12月11日の検索結果1件 | 一次情報が読めない |
| auto モードの「組み込みの安全確認」が終わる日付 | CHANGELOG 2.1.339 | 2.1.346 にも日付が書かれていない |
| 原さんの環境が auto モードなのは設定か、12月10日に直った不具合によるものか | CHANGELOG 2.1.341 | 原さんの設定ファイルを見ていない |
| 12月17日に受け付けられなくなる残り3つの設定 | CHANGELOG 2.1.340 | 4つのうち `chatTabEnabled` しか名前が出ていない |
| `eligibility_lists`（対象者一覧）が何のための一覧か | 新ページ4つ（12月9日）＋説明ページ1つ（12月10日） | `check-eligibility` をまだ読んでいない |
| 過去に二重に数えられた利用量がどうなるのか | CHANGELOG 2.1.339 | 書かれていない |
| 12月9日に Team 契約で「月次まとめ」が既定オンになったか | 12月7日・10日・11日の検索（4回中3回が「月次まとめ」） | 一次情報に該当の記述が0件 |
| Claude Desktop のリリースチャンネルが出た日付 | 11月17日と11月24日で食い違い。**今日の検索は11月17日** | 日付が載るページが読めない |
| zstd のセキュリティ問題の中身 | CHANGELOG 2.1.325 | 記述が一行のみ。CVE 番号も詳細もない |
| 自前の環境の実行役が設定を Anthropic に通知する目的 | CHANGELOG 2.1.337 | 何のために送るのか書かれていない |
| Console の旧 URL がまだ生きているか | 12月4日の差分 | 確認していません |
| 「アカウントの作成日」を基準にする説明が外された理由 | 12月3日・4日の差分 | 理由が書かれていない |
| Claude Code の Slack のページが目次から外れた理由 | 12月3日の差分 | ページ自体は HTTP 200 で生きている |
| Fable 5.2 のリリースノートから段落が消えた理由 | 12月3日の差分 | 理由が書かれていない |
| Claude Sonnet 4 が Bedrock で止まったのか | 12月3日のラベル変更 | 告知文がない |
| Sonnet 4.5 が Amazon Bedrock で止まる日 | 引退予定表の注記 | 日付が書かれていない |
| Cowork と Chat の統合（2026-09-16 発表） | 複数の報道で経緯は一致 | 発表ページが読めない |
| チャットと Cowork で記憶が共通になった（2026-08-25） | 11月30日の検索結果1件 | 一次情報が読めない |

**読めなかったもの**

このクラウド環境からは `www.anthropic.com` / `www.claude.com` / `claude.com` / `support.claude.com` / `status.anthropic.com` が開けません。**今日いちばん読みたかった単体版 Claude Design の移行のヘルプ記事（`support.claude.com/en/articles/17440474`）も、まさにそこにあって読めていません。** 検索結果の要約だけを見ています。

---

気になるものがあれば、そのまま聞いてください。

---

過去のダイジェスト一覧は [INDEX.md](INDEX.md) を参照してください。
