<!-- このファイルは scripts/finalize.sh が自動生成します。直接編集しないでください。 -->
<!-- 編集する場合は digests/2026-12-09.md を直してから finalize.sh を再実行してください。 -->

# Claude まわりの今日の更新（2026-12-09 JST）

## ① 今日の要点

- **Claude Code に 2.1.340 が出ました。75件**（うち修正38件）。VS Code 拡張の6件以外は全部下に書いています。
- **原さんの使い方に直接当たるものが3つ**あります。auto モードがブラウザ操作を止める方向に変わった／クラウドの定期実行が「誰も答えないとき」に前へ進むようになった／accept edits モードがファイル移動の前に毎回止まるようになった。
- **新しい期限が一次情報に初めて出ました。** 2026年12月17日に Claude Desktop が4つの設定を受け付けなくなります。昨日まで「一次情報に December 17 は0件」と書いていたものが、今日1件になりました。
- **npm で公開されている版は 2.1.337 のまま**です。番号では3つ離れていますが 2.1.338 は存在しないので、実際に出たのに npm に無いのは **2.1.339 と 2.1.340 の2件**です。
- Platform（API）側は **12月8日の更新3件**と、9月28日の古い記事への**1行の追記**。どれも「会社でまとめて管理する」話です。
- Platform のドキュメントが **6ページ増え、減ったページは0**でした。
- 価格・モデル一覧・モデル引退予定・Claude Code のドキュメント索引は、**前日とバイト単位で完全に同じ**でした。

---

## ② ⚠️ 今の使い方が変わるもの

### 1. auto モードが、ブラウザやシミュレータの操作を「許可ルールがあっても」止めるようになりました

原さんの環境は auto モードなので、ここは直接関わります。

> Changed auto mode to block browser and simulator actions from MCP servers, such as Playwright clicks, when its safety check flags them, even if a rule allows them（CHANGELOG 2.1.340）

- **MCP サーバー**＝Claude に外の道具をつなぐ仕組みのことです。原さんの Square・Gmail・Google ドライブ・Google カレンダーもこれです。
- 対象は **ブラウザ操作とシミュレータ操作だけ**です（Playwright のクリックなどが例に挙がっています）。Square や Gmail の読み書きそのものは対象ではありません。
- 変わったのは「**許可ルールを書いていても止まる**」という点です。これまでは許可ルールがあれば通っていたものが、安全確認が引っかかったら通らなくなります。

### 2. accept edits モードが、ファイル移動（`mv`）の前に毎回確認するようになりました

> Changed accept edits mode to ask before every `mv`; headless, background and scheduled runs in that mode now need an allow rule such as `Bash(mv *)`（CHANGELOG 2.1.340）

- `mv` ＝ファイルの移動・名前の変更をするコマンドです。
- 問題になるのは後半です。**無人で動く実行（画面なしの実行・裏での実行・定期実行）では、`Bash(mv *)` のような許可ルールを書いていないと、そこで止まります。**
- 原さんは定期実行が中心なので、**accept edits モードでファイルを移動させている定期実行があれば、今日以降そこで止まる可能性があります**。該当するものがあるかは私には分かりません（原さんの定期実行の中身を見ていません）。

### 3. クラウドの定期実行が、「誰も答えないとき」に前へ進むようになりました

> Improved cloud scheduled tasks: if nobody answers when Claude asks to open a web page, it now searches for the page instead（CHANGELOG 2.1.340）

- クラウドの定期実行は、人が見ていない時間に動きます。そこで Claude が「このページを開いていいですか」と聞いても、答える人がいません。
- 今までそこで止まっていたのが、**代わりに検索して進む**ようになりました。
- 止まる原因が1つ減った、という変更です。

### 4. 「Stop を押した直後に動き出す」不具合が直りました

> [Claude Code on the web] Fixed Claude sometimes starting again just after you press Stop in a cloud session（CHANGELOG 2.1.340）

これは昨日お伝えした話の続きです。2.1.339 で「利用上限で断られたリクエストの修正」が取り消され、その理由が「**停止後に Claude が再開する可能性があった**」ことでした。今日、その**再開するほうが直りました**。向きが変わった変更としては8件目です。

### 5. 新しい期限：2026年12月17日

