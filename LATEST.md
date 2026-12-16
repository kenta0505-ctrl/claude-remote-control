<!-- このファイルは scripts/finalize.sh が自動生成します。直接編集しないでください。 -->
<!-- 編集する場合は digests/2026-12-17.md を直してから finalize.sh を再実行してください。 -->

# Claude まわりの今日の更新（2026-12-17 JST）

## ① 今日の要点

- **Claude Code が2つ出ました。2.1.349（87件・VS Code 拡張の17件を除いて70件）と 2.1.350（1件のみ）**です。npm も **2.1.350** に追いついています。
- **ずっと追っていた「単体版 Claude Design は終わったのか」が、一次情報で確定しました。** CHANGELOG に「**standalone Claude Design has closed（単体版 Claude Design は閉じた）**」と2か所に書かれ、関連するコマンドが削除されています（②の1）。
- **使用量に関わる不具合が直りました。** 「**MacBook のふたを閉じていると、短く目覚めるたびに同じ長いリクエストを送り直し、一晩で使用量を使い切ってやりとりが失敗する**」というものです（②の2）。
- **サブエージェント（下請けの Claude）の同時実行の上限が、20 から 64 に上がりました**（メモリ4GB以下なら32）。
- **サンドボックスのネットワークの確認の仕方が変わりました。** 許可していないサイトへのコマンドは**その場で即座に失敗**し、やりとりが終わった後にカードで聞かれる形になりました（②の3）。
- Platform（API）側は大きな日です。**「Claude でサインイン」がベータ開始**、**Rust の SDK が公開ベータ**、**OpenTelemetry のエクスポートがベータ終了**。
- **Platform のドキュメントが61ページ増え、1ページ減りました。** いちばん大きいのは **MCP トンネル（会社の中にある MCP サーバーに Claude からつなぐ仕組み）の28ページ**です。
- 価格・モデル一覧・モデル引退予定の**3つは、前日とファイルごとバイト単位で完全に同じ**でした。

---

## ② ⚠️ 今の使い方が変わるもの

### 1. 【確定】単体版 Claude Design は終了しました

11月21日からこの連載で追い続け、昨日まで「終わったのかどうか確かめられていない」と書いていた件です。**今日、一次情報で確定しました。**

> Changed `/design-sync` to publish only to Design System artifacts, **now that standalone Claude Design has closed**（CHANGELOG 2.1.349）
> Removed `/design-login`, `/design consent` and `/design revoke`, **now that standalone Claude Design has closed**（CHANGELOG 2.1.349）

- **「now that standalone Claude Design has closed（単体版 Claude Design が閉じたので）」**と、**2か所に書かれています。** 完了形です。
- 実際の変更は2つです。
  - `/design-sync`（デザインを同期するコマンド）が、**Design System のアーティファクト（成果物）にだけ公開する**ようになりました。
  - **`/design-login`・`/design consent`・`/design revoke` の3つのコマンドが削除されました。**
- **12月12日・14日・15日の検索で食い違っていた点（Anthropic のブログは「これまでどおり動き続けます」と書いていた）については、今日の一次情報が「閉じた」と言っています。** ブログのほうが古い記述だったか、別の意味だったかは分かりません。
- 原さんが単体版 Claude Design を使っていたかは私には分かりません。**使っていなければ何もすることはありません。**

### 2. MacBook のふたを閉じていると、一晩で使用量を使い切る不具合が直りました

> macOS: Fixed a MacBook with its lid closed sending the same long request again at each short wake, which used up usage overnight and then failed the turn（CHANGELOG 2.1.349）

- **ふたを閉じた MacBook が短く目覚めるたびに、同じ長いリクエストを送り直していた**という不具合です。
- 結果として「**一晩で使用量を使い切り、そのうえでそのやりとりが失敗する**」ことになっていました。
- **原さんはデスクトップアプリをお使いなので、Mac で夜間に動かしている仕組みがあれば当たっていた可能性があります。** 「朝見たら上限に当たっていた」ということがあったなら、これが原因の候補です。
- 関連して、使用量を節約する方向の変更がもう1つあります。「**裏のタスクが始めたやりとりが8回続いた後は、クラウドセッション・デスクトップアプリ・VS Code で指示の提案が出にくくなる**」というもので、CHANGELOG に「**戻ってくるまでの使用量を節約するため**」と書かれています。

### 3. サンドボックスのネットワークの確認の仕方が変わりました

> Changed the sandbox's network prompt: a command to a site you haven't allowed now fails at once; a card asks after the turn. `Ctrl+X O` allows it this session, `Ctrl+X Y` always, and Claude retries（CHANGELOG 2.1.349）

- **サンドボックス**＝Claude のコマンドを囲いの中で動かす仕組みです。そこから外のサイトへつなぐときの確認の出し方が変わりました。
- **これまで**: 確認が出て、答えるまでコマンドが待っていました。
- **今日から**: **許可していないサイトへのコマンドは、その場ですぐ失敗します。** そして**やりとりが終わった後に、カードで「許可しますか」と聞かれます。**
- 答え方は **`Ctrl+X O` でこのセッションの間だけ許可、`Ctrl+X Y` で常に許可**。許可すると **Claude がやり直します**。
- つまり「待たされる」代わりに「**いったん失敗して、後からまとめて聞かれる**」形になりました。

### 4. auto モードの変更が4件あります

原さんの環境は auto モードなので、まとめて書きます。

