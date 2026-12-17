<!-- このファイルは scripts/finalize.sh が自動生成します。直接編集しないでください。 -->
<!-- 編集する場合は digests/2026-12-18.md を直してから finalize.sh を再実行してください。 -->

# Claude まわりの今日の更新（2026-12-18 JST）

## ① 今日の要点

- **Claude Code が2つ出ました。2.1.351（1件のみ）と 2.1.352（112件・VS Code 拡張の9件を除いて103件）**です。npm も **2.1.352** に追いついています。
- **原さんの定期実行に直接当たる修正があります。** 「**Claude が自分で予約した起床（wake-up）が、誰も始めていない `/loop`（繰り返し実行）として走ってしまうことが多い**」という不具合が直りました（②の1）。
- **アカウントとサインインまわりの修正が7件まとめて入りました。** いちばん大きいのは「**Claude Desktop のセッションが設定ファイルのサインイン情報を上書きして、同じパソコンのターミナルや VS Code のセッションが別のアカウントや組織に切り替わってしまう**」というものです（②の3）。
- **データが失われる不具合が9件直りました。** worktree（作業用の複製）を消すと**その中に取り付けていたディスクやフォルダのファイルまで消える**、`claude purge` が**似た名前の別プロジェクトのセッションを消す**、など（②の4）。
- **新しい期限が出ました。2027年1月5日以降**です。プロキシや独自の証明書を使っている有料契約で、**一部のリクエストの送り先が `/v1/messages/` の下に変わります**（②の8）。
- **Artifact（成果物）の上限が、昨日 23 MiB になったばかりで、今日 32 MiB になりました。**
- Platform（API）側は **12月17日の更新が1件**と、古い節への追記が2件、そして**11月24日の節が後から新しく作られていました**（③(4)）。
- **Platform のドキュメントが30ページ増えました**（減ったページは0）。うち20ページは「Enterprise Frontier Safeguards を自社の顧客に提供する」仕組みです。
- 価格・モデル一覧・モデル引退予定の**3つは、前日とファイルごとバイト単位で完全に同じ**でした。

---

## ② ⚠️ 今の使い方が変わるもの

### 1. 自分で予約した起床が、頼んでいない `/loop` として走る不具合が直りました

> Fixed wake-ups that Claude schedules for itself often running as a `/loop` that nobody started（CHANGELOG 2.1.352）

- **wake-up（起床）**＝Claude が「後でまたこの作業に戻る」ために、自分で時刻を予約しておく仕組みです。
- **`/loop`** ＝同じ指示を一定の間隔で繰り返し実行させるコマンドです。
- その予約した起床が、**誰も始めていない `/loop` として走ってしまうことが多かった**、という不具合です。
- **原さんは定期実行が中心なので、ここは直接関わります。** 「頼んでいない繰り返しが走っていた」「同じ作業が何度も来た」ということがあったなら、これが原因の候補です。
- あわせて定期タスクの変更がもう1つあります。「**会社が使えなくしたモデルを指定している定期タスクは、たとえば Sonnet のタスクなら、Opus に切り替わるのではなく、許可されている中でいちばん新しい Sonnet で動くようになった**」というものです。

### 2. 前の版で壊れたものが4件直りました

CHANGELOG が自分で「regression（前の版で起きた不具合）」と書いているものです。**2.1.349 が2件、2.1.348 が1件、2.1.333 が1件**でした（VS Code 拡張の中にもう1件ありますが、そちらは追っていません）。

1. **（349）Claude in Chrome が、`/compact` の後に別のサイトを頼むと、入力中のページを置き換えてしまうことが以前より増えた**
2. **（349）ホームフォルダ自体が git リポジトリになっていると、git コマンドのたびに確認が出る。** 今は**そのリポジトリを信頼して確認を終わらせるためのコマンドを、確認の中で教えてくれます**
3. **（348）`CLAUDE_CODE_SHELL` に、素の `sh` を起動するラッパースクリプトを指定していると、Bash の出力に `builtin: not found` という行が出る**
4. **（333）セッションの始めのほうで、`X=1; ls` のようにシェルの変数を設定するコマンドが、一瞬だけ許可を求めてくる**（`-p` では断られていました）

### 3. アカウントとサインインまわりの修正が7件あります

**いちばん影響が大きそうなのが1つめです。**

> Fixed Claude Desktop sessions overwriting the signed-in account in `~/.claude.json`, which could switch a terminal or VS Code session on the same machine to another account or organization（CHANGELOG 2.1.352）

- **Claude Desktop のセッションが、設定ファイル（`~/.claude.json`）のサインイン情報を上書きしてしまい、同じパソコンのターミナルや VS Code のセッションが、別のアカウントや組織に切り替わってしまうことがあった**、というものです。
- **原さんはデスクトップアプリをお使いなので、同じ Mac でターミナルや VS Code も使っているなら当たっていた可能性があります。**

残り6件も並べます。

- **別のプログラムが Claude Code を起動して、最初の返答の直後に止めると、ログインの更新中だった場合にサインアウトさせられてしまう**不具合を修正
- **別のセッションがログインを更新した後、claude.ai から同期したスキルが「Unknown skill」で失敗する**不具合と、**2つのアカウントや組織にサインインしているパソコンで、同期したプラグインが消えてしまう**不具合を修正
- **claude.ai 側でコネクタにサインインし直した後も、新しいセッションでは「認証が必要」と表示され続ける**不具合を修正（**原さんはコネクタを4つつないでいるので、これは関わる可能性があります**）
- **claude.ai のログインの期限が切れたとき、Console の鍵や `ant auth login` の設定も保存されていると「このセッションは別のアカウントのものです」と表示される**不具合を修正
- **契約が終了したときに「組織が Claude の購読アクセスを無効にしました」と誤って報告される**不具合と、`/model` が**生の「OAuth authentication is currently not allowed」というエラーを出す**不具合を修正
- **一部の購読のログインが「Claude API」と表示される**不具合と、**自分で設定した支出の上限や利用クレジットの設定なのに「組織のせい」だとメッセージが言う**不具合を修正