> Gateway: Added startup warnings for four settings that Claude Desktop stops accepting on December 17, 2026, such as `chatTabEnabled`（CHANGELOG 2.1.340）

- **Gateway** ＝会社が社員の通信をまとめて1か所に通す仕組みです。原さんは個人の契約なので、この仕組み自体は使っていないはずです。
- ただし**期限そのものは Claude Desktop の話**です。12月17日に、Claude Desktop が4つの設定を受け付けなくなります。
- **名前が出ているのは `chatTabEnabled` の1つだけ**で、残り3つが何かは書かれていません。この4つは会社が配る設定ファイルの項目なので、個人で使っている分には設定していないものです。

### 期限の数え直し（JST 2026-12-09 基準）

| 期限 | 何が起きるか | 残り | 出典の強さ |
|---|---|---|---|
| **2026-12-14** | **単体版 Claude Design（claude.ai/design）の終了。** チャットとコメントは移らない可能性 | **5日** | **日付は一次情報（CHANGELOG 2.1.302）。移行の中身は未確認** |
| **2026-12-17** | **Claude Desktop が4つの設定を受け付けなくなる**（名前が出たのは `chatTabEnabled`） | **8日** | **一次情報（CHANGELOG 2.1.340）。今日初めて載りました** |
| 2027-01-22 | Opus 4.5 の API 引退 | **44日** | 一次情報 |

**昨日の期限表にあった「2026-12-09（今日）」の項目について**

昨日は「Team 契約で月次まとめの『使った時間』が既定でオンになる（12月7日の検索1回のみ・未確認）」と書きました。今日もう一度検索しましたが、**検索結果の内容が昨日と食い違いました**。今日の検索は「Team・Enterprise 向けの **Projects（ベータ）**が、対象の Team 組織では12月9日に既定でオンになる（オーナーが外さない限り）」と言い、「使った時間」は12月1日の別項目だと言っています。

- 取得済みの一次情報を全文検索しましたが、**「December 9, 2026」も「Projects (beta)」も「monthly recap」も0件**でした。
- つまり**どちらが正しいか私には確かめられません**。昨日の書き方は検索1回に寄りかかっていました。**今日の時点では「12月9日に Team 契約で何かが既定オンになるという話が検索では出るが、一次情報では確認できない」**が正確なところです。原さんの契約が Team かどうかも私は知りません。

---

## ③ 今日の変更（説明つき）

### (1) エージェントが「自分として」外のサービスにログインできる仕組みが始まりました（ベータ）

> We've launched workload authorization grants in beta for Claude Managed Agents on the Claude API, as part of agent identity. An agent can call an OAuth-protected MCP server as itself, with no secret for you to store.（Platform リリースノート 2026年12月8日）

今日その場でドキュメントも読みました（HTTP 200・18,792バイト）。中身はこうです。

- これまで、Claude に外のサービスをつながせるには、**その人のトークン（鍵）を保存しておく**必要がありました。Claude は「その人の代わりに」アクセスしていました。
- **workload authorization grants** は、エージェント自身に身分を持たせて、**鍵を1つも保存せずに**外のサービスへアクセスさせる仕組みです。ドキュメントの言葉では「作る・保存する・入れ替える、どれもいらない」。
- 使いどころとして書かれているのは「**特定の誰かの代わりではないエージェント**」です。例として「届いた問い合わせを全部さばくエージェント」が挙がっています。逆に「その人のメールを読む」ような、誰か1人のためのエージェントは、従来どおりその人のトークンを保存するほう（vaults）を使うと書かれています。
- **Claude API の Managed Agents 向け**で、**申込制**です（申込フォームのリンクがあります）。原さんが使っている iOS アプリ・デスクトップアプリ・claude.ai からは関係しません。
- ドキュメントには「**ZDR（データを残さない設定）の対象外**」とも書かれています。セッションが状態を持つ仕組みなので、記録は消すまで残る、という理由です。

### (2) Centralized Management がベータを終えました

> Centralized Management is out of beta. Once your parent organization is enrolled and includes a Claude Enterprise organization, you can create Admin API keys at admin.claude.com that work across all its organizations. New Admin API keys from claude.ai and the Claude Console cover one organization. Existing keys keep their access.（Platform リリースノート 2026年12月8日）