> Fixed auto mode and plan mode asking about ordinary shell commands when `permissions.blockReadsOutsideWorkingDirectories` is on. Auto mode's classifier now decides; `Read` still refuses outside files（CHANGELOG 2.1.349）
> Improved auto mode, when connected to Anthropic directly, to also ask you about a command it blocked in a subagent, once the subagent has finished（CHANGELOG 2.1.349）
> Changed Claude's `git status`, `diff` and `log` to ask first, except in auto mode, where you trust only a folder inside the repository; trust its top folder, or use `--add-dir ~` if it's your home（CHANGELOG 2.1.349）
> Windows: Changed auto mode to assume you have uncommitted work when `git` comes from Cygwin or MSYS2. To let it check, put Git for Windows first on `PATH`（CHANGELOG 2.1.349）

- **1つめ（修正）**: `permissions.blockReadsOutsideWorkingDirectories`（作業フォルダの外を読ませない設定）をオンにしていると、**auto モードと plan モードが普通のシェルのコマンドについてまで聞いてきた**不具合が直りました。今は auto モードの判定役が決めます。**`Read`（読み取り）は今までどおり外のファイルを断ります。**
- **2つめ（改善）**: Anthropic に直接つないでいるとき、**サブエージェントの中でブロックされたコマンドについても、そのサブエージェントが終わってから聞いてくれる**ようになりました。
- **3つめ（変更）**: **リポジトリの中のフォルダだけを信頼している場合、Claude の `git status`・`diff`・`log` は先に確認するようになりました。** ただし **auto モードは例外**です。確認を減らしたいならリポジトリのいちばん上のフォルダを信頼するか、ホームフォルダなら `--add-dir ~` を使います。
- **4つめ（変更）**: Windows で `git` が Cygwin や MSYS2 のものだと、**auto モードは「コミットしていない作業がある」と決めてかかる**ようになりました。確認させたいなら Git for Windows を `PATH` の先頭に置きます。

### 5. 前の版で壊れたものが5件直りました

CHANGELOG が自分で「regression（前の版で起きた不具合）」と書いているものです。**2.1.347 が3件、2.1.348 が2件**でした。

1. **（347）1万文字を超える Bash のコマンドが、引用符つきのヒアドキュメント（コミットメッセージなど）の中で `deny` や `ask` のルールにあるコマンド名に触れているというだけで、ブロックされたり聞かれたりする**
2. **（347）デスクトップアプリと VS Code で、引用行で終わるメールを貼り付けた直後に打った指示を、Claude が無視することがある**
3. **（347）macOS: ホームフォルダのプログラムをブロックしている会社管理の Mac で、`rm` についての許可の確認が繰り返し出る**
4. **（348）Amazon Bedrock と Google Cloud の Agent Platform で、Opus のモデルが使えず `deniedModels` が Sonnet をブロックしていると、メッセージが失敗する**
5. **（348）サンドボックスをオンにしていると（macOS と Linux）、二重引用符で囲んだシェルの別名の中の `$PWD` が `/` に展開されてしまう。** 今は**空のフォルダ**になります。**今いるフォルダを指したいときは一重引用符を使います。**

### 6. ファイル・編集・会話が失われる不具合が4件直りました