### 4. データが失われる不具合が9件直りました

**今日はこの分類がいちばん多い日です。**

> Fixed removing a worktree deleting the files of a disk or folder mounted inside it (Linux and WSL)（CHANGELOG 2.1.352）
> Fixed `claude purge` deleting the sessions of another project with a similar path, such as `my_app` when purging `my-app`; any memory that the two share is still deleted（CHANGELOG 2.1.352）

- **worktree（作業用の複製）を削除すると、その中に取り付けていたディスクやフォルダのファイルまで消えてしまう**不具合を修正（Linux と WSL）。**囲いの外にあるデータが消える類です。**
- **`claude purge`（データの消去）が、似た名前の別プロジェクトのセッションまで消してしまう**不具合を修正。例として「`my-app` を消そうとすると `my_app` のセッションも消える」が挙がっています。**ただし注意書きが付いています。「両者が共有している記憶は、今でも削除されます。」**
- **npm の更新が、ダウンロードが途中で切れたときに、動いていた Claude Code を起動しないものに置き換えてしまう**不具合を修正
- **画面なし（headless）・SDK・クラウドのセッションが、再開時にそれまでの会話を失う**不具合を修正（空のメッセージの後や、裏の処理の報告の後など）
- **Claude が作業している間に `/clear` してからメッセージを送ると、そのメッセージが失われる**不具合を修正
- **`←`・`/background`・終了のダイアログでセッションを裏に回すと、ディスクに保存されていなかった会話が失われる**不具合を修正。**今はセッションが開いたまま残り、理由を伝えます**
- **`claude --bg --resume <id>` で作った裏の写しが、最初のやりとりの前に再起動されると会話を失う**不具合を修正
- **とても長いセッションの記録が数ギガバイト単位で膨らみ、再開が遅くなる**不具合を修正。原因は「**まとめ直しのたびに、全部の道具の呼び出しの一覧をもう1つ保存していた**」ことでした
- **Windows: ウイルス対策・バックアップ・同期のソフトが記録ファイルを一瞬ロックすると、会話の履歴からメッセージが失われる**不具合を修正

### 5. auto モードと「危険な削除」の扱いが2件変わりました

> Fixed Claude not seeing why a command was flagged after you answer No to a dangerous `rm`, or to auto mode's prompt after repeated blocks, on Opus 5.5 and later models（CHANGELOG 2.1.352）
> Changed auto mode to block a recursive delete that its safety check flags even if an ask rule covers it, where you can allow a blocked command; the rule's prompt opens once you allow a retry（CHANGELOG 2.1.352）

- **1つめ（修正）**: **危険な `rm` に「いいえ」と答えた後や、繰り返しブロックされた後の auto モードの確認に答えた後、Claude が「なぜそのコマンドが引っかかったのか」を見られなかった**不具合が直りました（Opus 5.5 以降のモデル）。**原さんは Opus 5 なので、この修正の対象ではありません。**
- **2つめ（変更）**: **auto モードは、安全確認が引っかかった「再帰的な削除」を、たとえ『毎回聞く』ルールで覆われていてもブロックする**ようになりました。ブロックされたコマンドをその場で許可できる場面では、**許可してやり直させると、そのときにルールの確認が開きます**。
  - **つまり「毎回聞く」ルールを置いていても、再帰的な削除はまず止まります。**

### 6. 「Stop の後に自分で動き出す」系が4件直りました

> Fixed cloud sessions starting a turn by themselves right after you press Stop because a notification was waiting; it is now read after your next turn（CHANGELOG 2.1.352）
> Fixed Claude being told that a command or edit was rejected when you pressed Esc after it had started, which could make it do the work twice（CHANGELOG 2.1.352）
> Fixed a subagent refusing to continue after Claude stopped it, because it was told you had rejected its command（CHANGELOG 2.1.352）
> Fixed a stopped teammate still running its queued tool calls（CHANGELOG 2.1.352）

- **クラウドセッションが、Stop を押した直後に、待っていた通知のせいで自分でやりとりを始めてしまう**不具合が直りました。**今はその通知は、次のやりとりの後に読まれます。**
- **コマンドや編集が始まってから Esc を押すと、Claude に「拒否された」と伝わってしまい、同じ作業を2回やることがあった**不具合が直りました。
- **Claude が止めたサブエージェントが、「こちらがコマンドを拒否した」と伝わっていたために続行を断る**不具合が直りました。
- **止めた仲間（teammate）が、待機中の道具の呼び出しをそのまま実行してしまう**不具合が直りました。
- Stop まわりの修正は、2.1.340 から数えて**8つめの版**です（340・341・345・346・347・348・349・352）。

### 7. Artifact の上限が、2日で 16 MiB → 23 MiB → 32 MiB になりました

> Changed the Artifact tool to publish pages and files of up to 32 MiB, up from 23 MiB（CHANGELOG 2.1.352）

- **昨日 23 MiB になったばかりで、今日 32 MiB になりました。** その前は**ページと文字のファイルが 16 MiB、それ以外が 15 MiB** でした。
- **2日続けて上限が引き上げられています。**

### 8. 【新しい期限】2027年1月5日以降、プロキシの設定の見直しが要ります

> Changed Pro, Max and Ultra sessions with custom certificate or TLS settings: some model requests now use paths under `/v1/messages/`. Proxy rules should match the `/v1/messages` prefix（CHANGELOG 2.1.352）
> Changed soon (January 5, 2027 or later): all paid subscriptions behind a proxy or custom CA will send some requests to paths under `/v1/messages/`. Proxy rules should match the `/v1/messages` prefix（CHANGELOG 2.1.352）