- **Centralized Management** ＝会社が複数の組織（部署・子会社など）をまとめて1か所から管理する仕組みです。
- ベータが終わって正式になりました。親組織が登録済みで、その中に Claude Enterprise の組織があれば、**admin.claude.com で作った管理用のキーが、配下の全組織に効く**ようになります。
- 一方、**claude.ai や Console で新しく作る管理用キーは1組織分だけ**です。既に持っているキーは効き方が変わりません。
- これは会社契約の話で、原さんの使い方には関わりません。

### (3) Code Mode の「長い待ち」が20秒から5分に伸びました

> Fixed Code Mode stopping when it took over 20 seconds to read or edit a file; it now waits up to 5 minutes（CHANGELOG 2.1.340）

- **Code Mode** ＝Claude Code が作業をコードとして組み立てて動かす進め方のことです。
- ファイルの読み書きに20秒以上かかると、そこで止まってしまっていました。**5分まで待つ**ようになりました。
- 大きいファイルや遅いディスクで止まっていたなら、止まらなくなります。

もう1件、Code Mode の修正があります。「裏で動いているエージェントが忙しい間、こちらのメッセージを止めてしまう」「質問や許可の確認を、答える前に閉じてしまう」の2つです。

### (4) macOS 15 以降で、コンピュータ操作が裏で動くようになりました

> Changed computer use on macOS 15 or later to work in the background, so you can keep using your Mac; to go back, change "How Claude uses the apps you allow" in `/config`（CHANGELOG 2.1.340）

- **コンピュータ操作（computer use）** ＝Claude が画面を見て、クリックや入力をして、パソコンのアプリを操作する機能です。
- これまでは Claude が操作している間、画面が取られて**手が離せませんでした**。macOS 15 以降では**裏で動く**ので、操作中も Mac を使い続けられます。
- 元に戻したいときは `/config` の「How Claude uses the apps you allow」で変えられます。
- 関連して「サインインした後、Claude Code を再起動するまでコンピュータ操作が使えない」不具合も直っています。

### (5) プロジェクトやプラグインの設定ファイルに64KBの上限ができました

> Changed skills, commands, and agents from a project or plugin to not load if the frontmatter at the top of their file is over 64 KB; `/status` names the file（CHANGELOG 2.1.340）

- **frontmatter** ＝スキルやコマンドのファイルの先頭にある、名前や説明を書く設定部分です。
- ここが **64KB を超えると、そのスキル・コマンド・エージェントは読み込まれなくなりました**。
- 読み込まれなかったファイルの名前は `/status` に出ます。
- 原さんのスキルは説明文が数行なので、64KB（日本語で3万文字以上）には届きません。**該当はしないはずですが、読み込まれていないものがあるかは `/status` で分かります**。

### (6) Compliance API のキーが読める範囲が広がりました

> Compliance API keys restricted to one organization can read more of the Activity Feed. They return sign-ins, sign-outs, and changes to the parent organization's security settings.（Platform リリースノート 2026年12月8日）

- **Compliance API** ＝会社が「誰がいつ何をしたか」を取り出すための仕組みです。**Activity Feed** はその記録の流れです。
- 1つの組織に限定されたキーで、**サインイン・サインアウト・親組織のセキュリティ設定の変更**も読めるようになりました。親組織のキーは変わりません。順次広がる、と書かれています。
- 書き方の注意も一緒に載っています。「**1ページが `limit` より少ないことがあるので、`has_more` が `false` になるまでページをめくり続けること**」。これは件数を数える仕組みを作るときに間違えやすいところです。

---

## ④ 一行で流すもの（全68件）

### Claude Code 2.1.340 — 会社がまとめて管理する設定・Gateway（5件）

1. `lockedEffortLevel` を会社の設定に追加。会社が「考える深さ」の段階を固定できる（原さんの環境は high）
2. Vertex AI を使い Anthropic の管理コンソールで管理されている組織向けに、`/login` で Google サインインを追加。自分の gcloud の認証情報の代わりに使われる
3. 会社が入れたプラグインが入れられないとき、`claude -p` が記録を保存できないときに警告を出すようになった
4. Gateway に `managed.require_loaded_settings` を追加。会社の設定を読み込めていない人のリクエストを断る
5. Gateway の監査記録に、サインインと、リクエストごとの IP アドレス・ソフト名を追加

### Claude Code 2.1.340 — 落ちる・固まる・消えるの修正（13件）

