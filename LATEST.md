<!-- このファイルは scripts/finalize.sh が自動生成します。直接編集しないでください。 -->
<!-- 編集する場合は digests/2026-12-11.md を直してから finalize.sh を再実行してください。 -->

# Claude まわりの今日の更新（2026-12-11 JST）

## ① 今日の要点

- **昨日に続いて大きい日です。** Claude Code は **2.1.341 から一気に 2.1.345** へ。**105件**（うち修正39件）。2.1.342・343・344 は**存在しません**（全文検索で0件）。
- **npm で公開されている版が 2.1.337 → 2.1.341 に動きました。** 4日間止まっていたものが進み、「出たのに npm に無い版」は 2.1.345 の1件だけになりました。
- **定期タスクの大きな不具合が直っています。** 「定期タスクの中のサブエージェント（下請けの Claude）が、タスク全体を受け取って**全部自分でやってしまう**」というものです。原さんは定期実行が中心なので、ここが今日いちばん関わります。
- **auto モードに破壊的な変更が2つ**あります。スキル・コマンド・エージェントの hook（自動処理）からの承認を**無視する**ようになり、サンドボックス内の Bash コマンドも**他と同じように検査される**ようになりました。
- **価格表の金額は1円も変わっていません**（出現回数まで完全一致）。ただし**「モデルの選び方」の助言が書き換わりました**（③(1)）。
- モデル引退予定表は**ファイルごとバイト単位で前日と完全一致**。今日変わらなかったのはこれ1つだけです。
- **訂正があります。** これまで「Claude Code ドキュメント 205ページ（索引の全リンク216）」と書いてきましたが、**数え方が間違っていました**。正しくは前日が **220ページ（全リンク231）**、今日が **223ページ（全リンク234）**です（⑤に経緯）。

---

## ② ⚠️ 今の使い方が変わるもの

### 1. 定期タスクの中のサブエージェントが「全部やってしまう」不具合が直りました