- **今日から**: Pro・Max・Ultra で**独自の証明書や TLS の設定を使っているセッション**は、**一部のモデルへのリクエストが `/v1/messages/` の下のパスを使う**ようになりました。
- **2027年1月5日以降**: **プロキシや独自の CA（認証局）の後ろにある有料契約すべて**が、同じようになります。
- **どちらも対処は同じです。「プロキシの設定は `/v1/messages` という接頭辞に一致するようにしてください。」** 完全一致のルールを書いていると、**新しいパスが通らなくなります。**
- 原さんは会社のプロキシを通していないはずなので、対象外と思われます。**ただし新しい期限なので、期限表に入れます。**

### 期限の数え直し（JST 2026-12-18 基準）

| 期限 | 何が起きるか | 残り | 出典の強さ |
|---|---|---|---|
| **2027-01-05 以降** | **プロキシや独自 CA の後ろの有料契約すべてで、一部のリクエストが `/v1/messages/` の下のパスになる** | **18日** | **一次情報（CHANGELOG 2.1.352・今日追加）** |
| 2027-01-22 | Opus 4.5 の API 引退 | **35日** | 一次情報 |

**昨日が期限だった「Claude Desktop が4つの設定を受け付けなくなる」について**

- **今日取得した一次情報（2.1.351・2.1.352・Platform リリースノート）には、この期限について何も書かれていません。**
- 「受け付けなくなった」という報告も、「延期した」という報告もありません。**確かめられていません。**
- 名前が出ていたのは4つのうち `chatTabEnabled` だけで、**残り3つが何かは今日も書かれていません。**

---

## ③ 今日の変更（説明つき）

### (1) Enterprise Frontier Safeguards を、承認された会社が自社の顧客に提供できるようになりました（20ページ新設）

> Approved companies can now offer Enterprise Frontier Safeguards (EFS) to their own eligible customers. Offering EFS is in beta.（Platform リリースノート 2026年12月17日）

- **Enterprise Frontier Safeguards（EFS）**＝この連載で以前に出てきた、**データを残さない設定（ZDR）や、顧客自身が持つ保管場所を使う**ための、大企業向けの安全の仕組みです。
- これまでは Anthropic が組織に直接提供するものでしたが、**承認された会社が、自社の（条件を満たす）顧客に EFS を提供できる**ようになりました。**ベータ**です。
- **ドキュメントが20ページまとめて増えています。** `enterprise-frontier-safeguards/` の下に、`platforms`（本体）と、`platforms-onboard`（顧客の受け入れ）/ `platforms-offboard`（終了）/ `platforms-manage-customers`（顧客の管理）/ `platforms-eligibility-rules`（条件）/ `platforms-workspace-rules`（ワークスペースの決まり）/ `platforms-set-up`（設定）/ `platforms-amazon-bedrock` / `platforms-claude-on-google-cloud` / `platforms-customer-bucket`（顧客の保管場所）とその設定2ページ / `platforms-internal-organization`（社内の組織）/ `platforms-whole-application`（アプリ全体）/ `platforms-status-fields-and-events`（状態の項目とイベント）/ `platforms-troubleshooting`（困ったとき）など。あわせて `apply`（申し込み）と `apply-from-a-link`（リンクからの申し込み）の2ページも増えました。
- **中身はまだ読んでいません。**
- これは「Claude を自社の製品に組み込んで、顧客に売っている会社」向けの話です。原さんの使い方には関わりません。

### (2) 使用量と費用を、プロジェクトの外のチャットやセッションも含めて「札」単位で集計できるようになりました

> The Usage and Cost Analytics API can now break down usage and cost by tag, such as a cost code, across projects and the chats and sessions outside them.（Platform リリースノート・古い節への追記）

- 12月10日から続いている「プロジェクトタグ」の話の、続きです。
- これまではプロジェクト別・札別でしたが、**今度は「札」を軸にして、プロジェクトの中も外（単独のチャットやセッション）もまとめて集計できる**ようになりました。
- 例として「**コストコード**」（経理で使う費目の番号）が挙がっています。
- **Claude Enterprise の条件を満たす組織でベータ**です。ドキュメントも1ページ増えました（`chat-and-session-tags`）。

### (3) Claude Tag API で、Access bundle のリポジトリとプラグインを読み書きできるようになりました

> The Claude Tag API can now read and replace the GitHub repositories and the plugins in an Access bundle.（Platform リリースノート・古い節への追記）

- **Claude Tag** ＝Slack の中で Claude を呼び出して使う仕組みです。**Access bundle** は「このまとまりの人は、これらのリポジトリとプラグインを使える」という許可のまとまりです。
- その中身（**GitHub のリポジトリとプラグイン**）を、**API から読んで、まるごと差し替えられる**ようになりました（部分的な追加・削除ではなく「置き換え」です）。
- **Claude Enterprise 向けのベータ**で、`experimental-claude-tag-2026-10-21` というベータ用のヘッダーが必要です。
- ドキュメントも2ページ増えました（`claude-tag-bundle-repositories`・`claude-tag-bundle-plugins`）。12月10日に API の参照ページ6ページが増えていたものの、説明ページが今日できた形です。

### (4) 11月24日の節が、後から新しく作られていました

今日の差分で分かったことです。**リリースノートに「### November 24, 2026」という節が、まるごと新しく追加されていました。**

> We've added the data controls API, in beta. It sets the Cloud Storage buckets and Cloud KMS keys that Enterprise Frontier Safeguards uses for your project on Google Cloud's Agent Platform. Setting a key or bucket needs Anthropic's approval.

- **data controls API** ＝Google Cloud の Agent Platform 上の自分のプロジェクトについて、**EFS が使う保管場所（Cloud Storage のバケット）と暗号の鍵（Cloud KMS のキー）を指定する**ための API です。
- **鍵やバケットの設定には Anthropic の承認が必要**と書かれています。
- **ここで注目したいのは、内容そのものより「3週間以上前の日付の節が、今日になって現れた」ことです。**
  - 12月11日には「12月9日の節が後から書き換えられていた」ことをお伝えしました。
  - **リリースノートは、後から直されるだけでなく、過去の日付の節が後から足されることもある**、ということです。
  - **1日分の差分だけを見ている私の読み方では、こういう後出しは、足された日に初めて見えます。** 11月24日の時点ではこの節は存在しませんでした。