6. Apple シリコンの Mac で、Intel（x64）向けの Linux コンテナを動かすと Claude Code が落ちる不具合を修正
7. 返答の途中で Claude Code が終了させられた後、再開した会話からメッセージが消えていることがある不具合を修正
8. git が応答しないときに Claude Code が固まる不具合を修正（終了時・セッション再開時・worktree 使用時など）
9. 短い間に2回貼り付けると貼ったものが消える不具合と、日本語など非英語の文字が一部壊れる不具合を修正
10. 起動時に打った文字が「Remote Control を使うか」の質問への答えとして扱われてしまう不具合を修正
11. `~/.claude.json` に不正な値が入っていると Claude Code が落ちる不具合を修正
12. `NODE_OPTIONS` に `--inspect` が入っていると Claude Code が起動しない不具合を修正
13. ワークフローが "bad file descriptor"（ファイル記述子の不正）で止まることがある不具合を修正
14. とても狭いウィンドウで長いファイルやノートブックのセルを表示すると固まる不具合を修正
15. Claude が実行する `pkill`・`kill` が、デスクトップアプリを落とす／自分のセッションを終わらせてしまう不具合を修正
16. 強制終了された `grep`・`diff` が「一致なし」「ファイルが違う」と報告される不具合を修正
17. 記録送信（telemetry）を切っているとき、API エラーの後に画面に何も出ないまま長く待たされる不具合を修正
18. ヒンディー語・タイ語など一部の言語で、実行中コマンドの説明が表示されない不具合を修正

### Claude Code 2.1.340 — つながり・ツール・許可まわりの修正（10件）

19. サインインした後、Claude Code を再起動するまでコンピュータ操作が使えない不具合を修正
20. Code Mode が、裏のエージェントが忙しい間こちらのメッセージを止めてしまう／質問や許可の確認を答える前に閉じてしまう不具合を修正
21. auto モードが、自分の hook（自動処理）が書き換えた操作を数多く断ってしまう不具合を修正
22. MCP ツールが、遠くのサーバーの返答が遅いと使えないままになる／返答が壊れていると止まる／画像の多い結果が途中で切れる不具合を修正
23. `localhost` の HTTP hook が一部のパソコンで断られる不具合と、デスクトップアプリで前のメッセージを直した後に SessionStart hook の出力が Claude に届かない不具合を修正
24. `/clear`・巻き戻し・分岐の後に Artifact を公開できない／アカウントを切り替えると開けない／無いと誤って言われる不具合を修正
25. デスクトップアプリの横チャットや分岐で、裏で動かしているコマンドが止まったと Claude に伝わってしまう不具合を修正
26. デスクトップアプリで Claude が作業中に `/goal clear` が何もしない不具合を修正
27. 会社が security-guidance プラグインを入れている組織で、動いているサブエージェントへのメッセージが断られる不具合を修正
28. Chrome や Remote Control の確認など、一部の場面で Ctrl+C / Ctrl+D が効かない不具合を修正

### Claude Code 2.1.340 — 設定・更新・プラグインの修正（5件）

29. 更新で一部のプラグインが切れてしまう不具合を修正（2.1.339 で起きていたもの）
30. `claude respawn --all` が既に実行したシェルコマンドを繰り返す／終わった裏セッションが更新後も古い版のまま残る不具合を修正
31. 会社の設定で `maxEffortLevel` や `forceLoginMethod` を打ち間違えても、警告なしに無視されていた不具合を修正
32. Anthropic の管理コンソールで管理されている組織の Bedrock・Vertex・Foundry で `/logout` が使えない不具合を修正
33. クラウドセッションで Esc を押すと、裏のエージェントまで止まることがある不具合を修正

### Claude Code 2.1.340 — Windows・セルフホスト・速度（8件）

34. Windows: ローカルの Python 製 MCP サーバーのツールが、Git など別のプログラムを起動すると固まる不具合を修正
35. Windows: 届かないネットワークドライブ上や SSH 越しで、コマンドが固まる／止めても動き続ける不具合を修正
36. Windows: メモリの使用量をセッションあたり約4分の1削減し、Bedrock・Vertex・Foundry で hook の起動が速くなった
37. Windows: Bash コマンドのバックスラッシュの扱いを Git Bash に合わせた。連続2個のバックスラッシュを使うスキルや指示があれば確認が必要
38. とても大きなファイルの小さな編集で、差分の計算が速くなった
39. セルフホスト実行役: （互換性のない変更）セッションが `managed-settings.json` のクラウド事業者とサインインコマンドを使い、会社のクラウド料金になった。更新前に不要なものは消しておくこと
40. セルフホスト実行役: 指揮役が終了時に `--debug-dir` に書いたファイルを消すようになった
41. Remote Control: Claude が読む前に Claude Code が閉じた・再起動したとき、メッセージが失われる不具合を修正