> Fixed subagents in a scheduled task getting the whole task and sometimes doing all of it (anthropics/claude-code#115578)（CHANGELOG 2.1.345）
> [Claude Code on the web] Improved one-time, Run now and API-triggered scheduled task runs: most that hit a temporary problem while starting are now retried instead of failing（CHANGELOG 2.1.345）

- **サブエージェント**＝Claude が作業の一部を任せるために呼ぶ、下請けの Claude です。
- 定期タスクの中でサブエージェントを呼ぶと、**そのサブエージェントが「タスク全体の指示」を受け取ってしまい、ときには全部を自分でやってしまう**ことがありました。これが直りました。
- GitHub の不具合報告番号（#115578）が付いています。**誰かが実際に困って報告した不具合**です。
- もう1つ、**1回だけの実行・「Run now」・API から起動した定期タスク**が、起動時の一時的な問題で失敗していたのが、**やり直すようになりました**。
- つまり「同じ作業が二重にされていた」「起動に失敗して何も来なかった」が、両方とも減る方向の変更です。

### 2. auto モードに破壊的な変更が2つあります

> Changed auto mode to ignore approvals from hooks of skills, commands and agents; hooks in your settings and plugins can still approve（CHANGELOG 2.1.345）
> Changed auto mode to check sandboxed Bash commands like any other: `sandbox.autoAllowBashIfSandboxed` no longer approves them, and an ask rule on all of `Bash` asks for them too（CHANGELOG 2.1.345）

原さんの環境は auto モードなので、ここは直接関わります。

- **1つめ**: **スキル・コマンド・エージェントに付けた hook（自動処理）が「これは許可」と言っても、auto モードはそれを無視する**ようになりました。設定ファイルとプラグインに書いた hook からの承認は、これまで通り効きます。
  - つまり「スキルの中に hook を書いて自動で通す」やり方は、今日から通らなくなります。
- **2つめ**: **サンドボックス（囲いの中）で動く Bash コマンドも、他と同じように検査される**ようになりました。`sandbox.autoAllowBashIfSandboxed`（囲いの中なら自動で許可する設定）はもう効きません。`Bash` 全体に「毎回聞く」ルールを置いていれば、囲いの中のコマンドにも聞かれます。
- 関連して、**auto モードが普通の作業を誤ってブロックしていた不具合**も直りました（Claude Code 自身がオフにしたツールの迂回だと誤判定していたもの。Windows の PowerShell が例に出ています）。

### 3. Claude が質問したあと、同じ返答で予定していた他の操作が走らなくなりました

> Changed what happens after Claude asks you a question: other actions that it had planned in the same reply no longer run, and Claude decides again with your answer（CHANGELOG 2.1.345）

- これまでは、Claude が「どうしますか?」と聞いた返答の中に**他の操作も一緒に入っていると、その操作は答える前に走っていました**。
- 今日から、**質問したらそこで止まり、答えを受けてから改めて考え直す**ようになりました。
- 「聞いてきたのに、もう次に進んでいた」という挙動が無くなります。**確認の意味が強くなる方向の変更です。**

### 4. 記憶（auto memory）の扱いが2つ変わりました

> Changed auto memory: Claude can again act on a go-ahead that you asked it to remember, such as "always push after you commit", without asking each time（CHANGELOG 2.1.345）
> Fixed Claude still saving memories in an open conversation after you turn auto-memory off（CHANGELOG 2.1.345）

- **auto memory**＝Claude が会話から覚えておくべきことを自分で記憶する仕組みです。
- 1つめ: 「**コミットしたら必ず push して**」のように**こちらが覚えておくよう頼んだ許可**に、Claude が**毎回聞かずに従えるようになりました**（「again（再び）」と書かれているので、一度できなくなっていたものが戻った形です）。
- 2つめ: **auto memory をオフにしても、開いている会話では記憶を保存し続けていた**不具合が直りました。オフにした時点で止まります。

### 5. MCP が大きいときに会話が固まる不具合が直りました

> Fixed conversations staying stuck on "Prompt is too long" when your MCP tools are too large for one request (anthropics/claude-code#102389)（CHANGELOG 2.1.345）
> Fixed MCP servers being skipped for up to 15 minutes after you correct their settings, and long calls to local MCP servers timing out when your computer wakes from sleep（CHANGELOG 2.1.345）

- **MCP サーバー**＝Claude に外の道具をつなぐ仕組みです。原さんの Square・Gmail・Google ドライブ・Google カレンダーもこれです。
- **つないだ道具の定義が大きすぎて1回のリクエストに入らないとき、「Prompt is too long（指示が長すぎます）」のまま会話が固まる**不具合が直りました。これも GitHub の報告番号付き（#102389）です。
- **原さんはコネクタを4つつないでいるので、該当する可能性があります。** これまで長い会話で「指示が長すぎます」で止まったことがあれば、原因の候補です。
- もう1つ、**設定を直した後も最大15分間 MCP サーバーが飛ばされる**不具合と、**パソコンがスリープから復帰したあとローカルの MCP サーバーへの長い呼び出しが時間切れになる**不具合も直りました。

### 6. 作ったばかりのスキルが「Unknown skill」になる不具合が直りました

> Fixed "Unknown skill" errors when Claude calls a skill it just saved with Write or Edit in an existing skills folder（CHANGELOG 2.1.345）

- 既にあるスキルのフォルダに、**Claude がその場で保存したスキルをすぐ呼ぶと「Unknown skill（知らないスキルです）」になる**不具合が直りました。
- 原さんはスキルを多数お持ちで、新しく作ることもあるので、**スキルを作ってすぐ試す流れが通るようになります。**

### 7. `npm install` で6月の版が入る不具合が直りました（Node.js 18 と 20）

> Fixed `npm install` on Node.js 18 and 20 installing 2.1.197, a version from June: unless you pin a version, you now get the current one（CHANGELOG 2.1.345）

- **Node.js**＝Claude Code を動かすための土台のソフトです。その 18 と 20 という版を使っている場合、`npm install` すると **2.1.197（6月の版）が入っていました**。
- 今日から、版を指定していなければ**現在の版が入る**ようになりました。
- これとは別に、**npm で公開されている版そのものが 2.1.337 から 2.1.341 に進みました**（4日間止まっていました）。

### 8. `/release-notes` が `/changelog` に変わり、fast mode に通知が付きました

> Changed `/release-notes` to `/changelog`, which shows what's new since your last update and can be searched; the old name still works（CHANGELOG 2.1.345）
> Added a notice for subscribers that fast mode draws from usage credits: at startup when it's on, and in `/fast`（CHANGELOG 2.1.345）

- `/release-notes` が **`/changelog`** に改名されました。**前回の更新以降の新しい内容だけを表示でき、検索もできる**ようになりました。**古い名前も引き続き使えます。**
- **fast mode（速く答えるモード）が利用クレジットを消費する**ことの通知が付きました。オンのときは起動時に、あと `/fast` の中に出ます。
- 原さんが fast mode を使っているかは私には分かりませんが、**「速いけどクレジットを使う」という点が明示されるようになった**という変更です。

### 期限の数え直し（JST 2026-12-11 基準）

| 期限 | 何が起きるか | 残り | 出典の強さ |
|---|---|---|---|
| **2026-12-14** | **単体版 Claude Design（claude.ai/design）の終了。** チャットとコメントは移らない可能性 | **3日** | **日付は一次情報（CHANGELOG 2.1.302）。移行の中身は未確認** |
| **2026-12-17** | **Claude Desktop が4つの設定を受け付けなくなる**（名前が出たのは `chatTabEnabled`） | **6日** | 一次情報（CHANGELOG 2.1.340） |
| 2027-01-22 | Opus 4.5 の API 引退 | **42日** | 一次情報 |

---

## ③ 今日の変更（説明つき）

### (1) 価格ページの「モデルの選び方」の助言が、まるごと書き換わりました

金額は1円も動いていませんが、**選び方の考え方が変わりました**。

変更前:
> 1. **用途に合ったモデルを使う:** 単純な作業には Haiku、たいていの本番用途には Sonnet、いちばん複雑な推論には Opus を選ぶ。

変更後:
> 1. **用途に合ったモデルを使う:** **たいていの用途は Claude Opus 5.5 から始める。** そのうえで、低い [effort] の段階、Claude Sonnet 5.5、Claude Haiku 5.5 を試し、**作業1件を終えるまでの費用で比べる。**

- **effort**＝Claude がどれだけ時間をかけて考えるかの段階です。原さんの環境は **high** です。
- 考え方が「**作業の難しさで安いモデルを選ぶ**」から「**まず一番強いモデルから始めて、1件終えるまでの費用で比べる**」に変わりました。
- 理由はページに書かれていませんが、「**トークン単価ではなく、作業1件あたりの費用で比べなさい**」という言い方になっています。強いモデルは単価が高くても、やり直しが少なければ安く済むことがある、という発想です。
- 原さんは Opus 5（Opus 5.5 ではなく 5）を effort high で使っています。**この助言は「まず Opus 5.5 から」と言っているので、原さんの現在の設定とは一致しません。** ただしこれは API を使う人向けの費用の話で、月額の契約で使う分には請求が変わるものではありません。

### (2) 「暗号解析」と判定されたメッセージで、モデルが自動で切り替わるようになりました

> Added automatic model switching for messages that safeguards flag as cryptanalysis: Fable 5.2 switches to Fable 5.1, and Opus 5.5 to Opus 5（CHANGELOG 2.1.345）

- **暗号解析（cryptanalysis）**＝暗号を解こうとする作業のことです。
- 安全装置がメッセージを「これは暗号解析だ」と判定すると、**使うモデルが自動で1つ前の版に切り替わる**ようになりました。**Fable 5.2 → Fable 5.1**、**Opus 5.5 → Opus 5** です。
- 原さんは **Opus 5** なので、切り替え先の側にいます。**Opus 5 からさらに切り替わるとは書かれていません。**
- 関連して、Remote Control の修正に「**安全装置が会話を別のモデルに切り替えたとき、スマホと Web でそれが知らされない**不具合を修正」というものがあります（④35番）。つまり**この切り替えは画面に出る**仕組みになっています。
- 原さんのふだんの作業（発注・売上・請求書・Instagram）が暗号解析と判定されることは考えにくいですが、**モデルが勝手に変わる仕組みが入った**という点を書いておきます。

### (3) Claude Tag（Slack の Claude）が正式版になりました

> [Claude Tag] Changed Claude Tag in Slack from beta to generally available on Team and Enterprise plans（CHANGELOG 2.1.345）

- **Claude Tag**＝Slack の中で Claude を呼び出して使う仕組みです。
- ベータが終わって**正式版**になりました。対象は **Team と Enterprise の契約**です。
- 原さんは Slack を主に使っていないはずなので、関わらない可能性が高いです（LINE WORKS をお使いです）。

### (4) 「プロジェクトタグ」を Admin API から管理できるようになりました（ベータ）

> You can now use the Admin API to manage the project tags that classify your Claude Enterprise organization's usage and cost. List your tag keys, add values to a tag key's list, and set the tags on claude.ai projects from your own systems.（Platform リリースノート 2026年12月10日）

- **プロジェクトタグ**＝「この利用量と費用はどの案件のものか」を分類するための札です。
- これまで画面でしか触れなかったものが、**自分のシステムから一覧を取り、値を追加し、claude.ai のプロジェクトに札を付けられる**ようになりました。ベータです。
- ドキュメントが4ページまとめて増えています（④80番）。「プロジェクトの ID」「決まりと上限」「困ったとき」という構成です。
- Claude Enterprise の契約向けで、費用を案件ごとに分けて集計したい会社の話です。

### (5) Message Batch の処理に、記録（OpenTelemetry）の印が出るようになりました

> The API emits `anthropic.messages.create` spans for the requests in a Message Batch when it processes them. A large batch can send many spans. With Full content, these spans include the requests' prompts and replies.（Platform リリースノート 2026年12月10日）

- **Message Batch**＝たくさんのリクエストをまとめて投げて、あとで結果を受け取る仕組みです（1件ずつ投げるより安く済みます）。
- **OpenTelemetry**＝プログラムの動きを記録して外の監視ツールに送るための共通規格です。**span（スパン）**はその1件ごとの記録です。
- まとめて投げたリクエストも、処理されたときに**1件ずつ記録が出る**ようになりました。
- **注意として2つ書かれています。** 大きなまとめだと**記録が大量に出ます**。そして「Full content（全文）」の設定にしていると、**その記録に指示文と返答がそのまま入ります**。
- 止めたいときは、まとめを作るリクエストに `traceparent` ヘッダーを付け、sampled のフラグをオフにします。

### (6) 12月9日のリリースノートが、あとから書き換えられていました

今日の差分で分かったことです。昨日お伝えした12月9日の内容が、**公開後に編集されていました。**

- 昨日「**Security posture**（セキュリティの状態）が Claude Enterprise 向けにベータを終了」とお伝えしました。**同じ行が今日「Security center（セキュリティセンター）」に書き換わっています。** リンク先のページ名は `compliance-security-posture` のままです。**機能の呼び名が変わった、ということだと思われますが、変更の理由は書かれていません。**
- さらに、12月9日の節に**新しい項目が1つ追加されていました**。

> API keys from the Claude Console, including Admin API keys, can now only view and test telemetry destinations. To add, change, disable, or delete one, use the Console, sign in to the `ant` CLI as an admin, or use a service account's `org:admin` token. With a sign-in or a token, leave `ANTHROPIC_API_KEY` unset.

- **telemetry destination（記録の送り先）**＝動作の記録をどこに送るかの設定です。
- Console の API キー（管理用のキーを含む）は、今日から**送り先を「見る」「テストする」しかできません**。追加・変更・無効化・削除は、画面か、管理者として `ant` というコマンドにサインインするか、サービスアカウントの `org:admin` トークンを使います。
- サインインかトークンを使うときは、`ANTHROPIC_API_KEY` を**設定しないまま**にする、という注意も付いています。
- **つまり「昨日お伝えした内容が、翌日には少し違っていた」ということです。** リリースノートは後から直されることがあるので、1日分の差分だけを見ている私の読み方では、こういう後出しの編集は翌日に初めて見えます。

---

## ④ 一行で流すもの（全81件）

### Claude Code 2.1.345 — 設定・管理設定（6件）

1. `permissions.webFetchAllowRulesSkipAsk` を会社の設定に追加。許可したサイトは、他を全部「毎回聞く」にしていても聞かずに取得する
2. 会社の設定に `sandbox.allowManagedExcludedCommandsOnly` を追加。これを入れると、サンドボックス（囲い）から外せるコマンドを決められるのは管理者だけになる
3. ツール・許可・Stop の hook が受け取る情報に `model`（モデル名）と `context_window.context_window_size`（扱える文章量）を追加
4. OpenTelemetry（動作記録の規格）に追加: `canonical_model`（どの提供元でも同じ呼び方になるモデル名）、リクエストごとの費用と扱える文章量、プラグインが読み込めなかったときの記録
5. （互換性のない変更。2.1.283 以降）会社の設定の `sandbox` に不正な値が入っている場合、無視されるのをやめた。コマンドが制限されたり起動が止まることがある。`claude doctor` でそういう値の多くが一覧できる
6. Workforce Identity の管理者向け: 利用者が更新する前に、`/gateway-sign-in/callback` で終わる転送先アドレスを自社の認証サービスに登録すること。しないとサインインできない

### Claude Code 2.1.345 — サインイン・モデル選択（6件）

7. `/login` に Workforce Identity（Vertex AI）と Microsoft Entra ID（Foundry）のサインインを追加。Anthropic の管理コンソールで管理されている組織向けで、gcloud や az の代わりになる
8. Bedrock と Vertex で、地域の設定がモデルに合わないとき、またモデルの設定の一部だけに `[1m]`（長い文章量の指定）が付いているときに警告を出すようになった
9. Bedrock・Vertex・Foundry で `/model` が、アカウントで使えないモデルのまま進めてしまう不具合と、今使っているモデルの他の版を隠してしまう不具合を修正
10. Enterprise の利用者がモデルを保存していて、管理者が既定を決めていた場合、`/model` が間違った既定のモデルを表示し実行する不具合を修正
11. `ANTHROPIC_BASE_URL` の gateway 越しで会話を再開すると別のモデル ID に切り替わり、次のメッセージが失敗することがある不具合を修正
12. Bedrock と Vertex の `/model` が、`ANTHROPIC_DEFAULT_OPUS_MODEL` などの設定で固定した版より古い版も一覧に出すようになった。自分で一覧を決めたいときは `modelPicker` を使う

### Claude Code 2.1.345 — プラグイン・マーケットプレイス（3件）

13. マーケットプレイス（配布元）が読めないときに、名前を変えたプラグインが消えてしまう不具合と、配布元の更新で壊れた `marketplace.json` が来ると読み込まれなくなる不具合を修正
14. Claude Code を一度も開いたことがないパソコンで、`claude plugin install` が公式プラグインに失敗する不具合を修正
15. Bitbucket のプラグイン配布元が、Bitbucket の移転（bitbucket.org → ssh.bitbucket.org）のあと SSH で失敗する不具合を修正

### Claude Code 2.1.345 — hooks・ルール（3件）

16. 裏で動く hook が黙って失敗していた不具合を修正。失敗が見えるようになり、`async` の hook が終了コード2で終わったときはそのメッセージが Claude に渡るようになった
17. プロジェクトの設定に書いた hook が `/cd`（作業場所の移動）のあと間違った `$CLAUDE_PROJECT_DIR` を受け取る不具合と、`SessionStart` hook が作った CLAUDE.md が読まれない不具合を修正
18. `~/.claude/rules` フォルダの中に Claude Code が読めないリンクがあると、そこのルールが全部無視される不具合を修正

### Claude Code 2.1.345 — サブエージェント・裏実行・ワークフロー（9件）

19. 失敗した・止めたワークフローを再開する方法を追加。`/workflows` で `p` を押す。終わっていたエージェントは走り直さない
20. worktree（作業用の複製）のセッションとサブエージェントが、ループや `source` などの普通の Bash コマンドを断ってしまう不具合を修正
21. `git status` が遅いリポジトリで、並行して動くサブエージェントの Bash コマンドが数分待たされることがある不具合を修正
22. サブエージェントの worktree が、裏の作業が終わっても鍵が掛かったまま残る不具合と、サブエージェントが終わる瞬間にメッセージが来ると消されてしまう不具合を修正
23. 巻き戻し・やり直し・メッセージの編集のあと、すでに終わっている裏のエージェントを Claude が待ち続ける不具合を修正
24. 「Send now」ボタンで裏に回したコマンドを、Stop と Esc で終われない不具合を修正
25. `claude agents` の中で `/stop` と打つと新しいセッションが始まってしまう不具合を修正。「止めたいセッションを開いてそこで `/stop` を実行してください」と言うようになった
26. 長時間動いていた裏セッションが、再起動の後の最初のやりとりで止まってしまう不具合を修正
27. Windows: パソコンがスリープから復帰すると、サブエージェントとワークフローが失敗する不具合を修正

### Claude Code 2.1.345 — 会話・画像・メモリ使用量（3件）

28. Claude の編集が断られたあと、巻き戻し（rewind）が**自分でそのファイルに加えた変更を上書きしてしまう**不具合を修正
29. API が画像や文書を1つ断ったとき、**通知なしにそれが会話から消えていた**不具合を修正
30. Claude がとても大きなファイルを編集するセッションで、指示ごとにメモリ使用量が高くなる不具合を修正

### Claude Code 2.1.345 — 表示・入力・画面読み上げ（7件）

31. 全画面モードで、ドラッグせずに Shift+クリックで文字を選べるようになった。始点をクリックして終点を Shift+クリックする（Shift+クリックを Claude Code に渡すターミナルで動く）
32. 小さい・細いウィンドウで、質問や `/model` の選択中の項目、MCP ツールの確認の「don't ask again」、`/config` の長い設定名が隠れてしまう不具合を修正
33. 全画面モードで選択しながらスクロールすると、コピーした文字が重複する・順番が入れ替わる不具合を修正
34. 起動が速くなった。入力欄が最大2秒早く出る
35. 画面読み上げモードの改善: MCP の質問とフォーム、タブ、`/diff` が選択中のものを読み上げるようになり、入力欄では Ctrl+C で文字が消えるようになった
36. 画面読み上げモードの改善: 上下キーで `/` と `@` の候補を移動でき、Enter は矢印で選んだかコマンド名を全部打った場合だけ実行する
37. 自動で付くセッションの題名が、**その作業の目的を表す**ようになった

### Claude Code 2.1.345 — サンドボックス・コンピュータ操作・権限（7件）

38. 自分のホームフォルダで Claude Code を起動したとき、macOS が理由のはっきりしないフォルダ権限の確認を出す不具合を修正
39. Linux で、書き込めないフォルダが読めないフォルダの中にあると、サンドボックスのコマンドが起動しないことがある不具合を修正（anthropics/claude-code#111621）
40. Linux で `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` を使うと Bash が `~/.profile` を読み込まなくなる不具合を修正
41. サンドボックスが `@anthropic-ai/sandbox-runtime` を PATH（コマンドを探す場所）から探すようになった。Java の道具がネットワークを失ったら `--prefix ~/.npm-global` を付けて入れ直す
42. macOS のコンピュータ操作: 新しい指示を打つと、**直近24時間に許可したアプリを Claude がまた使える**ようになった
43. Claude Desktop の管理者向け: `allowedWorkspaceFolders` だけでサンドボックスを有効にしている場合、Code タブのサンドボックスのコマンドが**また保存済みの SSH とクラウドのログインを読める**ようになった
44. Windows: `claude purge`（データの消去）が、`~/.claude` がネットワーク共有へのリンクになっているなどの一部の環境では、データを残したまま終了コード1で終わるようになった。手で消すものが出力に並ぶ

### Claude Code 2.1.345 — その他の修正（7件）

45. macOS と Linux で、Claude Code がローカルの MCP サーバーを止めるとき、関係ない別のプログラムが終了させられてしまうことがある不具合を修正
46. ブランチやコミットがチェックアウトされていないとき、`/code-review` が読み取りごとに許可を求める不具合を修正
47. `~/.claude/projects` やその中のプロジェクトのフォルダがリンク（symlink）のとき、`claude purge` がデータを残したまま成功と報告する不具合を修正。終了コード1で終わり、手で消すものを一覧するようになった
48. `/voice on` が「知らないモードです」と断られる不具合を修正（anthropics/claude-code#113361）
49. `modelPicker` 設定の `opusplan` の行が `/model` に出ない不具合を修正（anthropics/claude-code#89690）
50. OpenTelemetry の稼働時間が、返答中にパソコンがスリープしていた時間も数えてしまう不具合を修正（anthropics/claude-code#109242）
51. Windows: 日本語・中国語・韓国語のコマンド出力が文字化けする不具合と、PowerShell でのダウンロードと zip のコマンドが遅い不具合を修正

### Claude Code 2.1.345 — その他の変更（4件）

52. `ANTHROPIC_BASE_URL` のプロキシ越しの費用の改善: サブエージェントの状態表示が使うトークンが大幅に減った
53. plan モードの変更: Explore エージェントと Plan エージェントを使うかを **Claude が自分で決める**ようになり、plan モードを勧めるのは**進め方がはっきりしないときだけ**になった
54. `claude login` と `claude logout` が、セッションを始める代わりに `claude auth login` / `claude auth logout` を案内するようになった
55. macOS の管理用プロファイル: `Settings` の下に書いた `cleanupPeriodDays` と `desktopSessionCleanupPeriodDays` は**また無視される**ようになった（2.1.341 より前と同じ）。`Settings` の外に書くこと

### Claude Code 2.1.345 — クラウドセッション・Remote Control（10件）

56. クラウドと Remote Control のセッションが、許可の確認で永久に待ってしまう／モデルの切り替えを無視する／自分で選んだ許可モードを置き換えてしまう不具合を修正
57. Remote Control: 時計が進んでいるパソコンで、1回リクエストが断られるとセッションが終わってしまう不具合と、`claude remote-control` が画面制御用の記号をログファイルに書き込む不具合を修正
58. Remote Control: ターミナルや VS Code を閉じている間に名前を変えても、セッションが古い名前のままになる不具合を修正
59. 動いているサブエージェントのパネルに**メッセージ入力欄**を追加（ほとんどの新しいクラウドセッションと Remote Control セッション。Remote Control は Claude Code v2.1.339 以降が必要）
60. 自前サーバーの環境で、失敗した実行役を避けて待たされているセッションのために、管理者向けの「Retry on any runner（どの実行役でもやり直す）」を追加
61. クラウドセッションで「Add repository（リポジトリを追加）」が、Claude が作業中だと横のパネルに何も出さない不具合を修正。選んだリポジトリがすぐ出るようになった
62. `/autocompact`（会話のまとめ直しの大きさ）の改善: 設定した大きさが、同じモデルでの以降のクラウドセッションにも引き継がれるようになった（ターミナルと VS Code では v2.1.340 以降が必要）
63. クラウドセッションで Claude が目的のリポジトリにアクセスできないときのカードの改善: **どのリポジトリか名前が出る**ようになり、「See how to fix」で GitHub の権限の確認が開くようになった
64. GitHub のメールアドレスが未確認でリポジトリやブランチが読めないときのメッセージの改善: GitHub のメール設定へのリンクが付いた
65. [Remote Control] claude.ai/code のモデルのメニューに **Fast mode の切り替え**を追加（fast mode が使えるセッションに表示。Claude Code v2.1.340 以降が必要）

### Claude Code 2.1.345 — セルフホスト実行役（14件）

66. セッションの起動の各段階にかかった時間の記録と計測値を追加。`PreToolUse` hook が失敗して検査されなかったツール呼び出しについても追加
67. Anthropic がセッションのための実行役の起動をあきらめたときと、`--exec-path` が実行できないファイルを指しているときの警告を追加
68. `--push-outcome-on-release` を付けたセッションが、push が遅いとコミットを失う不具合を修正
69. 扱えない出力で実行役が終了してしまう不具合と、使える一時フォルダが無いのにセッションを受け取ってしまう不具合を修正。作業指示を持っているものは登録を試み続けるようになった
70. （互換性のない変更）Claude Code が git に渡すものを変更。git の代わりに自作の `git` スクリプトを置いていて、知らないものを弾く作りなら、セッションとプラグインの導入が失敗することがある
71. （互換性のない変更）macOS と Linux で、実行役の `--base-dir` を編集できる人の条件を変更。他のサンドボックスのセッションはその中で始める必要があるか、利用者か会社の設定で許可する必要がある
72. （互換性のない変更）`--hooks-dir` を付けた実行役: そのフォルダが60秒ハングするかエラーを返すと、実行役やセッションが起動に失敗することがあるようになった
73. （互換性のない変更。2.1.283 で）ラッパーの `--system-prompt` と `--append-system-prompt` の文章が、サーバーの指示文に**足される**形に変わった。置き換えたいときはフラグの `-file` 形式を使う
74. （互換性のない変更。2.1.283 以降）TLS を検査するプロキシの後ろで Anthropic 管理の git を使う場合、`GIT_SSL_CAINFO` にその CA ファイルを設定する。`GIT_SSL_NO_VERIFY` では足りなくなった可能性がある
75. `--push-outcome-on-release` の変更: push が遅いと最大15分セッションを抱え込むことがある。実行役を止めるには110秒以上の余裕を与えること
76. 必要なときだけ立てる実行役の変更: 登録を試み続け、その間 `/healthz` は答えない。生存確認には2分以上の余裕を与えること
77. ホスト側の `settings.json` に書いた裏で動く hook は、プロジェクト側に同じものが書かれていても実行されるようになった。**どちらか一方に書かないと二重に走ることがある**
78. 監視の条件に使っているかもしれないログの文言の変更: 実行役が終了したときは `account workload drained`、ほかに `RefreshToken call:` と `IssueSessionToken call:` を探すこと
79. 保存したディスクを使い回して `--push-outcome-on-release` でセッションを再開する場合の変更: **古いファイルの写しが、他の人の作業を打ち消すことがある**。セッションごとに新しいディスクを使うこと

### 増えたドキュメント（7ページ・減ったページは0）

80. **Platform 4ページ** — `manage-claude/project-tags`（③(4) の説明）/ `project-tags/project-ids`（プロジェクトの ID）/ `project-tags/rules-and-limits`（決まりと上限）/ `project-tags/troubleshooting`（困ったとき）。**中身はまだ読んでいません**
81. **Claude Code 3ページ** — `vs-code-guide`（VS Code の使い方）/ `vs-code-settings`（設定）/ `vs-code-troubleshooting`（困ったとき）。**原さんのプロフィールで「省いてよい」とされている IDE 拡張の範囲なので、中身は追っていません。** ページが増えたことだけ記録します

### 件数の内訳

2.1.345 は全105件。VS Code 拡張の10件を除いて**95件**です。そのうち**②と③で本文として説明したのが16件**（定期タスクのサブエージェント／定期タスクのやり直し／auto モードの変更2件＋修正1件／質問後の挙動／記憶2件／MCP 2件／スキル／npm の6月の版／`/changelog` 改名／fast mode の通知／暗号解析の自動切替／Claude Tag の正式版）で、**残り79件を上に全部書いています**。

**79 + 16 = 95。VS Code 拡張の10件以外は1件も落としていません。**

④ の81件の内訳は、この **79件** ＋ **増えたドキュメントのまとめ2件（7ページぶん）** です。Platform リリースノートの12月10日の2件は ③(4)(5)、12月9日の節の書き換え2か所は ③(6) で扱い、**④には残っていません**。

---

## ⑤ 📊 定点観測

| 項目 | 今日 | 前日 |
|---|---|---|
| Claude Code CHANGELOG の最新版 | **2.1.345**（341 から4つ飛び） | 2.1.341 |
| npm で公開されている版 | **2.1.341**（4日ぶりに動いた） | 2.1.337 |
| 実際に出たのに npm に無い版 | **2.1.345 の1件** | 3件 |
| 存在しないバージョン番号（累計） | 320・324・338・**342・343・344** | 320・324・338 |
| Platform ドキュメント（英語ページ） | **1,111** | 1,107 |
| Platform ドキュメント（索引の全リンク） | **1,117** | 1,113 |
| Claude Code ドキュメント（英語ページ） | **223** ※数え直し | **220** ※数え直し |
| Claude Code ドキュメント（索引の全リンク） | **234** ※数え直し | **231** ※数え直し |
| 価格表 | **金額は変化なし**（出現回数も完全一致）。助言1項目が書き換え、リンク7か所が変更 | — |
| モデル引退予定表 | **変化なし**（ファイルごとバイト単位で前日と同じ） | — |
| モデル一覧 | リンク4か所が変更。モデルの行の中身は変化なし | — |

### 訂正：Claude Code ドキュメントのページ数

**これまで「205ページ（索引の全リンク216）」と書いてきましたが、間違っていました。**

- 今日、索引ファイルが久しぶりに変わったので数え直したところ、**前日の時点で 220ページ（全リンク231）**でした。
- 数え方は「索引ファイルの中の `- [名前](URL)` という行を数える」です。**全リンク234 = 英語ページ223 + 言語別索引ファイル11**で、内訳の形（英語ページ＋11）はこれまで書いていた通りです。**数字だけが15ずつ少なくなっていました。**
- 原因は、以前に使った数え方が一部の行を取りこぼしていたことです。ファイルが何週間もバイト単位で同じだったため、**間違った数字がそのまま据え置きで繰り返されていました**。今日から上の数え方に揃えます。

### 日付が決まっていないもの

- **auto モードの「組み込みの安全確認」の終了** → 2.1.339 から警告が出ていますが、**2.1.345 にも日付は書かれていません**（「safety check」を全文検索して2.1.345 内に0件）。なお今日、auto モードには別の変更が2つ入りました（②の2）
- Sonnet 4.5 の Amazon Bedrock 上での停止日 → **未発表**
- 会社配布プラグインの自動更新が既定になる「2026-11-30 以降のリリース」→ **2.1.345 でも切り替わっていません**（`extraKnownMarketplaces` が 2.1.345 の中に0件）
- Claude Haiku 4.5 は「2026-10-15 より早くは引退しない」日を過ぎて **57日**。引退予定表では今日も **Active**
- Ultra プランの**開始日**は今日も記録されず **47日**

### 数日で向きが変わった変更（累計。今日2件追加）

1. セルフホスト実行役の終了コード 1 → 0（321/322）→ 1（323）
2. セッション間メッセージ上限 10 → 20（11/10）→ 100,000（11/13）
3. `max_tokens` の自動やり直し 追加（326）→ 削除（329）→ 復活（330）
4. Code Mode の「Agent stalled」: 332 で修正 → 333 で再発 → 334 で再修正
5. セッションが無言で答えなくなる不具合: 335 で発生 → 336 で修正
6. `--allowedTools` / `--tools` の一覧で起動が止まる不具合: 333 で発生 → 337 で修正
7. 利用上限時のクラウドセッションの繰り返し拒否要求: 337 で修正 → 339 で取り消し → 340 で「停止後の再開」を修正 → 341 でクラウドと Remote Control でも修正
8. プラグインが更新で切れる不具合: 339 で発生 → 340 で修正
9. Vertex のリクエストが断られる不具合: 340 で発生 → 341 で修正
10. **macOS の管理用プロファイルの `cleanupPeriodDays`: 341 で `Settings` の下でも効くようにした → 345 で「また無視する」に戻した**（今日追加。④55番）
11. **Claude Desktop のサンドボックスと保存済みログイン: 341 で読めなくした → 345 で `allowedWorkspaceFolders` だけで有効にしている場合は「また読める」に戻した**（今日追加。④43番）

### Code Mode 関連の累計修正件数

**91件（2日連続で同じ）。2.1.345 に Code Mode の項目は0件**でした。

### 今日の不具合報告番号付きの修正（6件）

GitHub の報告番号が付いた修正が今日は6件ありました。**誰かが実際に困って報告したもの**です。

- #102389 MCP ツールが大きすぎて「Prompt is too long」で固まる（②の5）
- #115578 定期タスクのサブエージェントが全部やってしまう（②の1）
- #111621 Linux でサンドボックスのコマンドが起動しない（④39番）
- #113361 `/voice on` が断られる（④48番）
- #89690 `modelPicker` の `opusplan` が出ない（④49番）
- #109242 OpenTelemetry の稼働時間にスリープ中が入る（④50番）

---

## ⑥ 🔗 出典

**一次情報（今朝 8/8 すべて HTTP 200 で取得成功）**

- Claude Code CHANGELOG — https://code.claude.com/docs/en/changelog.md （1,612,582バイト・+14,854）
- Claude Code ドキュメント索引 — https://code.claude.com/docs/en/llms.txt （53,954バイト・+531）
- Platform リリースノート — https://platform.claude.com/docs/en/release-notes/api.md （167,861バイト・+1,389）
- Platform ドキュメント索引 — https://platform.claude.com/docs/en/llms.txt （127,484バイト・+538）
- モデル一覧 — https://platform.claude.com/docs/en/about-claude/models/overview.md （20,341バイト・−12）
- モデル引退予定 — https://platform.claude.com/docs/en/about-claude/model-deprecations.md （14,471バイト・変化なし）
- 価格 — https://platform.claude.com/docs/en/about-claude/pricing.md （42,005バイト・+224）
- npm 公開版 — https://registry.npmjs.org/@anthropic-ai/claude-code/latest （2.1.337 → **2.1.341**）

**今日その場で確かめたこと**

- **モデル引退予定だけが、前日とバイト単位で完全一致**（8つのうち7つが変わった日です）
- 価格は金額（`$` の付いた数字）の**出現回数まで前日と完全一致**。引退予定表は**全行が空白を除いて完全一致**
- モデル一覧と価格の変更のうち7か所は、**リンクの `support.claude.com/en/articles/...` から `/en` が取れただけ**のものでした（中身は同じ）。実質の変更は価格ページの助言1項目（③(1)）だけです
- CHANGELOG を全文検索し、**2.1.342・2.1.343・2.1.344 がいずれも0件**であることを確認
- 2.1.345 に `extraKnownMarketplaces` が**0件**、`Code Mode` が**0件**、`safety check` が**0件**であることを確認
- 両方のドキュメント索引の URL を並べて比較し、**Platform は4ページ増・Claude Code は3ページ増、減ったページはどちらも0**であることを確認

**今日の検索（二次情報・未確認）**

- Cowork まわりの12月の更新を検索しましたが、**今日も12月付の項目は見つかりませんでした**。
- 検索結果の中に「Anthropic は Cowork をたたんで Claude 本体に統合し、**Claude Docs** と **Claude Slides** をベータで出す」という報道がありました。**一次情報は読めていません。**
- **12月9日に対象の Team 組織で既定オンになるのは「月次まとめ（monthly recap）」**という記述が今日も出ました。**これで4回のうち3回が「月次まとめ」**（12月7日・12月10日・12月11日）で、12月9日の「Projects（ベータ）」が1回です。一次情報では確認できません。

参考にした検索結果のページ: [Claude Cowork and chat are now one Claude](https://claude.com/changelog?page=8)、[Cowork 製品ページ](https://claude.com/product/cowork)、[VentureBeat（Cowork を統合し Claude Docs と Claude Slides を出す）](https://venturebeat.com/ai/anthropic-is-killing-off-cowork-and-folding-it-into-claude-launching-claude-docs-and-claude-slides)、[記憶の管理](https://support.claude.com/en/articles/12138966-managing-memory)、[TechCrunch](https://www.techcrunch.com/2026/01/12/anthropics-new-cowork-tool-offers-claude-code-without-the-code/)、[Axios](https://axios.com/2026/01/12/ai-anthropic-claude-jobs)（いずれもこの環境からは開けず、検索結果の要約だけを見ています）

**未確認のまま持ち越しているもの（出典つき）**

| 項目 | 出典 | なぜ未確認か |
|---|---|---|
| **「Security posture」が「Security center」に改名された理由** | **12月9日の節の書き換え（今日発見）** | 書き換えの説明がない |
| **Claude Docs と Claude Slides のベータ** | **今日の検索結果1件** | 一次情報が読めない |
| auto モードの「組み込みの安全確認」が終わる日付 | CHANGELOG 2.1.339 | 2.1.345 にも日付が書かれていない |
| 原さんの環境が auto モードなのは設定か、12月10日に直った不具合によるものか | CHANGELOG 2.1.341 | 原さんの設定ファイルを見ていない |
| 12月17日に受け付けられなくなる残り3つの設定 | CHANGELOG 2.1.340 | 4つのうち `chatTabEnabled` しか名前が出ていない |
| `eligibility_lists`（対象者一覧）が何のための一覧か | 新ページ4つ（12月9日）＋説明ページ1つ（12月10日） | `check-eligibility` をまだ読んでいない |
| 過去に二重に数えられた利用量がどうなるのか | CHANGELOG 2.1.339 | 書かれていない |
| 12月9日に Team 契約で「月次まとめ」が既定オンになったか | 12月7日・10日・11日の検索（**4回中3回が「月次まとめ」**） | 一次情報に該当の記述が0件 |
| 単体版 Claude Design の移行の中身 | 第三者のブログ複数。告知ページは `claude.com` で読めない | 検索結果自身が「公式の移行ガイドを確認してください」と書いている |
| Claude Desktop のリリースチャンネルが出た日付 | 検索結果が11月17日と11月24日で食い違う | 日付が載るページが読めない |
| zstd のセキュリティ問題の中身 | CHANGELOG 2.1.325 | 記述が一行のみ。CVE 番号も詳細もない |
| 自前の環境の実行役が設定を Anthropic に通知する目的 | CHANGELOG 2.1.337 | 何のために送るのか書かれていない |
| Console の旧 URL がまだ生きているか | 12月4日の差分 | 確認していません |
| 「アカウントの作成日」を基準にする説明が外された理由 | 12月3日・4日の差分 | 理由が書かれていない |
| Claude Code の Slack のページが目次から外れた理由 | 12月3日の差分 | ページ自体は HTTP 200 で生きている |
| Fable 5.2 のリリースノートから段落が消えた理由 | 12月3日の差分 | 理由が書かれていない |
| Claude Sonnet 4 が Bedrock で止まったのか | 12月3日のラベル変更 | 告知文がない |
| Sonnet 4.5 が Amazon Bedrock で止まる日 | 引退予定表の注記 | 日付が書かれていない |
| Cowork と Chat の統合（2026-09-16 発表） | 複数の報道で経緯は一致 | 発表ページが読めない |
| 「Claude Design は4月に登場し、Docs と Slides の隣に並ぶ」 | 12月6日の検索結果1件 | 一次情報が読めない |
| チャットと Cowork で記憶が共通になった（2026-08-25） | 11月30日の検索結果1件 | 一次情報が読めない |

**読めなかったもの**

このクラウド環境からは `www.anthropic.com` / `www.claude.com` / `claude.com` / `support.claude.com` / `status.anthropic.com` が開けません。今日の差分に出てきた `support.claude.com/articles/14604842`（Cyber Verification Program の案内）も読めていません。

---

気になるものがあれば、そのまま聞いてください。

---

過去のダイジェスト一覧は [INDEX.md](INDEX.md) を参照してください。