### (5) `/code-review` に「積み重ねた枝をまとめて見る」機能と、MCP ツールの引数単位のルールが付きました

> Added `/code-review --stack` to review a branch and those it is stacked on in one run, with findings grouped by branch. With `--comment`, each finding goes to its own branch's pull request（CHANGELOG 2.1.352）
> Added support in settings files for deny and ask rules on one parameter of an MCP tool, such as `mcp__github__create_pull_request(repo:acme*)`（CHANGELOG 2.1.352）

- **1つめ**: `/code-review --stack` で、**今いる枝と、その土台になっている枝を、1回でまとめてレビュー**できるようになりました。指摘は**枝ごとに分けて**出ます。`--comment` を付けると、**それぞれの指摘がその枝のプルリクエストに付きます。**
- **2つめ**: **MCP の道具について、引数1つを指定した「拒否」「毎回聞く」のルールを設定ファイルに書ける**ようになりました。
  - 例として `mcp__github__create_pull_request(repo:acme*)` が挙がっています。「GitHub のプルリクエスト作成のうち、`acme` で始まるリポジトリについてのもの」という指定です。
  - **これまでは道具ごとにしか指定できなかったものが、「どの対象に対してか」まで絞れる**ようになった、ということです。
  - 原さんは Square・Gmail・Google ドライブ・Google カレンダーをつないでいます。**理屈のうえでは「この相手にだけ聞く」といった書き方ができるようになりましたが、どう書けるかは道具ごとの引数の名前によります。** 私は原さんの設定を見ていないので、使えるかどうかは分かりません。

### (6) 2.1.351 は1行だけです

```
## 2.1.351

- Bug fixes and reliability improvements
```

- **昨日の 2.1.350 とまったく同じ1行**です。内容は「不具合の修正と信頼性の改善」だけで、**中身は書かれていません。**
- **2日続けて、中身の書かれていない版が出た**ことになります。

---

## ④ 一行で流すもの（全72件）

### Claude Code 2.1.352 — 追加（8件）

1. 会社の設定に `pluginRedirects` を追加。**組織が、利用者を「あるプラグイン」から「自分たちが管理する配布元の、審査済みの写し」へ移せる**ようになった。**有効/無効の状態と、秘密でない設定は引き継がれます**
2. `/diff` に、セッションのリポジトリごとのタブを追加（`/add-dir` で足したものなど）。**複数のリポジトリを含むフォルダで始めたセッションでも `/diff` が使える**ようになった
3. `sandbox.network.allowLocalPorts` を追加。macOS で、**サンドボックスの中のコマンドが localhost の特定のポートにつなげる**ようになる
4. Google Cloud 上の Claude（Anthropic 運営）で **fast モード（`/fast`）が使える**ようになった（Claude Desktop を除く。Opus 5.5 と最新の Fable 向け）。**断られたときは通常の速さに戻ります**
5. `OTEL_LOG_TOOL_NAMES` を追加。**道具の入力は記録せずに、MCP・スキル・プラグインの名前だけ**を、OpenTelemetry の道具・`skill_activated`・`plugin_loaded` のイベントに記録する
6. `/claude-api` のスキルに Rust を追加。**Rust のプロジェクトでは、cURL を勧める代わりに Rust 用の Anthropic SDK を使う**ようになった
7. `CLAUDE_CONFIG_DIR` が `~` で始まっているときに、起動時の警告を追加。**`~` は展開されないので、プロジェクトごとに別々の設定フォルダができてしまいます**
8. `/doctor` と `claude doctor` に警告を追加。**macOS のファイル監視の仕組みがメモリを使いすぎているとき**と、**起動時ファイルが無くてもシェルの起動が遅いとき**

### Claude Code 2.1.352 — モデルの選ばれ方・gateway（7件）

9. Claude アプリの gateway のセッションが、**その gateway が提供する最新の Opus と Sonnet ではなく、Opus 4.7 と Sonnet 4.6 を既定にしてしまう**不具合を修正
10. `ANTHROPIC_BASE_URL` の gateway が最新のモデルを断ると、**Default・`opus`・`sonnet` のモデルで毎回のやりとりが失敗する**不具合を修正。**今は1つ前のモデルに移ります**
11. `claude --agent` が、エージェントの `model: opus`（など）が使えないときに失敗する不具合を修正。**今は古いモデルへ段階的に下がります**（Claude API・Bedrock・Vertex・Foundry）
12. 呼び出しの入力を**小分けではなく一度に送る gateway** の後ろで、**道具の呼び出しが「引数が足りません」で失敗する**不具合を修正（anthropics/claude-code#117301）
13. `CLAUDE_CODE_EXTRA_BODY` が、**思考を許すモデルで思考をオフにすると全部の指示が失敗する**不具合と、**`thinking` を受け付けないモデルで WebFetch と指示の hook が失敗する**不具合を修正（anthropics/claude-code#99832）
14. Claude アプリの gateway の後ろでの `/model` の改善: **その gateway が提供する Opus・Sonnet・Haiku の版を表示する**ようになった
15. Claude アプリの gateway の既定を更新。**古い Opus や Sonnet にとどまりたいときは `ANTHROPIC_DEFAULT_OPUS_MODEL` か `ANTHROPIC_DEFAULT_SONNET_MODEL` を設定してください**

### Claude Code 2.1.352 — セッション・サブエージェント（6件）