### Claude Code 2.1.340 — 動きが変わったもの（6件）

42. Team・Enterprise のログインが切れたとき、保存された Console のサインインで続けるのではなく、ふつうは止まるようになった
43. Remote Control が、パソコンが別のアカウントにサインインしたら止まるようになった。デスクトップアプリでは、別アカウントの前のメッセージを出さずに始まる
44. 他社のマーケットプレイスのプラグイン: 掲載情報の変更は、ふつう新しい版を入れるか入れ直すまで届かなくなった
45. git の設定にあるアドレス書き換え（`insteadOf`）が適用できないとき、プラグインのダウンロードは失敗するようになった
46. Claude が作業中に再開を頼んだワークフローも、Esc で取り消せるようになった
47. 「You should know」プラグインが、なぜ消したのかを聞くのは5回に1回ほどになった

### Claude Code 2.1.340 — クラウドセッション（8件）

48. 一部のクラウドセッションで、より多くのコマンドの出力を実行中に見られるようになった
49. 下書きのプルリクエストの定期タスクがよく動かない不具合と、1回だけのタスクが実行中に一覧から消える不具合を修正
50. 長いコマンドの全文と、リポジトリのないセッションのファイルが開けないことが多い不具合を修正
51. クラウドと Remote Control のセッションで `/output-style` が断られる不具合を修正
52. 開いているファイルが、Claude の編集が終わってからではなく編集中に更新されるようになった
53. 1つのメッセージで受け取れる画像の数が増えた
54. GitHub がつながっていなくて動かせない定期タスクは、その旨がページに出るようになった
55. 裏のタスクが動いているとき、待機中のクラウドセッションの保管（アーカイブ）は確認を省くことが多くなった。保管すると裏のタスクは止まる

### Claude Code 2.1.340 — Remote Control（3件）

56. パソコン側でしか答えられない質問を待っている間、止まって見えるセッションがその旨を出すようになった（Claude Code v2.1.326 以降が必要）
57. Open in Terminal と `/teleport` が、空のセッションを開くコマンドを渡してしまうことがある不具合を修正
58. claude.ai/code がターミナルのセッションの費用を $0.00 と表示する不具合と、変わっていない行を隠して表示する手段がない不具合を修正

### Claude Code 2.1.340 — Claude Tag（Slack）（3件）

59. Enterprise 契約で Slack ID がある場合、Claude が Slack チャンネルに初めて追加された・使われたときの記録を Compliance API に残すようになった
60. ほとんどの新しい Slack スレッドで環境の準備スクリプトが毎回動いてしまう不具合を修正。これで始まりが速くなることが多い
61. ネットワークが制限された環境で、チャンネルの GitHub リポジトリを Claude が使えないことがある不具合を修正

### Platform（API）側（1件）

62. Compliance API の Activity Feed が、Anthropic による古い記憶機能からの一括移行による記憶の記録に `system_actor`（`service` は `memory-migration`）を残すようになった。以前は記憶の持ち主の `user_actor` が入っていた。すでに記録されたものは付け替えられていない（※12月8日ではなく、**9月28日の記事への追記**です）

### 増えた Platform ドキュメント（6件・減ったページは0）

63. `managed-agents/workload-authorization-grants.md` — ③(1) の説明ページ
64. `managed-agents/accept-workload-authorization-grants.md` — MCP サーバー側が、この仕組みを受け入れるための手順（今日その場で確認・HTTP 200・9,522バイト）
65. `api/beta/user_profiles/eligibility_lists.md` — 「対象者一覧」のベータ API の目次
66. `api/beta/user_profiles/eligibility_lists/list.md` — 一覧の版（バージョン）を新しい順に取る。`limit=1` で最新の `id` を自分の持っているものと比べれば変わったか分かる、と書かれています
67. `api/beta/user_profiles/eligibility_lists/retrieve.md` — 版を1つ取る
68. `api/beta/user_profiles/eligibility_lists/download.md` — 一覧を落とす
    - この4ページには「**Anthropic が承認したプラットフォームだけが呼べる**」と書かれています（今日その場で確認・HTTP 200・21,389バイト）。何のための一覧なのかは**ページに書かれていません**。