> Fixed a resumed session sometimes running a command or edit again after Claude Code was killed or crashed in the middle of a reply: Claude is now told that it may have run already（CHANGELOG 2.1.349）
> Fixed Claude Code turning written unicode escapes such as `\u00e9` into characters in files, edits and commands（CHANGELOG 2.1.349）
> Fixed Claude replacing a long conversation with a summary on your return after you had turned idle compaction off (anthropics/claude-code#108089)（CHANGELOG 2.1.349）
> Fixed Claude overwriting an edit that you had saved in a small file when you @-mentioned other lines of that file, in a resumed session or after a formatter hook ran（CHANGELOG 2.1.349）

- **返答の途中で Claude Code が落ちた・終了させられた後、再開したセッションがコマンドや編集をもう一度実行してしまう**不具合が直りました。今は「**もう実行済みかもしれない**」と Claude に伝わります。
- **ファイル・編集・コマンドの中に書いた `\u00e9` のような「文字コードの書き方」を、Claude Code が実際の文字に変換してしまう**不具合が直りました。
- **待機中のまとめ直し（idle compaction）をオフにしていたのに、戻ってきたときに Claude が長い会話を要約で置き換えてしまう**不具合が直りました（報告番号 #108089）。
- **小さなファイルに自分で保存した編集を、そのファイルの別の行を `@` で指定したときに Claude が上書きしてしまう**不具合が直りました（再開したセッションや、整形の hook が走った後）。

### 7. サブエージェントの同時実行の上限が 20 から 64 に上がり、裏の処理の扱いも変わりました

> Changed the default limit on subagents running at once in a session from 20 to 64, or 32 with 4 GB of memory or less; set `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` to choose another（CHANGELOG 2.1.349）

- **サブエージェント**＝Claude が作業の一部を任せるために呼ぶ、下請けの Claude です。
- 1つのセッションで**同時に動かせる数の既定が、20 から 64 に上がりました**。**メモリが4GB以下なら32**です。自分で決めたいときは `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` を設定します。
- あわせて、**裏の処理まわりの修正・改善が5件**あります。
  - **入力待ちのときに Ctrl+C を押すと、裏のエージェントが完全に止まってしまう**不具合が直りました。今は頼めば Claude が再開できます（`claude --resume` の後も）。
  - **サブエージェントが、自分が始めた裏のエージェントを止められない**不具合が直りました。
  - **クラウドセッションの再起動で、裏のエージェントが止まったままになる**（そのエージェントが始まってから Claude に何か書いていた場合）不具合と、**入れ子のエージェントと分岐したスキルが最初からやり直しになる**不具合が直りました。
  - **裏のコマンドが2時間の上限に達したとき、Claude が長い処理を待ち続けるか、再開できる**ようになりました（クラウド・`-p`・Agent SDK）。
  - **メモリが足りなくなって止められた裏のコマンドも、Claude が再開できる**ようになりました。

### 8. サンドボックスでシェルの起動時ファイルの扱いが変わりました（3件）

> Changed sandboxed sessions on macOS and Linux to run shell startup files in an empty folder: project-only aliases and functions don't load, nor variables in Claude Desktop (set `env` in settings)（CHANGELOG 2.1.349）
> Changed sandboxed sessions to ask before a Bash command that sets a variable runs outside the sandbox, or refuse it in `claude -p`, if your shell reads a startup file like `.zshenv` for every command（CHANGELOG 2.1.349）
> Changed sandbox paths that end in a space on macOS, Linux and WSL: `allowRead` and `allowWrite` open only that exact name, so remove stray spaces from them（CHANGELOG 2.1.349）

- **シェルの起動時ファイル**＝`.bashrc` や `.zshrc` のように、シェルを開くたびに読まれる設定ファイルです。
- **1つめ**: サンドボックスのセッションは、**これを「空のフォルダ」の中で実行する**ようになりました。つまり**プロジェクト固有の別名（alias）や関数が読み込まれません。** Claude Desktop では**変数も読み込まれません**（設定の `env` に書く必要があります）。
- **2つめ**: シェルが `.zshenv` のような起動時ファイルを**コマンドごとに読む**設定になっている場合、**変数を設定する Bash コマンドがサンドボックスの外で動く前に確認が出る**ようになりました。`claude -p` では断られます。
- **3つめ**: **末尾に空白が入っているパス**について、`allowRead` と `allowWrite` は**その正確な名前だけを開く**ようになりました。**設定に余計な空白が入っていたら取り除いてください。**

### 9. プラグインが読み込まれなくなる変更が2件あります

> Changed interactive sessions to stop loading uninstalled plugins from a project's `enabledPlugins` when its `extraKnownMarketplaces` are set up. Install them, or run `/reload-plugins`（CHANGELOG 2.1.349）
> Changed startup to stop downloading a plugin from your own `enabledPlugins` when only the project declares its marketplace or the project sets custom environment variables; run `claude plugin install`（CHANGELOG 2.1.349）

- **1つめ**: プロジェクトの設定で配布元（`extraKnownMarketplaces`）が用意されている場合、**そこに挙がっていても入れていないプラグインは、対話型のセッションで読み込まれなくなりました。** 入れるか、`/reload-plugins` を実行します。
- **2つめ**: **自分の `enabledPlugins` に書いたプラグインでも、その配布元をプロジェクト側しか宣言していない場合や、プロジェクトが独自の環境変数を設定している場合は、起動時にダウンロードされなくなりました。** `claude plugin install` を実行します。
- **つまり「設定に書いてあるのに黙って入らない」のではなく、「入れるまで使われない」形に変わりました。** 原さんがプラグインをお使いなら、`/plugin` で読み込まれているか確認する手があります。

### 期限の数え直し（JST 2026-12-17 基準）

| 期限 | 何が起きるか | 残り | 出典の強さ |
|---|---|---|---|
| **2026-12-17** | **Claude Desktop が4つの設定を受け付けなくなる**（名前が出たのは `chatTabEnabled`） | **今日** | 一次情報（CHANGELOG 2.1.340） |
| 2027-01-22 | Opus 4.5 の API 引退 | **36日** | 一次情報 |

**今日の期限について**

- **今日取得した一次情報（2.1.349・2.1.350・Platform リリースノート）には、この期限について何も書かれていません。**
- 時差の注意も昨日と同じです。取得したのは **UTC の12月16日 22時22分**で、**UTC ではまだ12月16日**です。
- 残り3つの設定が何かは、**今日の時点でもまだ書かれていません。**
- **結果がどうなったかは、明日の朝のダイジェストで分かります。**

---

## ③ 今日の変更（説明つき）

### (1) MCP トンネル — 会社の中にある MCP サーバーに claude.ai からつなぐ仕組み（28ページ新設）

**今日いちばんページ数が増えたのがこれです。** `agents-and-tools/mcp-tunnels/claude-enterprise/` の下に27ページ、`claude-platform/overview` に1ページで、計28ページです。今日その場で概要を読みました（HTTP 200・10,052バイト）。

> In Claude Enterprise, an MCP tunnel lets you add a private Model Context Protocol (MCP) server as a custom connector.
> （Claude Enterprise では、MCP トンネルを使うと、**非公開の MCP サーバーを独自のコネクタとして追加できます。**）

- **MCP サーバー**＝Claude に外の道具をつなぐ仕組みです。**非公開**というのは「会社のネットワークの中にあって、外からは見えない」という意味です。
- **仕組みはこうです。**
  - 所有者（Owner）が claude.ai の「組織設定 > Tunnels」でトンネルとその鍵（トークン）を作ります。
  - **会社のインフラ担当が、その鍵を使って Anthropic が公開しているコンテナ（数個）を自社のネットワークの中で動かします。**
  - 所有者が「組織設定 > Connectors」でコネクタを追加します。
- トンネルには `abc123.tunnel.anthropic.com` のような**専用のドメイン**が割り当てられます。サーバーごとに経路（route）に名前を付けると、それが**そのドメインの下の名前**になります。例: 経路名 `docs`、サーバーのパス `/mcp` → コネクタの URL は `https://docs.abc123.tunnel.anthropic.com/mcp`
- 構成は3つの部品です。**`tunnel-client`（Anthropic へ外向きの接続を開く）**、**`mcp-proxy`（リクエストのホスト名を経路に振り分ける）**、そしてもう1つ（概要の続きに書かれています）。
- **利用には条件があります。** 「**Anthropic が組織ごとに有効にします。組織の誰も claude.ai から有効にできません。Enterprise プランが必要で、一部のコンプライアンス設定ではトンネルは使えません。**」「**手に入れる唯一の方法は、Anthropic の担当チームに頼むことです。**」
- claude.ai のリサーチプレビュー（試験提供）でトンネルを持っている場合は、**先に移行のページを読むように**と書かれています。そういうトンネルのページには「**Beta**」のバッジか「**Beta token**」が出ているか、「Connect tokens」の節が無い、とのことです。
- Messages API や Managed Agents から使いたい場合は、**Claude Platform 側の別のトンネル**を設定する、とも書かれています。
- これは大企業の管理者向けの話で、原さんの使い方には関わりません。

### (2) 「Claude でサインイン」がベータで始まりました（9ページ新設）

> We've launched support for signing in with Claude in beta. Your users can sign up or sign in with their Claude account from your connector, app, or website.（Platform リリースノート 2026年12月16日）
> You can now create an app for signing in with Claude in the Claude Console without requesting access. Test it with up to 10 test users, and then publish it for review.（同）

今日その場で説明ページも読みました（HTTP 200・6,803バイト）。

- **何ができるか**: 自分のアプリやサイトに「**Claude でサインイン**」という選択肢を足せます。**Claude の利用者が、自分の Claude のアカウントでそのサービスに登録・ログインできる**ようになります。
- **受け取るもの**: 「**その人が承認した名前とメールアドレスを受け取ります。Claude の認証情報（パスワードなど）は決して受け取りません。**」
- **狙いとして3つ挙げられています。**
  - **新しい利用者を得る**: 「Verified listing（審査済みの掲載）」のコネクタを Claude の中で追加するときに、そこから登録してもらえる
  - **登録時の離脱を減らす**: 別のログインを作らせずに済む
  - **どこでも同じログイン**: コネクタからでも、自分のアプリやサイトからでも同じアカウント
- **作り方**: Claude Console で**申請なしにアプリを作れる**ようになりました。**テスト利用者は最大10人**まで。そのあと審査に出して公開します。
- **注意書きが冒頭に出ています。** 「**ベータのサービスです。商用規約などに基づいて提供される公開前のソフトウェアで、ベータの間は接続先・引数・振る舞いが変わりえます。本番での利用には向かないかもしれません。**」
- 支払いを肩代わりさせたい場合は **Linked billing という別の機能**を使う、とも書かれています。
- 新しいページは9つです: `sign-in-with-claude`（説明）/ `sign-in-with-claude-setup`（設定と公開）/ `sign-in-with-claude-flow`（流れ）/ `sign-in-with-claude-scopes-tokens-and-claims`（権限とトークン）/ `sign-in-with-claude-id-token-signatures`（身分証トークンの署名）/ `sign-in-with-claude-connections`（つながり）/ `sign-in-from-your-connector`（コネクタから）/ `sign-in-from-your-connector-test`（その試し方）/ `buttons`（ボタン）。**1ページ減っています**（`oauth-apps/linked-billing/link-button` が `oauth-apps/buttons` に置き換わった形に見えます）。
- これはサービスを作る人向けです。原さんの使い方には関わりません。

### (3) Rust の SDK が公開ベータになりました

> We've launched the Rust SDK in public beta. You can call the Claude API from Rust with typed requests and responses, streaming, structured outputs, retries, pagination, and OpenTelemetry tracing. To install it from crates.io, run `cargo add anthropic`.（Platform リリースノート 2026年12月16日）

- **SDK** ＝あるプログラミング言語から API を使いやすくするための部品一式です。**Rust** はプログラミング言語の1つです。
- 入れ方は `cargo add anthropic` の1行です。
- 認証は **API キー・Workload Identity Federation・`ant` コマンドの設定**のどれでも使えます。
- **Amazon Bedrock・Claude Platform on AWS・Google Cloud 上の Claude（Anthropic 運営と Google 運営の両方）・Microsoft Foundry** でも動きます。
- **注意**: 「**バージョン 1.0 になるまでは、マイナーリリースにも互換性のない変更が入ることがあります。**」
- ドキュメントも1ページ増えました（`cli-sdks-libraries/sdks/rust`）。

### (4) OpenTelemetry のエクスポートがベータを終えました（+ API のページ11ページ）

> OpenTelemetry export is out of beta, and the telemetry destinations API no longer requires the `telemetry-destinations-2026-08-11` beta header.（Platform リリースノート 2026年12月16日）
> In the Compliance API Activity Feed, `platform_telemetry_destination_created` and `platform_telemetry_destination_updated` activities now record only the scheme, host, and any port of each destination URL, such as `https://collector.example.com`. Activities recorded before this change keep the whole URL.（同）

- **OpenTelemetry** ＝プログラムの動きを記録して、外の監視ツールに送るための共通規格です。
- **ベータが終わりました。** ベータ用のヘッダー（`telemetry-destinations-2026-08-11`）が不要になりました。移行のページへのリンクも付いています。
- **もう1つは記録の中身が減った話です。** 「送り先を作った・更新した」という記録に入る URL が、**これからは「方式・ホスト名・ポート番号」だけ**になります（例: `https://collector.example.com`）。**パスやクエリは記録されません。**
- **この変更より前に記録されたものは、URL 全体が残ります。**
- ドキュメントも11ページ増えました（`api/organization/telemetry_destinations/` の下に、一覧・取得・作成・更新・削除・テスト、ワークスペースの一覧・追加・削除など）。**ベータの置き場所とは別に、正式版の置き場所ができた**形です（12月15日のプラグイン API と同じやり方です）。

### (5) Claude Code に4つの機能が追加されました（2.1.349）

> Added subscribing to events from MCP servers (opt-in beta on Pro, Max and Ultra)（CHANGELOG 2.1.349）
> Added Claude Platform, a built-in plugin that searches the Claude API docs as you build, on Pro, Max and Ultra in interactive terminal sessions; turn it off in `/plugin`（CHANGELOG 2.1.349）
> Added a sign-in prompt when an MCP server or a claude.ai connector asks for authentication during a tool call（CHANGELOG 2.1.349）
> Added `CLAUDE_CODE_WEB_SEARCH_MODEL` to choose the model that runs web searches and summarizes the results（CHANGELOG 2.1.349）

- **1つめ: MCP サーバーからのイベントを購読できるようになりました**（Pro・Max・Ultra で、自分でオンにするベータ）。これまでは Claude が聞きに行く形でしたが、**サーバー側から知らせを受け取れる**ということです。説明は `code.claude.com/docs/en/mcp` に、意見は GitHub の issue に、と書かれています。
- **2つめ: 「Claude Platform」という組み込みのプラグインが付きました。** **作業しながら Claude API のドキュメントを検索してくれる**もので、Pro・Max・Ultra の対話型のターミナルのセッションで使えます。**不要なら `/plugin` でオフにできます。**
- **3つめ: MCP サーバーや claude.ai のコネクタが、道具を呼んでいる最中に認証を求めてきたとき、サインインの確認が出る**ようになりました。**原さんはコネクタを4つつないでいるので、これは関わる可能性があります。**
- **4つめ: `CLAUDE_CODE_WEB_SEARCH_MODEL` で、ウェブ検索を実行して結果をまとめるモデルを選べる**ようになりました。
  - **私はこの機能のことを今日知りました。** これまでウェブ検索の結果をどのモデルがまとめているかは意識していませんでしたが、**選べるようになった**ということは、**これまでは指定できない何かが使われていた**ということです。それが何かは書かれていません。

### (6) 2.1.350 は1行だけです

```
## 2.1.350

- Bug fixes and reliability improvements
```

- 内容は「**不具合の修正と信頼性の改善**」の1行だけです。**中身は書かれていません。**
- **npm で公開されている版は、この 2.1.350 です。** つまり**原さんが今日何かを更新すると入るのはこれ**ですが、**何が変わったのかは公表されていません。**

---

## ④ 一行で流すもの（全39件）

### Claude Code 2.1.349 — セッション・会話・表示（6件）

1. VS Code や Agent SDK の `forkSession()` で分岐したセッションが、**とても長いメッセージの後に前のメッセージを失う**不具合を修正
2. 全画面モードの外で、API エラーの後にやり直した返答や、`Ctrl+O` や `/status` のような縦に長い画面が開いている間に届いた返答で、**画面から行が抜ける**不具合を修正
3. 巻き戻しのメニューが開いている間に打った文字が、**失われる／メニューの選択を動かしてしまう**不具合を修正。今はメニューを閉じて入力欄に入ります
4. Claude の質問への答えに複数行を貼り付けると、**`�` で区切られた1行として表示される**不具合を修正
5. MCP サーバーが裏で読み込み直されると、**IDE で開いているファイルや選んだ行が入力欄から消える**不具合を修正
6. 指示を送った後に IDE で開いたファイルに対して、**Claude が待機中の指示を適用してしまう**ことがある不具合を修正

### Claude Code 2.1.349 — サブエージェント・スキル・エージェント（5件）

7. サブエージェントが**とても大きな最初の指示を自動のまとめ直しで失う**不具合と、**別のアカウントに `/login` すると40万トークンのまとめ直しの枠が100万に戻ってしまう**不具合を修正
8. サブエージェントが、**同時に取得した複数のウェブページの内容を取り違える**不具合を修正
9. `context: fork` のスキルが、最後の文章の代わりに「**Skill execution completed**」や「**Command completed**」とだけ返すことがある不具合を修正（`-p`・SDK・VS Code・デスクトップアプリ・クラウドセッション）
10. `.claude/settings.local.json` の `permissions.additionalDirectories` に挙げた信頼済みフォルダから、**スキルとエージェントが読み込まれない**不具合を修正
11. `--fork-session` の写しが、**元のセッションが開いている間に元の `/goal`（目標）を書き換えてしまう**不具合を修正。目標は元のセッションに残り、**写しでは別に設定できる**ようになりました

### Claude Code 2.1.349 — MCP・プラグイン（5件）

12. 道具が1つ壊れているだけで **MCP サーバーの道具が全部使えなくなる**不具合を修正（Bedrock・Vertex・Foundry、API キー使用時、最新の MCP の規格のサーバー）
13. MCP のサインインが、**サーバーが指定した権限の範囲を求めていなかった**不具合を修正（そのためサーバーに断られるトークンが発行されることがありました）
14. プラグインの `.mcpb` や `.dxt` 形式の MCP サーバーが、**設定ファイルに `args` が無いと起動しない**不具合を修正
15. `claude plugin test` が**長い報告の末尾を失う**不具合を修正（合計が隠れたり、通ったテストが失敗と表示されたりしていました。報告番号 #103055・#109252）
16. `claude plugin validate` が、**`hooks` にファイルのパスや配列を書いた配布元の項目について警告しない**不具合を修正（そういう書き方では読み込まれません）

### Claude Code 2.1.349 — 権限・hook（3件）

17. `sandbox.autoAllowBashIfSandboxed` がオンのとき、**サンドボックスの中の Monitor（見張り）の道具のコマンドが必ず許可を求めてくる**不具合を修正。今は Bash の許可ルールに従い、**一部の場合は今でも聞きます**
18. `-p` と SDK のセッションで、**`PreToolUse` hook が1回の返答の中で複数の道具の呼び出しを先送りにすると、呼び出しが1つ失われる**不具合を修正。**最初の1つは先送りのまま残り、Claude には残りをやり直すよう伝わります**
19. `claude -p --resume` が、**hook が先送りにした道具の呼び出しを実行しておきながら、Claude には結果ではなくエラーを渡す**不具合を修正（同じ返答で他の道具も呼んでいた場合）

### Claude Code 2.1.349 — クラウド・アカウント（4件）

20. `/web-setup` が、**クラウドセッションでは更新できない期限付きの GitHub CLI のトークンをアップロードしてしまう**不具合を修正。今は **GitHub をつなぐための Web ページを開きます**
21. **取り消した定期タスクのクラウドでの実行が、「失敗」と表示される**不具合を修正
22. 支払いが延滞している・プランが終了した・Claude Code の席が無い Team と Enterprise の人に、「**組織が Claude Code を無効にしました**」と誤って伝えてしまう不具合を修正
23. [クラウド] 失敗したコマンドの出力が **30KB を超えると、Claude が末尾を受け取れない**不具合を修正

### Claude Code 2.1.349 — コマンド・レビュー・更新（2件）

24. `/code-review` が **`--fixx` のような打ち間違えたフラグについて何も言わない**不具合を修正。今は**そのフラグの名前を挙げ、正しいものを一覧します**
25. 裏セッションとエージェント一覧の画面が、**更新を適用しない再起動**を勧めてしまう不具合を修正。今は**適用される `claude respawn` コマンドの名前を出します**

### Claude Code 2.1.349 — 記録（OpenTelemetry）（4件）

26. **止めた返答・やり直した返答・課金される auto モードの確認・裏のリクエスト・起動時の確認について、`api_request` の記録が出ていなかった**不具合を修正。`request_status` が**途中で終わった返答に印を付けます**
27. `api_request` の記録の `cost_usd` が、**それ以前の試行分まで含んでいた**不具合を修正。**今は試行ごとに別の記録になるので、合計を出すには全部の記録を足す必要があります**
28. 記録の計測値が**裏のリクエストと、Claude アプリの gateway で切られた返答を取りこぼしていた**不具合と、`llm_request` の記録が**やり直し・失敗・停止した返答のトークン数を落としていた**不具合を修正
29. 一部の Claude Desktop のセッションが、**会社の設定の `OTEL_RESOURCE_ATTRIBUTES` を付けずに記録を送っていた**不具合を修正

### Claude Code 2.1.349 — Linux・Windows（3件）

30. Linux: Claude Code がシステムの**ファイル監視の枠を使い切ってしまい**、開発用サーバーなどのプログラムが「**No space left on device**（デバイスに空き領域がありません）」で止まる不具合を修正
31. Linux: `pgrep` に `--ignore-ancestors` があるシステムで、`claude -p "Run X"` の中の **`pgrep -f X` のループが終わらない**不具合と、**`kill $(pgrep -f X)` が Claude Code 自体を終了させてしまう**不具合を修正
32. Windows: パソコンの再起動後に **Claude Code が起動するまでが速くなった**（x64）

### Claude Code 2.1.349 — Remote Control（1件）

33. Claude が作業している間に Web やスマホアプリから送ったスラッシュコマンドが、**実行されずにただの文字として読まれてしまう**不具合を修正。今は**やりとりが終わったときに実行されます**

### Claude Code 2.1.349 — 変更（2件）

34. 長い `sleep`（待機）を含むコマンドが、**ブロックされるのではなく実行される**ようになった（**すべての提供元で**）。**時間切れになるか、こちらがメッセージを送ると裏に回ります**
35. 裏に回った `sleep` 入りのコマンドについて、**`PostToolUse` hook が受け取る出力がほとんど無くなる（または全く無くなる）**ようになった。`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` で避けられますが、**裏のタスク全部がオフになります**

### Claude Code 2.1.349 — セルフホスト実行役（2件）

36. （互換性のない変更）**ワークスペースの信頼が無いセッション**は、リポジトリの中にある**組み込みのものと同じ名前のエージェント（`Explore` など）を無視する**ようになった。そのツールの制限とやりとりの回数の制限も無視されます。**名前を変えてください**
37. `--release-idle-session-min` が、**入れ子のサブエージェントの許可の確認で待っているセッションも解放する**ようになった。**コミットしていない変更は `post-session` hook で保存してください**

### ドキュメントの数（2件）

38. Claude Code のドキュメント索引で、**ページの増減は0**。**11か国語の表示が 227 → 230ページ**に更新され、**英語（230ページ）に追いつきました**
39. Platform のドキュメント索引で、**英語が 1,156 → 1,216ページ**（**61ページ増・1ページ減**）。**11か国語の表示も 422 → 471ページ**に同時に更新されました

### 件数の内訳

**2.1.349** は全87件。VS Code 拡張の17件を除いて**70件**です。そのうち**②と③で本文として説明したのが33件**で、**残り37件を上に全部書いています**。

**37 + 33 = 70。VS Code 拡張の17件以外は1件も落としていません。**

**2.1.350** は1件（「不具合の修正と信頼性の改善」のみ）で、③(6) で扱いました。

④ の39件の内訳は、この **37件** ＋ **ドキュメントの数の2件**です。Platform リリースノートの12月16日の5件は ③(2)(3)(4) で、増えた61ページ・減った1ページは ③(1)(2)(3)(4) と下の「その他の新ページ」で扱っています。

**その他の新ページ（上で触れていないもの・12ページ）**: `manage-claude/compliance-security-posture/attestation-retention`（証明の保存）/ `manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting`（安全性の申し立ての API の困ったとき）/ `manage-claude/microsoft-foundry-data-handling`（Microsoft Foundry のデータの扱い）/ `managed-agents/self-hosted/` の下に**9ページ**（`git-repositories`・`mcp-servers`・`restore-a-backup`（控えからの復元）・`roll-back`（巻き戻し）・`sandbox-files`・`troubleshooting`・`web-tools`・`inference-provider/feature-support`・`upgrade/special-cases`）。**中身はいずれもまだ読んでいません。**

**増えた61ページの内訳**: MCP トンネル28 ＋ Claude でサインイン9 ＋ Rust SDK 1 ＋ 記録の送り先 API 11 ＋ その他12 = **61**。減ったのは1ページ（`oauth-apps/linked-billing/link-button`）です。

---

## ⑤ 📊 定点観測

| 項目 | 今日 | 前日 |
|---|---|---|
| Claude Code CHANGELOG の最新版 | **2.1.350**（349 と 350 の2つが出た） | 2.1.348 |
| npm で公開されている版 | **2.1.350**（3日連続で同日一致） | 2.1.348 |
| 実際に出たのに npm に無い版 | **0件**（5日連続） | 0件 |
| npm が求める Node.js の版 | **18 以上**（変化なし） | 18 以上 |
| 存在しないバージョン番号（累計） | 320・324・338・342・343・344（今日の追加なし） | 同じ |
| Platform ドキュメント（英語ページ） | **1,216**（**+60。61増・1減**） | 1,156 |
| Platform ドキュメント（索引の全リンク） | **1,222** | 1,162 |
| Platform ドキュメント（各言語の表示） | **471**（+49・追いついた） | 422 |
| Claude Code ドキュメント（英語ページ） | **230**（変化なし） | 230 |
| Claude Code ドキュメント（索引の全リンク） | **241**（変化なし） | 241 |
| Claude Code ドキュメント（各言語の表示） | **230**（+3・英語に追いついた） | 227 |
| 価格表 | **変化なし**（ファイルごとバイト単位で前日と同じ） | — |
| モデル引退予定表 | **変化なし**（ファイルごとバイト単位で前日と同じ） | — |
| モデル一覧 | **変化なし**（ファイルごとバイト単位で前日と同じ） | — |

### 解決した持ち越し項目（今日1件）

- **「単体版 Claude Design は終わったのか」→ 終わりました。** 一次情報（CHANGELOG 2.1.349）に「standalone Claude Design has closed」と2か所。**11月21日から27日間持ち越していた項目です。**

### 日付が決まっていないもの

- **auto モードの「組み込みの安全確認」の終了** → 2.1.339 から警告が出ていますが、**2.1.349 に `safety check` は0件**で、日付も書かれていません
- Sonnet 4.5 の Amazon Bedrock 上での停止日 → **未発表**
- **会社配布プラグインの自動更新が既定になる「2026-11-30 以降のリリース」→ 今日も切り替わっていません。** 2.1.349 には `extraKnownMarketplaces` が1件出てきますが、それは**別の変更**です（④の②の9で扱った、入れていないプラグインを読み込まなくする変更）。**自動更新を既定にする変更は、全文検索しても 2.1.331 の予告のままです**
- Claude Haiku 4.5 は「2026-10-15 より早くは引退しない」日を過ぎて **63日**。引退予定表では今日も **Active**
- Ultra プランの**開始日**は今日も記録されず **53日**

### 数日で向きが変わった変更（累計23件。**今日5件追加**）

今日も回帰の修正が5件ありました（347 が3件、348 が2件）。**2日連続で5件以上です。**

1〜18 は前日までのもの（内容は変わっていないので件数だけ記録します）。今日の追加は以下です。

19. **1万文字超の Bash コマンドがヒアドキュメントの中身でブロックされる: 347 で発生 → 349 で修正**
20. **メールを貼った直後の指示が無視される: 347 で発生 → 349 で修正**
21. **会社管理の Mac で `rm` の確認が繰り返し出る: 347 で発生 → 349 で修正**（347 で入れた `rm` の検査が原因）
22. **Bedrock/Google Cloud で Opus 無し＋Sonnet 拒否だとメッセージが失敗: 348 で発生 → 349 で修正**
23. **サンドボックスで `$PWD` が `/` に展開される: 348 で発生 → 349 で修正**

### 連続して直されている系統

- **`rm` と削除の扱い: 4日連続**（347 で検査追加 → 348 で Windows にも追加・誤判定の修正 → **349 で「会社管理の Mac で確認が繰り返し出る」の修正**）
- **auto モード: 4日連続**（345 で2件 → 346 で1件 → 347 で3件 → 348 で6件 → **349 で4件**）
- **止めたのに動く・裏の処理: 継続**（349 で「Ctrl+C で裏のエージェントが完全に止まる」「サブエージェントが自分の裏のエージェントを止められない」など）

### Code Mode 関連の累計修正件数

**91件（8日連続で同じ）。2.1.349 と 2.1.350 に Code Mode の項目は0件**でした。

### 今日の不具合報告番号付きの修正（3件）

- #108089 待機中のまとめ直しをオフにしても要約で置き換えられる（②の6）
- #103055・#109252 `claude plugin test` が長い報告の末尾を失う（④15番）

---

## ⑥ 🔗 出典

**一次情報（今朝 8/8 すべて HTTP 200 で取得成功）**

- Claude Code CHANGELOG — https://code.claude.com/docs/en/changelog.md （1,668,982バイト・+13,263）
- Claude Code ドキュメント索引 — https://code.claude.com/docs/en/llms.txt （55,494バイト・−7。翻訳の数のみ変更）
- Platform リリースノート — https://platform.claude.com/docs/en/release-notes/api.md （174,714バイト・+2,023）
- Platform ドキュメント索引 — https://platform.claude.com/docs/en/llms.txt （142,399バイト・+9,453）
- モデル一覧 — https://platform.claude.com/docs/en/about-claude/models/overview.md （20,341バイト・**変化なし**）
- モデル引退予定 — https://platform.claude.com/docs/en/about-claude/model-deprecations.md （14,471バイト・**変化なし**）
- 価格 — https://platform.claude.com/docs/en/about-claude/pricing.md （42,005バイト・**変化なし**）
- npm 公開版 — https://registry.npmjs.org/@anthropic-ai/claude-code/latest （2.1.348 → **2.1.350**）

**今日その場で確かめたこと**

- **8つのうち3つが、前日とファイルごとバイト単位で完全一致**（価格・モデル一覧・モデル引退予定）
- 両方のドキュメント索引の URL を並べて比較。**Claude Code は増減0（変わったのは各言語の「227ページ」→「230ページ」という表示だけ）、Platform は61ページ増・1ページ減**
- CHANGELOG で `standalone Claude Design has closed` を検索し、**2.1.349 の中に2か所**あることを確認
- CHANGELOG 全文で `extraKnownMarketplaces` を検索し、**自動更新を既定にする予告は 2.1.331 のままで、今日の 2.1.349 の記述は別の変更**であることを確認
- 2.1.349 の中の「regression in 2.1.3xx」を数え、**347 が3件・348 が2件**であることを確認
- 2.1.349 に `Code Mode` が**0件**、`safety check` が**0件**であることを確認
- 増えたページのうち2ページを直接取得（MCP トンネルの概要 10,052バイト／Claude でサインイン 6,803バイト、どちらも HTTP 200）

**今日の検索（二次情報・未確認）**

- Cowork まわりを検索しましたが、**12月16日付の項目は見つかりませんでした**。検索結果で見えた最新の日付入りの項目は**12月1日の「月次まとめの使った時間」**です。
- 新しく出た情報が1つあります。**一次情報では確認できていません。**
  - **2026年7月の報道として「Claude Cowork はデスクトップを離れる。Anthropic がこのエージェントを Web とモバイルに移し、タスクをクラウドに移すので、オフラインの間も動く。Max プラン（月100ドルから）の加入者はベータで先に使える」**という記述が出ました。12月16日の検索で出た「Cowork が Web とモバイルに来たのは7月7日」という記述と整合します。

参考にした検索結果のページ: [Cowork 製品ページ](https://claude.com/product/cowork)、[Cowork とチャットは1つの Claude に（変更履歴・2026-09-16）](https://claude.com/de/changelog/cowork-and-chat-are-one-claude)、[記憶の管理](https://support.claude.com/en/articles/12138966-managing-memory)、[TechRadar](https://www.techradar.com/ai-platforms-assistants/claudes-latest-upgrade-is-the-ai-breakthrough-ive-been-waiting-for-5-ways-cowork-could-be-the-biggest-ai-innovation-of-2026)、[VentureBeat](https://venturebeat.com/orchestration/claude-cowork-turns-claude-from-a-chat-tool-into-shared-ai-infrastructure)（いずれもこの環境からは開けず、検索結果の要約だけを見ています）

**未確認のまま持ち越しているもの（出典つき）**

| 項目 | 出典 | なぜ未確認か |
|---|---|---|
| **12月17日に受け付けられなくなる残り3つの設定（今日）** | CHANGELOG 2.1.340 | 4つのうち `chatTabEnabled` しか名前が出ていない。今日のリリースにも記述なし |
| **2.1.350 の中身** | **CHANGELOG 2.1.350（今日）** | 「不具合の修正と信頼性の改善」としか書かれていない |
| **これまでウェブ検索をまとめていたモデルは何か** | **CHANGELOG 2.1.349（今日・`CLAUDE_CODE_WEB_SEARCH_MODEL` の追加）** | 既定が何かは書かれていない |
| **MCP トンネルの3つめの部品** | **新ページ（今日追加）** | 概要の続きを読んでいません |
| **その他の新ページ9ページの中身** | **新ページ（今日追加）** | まだ読んでいません |
| `MEMORY.md` に書いた決めごとが、どの程度守られるのか | CHANGELOG 2.1.348 | 「厳密に従うべき指示としては渡さない」としか書かれていない |
| Claude がパスワードを記憶する仕組みの詳細 | CHANGELOG 2.1.348 | 「消えてしまう不具合を直した」としか書かれていない |
| Cyber Verification Program の中身 | 新ページ（12月16日） | まだ読んでいません |
| 使用量と費用のプロジェクト/札別の集計の決まりと上限 | 新ページ3つ（12月16日） | まだ読んでいません |
| Claude Desktop の Cowork 関連の修正の日付 | 12月16日の検索（v18.35363.2） | 日付が出ていない |
| Cowork 専用の変更履歴が6月末で止まっているのか | 12月16日の検索 | 一次情報が読めない |
| Cowork が Web とモバイルに来た日（2026-07-07）と、その経緯 | 12月16日・17日の検索 | 一次情報が読めない |
| `communications-kit` ページの中身と、ヘルプセンターへ移った理由 | 12月15日の HTTP 307 の確認 | 転送先の `support.claude.com` が読めない |
| プラグイン API の `content_scan.reason` が、どの SDK の版からアンダースコアになるのか | Platform リリースノート 2026年12月14日 | 版の番号が書かれていない |
| `$10` 以降を引数に使っているスキルがあるかどうか | CHANGELOG 2.1.347 | 原さんのスキルの中身を見ていない |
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
| auto モードの「組み込みの安全確認」が終わる日付 | CHANGELOG 2.1.339 | 2.1.349 にも日付が書かれていない |
| 原さんの環境が auto モードなのは設定か、12月10日に直った不具合によるものか | CHANGELOG 2.1.341 | 原さんの設定ファイルを見ていない |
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

このクラウド環境からは `www.anthropic.com` / `www.claude.com` / `claude.com` / `support.claude.com` / `status.anthropic.com` が開けません。

---

気になるものがあれば、そのまま聞いてください。

---

過去のダイジェスト一覧は [INDEX.md](INDEX.md) を参照してください。