16. ワークフローのエージェントが、**利用上限がリセットされた後や、ワークフローを再開したときに、最初からやり直してしまう**不具合を修正。**今は止まったところから続けられます**
17. `claude -p` の結果が、**Claude の答えの最後の部分しか含まない**不具合と、**返答が思考で終わっていると何も返らない**不具合を修正（anthropics/claude-code#117290・#117229）
18. **とても長いメッセージが1つあると、それ以降のメッセージが全部「Prompt is too long」で失敗する**不具合を修正（Bedrock・Vertex・Foundry・gateway、記録送信を切っている場合）
19. デスクトップアプリ・VS Code・`claude -p`・SDK で、**裏のサブエージェントが、自分のコマンドや Monitor が終わった後も、本体の会話の最初のやりとりが終わるまで再開しない**不具合を修正
20. **止めたサブエージェントが起動したプログラムが生き残ってしまう**不具合と、**別のエージェントがメッセージを送った後にサブエージェントの結果が失われる**不具合を修正（Bedrock・Vertex・Foundry、記録送信を切っている場合）
21. **Claude の質問に答えた後も、裏のエージェントが動いていると「入力待ち」と表示され続ける**不具合を修正

### Claude Code 2.1.352 — 計画（plan）・目標（4件）

22. `/goal`（目標）が、「**または20ターンで止まる**」のようなやりとりの回数の上限を**超えて走ってしまう／手前で止まってしまう**不具合を修正
23. plan モードが、**Claude が計画をファイルに保存していなかったときに空の計画の承認を求めてくる**不具合と、**承認の確認に貼り付けた画像を失う**不具合を修正
24. 「clear context（文脈を消す）」で承認した計画が、**作業フォルダ・モデル・道具・エージェント・スキルを Claude に伝えないまま始まってしまう**不具合を修正
25. `/goal`・`!` コマンド・MCP の指示の後の最初のやりとりが、**plan モードの指示を持たずに始まってしまう**不具合を修正

### Claude Code 2.1.352 — 表示・入力（6件）

26. `/compact` と自動のまとめ直しが、**旧来の表示方式で画面上のメッセージを消してしまう**不具合を修正。**今はスクロールの履歴に残ります**（画面読み上げモードを除く）
27. macOS と Linux の全画面モードで、**ファイルの編集後やスクロールして戻った後に、ぐるぐる回る印と経過時間が固まる**不具合を修正
28. **アクセント付きの文字・日本語・中国語・韓国語・キリル文字**でコマンドやスキルの名前を打つと、**`/` のメニューが閉じてしまう**不具合を修正
29. tmux 3.7 で、**一部の絵文字の後の文字が消える**不具合と、**裏セッションが小さな変化のたびにパネル全体を描き直す**不具合を修正
30. 全画面モードの**スクロールの加速を、Terminal.app・Ghostty・Rex では既定でオフ**にした。戻したいときは `wheelScrollAccelerationEnabled` を `true` にする
31. 最近の macOS で、**ターミナルに文字を貼り付けるとシステムがセッションを終了させてしまうことがある**問題の信頼性を改善

### Claude Code 2.1.352 — 検索・コマンド（4件）

32. mise（開発環境の道具）を設定していると、`source ~/.zshrc` や `source ~/.bashrc` の後に**「知らないコマンド」のエラーが繰り返し出続ける**不具合を修正
33. macOS で、**フォルダの中にオンラインにしか実体が無いファイルがあると、Grep が終わった検索を繰り返す／一致を見失う**不具合を修正
34. Windows: **Monitor や `npm run` を止めても、`tail`・`grep`・開発用サーバーなどのプログラムが動き続ける**不具合を修正
35. Windows: 作業フォルダより下のフォルダを検索するとき、**`src/*.ts` のようなパターンで Glob と Grep が何も見つけられない**不具合を修正

### Claude Code 2.1.352 — hook・設定・プラグイン（6件）

36. 会社の設定の `PreToolUse` hook が、**その道具に無い項目を含む `updatedInput` を返すと、組み込みの道具の呼び出しが断られる**不具合を修正
37. サーバー側の設定が手元に保存されていないとき、**その設定で有効にしたプラグインが、MCP サーバー・スキル・エージェント抜きで読み込まれる**不具合を修正（VS Code とデスクトップアプリ）
38. サーバー側の `autoCompactWindow`（まとめ直しの枠）が、**設定が手元に保存されていない状態で始まったセッションで無視される**不具合を修正。**動いているセッションも、会社側の枠の変更に従うようになりました**
39. `/reload-plugins` が、**起動に失敗したプラグインのローカルの MCP サーバーを再起動しない**不具合と、**プラグインの入力欄でマウスのクリックがカーソルを動かさない**不具合を修正（anthropics/claude-code#116701）
40. `--settings` でサンドボックスをオンにしていると `/sandbox exclude` が断られる不具合（anthropics/claude-code#98592）と、**macOS のサンドボックスがキーチェーンを塞いでいると `claude doctor` が何も表示しない**不具合を修正
41. `claude plugin list --json` が、プラグインの `.mcpb`・`.dxt` のサーバーについても **`${user_config.*}` の差し込み枠を表示する**ようになった（他のプラグインのサーバーと同じ扱い）

### Claude Code 2.1.352 — 記憶・コネクタ・その他の修正（5件）

42. **こちらから新しいメッセージが来て中断されると、Claude がコネクタの操作（メールの送信など）を繰り返してしまう**不具合を修正
43. `CLAUDE_CODE_DISABLE_AUTO_MEMORY` や `--safe-mode` で自動の記憶をオフにしていても、**再開した会話では Claude が記憶を保存し続ける**不具合を修正
44. `claude -p --input-format stream-json` が、返答の後に **`content` が空の利用者メッセージが続くと「This model does not support assistant message prefill」で失敗する**不具合を修正
45. `claude setup-token` が、**狭いターミナルでトークンを改行入りで表示してしまい、コピーしたトークンでサインインできなくなる**不具合を修正
46. Windows: 裏セッションを開いた後、**行ごとに表示が1列ずつ左にずれていき、ウィンドウの大きさを変えるまで直らない**不具合を修正

### Claude Code 2.1.352 — 改善（4件）