### 件数の内訳

2.1.340 は全75件。VS Code 拡張の6件を除いて**69件**です。そのうち**②と③で本文として説明したのが8件**（auto モードのブラウザ操作／`mv` の確認／クラウド定期実行の検索／Stop 後の再開修正／12月17日の期限／Code Mode の20秒→5分／macOS 15 のコンピュータ操作／frontmatter の64KB上限）で、**残り61件を上に全部書いています**。

**61 + 8 = 69。VS Code 拡張の6件以外は1件も落としていません。**

④ の68件の内訳は、この **61件** ＋ **Platform の残り1件** ＋ **新ページ6件** です。Platform 側は、③(1)(2)(6) で説明した12月8日の3件と、④62番の9月28日への追記1件で、**4件すべてを扱っています**。

---

## ⑤ 📊 定点観測

| 項目 | 今日 | 前日 |
|---|---|---|
| Claude Code CHANGELOG の最新版 | **2.1.340** | 2.1.339 |
| npm で公開されている版 | **2.1.337**（据え置き） | 2.1.337 |
| 実際に出たのに npm に無い版 | **2.1.339 と 2.1.340 の2件** | 2.1.339 の1件 |
| Platform ドキュメント（英語ページ） | **1,005** | 999 |
| Platform ドキュメント（索引の全リンク） | **1,011** | 1,005 |
| Claude Code ドキュメント | 205ページ（索引の全リンク216） | 同じ |
| 価格表 | **変化なし**（金額の出現回数も完全一致） | — |
| モデル引退予定表 | **変化なし**（表の全行が完全一致） | — |

### 価格（原さんの環境に関係するところだけ）

| モデル | 入力 | 出力 | キャッシュ読み |
|---|---|---|---|
| **Claude Opus 5**（原さんの環境） | $5 / MTok | $25 / MTok | $0.50 / MTok |
| Claude Opus 5.5 | $4 / MTok | $20 / MTok | $0.20 / MTok |

### 日付が決まっていないもの

- **auto モードの「組み込みの安全確認」の終了** → 2.1.339 から警告が出ていますが、**2.1.340 にも日付は書かれていません**（全文検索で確認）
- Sonnet 4.5 の Amazon Bedrock 上での停止日 → **未発表**
- 会社配布プラグインの自動更新が既定になる「2026-11-30 以降のリリース」→ **2.1.340 でも切り替わっていません**（`extraKnownMarketplaces` を全文検索：2.1.340 の中に0件）
- Claude Haiku 4.5 は「2026-10-15 より早くは引退しない」日を過ぎて **55日**。引退予定表では今日も **Active** で、引退予告は出ていません
- Ultra プランの**開始日**は今日も記録されず **45日**

### 数日で向きが変わった変更（累計。今日1件追加）

1. セルフホスト実行役の終了コード 1 → 0（321/322）→ 1（323）
2. セッション間メッセージ上限 10 → 20（11/10）→ 100,000（11/13）
3. `max_tokens` の自動やり直し 追加（326）→ 削除（329）→ 復活（330）
4. Code Mode の「Agent stalled」: 332 で修正 → 333 で再発 → 334 で再修正
5. セッションが無言で答えなくなる不具合: 335 で発生 → 336 で修正
6. `--allowedTools` / `--tools` の一覧で起動が止まる不具合: 333 で発生 → 337 で修正
7. 利用上限時のクラウドセッションの繰り返し拒否要求: 337 で修正 → 339 で取り消し（停止後に Claude が再開する可能性があったため）
8. **プラグインが更新で切れる不具合: 339 で発生 → 340 で修正**（今日追加）

なお 7 の「停止後に Claude が再開する」ほうは、**今日 340 で直りました**（②の4）。

### Code Mode 関連の累計修正件数

**今日の実測: 91件**（2.1.340 で2件増）。