47. `/mcp` が、**プロジェクトの `.mcp.json` のサーバーのうち、承認待ちのものと却下されたものも一覧する**ようになった。**それぞれどうすればよいかも出ます**
48. Bedrock・Vertex・Foundry・gateway での auto モードの改善: **サブエージェントの動作の安全確認が、こちらの最近のメッセージを読む**ようになった
49. macOS と Linux のサンドボックスでの Node の `fetch` と `https` の改善: **許可されているホストに届かないとき、Claude に「`NODE_USE_ENV_PROXY=1` を付けてやり直すよう」伝える**ようになり、サンドボックスの自動許可もそれを受け付けるようになった
50. Windows: **Grep と Glob の速度を、検索の処理を1つ使い回すことで改善**（Bedrock・Vertex・Foundry でも）。やめたいときは `rg` を `PATH` に置いたうえで `USE_BUILTIN_RIPGREP=0` を設定する

### Claude Code 2.1.352 — 変更（7件）

51. `claude -p` と VS Code の `/code-review` を、**Opus 5.5 と Fable の max 未満の effort のとき、見逃した不具合を探し、細かい指摘を隠す**ようにした（`--include-nits` か `--include-pre-existing` で表示）。**昨日ターミナルとクラウドに入ったものが、今日この2つにも広がりました**
52. **1分以上前のコマンドは、サブエージェントにメッセージがあるときに裏へ回る**ようになった（Bedrock・Vertex・Foundry、記録送信を切っている場合。`claude -p` とセルフホスト実行役は対象外）
53. そうして裏に回ったコマンドについて、**`PostToolUse` hook が「出力なしの成功」として受け取る**ようになった。`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` で避けられますが、**裏のタスク全部がオフになります**
54. **MCP サーバーからのイベントの購読が、Remote Control・VS Code・Claude Desktop のセッションで30分で切れなくなった**（昨日ベータで入った機能の改善）
55. `claude remote-control` と `claude ultrareview` の「このフォルダを信頼しますか」という質問を、**「いいえ」から始まるメニュー**に変えた
56. Claude Desktop の Claude タブで、他社の提供元を使っている場合の自動のまとめ直しを、**Sonnet 5.5 と Haiku 5.5 では100万から50万の枠に**変えた。管理者は `autoCompactWindow` で変えられる
57. **MCP サーバー向けの実験的なサインイン `CLAUDE_CODE_ENABLE_XAA` を削除**（`claude mcp xaa`・`--xaa`・`oauth.xaa`・`xaaIdp`）。**これらのサーバーは今後 `/mcp` の通常の OAuth でサインインします**

### Claude Code 2.1.352 — セルフホスト実行役（3件）

58. 壊れた `managed-mcp.json`、不正な会社の設定、**`settings.json` に書かれた `mcpServers`（そこでは無視されます）**、失敗したりサインインが必要だったりするホストの MCP サーバーについて、ログの警告を追加
59. （互換性のない変更）**ログの文面を変更したので、監視の条件を更新してください。** `may be severed` と `NOT reaching the child` は無くなりました。**`NOT delivered` か `never acked` を含む `WARNING` の行を探してください**
60. （互換性のない変更）ワークスペースの信頼がある場合の `EnterWorktree` が、**サブモジュールや、そのセッションが始めていないリポジトリを断る**ようになった。`cd` を使うか、ラッパーに `--add-dir <パス>` を足す

### Claude Code 2.1.352 — クラウドセッション（6件）

61. クラウドセッション用に選んだ GitHub のリポジトリが、**自分の GitHub アカウントでは読めない・push できない可能性があるとき**に警告を出すようになった
62. 一部の Team と Enterprise の人向けに、クラウドセッションの設定の GitHub の段階に「**Skip for now（今はとばす）**」ボタンを追加。**これまでは GitHub をつながないと先に進めませんでした**
63. 待機中に停止したクラウドセッションで、**メッセージの編集・Rewind（巻き戻し）・横チャットがよく失敗する**不具合を修正。**今はたいていセッションを起動し直します**
64. 最初のクローンが中断されたとき、**一部のクラウドセッションがリポジトリ抜きで始まってしまう**不具合を修正。**今はたいていクローンし直します**
65. **こちらの入力を求める MCP サーバーのフォームが、クラウドセッションのページを再読み込みすると消えてしまう**不具合と、**待っている最中にセッションを開くと表示されない**不具合を修正
66. **Claude が裏で始めたビルドやテストの実行を待っている間、一部のクラウドセッションが横の一覧で「待機中」に見えてしまう**不具合を修正

### Claude Code 2.1.352 — Remote Control（1件）

67. `/remote-control` のダイアログが開いている間、**Remote Control のメッセージが返答されないまま残る**不具合と、**Claude が下のフォルダに移った後、返答の中のファイルのリンクが Remote Control 越しに開かない**不具合を修正

### Claude Code 2.1.352 — Claude Tag・Code Review（3件）

68. [Claude Tag] **Slack で effort（考える深さ）を指定できる**ようになった。Claude をメンションして `!effort xhigh` のように書くと、そのスレッドでの働き方が決まります
69. [Claude Tag] access bundle の許可ドメインに**パスのパターン**を書けるようになった。管理者は**あるドメインの一部のパスだけを許可できます**
70. [Code Review] **新しいプルリクエストが開いた知らせを Claude が受け取れなかったとき、レビューが一度も行われない**不具合を修正。**その直後のラベル付け・レビュー担当の指定・編集で、レビューが始められる**ようになった

### ドキュメントの数（2件）

71. Claude Code のドキュメント索引は、**英語230ページ・全リンク241・各言語の表示230ページで、すべて前日と同じ**（ページの増減0）
72. Platform のドキュメント索引で、**英語が 1,216 → 1,246ページ**（**30ページ増・減0**）。**11か国語の表示も 471 → 499ページ**に更新されました

### 件数の内訳

**2.1.352** は全112件。VS Code 拡張の9件を除いて**103件**です。そのうち**②と③で本文として説明したのが33件**で、**残り70件を上に全部書いています**。

**70 + 33 = 103。VS Code 拡張の9件以外は1件も落としていません。**

**2.1.351** は1件（「不具合の修正と信頼性の改善」のみ）で、③(6) で扱いました。

④ の72件の内訳は、この **70件** ＋ **ドキュメントの数の2件**です。Platform リリースノートの12月17日の1件・古い節への追記2件・新しく現れた11月24日の節1件（計4件）は ③(1)(2)(3)(4) で扱っています。

**増えた30ページの内訳**: EFS の提供20 ＋ Claude Tag の束2 ＋ 使用量の札1 ＋ **利用者プロフィール関連5**（`user-profiles/end-customer-applications`（最終顧客向けアプリ）・`user-profiles/promptable-offerings`（指示できる提供物）とその `examples`・`guardrails`（歯止め）・`requirements`（要件））＋ **自前サーバー関連4**（`dynamic-workflows`（動的なワークフロー）・`files`・`kubernetes/runc`・`scheduled-deployments`（予定された配備））= **30**。**EFS の20ページ以外は、いずれもまだ読んでいません。**

---

## ⑤ 📊 定点観測

| 項目 | 今日 | 前日 |
|---|---|---|
| Claude Code CHANGELOG の最新版 | **2.1.352**（351 と 352 の2つが出た） | 2.1.350 |
| npm で公開されている版 | **2.1.352**（4日連続で同日一致） | 2.1.350 |
| 実際に出たのに npm に無い版 | **0件**（6日連続） | 0件 |
| npm が求める Node.js の版 | **18 以上**（変化なし） | 18 以上 |
| 存在しないバージョン番号（累計） | 320・324・338・342・343・344（今日の追加なし） | 同じ |
| Platform ドキュメント（英語ページ） | **1,246**（+30） | 1,216 |
| Platform ドキュメント（索引の全リンク） | **1,252** | 1,222 |
| Platform ドキュメント（各言語の表示） | **499**（+28） | 471 |
| Claude Code ドキュメント（英語ページ） | **230**（変化なし） | 230 |
| Claude Code ドキュメント（索引の全リンク） | **241**（変化なし） | 241 |
| Claude Code ドキュメント（各言語の表示） | **230**（変化なし） | 230 |
| 価格表 | **変化なし**（ファイルごとバイト単位で前日と同じ） | — |
| モデル引退予定表 | **変化なし**（ファイルごとバイト単位で前日と同じ） | — |
| モデル一覧 | **変化なし**（ファイルごとバイト単位で前日と同じ） | — |

### Artifact の上限の推移（2日で2回上がりました）

| いつ | ページ・文字ファイル | その他 |
|---|---|---|
| 12月16日まで | 16 MiB | 15 MiB |
| 12月17日 | **23 MiB**（1本化） | 23 MiB |
| **12月18日（今日）** | **32 MiB** | 32 MiB |

### 日付が決まっていないもの

- **auto モードの「組み込みの安全確認」の終了** → 2.1.339 から警告が出ていますが、日付は今日も書かれていません。2.1.352 には `safety check` が2回出てきますが、**どちらも別の変更**です（④48番と②の5）
- Sonnet 4.5 の Amazon Bedrock 上での停止日 → **未発表**
- 会社配布プラグインの自動更新が既定になる「2026-11-30 以降のリリース」→ **2.1.352 でも切り替わっていません**（`extraKnownMarketplaces` が0件）
- Claude Haiku 4.5 は「2026-10-15 より早くは引退しない」日を過ぎて **64日**。引退予定表では今日も **Active**
- Ultra プランの**開始日**は今日も記録されず **54日**

### 数日で向きが変わった変更（累計27件。**今日4件追加**）

1〜23 は前日までのもの（件数だけ記録します）。今日の追加は以下です。

24. **Claude in Chrome が入力中のページを置き換えることが増えた: 349 で発生 → 352 で修正**
25. **ホームフォルダが git リポジトリだと git コマンドのたびに確認が出る: 349 で発生 → 352 で修正**（349 で入れた「`git status` などを先に確認する」変更が原因）
26. **`CLAUDE_CODE_SHELL` のラッパーで `builtin: not found` が出る: 348 で発生 → 352 で修正**
27. **変数を設定する Bash コマンドが一瞬許可を求める: 333 で発生 → 352 で修正**（**19日かかっています。今回いちばん古い回帰です**）

### 連続して直されている系統

- **Stop・「止めたのに動く」まわり: 8つの版で連続**（340・341・345・346・347・348・349・**352**）。今日は4件（②の6）
- **auto モード: 5日連続**（345→346→347→348→349→**352**。今日は修正1件・変更1件・改善1件）
- **`rm` と削除の扱い: 5日連続**（347 で検査追加 → 348・349 で調整 → **352 で「再帰的な削除は『毎回聞く』ルールがあってもブロック」**）
- **「Prompt is too long」: 3回目**（345 MCP の道具 → 346 CLAUDE.md → **352 とても長いメッセージ1つ**）

### Code Mode 関連の累計修正件数

**91件（9日連続で同じ）。2.1.351 と 2.1.352 に Code Mode の項目は0件**でした。

### 今日の不具合報告番号付きの修正（7件）

- #117290・#117229 `claude -p` の結果が最後の部分しか返らない（④17番）
- #117301 gateway の後ろで道具の呼び出しが「引数が足りません」で失敗（④12番）
- #99832 `CLAUDE_CODE_EXTRA_BODY` で思考をオフにすると全部失敗（④13番）
- #116701 `/reload-plugins` がプラグインの MCP サーバーを再起動しない（④39番）
- #98592 `--settings` でサンドボックスをオンにすると `/sandbox exclude` が断られる（④40番）
- #116393 **VS Code 拡張の9件のうちの1件**（中身は追っていません）

---

## ⑥ 🔗 出典

**一次情報（今朝 8/8 すべて HTTP 200 で取得成功）**