**昨日の数字を訂正します。** 昨日「88件」と書きましたが、同じ数え方（CHANGELOG の箇条書き行のうち "Code Mode" を含むもの）でやり直すと**昨日の時点で89件**でした。昨日の88は1件少なく数えていました。原因は、行数を数えるコマンドと箇条書きだけを数えるコマンドを混ぜたことです。今日は箇条書き行だけを数え、前日分も同じやり方で数え直しました。

---

## ⑥ 🔗 出典

**一次情報（今朝 8/8 すべて HTTP 200 で取得成功）**

- Claude Code CHANGELOG — https://code.claude.com/docs/en/changelog.md （1,585,643バイト・+9,160）
- Claude Code ドキュメント索引 — https://code.claude.com/docs/en/llms.txt （53,423バイト・変化なし）
- Platform リリースノート — https://platform.claude.com/docs/en/release-notes/api.md （161,801バイト・+2,232）
- Platform ドキュメント索引 — https://platform.claude.com/docs/en/llms.txt （114,134バイト・+755）
- モデル一覧 — https://platform.claude.com/docs/en/about-claude/models/overview.md
- モデル引退予定 — https://platform.claude.com/docs/en/about-claude/model-deprecations.md
- 価格 — https://platform.claude.com/docs/en/about-claude/pricing.md
- npm 公開版 — https://registry.npmjs.org/@anthropic-ai/claude-code/latest

**今日その場で確かめたこと**

- 価格・モデル一覧・モデル引退予定・Claude Code ドキュメント索引・npm の**5つは、前日とバイト単位で完全一致**
- 価格は金額（`$` の付いた数字）の**出現回数まで前日と完全一致**。引退予定表は**全行が空白を除いて完全一致**
- Platform ドキュメント索引の URL を並べて比較し、**増えたのは6ページ、減ったページは0**であることを確認
- CHANGELOG を全文検索し、**「2.1.338」が0件**（番号が飛んでいます）
- CHANGELOG を全文検索し、「December 17」が **1件**（昨日は0件）。`chatTabEnabled` も1件
- 2.1.340 に `extraKnownMarketplaces` が**0件**であることを確認
- 増えた6ページのうち3ページを直接取得（workload-authorization-grants 18,792バイト／accept-workload-authorization-grants 9,522バイト／eligibility_lists 21,389バイト、いずれも HTTP 200）

**今日の検索（二次情報・未確認）**

- Cowork まわりの12月の更新を検索しましたが、**12月付の Cowork の項目は見つかりませんでした**。検索結果自身が「公式のリリースノートを直接確認してください」と書いています。
- その検索の中で「Team・Enterprise 向けの Projects（ベータ）が12月9日に既定でオン」という記述が出ましたが、**昨日の検索（「使った時間」が既定オン）と食い違っています**。一次情報では確認できません（②参照）。

**未確認のまま持ち越しているもの（出典つき）**

| 項目 | 出典 | なぜ未確認か |
|---|---|---|
| **auto モードの「組み込みの安全確認」が終わる日付** | CHANGELOG 2.1.339 | 2.1.340 にも日付が書かれていない |
| **12月17日に受け付けられなくなる残り3つの設定** | **CHANGELOG 2.1.340（今日追加）** | 4つのうち `chatTabEnabled` しか名前が出ていない |
| **`eligibility_lists`（対象者一覧）が何のための一覧か** | **新ページ4つ（今日追加）** | ページに用途が書かれていない |
| 過去に二重に数えられた利用量がどうなるのか | CHANGELOG 2.1.339 | 書かれていない |
| 12月9日に Team 契約で何かが既定オンになる | 12月7日と12月9日の検索（**内容が食い違う**） | 一次情報に該当の記述が0件 |
| 単体版 Claude Design の移行の中身（チャットとコメントが移らない等） | 第三者のブログ複数。告知ページは `claude.com` で読めない | 検索結果自身が「公式の移行ガイドを確認してください」と書いている |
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

このクラウド環境からは `www.anthropic.com` / `www.claude.com` / `claude.com` / `support.claude.com` / `status.anthropic.com` が開けません。Platform リリースノートの中にあった `support.claude.com` の記事（Centralized Management の案内・古い記憶機能の説明）も読めていません。

---

気になるものがあれば、そのまま聞いてください。

---

過去のダイジェスト一覧は [INDEX.md](INDEX.md) を参照してください。