- Claude Code CHANGELOG — https://code.claude.com/docs/en/changelog.md （1,686,315バイト・+17,333）
- Claude Code ドキュメント索引 — https://code.claude.com/docs/en/llms.txt （55,474バイト・−20。ページの増減は0）
- Platform リリースノート — https://platform.claude.com/docs/en/release-notes/api.md （176,676バイト・+1,962）
- Platform ドキュメント索引 — https://platform.claude.com/docs/en/llms.txt （147,820バイト・+5,421）
- モデル一覧 — https://platform.claude.com/docs/en/about-claude/models/overview.md （20,341バイト・**変化なし**）
- モデル引退予定 — https://platform.claude.com/docs/en/about-claude/model-deprecations.md （14,471バイト・**変化なし**）
- 価格 — https://platform.claude.com/docs/en/about-claude/pricing.md （42,005バイト・**変化なし**）
- npm 公開版 — https://registry.npmjs.org/@anthropic-ai/claude-code/latest （2.1.350 → **2.1.352**）

**今日その場で確かめたこと**

- **8つのうち3つが、前日とファイルごとバイト単位で完全一致**（価格・モデル一覧・モデル引退予定）
- 両方のドキュメント索引の URL を並べて比較。**Claude Code は増減0、Platform は30ページ増・減0**
- **Platform リリースノートの差分に「### November 24, 2026」という節がまるごと追加されている**ことを確認（③(4)）
- 2.1.352 の中の「regression in 2.1.3xx」を数え、**349 が2件・348 が1件・333 が1件**であることを確認（VS Code 拡張の中にもう1件）
- 2.1.352 に `extraKnownMarketplaces` が**0件**、`Code Mode` が**0件**であることを確認。`safety check` は2件出てきますが、**どちらも別の変更**であることを確認
- 今日は新しいページの直接取得は行っていません（増えた30ページはすべて会社契約の管理者向けで、原さんの使い方に関わる範囲ではないため、索引の差分のみで扱いました）

**今日の検索（二次情報・未確認）**

- Cowork まわりを検索しましたが、**12月17日付の項目は見つかりませんでした**。
- 新しく出た情報が3つあります。**どれも一次情報では確認できていません。**
  - **2026年11月30日の項目として「新しい版のプロジェクトが Team と Enterprise でベータになった」「月次まとめが Claude Code のセッションと、クラウドの Claude Cowork のタスクを拾えるようになった」**という記述が出ました。
  - **Claude Desktop の変更履歴の最新の項目は v1.15962.0（2026年6月25日）**で、その中に「**Cowork のセッションを横の一覧・最近・Spaces の画面から削除できるようにした**」という Cowork の項目がありました。**12月の記述と日付が合いません。**
  - **Cowork が Web とモバイルに来たことについて、support の記録には「2026年7月7日の項目」と「2026年8月25日の項目」の両方がある**という記述が出ました。**検索結果自身が「出典どうしで日付の付け方が食い違っているようだ」と書いています。**

参考にした検索結果のページ: [Cowork の変更履歴](https://claude.com/docs/cowork/changelog)、[Claude Desktop の変更履歴](https://claude.com/docs/cowork/claude-desktop-changelog)、[Claude リリースノート（support.claude.com）](https://support.claude.com/en/articles/12138966-release-notes)、[記憶の管理](https://support.claude.com/en/articles/12138966-managing-memory)（いずれもこの環境からは開けず、検索結果の要約だけを見ています）

**未確認のまま持ち越しているもの（出典つき）**

| 項目 | 出典 | なぜ未確認か |
|---|---|---|
| **12月17日に Claude Desktop が4つの設定を受け付けなくなったのか** | CHANGELOG 2.1.340 | **期限日を過ぎても、実施・延期のどちらの記述も出ていない。残り3つの設定名も不明** |
| **2.1.350 と 2.1.351 の中身** | **CHANGELOG（12月17日・今日）** | どちらも「不具合の修正と信頼性の改善」としか書かれていない |
| **11月24日の節が、なぜ今日になって現れたのか** | **今日の差分** | 理由は書かれていない |
| **増えた30ページのうち、EFS の20ページ以外の10ページの中身** | **新ページ（今日追加）** | まだ読んでいません |
| **原さんのコネクタで、引数単位の許可ルールが書けるか** | **CHANGELOG 2.1.352（今日）** | 原さんの設定も、各道具の引数の名前も見ていない |
| これまでウェブ検索をまとめていたモデルは何か | CHANGELOG 2.1.349 | 既定が何かは書かれていない |
| MCP トンネルの3つめの部品 | 新ページ（12月17日） | 概要の続きを読んでいません |
| `MEMORY.md` に書いた決めごとが、どの程度守られるのか | CHANGELOG 2.1.348 | 「厳密に従うべき指示としては渡さない」としか書かれていない |
| Claude がパスワードを記憶する仕組みの詳細 | CHANGELOG 2.1.348 | 「消えてしまう不具合を直した」としか書かれていない |
| Cyber Verification Program の中身 | 新ページ（12月16日） | まだ読んでいません |
| 使用量と費用のプロジェクト/札別の集計の決まりと上限 | 新ページ3つ（12月16日）＋1ページ（今日） | まだ読んでいません |
| Claude Desktop の Cowork 関連の修正の日付 | 12月16日・18日の検索 | **出典どうしで日付が食い違っている** |
| Cowork が Web とモバイルに来た日（7月7日か8月25日か） | 12月16日・17日・18日の検索 | **出典どうしで日付が食い違っている** |
| 「新しい版のプロジェクトが Team と Enterprise でベータ」（11月30日） | **今日の検索1件** | 一次情報が読めない |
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
| 「Security posture」が「Security center」に改名された理由 | 12月9日の節の書き換え（12月11日に発見） | 書き換えの説明がない |
| auto モードの「組み込みの安全確認」が終わる日付 | CHANGELOG 2.1.339 | 2.1.352 にも日付が書かれていない |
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
